# Üniversite Not Hesaplama Uygulaması — Implementation Planı

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Tek bir `index.html` dosyası olarak çalışan, YANO/GANO hesaplayan, önceki dönemleri LocalStorage'a kaydeden üniversite not takip uygulaması.

**Architecture:** Tek HTML dosyası içinde CSS + vanilla JS. Global `state` objesi tüm veriyi tutar; her değişiklikte LocalStorage'a yazılır ve DOM yeniden render edilir. Hesaplama, storage ve render fonksiyonları ayrı gruplarda tutulur.

**Tech Stack:** HTML5, CSS3 (dark theme, CSS variables), Vanilla JavaScript (ES6+), localStorage API

---

## Dosya Yapısı

```
index.html         — tek çıktı dosyası (style + body + script)
```

Script içi modül grupları:
```
CONSTANTS          — not tablosu, varsayılan veri
storage            — LocalStorage okuma/yazma
calc               — YANO, GANO, tekrar ders tespiti, hedef hesabı
render             — DOM güncelleme fonksiyonları (her sekme için ayrı)
handlers           — kullanıcı etkileşimleri (ekle, sil, düzenle, sekme değiştir)
init               — sayfa yüklenince çalışan başlangıç kodu
```

---

## Task 1: HTML İskeleti ve CSS Tema

**Files:**
- Create: `index.html`

- [ ] **Adım 1: Temel HTML iskeletini oluştur**

`index.html` dosyasını şu yapıyla oluştur:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Not Hesaplama</title>
  <style>
    /* BURAYA CSS GELECEk */
  </style>
</head>
<body>
  <div id="app">
    <header class="app-header">
      <h1>Not Hesaplama</h1>
      <nav class="tabs">
        <button class="tab-btn active" data-tab="donemler">Dönemler</button>
        <button class="tab-btn" data-tab="gano">GANO</button>
        <button class="tab-btn" data-tab="hedef">Hedef</button>
        <button class="tab-btn" data-tab="istatistik">İstatistik</button>
      </nav>
    </header>
    <main id="tab-content"></main>
  </div>
  <script>
    /* BURAYA JS GELECEk */
  </script>
</body>
</html>
```

- [ ] **Adım 2: CSS değişkenlerini ve dark tema stilini ekle**

`<style>` bloğuna yaz:

```css
:root {
  --bg: #0f172a;
  --surface: #1e293b;
  --border: #334155;
  --text: #f1f5f9;
  --text-muted: #94a3b8;
  --accent: #3b82f6;
  --success: #22c55e;
  --warning: #eab308;
  --danger: #ef4444;
  --radius: 8px;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, -apple-system, sans-serif;
  min-height: 100vh;
}

.app-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  gap: 2rem;
}

.app-header h1 {
  font-size: 1.25rem;
  color: var(--accent);
  white-space: nowrap;
}

.tabs {
  display: flex;
  gap: 0.25rem;
}

.tab-btn {
  background: none;
  border: none;
  color: var(--text-muted);
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.15s, color 0.15s;
}

.tab-btn:hover { background: var(--surface); color: var(--text); }
.tab-btn.active { background: var(--accent); color: #fff; }

#tab-content { padding: 1.5rem; }

/* Kart */
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 1rem;
}

/* Tablo */
table { width: 100%; border-collapse: collapse; }
th, td {
  padding: 0.6rem 0.75rem;
  text-align: left;
  border-bottom: 1px solid var(--border);
  font-size: 0.875rem;
}
th { color: var(--text-muted); font-weight: 500; }
tr:last-child td { border-bottom: none; }
tr.excluded td { opacity: 0.4; text-decoration: line-through; }

/* Buton */
.btn {
  background: var(--accent);
  color: #fff;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  cursor: pointer;
  font-size: 0.875rem;
}
.btn:hover { opacity: 0.85; }
.btn-danger { background: var(--danger); }
.btn-ghost {
  background: none;
  border: 1px solid var(--border);
  color: var(--text-muted);
}
.btn-ghost:hover { border-color: var(--accent); color: var(--accent); }
.btn-sm { padding: 0.25rem 0.6rem; font-size: 0.8rem; }

/* Input / Select */
input, select {
  background: var(--bg);
  border: 1px solid var(--border);
  color: var(--text);
  padding: 0.4rem 0.6rem;
  border-radius: var(--radius);
  font-size: 0.875rem;
}
input:focus, select:focus { outline: 2px solid var(--accent); border-color: transparent; }

/* Dönemler sekmesi layout */
.donemler-layout {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 1.5rem;
}
@media (max-width: 768px) {
  .donemler-layout { grid-template-columns: 1fr; }
  .app-header { flex-direction: column; align-items: flex-start; gap: 0.75rem; }
}

