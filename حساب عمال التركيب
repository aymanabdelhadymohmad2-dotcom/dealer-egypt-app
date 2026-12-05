<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>شركة ديلر مصر للمقاولات والانشات والتوريد</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Cairo', 'Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#eff6ff',
              100: '#dbeafe',
              500: '#2563eb',
              600: '#1d4ed8',
              700: '#1e40af',
              800: '#1e3a8a',
              900: '#172554',
            },
            accent: {
              500: '#0d9488',
              600: '#0f766e',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      font-family: 'Cairo', 'Inter', sans-serif;
      font-variant-numeric: tabular-nums;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: rgba(148, 163, 184, 0.15);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(100, 116, 139, 0.45);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(71, 85, 105, 0.7);
    }

    @media print {
      .no-print {
        display: none !important;
      }
      body {
        background: #ffffff !important;
        color: #0f172a !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
        break-inside: avoid;
      }
      .table-scroll {
        overflow: visible !important;
      }
      table {
        font-size: 11px !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-900 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200">

  <!-- تنبيهات عائمة -->
  <div id="toast-container" class="fixed top-4 left-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none no-print"></div>

  <!-- نافذة تأكيد مخصصة -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/60 backdrop-blur-xs p-4 no-print">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <h3 id="confirm-title" class="text-lg font-bold text-slate-900 dark:text-white mb-2">تأكيد الإجراء</h3>
      <p id="confirm-message" class="text-sm text-slate-600 dark:text-slate-300 mb-6 leading-relaxed"></p>
      <div class="flex items-center justify-end gap-3">
        <button id="confirm-cancel-btn" type="button" class="px-4 py-2 rounded-xl border border-slate-300 dark:border-slate-600 text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800 font-semibold text-sm transition">
          إلغاء
        </button>
        <button id="confirm-ok-btn" type="button" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-semibold text-sm shadow transition">
          تأكيد التنفيذ
        </button>
      </div>
    </div>
  </div>

  <!-- نافذة كشف حساب العامل التفصيلي -->
  <div id="statement-modal" class="fixed inset-0 z-40 hidden items-center justify-center bg-slate-950/65 backdrop-blur-xs p-3 sm:p-6 overflow-y-auto">
    <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl max-w-5xl w-full my-auto shadow-2xl overflow-hidden print-card">
      <div class="bg-gradient-to-l from-brand-800 to-brand-600 text-white px-5 py-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <span class="text-xs bg-white/15 px-2.5 py-0.5 rounded-full">كشف حساب تفصيلي للعامل</span>
          <h3 id="statement-worker-title" class="text-xl font-extrabold mt-1">اسم العامل</h3>
          <p class="text-xs text-blue-100 mt-0.5">شركة ديلر مصر للمقاولات والانشات والتوريد — سجل العمليات والمسحوبات</p>
        </div>
        <div class="flex items-center gap-2 no-print">
          <button onclick="window.print()" type="button" class="px-3.5 py-2 rounded-xl bg-white/15 hover:bg-white/25 text-white text-xs sm:text-sm font-bold flex items-center gap-1.5 transition">
            <span>🖨️</span>
            <span>طباعة الكشف</span>
          </button>
          <button onclick="closeStatementModal()" type="button" class="px-3.5 py-2 rounded-xl bg-rose-500 hover:bg-rose-600 text-white text-xs sm:text-sm font-bold transition">
            إغلاق ✕
          </button>
        </div>
      </div>
      <div id="statement-body" class="p-4 sm:p-6 space-y-6 max-h-[82vh] overflow-y-auto"></div>
    </div>
  </div>

  <!-- الرأس الرئيسي للتطبيق -->
  <header class="bg-white dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 sticky top-0 z-30 shadow-xs no-print">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-brand-700 via-brand-600 to-accent-600 text-white flex items-center justify-center font-extrabold text-xl shadow-md shrink-0">
            د م
          </div>
          <div>
            <h1 class="text-lg sm:text-xl font-extrabold text-slate-900 dark:text-white">
              شركة ديلر مصر للمقاولات والانشات والتوريد
            </h1>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <button id="theme-toggle-btn" type="button" onclick="toggleDarkMode()" class="px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 hover:bg-slate-100 dark:hover:bg-slate-700 text-xs font-bold flex items-center gap-1.5 transition">
            <span id="theme-icon">🌙</span>
            <span id="theme-label">الوضع الليلي</span>
          </button>

          <button type="button" onclick="exportJSONBackup()" class="px-3 py-2 rounded-xl bg-brand-50 dark:bg-brand-950/60 hover:bg-brand-100 dark:hover:bg-brand-900 text-brand-700 dark:text-brand-300 border border-brand-200 dark:border-brand-800 text-xs font-bold flex items-center gap-1.5 transition">
            <span>💾</span>
            <span>تصدير JSON</span>
          </button>

          <label class="px-3 py-2 rounded-xl bg-amber-50 dark:bg-amber-950/50 hover:bg-amber-100 dark:hover:bg-amber-900/60 text-amber-800 dark:text-amber-300 border border-amber-200 dark:border-amber-800 text-xs font-bold flex items-center gap-1.5 cursor-pointer transition">
            <span>📂</span>
            <span>استيراد JSON</span>
            <input id="import-json-input" type="file" accept=".json,application/json" class="hidden" onchange="importJSONBackup(event)" />
          </label>

          <button type="button" onclick="exportActiveTabCSV()" class="px-3 py-2 rounded-xl bg-emerald-50 dark:bg-emerald-950/50 hover:bg-emerald-100 dark:hover:bg-emerald-900/60 text-emerald-800 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800 text-xs font-bold flex items-center gap-1.5 transition">
            <span>📊</span>
            <span>تصدير CSV</span>
          </button>

          <button type="button" onclick="window.print()" class="px-3 py-2 rounded-xl bg-slate-800 dark:bg-slate-700 hover:bg-slate-900 dark:hover:bg-slate-600 text-white text-xs font-bold flex items-center gap-1.5 transition">
            <span>🖨️</span>
            <span>طباعة</span>
          </button>
        </div>
      </div>

      <!-- تبويبات التنقل الرئيسية -->
      <nav aria-label="التبويبات الرئيسية" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 mt-4 pt-3 border-t border-slate-100 dark:border-slate-800">
        <button id="tab-btn-daily" type="button" onclick="switchTab('daily')" class="tab-btn flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-sm transition shadow-xs">
          <span>👷‍♂️</span>
          <span>يوميات العمال</span>
        </button>
        <button id="tab-btn-accounts" type="button" onclick="switchTab('accounts')" class="tab-btn flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-sm transition shadow-xs">
          <span>📒</span>
          <span>حساب العمال</span>
        </button>
        <button id="tab-btn-excavation" type="button" onclick="switchTab('excavation')" class="tab-btn flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-sm transition shadow-xs">
          <span>🚧</span>
          <span>أعمال الحفر</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- المحتوى الرئيسي -->
  <main class="max-w-7xl mx-auto px-3 sm:px-6 py-6 space-y-6">

    <!-- ترويسة خاصة بالطباعة -->
    <div class="hidden print:block border-b-2 border-slate-800 pb-3 mb-4">
      <div class="flex justify-between items-center">
        <div>
          <h2 class="text-xl font-bold">شركة ديلر مصر للمقاولات والانشات والتوريد</h2>
          <p id="print-section-title" class="text-sm text-slate-600">تقرير النظام</p>
        </div>
        <div class="text-left text-xs text-slate-600">
          <p>تاريخ الطباعة: <span id="print-date"></span></p>
          <p>تصميم وتنفيذ: ايمن عبدالهادى محمد — شركة ديلر مصر للمقاولات والانشات والتوريد</p>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- التبويب الأول: يوميات العمال -->
    <!-- ===================================================================== -->
    <section id="section-daily" class="tab-section space-y-6">
      <div id="daily-kpi-cards" class="grid grid-cols-2 md:grid-cols-3 xl:grid-cols-6 gap-3 sm:gap-4 no-print"></div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm p-4 sm:p-6 no-print">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-5 border-b border-slate-100 dark:border-slate-800">
          <div>
            <h2 id="daily-form-title" class="text-lg font-extrabold text-slate-900 dark:text-white flex items-center gap-2">
              <span class="w-2.5 h-6 rounded-full bg-brand-600 inline-block"></span>
              <span>تسجيل يومية عامل / حركة مالية (إنتاج / يومية / وارد / نثريات / خصم)</span>
            </h2>
            <p class="text-xs text-slate-500 dark:text-slate-400 mt-1">
              يتم قسمة ناتج الشغل (إنتاج + يومية) على عدد العمال بدون نثريات وبدون سلف، والوارد والنثريات للخزينة فقط، والسلفة تُخصم من العامل المحدد باسمه فقط.
            </p>
          </div>
          <button id="cancel-edit-daily-btn" type="button" onclick="resetDailyForm()" class="hidden px-3.5 py-1.5 rounded-xl bg-slate-200 dark:bg-slate-700 text-slate-800 dark:text-slate-100 text-xs font-bold hover:bg-slate-300 transition">
            إلغاء وضع التعديل
          </button>
        </div>

        <form id="daily-form" onsubmit="handleDailySubmit(event)" class="space-y-5">
          <input type="hidden" id="daily-edit-id" value="" />

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
            <div>
              <label for="daily-date" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1.5">
                التاريخ <span class="text-rose-500">*</span>
              </label>
              <input id="daily-date" type="date" required class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>

            <div class="lg:col-span-2">
              <label for="daily-worker-select" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1.5">
                اسم العامل (اختيار عامل حالي أو كتابة اسم جديد)
              </label>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <select id="daily-worker-select" onchange="onWorkerSelectChange()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500">
                  <option value="">-- اختر عاملاً مسجلاً --</option>
                </select>
                <input id="daily-worker-name" type="text" placeholder="أو اكتب اسم العامل هنا..." class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-brand-500" />
              </div>
            </div>

            <div>
              <label for="daily-calc-type" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1.5">
                نوع الحساب
              </label>
              <select id="daily-calc-type" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500">
                <option value="إنتاج ويومية">إنتاج ويومية</option>
                <option value="إنتاج">إنتاج فقط</option>
                <option value="يومية">يومية فقط</option>
                <option value="حركة مالية / خصم">حركة مالية / خصم</option>
              </select>
            </div>

            <div>
              <label for="daily-workers-count" class="block text-xs font-bold text-brand-800 dark:text-brand-300 mb-1.5">
                عدد العمال
              </label>
              <input id="daily-workers-count" type="number" step="1" min="1" value="1" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-brand-300 dark:border-brand-700 bg-brand-50/60 dark:bg-brand-950/30 px-3.5 py-2.5 text-sm font-extrabold text-brand-900 dark:text-brand-200 focus:outline-none focus:ring-2 focus:ring-brand-500" />
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
            <div class="p-4 rounded-2xl bg-blue-50/60 dark:bg-blue-950/25 border border-blue-200/80 dark:border-blue-900/50 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-sm font-extrabold text-blue-900 dark:text-blue-200">📦 تركيب بكس خارجي</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-100 dark:bg-blue-900 text-blue-800 dark:text-blue-200">
                  الناتج: <span id="calc-ext-total">0.00</span>
                </span>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="ext-count" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">تركيب بكس خارجي (عدد)</label>
                  <input id="ext-count" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-blue-500" />
                </div>
                <div>
                  <label for="ext-price" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">السعر</label>
                  <input id="ext-price" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-blue-500" />
                </div>
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-indigo-50/60 dark:bg-indigo-950/25 border border-indigo-200/80 dark:border-indigo-900/50 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-sm font-extrabold text-indigo-900 dark:text-indigo-200">📥 تركيب بكس داخلي</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-indigo-100 dark:bg-indigo-900 text-indigo-800 dark:text-indigo-200">
                  الناتج: <span id="calc-int-total">0.00</span>
                </span>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="int-count" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">تركيب بكس داخلي (عدد)</label>
                  <input id="int-count" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
                </div>
                <div>
                  <label for="int-price" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">السعر</label>
                  <input id="int-price" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
                </div>
              </div>
            </div>

            <div class="p-4 rounded-2xl bg-teal-50/60 dark:bg-teal-950/25 border border-teal-200/80 dark:border-teal-900/50 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-sm font-extrabold text-teal-900 dark:text-teal-200">📏 طول الريتريفة</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-teal-100 dark:bg-teal-900 text-teal-800 dark:text-teal-200">
                  الناتج: <span id="calc-ret-total">0.00</span>
                </span>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="ret-length" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">طول الريتريفة (متر)</label>
                  <input id="ret-length" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-teal-500" />
                </div>
                <div>
                  <label for="ret-price" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">سعر المتر</label>
                  <input id="ret-price" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-teal-500" />
                </div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-stretch">
            <div class="lg:col-span-4 p-4 rounded-2xl bg-amber-50/70 dark:bg-amber-950/25 border border-amber-200/80 dark:border-amber-900/50 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-sm font-extrabold text-amber-900 dark:text-amber-200">🗓️ اليومية وأجرة اليومية</span>
                <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-100 dark:bg-amber-900 text-amber-800 dark:text-amber-200">
                  إجمالي اليومية: <span id="calc-day-total">0.00</span>
                </span>
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label for="day-count" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">اليومية (عدد الأيام)</label>
                  <input id="day-count" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
                </div>
                <div>
                  <label for="day-wage" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">أجرة اليومية</label>
                  <input id="day-wage" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
                </div>
              </div>
            </div>

            <!-- ما يخص العامل + الإجمالي + نصيب الفرد من الناتج -->
            <div class="lg:col-span-5 grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <div class="p-3.5 rounded-2xl bg-slate-900 text-white dark:bg-slate-800 flex flex-col justify-between">
                <span class="text-[11px] font-bold text-slate-300">ما يخص الشغل (إنتاج)</span>
                <div id="calc-worker-share" class="text-xl font-extrabold text-emerald-400 mt-1.5">0.00</div>
                <span class="text-[10px] text-slate-400 mt-1">بدون نثريات أو سلف</span>
              </div>
              <div class="p-3.5 rounded-2xl bg-gradient-to-br from-brand-700 to-brand-900 text-white flex flex-col justify-between shadow-md">
                <span class="text-[11px] font-bold text-blue-100">إجمالي الناتج (بدون نثريات/سلف)</span>
                <div id="calc-grand-total" class="text-xl font-extrabold text-white mt-1.5">0.00</div>
                <span class="text-[10px] text-blue-200 mt-1">إنتاج + يومية</span>
              </div>
              <div class="p-3.5 rounded-2xl bg-gradient-to-br from-accent-600 to-teal-800 text-white flex flex-col justify-between shadow-md">
                <span class="text-[11px] font-bold text-teal-100">نصيب الفرد (÷ عدد العمال)</span>
                <div id="calc-per-worker" class="text-xl font-extrabold text-amber-200 mt-1.5">0.00</div>
                <span class="text-[10px] text-teal-100 mt-1">مقسوم على عدد العمال</span>
              </div>
            </div>

            <div class="lg:col-span-3 flex flex-col justify-center gap-2">
              <button id="daily-submit-btn" type="submit" class="w-full py-3.5 px-4 rounded-2xl bg-brand-600 hover:bg-brand-700 active:scale-[0.99] text-white font-extrabold text-sm shadow-lg shadow-brand-600/25 transition flex items-center justify-center gap-2">
                <span>➕</span>
                <span>حفظ اليومية والبيانات المالية</span>
              </button>
              <button type="button" onclick="clearDailyInputs()" class="w-full py-2 px-3 rounded-xl border border-slate-300 dark:border-slate-700 text-xs font-bold text-slate-600 dark:text-slate-300 hover:bg-slate-100 dark:hover:bg-slate-800 transition">
                تفريغ الحقول
              </button>
            </div>
          </div>

          <!-- المبالغ الواردة، النثريات، والخصم/السلفة المحددة باسم العامل -->
          <div class="p-4 sm:p-5 rounded-2xl bg-slate-50 dark:bg-slate-800/60 border border-slate-200 dark:border-slate-700 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span class="text-sm font-extrabold text-slate-900 dark:text-white">
                💼 الوارد من العملاء/الشركات، النثريات، والسلف/الخصم المحدد باسم العامل
              </span>
              <span class="text-[11px] font-bold text-slate-500 dark:text-slate-400">
                الوارد والنثريات لا تُقسم على العمال • السلفة تُخصم من «اسم العامل المخصوم عليه» فقط
              </span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              <div>
                <label for="incoming-amount" class="block text-xs font-bold text-emerald-800 dark:text-emerald-300 mb-1">
                  المبالغ الواردة من العملاء أو الشركات
                </label>
                <input id="incoming-amount" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-emerald-300 dark:border-emerald-800 bg-white dark:bg-slate-900 px-3.5 py-2 text-sm font-bold text-emerald-700 dark:text-emerald-300 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>

              <div>
                <label for="petty-cash-amount" class="block text-xs font-bold text-amber-800 dark:text-amber-300 mb-1">
                  نثريات ومصروفات عامة
                </label>
                <input id="petty-cash-amount" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-amber-300 dark:border-amber-800 bg-white dark:bg-slate-900 px-3.5 py-2 text-sm font-bold text-amber-800 dark:text-amber-300 focus:outline-none focus:ring-2 focus:ring-amber-500" />
              </div>

              <div>
                <label for="deduction-amount" class="block text-xs font-bold text-rose-800 dark:text-rose-300 mb-1">
                  مبلغ الخصم / السلفة
                </label>
                <input id="deduction-amount" type="number" step="any" min="0" value="0" oninput="recalculateDailyForm()" class="w-full rounded-xl border border-rose-300 dark:border-rose-800 bg-white dark:bg-slate-900 px-3.5 py-2 text-sm font-bold text-rose-700 dark:text-rose-300 focus:outline-none focus:ring-2 focus:ring-rose-500" />
              </div>

              <div>
                <label for="deduction-target-worker" class="block text-xs font-bold text-rose-800 dark:text-rose-300 mb-1">
                  اسم العامل المخصوم عليه (إجباري عند وجود خصم/سلفة)
                </label>
                <input id="deduction-target-worker" list="workers-datalist" type="text" placeholder="اكتب اسم العامل المخصوم عليه..." class="w-full rounded-xl border border-rose-300 dark:border-rose-800 bg-white dark:bg-slate-900 px-3.5 py-2 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-rose-500" />
                <datalist id="workers-datalist"></datalist>
              </div>
            </div>
          </div>
        </form>
      </div>

      <!-- فلاتر البحث وجدول يوميات العمال -->
      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm overflow-hidden print-card">
        <div class="p-4 sm:p-5 border-b border-slate-200 dark:border-slate-800 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4 no-print">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 dark:text-white">سجل يوميات العمال التفصيلي</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400">يمكنك التصفية بالاسم أو التاريخ أو تعديل وحذف أي سجل مباشرة</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 w-full lg:w-auto">
            <input id="filter-daily-worker" type="text" oninput="renderDailyTable()" placeholder="🔍 بحث باسم العامل..." class="rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500" />
            <input id="filter-daily-date" type="date" onchange="renderDailyTable()" class="rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500" />
            <button type="button" onclick="resetDailyFilters()" class="px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 hover:bg-slate-100 dark:hover:bg-slate-800 text-xs font-bold transition">
              إعادة ضبط الفلاتر
            </button>
          </div>
        </div>

        <div class="overflow-x-auto table-scroll">
          <table class="w-full text-right border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 dark:bg-slate-800/90 text-slate-700 dark:text-slate-200 border-b border-slate-200 dark:border-slate-700">
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">#</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">التاريخ</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">اسم العامل</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">النوع</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-brand-50/70 dark:bg-brand-950/35 text-brand-900 dark:text-brand-200">عدد العمال</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">بكس خارجي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">سعر الخارجي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-blue-50/70 dark:bg-blue-950/40">ناتج الخارجي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">بكس داخلي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">سعر الداخلي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-indigo-50/70 dark:bg-indigo-950/40">ناتج الداخلي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">طول الريتريفة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">سعر المتر</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-teal-50/70 dark:bg-teal-950/40">ناتج الريتريفة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-emerald-50/80 dark:bg-emerald-950/40 text-emerald-900 dark:text-emerald-200">ما يخص العامل</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">اليومية</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">أجرة اليومية</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-amber-50/80 dark:bg-amber-950/40">إجمالي اليومية</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-brand-50 dark:bg-brand-950/60 text-brand-900 dark:text-brand-200">الإجمالي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-accent-50 dark:bg-teal-950/50 text-teal-900 dark:text-teal-200">نصيب الفرد (÷ العدد)</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-emerald-50/80 dark:bg-emerald-950/40 text-emerald-900 dark:text-emerald-200">وارد عملاء/شركات</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-amber-50/70 dark:bg-amber-950/30 text-amber-900 dark:text-amber-200">نثريات</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-rose-50/80 dark:bg-rose-950/40 text-rose-900 dark:text-rose-200">مبلغ الخصم/السلفة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-rose-50/50 dark:bg-rose-950/25 text-rose-900 dark:text-rose-200">العامل المخصوم عليه</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap no-print">إجراءات</th>
              </tr>
            </thead>
            <tbody id="daily-table-body" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
            <tfoot id="daily-table-foot" class="bg-slate-100 dark:bg-slate-800 font-extrabold border-t-2 border-slate-300 dark:border-slate-600"></tfoot>
          </table>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب الثاني: حساب العمال -->
    <!-- ===================================================================== -->
    <section id="section-accounts" class="tab-section hidden space-y-6">
      <div id="accounts-kpi-cards" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 no-print"></div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm p-4 sm:p-6 no-print">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-100 dark:border-slate-800">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900 dark:text-white flex items-center gap-2">
              <span class="w-2.5 h-6 rounded-full bg-accent-600 inline-block"></span>
              <span>تسجيل سلفة أو خصم على اسم عامل محدد</span>
            </h2>
            <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
              يُطبق الخصم أو السلفة على حساب العامل المحدد فقط دون أي تأثير على باقي العمال أو الوارد أو النثريات.
            </p>
          </div>
        </div>

        <form id="advance-form" onsubmit="handleAdvanceSubmit(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3.5 items-end">
          <div>
            <label for="advance-worker" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">اسم العامل <span class="text-rose-500">*</span></label>
            <select id="advance-worker" required class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-accent-500">
              <option value="">-- اختر العامل --</option>
            </select>
          </div>
          <div>
            <label for="advance-date" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">التاريخ <span class="text-rose-500">*</span></label>
            <input id="advance-date" type="date" required class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-accent-500" />
          </div>
          <div>
            <label for="advance-amount" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">قيمة السلفة / الدفعة <span class="text-rose-500">*</span></label>
            <input id="advance-amount" type="number" step="any" min="0.01" required placeholder="0.00" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-accent-500" />
          </div>
          <div>
            <label for="advance-note" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">بيان / ملاحظة</label>
            <input id="advance-note" type="text" placeholder="مثال: سلفة نقدية أو تحويل" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-accent-500" />
          </div>
          <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-accent-600 hover:bg-accent-700 text-white font-extrabold text-sm shadow transition">
            + إضافة سلفة للعامل
          </button>
        </form>
      </div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm overflow-hidden print-card">
        <div class="p-4 sm:p-5 border-b border-slate-200 dark:border-slate-800 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 dark:text-white">كشف حسابات العمال المستقلة</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400">يتم تجميع مستحقات كل عامل تلقائياً وخصم المبالغ المكتوبة باسمه فقط في «اسم العامل المخصوم عليه».</p>
          </div>
          <input id="filter-account-worker" type="text" oninput="renderAccountsTable()" placeholder="🔍 ابحث عن اسم عامل..." class="rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2 text-xs sm:text-sm font-semibold w-full sm:w-64 no-print focus:outline-none focus:ring-2 focus:ring-brand-500" />
        </div>

        <div class="overflow-x-auto table-scroll">
          <table class="w-full text-right border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 dark:bg-slate-800/90 text-slate-700 dark:text-slate-200 border-b border-slate-200 dark:border-slate-700">
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">#</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">اسم العامل</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">عدد الأياميات</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">إجمالي الخارجي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">إجمالي الداخلي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">إجمالي الريتريفة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-emerald-50/70 dark:bg-emerald-950/35">ما يخص العامل (إنتاج)</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">إجمالي اليوميات</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-brand-50 dark:bg-brand-950/50 text-brand-900 dark:text-brand-200">الإجمالي المستحق</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap text-rose-700 dark:text-rose-300">المخصوم باسم العامل (سلف/خصم)</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-amber-50 dark:bg-amber-950/40 text-amber-900 dark:text-amber-200">الرصيد الصافي المتبقي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">الحالة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap no-print">تفاصيل</th>
              </tr>
            </thead>
            <tbody id="accounts-table-body" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
            <tfoot id="accounts-table-foot" class="bg-slate-100 dark:bg-slate-800 font-extrabold border-t-2 border-slate-300 dark:border-slate-600"></tfoot>
          </table>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب الثالث: أعمال الحفر -->
    <!-- ===================================================================== -->
    <section id="section-excavation" class="tab-section hidden space-y-6">
      <div id="excavation-kpi-cards" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 no-print"></div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm p-4 sm:p-6 no-print">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-5 border-b border-slate-100 dark:border-slate-800">
          <div>
            <h2 id="excavation-form-title" class="text-lg font-extrabold text-slate-900 dark:text-white flex items-center gap-2">
              <span class="w-2.5 h-6 rounded-full bg-amber-600 inline-block"></span>
              <span>تسجيل بيان أعمال حفر جديد</span>
            </h2>
            <p class="text-xs text-slate-500 dark:text-slate-400 mt-0.5">
              يتم حساب «المتبقي» تلقائياً بطرح «تم حفر» من «طول الحفر» مع إظهار حالة تنزيل القعدة وتركيب البودي.
            </p>
          </div>
          <button id="cancel-edit-exc-btn" type="button" onclick="resetExcavationForm()" class="hidden px-3.5 py-1.5 rounded-xl bg-slate-200 dark:bg-slate-700 text-slate-800 dark:text-slate-100 text-xs font-bold hover:bg-slate-300 transition">
            إلغاء التعديل
          </button>
        </div>

        <form id="excavation-form" onsubmit="handleExcavationSubmit(event)" class="space-y-4">
          <input type="hidden" id="exc-edit-id" value="" />

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div>
              <label for="exc-cabinet" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">رقم الكابينة <span class="text-rose-500">*</span></label>
              <input id="exc-cabinet" type="text" required placeholder="مثال: CAB-104" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label for="exc-date" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">التاريخ <span class="text-rose-500">*</span></label>
              <input id="exc-date" type="date" required class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div class="sm:col-span-2">
              <label for="exc-street" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">اسم الشارع <span class="text-rose-500">*</span></label>
              <input id="exc-street" type="text" required placeholder="مثال: شارع الجمهورية / منطقة الكابينة" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div>
              <label for="exc-type" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">نوع الحفر</label>
              <select id="exc-type" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500">
                <option value="مختلط">مختلط</option>
                <option value="يدوي">يدوي</option>
                <option value="حفار">حفار</option>
                <option value="ترنشر">ترنشر</option>
              </select>
            </div>

            <div>
              <label for="exc-manual" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">يدوي (متر)</label>
              <input id="exc-manual" type="number" step="any" min="0" value="0" oninput="recalculateExcavationForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label for="exc-digger" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">حفار (متر)</label>
              <input id="exc-digger" type="number" step="any" min="0" value="0" oninput="recalculateExcavationForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label for="exc-trencher" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">ترنشر (متر)</label>
              <input id="exc-trencher" type="number" step="any" min="0" value="0" oninput="recalculateExcavationForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div>
              <label for="exc-total-len" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">طول الحفر (متر)</label>
              <input id="exc-total-len" type="number" step="any" min="0" value="0" oninput="recalculateExcavationForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label for="exc-done-len" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">تم حفر (متر)</label>
              <input id="exc-done-len" type="number" step="any" min="0" value="0" oninput="recalculateExcavationForm()" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div class="p-3 rounded-xl bg-amber-50 dark:bg-amber-950/30 border border-amber-200 dark:border-amber-800 flex flex-col justify-center">
              <span class="text-[11px] font-bold text-amber-800 dark:text-amber-300">المتبقي تلقائياً (طول الحفر - تم حفر)</span>
              <span id="calc-exc-rem" class="text-lg font-extrabold text-amber-900 dark:text-amber-200">0.00 م</span>
            </div>

            <div>
              <label for="exc-bundle" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">نوع البندل</label>
              <input id="exc-bundle" type="text" placeholder="مثال: بندل 12 أو بندل 24" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
            <div>
              <label for="exc-base" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">تنزيل قعدة</label>
              <select id="exc-base" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500">
                <option value="تم التنزيل">تم التنزيل</option>
                <option value="جاري التنزيل">جاري التنزيل</option>
                <option value="لم يتم">لم يتم</option>
              </select>
            </div>

            <div>
              <label for="exc-body" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">تركيب بودي</label>
              <select id="exc-body" class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500">
                <option value="تم التركيب">تم التركيب</option>
                <option value="جاري التركيب">جاري التركيب</option>
                <option value="لم يتم">لم يتم</option>
              </select>
            </div>

            <div>
              <label for="exc-notes" class="block text-xs font-bold text-slate-700 dark:text-slate-300 mb-1">ملاحظات</label>
              <input id="exc-notes" type="text" placeholder="ملاحظات الموقع أو التراخيص أو الكابينة..." class="w-full rounded-xl border border-slate-300 dark:border-slate-700 bg-white dark:bg-slate-800 px-3.5 py-2.5 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>
          </div>

          <div class="flex justify-end">
            <button id="exc-submit-btn" type="submit" class="w-full sm:w-auto py-3 px-6 rounded-2xl bg-amber-600 hover:bg-amber-700 text-white font-extrabold text-sm shadow-md transition flex items-center justify-center gap-2">
              <span>➕</span>
              <span>حفظ سجل الحفر</span>
            </button>
          </div>
        </form>
      </div>

      <div class="bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 rounded-2xl shadow-sm overflow-hidden print-card">
        <div class="p-4 sm:p-5 border-b border-slate-200 dark:border-slate-800 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-slate-900 dark:text-white">سجل أعمال الحفر والكبائن</h3>
            <p class="text-xs text-slate-500 dark:text-slate-400">متابعة أطوال الحفر اليدوي والحفار والترنشر وحالة القعدة والبودي</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 w-full lg:w-auto no-print">
            <input id="filter-exc-search" type="text" oninput="renderExcavationTable()" placeholder="🔍 بحث برقم الكابينة أو الشارع أو البندل..." class="rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
            <input id="filter-exc-date" type="date" onchange="renderExcavationTable()" class="rounded-xl border border-slate-300 dark:border-slate-700 bg-slate-50 dark:bg-slate-800 px-3.5 py-2 text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
        </div>

        <div class="overflow-x-auto table-scroll">
          <table class="w-full text-right border-collapse text-xs sm:text-sm">
            <thead>
              <tr class="bg-slate-100 dark:bg-slate-800/90 text-slate-700 dark:text-slate-200 border-b border-slate-200 dark:border-slate-700">
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">#</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">رقم الكابينة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">التاريخ</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">اسم الشارع</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">نوع الحفر</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">يدوي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">حفار</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">ترنشر</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-blue-50/70 dark:bg-blue-950/35">طول الحفر</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-emerald-50/70 dark:bg-emerald-950/35">تم حفر</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap bg-amber-50/80 dark:bg-amber-950/40 text-amber-900 dark:text-amber-200">المتبقي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">نوع البندل</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">تنزيل قعدة</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">تركيب بودي</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap">ملاحظات</th>
                <th class="py-3 px-3 font-extrabold whitespace-nowrap no-print">إجراءات</th>
              </tr>
            </thead>
            <tbody id="excavation-table-body" class="divide-y divide-slate-100 dark:divide-slate-800"></tbody>
            <tfoot id="excavation-table-foot" class="bg-slate-100 dark:bg-slate-800 font-extrabold border-t-2 border-slate-300 dark:border-slate-600"></tfoot>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- تذييل الصفحة -->
  <footer class="bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800 mt-12 py-5 px-4">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3 text-center sm:text-right">
      <div class="text-xs sm:text-sm font-bold text-slate-700 dark:text-slate-200">
        تصميم وتنفيذ: ايمن عبدالهادى محمد — شركة ديلر مصر للمقاولات والانشات والتوريد
      </div>
      <div class="text-xs text-slate-500 dark:text-slate-400">
        جميع البيانات محفوظة محلياً على المتصفح (localStorage) مع دعم النسخ الاحتياطي JSON والطباعة
      </div>
    </div>
  </footer>

  <script>
    /* =========================================================================
       تعريف الدوال العامة مبكراً وتصحيح المراجع الدائرية
       ========================================================================= */
    let isRenderingAll = false;

    /* =========================================================================
       إدارة الحالة والبيانات (localStorage) — مصدر واحد للحقيقة بدون حلقات دائرية
       ========================================================================= */
    const STORAGE_KEY = 'dealer_egypt_contracting_system_v4';

    function uid(prefix = 'id') {
      return `${prefix}_${Date.now().toString(36)}_${Math.random().toString(36).slice(2, 7)}`;
    }

    function todayISO() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function normalizeArabicName(name) {
      return String(name || '')
        .trim()
        .replace(/[إأآا]/g, 'ا')
        .replace(/ى/g, 'ي')
        .replace(/ة/g, 'ه')
        .replace(/[\u064B-\u065F]/g, '')
        .replace(/\s+/g, ' ')
        .toLowerCase();
    }

    function toNum(val) {
      const n = parseFloat(val);
      return Number.isFinite(n) ? n : 0;
    }

    function toWorkerCount(val) {
      const n = Math.floor(parseFloat(val));
      return Number.isFinite(n) && n > 0 ? n : 1;
    }

    function formatNum(val) {
      return toNum(val).toLocaleString('en-US', {
        minimumFractionDigits: 2,
        maximumFractionDigits: 2,
      });
    }

    function escapeHTML(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function getSeedData() {
      const t = todayISO();
      return {
        activeTab: 'daily',
        darkMode: false,
        dailyEntries: [
          {
            id: uid('d'),
            date: t,
            workerName: 'محمود السيد',
            calcType: 'إنتاج ويومية',
            workersCount: 2,
            extCount: 4,
            extPrice: 350,
            intCount: 2,
            intPrice: 250,
            retLength: 30,
            retPrice: 40,
            dayCount: 1,
            dayWage: 300,
            incomingAmount: 15000,
            pettyCashAmount: 450,
            deductionAmount: 500,
            deductionTargetWorker: 'محمود السيد',
          },
          {
            id: uid('d'),
            date: t,
            workerName: 'إبراهيم حسن',
            calcType: 'إنتاج ويومية',
            workersCount: 1,
            extCount: 3,
            extPrice: 350,
            intCount: 1,
            intPrice: 250,
            retLength: 20,
            retPrice: 40,
            dayCount: 1,
            dayWage: 300,
            incomingAmount: 0,
            pettyCashAmount: 150,
            deductionAmount: 0,
            deductionTargetWorker: '',
          }
        ],
        advances: [
          {
            id: uid('adv'),
            workerName: 'محمود السيد',
            date: t,
            amount: 1000,
            note: 'سلفة نقدية من الموقع'
          }
        ],
        excavationEntries: [
          {
            id: uid('exc'),
            cabinetNumber: 'CAB-101',
            date: t,
            streetName: 'شارع الجيش الرئيسي',
            excType: 'مختلط',
            manualLen: 45,
            diggerLen: 80,
            trencherLen: 0,
            totalLen: 125,
            doneLen: 95,
            bundleType: 'بندل 24',
            baseStatus: 'تم التنزيل',
            bodyStatus: 'جاري التركيب',
            notes: 'تم الانتهاء من القطاع الأول وجاري استكمال الباقي'
          }
        ]
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return getSeedData();
        const parsed = JSON.parse(raw);
        const seed = getSeedData();
        return {
          activeTab: ['daily', 'accounts', 'excavation'].includes(parsed.activeTab) ? parsed.activeTab : 'daily',
          darkMode: Boolean(parsed.darkMode),
          dailyEntries: Array.isArray(parsed.dailyEntries) ? parsed.dailyEntries : seed.dailyEntries,
          advances: Array.isArray(parsed.advances) ? parsed.advances : seed.advances,
          excavationEntries: Array.isArray(parsed.excavationEntries) ? parsed.excavationEntries : seed.excavationEntries,
        };
      } catch (e) {
        return getSeedData();
      }
    }

    let state = loadState();

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('تعذر الحفظ التلقائي في المتصفح', 'error');
      }
    }

    /* =========================================================================
       التنبيهات والنوافذ والسمة والتبويبات
       ========================================================================= */
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const styles = {
        success: 'bg-emerald-600 text-white border-emerald-700',
        error: 'bg-rose-600 text-white border-rose-700',
        warning: 'bg-amber-600 text-white border-amber-700',
        info: 'bg-slate-900 text-white border-slate-700 dark:bg-brand-700 dark:border-brand-600'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto border rounded-xl px-4 py-3 text-xs sm:text-sm font-bold shadow-xl transition ${styles[type] || styles.info}`;
      el.textContent = message;
      container.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(-6px)';
        setTimeout(() => el.remove(), 220);
      }, 3200);
    }

    function askConfirm(title, message) {
      return new Promise((resolve) => {
        const modal = document.getElementById('confirm-modal');
        const titleEl = document.getElementById('confirm-title');
        const msgEl = document.getElementById('confirm-message');
        const okBtn = document.getElementById('confirm-ok-btn');
        const cancelBtn = document.getElementById('confirm-cancel-btn');

        titleEl.textContent = title;
        msgEl.textContent = message;
        modal.classList.remove('hidden');
        modal.classList.add('flex');

        function cleanup(result) {
          modal.classList.add('hidden');
          modal.classList.remove('flex');
          okBtn.removeEventListener('click', onOk);
          cancelBtn.removeEventListener('click', onCancel);
          resolve(result);
        }

        function onOk() { cleanup(true); }
        function onCancel() { cleanup(false); }

        okBtn.addEventListener('click', onOk);
        cancelBtn.addEventListener('click', onCancel);
      });
    }

    function initTheme() {
      const root = document.documentElement;
      const icon = document.getElementById('theme-icon');
      const label = document.getElementById('theme-label');
      if (state.darkMode) {
        root.classList.add('dark');
        if (icon) icon.textContent = '☀️';
        if (label) label.textContent = 'الوضع النهاري';
      } else {
        root.classList.remove('dark');
        if (icon) icon.textContent = '🌙';
        if (label) label.textContent = 'الوضع الليلي';
      }
    }

    function toggleDarkMode() {
      state.darkMode = !state.darkMode;
      saveState();
      initTheme();
    }

    function switchTab(tabName) {
      state.activeTab = ['daily', 'accounts', 'excavation'].includes(tabName) ? tabName : 'daily';
      saveState();

      const tabs = ['daily', 'accounts', 'excavation'];
      const titles = {
        daily: 'تقرير يوميات العمال والخزينة والسلف',
        accounts: 'كشف حسابات العمال المستقلة',
        excavation: 'تقرير أعمال الحفر والكبائن'
      };

      tabs.forEach((t) => {
        const btn = document.getElementById(`tab-btn-${t}`);
        const sec = document.getElementById(`section-${t}`);
        const isActive = t === state.activeTab;
        if (btn) {
          btn.className = isActive
            ? 'tab-btn flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-extrabold text-sm transition shadow-md bg-brand-600 text-white'
            : 'tab-btn flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-sm transition shadow-xs bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-200 hover:bg-slate-200 dark:hover:bg-slate-700';
        }
        if (sec) {
          sec.classList.toggle('hidden', !isActive);
        }
      });

      const printTitle = document.getElementById('print-section-title');
      if (printTitle) printTitle.textContent = titles[state.activeTab];

      renderAll();
    }

    /* =========================================================================
       حسابات يوميات العمال (دوال نقية بدون أي مرجع دائري أو تعديل للبيانات الخام)
       ========================================================================= */
    function computeDailyEntryMetrics(entry) {
      const workersCount = toWorkerCount(entry.workersCount);
      const extCount = toNum(entry.extCount);
      const extPrice = toNum(entry.extPrice);
      const extTotal = extCount * extPrice;

      const intCount = toNum(entry.intCount);
      const intPrice = toNum(entry.intPrice);
      const intTotal = intCount * intPrice;

      const retLength = toNum(entry.retLength);
      const retPrice = toNum(entry.retPrice);
      const retTotal = retLength * retPrice;

      // ما يخص الشغل من الإنتاج والريتريفة (بدون نثريات وبدون سلف)
      const workerShare = extTotal + intTotal + retTotal;

      const dayCount = toNum(entry.dayCount);
      const dayWage = toNum(entry.dayWage);
      const dayTotal = dayCount * dayWage;

      // إجمالي الناتج المستحق من الشغل (بدون نثريات وبدون سلف)
      const grandTotal = workerShare + dayTotal;

      // قسمة الناتج على عدد العمال بدون نثريات أو سلف
      const perWorkerShare = workersCount > 0 ? (grandTotal / workersCount) : grandTotal;

      // الوارد والنثريات معزولان ولا يدخلان في قسمة العمال أو خصم السلف
      const incomingAmount = toNum(entry.incomingAmount);
      const pettyCashAmount = toNum(entry.pettyCashAmount);

      // مبلغ الخصم / السلفة يُخصم من العامل المحدد باسمه فقط
      const deductionAmount = toNum(entry.deductionAmount);
      const deductionTargetWorker = String(entry.deductionTargetWorker || '').trim();

      return {
        workersCount,
        extCount,
        extPrice,
        extTotal,
        intCount,
        intPrice,
        intTotal,
        retLength,
        retPrice,
        retTotal,
        workerShare,
        dayCount,
        dayWage,
        dayTotal,
        grandTotal,
        perWorkerShare,
        incomingAmount,
        pettyCashAmount,
        deductionAmount,
        deductionTargetWorker
      };
    }

    function recalculateDailyForm() {
      const workersCount = toWorkerCount(document.getElementById('daily-workers-count')?.value);
      const extTotal = toNum(document.getElementById('ext-count')?.value) * toNum(document.getElementById('ext-price')?.value);
      const intTotal = toNum(document.getElementById('int-count')?.value) * toNum(document.getElementById('int-price')?.value);
      const retTotal = toNum(document.getElementById('ret-length')?.value) * toNum(document.getElementById('ret-price')?.value);
      const workerShare = extTotal + intTotal + retTotal;
      const dayTotal = toNum(document.getElementById('day-count')?.value) * toNum(document.getElementById('day-wage')?.value);
      const grandTotal = workerShare + dayTotal;
      const perWorker = grandTotal / workersCount;

      document.getElementById('calc-ext-total').textContent = formatNum(extTotal);
      document.getElementById('calc-int-total').textContent = formatNum(intTotal);
      document.getElementById('calc-ret-total').textContent = formatNum(retTotal);
      document.getElementById('calc-day-total').textContent = formatNum(dayTotal);
      document.getElementById('calc-worker-share').textContent = formatNum(workerShare);
      document.getElementById('calc-grand-total').textContent = formatNum(grandTotal);
      document.getElementById('calc-per-worker').textContent = formatNum(perWorker);
    }

    function collectKnownWorkers() {
      const map = new Map();
      const register = (rawName) => {
        const clean = String(rawName || '').trim();
        if (!clean) return;
        const norm = normalizeArabicName(clean);
        if (!map.has(norm)) map.set(norm, clean);
      };

      state.dailyEntries.forEach((e) => {
        register(e.workerName);
        register(e.deductionTargetWorker);
      });
      state.advances.forEach((a) => register(a.workerName));

      return Array.from(map.values()).sort((a, b) => a.localeCompare(b, 'ar'));
    }

    function refreshWorkerSelectors() {
      const workers = collectKnownWorkers();
      const selectEl = document.getElementById('daily-worker-select');
      const advSelectEl = document.getElementById('advance-worker');
      const datalistEl = document.getElementById('workers-datalist');

      if (selectEl) {
        const currentVal = selectEl.value;
        selectEl.innerHTML = '<option value="">-- اختر عاملاً مسجلاً --</option>' +
          workers.map((w) => `<option value="${escapeHTML(w)}">${escapeHTML(w)}</option>`).join('');
        if (workers.includes(currentVal)) selectEl.value = currentVal;
      }

      if (advSelectEl) {
        const currentAdv = advSelectEl.value;
        advSelectEl.innerHTML = '<option value="">-- اختر العامل --</option>' +
          workers.map((w) => `<option value="${escapeHTML(w)}">${escapeHTML(w)}</option>`).join('');
        if (workers.includes(currentAdv)) advSelectEl.value = currentAdv;
      }

      if (datalistEl) {
        datalistEl.innerHTML = workers.map((w) => `<option value="${escapeHTML(w)}"></option>`).join('');
      }
    }

    function onWorkerSelectChange() {
      const sel = document.getElementById('daily-worker-select');
      const inp = document.getElementById('daily-worker-name');
      if (sel && inp && sel.value) {
        inp.value = sel.value;
      }
    }

    function clearDailyInputs() {
      document.getElementById('daily-worker-select').value = '';
      document.getElementById('daily-worker-name').value = '';
      document.getElementById('daily-calc-type').value = 'إنتاج ويومية';
      document.getElementById('daily-workers-count').value = '1';
      document.getElementById('ext-count').value = '0';
      document.getElementById('ext-price').value = '0';
      document.getElementById('int-count').value = '0';
      document.getElementById('int-price').value = '0';
      document.getElementById('ret-length').value = '0';
      document.getElementById('ret-price').value = '0';
      document.getElementById('day-count').value = '0';
      document.getElementById('day-wage').value = '0';
      document.getElementById('incoming-amount').value = '0';
      document.getElementById('petty-cash-amount').value = '0';
      document.getElementById('deduction-amount').value = '0';
      document.getElementById('deduction-target-worker').value = '';
      recalculateDailyForm();
    }

    function resetDailyForm() {
      document.getElementById('daily-edit-id').value = '';
      document.getElementById('daily-date').value = todayISO();
      document.getElementById('daily-form-title').lastElementChild.textContent = 'تسجيل يومية عامل / حركة مالية (إنتاج / يومية / وارد / نثريات / خصم)';
      document.getElementById('daily-submit-btn').lastElementChild.textContent = 'حفظ اليومية والبيانات المالية';
      document.getElementById('cancel-edit-daily-btn').classList.add('hidden');
      clearDailyInputs();
    }

    function handleDailySubmit(event) {
      event.preventDefault();
      const editId = document.getElementById('daily-edit-id').value.trim();
      const date = document.getElementById('daily-date').value || todayISO();
      const workerName = (document.getElementById('daily-worker-name').value || document.getElementById('daily-worker-select').value || '').trim();
      const calcType = document.getElementById('daily-calc-type').value;
      const workersCount = toWorkerCount(document.getElementById('daily-workers-count').value);
      const extCount = toNum(document.getElementById('ext-count').value);
      const extPrice = toNum(document.getElementById('ext-price').value);
      const intCount = toNum(document.getElementById('int-count').value);
      const intPrice = toNum(document.getElementById('int-price').value);
      const retLength = toNum(document.getElementById('ret-length').value);
      const retPrice = toNum(document.getElementById('ret-price').value);
      const dayCount = toNum(document.getElementById('day-count').value);
      const dayWage = toNum(document.getElementById('day-wage').value);
      const incomingAmount = toNum(document.getElementById('incoming-amount').value);
      const pettyCashAmount = toNum(document.getElementById('petty-cash-amount').value);
      const deductionAmount = toNum(document.getElementById('deduction-amount').value);
      const deductionTargetWorker = document.getElementById('deduction-target-worker').value.trim();

      if (deductionAmount > 0 && !deductionTargetWorker) {
        showToast('برجاء كتابة اسم العامل المخصوم عليه عند تسجيل مبلغ خصم أو سلفة', 'warning');
        document.getElementById('deduction-target-worker').focus();
        return;
      }

      if (!workerName && incomingAmount <= 0 && pettyCashAmount <= 0 && deductionAmount <= 0) {
        showToast('برجاء إدخال اسم العامل أو تسجيل حركة مالية', 'warning');
        return;
      }

      const payload = {
        id: editId || uid('d'),
        date,
        workerName,
        calcType,
        workersCount,
        extCount,
        extPrice,
        intCount,
        intPrice,
        retLength,
        retPrice,
        dayCount,
        dayWage,
        incomingAmount,
        pettyCashAmount,
        deductionAmount,
        deductionTargetWorker: deductionAmount > 0 ? deductionTargetWorker : ''
      };

      if (editId) {
        const idx = state.dailyEntries.findIndex((item) => item.id === editId);
        if (idx !== -1) state.dailyEntries[idx] = payload;
        showToast('تم تحديث سجل اليومية بنجاح', 'success');
      } else {
        state.dailyEntries.unshift(payload);
        showToast('تم حفظ سجل اليومية بنجاح', 'success');
      }

      saveState();
      resetDailyForm();
      renderAll();
    }

    function editDailyEntry(id) {
      const entry = state.dailyEntries.find((item) => item.id === id);
      if (!entry) return;

      switchTab('daily');
      document.getElementById('daily-edit-id').value = entry.id;
      document.getElementById('daily-date').value = entry.date || todayISO();
      document.getElementById('daily-worker-name').value = entry.workerName || '';
      document.getElementById('daily-worker-select').value = '';
      document.getElementById('daily-calc-type').value = entry.calcType || 'إنتاج ويومية';
      document.getElementById('daily-workers-count').value = toWorkerCount(entry.workersCount);
      document.getElementById('ext-count').value = toNum(entry.extCount);
      document.getElementById('ext-price').value = toNum(entry.extPrice);
      document.getElementById('int-count').value = toNum(entry.intCount);
      document.getElementById('int-price').value = toNum(entry.intPrice);
      document.getElementById('ret-length').value = toNum(entry.retLength);
      document.getElementById('ret-price').value = toNum(entry.retPrice);
      document.getElementById('day-count').value = toNum(entry.dayCount);
      document.getElementById('day-wage').value = toNum(entry.dayWage);
      document.getElementById('incoming-amount').value = toNum(entry.incomingAmount);
      document.getElementById('petty-cash-amount').value = toNum(entry.pettyCashAmount);
      document.getElementById('deduction-amount').value = toNum(entry.deductionAmount);
      document.getElementById('deduction-target-worker').value = entry.deductionTargetWorker || '';

      document.getElementById('daily-form-title').lastElementChild.textContent = 'تعديل سجل يومية عامل / حركة مالية';
      document.getElementById('daily-submit-btn').lastElementChild.textContent = 'حفظ التعديلات';
      document.getElementById('cancel-edit-daily-btn').classList.remove('hidden');
      recalculateDailyForm();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function deleteDailyEntry(id) {
      const ok = await askConfirm('حذف سجل اليومية', 'هل أنت متأكد من حذف هذا السجل نهائياً؟');
      if (!ok) return;
      state.dailyEntries = state.dailyEntries.filter((item) => item.id !== id);
      saveState();
      showToast('تم حذف السجل بنجاح', 'success');
      renderAll();
    }

    function resetDailyFilters() {
      document.getElementById('filter-daily-worker').value = '';
      document.getElementById('filter-daily-date').value = '';
      renderDailyTable();
    }

    function getFilteredDailyEntries() {
      const wFilter = normalizeArabicName(document.getElementById('filter-daily-worker')?.value || '');
      const dFilter = (document.getElementById('filter-daily-date')?.value || '').trim();

      return state.dailyEntries.filter((entry) => {
        if (dFilter && entry.date !== dFilter) return false;
        if (wFilter) {
          const wName = normalizeArabicName(entry.workerName);
          const dName = normalizeArabicName(entry.deductionTargetWorker);
          if (!wName.includes(wFilter) && !dName.includes(wFilter)) return false;
        }
        return true;
      });
    }

    function renderDailyKPIs() {
      const container = document.getElementById('daily-kpi-cards');
      if (!container) return;

      let totalOutput = 0;
      let totalPerWorker = 0;
      let totalWorkersCount = 0;
      let totalIncoming = 0;
      let totalPetty = 0;
      let totalDeductions = 0;

      state.dailyEntries.forEach((e) => {
        const m = computeDailyEntryMetrics(e);
        totalOutput += m.grandTotal;
        totalPerWorker += m.perWorkerShare;
        totalWorkersCount += e.workerName ? m.workersCount : 0;
        totalIncoming += m.incomingAmount;
        totalPetty += m.pettyCashAmount;
        totalDeductions += m.deductionAmount;
      });

      state.advances.forEach((a) => {
        totalDeductions += toNum(a.amount);
      });

      const cards = [
        { label: 'إجمالي الناتج (بدون نثريات/سلف)', value: formatNum(totalOutput), cls: 'border-brand-200 dark:border-brand-800 text-brand-700 dark:text-brand-300' },
        { label: 'مجموع أنصبة الأفراد (÷ عدد العمال)', value: formatNum(totalPerWorker), cls: 'border-teal-200 dark:border-teal-800 text-teal-700 dark:text-teal-300' },
        { label: 'إجمالي عدد العمال المسجلين', value: String(totalWorkersCount), cls: 'border-slate-200 dark:border-slate-700 text-slate-800 dark:text-slate-100' },
        { label: 'إجمالي الوارد للخزينة', value: formatNum(totalIncoming), cls: 'border-emerald-200 dark:border-emerald-800 text-emerald-700 dark:text-emerald-300' },
        { label: 'إجمالي النثريات (خارج القسمة)', value: formatNum(totalPetty), cls: 'border-amber-200 dark:border-amber-800 text-amber-700 dark:text-amber-300' },
        { label: 'إجمالي السلف والخصومات', value: formatNum(totalDeductions), cls: 'border-rose-200 dark:border-rose-800 text-rose-700 dark:text-rose-300' },
      ];

      container.innerHTML = cards.map((c) => `
        <div class="bg-white dark:bg-slate-900 border ${c.cls} rounded-2xl p-4 shadow-xs">
          <div class="text-[11px] font-bold text-slate-500 dark:text-slate-400">${escapeHTML(c.label)}</div>
          <div class="text-lg sm:text-xl font-extrabold mt-1.5 ${c.cls}">${escapeHTML(c.value)}</div>
        </div>
      `).join('');
    }

    function renderDailyTable() {
      const tbody = document.getElementById('daily-table-body');
      const tfoot = document.getElementById('daily-table-foot');
      if (!tbody || !tfoot) return;

      const rows = getFilteredDailyEntries();
      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="25" class="py-10 text-center text-slate-500 dark:text-slate-400 font-bold">
              لا توجد سجلات يوميات مطابقة للبحث الحالي
            </td>
          </tr>
        `;
        tfoot.innerHTML = '';
        return;
      }

      const totals = {
        workersCount: 0,
        extTotal: 0,
        intTotal: 0,
        retTotal: 0,
        workerShare: 0,
        dayTotal: 0,
        grandTotal: 0,
        perWorkerShare: 0,
        incomingAmount: 0,
        pettyCashAmount: 0,
        deductionAmount: 0
      };

      tbody.innerHTML = rows.map((entry, idx) => {
        const m = computeDailyEntryMetrics(entry);
        totals.workersCount += entry.workerName ? m.workersCount : 0;
        totals.extTotal += m.extTotal;
        totals.intTotal += m.intTotal;
        totals.retTotal += m.retTotal;
        totals.workerShare += m.workerShare;
        totals.dayTotal += m.dayTotal;
        totals.grandTotal += m.grandTotal;
        totals.perWorkerShare += m.perWorkerShare;
        totals.incomingAmount += m.incomingAmount;
        totals.pettyCashAmount += m.pettyCashAmount;
        totals.deductionAmount += m.deductionAmount;

        return `
          <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/50 transition">
            <td class="py-2.5 px-3 font-bold text-slate-500">${idx + 1}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-semibold">${escapeHTML(entry.date)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-extrabold text-slate-900 dark:text-white">${escapeHTML(entry.workerName || '—')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap"><span class="px-2 py-0.5 rounded-full text-xs font-bold bg-slate-100 dark:bg-slate-800">${escapeHTML(entry.calcType || '—')}</span></td>
            <td class="py-2.5 px-3 font-extrabold text-brand-700 dark:text-brand-300 bg-brand-50/40 dark:bg-brand-950/20">${m.workersCount}</td>
            <td class="py-2.5 px-3">${formatNum(m.extCount)}</td>
            <td class="py-2.5 px-3">${formatNum(m.extPrice)}</td>
            <td class="py-2.5 px-3 font-bold bg-blue-50/40 dark:bg-blue-950/25">${formatNum(m.extTotal)}</td>
            <td class="py-2.5 px-3">${formatNum(m.intCount)}</td>
            <td class="py-2.5 px-3">${formatNum(m.intPrice)}</td>
            <td class="py-2.5 px-3 font-bold bg-indigo-50/40 dark:bg-indigo-950/25">${formatNum(m.intTotal)}</td>
            <td class="py-2.5 px-3">${formatNum(m.retLength)}</td>
            <td class="py-2.5 px-3">${formatNum(m.retPrice)}</td>
            <td class="py-2.5 px-3 font-bold bg-teal-50/40 dark:bg-teal-950/25">${formatNum(m.retTotal)}</td>
            <td class="py-2.5 px-3 font-extrabold text-emerald-700 dark:text-emerald-300 bg-emerald-50/50 dark:bg-emerald-950/25">${formatNum(m.workerShare)}</td>
            <td class="py-2.5 px-3">${formatNum(m.dayCount)}</td>
            <td class="py-2.5 px-3">${formatNum(m.dayWage)}</td>
            <td class="py-2.5 px-3 font-bold bg-amber-50/50 dark:bg-amber-950/25">${formatNum(m.dayTotal)}</td>
            <td class="py-2.5 px-3 font-extrabold text-brand-800 dark:text-brand-200 bg-brand-50/60 dark:bg-brand-950/40">${formatNum(m.grandTotal)}</td>
            <td class="py-2.5 px-3 font-extrabold text-teal-800 dark:text-teal-200 bg-teal-50/50 dark:bg-teal-950/30">${formatNum(m.perWorkerShare)}</td>
            <td class="py-2.5 px-3 font-bold text-emerald-700 dark:text-emerald-300 bg-emerald-50/50 dark:bg-emerald-950/25">${formatNum(m.incomingAmount)}</td>
            <td class="py-2.5 px-3 font-bold text-amber-700 dark:text-amber-300 bg-amber-50/50 dark:bg-amber-950/20">${formatNum(m.pettyCashAmount)}</td>
            <td class="py-2.5 px-3 font-bold text-rose-700 dark:text-rose-300 bg-rose-50/50 dark:bg-rose-950/25">${formatNum(m.deductionAmount)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-bold text-rose-800 dark:text-rose-200 bg-rose-50/30 dark:bg-rose-950/15">${escapeHTML(m.deductionTargetWorker || '—')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap no-print">
              <div class="flex items-center gap-1.5">
                <button onclick="editDailyEntry('${escapeHTML(entry.id)}')" type="button" class="px-2.5 py-1 rounded-lg bg-brand-100 hover:bg-brand-200 dark:bg-brand-900 dark:hover:bg-brand-800 text-brand-800 dark:text-brand-200 text-xs font-bold transition">
                  تعديل
                </button>
                <button onclick="deleteDailyEntry('${escapeHTML(entry.id)}')" type="button" class="px-2.5 py-1 rounded-lg bg-rose-100 hover:bg-rose-200 dark:bg-rose-950 dark:hover:bg-rose-900 text-rose-700 dark:text-rose-300 text-xs font-bold transition">
                  حذف
                </button>
              </div>
            </td>
          </tr>
        `;
      }).join('');

      tfoot.innerHTML = `
        <tr>
          <td colspan="4" class="py-3 px-3">الإجمالي</td>
          <td class="py-3 px-3 text-brand-800 dark:text-brand-200">${totals.workersCount}</td>
          <td colspan="2" class="py-3 px-3"></td>
          <td class="py-3 px-3">${formatNum(totals.extTotal)}</td>
          <td colspan="2" class="py-3 px-3"></td>
          <td class="py-3 px-3">${formatNum(totals.intTotal)}</td>
          <td colspan="2" class="py-3 px-3"></td>
          <td class="py-3 px-3">${formatNum(totals.retTotal)}</td>
          <td class="py-3 px-3 text-emerald-800 dark:text-emerald-200">${formatNum(totals.workerShare)}</td>
          <td colspan="2" class="py-3 px-3"></td>
          <td class="py-3 px-3">${formatNum(totals.dayTotal)}</td>
          <td class="py-3 px-3 text-brand-900 dark:text-brand-100">${formatNum(totals.grandTotal)}</td>
          <td class="py-3 px-3 text-teal-900 dark:text-teal-100">${formatNum(totals.perWorkerShare)}</td>
          <td class="py-3 px-3 text-emerald-800 dark:text-emerald-200">${formatNum(totals.incomingAmount)}</td>
          <td class="py-3 px-3 text-amber-800 dark:text-amber-200">${formatNum(totals.pettyCashAmount)}</td>
          <td class="py-3 px-3 text-rose-800 dark:text-rose-200">${formatNum(totals.deductionAmount)}</td>
          <td colspan="2" class="py-3 px-3"></td>
        </tr>
      `;
    }

    /* =========================================================================
       حساب العمال المستقلة (خصم السلف من العامل المحدد بالاسم فقط — بدون ازدواج أو دائرة)
       ========================================================================= */
    function buildWorkerAccountsList() {
      const accountsMap = new Map();

      const ensureAccount = (rawName) => {
        const clean = String(rawName || '').trim();
        if (!clean) return null;
        const norm = normalizeArabicName(clean);
        if (!accountsMap.has(norm)) {
          accountsMap.set(norm, {
            key: norm,
            workerName: clean,
            daysCount: 0,
            extTotal: 0,
            intTotal: 0,
            retTotal: 0,
            workerShare: 0,
            dayTotal: 0,
            totalEarned: 0,
            totalDeducted: 0,
            remainingBalance: 0,
            dailyItems: [],
            deductionItems: []
          });
        }
        return accountsMap.get(norm);
      };

      state.dailyEntries.forEach((entry) => {
        const m = computeDailyEntryMetrics(entry);
        if (entry.workerName && entry.workerName.trim()) {
          const acc = ensureAccount(entry.workerName);
          const ratio = m.grandTotal > 0 ? (m.perWorkerShare / m.grandTotal) : (1 / m.workersCount);
          const allocatedExt = m.workersCount > 1 ? (m.extTotal * ratio) : m.extTotal;
          const allocatedInt = m.workersCount > 1 ? (m.intTotal * ratio) : m.intTotal;
          const allocatedRet = m.workersCount > 1 ? (m.retTotal * ratio) : m.retTotal;
          const allocatedShare = m.workersCount > 1 ? (m.workerShare * ratio) : m.workerShare;
          const allocatedDay = m.workersCount > 1 ? (m.dayTotal * ratio) : m.dayTotal;
          const allocatedEarned = m.perWorkerShare;

          acc.daysCount += m.dayCount > 0 ? m.dayCount : 1;
          acc.extTotal += allocatedExt;
          acc.intTotal += allocatedInt;
          acc.retTotal += allocatedRet;
          acc.workerShare += allocatedShare;
          acc.dayTotal += allocatedDay;
          acc.totalEarned += allocatedEarned;
          acc.dailyItems.push({
            date: entry.date,
            calcType: entry.calcType,
            workersCount: m.workersCount,
            workerShare: allocatedShare,
            dayTotal: allocatedDay,
            earned: allocatedEarned
          });
        }

        if (m.deductionAmount > 0 && m.deductionTargetWorker) {
          const targetAcc = ensureAccount(m.deductionTargetWorker);
          if (targetAcc) {
            targetAcc.totalDeducted += m.deductionAmount;
            targetAcc.deductionItems.push({
              id: entry.id,
              source: 'يوميات',
              date: entry.date,
              amount: m.deductionAmount,
              note: `خصم مسجل في يومية (${entry.workerName || 'حركة مالية'})`
            });
          }
        }
      });

      state.advances.forEach((adv) => {
        const amount = toNum(adv.amount);
        if (amount > 0 && adv.workerName && adv.workerName.trim()) {
          const acc = ensureAccount(adv.workerName);
          if (acc) {
            acc.totalDeducted += amount;
            acc.deductionItems.push({
              id: adv.id,
              source: 'سلفة',
              date: adv.date,
              amount,
              note: adv.note || 'سلفة / دفعة'
            });
          }
        }
      });

      const list = Array.from(accountsMap.values()).map((acc) => ({
        ...acc,
        remainingBalance: acc.totalEarned - acc.totalDeducted
      }));

      list.sort((a, b) => a.workerName.localeCompare(b.workerName, 'ar'));
      return list;
    }

    function handleAdvanceSubmit(event) {
      event.preventDefault();
      const workerName = document.getElementById('advance-worker').value.trim();
      const date = document.getElementById('advance-date').value || todayISO();
      const amount = toNum(document.getElementById('advance-amount').value);
      const note = document.getElementById('advance-note').value.trim();

      if (!workerName) {
        showToast('برجاء اختيار اسم العامل', 'warning');
        return;
      }
      if (amount <= 0) {
        showToast('برجاء إدخال قيمة صحيحة للسلفة أو الدفعة', 'warning');
        return;
      }

      state.advances.unshift({
        id: uid('adv'),
        workerName,
        date,
        amount,
        note
      });

      saveState();
      document.getElementById('advance-amount').value = '';
      document.getElementById('advance-note').value = '';
      showToast(`تم تسجيل السلفة على حساب ${workerName} فقط`, 'success');
      renderAll();
    }

    async function deleteAdvanceRecord(id) {
      const ok = await askConfirm('حذف السلفة', 'هل أنت متأكد من حذف هذه السلفة؟');
      if (!ok) return;
      state.advances = state.advances.filter((a) => a.id !== id);
      saveState();
      showToast('تم حذف السلفة بنجاح', 'success');
      renderAll();
    }

    function renderAccountsKPIs(list) {
      const container = document.getElementById('accounts-kpi-cards');
      if (!container) return;

      const totalEarned = list.reduce((s, a) => s + a.totalEarned, 0);
      const totalDeducted = list.reduce((s, a) => s + a.totalDeducted, 0);
      const totalRemaining = list.reduce((s, a) => s + a.remainingBalance, 0);

      const cards = [
        { label: 'عدد العمال في الكشف', value: String(list.length), cls: 'border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white' },
        { label: 'إجمالي المستحقات للعمال', value: formatNum(totalEarned), cls: 'border-brand-200 dark:border-brand-800 text-brand-700 dark:text-brand-300' },
        { label: 'إجمالي المخصوم / السلف', value: formatNum(totalDeducted), cls: 'border-rose-200 dark:border-rose-800 text-rose-700 dark:text-rose-300' },
        { label: 'الرصيد الصافي المتبقي', value: formatNum(totalRemaining), cls: 'border-emerald-200 dark:border-emerald-800 text-emerald-700 dark:text-emerald-300' },
      ];

      container.innerHTML = cards.map((c) => `
        <div class="bg-white dark:bg-slate-900 border ${c.cls} rounded-2xl p-4 shadow-xs">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400">${escapeHTML(c.label)}</div>
          <div class="text-xl font-extrabold mt-1.5 ${c.cls}">${escapeHTML(c.value)}</div>
        </div>
      `).join('');
    }

    function renderAccountsTable() {
      const allAccounts = buildWorkerAccountsList();
      renderAccountsKPIs(allAccounts);

      const tbody = document.getElementById('accounts-table-body');
      const tfoot = document.getElementById('accounts-table-foot');
      if (!tbody || !tfoot) return;

      const q = normalizeArabicName(document.getElementById('filter-account-worker')?.value || '');
      const filtered = q ? allAccounts.filter((a) => normalizeArabicName(a.workerName).includes(q)) : allAccounts;

      if (!filtered.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="13" class="py-10 text-center text-slate-500 dark:text-slate-400 font-bold">
              لا توجد حسابات عمال مطابقة للبحث الحالي
            </td>
          </tr>
        `;
        tfoot.innerHTML = '';
        return;
      }

      const sum = filtered.reduce((acc, row) => {
        acc.daysCount += row.daysCount;
        acc.extTotal += row.extTotal;
        acc.intTotal += row.intTotal;
        acc.retTotal += row.retTotal;
        acc.workerShare += row.workerShare;
        acc.dayTotal += row.dayTotal;
        acc.totalEarned += row.totalEarned;
        acc.totalDeducted += row.totalDeducted;
        acc.remainingBalance += row.remainingBalance;
        return acc;
      }, {
        daysCount: 0, extTotal: 0, intTotal: 0, retTotal: 0,
        workerShare: 0, dayTotal: 0, totalEarned: 0, totalDeducted: 0, remainingBalance: 0
      });

      tbody.innerHTML = filtered.map((acc, idx) => {
        let statusBadge = '<span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-emerald-100 text-emerald-800 dark:bg-emerald-900/60 dark:text-emerald-200">له رصيد</span>';
        if (acc.remainingBalance < -0.009) {
          statusBadge = '<span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-rose-100 text-rose-800 dark:bg-rose-900/60 dark:text-rose-200">عليه رصيد</span>';
        } else if (Math.abs(acc.remainingBalance) <= 0.009) {
          statusBadge = '<span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold bg-slate-200 text-slate-800 dark:bg-slate-700 dark:text-slate-200">خالص</span>';
        }

        return `
          <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/50 transition">
            <td class="py-2.5 px-3 font-bold text-slate-500">${idx + 1}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-extrabold text-slate-900 dark:text-white">${escapeHTML(acc.workerName)}</td>
            <td class="py-2.5 px-3">${formatNum(acc.daysCount)}</td>
            <td class="py-2.5 px-3">${formatNum(acc.extTotal)}</td>
            <td class="py-2.5 px-3">${formatNum(acc.intTotal)}</td>
            <td class="py-2.5 px-3">${formatNum(acc.retTotal)}</td>
            <td class="py-2.5 px-3 font-bold text-emerald-700 dark:text-emerald-300 bg-emerald-50/40 dark:bg-emerald-950/20">${formatNum(acc.workerShare)}</td>
            <td class="py-2.5 px-3">${formatNum(acc.dayTotal)}</td>
            <td class="py-2.5 px-3 font-extrabold text-brand-800 dark:text-brand-200 bg-brand-50/50 dark:bg-brand-950/30">${formatNum(acc.totalEarned)}</td>
            <td class="py-2.5 px-3 font-extrabold text-rose-700 dark:text-rose-300">${formatNum(acc.totalDeducted)}</td>
            <td class="py-2.5 px-3 font-extrabold ${acc.remainingBalance < 0 ? 'text-rose-700 dark:text-rose-300' : 'text-amber-900 dark:text-amber-200'} bg-amber-50/60 dark:bg-amber-950/25">${formatNum(acc.remainingBalance)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${statusBadge}</td>
            <td class="py-2.5 px-3 whitespace-nowrap no-print">
              <button onclick="openWorkerStatement('${escapeHTML(acc.key)}')" type="button" class="px-3 py-1 rounded-lg bg-brand-600 hover:bg-brand-700 text-white text-xs font-bold transition">
                كشف حساب
              </button>
            </td>
          </tr>
        `;
      }).join('');

      tfoot.innerHTML = `
        <tr>
          <td colspan="2" class="py-3 px-3">الإجمالي</td>
          <td class="py-3 px-3">${formatNum(sum.daysCount)}</td>
          <td class="py-3 px-3">${formatNum(sum.extTotal)}</td>
          <td class="py-3 px-3">${formatNum(sum.intTotal)}</td>
          <td class="py-3 px-3">${formatNum(sum.retTotal)}</td>
          <td class="py-3 px-3 text-emerald-800 dark:text-emerald-200">${formatNum(sum.workerShare)}</td>
          <td class="py-3 px-3">${formatNum(sum.dayTotal)}</td>
          <td class="py-3 px-3 text-brand-900 dark:text-brand-100">${formatNum(sum.totalEarned)}</td>
          <td class="py-3 px-3 text-rose-800 dark:text-rose-200">${formatNum(sum.totalDeducted)}</td>
          <td class="py-3 px-3 text-amber-900 dark:text-amber-100">${formatNum(sum.remainingBalance)}</td>
          <td colspan="2" class="py-3 px-3"></td>
        </tr>
      `;
    }

    function openWorkerStatement(workerKey) {
      const list = buildWorkerAccountsList();
      const acc = list.find((item) => item.key === workerKey);
      if (!acc) return;

      document.getElementById('statement-worker-title').textContent = acc.workerName;
      const body = document.getElementById('statement-body');

      const dailyRowsHTML = acc.dailyItems.length
        ? acc.dailyItems.map((it) => `
            <tr class="border-b border-slate-100 dark:border-slate-800">
              <td class="py-2 px-3">${escapeHTML(it.date)}</td>
              <td class="py-2 px-3">${escapeHTML(it.calcType)}</td>
              <td class="py-2 px-3">${it.workersCount}</td>
              <td class="py-2 px-3 font-bold">${formatNum(it.workerShare)}</td>
              <td class="py-2 px-3 font-bold">${formatNum(it.dayTotal)}</td>
              <td class="py-2 px-3 font-extrabold text-brand-700 dark:text-brand-300">${formatNum(it.earned)}</td>
            </tr>
          `).join('')
        : '<tr><td colspan="6" class="py-4 text-center text-slate-500">لا توجد يوميات مسجلة باسم هذا العامل</td></tr>';

      const dedRowsHTML = acc.deductionItems.length
        ? acc.deductionItems.map((d) => `
            <tr class="border-b border-slate-100 dark:border-slate-800">
              <td class="py-2 px-3">${escapeHTML(d.date)}</td>
              <td class="py-2 px-3">${escapeHTML(d.source)}</td>
              <td class="py-2 px-3 font-extrabold text-rose-700 dark:text-rose-300">${formatNum(d.amount)}</td>
              <td class="py-2 px-3">${escapeHTML(d.note || '—')}</td>
              <td class="py-2 px-3 no-print">
                ${d.source === 'سلفة' ? `<button onclick="deleteAdvanceRecord('${escapeHTML(d.id)}')" type="button" class="px-2 py-0.5 rounded bg-rose-100 text-rose-700 text-xs font-bold">حذف</button>` : '—'}
              </td>
            </tr>
          `).join('')
        : '<tr><td colspan="5" class="py-4 text-center text-slate-500">لا توجد سلف أو خصومات مسجلة على هذا العامل</td></tr>';

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="p-4 rounded-xl bg-brand-50 dark:bg-brand-950/40 border border-brand-200 dark:border-brand-800">
            <div class="text-xs font-bold text-brand-700 dark:text-brand-300">إجمالي المستحق</div>
            <div class="text-xl font-extrabold text-brand-900 dark:text-white mt-1">${formatNum(acc.totalEarned)}</div>
          </div>
          <div class="p-4 rounded-xl bg-rose-50 dark:bg-rose-950/40 border border-rose-200 dark:border-rose-800">
            <div class="text-xs font-bold text-rose-700 dark:text-rose-300">إجمالي المخصوم / السلف</div>
            <div class="text-xl font-extrabold text-rose-900 dark:text-white mt-1">${formatNum(acc.totalDeducted)}</div>
          </div>
          <div class="p-4 rounded-xl bg-amber-50 dark:bg-amber-950/40 border border-amber-200 dark:border-amber-800">
            <div class="text-xs font-bold text-amber-800 dark:text-amber-300">الرصيد الصافي المتبقي</div>
            <div class="text-xl font-extrabold text-slate-900 dark:text-white mt-1">${formatNum(acc.remainingBalance)}</div>
          </div>
        </div>

        <div>
          <h4 class="text-sm font-extrabold text-slate-900 dark:text-white mb-2">مستحقات اليوميات والإنتاج</h4>
          <div class="overflow-x-auto border border-slate-200 dark:border-slate-800 rounded-xl">
            <table class="w-full text-right text-xs sm:text-sm">
              <thead class="bg-slate-100 dark:bg-slate-800">
                <tr>
                  <th class="py-2 px-3">التاريخ</th>
                  <th class="py-2 px-3">النوع</th>
                  <th class="py-2 px-3">عدد العمال</th>
                  <th class="py-2 px-3">نصيب الإنتاج</th>
                  <th class="py-2 px-3">نصيب اليومية</th>
                  <th class="py-2 px-3">المستحق</th>
                </tr>
              </thead>
              <tbody>${dailyRowsHTML}</tbody>
            </table>
          </div>
        </div>

        <div>
          <h4 class="text-sm font-extrabold text-slate-900 dark:text-white mb-2">السلف والخصومات المطبقة على العامل</h4>
          <div class="overflow-x-auto border border-slate-200 dark:border-slate-800 rounded-xl">
            <table class="w-full text-right text-xs sm:text-sm">
              <thead class="bg-slate-100 dark:bg-slate-800">
                <tr>
                  <th class="py-2 px-3">التاريخ</th>
                  <th class="py-2 px-3">المصدر</th>
                  <th class="py-2 px-3">القيمة</th>
                  <th class="py-2 px-3">البيان</th>
                  <th class="py-2 px-3 no-print">إجراء</th>
                </tr>
              </thead>
              <tbody>${dedRowsHTML}</tbody>
            </table>
          </div>
        </div>
      `;

      const modal = document.getElementById('statement-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeStatementModal() {
      const modal = document.getElementById('statement-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =========================================================================
       أعمال الحفر
       ========================================================================= */
    function computeExcMetrics(item) {
      const manualLen = toNum(item.manualLen);
      const diggerLen = toNum(item.diggerLen);
      const trencherLen = toNum(item.trencherLen);
      const totalLen = toNum(item.totalLen);
      const doneLen = toNum(item.doneLen);
      const remLen = totalLen - doneLen;
      return { manualLen, diggerLen, trencherLen, totalLen, doneLen, remLen };
    }

    function recalculateExcavationForm() {
      const totalLen = toNum(document.getElementById('exc-total-len')?.value);
      const doneLen = toNum(document.getElementById('exc-done-len')?.value);
      const rem = totalLen - doneLen;
      const el = document.getElementById('calc-exc-rem');
      if (el) el.textContent = `${formatNum(rem)} م`;
    }

    function resetExcavationForm() {
      document.getElementById('exc-edit-id').value = '';
      document.getElementById('exc-cabinet').value = '';
      document.getElementById('exc-date').value = todayISO();
      document.getElementById('exc-street').value = '';
      document.getElementById('exc-type').value = 'مختلط';
      document.getElementById('exc-manual').value = '0';
      document.getElementById('exc-digger').value = '0';
      document.getElementById('exc-trencher').value = '0';
      document.getElementById('exc-total-len').value = '0';
      document.getElementById('exc-done-len').value = '0';
      document.getElementById('exc-bundle').value = '';
      document.getElementById('exc-base').value = 'تم التنزيل';
      document.getElementById('exc-body').value = 'تم التركيب';
      document.getElementById('exc-notes').value = '';
      document.getElementById('excavation-form-title').lastElementChild.textContent = 'تسجيل بيان أعمال حفر جديد';
      document.getElementById('exc-submit-btn').lastElementChild.textContent = 'حفظ سجل الحفر';
      document.getElementById('cancel-edit-exc-btn').classList.add('hidden');
      recalculateExcavationForm();
    }

    function handleExcavationSubmit(event) {
      event.preventDefault();
      const editId = document.getElementById('exc-edit-id').value.trim();
      const cabinetNumber = document.getElementById('exc-cabinet').value.trim();
      const date = document.getElementById('exc-date').value || todayISO();
      const streetName = document.getElementById('exc-street').value.trim();
      const excType = document.getElementById('exc-type').value;
      const manualLen = toNum(document.getElementById('exc-manual').value);
      const diggerLen = toNum(document.getElementById('exc-digger').value);
      const trencherLen = toNum(document.getElementById('exc-trencher').value);
      const totalLen = toNum(document.getElementById('exc-total-len').value);
      const doneLen = toNum(document.getElementById('exc-done-len').value);
      const bundleType = document.getElementById('exc-bundle').value.trim();
      const baseStatus = document.getElementById('exc-base').value;
      const bodyStatus = document.getElementById('exc-body').value;
      const notes = document.getElementById('exc-notes').value.trim();

      if (!cabinetNumber || !streetName) {
        showToast('برجاء إدخال رقم الكابينة واسم الشارع', 'warning');
        return;
      }

      const payload = {
        id: editId || uid('exc'),
        cabinetNumber,
        date,
        streetName,
        excType,
        manualLen,
        diggerLen,
        trencherLen,
        totalLen,
        doneLen,
        bundleType,
        baseStatus,
        bodyStatus,
        notes
      };

      if (editId) {
        const idx = state.excavationEntries.findIndex((i) => i.id === editId);
        if (idx !== -1) state.excavationEntries[idx] = payload;
        showToast('تم تحديث سجل الحفر بنجاح', 'success');
      } else {
        state.excavationEntries.unshift(payload);
        showToast('تم حفظ سجل الحفر بنجاح', 'success');
      }

      saveState();
      resetExcavationForm();
      renderAll();
    }

    function editExcavationEntry(id) {
      const item = state.excavationEntries.find((i) => i.id === id);
      if (!item) return;

      switchTab('excavation');
      document.getElementById('exc-edit-id').value = item.id;
      document.getElementById('exc-cabinet').value = item.cabinetNumber || '';
      document.getElementById('exc-date').value = item.date || todayISO();
      document.getElementById('exc-street').value = item.streetName || '';
      document.getElementById('exc-type').value = item.excType || 'مختلط';
      document.getElementById('exc-manual').value = toNum(item.manualLen);
      document.getElementById('exc-digger').value = toNum(item.diggerLen);
      document.getElementById('exc-trencher').value = toNum(item.trencherLen);
      document.getElementById('exc-total-len').value = toNum(item.totalLen);
      document.getElementById('exc-done-len').value = toNum(item.doneLen);
      document.getElementById('exc-bundle').value = item.bundleType || '';
      document.getElementById('exc-base').value = item.baseStatus || 'لم يتم';
      document.getElementById('exc-body').value = item.bodyStatus || 'لم يتم';
      document.getElementById('exc-notes').value = item.notes || '';
      document.getElementById('excavation-form-title').lastElementChild.textContent = 'تعديل سجل أعمال حفر';
      document.getElementById('exc-submit-btn').lastElementChild.textContent = 'حفظ التعديلات';
      document.getElementById('cancel-edit-exc-btn').classList.remove('hidden');
      recalculateExcavationForm();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function deleteExcavationEntry(id) {
      const ok = await askConfirm('حذف سجل الحفر', 'هل أنت متأكد من حذف سجل الحفر هذا؟');
      if (!ok) return;
      state.excavationEntries = state.excavationEntries.filter((i) => i.id !== id);
      saveState();
      showToast('تم حذف سجل الحفر بنجاح', 'success');
      renderAll();
    }

    function getFilteredExcavationEntries() {
      const q = normalizeArabicName(document.getElementById('filter-exc-search')?.value || '');
      const d = (document.getElementById('filter-exc-date')?.value || '').trim();

      return state.excavationEntries.filter((item) => {
        if (d && item.date !== d) return false;
        if (q) {
          const hay = normalizeArabicName(`${item.cabinetNumber} ${item.streetName} ${item.bundleType} ${item.notes}`);
          if (!hay.includes(q)) return false;
        }
        return true;
      });
    }

    function renderExcavationKPIs() {
      const container = document.getElementById('excavation-kpi-cards');
      if (!container) return;

      const sum = state.excavationEntries.reduce((acc, item) => {
        const m = computeExcMetrics(item);
        acc.totalLen += m.totalLen;
        acc.doneLen += m.doneLen;
        acc.remLen += m.remLen;
        return acc;
      }, { totalLen: 0, doneLen: 0, remLen: 0 });

      const cards = [
        { label: 'عدد الكبائن / السجلات', value: String(state.excavationEntries.length), cls: 'border-slate-200 dark:border-slate-700 text-slate-900 dark:text-white' },
        { label: 'إجمالي طول الحفر (متر)', value: `${formatNum(sum.totalLen)} م`, cls: 'border-blue-200 dark:border-blue-800 text-blue-700 dark:text-blue-300' },
        { label: 'إجمالي ما تم حفره (متر)', value: `${formatNum(sum.doneLen)} م`, cls: 'border-emerald-200 dark:border-emerald-800 text-emerald-700 dark:text-emerald-300' },
        { label: 'إجمالي المتبقي (متر)', value: `${formatNum(sum.remLen)} م`, cls: 'border-amber-200 dark:border-amber-800 text-amber-800 dark:text-amber-300' },
      ];

      container.innerHTML = cards.map((c) => `
        <div class="bg-white dark:bg-slate-900 border ${c.cls} rounded-2xl p-4 shadow-xs">
          <div class="text-xs font-bold text-slate-500 dark:text-slate-400">${escapeHTML(c.label)}</div>
          <div class="text-xl font-extrabold mt-1.5 ${c.cls}">${escapeHTML(c.value)}</div>
        </div>
      `).join('');
    }

    function renderExcavationTable() {
      const tbody = document.getElementById('excavation-table-body');
      const tfoot = document.getElementById('excavation-table-foot');
      if (!tbody || !tfoot) return;

      const rows = getFilteredExcavationEntries();
      if (!rows.length) {
        tbody.innerHTML = `
          <tr>
            <td colspan="16" class="py-10 text-center text-slate-500 dark:text-slate-400 font-bold">
              لا توجد سجلات حفر مطابقة للبحث الحالي
            </td>
          </tr>
        `;
        tfoot.innerHTML = '';
        return;
      }

      const totals = rows.reduce((acc, item) => {
        const m = computeExcMetrics(item);
        acc.manualLen += m.manualLen;
        acc.diggerLen += m.diggerLen;
        acc.trencherLen += m.trencherLen;
        acc.totalLen += m.totalLen;
        acc.doneLen += m.doneLen;
        acc.remLen += m.remLen;
        return acc;
      }, { manualLen: 0, diggerLen: 0, trencherLen: 0, totalLen: 0, doneLen: 0, remLen: 0 });

      tbody.innerHTML = rows.map((item, idx) => {
        const m = computeExcMetrics(item);
        return `
          <tr class="hover:bg-slate-50 dark:hover:bg-slate-800/50 transition">
            <td class="py-2.5 px-3 font-bold text-slate-500">${idx + 1}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-extrabold text-slate-900 dark:text-white">${escapeHTML(item.cabinetNumber)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap font-semibold">${escapeHTML(item.date)}</td>
            <td class="py-2.5 px-3 font-semibold">${escapeHTML(item.streetName)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${escapeHTML(item.excType || '—')}</td>
            <td class="py-2.5 px-3">${formatNum(m.manualLen)}</td>
            <td class="py-2.5 px-3">${formatNum(m.diggerLen)}</td>
            <td class="py-2.5 px-3">${formatNum(m.trencherLen)}</td>
            <td class="py-2.5 px-3 font-bold bg-blue-50/40 dark:bg-blue-950/25">${formatNum(m.totalLen)}</td>
            <td class="py-2.5 px-3 font-bold text-emerald-700 dark:text-emerald-300 bg-emerald-50/40 dark:bg-emerald-950/25">${formatNum(m.doneLen)}</td>
            <td class="py-2.5 px-3 font-extrabold text-amber-800 dark:text-amber-200 bg-amber-50/50 dark:bg-amber-950/25">${formatNum(m.remLen)}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${escapeHTML(item.bundleType || '—')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${escapeHTML(item.baseStatus || '—')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap">${escapeHTML(item.bodyStatus || '—')}</td>
            <td class="py-2.5 px-3 max-w-xs truncate" title="${escapeHTML(item.notes || '')}">${escapeHTML(item.notes || '—')}</td>
            <td class="py-2.5 px-3 whitespace-nowrap no-print">
              <div class="flex items-center gap-1.5">
                <button onclick="editExcavationEntry('${escapeHTML(item.id)}')" type="button" class="px-2.5 py-1 rounded-lg bg-brand-100 hover:bg-brand-200 dark:bg-brand-900 dark:hover:bg-brand-800 text-brand-800 dark:text-brand-200 text-xs font-bold transition">
                  تعديل
                </button>
                <button onclick="deleteExcavationEntry('${escapeHTML(item.id)}')" type="button" class="px-2.5 py-1 rounded-lg bg-rose-100 hover:bg-rose-200 dark:bg-rose-950 dark:hover:bg-rose-900 text-rose-700 dark:text-rose-300 text-xs font-bold transition">
                  حذف
                </button>
              </div>
            </td>
          </tr>
        `;
      }).join('');

      tfoot.innerHTML = `
        <tr>
          <td colspan="5" class="py-3 px-3">الإجمالي</td>
          <td class="py-3 px-3">${formatNum(totals.manualLen)}</td>
          <td class="py-3 px-3">${formatNum(totals.diggerLen)}</td>
          <td class="py-3 px-3">${formatNum(totals.trencherLen)}</td>
          <td class="py-3 px-3 text-blue-800 dark:text-blue-200">${formatNum(totals.totalLen)}</td>
          <td class="py-3 px-3 text-emerald-800 dark:text-emerald-200">${formatNum(totals.doneLen)}</td>
          <td class="py-3 px-3 text-amber-900 dark:text-amber-100">${formatNum(totals.remLen)}</td>
          <td colspan="5" class="py-3 px-3"></td>
        </tr>
      `;
    }

    /* =========================================================================
       النسخ الاحتياطي JSON وتصدير CSV
       ========================================================================= */
    function exportJSONBackup() {
      const payload = {
        company: 'شركة ديلر مصر للمقاولات والانشات والتوريد',
        author: 'تصميم وتنفيذ: ايمن عبدالهادى محمد — شركة ديلر مصر للمقاولات والانشات والتوريد',
        exportedAt: new Date().toISOString(),
        data: state
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `dealer-egypt-backup-${todayISO()}.json`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
      showToast('تم تصدير النسخة الاحتياطية JSON بنجاح', 'success');
    }

    async function importJSONBackup(event) {
      const file = event.target.files?.[0];
      event.target.value = '';
      if (!file) return;

      try {
        const text = await file.text();
        const parsed = JSON.parse(text);
        const src = parsed.data || parsed;
        if (!Array.isArray(src.dailyEntries) || !Array.isArray(src.excavationEntries)) {
          throw new Error('صيغة الملف غير متوافقة');
        }

        const ok = await askConfirm('استيراد نسخة احتياطية', 'سيتم استبدال البيانات الحالية بالبيانات الموجودة في ملف JSON. هل تريد المتابعة؟');
        if (!ok) return;

        state = {
          activeTab: ['daily', 'accounts', 'excavation'].includes(src.activeTab) ? src.activeTab : 'daily',
          darkMode: Boolean(src.darkMode),
          dailyEntries: src.dailyEntries,
          advances: Array.isArray(src.advances) ? src.advances : [],
          excavationEntries: src.excavationEntries
        };
        saveState();
        initTheme();
        switchTab(state.activeTab);
        showToast('تم استيراد البيانات بنجاح', 'success');
      } catch (err) {
        showToast('تعذر قراءة ملف النسخة الاحتياطية JSON', 'error');
      }
    }

    function downloadCSV(filename, headers, rows) {
      const bom = '\uFEFF';
      const csvLines = [
        headers.map((h) => `"${String(h).replace(/"/g, '""')}"`).join(','),
        ...rows.map((r) => r.map((cell) => `"${String(cell ?? '').replace(/"/g, '""')}"`).join(','))
      ];
      const blob = new Blob([bom + csvLines.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
    }

    function exportActiveTabCSV() {
      if (state.activeTab === 'accounts') {
        const list = buildWorkerAccountsList();
        downloadCSV(
          `dealer-egypt-accounts-${todayISO()}.csv`,
          ['اسم العامل', 'عدد الأياميات', 'إجمالي الخارجي', 'إجمالي الداخلي', 'إجمالي الريتريفة', 'ما يخص العامل', 'إجمالي اليوميات', 'الإجمالي المستحق', 'المخصوم باسم العامل', 'الرصيد الصافي المتبقي'],
          list.map((a) => [a.workerName, a.daysCount, a.extTotal, a.intTotal, a.retTotal, a.workerShare, a.dayTotal, a.totalEarned, a.totalDeducted, a.remainingBalance])
        );
        showToast('تم تصدير كشف حساب العمال CSV', 'success');
        return;
      }

      if (state.activeTab === 'excavation') {
        downloadCSV(
          `dealer-egypt-excavation-${todayISO()}.csv`,
          ['رقم الكابينة', 'التاريخ', 'اسم الشارع', 'نوع الحفر', 'يدوي', 'حفار', 'ترنشر', 'طول الحفر', 'تم حفر', 'المتبقي', 'نوع البندل', 'تنزيل قعدة', 'تركيب بودي', 'ملاحظات'],
          state.excavationEntries.map((item) => {
            const m = computeExcMetrics(item);
            return [item.cabinetNumber, item.date, item.streetName, item.excType, m.manualLen, m.diggerLen, m.trencherLen, m.totalLen, m.doneLen, m.remLen, item.bundleType, item.baseStatus, item.bodyStatus, item.notes];
          })
        );
        showToast('تم تصدير سجل أعمال الحفر CSV', 'success');
        return;
      }

      downloadCSV(
        `dealer-egypt-daily-${todayISO()}.csv`,
        ['التاريخ', 'اسم العامل', 'النوع', 'عدد العمال', 'ناتج الخارجي', 'ناتج الداخلي', 'ناتج الريتريفة', 'ما يخص العامل', 'إجمالي اليومية', 'الإجمالي', 'نصيب الفرد', 'وارد عملاء/شركات', 'نثريات', 'مبلغ الخصم/السلفة', 'العامل المخصوم عليه'],
        state.dailyEntries.map((entry) => {
          const m = computeDailyEntryMetrics(entry);
          return [entry.date, entry.workerName, entry.calcType, m.workersCount, m.extTotal, m.intTotal, m.retTotal, m.workerShare, m.dayTotal, m.grandTotal, m.perWorkerShare, m.incomingAmount, m.pettyCashAmount, m.deductionAmount, m.deductionTargetWorker];
        })
      );
      showToast('تم تصدير يوميات العمال CSV', 'success');
    }

    /* =========================================================================
       التهيئة والرسم الكامل (محمي ضد إعادة الدخول الدائرية)
       ========================================================================= */
    function renderAll() {
      if (isRenderingAll) return;
      isRenderingAll = true;
      try {
        refreshWorkerSelectors();
        renderDailyKPIs();
        renderDailyTable();
        renderAccountsTable();
        renderExcavationKPIs();
        renderExcavationTable();
      } finally {
        isRenderingAll = false;
      }
    }

    document.addEventListener('DOMContentLoaded', () => {
      initTheme();
      document.getElementById('daily-date').value = todayISO();
      document.getElementById('advance-date').value = todayISO();
      document.getElementById('exc-date').value = todayISO();
      document.getElementById('print-date').textContent = todayISO();

      recalculateDailyForm();
      recalculateExcavationForm();
      switchTab(state.activeTab);
    });
  </script>
</body>
</html>
