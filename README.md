
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Six Months of Aahan & Pavni</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #e8dff0;
  color: #654d78;
  font-family: Georgia, serif;
}

button {
  font-family: inherit;
  background: #b59acb;
  color: white;
  border: 2px solid #9679ae;
  border-radius: 10px;
  padding: 12px 20px;
  font-size: 16px;
  cursor: pointer;
  touch-action: none;
}

button:active {
  background: #9679ae;
}

#intro {
  min-height: 100dvh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 25px;
  text-align: center;
  background: linear-gradient(#e8dff0, #fff5df);
}

.intro-card {
  background: #fffaf1;
  border: 4px double #b59acb;
  border-radius: 24px;
  padding: 35px 25px;
  max-width: 450px;
  box-shadow: 0 10px 40px #8d72a32b;
}

h1 {
  font-size: 32px;
}

#game {
  display: none;
  max-width: 1100px;
  margin: auto;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px;
  background: #fff9ef;
  border-bottom: 2px solid #b59acb;
  gap: 10px;
}

#counter {
  font-size: 14px;
}

#viewport {
  width: 100%;
  height: 58dvh;
  overflow: hidden;
  background: #9ca88b;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  image-rendering: pixelated;
}

#hint {
  padding: 12px;
  text-align: center;
  background: #fff9ef;
  min-height: 45px;
  font-size: 14px;
}

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 35px;
  padding: 12px;
  user-select: none;
}

.dpad {
  display: grid;
  grid-template-columns: repeat(3, 48px);
  grid-template-rows: repeat(2, 45px);
  gap: 5px;
}

.dpad button {
  padding: 0;
  font-size: 22px;
}

.up {
  grid-column: 2;
}

.left {
  grid-row: 2;
  grid-column: 1;
}

.down {
  grid-row: 2;
  grid-column: 2;
}

.right {
  grid-row: 2;
  grid-column: 3;
}

#room {
  display: none;
  position: fixed;
  inset: 0;
  background: #40334ec9;
  z-index: 20;
  overflow-y: auto;
  padding: 20px 12px;
}

.room-card {
  background: #fffaf1;
  border: 4px double #b59acb;
  border-radius: 20px;
  max-width: 650px;
  margin: 15px auto;
  padding: 20px;
  text-align: center;
}

#roomIcon {
  font-size: 45px;
}

#photo {
  width: 100%;
  margin: 20px 0;
}

.memory-placeholder {
  background: #eee4f4;
  border: 2px dashed #b59acb;
  padding: 30px 15px;
  border-radius: 15px;
}

.memory-gallery {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.memory-card {
  background: #f4eaf9;
  border: 2px solid #c9b4da;
  border-radius: 12px;
  overflow: hidden;
  text-align: center;
}

.memory-card summary {
  cursor: pointer;
  padding: 18px;
  font-weight: bold;
}

.memory-content {
  padding: 0 12px 15px;
}

.memory-content img,
.memory-content video {
  display: block;
  width: 100%;
  max-height: 500px;
  object-fit: contain;
  border-radius: 10px;
  background: #e8dff0;
}

.memory-content p {
  line-height: 1.6;
  font-size: 16px;
}

.love-letter {
  background: #fff8e8;
  border: 4px double #b59acb;
  border-radius: 18px;
  padding: 24px 18px;
  margin-top: 30px;
  line-height: 1.8;
}

.love-letter img {
  display: block;
  width: 100%;
  max-width: 300px;
  margin: 20px auto;
  border: 5px solid #d8c4e8;
  border-radius: 12px;
}

.letter-text {
  text-align: left;
  font-size: 17px;
}

.flowers {
  font-size: 23px;
  letter-spacing: 4px;
}

#toast {
  display: none;
  position: fixed;
  bottom: 25px;
  left: 50%;
  transform: translateX(-50%);
  width: max-content;
  max-width: 90%;
  background: #654d78;
  color: white;
  padding: 14px 20px;
  border-radius: 12px;
  z-index: 100;
  text-align: center;
}

.back {
  background: #e5d8ee;
  color: #654d78;
  margin-top: 12px;
}

