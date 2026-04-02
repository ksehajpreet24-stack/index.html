<!DOCTYPE html>
<html>
<head>
<title>Brookies Delight</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #f8f5f2;
}

nav {
    background: #2c2c2c;
    color: white;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
}

.hero {
    background: #333;
    background: url('file:///C:/Users/HP/Desktop/brookies/21.jpg');
    color: white;
    text-align: center;
    padding: 80px;
}

.container {
    padding: 40px;
    text-align: center;
}

.cards {
    display: flex;
    justify-content: center;
    gap: 20px;
}

.card {
    background: white;
    width: 220px;
    padding: 15px;
    border-radius: 12px;
    box-shadow: 0 5px 12px rgba(0,0,0,0.2);
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 10px;
}

footer {
    background: #2c2c2c;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>

</head>

<body>

<nav>
    <h1>Brookies Delight 🍪</h1>
    <a href="#">Home</a>
    <a href="#">Flavours</a>
    <a href="#contact">Contact</a>
</nav>
<div class="hero">
    <h2>Fresh & Tasty Brookies</h2>
    <p>Soft inside, crispy outside ❤️</p>
<button class="btn"onclick="alert('order placed!')">Order now</button>
</div>
<div class="container">
    <h2>Our Flavours ($8 each)</h2>

    <div class="cards">

        <div class="card">
            <img src="1.jpg">
            <h3>Oatmeal Cookie</h3>
            <p>$8</p>
        </div>

        <div class="card">
            <img src="file:///C:/Users/HP/Desktop/brookies/2.jpg">
            <h3>Biscoff Cookie</h3>
            <p>$8</p>
        </div>

        <div class="card">
            <img src="file:///C:/Users/HP/Desktop/brookies/3.jpg">
            <h3>Chocolate Chip</h3>
            <p>$8</p>
        </div>

        <div class="card">
            <img src="file:///C:/Users/HP/Desktop/brookies/4.jpg">
            <h3>Red Velvet</h3>
            <p>$8</p>
        </div>

    </div>
</div>

<div class="container" id="contact">
    <h2>Contact Us</h2>
    <p>Email: brookies@gmail.com</p>
    <p>Phone: +91 9876543210</p>
</div>

<footer>
    <p>© 2026 Brookies Delight</p>
</footer>

</body>
</html>
