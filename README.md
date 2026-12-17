<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>نمایش مدل سه‌بعدی | NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0a1326;color:#eef4fc}
  canvas{display:block}
  .top{
    position:fixed;top:0;left:0;right:0;z-index:10;
    padding:10px 14px;padding-top:calc(10px + env(safe-area-inset-top));
    background:rgba(10,19,38,.85);backdrop-filter:blur(10px);
    border-bottom:1px solid rgba(74,158,255,.2);
    display:flex;align-items:center;justify-content:space-between;gap:8px;
  }
  .title{font-size:14px;font-weight:700;color:#7cc4ff}
  .badge{font-size:11px;padding:4px 10px;border-radius:999px;border:1px solid rgba(74,158,255,.3);color:#b8c8e0}
  .panel{
    position:fixed;left:12px;right:12px;bottom:calc(12px + env(safe-area-inset-bottom));
    z-index:10;background:rgba(10,18,30,.94);
    border:1px solid rgba(74,158,255,.25);border-radius:14px;
    padding:12px;backdrop-filter:blur(10px);
    max-height:52vh;overflow:auto;
  }
  .row{display:flex;align-items:center;gap:8px;margin-bottom:8px;flex-wrap:wrap}
  .btn{
    padding:8px 14px;border-radius:10px;border:none;
    background:linear-gradient(135deg,#2563eb,#1e40af);
    color:#fff;font-family:inherit;font-size:12px;font-weight:600;cursor:pointer;
  }
  .btn:disabled{opacity:.5;cursor:not-allowed}
  .btn.sec{background:rgba(59,130,246,.15);border:1px solid rgba(96,180,255,.35);color:#b8d4ff}
  .url-input{
    flex:1;min-width:180px;padding:8px 10px;border-radius:10px;
    border:1px solid rgba(96,180,255,.35);background:rgba(6,12,26,.85);
    color:#eef4fc;font-family:monospace;font-size:11px;direction:ltr;outline:none;
  }
  .url-input:focus{border-color:#60b4ff;box-shadow:0 0 0 2px rgba(59,130,246,.25)}
  .status{font-size:11.5px;line-height:1.9;color:#b8c8e0;white-space:pre-wrap}
  .ok{color:#34d399}.err{color:#f87171}.warn{color:#fbbf24}.info{color:#7cc4ff}
  .spinner{width:10px;height:10px;border:2px solid #4a9eff;border-top-color:transparent;border-radius:50%;display:inline-block;animation:sp .7s linear infinite;vertical-align:middle}
  @keyframes sp{to{transform:rotate(360deg)}}
  #infoBox{
    display:none;position:fixed;top:calc(58px + env(safe-area-inset-top));left:12px;
    background:rgba(10,18,30,.88);border:1px solid rgba(74,158,255,.25);
    border-radius:12px;padding:10px 12px;font-size:11.5px;line-height:1.9;
    color:#cfe2ff;backdrop-filter:blur(8px);max-width:240px;
  }
  #infoBox .k{color:#8fa3c4;font-size:10px}
  #infoBox .v{color:#7cc4ff;font-weight:600}
</style>
</head>
<body>

<div class="top">
  <div class="title">نمایش مدل سه‌بعدی</div>
  <div class="badge" id="topBadge">آماده</div>
</div>

<div id="infoBox"></div>

<div class="panel">
  <div class="row">
    <button class="btn" id="loadRobot" disabled>نمایش ربات</button>
    <button class="btn" id="loadGun" disabled>نمایش تفنگ</button>
    <button class="btn sec" id="toggleRotate">توقف چرخش خودکار</button>
  </div>
  <div class="row">
    <input class="url-input" id="customUrl" placeholder="https://.../model.glb را اینجا پیست کن">
    <button class="btn" id="loadCustom" disabled>بارگذاری لینک</button>
  </div>
  <div class="status" id="status">در حال آماده‌سازی...</div>
</div>

<script>
// ============================================================
// بارگذاری کتابخانه‌ها از چند CDN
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

const statusEl = document.getElementById('status');
const badgeEl = document.getElementById('topBadge');
const infoBox = document.getElementById('infoBox');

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
// متغیرهای اصلی
// ============================================================
let scene, camera, renderer, mixer = null, currentModel = null;
let yaw = 0.6, pitch = 0.25, dist = 6, autoRotate = true;
let dragging = false, lastX = 0, lastY = 0;
let clock = null;

// ============================================================
// صحنه
// ============================================================
function setupScene() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0a1326);

  camera = new THREE.PerspectiveCamera(55, innerWidth/innerHeight, 0.1, 500);
  camera.position.set(0, 2.2, 6);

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

  scene.add(new THREE.AmbientLight(0xffffff, 0.65));
  scene.add(new THREE.HemisphereLight(0xcfe6ff, 0x223355, 0.6));
  const dl = new THREE.DirectionalLight(0xfff4dc, 1.3);
  dl.position.set(6, 12, 8);
  dl.castShadow = true;
  scene.add(dl);
  const rim = new THREE.DirectionalLight(0x60b4ff, 0.7);
  rim.position.set(-6, 5, -6);
  scene.add(rim);

  scene.add(new THREE.GridHelper(30, 30, 0x3b82f6, 0x1e2f4d));
  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(30, 30),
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
// بارگذاری مدل از منابع
// ============================================================
const ROBOT_URLS = [
  "./robot.glb",
  "https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/RobotExpressive/RobotExpressive.glb",
  "https://threejs.org/examples/models/gltf/RobotExpressive/RobotExpressive.glb"
];
const GUN_URLS = [
  "./gun.glb"
];

function loadFromSources(urls, label) {
  if (!scene) { log('صحنه آماده نیست.', 'err'); return; }
  log(`--- شروع بارگذاری ${label} ---`, 'info');
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  infoBox.style.display = 'none';

  const loader = new THREE.GLTFLoader();
  let idx = 0;
  const tryNext = () => {
    if (idx >= urls.length) {
      log(`❌ ${label}: از هیچ منبعی لود نشد.`, 'err');
      setBadge('ناموفق', 'err');
      return;
    }
    const url = urls[idx++];
    log(`<span class="spinner"></span> تلاش: <b>${url}</b>`);
    loader.load(url,
      (gltf) => handleLoaded(gltf, label, url),
      (xhr) => { if (xhr.total) setBadge(`دانلود ${Math.round(xhr.loaded/xhr.total*100)}%`); },
      () => { log(`❌ ناموفق: ${url}`, 'err'); tryNext(); }
    );
  };
  tryNext();
}

function loadCustomUrl(url) {
  if (!url) { log('لینک خالی است.', 'warn'); return; }
  if (!scene) { log('صحنه آماده نیست.', 'err'); return; }
  if (currentModel) { scene.remove(currentModel); currentModel = null; mixer = null; }
  infoBox.style.display = 'none';
  log(`--- بارگذاری لینک دستی ---`, 'info');
  log(`<span class="spinner"></span> تلاش: <b>${url}</b>`);
  const loader = new THREE.GLTFLoader();
  loader.load(url,
    (gltf) => handleLoaded(gltf, 'مدل لینک', url),
    (xhr) => { if (xhr.total) setBadge(`دانلود ${Math.round(xhr.loaded/xhr.total*100)}%`); },
    (err) => {
      log(`❌ ناموفق: ${url}`, 'err');
      log('دلیل: فایل وجود ندارد، CORS مسدود کرده، یا لینک اشتباه است.', 'warn');
      setBadge('ناموفق', 'err');
    }
  );
}

function handleLoaded(gltf, label, url) {
  if (!gltf || !gltf.scene) {
    log('پاسخ خالی بود؛ فایل معتبر نیست.', 'err');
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

  log(`✅ ${label} لود شد از: ${url}`, 'ok');
  setBadge('موفق', 'ok');

  infoBox.style.display = 'block';
  infoBox.innerHTML = `
    <div><span class="k">مدل:</span> <span class="v">${label}</span></div>
    <div><span class="k">مش‌ها:</span> <span class="v">${meshes}</span></div>
    <div><span class="k">مثلث‌ها:</span> <span class="v">${Math.round(tris)}</span></div>
    <div><span class="k">متریال‌ها:</span> <span class="v">${mats.size}</span></div>
    <div><span class="k">ابعاد:</span> <span class="v">${size.x.toFixed(1)}×${size.y.toFixed(1)}×${size.z.toFixed(1)}</span></div>
    <div><span class="k">انیمیشن‌ها:</span> <span class="v">${clips.length ? clips.length + ' (' + clips[0].name + ')' : 'ندارد'}</span></div>
  `;
}

// دکمه‌ها
document.getElementById('loadRobot').onclick = () => loadFromSources(ROBOT_URLS, 'ربات');
document.getElementById('loadGun').onclick = () => loadFromSources(GUN_URLS, 'تفنگ');
document.getElementById('loadCustom').onclick = () => loadCustomUrl(document.getElementById('customUrl').value.trim());
document.getElementById('toggleRotate').onclick = (e) => {
  autoRotate = !autoRotate;
  e.target.textContent = autoRotate ? 'توقف چرخش خودکار' : 'شروع چرخش خودکار';
};

// ============================================================
// راه‌اندازی اولیه
// ============================================================
(async function init() {
  statusEl.innerHTML = '';
  setBadge('بارگذاری کتابخانه');
  try {
    await loadFirstAvailable(THREE_CDNS);
    log('✅ Three.js آماده', 'ok');
    await loadFirstAvailable(GLTF_CDNS);
    log('✅ GLTFLoader آماده', 'ok');
  } catch (e) {
    setBadge('خطا', 'err');
    log('❌ کتابخانه‌ها لود نشدند.', 'err');
    return;
  }

  try {
    setupScene();
    setBadge('آماده', 'ok');
    log('مدل مورد نظر را انتخاب کن یا لینک دلخواه را وارد کن.', 'info');
    document.getElementById('loadRobot').disabled = false;
    document.getElementById('loadGun').disabled = false;
    document.getElementById('loadCustom').disabled = false;
  } catch (e) {
    setBadge('خطای صحنه', 'err');
    log('❌ خطا در ساخت صحنه: ' + e.message, 'err');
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
  if (autoRotate && !dragging) yaw += dt * 0.5;
  camera.position.x = Math.sin(yaw) * Math.cos(pitch) * dist;
  camera.position.y = Math.sin(pitch) * dist + 1.5;
  camera.position.z = Math.cos(yaw) * Math.cos(pitch) * dist;
  camera.lookAt(0, 1.2, 0);
  renderer.render(scene, camera);
}
</script>
</body>
</html>