.media-error {
  padding: 15px;
  color: #8b4c4c;
  font-size: 14px;
}
</style>
</head>

<body>

<div id="intro">
  <div class="intro-card">
    <div class="flowers">🌻 ♡ 🌻</div>
    <p>15 JUNE • 15 DECEMBER</p>

    <h1>Six Months of<br>Aahan & Pavni</h1>

    <p>A little town filled with our memories.</p>

    <p>Explore our favourite places, collect seven memories and find your way to Aahan's Heart.</p>

    <button onclick="startGame()">Begin adventure ♡</button>
  </div>
</div>

<div id="game">
  <header>
    <strong>Our Little Town ♡</strong>
    <span id="counter">🌻 0 / 7 memories</span>
  </header>

  <div id="viewport">
    <canvas id="world"></canvas>
  </div>

  <div id="hint">Explore the town!</div>

  <div class="controls">
    <div class="dpad">
      <button class="up" data-dir="up">↑</button>
      <button class="left" data-dir="left">←</button>
      <button class="down" data-dir="down">↓</button>
      <button class="right" data-dir="right">→</button>
    </div>

    <button onclick="enterPlace()">Enter ♡</button>
  </div>
</div>

<div id="room">
  <div class="room-card">
    <div id="roomIcon"></div>
    <h2 id="roomTitle"></h2>
    <p id="roomText"></p>

    <div id="photo"></div>

    <button id="collect" onclick="collectMemory()">
      Collect memory 🌻
    </button>

    <br>

    <button class="back" onclick="leavePlace()">
      Back to town
    </button>
  </div>
</div>

<div id="toast"></div>

<script>

const canvas = document.getElementById("world");
const ctx = canvas.getContext("2d");

const map = new Image();

const W = 1648;
const H = 928;

let ready = false;
let playing = false;
let currentPlace = null;

const player = {
  x: 830,
  y: 890,
  direction: "up",
  moving: false
};

const places = [
  {
    name: "Icecream Factory",
    icon: "🍦",
    x: 250,
    y: 530,
    file: "icecream.jpeg",
    caption: "i miss being here it was so fun also we kissed for the first time so magical"
  },
  {
    name: "Echoes Cafe",
    icon: "🍣",
    x: 620,
    y: 530,
    file: "echoes.jpeg",
    caption: "well go here soon again for the sushi it was soooo yum"
  },
  {
    name: "Cinema",
    icon: "🎬",
    x: 1060,
    y: 520,
    file: "cinema.jpeg",
    caption: "the odyssey is my fav film of all time"
  },
  {
    name: "Pavni's Shop",
    icon: "🎀",
    x: 1415,
    y: 535,
    file: "shop.jpeg",
    caption: "coming here just to see you for 5 minutes was alwayss so cute"
  },
  {
    name: "Manish Mart",
    icon: "🛒",
    x: 460,
    y: 725,
    file: "mart.mp4",
    caption: "stop rem thr video we recorded and never did anything ab it 🤣"
  },
  {
    name: "College",
    icon: "📚",
    x: 1190,
    y: 725,
    file: "college.jpeg",
    caption: "i loved being at your college it was so fun baby"
  },
  {
    name: "KFC",
    icon: "🍗",
    x: 250,
    y: 890,
    file: "kfc.jpeg",
    caption: "i miss that dog also this picture is so cute"
  },
  {
    name: "Aahan's Heart",
    icon: "❤️",
    x: 830,
    y: 245,
    final: true
  }
];

const obstacles = [
  [135,320,220,195],
  [500,315,225,190],
  [940,315,245,185],
  [1300,320,240,195],
  [330,535,255,170],
  [1060,530,255,175],
  [125,700,225,165],
  [730,560,205,150],
  [625,735,130,60],
  [915,735,115,60],
  [435,835,320,93],
  [910,835,330,93],
  [0,200,765,95],
  [900,200,748,95],
  [710,65,245,170],
  [380,310,105,155],
  [1190,380,100,115]
];

let visited = new Set();

