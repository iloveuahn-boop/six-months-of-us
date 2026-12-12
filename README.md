
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<title>Six Months of Aahan & Pavni</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #f9eedb;
  color: #694e49;
  font-family: Georgia, serif;
  text-align: center;
  overscroll-behavior: none;
}

button {
  font: bold 16px Georgia, serif;
  color: #694e49;
  background: #f4c2ce;
  border: 2px solid #a6757e;
  border-radius: 10px;
  padding: 13px 20px;
  box-shadow: 0 4px #a6757e;
  cursor: pointer;
  touch-action: manipulation;
}

button:active {
  transform: translateY(3px);
  box-shadow: none;
}

#intro {
  position: fixed;
  inset: 0;
  background: url('town.png') center/cover;
  display: grid;
  place-items: center;
  padding: 20px;
  z-index: 20;
}

.welcome {
  background: #fff5e7f5;
  border: 4px double #a97c71;
  border-radius: 18px;
  padding: 30px 22px;
  width: min(390px, 100%);
  box-shadow: 0 8px 35px #49332b66;
}

h1 {
  font-size: 32px;
  line-height: 1.2;
}

.small {
  font-size: 13px;
  letter-spacing: 2px;
}

#game {
  display: none;
  max-width: 900px;
  margin: auto;
}

header {
  padding: 10px;
  background: #fff5e7;
  border-bottom: 2px solid #c3a18d;
}

header h3 {
  margin: 3px;
}

#counter {
  margin: 6px;
  font-size: 14px;
}

#viewport {
  position: relative;
  width: 100%;
  height: min(57dvh, 550px);
  overflow: hidden;
  background: #b7cb98;
  border-bottom: 3px solid #977a66;
  touch-action: none;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  image-rendering: pixelated;
}

#hint {
  min-height: 20px;
  font-size: 14px;
  margin: 10px;
}

.controls {
  display: flex;
  align-items: center;
  justify-content: space-around;
  padding: 6px 12px 16px;
  user-select: none;
}

.dpad {
  display: grid;
  grid-template-columns: repeat(3, 48px);
  gap: 5px;
}

.dpad button {
  width: 48px;
  height: 48px;
  padding: 0;
  background: #fff1dc;
  border-color: #ad947e;
  box-shadow: 0 3px #ad947e;
  font-size: 23px;
  touch-action: none;
}

#interact {
  width: 88px;
  height: 88px;
  border-radius: 50%;
  padding: 0;
}

#room {
  display: none;
  position: fixed;
  inset: 0;
  overflow: auto;
  background: #f8ead9;
  padding: 24px 16px;
  z-index: 30;
}

.room-card {
  max-width: 440px;
  margin: 15px auto;
  background: #fff8eb;
  border: 4px double #b68d7d;
  border-radius: 14px;
  padding: 22px;
}

.photo-frame {
  min-height: 180px;
  background: #efdfcc;
  border: 8px solid #bd967b;
  display: grid;
  place-items: center;
  margin: 20px 0;
  padding: 12px;
}

.photo-frame img {
  max-width: 100%;
}

#toast {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: #694e49;
  color: white;
  padding: 12px 18px;
  border-radius: 10px;
  z-index: 50;
  display: none;
  width: max-content;
  max-width: 90%;
}
</style>
</head>

<body>

<div id="intro">
  <div class="welcome">
    <div style="font-size:38px">🌻</div>
    <p class="small">15 JUNE — 15 DECEMBER</p>
    <h1>Six Months of<br>Aahan & Pavni</h1>
    <p>A little town filled with our memories.</p>
    <button onclick="startGame()">
      ♡ Begin adventure
    </button>
    <p class="small">MADE WITH LOVE</p>
  </div>
</div>

