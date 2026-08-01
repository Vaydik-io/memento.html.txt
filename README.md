<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>A Masterpiece Bouquet for You â¤ï¸</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
background-color: #020205;
margin: 0; padding: 0;
display: flex; justify-content: center; align-items: center;
min-height: 100vh; overflow: hidden;
font-family: 'Georgia', serif;
touch-action: manipulation;
user-select: none; -webkit-user-select: none;
}
#canvas-container {
position: relative; width: 100vw; height: 100vh;
display: flex; justify-content: center; align-items: center;
}
canvas {
display: block;
box-shadow: 0 25px 60px rgba(0,0,0,0.95);
border-radius: 8px; max-width: 100%; max-height: 100%; object-fit: contain;
}
#splash-screen {
position: absolute; inset: 0; z-index: 50;
background: rgba(2, 2, 5, 0.96);
backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
display: flex; flex-direction: column; justify-content: center; align-items: center;
cursor: pointer; transition: opacity 1.4s ease, visibility 1.4s ease;
}
#splash-screen.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
.splash-title {
color: #fff; font-size: 2.3rem; font-style: italic;
text-shadow: 0 0 25px rgba(255, 215, 0, 0.6);
margin-bottom: 15px; text-align: center; padding: 0 20px;
}
.splash-sub {
color: rgba(255, 245, 230, 0.85); font-size: 1.05rem;
letter-spacing: 2px; text-transform: uppercase;
animation: pulseText 2.2s infinite ease-in-out;
display: flex; align-items: center; gap: 10px;
}
@keyframes pulseText {
0%, 100% { opacity: 0.4; transform: scale(0.98); }
50% { opacity: 1; transform: scale(1.02); }
}
.spinner {
width: 18px; height: 18px;
border: 2px solid rgba(255, 255, 255, 0.2);
border-top: 2px solid #fff; border-radius: 50%;
animation: spin 0.8s linear infinite; display: none;
}
.spinner.active { display: inline-block; }
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

.ui-btn {
position: absolute; z-index: 10;
background: rgba(255, 255, 255, 0.08);
backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
border: 1px solid rgba(255, 255, 255, 0.2);
color: #fff; padding: 10px 18px; border-radius: 20px;
cursor: pointer; font-size: 13px; letter-spacing: 1px;
transition: all 0.3s ease; box-shadow: 0 4px 15px rgba(0,0,0,0.4);
}
.ui-btn:hover { background: rgba(255, 255, 255, 0.22); transform: translateY(-2px); }
#fullscreen-btn { top: 20px; left: 20px; }
#replay-btn {
bottom: 30px; left: 50%; transform: translateX(-50%) translateY(20px);
opacity: 0; pointer-events: none; transition: opacity 1.8s ease, transform 1.8s ease;
}
#replay-btn.visible { opacity: 1; pointer-events: auto; transform: translateX(-50%) translateY(0); }

#ending-message {
position: absolute; top: 18%; left: 50%; transform: translate(-50%, -50%);
color: #fff; text-align: center; pointer-events: none; z-index: 20;
display: flex; flex-direction: column; align-items: center; gap: 14px;
width: 90%; max-width: 650px;
}
.msg-title {
font-size: 2.5rem; font-style: italic;
text-shadow: 0 0 25px rgba(255, 215, 0, 0.7), 0 0 45px rgba(255, 105, 180, 0.4);
opacity: 0; transform: translateY(15px); transition: opacity 3.0s ease, transform 3.0s ease;
}
.msg-line {
font-size: 1.18rem; font-style: italic; color: rgba(255, 248, 235, 0.94);
text-shadow: 0 0 14px rgba(255, 215, 0, 0.4); opacity: 0; transform: translateY(15px);
transition: opacity 3.0s ease, transform 3.0s ease; line-height: 1.5; letter-spacing: 0.4px;
}
.msg-title.show, .msg-line.show { opacity: 1; transform: translateY(0); }
@media (max-width: 600px) {
.msg-title { font-size: 1.9rem; }
.msg-line { font-size: 0.98rem; }
.ui-btn { padding: 8px 14px; font-size: 11px; }
}
</style>
</head>
<body>

<div id="canvas-container">
<div id="splash-screen">
<div class="splash-title">A Masterpiece Bouquet for You â¤ï¸</div>
<div class="splash-sub" id="splash-btn-text">
<span>âœ¨ Tap Anywhere to Experience âœ¨</span>
<div class="spinner" id="loading-spinner"></div>
</div>
</div>

<button id="fullscreen-btn" class="ui-btn">â›¶ Fullscreen</button>
<button id="replay-btn" class="ui-btn">â†» Replay</button>

<div id="ending-message">
<div class="msg-title" id="line0">Happy Birthday â¤ï¸</div>
<div class="msg-line" id="line1">Some people make the world feel softer, warmer, and brighter...</div>
<div class="msg-line" id="line2">just by being in it.</div>
<div class="msg-line" id="line3">Thank you for being that light in my life.</div>
</div>
<canvas id="canvas"></canvas>
</div>

<script>
// Canvas & Buffer Setup
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
const V_WIDTH = 800;
const V_HEIGHT = 800;

let dpr = window.devicePixelRatio || 1;
let scaleRatio = 1;
let activeTimers = [];
let isStarted = false;

const bgCanvas = document.createElement('canvas');
const bgCtx = bgCanvas.getContext('2d');

function clearAllTimers() {
activeTimers.forEach(id => clearTimeout(id));
activeTimers = [];
}

function safeSetTimeout(fn, delay) {
const id = setTimeout(() => {
fn();
activeTimers = activeTimers.filter(tId => tId !== id);
}, delay);
activeTimers.push(id);
return id;
}

