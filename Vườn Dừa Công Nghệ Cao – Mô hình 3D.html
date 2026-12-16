<!DOCTYPE html><html lang="vi"><head><meta charset="utf-8"><title>Vườn Dừa Công Nghệ Cao – Mô hình 3D</title>
<meta name="claude:search" content="Mô hình 3D xoay được của vườn dừa ứng dụng công nghệ cao: tưới nhỏ giọt, bồn chứa và bơm, pin mặt trời, cảm biến độ ẩm đất, trạm thời tiết, bộ điều khiển IoT. Bấm thiết bị để phóng to, xem thông tin, vai trò và cảnh cắt hoạt động.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--pn:#f4fbf2;--tx:#163a2c;--ac:#1f8a4c;--bt:#e3f2e0;color-scheme:light dark}
@media (prefers-color-scheme:dark){:root{--pn:#12261f;--tx:#e6f4ea;--ac:#3fbf74;--bt:#1f3a2f}}
html,body{margin:0;height:100%;overflow:hidden;font-family:system-ui,-apple-system,sans-serif;background:linear-gradient(#8fd3f4,#e6f3dc)}
#g{position:fixed;inset:0;width:100%;height:100%;touch-action:none}
#top{position:fixed;left:12px;top:calc(env(safe-area-inset-top,0px) + 10px);background:rgba(0,0,0,.4);color:#fff;padding:8px 12px;border-radius:12px;font-size:14px;line-height:1.3}
#top small{opacity:.8;display:block;font-size:11px}
.lb{position:fixed;left:0;top:0;transform:translate(-50%,-100%);background:rgba(255,255,255,.94);border:0;border-radius:999px;padding:4px 9px;font-size:12px;font-weight:600;color:#163a2c;white-space:nowrap;box-shadow:0 2px 8px rgba(0,0,0,.3);cursor:pointer}
.lb.on{background:#ffd54a}
button{font:inherit;border:0;border-radius:10px;padding:9px 13px;background:var(--bt);color:var(--tx);cursor:pointer}
button.on,.yes{background:var(--ac);color:#fff}
#chips{position:fixed;left:0;right:0;bottom:env(safe-area-inset-bottom,0px);display:flex;gap:6px;overflow-x:auto;padding:8px 10px}
.chip{flex:none;font-size:13px;box-shadow:0 2px 8px rgba(0,0,0,.2)}
#card{position:fixed;left:10px;right:10px;bottom:calc(env(safe-area-inset-bottom,0px) + 58px);background:var(--pn);color:var(--tx);border-radius:16px;padding:12px 14px;max-height:42vh;overflow:auto;display:none;box-shadow:0 6px 24px rgba(0,0,0,.35);font-size:14px;line-height:1.45}
#card h3{margin:0 0 6px;font-size:17px}#card p{margin:4px 0}#card .r{display:flex;gap:8px;margin-top:8px}
.bar{position:fixed;left:0;right:0;height:0;background:#000;transition:height .5s;pointer-events:none}
body.cine .bar{height:8%}
#cap{position:fixed;left:12px;right:12px;bottom:calc(env(safe-area-inset-bottom,0px) + 10%);background:rgba(0,0,0,.6);color:#fff;border-radius:12px;padding:10px 14px;font-size:14px;line-height:1.45;display:none}
#cap b{display:block;color:#ffd54a}#ro{margin-top:4px;color:#7df0b0;font-weight:600;font-size:13px}
#cc{position:fixed;right:12px;top:calc(env(safe-area-inset-top,0px) + 10px);display:none;gap:6px}#cc button,#snd{background:rgba(0,0,0,.55);color:#fff;padding:8px 11px}#snd{position:fixed;right:12px;top:calc(env(safe-area-inset-top,0px) + 10px)}
body.cine #cap{display:block}body.cine #cc{display:flex}body.cine #snd{display:none}
body.cine #chips,body.cine #card,body.cine .lb,body.cine #top{display:none!important}
</style></head><body>
<canvas id="g"></canvas><div id="top">🥥 Vườn dừa công nghệ cao<small>Kéo để xoay · chụm/lăn để zoom · bấm thiết bị</small></div>
<div id="lbs"></div><div id="card"></div><div id="chips"></div>
<div class="bar" style="top:0"></div><div class="bar" style="bottom:0"></div>
<div id="cap"><b id="ct"></b><span id="cx"></span><div id="ro"></div></div><div id="cc"><button id="zo">➖</button><button id="zi">➕</button><button id="au">🎥 Tự động</button><button id="pa">⏸</button><button id="stop">✕ Dừng</button></div><button id="snd">🔊</button>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,$=i=>document.getElementById(i),V=(x,y,z)=>new T.Vector3(x,y,z);
let sd=3;const rnd=()=>(sd=sd*16807%2147483647)/2147483647;
const rd=new T.WebGLRenderer({canvas:$('g'),antialias:true,alpha:true});rd.setPixelRatio(Math.min(devicePixelRatio,2));rd.shadowMap.enabled=true;rd.shadowMap.type=T.PCFSoftShadowMap;rd.toneMapping=T.ACESFilmicToneMapping;rd.toneMappingExposure=1.1;
const sc=new T.Scene(),cam=new T.PerspectiveCamera(40,1,.5,500);
sc.add(new T.HemisphereLight(0xcfe8ff,0x7a9a3a,.75));const sun=new T.DirectionalLight(0xffe2a8,1.8);sun.position.set(-35,55,30);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);Object.assign(sun.shadow.camera,{left:-42,right:42,top:42,bottom:-42,far:160});sun.shadow.bias=-.0004;sun.shadow.normalBias=.04;sun.shadow.radius=4;sc.add(sun);
const M=(c,o)=>new T.MeshLambertMaterial(Object.assign({color:c},o||{}));
function bx(g,w,h,d,c,x,y,z,o){const m=new T.Mesh(new T.BoxGeometry(w,h,d),M(c,o));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;g.add(m);return m}
function cy(g,a,b,h,c,x,y,z,o,s){const m=new T.Mesh(new T.CylinderGeometry(a,b,h,s||16),M(c,o));m.position.set(x,y,z);m.castShadow=true;g.add(m);return m}
function sp(g,r,c,x,y,z,basic){const m=new T.Mesh(new T.SphereGeometry(r,12,10),basic?new T.MeshBasicMaterial({color:c}):M(c));m.position.set(x,y,z);g.add(m);return m}
// nền vườn
const gc=document.createElement('canvas');gc.width=gc.height=128;let cx=gc.getContext('2d');cx.fillStyle='#58a23e';cx.fillRect(0,0,128,128);for(let i=0;i<800;i++){cx.fillStyle=`hsl(${85+rnd()*30},${45+rnd()*25}%,${30+rnd()*22}%)`;cx.fillRect(rnd()*128,rnd()*128,2,3)}
const gt=new T.CanvasTexture(gc);gt.wrapS=gt.wrapT=T.RepeatWrapping;gt.repeat.set(9,9);
const base=new T.Mesh(new T.BoxGeometry(56,2,56),M(0x6b4a2f));base.position.y=-1;base.receiveShadow=true;sc.add(base);
const gtop=new T.Mesh(new T.PlaneGeometry(54,54),new T.MeshLambertMaterial({map:gt}));gtop.rotation.x=-Math.PI/2;gtop.position.y=.01;gtop.receiveShadow=true;sc.add(gtop);
const pd=new T.Mesh(new T.CircleGeometry(48,40),new T.MeshBasicMaterial({color:0x000000,transparent:true,opacity:.18}));pd.rotation.x=-Math.PI/2;pd.position.y=-2.05;sc.add(pd);
const fp=new T.InstancedMesh(new T.BoxGeometry(.2,1.2,.2),M(0xa87b4f),104),dm=new T.Object3D();let fi=0;for(let i=-13;i<13;i++){const q=i*2+1;[[q,-26.5],[q,26.5],[-26.5,q],[26.5,q]].forEach(([x,z])=>{dm.position.set(x,.6,z);dm.updateMatrix();fp.setMatrixAt(fi++,dm.matrix)})}sc.add(fp);
for(const y of[.4,.9]){const g=new T.Group();bx(g,53,.08,.08,0xa87b4f,0,y,-26.5);bx(g,53,.08,.08,0xa87b4f,0,y,26.5);bx(g,.08,.08,53,0xa87b4f,-26.5,y,0);bx(g,.08,.08,53,0xa87b4f,26.5,y,0);sc.add(g)}
// cây dừa
const FG={};function frondGeo(L){if(FG[L])return FG[L];const N=30,v=[],c=[],P=t=>V(L*t,L*(.3*t-.42*t*t),0);for(let i=0;i<N;i++){const t=i/N,A=P(t),B=P(t+1/N),Ls=L*.3*Math.sin(Math.PI*(.1+.9*t));for(const s of[-1,1]){const k=A.clone().add(V(Ls*.4,-Ls*.5,s*Ls*.85));v.push(A.x,A.y,A.z,B.x,B.y,B.z,k.x,k.y,k.z);for(let j=0;j<3;j++)c.push(.16,j==2?.42:.6,.12)}}const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(v,3));g.setAttribute('color',new T.Float32BufferAttribute(c,3));g.computeVertexNormals();return FG[L]=g}
const NG=new T.SphereGeometry(1,10,8),trees=[];
function mkTree(x,z){const g=new T.Group(),tm=M(0x8b7355),ml=new T.MeshLambertMaterial({vertexColors:true,side:T.DoubleSide}),pts=[];for(let i=0;i<=8;i++){const t=i/8;pts.push(V(.7*t*t,7*t,0))}
for(let i=0;i<8;i++){const a=pts[i],b=pts[i+1],d=b.clone().sub(a),s=new T.Mesh(new T.CylinderGeometry(.26-.08*(i+1)/8,.28-.08*i/8+(i==0?.1:0),d.length(),8),tm);s.position.copy(a).add(b).multiplyScalar(.5);s.quaternion.setFromUnitVectors(V(0,1,0),d.normalize());s.castShadow=true;g.add(s)}
const cr=new T.Group();cr.position.copy(pts[8]);g.add(cr);for(let k=0;k<11;k++){const f=new T.Mesh(frondGeo(3.4),ml);f.rotation.order='YZX';f.rotation.y=k/11*6.283+rnd()*.3;f.userData.z0=f.rotation.z=(k%3?.45:.05)+rnd()*.25-.1;f.userData.ph=rnd()*6;f.castShadow=true;cr.add(f)}
const nm=M(0x9cbf3c);for(let k=0;k<5;k++){const a=k*1.3,n=new T.Mesh(NG,nm);n.scale.set(.3,.38,.3);n.position.set(Math.cos(a)*.5,-.5-rnd()*.2,Math.sin(a)*.5);cr.add(n)}
g.position.set(x,0,z);g.rotation.y=rnd()*6;g.userData={cr,ph:rnd()*6};sc.add(g);trees.push(g)}
const ROWS=[-17,-10,-3,4,11],TP=[];ROWS.forEach(z=>[-9,9].forEach(x=>{TP.push([x,z]);mkTree(x,z)}));
// nhóm thiết bị
const dg=[0,1,2,3,4,5].map(()=>{const g=new T.Group();sc.add(g);return g}),flows=[],wet=[];
function poly(pts){const cp=new T.CurvePath();for(let i=0;i<pts.length-1;i++)cp.add(new T.LineCurve3(pts[i],pts[i+1]));return cp}
function tube(g,curve,r,col,seg){const m=new T.Mesh(new T.TubeGeometry(curve,seg||60,r,8),M(col));m.castShadow=true;g.add(m);return m}
const FS=new T.SphereGeometry(.16,8,6);
function addFlow(c,tag,col,n,sp2){const mt=new T.MeshBasicMaterial({color:col}),ms=[];for(let i=0;i<n;i++){const m=new T.Mesh(FS,mt);m.visible=false;sc.add(m);ms.push(m)}flows.push({c,tag,ms,n,sp:sp2,u:0})}
// 0 tưới nhỏ giọt
{const g=dg[0],main=poly([V(-18,.5,16.5),V(-16,.5,15),V(-14.5,.45,14.5),V(0,.45,14.5),V(0,.45,-19.5)]);tube(g,main,.15,0x2a2f36,80);addFlow(main,'pipe',0x4de1ff,14,.18);
ROWS.forEach(z=>[-1,1].forEach(s=>{const br=poly([V(0,.3,z),V(s*7.9,.3,z)]);tube(g,br,.07,0x3a4048,20);addFlow(br,'pipe',0x4de1ff,3,.3);sp(g,.2,0x2a2f36,0,.35,z)}));
TP.forEach(([x,z])=>{const r=new T.Mesh(new T.TorusGeometry(1.1,.05,6,24),M(0x111418));r.rotation.x=Math.PI/2;r.position.set(x,.25,z);g.add(r);for(let k=0;k<4;k++){const a=k*1.57+.8;cy(g,.07,.07,.22,0x111418,x+Math.cos(a)*1.1,.3,z+Math.sin(a)*1.1)}
const w=new T.Mesh(new T.CircleGeometry(1.7,24),new T.MeshBasicMaterial({color:0x3a2412,transparent:true,opacity:0,depthWrite:false}));w.rotation.x=-Math.PI/2;w.position.set(x,.04,z);sc.add(w);wet.push(w)})}
const dr=new Float32Array(TP.length*3),drG=new T.BufferGeometry();drG.setAttribute('position',new T.BufferAttribute(dr,3));const drops=new T.Points(drG,new T.PointsMaterial({color:0x7fdcff,size:.35}));drops.visible=false;drops.frustumCulled=false;sc.add(drops);
// 1 bồn + bơm
const lvM=M(0x3aa8e8,{transparent:true,opacity:.85}),wat=new T.Mesh(new T.CylinderGeometry(1.85,1.85,3.4,20),lvM),pump=new T.Group();
{const g=dg[1];g.position.set(-19.5,0,17.5);cy(g,2.2,2.2,.3,0xcfd8dc,0,.15,0);cy(g,2,2,3.6,0xbfe3f5,0,2.1,0,{transparent:true,opacity:.35});wat.position.y=2;g.add(wat);cy(g,2.1,2.1,.25,0x90a4ae,0,4,0);cy(g,.4,.4,.3,0x607d8b,0,4.2,0);bx(g,.3,3,.1,0xffffff,2.05,2,0);
pump.position.set(4,0,-2.5);g.add(pump);bx(pump,1.5,.9,1.1,0x2e9e5b,0,.55,0);cy(pump,.38,.38,1.2,0x37474f,.2,1.1,0).rotation.z=Math.PI/2;bx(pump,.3,.3,.3,0xffd54a,-.5,1.3,0)}
// 2 pin mặt trời
const SC=document.createElement('canvas');SC.width=SC.height=128;cx=SC.getContext('2d');cx.fillStyle='#14357a';cx.fillRect(0,0,128,128);cx.strokeStyle='#8fb4ff';cx.lineWidth=2;for(let i=0;i<=128;i+=32){cx.beginPath();cx.moveTo(i,0);cx.lineTo(i,128);cx.moveTo(0,i);cx.lineTo(128,i);cx.stroke()}
const led1=new T.MeshBasicMaterial({color:0x22ff66});
{const g=dg[2];g.position.set(-19.5,0,-19.5);for(let k=0;k<3;k++){const p=new T.Group();p.position.set(k*4.1-4.1,2.4,0);p.rotation.x=-.6;const m=new T.Mesh(new T.BoxGeometry(3.8,.15,2.6),new T.MeshLambertMaterial({map:new T.CanvasTexture(SC)}));m.castShadow=true;p.add(m);g.add(p);bx(g,.15,2.2,.15,0x90a4ae,k*4.1-4.1,1.1,-.6)}
bx(g,1.2,1.3,.8,0xeceff1,6,.65,0);const l=new T.Mesh(new T.SphereGeometry(.2,10,8),led1);l.position.set(6,1.5,.45);g.add(l)}
// 3 cảm biến độ ẩm đất
const sled=new T.MeshBasicMaterial({color:0xffb300}),SEN=[[-12,-10],[12,4]];
{const g=dg[3];SEN.forEach(([x,z])=>{bx(g,.18,1.8,.06,0xd7dbdf,x,.6,z);bx(g,.8,.5,.45,0x1d2330,x,1.7,z);const l=new T.Mesh(new T.SphereGeometry(.1,8,6),sled);l.position.set(x,1.7,z+.25);g.add(l);bx(g,.06,.9,.04,0xc8803a,x-.15,-.1,z);bx(g,.06,.9,.04,0xc8803a,x+.15,-.1,z)})}
// 4 trạm thời tiết
const an=new T.Group(),vn=new T.Group();
{const g=dg[4];g.position.set(19.5,0,-19.5);cy(g,.12,.16,7.5,0xcfd2d6,0,3.75,0);bx(g,.9,1.1,.9,0xf5f5f5,0,5.2,0);const cp=new T.Mesh(new T.ConeGeometry(1.1,.6,12),M(0xd9534f));cp.position.y=6.1;cp.castShadow=true;g.add(cp);
an.position.y=7.8;g.add(an);sp(an,.2,0x333333,0,0,0);for(let k=0;k<3;k++){const a=new T.Group();a.rotation.y=k*2.094;bx(a,1.5,.08,.08,0x333333,.75,0,0);const c=new T.Mesh(new T.SphereGeometry(.28,10,8,0,6.283,0,1.6),M(0xffffff,{side:T.DoubleSide}));c.position.set(1.5,0,0);c.rotation.z=1.57;a.add(c);an.add(a)}
vn.position.y=6.9;g.add(vn);bx(vn,1.6,.4,.05,0x2a7fc4,.4,0,0);const ar=new T.Mesh(new T.ConeGeometry(.3,.5,6),M(0x2a7fc4));ar.rotation.z=1.57;ar.position.set(-.6,0,0);vn.add(ar)}
// 5 bộ điều khiển
const sk=document.createElement('canvas');sk.width=256;sk.height=128;const sx=sk.getContext('2d'),sT=new T.CanvasTexture(sk);let sKey='';
function screen(k){if(k===sKey)return;sKey=k;sx.fillStyle='#0b1a24';sx.fillRect(0,0,256,128);sx.fillStyle='#4de1ff';sx.font='bold 18px sans-serif';sx.fillText('BỘ ĐIỀU KHIỂN IoT',12,26);sx.font='15px sans-serif';const L=k=='on'?['Độ ẩm đất: 27% (thấp)','Nhiệt độ: 32°C','Bơm: BẬT ●','Tưới: 10/10 gốc']:['Độ ẩm đất: 41%','Nhiệt độ: 31°C','Bơm: TẮT','Chế độ: tự động'];L.forEach((s,i)=>{sx.fillStyle=k=='on'&&i==2?'#6dff8a':'#d8f3ff';sx.fillText(s,12,54+i*22)});sT.needsUpdate=true}
screen('off');
{const g=dg[5];g.position.set(19.5,0,16.5);bx(g,4.2,.2,2.8,0xb0bec5,0,.1,0);bx(g,3.2,2.4,1.8,0xe9eef2,0,1.4,0);bx(g,3.5,.15,2.1,0x607d8b,0,2.65,0);const s=new T.Mesh(new T.PlaneGeometry(2.6,1.3),new T.MeshBasicMaterial({map:sT}));s.position.set(0,1.6,.91);g.add(s);for(let k=0;k<3;k++)sp(g,.1,[0x22ff66,0xffb300,0x4de1ff][k],-.9+k*.5,.65,.92,true);cy(g,.06,.06,1.6,0x37474f,1.2,3.4,0);sp(g,.15,0xd9534f,1.2,4.25,0)}
dg.forEach((g,i)=>g.traverse(o=>{if(o.isMesh)o.userData.dev=i}));
// dây tín hiệu
const WS=[[[V(-14,.13,-19.5),V(-22,.13,-8),V(-22,.13,22),V(10,.13,22),V(17.8,.13,17)],'wsolar',0xffd54a],[[V(19.5,.13,-17),V(22,.13,0),V(21,.13,14),V(19,.13,15.2)],'wwx',0xb388ff],[[V(-12,.13,-9),V(-12.8,.13,10),V(-12,.13,20.4),V(8,.13,20.4),V(17.5,.13,16)],'wsoil',0xff7043],[[V(12,.13,5),V(14,.13,9),V(17,.13,15.5)],'wsoil',0xff7043],[[V(17.8,.13,16),V(9,.13,20.9),V(-12,.13,20.9),V(-14.8,.13,15.6)],'wpump',0x4de1ff]];
WS.forEach(([p,t,c])=>{const cv=new T.CatmullRomCurve3(p,false,'centripetal');tube(dg[5],cv,.07,c,90);addFlow(cv,t,c,8,.22)});
// hiệu ứng: tia nắng, vòng tín hiệu, gió
const beams=[];[-4.1,0,4.1].forEach(dx=>{const a=V(-30,45,-6),b=V(-19.5+dx,2.8,-19),d=b.clone().sub(a),m=new T.Mesh(new T.CylinderGeometry(.18,.18,d.length(),6),new T.MeshBasicMaterial({color:0xffe27a,transparent:true,opacity:.3,blending:T.AdditiveBlending,depthWrite:false}));m.position.copy(a).add(b).multiplyScalar(.5);m.quaternion.setFromUnitVectors(V(0,1,0),d.normalize());m.visible=false;sc.add(m);beams.push(m)});
const rings=[];SEN.forEach(([x,z])=>{for(let k=0;k<3;k++){const r=new T.Mesh(new T.RingGeometry(.9,1,24),new T.MeshBasicMaterial({color:0x7df0b0,transparent:true,opacity:0,side:T.DoubleSide,depthWrite:false}));r.rotation.x=-Math.PI/2;r.position.set(x,1.9,z);r.visible=false;sc.add(r);rings.push([r,k/3])}});
const WN=50,wp=new Float32Array(WN*6),wb=[];for(let i=0;i<WN;i++)wb.push([rnd()*16-8,rnd()*8+2,rnd()*16-8]);const wg=new T.BufferGeometry();wg.setAttribute('position',new T.BufferAttribute(wp,3));const wl=new T.LineSegments(wg,new T.LineBasicMaterial({color:0xffffff,transparent:true,opacity:.7}));wl.visible=false;wl.frustumCulled=false;sc.add(wl);
const hl=new T.Mesh(new T.RingGeometry(1,1.12,40),new T.MeshBasicMaterial({color:0xffd54a,transparent:true,opacity:.9,side:T.DoubleSide,depthWrite:false}));hl.rotation.x=-Math.PI/2;hl.visible=false;sc.add(hl);
// ---- ánh nắng, bóng râm, gió, âm thanh
let W=1;const dlp=[],SH=[[0,.3,1.05],[.9,.5,.8],[1.9,.95,.7],[3.1,.25,.9],[4.3,.12,.6],[5.4,.65,1.15],[6.1,.35,.75]];
function zoom(f){if(cs)cs.zm=Math.max(.3,Math.min(3,cs.zm*f));else gl.r=Math.max(6,Math.min(110,gl.r*f))}
const SG=document.createElement('canvas');SG.width=SG.height=64;cx=SG.getContext('2d');let gr=cx.createRadialGradient(32,32,0,32,32,32);gr.addColorStop(0,'rgba(0,0,0,.6)');gr.addColorStop(1,'rgba(0,0,0,0)');cx.fillStyle=gr;cx.fillRect(0,0,64,64);const shT=new T.CanvasTexture(SG);
const shm=(o)=>new T.MeshBasicMaterial({map:shT,transparent:true,opacity:o,depthWrite:false}),sb=[];
TP.forEach(([x,z])=>{const m=new T.Mesh(new T.CircleGeometry(2.4,24),shm(.55));m.rotation.x=-Math.PI/2;m.position.set(x,.05,z);sc.add(m);const c=new T.Mesh(new T.CircleGeometry(4,24),shm(.3));c.rotation.x=-Math.PI/2;c.rotation.z=.6;c.scale.set(1.5,1,1);c.position.set(x+3.5,.045,z-3);sc.add(c);sb.push([c,x+3.5])});
const cs2=[];for(let i=0;i<4;i++){const m=new T.Mesh(new T.CircleGeometry(12,24),shm(.2));m.rotation.x=-Math.PI/2;m.scale.set(1.6,1,1);m.position.set(-40+i*25,.07,rnd()*40-20);sc.add(m);cs2.push(m)}
const gg=document.createElement('canvas');gg.width=gg.height=128;cx=gg.getContext('2d');gr=cx.createRadialGradient(64,64,0,64,64,64);gr.addColorStop(0,'rgba(255,250,220,1)');gr.addColorStop(.2,'rgba(255,225,140,.6)');gr.addColorStop(1,'rgba(255,200,80,0)');cx.fillStyle=gr;cx.fillRect(0,0,128,128);
const glow=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(gg),blending:T.AdditiveBlending,depthWrite:false,fog:false}));glow.scale.set(90,90,1);sc.add(glow);
const rc=document.createElement('canvas');rc.width=16;rc.height=128;cx=rc.getContext('2d');const rg=cx.createLinearGradient(0,0,0,128);rg.addColorStop(0,'rgba(255,230,160,0)');rg.addColorStop(.3,'rgba(255,230,160,.6)');rg.addColorStop(1,'rgba(255,230,160,0)');cx.fillStyle=rg;cx.fillRect(0,0,16,128);
const rt=new T.CanvasTexture(rc),sdir=sun.position.clone().normalize().negate(),rays=[],rayG=new T.Group();sc.add(rayG);
for(let i=0;i<8;i++){const g=new T.Group(),w=3+rnd()*4,mt=new T.MeshBasicMaterial({map:rt,transparent:true,blending:T.AdditiveBlending,depthWrite:false,side:T.DoubleSide,opacity:.15}),a=new T.Mesh(new T.PlaneGeometry(w,60),mt),b=new T.Mesh(new T.PlaneGeometry(w,60),mt);b.rotation.y=Math.PI/2;g.add(a,b);g.quaternion.setFromUnitVectors(V(0,1,0),sdir);g.position.set(rnd()*40-20,0,rnd()*40-20).addScaledVector(sdir,-26);rayG.add(g);rays.push(mt)}
function sunStep(dt){const sa=.18*Math.sin(t*.04),c=Math.cos(sa),s=Math.sin(sa);sun.position.set(-35*c-30*s,55+3*Math.sin(t*.05),-35*s+30*c);sun.intensity=1.75+.12*Math.sin(t*.7)+.08*Math.sin(t*1.9);glow.position.copy(sun.position).multiplyScalar(2.6);rayG.rotation.y=sa;rays.forEach((m,i)=>m.opacity=.12+.07*Math.sin(t*.6+i*1.7)+(W-.7)*.02);cs2.forEach(m=>{m.position.x+=dt*1.4;if(m.position.x>52)m.position.x=-52});sb.forEach(([c,x0],i)=>{c.position.x=x0+Math.sin(t*(1+W*.5)+i)*.2*W;c.material.opacity=.3+.05*Math.sin(t*2+i)})}
const WN2=140,wq=new Float32Array(WN2*6),wd=[];for(let i=0;i<WN2;i++)wd.push([rnd()*70-35,.8+rnd()*10,rnd()*50-25,rnd()*6]);const wqG=new T.BufferGeometry();wqG.setAttribute('position',new T.BufferAttribute(wq,3));const wqM=new T.LineBasicMaterial({color:0xffffff,transparent:true,opacity:.3}),wqL=new T.LineSegments(wqG,wqM);wqL.frustumCulled=false;sc.add(wqL);
const PN=80,pq=new Float32Array(PN*3),pb=[];for(let i=0;i<PN;i++)pb.push([rnd()*70-35,1+rnd()*8,rnd()*50-25,rnd()*6]);const pqG=new T.BufferGeometry();pqG.setAttribute('position',new T.BufferAttribute(pq,3));const pqP=new T.Points(pqG,new T.PointsMaterial({color:0xffc2d4,size:.32}));pqP.frustumCulled=false;sc.add(pqP);
function windFx(dt){for(let i=0;i<WN2;i++){const b=wd[i];b[0]+=dt*(5+9*W);if(b[0]>36)b[0]-=72;const y=b[1]+Math.sin(t*2+b[3])*.3,L=1.5+W*2.2;wq.set([b[0],y,b[2],b[0]-L,y,b[2]],i*6)}wqG.attributes.position.needsUpdate=true;wqM.opacity=Math.min(.5,.1+.2*W);
for(let i=0;i<PN;i++){const b=pb[i];b[0]+=dt*(2+4*W);b[2]+=Math.sin(t*.7+b[3])*dt*1.5;if(b[0]>36)b[0]-=72;pq.set([b[0],b[1]+Math.sin(t*1.5+b[3])*.6,b[2]],i*3)}pqG.attributes.position.needsUpdate=true}
let AC,AM={};
function audioInit(){if(AC)return;try{AC=new(window.AudioContext||webkitAudioContext)()}catch(e){return}
const L=AC.sampleRate*4,wb=AC.createBuffer(1,L,AC.sampleRate),bb=AC.createBuffer(1,L,AC.sampleRate),w=wb.getChannelData(0),b=bb.getChannelData(0);let l=0;for(let i=0;i<L;i++){w[i]=Math.random()*2-1;l=l*.98+w[i]*.2;b[i]=l*3}
const mg=AC.createGain(),cp=AC.createDynamicsCompressor();mg.gain.value=.9;mg.connect(cp);cp.connect(AC.destination);AM.mg=mg;
const ns=(buf,ty,f,q)=>{const s=AC.createBufferSource();s.buffer=buf;s.loop=true;const fl=AC.createBiquadFilter();fl.type=ty;fl.frequency.value=f;fl.Q.value=q;const g=AC.createGain();g.gain.value=0;s.connect(fl);fl.connect(g);g.connect(mg);s.start();return{g,f:fl}};
AM.w1=ns(bb,'bandpass',500,.6);AM.w2=ns(wb,'highpass',2500,.4);AM.cic=ns(wb,'bandpass',5600,12);AM.wat=ns(wb,'bandpass',1800,1.2);AM.wx=ns(wb,'bandpass',900,.5);
const osc=(ty,f)=>{const o=AC.createOscillator();o.type=ty;o.frequency.value=f;const g=AC.createGain();g.gain.value=0;o.connect(g);g.connect(mg);o.start();return{o,g}};
AM.pump=osc('sawtooth',50);AM.pump2=osc('square',100);AM.sol=osc('sine',196);AM.sol2=osc('triangle',294);chirp()}
function chirp(){if(!AC)return;const n=AC.currentTime,pan=AC.createStereoPanner?AC.createStereoPanner():null,k=2+(Math.random()*3|0),f0=2600+Math.random()*1500;for(let i=0;i<k;i++){const o=AC.createOscillator(),g=AC.createGain(),t0=n+i*.13;o.frequency.setValueAtTime(f0,t0);o.frequency.exponentialRampToValueAtTime(f0*(1.2+Math.random()*.4),t0+.09);g.gain.setValueAtTime(0,t0);g.gain.linearRampToValueAtTime(.03,t0+.02);g.gain.exponentialRampToValueAtTime(.0001,t0+.1);o.connect(g);if(pan){pan.pan.value=Math.random()*2-1;g.connect(pan);pan.connect(AM.mg)}else g.connect(AM.mg);o.start(t0);o.stop(t0+.12)}setTimeout(chirp,2500+Math.random()*5000)}
function bp(f,d,v,ty){if(!AC)return;const n=AC.currentTime,o=AC.createOscillator(),g=AC.createGain();o.type=ty||'sine';o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(f*1.5,n+d);g.gain.setValueAtTime(0,n);g.gain.linearRampToValueAtTime(v,n+.01);g.gain.exponentialRampToValueAtTime(.0001,n+d);o.connect(g);g.connect(AM.mg);o.start(n);o.stop(n+d+.02)}
function plip(){bp(900+Math.random()*700,.05,.025)}
function audioStep(has){if(!AC||!AM.w1)return;const n=AC.currentTime,s=(p,v,c)=>p.setTargetAtTime(v,n,c||.3),Wc=Math.min(W,3);s(AM.w1.g.gain,.03+.06*Wc);s(AM.w1.f.frequency,350+260*Wc);s(AM.w2.g.gain,.003+.012*Wc*Wc);s(AM.cic.g.gain,.006+.005*Math.sin(t*.3));s(AM.wat.g.gain,has('drops')?.05:has('pipe')?.03:0);s(AM.wx.g.gain,has('wx')?.08*Wc:0);
const pm=has('pumpfx')||has('ctrl');s(AM.pump.g.gain,pm?.05:0,.5);s(AM.pump2.g.gain,pm?.015:0,.5);s(AM.pump.o.frequency,pm?56:40,.8);s(AM.sol.g.gain,has('sun')?.02:0,.5);s(AM.sol2.g.gain,has('sun')?.012:0,.5);s(AM.sol.o.frequency,196+20*Math.sin(t*.8),.3)}
document.addEventListener('pointerdown',()=>{audioInit();if(AC&&AC.state=='suspended')AC.resume()});
$('snd').onclick=()=>{audioInit();if(!AM.mg)return;const on=AM.mg.gain.value>.01;AM.mg.gain.setTargetAtTime(on?0:.9,AC.currentTime,.1);$('snd').textContent=on?'🔇':'🔊'};
$('zi').onclick=()=>zoom(.8);$('zo').onclick=()=>zoom(1.25);$('au').onclick=()=>{if(!cs)return;cs.auto=!cs.auto;$('au').textContent=cs.auto?'🎥 Tự động':'🎥 Giữ góc'};$('pa').onclick=()=>{if(!cs)return;cs.paused=!cs.paused;$('pa').textContent=cs.paused?'▶':'⏸'};
// dữ liệu thiết bị
const D=[
{ic:'💧',n:'Tưới nhỏ giọt',f:[0,1,0],d:30,az:.3,el:.8,lab:[0,2.6,-1],info:'Đường ống chính chạy dọc giữa vườn, từ ống chính rẽ ra các ống nhánh nhỏ dẫn tới gốc cả 10 cây dừa. Mỗi gốc có một vòng ống với các đầu nhỏ giọt.',role:'Đưa nước đúng vùng rễ của từng cây, hạn chế bốc hơi và lãng phí so với tưới tràn, đồng thời giúp cỏ dại ít phát triển.',fx:['pipe','drops'],cs:['Nước theo ống chính chạy dọc giữa vườn…','…rồi rẽ vào các ống nhánh dẫn tới gốc từng cây dừa.','Mỗi gốc có vòng ống nhỏ giọt: nước thấm đúng vùng rễ, ít hao phí.'],ro:t=>`💧 Lưu lượng: ${(1.8+.2*Math.sin(t*2)).toFixed(1)} lít/giờ mỗi gốc (mô phỏng)`},
{ic:'🛢️',n:'Bồn nước & bơm',f:[-18,1.8,16],d:15,az:.6,el:.35,lab:[-19.5,5.4,17.5],info:'Bồn chứa dự trữ nước tưới đặt ở góc trước bên trái. Máy bơm mini đặt cạnh bồn, nối vào đầu đường ống chính.',role:'Dự trữ nước và tạo áp lực đẩy nước vào hệ thống tưới khi bộ điều khiển ra lệnh.',fx:['pipe','pumpfx'],cs:['Bồn chứa dự trữ nước sạch cho cả vườn.','Khi có lệnh, máy bơm hoạt động và đẩy nước vào ống chính.','Mực nước trong bồn giảm dần khi nước chảy ra vườn.'],ro:t=>`🛢 Mực nước bồn: ${Math.round(lvl*100)}% · bơm đang chạy (mô phỏng)`},
{ic:'☀️',n:'Pin mặt trời',f:[-19.5,1.8,-19.5],d:17,az:.2,el:.3,lab:[-19.5,5.2,-19.5],info:'Ba tấm pin quang điện nghiêng về phía nắng, đặt ở góc sau bên trái. Có đèn LED báo nguồn và bộ biến đổi điện nhỏ.',role:'Biến năng lượng mặt trời thành điện để cấp cho máy bơm, cảm biến và bộ điều khiển – nguồn năng lượng tái tạo, sạch.',fx:['sun','wsolar'],cs:['Các tấm pin hấp thụ ánh nắng mặt trời.','Quang điện biến nắng thành điện, đèn LED báo nguồn sáng.','Điện được dẫn tới bộ điều khiển để cấp cho bơm và cảm biến.'],ro:t=>`⚡ Công suất: ${(2.1+.4*Math.sin(t)).toFixed(1)} kW · pin 87% (mô phỏng)`},
{ic:'🌱',n:'Cảm biến độ ẩm đất',f:[-12,1,-10],f2:[12,1,4],d:11,az:.5,el:.35,lab:[-12,3,-10],info:'Hai cảm biến cắm vào đất ở hai cụm cây khác nhau (cụm bên trái phía sau và cụm bên phải). Mỗi cảm biến có hai thanh đầu dò và đèn LED báo.',role:'Đo độ ẩm đất vùng rễ để xác định chính xác khi nào cần tưới, tránh tưới thừa hoặc thiếu.',fx:['soil','wsoil'],cs:['Que cảm biến cắm vào đất, đo độ ẩm vùng rễ.','Số đo được gửi về bộ điều khiển qua dây tín hiệu.','Khi đất khô hơn ngưỡng cài đặt, hệ thống sẽ tưới.'],ro:t=>`🌱 Độ ẩm đất: ${Math.max(27,Math.round(40-t*1.6))}% ${t>6?'→ thấp hơn ngưỡng 30%: cần tưới!':''} (mô phỏng)`},
{ic:'🌤️',n:'Trạm thời tiết',f:[19.5,4,-19.5],d:18,az:.3,el:.25,lab:[19.5,9.2,-19.5],info:'Trụ cao có hộp cảm biến nhiệt độ – độ ẩm không khí, mái che nhỏ, cánh quạt đo tốc độ gió và chong chóng chỉ hướng gió.',role:'Theo dõi nhiệt độ, độ ẩm không khí và gió để biết thời tiết, hoãn tưới khi trời mưa hoặc gió lớn.',fx:['wx','wwx'],cs:['Trạm thời tiết đo nhiệt độ, độ ẩm không khí và gió.','Cánh quạt quay nhanh khi gió mạnh, tán dừa cũng lay mạnh theo.','Dữ liệu giúp quyết định hoãn tưới khi trời mưa hoặc gió lớn.'],ro:t=>`🌡 32 °C · 💦 64% · 🌬 ${Math.round(16+8*Math.sin(t*1.3))} km/h (mô phỏng)`},
{ic:'📟',n:'Bộ điều khiển IoT',f:[19.5,1.5,16.5],d:12,az:.35,el:.25,lab:[19.5,4.8,16.5],info:'Hộp điều khiển có màn hình, đèn báo và ăng-ten, đặt ở góc trước bên phải. Các dây màu nối tới pin mặt trời, cảm biến, trạm thời tiết và máy bơm.',role:'Bộ não của vườn: nhận dữ liệu cảm biến, so với ngưỡng cài đặt rồi tự động bật tắt bơm và hệ thống tưới.',fx:['ctrl','pipe','drops','wsolar','wsoil','wwx','wpump'],cs:['Bộ điều khiển nhận dữ liệu từ cảm biến và trạm thời tiết.','So sánh với ngưỡng cài đặt rồi ra lệnh bật máy bơm.','Nước chảy qua ống tới 10 gốc dừa – vườn được chăm sóc tự động.'],ro:t=>`📟 Độ ẩm 27% < ngưỡng 30% → Bơm: BẬT → Tưới 10 gốc (mô phỏng)`}];
// giao diện
const cv={x:0,y:3,z:0,r:70,az:.5,el:.55},gl={x:0,y:3,z:0,r:62,az:.5,el:.5};let sel=-1,cs=null,fx=[],idle=0,lvl=.85,wind=1;
D.forEach((d,i)=>{const b=document.createElement('button');b.className='lb';b.textContent=d.ic+' '+d.n;b.onclick=()=>select(i);$('lbs').appendChild(b);d.lb=b;const c=document.createElement('button');c.className='chip';c.textContent=d.ic+' '+d.n;c.onclick=()=>select(i);$('chips').appendChild(c);d.ch=c});
function select(i){sel=i;bp(660,.1,.07);setTimeout(()=>bp(990,.12,.05),90);const d=D[i];Object.assign(gl,{x:d.f[0],y:d.f[1],z:d.f[2],r:d.d,az:d.az,el:d.el});hlm=[];dg[i].traverse(o=>{if(o.isMesh&&o.material.emissive&&!hlm.includes(o.material))hlm.push(o.material)});
$('card').style.display='block';$('card').innerHTML=`<h3>${d.ic} ${d.n}</h3><p><b>ℹ️ Thông tin:</b> ${d.info}</p><p><b>🎯 Vai trò:</b> ${d.role}</p><div class="r"><button class="yes" id="b1">🎬 Xem cảnh cắt</button><button id="b2">↩ Toàn cảnh</button></div>`;$('b1').onclick=()=>startCS(i);$('b2').onclick=deselect;
D.forEach((x,j)=>{x.lb.classList.toggle('on',j==i);x.ch.classList.toggle('on',j==i)})}
let hlm=[];
function deselect(){sel=-1;hlm.forEach(m=>m.emissive.setHex(0));hlm=[];hl.visible=false;$('card').style.display='none';Object.assign(gl,{x:0,y:3,z:0,r:62,el:.5});D.forEach(x=>{x.lb.classList.remove('on');x.ch.classList.remove('on')})}
function startCS(i){cs={i,t:0,dur:10,auto:true,paused:false,zm:1,oaz:0,oel:0,si:0};$('au').textContent='🎥 Tự động';$('pa').textContent='⏸';bp(300,.5,.05,'sawtooth');if(i==5)setTimeout(()=>{bp(150,.04,.08,'square');bp(220,.04,.08,'square')},900);fx=D[i].fx;document.body.classList.add('cine');$('ct').textContent=D[i].ic+' '+D[i].n;$('stop').onclick=endCS}
function endCS(){cs=null;fx=[];document.body.classList.remove('cine')}
// điều khiển camera
const ps=new Map();let pd0=0,mv=0,dt0=0;const cvs=$('g');
cvs.addEventListener('pointerdown',e=>{cvs.setPointerCapture(e.pointerId);ps.set(e.pointerId,[e.clientX,e.clientY]);mv=0;dt0=performance.now();idle=0;if(ps.size==2){const a=[...ps.values()];pd0=Math.hypot(a[0][0]-a[1][0],a[0][1]-a[1][1])}});
cvs.addEventListener('pointermove',e=>{const p=ps.get(e.pointerId);if(!p)return;const dx=e.clientX-p[0],dy=e.clientY-p[1];mv+=Math.abs(dx)+Math.abs(dy);p[0]=e.clientX;p[1]=e.clientY;idle=0;if(ps.size==1){if(cs){cs.oaz-=dx*.006;cs.oel=Math.max(-1.2,Math.min(1.2,cs.oel+dy*.005))}else{gl.az-=dx*.006;gl.el=Math.max(.08,Math.min(1.4,gl.el+dy*.005))}}else if(ps.size==2){const a=[...ps.values()],d=Math.hypot(a[0][0]-a[1][0],a[0][1]-a[1][1]);if(pd0)zoom(pd0/d);pd0=d}});
cvs.addEventListener('pointerup',e=>{ps.delete(e.pointerId);if(mv<8&&performance.now()-dt0<500&&!cs)pick(e.clientX,e.clientY)});
cvs.addEventListener('wheel',e=>{e.preventDefault();zoom(1+e.deltaY*.001);idle=0},{passive:false});
const ray=new T.Raycaster(),mp=new T.Vector2();
function pick(x,y){mp.set(x/innerWidth*2-1,-(y/innerHeight)*2+1);ray.setFromCamera(mp,cam);const h=ray.intersectObjects(dg,true).find(o=>o.object.userData.dev!==undefined);if(h)select(h.object.userData.dev)}
function resize(){rd.setSize(innerWidth,innerHeight,false);cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix()}addEventListener('resize',resize);resize();
// vòng lặp
let last=performance.now(),t=0;const tmp=V(0,0,0);
function loop(now){requestAnimationFrame(loop);const dt=Math.min((now-last)/1000,.05);last=now;t+=dt;idle+=dt;const has=s=>fx.includes(s);
if(cs){if(!cs.paused)cs.t+=dt;const d=D[cs.i],u=Math.min(1,cs.t/cs.dur),s=u*u*(3-2*u),f2=d.f2||d.f;const si=cs.auto?(cs.t/1.2|0)%SH.length:cs.si,sh=SH[si];cs.si=si;gl.x=d.f[0]+(f2[0]-d.f[0])*s;gl.y=d.f[1]+(f2[1]-d.f[1])*s;gl.z=d.f[2]+(f2[2]-d.f[2])*s;gl.r=d.d*sh[2]*cs.zm;gl.az=d.az+sh[0]+cs.oaz;gl.el=Math.max(.06,Math.min(1.45,sh[1]+cs.oel));
const li=Math.min(2,cs.t/3|0),tx=d.cs[li];$('cx').textContent=tx.slice(0,((cs.t-li*3)*38)|0);$('ro').textContent=d.ro(cs.t);if(cs.t>cs.dur+1.5){endCS()}}
else if(sel<0&&idle>2.5)gl.az+=dt*.12;
const k=1-Math.exp(-(cs?2.6:6)*dt);for(const q in cv)cv[q]+=(gl[q]-cv[q])*k;
cam.position.set(cv.x+cv.r*Math.sin(cv.az)*Math.cos(cv.el),cv.y+cv.r*Math.sin(cv.el),cv.z+cv.r*Math.cos(cv.az)*Math.cos(cv.el));cam.lookAt(cv.x,cv.y,cv.z);
wind+=((has('wx')?2.6:1)-wind)*Math.min(1,dt*3);W=Math.max(.15,.75+.28*Math.sin(t*.37)+.2*Math.sin(t*1.13+1)+.1*Math.sin(t*2.9))*wind;windFx(dt);sunStep(dt);audioStep(has);
trees.forEach(g=>{const cr=g.userData.cr,p=g.userData.ph,ry=g.rotation.y,a=.05*W*(1+.3*Math.sin(t*2+p)),fl=Math.sin(t*(1.4+W)+p)*.02*W;cr.rotation.z=-a*Math.cos(ry)+fl;cr.rotation.x=a*Math.sin(ry)+Math.sin(t*1.1+p)*.015*W;for(const f of cr.children)if(f.userData.z0!==undefined)f.rotation.z=f.userData.z0+Math.sin(t*(2+W)+f.userData.ph)*.05*W-.05*W});
an.rotation.y+=dt*(1.5+W*5);vn.rotation.y=Math.sin(t*.6)*.5*(.5+W*.4);
led1.color.setHex(has('sun')||Math.sin(t*3)>0?0x22ff66:0x0b4a1f);sled.color.setHex(has('soil')?(Math.sin(t*10)>0?0xffb300:0x4a3300):0xffb300);
flows.forEach(f=>{const on=has(f.tag);f.u=(f.u+dt*f.sp*.35)%1;f.ms.forEach((m,i)=>{m.visible=on;if(on)m.position.copy(f.c.getPointAt((f.u+i/f.n)%1))})});
drops.visible=has('drops');if(drops.visible)for(let i=0;i<TP.length;i++){const ph=(t*1.4+i*.37)%1;if(ph<(dlp[i]||0)&&Math.random()<.4)plip();dlp[i]=ph;dr[i*3]=TP[i][0]+Math.cos(i*2+.8)*1.1;dr[i*3+1]=.5-ph*.45;dr[i*3+2]=TP[i][1]+Math.sin(i*2+.8)*1.1}drG.attributes.position.needsUpdate=true;
wet.forEach(w=>w.material.opacity+=((has('drops')?.45:0)-w.material.opacity)*Math.min(1,dt*1.2));
if(has('pumpfx')){lvl=Math.max(.3,lvl-dt*.06);pump.position.y=Math.sin(t*60)*.02}else{lvl=Math.min(.85,lvl+dt*.05);pump.position.y=0}wat.scale.y=lvl;wat.position.y=.3+1.7*lvl;
beams.forEach((b,i)=>{b.visible=has('sun');b.material.opacity=.22+.12*Math.sin(t*3+i)});
rings.forEach(([r,o])=>{r.visible=has('soil');const p=(t*.7+o)%1;if(r.visible&&p<(r.userData.lp||0))bp(1100+o*500,.14,.05);r.userData.lp=p;r.scale.setScalar(.5+p*4);r.material.opacity=.8*(1-p)});
wl.visible=has('wx');if(wl.visible){for(let i=0;i<WN;i++){const b=wb[i];b[0]+=14*dt;if(b[0]>8)b[0]-=16;wp.set([19.5+b[0],b[1],-19.5+b[2],19.5+b[0]-2,b[1],-19.5+b[2]],i*6)}wg.attributes.position.needsUpdate=true}
screen(has('ctrl')?'on':'off');
if(sel>=0){hlm.forEach(m=>{m.emissive.setHex(0x1b7fd9);m.emissiveIntensity=.45+.35*Math.sin(t*5)});hl.visible=true;hl.position.set(cv.x,.12,cv.z);hl.scale.setScalar(cv.r*.12*(1+.06*Math.sin(t*5)))}
D.forEach(d=>{tmp.set(d.lab[0],d.lab[1],d.lab[2]).project(cam);const b=d.lb.style;if(tmp.z>1){b.display='none'}else{b.display='';b.left=(tmp.x*.5+.5)*innerWidth+'px';b.top=(-tmp.y*.5+.5)*innerHeight+'px'}});
rd.render(sc,cam)}
requestAnimationFrame(loop);
</script></body></html>
