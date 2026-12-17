<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>تست چندمدلی سه‌بعدی | NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0a1326;color:#eef4fc}
  canvas{display:block;position:fixed;inset:0;z-index:1}

  .top{
    position:fixed;top:0;left:0;right:0;z-index:10;
    padding:8px 12px;padding-top:calc(8px + env(safe-area-inset-top));
    background:rgba(10,19,38,.88);backdrop-filter:blur(10px);
    border-bottom:1px solid rgba(74,158,255,.2);
    display:flex;align-items:center;justify-content:space-between;gap:8px;
  }
  .title{font-size:13px;font-weight:700;color:#7cc4ff}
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
  #infoClose{
    position:absolute;top:2px;left:2px;width:18px;height:18px;
    border-radius:50%;background:rgba(255,255,255,.1);border:none;
    color:#fff;font-size:11px;cursor:pointer;display:flex;align-items:center;justify-content:center;
  }

  .controls{
    position:fixed;left:10px;right:10px;
    bottom:calc(10px + env(safe-area-inset-bottom));
    z-index:12;display:flex;flex-direction:column;gap:6px;
  }
  .row{display:flex;gap:6px;flex-wrap:wrap}
  .btn{
    padding:7px 11px;border-radius:10px;border:none;
    background:linear-gradient(135deg,#2563eb,#1e40af);
    color:#fff;font-family:inherit;font-size:11px;font-weight:600;cursor:pointer;
    box-shadow:0 4px 14px rgba(0,0,0,.35);
  }
  .btn:disabled{opacity:.5;cursor:not-allowed}
  .btn.sec{background:rgba(59,130,246,.15);border:1px solid rgba(96,180,255,.35);color:#b8d4ff}
  .url-input{
    flex:1;min-width:140px;padding:7px 10px;border-radius:10px;
    border:1px solid rgba(96,180,255,.35);background:rgba(6,12,26,.85);
    color:#eef4fc;font-family:monospace;font-size:10.5px;direction:ltr;outline:none;
  }
  #statusLog{
    max-height:64px;overflow:auto;font-size:10px;line-height:1.6;
    color:#b8c8e0;white-space:pre-wrap;
    background:rgba(6,12,26,.65);border-radius:8px;padding:6px 8px;
    border:1px solid rgba(74,158,255,.15);
  }
  .ok{color:#34d399}.err{color:#f87171}.warn{color:#fbbf24}.info{color:#7cc4ff}
  .spinner{width:9px;height:9px;border:2px solid #4a9eff;border-top-color:transparent;border-radius:50%;display:inline-block;animation:sp .7s linear infinite;vertical-align:middle}
  @keyframes sp{to{transform:rotate(360deg)}}
</style>
</head>
<body>

<div class="top">
  <div class="title">تست چندمدلی سه‌بعدی</div>
  <div class="badge" id="topBadge">آماده</div>
</div>

<div id="infoBox">
  <button id="infoClose">×</button>
  <div id="infoContent"></div>
</div>

<div class="controls">
  <div class="row">
    <button class="btn" id="robot1" disabled>ربات ۱ (RobotExpressive)</button>
    <button class="btn" id="robot2" disabled>ربات ۲ (CesiumMan)</button>
    <button class="btn" id="robot3" disabled>ربات ۳ (Soldier)</button>
    <button class="btn sec" id="toggleRotate">توقف چرخش</button>
  </div>
  <div class="row">
    <button class="btn" id="gun1" disabled>تفنگ ۱</button>
    <button class="btn" id="gun2" disabled>تفنگ ۲</button>
    <button class="btn" id="gun3" disabled>تفنگ ۳</button>
    <button class="btn" id="gun4" disabled>تفنگ ۴</button>
    <button class="btn" id="gun5" disabled>تفنگ ۵</button>
    <button class="btn" id="gun6" disabled>تفنگ ۶</button>
  </div>
  <div class="row">
    <input class="url-input" id="customUrl" placeholder="https://.../model.glb">
    <button class="btn" id="loadCustom" disabled>بارگذاری لینک</button>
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

const statusEl = document.getElementById('statusLog');
const badgeEl = document.getElementById('topBadge');
const infoBox = document.getElementById('infoBox');
const infoContent = document.getElementById('infoContent');
document.getElementById('infoClose').onclick = () => infoBox.style.display = 'none';

function log(html, cls = '') {
  statusEl.innerHTML += `<div class="${cls}">${html}</div>`;
  statusEl.scrollTop = statusEl.scrollHeight;
}
function setBadge(txt, cls = '') {
  badgeEl.textContent = txt;
  badgeEl.className = 'badge ' + cls;
}
function loadScript(url) {
  return new Promise((resolve, reject) => {
    const s = document.createElement('script');
    s.src = url;
    s.onload = () => resolve(url);
    s.onerror = () => reject(new Error('fail'));
    document.head.appendChild(s);
  });
}
async function loadFirstAvailable(urls) {
  for (const url of urls) {
    try { await loadScript(url); return url; } catch (e) {}
  }
  throw new Error('No CDN');
}

// ============================================================
// صحنه
// ============================================================
let scene, camera, renderer, mixer = null, currentModel = null;
let yaw = 0.6, pitch = 0.25, dist = 7, autoRotate = true;
let dragging = false, lastX = 0, lastY = 0;
let clock = null;

function setupScene() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0a1326);

  camera = new THREE.PerspectiveCamera(50, innerWidth/innerHeight, 0.1, 500);
  camera.position.set(0, 2.2, 7);

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(innerWidth, innerHeight);
  renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5));
  renderer.shadowMap.enabled = true;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.05;
  document.body.appendChild(renderer.domElement);

  addEventListener('resize', () => {
    if (!camera || !renderer) return;
    camera.aspect = innerWidth/innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(innerWidth, innerHeight);
  });

  scene.add(new THREE.AmbientLight(0xffffff, 0.7));
  scene.add(new THREE.HemisphereLight(0xcfe6ff, 0x223355, 0.6));
  const dl = new THREE.DirectionalLight(0xfff4dc, 1.3);
  dl.position.set(6, 12, 8);
  dl.castShadow = true;
  scene.add(dl);
  const rim = new THREE.DirectionalLight(0x60b4ff, 0.7);
  rim.position.set(-6, 5, -6);
  scene.add(rim);

  scene.add(new THREE.GridHelper(24, 24, 0x3b82f6, 0x1e2f4d));
  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(24, 24),
    new THREE.MeshStandardMaterial({ color: 0x111d36, roughness: 0.9 })
  );
  ground.rotation.x = -Math.PI / 2;
  ground.position.y = -0.01;
  ground.receiveShadow = true;
  scene.add(ground);

  renderer.domElement.addEventListener('pointerdown', e => {
    dragging = true; lastX = e.clientX; lastY = e.clientY;
  });
  addEventListener('pointerup', () => dragging = false);
  addEventListener('pointermove', e => {
    if (!dragging) return;
    yaw -= (e.clientX - lastX) * 0.008;
    pitch -= (e.clientY - lastY) * 0.006;
    pitch = Math.max(-0.2, Math.min(1.2, pitch));
    lastX = e.clientX; lastY = e.clientY;
  });
  renderer.domElement.addEventListener('wheel', e => {
    dist = Math.max(2, Math.min(16, dist + e.deltaY * 0.01));
    e.preventDefault();
  }, { passive: false });

  clock = new THREE.Clock();
  animate();
}

