<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Navyug Sharma | LifeLink AI</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:
radial-gradient(circle at top,#00e5ff22,transparent 40%),
radial-gradient(circle at bottom,#ffffff11,transparent 35%),
linear-gradient(135deg,#020617,#0f172a,#111827);
color:white;
overflow-x:hidden;
}

/* PARTICLES */

#particles{
position:fixed;
width:100%;
height:100%;
top:0;
left:0;
z-index:-1;
overflow:hidden;
}

.particle{
position:absolute;
background:#00e5ff;
border-radius:50%;
opacity:.5;
animation:move linear infinite;
}

@keyframes move{
from{
transform:translateY(100vh);
}
to{
transform:translateY(-100px);
}
}

/* NAVBAR */

nav{
position:fixed;
top:20px;
left:50%;
transform:translateX(-50%);
width:90%;
max-width:1100px;
background:rgba(255,255,255,0.05);
backdrop-filter:blur(15px);
border:1px solid rgba(255,255,255,.1);
padding:15px 30px;
border-radius:50px;
display:flex;
justify-content:space-between;
align-items:center;
z-index:1000;
}

.logo{
font-size:1.3rem;
font-weight:700;
color:#00e5ff;
}

nav ul{
display:flex;
list-style:none;
gap:25px;
}

nav ul li a{
text-decoration:none;
color:white;
transition:.3s;
}

nav ul li a:hover{
color:#00e5ff;
}

/* HERO */

.hero{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
flex-direction:column;
text-align:center;
padding:20px;
}

.avatar{
width:220px;
height:220px;
border-radius:50%;
object-fit:cover;
border:4px solid #00e5ff;
box-shadow:
0 0 20px #00e5ff,
0 0 40px #00e5ff,
0 0 80px #00e5ff;
animation:float 4s ease-in-out infinite;
}

@keyframes float{
50%{
transform:translateY(-15px);
}
}

.hero h1{
font-size:5rem;
font-weight:800;
margin-top:25px;
background:linear-gradient(90deg,#ffffff,#00e5ff,#ffffff);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
text-shadow:
0 0 15px #00e5ff,
0 0 40px #00e5ff;
}

.role{
font-size:1.4rem;
color:#00e5ff;
margin-top:15px;
font-weight:600;
}

.tagline{
max-width:750px;
margin-top:20px;
line-height:1.8;
color:#dbeafe;
font-size:1.05rem;
}

.btn{
display:inline-block;
margin-top:30px;
padding:14px 30px;
border-radius:40px;
background:linear-gradient(90deg,#00e5ff,#ffffff);
color:black;
font-weight:700;
text-decoration:none;
box-shadow:0 0 20px #00e5ff;
transition:.3s;
}

.btn:hover{
transform:translateY(-5px);
}

/* SECTION */

section{
padding:100px 10%;
}

.section-title{
font-size:2.8rem;
margin-bottom:30px;
color:#00e5ff;
text-align:center;
}

.card{
background:rgba(255,255,255,0.05);
backdrop-filter:blur(20px);
padding:30px;
border-radius:20px;
border:1px solid rgba(255,255,255,.1);
box-shadow:0 8px 30px rgba(0,229,255,.1);
}

</style>

</head>

<body>

<div id="particles"></div>

<nav>

<div class="logo">LifeLink AI</div>

<ul>
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#project">Project</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

<section class="hero">

<img src="avatar.jpg" class="avatar">

<h1>Navyug Sharma</h1>

<div class="role" id="typing"></div>

<p class="tagline">

Future CEO & Chairman of LifeLink AI • Web Developer • AI Enthusiast • Future Entrepreneur • Building Technology That Can Help Save Lives

</p>

<a href="#about" class="btn">Explore Portfolio</a>

</section>
<!-- ABOUT SECTION -->

<section id="about">

<h2 class="section-title">About Me</h2>

<div class="card">

<p>

Hello! I'm <b>Navyug Sharma</b>, a Class 9 student and Future CEO & Chairman of <b>LifeLink AI</b>.

I am passionate about technology, innovation, web development, coding and artificial intelligence. I enjoy learning new technologies and creating ideas that can help solve real-world problems.

I have experience using advanced AI tools such as ChatGPT, Google Gemini and Claude AI. I have also developed skills in Pinterest growth, content strategy and digital creativity.

My vision is to build LifeLink AI into an intelligent emergency platform that can help people during critical situations and potentially save lives through advanced technology.

</p>

</div>

</section>

<!-- SKILLS SECTION -->

<section id="skills">

<h2 class="section-title">Skills</h2>

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:20px;">

<div class="card">🌐 Web Development</div>

<div class="card">💻 Coding</div>

<div class="card">🤖 AI Analysis</div>

<div class="card">⚡ HTML</div>

<div class="card">🎨 CSS</div>

<div class="card">🚀 JavaScript</div>

<div class="card">🧠 ChatGPT</div>

<div class="card">✨ Google Gemini</div>

<div class="card">🔥 Claude AI</div>

<div class="card">📌 Pinterest Growth</div>

</div>

</section>

<!-- EDUCATION -->

<section id="education">

<h2 class="section-title">Education</h2>

<div class="card">

<h3>Class 9 Student</h3>

<br>

<p>

Currently pursuing secondary education while continuously learning Web Development, Coding, Artificial Intelligence and modern technology.

</p>

</div>

</section>

<!-- LIFELINK AI -->

<section id="project">

<h2 class="section-title">LifeLink AI</h2>

<div class="card">

<h3>Founder Vision</h3>

<br>

<p>

LifeLink AI is my future AI-powered emergency platform designed to help people during accidents and critical situations.

The goal is to create intelligent emergency communication systems that can provide rapid assistance and help save lives through advanced technology.

</p>

</div>

</section>

<!-- CONTACT -->

<section id="contact">

<h2 class="section-title">Contact</h2>

<div class="card">

<p><b>Name:</b> Navyug Sharma</p>

<br>

<p><b>Email:</b> mahir.sharma.091@gmail.com</p>

<br>

<p><b>Phone:</b> 8571811543</p>

<br>

<p><b>Role:</b> Future CEO & Chairman of LifeLink AI</p>

</div>

</section>
<!-- FOOTER -->

<footer style="
text-align:center;
padding:40px 20px;
background:rgba(255,255,255,0.03);
border-top:1px solid rgba(255,255,255,.1);
">

<h3 style="color:#00e5ff;">
Navyug Sharma
</h3>

<p style="margin-top:10px;color:#cbd5e1;">
Future CEO & Chairman of LifeLink AI
</p>

<p style="margin-top:15px;color:#94a3b8;">
© 2026 All Rights Reserved
</p>

</footer>

<script>

/* TYPEWRITER */

const text =
"Future CEO & Chairman of LifeLink AI";

let i = 0;

function typeWriter(){

if(i < text.length){

document.getElementById("typing").innerHTML += text.charAt(i);

i++;

setTimeout(typeWriter,70);

}

}

typeWriter();

/* PARTICLES */

const particles =
document.getElementById("particles");

for(let i=0;i<70;i++){

let particle =
document.createElement("span");

particle.classList.add("particle");

let size =
Math.random()*6+2;

particle.style.width =
size+"px";

particle.style.height =
size+"px";

particle.style.left =
Math.random()*100+"%";

particle.style.animationDuration =
(Math.random()*10+8)+"s";

particles.appendChild(particle);

}

/* SCROLL ANIMATION */

const observer =
new IntersectionObserver(entries=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.style.opacity="1";
entry.target.style.transform="translateY(0)";

}

});

});

document.querySelectorAll("section").forEach(sec=>{

sec.style.opacity="0";

sec.style.transform="translateY(40px)";

sec.style.transition="1s";

observer.observe(sec);

});

/* MOUSE GLOW */

const glow =
document.createElement("div");

glow.style.position="fixed";
glow.style.width="300px";
glow.style.height="300px";
glow.style.borderRadius="50%";
glow.style.pointerEvents="none";
glow.style.background=
"radial-gradient(circle,#00e5ff22,transparent 70%)";
glow.style.zIndex="-1";

document.body.appendChild(glow);

document.addEventListener("mousemove",e=>{

glow.style.left=
(e.clientX-150)+"px";

glow.style.top=
(e.clientY-150)+"px";

});

</script>

</body>
</html>