.donem-listesi { display: flex; flex-direction: column; gap: 0.5rem; }
.donem-item {
  padding: 0.6rem 0.75rem;
  border-radius: var(--radius);
  cursor: pointer;
  border: 1px solid transparent;
  font-size: 0.875rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.donem-item:hover { background: var(--surface); border-color: var(--border); }
.donem-item.active { background: var(--surface); border-color: var(--accent); color: var(--accent); }
.donem-item .yano-badge {
  font-size: 0.75rem;
  color: var(--text-muted);
}

/* GANO büyük sayı */
.gano-display {
  text-align: center;
  padding: 2rem;
}
.gano-number { font-size: 4rem; font-weight: 700; color: var(--accent); }
.gano-harf { font-size: 1.5rem; color: var(--text-muted); margin-top: 0.25rem; }

/* Stat kartlar */
.stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 1rem; margin-bottom: 1.5rem; }
.stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem; }
.stat-card .label { font-size: 0.75rem; color: var(--text-muted); margin-bottom: 0.25rem; }
.stat-card .value { font-size: 1.5rem; font-weight: 600; }

/* Bar chart */
.bar-chart { display: flex; flex-direction: column; gap: 0.5rem; }
.bar-row { display: flex; align-items: center; gap: 0.75rem; font-size: 0.8rem; }
.bar-label { width: 60px; text-align: right; color: var(--text-muted); flex-shrink: 0; }
.bar-track { flex: 1; height: 20px; background: var(--bg); border-radius: 4px; overflow: hidden; }
.bar-fill { height: 100%; background: var(--accent); border-radius: 4px; transition: width 0.3s; }
.bar-value { width: 40px; color: var(--text-muted); }

/* Boş durum */
.empty-state { text-align: center; padding: 3rem; color: var(--text-muted); }
.empty-state .big-btn { margin-top: 1rem; font-size: 1rem; padding: 0.75rem 2rem; }

/* Hedef sonuç */
.hedef-result {
  margin-top: 1.5rem;
  padding: 1rem;
  border-radius: var(--radius);
  border: 1px solid var(--border);
}
.hedef-result.achievable { border-color: var(--success); }
.hedef-result.not-achievable { border-color: var(--danger); }

/* Dönem başlığı */
.donem-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}
.donem-header h2 { font-size: 1rem; }
.yano-label { font-size: 0.875rem; color: var(--text-muted); }
.yano-label span { color: var(--accent); font-weight: 600; }
```

- [ ] **Adım 3: Tarayıcıda aç, temel görünümü kontrol et**

`index.html` dosyasını tarayıcıda aç. Şunları gör:
- Koyu arka plan (#0f172a)
- Üstte "Not Hesaplama" başlığı ve 4 sekme butonu
- "Dönemler" sekmesi aktif (mavi)
- İçerik alanı boş (henüz JS yok)

---

## Task 2: Sabitler ve Veri

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: Not tablosu sabitini ekle**

`<script>` bloğuna yaz:

```js
const GRADE_MAP = {
  AA: 4.0, BA: 3.5, BB: 3.0, CB: 2.5,
  CC: 2.0, DC: 1.5, DD: 1.0, FF: 0.0
};
const GRADE_OPTIONS = ['AA','BA','BB','CB','CC','DC','DD','FF','G','Muaf'];

function gradeToCoef(grade) {
  return GRADE_MAP[grade] ?? null; // G ve Muaf için null döner
}

