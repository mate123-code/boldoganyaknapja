# boldoganyaknapja
<!DOCTYPE html>
<html lang="hu">
<head>
<meta charset="UTF-8">
<title>Boldog Anyák Napját!</title>

<style>
body {
    margin: 0;
    background: linear-gradient(to bottom, #ffe6f0, #ffffff);
    font-family: Arial, sans-serif;
    text-align: center;
    overflow: hidden;
}

/* CÍM */
h1 {
    color: #d63384;
    font-size: 42px;
    margin-top: 30px;
}

/* KÁRTYA */
.card {
    background: white;
    padding: 35px;
    border-radius: 25px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    display: inline-block;
    margin-top: 30px;
    max-width: 90%;
    position: relative;
}

/* SZÖVEG */
p {
    font-size: 20px;
    color: #333;
}

/* SZÍV */
.heart {
    font-size: 55px;
    color: red;
    margin-top: 10px;
}

/* GOMB */
button {
    margin-top: 20px;
    padding: 12px 28px;
    font-size: 18px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(45deg, #ff66a3, #ff4d6d);
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.05);
}

/* ALÁÍRÁS */
.signature {
    position: fixed;
    right: 15px;
    bottom: 10px;
    font-size: 18px;
    color: #d63384;
}

/* LEBEGŐ SZÍVEK */
.heart-float {
    position: absolute;
    color: #ff4d6d;
    font-size: 22px;
    animation: floatUp 7s linear infinite;
}

@keyframes floatUp {
    0% { transform: translateY(100vh); opacity: 0; }
    50% { opacity: 1; }
    100% { transform: translateY(-10vh); opacity: 0; }
}

/* VIRÁGOK */
.flower {
    position: absolute;
    font-size: 24px;
    animation: floatFlower 9s linear infinite;
}

@keyframes floatFlower {
    0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    50% { opacity: 1; }
    100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
}

/* HÁTTÉR LEBEGŐ SZÍVEK */
.bg-heart {
    position: absolute;
    color: rgba(255, 77, 109, 0.2);
    font-size: 40px;
    animation: drift 12s linear infinite;
}

@keyframes drift {
    0% { transform: translateY(100vh) translateX(0); }
    100% { transform: translateY(-20vh) translateX(50px); }
}

/* MOBIL */
@media (max-width: 600px) {
    h1 { font-size: 30px; }
    p { font-size: 16px; }
}
</style>

</head>

<body>

<h1>🌸 Boldog Anyák Napját! 🌸</h1>

<div class="card">
    <p>Kedves Anya!</p>

    <p>
        Köszönöm, hogy mindig mellettem voltál,<br>
        és hogy ennyire szerető és gondoskodó vagy. ❤️
    </p>

    <p>Nagyon szeretlek!</p>

    <div class="heart">❤️</div>

    <button onclick="document.getElementById('zene').play()">
        Indítsd el a zenét 🎵
    </button>
</div>

<audio id="zene" loop>
    <source src="https://www.bensound.com/bensound-music/bensound-love.mp3" type="audio/mpeg">
</audio>

<div class="signature">
    Szeretettel: Máté ❤️
</div>

<!-- HÁTTÉR SZÍVEK -->
<div class="bg-heart" style="left:10%;">❤️</div>
<div class="bg-heart" style="left:30%; animation-delay:2s;">❤️</div>
<div class="bg-heart" style="left:50%; animation-delay:4s;">❤️</div>
<div class="bg-heart" style="left:70%; animation-delay:1s;">❤️</div>
<div class="bg-heart" style="left:90%; animation-delay:3s;">❤️</div>

<!-- SZÍVEK -->
<div class="heart-float" style="left:15%;">❤️</div>
<div class="heart-float" style="left:35%; animation-delay:2s;">❤️</div>
<div class="heart-float" style="left:55%; animation-delay:4s;">❤️</div>
<div class="heart-float" style="left:75%; animation-delay:1s;">❤️</div>

<!-- VIRÁGOK -->
<div class="flower" style="left:20%;">🌸</div>
<div class="flower" style="left:40%; animation-delay:2s;">🌼</div>
<div class="flower" style="left:60%; animation-delay:4s;">🌸</div>
<div class="flower" style="left:80%; animation-delay:1s;">🌷</div>

</body>
</html>