function resizeCanvas() {
dpr = window.devicePixelRatio || 1;
const windowWidth = window.innerWidth;
const windowHeight = window.innerHeight;

scaleRatio = Math.min(windowWidth / V_WIDTH, windowHeight / V_HEIGHT);

canvas.width = V_WIDTH * scaleRatio * dpr;
canvas.height = V_HEIGHT * scaleRatio * dpr;
canvas.style.width = `${V_WIDTH * scaleRatio}px`;
canvas.style.height = `${V_HEIGHT * scaleRatio}px`;

bgCanvas.width = V_WIDTH;
bgCanvas.height = V_HEIGHT;

ctx.setTransform(1, 0, 0, 1, 0, 0);
ctx.scale(scaleRatio * dpr, scaleRatio * dpr);

preRenderBackground();
}
window.addEventListener('resize', resizeCanvas);

const backgroundStars = Array.from({ length: 65 }, () => ({
x: Math.random() * V_WIDTH,
y: Math.random() * V_HEIGHT,
size: 0.6 + Math.random() * 1.8,
alpha: 0.2 + Math.random() * 0.7
}));

function preRenderBackground() {
const bgGrad = bgCtx.createRadialGradient(V_WIDTH * 0.78, 110, 15, V_WIDTH/2, V_HEIGHT/2, 680);
bgGrad.addColorStop(0, '#19152e');
bgGrad.addColorStop(0.35, '#090814');
bgGrad.addColorStop(1, '#020205');
bgCtx.fillStyle = bgGrad;
bgCtx.fillRect(0, 0, V_WIDTH, V_HEIGHT);

const moonX = V_WIDTH * 0.78;
const moonY = 110;

const moonGlow = bgCtx.createRadialGradient(moonX, moonY, 10, moonX, moonY, 170);
moonGlow.addColorStop(0, 'rgba(235, 242, 255, 0.45)');
moonGlow.addColorStop(0.35, 'rgba(190, 215, 255, 0.12)');
moonGlow.addColorStop(1, 'rgba(0, 0, 0, 0)');
bgCtx.fillStyle = moonGlow;
bgCtx.beginPath();
bgCtx.arc(moonX, moonY, 170, 0, Math.PI * 2);
bgCtx.fill();

bgCtx.fillStyle = "rgba(255, 250, 242, 0.95)";
bgCtx.beginPath();
bgCtx.arc(moonX, moonY, 22, 0, Math.PI * 2);
bgCtx.fill();

bgCtx.fillStyle = "#0c0b1a";
bgCtx.beginPath();
bgCtx.arc(moonX - 7, moonY - 5, 19, 0, Math.PI * 2);
bgCtx.fill();

bgCtx.fillStyle = "rgba(255, 245, 230, 0.85)";
backgroundStars.forEach(s => {
bgCtx.globalAlpha = s.alpha;
bgCtx.beginPath();
bgCtx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
bgCtx.fill();
});
bgCtx.globalAlpha = 1.0;
}
resizeCanvas();

// Audio Engine
let audioCtx = null;
const pianoBuffers = {};

const pianoSamples = {
'C4': 'https://tonejs.github.io/audio/salamander/C4.mp3',
'Eb4': 'https://tonejs.github.io/audio/salamander/Eb4.mp3',
'G4': 'https://tonejs.github.io/audio/salamander/G4.mp3',
'Ab4': 'https://tonejs.github.io/audio/salamander/Ab4.mp3',
'C5': 'https://tonejs.github.io/audio/salamander/C5.mp3',
'Eb5': 'https://tonejs.github.io/audio/salamander/Eb5.mp3',
'F5': 'https://tonejs.github.io/audio/salamander/F5.mp3',
'Ab5': 'https://tonejs.github.io/audio/salamander/Ab5.mp3'
};

async function preloadAudioSamples() {
const AudioContext = window.AudioContext || window.webkitAudioContext;
audioCtx = new AudioContext();

const fetchBuffer = async (url) => {
try {
const resp = await fetch(url);
const arrayBuf = await resp.arrayBuffer();
return await audioCtx.decodeAudioData(arrayBuf);
} catch (e) { return null; }
};

const promises = Object.entries(pianoSamples).map(async ([note, url]) => {
pianoBuffers[note] = await fetchBuffer(url);
});
await Promise.all(promises);
}

function playRealPianoNote(note, delaySec = 0, gainLevel = 0.35) {
if (!audioCtx || !pianoBuffers[note]) return;

safeSetTimeout(() => {
if (!audioCtx) return;
const source = audioCtx.createBufferSource();
const gainNode = audioCtx.createGain();

source.buffer = pianoBuffers[note];
gainNode.gain.setValueAtTime(gainLevel, audioCtx.currentTime);
gainNode.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + 6.0);

source.connect(gainNode);
gainNode.connect(audioCtx.destination);
source.start();
}, delaySec * 1000);
}

function playLushStringsAmbientPad() {
if (!audioCtx) return;
const osc1 = audioCtx.createOscillator();
const osc2 = audioCtx.createOscillator();
const gainNode = audioCtx.createGain();

osc1.type = 'sine';
osc1.frequency.setValueAtTime(130.81, audioCtx.currentTime);
osc2.type = 'triangle';
osc2.frequency.setValueAtTime(207.65, audioCtx.currentTime);

gainNode.gain.setValueAtTime(0.001, audioCtx.currentTime);
gainNode.gain.linearRampToValueAtTime(0.06, audioCtx.currentTime + 4.0);
gainNode.gain.linearRampToValueAtTime(0.001, audioCtx.currentTime + 22.0);

osc1.connect(gainNode);
osc2.connect(gainNode);
gainNode.connect(audioCtx.destination);

osc1.start();
osc2.start();
osc1.stop(audioCtx.currentTime + 22.5);
osc2.stop(audioCtx.currentTime + 22.5);
}

const musicalBeats = [
{ time: 0.2, note: 'C4' }, { time: 1.0, note: 'G4' },
{ time: 1.8, note: 'Eb4' }, { time: 2.8, note: 'Ab4' },
{ time: 4.0, note: 'C5' }, { time: 5.4, note: 'Eb5' },
{ time: 6.8, note: 'F5' }, { time: 8.2, note: 'Ab5' }
];

