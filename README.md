<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Handwork Store</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Welcome to Our Handwork Store</h1>
    </header>
    
    <section id="gallery">
        <h2>Our Products</h2>
        <div class="product">
            <img src="product1.jpg" alt="Product 1">
            <p>Product 1 Description</p>
        </div>
        <div class="product">
            <img src="product2.jpg" alt="Product 2">
            <p>Product 2 Description</p>
        </div>
        <!-- और प्रोडक्ट्स यहां जोड़ें -->
    </section>

    <section id="customization">
        <h2>Customize Your Order</h2>
        <form id="customization-form">
            <label for="product">Choose Product:</label>
            <select id="product" name="product">
                <option value="product1">Product 1</option>
                <option value="product2">Product 2</option>
                <!-- और ऑप्शन्स जोड़ें -->
            </select>
            
            <label for="custom-message">Custom Message:</label>
            <textarea id="custom-message" name="custom-message"></textarea>
            
            <button type="submit">Submit Order</button>
        </form>
    </section>

    <footer>
        <p>Contact us at: info@handworkstore.com</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
