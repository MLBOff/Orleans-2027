---
hide:
  - footer
  - toc
---

<h1 align="center">Documentation Projet Orléans SportLudique</h1>

<div id="brainrot" aria-label="Zone brainrot interactive"></div>
<div id="brainrot"></div>
<style>
#brainrot{position:fixed;inset:0;z-index:0;overflow:hidden;pointer-events:none;opacity:.6}
.md-main{position:relative;z-index:1}
#brainrot .b{position:absolute;left:0;top:0;line-height:1;will-change:transform}
#brainrot .pop{position:absolute;font-weight:700;white-space:nowrap;animation:brpop .9s forwards}
#brainrot .pt{position:absolute;font-size:1.5rem;line-height:1;will-change:transform}
#brainrot .ring{position:absolute;width:30px;height:30px;margin:-15px 0 0 -15px;border:4px solid #ffd54a;border-radius:50%}
#brainrot-score{position:fixed;bottom:12px;right:16px;z-index:5;font-weight:700;pointer-events:none;padding:2px 10px;border-radius:12px;background:var(--md-code-bg-color)}
@keyframes brpop{to{transform:translateY(-50px) scale(1.3);opacity:0}}
</style>
<script>
(function(){
const zone=document.getElementById('brainrot');
document.body.appendChild(zone);
const emojis=['🍌','🦈','🪵','☕','🐊','🩰','🧠','🍌','🐘','🦍','🐸','🍕','👽','💀','🥶','🍌'];
const sparks=['✨','💥','🔥','⭐','💫'];
const words=['Tralalero Tralala !','Tung Tung Sahur !','Bombardiro !','Brr brr Patapim !','Ballerina Cappuccina !','Skibidi !','Sigma !','BOOM !','Ohio !','Rizz !'];
const MAX=60;
let items=[], score=0;
const sc=document.createElement('div'); sc.id='brainrot-score'; document.body.appendChild(sc);
function rnd(a,b){return a+Math.random()*(b-a)}
function pick(t){return t[Math.floor(Math.random()*t.length)]}
function showScore(){sc.textContent='💥 '+score+' · '+items.length+' brainrots'}
function boom(x,y){
  for(let i=0;i<16;i++){
    const p=document.createElement('span');
    p.className='pt'; p.textContent=pick(sparks);
    p.style.left=x+'px'; p.style.top=y+'px';
    zone.appendChild(p);
    const a=rnd(0,6.283), d=rnd(60,180);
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
  zone.animate([{transform:'translate(0,0)'},{transform:'translate(-5px,3px)'},{transform:'translate(5px,-3px)'},{transform:'translate(-3px,-2px)'},{transform:'translate(0,0)'}],{duration:220});
  const w=document.createElement('span');
  w.className='pop'; w.textContent=pick(words);
  w.style.left=Math.max(4,Math.min(x-40,window.innerWidth-170))+'px'; w.style.top=Math.max(30,y-30)+'px';
  zone.appendChild(w); setTimeout(function(){w.remove()},900);
}
function kill(it){
  it.el.remove();
  const i=items.indexOf(it);
  if(i>-1) items.splice(i,1);
}
function spawn(x,y,burst){
  if(items.length>=MAX) kill(items[0]);
  const s=rnd(32,64);
  const el=document.createElement('span');
  el.className='b'; el.textContent=pick(emojis); el.style.fontSize=s+'px';
  zone.appendChild(el);
  const it={el:el,s:s,x:x-s/2,y:y-s/2,vx:rnd(-3,3),vy:rnd(-2,2),r:0,vr:rnd(-6,6)};
  if(burst){it.vx=rnd(-16,16); it.vy=rnd(-18,-4); it.vr=rnd(-30,30);}
  items.push(it);
  showScore();
}
function explode(it){
  const cx=it.x+it.s/2, cy=it.y+it.s/2;
  kill(it); score++;
  boom(cx,cy);
  const n=2+Math.floor(Math.random()*3);
  for(let k=0;k<n;k++) spawn(cx,cy,true);
  showScore();
}
document.addEventListener('pointerdown',function(ev){
  if(!document.body.contains(zone)) return;
  if(ev.target.closest&&ev.target.closest('a,button,input,textarea,select,label,summary,[role=button]')) return;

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