<div id="game">
  <header>
    <h3>Our Little Town ♡</h3>
    <p id="counter">🌻 0 / 7 memories</p>
  </header>

  <div id="viewport">
    <canvas id="world"></canvas>
  </div>

  <p id="hint">Explore the town!</p>

  <div class="controls">
    <div class="dpad">
      <span></span>
      <button data-dir="up">▲</button>
      <span></span>
      <button data-dir="left">◀</button>
      <button data-dir="down">▼</button>
      <button data-dir="right">▶</button>
    </div>

    <button id="interact" onclick="enterPlace()">
      ♡<br>Enter
    </button>
  </div>
</div>

<div id="room">
  <div class="room-card">
    <div id="roomIcon" style="font-size:42px"></div>
    <h1 id="roomTitle"></h1>
    <p id="roomText"></p>

    <div class="photo-frame" id="photo">
      Our photograph goes here ♡
    </div>

    <button id="collect" onclick="collectMemory()">
      🌻 Collect memory
    </button>
  </div>

  <button onclick="leavePlace()">
    ← Back to town
  </button>
</div>

<div id="toast"></div>

<script>
const canvas = document.getElementById("world");
const ctx = canvas.getContext("2d");
const map = new Image();

const W = 1536;
const H = 1024;

let ready = false;
let playing = false;
let currentPlace = null;

const player = {
  x: 768,
  y: 840,
  direction: "down",
  moving: false
};

const places = [
  {
    name: "Icecream Factory",
    icon: "🍦",
    x: 190, y: 454,
    text: "A little scoop of happiness.",
    photo: "icecream.jpg"
  },
  {
    name: "Echoes Cafe",
    icon: "🍣",
    x: 490, y: 355,
    text: "A cozy little sushi date.",
    photo: "echoes.jpg"
  },
  {
    name: "Cinema",
    icon: "🎬",
    x: 1025, y: 290,
    text: "A little moment from our movie dates.",
    photo: "cinema.jpg"
  },
  {
    name: "Pavni's Shop",
    icon: "🎀",
    x: 1360, y: 410,
    text: "A special little corner of our town.",
    photo: "shop.jpg"
  },
  {
    name: "Manish Mart",
    icon: "🛒",
    x: 310, y: 706,
    text: "Even ordinary places hold memories.",
    photo: "mart.jpg"
  },
  {
    name: "College",
    icon: "📚",
    x: 1140, y: 600,
    text: "Another chapter of our story.",
    photo: "college.jpg"
  },
  {
    name: "KFC",
    icon: "🍗",
    x: 230, y: 920,
    text: "Good food and good company.",
    photo: "kfc.jpg"
  },
  {
    name: "Aahan's Heart",
    icon: "💗",
    x: 1340, y: 866,
    text: "Happy six months, Pavni!",
    photo: "heart.jpg",
    final: true
  }
];

const obstacles = [
  [50,145,280,290],
  [350,25,290,245],
  [875,20,290,250],
  [1210,100,290,290],
  [75,480,380,205],
  [1010,310,260,275],
  [55,715,310,185],
  [1200,465,295,380],
  [650,415,235,210],
  [450,760,180,95],
  [910,760,180,95],
  [410,945,285,79],
  [840,945,330,79]
];

let visited = new Set();

try {
  visited = new Set(
    JSON.parse(localStorage.getItem("anniversaryMemories") || "[]")
  );
} catch(e) {}

const keys = {};

function resize() {
  const viewport = document.getElementById("viewport");
  canvas.width = viewport.clientWidth || 360;
  canvas.height = viewport.clientHeight || 450;
  ctx.imageSmoothingEnabled = false;
}

window.addEventListener("resize", resize);

map.onload = () => {
  ready = true;
};

map.onerror = () => {
  showToast("Could not load town.png. Check the filename.");
};

map.src = "town.png";

function updateCounter() {
  document.getElementById("counter").textContent =
    "🌻 " + visited.size + " / 7 memories";
}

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

function blocked(x,y) {
  return obstacles.some(([a,b,w,h]) =>
    x > a-7 && x < a+w+7 &&
    y > b-5 && y < b+h+5
  );
}

function nearby() {
  return places.find(p =>
    Math.hypot(player.x-p.x, player.y-p.y) < 85
  );
}

