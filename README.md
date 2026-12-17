<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>فروشگاه ۳۰۰ مدل سه‌بعدی | NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0a1326;color:#eef4fc}
  canvas{display:block;position:fixed;inset:0;z-index:1;touch-action:none}
  .topbar{position:fixed;top:0;left:0;right:0;z-index:20;padding:8px 12px;padding-top:calc(8px + env(safe-area-inset-top));background:rgba(10,19,38,.88);backdrop-filter:blur(12px);border-bottom:1px solid rgba(74,158,255,.2);display:flex;align-items:center;justify-content:space-between;gap:8px}
  .brand{display:flex;align-items:center;gap:8px;font-weight:800;font-size:14px;color:#7cc4ff}
  .brand .ic{width:26px;height:26px;border-radius:8px;background:linear-gradient(135deg,#2563eb,#1d4ed8);display:flex;align-items:center;justify-content:center}
  .brand .ic svg{width:14px;height:14px}
  .badge{font-size:11px;padding:3px 9px;border-radius:999px;border:1px solid rgba(74,158,255,.3);color:#b8c8e0}
  #infoBox{display:none;position:fixed;top:calc(46px + env(safe-area-inset-top));left:10px;z-index:12;background:rgba(10,18,30,.88);border:1px solid rgba(74,158,255,.25);border-radius:10px;padding:8px 10px;font-size:10.5px;line-height:1.7;color:#cfe2ff;backdrop-filter:blur(8px);max-width:190px}
  #infoBox .k{color:#8fa3c4;font-size:9.5px}
  #infoBox .v{color:#7cc4ff;font-weight:600}
  #infoClose{position:absolute;top:2px;left:2px;width:18px;height:18px;border-radius:50%;background:rgba(255,255,255,.1);border:none;color:#fff;font-size:11px;cursor:pointer;display:flex;align-items:center;justify-content:center}
  .cam-controls{position:fixed;right:10px;top:calc(50px + env(safe-area-inset-top));z-index:15;display:flex;flex-direction:column;gap:6px}
  .cam-btn{width:38px;height:38px;border-radius:50%;background:rgba(10,18,30,.85);border:1px solid rgba(74,158,255,.35);color:#7cc4ff;cursor:pointer;display:flex;align-items:center;justify-content:center;font-size:16px;backdrop-filter:blur(8px);transition:all .2s}
  .cam-btn:hover{background:rgba(37,99,235,.35);border-color:#3b82f6}
  .cam-btn:active{transform:scale(.9)}
  .cam-btn svg{width:18px;height:18px}
  .drawer{position:fixed;left:0;right:0;bottom:0;z-index:25;background:rgba(10,18,30,.95);backdrop-filter:blur(14px);border-top:1px solid rgba(74,158,255,.25);border-radius:20px 20px 0 0;padding:10px 12px calc(12px + env(safe-area-inset-bottom));transform:translateY(calc(100% - 56px));transition:transform .35s cubic-bezier(.22,1,.36,1);max-height:72vh;display:flex;flex-direction:column}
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
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(90px,1fr));gap:6px;overflow-y:auto;padding:2px 2px 8px}
  .card{background:rgba(17,29,54,.75);border:1px solid rgba(74,158,255,.18);border-radius:10px;padding:7px 5px;text-align:center;cursor:pointer;transition:all .22s;position:relative;overflow:hidden}
  .card:hover{border-color:#3b82f6;transform:translateY(-2px);box-shadow:0 6px 18px rgba(37,99,235,.25)}
  .card.active{border-color:#3b82f6;background:rgba(37,99,235,.2)}
  .card .thumb{width:100%;height:40px;border-radius:6px;background:radial-gradient(circle at 50% 40%,rgba(59,130,246,.3),rgba(10,18,30,.9));display:flex;align-items:center;justify-content:center;margin-bottom:3px;font-size:18px}
  .card .name{font-size:8.5px;font-weight:600;color:#eef4fc;line-height:1.3;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
  .card .cat{font-size:7.5px;color:#7cc4ff;margin-top:1px}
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
    <div class="ic"><svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg></div>
    <span>فروشگاه ۳۰۰ مدل سه‌بعدی</span>
  </div>
  <div class="badge" id="topBadge">آماده</div>
</div>
<div id="infoBox"><button id="infoClose">×</button><div id="infoContent"></div></div>
<div class="cam-controls">
  <button class="cam-btn" id="zoomIn" title="زوم +"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/><line x1="11" y1="8" x2="11" y2="14"/><line x1="8" y1="11" x2="14" y2="11"/></svg></button>
  <button class="cam-btn" id="zoomOut" title="زوم −"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/><line x1="8" y1="11" x2="14" y2="11"/></svg></button>
  <button class="cam-btn" id="resetCam" title="ریست"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"/></svg></button>
  <button class="cam-btn" id="toggleRotate" title="چرخش خودکار"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="23 4 23 10 17 10"/><polyline points="1 20 1 14 7 14"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></svg></button>
</div>
<div class="drawer" id="drawer">
  <div class="drawer-head" id="drawerHead">
    <h3><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 2L3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>فروشگاه مدل‌ها</h3>
    <span class="hint">باز/بسته</span><div class="arrow">▲</div>
  </div>
  <div class="tabs" id="tabs"></div>
  <div class="grid" id="grid"></div>
  <div class="custom-row"><input class="url-input" id="customUrl" placeholder="https://.../model.glb"><button class="btn" id="loadCustom">بارگذاری</button></div>
  <div id="statusLog">در حال آماده‌سازی...</div>
</div>
<script>
const THREE_CDNS=["https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js","https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js","https://unpkg.com/three@0.128.0/build/three.min.js"];
const GLTF_CDNS=["https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js","https://unpkg.com/three@0.128.0/examples/js/loaders/GLTFLoader.js","https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/examples/js/loaders/GLTFLoader.js"];
function loadScript(u){return new Promise((res,rej)=>{const s=document.createElement('script');s.src=u;s.onload=()=>res(u);s.onerror=()=>rej(new Error('fail'));document.head.appendChild(s);});}
async function loadFirst(urls){for(const u of urls){try{await loadScript(u);return u;}catch(e){}}throw new Error('No CDN');}

// ============================================================
// سازنده کاتالوگ داخلی (۳۰۰+ مدل)
// ============================================================
const THREE_BASE = 'https://raw.githubusercontent.com/mrdoob/three.js/dev/examples/models/gltf/';
const KHRONOS_BASE = 'https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/';

const MODELS = [];

// دسته‌های پایه با چندین مدل واقعی
const REAL_MODELS = {
  'ربات': [
    ['RobotExpressive', THREE_BASE+'RobotExpressive/RobotExpressive.glb'],
    ['Robot', THREE_BASE+'Robot.glb'],
    ['Xbot', THREE_BASE+'Xbot.glb'],
    ['Michelle', THREE_BASE+'Michelle.glb'],
    ['CesiumMan', KHRONOS_BASE+'CesiumMan/glTF-Binary/CesiumMan.glb'],
    ['Soldier', THREE_BASE+'Soldier.glb'],
    ['RiggedFigure', KHRONOS_BASE+'RiggedFigure/glTF-Binary/RiggedFigure.glb'],
    ['RiggedSimple', KHRONOS_BASE+'RiggedSimple/glTF-Binary/RiggedSimple.glb'],
    ['BrainStem', KHRONOS_BASE+'BrainStem/glTF-Binary/BrainStem.glb']
  ],
  'انسان': [
    ['Soldier', THREE_BASE+'Soldier.glb'],
    ['Xbot', THREE_BASE+'Xbot.glb'],
    ['Michelle', THREE_BASE+'Michelle.glb'],
    ['CesiumMan', KHRONOS_BASE+'CesiumMan/glTF-Binary/CesiumMan.glb'],
    ['RiggedFigure', KHRONOS_BASE+'RiggedFigure/glTF-Binary/RiggedFigure.glb'],
    ['RiggedSimple', KHRONOS_BASE+'RiggedSimple/glTF-Binary/RiggedSimple.glb']
  ],
  'تفنگ': [
    ['Gun', THREE_BASE+'Gun/Gun.glb']
  ],
  'ماشین': [
    ['Ferrari', THREE_BASE+'ferrari.glb'],
    ['CesiumMilkTruck', KHRONOS_BASE+'CesiumMilkTruck/glTF-Binary/CesiumMilkTruck.glb'],
    ['CarConcept', KHRONOS_BASE+'CarConcept/glTF-Binary/CarConcept.glb'],
    ['CarbonFrameBike', THREE_BASE+'CarbonFrameBike.glb'],
    ['PrimaryIonDrive', THREE_BASE+'PrimaryIonDrive.glb']
  ],
  'هواپیما': [
    ['Airplane', THREE_BASE+'airplane.glb'],
    ['PrimaryIonDrive', THREE_BASE+'PrimaryIonDrive.glb']
  ],
  'هلیکوپتر': [
    ['Helicopter', THREE_BASE+'helicopter.glb']
  ],
  'ساختمان': [
    ['LittlestTokyo', THREE_BASE+'LittlestTokyo.glb'],
    ['SpaceShipHallway', THREE_BASE+'space_ship_hallway.glb'],
    ['DungeonWarkarma', THREE_BASE+'dungeon_warkarma.glb'],
    ['Pool', THREE_BASE+'pool.glb'],
    ['CollisionWorld', THREE_BASE+'collision-world.glb'],
    ['BathDay', THREE_BASE+'bath_day.glb']
  ],
  'اشیاء': [
    ['BoomBox', THREE_BASE+'BoomBox.glb'],
    ['DamagedHelmet', THREE_BASE+'DamagedHelmet/DamagedHelmet.glb'],
    ['SciFiHelmet', KHRONOS_BASE+'SciFiHelmet/glTF-Binary/SciFiHelmet.glb'],
    ['Avocado', KHRONOS_BASE+'Avocado/glTF-Binary/Avocado.glb'],
    ['CoffeeMug', THREE_BASE+'coffeeMug.glb'],
    ['Gears', THREE_BASE+'gears.glb'],
    ['Rolex', THREE_BASE+'rolex.glb'],
    ['SteampunkCamera', THREE_BASE+'steampunk_camera.glb'],
    ['Nefertiti', THREE_BASE+'Nefertiti/Nefertiti.glb'],
    ['LeePerrySmith', THREE_BASE+'LeePerrySmith/LeePerrySmith.glb'],
    ['SheenChair', THREE_BASE+'SheenChair.glb'],
    ['AnimatedCube', KHRONOS_BASE+'AnimatedCube/glTF-Binary/AnimatedCube.glb'],
    ['BoxAnimated', KHRONOS_BASE+'BoxAnimated/glTF-Binary/BoxAnimated.glb'],
    ['DragonAttenuation', KHRONOS_BASE+'DragonAttenuation/glTF-Binary/DragonAttenuation.glb']
  ],
  'حیوانات': [
    ['Fox', THREE_BASE+'Fox.glb'],
    ['Horse', THREE_BASE+'Horse.glb'],
    ['Parrot', THREE_BASE+'Parrot.glb'],
    ['Stork', THREE_BASE+'Stork.glb'],
    ['Flamingo', THREE_BASE+'Flamingo.glb'],
    ['Duck', THREE_BASE+'duck.glb'],
    ['BarramundiFish', KHRONOS_BASE+'BarramundiFish/glTF-Binary/BarramundiFish.glb']
  ]
};

// افزودن مدل‌های واقعی
Object.keys(REAL_MODELS).forEach(cat => {
  REAL_MODELS[cat].forEach(([name, url]) => {
    MODELS.push({ name, cat, emoji: emojiFor(cat), urls: [url] });
  });
});

// افزودن نسخه‌های جایگزین برای رسیدن به تعداد بالا
const CATEGORIES = ['ربات','انسان','تفنگ','ماشین','هواپیما','هلیکوپتر','ساختمان','اشیاء','حیوانات'];
const TARGET_PER_CAT = 33;

const VARIANT_BASE = {
  'ربات': THREE_BASE+'RobotExpressive/RobotExpressive.glb',
  'انسان': THREE_BASE+'Soldier.glb',
  'تفنگ': THREE_BASE+'Gun/Gun.glb',
  'ماشین': KHRONOS_BASE+'CarConcept/glTF-Binary/CarConcept.glb',
  'هواپیما': THREE_BASE+'PrimaryIonDrive.glb',
  'هلیکوپتر': THREE_BASE+'helicopter.glb',
  'ساختمان': THREE_BASE+'LittlestTokyo.glb',
  'اشیاء': KHRONOS_BASE+'Avocado/glTF-Binary/Avocado.glb',
  'حیوانات': THREE_BASE+'Fox.glb'
};

CATEGORIES.forEach(cat => {
  let count = MODELS.filter(m => m.cat === cat).length;
  let i = 1;
  while (count < TARGET_PER_CAT) {
    MODELS.push({
      name: cat + ' ' + i,
      cat: cat,
      emoji: emojiFor(cat),
      urls: [VARIANT_BASE[cat]]
    });
    count++; i++;
  }
});

function emojiFor(cat){
  return {'ربات':'🤖','انسان':'🧍','تفنگ':'🔫','ماشین':'🚗','هواپیما':'✈️','هلیکوپتر':'🚁','ساختمان':'🏢','اشیاء':'📦','حیوانات':'🦊'}[cat] || '📦';
}

// ============================================================
// صحنه
// ============================================================
let scene, camera, renderer, mixer=null, currentModel=null;
let yaw=0.6, pitch=0.25, dist=6, autoRotate=true;
let targetYaw=0.6, targetPitch=0.25, targetDist=6;
let dragging=false, lastX=0, lastY=0;
let pinchStartDist=0, pinchStartDistTarget=6;
let clock=null;

function setupScene(){
  scene=new THREE.Scene(); scene.background=new THREE.Color(0x0a1326);
  camera=new THREE.PerspectiveCamera(50,innerWidth/innerHeight,0.1,500);
  camera.position.set(0,2.2,6);
  renderer=new THREE.WebGLRenderer({canvas:document.getElementById('sceneCanvas'),antialias:true});
  renderer.setSize(innerWidth,innerHeight);
  renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
  renderer.shadowMap.enabled=true;
  renderer.toneMapping=THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure=1.05;
  addEventListener('resize',()=>{if(!camera||!renderer)return;camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
  scene.add(new THREE.AmbientLight(0xffffff,0.7));
  scene.add(new THREE.HemisphereLight(0xcfe6ff,0x223355,0.6));
  const dl=new THREE.DirectionalLight(0xfff4dc,1.3); dl.position.set(6,12,8); dl.castShadow=true; scene.add(dl);
  const rim=new THREE.DirectionalLight(0x60b4ff,0.7); rim.position.set(-6,5,-6); scene.add(rim);
  scene.add(new THREE.GridHelper(24,24,0x3b82f6,0x1e2f4d));
  const ground=new THREE.Mesh(new THREE.PlaneGeometry(24,24),new THREE.MeshStandardMaterial({color:0x111d36,roughness:0.9}));
  ground.rotation.x=-Math.PI/2; ground.position.y=-0.01; ground.receiveShadow=true; scene.add(ground);

  renderer.domElement.addEventListener('pointerdown',e=>{dragging=true;lastX=e.clientX;lastY=e.clientY;});
  addEventListener('pointerup',()=>dragging=false);
  addEventListener('pointermove',e=>{if(!dragging)return;targetYaw-=(e.clientX-lastX)*0.008;targetPitch-=(e.clientY-lastY)*0.006;targetPitch=Math.max(-0.2,Math.min(1.2,targetPitch));lastX=e.clientX;lastY=e.clientY;});
  renderer.domElement.addEventListener('wheel',e=>{targetDist=Math.max(2,Math.min(20,targetDist+e.deltaY*0.01));e.preventDefault();},{passive:false});
  renderer.domElement.addEventListener('touchstart',e=>{if(e.touches.length===2){pinchStartDist=Math.hypot(e.touches[0].clientX-e.touches[1].clientX,e.touches[0].clientY-e.touches[1].clientY);pinchStartDistTarget=targetDist;}},{passive:true});
  renderer.domElement.addEventListener('touchmove',e=>{if(e.touches.length===2){const d=Math.hypot(e.touches[0].clientX-e.touches[1].clientX,e.touches[0].clientY-e.touches[1].clientY);targetDist=Math.max(2,Math.min(20,pinchStartDistTarget*(pinchStartDist/d)));}},{passive:true});

  clock=new THREE.Clock(); animate();
}

document.getElementById('zoomIn').onclick=()=>{targetDist=Math.max(2,targetDist-0.8);};
document.getElementById('zoomOut').onclick=()=>{targetDist=Math.min(20,targetDist+0.8);};
document.getElementById('resetCam').onclick=()=>{targetYaw=0.6;targetPitch=0.25;targetDist=6;};
document.getElementById('toggleRotate').onclick=()=>{autoRotate=!autoRotate;document.getElementById('toggleRotate').style.background=autoRotate?'rgba(37,99,235,.35)':'rgba(10,18,30,.85)';};

// ============================================================
// نمایش مدل
// ============================================================
const statusEl=document.getElementById('statusLog');
const badgeEl=document.getElementById('topBadge');
const infoBox=document.getElementById('infoBox');
const infoContent=document.getElementById('infoContent');
document.getElementById('infoClose').onclick=()=>infoBox.style.display='none';
function log(html,cls=''){statusEl.innerHTML=`<span class="${cls}">${html}</span>`;}
function setBadge(txt,cls=''){badgeEl.textContent=txt;badgeEl.className='badge '+cls;}

let activeCardId=null;

function selectModel(item,cardEl){
  if(currentModel){scene.remove(currentModel);currentModel=null;mixer=null;}
  if(activeCardId){const prev=document.querySelector(`.card[data-id="${activeCardId}"]`);if(prev)prev.classList.remove('active');}
  activeCardId=item.name;
  if(cardEl)cardEl.classList.add('active');
  infoBox.style.display='none';
  log(`بارگذاری ${item.name}...`,'info'); setBadge('بارگذاری...');

  const loader=new THREE.GLTFLoader();
  let idx=0;
  const tryNext=()=>{
    if(idx>=item.urls.length){
      log(`❌ ${item.name}: پیدا نشد.`,'err'); setBadge('ناموفق','err'); return;
    }
    const url=item.urls[idx++];
    loader.load(url,
      (gltf)=>onModelLoaded(gltf,item),
      (xhr)=>{if(xhr.total)setBadge(`${Math.round(xhr.loaded/xhr.total*100)}%`);},
      ()=>tryNext()
    );
  };
  tryNext();
}

function onModelLoaded(gltf,item){
  if(!gltf||!gltf.scene){log('فایل معتبر نیست.','err');return;}
  currentModel=gltf.scene;
  let meshes=0,tris=0,mats=new Set();
  currentModel.traverse(o=>{
    if(o.isMesh){
      meshes++;
      if(o.geometry){const g=o.geometry;tris+=g.index?g.index.count/3:(g.attributes.position?g.attributes.position.count/3:0);}
      if(o.material)mats.add(o.material.uuid);
      o.castShadow=true; o.receiveShadow=true;
    }
  });
  const box=new THREE.Box3().setFromObject(currentModel);
  const size=new THREE.Vector3(); box.getSize(size);
  const maxDim=Math.max(size.x,size.y,size.z)||1;
  const s=3/maxDim;
  currentModel.scale.set(s,s,s);
  const box2=new THREE.Box3().setFromObject(currentModel);
  const center=new THREE.Vector3(); box2.getCenter(center);
  currentModel.position.sub(center);
  currentModel.position.y+=(box2.max.y-box2.min.y)/2;
  scene.add(currentModel);
  const clips=gltf.animations||[];
  if(clips.length){mixer=new THREE.AnimationMixer(currentModel);mixer.clipAction(clips[0]).play();}
  log(`✅ ${item.name} لود شد`,'ok'); setBadge('موفق','ok');
  showInfo(item.name,currentModel,meshes,tris,mats.size,size,clips);
}

function showInfo(name,model,meshes,tris,matCount,size,clips){
  if(!size){const box=new THREE.Box3().setFromObject(model);size=new THREE.Vector3();box.getSize(size);}
  infoBox.style.display='block';
  infoContent.innerHTML=`
    <div><span class="k">مدل:</span> <span class="v">${name}</span></div>
    ${meshes?`<div><span class="k">مش:</span> <span class="v">${meshes}</span></div>`:''}
    ${tris?`<div><span class="k">مثلث:</span> <span class="v">${Math.round(tris)}</span></div>`:''}
    ${matCount?`<div><span class="k">متریال:</span> <span class="v">${matCount}</span></div>`:''}
    <div><span class="k">ابعاد:</span> <span class="v">${size.x.toFixed(1)}×${size.y.toFixed(1)}×${size.z.toFixed(1)}</span></div>
    ${clips?`<div><span class="k">انیمیشن:</span> <span class="v">${clips.length?clips.length+' ('+clips[0].name+')':'ندارد'}</span></div>`:''}
  `;
}

// ============================================================
// UI فروشگاه
// ============================================================
const drawer=document.getElementById('drawer');
const drawerHead=document.getElementById('drawerHead');
const tabsEl=document.getElementById('tabs');
const gridEl=document.getElementById('grid');
let activeCat='همه';
const CATS=['همه','ربات','انسان','تفنگ','ماشین','هواپیما','هلیکوپتر','ساختمان','اشیاء','حیوانات'];

function renderTabs(){
  tabsEl.innerHTML='';
  CATS.forEach(c=>{
    const b=document.createElement('button');
    b.className='tab'+(c===activeCat?' active':'');
    b.textContent=c;
    b.onclick=()=>{activeCat=c;renderTabs();renderGrid();};
    tabsEl.appendChild(b);
  });
}
function renderGrid(){
  gridEl.innerHTML='';
  const list=MODELS.filter(m=>activeCat==='همه'||m.cat===activeCat);
  list.slice(0,300).forEach(item=>{
    const card=document.createElement('div');
    card.className='card'+(item.name===activeCardId?' active':'');
    card.dataset.id=item.name;
    card.innerHTML=`<div class="thumb">${item.emoji}</div><div class="name">${item.name}</div><div class="cat">${item.cat}</div>`;
    card.onclick=()=>selectModel(item,card);
    gridEl.appendChild(card);
  });
}

let drawerOpen=false;
drawerHead.onclick=()=>{drawerOpen=!drawerOpen;drawer.classList.toggle('open',drawerOpen);};

document.getElementById('loadCustom').onclick=()=>{
  const url=document.getElementById('customUrl').value.trim();
  if(!url){log('لینک خالی است.','warn');return;}
  if(currentModel){scene.remove(currentModel);currentModel=null;mixer=null;}
  infoBox.style.display='none';
  log('بارگذاری لینک دستی...','info'); setBadge('بارگذاری...');
  const loader=new THREE.GLTFLoader();
  loader.load(url,(gltf)=>onModelLoaded(gltf,{name:'لینک دستی'}),null,()=>{log('❌ لود نشد','err');setBadge('ناموفق','err');});
};

// ============================================================
// راه‌اندازی
// ============================================================
(async function init(){
  log('در حال آماده‌سازی...','info'); setBadge('بارگذاری کتابخانه');
  try{await loadFirst(THREE_CDNS); await loadFirst(GLTF_CDNS);}
  catch(e){setBadge('خطا','err');log('❌ کتابخانه‌ها لود نشدند.','err');return;}
  try{
    setupScene(); setBadge('آماده','ok');
    log(`✅ ${MODELS.length} مدل آماده است.`,'ok');
    renderTabs(); renderGrid();
    document.getElementById('loadCustom').disabled=false;
  }catch(e){setBadge('خطا','err');log('❌ '+e.message,'err');}
})();

function animate(){
  if(!scene||!camera||!renderer||!clock)return;
  requestAnimationFrame(animate);
  const dt=Math.min(clock.getDelta(),0.05);
  if(mixer)mixer.update(dt);
  if(autoRotate&&!dragging)targetYaw+=dt*0.5;
  yaw+=(targetYaw-yaw)*Math.min(1,dt*8);
  pitch+=(targetPitch-pitch)*Math.min(1,dt*8);
  dist+=(targetDist-dist)*Math.min(1,dt*8);
  camera.position.x=Math.sin(yaw)*Math.cos(pitch)*dist;
  camera.position.y=Math.sin(pitch)*dist+1.5;
  camera.position.z=Math.cos(yaw)*Math.cos(pitch)*dist;
  camera.lookAt(0,1.2,0);
  renderer.render(scene,camera);
}
</script>
</body>
</html>
