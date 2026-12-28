# Aster<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أستير | Aster — فكرة هندسية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0D1021;
      --surface: #161B33;
      --surface-2: #1D2442;
      --border: #283058;
      --text: #EEF1FF;
      --muted: #A4B0DC;
      --accent: #A7B6FF;
      --gold: #E8C56B;
      --shadow: 0 12px 30px rgba(0, 0, 0, 0.28);
    }

    html[data-theme="light"] {
      --bg: #F8F7FC;
      --surface: #FFFFFF;
      --surface-2: #F1EFF9;
      --border: #E6E3F3;
      --text: #1B1F3B;
      --muted: #5A6282;
      --accent: #5B4B8A;
      --gold: #B68924;
      --shadow: 0 10px 24px rgba(27, 31, 59, 0.06);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: "IBM Plex Sans Arabic", system-ui, sans-serif;
      background: var(--bg);
      color: var(--text);
      transition: background 0.25s ease, color 0.25s ease;
      line-height: 1.7;
    }

    .container {
      max-width: 1020px;
      margin: 0 auto;
      padding: 24px 18px 64px;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      align-items: center;
      justify-content: space-between;
      padding: 16px 20px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      box-shadow: var(--shadow);
      position: sticky;
      top: 12px;
      z-index: 10;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-mark {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      display: grid;
      place-items: center;
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--gold);
      font-size: 20px;
    }

    .brand h1 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 700;
    }

    .brand p {
      margin: 0;
      font-size: 0.82rem;
      color: var(--muted);
    }

    .actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      padding: 9px 14px;
      border-radius: 12px;
      font-size: 0.9rem;
      font-weight: 500;
      transition: transform 0.12s ease, border-color 0.2s ease, background 0.2s ease;
    }

    button:hover { border-color: var(--accent); }
    button:active { transform: scale(0.98); }

    button.primary {
      background: var(--accent);
      color: var(--bg);
      border-color: transparent;
      font-weight: 600;
    }

    .tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin: 22px 0 18px;
    }

    .tab.active {
      background: var(--accent);
      color: var(--bg);
      border-color: transparent;
      font-weight: 600;
    }

    .panel { display: none; }
    .panel.active { display: block; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 14px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
      box-shadow: var(--shadow);
    }

    .badge {
      display: inline-block;
      font-size: 0.78rem;
      color: var(--gold);
      background: var(--surface-2);
      border: 1px solid var(--border);
      padding: 2px 10px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .search-row {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }

    input, textarea {
      width: 100%;
      font-family: inherit;
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 11px 14px;
      font-size: 0.95rem;
    }

    .options {
      display: grid;
      gap: 8px;
      margin: 12px 0;
    }

    .option-btn {
      text-align: right;
      width: 100%;
    }

    .option-btn.correct { border-color: #2ea043; background: rgba(46, 160, 67, 0.14); }
    .option-btn.wrong { border-color: #f85149; background: rgba(248, 81, 73, 0.14); }

    .note {
      margin-top: 10px;
      padding: 12px 14px;
      border-radius: 12px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      font-size: 0.92rem;
      display: none;
    }

    .note.show { display: block; }

    .chat-log {
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-height: 360px;
      overflow-y: auto;
      margin-bottom: 12px;
    }

    .msg {
      padding: 12px 14px;
      border-radius: 14px;
      max-width: 85%;
      font-size: 0.93rem;
    }

    .msg.ai {
      background: var(--surface-2);
      border: 1px solid var(--border);
      align-self: flex-start;
    }

    .msg.user {
      background: var(--accent);
      color: var(--bg);
      align-self: flex-end;
      font-weight: 500;
    }

    .svg-box {
      display: grid;
      place-items: center;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px;
      margin: 12px 0;
    }

    .muted { color: var(--muted); font-size: 0.9rem; }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="brand-mark">✦</div>
        <div>
          <h1>أستير | Aster</h1>
          <p>فكرة هندسية — تدريب قدرات مجاني</p>
        </div>
      </div>
      <div class="actions">
        <button id="themeBtn" type="button">وضع صباحي ☀️</button>
      </div>
    </header>

    <nav class="tabs" aria-label="أقسام الموقع">
      <button class="tab active" data-tab="laws">القوانين</button>
      <button class="tab" data-tab="collections">المفكر والمنصف</button>
      <button class="tab" data-tab="bank">بنك الأسئلة</button>
      <button class="tab" data-tab="ai">المساعد الذكي</button>
    </nav>

    <!-- القوانين -->
    <section id="laws" class="panel active">
      <div class="search-row">
        <input id="lawSearch" type="search" placeholder="ابحثي عن قانون (مثل: مثلث، دائرة، مساحة)..." />
      </div>
      <div id="lawsGrid" class="grid"></div>
    </section>

    <!-- المفكر والمنصف -->
    <section id="collections" class="panel">
      <div class="actions" style="margin-bottom: 14px;">
        <button class="filter-btn primary" data-source="all">الكل</button>
        <button class="filter-btn" data-source="المفكر">المفكر</button>
        <button class="filter-btn" data-source="المنصف">المنصف</button>
      </div>
      <div id="collectionsList" class="grid"></div>
    </section>

    <!-- بنك الأسئلة -->
    <section id="bank" class="panel">
      <div id="bankCard" class="card"></div>
    </section>

    <!-- المساعد الذكي -->
    <section id="ai" class="panel">
      <div class="card">
        <span class="badge">مساعد أستير</span>
        <p class="muted">
          ملاحظة: في النسخة المنشورة سنربطه بـ Cloudflare Worker لحماية مفتاح الـ API. هنا يعطيك تلميحات محلية تجريبية حتى نربطه.
        </p>
        <div id="chatLog" class="chat-log">
          <div class="msg ai">أهلاً يا وسن! اكتبي سؤالك الهندسي أو اطلبي تلميحاً قبل الحل.</div>
        </div>
        <div style="display: flex; gap: 8px;">
          <input id="chatInput" type="text" placeholder="مثال: كيف أوجد زاوية مجهولة في مثلث؟" />
          <button id="sendBtn" class="primary" type="button">إرسال</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "aster_state_v1";
    const state = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{"theme":"dark","mistakes":[]}');

    const htmlEl = document.documentElement;
    const themeBtn = document.getElementById("themeBtn");

    function applyTheme(theme) {
      htmlEl.setAttribute("data-theme", theme);
      themeBtn.textContent = theme === "dark" ? "وضع صباحي ☀️" : "وضع ليلي 🌙";
      state.theme = theme;
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }
    applyTheme(state.theme);

    themeBtn.addEventListener("click", () => {
      applyTheme(htmlEl.getAttribute("data-theme") === "dark" ? "light" : "dark");
    });

    // التبويبات
    document.querySelectorAll(".tab").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab").forEach(b => b.classList.remove("active"));
        document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      });
    });

    // بيانات أولية (نستبدلها بمحتواك)
    const laws = [
      { title: "مساحة المثلث", topic: "المثلثات", formula: "½ × القاعدة × الارتفاع", note: "الارتفاع يكون عمودياً على القاعدة." },
      { title: "مساحة الدائرة", topic: "الدائرة", formula: "ط × نق²", note: "نق هو نصف القطر." },
      { title: "مجموع زوايا المثلث", topic: "الزوايا", formula: "180°", note: "في الهندسة الإقليدية." }
    ];

    const collections = [
      {
        id: "m1",
        source: "المفكر",
        question: "مثلث قائم الزاوية طولا ضلعي القائمة فيه 6 سم و8 سم، ما طول الوتر؟",
        hint: "استخدمي نظرية فيثاغورس: أ² + ب² = جـ².",
        solution: "√(36 + 64) = √100 = 10 سم."
      },
      {
        id: "n1",
        source: "المنصف",
        question: "دائرة نصف قطرها 7 سم، ما مساحتها بدلالة ط؟",
        hint: "ربّعي نصف القطر أولاً.",
        solution: "7² × ط = 49ط سم²."
      }
    ];

    const bankQuestions = [
      {
        id: "b1",
        question: "في الشكل المقابل، إذا كانت الزاويتان متكاملتان وإحداهما 65°، فما قياس الأخرى؟",
        options: ["25°", "115°", "125°", "35°"],
        answer: 1,
        hint: "الزاويتان المتكاملتان مجموعهما 180°.",
        svg: `<svg width="220" height="80" viewBox="0 0 220 80">
          <line x1="20" y1="65" x2="200" y2="65" stroke="currentColor" stroke-width="3"/>
          <line x1="110" y1="65" x2="165" y2="18" stroke="currentColor" stroke-width="3"/>
          <text x="130" y="56" fill="currentColor" font-size="13">65°</text>
          <text x="72" y="56" fill="currentColor" font-size="13">س°</text>
        </svg>`
      }
    ];

    // عرض القوانين
    const lawsGrid = document.getElementById("lawsGrid");
    const lawSearch = document.getElementById("lawSearch");
    function renderLaws(q = "") {
      const term = q.trim();
      const filtered = laws.filter(l => !term || l.title.includes(term) || l.topic.includes(term) || l.formula.includes(term));
      lawsGrid.innerHTML = filtered.map(l => `
        <article class="card">
          <span class="badge">${l.topic}</span>
          <h3 style="margin:0 0 6px;">${l.title}</h3>
          <div style="font-size:1.1rem;font-weight:700;color:var(--accent);">${l.formula}</div>
          <p class="muted" style="margin:8px 0 0;">${l.note}</p>
        </article>
      `).join("") || `<p class="muted">لا توجد قوانين مطابقة.</p>`;
    }
    renderLaws();
    lawSearch.addEventListener("input", e => renderLaws(e.target.value));

    // عرض التجميعات
    const collectionsList = document.getElementById("collectionsList");
    function renderCollections(source = "all") {
      const items = source === "all" ? collections : collections.filter(c => c.source === source);
      collectionsList.innerHTML = items.map(c => `
        <article class="card">
          <span class="badge">${c.source}</span>
          <p style="margin:0 0 10px;font-weight:600;">${c.question}</p>
          <div class="actions">
            <button type="button" onclick="toggleNote('h_${c.id}')">تلميح</button>
            <button type="button" onclick="toggleNote('s_${c.id}')">الحل</button>
          </div>
          <div id="h_${c.id}" class="note">💡 ${c.hint}</div>
          <div id="s_${c.id}" class="note">✅ ${c.solution}</div>
        </article>
      `).join("");
    }
    window.toggleNote = id => document.getElementById(id).classList.toggle("show");
    renderCollections();

    document.querySelectorAll(".filter-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".filter-btn").forEach(b => b.classList.remove("primary"));
        btn.classList.add("primary");
        renderCollections(btn.dataset.source);
      });
    });

    // بنك الأسئلة
    const bankCard = document.getElementById("bankCard");
    let bankIdx = 0;
    function renderBank() {
      const q = bankQuestions[bankIdx];
      bankCard.innerHTML = `
        <span class="badge">سؤال ${bankIdx + 1} من ${bankQuestions.length}</span>
        <h3 style="margin:0 0 8px;">${q.question}</h3>
        <div class="svg-box" style="color:var(--accent);">${q.svg || ""}</div>
        <div class="options">
          ${q.options.map((opt, i) => `<button class="option-btn" type="button" onclick="checkAns(${i})">${opt}</button>`).join("")}
        </div>
        <div class="actions">
          <button type="button" onclick="toggleNote('bankHint')">تلميح</button>
          <button type="button" onclick="nextBank()">السؤال التالي</button>
        </div>
        <div id="bankHint" class="note">💡 ${q.hint}</div>
        <div id="bankFeedback" class="note"></div>
      `;
    }
    window.checkAns = i => {
      const q = bankQuestions[bankIdx];
      const btns = bankCard.querySelectorAll(".option-btn");
      const fb = document.getElementById("bankFeedback");
      btns.forEach((b, idx) => {
        b.disabled = true;
        if (idx === q.answer) b.classList.add("correct");
        if (idx === i && i !== q.answer) b.classList.add("wrong");
      });
      fb.classList.add("show");
      fb.textContent = i === q.answer ? "ممتاز! إجابة صحيحة." : "قريبة — راجعي التلميح وحاولي في السؤال التالي.";
    };
    window.nextBank = () => {
      bankIdx = (bankIdx + 1) % bankQuestions.length;
      renderBank();
    };
    renderBank();

    // مساعد ذكي تجريبي
    const chatLog = document.getElementById("chatLog");
    const chatInput = document.getElementById("chatInput");
    function sendMsg() {
      const text = chatInput.value.trim();
      if (!text) return;
      chatLog.innerHTML += `<div class="msg user">${text}</div>`;
      chatInput.value = "";
      const reply = text.includes("مثلث")
        ? "تلميح: ابدئي بالتحقق من نوع المثلث (قائم، متطابق الضلعين، أم مجموع زواياه 180°)."
        : "تلميح: حددي المعطيات أولاً ثم اكتبي القانون المناسب قبل أي تعويض رقمي.";
      chatLog.innerHTML += `<div class="msg ai">${reply}</div>`;
      chatLog.scrollTop = chatLog.scrollHeight;
    }
    document.getElementById("sendBtn").addEventListener("click", sendMsg);
    chatInput.addEventListener("keydown", e => { if (e.key === "Enter") sendMsg(); });
  </script>
</body>
</html>
