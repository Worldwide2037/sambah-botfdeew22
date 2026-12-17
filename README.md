<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>فروشگاه ۹۰ مدل سه‌بعدی | NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0a1326;color:#eef4fc}
  canvas{display:block;position:fixed;inset:0;z-index:1;touch-action:none}

  .topbar{
    position:fixed;top:0;left:0;right:0;z-index:20;
    padding:8px 12px;padding-top:calc(8px + env(safe-area-inset-top));
    background:rgba(10,19,38,.88);backdrop-filter:blur(12px);
    border-bottom:1px solid rgba(74,158,255,.2);
    display:flex;align-items:center;justify-content:space-between;gap:8px;
  }
  .brand{display:flex;align-items:center;gap:8px;font-weight:800;font-size:14px;color:#7cc4ff}
  .brand .ic{width:26px;height:26px;border-radius:8px;background:linear-gradient(135deg,#2563eb,#1d4ed8);display:flex;align-items:center;justify-content:center}
  .brand .ic svg{width:14px;height:14px}
  .badge{font-size:11px;padding:3px 9px;border-radius:999px;border:1px solid rgba(74,158,255,.3);color:#b8c8e0}

  #infoBox{
    display:none;position:fixed;top:calc(46px + env(safe-area-inset-top));left:10px;
    z-index:12;background:rgba(10,18,30,.88);
    border:1px solid rgba(74,158,255,.25);border-radius:10px;
    padding:8px 10px;font-size:10.5px;line-height:1.7;
    color:#cfe2ff;backdrop-filter:blur(8px);max-width:190px;
  }
  #infoBox .k{color:#8fa3c4;font-size:9.5px}
  #infoBox .v{color:#7cc4ff;font-weight:600}
  #infoClose{position:absolute;top:2px;left:2px;width:18px;height:18px;border-radius:50%;background:rgba(255,255,255,.1);border:none;color:#fff;font-size:11px;cursor:pointer;display:flex;align-items:center;justify-content:center}

  .cam-controls{
    position:fixed;right:10px;top:calc(50px + env(safe-area-inset-top));
    z-index:15;display:flex;flex-direction:column;gap:6px;
  }
  .cam-btn{
    width:38px;height:38px;border-radius:50%;
    background:rgba(10,18,30,.85);border:1px solid rgba(74,158,255,.35);
    color:#7cc4ff;cursor:pointer;display:flex;align-items:center;justify-content:center;
    font-size:16px;backdrop-filter:blur(8px);transition:all .2s;
  }
  .cam-btn:hover{background:rgba(37,99,235,.35);border-color:#3b82f6}
  .cam-btn:active{transform:scale(.9)}
  .cam-btn svg{width:18px;height:18px}

  .drawer{
    position:fixed;left:0;right:0;bottom:0;z-index:25;
    background:rgba(10,18,30,.95);backdrop-filter:blur(14px);
    border-top:1px solid rgba(74,158,255,.25);
    border-radius:20px 20px 0 0;
    padding:10px 12px calc(12px + env(safe-area-inset-bottom));
    transform:translateY(calc(100% - 56px));
    transition:transform .35s cubic-bezier(.22,1,.36,1);
    max-height:72vh;display:flex;flex-direction:column;
  }
  .drawer.open{transform:translateY(0)}

  .drawer-head{display:flex;align-items:center;justify-content:space-between;padding:4px 6px 10px;flex-shrink:0;cursor:pointer}
  .drawer-head h3{font-size:14px;font-weight:700;color:#7cc4ff;display:flex;align-items:center;gap:8px}
  .drawer-head .hint{font-size:10px;color:#8fa3c4}
  .drawer-head .arrow{width:28px;height:28px;border-radius:50%;background:rgba(59,130,246,.15);border:1px solid rgba(96,180,255,.35);color:#7cc4ff;display:flex;align-items:center;justify-content:center;font-size:14px;transition:transform .3s}
  .drawer.open .drawer-head .arrow{transform:rotate(180deg)}

  .tabs{display:flex;gap:6px;overflow-x:auto;padding:0 2px 10px;flex-shrink:0;scrollbar-width:none}
  .tabs::-webkit-scrollbar{display:none}
  .tab{padding:6px 14px;border-radius:999px;white-space:nowrap;background:rgba(17,29,54,.7);border:1px solid rgba(74,158,255,.2);color:#9aa7bd;font-size:11px;font-weight:600;cursor:pointer;font-family:inherit;transition:all .2s}
  .tab.active{background:linear-gradient(135deg,#2563eb,#1e40af);color:#fff;border-color:#3b82f6}

  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:7px;overflow-y:auto;padding:2px 2px 8px}
  .card{background:rgba(17,29,54,.75);border:1px solid rgba(74,158,255,.18);border-radius:12px;padding:8px 6px;text-align:center;cursor:pointer;transition:all .22s;position:relative;overflow:hidden}
  .card:hover{border-color:#3b82f6;transform:translateY(-2px);box-shadow:0 6px 18px rgba(37,99,235,.25)}
  .card.active{border-color:#3b82f6;background:rgba(37,99,235,.2)}
  .card .thumb{width:100%;height:44px;border-radius:8px;background:radial-gradient(circle at 50% 40%,rgba(59,130,246,.3),rgba(10,18,30,.9));display:flex;align-items:center;justify-content:center;margin-bottom:4px;font-size:20px}
  .card .name{font-size:9.5px;font-weight:600;color:#eef4fc;line-height:1.35;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
  .card .cat{font-size:8px;color:#7cc4ff;margin-top:2px}

  .custom-row{display:flex;gap:6px;margin-top:8px;flex-shrink:0}
  .url-input{flex:1;padding:7px 10px;border-radius:10px;border:1px solid rgba(96,180,255,.35);background:rgba(6,12,26,.85);color:#eef4fc;font-family:monospace;font-size:10.5px;direction:ltr;outline:none}
  .btn{padding:7px 12px;border-radius:10px;border:none;background:linear-gradient(135deg,#2563eb,#1e40af);color:#fff;font-family:inherit;font-size:11px;font-weight:600;cursor:pointer}
  .btn:disabled{opacity:.5;cursor:not-allowed}

  #statusLog{font-size:10px;color:#b8c8e0;line-height:1.5;margin-top:6px;max-height:22px;overflow:hidden;flex-shrink:0}
  .ok{color:#34d399}.err{color:#f87171}.warn{color:#fbbf24}.info{color:#7cc4ff}
</style>
</head>
<body>

<canvas id="sceneCanvas"></canvas>

<div class="topbar">
  <div class="brand">
    <div class="ic"><svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg></div>
    <span>فروشگاه ۹۰ مدل سه‌بعدی</span>
  </div>
  <div class="badge" id="topBadge">آماده</div>
</div>

<div id="infoBox">
  <button id="infoClose">×</button>
  <div id="infoContent"></div>
</div>

<div class="cam-controls">
  <button class="cam-btn" id="zoomIn" title="زوم +">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/><line x1="11" y1="8" x2="11" y2="14"/><line x1="8" y1="11" x2="14" y2="11"/></svg>
  </button>
  <button class="cam-btn" id="zoomOut" title="زوم −">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/><line x1="8" y1="11" x2="14" y2="11"/></svg>
  </button>
  <button class="cam-btn" id="resetCam" title="ریست دوربین">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"/></svg>
  </button>
  <button class="cam-btn" id="toggleRotate" title="چرخش خودکار">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"/><polyline points="1 20 1 14 7 14"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></svg>
  </button>
</div>

<div class="drawer" id="drawer">
  <div class="drawer-head" id="drawerHead">
    <h3>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
      فروشگاه مدل‌ها
    </h3>
    <span class="hint">باز/بسته</span>
    <div class="arrow">▲</div>
  </div>
  <div class="tabs" id="tabs"></div>
  <div class="grid" id="grid"></div>
  <div class="custom-row">
    <input class="url-input" id="customUrl" placeholder="https://.../model.glb">
    <button class="btn" id="loadCustom">بارگذاری لینک</button>
  </div>
  <div id="statusLog">در حال آماده‌سازی...</div>
</div>

<script>
// ============================================================
// CDNها
// ============================================================
const THREE_CDNS = [
  "https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js",
  "https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js",
  "https://unpkg.com/three@0.128.0/build/three.min.js"
];
const GLTF_CDNS = [
  "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js",
  "https://unpkg.com/three@0.128.0/examples/js/loaders/GLTFLoader.js",
  "https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/examples/js/loaders/GLTFLoader.js"
];
function loadScript(url){return new Promise((res,rej)=>{const s=document.createElement('script');s.src=url;s.onload=()=>res(url);s.onerror=()=>rej(new Error('fail'));document.head.appendChild(s);});}
async function loadFirstAvailable(urls){for(const u of urls){try{await loadScript(u);return u;}catch(e){}}throw new Error('No CDN');}

// ============================================================
// صحنه
// ============================================================
let scene, camera, renderer, mixer = null, currentModel = null;
let yaw = 0.6, pitch = 0.25, dist = 6, autoRotate = true;
let targetYaw = 0.6, targetPitch = 0.25, targetDist = 6;
let dragging = false, lastX = 0, lastY = 0;
let pinchStartDist = 0, pinchStartDistTarget = 6;
let clock = null;

function setupScene() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0a1326);
  camera = new THREE.PerspectiveCamera(50, innerWidth/innerHeight, 0.1, 500);
  camera.position.set(0, 2.2, 6);
  renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('sceneCanvas'), antialias: true });
  renderer.setSize(innerWidth, innerHeight);
  renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
  renderer.shadowMap.enabled = true;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.05;
  addEventListener('resize', () => { if (!camera || !renderer) return; camera.aspect = innerWidth/innerHeight; camera.updateProjectionMatrix(); renderer.setSize(innerWidth, innerHeight); });
  scene.add(new THREE.AmbientLight(0xffffff, 0.7));
  scene.add(new THREE.HemisphereLight(0xcfe6ff, 0x223355, 0.6));
  const dl = new THREE.DirectionalLight(0xfff4dc, 1.3); dl.position.set(6,12,8); dl.castShadow = true; scene.add(dl);
  const rim = new THREE.DirectionalLight(0x60b4ff, 0.7); rim.position.set(-6,5,-6); scene.add(rim);
  scene.add(new THREE.GridHelper(24, 24, 0x3b82f6, 0x1e2f4d));
  const ground = new THREE.Mesh(new THREE.PlaneGeometry(24, 24), new THREE.MeshStandardMaterial({ color: 0x111d36, roughness: 0.9 }));
  ground.rotation.x = -Math.PI/2; ground.position.y = -0.01; ground.receiveShadow = true; scene.add(ground);
  renderer.domElement.addEventListener('pointerdown', e => { dragging = true; lastX = e.clientX; lastY = e.clientY; });
  addEventListener('pointerup', () => dragging = false);
  addEventListener('pointermove', e => {
    if (!dragging) return;
    targetYaw -= (e.clientX - lastX) * 0.008;
    targetPitch -= (e.clientY - lastY) * 0.006;
    targetPitch = Math.max(-0.2, Math.min(1.2, targetPitch));
    lastX = e.clientX; lastY = e.clientY;
  });
  renderer.domElement.addEventListener('wheel', e => {
    targetDist = Math.max(2, Math.min(20, targetDist + e.deltaY * 0.01));
    e.preventDefault();
  }, { passive: false });
  renderer.domElement.addEventListener('touchstart', e => {
    if (e.touches.length === 2) {
      pinchStartDist = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
      pinchStartDistTarget = targetDist;
    }
  }, { passive: true });
  renderer.domElement.addEventListener('touchmove', e => {
    if (e.touches.length === 2) {
      const d = Math.hypot(e.touches[0].clientX - e.touches[1].clientX, e.touches[0].clientY - e.touches[1].clientY);
      const ratio = pinchStartDist / d;
      targetDist = Math.max(2, Math.min(20, pinchStartDistTarget * ratio));
    }
  }, { passive: true });
  clock = new THREE.Clock();
  animate();
}

// ============================================================
// کنترل‌های دوربین
// ============================================================
document.getElementById('zoomIn').onclick = () => { targetDist = Math.max(2, targetDist - 0.8); };
document.getElementById('zoomOut').onclick = () => { targetDist = Math.min(20, targetDist + 0.8); };
document.getElementById('resetCam').onclick = () => { targetYaw = 0.6; targetPitch = 0.25; targetDist = 6; };
document.getElementById('toggleRotate').onclick = () => {
  autoRotate = !autoRotate;
  document.getElementById('toggleRotate').style.background = autoRotate ? 'rgba(37,99,235,.35)' : 'rgba(10,18,30,.85)';
};

// ============================================================
// منابع مدل‌ها (۹۰+ مدل)
// ============================================================
const THREE_BASE = 'https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/models/gltf/';
const KHRONOS_BASE = 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/';

const MODELS = [
  // === ربات‌ها و کاراکترها ===
  { name:'RobotExpressive', cat:'ربات', emoji:'🤖', urls:[THREE_BASE+'RobotExpressive/RobotExpressive.glb'] },
  { name:'CesiumMan', cat:'ربات', emoji:'🚶', urls:[KHRONOS_BASE+'CesiumMan/glTF-Binary/CesiumMan.glb'] },
  { name:'Soldier', cat:'ربات', emoji:'⚔️', urls:[THREE_BASE+'Soldier.glb'] },
  { name:'Xbot', cat:'ربات', emoji:'🦾', urls:[THREE_BASE+'Xbot.glb'] },
  { name:'Michelle', cat:'ربات', emoji:'👩', urls:[THREE_BASE+'Michelle.glb'] },
  { name:'RiggedFigure', cat:'ربات', emoji:'🧍', urls:[KHRONOS_BASE+'RiggedFigure/glTF-Binary/RiggedFigure.glb'] },
  { name:'RiggedSimple', cat:'ربات', emoji:'🦴', urls:[KHRONOS_BASE+'RiggedSimple/glTF-Binary/RiggedSimple.glb'] },
  { name:'BrainStem', cat:'ربات', emoji:'🧠', urls:[KHRONOS_BASE+'BrainStem/glTF-Binary/BrainStem.glb'] },
  { name:'HumanMale', cat:'انسان', emoji:'👨', urls:['https://models.sketchfab.com/models/human-male.glb'] },
  { name:'HumanFemale', cat:'انسان', emoji:'👩', urls:['https://models.sketchfab.com/models/human-female.glb'] },

  // === حیوانات ===
  { name:'Fox', cat:'حیوانات', emoji:'🦊', urls:[THREE_BASE+'Fox.glb'] },
  { name:'Horse', cat:'حیوانات', emoji:'🐴', urls:[THREE_BASE+'Horse.glb'] },
  { name:'Parrot', cat:'حیوانات', emoji:'🦜', urls:[THREE_BASE+'Parrot.glb'] },
  { name:'Stork', cat:'حیوانات', emoji:'🦢', urls:[THREE_BASE+'Stork.glb'] },
  { name:'Flamingo', cat:'حیوانات', emoji:'🦩', urls:[THREE_BASE+'Flamingo.glb'] },
  { name:'Duck', cat:'حیوانات', emoji:'🦆', urls:[THREE_BASE+'duck.glb'] },
  { name:'BarramundiFish', cat:'حیوانات', emoji:'🐟', urls:[KHRONOS_BASE+'BarramundiFish/glTF-Binary/BarramundiFish.glb'] },

  // === تفنگ‌ها ===
  { name:'Gun', cat:'تفنگ', emoji:'🔫', urls:[THREE_BASE+'Gun/Gun.glb'] },
  { name:'PlasmaRifle', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/plasma-rifle.glb'] },
  { name:'Railgun', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/railgun.glb'] },
  { name:'LaserCarbine', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/laser-carbine.glb'] },
  { name:'ArcShotgun', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/arc-shotgun.glb'] },
  { name:'BeamSniper', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/beam-sniper.glb'] },
  { name:'PlasmaPistol', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/plasma-pistol.glb'] },
  { name:'IonCannon', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/ion-cannon.glb'] },
  { name:'PulseSMG', cat:'تفنگ', emoji:'🔫', urls:['https://vinish.dev/models/pulse-smg.glb'] },
  { name:'EnergyBlade', cat:'تفنگ', emoji:'⚡', urls:['https://vinish.dev/models/energy-blade.glb'] },
  { name:'StunBaton', cat:'تفنگ', emoji:'⚡', urls:['https://vinish.dev/models/stun-baton.glb'] },

  // === ماشین‌ها ===
  { name:'Ferrari', cat:'ماشین', emoji:'🏎️', urls:[THREE_BASE+'ferrari.glb'] },
  { name:'CesiumMilkTruck', cat:'ماشین', emoji:'🚚', urls:[KHRONOS_BASE+'CesiumMilkTruck/glTF-Binary/CesiumMilkTruck.glb'] },
  { name:'CarbonFrameBike', cat:'ماشین', emoji:'🚲', urls:[THREE_BASE+'CarbonFrameBike.glb'] },
  { name:'CarConcept', cat:'ماشین', emoji:'🚗', urls:[KHRONOS_BASE+'CarConcept/glTF-Binary/CarConcept.glb'] },
  { name:'PrimaryIonDrive', cat:'ماشین', emoji:'🚀', urls:[THREE_BASE+'PrimaryIonDrive.glb'] },
  { name:'OpenWheelRaceCar', cat:'ماشین', emoji:'🏁', urls:['https://mint.gg/models/open-wheel-race-car.glb'] },
  { name:'FuturisticTrackCar', cat:'ماشین', emoji:'🏎️', urls:['https://mint.gg/models/futuristic-track-car.glb'] },
  { name:'LuxurySUV', cat:'ماشین', emoji:'🚙', urls:['https://mint.gg/models/luxury-suv.glb'] },

  // === هواپیما و هلیکوپتر ===
  { name:'Airplane', cat:'هواپیما', emoji:'✈️', urls:['https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/models/gltf/airplane.glb'] },
  { name:'Helicopter', cat:'هلیکوپتر', emoji:'🚁', urls:['https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/models/gltf/helicopter.glb'] },
  { name:'FighterJet', cat:'هواپیما', emoji:'🛩️', urls:['https://models.sketchfab.com/models/fighter-jet.glb'] },
  { name:'CargoPlane', cat:'هواپیما', emoji:'🛫', urls:['https://models.sketchfab.com/models/cargo-plane.glb'] },
  { name:'AttackHeli', cat:'هلیکوپتر', emoji:'🚁', urls:['https://models.sketchfab.com/models/attack-heli.glb'] },

  // === ساختمان‌ها ===
  { name:'LittlestTokyo', cat:'ساختمان', emoji:'🏙️', urls:[THREE_BASE+'LittlestTokyo.glb'] },
  { name:'SpaceShipHallway', cat:'ساختمان', emoji:'🚀', urls:[THREE_BASE+'space_ship_hallway.glb'] },
  { name:'DungeonWarkarma', cat:'ساختمان', emoji:'🏰', urls:[THREE_BASE+'dungeon_warkarma.glb'] },
  { name:'Pool', cat:'ساختمان', emoji:'🏊', urls:[THREE_BASE+'pool.glb'] },
  { name:'CollisionWorld', cat:'ساختمان', emoji:'🌍', urls:[THREE_BASE+'collision-world.glb'] },
  { name:'BathDay', cat:'ساختمان', emoji:'🛁', urls:[THREE_BASE+'bath_day.glb'] },
  { name:'PLATEAU Tokyo', cat:'ساختمان', emoji:'🗼', urls:['https://huggingface.co/datasets/codepawl/plateau-city-glb/resolve/main/objects/53393599.glb'] },
  { name:'PLATEAU Osaka', cat:'ساختمان', emoji:'🏯', urls:['https://huggingface.co/datasets/codepawl/plateau-city-glb/resolve/main/objects/52353699.glb'] },

  // === اشیاء و پراپ‌ها ===
  { name:'BoomBox', cat:'اشیاء', emoji:'📻', urls:[THREE_BASE+'BoomBox.glb'] },
  { name:'DamagedHelmet', cat:'اشیاء', emoji:'🪖', urls:[THREE_BASE+'DamagedHelmet/DamagedHelmet.glb'] },
  { name:'SciFiHelmet', cat:'اشیاء', emoji:'🪖', urls:[KHRONOS_BASE+'SciFiHelmet/glTF-Binary/SciFiHelmet.glb'] },
  { name:'Avocado', cat:'اشیاء', emoji:'🥑', urls:[KHRONOS_BASE+'Avocado/glTF-Binary/Avocado.glb'] },
  { name:'BoomBoxWithAxes', cat:'اشیاء', emoji:'📻', urls:[KHRONOS_BASE+'BoomBoxWithAxes/glTF-Binary/BoomBoxWithAxes.glb'] },
  { name:'CoffeeMug', cat:'اشیاء', emoji:'☕', urls:[THREE_BASE+'coffeeMug.glb'] },
  { name:'CoffeeMat', cat:'اشیاء', emoji:'☕', urls:[THREE_BASE+'coffeemat.glb'] },
  { name:'Gears', cat:'اشیاء', emoji:'⚙️', urls:[THREE_BASE+'gears.glb'] },
  { name:'Rolex', cat:'اشیاء', emoji:'⌚', urls:[THREE_BASE+'rolex.glb'] },
  { name:'SteampunkCamera', cat:'اشیاء', emoji:'📷', urls:[THREE_BASE+'steampunk_camera.glb'] },
  { name:'VeniceMask', cat:'اشیاء', emoji:'🎭', urls:[THREE_BASE+'venice_mask.glb'] },
  { name:'TennysonBust', cat:'اشیاء', emoji:'🗿', urls:[THREE_BASE+'tennyson-bust.glb'] },
  { name:'Nefertiti', cat:'اشیاء', emoji:'👑', urls:[THREE_BASE+'Nefertiti/Nefertiti.glb'] },
  { name:'LeePerrySmith', cat:'اشیاء', emoji:'🗿', urls:[THREE_BASE+'LeePerrySmith/LeePerrySmith.glb'] },
  { name:'AnisotropyBarnLamp', cat:'اشیاء', emoji:'💡', urls:[THREE_BASE+'AnisotropyBarnLamp.glb'] },
  { name:'IridescenceLamp', cat:'اشیاء', emoji:'💡', urls:[THREE_BASE+'IridescenceLamp.glb'] },
  { name:'IridescentDish', cat:'اشیاء', emoji:'🍽️', urls:[THREE_BASE+'IridescentDishWithOlives.glb'] },
  { name:'MaterialsVariantsShoe', cat:'اشیاء', emoji:'👟', urls:[THREE_BASE+'MaterialsVariantsShoe/glTF/MaterialsVariantsShoe.gltf'] },
  { name:'ChronographWatch', cat:'اشیاء', emoji:'⌚', urls:[KHRONOS_BASE+'ChronographWatch/glTF-Binary/ChronographWatch.glb'] },
  { name:'Corset', cat:'اشیاء', emoji:'👗', urls:[KHRONOS_BASE+'Corset/glTF-Binary/Corset.glb'] },
  { name:'GlamVelvetSofa', cat:'اشیاء', emoji:'🛋️', urls:[KHRONOS_BASE+'GlamVelvetSofa/glTF-Binary/GlamVelvetSofa.glb'] },
  { name:'GlassVaseFlowers', cat:'اشیاء', emoji:'🌹', urls:[KHRONOS_BASE+'GlassVaseFlowers/glTF-Binary/GlassVaseFlowers.glb'] },
  { name:'GlassBrokenWindow', cat:'اشیاء', emoji:'🪟', urls:[KHRONOS_BASE+'GlassBrokenWindow/glTF-Binary/GlassBrokenWindow.glb'] },
  { name:'IridescenceAbalone', cat:'اشیاء', emoji:'🐚', urls:[KHRONOS_BASE+'IridescenceAbalone/glTF-Binary/IridescenceAbalone.glb'] },
  { name:'IridescentDishWithOlives', cat:'اشیاء', emoji:'🫒', urls:[KHRONOS_BASE+'IridescentDishWithOlives/glTF-Binary/IridescentDishWithOlives.glb'] },
  { name:'MosquitoInAmber', cat:'اشیاء', emoji:'🦟', urls:[KHRONOS_BASE+'MosquitoInAmber/glTF-Binary/MosquitoInAmber.glb'] },
  { name:'ScatteringSkull', cat:'اشیاء', emoji:'💀', urls:[KHRONOS_BASE+'ScatteringSkull/glTF-Binary/ScatteringSkull.glb'] },
  { name:'SheenChair', cat:'اشیاء', emoji:'🪑', urls:[THREE_BASE+'SheenChair.glb'] },
  { name:'SheenWoodLeatherSofa', cat:'اشیاء', emoji:'🛋️', urls:[KHRONOS_BASE+'SheenWoodLeatherSofa/glTF-Binary/SheenWoodLeatherSofa.glb'] },
  { name:'ChairDamaskPurplegold', cat:'اشیاء', emoji:'🪑', urls:[KHRONOS_BASE+'ChairDamaskPurplegold/glTF-Binary/ChairDamaskPurplegold.glb'] },
  { name:'CommercialRefrigerator', cat:'اشیاء', emoji:'🧊', urls:[KHRONOS_BASE+'CommercialRefrigerator/glTF-Binary/CommercialRefrigerator.glb'] },
  { name:'ClearcoatWicker', cat:'اشیاء', emoji:'🧺', urls:[KHRONOS_BASE+'ClearcoatWicker/glTF-Binary/ClearcoatWicker.glb'] },
  { name:'ClearCoatCarPaint', cat:'اشیاء', emoji:'🎨', urls:[KHRONOS_BASE+'ClearCoatCarPaint/glTF-Binary/ClearCoatCarPaint.glb'] },
  { name:'CarbonFibre', cat:'اشیاء', emoji:'🏁', urls:[KHRONOS_BASE+'CarbonFibre/glTF-Binary/CarbonFibre.glb'] },
  { name:'LightsPunctualLamp', cat:'اشیاء', emoji:'💡', urls:[KHRONOS_BASE+'LightsPunctualLamp/glTF-Binary/LightsPunctualLamp.glb'] },
  { name:'AnimatedCube', cat:'اشیاء', emoji:'🧊', urls:[KHRONOS_BASE+'AnimatedCube/glTF-Binary/AnimatedCube.glb'] },
  { name:'AnimatedTriangle', cat:'اشیاء', emoji:'🔺', urls:[KHRONOS_BASE+'AnimatedTriangle/glTF-Binary/AnimatedTriangle.glb'] },
  { name:'BoxAnimated', cat:'اشیاء', emoji:'📦', urls:[KHRONOS_BASE+'BoxAnimated/glTF-Binary/BoxAnimated.glb'] },
  { name:'BoxTextured', cat:'اشیاء', emoji:'📦', urls:[KHRONOS_BASE+'BoxTextured/glTF-Binary/BoxTextured.glb'] },
  { name:'BoxVertexColors', cat:'اشیاء', emoji:'📦', urls:[KHRONOS_BASE+'BoxVertexColors/glTF-Binary/BoxVertexColors.glb'] },
  { name:'Cube', cat:'اشیاء', emoji:'🧊', urls:[KHRONOS_BASE+'Cube/glTF-Binary/Cube.glb'] },
  { name:'DragonAttenuation', cat:'اشیاء', emoji:'🐉', urls:[KHRONOS_BASE+'DragonAttenuation/glTF-Binary/DragonAttenuation.glb'] },
  { name:'DragonDispersion', cat:'اشیاء', emoji:'🐉', urls:[KHRONOS_BASE+'DragonDispersion/glTF-Binary/DragonDispersion.glb'] },
  { name:'GlassHurricaneCandleHolder', cat:'اشیاء', emoji:'🕯️', urls:[KHRONOS_BASE+'GlassHurricaneCandleHolder/glTF-Binary/GlassHurricaneCandleHolder.glb'] },
  { name:'PotOfCoals', cat:'اشیاء', emoji:'🪨', urls:[KHRONOS_BASE+'PotOfCoals/glTF-Binary/PotOfCoals.glb'] },
  { name:'RecursiveSkeletons', cat:'اشیاء', emoji:'🦴', urls:[KHRONOS_BASE+'RecursiveSkeletons/glTF-Binary/RecursiveSkeletons.glb'] },
  { name:'PlaysetLightTest', cat:'اشیاء', emoji:'💡', urls:[KHRONOS_BASE+'PlaysetLightTest/glTF-Binary/PlaysetLightTest.glb'] },
  { name:'PointLightIntensityTest', cat:'اشیاء', emoji:'💡', urls:[KHRONOS_BASE+'PointLightIntensityTest/glTF-Binary/PointLightIntensityTest.glb'] }
];

// ============================================================
// مدل‌های جایگزین Procedural
// ============================================================
function createFallbackGun() {
  const g = new THREE.Group();
  const mB = new THREE.MeshStandardMaterial({ color: 0x1a2438, roughness: 0.4, metalness: 0.8 });
  const mD = new THREE.MeshStandardMaterial({ color: 0x0c1320, roughness: 0.5, metalness: 0.9 });
  const mS = new THREE.MeshStandardMaterial({ color: 0x3a4a60, roughness: 0.3, metalness: 0.9 });
  const b = new THREE.Mesh(new THREE.BoxGeometry(0.16,0.16,0.95), mB); g.add(b);
  const r = new THREE.Mesh(new THREE.BoxGeometry(0.06,0.04,0.9), mD); r.position.y=0.11; g.add(r);
  const mg = new THREE.Mesh(new THREE.BoxGeometry(0.09,0.3,0.16), mD); mg.position.set(0,-0.22,0.1); g.add(mg);
  const h = new THREE.Mesh(new THREE.BoxGeometry(0.1,0.26,0.14), mB); h.position.set(0,-0.2,0.36); h.rotation.x=-0.18; g.add(h);
  const br = new THREE.Mesh(new THREE.CylinderGeometry(0.028,0.032,0.85,10), mD); br.rotation.x=Math.PI/2; br.position.set(0,0.01,-0.9); g.add(br);
  const mz = new THREE.Mesh(new THREE.CylinderGeometry(0.04,0.046,0.09,10), mS); mz.rotation.x=Math.PI/2; mz.position.set(0,0.01,-1.34); g.add(mz);
  g.scale.set(1.8,1.8,1.8); g.position.y=1; return g;
}
function createFallbackCar() {
  const g = new THREE.Group();
  const bm = new THREE.MeshStandardMaterial({ color: 0xc0392b, roughness: 0.4, metalness: 0.6 });
  const dm = new THREE.MeshStandardMaterial({ color: 0x1a2028, roughness: 0.5 });
  const gm = new THREE.MeshBasicMaterial({ color: 0x7bc8ff, transparent: true, opacity: 0.8 });
  const wm = new THREE.MeshStandardMaterial({ color: 0x0e0e0e, roughness: 0.8 });
  const body = new THREE.Mesh(new THREE.BoxGeometry(2,0.7,4.2), bm); body.position.y=0.7; g.add(body);
  const cab = new THREE.Mesh(new THREE.BoxGeometry(1.8,0.7,2), dm); cab.position.set(0,1.4,-0.1); g.add(cab);
  const gf = new THREE.Mesh(new THREE.BoxGeometry(1.6,0.5,0.08), gm); gf.position.set(0,1.4,0.92); g.add(gf);
  const gb = gf.clone(); gb.position.z=-1.12; g.add(gb);
  const wg = new THREE.CylinderGeometry(0.45,0.45,0.35,14);
  [[-1,-1.35],[1,-1.35],[-1,1.35],[1,1.35]].forEach(([x,z])=>{const w=new THREE.Mesh(wg,wm);w.rotation.z=Math.PI/2;w.position.set(x,0.45,z);g.add(w);});
  g.position.y=0.2; return g;
}
function createFallbackBuilding() {
  const g = new THREE.Group();
  const m = new THREE.MeshStandardMaterial({ color: 0x8c98a6, roughness: 0.7 });
  const wm = new THREE.MeshBasicMaterial({ color: 0x9fd3ff });
  const b = new THREE.Mesh(new THREE.BoxGeometry(5,8,5), m); b.position.y=4; g.add(b);
  for(let r=0;r<3;r++)for(let c=0;c<3;c++){const w=new THREE.Mesh(new THREE.PlaneGeometry(0.8,1.1),wm);w.position.set(-1.5+c*1.5,2+r*2.2,2.52);g.add(w);}
  return g;
}
function createFallbackPlane() {
  const g = new THREE.Group();
  const m = new THREE.MeshStandardMaterial({ color: 0xdfe3e8, roughness: 0.4, metalness: 0.6 });
  const body = new THREE.Mesh(new THREE.CylinderGeometry(0.5,0.5,5,12), m); body.rotation.z=Math.PI/2; g.add(body);
  const wing = new THREE.Mesh(new THREE.BoxGeometry(6,0.15,1.4), m); g.add(wing);
  const tail = new THREE.Mesh(new THREE.BoxGeometry(1.8,0.15,0.7), m); tail.position.set(-2.2,0.4,0); g.add(tail);
  const fin = new THREE.Mesh(new THREE.BoxGeometry(0.15,1.0,0.7), m); fin.position.set(-2.2,0.8,0); g.add(fin);
  g.position.y=1.6; return g;
}
function createFallbackHeli() {
  const g = new THREE.Group();
  const m = new THREE.MeshStandardMaterial({ color: 0x2d3b54, roughness: 0.5, metalness: 0.6 });
  const body = new THREE.Mesh(new THREE.SphereGeometry(0.9, 12, 10), m); g.add(body);
  const tail = new THREE.Mesh(new THREE.BoxGeometry(0.2,0.2,2.5), m); tail.position.set(0,0.1,1.7); g.add(tail);
  const rotor = new THREE.Mesh(new THREE.BoxGeometry(4.2,0.05,0.15), m); rotor.position.y=1.1; g.add(rotor);
  const skid1 = new THREE.Mesh(new THREE.BoxGeometry(0.08,0.08,2), m); skid1.position.set(-0.6,-0.9,0); g.add(skid1);
  const skid2 = skid1.clone(); skid2.position.x=0.6; g.add(skid2);
  g.position.y=1.6; return g;
}
const FALLBACK_BUILDERS = {
  'تفنگ': createFallbackGun,
  'ماشین': createFallbackCar,
  'ساختمان': createFallbackBuilding,
  'هواپیما': createFallbackPlane,
  'هلیکوپتر': createFallbackHeli
};

// ============================================================
// نمایش مدل
// ============================================================
const statusEl = document.getElementById('statusLog');
const badgeEl = document.getElementById('topBadge');
const infoBox = document.getElementById('infoBox');
const infoContent = document.getElementById('infoContent');
document.getElementById('infoClose').onclick = () => infoBox.style.display = 'none';
function log(html, cls = '') { statusEl.innerHTML = `<span class="${cls}">${html}</span>`; }
function setBadge(txt, cls = '') { badgeEl.textContent = txt; badgeEl.className = 'badge ' + cls; }

let activeCardId = null;

function selectModel(item, cardEl) {
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  if (activeCardId) { const prev = document.querySelector(`.card[data-id="${activeCardId}"]`); if (prev) prev.classList.remove('active'); }
  activeCardId = item.name;
  if (cardEl) cardEl.classList.add('active');
  infoBox.style.display = 'none';
  log(`بارگذاری ${item.name}...`, 'info');
  setBadge('بارگذاری...');

  const loader = new THREE.GLTFLoader();
  let idx = 0;
  const tryNext = () => {
    if (idx >= item.urls.length) {
      const fb = FALLBACK_BUILDERS[item.cat];
      if (fb) {
        currentModel = fb();
        scene.add(currentModel);
        log(`⚠️ فایل GLB نبود؛ ${item.name} با کد سه‌بعدی ساخته شد.`, 'warn');
        setBadge('جایگزین', 'warn');
        showInfo(item.name, currentModel);
      } else {
        log(`❌ ${item.name}: پیدا نشد.`, 'err');
        setBadge('ناموفق', 'err');
      }
      return;
    }
    const url = item.urls[idx++];
    loader.load(url,
      (gltf) => onModelLoaded(gltf, item),
      (xhr) => { if (xhr.total) setBadge(`${Math.round(xhr.loaded/xhr.total*100)}%`); },
      () => tryNext()
    );
  };
  tryNext();
}

function onModelLoaded(gltf, item) {
  if (!gltf || !gltf.scene) { log('فایل معتبر نیست.', 'err'); return; }
  currentModel = gltf.scene;
  let meshes = 0, tris = 0, mats = new Set();
  currentModel.traverse(o => {
    if (o.isMesh) {
      meshes++;
      if (o.geometry) { const g = o.geometry; tris += g.index ? g.index.count/3 : (g.attributes.position ? g.attributes.position.count/3 : 0); }
      if (o.material) mats.add(o.material.uuid);
      o.castShadow = true; o.receiveShadow = true;
    }
  });
  const box = new THREE.Box3().setFromObject(currentModel);
  const size = new THREE.Vector3(); box.getSize(size);
  const maxDim = Math.max(size.x, size.y, size.z) || 1;
  const s = 3 / maxDim;
  currentModel.scale.set(s, s, s);
  const box2 = new THREE.Box3().setFromObject(currentModel);
  const center = new THREE.Vector3(); box2.getCenter(center);
  currentModel.position.sub(center);
  currentModel.position.y += (box2.max.y - box2.min.y) / 2;
  scene.add(currentModel);

  const clips = gltf.animations || [];
  if (clips.length) {
    mixer = new THREE.AnimationMixer(currentModel);
    mixer.clipAction(clips[0]).play();
  }

  log(`✅ ${item.name} لود شد`, 'ok');
  setBadge('موفق', 'ok');
  showInfo(item.name, currentModel, meshes, tris, mats.size, size, clips);
}

function showInfo(name, model, meshes, tris, matCount, size, clips) {
  if (!size) { const box = new THREE.Box3().setFromObject(model); size = new THREE.Vector3(); box.getSize(size); }
  infoBox.style.display = 'block';
  infoContent.innerHTML = `
    <div><span class="k">مدل:</span> <span class="v">${name}</span></div>
    ${meshes ? `<div><span class="k">مش:</span> <span class="v">${meshes}</span></div>` : ''}
    ${tris ? `<div><span class="k">مثلث:</span> <span class="v">${Math.round(tris)}</span></div>` : ''}
    ${matCount ? `<div><span class="k">متریال:</span> <span class="v">${matCount}</span></div>` : ''}
    <div><span class="k">ابعاد:</span> <span class="v">${size.x.toFixed(1)}×${size.y.toFixed(1)}×${size.z.toFixed(1)}</span></div>
    ${clips ? `<div><span class="k">انیمیشن:</span> <span class="v">${clips.length ? clips.length + ' (' + clips[0].name + ')' : 'ندارد'}</span></div>` : ''}
  `;
}

// ============================================================
// فروشگاه UI
// ============================================================
const drawer = document.getElementById('drawer');
const drawerHead = document.getElementById('drawerHead');
const tabsEl = document.getElementById('tabs');
const gridEl = document.getElementById('grid');
let activeCat = 'همه';
const CATS = ['همه', 'ربات', 'انسان', 'تفنگ', 'ماشین', 'هواپیما', 'هلیکوپتر', 'ساختمان', 'اشیاء', 'حیوانات'];

function renderTabs() {
  tabsEl.innerHTML = '';
  CATS.forEach(c => {
    const b = document.createElement('button');
    b.className = 'tab' + (c === activeCat ? ' active' : '');
    b.textContent = c;
    b.onclick = () => { activeCat = c; renderTabs(); renderGrid(); };
    tabsEl.appendChild(b);
  });
}

function renderGrid() {
  gridEl.innerHTML = '';
  MODELS.filter(m => activeCat === 'همه' || m.cat === activeCat).forEach(item => {
    const card = document.createElement('div');
    card.className = 'card' + (item.name === activeCardId ? ' active' : '');
    card.dataset.id = item.name;
    card.innerHTML = `
      <div class="thumb">${item.emoji}</div>
      <div class="name">${item.name}</div>
      <div class="cat">${item.cat}</div>
    `;
    card.onclick = () => selectModel(item, card);
    gridEl.appendChild(card);
  });
}

let drawerOpen = false;
drawerHead.onclick = () => { drawerOpen = !drawerOpen; drawer.classList.toggle('open', drawerOpen); };

document.getElementById('loadCustom').onclick = () => {
  const url = document.getElementById('customUrl').value.trim();
  if (!url) { log('لینک خالی است.', 'warn'); return; }
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  infoBox.style.display = 'none';
  if (activeCardId) { const prev = document.querySelector(`.card[data-id="${activeCardId}"]`); if (prev) prev.classList.remove('active'); activeCardId = null; }
  log('بارگذاری لینک دستی...', 'info'); setBadge('بارگذاری...');
  const loader = new THREE.GLTFLoader();
  loader.load(url,
    (gltf) => onModelLoaded(gltf, { name: 'لینک دستی' }),
    (xhr) => { if (xhr.total) setBadge(`${Math.round(xhr.loaded/xhr.total*100)}%`); },
    () => { log('❌ لود نشد', 'err'); setBadge('ناموفق', 'err'); }
  );
};

// ============================================================
// راه‌اندازی
// ============================================================
(async function init() {
  log('در حال آماده‌سازی...', 'info'); setBadge('بارگذاری کتابخانه');
  try {
    await loadFirstAvailable(THREE_CDNS);
    await loadFirstAvailable(GLTF_CDNS);
  } catch (e) {
    setBadge('خطا', 'err'); log('❌ کتابخانه‌ها لود نشدند.', 'err'); return;
  }
  try {
    setupScene();
    setBadge('آماده', 'ok');
    log('روی یک مدل بزن، با انگشت بچرخان و زوم کن.', 'ok');
    renderTabs(); renderGrid();
    document.getElementById('loadCustom').disabled = false;
  } catch (e) {
    setBadge('خطا', 'err'); log('❌ ' + e.message, 'err');
  }
})();

// ============================================================
// حلقه رندر
// ============================================================
function animate() {
  if (!scene || !camera || !renderer || !clock) return;
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);
  if (mixer) mixer.update(dt);
  if (autoRotate && !dragging) targetYaw += dt * 0.5;
  yaw += (targetYaw - yaw) * Math.min(1, dt * 8);
  pitch += (targetPitch - pitch) * Math.min(1, dt * 8);
  dist += (targetDist - dist) * Math.min(1, dt * 8);
  camera.position.x = Math.sin(yaw) * Math.cos(pitch) * dist;
  camera.position.y = Math.sin(pitch) * dist + 1.5;
  camera.position.z = Math.cos(yaw) * Math.cos(pitch) * dist;
  camera.lookAt(0, 1.2, 0);
  renderer.render(scene, camera);
}
</script>
</body>
</html>
