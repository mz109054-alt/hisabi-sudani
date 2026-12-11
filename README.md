# حسابي السوداني

تطبيق ويب عربي مستقل لإدارة الأرصدة والإشعارات البنكية السودانية، يعمل بالكامل داخل المتصفح ويحفظ البيانات محليًا.
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>حسابي السوداني | Sudan Smart Account</title>
  <style>
    :root {
      --primary: #065f46;
      --primary-light: #10b981;
      --gold: #d97706;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --danger: #dc2626;
      --warn: #f59e0b;
    }
    body.dark {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0; background: var(--bg); color: var(--text);
      padding-bottom: 84px; transition: 0.2s;
    }
    header {
      background: linear-gradient(135deg, #064e3b, #047857);
      color: #fff; padding: 18px 16px 24px;
      border-bottom: 3px solid var(--gold);
    }
    .header-top { display: flex; justify-content: space-between; align-items: center; }
    .badge-offline {
      background: rgba(255,255,255,0.15); padding: 4px 10px;
      border-radius: 20px; font-size: 12px; border: 1px solid rgba(217,119,6,0.6);
      color: #fff; cursor: pointer;
    }
    .total-box { margin-top: 14px; text-align: center; }
    .total-amount { font-size: 28px; font-weight: 800; color: #fde68a; }
    .container { padding: 14px; max-width: 600px; margin: auto; }
    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 14px; margin-bottom: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.04);
    }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .stat-in { color: #059669; font-weight: 700; }
    .stat-out { color: #dc2626; font-weight: 700; }
    .btn {
      background: var(--primary); color: #fff; border: none;
      padding: 11px 16px; border-radius: 10px; font-weight: 700;
      width: 100%; cursor: pointer; font-size: 14px;
    }
    .btn-gold { background: var(--gold); }
    .btn-outline {
      background: transparent; border: 1px solid var(--primary);
      color: var(--primary); padding: 8px 12px; border-radius: 8px; cursor: pointer;
    }
    body.dark .btn-outline { color: #34d399; border-color: #34d399; }
    textarea, input, select {
      width: 100%; padding: 10px; border-radius: 10px;
      border: 1px solid var(--border); background: var(--bg);
      color: var(--text); margin-bottom: 10px; font-size: 14px;
    }
    .tab-bar {
      position: fixed; bottom: 0; left: 0; right: 0;
      background: var(--card); border-top: 1px solid var(--border);
      display: flex; justify-content: space-around; padding: 8px 0; z-index: 50;
    }
    .tab-btn {
      background: none; border: none; color: var(--muted);
      font-size: 12px; font-weight: 700; cursor: pointer; padding: 6px 10px;
    }
    .tab-btn.active { color: var(--primary); border-bottom: 2px solid var(--gold); }
    body.dark .tab-btn.active { color: #34d399; }
    .section { display: none; }
    .section.active { display: block; }
    .status-pill {
      display: inline-block; padding: 3px 9px; border-radius: 999px;
      font-size: 11px; font-weight: 700;
    }
    .st-trusted { background: #dcfce7; color: #166534; }
    .st-dup { background: #fef3c7; color: #92400e; }
    .st-sus { background: #fee2e2; color: #991b1b; }
    .disclaimer {
      font-size: 12px; color: var(--warn); background: rgba(245,158,11,0.1);
      padding: 10px; border-radius: 10px; border-right: 3px solid var(--gold);
      margin-top: 8px;
    }
  </style>
</head>
<body>
  <header>
    <div class="header-top">
      <div>
        <strong style="font-size:18px;">حسابي السوداني</strong>
        <div style="font-size:11px; opacity:0.85;">Sudan Smart Account</div>
      </div>
      <div style="display:flex; gap:6px; align-items:center;">
        <button class="badge-offline" onclick="toggleDigits()" id="digitToggle">١٢٣ / 123</button>
        <button class="badge-offline" onclick="toggleTheme()">🌙/☀️</button>
      </div>
    </div>
    <div class="total-box">
      <div style="font-size:12px; opacity:0.9;">إجمالي الأرصدة المسجلة</div>
      <div class="total-amount" id="totalBalance">0 SDG</div>
    </div>
  </header>

  <div class="container">
    <div id="sec-home" class="section active">
      <div class="grid-2">
        <div class="card">
          <div style="font-size:12px; color:var(--muted);">الأموال الداخلة</div>
          <div class="stat-in" id="totalIn">0 SDG</div>
        </div>
        <div class="card">
          <div style="font-size:12px; color:var(--muted);">الأموال الخارجة</div>
          <div class="stat-out" id="totalOut">0 SDG</div>
        </div>
      </div>
      <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
        <span>إشعارات مشبوهة / مكررة</span>
        <strong style="color:var(--danger);" id="susCount">0</strong>
      </div>
      <h4 style="margin:10px 4px;">حساباتي البنكية</h4>
      <div id="banksList"></div>
    </div>

    <div id="sec-scan" class="section">
      <div class="card">
        <h4 style="margin-top:0;">فحص إشعار بنكي أو نص رسالة</h4>
        <select id="bankSelect"></select>
        <textarea id="notifText" rows="4" placeholder="الصق نص إشعار بنكك أو فيصل أو أم درمان هنا..."></textarea>
        <button class="btn" onclick="analyzeNotification()">تحليل الإشعار وكشف التزييف</button>
        <div style="display:flex; gap:6px; margin-top:8px;">
          <button class="btn-outline" style="flex:1;" onclick="fillSample('in')">تجربة إيداع</button>
          <button class="btn-outline" style="flex:1;" onclick="fillSample('out')">تجربة سحب</button>
          <button class="btn-outline" style="flex:1;" onclick="fillSample('fake')">تجربة مشبوه</button>
        </div>
        <div id="analysisResult" style="margin-top:12px;"></div>
        <div class="disclaimer">
          تنبيه أمني: التطبيق أداة مساعدة شخصية ولا يرتبط رسمياً بأي بنك. صورة الإشعار أو نص الرسالة ليست دليلاً قاطعاً على وصول الأموال؛ يرجى التأكد من تطبيق البنك الرسمي.
        </div>
      </div>
    </div>

    <div id="sec-history" class="section">
      <div class="card">
        <input type="text" id="searchInput" oninput="renderAll()" placeholder="بحث برقم العملية أو اسم البنك..." />
        <div id="txList"></div>
      </div>
    </div>

    <div id="sec-settings" class="section">
      <div class="card">
        <h4 style="margin-top:0;">إدارة الرصيد الافتتاحي / إضافة بنك</h4>
        <input type="text" id="newBankName" placeholder="اسم البنك (مثلاً: بنك الخرطوم - بنكك)" />
        <input type="number" id="newBankBalance" placeholder="الرصيد الافتتاحي بالجنيه السوداني" />
        <button class="btn btn-gold" onclick="addOrUpdateBank()">حفظ الحساب البنكي</button>
      </div>
      <div class="card">
        <h4 style="margin-top:0;">النسخ الاحتياطي والخصوصية</h4>
        <p style="font-size:12px; color:var(--muted);">
          جميع بياناتك محفوظة محلياً داخل هاتفك بدون إنترنت. التطبيق لا يطلب الرقم السري أو رمز OTP.
        </p>
        <button class="btn-outline" style="width:100%; margin-bottom:8px;" onclick="exportBackup()">تصدير نسخة احتياطية (JSON)</button>
        <button class="btn-outline" style="width:100%; color:var(--danger); border-color:var(--danger);" onclick="resetAllData()">مسح جميع البيانات</button>
      </div>
    </div>
  </div>

  <nav class="tab-bar">
    <button class="tab-btn active" onclick="switchTab('home', this)">الرئيسية</button>
    <button class="tab-btn" onclick="switchTab('scan', this)">فحص إشعار</button>
    <button class="tab-btn" onclick="switchTab('history', this)">السجل</button>
    <button class="tab-btn" onclick="switchTab('settings', this)">الإعدادات</button>
  </nav>

  <script>
    const STORAGE_KEY = 'hisabi_sd_v1';
    let useArabicDigits = false;

    const defaultState = {
      banks: [
        { id: 'bok', name: 'بنك الخرطوم (بنكك)', balance: 500000 },
        { id: 'faisal', name: 'بنك فيصل الإسلامي', balance: 0 },
        { id: 'onb', name: 'بنك أم درمان الوطني', balance: 0 },
        { id: 'nile', name: 'بنك النيل', balance: 0 },
        { id: 'sfb', name: 'البنك السوداني الفرنسي', balance: 0 },
        { id: 'tadamon', name: 'بنك التضامن الإسلامي', balance: 0 },
        { id: 'baraka', name: 'بنك البركة', balance: 0 }
      ],
      transactions: [],
      suspiciousCount: 0
    };

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY)) || defaultState;

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      renderAll();
    }

    function fmtNum(n) {
      const s = Number(n || 0).toLocaleString('en-US');
      if (!useArabicDigits) return s;
      return s.replace(/\d/g, d => '٠١٢٣٤٥٦٧٨٩'[d]);
    }

    function toggleDigits() {
      useArabicDigits = !useArabicDigits;
      renderAll();
    }

    function toggleTheme() {
      document.body.classList.toggle('dark');
    }

    function switchTab(tab, el) {
      document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById('sec-' + tab).classList.add('active');
      el.classList.add('active');
    }

    function fillSample(type) {
      const box = document.getElementById('notifText');
      if (type === 'in') {
        box.value = 'تم استلام مبلغ 100,000.00 SDG في حسابك عبر بنكك رقم العملية 98451203 بتاريخ 2026-12-11';
      } else if (type === 'out') {
        box.value = 'تم خصم مبلغ 50,000.00 SDG تحويل صادر رقم العملية 98451299 بتاريخ 2026-12-11';
      } else {
        box.value = 'مبروك ربحت تحويل 250000 جنيه اضغط الرابط لتأكيد الرمز السري OTP';
      }
    }

    function analyzeNotification() {
      const text = document.getElementById('notifText').value.trim();
      const bankId = document.getElementById('bankSelect').value;
      const bank = state.banks.find(b => b.id === bankId);
      const resBox = document.getElementById('analysisResult');

      if (!text) return;

      const amountMatch = text.replace(/,/g, '').match(/(\d+(?:\.\d+)?)/);
      const refMatch = text.match(/(?:رقم العملية|Ref|TRX|مرجع)[:\s#]*([A-Za-z0-9]{5,})/i);
      const refId = refMatch ? refMatch[1] : null;
      const amount = amountMatch ? parseFloat(amountMatch[1]) : 0;

      const isSuspiciousKeywords = /(otp|الرمز السري|اضغط الرابط|ربحت|تحديث بياناتك)/i.test(text);
      const isDuplicate = refId && state.transactions.some(t => t.refId === refId);

      if (isSuspiciousKeywords || !refId || amount <= 0) {
        state.suspiciousCount++;
        saveState();
        resBox.innerHTML = `<div class="card" style="border-color:var(--danger);">
          <span class="status-pill st-sus">إشعار مشبوه / مزيف محتمل</span>
          <p style="font-size:13px; margin:8px 0 0;">تم رفض تحديث الرصيد تلقائياً لغياب رقم مرجعي صحيح أو وجود مؤشرات احتيال.</p>
        </div>`;
        return;
      }

      if (isDuplicate) {
        state.suspiciousCount++;
        saveState();
        resBox.innerHTML = `<div class="card" style="border-color:var(--warn);">
          <span class="status-pill st-dup">إشعار مكرر</span>
          <p style="font-size:13px; margin:8px 0 0;">رقم العملية (${refId}) مسجل مسبقاً. تم منع تكرار احتساب المبلغ.</p>
        </div>`;
        return;
      }

      const isDebit = /(خصم|سحب|تحويل صادر|دفع|debit|sent)/i.test(text);
      const type = isDebit ? 'out' : 'in';

      if (type === 'in') bank.balance += amount;
      else bank.balance = Math.max(0, bank.balance - amount);

      state.transactions.unshift({
        id: Date.now(),
        bankName: bank.name,
        amount,
        type,
        refId,
        date: new Date().toLocaleString('ar-SD'),
        balanceAfter: bank.balance,
        status: 'موثوق المصدر (بانتظار مطابقة البنك)'
      });

      saveState();
      resBox.innerHTML = `<div class="card" style="border-color:var(--primary);">
        <span class="status-pill st-trusted">تم اعتماد العملية وتحديث الرصيد</span>
        <p style="font-size:13px; margin:8px 0 0;">
          ${type === 'in' ? 'إيداع' : 'سحب'}: <strong>${fmtNum(amount)} SDG</strong> | الرصيد الجديد: <strong>${fmtNum(bank.balance)} SDG</strong>
        </p>
      </div>`;
    }

    function addOrUpdateBank() {
      const name = document.getElementById('newBankName').value.trim();
      const bal = parseFloat(document.getElementById('newBankBalance').value || '0');
      if (!name) return;
      const existing = state.banks.find(b => b.name === name);
      if (existing) existing.balance = bal;
      else state.banks.push({ id: 'b_' + Date.now(), name, balance: bal });
      document.getElementById('newBankName').value = '';
      document.getElementById('newBankBalance').value = '';
      saveState();
    }

    function exportBackup() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'hisabi-sudani-backup.json';
      a.click();
    }

    function resetAllData() {
      localStorage.removeItem(STORAGE_KEY);
      state = JSON.parse(JSON.stringify(defaultState));
      saveState();
    }

    function renderAll() {
      const total = state.banks.reduce((sum, b) => sum + b.balance, 0);
      const totalIn = state.transactions.filter(t => t.type === 'in').reduce((s, t) => s + t.amount, 0);
      const totalOut = state.transactions.filter(t => t.type === 'out').reduce((s, t) => s + t.amount, 0);

      document.getElementById('totalBalance').textContent = fmtNum(total) + ' SDG';
      document.getElementById('totalIn').textContent = fmtNum(totalIn) + ' SDG';
      document.getElementById('totalOut').textContent = fmtNum(totalOut) + ' SDG';
      document.getElementById('susCount').textContent = fmtNum(state.suspiciousCount);

      document.getElementById('banksList').innerHTML = state.banks.map(b => `
        <div class="card" style="display:flex; justify-content:space-between; align-items:center;">
          <strong>${b.name}</strong>
          <span style="color:var(--primary); font-weight:800;">${fmtNum(b.balance)} SDG</span>
        </div>
      `).join('');

      document.getElementById('bankSelect').innerHTML = state.banks.map(b =>
        `<option value="${b.id}">${b.name}</option>`
      ).join('');

      const q = (document.getElementById('searchInput')?.value || '').toLowerCase();
      const filtered = state.transactions.filter(t =>
        t.bankName.toLowerCase().includes(q) || t.refId.toLowerCase().includes(q)
      );

      document.getElementById('txList').innerHTML = filtered.length
        ? filtered.map(t => `
          <div style="border-bottom:1px solid var(--border); padding:10px 0;">
            <div style="display:flex; justify-content:space-between;">
              <strong>${t.bankName}</strong>
              <span class="${t.type === 'in' ? 'stat-in' : 'stat-out'}">
                ${t.type === 'in' ? '+' : '-'}${fmtNum(t.amount)} SDG
              </span>
            </div>
            <div style="font-size:12px; color:var(--muted); margin-top:4px;">
              المرجع: ${t.refId} | ${t.date} | الرصيد بعد: ${fmtNum(t.balanceAfter)} SDG
            </div>
          </div>
        `).join('')
        : '<p style="font-size:13px; color:var(--muted); text-align:center;">لا توجد عمليات مسجلة بعد.</p>';
    }

    renderAll();
  </script>
</body>
</html>

## التشغيل

افتح ملف `index.html` مباشرة في المتصفح، أو شغّل خادمًا محليًا:

```bash
python3 -m http.server 8000
```

ثم افتح `http://localhost:8000`.

## النشر على GitHub Pages

من إعدادات المستودع، افتح **Settings > Pages**، واختر **GitHub Actions** كمصدر للنشر.
