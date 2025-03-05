Welcome to the you-and-me-shop wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>open.T</title>
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #fafafa;
            color: #333;
        }

        /* Header Styles */
        #head {
            background-color: #f9f9f9;
            text-align: center;
            padding: 30px 0;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        #head img {
            width: 180px;
            height: auto;
            transition: transform 0.3s ease;
        }

        #head img:hover {
            transform: scale(1.1);
        }

        /* Navigation Styles */
        nav {
            text-align: center;
            background-color: #fff;
            padding: 15px 0;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
        }

        nav a {
            margin: 0 20px;
            text-decoration: none;
            color: #333;
            font-size: 18px;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        nav a:hover {
            color: #4CAF50;
        }

        /* Search Bar Styles */
        .search-form {
            text-align: center;
            padding: 20px 0;
        }

        .search-form input {
            padding: 12px 20px;
            width: 80%;
            max-width: 400px;
            border-radius: 5px;
            border: 2px solid #ddd;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        .search-form input:focus {
            border-color: #4CAF50;
            outline: none;
        }

        /* Button Styles */
        .buttons button {
            padding: 12px 25px;
            font-size: 16px;
            margin: 10px 5px;
            border-radius: 50px;
            border: none;
            background-color: #4CAF50;
            color: white;
            cursor: pointer;
            transition: background-color 0.3s ease, transform 0.3s ease;
        }

        .buttons button:hover {
            background-color: #45a049;
            transform: scale(1.05);
        }

        /* Product Grid */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            padding: 30px;
            margin: 0;
        }

        .product {
            background-color: white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
            text-align: center;
            transition: transform 0.3s ease;
        }

        .product:hover {
            transform: translateY(-10px);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
        }

        .product img {
            max-width: 100%;
            height: auto;
            border-radius: 8px;
            transition: transform 0.3s ease;
        }

        .product img:hover {
            transform: scale(1.05);
        }

        .product h4 {
            font-size: 22px;
            margin: 15px 0;
            color: #333;
        }

        .product p {
            font-size: 16px;
            color: #777;
            margin-bottom: 20px;
        }

        .product button {
            background-color: #4CAF50;
            color: white;
            border: none;
            padding: 12px 30px;
            cursor: pointer;
            border-radius: 30px;
            transition: all 0.3s ease;
        }

        .product button:hover {
            background-color: #45a049;
            transform: scale(1.05);
        }

        /* Cart */
        .cart {
            position: fixed;
            top: 20px;
            right: 20px;
            background-color: #4CAF50;
            color: white;
            padding: 15px;
            border-radius: 50%;
            font-size: 28px;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .cart:hover {
            background-color: #45a049;
        }

        /* Cart Details */
        .cart-details {
            position: fixed;
            top: 0;
            right: 0;
            width: 350px;
            height: 100%;
            background-color: #fff;
            box-shadow: -2px 0 5px rgba(0, 0, 0, 0.1);
            transform: translateX(100%);
            transition: transform 0.3s ease;
            padding: 20px;
        }

        .cart-details.open {
            transform: translateX(0);
        }

        .cart-items {
            max-height: 70%;
            overflow-y: auto;
            margin-bottom: 20px;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            margin: 10px 0;
            font-size: 16px;
        }

        .cart-item button {
            background-color: red;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 14px;
            padding: 5px 10px;
            border-radius: 5px;
        }

        .cart-total {
            font-size: 18px;
            text-align: center;
            margin-bottom: 20px;
            color: #333;
        }

        .clear-cart, .hide-cart, .checkout-button {
            background-color: #e74c3c;
            color: white;
            border: none;
            padding: 12px 25px;
            cursor: pointer;
            font-size: 16px;
            border-radius: 30px;
            width: 100%;
            margin-top: 10px;
            transition: background-color 0.3s ease;
        }

        .clear-cart:hover, .hide-cart:hover, .checkout-button:hover {
            background-color: #c0392b;
        }

        /* Billing Form */
        .billing-form {
    display: none;
    max-width: 500px; /* Reduced from 600px to make it smaller */
    width: 100%;
    margin: 0 auto;
    padding: 25px;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);


        }

        .billing-form input, .billing-form select {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            font-size: 16px;
            border-radius: 5px;
            border: 2px solid #ddd;
        }

        .billing-form label {
            font-size: 18px;
            margin-bottom: 5px;
            color: #333;
            display: block;
        }

        .payment-method {
            display: flex;
            justify-content: space-between;
            margin-top: 15px;
        }

        .payment-method input[type="radio"] {
            margin-right: 10px;
        }

        .payment-method label {
            font-size: 16px;
        }

    </style>