function coefToHarf(gano) {
  if (gano >= 3.50) return 'AA';
  if (gano >= 3.00) return 'BA';
  if (gano >= 2.50) return 'BB';
  if (gano >= 2.00) return 'CB';
  if (gano >= 1.50) return 'CC';
  if (gano >= 1.00) return 'DC';
  if (gano >= 0.50) return 'DD';
  return 'FF';
}
```

- [ ] **Adım 2: Başlangıç verisini (DEFAULT_DATA) ekle**

```js
const DEFAULT_DATA = {
  semesters: [
    {
      id: 'sem-1',
      name: '2023-2024 Güz Yarıyılı',
      courses: [
        { id: 'c-101', code: '3311151', year: 2024, name: 'MATEMATİK-1', credits: 6, grade: 'BB', excluded: false },
        { id: 'c-102', code: '3311152', year: 2024, name: 'FİZİK-1', credits: 6, grade: 'BB', excluded: false },
        { id: 'c-103', code: '3311153', year: 2024, name: 'TÜRK DİLİ 1', credits: 2, grade: 'BB', excluded: false },
        { id: 'c-104', code: '3311154', year: 2024, name: 'ATATÜRK İLKELERİ VE İNKILAP TARİHİ-1', credits: 2, grade: 'CB', excluded: false },
        { id: 'c-105', code: '3311155', year: 2024, name: 'YABANCI DİL-1', credits: 2, grade: 'CB', excluded: false },
        { id: 'c-106', code: '3311156', year: 2024, name: 'BİLGİSAYAR MÜHENDİSLİĞİNE GİRİŞ', credits: 4, grade: 'DC', excluded: false },
        { id: 'c-107', code: '3311157', year: 2024, name: 'İŞ SAĞLIĞI VE GÜVENLİĞİ-1', credits: 2, grade: 'BB', excluded: false },
        { id: 'c-108', code: '3311158', year: 2024, name: 'LİNEER CEBİR', credits: 6, grade: 'CB', excluded: false },
      ]
    },
    {
      id: 'sem-2',
      name: '2023-2024 Bahar Yarıyılı',
      courses: [
        { id: 'c-201', code: '3311251', year: 2024, name: 'MATEMATİK-2', credits: 6, grade: 'FF', excluded: true },
        { id: 'c-202', code: '3311252', year: 2024, name: 'FİZİK-2', credits: 6, grade: 'BB', excluded: false },
        { id: 'c-203', code: '3311253', year: 2024, name: 'TÜRK DİLİ 2', credits: 2, grade: 'BB', excluded: false },
        { id: 'c-204', code: '3311254', year: 2024, name: 'ATATÜRK İLKELERİ VE İNKILAP TARİHİ 2', credits: 2, grade: 'BB', excluded: false },
        { id: 'c-205', code: '3311255', year: 2024, name: 'YABANCI DİL 2', credits: 2, grade: 'BB', excluded: false },
        { id: 'c-206', code: '3311256', year: 2024, name: 'PROGRAMLAMA DİLİ-1', credits: 4, grade: 'BA', excluded: false },
        { id: 'c-207', code: '3311257', year: 2024, name: 'İŞ SAĞLIĞI VE GÜVENLİĞİ-2', credits: 2, grade: 'AA', excluded: false },
        { id: 'c-208', code: '3311258', year: 2024, name: 'AYRIK MATEMATİK', credits: 6, grade: 'CB', excluded: false },
      ]
    },
    {
      id: 'sem-3',
      name: '2024-2025 Güz Yarıyılı',
      courses: [
        { id: 'c-301', code: '3311351', year: 2025, name: 'NESNEYE YÖNELİK PROGRAMLAMA DİLİ', credits: 4, grade: 'CB', excluded: false },
        { id: 'c-302', code: '3311352', year: 2025, name: 'İŞLETİM SİSTEMLERİ', credits: 4, grade: 'BA', excluded: false },
        { id: 'c-303', code: '3311353', year: 2025, name: 'MANTIK DEVRELERİ-1', credits: 4, grade: 'AA', excluded: false },
        { id: 'c-304', code: '3311354', year: 2025, name: 'VERİ YAPILARI VE UYGULAMALARI', credits: 4, grade: 'BA', excluded: false },
        { id: 'c-305', code: '3311355', year: 2025, name: 'ELEKTRONİK DEVRE ELEMANLARI VE ÖLÇME', credits: 4, grade: 'AA', excluded: false },
        { id: 'c-306', code: '3311356', year: 2025, name: 'SAYISAL YÖNTEMLER', credits: 5, grade: 'BA', excluded: false },
        { id: 'c-307', code: '3311357', year: 2025, name: 'İSTATİSTİK VE OLASILIK', credits: 5, grade: 'BA', excluded: false },
      ]
    },
    {
      id: 'sem-4',
      name: '2024-2025 Bahar Yarıyılı',
      courses: [
        { id: 'c-401', code: '3311251', year: 2025, name: 'MATEMATİK-2', credits: 6, grade: 'BB', excluded: false },
        { id: 'c-402', code: '3311451', year: 2025, name: 'MÜHENDİSLİK MATEMATİĞİ', credits: 7, grade: 'CB', excluded: false },
        { id: 'c-403', code: '3311452', year: 2025, name: 'PROGRAMLAMA DİLİ-2', credits: 4, grade: 'BB', excluded: false },
        { id: 'c-404', code: '3311453', year: 2025, name: 'MANTIK DEVRELERİ-2', credits: 4, grade: 'CC', excluded: false },
        { id: 'c-405', code: '3311454', year: 2025, name: 'VERİTABANI YÖNETİM SİSTEMLERİ', credits: 5, grade: 'CC', excluded: false },
        { id: 'c-406', code: '3311455', year: 2025, name: 'YAZILIM MÜHENDİSLİĞİ', credits: 4, grade: 'CB', excluded: false },
        { id: 'c-407', code: '3311456', year: 2025, name: 'MOBİL PROGRAMLAMA', credits: 4, grade: 'BA', excluded: false },
        { id: 'c-408', code: '3311471', year: 2025, name: 'GÖNÜLLÜLÜK ÇALIŞMALARI', credits: 2, grade: 'AA', excluded: false },
        { id: 'c-409', code: '3311852', year: 2025, name: 'STAJ 1', credits: 5, grade: 'G', excluded: false },
      ]
    },
    {
      id: 'sem-5',
      name: '2025-2026 Güz Yarıyılı',
      courses: [
        { id: 'c-501', code: '3311551', year: 2026, name: 'MİKROİŞLEMCİLER VE MİKRODENETLEYİCİLER', credits: 5, grade: 'DC', excluded: false },
        { id: 'c-502', code: '3311552', year: 2026, name: 'PROGRAMLAMA DİLİ-3', credits: 5, grade: 'CC', excluded: false },
        { id: 'c-503', code: '3311553', year: 2026, name: 'VERİ HABERLEŞMESİ VE AĞLAR', credits: 5, grade: 'BB', excluded: false },
        { id: 'c-504', code: '3311554', year: 2026, name: 'TEKNİK İNGİLİZCE', credits: 3, grade: 'AA', excluded: false },
        { id: 'c-505', code: '3311564', year: 2026, name: 'BİYOMEDİKAL SİSTEMLER', credits: 4, grade: 'AA', excluded: false },
        { id: 'c-506', code: '3311568', year: 2026, name: 'VERİ MADENCİLİĞİ', credits: 4, grade: 'AA', excluded: false },
        { id: 'c-507', code: '3311570', year: 2026, name: 'VERİTABANI PROGRAMLAMA', credits: 4, grade: 'CB', excluded: false },
      ]
    }
  ]
};
```

- [ ] **Adım 3: ID üretici yardımcı fonksiyonu ekle**

```js
function uid() {
  return 'id-' + Math.random().toString(36).slice(2, 9);
}
```

---

## Task 3: Storage ve State

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: State ve storage fonksiyonlarını yaz**

```js
let state = { semesters: [], activeSemesterId: null };