try {
  const saved = JSON.parse(
    localStorage.getItem("ourTownMemories") || "[]"
  );

  visited = new Set(
    saved.filter(name =>
      places.some(p => !p.final && p.name === name)
    )
  );
} catch (e) {}

const keys = {};

map.onload = function() {
  ready = true;
};

map.onerror = function() {
  showToast("Cannot find town.png");
};

map.src = "town.png";

function resize() {
  const viewport = document.getElementById("viewport");

  canvas.width = viewport.clientWidth;
  canvas.height = viewport.clientHeight;

  ctx.imageSmoothingEnabled = false;
}

window.addEventListener("resize", resize);

function startGame() {
  if (!ready) {
    showToast("The town is still loading.");
    return;
  }

  document.getElementById("intro").style.display = "none";
  document.getElementById("game").style.display = "block";

  playing = true;

  resize();
  updateCounter();
}

function updateCounter() {
  document.getElementById("counter").textContent =
    "🌻 " + visited.size + " / 7 memories";
}

function blocked(x, y) {
  if (visited.size < 7 && y < 370) return true;

  if (x < 95 || x > 1550 || y < 235 || y > 910) {
    return true;
  }

  return obstacles.some(([a,b,w,h]) =>
    x > a-6 &&
    x < a+w+6 &&
    y > b-4 &&
    y < b+h+4
  );
}

function nearby() {
  let closest = null;
  let distance = 75;

  for (const p of places) {
    const d = Math.hypot(player.x-p.x, player.y-p.y);

    if (d < distance) {
      closest = p;
      distance = d;
    }
  }

  return closest;
}

function drawCharacter(time) {
  const x = Math.round(player.x);
  const y = Math.round(player.y);

  const step = player.moving
    ? Math.floor(time / 130) % 2
    : 0;

  ctx.fillStyle = "#00000030";
  ctx.beginPath();
  ctx.ellipse(x, y+2, 14, 5, 0, 0, Math.PI*2);
  ctx.fill();

  ctx.fillStyle = "#60402d";
  ctx.fillRect(x-12, y-43, 24, 23);
  ctx.fillRect(x-14, y-35, 28, 15);

  ctx.fillStyle = "#f1c7a6";
  ctx.fillRect(x-8, y-35, 16, 14);

  ctx.fillStyle = "#684731";
  ctx.fillRect(x-10, y-43, 20, 9);

  if (player.direction === "up") {
    ctx.fillRect(x-10, y-36, 20, 15);
  } else {
    ctx.fillStyle = "#49332e";
    ctx.fillRect(x-5, y-30, 2, 3);
    ctx.fillRect(x+3, y-30, 2, 3);
  }

  ctx.fillStyle = "#c4a5dd";
  ctx.fillRect(x+5, y-44, 10, 5);

  ctx.fillStyle = "#b59acb";
  ctx.fillRect(x-8, y-21, 16, 10);
  ctx.fillRect(x-12, y-12, 24, 8);

  ctx.fillStyle = "#f1c7a6";
  ctx.fillRect(x-13, y-20, 4, 9);
  ctx.fillRect(x+9, y-20, 4, 9);

  ctx.fillStyle = "#644d79";
  ctx.fillRect(x-8, y-4-step*2, 6, 5);
  ctx.fillRect(x+2, y-4+step*2, 6, 5);
}

function draw(time) {
  if (!ready || !playing) return;

  const scale = canvas.width < 700 ? 0.78 : 0.95;

  const viewW = canvas.width / scale;
  const viewH = canvas.height / scale;

  const cameraX = Math.max(
    0,
    Math.min(player.x-viewW/2, W-viewW)
  );

  const cameraY = Math.max(
    0,
    Math.min(player.y-viewH/2, H-viewH)
  );

  ctx.clearRect(0,0,canvas.width,canvas.height);

  ctx.save();
  ctx.scale(scale,scale);
  ctx.translate(-cameraX,-cameraY);

  ctx.drawImage(map,0,0,W,H);

  for (const p of places) {
    ctx.textAlign = "center";
    ctx.font = "26px Georgia";

    if (p.final) {
      ctx.fillText(
        visited.size === 7 ? "❤️" : "🔒",
        p.x,
        p.y-15
      );
    } else {
      ctx.fillStyle = "#fff5c4";

      ctx.fillText(
        visited.has(p.name) ? "🌻" : "✦",
        p.x,
        p.y-12
      );
    }
  }

  if (visited.size < 7) {
    ctx.fillStyle = "#8c719e";
    ctx.fillRect(780,345,100,14);
    ctx.font = "25px Georgia";
    ctx.fillText("🔒",830,340);
  }

  drawCharacter(time);

  ctx.restore();

  const p = nearby();

  document.getElementById("hint").textContent = p
    ? p.icon + " " + p.name + " • Press Enter"
    : visited.size === 7
      ? "Aahan's Heart is unlocked! Head north ♡"
      : "Explore the town and collect memories 🌻";
}

