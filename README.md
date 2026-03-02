# hjemmeside-<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Essens No.27 | Kantineløsninger</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:'Inter', sans-serif;
background:#f5f4f1;
color:#1c1c1c;
line-height:1.7;
-webkit-font-smoothing:antialiased;
}

h1,h2,h3{
font-family:'Cormorant Garamond', serif;
font-weight:500;
letter-spacing:1px;
}

nav{
position:fixed;
top:0;
width:100%;
padding:25px 10%;
display:flex;
justify-content:space-between;
align-items:center;
z-index:1000;
background:rgba(245,244,241,0.95);
backdrop-filter:blur(6px);
border-bottom:1px solid rgba(0,0,0,0.05);
}

nav .logo{
font-family:'Cormorant Garamond', serif;
font-size:1.4rem;
letter-spacing:2px;
}

nav a{
text-decoration:none;
color:#1c1c1c;
margin-left:30px;
font-size:0.9rem;
letter-spacing:1px;
text-transform:uppercase;
}

header{
height:100vh;
background:url("hero.jpg") center/cover no-repeat;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
color:white;
position:relative;
}

header::after{
content:"";
position:absolute;
inset:0;
background:rgba(0,0,0,0.55);
}

.header-content{
position:relative;
z-index:2;
}

header h1{
font-size:4rem;
margin-bottom:15px;
}

header p{
font-size:1.2rem;
letter-spacing:2px;
text-transform:uppercase;
}

.section{
padding:120px 12%;
max-width:1200px;
margin:auto;
}

.section h2{
font-size:2.5rem;
margin-bottom:40px;
position:relative;
}

.section h2::after{
content:"";
display:block;
width:60px;
height:1px;
background:#1c1c1c;
margin-top:15px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
gap:60px;
}

.card{
background:white;
padding:50px;
border:1px solid rgba(0,0,0,0.06);
transition:0.4s ease;
}

.card:hover{
transform:translateY(-8px);
box-shadow:0 20px 40px rgba(0,0,0,0.08);
}

.image-section img{
width:100%;
display:block;
}

ul{
margin-top:20px;
}

li{
margin-bottom:12px;
}

.contact-form{
max-width:700px;
margin:auto;
}

input,textarea{
width:100%;
padding:18px;
margin-bottom:20px;
border:none;
border-bottom:1px solid rgba(0,0,0,0.3);
background:transparent;
font-size:1rem;
}

input:focus, textarea:focus{
outline:none;
border-bottom:1px solid #000;
}

button{
background:#1c1c1c;
color:white;
padding:16px;
border:none;
width:100%;
letter-spacing:2px;
text-transform:uppercase;
font-size:0.9rem;
cursor:pointer;
transition:0.3s ease;
}

button:hover{
background:#333;
}

footer{
background:#1c1c1c;
color:white;
padding:60px 10%;
text-align:center;
letter-spacing:1px;
}

@media(max-width:768px){

header h1{
font-size:2.8rem;
}

.section{
padding:80px 8%;
}

nav{
padding:20px 8%;
}

}

</style>
</head>

<body>

<nav>
<div class="logo">ESSENS NO.27</div>
<div>
<a href="#">Om</a>
<a href="#">Løsninger</a>
<a href="#">Kontakt</a>
</div>
</nav>

<header>
<div class="header-content">
<h1>Essens No.27</h1>
<p>Kantineløsninger med sjæl, kvalitet og personlighed</p>
</div>
</header>

<section class="section">
<h2>Hvem er Essens No.27?</h2>
<p>Essens No.27 er en moderne kantinevirksomhed, der specialdesigner løsninger ud fra den enkelte kundes behov. Vi tror på, at frokost ikke blot handler om mad – men om trivsel, energi og fællesskab.</p>
</section>

<section class="section grid">
<div class="card">
<h3>Vores Fokus</h3>
<ul>
<li>Glade kunder</li>
<li>Kompromisløs kvalitet</li>
<li>Personlig service</li>
<li>Skræddersyede løsninger</li>
</ul>
</div>

<div class="card">
<h3>Vores Filosofi</h3>
<ul>
<li>Respekt for råvaren</li>
<li>Sæsonens bedste ingredienser</li>
<li>Smag frem for pynt</li>
<li>Værtsskab i øjenhøjde</li>
</ul>
</div>
</section>

<section class="image-section">
<img src="collage.jpg" alt="Essens No.27 kok og mad">
</section>

<section class="section">
<h2>Kontakt</h2>
<div class="contact-form">
<form action="mailto:essens.no27@gmail.com" method="POST" enctype="text/plain">
<input type="text" name="Navn" placeholder="Navn" required>
<input type="text" name="Virksomhed" placeholder="Virksomhed" required>
<input type="email" name="Email" placeholder="E-mail" required>
<textarea name="Besked" rows="4" placeholder="Besked"></textarea>
<button type="submit">Send forespørgsel</button>
</form>
</div>
</section>

<footer>
© 2026 Essens No.27 — Kantine & Events
</footer>

</body>
</html>

--
Med Venlig hilsen 

Mads Børgesen 
Direktør & Stifter
Essens No.27 Kantine & Event 
Essens.no27@gmail.com
