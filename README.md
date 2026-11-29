
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b16">
<title>Tanishka's Lily Garden</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Great+Vibes&family=Playfair+Display:ital,wght@0,500;0,600;1,500&display=swap');

:root{
  color-scheme:dark;
  --bg:#101b16;
  --bg2:#17251d;
  --card:#1d3025;
  --card2:#263b2c;
  --green:#a3b99a;
  --muted:#a0ae99;
  --gold:#c9ad70;
  --cream:#eee8d6;
  --border:#405743;
}

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html{
  scroll-behavior:smooth;
  background:var(--bg);
}

body{
  font-family:'DM Sans',sans-serif;
  background:var(--bg)!important;
  color:var(--cream);
  overflow-x:hidden;
}

/* GOLD PARTICLES */

#particles{
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:1;
  overflow:hidden;
}

.particle{
  position:absolute;
  bottom:-20px;
  width:3px;
  height:3px;
  border-radius:50%;
  background:#d9c18a;
  box-shadow:0 0 9px 2px #c9ad7055;
  animation:particleFloat linear infinite;
  opacity:0;
}

@keyframes particleFloat{
  0%{
    transform:translateY(0) translateX(0);
    opacity:0;
  }
  15%{opacity:.65}
  80%{opacity:.45}
  100%{
    transform:translateY(-110vh) translateX(35px);
    opacity:0;
  }
}

/* HERO */

