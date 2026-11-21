Welcome to the Websiten- wiki!

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Good Morning Sayang ❤️</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #ffd6e7, #fff0f5, #ffe4ec);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow-x: hidden;
  padding: 20px;
}

.card {
  background: rgba(255,255,255,0.85);
  max-width: 400px;
  width: 100%;
  padding: 30px 22px;
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 10px 35px rgba(220,100,150,0.2);
  animation: muncul 1.5s ease;
}

@keyframes muncul {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.sun {
  font-size: 65px;
  animation: goyang 3s infinite;
}

@keyframes goyang {
  50% { transform: rotate(15deg); }
}

h1 {
  color: #e75480;
  margin: 15px 0;
  font-size: 28px;
}

h2 {
  color: #d95d91;
  font-size: 19px;
  margin-bottom: 15px;
}

p {
  color: #8e536b;
  line-height: 1.8;
  font-size: 15px;
}

.message {
  background: #fff0f5;
  border-radius: 18px;
  padding: 20px;
  margin: 22px 0;
}

button {
  background: #ed78a5;
  color: white;
  border: none;
  padding: 13px 25px;
  border-radius: 30px;
  font-size: 15px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #d94f85;
  transform: scale(1.05);
}

#pesan {
  display: none;
  margin-top: 20px;
  color: #d94f85;
  font-weight: bold;
}

.heart {
  position: fixed;
  bottom: -20px;
  animation: terbang 5s linear infinite;
  pointer-events: none;
}

@keyframes terbang {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

.footer {
  margin-top: 20px;
  font-size: 13px;
  color: #d8799e;
}
</style>
</head>

<body>

<div class="card">

  <div class="sun">🌞</div>

  <h1>Good Morning, Sayang!</h1>

  <h2>Semangat Kerjanya Ya, Ganteng ❤️</h2>

  <p>
    Selamat pagi untuk laki-laki hebatku.
    Semoga hari ini penuh kebahagiaan,
    rezekinya lancar dan semua urusannya
    dimudahkan yaa.
  </p>

  <div class="message">
    <h2>💌 Pesan Kecil Buat Kamu</h2>
    <p>
      Jangan lupa sarapan sebelum kerja,
      jangan telat makan, jangan terlalu
      memaksakan diri, dan selalu hati-hati
      di jalan ya sayang.
      <br><br>
      Aku bangga sama kamu yang selalu
      berusaha dan bekerja keras.
      Semangat cari rezekinya!
      Jangan lupa ada aku yang selalu
      dukung kamu dari sini 🥺❤️
    </p>
  </div>

  <button onclick="bukaPesan()">
    Klik kalau sudah baca ❤️
  </button>

  <div id="pesan">
    I LOVE YOU SAYANGGG! 🥰
    <br><br>
    Semangat kerjanya, calon orang sukses!
    ❤️
  </div>

  <div class="footer">
    Dibuat dengan penuh cinta ❤️
    <br>
    From someone who loves you.
  </div>

</div>

<script>
function bukaPesan() {
  document.getElementById("pesan").style.display = "block";
}

function buatHati() {
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = ["❤️", "💕", "💗", "💖"][
    Math.floor(Math.random() * 4)
  ];

  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (15 + Math.random() * 20) + "px";
  heart.style.animationDuration = (3 + Math.random() * 4) + "s";

  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 7000);
}

setInterval(buatHati, 500);
</script>

</body>
</html>
