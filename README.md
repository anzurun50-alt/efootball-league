<!DOCTYPE html>
<html>
<head>
<title>eFootball League TZ</title>
<style>
body {font-family: Arial; background:#0f172a; color:white; text-align:center;}
.box {background:#1e293b; padding:20px; margin:20px; border-radius:10px;}
button {padding:10px; background:#22c55e; border:none; color:white;}
.hidden {display:none;}
</style>
</head>

<body>

<h2>🔥 eFootball League 🔥</h2>

<div id="login" class="box">
<input id="name" placeholder="Jina lako"><br><br>
<button onclick="enter()">Ingia</button>
</div>

<div id="home" class="box hidden">
<h3 id="welcome"></h3>
<button onclick="show('league')">Join League</button>
<button onclick="show('win')">Winners</button>
</div>

<div id="league" class="box hidden">
<p>Kiingilio: 5000 Tsh</p>
<p>Lipa: <b>0745936452</b></p>
<input id="code" placeholder="Weka code"><br><br>
<button onclick="join()">Ingia</button>
</div>

<div id="win" class="box hidden">
<p>🥇 35,000 Tsh</p>
<p>🥈 18,600 Tsh</p>
</div>

<div id="game" class="box hidden">
<h3>Players</h3>
<p>16 Players watapangwa hapa</p>
</div>

<script>
function enter(){
 let n=document.getElementById("name").value;
 if(!n)return alert("Weka jina");
 document.getElementById("login").style.display="none";
 document.getElementById("home").style.display="block";
 document.getElementById("welcome").innerText="Karibu "+n;
}

function show(id){
 document.getElementById("league").style.display="none";
 document.getElementById("win").style.display="none";
 document.getElementById(id).style.display="block";
}

function join(){
 let c=document.getElementById("code").value;
 if(c==="1234"){
  alert("Umeingia 🔥");
  document.getElementById("league").style.display="none";
  document.getElementById("game").style.display="block";
 }else{
  alert("Code sio sahihi");
 }
}
</script>

</body>
</html>
