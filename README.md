<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ECH-JV HSE Training Digital Passport</title>
  <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; padding: 14px; background: #0f172a; color: #0f172a; font-family: system-ui, -apple-system, "Segoe UI", "Noto Sans Arabic", sans-serif; }
    .card { max-width: 520px; margin: 0 auto; background: #fff; border-radius: 16px; overflow: hidden; box-shadow: 0 18px 40px rgba(0,0,0,.35); }
    .hdr { background: #111827; color: #facc15; text-align: center; padding: 14px; border-bottom: 3px solid #facc15; }
    .hdr .top { font-size: 16px; font-weight: 900; letter-spacing: .8px; }
    .hdr .sub { color: #e2e8f0; font-size: 11px; margin-top: 3px; }
    .hdr .pill { display: inline-block; margin-top: 7px; padding: 4px 12px; border-radius: 999px; background: #facc15; color: #111827; font-size: 11px; font-weight: 900; }
    .bar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 10px 14px; background: #f1f5f9; border-bottom: 1px solid #e2e8f0; }
    .bar form { display: flex; flex: 1; gap: 6px; }
    .bar input { flex: 1; padding: 8px 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 13px; text-transform: uppercase; }
    .bar button, .lang { background: #111827; color: #facc15; border: 0; border-radius: 8px; padding: 8px 12px; font-weight: 800; font-size: 12px; cursor: pointer; }
    .banner { padding: 10px 14px; color: #fff; text-align: center; font-weight: 800; font-size: 13px; }
    .ok { background: #15803d; } .warn { background: #d97706; } .bad { background: #b91c1c; }
    .profile { padding: 14px; border-bottom: 1px solid #e2e8f0; }
    .profile h2 { margin: 0 0 4px; font-size: 18px; }
    .profile p { margin: 2px 0; font-size: 12px; color: #475569; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; }
    th, td { padding: 10px 12px; border-bottom: 1px solid #e2e8f0; text-align: start; }
    tr.expired { background: #fef2f2; color: #991b1b; }
    .qr-wrap { padding: 14px; display: flex; flex-direction: column; align-items: center; gap: 8px; background: #f8fafc; }
    .ftr { padding: 10px 14px; text-align: center; font-size: 10.5px; background: #f8fafc; border-top: 1px solid #e2e8f0; }
    .ftr .warn { color: #b91c1c; font-weight: 800; margin-top: 2px; }
  </style>
</head>
<body>
  <div class="card">
    <div class="hdr">
      <div class="top" id="hTop">ECH-JV PROJECT</div>
      <div class="sub">TERMINAL T1 LANDSIDE INFRASTRUCTURE AND BUILDING WORKS — PORT OF NEOM, OXAGON (4800001131)</div>
      <div class="pill" id="hPill">HSE TRAINING DIGITAL PASSPORT</div>
    </div>
    <div class="bar">
      <form onsubmit="return lookupSubmit()">
        <input id="qId" placeholder="Worker ID (e.g. EMP-101)" required>
        <button type="submit" id="btnSearch">Search</button>
      </form>
      <button type="button" class="lang" id="btnLang" onclick="toggleLang()">عربي</button>
    </div>
    <div class="banner ok" id="gateBanner">Loading...</div>
    <div class="profile" id="profileBox"></div>
    <table>
      <thead><tr><th id="thCourse">Course</th><th id="thExp">Expiry</th><th id="thStatus">Status</th></tr></thead>
      <tbody id="rows"></tbody>
    </table>
    <div class="qr-wrap">
      <div id="qrBox"></div>
      <div id="qrUrlText" style="font-size:10px;color:#64748b;word-break:break-all;"></div>
    </div>
    <div class="ftr">
      <div id="f1">This passport is only for ECH-JV Site Internal training verification purposes</div>
      <div class="warn" id="f2">Don't upload to any social Media Platform.</div>
    </div>
  </div>
  <script>
    const WORKERS_CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTFb-RANGXJKf3Tcc4KdDPst2DMIv2kQn-dD2qrGsP27aROJ2uJXVGRJoNXbHWpjAYg8G9p7JO57FHy/pub?gid=0&single=true&output"; // Optional: Google Sheet published CSV URL (Workers)
    const TRAININGS_CSV_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTFb-RANGXJKf3Tcc4KdDPst2DMIv2kQn-dD2qrGsP27aROJ2uJXVGRJoNXbHWpjAYg8G9p7JO57FHy/pubhtml?gid=1668175248&single=true"; // Optional: Google Sheet published CSV URL (TrainingRecords)
    const FALLBACK = {
      workers: [{ id: "EMP-101", name: "Sample Worker", role: "Rigger", company: "ECH-JV" }],
      trainings: [{ id: "EMP-101", course: "Working at Height", exp: "2027-06-30" }]
    };
    let lang = "en", db = FALLBACK, qrObj = null;

    function parseCsv(text) {
      const lines = text.trim().split(/\r?\n/).filter(Boolean);
      if (lines.length < 2) return [];
      const splitRow = (r) => (r.match(/(".*?"|[^",\s]+)(?=\s*,|\s*$)/g) || []).map(v => v.replace(/^"|"$/g, "").replace(/""/g, '"').trim());
      const headers = splitRow(lines[0]).map(h => h.toLowerCase());
      return lines.slice(1).map(line => {
        const cols = splitRow(line);
        const o = {};
        headers.forEach((h, i) => o[h] = cols[i] || "");
        return o;
      });
    }

    async function loadData() {
      if (!WORKERS_CSV_URL || !TRAININGS_CSV_URL) return;
      try {
        const [wRes, tRes] = await Promise.all([fetch(WORKERS_CSV_URL), fetch(TRAININGS_CSV_URL)]);
        const wRows = parseCsv(await wRes.text()), tRows = parseCsv(await tRes.text());
        if (wRows.length) {
          db = {
            workers: wRows.map(r => ({ id: r["worker id"] || r.id || "", name: r["full name"] || r.name || "", role: r["trade / role"] || r.role || "-", company: r["company / contractor"] || r.company || "-" })),
            trainings: tRows.map(r => ({ id: r["worker id"] || r.id || "", course: r["training / course name"] || r.course || "-", exp: r["expiry date"] || r.exp || "" }))
          };
        }
      } catch (_) {}
    }

    function renderQr(workerId) {
      const u = new URL(window.location.href);
      u.searchParams.set("id", workerId);
      const box = document.getElementById("qrBox");
      box.innerHTML = "";
      qrObj = new QRCode(box, { text: u.toString(), width: 148, height: 148, correctLevel: QRCode.CorrectLevel.M });
      document.getElementById("qrUrlText").textContent = u.toString();
    }

    function render(workerId) {
      const norm = (workerId || "").trim().toUpperCase();
      const w = db.workers.find(x => x.id.toUpperCase() === norm);
      const banner = document.getElementById("gateBanner");
      const pBox = document.getElementById("profileBox");
      const tbody = document.getElementById("rows");
      if (!w) {
        banner.className = "banner bad";
        banner.textContent = lang === "ar" ? "لم يتم العثور على العامل" : "WORKER NOT FOUND";
        pBox.innerHTML = `<p>${lang === "ar" ? "أدخل رقم عامل صحيح للبحث." : "Enter a valid Worker ID above."}</p>`;
        tbody.innerHTML = "";
        return;
      }
      const today = new Date(); today.setHours(0, 0, 0, 0);
      const list = db.trainings.filter(t => t.id.toUpperCase() === norm);
      let expired = 0;
      tbody.innerHTML = list.map(t => {
        const d = t.exp ? new Date(t.exp) : null;
        const isExp = d && !isNaN(d) && d < today;
        if (isExp) expired++;
        return `<tr class="${isExp ? "expired" : ""}"><td>${t.course}</td><td>${t.exp || "-"}</td><td>${isExp ? (lang === "ar" ? "منتهي" : "EXPIRED") : (lang === "ar" ? "ساري" : "VALID")}</td></tr>`;
      }).join("") || `<tr><td colspan="3">${lang === "ar" ? "لا توجد سجلات" : "No records"}</td></tr>`;
      banner.className = "banner " + (expired ? "bad" : "ok");
      banner.textContent = expired ? (lang === "ar" ? "إيقاف - شهادة منتهية" : "HOLD - EXPIRED TRAINING") : (lang === "ar" ? "مسموح بالدخول" : "GATE CLEARED");
      pBox.innerHTML = `<h2>${w.name} (${w.id})</h2><p>${w.role} • ${w.company}</p>`;
      renderQr(w.id);
    }

    function lookupSubmit() {
      const val = document.getElementById("qId").value.trim().toUpperCase();
      const u = new URL(window.location.href);
      u.searchParams.set("id", val);
      history.replaceState(null, "", u.toString());
      render(val);
      return false;
    }

    function toggleLang() {
      lang = lang === "en" ? "ar" : "en";
      document.documentElement.lang = lang;
      document.documentElement.dir = lang === "ar" ? "rtl" : "ltr";
      document.getElementById("btnLang").textContent = lang === "en" ? "عربي" : "EN";
      document.getElementById("btnSearch").textContent = lang === "en" ? "Search" : "بحث";
      document.getElementById("hTop").textContent = lang === "en" ? "ECH-JV PROJECT" : "مشروع ECH-JV";
      document.getElementById("hPill").textContent = lang === "en" ? "HSE TRAINING DIGITAL PASSPORT" : "الجواز الرقمي لتدريبات الصحة والسلامة والبيئة";
      document.getElementById("f1").textContent = lang === "en" ? "This passport is only for ECH-JV Site Internal training verification purposes" : "هذا الجواز مخصص فقط لأغراض التحقق الداخلي من التدريب في موقع ECH-JV";
      document.getElementById("f2").textContent = lang === "en" ? "Don't upload to any social Media Platform." : "يُمنع رفعه أو نشره على أي منصة من منصات التواصل الاجتماعي.";
      render(document.getElementById("qId").value || new URLSearchParams(location.search).get("id") || "EMP-101");
    }

    (async function init() {
      await loadData();
      const id = (new URLSearchParams(location.search).get("id") || "EMP-101").toUpperCase();
      document.getElementById("qId").value = id;
      render(id);
    })();
  </script>
</body>
</html>
