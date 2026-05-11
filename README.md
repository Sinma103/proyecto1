<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>EduSol SPA</title>

<!-- Bootstrap -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- SweetAlert2 -->
<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

<style>

:root{
    --bg:#4da3ff;
    --text:#ffffff;
    --panel:#ffffff;
    --panelText:#222;
}

body.dark{
    --bg:#071c33;
    --text:#ffffff;
    --panel:#1d1d1d;
    --panelText:#fff;
}

body{
    margin:0;
    overflow-x:hidden;
    background:var(--bg);
    color:var(--text);
    font-family:Arial, Helvetica, sans-serif;
    transition:0.5s;
}

/* =========================
   PANTALLA PRINCIPAL
========================= */

#mainMenu{
    width:100%;
    height:100vh;
    position:relative;
    display:flex;
    justify-content:center;
    align-items:center;
}

/* SOL */

.sun-container{
    position:relative;
    width:700px;
    height:700px;
}

.sun{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%, -50%);
    width:240px;
    height:240px;
    border-radius:50%;
    background:radial-gradient(circle,#ffe600,#ffb700);
    box-shadow:
        0 0 30px #ffea00,
        0 0 60px #ffd500,
        0 0 100px #ffbb00;
    z-index:5;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
}

/* CARA FELIZ */

.face{
    position:relative;
    width:120px;
    height:120px;
}

.eye{
    width:18px;
    height:18px;
    background:#000;
    border-radius:50%;
    position:absolute;
    top:30px;
}

.eye.left{
    left:20px;
}

.eye.right{
    right:20px;
}

.smile{
    width:70px;
    height:35px;
    border-bottom:6px solid #000;
    border-radius:0 0 80px 80px;
    position:absolute;
    bottom:20px;
    left:25px;
}

/* RAYOS */

.ray{
    position:absolute;
    width:260px;
    height:55px;
    background:#ffc400;
    border-radius:30px;
    transform-origin:left center;
    cursor:pointer;
    transition:0.3s;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:bold;
    color:#222;
    font-size:18px;
    box-shadow:0 0 20px rgba(255,217,0,0.8);
}

.ray:hover{
    transform:scale(1.08);
    filter:brightness(1.1);
}

.ray span{
    transform:rotate(0deg);
}

/* Posiciones */

.r1{ top:50%; left:50%; transform:rotate(0deg) translate(160px,-50%);}
.r2{ top:50%; left:50%; transform:rotate(90deg) translate(160px,-50%);}
.r3{ top:50%; left:50%; transform:rotate(180deg) translate(160px,-50%);}
.r4{ top:50%; left:50%; transform:rotate(270deg) translate(160px,-50%);}

.r1 span{ transform:rotate(0deg);}
.r2 span{ transform:rotate(-90deg);}
.r3 span{ transform:rotate(-180deg);}
.r4 span{ transform:rotate(-270deg);}

/* ======================
    MODULOS
====================== */

.module{
    display:none;
    min-height:100vh;
    padding:30px;
}

.activeModule{
    display:block;
}

.panel{
    background:var(--panel);
    color:var(--panelText);
    border-radius:20px;
    padding:30px;
    box-shadow:0 0 20px rgba(0,0,0,.3);
}

.backBtn{
    margin-bottom:20px;
}

/* ======================
    SOPA DE LETRAS
====================== */

.grid{
    display:grid;
    grid-template-columns:repeat(10,50px);
    gap:3px;
    justify-content:center;
}

.cell{
    width:50px;
    height:50px;
    background:#f2f2f2;
    border:2px solid #ccc;
    display:flex;
    justify-content:center;
    align-items:center;
    cursor:pointer;
    font-weight:bold;
    font-size:20px;
    user-select:none;
}

.selected{
    background:#ffdd57;
}

.found{
    background:#00d084 !important;
    color:white;
}

/* ======================
    QUIZ
====================== */

.option{
    cursor:pointer;
    transition:0.3s;
}

.option:hover{
    transform:scale(1.03);
}

/* ======================
    SNAKE
====================== */

