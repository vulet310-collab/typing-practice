<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Typing Practice</title>

<style>

body{
font-family: Arial, sans-serif;
background:#0f172a;
color:white;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
margin:0;
}

.container{
width:700px;
background:#1e293b;
padding:30px;
border-radius:10px;
box-shadow:0 10px 30px rgba(0,0,0,0.5);
}

h1{
text-align:center;
}

#text{
font-size:22px;
margin:20px 0;
line-height:1.6;
}

textarea{
width:100%;
height:120px;
font-size:18px;
padding:10px;
border-radius:5px;
border:none;
outline:none;
}

.stats{
display:flex;
justify-content:space-between;
margin-top:15px;
font-size:18px;
}

button{
margin-top:20px;
padding:10px 20px;
font-size:16px;
background:#38bdf8;
border:none;
border-radius:5px;
cursor:pointer;
}

.correct{
color:#22c55e;
}

.incorrect{
color:#ef4444;
}

footer{
margin-top:20px;
text-align:center;
font-size:14px;
color:#94a3b8;
}

</style>
</head>

<body>

<div class="container">

<h1>Typing Practice</h1>

<div id="text"></div>

<textarea id="input" placeholder="Start typing here..."></textarea>

<div class="stats">
<div>Time: <span id="time">0</span>s</div>
<div>WPM: <span id="wpm">0</span></div>
<div>Accuracy: <span id="accuracy">100</span>%</div>
</div>

<button onclick="startTest()">Restart</button>

<footer>
Website Owner: <strong>Md. Sifat Islam</strong> 🚀
</footer>

</div>

<script>

const sentences = [
"The quick brown fox jumps over the lazy dog.",
"Typing practice makes your typing speed faster.",
"Practice typing every day to improve speed.",
"Fast typing helps you work more efficiently.",
"Technology makes learning easier."
];

let startTime;
let timerInterval;

const textDisplay=document.getElementById("text");
const input=document.getElementById("input");

function startTest(){

clearInterval(timerInterval);

input.value="";
input.disabled=false;

const randomSentence=sentences[Math.floor(Math.random()*sentences.length)];

textDisplay.innerHTML=randomSentence
.split("")
.map(letter=>`<span>${letter}</span>`)
.join("");

startTime=new Date();

timerInterval=setInterval(updateStats,1000);

}

input.addEventListener("input",()=>{

const textSpans=document.querySelectorAll("#text span");
const typed=input.value.split("");

let correct=0;

textSpans.forEach((span,index)=>{

const letter=typed[index];

if(letter==null){
span.classList.remove("correct","incorrect");
}
else if(letter===span.innerText){
span.classList.add("correct");
span.classList.remove("incorrect");
correct++;
}
else{
span.classList.add("incorrect");
span.classList.remove("correct");
}

});

let accuracy=Math.floor((correct/typed.length)*100) || 100;

document.getElementById("accuracy").innerText=accuracy;

});

function updateStats(){

const time=Math.floor((new Date()-startTime)/1000);

document.getElementById("time").innerText=time;

const words=input.value.length/5;

const wpm=Math.floor((words/time)*60) || 0;

document.getElementById("wpm").innerText=wpm;

}

startTest();

</script>

</body>
</html>
