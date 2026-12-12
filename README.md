
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Six Months of Aahan & Pavni</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #e9e2f2;
  color: #51435e;
  font-family: Georgia, serif;
  text-align: center;
  overscroll-behavior: none;
}

button {
  font: bold 16px Georgia, serif;
  background: #cbb5e1;
  color: #51435e;
  border: 2px solid #827095;
  border-radius: 9px;
  padding: 12px 20px;
  box-shadow: 0 4px #827095;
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
  background: #fff8edf5;
  border: 4px double #827095;
  border-radius: 15px;
  padding: 28px;
  max-width: 370px;
  box-shadow: 0 8px 30px #0005;
}

h1 { font-size: 30px; }

#game {
  display: none;
  max-width: 950px;
  margin: auto;
}

header {
  padding: 10px;
  background: #fff8ed;
  border-bottom: 2px solid #827095;
}

header h3 { margin: 3px; }
#counter { margin: 6px; }

#viewport {
  height: min(58dvh, 550px);
  width: 100%;
  overflow: hidden;
  background: #829767;
  touch-action: none;
}

canvas {
  width: 100%;
  height: 100%;
  display: block;
  image-rendering: pixelated;
}

#hint {
  font-size: 14px;
  min-height: 20px;
  margin: 10px;
}

.controls {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 5px 12px 15px;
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
  font-size: 23px;
  touch-action: none;
}

#enter {
  width: 85px;
  height: 85px;
  border-radius: 50%;
  padding: 0;
}

#room {
  display: none;
  position: fixed;
  inset: 0;
  overflow: auto;
  padding: 25px 15px;
  background: #e9e2f2;
  z-index: 30;
}

.room-card {
  background: #fff8ed;
  border: 4px double #827095;
  border-radius: 14px;
  max-width: 440px;
  margin: 15px auto;
  padding: 24px;
}

#photo {
  min-height: 180px;
  background: #e2d5eb;
  border: 7px solid #a38eb5;
  margin: 20px 0;
  padding: 10px;
  display: grid;
  place-items: center;
}

#photo img {
  max-width: 100%;
}

#toast {
  display: none;
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: #51435e;
  color: white;
  padding: 12px 20px;
  border-radius: 10px;
  width: max-content;
  max-width: 90%;
  z-index: 50;
}
</style>
</head>


<style>
.memory-gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  width: 100%;
}
.memory-card {
  background: #fff9ef;
  border: 2px solid #c8b3db;
  border-radius: 12px;
  padding: 12px;
  cursor: pointer;
  color: #624b76;
  font-family: Georgia, serif;
}
.memory-card img, .memory-card video {
  width: 100%;
  border-radius: 8px;
  margin-top: 10px;
}
.memory-card p {
  font-size: 14px;
  line-height: 1.5;
}
.love-letter {
  background: #fffaf0;
  border: 3px double #b49acb;
  border-radius: 15px;
  padding: 22px;
  margin-top: 25px;
  color: #654c79;
  line-height: 1.8;
  text-align: center;
  width: 100%;
  box-sizing: border-box;
}
.love-letter img {
  width: 85%;
  max-width: 280px;
  border: 5px solid #d8c4e8;
  border-radius: 12px;
}
</style>

<script>
const anniversaryMemories = [
  ["🍦 Icecream Factory", "icecream.jpeg",
  "i miss being here it was so fun also we kissed for the first time so magical"],

  ["🍣 Echoes Cafe", "echoes.jpeg",
  "well go here soon again for the sushi it was soooo yum"],

  ["🎬 Cinema", "cinema.jpeg",
  "the odyssey is my fav film of all time"],

  ["🎀 Pavni's Shop", "shop.jpeg",
  "coming here just to see you for 5 minutes was alwayss so cute"],

  ["🛒 Manish Mart", "mart.mp4",
  "stop rem thr video we recorded and never did anything ab it 🤣"],

  ["📚 College", "college.jpeg",
  "i loved being at your college it was so fun baby"],

  ["🍗 KFC", "kfc.jpeg",
  "i miss that dog also this picture is so cute"]
];

