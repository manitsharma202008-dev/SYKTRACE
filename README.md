<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SKYTRACE | Explore the sky</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/astronomy-engine@2.1.19/astronomy.browser.min.js"></script>
<style>
:root{color-scheme:dark;--bg:#050a18;--panel:#0b1430;--line:#1e2c57;--text:#e6ecff;--dim:#8d9ac4;--blue:#3d9bff;--violet:#9b87f5}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--text);font:14px/1.6 Sora,system-ui,sans-serif}
header{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;align-items:center;padding:14px 20px;border-bottom:1px solid var(--line)}
h1{font-size:20px;letter-spacing:.2em}header p,small{color:var(--dim);font-size:12px}
nav{display:flex;gap:4px;overflow-x:auto;padding:8px 20px;border-bottom:1px solid var(--line)}
button,input{font:inherit;color:var(--text);background:var(--panel);border:1px solid var(--line);border-radius:6px;padding:6px 10px}
button{cursor:pointer;white-space:nowrap}button:hover,button.on{border-color:var(--blue)}
:focus-visible{outline:2px solid var(--violet)}
.controls{display:flex;flex-wrap:wrap;gap:8px;align-items:end}
label{font-size:11px;color:var(--dim);display:grid}
input[type=number]{width:90px}
main{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:16px;padding:16px 20px}
canvas{width:100%;aspect-ratio:1;max-height:75vh;object-fit:contain;touch-action:none;cursor:grab;display:block}
aside{display:grid;gap:12px;align-content:start}
section{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:14px}
h2{font-size:15px;margin-bottom:6px}
dl{display:grid;grid-template-columns:auto 1fr;gap:2px 14px}dt{color:var(--dim)}
#list{display:flex;flex-wrap:wrap;gap:6px}
#soon{display:none;padding:48px 20px;max-width:60ch}
[hidden]{display:none!important}
@media(max-width:800px){main{grid-template-columns:1fr}}
body{min-height:100vh;background:radial-gradient(900px 500px at 15% -5%,#1b3a8066,transparent),radial-gradient(800px 600px at 95% 20%,#5b3fb04d,transparent),var(--bg) fixed}
h1{text-shadow:0 0 14px #3d9bffcc,0 0 34px #9b87f580}
section{background:linear-gradient(160deg,#122052,#0a1230);box-shadow:0 0 24px #3d9bff1f,inset 0 1px 0 #ffffff14}
canvas{box-shadow:0 0 14px #3d9bff33}
#s3{border:1px solid #253b70;border-radius:14px;background:radial-gradient(ellipse at 50% 45%,#101d3d 0%,#050a18 68%);box-shadow:0 0 35px #276bce22,inset 0 0 35px #142c5b55}
#solar>h2{margin:14px 0 8px;letter-spacing:.04em}
#bar3 small{color:#9eafd9}
button{transition:transform .15s,box-shadow .15s,background .15s,border-color .15s}
button:hover{transform:translateY(-2px);background:linear-gradient(135deg,#1c4f9e,#4b3b96);box-shadow:0 0 16px #3d9bffaa}
button:active{transform:translateY(1px) scale(.97);box-shadow:0 0 8px #9b87f5}
button.on{background:linear-gradient(135deg,#1a4388,#3d307c);box-shadow:0 0 14px #3d9bff80}
nav{padding-top:12px;padding-bottom:12px}
input{transition:box-shadow .15s}input:hover,input:focus{box-shadow:0 0 12px #3d9bff66}
@media(prefers-reduced-motion:reduce){button,input{transition:none}button:hover,button:active{transform:none}}
.deck{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,360px),1fr));gap:12px;margin:12px 0}
.deck .controls{align-content:flex-start;align-items:stretch;border:1px solid var(--line);border-radius:10px;padding:12px;background:#0a1230b3}
.deck .controls::before{content:attr(data-title);width:100%;color:var(--dim);font-size:12px}
.deck .controls>button{flex:1 1 auto}
.deck .controls>small,.deck .controls>b{width:100%}
#flyPicks,#card{grid-column:1/-1}
#s3{filter:none;user-select:none;-webkit-user-select:none}#s3:active{cursor:grabbing}
#s3{background:radial-gradient(ellipse 60% 45% at 22% 18%,#2a1d5c66,transparent 70%),radial-gradient(ellipse 55% 50% at 82% 82%,#0d4a6655,transparent 70%),#03060f}
#box3{position:relative}#box3>button{position:absolute;top:12px;right:12px;background:#0a1230cc}
#s3[hidden]+button{display:none}
#box3.full{position:fixed;inset:0;z-index:20;background:#03060f}
#box3:fullscreen{background:#03060f}
#box3.full #s3,#box3:fullscreen #s3{height:100%!important;max-height:none;border:0;border-radius:0}
#geo,#now,header label{display:none!important}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
<header>
 <div><h1>SKYTRACE</h1><p>Explore the sky. Understand the universe. Record your discoveries.</p></div>
 <div class="controls">
  <input id="lat" type="hidden" value="18.62">
  <input id="lon" type="hidden" value="73.80">
  <button id="geo">Use my real location</button>
  <label>Date and time<input id="when" type="datetime-local"></label>
  <button id="now">Now</button>
 </div>
</header>
<nav id="nav"></nav>
<main id="map">
 <div>
  <canvas id="sky" width="900" height="900" aria-label="Interactive sky map"></canvas>
  <small>Drag to pan, scroll or use the buttons to zoom, tap an object for details. The centre is directly overhead; the circle is your horizon.</small>
  <div><button id="in">Zoom in</button> <button id="out">Zoom out</button> <button id="reset">Reset view</button></div>
 </div>
 <aside>
  <section><input id="q" placeholder="Search, e.g. Jupiter" aria-label="Search objects" style="width:100%"></section>
  <section id="info" aria-live="polite"></section>
  <section><h2>Above the horizon</h2><div id="list"></div></section>
  <section><h2>Moon</h2><p id="moon"></p></section>
 </aside>
</main>
<div id="solar" hidden style="padding:16px 20px">
 <h2>Solar System: all eight planets</h2>
 <small id="positionStatus">Live heliocentric planet positions with 3D inclined orbital paths. Distances are compressed; sizes are not to scale.</small>
 <section style="margin:10px 0;display:flex;gap:12px;align-items:center;flex-wrap:wrap">
  <button id="livePositions" class="on">Live positions: ON</button>
 </section>
 <input id="explorerLat" type="hidden" value="18.6200">
 <input id="explorerLon" type="hidden" value="73.8000">
 <button id="syncLocation" hidden type="button">Sync location</button>
 <div id="bar3" class="controls" style="margin:8px 0"><button id="in3">Zoom in</button><button id="out3">Zoom out</button><button id="mode">Show 2D view</button><small>Drag to rotate. Tap a planet to see its moons below.</small></div>
 <canvas id="s3" aria-label="3D Solar System" style="width:100%;height:max(420px,70vh);max-height:none;aspect-ratio:auto"></canvas>
 <canvas id="sol" width="900" height="900" aria-label="All eight planets around the Sun" style="cursor:default"></canvas>
 <section id="planetTimeline" style="margin:10px 0 14px;display:grid;gap:8px">
  <div style="display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap">
   <div><h2 style="margin:0">Planet position timeline</h2><small>Slide to move the date backward or forward and compare the planets' positions.</small></div>
   <strong id="timelineReadout" aria-live="polite">Selected date</strong>
  </div>
  <input id="timelineSlider" type="range" min="-365" max="365" step="1" value="0" aria-label="Move the date from 365 days before to 365 days after the reference date" style="width:100%;accent-color:#3d9bff;padding:0">
  <div style="display:flex;justify-content:space-between;color:var(--dim);font-size:11px"><span>← 365 days before</span><span>Reference date</span><span>365 days after →</span></div>
 </section>
 <h2>Moon explorer</h2>
 <p>Choose a planet to see its moons.</p>
 <div id="picks" class="controls"></div>
 <canvas id="mc" width="900" height="500" aria-label="Selected planet and its moon" style="aspect-ratio:9/5;cursor:default"></canvas>
 <section id="mt" aria-live="polite" style="margin-bottom:12px"></section>
 <section id="mi" aria-live="polite"></section>
</div>
<div id="journal" hidden style="padding:16px 20px">
<style>
#journal .jt{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between}
#journal .jg{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,420px),1fr));gap:14px;margin-top:12px}
#journal section{border:1px solid #2a4580;border-radius:14px;padding:14px;background:linear-gradient(160deg,#0b1535,#120a2a)}
#journal input,#journal textarea,#journal select{width:100%;box-sizing:border-box;margin:4px 0;padding:9px 10px;border-radius:9px;border:1px solid #2f4a85;background:#060c22;color:inherit;font:inherit}
#journal textarea{min-height:90px;resize:vertical}#journal .row{display:flex;gap:8px;flex-wrap:wrap}#journal .row>*{flex:1 1 130px}
#journal .card{border-left:4px solid var(--c,#7aa8ff);background:#ffffff0d;border-radius:10px;padding:10px 12px;margin:8px 0}
#journal .card h3{margin:0 0 4px;font-size:16px}#journal .meta{font-size:12px;opacity:.75}#journal .card p{margin:6px 0;white-space:pre-wrap;word-break:break-word}
#journal .chip{display:inline-block;font-size:11px;padding:2px 8px;border-radius:99px;background:var(--c,#7aa8ff);color:#05081a;font-weight:600;margin-right:6px}
#journal .task{display:flex;gap:10px;align-items:flex-start}#journal .task input{width:auto;margin-top:3px}#journal .done .tx{text-decoration:line-through;opacity:.5}
#journal .bar{height:8px;border-radius:9px;background:#ffffff18;overflow:hidden;margin:8px 0}#journal .bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#ff7ab8,#ffd27a,#7ee8ff);transition:width .4s}
#journal .sug button{margin:3px 4px 3px 0;font-size:12px}#journal small.warn{color:#ffd27a}
</style>
<div class="jt"><div><h2 style="margin:0">Cosmic Journal</h2><small id="jStat"></small></div><div class="row" style="flex:0 0 auto"><button id="jBackup">Backup (.json)</button><button id="jRestore">Restore backup</button><button id="jLink">Link a save file</button><button id="jExport">Download as text</button><input id="jFile" type="file" accept=".json,application/json" hidden></div></div>
<p id="jSave" class="meta" style="margin:8px 0 0"></p>
<p id="jPrompt" style="color:#ffe3a0;margin:8px 0 0"></p>
<div class="jg">
<section aria-label="Notes"><h2 style="margin-top:0">Notes</h2>
<input id="nTitle" placeholder="Title, e.g. Saw Jupiter tonight" maxlength="80">
<textarea id="nText" placeholder="What did you see, feel or wonder about?"></textarea>
<div class="row"><select id="nTag"></select><select id="nObj"></select></div>
<div class="row"><button id="nSave" class="on">Save note</button><button id="nCancel" hidden>Cancel edit</button></div>
<div class="row" style="margin-top:8px"><input id="nSearch" placeholder="Search notes"><select id="nFilter"></select></div>
<div id="nList" aria-live="polite"></div></section>
<section aria-label="Cosmic to-do list"><h2 style="margin-top:0">Cosmic to-do list</h2>
<div class="bar"><i id="tBar"></i></div><small id="tCount"></small>
<input id="tText" placeholder="e.g. Watch the Geminid meteor shower" maxlength="100">
<div class="row"><input id="tDue" type="date" aria-label="Date"><select id="tCat"></select></div>
<button id="tAdd" class="on">Add to list</button>
<div class="sug"><small>Quick add upcoming events (dates approximate, check a sky calendar):</small><div id="tSug"></div></div>
<div class="row" id="tFilters" style="margin-top:6px"></div>
<div id="tList" aria-live="polite"></div></section></div></div>
<div id="soon"><h2></h2><p></p></div>
<script>
const $=id=>document.getElementById(id);
const pages=[['Sky Map'],['Tonight','Observation planner with rise and set times and cloud cover. Coming in Phase 2.'],['Explorer','3D Solar System and planet comparison. Coming in Phase 3.'],['Missions','Guided sky challenges. Coming in Phase 3.'],['Journal','Your saved observations and reports. Coming in Phase 3.'],['Community','Club activities and shared challenges. Planned for a later version.']];
pages.forEach(([n,t],i)=>{const b=document.createElement('button');b.textContent=n;if(!i)b.className='on';b.onclick=()=>{[...$('nav').children].forEach(x=>x.className=x===b?'on':'');$('map').hidden=i>0;$('solar').hidden=i!==2;$('soon').style.display=i&&i!==2?'block':'none';$('soon').children[0].textContent=n;$('soon').children[1].textContent=t||''};$('nav').append(b)});
$('nav').children[2].click();

// name: RA (hours), Dec (degrees), magnitude. Approximate J2000 values.
const S={Sirius:[6.752,-16.72,-1.46],Canopus:[6.399,-52.7,-.74],Arcturus:[14.261,19.18,-.05],Vega:[18.616,38.78,.03],Capella:[5.278,46,.08],Rigel:[5.242,-8.2,.13],Procyon:[7.655,5.22,.34],Betelgeuse:[5.919,7.41,.5],Achernar:[1.629,-57.24,.46],Altair:[19.846,8.87,.77],Aldebaran:[4.599,16.51,.85],Antares:[16.49,-26.43,1.09],Spica:[13.42,-11.16,1.04],Pollux:[7.755,28.03,1.14],Fomalhaut:[22.961,-29.62,1.16],Deneb:[20.69,45.28,1.25],Regulus:[10.14,11.97,1.35],Polaris:[2.53,89.26,1.98],
Bellatrix:[5.419,6.35,1.64],Alnilam:[5.604,-1.2,1.69],Alnitak:[5.679,-1.94,1.77],Mintaka:[5.533,-.3,2.23],Saiph:[5.796,-9.67,2.09],
Schedar:[.675,56.54,2.24],Caph:[.153,59.15,2.27],'Gamma Cas':[.945,60.72,2.47],Ruchbah:[1.43,60.24,2.68],Segin:[1.907,63.67,3.37],
Dubhe:[11.062,61.75,1.79],Merak:[11.031,56.38,2.37],Phecda:[11.897,53.69,2.44],Megrez:[12.257,57.03,3.31],Alioth:[12.9,55.96,1.77],Mizar:[13.399,54.93,2.23],Alkaid:[13.792,49.31,1.86]};
const lines=['Betelgeuse Bellatrix Mintaka Alnilam Alnitak Betelgeuse','Mintaka Rigel Saiph Alnitak','Caph Schedar Gamma_Cas Ruchbah Segin','Alkaid Mizar Alioth Megrez Dubhe Merak Phecda Megrez'];
const planets=['Sun','Moon','Mercury','Venus','Mars','Jupiter','Saturn','Uranus','Neptune'];
const colors={Sun:'#ffd75e',Moon:'#dfe6f5',Mercury:'#b8b0a8',Venus:'#fff0c2',Mars:'#ff7a55',Jupiter:'#f2c18d',Saturn:'#e8d58a',Uranus:'#8fe3e8',Neptune:'#6f8cff'};
let objs=[],sel='Jupiter',zoom=1,px=0,py=0,date=new Date(),obs;
const c=$('sky'),g=c.getContext('2d'),R=420;
let update3DPositions=()=>{};

function pos(o){const r=(90-o.alt)/90*R*zoom,a=o.az*Math.PI/180;return[450+px-r*Math.sin(a),450+py-r*Math.cos(a)]}
function compute(){
 if(!isNaN(date)){drawSolar();drawMoon();update3DPositions()}
 if(!window.Astronomy){$('solar').querySelector('small').textContent='Approximate planet positions (astronomy library did not load). Not to scale.';$('info').textContent='The astronomy library did not load. Check your internet connection and reload.';return}
 const la=+$('lat').value,lo=+$('lon').value;
 if(Math.abs(la)>90||Math.abs(lo)>180||isNaN(date))return;
 obs=new Astronomy.Observer(la,lo,0);
 const place=(name,ra,dec,extra)=>{const h=Astronomy.Horizon(date,obs,ra,dec,'normal');return{name,alt:h.altitude,az:h.azimuth,...extra}};
 objs=planets.map(n=>{const e=Astronomy.Equator(n,date,obs,true,true);return place(n,e.ra,e.dec,{type:n==='Sun'?'Star':n==='Moon'?'Natural satellite':'Planet',ra:e.ra,dec:e.dec})})
  .concat(Object.entries(S).map(([n,[ra,dec,mag]])=>place(n,ra,dec,{type:'Star',ra,dec,mag})));
 const ph=Astronomy.MoonPhase(date),names=['New moon','Waxing crescent','First quarter','Waxing gibbous','Full moon','Waning gibbous','Last quarter','Waning crescent'];
 $('moon').textContent=names[Math.round(ph/45)%8]+', '+Math.round((1-Math.cos(ph*Math.PI/180))*50)+'% lit';
 $('list').replaceChildren(...objs.filter(o=>o.alt>0&&(!(o.name in S)||o.mag<1.4)).map(o=>{const b=document.createElement('button');b.textContent=o.name;b.onclick=()=>select(o.name);return b}));
 select(sel);
}
function drawSolar(){
 const k=$('sol').getContext('2d');k.clearRect(0,0,900,900);k.font='24px Sora,sans-serif';k.textAlign='center';
 const dot=(x,y,r,col,name)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill();k.fillStyle='#e6ecff';k.fillText(name,x,y+r+22)};
 const days=(date-Date.UTC(2000,0,1,12))/864e5;
 // name, size, mean longitude at J2000, degrees per day (backup if the library does not load)
 [['Mercury',7,252.25,4.09234],['Venus',10,181.98,1.60213],['Earth',11,100.46,.98561],['Mars',9,355.45,.52403],['Jupiter',17,34.4,.08309],['Saturn',14,49.94,.03346],['Uranus',12,313.23,.01173],['Neptune',12,304.88,.00598]].forEach(([n,size,L,rate],i)=>{
  const r=60+i*47,a=(window.Astronomy?Astronomy.Ecliptic(Astronomy.HelioVector(n,date)).elon:L+rate*days)*Math.PI/180;
  k.beginPath();k.arc(450,450,r,0,7);k.strokeStyle='#33467f';k.stroke();
  ang[i]=a;
  dot(450+r*Math.cos(a),450-r*Math.sin(a),size,colors[n]||'#3d9bff',n);
 });
 dot(450,450,18,'#ffd75e','Sun');
 p3();
}
let planet='Earth';
['Mercury','Venus','Earth','Mars','Jupiter','Saturn','Uranus','Neptune'].forEach(n=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>{planet=n;drawMoon()};$('picks').append(b)});
const totals={
Mercury:[0,'None shown','Being so close to the Sun, Mercury has very little room to hold a moon in a stable orbit.'],
Venus:[0,'None shown','Venus has no natural moon. Why it has none is still being studied.'],
Earth:[1,'The Moon','Our only natural moon, and the fifth largest moon in the Solar System.'],
Mars:[2,'Phobos and Deimos','Both are small and irregularly shaped. Asaph Hall discovered them in 1877.'],
Jupiter:[115,'Io, Europa, Ganymede, Callisto','Ganymede is the largest moon in the Solar System. Galileo saw the four big moons in 1610. Most of the others are small, distant moons.'],
Saturn:[293,'Enceladus, Tethys, Dione, Rhea, Titan, Iapetus','Saturn has the most moons of any planet. Most are small, distant and still unnamed. Ring particles are not counted as moons.'],
Uranus:[29,'Miranda, Ariel, Umbriel, Titania, Oberon','Titania is the largest. Many Uranian moons are named after characters from Shakespeare and Alexander Pope.'],
Neptune:[16,'Proteus, Triton, Nereid','Triton is by far the largest and was discovered in 1846, soon after Neptune itself.']};
function drawMoon(){
 const[count,shown,note]=totals[planet];
 $('mt').innerHTML='<h2>'+planet+': '+count+' known moon'+(count===1?'':'s')+'</h2><dl><dt>Shown here</dt><dd>'+shown+'</dd></dl><p>'+note+'</p><small>Counts as of December 2026. New discoveries can change them.</small>';
 [...$('picks').children].forEach(b=>b.className=b.textContent===planet?'on':'');
 const k=$('mc').getContext('2d');k.clearRect(0,0,900,500);$('mc').hidden=planet!=='Earth';
 if(planet==='Saturn'){
  $('mc').hidden=false;k.font='22px Sora,sans-serif';k.textAlign='center';
  const body=(x,y,r,col,name)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill();k.fillStyle='#e6ecff';k.fillText(name,x,y+r+22)};
  const m=[['Enceladus',504,'1.4'],['Tethys',1062,'1.9'],['Dione',1123,'2.7'],['Rhea',1527,'4.5'],['Titan',5150,'16'],['Iapetus',1469,'79']];
  body(450,230,34,colors.Saturn,'Saturn');
  k.beginPath();k.ellipse(450,230,62,18,-.3,0,7);k.strokeStyle=colors.Saturn;k.stroke();
  m.forEach(([n,d],i)=>{const r=80+i*28,t=i*2.2+.5;
   k.beginPath();k.arc(450,230,r,0,7);k.strokeStyle='#33467f';k.stroke();
   body(450+r*Math.cos(t),230-r*Math.sin(t),n==='Titan'?13:8,n==='Titan'?'#e0a955':'#d9dde8',n)});
  k.fillText('Illustration: not to scale, not live positions',450,492);
  $('mi').innerHTML='<h2>Major moons of Saturn</h2><dl>'+m.map(x=>'<dt>'+x[0]+'</dt><dd>'+x[1].toLocaleString()+' km wide, orbits in '+x[2]+' days</dd>').join('')+'</dl><p>Saturn has over 270 known moons. Titan is the largest and has a thick atmosphere.</p>';return}
 if(planet==='Uranus'||planet==='Neptune'){
  $('mc').hidden=false;k.font='22px Sora,sans-serif';k.textAlign='center';
  const body=(x,y,r,col,name)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill();k.fillStyle='#e6ecff';k.fillText(name,x,y+r+22)};
  const u=planet==='Uranus';
  const m=u?[['Miranda',472,'1.4'],['Ariel',1158,'2.5'],['Umbriel',1169,'4.1'],['Titania',1577,'8.7'],['Oberon',1523,'13.5']]:[['Proteus',420,'1.1'],['Triton',2707,'5.9'],['Nereid',340,'360']];
  body(450,230,36,colors[planet],planet);
  m.forEach(([n,d],i)=>{const r=u?80+i*34:90+i*65,t=i*2.2+.5;
   k.beginPath();k.arc(450,230,r,0,7);k.strokeStyle='#33467f';k.stroke();
   body(450+r*Math.cos(t),230-r*Math.sin(t),n==='Triton'?13:8,'#d9dde8',n)});
  k.fillText('Illustration: not to scale, not live positions',450,492);
  $('mi').innerHTML='<h2>Major moons of '+planet+'</h2><dl>'+m.map(x=>'<dt>'+x[0]+'</dt><dd>About '+x[1].toLocaleString()+' km wide, orbits in '+x[2]+' days</dd>').join('')+'</dl><p>'+(u?'Uranus has more than 25 known moons.':'Neptune has at least 16 known moons. Triton orbits opposite to the direction Neptune spins.')+'</p>';return}
 if(planet==='Jupiter'){
  $('mc').hidden=false;k.font='24px Sora,sans-serif';k.textAlign='center';
  const body=(x,y,r,col,name)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill();k.fillStyle='#e6ecff';k.fillText(name,x,y+r+24)};
  const live=window.Astronomy&&Astronomy.JupiterMoons(date);
  body(450,230,40,colors.Jupiter,'Jupiter');
  [['Io','io','#ffe27a',3643,'1.8'],['Europa','europa','#e8e0d0',3122,'3.6'],['Ganymede','ganymede','#b9a894',5268,'7.2'],['Callisto','callisto','#8d8478',4821,'16.7']].forEach(([n,key,col],i)=>{
   const r=80+i*42,t=live?Astronomy.Ecliptic(live[key]).elon*Math.PI/180:i*1.7;
   k.beginPath();k.arc(450,230,r,0,7);k.strokeStyle='#33467f';k.stroke();
   body(450+r*Math.cos(t),230-r*Math.sin(t),10,col,n);
  });
  k.fillText(live?'Directions calculated for your date, not to scale':'Illustration only, not to scale',450,490);
  $('mi').innerHTML='<h2>Four largest moons of Jupiter</h2><dl>'+[['Io',3643,'1.8'],['Europa',3122,'3.6'],['Ganymede',5268,'7.2'],['Callisto',4821,'16.7']].map(m=>'<dt>'+m[0]+'</dt><dd>'+m[1].toLocaleString()+' km wide, orbits in '+m[2]+' days</dd>').join('')+'</dl><p>Jupiter has over 90 known moons. These four can be seen with a small telescope.</p>';return}
 if(planet==='Mercury'||planet==='Venus'||planet==='Mars'){
  $('mc').hidden=false;k.font='24px Sora,sans-serif';k.textAlign='center';
  const body=(x,y,r,col,name)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill();k.fillStyle='#e6ecff';k.fillText(name,x,y+r+28)};
  if(planet==='Mercury'){body(450,230,90,colors.Mercury,'Mercury: no moons');$('mi').innerHTML='<h2>Mercury</h2><p>Mercury has no natural moons.</p><dl><dt>Diameter</dt><dd>About 4,879 km</dd><dt>Year</dt><dd>About 88 Earth days</dd></dl>';return}
  if(planet==='Venus'){body(450,230,130,colors.Venus,'Venus: no moons');$('mi').innerHTML='<h2>Venus</h2><p>Venus has no natural moons.</p><dl><dt>Diameter</dt><dd>About 12,104 km</dd><dt>Year</dt><dd>About 225 Earth days</dd></dl>';return}
  [110,210].forEach(r=>{k.beginPath();k.arc(450,230,r,0,7);k.strokeStyle='#33467f';k.stroke()});
  body(450,230,60,colors.Mars,'Mars');body(560,230,13,'#b8a89a','Phobos');body(240,230,9,'#d6c7b0','Deimos');
  k.fillText('Illustration: not to scale, not live positions',450,485);
  $('mi').innerHTML="<h2>Moons of Mars</h2><h2>Phobos</h2><dl><dt>Mean diameter</dt><dd>About 22 km</dd><dt>Distance from Mars' centre</dt><dd>About 9,400 km</dd><dt>Orbit period</dt><dd>About 7.7 hours</dd></dl><h2>Deimos</h2><dl><dt>Mean diameter</dt><dd>About 12 km</dd><dt>Distance from Mars' centre</dt><dd>About 23,500 km</dd><dt>Orbit period</dt><dd>About 30 hours</dd></dl>";return}
 if(planet!=='Earth'){$('mi').innerHTML='<h2>'+planet+'</h2><p>'+(planet==='Mercury'||planet==='Venus'?planet+' has no moons.':'Moon view for '+planet+' is coming next.')+'</p>';return}
 if(!window.Astronomy){$('mc').hidden=true;$('mi').textContent='Live Moon data needs the astronomy library. Check your internet and reload.';return}
 const v=Astronomy.GeoVector('Moon',date,false),a=Astronomy.Ecliptic(v).elon*Math.PI/180,ph=Astronomy.MoonPhase(date);
 const dot=(x,y,r,col)=>{k.beginPath();k.arc(x,y,r,0,7);k.fillStyle=col;k.fill()};
 k.font='24px Sora,sans-serif';k.textAlign='center';
 k.beginPath();k.arc(250,250,180,0,7);k.strokeStyle='#33467f';k.stroke();
 dot(250,250,50,'#3d9bff');dot(250+180*Math.cos(a),250-180*Math.sin(a),16,'#dfe6f5');
 k.fillStyle='#e6ecff';k.fillText('Earth',250,330);k.fillText('Orbit view (not to scale)',250,480);k.fillText('Phase from Earth',690,480);
 dot(690,250,150,'#222c4a');
 k.save();k.translate(690,250);if(ph>180)k.scale(-1,1);
 const t=Math.cos(ph*Math.PI/180);
 k.beginPath();k.arc(0,0,150,-Math.PI/2,Math.PI/2);k.ellipse(0,0,150*Math.abs(t),150,0,Math.PI/2,-Math.PI/2,t>0);k.fillStyle='#dfe6f5';k.fill();k.restore();
 const km=Math.round(Math.hypot(v.x,v.y,v.z)*149597870.7);
 $('mi').innerHTML="<h2>Earth's Moon</h2><dl><dt>Illuminated</dt><dd>"+Math.round((1-t)*50)+"%</dd><dt>Distance now</dt><dd>"+km.toLocaleString()+" km</dd><dt>Diameter</dt><dd>About 3,475 km</dd><dt>Orbit period</dt><dd>About 27.3 days</dd><dt>Phase cycle</dt><dd>About 29.5 days</dd></dl>";
}
function draw(){
 g.clearRect(0,0,900,900);
 g.beginPath();g.arc(450+px,450+py,R*zoom,0,7);g.fillStyle='#08112b';g.fill();g.strokeStyle='#3d9bff';g.stroke();
 g.font='18px Sora,sans-serif';g.fillStyle='#8d9ac4';
 [['N',0],['E',90],['S',180],['W',270]].forEach(([t,az])=>{const[x,y]=pos({alt:-5,az});g.fillText(t,x-6,y+6)});
 const by=Object.fromEntries(objs.map(o=>[o.name,o]));
 g.strokeStyle='#9b87f580';
 lines.forEach(l=>{const p=l.split(' ').map(n=>by[n.replace('_',' ')]);for(let i=1;i<p.length;i++){const a=p[i-1],b=p[i];if(a&&b&&a.alt>0&&b.alt>0){g.beginPath();g.moveTo(...pos(a));g.lineTo(...pos(b));g.stroke()}}});
 objs.filter(o=>o.alt>0).forEach(o=>{const[x,y]=pos(o),r=o.name==='Sun'||o.name==='Moon'?11:o.mag===undefined?6:Math.max(1.8,5-o.mag*1.2);
  g.beginPath();g.arc(x,y,r,0,7);g.fillStyle=colors[o.name]||'#fff';g.fill();
  if(o.mag===undefined||o.mag<1.4||o.name===sel||zoom>2){g.fillStyle='#c4cef0';g.fillText(o.name,x+r+4,y+5)}
  if(o.name===sel){g.beginPath();g.arc(x,y,r+7,0,7);g.strokeStyle='#3d9bff';g.lineWidth=2;g.stroke();g.lineWidth=1}});
}
function select(n){
 sel=n;const o=objs.find(x=>x.name===n);if(!o)return;
 let rows=[['Type',o.type],['Altitude',o.alt.toFixed(1)+'°'],['Azimuth',o.az.toFixed(1)+'°'],['RA',o.ra.toFixed(2)+' h'],['Dec',o.dec.toFixed(2)+'°']];
 if(o.mag!==undefined)rows.push(['Magnitude',o.mag]);
 else for(const[t,d]of[['Next rise',1],['Next set',-1]]){const e=Astronomy.SearchRiseSet(o.name,obs,d,date,2);rows.push([t,e?e.date.toLocaleString([],{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'}):'None in 2 days'])}
 $('info').innerHTML='<h2>'+o.name+'</h2><p>'+(o.alt>0?'Above your horizon':'Below your horizon right now')+'</p><dl>'+rows.map(r=>'<dt>'+r[0]+'</dt><dd>'+r[1]+'</dd>').join('')+'</dl>'+(o.name==='Sun'?'<p><b>Never look directly at the Sun.</b></p>':'');
 draw();
}
function setNow(){liveClock=true;if($('livePositions')){$('livePositions').classList.add('on');$('livePositions').textContent='Live positions: ON'}date=new Date();timelineAnchor=new Date(date);if(timelineSlider)timelineSlider.value=0;if(timelineReadout)updateTimelineReadout(0);$('when').value=localDateTimeValue(date);compute()}
$('now').onclick=setNow;
let liveClock=true;
let timelineAnchor=new Date();
const timelineSlider=$('timelineSlider'),timelineReadout=$('timelineReadout');
function localDateTimeValue(d){const local=new Date(d.getTime()-d.getTimezoneOffset()*60000);return local.toISOString().slice(0,16)}
function updateTimelineReadout(offset){
 const chosen=new Date(timelineAnchor);chosen.setDate(chosen.getDate()+offset);
 const label=chosen.toLocaleDateString(undefined,{day:'numeric',month:'short',year:'numeric'});
 timelineReadout.textContent=offset===0?`Reference: ${label}`:`${Math.abs(offset)} day${Math.abs(offset)===1?'':'s'} ${offset<0?'before':'after'} · ${label}`;
}
timelineSlider.addEventListener('input',()=>{
 liveClock=false;
 $('livePositions').classList.remove('on');$('livePositions').textContent='Live positions: OFF';
 const offset=Number(timelineSlider.value),chosen=new Date(timelineAnchor);
 chosen.setDate(chosen.getDate()+offset);date=chosen;
 $('when').value=localDateTimeValue(chosen);
 updateTimelineReadout(offset);compute();
});
$('when').onchange=()=>{
 liveClock=false;$('livePositions').classList.remove('on');$('livePositions').textContent='Live positions: OFF';
 date=new Date($('when').value);timelineAnchor=new Date(date);timelineSlider.value=0;updateTimelineReadout(0);compute()
};
updateTimelineReadout(0);
$('livePositions').onclick=()=>{liveClock=!liveClock;$('livePositions').classList.toggle('on',liveClock);$('livePositions').textContent='Live positions: '+(liveClock?'ON':'OFF');if(liveClock)setNow()};
setInterval(()=>{if(liveClock){date=new Date();$('when').value=new Date(date-date.getTimezoneOffset()*6e4).toISOString().slice(0,16);compute()}},30000);
$('lat').onchange=$('lon').onchange=()=>{syncExplorerLocation();compute()};
function syncExplorerLocation(){if($('explorerLat')){$('explorerLat').value=$('lat').value;$('explorerLon').value=$('lon').value}}
$('explorerLat').onchange=()=>{$('lat').value=$('explorerLat').value;compute()};
$('explorerLon').onchange=()=>{$('lon').value=$('explorerLon').value;compute()};
$('syncLocation').onclick=()=>{$('lat').value=$('explorerLat').value;$('lon').value=$('explorerLon').value;compute()};
$('geo').onclick=()=>{if(!navigator.geolocation){alert('Location access is unavailable in this browser. Enter latitude and longitude manually.');return}navigator.geolocation.getCurrentPosition(p=>{$('lat').value=p.coords.latitude.toFixed(4);$('lon').value=p.coords.longitude.toFixed(4);syncExplorerLocation();compute()},()=>alert('Location permission was denied or unavailable. For browser location access, open this page on HTTPS or localhost; you can also enter coordinates manually.'),{enableHighAccuracy:true,timeout:10000,maximumAge:60000})};
$('q').oninput=()=>{const q=$('q').value.trim().toLowerCase(),o=q&&objs.find(x=>x.name.toLowerCase().startsWith(q));if(o)select(o.name)};
const scale=f=>{const z=Math.min(5,Math.max(1,zoom*f));px*=z/zoom;py*=z/zoom;zoom=z;draw()};
$('in').onclick=()=>scale(1.3);$('out').onclick=()=>scale(1/1.3);$('reset').onclick=()=>{zoom=1;px=py=0;draw()};
c.onwheel=e=>{e.preventDefault();scale(e.deltaY<0?1.15:1/1.15)};
// object-fit keeps the map square, so convert pointer positions using the shorter side
const pt=e=>{const b=c.getBoundingClientRect(),s=Math.min(b.width,b.height);return[(e.clientX-b.left-(b.width-s)/2)*900/s,(e.clientY-b.top-(b.height-s)/2)*900/s]};
let last,moved;
c.onpointerdown=e=>{last=pt(e);moved=0;c.setPointerCapture(e.pointerId)};
c.onpointermove=e=>{if(!last)return;const p=pt(e),dx=p[0]-last[0],dy=p[1]-last[1];moved+=Math.abs(dx)+Math.abs(dy);px+=dx;py+=dy;last=p;draw()};
c.onpointerup=e=>{if(moved<8){const[x,y]=pt(e);let best,d=30;objs.filter(o=>o.alt>0).forEach(o=>{const[a,b]=pos(o),k=Math.hypot(a-x,b-y);if(k<d){d=k;best=o}});if(best)select(best.name)}last=null};
c.onpointercancel=()=>last=null;
let ang=[],p3=()=>{};
try{
 const el=$('s3'),T=THREE;let vy=0,vt=0;
 const ren=new T.WebGLRenderer({canvas:el,antialias:true,alpha:true});ren.setPixelRatio(Math.min(window.devicePixelRatio||1,1.5));ren.outputEncoding=T.sRGBEncoding;ren.toneMapping=T.ACESFilmicToneMapping;ren.toneMappingExposure=1.32;
 const sc=new T.Scene();sc.fog=new T.FogExp2(0x030713,.0012);const cam=new T.PerspectiveCamera(32,1,.1,1400);
 sc.add(new T.AmbientLight(0x8296c9,.55));const sunLight=new T.PointLight(0xffd69a,3.4,420,1.35);sc.add(sunLight);const fill=new T.DirectionalLight(0x729dff,.55);fill.position.set(-80,35,50);sc.add(fill);
 [[0xff5fb0,.6,[70,-25,-80]],[0x3fe0ff,.5,[0,70,-90]],[0xffa040,.35,[-60,-40,60]]].forEach(([c,i,p])=>{const l=new T.DirectionalLight(c,i);l.position.set(...p);sc.add(l)});sc.add(new T.HemisphereLight(0x9ab8ff,0x2a1040,.55));
 function tex(base,accent,seed){const cv=document.createElement('canvas');cv.width=512;cv.height=256;const x=cv.getContext('2d');x.fillStyle=base;x.fillRect(0,0,512,256);let n=seed;const rnd=()=>{n=(n*1664525+1013904223)>>>0;return n/4294967296};for(let i=0;i<110;i++){x.globalAlpha=.08+rnd()*.2;x.fillStyle=accent;x.beginPath();x.ellipse(rnd()*512,rnd()*256,20+rnd()*130,2+rnd()*18,rnd()*.3,0,Math.PI*2);x.fill()}x.globalAlpha=1;for(let i=0;i<650;i++){x.fillStyle=rnd()>.5?'rgba(255,255,255,.10)':'rgba(0,0,0,.12)';x.fillRect(rnd()*512,rnd()*256,1+rnd()*3,1+rnd()*2)}const t=new T.CanvasTexture(cv);t.encoding=T.sRGBEncoding;return t}
 function glow(){const cv=document.createElement('canvas');cv.width=cv.height=256;const x=cv.getContext('2d'),g=x.createRadialGradient(128,128,5,128,128,126);g.addColorStop(0,'rgba(255,239,180,.95)');g.addColorStop(.2,'rgba(255,170,65,.4)');g.addColorStop(1,'rgba(255,130,30,0)');x.fillStyle=g;x.fillRect(0,0,256,256);return new T.CanvasTexture(cv)}
 const sun=new T.Mesh(new T.SphereGeometry(3.15,64,64),new T.MeshBasicMaterial({map:tex('#ffb52e','#fff1a6',9)}));sc.add(sun);
 const glowMap=glow();const sunGlows=[];[27,48,105].forEach((size,i)=>{const sp=new T.Sprite(new T.SpriteMaterial({map:glowMap,color:i>1?0xff7a3a:0xffffff,transparent:true,opacity:i>1?.16:i?.34:1,depthWrite:false,blending:T.AdditiveBlending}));sp.scale.set(size,size,1);sc.add(sp);sunGlows.push(sp)});
 (function pulse(t){requestAnimationFrame(pulse);if(document.hidden)return;sunLight.intensity=3.7+.5*Math.sin(t/900);sunGlows.forEach((sp,i)=>{const k=[27,48,105][i]*(1+.04*Math.sin(t/(650+i*350)+i*2));sp.scale.set(k,k,1)});sun.rotation.y=t/9000})(0);
 const sg=new T.BufferGeometry(),sv=[],scs=[];for(let i=0;i<2600;i++){const q=new T.Vector3(Math.random()-.5,Math.random()-.5,Math.random()-.5).normalize().multiplyScalar(180+Math.random()*520);sv.push(q.x,q.y,q.z);const c=new T.Color().setHSL(Math.random()<.2?.08+Math.random()*.08:.55+Math.random()*.2,.6,.7+Math.random()*.25);scs.push(c.r,c.g,c.b)}sg.setAttribute('position',new T.Float32BufferAttribute(sv,3));sg.setAttribute('color',new T.Float32BufferAttribute(scs,3));sc.add(new T.Points(sg,new T.PointsMaterial({size:1.25,vertexColors:true,transparent:true,opacity:.9,sizeAttenuation:true})));
 const specs=[['Mercury',.48,7,'#9b9690','#d9c8aa',3],['Venus',.78,11,'#d5a66d','#fff0c2',7],['Earth',.83,15,'#174d9a','#6de0c5',11],['Mars',.64,19,'#a64e32','#e99b69',17],['Jupiter',1.9,27,'#b77c50','#f5d5a5',23],['Saturn',1.58,35,'#b69b61','#f4dfaa',29],['Uranus',1.12,44,'#55aeb8','#b7f5f1',31],['Neptune',1.1,54,'#244eae','#83baff',37]];
 const P=specs.map(([name,size,r,base,accent,seed],i)=>{const m=new T.Mesh(new T.SphereGeometry(size,48,40),new T.MeshStandardMaterial({map:tex(base,accent,seed),roughness:.88}));m.name=name;sc.add(m);const orbitGeo=new T.BufferGeometry();const orbitLine=new T.Line(orbitGeo,new T.LineBasicMaterial({color:0x668bc8,transparent:true,opacity:.48}));sc.add(orbitLine);const cv=document.createElement('canvas');cv.width=512;cv.height=100;const cx=cv.getContext('2d');cx.font='600 34px Sora,sans-serif';cx.textAlign='center';cx.shadowColor='#63baff';cx.shadowBlur=12;cx.fillStyle='#eaf4ff';cx.fillText(name.toUpperCase(),256,58);const label=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(cv),transparent:true,depthTest:false}));label.scale.set(9,1.75,1);sc.add(label);if(['Earth','Uranus','Neptune'].includes(name)){const a=new T.Mesh(new T.SphereGeometry(size*1.075,40,32),new T.MeshBasicMaterial({color:name==='Earth'?0x43aaff:0x72eaff,transparent:true,opacity:.13,side:T.BackSide}));m.add(a)}if(name==='Saturn'){const ring=new T.Mesh(new T.RingGeometry(size*1.35,size*2.35,128),new T.MeshStandardMaterial({color:0xd8c49a,roughness:.8,side:T.DoubleSide,transparent:true,opacity:.88}));ring.rotation.x=Math.PI/2.35;ring.rotation.y=.18;m.add(ring);const r2=new T.Mesh(new T.RingGeometry(size*1.55,size*1.82,128),new T.MeshBasicMaterial({color:0xf0dfb5,side:T.DoubleSide,transparent:true,opacity:.38}));r2.rotation.copy(ring.rotation);m.add(r2)}return{name,m,label,r,size,orbitLine,orbitGeo}});
 update3DPositions=()=>{
  if(!window.Astronomy||!date||isNaN(date)){ $('positionStatus').textContent='Waiting for astronomy calculations…'; return; }
  const orbitalPeriods={Mercury:87.969,Venus:224.701,Earth:365.256,Mars:686.98,Jupiter:4332.59,Saturn:10759.2,Uranus:30688.5,Neptune:60182};
  // Astronomy Engine's heliocentric vectors are in the J2000 equatorial
  // frame. Convert them to the ecliptic frame before drawing the Solar System.
  // Three.js uses Y-up, so map ecliptic north to Three.js +Y.
  const obliquity=23.4392911*Math.PI/180;
  const toDisplay=v=>{
   const x=v.x, y=v.y, z=v.z;
   const eclipticY=y*Math.cos(obliquity)+z*Math.sin(obliquity);
   const eclipticZ=-y*Math.sin(obliquity)+z*Math.cos(obliquity);
   const mag=Math.sqrt(x*x+eclipticY*eclipticY+eclipticZ*eclipticZ)||1;
   // Compress radial distance consistently for both planets and orbit curves.
   const displayR=7+Math.log1p(mag)*13;
   return new T.Vector3(
    (x/mag)*displayR,
    (eclipticZ/mag)*displayR,
    (eclipticY/mag)*displayR
   );
  };
  P.forEach(o=>{
   try{
    const v=Astronomy.HelioVector(o.name,date);
    o.m.position.copy(toDisplay(v));
    o.label.position.set(o.m.position.x,o.m.position.y+o.size+2,o.m.position.z);

    // Sample the same ephemeris around one full revolution. This makes each
    // orbit a genuinely 3D path in the same coordinate frame as its planet.
    const period=orbitalPeriods[o.name]||365.256,segments=220,points=[];
    for(let j=0;j<=segments;j++){
     const sampleDate=new Date(date.getTime()+(period*j/segments)*86400000);
     points.push(toDisplay(Astronomy.HelioVector(o.name,sampleDate)));
    }
    // Anchor the first orbit vertex to the exact current planet position.
    points[0]=o.m.position.clone();
    o.orbitGeo.setFromPoints(points);
    o.orbitGeo.computeBoundingSphere();
   }catch(err){console.warn('Could not update '+o.name+' position/orbit',err)}
  });
  const stamp=date.toLocaleString();
  const coords=`Observer: ${Number($('lat').value).toFixed(4)}°, ${Number($('lon').value).toFixed(4)}°`;
  $('positionStatus').textContent=`Calculated ${stamp} • Observer ${coords} • Heliocentric directions shown; distances compressed and sizes not to scale.`;
 };
  const beltGeo=new T.BufferGeometry(),belt=[];for(let i=0;i<1700;i++){const a=Math.random()*Math.PI*2,r=23+Math.random()*3.4,y=(Math.random()-.5)*.75;belt.push(Math.cos(a)*r,y,Math.sin(a)*r)}beltGeo.setAttribute('position',new T.Float32BufferAttribute(belt,3));sc.add(new T.Points(beltGeo,new T.PointsMaterial({color:0xb7a68e,size:.24,transparent:true,opacity:.55})));
 let yaw=.18,tilt=.40,dist=80,from=null,travel=0,autoRotate=true;$('in3').onclick=()=>dist=Math.max(35,dist/1.22);$('out3').onclick=()=>dist=Math.min(260,dist*1.22);
 el.onpointerdown=e=>{vy=vt=0;from=[e.clientX,e.clientY];travel=0;el.setPointerCapture(e.pointerId)};el.onpointermove=e=>{if(!from)return;const dx=e.clientX-from[0],dy=e.clientY-from[1];travel+=Math.abs(dx)+Math.abs(dy);vy=-dx*.005;vt=dy*.005;yaw+=vy;tilt=Math.min(1.48,Math.max(.08,tilt+vt));autoRotate=false;from=[e.clientX,e.clientY]};el.onpointerup=e=>{if(!from)return;from=null;if(travel>8)return;const b=el.getBoundingClientRect(),ray=new T.Raycaster();ray.setFromCamera(new T.Vector2((e.clientX-b.left)/b.width*2-1,1-(e.clientY-b.top)/b.height*2),cam);const hit=ray.intersectObjects(P.map(o=>o.m))[0];if(hit){fly(hit.object.name)}};el.onpointercancel=()=>from=null;el.addEventListener('wheel',e=>{e.preventDefault();dist=Math.min(260,Math.max(35,dist*(e.deltaY>0?1.1:1/1.1)))},{passive:false});
 $('sol').hidden=true;$('mode').onclick=()=>{const flat=el.hidden;el.hidden=!flat;$('sol').hidden=flat;$('mode').textContent=flat?'Show 2D view':'Show 3D view'};
 // Time travel, fly-to and view toggles
 let sim=null,speed=0,focus=null,gview=false;
 const aim=new T.Vector3(),origin=new T.Vector3();let camD=matchMedia('(prefers-reduced-motion:reduce)').matches?dist:750,ease=.02;
 const panel=document.createElement('div');
 panel.innerHTML='<div class="controls" style="margin:8px 0"><button data-s="1">1 day/s</button><button data-s="30">1 month/s</button><button data-s="365">1 year/s</button><button data-s="0">Pause</button><button id="tBack">Back to selected date</button><b id="tDate"></b></div><div class="controls" style="margin:8px 0"><button id="flyReset">Reset view</button><button id="tLab">Labels</button><button id="tOrb">Orbits</button><button id="tBelt">Asteroid belt</button></div><div id="flyPicks" class="controls" style="margin:8px 0"><small>Fly to:</small></div><section id="card" hidden></section>';
 $('sol').after(panel);el.before($('planetTimeline'));
 const live=$('livePositions'),holder=live.parentElement;document.querySelector('header .controls').append(live);holder.remove();
 live.addEventListener('click',()=>{if(liveClock)$('now').click()});
 const box=document.createElement('div'),fs=document.createElement('button');box.id='box3';fs.type='button';fs.textContent='Full screen';el.before(box);box.append(el,fs);
 const label=()=>fs.textContent=document.fullscreenElement===box||box.classList.contains('full')?'Exit full screen':'Full screen';
 const fake=on=>{box.classList.toggle('full',on);label()};
 fs.onclick=()=>{if(document.fullscreenElement)document.exitFullscreen();else if(box.classList.contains('full'))fake(false);else if(box.requestFullscreen)box.requestFullscreen().catch(()=>fake(true));else fake(true)};
 document.addEventListener('fullscreenchange',label);document.addEventListener('keydown',e=>{if(e.key==='Escape'&&box.classList.contains('full'))fake(false)});

 panel.className='deck';panel.prepend($('bar3'));
 const boxes=[...panel.querySelectorAll('.controls')];
 ['View','Time travel','Show or hide','Fly to a planet'].forEach((t,i)=>{boxes[i].dataset.title=t;boxes[i].style.margin='0'});
 boxes[3].querySelector('small').remove();
 ['tLab','tOrb','tBelt'].forEach(id=>{$(id).className='on';$(id).addEventListener('click',()=>$(id).classList.toggle('on'))});
 const place=d=>P.forEach(o=>{const v=Astronomy.HelioVector(o.name,d),e=23.4392911*Math.PI/180,y=v.y*Math.cos(e)+v.z*Math.sin(e),z=-v.y*Math.sin(e)+v.z*Math.cos(e),m=Math.hypot(v.x,y,z),r=(7+Math.log1p(m)*13)/m;o.m.position.set(v.x*r,z*r,y*r);o.label.position.set(v.x*r,z*r+o.size+2,y*r)});
 const card=()=>{if(!focus)return;const d=sim||date,n=focus.name||focus.m.name,v=Astronomy.HelioVector(n,d),E=Astronomy.HelioVector('Earth',d),sun=Math.hypot(v.x,v.y,v.z),away=Math.hypot(v.x-E.x,v.y-E.y,v.z-E.z),moons=totals[n][0],ec=Astronomy.Ecliptic(v);
  $('card').innerHTML='<h2>'+n+'</h2><dl><dt>Ecliptic longitude (from Sun)</dt><dd>'+ec.elon.toFixed(2)+'°</dd><dt>Ecliptic latitude (from Sun)</dt><dd>'+(Math.abs(ec.elat)<.005?0:ec.elat).toFixed(2)+'°</dd><dt>From the Sun</dt><dd>'+sun.toFixed(2)+' AU</dd>'+(n==='Earth'?'':'<dt>From Earth</dt><dd>'+away.toFixed(2)+' AU</dd><dt>Light reaches Earth in</dt><dd>'+(away*8.317).toFixed(1)+' minutes</dd>')+'<dt>Known moons</dt><dd>'+moons+'</dd></dl><small>1 AU is the average Earth to Sun distance.</small>'};
 const fly=n=>{gview=false;focus=P.find(o=>o.m.name===n);autoRotate=false;planet=n;drawMoon();$('card').hidden=false;card()};
 P.forEach(o=>{const b=document.createElement('button');b.textContent=o.m.name;b.onclick=()=>fly(o.m.name);$('flyPicks').append(b)});
 const showDate=()=>$('tDate').textContent=sim?'Showing '+sim.toLocaleDateString([],{day:'numeric',month:'short',year:'numeric'}):'';
 const stop=()=>{sim=null;speed=0;showDate()};
 panel.querySelectorAll('[data-s]').forEach(b=>b.onclick=()=>{speed=+b.dataset.s;if(speed&&!sim)sim=new Date(date)});
 const base=update3DPositions;
 update3DPositions=()=>{base();if(sim)place(sim);card()};
 $('timelineSlider').addEventListener('input',()=>{stop();update3DPositions()});
 $('tBack').onclick=()=>{stop();update3DPositions()};
 $('when').addEventListener('change',()=>{stop();update3DPositions()});
 $('now').addEventListener('click',()=>{stop();update3DPositions()});
 $('flyReset').onclick=()=>{focus=null;$('card').hidden=true;yaw=.18;tilt=.4;dist=80;autoRotate=true};
 let lab=true,orb=true,belt3=true;
 $('tLab').onclick=()=>{lab=!lab;P.forEach(o=>o.label.visible=lab)};
 $('tOrb').onclick=()=>{orb=!orb;sys.children.forEach(c=>{if(P.some(o=>o.orbitGeo===c.geometry))c.visible=orb})};
 $('tBelt').onclick=()=>{belt3=!belt3;sys.children.find(c=>c.geometry===beltGeo).visible=belt3};
 // The Sun's galactic motion, drawn with real galactic axis directions (ecliptic frame)
 const dir=(l,b)=>{l*=Math.PI/180;b*=Math.PI/180;return[Math.cos(b)*Math.cos(l),Math.cos(b)*Math.sin(l),Math.sin(b)]};
 const gx=dir(266.84,-5.54),gz=dir(180.02,29.81),gy=[gz[1]*gx[2]-gz[2]*gx[1],gz[2]*gx[0]-gz[0]*gx[2],gz[0]*gx[1]-gz[1]*gx[0]];
 const galaxy=new T.Group();sc.add(galaxy);
 [[gx,0xff7a7a,'X: galactic centre'],[gy,0x7affb0,'Y: Sun’s motion'],[gz,0x7ab8ff,'Z: galactic north']].forEach(([v,color,text])=>{
  const way=new T.Vector3(v[0],v[2],v[1]).normalize();galaxy.add(new T.ArrowHelper(way,origin,34,color,3,1.6));
  const cv=document.createElement('canvas');cv.width=512;cv.height=64;const g=cv.getContext('2d');g.font='32px sans-serif';g.textAlign='center';g.fillStyle='#'+color.toString(16).padStart(6,'0');g.fillText(text,256,42);
  const sp=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(cv),transparent:true,depthTest:false}));sp.scale.set(18,2.25,1);sp.position.copy(way).multiplyScalar(37);galaxy.add(sp)});
 const gCard=document.createElement('section');gCard.style.gridColumn='1/-1';panel.append(gCard);
 const gShow=()=>{let sky='';if(window.Astronomy&&obs){const h=Astronomy.Horizon(date,obs,17.761,-29.01,'normal');sky='<dt>Galactic centre in your sky</dt><dd>Altitude '+h.altitude.toFixed(1)+'°, azimuth '+h.azimuth.toFixed(1)+'°</dd>'}
  gCard.innerHTML='<h2>Sun and Solar System in the Milky Way</h2><dl><dt>Distance from galactic centre</dt><dd>About 26,000 light years</dd><dt>Orbital speed</dt><dd>About 230 km/s</dd><dt>One orbit</dt><dd>About 230 million years</dd><dt>Orbit longitude</dt><dd>0° (today is our reference)</dd><dt>Latitude from galactic centre</dt><dd>About 0.14° above the disc</dd>'+sky+'</dl>'};
 const gBtn=document.createElement('button');gBtn.textContent='Galaxy axes';gBtn.className='on';boxes[2].append(gBtn);
 gBtn.onclick=()=>{galaxy.visible=!galaxy.visible;gCard.hidden=!galaxy.visible;gBtn.classList.toggle('on')};
 const prev=update3DPositions;update3DPositions=()=>{prev();gShow()};
 // Milky Way (artistic) and the Sun's marked orbit around its centre. Not to scale.
 const GR=130,V=a=>new T.Vector3(a[0],a[2],a[1]).normalize(),X=V(gx),Y=V(gy),Z=V(gz),C=X.clone().multiplyScalar(GR);
 const at=(r,a,h=0)=>C.clone().addScaledVector(X,-r*Math.cos(a)).addScaledVector(Y,r*Math.sin(a)).addScaledVector(Z,h);
 const path=a=>at(GR,a,11*(Math.sin(3.29*a+.234)-Math.sin(.234))),arc=day=>day*60/365/GR; // one shared curve for the ring, Sun and tail
 const mp=[],mc=[],warm=new T.Color(0xffd27a),cool=new T.Color(0x38c8ff),pink=new T.Color(0xff5fae),violet=new T.Color(0x8b6cff),hue=r=>{const t=Math.max(0,Math.min(2.999,(r-65)/55)),i=Math.floor(t),p=[warm,pink,violet,cool];return p[i].clone().lerp(p[i+1],t-i)},jit=()=>(Math.random()-.5)*Math.random();
 // Barred spiral after NASA/Spitzer picture; 1 unit is about 200 light years
 const put=(r,a,h,k)=>{const q=at(r,a,h);mp.push(q.x,q.y,q.z);mc.push(k.r,k.g,k.b)};
 for(let i=0;i<3500;i++){const u=jit()*150,v=jit()*44,t=.49;put(Math.hypot(u,v),t+Math.atan2(v,u),jit()*20,warm)}
 // [start angle at bar radius, star count]: Scutum-Centaurus, Perseus (major), Sagittarius, Norma (minor)
 [[.49,3800],[3.63,3800],[1.58,1400],[4.72,1400]].forEach(([a0,n])=>{for(let i=0;i<n;i++){const r=75+Math.random()*175;put(r+jit()*16,a0-4.7*Math.log(r/75)+jit()*.22,jit()*7,Math.random()<.04?pink:hue(r))}});
 for(let i=0;i<700;i++){const a=-.4+Math.random()*.8;put(130-a*28+jit()*12,a,jit()*6,cool)} // Orion Spur
 const mg=new T.BufferGeometry();mg.setAttribute('position',new T.Float32BufferAttribute(mp,3));mg.setAttribute('color',new T.Float32BufferAttribute(mc,3));
 const dot=(()=>{const cv=document.createElement('canvas');cv.width=cv.height=64;const x=cv.getContext('2d'),q=x.createRadialGradient(32,32,0,32,32,32);q.addColorStop(0,'rgba(255,255,255,1)');q.addColorStop(.35,'rgba(255,255,255,.55)');q.addColorStop(1,'rgba(255,255,255,0)');x.fillStyle=q;x.fillRect(0,0,64,64);return new T.CanvasTexture(cv)})();
 const soft=(geo,size,opacity)=>{const m=new T.PointsMaterial({size,map:dot,vertexColors:true,transparent:true,opacity,blending:T.AdditiveBlending,depthWrite:false,fog:false});galaxy.add(new T.Points(geo,m));return m};
 soft(mg,2,.7);
 const np=[],nc=[];for(let i=0;i<mp.length;i+=3*9){np.push(mp[i],mp[i+1],mp[i+2]);nc.push(mc[i],mc[i+1],mc[i+2])}
 const ng=new T.BufferGeometry();ng.setAttribute('position',new T.Float32BufferAttribute(np,3));ng.setAttribute('color',new T.Float32BufferAttribute(nc,3));
 const neb=soft(ng,22,.045);
 const core=new T.Sprite(new T.SpriteMaterial({map:glowMap,blending:T.AdditiveBlending,depthWrite:false,fog:false}));core.position.copy(C);core.scale.set(55,55,1);galaxy.add(core);
 galaxy.add(new T.Line(new T.BufferGeometry().setFromPoints(Array.from({length:361},(_,i)=>{const a=i*Math.PI/180;return at(GR,a,11*(Math.sin(3.29*a+.234)-Math.sin(.234)))})),new T.LineBasicMaterial({color:0xffc94d,transparent:true,opacity:.35,fog:false})));
 [.5,1.7,2.9,4.1,5.3].forEach(a=>{const way=at(GR,a+.01).sub(at(GR,a)).normalize();way});
 const mark=(text,pos)=>{const cv=document.createElement('canvas');cv.width=768;cv.height=64;const g=cv.getContext('2d');g.font='32px sans-serif';g.textAlign='center';g.fillStyle='#ffe3a0';g.fillText(text,384,42);const sp=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(cv),transparent:true,depthTest:false,fog:false}));sp.scale.set(96,8,1);sp.position.copy(pos);galaxy.add(sp)};
 mark('Milky Way centre',C.clone().addScaledVector(Z,18));
 const mw=document.createElement('button');mw.textContent='Milky Way view';boxes[0].append(mw);
 mw.onclick=()=>{gview=true;focus=null;$('card').hidden=true;autoRotate=false;dist=80;tilt=.9;galaxy.visible=true;gCard.hidden=false;gBtn.classList.add('on')};
 $('flyReset').addEventListener('click',()=>gview=false);
 // Timeline: the Sun advances along its galactic path, so the inner planets trace spirals
 const trail=new T.Group();sc.add(trail);const note=document.createElement('p');$('planetTimeline').append(note);
 const trails=()=>{trail.children.forEach(o=>o.geometry.dispose());trail.clear();
  const off=+$('timelineSlider').value;
  note.textContent=off?'Over these '+Math.abs(off)+' days the Sun travels about '+(Math.abs(off)*.01987).toFixed(2)+' billion km ('+(Math.abs(off)*.1328).toFixed(1)+' AU) around the galaxy, only '+(Math.abs(off)*.0154).toFixed(2)+' thousandths of an arcsecond of its orbit. The spiral trails are drawn compressed.':'Move the slider to see the Sun travel and the planets trace spirals.';
  if(!off||!window.Astronomy)return;
  const N=Math.max(2,Math.abs(off)),e=23.4392911*Math.PI/180;
  [['Sun',0xffc94d],['Mercury',0xd9c8aa],['Venus',0xfff0c2],['Earth',0x4db4ff],['Mars',0xff7a55],['Jupiter',0xf5d5a5],['Saturn',0xf4dfaa],['Uranus',0x8fe3e8],['Neptune',0x6f8cff]].forEach(([n,color])=>{
   const pts=[];for(let i=0;i<=N;i++){const day=off*i/N,q=path(arc(day)).sub(path(arc(off)));
    if(n!=='Sun'){const d=new Date(timelineAnchor);d.setTime(d.getTime()+day*864e5);const v=Astronomy.HelioVector(n,d),y=v.y*Math.cos(e)+v.z*Math.sin(e),z=-v.y*Math.sin(e)+v.z*Math.cos(e),m=Math.hypot(v.x,y,z),r=(7+Math.log1p(m)*13)/m;q.add(new T.Vector3(v.x*r,z*r,y*r))}
    pts.push(q)}
   trail.add(new T.Line(new T.BufferGeometry().setFromPoints(pts),new T.LineBasicMaterial({color})))});
 };
 const prev2=update3DPositions;update3DPositions=()=>{prev2();trail.visible=!gview;trails()};
 mw.addEventListener('click',()=>trail.visible=false);
 $('flyReset').addEventListener('click',()=>trail.visible=true);
 // Full spirals: three revolutions of every planet (schematic spacing)
 const spirals=new T.Group();spirals.visible=false;sc.add(spirals);
 const rider=new T.Sprite(new T.SpriteMaterial({map:glowMap,blending:T.AdditiveBlending,depthWrite:false,depthTest:false,fog:false}));rider.scale.set(22,22,1);galaxy.add(rider);
 const buildSpirals=()=>{spirals.children.forEach(o=>o.geometry.dispose());spirals.clear();if(!window.Astronomy)return;
  const e=23.4392911*Math.PI/180,days=[87.97,224.7,365.26,686.98,4332.6,10759,30688,60182],cols=[0xd9c8aa,0xfff0c2,0x4db4ff,0xff7a55,0xf5d5a5,0xf4dfaa,0x8fe3e8,0x6f8cff],ref=sim||date;
  P.forEach((o,i)=>{const pts=[];for(let j=0;j<=360;j++){const turns=j/120,v=Astronomy.HelioVector(o.name,new Date(ref.getTime()-turns*days[i]*864e5)),y=v.y*Math.cos(e)+v.z*Math.sin(e),z=-v.y*Math.sin(e)+v.z*Math.cos(e),m=Math.hypot(v.x,y,z),r=(7+Math.log1p(m)*13)/m;pts.push(new T.Vector3(v.x*r,z*r,y*r).addScaledVector(Y,-turns*32))}
   spirals.add(new T.Line(new T.BufferGeometry().setFromPoints(pts),new T.LineBasicMaterial({color:cols[i]})))});
  spirals.add(new T.Line(new T.BufferGeometry().setFromPoints([Y.clone().multiplyScalar(-104),Y.clone().multiplyScalar(20)]),new T.LineBasicMaterial({color:0x7ee8ff})));
  const tip=new T.Mesh(new T.ConeGeometry(1.1,4,24),new T.MeshBasicMaterial({color:0x7ee8ff}));tip.position.copy(Y).multiplyScalar(22);tip.quaternion.setFromUnitVectors(new T.Vector3(0,1,0),Y);spirals.add(tip)};
 const sp=document.createElement('button');sp.textContent='Full spirals';
 sp.onclick=()=>{spirals.visible=!spirals.visible;sp.classList.toggle('on');if(spirals.visible){buildSpirals();gview=false;focus=null;$('card').hidden=true;autoRotate=false;dist=150}};
 // Time travel wake: grows from the starting date. All planets share one forward scale (compressed).
 const wake=new T.Group();wake.visible=false;sc.add(wake);
 const YR=365.25*864e5,K=32,MAX=12000,STEP=2*864e5,ECL=23.4392911*Math.PI/180;
 let t0=null,last=0,n=0,galY=0,galS=0;
 const line=(color,len)=>{const g=new T.BufferGeometry();g.setAttribute('position',new T.BufferAttribute(new Float32Array(len*3),3));g.setDrawRange(0,0);const l=new T.Line(g,new T.LineBasicMaterial({color}));l.frustumCulled=false;wake.add(l);return g};
 const paths=[0xd9c8aa,0xfff0c2,0x4db4ff,0xff7a55,0xf5d5a5,0xf4dfaa,0x8fe3e8,0x6f8cff].map(c=>line(c,MAX)),axis=line(0x7ee8ff,2);
 wake.add(new T.Mesh(new T.SphereGeometry(1.2,24,16),new T.MeshBasicMaterial({color:0x7ee8ff})));
 const sample=t=>{const d=new Date(t),f=K*(t-t0)/YR;P.forEach((o,i)=>{const v=Astronomy.HelioVector(o.name,d),y=v.y*Math.cos(ECL)+v.z*Math.sin(ECL),z=-v.y*Math.sin(ECL)+v.z*Math.cos(ECL),m=Math.hypot(v.x,y,z),r=(7+Math.log1p(m)*13)/m;paths[i].attributes.position.setXYZ(n,v.x*r+Y.x*f,z*r+Y.y*f,y*r+Y.z*f)});n++;last=t};
 const begin=t=>{t0=t;n=0;sample(t)};
 const grow=()=>{const now=sim.getTime();if(t0===null||now<t0)begin(now);while(now-last>=STEP){if(n>=MAX){begin(now);break}sample(last+STEP)}
  const f=K*(now-t0)/YR;wake.position.copy(sys.position).addScaledVector(Y,-f);
  paths.forEach(g=>{g.setDrawRange(0,n);g.attributes.position.needsUpdate=true});
  axis.attributes.position.setXYZ(1,Y.x*f,Y.y*f,Y.z*f);axis.attributes.position.needsUpdate=true;axis.setDrawRange(0,2)};
 const clear=()=>{t0=null;galY=galS=0};
 panel.querySelectorAll('[data-s]').forEach(b=>b.addEventListener('click',()=>{if(+b.dataset.s){galY=galS=0;gview=false;focus=null;$('card').hidden=true;autoRotate=false;dist=150;spirals.visible=false;sp.classList.remove('on')}else galS=0}));
 [$('tBack'),$('flyReset'),$('now')].forEach(b=>b.addEventListener('click',clear));$('when').addEventListener('change',clear);$('timelineSlider').addEventListener('input',clear);
 // Galaxy-scale time: one real orbit takes about 230 million years
 [1,10].forEach(m=>{const b=document.createElement('button');b.textContent=m+' million years/s';b.onclick=()=>{stop();mw.click();galS=m*1e6};$('tBack').before(b)});
 // Move the whole Solar System (Sun and planets) around the galactic centre
 const sys=new T.Group(),axes=new T.Group();
 galaxy.children.filter(o=>(o instanceof T.ArrowHelper&&o.position.length()<1)||(o.isSprite&&o.scale.x===18)).forEach(o=>axes.add(o));
 sc.children.slice().forEach(o=>{if(o!==galaxy&&o.geometry!==sg&&!o.isAmbientLight&&!o.isDirectionalLight)sys.add(o)});
 sys.add(axes);sc.add(sys);
 let lapA=0,moving=true;const step=new T.Vector3();
 mark('SUN (moving)',Z.clone().multiplyScalar(16));const sunTag=galaxy.children[galaxy.children.length-1];
 $('timelineSlider').addEventListener('input',()=>{autoRotate=false;gview=false;focus=null;$('card').hidden=true;trail.visible=true});
 $('flyReset').addEventListener('click',()=>{$('timelineSlider').value=0;$('timelineSlider').dispatchEvent(new Event('input'));autoRotate=true});
 const galBtn=gBtn.onclick;gBtn.onclick=()=>{galBtn();axes.visible=galaxy.visible};
 mw.addEventListener('click',()=>axes.visible=true);
 let tick=0;
 sc.children.forEach(o=>{if(o.geometry===sg){Object.assign(o.material,{map:dot,size:1.8,opacity:.75,depthWrite:false,fog:false});o.material.needsUpdate=true}});
 const bp=[],bc=[];for(let i=0;i<110;i++){const q=new T.Vector3(Math.random()-.5,Math.random()-.5,Math.random()-.5).normalize().multiplyScalar(500+Math.random()*350),k=new T.Color([0xffffff,0x9fd4ff,0xffdca8,0xc9b6ff][i%4]);bp.push(q.x,q.y,q.z);bc.push(k.r,k.g,k.b)}
 const bg=new T.BufferGeometry();bg.setAttribute('position',new T.Float32BufferAttribute(bp,3));bg.setAttribute('color',new T.Float32BufferAttribute(bc,3));
 sc.add(new T.Points(bg,new T.PointsMaterial({size:6,map:dot,vertexColors:true,transparent:true,depthWrite:false,blending:T.AdditiveBlending,fog:false})));
 let inV=true;new IntersectionObserver(e=>inV=e[0].isIntersecting).observe(el);let ink=1,spun=false;const up=new T.Vector3(0,1,0);const clock=new T.Clock();(function loop(){requestAnimationFrame(loop);if(!inV||document.hidden)return;const w=el.clientWidth,h=el.clientHeight;if(!w||!h)return;const dt=Math.min(clock.getDelta(),.05);if(!from){yaw+=vy;tilt=Math.min(1.48,Math.max(.08,tilt+vt));vy*=.9;vt*=.9}ink+=((from?0:1)-ink)*.15;galaxy.children.forEach(o=>{if(o.isSprite&&o.scale.x===96)o.material.opacity=ink});neb.opacity=.045*Math.min(1,Math.max(.15,(camD-100)/350));if(autoRotate)yaw+=dt*.035;P.forEach(o=>{o.m.rotation.y+=dt*.12});sun.rotation.y=((sim||date).getTime()/864e5/25.38)*6.283+clock.elapsedTime*.1;const slid=+$('timelineSlider').value;galY+=galS*dt;const years=galY+(sim?(sim-date)/YR:slid/365.25);sys.position.copy(path(years/230e6*2*Math.PI));rider.visible=sunTag.visible=gview;rider.position.copy(sys.position);sunTag.position.copy(sys.position).addScaledVector(Z,16);if(galY)$('tDate').textContent=(galY/1e6).toFixed(0)+' million years from now, '+(galY/230e6).toFixed(2)+' orbits';if(speed&&sim){sim=new Date(sim.getTime()+speed*dt*864e5);if(sim.getUTCFullYear()>2100||sim.getUTCFullYear()<1900)speed=0;place(sim);showDate();if((tick+=dt)>.25){tick=0;card()}}ren.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();const want=focus?focus.size*11*dist/80:(gview?650*dist/80:dist*(1+Math.abs(slid)/600))*Math.max(1,1.2/cam.aspect);ease+=(.08-ease)*.012;camD+=(want-camD)*ease;aim.lerp(focus?step.copy(sys.position).add(focus.m.position):gview?C:step.copy(sys.position).multiplyScalar(.5),.1);const d=camD;cam.position.set(d*Math.cos(tilt)*Math.sin(yaw),d*Math.sin(tilt),d*Math.cos(tilt)*Math.cos(yaw));cam.position.add(aim);cam.lookAt(aim);P.forEach(o=>o.label.visible=lab&&!gview);sys.children.forEach(c=>{if(P.some(o=>o.orbitGeo===c.geometry))c.visible=orb&&(!gview||galY>0)});axes.visible=galaxy.visible&&!gview;if(galY>0){spun=true;P.forEach(o=>{if(galS)o.m.position.applyAxisAngle(up,-2.5*15/o.r*dt);o.m.scale.setScalar(gview?2.5:1)});rider.scale.set(11,11,1)}else if(spun){spun=false;P.forEach(o=>o.m.scale.setScalar(1));rider.scale.set(22,22,1);place(sim||date)}wake.visible=!!sim&&!gview;if(sim&&window.Astronomy)grow();if(wake.visible)trail.visible=false;ren.render(sc,cam)})();
}catch(e){$('s3').hidden=true;$('bar3').hidden=true;$('sol').hidden=false;console.error('3D explorer could not start:',e)}
syncExplorerLocation();
setNow();
update3DPositions();
</script>
<div id="deep" hidden style="padding:16px 20px">
<style>
#dList{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}#dGrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,380px),1fr));gap:12px}
#dImg{width:100%;height:380px;object-fit:contain;background:#000;border-radius:8px;display:block}
#dView{width:100%;height:380px;aspect-ratio:auto;background:#02040b;border-radius:8px;filter:none}
#dThumbs{display:flex;gap:8px;overflow-x:auto;margin-top:8px}#dThumbs button{padding:0;flex:none}#dThumbs img{width:90px;height:64px;object-fit:cover;display:block;border-radius:5px}
#warp{position:fixed;inset:0;width:100%;height:100%;max-height:none;z-index:30;background:#02040b;filter:none}
</style>
<h2>Deep Space</h2><p>Pick an object beyond our Solar System.</p>
<div id="dList"></div>
<button id="dGo" hidden>Travel deeper into space</button>
<div id="dGrid" style="margin-top:12px">
<section><h2>Images</h2><img id="dImg" alt="" referrerpolicy="no-referrer"><small id="dCredit"></small><div id="dThumbs"></div><p><a id="dLink" target="_blank" rel="noopener" style="color:#8fc7ff">Images not showing? View them on NASA’s website</a></p></section>
<section><h2>Illustrated 3D view</h2><canvas id="dView" aria-label="Illustrated view, drag to rotate"></canvas><button id="dIn">Zoom in</button> <button id="dOut">Zoom out</button> <small>Drag to rotate. Not to scale.</small></section>
</div>
<section id="dInfo" aria-live="polite" style="margin-top:12px"></section>
<section id="voyager" style="margin-top:12px">
<h2>Voyager 1: our farthest spacecraft</h2>
<style>#voyager .tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:8px;margin:8px 0}#voyager .tiles div{border:1px solid #2a4580;border-radius:10px;padding:10px;background:#07102a;color:var(--dim)}#voyager .tiles b{display:block;font-size:22px;color:#ffd878}</style>
<div class="tiles"><div><b>1977</b>year launched</div><div><b>1 light-day</b>from Earth<small style="display:block">1 light-day is about 25.9 billion km</small></div><div><b>61,000 km/h</b>leaving the Sun</div><div><b id="vTrip">0 km</b>flown away since you opened this</div></div>
<p><button id="vShip" class="on">Spacecraft</button> <button id="vMap">Journey map</button> <button id="vSig">Send a signal</button> <button id="vIn">Zoom in</button> <button id="vOut">Zoom out</button></p>
<canvas id="v3" aria-label="3D Voyager 1, drag to rotate" style="width:100%;height:460px;aspect-ratio:auto;background:#02040b;border-radius:8px;filter:none"></canvas>
<div id="vParts" class="controls" style="margin:8px 0"></div>
<div id="vTime" hidden style="margin:8px 0"><button id="vPlay">Play journey</button><input id="vYear" type="range" min="1977.68" max="2026.9" step="0.01" value="2026.9" aria-label="Journey year" style="width:100%;accent-color:#ffd060;padding:0"></div>
<p id="vSay" aria-live="polite" style="min-height:3.2em;color:#ffe3a0">Tap a part to explore it.</p>
<small>Drag to rotate. Simplified model; map distances are compressed and the path is schematic.</small>
<dl style="margin-top:10px">
<dt>Launched</dt><dd>5 September 1977, from Cape Canaveral (<span id="vDays"></span> days ago)</dd>
<dt>Where it is</dt><dd>Interstellar space, toward the constellation Ophiuchus</dd>
<dt>Distance</dt><dd>One light-day from Earth (about 25.9 billion km), reached 18 November 2026</dd>
<dt>Speed</dt><dd>About 61,000 km/h away from the Sun</dd>
<dt>Jupiter flyby</dt><dd>5 March 1979. Found active volcanoes on the moon Io</dd>
<dt>Saturn flyby</dt><dd>12 November 1980. Close pass of the moon Titan</dd>
<dt>Pale Blue Dot</dt><dd>14 February 1990. Its famous photo of Earth</dd>
<dt>Left the heliosphere</dt><dd>August 2012, first spacecraft in interstellar space</dd>
<dt>On board</dt><dd>The Golden Record, with sounds and pictures from Earth</dd>
<dt>Status, 11 December 2026</dt><dd>Data stopped on 14 November. Engineering data returned on 8 December; science data is still paused.</dd>
</dl>
</section>
</div>
<canvas id="warp" hidden></canvas>
<script>
(()=>{const q=id=>document.getElementById(id);
// name, light-years, size, type, constellation, facts, image file, credit, shape (ordered nearest first)
const O=[
['TRAPPIST-1','About 40','Star about 12% of the Sun’s width; all planets orbit closer than Mercury does to the Sun','Red dwarf with seven known planets','Aquarius',['Its planets are all roughly Earth-sized.','Several orbit where temperatures could allow liquid water, though that does not show any has it.'],'','No telescope has photographed these planets, so only an illustration is shown.','system'],
['Orion Nebula','About 1,350','About 24 light-years across','Star-forming nebula (M42)','Orion',['You can see it with the naked eye in Orion’s sword.','Young hot stars make its gas glow.'],'Orion Nebula - Hubble 2006 mosaic 18000.jpg','NASA, ESA, M. Robberto and the Hubble Orion Treasury Team','cloud'],
['Crab Nebula','About 6,500','About 11 light-years across','Supernova remnant (M1)','Taurus',['People recorded the explosion in the year 1054.','A neutron star at its centre spins about 30 times a second.'],'Crab Nebula.jpg','NASA, ESA, J. Hester and A. Loll (Hubble)','shell'],
['Pillars of Creation','About 6,500','Tallest pillar is about 4 to 5 light-years','Columns of gas and dust in the Eagle Nebula','Serpens',['New stars are forming inside the dense tips.','Radiation from nearby stars is slowly wearing the pillars away.'],'Pillars of creation 2014 HST WFC3-UVIS full-res denoised.jpg','NASA, ESA and the Hubble Heritage Team','pillars'],
['Sagittarius A*','About 27,000','Event horizon about 24 million km across','Supermassive black hole','Sagittarius',['It has about 4 million times the Sun’s mass.','Its first image was released in 2022.'],'EHT Saggitarius A black hole.tif','EHT Collaboration (radio image)','hole'],
['Andromeda Galaxy','About 2.5 million','Roughly 220,000 light-years across (estimates vary)','Spiral galaxy (M31)','Andromeda',['It is the nearest major galaxy to the Milky Way.','The light you see left it about 2.5 million years ago.'],'Andromeda Galaxy (with h-alpha).jpg','Adam Evans, CC BY 2.0','spiral']];
const cv=q('dView'),g=cv.getContext('2d');let cur=0,pts=[],yaw=0,pitch=.5,zoom=1,from=null;
const R=()=>Math.random()-.5,TAU=2*Math.PI;
function build(k){pts=[];const add=(x,y,z,c,s,a=.5,solid)=>pts.push({x,y,z,c,s,a,solid});
 const G=()=>(R()+R()+R())*.8,rnd=Math.random,pick=a=>a[rnd()*a.length|0];
 for(let i=0;i<260;i++)add(R()*5,R()*4,R()*3,pick(['#ffffff','#a8d0ff','#ffd9a8']),.008+rnd()*.012,.7);
 const clump=(n,x,y,z,r,cols,s,a,solid)=>{for(let i=0;i<n;i++)add(x+G()*r,y+G()*r,z+G()*r,pick(cols),s*(.5+rnd()),a,solid)};
 if(k==='spiral'){for(let i=0;i<2600;i++){const r=.08+rnd()*1.25,t=Math.log(r*8)*2.6+(i%2)*Math.PI+R()*.9,x=r*Math.cos(t),z=r*Math.sin(t);add(x,R()*.05,z,r<.4?pick(['#ffe0b0','#d9b090']):pick(['#7fa8ff','#b8d0ff','#8a6a9a','#ff7fa8']),i%7?.025:.13,i%7?.7:.12)}clump(90,0,0,0,.16,['#fff0cc','#ffcf8a'],.16,.14)}
 else if(k==='cloud'){[['#ff5f8f',0,0,.4],['#ff9a6a',.35,.15,.3],['#7a5cff',-.5,-.2,.35],['#3fc8d8',.1,-.35,.3],['#c0407a',.6,.4,.35],['#8a3050',-.35,.45,.3]].forEach(([c,x,y,r])=>{for(let j=0;j<7;j++)clump(45,x+G()*r,y+G()*r,G()*.3,r*.35,[c],.15,.09)});clump(80,0,0,0,.13,['#fff6e0','#ffe0b0'],.1,.2);clump(60,0,0,0,.2,['#ffffff'],.025,1)}
 else if(k==='shell'){clump(350,0,0,0,.42,['#5fb8ff','#9fe8ff','#7080ff'],.17,.08);for(let j=0;j<90;j++){const a=rnd()*TAU,v=R()*2,w=Math.sqrt(1-v*v);let x=w*Math.cos(a),y=v*.7,z=w*Math.sin(a)*.8;const c=pick(['#ff7a3c','#ffb347','#8fe07a','#ff4f4f']),r=.65+rnd()*.35;x*=r;y*=r;z*=r;for(let i=0;i<30;i++){x+=R()*.07;y+=R()*.07;z+=R()*.07;add(x,y,z,c,.03,.65)}}clump(8,0,0,0,.02,['#ffffff'],.07,.9)}
 else if(k==='pillars'){clump(420,0,-.2,-.5,.8,['#1f7f8f','#2a5f9f','#4fae9a'],.3,.07);[[-.55,1.9,.27],[.05,1.4,.19],[.55,.95,.14]].forEach(([px,h,w])=>{for(let i=0;i<650;i++){const u=rnd(),y=1-u*h,r=w*(1-u*.55)*(1+.25*Math.sin(u*17+px*9)),a=rnd()*TAU,q=Math.sqrt(rnd()),x=px+Math.sin(u*5+px)*.09+r*q*Math.cos(a),z=r*q*Math.sin(a);add(x,y,z,q>.8?pick(['#c98a55','#e0a870']):pick(['#4a2c22','#6b3f2c','#33221f']),.07,.75,true)}clump(25,px+Math.sin(5+px)*.09,1-h,0,.05,['#ffe6b8','#ff9f6a'],.07,.3)});clump(70,0,0,.2,.8,['#ff9a7a','#ffffff'],.02,1)}
 else if(k==='hole'){for(let i=0;i<1100;i++){const a=rnd()*TAU,r=.5+G()*.13,hot=Math.max(0,Math.cos(a*3));add(r*Math.cos(a),R()*.05,r*Math.sin(a),hot>.7?pick(['#ffe9a0','#ffc247']):pick(['#ff7a18','#c9410a','#ff9a2a']),.13,.09+hot*.1)}}
 else{clump(60,0,0,0,.09,['#ff7a45','#ffb070'],.2,.15);add(0,0,0,'#ff6a3a',.12,1,true);[.25,.34,.45,.58,.74,.92,1.18].forEach((r,j)=>{for(let i=0;i<150;i++)add(r*Math.cos(i/150*TAU),0,r*Math.sin(i/150*TAU),'#6f8fd0',.008,.6);add(r,0,0,['#d9a47a','#e8c38c','#8fd0c0','#4f90ff','#7fc7e8','#b7d8f0','#cdd6e8'][j],.045,1,true);pts[pts.length-1].orb=r})}}
const cache={};
function sprite(c,solid){const key=c+!!solid;if(cache[key])return cache[key];const e=document.createElement('canvas');e.width=e.height=64;const x=e.getContext('2d'),r=x.createRadialGradient(solid?24:32,solid?24:32,0,32,32,32);
 r.addColorStop(0,c);r.addColorStop(solid?.7:.3,c+(solid?'':'99'));r.addColorStop(1,c+'00');x.fillStyle=r;x.fillRect(0,0,64,64);return cache[key]=e}
function frame(t){requestAnimationFrame(frame);if(q('deep').hidden)return;const w=cv.clientWidth,h=cv.clientHeight;if(!w)return;if(cv.width!==w||cv.height!==h){cv.width=w;cv.height=h}g.clearRect(0,0,w,h);
 if(!from&&!matchMedia('(prefers-reduced-motion:reduce)').matches)yaw+=.002;
 const S=Math.min(w,h)*.38*zoom,cy=Math.cos(yaw),sy=Math.sin(yaw),cp=Math.cos(pitch),sp=Math.sin(pitch);
 for(const p of pts){let{x,y,z}=p;if(p.orb){const a=t*.00016/Math.pow(p.orb,1.5);x=p.orb*Math.cos(a);z=p.orb*Math.sin(a)}
  const X=x*cy-z*sy,Z=x*sy+z*cy,Y=y*cp+Z*sp,d=p.s*S*2;g.globalCompositeOperation=p.solid?'source-over':'lighter';g.globalAlpha=p.a;g.drawImage(sprite(p.c,p.solid),w/2+X*S-d/2,h/2+Y*S-d/2,d,d)}
 g.globalAlpha=1;g.globalCompositeOperation='source-over'}
const z=m=>zoom=Math.max(.4,Math.min(5,zoom*m));q('dIn').onclick=()=>z(1.25);q('dOut').onclick=()=>z(.8);
cv.addEventListener('wheel',e=>{e.preventDefault();z(e.deltaY<0?1.1:.9)},{passive:false});
cv.onpointerdown=e=>{from=[e.clientX,e.clientY];cv.setPointerCapture(e.pointerId)};cv.onpointerup=cv.onpointercancel=()=>from=null;
cv.onpointermove=e=>{if(!from)return;yaw+=(e.clientX-from[0])*.007;pitch=Math.max(-1.5,Math.min(1.5,pitch+(e.clientY-from[1])*.007));from=[e.clientX,e.clientY]};
const wm=n=>'https://commons.wikimedia.org/wiki/Special:FilePath/'+encodeURIComponent(n)+'?width=960';
const EXTRA={'TRAPPIST-1':[['PIA22093-TRAPPIST-1-PlanetLineup-20180205.jpg','Artist’s concept, NASA/JPL-Caltech'],['PIA21422 - TRAPPIST-1 Planet Lineup.jpg','Artist’s concept, NASA/JPL-Caltech']],
'Pillars of Creation':[['Pillars of Creation (NIRCam and MIRI Composite Image) (pillarsofcreation composite).jpeg','Webb: NASA, ESA, CSA, STScI (CC BY 4.0)']]};
function gallery(i){const n=O[i][0],box=q('dThumbs');box.innerHTML='';
 const add=(thumb,big,caption)=>{const b=document.createElement('button'),m=new Image();b.title=caption;m.alt=caption;m.referrerPolicy='no-referrer';m.onerror=()=>b.remove();m.src=thumb;b.append(m);b.onclick=()=>{const v=q('dImg');v.hidden=false;v.onerror=()=>{v.onerror=null;v.src=thumb};v.src=big;q('dCredit').textContent=caption};box.append(b);return b};
 if(O[i][6])add(wm(O[i][6]),wm(O[i][6]),'Image: '+O[i][7]);(EXTRA[n]||[]).forEach(([file,c])=>add(wm(file),wm(file),c));
 if(!O[i][6]&&box.firstChild)box.firstChild.click();
 fetch('https://images-api.nasa.gov/search?media_type=image&q='+encodeURIComponent(n.replace('*','')))
  .then(r=>r.json()).then(j=>{if(cur!==i)return;j.collection.items.slice(0,8).forEach(it=>{const t=it.links&&it.links[0].href;if(t)add(t,t.replace('~thumb','~medium'),'NASA Image Library: '+it.data[0].title)})}).catch(()=>{})}
function show(i){cur=i;const[n,d,size,type,con,facts,file,credit,k]=O[i],img=q('dImg');zoom=1;build(k);
 [...q('dList').children].forEach((b,j)=>b.classList.toggle('on',i===j));
 img.hidden=!file;img.alt=n;q('dCredit').textContent=file?'Image: '+credit:credit;
 img.onerror=()=>{img.hidden=true;q('dCredit').textContent='The image was blocked or could not load. Open this file directly in Chrome or Edge with internet on.'};
 if(file)img.src='https://commons.wikimedia.org/wiki/Special:FilePath/'+encodeURIComponent(file)+'?width=960';else img.removeAttribute('src');
 gallery(i);q('dLink').href='https://images.nasa.gov/search?q='+encodeURIComponent(n.replace('*',''))+'&media=image';q('dInfo').innerHTML='<h2>'+n+'</h2><dl><dt>Distance from Earth</dt><dd>'+d+' light-years</dd><dt>Size</dt><dd>'+size+'</dd><dt>Type</dt><dd>'+type+'</dd><dt>Constellation</dt><dd>'+con+'</dd></dl>'+facts.map(f=>'<p>'+f+'</p>').join('')}
O.forEach((o,i)=>{const b=document.createElement('button');b.textContent=o[0];b.onclick=()=>show(i);q('dList').append(b)});
q('dGo').onclick=()=>{const next=(cur+1)%O.length,c=q('warp');if(matchMedia('(prefers-reduced-motion:reduce)').matches)return show(next);
 c.hidden=false;const x=c.getContext('2d'),w=c.width=innerWidth,h=c.height=innerHeight,st=Array.from({length:400},()=>[Math.random()*TAU,Math.random()*Math.max(w,h)*.4+10]),t0=performance.now();
 (function go(t){const p=Math.max(0,t-t0)/1800;if(p>=1){c.hidden=true;return}x.clearRect(0,0,w,h);x.strokeStyle='#bfe0ff';
  for(const[a,r]of st){const d=r*(1+p*p*8),l=d+r*p*3;x.beginPath();x.moveTo(w/2+Math.cos(a)*d,h/2+Math.sin(a)*d);x.lineTo(w/2+Math.cos(a)*l,h/2+Math.sin(a)*l);x.stroke()}
  x.fillStyle='#fff';x.font='20px Sora,sans-serif';x.textAlign='center';x.fillText('Travelling to '+O[next][0],w/2,h/2);if(p>.5)show(next);requestAnimationFrame(go)})(t0)};
// tab
const nav=q('nav');let tab=[...nav.children].find(b=>/deep/i.test(b.textContent));if(!tab){tab=document.createElement('button');tab.textContent='Deep Space';nav.append(tab)}
[...nav.children].forEach(b=>b.addEventListener('click',()=>{const on=b===tab;q('deep').hidden=!on;if(on){[...nav.children].forEach(x=>x.className=x===b?'on':'');q('map').hidden=q('solar').hidden=true;q('soon').style.display='none';if(!q('dImg').alt)show(0)}}));
if(tab.onclick)tab.onclick=null;
[...nav.children].forEach((b,i)=>b.hidden=!(i===2||b===tab));
requestAnimationFrame(frame)})();
</script>
<script>
(()=>{const q=id=>document.getElementById(id),el=q('v3');q('vDays').textContent=Math.floor((Date.now()-Date.UTC(1977,8,5))/864e5).toLocaleString();
const jump=document.createElement('button');jump.textContent='Voyager 1';jump.onclick=()=>q('voyager').scrollIntoView({behavior:'smooth'});q('dList').after(jump);
if(!window.THREE){el.hidden=true;return}
const T=THREE,ren=new T.WebGLRenderer({canvas:el,antialias:true,alpha:true});ren.setPixelRatio(Math.min(devicePixelRatio||1,1.5));
const sc=new T.Scene(),cam=new T.PerspectiveCamera(40,1,.1,2000),ship=new T.Group(),map=new T.Group();ren.toneMapping=T.ACESFilmicToneMapping;ren.toneMappingExposure=.85;sc.add(ship,map,new T.AmbientLight(0x8090b0,.2),new T.HemisphereLight(0x9ab8ff,0x3a1850,.3));const sun=new T.DirectionalLight(0xffe2b0,1.3);sun.position.set(5,8,6);sc.add(sun);
[[0x4fd0ff,1.4,[-6,3,-8]],[0xff5fb0,.8,[7,-4,-5]],[0x9a7aff,.5,[0,-8,6]]].forEach(([c,i,p])=>{const l=new T.DirectionalLight(c,i);l.position.set(...p);sc.add(l)});map.visible=false;
const mat=(c,m=.4)=>new T.MeshStandardMaterial({color:c,metalness:m*.45,roughness:.42,side:T.DoubleSide}),V=(x,y,z)=>new T.Vector3(x,y,z);
const put=(g,geo,m,x=0,y=0,z=0)=>{const o=new T.Mesh(geo,m);o.position.set(x,y,z);g.add(o);return o};
const rod=(a,b,r,c)=>{const d=b.clone().sub(a),o=put(ship,new T.CylinderGeometry(r,r,d.length(),8),mat(c));o.position.copy(a).addScaledVector(d,.5);o.quaternion.setFromUnitVectors(V(0,1,0),d.normalize());return o};
// dish, feed, bus, golden record
put(ship,new T.LatheGeometry(Array.from({length:20},(_,i)=>{const r=i/19*2;return new T.Vector2(r,r*r*.13)}),48),mat(0xe8e8e0,.15),0,.45,0);
[0,2.1,4.2].forEach(a=>rod(V(Math.cos(a)*1.5,.75,Math.sin(a)*1.5),V(0,1.7,0),.025,0xaaaaaa));put(ship,new T.CylinderGeometry(.25,.25,.1,24),mat(0xcccccc),0,1.7,0);
put(ship,new T.CylinderGeometry(.85,.85,.45,10),mat(0x3a3a40),0,.15,0);
put(ship,new T.CircleGeometry(.2,32),mat(0xffc53d,.8),0,.15,.87);
// RTG boom, instrument boom, long magnetometer boom, antennas
rod(V(-.7,0,0),V(-2.6,-.9,0),.05,0x999999);[.55,.75,.95].forEach(k=>rod(V(-.7-1.9*k,-.9*k,0),V(-.7-1.9*(k+.17),-.9*(k+.17),0),.18,0x555560));
rod(V(.7,0,0),V(2.5,.2,0),.05,0x999999);put(ship,new T.BoxGeometry(.5,.45,.45),mat(0xc9a24a,.6),2.6,.2,0);put(ship,new T.CylinderGeometry(.12,.12,.4,16),mat(0x222222),2.6,-.2,0);
rod(V(0,0,-.7),V(.6,-.6,-6),.025,0xd0b060);rod(V(0,0,.6),V(-2.5,-3,2),.012,0xcccccc);rod(V(0,0,.6),V(2.5,-3,2),.012,0xcccccc);
// journey map: radius = 3 * sqrt(AU)
const R=au=>3*Math.sqrt(au),line=(p,c,o=1)=>map.add(new T.Line(new T.BufferGeometry().setFromPoints(p),new T.LineBasicMaterial({color:c,transparent:true,opacity:o})));
const label=(t,p)=>{const c=document.createElement('canvas');c.width=512;c.height=64;const g=c.getContext('2d');g.font='30px sans-serif';g.textAlign='center';g.fillStyle='#eaf4ff';g.fillText(t,256,42);const o=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(c),transparent:true,depthTest:false}));o.scale.set(20,2.5,1);o.position.copy(p);map.add(o)};
const dot=(p,r,c)=>put(map,new T.SphereGeometry(r,20,16),new T.MeshBasicMaterial({color:c}),p.x,p.y,p.z);
dot(V(0,0,0),1,0xffc040);[[1,0x4db4ff],[5.2,0xf0c090],[9.5,0xf4dfaa],[30,0x6f8cff]].forEach(([au,c])=>line(Array.from({length:121},(_,i)=>V(R(au)*Math.cos(i/60*Math.PI),0,R(au)*Math.sin(i/60*Math.PI))),c,.5));
map.add(new T.Mesh(new T.SphereGeometry(R(121.6),24,16),new T.MeshBasicMaterial({color:0x5fd0ff,wireframe:true,transparent:true,opacity:.07})));
const at=(au,a,lat=0)=>V(R(au)*Math.cos(lat)*Math.cos(a),R(au)*Math.sin(lat),R(au)*Math.cos(lat)*Math.sin(a));
const E=at(1,0),J=at(5.2,1.3),S=at(9.5,2.3),now=at(173,3,.61),path=new T.CatmullRomCurve3([E,J,S,at(30,2.75,.4),at(100,2.97,.6),now]);
line(path.getPoints(200),0xffd060);[[E,'Earth, 1977'],[J,'Jupiter, 1979'],[S,'Saturn, 1980']].forEach(([p,t])=>{dot(p,.5,0xffffff);label(t,p.clone().add(V(0,2,0)))});
dot(now,1.1,0xff6a6a);label('Voyager 1 today',now.clone().add(V(0,3,0)));label('Edge of the heliosphere, 2012',V(0,-R(121.6)-2,0));
const rider=dot(now,1.3,0x7ee8ff),sig=dot(E,1,0x7dffb0);sig.visible=false;
const sky=[];for(let i=0;i<1400;i++){const p=V(Math.random()-.5,Math.random()-.5,Math.random()-.5).normalize().multiplyScalar(300+Math.random()*500);sky.push(p)}sc.add(new T.Points(new T.BufferGeometry().setFromPoints(sky),new T.PointsMaterial({color:0xbfd4ff,size:1.5,transparent:true,opacity:.8})));
const mark=put(ship,new T.SphereGeometry(.16,20,16),new T.MeshBasicMaterial({color:0x7ee8ff,transparent:true,opacity:.85,depthTest:false}));mark.visible=false;
const aim=V(0,0,0),goal=V(0,0,0),say=t=>q('vSay').textContent=t;
[['Big dish',V(0,.9,0),'The 3.7 metre antenna stays pointed at Earth. It is how Voyager talks to us.'],
['Golden Record',V(0,.15,.95),'A gold-plated disc carrying greetings, music and pictures from Earth.'],
['Power units',V(-1.9,-.57,0),'Three generators turn heat from plutonium into electricity. Power drops by about 4 watts a year.'],
['Cameras',V(2.6,.2,0),'These took the Jupiter, Saturn and Pale Blue Dot pictures. They were switched off in 1990.'],
['Magnetometer boom',V(.4,-.4,-4),'A long arm that keeps the magnetic sensors away from the spacecraft’s own magnetism.'],
['Plasma antennas',V(1.4,-1.8,1.3),'Two long antennas that pick up waves in the thin gas between the stars.']].forEach(([n,p,t])=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>{[...q('vParts').children].forEach(x=>x.classList.toggle('on',x===b));mark.position.copy(p);mark.visible=true;goal.copy(p);zoom=2;say(t)};q('vParts').append(b)});
const stops=[1977.68,1979.18,1980.87,1987,2005,2026.9];let playing=false,sigStart=0;
const travel=y=>{let i=0;while(i<4&&y>stops[i+1])i++;rider.position.copy(path.getPoint((i+Math.min(1,(y-stops[i])/(stops[i+1]-stops[i])))/5));
 say(Math.floor(y)+': '+(y<1979.1?'Launched and heading for Jupiter.':y<1980.8?'Past Jupiter, where it found volcanoes on Io.':y<1990?'Past Saturn and Titan, now climbing out of the planets’ plane.':y<2012.6?'Looked back for the Pale Blue Dot in 1990, then kept going.':y<2026.88?'In interstellar space since 2012.':'One light-day from Earth.'))};
