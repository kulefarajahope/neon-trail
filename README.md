<!DOCTYPE html>
<html>
<head>
<title>Neon Trail</title>
<style>
body {
    text-align: center;
    background: black;
    color: lime;
    font-family: Arial;
}
canvas {
    background: #111;
    display: none;
}
#menu, #loading, #controls {
    margin-top: 20px;
}
button {
    padding: 10px;
    margin: 5px;
    font-size: 16px;
}
#score {
    font-size: 20px;
    margin-top: 10px;
}
#controls button {
    width: 60px;
    height: 60px;
    font-size: 24px;
}
</style>
</head>

<body>

<h1>NEON TRAIL</h1>

<div id="loading">
    <h2>Loading Game...</h2>
</div>

<div id="menu" style="display:none;">
    <h2>Select Level</h2>
    <button onclick="startGame(200)">Easy</button>
    <button onclick="startGame(120)">Medium</button>
    <button onclick="startGame(70)">Hard</button>
</div>

<div id="score"></div>

<canvas id="game" width="400" height="400"></canvas>

<div id="controls" style="display:none;">
    <div>
        <button onclick="setDirection(0, -1)">⬆</button>
    </div>
    <div>
        <button onclick="setDirection(-1, 0)">⬅</button>
        <button onclick="pauseGame()">⏸</button>
        <button onclick="setDirection(1, 0)">➡</button>
    </div>
    <div>
        <button onclick="setDirection(0, 1)">⬇</button>
    </div>
    <button onclick="restartGame()">Restart</button>
</div>

<audio id="eatSound" src="https://freesound.org/data/previews/337/337049_6249366-lq.mp3"></audio>
<audio id="gameOverSound" src="https://freesound.org/data/previews/331/331912_3248244-lq.mp3"></audio>

<script>
let canvas = document.getElementById("game");
let ctx = canvas.getContext("2d");

let box = 20;
let snake, food, dx, dy, game, speed, paused;
let score = 0;

let eatSound = document.getElementById("eatSound");
let gameOverSound = document.getElementById("gameOverSound");

// Loading animation (3 seconds)
setTimeout(() => {
    document.getElementById("loading").style.display = "none";
    document.getElementById("menu").style.display = "block";
}, 3000);

function startGame(s) {
    speed = s;
    paused = false;
    score = 0;
    dx = box;
    dy = 0;
    snake = [{x: 200, y: 200}];
    food = {x: Math.floor(Math.random()*20)*box, y: Math.floor(Math.random()*20)*box};

    document.getElementById("menu").style.display = "none";
    canvas.style.display = "block";
    document.getElementById("controls").style.display = "block";

    updateScore();
    game = setInterval(draw, speed);
}

function pauseGame() {
    if (paused) {
        game = setInterval(draw, speed);
        paused = false;
    } else {
        clearInterval(game);
        paused = true;
    }
}

function restartGame() {
    clearInterval(game);
    startGame(speed);
}

function updateScore() {
    document.getElementById("score").innerText = "Score: " + score;
}

document.addEventListener("keydown", function(e){
    if(e.keyCode == 37 && dx == 0){ dx = -box; dy = 0; }
    else if(e.keyCode == 38 && dy == 0){ dx = 0; dy = -box; }
    else if(e.keyCode == 39 && dx == 0){ dx = box; dy = 0; }
    else if(e.keyCode == 40 && dy == 0){ dx = 0; dy = box; }
});

function setDirection(x, y){
    if((x != 0 && dx == 0) || (y != 0 && dy == 0)){
        dx = x*box;
        dy = y*box;
    }
}

function draw() {
    ctx.fillStyle = "#111";
    ctx.fillRect(0,0,400,400);

    for(let i=0;i<snake.length;i++){
        ctx.fillStyle = (i==0) ? "lime" : "green";
        ctx.fillRect(snake[i].x, snake[i].y, box, box);
    }

    ctx.fillStyle = "red";
    ctx.fillRect(food.x, food.y, box, box);

    let headX = snake[0].x + dx;
    let headY = snake[0].y + dy;

    if(headX == food.x && headY == food.y){
        food = {x: Math.floor(Math.random()*20)*box, y: Math.floor(Math.random()*20)*box};
        score++;
        updateScore();
        eatSound.play();
    } else {
        snake.pop();
    }

    let newHead = {x: headX, y: headY};

    if(headX < 0 || headY < 0 || headX >= 400 || headY >= 400 || collision(newHead)){
        clearInterval(game);
        gameOverSound.play();
        alert("Game Over! Your score: " + score);
    }

    snake.unshift(newHead);
}

function collision(head){
    for(let i=1;i<snake.length;i++){
        if(head.x == snake[i].x && head.y == snake[i].y){
            return true;
        }
    }
    return false;
}
</script>

</body>
</html>
