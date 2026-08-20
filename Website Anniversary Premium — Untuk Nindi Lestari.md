index.html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Untuk Nindi Lestari ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#08060b;
    color:#fff;
    font-family:Georgia,"Times New Roman",serif;
    overflow-x:hidden;
}

/* BACKGROUND */
body::before{
    content:"";
    position:fixed;
    inset:0;
    z-index:-5;
    background:
    radial-gradient(circle at 20% 20%,rgba(255,70,120,.18),transparent 30%),
    radial-gradient(circle at 80% 80%,rgba(170,70,255,.14),transparent 30%),
    linear-gradient(135deg,#08060b,#160914,#09060d);
}

/* STARS */
#stars{
    position:fixed;
    inset:0;
    z-index:-3;
    pointer-events:none;
}

.star{
    position:absolute;
    width:2px;
    height:2px;
    background:white;
    border-radius:50%;
    animation:twinkle 3s infinite;
}

@keyframes twinkle{
    0%,100%{opacity:.15;transform:scale(.5)}
    50%{opacity:1;transform:scale(1.5)}
}

/* OPENING */
#opening{
    position:fixed;
    inset:0;
    z-index:100;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    background:
    radial-gradient(circle at center,#2a101c,#08060b 70%);
    transition:1.2s;
}

.opening-content{
    width:90%;
    max-width:600px;
}

.opening-small{
    font-family:Arial,sans-serif;
    font-size:12px;
    letter-spacing:5px;
    text-transform:uppercase;
    opacity:.55;
    margin-bottom:30px;
}

.opening-content h1{
    font-size:clamp(42px,10vw,85px);
    font-weight:normal;
    line-height:1;
}

.opening-content h1 span{
    color:#ff91b1;
}

.opening-content p{
    margin:30px 0 40px;
    font-family:Arial,sans-serif;
    opacity:.65;
    line-height:1.7;
}

.start-button{
    display:inline-block;
    padding:15px 35px;
    border:1px solid rgba(255,255,255,.3);
    border-radius:50px;
    cursor:pointer;
    transition:.4s;
}

.start-button:hover{
    background:white;
    color:#130812;
    transform:scale(1.05);
}

/* MAIN */
#main{
    opacity:0;
    pointer-events:none;
    transition:1s;
}

section{
    min-height:100vh;
    padding:80px 20px;
    display:flex;
    align-items:center;
    justify-content:center;
}

/* HERO */
.hero{
    text-align:center;
    flex-direction:column;
}

.label{
    font-family:Arial,sans-serif;
    font-size:12px;
    letter-spacing:5px;
    text-transform:uppercase;
    opacity:.5;
    margin-bottom:30px;
}

.hero h1{
    font-size:clamp(55px,13vw,120px);
    font-weight:normal;
    line-height:.9;
    color:#fff;
}

.hero h1 span{
    color:#ff91b1;
}

.divider{
    width:70px;
    height:1px;
    background:#ff789d;
    margin:35px auto;
}

.hero p{
    font-family:Arial,sans-serif;
    opacity:.6;
}

/* STORY */
.story{
    flex-direction:column;
    text-align:center;
}

.story-container{
    max-width:700px;
}

.section-title{
    font-size:clamp(35px,7vw,60px);
    font-weight:normal;
    margin-bottom:35px;
}

.story-text{
    font-family:Arial,sans-serif;
    line-height:2;
    color:#ddd2d8;
    font-size:17px;
}

.quote{
    margin-top:45px;
    padding:30px;
    border-left:2px solid #ff789d;
    font-size:22px;
    font-style:italic;
    color:#ffb2c7;
}

/* MEMORIES */
.memories{
    flex-direction:column;
    text-align:center;
}

.memory-grid{
    width:min(95vw,900px);
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
}