q('vYear').oninput=e=>{playing=false;travel(+e.target.value)};q('vPlay').onclick=()=>{q('vYear').value=stops[0];playing=true};q('vSig').onclick=()=>{view(true);sigStart=performance.now();sig.visible=true};
const opened=Date.now();setInterval(()=>q('vTrip').textContent=Math.round((Date.now()-opened)/1000*17).toLocaleString()+' km',500);
let yaw=.6,pitch=.3,zoom=1,from=null;
const z=m=>zoom=Math.max(.4,Math.min(5,zoom*m));q('vIn').onclick=()=>z(1.25);q('vOut').onclick=()=>z(.8);
el.addEventListener('wheel',e=>{e.preventDefault();z(e.deltaY<0?1.1:.9)},{passive:false});
el.onpointerdown=e=>{from=[e.clientX,e.clientY];el.setPointerCapture(e.pointerId)};el.onpointerup=el.onpointercancel=()=>from=null;
el.onpointermove=e=>{if(!from)return;yaw-=(e.clientX-from[0])*.007;pitch=Math.max(-1.4,Math.min(1.4,pitch+(e.clientY-from[1])*.007));from=[e.clientX,e.clientY]};
const view=m=>{map.visible=m;ship.visible=!m;zoom=1;playing=false;sig.visible=mark.visible=false;sigStart=0;goal.set(0,0,0);q('vParts').hidden=m;q('vTime').hidden=!m;say(m?'Drag the slider or play the journey.':'Tap a part to explore it.');[...q('vParts').children].forEach(x=>x.classList.remove('on'));q('vMap').classList.toggle('on',m);q('vShip').classList.toggle('on',!m)};q('vShip').onclick=()=>view(false);q('vMap').onclick=()=>view(true);
let vIn=true;new IntersectionObserver(e=>vIn=e[0].isIntersecting).observe(el);(function loop(t){requestAnimationFrame(loop);if(!vIn||document.hidden)return;const w=el.clientWidth,h=el.clientHeight;if(!w||!h)return;if(!from)yaw+=.0015;if(playing){const y=Math.min(2026.9,+q('vYear').value+.12);q('vYear').value=y;travel(y);playing=y<2026.9}
 if(sigStart){const p=Math.min(1,(performance.now()-sigStart)/6000);sig.position.copy(E).lerp(now,p);say(p<1?'Signal travelling at light speed: '+Math.floor(p*24)+' of 24 hours':'Signal arrived. A reply would take another 24 hours.');if(p>=1)sigStart=0}
 mark.scale.setScalar(1+.35*Math.sin((t||0)/180));aim.lerp(goal,.08);
 ren.setSize(w,h,false);cam.aspect=w/h;cam.updateProjectionMatrix();const d=(map.visible?110:13)/zoom*Math.max(1,1.2/cam.aspect);cam.position.set(d*Math.cos(pitch)*Math.sin(yaw),d*Math.sin(pitch),d*Math.cos(pitch)*Math.cos(yaw));cam.position.add(aim);cam.lookAt(aim);ren.render(sc,cam)})()})();