</head>
<body>
    <header id="head">
        <img src="shop-logo-.png" alt="Shop Logo">
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="https://wa.me/+27729323045">Contacts</a>
        <a href="https://www.facebook.com/me/">Info</a>
        <a href="mailto:thabomaditsi7@gmail.com">E-mail</a>
    </nav>

    <div class="search-form">
        <form>
            <input type="text" placeholder="Search for products...">
        </form>
    </div>
    <a href="sign.html">
    <div class="buttons">
        <button>Sign in</button>
        <button>Register</button>
    </div>
    </a>
    <h2 style="text-align: center;">Shop All</h2>

    <!-- Product Grid -->
    <div class="product-grid">
        <div class="product">
            <img src="hp1.jpg" alt="Product Image">
            <h4>HP 250 G9</h4>
            <p>(Celeron N4500 | 8GB Ram | 256GB SSD)
                Touchscreen · Windows OS</p>
            <p>Price: R5 696.00</p>
            <button onclick="addToCart('HP 250 G9', 5696.00)">ADD TO CART</button>
        </div>
        <div class="product">
            <img src="hp2.jpg" alt="Product Image">
            <h4>HP 15s</h4>
            <p>Intel Core i3 1215U 8GB RAM 256GB SSD Storage Laptop
                Windows OS · 1920 x 1080</p>
            <p>Price: R9 999.00</p>
            <button onclick="addToCart('HP 15s', 9999.00)">ADD TO CART</button>
        </div>
        <div class="product">
            <img src="hp3.jpg" alt="Product Image">
            <h4>Lenovo Ideapad 1</h4>
            <p>Lenovo Ideapad 1 15Amn7 Amd Ryzen 3 8Gb 256Gb Ssd 15.6" Notebook - Grey
                Touchscreen · Windows OS</p>
            <p>Price: R9 299.00</p>
            <button onclick="addToCart('Lenovo Ideapad', 9299)">ADD TO CART</button>
        </div>
    </div>

    <!-- Cart Icon -->
    <div class="cart" onclick="toggleCart()">🛒</div>

    <!-- Cart Details -->
    <div class="cart-details" id="cartDetails">
        <h3>Cart Items</h3>
        <div class="cart-items" id="cartItems"></div>
        <div class="cart-total" id="cartTotal"></div>
        <button class="clear-cart" onclick="clearCart()">Clear Cart</button>
        <button class="hide-cart" onclick="toggleCart()">Hide Cart</button>
        <a href="kamo.html"><button class="checkout-button" onclick="showBillingForm()">Checkout</button></a>
    </div>
    <script>
        let cart = [];
        const cartItems = document.getElementById('cartItems');
        const cartTotal = document.getElementById('cartTotal');
        const cartDetails = document.getElementById('cartDetails');
        const billingForm = document.getElementById('billingForm');

        // Function to add item to cart
        function addToCart(name, price) {
            cart.push({ name, price });
            updateCart();
        }

        // Function to update cart
        function updateCart() {
    cartItems.innerHTML = '';
    let total = 0;
    cart.forEach((item, index) => {
        const itemDiv = document.createElement('div');
        itemDiv.classList.add('cart-item');
        itemDiv.innerHTML = `${item.name} - R${item.price.toFixed(2)} <button onclick="removeFromCart(${index})">Remove</button>`;
        cartItems.appendChild(itemDiv);
        total += item.price;
    });

    cartTotal.innerHTML = `Total: R${total.toFixed(2)}`;
    localStorage.setItem('cart', JSON.stringify(cart));
}


        // Function to remove item from cart
        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCart();
        }

        // Function to clear cart
        function clearCart() {
            cart = [];
            updateCart();
        }

        // Function to toggle cart visibility
        function toggleCart() {
            cartDetails.classList.toggle('open');
        }

        // Show billing form
        function showBillingForm() {
            if (cart.length === 0) {
                alert("Your cart is empty. Please add items before proceeding.");
                return;
            }

            // Hide cart details and show the billing form
            cartDetails.classList.remove('open');
            billingForm.style.display = 'block';
        }

        // Process checkout form submission
        function processCheckout(event) {
            event.preventDefault();

            const name = document.getElementById('name').value;
            const address = document.getElementById('address').value;
            const cardNumber = document.getElementById('cardNumber').value;
            const expiryDate = document.getElementById('expiryDate').value;
            const cvv = document.getElementById('cvv').value;
            const paymentMethod = document.querySelector('input[name="paymentMethod"]:checked').value;

            if (!name || !address || !cardNumber || !expiryDate || !cvv) {
                alert("Please fill in all fields.");
                return;
            }

            let paymentMessage = `Your payment has been processed successfully via ${paymentMethod === 'card' ? 'Credit/Debit Card' : 'EFT'}.`;

            alert(paymentMessage);
            clearCart(); // Clear the cart after checkout
            billingForm.style.display = 'none'; // Hide the billing form
        }

        // Initial cart update
        updateCart();
    </script>
</body>
</html>