function showAnniversaryGallery() {
  const area = document.getElementById("photo");

  area.innerHTML = `
    <h2>Our little memories ♡</h2>
    <p>Tap each memory to open it.</p>
    <div class="memory-gallery"></div>

    <div class="love-letter">
      <div>🌻 ♡ 🌻 ♡ 🌻</div>
      <h2>My baby ♡</h2>
      <img src="pavni.jpeg" alt="Pavni">

      <p>Baby,</p>

      <p>You are the owner of my heart</p>

      <p>You own me my heart my life everything</p>

      <p>These 6 months have been the most magical experience of my life and now I finally know what love is and love is you baby.</p>

      <p>I never imagined loving someone so much I Never realised I am capable of loving anyone so much until I found you and my life is now better than ever</p>

      <p>Youre my everything and I love you so</p>

      <p>Yours forever</p>
      <p>Aahan</p>

      <h3>Happy six months ♡</h3>
      <div>15.06.2026 — 15.12.2026</div>
      <div>🌻 ♡ 🌻 ♡ 🌻</div>
    </div>
  `;

  const gallery = area.querySelector(".memory-gallery");

  anniversaryMemories.forEach(([name, file, caption]) => {
    const card = document.createElement("details");
    card.className = "memory-card";

    const media = file.endsWith(".mp4")
      ? `<video src="${file}" controls playsinline preload="none"></video>`
      : `<img src="${file}" loading="lazy" alt="${name}">`;

    card.innerHTML = `
      <summary>${name}</summary>
      ${media}
      <p>${caption}</p>
    `;

    gallery.appendChild(card);
  });
}

enterPlace = function() {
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

  document.getElementById("roomTitle").textContent = p.name;
  document.getElementById("roomIcon").textContent = p.icon;

  const photo = document.getElementById("photo");
  const collect = document.getElementById("collect");

  if (p.final) {
    document.getElementById("roomText").textContent =
      "Happy six months, Pavni!";

    collect.style.display = "none";
    showAnniversaryGallery();
  } else {
    document.getElementById("roomText").textContent = p.text;

    photo.innerHTML = `
      <div style="padding:25px;text-align:center;">
        <div style="font-size:50px;">🌻</div>
        <p>A little memory of us</p>
        <small>Discover this memory inside Aahan's Heart.</small>
      </div>
    `;

    collect.style.display = "inline-block";
    collect.textContent = visited.has(p.name)
      ? "Memory collected ♡"
      : "Collect memory 🌻";
  }

  document.getElementById("room").style.display = "block";
};

const previousLeavePlace = leavePlace;

leavePlace = function() {
  document.querySelectorAll("#photo video").forEach(v => v.pause());
  previousLeavePlace();
};
</script>
<body>

<div id="intro">
  <div class="welcome">
    <div style="font-size:40px">🌻</div>
    <p>15 JUNE • 15 DECEMBER</p>
    <h1>Six Months of<br>Aahan & Pavni</h1>
    <p>A little town filled with our memories.</p>
    <button onclick="startGame()">Begin adventure ♡</button>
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

    <button id="enter" onclick="enterPlace()">
      ♡<br>Enter
    </button>
  </div>
</div>

