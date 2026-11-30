
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101114">
<title>OpenColor Toolkit</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101114;color:#eee;font-family:Arial,sans-serif;padding:20px}
main{max-width:900px;margin:auto}
header{padding:25px 0}
h1{font-size:34px;margin:0}
h2{font-size:20px;margin-top:30px}
p,.muted{color:#aaa;line-height:1.6}
.panel{background:#1b1d22;padding:18px;border:1px solid #303239;border-radius:14px;margin:16px 0}
select,input,button{font:inherit;border-radius:8px;padding:12px}
select{width:100%;background:#292b32;color:white;border:1px solid #444}
button{border:0;background:#d6aa77;color:#171717;font-weight:bold;cursor:pointer}
button.secondary{background:#34363d;color:white}
button:active{opacity:.8}
.palette{display:grid;grid-template-columns:repeat(5,1fr);gap:9px;margin-top:15px}
.swatch{background:#25272d;border-radius:9px;overflow:hidden}
.chip{height:110px}
.hex{text-align:center;padding:9px 3px;font-size:12px}
.swatch button{width:100%;padding:8px;border-radius:0;font-size:12px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.actions button{flex:1}
input[type=color]{height:48px;width:100%;background:#25272d;border:0}
input[type=file]{width:100%;color:#aaa}
#preview{max-width:100%;max-height:300px;border-radius:10px;display:none;margin-top:12px}
footer{text-align:center;color:#777;margin:40px 0;font-size:12px}
label{display:block;margin:12px 0 7px}
@media(max-width:520px){.palette{grid-template-columns:repeat(2,1fr)}}
</style>
</head>
<body>
<main>
<header>
<p style="color:#d6aa77">OPEN SOURCE · FILMMAKER TOOLS</p>
<h1>OpenColor Toolkit</h1>
<p>Your creative companion for cinematic color inspiration.</p>
</header>

<section class="panel">
<h2>01 — Cinematic Palette Generator</h2>
<label for="mood">Choose your visual mood</label>
<select id="mood">
<option value="forest">Moody Teal Forest</option>
<option value="sunset">Golden Sunset</option>
<option value="film">Vintage Film</option>
<option value="arctic">Cold Arctic</option>
<option value="earth">Earthy Documentary</option>
<option value="noir">Cinematic Noir</option>
<option value="desert">Desert Cinema</option>
<option value="ocean">Deep Ocean</option>
</select>
<div class="actions">
<button onclick="generate()">Generate Palette</button>
<button class="secondary" onclick="shuffle()">Surprise Me</button>
</div>
<div id="palette" class="palette"></div>
<button class="secondary" style="width:100%;margin-top:12px" onclick="exportPalette()">Export Palette (.txt)</button>
</section>

<section class="panel">
<h2>02 — Custom Color Picker</h2>
<p>Choose a color and copy its HEX code.</p>
<input type="color" id="picker" value="#294C49">
<p id="picked">#294C49</p>
<button onclick="copy(document.getElementById('picker').value)">Copy HEX</button>
</section>

<section class="panel">
<h2>03 — Color Harmony</h2>
<p>Explore complementary and analogous colors.</p>
<label for="base">Base color</label>
<input type="color" id="base" value="#4C8178">
<label for="harmony">Harmony type</label>
<select id="harmony">
<option value="complement">Complementary</option>
<option value="analogous">Analogous</option>
<option value="triadic">Triadic</option>
</select>
<button style="width:100%;margin-top:12px" onclick="makeHarmony()">Generate Harmony</button>
<div id="harmonyResult" class="palette"></div>
</section>

<section class="panel">
<h2>04 — Reference Image Color Extractor</h2>
<p>Upload a film still or photograph. We'll extract its dominant colors in your browser.</p>
<input type="file" id="photo" accept="image/*">
<img id="preview" alt="Uploaded reference">
<button style="width:100%;margin-top:12px" onclick="extract()">Extract Colors</button>
<div id="extracted" class="palette"></div>
<p class="muted">Images are processed locally in your browser, not uploaded to a server.</p>
</section>

<section class="panel">
<h2>05 — Premiere Pro Color Workflow</h2>
<ol style="color:#ccc;line-height:2">
<li>Organize and label your footage.</li>
<li>Correct exposure and white balance.</li>
<li>Balance contrast and tonal range.</li>
<li>Shape shadows, midtones and highlights.</li>
<li>Build your creative color look.</li>
<li>Match shots across the sequence.</li>
<li>Check skin tones and saturation.</li>
<li>Review the final export on different displays.</li>
</ol>
<p class="muted">A general workflow guide. Adjust the order to suit your footage and color-management setup.</p>
</section>

<footer>OpenColor Toolkit · Free and Open Source · MIT License</footer>
</main>

<script>
const palettes={
forest:["#142B2A","#254C46","#55776A","#A6A58C","#D4C6A1"],
sunset:["#402C3B","#914F46","#D17A50","#E7B46A","#F3D9A0"],
film:["#302D27","#625849","#8D8066","#B5A184","#D5C6A7"],
arctic:["#142A3B","#31536B","#658A9C","#A9C5CC","#E0E8E8"],
earth:["#30291F","#66513A","#968064","#B8A486","#D8CCB2"],
noir:["#101114","#292B32","#55545A","#99969A","#E4DED6"],
desert:["#593C2E","#986344","#C18B5A","#D8B47B","#EBD6AC"],
ocean:["#071F30","#123D50","#236477","#55939A","#B5D0C7"]
};

let current=[];

function draw(colors,id){
const el=document.getElementById(id);
el.innerHTML="";
colors.forEach(c=>{
const item=document.createElement("div");
item.className="swatch";
const chip=document.createElement("div");
chip.className="chip";
chip.style.background=c;
const hex=document.createElement("div");
hex.className="hex";
hex.textContent=c;
const btn=document.createElement("button");
btn.textContent="Copy HEX";
btn.onclick=()=>copy(c);
item.append(chip,hex,btn);
el.appendChild(item);
});
}

function generate(){
current=palettes[document.getElementById("mood").value];
draw(current,"palette");
}

function shuffle(){
const keys=Object.keys(palettes);
document.getElementById("mood").value=keys[Math.floor(Math.random()*keys.length)];
generate();
}

async function copy(value){
try{
await navigator.clipboard.writeText(value);
alert(value+" copied!");
}catch(e){
prompt("Copy this color:",value);
}
}

function exportPalette(){
if(!current.length)return;
const textData="OpenColor Toolkit Palette\n"+current.join("\n");
const blob=new Blob([textData],{type:"text/plain"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download="opencolor-palette.txt";
a.click();
URL.revokeObjectURL(url);
}

document.getElementById("picker").addEventListener("input",e=>{
document.getElementById("picked").textContent=e.target.value.toUpperCase();
});

function hexToHsl(hex){
let r=parseInt(hex.slice(1,3),16)/255;
let g=parseInt(hex.slice(3,5),16)/255;
let b=parseInt(hex.slice(5,7),16)/255;
let max=Math.max(r,g,b),min=Math.min(r,g,b);
let h=0,s=0,l=(max+min)/2;
if(max!==min){
let d=max-min;
s=l>0.5?d/(2-max-min):d/(max+min);
switch(max){
case r:h=(g-b)/d+(g<b?6:0);break;
case g:h=(b-r)/d+2;break;
case b:h=(r-g)/d+4;break;
}
h*=60;
}
return [h,s*100,l*100];
}

function hslToHex(h,s,l){
s/=100;l/=100;
let a=s*Math.min(l,1-l);
let f=n=>{
let k=(n+h/30)%12;
let color=l-a*Math.max(-1,Math.min(k-3,9-k,1));
return Math.round(255*color).toString(16).padStart(2,"0");
};
return "#"+f(0)+f(8)+f(4);
}

function makeHarmony(){
let [h,s,l]=hexToHsl(document.getElementById("base").value);
let type=document.getElementById("harmony").value;
let angles=type==="complement"?[0,180]:
type==="analogous"?[-30,0,30]:[0,120,240];
draw(angles.map(a=>hslToHex((h+a+360)%360,s,l)),"harmonyResult");
}

document.getElementById("photo").addEventListener("change",e=>{
const file=e.target.files[0];
if(!file)return;
const img=document.getElementById("preview");
img.src=URL.createObjectURL(file);
img.style.display="block";
});

function extract(){
const img=document.getElementById("preview");
if(!img.src||!img.complete||!img.naturalWidth){
alert("Please upload an image first.");
return;
}
const canvas=document.createElement("canvas");
const size=100;
canvas.width=size;
canvas.height=size;
const ctx=canvas.getContext("2d",{willReadFrequently:true});
ctx.drawImage(img,0,0,size,size);
const data=ctx.getImageData(0,0,size,size).data;
const buckets={};
for(let i=0;i<data.length;i+=16){
const r=Math.round(data[i]/32)*32;
const g=Math.round(data[i+1]/32)*32;
const b=Math.round(data[i+2]/32)*32;
const key=[r,g,b].map(v=>Math.min(v,255));
const k=key.join(",");
buckets[k]=(buckets[k]||0)+1;
}
const sorted=Object.entries(buckets).sort((a,b)=>b[1]-a[1]).slice(0,5);
const colors=sorted.map(([key])=>{
return "#"+key.split(",").map(v=>Number(v).toString(16).padStart(2,"0")).join("");
});
draw(colors,"extracted");
}
generate();
makeHarmony();
</script>
</body>
</html>