// ============================================================
// منابع ربات‌ها
// ============================================================
const ROBOT1_URLS = [
  "./robot.glb",
  "https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/RobotExpressive/RobotExpressive.glb"
];
const ROBOT2_URLS = [
  "./robot2.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/CesiumMan/glTF-Binary/CesiumMan.glb"
];
const ROBOT3_URLS = [
  "./robot3.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Soldier.glb"
];

// ============================================================
// منابع تفنگ‌ها (۶ مدل)
// ============================================================
const GUN1_URLS = [
  "./gun.glb",
  "https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Gun/Gun.glb"
];
const GUN2_URLS = [
  "./gun2.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/CesiumMilkTruck/glTF-Binary/CesiumMilkTruck.glb"
];
const GUN3_URLS = [
  "./gun3.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Box/glTF-Binary/Box.glb"
];
const GUN4_URLS = [
  "./gun4.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/SciFiHelmet/glTF-Binary/SciFiHelmet.glb"
];
const GUN5_URLS = [
  "./gun5.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/DamagedHelmet/glTF-Binary/DamagedHelmet.glb"
];
const GUN6_URLS = [
  "./gun6.glb",
  "https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Avocado/glTF-Binary/Avocado.glb"
];

// ============================================================
// مدل تفنگ جایگزین سه‌بعدی (وقتی GLB نیست)
// ============================================================
function createFallbackGun() {
  const g = new THREE.Group();
  const matBody = new THREE.MeshStandardMaterial({ color: 0x1a2438, roughness: 0.4, metalness: 0.8 });
  const matDark = new THREE.MeshStandardMaterial({ color: 0x0c1320, roughness: 0.5, metalness: 0.9 });
  const matSteel = new THREE.MeshStandardMaterial({ color: 0x3a4a60, roughness: 0.3, metalness: 0.9 });
  const matAccent = new THREE.MeshBasicMaterial({ color: 0x3b82f6 });

  const body = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.16, 0.95), matBody);
  g.add(body);

  const rail = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.04, 0.9), matDark);
  rail.position.y = 0.11; g.add(rail);

  const mag = new THREE.Mesh(new THREE.BoxGeometry(0.09, 0.3, 0.16), matDark);
  mag.position.set(0, -0.22, 0.1); g.add(mag);

  const handle = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.26, 0.14), matBody);
  handle.position.set(0, -0.2, 0.36); handle.rotation.x = -0.18; g.add(handle);

  const barrel = new THREE.Mesh(new THREE.CylinderGeometry(0.028, 0.032, 0.85, 10), matDark);
  barrel.rotation.x = Math.PI / 2; barrel.position.set(0, 0.01, -0.9); g.add(barrel);

  const muzzle = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.046, 0.09, 10), matSteel);
  muzzle.rotation.x = Math.PI / 2; muzzle.position.set(0, 0.01, -1.34); g.add(muzzle);

  const sightBase = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.04, 0.26), matDark);
  sightBase.position.set(0, 0.16, 0); g.add(sightBase);
  const sightFrame = new THREE.Mesh(new THREE.TorusGeometry(0.055, 0.007, 6, 16), matBody);
  sightFrame.position.set(0, 0.24, 0); g.add(sightFrame);
  const sightDot = new THREE.Mesh(new THREE.CircleGeometry(0.01, 8), new THREE.MeshBasicMaterial({ color: 0xff3b3b }));
  sightDot.position.set(0, 0.24, 0.005); g.add(sightDot);

  const accent = new THREE.Mesh(new THREE.BoxGeometry(0.02, 0.022, 0.8), matAccent);
  accent.position.set(0, 0.09, 0); g.add(accent);

  g.scale.set(1.8, 1.8, 1.8);
  g.position.y = 1.0;
  g.rotation.y = Math.PI / 4;

  return g;
}

