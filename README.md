# Memesite<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MemeZone</title>

<style>

body{
font-family: Arial;
margin:0;
background:#111;
color:white;
text-align:center;
}

header{
background:#ffcc00;
color:black;
padding:20px;
font-size:30px;
font-weight:bold;
}

button{
padding:10px 20px;
font-size:18px;
border:none;
background:#ffcc00;
cursor:pointer;
margin:20px;
}

.container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
padding:20px;
}

.meme{
background:#222;
padding:10px;
border-radius:10px;
}

.meme img{
width:100%;
border-radius:10px;
}

</style>
</head>

<body>

<header>
😂 MemeZone - O Melhor Site de Memes
</header>

<button onclick="gerarMeme()">Gerar Meme Aleatório</button>

<div class="container" id="memes">

<div class="meme">
<img src="https://i.imgflip.com/1bij.jpg">
<p>Quando o WiFi volta depois de cair</p>
</div>

<div class="meme">
<img src="https://i.imgflip.com/26am.jpg">
<p>Eu tentando ser produtivo</p>
</div>

<div class="meme">
<img src="https://i.imgflip.com/2/30b1gx.jpg">
<p>Segunda-feira chegando...</p>
</div>

</div>

<script>

function gerarMeme(){

const memes = [
"https://i.imgflip.com/1bij.jpg",
"https://i.imgflip.com/26am.jpg",
"https://i.imgflip.com/30b1gx.jpg",
"https://i.imgflip.com/3si4.jpg",
"https://i.imgflip.com/4t0m5.jpg"
];

let meme = memes[Math.floor(Math.random()*memes.length)];

document.getElementById("memes").innerHTML += `
<div class="meme">
<img src="${meme}">
<p>Meme aleatório 😂</p>
</div>
`;

}

</script>

</body>
</html>