function loadState() {
  const raw = localStorage.getItem('not-hesaplama-data');
  if (raw) {
    state = JSON.parse(raw);
  } else {
    state = JSON.parse(JSON.stringify(DEFAULT_DATA)); // derin kopya
  }
  if (!state.activeSemesterId && state.semesters.length > 0) {
    state.activeSemesterId = state.semesters[state.semesters.length - 1].id;
  }
}

function saveState() {
  localStorage.setItem('not-hesaplama-data', JSON.stringify(state));
}
```

---

## Task 4: Hesaplama Fonksiyonları

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: YANO hesaplama fonksiyonunu yaz**

```js
function calcYANO(courses) {
  let totalPoints = 0, totalCredits = 0;
  for (const c of courses) {
    if (c.excluded) continue;
    const coef = gradeToCoef(c.grade);
    if (coef === null) continue; // G veya Muaf
    totalPoints += c.credits * coef;
    totalCredits += c.credits;
  }
  if (totalCredits === 0) return null;
  return +(totalPoints / totalCredits).toFixed(2);
}
```

- [ ] **Adım 2: GANO hesaplama fonksiyonunu yaz**

```js
function calcGANO(semesters) {
  let totalPoints = 0, totalCredits = 0;
  for (const sem of semesters) {
    for (const c of sem.courses) {
      if (c.excluded) continue;
      const coef = gradeToCoef(c.grade);
      if (coef === null) continue;
      totalPoints += c.credits * coef;
      totalCredits += c.credits;
    }
  }
  if (totalCredits === 0) return null;
  return +(totalPoints / totalCredits).toFixed(2);
}
```

- [ ] **Adım 3: Hedef hesaplama fonksiyonunu yaz**

```js
function calcRequiredCoef(targetGANO, currentGANO, currentCredits, remainingCredits) {
  if (remainingCredits <= 0) return null;
  const required = (targetGANO * (currentCredits + remainingCredits) - currentGANO * currentCredits) / remainingCredits;
  return +required.toFixed(2);
}
```

- [ ] **Adım 4: İstatistik fonksiyonlarını yaz**

```js
function calcStats(semesters) {
  const yanoList = semesters.map(s => ({ name: s.name, yano: calcYANO(s.courses) })).filter(x => x.yano !== null);
  const best = yanoList.reduce((a, b) => (b.yano > a.yano ? b : a), yanoList[0] || null);
  const worst = yanoList.reduce((a, b) => (b.yano < a.yano ? b : a), yanoList[0] || null);

  let totalCredits = 0;
  const gradeDist = {};
  for (const sem of semesters) {
    for (const c of sem.courses) {
      if (c.excluded) continue;
      if (gradeToCoef(c.grade) === null) continue;
      totalCredits += c.credits;
      gradeDist[c.grade] = (gradeDist[c.grade] || 0) + 1;
    }
  }
  return { yanoList, best, worst, totalCredits, gradeDist };
}
```

- [ ] **Adım 5: Konsol testini çalıştır**

Tarayıcı konsolunda (`F12 → Console`):
```js
loadState();
console.log(calcYANO(state.semesters[0].courses)); // 2.63 beklenir
console.log(calcYANO(state.semesters[2].courses)); // 3.50 beklenir
console.log(calcGANO(state.semesters));             // GANO değeri (yaklaşık 2.85)
```

Sonuçlar beklenen değerlere yakınsa devam et.

---

## Task 5: Dönemler Sekmesi Render

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: Dönemler sekmesi render fonksiyonunu yaz**

```js
function renderDonemler() {
  const { semesters, activeSemesterId } = state;
  const activeSem = semesters.find(s => s.id === activeSemesterId);

  if (semesters.length === 0) {
    return `
      <div class="empty-state">
        <p>Henüz dönem eklenmedi.</p>
        <button class="btn big-btn" onclick="handleAddSemester()">+ Dönem Ekle</button>
      </div>`;
  }

  const listHTML = semesters.map(sem => {
    const yano = calcYANO(sem.courses);
    return `
      <div class="donem-item ${sem.id === activeSemesterId ? 'active' : ''}" onclick="handleSelectSemester('${sem.id}')">
        <span>${sem.name}</span>
        <span class="yano-badge">${yano !== null ? yano.toFixed(2) : '—'}</span>
      </div>`;
  }).join('');

  const coursesHTML = activeSem ? renderCoursesTable(activeSem) : '';
  const yano = activeSem ? calcYANO(activeSem.courses) : null;

  return `
    <div class="donemler-layout">
      <div>
        <div class="donem-listesi">${listHTML}</div>
        <button class="btn btn-ghost" style="margin-top:0.75rem;width:100%" onclick="handleAddSemester()">+ Dönem Ekle</button>
      </div>
      <div class="card">
        ${activeSem ? `
          <div class="donem-header">
            <h2>${activeSem.name}</h2>
            <div style="display:flex;align-items:center;gap:1rem">
              <span class="yano-label">YANO: <span>${yano !== null ? yano.toFixed(2) : '—'}</span></span>
              <button class="btn btn-danger btn-sm" onclick="handleDeleteSemester('${activeSem.id}')">Dönemi Sil</button>
            </div>
          </div>
          ${coursesHTML}
          <button class="btn btn-ghost" style="margin-top:0.75rem" onclick="handleAddCourse('${activeSem.id}')">+ Ders Ekle</button>
        ` : ''}
      </div>
    </div>`;
}

