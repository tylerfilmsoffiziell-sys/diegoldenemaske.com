# diegoldenemaske.com
Eine Website für einen Film der dieses Jahr kommt 
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Die Goldene Maske</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: black;
    color: #d4af37;
    text-align: center;
}

/* HEADER */
header {
    padding: 40px 15px;
}

h1 {
    font-size: 38px;
    letter-spacing: 2px;
}

.tagline {
    font-size: 16px;
    color: #ccc;
    margin-bottom: 10px;
}

/* COUNTDOWN */
.countdown {
    font-size: 22px;
    color: white;
    margin-top: 15px;
}

/* SECTIONS */
.section {
    padding: 30px 15px;
}

h2 {
    font-size: 22px;
    margin-bottom: 10px;
}

/* BUTTON */
.button {
    display: block;
    padding: 15px;
    margin: 20px auto;
    width: 80%;
    border: 2px solid #d4af37;
    color: #d4af37;
    text-decoration: none;
    font-size: 16px;
    border-radius: 5px;
}

.button:active {
    background: #d4af37;
    color: black;
}

/* FOOTER */
footer {
    padding: 20px;
    font-size: 12px;
    color: #777;
    background: #111;
}
</style>

</head>

<body>

<header>
    <h1>DIE GOLDENE MASKE</h1>
    <p class="tagline">Zwei Freunde. Eine Maske. Ein Opfer.</p>
    <p>🎬 18.12.2026 – 18:00 Uhr</p>

    <div class="countdown" id="countdown"></div>
</header>

<div class="section">
    <h2>🖤 Story</h2>
    <p>
    Eine Maske im Wald zeigt nicht dein Gesicht…<br>
    sondern das, was du sein willst.<br><br>
    Doch jede Macht hat ihren Preis.
    </p>
</div>

<div class="section">
    <h2>🎭 Cast</h2>
    <p>
    Tyler Dobmeier<br>
    Arthur Hofmann<br>
    Josef Maier
    </p>
</div>

<div class="section">
    <h2>📀 DVD</h2>
    <p><strong>9,99€</strong></p>
</div>

<div class="section">
    <h2>📺 T-Films</h2>
    <a class="button" href="https://youtube.com/@tfilms2026?si=Mufn5mRUIIv_HjgO" target="_blank">
        YouTube Kanal öffnen
    </a>
</div>

<footer>
    Black Sky Production<br>
    mit T-Films Entertainment
</footer>

<script>
const releaseDate = new Date("December 18, 2026 18:00:00").getTime();

const timer = setInterval(function() {
    const now = new Date().getTime();
    const distance = releaseDate - now;

    const days = Math.floor(distance / (1000 * 60 * 60 * 24));
    const hours = Math.floor((distance / (1000 * 60 * 60)) % 24);
    const minutes = Math.floor((distance / (1000 * 60)) % 60);

    document.getElementById("countdown").innerHTML =
        days + " Tage " + hours + " Std " + minutes + " Min";

    if (distance < 0) {
        clearInterval(timer);
        document.getElementById("countdown").innerHTML = "JETZT VERFÜGBAR";
    }
}, 1000);
</script>

</body>
</html>