canvas{
    background:#111;
    border:5px solid #fff;
    display:block;
    margin:auto;
}

/* ======================
    CRUCIGRAMA
====================== */

.crossword{
    display:grid;
    grid-template-columns:repeat(10,50px);
    gap:3px;
    justify-content:center;
}

.crossword input{
    width:50px;
    height:50px;
    text-align:center;
    font-size:22px;
    text-transform:uppercase;
    font-weight:bold;
}

.black{
    background:#000;
}

.toggleMode{
    position:absolute;
    top:20px;
    right:20px;
    z-index:999;
}

</style>
</head>
<body>

<!-- BOTON MODO OSCURO -->
<button class="btn btn-dark toggleMode" onclick="toggleMode()">
🌙 Modo
</button>

<!-- =========================
     MENU SOL
========================= -->

<section id="mainMenu">

<div class="sun-container">

    <div class="ray r1" onclick="openModule('sopa')">
        <span>🐾 SOPA DE LETRAS</span>
    </div>

    <div class="ray r2" onclick="openModule('quiz')">
        <span>🧠 CULTURA GENERAL</span>
    </div>

    <div class="ray r3" onclick="openModule('snake')">
        <span>🐍 SNAKE GAME</span>
    </div>

    <div class="ray r4" onclick="openModule('crossword')">
        <span>🎤 CRUCIGRAMA POP</span>
    </div>

    <div class="sun">
        <div class="face">
            <div class="eye left"></div>
            <div class="eye right"></div>
            <div class="smile"></div>
        </div>
    </div>

</div>

</section>

<!-- =========================
     SOPA DE LETRAS
========================= -->

<section id="sopa" class="module">

<div class="container">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel text-center">

<h1>🐾 Sopa de Letras - Animales</h1>

<h5>Busca estas palabras:</h5>

<p>
GATO - PERRO - LEON - TIGRE
</p>

<div class="grid" id="wordGrid"></div>

</div>

</div>

</section>

<!-- =========================
     QUIZ
========================= -->

<section id="quiz" class="module">

<div class="container">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1 class="text-center">🧠 Preguntas de Cultura General</h1>

<div id="quizBox" class="mt-4"></div>

</div>

</div>

</section>

<!-- =========================
     SNAKE
========================= -->

<section id="snake" class="module">

<div class="container text-center">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1>🐍 Snake Game</h1>

<p>Usa las flechas del teclado</p>

<canvas id="game" width="500" height="500"></canvas>

</div>

</div>

</section>

<!-- =========================
     CRUCIGRAMA
========================= -->

<section id="crossword" class="module">

<div class="container">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel text-center">

<h1>🎤 Crucigrama Pop</h1>

<p>Escribe nombres de cantantes famosos</p>

<div class="crossword mt-4">

<input maxlength="1">
<input maxlength="1">
<input maxlength="1">
<input maxlength="1">
<input maxlength="1">

<div class="black"></div>

<input maxlength="1">
<input maxlength="1">
<input maxlength="1">
<input maxlength="1">

</div>

<br>

<button class="btn btn-success" onclick="checkCrossword()">
Verificar
</button>

</div>

</div>

</section>

<script>

/* ======================
    MODO OSCURO
====================== */

function toggleMode(){
    document.body.classList.toggle("dark");
}

/* ======================
    SPA
====================== */

function openModule(id){

    document.getElementById("mainMenu").style.display="none";

    document.querySelectorAll(".module").forEach(m=>{
        m.classList.remove("activeModule");
    });

    document.getElementById(id).classList.add("activeModule");

    if(id==="snake"){
        startGame();
    }
}

function goHome(){

    document.querySelectorAll(".module").forEach(m=>{
        m.classList.remove("activeModule");
    });

    document.getElementById("mainMenu").style.display="flex";
}

/* ======================
    SOPA DE LETRAS
====================== */