function scheduleSynchronizedMusic() {
playLushStringsAmbientPad();
musicalBeats.forEach(b => playRealPianoNote(b.note, b.time, 0.4));
}

function playClimaxSoloChord() {
playRealPianoNote('Ab4', 0.0, 0.4);
playRealPianoNote('C5', 0.1, 0.4);
playRealPianoNote('Eb5', 0.2, 0.4);
playRealPianoNote('Ab5', 0.35, 0.5);
}

// Interaction
const splashScreen = document.getElementById('splash-screen');
const spinner = document.getElementById('loading-spinner');
const splashText = document.getElementById('splash-btn-text').querySelector('span');

let isLoading = false;
splashScreen.addEventListener('click', async () => {
if (isLoading || isStarted) return;
isLoading = true;

spinner.classList.add('active');
splashText.textContent = "Crafting Experience...";

if (!audioCtx) await preloadAudioSamples();
if (audioCtx && audioCtx.state === 'suspended') await audioCtx.resume();

splashScreen.classList.add('hidden');
isStarted = true;
isLoading = false;
time = 0.0;
scheduleSynchronizedMusic();
});

document.getElementById('fullscreen-btn').addEventListener('click', () => {
if (!document.fullscreenElement) {
document.documentElement.requestFullscreen().catch(() => {});
} else {
document.exitFullscreen().catch(() => {});
}
});

document.getElementById('replay-btn').addEventListener('click', () => {
triggerResetTransition();
});

// Stem Physics
class PhysicsStem {
constructor(config) {
this.config = config;
this.segments = 22;
this.pts = [];

const { start, ctrl1, ctrl2, end } = config;
for (let i = 0; i <= this.segments; i++) {
const t = i / this.segments;
const x = Math.pow(1 - t, 3) * start[0] + 3 * Math.pow(1 - t, 2) * t * ctrl1[0] + 3 * (1 - t) * t * t * ctrl2[0] + Math.pow(t, 3) * end[0];
const y = Math.pow(1 - t, 3) * start[1] + 3 * Math.pow(1 - t, 2) * t * ctrl1[1] + 3 * (1 - t) * t * t * ctrl2[1] + Math.pow(t, 3) * end[1];
this.pts.push({
baseX: x, baseY: y, x: x, y: y, vx: 0, vy: 0, weight: Math.pow(t, 1.8)
});
}
}

update(wind, dt) {
for (let i = 1; i <= this.segments; i++) {
let p = this.pts[i];
let targetX = p.baseX + wind * p.weight * 3.0;
let forceX = (targetX - p.x) * 10.0;
p.vx = (p.vx + forceX * dt) * 0.80;
p.x += p.vx * dt;
}
}

getTip() { return this.pts[this.segments]; }
getTipAngle() {
const p1 = this.pts[this.segments - 2];
const p2 = this.pts[this.segments];
return Math.atan2(p2.y - p1.y, p2.x - p1.x) - Math.PI / 2;
}
}

// Flower & Greenery Stems Data
const stemsData = [
// Background Ferns & Eucalyptus Greenery Stems
{ start: [400, 760], ctrl1: [280, 600], ctrl2: [150, 480], end: [180, 310], type: "fern", depth: 0.65, stemWidth: 4.5, delay: 0.1, tilt: -0.2 },
{ start: [400, 760], ctrl1: [520, 600], ctrl2: [650, 480], end: [670, 290], type: "eucalyptus", depth: 0.68, stemWidth: 5.0, delay: 0.3, tilt: 0.22 },
{ start: [410, 760], ctrl1: [290, 620], ctrl2: [220, 450], end: [220, 260], type: "grass", depth: 0.70, stemWidth: 2.5, delay: 0.4, tilt: -0.15 },
{ start: [390, 760], ctrl1: [510, 620], ctrl2: [580, 450], end: [600, 250], type: "grass", depth: 0.70, stemWidth: 2.5, delay: 0.5, tilt: 0.18 },

// Primary Flowers
{ start: [435, 760], ctrl1: [310, 610], ctrl2: [200, 480], end: [235, 350], type: "tulip", depth: 0.72, stemWidth: 6.4, hueShift: -14, lightShift: -4, delay: 0.6, size: 54, tilt: -0.12, leaves: [[0.35, -30, 1.0], [0.6, -140, 0.9]] },
{ start: [365, 760], ctrl1: [490, 590], ctrl2: [620, 460], end: [655, 320], type: "tulip", depth: 0.78, stemWidth: 7.1, hueShift: 12, lightShift: 5, delay: 3.4, size: 57, tilt: 0.15, leaves: [[0.3, -20, 1.0], [0.55, -150, 1.0]] },

// Baby's Breath Filler Stems (Left & Right)
{ start: [420, 760], ctrl1: [320, 620], ctrl2: [260, 460], end: [280, 330], type: "babysbreath", depth: 0.82, stemWidth: 3.2, delay: 1.0, tilt: -0.1 },
{ start: [380, 760], ctrl1: [480, 620], ctrl2: [540, 460], end: [520, 320], type: "babysbreath", depth: 0.82, stemWidth: 3.2, delay: 1.2, tilt: 0.12 },

{ start: [415, 760], ctrl1: [370, 620], ctrl2: [270, 490], end: [315, 410], type: "daisy", depth: 0.88, stemWidth: 5.6, hueShift: 8, lightShift: 0, delay: 4.8, size: 59, tilt: -0.08, leaves: [[0.35, -150, 0.95], [0.65, -25, 1.05]] },
{ start: [385, 760], ctrl1: [350, 590], ctrl2: [335, 440], end: [345, 285], type: "tulip", depth: 0.95, stemWidth: 8.2, hueShift: 0, lightShift: 2, delay: 1.4, size: 63, tilt: 0.05, leaves: [[0.28, -25, 1.0], [0.52, -145, 0.95]] },
{ start: [395, 760], ctrl1: [440, 620], ctrl2: [500, 490], end: [510, 420], type: "daisy", depth: 0.92, stemWidth: 5.9, hueShift: -6, lightShift: 4, delay: 2.4, size: 55, tilt: 0.1, leaves: [[0.4, -20, 1.0], [0.7, -155, 0.9]] },

// Single Subtle Accent Blossom Stem (Forget-Me-Not)
{ start: [400, 760], ctrl1: [390, 610], ctrl2: [380, 480], end: [375, 370], type: "accent_forgetmenot", depth: 0.97, stemWidth: 3.8, delay: 5.5, size: 22, tilt: -0.05 },

// Sunflower Centerpiece
{ start: [405, 760], ctrl1: [415, 580], ctrl2: [390, 380], end: [400, 230], type: "sunflower", depth: 1.0, stemWidth: 10.2, hueShift: 4, lightShift: 0, delay: 6.2, size: 94, tilt: -0.04, leaves: [[0.25, -160, 0.9], [0.48, -20, 1.15], [0.68, -145, 1.0]] },
{ start: [375, 760], ctrl1: [460, 590], ctrl2: [560, 440], end: [555, 305], type: "daisy", depth: 0.98, stemWidth: 6.3, hueShift: -2, lightShift: 6, delay: 7.6, size: 63, tilt: 0.08, leaves: [[0.3, -20, 1.0], [0.55, -160, 0.92]] }
];