function renderCoursesTable(sem) {
  if (sem.courses.length === 0) return '<p style="color:var(--text-muted);padding:1rem 0">Henüz ders eklenmedi.</p>';

  const rows = sem.courses.map(c => {
    const coef = gradeToCoef(c.grade);
    return `
      <tr class="${c.excluded ? 'excluded' : ''}">
        <td><input value="${c.code}" onchange="handleUpdateCourse('${sem.id}','${c.id}','code',this.value)" style="width:90px"></td>
        <td><input type="number" value="${c.year}" onchange="handleUpdateCourse('${sem.id}','${c.id}','year',+this.value)" style="width:65px"></td>
        <td><input value="${c.name}" onchange="handleUpdateCourse('${sem.id}','${c.id}','name',this.value)" style="width:100%;min-width:160px"></td>
        <td><input type="number" value="${c.credits}" min="1" max="30" onchange="handleUpdateCourse('${sem.id}','${c.id}','credits',+this.value)" style="width:55px"></td>
        <td>
          <select onchange="handleUpdateCourse('${sem.id}','${c.id}','grade',this.value)">
            ${GRADE_OPTIONS.map(g => `<option ${g === c.grade ? 'selected' : ''}>${g}</option>`).join('')}
          </select>
        </td>
        <td>${coef !== null ? coef.toFixed(1) : '—'}</td>
        <td>${c.excluded ? '<span style="font-size:0.75rem;color:var(--warning)">Tekrar</span>' : ''}</td>
        <td><button class="btn btn-danger btn-sm" onclick="handleDeleteCourse('${sem.id}','${c.id}')">Sil</button></td>
      </tr>`;
  }).join('');

  return `
    <table>
      <thead>
        <tr>
          <th>Ders Kodu</th><th>Yıl</th><th>Ders Adı</th>
          <th>AKTS</th><th>Harf</th><th>Katsayı</th><th></th><th></th>
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>`;
}
```

---

## Task 6: GANO, Hedef, İstatistik Sekmeleri Render

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: GANO sekmesi render fonksiyonu**

```js
function renderGANO() {
  const { semesters } = state;
  const gano = calcGANO(semesters);

  const rows = semesters.map(sem => {
    const yano = calcYANO(sem.courses);
    const activeCourses = sem.courses.filter(c => !c.excluded && gradeToCoef(c.grade) !== null);
    const totalCredits = activeCourses.reduce((s, c) => s + c.credits, 0);
    return `
      <tr>
        <td>${sem.name}</td>
        <td>${sem.courses.length}</td>
        <td>${totalCredits}</td>
        <td>${yano !== null ? yano.toFixed(2) : '—'}</td>
      </tr>`;
  }).join('');

  return `
    <div class="card" style="margin-bottom:1.5rem">
      <table>
        <thead><tr><th>Dönem</th><th>Ders Sayısı</th><th>Toplam AKTS</th><th>YANO</th></tr></thead>
        <tbody>${rows}</tbody>
      </table>
    </div>
    <div class="gano-display card">
      <div class="gano-number">${gano !== null ? gano.toFixed(2) : '—'}</div>
      <div class="gano-harf">${gano !== null ? 'GANO: ' + coefToHarf(gano) : 'Henüz veri yok'}</div>
    </div>`;
}
```

- [ ] **Adım 2: Hedef sekmesi render fonksiyonu**

```js
function renderHedef() {
  const gano = calcGANO(state.semesters);
  const totalCredits = state.semesters.flatMap(s => s.courses)
    .filter(c => !c.excluded && gradeToCoef(c.grade) !== null)
    .reduce((s, c) => s + c.credits, 0);

  return `
    <div class="card" style="max-width:500px">
      <h2 style="margin-bottom:1rem;font-size:1rem">Hedef GANO Hesabı</h2>
      <div style="margin-bottom:0.75rem">
        <label style="display:block;margin-bottom:0.25rem;color:var(--text-muted);font-size:0.875rem">Mevcut GANO</label>
        <strong>${gano !== null ? gano.toFixed(2) + ' (' + coefToHarf(gano) + ')' : '—'}</strong>
      </div>
      <div style="margin-bottom:0.75rem">
        <label style="display:block;margin-bottom:0.25rem;color:var(--text-muted);font-size:0.875rem">Toplam Tamamlanan AKTS</label>
        <strong>${totalCredits}</strong>
      </div>
      <div style="margin-bottom:0.75rem">
        <label style="display:block;margin-bottom:0.25rem;color:var(--text-muted);font-size:0.875rem">Hedef GANO'm</label>
        <input type="number" id="hedef-input" min="0" max="4" step="0.01" value="3.00" oninput="renderAll()">
      </div>
      <div style="margin-bottom:1rem">
        <label style="display:block;margin-bottom:0.25rem;color:var(--text-muted);font-size:0.875rem">Bu dönem alacağım AKTS</label>
        <input type="number" id="kalan-input" min="1" max="60" step="1" value="30" oninput="renderAll()">
      </div>
      <div id="hedef-result-area"></div>
    </div>`;
}

