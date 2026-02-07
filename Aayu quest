<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>The Secret Quest</title>
    <style>
        body { margin: 0; overflow: hidden; background: #e7dcc3; font-family: 'Georgia', serif; touch-action: none; }
        canvas { display: block; }
        
        /* The Sealed Scroll */
        #scroll-container { 
            position: absolute; top: 20%; left: 50%; transform: translateX(-50%);
            width: 85%; max-width: 400px; display: none; flex-direction: column;
            align-items: center; z-index: 20;
        }

        #sealed-icon {
            font-size: 80px; cursor: pointer; filter: drop-shadow(0 5px 15px rgba(0,0,0,0.3));
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        #quest-unfurl {
            background: #f4e4bc; border: 5px double #5d4037; padding: 25px;
            border-radius: 5px; display: none; text-align: center;
            box-shadow: 0 0 40px rgba(0,0,0,0.4);
        }

        #quest-title { color: #b91c1c; font-size: 22px; font-weight: bold; margin-bottom: 15px; border-bottom: 2px solid #5d4037; padding-bottom: 5px; }
        #quest-body { color: #3e2723; font-size: 18px; line-height: 1.6; font-style: italic; }
        #tap-hint { color: #b91c1c; font-size: 14px; margin-top: 10px; font-weight: bold; }

        .controls { position: absolute; bottom: 20px; width: 100%; display: flex; justify-content: center; z-index: 10; }
        button { padding: 10px 20px; border-radius: 20px; border: 2px solid #5d4037; background: #f4e4bc; font-weight: bold; }
    </style>
</head>
<body>
    <div id="scroll-container">
        <div id="sealed-icon" onclick="openScroll()">📜</div>
        <div id="tap-hint">Tap to Unroll</div>
        
        <div id="quest-unfurl">
            <div id="quest-title">QUEST: THE LOVER'S JOURNEY</div>
            <div id="quest-body">
                "Brave traveler, you have climbed the floating peaks to find your companion. <br><br>
                But the journey has just begun. Will you accept a new side-quest? <br><br>
                <b>Goal:</b> A Valentine's date with me.<br>
                <b>Reward:</b> My heart and a lifetime of happiness.<br><br>
                Will you be my Valentine?"
            </div>
            <button onclick="location.reload()" style="margin-top:20px">Accept Quest</button>
        </div>
    </div>

    <div class="controls">
        <button onclick="location.reload()">Restart Journey</button>
    </div>

    <canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scrollContainer = document.getElementById('scroll-container');
const sealedIcon = document.getElementById('sealed-icon');
const tapHint = document.getElementById('tap-hint');
const questUnfurl = document.getElementById('quest-unfurl');

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let gameOver = false, cameraY = 0, frame = 0, hearts = [];

const player = {
    x: canvas.width / 2 - 20, y: canvas.height - 150,
    w: 40, h: 35, dy: 0, jumpPower: -16, gravity: 0.6, grounded: false
};

let platforms = [];
function init() {
    platforms.push({ x: 0, y: canvas.height - 40, w: canvas.width, h: 80 });
    for(let i=1; i < 15; i++) {
        platforms.push({
            x: 40 + Math.random() * (canvas.width - 120),
            y: canvas.height - (i * 140) - 100,
            w: 80, h: 12
        });
    }
}
init();

const orangeCat = { x: platforms[platforms.length-1].x + 20, y: platforms[platforms.length-1].y - 45 };

window.addEventListener('touchstart', e => {
    if(gameOver) return;
    const tX = e.touches[0].clientX;
    const tY = e.touches[0].clientY;
    if (tY < canvas.height * 0.5 && player.grounded) {
        player.dy = player.jumpPower; player.grounded = false;
    } else if (tY >= canvas.height * 0.5) {
        player.x += (tX < canvas.width / 2) ? -45 : 45;
    }
});

function openScroll() {
    sealedIcon.style.display = 'none';
    tapHint.style.display = 'none';
    questUnfurl.style.display = 'block';
    spawnHeart(player.x + 20, player.y);
}

function spawnHeart(x, y) {
    for(let i=0; i<20; i++) {
        hearts.push({ x, y, dx: (Math.random()-0.5)*10, dy: (Math.random()-0.5)*10, size: Math.random()*25+10 });
    }
}

function drawHearts() {
    hearts.forEach((h, i) => {
        h.x += h.dx; h.y += h.dy; h.dy += 0.1;
        ctx.font = h.size + "px serif";
        ctx.fillText("❤️", h.x, h.y - cameraY);
        if(h.y > cameraY + canvas.height) hearts.splice(i, 1);
    });
}

function drawCat(x, y, color, isPlayer) {
    let dY = y - cameraY;
    ctx.save();
    ctx.translate(x + 20, dY + 20);
    ctx.fillStyle = color;
    ctx.beginPath(); ctx.ellipse(0, 0, 20, 15, 0, 0, Math.PI*2); ctx.fill();
    ctx.beginPath(); 
    ctx.moveTo(-15, -10); ctx.lineTo(-18, -25); ctx.lineTo(-5, -10);
    ctx.moveTo(15, -10); ctx.lineTo(18, -25); ctx.lineTo(5, -10);
    ctx.fill();
    ctx.fillStyle = "white"; 
    if(isPlayer) { ctx.fillRect(-10, -5, 5, 5); ctx.fillRect(5, -5, 5, 5); }
    else { ctx.strokeStyle = "#7c2d12"; ctx.lineWidth = 2; ctx.beginPath(); 
           ctx.moveTo(-10, 0); ctx.lineTo(-4, -3); ctx.moveTo(10, 0); ctx.lineTo(4, -3); ctx.stroke(); }
    ctx.restore();
}

function update() {
    if(gameOver) return;
    frame++;
    player.dy += player.gravity;
    player.y += player.dy;

    let targetCameraY = player.y - canvas.height * 0.6;
    cameraY += (targetCameraY - cameraY) * 0.08;

    player.grounded = false;
    platforms.forEach(p => {
        if (player.dy > 0 && player.x + player.w > p.x && player.x < p.x + p.w &&
            player.y + player.h > p.y && player.y + player.h < p.y + p.h + player.dy + 6) {
            player.dy = 0; player.y = p.y - player.h; player.grounded = true;
        }
    });

    if(Math.hypot(player.x - orangeCat.x, player.y - orangeCat.y) < 45) {
        gameOver = true;
        scrollContainer.style.display = 'flex';
    }
    if(player.x < -20) player.x = canvas.width;
    if(player.x > canvas.width) player.x = -20;
}

function draw() {
    ctx.fillStyle = "#e7dcc3";
    ctx.fillRect(0,0,canvas.width, canvas.height);
    ctx.fillStyle = "rgba(185, 28, 28, 0.1)";
    ctx.beginPath(); ctx.arc(canvas.width*0.5, 200 - cameraY*0.1, 80, 0, Math.PI*2); ctx.fill();
    drawHearts();
    ctx.fillStyle = '#3e2723'; 
    platforms.forEach(p => { ctx.beginPath(); ctx.roundRect(p.x, p.y - cameraY, p.w, p.h, 5); ctx.fill(); });
    drawCat(orangeCat.x, orangeCat.y, '#fb923c', false);
    drawCat(player.x, player.y, '#333', true);
    requestAnimationFrame(draw);
    update();
}
draw();
</script>
</body>
</html>