function initBotanicalVariations() {
stemsData.forEach(s => {
s.physics = new PhysicsStem({ start: s.start, ctrl1: s.ctrl1, ctrl2: s.ctrl2, end: s.end });
s.actualDelay = s.delay;
if (s.size) s.sizeVar = s.size * (0.97 + Math.random() * 0.06);
});
}
initBotanicalVariations();
stemsData.sort((a, b) => a.depth - b.depth);

function computeHesitantProgress(rawProgress) {
if (rawProgress <= 0) return 0;
if (rawProgress >= 1) return 1;
if (rawProgress > 0.45 && rawProgress < 0.58) {
return 0.42 + Math.sin((rawProgress - 0.45) / 0.13 * Math.PI) * 0.02;
}
if (rawProgress <= 0.45) {
return Math.pow(rawProgress / 0.45, 1.8) * 0.42;
}
const t = (rawProgress - 0.58) / 0.42;
return 0.44 + (1 - Math.pow(1 - t, 2.5)) * 0.56;
}

// Specialized Greenery & Accent Rendering Functions
function drawEucalyptusLeaves(ctx, stem, progress, windAngle) {
if (progress <= 0) return;
const pts = stem.physics.pts;
const maxIdx = Math.floor(progress * (pts.length - 1));

for (let i = 4; i <= maxIdx; i += 3) {
const pt = pts[i];
const side = (i % 2 === 0) ? 1 : -1;
const leafSize = (12 + (i / pts.length) * 14) * stem.depth;

ctx.save();
ctx.translate(pt.x, pt.y);
ctx.rotate(windAngle * 0.3 + side * 0.8);

const leafGrad = ctx.createRadialGradient(0, 0, 2, 0, 0, leafSize);
leafGrad.addColorStop(0, '#a2bca6');
leafGrad.addColorStop(0.6, '#6b8e73');
leafGrad.addColorStop(1, '#3d5944');

ctx.fillStyle = leafGrad;
ctx.beginPath();
ctx.ellipse(leafSize * 0.5, 0, leafSize * 0.6, leafSize * 0.4, 0, 0, Math.PI * 2);
ctx.fill();

ctx.strokeStyle = "rgba(220, 240, 230, 0.3)";
ctx.lineWidth = 0.8;
ctx.stroke();

ctx.restore();
}
}

function drawFernFrond(ctx, stem, progress, windAngle) {
if (progress <= 0) return;
const pts = stem.physics.pts;
const maxIdx = Math.floor(progress * (pts.length - 1));

for (let i = 3; i <= maxIdx; i += 2) {
const pt = pts[i];
const t = i / pts.length;
const pinnaLen = (18 * Math.sin(t * Math.PI)) * stem.depth;

[-1, 1].forEach(side => {
ctx.save();
ctx.translate(pt.x, pt.y);
ctx.rotate(windAngle * 0.2 + side * (1.1 - t * 0.3));

ctx.fillStyle = `hsl(138, 48%, ${22 * stem.depth}%)`;
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.quadraticCurveTo(pinnaLen * 0.5, -4, pinnaLen, 0);
ctx.quadraticCurveTo(pinnaLen * 0.5, 4, 0, 0);
ctx.fill();

ctx.restore();
});
}
}

function drawBabysBreath(ctx, x, y, stem, rawProgress, windAngle) {
const progress = computeHesitantProgress(rawProgress);
if (progress <= 0) return;

ctx.save();
ctx.translate(x, y);
ctx.rotate(windAngle * 0.3 + stem.tilt);

const numClusters = 9;
for (let i = 0; i < numClusters; i++) {
const angle = (i / numClusters) * Math.PI * 2;
const dist = (12 + (i % 3) * 10) * progress;
const cx = Math.cos(angle) * dist;
const cy = Math.sin(angle) * dist;

ctx.strokeStyle = `hsl(125, 30%, ${25 * stem.depth}%)`;
ctx.lineWidth = 0.8;
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.lineTo(cx, cy);
ctx.stroke();

// Micro-blossoms
if (progress > 0.4) {
const blossomScale = Math.min(1.0, (progress - 0.4) / 0.6);
ctx.fillStyle = "rgba(255, 252, 248, 0.95)";
ctx.beginPath();
ctx.arc(cx, cy, 2.8 * blossomScale, 0, Math.PI * 2);
ctx.fill();

ctx.fillStyle = "rgba(240, 235, 220, 0.8)";
ctx.beginPath();
ctx.arc(cx + 1, cy - 1, 1.8 * blossomScale, 0, Math.PI * 2);
ctx.fill();
}
}

ctx.restore();
}

