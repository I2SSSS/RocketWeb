<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rocket League HTML</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            font-family: 'Arial Black', Arial, sans-serif;
            color: white;
            overflow: hidden;
        }
        #gameContainer {
            position: relative;
        }
        #gameCanvas {
            border: 4px solid #fff;
            border-radius: 8px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            background: #2d5016;
            display: block;
        }
        .menu-screen {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.9);
            padding: 60px 80px;
            border-radius: 20px;
            text-align: center;
            border: 4px solid #f39c12;
            box-shadow: 0 0 50px rgba(243, 156, 18, 0.5);
            min-width: 400px;
        }
        .menu-screen h1 {
            font-size: 64px;
            margin: 0 0 20px 0;
            color: #f39c12;
            text-shadow: 3px 3px 10px rgba(0,0,0,0.8);
        }
        .menu-screen h2 {
            font-size: 36px;
            margin: 0 0 30px 0;
            color: #f39c12;
        }
        .menu-screen p {
            font-size: 18px;
            margin: 20px 0;
            color: #ddd;
        }
        .menu-screen button {
            background: linear-gradient(135deg, #f39c12, #e67e22);
            border: none;
            color: white;
            font-size: 28px;
            font-weight: bold;
            padding: 15px 50px;
            border-radius: 10px;
            cursor: pointer;
            margin: 10px;
            box-shadow: 0 5px 20px rgba(243, 156, 18, 0.4);
            transition: all 0.3s;
            display: inline-block;
        }
        .menu-screen button:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 30px rgba(243, 156, 18, 0.6);
        }
        .key-binding {
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .key-binding span {
            font-size: 18px;
        }
        .key-button {
            background: #3498db;
            padding: 10px 20px;
            border-radius: 5px;
            font-size: 16px;
            min-width: 100px;
            cursor: pointer;
            border: 2px solid #2980b9;
        }
        .key-button.recording {
            background: #e74c3c;
            animation: pulse 1s infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }
        .back-button {
            background: linear-gradient(135deg, #95a5a6, #7f8c8d);
            font-size: 20px;
            padding: 10px 30px;
        }
        #score {
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 48px;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.7);
            z-index: 10;
        }
        #controls {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            text-align: center;
            background: rgba(0,0,0,0.5);
            padding: 10px 20px;
            border-radius: 8px;
            font-size: 14px;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>
    <div id="gameContainer">
        <!-- Menu Principal -->
        <div id="mainMenu" class="menu-screen">
            <h1>🚗 ROCKET LEAGUE 🚗</h1>
            <p>Marque des buts avec ta voiture !</p>
            <button onclick="startGame()">JOUER</button>
            <button onclick="showSettings()">⚙️ PARAMÈTRES</button>
        </div>

        <!-- Menu Paramètres -->
        <div id="settingsMenu" class="menu-screen hidden">
            <h2>⚙️ PARAMÈTRES</h2>
            <div class="key-binding">
                <span>Avancer :</span>
                <div class="key-button" onclick="recordKey('forward')" id="key-forward">↑</div>
            </div>
            <div class="key-binding">
                <span>Reculer :</span>
                <div class="key-button" onclick="recordKey('backward')" id="key-backward">↓</div>
            </div>
            <div class="key-binding">
                <span>Tourner gauche :</span>
                <div class="key-button" onclick="recordKey('left')" id="key-left">←</div>
            </div>
            <div class="key-binding">
                <span>Tourner droite :</span>
                <div class="key-button" onclick="recordKey('right')" id="key-right">→</div>
            </div>
            <div class="key-binding">
                <span>Boost :</span>
                <div class="key-button" onclick="recordKey('boost')" id="key-boost">ESPACE</div>
            </div>
            <button class="back-button" onclick="showMainMenu()">← RETOUR</button>
        </div>

        <div id="score" class="hidden">🔵 0 - 0 🔴</div>
        <canvas id="gameCanvas" width="900" height="600"></canvas>
        <div id="controls" class="hidden">
            Appuyez sur ÉCHAP pour le menu
        </div>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreDisplay = document.getElementById('score');
        const mainMenu = document.getElementById('mainMenu');
        const settingsMenu = document.getElementById('settingsMenu');
        const controls = document.getElementById('controls');

        let gameStarted = false;
        let blueScore = 0;
        let redScore = 0;
        let goalScored = false;
        let recordingKey = null;

        // Configuration des touches par défaut (corrigées)
        let keyBindings = {
            forward: 'ArrowUp',
            backward: 'ArrowDown',
            left: 'ArrowLeft',
            right: 'ArrowRight',
            boost: ' '
        };

        // Affichage des touches
        const keyDisplays = {
            'ArrowUp': '↑',
            'ArrowDown': '↓',
            'ArrowLeft': '←',
            'ArrowRight': '→',
            ' ': 'ESPACE'
        };

        // Voiture du joueur
        const car = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            width: 50,
            height: 30,
            angle: Math.PI,
            speed: 0,
            maxSpeed: 7,
            acceleration: 0.25,
            friction: 0.96,
            turnSpeed: 0.06,
            boosting: false,
            boost: 100,
            maxBoost: 100,
            boostDrain: 0.8,
            boostRecharge: 0.3
        };

        // Ballon
        const ball = {
            x: canvas.width / 2,
            y: canvas.height / 2,
            radius: 20,
            vx: 0,
            vy: 0,
            friction: 0.985,
            bounceFactor: 0.75
        };

        // Buts
        const goals = {
            blue: { x: 0, y: canvas.height / 2 - 80, width: 15, height: 160 },
            red: { x: canvas.width - 15, y: canvas.height / 2 - 80, width: 15, height: 160 }
        };

        // Contrôles
        const keys = {};
        
        window.addEventListener('keydown', (e) => {
            if (recordingKey) {
                e.preventDefault();
                keyBindings[recordingKey] = e.key;
                updateKeyDisplay(recordingKey);
                document.getElementById(`key-${recordingKey}`).classList.remove('recording');
                recordingKey = null;
                return;
            }

            keys[e.key] = true;
            if ((e.key === 'r' || e.key === 'R') && gameStarted) resetGame();
            if (e.key === 'Escape' && gameStarted) {
                gameStarted = false;
                showMainMenu();
            }
        });
        
        window.addEventListener('keyup', (e) => {
            keys[e.key] = false;
        });

        function showMainMenu() {
            mainMenu.classList.remove('hidden');
            settingsMenu.classList.add('hidden');
            scoreDisplay.classList.add('hidden');
            controls.classList.add('hidden');
        }

        function showSettings() {
            mainMenu.classList.add('hidden');
            settingsMenu.classList.remove('hidden');
        }

        function recordKey(action) {
            recordingKey = action;
            document.getElementById(`key-${action}`).classList.add('recording');
            document.getElementById(`key-${action}`).textContent = '...';
        }

        function updateKeyDisplay(action) {
            const key = keyBindings[action];
            const display = keyDisplays[key] || key.toUpperCase();
            document.getElementById(`key-${action}`).textContent = display;
        }

        function startGame() {
            gameStarted = true;
            mainMenu.classList.add('hidden');
            settingsMenu.classList.add('hidden');
            scoreDisplay.classList.remove('hidden');
            controls.classList.remove('hidden');
            resetGame();
            gameLoop();
        }

        function resetGame() {
            car.x = canvas.width / 2;
            car.y = canvas.height / 2;
            car.angle = Math.PI;
            car.speed = 0;
            car.boost = 100;
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.vx = 0;
            ball.vy = 0;
            goalScored = false;
        }

        function resetAfterGoal() {
            goalScored = true;
            setTimeout(() => {
                car.x = canvas.width / 2;
                car.y = canvas.height / 2;
                car.angle = Math.PI;
                car.speed = 0;
                car.boost = 100;
                ball.x = canvas.width / 2;
                ball.y = canvas.height / 2;
                ball.vx = (Math.random() - 0.5) * 3;
                ball.vy = (Math.random() - 0.5) * 3;
                goalScored = false;
            }, 1500);
        }

        function updateCar() {
            car.boosting = false;

            // Avancer
            if (keys[keyBindings.forward]) {
                car.speed += car.acceleration;
            }
            // Reculer
            if (keys[keyBindings.backward]) {
                car.speed -= car.acceleration * 0.7;
            }

            // Boost (seulement si on a du boost)
            if (keys[keyBindings.boost] && keys[keyBindings.forward] && car.boost > 0) {
                car.speed += car.acceleration * 1.5;
                car.boosting = true;
                car.boost -= car.boostDrain;
                if (car.boost < 0) car.boost = 0;
            } else {
                // Recharge du boost
                car.boost += car.boostRecharge;
                if (car.boost > car.maxBoost) car.boost = car.maxBoost;
            }

            // Tourner (la direction dépend de si on avance ou recule)
            const turnDirection = car.speed >= 0 ? 1 : -1;
            if (keys[keyBindings.left]) {
                car.angle -= car.turnSpeed * (Math.abs(car.speed) / car.maxSpeed + 0.3) * turnDirection;
            }
            if (keys[keyBindings.right]) {
                car.angle += car.turnSpeed * (Math.abs(car.speed) / car.maxSpeed + 0.3) * turnDirection;
            }

            car.speed = Math.max(-car.maxSpeed * 0.6, Math.min(car.maxSpeed, car.speed));
            car.speed *= car.friction;

            car.x += Math.cos(car.angle) * car.speed;
            car.y += Math.sin(car.angle) * car.speed;

            const margin = 30;
            if (car.x < margin) car.x = margin;
            if (car.x > canvas.width - margin) car.x = canvas.width - margin;
            if (car.y < margin) car.y = margin;
            if (car.y > canvas.height - margin) car.y = canvas.height - margin;
        }

        function updateBall() {
            if (goalScored) return;

            ball.x += ball.vx;
            ball.y += ball.vy;

            ball.vx *= ball.friction;
            ball.vy *= ball.friction;

            if (ball.y - ball.radius < 10) {
                ball.y = ball.radius + 10;
                ball.vy *= -ball.bounceFactor;
            }
            if (ball.y + ball.radius > canvas.height - 10) {
                ball.y = canvas.height - ball.radius - 10;
                ball.vy *= -ball.bounceFactor;
            }

            if (ball.x - ball.radius < 10) {
                if (ball.y < goals.blue.y || ball.y > goals.blue.y + goals.blue.height) {
                    ball.x = ball.radius + 10;
                    ball.vx *= -ball.bounceFactor;
                } else {
                    if (!goalScored && ball.x < 5) {
                        redScore++;
                        updateScore();
                        resetAfterGoal();
                    }
                }
            }

            if (ball.x + ball.radius > canvas.width - 10) {
                if (ball.y < goals.red.y || ball.y > goals.red.y + goals.red.height) {
                    ball.x = canvas.width - ball.radius - 10;
                    ball.vx *= -ball.bounceFactor;
                } else {
                    if (!goalScored && ball.x > canvas.width - 5) {
                        blueScore++;
                        updateScore();
                        resetAfterGoal();
                    }
                }
            }
        }

        function checkCarBallCollision() {
            const dx = ball.x - car.x;
            const dy = ball.y - car.y;
            const distance = Math.sqrt(dx * dx + dy * dy);

            if (distance < ball.radius + 20) {
                const angle = Math.atan2(dy, dx);
                const force = Math.abs(car.speed) * 1.2;
                
                ball.vx = Math.cos(angle) * force * 0.7 + Math.cos(car.angle) * car.speed * 0.8;
                ball.vy = Math.sin(angle) * force * 0.7 + Math.sin(car.angle) * car.speed * 0.8;

                const overlap = ball.radius + 20 - distance;
                ball.x += Math.cos(angle) * (overlap + 2);
                ball.y += Math.sin(angle) * (overlap + 2);
            }
        }

        function updateScore() {
            scoreDisplay.textContent = `🔵 ${blueScore} - ${redScore} 🔴`;
        }

        function drawField() {
            ctx.fillStyle = '#2d5016';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.strokeStyle = 'rgba(255, 255, 255, 0.6)';
            ctx.lineWidth = 3;

            ctx.beginPath();
            ctx.moveTo(canvas.width / 2, 10);
            ctx.lineTo(canvas.width / 2, canvas.height - 10);
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(canvas.width / 2, canvas.height / 2, 60, 0, Math.PI * 2);
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(canvas.width / 2, canvas.height / 2, 5, 0, Math.PI * 2);
            ctx.fillStyle = 'white';
            ctx.fill();

            ctx.lineWidth = 4;
            ctx.strokeStyle = 'white';
            ctx.strokeRect(10, 10, canvas.width - 20, canvas.height - 20);
        }

        function drawGoals() {
            ctx.fillStyle = '#3498db';
            ctx.fillRect(goals.blue.x, goals.blue.y, goals.blue.width, goals.blue.height);
            ctx.strokeStyle = 'white';
            ctx.lineWidth = 3;
            ctx.strokeRect(goals.blue.x, goals.blue.y, goals.blue.width, goals.blue.height);

            ctx.fillStyle = '#e74c3c';
            ctx.fillRect(goals.red.x, goals.red.y, goals.red.width, goals.red.height);
            ctx.strokeRect(goals.red.x, goals.red.y, goals.red.width, goals.red.height);
        }

        function drawCar() {
            ctx.save();
            ctx.translate(car.x, car.y);
            ctx.rotate(car.angle);

            ctx.fillStyle = 'rgba(0, 0, 0, 0.3)';
            ctx.fillRect(-car.width / 2 + 2, -car.height / 2 + 2, car.width, car.height);

            ctx.fillStyle = '#3498db';
            ctx.fillRect(-car.width / 2, -car.height / 2, car.width, car.height);

            ctx.fillStyle = '#2980b9';
            ctx.fillRect(car.width / 4, -car.height / 2, car.width / 4, car.height);

            ctx.fillStyle = '#34495e';
            ctx.fillRect(0, -car.height / 4, car.width / 3, car.height / 2);

            ctx.fillStyle = '#e74c3c';
            ctx.fillRect(-car.width / 2 - 5, -car.height / 3, 5, car.height / 1.5);

            ctx.fillStyle = '#2c3e50';
            ctx.fillRect(-car.width / 3, -car.height / 2 - 5, 10, 5);
            ctx.fillRect(-car.width / 3, car.height / 2, 10, 5);
            ctx.fillRect(car.width / 3 - 10, -car.height / 2 - 5, 10, 5);
            ctx.fillRect(car.width / 3 - 10, car.height / 2, 10, 5);

            if (car.boosting) {
                ctx.fillStyle = '#f39c12';
                ctx.beginPath();
                ctx.moveTo(-car.width / 2 - 5, 0);
                ctx.lineTo(-car.width / 2 - 20, -8);
                ctx.lineTo(-car.width / 2 - 20, 8);
                ctx.closePath();
                ctx.fill();

                ctx.fillStyle = '#e67e22';
                ctx.beginPath();
                ctx.moveTo(-car.width / 2 - 5, 0);
                ctx.lineTo(-car.width / 2 - 15, -5);
                ctx.lineTo(-car.width / 2 - 15, 5);
                ctx.closePath();
                ctx.fill();
            }

            ctx.restore();
        }

        function drawBall() {
            ctx.fillStyle = 'rgba(0, 0, 0, 0.25)';
            ctx.beginPath();
            ctx.ellipse(ball.x + 3, ball.y + 3, ball.radius, ball.radius * 0.4, 0, 0, Math.PI * 2);
            ctx.fill();

            const gradient = ctx.createRadialGradient(
                ball.x - 6, ball.y - 6, 3,
                ball.x, ball.y, ball.radius
            );
            gradient.addColorStop(0, '#ffffff');
            gradient.addColorStop(0.4, '#f0f0f0');
            gradient.addColorStop(1, '#999');
            
            ctx.fillStyle = gradient;
            ctx.beginPath();
            ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
            ctx.fill();

            ctx.strokeStyle = '#333';
            ctx.lineWidth = 2;
            for (let i = 0; i < 6; i++) {
                const angle = (i * Math.PI) / 3;
                ctx.beginPath();
                ctx.moveTo(ball.x, ball.y);
                ctx.lineTo(
                    ball.x + Math.cos(angle) * ball.radius,
                    ball.y + Math.sin(angle) * ball.radius
                );
                ctx.stroke();
            }
        }

        function drawBoostBar() {
            const barWidth = 200;
            const barHeight = 25;
            const barX = canvas.width / 2 - barWidth / 2;
            const barY = canvas.height - 40;

            // Fond de la barre
            ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
            ctx.fillRect(barX - 5, barY - 5, barWidth + 10, barHeight + 10);

            // Bordure
            ctx.strokeStyle = 'white';
            ctx.lineWidth = 2;
            ctx.strokeRect(barX - 5, barY - 5, barWidth + 10, barHeight + 10);

            // Barre de boost (couleur selon le niveau)
            const boostPercent = car.boost / car.maxBoost;
            let boostColor;
            if (boostPercent > 0.6) {
                boostColor = '#2ecc71'; // Vert
            } else if (boostPercent > 0.3) {
                boostColor = '#f39c12'; // Orange
            } else {
                boostColor = '#e74c3c'; // Rouge
            }

            ctx.fillStyle = boostColor;
            ctx.fillRect(barX, barY, barWidth * boostPercent, barHeight);

            // Texte BOOST
            ctx.fillStyle = 'white';
            ctx.font = 'bold 14px Arial';
            ctx.textAlign = 'center';
            ctx.fillText('BOOST', canvas.width / 2, barY - 10);

            // Pourcentage
            ctx.fillStyle = 'white';
            ctx.font = 'bold 12px Arial';
            ctx.fillText(Math.round(car.boost) + '%', canvas.width / 2, barY + 18);
        }

        function gameLoop() {
            if (!gameStarted) return;

            updateCar();
            updateBall();
            checkCarBallCollision();

            ctx.clearRect(0, 0, canvas.width, canvas.height);
            drawField();
            drawGoals();
            drawBall();
            drawCar();
            drawBoostBar();

            requestAnimationFrame(gameLoop);
        }
    </script>
</body>
</html>