</script>

<div id="universe" hidden style="padding:16px 20px">
 <style>
 #universe .uHero{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(260px,1fr);gap:14px;align-items:stretch}
 #uCanvas{width:100%;height: min(68vh,620px);min-height:390px;aspect-ratio:auto;background:radial-gradient(ellipse at center,#101b3a 0%,#030611 72%);border:1px solid #263c70;border-radius:14px;filter:none;cursor:grab}
 #uCanvas:active{cursor:grabbing}
 #universe .uPanel{display:grid;gap:12px;align-content:start}
 #universe .uPanel section{margin:0}
 #uTimeline{width:100%;accent-color:#58b8ff;padding:0}
 #uStages{display:flex;flex-wrap:wrap;gap:7px;margin-top:10px}
 #uStages button{font-size:11px}
 #uReadout{font-size:13px;color:#c9d8ff;min-height:3.2em}
 #universe{overflow-anchor:none}#universe .uStats b{white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-height:1.3em}#uTimeLabel{font-variant-numeric:tabular-nums;min-width:15ch;text-align:right}
 #universe .uStats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin-top:10px}
 #universe .uStats div{background:#07112a;border:1px solid #263b69;border-radius:8px;padding:9px;color:var(--dim);font-size:11px}
 #universe .uStats b{display:block;color:#eaf2ff;font-size:16px}
 @media(max-width:850px){#universe .uHero{grid-template-columns:1fr}#uCanvas{height:440px;min-height:320px}}
 @media(max-width:520px){#universe .uStats{grid-template-columns:1fr}}
 </style>
 <div style="display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap;margin-bottom:12px">
  <div><h2 style="font-size:20px">UNIVERSE ORIGINS</h2><p style="color:var(--dim)">Watch a bright early universe expand into hot plasma, gas clouds, nebulae, stars and galaxies across cosmic time.</p></div>
  <span style="color:#86caff;font-size:11px;border:1px solid #2d5b91;border-radius:20px;padding:5px 10px">3D COSMIC SIMULATION</span>
 </div>
 <div class="uHero">
  <section style="padding:10px">
   <canvas id="uCanvas" aria-label="Interactive 3D illustration of the expanding universe"></canvas>
   <div class="controls" style="margin:9px 2px 2px;align-items:center">
    <button id="uCreate" class="on">✦ Create Universe</button><button id="uRestart">Restart</button><button id="uZoomIn">Zoom in</button><button id="uZoomOut">Zoom out</button><label style="display:flex;align-items:center;gap:6px;color:var(--dim);font-size:11px">Playback <select id="uSpeed" style="max-width:105px"><option value="0.004">Cinematic · 4 min</option><option value="0.009" selected>Slow · 2 min</option><option value="0.018">Normal · 1 min</option></select></label>
    <small>Drag to rotate · Scroll or use zoom buttons</small>
   </div>
  </section>
  <div class="uPanel">
   <section>
    <small style="color:#80c9ff;letter-spacing:.15em">COSMIC TIMELINE</small>
    <h2 id="uStageTitle" style="font-size:19px;margin-top:6px">Before the first frame</h2>
    <p id="uReadout">Press “Create Universe” to follow the universe from its hot beginning through the first stars, galaxies and today.</p>
    <div class="uStats"><div><b id="uAge">0.0</b> BILLION YEARS</div><div><b id="uScale">Singularity*</b> EXPANSION VIEW</div><div><b id="uEra">Beginning</b> COSMIC ERA</div></div>
   </section>
   <section>
    <div style="display:flex;justify-content:space-between;gap:8px;align-items:center"><h2>Move through time</h2><b id="uTimeLabel" style="color:#9dd7ff">0.00 / 13.8 Gyr</b></div>
    <input id="uTimeline" type="range" min="0" max="10000" step="1" value="0" aria-label="Universe age from the Big Bang to today; logarithmically weighted toward early cosmic history" style="width:100%;margin:15px 0 5px">
    <div style="display:flex;justify-content:space-between;color:var(--dim);font-size:10px"><span>Big Bang</span><span>Today · 13.8 billion years</span></div>
    <div id="uStages"></div>
   </section>
   <section><h2>What you are seeing</h2><p style="color:var(--dim);font-size:12px">Scientific illustration, not a literal recording. The Big Bang describes the expansion of space itself—not an explosion from a central point into empty space. The particle field represents a small illustrative patch of the universe; it is not the entire observable universe or a to-scale model. The timeline is non-linear so the early milestones can be explored without compressing them into a single instant.</p></section>
  </div>
 </div>
 <p style="color:var(--dim);font-size:11px;margin-top:12px">*The earliest moments are beyond the reach of current physics. The initial state is shown symbolically; it should not be i<script>
(()=>{
 const $=id=>document.getElementById(id), panel=$('universe'),canvas=$('uCanvas');
 const nav=$('nav');let tab=[...nav.children].find(b=>b.textContent==='Universe Origins');
 if(!tab){tab=document.createElement('button');tab.textContent='Universe Origins';nav.append(tab)}tab.hidden=false;
 [...nav.children].forEach(b=>b.addEventListener('click',()=>{const on=b===tab;panel.hidden=!on;if(on){[...nav.children].forEach(x=>x.className=x===b?'on':'');$('map').hidden=true;$('solar').hidden=true;$('deep').hidden=true;$('soon').style.display='none';resize()}}));
 if(!window.THREE){$('uStageTitle').textContent='3D engine unavailable';$('uReadout').textContent='Connect to the internet and reload to load the 3D library.';return}
 const T=THREE,TAU=Math.PI*2;
 const renderer=new T.WebGLRenderer({canvas,antialias:true,alpha:true});
 renderer.setPixelRatio(Math.min(devicePixelRatio||1,2));renderer.setClearColor(0x02030a,1);
 const scene=new T.Scene();scene.fog=new T.FogExp2(0x02030a,.0017);
 const camera=new T.PerspectiveCamera(48,1,.1,1800);
 scene.add(new T.AmbientLight(0x9cbcff,1.05));
 const glowLight=new T.PointLight(0xffd5a0,4,220);scene.add(glowLight);
 const world=new T.Group();scene.add(world);
 let seed=824771;const rnd=()=>{seed=(seed*1664525+1013904223)>>>0;return seed/4294967296};
 const mix=(a,b,t)=>a+(b-a)*t, clamp=x=>Math.max(0,Math.min(1,x));
 const smooth=x=>{x=clamp(x);return x*x*(3-2*x)};
 const dot=(()=>{const c=document.createElement('canvas');c.width=c.height=64;const x=c.getContext('2d'),r=x.createRadialGradient(32,32,0,32,32,32);r.addColorStop(0,'#fff');r.addColorStop(.3,'#ffffffaa');r.addColorStop(1,'#fff0');x.fillStyle=r;x.fillRect(0,0,64,64);return new T.CanvasTexture(c)})();
 const palette=['#8cecff','#438dff','#b58aff','#ff8acb','#ffbf76','#fff0c2','#d8eaff'];
 function makePoints(count, generator, size, opacity=1){
  const pos=new Float32Array(count*3),col=new Float32Array(count*3);
  for(let i=0;i<count;i++){
   const v=generator(i);
   pos[i*3]=v.x;pos[i*3+1]=v.y;pos[i*3+2]=v.z;
   const c=new T.Color(v.color||palette[Math.floor(rnd()*palette.length)]);
   col[i*3]=c.r;col[i*3+1]=c.g;col[i*3+2]=c.b;
  }
  const g=new T.BufferGeometry();g.setAttribute('position',new T.BufferAttribute(pos,3));g.setAttribute('color',new T.BufferAttribute(col,3));
  const m=new T.PointsMaterial({size,map:dot,vertexColors:true,transparent:true,opacity,blending:T.AdditiveBlending,depthWrite:false,sizeAttenuation:true});
  const o=new T.Points(g,m);world.add(o);return o;
 }
 // Tiny hot initial state: a brilliant compact glow, not a literal object at the centre of space.
 const core=new T.Mesh(new T.SphereGeometry(1,40,32),new T.MeshBasicMaterial({color:0xfff4d0}));
 world.add(core);
 const coreGlow=new T.Mesh(new T.SphereGeometry(1,40,32),new T.MeshBasicMaterial({color:0xff9b42,transparent:true,opacity:.45,side:T.BackSide,blending:T.AdditiveBlending,depthWrite:false}));
 world.add(coreGlow);
 const shell=new T.Mesh(new T.SphereGeometry(1,64,48),new T.MeshBasicMaterial({color:0x8bdcff,wireframe:true,transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false}));
 world.add(shell);
 // Primordial particles and hot plasma.
 const plasma=makePoints(4300,()=>{const r=Math.pow(rnd(),.55)*34,a=rnd()*TAU,z=rnd()*2-1,q=Math.sqrt(1-z*z);return{x:Math.cos(a)*q*r,y:z*r,z:Math.sin(a)*q*r,color:palette[Math.floor(rnd()*4)]}},.19,0);
 // Gas and dust collect in many soft, overlapping clouds.
 const gas=makePoints(6200,()=>{
  const c=Math.floor(rnd()*9),a=rnd()*TAU,z=(rnd()-.5)*2;
  const centers=[[0,0,0],[-20,8,-12],[18,-7,-15],[-13,-12,17],[21,12,13],[0,17,21],[-25,0,2],[12,-17,23],[27,2,0]];
  const center=centers[c],r=Math.pow(rnd(),1.7)*8;
  return{x:center[0]+Math.cos(a)*r,y:center[1]+z*r*.55,z:center[2]+Math.sin(a)*r,color:palette[ Math.floor(rnd()*5)]}
 },.23,0);
 // Stars are born inside the gas clouds, then brighten as cosmic dawn arrives.
 const stars=makePoints(1900,()=>{
  const c=Math.floor(rnd()*9),centers=[[0,0,0],[-20,8,-12],[18,-7,-15],[-13,-12,17],[21,12,13],[0,17,21],[-25,0,2],[12,-17,23],[27,2,0]];
  const p=centers[c],r=Math.pow(rnd(),.7)*7,a=rnd()*TAU;
  return{x:p[0]+Math.cos(a)*r,y:p[1]+(rnd()-.5)*3,z:p[2]+Math.sin(a)*r,color:rnd()>.75?'#fff1bd':'#d9efff'}
 },.48,0);
 // Galaxies of different shapes: spirals, barred spirals, ellipticals, rings, irregulars and edge-on discs.
 const gn=(()=>(rnd()+rnd()+rnd()-1.5)*.8)(),G=()=>(rnd()+rnd()+rnd()-1.5)*.8,pick=a=>a[Math.floor(rnd()*a.length)];
 const kinds=['spiral','barred','elliptical','ring','irregular','spiral','barred','elliptical','spiral','irregular'];
 const specs=Array.from({length:24},(_,k)=>{const a=rnd()*TAU,z=rnd()*2-1,q=Math.sqrt(1-z*z),d=10+Math.pow(rnd(),.6)*30;return{kind:kinds[k%kinds.length],c:[Math.cos(a)*q*d,z*d*.7,Math.sin(a)*q*d],R:3+rnd()*4.5,rot:new T.Euler(.35+rnd()*.8,rnd()*6,rnd()*.5),arms:rnd()<.5?2:4,edge:k%7===3,th:k%4}});
 const PER=1100,hot=['#ffe2a8','#ffd08a','#fff4d8'],blue=['#7fb4ff','#a8c8ff','#5f9bff','#c4dcff'],pink=['#ff7ab8','#ff8f7a'],red=['#ff9a6a','#e8794f','#ffbd80'];
 const halos=[],spinners=[],galMat=new T.PointsMaterial({size:.5,map:dot,vertexColors:true,transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false,sizeAttenuation:true}),galaxies={material:galMat},
  themes=[[blue,pink],[['#4fe0d0','#8ff0c0','#5fd0ff'],['#c8ff7a','#ffe27a']],[['#a070ff','#8a8cff','#c09cff'],['#ff6fe0','#ff9ad0']],[['#ffb347','#ff9a4a','#ffd27a'],['#ff5f6f','#ff8a5c']]];
 specs.forEach((sp0,gi)=>{const o=makePoints(PER,j=>{const i=gi*PER+j;
  const sp=sp0,B=themes[sp.th][0],Pk=themes[sp.th][1],R=sp.R,t=sp.kind;let x,y,z,col;const rad=Math.pow(rnd(),.7)*R,a=rnd()*TAU;
  if(t==='spiral'||t==='barred'){
   const bar=t==='barred'&&rnd()<.3;
   if(bar){x=(rnd()-.5)*R*1.0;z=G()*R*.13;y=G()*.2;col=pick(hot)}
   else{const arm=Math.floor(rnd()*sp.arms),r0=t==="barred"?R*.38:0,r=r0+Math.pow(rnd(),.65)*(R-r0),ang=arm*TAU/sp.arms+Math.log(1+r)*2.4+G()*.35/(.4+r*.15)+(t==='barred'?(arm%2?Math.PI:0):0);x=Math.cos(ang)*r;z=Math.sin(ang)*r;y=G()*.12;col=r<R*.2?pick(hot):rnd()<.14?pick(Pk):pick(B)}
  }else if(t==='elliptical'){const e=G()*R*.35,u=G()*R*.35,v=G()*R*.22;x=e;y=v;z=u;col=pick(rnd()<.7?hot:red)}
  else if(t==='ring'){const r=R*(.75+G()*.07);x=Math.cos(a)*r;z=Math.sin(a)*r;y=G()*.1;col=rnd()<.15?pick(hot):pick(rnd()<.3?Pk:B);if(rnd()<.2){x*=.12;z*=.12;col=pick(hot)}}
  else{const k=Math.floor(rnd()*4),cx=Math.cos(k*1.7)*R*.4,cz=Math.sin(k*2.3)*R*.4;x=cx+G()*R*.28;z=cz+G()*R*.28;y=G()*R*.12;col=rnd()<.35?pick(Pk):pick(B)}
  const v=new T.Vector3(x,y*(sp.edge?.2:1),z);if(sp.edge)v.applyEuler(new T.Euler(1.5,0,0));
  return{x:v.x,y:v.y,z:v.z,color:col}
 },.5,0);o.material=galMat;const grp=new T.Group();grp.position.set(...sp0.c);grp.rotation.copy(sp0.rot);grp.add(o);world.add(grp);o.userData.w=(.003+rnd()*.007)*(rnd()<.5?1:-1);spinners.push(o);const hm=new T.SpriteMaterial({map:dot,color:['#ffe2a8','#a8ffe8','#d6b8ff','#ffc080'][sp0.th],transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false}),hs=new T.Sprite(hm);hs.scale.setScalar(sp0.R*1.9);grp.add(hs);halos.push([hm,.2])});
  const shoot=Array.from({length:4},()=>{const m=new T.Line(new T.BufferGeometry().setFromPoints([new T.Vector3(0,0,0),new T.Vector3(18,6,0)]),new T.LineBasicMaterial({color:0xcfe8ff,transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false}));m.userData={t:0,p:new T.Vector3(),v:new T.Vector3()};m.visible=false;scene.add(m);return m});
 // Background starfield surrounds the expanding model for depth.
 const background=makePoints(2100,()=>{const a=rnd()*TAU,z=rnd()*2-1,r=Math.sqrt(1-z*z),d=220+rnd()*430;return{x:Math.cos(a)*r*d,y:z*d,z:Math.sin(a)*r*d,color:'#9abfff'}},.85,.52);
 // Nebulae with real shapes: emission cloud, planetary ring, supernova remnant, pillars and reflection haze.
 const nebs=[],place=(o,k)=>{const a=rnd()*TAU,z=rnd()*2-1,q=Math.sqrt(1-z*z),d=8+rnd()*26;o.position.set(Math.cos(a)*q*d,z*d*.6,Math.sin(a)*q*d);o.rotation.set(rnd()*3,rnd()*3,0);nebs.push(o)};
 const emis=['#ff4f8f','#ff8a5c','#b04cff','#4fd0ff','#ff3d6e'],pl=['#4fe0d0','#6fa8ff','#a0f0ff'],snr=['#ff7a3c','#5fb8ff','#ffd27a','#a0ffa0'];
 for(let n=0;n<3;n++){const lobes=Array.from({length:6},()=>[G()*2.2,G()*1.4,G()*2.2,pick(emis)]);place(makePoints(900,i=>{const l=lobes[i%6];return{x:l[0]+G()*1.1,y:l[1]+G()*.7,z:l[2]+G()*1.1,color:i%40===0?'#ffffff':l[3]}},.9,0))}
 for(let n=0;n<2;n++)place(makePoints(700,i=>{const a=rnd()*TAU,b=Math.acos(rnd()*2-1),r=1.5+G()*.12;return{x:Math.sin(b)*Math.cos(a)*r*1.1,y:Math.cos(b)*r*.8,z:Math.sin(b)*Math.sin(a)*r,color:i<12?'#ffffff':pick(pl)}},.5,0));
 for(let n=0;n<2;n++){const st=Array.from({length:60},()=>{const a=rnd()*TAU,b=Math.acos(rnd()*2-1);return new T.Vector3(Math.sin(b)*Math.cos(a),Math.cos(b),Math.sin(b)*Math.sin(a))});place(makePoints(1200,i=>{const d=st[i%60],r=.4+Math.pow(rnd(),.8)*2.6;return{x:d.x*r+G()*.15,y:d.y*r+G()*.15,z:d.z*r+G()*.15,color:r<1?'#6fb8ff':pick(snr)}},.38,0))}
 place(makePoints(800,i=>{const p=i%3,u=rnd(),h=[2.6,1.9,1.3][p],w=.28*(1-u*.5),a=rnd()*TAU;return{x:(p-1)*.9+Math.cos(a)*w*rnd(),y:-1.2+u*h,z:Math.sin(a)*w*rnd(),color:u>.88?'#ffd27a':pick(['#7a4a38','#9a6a48','#4a8a8a'])}},.4,0));
 place(makePoints(700,()=>({x:G()*3,y:G()*1.6,z:G()*3,color:pick(['#5c8cff','#7fb4ff','#9ad0ff'])}),1.3,0));
 nebs.forEach((n,i)=>{const hm=new T.SpriteMaterial({map:dot,color:['#ff5f9a','#5fe0ff','#ff9a4a','#b07aff','#7affc0'][i%5],transparent:true,opacity:0,blending:T.AdditiveBlending,depthWrite:false}),hs=new T.Sprite(hm);hs.scale.setScalar(7);n.add(hs);halos.push([hm,.14,1])}); const milestones=[
  {age:0,title:'The hot Big Bang',era:'Hot early universe',scale:'Extremely hot & dense',body:'The universe begins in an extremely hot, dense state. The Big Bang is not an explosion into empty space: space itself expands. The earliest instant is still beyond the reach of established physics.'},
  {age:.00000000000000000000000000000001,title:'Cosmic inflation',era:'Inflation',scale:'Space expands rapidly',body:'A very early period of extremely rapid expansion is called cosmic inflation. It is a leading idea that helps explain the large-scale uniformity of the observable universe, though its physical mechanism is not yet known.'},
  {age:.000000001,title:'Particles and light emerge',era:'Particle era',scale:'A hot particle soup',body:'As the universe expands and cools, energy produces particles. Quarks, electrons, neutrinos and other particles interact in a hot plasma. Quarks later combine into protons and neutrons.'},
  {age:.000000003,title:'The first atomic nuclei form',era:'Big Bang nucleosynthesis',scale:'Hydrogen & helium nuclei',body:'Within the first few minutes, protons and neutrons form light atomic nuclei, mainly hydrogen and helium, with traces of lithium. The universe is still too hot for neutral atoms.'},
  {age:.00038,title:'The afterglow: cosmic microwave background',era:'380,000 years',scale:'First free-travelling light',body:'At about 380,000 years, electrons combine with nuclei to form neutral atoms. Light can then travel freely. This ancient afterglow is observed today as the cosmic microwave background, now cooled to about 2.7 kelvin.'},
  {age:.08,title:'The cosmic dark ages',era:'Dark ages',scale:'Neutral gas, no stars yet',body:'After the afterglow, the universe is mostly neutral hydrogen and helium gas. There are no stars yet. Gravity slowly amplifies tiny density differences, drawing gas into growing structures.'},
  {age:.15,title:'The first stars ignite',era:'Cosmic dawn',scale:'First starlight',body:'The first stars form from primordial gas, likely within the first few hundred million years. They shine intensely, forge heavier elements and eventually explode, enriching space with material for later generations of stars.'},
  {age:.45,title:'Galaxies begin assembling',era:'Galaxy formation',scale:'Star systems & galaxies',body:'Gravity gathers stars, gas and dark matter into young galaxies. They grow through star formation and mergers. Nebulae are clouds of gas and dust inside galaxies; they are stellar nurseries, not a stage through which the whole universe passes.'},
  {age:.8,title:'Reionization transforms intergalactic gas',era:'Reionization',scale:'Cosmic gas is ionized',body:'Ultraviolet light from early stars and galaxies gradually ionizes much of the hydrogen between galaxies. This extended era makes the universe increasingly transparent to energetic light.'},
  {age:9.2,title:'Our Solar System forms',era:'Planet formation',scale:'Sun & planets',body:'About 4.6 billion years ago, a cloud of gas and dust in the Milky Way collapses. The Sun forms at its centre, while a surrounding disk of material forms the planets, moons, asteroids and comets.'},
  {age:13.0,title:'Dark energy and accelerated expansion',era:'Recent cosmic history',scale:'Expansion accelerates',body:'Several billion years ago, the expansion of the universe began accelerating. The name dark energy is given to whatever drives this observed acceleration; its nature remains unknown.'},
  {age:13.8,title:'The universe today',era:'Today',scale:'13.8 billion years',body:'The universe is about 13.8 billion years old. It contains galaxies, stars, planets, nebulae and a vast cosmic web. Space continues expanding, and the expansion is accelerating.'}
 ];
 const stages=$('uStages');stages.innerHTML='';
 milestones.forEach((m,i)=>{const b=document.createElement('button');b.textContent=['Big Bang','Inflation','Particles','First nuclei','CMB · 380k yr','Dark ages','First stars','Galaxies','Reionization','Solar System','Dark energy','Today'][i];b.onclick=()=>setAge(m.age);stages.append(b)});
 const ageToSlider=a=>Math.round(10000*Math.cbrt(clamp(a/13.8)));
 const sliderToAge=v=>13.8*Math.pow(clamp(+v/10000),3);
 let age=0,progress=0,playing=false,last=0,yaw=.5,pitch=.24,zoom=1,drag=null;
 function activeMilestone(){let idx=0;for(let i=0;i<milestones.length;i++)if(age>=milestones[i].age)idx=i;return idx}
 function setAge(a){age=Math.max(0,Math.min(13.8,+a));progress=Math.cbrt(age/13.8);$('uTimeline').value=ageToSlider(age);renderInfo();drawState()}
 function renderInfo(){
  const idx=activeMilestone(),m=milestones[idx];
  $('uStageTitle').textContent=m.title;$('uReadout').textContent=m.body;
  $('uAge').textContent=age<.001?Math.round(age*1e9).toLocaleString()+' years':age.toFixed(2);
  $('uScale').textContent=m.scale;$('uEra').textContent=m.era;
  $('uTimeLabel').textContent=age<.001?Math.round(age*1e9).toLocaleString()+' years / 13.8 Gyr':age.toFixed(2)+' / 13.8 Gyr';
  [...stages.children].forEach((b,i)=>b.classList.toggle('on',i===idx));
 }
 function drawState(){
  const p=age/13.8;
  const inflation=smooth(age/.00000000000000000000000000000001);
  const plasmaOn=1-smooth((age-.000000001)/.000000002);
  const gasOn=smooth((age-.0002)/.12)*(1-smooth((age-1.1)/1.8));
  const starOn=smooth((age-.12)/.38);
  const galaxyOn=smooth((age-.35)/1.15);
  const lateOn=smooth((age-8.5)/3.0);
  const expansion=.22+Math.pow(clamp(p),.48)*1.12;
  world.scale.setScalar(expansion);
  core.scale.setScalar(.055+plasmaOn*.62);
  coreGlow.scale.setScalar(.25+plasmaOn*2.4);
  core.material.opacity=.25+plasmaOn*.75;
  coreGlow.material.opacity=.05+plasmaOn*.62;
  shell.scale.setScalar(.2+expansion*25);
  shell.material.opacity=.015+plasmaOn*.04+(1-plasmaOn)*.012;
  plasma.material.opacity=.08+plasmaOn*.92;
  gas.material.opacity=gasOn*.8;
  stars.material.opacity=starOn*.95;
  galaxies.material.opacity=galaxyOn*.95;
  const nebOn=smooth((age-.45)/1.3);nebs.forEach(n=>{n.material.opacity=nebOn*.6;n.scale.setScalar(.2+nebOn*.9)});
  background.material.opacity=.25+lateOn*.35;
  glowLight.intensity=1.2+plasmaOn*5+starOn*1.1;
  world.rotation.y+=playing?.0008:0;
 }
 $('uTimeline').addEventListener('input',e=>{playing=false;$('uCreate').textContent='▶ Resume';setAge(sliderToAge(e.target.value))});
 $('uCreate').onclick=()=>{if(age>=13.8){setAge(0)}playing=!playing;$('uCreate').textContent=playing?'Ⅱ Pause':'▶ Resume creation';if(playing)last=performance.now()};
 $('uRestart').onclick=()=>{playing=false;$('uCreate').textContent='✦ Create Universe';setAge(0)};
 $('uZoomIn').onclick=()=>zoom=Math.max(.45,zoom/1.2);$('uZoomOut').onclick=()=>zoom=Math.min(3.5,zoom*1.2);
 canvas.addEventListener('wheel',e=>{e.preventDefault();zoom=Math.max(.45,Math.min(3.5,zoom*(e.deltaY>0?.9:1.1)))},{passive:false});
 canvas.onpointerdown=e=>{drag=[e.clientX,e.clientY];canvas.setPointerCapture(e.pointerId)};
 canvas.onpointerup=canvas.onpointercancel=()=>drag=null;
 canvas.onpointermove=e=>{if(!drag)return;yaw+=(e.clientX-drag[0])*.006;pitch=Math.max(-1.25,Math.min(1.25,pitch+(e.clientY-drag[1])*.006));drag=[e.clientX,e.clientY]};
 function lockText(){const out=[['uReadout','body'],['uStageTitle','title']];out.forEach(([id,k])=>{const el=$(id);if(!el.clientWidth)return;const probe=el.cloneNode();probe.id='';probe.style.cssText+=';position:absolute;visibility:hidden;pointer-events:none;min-height:0;height:auto;width:'+el.clientWidth+'px';el.parentNode.append(probe);let m=0;milestones.forEach(x=>{probe.textContent=x[k];m=Math.max(m,probe.offsetHeight)});probe.remove();el.style.minHeight=m+'px'})}
 function resize(){lockText();const w=canvas.clientWidth,h=canvas.clientHeight;if(!w||!h)return;renderer.setSize(w,h,false);camera.aspect=w/h;camera.updateProjectionMatrix()}
 const observer=new ResizeObserver(resize);observer.observe(canvas);resize();renderInfo();drawState();
 function animate(){const nebOn=smooth((age-.45)/1.3),lateOn=smooth((age-8.5)/3.0),galOn=smooth((age-.35)/1.15);const tm=performance.now()/1000;world.rotation.y+=.0004;
  spinners.forEach(o=>o.rotation.y+=o.userData.w);halos.forEach(([m,b,n],i)=>m.opacity=(n?nebOn:galOn)*b*(.8+.2*Math.sin(tm*1.6+i)));
  nebs.forEach((n,i)=>{n.rotation.y+=(i%2?.003:-.002);n.scale.setScalar((.2+nebOn*.9)*(1+.07*Math.sin(tm*1.3+i*1.7)))});
  stars.material.size=.48+.14*Math.sin(tm*2.1);background.material.size=.85+.25*Math.sin(tm*1.4);
  glowLight.color.setHSL(.09+.09*Math.sin(tm*.35),.85,.68);
  shoot.forEach((m,i)=>{const L=m.userData;if(L.t<=0){if(lateOn>.3&&rnd()<.01){L.t=1;L.p.set((rnd()-.5)*200,(rnd()-.2)*110,-90-rnd()*60);L.v.set(-(1+rnd())*3.4,-(.6+rnd())*1.4,0)}m.visible=false;return}L.t-=.016;L.p.add(L.v);m.visible=true;m.position.copy(L.p);m.material.opacity=Math.max(0,L.t)*lateOn})}
 function loop(t){
  requestAnimationFrame(loop);
  if(panel.hidden||document.hidden)return;
  if(playing&&panel.hidden===false){
   const dt=Math.min(.05,(t-last)/1000||0);last=t;
   // Advance the non-linear timeline uniformly, so the first cosmic milestones remain visible.
   const rate=Number($('uSpeed').value)||.009;progress=Math.min(1,progress+dt*rate);
   age=13.8*Math.pow(progress,3);$('uTimeline').value=Math.round(progress*10000);
   renderInfo();drawState();
   if(progress>=1){playing=false;$('uCreate').textContent='↻ Replay universe'}
  }
  if(!drag)yaw+=.00022;
  const d=82/zoom;camera.position.set(d*Math.cos(pitch)*Math.sin(yaw),d*Math.sin(pitch),d*Math.cos(pitch)*Math.cos(yaw));camera.lookAt(0,0,0);
  if(!panel.hidden)animate();
  renderer.render(scene,camera)
 }
 requestAnimationFrame(loop);
})();
</script>,camera)}requestAnimationFrame(loop);
})();
</script>

