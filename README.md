<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine Invitation</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background-color: #ffb6c1;
    font-family: 'Press Start 2P', cursive;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    overflow: hidden;
    text-align: center;
    padding: 10px;
  }
  h1 { 
    font-size: clamp(24px, 6vw, 32px); /* responsive font size */
    margin-bottom: 20px; 
    color: #fff; 
    text-shadow: 2px 2px #ff69b4; 
  }
  p { 
    font-size: clamp(14px, 4vw, 18px); 
    margin-bottom: 30px; 
    color: #fff; 
  }
  button {
    font-family: 'Press Start 2P', cursive;
    font-size: 16px;
    padding: 10px 20px;
    margin: 10px;
    border: 3px solid #fff;
    border-radius: 5px;
    background-color: #ff69b4;
    color: #fff;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }
  #noBtn { position: absolute; }

  .ribbon, .confetti, .heart {
    position: absolute;
    width: 10px;
    height: 30px;
    animation: fall linear infinite;
  }
  .heart { 
    width: 20px; height: 20px; 
    background: red; 
    clip-path: polygon(
      50% 0%, 61% 12%, 75% 15%, 85% 25%, 
      100% 40%, 100% 60%, 85% 80%, 50% 100%, 
      15% 80%, 0 60%, 0 40%, 15% 25%, 25% 15%, 39% 12%
    ); 
  }
  .confetti { width: 6px; height: 6px; border-radius: 50%; }

  @keyframes fall {
    to { transform: translateY(110vh) rotate(360deg); }
  }
</style>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
</head>
<body>

<h1>Hey Kidd!</h1>
<p>Will you be my Valentine?</p>
<div>
  <button id="yesBtn">Yes</button>
  <button id="noBtn">No</button>
</div>

<script>
const yesBtn = document.getElementById('yesBtn');
const noBtn = document.getElementById('noBtn');
const body = document.body;

const jokes = [
  "Prepare yourself coz I'm gonna eat that hmmmmm 😏 "
];

// Handle Yes click
yesBtn.addEventListener('click', () => {
  body.innerHTML = `<h1>Yay! See you on Feb 20!</h1>
                    <p id="joke"></p>`;
  showRandomJoke();
  startConfettiAndHearts();
});

// Show random flirty joke
function showRandomJoke() {
  const jokeEl = document.getElementById('joke');
  setInterval(() => {
    const randomJoke = jokes[Math.floor(Math.random() * jokes.length)];
    jokeEl.textContent = randomJoke;
  }, 5000);
}

// Handle No hover/move (desktop + mobile)
function moveNoBtn() {
  const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
  const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
  noBtn.style.left = x + 'px';
  noBtn.style.top = y + 'px';
}

noBtn.addEventListener('mouseover', moveNoBtn);
noBtn.addEventListener('touchstart', moveNoBtn);

// Confetti and hearts function
function startConfettiAndHearts() {
  for (let i = 0; i < 20; i++) { // reduced for mobile performance
    const confetti = document.createElement('div');
    confetti.classList.add('confetti');
    confetti.style.left = Math.random() * window.innerWidth + 'px';
    confetti.style.top = Math.random() * -50 + 'px';
    confetti.style.backgroundColor = `hsl(${Math.random()*360}, 100%, 80%)`;
    confetti.style.animationDuration = (3 + Math.random()*3) + 's';
    body.appendChild(confetti);

    const heart = document.createElement('div');
    heart.classList.add('heart');
    heart.style.left = Math.random() * window.innerWidth + 'px';
    heart.style.top = Math.random() * -50 + 'px';
    heart.style.animationDuration = (4 + Math.random()*3) + 's';
    body.appendChild(heart);
  }
}
</script>

</body>
</html>
