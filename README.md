hurry up! order now

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Kumaon Bakers | Fresh Cakes Near You</title>

<meta name="description" content="Order fresh cakes online from Kumaon Bakers. Premium birthday cakes, custom cakes & pastries. Call or WhatsApp now!">

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}
body{background:#fffafc;color:#333;}

/* NAV */
nav{
position:sticky;top:0;background:white;
padding:15px 8%;display:flex;justify-content:space-between;
box-shadow:0 2px 10px rgba(0,0,0,0.05);
z-index:1000;
}

/* HERO */
.hero{
height:100vh;
background:linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.5)),
url('https://images.unsplash.com/photo-1551024506-0bccd828d307') center/cover;
display:flex;align-items:center;justify-content:center;
text-align:center;color:white;
}

.hero h1{font-size:45px;}
.hero p{margin:10px 0;}

.btn{
padding:12px 25px;border-radius:25px;
text-decoration:none;margin:10px;display:inline-block;
font-weight:600;
}

.primary{background:#ff6b81;color:white;}
.whatsapp{background:#25D366;color:white;}

/* TRUST */
.trust{
display:flex;justify-content:center;
gap:20px;margin-top:20px;flex-wrap:wrap;
}

.trust div{
background:white;padding:10px 15px;
border-radius:20px;font-size:14px;
box-shadow:0 2px 10px rgba(0,0,0,0.05);
}

/* SECTION */
section{padding:60px 8%;text-align:center;}

/* CARDS */
.flex{display:flex;flex-wrap:wrap;gap:20px;justify-content:center;}

.card{
background:white;padding:20px;width:260px;
border-radius:12px;
box-shadow:0 5px 15px rgba(0,0,0,0.05);
}

.card img{width:100%;border-radius:10px;}

/* REVIEWS */
.review{
background:white;padding:15px;
border-radius:10px;width:260px;
box-shadow:0 5px 15px rgba(0,0,0,0.05);
}

/* INSTAGRAM */
.insta img{
width:250px;border-radius:10px;
}

/* FAQ */
.faq{
text-align:left;max-width:600px;margin:auto;
}

.faq h4{margin-top:10px;}

/* CONTACT */
input,textarea{
width:100%;padding:12px;margin:10px 0;
border-radius:8px;border:1px solid #ddd;
}

/* FLOAT */
.float{
position:fixed;bottom:20px;right:20px;
background:#25D366;color:white;
padding:15px;border-radius:50%;
font-size:20px;text-decoration:none;
}

/* MOBILE CTA */
.mobile-cta{
display:none;
position:fixed;bottom:0;width:100%;
background:white;padding:10px;
justify-content:space-around;
box-shadow:0 -2px 10px rgba(0,0,0,0.1);
}

@media(max-width:768px){
.mobile-cta{display:flex;}
.hero h1{font-size:28px;}
}
</style>
</head>

<body>

<nav>
<h2>Kumaon Bakers</h2>
<div>
<a href="#">Home</a>
<a href="#menu">Menu</a>
<a href="#reviews">Reviews</a>
<a href="#contact">Contact</a>
</div>
</nav>

<!-- HERO -->
<section class="hero">
<div>
<h1>Kumaon Bakers 🎂</h1>
<p>Fresh Cakes | Custom Designs | Same Day Delivery</p>

<div class="trust">
<div>⭐ 4.8 Rating</div>
<div>🎂 Fresh Daily</div>
<div>🚚 Fast Delivery</div>
</div>

<a href="tel:08860333005" class="btn primary">Order Now</a>
<a href="https://wa.me/918860333005" class="btn whatsapp">WhatsApp</a>
</div>
</section>

<!-- MENU -->
<section id="menu">
<h2>Our Cakes</h2>
<p>₹200 – ₹1000 | Avg ₹600–₹800</p>

<div class="flex">
<div class="card">
<img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c">
<h3>Birthday Cakes</h3>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587">
<h3>Custom Cakes</h3>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1587241321921-91a834d6d191">
<h3>Pastries</h3>
</div>
</div>
</section>

<!-- REVIEWS -->
<section id="reviews">
<h2>⭐ Google Reviews (4.8)</h2>

<div class="flex">
<div class="review">"Staff is so generous and happy to serve you."</div>
<div class="review">"Amazing cakes, humble people."</div>
<div class="review">"Birthday cakes are very tasty."</div>
</div>
</section>

<!-- INSTAGRAM -->
<section class="insta">
<h2>Follow Us on Instagram</h2>

<div class="flex">
<img src="https://images.unsplash.com/photo-1542826438-bd32f43d626f">
<img src="https://images.unsplash.com/photo-1603532648955-039310d9ed75">
<img src="https://images.unsplash.com/photo-1606312619070-d48b4c652a52">
</div>
</section>

<!-- FAQ -->
<section>
<h2>FAQs</h2>
<div class="faq">
<h4>Do you deliver same day?</h4>
<p>Yes, based on availability.</p>

<h4>Can I order custom cakes?</h4>
<p>Yes, we specialize in custom cakes.</p>

<h4>How to order?</h4>
<p>Call or WhatsApp us directly.</p>
</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2>Place Your Order</h2>

<form onsubmit="sendOrder(); return false;">
<input id="name" placeholder="Name" required>
<input id="phone" placeholder="Phone" required>
<textarea id="order" placeholder="Cake details"></textarea>

<button class="btn primary">Send Order</button>
</form>
</section>

<!-- FLOAT -->
<a href="https://wa.me/918860333005" class="float">💬</a>

<!-- MOBILE CTA -->
<div class="mobile-cta">
<a href="tel:08860333005" class="btn primary">Call</a>
<a href="https://wa.me/918860333005" class="btn whatsapp">WhatsApp</a>
</div>

<script>
function sendOrder(){
let n=document.getElementById("name").value;
let p=document.getElementById("phone").value;
let o=document.getElementById("order").value;

window.open(`https://wa.me/918860333005?text=New Order:%0AName: ${n}%0APhone: ${p}%0ADetails: ${o}`);
}
</script>

</body>
</html>