<script>
(()=>{const $=id=>document.getElementById(id),KEY='skytrace_journal_v1';let D={notes:[],tasks:[]},canSave=true,edit=null,tf='All';
try{const r=localStorage.getItem(KEY);if(r)D=Object.assign(D,JSON.parse(r))}catch(e){canSave=false}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(D))}catch(e){canSave=false}fileSave();try{navigator.storage&&navigator.storage.persist&&navigator.storage.persist()}catch(e){}};
const TAGS={Observation:'#7ee8ff',Idea:'#ffd27a',Question:'#c9a0ff',Event:'#ff7ab8',Dream:'#8fe3a0'},CATS={'Meteor shower':'#ff7ab8','Eclipse':'#ffd27a','Planet viewing':'#7ee8ff','Launch':'#ff9a5a','Other':'#c9a0ff'};
const OBJ=['No object','Moon','Mars','Jupiter','Saturn','Orion Nebula','Andromeda Galaxy','Voyager 1','Milky Way','Big Bang'];
const SUG=[['Geminid meteor shower peak','2026-12-13','Meteor shower'],['Quadrantid meteor shower peak','2027-01-03','Meteor shower'],['Annular solar eclipse (southern hemisphere)','2027-02-06','Eclipse'],['Lyrid meteor shower peak','2027-04-22','Meteor shower'],['Total solar eclipse (Egypt, Spain, Saudi Arabia)','2027-08-02','Eclipse'],['Perseid meteor shower peak','2027-08-12','Meteor shower']];
const PROMPTS=['What is the farthest thing you have ever looked at in the sky?','Which cosmic event do you most want to see in your lifetime?','Write one question about space you cannot stop thinking about.','Describe tonight’s sky in three words.'];
const opt=(sel,list)=>list.forEach(v=>{const o=document.createElement('option');o.textContent=v;sel.append(o)});
opt($('nTag'),Object.keys(TAGS));opt($('nObj'),OBJ);opt($('nFilter'),['All tags',...Object.keys(TAGS)]);opt($('tCat'),Object.keys(CATS));
$('jPrompt').textContent='Prompt: '+PROMPTS[new Date().getDate()%PROMPTS.length];
const E=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
const today=()=>{const d=new Date();return new Date(d.getFullYear(),d.getMonth(),d.getDate()).getTime()},fmt=ts=>new Date(ts).toLocaleDateString(undefined,{day:'numeric',month:'short',year:'numeric'});
function renderNotes(){const L=$('nList');L.textContent='';const q=$('nSearch').value.toLowerCase(),tg=$('nFilter').value;
 const items=D.notes.filter(n=>(tg==='All tags'||n.tag===tg)&&(n.title+' '+n.text).toLowerCase().includes(q));
 if(!items.length)L.append(E('p','meta',D.notes.length?'No notes match.':'No notes yet. Write your first one above.'));
 items.forEach(n=>{const c=E('div','card');c.style.setProperty('--c',TAGS[n.tag]||'#7aa8ff');const h=E('h3',0,n.title||'Untitled'),m=E('div','meta'),ch=E('span','chip',n.tag);m.append(ch,fmt(n.ts)+(n.obj&&n.obj!==OBJ[0]?' · '+n.obj:''));
  const b=E('div','row');b.style.marginTop='6px';const ed=E('button',0,'Edit'),dl=E('button',0,'Delete');
  ed.onclick=()=>{edit=n.id;$('nTitle').value=n.title;$('nText').value=n.text;$('nTag').value=n.tag;$('nObj').value=n.obj||OBJ[0];$('nSave').textContent='Update note';$('nCancel').hidden=false;$('nTitle').focus()};
  dl.onclick=()=>{if(dl.dataset.s){D.notes=D.notes.filter(x=>x.id!==n.id);save();render()}else{dl.dataset.s=1;dl.textContent='Tap again to delete';setTimeout(()=>{dl.dataset.s='';dl.textContent='Delete'},2500)}};
  b.append(ed,dl);c.append(h,m,E('p',0,n.text),b);L.append(c)})}
