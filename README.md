# index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Love Letter ♡</title>

<style>
/* COLOURS & BASIC DESIGN */
:root {
  --ivory: #fffdf8;
  --pink: #d28ba0;
  --dark-pink: #ad617c;
  --light-pink: #f9e8ed;
  --text: #765360;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: var(--ivory);
  color: var(--text);
  font-family: Georgia, serif;
  padding: 25px;
  overflow-x: hidden;
}

/* FLORAL CORNERS
   Upload your flower image as pink-flowers.jpg
   into the same GitHub repository. */
.flower {
  position: fixed;
  width: 270px;
  height: 270px;
  background-image: url("pink-flowers.jpg");
  background-size: cover;
  opacity: 0.65;
  pointer-events: none;
  z-index: 0;
  mask-image: radial-gradient(
    ellipse at center, black 25%, transparent 75%
  );
  -webkit-mask-image: radial-gradient(
    ellipse at center, black 25%, transparent 75%
  );
}

.top-left {
  top: -75px;
  left: -75px;
}

.top-right {
  top: -75px;
  right: -75px;
}

.bottom-left {
  bottom: -75px;
  left: -75px;
}

.bottom-right {
  bottom: -75px;
  right: -75px;
}

/* LOVE LETTER CARD */
.card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 590px;
  padding: 45px 30px;
  text-align: center;
  background: rgba(255, 253, 248, 0.95);
  border: 1px solid #efd7df;
  border-radius: 25px;
  box-shadow: 0 15px 50px #c58a9b18;
}

.eyebrow {
  color: var(--pink);
  letter-spacing: 4px;
  font-size: 12px;
  text-transform: uppercase;
}

.heart {
  font-size: 35px;
  color: var(--pink);
  margin-top: 18px;
  animation: heartbeat 1.5s infinite;
}

h1 {
  color: var(--dark-pink);
  font-weight: normal;
  font-size: clamp(32px, 7vw, 46px);
  margin: 15px 0 22px;
}

p {
  font-size: 17px;
  line-height: 1.9;
  margin: 15px 0;
}

.question {
  color: var(--dark-pink);
  font-size: 23px;
  line-height: 1.5;
  margin: 28px 0 22px;
}

/* BUTTONS */
.buttons {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
  min-height: 55px;
}

button {
  border-radius: 50px;
  padding: 13px 27px;
  font-family: inherit;
  font-size: 16px;
  cursor: pointer;
  transition: 0.2s;
}

#yesBtn {
  border: 1px solid var(--pink);
  background: var(--pink);
  color: white;
}

#yesBtn:hover {
  background: var(--dark-pink);
  transform: scale(1.05);
}

#noBtn {
  background: white;
  color: var(--dark-pink);
  border: 1px solid #e8c7d2;
  z-index: 5;
}

.footer {
  margin-top: 28px;
  color: #b98b9b;
  font-size: 13px;
}

#success {
  display: none;
  margin-top: 25px;
  padding: 20px;
  background: var(--light-pink);
  border-radius: 15px;
  color: var(--dark-pink);
  line-height: 1.8;
}

@keyframes heartbeat {
  50% { transform: scale(1.18); }
}

/* FALLING HEARTS */
.petal {
  position: fixed;
  top: -30px;
  pointer-events: none;
  z-index: 10;
  color: var(--pink);
  animation: fall 4s linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0;
  }
}

@media (max-width: 480px) {
  .card { padding: 35px 20px; }
  .flower { width: 190px; height: 190px; }
}
</style>
</head>

<body>

<!-- DECORATIVE FLOWERS -->
<div class="flower top-left"></div>
<div class="flower top-right"></div>
<div class="flower bottom-left"></div>
<div class="flower bottom-right"></div>

<!-- YOUR LOVE LETTER -->
<main class="card">

  <div class="eyebrow">A little something for you</div>

  <div class="heart">♡</div>

  <h1>My favourite person,</h1>

  <p>
    I know life feels a little heavy sometimes,
    and I wish I could take some of that stress
    off your shoulders.
  </p>

  <p>
    You don't have to have everything figured out
    to be loved. I love you on the easy days,
    the messy days, and every day in between.
  </p>

  <p>
    I want to laugh with you, sit beside you in
    silence, celebrate your little wins, and keep
    choosing you through every season of life.
  </p>

  <p>
    <em>It's you I'd like beside me.
    Today, tomorrow, and always. ♡</em>
  </p>

  <div class="question">
    Will you be with me, always and forever?
  </div>

  <div class="buttons">
    <button id="yesBtn">Yes, always ♡</button>
    <button id="noBtn">No 🙈</button>
  </div>

  <div id="success">
    <strong>YOU SAID YES! ♡</strong>
    <br>
    I knew my heart picked the right person.
    Come here, you're getting the biggest hug! 💗
  </div>

  <div class="footer">
    Made with all my love, just for you ✿
  </div>

</main>

<script>
// GET THE BUTTONS
const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const success = document.getElementById("success");

// MAKE THE NO BUTTON RUN AWAY
function moveNoButton() {
  const padding = 15;

  const maxX = window.innerWidth - noBtn.offsetWidth - padding;
  const maxY = window.innerHeight - noBtn.offsetHeight - padding;

  const randomX = padding + Math.random() * Math.max(0, maxX - padding);
  const randomY = padding + Math.random() * Math.max(0, maxY - padding);

  noBtn.style.position = "fixed";
  noBtn.style.left = randomX + "px";
  noBtn.style.top = randomY + "px";
  noBtn.style.transform =
    "rotate(" + (Math.random() * 20 - 10) + "deg)";
}

// DESKTOP AND MOBILE
noBtn.addEventListener("pointerenter", moveNoButton);

noBtn.addEventListener("touchstart", function(event) {
  event.preventDefault();
  moveNoButton();
}, { passive: false });

noBtn.addEventListener("click", function(event) {
  event.preventDefault();
  moveNoButton();
});

// MAKE FALLING HEARTS
function createHearts() {
  const symbols = ["♡", "♥", "✿"];

  for (let i = 0; i < 35; i++) {
    const heart = document.createElement("span");

    heart.className = "petal";
    heart.textContent =
      symbols[Math.floor(Math.random() * symbols.length)];

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDelay = Math.random() * 2 + "s";
    heart.style.fontSize = (15 + Math.random() * 20) + "px";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 6500);
  }
}

// WHEN HE CLICKS YES
yesBtn.addEventListener("click", function() {
  success.style.display = "block";
  yesBtn.textContent = "YES, FOREVER ♡";
  noBtn.style.display = "none";

  createHearts();

  // WhatsApp notification integration will go here.
  // A secure backend or automation webhook is required.
});

</script>
</body>
</html>