<div id="room">
  <div class="room-card">
    <div id="roomIcon" style="font-size:45px"></div>
    <h1 id="roomTitle"></h1>
    <p id="roomText"></p>

    <div id="photo">Our photograph goes here ♡</div>

    <button id="collect" onclick="collectMemory()">
      🌻 Collect memory
    </button>
  </div>

  <button onclick="leavePlace()">← Back to town</button>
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
    x: 250, y: 530,
    photo: "icecream.jpg",
    text: "A little scoop of happiness."
  },
  {
    name: "Echoes Cafe",
    icon: "🍣",
    x: 620, y: 530,
    photo: "echoes.jpg",
    text: "Our little sushi date."
  },
  {
    name: "Cinema",
    icon: "🎬",
    x: 1060, y: 520,
    photo: "cinema.jpg",
    text: "A memory from our movie dates."
  },
  {
    name: "Pavni's Shop",
    icon: "🎀",
    x: 1415, y: 535,
    photo: "shop.jpg",
    text: "A special little corner of our town."
  },
  {
    name: "Manish Mart",
    icon: "🛒",
    x: 460, y: 725,
    photo: "mart.jpg",
    text: "Even ordinary places hold special memories."
  },
  {
    name: "College",
    icon: "📚",
    x: 1190, y: 725,
    photo: "college.jpg",
    text: "Another chapter of our story."
  },
  {
    name: "KFC",
    icon: "🍗",
    x: 250, y: 890,
    photo: "kfc.jpg",
    text: "Good food and good company."
  },
  {
    name: "Aahan's Heart",
    icon: "❤️",
    x: 830, y: 245,
    photo: "heart.jpg",
    text: "Happy six months, Pavni!",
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
  visited = new Set(JSON.parse(
    localStorage.getItem("ourTownMemories") || "[]"
  ));
} catch(e) {}

const keys = {};

map.onload = () => ready = true;

map.onerror = () => {
  showToast("Cannot find town.png");
};

map.src = "town.png";

