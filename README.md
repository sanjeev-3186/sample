
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BMW Motorrad | Premium Showroom</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #080b12;
    color: white;
}

header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(5,8,15,.96);
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 7%;
    border-bottom: 1px solid #292d37;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: #fff;
}

.logo span { color: #1689ff; }

nav {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
    transition: .3s;
}

nav a:hover { color: #1689ff; }

section {
    padding: 85px 7%;
    scroll-margin-top: 75px;
}

.hero {
    min-height: 88vh;
    display: flex;
    align-items: center;
    background:
    linear-gradient(90deg, #05080fee, #05080b77),
    url("https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=1800&q=90");
    background-size: cover;
    background-position: center;
}

.hero-content { max-width: 650px; }

.hero h1 {
    font-size: clamp(40px, 7vw, 75px);
    line-height: 1.1;
    margin-bottom: 20px;
}

.hero h1 span { color: #1689ff; }

.hero p {
    color: #ccc;
    line-height: 1.8;
    margin-bottom: 30px;
}

.btn {
    display: inline-block;
    padding: 14px 28px;
    background: #087cff;
    color: white;
    border: none;
    border-radius: 5px;
    text-decoration: none;
    cursor: pointer;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    background: #0055bb;
    transform: translateY(-3px);
}

.section-title {
    text-align: center;
    margin-bottom: 45px;
}

.section-title h2 {
    font-size: 38px;
    margin-bottom: 12px;
}

.section-title span { color: #1689ff; }

.section-title p { color: #aaa; }

.bike-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 28px;
}

.bike-card {
    background: #141923;
    border: 1px solid #293345;
    border-radius: 12px;
    overflow: hidden;
    transition: .4s;
    perspective: 1000px;
}

.bike-card:hover {
    transform: translateY(-10px) rotateX(3deg);
    box-shadow: 0 15px 35px #087cff35;
    border-color: #1689ff;
}

.bike-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    transition: .5s;
}

.bike-card:hover img {
    transform: scale(1.07);
}

.bike-info { padding: 20px; }

.bike-info h3 {
    font-size: 21px;
    margin-bottom: 12px;
}

.bike-info p {
    color: #aaa;
    line-height: 1.6;
    font-size: 14px;
    margin-bottom: 15px;
}

.price {
    color: #1689ff;
    font-weight: bold;
    margin-bottom: 15px;
}

.about {
    background: #111722;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    align-items: center;
    gap: 40px;
}

.about img {
    width: 100%;
    border-radius: 12px;
}

.about h2 {
    font-size: 38px;
    margin-bottom: 20px;
}

.about p {
    color: #bbb;
    line-height: 1.9;
    margin-bottom: 20px;
}

.form-section {
    background: #101722;
}

.form-box {
    max-width: 650px;
    margin: auto;
    padding: 35px;
    background: #171f2d;
    border-radius: 12px;
    border: 1px solid #29374c;
}

.form-box h2 {
    text-align: center;
    margin-bottom: 25px;
}

.form-box input,
.form-box select,
.form-box textarea {
    width: 100%;
    padding: 14px;
    margin-bottom: 17px;
    border: 1px solid #39465b;
    border-radius: 5px;
    background: #0b111c;
    color: white;
    outline: none;
    font-size: 15px;
}

.form-box input:focus,
.form-box select:focus,
.form-box textarea:focus {
    border-color: #1689ff;
}

.form-box textarea {
    resize: vertical;
    min-height: 110px;
}

.form-box button {
    width: 100%;
    font-size: 16px;
}

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 15px;
}

.gallery img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 10px;
    transition: .4s;
}

.gallery img:hover {
    transform: scale(1.04);
}

.contact-details {
    text-align: center;
    line-height: 2.2;
    color: #ccc;
}

.contact-details h3 {
    color: white;
    margin-bottom: 15px;
}

footer {
    background: #03060b;
    text-align: center;
    padding: 30px 15px;
    color: #aaa;
    border-top: 1px solid #252c37;
}

footer span { color: #1689ff; }

@media(max-width: 750px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav {
        justify-content: center;
        gap: 13px;
    }

    nav a { font-size: 12px; }

    section { padding: 65px 5%; }

    .form-box { padding: 22px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">BMW <span>MOTORRAD</span></div>

    <nav>
        <a href="#home">Home</a>
        <a href="#bikes">Bikes</a>
        <a href="#about">About</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
        <a href="#customer">Customer</a>
        <a href="#testdrive">Test Drive</a>
    </nav>
</header>

<!-- HOME PAGE -->
<section class="hero" id="home">
    <div class="hero-content">
        <h1>UNLEASH THE <span>RIDER</span> IN YOU</h1>
        <p>
            Welcome to BMW Motorrad Showroom.
            Experience premium engineering, powerful performance
            and extraordinary motorcycle design.
        </p>
        <a href="#bikes" class="btn">EXPLORE BIKES</a>
        <a href="#testdrive" class="btn">BOOK TEST RIDE</a>
    </div>
</section>

<!-- BIKES PAGE -->
<section id="bikes">
    <div class="section-title">
        <h2>OUR <span>BMW COLLECTION</span></h2>
        <p>Discover our premium motorcycle collection.</p>
    </div>

    <div class="bike-grid">

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=800&q=85" alt="BMW sports motorcycle">
            <div class="bike-info">
                <h3>BMW S 1000 RR</h3>
                <p>High-performance superbike with aggressive styling.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?auto=format&fit=crop&w=800&q=85" alt="Sport motorcycle">
            <div class="bike-info">
                <h3>BMW M 1000 RR</h3>
                <p>Track-inspired performance and premium design.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?auto=format&fit=crop&w=800&q=85" alt="Adventure motorcycle">
            <div class="bike-info">
                <h3>BMW R 1300 GS</h3>
                <p>Adventure touring motorcycle for every journey.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558980394-0c7e2b3b3d6e?auto=format&fit=crop&w=800&q=85" alt="Naked motorcycle">
            <div class="bike-info">
                <h3>BMW F 900 R</h3>
                <p>Dynamic roadster with a sporty riding experience.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1449426468159-d96dbf08f19f?auto=format&fit=crop&w=800&q=85" alt="BMW motorcycle">
            <div class="bike-info">
                <h3>BMW R 12</h3>
                <p>Classic roadster styling with modern engineering.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?auto=format&fit=crop&w=800&q=85" alt="BMW road motorcycle">
            <div class="bike-info">
                <h3>BMW S 1000 R</h3>
                <p>Powerful naked roadster with modern styling.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558980394-0c7e2b3b3d6e?auto=format&fit=crop&w=800&q=85" alt="Adventure bike">
            <div class="bike-info">
                <h3>BMW F 900 GS</h3>
                <p>Adventure-focused performance and versatility.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

        <div class="bike-card">
            <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=800&q=85" alt="Premium motorcycle">
            <div class="bike-info">
                <h3>BMW CE 04</h3>
                <p>Futuristic electric mobility and modern design.</p>
                <div class="price">Price on enquiry</div>
                <a href="#testdrive" class="btn">Book Test Ride</a>
            </div>
        </div>

    </div>
</section>

<!-- ABOUT PAGE -->
<section class="about" id="about">
    <div>
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=1000&q=85" alt="Motorcycle showroom">
    </div>

    <div>
        <h2>ABOUT <span style="color:#1689ff">OUR SHOWROOM</span></h2>
        <p>
            Welcome to our BMW Motorrad showroom.
            We bring together premium motorcycles,
            exceptional engineering and an unforgettable
            customer experience.
        </p>
        <p>
            Explore different motorcycle styles, discover
            your favourite model and experience the thrill
            of riding.
        </p>
        <a href="#contact" class="btn">CONTACT US</a>
    </div>
</section>

<!-- GALLERY PAGE -->
<section id="gallery">
    <div class="section-title">
        <h2>BIKE <span>GALLERY</span></h2>
        <p>Explore the world of premium motorcycles.</p>
    </div>

    <div class="gallery">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 1">
        <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 2">
        <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 3">
        <img src="https://images.unsplash.com/photo-1558980394-0c7e2b3b3d6e?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 4">
        <img src="https://images.unsplash.com/photo-1449426468159-d96dbf08f19f?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 5">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 6">
        <img src="https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 7">
        <img src="https://images.unsplash.com/photo-1558981403-c5f9899a28bc?auto=format&fit=crop&w=700&q=85" alt="Motorcycle gallery 8">
    </div>
</section>

<!-- CONTACT PAGE -->
<section id="contact" class="form-section">
    <div class="section-title">
        <h2>CONTACT <span>US</span></h2>
        <p>We are happy to help you.</p>
    </div>

    <div class="form-box">
        <h2>Send an Enquiry</h2>

        <form id="contactForm">
            <input type="text" placeholder="Your Name" required>
            <input type="email" placeholder="Email Address" required>
            <input type="tel" placeholder="Phone Number"
                   pattern="[0-9]{10}" maxlength="10" required>
            <textarea placeholder="Your Message" required></textarea>
            <button class="btn" type="submit">SEND MESSAGE</button>
        </form>
    </div>
</section>

<!-- CUSTOMER DETAILS PAGE -->
<section id="customer" class="form-section">
    <div class="section-title">
        <h2>CUSTOMER <span>DETAILS</span></h2>
        <p>Register your details with our showroom.</p>
    </div>

    <div class="form-box">
        <h2>Customer Registration</h2>

        <form id="customerForm">
            <input type="text" placeholder="Full Name" required>
            <input type="email" placeholder="Email Address" required>
            <input type="tel" placeholder="Mobile Number"
                   pattern="[0-9]{10}" maxlength="10" required>
            <input type="text" placeholder="City" required>

            <select required>
                <option value="">Select Interested Bike</option>
                <option>BMW S 1000 RR</option>
                <option>BMW M 1000 RR</option>
                <option>BMW R 1300 GS</option>
                <option>BMW F 900 R</option>
                <option>BMW R 12</option>
                <option>BMW S 1000 R</option>
                <option>BMW F 900 GS</option>
                <option>BMW CE 04</option>
            </select>

            <button class="btn" type="submit">REGISTER NOW</button>
        </form>
    </div>
</section>

<!-- TEST DRIVE PAGE -->
<section id="testdrive" class="form-section">
    <div class="section-title">
        <h2>BOOK YOUR <span>TEST RIDE</span></h2>
        <p>Experience the thrill before you buy.</p>
    </div>

    <div class="form-box">
        <h2>Test Ride Booking</h2>

        <form id="testForm">
            <input type="text" placeholder="Your Full Name" required>
            <input type="tel" placeholder="Mobile Number"
                   pattern="[0-9]{10}" maxlength="10" required>
            <input type="email" placeholder="Email Address" required>

            <select required>
                <option value="">Choose Your Bike</option>
                <option>BMW S 1000 RR</option>
                <option>BMW M 1000 RR</option>
                <option>BMW R 1300 GS</option>
                <option>BMW F 900 R</option>
                <option>BMW R 12</option>
                <option>BMW S 1000 R</option>
                <option>BMW F 900 GS</option>
                <option>BMW CE 04</option>
            </select>

            <input type="date" id="rideDate" required>
            <input type="time" required>

            <button class="btn" type="submit">BOOK TEST RIDE</button>
        </form>
    </div>
</section>

<!-- FOOTER -->
<footer>
    <h2>BMW <span>MOTORRAD</span></h2>
    <p>Experience the ultimate riding machine.</p>
    <p>Contact: +91 98765 43210</p>
    <p>© 2026 BMW Motorrad Showroom. Demo website.</p>
</footer>

<script>
const rideDate = document.getElementById("rideDate");
const today = new Date();
const localToday = new Date(
    today.getTime() - today.getTimezoneOffset() * 60000
).toISOString().split("T")[0];

rideDate.min = localToday;

function handleForm(formId, message) {
    const form = document.getElementById(formId);

    form.addEventListener("submit", function(event) {
        event.preventDefault();

        if (!form.reportValidity()) return;

        alert(message);
        form.reset();

        if (formId === "testForm") {
            rideDate.min = localToday;
        }
    });
}

handleForm("contactForm",
    "Thank you! Your enquiry has been submitted successfully.");

handleForm("customerForm",
    "Customer registration completed successfully!");

handleForm("testForm",
    "Your test ride request has been received!");
</script>

</body>
</html>
