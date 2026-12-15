---
hide:
  - footer
  - toc
---

<h1 align="center">Documentation Projet Orléans SportLudique</h1>

<div id="brainrot-anchor"></div>
<style>
#brainrot{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none;opacity:.5}
#brainrot-pops{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden}
.md-main{position:relative;z-index:1}
.brpop{position:absolute;font-weight:700;white-space:nowrap;animation:brpop .9s forwards}
#brainrot-btn{position:fixed;bottom:12px;right:16px;z-index:5;border:0;border-radius:20px;padding:4px 12px;font-weight:700;cursor:pointer;background:var(--md-code-bg-color);color:var(--md-default-fg-color)}
#brainrot-scream{position:fixed;inset:0;z-index:99999;display:flex;align-items:center;justify-content:center;overflow:hidden;cursor:pointer;animation:brtint 5s ease-out forwards}
#brainrot-scream span{font-size:70vmin;line-height:1;animation:brzoom 5s ease-in forwards}
#brainrot-scream img{max-width:100vw;max-height:100vh;animation:brzoom 5s ease-in forwards}
@keyframes brpop{to{transform:translateY(-50px) scale(1.3);opacity:0}}
@keyframes brtint{from{background:#7a0000}to{background:#000}}
@keyframes brzoom{0%{transform:scale(.2) rotate(-6deg)}8%{transform:scale(1.1) rotate(5deg)}16%{transform:scale(1) rotate(-4deg)}24%{transform:scale(1.15) rotate(3deg)}100%{transform:scale(1.6) rotate(0deg)}}
</style>
<script>
(function(){
if(window.__brainrot) return;
const anchor=document.getElementById('brainrot-anchor');
if(!anchor) return;
window.__brainrot=true;
/* ===== RÉGLAGES ===== */
const MAX=5000;
const START=40;
const SPLIT=2;
const SIZE_MIN=25;
const SIZE_MAX=50;
const SCREAM_CHANCE=1;
const SCREAM_COOLDOWN=20000;
const SCREAM_MIN_SCORE=10;
const VOLUME=100;
const SCREAM_DURATION=5000; /* durée d'affichage en ms (5 secondes) */
/* Chemins relatifs à la racine du site (docs/) -> docs/image_stal/ */
const SCREAM_IMGS=[
'image_stal/flo.png',
'image_stal/flo-2.jpeg',
'image_stal/nolan-1.jpeg',
'image_stal/nolan-2.jpeg',
'image_stal/nolan-3.jpeg'
];
const SCREAM_SOUND='image_stal/freesound_community-scream-90747.mp3';
/* ==================== */
let on=true;
try{
const saved=localStorage.getItem('brainrot');
if(saved==='off') on=false;
else if(saved==='on') on=true;
else if(window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches) on=false;
}catch(e){}
const cv=document.createElement('canvas'); cv.id='brainrot';
const ctx=cv.getContext('2d');
const pops=document.createElement('div'); pops.id='brainrot-pops';
const btn=document.createElement('button'); btn.id='brainrot-btn'; btn.type='button';
btn.title='Activer / désactiver les brainrots';
document.body.appendChild(cv); document.body.appendChild(pops); document.body.appendChild(btn);
const emojis=['🍌','🦈','🪵','☕','🐊','🩰','🧠','🍌','🐘','🦍','🐸','🍕','👽','💀','🥶','🍌'];
const sparks=['✨','💥','🔥','⭐','💫'];
const faces=['👹','😱','💀','👁️','🤡','👺'];
const words=['Tralalero Tralala !','Tung Tung Sahur !','Bombardiro !','Brr brr Patapim !','Ballerina Cappuccina !','Skibidi !','Sigma !','BOOM !','Ohio !','Rizz !'];
function sprite(ch){
const c=document.createElement('canvas'); c.width=64; c.height=64;
const g=c.getContext('2d');
g.font='50px "Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif';
g.textAlign='center'; g.textBaseline='middle';
g.fillText(ch,32,36);
return c;
}
const emojiSprites=emojis.map(sprite);
const sparkSprites=sparks.map(sprite);
/* Précharge les images et le son pour éviter le délai à l'affichage */
SCREAM_IMGS.forEach(function(src){const im=new Image(); im.src=src;});
if(SCREAM_SOUND){try{const pre=new Audio(SCREAM_SOUND); pre.preload='auto';}catch(e){}}
let W=0,H=0,dpr=1;
function resize(){
dpr=Math.min(2,window.devicePixelRatio||1);
W=window.innerWidth; H=window.innerHeight;
cv.width=Math.floor(W*dpr); cv.height=Math.floor(H*dpr);
}
resize();
window.addEventListener('resize',resize);
let items=[], parts=[], rings=[];
let score=0, running=false, audioCtx=null, screaming=false, lastScare=0, activePops=0, screamAudio=null;
function rnd(a,b){return a+Math.random()*(b-a)}
function pick(t){return t[Math.floor(Math.random()*t.length)]}
function label(){btn.textContent=on?('🍌 '+items.length+' · 💥 '+score+' · OFF ?'):'🍌 Activer'}
function unlockAudio(){
try{
const AC=window.AudioContext||window.webkitAudioContext;
if(!AC) return;
if(!audioCtx) audioCtx=new AC();
if(audioCtx.state==='suspended') audioCtx.resume();
}catch(e){}
}
function playSynthScream(){
try{
unlockAudio();
if(!audioCtx) return;
const t=audioCtx.currentTime, dur=1.4;
const master=audioCtx.createGain();
master.gain.setValueAtTime(0,t);
master.gain.linearRampToValueAtTime(VOLUME,t+0.02);
master.gain.exponentialRampToValueAtTime(0.001,t+dur);
master.connect(audioCtx.destination);
[0,1,2].forEach(function(k){
const o=audioCtx.createOscillator(); o.type='sawtooth';
o.frequency.setValueAtTime(500+k*37,t);
o.frequency.exponentialRampToValueAtTime(1400+k*90,t+0.25);
o.frequency.exponentialRampToValueAtTime(700+k*50,t+dur);
const lfo=audioCtx.createOscillator(); const lg=audioCtx.createGain();
lfo.frequency.value=40+k*7; lg.gain.value=120;
lfo.connect(lg); lg.connect(o.frequency);
o.connect(master);
o.start(t); lfo.start(t); o.stop(t+dur); lfo.stop(t+dur);
});
const buf=audioCtx.createBuffer(1,Math.floor(audioCtx.sampleRate*dur),audioCtx.sampleRate);
const d=buf.getChannelData(0);
for(let i=0;i<d.length;i++) d[i]=Math.random()*2-1;
const n=audioCtx.createBufferSource(); n.buffer=buf;
const bp=audioCtx.createBiquadFilter(); bp.type='bandpass'; bp.frequency.value=2000;
const ng=audioCtx.createGain(); ng.gain.value=0.5;
n.connect(bp); bp.connect(ng); ng.connect(master);
n.start(t);
}catch(e){}
}
function playScream(){
try{
if(SCREAM_SOUND){
screamAudio=new Audio(SCREAM_SOUND);
screamAudio.volume=Math.min(1,VOLUME);
const p=screamAudio.play();
if(p&&p.catch) p.catch(function(){playSynthScream();});
return;
}
}catch(e){}
playSynthScream();
}
function stopScream(){
if(screamAudio){try{screamAudio.pause();}catch(e){} screamAudio=null;}
}
function screamer(){
if(screaming) return;
screaming=true; lastScare=Date.now();
const ov=document.createElement('div'); ov.id='brainrot-scream';
if(SCREAM_IMGS.length){
const im=document.createElement('img'); im.src=pick(SCREAM_IMGS); ov.appendChild(im);
}else{
const sp=document.createElement('span'); sp.textContent=pick(faces); ov.appendChild(sp);
}
document.body.appendChild(ov);
playScream();
let timer=null;
function end(){
if(timer){clearTimeout(timer); timer=null;}
ov.remove(); screaming=false; stopScream();
document.removeEventListener('keydown',onKey);
}
function onKey(){end()}
ov.addEventListener('pointerdown',end);
document.addEventListener('keydown',onKey);
timer=setTimeout(end,SCREAM_DURATION);
}
function boom(x,y){
for(let i=0;i<14;i++){
const a=rnd(0,6.283), v=rnd(3,10);
parts.push({x:x,y:y,vx:Math.cos(a)*v,vy:Math.sin(a)*v,life:0,max:rnd(25,55),sp:pick(sparkSprites),r:rnd(0,6),vr:rnd(-0.3,0.3)});
}
if(parts.length>600) parts.splice(0,parts.length-600);
rings.push({x:x,y:y,t:0});
if(rings.length>30) rings.shift();
if(activePops<6){
activePops++;
const w=document.createElement('span');
w.className='brpop'; w.textContent=pick(words);
w.style.left=Math.max(4,Math.min(x-40,W-170))+'px';
w.style.top=Math.max(30,y-30)+'px';
pops.appendChild(w);
setTimeout(function(){w.remove(); activePops--;},900);
}
}
function spawn(x,y,burst){
if(items.length>=MAX) return;
const it={x:x,y:y,vx:rnd(-3,3),vy:rnd(-2,2),r:rnd(0,6),vr:rnd(-0.1,0.1),s:rnd(SIZE_MIN,SIZE_MAX),sp:pick(emojiSprites)};
if(burst){it.vx=rnd(-12,12); it.vy=rnd(-14,-3); it.vr=rnd(-0.4,0.4);}
items.push(it);
}
function removeAt(i){
items[i]=items[items.length-1];
items.pop();
}
function explode(i){
const it=items[i];
const x=it.x, y=it.y;
removeAt(i); score++;
boom(x,y);
for(let k=0;k<SPLIT;k++) spawn(x,y,true);
label();
const reduced=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
if(!reduced&&score>=SCREAM_MIN_SCORE&&Date.now()-lastScare>SCREAM_COOLDOWN&&Math.random()<SCREAM_CHANCE) screamer();
}
function onDown(ev){
if(!on||ev.button>0) return;
unlockAudio();
const t=ev.target;
if(t.closest&&t.closest('a,button,input,textarea,select,label,summary,pre,code,table,nav,header,[role=button]')) return;
for(let i=items.length-1;i>=0;i--){
const it=items[i];
const r=Math.max(it.s*0.6,14);
const dx=ev.clientX-it.x, dy=ev.clientY-it.y;
if(dx*dx+dy*dy<r*r){explode(i);break;}
}
}
function onMove(ev){
if(!on||ev.pointerType!=='mouse') return;
const mx=ev.clientX, my=ev.clientY;
for(let i=0;i<items.length;i++){
const it=items[i];
const dx=it.x-mx, dy=it.y-my;
if(dx>90||dx<-90||dy>90||dy<-90) continue;
const d=Math.hypot(dx,dy);
if(d<90&&d>0){it.vx+=dx/d*1.2; it.vy+=dy/d*1.2;}
}
}
function frame(){
ctx.setTransform(1,0,0,1,0,0);
ctx.clearRect(0,0,cv.width,cv.height);
ctx.globalAlpha=1;
for(let i=0;i<items.length;i++){
const it=items[i], h=it.s/2;
it.vy+=0.25; it.x+=it.vx; it.y+=it.vy; it.r+=it.vr;
it.vx*=0.995; it.vr*=0.99;
if(it.x<h){it.x=h;it.vx*=-0.8}
else if(it.x>W-h){it.x=W-h;it.vx*=-0.8}
if(it.y<h){it.y=h;it.vy*=-0.8}
else if(it.y>H-h){it.y=H-h;it.vy*=-0.6;it.vx*=0.96;it.vr*=0.9;if(Math.abs(it.vy)<1)it.vy=0}
const c=Math.cos(it.r)*dpr, s=Math.sin(it.r)*dpr;
ctx.setTransform(c,s,-s,c,it.x*dpr,it.y*dpr);
ctx.drawImage(it.sp,-h,-h,it.s,it.s);
}
for(let i=parts.length-1;i>=0;i--){
const p=parts[i];
p.life++;
if(p.life>=p.max){parts[i]=parts[parts.length-1]; parts.pop(); continue;}
p.vy+=0.15; p.vx*=0.97; p.x+=p.vx; p.y+=p.vy; p.r+=p.vr;
const c=Math.cos(p.r)*dpr, s=Math.sin(p.r)*dpr;
ctx.globalAlpha=1-p.life/p.max;
ctx.setTransform(c,s,-s,c,p.x*dpr,p.y*dpr);
ctx.drawImage(p.sp,-12,-12,24,24);
}
ctx.globalAlpha=1;
ctx.setTransform(dpr,0,0,dpr,0,0);
ctx.strokeStyle='#ffd54a'; ctx.lineWidth=4;
for(let i=rings.length-1;i>=0;i--){
const g=rings[i];
g.t++;
if(g.t>26){rings.splice(i,1); continue;}
ctx.globalAlpha=1-g.t/26;
ctx.beginPath(); ctx.arc(g.x,g.y,10+g.t*4,0,6.283); ctx.stroke();
}
ctx.globalAlpha=1;
}
function loop(){
if(!on){running=false;return;}
frame();
requestAnimationFrame(loop);
}
function setOn(v){
on=v;
try{localStorage.setItem('brainrot',v?'on':'off');}catch(e){}
cv.style.display=v?'':'none';
pops.style.display=v?'':'none';
if(v&&items.length===0){for(let i=0;i<START;i++) spawn(rnd(30,Math.max(60,W-30)),rnd(20,200),false);}
label();
if(v&&!running){running=true;loop();}
}
btn.addEventListener('click',function(){setOn(!on)});
document.addEventListener('pointerdown',onDown);
document.addEventListener('pointermove',onMove);
const watch=setInterval(function(){
if(!document.body.contains(anchor)){
clearInterval(watch);
cv.remove(); pops.remove(); btn.remove();
document.removeEventListener('pointerdown',onDown);
document.removeEventListener('pointermove',onMove);
window.removeEventListener('resize',resize);
stopScream();
on=false; window.__brainrot=false;
}
},1000);
setOn(on);
})();
</script>

---

<h2 align="center">SOMMAIRE</h2>

- **[Hardware](Hardware/index.md)**
    - [Réinitialisation d'un Routeur 1921](Hardware/reinitialisation-routeur.md)
    - [Configuration d'un Routeur](<Hardware/routeur.md>)
    - [Réinitialisation d'un Switch Catalyst 3750](<Hardware/reinitialisation-switch.md>)
    - [Configuration d'un Switch](<Hardware/switch.md>)
    - [Configuration d'un FireWall](<Hardware/config-Firewall.md>)

- **[Réseau](reseau/index.md)**
    - [VLAN](<reseau/vlan.md>)
    - [INFRA](<reseau/Infrastructure.md>)

- **[Problèmes](Problème/index.md)**
    - [Stack](<Problème/Stack.md>)
    - [Cypher](<Problème/Cypher.md>)
    - [Spanning-tree](<Problème/Spanning-tree.md>)

- **[Certificats](<Certificat/index.md>)**
    - [Certification Intermédiaire](<Certificat/AutoritéGroupe-signer-Par-Prof.md>)
    - [Gestion des certificats](<Certificat/Gestion-des-certificats.md>)
    - [Wildcard](<Certificat/Wildcard.md>)

- **[Services](<Services/index.md>)**
    - [DHCP](<Services/DHCP.md>)
    - [Configuration du DNS (Unbound / Bind9)](<Services/DNS.md>)
    - [Configuration de Stalwart](<Services/Stalwart.md>)
    - [Artica](<Services/Artica.md>)
    - [Ansible](<Services/Ansible.md>)
