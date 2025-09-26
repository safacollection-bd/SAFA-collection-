<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>আপনার ওয়েবসাইট — একটি স্লিক One‑page</title>
  <meta name="description" content="সহজ, দ্রুত এবং মোবাইল-ফ্রেন্ডলি ওয়ান পেজ সাইট।" />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#94a3b8;--accent:#06b6d4;--glass: rgba(255,255,255,0.04)}
    *{box-sizing:border-box}body{margin:0;font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;line-height:1.5;background:linear-gradient(180deg,#071022 0%, #071428 100%);color:#e6eef6}
    .container{max-width:1100px;margin:0 auto;padding:28px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:44px;height:44px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700}
    nav a{color:var(--muted);text-decoration:none;margin-left:14px;font-weight:600}
    .hero{display:grid;grid-template-columns:1fr 380px;gap:28px;align-items:center;margin-top:28px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:22px;border-radius:14px;box-shadow:0 6px 22px rgba(2,6,23,0.6);backdrop-filter: blur(6px)}
    h1{margin:0;font-size:28px}
    p.lead{color:var(--muted);margin-top:12px}
    .cta{display:inline-block;margin-top:16px;padding:10px 16px;border-radius:10px;background:var(--accent);color:#022; font-weight:700;text-decoration:none}
    .features{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:22px}
    .feature{padding:18px;border-radius:12px;background:var(--glass);border:1px solid rgba(255,255,255,0.03)}
    .portfolio-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:18px}
    .item{height:120px;border-radius:10px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(0,0,0,0.15));display:flex;align-items:center;justify-content:center;font-weight:700;color:var(--muted)}
    footer{margin-top:36px;padding:18px 0;color:var(--muted);text-align:center}

    /* responsive */
    @media (max-width:900px){
      .hero{grid-template-columns:1fr;}
      .features{grid-template-columns:repeat(2,1fr)}
      .portfolio-grid{grid-template-columns:repeat(2,1fr)}
      nav{display:none}
    }
    @media (max-width:520px){
      .features{grid-template-columns:1fr}
      .portfolio-grid{grid-template-columns:1fr}
      header{gap:8px}
      h1{font-size:22px}
    }

    /* simple form styles */
    form input, form textarea{width:100%;padding:10px;margin-top:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.05);background:transparent;color:inherit}
    form button{margin-top:10px;padding:10px 14px;border-radius:10px;border:none;background:var(--accent);font-weight:700}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">SA</div>
        <div>
          <div style="font-weight:800">আপনার ব্র্যান্ড</div>
          <div style="font-size:12px;color:var(--muted)">সুজল • সুন্দর • গতিশীল</div>
        </div>
      </div>
      <nav>
        <a href="#about">আমরা</a>
        <a href="#services">সেবা</a>
        <a href="#work">কাজ</a>
        <a href="#contact">যোগাযোগ</a>
      </nav>
    </header>

    <section class="hero">
      <div>
        <div class="card">
          <h1>তোমার ব্যবসা, অনলাইন — দ্রুত ও নিখুঁতভাবে</h1>
          <p class="lead">একটি সুন্দর, মোবাইল-ফ্রেন্ডলি ওয়ান-পেজ সাইট যা প্রোডাক্ট/সার্ভিস মার্কেটিং, পোর্টফোলিও, বা ল্যান্ডিং পেজ হিসেবে ব্যবহার করা যাবে।</p>
          <a class="cta" href="#contact">শুরু কর</a>

          <div class="features" style="margin-top:18px">
            <div class="feature">
              <div style="font-weight:700">রেস্পন্সিভ</div>
              <div style="font-size:13px;color:var(--muted);margin-top:8px">সব ডিভাইসে সুন্দর দেখায়</div>
            </div>
            <div class="feature">
              <div style="font-weight:700">দ্রুত লোড</div>
              <div style="font-size:13px;color:var(--muted);margin-top:8px">কম কোড, দ্রুত পারফরম্যান্স</div>
            </div>
            <div class="feature">
              <div style="font-weight:700">সহজ কাস্টমাইজেশন</div>
              <div style="font-size:13px;color:var(--muted);margin-top:8px">পাঠ্য, রঙ ও ছবি বদলাতে সহজ</div>
            </div>
          </div>
        </div>
      </div>

      <aside>
        <div class="card">
          <h3 style="margin:0">ফিচার সুন্দর প্রদর্শন</h3>
          <p style="color:var(--muted);margin-top:8px">ছবি যোগ করে পোর্টফোলিও বানান। নিচে নমুনা আইটেম আছে — বদলে নিজের ছবি দিন।</p>
          <div class="portfolio-grid">
            <div class="item">আইটেম ১</div>
            <div class="item">আইটেম ২</div>
            <div class="item">আইটেম ৩</div>
            <div class="item">আইটেম ৪</div>
            <div class="item">আইটেম ৫</div>
            <div class="item">আইটেম ৬</div>
          </div>
        </div>
      </aside>
    </section>

    <section id="about" style="margin-top:26px" class="card">
      <h2>আমাদের সম্পর্কে</h2>
      <p class="lead">আপনার গল্প বলুন — কেন আপনার প্রোডাক্ট/সার্ভিস আলাদা; এখানে একটি সংক্ষিপ্ত পরিচিতি রাখুন।</p>
    </section>

    <section id="services" style="margin-top:18px">
      <div class="card">
        <h2>সেবা</h2>
        <div style="display:flex;gap:12px;margin-top:12px;flex-wrap:wrap">
          <div style="flex:1;min-width:220px;padding:12px;background:var(--glass);border-radius:10px">ডিজাইন ও ব্র্যান্ডিং</div>
          <div style="flex:1;min-width:220px;padding:12px;background:var(--glass);border-radius:10px">ই-কমার্স লিস্টিং</div>
          <div style="flex:1;min-width:220px;padding:12px;background:var(--glass);border-radius:10px">সোশ্যাল মিডিয়া কনটেন্ট</div>
        </div>
      </div>
    </section>

    <section id="work" style="margin-top:18px" class="card">
      <h2>কাজের নমুনা</h2>
      <p style="color:var(--muted)">নিচের আইটেমগুলো পরিবর্তন করে নিজের প্রকল্পের ছবি দিয়ে পূরণ করুন।</p>
      <div class="portfolio-grid" style="margin-top:12px">
        <div class="item">প্রকল্প ১</div>
        <div class="item">প্রকল্প ২</div>
        <div class="item">প্রকল্প ৩</div>
      </div>
    </section>

    <section id="contact" style="margin-top:18px" class="card">
      <h2>যোগাযোগ</h2>
      <p style="color:var(--muted)">নিচের ফর্ম পূরণ করুন বা সরাসরি ইমেল করুন: <a href="mailto:hello@example.com" style="color:var(--accent)">hello@example.com</a></p>
      <form onsubmit="handleSubmit(event)">
        <label>নাম<input type="text" id="name" placeholder="আপনার নাম"></label>
        <label>ইমেইল<input type="email" id="email" placeholder="you@example.com"></label>
        <label>বার্তা<textarea id="message" rows="4" placeholder="আপনার বার্তা"></textarea></label>
        <button type="submit">পাঠান</button>
      </form>
    </section>

    <footer>
      © " + new Date().getFullYear() + " আপনার ব্র্যান্ড — সব অধিকার সংরক্ষিত
    </footer>
  </div>

  <script>
    // ছোট জাভাস্ক্রিপ্ট: ফর্ম ভ্যালিডেশন (ক্লায়েন্ট-সাইড)
    function handleSubmit(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();
      if(!name || !email || !message){
        alert('সব ফিল্ড সঠিকভাবে পূরণ করুন।');
        return;
      }
      // ডেমো: এখানে আপনি AJAX পাঠাতে পারবেন অথবা mailto ব্যবহার করতে পারেন
      const mailto = `mailto:hello@example.com?subject=${encodeURIComponent('ওয়েবসাইট এর মাধ্যমে বার্তা: '+name)}&body=${encodeURIComponent(message+'\n\nFrom: '+name+' <'+email+'>')}`;
      window.location.href = mailto;
    }
  </script>
</body>
</html># SAFA-collection-
