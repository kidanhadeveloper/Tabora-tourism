# Tabora-tourism
A tourism website showcasing tobacco farming, cultural heritage, and tourism attractions in Tabora Region, Tanzania.
<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tabora Tobacco Tourism</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Segoe UI',sans-serif;
}

html{
scroll-behavior:smooth;
}

body{
background:#f5f7fa;
color:#333;
}

/* NAVBAR */

nav{
position:fixed;
top:0;
left:0;
width:100%;
background:#1b5e20;
padding:15px 8%;
display:flex;
justify-content:space-between;
align-items:center;
z-index:1000;
}

.logo{
font-size:28px;
font-weight:bold;
color:#fff;
}

nav ul{
display:flex;
list-style:none;
}

nav ul li{
margin-left:25px;
}

nav ul li a{
color:white;
text-decoration:none;
font-weight:600;
transition:.3s;
}

nav ul li a:hover{
color:#ffd54f;
}

/* HERO */

.hero{
height:100vh;
background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1600&q=80');
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
}

.hero-content h1{
font-size:4rem;
margin-bottom:20px;
}

.hero-content p{
font-size:1.3rem;
margin-bottom:30px;
}

.btn{
display:inline-block;
background:#ffb300;
color:#000;
padding:15px 30px;
border-radius:30px;
text-decoration:none;
font-weight:bold;
transition:.3s;
}

.btn:hover{
transform:scale(1.05);
}

/* SECTIONS */

section{
padding:90px 8%;
}

.section-title{
text-align:center;
font-size:2.5rem;
margin-bottom:40px;
color:#1b5e20;
}

/* ABOUT */

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
align-items:center;
}

.about img{
width:100%;
border-radius:15px;
}

.about p{
line-height:1.8;
font-size:18px;
}

/* SERVICES */

.services{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,.1);
transition:.3s;
}

.card:hover{
transform:translateY(-10px);
}

.card h3{
color:#1b5e20;
margin-bottom:10px;
}

/* GALLERY */

.gallery{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:20px;
}

.gallery img{
width:100%;
height:250px;
object-fit:cover;
border-radius:15px;
transition:.4s;
}

.gallery img:hover{
transform:scale(1.05);
}

/* CONTACT */

.contact{
max-width:700px;
margin:auto;
background:white;
padding:30px;
border-radius:15px;
box-shadow:0 5px 20px rgba(0,0,0,.1);
}

.contact input,
.contact textarea{
width:100%;
padding:15px;
margin:10px 0;
border:1px solid #ccc;
border-radius:8px;
}

.contact button{
width:100%;
padding:15px;
background:#1b5e20;
color:white;
border:none;
border-radius:8px;
font-size:18px;
cursor:pointer;
}

.success{
margin-top:15px;
background:#d4edda;
color:#155724;
padding:12px;
border-radius:8px;
display:none;
}

/* FOOTER */

footer{
background:#1b5e20;
color:white;
text-align:center;
padding:30px;
}

/* MOBILE */

@media(max-width:768px){

.hero-content h1{
font-size:2.5rem;
}

.about{
grid-template-columns:1fr;
}

nav{
flex-direction:column;
}

nav ul{
margin-top:10px;
}

}

</style>
</head>

<body>

<nav>

<div class="logo">TABORA TOURISM</div>

<ul>
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#services">Services</a></li>
<li><a href="#gallery">Gallery</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

<section class="hero" id="home">

<div class="hero-content">

<h1>Tabora Tobacco Tourism</h1>

<p>
Karibu ugundue mashamba ya tumbaku, utamaduni wa Tabora na vivutio vya kipekee vya utalii wa kilimo.
</p>

<a href="#about" class="btn">Explore Now</a>

</div>

</section>

<section id="about">

<h2 class="section-title">Kuhusu Sisi</h2>

<div class="about">

<img src="https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=1200&q=80">

<div>

<p>
Mkoa wa Tabora ni moja ya maeneo makubwa yanayozalisha tumbaku nchini Tanzania. Kupitia utalii wa kilimo, wageni wanaweza kutembelea mashamba ya tumbaku, kujifunza mbinu za uzalishaji, uvunaji na uhifadhi wa zao hili muhimu.
</p>

<br>

<p>
Utalii huu pia unatoa nafasi ya kujifunza utamaduni wa wenyeji, historia ya Tabora na kufurahia mazingira ya asili.
</p>

</div>

</div>

</section>

<section id="services">

<h2 class="section-title">Huduma Zetu</h2>

<div class="services">

<div class="card">
<h3>Farm Tours</h3>
<p>Ziara za mashamba makubwa ya tumbaku.</p>
</div>

<div class="card">
<h3>Cultural Tourism</h3>
<p>Kujifunza mila na desturi za Tabora.</p>
</div>

<div class="card">
<h3>Photography</h3>
<p>Mandhari nzuri kwa wapiga picha.</p>
</div>

<div class="card">
<h3>Agricultural Training</h3>
<p>Mafunzo ya kilimo bora cha tumbaku.</p>
</div>

</div>

</section>

<section id="gallery">

<h2 class="section-title">Gallery</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1200&q=80">

<img src="https://images.unsplash.com/photo-1465379944081-7f47de8d74ac?auto=format&fit=crop&w=1200&q=80">

<img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1200&q=80">

<img src="https://images.unsplash.com/photo-1465146344425-f00d5f5c8f07?auto=format&fit=crop&w=1200&q=80">

<img src="https://images.unsplash.com/photo-1472396961693-142e6e269027?auto=format&fit=crop&w=1200&q=80">

<img src="https://images.unsplash.com/photo-1464226184884-fa280b87c399?auto=format&fit=crop&w=1200&q=80">

</div>

</section>

<section id="contact">

<h2 class="section-title">Wasiliana Nasi</h2>

<div class="contact">

<form id="contactForm">

<input type="text" placeholder="Jina Kamili" required>

<input type="email" placeholder="Barua Pepe" required>

<textarea rows="6" placeholder="Andika ujumbe wako hapa..." required></textarea>

<button type="submit">Tuma Ujumbe</button>

</form>

<div class="success" id="successMsg">
Ujumbe wako umetumwa kikamilifu!
</div>

</div>

</section>

<footer>

<h3>Tabora Tobacco Tourism</h3>

<p>Email: info@taboratobaccotourism.com</p>

<p>Simu: +255 700 000 000</p>

<p>© 2026 All Rights Reserved</p>

</footer>

<script>

document.getElementById("contactForm").addEventListener("submit",function(e){

e.preventDefault();

document.getElementById("successMsg").style.display="block";

this.reset();

});

</script>

</body>
</html>