.hero{
  min-height:100vh;
  padding:45px 18px;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  position:relative;
  overflow:hidden;
  background:
    radial-gradient(ellipse at 50% 0%,#344e38 0%,transparent 65%),
    linear-gradient(145deg,#101b16,#172c20 55%,#0c1510);
}

.hero::before,.hero::after{
  content:"";
  position:absolute;
  width:190px;
  height:270px;
  background:rgba(116,151,102,.12);
  border-radius:100% 0 100% 0;
}

.hero::before{
  left:-115px;
  top:12%;
}

.hero::after{
  right:-115px;
  bottom:5%;
  transform:rotate(90deg);
}

.hero-content{
  position:relative;
  z-index:2;
  width:min(100%,600px);
  animation:heroEntrance 1.4s ease both;
}

@keyframes heroEntrance{
  from{
    opacity:0;
    transform:translateY(30px);
  }
  to{
    opacity:1;
    transform:translateY(0);
  }
}

.eyebrow{
  letter-spacing:4px;
  font-size:10px;
  color:#d5c69b;
  margin-bottom:25px;
  animation:fadeIn 1.8s ease both;
}

h1{
  font-family:'Great Vibes',cursive;
  font-size:clamp(65px,14vw,100px);
  color:#f1ead6;
  font-weight:400;
  line-height:1.12;
  text-shadow:0 4px 25px #000;
}

.hero p{
  color:#d2d9c8;
  font-size:14px;
  line-height:1.9;
  margin:18px auto;
}

.lily-art{
  display:block;
  width:160px;
  height:160px;
  margin:15px auto;
  filter:drop-shadow(0 8px 15px #0008);
  animation:lilySway 5s ease-in-out infinite;
}

@keyframes lilySway{
  0%,100%{transform:rotate(-2deg) translateY(0)}
  50%{transform:rotate(3deg) translateY(-8px)}
}

@keyframes fadeIn{
  from{opacity:0}
  to{opacity:1}
}

/* BUTTONS */

button{
  padding:13px 24px;
  border:1px solid #8b9b76;
  border-radius:30px;
  background:#24382b;
  color:#eee8d6;
  font-size:13px;
  font-weight:600;
  margin:10px 5px;
  cursor:pointer;
  transition:background .3s,transform .3s,box-shadow .3s;
  -webkit-tap-highlight-color:transparent;
}

button:hover{
  transform:translateY(-3px);
  background:#354d39;
  box-shadow:0 0 18px #c9ad7025,0 8px 25px #0005;
}

button:active{
  transform:scale(.97);
}

/* SECTIONS */

.section{
  padding:75px 18px;
  text-align:center;
  background:var(--bg);
  position:relative;
  overflow:hidden;
}

.section:nth-of-type(even){
  background:var(--bg2);
}

.inner{
  width:min(100%,650px);
  margin:auto;
  position:relative;
  z-index:2;
}

h2{
  font-family:'Playfair Display',serif;
  font-size:28px;
  font-weight:500;
  color:#d7c99e;
  margin-bottom:15px;
}

.description{
  font-size:14px;
  line-height:1.9;
  color:var(--muted);
  max-width:460px;
  margin:0 auto 20px;
}

/* SCROLL REVEAL */

.reveal{
  opacity:0;
  transform:translateY(35px);
  transition:opacity .9s ease,transform .9s ease;
}

.reveal.visible{
  opacity:1;
  transform:translateY(0);
}

@media(prefers-reduced-motion:reduce){
  *,*::before,*::after{
    animation-duration:.01ms!important;
    animation-iteration-count:1!important;
    scroll-behavior:auto!important;
    transition-duration:.01ms!important;
  }

  .reveal{
    opacity:1;
    transform:none;
  }
}

/* FLOWER CARDS */

.flower-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-top:30px;
}

.flower-card{
  border:1px solid var(--border);
  background:var(--card);
  border-radius:20px;
  padding:20px 5px;
  cursor:pointer;
  transition:.4s;
}

.flower-card:hover{
  transform:translateY(-8px);
  box-shadow:0 10px 25px #0005;
  background:var(--card2);
  border-color:var(--gold);
}

.flower-card svg{
  display:block;
  width:70px;
  height:70px;
  margin:auto;
  transition:transform .5s;
}

.flower-card:hover svg{
  transform:scale(1.12) rotate(5deg);
}

.flower-card small{
  display:block;
  color:#bdc7ae;
  font-size:11px;
  margin-top:10px;
}

#wish{
  min-height:75px;
  padding:20px 5px;
  color:#d4c69c;
  font-family:'Playfair Display',serif;
  font-size:17px;
  line-height:1.7;
  transition:opacity .3s;
}

/* ENVELOPE */

.envelope-area{
  margin:35px auto 15px;
  display:flex;
  flex-direction:column;
  align-items:center;
}

.envelope{
  position:relative;
  width:230px;
  height:145px;
  background:#344b37;
  border:1px solid #9b936d;
  border-radius:5px;
  box-shadow:0 12px 35px #0007;
  cursor:pointer;
  transition:transform .4s,box-shadow .4s;
  perspective:600px;
}

.envelope:hover{
  transform:translateY(-5px);
  box-shadow:0 15px 40px #c9ad7020;
}

.envelope:before{
  content:"";
  position:absolute;
  inset:0;
  background:#465d43;
  clip-path:polygon(0 0,50% 60%,100% 0);
  z-index:3;
  transition:transform .8s ease;
  transform-origin:top;
  backface-visibility:visible;
}

.envelope:after{
  content:"";
  position:absolute;
  inset:0;
  background:#293d30;
  clip-path:polygon(0 100%,50% 48%,100% 100%);
  z-index:2;
}

.envelope-label{
  position:absolute;
  top:50%;
  left:50%;
  transform:translate(-50%,-50%);
  z-index:4;
  width:100%;
  color:#e6d7aa;
  font-family:'Playfair Display',serif;
  font-size:13px;
  letter-spacing:2px;
  text-align:center;
  transition:opacity .3s;
}

.envelope.open:before{
  transform:rotateX(180deg);
  z-index:1;
}

.envelope.open .envelope-label{
  opacity:0;
}

.envelope-hint{
  font-size:11px;
  letter-spacing:2px;
  color:#9ba98f;
  margin-top:20px;
}

/* LETTER */

.letter{
  display:none;
  background:#1d2b21;
  border:1px solid #56694a;
  border-radius:20px;
  padding:30px 22px;
  text-align:left;
  line-height:2;
  font-size:14px;
  color:#d0d8c7;
  box-shadow:0 12px 35px #0006;
  margin-top:25px;
  opacity:0;
  transform:translateY(30px);
}

.letter.show{
  display:block;
  animation:letterSlide .9s cubic-bezier(.2,.8,.2,1) forwards;
}

@keyframes letterSlide{
  from{
    opacity:0;
    transform:translateY(30px) scale(.97);
  }
  to{
    opacity:1;
    transform:translateY(0) scale(1);
  }
}

.letter h2{
  font-family:'Playfair Display',serif;
  text-align:left;
  font-size:23px;
  color:#d7c99e;
  margin-bottom:18px;
}

.letter p{
  margin:12px 0;
}

.signature{
  font-size:14px;
  color:#c9ad70;
  text-align:right;
  margin-top:25px;
}

.close-letter{
  display:none;
}

.close-letter.visible{
  display:inline-block;
}

/* BIRTHDAY FINALE */

.cake{
  font-size:75px;
  display:inline-block;
  animation:cakeFloat 2.5s ease-in-out infinite;
}

@keyframes cakeFloat{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-12px)}
}

