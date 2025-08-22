<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Paytan Kolhapuri — Royal Handcrafted Footwear</title>
  <meta name="description" content="Royal, handcrafted Kolhapuri chappals — luxury tradition from Kolhapur." />

  <!-- Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

  <style>
    /* NOTE: If you prefer a separate file, copy everything in this <style> to style.css and link it. */
    :root{
      --gold:#C8A64B;        /* royal gold */
      --gold-deep:#b0892e;   /* hover gold */
      --charcoal:#111315;    /* rich black */
      --ink:#1b1f23;         /* headings */
      --paper:#faf7ef;       /* subtle parchment */
      --muted:#7a7a7a;
      --ring: 0 0 0 3px rgba(200,166,75,.35);
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--paper);color:#222;font-family:Inter,system-ui,Segoe UI,Roboto,Arial,sans-serif}
    a{color:inherit;text-decoration:none}
    img{max-width:100%;display:block}

    /* Top bar */
    .topbar{background:var(--charcoal);color:#fff;font-size:.9rem;padding:.5rem 1rem;text-align:center}

    /* Header */
    header{
      position:sticky;top:0;z-index:20;
      background:#fff;border-bottom:1px solid #eee;
      backdrop-filter:saturate(180%) blur(6px);
    }
    .container{max-width:1100px;margin:0 auto;padding:0 16px}
    .nav{display:flex;align-items:center;justify-content:space-between;height:64px}
    .brand{display:flex;gap:.6rem;align-items:center}
    .logo{width:36px;height:36px;border-radius:50%;background:linear-gradient(135deg,var(--gold),#f6e6a5);border:1px solid #e4d08a;box-shadow:inset 0 0 0 2px rgba(255,255,255,.45)}
    .title{font-family:"Playfair Display",serif;font-weight:700;letter-spacing:.5px;color:var(--ink)}
    .title small{display:block;font-size:.7rem;font-weight:500;color:var(--muted);letter-spacing:.2px}

    .navlinks{display:flex;gap:1rem;align-items:center}
    .btn{padding:.6rem 1rem;border:1px solid var(--gold);background:transparent;color:var(--ink);border-radius:999px;font-weight:600}
    .btn:hover{background:var(--gold);color:#111;transition:.25s}

    .lang{display:flex;gap:.5rem;align-items:center}
    .lang select{appearance:none;padding:.5rem .9rem;border:1px solid #e5d9b0;border-radius:10px;background:#fff;font-weight:600}
    .lang select:focus{outline:none;box-shadow:var(--ring)}

    /* Hero */
    .hero{position:relative;overflow:hidden;background:
      radial-gradient(60% 80% at 70% 10%, #fff, transparent 70%),
      linear-gradient(180deg,#fff, #f7f1de 45%, #efe6c9 100%);
      border-bottom:1px solid #eee
    }
    .hero-inner{display:grid;grid-template-columns:1.1fr 1fr;gap:24px;align-items:center;min-height:68vh}
    .badge{display:inline-flex;gap:.5rem;align-items:center;background:#111;color:#fff;border-radius:999px;padding:.35rem .7rem;font-size:.82rem}
    .badge i{width:8px;height:8px;background:var(--gold);border-radius:50%}
    .headline{font-family:"Playfair Display",serif;font-size:clamp(28px,5vw,56px);line-height:1.05;margin:.4rem 0;color:var(--ink)}
    .sub{color:#534a2e;max-width:46ch}
    .cta{display:flex;gap:.75rem;margin-top:1rem;flex-wrap:wrap}
    .cta .primary{background:var(--gold);border:1px solid var(--gold-deep);}
    .cta .primary:hover{transform:translateY(-1px);box-shadow:0 10px 18px -12px rgba(0,0,0,.35)}

    .hero-card{background:#fff;border:1px solid #eee;border-radius:18px;overflow:hidden;box-shadow:0 10px 30px rgba(0,0,0,.06)}
    .hero-img{aspect-ratio:4/3;object-fit:cover}
    .hero-caption{padding:12px 14px;font-size:.9rem;color:#5a5136}

    /* Features */
    .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .feat{background:#fff;border:1px solid #eee;border-radius:14px;padding:16px;display:flex;gap:12px;align-items:flex-start}
    .feat b{color:#3b3420}

    /* Products preview */
    .section{padding:46px 0}
    .section h2{font-family:"Playfair Display",serif;font-size:clamp(22px,3.4vw,34px);margin:0 0 14px;color:var(--ink)}
    .cards{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .card{background:#fff;border:1px solid #eee;border-radius:16px;overflow:hidden;display:flex;flex-direction:column}
    .card img{aspect-ratio:1/1;object-fit:cover}
    .card .meta{padding:12px 14px}
    .price{color:var(--gold-deep);font-weight:700}

    /* Video care/warning */
    .video-wrap{background:#0f0f0f;border-radius:18px;overflow:hidden}
    .video-wrap iframe{width:100%;height:320px;border:0}
    .note{font-size:.92rem;color:#b9b9b9;padding:10px 14px}

    /* Footer */
    footer{background:var(--charcoal);color:#e9e9e9;padding:28px 0;margin-top:36px}
    footer small{color:#bdbdbd}

    /* Responsive */
    @media(max-width:980px){
      .hero-inner{grid-template-columns:1fr}
      .grid,.cards{grid-template-columns:1fr 1fr}
    }
    @media(max-width:620px){
      .nav{height:auto;padding:10px 0;gap:10px;flex-direction:column;align-items:flex-start}
      .grid,.cards{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <!-- Top welcome (auto-translated by JS below) -->
  <div class="topbar" data-i18n="top.welcome">Welcome to Paytan Kolhapuri — Royal Handcrafted Footwear</div>

  <!-- Header / Nav -->
  <header>
    <div class="container nav">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <div class="title">
          Paytan Kolhapuri
          <small data-i18n="brand.tag">Handmade • Royal • Authentic</small>
        </div>
      </div>

      <nav class="navlinks">
        <a class="btn" href="#products" data-i18n="nav.products">Products</a>
        <a class="btn" href="#care" data-i18n="nav.care">Care & Use</a>
        <a class="btn" href="#contact" data-i18n="nav.contact">Contact</a>
        <div class="lang">
          <label for="lang" style="font-weight:600">🌐</label>
          <select id="lang" aria-label="Language">
            <option value="en">English</option>
            <option value="mr">मराठी</option>
            <option value="hi">हिंदी</option>
          </select>
        </div>
      </nav>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero">
    <div class="container hero-inner">
      <div>
        <span class="badge"><i></i><span data-i18n="hero.badge">ROYAL • LIMITED • HANDCRAFTED</span></span>
        <h1 class="headline" data-i18n="hero.h1">Kolhapuri, Reimagined for Royals</h1>
        <p class="sub" data-i18n="hero.sub">Each pair is hand‑stitched in Kolhapur by master artisans. Premium leather, royal finish, timeless comfort.</p>
        <div class="cta">
          <a href="#products" class="btn primary" data-i18n="cta.shop">Shop Collection</a>
          <a href="#story" class="btn" data-i18n="cta.story">Our Story</a>
        </div>
      </div>
      <figure class="hero-card">
        <img class="hero-img" src="https://images.unsplash.com/photo-1519741497674-611481863552?q=80&w=1600&auto=format&fit=crop" alt="Royal Kolhapuri footwear"/>
        <figcaption class="hero-caption" data-i18n="hero.caption">Handcrafted in small batches • Premium vegetable-tanned leather</figcaption>
      </figure>
    </div>
  </section>

  <!-- Features -->
  <section class="container section">
    <div class="grid">
      <div class="feat">
        <img width="32" height="32" src="https://cdn.jsdelivr.net/gh/tabler/tabler-icons/icons/royal.svg" alt="Royal" onerror="this.style.display='none'"/>
        <div>
          <b data-i18n="feat.royal.title">Royal Finish</b>
          <div data-i18n="feat.royal.text">Signature gold accents and heritage motifs.</div>
        </div>
      </div>
      <div class="feat">
        <img width="32" height="32" src="https://cdn.jsdelivr.net/gh/tabler/tabler-icons/icons/hand-click.svg" alt="Handmade" onerror="this.style.display='none'"/>
        <div>
          <b data-i18n="feat.hand.title">100% Handmade</b>
          <div data-i18n="feat.hand.text">Crafted by award‑winning Kolhapuri karigars.</div>
        </div>
      </div>
      <div class="feat">
        <img width="32" height="32" src="https://cdn.jsdelivr.net/gh/tabler/tabler-icons/icons/shield-star.svg" alt="Premium" onerror="this.style.display='none'"/>
        <div>
          <b data-i18n="feat.premium.title">Premium Leather</b>
          <div data-i18n="feat.premium.text">Vegetable‑tanned, breathable and durable.</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Products Preview -->
  <section id="products" class="container section">
    <h2 data-i18n="products.h2">Featured Collection</h2>
    <div class="cards">
      <article class="card">
        <img src="https://via.placeholder.com/640x640?text=Classic+Gold" alt="Classic Gold Kolhapuri"/>
        <div class="meta">
          <div><b data-i18n="p1.name">Classic Kolhapuri — Royal Gold</b></div>
          <div class="price">$1500</div>
        </div>
      </article>
      <article class="card">
        <img src="https://via.placeholder.com/640x640?text=Vintage+Leather" alt="Vintage Leather Kolhapuri"/>
        <div class="meta">
          <div><b data-i18n="p2.name">Vintage Leather — Maharaja Brown</b></div>
          <div class="price">$1600</div>
        </div>
      </article>
      <article class="card">
        <img src="https://via.placeholder.com/640x640?text=Pearl+Edition" alt="Pearl Edition Kolhapuri"/>
        <div class="meta">
          <div><b data-i18n="p3.name">Pearl Edition — Shahi White</b></div>
          <div class="price">$1700</div>
        </div>
      </article>
    </div>
  </section>

  <!-- Care & Warning (video) -->
  <section id="care" class="container section">
    <h2 data-i18n="care.h2">How to Use & Care</h2>
    <div class="video-wrap">
      <iframe src="https://www.youtube.com/embed/5qap5aO4i9A" title="Care & Use"></iframe>
      <div class="note" data-i18n="care.note">Tip: Keep away from water for longer life. Apply natural wax occasionally.</div>
    </div>
  </section>

  <!-- Contact / CTA -->
  <section id="contact" class="container section">
    <h2 data-i18n="contact.h2">Talk to our Royal Concierge</h2>
    <p data-i18n="contact.sub">Custom sizes, gifting, bulk and VIP orders. We’ll craft it for you.</p>
    <a class="btn primary" href="mailto:paytankolhapuri@gmail.com" data-i18n="contact.btn">Email Us</a>
  </section>

  <footer>
    <div class="container">
      <div style="display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap">
        <div>
          <b>Paytan Kolhapuri</b><br/>
          <small data-i18n="foot.tag">Handmade in Kolhapur • Since Generations</small>
        </div>
        <div>
          <small>© <span id="y"></span> Paytan Kolhapuri. <span data-i18n="foot.rights">All rights reserved.</span></small>
        </div>
      </div>
    </div>
  </footer>

  <script>
    // Simple i18n (EN/MR/HI). Add more later easily.
    const T = {
      en:{
        "top.welcome":"Welcome to Paytan Kolhapuri — Royal Handcrafted Footwear",
        "brand.tag":"Handmade • Royal • Authentic",
        "nav.products":"Products",
        "nav.care":"Care & Use",
        "nav.contact":"Contact",
        "hero.badge":"ROYAL • LIMITED • HANDCRAFTED",
        "hero.h1":"Kolhapuri, Reimagined for Royals",
        "hero.sub":"Each pair is hand‑stitched in Kolhapur by master artisans. Premium leather, royal finish, timeless comfort.",
        "hero.caption":"Handcrafted in small batches • Premium vegetable-tanned leather",
        "cta.shop":"Shop Collection",
        "cta.story":"Our Story",
        "feat.royal.title":"Royal Finish","feat.royal.text":"Signature gold accents and heritage motifs.",
        "feat.hand.title":"100% Handmade","feat.hand.text":"Crafted by award‑winning Kolhapuri karigars.",
        "feat.premium.title":"Premium Leather","feat.premium.text":"Vegetable‑tanned, breathable and durable.",
        "products.h2":"Featured Collection",
        "p1.name":"Classic Kolhapuri — Royal Gold",
        "p2.name":"Vintage Leather — Maharaja Brown",
        "p3.name":"Pearl Edition — Shahi White",
        "care.h2":"How to Use & Care",
        "care.note":"Tip: Keep away from water for longer life. Apply natural wax occasionally.",
        "contact.h2":"Talk to our Royal Concierge",
        "contact.sub":"Custom sizes, gifting, bulk and VIP orders. We’ll craft it for you.",
        "contact.btn":"Email Us",
        "foot.tag":"Handmade in Kolhapur • Since Generations",
        "foot.rights":"All rights reserved."
      },
      mr:{
        "top.welcome":"पायतण कोल्हापुरी मध्ये आपले स्वागत — राजेशाही हाताने बनवलेली पादत्राणे",
        "brand.tag":"हाताने बनलेले • राजेशाही • अस्सल",
        "nav.products":"उत्पादने",
        "nav.care":"काळजी व वापर",
        "nav.contact":"संपर्क",
        "hero.badge":"ROYAL • LIMITED • HANDCRAFTED",
        "hero.h1":"कोल्हापुरी — राजांसाठी नव्याने",
        "hero.sub":"प्रत्येक जोडी कोल्हापुरातील कारागिरांकडून हाताने शिवलेली. प्रीमियम लेदर, राजेशाही फिनिश आणि सर्वोत्तम आराम.",
        "hero.caption":"लहान बॅचमध्ये हाताने निर्मित • व्हेज-टँन्ड प्रीमियम लेदर",
        "cta.shop":"कलेक्शन पाहा",
        "cta.story":"आपली कहाणी",
        "feat.royal.title":"राजेशाही फिनिश","feat.royal.text":"सिग्नेचर गोल्ड अॅक्सेंट्स आणि पारंपरिक डिझाईन.",
        "feat.hand.title":"१००% हस्तनिर्मित","feat.hand.text":"पुरस्कारप्राप्त कोल्हापुरी कारागीरांनी बनवलेले.",
        "feat.premium.title":"प्रीमियम लेदर","feat.premium.text":"व्हेज-टँन्ड, श्वास घेणारे आणि टिकाऊ.",
        "products.h2":"फीचर्ड कलेक्शन",
        "p1.name":"क्लासिक कोल्हापुरी — रॉयल गोल्ड",
        "p2.name":"विंटेज लेदर — महाराजा ब्राउन",
        "p3.name":"पर्ल एडिशन — शाही व्हाईट",
        "care.h2":"वापर व काळजी",
        "care.note":"सूचना: दीर्घायुष्यासाठी पाण्यापासून दूर ठेवा. नैसर्गिक मेण अधूनमधून लावा.",
        "contact.h2":"आमच्या रॉयल कन्सिएर्जशी बोला",
        "contact.sub":"कस्टम साइज, गिफ्टिंग, बulk आणि VIP ऑर्डर्स — आम्ही तुमच्यासाठी घडवू.",
        "contact.btn":"ईमेल करा",
        "foot.tag":"Handmade in Kolhapur • Since Generations",
        "foot.rights":"सर्व हक्क राखीव."
      },
      hi:{
        "top.welcome":"पायतन कोल्हापुरी में आपका स्वागत — शाही हस्तनिर्मित फुटवेयर",
        "brand.tag":"हस्तनिर्मित • शाही • असली",
        "nav.products":"प्रोडक्ट्स",
        "nav.care":"केयर व उपयोग",
        "nav.contact":"संपर्क",
        "hero.badge":"ROYAL • LIMITED • HANDCRAFTED",
        "hero.h1":"कोल्हापुरी — शाही अंदाज़ में",
        "hero.sub":"हर जोड़ी कोल्हापुर के कारीगरों द्वारा हाथ से सिली जाती है। प्रीमियम लेदर, शाही फिनिश और बेहतरीन आराम।",
        "hero.caption":"छोटे बैच में हस्तनिर्मित • वेज-टैन्ड प्रीमियम लेदर",
        "cta.shop":"कलेक्शन देखें",
        "cta.story":"हमारी कहानी",
        "feat.royal.title":"शाही फिनिश","feat.royal.text":"सिग्नेचर गोल्ड एक्सेंट्स और विरासत मोटिफ्स।",
        "feat.hand.title":"100% हस्तनिर्मित","feat.hand.text":"पुरस्कार विजेता कोल्हापुरी कारीगरों द्वारा निर्मित।",
        "feat.premium.title":"प्रीमियम लेदर","feat.premium.text":"वेज-टैन्ड, सांस लेने योग्य और टिकाऊ।",
        "products.h2":"फीचर्ड कलेक्शन",
        "p1.name":"क्लासिक कोल्हापुरी — रॉयल गोल्ड",
        "p2.name":"विंटेज लेदर — महाराजा ब्राउन",
        "p3.name":"पर्ल एडिशन — शाही व्हाइट",
        "care.h2":"उपयोग व देखभाल",
        "care.note":"सलाह: लंबे समय तक चलने के लिए पानी से दूर रखें। समय-समय पर प्राकृतिक वैक्स लगाएँ।",
        "contact.h2":"हमारे रॉयल कांसर्ज से बात करें",
        "contact.sub":"कस्टम साइज, गिफ्टिंग, बल्क और VIP ऑर्डर्स — हम आपके लिए बनाएंगे।",
        "contact.btn":"ईमेल करें",
        "foot.tag":"Handmade in Kolhapur • Since Generations",
        "foot.rights":"सर्वाधिकार सुरक्षित।"
      }
    };

    const applyLang = (lang) => {
      const dict = T[lang] || T.en;
      document.querySelectorAll('[data-i18n]').forEach(el=>{
        const key = el.getAttribute('data-i18n');
        if(dict[key]) el.textContent = dict[key];
      });
      // Remember choice
      localStorage.setItem('lang', lang);
    };

    // Boot
    document.getElementById('y').textContent = new Date().getFullYear();
    const sel = document.getElementById('lang');
    const saved = localStorage.getItem('lang');
    sel.value = saved || (navigator.language||'en').toLowerCase().startsWith('mr') ? 'mr'
                : (navigator.language||'en').toLowerCase().startsWith('hi') ? 'hi' : 'en';
    applyLang(sel.value);
    sel.addEventListener('change', e=>applyLang(e.target.value));
  </script>
</body>
</html>
