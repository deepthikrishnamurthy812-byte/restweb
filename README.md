# Ex.07 Restaurant Website
## Date: 02.12.2026
## REF NO: 26010361

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
    <title>Pizza Haven Restaurant</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: #edf0ee;
    font-family: Georgia, serif;
    color: #242424;
}

.container {
    width: 92%;
    max-width: 1100px;
    margin: auto;
}

/* HEADER */

header {
    text-align: center;
    padding: 35px;
    color: #173b57;
}

header h1 {
    font-size: 35px;
    letter-spacing: 5px;
}

/* NAVIGATION */

nav {
    display: flex;
    justify-content: space-around;
    background-color: #303234;
    padding: 16px;
    border-radius: 15px;
    margin-bottom: 30px;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 18px;
    font-weight: bold;
}

nav a:hover {
    color: #ffd58a;
}

/* HOME BANNER */

.banner {
    background-image: linear-gradient(
        rgba(0,0,0,0.5),
        rgba(0,0,0,0.5)
    ), url("https://images.unsplash.com/photo-1513104890138-7c749659a591?w=1500");

    background-size: cover;
    background-position: center;
    height: 220px;
    border-radius: 18px;
    padding: 40px;
    color: white;
}

.banner h2 {
    font-size: 38px;
    margin-bottom: 15px;
}

/* CARDS */

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-top: 25px;
    margin-bottom: 30px;
}

