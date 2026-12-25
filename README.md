# Christmas-surprise[index.html](https://github.com/user-attachments/files/36830008/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>A Christmas Wish for Ma'am 🎄</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  font-family: Georgia, serif;
  color: white;
  text-align: center;
  background:
    radial-gradient(circle at top, #315d83, #142e4b 50%, #071321);
  overflow-x: hidden;
}

.screen {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 25px 18px;
  animation: appear 1s ease;
}

.hidden {
  display: none !important;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* SNOW */

.snow {
  position: fixed;
  top: -25px;
  color: white;
  pointer-events: none;
  z-index: 10;
  animation: snowfall linear infinite;
  opacity: .8;
}

@keyframes snowfall {
  to {
    transform: translateY(110vh) rotate(360deg);
  }
}

/* TEXT */

h1 {
  color: #e8f6ff;
  font-size: clamp(30px, 7vw, 48px);
  margin: 20px 0;
  text-shadow: 0 0 20px #a5dfff;
}

.subtitle {
  font-size: 17px;
  line-height: 1.8;
  color: #d8eaff;
  max-width: 500px;
}

/* CHRISTMAS TREE */

.tree {
  font-size: 110px;
  filter: drop-shadow(0 0 25px #a8e7ff);
  animation: glow 2s infinite alternate;
}

@keyframes glow {
  to {
    filter: drop-shadow(0 0 40px white);
  }
}

/* BUTTONS */

button {
  border: 1px solid white;
  background: linear-gradient(135deg, #e5f6ff, #91c6ef);
  color: #10253e;
  padding: 15px 28px;
  border-radius: 35px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  margin: 22px 8px;
  box-shadow: 0 0 20px #a5d9ff66;
  transition: .3s;
}

button:hover {
  transform: scale(1.06);
  box-shadow: 0 0 30px #c9edff;
}

#musicBtn {
  position: fixed;
  bottom: 15px;
  right: 15px;
  z-index: 20;
  margin: 0;
  padding: 12px 17px;
}

/* GIFT */

.gift {
  font-size: 115px;
  cursor: pointer;
  animation: bounce 1.5s infinite alternate;
}

@keyframes bounce {
  to {
    transform: translateY(-18px) rotate(5deg);
  }
}

/* LETTER */

.card {
  width: min(100%, 520px);
  padding: 32px 24px;
  border: 1px solid #bde7ff;
  border-radius: 25px;
  background: rgba(255,255,255,.10);
  backdrop-filter: blur(12px);
  box-shadow: 0 0 35px #9bdfff33;
}

.card p {
  color: #eff8ff;
  line-height: 1.9;
  font-size: 16px;
  margin-top: 18px;
}

.signature {
  color: #c4eaff;
  font-size: 21px;
  margin-top: 25px;
}

.stars {
  font-size: 24px;
  letter-spacing: 10px;
  color: #d8efff;
}

/* QR CODE */

#qrcode {
  background: white;
  display: inline-flex;
  justify-content: center;
  align-items: center;
  padding: 15px;
  border-radius: 15px;
  margin: 25px;
  min-width: 240px;
  min-height: 240px;
  box-shadow: 0 0 30px #bce9ff55;
}

#qrcode img {
  display: block;
  width: 210px;
  height: 210px;
}

footer {
  color: #bdd9ee;
  font-size: 13px;
  margin-top: 20px;
}

</style>
</head>

<body>

<!-- MUSIC BUTTON -->

<button id="musicBtn" onclick="toggleMusic()">
🎵 Music: OFF
</button>


<!-- SCREEN 1: WELCOME -->

<section class="screen" id="welcome">

  <div class="stars">✦ ❄ ✦</div>

  <div class="tree">🎄</div>

  <h1>A Magical Christmas Surprise</h1>

  <p class="subtitle">
    A little happiness, a little magic,
    and a special message prepared
    just for someone wonderful.
  </p>

  <button onclick="startSurprise()">
    Begin The Magic ✨
  </button>

  <footer>Made with gratitude ❤️</footer>

</section>


<!-- SCREEN 2: GIFT -->

<section class="screen hidden" id="giftScreen">

  <div class="stars">❄ ✧ ❄</div>

  <h1>A Special Gift For You</h1>

  <p class="subtitle">
    Dear Ma'am, something special
    is waiting for you.
  </p>

  <div class="gift" onclick="openLetter()">
    🎁
  </div>

  <p class="subtitle">
    Tap the gift to unwrap your surprise!
  </p>

</section>


<!-- SCREEN 3: LETTER -->

<section class="screen hidden" id="letterScreen">

  <div class="card">

    <div class="stars">✦ ❄ ✦</div>

    <h1>Merry Christmas, Ma'am! 🎄</h1>

    <p>

      Dear Ma'am, ❤️

      <br><br>

      On this beautiful Christmas,
      I wish you a life filled with
      happiness, peace, good health
      and endless blessings.

      <br><br>

      Thank you for being more than
      just a teacher. Your guidance,
      patience and encouragement make
      learning a beautiful journey.

      <br><br>

      A great teacher doesn't just
      teach lessons from books;
      a great teacher inspires students
      to become better human beings.

      <br><br>

      May your days sparkle like
      Christmas lights, your heart
      stay warm like a winter fireplace,
      and your dreams shine brighter
      than the stars.

      <br><br>

      May this Christmas bring you
      beautiful memories and the
      coming year bring countless
      reasons to smile.

      <br><br>

      Wishing you and your family
      a magical Christmas and
      a wonderful New Year!

    </p>

    <div class="signature">
      With Respect & Gratitude ❤️
    </div>

    <button onclick="showQR()">
      One Last Surprise ❄️
    </button>

  </div>