function drawForgetMeNotAccent(ctx, x, y, stem, rawProgress, windAngle) {
const progress = computeHesitantProgress(rawProgress);
if (progress <= 0) return;

const s = stem.sizeVar * progress;

ctx.save();
ctx.translate(x, y);
ctx.rotate(windAngle * 0.4 + stem.tilt);

// 5 Sky-Blue Petals
for (let i = 0; i < 5; i++) {
const angle = (i / 5) * Math.PI * 2;
ctx.save();
ctx.rotate(angle);

const pGrad = ctx.createLinearGradient(0, 0, 0, s * 0.5);
pGrad.addColorStop(0, '#5b9bd5');
pGrad.addColorStop(1, '#91c1f2');
ctx.fillStyle = pGrad;

ctx.beginPath();
ctx.ellipse(0, s * 0.3, s * 0.2, s * 0.3, 0, 0, Math.PI * 2);
ctx.fill();
ctx.restore();
}

// Gentle Yellow Center Ring
ctx.fillStyle = '#ffdb4d';
ctx.beginPath();
ctx.arc(0, 0, s * 0.15, 0, Math.PI * 2);
ctx.fill();

ctx.restore();
}

// Standard Flower Renderers
function drawAsymmetricPetal(ctx, width, height, offsetX, curveLeft, curveRight, colorBase, colorMid, colorTip, rimLight = false, notchPct = 0, windAngle = 0) {
ctx.save();
ctx.translate(offsetX, 0);

const grad = ctx.createLinearGradient(0, 0, 0, -height);
grad.addColorStop(0, colorBase);
grad.addColorStop(0.5, colorMid);
grad.addColorStop(0.88, colorTip);
grad.addColorStop(1, '#fff5f8');
ctx.fillStyle = grad;

ctx.beginPath();
ctx.moveTo(0, 0);
ctx.bezierCurveTo(-width * curveLeft, -height * 0.3, -width * (curveLeft + 0.22), -height * 0.78, -width * 0.25, -height * 0.96);

if (notchPct > 0) {
ctx.lineTo(-width * 0.12, -height * (0.98 - notchPct * 0.05));
}

ctx.bezierCurveTo(-width * 0.04, -height * 1.06, width * 0.12, -height * 1.01, width * 0.38, -height * 0.92);
ctx.bezierCurveTo(width * curveRight, -height * 0.68, width * (curveRight - 0.12), -height * 0.28, 0, 0);
ctx.closePath();
ctx.fill();

const shineAlpha = Math.max(0, Math.sin(time * 2.0 + windAngle * 3.0 + offsetX)) * 0.45;
if (shineAlpha > 0) {
ctx.strokeStyle = `rgba(235, 245, 255, ${shineAlpha})`;
ctx.lineWidth = 1.6;
ctx.beginPath();
ctx.moveTo(-width * 0.1, -height * 0.3);
ctx.quadraticCurveTo(-width * (curveLeft * 0.8), -height * 0.7, 0, -height * 0.95);
ctx.stroke();
}

ctx.restore();
}

function drawTulip(ctx, x, y, stem, rawProgress, windAngle) {
const progress = computeHesitantProgress(rawProgress);
if (progress <= 0) return;

const breath = 1.0 + Math.sin(time * 2.2) * 0.025;
const s = stem.sizeVar * breath;

ctx.save();
ctx.translate(x, y);
ctx.rotate(windAngle * 0.4 + stem.tilt);

const outerP = Math.min(1.0, progress / 0.55);
const innerP = Math.max(0.0, (progress - 0.35) / 0.65);

const baseColor = `hsl(${338 + stem.hueShift}, 82%, ${(26 + stem.lightShift) * stem.depth}%)`;
const midColor = `hsl(${342 + stem.hueShift}, 88%, ${(48 + stem.lightShift) * stem.depth}%)`;
const frontColor = `hsl(${348 + stem.hueShift}, 92%, ${(62 + stem.lightShift) * stem.depth}%)`;

ctx.save();
ctx.rotate(-0.35 * outerP);
drawAsymmetricPetal(ctx, s * 0.36, s * 0.88, -2, 1.2, 0.75, baseColor, midColor, frontColor, false, 0.8, windAngle);
ctx.restore();

ctx.save();
ctx.rotate(0.41 * outerP);
drawAsymmetricPetal(ctx, s * 0.31, s * 0.94, 2, 0.75, 1.15, baseColor, midColor, frontColor, true, 0.3, windAngle);
ctx.restore();

ctx.fillStyle = `hsl(125, 45%, ${20 * stem.depth}%)`;
ctx.beginPath();
ctx.arc(0, 0, s * 0.16, 0, Math.PI * 2);
ctx.fill();

if (innerP > 0) {
ctx.save();
ctx.translate(-s * 0.09 * innerP, 0);
ctx.rotate(-0.18 * innerP);
drawAsymmetricPetal(ctx, s * 0.40, s * 0.98 * innerP, 0, 1.3, 0.8, midColor, frontColor, '#fff0f5', false, 0.5, windAngle);
ctx.restore();

ctx.save();
ctx.translate(s * 0.11 * innerP, 0);
ctx.rotate(0.22 * innerP);
drawAsymmetricPetal(ctx, s * 0.42, s * 1.04 * innerP, 0, 0.8, 1.25, midColor, frontColor, '#fff0f5', true, 0.9, windAngle);
ctx.restore();
}

ctx.restore();
}