// ============================================================
// بارگذاری و هندل مدل
// ============================================================
function loadFromSources(urls, label, useFallback = false) {
  if (!scene) { log('صحنه آماده نیست.', 'err'); return; }
  log(`--- ${label} ---`, 'info');
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  infoBox.style.display = 'none';

  const loader = new THREE.GLTFLoader();
  let idx = 0;
  const tryNext = () => {
    if (idx >= urls.length) {
      if (useFallback) {
        currentModel = createFallbackGun();
        scene.add(currentModel);
        log(`⚠️ فایل GLB پیدا نشد؛ ${label} به‌صورت کد سه‌بعدی ساخته شد.`, 'warn');
        setBadge('جایگزین', 'warn');
      } else {
        log(`❌ ${label}: پیدا نشد.`, 'err');
        setBadge('ناموفق', 'err');
      }
      return;
    }
    const url = urls[idx++];
    log(`<span class="spinner"></span> ${url}`);
    loader.load(url,
      (gltf) => handleLoaded(gltf, label, url),
      (xhr) => { if (xhr.total) setBadge(`${Math.round(xhr.loaded/xhr.total*100)}%`); },
      () => { log(`❌ ناموفق`, 'err'); tryNext(); }
    );
  };
  tryNext();
}

function loadCustomUrl(url) {
  if (!url) { log('لینک خالی است.', 'warn'); return; }
  if (!scene) { log('صحنه آماده نیست.', 'err'); return; }
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  infoBox.style.display = 'none';
  log(`--- لینک دستی ---`, 'info');
  const loader = new THREE.GLTFLoader();
  loader.load(url,
    (gltf) => handleLoaded(gltf, 'لینک', url),
    (xhr) => { if (xhr.total) setBadge(`${Math.round(xhr.loaded/xhr.total*100)}%`); },
    () => { log(`❌ لود نشد`, 'err'); setBadge('ناموفق', 'err'); }
  );
}