function renderTasks(){const L=$('tList');L.textContent='';const t0=today(),open=D.tasks.filter(t=>!t.done).length,tot=D.tasks.length;
 $('tBar').style.width=(tot?100*(tot-open)/tot:0)+'%';$('tCount').textContent=tot?(tot-open)+' of '+tot+' done':'No tasks yet';
 const F=$('tFilters');F.textContent='';['All','Open','Done'].forEach(x=>{const b=E('button',x===tf?'on':'',x);b.onclick=()=>{tf=x;renderTasks()};F.append(b)});
 const items=D.tasks.filter(t=>tf==='All'||(tf==='Open')===!t.done).sort((a,b)=>a.done-b.done||(a.due||9e15)-(b.due||9e15));
 if(!items.length)L.append(E('p','meta','Nothing here. Add a cosmic event to watch for.'));
 items.forEach(t=>{const c=E('div','card task'+(t.done?' done':''));c.style.setProperty('--c',CATS[t.cat]||'#7aa8ff');const cb=document.createElement('input');cb.type='checkbox';cb.checked=t.done;cb.setAttribute('aria-label','Done');cb.onchange=()=>{t.done=cb.checked;save();render()};
  const w=E('div');w.style.flex='1';const tx=E('div','tx',t.text),m=E('div','meta'),ch=E('span','chip',t.cat);m.append(ch);
  if(t.due){const d=Math.round((t.due-t0)/864e5);m.append(fmt(t.due)+' · '+(t.done?'completed':d<0?Math.abs(d)+' days ago':d===0?'today!':d===1?'tomorrow':'in '+d+' days'));if(!t.done&&d<0)m.style.color='#ff9a8a'}
  w.append(tx,m);const x=E('button',0,'✕');x.setAttribute('aria-label','Delete task');x.onclick=()=>{D.tasks=D.tasks.filter(y=>y.id!==t.id);save();render()};c.append(cb,w,x);L.append(c)})}
