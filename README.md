<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Бесконтактное управление руками</title>
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/vision_bundle.mjs" crossorigin="anonymous"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0c0c0c 0%, #1a1a2e 50%, #16213e 100%);
            color: #e0e0e0;
            height: 100vh;
            overflow: hidden;
            position: relative;
        }
        .container {
            display: flex;
            height: 100vh;
        }
        #videoContainer {
            flex: 1;
            position: relative;
            background: #000;
        }
        #video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        #canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        .controls {
            flex: 1;
            padding: 40px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            max-width: 500px;
        }
        .status {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2);
        }
        .status h2 {
            margin-bottom: 10px;
            color: #00ff88;
        }
        .gesture-info {
            font-size: 18px;
            margin-bottom: 10px;
        }
        .cursor-area {
            flex: 1;
            background: rgba(255,255,255,0.05);
            border-radius: 12px;
            position: relative;
            margin-bottom: 30px;
            border: 2px solid rgba(255,255,255,0.1);
            overflow: hidden;
            cursor: none;
        }
        .virtual-cursor {
            position: absolute;
            width: 20px;
            height: 20px;
            background: radial-gradient(circle, #00ff88 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            transition: transform 0.1s ease;
            box-shadow: 0 0 20px #00ff88;
        }
        .cursor-clicking {
            transform: scale(1.5);
            background: radial-gradient(circle, #ff4444 0%, transparent 70%);
            box-shadow: 0 0 30px #ff4444;
        }
        .target-buttons {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }
        .target-btn {
            background: rgba(255,255,255,0.1);
            border: 2px solid rgba(255,255,255,0.3);
            color: #fff;
            padding: 20px;
            border-radius: 12px;
            font-size: 18px;
            cursor: pointer;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            user-select: none;
        }
        .target-btn:hover {
            background: rgba(0,255,136,0.2);
            border-color: #00ff88;
            transform: translateY(-2px);
        }
        .target-btn.clicked {
            background: #ff4444;
            border-color: #ff4444;
            animation: pulse 0.5s ease;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        #startBtn {
            background: linear-gradient(45deg, #00ff88, #00cc66);
            color: #000;
            border: none;
            padding: 20px 40px;
            border-radius: 50px;
            font-size: 20px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            align-self: center;
            max-width: 300px;
        }
        #startBtn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0,255,136,0.4);
        }
        #startBtn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <div id="videoContainer">
            <video id="video" autoplay playsinline></video>
            <canvas id="canvas"></canvas>
        </div>
        <div class="controls">
            <div class="status">
                <h2>🤲 Бесконтактное управление</h2>
                <div id="gestureStatus" class="gesture-info">Поместите руку в кадр</div>
                <div id="handPresence" class="gesture-info">Рука не обнаружена</div>
            </div>
            <div class="cursor-area" id="cursorArea">
                <div class="virtual-cursor" id="virtualCursor"></div>
            </div>
            <div class="target-buttons">
                <div class="target-btn" data-action="btn1">Кнопка 1</div>
                <div class="target-btn" data-action="btn2">Кнопка 2</div>
                <div class="target-btn" data-action="btn3">Кнопка 3</div>
                <div class="target-btn" data-action="btn4">Кнопка 4</div>
            </div>
            <button id="startBtn">🚀 Запустить камеру</button>
        </div>
    </div>

    <script>
        const video = document.getElementById('video');
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        const startBtn = document.getElementById('startBtn');
        const gestureStatus = document.getElementById('gestureStatus');
        const handPresence = document.getElementById('handPresence');
        const cursorArea = document.getElementById('cursorArea');
        const virtualCursor = document.getElementById('virtualCursor');
        const targetBtns = document.querySelectorAll('.target-btn');

        let handLandmarker = null;
        let runningMode = "VIDEO";
        let enableGesture = false;
        let lastCursorX = 0.5;
        let lastCursorY = 0.5;
        let isFist = false;
        let fistStartTime = 0;
        const FIST_THRESHOLD = 0.03; // Порог для сжатия кулака
        const CLICK_DURATION = 300; // Длительность клика в мс
        const SMOOTH_FACTOR = 0.7; // Сглаживание движения курсора

        // Инициализация MediaPipe
        async function initMediaPipe() {
            const vision = await FilesetResolver.forVisionTasks(
                "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/wasm"
            );
            handLandmarker = await HandLandmarker.createFromOptions(vision, {
                baseOptions: {
                    modelAssetPath: `https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`,
                    delegate: "GPU"
                },
                runningMode: runningMode,
                numHands: 1,
                minHandDetectionConfidence: 0.7,
                minTrackingConfidence: 0.7
            });
            console.log('MediaPipe Hand Landmarker загружен');
        }

        // Запуск камеры
        async function startCamera() {
            try {
                const stream = await navigator.mediaDevices.getUserMedia({
                    video: { width: 1280, height: 720 }
                });
                video.srcObject = stream;
                video.onloadedmetadata = () => {
                    canvas.width = video.videoWidth;
                    canvas.height = video.videoHeight;
                    startDetection();
                };
            } catch (err) {
                alert('Ошибка доступа к камере: ' + err.message);
            }
        }

        // Основной цикл детекции
        function startDetection() {
            async function detectHands() {
                if (!handLandmarker || !enableGesture) {
                    requestAnimationFrame(detectHands);
                    return;
                }
                const results = handLandmarker.detectForVideo(video, performance.now());
                drawResults(results);
                processGestures(results);
                requestAnimationFrame(detectHands);
            }
            detectHands();
        }

        // Отрисовка результатов
        function drawResults(results) {
            ctx.save();
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.strokeStyle = '#00FF88';
            ctx.lineWidth = 3;
            ctx.lineCap = 'round';

            if (results.landmarks) {
                for (const landmarks of results.landmarks) {
                    drawConnectors(ctx, landmarks, HAND_CONNECTIONS, {color: '#00FF88', lineWidth: 3});
                    drawLandmarks(ctx, landmarks, {color: '#FF0000', lineWidth: 2, radius: 3});
                }
            }
            ctx.restore();
        }

        // Обработка жестов
        function processGestures(results) {
            if (!results.landmarks || results.landmarks.length === 0) {
                handPresence.textContent = 'Рука не обнаружена';
                virtualCursor.classList.remove('cursor-clicking');
                isFist = false;
                return;
            }

            handPresence.textContent = 'Рука обнаружена';
            const landmarks = results.landmarks[0];

            // Получение позиции указательного пальца (landmark 8) для курсора
            const indexTip = landmarks[8];
            const cursorX = indexTip.x;
            const cursorY = indexTip.y;

            // Сглаженное движение курсора
            lastCursorX = lastCursorX * SMOOTH_FACTOR + cursorX * (1 - SMOOTH_FACTOR);
            lastCursorY = lastCursorY * SMOOTH_FACTOR + cursorY * (1 - SMOOTH_FACTOR);

            // Позиционирование виртуального курсора
            const rect = cursorArea.getBoundingClientRect();
            const areaX = (lastCursorX * rect.width) + rect.left;
            const areaY = (lastCursorY * rect.height) + rect.top;
            virtualCursor.style.left = (areaX - 10) + 'px';
            virtualCursor.style.top = (areaY - 10) + 'px';

            // Детекция сжатия кулака
            const isFistNow = detectFist(landmarks);
            const now = Date.now();

            if (isFistNow && !isFist) {
                fistStartTime = now;
            } else if (!isFistNow && isFist) {
                if (now - fistStartTime > CLICK_DURATION) {
                    performClick();
                }
            }

            isFist = isFistNow;
            gestureStatus.textContent = isFist ? 'Сжат кулак (клик)' : 'Двигайте ладонью';

            virtualCursor.classList.toggle('cursor-clicking', isFist);
        }

        // Детекция кулака по расстояниям пальцев от ладони
        function detectFist(landmarks) {
            const palmBase = landmarks[0]; // Запястье
            const distances = [];

            // Кончики пальцев: 4(большой), 8(указательный), 12(средний), 16(безымянный), 20(мизинец)
            const fingerTips = [4, 8, 12, 16, 20];
            const fingerBases = [2, 5, 9, 13, 17]; // Основания пальцев

            for (let i = 0; i < fingerTips.length; i++) {
                const tip = landmarks[fingerTips[i]];
                const base = landmarks[fingerBases[i]];
                const dx = tip.x - base.x;
                const dy = tip.y - base.y;
                const distance = Math.sqrt(dx*dx + dy*dy);
                distances.push(distance);
            }

            // Кулак если все пальцы согнуты (короткие расстояния)
            const avgDistance = distances.reduce((a, b) => a + b, 0) / distances.length;
            return avgDistance < FIST_THRESHOLD;
        }

        // Выполнение клика
        function performClick() {
            // Позиция курсора относительно кнопок
            const rect = cursorArea.getBoundingClientRect();
            const cursorX = (lastCursorX * rect.width);
            const cursorY = (lastCursorY * rect.height);

            // Проверка пересечения с кнопками
            targetBtns.forEach(btn => {
                const btnRect = btn.getBoundingClientRect();
                const relX = btnRect.left - rect.left;
                const relY = btnRect.top - rect.top;
                const relW = btnRect.width;
                const relH = btnRect.height;

                if (cursorX >= relX && cursorX <= relX + relW &&
                    cursorY >= relY && cursorY <= relY + relH) {
                    btn.classList.add('clicked');
                    setTimeout(() => btn.classList.remove('clicked'), 500);
                    console.log('Клик по:', btn.textContent);
                }
            });
        }

        // Подключения для отрисовки руки (стандартные из MediaPipe)
        const HAND_CONNECTIONS = [
            [0,1],[1,2],[2,3],[3,4],
            [0,5],[5,6],[6,7],[7,8],
            [0,9],[9,10],[10,11],[11,12],
            [0,13],[13,14],[14,15],[15,16],
            [0,17],[17,18],[18,19],[19,20],
            [5,9],[9,13],[13,17]
        ];

        // Функции отрисовки (стандартные)
        function drawConnectors(ctx, landmarks, connections, options) {
            ctx.lineWidth = options.lineWidth || 1;
            ctx.strokeStyle = options.color || '#00FF00';
            for (const connection of connections) {
                const start = landmarks[connection[0]];
                const end = landmarks[connection[1]];
                ctx.beginPath();
                ctx.moveTo(start.x * canvas.width, start.y * canvas.height);
                ctx.lineTo(end.x * canvas.width, end.y * canvas.height);
                ctx.stroke();
            }
        }

        function drawLandmarks(ctx, landmarks, options) {
            for (const landmark of landmarks) {
                ctx.beginPath();
                ctx.arc(landmark.x * canvas.width, landmark.y * canvas.height,
                        options.radius || 5, 0, 2 * Math.PI);
                ctx.fillStyle = options.color || '#FF0000';
                ctx.fill();
            }
        }

        // События
        startBtn.addEventListener('click', async () => {
            startBtn.disabled = true;
            startBtn.textContent = 'Инициализация...';
            await initMediaPipe();
            await startCamera();
            enableGesture = true;
            startBtn.style.display = 'none';
        });

        // Инициализация курсора
        lastCursorX = 0.5;
        lastCursorY = 0.5;
    </script>
</body>
</html>