.memory{
    aspect-ratio:1;
    border-radius:12px;
    overflow:hidden;
    background:linear-gradient(135deg,#321622,#160b12);
    display:flex;
    align-items:center;
    justify-content:center;
    position:relative;
}

.memory img{
    width:100%;
    height:100%;
    object-fit:cover;
}

.memory-placeholder{
    font-family:Arial,sans-serif;
    opacity:.5;
    padding:20px;
}

@media(max-width:650px){
    .memory-grid{
        grid-template-columns:1fr 1fr;
    }
}

/* LETTER */
.letter-section{
    flex-direction:column;
    text-align:center;
}

.envelope{
    width:min(90vw,560px);
    height:370px;
    position:relative;
    cursor:pointer;
    margin-top:30px;
}

.envelope-body{
    position:absolute;
    inset:0;
    background:linear-gradient(145deg,#e6afbd,#b96880);
    border-radius:8px;
    box-shadow:0 30px 80px rgba(0,0,0,.5);
}

.flap{
    position:absolute;
    top:0;
    left:0;
    width:100%;
    height:58%;
    background:#f0bdcb;
    clip-path:polygon(0 0,100% 0,50% 100%);
    transform-origin:top;
    transition:1s;
    z-index:3;
}

.letter{
    position:absolute;
    z-index:2;
    left:7%;
    top:5%;
    width:86%;
    height:90%;
    background:#fffaf3;
    color:#352129;
    padding:35px 28px;
    border-radius:5px;
    transform:translateY(40px);
    transition:1s;
    overflow:auto;
}

.letter h2{
    margin-bottom:20px;
    font-size:30px;
}

.letter p{
    font-family:Arial,sans-serif;
    line-height:1.8;
    font-size:15px;
}

.envelope.open .flap{
    transform:rotateX(180deg);
}

.envelope.open .letter{
    transform:translateY(-90px);
}

/* HEART */
.heart-section{
    flex-direction:column;
    text-align:center;
}

.big-heart{
    font-size:100px;
    animation:heartbeat 1.5s infinite;
}

@keyframes heartbeat{
    0%,100%{transform:scale(1)}
    15%{transform:scale(1.18)}
    30%{transform:scale(1)}
    45%{transform:scale(1.12)}
}

/* FINAL */
.final{
    flex-direction:column;
    text-align:center;
}

.final h2{
    font-size:clamp(45px,9vw,90px);
    font-weight:normal;
    line-height:1;
}

.final h2 span{
    color:#ff91b1;
}

.final p{
    font-family:Arial,sans-serif;
    opacity:.55;
    margin-top:30px;
}

.signature{
    margin-top:60px;
    font-style:italic;
    color:#ff9bb8;
}

/* MUSIC */
.music{
    position:fixed;
    right:20px;
    bottom:20px;
    width:55px;
    height:55px;
    border-radius:50%;
    border:1px solid rgba(255,255,255,.25);
    background:rgba(255,255,255,.08);
    backdrop-filter:blur(10px);
    color:white;
    cursor:pointer;
    display:none;
    z-index:50;
}

.music.playing{
    animation:spin 3s linear infinite;
}

@keyframes spin{
    to{transform:rotate(360deg)}
}

/* FLOATING HEARTS */
.floating-heart{
    position:fixed;
    bottom:-40px;
    z-index:20;
    pointer-events:none;
    animation:floatUp linear forwards;
}

@keyframes floatUp{
    0%{
        transform:translateY(0) scale(.5);
        opacity:0;
    }
    20%{
        opacity:1;
    }
    100%{
        transform:translateY(-110vh) scale(1.2);
        opacity:0;
    }
}

/* CONFETTI */
.confetti{
    position:fixed;
    top:-20px;
    z-index:200;
    animation:fall 4s linear forwards;
}

@keyframes fall{
    to{
        transform:translateY(110vh) rotate(720deg);
    }
}
</style>
</head>

<body>

<div id="stars"></div>

<!-- OPENING -->
<div id="opening">

    <div class="opening-content">

        <div class="opening-small">
            A little message for you
        </div>

        <h1>
            Untuk <span>Nindi</span>
        </h1>

        <p>
            Ada sebuah cerita yang ingin aku
            ceritakan kembali...
            <br>
            tentang kamu, tentang aku,
            dan tentang kita. ❤️
        </p>

        <div class="start-button" onclick="start()">
            Buka Cerita Kita ❤️
        </div>

    </div>

</div>


<div id="main">

<!-- HERO -->
<section class="hero">

    <div class="label">
        Our Little Story
    </div>

    <h1>
        Nindi<br>
        <span>Lestari</span>
    </h1>

    <div class="divider"></div>

    <p>
        Seseorang yang membuat cerita ini menjadi berarti.
    </p>

</section>


<!-- STORY -->
<section class="story">

    <div class="story-container">

        <div class="label">
            Chapter One
        </div>

        <h2 class="section-title">
            Tentang Kita
        </h2>

        <p class="story-text">

            Dari sekian banyak manusia yang bisa aku temui
            dalam perjalanan hidup ini,
            entah bagaimana akhirnya aku bisa bertemu denganmu.

            <br><br>

            Mungkin awalnya hanya sebuah pertemuan biasa.

            <br><br>

            Tapi semakin lama,
            aku menyadari bahwa kehadiranmu
            bukan sesuatu yang ingin aku lewatkan begitu saja.

            <br><br>

            Ada tawa,
            ada cerita,
            ada perbedaan,
            ada hari-hari yang tidak mudah.

            <br><br>

            Tapi semuanya menjadi bagian
            dari cerita yang kita punya.

        </p>

        <div class="quote">
            "Aku tidak tahu bagaimana cerita ini akan berakhir,
            tapi aku senang pernah menjalani bagian ini bersamamu."
        </div>

    </div>

</section>


<!-- MEMORIES -->
<section class="memories">

    <div class="label">
        Our Memories
    </div>

    <h2 class="section-title">
        Potongan Cerita Kita 📸
    </h2>

    <div class="memory-grid">

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto pertama
            </div>
        </div>

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto kedua
            </div>
        </div>

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto ketiga
            </div>
        </div>

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto keempat
            </div>
        </div>

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto kelima
            </div>
        </div>

        <div class="memory">
            <div class="memory-placeholder">
                📷<br><br>
                Foto keenam
            </div>
        </div>

    </div>

</section>


<!-- LETTER -->
<section class="letter-section">

    <div class="label">
        A Letter For You
    </div>

    <h2 class="section-title">
        Ada sesuatu yang ingin kusampaikan 💌
    </h2>

    <div class="envelope" onclick="openLetter(this)">

        <div class="envelope-body"></div>

        <div class="letter">

            <h2>Untuk Nindi ❤️</h2>

            <p>

                Kalau kamu membaca surat ini,
                berarti kamu sudah sampai di bagian
                yang paling ingin aku sampaikan.

                <br><br>

                Terima kasih.

                <br><br>

                Terima kasih karena sudah menjadi bagian
                dari perjalanan hidupku.

                <br><br>

                Terima kasih untuk setiap tawa,
                setiap cerita,
                setiap perhatian,
                dan bahkan setiap perbedaan
                yang pernah kita lewati.

                <br><br>

                Aku mungkin tidak selalu bisa menjadi
                seseorang yang sempurna.

                Tapi satu hal yang bisa aku katakan...

                <br><br>

                Aku menghargai keberadaanmu
                lebih dari yang mungkin bisa aku jelaskan
                dengan kata-kata.

                <br><br>

                Semoga cerita kita selalu punya
                alasan untuk terus dilanjutkan.

                <br><br>

                <strong>
                Happy Anniversary, Nindi. ❤️
                </strong>

            </p>

        </div>

        <div class="flap"></div>

    </div>

    <p style="margin-top:80px;opacity:.45;font-family:Arial;">
        Klik amplop untuk membuka surat
    </p>

</section>


<!-- HEART -->
<section class="heart-section">

    <div class="label">
        One More Thing
    </div>

    <div class="big-heart">
        ❤️
    </div>

    <h2 class="section-title">
        Kalau ditanya...
    </h2>

    <p style="
        max-width:600px;
        text-align:center;
        font-family:Arial;
        line-height:2;
        color:#ddd;
    ">

        "Apa yang paling aku syukuri
        dari semua cerita ini?"

        <br><br>

        Jawabannya sederhana.

        <br><br>

        <strong style="color:#ff9bb8;font-size:25px;">
        Kamu.
        </strong>

    </p>

</section>


<!-- FINAL -->
<section class="final">

    <div class="label">
        The End... or Maybe Not
    </div>

    <h2>
        Happy<br>
        <span>Anniversary</span>
    </h2>

    <div class="divider"></div>

    <p>
        Untuk Nindi Lestari ❤️
    </p>

    <div class="signature">
        "Semoga cerita ini tidak berhenti di sini."
    </div>

</section>

</div>


<!-- MUSIC BUTTON -->
<button
    class="music"
    id="musicButton"
    onclick="toggleMusic()">
    🎵
</button>

<audio id="music" loop>
    <source src="music.mp3" type="audio/mpeg">
</audio>


<script>

/* STARS */

const stars =
document.getElementById("stars");

for(let i=0;i<120;i++){

    const star =
    document.createElement("div");

    star.className="star";

    star.style.left =
    Math.random()*100+"%";

    star.style.top =
    Math.random()*100+"%";

    star.style.animationDelay =
    Math.random()*4+"s";

    star.style.animationDuration =
    (2+Math.random()*4)+"s";

    stars.appendChild(star);
}


/* START */

function start(){

    const opening =
    document.getElementById("opening");

    const main =
    document.getElementById("main");

    opening.style.opacity="0";

    setTimeout(()=>{

        opening.style.display="none";

        main.style.opacity="1";
        main.style.pointerEvents="auto";

        document.getElementById(
            "musicButton"
        ).style.display="block";

        createHearts();
        createConfetti();

        window.scrollTo(0,0);

    },1000);
}


/* LETTER */

function openLetter(element){

    element.classList.toggle("open");

    if(element.classList.contains("open")){
        createHearts();
    }

}


/* FLOATING HEARTS */

function createHearts(){

    for(let i=0;i<20;i++){

        const heart =
        document.createElement("div");

        heart.className="floating-heart";

        heart.innerHTML =
        ["❤️","💕","💗","💖","✨"]
        [Math.floor(Math.random()*5)];

        heart.style.left =
        Math.random()*100+"vw";

        heart.style.fontSize =
        (12+Math.random()*20)+"px";

        heart.style.animationDuration =
        (5+Math.random()*5)+"s";

        heart.style.animationDelay =
        Math.random()*3+"s";

        document.body.appendChild(heart);

        setTimeout(()=>{
            heart.remove();
        },10000);
    }
}


/* CONFETTI */

function createConfetti(){

    const items=[
        "❤️","💖","✨","🌸","💕","⭐"
    ];

    for(let i=0;i<70;i++){

        const c =
        document.createElement("div");

        c.className="confetti";

        c.innerHTML =
        items[Math.floor(Math.random()*items.length)];

        c.style.left =
        Math.random()*100+"vw";

        c.style.animationDelay =
        Math.random()*2+"s";

        c.style.fontSize =
        (10+Math.random()*15)+"px";

        document.body.appendChild(c);

        setTimeout(()=>{
            c.remove();
        },6000);
    }
}


/* MUSIC */

const music =
document.getElementById("music");

const musicButton =
document.getElementById("musicButton");

function toggleMusic(){

    if(music.paused){

        music.play();

        musicButton.classList.add(
            "playing"
        );

    }else{

        music.pause();

        musicButton.classList.remove(
            "playing"
        );

    }

}

</script>

</body>
</html>
```