function drawDaisy(ctx, x, y, stem, rawProgress, windAngle) {
const progress = computeHesitantProgress(rawProgress);
if (progress <= 0) return;

const breath = 1.0 + Math.sin(time * 2.0 + 1) * 0.02;
const radius = (stem.sizeVar / 2) * breath;
const numPetals = 14;

ctx.save();
ctx.translate(x, y);
ctx.rotate(windAngle * 0.4 + stem.tilt);

const petalStage = Math.min(1.0, progress / 0.85);
const centerStage = Math.max(0.0, (progress - 0.5) / 0.5);

for (let i = 0; i < numPetals; i++) {
const petalDelay = (i / numPetals) * 0.35;
const pProgress = Math.max(0, Math.min(1.0, (petalStage - petalDelay) / 0.65));
if (pProgress <= 0) continue;

const organicOffset = (Math.sin(i * 3.7) * 0.08);
const angle = ((Math.PI * 2) / numPetals) * i + organicOffset;

const pLen = radius * (0.88 + Math.cos(i * 2.1) * 0.1) * pProgress;
const pW = radius * 0.24;

ctx.save();
ctx.rotate(angle);

const pGrad = ctx.createLinearGradient(0, 0, 0, pLen);
pGrad.addColorStop(0, `hsl(220, 15%, ${(75 + stem.lightShift) * stem.depth}%)`);
pGrad.addColorStop(0.4, `hsl(0, 0%, ${(95 + stem.lightShift) * stem.depth}%)`);
pGrad.addColorStop(1, `hsl(${45 + stem.hueShift}, 100%, 98%)`);
ctx.fillStyle = pGrad;

ctx.beginPath();
ctx.ellipse(0, pLen / 2, pW / 2, pLen / 2, 0, 0, Math.PI * 2);
ctx.fill();

ctx.restore();
}

if (centerStage > 0) {
const cR = radius * 0.32 * centerStage;
ctx.fillStyle = `hsl(${38 + stem.hueShift}, 100%, ${48 * stem.depth}%)`;
ctx.beginPath();
ctx.arc(0, 0, cR, 0, Math.PI * 2);
ctx.fill();
}

ctx.restore();
}

function drawSunflower(ctx, x, y, stem, rawProgress, windAngle) {
const progress = computeHesitantProgress(rawProgress);
if (progress <= 0) return;

const breath = 1.0 + Math.cos(time * 1.8) * 0.02;
const radius = (stem.sizeVar / 2) * breath;
const numPetals = 18;

ctx.save();
ctx.translate(x, y);
ctx.rotate(windAngle * 0.4 + stem.tilt);

if (progress > 0.4) {
const glowR = radius * 1.45 * progress;
const gGrad = ctx.createRadialGradient(0, 0, radius * 0.2, 0, 0, glowR);
gGrad.addColorStop(0, 'rgba(255, 215, 0, 0.25)');
gGrad.addColorStop(0.6, 'rgba(255, 180, 0, 0.08)');
gGrad.addColorStop(1, 'rgba(0, 0, 0, 0)');
ctx.fillStyle = gGrad;
ctx.beginPath();
ctx.arc(0, 0, glowR, 0, Math.PI * 2);
ctx.fill();
}

const outerP = Math.min(1.0, progress / 0.7);
const centerP = Math.max(0.0, (progress - 0.3) / 0.7);

for (let layer = 0; layer < 2; layer++) {
const layerScale = layer === 0 ? 1.0 : 0.82;
const layerP = Math.max(0, outerP - layer * 0.2);

for (let i = 0; i < numPetals; i++) {
const organicOffset = (Math.cos(i * 4.2 + layer) * 0.06);
const angle = ((Math.PI * 2) / numPetals) * i + (layer * 0.15) + organicOffset;
const pLen = radius * (0.85 + Math.sin(i * 1.8) * 0.08) * layerScale * layerP;
const pW = radius * 0.22 * layerScale;

ctx.save();
ctx.rotate(angle);

const grad = ctx.createLinearGradient(0, 0, 0, pLen);
grad.addColorStop(0, `hsl(${32 + stem.hueShift}, 100%, ${42 * stem.depth}%)`);
grad.addColorStop(0.5, `hsl(${45 + stem.hueShift}, 100%, ${52 * stem.depth}%)`);
grad.addColorStop(1, `hsl(${52 + stem.hueShift}, 100%, ${65 * stem.depth}%)`);
ctx.fillStyle = grad;

ctx.beginPath();
ctx.ellipse(0, pLen / 2, pW / 2, pLen / 2, 0, 0, Math.PI * 2);
ctx.fill();

ctx.restore();
}
}

if (centerP > 0) {
const cR = radius * 0.42 * centerP;
ctx.fillStyle = `hsl(20, 60%, ${16 * stem.depth}%)`;
ctx.beginPath();
ctx.arc(0, 0, cR, 0, Math.PI * 2);
ctx.fill();

const numSeeds = Math.floor(42 * centerP);
const goldenAngle = 137.5 * (Math.PI / 180);
ctx.fillStyle = `hsl(38, 90%, ${35 * stem.depth}%)`;

for (let i = 1; i < numSeeds; i++) {
const r = Math.sqrt(i / numSeeds) * (cR * 0.88);
const theta = i * goldenAngle;
ctx.beginPath();
ctx.arc(r * Math.cos(theta), r * Math.sin(theta), 1.6, 0, Math.PI * 2);
ctx.fill();
}
}

ctx.restore();
}

function drawLeaf(ctx, x, y, length, angleDeg, progress, depth) {
if (progress <= 0) return;
const l = length * (progress * progress * (3 - 2 * progress));
const a = (angleDeg * Math.PI) / 180;

ctx.save();
ctx.translate(x, y);
ctx.rotate(a);

const leafGrad = ctx.createLinearGradient(0, 0, l, 0);
leafGrad.addColorStop(0, `hsl(135, 55%, ${18 * depth}%)`);
leafGrad.addColorStop(0.6, `hsl(140, 60%, ${28 * depth}%)`);
leafGrad.addColorStop(1, `hsl(145, 65%, ${38 * depth}%)`);
ctx.fillStyle = leafGrad;

ctx.beginPath();
ctx.ellipse(l * 0.5, 0, l * 0.5, l * 0.22, 0, 0, Math.PI * 2);
ctx.fill();

ctx.restore();
}