function updateHedefResult() {
  const area = document.getElementById('hedef-result-area');
  if (!area) return;
  const hedefEl = document.getElementById('hedef-input');
  const kalanEl = document.getElementById('kalan-input');
  if (!hedefEl || !kalanEl) return;

  const targetGANO = parseFloat(hedefEl.value);
  const remainingCredits = parseInt(kalanEl.value);
  const gano = calcGANO(state.semesters) || 0;
  const totalCredits = state.semesters.flatMap(s => s.courses)
    .filter(c => !c.excluded && gradeToCoef(c.grade) !== null)
    .reduce((s, c) => s + c.credits, 0);

  const required = calcRequiredCoef(targetGANO, gano, totalCredits, remainingCredits);

  if (required === null) {
    area.innerHTML = '';
    return;
  }

  const achievable = required <= 4.0 && required >= 0;
  area.innerHTML = `
    <div class="hedef-result ${achievable ? 'achievable' : 'not-achievable'}">
      ${achievable
        ? `<strong style="color:var(--success)">Ulaşılabilir</strong>
           <p style="margin-top:0.5rem;font-size:0.875rem">
             ${remainingCredits} AKTS'lik derslerde ortalama 
             <strong>${required.toFixed(2)}</strong> katsayı (${coefToHarf(required)}) almanız gerekiyor.
           </p>`
        : `<strong style="color:var(--danger)">Ulaşılamaz</strong>
           <p style="margin-top:0.5rem;font-size:0.875rem">
             4.0 alsanız bile bu hedef mevcut durumda mümkün değil.
           </p>`
      }
    </div>`;
}
```

- [ ] **Adım 3: İstatistik sekmesi render fonksiyonu**

```js
function renderIstatistik() {
  const stats = calcStats(state.semesters);
  if (stats.yanoList.length === 0) {
    return '<div class="empty-state"><p>Henüz istatistik için yeterli veri yok.</p></div>';
  }

  const maxYANO = Math.max(...stats.yanoList.map(x => x.yano));

  const trendBars = stats.yanoList.map(x => `
    <div class="bar-row">
      <span class="bar-label" title="${x.name}">${x.name.split(' ')[0]}</span>
      <div class="bar-track">
        <div class="bar-fill" style="width:${(x.yano / 4) * 100}%"></div>
      </div>
      <span class="bar-value">${x.yano.toFixed(2)}</span>
    </div>`).join('');

  const gradeOrder = ['AA','BA','BB','CB','CC','DC','DD','FF'];
  const maxDist = Math.max(...gradeOrder.map(g => stats.gradeDist[g] || 0), 1);
  const distBars = gradeOrder.filter(g => (stats.gradeDist[g] || 0) > 0).map(g => `
    <div class="bar-row">
      <span class="bar-label">${g}</span>
      <div class="bar-track">
        <div class="bar-fill" style="width:${((stats.gradeDist[g] || 0) / maxDist) * 100}%"></div>
      </div>
      <span class="bar-value">${stats.gradeDist[g] || 0}</span>
    </div>`).join('');

  return `
    <div class="stat-grid">
      <div class="stat-card">
        <div class="label">En Yüksek YANO</div>
        <div class="value" style="color:var(--success)">${stats.best?.yano.toFixed(2) || '—'}</div>
        <div style="font-size:0.75rem;color:var(--text-muted);margin-top:0.25rem">${stats.best?.name || ''}</div>
      </div>
      <div class="stat-card">
        <div class="label">En Düşük YANO</div>
        <div class="value" style="color:var(--danger)">${stats.worst?.yano.toFixed(2) || '—'}</div>
        <div style="font-size:0.75rem;color:var(--text-muted);margin-top:0.25rem">${stats.worst?.name || ''}</div>
      </div>
      <div class="stat-card">
        <div class="label">Toplam Tamamlanan AKTS</div>
        <div class="value">${stats.totalCredits}</div>
      </div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:1.5rem">
      <div class="card">
        <h3 style="font-size:0.875rem;margin-bottom:1rem;color:var(--text-muted)">Dönem YANO Trendi</h3>
        <div class="bar-chart">${trendBars}</div>
      </div>
      <div class="card">
        <h3 style="font-size:0.875rem;margin-bottom:1rem;color:var(--text-muted)">Harf Dağılımı</h3>
        <div class="bar-chart">${distBars}</div>
      </div>
    </div>`;
}
```

---

## Task 7: Handler'lar (Kullanıcı Etkileşimleri)

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: Dönem ekleme/silme handler'larını yaz**

```js
function handleAddSemester() {
  const name = prompt('Dönem adı:', '2025-2026 Bahar Yarıyılı');
  if (!name) return;
  const sem = { id: uid(), name, courses: [] };
  state.semesters.push(sem);
  state.activeSemesterId = sem.id;
  saveState();
  renderAll();
}

