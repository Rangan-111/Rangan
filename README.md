# Rangan
my tourism wesite
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Explore Murshidabad | The City of Nawabs</title>
  <style>
    /* Reset & Base Styles */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      line-height: 1.6;
      color: #333;
      background-color: #fdfdfd;
    }
    a {
      text-decoration: none;
      color: inherit;
    }

    /* Header & Navigation */
    header {
      position: sticky;
      top: 0;
      background: #1a252f;
      color: #fff;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 2rem;
      z-index: 1000;
      box-shadow: 0 2px 5px rgba(0,0,0,0.2);
    }
    .logo {
      font-size: 1.5rem;
      font-weight: bold;
      color: #e67e22;
    }
    nav a {
      margin-left: 1.5rem;
      color: #ecf0f1;
      font-size: 0.95rem;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #e67e22;
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.55)), 
                  url('https://images.unsplash.com/photo-1590050752117-238cb0fb12b1?auto=format&fit=crop&w=1400&q=80') center/cover no-repeat;
      color: #fff;
      text-align: center;
      padding: 6rem 1.5rem;
    }
    .hero h1 {
      font-size: 2.8rem;
      margin-bottom: 1rem;
      font-weight: 700;
    }
    .hero p {
      font-size: 1.2rem;
      max-width: 700px;
      margin: 0 auto 2rem;
    }
    .btn {
      display: inline-block;
      background: #e67e22;
      color: #fff;
      padding: 0.75rem 1.5rem;
      border-radius: 4px;
      font-weight: 600;
      transition: background 0.3s;
      border: none;
      cursor: pointer;
    }
    .btn:hover {
      background: #d35400;
    }

    /* Container & Section Styles */
    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 3.5rem 1.5rem;
    }
    .section-title {
      text-align: center;
      font-size: 2rem;
      color: #1a252f;
      margin-bottom: 2.5rem;
      position: relative;
    }
    .section-title::after {
      content: '';
      display: block;
      width: 60px;
      height: 3px;
      background: #e67e22;
      margin: 0.5rem auto 0;
    }

    /* Attractions Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.8rem;
    }
    .card {
      background: #fff;
      border: 1px solid #e1e8ed;
      border-radius: 6px;
      overflow: hidden;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
    }
    .card-body {
      padding: 1.25rem;
    }
    .card-title {
      font-size: 1.25rem;
      margin-bottom: 0.5rem;
      color: #2c3e50;
    }
    .card-text {
      font-size: 0.92rem;
      color: #555;
      line-height: 1.5;
    }

    /* Culture & Cuisine */
    .highlights-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }
    .highlight-item {
      background: #f8f9fa;
      padding: 1.5rem;
      border-left: 4px solid #e67e22;
      border-radius: 4px;
    }
    .highlight-item h3 {
      font-size: 1.15rem;
      margin-bottom: 0.5rem;
      color: #1a252f;
    }

    /* Travel Guide Section */
    .guide-box {
      background: #ecf0f1;
      border-radius: 6px;
      padding: 2rem;
    }
    .guide-box ul {
      list-style-type: square;
      padding-left: 1.5rem;
      margin-top: 0.5rem;
    }
    .guide-box li {
      margin-bottom: 0.5rem;
    }

    /* Footer */
    footer {
      background: #1a252f;
      color: #bdc3c7;
      text-align: center;
      padding: 1.5rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <header>
    <div class="logo">Murshidabad Heritage</div>
    <nav>
      <a href="#about">About</a>
      <a href="#attractions">Attractions</a>
      <a href="#culture">Cuisine & Crafts</a>
      <a href="#guide">Travel Guide</a>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h1>Discover Murshidabad</h1>
    <p>Step into the grandeur of Bengal's former Nawabi capital along the banks of the Bhagirathi River.</p>
    <a href="#attractions" class="btn">Explore Sights</a>
  </section>

  <!-- About Section -->
  <section id="about" class="container">
    <h2 class="section-title">About the Historic City</h2>
    <p style="text-align: center; max-width: 800px; margin: 0 auto; color: #555;">
      Named after Nawab Murshid Quli Khan, Murshidabad was the center of trade, culture, and politics in 18th-century Bengal. It holds historical monuments, ancient mosques, colonial palaces, and silk looms.
    </p>
  </section>

  <!-- Top Attractions -->
  <section id="attractions" class="container" style="background-color: #fdfdfd;">
    <h2 class="section-title">Must-Visit Monuments</h2>
    <div class="grid">
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Hazarduari Palace</h3>
          <p class="card-text">A 19th-century grand palace with 1,000 doors (900 real, 100 false) housing an extensive collection of historic weapons, paintings, and royal artifacts.</p>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Katra Mosque</h3>
          <p class="card-text">Constructed in 1723–1724, this large congregational mosque also holds the tomb of Nawab Murshid Quli Khan beneath its entrance stairway.</p>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Nizamat Imambara</h3>
          <p class="card-text">Located directly facing the Hazarduari Palace, it stands as one of India's largest and most imposing Imambaras.</p>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Kathgola Palace & Gardens</h3>
          <p class="card-text">An elegant mansion surrounded by formal gardens, classical statues, and an ornate white marble Jain temple.</p>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Motijheel</h3>
          <p class="card-text">A historic horseshoe-shaped lake and park linked with prominent historical figures like Ghaseti Begum and Robert Clive.</p>
        </div>
      </div>
      <div class="card">
        <div class="card-body">
          <h3 class="card-title">Wasif Manzil</h3>
          <p class="card-text">A palace built by Nawab Wasif Ali Mirza featuring stucco work, marble statues, and courtyards.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Culture & Cuisine Section -->
  <section id="culture" class="container">
    <h2 class="section-title">Local Specialties</h2>
    <div class="highlights-list">
      <div class="highlight-item">
        <h3>Murshidabadi Biryani</h3>
        <p>A distinctive regional variation of biryani, known for its subtle spice aroma and tender preparation.</p>
      </div>
      <div class="highlight-item">
        <h3>Chanabora Sweets</h3>
        <p>A classic fried cottage-cheese dessert with a dark exterior and soft, syrup-soaked core.</p>
      </div>
      <div class="highlight-item">
        <h3>Murshidabad Silk</h3>
        <p>Fine mulberry and Baluchari silk sarees hand-woven by regional master artisans.</p>
      </div>
    </div>
  </section>

  <!-- Travel Guide -->
  <section id="guide" class="container">
    <h2 class="section-title">Visitor Guide</h2>
    <div class="guide-box">
      <h3>Quick Travel Info</h3>
      <ul>
        <li><strong>Best Time to Visit:</strong> October to March (pleasant winter climate).</li>
        <li><strong>How to Reach:</strong> Well-connected by rail via Berhampore Court and Murshidabad railway stations from Kolkata (Howrah / Sealdah).</li>
        <li><strong>Local Transport:</strong> Totos (e-rickshaws), auto-rickshaws, and cycle rickshaws are readily available.</li>
      </ul>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 Murshidabad Tourism Guide. Designed for Travelers & Explorers.</p>
  </footer>

</body>
</html>