.card {
    background-color: #f7e7d2;
    padding: 18px;
    border-radius: 18px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

.card h2 {
    margin-bottom: 15px;
}

.card h3 {
    margin-top: 12px;
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
}

.card p {
    margin: 12px 0;
    line-height: 1.5;
}

.card b {
    color: #d83a35;
}

.card a {
    color: #173b57;
    font-weight: bold;
}

/* SECTION HEADINGS */

section {
    scroll-margin-top: 80px;
}

.title {
    color: #173b57;
    font-size: 32px;
    margin-top: 35px;
    margin-bottom: 15px;
}

/* ADMINISTRATION */

.people img {
    height: 220px;
    object-fit: cover;
}

/* CONTACT */

.contact {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin-top: 25px;
}

.contact-box {
    background-color: #f7e7d2;
    padding: 30px;
    border-radius: 15px;
}

.contact-box h2 {
    color: #173b57;
    margin-bottom: 15px;
}

.contact-box p {
    margin: 10px 0;
    line-height: 1.6;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 25px;
    border-top: 2px solid #9ba6a0;
    margin-top: 35px;
}

/* RESPONSIVE DESIGN */

@media(max-width: 760px) {

    .cards {
        grid-template-columns: repeat(2, 1fr);
    }

    nav {
        flex-wrap: wrap;
        gap: 15px;
    }

}

@media(max-width: 520px) {

    .cards,
    .contact {
        grid-template-columns: 1fr;
    }

    .banner h2 {
        font-size: 27px;
    }

}

</style>
</head>

<body>

<div class="container">

<!-- HEADER -->

<header>
    <h1>🍕 PIZZA HAVEN</h1>
</header>

<!-- NAVIGATION -->

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#administration">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>


<!-- HOME PAGE -->

<section id="home">

    <div class="banner">

        <h2>30% Off This Weekend!</h2>

        <p>
            Enjoy delicious pizzas made with fresh ingredients.
            Taste the happiness in every bite!
        </p>

    </div>

    <div class="cards">

        <div class="card">

            <h2>Our New Menu</h2>

            <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=500" alt="Pizza">

            <p>
                Discover our delicious pizzas, pasta
                and exciting new flavours.
            </p>

            <a href="#menu">See our new menu</a>

        </div>


        <div class="card">

            <h2>Book a Table</h2>

            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=500" alt="Restaurant">

            <p>
                Enjoy a wonderful dining experience
                with your friends and family.
            </p>

            <a href="#contact">Book your table now</a>

        </div>


        <div class="card">

            <h2>Opening Hours</h2>

            <img src="https://images.unsplash.com/photo-1556909212-d5b604d0c90d?w=500" alt="Chef">

            <p>
                Mon - Fri: 11 AM - 10 PM<br>
                Sat: 11 AM - 11 PM<br>
                Sun: 11 AM - 11 PM
            </p>

        </div>

    </div>

</section>


<!-- MENU PAGE -->

<section id="menu">

    <h2 class="title">Our Delicious Menu</h2>

    <div class="cards">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1579751626657-72bc17010498?w=500" alt="Margherita">
            <h3>Margherita Pizza</h3>
            <p>Cheese, tomato and fresh basil.</p>
            <b>₹199</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=500" alt="Farmhouse">
            <h3>Farmhouse Pizza</h3>
            <p>Onion, capsicum and mushrooms.</p>
            <b>₹279</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=500" alt="Paneer Pizza">
            <h3>Paneer Tikka Pizza</h3>
            <p>Spicy paneer with vegetables.</p>
            <b>₹299</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1628840042765-356cda07504e?w=500" alt="Pepperoni">
            <h3>Pepperoni Pizza</h3>
            <p>Cheesy pizza with pepperoni.</p>
            <b>₹349</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1571407970349-bc81e7e96d47?w=500" alt="Veggie Pizza">
            <h3>Veggie Supreme</h3>
            <p>Fresh garden vegetables and cheese.</p>
            <b>₹319</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1593560708920-61dd98c46a4e?w=500" alt="Chicken Pizza">
            <h3>BBQ Chicken Pizza</h3>
            <p>Smoky barbecue chicken and cheese.</p>
            <b>₹379</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1573140247632-f8fd74997d5c?w=500" alt="Garlic Bread">
            <h3>Garlic Bread</h3>
            <p>Toasted bread with garlic butter.</p>
            <b>₹119</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500" alt="Pasta">
            <h3>Pasta Alfredo</h3>
            <p>Creamy white sauce pasta.</p>
            <b>₹229</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=500" alt="French Fries">
            <h3>French Fries</h3>
            <p>Crispy golden potato fries.</p>
            <b>₹99</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1608039829572-78524f79c4c7?w=500" alt="Chicken Wings">
            <h3>Chicken Wings</h3>
            <p>Juicy wings with special seasoning.</p>
            <b>₹249</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=500" alt="Chocolate Cake">
            <h3>Choco Lava Cake</h3>
            <p>Warm chocolate dessert.</p>
            <b>₹109</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=500" alt="Cold Coffee">
            <h3>Cold Coffee</h3>
            <p>Chilled coffee with creamy foam.</p>
            <b>₹129</b>
        </div>

    </div>

</section>


<!-- ADMINISTRATION PAGE -->

<section id="administration">

    <h2 class="title">Our Administration Team</h2>

    <div class="cards people">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?w=400" alt="Aarav">
            <h3>Aarav Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?w=400" alt="Meera">
            <h3>Meera Sharma</h3>
            <p>Head Chef</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=400" alt="Rohan">
            <h3>Rohan Das</h3>
            <p>Assistant Chef</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=400" alt="Ananya">
            <h3>Ananya Iyer</h3>
            <p>Customer Relations Manager</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?w=400" alt="Vikram">
            <h3>Vikram Singh</h3>
            <p>Operations Supervisor</p>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df?w=400" alt="Priya">
            <h3>Priya Nair</h3>
            <p>Accounts Manager</p>
        </div>

    </div>

</section>


<!-- CONTACT US PAGE -->

<section id="contact">

    <h2 class="title">Contact Us</h2>

    <div class="contact">

        <div class="contact-box">

            <h2>Our Address</h2>

            <p>
                12, Main Road,<br>
                Pallavaram, Chennai,<br>
                Tamil Nadu - 600043.
            </p>

        </div>


        <div class="contact-box">

            <h2>Phone Number</h2>

            <p>+91 98765 43210</p>

        </div>


        <div class="contact-box">

            <h2>Email Address</h2>

            <p>hello@pizzahaven.example</p>

        </div>


        <div class="contact-box">

            <h2>Opening Hours</h2>

            <p>Monday - Friday: 11 AM - 10 PM</p>

            <p>Saturday - Sunday: 11 AM - 11 PM</p>

        </div>

    </div>

</section>


<!-- FOOTER -->

<footer>

    <p>
        © 2026 Pizza Haven |
        Designed by Deepthi K K
    </p>

</footer>

</div>

</body>
</html>

```
## OUTPUT:

![alt text](<Screenshot (105) - Copy.png>)
![alt text](<Screenshot (104) - Copy.png>)
![alt text](<Screenshot (107) - Copy.png>)
![alt text](<Screenshot (108).png>)
![alt text](<Screenshot (109).png>)
![alt text](<Screenshot (110).png>) 
![alt text](<Screenshot (111).png>)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
