<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dayal Gift and Stationery | Internet, Online Form Center & Stationery</title>
  <style>
    :root {
      --primary: #2b2d42;
      --accent: #d90429;
      --bg: #f8f9fa;
      --text: #333333;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; }
    header { background: var(--primary); color: #fff; padding: 1rem 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; }
    nav a { color: #fff; text-decoration: none; margin-left: 1.5rem; font-size: 0.95rem; }
    nav a:hover { text-decoration: underline; }
    .hero { text-align: center; padding: 4rem 5%; background: #edf2f4; }
    .hero h1 { font-size: 2.2rem; margin-bottom: 0.5rem; color: var(--primary); }
    .hero p { max-width: 620px; margin: 0 auto 0.5rem; color: #4a4e69; }
    .btn { display: inline-block; background: var(--accent); color: #fff; padding: 0.75rem 1.5rem; border-radius: 5px; text-decoration: none; margin-top: 1rem; border: none; cursor: pointer; font-size: 1rem; }
    .btn:hover { opacity: 0.92; }
    section { padding: 3rem 5%; max-width: 1000px; margin: auto; }
    h2 { margin-bottom: 1.5rem; color: var(--primary); border-bottom: 2px solid var(--accent); display: inline-block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1.5rem; }
    .card { background: #fff; padding: 1.5rem; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
    .card h3 { color: var(--primary); margin-bottom: 0.5rem; }
    .card p { margin-bottom: 0.5rem; }
    form { display: flex; flex-direction: column; gap: 1rem; max-width: 500px; }
    input, textarea { padding: 0.75rem; border: 1px solid #ccc; border-radius: 5px; font-size: 1rem; }
    footer { text-align: center; padding: 1.5rem; background: var(--primary); color: #fff; margin-top: 2rem; }
    @media (max-width: 600px) {
      header { flex-direction: column; gap: 0.5rem; }
      nav a { margin: 0 0.75rem; }
    }
  </style>
</head>
<body>

  <header>
    <div class="brand"><strong>Dayal Gift and Stationery</strong></div>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h1>Welcome to Dayal Gift and Stationery</h1>
    <p>Fast internet, printing, quality stationery, gifts, and trusted online exam & government form assistance.</p>
    <a href="#contact" class="btn">Get in Touch</a>
  </div>

  <section id="about">
    <h2>About Us</h2>
    <p>Dayal Gift and Stationery is a trusted local service center and stationery store run by my grandfather. We help students and residents with high-speed browsing, exam form submissions, PAN/Aadhaar services, quality printing, and everyday stationery & gift items under one roof.</p>
  </section>

  <section id="services">
    <h2>Our Offerings</h2>
    <div class="grid">
      <div class="card">
        <h3>Print, Scan & Lamination</h3>
        <p>High-speed B&W and color printing, document scanning, and ID lamination.</p>
        <p><strong>₹2 / page</strong></p>
      </div>
      <div class="card">
        <h3>Online Exam & Job Forms</h3>
        <p>Error-free form filling and photo resizing for SSC, Railway, Banking, and college admissions.</p>
        <p><strong>₹50 – ₹100</strong></p>
      </div>
      <div class="card">
        <h3>PAN, Aadhaar & Ticket Booking</h3>
        <p>Assistance with PAN card, Aadhaar updates, certificates, and train tickets.</p>
        <p><strong>₹30 onwards</strong></p>
      </div>
      <div class="card">
        <h3>Stationery & Gift Items</h3>
        <p>Notebooks, pens, exam boards, office supplies, and thoughtful gifts for all occasions.</p>
        <p><strong>₹10 onwards</strong></p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact & Hours</h2>
    <p><strong>Address:</strong> Main Market Road, Near Bus Stand, [Aapka Area]</p>
    <p><strong>Hours:</strong> Mon–Sat, 9:00 AM – 8:00 PM</p>
    <br />
    <form id="inquiryForm">
      <input type="text" id="name" placeholder="Your Name" required />
      <input type="tel" id="phone" placeholder="Phone Number" required />
      <textarea id="message" rows="4" placeholder="How can we help you?" required></textarea>
      <button type="submit" class="btn">Send Inquiry</button>
    </form>
    <p id="formStatus" style="margin-top: 1rem; color: green; font-weight: bold;"></p>
  </section>

  <footer>
    <p>&copy; 2026 Dayal Gift and Stationery. All rights reserved.</p>
  </footer>

  <script>
    document.getElementById('inquiryForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('name').value;
      document.getElementById('formStatus').textContent = `Thank you, ${name}! Your inquiry has been received.`;
      this.reset();
    });
  </script>

</body>
</html>
