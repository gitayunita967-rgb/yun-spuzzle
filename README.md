<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🧩 Puzzle 3D Adventure - Level Challenge</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0c0c1d 0%, #1a1a3e 50%, #0d0d2b 100%);
            overflow: hidden;
            height: 100vh;
            user-select: none;
            -webkit-user-select: none;
        }

        #gameContainer {
            width: 100%;
            height: 100vh;
            position: relative;
        }

        canvas {
            display: block;
        }

        .ui-overlay {
            position: absolute;
            top: 20px;
            left: 20px;
            right: 20px;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            pointer-events: none;
            z-index: 10;
        }

        .ui-panel {
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            border-radius: 20px;
            padding: 20px;
            color: white;
            pointer-events: all;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
        }

        .level-info {
            text-align: center;
            min-width: 200px;
        }

        .level-title {
            font-size: 1.5em;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #ffd93d);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
        }

        .stats {
            display: flex;
            gap: 20px;
            justify-content: center;
            margin-top: 10px;
        }

        .stat-item {
            text-align: center;
        }

        .stat-value {
            font-size: 1.5em;
            font-weight: bold;
            color: #ffd93d;
        }

        .stat-label {
            font-size: 0.8em;
            color: #aaa;
        }

        .controls-panel {
            text-align: right;
        }

        .control-btn {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.3);
            color: white;
            padding: 10px 20px;
            border-radius: 10px;
            cursor: pointer;
            margin-left: 10px;
            transition: all 0.3s ease;
            font-size: 0.9em;
        }

        .control-btn:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-2px);
        }

        .control-btn.restart {
            background: rgba(255, 107, 107, 0.3);
            border-color: #ff6b6b;
        }

        .challenge-badge {
            position: absolute;
            bottom: 100px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            border: 2px solid #ffd93d;
            border-radius: 15px;
            padding: 15px 25px;
            color: white;
            text-align: center;
            z-index: 10;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 20px rgba(255, 217, 61, 0.5); }
            50% { box-shadow: 0 0 40px rgba(255, 217, 61, 0.8); }
        }

        .challenge-text {
            font-size: 1.2em;
            font-weight: bold;
            color: #ffd93d;
        }

        .timer-bar {
            position: absolute;
            top: 0;
            left: 0;
            height: 5px;
            background: linear-gradient(90deg, #ff6b6b, #ffd93d, #6bcb77);
            transition: width 1s linear;
            z-index: 10;
        }

        .victory-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 100;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .victory-card {
            background: linear-gradient(135deg, #1a1a3e, #2d2d6b);
            border: 2px solid #ffd93d;
            border-radius: 30px;
            padding: 40px;
            text-align: center;
            color: white;
            box-shadow: 0 20px 60px rgba(255, 217, 61, 0.3);
            animation: scaleIn 0.5s ease;
        }

        @keyframes scaleIn {
            from { transform: scale(0.5); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        .victory-title {
            font-size: 2.5em;
            margin-bottom: 20px;
        }

        .victory-stats {
            margin: 20px 0;
            font-size: 1.2em;
        }

        .next-level-btn {
            background: linear-gradient(45deg, #ff6b6b, #ffd93d);
            color: #1a1a3e;
            border: none;
            padding: 15px 40px;
            border-radius: 25px;
            font-size: 1.2em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .next-level-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(255, 217, 61, 0.5);
        }

        .level-indicator {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin-top: 20px;
        }

        .level-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transition: all 0.3s ease;
        }

        .level-dot.completed {
            background: #6bcb77;
        }

        .level-dot.current {
            background: #ffd93d;
            box-shadow: 0 0 10px #ffd93d;
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <canvas id="gameCanvas"></canvas>
        
        <div class="ui-overlay">
            <div class="ui-panel level-info">
                <div class="level-title" id="levelTitle">🌟 Level 1</div>
                <div class="stats">
                    <div class="stat-item">
                        <div class="stat-value" id="moveCount">0</div>
                        <div class="stat-label">Gerakan</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value" id="timerDisplay">0s</div>
                        <div class="stat-label">Waktu</div>
                    </div>
                </div>
                <div class="level-indicator" id="levelDots"></div>
            </div>
            
            <div class="ui-panel controls-panel">
                <button class="control-btn" onclick="changeView()">🔄 Ubah View</button>
                <button class="control-btn" onclick="shufflePuzzle()">🎲 Acak</button>
                <button class="control-btn restart" onclick="restartLevel()">🔄 Restart</button>
            </div>
        </div>

        <div class="challenge-badge" id="challengeBadge" style="display: none;">
            <div class="challenge-text">⚡ Tantangan: Selesaikan dalam <span id="challengeLimit">20</span> gerakan!</div>
        </div>

        <div class="timer-bar" id="timerBar" style="width: 100%;"></div>

        <div class="victory-overlay" id="victoryOverlay" style="display: none;">
            <div class="victory-card">
                <div class="victory-title" id="victoryTitle">🎉 Level Complete!</div>
                <div class="victory-stats">
                    <p>⭐ Gerakan: <span id="victoryMoves">0</span></p>
                    <p>⏱️ Waktu: <span id="victoryTime">0s</span></p>
                    <p id="challengeResult"></p>
                </div>
                <button class="next-level-btn" id="nextLevelBtn" onclick="nextLevel()">
                    ▶️ Level Selanjutnya
                </button>
            </div>
        </div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        // Game Configuration
        const LEVELS = [
            { name: "Level 1 - Pemula", gridSize: 3, challenge: null, challengeLimit: 0 },
            { name: "Level 2 - Menengah", gridSize: 3, challenge: "moves", challengeLimit: 15 },
            { name: "Level 3 - Cepat", gridSize: 4, challenge: "time", challengeLimit: 60 },
            { name: "Level 4 - Expert", gridSize: 4, challenge: "moves", challengeLimit: 25 },
            { name: "Level 5 - Master", gridSize: 5, challenge: "both", challengeLimit: 50 },
        ];

        let currentLevel = 0;
        let gridSize = 3;
        let pieces = [];
        let moveCount = 0;
        let timer = 0;
        let timerInterval = null;
        let gameStarted = false;
        let gameCompleted = false;
        let selectedPiece = null;
        let emptyPosition = { x: 0, y: 0 };
        let cameraAngle = 0;
        let challengeType = null;
        let challengeLimit = 0;
        let challengeFailed = false;

        // Three.js variables
        let scene, camera, renderer;
        let pieceMeshes = [];
        let raycaster, mouse;

        // Initialize Three.js
        function initThreeJS() {
            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x1a1a3e);
            
            // Add stars
            const starsGeometry = new THREE.BufferGeometry();
            const starsCount = 1000;
            const starsPositions = new Float32Array(starsCount * 3);
            for (let i = 0; i < starsCount * 3; i += 3) {
                starsPositions[i] = (Math.random() - 0.5) * 50;
                starsPositions[i + 1] = (Math.random() - 0.5) * 50;
                starsPositions[i + 2] = (Math.random() - 0.5) * 50;
            }
            starsGeometry.setAttribute('position', new THREE.BufferAttribute(starsPositions, 3));
            const starsMaterial = new THREE.PointsMaterial({ color: 0xffffff, size: 0.05 });
            const stars = new THREE.Points(starsGeometry, starsMaterial);
            scene.add(stars);

            // Add ambient light
            const ambientLight = new THREE.AmbientLight(0x404040, 0.8);
            scene.add(ambientLight);
            
            // Add directional light
            const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
            directionalLight.position.set(5, 10, 7);
            scene.add(directionalLight);
            
            // Add point lights for better 3D effect
            const pointLight1 = new THREE.PointLight(0xff6b6b, 0.5, 20);
            pointLight1.position.set(5, 5, 5);
            scene.add(pointLight1);
            
            const pointLight2 = new THREE.PointLight(0x6b9fff, 0.5, 20);
            pointLight2.position.set(-5, 5, -5);
            scene.add(pointLight2);

            camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
            camera.position.set(8, 8, 8);
            camera.lookAt(0, 0, 0);

            renderer = new THREE.WebGLRenderer({ 
                canvas: document.getElementById('gameCanvas'),
                antialias: true 
            });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(window.devicePixelRatio);
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;

            raycaster = new THREE.Raycaster();
            mouse = new THREE.Vector2();

            // Event listeners
            window.addEventListener('resize', onWindowResize);
            window.addEventListener('click', onClick);
            window.addEventListener('mousemove', onMouseMove);
            window.addEventListener('keydown', onKeyDown);
        }

        function createPieceMesh(number, position, isCorrect) {
            const group = new THREE.Group();
            
            // Main piece body
            const geometry = new THREE.BoxGeometry(1.6, 1.6, 0.3);
            const color = isCorrect ? new THREE.Color().setHSL(number / (gridSize * gridSize), 0.7, 0.5) : 
                                    new THREE.Color(0x666666);
            
            const material = new THREE.MeshPhongMaterial({ 
                color: color,
                shininess: 100,
                specular: 0x444444,
                emissive: isCorrect ? new THREE.Color(0x111111) : new THREE.Color(0x000000)
            });
            
            const mesh = new THREE.Mesh(geometry, material);
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            group.add(mesh);

            // Add border
            const borderGeometry = new THREE.EdgesGeometry(geometry);
            const borderMaterial = new THREE.LineBasicMaterial({ color: 0xffffff });
            const border = new THREE.LineSegments(borderGeometry, borderMaterial);
            group.add(border);

            // Add number text (simplified with small sphere indicators)
            if (isCorrect && number > 0) {
                const dotGeometry = new THREE.SphereGeometry(0.1, 16, 16);
                const dotMaterial = new THREE.MeshPhongMaterial({ color: 0xffffff, emissive: 0x333333 });
                
                // Create number pattern with dots
                const positions = getNumberPattern(number);
                positions.forEach(pos => {
                    const dot = new THREE.Mesh(dotGeometry, dotMaterial);
                    dot.position.set(pos.x, pos.y, 0.2);
                    group.add(dot);
                });
            }

            // Position the piece
            group.position.set(
                (position.x - (gridSize - 1) / 2) * 2,
                ((gridSize - 1) / 2 - position.y) * 2,
                0
            );

            // Add hover glow effect
            group.userData = {
                isCorrect: isCorrect,
                number: number,
                gridPosition: position,
                originalColor: color,
                hoverGlow: null
            };

            return group;
        }

        function getNumberPattern(number) {
            const patterns = {
                1: [{ x: 0, y: 0.3 }, { x: 0, y: 0 }, { x: 0, y: -0.3 }],
                2: [{ x: -0.2, y: 0.3 }, { x: 0.2, y: 0.3 }, { x: 0, y: 0 }, { x: -0.2, y: -0.3 }, { x: 0.2, y: -0.3 }],
                3: [{ x: -0.2, y: 0.3 }, { x: 0.2, y: 0.3 }, { x: 0, y: 0 }, { x: -0.2, y: -0.3 }, { x: 0.2, y: -0.3 }],
                4: [{ x: -0.2, y: 0.3 }, { x: 0.2, y: 0.3 }, { x: -0.2, y: -0.3 }, { x: 0.2, y: -0.3 }],
            };
            return patterns[number] || [{ x: 0, y: 0 }];
        }

        function createPuzzle() {
            // Clear old pieces
            pieceMeshes.forEach(mesh => scene.remove(mesh));
            pieceMeshes = [];

            // Create solved state
            const solvedPieces = [];
            for (let i = 0; i < gridSize * gridSize - 1; i++) {
                solvedPieces.push(i + 1);
            }
            solvedPieces.push(0); // 0 represents empty space

            // Shuffle pieces
            pieces = shuffleArray([...solvedPieces]);
            
            // Ensure puzzle is solvable
            while (!isSolvable(pieces, gridSize)) {
                pieces = shuffleArray([...solvedPieces]);
            }

            // Create 3D meshes
            pieces.forEach((number, index) => {
                const x = index % gridSize;
                const y = Math.floor(index / gridSize);
                
                if (number === 0) {
                    emptyPosition = { x, y };
                    // Create empty space marker
                    const emptyGeometry = new THREE.BoxGeometry(1.6, 1.6, 0.1);
                    const emptyMaterial = new THREE.MeshPhongMaterial({ 
                        color: 0x333333, 
                        transparent: true, 
                        opacity: 0.3,
                        emissive: 0x111111
                    });
                    const emptyMesh = new THREE.Mesh(emptyGeometry, emptyMaterial);
                    emptyMesh.position.set(
                        (x - (gridSize - 1) / 2) * 2,
                        ((gridSize - 1) / 2 - y) * 2,
                        -0.1
                    );
                    scene.add(emptyMesh);
                    pieceMeshes.push(emptyMesh);
                } else {
                    const isCorrect = number === (index + 1);
                    const piece = createPieceMesh(number, { x, y }, isCorrect);
                    scene.add(piece);
                    pieceMeshes.push(piece);
                }
            });

            // Reset game state
            moveCount = 0;
            timer = 0;
            gameStarted = false;
            gameCompleted = false;
            challengeFailed = false;
            updateUI();
            
            if (timerInterval) clearInterval(timerInterval);
            document.getElementById('timerBar').style.width = '100%';
        }

        function shuffleArray(array) {
            const newArray = [...array];
            for (let i = newArray.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
            }
            return newArray;
        }

        function isSolvable(puzzle, size) {
            let inversions = 0;
            const flatPuzzle = puzzle.filter(n => n !== 0);
            
            for (let i = 0; i < flatPuzzle.length - 1; i++) {
                for (let j = i + 1; j < flatPuzzle.length; j++) {
                    if (flatPuzzle[i] > flatPuzzle[j]) inversions++;
                }
            }
            
            if (size % 2 === 1) {
                return inversions % 2 === 0;
            } else {
                const emptyRowFromBottom = size - Math.floor(puzzle.indexOf(0) / size);
                return (inversions % 2 === 0) === (emptyRowFromBottom % 2 === 1);
            }
        }

        function movePiece(x, y) {
            if (gameCompleted || challengeFailed) return;

            const dx = Math.abs(x - emptyPosition.x);
            const dy = Math.abs(y - emptyPosition.y);
            
            if ((dx === 1 && dy === 0) || (dx === 0 && dy === 1)) {
                // Start timer on first move
                if (!gameStarted) {
                    gameStarted = true;
                    startTimer();
                }

                // Swap pieces
                const clickedIndex = y * gridSize + x;
                const emptyIndex = emptyPosition.y * gridSize + emptyPosition.x;
                
                [pieces[clickedIndex], pieces[emptyIndex]] = [pieces[emptyIndex], pieces[clickedIndex]];
                emptyPosition = { x, y };
                moveCount++;

                // Recreate puzzle
                createPuzzleFromState();
                updateUI();

                // Check win condition
                if (checkWin()) {
                    gameCompleted = true;
                    stopTimer();
                    showVictory();
                }

                // Check challenge
                if (challengeType && !challengeFailed) {
                    checkChallenge();
                }
            }
        }

        function createPuzzleFromState() {
            pieceMeshes.forEach(mesh => scene.remove(mesh));
            pieceMeshes = [];

            pieces.forEach((number, index) => {
                const x = index % gridSize;
                const y = Math.floor(index / gridSize);
                
                if (number === 0) {
                    emptyPosition = { x, y };
                    const emptyGeometry = new THREE.BoxGeometry(1.6, 1.6, 0.1);
                    const emptyMaterial = new THREE.MeshPhongMaterial({ 
                        color: 0x333333, 
                        transparent: true, 
                        opacity: 0.3,
                        emissive: 0x111111
                    });
                    const emptyMesh = new THREE.Mesh(emptyGeometry, emptyMaterial);
                    emptyMesh.position.set(
                        (x - (gridSize - 1) / 2) * 2,
                        ((gridSize - 1) / 2 - y) * 2,
                        -0.1
                    );
                    scene.add(emptyMesh);
                    pieceMeshes.push(emptyMesh);
                } else {
                    const isCorrect = number === (index + 1);
                    const piece = createPieceMesh(number, { x, y }, isCorrect);
                    scene.add(piece);
                    pieceMeshes.push(piece);
                }
            });
        }

        function checkWin() {
            for (let i = 0; i < pieces.length - 1; i++) {
                if (pieces[i] !== i + 1) return false;
            }
            return pieces[pieces.length - 1] === 0;
        }

        function checkChallenge() {
            if (challengeType === 'moves' || challengeType === 'both') {
                if (moveCount > challengeLimit) {
                    challengeFailed = true;
                    document.getElementById('challengeBadge').style.display = 'none';
                    showNotification('❌ Tantangan gagal! Terlalu banyak gerakan');
                }
            }
        }

        function startTimer() {
            if (timerInterval) return;
            timerInterval = setInterval(() => {
                timer++;
                updateUI();
                
                // Update timer bar
                if (challengeType === 'time' || challengeType === 'both') {
                    const timeLeft = Math.max(0, challengeLimit - timer);
                    const percentage = (timeLeft / challengeLimit) * 100;
                    document.getElementById('timerBar').style.width = percentage + '%';
                    
                    if (timeLeft <= 0 && !gameCompleted) {
                        challengeFailed = true;
                        document.getElementById('challengeBadge').style.display = 'none';
                        showNotification('⏰ Waktu habis! Tantangan gagal');
                    }
                }
            }, 1000);
        }

        function stopTimer() {
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
            }
        }

        function updateUI() {
            document.getElementById('moveCount').textContent = moveCount;
            document.getElementById('timerDisplay').textContent = timer + 's';
        }

        function showVictory() {
            const overlay = document.getElementById('victoryOverlay');
            document.getElementById('victoryMoves').textContent = moveCount;
            document.getElementById('victoryTime').textContent = timer + 's';
            
            let challengeText = '';
            if (challengeType && !challengeFailed) {
                challengeText = '🌟 Tantangan Berhasil!';
            } else if (challengeFailed) {
                challengeText = '😅 Tantangan Gagal, tapi Level Selesai!';
            }
            document.getElementById('challengeResult').textContent = challengeText;
            
            if (currentLevel < LEVELS.length - 1) {
                document.getElementById('nextLevelBtn').style.display = 'inline-block';
                document.getElementById('victoryTitle').textContent = '🎉 Level Complete!';
            } else {
                document.getElementById('nextLevelBtn').style.display = 'none';
                document.getElementById('victoryTitle').textContent = '🏆 Semua Level Selesai!';
            }
            
            overlay.style.display = 'flex';
            updateLevelDots();
        }

        function nextLevel() {
            document.getElementById('victoryOverlay').style.display = 'none';
            stopTimer();
            currentLevel++;
            loadLevel(currentLevel);
        }

        function loadLevel(levelIndex) {
            const level = LEVELS[levelIndex];
            gridSize = level.gridSize;
            challengeType = level.challenge;
            challengeLimit = level.challengeLimit;
            
            document.getElementById('levelTitle').textContent = '🌟 ' + level.name;
            
            // Show/hide challenge badge
            const badge = document.getElementById('challengeBadge');
            if (challengeType) {
                badge.style.display = 'block';
                document.getElementById('challengeLimit').textContent = 
                    challengeType === 'time' ? challengeLimit + ' detik' : 
                    challengeType === 'moves' ? challengeLimit + ' gerakan' : 
                    challengeLimit + ' detik & gerakan';
            } else {
                badge.style.display = 'none';
            }

            document.getElementById('timerBar').style.width = '100%';
            
            // Adjust camera for different grid sizes
            camera.position.set(gridSize * 2.5, gridSize * 2.5, gridSize * 2.5);
            camera.lookAt(0, 0, 0);
            
            createPuzzle();
            updateLevelDots();
        }

        function updateLevelDots() {
            const dotsContainer = document.getElementById('levelDots');
            let dotsHTML = '';
            for (let i = 0; i < LEVELS.length; i++) {
                let className = 'level-dot';
                if (i < currentLevel) className += ' completed';
                if (i === currentLevel) className += ' current';
                dotsHTML += `<div class="${className}"></div>`;
            }
            dotsContainer.innerHTML = dotsHTML;
        }

        function restartLevel() {
            document.getElementById('victoryOverlay').style.display = 'none';
            stopTimer();
            loadLevel(currentLevel);
        }

        function shufflePuzzle() {
            if (gameCompleted) return;
            restartLevel();
        }

        function changeView() {
            cameraAngle = (cameraAngle + 90) % 360;
            const angleRad = (cameraAngle * Math.PI) / 180;
            camera.position.set(
                Math.cos(angleRad) * gridSize * 2.5,
                gridSize * 2.5,
                Math.sin(angleRad) * gridSize * 2.5
            );
            camera.lookAt(0, 0, 0);
        }

        function showNotification(message) {
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background: rgba(0, 0, 0, 0.9);
                color: white;
                padding: 15px 25px;
                border-radius: 10px;
                z-index: 200;
                animation: slideIn 0.3s ease;
                border-left: 4px solid #ffd93d;
            `;
            notification.textContent = message;
            document.body.appendChild(notification);
            
            setTimeout(() => {
                notification.style.animation = 'slideOut 0.3s ease';
                setTimeout(() => notification.remove(), 300);
            }, 2000);
        }

        // Event Handlers
        function onClick(event) {
            if (gameCompleted || challengeFailed) return;
            
            mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
            mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
            
            raycaster.setFromCamera(mouse, camera);
            
            const intersects = raycaster.intersectObjects(pieceMeshes, true);
            
            if (intersects.length > 0) {
                let obj = intersects[0].object;
                // Traverse up to find the piece group
                while (obj && !obj.userData.gridPosition) {
                    obj = obj.parent;
                }
                
                if (obj && obj.userData.gridPosition) {
                    const pos = obj.userData.gridPosition;
                    movePiece(pos.x, pos.y);
                }
            }
        }

        function onMouseMove(event) {
            mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
            mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
        }

        function onKeyDown(event) {
            if (gameCompleted) return;
            
            const key = event.key.toLowerCase();
            let dx = 0, dy = 0;
            
            switch(key) {
                case 'arrowup':
                case 'w':
                    dy = -1;
                    break;
                case 'arrowdown':
                case 's':
                    dy = 1;
                    break;
                case 'arrowleft':
                case 'a':
                    dx = -1;
                    break;
                case 'arrowright':
                case 'd':
                    dx = 1;
                    break;
                case 'r':
                    if (event.ctrlKey) {
                        event.preventDefault();
                        restartLevel();
                    }
                    return;
            }
            
            const newX = emptyPosition.x + dx;
            const newY = emptyPosition.y + dy;
            
            if (newX >= 0 && newX < gridSize && newY >= 0 && newY < gridSize) {
                movePiece(newX, newY);
            }
        }

        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        // Animation loop
        function animate() {
            requestAnimationFrame(animate);
            
            // Rotate stars
            scene.children.forEach(child => {
                if (child instanceof THREE.Points) {
                    child.rotation.y += 0.0002;
                    child.rotation.x += 0.0001;
                }
            });
            
            // Hover effect
            raycaster.setFromCamera(mouse, camera);
            const intersects = raycaster.intersectObjects(pieceMeshes, true);
            
            pieceMeshes.forEach(mesh => {
                if (mesh.userData && mesh.userData.isCorrect) {
                    mesh.scale.set(1, 1, 1);
                }
            });
            
            if (intersects.length > 0) {
                let obj = intersects[0].object;
                while (obj && !obj.userData.gridPosition) {
                    obj = obj.parent;
                }
                if (obj && obj.userData.isCorrect && !gameCompleted) {
                    obj.scale.set(1.05, 1.05, 1.05);
                }
            }
            
            renderer.render(scene, camera);
        }

        // Add CSS animations
        const style = document.createElement('style');
        style.textContent = `
            @keyframes slideIn {
                from { transform: translateX(100px); opacity: 0; }
                to { transform: translateX(0); opacity: 1; }
            }
            @keyframes slideOut {
                from { transform: translateX(0); opacity: 1; }
                to { transform: translateX(100px); opacity: 0; }
            }
        `;
        document.head.appendChild(style);

        // Initialize game
        initThreeJS();
        loadLevel(0);
        animate();

        console.log('🧩 Puzzle 3D Adventure siap dimainkan!');
        console.log('🎮 Kontrol: Klik piece untuk menggerakkan, atau gunakan Arrow Keys/WASD');
        console.log('🌟 Selesaikan semua level dengan tantangan yang semakin sulit!');
    </script>
</body>
</html>