.birthday-heading{
  color:#c9ad70!important;
  font-size:65px!important;
  animation:goldGlow 3s ease-in-out infinite;
}

@keyframes goldGlow{
  0%,100%{
    text-shadow:0 0 5px #c9ad7030;
  }
  50%{
    text-shadow:0 0 25px #c9ad7070,0 0 45px #c9ad7030;
  }
}

/* CELEBRATION PARTICLES */

.celebration-particle{
  position:fixed;
  z-index:20;
  top:-30px;
  pointer-events:none;
  animation:celebrateFall linear forwards;
}

@keyframes celebrateFall{
  0%{
    transform:translateY(0) rotate(0);
    opacity:1;
  }
  100%{
    transform:translateY(110vh) rotate(500deg);
    opacity:0;
  }
}

/* PETALS */

.falling{
  position:fixed;
  top:-35px;
  z-index:5;
  pointer-events:none;
  animation:fall linear forwards;
}

@keyframes fall{
  to{
    transform:translateY(110vh) rotate(360deg);
    opacity:0;
  }
}

/* FOOTER */

.footer{
  padding:25px;
  text-align:center;
  font-size:11px;
  letter-spacing:2px;
  color:#85947d;
  background:#0b120e;
  border-top:1px solid #293a2c;
}

/* MOBILE */

@media(max-width:420px){
  .flower-grid{gap:7px}
  .flower-card{padding:15px 3px}
  .flower-card svg{width:60px;height:60px}
  .section{padding:55px 14px}
  .envelope{width:210px;height:135px}
  .letter{padding:25px 18px}
  .birthday-heading{font-size:55px!important}
}

</style>
</head>

<body>

<div id="particles"></div>

<!-- LILY ILLUSTRATION -->

<svg width="0" height="0" style="position:absolute">
<defs>
<g id="lily">
  <path d="M50 70 Q12 47 29 9 Q49 17 50 70" fill="#fffdf5" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q25 20 50 4 Q75 20 50 70" fill="#fffdf8" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q88 47 71 9 Q51 17 50 70" fill="#fffdf5" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q5 65 17 39 Q40 40 50 70" fill="#f8f4e8" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q95 65 83 39 Q60 40 50 70" fill="#f8f4e8" stroke="#d9d4bd" stroke-width="1"/>
  <circle cx="50" cy="48" r="4" fill="#d5a34e"/>
  <path d="M50 48 L42 25 M50 48 L58 25 M50 48 L34 39 M50 48 L66 39" stroke="#b48a4c" stroke-width="1.5" stroke-linecap="round"/>
</g>
</defs>
</svg>

<!-- HERO -->

