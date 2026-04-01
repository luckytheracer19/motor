
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Turbo Racer AI</title>
    <style>
        body { margin: 0; background: #111; color: #0f0; font-family: sans-serif; text-align: center; overflow: hidden; }
        canvas { background: #333; border: 4px solid #555; display: block; margin: 10px auto; box-shadow: 0 0 20px #0f0; }
        .ui { position: absolute; top: 10px; left: 50%; transform: translateX(-50%); z-index: 10; }
    </style>
</head>
<body>
    <div class="ui">
        <h1>Turbo Racer</h1>
        <p>Use Left/Right Arrows | Score: <span id="score">0</span></p>
    </div>
    <canvas id="raceCanvas" width="400" height="600"></canvas>
    <script>
        const canvas = document.getElementById('raceCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        let score = 0, gameActive = true;
        let car = { x: 175, y: 500, w: 50, h: 80, speed: 5 };
        let obstacles = [];
        const keys = {};
        window.addEventListener('keydown', e => keys[e.code] = true);
        window.addEventListener('keyup', e => keys[e.code] = false);
        function spawn() { obstacles.push({ x: Math.random() * (canvas.width - 50), y: -100, w: 50, h: 80 }); }
        function update() {
            if (!gameActive) return;
            if (keys['ArrowLeft'] && car.x > 0) car.x -= car.speed;
            if (keys['ArrowRight'] && car.x < canvas.width - car.w) car.x += car.speed;
            obstacles.forEach((obs, i) => {
                obs.y += 7;
                if (car.x < obs.x + obs.w && car.x + car.w > obs.x && car.y < obs.y + obs.h && car.y + car.h > obs.y) {
                    gameActive = false; alert("Score: " + score); location.reload();
                }
                if (obs.y > canvas.height) { obstacles.splice(i, 1); score++; scoreEl.innerText = score; }
            });
            if (Math.random() < 0.02) spawn();
        }
        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "#00f"; ctx.fillRect(car.x, car.y, car.w, car.h);
            ctx.fillStyle = "#f00"; obstacles.forEach(obs => ctx.fillRect(obs.x, obs.y, obs.w, obs.h));
            update(); requestAnimationFrame(draw);
        }
        draw();
    </script>
</body>
</html>
