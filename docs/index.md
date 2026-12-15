---
hide:
  - footer
  - toc
---

<h1 align="center">Documentation Projet Orléans SportLudique</h1>

<div id="brainrot-anchor"></div>
<style>
#brainrot{position:fixed;inset:0;z-index:0;overflow:hidden;pointer-events:none;opacity:.45}
.md-main{position:relative;z-index:1}
#brainrot .b,#brainrot .pt,#brainrot .pop,#brainrot .ring{position:absolute;left:0;top:0;line-height:1;will-change:transform}
#brainrot .pop{font-weight:700;white-space:nowrap;animation:brpop .9s forwards}
#brainrot .ring{width:30px;height:30px;margin:-15px 0 0 -15px;border:4px solid #ffd54a;border-radius:50%}
#brainrot-btn{position:fixed;bottom:12px;right:16px;z-index:5;border:0;border-radius:20px;padding:4px 12px;font-weight:700;cursor:pointer;background:var(--md-code-bg-color);color:var(--md-default-fg-color)}
@keyframes brpop{to{transform:translateY(-50px) scale(1.3);opacity:0}}
</style>
<script>
(function(){
if(window.__brainrot) return;
const anchor=document.getElementById('brainrot-anchor');
if(!anchor) return;
window.__brainrot=true;
let on=true;
try{
const saved=localStorage.getItem('brainrot');
if(saved==='off') on=false;
else if(saved==='on') on=true;
else if(window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches) on=false;
}catch(e){}
const zone=document.createElement('div'); zone.id='brainrot';
const btn=document.createElement('button'); btn.id='brainrot-btn'; btn.type='button';
btn.title='Activer / désactiver les brainrots';
document.body.appendChild(zone); document.body.appendChild(btn);
const emojis=['🍌','🦈','🪵','☕','🐊','🩰','🧠','🍌','🐘','🦍','🐸','🍕','👽','💀','🥶','🍌'];
const sparks=['✨','💥','🔥','⭐','💫'];
const words=['Tralalero Tralala !','Tung Tung Sahur !','Bombardiro !','Brr brr Patapim !','Ballerina Cappuccina !','Skibidi !','Sigma !','BOOM !','Ohio !','Rizz !'];
const MAX=40;
let items=[], score=0, running=false;
function rnd(a,b){return a+Math.random()*(b-a)}
function pick(t){return t[Math.floor(Math.random()*t.length)]}
function label(){btn.textContent=on?('🍌 '+score+' · OFF ?'):'🍌 Activer'}
function boom(x,y){
for(let i=0;i<14;i++){
const p=document.createElement('span');
p.className='pt'; p.textContent=pick(sparks);
p.style.left=x+'px'; p.style.top=y+'px';
zone.appendChild(p);
const a=rnd(0,6.283), d=rnd(60,170);
const an=p.animate([
{transform:'translate(0,0) scale(1) rotate(0deg)',opacity:1},
{transform:'translate('+Math.cos(a)*d+'px,'+Math.sin(a)*d+'px) scale(0.2) rotate('+rnd(-360,360)+'deg)',opacity:0}
],{duration:rnd(500,1000),easing:'cubic-bezier(.1,.8,.3,1)'});
an.onfinish=function(){p.remove()};
}
const ring=document.createElement('span');
ring.className='ring'; ring.style.left=x+'px'; ring.style.top=y+'px';
zone.appendChild(ring);
const ra=ring.animate([{transform:'scale(0.3)',opacity:1},{transform:'scale(6)',opacity:0}],{duration:450,easing:'ease-out'});
ra.onfinish=function(){ring.remove()};
const w=document.createElement('span');
w.className='pop'; w.textContent=pick(words);
w.style.left=Math.max(4,Math.min(x-40,window.innerWidth-170))+'px';
w.style.top=Math.max(30,y-30)+'px';
zone.appendChild(w); setTimeout(function(){w.remove()},900);
}
function kill(it){
it.el.remove();
const i=items.indexOf(it);
if(i>-1) items.splice(i,1);
}
function spawn(x,y,burst){
if(items.length>=MAX) kill(items[0]);
const s=rnd(28,58);
const el=document.createElement('span');
el.className='b'; el.textContent=pick(emojis); el.style.fontSize=s+'px';
zone.appendChild(el);
const it={el:el,s:s,x:x-s/2,y:y-s/2,vx:rnd(-3,3),vy:rnd(-2,2),r:0,vr:rnd(-6,6)};
if(burst){it.vx=rnd(-16,16); it.vy=rnd(-18,-4); it.vr=rnd(-30,30);}
items.push(it);
}
function explode(it){
const cx=it.x+it.s/2, cy=it.y+it.s/2;
kill(it); score++;
boom(cx,cy);
const n=2+Math.floor(Math.random()*3);
for(let k=0;k<n;k++) spawn(cx,cy,true);
label();
}
function onDown(ev){
if(!on||ev.button>0) return;
const t=ev.target;
if(t.closest&&t.closest('a,button,input,textarea,select,label,summary,pre,code,table,nav,header,[role=button]')) return;
for(let i=items.length-1;i>=0;i--){
const it=items[i];
if(Math.hypot(ev.clientX-(it.x+it.s/2),ev.clientY-(it.y+it.s/2))<it.s*0.6){explode(it);break;}
}
}
function onMove(ev){
if(!on||ev.pointerType!=='mouse') return;
items.forEach(function(it){
const dx=it.x+it.s/2-ev.clientX, dy=it.y+it.s/2-ev.clientY, d=Math.hypot(dx,dy);
if(d<90&&d>0){it.vx+=dx/d*1.2; it.vy+=dy/d*1.2;}
});
}
function step(){
const W=window.innerWidth, H=window.innerHeight;
items.forEach(function(it){
it.vy+=0.25; it.x+=it.vx; it.y+=it.vy; it.r+=it.vr;
it.vx*=0.995; it.vr*=0.98;
const mw=W-it.s, mh=H-it.s;
if(it.x<0){it.x=0;it.vx*=-0.8}
if(it.x>mw){it.x=mw;it.vx*=-0.8}
if(it.y<0){it.y=0;it.vy*=-0.8}
if(it.y>mh){it.y=mh;it.vy*=-0.7;it.vx*=0.97;if(Math.abs(it.vy)<1)it.vy=0}
});
for(let i=0;i<items.length;i++){
for(let j=i+1;j<items.length;j++){
const a=items[i], b=items[j];
const dx=(b.x+b.s/2)-(a.x+a.s/2), dy=(b.y+b.s/2)-(a.y+a.s/2);
const d=Math.hypot(dx,dy), min=(a.s+b.s)*0.4;
if(d<min&&d>0){
const nx=dx/d, ny=dy/d, o=(min-d)/2;
a.x-=nx*o; a.y-=ny*o; b.x+=nx*o; b.y+=ny*o;
const t1=a.vx,t2=a.vy; a.vx=b.vx; a.vy=b.vy; b.vx=t1; b.vy=t2;
}
}
}
items.forEach(function(it){
it.el.style.transform='translate('+it.x+'px,'+it.y+'px) rotate('+it.r+'deg)';
});
}
function loop(){
if(!on){running=false;return;}
step();
requestAnimationFrame(loop);
}
function setOn(v){
on=v;
try{localStorage.setItem('brainrot',v?'on':'off');}catch(e){}
zone.style.display=v?'':'none';
if(v&&items.length===0){for(let i=0;i<8;i++) spawn(rnd(40,Math.max(60,window.innerWidth-40)),rnd(20,200),false);}
label();
if(v&&!running){running=true;loop();}
}
btn.addEventListener('click',function(){setOn(!on)});
document.addEventListener('pointerdown',onDown);
document.addEventListener('pointermove',onMove);
const watch=setInterval(function(){
if(!document.body.contains(anchor)){
clearInterval(watch);
zone.remove(); btn.remove();
document.removeEventListener('pointerdown',onDown);
document.removeEventListener('pointermove',onMove);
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