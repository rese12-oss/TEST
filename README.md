<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Highveld Motors</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700&amp;family=Work+Sans:wght@400;500;600&amp;display=swap" rel="stylesheet">
<style>
  :root{
    --bg-dark:#14171C;
    --bg-dark-alt:#1F242B;
    --bg-light:#F7F5F1;
    --bg-card:#FFFFFF;
    --text-dark:#14171C;
    --text-light:#F7F5F1;
    --text-muted:#6B7280;
    --accent:#FFB400;
    --accent-red:#C1121F;
    --border:#E4E1DA;
    --radius:10px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  @media (prefers-reduced-motion: reduce){ html{scroll-behavior:auto;} *{transition:none !important; animation:none !important;} }
  body{
    margin:0; font-family:'Work Sans',sans-serif; color:var(--text-dark); background:var(--bg-light);
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,h4{ font-family:'Barlow Condensed',sans-serif; font-weight:700; letter-spacing:0.2px; margin:0; }
  p{ line-height:1.55; color:var(--text-muted); margin:0; }
  a{ color:inherit; }
  button{ font-family:inherit; cursor:pointer; }
  .wrap{ max-width:1180px; margin:0 auto; padding:0 24px; }

  /* NAV */
  #topnav{ position:sticky; top:0; z-index:40; background:var(--bg-dark); border-bottom:3px solid var(--accent); }
  #topnav .wrap{ display:flex; align-items:center; justify-content:space-between; height:64px; }
  .logo{ color:var(--text-light); font-family:'Barlow Condensed',sans-serif; font-size:24px; font-weight:700; display:flex; align-items:center; gap:8px; white-space:nowrap; }
  .logo span{ color:var(--accent); }
  .navlinks{ display:flex; gap:4px; flex-wrap:wrap; }
  .navlinks button{ background:none; border:none; color:var(--text-light); font-size:15px; padding:10px 14px; border-radius:6px; }
  .navlinks button:hover{ background:rgba(255,255,255,0.08); }
  .navlinks button.staff{ border:1px solid rgba(255,255,255,0.3); }
  .navlinks button.staff:hover{ border-color:var(--accent); color:var(--accent); }

  /* HERO */
  #promo-banner{ display:none; background:var(--accent); color:var(--bg-dark); text-align:center; padding:10px 16px; font-weight:600; }
  #promo-banner .sub{ font-weight:400; opacity:0.85; }
  .hero{ background:linear-gradient(180deg,var(--bg-dark) 0%, var(--bg-dark-alt) 100%); color:var(--text-light); padding:64px 0 56px; }
  .hero .wrap{ display:grid; grid-template-columns:1.2fr 1fr; gap:40px; align-items:center; }
  @media (max-width:820px){ .hero .wrap{ grid-template-columns:1fr; } }
  .hero h1{ font-size:clamp(34px,5vw,54px); line-height:1.05; }
  .hero p.lead{ color:#C7CBD1; margin-top:14px; font-size:17px; max-width:46ch; }
  .cta-row{ display:flex; gap:12px; margin-top:26px; flex-wrap:wrap; }
  .btn{ display:inline-block; padding:13px 22px; border-radius:6px; font-weight:600; font-size:15px; border:2px solid transparent; }
  .btn-primary{ background:var(--accent); color:var(--bg-dark); }
  .btn-primary:hover{ background:#e6a300; }
  .btn-outline{ background:transparent; color:var(--text-light); border-color:rgba(255,255,255,0.4); }
  .btn-outline:hover{ border-color:var(--text-light); }
  .stats{ display:flex; gap:28px; margin-top:34px; flex-wrap:wrap; }
  .stat b{ display:block; font-family:'Barlow Condensed',sans-serif; font-size:28px; color:var(--accent); }
  .stat span{ color:#AEB3BA; font-size:13px; }
  .hero-art{ display:flex; justify-content:center; }
  .hero-art svg{ width:100%; max-width:380px; }

  /* SECTIONS */
  section{ padding:60px 0; }
  .section-head{ margin-bottom:30px; max-width:60ch; }
  .section-head h2{ font-size:32px; }
  .section-head p{ margin-top:8px; }
  .alt{ background:var(--bg-card); border-top:1px solid var(--border); border-bottom:1px solid var(--border); }

  /* INVENTORY */
  .filters{ display:flex; gap:8px; flex-wrap:wrap; margin-bottom:24px; }
  .filters button{ background:var(--bg-card); border:1px solid var(--border); padding:8px 14px; border-radius:20px; font-size:14px; }
  .filters button.active{ background:var(--bg-dark); color:var(--text-light); border-color:var(--bg-dark); }
  .grid-cars{ display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:20px; }
  .car-card{ background:var(--bg-card); border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; display:flex; flex-direction:column; }
  .car-card .art{ background:var(--bg-light); padding:18px 18px 6px; }
  .car-body{ padding:16px 18px 20px; display:flex; flex-direction:column; gap:8px; flex:1; }
  .car-body h3{ font-size:22px; }
  .car-meta{ display:flex; gap:10px; flex-wrap:wrap; font-size:13px; color:var(--text-muted); }
  .car-meta span{ background:var(--bg-light); padding:3px 8px; border-radius:4px; }
  .car-price{ font-family:'Barlow Condensed',sans-serif; font-size:24px; color:var(--accent-red); margin-top:4px; }
  .car-actions{ display:flex; gap:8px; margin-top:auto; padding-top:10px; }
  .car-actions button{ flex:1; padding:9px 10px; border-radius:6px; font-size:13.5px; font-weight:600; border:1px solid var(--bg-dark); }
  .car-actions .enquire{ background:transparent; color:var(--bg-dark); }
  .car-actions .book{ background:var(--bg-dark); color:var(--text-light); }

  /* FORMS */
  .form-card{ background:var(--bg-card); border:1px solid var(--border); border-radius:var(--radius); padding:28px; max-width:560px; }
  .field{ margin-bottom:16px; }
  .field label{ display:block; font-size:13.5px; font-weight:600; margin-bottom:6px; }
  .field input, .field select, .field textarea{
    width:100%; padding:10px 12px; border:1px solid var(--border); border-radius:6px; font-family:inherit; font-size:14.5px; background:#fff;
  }
  .field input:focus, .field select:focus, .field textarea:focus{ outline:2px solid var(--accent); outline-offset:1px; border-color:var(--accent); }
  .field-row{ display:flex; gap:12px; }
  .field-row .field{ flex:1; }
  .form-msg{ margin-top:14px; padding:12px 14px; border-radius:6px; font-size:14px; display:none; }
  .form-msg.ok{ background:#E9F7EF; color:#1E7A3D; display:block; }
  .form-msg.err{ background:#FCEBEA; color:var(--accent-red); display:block; }

  /* TWO COL for appointment+contact */
  .two-col{ display:grid; grid-template-columns:1fr 1fr; gap:32px; }
  @media (max-width:820px){ .two-col{ grid-template-columns:1fr; } }

  /* CHAT WIDGET */
  #chat-toggle{ position:fixed; bottom:22px; right:22px; z-index:60; background:var(--accent); color:var(--bg-dark); border:none; border-radius:30px; padding:14px 20px; font-weight:700; font-size:15px; box-shadow:0 6px 18px rgba(0,0,0,0.25); display:flex; align-items:center; gap:8px; }
  #chat-panel{ position:fixed; bottom:90px; right:22px; width:340px; max-width:calc(100vw - 32px); height:440px; max-height:calc(100vh - 140px); background:#fff; border-radius:14px; box-shadow:0 12px 40px rgba(0,0,0,0.3); z-index:60; display:none; flex-direction:column; overflow:hidden; border:1px solid var(--border); }
  #chat-panel.open{ display:flex; }
  #chat-head{ background:var(--bg-dark); color:var(--text-light); padding:14px 16px; font-family:'Barlow Condensed',sans-serif; font-size:18px; display:flex; justify-content:space-between; align-items:center; }
  #chat-head button{ background:none; border:none; color:#AEB3BA; font-size:20px; line-height:1; }
  #chat-body{ flex:1; overflow-y:auto; padding:14px; display:flex; flex-direction:column; gap:10px; background:var(--bg-light); }
  .msg{ max-width:85%; padding:9px 12px; border-radius:12px; font-size:14px; line-height:1.4; }
  .msg.bot{ background:#fff; border:1px solid var(--border); align-self:flex-start; border-bottom-left-radius:2px; }
  .msg.user{ background:var(--bg-dark); color:var(--text-light); align-self:flex-end; border-bottom-right-radius:2px; }
  .msg.typing{ color:var(--text-muted); font-style:italic; }
  #chat-input-row{ display:flex; border-top:1px solid var(--border); }
  #chat-input-row input{ flex:1; border:none; padding:12px 14px; font-size:14px; font-family:inherit; }
  #chat-input-row input:focus{ outline:none; }
  #chat-input-row button{ background:var(--accent); border:none; padding:0 18px; font-weight:700; }

  /* FOOTER */
  footer{ background:var(--bg-dark); color:#AEB3BA; padding:36px 0; font-size:14px; }
  footer .wrap{ display:flex; justify-content:space-between; flex-wrap:wrap; gap:12px; }
  footer .logo{ margin-bottom:6px; }

  /* ADMIN */
  #admin-view{ display:none; min-height:100vh; background:var(--bg-light); }
  #admin-login{ max-width:380px; margin:80px auto; background:#fff; border:1px solid var(--border); border-radius:var(--radius); padding:30px; }
  .admin-tabs{ display:flex; gap:6px; border-bottom:2px solid var(--border); margin-bottom:24px; flex-wrap:wrap; }
  .admin-tabs button{ background:none; border:none; padding:12px 16px; font-weight:600; font-size:14.5px; color:var(--text-muted); border-bottom:2px solid transparent; margin-bottom:-2px; }
  .admin-tabs button.active{ color:var(--bg-dark); border-color:var(--accent); }
  table{ width:100%; border-collapse:collapse; background:#fff; border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; }
  th,td{ text-align:left; padding:10px 12px; border-bottom:1px solid var(--border); font-size:13.5px; vertical-align:top; }
  th{ background:var(--bg-dark); color:var(--text-light); font-weight:600; }
  tr:last-child td{ border-bottom:none; }
  .pill{ padding:3px 9px; border-radius:20px; font-size:12px; font-weight:600; display:inline-block; }
  .pill.pending{ background:#FFF3D6; color:#8A6300; }
  .pill.resolved,.pill.confirmed,.pill.paid{ background:#E9F7EF; color:#1E7A3D; }
  .pill.cancelled{ background:#FCEBEA; color:var(--accent-red); }
  .small-btn{ padding:5px 9px; font-size:12.5px; border-radius:5px; border:1px solid var(--border); background:#fff; margin-right:4px; }
  .admin-panel{ display:none; }
  .admin-panel.active{ display:block; }
  .empty-state{ padding:36px; text-align:center; color:var(--text-muted); background:#fff; border:1px dashed var(--border); border-radius:var(--radius); }
  .invoice-form-grid{ display:grid; grid-template-columns:2fr 1fr 1fr auto; gap:8px; margin-bottom:8px; align-items:end; }
  #toast{ position:fixed; top:16px; left:50%; transform:translateX(-50%); background:var(--bg-dark); color:#fff; padding:12px 20px; border-radius:8px; z-index:100; display:none; font-size:14px; }

  /* PRINT */
  @media print{
    body.printing-invoice > *:not(#print-area){ display:none !important; }
    #print-area{ display:block !important; position:static; }
  }
  #print-area{ display:none; }
  .inv-doc{ max-width:640px; margin:0 auto; padding:20px; }
  .inv-doc h2{ font-size:26px; }
  .inv-doc table{ margin-top:16px; }
  .inv-total-row td{ font-weight:700; font-size:15px; }
</style>
</head>
<body>

<!-- ============ SITE VIEW ============ -->
<div id="site-view">
  <nav id="topnav">
    <div class="wrap">
      <div class="logo">HIGHVELD<span>MOTORS</span></div>
      <div class="navlinks">
        <button onclick="scrollToId('inventory')">Inventory</button>
        <button onclick="scrollToId('appointment')">Book a Visit</button>
        <button onclick="scrollToId('contact')">Contact</button>
        <button class="staff" onclick="openAdmin()">Staff Portal</button>
      </div>
    </div>
  </nav>

  <div id="promo-banner" style="display: none;">
    <span id="promo-headline"></span> — <span class="sub" id="promo-sub"></span>
  </div>

  <header class="hero">
    <div class="wrap">
      <div>
        <h1>Find your next car, without the runaround.</h1>
        <p class="lead">Quality new and pre-owned vehicles across Gauteng. Browse stock, book a test drive, or get a trade-in valuation — all online, all straightforward.</p>
        <div class="cta-row">
          <a class="btn btn-primary" href="#inventory" onclick="scrollToId('inventory');return false;">Browse Inventory</a>
          <a class="btn btn-outline" href="#appointment" onclick="scrollToId('appointment');return false;">Book a Test Drive</a>
        </div>
        <div class="stats">
          <div class="stat"><b>500+</b><span>Vehicles sold</span></div>
          <div class="stat"><b>12</b><span>Years trading</span></div>
          <div class="stat"><b>4.8/5</b><span>Customer rating</span></div>
        </div>
      </div>
      <div class="hero-art">
        <svg viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
          <ellipse cx="110" cy="98" rx="95" ry="8" fill="#000" opacity="0.25"></ellipse>
          <path d="M15,78 L28,48 Q38,32 62,32 L82,16 Q98,8 122,8 L148,16 Q162,26 172,32 L198,38 Q210,44 210,60 L210,78 Z" fill="#FFB400" stroke="#14171C" stroke-width="3"></path>
          <rect x="88" y="18" width="60" height="22" rx="4" fill="#BFE3F2" opacity="0.9"></rect>
          <circle cx="58" cy="80" r="16" fill="#14171C"></circle><circle cx="58" cy="80" r="7" fill="#F7F5F1"></circle>
          <circle cx="168" cy="80" r="16" fill="#14171C"></circle><circle cx="168" cy="80" r="7" fill="#F7F5F1"></circle>
        </svg>
      </div>
    </div>
  </header>

  <section id="inventory">
    <div class="wrap">
      <div class="section-head">
        <h2>Current stock</h2>
        <p>Every vehicle below is available now. Tap a car to enquire or lock in a test drive.</p>
      </div>
      <div class="filters" id="filters"><button class="active" onclick="setFilter('All')">All</button><button class="" onclick="setFilter('Hatchback')">Hatchback</button><button class="" onclick="setFilter('Bakkie')">Bakkie</button><button class="" onclick="setFilter('Sedan')">Sedan</button></div>
      <div class="grid-cars" id="car-grid">
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#D64545" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Volkswagen Polo TSI</h3>
        <div class="car-meta">
          <span>2023</span><span>18&nbsp;000 km</span><span>Petrol</span><span>Manual</span>
        </div>
        <div class="car-price">R289&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v1')">Enquire</button>
          <button class="book" onclick="prefillBooking('v1')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#2B4C7E" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Toyota Hilux 2.4 GD-6</h3>
        <div class="car-meta">
          <span>2022</span><span>41&nbsp;000 km</span><span>Diesel</span><span>Manual</span>
        </div>
        <div class="car-price">R459&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v2')">Enquire</button>
          <button class="book" onclick="prefillBooking('v2')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#1B1D21" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Ford Ranger XLT</h3>
        <div class="car-meta">
          <span>2021</span><span>52&nbsp;000 km</span><span>Diesel</span><span>Automatic</span>
        </div>
        <div class="car-price">R439&nbsp;500</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v3')">Enquire</button>
          <button class="book" onclick="prefillBooking('v3')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#F2A900" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Hyundai i20 Fluid</h3>
        <div class="car-meta">
          <span>2023</span><span>9&nbsp;500 km</span><span>Petrol</span><span>Manual</span>
        </div>
        <div class="car-price">R259&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v4')">Enquire</button>
          <button class="book" onclick="prefillBooking('v4')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#C7CBD1" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Toyota Corolla Quest</h3>
        <div class="car-meta">
          <span>2022</span><span>33&nbsp;000 km</span><span>Petrol</span><span>Manual</span>
        </div>
        <div class="car-price">R279&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v5')">Enquire</button>
          <button class="book" onclick="prefillBooking('v5')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#14171C" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>BMW 320i Sport Line</h3>
        <div class="car-meta">
          <span>2020</span><span>68&nbsp;000 km</span><span>Petrol</span><span>Automatic</span>
        </div>
        <div class="car-price">R399&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v6')">Enquire</button>
          <button class="book" onclick="prefillBooking('v6')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#3E8E5B" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Suzuki Swift GL</h3>
        <div class="car-meta">
          <span>2023</span><span>12&nbsp;000 km</span><span>Petrol</span><span>Manual</span>
        </div>
        <div class="car-price">R219&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v7')">Enquire</button>
          <button class="book" onclick="prefillBooking('v7')">Book test drive</button>
        </div>
      </div>
    </div>
  
    <div class="car-card">
      <div class="art"><svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"></ellipse>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="#D97B29" stroke="#14171C" stroke-width="2.5"></path>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"></rect>
    <circle cx="46" cy="64" r="13" fill="#14171C"></circle><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"></circle>
    <circle cx="150" cy="64" r="13" fill="#14171C"></circle><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"></circle>
  </svg></div>
      <div class="car-body">
        <h3>Renault Kwid Dynamique</h3>
        <div class="car-meta">
          <span>2023</span><span>6&nbsp;000 km</span><span>Petrol</span><span>Manual</span>
        </div>
        <div class="car-price">R169&nbsp;900</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('v8')">Enquire</button>
          <button class="book" onclick="prefillBooking('v8')">Book test drive</button>
        </div>
      </div>
    </div>
  </div>
    </div>
  </section>

  <section class="alt" id="appointment">
    <div class="wrap two-col">
      <div>
        <div class="section-head">
          <h2>Book an appointment</h2>
          <p>Test drive, service, or trade-in valuation — pick what suits you and we'll confirm shortly.</p>
        </div>
      </div>
      <div class="form-card">
        <form id="appointment-form">
          <div class="field">
            <label for="ap-name">Full name</label>
            <input id="ap-name" required="">
          </div>
          <div class="field-row">
            <div class="field">
              <label for="ap-phone">Phone</label>
              <input id="ap-phone" required="">
            </div>
            <div class="field">
              <label for="ap-email">Email</label>
              <input id="ap-email" type="email" required="">
            </div>
          </div>
          <div class="field">
            <label for="ap-type">Appointment type</label>
            <select id="ap-type">
              <option>Test Drive</option>
              <option>Service Booking</option>
              <option>Trade-in Valuation</option>
            </select>
          </div>
          <div class="field">
            <label for="ap-vehicle">Vehicle of interest (optional)</label>
            <select id="ap-vehicle"><option value="">— Not applicable —</option><option value="v1">Volkswagen Polo TSI (2023)</option><option value="v2">Toyota Hilux 2.4 GD-6 (2022)</option><option value="v3">Ford Ranger XLT (2021)</option><option value="v4">Hyundai i20 Fluid (2023)</option><option value="v5">Toyota Corolla Quest (2022)</option><option value="v6">BMW 320i Sport Line (2020)</option><option value="v7">Suzuki Swift GL (2023)</option><option value="v8">Renault Kwid Dynamique (2023)</option></select>
          </div>
          <div class="field-row">
            <div class="field">
              <label for="ap-date">Preferred date</label>
              <input id="ap-date" type="date" required="" min="2026-09-08">
            </div>
            <div class="field">
              <label for="ap-time">Preferred time</label>
              <input id="ap-time" type="time" required="">
            </div>
          </div>
          <div class="field">
            <label for="ap-notes">Notes</label>
            <textarea id="ap-notes" rows="2"></textarea>
          </div>
          <button class="btn btn-primary" type="submit" style="width:100%;border:none;">Confirm booking</button>
          <div class="form-msg" id="ap-msg"></div>
        </form>
      </div>
    </div>
  </section>

  <section id="contact">
    <div class="wrap two-col">
      <div>
        <div class="section-head">
          <h2>Get in touch</h2>
          <p>Questions about financing, availability, or anything else — send us a message and the right person will follow up.</p>
        </div>
        <p style="margin-top:18px;"><strong>Showroom:</strong> 142 Voortrekker Ave, Centurion, Gauteng<br>
        <strong>Hours:</strong> Mon–Fri 08:00–17:30, Sat 08:00–13:00<br>
        <strong>Phone:</strong> 012 555 0148</p>
      </div>
      <div class="form-card">
        <form id="enquiry-form">
          <div class="field">
            <label for="en-name">Full name</label>
            <input id="en-name" required="">
          </div>
          <div class="field-row">
            <div class="field">
              <label for="en-email">Email</label>
              <input id="en-email" type="email" required="">
            </div>
            <div class="field">
              <label for="en-phone">Phone</label>
              <input id="en-phone">
            </div>
          </div>
          <div class="field">
            <label for="en-type">Enquiry type</label>
            <select id="en-type">
              <option>General</option>
              <option>Sales</option>
              <option>Finance</option>
              <option>Trade-in</option>
              <option>Service / Parts</option>
            </select>
          </div>
          <div class="field">
            <label for="en-message">Message</label>
            <textarea id="en-message" rows="4" required=""></textarea>
          </div>
          <button class="btn btn-primary" type="submit" style="width:100%;border:none;">Send enquiry</button>
          <div class="form-msg" id="en-msg"></div>
        </form>
      </div>
    </div>
  </section>

  <footer>
    <div class="wrap">
      <div>
        <div class="logo" style="color:#fff;">HIGHVELD<span>MOTORS</span></div>
        <div>142 Voortrekker Ave, Centurion, Gauteng · 012 555 0148</div>
      </div>
      <div>© 2026 Highveld Motors. All rights reserved.</div>
    </div>
  </footer>
</div>

<!-- ============ CHAT WIDGET ============ -->
<button id="chat-toggle" onclick="toggleChat()">💬 Chat with us</button>
<div id="chat-panel" class="">
  <div id="chat-head"><span>Highveld Assistant</span><button onclick="toggleChat()">×</button></div>
  <div id="chat-body"><div class="msg bot">Hi! I'm the Highveld Motors assistant. Ask me about current stock, hours, or how booking works.</div></div>
  <div id="chat-input-row">
    <input id="chat-input" placeholder="Ask about stock, hours, financing..." onkeydown="if(event.key==='Enter')sendChat();">
    <button onclick="sendChat()">Send</button>
  </div>
</div>

<!-- ============ ADMIN VIEW ============ -->
<div id="admin-view">
  <nav id="topnav">
    <div class="wrap">
      <div class="logo">HIGHVELD<span>MOTORS</span> <span style="font-size:14px;color:#AEB3BA;font-family:'Work Sans';">Staff Portal</span></div>
      <div class="navlinks"><button class="staff" onclick="closeAdmin()">← Back to site</button></div>
    </div>
  </nav>

  <div id="admin-login">
    <h3 style="font-size:24px;margin-bottom:6px;">Staff sign-in</h3>
    <p style="margin-bottom:16px;">Demo passcode: <strong>highveld2026</strong> (prototype only — not real authentication).</p>
    <div class="field"><input id="admin-pass" type="password" placeholder="Passcode"></div>
    <button class="btn btn-primary" style="border:none;width:100%;" onclick="checkAdminLogin()">Sign in</button>
    <div class="form-msg err" id="admin-login-msg" style="display:none;"></div>
  </div>

  <div id="admin-dashboard" style="display:none;">
    <div class="wrap" style="padding-top:28px;">
      <div class="admin-tabs">
        <button class="active" data-panel="p-enquiries" onclick="switchAdminTab(this)">Enquiries</button>
        <button data-panel="p-appointments" onclick="switchAdminTab(this)">Appointments</button>
        <button data-panel="p-invoices" onclick="switchAdminTab(this)">Invoices</button>
        <button data-panel="p-marketing" onclick="switchAdminTab(this)">Marketing</button>
      </div>

      <div class="admin-panel active" id="p-enquiries">
        <div id="enquiries-table"></div>
      </div>

      <div class="admin-panel" id="p-appointments">
        <div id="appointments-table"></div>
      </div>

      <div class="admin-panel" id="p-invoices">
        <div class="form-card" style="max-width:100%;margin-bottom:24px;">
          <h3 style="font-size:20px;margin-bottom:14px;">New invoice</h3>
          <div class="field-row">
            <div class="field"><label>Customer name</label><input id="inv-customer"></div>
            <div class="field"><label>Contact (phone/email)</label><input id="inv-contact"></div>
          </div>
          <div id="inv-items"><div class="invoice-form-grid inv-item-row">
    <div class="field" style="margin-bottom:0;"><input placeholder="Description" class="inv-desc" value=""></div>
    <div class="field" style="margin-bottom:0;"><input type="number" placeholder="Qty" class="inv-qty" value="1" min="1"></div>
    <div class="field" style="margin-bottom:0;"><input type="number" placeholder="Unit price" class="inv-price" value="0" min="0"></div>
    <button class="small-btn" type="button" onclick="this.parentElement.remove(); updateInvoicePreview();">Remove</button>
  </div></div>
          <button class="small-btn" onclick="addInvoiceItemRow()" type="button">+ Add line item</button>
          <div class="field" style="margin-top:16px;max-width:180px;">
            <label>VAT %</label><input id="inv-vat" type="number" value="15">
          </div>
          <div style="margin-top:10px;font-size:15px;"><strong>Total: R<span id="inv-total-preview">0,00</span></strong></div>
          <button class="btn btn-primary" style="border:none;margin-top:14px;" onclick="saveInvoice()" type="button">Save invoice</button>
        </div>
        <div id="invoices-table"></div>
      </div>

      <div class="admin-panel" id="p-marketing">
        <div class="form-card" style="max-width:640px;">
          <h3 style="font-size:20px;margin-bottom:14px;">Homepage promo banner</h3>
          <div class="field"><label>Headline</label><input id="mk-headline"></div>
          <div class="field"><label>Subtext</label><input id="mk-subtext"></div>
          <div class="field-row">
            <div class="field"><label>Expiry date (optional)</label><input id="mk-expiry" type="date"></div>
            <div class="field"><label>Active</label><select id="mk-active"><option value="true">Yes — show on site</option><option value="false">No — hidden</option></select></div>
          </div>
          <button class="btn btn-primary" style="border:none;" onclick="saveMarketing()" type="button">Save banner</button>
          <div class="form-msg" id="mk-msg"></div>
        </div>

        <div class="form-card" style="max-width:640px;margin-top:20px;">
          <h3 style="font-size:20px;margin-bottom:8px;">AI marketing copy assistant</h3>
          <p style="margin-bottom:12px;">Describe a promotion and get a draft headline + message you can paste above.</p>
          <div class="field"><textarea id="mk-ai-brief" rows="2" placeholder="e.g. Month-end sale, 5% off all sedans, ends Friday"></textarea></div>
          <button class="btn btn-outline" style="border:1px solid var(--bg-dark);color:var(--bg-dark);" onclick="generateMarketingCopy()" type="button">Generate draft</button>
          <div class="field" style="margin-top:12px;"><textarea id="mk-ai-output" rows="3" readonly="" placeholder="AI draft will appear here..."></textarea></div>
        </div>
      </div>
    </div>
  </div>
</div>

<div id="toast"></div>
<div id="print-area"></div>

<script>
/* ---------------- DATA LAYER ---------------- */
const SHARED = true;

const SEED_VEHICLES = [
  {id:'v1', make:'Volkswagen', model:'Polo TSI', year:2023, price:289900, mileage:18000, fuel:'Petrol', body:'Hatchback', color:'#D64545', trans:'Manual'},
  {id:'v2', make:'Toyota', model:'Hilux 2.4 GD-6', year:2022, price:459900, mileage:41000, fuel:'Diesel', body:'Bakkie', color:'#2B4C7E', trans:'Manual'},
  {id:'v3', make:'Ford', model:'Ranger XLT', year:2021, price:439500, mileage:52000, fuel:'Diesel', body:'Bakkie', color:'#1B1D21', trans:'Automatic'},
  {id:'v4', make:'Hyundai', model:'i20 Fluid', year:2023, price:259900, mileage:9500, fuel:'Petrol', body:'Hatchback', color:'#F2A900', trans:'Manual'},
  {id:'v5', make:'Toyota', model:'Corolla Quest', year:2022, price:279900, mileage:33000, fuel:'Petrol', body:'Sedan', color:'#C7CBD1', trans:'Manual'},
  {id:'v6', make:'BMW', model:'320i Sport Line', year:2020, price:399900, mileage:68000, fuel:'Petrol', body:'Sedan', color:'#14171C', trans:'Automatic'},
  {id:'v7', make:'Suzuki', model:'Swift GL', year:2023, price:219900, mileage:12000, fuel:'Petrol', body:'Hatchback', color:'#3E8E5B', trans:'Manual'},
  {id:'v8', make:'Renault', model:'Kwid Dynamique', year:2023, price:169900, mileage:6000, fuel:'Petrol', body:'Hatchback', color:'#D97B29', trans:'Manual'},
];

let vehicles = [];
let enquiries = [];
let appointments = [];
let invoices = [];
let marketing = {active:false, headline:'', subtext:'', expiry:''};
let invoiceCounter = 1;

async function loadAll(){
  vehicles = await getOrSeed('vehicles', SEED_VEHICLES);
  enquiries = await getOrSeed('enquiries', []);
  appointments = await getOrSeed('appointments', []);
  invoices = await getOrSeed('invoices', []);
  marketing = await getOrSeed('marketing', {active:false, headline:'', subtext:'', expiry:''});
  invoiceCounter = await getOrSeed('invoiceCounter', 1);
}

async function getOrSeed(key, fallback){
  try{
    const res = await window.storage.get(key, SHARED);
    return res ? JSON.parse(res.value) : await seed(key, fallback);
  }catch(e){
    return await seed(key, fallback);
  }
}
async function seed(key, value){
  try{ await window.storage.set(key, JSON.stringify(value), SHARED); }catch(e){ console.error('seed failed', key, e); }
  return value;
}
async function persist(key, value){
  try{ await window.storage.set(key, JSON.stringify(value), SHARED); }catch(e){ showToast('Could not save — please try again.'); }
}

/* ---------------- UTIL ---------------- */
function fmtR(n){ return 'R' + Number(n).toLocaleString('en-ZA', {minimumFractionDigits:0}); }
function scrollToId(id){ document.getElementById(id).scrollIntoView({behavior:'smooth'}); }
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg; t.style.display='block';
  setTimeout(()=>t.style.display='none', 3200);
}
function genId(prefix){ return prefix + '-' + Date.now().toString(36) + Math.floor(Math.random()*1000); }

function carSVG(color){
  return `<svg viewBox="0 0 200 90" style="width:100%;height:auto;">
    <ellipse cx="100" cy="76" rx="88" ry="6" fill="#000" opacity="0.12"/>
    <path d="M10,62 L20,38 Q28,26 50,26 L68,13 Q80,6 102,6 L124,13 Q136,22 146,26 L170,30 Q182,35 182,48 L182,62 Z" fill="${color}" stroke="#14171C" stroke-width="2.5"/>
    <rect x="76" y="15" width="50" height="17" rx="3" fill="#BFE3F2" opacity="0.9"/>
    <circle cx="46" cy="64" r="13" fill="#14171C"/><circle cx="46" cy="64" r="5.5" fill="#F7F5F1"/>
    <circle cx="150" cy="64" r="13" fill="#14171C"/><circle cx="150" cy="64" r="5.5" fill="#F7F5F1"/>
  </svg>`;
}

/* ---------------- INVENTORY RENDER ---------------- */
let activeFilter = 'All';
function renderFilters(){
  const bodies = ['All', ...new Set(vehicles.map(v=>v.body))];
  document.getElementById('filters').innerHTML = bodies.map(b=>
    `<button class="${b===activeFilter?'active':''}" onclick="setFilter('${b}')">${b}</button>`
  ).join('');
}
function setFilter(b){ activeFilter = b; renderFilters(); renderInventory(); }
function renderInventory(){
  const list = vehicles.filter(v => activeFilter==='All' || v.body===activeFilter);
  document.getElementById('car-grid').innerHTML = list.map(v => `
    <div class="car-card">
      <div class="art">${carSVG(v.color)}</div>
      <div class="car-body">
        <h3>${v.make} ${v.model}</h3>
        <div class="car-meta">
          <span>${v.year}</span><span>${v.mileage.toLocaleString()} km</span><span>${v.fuel}</span><span>${v.trans}</span>
        </div>
        <div class="car-price">${fmtR(v.price)}</div>
        <div class="car-actions">
          <button class="enquire" onclick="prefillEnquiry('${v.id}')">Enquire</button>
          <button class="book" onclick="prefillBooking('${v.id}')">Book test drive</button>
        </div>
      </div>
    </div>
  `).join('') || '<div class="empty-state">No vehicles match this filter right now.</div>';
}
function populateVehicleSelect(){
  const sel = document.getElementById('ap-vehicle');
  sel.innerHTML = '<option value="">— Not applicable —</option>' +
    vehicles.map(v=>`<option value="${v.id}">${v.make} ${v.model} (${v.year})</option>`).join('');
}
function prefillEnquiry(vid){
  const v = vehicles.find(x=>x.id===vid);
  document.getElementById('en-type').value = 'Sales';
  document.getElementById('en-message').value = `Hi, I'm interested in the ${v.make} ${v.model} (${v.year}), listed at ${fmtR(v.price)}. Could you tell me more?`;
  scrollToId('contact');
}
function prefillBooking(vid){
  document.getElementById('ap-type').value = 'Test Drive';
  document.getElementById('ap-vehicle').value = vid;
  scrollToId('appointment');
}

/* ---------------- FORMS: ENQUIRY ---------------- */
document.getElementById('enquiry-form').addEventListener('submit', async e=>{
  e.preventDefault();
  const entry = {
    id: genId('ENQ'),
    name: document.getElementById('en-name').value.trim(),
    email: document.getElementById('en-email').value.trim(),
    phone: document.getElementById('en-phone').value.trim(),
    type: document.getElementById('en-type').value,
    message: document.getElementById('en-message').value.trim(),
    status: 'Pending',
    createdAt: new Date().toISOString()
  };
  if(!entry.name || !entry.email || !entry.message){ return; }
  enquiries.unshift(entry);
  await persist('enquiries', enquiries);
  const msg = document.getElementById('en-msg');
  msg.className = 'form-msg ok'; msg.textContent = 'Thanks — your enquiry has been sent. We will be in touch shortly.';
  e.target.reset();
});

/* ---------------- FORMS: APPOINTMENT ---------------- */
document.getElementById('appointment-form').addEventListener('submit', async e=>{
  e.preventDefault();
  const vid = document.getElementById('ap-vehicle').value;
  const v = vehicles.find(x=>x.id===vid);
  const entry = {
    id: genId('APT'),
    name: document.getElementById('ap-name').value.trim(),
    phone: document.getElementById('ap-phone').value.trim(),
    email: document.getElementById('ap-email').value.trim(),
    type: document.getElementById('ap-type').value,
    vehicle: v ? `${v.make} ${v.model}` : '—',
    date: document.getElementById('ap-date').value,
    time: document.getElementById('ap-time').value,
    notes: document.getElementById('ap-notes').value.trim(),
    status: 'Pending',
    createdAt: new Date().toISOString()
  };
  if(!entry.name || !entry.phone || !entry.date || !entry.time){ return; }
  appointments.unshift(entry);
  await persist('appointments', appointments);
  const msg = document.getElementById('ap-msg');
  msg.className = 'form-msg ok'; msg.textContent = `Booked! Reference ${entry.id}. We will confirm by phone or email.`;
  e.target.reset();
});

/* ---------------- ADMIN: LOGIN & TABS ---------------- */
const ADMIN_PASSCODE = 'highveld2026';
function openAdmin(){
  document.getElementById('site-view').style.display='none';
  document.getElementById('admin-view').style.display='block';
  window.scrollTo(0,0);
}
function closeAdmin(){
  document.getElementById('admin-view').style.display='none';
  document.getElementById('site-view').style.display='block';
}
function checkAdminLogin(){
  const val = document.getElementById('admin-pass').value;
  const errBox = document.getElementById('admin-login-msg');
  if(val === ADMIN_PASSCODE){
    document.getElementById('admin-login').style.display='none';
    document.getElementById('admin-dashboard').style.display='block';
    renderEnquiriesTable(); renderAppointmentsTable(); renderInvoicesTable();
    loadMarketingForm();
  }else{
    errBox.style.display='block'; errBox.textContent = 'Incorrect passcode.';
  }
}
function switchAdminTab(btn){
  document.querySelectorAll('.admin-tabs button').forEach(b=>b.classList.remove('active'));
  document.querySelectorAll('.admin-panel').forEach(p=>p.classList.remove('active'));
  btn.classList.add('active');
  document.getElementById(btn.dataset.panel).classList.add('active');
}

/* ---------------- ADMIN: ENQUIRIES ---------------- */
function renderEnquiriesTable(){
  const box = document.getElementById('enquiries-table');
  if(!enquiries.length){ box.innerHTML = '<div class="empty-state">No enquiries yet.</div>'; return; }
  box.innerHTML = `<table><thead><tr><th>Name</th><th>Type</th><th>Message</th><th>Contact</th><th>Status</th><th></th></tr></thead><tbody>
    ${enquiries.map(en=>`
      <tr>
        <td>${en.name}</td>
        <td>${en.type}</td>
        <td style="max-width:260px;">${en.message}</td>
        <td>${en.email}<br>${en.phone||''}</td>
        <td><span class="pill ${en.status==='Resolved'?'resolved':'pending'}">${en.status}</span></td>
        <td>${en.status!=='Resolved' ? `<button class="small-btn" onclick="resolveEnquiry('${en.id}')">Mark resolved</button>` : ''}</td>
      </tr>`).join('')}
  </tbody></table>`;
}
async function resolveEnquiry(id){
  enquiries = enquiries.map(en => en.id===id ? {...en, status:'Resolved'} : en);
  await persist('enquiries', enquiries);
  renderEnquiriesTable();
}

/* ---------------- ADMIN: APPOINTMENTS ---------------- */
function renderAppointmentsTable(){
  const box = document.getElementById('appointments-table');
  if(!appointments.length){ box.innerHTML = '<div class="empty-state">No appointments yet.</div>'; return; }
  box.innerHTML = `<table><thead><tr><th>Name</th><th>Type</th><th>Vehicle</th><th>Date/Time</th><th>Contact</th><th>Status</th><th></th></tr></thead><tbody>
    ${appointments.map(ap=>`
      <tr>
        <td>${ap.name}</td>
        <td>${ap.type}</td>
        <td>${ap.vehicle}</td>
        <td>${ap.date} ${ap.time}</td>
        <td>${ap.phone}<br>${ap.email}</td>
        <td><span class="pill ${ap.status==='Confirmed'?'confirmed':ap.status==='Cancelled'?'cancelled':'pending'}">${ap.status}</span></td>
        <td>
          ${ap.status==='Pending' ? `<button class="small-btn" onclick="setAptStatus('${ap.id}','Confirmed')">Confirm</button><button class="small-btn" onclick="setAptStatus('${ap.id}','Cancelled')">Cancel</button>` : ''}
        </td>
      </tr>`).join('')}
  </tbody></table>`;
}
async function setAptStatus(id, status){
  appointments = appointments.map(ap => ap.id===id ? {...ap, status} : ap);
  await persist('appointments', appointments);
  renderAppointmentsTable();
}

/* ---------------- ADMIN: INVOICES ---------------- */
function addInvoiceItemRow(desc='', qty=1, price=0){
  const row = document.createElement('div');
  row.className = 'invoice-form-grid inv-item-row';
  row.innerHTML = `
    <div class="field" style="margin-bottom:0;"><input placeholder="Description" class="inv-desc" value="${desc}"></div>
    <div class="field" style="margin-bottom:0;"><input type="number" placeholder="Qty" class="inv-qty" value="${qty}" min="1"></div>
    <div class="field" style="margin-bottom:0;"><input type="number" placeholder="Unit price" class="inv-price" value="${price}" min="0"></div>
    <button class="small-btn" type="button" onclick="this.parentElement.remove(); updateInvoicePreview();">Remove</button>
  `;
  row.querySelectorAll('input').forEach(inp=>inp.addEventListener('input', updateInvoicePreview));
  document.getElementById('inv-items').appendChild(row);
  updateInvoicePreview();
}
function updateInvoicePreview(){
  const rows = document.querySelectorAll('.inv-item-row');
  let subtotal = 0;
  rows.forEach(r=>{
    const qty = parseFloat(r.querySelector('.inv-qty').value) || 0;
    const price = parseFloat(r.querySelector('.inv-price').value) || 0;
    subtotal += qty * price;
  });
  const vat = parseFloat(document.getElementById('inv-vat').value) || 0;
  const total = subtotal * (1 + vat/100);
  document.getElementById('inv-total-preview').textContent = total.toLocaleString('en-ZA', {minimumFractionDigits:2});
}
document.getElementById('inv-vat')?.addEventListener('input', updateInvoicePreview);

async function saveInvoice(){
  const customer = document.getElementById('inv-customer').value.trim();
  const contact = document.getElementById('inv-contact').value.trim();
  const rows = document.querySelectorAll('.inv-item-row');
  const items = Array.from(rows).map(r=>({
    desc: r.querySelector('.inv-desc').value.trim(),
    qty: parseFloat(r.querySelector('.inv-qty').value)||0,
    price: parseFloat(r.querySelector('.inv-price').value)||0
  })).filter(i=>i.desc);
  if(!customer || !items.length){ showToast('Add a customer name and at least one line item.'); return; }
  const vat = parseFloat(document.getElementById('inv-vat').value) || 0;
  const subtotal = items.reduce((s,i)=>s+i.qty*i.price,0);
  const total = subtotal * (1+vat/100);
  const inv = {
    id: genId('INVID'),
    number: 'INV-' + String(invoiceCounter).padStart(4,'0'),
    customer, contact, items, vat, subtotal, total,
    status: 'Unpaid',
    date: new Date().toISOString().slice(0,10)
  };
  invoices.unshift(inv);
  invoiceCounter += 1;
  await persist('invoices', invoices);
  await persist('invoiceCounter', invoiceCounter);
  document.getElementById('inv-customer').value='';
  document.getElementById('inv-contact').value='';
  document.getElementById('inv-items').innerHTML='';
  updateInvoicePreview();
  renderInvoicesTable();
  showToast('Invoice ' + inv.number + ' saved.');
}
function renderInvoicesTable(){
  const box = document.getElementById('invoices-table');
  if(!invoices.length){ box.innerHTML = '<div class="empty-state">No invoices yet.</div>'; return; }
  box.innerHTML = `<table><thead><tr><th>Number</th><th>Customer</th><th>Date</th><th>Total</th><th>Status</th><th></th></tr></thead><tbody>
    ${invoices.map(inv=>`
      <tr>
        <td>${inv.number}</td>
        <td>${inv.customer}</td>
        <td>${inv.date}</td>
        <td>${fmtR(inv.total.toFixed(2))}</td>
        <td><span class="pill ${inv.status==='Paid'?'paid':'pending'}">${inv.status}</span></td>
        <td>
          <button class="small-btn" onclick="printInvoice('${inv.id}')">Print</button>
          ${inv.status==='Unpaid' ? `<button class="small-btn" onclick="markInvoicePaid('${inv.id}')">Mark paid</button>` : ''}
        </td>
      </tr>`).join('')}
  </tbody></table>`;
}
async function markInvoicePaid(id){
  invoices = invoices.map(i => i.id===id ? {...i, status:'Paid'} : i);
  await persist('invoices', invoices);
  renderInvoicesTable();
}
function printInvoice(id){
  const inv = invoices.find(i=>i.id===id);
  const rowsHtml = inv.items.map(it=>`<tr><td>${it.desc}</td><td>${it.qty}</td><td>${fmtR(it.price)}</td><td>${fmtR(it.qty*it.price)}</td></tr>`).join('');
  document.getElementById('print-area').innerHTML = `
    <div class="inv-doc">
      <h2>HIGHVELD MOTORS</h2>
      <p>142 Voortrekker Ave, Centurion, Gauteng · 012 555 0148</p>
      <hr style="margin:16px 0;">
      <p><strong>Invoice:</strong> ${inv.number} &nbsp; <strong>Date:</strong> ${inv.date}</p>
      <p><strong>Bill to:</strong> ${inv.customer} (${inv.contact||'—'})</p>
      <table><thead><tr><th>Description</th><th>Qty</th><th>Unit price</th><th>Line total</th></tr></thead>
      <tbody>${rowsHtml}
      <tr><td colspan="3">Subtotal</td><td>${fmtR(inv.subtotal.toFixed(2))}</td></tr>
      <tr><td colspan="3">VAT (${inv.vat}%)</td><td>${fmtR((inv.total-inv.subtotal).toFixed(2))}</td></tr>
      <tr class="inv-total-row"><td colspan="3">Total due</td><td>${fmtR(inv.total.toFixed(2))}</td></tr>
      </tbody></table>
      <p style="margin-top:20px;">Thank you for your business.</p>
    </div>`;
  document.body.classList.add('printing-invoice');
  window.print();
  setTimeout(()=>document.body.classList.remove('printing-invoice'), 500);
}

/* ---------------- ADMIN: MARKETING ---------------- */
function loadMarketingForm(){
  document.getElementById('mk-headline').value = marketing.headline || '';
  document.getElementById('mk-subtext').value = marketing.subtext || '';
  document.getElementById('mk-expiry').value = marketing.expiry || '';
  document.getElementById('mk-active').value = String(!!marketing.active);
}
async function saveMarketing(){
  marketing = {
    headline: document.getElementById('mk-headline').value.trim(),
    subtext: document.getElementById('mk-subtext').value.trim(),
    expiry: document.getElementById('mk-expiry').value,
    active: document.getElementById('mk-active').value === 'true'
  };
  await persist('marketing', marketing);
  applyPromoBanner();
  const msg = document.getElementById('mk-msg');
  msg.className='form-msg ok'; msg.textContent='Banner saved.';
}
function applyPromoBanner(){
  const banner = document.getElementById('promo-banner');
  const notExpired = !marketing.expiry || marketing.expiry >= new Date().toISOString().slice(0,10);
  if(marketing.active && marketing.headline && notExpired){
    document.getElementById('promo-headline').textContent = marketing.headline;
    document.getElementById('promo-sub').textContent = marketing.subtext || '';
    banner.style.display = 'block';
  }else{
    banner.style.display = 'none';
  }
}
async function generateMarketingCopy(){
  const brief = document.getElementById('mk-ai-brief').value.trim();
  const out = document.getElementById('mk-ai-output');
  if(!brief){ out.value = 'Describe the promotion first.'; return; }
  out.value = 'Generating...';
  try{
    const text = await callClaude(
      `Write a short, punchy car dealership promo: one headline (under 8 words) and one supporting sentence (under 18 words), for this promotion: "${brief}". Format exactly as:\\nHeadline: ...\\nSubtext: ...`,
      'You write concise, upbeat marketing copy for a South African car dealership called Highveld Motors. No emojis, no hashtags.'
    );
    out.value = text.trim();
  }catch(e){
    out.value = 'Could not generate a draft right now — please write the copy manually.';
  }
}

/* ---------------- AI CHATBOT ---------------- */
let chatHistory = [];
function toggleChat(){
  const panel = document.getElementById('chat-panel');
  panel.classList.toggle('open');
  if(panel.classList.contains('open') && !chatHistory.length){
    addChatMsg('bot', "Hi! I'm the Highveld Motors assistant. Ask me about current stock, hours, or how booking works.");
  }
}
function addChatMsg(role, text){
  const body = document.getElementById('chat-body');
  const div = document.createElement('div');
  div.className = 'msg ' + role;
  div.textContent = text;
  body.appendChild(div);
  body.scrollTop = body.scrollHeight;
  return div;
}
async function sendChat(){
  const input = document.getElementById('chat-input');
  const text = input.value.trim();
  if(!text) return;
  addChatMsg('user', text);
  input.value = '';
  chatHistory.push({role:'user', content:text});
  const typingEl = addChatMsg('bot typing', 'Typing...');
  try{
    const inventorySummary = vehicles.map(v=>`${v.make} ${v.model} ${v.year}, ${fmtR(v.price)}, ${v.mileage}km`).join('; ');
    const systemPrompt = `You are the website assistant for Highveld Motors, a car dealership in Centurion, Gauteng, South Africa. Showroom hours: Mon-Fri 08:00-17:30, Sat 08:00-13:00. Phone: 012 555 0148. Current stock: ${inventorySummary}. Answer briefly and helpfully. For anything requiring a firm quote, financing approval, or specific paperwork, direct the person to book an appointment or submit the contact form rather than inventing numbers or promises.`;
    const reply = await callClaude(chatHistory, systemPrompt);
    typingEl.remove();
    addChatMsg('bot', reply);
    chatHistory.push({role:'assistant', content:reply});
  }catch(e){
    typingEl.remove();
    addChatMsg('bot', "Sorry, I'm having trouble connecting right now — please use the contact form or call 012 555 0148.");
  }
}

/* Shared Claude call helper: accepts either a string (single user msg) or a messages array */
async function callClaude(input, systemPrompt){
  const messages = typeof input === 'string' ? [{role:'user', content:input}] : input;
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body: JSON.stringify({
      model:'claude-sonnet-4-6',
      max_tokens:1000,
      system: systemPrompt || '',
      messages
    })
  });
  const data = await response.json();
  const textBlock = (data.content||[]).find(b=>b.type==='text');
  if(!textBlock) throw new Error('No text in response');
  return textBlock.text;
}

/* ---------------- INIT ---------------- */
(async function init(){
  await loadAll();
  renderFilters();
  renderInventory();
  populateVehicleSelect();
  applyPromoBanner();
  addInvoiceItemRow();
  document.getElementById('ap-date').min = new Date().toISOString().slice(0,10);
})();
</script>


</body></html>
