<!DOCTYPE html>  <html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <title>A Small Gift for You</title>  
    <style>  
        * { box-sizing: border-box; margin: 0; padding: 0; }  
        body {  
            background-color: #020205;  
            margin: 0; padding: 0;  
            display: flex; justify-content: center; align-items: center;  
            min-height: 100vh; overflow: hidden;  
            font-family: 'Georgia', serif;  
            touch-action: none;  
            user-select: none; -webkit-user-select: none;  
        }  
        #canvas-container {  
            position: relative; width: 100vw; height: 100vh;  
            display: flex; justify-content: center; align-items: center;  
            overflow: hidden;  
        }  
        canvas {  
            display: block;  
            box-shadow: 0 25px 60px rgba(0,0,0,0.95);  
            border-radius: 8px; max-width: 100%; max-height: 100%; object-fit: contain;  
        }  
        /* Splash Screen with subtle blur overlay showing canvas silhouette */  
        #splash-screen {  
            position: absolute; inset: 0; z-index: 50;  
            background: rgba(12, 5, 15, 0.75);  
            backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);  
            display: flex; flex-direction: column; justify-content: center; align-items: center;  
            cursor: pointer; transition: opacity 1.4s ease, visibility 1.4s ease;  
        }  
        #splash-screen.hidden { opacity: 0; visibility: hidden; pointer-events: none; }  
        .splash-title {  
            color: #fff; font-size: 2.3rem; font-style: italic;  
            text-shadow: 0 0 25px rgba(255, 180, 100, 0.8);  
            margin-bottom: 15px; text-align: center; padding: 0 20px;  
        }  
        .splash-sub {  
            color: rgba(255, 235, 210, 0.9); font-size: 1.05rem;  
            letter-spacing: 2px; text-transform: uppercase;  
            animation: pulseText 2.2s infinite ease-in-out;  
        }  
        @keyframes pulseText {  
            0%, 100% { opacity: 0.4; transform: scale(0.98); }  
            50% { opacity: 1; transform: scale(1.02); }  
        }  
        .ui-btn {  
            position: absolute; z-index: 10;  
            background: rgba(255, 255, 255, 0.12);  
            backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);  
            border: 1px solid rgba(255, 255, 255, 0.25);  
            color: #fff; padding: 10px 18px; border-radius: 20px;  
            cursor: pointer; font-size: 13px; letter-spacing: 1px;  
            transition: all 0.3s ease; box-shadow: 0 4px 15px rgba(0,0,0,0.4);  
        }  
        .ui-btn:hover { background: rgba(255, 255, 255, 0.28); transform: translateY(-2px); }  
        #fullscreen-btn { top: 20px; left: 20px; }  
        #replay-btn {  
            bottom: 25px; left: 50%; transform: translateX(-50%) translateY(20px);  
            opacity: 0; pointer-events: none; transition: opacity 1.8s ease, transform 1.8s ease;  
        }  
        #replay-btn.visible { opacity: 1; pointer-events: auto; transform: translateX(-50%) translateY(0); }  /* Floating UI letter container */  
    #letter-container {  
        position: absolute; top: 50%; left: 50%;  
        transform: translate(-50%, -50%) scale(0.8);  
        width: 88%; max-width: 520px;  
        background: #fdfbf7;  
        border-radius: 12px; padding: 35px 30px;  
        box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), inset 0 0 40px rgba(210, 180, 140, 0.2);  
        border: 1px solid #ebdccb;  
        color: #2c221e; text-align: center;  
        opacity: 0; pointer-events: none; z-index: 30;  
        transition: opacity 2.5s ease, transform 2.5s cubic-bezier(0.16, 1, 0.3, 1);  
    }  
    #letter-container.show {  
        opacity: 0.96; pointer-events: auto;  
        animation: gentleFloat 4s ease-in-out infinite alternate;  
    }  
    @keyframes gentleFloat {  
        0% { transform: translate(-50%, -50%) translateY(-3px) rotate(-0.3deg) scale(1); }  
        100% { transform: translate(-50%, -50%) translateY(3px) rotate(0.3deg) scale(1); }  
    }  

    .note-title {  
        font-size: 2.2rem; font-style: italic; color: #8b263e;  
        margin-bottom: 18px; text-shadow: 0 1px 2px rgba(0,0,0,0.1);  
    }  
    .note-body {  
        font-size: 1.1rem; line-height: 1.6; font-style: italic;  
        color: #4a3831; margin-bottom: 12px;  
    }  

    #wish-prompt {  
        position: absolute; top: 12%; left: 50%; transform: translateX(-50%);  
        color: rgba(255, 245, 220, 0.92); font-size: 1.4rem; font-style: italic;  
        letter-spacing: 2px; text-shadow: 0 0 12px rgba(255, 220, 150, 0.8);  
        opacity: 0; pointer-events: none; z-index: 25;  
        transition: opacity 1.2s ease, transform 1.2s ease;  
    }  
    #wish-prompt.show { opacity: 1; transform: translateX(-50%) translateY(5px); }  

    @media (max-width: 600px) {  
        .note-title { font-size: 1.7rem; }  
        .note-body { font-size: 0.95rem; }  
        .ui-btn { padding: 8px 14px; font-size: 11px; }  
        #wish-prompt { font-size: 1.1rem; }  
    }  
</style>

</head>  
<body>  <div id="canvas-container">  
    <div id="splash-screen">  
        <div class="splash-title">A Small Gift for You</div>  
        <div class="splash-sub">✨ Tap Anywhere to Begin ✨</div>  
    </div>  <button id="fullscreen-btn" class="ui-btn">⛶ Fullscreen</button>  
<button id="replay-btn" class="ui-btn">↻ Replay</button>  

<div id="wish-prompt">Make a wish...</div>  

<div id="letter-container">  
    <div class="note-title">Happy Birthday ❤️</div>  
    <div class="note-body">Some people make the world feel softer, warmer, and brighter... just by being in it.</div>  
    <div class="note-body">Thank you for being the light that quietly healed parts of me.</div>  
</div>  

<canvas id="canvas"></canvas>

</div>  <script>  
// Canvas & Offscreen Buffer Setup  
const canvas = document.getElementById('canvas');  
const ctx = canvas.getContext('2d');  
const V_WIDTH = 800;  
const V_HEIGHT = 800;  
  
// Offscreen buffer for background depth-of-field blur  
const blurCanvas = document.createElement('canvas');  
blurCanvas.width = V_WIDTH;  
blurCanvas.height = V_HEIGHT;  
const blurCtx = blurCanvas.getContext('2d');  
blurCtx.filter = "blur(4px)";  
  
let dpr = window.devicePixelRatio || 1;  
let scaleRatio = 1;  
let activeTimers = [];  
let activeAudioNodes = [];  
let isStarted = false;  
  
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
  