<header class="hero">
  <div class="hero-content">

    <div class="eyebrow">A GARDEN CREATED WITH GOOD WISHES</div>

    <svg class="lily-art" viewBox="0 0 100 100">
      <use href="#lily"/>
    </svg>

    <h1>For Tanishka</h1>

    <p>
      A little garden, a little happiness,<br>
      and a special birthday wish just for you.
    </p>

    <button onclick="goToGarden()">Enter the Garden 🌿</button>

  </div>
</header>

<!-- GARDEN -->

<section class="section" id="garden">
  <div class="inner reveal">

    <h2>A Garden of Little Wishes</h2>

    <p class="description">
      Every flower has a little wish hidden inside.
      Tap the lilies and discover yours.
    </p>

    <div class="flower-grid">

      <button class="flower-card" onclick="revealWish(0)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>First Lily</small>
      </button>

      <button class="flower-card" onclick="revealWish(1)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>Second Lily</small>
      </button>

      <button class="flower-card" onclick="revealWish(2)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>Third Lily</small>
      </button>

    </div>

    <div id="wish">Choose a lily to reveal a wish 🤍</div>

    <button onclick="goToLetter()">Continue Your Journey →</button>

  </div>
</section>

<!-- LETTER -->

<section class="section" id="letterSection">
  <div class="inner reveal">

    <h2>A Little Birthday Note</h2>

    <p class="description">
      There's a small note waiting for you.
    </p>

    <div class="envelope-area">

      <div class="envelope" id="envelope" onclick="openLetter()">
        <div class="envelope-label">A LITTLE NOTE</div>
      </div>

      <div class="envelope-hint" id="envelopeHint">
        TAP TO OPEN
      </div>

    </div>

    <div class="letter" id="letter">

      <h2>Hey TNT💣,</h2>

      <p>Happy Birthday!</p>

      <p>
        Hope you have a great day, enjoy yourself
        and make plenty of good memories.
      </p>

      <p>
        Wishing you lots of happiness, success and
        good things in the year ahead. Keep doing
        your thing and don't stop being yourself.
      </p>

      <p>
        And yes, hope you get plenty of lilies too.
      </p>

      <p>Have a great one. That's all. :)</p>

      <p class="signature">
        — SUGAR WITHOUT G
      </p>

    </div>

    <button class="close-letter" id="closeLetter" onclick="closeLetter()">
      Close Letter
    </button>

    <br>

    <button onclick="goToFinal()">One Last Surprise 🎁</button>

  </div>
</section>

<!-- FINALE -->

<section class="section" id="finalSection">
  <div class="inner reveal">

    <div class="cake">🎂</div>

    <h1 class="birthday-heading">
      Happy Birthday!
    </h1>

    <h2>Tanishka 🤍</h2>

    <p class="description" id="finalWish">
      May your life always bloom with happiness,
      laughter and beautiful memories.
    </p>

    <svg class="lily-art" viewBox="0 0 100 100">
      <use href="#lily"/>
    </svg>

    <button onclick="celebrate()">Celebrate! 🎉</button>

    <button onclick="restart()">Visit Again ↻</button>

  </div>
</section>

<footer class="footer">
  MADE WITH FRIENDSHIP & GOOD WISHES · HRIDAYANSH
</footer>

<script>

/* NAVIGATION */

function goToGarden(){
  document.getElementById("garden").scrollIntoView({behavior:"smooth"});
}

function goToLetter(){
  document.getElementById("letterSection").scrollIntoView({behavior:"smooth"});
}

function goToFinal(){
  document.getElementById("finalSection").scrollIntoView({behavior:"smooth"});
}

/* SCROLL ANIMATIONS */

const revealObserver = new IntersectionObserver((entries)=>{
  entries.forEach(entry=>{
    if(entry.isIntersecting){
      entry.target.classList.add("visible");
      revealObserver.unobserve(entry.target);
    }
  });
},{
  threshold:0.12
});

document.querySelectorAll(".reveal").forEach(element=>{
  revealObserver.observe(element);
});

/* BACKGROUND PARTICLES */