function drawCharacter(x,y,time) {
  ctx.save();
  ctx.translate(Math.round(x),Math.round(y));

  const bob = player.moving ?
    Math.floor(Math.sin(time/100)*2) : 0;

  ctx.fillStyle = "#594b4544";
  ctx.beginPath();
  ctx.ellipse(0,2,14,5,0,0,Math.PI*2);
  ctx.fill();

  ctx.translate(0,bob);

  function pixel(a,b,w,h,color) {
    ctx.fillStyle=color;
    ctx.fillRect(a*2,b*2,w*2,h*2);
  }

  // Hair outline
  pixel(-5,-21,10,2,"#62453e");
  pixel(-7,-19,14,10,"#62453e");
  pixel(-8,-15,3,10,"#62453e");
  pixel(5,-15,3,10,"#62453e");

  // Hair highlights
  pixel(-5,-19,10,3,"#9a7057");
  pixel(-6,-16,3,7,"#9a7057");
  pixel(4,-16,3,7,"#9a7057");

  // Face
  pixel(-4,-16,8,8,"#ffdbbb");
  pixel(-5,-14,10,5,"#ffdbbb");

  // Eyes and cheeks
  if(player.direction !== "up") {
    pixel(-3,-13,1,2,"#533b36");
    pixel(2,-13,1,2,"#533b36");
    pixel(-4,-10,2,1,"#e8a0a6");
    pixel(2,-10,2,1,"#e8a0a6");
    pixel(-1,-9,2,1,"#bc7e79");
  } else {
    pixel(-5,-17,10,9,"#9a7057");
  }

  // Pink bow
  pixel(3,-22,4,4,"#b9758a");
  pixel(4,-21,2,2,"#ffc7d8");

  // Dress
  pixel(-4,-8,8,5,"#a86e83");
  pixel(-6,-4,12,5,"#a86e83");
  pixel(-3,-7,6,4,"#f6bbd0");
  pixel(-5,-3,10,3,"#f6bbd0");
  pixel(-3,-6,6,2,"#fff1df");

  // Hands
  pixel(-6,-7,2,4,"#ffdbbb");
  pixel(4,-7,2,4,"#ffdbbb");

  // Animated feet
  const step = player.moving ?
    Math.floor(time/130)%2 : 0;

  pixel(-4,1-step,3,3,"#79584d");
  pixel(1,step,3,3,"#79584d");

  ctx.restore();
}

function draw(time) {
  const scale = canvas.width < 600 ? 0.82 : 0.95;

  const viewW = canvas.width/scale;
  const viewH = canvas.height/scale;

  const cameraX = Math.max(0,
    Math.min(W-viewW,player.x-viewW/2));

  const cameraY = Math.max(0,
    Math.min(H-viewH,player.y-viewH/2));

  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.save();
  ctx.scale(scale,scale);
  ctx.translate(-cameraX,-cameraY);

  ctx.drawImage(map,0,0,W,H);

  places.forEach(p => {
    const float = Math.sin(time/450+p.x)*4;

    ctx.font = "23px serif";
    ctx.textAlign = "center";

    const symbol = p.final
      ? (visited.size >= 7 ? "💗" : "🔒")
      : (visited.has(p.name) ? "🌻" : "✦");

    ctx.fillStyle = "#fff5dc";
    ctx.fillText(symbol,p.x,p.y-10+float);
  });

  // Floating petals
  for(let i=0;i<18;i++) {
    const x=(i*173+time/55)%W;
    const y=(i*97+time/85)%H;

    ctx.fillStyle="#f4b5ca";
    ctx.fillRect(x,y,4,3);
    ctx.fillStyle="#ffe3eb";
    ctx.fillRect(x+1,y-1,2,2);
  }

  drawCharacter(player.x,player.y,time);
  ctx.restore();

  const p=nearby();

  document.getElementById("hint").textContent =
    p ? "♡ Enter " + p.name :
    "Walk towards a sparkling doorway";
}

let previousTime = 0;