const letters = [
"G","A","T","O","X","L","M","P","Q","R",
"P","E","R","R","O","A","B","C","D","E",
"L","E","O","N","S","T","U","V","W","X",
"T","I","G","R","E","Y","Z","A","B","C",
"D","E","F","G","H","I","J","K","L","M",
"N","O","P","Q","R","S","T","U","V","W",
"X","Y","Z","A","B","C","D","E","F","G",
"H","I","J","K","L","M","N","O","P","Q",
"R","S","T","U","V","W","X","Y","Z","A",
"B","C","D","E","F","G","H","I","J","K"
];

const grid = document.getElementById("wordGrid");

letters.forEach(letter=>{

    const div=document.createElement("div");

    div.classList.add("cell");

    div.textContent=letter;

    div.onclick=()=>{

        div.classList.toggle("selected");
    };

    grid.appendChild(div);
});

/* ======================
    QUIZ
====================== */

const questions = [

{
q:"¿Capital de Francia?",
o:["Madrid","París","Roma","Lisboa"],
a:"París"
},

{
q:"¿Planeta rojo?",
o:["Marte","Venus","Júpiter","Saturno"],
a:"Marte"
},

{
q:"¿Quién pintó la Mona Lisa?",
o:["Da Vinci","Picasso","Van Gogh","Dalí"],
a:"Da Vinci"
}

];

let current=0;
let score=0;

function loadQuiz(){

    if(current>=questions.length){

        Swal.fire({
            title:"Quiz terminado",
            text:"Puntaje: "+score+"/"+questions.length,
            icon:"success"
        });

        return;
    }

    const q=questions[current];

    let html=`
    <h3>${q.q}</h3>
    <div class="row mt-4">
    `;

    q.o.forEach(op=>{

        html+=`
        <div class="col-md-6 mb-3">
            <div class="card option p-3 text-center"
            onclick="answer('${op}')">
                ${op}
            </div>
        </div>
        `;
    });

    html+="</div>";

    document.getElementById("quizBox").innerHTML=html;
}

function answer(op){

    if(op===questions[current].a){

        score++;

        Swal.fire({
            title:"Correcto",
            icon:"success"
        });

    }else{

        Swal.fire({
            title:"Incorrecto",
            icon:"error"
        });
    }

    current++;

    loadQuiz();
}

loadQuiz();

/* ======================
    SNAKE
====================== */

const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let snake;
let food;
let dx;
let dy;
let gameLoop;

function startGame(){

    snake=[{x:10,y:10}];

    food={
        x:5,
        y:5
    };

    dx=1;
    dy=0;

    clearInterval(gameLoop);

    gameLoop=setInterval(drawGame,120);
}

document.addEventListener("keydown",e=>{

    if(e.key==="ArrowUp"){
        dx=0;
        dy=-1;
    }

    if(e.key==="ArrowDown"){
        dx=0;
        dy=1;
    }

    if(e.key==="ArrowLeft"){
        dx=-1;
        dy=0;
    }

    if(e.key==="ArrowRight"){
        dx=1;
        dy=0;
    }
});

function drawGame(){

    ctx.fillStyle="#111";
    ctx.fillRect(0,0,500,500);

    snake.unshift({
        x:snake[0].x+dx,
        y:snake[0].y+dy
    });

    if(
        snake[0].x===food.x &&
        snake[0].y===food.y
    ){

        food={
            x:Math.floor(Math.random()*20),
            y:Math.floor(Math.random()*20)
        };

    }else{
        snake.pop();
    }

    ctx.fillStyle="red";

    ctx.fillRect(food.x*25,food.y*25,25,25);

    ctx.fillStyle="lime";

    snake.forEach(s=>{

        ctx.fillRect(s.x*25,s.y*25,25,25);
    });

    if(
        snake[0].x<0 ||
        snake[0].y<0 ||
        snake[0].x>=20 ||
        snake[0].y>=20
    ){

        clearInterval(gameLoop);

        Swal.fire({
            title:"Game Over",
            text:"Perdiste 😢",
            icon:"error"
        });
    }
}

/* ======================
    CRUCIGRAMA
====================== */

function checkCrossword(){

    Swal.fire({
        title:"Revisión completada",
        text:"¡Buen intento!",
        icon:"info"
    });
}

</script>

</body>
</html>