function registerAudioNode(node) {  
    activeAudioNodes.push(node);  
    return node;  
}  
  
function cleanupAudioNodes() {  
    activeAudioNodes.forEach(node => {  
        try {  
            if (node.stop) node.stop();  
            node.disconnect();  
        } catch (e) {}  
    });  
    activeAudioNodes = [];  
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
  
    ctx.setTransform(1, 0, 0, 1, 0, 0);  
    ctx.scale(scaleRatio * dpr, scaleRatio * dpr);  
}  
window.addEventListener('resize', resizeCanvas);  
resizeCanvas();  
  
// Gradient Cache Engine  
const GradientCache = {  
    sky: null,  
    moonRay: null,  
    paperLeft: null,  
    paperRight: null,  
    leaf: null,  
    fireflyGlow: null,  
    init(ctx) {  
        this.moonRay = ctx.createRadialGradient(0, 0, 20, 0, 0, 500);  
        this.moonRay.addColorStop(0, 'rgba(215, 230, 255, 0.15)');  
        this.moonRay.addColorStop(0.5, 'rgba(180, 210, 255, 0.04)');  
        this.moonRay.addColorStop(1, 'rgba(0, 0, 0, 0)');  
  
        this.paperLeft = ctx.createLinearGradient(200, 480, 380, 760);  
        this.paperLeft.addColorStop(0, '#e0caa4');  
        this.paperLeft.addColorStop(1, '#94744b');  
  
        this.paperRight = ctx.createLinearGradient(580, 480, 400, 760);  
        this.paperRight.addColorStop(0, '#f2e0bf');  
        this.paperRight.addColorStop(1, '#a8865a');  
  
        this.leaf = ctx.createRadialGradient(0, 0, 2, 0, 0, 20);  
        this.leaf.addColorStop(0, '#a2bca6');  
        this.leaf.addColorStop(0.6, '#6b8e73');  
        this.leaf.addColorStop(1, '#3d5944');  
  
        this.fireflyGlow = ctx.createRadialGradient(0, 0, 0, 0, 0, 8);  
        this.fireflyGlow.addColorStop(0, 'rgba(255, 235, 130, 0.8)');  
        this.fireflyGlow.addColorStop(1, 'rgba(255, 235, 130, 0)');  
    },  
    getSky(ctx, transition) {  
        const step = Math.floor(transition * 60);  
        if (this.skyStep === step && this.sky) return this.sky;  
        this.skyStep = step;  
        const t = step / 60;  
  
        const topR = Math.round(235 * (1 - t) + 4 * t);  
        const topG = Math.round(110 * (1 - t) + 4 * t);  
        const topB = Math.round(75 * (1 - t) + 12 * t);  
        const botR = Math.round(255 * (1 - t) + 2 * t);  
        const botG = Math.round(190 * (1 - t) + 2 * t);  
        const botB = Math.round(120 * (1 - t) + 6 * t);  
  
        const skyGrad = ctx.createLinearGradient(0, 0, 0, V_HEIGHT);  
        skyGrad.addColorStop(0, `rgb(${topR}, ${topG}, ${topB})`);  
        skyGrad.addColorStop(1, `rgb(${botR}, ${botG}, ${botB})`);  
        this.sky = skyGrad;  
        return skyGrad;  
    }  
};  
GradientCache.init(ctx);  
  
// Interactive Wind / Pointer Dynamics  
let userTouchWind = 0;  
let touchX = null;  
  
function handlePointerMove(e) {  
    if (!isStarted) return;  
    const clientX = e.touches ? e.touches[0].clientX : e.clientX;  
    if (touchX !== null) {  
        const delta = clientX - touchX;  
        userTouchWind += delta * 0.15;  
    }  
    touchX = clientX;  
}  
  
window.addEventListener('pointerdown', (e) => { touchX = e.clientX; });  
window.addEventListener('pointermove', handlePointerMove);  
window.addEventListener('pointerup', () => { touchX = null; });  
window.addEventListener('touchstart', (e) => { if(e.touches[0]) touchX = e.touches[0].clientX; });  
window.addEventListener('touchmove', handlePointerMove);  
window.addEventListener('touchend', () => { touchX = null; });  
  
// Web Audio - Organic Music Box Synthesizer  
let audioCtx = null;  
let masterGain = null;  
let reverbNode = null;  
let windGain = null, birdsGain = null, cricketsGain = null;  
  
function initAudioEngine() {  
    const AudioContext = window.AudioContext || window.webkitAudioContext;  
    audioCtx = new AudioContext();  
  
    masterGain = registerAudioNode(audioCtx.createGain());  
    masterGain.gain.setValueAtTime(0.75, audioCtx.currentTime);  
  
    const rate = audioCtx.sampleRate;  
    const length = rate * 2.5;  
    const impulse = audioCtx.createBuffer(2, length, rate);  
    const left = impulse.getChannelData(0);  
    const right = impulse.getChannelData(1);  
  
    for (let i = 0; i < length; i++) {  
        const decay = Math.exp(-i / (rate * 0.4));  
        left[i] = (Math.random() * 2 - 1) * decay;  
        right[i] = (Math.random() * 2 - 1) * decay;  
    }  
  
    reverbNode = registerAudioNode(audioCtx.createConvolver());  
    reverbNode.buffer = impulse;  
  
    masterGain.connect(audioCtx.destination);  
    masterGain.connect(reverbNode);  
    reverbNode.connect(audioCtx.destination);  
  
    initAmbientSoundscape();  
}  
  
function initAmbientSoundscape() {  
    const bufferSize = 2 * audioCtx.sampleRate;  
    const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);  
    const output = noiseBuffer.getChannelData(0);  
    let b0 = 0, b1 = 0, b2 = 0, b3 = 0, b4 = 0, b5 = 0, b6 = 0;  
    for (let i = 0; i < bufferSize; i++) {  
        const white = Math.random() * 2 - 1;  
        b0 = 0.99886 * b0 + white * 0.0555179;  
        b1 = 0.99332 * b1 + white * 0.0750759;  
        b2 = 0.96900 * b2 + white * 0.1538520;  
        b3 = 0.86650 * b3 + white * 0.3104856;  
        b4 = 0.55000 * b4 + white * 0.5329522;  
        b5 = -0.7616 * b5 - white * 0.0168980;  
        output[i] = b0 + b1 + b2 + b3 + b4 + b5 + b6 + white * 0.5362;  
        output[i] *= 0.011;  
        b6 = white * 0.115926;  
    }  
  
    const whiteNoise = registerAudioNode(audioCtx.createBufferSource());  
    whiteNoise.buffer = noiseBuffer;  
    whiteNoise.loop = true;  
  
    const windFilter = registerAudioNode(audioCtx.createBiquadFilter());  
    windFilter.type = 'lowpass';  
    windFilter.frequency.value = 320;  
  
    windGain = registerAudioNode(audioCtx.createGain());  
    windGain.gain.setValueAtTime(0.06, audioCtx.currentTime);  
  
    whiteNoise.connect(windFilter);  
    windFilter.connect(windGain);  
    windGain.connect(masterGain);  
    whiteNoise.start();  
  
    birdsGain = registerAudioNode(audioCtx.createGain());  
    birdsGain.gain.setValueAtTime(0.05, audioCtx.currentTime);  
    birdsGain.connect(masterGain);  
  
    cricketsGain = registerAudioNode(audioCtx.createGain());  
    cricketsGain.gain.setValueAtTime(0.0, audioCtx.currentTime);  
    cricketsGain.connect(masterGain);  
    startCricketsLoop();  
}  
  
