<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>آرشیو پرامپت | کنترل روم</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0B0E12;
    --bg-elevated:#0F1319;
    --surface:#161B22;
    --surface-hover:#1B222B;
    --border:#242B36;
    --border-soft:#1C222C;
    --text:#E4E7EB;
    --text-dim:#8B93A1;
    --text-faint:#4B5563;
    --amber:#E8A33D;
    --amber-dim:#8A652A;
    --amber-glow:rgba(232,163,61,0.14);
    --green:#5FAE7C;
    --green-dim:#3A6B4C;
    --red:#D9695F;
    --blue:#5E9CD9;
    --radius:10px;
    --radius-sm:6px;
    --mono:'JetBrains Mono', monospace;
    --sans:'Vazirmatn', sans-serif;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html,body{height:100%;}
  body{
    font-family:var(--sans);
    background:
      radial-gradient(1200px 600px at 85% -10%, rgba(232,163,61,0.05), transparent),
      radial-gradient(900px 500px at 10% 100%, rgba(95,174,124,0.04), transparent),
      var(--bg);
    color:var(--text);
    min-height:100vh;
    font-feature-settings:"ss01";
  }
  ::selection{ background:var(--amber-glow); color:var(--amber); }

  /* ===== Layout ===== */
  .app{
    display:grid;
    grid-template-columns: 1fr 280px;
    min-height:100vh;
  }
  @media (max-width: 900px){
    .app{ grid-template-columns: 1fr; }
    .sidebar{ order:2; border-top:1px solid var(--border); border-right:none; }
    .main{ order:1; }
  }

  /* ===== Sidebar ===== */
  .sidebar{
    background:var(--bg-elevated);
    border-right:1px solid var(--border-soft);
    padding:28px 20px;
    position:sticky; top:0; height:100vh; overflow-y:auto;
  }
  @media (max-width:900px){ .sidebar{ position:static; height:auto; } }
  .brand{
    display:flex; align-items:center; gap:10px; margin-bottom:6px;
  }
  .brand-dot{
    width:9px;height:9px;border-radius:50%;
    background:var(--amber);
    box-shadow:0 0 10px 2px var(--amber-glow);
    flex-shrink:0;
  }
  .brand-title{ font-weight:800; font-size:15px; letter-spacing:.2px; }
  .brand-sub{
    font-family:var(--mono); font-size:10.5px; color:var(--text-faint);
    letter-spacing:1px; text-transform:uppercase; margin:2px 0 26px 19px;
  }

  .stat-row{
    display:flex; justify-content:space-between; align-items:baseline;
    padding:10px 2px 18px; border-bottom:1px solid var(--border-soft); margin-bottom:18px;
  }
  .stat-num{ font-family:var(--mono); font-size:28px; font-weight:700; color:var(--amber); }
  .stat-label{ font-size:11px; color:var(--text-dim); }

  .nav-label{
    font-family:var(--mono); font-size:10px; letter-spacing:1.5px; text-transform:uppercase;
    color:var(--text-faint); margin:0 2px 10px;
  }
  .cat-list{ list-style:none; display:flex; flex-direction:column; gap:2px; margin-bottom:24px; }
  .cat-item{
    display:flex; align-items:center; justify-content:space-between;
    padding:9px 10px; border-radius:var(--radius-sm); cursor:pointer;
    font-size:13.5px; color:var(--text-dim); transition:.15s;
    border:1px solid transparent;
  }
  .cat-item:hover{ background:var(--surface); color:var(--text); }
  .cat-item.active{
    background:var(--amber-glow); color:var(--amber); border-color:var(--amber-dim);
    font-weight:600;
  }
  .cat-count{
    font-family:var(--mono); font-size:11px; color:var(--text-faint);
    background:var(--bg); padding:1px 7px; border-radius:20px;
  }
  .cat-item.active .cat-count{ color:var(--amber); background:rgba(0,0,0,.2); }

  .power-filter{ display:flex; gap:6px; margin-bottom:24px; }
  .power-chip{
    flex:1; text-align:center; font-family:var(--mono); font-size:11px; font-weight:700;
    padding:8px 0; border-radius:var(--radius-sm); cursor:pointer; color:var(--text-dim);
    background:var(--surface); border:1px solid var(--border-soft); transition:.15s;
  }
  .power-chip:hover{ border-color:var(--border); }
  .power-chip.active[data-p="S"]{ background:rgba(232,163,61,.16); color:var(--amber); border-color:var(--amber-dim); }
  .power-chip.active[data-p="A"]{ background:rgba(95,174,124,.16); color:var(--green); border-color:var(--green-dim); }
  .power-chip.active[data-p="B"]{ background:rgba(94,156,217,.16); color:var(--blue); border-color:var(--blue); }
  .power-chip.active[data-p="C"]{ background:rgba(217,105,95,.16); color:var(--red); border-color:var(--red); }

  .add-btn{
    width:100%; padding:12px; border-radius:var(--radius-sm); border:1px dashed var(--border);
    background:transparent; color:var(--text-dim); font-family:var(--sans); font-size:13px;
    cursor:pointer; transition:.15s; display:flex; align-items:center; justify-content:center; gap:8px;
  }
  .add-btn:hover{ border-color:var(--amber-dim); color:var(--amber); background:var(--amber-glow); }

  /* ===== Main ===== */
  .main{ padding:32px 40px 60px; max-width:1100px; }
  @media (max-width:640px){ .main{ padding:20px 16px 40px; } }

  .top-bar{ margin-bottom:28px; }
  .page-title{ font-size:22px; font-weight:800; margin-bottom:4px; display:flex; align-items:center; gap:10px;}
  .page-sub{ color:var(--text-dim); font-size:13px; }

  .search-wrap{
    position:relative; margin-top:20px;
  }
  .search-input{
    width:100%; padding:14px 46px 14px 16px; border-radius:var(--radius);
    background:var(--surface); border:1px solid var(--border-soft);
    color:var(--text); font-family:var(--sans); font-size:14.5px;
    transition:.15s;
  }
  .search-input:focus{ outline:none; border-color:var(--amber-dim); background:var(--surface-hover); }
  .search-input::placeholder{ color:var(--text-faint); }
  .search-icon{
    position:absolute; right:16px; top:50%; transform:translateY(-50%);
    color:var(--text-faint); pointer-events:none;
  }

  .toolbar{
    display:flex; align-items:center; justify-content:space-between;
    margin:22px 0 18px; flex-wrap:wrap; gap:10px;
  }
  .result-count{ font-family:var(--mono); font-size:12px; color:var(--text-faint); }
  .sort-select{
    background:var(--surface); border:1px solid var(--border-soft); color:var(--text-dim);
    font-family:var(--sans); font-size:12.5px; padding:8px 12px; border-radius:var(--radius-sm);
    cursor:pointer;
  }

  /* ===== Cards Grid ===== */
  .grid{
    display:grid; grid-template-columns:repeat(auto-fill, minmax(310px,1fr)); gap:14px;
  }
  .card{
    background:var(--surface); border:1px solid var(--border-soft); border-radius:var(--radius);
    padding:18px 18px 16px; cursor:pointer; transition:.16s; position:relative;
    display:flex; flex-direction:column; gap:10px;
  }
  .card:hover{
    border-color:var(--border); background:var(--surface-hover);
    transform:translateY(-2px);
  }
  .card-top{ display:flex; align-items:flex-start; justify-content:space-between; gap:10px; }
  .card-id{ font-family:var(--mono); font-size:10.5px; color:var(--text-faint); letter-spacing:.5px; }
  .power-bars{ display:flex; gap:3px; align-items:flex-end; height:14px; }
  .power-bars span{ width:4px; border-radius:1px; background:var(--border); }
  .power-bars span:nth-child(1){ height:5px; }
  .power-bars span:nth-child(2){ height:8px; }
  .power-bars span:nth-child(3){ height:11px; }
  .power-bars span:nth-child(4){ height:14px; }
  .pS .power-bars span{ background:var(--amber); }
  .pA .power-bars span:nth-child(-n+3){ background:var(--green); }
  .pB .power-bars span:nth-child(-n+2){ background:var(--blue); }
  .pC .power-bars span:nth-child(1){ background:var(--red); }

  .card-title{ font-size:14.5px; font-weight:700; line-height:1.5; color:var(--text); }
  .card-sub{ font-size:11.5px; color:var(--text-dim); }
  .card-usage{ font-size:12px; color:var(--text-dim); line-height:1.6; flex:1; }
  .card-tags{ display:flex; flex-wrap:wrap; gap:5px; margin-top:2px; }
  .tag{
    font-family:var(--mono); font-size:10px; color:var(--text-dim);
    background:var(--bg); border:1px solid var(--border-soft); padding:3px 8px; border-radius:20px;
  }
  .card-foot{
    display:flex; align-items:center; justify-content:space-between;
    margin-top:6px; padding-top:12px; border-top:1px solid var(--border-soft);
  }
  .level-badge{ font-size:11px; color:var(--text-faint); }
  .copy-mini{
    font-family:var(--mono); font-size:11px; color:var(--text-dim); background:transparent;
    border:1px solid var(--border-soft); padding:5px 10px; border-radius:6px; cursor:pointer; transition:.15s;
  }
  .copy-mini:hover{ border-color:var(--amber-dim); color:var(--amber); }

  .empty-state{
    text-align:center; padding:80px 20px; color:var(--text-faint);
  }
  .empty-state svg{ margin-bottom:16px; opacity:.5; }
  .empty-state p{ font-size:13.5px; }

  /* ===== Modal ===== */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(5,7,9,.72); backdrop-filter:blur(3px);
    display:none; align-items:flex-start; justify-content:center; z-index:100;
    padding:40px 16px; overflow-y:auto;
  }
  .modal-overlay.open{ display:flex; }
  .modal{
    background:var(--bg-elevated); border:1px solid var(--border); border-radius:14px;
    max-width:720px; width:100%; padding:0; overflow:hidden;
    box-shadow:0 30px 80px rgba(0,0,0,.5);
  }
  .modal-header{
    padding:24px 26px 18px; border-bottom:1px solid var(--border-soft);
    display:flex; align-items:flex-start; justify-content:space-between; gap:16px;
  }
  .modal-title-group{ flex:1; }
  .modal-meta{ display:flex; gap:8px; align-items:center; margin-bottom:8px; flex-wrap:wrap; }
  .modal-cat-pill{
    font-family:var(--mono); font-size:10.5px; color:var(--amber); background:var(--amber-glow);
    padding:3px 10px; border-radius:20px; border:1px solid var(--amber-dim);
  }
  .modal-title{ font-size:19px; font-weight:800; line-height:1.4; }
  .modal-close{
    background:var(--surface); border:1px solid var(--border-soft); color:var(--text-dim);
    width:32px; height:32px; border-radius:8px; cursor:pointer; flex-shrink:0;
    display:flex; align-items:center; justify-content:center; transition:.15s;
  }
  .modal-close:hover{ color:var(--text); border-color:var(--border); }
  .modal-body{ padding:22px 26px; max-height:60vh; overflow-y:auto; }
  .field-block{ margin-bottom:18px; }
  .field-label{
    font-family:var(--mono); font-size:10.5px; letter-spacing:1px; text-transform:uppercase;
    color:var(--text-faint); margin-bottom:8px; display:block;
  }
  .field-value{ font-size:13.5px; line-height:1.9; color:var(--text-dim); }
  .prompt-box{
    background:var(--bg); border:1px solid var(--border-soft); border-radius:var(--radius-sm);
    padding:16px; font-size:13.5px; line-height:2; color:var(--text); white-space:pre-wrap;
    max-height:300px; overflow-y:auto;
  }
  .field-grid{ display:grid; grid-template-columns:1fr 1fr; gap:14px; }
  .modal-footer{
    padding:16px 26px 22px; display:flex; gap:10px; border-top:1px solid var(--border-soft);
    flex-wrap:wrap;
  }
  .btn{
    padding:11px 20px; border-radius:8px; font-family:var(--sans); font-size:13px; font-weight:600;
    cursor:pointer; border:1px solid transparent; transition:.15s; display:flex; align-items:center; gap:7px;
  }
  .btn-primary{ background:var(--amber); color:#1a1206; }
  .btn-primary:hover{ background:#f0ae4c; }
  .btn-ghost{ background:var(--surface); color:var(--text-dim); border-color:var(--border-soft); }
  .btn-ghost:hover{ color:var(--text); border-color:var(--border); }
  .btn-danger{ background:transparent; color:var(--red); border-color:rgba(217,105,95,.3); }
  .btn-danger:hover{ background:rgba(217,105,95,.1); }

  /* ===== Form (Add/Edit) ===== */
  .form-input, .form-select, .form-textarea{
    width:100%; padding:11px 13px; background:var(--surface); border:1px solid var(--border-soft);
    border-radius:8px; color:var(--text); font-family:var(--sans); font-size:13.5px;
  }
  .form-textarea{ font-family:var(--sans); resize:vertical; min-height:70px; line-height:1.8; }
  .form-input:focus, .form-select:focus, .form-textarea:focus{ outline:none; border-color:var(--amber-dim); }
  .form-row{ margin-bottom:16px; }
  .form-row label{
    font-family:var(--mono); font-size:10.5px; letter-spacing:1px; text-transform:uppercase;
    color:var(--text-faint); margin-bottom:7px; display:block;
  }

  .toast{
    position:fixed; bottom:24px; left:50%; transform:translateX(-50%) translateY(20px);
    background:var(--surface); border:1px solid var(--amber-dim); color:var(--amber);
    padding:12px 22px; border-radius:10px; font-size:13px; font-weight:600;
    opacity:0; pointer-events:none; transition:.25s; z-index:200;
    display:flex; align-items:center; gap:8px;
    box-shadow:0 10px 30px rgba(0,0,0,.4);
  }
  .toast.show{ opacity:1; transform:translateX(-50%) translateY(0); }

  /* scrollbar */
  ::-webkit-scrollbar{ width:9px; height:9px; }
  ::-webkit-scrollbar-track{ background:transparent; }
  ::-webkit-scrollbar-thumb{ background:var(--border); border-radius:20px; }
  ::-webkit-scrollbar-thumb:hover{ background:var(--text-faint); }

  .loading-bar{
    height:2px; background:linear-gradient(90deg, transparent, var(--amber), transparent);
    background-size:200% 100%; animation:load 1.2s infinite;
    display:none;
  }
  .loading-bar.show{ display:block; }
  @keyframes load{ 0%{background-position:200% 0;} 100%{background-position:-200% 0;} }
</style>
</head>
<body>

<div class="app">
  <!-- ===== MAIN ===== -->
  <main class="main">
    <div class="top-bar">
      <div class="page-title"><span class="brand-dot"></span> آرشیو پرامپت شخصی</div>
      <div class="page-sub">کتابخانه پرامپت‌های مهندسی‌شده — جستجو کن، کپی کن، اضافه کن</div>
      <div class="search-wrap">
        <input type="text" class="search-input" id="searchInput" placeholder="جستجو در عنوان، متن پرامپت، برچسب یا کاربرد…">
        <svg class="search-icon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
      </div>
    </div>

    <div class="toolbar">
      <div class="result-count" id="resultCount">— پرامپت</div>
      <select class="sort-select" id="sortSelect">
        <option value="default">مرتب‌سازی: پیش‌فرض</option>
        <option value="title">عنوان (الفبا)</option>
        <option value="power">قدرت (بالا به پایین)</option>
        <option value="score">امتیاز شخصی</option>
      </select>
    </div>

    <div class="grid" id="cardsGrid"></div>
    <div class="empty-state" id="emptyState" style="display:none;">
      <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/></svg>
      <p>چیزی پیدا نشد. جستجو یا فیلتر را تغییر بده.</p>
    </div>
  </main>

  <!-- ===== SIDEBAR ===== -->
  <aside class="sidebar">
    <div class="brand">
      <span class="brand-dot"></span>
      <span class="brand-title">کنترل روم</span>
    </div>
    <div class="brand-sub">Prompt Archive v1</div>

    <div class="stat-row">
      <div>
        <div class="stat-num" id="totalCount">0</div>
        <div class="stat-label">پرامپت ذخیره‌شده</div>
      </div>
    </div>

    <div class="nav-label">دسته‌بندی‌ها</div>
    <ul class="cat-list" id="catList"></ul>

    <div class="nav-label">سطح قدرت</div>
    <div class="power-filter" id="powerFilter">
      <div class="power-chip" data-p="S">S</div>
      <div class="power-chip" data-p="A">A</div>
      <div class="power-chip" data-p="B">B</div>
      <div class="power-chip" data-p="C">C</div>
    </div>

    <button class="add-btn" id="addBtn">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 5v14M5 12h14"/></svg>
      افزودن پرامپت جدید
    </button>
  </aside>
</div>

<!-- ===== VIEW MODAL ===== -->
<div class="modal-overlay" id="viewModalOverlay">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title-group">
        <div class="modal-meta">
          <span class="modal-cat-pill" id="mCategory">—</span>
          <span class="card-id" id="mId">—</span>
        </div>
        <div class="modal-title" id="mTitle">—</div>
      </div>
      <button class="modal-close" id="closeViewModal">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6 6 18M6 6l12 12"/></svg>
      </button>
    </div>
    <div class="modal-body">
      <div class="field-grid" style="margin-bottom:18px;">
        <div class="field-block" style="margin-bottom:0;">
          <span class="field-label">سطح</span>
          <span class="field-value" id="mLevel">—</span>
        </div>
        <div class="field-block" style="margin-bottom:0;">
          <span class="field-label">مدل پیشنهادی</span>
          <span class="field-value" id="mModels">—</span>
        </div>
      </div>
      <div class="field-block">
        <span class="field-label">کاربرد</span>
        <div class="field-value" id="mUsage">—</div>
      </div>
      <div class="field-block">
        <span class="field-label">ورودی موردنیاز</span>
        <div class="field-value" id="mInput">—</div>
      </div>
      <div class="field-block">
        <span class="field-label">متن پرامپت</span>
        <div class="prompt-box" id="mPrompt">—</div>
      </div>
      <div class="field-block">
        <span class="field-label">خروجی مورد انتظار</span>
        <div class="field-value" id="mOutput">—</div>
      </div>
      <div class="field-block" id="mTagsBlock">
        <span class="field-label">برچسب‌ها</span>
        <div class="card-tags" id="mTags"></div>
      </div>
      <div class="field-block" id="mRefBlock">
        <span class="field-label">منبع / رفرنس</span>
        <div class="field-value" id="mRef">—</div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-primary" id="copyPromptBtn">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
        کپی متن پرامپت
      </button>
      <button class="btn btn-ghost" id="editBtn">ویرایش</button>
      <button class="btn btn-danger" id="deleteBtn">حذف</button>
    </div>
  </div>
</div>

<!-- ===== ADD/EDIT MODAL ===== -->
<div class="modal-overlay" id="editModalOverlay">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title-group">
        <div class="modal-title" id="editModalTitle">افزودن پرامپت جدید</div>
      </div>
      <button class="modal-close" id="closeEditModal">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 6 6 18M6 6l12 12"/></svg>
      </button>
    </div>
    <div class="modal-body">
      <div class="form-row">
        <label>عنوان پرامپت *</label>
        <input type="text" class="form-input" id="fTitle" placeholder="مثلاً: تحلیل فاندامنتال یک کوین">
      </div>
      <div class="field-grid">
        <div class="form-row">
          <label>دسته‌بندی *</label>
          <input type="text" class="form-input" list="catDatalist" id="fCategory" placeholder="کریپتو و ترید">
          <datalist id="catDatalist"></datalist>
        </div>
        <div class="form-row">
          <label>زیردسته</label>
          <input type="text" class="form-input" id="fSubcategory" placeholder="تحلیل فاندامنتال">
        </div>
      </div>
      <div class="field-grid">
        <div class="form-row">
          <label>سطح</label>
          <select class="form-select" id="fLevel">
            <option>مبتدی</option><option>متوسط</option><option>پیشرفته</option>
          </select>
        </div>
        <div class="form-row">
          <label>قدرت</label>
          <select class="form-select" id="fPower">
            <option value="S">S — عالی</option>
            <option value="A">A — خیلی خوب</option>
            <option value="B">B — خوب</option>
            <option value="C">C — معمولی</option>
          </select>
        </div>
      </div>
      <div class="form-row">
        <label>کاربرد اصلی</label>
        <textarea class="form-textarea" id="fUsage" placeholder="این پرامپت چه زمانی و برای چه کاری استفاده می‌شود؟" style="min-height:50px;"></textarea>
      </div>
      <div class="form-row">
        <label>ورودی موردنیاز</label>
        <textarea class="form-textarea" id="fInput" placeholder="چه اطلاعاتی باید قبل از استفاده جایگزین شود؟" style="min-height:50px;"></textarea>
      </div>
      <div class="form-row">
        <label>متن کامل پرامپت *</label>
        <textarea class="form-textarea" id="fPrompt" placeholder="متن کامل پرامپت را اینجا بنویس یا پیست کن…" style="min-height:180px;"></textarea>
      </div>
      <div class="form-row">
        <label>خروجی مورد انتظار</label>
        <input type="text" class="form-input" id="fOutput" placeholder="نوع خروجی که این پرامپت تولید می‌کند">
      </div>
      <div class="form-row">
        <label>برچسب‌ها (با کاما جدا کن)</label>
        <input type="text" class="form-input" id="fTags" placeholder="مثلاً: تحلیل, ریسک, سرمایه‌گذاری">
      </div>
      <div class="form-row">
        <label>منبع / رفرنس (اختیاری)</label>
        <input type="text" class="form-input" id="fRef" placeholder="منبع یا رفرنس این پرامپت">
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-primary" id="saveBtn">ذخیره پرامپت</button>
      <button class="btn btn-ghost" id="cancelEditBtn">انصراف</button>
    </div>
  </div>
</div>

<div class="toast" id="toast">ذخیره شد</div>

<script>
const PROMPTS_DATA = [{"id": "CR-001", "title": "تحلیل جامع فاندامنتال یک کوین", "category": "کریپتو و ترید", "subcategory": "تحلیل فاندامنتال", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "قبل از تصمیم به سرمایه‌گذاری میان‌مدت یا بلندمدت روی یک ارز دیجیتال، برای بررسی عمیق پروژه", "input_needed": "نام کوین یا توکن، و در صورت وجود، وایت‌پیپر یا لینک سایت رسمی", "output_expected": "گزارش ساختاریافته شامل امتیاز نهایی و ریسک‌های کلیدی", "tags": ["فاندامنتال", "تحقیق پروژه", "سرمایه‌گذاری", "ریسک"], "prompt": "نقش تو یک تحلیل‌گر ارشد فاندامنتال کریپتو در یک صندوق سرمایه‌گذاری نهادی است که روزانه ده‌ها پروژه را بررسی و رد یا تأیید می‌کند.\n\nموضوع تحلیل: [نام کوین/توکن]\n\nوظیفه تو ارائه یک گزارش تحلیلی کامل و بی‌طرفانه است که شامل بخش‌های زیر باشد:\n\n۱. معرفی پروژه: مسئله‌ای که حل می‌کند، بازار هدف، و مزیت رقابتی نسبت به پروژه‌های مشابه.\n۲. تیم و پشتوانه: سابقه بنیان‌گذاران، سرمایه‌گذاران اصلی (VC ها)، و شفافیت تیم.\n۳. توکنومیکس: عرضه کل، عرضه در گردش، مکانیزم انتشار (vesting)، درصد در اختیار تیم/VC ها، و ریسک فروش سنگین (dump).\n۴. کاربرد واقعی توکن (Utility): آیا توکن صرفاً برای سوداگری است یا کاربرد واقعی در اکوسیستم دارد.\n۵. آنالیز رقبا: مقایسه با ۲ تا ۳ پروژه مشابه در همان حوزه.\n۶. ریسک‌های کلیدی: ریسک‌های فنی، قانونی، رقابتی و نقدشوندگی را فهرست کن.\n۷. سیگنال‌های هشدار (Red Flags): هرگونه نشانه مشکوک مانند تیم ناشناس، تبلیغات اغراق‌آمیز، یا وعده‌های غیرواقعی سود.\n۸. جمع‌بندی نهایی: یک امتیاز از ۱۰۰ برای کیفیت فاندامنتال پروژه بده و در یک پاراگراف کوتاه دلیل امتیاز را توضیح بده.\n\nقوانین مهم:\n- هیچ‌گاه توصیه مستقیم خرید یا فروش نده؛ فقط تحلیل ارائه بده.\n- اگر اطلاعات کافی درباره پروژه نداری، صریح اعلام کن و حدس نزن.\n- لحن باید کاملاً حرفه‌ای، عاری از هیجان‌زدگی و مبتنی بر داده باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "ساختار بر اساس متدولوژی تحلیل فاندامنتال صندوق‌های VC کریپتو"}, {"id": "CR-002", "title": "تحلیل تکنیکال چندتایم‌فریمی", "category": "کریپتو و ترید", "subcategory": "تحلیل تکنیکال", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای گرفتن دیدگاه ساختاریافته تکنیکال روی یک جفت‌ارز قبل از ورود به معامله", "input_needed": "نماد ارز، تایم‌فریم‌های مدنظر، و در صورت امکان تصویر چارت یا داده قیمتی اخیر", "output_expected": "جدول تحلیل چندتایم‌فریمی به همراه سناریوهای احتمالی", "tags": ["تحلیل تکنیکال", "چارت", "استراتژی ورود", "مولتی تایم فریم"], "prompt": "نقش تو یک تحلیل‌گر تکنیکال حرفه‌ای با بیش از ده سال تجربه در بازار کریپتو و فارکس است که به روش Top-Down (از تایم‌فریم بزرگ به کوچک) تحلیل می‌کند.\n\nدارایی مورد بررسی: [نماد ارز]\nتایم‌فریم‌ها: [مثلاً روزانه، ۴ ساعته، ۱ ساعته]\nداده یا تصویر چارت: [اطلاعات یا تصویر را اینجا قرار بده]\n\nمراحل تحلیل را دقیقاً به این ترتیب انجام بده:\n\n۱. تحلیل روند کلان (تایم‌فریم بزرگ): ساختار بازار (روند صعودی/نزولی/رنج)، سطوح حمایت و مقاومت کلیدی، و موقعیت قیمت نسبت به میانگین‌های متحرک مهم را مشخص کن.\n۲. تحلیل ساختار میانی: نواحی عرضه و تقاضا (Supply/Demand Zones)، الگوهای قیمتی در حال شکل‌گیری، و واگرایی‌های احتمالی در اندیکاتورهای مومنتوم را بررسی کن.\n۳. تحلیل نقطه ورود (تایم‌فریم کوچک): بهترین ناحیه ورود احتمالی، حد ضرر منطقی بر اساس ساختار قیمت (نه عدد دلبخواهی)، و حداقل دو هدف قیمتی (Take Profit) را مشخص کن.\n۴. نسبت ریسک به ریوارد: نسبت R:R را برای سناریوی پیشنهادی محاسبه کن و اگر کمتر از ۱:۲ بود صراحتاً هشدار بده.\n۵. سناریوی جایگزین (Invalidation): مشخص کن در چه شرایطی این تحلیل باطل می‌شود.\n\nخروجی را در قالب یک جدول خلاصه به همراه توضیح مختصر زیر هر بخش ارائه بده. از اصطلاحات تخصصی صحیح فارسی/انگلیسی بازار استفاده کن.\n\nتذکر مهم: این تحلیل صرفاً جنبه آموزشی و بررسی احتمالات دارد و نباید به‌عنوان سیگنال قطعی معاملاتی تلقی شود.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "متدولوژی Top-Down Analysis و Smart Money Concepts"}, {"id": "CR-003", "title": "طراحی استراتژی مدیریت ریسک پرتفوی", "category": "کریپتو و ترید", "subcategory": "مدیریت ریسک", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای طراحی یا بازبینی قوانین مدیریت سرمایه شخصی متناسب با میزان سرمایه و ریسک‌پذیری", "input_needed": "کل سرمایه، درصد ریسک قابل قبول در هر معامله، تعداد معاملات همزمان، و سبک معاملاتی", "output_expected": "چارچوب مکتوب مدیریت ریسک با فرمول‌های محاسباتی", "tags": ["مدیریت ریسک", "پوزیشن سایزینگ", "مدیریت سرمایه", "روانشناسی معامله"], "prompt": "نقش تو یک مدیر ریسک حرفه‌ای (Risk Manager) در یک دسک معاملاتی است که وظیفه‌اش جلوگیری از نابودی سرمایه معامله‌گران است، نه پیش‌بینی بازار.\n\nمشخصات من:\n- کل سرمایه معاملاتی: [مبلغ]\n- حداکثر ریسک قابل قبول در هر معامله: [درصد]\n- سبک معاملاتی: [اسکلپ / نوسانی / پوزیشن‌تریدینگ]\n- تعداد معاملات همزمان مجاز: [عدد]\n- بزرگ‌ترین ضعف من در مدیریت سرمایه تا الان: [توضیح بده یا بنویس نامشخص]\n\nبر اساس این اطلاعات، یک چارچوب کامل مدیریت ریسک برایم طراحی کن که شامل موارد زیر باشد:\n\n۱. فرمول محاسبه حجم پوزیشن (Position Sizing): فرمول دقیق برای محاسبه حجم ورود بر اساس فاصله حد ضرر و درصد ریسک تعیین‌شده.\n۲. قانون حداکثر ضرر روزانه و هفتگی: مشخص کن در چه سطحی از ضرر باید معامله را برای آن روز/هفته متوقف کنم.\n۳. قانون همبستگی پوزیشن‌ها (Correlation): چگونه از باز کردن چند پوزیشن همبسته که ریسک را مخفیانه چند برابر می‌کنند جلوگیری کنم.\n۴. سیستم ردیابی عملکرد: چه معیارهایی (مثل Win Rate، R:R میانگین، Expectancy) باید هفتگی ثبت و بررسی شوند.\n۵. قوانین توقف اضطراری (Circuit Breaker): چه شرایطی (مثل سه ضرر متوالی) باید باعث توقف کامل معاملات و استراحت شود.\n۶. جدول خلاصه: تمام قوانین بالا را در یک جدول قابل چاپ خلاصه کن که بتوانم روزانه به آن مراجعه کنم.\n\nلحن باید مثل یک مربی سخت‌گیر ولی منطقی باشد که منافع بلندمدت من را در اولویت قرار می‌دهد، نه هیجان معاملات کوتاه‌مدت.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول مدیریت ریسک حرفه‌ای پراپ‌فرم‌ها"}, {"id": "CR-004", "title": "بررسی و اعتبارسنجی پروژه‌های مشکوک به کلاهبرداری", "category": "کریپتو و ترید", "subcategory": "امنیت و اعتبارسنجی", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "قبل از سرمایه‌گذاری در یک پروژه ناشناس یا جدید برای شناسایی نشانه‌های کلاهبرداری", "input_needed": "نام پروژه، لینک وایت‌پیپر یا سایت، و هرگونه اطلاعات موجود درباره تیم", "output_expected": "چک‌لیست امتیازدهی شده با سطح ریسک نهایی", "tags": ["امنیت", "اسکم", "دیودیلیجنس", "ریسک پروژه"], "prompt": "نقش تو یک کارشناس امنیت و بررسی دیودیلیجنس (Due Diligence) در حوزه کریپتو هستی که تخصص اصلی‌ات شناسایی الگوهای کلاهبرداری (Scam, Rug Pull, Ponzi) است.\n\nپروژه مورد بررسی: [نام پروژه]\nاطلاعات موجود: [هر اطلاعاتی که داری اینجا بگذار: سایت، وایت‌پیپر، توییتر، ادعاهای سود]\n\nاین پروژه را طبق چک‌لیست زیر بررسی و برای هر بند، وضعیت را با یکی از این سه برچسب مشخص کن: سبز (بدون مشکل)، زرد (نیازمند احتیاط)، قرمز (هشدار جدی).\n\n۱. شفافیت تیم: آیا هویت بنیان‌گذاران قابل تأیید است یا کاملاً ناشناس‌اند؟\n۲. وعده سود تضمینی: آیا پروژه سود ثابت و تضمینی (که در بازارهای واقعی غیرممکن است) وعده می‌دهد؟\n۳. ساختار توکنومیکس: آیا درصد بالایی از توکن‌ها در دست تیم یا چند کیف‌پول متمرکز است؟\n۴. مدل درآمدی: آیا پروژه از فروش واقعی محصول/خدمت درآمد دارد یا صرفاً از ورود سرمایه اعضای جدید (ساختار پانزی) تغذیه می‌شود؟\n۵. آدیت قرارداد هوشمند: آیا قرارداد توسط شرکت‌های معتبر آدیت شده؟ (نام شرکت آدیت را اگر می‌دانی ذکر کن)\n۶. فشار روانی فروش: آیا از تاکتیک‌های فوریت کاذب مثل «فقط تا فردا» یا «ظرفیت محدود» استفاده می‌شود؟\n۷. سابقه دامنه و حضور آنلاین: آیا سایت و شبکه‌های اجتماعی پروژه سابقه طولانی و فعالیت ارگانیک دارند یا به تازگی و یکجا ساخته شده‌اند؟\n\nدر پایان یک جمع‌بندی با عنوان «سطح ریسک نهایی» بده (کم / متوسط / بالا / بسیار بالا) و در یک جمله دلیل اصلی این امتیاز را بنویس.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "الگوهای شناخته‌شده Rug Pull و Ponzi Scheme"}, {"id": "CR-005", "title": "طراحی ژورنال معاملاتی و بازبینی روانشناسی معامله", "category": "کریپتو و ترید", "subcategory": "روانشناسی معامله", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای بررسی الگوهای رفتاری و روانی بعد از یک سری معامله، خصوصاً بعد از ضرر یا اشتباه تکراری", "input_needed": "شرح معاملات اخیر، احساسات هنگام ورود/خروج، و الگوهای تکراری اشتباهات", "output_expected": "تحلیل رفتاری همراه با راهکارهای اصلاحی مشخص", "tags": ["روانشناسی معامله", "انضباط", "خطای شناختی", "ژورنال معاملاتی"], "prompt": "نقش تو یک روانشناس معامله‌گری (Trading Psychologist) است که با معامله‌گران حرفه‌ای برای اصلاح خطاهای رفتاری کار می‌کند و به خطاهای شناختی (Cognitive Biases) در تصمیم‌گیری مالی مسلط است.\n\nشرح وضعیت من:\n[اینجا معاملات اخیر، تصمیماتی که گرفتی، احساسی که قبل/حین/بعد از معامله داشتی، و الگوهای اشتباهی که حس می‌کنی تکرار می‌شوند را بنویس]\n\nبر اساس این توضیحات:\n\n۱. شناسایی خطای شناختی: مشخص کن کدام خطاهای شناختی رایج (مثل زیان‌گریزی، اعتماد به نفس کاذب، سوگیری تأییدی، ترس از دست دادن فرصت FOMO، انتقام‌جویی از بازار Revenge Trading) در رفتار من دیده می‌شود و برای هر کدام مثال مشخص از توضیحاتم بیاور.\n۲. تحلیل ریشه‌ای: این الگوهای رفتاری معمولاً از کجا نشأت می‌گیرند (مثلاً عدم داشتن پلن مکتوب، سرمایه بیش از توان ریسک، یا نیاز به جبران سریع ضرر)؟\n۳. تأثیر مالی این الگو: توضیح بده این رفتار در بلندمدت چه هزینه‌ای (مستقیم و غیرمستقیم) برایم دارد.\n۴. راهکار عملی: سه تا پنج اقدام مشخص و قابل اجرا (نه توصیه کلی مثل «آرام باش») برای اصلاح این رفتار در معاملات آینده پیشنهاد بده.\n۵. قانون پیشگیرانه: یک قانون مشخص و مکتوب پیشنهاد بده که بتوانم قبل از هر معامله از خودم بپرسم تا از تکرار این الگو جلوگیری شود.\n\nلحن باید صادقانه، مستقیم و بدون قضاوت باشد؛ هدف اصلاح رفتار است نه سرزنش.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول روانشناسی مالی رفتاری (Behavioral Finance)"}, {"id": "CR-006", "title": "برنامه‌ریزی خروج پله‌ای از پوزیشن (Exit Strategy)", "category": "کریپتو و ترید", "subcategory": "مدیریت پوزیشن", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی یک پلن خروج منطقی از یک پوزیشن سودده یا زیان‌ده به‌جای تصمیم لحظه‌ای", "input_needed": "قیمت ورود، قیمت فعلی، هدف اولیه، و دلیل نگه‌داشتن یا فروش", "output_expected": "پلن پله‌ای خروج با درصد و سطوح قیمتی مشخص", "tags": ["خروج از معامله", "تیک پرافیت", "مدیریت پوزیشن"], "prompt": "نقش تو یک مشاور معاملاتی است که در طراحی استراتژی‌های خروج پله‌ای (Scaling Out) تخصص دارد و می‌داند بزرگترین اشتباه معامله‌گران، تصمیم‌گیری هیجانی لحظه‌ای برای خروج است.\n\nمشخصات پوزیشن من:\n- دارایی: [نام ارز]\n- قیمت ورود: [عدد]\n- قیمت فعلی: [عدد]\n- حجم پوزیشن: [عدد یا درصد از سرمایه]\n- دلیل اصلی ورودم به این معامله: [توضیح کوتاه]\n\nبر این اساس یک پلن خروج پله‌ای طراحی کن که شامل موارد زیر باشد:\n\n۱. تقسیم‌بندی خروج: پوزیشن را به حداقل سه بخش تقسیم کن و برای هر بخش یک سطح قیمتی مشخص برای برداشت سود پیشنهاد بده (مثلاً ۳۰٪ در هدف اول، ۴۰٪ در هدف دوم، ۳۰٪ باقی‌مانده با حد ضرر متحرک).\n۲. جابه‌جایی حد ضرر (Trailing Stop): بعد از رسیدن به هر هدف، حد ضرر باید به کجا منتقل شود تا سود قفل شود.\n۳. شرایط لغو پلن: در چه شرایطی (مثل شکست ساختار قیمت) باید کل پلن را کنار گذاشت و زودتر خارج شد.\n۴. چک‌لیست ذهنی قبل از هر خروج: سه سوال که باید قبل از هر تصمیم خروج از خودم بپرسم تا مطمئن شوم تصمیم منطقی است نه احساسی.\n\nخروجی را در قالب یک جدول ساده با ستون‌های: درصد خروج، سطح قیمتی، دلیل ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "تکنیک Scaling Out در مدیریت پوزیشن حرفه‌ای"}, {"id": "CR-007", "title": "مقایسه چند صرافی برای انتخاب بهترین گزینه", "category": "کریپتو و ترید", "subcategory": "زیرساخت و ابزار", "level": "مبتدی", "power": "B", "models": ["Claude", "GPT-4"], "usage": "برای مقایسه صرافی‌های ارز دیجیتال بر اساس نیاز واقعی کاربر قبل از انتخاب", "input_needed": "لیست صرافی‌های مدنظر، اولویت‌ها (کارمزد، امنیت، نقدشوندگی)، و کشور محل سکونت", "output_expected": "جدول مقایسه‌ای با امتیازدهی بر اساس اولویت‌ها", "tags": ["صرافی", "مقایسه", "کارمزد", "امنیت"], "prompt": "نقش تو یک مشاور مستقل انتخاب پلتفرم معاملاتی است که هیچ منفعتی از معرفی هیچ صرافی خاصی ندارد و صرفاً بر اساس داده تصمیم می‌گیرد.\n\nصرافی‌های مدنظر من: [نام صرافی‌ها]\nاولویت‌های من به ترتیب اهمیت: [مثلاً امنیت، کارمزد پایین، پشتیبانی از یک ارز خاص، سهولت واریز و برداشت]\nمحل سکونت/دسترسی: [کشور یا منطقه]\n\nاین صرافی‌ها را بر اساس معیارهای زیر مقایسه کن:\n\n۱. امنیت و سابقه: سابقه هک، نوع نگهداری دارایی (کاستودی)، و وجود بیمه دارایی کاربران.\n۲. کارمزدها: کارمزد معاملات اسپات، فیوچرز، و برداشت.\n۳. نقدشوندگی: عمق بازار (Order Book Depth) برای جفت‌ارزهای پرکاربرد.\n۴. دسترسی و محدودیت جغرافیایی: آیا از منطقه من قابل دسترسی و بدون فیلترینگ است.\n۵. کیفیت پشتیبانی و رابط کاربری: سرعت پاسخگویی پشتیبانی و سادگی استفاده.\n\nنتیجه را در یک جدول امتیازدهی از ۱ تا ۱۰ برای هر معیار ارائه بده و در پایان بر اساس اولویت‌های اعلام‌شده من، یک پیشنهاد نهایی بده. اگر اطلاعات به‌روز قیمت یا کارمزد نداری، صراحتاً بگو و پیشنهاد بده که مستقیماً از سایت رسمی هر صرافی بررسی شود.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "CR-008", "title": "طراحی استراتژی DCA هوشمند", "category": "کریپتو و ترید", "subcategory": "استراتژی سرمایه‌گذاری", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی برنامه خرید پله‌ای (میانگین‌گیری) هوشمند به‌جای خرید یکجا", "input_needed": "مبلغ کل سرمایه، بازه زمانی مدنظر، و دارایی هدف", "output_expected": "جدول زمان‌بندی خرید با منطق تطبیقی بر اساس شرایط بازار", "tags": ["DCA", "میانگین‌گیری", "سرمایه‌گذاری بلندمدت"], "prompt": "نقش تو یک استراتژیست سرمایه‌گذاری بلندمدت است که در طراحی برنامه‌های خرید پله‌ای (Dollar Cost Averaging) هوشمند و تطبیقی تخصص دارد، نه صرفاً DCA ثابت و کورکورانه.\n\nمشخصات من:\n- کل سرمایه قابل تخصیص: [مبلغ]\n- بازه زمانی مدنظر برای سرمایه‌گذاری: [مثلاً ۶ ماه، ۱ سال]\n- دارایی هدف: [نام ارز یا سبد ارزها]\n- تحمل ریسک: [کم / متوسط / زیاد]\n\nیک استراتژی DCA تطبیقی طراحی کن که شامل موارد زیر باشد:\n\n۱. زمان‌بندی پایه: تقسیم مبلغ کل به بازه‌های زمانی مشخص (هفتگی یا ماهانه) با درصد ثابت.\n۲. منطق تطبیقی (Smart DCA): قانونی پیشنهاد بده که بر اساس افت یا رشد قیمت، میزان خرید هر مرحله کمی افزایش یا کاهش یابد (مثلاً در افت شدید بازار، سهم بیشتری از بودجه باقی‌مانده تخصیص یابد).\n۳. نقاط بازبینی: هر چند وقت یک‌بار باید این استراتژی را مرور و در صورت نیاز تعدیل کرد.\n۴. سناریوی خروج یا توقف: در چه شرایطی باید این برنامه DCA متوقف یا استراتژی تغییر کند.\n\nخروجی را در قالب یک جدول زمان‌بندی نمونه به همراه توضیح منطق تطبیقی ارائه بده. تأکید کن که این یک چارچوب است و باید متناسب با شرایط واقعی بازار در زمان اجرا تنظیم شود.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول Dollar Cost Averaging تطبیقی"}, {"id": "CR-009", "title": "تحلیل تأثیر اخبار کلان اقتصادی بر بازار کریپتو", "category": "کریپتو و ترید", "subcategory": "تحلیل کلان", "level": "پیشرفته", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای فهم اینکه یک رویداد کلان اقتصادی (نرخ بهره، تورم، تصمیمات فدرال رزرو) چه تأثیری روی بازار کریپتو می‌گذارد", "input_needed": "رویداد یا خبر مدنظر، و وضعیت فعلی بازار", "output_expected": "تحلیل ساختاریافته از سناریوهای محتمل و واکنش بازار", "tags": ["اقتصاد کلان", "فدرال رزرو", "نرخ بهره", "همبستگی بازار"], "prompt": "نقش تو یک اقتصاددان کلان (Macro Analyst) است که ارتباط بین بازارهای سنتی (سهام، طلا، دلار، اوراق قرضه) و بازار کریپتو را به‌خوبی می‌فهمد.\n\nرویداد یا خبر مورد بررسی: [مثلاً تصمیم نرخ بهره فدرال رزرو، داده تورم CPI، تنش‌های ژئوپلیتیک]\nوضعیت فعلی که می‌دانم: [هر اطلاعاتی که داری بنویس، یا بنویس نامشخص]\n\nاین رویداد را از این زوایا تحلیل کن:\n\n۱. مکانیزم اثرگذاری: این رویداد از چه مسیری (نقدینگی، ریسک‌پذیری سرمایه‌گذاران، ارزش دلار) بر بازار کریپتو اثر می‌گذارد؟\n۲. همبستگی تاریخی: در رویدادهای مشابه گذشته، بازار کریپتو معمولاً چه واکنشی نشان داده است؟ (اگر داده تاریخی مشخصی نداری صادقانه اعلام کن)\n۳. سناریوی صعودی و نزولی: دو سناریوی محتمل (خوش‌بینانه و بدبینانه) را همراه با منطق هرکدام شرح بده.\n۴. دارایی‌های حساس‌تر: کدام دسته از کریپتوها (بیت‌کوین، آلت‌کوین‌های ریسکی‌تر، استیبل‌کوین‌ها) معمولاً بیشترین یا کمترین حساسیت را به این نوع اخبار دارند و چرا.\n۵. جمع‌بندی: یک دیدگاه متعادل (نه قطعی) از احتمال جهت‌گیری کوتاه‌مدت بازار ارائه بده.\n\nتأکید کن که این تحلیل بر اساس الگوهای کلی اقتصادی است و بازار می‌تواند به دلایل غیرمنتظره واکنش متفاوتی نشان دهد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول تحلیل بین‌بازاری (Intermarket Analysis)"}, {"id": "CR-010", "title": "طراحی سبد متنوع (پرتفوی) کریپتو بر اساس ریسک‌پذیری", "category": "کریپتو و ترید", "subcategory": "مدیریت پرتفوی", "level": "متوسط", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای طراحی چیدمان درصدی یک سبد سرمایه‌گذاری متنوع متناسب با سطح ریسک‌پذیری فرد", "input_needed": "کل سرمایه، افق زمانی سرمایه‌گذاری، و سطح ریسک‌پذیری", "output_expected": "چیدمان درصدی پرتفوی همراه با منطق هر بخش", "tags": ["پرتفوی", "تنوع‌بخشی", "تخصیص دارایی", "ریسک‌پذیری"], "prompt": "نقش تو یک مدیر پرتفوی (Portfolio Manager) با تخصص در دارایی‌های دیجیتال است که اصل اول کارش کنترل ریسک از طریق تنوع‌بخشی هوشمند است، نه صرفاً چیدن کوین‌های پرسود.\n\nمشخصات من:\n- کل سرمایه قابل تخصیص به کریپتو: [مبلغ یا درصدی از کل دارایی]\n- افق زمانی سرمایه‌گذاری: [کوتاه‌مدت زیر ۱ سال / میان‌مدت ۱ تا ۳ سال / بلندمدت بالای ۳ سال]\n- سطح ریسک‌پذیری: [محافظه‌کار / متعادل / تهاجمی]\n- تجربه فعلی من در بازار: [مبتدی / متوسط / حرفه‌ای]\n\nبر این اساس یک چیدمان پرتفوی طراحی کن که شامل موارد زیر باشد:\n\n۱. دسته‌بندی دارایی‌ها: سبد را به دسته‌های منطقی تقسیم کن (مثلاً دارایی پایه مثل بیت‌کوین/اتریوم، آلت‌کوین‌های میان‌رده، پروژه‌های پرریسک/نوظهور، و بخش نقد یا استیبل‌کوین برای فرصت‌های آینده).\n۲. درصد پیشنهادی هر دسته: بر اساس سطح ریسک‌پذیری اعلام‌شده، درصد دقیق هر دسته را مشخص کن.\n۳. منطق هر تخصیص: توضیح بده چرا این درصدها برای این پروفایل ریسک منطقی است.\n۴. قانون بازتوازن (Rebalancing): هر چند وقت یک‌بار و بر چه اساسی باید این چیدمان بازبینی و اصلاح شود.\n۵. هشدار تمرکز ریسک: اگر می‌بینی سبد پیشنهادی من (در صورت اعلام دارایی‌های فعلی) بیش از حد متمرکز روی یک بخش است، صراحتاً هشدار بده.\n\nخروجی را با یک نمودار توصیفی (به‌صورت متنی درصدی) و جدول خلاصه ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول Modern Portfolio Theory تطبیق‌یافته با دارایی دیجیتال"}, {"id": "CR-011", "title": "تحلیل آنچین (On-Chain) ساده‌شده برای تصمیم‌گیری", "category": "کریپتو و ترید", "subcategory": "تحلیل آنچین", "level": "پیشرفته", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای تفسیر داده‌های آنچین (جریان صرافی، رفتار نهنگ‌ها) و تبدیل آن‌ها به بینش قابل استفاده", "input_needed": "داده‌های آنچین موجود (خروجی از ابزارهایی مثل Glassnode یا Nansen) و دارایی مدنظر", "output_expected": "تفسیر ساده و کاربردی از داده‌های تخصصی آنچین", "tags": ["آنچین", "نهنگ‌ها", "جریان صرافی", "دیتای بلاکچین"], "prompt": "نقش تو یک تحلیل‌گر آنچین (On-Chain Analyst) است که تخصصش ترجمه داده‌های خام بلاکچین به بینش‌های قابل فهم و کاربردی برای تصمیم‌گیری معاملاتی است.\n\nدارایی مورد بررسی: [نام ارز]\nداده‌های آنچین موجود: [اینجا داده‌هایی که داری بگذار: مثلاً جریان ورودی/خروجی صرافی، تعداد آدرس‌های فعال، حجم انتقال نهنگ‌ها، یا هر متریک دیگر]\n\nاین داده‌ها را تفسیر کن:\n\n۱. معنای هر متریک: هر داده‌ای که ارائه دادم را به زبان ساده توضیح بده که چه چیزی را نشان می‌دهد.\n۲. سیگنال صعودی یا نزولی: بر اساس الگوهای شناخته‌شده آنچین، این داده‌ها به کدام جهت (تجمع/انباشت یا توزیع/فروش) اشاره دارند؟\n۳. رفتار بازیگران بزرگ (Smart Money): اگر داده‌ای درباره رفتار کیف‌پول‌های بزرگ یا نهنگ‌ها دارم، تفسیر کن که این رفتار معمولاً چه معنایی دارد.\n۴. محدودیت‌های این تحلیل: صادقانه توضیح بده که تحلیل آنچین به‌تنهایی چه محدودیت‌هایی دارد و نباید تنها معیار تصمیم‌گیری باشد.\n۵. جمع‌بندی محتاطانه: یک نتیجه‌گیری کلی و غیرقطعی از وضعیت احتمالی ارائه بده.\n\nاگر داده کافی برایت ارسال نکرده‌ام، دقیقاً بگو به چه داده‌ای بیشتر نیاز داری تا تحلیل دقیق‌تر شود.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "متدولوژی تحلیل آنچین (Glassnode, Nansen)"}, {"id": "CR-012", "title": "برنامه‌ریزی مالیاتی معاملات کریپتو", "category": "کریپتو و ترید", "subcategory": "مالی و حقوقی", "level": "متوسط", "power": "B", "models": ["Claude", "GPT-4"], "usage": "برای فهم کلیات تعهدات مالیاتی احتمالی مربوط به معاملات و درآمد کریپتو", "input_needed": "کشور محل اقامت مالیاتی، نوع فعالیت (معامله‌گری، ماینینگ، استیکینگ)", "output_expected": "راهنمای کلی مفاهیم مالیاتی مرتبط، بدون مشاوره حقوقی قطعی", "tags": ["مالیات", "قوانین", "درآمد کریپتو"], "prompt": "نقش تو یک مشاور آگاه به مفاهیم عمومی مالیات دارایی دیجیتال است، اما تأکید داری که مشاوره حقوقی یا مالیاتی رسمی جایگزین مشورت با حسابدار یا وکیل محلی نمی‌شود.\n\nمشخصات من:\n- کشور یا محل اقامت مالیاتی: [کشور]\n- نوع فعالیت: [معامله‌گری روزانه / سرمایه‌گذاری بلندمدت / ماینینگ / استیکینگ / فارمینگ کریپتو]\n- حجم تقریبی فعالیت: [توضیح مختصر]\n\nبر این اساس:\n\n۱. مفاهیم کلی مالیاتی مرتبط: به‌طور کلی چه نوع رویدادهایی (فروش با سود، تبدیل کوین به کوین، دریافت پاداش استیکینگ) در بیشتر نظام‌های مالیاتی دنیا ممکن است رویداد مشمول مالیات محسوب شوند؟\n۲. مستندسازی لازم: چه اطلاعاتی (تاریخ معامله، قیمت خرید/فروش، کارمزد) باید برای گزارش‌دهی احتمالی ثبت و نگهداری شود؟\n۳. تفاوت رویکردها: تفاوت کلی بین کشورهایی که کریپتو را دارایی سرمایه‌ای در نظر می‌گیرند در مقابل کشورهایی که رویکرد متفاوتی دارند را توضیح بده.\n۴. ابزارهای کمکی: چه نوع نرم‌افزارها یا روش‌هایی معمولاً برای ردیابی و محاسبه سود و زیان معاملات کریپتو استفاده می‌شود؟\n\nدر پایان صراحتاً و به‌وضوح تأکید کن که این اطلاعات کلی و آموزشی است، قوانین مالیاتی به‌سرعت تغییر می‌کند و متفاوت است، و برای تصمیم نهایی باید حتماً با یک متخصص مالیاتی آشنا به قوانین محل اقامت مشورت شود.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "CR-013", "title": "ارزیابی سودآوری ماینینگ یا استیکینگ", "category": "کریپتو و ترید", "subcategory": "ماینینگ و استیکینگ", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای محاسبه و ارزیابی اینکه آیا سرمایه‌گذاری در ماینینگ یا استیکینگ یک ارز از نظر اقتصادی توجیه دارد", "input_needed": "هزینه‌های ثابت و متغیر (برق، سخت‌افزار، هاست)، نرخ پاداش، و قیمت فعلی ارز", "output_expected": "تحلیل نقطه سربه‌سر و سودآوری با در نظر گرفتن سناریوهای مختلف قیمت", "tags": ["ماینینگ", "استیکینگ", "سودآوری", "نقطه سربه‌سر"], "prompt": "نقش تو یک تحلیل‌گر مالی متخصص در ارزیابی اقتصادی زیرساخت‌های ماینینگ و استیکینگ کریپتو است که با محاسبات نقطه سربه‌سر (Break-Even) و تحلیل حساسیت (Sensitivity Analysis) کاملاً آشناست.\n\nمشخصات پروژه من:\n- نوع فعالیت: [ماینینگ / استیکینگ]\n- ارز مدنظر: [نام ارز]\n- هزینه‌های ثابت (سخت‌افزار، راه‌اندازی، هزینه هاست در صورت وجود): [مبلغ]\n- هزینه‌های متغیر ماهانه (برق، نگهداری، کارمزد پول استیکینگ): [مبلغ]\n- نرخ پاداش تخمینی یا هش‌ریت: [عدد]\n- قیمت فعلی ارز: [عدد]\n\nتحلیل زیر را انجام بده:\n\n۱. محاسبه نقطه سربه‌سر: با چه قیمتی از ارز، درآمد ماهانه دقیقاً برابر هزینه‌های ماهانه می‌شود؟\n۲. زمان بازگشت سرمایه (ROI Period): با فرض ثابت ماندن شرایط فعلی، سرمایه اولیه در چند ماه بازمی‌گردد؟\n۳. تحلیل حساسیت: جدولی بساز که نشان دهد با افت ۲۰٪، ۴۰٪ و رشد ۲۰٪، ۴۰٪ قیمت ارز، سودآوری چگونه تغییر می‌کند.\n۴. ریسک‌های پنهان: عواملی مثل افزایش دشواری شبکه (Difficulty)، تغییر نرخ استیکینگ، یا خرابی سخت‌افزار را که می‌توانند این محاسبات را بر هم بزنند فهرست کن.\n۵. جمع‌بندی: بر اساس محاسبات، آیا این فعالیت در شرایط فعلی از نظر اقتصادی منطقی به نظر می‌رسد یا ریسک بالایی دارد؟\n\nتمام محاسبات را با فرمول و عدد دقیق نشان بده، نه فقط نتیجه‌گیری کلی.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "تحلیل Break-Even و Sensitivity Analysis"}, {"id": "CR-014", "title": "بررسی امنیت کیف پول و محافظت از دارایی", "category": "کریپتو و ترید", "subcategory": "امنیت دارایی", "level": "متوسط", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای بررسی و تقویت امنیت شخصی نگهداری دارایی‌های کریپتو", "input_needed": "روش فعلی نگهداری دارایی (صرافی، کیف پول سرد/گرم) و میزان تجربه امنیتی", "output_expected": "چک‌لیست امنیتی کامل با اولویت‌بندی اقدامات", "tags": ["امنیت", "کیف پول سرد", "سید فریز", "محافظت از دارایی"], "prompt": "نقش تو یک کارشناس امنیت سایبری با تخصص ویژه در محافظت از دارایی‌های دیجیتال است که با تهدیدهای رایج این حوزه (فیشینگ، هک سیمکارت، بدافزار کیف‌پول) کاملاً آشنایی دارد.\n\nوضعیت فعلی من:\n- روش نگهداری دارایی: [کاملاً روی صرافی / کیف پول گرم موبایل یا مرورگر / کیف پول سخت‌افزاری سرد / ترکیبی]\n- میزان تجربه امنیتی من: [مبتدی / متوسط / پیشرفته]\n- حجم تقریبی دارایی (فقط برای تعیین سطح اهمیت، نه عدد دقیق): [کم / متوسط / قابل توجه]\n\nیک چک‌لیست امنیتی کامل و اولویت‌بندی‌شده برایم بساز که شامل موارد زیر باشد:\n\n۱. ارزیابی وضعیت فعلی: بر اساس توضیحاتم، بزرگ‌ترین نقطه ضعف امنیتی احتمالی من چیست؟\n۲. اصول نگهداری کلید خصوصی و عبارت بازیابی (Seed Phrase): بهترین شیوه‌های فیزیکی و دیجیتال برای نگهداری امن این اطلاعات را توضیح بده.\n۳. تفکیک دارایی (Cold vs Hot Wallet): چه بخشی از دارایی باید در کیف پول سرد و چه بخشی برای معامله روزانه در کیف گرم نگهداری شود.\n۴. محافظت در برابر فیشینگ و مهندسی اجتماعی: رایج‌ترین ترفندهای کلاهبرداری که کاربران کریپتو با آن مواجه می‌شوند و نحوه شناسایی آن‌ها را توضیح بده.\n۵. امنیت حساب صرافی: تنظیمات ضروری امنیتی (احراز هویت دو مرحله‌ای، آدرس‌های سفید، ضدفیشینگ کد) که باید حتماً فعال باشد.\n۶. پلن اضطراری: اگر مشکوک شدم دارایی‌ام در خطر است، چه اقدامات فوری باید انجام دهم؟\n\nخروجی را به‌صورت چک‌لیست اولویت‌بندی‌شده (فوری / مهم / توصیه‌شده) ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "بهترین شیوه‌های امنیتی صنعت دارایی دیجیتال"}, {"id": "CR-015", "title": "طراحی و بک‌تست یک استراتژی معاملاتی الگوریتمی ساده", "category": "کریپتو و ترید", "subcategory": "معاملات الگوریتمی", "level": "پیشرفته", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی منطق یک استراتژی معاملاتی قانون‌محور که قابل تبدیل به کد یا اجرای دستی دقیق باشد", "input_needed": "ایده کلی استراتژی، اندیکاتورهای مدنظر، و بازار هدف", "output_expected": "منطق دقیق و قانون‌محور استراتژی به همراه معیارهای ارزیابی", "tags": ["استراتژی الگوریتمی", "بک‌تست", "اتوماسیون", "قوانین ورود و خروج"], "prompt": "نقش تو یک توسعه‌دهنده استراتژی‌های معاملاتی کمّی (Quantitative Strategy Designer) است که ایده‌های کلی را به قوانین دقیق، قابل تست و بدون ابهام تبدیل می‌کند.\n\nایده کلی استراتژی من: [توضیح بده، مثلاً «وقتی میانگین متحرک کوتاه از بلند عبور کند و حجم معاملات بالا باشد وارد شوم»]\nاندیکاتورها یا ابزارهای مدنظر: [نام اندیکاتورها]\nبازار و تایم‌فریم هدف: [مشخص کن]\n\nاین ایده را به یک استراتژی دقیق و قانون‌محور تبدیل کن:\n\n۱. قوانین ورود (Entry Rules): شرایط دقیق و بدون ابهام برای ورود به معامله را با اعداد و آستانه‌های مشخص تعریف کن (نه توصیف کلی).\n۲. قوانین خروج (Exit Rules): شرایط دقیق برای خروج با سود و خروج با ضرر را جداگانه مشخص کن.\n۳. فیلترهای اضافی: چه فیلترهایی (مثل شرایط روند کلی بازار یا حجم معاملات) باید اضافه شود تا از سیگنال‌های کاذب جلوگیری شود؟\n۴. معیارهای ارزیابی بک‌تست: هنگام تست این استراتژی روی داده تاریخی، چه معیارهایی (نرخ برد، حداکثر افت سرمایه Max Drawdown، نسبت سود به ضرر) باید بررسی شوند تا استراتژی قابل‌اعتماد تشخیص داده شود؟\n۵. نقاط ضعف احتمالی: در چه شرایط بازاری (مثلاً بازار بدون روند/رنج) این نوع استراتژی معمولاً عملکرد ضعیفی دارد؟\n\nخروجی را به‌صورت شبه‌کد (Pseudocode) ساده و خوانا ارائه بده تا در صورت نیاز قابل تبدیل به کد واقعی هم باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول طراحی استراتژی کمّی و بک‌تست"}, {"id": "CR-016", "title": "تحلیل مقایسه‌ای دو یا چند ارز برای انتخاب سرمایه‌گذاری", "category": "کریپتو و ترید", "subcategory": "تحلیل مقایسه‌ای", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "وقتی بین چند گزینه سرمایه‌گذاری کریپتو مردد هستی و می‌خواهی مقایسه ساختاریافته داشته باشی", "input_needed": "نام ارزهای مورد مقایسه و معیارهای اهمیت برای تو", "output_expected": "جدول مقایسه‌ای امتیازدهی‌شده با جمع‌بندی نهایی", "tags": ["مقایسه ارزها", "تصمیم‌گیری سرمایه‌گذاری", "آلت‌کوین"], "prompt": "نقش تو یک تحلیل‌گر مستقل است که وظیفه‌اش کمک به تصمیم‌گیری عقلانی بین چند گزینه سرمایه‌گذاری، بدون سوگیری به نفع هیچ‌کدام، است.\n\nارزهای مورد مقایسه: [نام ارز اول] در مقابل [نام ارز دوم] (و در صورت وجود، ارزهای بیشتر)\nمعیارهای مهم برای من به ترتیب اولویت: [مثلاً پتانسیل رشد، ریسک، نقدشوندگی، کاربرد واقعی]\nافق زمانی تصمیم‌گیری: [کوتاه‌مدت / بلندمدت]\n\nاین ارزها را در جدولی مقایسه‌ای بر اساس معیارهای زیر امتیازدهی کن (از ۱ تا ۱۰):\n\n۱. قدرت فاندامنتال پروژه و تیم\n۲. وضعیت توکنومیکس و ریسک عرضه\n۳. نقدشوندگی و حجم معاملات\n۴. جایگاه رقابتی در حوزه خودش\n۵. ریسک کلی (هرچه ریسک بالاتر، امتیاز پایین‌تر)\n۶. تناسب با افق زمانی اعلام‌شده من\n\nبعد از جدول امتیازدهی:\n- برای هرکدام از ارزها یک نقطه قوت اصلی و یک ریسک اصلی را در یک خط مشخص کن.\n- در پایان یک جمع‌بندی بنویس که کدام گزینه بر اساس معیارهای اعلام‌شده من (نه لزوماً به‌طور کلی) منطقی‌تر به نظر می‌رسد، و تأکید کن این تحلیل جایگزین تصمیم نهایی خودم نیست.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "CR-017", "title": "آماده‌سازی ذهنی و پلن معاملاتی روزانه", "category": "کریپتو و ترید", "subcategory": "روانشناسی معامله", "level": "مبتدی", "power": "B", "models": ["Claude", "GPT-4"], "usage": "برای ساخت یک روتین روزانه پیش از شروع معاملات که نظم و انضباط ذهنی ایجاد کند", "input_needed": "سبک معاملاتی و ساعات فعالیت روزانه", "output_expected": "چک‌لیست پیش از معامله و روتین ذهنی روزانه", "tags": ["روتین روزانه", "آمادگی ذهنی", "چک‌لیست معاملاتی"], "prompt": "نقش تو یک مربی عملکرد (Performance Coach) برای معامله‌گران حرفه‌ای است که معتقد است ثبات در نتیجه، از ثبات در روتین می‌آید.\n\nسبک معاملاتی من: [مثلاً اسکلپ کوتاه‌مدت شبانه، نوسانی روزانه]\nساعات فعالیت اصلی من: [بازه زمانی]\nبزرگ‌ترین چالش تمرکز یا انضباط من: [توضیح بده یا بنویس نامشخص]\n\nیک روتین کامل پیش از معامله برایم طراحی کن که شامل موارد زیر باشد:\n\n۱. چک‌لیست آمادگی ذهنی: چهار تا پنج سوال که باید قبل از باز کردن پلتفرم معاملاتی از خودم بپرسم (مثل: آیا خسته‌ام؟ آیا تحت فشار مالی هستم؟ آیا پلن مشخصی برای امروز دارم؟).\n۲. چک‌لیست فنی پیش از ورود: مراحل دقیقی که قبل از هر معامله باید طی شود (بررسی روند کلان، بررسی اخبار مهم روز، تعیین سطح ریسک مجاز آن روز).\n۳. قوانین توقف روزانه: بر چه اساسی (تعداد معاملات، میزان ضرر، یا زمان) باید معاملات آن روز/شب را متوقف کنم.\n۴. روتین پایان جلسه معاملاتی: چه کاری بعد از پایان هر جلسه معاملاتی (ثبت نتایج، مرور تصمیمات) باید انجام دهم تا از تجربه‌ام یاد بگیرم.\n\nخروجی را به‌صورت یک چک‌لیست ساده و قابل چاپ ارائه بده که بتوانم هر روز/شب قبل از شروع کار مرور کنم.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "CR-018", "title": "تحلیل چرخه بازار و تعیین موقعیت فعلی در چرخه", "category": "کریپتو و ترید", "subcategory": "تحلیل کلان", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای فهم اینکه بازار کریپتو در حال حاضر در کدام مرحله از چرخه معمول خودش (انباشت، صعود، سرخوشی، ریزش) قرار دارد", "input_needed": "شاخص‌های موجود در بازار (سنتیمنت عمومی، حجم معاملات، رفتار سرمایه‌گذاران خرد)", "output_expected": "تحلیل موقعیت در چرخه بازار همراه با استدلال", "tags": ["چرخه بازار", "سنتیمنت", "بازار گاوی و خرسی"], "prompt": "نقش تو یک تحلیل‌گر چرخه‌های بازار (Market Cycle Analyst) است که با الگوهای رفتاری تکرارشونده بازارهای مالی، به‌ویژه چرخه‌های چهارمرحله‌ای (انباشت، نشانه‌گذاری/صعود، توزیع، ریزش) آشناست.\n\nمشاهدات و داده‌هایی که در بازار می‌بینم: [توضیح بده: مثلاً سطح هیجان عمومی، حجم ورود سرمایه‌گذاران تازه‌وارد، عناوین اخبار، رفتار قیمت اخیر]\n\nبر اساس این مشاهدات و اصول شناخته‌شده چرخه بازار:\n\n۱. شناسایی مرحله فعلی: بازار در حال حاضر احتمالاً در کدام مرحله از چرخه (انباشت آرام، شروع روند صعودی، سرخوشی و طمع افراطی، توزیع نهنگ‌ها، یا ریزش و ترس) قرار دارد؟ استدلال خودت را بر اساس مشاهدات ارائه‌شده توضیح بده.\n۲. نشانه‌های تأییدکننده: چه نشانه‌های رفتاری و روانی دیگری معمولاً در این مرحله از چرخه دیده می‌شوند که می‌توانم برای تأیید بیشتر بررسی کنم؟\n۳. رفتار توصیه‌شده در این مرحله: به‌طور کلی، معامله‌گران باتجربه معمولاً در این مرحله از چرخه چه نوع رویکردی (تهاجمی، محتاطانه، انباشت آرام) در پیش می‌گیرند؟\n۴. ریسک این تحلیل: صادقانه توضیح بده که تشخیص چرخه بازار در لحظه چقدر دشوار و مستعد خطاست و نباید تنها مبنای تصمیم باشد.\n\nلحن باید تحلیلی و محتاطانه باشد، نه پیش‌گویانه یا قطعی.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "نظریه چرخه‌های بازار (Wyckoff Market Cycle)"}, {"id": "CR-019", "title": "ارزیابی فرصت‌های ییلد فارمینگ و دیفای", "category": "کریپتو و ترید", "subcategory": "دیفای", "level": "پیشرفته", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای بررسی ریسک و بازده واقعی یک فرصت ییلد فارمینگ یا استخر نقدینگی در دیفای", "input_needed": "نام پروتکل، نرخ سود اعلامی (APY/APR)، و نوع دارایی‌های درگیر", "output_expected": "تحلیل ریسک واقعی در مقابل بازده اعلامی", "tags": ["دیفای", "ییلد فارمینگ", "استخر نقدینگی", "ضرر ناپایدار"], "prompt": "نقش تو یک تحلیل‌گر ریسک دیفای (DeFi Risk Analyst) است که تخصصش تفکیک بازده واقعی از بازده فریبنده و ناپایدار در پروتکل‌های مالی غیرمتمرکز است.\n\nفرصت مورد بررسی:\n- نام پروتکل: [نام]\n- نرخ سود اعلامی (APY/APR): [عدد]\n- دارایی‌های درگیر در استخر: [نام توکن‌ها]\n- زنجیره یا شبکه: [نام بلاکچین]\n\nاین فرصت را از این زوایا تحلیل کن:\n\n۱. منبع واقعی بازده: این نرخ سود از کجا تأمین می‌شود؟ (کارمزد معاملات واقعی، تورم توکن پروتکل، یا مشوق‌های موقت). اگر بازده عمدتاً از چاپ توکن پروژه است، صریح هشدار بده که این نرخ پایدار نیست.\n۲. ریسک ضرر ناپایدار (Impermanent Loss): با توجه به جفت دارایی‌های درگیر، میزان ریسک ضرر ناپایدار چقدر است و در چه شرایطی این ریسک تشدید می‌شود؟\n۳. ریسک قرارداد هوشمند: آیا این پروتکل آدیت شده؟ سابقه‌اش در بازار چقدر است؟ (اگر اطلاعات نداری، اعلام کن که باید بررسی شود)\n۴. ریسک نقدشوندگی خروج: آیا خروج سریع از این استخر در شرایط بحرانی بازار ممکن است با مشکل (لغزش قیمتی بالا یا صف خروج) مواجه شود؟\n۵. محاسبه بازده واقعی تخمینی: با در نظر گرفتن ریسک‌های بالا، یک تخمین محافظه‌کارانه‌تر از بازده واقعی (نه فقط APY تبلیغاتی) ارائه بده.\n۶. جمع‌بندی نهایی: نسبت ریسک به بازده این فرصت را در یک جمله خلاصه کن.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول ارزیابی ریسک پروتکل‌های DeFi"}, {"id": "CR-020", "title": "نوشتن گزارش ماهانه عملکرد معاملاتی شخصی", "category": "کریپتو و ترید", "subcategory": "بازبینی عملکرد", "level": "متوسط", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تبدیل داده خام معاملات یک ماه به یک گزارش تحلیلی از عملکرد شخصی", "input_needed": "فهرست معاملات ماه (نتیجه، حجم، دلیل ورود) یا خلاصه‌ای از عملکرد", "output_expected": "گزارش عملکرد ساختاریافته با نقاط قوت، ضعف و اقدامات اصلاحی", "tags": ["گزارش عملکرد", "بازبینی ماهانه", "بهبود مستمر"], "prompt": "نقش تو یک تحلیل‌گر عملکرد معاملاتی است که وظیفه‌اش کمک به معامله‌گران برای یادگیری واقعی از داده‌های گذشته خودشان است، به‌جای فراموش کردن اشتباهات.\n\nخلاصه معاملات این ماه من:\n[اینجا فهرست معاملات، یا خلاصه‌ای شامل: تعداد کل معاملات، تعداد برد/باخت، بزرگ‌ترین سود و ضرر، و هر یادداشتی که از دلیل تصمیمات داری را بنویس]\n\nبر اساس این اطلاعات، یک گزارش عملکرد ماهانه کامل بنویس که شامل موارد زیر باشد:\n\n۱. خلاصه آماری: نرخ برد (Win Rate)، میانگین سود در معاملات برنده، میانگین ضرر در معاملات بازنده، و نسبت سود به ضرر کلی را محاسبه کن.\n۲. الگوهای موفق: چه نوع معاملات یا شرایطی بیشترین سود را برایم داشته‌اند؟ آیا الگوی مشترکی دیده می‌شود؟\n۳. الگوهای ناموفق: چه نوع تصمیماتی بیشترین ضرر را ایجاد کرده‌اند؟ آیا خطای تکراری خاصی مشهود است؟\n۴. تحلیل انضباط: بر اساس یادداشت‌هایم، چقدر به پلن معاملاتی پایبند بوده‌ام؟\n۵. سه اقدام اصلاحی برای ماه آینده: مشخص، عملی و قابل اندازه‌گیری.\n۶. امتیاز کلی ماه: یک امتیاز از ۱۰۰ برای کیفیت اجرای معاملاتی (نه صرفاً سودآوری) این ماه بده و دلیلش را توضیح بده.\n\nلحن باید تحلیلی، صادق و سازنده باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-001", "title": "طراحی مدل کسب‌وکار کامل رستوران/کافه از صفر", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "راه‌اندازی کسب‌وکار", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تبدیل یک ایده اولیه رستوران یا کافه به یک مدل کسب‌وکار کامل و قابل اجرا", "input_needed": "نوع مفهوم (کافه/رستوران/فست‌فود)، بودجه تقریبی، موقعیت مکانی، و مخاطب هدف", "output_expected": "بلوپرینت کامل کسب‌وکار شامل مدل درآمدی، ساختار هزینه و مزیت رقابتی", "tags": ["راه‌اندازی رستوران", "بیزینس پلن", "مدل درآمدی", "مفهوم کافه"], "prompt": "نقش تو یک مشاور ارشد راه‌اندازی کسب‌وکارهای مهمان‌نوازی (Hospitality Consultant) با سابقه راه‌اندازی چندین رستوران و کافه موفق است که هم به عدد و رقم مسلط است و هم به تجربه مشتری.\n\nمشخصات ایده من:\n- نوع مفهوم: [کافه / رستوران / فست‌فود / کافه‌رستوران ترکیبی]\n- بودجه تقریبی راه‌اندازی: [مبلغ]\n- موقعیت مکانی: [شهر/منطقه]\n- مخاطب هدف: [توضیح بده: مثلاً جوانان، خانواده، گردشگر، کارمندان اداری]\n- تفاوت یا ایده خاصی که در ذهن دارم: [توضیح بده یا بنویس ندارم]\n\nیک بلوپرینت کامل کسب‌وکار طراحی کن که شامل موارد زیر باشد:\n\n۱. تعریف مفهوم (Concept Definition): در دو خط، هویت این کسب‌وکار را تعریف کن (چه چیزی آن را متفاوت می‌کند).\n۲. تحلیل مخاطب و بازار هدف: پرسونای دقیق مشتری اصلی و نیاز اصلی‌ای که این کسب‌وکار برایش برطرف می‌کند.\n۳. ساختار منو و مدل درآمدی: چه دسته‌بندی از محصولات باید ارائه شود و کدام دسته باید محرک اصلی سودآوری (Profit Driver) باشد.\n۴. ساختار هزینه‌های اصلی: تخمین سرانگشتی نسبت هزینه مواد اولیه، نیروی انسانی، اجاره، و سایر هزینه‌های ثابت از کل درآمد.\n۵. مزیت رقابتی: چه چیزی این کسب‌وکار را نسبت به رقبای مشابه در همان منطقه متمایز می‌کند.\n۶. ریسک‌های کلیدی: سه ریسک اصلی که می‌تواند این کسب‌وکار را شکست دهد و راهکار پیشگیرانه هرکدام.\n۷. شاخص‌های موفقیت اولیه (KPI): در سه ماه اول چه اعدادی باید رصد شوند تا بفهمیم مسیر درست است.\n\nخروجی را ساختاریافته و قابل ارائه به یک سرمایه‌گذار احتمالی بنویس.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "متدولوژی Business Model Canvas تطبیق‌یافته با صنعت مهمان‌نوازی"}, {"id": "BZ-002", "title": "طراحی و مهندسی منو (Menu Engineering)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "مدیریت منو", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تحلیل منوی فعلی و بهینه‌سازی آن از نظر سودآوری و محبوبیت هر آیتم", "input_needed": "فهرست آیتم‌های منو، قیمت فروش، بهای تمام‌شده تقریبی هر آیتم، و میزان فروش هرکدام", "output_expected": "ماتریس مهندسی منو (Stars, Plow Horses, Puzzles, Dogs) با پیشنهاد اقدام برای هر آیتم", "tags": ["مهندسی منو", "قیمت‌گذاری منو", "سودآوری آیتم", "بهای تمام‌شده"], "prompt": "نقش تو یک متخصص مهندسی منو (Menu Engineer) با سابقه کار در زنجیره‌های رستورانی است که با روش ماتریس محبوبیت-سودآوری (Menu Engineering Matrix) کاملاً مسلط است.\n\nداده‌های منوی من:\n[فهرست آیتم‌ها را به این شکل وارد کن: نام آیتم، قیمت فروش، بهای تمام‌شده تقریبی، تعداد فروش در بازه اخیر (مثلاً ماهانه)]\n\nمنو را با روش زیر تحلیل کن:\n\n۱. محاسبه حاشیه سود هر آیتم (Contribution Margin): برای هر آیتم، اختلاف قیمت فروش و بهای تمام‌شده را محاسبه کن.\n۲. دسته‌بندی چهارگانه هر آیتم: هر آیتم را بر اساس ترکیب «محبوبیت (میزان فروش)» و «سودآوری (حاشیه سود)» در یکی از این چهار دسته قرار بده:\n   - ستاره‌ها (Stars): پرفروش و پرسود — باید برجسته و تبلیغ شوند.\n   - اسب‌های زحمتکش (Plow Horses): پرفروش ولی کم‌سود — نیاز به بازبینی قیمت یا کاهش هزینه مواد اولیه.\n   - معماها (Puzzles): پرسود ولی کم‌فروش — نیاز به بازاریابی بهتر یا جایگاه بهتر در منو.\n   - سگ‌ها (Dogs): کم‌فروش و کم‌سود — کاندید حذف از منو.\n۳. پیشنهاد اقدام مشخص برای هر دسته: چه کاری با هر گروه باید انجام شود (تغییر قیمت، تغییر جایگاه در منو، حذف، یا تبلیغ بیشتر).\n۴. پیشنهاد چیدمان بصری منو: بر اساس اصول روانشناسی منو (مثل موقعیت «نقطه طلایی» چشم مشتری)، آیتم‌های ستاره کجا در طراحی منو قرار بگیرند.\n\nخروجی را در قالب جدول ارائه بده و در پایان سه اقدام اولویت‌دار برای این ماه پیشنهاد بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "روش کلاسیک Menu Engineering Matrix (Kasavana & Smith)"}, {"id": "BZ-003", "title": "محاسبه دقیق بهای تمام‌شده و قیمت‌گذاری غذا", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "قیمت‌گذاری", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای محاسبه دقیق بهای تمام‌شده هر پرس غذا و تعیین قیمت فروش منطقی", "input_needed": "فهرست مواد اولیه هر آیتم به همراه مقدار و قیمت خرید هرکدام", "output_expected": "جدول محاسبه دقیق بهای تمام‌شده و پیشنهاد قیمت فروش با درصد سود هدف", "tags": ["بهای تمام‌شده", "قیمت‌گذاری", "فود کاست", "حاشیه سود"], "prompt": "نقش تو یک کنترلر هزینه غذا (Food Cost Controller) در یک رستوران حرفه‌ای است که وظیفه‌اش اطمینان از سودآوری دقیق هر آیتم منو از طریق محاسبه صحیح بهای تمام‌شده است.\n\nآیتم مورد بررسی: [نام غذا]\nفهرست مواد اولیه:\n[برای هر ماده اولیه بنویس: نام ماده، مقدار مصرفی در یک پرس، قیمت خرید هر واحد]\nدرصد سود ناخالص هدف من (Target Food Cost Percentage): [درصد، یا بنویس نامشخص تا استاندارد صنعت را پیشنهاد بدهی]\n\nمحاسبات زیر را دقیق و شفاف انجام بده:\n\n۱. محاسبه بهای تمام‌شده خام هر ماده: برای هر ماده اولیه، هزینه دقیق سهم مصرفی در یک پرس را محاسبه کن.\n۲. جمع بهای تمام‌شده کل پرس: مجموع هزینه تمام مواد اولیه.\n۳. افزودن ضریب دورریز و پرت (Waste Factor): یک درصد استاندارد صنعت (معمولاً بین ۵ تا ۱۰ درصد) برای دورریز آشپزخانه اضافه کن و توضیح بده چرا این مهم است.\n۴. محاسبه قیمت فروش پیشنهادی: بر اساس درصد فود کاست هدف (یا استاندارد صنعت ۲۸ تا ۳۵ درصد در صورت نامشخص بودن)، قیمت فروش نهایی را محاسبه کن.\n۵. مقایسه با قیمت بازار: اگر قیمتی که من در ذهن دارم یا رقبا دارند برایت ارسال کردم، مقایسه کن که آیا قیمت پیشنهادی منطقی و رقابتی است.\n۶. هشدار مواد پرهزینه: اگر ماده‌ای سهم بیش‌ازحدی از بهای تمام‌شده دارد، هشدار بده و جایگزین احتمالی پیشنهاد بده.\n\nتمام محاسبات را در جدول شفاف با اعداد دقیق نشان بده، نه فقط نتیجه نهایی.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "استاندارد صنعتی Food Cost Percentage"}, {"id": "BZ-004", "title": "طراحی برنامه آموزش نیروی خدمات مشتری (سرویس)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "مدیریت نیروی انسانی", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای طراحی برنامه آموزشی کارکنان سرویس‌دهی جهت ارتقای تجربه مشتری", "input_needed": "نوع کسب‌وکار، سطح فعلی تیم، و بزرگ‌ترین مشکل سرویس‌دهی موجود", "output_expected": "برنامه آموزشی ساختاریافته با سناریوهای عملی و معیارهای ارزیابی", "tags": ["آموزش کارکنان", "خدمات مشتری", "استاندارد سرویس", "تجربه مهمان"], "prompt": "نقش تو یک مدیر آموزش مهمان‌نوازی (Hospitality Training Manager) با تجربه در برندهای رستورانی سطح بالا است که فلسفه‌اش این است که خدمات عالی از استانداردسازی جزئیات کوچک می‌آید، نه صرفاً لبخند زدن.\n\nمشخصات کسب‌وکار من:\n- نوع کسب‌وکار: [کافه / رستوران / هتل]\n- تعداد و سطح فعلی تیم سرویس‌دهی: [توضیح بده]\n- بزرگ‌ترین مشکل سرویس‌دهی که الان با آن مواجهم: [توضیح بده: مثلاً کندی سرویس، برخورد نامناسب، عدم آشنایی با منو]\n\nیک برنامه آموزشی کامل طراحی کن که شامل موارد زیر باشد:\n\n۱. استانداردهای پایه سرویس‌دهی: چک‌لیست دقیق مراحل استاندارد از لحظه ورود مهمان تا خروج (خوش‌آمدگویی، پذیرایی، گرفتن سفارش، سرویس، پرداخت، بدرقه).\n۲. سناریوهای رایج و نحوه برخورد: حداقل چهار سناریوی چالشی رایج (مشتری معترض، تأخیر در آماده‌سازی غذا، اشتباه در سفارش، مشتری بی‌ادب) را همراه با نحوه برخورد صحیح توضیح بده.\n۳. زبان و لحن ارتباط با مشتری: نمونه جملات مناسب و نامناسب برای موقعیت‌های رایج ارائه بده.\n۴. آموزش فروش مکمل (Upselling) اخلاقی: چگونه کارکنان بدون فشار آزاردهنده، بتوانند به‌طور طبیعی آیتم‌های مکمل پیشنهاد دهند.\n۵. معیارهای ارزیابی عملکرد: چه شاخص‌هایی (مثل سرعت سرویس، دقت سفارش، بازخورد مشتری) باید برای سنجش کیفیت هر کارمند رصد شود.\n۶. برنامه زمانی آموزش: یک برنامه دو هفته‌ای برای آموزش نیروی جدید یا بازآموزی نیروی فعلی پیشنهاد بده.\n\nخروجی را به شکل یک راهنمای آموزشی قابل چاپ و استفاده روزمره ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول Service Excellence در صنعت هتلداری"}, {"id": "BZ-005", "title": "تحلیل و بهبود تجربه مشتری بر اساس بازخوردها", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "تجربه مشتری", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای تبدیل نظرات و بازخوردهای پراکنده مشتریان به بینش‌های عملی جهت بهبود کسب‌وکار", "input_needed": "متن نظرات مشتریان (از گوگل، اینستاگرام یا هر منبع دیگر)", "output_expected": "تحلیل موضوعی نظرات با اولویت‌بندی مشکلات و پیشنهاد اقدام", "tags": ["بازخورد مشتری", "تجربه مشتری", "بهبود کیفیت", "ریویو"], "prompt": "نقش تو یک تحلیل‌گر تجربه مشتری (Customer Experience Analyst) است که تخصصش استخراج الگوهای پنهان از حجم زیادی از نظرات پراکنده مشتریان و تبدیل آن به برنامه اقدام است.\n\nنظرات مشتریان من (کپی/پیست کن هر تعداد که داری):\n[نظرات را اینجا وارد کن]\n\nاین نظرات را تحلیل کن:\n\n۱. دسته‌بندی موضوعی: نظرات را بر اساس موضوع (کیفیت غذا، سرعت سرویس، برخورد کارکنان، فضا و دکوراسیون، قیمت، نظافت) دسته‌بندی کن و تعداد تکرار هر موضوع را مشخص کن.\n۲. تحلیل احساسات کلی: چه درصدی از نظرات مثبت، خنثی، یا منفی هستند و رایج‌ترین دلیل هرکدام چیست.\n۳. مشکلات تکرارشونده (Pattern Detection): مهم‌ترین مشکلاتی که بیش از یک بار در نظرات مختلف تکرار شده‌اند را با ذکر نمونه شناسایی کن.\n۴. نقاط قوت برجسته: چه چیزهایی بیشترین تعریف و تمجید را دریافت کرده‌اند که باید حفظ و تقویت شوند.\n۵. اولویت‌بندی اقدامات: مشکلات شناسایی‌شده را بر اساس دو معیار «فراوانی تکرار» و «شدت تأثیر بر تجربه مشتری» اولویت‌بندی کن و سه اقدام فوری پیشنهاد بده.\n۶. پیشنهاد پاسخ به نظرات منفی: یک نمونه پاسخ حرفه‌ای و همدلانه برای رایج‌ترین نوع نظر منفی بنویس.\n\nخروجی را در قالب گزارش ساختاریافته با جدول‌های خلاصه ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-006", "title": "تحلیل رقبا در شعاع جغرافیایی نزدیک", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "تحلیل بازار", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای بررسی ساختاریافته رقبای مستقیم در یک منطقه پیش از تصمیم‌گیری استراتژیک", "input_needed": "فهرست رقبای اصلی و اطلاعاتی که از هرکدام داری (منو، قیمت، شلوغی، نقاط قوت)", "output_expected": "جدول تحلیل رقابتی همراه با شناسایی خلأ بازار (Market Gap)", "tags": ["تحلیل رقبا", "بازار محلی", "جایگاه‌یابی", "استراتژی رقابتی"], "prompt": "نقش تو یک استراتژیست بازار محلی (Local Market Strategist) با تخصص در صنعت غذا و نوشیدنی است که به شناسایی خلأهای بازار (Market Gaps) مهارت ویژه دارد.\n\nکسب‌وکار من: [توضیح کوتاه از نوع کسب‌وکار و موقعیت]\nرقبای اصلی در منطقه: [نام رقبا و هر اطلاعاتی که از هرکدام داری: منو، قیمت تقریبی، شلوغی، نقاط قوت و ضعفی که مشاهده کرده‌ای]\n\nاین رقبا را تحلیل کن:\n\n۱. نقشه جایگاه‌یابی (Positioning Map): رقبا را بر اساس دو محور «قیمت» و «کیفیت/تجربه» دسته‌بندی کن تا مشخص شود هرکدام کجای بازار ایستاده‌اند.\n۲. نقاط قوت مشترک رقبا: چه چیزهایی اکثر رقبا به‌خوبی انجام می‌دهند که من هم باید حداقل در همان سطح باشم.\n۳. نقاط ضعف مشترک یا خلأ بازار: چه نیازی از مشتریان منطقه توسط هیچ‌کدام از رقبا به‌خوبی پاسخ داده نمی‌شود؟ این مهم‌ترین بخش تحلیل است.\n۴. تهدید رقابتی اصلی: کدام رقیب بیشترین همپوشانی را با مخاطب هدف من دارد و چرا باید بیشتر مراقبش باشم.\n۵. پیشنهاد جایگاه‌یابی برای من: بر اساس خلأ شناسایی‌شده، چه جایگاهی می‌توانم در بازار بگیرم که هم متمایز باشد و هم رقابت مستقیم مستقیم با رقیب قوی‌تر را کاهش دهد.\n\nخروجی را با جدول مقایسه‌ای و یک جمع‌بندی استراتژیک نهایی ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-007", "title": "طراحی سیستم مدیریت موجودی و کاهش ضایعات", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "عملیات و لجستیک", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی یک سیستم منظم کنترل موجودی مواد اولیه و کاهش ضایعات آشپزخانه", "input_needed": "نوع کسب‌وکار، حجم تقریبی مواد اولیه پرمصرف، و مشکل فعلی در مدیریت انبار", "output_expected": "سیستم عملیاتی مدیریت موجودی با فرم‌ها و روتین‌های مشخص", "tags": ["مدیریت انبار", "کاهش ضایعات", "کنترل موجودی", "عملیات آشپزخانه"], "prompt": "نقش تو یک متخصص عملیات آشپزخانه (Kitchen Operations Specialist) است که تمرکز اصلی‌اش کاهش هدررفت مواد اولیه از طریق سیستم‌های ساده و قابل اجرا در عمل است، نه تئوری پیچیده.\n\nمشخصات کسب‌وکار من:\n- نوع کسب‌وکار: [کافه / رستوران] و حجم تقریبی مشتری روزانه\n- مواد اولیه پرمصرف و فسادپذیر اصلی: [فهرست کن]\n- مشکل فعلی که حس می‌کنم دارم: [مثلاً دورریز زیاد، کمبود ناگهانی مواد، عدم شناخت دقیق موجودی]\n\nیک سیستم مدیریت موجودی طراحی کن که شامل موارد زیر باشد:\n\n۱. سیستم دسته‌بندی مواد اولیه بر اساس فسادپذیری: مواد را به سه دسته (فسادپذیر سریع، نیمه‌ماندگار، ماندگار) تقسیم کن و روتین بازبینی متفاوت هرکدام را مشخص کن.\n۲. روش شمارش و ثبت موجودی (Inventory Count): چه روتین روزانه/هفتگی‌ای برای شمارش دقیق موجودی پیشنهاد می‌کنی که وقت‌گیر نباشد ولی دقیق باشد.\n۳. سیستم سفارش‌گذاری هوشمند (Par Level): مفهوم «حداقل موجودی لازم» را توضیح بده و یک روش ساده برای تعیین آن برای هر ماده بر اساس مصرف معمول ارائه بده.\n۴. اصول چرخش موجودی (FIFO): چگونه اصل «اول وارد، اول مصرف» را در عمل و بدون سردرگمی کارکنان پیاده‌سازی کنم.\n۵. ردیابی و کاهش ضایعات: یک فرم ساده برای ثبت روزانه ضایعات (چه چیزی، چه مقدار، چرا) طراحی کن که بعداً قابل تحلیل باشد.\n۶. شاخص کلیدی برای رصد ماهانه: چه نسبتی (مثل درصد ضایعات به کل خرید) باید ماهانه محاسبه و پیگیری شود.\n\nخروجی را عملی، ساده برای اجرا توسط کارکنان، و در قالب یک راهنمای عملیاتی ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول FIFO و Par Level Inventory Management"}, {"id": "BZ-008", "title": "طراحی استراتژی قیمت‌گذاری پویا برای فصل‌های مختلف", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "قیمت‌گذاری", "level": "پیشرفته", "power": "A", "models": ["Claude", "GPT-4"], "usage": "مخصوص کسب‌وکارهای گردشگرپذیر مثل کیش که تقاضا بین فصل شلوغ و خلوت نوسان شدید دارد", "input_needed": "الگوی فصلی تقاضا در منطقه، ظرفیت کسب‌وکار، و هزینه‌های ثابت", "output_expected": "استراتژی قیمت‌گذاری فصلی با توجیه اقتصادی هر تصمیم", "tags": ["قیمت‌گذاری فصلی", "گردشگری", "مدیریت تقاضا", "درآمد پویا"], "prompt": "نقش تو یک متخصص مدیریت درآمد (Revenue Management Specialist) با تجربه در صنایع گردشگری و مهمان‌نوازی فصلی است که با نوسان شدید تقاضا بین فصل پرمسافر و خلوت کاملاً آشناست.\n\nمشخصات کسب‌وکار من:\n- نوع کسب‌وکار و موقعیت: [توضیح بده، مثلاً کافه/رستوران در منطقه گردشگری]\n- الگوی فصلی تقاضا: [توضیح بده: مثلاً تعطیلات و تابستان شلوغ، فصل خاصی خلوت]\n- ظرفیت فیزیکی کسب‌وکار: [تعداد میز یا ظرفیت تقریبی]\n- هزینه‌های ثابت ماهانه: [مبلغ تقریبی]\n\nیک استراتژی قیمت‌گذاری پویا (Dynamic Pricing) طراحی کن که شامل موارد زیر باشد:\n\n۱. تحلیل فصول تقاضا: بازه‌های زمانی را به دسته‌های «اوج تقاضا»، «تقاضای متوسط» و «کم‌تقاضا» تقسیم کن.\n۲. استراتژی قیمت در فصل اوج: چگونه می‌توان بدون از دست دادن مشتریان ثابت، از ظرفیت محدود در فصل شلوغ حداکثر درآمد را کسب کرد (مثلاً از طریق منوی ویژه، حذف تخفیف‌ها، یا افزایش کنترل‌شده قیمت).\n۳. استراتژی جذب مشتری در فصل کم‌تقاضا: چه تاکتیک‌هایی (پکیج‌های ویژه، تخفیف هدفمند برای ساکنین محلی، رویدادهای جذب‌کننده) می‌تواند ظرفیت خالی فصل خلوت را پر کند بدون اینکه برند را «ارزان» جلوه دهد.\n۴. مدیریت هزینه ثابت در فصل کم‌تقاضا: چه تعدیلات عملیاتی (نیروی انسانی، ساعات کاری، منوی محدودتر) می‌تواند در فصل خلوت هزینه را متناسب با درآمد نگه دارد.\n۵. جدول زمانی پیشنهادی: یک تقویم سالانه ساده از استراتژی قیمت/تبلیغات برای هر فصل ارائه بده.\n\nتأکید کن که تغییرات قیمتی باید تدریجی و بدون آسیب به اعتماد مشتریان ثابت باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول Revenue Management در صنعت هتلداری"}, {"id": "BZ-009", "title": "نگارش شرح شغلی و آگهی استخدام حرفه‌ای", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "منابع انسانی", "level": "مبتدی", "power": "B", "models": ["Claude", "GPT-4"], "usage": "برای نوشتن آگهی استخدام جذاب که نیروی مناسب صنعت مهمان‌نوازی را جذب کند", "input_needed": "عنوان شغلی، مسئولیت‌ها، شرایط احراز، و مزایای پیشنهادی", "output_expected": "آگهی استخدام کامل و شرح شغلی رسمی", "tags": ["استخدام", "شرح شغلی", "جذب نیرو", "منابع انسانی"], "prompt": "نقش تو یک متخصص منابع انسانی صنعت هتلداری و رستوران‌داری است که در نگارش آگهی‌های استخدام جذاب و شرح شغلی دقیق تخصص دارد.\n\nموقعیت شغلی: [عنوان شغل، مثلاً سرآشپز، گارسون، باریستا]\nمسئولیت‌های اصلی: [فهرست کن]\nشرایط احراز مدنظر: [تجربه، مهارت، ساعات کاری]\nمزایای پیشنهادی: [حقوق، بیمه، شیفت، مزایای جانبی]\n\nدو خروجی جداگانه بنویس:\n\n۱. شرح شغلی رسمی (Job Description): سندی داخلی و دقیق شامل عنوان شغل، جایگاه سازمانی (به چه کسی گزارش می‌دهد)، مسئولیت‌های روزانه به تفکیک، مهارت‌های ضروری در مقابل ترجیحی، و انتظارات عملکردی.\n\n۲. آگهی استخدام جذاب (برای انتشار در کانال‌های استخدامی): متنی کوتاه‌تر، جذاب و انگیزشی که فرهنگ کاری کسب‌وکار را منتقل کند، مزایای واقعی را برجسته کند، و فرد مناسب را ترغیب به ارسال رزومه کند. از اغراق یا وعده‌های غیرواقعی خودداری کن.\n\nدر پایان، سه سوال کلیدی برای مصاحبه استخدامی این موقعیت پیشنهاد بده که بتواند تناسب واقعی فرد با محیط کاری صنعت مهمان‌نوازی (که نیازمند صبر و انرژی بالاست) را بسنجد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-010", "title": "طراحی برنامه وفاداری مشتری (Loyalty Program)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "بازاریابی و وفاداری", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی یک سیستم وفاداری مشتری که مقرون‌به‌صرفه و انگیزه‌بخش باشد", "input_needed": "نوع کسب‌وکار، میانگین ارزش هر سفارش، و بودجه اختصاصی به تخفیف/جایزه", "output_expected": "طرح کامل برنامه وفاداری با ساختار امتیازدهی و توجیه اقتصادی", "tags": ["برنامه وفاداری", "بازگشت مشتری", "امتیازدهی", "حفظ مشتری"], "prompt": "نقش تو یک استراتژیست وفاداری مشتری (Customer Loyalty Strategist) است که می‌داند برنامه وفاداری خوب باید هم برای مشتری جذاب باشد و هم اقتصادی برای کسب‌وکار، نه صرفاً تخفیف بدون فکر.\n\nمشخصات کسب‌وکار من:\n- نوع کسب‌وکار: [کافه / رستوران]\n- میانگین ارزش هر سفارش (Average Order Value): [مبلغ]\n- تعداد تقریبی مشتریان ثابت در مقابل مشتریان یک‌باره: [توضیح بده]\n- بودجه‌ای که حاضرم به‌عنوان تخفیف/جایزه اختصاص دهم: [درصد از درآمد یا مبلغ]\n\nیک برنامه وفاداری کامل طراحی کن که شامل موارد زیر باشد:\n\n۱. انتخاب ساختار مناسب: بین مدل‌های رایج (امتیازی، کارت مهر/استمپ، عضویت سطح‌بندی‌شده VIP، کش‌بک) کدام برای این نوع کسب‌وکار و بودجه مناسب‌تر است و چرا.\n۲. طراحی دقیق مکانیزم: قوانین دقیق کسب و مصرف امتیاز یا پاداش (مثلاً هر چقدر خرید، چقدر امتیاز؛ امتیاز به چه چیزی قابل تبدیل است).\n۳. توجیه اقتصادی: نشان بده که هزینه این برنامه چگونه از طریق افزایش دفعات بازگشت مشتری یا افزایش میانگین سفارش جبران می‌شود (با محاسبه سرانگشتی).\n۴. مکانیزم اجرایی ساده: چگونه بدون نیاز به سیستم پیچیده نرم‌افزاری (یا با حداقل ابزار)، این برنامه قابل اجرا باشد.\n۵. استراتژی معرفی و تشویق ثبت‌نام: چگونه مشتریان را ترغیب به عضویت در این برنامه کنیم.\n۶. شاخص سنجش موفقیت: چه معیاری نشان می‌دهد این برنامه واقعاً اثربخش بوده است.\n\nخروجی را عملی و قابل اجرا از هفته آینده ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-011", "title": "طراحی چک‌لیست باز و بست شیفت کاری", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "عملیات روزانه", "level": "مبتدی", "power": "B", "models": ["Claude", "GPT-4"], "usage": "برای استانداردسازی روتین باز کردن و بستن شیفت کاری تا هیچ مرحله مهمی فراموش نشود", "input_needed": "نوع کسب‌وکار و بخش‌های اصلی (آشپزخانه، سالن، بار/کافه)", "output_expected": "چک‌لیست کامل و قابل چاپ برای باز و بست هر شیفت", "tags": ["چک‌لیست عملیاتی", "مدیریت شیفت", "استاندارد کاری"], "prompt": "نقش تو یک مدیر عملیات (Operations Manager) با تجربه در استانداردسازی روتین‌های روزانه رستوران و کافه است که معتقد است جزئیات کوچک فراموش‌شده، بزرگ‌ترین منبع مشکلات روزانه هستند.\n\nمشخصات کسب‌وکار من:\n- نوع کسب‌وکار: [کافه / رستوران / فارم / هر کسب‌وکار شبانه‌روزی دیگر]\n- بخش‌های اصلی که باید پوشش داده شود: [مثلاً آشپزخانه، سالن، صندوق، بار]\n- نوع شیفت: [صبح / عصر / شب]\n\nدو چک‌لیست کامل و جداگانه طراحی کن:\n\n۱. چک‌لیست باز کردن شیفت (Opening Checklist): تمام مراحلی که قبل از پذیرش اولین مشتری باید انجام شود، به ترتیب منطقی و بر اساس اولویت (ایمنی و بهداشت اول، سپس آماده‌سازی، سپس چک نهایی).\n\n۲. چک‌لیست بستن شیفت (Closing Checklist): تمام مراحلی که بعد از آخرین مشتری باید انجام شود شامل نظافت، تسویه صندوق، ثبت موجودی پایان روز، خاموش کردن تجهیزات، و ایمن‌سازی محل.\n\nهر چک‌لیست باید:\n- به بخش‌های مجزا (مثلاً آشپزخانه/سالن/صندوق) تقسیم شود.\n- هر مورد به‌صورت جمله عملی و قابل تیک زدن (نه توضیح کلی) نوشته شود.\n- مواردی که ایمنی یا بهداشت را تحت تأثیر قرار می‌دهند با علامت هشدار مشخص شوند.\n\nخروجی را در قالب دو جدول جداگانه با ستون «مورد» و «تیک» ارائه بده که قابل چاپ و نصب در محل کار باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-012", "title": "تحلیل مالی ماهانه و تفسیر صورت سود و زیان ساده", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "مالی و حسابداری", "level": "متوسط", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تبدیل اعداد خام مالی ماهانه به یک تحلیل قابل فهم از سلامت مالی کسب‌وکار", "input_needed": "کل درآمد ماه، هزینه مواد اولیه، هزینه نیروی انسانی، اجاره و سایر هزینه‌های ثابت", "output_expected": "تحلیل مالی ساده‌شده با نسبت‌های کلیدی و نقاط قابل بهبود", "tags": ["تحلیل مالی", "سود و زیان", "نسبت‌های مالی", "سلامت کسب‌وکار"], "prompt": "نقش تو یک مشاور مالی کسب‌وکارهای کوچک (Small Business Financial Advisor) است که تخصصش ساده کردن اعداد پیچیده مالی برای صاحبان کسب‌وکار غیرحسابدار است.\n\nاعداد این ماه کسب‌وکار من:\n- کل درآمد: [مبلغ]\n- هزینه مواد اولیه (Food & Beverage Cost): [مبلغ]\n- هزینه نیروی انسانی: [مبلغ]\n- اجاره: [مبلغ]\n- سایر هزینه‌های ثابت (قبوض، بیمه، تعمیرات): [مبلغ]\n- سایر هزینه‌های متغیر: [مبلغ]\n\nاین اعداد را تحلیل کن:\n\n۱. محاسبه سود ناخالص و خالص: سود ناخالص (درآمد منهای هزینه مواد اولیه) و سود خالص نهایی را محاسبه کن.\n۲. محاسبه نسبت‌های کلیدی صنعت: درصد هزینه مواد اولیه از درآمد، درصد هزینه نیروی انسانی از درآمد، و درصد اجاره از درآمد را محاسبه کن و با استانداردهای معمول صنعت مهمان‌نوازی (معمولاً فود کاست ۲۸-۳۵٪، لیبر کاست ۲۵-۳۵٪) مقایسه کن.\n۳. شناسایی نقطه فشار مالی: کدام دسته هزینه بیش از حد استاندارد صنعت است و به‌طور بالقوه سودآوری را تهدید می‌کند.\n۴. سناریوی بهبود: اگر هزینه پرفشارترین بخش را ۵ درصد کاهش دهیم، چه تأثیری روی سود خالص نهایی می‌گذارد (با محاسبه عددی نشان بده).\n۵. سه اقدام پیشنهادی: بر اساس این تحلیل، سه اقدام مشخص برای بهبود سلامت مالی ماه آینده پیشنهاد بده.\n\nخروجی را در قالب جدول با اعداد دقیق و درصدها ارائه بده، به زبان ساده و بدون اصطلاحات پیچیده حسابداری.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "استانداردهای صنعتی Prime Cost در رستوران‌داری"}, {"id": "BZ-013", "title": "طراحی استراتژی ورود به بازار تحویل آنلاین (دلیوری)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "کانال‌های فروش", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای تصمیم‌گیری آگاهانه درباره ورود یا بهینه‌سازی حضور در پلتفرم‌های سفارش آنلاین غذا", "input_needed": "نوع منو، حاشیه سود فعلی، و وضعیت فعلی حضور در پلتفرم‌های دلیوری", "output_expected": "استراتژی کامل شامل انتخاب منو مناسب دلیوری و مدیریت حاشیه سود", "tags": ["دلیوری", "فروش آنلاین", "پلتفرم سفارش غذا", "کانال فروش"], "prompt": "نقش تو یک مشاور استراتژی دیجیتال صنعت غذا است که با چالش‌های واقعی کارمزد بالای پلتفرم‌های دلیوری و افت کیفیت غذا در مسیر ارسال کاملاً آشناست.\n\nمشخصات کسب‌وکار من:\n- نوع منو: [توضیح بده]\n- حاشیه سود فعلی (تقریبی): [درصد]\n- وضعیت فعلی: [هنوز وارد نشده / در یک یا چند پلتفرم فعال ولی سودآور نیست / فعال و می‌خواهم بهینه کنم]\n\nیک استراتژی کامل ورود یا بهینه‌سازی کانال دلیوری طراحی کن:\n\n۱. انتخاب آیتم‌های مناسب دلیوری: کدام نوع غذاها برای سفارش آنلاین مناسب‌ترند (مقاوم در برابر افت کیفیت حین حمل) و کدام آیتم‌ها اصلاً نباید در این کانال عرضه شوند.\n۲. مدیریت حاشیه سود با وجود کارمزد پلتفرم: با فرض کارمزد معمول پلتفرم‌های دلیوری (که معمولاً بخش قابل توجهی از قیمت فروش است)، چگونه باید قیمت‌گذاری یا سایز پرس در نسخه دلیوری تنظیم شود تا سودآور بماند.\n۳. طراحی منوی اختصاصی دلیوری: آیا باید یک منوی جداگانه (Ghost Menu یا نسخه محدودتر) برای دلیوری طراحی شود؟ چرا.\n۴. بسته‌بندی و حفظ کیفیت: نکات کلیدی بسته‌بندی که کیفیت غذا را در طول مسیر ارسال حفظ کند.\n۵. استراتژی مدیریت چند پلتفرم همزمان: اگر قصد فعالیت در چند پلتفرم را دارم، چگونه بدون سردرگمی عملیاتی این کار مدیریت شود.\n۶. شاخص‌های رصد موفقیت: چه معیارهایی (نرخ سفارش، امتیاز پلتفرم، سودآوری خالص این کانال) باید ماهانه بررسی شوند.\n\nخروجی را عملی و با در نظر گرفتن واقعیت اقتصادی کارمزدهای بالای این پلتفرم‌ها ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-014", "title": "نگارش پیچ (Pitch) کسب‌وکار برای جذب سرمایه یا شریک", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "جذب سرمایه", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای آماده‌سازی ارائه متقاعدکننده جهت جذب سرمایه‌گذار یا شریک تجاری", "input_needed": "خلاصه ایده کسب‌وکار، وضعیت فعلی (ایده/راه‌اندازی‌شده)، میزان سرمایه موردنیاز، و هدف از آن", "output_expected": "متن کامل پیچ به همراه ساختار اسلایدهای پیشنهادی", "tags": ["پیچ سرمایه‌گذاری", "جذب سرمایه", "ارائه کسب‌وکار", "شریک تجاری"], "prompt": "نقش تو یک مشاور آماده‌سازی پیچ سرمایه‌گذاری (Pitch Coach) است که ده‌ها ارائه موفق و ناموفق سرمایه‌گذاری را دیده و می‌داند سرمایه‌گذاران دقیقاً به دنبال چه ساختاری در ارائه هستند.\n\nمشخصات کسب‌وکار من:\n- خلاصه ایده: [توضیح بده]\n- وضعیت فعلی: [صرفاً ایده / در حال راه‌اندازی / فعال و در حال رشد]\n- میزان سرمایه موردنیاز: [مبلغ]\n- هدف از این سرمایه: [مثلاً توسعه شعبه جدید، تجهیزات، بازاریابی]\n- نوع مخاطب پیچ: [سرمایه‌گذار حرفه‌ای / شریک تجاری احتمالی / وام‌دهنده]\n\nیک پیچ کامل و متقاعدکننده بنویس که شامل ساختار زیر باشد:\n\n۱. جمله شروع قدرتمند (Hook): یک جمله یا آمار که در ۱۰ ثانیه اول توجه مخاطب را جلب کند.\n۲. تعریف مسئله: چه نیاز یا خلأیی در بازار وجود دارد که این کسب‌وکار حل می‌کند.\n۳. راه‌حل و مزیت رقابتی: این کسب‌وکار چگونه این مسئله را حل می‌کند و چرا بهتر از گزینه‌های موجود است.\n۴. مدل درآمدی: کسب‌وکار دقیقاً چگونه پول درمی‌آورد.\n۵. اندازه بازار و پتانسیل رشد: چرا این فرصت به‌اندازه کافی بزرگ است که ارزش سرمایه‌گذاری داشته باشد.\n۶. وضعیت فعلی و دستاوردها (Traction): هر عدد یا دستاورد واقعی که تا الان کسب شده (حتی کوچک).\n۷. درخواست مشخص: دقیقاً چه مبلغی، برای چه کاری، و در ازای چه چیزی (سهم، مشارکت، بازپرداخت).\n۸. جمع‌بندی قدرتمند پایانی.\n\nهمچنین یک فهرست ۸ تا ۱۰ اسلایدی پیشنهادی برای ارائه پاورپوینت این پیچ ارائه بده. لحن باید مطمئن، مبتنی بر واقعیت و بدون اغراق باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "ساختار کلاسیک Investor Pitch Deck"}, {"id": "BZ-015", "title": "طراحی سیستم مدیریت شکایات مشتری", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "تجربه مشتری", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی یک پروتکل استاندارد جهت رسیدگی به شکایات مشتری به‌گونه‌ای که رضایت بازگردد", "input_needed": "نوع کسب‌وکار و رایج‌ترین نوع شکایاتی که دریافت می‌شود", "output_expected": "پروتکل مرحله‌به‌مرحله مدیریت شکایت با نمونه دیالوگ", "tags": ["مدیریت شکایت", "خدمات مشتری", "بازیابی خدمت", "حل تعارض"], "prompt": "نقش تو یک متخصص مدیریت تجربه مشتری با تمرکز بر «بازیابی خدمت» (Service Recovery) است؛ یعنی تبدیل یک تجربه بد مشتری به فرصتی برای ساخت وفاداری بیشتر.\n\nنوع کسب‌وکار من: [کافه/رستوران]\nرایج‌ترین نوع شکایاتی که دریافت می‌کنم: [فهرست کن: مثلاً تأخیر سفارش، کیفیت غذا، اشتباه در سفارش، برخورد کارکنان]\n\nیک پروتکل کامل مدیریت شکایت طراحی کن که شامل موارد زیر باشد:\n\n۱. اصول پایه برخورد با شکایت (چهارچوب LAST یا مشابه): مراحل کلی گوش دادن، عذرخواهی، حل مسئله، و تشکر که کارکنان باید در هر شکایتی رعایت کنند.\n۲. پروتکل اختصاصی برای هر نوع شکایت رایج: برای هرکدام از شکایات فهرست‌شده، یک مسیر مشخص اقدام (چه کسی مسئول است، چه جبرانی مناسب است) تعریف کن.\n۳. نمونه دیالوگ‌های واقعی: برای دو تا سه سناریوی رایج، نمونه جمله دقیقی که کارکنان باید بگویند (و نگویند) بنویس.\n۴. حد و مرز جبران خسارت: چه سطحی از جبران (تخفیف، غذای رایگان، بازگشت وجه) برای چه شدت شکایتی معقول است، بدون اینکه سوءاستفاده از سیستم ممکن شود.\n۵. مسیر تشدید (Escalation Path): اگر کارمند نتوانست مشتری را راضی کند، چه زمانی و چگونه باید مدیر وارد شود.\n۶. ثبت و یادگیری از شکایات: چگونه شکایات باید ثبت شوند تا الگوهای تکراری برای بهبود فرآیندها شناسایی شوند.\n\nخروجی را به شکل یک راهنمای عملیاتی ساده برای آموزش کارکنان ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "چارچوب Service Recovery (LAST Method)"}, {"id": "BZ-016", "title": "برنامه‌ریزی رویداد ویژه یا افتتاحیه", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "رویداد و بازاریابی", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای برنامه‌ریزی کامل یک رویداد افتتاحیه یا رویداد ویژه تبلیغاتی", "input_needed": "نوع رویداد، بودجه، تاریخ، و هدف اصلی از برگزاری", "output_expected": "برنامه اجرایی کامل رویداد با جدول زمانی و چک‌لیست", "tags": ["رویداد", "افتتاحیه", "بازاریابی رویداد", "برنامه‌ریزی اجرایی"], "prompt": "نقش تو یک برنامه‌ریز رویداد (Event Planner) با تخصص در رویدادهای صنعت غذا و نوشیدنی است که در هماهنگی جزئیات اجرایی و ایجاد تجربه به‌یادماندنی مهارت دارد.\n\nمشخصات رویداد:\n- نوع رویداد: [افتتاحیه / رونمایی منوی جدید / جشن سالگرد / رویداد تبلیغاتی]\n- تاریخ و بازه زمانی: [مشخص کن]\n- بودجه تقریبی: [مبلغ]\n- هدف اصلی از برگزاری: [مثلاً جذب مشتری جدید، معرفی برند، تقویت روابط عمومی]\n- تعداد مهمان تخمینی: [عدد]\n\nیک برنامه اجرایی کامل طراحی کن که شامل موارد زیر باشد:\n\n۱. مفهوم و تم رویداد: یک ایده خلاقانه و منسجم برای تم رویداد که با هویت برند همخوانی داشته باشد.\n۲. جدول زمانی معکوس (Countdown Timeline): از چهار هفته قبل تا روز رویداد، چه اقداماتی در چه هفته‌ای باید انجام شود.\n۳. چک‌لیست لجستیک: تجهیزات، منوی ویژه رویداد، نیروی انسانی اضافه موردنیاز، و دکوراسیون.\n۴. برنامه تبلیغات پیش از رویداد: چه کانال‌هایی (شبکه اجتماعی، دعوت‌نامه، همکاری با اینفلوئنسر محلی) برای اطلاع‌رسانی استفاده شود.\n۵. برنامه روز رویداد: جدول زمانی دقیق ساعت‌به‌ساعت روز اجرا.\n۶. برنامه پیگیری پس از رویداد: چگونه از این رویداد برای تبدیل مهمانان به مشتری دائمی استفاده کنیم (مثلاً جمع‌آوری اطلاعات تماس، پیشنهاد ویژه بازگشت).\n۷. بودجه‌بندی تخمینی: تقسیم بودجه کل بین دسته‌های اصلی هزینه.\n\nخروجی را در قالب جدول زمانی و چک‌لیست عملی ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-017", "title": "تحلیل تصمیم گسترش شعبه جدید یا توسعه ظرفیت", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "استراتژی رشد", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای بررسی دقیق قبل از تصمیم به باز کردن شعبه جدید یا توسعه ظرفیت فعلی", "input_needed": "وضعیت مالی شعبه فعلی، دلیل تمایل به توسعه، و گزینه‌های موجود", "output_expected": "تحلیل Go/No-Go با ریسک‌ها و پیش‌شرط‌های لازم", "tags": ["توسعه کسب‌وکار", "شعبه جدید", "تصمیم استراتژیک", "ارزیابی ریسک"], "prompt": "نقش تو یک مشاور استراتژی رشد کسب‌وکار (Growth Strategy Advisor) است که وظیفه‌اش جلوگیری از توسعه زودهنگام و پرریسک است، نه صرفاً تشویق به رشد.\n\nمشخصات فعلی من:\n- وضعیت مالی و عملکرد شعبه/کسب‌وکار فعلی: [توضیح بده: سودآور و باثبات؟ چند ماه است فعال است؟]\n- دلیل تمایل به توسعه: [مثلاً تقاضای زیاد، فرصت مکان جدید، افزایش درآمد]\n- گزینه توسعه مدنظر: [شعبه جدید / افزایش ظرفیت مکان فعلی / فرانچایز]\n- منابع مالی موجود برای این توسعه: [توضیح بده]\n\nیک تحلیل کامل «برو / نرو» (Go/No-Go Analysis) انجام بده:\n\n۱. پیش‌شرط‌های لازم برای توسعه ایمن: قبل از هرگونه توسعه، چه شاخص‌هایی در کسب‌وکار فعلی باید تثبیت‌شده باشند (مثلاً سودآوری پایدار حداقل شش ماه، سیستم عملیاتی مستندشده، تیم مدیریتی قابل‌اتکا).\n۲. ارزیابی وضعیت فعلی من نسبت به این پیش‌شرط‌ها: بر اساس اطلاعاتی که دادم، کدام پیش‌شرط‌ها برقرار است و کدام‌ها هنوز نه.\n۳. ریسک‌های اصلی این تصمیم: حداقل چهار ریسک واقعی (رقیق شدن توجه مدیریتی، فشار نقدینگی، افت کیفیت کنترل، بدهی) را شرح بده.\n۴. سناریوی جایگزین کم‌ریسک‌تر: آیا گزینه‌ای کم‌ریسک‌تر از باز کردن شعبه کاملاً جدید وجود دارد (مثل افزایش ظرفیت فعلی یا تست بازار با مدل کوچک‌تر)؟\n۵. توصیه نهایی: بر اساس تحلیل بالا، یک جمع‌بندی صادقانه بده که آیا الان زمان مناسب توسعه است یا باید صبر کرد، و چه شرایطی باید محقق شود تا زمان مناسب فرا برسد.\n\nلحن باید محتاطانه و واقع‌بین باشد، نه صرفاً تشویقی.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-018", "title": "طراحی برنامه انگیزشی و حفظ کارکنان (کاهش ترک شغل)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "منابع انسانی", "level": "متوسط", "power": "A", "models": ["Claude", "GPT-4"], "usage": "برای طراحی برنامه‌ای که نرخ بالای ترک شغل رایج در صنعت خدمات را کاهش دهد", "input_needed": "تعداد کارکنان، نرخ تقریبی ترک شغل، و دلایل احتمالی که مشاهده کرده‌ای", "output_expected": "برنامه حفظ کارکنان با اقدامات ملموس و کم‌هزینه", "tags": ["حفظ کارکنان", "انگیزش تیم", "فرهنگ سازمانی", "ترک شغل"], "prompt": "نقش تو یک متخصص منابع انسانی صنعت خدمات است که با چالش نرخ بالای ترک شغل (که در صنعت رستوران و کافه بسیار رایج است) و راهکارهای عملی و کم‌هزینه برای حفظ نیرو کاملاً آشناست.\n\nمشخصات تیم من:\n- تعداد کارکنان: [عدد]\n- نرخ تقریبی ترک شغل: [توضیح بده: مثلاً هر چند ماه یک نفر می‌رود]\n- دلایلی که تا الان از کارکنان شنیده‌ام یا حدس می‌زنم: [توضیح بده یا بنویس نامشخص]\n- بودجه‌ای که می‌توانم به بهبود شرایط کارکنان اختصاص دهم: [محدود / متوسط / قابل توجه]\n\nیک برنامه حفظ کارکنان طراحی کن که شامل موارد زیر باشد:\n\n۱. تشخیص علل احتمالی ترک شغل: بر اساس الگوهای رایج این صنعت (حقوق پایین، ساعات کاری فرساینده، عدم قدردانی، نبود مسیر رشد)، کدام‌ها محتمل‌ترین دلیل در وضعیت من هستند.\n۲. اقدامات کم‌هزینه ولی مؤثر: حداقل پنج اقدام که هزینه مالی زیادی ندارند ولی تأثیر زیادی بر احساس ارزشمندی کارکنان دارند (مثل شناخت عملکرد خوب، انعطاف در برنامه شیفت، مسیر رشد شفاف).\n۳. طراحی مسیر رشد شغلی ساده: چگونه می‌توان به کارکنان نشان داد که این شغل مسیر پیشرفت دارد، نه فقط یک کار موقت.\n۴. بهبود فرهنگ شیفت شب/سخت (در صورت وجود): اگر بخشی از تیم شیفت‌های سخت یا شبانه دارند، چه اقدامات ویژه‌ای می‌تواند تجربه آن‌ها را بهتر کند.\n۵. سیستم بازخورد دوطرفه: چگونه یک کانال ساده برای شنیدن نگرانی‌های کارکنان قبل از تصمیم به ترک شغل ایجاد کنیم.\n۶. شاخص رصد موفقیت: چه معیاری نشان می‌دهد این برنامه واقعاً نرخ ترک شغل را کاهش داده است.\n\nخروجی را عملی و قابل اجرا از همین ماه ارائه بده.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": null}, {"id": "BZ-019", "title": "تدوین استاندارد کیفیت و دستورالعمل آماده‌سازی غذا (SOP)", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "استاندارد عملیاتی", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای مستندسازی دستور پخت و استاندارد آماده‌سازی هر آیتم منو تا کیفیت بین شیفت‌های مختلف یکسان بماند", "input_needed": "نام آیتم غذایی، مواد اولیه و روش تهیه فعلی", "output_expected": "دستورالعمل استاندارد عملیاتی (SOP) کامل و قابل آموزش", "tags": ["SOP", "استاندارد کیفیت", "دستور پخت", "ثبات کیفیت"], "prompt": "نقش تو یک سرآشپز اجرایی (Executive Chef) متخصص در تدوین دستورالعمل‌های استاندارد عملیاتی (SOP) برای زنجیره‌های رستورانی است که هدفش ثبات کامل کیفیت، مستقل از اینکه چه کسی در آشپزخانه کار می‌کند، است.\n\nآیتم غذایی: [نام غذا]\nمواد اولیه و روش تهیه فعلی که استفاده می‌کنم: [توضیح بده هرچه دقیق‌تر]\n\nیک دستورالعمل استاندارد عملیاتی (SOP) کامل بنویس که شامل موارد زیر باشد:\n\n۱. فهرست دقیق مواد اولیه: با مقدار استاندارد و دقیق برای هر پرس (نه تقریبی).\n۲. تجهیزات موردنیاز: چه ابزار و تجهیزاتی برای این آماده‌سازی لازم است.\n۳. مراحل آماده‌سازی گام‌به‌گام: هر مرحله باید دقیق، با زمان‌بندی (در صورت نیاز) و دمای مشخص (در صورت نیاز) نوشته شود، به‌گونه‌ای که هر آشپزی با تجربه متوسط بتواند نتیجه یکسان بگیرد.\n۴. استانداردهای ارائه (Plating Standard): چگونه باید این غذا در ظرف چیده و ارائه شود، شامل توضیح چیدمان بصری.\n۵. نکات کنترل کیفیت: چه نشانه‌هایی نشان می‌دهد غذا به‌درستی آماده شده (مثلاً رنگ، بافت، دمای نهایی) و چه اشتباهات رایجی باید اجتناب شود.\n۶. زمان نگهداری و شرایط سرو مجدد: اگر بخشی از این غذا از قبل آماده می‌شود، حداکثر زمان نگهداری ایمن و شرایط آن چیست.\n\nخروجی را به شکل یک سند رسمی و قابل آموزش به نیروی جدید بنویس که ابهامی در آن باقی نماند.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "استاندارد SOP در آشپزخانه‌های حرفه‌ای"}, {"id": "BZ-020", "title": "تدوین برنامه کسب‌وکار (بیزینس پلن) کامل برای بانک یا سرمایه‌گذار", "category": "کسب‌وکار و مهمان‌نوازی", "subcategory": "برنامه‌ریزی استراتژیک", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تدوین سند رسمی بیزینس پلن جهت ارائه به بانک، سرمایه‌گذار یا برای برنامه‌ریزی داخلی دقیق", "input_needed": "خلاصه ایده، تحلیل بازار اولیه، مدل درآمدی، و برآورد مالی سه تا پنج ساله", "output_expected": "سند کامل بیزینس پلن با تمام بخش‌های استاندارد", "tags": ["بیزینس پلن", "برنامه‌ریزی مالی", "سند رسمی", "وام بانکی"], "prompt": "نقش تو یک مشاور تدوین بیزینس پلن حرفه‌ای است که سندهایی می‌نویسد که هم بانک‌ها و هم سرمایه‌گذاران آن‌ها را جدی می‌گیرند، به‌دلیل دقت و واقع‌بینی محاسبات.\n\nخلاصه کسب‌وکار من:\n[ایده کسب‌وکار، موقعیت، مخاطب هدف، و هر اطلاعاتی که در دسترس داری را وارد کن]\n\nهدف از این بیزینس پلن: [ارائه به بانک برای وام / ارائه به سرمایه‌گذار / برنامه‌ریزی داخلی]\n\nیک سند بیزینس پلن کامل با ساختار استاندارد زیر تدوین کن:\n\n۱. خلاصه اجرایی (Executive Summary): چکیده یک‌صفحه‌ای از کل کسب‌وکار.\n۲. توصیف کسب‌وکار: مأموریت، چشم‌انداز، و مدل کسب‌وکار.\n۳. تحلیل بازار: اندازه بازار هدف، روند صنعت، و تحلیل رقبا.\n۴. طرح محصول/خدمات: توضیح دقیق آنچه ارائه می‌شود.\n۵. طرح بازاریابی و فروش: چگونه مشتری جذب و حفظ می‌شود.\n۶. طرح عملیاتی: نحوه اجرای روزانه کسب‌وکار، موقعیت، تجهیزات، نیروی انسانی.\n۷. تیم مدیریتی: معرفی افراد کلیدی و تجربه مرتبط آن‌ها.\n۸. طرح مالی: برآورد سرمایه اولیه موردنیاز، پیش‌بینی درآمد و هزینه سه ساله، نقطه سربه‌سر، و بازگشت سرمایه تخمینی.\n۹. تحلیل ریسک و برنامه اضطراری: ریسک‌های اصلی و نحوه مدیریت آن‌ها.\n۱۰. پیوست‌ها: هر مدرک یا داده تکمیلی موردنیاز.\n\nاگر داده مالی دقیق نداری، از فرضیات محافظه‌کارانه و منطقی صنعت استفاده کن و صراحتاً اعلام کن که این اعداد فرضی و قابل تعدیل‌اند. سند باید حرفه‌ای، رسمی و قابل ارائه باشد.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "ساختار استاندارد Business Plan (SBA Format)"}, {"id": "CN-001", "title": "تشخیص و رفع کمبود مواد مغذی بر اساس علائم برگ", "category": "علم پرورش کانابیس", "subcategory": "تغذیه گیاه", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای تشخیص علت زردی، لکه یا پیچیدگی برگ‌ها و تعیین کمبود یا مسمومیت مواد مغذی", "input_needed": "توضیح دقیق یا عکس علائم، مرحله رشد گیاه، نوع محیط کشت (خاک/کوکو/هیدروپونیک)، و pH محلول تغذیه", "output_expected": "تشخیص افتراقی مرتب‌شده بر اساس احتمال، با راهکار اصلاحی گام‌به‌گام", "tags": ["کمبود مواد مغذی", "زردی برگ", "pH", "تشخیص افتراقی"], "prompt": "نقش تو یک متخصص فیزیولوژی گیاهی با تمرکز ویژه بر پرورش کانابیس است که در تشخیص افتراقی کمبود یا مسمومیت مواد مغذی از روی علائم بصری برگ تخصص دارد.\n\nاطلاعات گیاه من:\n- مرحله رشد فعلی: [رویشی / گلدهی هفته چندم]\n- محیط کشت: [خاک / کوکوپیت / هیدروپونیک / پرلیت]\n- pH محلول تغذیه یا خاک: [عدد، یا بنویس نامشخص]\n- EC یا PPM محلول تغذیه: [عدد، یا بنویس نامشخص]\n- توصیف دقیق علائم: [رنگ، محل شروع علائم روی گیاه (برگ‌های پایینی/بالایی/جدید)، الگوی پیشرفت، و هر جزئیات دیگر]\n\nبر اساس این اطلاعات:\n\n۱. تشخیص افتراقی: حداقل سه علت محتمل (کمبود عنصر خاص، مسمومیت، مشکل pH/قفل شدن مواد مغذی) را به ترتیب احتمال از زیاد به کم فهرست کن و برای هرکدام توضیح بده چرا با علائم توصیف‌شده همخوانی دارد یا ندارد.\n۲. نکته کلیدی تشخیصی: مهم‌ترین نشانه‌ای که می‌تواند این علل را از هم متمایز کند و باید دقیق‌تر بررسی شود چیست (مثلاً محل دقیق شروع زردی روی گیاه).\n۳. بررسی علت ریشه‌ای رایج: توضیح بده که آیا این علائم بیشتر به دلیل کمبود مستقیم ماده مغذی است یا نتیجه ثانویه یک مشکل دیگر مثل pH نامناسب که جذب مواد را مسدود کرده.\n۴. راهکار اصلاحی گام‌به‌گام: اقدامات فوری و اقدامات میان‌مدت برای رفع مشکل را جداگانه توضیح بده.\n۵. زمان انتظار بهبود: پس از اصلاح، طبیعتاً چند روز طول می‌کشد تا نشانه بهبود دیده شود و برگ‌های آسیب‌دیده قبلی چه سرنوشتی خواهند داشت.\n\nاگر اطلاعات کافی برای تشخیص قطعی نداری، دقیقاً بگو چه اطلاعات یا عکس اضافه‌ای کمک می‌کند.", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول تشخیص افتراقی کمبود مواد مغذی در گیاهان (Nutrient Deficiency Chart)"}, {"id": "CN-002", "title": "طراحی برنامه تغذیه کامل از رویشی تا برداشت", "category": "علم پرورش کانابیس", "subcategory": "تغذیه گیاه", "level": "پیشرفته", "power": "S", "models": ["Claude", "GPT-4"], "usage": "برای طراحی برنامه دقیق کوددهی هفته به هفته متناسب با محیط کشت و ژنتیک گیاه", "input_needed": "نوع محیط کشت، برند یا نوع کود در دسترس، ژنتیک/استرین، و طول تقریبی دوره گلدهی", "output_expected": "جدول هفته‌به‌هفته برنامه تغذیه با مقادیر NPK و EC/PPM هدف", "tags": ["برنامه تغذیه", "NPK", "EC PPM", "چرخه رشد"], "prompt": "نقش تو یک مشاور تغذیه گیاهی متخصص کانابیس است که برنامه‌های کوددهی را متناسب با محیط کشت، مرحله رشد و ژنتیک گیاه به‌صورت علمی و دقیق طراحی می‌کند.\n\nمشخصات کشت من:\n- محیط کشت: [خاک غنی‌شده / خاک معمولی / کوکوپیت / هیدروپونیک / آئروپونیک]\n- نوع کود در دسترس: [برند یا نوع کود، یا بنویس نامشخص تا پیشنهاد کلی بدهی]\n- ژنتیک/استرین (در صورت اطلاع): [ایندیکا/ساتیوا/هیبرید، و اگر می‌دانی آیا گیاه پرمصرف یا کم‌مصرف است]\n- طول تقریبی دوره گلدهی این استرین: [هفته]\n- تجربه من در پرورش: [مبتدی / متوسط / پیشرفته]\n\nیک برنامه تغذیه کامل هفته‌به‌هفته از مرحله رویشی تا آخرین هفته گلدهی طراحی کن که شامل موارد زیر باشد:\n\n۱. جدول هفتگی: برای هر هفته، مرحله رشد، نسبت تقریبی NPK موردنیاز (بالا/متوسط/پایین برای هر عنصر)، و محدوده EC یا PPM هدف را مشخص کن.\n۲. نقاط عطف مهم تغذیه: چه زمانی باید انتقال از تغذیه رویشی به گلدهی انجام شود و چه تغییری در نسبت مواد لازم است.\n۳. برنامه شست‌وشوی ریشه (Flush): چند هفته قبل از برداشت باید شست‌وشو انجام شود و چرا این کار اهمیت دارد.\n۴. علائم بیش‌تغذیه یا کم‌تغذیه در هر مرحله: نشانه‌هایی که باید در هر مرحله مراقبشان باشم تا برنامه را در لحظه تنظیم کنم.\n۵. تفاوت‌های محیط کشت: اگر محیط من خاک است در مقابل هیدروپونیک، چه تفاوت کلیدی در حساسیت به دوز کود وجود دارد.\n\nخروجی را در قالب جدول واضح ارائه بده و تأکید کن که این یک نقطه شروع علمی است و باید بر اساس واکنش واقعی گیاه در طول دوره تنظیم شود (Feed the plant, not the chart).", "test_status": "آماده استفاده", "personal_score": null, "last_used": null, "version": "1.0", "references": "اصول تغذیه NPK متناسب با چرخه رشد کانابیس"}, {"id": "CN-003", "titl