</section>


<!-- SCREEN 4: QR CODE -->

<section class="screen hidden" id="qrScreen">

  <div class="stars">✦ ❄ ✦</div>

  <h1>A Little Memory For You</h1>

  <p class="subtitle">
    A special Christmas wish,
    preserved in this little QR code.

    <br>

    Scan it anytime to read
    your message again. ❤️
  </p>

  <div id="qrcode">
    <p style="color:#123c2b">
      Creating your QR code...
    </p>
  </div>

  <p class="subtitle">
    Thank you for being an amazing teacher!
  </p>

  <h2 style="color:#d6edff; margin-top:25px">
    Merry Christmas, Ma'am! 🎄
  </h2>

  <footer>
    Designed with respect, gratitude and love.
  </footer>

</section>


<script>

/* SCREEN NAVIGATION */

function changeScreen(oldId, newId) {

  document.getElementById(oldId)
    .classList.add("hidden");

  document.getElementById(newId)
    .classList.remove("hidden");

  window.scrollTo(0, 0);

}


/* BACKGROUND MUSIC
   Original melody using Web Audio API */

let audioContext = null;
let musicTimer = null;
let musicOn = false;
let noteIndex = 0;

const melody = [
  523.25, 659.25, 783.99, 659.25,
  587.33, 698.46, 880, 698.46,
  523.25, 659.25, 783.99, 1046.50,
  880, 783.99, 659.25, 587.33
];

function playNote(frequency) {

  if (!audioContext || !musicOn) return;

  const osc = audioContext.createOscillator();
  const gain = audioContext.createGain();

  osc.type = "sine";
  osc.frequency.value = frequency;

  gain.gain.setValueAtTime(
    0.0001,
    audioContext.currentTime
  );

  gain.gain.exponentialRampToValueAtTime(
    0.035,
    audioContext.currentTime + 0.05
  );

  gain.gain.exponentialRampToValueAtTime(
    0.0001,
    audioContext.currentTime + 0.65
  );

  osc.connect(gain);
  gain.connect(audioContext.destination);

  osc.start();
  osc.stop(audioContext.currentTime + 0.7);

}

async function toggleMusic() {

  if (!audioContext) {

    audioContext = new (
      window.AudioContext ||
      window.webkitAudioContext
    )();

  }

  if (audioContext.state === "suspended") {
    await audioContext.resume();
  }

  musicOn = !musicOn;

  if (musicOn) {

    playNote(melody[noteIndex]);

    musicTimer = setInterval(() => {

      playNote(melody[noteIndex]);

      noteIndex = (noteIndex + 1) % melody.length;

    }, 550);

    document.getElementById("musicBtn").innerText =
      "🎵 Music: ON";

  } else {

    clearInterval(musicTimer);

    document.getElementById("musicBtn").innerText =
      "🎵 Music: OFF";

  }

}


/* START */

function startSurprise() {

  if (!musicOn) {
    toggleMusic();
  }

  changeScreen("welcome", "giftScreen");

}


/* OPEN GIFT */

function openLetter() {

  changeScreen("giftScreen", "letterScreen");

}


/* GENERATE QR CODE */

function showQR() {

  changeScreen("letterScreen", "qrScreen");

  const message = `MERRY CHRISTMAS, MA'AM!

May your life be filled with happiness,
peace, good health and endless blessings.

Thank you for being a wonderful teacher,
a guide and an inspiration.

May your days sparkle like Christmas lights
and your dreams shine brighter than stars.

With Respect and Gratitude. ❤️`;

  const qr = document.getElementById("qrcode");

  qr.innerHTML = "";

  const img = document.createElement("img");

  img.alt = "Christmas QR Code";

  img.width = 210;
  img.height = 210;

  img.onerror = function() {

    qr.innerHTML =
      '<p style="color:#123c2b;padding:15px;">' +
      'QR unavailable. Please check your internet connection.' +
      '</p>';

  };

  img.src =
    "https://api.qrserver.com/v1/create-qr-code/?size=210x210&data="
    + encodeURIComponent(message);

  qr.appendChild(img);

}


/* FALLING SNOW */

for (let i = 0; i < 45; i++) {

  const snow = document.createElement("div");

  snow.className = "snow";

  snow.innerText = "❄";

  snow.style.left = Math.random() * 100 + "vw";

  snow.style.fontSize =
    (10 + Math.random() * 16) + "px";

  snow.style.animationDuration =
    (5 + Math.random() * 9) + "s";

  snow.style.animationDelay =
    (Math.random() * 8) + "s";

  document.body.appendChild(snow);

}

</script>

</body>
</html>
