<!doctype html>  
<html lang="en">  
<head>  
<meta charset="utf-8" />  
<meta name="viewport" content="width=device-width,initial-scale=1" />  
<title>Mini Kart — Top-down Arcade Racer</title>  
<style>  
  html,body { height:100%; margin:0; background:#222; display:flex; align-items:center; justify-content:center; font-family:Segoe UI, Roboto, Arial;}  
  #game { background: #68b; box-shadow: 0 10px 30px rgba(0,0,0,.6); }  
  #ui { color:#fff; width:800px; display:flex; justify-content:space-between; margin-top:8px; }  
  .panel { background:rgba(0,0,0,.45); padding:6px 10px; border-radius:6px; font-size:14px; }  
  button { padding:6px 10px; border-radius:6px; border:none; background:#09f; color:#fff; cursor:pointer; }  
  button:active { transform:translateY(1px); }  
  small { color:#ccc; display:block; margin-top:4px; }  
</style>  
</head>  
<body>  
  
<canvas id="game" width="800" height="600"></canvas>  
<div id="ui">  
  <div class="panel" id="hud">Press SPACE to start<br><small>Controls — Player1: Arrows, Player2: WASD (join)</small></div>  
  <div class="panel" id="controls">  
    <button id="resetBtn">Reset</button>  
    <button id="toggleAI">Toggle AI (1/2/3)</button>  
    <small id="msg"></small>  
  </div>  
</div>  
  
<script>  
/* -------------------------  
   Mini Kart — index.html  
   Top-down arcade kart racer  
   ------------------------- */  
  
const canvas = document.getElementById('game');  
const ctx = canvas.getContext('2d');  
const W = canvas.width, H = canvas.height;  
  
let gameState = 'stopped'; // 'stopped' 'running' 'finished'  
let raceLaps = 3;  
let aiCount = 2;  
  
const hud = document.getElementById('hud');  
const msg = document.getElementById('msg');  
document.getElementById('resetBtn').onclick = resetGame;  
document.getElementById('toggleAI').onclick = () => { aiCount = (aiCount % 3) + 1; msg.textContent = `AI opponents: ${aiCount}`; resetGame(); };  
  
/* -------------------------  
   Track / Waypoints / Checkpoints  
   We'll make a simple oval-ish track using polygon boundaries.  
   ------------------------- */  
  
const outerTrack = [  
  {x:80,y:80},{x:720,y:90},{x:740,y:510},{x:80,y:520}  
];  
const innerTrack = [  
  {x:220,y:180},{x:580,y:200},{x:610,y:420},{x:220,y:390}  
];  
  
// compute track centerline waypoints (midpoint of corresponding outer/inner vertices)  
const waypoints = [];  
for (let i=0;i<outerTrack.length;i++){  
  const a=outerTrack[i], b=innerTrack[i];  
  waypoints.push({x:(a.x+b.x)/2, y:(a.y+b.y)/2});  
}  
// add more intermediate waypoints to smooth AI path  
for (let i=0;i<waypoints.length;i++){  
  const a=waypoints[i], b=waypoints[(i+1)%waypoints.length];  
  waypoints.splice(i+1,0,{x:(a.x+b.x)/2, y:(a.y+b.y)/2});  
  i++;  
}  
  
/* -------------------------  
   Game objects: Karts, Items  
   ------------------------- */  
  
class Kart {  
  constructor(opts){  
    this.x = opts.x; this.y = opts.y;  
    this.angle = opts.angle || 0;  
    this.color = opts.color || '#ff0';  
    this.name = opts.name || 'AI';  
    this.speed = 0;  
    this.maxSpeed = 3.4 + (Math.random()*1.2); // small variance  
    this.accel = 0.12;  
    this.braking = 0.2;  
    this.turnSpeed = 0.045;  
    this.radius = 12;  
    this.lap = 0;  
    this.checkIndex = 0;  
    this.items = [];  
    this.isPlayer = !!opts.isPlayer;  
    this.controls = opts.controls || {};  
    this.boostTimer = 0;  
    this.slowTimer = 0;  
    this.crashedTimer = 0;  
  }  
  update(dt, input){  
    if (this.crashedTimer > 0) { this.crashedTimer -= dt; if(this.crashedTimer<=0) this.speed = 0; return; }  
    // Apply item effects  
    let maxS = this.maxSpeed * (this.slowTimer>0 ? 0.5 : 1) * (this.boostTimer>0 ? 1.6 : 1);  
    if (this.boostTimer>0) this.boostTimer -= dt;  
    if (this.slowTimer>0) this.slowTimer -= dt;  
  
    // Controls  
    let accelerating = false, braking = false, turnLeft=false, turnRight=false;  
    if (this.isPlayer && input){  
      accelerating = input.accel;  
      braking = input.brake;  
      turnLeft = input.left;  
      turnRight = input.right;  
    }  
  
    // AI simple controller (if not player)  
    if (!this.isPlayer) {  
      const target = waypoints[this.checkIndex];  
      const dx = target.x - this.x, dy = target.y - this.y;  
      const desired = Math.atan2(dy,dx);  
      let diff = normalizeAngle(desired - this.angle);  
      if (Math.abs(diff) > 0.2) {  
        if (diff > 0) turnRight = true; else turnLeft = true;  
      }  
      accelerating = true;  
      // slow before sharp turns  
      if (Math.abs(diff) > 1.25) accelerating = false;  
      // if close to waypoint, advance  
      if (distance(this, target) < 18) this.checkIndex = (this.checkIndex + 1) % waypoints.length;  
    }  
  
    // Speed / physics  
    if (accelerating) this.speed += this.accel;  
    else this.speed -= 0.04; // natural friction  
    if (braking) this.speed -= this.braking;  
  
    // clamp speed  
    this.speed = clamp(this.speed, -1.2, maxS);  
  
    // turning influenced by speed  
    let turn = 0;  
    if (turnLeft) turn -= this.turnSpeed * (this.speed/Math.max(0.3, this.maxSpeed));  
    if (turnRight) turn += this.turnSpeed * (this.speed/Math.max(0.3, this.maxSpeed));  
    this.angle += turn;  
  
    // position update  
    this.x += Math.cos(this.angle) * this.speed;  
    this.y += Math.sin(this.angle) * this.speed;  
  
    // collisions with track boundaries (simple containment)  
    if (!pointInPolygon(this.x, this.y, outerTrack)) {  
      // off map = bounce back + slow  
      this.x -= Math.cos(this.angle) * this.speed * 1.8;  
      this.y -= Math.sin(this.angle) * this.speed * 1.8;  
      this.speed *= -0.3;  
      this.crashedTimer = 0.08;  
    } else if (pointInPolygon(this.x, this.y, innerTrack)) {  
      // hit inner island  
      this.x -= Math.cos(this.angle) * this.speed * 1.6;  
      this.y -= Math.sin(this.angle) * this.speed * 1.6;  
      this.speed *= -0.3;  
      this.crashedTimer = 0.08;  
    }  
  
    // checkpoints / lap detection: rough approach using waypoint index  
    // when checkIndex wraps to 0, we completed a lap  
    // handled externally by race logic  
  }  
  
  draw(ctx){  
    ctx.save();  
    ctx.translate(this.x, this.y);  
    ctx.rotate(this.angle);  
    // shadow  
    ctx.fillStyle = 'rgba(0,0,0,0.25)';  
    ctx.beginPath(); ctx.ellipse(0,10,14,6,0,0,Math.PI*2); ctx.fill();  
    // body  
    ctx.fillStyle = this.color;  
    roundRect(ctx, -14, -10, 28, 20, 4);  
    ctx.fill();  
    // wheels  
    ctx.fillStyle = '#222';  
    ctx.fillRect(-12, -14, 6, 4);  
    ctx.fillRect(6, -14, 6, 4);  
    ctx.fillRect(-12, 10, 6, 4);  
    ctx.fillRect(6, 10, 6, 4);  
    // small name  
    ctx.fillStyle = 'rgba(255,255,255,0.9)';  
    ctx.font = '10px sans-serif';  
    ctx.textAlign='center';  
    ctx.fillText(this.name, 0, -14);  
    ctx.restore();  
  }  
}  
  
/* -------------------------  
   Utility functions  
   ------------------------- */  
  
function clamp(v,a,b){return Math.max(a,Math.min(b,v));}  
function distance(a,b){ return Math.hypot((a.x-b.x),(a.y-b.y)); }  
function normalizeAngle(a){  
  while (a > Math.PI) a -= Math.PI*2;  
  while (a < -Math.PI) a += Math.PI*2;  
  return a;  
}  
function pointInPolygon(x,y,poly){  
  // ray-casting algorithm  
  let inside=false;  
  for (let i=0,j=poly.length-1;i<poly.length;j=i++){  
    const xi=poly[i].x, yi=poly[i].y;  
    const xj=poly[j].x, yj=poly[j].y;  
    const intersect = ((yi>y)!=(yj>y)) && (x < (xj-xi)*(y-yi)/(yj-yi)+xi);  
    if (intersect) inside = !inside;  
  }  
  return inside;  
}  
function roundRect(ctx,x,y,w,h,r){  
  if (typeof r === 'undefined') r = 5;  
  ctx.beginPath();  
  ctx.moveTo(x+r, y);  
  ctx.arcTo(x+w, y,   x+w, y+h, r);  
  ctx.arcTo(x+w, y+h, x,   y+h, r);  
  ctx.arcTo(x,   y+h, x,   y,   r);  
  ctx.arcTo(x,   y,   x+w, y,   r);  
  ctx.closePath();  
}  
  
/* -------------------------  
   Game state init  
   ------------------------- */  
  
let players = [];  
let ais = [];  
let items = []; // {x,y,type,ttl}  
let allKarts = [];  
  
function spawnKarts(){  
  players = [];  
  ais = [];  
  allKarts = [];  
  // starting grid near top-left of track centerline  
  const startLine = {x: 150, y: 120, angle: 0};  
  const colors = ['#ff5555','#55ff55','#55aaff','#ff55ff','#ffd24d'];  
  // Player 1  
  players.push(new Kart({x:startLine.x, y:startLine.y, angle: 0, color: colors[0], name:'P1', isPlayer:true}));  
  // optional Player 2 (join) - start off; we'll allow joining by pressing keys  
  // AI opponents  
  for (let i=0;i<aiCount;i++){  
    const s = new Kart({x:startLine.x - (i+1)*26, y:startLine.y + (i+1)*18, angle: 0, color: colors[(i+1)%colors.length], name:`AI${i+1}`, isPlayer:false});  
    ais.push(s);  
  }  
  allKarts = players.concat(ais);  
}  
  
/* -------------------------  
   Input handling  
   ------------------------- */  
  
const keys = {};  
window.addEventListener('keydown', e => {  
  keys[e.key.toLowerCase()] = true;  
  // start race  
  if (e.code === 'Space' && gameState !== 'running') {  
    startRace();  
  }  
  // player 2 join: press any wasd key  
  if (['w','a','s','d'].includes(e.key.toLowerCase()) && players.length < 2) {  
    const p2 = new Kart({x: players[0].x-26, y: players[0].y+22, angle:0, color:'#55aaff', name:'P2', isPlayer:true, controls:{up:'w',left:'a',down:'s',right:'d',item:'q'}});  
    players.push(p2); allKarts.push(p2); msg.textContent = 'P2 joined!';  
  }  
});  
window.addEventListener('keyup', e => {  
  keys[e.key.toLowerCase()] = false;  
});  
  
function getInputForPlayer(playerIndex){  
  const p = players[playerIndex];  
  if (!p || !p.isPlayer) return null;  
  const ctrl = (playerIndex === 0) ? {up:'ArrowUp',down:'ArrowDown',left:'ArrowLeft',right:'ArrowRight',item:' '} : {up:'w',down:'s',left:'a',right:'d',item:'q'};  
  return {  
    accel: !!keys[(ctrl.up).toLowerCase()],  
    brake: !!keys[(ctrl.down).toLowerCase()],  
    left:  !!keys[(ctrl.left).toLowerCase()],  
    right: !!keys[(ctrl.right).toLowerCase()],  
    item:  !!keys[(ctrl.item).toLowerCase()],  
  };  
}  
  
/* -------------------------  
   Items: spawn, pickup, use  
   ------------------------- */  
  
function spawnItem(x,y){  
  const types = ['banana','boost'];  
  items.push({x,y,type:types[Math.floor(Math.random()*types.length)],ttl: 999});  
}  
  
function handleItems(dt){  
  // random spawn occasionally  
  if (Math.random() < 0.005) {  
    // choose random point inside track ring  
    const x = 100 + Math.random()*(W-200);  
    const y = 100 + Math.random()*(H-200);  
    if (pointInPolygon(x,y,outerTrack) && !pointInPolygon(x,y,innerTrack)) spawnItem(x,y);  
  }  
  // pickup  
  for (let i=items.length-1;i>=0;i--){  
    const it = items[i];  
    for (let k of allKarts){  
      if (distance(it,k) < 18){  
        // give item to kart  
        if (it.type === 'banana') k.items.push('banana');  
        else if (it.type === 'boost') k.items.push('boost');  
        items.splice(i,1);  
        break;  
      }  
    }  
  }  
  // item usage by players  
  players.forEach(p => {  
    const input = getInputForPlayer(players.indexOf(p));  
    if (input && input.item && p.items.length>0){  
      const used = p.items.shift();  
      if (used === 'banana'){  
        // drop banana behind  
        const bx = p.x - Math.cos(p.angle)*20;  
        const by = p.y - Math.sin(p.angle)*20;  
        items.push({x:bx,y:by,type:'banana_dropped',ttl:8});  
      } else if (used === 'boost'){  
        p.boostTimer = 1.8; // seconds  
      }  
    }  
  });  
  // banana effect (dropped)  
  for (let i=items.length-1;i>=0;i--){  
    const it = items[i];  
    it.ttl -= dt;  
    if (it.ttl <= 0) { items.splice(i,1); continue; }  
    if (it.type === 'banana_dropped'){  
      for (let k of allKarts){  
        if (distance(it,k) < 14){  
          // slow the kart  
          k.slowTimer = 1.6;  
          items.splice(i,1);  
          break;  
        }  
      }  
    }  
  }  
}  
  
/* -------------------------  
   Race logic: lap counting & ranking  
   ------------------------- */  
  
function updateCheckpoints(){  
  // using waypoint indices as checkpoints — when kart's checkIndex wraps (we monitor externally)  
  // we'll check if a kart passed the final waypoint (close to waypoints[0]) to add a lap  
  allKarts.forEach(k => {  
    // if k reached waypoint 0 recently and advanced, we count a lap when checkIndex becomes 0 and position near start  
    // We'll use a small helper: if k is near waypoint0 and k.prevCheck != k.checkIndex and k.checkIndex==0 => lap++  
    if (!k._prevCheck) k._prevCheck = k.checkIndex;  
    if (k._prevCheck !== k.checkIndex && k.checkIndex === 0) {  
      k.lap++;  
      if (k.lap >= raceLaps) {  
        // finished  
        if (k.isPlayer) {  
          gameState = 'finished';  
          hud.innerHTML = `<strong>Race finished! ${k.name} wins (you)!</strong>`;  
        } else {  
          // check if all players finished  
          let everyoneFinished = players.every(p => p.lap >= raceLaps);  
          if (everyoneFinished) { gameState = 'finished'; hud.innerHTML = '<strong>Race finished!</strong>'; }  
        }  
      }  
    }  
    k._prevCheck = k.checkIndex;  
  });  
}  
  
function rankKarts(){  
  // ranking by lap, then progress around track: lap*waypoints.length + checkIndex + fractional progress  
  allKarts.forEach(k => {  
    // fractional progress: distance to next waypoint  
    const wp = waypoints[k.checkIndex];  
    const next = waypoints[(k.checkIndex+1)%waypoints.length];  
    const total = distance(wp,next) + 1e-6;  
    const frac = 1 - clamp(distance(k, next)/total, 0, 1);  
    k._progressVal = k.lap * waypoints.length + k.checkIndex + frac;  
  });  
  allKarts.sort((a,b) => b._progressVal - a._progressVal);  
}  
  
/* -------------------------  
   Collision between karts  
   ------------------------- */  
  
function handleCollisions(){  
  for (let i=0;i<allKarts.length;i++){  
    for (let j=i+1;j<allKarts.length;j++){  
      const a = allKarts[i], b = allKarts[j];  
      const d = distance(a,b);  
      if (d < a.radius + b.radius - 2){  
        // simple resolve: push them apart and reduce speed  
        const nx = (b.x - a.x)/d, ny = (b.y - a.y)/d;  
        const overlap = (a.radius + b.radius) - d;  
        a.x -= nx * overlap * 0.5; a.y -= ny * overlap * 0.5;  
        b.x += nx * overlap * 0.5; b.y += ny * overlap * 0.5;  
        // exchange some momentum  
        const avg = (a.speed + b.speed)*0.5;  
        a.speed = avg * 0.6; b.speed = avg * 0.6;  
      }  
    }  
  }  
}  
  
/* -------------------------  
   Rendering  
   ------------------------- */  
  
function drawTrack(){  
  // outer  
  ctx.fillStyle = '#2b8f7a';  
  ctx.beginPath();  
  ctx.moveTo(outerTrack[0].x, outerTrack[0].y);  
  for (let p of outerTrack) ctx.lineTo(p.x,p.y);  
  ctx.closePath(); ctx.fill();  
  
  // inner island  
  ctx.fillStyle = '#2b8f7a';  
  ctx.beginPath(); ctx.moveTo(innerTrack[0].x, innerTrack[0].y);  
  for (let p of innerTrack) ctx.lineTo(p.x,p.y);  
  ctx.closePath(); ctx.fill();  
  
  // roadway (subtract inner)  
  ctx.fillStyle = '#444';  
  // draw outer then inner as hole  
  ctx.beginPath();  
  ctx.moveTo(outerTrack[0].x, outerTrack[0].y);  
  for (let p of outerTrack) ctx.lineTo(p.x,p.y);  
  ctx.moveTo(innerTrack[0].x, innerTrack[0].y);  
  for (let p of innerTrack) ctx.lineTo(p.x,p.y);  
  ctx.fill();  
  
  // lane markings (rough)  
  ctx.strokeStyle = 'rgba(255,255,255,0.35)';  
  ctx.setLineDash([16,10]);  
  ctx.lineWidth = 3;  
  // draw centerline connecting waypoints  
  ctx.beginPath();  
  ctx.moveTo(waypoints[0].x, waypoints[0].y);  
  for (let p of waypoints) ctx.lineTo(p.x,p.y);  
  ctx.closePath(); ctx.stroke();  
  ctx.setLineDash([]);  
}  
  
function drawItems(){  
  for (let it of items){  
    if (it.type === 'banana' || it.type === 'banana_dropped'){  
      ctx.fillStyle = '#ffcc33';  
      ctx.beginPath(); ctx.ellipse(it.x, it.y, 8,6,0,0,Math.PI*2); ctx.fill();  
      ctx.fillStyle='#c77'; ctx.fillRect(it.x-4, it.y-4, 8,2);  
    } else if (it.type === 'boost'){  
      ctx.fillStyle = '#68f';  
      ctx.beginPath(); ctx.arc(it.x, it.y, 8,0,Math.PI*2); ctx.fill();  
      ctx.fillStyle='#fff'; ctx.font='10px sans-serif'; ctx.textAlign='center'; ctx.fillText('B', it.x, it.y+3);  
    }  
  }  
}  
  
/* -------------------------  
   Main loop  
   ------------------------- */  
  
let lastT = performance.now();  
function loop(t){  
  const dt = Math.min(0.06, (t-lastT)/1000);  
  lastT = t;  
  update(dt);  
  render();  
  if (gameState !== 'finished') requestAnimationFrame(loop);  
}  
  
function update(dt){  
  if (gameState !== 'running') return;  
  // inputs & updates  
  for (let i=0;i<players.length;i++){  
    const p = players[i];  
    const input = getInputForPlayer(i);  
    p.update(dt, input);  
  }  
  for (let ai of ais) ai.update(dt, null);  
  
  handleCollisions();  
  handleItems(dt);  
  updateCheckpoints();  
  rankKarts();  
  
  // update HUD  
  const posText = allKarts.indexOf(players[0]) + 1;  
  hud.innerHTML = `<strong>Lap ${players[0].lap+1}/${raceLaps}</strong> &nbsp; | &nbsp; Pos: ${posText}/${allKarts.length} &nbsp; | &nbsp; Speed: ${Math.round(players[0].speed*30)}`;  
}  
  
function render(){  
  // clear  
  ctx.clearRect(0,0,W,H);  
  
  // track  
  drawTrack();  
  
  // items  
  drawItems();  
  
  // draw karts in z-order by y to fake depth  
  const sorted = allKarts.slice().sort((a,b)=>a.y-b.y);  
  for (let k of sorted) k.draw(ctx);  
  
  // leaderboard  
  ctx.save();  
  ctx.globalAlpha = 0.9;  
  ctx.fillStyle = 'rgba(0,0,0,0.6)';  
  ctx.fillRect(8,8,200,120);  
  ctx.fillStyle = '#fff';  
  ctx.font = '14px sans-serif';  
  ctx.fillText('Leaderboard', 16, 28);  
  ctx.font = '13px sans-serif';  
  for (let i=0;i<Math.min(allKarts.length,8);i++){  
    const k = allKarts[i];  
    ctx.fillStyle = k.isPlayer ? '#ffd' : '#ddd';  
    ctx.fillText(`${i+1}. ${k.name} (L${k.lap})`, 16, 48 + i*14);  
  }  
  ctx.restore();  
  
  // small help text  
  if (gameState !== 'running'){  
    ctx.save();  
    ctx.fillStyle = 'rgba(0,0,0,0.6)';  
    ctx.fillRect(W/2 - 180, H/2-40, 360, 80);  
    ctx.fillStyle = '#fff';  
    ctx.textAlign='center';  
    ctx.font='18px sans-serif';  
    ctx.fillText(gameState === 'stopped' ? 'Press SPACE to Start Race' : 'Race finished!', W/2, H/2 - 6);  
    ctx.font='12px sans-serif';  
    ctx.fillText('Player1: Arrow keys. Player2: WASD (press any to join). Use Q (P2) or SPACE (P1) to use item', W/2, H/2 + 20);  
    ctx.restore();  
  }  
}  
  
/* -------------------------  
   Start / Reset  
   ------------------------- */  
  
function startRace(){  
  if (gameState === 'running') return;  
  spawnKarts();  
  // place items list empty  
  items = [];  
  gameState = 'running';  
  hud.innerHTML = `<strong>Lap 1/${raceLaps}</strong>`;  
  lastT = performance.now();  
  requestAnimationFrame(loop);  
}  
  
function resetGame(){  
  gameState = 'stopped';  
  hud.innerHTML = 'Press SPACE to start<br><small>Controls — Player1: Arrows, Player2: WASD (join)</small>';  
  items = [];  
  msg.textContent = '';  
  // quick draw one frame  
  spawnKarts();  
  render();  
}  
  
resetGame();  
  
/* -------------------------  
   Start helper: spawn some items initially and randomize a bit  
   ------------------------- */  
for (let i=0;i<5;i++){  
  const x = 150 + Math.random()*(W-300);  
  const y = 150 + Math.random()*(H-300);  
  if (pointInPolygon(x,y,outerTrack) && !pointInPolygon(x,y,innerTrack)) spawnItem(x,y);  
}  
  
</script>  
</body>  
</html>  