function render(){renderNotes();renderTasks();$('jStat').textContent=D.notes.length+(D.notes.length===1?' note':' notes')+' · '+D.tasks.filter(t=>!t.done).length+' open tasks'+(canSave?'':' · saving is unavailable in this browser, so entries last only until you close the page')}
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const reset=()=>{edit=null;$('nTitle').value=$('nText').value='';$('nSave').textContent='Save note';$('nCancel').hidden=true};
$('nSave').onclick=()=>{const title=$('nTitle').value.trim(),text=$('nText').value.trim();if(!title&&!text){$('nTitle').focus();return}
 if(edit){const n=D.notes.find(x=>x.id===edit);if(n)Object.assign(n,{title,text,tag:$('nTag').value,obj:$('nObj').value})}else D.notes.unshift({id:uid(),title,text,tag:$('nTag').value,obj:$('nObj').value,ts:Date.now()});
 reset();save();render()};$('nCancel').onclick=reset;$('nSearch').oninput=$('nFilter').onchange=renderNotes;
const addTask=(text,date,cat)=>{if(!text.trim())return;D.tasks.push({id:uid(),text:text.trim(),cat,done:false,due:date?new Date(date+'T00:00:00').getTime():null});save();render()};
$('tAdd').onclick=()=>{addTask($('tText').value,$('tDue').value,$('tCat').value);$('tText').value=''};$('tText').onkeydown=e=>{if(e.key==='Enter')$('tAdd').click()};
SUG.forEach(([t,d,c])=>{const b=E('button',0,t.split(' (')[0]+' · '+fmt(new Date(d+'T00:00:00')));b.onclick=()=>{if(!D.tasks.some(x=>x.text===t))addTask(t,d,c)};$('tSug').append(b)});
$('jExport').onclick=()=>{const L=['COSMIC JOURNAL',''];D.notes.forEach(n=>L.push('['+n.tag+'] '+n.title+' ('+fmt(n.ts)+(n.obj&&n.obj!==OBJ[0]?', '+n.obj:'')+')',n.text,''));L.push('TO-DO','');D.tasks.forEach(t=>L.push((t.done?'[x] ':'[ ] ')+t.text+(t.due?' - '+fmt(t.due):'')));
 const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([L.join('\n')],{type:'text/plain'}));a.download='cosmic-journal.txt';a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)};
