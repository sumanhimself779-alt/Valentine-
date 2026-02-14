<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Jaan ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Poppins:wght@300;500&display=swap" rel="stylesheet">

<style>
body {
    margin:0;
    font-family:'Poppins', sans-serif;
    background:black;
    color:white;
    overflow:hidden;
}

#intro {
    position:fixed;
    width:100%;
    height:100%;
    background:linear-gradient(135deg,#000000,#2b0a1f);
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    transition:1.5s;
}

#intro h1 {
    font-family:'Playfair Display', serif;
    font-size:40px;
    letter-spacing:2px;
}

#enterBtn {
    margin-top:20px;
    padding:12px 25px;
    background:#ff4d6d;
    border:none;
    border-radius:30px;
    font-size:18px;
    color:white;
    cursor:pointer;
}

#main {
    display:none;
    text-align:center;
    padding:40px 20px;
    height:100vh;
    background:radial-gradient(circle at center,#3a0f2d,#000);
    animation: fadeIn 2s ease-in-out;
}

@keyframes fadeIn {
    from {opacity:0;}
    to {opacity:1;}
}

h1 {
    font-family:'Playfair Display', serif;
    font-size:45px;
}

button {
    padding:12px 25px;
    border:none;
    border-radius:30px;
    font-size:18px;
    cursor:pointer;
    margin:10px;
}

#yesBtn { background:#ff4d6d; color:white; }
#noBtn { background:#444; color:white; position:relative; }

#letter {
    display:none;
    margin-top:30px;
    max-width:600px;
    margin-left:auto;
    margin-right:auto;
    line-height:1.7;
    font-size:18px;
}

.particle {
    position:absolute;
    color:#ff4d6d;
    animation: float 6s infinite;
}

@keyframes float {
    0% { transform: translateY(0); opacity:1;}
    100% { transform: translateY(-100vh); opacity:0;}
}
</style>
</head>

<body>

<audio id="bgMusic" loop>
<source src="YOUR_ROMANTIC_MUSIC_LINK.mp3" type="audio/mpeg">
</audio>

<div id="intro">
<h1>A Special Message For Jaan ❤️</h1>
<button id="enterBtn">Click To Enter</button>
</div>

<div id="main">
<h1 id="title"></h1>

<p>
Even on your worst days…<br>
even when your health isn't perfect…<br>
you still care for me first.
</p>

<h2>Will you be my Valentine?</h2>

<button id="yesBtn">YES 💖</button>
<button id="noBtn">NO 😢</button>

<div id="letter">
<p>
Jaan,<br><br>
You love in a way that is rare.  
Even when you're not at your strongest,  
you still protect my heart.  

I don’t just want your best days.  
I want every version of you.  

So today…  
I choose you.  
And I will keep choosing you.  

Forever. ❤️
</p>
</div>
</div>

<script>
const enterBtn = document.getElementById("enterBtn");
const intro = document.getElementById("intro");
const main = document.getElementById("main");
const music = document.getElementById("bgMusic");
const yesBtn = document.getElementById("yesBtn");
const noBtn = document.getElementById("noBtn");
const letter = document.getElementById("letter");
const title = document.getElementById("title");

// Get name from link
const params = new URLSearchParams(window.location.search);
const name = params.get("love") || "Jaan";
title.innerHTML = "My " + name + " ❤️";

enterBtn.onclick = () => {
    intro.style.opacity = "0";
    setTimeout(() => {
        intro.style.display = "none";
        main.style.display = "block";
        music.play();
        createParticles();
    },1500);
};

noBtn.addEventListener("mouseover", () => {
    noBtn.style.position="absolute";
    noBtn.style.top=Math.random()*window.innerHeight+"px";
    noBtn.style.left=Math.random()*window.innerWidth+"px";
});

yesBtn.onclick = () => {
    letter.style.display="block";
    createParticles();
};

function createParticles(){
    for(let i=0;i<40;i++){
        let p=document.createElement("div");
        p.className="particle";
        p.innerHTML="💖";
        p.style.left=Math.random()*window.innerWidth+"px";
        p.style.fontSize=Math.random()*20+15+"px";
        p.style.animationDuration=Math.random()*3+3+"s";
        document.body.appendChild(p);
        setTimeout(()=>p.remove(),6000);
    }
}
</script>

</body>
</html>
