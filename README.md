<!doctype html>
<html lang="sr-Latn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Malo nebo za tebe</title>
<meta name="claude:search" content="Ljubavna poruka u obliku noćnog neba na srpskom. Dodirom na osam zvezda otkrivaju se razlozi za ljubav, a zvezde se na kraju spoje u srce.">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--sky:#2a1d4a;--deep:#130d2b;--text:#fdf1e7;--star:#ffd98a;--rose:#ff8fab;--dim:#8d7fb5;color-scheme:dark}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--sky:#1c1440;--deep:#090618}}
:root[data-theme="dark"]{--sky:#1c1440;--deep:#090618}
*{box-sizing:inherit;margin:0;padding:0}
html,body{height:100%}
body{-webkit-tap-highlight-color:transparent;-webkit-user-select:none;user-select:none;touch-action:manipulation;-webkit-text-size-adjust:100%}
body{background:radial-gradient(circle at 50% 35%,var(--sky),var(--deep) 75%) var(--deep);color:var(--text);font-family:"Cormorant Garamond",Georgia,serif;overflow-x:hidden}
main{position:relative;min-height:100%;max-width:30rem;margin:0 auto;padding:1.25rem;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:clamp(.6rem,2.2vh,1.25rem);text-align:center}
h1{font-size:clamp(2rem,9vw,2.6rem);font-weight:600;line-height:1.1}
.done h1{font-size:clamp(2.5rem,12vw,3.6rem);color:var(--rose)}
p{font-size:1.25rem;line-height:1.4}
svg{width:100%;max-width:24rem;max-height:46vh;flex-shrink:0;overflow:visible}
.star{cursor:pointer;outline:none}
.star path{fill:var(--dim);transition:fill .4s,transform .4s;animation:tw 2.4s ease-in-out infinite}
.star.on path{fill:var(--star);animation:none;transform:scale(1.35);filter:drop-shadow(0 0 2px var(--star))}
.star:focus-visible circle{stroke:var(--text);stroke-width:.6}
#line{fill:var(--rose);fill-opacity:0;stroke:var(--rose);stroke-width:.7;stroke-linejoin:round;stroke-dasharray:300;stroke-dashoffset:300;transition:stroke-dashoffset 2.5s ease,fill-opacity 1.5s 2s}
.done #line{stroke-dashoffset:0;fill-opacity:.18}
#msg{min-height:5.6rem;font-style:italic;font-size:1.5rem}
#count{color:var(--dim);font-size:1.1rem}
button{font:600 1.2rem "Cormorant Garamond",Georgia,serif;background:var(--rose);color:#2a1030;border:0;border-radius:2rem;padding:.7rem 1.8rem;cursor:pointer}
button[hidden]{display:none}
.dot{position:fixed;width:2px;height:2px;border-radius:50%;background:var(--text);animation:tw 3s ease-in-out infinite;pointer-events:none}
@keyframes tw{50%{opacity:.35}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main id="app">
<h1 id="title">Napravio sam ti malo nebo</h1>
<p id="sub">Svaka zvezda krije jedan razlog zašto te volim. Dodirni ih sve.</p>
<svg id="sky" viewBox="0 0 100 100" aria-label="Zvezde"><path id="line" d="M50 30L70 15L90 34L76 60L50 86L24 60L10 34L30 15Z"/></svg>
<p id="msg" aria-live="polite"></p>
<p id="count">0 od 8</p>
<button id="again" hidden>Pogledaj ponovo</button>
</main>
<script>
const points=[[50,30],[70,15],[90,34],[76,60],[50,86],[24,60],[10,34],[30,15]];
const reasons=["Volim tvoj osmeh.","Volim što smo čudni.","Volim tvoju kosu.","Način na koji me slušaš, čak i kad pričam gluposti.","Što uz tebe mogu da budem potpuno svoj.","Tvoje oči. Svaki put se malo izgubim.","Što si baš ti. Nikoga drugog ne bih birao.","Volim što uz tebe i ćutanje prija."];
const $=id=>document.getElementById(id);
const sky=$("sky"),ns="http://www.w3.org/2000/svg";
let found=0,timer;
for(let i=0;i<60;i++){
const d=document.createElement("i");
d.className="dot";
d.style.cssText=`left:${Math.random()*100}%;top:${Math.random()*100}%;animation-delay:${Math.random()*3}s`;
document.body.appendChild(d);
}
const stars=points.map(([x,y],i)=>{
const g=document.createElementNS(ns,"g");
g.setAttribute("class","star");
g.setAttribute("transform",`translate(${x} ${y})`);
g.setAttribute("tabindex","0");
g.setAttribute("role","button");
g.setAttribute("aria-label",`Zvezda ${i+1}`);
g.innerHTML=`<circle r="9" fill="transparent"/><path style="animation-delay:${i*.3}s" d="M0-5Q0 0 5 0Q0 0 0 5Q0 0-5 0Q0 0 0-5Z"/>`;
const open=()=>{
$("msg").textContent=reasons[i];
if(g.classList.contains("on"))return;
g.classList.add("on");
$("count").textContent=`${++found} od 8`;
if(found===8)timer=setTimeout(finish,3500);
};
g.addEventListener("click",open);
g.addEventListener("keydown",e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();open();}});
sky.appendChild(g);
return g;
});
function finish(){
$("app").classList.add("done");
$("title").textContent="Volim te 3000";
$("sub").textContent="Na nebu ima milijarde zvezda, a ja sam svoju već našao.";
$("msg").textContent="To si ti.";
$("count").textContent="";
$("again").hidden=false;
}
$("again").addEventListener("click",()=>{
clearTimeout(timer);
found=0;
$("app").classList.remove("done");
stars.forEach(s=>s.classList.remove("on"));
$("title").textContent="Napravio sam ti malo nebo";
$("sub").textContent="Svaka zvezda krije jedan razlog zašto te volim. Dodirni ih sve.";
$("msg").textContent="";
$("count").textContent="0 od 8";
$("again").hidden=true;
});
</script>
</body>
</html>
