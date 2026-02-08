<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Letter for My Budi ❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script&family=Great+Vibes&display=swap" rel="stylesheet">
<style>
  body {
    margin:0;
    padding:0;
    font-family: 'Dancing Script', cursive;
    background: linear-gradient(to right, #ffafbd, #ffc3a0);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    overflow:hidden;
    color:#4b0082;
  }

  #letterBox {
    background: rgba(255,255,255,0.9);
    padding: 40px;
    border-radius: 20px;
    width: 90%;
    max-width: 600px;
    text-align:center;
    box-shadow:0 0 30px rgba(0,0,0,0.3);
    position:relative;
    overflow:hidden;
  }

  #pageText {
    font-size: 24px;
    line-height: 1.6;
    min-height:120px;
    opacity:0;
    transition: opacity 1s ease-in-out;
  }

  button {
    padding: 12px 25px;
    font-size: 20px;
    margin-top:20px;
    border-radius: 10px;
    border:none;
    cursor:pointer;
    background-color:#ff4d6d;
    color:white;
    box-shadow:0 5px 10px rgba(0,0,0,0.2);
    transition: transform 0.2s;
  }

  button:hover {
    transform: scale(1.1);
  }

  /* Heart animation */
  .heart {
    position: absolute;
    font-size: 24px;
    animation: fall 5s linear infinite;
    opacity:0.8;
  }

  @keyframes fall {
    0% {top:-50px; opacity:0;}
    10% {opacity:1;}
    100% {top:100vh; transform:rotate(360deg);}
  }

  #herName {
    font-family: 'Great Vibes', cursive;
    font-size: 40px;
    color:#ff0066;
    text-shadow:0 0 20px #fff, 0 0 40px #ff99cc, 0 0 60px #ff4d6d;
  }

</style>
</head>
<body>

<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">
</audio>

<div id="letterBox">
  <div id="herName">My Budi ❤️</div>
  <div id="pageText"></div>
  <button id="nextBtn">Next 💖</button>
</div>

<script>
  // Letter pages
  const pages = [
    "Dear Iksha,",
    "Since the day we met, you became my best descion to have you in my life.",
    "Every moment with you feels like butterfly in the stomach …",
    "But i know some times i do weired things that makes you feel a bit depressed but i ask for apology also…",
    "My Budi, Iksha will you be my wife for ever entire life? 💍❤️"
  ];

  const pageText = document.getElementById("pageText");
  const nextBtn = document.getElementById("nextBtn");
  let currentPage = 0;

  function showPage(index){
    pageText.style.opacity = 0;
    setTimeout(() => {
      pageText.innerHTML = pages[index];
      pageText.style.opacity = 1;
    }, 500);
  }

  showPage(currentPage);

  nextBtn.addEventListener("click", ()=>{
    currentPage++;
    if(currentPage < pages.length){
      showPage(currentPage);
      if(currentPage === pages.length-1){
        nextBtn.innerText = "YES 💖";
        nextBtn.onclick = () => {
          alert("She said YES! 💍🎉 My Budi ❤️");
        }
      }
    }
  });

  // Heart animation
  function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.style.left = Math.random()*100 + "vw";
    heart.style.fontSize = (20+Math.random()*30) + "px";
    heart.innerText = "❤️";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 5000);
  }

  setInterval(createHeart, 300);
</script>

</body>
</html>