// ---- backup, restore and a linked save file (keeps notes even if browser data is cleared)
let fh=null,timer=0;const say=t=>$('jSave').textContent=t;
const idb=(m,v)=>new Promise(res=>{try{const r=indexedDB.open('skytrace',1);r.onupgradeneeded=()=>r.result.createObjectStore('k');r.onerror=()=>res(null);r.onsuccess=()=>{const st=r.result.transaction('k',m==='get'?'readonly':'readwrite').objectStore('k'),q=m==='get'?st.get('fh'):m==='set'?st.put(v,'fh'):st.delete('fh');q.onsuccess=()=>res(q.result||null);q.onerror=()=>res(null)}}catch(e){res(null)}});
const merge=o=>{if(!o||!Array.isArray(o.notes)||!Array.isArray(o.tasks))return false;const ids=new Set(D.notes.map(n=>n.id));o.notes.forEach(n=>{if(n&&n.id&&!ids.has(n.id))D.notes.push(n)});const ti=new Set(D.tasks.map(t=>t.id));o.tasks.forEach(t=>{if(t&&t.id&&!ti.has(t.id))D.tasks.push(t)});D.notes.sort((a,b)=>b.ts-a.ts);return true};
const writeFile=async()=>{if(!fh)return;try{const w=await fh.createWritable();await w.write(JSON.stringify(D,null,1));await w.close();say('Saved to file: '+fh.name+' · '+new Date().toLocaleTimeString())}catch(e){say('Could not write the save file. Click "Link a save file" to reconnect it.')}};
function fileSave(){if(!fh)return;clearTimeout(timer);timer=setTimeout(writeFile,500)}
const status=()=>say(fh?'Saved to file: '+fh.name:'Saved in this browser only. If you clear browser data or open the file from another place, it can disappear. Use Backup or Link a save file to keep a safe copy.');
$('jBackup').onclick=()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify(D,null,1)],{type:'application/json'}));a.download='cosmic-journal-backup.json';a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000);say('Backup downloaded. Keep it somewhere safe.')};
$('jRestore').onclick=()=>$('jFile').click();
$('jFile').onchange=async e=>{const f=e.target.files[0];e.target.value='';if(!f)return;try{if(merge(JSON.parse(await f.text()))){save();render();say('Backup restored: '+D.notes.length+' notes and '+D.tasks.length+' tasks now in your journal.')}else say('That file is not a SKYTRACE journal backup.')}catch(err){say('That file could not be read.')}};
$('jLink').onclick=async()=>{if(!window.showSaveFilePicker){say('Your browser cannot link a file. Use Backup (.json) in Chrome, Edge or the desktop app.');return}
 try{if(fh){fh=null;await idb('del');status();$('jLink').textContent='Link a save file';return}
  const h=await showSaveFilePicker({suggestedName:'cosmic-journal-data.json',types:[{description:'Journal data',accept:{'application/json':['.json']}}]});
  try{const t=await(await h.getFile()).text();if(t.trim())merge(JSON.parse(t))}catch(e){}
  fh=h;await idb('set',h);$('jLink').textContent='Unlink save file';save();render()}catch(e){}};