function handleLoaded(gltf, label, url) {
  if (!gltf || !gltf.scene) {
    log('فایل معتبر نیست.', 'err');
    setBadge('نامعتبر', 'err');
    return;
  }
  currentModel = gltf.scene;

  let meshes = 0, tris = 0, mats = new Set();
  currentModel.traverse(o => {
    if (o.isMesh) {
      meshes++;
      if (o.geometry) {
        const g = o.geometry;
        tris += g.index ? g.index.count / 3 : (g.attributes.position ? g.attributes.position.count / 3 : 0);
      }
      if (o.material) mats.add(o.material.uuid);
      o.castShadow = true;
      o.receiveShadow = true;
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

  log(`✅ ${label} لود شد`, 'ok');
  setBadge('موفق', 'ok');

  infoBox.style.display = 'block';
  infoContent.innerHTML = `
    <div><span class="k">مدل:</span> <span class="v">${label}</span></div>
    <div><span class="k">مش:</span> <span class="v">${meshes}</span></div>
    <div><span class="k">مثلث:</span> <span class="v">${Math.round(tris)}</span></div>
    <div><span class="k">متریال:</span> <span class="v">${mats.size}</span></div>
    <div><span class="k">ابعاد:</span> <span class="v">${size.x.toFixed(1)}×${size.y.toFixed(1)}×${size.z.toFixed(1)}</span></div>
    <div><span class="k">انیمیشن:</span> <span class="v">${clips.length ? clips.length + ' (' + clips[0].name + ')' : 'ندارد'}</span></div>
  `;
}

document.getElementById('robot1').onclick = () => loadFromSources(ROBOT1_URLS, 'ربات ۱');
document.getElementById('robot2').onclick = () => loadFromSources(ROBOT2_URLS, 'ربات ۲');
document.getElementById('robot3').onclick = () => loadFromSources(ROBOT3_URLS, 'ربات ۳');
document.getElementById('gun1').onclick = () => loadFromSources(GUN1_URLS, 'تفنگ ۱', true);
document.getElementById('gun2').onclick = () => loadFromSources(GUN2_URLS, 'تفنگ ۲', true);
document.getElementById('gun3').onclick = () => loadFromSources(GUN3_URLS, 'تفنگ ۳', true);
document.getElementById('gun4').onclick = () => loadFromSources(GUN4_URLS, 'تفنگ ۴', true);
document.getElementById('gun5').onclick = () => loadFromSources(GUN5_URLS, 'تفنگ ۵', true);
document.getElementById('gun6').onclick = () => loadFromSources(GUN6_URLS, 'تفنگ ۶', true);
document.getElementById('loadCustom').onclick = () => loadCustomUrl(document.getElementById('customUrl').value.trim());
document.getElementById('toggleRotate').onclick = (e) => {
  autoRotate = !autoRotate;
  e.target.textContent = autoRotate ? 'توقف چرخش' : 'شروع چرخش';
};

(async function init() {
  statusEl.innerHTML = '';
  setBadge('بارگذاری کتابخانه');
  try {
    await loadFirstAvailable(THREE_CDNS);
    await loadFirstAvailable(GLTF_CDNS);
  } catch (e) {
    setBadge('خطا', 'err');
    log('❌ کتابخانه‌ها لود نشدند.', 'err');
    return;
  }
  try {
    setupScene();
    setBadge('آماده', 'ok');
    log('مدل را انتخاب یا لینک وارد کن.', 'info');
    ['robot1','robot2','robot3','gun1','gun2','gun3','gun4','gun5','gun6','loadCustom'].forEach(id => {
      document.getElementById(id).disabled = false;
    });
  } catch (e) {
    setBadge('خطا', 'err');
    log('❌ ' + e.message, 'err');
  }
})();

function animate() {
  if (!scene || !camera || !renderer || !clock) return;
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);
  if (mixer) mixer.update(dt);
  if (autoRotate && !dragging) yaw += dt * 0.5;
  camera.position.x = Math.sin(yaw) * Math.cos(pitch) * dist;
  camera.position.y = Math.sin(pitch) * dist + 1.5;
  camera.position.z = Math.cos(yaw) * Math.cos(pitch) * dist;
  camera.lookAt(0, 1.4, 0);
  renderer.render(scene, camera);
}
</script>
</body>
</html>
