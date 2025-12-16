# cuddly-eureka
luxoria-auto.sh
luxoria-frontend-demo/
├── pages/
│   ├── index.html
│   ├── product.html
│   ├── cart.html
│   ├── checkout.html
│   ├── seller-dashboard.html
│   ├── admin-dashboard.html
│   └── profile.html
├── js/
│   ├── main.js
│   ├── auth.js
│   ├── cart.js
│   └── socket.js
├── css/
│   └── style.css
└── assets/
    └── images/<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>LUXORIA Marketplace</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Welcome to LUXORIA Marketplace</h1>

<!-- Login Simulation -->
<div id="login-section">
  <h2>Login</h2>
  <input type="text" id="email" placeholder="Email">
  <input type="password" id="password" placeholder="Password">
  <button onclick="login()">Login</button>
</div>

<!-- Products -->
<div id="products"></div>

<script src="../js/main.js"></script>
<script src="../js/auth.js"></script>
<script src="../js/cart.js"></script>
<script src="../js/socket.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Product Detail</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Product Detail Page</h1>
<div id="product-detail">
  <p>Smart Watch X - €899</p>
  <button onclick="addToCart('P001','Smart Watch X',899)">Add to Cart</button>
</div>
<a href="index.html">Back to Home</a>
<script src="../js/cart.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Cart</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Your Cart</h1>
<div id="cart-items"></div>
<button onclick="checkout()">Checkout</button>
<a href="index.html">Back to Home</a>
<script src="../js/cart.js"></script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Checkout</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Checkout Simulation</h1>
<p>Thank you for your order! ✅</p>
<a href="index.html">Back to Home</a>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Seller Dashboard</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Seller Dashboard</h1>
<p>Manage your products here.</p>
<a href="index.html">Back to Home</a>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Admin Dashboard</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>Admin Dashboard</h1>
<p>Manage users, products, orders.</p>
<a href="index.html">Back to Home</a>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>User Profile</title>
<link rel="stylesheet" href="../css/style.css">
</head>
<body>
<h1>User Profile</h1>
<p>Name: John Doe</p>
<p>Email: johndoe@example.com</p>
<a href="index.html">Back to Home</a>
</body>
</html>document.addEventListener('DOMContentLoaded', () => {
  const products = [
    { id: 'P001', name: 'Smart Watch X', price: 899 },
    { id: 'P002', name: 'Wireless Earbuds', price: 299 },
    { id: 'P003', name: 'Laptop Pro', price: 1499 }
  ];

  let html = '<h2>Products</h2><ul>';
  products.forEach(p => {
    html += `<li>${p.name} - €${p.price} <button onclick="addToCart('${p.id}','${p.name}',${p.price})">Add to Cart</button></li>`;
  });
  html += '</ul>';
  document.getElementById('products').innerHTML = html;
});function login() {
  const email = document.getElementById('email').value;
  const password = document.getElementById('password').value;

  if(email === "admin@luxoria.com" && password === "superadmin123"){
    alert("Admin Login Successful ✅");
  } else if(email && password){
    alert("User Login Successful ✅");
  } else {
    alert("Invalid credentials ❌");
  }
}let cart = [];

function addToCart(id, name, price){
  cart.push({id, name, price});
  alert(`${name} added to cart 🛒`);
}

function checkout(){
  if(cart.length>0){
    window.location.href='checkout.html';
  } else {
    alert('Cart is empty ❌');
  }
}// Dummy notifications simulation
setInterval(() => {
  console.log("📢 Order status update simulation...");
}, 5000);body { font-family: Arial, sans-serif; padding: 20px; background: #f5f5f5; }
h1, h2 { color: #2c3e50; }
#products { margin-top: 20px; }
input { padding: 5px; margin: 5px 0; }
button { padding: 5px 10px; cursor: pointer; margin-left: 5px; }
a { display: block; margin-top: 10px; color: #2980b9; text-decoration: none; }