function loop(time) {
  const dt=Math.min((time-previousTime)/1000,0.05);
  previousTime=time;

  if(playing && ready && !currentPlace) {
    let dx=0,dy=0;

    if(keys.up) dy--;
    if(keys.down) dy++;
    if(keys.left) dx--;
    if(keys.right) dx++;

    player.moving=!!(dx||dy);

    if(dx<0) player.direction="left";
    if(dx>0) player.direction="right";
    if(dy<0) player.direction="up";
    if(dy>0) player.direction="down";

    const length=Math.hypot(dx,dy)||1;
    const speed=190;

    const nx=Math.max(15,Math.min(W-15,
      player.x+dx/length*speed*dt));

    const ny=Math.max(30,Math.min(H-15,
      player.y+dy/length*speed*dt));

    if(!blocked(nx,player.y)) player.x=nx;
    if(!blocked(player.x,ny)) player.y=ny;

    draw(time);
  }

  requestAnimationFrame(loop);
}

function enterPlace() {
  const p=nearby();

  if(!p) {
    showToast("Walk closer to a doorway ♡");
    return;
  }

  if(p.final && visited.size<7) {
    showToast("Collect all seven sunflowers first!");
    return;
  }

  currentPlace=p;

  Object.keys(keys).forEach(k=>keys[k]=false);

  document.getElementById("roomTitle").textContent=p.name;
  document.getElementById("roomIcon").textContent=p.icon;
  document.getElementById("roomText").textContent=p.text;

  const frame=document.getElementById("photo");
  frame.textContent="Our photograph goes here ♡";

  const img=new Image();

  img.onload=()=>{
    if(currentPlace===p) {
      frame.replaceChildren(img);
    }
  };

  img.src=p.photo;

  const collect=document.getElementById("collect");

  collect.style.display=p.final?"none":"inline-block";
  collect.textContent=visited.has(p.name)
    ?"🌻 Memory collected"
    :"🌻 Collect memory";

  document.getElementById("room").style.display="block";
}

function collectMemory() {
  if(!currentPlace || currentPlace.final) return;

  if(!visited.has(currentPlace.name)) {
    visited.add(currentPlace.name);

    try {
      localStorage.setItem(
        "anniversaryMemories",
        JSON.stringify([...visited])
      );
    } catch(e) {}

    updateCounter();

    showToast(
      visited.size===7
      ?"Aahan's Heart is now unlocked! ♡"
      :"You collected a sunflower! 🌻"
    );
  }

  document.getElementById("collect").textContent=
    "🌻 Memory collected";
}

function leavePlace() {
  currentPlace=null;
  document.getElementById("room").style.display="none";
}

let toastTimer;

function showToast(message) {
  const toast=document.getElementById("toast");
  toast.textContent=message;
  toast.style.display="block";

  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>{
    toast.style.display="none";
  },2600);
}

const keyMap={
  ArrowUp:"up",w:"up",
  ArrowDown:"down",s:"down",
  ArrowLeft:"left",a:"left",
  ArrowRight:"right",d:"right"
};

window.addEventListener("keydown",e=>{
  const key=keyMap[e.key];

  if(key && playing && !currentPlace) {
    e.preventDefault();
    keys[key]=true;
  }

  if(e.key==="Enter" && playing && !currentPlace) {
    enterPlace();
  }

  if(e.key==="Escape" && currentPlace) {
    leavePlace();
  }
});

window.addEventListener("keyup",e=>{
  if(keyMap[e.key]) keys[keyMap[e.key]]=false;
});

document.querySelectorAll("[data-dir]").forEach(button=>{
  const dir=button.dataset.dir;

  button.addEventListener("pointerdown",e=>{
    e.preventDefault();
    button.setPointerCapture(e.pointerId);
    keys[dir]=true;
  });

  ["pointerup","pointercancel","lostpointercapture"]
    .forEach(event=>{
      button.addEventListener(event,()=>{
        keys[dir]=false;
      });
    });
});

window.addEventListener("blur",()=>{
  Object.keys(keys).forEach(k=>keys[k]=false);
});

requestAnimationFrame(loop);
</script>

</body>
</html>
