<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ملفي الدراسي — السعي والفاينل والجدول</title>
  <style>
    :root {
      --bg: #0b0e14;
      --panel: #131823;
      --panel-2: #1b2231;
      --panel-3: #222b3d;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
      --border: #283246;
      --radius: 12px;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); line-height: 1.5; }
    header {
      display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center;
      padding: 14px 22px; background: rgba(19, 24, 35, 0.96); backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 20;
    }
    .brand-wrap { display: flex; align-items: center; gap: 14px; flex-wrap: wrap; }
    .brand h1 { margin: 0; font-size: 18px; letter-spacing: 0.2px; }
    .brand small { color: var(--muted); font-size: 12px; display: block; }
    .lang-switch {
      display: inline-flex; background: var(--panel-2); border: 1px solid var(--border);
      border-radius: 10px; padding: 3px; gap: 3px;
    }
    .lang-btn {
      border: none; background: transparent; color: var(--muted);
      padding: 5px 11px; border-radius: 7px; font-size: 12px; cursor: pointer; font-weight: 600;
    }
    .lang-btn.active { background: var(--accent); color: #06131c; }
    .tabs { display: flex; flex-wrap: wrap; gap: 6px; }
    .tab-btn {
      background: var(--panel-2); color: var(--text); border: 1px solid var(--border);
      padding: 8px 13px; border-radius: 9px; cursor: pointer; font-size: 13px; transition: 0.15s;
    }
    .tab-btn:hover { background: var(--panel-3); }
    .tab-btn.active { background: var(--accent); color: #07131c; border-color: var(--accent); font-weight: 700; }
    main { max-width: 1200px; margin: 22px auto; padding: 0 16px 48px; }
    .kpis { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 14px; margin-bottom: 20px; }
    .kpi {
      background: var(--panel); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 16px 18px; transition: 0.15s;
    }
    .kpi:hover { border-color: #3a4864; }
    .kpi .label { color: var(--muted); font-size: 12px; }
    .kpi .val { font-size: 26px; font-weight: 800; margin-top: 6px; color: var(--accent); }
    section.panel {
      display: none; background: var(--panel); border: 1px solid var(--border);
      border-radius: 14px; padding: 20px;
    }
    section.panel.active { display: block; }
    .panel-head {
      display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between;
      align-items: center; margin-bottom: 16px; padding-bottom: 12px; border-bottom: 1px solid var(--border);
    }
    .panel-head h2 { margin: 0; font-size: 17px; }
    .row-form {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 10px; margin-bottom: 18px;
    }
    input, select {
      width: 100%; padding: 9px 11px; border-radius: 9px;
      border: 1px solid var(--border); background: var(--panel-2); color: var(--text); font-size: 13px;
    }
    input:focus, select:focus { outline: none; border-color: var(--accent); }
    button {
      padding: 9px 13px; border-radius: 9px; border: 1px solid var(--border);
      background: var(--panel-2); color: var(--text); cursor: pointer; font-size: 13px; transition: 0.15s;
    }
    button:hover { filter: brightness(1.12); }
    .btn-add { background: var(--accent-2); color: #06150c; border: none; font-weight: 700; }
    .btn-del { background: #36191e; color: #fca5a5; border-color: #6b2933; padding: 6px 10px; font-size: 12px; }
    .table-wrap { overflow-x: auto; border: 1px solid var(--border); border-radius: 10px; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td { padding: 11px 10px; border-bottom: 1px solid var(--border); text-align: right; white-space: nowrap; }
    tr:last-child td { border-bottom: none; }
    th { color: var(--muted); font-weight: 600; background: rgba(255,255,255,0.03); }
    tbody tr:hover { background: rgba(255,255,255,0.02); }
    .badge { padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 700; display: inline-block; }
    .pass { background: rgba(34,197,94,.16); color: #86efac; }
    .mid { background: rgba(245,158,11,.16); color: #fcd34d; }
    .fail { background: rgba(239,68,68,.16); color: #fca5a5; }
    .task-item {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px;
      padding: 12px 14px; border: 1px solid var(--border); border-radius: 10px;
      background: var(--panel-2); margin-bottom: 9px;
    }
    .task-item.done .task-title { text-decoration: line-through; color: var(--muted); }
    .tools { display: flex; gap: 8px; flex-wrap: wrap; }
    .empty-msg { color: var(--muted); text-align: center; padding: 16px; }
    .grade-inp { width: 72px; text-align: center; padding: 6px; }
  </style>
</head>
<body>
  <header>
    <div class="brand-wrap">
      <div class="brand">
        <h1 data-i18n="appTitle">ملفي الدراسي — فاطمة</h1>
        <small data-i18n="appSub">تقنيات الأدلة الجنائية · المرحلة الثانية (حفظ تلقائي محلي)</small>
      </div>
      <div class="lang-switch" role="group" aria-label="Language">
        <button class="lang-btn active" id="btnAr" onclick="setLang('ar')">العربية</button>
        <button class="lang-btn" id="btnKu" onclick="setLang('ku')">کوردی</button>
      </div>
    </div>
    <div class="tabs">
      <button class="tab-btn active" data-tab="grades" data-i18n="tabGrades">الدرجات والسعي</button>
      <button class="tab-btn" data-tab="subjects" data-i18n="tabSubjects">المواد</button>
      <button class="tab-btn" data-tab="schedule" data-i18n="tabSchedule">الجدول الدراسي</button>
      <button class="tab-btn" data-tab="tasks" data-i18n="tabTasks">قائمة المهام</button>
      <button class="tab-btn" data-tab="exams" data-i18n="tabExams">جدول الامتحانات</button>
    </div>
  </header>

  <main>
    <div class="kpis">
      <div class="kpi"><div class="label" data-i18n="kpiSubjectsLabel">عدد المواد</div><div class="val" id="kpiSubjects">0</div></div>
      <div class="kpi"><div class="label" data-i18n="kpiPursuitLabel">متوسط السعي النهائي</div><div class="val" id="kpiPursuit">0%</div></div>
      <div class="kpi"><div class="label" data-i18n="kpiAvgLabel">المعدل التقديري (من 100)</div><div class="val" id="kpiAvg">0%</div></div>
      <div class="kpi"><div class="label" data-i18n="kpiTasksLabel">المهام المتبقية</div><div class="val" id="kpiTasks">0</div></div>
    </div>

    <!-- الدرجات والسعي -->
    <section id="tab-grades" class="panel active">
      <div class="panel-head">
        <h2 data-i18n="gradesTitle">السعي الشهري · السعي النهائي · الفاينل</h2>
        <div class="tools">
          <button onclick="exportData()" data-i18n="btnExport">تصدير نسخة JSON</button