function drawFoldedPaperWrapper(ctx, wind) {
ctx.save();
const anchorX = 400 + wind * 0.2;

ctx.fillStyle = '#3d2d1c';
ctx.beginPath();
ctx.moveTo(298 + wind * 0.2, 760);
ctx.lineTo(502 + wind * 0.2, 760);
ctx.lineTo(625 + wind * 0.5, 470);
ctx.lineTo(175 + wind * 0.5, 470);
ctx.closePath();
ctx.fill();

const pLeft = ctx.createLinearGradient(200, 480, 380, 760);
pLeft.addColorStop(0, '#e0caa4');
pLeft.addColorStop(0.7, '#c2a578');
pLeft.addColorStop(1, '#94744b');
ctx.fillStyle = pLeft;

ctx.beginPath();
ctx.moveTo(310 + wind * 0.2, 760);
ctx.lineTo(anchorX, 660);
ctx.lineTo(210 + wind * 0.5, 500);
ctx.lineTo(310 + wind * 0.2, 760);
ctx.closePath();
ctx.fill();

const pRight = ctx.createLinearGradient(580, 480, 400, 760);
pRight.addColorStop(0, '#f2e0bf');
pRight.addColorStop(0.6, '#d4b78c');
pRight.addColorStop(1, '#a8865a');
ctx.fillStyle = pRight;

ctx.beginPath();
ctx.moveTo(490 + wind * 0.2, 760);
ctx.lineTo(anchorX, 660);
ctx.lineTo(590 + wind * 0.5, 500);
ctx.lineTo(490 + wind * 0.2, 760);
ctx.closePath();
ctx.fill();

ctx.strokeStyle = "rgba(35, 20, 8, 0.35)";
ctx.lineWidth = 1.8;
ctx.beginPath();
ctx.moveTo(anchorX, 660);
ctx.lineTo(210 + wind * 0.5, 500);
ctx.moveTo(anchorX, 660);
ctx.lineTo(590 + wind * 0.5, 500);
ctx.stroke();

const bowX = anchorX;
const bowY = 660;

ctx.fillStyle = "#9e1126";
ctx.beginPath();
ctx.ellipse(bowX - 26, bowY - 4, 24, 13, -0.28, 0, Math.PI * 2);
ctx.ellipse(bowX + 26, bowY - 4, 24, 13, 0.28, 0, Math.PI * 2);
ctx.fill();

ctx.fillStyle = "#630715";
ctx.beginPath();
ctx.arc(bowX, bowY, 9.5, 0, Math.PI * 2);
ctx.fill();

ctx.restore();
}

const ambientParticles = Array.from({ length: 35 }, () => ({
x: Math.random() * V_WIDTH,
y: Math.random() * V_HEIGHT,
vx: (Math.random() - 0.5) * 0.3,
vy: -0.15 - Math.random() * 0.25,
size: 0.8 + Math.random() * 2.2,
alpha: 0.1 + Math.random() * 0.6,
pulseSpeed: 1.0 + Math.random() * 2.5,
isPollen: Math.random() > 0.4
}));

function updateAndDrawAmbientParticles(ctx, dt, wind) {
ambientParticles.forEach(p => {
p.x += p.vx + wind * 0.02;
p.y += p.vy;
if (p.y < -10) { p.y = V_HEIGHT + 10; p.x = Math.random() * V_WIDTH; }

const dynamicAlpha = p.alpha * (0.6 + Math.sin(time * p.pulseSpeed) * 0.4);
ctx.save();
ctx.fillStyle = p.isPollen ? `rgba(255, 225, 150, ${dynamicAlpha})` : `rgba(220, 240, 255, ${dynamicAlpha * 0.7})`;
ctx.beginPath();
ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
ctx.fill();
ctx.restore();
});
}

let climaxPetal = null;
function triggerDetachedMoonPetal() {
climaxPetal = {
x: 400, y: 230,
vx: 0.35, vy: 0.22,
rot: 0.1, rotSpeed: 0.015,
alpha: 0.95
};
}

function updateAndDrawClimaxPetal(ctx, dt) {
if (!climaxPetal) return;
climaxPetal.x += climaxPetal.vx;
climaxPetal.y += climaxPetal.vy;
climaxPetal.rot += climaxPetal.rotSpeed;

ctx.save();
ctx.translate(climaxPetal.x, climaxPetal.y);
ctx.rotate(climaxPetal.rot);
ctx.fillStyle = `rgba(255, 235, 240, ${climaxPetal.alpha})`;
ctx.beginPath();
ctx.ellipse(0, 0, 11, 5.5, 0, 0, Math.PI * 2);
ctx.fill();
ctx.restore();
}

let isResetting = false;
let resetFadeAlpha = 0.0;
let depthOfFieldBlur = 0.0;

function triggerResetTransition() {
if (isResetting) return;
isResetting = true;
clearAllTimers();

document.getElementById('replay-btn').classList.remove('visible');
for (let i = 0; i <= 3; i++) {
document.getElementById(`line${i}`).classList.remove('show');
}
}

function performReset() {
time = 0.0;
isEndingSequence = false;
depthOfFieldBlur = 0.0;
climaxPetal = null;
cameraX = V_WIDTH / 2;
cameraY = V_HEIGHT / 2;
cameraZoom = 1.0;
targetZoom = 1.0;
initBotanicalVariations();
isResetting = false;
if (isStarted) scheduleSynchronizedMusic();
}

let lastTimestamp = performance.now();
let isEndingSequence = false;
let time = 0.0;
let windVel = 0;
let targetWind = 0;
let gustTimer = 0;

let cameraX = V_WIDTH / 2;
let cameraY = V_HEIGHT / 2;
let cameraZoom = 1.0;
let targetZoom = 1.0;

function updateWind(dt) {
if (isEndingSequence) {
windVel += (0 - windVel) * dt * 0.8;
return windVel;
}
gustTimer -= dt;
if (gustTimer <= 0) {
targetWind = (Math.random() - 0.5) * 7.0;
gustTimer = 2.0 + Math.random() * 3.0;
}
windVel += (targetWind - windVel) * dt * 1.2;
return Math.sin(time * 1.2) * 2.2 + windVel;
}