function resize() {
  const v = document.getElementById("viewport");
  canvas.width = v.clientWidth;
  canvas.height = v.clientHeight;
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

function blocked(x,y) {

  // Lock the northern staircase.
  if (visited.size < 7 && y < 370) return true;

  // Keep player within the town.
  if (x < 95 || x > 1550 || y < 235 || y > 910)
    return true;

  return obstacles.some(([a,b,w,h]) =>
    x > a-6 && x < a+w+6 &&
    y > b-4 && y < b+h+4
  );
}

function nearby() {
  return places.find(p =>
    Math.hypot(player.x-p.x,player.y-p.y) < 65
  );
}

function drawCharacter(time) {

  ctx.save();
  ctx.translate(
    Math.round(player.x),
    Math.round(player.y)
  );

  const step = player.moving
    ? Math.floor(time/130)%2 : 0;

  function pixel(x,y,w,h,color) {
    ctx.fillStyle = color;
    ctx.fillRect(x*2,y*2,w*2,h*2);
  }

  // Shadow
  ctx.fillStyle = "#0003";
  ctx.beginPath();
  ctx.ellipse(0,4,13,5,0,0,Math.PI*2);
  ctx.fill();

  // Brown hair
  pixel(-6,-21,12,3,"#513b35");
  pixel(-8,-18,16,12,"#513b35");
  pixel(-7,-17,3,13,"#80594a");
  pixel(4,-17,3,13,"#80594a");

  // Face
  pixel(-5,-17,10,9,"#ffdbb7");

  if(player.direction === "up") {
    pixel(-6,-19,12,12,"#80594a");
  } else {
    pixel(-3,-14,1,2,"#453338");
    pixel(2,-14,1,2,"#453338");
    pixel(-4,-11,2,1,"#d9979a");
    pixel(2,-11,2,1,"#d9979a");
  }

  // Lavender bow
  pixel(4,-22,4,4,"#9876bb");
  pixel(5,-21,2,2,"#ddc7f5");

  // Purple dress
  pixel(-4,-8,8,5,"#755a9b");
  pixel(-6,-3,12,5,"#755a9b");
  pixel(-3,-7,6,4,"#c3a7e5");
  pixel(-5,-2,10,3,"#c3a7e5");

  // Arms
  pixel(-6,-7,2,4,"#ffdbb7");
  pixel(4,-7,2,4,"#ffdbb7");

  // Shoes
  pixel(-4,2-step,3,3,"#513b35");
  pixel(1,1+step,3,3,"#513b35");

  ctx.restore();
}

function draw(time) {

  const scale = canvas.width < 600 ? 0.78 : 0.95;

  const vw = canvas.width/scale;
  const vh = canvas.height/scale;

  const cx = Math.max(0,
    Math.min(W-vw,player.x-vw/2));

  const cy = Math.max(0,
    Math.min(H-vh,player.y-vh/2));

  ctx.clearRect(0,0,canvas.width,canvas.height);
  ctx.save();

  ctx.scale(scale,scale);
  ctx.translate(-cx,-cy);
  ctx.drawImage(map,0,0,W,H);

  places.forEach(p => {
    if(p.final) return;

    const float = Math.sin(time/400+p.x)*4;

    ctx.font = "24px serif";
    ctx.textAlign = "center";
    ctx.fillStyle = "#fff6bd";

    ctx.fillText(
      visited.has(p.name) ? "🌻" : "✦",
      p.x,p.y-8+float
    );
  });

  // Locked staircase gate
  if(visited.size < 7) {

    ctx.fillStyle = "#594359";
    ctx.fillRect(780,350,100,12);

    ctx.fillStyle = "#b69bc9";
    ctx.fillRect(783,353,94,5);

    for(let x=785;x<880;x+=15) {
      ctx.fillStyle = "#594359";
      ctx.fillRect(x,325,7,45);
    }

    ctx.font = "26px serif";
    ctx.textAlign = "center";
    ctx.fillText("🔒",830,345);
  }

  drawCharacter(time);
  ctx.restore();

  const p = nearby();

  document.getElementById("hint").textContent =
    p ? "♡ Enter " + p.name :
    player.y < 410 && visited.size < 7
      ? "Collect all seven memories to unlock the heart."
      : "Follow the paths and find the sparkling doors.";
}

let previousTime = 0;

function loop(time) {

  const dt = Math.min(
    (time-previousTime)/1000,0.05
  );

  previousTime = time;

  if(playing && ready && !currentPlace) {

    let dx=0,dy=0;

    if(keys.up) dy--;
    if(keys.down) dy++;
    if(keys.left) dx--;
    if(keys.right) dx++;

    player.moving = !!(dx||dy);

    if(dx<0) player.direction="left";
    if(dx>0) player.direction="right";
    if(dy<0) player.direction="up";
    if(dy>0) player.direction="down";

    const length = Math.hypot(dx,dy)||1;
    const speed = 185;

    const nx = player.x+dx/length*speed*dt;
    const ny = player.y+dy/length*speed*dt;

    if(!blocked(nx,player.y)) player.x=nx;
    if(!blocked(player.x,ny)) player.y=ny;

    draw(time);
  }

  requestAnimationFrame(loop);
}

function enterPlace() {

  if(!playing || currentPlace) return;

  const p = nearby();

  if(!p) {
    showToast("Walk closer to a doorway ♡");
    return;
  }

  if(p.final && visited.size<7) {
    showToast("Collect all seven memories first!");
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
    if(currentPlace===p) frame.replaceChildren(img);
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
        "ourTownMemories",
        JSON.stringify([...visited])
      );
    } catch(e) {}

    updateCounter();

    showToast(
      visited.size===7
      ?"Aahan's Heart is unlocked! ♡"
      :"Sunflower collected! 🌻"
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
  const t=document.getElementById("toast");
  t.textContent=message;
  t.style.display="block";

  clearTimeout(toastTimer);

  toastTimer=setTimeout(()=>{
    t.style.display="none";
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

  if(e.key==="Enter") enterPlace();

  if(e.key==="Escape" && currentPlace)
    leavePlace();
});

window.addEventListener("keyup",e=>{
  if(keyMap[e.key]) keys[keyMap[e.key]]=false;
});

document.querySelectorAll("[data-dir]").forEach(b=>{

  const dir=b.dataset.dir;

  b.addEventListener("pointerdown",e=>{
    e.preventDefault();
    b.setPointerCapture(e.pointerId);
    keys[dir]=true;
  });

  ["pointerup","pointercancel","lostpointercapture"]
    .forEach(event=>{
      b.addEventListener(event,()=>{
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