function startCricketsLoop() {  
    if (!audioCtx) return;  
    const osc = registerAudioNode(audioCtx.createOscillator());  
    const mod = registerAudioNode(audioCtx.createOscillator());  
    const modGain = registerAudioNode(audioCtx.createGain());  
  
    osc.type = 'sine';  
    osc.frequency.value = 4500;  
    mod.type = 'square';  
    mod.frequency.value = 20;  
  
    modGain.gain.value = 0.02;  
    mod.connect(modGain.gain);  
  
    osc.connect(cricketsGain);  
    osc.start();  
    mod.start();  
}  
  
function updateAmbientFades(nightProgress) {  
    if (!audioCtx || !birdsGain || !cricketsGain) return;  
    const now = audioCtx.currentTime;  
    birdsGain.gain.setTargetAtTime(Math.max(0, 0.05 * (1 - nightProgress * 1.5)), now, 0.5);  
    cricketsGain.gain.setTargetAtTime(Math.max(0, 0.02 * (nightProgress - 0.3) * 1.4), now, 0.5);  
}  
  
const noteFreqs = {  
    'C4': 261.63, 'Eb4': 311.13, 'F4': 349.23, 'G4': 392.00, 'Bb4': 466.16,  
    'C5': 523.25, 'Eb5': 622.25, 'F5': 698.46, 'G5': 783.99, 'Ab5': 830.61, 'Bb5': 932.33  
};  
  
// Organic Music Box Timbre Synthesizer  
function playOrganicTone(note, timeDelay = 0, volume = 0.35, pan = 0) {  
    if (!audioCtx) return;  
  
    safeSetTimeout(() => {  
        if (!audioCtx) return;  
        const freq = noteFreqs[note] || 440;  
        const now = audioCtx.currentTime;  
  
        // Primary fundamental tine strike  
        const oscFundamental = registerAudioNode(audioCtx.createOscillator());  
        oscFundamental.type = 'sine';  
        oscFundamental.frequency.setValueAtTime(freq, now);  
  
        // High metallic overtone characteristic of music box tines  
        const oscOvertone = registerAudioNode(audioCtx.createOscillator());  
        oscOvertone.type = 'sine';  
        oscOvertone.frequency.setValueAtTime(freq * 4.02, now);  
  
        // Percussive acoustic wood click simulation  
        const clickOsc = registerAudioNode(audioCtx.createOscillator());  
        const clickFilter = registerAudioNode(audioCtx.createBiquadFilter());  
        clickOsc.type = 'triangle';  
        clickOsc.frequency.setValueAtTime(120, now);  
        clickFilter.type = 'bandpass';  
        clickFilter.frequency.value = 800;  
  
        const mainGain = registerAudioNode(audioCtx.createGain());  
        const overtoneGain = registerAudioNode(audioCtx.createGain());  
        const clickGain = registerAudioNode(audioCtx.createGain());  
  
        // Fast decay envelopes  
        mainGain.gain.setValueAtTime(0.001, now);  
        mainGain.gain.linearRampToValueAtTime(volume, now + 0.004);  
        mainGain.gain.exponentialRampToValueAtTime(0.0001, now + 2.8);  
  
        overtoneGain.gain.setValueAtTime(volume * 0.22, now);  
        overtoneGain.gain.exponentialRampToValueAtTime(0.0001, now + 0.35);  
  
        clickGain.gain.setValueAtTime(volume * 0.15, now);  
        clickGain.gain.exponentialRampToValueAtTime(0.0001, now + 0.02);  
  
        let panner = null;  
        if (audioCtx.createStereoPanner) {  
            panner = registerAudioNode(audioCtx.createStereoPanner());  
            panner.pan.value = pan;  
        }  
  
        oscFundamental.connect(mainGain);  
        oscOvertone.connect(overtoneGain);  
        clickOsc.connect(clickFilter);  
        clickFilter.connect(clickGain);  
  
        const combineNode = registerAudioNode(audioCtx.createGain());  
        mainGain.connect(combineNode);  
        overtoneGain.connect(combineNode);  
        clickGain.connect(combineNode);  
  
        if (panner) {  
            combineNode.connect(panner);  
            panner.connect(masterGain);  
        } else {  
            combineNode.connect(masterGain);  
        }  
  
        oscFundamental.start(now);  
        oscOvertone.start(now);  
        clickOsc.start(now);  
  
        oscFundamental.stop(now + 2.9);  
        oscOvertone.stop(now + 0.4);  
        clickOsc.stop(now + 0.03);  
  
        safeSetTimeout(() => {  
            try {  
                oscFundamental.disconnect(); oscOvertone.disconnect(); clickOsc.disconnect();  
                mainGain.disconnect(); overtoneGain.disconnect(); clickGain.disconnect();  
                combineNode.disconnect(); if (panner) panner.disconnect();  
            } catch (e) {}  
        }, 3000);  
    }, timeDelay * 1000);  
}  
  
const bloomMelodyTimeline = [  
    { note: 'C4', delay: 1.0, pan: -0.3, targetType: 'tulip' },  
    { note: 'G4', delay: 2.6, pan: 0.2, targetType: 'tulip' },  
    { note: 'Eb4', delay: 4.2, pan: -0.4, targetType: 'daisy' },  
    { note: 'Bb4', delay: 5.8, pan: 0.3, targetType: 'daisy' },  
    { note: 'C5', delay: 7.4, pan: -0.2, targetType: 'babysbreath' },  
    { note: 'Eb5', delay: 9.0, pan: 0.4, targetType: 'accent_forgetmenot' },  
    { note: 'G5', delay: 11.2, pan: 0.1, targetType: 'sunflower' } // Sunflower delay slightly pushed  
];  
  
function scheduleMusicMelody() {  
    bloomMelodyTimeline.forEach(s => playOrganicTone(s.note, s.delay, 0.38, s.pan));  
}  
  