function handleDeleteSemester(semId) {
  if (!confirm('Bu dönemi ve tüm derslerini silmek istiyor musun?')) return;
  state.semesters = state.semesters.filter(s => s.id !== semId);
  state.activeSemesterId = state.semesters.length > 0
    ? state.semesters[state.semesters.length - 1].id
    : null;
  saveState();
  renderAll();
}

function handleSelectSemester(semId) {
  state.activeSemesterId = semId;
  renderAll();
}
```

- [ ] **Adım 2: Ders ekleme/silme/güncelleme handler'larını yaz**

```js
function handleAddCourse(semId) {
  const sem = state.semesters.find(s => s.id === semId);
  if (!sem) return;
  sem.courses.push({
    id: uid(), code: '', year: new Date().getFullYear(),
    name: 'Yeni Ders', credits: 3, grade: 'BB', excluded: false
  });
  saveState();
  renderAll();
}

function handleDeleteCourse(semId, courseId) {
  const sem = state.semesters.find(s => s.id === semId);
  if (!sem) return;
  sem.courses = sem.courses.filter(c => c.id !== courseId);
  saveState();
  renderAll();
}

function handleUpdateCourse(semId, courseId, field, value) {
  const sem = state.semesters.find(s => s.id === semId);
  if (!sem) return;
  const course = sem.courses.find(c => c.id === courseId);
  if (!course) return;
  course[field] = value;
  saveState();
  // onchange blur'da tetiklenir, odak zaten kayıp — renderAll güvenli
  renderAll();
}
```


---

## Task 8: Ana Render ve Sekme Sistemi

**Files:**
- Modify: `index.html` (script bloğuna ekle)

- [ ] **Adım 1: Sekme sistemi ve ana render fonksiyonunu yaz**

```js
let activeTab = 'donemler';