(async()=>{const h=await idb('get');if(!h||!h.queryPermission){status();return}fh=h;$('jLink').textContent='Unlink save file';
 try{if(await h.queryPermission({mode:'readwrite'})==='granted'){try{merge(JSON.parse(await(await h.getFile()).text()));render()}catch(e){}status();say('Saved to file: '+h.name)}
 else{say('Your save file ('+h.name+') needs permission. Click here to load it again.');$('jSave').style.cursor='pointer';$('jSave').onclick=async()=>{if(await h.requestPermission({mode:'readwrite'})==='granted'){try{merge(JSON.parse(await(await h.getFile()).text()))}catch(e){}save();render();say('Reconnected: '+h.name);$('jSave').style.cursor='';$('jSave').onclick=null}}}}catch(e){status()}})();
// tab
const nav=$('nav'),tab=document.createElement('button');tab.textContent='Cosmic Journal';nav.append(tab);
[...nav.children].forEach(b=>b.addEventListener('click',()=>{const on=b===tab;$('journal').hidden=!on;if(on){[...nav.children].forEach(x=>x.className=x===b?'on':'');['map','solar','deep','universe'].forEach(i=>{const e=$(i);if(e)e.hidden=true});$('soon').style.display='none';render()}}));
render()})();
</script>
</body>
</html>
