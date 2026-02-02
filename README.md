<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sweet House | Srikanthreddy Sweets</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: #fff8f2;
      color: #333;
    }

    header {
      background: linear-gradient(90deg, #ff7a18, #ffb347);
      color: white;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-size: 32px;
    }

    header p {
      margin-top: 5px;
      font-size: 16px;
    }

    .container {
      padding: 30px 15px;
      max-width: 1100px;
      margin: auto;
    }

    .section-title {
      text-align: center;
      font-size: 26px;
      margin-bottom: 25px;
      color: #ff7a18;
    }

    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 15px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      padding: 20px;
      text-align: center;
      transition: transform 0.3s;
    }

    .card:hover {
      transform: translateY(-6px);
    }

    .card img {
      width: 100%;
      height: 160px;
      object-fit: cover;
      border-radius: 12px;
    }

    .card h3 {
      margin: 12px 0 6px;
    }

    .card p {
      font-size: 14px;
      color: #666;
    }

    .whatsapp {
      display: block;
      margin: 30px auto 0;
      width: fit-content;
      background: #25D366;
      color: white;
      padding: 12px 22px;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
    }

    footer {
      background: #222;
      color: #aaa;
      text-align: center;
      padding: 15px;
      margin-top: 40px;
      font-size: 14px;
    }
  </style>
</head>

<body>

<header>
  <h1>Sweet House</h1>
  <p>Srikanthreddy Sweets – Pure Taste, Pure Happiness</p>
</header>

<div class="container">
  <h2 class="section-title">Our Products</h2>

  <div class="products">
    <div class="card">
      <img src="https://images.unsplash.com/photo-1600628422019-6c1e9b5b3d7c" alt="Laddu">
      <h3>Laddu</h3>
      <p>Fresh, soft and traditional taste</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1621961458348-f013d219b50c" alt="Kaju Katli">
      <h3>Kaju Katli</h3>
      <p>Premium cashews, rich flavor</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1631898039994-9a9c0f7f16dc" alt="Mysore Pak">
      <h3>Mysore Pak</h3>
      <p>Authentic ghee-loaded delight</p>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1614707267537-7f37cc1e88c6" alt="Dry Fruit Sweets">
      <h3>Dry Fruit Sweets</h3>
      <p>Healthy & delicious combinations</p>
    </div>
  </div>

  <a class="whatsapp"
     href="https://wa.me/919908135789"
     target="_blank">
     Order on WhatsApp
  </a>
</div>

<footer>
  © 2026 Sweet House – Srikanthreddy Sweets
</footer>

</body>
</html>
