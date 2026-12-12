# Borsha-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Borsha ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  overflow: hidden;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg,#ff9a9e,#fad0c4,#ffb6c1);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  color: #fff;
}

.card {
  width: 90%;
  max-width: 380px;
  padding: 35px 20px;
  border-radius: 25px;
  background: rgba(255,255,255,.22);
  backdrop-filter: blur(12px);
  box-shadow: 0 10px 40px #e7548055;
  border: 1px solid #ffffff66;
  z-index: 2;
}

.heart {
  font-size: 65px;
  animation: beat 1s infinite;
}

@keyframes beat {
  50% { transform: scale(1.2); }
}

h1 {
  color: #fff;
  margin: 15px 0;
  font-size: 27px;
}

p {
  color: #fff;
  line-height: 1.7;
  margin: 12px 0;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-top: 30px;
}

button {
  border: none;
  padding: 13px 28px;
  border-radius: 30px;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
}

#yes {
  background: #ff2770;
  color: white;
  box-shadow: 0 5px 15px #ff277066;
}

#no {
  background: white;
  color: #ff2770;
  position: relative;
  transition: .15s;
}

.heart-float {
  position: absolute;
  bottom: -30px;
  animation: floatUp 6s linear infinite;
  opacity: .8;
  pointer-events: none;
}

@keyframes floatUp {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

#surprise {
  display: none;
}

.love-text {
  font-size: 19px;
  font-weight: bold;
  color: white;
  margin-top: 20px;
}
</style>
</head>

<body>

<div class="card" id="main">

  <div class="heart">❤️</div>

  <h1>Hey Borsha! 🥺</h1>

  <p>
    I have a little question for you...
    <br>
    Will you answer honestly? 💗
  </p>

  <h1>Do You Love Me? 💕</h1>

  <div class="buttons">
    <button id="yes" onclick="yesClick()">YES ❤️</button>
    <button id="no">NO 🙈</button>
  </div>

  <p style="font-size:13px;margin-top:25px">
    Think carefully... 😏❤️
  </p>

</div>

<div class="card" id="surprise">

  <div class="heart">💖</div>

  <h1>Yayyyy! 🥹❤️</h1>

  <p class="love-text">
    I knew it! 😭💕
  </p>

  <p>
    You are my favourite person.
    <br>
    I don't need a perfect world,
    <br>
    I just want you in mine. 🫶
  </p>

  <h1>I Love You Borsha! 💗</h1>

  <p>Forever & Always ♾️</p>

  <button id="yes" onclick="showMore()">
    One More Surprise 💌
  </button>

  <p id="extra" style="display:none">
    No matter what happens, you will always
    have a special place in my heart. ❤️🥺
  </p>

</div>

<script>

const no = document.getElementById("no");

function moveNo() {
  const maxX = window.innerWidth - no.offsetWidth - 10;
  const maxY = window.innerHeight - no.offsetHeight - 10;

  no.style.position = "fixed";
  no.style.left = Math.max(5, Math.random()*maxX) + "px";
  no.style.top = Math.max(5, Math.random()*maxY) + "px";
}

no.addEventListener("mouseenter", moveNo);
no.addEventListener("touchstart", function(e) {
  e.preventDefault();
  moveNo();
});

no.addEventListener("click", function(e) {
  e.preventDefault();
  moveNo();
});

function yesClick() {
  document.getElementById("main").style.display = "none";
  document.getElementById("surprise").style.display = "block";
}

function showMore() {
  document.getElementById("extra").style.display = "block";
}

function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart-float";
  heart.innerHTML = ["❤️","💕","💗","💖","💘"][Math.floor(Math.random()*5)];
  heart.style.left = Math.random()*100 + "vw";
  heart.style.fontSize = (15+Math.random()*25) + "px";
  heart.style.animationDuration = (4+Math.random()*4) + "s";

  document.body.appendChild(heart);

  setTimeout(() => heart.remove(),8000);
}

setInterval(createHeart,350);

</script>

</body>
</html>