let lastTime = 0;

function loop(time) {
  const dt = Math.min((time-lastTime)/1000,0.05);

  lastTime = time;

  if (playing && !currentPlace) {
    let dx = 0;
    let dy = 0;

    if (keys.up) dy -= 1;
    if (keys.down) dy += 1;
    if (keys.left) dx -= 1;
    if (keys.right) dx += 1;

    player.moving = !!(dx || dy);

    if (dx < 0) player.direction = "left";
    if (dx > 0) player.direction = "right";
    if (dy < 0) player.direction = "up";
    if (dy > 0) player.direction = "down";

    if (dx || dy) {
      const length = Math.hypot(dx,dy);
      const speed = 185;

      const nx = player.x + dx/length*speed*dt;
      const ny = player.y + dy/length*speed*dt;

      if (!blocked(nx,player.y)) player.x = nx;
      if (!blocked(player.x,ny)) player.y = ny;
    }
  }

  draw(time);
  requestAnimationFrame(loop);
}

requestAnimationFrame(loop);

function enterPlace() {
  if (!playing || currentPlace) return;

  const p = nearby();

  if (!p) {
    showToast("Move closer to a location!");
    return;
  }

  if (p.final && visited.size < 7) {
    showToast("Collect all seven memories first!");
    return;
  }

  currentPlace = p;

  Object.keys(keys).forEach(k => keys[k] = false);

  document.getElementById("roomIcon").textContent = p.icon;
  document.getElementById("roomTitle").textContent = p.name;

  const collect = document.getElementById("collect");
  const photo = document.getElementById("photo");

  photo.innerHTML = "";

  if (p.final) {
    document.getElementById("roomText").textContent =
      "Happy six months, Pavni! ♡";

    collect.style.display = "none";

    showGallery();

  } else {
    document.getElementById("roomText").textContent =
      "A little piece of our story.";

    photo.innerHTML = `
      <div class="memory-placeholder">
        <div style="font-size:50px">🌻</div>
        <h3>A memory of us</h3>
        <p>Collect this memory to discover it inside Aahan's Heart.</p>
      </div>
    `;

    collect.style.display = "inline-block";

    collect.textContent = visited.has(p.name)
      ? "Memory collected ♡"
      : "Collect memory 🌻";

    collect.disabled = visited.has(p.name);
  }

  const room = document.getElementById("room");

  room.style.display = "block";
  room.scrollTop = 0;
}

function collectMemory() {
  if (!currentPlace || currentPlace.final) return;

  if (visited.has(currentPlace.name)) return;

  visited.add(currentPlace.name);

  try {
    localStorage.setItem(
      "ourTownMemories",
      JSON.stringify([...visited])
    );
  } catch (e) {}

  updateCounter();

  document.getElementById("collect").textContent =
    "Memory collected ♡";

  document.getElementById("collect").disabled = true;

  if (visited.size === 7) {
    showToast("Aahan's Heart is now unlocked! ❤️");
  } else {
    showToast("Memory collected! 🌻");
  }
}

