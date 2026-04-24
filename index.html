<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تحدّيات — التحديات اليومية</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #13131a;
    --surface2: #1c1c26;
    --border: #2a2a38;
    --accent: #7c6af7;
    --accent2: #e8612a;
    --green: #22c55e;
    --text: #f0eff8;
    --muted: #6b6a7e;
    --muted2: #9998b0;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Animated background */
  body::before {
    content: '';
    position: fixed;
    top: -30%;
    right: -20%;
    width: 600px;
    height: 600px;
    background: radial-gradient(circle, rgba(124,106,247,0.08) 0%, transparent 70%);
    pointer-events: none;
    z-index: 0;
    animation: float 8s ease-in-out infinite;
  }
  body::after {
    content: '';
    position: fixed;
    bottom: -20%;
    left: -10%;
    width: 500px;
    height: 500px;
    background: radial-gradient(circle, rgba(232,97,42,0.06) 0%, transparent 70%);
    pointer-events: none;
    z-index: 0;
    animation: float 10s ease-in-out infinite reverse;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(30px); }
  }

  /* Layout */
  .app {
    position: relative;
    z-index: 1;
    max-width: 900px;
    margin: 0 auto;
    padding: 0 20px 60px;
  }

  /* Top bar */
  .topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 24px 0 32px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 32px;
  }

  .logo {
    font-family: 'Space Mono', monospace;
    font-size: 22px;
    color: var(--accent);
    letter-spacing: -1px;
  }

  .logo span {
    color: var(--accent2);
  }

  .date-badge {
    font-size: 13px;
    color: var(--muted2);
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 6px 14px;
    border-radius: 20px;
    font-family: 'Space Mono', monospace;
  }

  /* Tabs */
  .tabs {
    display: flex;
    gap: 4px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 4px;
    margin-bottom: 28px;
  }

  .tab {
    flex: 1;
    padding: 10px;
    border: none;
    background: none;
    color: var(--muted2);
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    font-size: 14px;
    cursor: pointer;
    border-radius: 8px;
    transition: all 0.2s;
  }

  .tab:hover { color: var(--text); background: var(--surface2); }

  .tab.active {
    background: var(--accent);
    color: white;
    font-weight: 600;
  }

  /* Stats row */
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
    margin-bottom: 28px;
  }

  .stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    text-align: center;
    transition: border-color 0.2s;
  }

  .stat-card:hover { border-color: var(--accent); }

  .stat-num {
    font-size: 26px;
    font-weight: 700;
    color: var(--text);
    font-family: 'Space Mono', monospace;
  }

  .stat-num.green { color: var(--green); }
  .stat-num.purple { color: var(--accent); }

  .stat-lbl {
    font-size: 12px;
    color: var(--muted);
    margin-top: 4px;
  }

  /* Section title */
  .section-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px;
  }

  .section-title {
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--muted);
  }

  /* Challenge cards */
  .challenges-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 20px;
  }

  .ch-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px 18px;
    display: flex;
    align-items: center;
    gap: 14px;
    transition: all 0.2s;
    cursor: default;
  }

  .ch-card:hover { border-color: var(--border); transform: translateX(-2px); }

  .ch-card.done {
    opacity: 0.5;
  }

  .ch-card.done .ch-title { text-decoration: line-through; }

  .check-btn {
    width: 30px;
    height: 30px;
    border-radius: 50%;
    border: 2px solid var(--border);
    background: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 14px;
    transition: all 0.2s;
    flex-shrink: 0;
    color: transparent;
  }

  .check-btn:hover { border-color: var(--green); }
  .check-btn.checked {
    background: var(--green);
    border-color: var(--green);
    color: white;
  }

  .ch-info { flex: 1; }

  .ch-title {
    font-size: 15px;
    font-weight: 500;
    color: var(--text);
    margin-bottom: 4px;
  }

  .ch-meta {
    font-size: 12px;
    color: var(--muted);
    display: flex;
    gap: 10px;
    align-items: center;
  }

  .cat-tag {
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 11px;
    font-weight: 600;
  }

  .cat-صحة { background: rgba(34,197,94,0.1); color: #22c55e; }
  .cat-إنتاجية { background: rgba(124,106,247,0.15); color: #a799ff; }
  .cat-تعلم { background: rgba(232,97,42,0.12); color: #f07a4a; }
  .cat-تأمل { background: rgba(56,189,248,0.1); color: #38bdf8; }

  .pts-badge {
    font-family: 'Space Mono', monospace;
    font-size: 12px;
    color: var(--accent);
    font-weight: 700;
  }

  .streak-pill {
    font-size: 11px;
    color: var(--muted2);
    background: var(--surface2);
    border: 1px solid var(--border);
    padding: 3px 8px;
    border-radius: 20px;
  }

  .del-btn {
    background: none;
    border: none;
    color: var(--muted);
    cursor: pointer;
    font-size: 16px;
    padding: 4px;
    transition: color 0.2s;
    line-height: 1;
  }
  .del-btn:hover { color: #ef4444; }

  /* Progress bar */
  .progress-wrap {
    background: var(--surface2);
    border-radius: 4px;
    height: 4px;
    margin-bottom: 28px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    border-radius: 4px;
    transition: width 0.4s ease;
  }

  /* Add challenge form */
  .add-form {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 24px;
  }

  .form-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
    margin-bottom: 14px;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .form-group label {
    font-size: 12px;
    color: var(--muted2);
    font-weight: 500;
    letter-spacing: 0.05em;
  }

  .form-group input,
  .form-group select {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px 14px;
    color: var(--text);
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    font-size: 14px;
    outline: none;
    transition: border-color 0.2s;
  }

  .form-group input:focus,
  .form-group select:focus {
    border-color: var(--accent);
  }

  .form-group input::placeholder { color: var(--muted); }

  .form-group select option { background: var(--surface2); }

  .submit-btn {
    width: 100%;
    padding: 13px;
    background: var(--accent);
    border: none;
    border-radius: 10px;
    color: white;
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    letter-spacing: 0.03em;
  }

  .submit-btn:hover { background: #6b5be0; transform: translateY(-1px); }
  .submit-btn:active { transform: translateY(0); }

  /* Leaderboard */
  .lb-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 28px;
  }

  .lb-row {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 14px 18px;
    display: flex;
    align-items: center;
    gap: 14px;
    transition: border-color 0.2s;
  }

  .lb-row:hover { border-color: var(--border); }
  .lb-row.first { border-color: rgba(232,174,42,0.4); }

  .lb-rank {
    font-family: 'Space Mono', monospace;
    font-size: 15px;
    font-weight: 700;
    color: var(--muted);
    width: 28px;
    text-align: center;
  }

  .lb-rank.gold { color: #e8ae2a; }
  .lb-rank.silver { color: #9ca3af; }
  .lb-rank.bronze { color: #b87333; }

  .avatar {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
    font-weight: 700;
    flex-shrink: 0;
  }

  .av-purple { background: rgba(124,106,247,0.2); color: #a799ff; }
  .av-orange { background: rgba(232,97,42,0.2); color: #f07a4a; }
  .av-green { background: rgba(34,197,94,0.15); color: #22c55e; }
  .av-blue { background: rgba(56,189,248,0.15); color: #38bdf8; }
  .av-pink { background: rgba(236,72,153,0.15); color: #ec4899; }

  .lb-info { flex: 1; }
  .lb-name { font-size: 14px; font-weight: 600; color: var(--text); }
  .lb-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }

  .lb-bar-wrap {
    height: 4px;
    background: var(--surface2);
    border-radius: 2px;
    margin-top: 6px;
    overflow: hidden;
  }

  .lb-bar { height: 100%; border-radius: 2px; background: var(--accent); }

  .lb-pts {
    font-family: 'Space Mono', monospace;
    font-size: 16px;
    font-weight: 700;
    color: var(--text);
    white-space: nowrap;
  }

  /* Add member section */
  .member-form {
    display: flex;
    gap: 10px;
    margin-bottom: 16px;
  }

  .member-form input { flex: 1; }

  .icon-btn {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px 16px;
    color: var(--text);
    font-family: 'IBM Plex Sans Arabic', sans-serif;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.2s;
    white-space: nowrap;
  }

  .icon-btn:hover { border-color: var(--accent); color: var(--accent); }

  /* Week bars */
  .week-bars {
    display: flex;
    gap: 8px;
    align-items: flex-end;
    height: 80px;
    margin-bottom: 28px;
  }

  .day-bar-wrap {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
    height: 100%;
    justify-content: flex-end;
  }

  .day-bar {
    width: 100%;
    background: var(--accent);
    border-radius: 4px 4px 0 0;
    min-height: 4px;
    opacity: 0.7;
    transition: opacity 0.2s;
  }

  .day-bar.today { opacity: 1; background: var(--accent2); }
  .day-lbl { font-size: 10px; color: var(--muted); }

  /* Empty state */
  .empty {
    text-align: center;
    padding: 40px 20px;
    color: var(--muted);
  }

  .empty .icon { font-size: 36px; margin-bottom: 10px; }
  .empty p { font-size: 14px; }

  /* Page visibility */
  .page { display: none; }
  .page.active { display: block; }

  /* Toast */
  .toast {
    position: fixed;
    bottom: 30px;
    left: 50%;
    transform: translateX(-50%) translateY(100px);
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 12px 20px;
    font-size: 14px;
    color: var(--text);
    z-index: 999;
    transition: transform 0.3s ease;
    white-space: nowrap;
  }

  .toast.show { transform: translateX(-50%) translateY(0); }

  @media (max-width: 600px) {
    .stats-grid { grid-template-columns: repeat(2, 1fr); }
    .form-grid { grid-template-columns: 1fr; }
    .tabs .tab { font-size: 12px; padding: 8px 6px; }
  }
</style>
</head>
<body>

<div class="app">
  <div class="topbar">
    <div class="logo">تحدّ<span>يات</span></div>
    <div class="date-badge" id="dateDisplay"></div>
  </div>

  <div class="tabs">
    <button class="tab active" onclick="showPage('today')">اليوم</button>
    <button class="tab" onclick="showPage('leaderboard')">المتصدرون</button>
    <button class="tab" onclick="showPage('add')">تحدٍّ جديد</button>
    <button class="tab" onclick="showPage('stats')">إحصائيات</button>
  </div>

  <!-- TODAY PAGE -->
  <div id="page-today" class="page active">
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-num green" id="s-done">0</div>
        <div class="stat-lbl">مكتمل اليوم</div>
      </div>
      <div class="stat-card">
        <div class="stat-num purple" id="s-total">0</div>
        <div class="stat-lbl">التحديات الكلية</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="s-streak">0</div>
        <div class="stat-lbl">أيام متتالية 🔥</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="s-pts">0</div>
        <div class="stat-lbl">نقاطك اليوم</div>
      </div>
    </div>

    <div class="progress-wrap">
      <div class="progress-fill" id="progressFill" style="width:0%"></div>
    </div>

    <div class="section-header">
      <div class="section-title">تحديات اليوم</div>
      <div style="font-size:12px; color:var(--muted)" id="progressText">0 / 0</div>
    </div>

    <div class="challenges-list" id="challengesList">
      <div class="empty">
        <div class="icon">🎯</div>
        <p>لا توجد تحديات بعد — أضف أول تحدٍّ!</p>
      </div>
    </div>
  </div>

  <!-- LEADERBOARD PAGE -->
  <div id="page-leaderboard" class="page">
    <div class="section-header" style="margin-bottom:20px">
      <div class="section-title">لوحة المتصدرين</div>
    </div>

    <div class="lb-list" id="lbList"></div>

    <div class="section-title" style="margin-bottom:14px">إدارة الأعضاء</div>
    <div class="member-form">
      <input type="text" id="memberName" placeholder="اسم العضو" class="form-group" style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;padding:10px 14px;color:var(--text);font-family:'IBM Plex Sans Arabic',sans-serif;font-size:14px;outline:none;" />
      <button class="icon-btn" onclick="addMember()">+ إضافة</button>
    </div>
    <div id="membersList" style="display:flex;gap:8px;flex-wrap:wrap;"></div>
  </div>

  <!-- ADD CHALLENGE PAGE -->
  <div id="page-add" class="page">
    <div class="add-form">
      <div class="section-title" style="margin-bottom:18px">تحدٍّ جديد</div>
      <div class="form-grid">
        <div class="form-group" style="grid-column: span 2;">
          <label>اسم التحدي</label>
          <input type="text" id="newTitle" placeholder="مثال: قراءة 20 دقيقة يومياً" />
        </div>
        <div class="form-group">
          <label>الفئة</label>
          <select id="newCat">
            <option value="إنتاجية">إنتاجية</option>
            <option value="صحة">صحة ولياقة</option>
            <option value="تعلم">تعلم ومعرفة</option>
            <option value="تأمل">تأمل وراحة</option>
          </select>
        </div>
        <div class="form-group">
          <label>النقاط</label>
          <select id="newPts">
            <option value="5">5 نقاط — سهل</option>
            <option value="10" selected>10 نقاط — متوسط</option>
            <option value="20">20 نقطة — صعب</option>
          </select>
        </div>
      </div>
      <button class="submit-btn" onclick="addChallenge()">أضف التحدي</button>
    </div>
  </div>

  <!-- STATS PAGE -->
  <div id="page-stats" class="page">
    <div class="stats-grid" style="margin-bottom:28px">
      <div class="stat-card">
        <div class="stat-num green" id="st-total">0</div>
        <div class="stat-lbl">مكتمل هذا الأسبوع</div>
      </div>
      <div class="stat-card">
        <div class="stat-num purple" id="st-streak">0</div>
        <div class="stat-lbl">أيام متتالية</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="st-pct">0%</div>
        <div class="stat-lbl">نسبة الإتمام</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="st-pts">0</div>
        <div class="stat-lbl">إجمالي النقاط</div>
      </div>
    </div>

    <div class="section-title" style="margin-bottom:14px">نشاط الأسبوع</div>
    <div class="week-bars" id="weekBars"></div>

    <div class="section-title" style="margin-bottom:14px">توزيع التحديات</div>
    <div id="catStats" style="display:flex;flex-direction:column;gap:10px;margin-bottom:28px;"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ===== DATA =====
const COLORS = ['av-purple','av-orange','av-green','av-blue','av-pink'];
const DAY_NAMES = ['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس','الجمعة','السبت'];

function load(key, def) {
  try { const v = localStorage.getItem(key); return v ? JSON.parse(v) : def; } catch { return def; }
}
function save(key, val) { localStorage.setItem(key, JSON.stringify(val)); }

let challenges = load('ch_challenges', [
  { id:1, title:'قراءة 20 دقيقة', cat:'تعلم', pts:10, done:false },
  { id:2, title:'رياضة صباحية', cat:'صحة', pts:20, done:false },
  { id:3, title:'لا هاتف بعد 10 مساءً', cat:'إنتاجية', pts:10, done:false },
  { id:4, title:'تأمل 5 دقائق', cat:'تأمل', pts:5, done:false },
]);
let members = load('ch_members', [
  { id:1, name:'أحمد', pts:95, color:'av-purple' },
  { id:2, name:'سارة', pts:78, color:'av-pink' },
  { id:3, name:'خالد', pts:60, color:'av-blue' },
  { id:4, name:'ليلى', pts:40, color:'av-orange' },
]);
let streak = load('ch_streak', 7);
let totalPts = load('ch_total_pts', 0);
let weekActivity = load('ch_week', [80,60,100,40,90,75,0]);

// ===== DATE =====
const today = new Date();
document.getElementById('dateDisplay').textContent =
  DAY_NAMES[today.getDay()] + ' ' + today.toLocaleDateString('ar-DZ');

// ===== TOAST =====
function toast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

// ===== PAGES =====
const tabLabels = { today:0, leaderboard:1, add:2, stats:3 };

function showPage(name) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + name).classList.add('active');
  document.querySelectorAll('.tab')[tabLabels[name]].classList.add('active');
  if (name === 'leaderboard') renderLeaderboard();
  if (name === 'stats') renderStats();
}

// ===== CHALLENGES =====
function renderChallenges() {
  const list = document.getElementById('challengesList');
  const done = challenges.filter(c => c.done).length;
  const total = challenges.length;
  const pts = challenges.filter(c => c.done).reduce((s, c) => s + c.pts, 0);

  document.getElementById('s-done').textContent = done;
  document.getElementById('s-total').textContent = total;
  document.getElementById('s-streak').textContent = streak;
  document.getElementById('s-pts').textContent = pts;
  document.getElementById('progressText').textContent = done + ' / ' + total;
  document.getElementById('progressFill').style.width = total ? Math.round(done/total*100) + '%' : '0%';

  if (!challenges.length) {
    list.innerHTML = '<div class="empty"><div class="icon">🎯</div><p>لا توجد تحديات — أضف أول تحدٍّ!</p></div>';
    return;
  }

  list.innerHTML = challenges.map(c => `
    <div class="ch-card ${c.done?'done':''}">
      <button class="check-btn ${c.done?'checked':''}" onclick="toggleChallenge(${c.id})">✓</button>
      <div class="ch-info">
        <div class="ch-title">${c.title}</div>
        <div class="ch-meta">
          <span class="cat-tag cat-${c.cat}">${c.cat}</span>
          <span class="pts-badge">+${c.pts} نقطة</span>
        </div>
      </div>
      <button class="del-btn" onclick="deleteChallenge(${c.id})" title="حذف">×</button>
    </div>
  `).join('');
}

function toggleChallenge(id) {
  const c = challenges.find(x => x.id === id);
  if (!c) return;
  c.done = !c.done;
  if (c.done) {
    totalPts += c.pts;
    save('ch_total_pts', totalPts);
    toast('أحسنت! +' + c.pts + ' نقطة 🎉');
  }
  save('ch_challenges', challenges);
  renderChallenges();
}

function deleteChallenge(id) {
  challenges = challenges.filter(x => x.id !== id);
  save('ch_challenges', challenges);
  renderChallenges();
  toast('تم حذف التحدي');
}

function addChallenge() {
  const title = document.getElementById('newTitle').value.trim();
  if (!title) { toast('أدخل اسم التحدي أولاً'); return; }
  challenges.push({
    id: Date.now(),
    title,
    cat: document.getElementById('newCat').value,
    pts: parseInt(document.getElementById('newPts').value),
    done: false
  });
  save('ch_challenges', challenges);
  document.getElementById('newTitle').value = '';
  toast('تم إضافة التحدي ✓');
  showPage('today');
  renderChallenges();
}

// ===== LEADERBOARD =====
function renderLeaderboard() {
  const sorted = [...members].sort((a, b) => b.pts - a.pts);
  const max = sorted[0]?.pts || 1;
  const rankClasses = ['gold', 'silver', 'bronze'];
  const medals = ['🥇', '🥈', '🥉'];

  document.getElementById('lbList').innerHTML = sorted.map((m, i) => `
    <div class="lb-row ${i===0?'first':''}">
      <div class="lb-rank ${rankClasses[i]||''}">${medals[i]||i+1}</div>
      <div class="avatar ${m.color}">${m.name.charAt(0)}</div>
      <div class="lb-info">
        <div class="lb-name">${m.name}</div>
        <div class="lb-bar-wrap"><div class="lb-bar" style="width:${Math.round(m.pts/max*100)}%"></div></div>
      </div>
      <div class="lb-pts">${m.pts}</div>
    </div>
  `).join('') || '<div class="empty"><div class="icon">👥</div><p>لا يوجد أعضاء بعد</p></div>';

  renderMembersList();
}

function renderMembersList() {
  document.getElementById('membersList').innerHTML = members.map(m => `
    <div style="display:flex;align-items:center;gap:8px;background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:6px 12px;">
      <div class="avatar ${m.color}" style="width:24px;height:24px;font-size:11px;">${m.name.charAt(0)}</div>
      <span style="font-size:13px;">${m.name}</span>
      <span style="font-size:11px;color:var(--muted);">${m.pts} نقطة</span>
      <button onclick="deleteMember(${m.id})" style="background:none;border:none;color:var(--muted);cursor:pointer;font-size:14px;padding:0 2px;">×</button>
    </div>
  `).join('');
}

function addMember() {
  const name = document.getElementById('memberName').value.trim();
  if (!name) return;
  members.push({ id: Date.now(), name, pts: 0, color: COLORS[members.length % COLORS.length] });
  save('ch_members', members);
  document.getElementById('memberName').value = '';
  renderLeaderboard();
  toast('تم إضافة ' + name);
}

function deleteMember(id) {
  members = members.filter(m => m.id !== id);
  save('ch_members', members);
  renderLeaderboard();
}

// ===== STATS =====
function renderStats() {
  const weekDone = challenges.filter(c => c.done).length * 3;
  const pct = challenges.length ? Math.round(challenges.filter(c=>c.done).length / challenges.length * 100) : 0;

  document.getElementById('st-total').textContent = weekDone;
  document.getElementById('st-streak').textContent = streak;
  document.getElementById('st-pct').textContent = pct + '%';
  document.getElementById('st-pts').textContent = totalPts;

  // Week bars
  const today_idx = today.getDay();
  const barsEl = document.getElementById('weekBars');
  const maxVal = Math.max(...weekActivity, 1);
  barsEl.innerHTML = weekActivity.map((v, i) => {
    const isToday = i === today_idx;
    const h = Math.round(v / maxVal * 60);
    return `<div class="day-bar-wrap">
      <div class="day-bar${isToday?' today':''}" style="height:${h}px"></div>
      <div class="day-lbl">${DAY_NAMES[i].substring(0,3)}</div>
    </div>`;
  }).join('');

  // Category stats
  const cats = {};
  challenges.forEach(c => { cats[c.cat] = (cats[c.cat]||0)+1; });
  const total = challenges.length || 1;
  document.getElementById('catStats').innerHTML = Object.entries(cats).map(([cat, count]) => `
    <div>
      <div style="display:flex;justify-content:space-between;margin-bottom:5px;">
        <span class="cat-tag cat-${cat}">${cat}</span>
        <span style="font-size:12px;color:var(--muted)">${count} تحدٍّ</span>
      </div>
      <div style="background:var(--surface2);border-radius:4px;height:5px;overflow:hidden;">
        <div style="height:100%;background:var(--accent);border-radius:4px;width:${Math.round(count/total*100)}%;"></div>
      </div>
    </div>
  `).join('') || '<p style="color:var(--muted);font-size:14px;">لا توجد بيانات بعد</p>';
}

// ===== INIT =====
renderChallenges();
</script>
</body>
</html>