function createBackgroundParticles(){
  const container=document.getElementById("particles");

  for(let i=0;i<22;i++){
    const particle=document.createElement("div");

    particle.className="particle";
    particle.style.left=Math.random()*100+"%";
    particle.style.animationDuration=(9+Math.random()*12)+"s";
    particle.style.animationDelay=(-Math.random()*15)+"s";

    const size=2+Math.random()*3;
    particle.style.width=size+"px";
    particle.style.height=size+"px";

    container.appendChild(particle);
  }
}

createBackgroundParticles();

/* FLOWER WISHES */

const wishes=[
  "May your days be filled with sunshine, laughter and happiness. ☀️",
  "May all your beautiful dreams find their way to you. 🤍",
  "Keep blooming, keep smiling and always be yourself. 🌷"
];

function revealWish(index){

  const wish=document.getElementById("wish");

  wish.style.opacity="0";

  setTimeout(()=>{
    wish.textContent=wishes[index];
    wish.style.opacity="1";
  },250);

  makePetals(8);
}

/* ENVELOPE */

let letterOpen=false;

function openLetter(){

  if(letterOpen)return;

  letterOpen=true;

  const envelope=document.getElementById("envelope");
  const letter=document.getElementById("letter");
  const hint=document.getElementById("envelopeHint");
  const close=document.getElementById("closeLetter");

  envelope.classList.add("open");

  hint.textContent="OPENED";

  setTimeout(()=>{

    letter.classList.add("show");
    close.classList.add("visible");

    setTimeout(()=>{
      letter.scrollIntoView({
        behavior:"smooth",
        block:"nearest"
      });
    },250);

  },650);
}

function closeLetter(){

  letterOpen=false;

  const envelope=document.getElementById("envelope");
  const letter=document.getElementById("letter");

  letter.classList.remove("show");
  letter.style.display="none";

  document.getElementById("closeLetter").classList.remove("visible");

  envelope.classList.remove("open");

  document.getElementById("envelopeHint").textContent="TAP TO OPEN";

  setTimeout(()=>{
    letter.style.display="";
  },50);
}

/* FLOATING PETALS */

function makePetals(amount){

  for(let i=0;i<amount;i++){

    const petal=document.createElement("div");

    petal.className="falling";
    petal.textContent=["✿","❀","🤍"][Math.floor(Math.random()*3)];

    petal.style.left=Math.random()*100+"vw";
    petal.style.fontSize=(15+Math.random()*17)+"px";
    petal.style.animationDuration=(3+Math.random()*4)+"s";

    document.body.appendChild(petal);

    setTimeout(()=>petal.remove(),7500);
  }
}

/* BIRTHDAY CELEBRATION */

function celebrate(){

  const finalWish=document.getElementById("finalWish");

  finalWish.textContent=
  "HAPPY BIRTHDAY, TANISHKA! May your life always be as beautiful as a garden in full bloom! 🤍";

  const symbols=["✦","✧","❀","✿","·","✨"];

  for(let i=0;i<65;i++){

    const particle=document.createElement("div");

    particle.className="celebration-particle";

    particle.textContent=symbols[
      Math.floor(Math.random()*symbols.length)
    ];

    particle.style.left=Math.random()*100+"vw";

    particle.style.fontSize=(12+Math.random()*18)+"px";

    particle.style.color=Math.random()>.5?"#d8bd7c":"#dce8d1";

    particle.style.animationDuration=(3+Math.random()*4)+"s";

    document.body.appendChild(particle);

    setTimeout(()=>particle.remove(),7500);
  }

  makePetals(25);
}

/* RESTART */

function restart(){

  document.getElementById("wish").textContent=
  "Choose a lily to reveal a wish 🤍";

  document.getElementById("finalWish").textContent=
  "May your life always bloom with happiness, laughter and beautiful memories.";

  closeLetter();

  document.querySelector(".hero").scrollIntoView({
    behavior:"smooth"
  });
}

</script>

</body>
</html>