function showGallery() {
  const area = document.getElementById("photo");

  area.innerHTML = `
    <div class="flowers">🌻 ♡ 🌻</div>
    <h2>Our little memories</h2>
    <p>Tap each place to relive our memories.</p>
    <div id="gallery" class="memory-gallery"></div>
  `;

  const gallery = document.getElementById("gallery");

  places.filter(p => !p.final).forEach(p => {
    const card = document.createElement("details");

    card.className = "memory-card";

    const heading = document.createElement("summary");

    heading.textContent = p.icon + " " + p.name;

    const content = document.createElement("div");

    content.className = "memory-content";

    let media;

    if (p.file.endsWith(".mp4")) {
      media = document.createElement("video");
      media.controls = true;
      media.playsInline = true;
      media.preload = "metadata";
    } else {
      media = document.createElement("img");
      media.alt = p.name;
    }

    media.src = p.file;

    media.addEventListener("error", function() {
      const error = document.createElement("p");
      error.className = "media-error";
      error.textContent = "Could not load " + p.file;
      content.appendChild(error);
    }, {once:true});

    const caption = document.createElement("p");
    caption.textContent = p.caption;

    content.appendChild(media);
    content.appendChild(caption);

    card.appendChild(heading);
    card.appendChild(content);

    card.addEventListener("toggle", function() {
      if (!card.open && media.tagName === "VIDEO") {
        media.pause();
      }
    });

    gallery.appendChild(card);
  });

  const letter = document.createElement("div");

  letter.className = "love-letter";

  letter.innerHTML = `
    <div class="flowers">🌻 ♡ 🌻</div>

    <h2>My baby ♡</h2>

    <img src="pavni.jpeg" alt="Pavni">

    <div class="letter-text">

      <p>Baby,</p>

      <p>You are the owner of my heart</p>

      <p>You own me my heart my life everything</p>

      <p>These 6 months have been the most magical experience of my life and now I finally know what love is and love is you baby.</p>

      <p>I never imagined loving someone so much I Never realised I am capable of loving anyone so much until I found you and my life is now better than ever</p>

      <p>Youre my everything and I love you so</p>

      <p>Yours forever</p>

      <p>Aahan</p>

    </div>

    <div class="flowers">🌻 ♡ 🌻</div>

    <h2>Happy six months ♡</h2>

    <p>15.06.2026 • 15.12.2026</p>
  `;

  const portrait = letter.querySelector("img");

  portrait.onerror = function() {
    const error = document.createElement("p");
    error.className = "media-error";
    error.textContent = "Could not load pavni.jpeg";
    portrait.replaceWith(error);
  };

  area.appendChild(letter);
}

function leavePlace() {
  document.querySelectorAll("#photo video").forEach(v => {
    v.pause();
  });

  currentPlace = null;

  document.getElementById("room").style.display = "none";
}

let toastTimer;

function showToast(message) {
  const toast = document.getElementById("toast");

  toast.textContent = message;
  toast.style.display = "block";

  clearTimeout(toastTimer);

  toastTimer = setTimeout(function() {
    toast.style.display = "none";
  },2600);
}

const keyboard = {
  arrowup: "up",
  arrowdown: "down",
  arrowleft: "left",
  arrowright: "right",
  w: "up",
  a: "left",
  s: "down",
  d: "right"
};

window.addEventListener("keydown",function(e) {
  const key = e.key.toLowerCase();

  if (keyboard[key] && playing && !currentPlace) {
    e.preventDefault();
    keys[keyboard[key]] = true;
  }

  if (key === "enter" && !currentPlace && playing) {
    e.preventDefault();
    enterPlace();
  }

  if (key === "escape") {
    leavePlace();
  }
});

window.addEventListener("keyup",function(e) {
  const key = e.key.toLowerCase();

  if (keyboard[key]) {
    keys[keyboard[key]] = false;
  }
});

document.querySelectorAll("[data-dir]").forEach(button => {
  const direction = button.dataset.dir;

  button.addEventListener("pointerdown",function(e) {
    e.preventDefault();
    button.setPointerCapture(e.pointerId);
    keys[direction] = true;
  });

  ["pointerup","pointercancel","lostpointercapture"].forEach(event => {
    button.addEventListener(event,function() {
      keys[direction] = false;
    });
  });
});

window.addEventListener("blur",function() {
  Object.keys(keys).forEach(k => keys[k] = false);
});

</script>

</body>
</html>
