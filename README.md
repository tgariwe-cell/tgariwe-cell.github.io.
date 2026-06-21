<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Team Nissan PG720 Zimbabwe</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#111;
    color:#fff;
    line-height:1.6;
}

header{
    background:#000;
    position:sticky;
    top:0;
    z-index:1000;
}

nav{
    max-width:1200px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px;
}

.logo{
    color:#e60000;
    font-size:28px;
    font-weight:bold;
}

nav ul{
    list-style:none;
    display:flex;
}

nav ul li{
    margin-left:25px;
}

nav ul li a{
    color:white;
    text-decoration:none;
    transition:0.3s;
}

nav ul li a:hover{
    color:#e60000;
}

.hero{
    height:90vh;
    background:
    linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.7)),
    url("images/hero.jpg");
    background-size:cover;
    background-position:center;

    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
}

.hero-content h1{
    font-size:60px;
    margin-bottom:20px;
}

.hero-content p{
    font-size:22px;
}

.btn{
    display:inline-block;
    margin-top:30px;
    padding:15px 35px;
    background:#e60000;
    color:white;
    text-decoration:none;
    border-radius:5px;
    transition:0.3s;
}

.btn:hover{
    background:#ff2d2d;
}

section{
    max-width:1200px;
    margin:auto;
    padding:80px 20px;
}

.section-title{
    text-align:center;
    font-size:40px;
    color:#e60000;
    margin-bottom:50px;
}

.about p{
    text-align:center;
    font-size:20px;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
}

.card{
    background:#1a1a1a;
    border-radius:10px;
    overflow:hidden;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card-content h3{
    color:#e60000;
    margin-bottom:10px;
}

.tech-list{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.tech-item{
    background:#1a1a1a;
    padding:25px;
    border-left:5px solid #e60000;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
}

.gallery img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:10px;
}

.marketplace{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
}

.market-item{
    background:#1a1a1a;
    padding:25px;
    border-radius:10px;
}

.market-item h3{
    color:#e60000;
    margin-bottom:10px;
}

.contact form{
    max-width:700px;
    margin:auto;
}

.contact input,
.contact textarea{
    width:100%;
    padding:15px;
    margin-bottom:20px;
    border:none;
    border-radius:5px;
}

.contact textarea{
    height:150px;
}

.contact button{
    background:#e60000;
    color:white;
    padding:15px 40px;
    border:none;
    cursor:pointer;
    border-radius:5px;
}

footer{
    background:#000;
    text-align:center;
    padding:30px;
    margin-top:50px;
}

@media(max-width:900px){

nav{
    flex-direction:column;
}

nav ul{
    flex-wrap:wrap;
    justify-content:center;
    margin-top:20px;
}

.hero-content h1{
    font-size:40px;
}

.hero-content p{
    font-size:18px;
}

}
</style>

</head>

<body>

<header>

<nav>

<div class="logo">
TEAM NISSAN PG720 ZIMBABWE
</div>

<ul>
<li><a href="#home">Home</a></li>
<li><a href="#about">About</a></li>
<li><a href="#members">Members</a></li>
<li><a href="#technical">Technical</a></li>
<li><a href="#gallery">Gallery</a></li>
<li><a href="#market">Market</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>

</header>

<section class="hero" id="home">

<div class="hero-content">

<h1>TEAM NISSAN PG720 ZIMBABWE</h1>

<p>
Preserving the legend. Sharing the passion.
Keeping the PG720 alive.
</p>

<a href="#about" class="btn">
Join The Team
</a>

</div>

</section>


<section id="about" class="about">

<h2 class="section-title">About Us</h2>

<p>

Team Nissan PG720 Zimbabwe is a community of owners,
restorers and enthusiasts dedicated to preserving one
of Zimbabwe's most iconic pickup trucks.

We share technical knowledge, organise meetups and
celebrate the legacy of the Nissan PG720.

</p>

</section>


<section id="members">

<h2 class="section-title">
Members' Rides
</h2>

<div class="cards">

<div class="card">

<img src="images/member1.jpg">

<div class="card-content">

<h3>Restored PG720</h3>

<p>
Classic restoration with original petrol engine and
factory wheels.
</p>

</div>

</div>

<div class="card">

<img src="images/member2.jpg">

<div class="card-content">

<h3>Off-road Build</h3>

<p>
Lifted suspension, mud tyres and custom bumper.
</p>

</div>

</div>

<div class="card">

<img src="images/member3.jpg">

<div class="card-content">

<h3>Turbo Diesel Swap</h3>

<p>
Modern turbo diesel conversion with upgraded brakes.
</p>

</div>

</div>

</div>

</section>


<section id="technical">

<h2 class="section-title">

Technical Corner

</h2>

<div class="tech-list">

<div class="tech-item">

<h3>Engine Swaps</h3>

<p>
TD27, QD32, Z20 and SD23 conversion guides.
</p>

</div>

<div class="tech-item">

<h3>Brake Upgrades</h3>

<p>
Disc brake conversions and parts interchange.
</p>

</div>

<div class="tech-item">

<h3>Wiring Diagrams</h3>

<p>
Electrical troubleshooting and wiring schematics.
</p>

</div>

<div class="tech-item">

<h3>Suspension</h3>

<p>
Lowering, lifting and heavy duty upgrades.
</p>

</div>

</div>

</section>


<section id="gallery">

<h2 class="section-title">

Gallery

</h2>

<div class="gallery">

<img src="images/gallery1.jpg">

<img src="images/gallery2.jpg">

<img src="images/gallery3.jpg">

<img src="images/gallery4.jpg">

<img src="images/gallery5.jpg">

<img src="images/gallery6.jpg">

</div>

</section>


<section id="market">

<h2 class="section-title">

Marketplace

</h2>

<div class="marketplace">

<div class="market-item">

<h3>Vehicles For Sale</h3>

<p>
Buy and sell Nissan PG720 pickups.
</p>

</div>

<div class="market-item">

<h3>Parts</h3>

<p>
Engines, gearboxes, body panels and accessories.
</p>

</div>

<div class="market-item">

<h3>Wanted Ads</h3>

<p>
Looking for a hard-to-find part? Post it here.
</p>

</div>

</div>

</section>


<section id="contact" class="contact">

<h2 class="section-title">

Contact Us

</h2>

<form>

<input type="text" placeholder="Your Name">

<input type="email" placeholder="Email">

<textarea placeholder="Your Message"></textarea>

<button type="submit">

Send Message

</button>

</form>

</section>


<footer>

<p>

© 2026 Team Nissan PG720 Zimbabwe

</p>

<p>

Preserving the legend since day one.

</p>

</footer>

</body>
</html>
