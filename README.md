# saservice
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SA Services</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Poppins', sans-serif; }
    body {
      background: radial-gradient(circle at top, #0b2d36, #061f27);
      color: #ffffff;
      min-height: 100vh;
      overflow-x: hidden;
    }
    header {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 2rem;
      position: relative;
    }
    header img {
      width: 120px;
      margin-bottom: 1.5rem;
      animation: float 4s ease-in-out infinite;
    }
    header h1 {
      font-size: clamp(2.5rem, 6vw, 4.5rem);
      font-weight: 800;
      letter-spacing: 2px;
    }
    header p {
      margin-top: 1rem;
      font-size: 1.2rem;
      opacity: 0.85;
    }
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-12px); }
    }
    section {
      padding: 5rem 10%;
    }
    h2 {
      text-align: center;
      font-size: 2.5rem;
      margin-bottom: 2rem;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
    }
    .product {
      background: linear-gradient(160deg, #0b3440, #061f27);
      padding: 2.5rem;
      border-radius: 22px;
      text-align: center;
      transition: transform 0.4s, box-shadow 0.4s;
      position: relative;
      overflow: hidden;
    }
    .product .box {
      background: linear-gradient(160deg, #0ea5e9, #0369a1);
      border-radius: 18px;
      padding: 1.2rem;
      margin-bottom: 1.2rem;
      box-shadow: 0 20px 40px rgba(0,0,0,0.45);
    }
    .product .box img {
      width: 100%;
      border-radius: 12px;
    }

      background: linear-gradient(145deg, rgba(255,255,255,0.08), rgba(255,255,255,0.02));
      padding: 2.5rem;
      border-radius: 22px;
      text-align: center;
      transition: transform 0.4s, box-shadow 0.4s;
      position: relative;
      overflow: hidden;
    }
    .product::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(120deg, transparent, rgba(255,255,255,0.15), transparent);
      transform: translateX(-100%);
      transition: transform 0.6s;
    }
    .product:hover::before {
      transform: translateX(100%);
    }
    .product:hover {
      transform: translateY(-12px);
      box-shadow: 0 25px 50px rgba(0,0,0,0.45);
    }
    .product img { width: 64px; height: 64px; object-fit: contain; margin-bottom: 1rem; filter: drop-shadow(0 0 10px rgba(79,209,255,0.4)); }
    .product h3 {
      font-size: 1.6rem;
      margin-bottom: 1rem;
    }
    .price {
      font-size: 2rem;
      font-weight: 700;
      margin: 1rem 0;
      color: #4fd1ff;
    }
    .badge {
      display: inline-block;
      padding: 0.4rem 1rem;
      border-radius: 999px;
      background: #0ea5e9;
      font-size: 0.75rem;
      letter-spacing: 1px;
      margin-bottom: 1rem;
    }
    footer {
      text-align: center;
      padding: 2rem;
      font-size: 0.9rem;
      opacity: 0.6;
    }
    canvas {
      position: fixed;
      top: 0; left: 0;
      z-index: -1;
    }
  </style>
</head>
<body>
  <canvas id="stars"></canvas>

  <header>
    <div>
      <!-- Place your logo file in the same folder and name it: logo.png -->
      <img src="standard(6).gif" alt="SA Services Logo">
      <h1>SA SERVICES</h1>
      <p>Affordable, Reliable.</p>
    </div>
  </header>

  <section>
    <h2>Our Lifetime Products</h2>
    <div class="products">

      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Spotify Premium</h3><p>Ad-free music, premium features.</p><div class="price">€2.89</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Prime Video</h3><p>Unlimited movies & series.</p><div class="price">€3.90</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Netflix</h3><p>Premium streaming access.</p><div class="price">€2.23</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>NBA League Pass</h3><p>Live & on-demand games.</p><div class="price">€1.50</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>YouTube Premium</h3><p>No ads, background play.</p><div class="price">€2.78</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Disney+</h3><p>Movies & exclusive series.</p><div class="price">€2.40</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Duolingo Plus</h3><p>Learn without limits.</p><div class="price">€2.02</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Crunchyroll</h3><p>Anime without ads.</p><div class="price">€1.89</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Filmora</h3><p>Video editing unlocked.</p><div class="price">€1.78</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Canva Pro</h3><p>Design without limits.</p><div class="price">€2.50</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>CapCut Pro</h3><p>Advanced video tools.</p><div class="price">€2.67</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>DAZN</h3><p>Live sports streaming.</p><div class="price">€1.68</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>NordVPN</h3><p>Secure & private browsing.</p><div class="price">€3.23</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Roblox Old Account</h3><p>Aged & trusted account.</p><div class="price">€2.18</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>14x Discord Server Boost</h3><p>Instant server level upgrade.</p><div class="price">€4.75 – €7.00</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>ChatGPT+</h3><p>Premium AI access.</p><div class="price">€5.89</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Minecraft Full Access</h3><p>Complete game access.</p><div class="price">€11.00</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>VIP Member</h3><p>Exclusive member benefits.</p><div class="price">€3.00</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>GTA 5</h3><p>Full game access.</p><div class="price">€6.75</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Euro Truck Simulator</h3><p>Complete game access.</p><div class="price">€2.12</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Red Dead Redemption</h3><p>Premium game access.</p><div class="price">€8.25</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>FC 25</h3><p>Football game access.</p><div class="price">€2.45</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Rust</h3><p>Survival game access.</p><div class="price">€5.70</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">LIFETIME</span><h3>Ready or Not</h3><p>Tactical shooter access.</p><div class="price">€4.75</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SERVICE</span><h3>FiveM Ready</h3><p>FiveM ready account.</p><div class="price">€0.65</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SERVICE</span><h3>Instagram Followers</h3><p>Per 100 followers.</p><div class="price">€1.00 / 100</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SERVICE</span><h3>Online Discord Members</h3><p>Per 100 members.</p><div class="price">€1.00 / 100</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SERVICE</span><h3>TikTok Services</h3><p>Followers, likes & views.</p><div class="price">Price may vary</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SUPPLIER</span><h3>Nitro Supplier</h3><p>Wholesale access.</p><div class="price">€27.50</div></div>
      <div class="product"><div class="box"><img src="box-template.png" alt="SA Services Product"></div><span class="badge">SUPPLIER</span><h3>ChatGPT+ Supplier</h3><p>Bulk supplier access.</p><div class="price">€20.00</div></div>

    </div>
  </section>

  <section>
    <h2>Payment Methods</h2>
    <div class="products">
      <div class="product"><h3>Tikkie</h3><p>Instant payment (NL).</p></div>
      <div class="product"><h3>IBAN / Bank Transfer</h3><p>Secure SEPA payments.</p></div>
      <div class="product"><h3>Litecoin (LTC)</h3><p>Fast & anonymous crypto.</p></div>
    </div>
  </section>

  <footer>
    © 2025 SA Services • Affordable, Reliable.
  </footer>

  <script>
    const canvas = document.getElementById('stars');
    const ctx = canvas.getContext('2d');
    let w, h, stars;

    function resize() {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
      stars = Array.from({ length: 140 }, () => ({
        x: Math.random() * w,
        y: Math.random() * h,
        r: Math.random() * 1.5 + 0.5,
        v: Math.random() * 0.25 + 0.1
      }));
    }

    function draw() {
      ctx.clearRect(0, 0, w, h);
      ctx.fillStyle = 'white';
      stars.forEach(s => {
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
        s.y += s.v;
        if (s.y > h) s.y = 0;
      });
      requestAnimationFrame(draw);
    }

    window.addEventListener('resize', resize);
    resize();
    draw();
  </script>
</body>
</html>