function gameLoop(currentTimestamp) {
const dt = Math.min((currentTimestamp - lastTimestamp) / 1000.0, 0.1);
lastTimestamp = currentTimestamp;

if (isStarted) time += dt;

if (isResetting) {
resetFadeAlpha += dt * 1.8;
if (resetFadeAlpha >= 1.0) performReset();
} else {
resetFadeAlpha = Math.max(0.0, resetFadeAlpha - dt * 1.8);
}

if (isEndingSequence) {
depthOfFieldBlur = Math.min(1.0, depthOfFieldBlur + dt * 0.4);
}

cameraZoom += (targetZoom - cameraZoom) * dt * 0.8;
const targetCamX = isEndingSequence ? 400 : (400 + Math.sin(time * 0.5) * 8.0);
const targetCamY = isEndingSequence ? 400 : (400 + Math.cos(time * 0.4) * 6.0);
cameraX += (targetCamX - cameraX) * dt * 0.8;
cameraY += (targetCamY - cameraY) * dt * 0.8;

const currentWind = updateWind(dt);

ctx.save();
ctx.translate(V_WIDTH / 2, V_HEIGHT / 2);
ctx.scale(cameraZoom, cameraZoom);
ctx.translate(-cameraX, -cameraY);

ctx.drawImage(bgCanvas, 0, 0);

if (depthOfFieldBlur > 0) {
ctx.fillStyle = `rgba(3, 3, 7, ${0.45 * depthOfFieldBlur})`;
ctx.fillRect(0, 0, V_WIDTH, V_HEIGHT);
}

updateAndDrawAmbientParticles(ctx, dt, currentWind);

let bloomedThisFrame = 0;

stemsData.forEach((stem) => {
stem.physics.update(currentWind, dt);

const startTime = stem.actualDelay;
if (time < startTime) return;

const growthProgress = Math.min(1.0, (time - startTime) * 0.45);
const smoothGrowth = growthProgress * growthProgress * (3 - 2 * growthProgress);

const pts = stem.physics.pts;
const maxIdx = Math.floor(smoothGrowth * (pts.length - 1));

if (maxIdx >= 1) {
ctx.save();
ctx.lineCap = 'round';
for (let i = 0; i < maxIdx; i++) {
const p1 = pts[i];
const p2 = pts[i + 1];
ctx.beginPath();
ctx.moveTo(p1.x, p1.y);
ctx.lineTo(p2.x, p2.y);
ctx.lineWidth = Math.max(1.8, stem.stemWidth * stem.depth * (1 - (i / pts.length) * 0.45));
ctx.strokeStyle = `hsl(130, 45%, ${20 * stem.depth}%)`;
ctx.stroke();
}
ctx.restore();
}

if (stem.leaves) {
stem.leaves.forEach(([leafPct, leafAngle, leafScale]) => {
if (smoothGrowth > leafPct) {
const leafProgress = Math.min(1.0, (smoothGrowth - leafPct) / 0.25);
const idx = Math.floor(leafPct * (pts.length - 1));
const pt = pts[idx];
drawLeaf(ctx, pt.x, pt.y, 42 * leafScale * stem.depth, leafAngle + currentWind * 0.2, leafProgress, stem.depth);
}
});
}

// Greenery Special Renders
if (stem.type === 'eucalyptus') drawEucalyptusLeaves(ctx, stem, smoothGrowth, currentWind);
if (stem.type === 'fern') drawFernFrond(ctx, stem, smoothGrowth, currentWind);

if (smoothGrowth >= 0.65) {
const bloomProgress = Math.min(1.0, (smoothGrowth - 0.65) / 0.35);
const tip = stem.physics.getTip();
const tipAngle = stem.physics.getTipAngle();

if (bloomProgress >= 1.0) bloomedThisFrame++;

if (stem.type === 'tulip') drawTulip(ctx, tip.x, tip.y, stem, bloomProgress, tipAngle);
else if (stem.type === 'daisy') drawDaisy(ctx, tip.x, tip.y, stem, bloomProgress, tipAngle);
else if (stem.type === 'sunflower') drawSunflower(ctx, tip.x, tip.y, stem, bloomProgress, tipAngle);
else if (stem.type === 'babysbreath') drawBabysBreath(ctx, tip.x, tip.y, stem, bloomProgress, tipAngle);
else if (stem.type === 'accent_forgetmenot') drawForgetMeNotAccent(ctx, tip.x, tip.y, stem, bloomProgress, tipAngle);
else if (stem.type === 'fern' || stem.type === 'eucalyptus' || stem.type === 'grass') bloomedThisFrame++;
}
});

drawFoldedPaperWrapper(ctx, currentWind);
updateAndDrawClimaxPetal(ctx, dt);

if (bloomedThisFrame === stemsData.length && !isEndingSequence) {
isEndingSequence = true;
targetZoom = 1.05;

safeSetTimeout(() => { triggerDetachedMoonPetal(); }, 600);
safeSetTimeout(() => { playClimaxSoloChord(); }, 1600);

safeSetTimeout(() => {
if (isEndingSequence) document.getElementById('line0').classList.add('show');
}, 3000);

safeSetTimeout(() => {
if (isEndingSequence) document.getElementById('line1').classList.add('show');
}, 6500);

safeSetTimeout(() => {
if (isEndingSequence) document.getElementById('line2').classList.add('show');
}, 9000);

safeSetTimeout(() => {
if (isEndingSequence) document.getElementById('line3').classList.add('show');
}, 11500);

safeSetTimeout(() => {
if (isEndingSequence) document.getElementById('replay-btn').classList.add('visible');
}, 15000);
}

ctx.restore();

if (resetFadeAlpha > 0) {
ctx.fillStyle = `rgba(2, 2, 5, ${resetFadeAlpha})`;
ctx.fillRect(0, 0, V_WIDTH, V_HEIGHT);
}

requestAnimationFrame(gameLoop);
}

requestAnimationFrame(gameLoop);
</script>
</body>
</html> 
