<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CapacitorX Pro | Physics Simulator</title>

<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Cairo',sans-serif;
}

body{
background:
radial-gradient(circle at top,#1e3a8a 0%,#0f172a 40%,#020617 100%);
min-height:100vh;
overflow:hidden;
color:white;
display:flex;
justify-content:center;
align-items:center;
padding:20px;
}

body::before{
content:'';
position:absolute;
width:700px;
height:700px;
background:#00d9ff;
filter:blur(180px);
opacity:.15;
border-radius:50%;
animation:float 8s infinite ease-in-out;
}

@keyframes float{
0%,100%{transform:translateY(0)}
50%{transform:translateY(-25px)}
}

.app{
width:100%;
max-width:1400px;
background:rgba(255,255,255,.05);
border:1px solid rgba(255,255,255,.08);
backdrop-filter:blur(18px);
border-radius:35px;
padding:30px;
position:relative;
z-index:10;
box-shadow:
0 0 40px rgba(0,0,0,.5),
inset 0 0 20px rgba(255,255,255,.03);
}

.header{
display:flex;
justify-content:space-between;
align-items:center;
margin-bottom:25px;
flex-wrap:wrap;
gap:20px;
}

.logo{
font-size:34px;
font-weight:800;
background:linear-gradient(90deg,#00e5ff,#60a5fa,#ffffff);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.authors{
display:flex;
gap:15px;
flex-wrap:wrap;
}

.badge{
padding:12px 22px;
background:rgba(255,255,255,.06);
border-radius:18px;
font-weight:700;
border:1px solid rgba(255,255,255,.08);
box-shadow:0 8px 20px rgba(0,0,0,.2);
}

.grid{
display:grid;
grid-template-columns:1.1fr .9fr;
gap:25px;
}

.card{
background:rgba(255,255,255,.04);
border:1px solid rgba(255,255,255,.08);
border-radius:30px;
padding:25px;
position:relative;
overflow:hidden;
}

.card::before{
content:'';
position:absolute;
inset:0;
background:linear-gradient(130deg,rgba(255,255,255,.04),transparent);
pointer-events:none;
}

.title{
font-size:24px;
font-weight:800;
margin-bottom:20px;
color:#dbeafe;
}

.simulator{
height:500px;
position:relative;
display:flex;
justify-content:center;
align-items:center;
}

.wire{
position:absolute;
width:75%;
height:6px;
background:#00d9ff;
border-radius:30px;
box-shadow:0 0 25px #00d9ff;
}

.capacitor{
display:flex;
gap:25px;
position:absolute;
z-index:2;
}

.plate{
width:18px;
height:170px;
border-radius:12px;
background:linear-gradient(#fff,#00d9ff);
box-shadow:0 0 35px #00d9ff;
transition:.3s;
}

.electron{
position:absolute;
width:18px;
height:18px;
background:#00d9ff;
border-radius:50%;
box-shadow:0 0 20px #00d9ff;
opacity:0;
}

.switch{
position:absolute;
top:80px;
right:120px;
width:120px;
height:12px;
background:#334155;
border-radius:20px;
transform-origin:left center;
transition:.4s;
}

.switch.on{
transform:rotate(0deg);
background:#00ff9d;
box-shadow:0 0 20px #00ff9d;
}

.switch.off{
transform:rotate(-35deg);
}

.panel{
display:flex;
flex-direction:column;
gap:18px;
}

.box{
background:rgba(255,255,255,.05);
padding:18px;
border-radius:20px;
border:1px solid rgba(255,255,255,.07);
}

.box label{
display:block;
margin-bottom:10px;
font-weight:700;
color:#7dd3fc;
}

select,
input{
width:100%;
padding:14px;
border:none;
border-radius:15px;
background:#0f172a;
color:white;
font-size:16px;
outline:none;
}

.buttons{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:12px;
margin-top:10px;
}

button{
padding:14px;
border:none;
border-radius:18px;
font-size:16px;
font-weight:800;
cursor:pointer;
transition:.3s;
color:white;
}

.start{
background:linear-gradient(90deg,#00c853,#00ff95);
}

.stop{
background:linear-gradient(90deg,#ff1744,#ff5252);
}

.reset{
background:linear-gradient(90deg,#2979ff,#00b0ff);
}

button:hover{
transform:translateY(-3px) scale(1.02);
}

.meter{
height:24px;
background:#0f172a;
border-radius:30px;
overflow:hidden;
margin-top:12px;
}

.fill{
height:100%;
width:0%;
background:linear-gradient(90deg,#00e5ff,#0066ff);
border-radius:30px;
transition:.25s;
box-shadow:0 0 25px #00e5ff;
}

.readings{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:15px;
margin-top:15px;
}

.reading{
background:rgba(255,255,255,.04);
padding:18px;
border-radius:18px;
text-align:center;
border:1px solid rgba(255,255,255,.06);
}

.reading h3{
font-size:14px;
margin-bottom:10px;
color:#7dd3fc;
}

.reading span{
font-size:28px;
font-weight:800;
}

.footer{
margin-top:25px;
text-align:center;
color:#cbd5e1;
opacity:.8;
font-size:14px;
}

@media(max-width:950px){

.grid{
grid-template-columns:1fr;
}

.simulator{
height:350px;
}

.logo{
font-size:26px;
}

}

</style>
</head>

<body>

<div class="app">

<div class="header">

<div class="logo">
⚡ CapacitorX Pro
</div>

<div class="authors">

<div class="badge">
👨‍🏫 إعداد الأستاذ سيف
</div>

<div class="badge">
👨‍💻 إعداد الطالب ALI HAZIM
</div>

</div>

</div>

<div class="grid">

<!-- المحاكاة -->

<div class="card">

<div class="title">
⚡ المحاكاة الفيزيائية التفاعلية
</div>

<div class="simulator">

<div class="wire"></div>

<div class="switch off" id="switch"></div>

<div class="capacitor">
<div class="plate" id="plate1"></div>
<div class="plate" id="plate2"></div>
</div>

<div class="electron" id="e1"></div>
<div class="electron" id="e2"></div>
<div class="electron" id="e3"></div>

</div>

</div>

<!-- التحكم -->

<div class="card">

<div class="title">
🎛️ لوحة التحكم
</div>

<div class="panel">

<div class="box">

<label>اختر الفولتية</label>

<select id="voltage">
<option value="5">5V</option>
<option value="12">12V</option>
<option value="24">24V</option>
<option value="48">48V</option>
<option value="110">110V</option>
<option value="220">220V</option>
</select>

</div>

<div class="box">

<label>المقاومة (Ω)</label>

<input type="range" id="resistance"
min="1"
max="100"
value="50">

<div id="resText">50 Ω</div>

</div>

<div class="box">

<label>السعة (µF)</label>

<input type="range"
id="capacitance"
min="100"
max="5000"
value="2200">

<div id="capText">2200 µF</div>

</div>

<div class="buttons">

<button class="start" onclick="startSim()">
تشغيل
</button>

<button class="stop" onclick="stopSim()">
إيقاف
</button>

<button class="reset" onclick="resetSim()">
إعادة
</button>

</div>

<div class="box">

<label>نسبة الشحن</label>

<div class="meter">
<div class="fill" id="fill"></div>
</div>

</div>

<div class="readings">

<div class="reading">
<h3>الفولتية</h3>
<span id="voltValue">12V</span>
</div>

<div class="reading">
<h3>التيار</h3>
<span id="currentValue">0A</span>
</div>

<div class="reading">
<h3>المقاومة</h3>
<span id="ohmValue">50Ω</span>
</div>

<div class="reading">
<h3>السعة</h3>
<span id="capValue">2200</span>
</div>

</div>

</div>

</div>

</div>

<div class="footer">
Professional Physics Capacitor Charging Simulator © 2026
</div>

</div>

<script>

let running = false;
let progress = 0;
let interval;

const fill = document.getElementById("fill");
const voltage = document.getElementById("voltage");
const resistance = document.getElementById("resistance");
const capacitance = document.getElementById("capacitance");

const voltValue = document.getElementById("voltValue");
const currentValue = document.getElementById("currentValue");
const ohmValue = document.getElementById("ohmValue");
const capValue = document.getElementById("capValue");

const resText = document.getElementById("resText");
const capText = document.getElementById("capText");

const sw = document.getElementById("switch");

const electrons = [
document.getElementById("e1"),
document.getElementById("e2"),
document.getElementById("e3")
];

voltage.onchange = updateData;
resistance.oninput = updateData;
capacitance.oninput = updateData;

function updateData(){

voltValue.innerText = voltage.value + "V";

ohmValue.innerText = resistance.value + "Ω";

capValue.innerText = capacitance.value;

resText.innerText = resistance.value + " Ω";

capText.innerText = capacitance.value + " µF";

let current =
(voltage.value / resistance.value).toFixed(2);

currentValue.innerText = current + "A";

}

function startSim(){

if(running) return;

running = true;

sw.classList.remove("off");
sw.classList.add("on");

interval = setInterval(()=>{

progress += 1;

if(progress > 100){
progress = 100;
}

fill.style.width = progress + "%";

animateElectrons();

},80);

}

function stopSim(){

running = false;

sw.classList.remove("on");
sw.classList.add("off");

clearInterval(interval);

electrons.forEach(e=>{
e.style.opacity = 0;
});

}

function resetSim(){

progress = 0;

fill.style.width = "0%";

stopSim();

}

function animateElectrons(){

electrons.forEach((e,i)=>{

e.style.opacity = 1;

e.animate([

{
transform:"translateX(-300px)"
},

{
transform:"translateX(300px)"
}

],{

duration:2000,
iterations:1,
delay:i*200

});

});

}

updateData();

</script>

</body>
</html>
