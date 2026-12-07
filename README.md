# hikayat-jeddah
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>حكاية جدة | Jeddah's Tale</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #FAF6F0;
      --surface: #FFFFFF;
      --surface-soft: #F4EFE6;
      --primary: #5D3A24;
      --primary-dark: #3E2516;
      --accent: #C89B3C;
      --accent-light: #F4D58D;
      --sea: #1A5F7A;
      --text: #2A1E17;
      --muted: #6E5D52;
      --border: #E8DEC8;
      --shadow: 0 12px 30px rgba(93, 58, 36, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Tajawal', 'Plus Jakarta Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.75;
      -webkit-font-smoothing: antialiased;
    }

    header {
      background: rgba(250, 246, 240, 0.94);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
      padding: 0.9rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
    }

    .logo {
      font-family: 'Amiri', serif;
      font-size: 1.85rem;
      font-weight: 700;
      color: var(--primary);
      display: flex;
      align-items: center;
      gap: 0.45rem;
      text-decoration: none;
    }

    .logo span {
      color: var(--accent);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 0.7rem;
    }

    .lang-btn {
      background: var(--primary);
      color: #FFFFFF;
      border: none;
      padding: 0.55rem 1.25rem;
      border-radius: 50px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .lang-btn:hover {
      background: var(--accent);
      color: var(--primary-dark);
      transform: translateY(-1px);
    }

    .hero {
      background: linear-gradient(135deg, #3E2516 0%, #5D3A24 58%, #1A5F7A 100%);
      color: #FFFFFF;
      padding: 4.5rem 5% 3.5rem;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: radial-gradient(rgba(244, 213, 141, 0.14) 1px, transparent 1px);
      background-size: 26px 26px;
      pointer-events: none;
    }

    .hero-inner {
      position: relative;
      z-index: 1;
      max-width: 860px;
      margin: 0 auto;
    }

    .badge {
      display: inline-block;
      background: rgba(200, 155, 60, 0.22);
      border: 1px solid var(--accent);
      color: var(--accent-light);
      padding: 0.38rem 1.1rem;
      border-radius: 50px;
      font-size: 0.9rem;
      font-weight: 600;
      margin-bottom: 1.1rem;
    }

    .hero h1 {
      font-family: 'Amiri', serif;
      font-size: clamp(2.2rem, 5vw, 3.8rem);
      line-height: 1.25;
      margin-bottom: 1rem;
    }

    .hero p {
      max-width: 700px;
      margin: 0 auto 2rem;
      color: #F2E9DF;
      font-size: 1.1rem;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, minmax(120px, 1fr));
      gap: 1.2rem;
      max-width: 720px;
      margin: 2rem auto 0;
      padding-top: 2rem;
      border-top: 1px solid rgba(255, 255, 255, 0.18);
    }

    .stat-item h3 {
      color: var(--accent-light);
      font-size: 1.8rem;
      font-weight: 800;
    }

    .stat-item span {
      font-size: 0.92rem;
      color: #EAE0D5;
    }

    .container {
      max-width: 1220px;
      margin: 0 auto;
      padding: 3rem 5%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 2rem;
    }

    .section-title h2 {
      font-family: 'Amiri', serif;
      font-size: clamp(1.9rem, 3.5vw, 2.5rem);
      color: var(--primary);
      margin-bottom: 0.4rem;
    }

    .section-title p {
      color: var(--muted);
      font-size: 1rem;
    }

    .filters {
      display: flex;
      justify-content: center;
      gap: 0.65rem;
      flex-wrap: wrap;
      margin-bottom: 2.2rem;
    }

    .filter-btn {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 0.55rem 1.25rem;
      border-radius: 50px;
      cursor: pointer;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--primary);
      transition: all 0.2s ease;
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--primary);
      color: #FFFFFF;
      border-color: var(--primary);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(275px, 1fr));
      gap: 1.7rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      overflow: hidden;
      box-shadow: var(--shadow);
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      display: flex;
      flex-direction: column;
    }

    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 16px 34px rgba(93, 58, 36, 0.13);
    }

    .card-img {
      height: 205px;
      width: 100%;
      object-fit: cover;
      background: #E8DEC8;
      display: block;
    }

    .card-body {
      padding: 1.35rem;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .tag {
      font-size: 0.82rem;
      color: var(--sea);
      font-weight: 700;
      margin-bottom: 0.35rem;
      display: block;
    }

    .card h3 {
      font-family: 'Amiri', serif;
      font-size: 1.45rem;
      color: var(--primary);
      margin-bottom: 0.5rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 1.2rem;
      flex: 1;
    }

    .card-actions {
      display: flex;
      gap: 0.6rem;
    }

    .btn-primary {
      flex: 1;
      background: var(--primary);
      color: #FFFFFF;
      border: none;
      padding: 0.7rem 1rem;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-sea {
      background: var(--sea);
      color: #FFFFFF;
      border: none;
      padding: 0.75rem 1.2rem;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: opacity 0.2s ease;
    }

    .btn-sea:hover {
      opacity: 0.92;
    }

    .modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(24, 14, 8, 0.68);
      z-index: 200;
      align-items: center;
      justify-content: center;
      padding: 1rem;
    }

    .modal.open {
      display: flex;
    }

    .modal-box {
      background: var(--surface);
      max-width: 660px;
      width: 100%;
      border-radius: 22px;
      padding: 2rem;
      max-height: 86vh;
      overflow-y: auto;
      position: relative;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
    }

    .close-btn {
      position: absolute;
      top: 1.1rem;
      left: 1.1rem;
      background: var(--surface-soft);
      color: var(--text);
      border: 1px solid var(--border);
      width: 36px;
      height: 36px;
      border-radius: 50%;
      font-size: 1.15rem;
      font-weight: 700;
      cursor: pointer;
    }

    [dir="ltr"] .close-btn {
      left: auto;
      right: 1.1rem;
    }

    .story-text {
      background: var(--bg);
      padding: 1.3rem;
      border-radius: 14px;
      border-right: 4px solid var(--accent);
      margin: 1rem 0;
      font-size: 1.05rem;
      color: var(--text);
    }

    [dir="ltr"] .story-text {
      border-right: none;
      border-left: 4px solid var(--accent);
    }

    .modal-info {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 1.3rem;
    }

    .modal-controls {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .hakawati-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 2.2rem 1.5rem;
      margin-top: 3.5rem;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .hakawati-box h2 {
      font-family: 'Amiri', serif;
      font-size: 2rem;
      color: var(--primary);
      margin-bottom: 0.4rem;
    }

    .hakawati-box p {
      color: var(--muted);
    }

    .chat-chips {
      display: flex;
      gap: 0.65rem;
      justify-content: center;
      flex-wrap: wrap;
      margin: 1.2rem 0;
    }

    .chip {
      background: var(--bg);
      border: 1px solid var(--accent);
      padding: 0.55rem 1.1rem;
      border-radius: 50px;
      cursor: pointer;
      font-family: inherit;
      font-size: 0.92rem;
      color: var(--primary);
      font-weight: 700;
      transition: all 0.2s ease;
    }

    .chip:hover {
      background: var(--accent);
      color: var(--primary-dark);
    }

    .chat-reply {
      background: var(--surface-soft);
      padding: 1.1rem 1.3rem;
      border-radius: 14px;
      max-width: 680px;
      margin: 1rem auto 0;
      color: var(--primary-dark);
      font-weight: 600;
      font-size: 1rem;
      border: 1px solid var(--border);
    }

    footer {
      background: var(--primary-dark);
      color: #EAE0D5;
      text-align: center;
      padding: 2rem 5%;
      margin-top: 4rem;
      font-size: 0.95rem;
    }

    @media (max-width: 600px) {
      .stats {
        grid-template-columns: 1fr;
        gap: 0.9rem;
      }
      .modal-box {
        padding: 1.5rem 1.2rem;
      }
    }
  </style>
</head>
<body>

<header>
  <a href="#" class="logo">حكاية <span>جدة</span></a>
  <div class="nav-actions">
    <button class="lang-btn" onclick="toggleLang()" id="langBtn">English</button>
  </div>
</header>

<section class="hero">
  <div class="hero-inner">
    <div class="badge" id="badgeText">منصة التراث الحجازي الرقمية • اليونسكو 2014</div>
    <h1 id="heroTitle">لكل حجر في البلد.. حكاية تُروى</h1>
    <p id="heroSub">اكتشف أسرار جدة التاريخية، وتجول بين رواشينها العتيقة وأسواقها النابضة بالحياة مع قصص تروي ذاكرة المكان.</p>
    <div class="stats">
      <div class="stat-item">
        <h3>+650</h3>
        <span id="stat1">مبنى تراثي تاريخي</span>
      </div>
      <div class="stat-item">
        <h3>2014</h3>
        <span id="stat2">تسجيلها في اليونسكو</span>
      </div>
      <div class="stat-item">
        <h3>4</h3>
        <span id="stat3">حارات تاريخية عريقة</span>
      </div>
    </div>
  </div>
</section>

<div class="container">
  <div class="section-title">
    <h2 id="landmarksTitle">معالم جدة التاريخية وحكاياتها</h2>
    <p id="landmarksSub">اختر تصنيفاً أو افتح أي معلم لقراءة حكايته والاستماع إلى الراوي</p>
  </div>

  <div class="filters" id="filters">
    <button class="filter-btn active" onclick="filterItems('all', this)" data-ar="الكل" data-en="All">الكل</button>
    <button class="filter-btn" onclick="filterItems('palace', this)" data-ar="بيوت تاريخية" data-en="Historic Houses">بيوت تاريخية</button>
    <button class="filter-btn" onclick="filterItems('gate', this)" data-ar="بوابات وأسواق" data-en="Gates & Souqs">بوابات وأسواق</button>
    <button class="filter-btn" onclick="filterItems('mosque', this)" data-ar="مساجد وحارات" data-en="Mosques & Quarters">مساجد وحارات</button>
  </div>

  <div class="grid" id="cardsGrid"></div>

  <div class="hakawati-box">
    <h2 id="hakawatiTitle">🎙️ اسأل الحكواتي (مرشدك الذكي)</h2>
    <p id="hakawatiSub">اختر سؤالاً ليروي لك الحكواتي أسرار جدة التاريخية:</p>
    <div class="chat-chips">
      <button class="chip" onclick="askHakawati('time')" id="q1">ما هو أفضل وقت لزيارة البلد؟</button>
      <button class="chip" onclick="askHakawati('roshan')" id="q2">ما سر الرواشين الخشبية؟</button>
      <button class="chip" onclick="askHakawati('tour')" id="q3">اقترح لي مسار جولة سريعة</button>
    </div>
    <div class="chat-reply" id="chatReply">أهلاً بك في رحاب جدة التاريخية! اضغط على أي سؤال بالأعلى لأحدثك عن تاريخها.</div>
  </div>
</div>

<div class="modal" id="storyModal" onclick="if (event.target === this) closeModal()">
  <div class="modal-box">
    <button class="close-btn" onclick="closeModal()" aria-label="Close">✕</button>
    <span class="tag" id="mTag"></span>
    <h2 id="mTitle" style="font-family:'Amiri',serif; color:var(--primary); font-size:1.75rem; margin-bottom:0.4rem;"></h2>
    <div class="story-text" id="mStory"></div>
    <p class="modal-info" id="mInfo"></p>
    <div class="modal-controls">
      <button class="btn-sea" onclick="speakStory()" id="speakBtn">🔊 استمع للحكاية بصوت الراوي</button>
      <button class="btn-primary" onclick="stopSpeech()" id="stopBtn">⏹ إيقاف الصوت</button>
    </div>
  </div>
</div>

<footer>
  <p id="footerText">مشروع حكاية جدة — منصة رقمية لإثراء تجربة السائح في جدة التاريخية</p>
</footer>

<script>
  let lang = 'ar';
  let currentFilter = 'all';
  let activeStoryText = '';

  const fallbackImg = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(
    "<svg xmlns='http://www.w3.org/2000/svg' width='600' height='400' viewBox='0 0 600 400'>" +
    "<rect width='600' height='400' fill='#5D3A24'/>" +
    "<rect x='190' y='70' width='220' height='260' rx='16' fill='#C89B3C' fill-opacity='0.22' stroke='#F4D58D' stroke-width='3'/>" +
    "<text x='300' y='192' font-family='sans-serif' font-size='30' fill='#FAF6F0' text-anchor='middle'>حكاية جدة</text>" +
    "<text x='300' y='232' font-family='sans-serif' font-size='18' fill='#F4D58D' text-anchor='middle'>AL-BALAD • JEDDAH</text>" +
    "</svg>"
  );

  const landmarks = [
    {
      cat: 'palace',
      img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Nasseef_House_Jeddah.jpg/800px-Nasseef_House_Jeddah.jpg',
      ar: {
        tag: 'بيت تاريخي • 1881م',
        title: 'بيت نصيف',
        desc: 'أشهر بيوت جدة التاريخية، بُني من حجر المنقبي المرجاني واستضاف الملك عبدالعزيز.',
        story: 'في قلب حارة اليمن، يقف بيت نصيف شامخاً منذ عام 1881م. اشتُهر بسلالمه الواسعة التي كانت تسمح بصعود الجمال المحملة بالمؤن والماء إلى الطوابق العليا، وأمامه تقع الشجرة الشهيرة التي كانت لسنوات طويلة الشجرة الوحيدة في جدة.',
        info: '📍 الموقع: برحة نصيف، حارة اليمن | ⏱️ مدة الزيارة المقترحة: 30 دقيقة'
      },
      en: {
        tag: 'Historic House • 1881',
        title: 'Nasseef House',
        desc: 'The most iconic coral-stone mansion in Old Jeddah, famously hosting King Abdulaziz.',
        story: 'Standing proudly in Al-Yemen Quarter since 1881, Nasseef House is famous for its wide ramps designed for camels to carry water and supplies to the upper floors, overlooking Jeddah’s historic lone tree.',
        info: '📍 Location: Nasseef Square | ⏱️ Suggested Visit: 30 mins'
      }
    },
    {
      cat: 'gate',
      img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/3/3c/Bab_Makkah_Jeddah.jpg/800px-Bab_Makkah_Jeddah.jpg',
      ar: {
        tag: 'بوابة تاريخية • سور جدة',
        title: 'باب مكة',
        desc: 'البوابة الشرقية التاريخية لسور جدة القديم، ومنها كانت تنطلق قوافل الحجاج نحو مكة المكرمة.',
        story: 'كان باب مكة شريان الحياة لجدة؛ فمنه يخرج الحجاج قاصدين مكة المكرمة، وعبره تدخل القوافل التجارية محملة بالبضائع والتوابل. وبجانبه يقع سوق البدو الشعبي الذي لا يزال يحتفظ بعبق الماضي.',
        info: '📍 الموقع: المدخل الشرقي للبلد | ⏱️ مدة الزيارة المقترحة: 20 دقيقة'
      },
      en: {
        tag: 'Historic Gate • Old Wall',
        title: 'Bab Makkah',
        desc: 'The eastern gateway of Jeddah’s ancient wall, where pilgrim caravans departed for Makkah.',
        story: 'Bab Makkah was the lifeblood of Old Jeddah, serving as the sacred departure gate for pilgrims heading to Makkah and the bustling entrance for trade caravans.',
        info: '📍 Location: Eastern Entrance of Al-Balad | ⏱️ Suggested Visit: 20 mins'
      }
    },
    {
      cat: 'mosque',
      img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/9/9a/Al-Shafi%27i_Mosque_Jeddah.jpg/800px-Al-Shafi%27i_Mosque_Jeddah.jpg',
      ar: {
        tag: 'معلم ديني • أقدم مساجد جدة',
        title: 'مسجد الشافعي',
        desc: 'أقدم مساجد جدة التاريخية في حارة المظلوم، يتميز بمئذنته الأيوبية العتيقة.',
        story: 'بُنيت مئذنته في القرن السابع الهجري، ويتميز بتصميمه ذي الصحن المفتوح وأعمدته الرخامية والخشبية التي جُلبت عبر البحر الأحمر، ليبقى شاهداً على قرون من العلم والعبادة.',
        info: '📍 الموقع: حارة المظلوم | ⏱️ مدة الزيارة المقترحة: 20 دقيقة'
      },
      en: {
        tag: 'Historic Mosque • Oldest in Jeddah',
        title: 'Al-Shafi’i Mosque',
        desc: 'Jeddah’s oldest mosque located in Al-Mazloum Quarter, featuring a 13th-century minaret.',
        story: 'Featuring an open courtyard and historic columns brought across the Red Sea, Al-Shafi’i Mosque stands as a timeless spiritual beacon in the heart of Al-Mazloum.',
        info: '📍 Location: Al-Mazloum Quarter | ⏱️ Suggested Visit: 20 mins'
      }
    },
    {
      cat: 'gate',
      img: 'https://upload.wikimedia.org/wikipedia/commons/thumb/a/a2/Al-Balad_Jeddah_Buildings.jpg/800px-Al-Balad_Jeddah_Buildings.jpg',
      ar: {
        tag: 'سوق تراثي • قلب التجارة',
        title: 'سوق العلوي',
        desc: 'أكبر أسواق جدة التاريخية وأقدمها، يربط بين باب مكة وباب البنط البحري.',
        story: 'تحت ظلال الرواشين الخشبية العالية، تمتد دكاكين العطارة والبخور والأقمشة في سوق العلوي. هنا كان التجار يتبادلون الأخبار والبضائع القادمة من الهند واليمن والشام.',
        info: '📍 الموقع: وسط المنطقة التاريخية | ⏱️ مدة الزيارة المقترحة: 40 دقيقة'
      },
      en: {
        tag: 'Heritage Souq • Trade Heart',
        title: 'Souq Al-Alawi',
        desc: 'The oldest and largest traditional market in Jeddah, linking Bab Makkah to the port.',
        story: 'Shaded by towering wooden Roshan balconies, Souq Al-Alawi buzzes with the scents of incense, spices, and textiles traded across the Red Sea for centuries.',
        info: '📍 Location: Central Al-Balad | ⏱️ Suggested Visit: 40 mins'
      }
    }
  ];

  function renderCards() {
    const grid = document.getElementById('cardsGrid');
    grid.innerHTML = '';

    landmarks
      .map((item, idx) => ({ item, idx }))
      .filter(({ item }) => currentFilter === 'all' || item.cat === currentFilter)
      .forEach(({ item, idx }) => {
        const d = item[lang];
        const card = document.createElement('article');
        card.className = 'card';

        const img = document.createElement('img');
        img.className = 'card-img';
        img.src = item.img;
        img.alt = d.title;
        img.loading = 'lazy';
        img.onerror = function () {
          this.onerror = null;
          this.src = fallbackImg;
        };

        const body = document.createElement('div');
        body.className = 'card-body';

        const tag = document.createElement('span');
        tag.className = 'tag';
        tag.textContent = d.tag;

        const title = document.createElement('h3');
        title.textContent = d.title;

        const desc = document.createElement('p');
        desc.textContent = d.desc;

        const actions = document.createElement('div');
        actions.className = 'card-actions';

        const btn = document.createElement('button');
        btn.className = 'btn-primary';
        btn.textContent = lang === 'ar' ? 'اقرأ الحكاية' : 'Read Story';
        btn.onclick = () => openStory(idx);

        actions.appendChild(btn);
        body.appendChild(tag);
        body.appendChild(title);
        body.appendChild(desc);
        body.appendChild(actions);

        card.appendChild(img);
        card.appendChild(body);
        grid.appendChild(card);
      });
  }

  function filterItems(cat, btn) {
    currentFilter = cat;
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    renderCards();
  }

  function openStory(index) {
    const d = landmarks[index][lang];
    document.getElementById('mTag').textContent = d.tag;
    document.getElementById('mTitle').textContent = d.title;
    document.getElementById('mStory').textContent = d.story;
    document.getElementById('mInfo').textContent = d.info;
    activeStoryText = `${d.title}. ${d.story}`;
    document.getElementById('storyModal').classList.add('open');
  }

  function stopSpeech() {
    if ('speechSynthesis' in window) {
      window.speechSynthesis.cancel();
    }
  }

  function closeModal() {
    stopSpeech();
    document.getElementById('storyModal').classList.remove('open');
  }

  function speakStory() {
    if (!('speechSynthesis' in window) || !activeStoryText) return;
    stopSpeech();
    const utter = new SpeechSynthesisUtterance(activeStoryText);
    utter.lang = lang === 'ar' ? 'ar-SA' : 'en-US';
    utter.rate = 0.95;
    window.speechSynthesis.speak(utter);
  }

  function askHakawati(type) {
    const replies = {
      ar: {
        time: 'أجمل وقت لزيارة جدة التاريخية هو من الساعة 4:30 عصراً وحتى 10:00 مساءً، حيث تضيء الرواشين وتعتدل نسمات البحر الأحمر.',
        roshan: 'الرواشين هي شرفات خشبية مصنوعة من خشب الساج، صُممت بذكاء لتسمح بمرور الهواء البارد وتكسر حدة الشمس وتحافظ على خصوصية أهل البيت.',
        tour: 'ابدأ جولتك من باب مكة ← مروراً بسوق العلوي ← ثم بيت نصيف وبرحته ← واختتمها عند مسجد الشافعي في حارة المظلوم.'
      },
      en: {
        time: 'The best time to visit Al-Balad is from 4:30 PM to 10:00 PM when the wooden Roshans are illuminated and the Red Sea breeze cools the alleys.',
        roshan: 'Roshans are intricate teakwood lattice balconies engineered to capture sea breezes, block harsh sunlight, and preserve family privacy.',
        tour: 'Start at Bab Makkah → walk through Souq Al-Alawi → visit Nasseef House → end at Al-Shafi’i Mosque in Al-Mazloum.'
      }
    };
    document.getElementById('chatReply').textContent = replies[lang][type];
  }

  function toggleLang() {
    stopSpeech();
    lang = lang === 'ar' ? 'en' : 'ar';
    document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
    document.documentElement.lang = lang;

    document.getElementById('langBtn').textContent = lang === 'ar' ? 'English' : 'عربي';
    document.getElementById('badgeText').textContent = lang === 'ar'
      ? 'منصة التراث الحجازي الرقمية • اليونسكو 2014'
      : 'Digital Hijazi Heritage Platform • UNESCO 2014';
    document.getElementById('heroTitle').textContent = lang === 'ar'
      ? 'لكل حجر في البلد.. حكاية تُروى'
      : 'Every Stone in Al-Balad Tells a Story';
    document.getElementById('heroSub').textContent = lang === 'ar'
      ? 'اكتشف أسرار جدة التاريخية، وتجول بين رواشينها العتيقة وأسواقها النابضة بالحياة مع قصص تروي ذاكرة المكان.'
      : 'Explore the secrets of Historic Jeddah, wandering through ancient Roshan balconies and vibrant souqs.';
    document.getElementById('stat1').textContent = lang === 'ar' ? 'مبنى تراثي تاريخي' : 'Historic Heritage Buildings';
    document.getElementById('stat2').textContent = lang === 'ar' ? 'تسجيلها في اليونسكو' : 'UNESCO World Heritage';
    document.getElementById('stat3').textContent = lang === 'ar' ? 'حارات تاريخية عريقة' : 'Ancient Quarters';
    document.getElementById('landmarksTitle').textContent = lang === 'ar'
      ? 'معالم جدة التاريخية وحكاياتها'
      : 'Historic Jeddah Landmarks & Tales';
    document.getElementById('landmarksSub').textContent = lang === 'ar'
      ? 'اختر تصنيفاً أو افتح أي معلم لقراءة حكايته والاستماع إلى الراوي'
      : 'Filter by category or open any landmark to read its tale and listen to narration';
    document.getElementById('hakawatiTitle').textContent = lang === 'ar'
      ? '🎙️ اسأل الحكواتي (مرشدك الذكي)'
      : '🎙️ Ask Al-Hakawati (Smart Guide)';
    document.getElementById('hakawatiSub').textContent = lang === 'ar'
      ? 'اختر سؤالاً ليروي لك الحكواتي أسرار جدة التاريخية:'
      : 'Pick a question to uncover the secrets of Old Jeddah:';
    document.getElementById('q1').textContent = lang === 'ar'
      ? 'ما هو أفضل وقت لزيارة البلد؟'
      : 'Best time to visit Al-Balad?';
    document.getElementById('q2').textContent = lang === 'ar'
      ? 'ما سر الرواشين الخشبية؟'
      : 'What is the secret of Roshan?';
    document.getElementById('q3').textContent = lang === 'ar'
      ? 'اقترح لي مسار جولة سريعة'
      : 'Suggest a quick walking tour';
    document.getElementById('speakBtn').textContent = lang === 'ar'
      ? '🔊 استمع للحكاية بصوت الراوي'
      : '🔊 Listen to the Story';
    document.getElementById('stopBtn').textContent = lang === 'ar'
      ? '⏹ إيقاف الصوت'
      : '⏹ Stop Audio';
    document.getElementById('footerText').textContent = lang === 'ar'
      ? 'مشروع حكاية جدة — منصة رقمية لإثراء تجربة السائح في جدة التاريخية'
      : 'Jeddah’s Tale Project — Enriching the Tourist Experience in Historic Jeddah';

    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.textContent = btn.dataset[lang];
    });

    renderCards();
  }

  renderCards();
</script>
</body>
</html>
