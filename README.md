<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yamaha R15 S | Dream Bike</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #080b12;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #101522;
}

.logo {
    color: #ff3030;
    font-size: 30px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 16px;
}

nav a:hover {
    color: #ff3030;
}

.hero {
    min-height: 600px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 60px 8%;
    background: linear-gradient(120deg, #111827, #080b12);
}

.hero-content {
    max-width: 500px;
}

.hero h1 {
    font-size: 65px;
    color: #ff3030;
    margin-bottom: 15px;
}

.hero h2 {
    font-size: 30px;
    margin-bottom: 20px;
}

.hero p {
    color: #bbb;
    line-height: 1.7;
    margin-bottom: 25px;
}

.hero img {
    width: 55%;
    max-width: 650px;
    border-radius: 15px;
}

.btn {
    display: inline-block;
    background: #ff3030;
    color: white;
    padding: 14px 30px;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
    border: none;
    cursor: pointer;
}

.btn:hover {
    background: white;
    color: #ff3030;
}

section {
    padding: 70px 8%;
    text-align: center;
}

section h2 {
    font-size: 35px;
    margin-bottom: 35px;
}

.specs {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

.card {
    background: #151c2b;
    padding: 30px 15px;
    border-radius: 10px;
    border-bottom: 3px solid #ff3030;
}

.card h3 {
    color: #ff3030;
    margin-bottom: 12px;
}

.card p {
    color: #ccc;
}

.features {
    background: #101522;
}

.features p {
    margin: 15px;
    color: #ccc;
}

.booking {
    background: linear-gradient(120deg, #ff3030, #8b0000);
}

.booking h2 {
    margin-bottom: 15px;
}

.booking p {
    margin-bottom: 25px;
}

footer {
    text-align: center;
    padding: 25px;
    background: #080b12;
    color: #aaa;
}

@media(max-width: 768px) {
    header {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 8px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
        gap: 35px;
    }

    .hero h1 {
        font-size: 45px;
    }

    .hero img {
        width: 100%;
    }

    .specs {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 450px) {
    .specs {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">YAMAHA R15</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#specs">Specifications</a>
        <a href="#features">Features</a>
        <a href="#booking">Contact</a>
    </nav>
</header>

<div class="hero" id="home">
    <div class="hero-content">
        <h1>R15 V3 S</h1>
        <h2>Rule The Roads</h2>
        <p>
            Experience the power of racing DNA.
            Yamaha R15 combines aggressive styling,
            advanced technology and thrilling performance.
        </p>
        <a href="#specs" class="btn">Explore Bike</a>
    </div>

    <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=1000"
         alt="Sports motorcycle">
</div>

<section id="specs">
    <h2>Bike Specifications</h2>

    <div class="specs">
        <div class="card">
            <h3>Engine</h3>
            <p>155cc Liquid Cooled</p>
        </div>

        <div class="card">
            <h3>Power</h3>
            <p>18.4 PS (approx.)</p>
        </div>

        <div class="card">
            <h3>Transmission</h3>
            <p>6 Speed Gearbox</p>
        </div>

        <div class="card">
            <h3>Technology</h3>
            <p>VVA Technology</p>
        </div>
    </div>
</section>

<section class="features" id="features">
    <h2>Special Features</h2>
    <p>✔ Aggressive Sporty Design</p>
    <p>✔ Dual Channel ABS</p>
    <p>✔ Traction Control System</p>
    <p>✔ Assist and Slipper Clutch</p>
    <p>✔ Digital Instrument Cluster</p>
</section>

<section class="booking" id="booking">
    <h2>Ready For Your Next Ride?</h2>
    <p>Discover the Yamaha R15 experience.</p>
    <button class="btn" onclick="contactUs()">
        Contact Us
    </button>
</section>

<footer>
    <p>© 2026 Yamaha R15 Website | Designed with HTML & CSS</p>
</footer>

<script>
function contactUs() {
    alert("Thank you for your interest in Yamaha R15!");
}
</script>

</body>
</html>
