Welcome to the Sk-store wiki!
<!-- SLK STORE THEME (Editable)
HOW TO CUSTOMIZE:
1) Change brand color in :root --brand
2) Replace images with your product photos
3) Edit prices & names in product cards
4) WhatsApp number is already set to 0782684941
You can reuse this file as a THEME for multiple pages.
-->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SLK Store | Shenaya Fashion</title>
  <meta name="description" content="SLK Store - Shenaya Fashion | Order via WhatsApp 0782684941" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --brand:#d4af37; /* Gold */
      --dark:#0b0b0b;
      --light:#ffffff;
      --muted:#aaaaaa;
      --bg:#000000;
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Poppins,system-ui,-apple-system,Segoe UI,Roboto; color:var(--dark); background:var(--bg)}
    a{text-decoration:none;color:inherit}
    header{background:linear-gradient(120deg,#000000,#1a1a1a); color:#fff}
    .wrap{max-width:1100px;margin:auto;padding:20px}
    .top{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand h1{margin:0;font-size:26px}
    .brand small{opacity:.9}
    .cta{display:flex;gap:10px;flex-wrap:wrap}
    .btn{border:none;border-radius:10px;padding:12px 16px;font-weight:600;cursor:pointer}
    .btn.light{background:#fff;color:#c2185b}
    .btn.dark{background:#1f1f1f;color:#fff}
    .hero{display:grid;grid-template-columns:1.2fr .8fr;gap:20px;align-items:center}
    .card{background:#fff;border-radius:16px;box-shadow:0 10px 25px rgba(0,0,0,.08)}
    .hero .card{padding:24px}
    .hero h2{margin:0 0 10px;font-size:34px}
    .hero p{color:#f7e7ef}
    .hero img{width:100%;border-radius:16px}
    @media(max-width:900px){.hero{grid-template-columns:1fr}}

    section{padding:30px 0}
    .section-title{display:flex;align-items:center;justify-content:space-between;gap:10px}
    .section-title h3{margin:0;font-size:24px}
    .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
    @media(max-width:900px){.grid{grid-template-columns:repeat(2,1fr)}}
    @media(max-width:520px){.grid{grid-template-columns:1fr}}

    .product{overflow:hidden}
    .product img{width:100%;height:220px;object-fit:cover}
    .p-body{padding:14px}
    .price{font-weight:700;color:var(--brand)}
    .muted{color:var(--muted);font-size:14px}
    .p-actions{display:flex;gap:10px;margin-top:10px}
    .wa{background:#25D366;color:#fff}

    footer{background:#111;color:#ddd}
    footer .wrap{display:grid;grid-template-columns:2fr 1fr 1fr;gap:20px}
    @media(max-width:900px){footer .wrap{grid-template-columns:1fr}}
    .badge{display:inline-block;background:#ffe3ef;color:#c2185b;padding:6px 10px;border-radius:999px;font-weight:600}
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="top">
        <div class="brand">
          <h1>SLK Store</h1>
          <small>Shenaya Fashion</small>
        </div>
        <div class="cta">
          <a class="btn light" href="https://wa.me/94782684941" target="_blank">WhatsApp Order</a>
          <a class="btn dark" href="#products">Shop Now</a>
        </div>
      </div>
      <div class="hero" style="margin-top:18px">
        <div class="card">
          <span class="badge">Sri Lanka</span>
          <h2>Elegant Ladies Wear</h2>
          <p>Quality fashion items. Islandwide delivery. Order easily via WhatsApp.</p>
          <div class="cta">
            <a class="btn dark" href="https://wa.me/94782684941" target="_blank">Chat on WhatsApp</a>
          </div>
        </div>
        <img src="https://images.unsplash.com/photo-1520975682030-1e0a28f74e6c?q=80&w=1200&auto=format&fit=crop" alt="Fashion" />
      </div>
    </div>
  </header>

  <main class="wrap">
    <section id="products">
      <div class="section-title">
        <h3>Featured Products</h3>
        <span class="muted">Tap to order via WhatsApp</span>
      </div>
      <div class="grid" style="margin-top:16px">
        <!-- Product 1 -->
        <div class="card product">
          <img src="https://images.unsplash.com/photo-1618354691373-d851c5c3a990?q=80&w=1200&auto=format&fit=crop" alt="Dress" />
          <div class="p-body">
            <h4>Floral Dress</h4>
            <div class="price">LKR 5,500</div>
            <div class="p-actions">
              <a class="btn wa" href="https://wa.me/94782684941?text=I%20want%20to%20order%20Floral%20Dress" target="_blank">Order</a>
            </div>
          </div>
        </div>
        <!-- Product 2 -->
        <div class="card product">
          <img src="https://images.unsplash.com/photo-1520975916090-3105956dac38?q=80&w=1200&auto=format&fit=crop" alt="Kurti" />
          <div class="p-body">
            <h4>Casual Kurti</h4>
            <div class="price">LKR 3,900</div>
            <div class="p-actions">
              <a class="btn wa" href="https://wa.me/94782684941?text=I%20want%20to%20order%20Casual%20Kurti" target="_blank">Order</a>
            </div>
          </div>
        </div>
        <!-- Product 3 -->
        <div class="card product">
          <img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?q=80&w=1200&auto=format&fit=crop" alt="Saree" />
          <div class="p-body">
            <h4>Party Saree</h4>
            <div class="price">LKR 12,500</div>
            <div class="p-actions">
              <a class="btn wa" href="https://wa.me/94782684941?text=I%20want%20to%20order%20Party%20Saree" target="_blank">Order</a>
            </div>
          </div>
        </div>
        <!-- Product 4 -->
        <div class="card product">
          <img src="https://images.unsplash.com/photo-1495121605193-b116b5b09a0c?q=80&w=1200&auto=format&fit=crop" alt="Blouse" />
          <div class="p-body">
            <h4>Designer Blouse</h4>
            <div class="price">LKR 2,800</div>
            <div class="p-actions">
              <a class="btn wa" href="https://wa.me/94782684941?text=I%20want%20to%20order%20Designer%20Blouse" target="_blank">Order</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">
      <div>
        <h4>SLK Store</h4>
        <p class="muted">Shenaya Fashion 鈥� Ladies wear. Orders via WhatsApp.</p>
      </div>
      <div>
        <h4>Contact</h4>
        <p>WhatsApp: <a href="https://wa.me/94782684941" target="_blank">078 268 4941</a></p>
      </div>
      <div>
        <h4>Website</h4>
        <p>shenayafashion.com</p>
      </div>
    </div>
  </footer>
</body>
</html>