function renderAll() {
  const content = document.getElementById('tab-content');
  if (activeTab === 'donemler') content.innerHTML = renderDonemler();
  else if (activeTab === 'gano') content.innerHTML = renderGANO();
  else if (activeTab === 'hedef') {
    content.innerHTML = renderHedef();
    updateHedefResult();
  }
  else if (activeTab === 'istatistik') content.innerHTML = renderIstatistik();
}

function handleTabChange(tab) {
  activeTab = tab;
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.classList.toggle('active', btn.dataset.tab === tab);
  });
  renderAll();
}

// Sekme tıklamalarını bağla
document.querySelectorAll('.tab-btn').forEach(btn => {
  btn.addEventListener('click', () => handleTabChange(btn.dataset.tab));
});
```

- [ ] **Adım 2: init fonksiyonunu yaz ve çağır**

```js
function init() {
  loadState();
  renderAll();
}

init();
```

- [ ] **Adım 3: Tarayıcıda tam testi çalıştır**

`index.html` dosyasını tarayıcıda aç ve şunları doğrula:
1. 5 dönem sol panelde görünüyor
2. Aktif dönem (2025-2026 Güz) sağda açık
3. YANO değerleri doğru (Güz 2025-2026 → 2.88)
4. GANO sekmesinde büyük değer görünüyor
5. İstatistik sekmesinde bar chart'lar görünüyor

---

## Task 9: Hedef Sekmesi Canlı Hesap

**Files:**
- Modify: `index.html` (script bloğuna ekle — renderAll içine)

- [ ] **Adım 1: renderAll içinde hedef sekmesi için event listener ekle**

`renderAll` fonksiyonunu şu şekilde güncelle:

```js
function renderAll() {
  const content = document.getElementById('tab-content');
  if (activeTab === 'donemler') content.innerHTML = renderDonemler();
  else if (activeTab === 'gano') content.innerHTML = renderGANO();
  else if (activeTab === 'hedef') {
    content.innerHTML = renderHedef();
    updateHedefResult();
    document.getElementById('hedef-input')?.addEventListener('input', updateHedefResult);
    document.getElementById('kalan-input')?.addEventListener('input', updateHedefResult);
  }
  else if (activeTab === 'istatistik') content.innerHTML = renderIstatistik();
}
```

- [ ] **Adım 2: Hedef sekmesini test et**

Tarayıcıda Hedef sekmesini aç:
- Mevcut GANO görünüyor
- Hedef GANO 3.50 yaz → gerekli katsayı hesaplanıyor
- Hedef GANO 4.0 yaz → gerekli katsayı 4.0'ı aşıyorsa kırmızı "Ulaşılamaz" gösteriyor

---

## Task 10: Son Kontroller

**Files:**
- Modify: `index.html`

- [ ] **Adım 1: Yeni ders ekleme akışını test et**

1. "Dönemler" sekmesine git
2. "Ders Ekle" butonuna tıkla → yeni satır görünüyor
3. Ders adını düzenle → YANO anlık güncelleniyor
4. Harf notunu değiştir → katsayı sütunu güncelleniyor

- [ ] **Adım 2: Yeni dönem ekleme akışını test et**

1. "Dönem Ekle" butonuna tıkla → isim giriş dialogu açılıyor
2. İsim gir → yeni dönem listede görünüyor, sol panelde seçili oluyor

- [ ] **Adım 3: LocalStorage kalıcılığını test et**

1. Bir dersin notunu değiştir
2. Sayfayı yenile (F5)
3. Değişiklik korunmuş olmalı

- [ ] **Adım 4: Excluded ders gösterimini test et**

2023-2024 Bahar yarıyılını seç. MATEMATİK-2 (FF) satırı soluk ve üstü çizili görünmeli. "Tekrar" etiketi yanında belirtilmeli.

- [ ] **Adım 5: Mobil görünümü test et**

Tarayıcı DevTools'da (F12) mobil görünümü aç (375px genişlik). Dönemler sekmesi tek kolona düşmeli. Sekmeler düzgün görünmeli.
