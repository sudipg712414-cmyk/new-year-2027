
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy New Year 2027</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  background: radial-gradient(circle at center, #102b62, #020718 85%);
  color: white;
  font-family: Georgia, serif;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow-x: hidden;
  padding: 20px 10px;
}

canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 650px;
  text-align: center;
  padding: 35px 15px;
  border: 1px solid rgba(255,215,0,.5);
  border-radius: 22px;
  background: rgba(3,15,45,.65);
  box-shadow: 0 0 35px rgba(255,190,0,.2);
}

.stars {
  color: #ffe58a;
  letter-spacing: 12px;
  font-size: 22px;
  margin-bottom: 18px;
}

h1 {
  font-size: clamp(35px, 9vw, 65px);
  font-style: italic;
  color: #ffdf75;
  text-shadow: 0 0 10px gold, 0 0 30px orange;
  animation: glow 2s infinite alternate;
}

.year {
  font-size: clamp(85px, 22vw, 145px);
  font-weight: bold;
  letter-spacing: 5px;
  background: linear-gradient(
    180deg, #fff7b0, #ffc000, #ff8c00
  );
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
  filter: drop-shadow(0 0 15px orange);
  margin: 5px 0;
}

.line {
  height: 2px;
  width: 75%;
  margin: 10px auto 20px;
  background: linear-gradient(90deg, transparent, gold, transparent);
}

.message {
  font-size: clamp(16px, 4vw, 21px);
  line-height: 1.8;
  color: #fff;
}

.highlight {
  color: #ffd700;
  font-weight: bold;
}

.dream {
  margin-top: 22px;
  color: #ffdc83;
  font-size: 18px;
  font-style: italic;
}

.signature {
  margin: 28px auto 18px;
  display: inline-block;
  padding: 12px 30px;
  border-radius: 30px;
  background: linear-gradient(90deg, #d48a00, #ffe18a, #d48a00);
  color: #301900;
  font-weight: bold;
  font-size: 19px;
}

button {
  display: block;
  margin: 15px auto 0;
  padding: 14px 28px;
  border: none;
  border-radius: 30px;
  background: #20c76a;
  color: white;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 0 20px #20c76a66;
}

button:active {
  transform: scale(.96);
}

.footer {
  font-size: 12px;
  color: #b6c9ee;
  margin-top: 20px;
}

@keyframes glow {
  from { text-shadow: 0 0 10px gold; }
  to { text-shadow: 0 0 30px orange, 0 0 50px gold; }
}
</style>
</head>

<body>

<canvas id="fireworks"></canvas>

<div class="card">

  <div class="stars">✦ ✧ ★ ✧ ✦</div>

  <h1>Happy New Year</h1>

  <div class="year">2027</div>

  <div class="line"></div>

  <div class="message">
    May this New Year bring<br>
    <span class="highlight">
      Happiness, Success & Good Health
    </span><br>
    to you and your family! ❤️
  </div>

  <div class="dream">
    Dream Big, Achieve More!<br>
    Keep Smiling & Keep Shining...
  </div>

  <div class="signature">
    With Love, Your Friend ❤️
  </div>

  <button onclick="shareWhatsApp()">
    💚 Share on WhatsApp
  </button>

  <div class="footer">
    ✨ A New Year • A New Beginning • New Dreams ✨
  </div>

</div>

<script>
const canvas = document.getElementById("fireworks");
const ctx = canvas.getContext("2d");

let particles = [];

function resizeCanvas() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}

resizeCanvas();
window.addEventListener("resize", resizeCanvas);

function createFirework(x, y) {
  const colors = [
    "#FFD700", "#FF3366", "#00FFFF",
    "#FF8C00", "#BA55D3", "#FFFFFF"
  ];

  const color = colors[
    Math.floor(Math.random() * colors.length)
  ];

  for (let i = 0; i < 75; i++) {
    const angle = Math.random() * Math.PI * 2;
    const speed = Math.random() * 4 + 1;

    particles.push({
      x: x,
      y: y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      life: 90,
      color: color,
      size: Math.random() * 2.5 + 1
    });
  }
}

function animate() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  if (Math.random() < 0.045) {
    createFirework(
      Math.random() * canvas.width,
      Math.random() * canvas.height * 0.65
    );
  }

  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i];

    p.x += p.vx;
    p.y += p.vy;
    p.vy += 0.025;
    p.life--;

    ctx.globalAlpha = Math.max(0, p.life / 90);
    ctx.fillStyle = p.color;

    ctx.beginPath();
    ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
    ctx.fill();

    if (p.life <= 0) {
      particles.splice(i, 1);
    }
  }

  ctx.globalAlpha = 1;
  requestAnimationFrame(animate);
}

animate();

// WhatsApp sharing
function shareWhatsApp() {
  const message =
    "🎆 Happy New Year 2027! ❤️\n\n" +
    "May this year bring Happiness, Success & Good Health!\n" +
    "Keep Smiling & Keep Shining! ✨\n\n";

  const url =
    "https://wa.me/?text=" +
    encodeURIComponent(message);

  window.open(url, "_blank");
}

// Initial fireworks
setTimeout(() => {
  createFirework(canvas.width * 0.25, canvas.height * 0.25);
  createFirework(canvas.width * 0.75, canvas.height * 0.3);
}, 500);

</script>

</body>
</html>
# new-year-2027