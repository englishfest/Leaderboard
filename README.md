# Leaderboard
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Leaderboard</title>

  <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">

  <h1>🏆 Leaderboard</h1>

  <div class="add-player">
    <input type="text" id="playerName" placeholder="Oyuncu adı">
    <input type="number" id="playerScore" placeholder="Skor">
    <button onclick="addPlayer()">Ekle</button>
  </div>

  <div id="leaderboard"></div>

</div>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#0f172a;
  color:white;
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:20px;
}

.container{
  width:100%;
  max-width:700px;
}

h1{
  text-align:center;
  margin-bottom:25px;
  font-size:42px;
}

.add-player{
  display:flex;
  gap:10px;
  margin-bottom:25px;
}

.add-player input{
  flex:1;
  padding:14px;
  border:none;
  border-radius:10px;
  background:#1e293b;
  color:white;
  font-size:16px;
}

.add-player button{
  padding:14px 20px;
  border:none;
  border-radius:10px;
  background:#3b82f6;
  color:white;
  cursor:pointer;
  font-weight:bold;
  transition:.2s;
}

.add-player button:hover{
  background:#2563eb;
}

.player{
  background:#1e293b;
  padding:18px;
  border-radius:14px;
  margin-bottom:14px;

  display:flex;
  justify-content:space-between;
  align-items:center;

  animation:fade .3s ease;
}

.left{
  display:flex;
  align-items:center;
  gap:15px;
}

.rank{
  width:40px;
  height:40px;
  border-radius:50%;
  background:#3b82f6;

  display:flex;
  justify-content:center;
  align-items:center;

  font-weight:bold;
}

.name{
  font-size:18px;
  font-weight:bold;
}

.score{
  font-size:22px;
  color:#38bdf8;
  font-weight:bold;
}

.actions{
  display:flex;
  gap:10px;
}

.actions button{
  border:none;
  padding:8px 12px;
  border-radius:8px;
  cursor:pointer;
  color:white;
}

.up{
  background:#22c55e;
}

.down{
  background:#f59e0b;
}

.delete{
  background:#ef4444;
}

@keyframes fade{
  from{
    opacity:0;
    transform:translateY(10px);
  }
  to{
    opacity:1;
    transform:translateY(0);
  }
}let players = [
  { name: "Ahmet", score: 120 },
  { name: "Mehmet", score: 90 },
  { name: "Ayşe", score: 200 }
];

const leaderboard = document.getElementById("leaderboard");

function renderLeaderboard(){

  players.sort((a,b)=>b.score-a.score);

  leaderboard.innerHTML = "";

  players.forEach((player,index)=>{

    const div = document.createElement("div");
    div.classList.add("player");

    div.innerHTML = `
      <div class="left">
        <div class="rank">#${index+1}</div>

        <div>
          <div class="name">${player.name}</div>
        </div>
      </div>

      <div class="right">

        <div class="score">${player.score}</div>

        <div class="actions">
          <button class="up" onclick="changeScore('${player.name}',10)">
            +10
          </button>

          <button class="down" onclick="changeScore('${player.name}',-10)">
            -10
          </button>

          <button class="delete" onclick="deletePlayer('${player.name}')">
            Sil
          </button>
        </div>

      </div>
    `;

    leaderboard.appendChild(div);

  });

}

function addPlayer(){

  const name = document.getElementById("playerName").value;
  const score = parseInt(document.getElementById("playerScore").value);

  if(!name || isNaN(score)) return;

  players.push({
    name,
    score
  });

  renderLeaderboard();

  document.getElementById("playerName").value = "";
  document.getElementById("playerScore").value = "";

}

function changeScore(name, amount){

  const player = players.find(p=>p.name===name);

  if(player){
    player.score += amount;
    renderLeaderboard();
  }

}

function deletePlayer(name){

  players = players.filter(p=>p.name!==name);

  renderLeaderboard();

}

renderLeaderboard();
<script src="script.js"></script>
</body>
</html>