function playClimaxChord() {  
    playOrganicTone('Ab4', 0.0, 0.35, -0.2);  
    playOrganicTone('C5', 0.12, 0.35, 0.0);  
    playOrganicTone('Eb5', 0.24, 0.35, 0.2);  
    playOrganicTone('Bb5', 0.4, 0.45, 0.0);  
}  
  
const splashScreen = document.getElementById('splash-screen');  
splashScreen.addEventListener('click', async () => {  
    if (isStarted) return;  
    initAudioEngine();  
    if (audioCtx && audioCtx.state === 'suspended') await audioCtx.resume();  
  
    splashScreen.classList.add('hidden');  
    isStarted = true;  
    time = 0.0;  
    scheduleMusicMelody();  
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
  
// Physics Stem Engine  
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
                baseX: x, baseY: y, x: x, y: y, vx: 0, weight: Math.pow(t, 1.8)  
            });  
        }  
    }  
  
    update(wind, dt) {  
        for (let i = 1; i <= this.segments; i++) {  
            let p = this.pts[i];  
            let targetX = p.baseX + wind * p.weight * 3.5;  
            let forceX = (targetX - p.x) * 10.0;  
            p.vx = (p.vx + forceX * dt) * 0.82;  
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
  
// Botanical Data Configuration  
const stemsData = [  
    { start: [400, 760], ctrl1: [280, 600], ctrl2: [150, 480], end: [180, 310], type: "fern", depth: 0.45, stemWidth: 4.5, tilt: -0.2 },  
    { start: [400, 760], ctrl1: [520, 600], ctrl2: [650, 480], end: [670, 290], type: "eucalyptus", depth: 0.50, stemWidth: 5.0, tilt: 0.22 },  
    { start: [410, 760], ctrl1: [290, 620], ctrl2: [220, 450], end: [220, 260], type: "grass", depth: 0.52, stemWidth: 2.5, tilt: -0.15 },  
    { start: [390, 760], ctrl1: [510, 620], ctrl2: [580, 450], end: [600, 250], type: "grass", depth: 0.55, stemWidth: 2.5, tilt: 0.18 },  
    { start: [435, 760], ctrl1: [310, 610], ctrl2: [200, 480], end: [235, 350], type: "tulip", depth: 0.72, stemWidth: 6.4, hueShift: -14, lightShift: -4, size: 54, tilt: -0.12 },  
    { start: [365, 760], ctrl1: [490, 590], ctrl2: [620, 460], end: [655, 320], type: "tulip", depth: 0.78, stemWidth: 7.1, hueShift: 12, lightShift: 5, size: 57, tilt: 0.15 },  
    { start: [420, 760], ctrl1: [320, 620], ctrl2: [260, 460], end: [280, 330], type: "babysbreath", depth: 0.82, stemWidth: 3.2, tilt: -0.1 },  
    { start: [380, 760], ctrl1: [480, 620], ctrl2: [540, 460], end: [520, 320], type: "babysbreath", depth: 0.82, stemWidth: 3.2, tilt: 0.12 },  
    { start: [415, 760], ctrl1: [370, 620], ctrl2: [270, 490], end: [315, 410], type: "daisy", depth: 0.88, stemWidth: 5.6, hueShift: 8, lightShift: 0, size: 59, tilt: -0.08 },  
    { start: [385, 760], ctrl1: [350, 590], ctrl2: [335, 440], end: [345, 285], type: "tulip", depth: 0.95, stemWidth: 8.2, hueShift: 0, lightShift: 2, size: 63, tilt: 0.05 },  
    { start: [395, 760], ctrl1: [440, 620], ctrl2: [500, 490], end: [510, 420], type: "daisy", depth: 0.92, stemWidth: 5.9, hueShift: -6, lightShift: 4, size: 55, tilt: 0.1 },  
    { start: [400, 760], ctrl1: [390, 610], ctrl2: [380, 480], end: [375, 370], type: "accent_forgetmenot", depth: 0.97, stemWidth: 3.8, size: 22, tilt: -0.05 },  
    { start: [405, 760], ctrl1: [415, 580], ctrl2: [390, 380], end: [400, 210], type: "sunflower", depth: 1.0, stemWidth: 10.2, hueShift: 4, lightShift: 0, size: 98, tilt: -0.04 },  
    { start: [375, 760], ctrl1: [460, 590], ctrl2: [560, 440], end: [555, 305], type: "daisy", depth: 0.98, stemWidth: 6.3, hueShift: -2, lightShift: 6, size: 63, tilt: 0.08 }  
];  
  
function initBotanicalVariations() {  
    stemsData.forEach(s => {  
        s.physics = new PhysicsStem({ start: s.start, ctrl1: s.ctrl1, ctrl2: s.ctrl2, end: s.end });  
          
        const syncMatch = bloomMelodyTimeline.find(m => m.targetType === s.type);  
        if (syncMatch) {  
            s.actualDelay = syncMatch.delay;  
        } else {  
            s.actualDelay = (s.type === 'fern' || s.type === 'eucalyptus' || s.type === 'grass') ? 0.2 : 3.0;  
        }  
  
        s.growthSpeed = (s.type === 'sunflower') ? 0.32 : 0.4; // Slower centerpiece growth  
        s.hasSpawnedPetals = false;  
        if (s.size) s.sizeVar = s.size * (0.94 + Math.random() * 0.12);  
  
        s.dewDrops = Array.from({ length: Math.random() < 0.6 ? 2 : 0 }, () => ({  
            rx: (Math.random() - 0.5) * 22,  
            ry: (Math.random() - 0.5) * 22,  
            size: 1.5 + Math.random() * 1.5  
        }));  
    });  
}  
initBotanicalVariations();  
stemsData.sort((a, b) => a.depth - b.depth);  
  
function drawGoldenHourNightSky(ctx, transitionProgress) {  
    ctx.fillStyle = GradientCache.getSky(ctx, transitionProgress);  
    ctx.fillRect(0, 0, V_WIDTH, V_HEIGHT);  
  
    if (transitionProgress > 0.2) {  
        const starAlphaBase = (transitionProgress - 0.2) / 0.8;  
        backgroundStars.forEach(s => {  
            const twinkle = 0.5 + Math.sin(time * s.twinkleSpeed + s.phase) * 0.5;  
            ctx.fillStyle = "rgba(255, 250, 240, 0.95)";  
            ctx.globalAlpha = s.alpha * starAlphaBase * twinkle;  
            ctx.beginPath();  
            ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);  
            ctx.fill();  
        });  
        ctx.globalAlpha = 1.0;  
    }  
  
    if (transitionProgress > 0.4) {  
        const moonAlpha = (transitionProgress - 0.4) / 0.6;  
        const moonX = V_WIDTH * 0.78;  
        const moonY = 110;  
  
        ctx.save();  
        ctx.globalAlpha = moonAlpha;  
  
        ctx.save();  
        ctx.translate(moonX, moonY);  
        ctx.fillStyle = GradientCache.moonRay;  
        ctx.beginPath();  
        ctx.arc(0, 0, 500, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
  
        ctx.fillStyle = "rgba(255, 252, 245, 0.95)";  
        ctx.beginPath();  
        ctx.arc(moonX, moonY, 22, 0, Math.PI * 2);  
        ctx.fill();  
  
        ctx.fillStyle = "#04040c";  
        ctx.beginPath();  
        ctx.arc(moonX - 7, moonY - 5, 19, 0, Math.PI * 2);  
        ctx.fill();  
  
        ctx.restore();  
    }  
}  
  
const backgroundStars = Array.from({ length: 65 }, () => ({  
    x: Math.random() * V_WIDTH,  
    y: Math.random() * V_HEIGHT,  
    size: 0.6 + Math.random() * 1.8,  
    alpha: 0.2 + Math.random() * 0.8,  
    twinkleSpeed: 1.5 + Math.random() * 3.0,  
    phase: Math.random() * Math.PI * 2  
}));  
  
const fireflies = Array.from({ length: 28 }, () => ({  
    x: Math.random() * V_WIDTH,  
    y: Math.random() * V_HEIGHT,  
    vx: (Math.random() - 0.5) * 0.4,  
    vy: -0.2 - Math.random() * 0.3,  
    size: 1.5 + Math.random() * 1.8,  
    pulse: Math.random() * Math.PI * 2  
}));  
  
let detachedPetals = [];  
  
function spawnDetachedPetals(x, y, hue = 340) {  
    for (let i = 0; i < 3; i++) {  
        detachedPetals.push({  
            x: x + (Math.random() - 0.5) * 20,  
            y: y + (Math.random() - 0.5) * 20,  
            vx: (Math.random() - 0.5) * 0.8,  
            vy: 0.6 + Math.random() * 0.8,  
            rot: Math.random() * Math.PI * 2,  
            vRot: (Math.random() - 0.5) * 0.05,  
            size: 5 + Math.random() * 5,  
            hue: hue,  
            alpha: 0.9  
        });  
    }  
}  
  
function updateAndDrawFallingPetals(ctx, wind) {  
    detachedPetals.forEach((p) => {  
        p.x += p.vx + wind * 0.05;  
        p.y += p.vy;  
        p.rot += p.vRot;  
        p.alpha -= 0.0015;  
  
        ctx.save();  
        ctx.translate(p.x, p.y);  
        ctx.rotate(p.rot);  
        ctx.fillStyle = `hsla(${p.hue}, 85%, 60%, ${Math.max(0, p.alpha)})`;  
        ctx.beginPath();  
        ctx.ellipse(0, 0, p.size, p.size * 0.5, 0, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
    });  
    detachedPetals = detachedPetals.filter(p => p.alpha > 0 && p.y < V_HEIGHT + 20);  
}  
  
const butterflies = [  
    { x: -40, y: 300, vx: 1.8, vy: -0.4, scale: 0.8, alpha: 1.0, wingAngle: 0, seed: 1.2 },  
    { x: -90, y: 380, vx: 2.1, vy: -0.2, scale: 0.65, alpha: 1.0, wingAngle: 1.5, seed: 2.8 }  
];  
  
function updateAndDrawButterflies(ctx, nightProgress) {  
    butterflies.forEach(b => {  
        if (b.alpha <= 0) return;  
  
        b.x += b.vx + Math.cos(time * 1.5 + b.seed) * 0.5;  
        b.y += b.vy + Math.sin(time * 3.2 + b.seed) * 0.9;  
        b.wingAngle = Math.sin(time * 12 + b.seed);  
  
        if (nightProgress > 0.6) b.alpha -= 0.008;  
  
        ctx.save();  
        ctx.translate(b.x, b.y);  
        ctx.scale(b.scale, b.scale);  
        ctx.globalAlpha = Math.max(0, b.alpha);  
  
        ctx.fillStyle = "#ffb347";  
        ctx.save();  
        ctx.scale(Math.cos(b.wingAngle), 1);  
        ctx.beginPath();  
        ctx.ellipse(-8, -6, 12, 7, -0.4, 0, Math.PI * 2);  
        ctx.ellipse(8, -6, 12, 7, 0.4, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
  
        ctx.fillStyle = "#331a00";  
        ctx.fillRect(-1.5, -8, 3, 16);  
  
        ctx.restore();  
    });  
}  
  
let shootingStar = { x: 0, y: 0, vx: 0, vy: 0, active: false, alpha: 0 };  
  
function triggerShootingStar() {  
    shootingStar = {  
        x: V_WIDTH * 0.5 + Math.random() * 100,  
        y: 40,  
        vx: -5.5,  
        vy: 2.8,  
        active: true,  
        alpha: 1.0  
    };  
  
    const wishUI = document.getElementById('wish-prompt');  
    wishUI.classList.add('show');  
    safeSetTimeout(() => { wishUI.classList.remove('show'); }, 2400);  
}  
  
function updateAndDrawShootingStar(ctx) {  
    if (!shootingStar.active) return;  
    shootingStar.x += shootingStar.vx;  
    shootingStar.y += shootingStar.vy;  
    shootingStar.alpha -= 0.015;  
  
    if (shootingStar.alpha <= 0) { shootingStar.active = false; return; }  
  
    ctx.save();  
    ctx.strokeStyle = `rgba(255, 255, 240, ${shootingStar.alpha})`;  
    ctx.lineWidth = 2;  
    ctx.beginPath();  
    ctx.moveTo(shootingStar.x, shootingStar.y);  
    ctx.lineTo(shootingStar.x - shootingStar.vx * 8, shootingStar.y - shootingStar.vy * 8);  
    ctx.stroke();  
    ctx.restore();  
}  
  
let endingLetterPetal = null;  
  
function spawnEndingLetterPetal() {  
    endingLetterPetal = {  
        x: V_WIDTH * 0.5 + (Math.random() - 0.5) * 40,  
        y: V_HEIGHT * 0.35,  
        targetY: V_HEIGHT * 0.52 + (Math.random() - 0.5) * 20,  
        rot: 0,  
        size: 7,  
        alpha: 1.0  
    };  
}  
  
function updateAndDrawEndingPetal(ctx) {  
    if (!endingLetterPetal) return;  
    if (endingLetterPetal.y < endingLetterPetal.targetY) {  
        endingLetterPetal.y += 0.4;  
        endingLetterPetal.rot += 0.01;  
        endingLetterPetal.x += Math.sin(time * 2) * 0.3;  
    }  
  
    ctx.save();  
    ctx.translate(endingLetterPetal.x, endingLetterPetal.y);  
    ctx.rotate(endingLetterPetal.rot);  
    ctx.fillStyle = "rgba(220, 50, 80, 0.92)";  
    ctx.beginPath();  
    ctx.ellipse(0, 0, endingLetterPetal.size, endingLetterPetal.size * 0.55, 0, 0, Math.PI * 2);  
    ctx.fill();  
    ctx.restore();  
}  
  
// Drawing Botanical Elements  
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
        ctx.scale(leafSize / 20, leafSize / 20);  
  
        ctx.fillStyle = GradientCache.leaf;  
        ctx.beginPath();  
        ctx.ellipse(10, 0, 12, 8, 0, 0, Math.PI * 2);  
        ctx.fill();  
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
  
function drawBabysBreath(ctx, x, y, stem, progress, windAngle) {  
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
  
        if (progress > 0.3) {  
            const blossomScale = Math.min(1.0, (progress - 0.3) / 0.7);  
            ctx.fillStyle = "rgba(255, 252, 248, 0.95)";  
            ctx.beginPath();  
            ctx.arc(cx, cy, 2.8 * blossomScale, 0, Math.PI * 2);  
            ctx.fill();  
        }  
    }  
    ctx.restore();  
}  
  
function drawForgetMeNotAccent(ctx, x, y, stem, progress, windAngle) {  
    if (progress <= 0) return;  
    const s = stem.sizeVar * progress;  
  
    ctx.save();  
    ctx.translate(x, y);  
    ctx.rotate(windAngle * 0.4 + stem.tilt);  
  
    ctx.fillStyle = '#72aee6';  
    for (let i = 0; i < 5; i++) {  
        const angle = (i / 5) * Math.PI * 2;  
        ctx.save();  
        ctx.rotate(angle);  
        ctx.beginPath();  
        ctx.ellipse(0, s * 0.3, s * 0.2, s * 0.3, 0, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
    }  
    ctx.fillStyle = '#ffdb4d';  
    ctx.beginPath();  
    ctx.arc(0, 0, s * 0.15, 0, Math.PI * 2);  
    ctx.fill();  
    ctx.restore();  
}  
  
function drawAsymmetricPetal(ctx, width, height, offsetX, curveLeft, curveRight, colorBase, colorMid, colorTip) {  
    ctx.save();  
    ctx.translate(offsetX, 0);  
    ctx.fillStyle = colorMid;  
    ctx.beginPath();  
    ctx.moveTo(0, 0);  
    ctx.bezierCurveTo(-width * curveLeft, -height * 0.3, -width * (curveLeft + 0.2), -height * 0.78, 0, -height);  
    ctx.bezierCurveTo(width * curveRight, -height * 0.68, width * (curveRight - 0.1), -height * 0.28, 0, 0);  
    ctx.fill();  
    ctx.restore();  
}  
  
function drawMoonlightReflection(ctx, radius, nightProgress) {  
    if (nightProgress <= 0.3) return;  
    const moonAlpha = (nightProgress - 0.3) * 0.35;  
    ctx.save();  
    ctx.fillStyle = `rgba(200, 230, 255, ${moonAlpha})`;  
    ctx.beginPath();  
    ctx.arc(0, 0, radius, 0, Math.PI * 2);  
    ctx.fill();  
    ctx.restore();  
}  
  
function drawDewdrops(ctx, dewDrops, progress) {  
    if (progress < 0.8) return;  
    dewDrops.forEach(drop => {  
        ctx.save();  
        ctx.translate(drop.rx, drop.ry);  
        ctx.fillStyle = "rgba(255, 255, 255, 0.75)";  
        ctx.beginPath();  
        ctx.arc(0, 0, drop.size, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.fillStyle = "#ffffff";  
        ctx.beginPath();  
        ctx.arc(-drop.size * 0.3, -drop.size * 0.3, drop.size * 0.35, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
    });  
}  
  
function drawTulip(ctx, x, y, stem, progress, windAngle, nightProgress) {  
    if (progress <= 0) return;  
    const breath = 1.0 + Math.sin(time * 2.2) * 0.025;  
    const headSway = Math.sin(time * 2.8 + stem.depth) * 0.05;  
    const s = stem.sizeVar * breath;  
  
    ctx.save();  
    ctx.translate(x, y);  
    ctx.rotate(windAngle * 0.4 + stem.tilt + headSway);  
  
    ctx.fillStyle = "rgba(10, 20, 10, 0.28)";  
    ctx.beginPath();  
    ctx.ellipse(0, 12, s * 0.35, s * 0.15, 0, 0, Math.PI * 2);  
    ctx.fill();  
  
    const outerP = Math.min(1.0, progress / 0.55);  
    const innerP = Math.max(0.0, (progress - 0.35) / 0.65);  
  
    const baseColor = `hsl(${338 + stem.hueShift}, 82%, ${(26 + stem.lightShift) * stem.depth}%)`;  
    const midColor = `hsl(${342 + stem.hueShift}, 88%, ${(48 + stem.lightShift) * stem.depth}%)`;  
    const frontColor = `hsl(${348 + stem.hueShift}, 92%, ${(62 + stem.lightShift) * stem.depth}%)`;  
  
    ctx.save();  
    ctx.rotate(-0.35 * outerP);  
    drawAsymmetricPetal(ctx, s * 0.36, s * 0.88, -2, 1.2, 0.75, baseColor, midColor, frontColor);  
    ctx.restore();  
  
    ctx.save();  
    ctx.rotate(0.41 * outerP);  
    drawAsymmetricPetal(ctx, s * 0.31, s * 0.94, 2, 0.75, 1.15, baseColor, midColor, frontColor);  
    ctx.restore();  
  
    if (innerP > 0) {  
        ctx.save();  
        ctx.rotate(-0.18 * innerP);  
        drawAsymmetricPetal(ctx, s * 0.40, s * 0.98 * innerP, 0, 1.3, 0.8, midColor, frontColor, '#fff0f5');  
        ctx.restore();  
    }  
  
    drawMoonlightReflection(ctx, s * 0.5, nightProgress);  
    drawDewdrops(ctx, stem.dewDrops, progress);  
    ctx.restore();  
}  
  
function drawDaisy(ctx, x, y, stem, progress, windAngle, nightProgress) {  
    if (progress <= 0) return;  
    const radius = (stem.sizeVar / 2);  
    const numPetals = 14;  
    const headSway = Math.cos(time * 2.4 + stem.depth) * 0.04;  
  
    ctx.save();  
    ctx.translate(x, y);  
    ctx.rotate(windAngle * 0.4 + stem.tilt + headSway);  
  
    ctx.fillStyle = "rgba(10, 20, 10, 0.22)";  
    ctx.beginPath();  
    ctx.ellipse(0, 8, radius * 0.6, radius * 0.2, 0, 0, Math.PI * 2);  
    ctx.fill();  
  
    for (let i = 0; i < numPetals; i++) {  
        const angle = ((Math.PI * 2) / numPetals) * i;  
        const pLen = radius * progress;  
        const pW = radius * 0.24;  
  
        ctx.save();  
        ctx.rotate(angle);  
        ctx.fillStyle = `hsl(${45 + stem.hueShift}, 100%, 98%)`;  
        ctx.beginPath();  
        ctx.ellipse(0, pLen / 2, pW / 2, pLen / 2, 0, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
    }  
    ctx.fillStyle = `hsl(${38 + stem.hueShift}, 100%, ${48 * stem.depth}%)`;  
    ctx.beginPath();  
    ctx.arc(0, 0, radius * 0.32 * progress, 0, Math.PI * 2);  
    ctx.fill();  
  
    drawMoonlightReflection(ctx, radius, nightProgress);  
    drawDewdrops(ctx, stem.dewDrops, progress);  
    ctx.restore();  
}  
  
function drawSunflower(ctx, x, y, stem, progress, windAngle, nightProgress) {  
    if (progress <= 0) return;  
    const radius = (stem.sizeVar / 2);  
    const numPetals = 18;  
    const headSway = Math.sin(time * 2.0) * 0.03;  
  
    ctx.save();  
    ctx.translate(x, y);  
    ctx.rotate(windAngle * 0.4 + stem.tilt + headSway);  
  
    ctx.fillStyle = "rgba(10, 20, 10, 0.35)";  
    ctx.beginPath();  
    ctx.ellipse(0, 15, radius * 0.7, radius * 0.25, 0, 0, Math.PI * 2);  
    ctx.fill();  
  
    for (let i = 0; i < numPetals; i++) {  
        const angle = ((Math.PI * 2) / numPetals) * i;  
        const pLen = radius * progress;  
        const pW = radius * 0.22;  
  
        ctx.save();  
        ctx.rotate(angle);  
        ctx.fillStyle = `hsl(${48 + stem.hueShift}, 100%, ${62 * stem.depth}%)`;  
        ctx.beginPath();  
        ctx.ellipse(0, pLen / 2, pW / 2, pLen / 2, 0, 0, Math.PI * 2);  
        ctx.fill();  
        ctx.restore();  
    }  
    ctx.fillStyle = `hsl(20, 60%, ${16 * stem.depth}%)`;  
    ctx.beginPath();  
    ctx.arc(0, 0, radius * 0.42 * progress, 0, Math.PI * 2);  
    ctx.fill();  
  
    drawMoonlightReflection(ctx, radius, nightProgress);  
    drawDewdrops(ctx, stem.dewDrops, progress);  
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
  
    ctx.fillStyle = GradientCache.paperLeft;  
    ctx.beginPath();  
    ctx.moveTo(310 + wind * 0.2, 760);  
    ctx.lineTo(anchorX, 660);  
    ctx.lineTo(210 + wind * 0.5, 500);  
    ctx.fill();  
  
    ctx.fillStyle = GradientCache.paperRight;  
    ctx.beginPath();  
    ctx.moveTo(490 + wind * 0.2, 760);  
    ctx.lineTo(anchorX, 660);  
    ctx.lineTo(590 + wind * 0.5, 500);  
    ctx.fill();  
  
    ctx.fillStyle = "#9e1126";  
    ctx.beginPath();  
    ctx.arc(anchorX, 660, 9.5, 0, Math.PI * 2);  
    ctx.fill();  
  
    const ribbonSway1 = Math.sin(time * 3.5) * 12 + wind * 0.8;  
    const ribbonSway2 = Math.cos(time * 3.0) * 10 + wind * 0.6;  
  
    ctx.strokeStyle = "#9e1126";  
    ctx.lineWidth = 4;  
    ctx.beginPath();  
    ctx.moveTo(anchorX, 660);  
    ctx.quadraticCurveTo(anchorX - 25, 700, anchorX - 35 + ribbonSway1, 740);  
    ctx.moveTo(anchorX, 660);  
    ctx.quadraticCurveTo(anchorX + 25, 700, anchorX + 35 + ribbonSway2, 740);  
    ctx.stroke();  
  
    ctx.restore();  
}  
  
let isResetting = false;  
let resetFadeAlpha = 0.0;  
let isEndingSequence = false;  
let time = 0.0;  
let windVel = 0;  
let targetWind = 0;  
let gustTimer = 0;  
  
// Dynamic Camera Track Properties  
let camZoom = 2.4;  
let camX = 140;  
let camY = -120;  
  
function triggerResetTransition() {  
    if (isResetting) return;  
    isResetting = true;  
    clearAllTimers();  
    cleanupAudioNodes();  
    document.getElementById('replay-btn').classList.remove('visible');  
    document.getElementById('letter-container').classList.remove('show');  
    endingLetterPetal = null;  
}  
  
function performReset() {  
    time = 0.0;  
    isEndingSequence = false;  
    detachedPetals = [];  
    endingLetterPetal = null;  
    camZoom = 2.4;  
    camX = 140;  
    camY = -120;  
    initBotanicalVariations();  
    isResetting = false;  
    if (isStarted) scheduleMusicMelody();  
}  
  
let lastTimestamp = performance.now();  
  
// Single Botanical Stem Rendering  
function renderStem(targetCtx, stem, smoothGrowth) {  
    const pts = stem.physics.pts;  
    const maxIdx = Math.floor(smoothGrowth * (pts.length - 1));  
  
    if (maxIdx >= 1) {  
        targetCtx.lineCap = 'round';  
        for (let i = 0; i < maxIdx; i++) {  
            const p1 = pts[i];  
            const p2 = pts[i + 1];  
            targetCtx.beginPath();  
            targetCtx.moveTo(p1.x, p1.y);  
            targetCtx.lineTo(p2.x, p2.y);  
            targetCtx.lineWidth = Math.max(1.8, stem.stemWidth * stem.depth * (1 - (i / pts.length) * 0.45));  
            targetCtx.strokeStyle = `hsl(130, 45%, ${20 * stem.depth}%)`;  
            targetCtx.stroke();  
        }  
    }  
  
    if (stem.type === 'eucalyptus') drawEucalyptusLeaves(targetCtx, stem, smoothGrowth, windVel);  
    if (stem.type === 'fern') drawFernFrond(targetCtx, stem, smoothGrowth, windVel);  
  
    if (smoothGrowth >= 0.65) {  
        const bloomProgress = Math.min(1.0, (smoothGrowth - 0.65) / 0.35);  
        const tip = stem.physics.getTip();  
        const tipAngle = stem.physics.getTipAngle();  
  
        if (bloomProgress >= 1.0 && !stem.hasSpawnedPetals) {  
            stem.hasSpawnedPetals = true;  
            spawnDetachedPetals(tip.x, tip.y, stem.hueShift ? 340 + stem.hueShift : 45);  
        }  
  
        if (stem.type === 'tulip') drawTulip(targetCtx, tip.x, tip.y, stem, bloomProgress, tipAngle, time / 12.0);  
        else if (stem.type === 'daisy') drawDaisy(targetCtx, tip.x, tip.y, stem, bloomProgress, tipAngle, time / 12.0);  
        else if (stem.type === 'sunflower') drawSunflower(targetCtx, tip.x, tip.y, stem, bloomProgress, tipAngle, time / 12.0);  
        else if (stem.type === 'babysbreath') drawBabysBreath(targetCtx, tip.x, tip.y, stem, bloomProgress, tipAngle);  
        else if (stem.type === 'accent_forgetmenot') drawForgetMeNotAccent(targetCtx, tip.x, tip.y, stem, bloomProgress, tipAngle);  
    }  
}  
  
// Main Render Loop  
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
  
    gustTimer -= dt;  
    if (gustTimer <= 0) {  
        targetWind = (Math.random() - 0.5) * 5.0;  
        gustTimer = 2.0 + Math.random() * 3.0;  
    }  
    windVel += (targetWind + userTouchWind - windVel) * dt * 2.0;  
    userTouchWind *= 0.92;  
  
    const nightProgress = Math.min(1.0, time / 12.0);  
    updateAmbientFades(nightProgress);  
  
    // 4. Extended Centerpiece Sunflower Camera Pacing  
    let targetZoom = 1.0;  
    let targetCamX = 0;  
    let targetCamY = 0;  
  
    if (time < 3.2) {  
        const revealP = time / 3.2;  
        targetZoom = 2.4 - revealP * 0.8;  
        targetCamX = 140 * (1 - revealP);  
        targetCamY = -120 * (1 - revealP);  
    } else if (time < 7.0) { // Extended camera track phase for centerpiece bloom reveal  
        const panP = (time - 3.2) / 3.8;  
        targetZoom = 1.6 - panP * 0.6;  
        targetCamX = -80 * (1 - panP);  
        targetCamY = 50 * (1 - panP);  
    } else {  
        targetZoom = 1.0 + Math.sin(time * 0.15) * 0.03 + (nightProgress * 0.04);  
        targetCamX = Math.sin(time * 0.3) * 10.0;  
        targetCamY = Math.cos(time * 0.2) * 6.0;  
    }  
  
    const easeDt = 1 - Math.exp(-3.8 * dt); // Smooth interpolation  
    camZoom += (targetZoom - camZoom) * easeDt;  
    camX += (targetCamX - camX) * easeDt;  
    camY += (targetCamY - camY) * easeDt;  
  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
    ctx.save();  
    ctx.translate(V_WIDTH / 2 + camX, V_HEIGHT / 2 + camY);  
    ctx.scale(camZoom, camZoom);  
    ctx.translate(-V_WIDTH / 2, -V_HEIGHT / 2);  
  
    // 1. SKY / BACKGROUND PASS  
    drawGoldenHourNightSky(ctx, nightProgress);  
  
    if (nightProgress > 0.8 && Math.random() < 0.002 && !shootingStar.active) {  
        triggerShootingStar();  
    }  
    updateAndDrawShootingStar(ctx);  
    updateAndDrawButterflies(ctx, nightProgress);  
  
    let bloomedThisFrame = 0;  
  
    // Clear offscreen depth buffer  
    blurCtx.clearRect(0, 0, V_WIDTH, V_HEIGHT);  
  
    // Update & Sort Stem Layers  
    stemsData.forEach((stem) => {  
        stem.physics.update(windVel, dt);  
        const evalTime = isStarted ? time : 2.5; // Silhouette rendering preview for splash screen  
        if (evalTime < stem.actualDelay) return;  
  
        const growthProgress = Math.min(1.0, (evalTime - stem.actualDelay) * stem.growthSpeed);  
        const smoothGrowth = growthProgress * growthProgress * (3 - 2 * growthProgress);  
  
        if (smoothGrowth >= 1.0) bloomedThisFrame++;  
  
        if (stem.depth < 0.6) {  
            renderStem(blurCtx, stem, smoothGrowth);  
        } else {  
            renderStem(ctx, stem, smoothGrowth);  
        }  
    });  
  
    // 1. BLURRED BACKGROUND PASS (Correctly rendered OVER Sky, but UNDER Foreground stems)  
    ctx.save();  
    ctx.globalAlpha = 0.88;  
    ctx.drawImage(blurCanvas, 0, 0);  
    ctx.restore();  
  
    // 3. FOREGROUND WRAPPER & PARTICLES PASS  
    updateAndDrawFallingPetals(ctx, windVel);  
    drawFoldedPaperWrapper(ctx, windVel);  
  
    // Fireflies Swarm Pass  
    if (nightProgress > 0.3) {  
        fireflies.forEach(f => {  
            f.x += f.vx + windVel * 0.02;  
            f.y += f.vy;  
            f.pulse += dt * 3.0;  
            if (f.y < -10) { f.y = V_HEIGHT + 10; f.x = Math.random() * V_WIDTH; }  
  
            const alpha = 0.3 + Math.sin(f.pulse) * 0.4;  
  
            ctx.save();  
            ctx.translate(f.x, f.y);  
            ctx.globalAlpha = alpha;  
            ctx.fillStyle = GradientCache.fireflyGlow;  
            ctx.beginPath();  
            ctx.arc(0, 0, 8, 0, Math.PI * 2);  
            ctx.fill();  
  
            ctx.fillStyle = "rgba(255, 255, 210, 0.9)";  
            ctx.beginPath();  
            ctx.arc(0, 0, f.size, 0, Math.PI * 2);  
            ctx.fill();  
            ctx.restore();  
        });  
    }  
  
    // Ending Sequence Timeline Trigger  
    if (bloomedThisFrame === stemsData.length && !isEndingSequence) {  
        isEndingSequence = true;  
        safeSetTimeout(() => { playClimaxChord(); }, 800);  
        safeSetTimeout(() => {  
            if (isEndingSequence) {  
                document.getElementById('letter-container').classList.add('show');  
                safeSetTimeout(spawnEndingLetterPetal, 1200);  
            }  
        }, 2500);  
        safeSetTimeout(() => { if (isEndingSequence) document.getElementById('replay-btn').classList.add('visible'); }, 5500);  
    }  
  
    updateAndDrawEndingPetal(ctx);  
  
    ctx.restore();  
  
    if (resetFadeAlpha > 0) {  
        ctx.fillStyle = `rgba(2, 2, 5, ${resetFadeAlpha})`;  
        ctx.fillRect(0, 0, V_WIDTH, V_HEIGHT);  
    }  
  
    requestAnimationFrame(gameLoop);  
}  
  
requestAnimationFrame(gameLoop);  
</script>  </body>  
</html>  
