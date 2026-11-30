# Ex.05 Complex Problem: Restaurant Website
## Date:27.11.2026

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
Publish the website in Localhost.

## PROGRAM:
```
home.html

<html>
<head>
    <title>'W's resturant - Home</title>
    <link rel="stylesheet" href="home.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>'W's RESTURANT</h1>

    <h2>The taste of Indian!</h2>

    
    <p class="quote">
        "LOVE AT FIRST BITE."
    </p>

    <p class="description">
        At 'w's resturant, every dish is prepared with love and passion. Enjoy a perfect combination of taste, quality, and tradition in a warm and friendly atmosphere.".
    </p>

    <div class="images">
        <img src="res pic.jpeg">
        <img src="W resturant.jpeg">
    </div>

    <footer>
        GOPIKA SRI - (26015690)
    </footer>

</body>
</html>

home.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url('backgrond.jpeg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 90px;
    margin: 20px;
}

h2 {
    color: white;
    font-size: 40px;
    margin: 25px;
}

.quote {
    color: white;
    text-align: center;
    font-size: 23px;
    font-style: italic;
    margin: 20px;
}

.description {
    color: white;
    text-align: center;
    font-size: 22px;
    margin: 25px;
}

.images {
    display: flex;
    justify-content: space-around;
    margin: 25px 8%;
    gap: 30px;
}

.images img {
    width: 48%;
    height: 300px;
    object-fit: cover;
}

footer {
    background-color: gray;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}
a{
    text-decoration: none;
}

menu.html
<html>
<head>
    <title>'W's RESTURANT</title>
    <link href="menu.css" rel="stylesheet">
</head>

<body>

    <header>
        <nav>
            <a href="home.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="admin.html">Admin</a>
            <a href="contact.html">Contact</a>
            
        </nav>
    </header>

    <h1>MENU</h1>

    <div class="parent-card">

        <div class="card">
            <div class="card-child1">
                <img src="Biryani.jpeg">
            </div>
            <div class="card-child2">
                <h3>Biryani</h3>
                <p>Rs. 120</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="noodles.jpeg">
            </div>
            <div class="card-child2">
                <h3>Noodles</h3>
                <p>Rs. 150</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="chicken gravy.jpeg">
            </div>
            <div class="card-child2">
                <h3>Chicken Gravy</h3>
                <p>Rs. 180</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="burger.jpeg">
            </div>
            <div class="card-child2">
                <h3>Burger</h3>
                <p>Rs. 200</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="momos.jpeg">
            </div>
            <div class="card-child2">
                <h3>Momo</h3>
                <p>Rs. 200</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="red velvet.jpeg">
            </div>
            <div class="card-child2">
                <h3>Red velvet</h3>
                <p>Rs. 80</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="oreo milkshake.jpeg">
            </div>
            <div class="card-child2">
                <h3>Oreo Milkshake</h3>
                <p>Rs. 120</p>
            </div>
        </div>

        <div class="card">
            <div class="card-child1">
                <img src="juice.jpeg">
            </div>
            <div class="card-child2">
                <h3>Juice</h3>
                <p>Rs. 50</p>
            </div>
        </div>

    </div>

    <footer>
        Designed & Developed by Gopika Sri
    </footer>

</body>
</html>
menu.css
.{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}



body {
    margin: 0;
    
    background-image: url('background.jpeg');
    background-size: cover;
    background-position: center;
    
    font-family: Georgia, serif;
}


.header {
    display: flex;
    justify-content: flex-end;
    padding: 20px;
}


nav {
    display: flex;
    justify-content: space-around;
    gap: 60px;
    background-color: aliceblue;
    border: 2px solid black;
    padding: 15px 30px;
}

nav a {
    color: purple;
    font-size: 16px;
    font-weight: bold;
}


h1 {
    color: turquoise;
    font-size: 80px;
    padding: 20px;
    margin: 0;
}


.parent-card {
    display: flex;
    flex-direction: row;
    justify-content: center;
    
    gap: 10px;
    padding: 20px;
}
.card {
    display: flex;
    flex-direction: column;
    width: 12%;
    background-color: beige;
    
    padding: 12px;
    text-align: center;
    
}


.card-child1 {
    width: 100%;
    height: 180px;
}
.card-child1 img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 10px;
}


.card-child2 {
    text-align: center;
}

.card-child2 h3 {
    font-size: 18px;
    color: black;
}

.card-child2 p {
    font-size: 15px;
    color: black;
}


footer {
    background-color: seashell;
    position: fixed;
    text-align: center;
    padding: 10px;
    width: 100%;
    bottom: 0;
    left: 0;
}
a{
    text-decoration: none;
}

admin.html

<!DOCTYPE html>
<html>
<head>
    <title>'W's resturant - Admin</title>
    <link rel="stylesheet" href="admin.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>ADMINISTRATION TEAM</h1>

    <div class="admin-container">

        <div class="admin-card">
            <img src="GS.jpeg">
            <h2>GOPIKA SRI V</h2>
            <p>CEO</p>
        </div>

        <div class="admin-card">
            <img src="SM.jpeg">
            <h2>SUNDRAMOORTHY</h2>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="S new.jpeg">
            <h2>SARAAWATHI</h2>
            <p>Operations Manager</p>
        </div>

        <div class="admin-card">
            <img src="d.jpeg">
            <h2>DIVYA</h2>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="K.jpeg">
            <h2>KAVITHA</h2>
            <p>Executive Chef</p>
        </div>

        <div class="admin-card">
            <img src="L.jpeg">
            <h2>LOGA VARSHINI</h2>
            <p>Customer Service Manager</p>
        </div>

    </div>

    <footer>
        GOPIKA SRI V- (26015690)
    </footer>

</body>
</html>

admin.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url('backgrond.jpeg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 70px;
    text-align: center;
    margin: 25px;
}

.admin-container {
    display: flex;
    justify-content: space-around;
    gap: 10px;
    margin: 80px 20px;
}

.admin-card {
    background-color: beige;
    width: 17%;
    padding: 20px;
    text-align: center;
    border-radius: 12px;
}

.admin-card img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 50%;
}

.admin-card h2 {
    font-size: 21px;
    margin: 15px 0;
}

.admin-card p {
    font-size: 16px;
}

footer {
    background-color: gray;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0;
}
a{
    text-decoration: none;
}

contact.html

<html>
<head>
    <title>'W's resturant - Contact</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <nav>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

    <h1>CONTACT</h1>

    <div class="contact-details">

        <h2>Visit us at:</h2>

        <p>
            'W's resturant,<br>
            10, Anna nagar,<br>
            CA 10321<br>
            India
        </p>

        <h2>Phone:</h2>

        <p>+91 9384043202</p>

        <h2>Email ID:</h2>

        <p>gopikasri030420092@gmail.com</p>

    </div>

    <footer>
        GOPIKA SRI V - (26015690)
    </footer>

</body>
</html>

contact.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-image: url('backgrond.jpeg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

nav {
    display: flex;
    justify-content: space-evenly;
    background-color: aliceblue;
    padding: 15px;
    width: 38%;
    margin-left: auto;
    margin-right: 20px;
    margin-top: 20px;
}

nav a {
    color: #54335c;
    font-size: 16px;
    font-weight: bold;
}

h1 {
    color: paleturquoise;
    font-size: 90px;
    margin: 20px;
}

.contact-details {
    color: white;
    margin: 50px 80px;
}

.contact-details h2 {
    font-size: 28px;
    margin-top: 45px;
    margin-bottom: 20px;
}

.contact-details p {
    font-size: 16px;
    line-height: 22px;
}

footer {
    background-color: gray;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}
a{
    text-decoration: none;
}




```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
