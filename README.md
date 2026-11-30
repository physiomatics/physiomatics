## Hi there 👋

<!--
**physiomatics/physiomatics** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
--><!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Physio Matics — Physical Therapy Exam Hub</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Cinzel:wght@700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', 'Cairo', sans-serif;
      transition: background-color 0.4s ease, color 0.4s ease;
    }
    .ar { font-family: 'Cairo', sans-serif; direction: rtl; }

    .platform-guide-font {
      font-family: 'Cairo', sans-serif;
      direction: rtl;
      letter-spacing: -0.01em;
    }

    /* Luxury Royal Brand Typography & Gradient */
    .luxury-brand-title {
      font-family: 'Cinzel', 'Cairo', serif;
      letter-spacing: 0.04em;
      background: linear-gradient(135deg, #047857 0%, #0d9488 45%, #b45309 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 1px 1px rgba(0, 0, 0, 0.08));
    }
    .luxury-brand-title-dark {
      font-family: 'Cinzel', 'Cairo', serif;
      letter-spacing: 0.04em;
      background: linear-gradient(135deg, #fde68a 0%, #f59e0b 48%, #34d399 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 2px 10px rgba(245, 158, 11, 0.22));
    }

    /* =====================================================================
       1. DEDICATED MOBILE APP UI (Ultra-Tailored Native Phone Experience)
       ===================================================================== */
    body.mobile-layout-mode {
      padding-bottom: calc(88px + env(safe-area-inset-bottom, 0px));
      overflow-x: hidden;
    }
    body.mobile-layout-mode #topNavbar {
      padding-top: env(safe-area-inset-top, 0px);
    }
    body.mobile-layout-mode #topNavbar .nav-inner {
      padding: 0.55rem 0.75rem !important;
      gap: 0.4rem !important;
      flex-wrap: nowrap !important;
    }
    body.mobile-layout-mode #brandLogoBadge {
      width: 2.1rem !important;
      height: 2.1rem !important;
      font-size: 0.8rem !important;
      border-radius: 0.65rem !important;
    }
    body.mobile-layout-mode #brandSiteTitle {
      font-size: 0.88rem !important;
      max-width: 118px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    body.mobile-layout-mode .brand-subtitle-text,
    body.mobile-layout-mode #navAboutBtn,
    body.mobile-layout-mode #homeNavBtn {
      display: none !important;
    }
    body.mobile-layout-mode #mainContainer {
      width: 100% !important;
      max-width: 460px !important;
      margin-left: auto !important;
      margin-right: auto !important;
      padding: 0.85rem 0.85rem 1.75rem 0.85rem !important;
      min-height: calc(100vh - 60px);
    }
    @media (min-width: 520px) {
      body.mobile-layout-mode #mainContainer {
        margin-top: 0.75rem !important;
        margin-bottom: 0.75rem !important;
        border-radius: 2rem !important;
        border: 1.5px solid rgba(148, 163, 184, 0.35);
        box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.35);
      }
    }
    body.mobile-layout-mode .device-grid {
      grid-template-columns: repeat(1, minmax(0, 1fr)) !important;
      gap: 0.85rem !important;
    }
    body.mobile-layout-mode .subject-card {
      padding: 1.1rem !important;
      border-radius: 1.35rem !important;
    }
    body.mobile-layout-mode section.rounded-3xl,
    body.mobile-layout-mode div.rounded-3xl {
      border-radius: 1.45rem !important;
      padding: 1.05rem !important;
    }
    body.mobile-layout-mode .flashcard-face {
      min-height: 310px !important;
      padding: 1.15rem !important;
      border-radius: 1.45rem !important;
    }
    body.mobile-layout-mode #customExamFrameWrapper {
      height: calc(100vh - 185px) !important;
      min-height: 460px !important;
      border-radius: 1.25rem !important;
    }
    body.mobile-layout-mode #mobileBottomDock {
      display: flex !important;
      padding-bottom: calc(0.5rem + env(safe-area-inset-bottom, 0px));
    }

    /* =====================================================================
       2. DEDICATED LAPTOP / TABLET / IPAD WORKSTATION UI
       ===================================================================== */
    body.desktop-layout-mode #mainContainer {
      max-width: 1260px;
      margin-left: auto;
      margin-right: auto;
      padding: 1.75rem 2rem;
    }
    body.desktop-layout-mode #mobileBottomDock {
      display: none !important;
    }

    /* =====================================================================
       FOCUS MODE (Distraction-Free Exam Workspace via Explicit Toggle)
       ===================================================================== */
    body.focus-mode-active #topNavbar,
    body.focus-mode-active #mobileBottomDock {
      display: none !important;
    }
    body.focus-mode-active.mobile-layout-mode {
      padding-bottom: 16px !important;
    }
    body.focus-mode-active #mainContainer {
      max-width: 1380px !important;
      padding-top: 0.85rem !important;
    }
    body.focus-mode-active.mobile-layout-mode #mainContainer {
      max-width: 480px !important;
      margin-top: 0 !important;
      border: none !important;
      border-radius: 0 !important;
      box-shadow: none !important;
    }
    body.focus-mode-active.mobile-layout-mode #customExamFrameWrapper {
      height: calc(100vh - 96px) !important;
    }
    body.mobile-layout-mode #mainContainer {
      max-width: 430px !important;
      margin-left: auto !important;
      margin-right: auto !important;
      padding: 0.85rem 0.85rem 1.75rem 0.85rem !important;
      border-left: 1px solid rgba(148, 163, 184, 0.25);
      border-right: 1px solid rgba(148, 163, 184, 0.25);
      min-height: calc(100vh - 60px);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
    }
    body.mobile-layout-mode .device-grid {
      grid-template-columns: repeat(1, minmax(0, 1fr)) !important;
      gap: 0.85rem !important;
    }
    body.mobile-layout-mode .subject-card {
      padding: 1rem !important;
      border-radius: 1.25rem !important;
    }
    body.mobile-layout-mode #mobileBottomDock {
      display: flex !important;
    }

    /* =====================================================================
       2. DEDICATED LAPTOP / TABLET / IPAD WORKSTATION UI
       ===================================================================== */
    body.desktop-layout-mode #mainContainer {
      max-width: 1240px;
      margin-left: auto;
      margin-right: auto;
      padding: 1.75rem 2rem;
    }
    body.desktop-layout-mode #mobileBottomDock {
      display: none !important;
    }

    /* =====================================================================
       FOCUS MODE (Distraction-Free Exam Workspace via Explicit Toggle)
       ===================================================================== */
    body.focus-mode-active #topNavbar,
    body.focus-mode-active #mobileBottomDock {
      display: none !important;
    }
    body.focus-mode-active.mobile-layout-mode {
      padding-bottom: 24px !important;
    }
    body.focus-mode-active #mainContainer {
      max-width: 1360px !important;
      padding-top: 1rem !important;
    }
    body.focus-mode-active.mobile-layout-mode #mainContainer {
      max-width: 460px !important;
      border-left: none !important;
      border-right: none !important;
      box-shadow: none !important;
    }

    /* =====================================================================
    /* 3D Flip Card Studio + Smooth Horizontal Photo-Gallery Swipe */
    .flashcard-perspective {
      perspective: 1800px;
      -webkit-perspective: 1800px;
      touch-action: pan-y;
      overflow-x: clip;
    }
    .flashcard-swipe-stage {
      position: relative;
      width: 100%;
      touch-action: pan-y;
      will-change: transform, opacity;
    }
    @keyframes slideInFromRight {
      0% { opacity: 0.35; transform: translateX(48px) scale(0.97); }
      100% { opacity: 1; transform: translateX(0) scale(1); }
    }
    @keyframes slideInFromLeft {
      0% { opacity: 0.35; transform: translateX(-48px) scale(0.97); }
      100% { opacity: 1; transform: translateX(0) scale(1); }
    }
    .card-enter-next {
      animation: slideInFromRight 0.32s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .card-enter-prev {
      animation: slideInFromLeft 0.32s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .flashcard-inner {
      display: grid;
      grid-template-columns: 1fr;
      width: 100%;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
      transform-style: preserve-3d;
      -webkit-transform-style: preserve-3d;
      cursor: pointer;
      touch-action: pan-y;
      user-select: none;
    }
    .flashcard-inner.is-flipped {
      transform: rotateY(180deg);
      -webkit-transform: rotateY(180deg);
    }
    .flashcard-face {
      grid-area: 1 / 1;
      width: 100%;
      min-height: 360px;
      -webkit-backface-visibility: hidden;
      backface-visibility: hidden;
      border-radius: 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 22px 45px -12px rgba(0, 0, 0, 0.72), 0 0 26px rgba(6, 182, 212, 0.16);
      touch-action: pan-y;
    }
    .flashcard-front {
      transform: rotateY(0deg);
      -webkit-transform: rotateY(0deg);
      z-index: 2;
    }
    .flashcard-back {
      transform: rotateY(180deg);
      -webkit-transform: rotateY(180deg);
      z-index: 1;
    }
    .flashcard-inner.is-flipped .flashcard-front {
      pointer-events: none;
    }
    .flashcard-inner.is-flipped .flashcard-back {
      z-index: 3;
      pointer-events: auto;
    }
    @keyframes scanlineSweep {
      0% { transform: translateY(-100%); }
      100% { transform: translateY(450%); }
    }
    .electro-scanline {
      position: absolute;
      left: 0;
      right: 0;
      height: 54px;
      background: linear-gradient(to bottom, transparent, rgba(34, 211, 238, 0.14), transparent);
      animation: scanlineSweep 4.2s linear infinite;
      pointer-events: none;
    }

    .mood-electro {
      background-color: #060b14 !important;
      background-image:
        radial-gradient(circle at 18% 20%, rgba(6, 182, 212, 0.18), transparent 45%),
        radial-gradient(circle at 82% 80%, rgba(59, 130, 246, 0.15), transparent 45%);
      color: #f8fafc;
    }
    .electro-card-glow {
      background: linear-gradient(145deg, #0b1324, #070d19) !important;
      color: #f8fafc !important;
      border-color: rgba(34, 211, 238, 0.45);
      box-shadow: 0 14px 36px -10px rgba(6, 182, 212, 0.25);
    }

    .mood-biomech {
      background-color: #0c1218 !important;
      background-image:
        linear-gradient(rgba(245, 158, 11, 0.08) 1px, transparent 1px),
        linear-gradient(90deg, rgba(245, 158, 11, 0.08) 1px, transparent 1px),
        linear-gradient(rgba(245, 158, 11, 0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(245, 158, 11, 0.03) 1px, transparent 1px);
      background-size: 80px 80px, 80px 80px, 16px 16px, 16px 16px;
      color: #fffbeb;
    }
    .biomech-card-blueprint {
      background: linear-gradient(145deg, rgba(24, 32, 44, 0.94), rgba(12, 18, 24, 0.97));
      border: 1px solid rgba(245, 158, 11, 0.45);
      box-shadow: 0 10px 30px -10px rgba(245, 158, 11, 0.22);
      position: relative;
    }
    .biomech-card-blueprint::after {
      content: "∠ θ • F = m·a";
      position: absolute;
      top: 10px;
      right: 12px;
      font-size: 10px;
      font-family: monospace;
      color: rgba(245, 158, 11, 0.45);
      pointer-events: none;
    }

    .mood-eval {
      background-color: #f4f7f6 !important;
      color: #0f172a;
    }

    .mood-thera {
      background-color: #091316 !important;
      background-image:
        radial-gradient(circle at 20% 25%, rgba(20, 184, 166, 0.16), transparent 45%),
        radial-gradient(circle at 80% 75%, rgba(16, 185, 129, 0.14), transparent 45%);
      color: #ecfdf5;
    }
    .thera-card-style {
      background: linear-gradient(145deg, rgba(15, 32, 36, 0.94), rgba(9, 19, 22, 0.98));
      border: 1px solid rgba(20, 184, 166, 0.45);
      box-shadow: 0 10px 28px -10px rgba(20, 184, 166, 0.25);
    }

    .mood-neuroanat {
      background-color: #130b1c !important;
      background-image:
        radial-gradient(circle at 18% 20%, rgba(168, 85, 247, 0.18), transparent 45%),
        radial-gradient(circle at 82% 80%, rgba(236, 72, 153, 0.14), transparent 45%);
      color: #faf5ff;
    }
    .neuroanat-card-style {
      background: linear-gradient(145deg, rgba(32, 18, 48, 0.94), rgba(19, 11, 28, 0.98));
      border: 1px solid rgba(168, 85, 247, 0.45);
      box-shadow: 0 10px 28px -10px rgba(168, 85, 247, 0.28);
    }

    .mood-neurophys {
      background-color: #090d1e !important;
      background-image:
        radial-gradient(circle at 15% 25%, rgba(99, 102, 241, 0.2), transparent 45%),
        radial-gradient(circle at 85% 75%, rgba(14, 165, 233, 0.16), transparent 45%);
      color: #eef2ff;
    }
    .neurophys-card-style {
      background: linear-gradient(145deg, rgba(19, 26, 56, 0.94), rgba(9, 13, 30, 0.98));
      border: 1px solid rgba(99, 102, 241, 0.5);
      box-shadow: 0 10px 28px -10px rgba(99, 102, 241, 0.3);
    }

    .mood-hub-light {
      background-color: #f8fafc;
      color: #0f172a;
    }
    .mood-hub-dark {
      background-color: #090d16;
      color: #f8fafc;
    }
  </style>
</head>
<body class="mood-hub-light desktop-layout-mode min-h-screen flex flex-col">

  <!-- Top Navigation Bar -->
  <header id="topNavbar" class="sticky top-0 z-40 backdrop-blur-md border-b border-slate-200/80 bg-white/90 text-slate-900 transition-colors duration-300">
    <div class="nav-inner max-w-6xl mx-auto px-3 sm:px-6 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <!-- Left: Back Arrow + Brand -->
      <div class="flex items-center gap-2 min-w-0">
        <button id="topBackArrowBtn" onclick="goBackStep()" title="الرجوع للصفحة السابقة" class="hidden w-8 h-8 sm:w-9 sm:h-9 shrink-0 rounded-xl bg-slate-200/90 hover:bg-slate-300 text-slate-900 font-black text-base sm:text-lg flex items-center justify-center shadow-sm transition active:scale-95">
          ←
        </button>

        <div class="flex items-center gap-2 sm:gap-2.5 cursor-pointer min-w-0" onclick="goHome()">
          <div id="brandLogoBadge" class="w-9 h-9 shrink-0 rounded-xl bg-gradient-to-br from-amber-500 via-emerald-600 to-teal-800 text-white font-extrabold flex items-center justify-center shadow-md border border-amber-300/40" style="font-family: 'Cinzel', serif;">
            PM
          </div>
          <div class="min-w-0">
            <div id="brandSiteTitle" class="luxury-brand-title font-black text-sm sm:text-lg tracking-wide leading-none">Physio Matics</div>
            <div class="brand-subtitle-text text-[10px] opacity-70 font-semibold tracking-wider uppercase mt-0.5">Royal Exam Portal</div>
          </div>
        </div>
      </div>

      <!-- Dedicated Device Layout Switcher -->
      <div class="flex items-center bg-slate-100/90 p-1 rounded-xl border border-slate-200/80 shadow-inner shrink-0">
        <button id="btnDesktopMode" onclick="setDeviceLayout('desktop')" title="وضع اللابتوب والآيباد" class="px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold bg-slate-900 text-white shadow-sm transition flex items-center gap-1.5">
          <span>💻</span> <span class="hidden sm:inline">Laptop / iPad</span>
        </button>
        <button id="btnMobileMode" onclick="setDeviceLayout('mobile')" title="وضع التلفون المخصص" class="px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold text-slate-600 hover:text-slate-900 transition flex items-center gap-1.5">
          <span>📱</span> <span class="hidden sm:inline">Phone UI</span>
        </button>
      </div>

      <!-- Right Controls: About Button + Theme Toggle + Home + Admin -->
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <button id="navAboutBtn" onclick="openAboutModal()" title="تعرف على المنصة" class="px-3 py-1.5 rounded-xl text-xs font-black bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 shadow-md shadow-emerald-900/30 ring-1 ring-emerald-300/60 transition flex items-center gap-1.5 ar">
          <span>✨</span> <span>عن المنصة</span>
        </button>

        <button id="themeToggleBtn" onclick="toggleSiteTheme()" title="تبديل الوضع الليلي / النهاري" class="px-2 sm:px-2.5 py-1.5 rounded-xl text-xs font-extrabold bg-slate-200/80 text-slate-800 hover:bg-slate-300 transition flex items-center gap-1">
          <span id="themeToggleIcon">🌙</span>
          <span id="themeToggleLabel" class="hidden sm:inline">Dark</span>
        </button>

        <button id="homeNavBtn" onclick="goHome()" class="hidden px-2.5 py-1.5 rounded-xl text-xs font-bold bg-slate-200/80 text-slate-800 hover:bg-slate-300 transition">
          🏠 الرئيسية
        </button>

        <button onclick="openAdminModal()" class="px-2.5 sm:px-3 py-1.5 rounded-xl text-[11px] sm:text-xs font-extrabold bg-slate-900 text-amber-400 border border-amber-500/40 hover:bg-slate-800 shadow-sm transition">
          ⚡ Admin
        </button>
      </div>
    </div>
  </header>

  <!-- Main Dynamic Content Container -->
  <main id="mainContainer" class="flex-1 w-full transition-all duration-300">
    <div id="appRoot"></div>
  </main>

  <!-- Dedicated Mobile Bottom App Dock -->
  <nav id="mobileBottomDock" class="hidden fixed bottom-0 inset-x-0 z-40 bg-slate-950/95 backdrop-blur-lg border-t border-slate-800/90 text-white px-2 pt-2 justify-around items-center shadow-[0_-10px_30px_rgba(0,0,0,0.4)]">
    <button onclick="goHome()" class="flex flex-col items-center gap-0.5 text-[10px] font-bold text-slate-300 hover:text-white active:scale-95 transition px-2.5 py-1 rounded-xl">
      <span class="text-base">🏠</span>
      <span>الرئيسية</span>
    </button>
    <button onclick="openTerm('second_term1')" class="flex flex-col items-center gap-0.5 text-[10px] font-bold text-teal-300 hover:text-white active:scale-95 transition px-2.5 py-1 rounded-xl ar">
      <span class="text-base">📚</span>
      <span>المواد</span>
    </button>
    <button onclick="openAboutModal()" class="flex flex-col items-center gap-0.5 text-[10px] font-bold text-emerald-300 bg-emerald-500/15 border border-emerald-400/35 active:scale-95 transition rounded-xl px-2.5 py-1 ar">
      <span class="text-base">✨</span>
      <span>عن المنصة</span>
    </button>
    <button onclick="toggleSiteTheme()" class="flex flex-col items-center gap-0.5 text-[10px] font-bold text-cyan-400 active:scale-95 transition px-2.5 py-1 rounded-xl">
      <span class="text-base" id="mobileThemeIcon">🌙</span>
      <span>المظهر</span>
    </button>
    <button onclick="openAdminModal()" class="flex flex-col items-center gap-0.5 text-[10px] font-bold text-amber-400 active:scale-95 transition px-2.5 py-1 rounded-xl">
      <span class="text-base">⚡</span>
      <span>Admin</span>
    </button>
  </nav>

  <!-- Platform Guide Modal -->
  <div id="aboutPlatformModal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto" onclick="if(event.target===this) closeAboutModal()">
    <div class="platform-guide-font bg-[#0e1626] text-slate-100 border border-emerald-500/35 rounded-3xl max-w-xl w-full p-5 sm:p-7 shadow-2xl space-y-5 my-6">
      <div class="flex items-start justify-between gap-3 border-b border-slate-800 pb-4">
        <div>
          <span class="inline-block text-[11px] font-extrabold px-3 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 mb-1.5">
            دليل الطالب السريع
          </span>
          <h3 class="text-xl sm:text-2xl font-black text-white">أهلاً بيك في <span class="text-amber-300" id="aboutModalSiteName">Physio Matics</span></h3>
        </div>
        <button onclick="closeAboutModal()" class="w-9 h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-300 font-bold text-sm shrink-0">✕</button>
      </div>

      <div class="space-y-3.5 text-sm leading-relaxed">
        <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800 space-y-1.5">
          <div class="text-sm sm:text-base font-extrabold text-emerald-400">1. إيه الموقع ده؟</div>
          <p class="text-xs sm:text-sm text-slate-200">
            منصة امتحانات وتدريب تفاعلي مخصصة لطلبة العلاج الطبيعي، بتجمع أسئلة المحاضرات والتجميعات وامتحانات المحاكاة لكل مادة في مكان واحد منظم وسهل الوصول.
          </p>
        </div>

        <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800 space-y-1.5">
          <div class="text-sm sm:text-base font-extrabold text-amber-300">2. هيفيدني في إيه؟</div>
          <p class="text-xs sm:text-sm text-slate-200">
            بيختبر فهمك الحقيقي قبل الامتحان، ويوفر عليك وقت التشتت، وبعد ما تخلص بيحددلك نقط ضعفك ومكانها فين في المحاضرة عشان تراجع الجزء اللي محتاجه بس.
          </p>
        </div>

        <div class="p-4 rounded-2xl bg-slate-900/90 border border-slate-800 space-y-2">
          <div class="text-sm sm:text-base font-extrabold text-sky-300">3. مميزاته؟</div>
          <ul class="space-y-1.5 text-xs sm:text-sm text-slate-200 pr-1">
            <li>• تصحيح فوري لكل سؤال مع شرح مبسط بالمصري ورقم السلايد.</li>
            <li>• فلاش كاردز تفاعلية 3D لحفظ الديرماتوم والمياتوم مع تريال 20 كارت لاختبار نفسك.</li>
            <li>• تحليل إجاباتك بعد الحل وتحديد نقط ضعفك ومكانها فين في المحاضرة.</li>
          </ul>
        </div>
      </div>

      <div class="flex justify-end pt-1">
        <button onclick="closeAboutModal()" class="px-6 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs sm:text-sm shadow transition">
          تمام، يلا نبدأ
        </button>
      </div>
    </div>
  </div>

  <!-- Admin Control Panel Modal -->
  <div id="adminModal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-slate-900 text-white border border-slate-700 rounded-3xl max-w-2xl w-full p-6 shadow-2xl space-y-5 my-8 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-800 pb-4">
        <div>
          <h3 class="text-lg font-extrabold text-amber-400">⚡ Doctor's Live Exam Publisher &amp; Manager</h3>
          <p class="text-xs text-slate-400">أضف أو انقل أو احذف أي امتحان، أو عدّل أسماء الخانات واسم الموقع وهيظهر فوراً عند كل الطلاب!</p>
        </div>
        <div class="flex items-center gap-2">
          <button onclick="logoutAdmin()" class="px-3 h-8 rounded-full bg-rose-900/60 hover:bg-rose-800 text-rose-200 text-xs font-bold">Logout</button>
          <button onclick="closeAdminModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold">✕</button>
        </div>
      </div>

      <div id="adminLockBox" class="space-y-3">
        <label class="block text-xs font-bold text-slate-300">🔐 Doctor Admin Login (Email &amp; Password)</label>
        <input id="adminEmailInput" type="email" autocomplete="username" dir="ltr" placeholder="Admin Email..." class="w-full px-4 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white text-sm focus:outline-none focus:border-amber-400" />
        <div class="flex gap-2">
          <input id="adminPinInput" type="password" autocomplete="current-password" dir="ltr" onkeydown="if(event.key==='Enter') unlockAdmin()" placeholder="Admin Password..." class="flex-1 px-4 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-white text-sm focus:outline-none focus:border-amber-400" />
          <button id="adminUnlockBtn" onclick="unlockAdmin()" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-sm">Login</button>
        </div>
        <p id="adminPinError" class="text-xs text-rose-400 hidden">❌ Incorrect email or password.</p>
      </div>

      <div id="adminFormBox" class="hidden space-y-4">
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 p-1 bg-slate-950 rounded-2xl border border-slate-800">
          <button id="tabAdminAdd" onclick="switchAdminTab('add')" class="py-2 rounded-xl text-xs font-extrabold bg-amber-500 text-slate-950 transition">
            ➕ إضافة امتحان
          </button>
          <button id="tabAdminManage" onclick="switchAdminTab('manage')" class="py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition">
            🗑️ الامتحانات (<span id="adminManageCount">0</span>)
          </button>
          <button id="tabAdminCategories" onclick="switchAdminTab('categories')" class="py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition">
            🏷️ أسماء الخانات
          </button>
          <button id="tabAdminSettings" onclick="switchAdminTab('settings')" class="py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition">
            ⚙️ الإعدادات
          </button>
        </div>

        <div id="adminActionBanner" class="hidden p-3 rounded-xl text-xs font-bold ar"></div>

        <!-- PANEL 1: ADD EXAM -->
        <div id="adminPanelAdd" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">1. Select Subject (المادة)</label>
              <select id="adminSubjectSelect" onchange="updateAdminCategoryOptions()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white">
                <optgroup label="مواد الـ Basics (سنة تانية - ترم 1)">
                  <option value="eval">Evaluation (إيفالويشن)</option>
                  <option value="thera">Therapeutic Exercise (ثيرابيوتك إكسرسايز)</option>
                  <option value="electro">Electrotherapy (إلكتروثيرابي)</option>
                </optgroup>
                <optgroup label="باقي مواد سنة تانية - ترم 1">
                  <option value="biomech">Biomechanics (بايوميكانكس)</option>
                  <option value="neuroanat">Neuroanatomy (نيورو أناتومي)</option>
                  <option value="neurophys">Neurophysiology (نيورو فسيولوجي)</option>
                </optgroup>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">2. Select Category (الخانة)</label>
              <select id="adminCategorySelect" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white"></select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">3. Exam Title (اسم الامتحان)</label>
              <input id="adminExamTitle" type="text" placeholder="مثال: Lecture 4 — Interferential Current" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">4. Lecture / Slide Info (اختياري)</label>
              <input id="adminExamSlides" type="text" placeholder="مثال: Slides 1 - 24" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold text-slate-300 mb-1.5">5. Exam Format (نوع الامتحان)</label>
            <div class="grid grid-cols-2 gap-2">
              <button type="button" id="modeJsonBtn" onclick="setAdminExamMode('json')" class="py-2 px-3 rounded-xl text-xs font-extrabold bg-emerald-600 text-white border border-emerald-400">
                📋 JSON Question Bank
              </button>
              <button type="button" id="modeHtmlBtn" onclick="setAdminExamMode('html')" class="py-2 px-3 rounded-xl text-xs font-extrabold bg-slate-800 text-slate-300 border border-slate-700">
                🌐 Custom HTML App
              </button>
            </div>
          </div>

          <div id="jsonInputBox">
            <div class="flex items-center justify-between mb-1">
              <label class="text-xs font-bold text-slate-300">6. Paste Questions JSON</label>
              <button onclick="fillSampleJson()" class="text-[11px] font-bold text-cyan-400 hover:underline">Insert Sample JSON</button>
            </div>
            <textarea id="adminJsonInput" rows="7" placeholder='[{"type":"mcq","topic":"Topic","lecture":"Lec 1","slide":"Slide 5","question":"...","options":["A","B","C","D"],"correctIndex":0,"enExplanation":"...","arExplanation":"...","takeaway":"..."}]' class="w-full p-3.5 rounded-xl bg-slate-950 border border-slate-700 text-xs font-mono text-emerald-300 focus:outline-none focus:border-emerald-400"></textarea>
          </div>

          <div id="htmlInputBox" class="hidden space-y-2">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <label class="text-xs font-bold text-sky-300">6. Paste HTML Code OR Upload File (.html / .txt)</label>
              <label class="cursor-pointer px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-extrabold shadow flex items-center gap-1.5 transition">
                <span>📁</span>
                <span>اختر ملف HTML / TXT</span>
                <input id="adminHtmlFileInput" type="file" onchange="handleHtmlFileUpload(event)" class="hidden" />
              </label>
            </div>
            <p id="htmlFileStatus" class="text-[11px] text-emerald-400 hidden font-bold"></p>
            <textarea id="adminHtmlInput" rows="8" placeholder="<!DOCTYPE html> ... الصق كود الامتحان الكامل أو ارفع ملف HTML / TXT من الزرار اللي فوق" class="w-full p-3.5 rounded-xl bg-slate-950 border border-sky-700/60 text-xs font-mono text-sky-200 focus:outline-none focus:border-sky-400"></textarea>
          </div>

          <div class="flex items-center justify-end gap-3 pt-2">
            <button onclick="closeAdminModal()" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold">Cancel</button>
            <button id="publishBtn" onclick="publishNewExam()" class="px-6 py-2.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 font-extrabold text-sm shadow-lg">
              🚀 Publish Live to All Students (Same Link)
            </button>
          </div>
        </div>

        <!-- PANEL 2: MANAGE & DELETE EXAMS -->
        <div id="adminPanelManage" class="hidden space-y-3">
          <div class="flex items-center justify-between bg-slate-950 p-3 rounded-2xl border border-slate-800">
            <div class="text-xs text-slate-300 ar">
              تقدر تعدّل اسم أي امتحان أو تنقله أو تمسحه فوراً:
            </div>
            <div class="flex items-center gap-1.5">
              <button onclick="refreshExamsNow()" class="px-2.5 py-1.5 rounded-xl bg-cyan-950 hover:bg-cyan-900 text-cyan-300 border border-cyan-700/60 text-[11px] font-extrabold shrink-0">
                🔄 تحديث
              </button>
              <button onclick="askDeleteAllExams()" class="px-2.5 py-1.5 rounded-xl bg-rose-950 hover:bg-rose-800 text-rose-300 border border-rose-700/60 text-[11px] font-extrabold shrink-0">
                🗑️ مسح الكل
              </button>
            </div>
          </div>

          <div id="confirmDeleteAllBox" class="hidden p-3.5 rounded-2xl bg-rose-950/90 border border-rose-500 text-xs space-y-2 ar">
            <div class="font-extrabold text-rose-200">⚠️ هل أنت متأكد أنك تريد مسح جميع الامتحانات المنشورة نهائياً؟</div>
            <div class="flex gap-2 justify-end">
              <button onclick="cancelDeleteAllExams()" class="px-3 py-1.5 rounded-lg bg-slate-800 text-white font-bold">إلغاء</button>
              <button onclick="executeDeleteAllExams()" class="px-3 py-1.5 rounded-lg bg-rose-600 hover:bg-rose-500 text-white font-extrabold">نعم، امسح الكل</button>
            </div>
          </div>

          <div id="adminPublishedList" class="space-y-2 max-h-80 overflow-y-auto pr-1"></div>
        </div>

        <!-- PANEL 3: RENAME CATEGORIES -->
        <div id="adminPanelCategories" class="hidden space-y-4 ar">
          <div class="p-4 rounded-2xl bg-slate-950 border border-slate-800 space-y-3">
            <div>
              <h4 class="text-sm font-extrabold text-purple-400">🏷️ تعديل أسماء الخانات في كل مادة</h4>
              <p class="text-xs text-slate-400 mt-0.5">اختر المادة، وعدّل اسم أي خانة وهيظهر الاسم الجديد عند كل الطلاب فوراً.</p>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">اختر المادة (Select Subject)</label>
              <select id="adminCatRenameSubjectSelect" onchange="renderAdminCategoriesEditor()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white ltr" dir="ltr">
                <option value="eval">Evaluation (إيفالويشن)</option>
                <option value="thera">Therapeutic Exercise (ثيرابيوتك إكسرسايز)</option>
                <option value="electro">Electrotherapy (إلكتروثيرابي)</option>
                <option value="biomech">Biomechanics (بايوميكانكس)</option>
                <option value="neuroanat">Neuroanatomy (نيورو أناتومي)</option>
                <option value="neurophys">Neurophysiology (نيورو فسيولوجي)</option>
              </select>
            </div>

            <div id="adminCategoriesEditorList" class="space-y-2.5 pt-2"></div>
          </div>
        </div>

        <!-- PANEL 4: SITE BRANDING & SECURITY SETTINGS -->
        <div id="adminPanelSettings" class="hidden space-y-4 ar">
          <div class="p-4 rounded-2xl bg-slate-950 border border-slate-800 space-y-3">
            <h4 class="text-sm font-extrabold text-amber-400">✏️ تغيير اسم الموقع للدفعة</h4>
            <p class="text-xs text-slate-400">الاسم اللي هتكتبه هنا هيظهر في الهيدر وعنوان الصفحة عند كل الطلاب فوراً.</p>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">اسم الموقع (Site Name)</label>
              <input id="adminSiteNameInput" type="text" placeholder="مثال: Physio Matics" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white ltr" dir="ltr" />
            </div>
            <div class="flex justify-end">
              <button onclick="saveSiteSettings()" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-xs shadow">
                💾 حفظ وتحديث اسم الموقع
              </button>
            </div>
          </div>

          <div class="p-4 rounded-2xl bg-slate-950 border border-emerald-500/30 space-y-3">
            <div class="flex items-center justify-between">
              <h4 class="text-sm font-extrabold text-emerald-400">🛡️ تغيير باسورد الأدمن (Firebase Authentication)</h4>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300">محمي بالكامل</span>
            </div>
            <p class="text-xs text-slate-400">الباسورد محفوظ عند Firebase وليس في كود الصفحة.</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input id="adminNewPassInput" type="password" placeholder="الباسورد الجديد..." class="px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white ltr" dir="ltr" />
              <input id="adminConfirmPassInput" type="password" placeholder="تأكيد الباسورد الجديد..." class="px-3.5 py-2.5 rounded-xl bg-slate-800 border border-slate-700 text-sm text-white ltr" dir="ltr" />
            </div>
            <div class="flex justify-end">
              <button onclick="updateAdminPassword()" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs shadow">
                🔐 تحديث وحفظ الباسورد الجديد
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Firebase & Application Logic -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getFirestore, collection, doc, getDoc, getDocs, setDoc, updateDoc, deleteDoc, onSnapshot, increment } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
    import { getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged, updatePassword } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

    const runtimeAppId = typeof __app_id !== 'undefined' ? __app_id : 'physiomaro';
    const STORAGE_APP_ID = 'physiomaro';
    const CACHE_KEY_EXAMS = "ts_cached_exams_v2";
    const CACHE_KEY_VERSION = "ts_cached_sync_ver_v2";
    const CACHE_KEY_CAT_TITLES = "ts_cached_cat_titles_v1";
    const CACHE_KEY_ADMIN_HASH = "ts_admin_sha256_v4";
    const payloadMemoryCache = new Map();

    const firebaseConfig = {
      apiKey: "AIzaSyCNqi_aI9uLtcwoYoSS4Y40MmEcPpfDVxs",
      authDomain: "physiomaro.firebaseapp.com",
      projectId: "physiomaro",
      storageBucket: "physiomaro.firebasestorage.app",
      messagingSenderId: "992807319722",
      appId: "1:992807319722:web:b95d3c567dfece3efdf8d3",
      measurementId: "G-2R3GLS0MR6"
    };

    let app, db, auth;
    try {
      app = initializeApp(firebaseConfig);
      db = getFirestore(app);
      auth = getAuth(app);
    } catch (e) {
      console.error("Firebase init error:", e);
    }

    const SUBJECT_CONFIG = {
      eval: {
        id: "eval",
        group: "basics",
        year: "second",
        term: "term1",
        code: "PT-EVAL",
        name: "Evaluation",
        arName: "إيفالويشن",
        icon: "🩺",
        tagline: "Clinical Assessment, Manual Muscle Testing (MMT) & Goniometry",
        moodClass: "mood-eval",
        cardClass: "bg-white border border-emerald-200 shadow-sm",
        accentHex: "#059669",
        isDark: false,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Clinical Assessment",
            badge: "🩺 Clinical",
            styleClass: "border-emerald-200 bg-white"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Mixed MMT & Goniometry Bank",
            badge: "⚖️ Mixed Bank",
            styleClass: "border-teal-200 bg-white"
          },
          {
            id: "ready_check",
            arTitle: "متأكد انك جاهز؟",
            enSub: "High-Precision Clinical Mastery & Readiness Check",
            badge: "🔥 READINESS CHECK",
            styleClass: "border-rose-300 bg-gradient-to-br from-rose-50 to-white shadow-md shadow-rose-100"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-indigo-300 bg-gradient-to-br from-indigo-50 to-white shadow-md shadow-indigo-100"
          }
        ]
      },
      thera: {
        id: "thera",
        group: "basics",
        year: "second",
        term: "term1",
        code: "PT-THER",
        name: "Therapeutic Exercise",
        arName: "ثيرابيوتك إكسرسايز",
        icon: "🏋️",
        tagline: "Kinesiotherapy Studio • ROM, Stretching, Resistance & Neuromuscular Control",
        moodClass: "mood-thera",
        cardClass: "thera-card-style",
        accentHex: "#14b8a6",
        isDark: true,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Therapeutic Exercise Principles",
            badge: "🏋️ Lectures",
            styleClass: "border-teal-500/40 bg-slate-900/85"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Comprehensive Therapeutic Exercise Revision Bank",
            badge: "📦 تجميعات",
            styleClass: "border-emerald-500/40 bg-slate-900/85"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-cyan-400/60 bg-gradient-to-br from-teal-950/70 to-slate-900/90 shadow-lg shadow-teal-950/30"
          }
        ]
      },
      electro: {
        id: "electro",
        group: "basics",
        year: "second",
        term: "term1",
        code: "PT-ELEC",
        name: "Electrotherapy",
        arName: "إلكتروثيرابي",
        icon: "⚡",
        tagline: "High-Voltage Cyber-Electric Lab • Modalities, Currents & Electrophysiology",
        moodClass: "mood-electro",
        cardClass: "electro-card-glow border",
        accentHex: "#06b6d4",
        isDark: true,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Structured Banks",
            badge: "📚 Curriculum",
            styleClass: "border-cyan-500/40 bg-slate-900/80"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Mixed Multi-Lecture Revision Bank",
            badge: "⚖️ Mixed Bank",
            styleClass: "border-blue-500/40 bg-slate-900/80"
          },
          {
            id: "tomato_challenge",
            arTitle: "اساله تجننك وتخليك تبيع اوطه🍅",
            enSub: "Extreme Mind-Bending Clinical & Physics Traps",
            badge: "🍅 DANGER ZONE",
            styleClass: "border-rose-500/70 bg-gradient-to-br from-rose-950/70 to-slate-900/90 shadow-lg shadow-rose-950/40"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-indigo-400/60 bg-gradient-to-br from-indigo-950/70 to-slate-900/90 shadow-lg shadow-indigo-950/30"
          }
        ]
      },
      biomech: {
        id: "biomech",
        group: "core",
        year: "second",
        term: "term1",
        code: "PT-BIOM",
        name: "Biomechanics",
        arName: "بايوميكانكس",
        icon: "📐",
        tagline: "Engineering Blueprint & Force-Vector Lab • Kinetics, Kinematics & Joint Torque",
        moodClass: "mood-biomech",
        cardClass: "biomech-card-blueprint",
        accentHex: "#f59e0b",
        isDark: true,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Mechanical Principles",
            badge: "📐 Blueprint",
            styleClass: "border-amber-500/40 bg-slate-900/80"
          },
          {
            id: "self_learning_sl",
            arTitle: "اسالة الSelf learning(SL)",
            enSub: "Self-Learning (SL) Assigned Modules & Concepts",
            badge: "🧠 SELF LEARNING (SL)",
            styleClass: "border-teal-400/50 bg-gradient-to-br from-teal-950/60 to-slate-900/90 shadow-md shadow-teal-950/30"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Mixed Force & Lever Analysis Bank",
            badge: "⚙️ Mixed Bank",
            styleClass: "border-yellow-500/40 bg-slate-900/80"
          },
          {
            id: "for_studious_only",
            arTitle: "للمذاكرين فقط🔞",
            enSub: "Hardcore VIP Torque, Vectors & Deep Mechanics",
            badge: "🔞 VIP HARDCORE",
            styleClass: "border-red-600/70 bg-gradient-to-br from-red-950/70 via-slate-900/95 to-amber-950/50 shadow-lg shadow-red-950/40"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-orange-400/60 bg-gradient-to-br from-orange-950/60 to-slate-900/90 shadow-lg shadow-orange-950/30"
          }
        ]
      },
      neuroanat: {
        id: "neuroanat",
        group: "core",
        year: "second",
        term: "term1",
        code: "PT-NANAT",
        name: "Neuroanatomy",
        arName: "نيورو أناتومي",
        icon: "🧠",
        tagline: "Central & Peripheral Neural Pathways • Brainstem, Spinal Tracts & Cranial Nerves",
        moodClass: "mood-neuroanat",
        cardClass: "neuroanat-card-style",
        accentHex: "#a855f7",
        isDark: true,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Neuroanatomy Pathways & Nuclei",
            badge: "🧠 Lectures",
            styleClass: "border-purple-500/40 bg-slate-900/85"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Mixed Tracts, Lesions & Brainstem Revision Bank",
            badge: "📦 تجميعات",
            styleClass: "border-fuchsia-500/40 bg-slate-900/85"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-violet-400/60 bg-gradient-to-br from-purple-950/70 to-slate-900/90 shadow-lg shadow-purple-950/30"
          }
        ]
      },
      neurophys: {
        id: "neurophys",
        group: "core",
        year: "second",
        term: "term1",
        code: "PT-NPHYS",
        name: "Neurophysiology",
        arName: "نيورو فسيولوجي",
        icon: "🧬",
        tagline: "Synaptic Transmission, Motor Control, Sensory Receptors & Reflex Arcs",
        moodClass: "mood-neurophys",
        cardClass: "neurophys-card-style",
        accentHex: "#6366f1",
        isDark: true,
        categories: [
          {
            id: "lectures",
            arTitle: "أسئلة المحاضرات",
            enSub: "Lecture-by-Lecture Neurophysiology Mechanisms",
            badge: "🧬 Lectures",
            styleClass: "border-indigo-500/40 bg-slate-900/85"
          },
          {
            id: "medium_mixed",
            arTitle: "تجميعات",
            enSub: "Mixed Reflexes, Motor & Sensory Revision Bank",
            badge: "📦 تجميعات",
            styleClass: "border-sky-500/40 bg-slate-900/85"
          },
          {
            id: "trial_exam",
            arTitle: "Trial Exam",
            enSub: "Full Comprehensive Final Simulation Exam",
            badge: "🎯 TRIAL EXAM",
            styleClass: "border-indigo-400/60 bg-gradient-to-br from-indigo-950/70 to-slate-900/90 shadow-lg shadow-indigo-950/30"
          }
        ]
      }
    };

    function loadCustomCategoryTitles() {
      try {
        const raw = localStorage.getItem(CACHE_KEY_CAT_TITLES);
        return raw ? JSON.parse(raw) : {};
      } catch (e) {
        return {};
      }
    }

    function getCategoryDisplayTitle(subjectId, catObj) {
      const key = `${subjectId}__${catObj.id}`;
      return state.customCategoryTitles[key] || catObj.arTitle;
    }

    // =========================================================================
    // COMPREHENSIVE DERMATOMES, MYOTOMES, PERIPHERAL NERVES & REFLEXES DATABASE
    // Clinical Reference: Magee's Orthopedic Physical Assessment (7th Ed.),
    // Kendall's Muscles: Testing & Function, & ASIA International Standards
    // =========================================================================
    const DERMATOME_MYOTOME_DECK = [
      // --- CERVICAL & UPPER LIMB DERMATOMES (C2 - T2) ---
      {
        id: "dm_c2_derm",
        root: "C2",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Upper Cervical Flexion & Extension (Nodding)",
        motorActionAr: "إيماءة الرأس للأمام والخلف (حركة 'أيوة')",
        targetEn: "Posterior Occiput (Back of Head) & Upper Posterior Neck (Greater Occipital Nerve)",
        targetAr: "مؤخرة الرأس من الخلف وأعلى الرقبة الخلفية",
        musclesAndNerve: "Sensory: Greater Occipital Nerve (C2) • Motor: Longus Capitis & Rectus Capitis",
        reflex: "None",
        mnemonicAr: "C2 = قفا الرأس من ورا (Occiput) — مكان ما بتسند راسك على المخدة.",
        electroClinical: "موضع أساسي لأقطاب TENS في علاج Cervicogenic Headache و Occipital Neuralgia.",
        reference: "Magee (7th Ed.) / ASIA Standards"
      },
      {
        id: "dm_c3_derm",
        root: "C3",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Cervical Lateral Flexion (Ear to Shoulder)",
        motorActionAr: "ميل الرقبة للجانب (تقريب الأذن للكتف)",
        targetEn: "Lateral & Posterior Neck, Supraclavicular Fossa & Lower Pinna of Ear",
        targetAr: "جانبي الرقبة والجزء السفلي من صيوان الأذن ومنطقة فوق الترقوة",
        musclesAndNerve: "Sensory: Superficial Cervical Plexus • Motor: Scalenes & Upper Trapezius",
        reflex: "None",
        mnemonicAr: "C3 = رقبتك من الجنب زي ياقة القميص العالية (Turtleneck).",
        electroClinical: "تحديد حدود التنميل في إصابات العمود الفقري العنقي العليا قبل تطبيق أي تيار علاجي.",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_c4_derm",
        root: "C4",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Shoulder Elevation / Shrug + Diaphragm Breathing",
        motorActionAr: "رفع الكتفين لأعلى (Shoulder Shrug) + الحجاب الحاجز",
        targetEn: "Top of Shoulder (Acromioclavicular Joint) & Cape Area over Upper Trapezius",
        targetAr: "أعلى الكتف (مفصل الـ AC) ومنطقة الكتافات فوق الـ Trapezius",
        musclesAndNerve: "Sensory: Supraclavicular Nerves • Motor: Upper Trapezius, Levator Scapulae & Diaphragm",
        reflex: "None",
        mnemonicAr: "C4 = الكتافات العسكرية فوق الكتف (Top of Shoulder) وبترفع كتفك لفوق.",
        electroClinical: "تُستخدم لتحديد مستوى إصابات الحبل الشوكي العنقية العليا ووضع أقطاب الـ TENS لآلام الكتف والرقبة.",
        reference: "Magee (7th Ed.) / ASIA Standards"
      },
      {
        id: "dm_c5_derm",
        root: "C5",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Shoulder Abduction (Deltoid) & Elbow Flexion (Biceps)",
        motorActionAr: "إبعاد الكتف للجانب 90° (Deltoid) وثني الكوع (Biceps)",
        targetEn: "Lateral Aspect of Upper Arm (Deltoid Badge Area / Lateral Antecubital Fossa)",
        targetAr: "الجانب الخارجي للذراع العلوي (منطقة عضلة الـ Deltoid وحتى الكوع من الخارج)",
        musclesAndNerve: "Sensory: Axillary Nerve • Motor: Deltoid, Supraspinatus & Biceps Brachii",
        reflex: "Biceps Reflex (C5-C6)",
        mnemonicAr: "C5 = بادج الكتف من بره (Deltoid area) — مكان حقنة التطعيم.",
        electroClinical: "مهمة جداً في تقييم إصابات الـ Axillary Nerve و Upper Trunk Brachial Plexus (Erb's Palsy).",
        reference: "Magee / ASIA International Standards"
      },
      {
        id: "dm_c6_derm",
        root: "C6",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Wrist Extension (ECRL/ECRB) & Elbow Flexion",
        motorActionAr: "فرد رسغ اليد لأعلى (Wrist Extension) وثني الكوع",
        targetEn: "Lateral Forearm, Thumb (1st Digit) & Radial Half of Index Finger",
        targetAr: "الجانب الخارجي للساعد + الإبهام (الصباع الكبير) ونصف السبابة",
        musclesAndNerve: "Sensory: Lateral Antebrachial Cutaneous & Radial • Motor: Extensor Carpi Radialis & Brachioradialis",
        reflex: "Brachioradialis & Biceps Reflex (C6)",
        mnemonicAr: "ارفع صباعك الكبير لفوق اعمل لايك 👍 أو اعمل رقم 6 بالإبهام والسبابة = C6.",
        electroClinical: "أكثر جذر عصبي يتأثر في الانزلاق الغضروفي العنقي C5-C6؛ أساسي في تحديد مسار أقطاب الـ TENS.",
        reference: "Magee / Hoppenfeld Physical Examination"
      },
      {
        id: "dm_c7_derm",
        root: "C7",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Elbow Extension (Triceps), Wrist Flexion & Finger Extension",
        motorActionAr: "فرد الكوع للخلف (Triceps) وثني الرسغ وفرد الأصابع",
        targetEn: "Middle Finger (3rd Digit) & Central Posterior Forearm / Central Palm",
        targetAr: "الصباع الأوسط (Middle Finger) ومنتصف راحة وظهر اليد",
        musclesAndNerve: "Sensory: Median & Radial Nerves • Motor: Triceps Brachii, FCR & Extensor Digitorum",
        reflex: "Triceps Reflex (C7)",
        mnemonicAr: "C7 = الصباع الوسطاني (رقم 3 في النص) — أطول صباع في الإيد.",
        electroClinical: "الأكثر شيوعاً في حالات الـ Cervical Radiculopathy (غضروف C6-C7).",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_c8_derm",
        root: "C8",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Finger Flexion / Power Grip (FDP & FDS)",
        motorActionAr: "قبضة اليد وثني الأصابع بقوة (Finger Flexion)",
        targetEn: "Little Finger (5th Digit), Ring Finger & Medial Border of Hand / Distal Ulnar Forearm",
        targetAr: "الصباع الصغير (الخنصر) والبنصر والجانب الداخلي لليد",
        musclesAndNerve: "Sensory: Ulnar Nerve • Motor: Flexor Digitorum Profundus & Superficialis",
        reflex: "Finger Flexors Reflex (C8)",
        mnemonicAr: "C8 = الصباع الصغير (أخر صباع في الإيد زي ما C8 أخر جذر عنقي).",
        electroClinical: "يُختبر لتفريق إصابة جذر C8 عن انضغاط العصب الزندي (Ulnar Nerve Entrapment عند الكوع).",
        reference: "Magee / Kendall's Muscles"
      },
      {
        id: "dm_t1_derm",
        root: "T1",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Finger Abduction & Adduction (Intrinsic Hand Muscles)",
        motorActionAr: "تبعيد وتقريب الأصابع عن بعضها (عضلات اليد الدقيقة)",
        targetEn: "Medial Aspect of Forearm & Medial Antecubital Fossa (Ulnar Forearm)",
        targetAr: "الجانب الداخلي للساعد من الكوع لحد الرسغ (Medial Forearm)",
        musclesAndNerve: "Sensory: Medial Antebrachial Cutaneous • Motor: Dorsal/Palmar Interossei & Abductor Digiti Minimi",
        reflex: "None",
        mnemonicAr: "C8 أخد الصباع الصغير، فـ T1 يطلع ياخد الساعد من جوه (Medial Forearm).",
        electroClinical: "يساعد في تشخيص Thoracic Outlet Syndrome (TOS) وإصابات الجذع السفلي للضفيرة العضدية (Klumpke's Palsy).",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_t2_derm",
        root: "T2",
        region: "upper",
        category: "dermatome",
        motorActionEn: "Upper Intercostal Trunk Stabilization",
        motorActionAr: "تثبيت الجزء العلوي من القفص الصدري والعضلات بين الضلوع",
        targetEn: "Medial Aspect of Upper Arm & Apex of Axilla (Armpit)",
        targetAr: "الجانب الداخلي للذراع العلوي وقمة الإبط (Axilla)",
        musclesAndNerve: "Sensory: Intercostobrachial Nerve (T2) • Motor: Upper Intercostal Muscles",
        reflex: "None",
        mnemonicAr: "T1 خد الساعد من جوه، و T2 يطلع يكمل الذراع من جوه لحد الإبط (Axilla).",
        electroClinical: "مهم جداً في آلام ما بعد جراحات الثدي (Post-Mastectomy Pain) وتوزيع التنميل الصدري العلوي.",
        reference: "Magee / ASIA Standards"
      },

      // --- CERVICAL & UPPER LIMB MYOTOMES (C1/C2 - T1) ---
      {
        id: "dm_c1_c2_myo",
        root: "C1 – C2",
        region: "upper",
        category: "myotome",
        motorActionEn: "Upper Cervical Flexion & Extension (Nodding)",
        motorActionAr: "إيماءة الرأس للأمام والخلف (ثني وفرد الفقرات العنقية العليا)",
        targetEn: "Upper Cervical Flexion & Extension (Rectus Capitis, Longus Capitis & Suboccipitals)",
        targetAr: "إيماءة الرأس للأمام والخلف (ثني وفرد الفقرات العنقية العليا)",
        musclesAndNerve: "Muscles: Longus Capitis, Rectus Capitis Anterior/Lateralis • Nerve: Cervical Plexus (C1-C2)",
        reflex: "None",
        mnemonicAr: "C1-C2 = حركة 'أيوة' براسك (Nodding) عند مفصل الـ Atlanto-occipital.",
        electroClinical: "تُقيّم بحذر شديد في حالات Whiplash Injury وعدم استقرار الفقرات العنقية العليا.",
        reference: "Magee (7th Ed.)"
      },
      {
        id: "dm_c3_myo",
        root: "C3",
        region: "upper",
        category: "myotome",
        motorActionEn: "Cervical Lateral Flexion (Ear to Shoulder)",
        motorActionAr: "ميل الرقبة للجانب (تقريب الأذن للكتف)",
        targetEn: "Cervical Lateral Flexion (Scalenes, Upper Trapezius & Sternocleidomastoid)",
        targetAr: "ميل الرقبة للجانب (Cervical Lateral Flexion — تقريب الأذن للكتف)",
        musclesAndNerve: "Muscles: Scalenus Medius/Anterior, Upper Trapezius, Levator Scapulae • Nerve: Cervical Spinal Nerves",
        reflex: "None",
        mnemonicAr: "C3 = ميّل رقبتك يمين وشمال (Lateral Flexion) عشان تريح العصب.",
        electroClinical: "مهمة لتقييم تشنج عضلات الرقبة الجانبية قبل جلسات TENS أو Interferential.",
        reference: "Magee (7th Ed.)"
      },
      {
        id: "dm_c4_myo",
        root: "C4",
        region: "upper",
        category: "myotome",
        motorActionEn: "Shoulder Elevation / Shrug + Diaphragm Contraction",
        motorActionAr: "رفع الكتفين لأعلى (Shoulder Shrug) + الحجاب الحاجز",
        targetEn: "Shoulder Elevation / Shrug (Upper Trapezius & Levator Scapulae) + Diaphragm",
        targetAr: "رفع الكتفين لأعلى (Shoulder Shrug) + عضلة الحجاب الحاجز",
        musclesAndNerve: "Muscles: Upper Trapezius, Levator Scapulae, Diaphragm • Nerve: Dorsal Scapular, Accessory & Phrenic (C3-C5)",
        reflex: "None",
        mnemonicAr: "C3, 4, 5 keep the diaphragm alive — و C4 بترفع كتفك لفوق (مليش دعوة!).",
        electroClinical: "مهم قبل استخدام NMES على عضلات الكتف أو الرقبة في حالات إصابات النخاع الشوكي.",
        reference: "Magee (7th Ed.) / Kendall"
      },
      {
        id: "dm_c5_myo",
        root: "C5",
        region: "upper",
        category: "myotome",
        motorActionEn: "Shoulder Abduction (Deltoid) & Elbow Flexion (Biceps)",
        motorActionAr: "إبعاد الكتف للجانب 90° (Deltoid) وثني الكوع (Biceps)",
        targetEn: "Shoulder Abduction (Deltoid & Supraspinatus) & Elbow Flexion (Biceps Brachii)",
        targetAr: "إبعاد الكتف للجانب (Shoulder Abduction) وثني الكوع (Biceps)",
        musclesAndNerve: "Muscles: Deltoid, Supraspinatus, Biceps Brachii, Brachialis • Nerves: Axillary, Suprascapular & Musculocutaneous",
        reflex: "Biceps Reflex (C5-C6)",
        mnemonicAr: "C5 = ارفع دراعك لبره 90 درجة (Deltoid) أو اثني كوعك (Biceps).",
        electroClinical: "النقطة الحركية (Motor Point) للـ Middle Deltoid أساسية في NMES لعلاج Shoulder Subluxation.",
        reference: "Magee / ASIA Key Muscles"
      },
      {
        id: "dm_c6_myo",
        root: "C6",
        region: "upper",
        category: "myotome",
        motorActionEn: "Wrist Extension (ECRL/ECRB) & Elbow Flexion",
        motorActionAr: "فرد رسغ اليد لأعلى (Wrist Extension) وثني الكوع",
        targetEn: "Wrist Extension (ECRL & ECRB) & Elbow Flexion / Supination (Brachioradialis & Biceps)",
        targetAr: "فرد رسغ اليد لأعلى (Wrist Extension) وثني الكوع",
        musclesAndNerve: "Muscles: Extensor Carpi Radialis Longus & Brevis, Brachioradialis • Nerve: Radial Nerve (C6)",
        reflex: "Brachioradialis Reflex (C6)",
        mnemonicAr: "C6 = ارفع كف إيدك لفوق (Wrist Extension) زي إشارة 'قف' ✋.",
        electroClinical: "مفتاح رئيسي في تأهيل Quadriplegia (Tenodesis Grasp) باستخدام FES/NMES.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_c7_myo",
        root: "C7",
        region: "upper",
        category: "myotome",
        motorActionEn: "Elbow Extension (Triceps), Wrist Flexion & Finger Extension",
        motorActionAr: "فرد الكوع للخلف (Triceps) وثني الرسغ وفرد الأصابع",
        targetEn: "Elbow Extension (Triceps Brachii), Wrist Flexion (FCR) & Finger Extension (EDC)",
        targetAr: "فرد الكوع للخلف (Triceps) وثني الرسغ وفرد الأصابع",
        musclesAndNerve: "Muscles: Triceps Brachii, Flexor Carpi Radialis, Extensor Digitorum • Nerves: Radial & Median Nerves",
        reflex: "Triceps Reflex (C7)",
        mnemonicAr: "C7 = زق الباب بإيدك (Elbow Extension بالـ Triceps) وافرد صوابعك.",
        electroClinical: "ضعف الـ Triceps مع غياب Triceps Reflex علامة ذهبية لإصابة C7.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_c8_myo",
        root: "C8",
        region: "upper",
        category: "myotome",
        motorActionEn: "Finger Flexion / Power Grip (FDP & FDS)",
        motorActionAr: "قبضة اليد وثني الأصابع بقوة (Finger Flexion)",
        targetEn: "Finger Flexion / Grip (Flexor Digitorum Profundus & Superficialis) & Thumb Opposition",
        targetAr: "قبضة اليد وثني الأصابع (Finger Flexion — Middle & Distal Phalanx)",
        musclesAndNerve: "Muscles: Flexor Digitorum Profundus (FDP) & Superficialis (FDS) • Nerves: Median & Ulnar Nerves",
        reflex: "Finger Flexors Reflex (C8)",
        mnemonicAr: "C8 = اقبض إيدك جامد (Finger Flexion) — 8 شبه حلقة القبضة المقفولة.",
        electroClinical: "يُختبر قبل وبعد جلسات التنبيه الكهربائي لعضلات الساعد الأمامية.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_t1_myo",
        root: "T1",
        region: "upper",
        category: "myotome",
        motorActionEn: "Finger Abduction & Adduction (Intrinsic Hand Muscles)",
        motorActionAr: "تبعيد وتقريب الأصابع عن بعضها (عضلات اليد الدقيقة)",
        targetEn: "Finger Abduction & Adduction (Dorsal & Palmar Interossei, Abductor Digiti Minimi)",
        targetAr: "تبعيد وتقريب الأصابع عن بعضها (عضلات اليد الدقيقة Intrinsic Hand Muscles)",
        musclesAndNerve: "Muscles: Dorsal & Palmar Interossei, Abductor Digiti Minimi, Lumbricals • Nerve: Ulnar Nerve (T1)",
        reflex: "None",
        mnemonicAr: "T1 = فرّق صوابعك عن بعض (Abduction of Little Finger / Interossei).",
        electroClinical: "تأثر T1 يسبب ضمور عضلات اليد الصغيرة ويحتاج Interrupted Galvanic / Triangular Pulse عند وجود Denervation.",
        reference: "ASIA Key Muscles / Kendall"
      },

      // --- TRUNK & LOWER LIMB DERMATOMES (T4, T10, L1 - S4) ---
      {
        id: "dm_t4_t10_derm",
        root: "T4 & T10",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Thoracic Trunk Flexion, Rotation & Forced Expiration",
        motorActionAr: "ثني ودوران الجذع (عضلات البطن والضلوع)",
        targetEn: "T4: Nipple Line (4th Intercostal Space) • T10: Umbilicus (Belly Button)",
        targetAr: "T4: خط حلمة الصدر • T10: منطقة السرة (Umbilicus)",
        musclesAndNerve: "Sensory: Intercostal Nerves (T4 & T10) • Motor: Intercostals & Rectus Abdominis",
        reflex: "Superficial Abdominal Reflex (Upper T7-T9, Lower T10-T12)",
        mnemonicAr: "T4 = Teat (Nipple) • T10 = Ten = Belly Button (السرة).",
        electroClinical: "أهم علامتين لتحديد مستوى الإصابة في النخاع الشوكي الصدري قبل وضع أقطاب الـ NMES.",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_l1_derm",
        root: "L1",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Initiation of Hip Flexion (Iliopsoas Upper Fibers)",
        motorActionAr: "بداية ثني مفصل الفخذ لأعلى (Iliopsoas)",
        targetEn: "Inguinal Region & Upper Anterior Medial Thigh (Just below Inguinal Ligament)",
        targetAr: "منطقة المغبن (Groin) وأعلى الفخذ من الأمام تحت الرباط الإربي",
        musclesAndNerve: "Sensory: Iliohypogastric & Ilioinguinal Nerves • Motor: Iliopsoas & Lower Abdominal Wall",
        reflex: "Cremasteric Reflex (L1-L2)",
        mnemonicAr: "L1 = أول خط تحت الحزام مباشرة (Inguinal Ligament).",
        electroClinical: "تحديد حدود التنميل في إصابات العمود الفقري القطني العلوي.",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_l2_derm",
        root: "L2",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Hip Flexion (Iliopsoas) & Hip Adduction",
        motorActionAr: "ثني مفصل الفخذ لأعلى (Hip Flexion) وتقريب الفخذ",
        targetEn: "Mid-Anterior Thigh (Anteromedial Thigh)",
        targetAr: "منتصف الفخذ من الأمام والداخل (Mid-Anterior Thigh)",
        musclesAndNerve: "Sensory: Anterior & Lateral Femoral Cutaneous • Motor: Iliopsoas, Sartorius & Adductors",
        reflex: "None",
        mnemonicAr: "L1 فوق عند الحزام، L2 في نص الفخذ، L3 فوق الركبة.",
        electroClinical: "مهم لتفريق Meralgia Paresthetica (Lateral Femoral Cutaneous) عن إصابة جذر L2.",
        reference: "Magee / Hoppenfeld"
      },
      {
        id: "dm_l3_derm",
        root: "L3",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Knee Extension (Quadriceps Femoris) & Hip Adduction",
        motorActionAr: "فرد الركبة للأمام (Quadriceps) وتقريب الفخذ",
        targetEn: "Medial Epicondyle of Femur & Lower Medial Thigh / Medial Knee",
        targetAr: "أسفل الفخذ من الداخل والجانب الداخلي للركبة (Medial Knee)",
        musclesAndNerve: "Sensory: Saphenous & Medial Femoral Cutaneous • Motor: Quadriceps Femoris (Femoral Nerve)",
        reflex: "Patellar Tendon Reflex (L3-L4)",
        mnemonicAr: "L3 = عند الركبة من جوه (Medial Femoral Condyle) وبيفرد الركبة (Quadriceps).",
        electroClinical: "تقييم التنميل المصاحب لخشونة الركبة أو انضغاط العصب الفخذي (Femoral Nerve).",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_l4_derm",
        root: "L4",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Ankle Dorsiflexion & Foot Inversion (Tibialis Anterior)",
        motorActionAr: "رفع مشط القدم لأعلى وللداخل (Ankle Dorsiflexion)",
        targetEn: "Medial Malleolus, Medial Aspect of Leg & Medial Side of Great Toe",
        targetAr: "الجانب الداخلي للساق (القصبة من جوه) والكعب الداخلي (Medial Malleolus)",
        musclesAndNerve: "Sensory: Saphenous Nerve • Motor: Tibialis Anterior (Deep Peroneal Nerve)",
        reflex: "Patellar (Knee Jerk) Reflex (L4)",
        mnemonicAr: "L4 = الساق من جوه لحد الكعب الداخلي (Medial Malleolus) وبيرفع مشط رجلك.",
        electroClinical: "يتأثر في الانزلاق الغضروفي L3-L4؛ موضع شائع لأقطاب TENS في آلام الساق الداخلية.",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_l5_derm",
        root: "L5",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Great Toe Extension (EHL) & Hip Abduction (Gluteus Medius)",
        motorActionAr: "رفع الصباع الكبير للقدم لأعلى (EHL) وإبعاد الفخذ",
        targetEn: "Dorsum of Foot, Lateral Leg & Web Space Between 1st and 2nd Toes",
        targetAr: "وش القدم من فوق (Dorsum of Foot) والجانب الخارجي للساق",
        musclesAndNerve: "Sensory: Superficial & Deep Peroneal Nerves • Motor: Extensor Hallucis Longus & Gluteus Medius",
        reflex: "Medial Hamstring / Tibialis Posterior (L5)",
        mnemonicAr: "L5 = وش رجلك من فوق (Dorsum of foot) والصباع الكبير.",
        electroClinical: "أشهر جذر يتأثر في غضروف L4-L5؛ يجب فحص الإحساس قبل وضع أقطاب FES لعلاج Foot Drop.",
        reference: "Magee / Hoppenfeld"
      },
      {
        id: "dm_s1_derm",
        root: "S1",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Ankle Plantarflexion (Gastrocnemius/Soleus) & Foot Eversion",
        motorActionAr: "الوقوف على أطراف الأصابع (Plantarflexion) وقلب القدم للخارج",
        targetEn: "Lateral Malleolus, Lateral Border of Foot, Heel & Little Toe (5th Toe)",
        targetAr: "الجانب الخارجي للقدم (الصباع الصغير) والكعب الخارجي وباطن القدم",
        musclesAndNerve: "Sensory: Sural Nerve • Motor: Gastrocnemius, Soleus & Peroneus Longus/Brevis",
        reflex: "Achilles Tendon (Ankle Jerk) Reflex (S1)",
        mnemonicAr: "S1 = حرف S على حرف القدم من بره (Lateral foot & Little toe) + الكعب.",
        electroClinical: "يتأثر في غضروف L5-S1 (عرق النسا الكلاسيكي Sciatica)؛ يحدد مسار أقطاب TENS الخلفية.",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_s2_derm",
        root: "S2",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Knee Flexion (Hamstrings) & Intrinsic Toe Flexion",
        motorActionAr: "ثني الركبة للخلف (Hamstrings) وثني أصابع القدم",
        targetEn: "Posterior Thigh, Popliteal Fossa & Posterior Calf",
        targetAr: "الجزء الخلفي للفخذ وحفرة الركبة الخلفية (Popliteal Fossa)",
        musclesAndNerve: "Sensory: Posterior Femoral Cutaneous • Motor: Hamstrings (Biceps Femoris, Semitendinosus)",
        reflex: "None",
        mnemonicAr: "S2 = ظهر الفخذ من ورا وحفرة الركبة الخلفية (Popliteal Fossa) وبيثني الركبة.",
        electroClinical: "مهم في تقييم آلام عرق النسا الخلفية وإصابات المخروط النخاعي (Conus Medullaris).",
        reference: "Magee / ASIA Standards"
      },
      {
        id: "dm_s3_s4_derm",
        root: "S3 – S4",
        region: "lower",
        category: "dermatome",
        motorActionEn: "Pelvic Floor & External Anal / Urethral Sphincter Contraction",
        motorActionAr: "انقباض عضلات قاع الحوض والصمامات (Pelvic Floor & Sphincters)",
        targetEn: "Perianal Area & Concentric Rings around Anus (Saddle Area)",
        targetAr: "منطقة العجان (Saddle Area / Perianal Region)",
        musclesAndNerve: "Sensory: Pudendal Nerve (S2-S4) • Motor: Levator Ani & External Sphincters",
        reflex: "Anal Wink Reflex (S2-S4) & Bulbocavernosus Reflex",
        mnemonicAr: "S2, 3, 4 keep the floor off the floor — منطقة السرج (Saddle Anesthesia = Red Flag!).",
        electroClinical: "فقدان الإحساس هنا يعني Cauda Equina Syndrome (حالة طوارئ جراحية — ممنوع العلاج الطبيعي التقليدي!).",
        reference: "Magee (7th Ed.) / ASIA Standards"
      },

      // --- LOWER LIMB MYOTOMES (L1 - S2) ---
      {
        id: "dm_l1_l2_myo",
        root: "L1 – L2",
        region: "lower",
        category: "myotome",
        motorActionEn: "Hip Flexion (Iliopsoas, Pectineus & Rectus Femoris)",
        motorActionAr: "ثني مفصل الفخذ لأعلى (Hip Flexion — Iliopsoas)",
        targetEn: "Hip Flexion (Iliopsoas, Pectineus & Rectus Femoris)",
        targetAr: "ثني مفصل الفخذ لأعلى (Hip Flexion — Iliopsoas)",
        musclesAndNerve: "Muscles: Iliopsoas (Psoas Major + Iliacus), Sartorius • Nerves: Lumbar Plexus (L1-L3) & Femoral Nerve",
        reflex: "Cremasteric Reflex (L1-L2)",
        mnemonicAr: "L2 = ارفع فخذك لفوق (Hip Flexion) وأنت قاعد.",
        electroClinical: "أول عضلة مفتاحية في الطرف السفلي حسب تصنيف ASIA العالمي.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_l3_myo",
        root: "L3",
        region: "lower",
        category: "myotome",
        motorActionEn: "Knee Extension (Quadriceps Femoris) & Hip Adduction",
        motorActionAr: "فرد الركبة للأمام (Knee Extension — Quadriceps)",
        targetEn: "Knee Extension (Quadriceps Femoris) & Hip Adduction",
        targetAr: "فرد الركبة للأمام (Knee Extension — Quadriceps)",
        musclesAndNerve: "Muscles: Quadriceps Femoris (Rectus Femoris, Vastus Lateralis/Medialis/Intermedius) • Nerve: Femoral Nerve (L2-L4)",
        reflex: "Patellar Reflex (L3-L4)",
        mnemonicAr: "L3 = اشوط الكورة وافرد ركبتك (Knee Extension).",
        electroClinical: "الـ Quadriceps أكثر عضلة نستخدم عليها NMES / Russian Current لاستعادة القوة بعد الإصابات.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_l4_myo",
        root: "L4",
        region: "lower",
        category: "myotome",
        motorActionEn: "Ankle Dorsiflexion & Foot Inversion (Tibialis Anterior)",
        motorActionAr: "رفع مشط القدم لأعلى وللداخل (Ankle Dorsiflexion — Tibialis Anterior)",
        targetEn: "Ankle Dorsiflexion & Foot Inversion (Tibialis Anterior)",
        targetAr: "رفع مشط القدم لأعلى وللداخل (Ankle Dorsiflexion — Tibialis Anterior)",
        musclesAndNerve: "Muscles: Tibialis Anterior, Tibialis Posterior • Nerve: Deep Peroneal Nerve (L4-L5)",
        reflex: "Patellar Tendon Reflex (L4)",
        mnemonicAr: "L4 = ارفع مشط رجلك لفوق وامشي على كعبك (Dorsiflexion).",
        electroClinical: "العضلة المستهدفة في أجهزة Peroneal FES لعلاج سقوط القدم (Foot Drop).",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_l5_myo",
        root: "L5",
        region: "lower",
        category: "myotome",
        motorActionEn: "Great Toe Extension (EHL) & Hip Abduction (Gluteus Medius)",
        motorActionAr: "رفع الصباع الكبير للقدم لأعلى (EHL) وإبعاد الفخذ (Trendelenburg)",
        targetEn: "Great Toe Extension (Extensor Hallucis Longus) & Hip Abduction (Gluteus Medius)",
        targetAr: "رفع الصباع الكبير للقدم لأعلى (Great Toe Extension) وإبعاد الفخذ (Trendelenburg)",
        musclesAndNerve: "Muscles: Extensor Hallucis Longus (EHL), Gluteus Medius, EDL • Nerves: Deep Peroneal & Superior Gluteal Nerves",
        reflex: "Medial Hamstring Reflex (L5)",
        mnemonicAr: "L5 = ارفع صباع رجلك الكبير لفوق (Extensor Hallucis Longus).",
        electroClinical: "اختبار أساسي لتفريق غضروف L4-L5 عن L5-S1.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_s1_myo",
        root: "S1",
        region: "lower",
        category: "myotome",
        motorActionEn: "Ankle Plantarflexion (Gastrocnemius & Soleus) & Foot Eversion",
        motorActionAr: "الوقوف على أطراف الأصابع (Plantarflexion) وقلب القدم للخارج (Eversion)",
        targetEn: "Ankle Plantarflexion (Gastrocnemius & Soleus) & Foot Eversion (Peroneus Longus/Brevis)",
        targetAr: "الوقوف على أطراف الأصابع (Plantarflexion) وقلب القدم للخارج (Eversion)",
        musclesAndNerve: "Muscles: Gastrocnemius, Soleus, Peroneus Longus & Brevis • Nerves: Tibial & Superficial Peroneal Nerves",
        reflex: "Achilles Tendon Reflex (S1)",
        mnemonicAr: "S1 = دوس بنزين أو اقف على طراطيف صوابعك (Plantarflexion).",
        electroClinical: "تُحفز بالـ NMES لتحسين مرحلة الـ Push-off أثناء المشي.",
        reference: "ASIA Key Muscles / Magee"
      },
      {
        id: "dm_s2_myo",
        root: "S2",
        region: "lower",
        category: "myotome",
        motorActionEn: "Knee Flexion (Hamstrings) & Intrinsic Toe Flexion",
        motorActionAr: "ثني الركبة للخلف (Hamstrings) وثني أصابع القدم",
        targetEn: "Knee Flexion (Hamstrings) & Intrinsic Toe Flexion",
        targetAr: "ثني الركبة للخلف (Hamstrings) وثني أصابع القدم",
        musclesAndNerve: "Muscles: Biceps Femoris, Semitendinosus, Semimembranosus • Nerve: Sciatic Nerve (Tibial Division)",
        reflex: "None",
        mnemonicAr: "S2 = اثني ركبتك لورا (Knee Flexion).",
        electroClinical: "مهم في توازن القوى العضلية بين Quadriceps و Hamstrings أثناء برامج التأهيل الكهربائي.",
        reference: "Magee (7th Ed.)"
      }
    ];

    const state = {
      view: "hub", // hub | term | subject | flashcards | exam | results
      activeTermId: "second_term1",
      siteTitle: localStorage.getItem("therapystation_sitename") || "Physio Matics",
      adminPassHash: localStorage.getItem(CACHE_KEY_ADMIN_HASH) || "",
      customCategoryTitles: loadCustomCategoryTitles(),
      themeMode: localStorage.getItem("therapystation_theme") || "light",
      deviceLayout: localStorage.getItem("therapystation_layout") || (window.innerWidth < 640 ? "mobile" : "desktop"),
      cloudExams: [],
      cloudStatus: "connecting",
      cloudErrorMsg: "",
      activeSubjectId: null,
      activeExam: null,
      mountedHtmlExamId: null,
      currentQIndex: 0,
      answers: {},
      reviewFilter: "all",
      tutorMessages: [],
      focusMode: false,
      flashcardsState: {
        showPrimer: true,
        primerPage: 0,
        mode: "study", // study | trial
        regionFilter: "all", // all | upper | lower
        typeFilter: "all", // all | dermatome | myotome
        reverseMode: false,
        deck: [],
        currentIndex: 0,
        slideDir: "",
        isFlipped: false,
        masteredIds: [],
        reviewAgainIds: [],
        trialScore: { known: 0, missed: 0, missedCards: [] },
        trialCompleted: false
      }
    };

    function applyFocusModeUI() {
      const active = Boolean(state.focusMode && state.view === "exam");
      document.body.classList.toggle("focus-mode-active", active);
      const exitBar = document.getElementById("floatingFocusExitBar");
      if (exitBar) {
        exitBar.classList.toggle("hidden", !active);
        exitBar.classList.toggle("flex", active);
      }
      const labelEl = document.getElementById("focusModeBtnLabel");
      if (labelEl) {
        labelEl.textContent = state.focusMode ? "Exit Focus" : "Focus Mode";
      }
    }

    window.toggleFocusMode = () => {
      state.focusMode = !state.focusMode;
      applyFocusModeUI();
      if (state.view === "exam" && state.activeExam && state.activeExam.examMode === "html" && state.mountedHtmlExamId === state.activeExam.id && document.getElementById("customExamFrame")) {
        return;
      }
      render();
    };

    window.openAboutModal = () => {
      const nameEl = document.getElementById("aboutModalSiteName");
      if (nameEl) nameEl.textContent = state.siteTitle;
      document.getElementById("aboutPlatformModal")?.classList.remove("hidden");
    };

    window.closeAboutModal = () => {
      document.getElementById("aboutPlatformModal")?.classList.add("hidden");
    };

    function updateSiteTitleUI() {
      const titleEl = document.getElementById("brandSiteTitle");
      const badgeEl = document.getElementById("brandLogoBadge");
      const isDarkNav = document.getElementById("topNavbar")?.classList.contains("bg-slate-950/90");
      if (titleEl) {
        titleEl.textContent = state.siteTitle;
        titleEl.className = `${isDarkNav ? "luxury-brand-title-dark" : "luxury-brand-title"} font-black text-sm sm:text-lg tracking-wide leading-none`;
      }
      if (badgeEl) {
        const initials = state.siteTitle
          .split(/\s+/)
          .filter(Boolean)
          .slice(0, 2)
          .map(w => w[0].toUpperCase())
          .join("") || "PM";
        badgeEl.textContent = initials;
      }
      document.title = `${state.siteTitle} — Physical Therapy Exam Hub`;
    }

    function applyThemeButtonsUI() {
      const isDark = state.themeMode === "dark";
      const iconEl = document.getElementById("themeToggleIcon");
      const labelEl = document.getElementById("themeToggleLabel");
      const mobIcon = document.getElementById("mobileThemeIcon");
      if (iconEl) iconEl.textContent = isDark ? "☀️" : "🌙";
      if (labelEl) labelEl.textContent = isDark ? "Light" : "Dark";
      if (mobIcon) mobIcon.textContent = isDark ? "☀️" : "🌙";
    }

    window.toggleSiteTheme = () => {
      state.themeMode = state.themeMode === "dark" ? "light" : "dark";
      localStorage.setItem("therapystation_theme", state.themeMode);
      applyThemeButtonsUI();
      if (state.view === "hub" || state.view === "term") {
        applyMood(state.themeMode === "dark" ? "mood-hub-dark" : "mood-hub-light", state.themeMode === "dark");
      } else if (state.view === "flashcards") {
        applyMood("mood-electro", true);
      } else if (state.activeSubjectId && SUBJECT_CONFIG[state.activeSubjectId]) {
        const sub = SUBJECT_CONFIG[state.activeSubjectId];
        if (state.themeMode === "light" && sub.id === "eval") {
          applyMood("mood-eval", false);
        } else if (state.themeMode === "dark") {
          applyMood(sub.moodClass, true);
        } else {
          applyMood(sub.moodClass, sub.isDark);
        }
      }
      if (state.view === "exam" && state.activeExam && state.activeExam.examMode === "html") {
        return;
      }
      render();
    };

    let activeBlobUrl = null;
    function pmExamBridge() {
      if (window.__pmBridgeReady) return;
      window.__pmBridgeReady = true;

      var RESULT_RE = /(your\s+(final\s+)?score|final\s+score|exam\s+(results?|completed?|finished|summary)|score\s+report|performance\s+(report|summary|analysis)|retake(\s+(the\s+)?(exam|quiz))?|restart\s+(the\s+)?(exam|quiz)|نتيجتك|النتيجة النهائية|نتيجة الامتحان|نتيجه الامتحان|إعادة الامتحان|اعادة الامتحان)/gi;
      var FINISH_RE = /(submit\s+(the\s+)?(exam|quiz|test|all)|finish|end\s+(the\s+)?(exam|quiz|test)|إنهاء|انهاء|أنهي|انهي|تسليم|سلّم الامتحان|سلم الامتحان)/i;
      var baseline = null, finishClicked = false;

      function visibleText() { return (document.body && document.body.innerText) || ""; }
      function check() {
        var t = visibleText();
        var n = (t.match(RESULT_RE) || []).length;
        if (baseline === null) baseline = n;
        var finished = n > baseline || (finishClicked && /(score|النتيجة|الدرجة)[\s\S]{0,60}\d|\d+\s*%/i.test(t));
        parent.postMessage({ type: "PM_STATUS", finished: !!finished }, "*");
      }
      setTimeout(check, 900);
      setInterval(check, 1000);
      document.addEventListener("click", function (e) {
        var b = e.target && e.target.closest && e.target.closest("button, a, input[type=button], input[type=submit], [role=button], [onclick]");
        if (!b) return;
        var label = String(b.innerText || b.value || "");
        if (FINISH_RE.test(label)) finishClicked = true;
        if (/retake|restart|إعادة|اعادة/i.test(label)) finishClicked = false;
        setTimeout(check, 400);
      }, true);

      var Q_KEYS = ["question", "questionText", "q", "stem", "text", "prompt", "title"];
      var O_KEYS = ["options", "choices", "opts", "answers"];
      var C_KEYS = ["correctIndex", "correct", "correctAnswer", "answerIndex", "answer", "ans", "correctOption", "key"];
      var A_KEYS = ["userAnswer", "selected", "selectedIndex", "studentAnswer", "chosen", "userChoice", "selectedOption", "response"];

      function pick(o, keys) {
        for (var i = 0; i < keys.length; i++) if (o[keys[i]] !== undefined && o[keys[i]] !== null && o[keys[i]] !== "") return o[keys[i]];
        return undefined;
      }
      function plain(v) {
        if (v === undefined || v === null) return "";
        if (typeof v === "object") v = pick(v, ["text", "label", "option", "value"]) || "";
        var s = String(v);
        if (/<[a-z\/][^>]*>/i.test(s)) {
          var d = new DOMParser().parseFromString(s, "text/html");
          s = d.body.textContent || "";
        }
        return s.trim();
      }
      function rawOptions(q) {
        var o = pick(q, O_KEYS);
        if (Array.isArray(o) && o.length > 1) return { list: o, keys: null };
        if (o && typeof o === "object") { var k = Object.keys(o); if (k.length > 1) return { list: k.map(function (x) { return o[x]; }), keys: k }; }
        if (/^(tf|true.?false|boolean)$/i.test(String(q.type || "")) || typeof pick(q, C_KEYS) === "boolean") return { list: ["True", "False"], keys: null };
        return null;
      }
      function isQuestionList(a) {
        if (!Array.isArray(a) || !a.length) return false;
        var good = 0;
        for (var i = 0; i < a.length; i++) {
          var q = a[i];
          if (q && typeof q === "object" && typeof pick(q, Q_KEYS) === "string" && rawOptions(q)) good++;
        }
        return good >= a.length * 0.8;
      }
      function roots() {
        var names = {}, out = [];
        Array.prototype.forEach.call(document.scripts, function (sc) {
          var re = /\b(?:const|let|var)\s+([A-Za-z_$][\w$]*)|\bwindow\.([A-Za-z_$][\w$]*)\s*=/g, m;
          while ((m = re.exec(sc.textContent || ""))) names[m[1] || m[2]] = 1;
        });
        Object.keys(names).forEach(function (n) {
          try { var v = (0, eval)(n); if (v && typeof v === "object" && !v.nodeType && v !== window) out.push({ name: n, value: v }); } catch (e) {}
        });
        return out;
      }
      function walk(list) {
        var found = [], seen = new Set();
        var queue = list.map(function (r) { return { v: r.value, n: r.name, d: 0 }; });
        while (queue.length) {
          var it = queue.shift(), v = it.v;
          if (!v || typeof v !== "object" || v.nodeType || v === window || seen.has(v)) continue;
          seen.add(v);
          found.push({ name: it.n, value: v });
          if (it.d >= 3 || v instanceof Map || v instanceof Set) continue;
          Object.keys(v).slice(0, 400).forEach(function (k) { try { queue.push({ v: v[k], n: k, d: it.d + 1 }); } catch (e) {} });
        }
        return found;
      }
      function toIndex(v, q, ro, oneBased) {
        if (v === undefined || v === null || v === "") return -1;
        if (Array.isArray(v)) v = v[0];
        if (v && typeof v === "object") v = pick(v, A_KEYS.concat(["answer", "choice", "index", "value"]));
        if (v === undefined || v === null || v === "") return -1;
        var n = ro.list.length, i;
        if (typeof v === "boolean") v = v ? "True" : "False";
        if (typeof v === "number") { i = oneBased ? v - 1 : v; return i >= 0 && i < n ? i : -1; }
        var s = plain(v);
        if (ro.keys && ro.keys.indexOf(s) !== -1) return ro.keys.indexOf(s);
        for (i = 0; i < n; i++) if (plain(ro.list[i]).toLowerCase() === s.toLowerCase()) return i;
        if (/^[a-h]$/i.test(s)) { i = s.toUpperCase().charCodeAt(0) - 65; return i < n ? i : -1; }
        if (/^\d+$/.test(s)) { i = Number(s) - (oneBased ? 1 : 0); return i >= 0 && i < n ? i : -1; }
        return -1;
      }
      function extract() {
        var all = walk(roots());
        var lists = all.filter(function (x) { return isQuestionList(x.value); });
        if (!lists.length) return null;
        lists.sort(function (a, b) {
          var r = function (x) { return /active|current|exam|shuffled|session/i.test(x.name) ? 1 : 0; };
          return b.value.length - a.value.length || r(b) - r(a);
        });
        var qs = lists[0].value;
        var ros = qs.map(rawOptions);

        var oneBased = qs.some(function (q, i) { var c = pick(q, C_KEYS); return typeof c === "number" && c === ros[i].list.length; });
        var correct = qs.map(function (q, i) {
          var j = ros[i].list.findIndex(function (o) { return o && typeof o === "object" && (o.correct === true || o.isCorrect === true); });
          return j !== -1 ? j : toIndex(pick(q, C_KEYS), q, ros[i], oneBased);
        });
        if (correct.filter(function (c) { return c >= 0; }).length < qs.length * 0.8) return null;

        var answers = qs.map(function (q, i) { return toIndex(pick(q, A_KEYS), q, ros[i], false); });
        if (!answers.some(function (a) { return a >= 0; })) {
          var best = null, bestScore = 0;
          all.forEach(function (x) {
            if (x.value === qs || !/answer|response|select|choice|chosen|user|picked/i.test(x.name) || /correct|key/i.test(x.name)) return;
            var v = x.value, map = {};
            if (v instanceof Map) v.forEach(function (val, k) { map[k] = val; }); else map = v;
            var keys = Object.keys(map);
            if (!keys.length || keys.length > qs.length + 1) return;
            var ids = qs.map(function (q) { return q.id === undefined ? null : String(q.id); });
            var byId = map["0"] === undefined && keys.every(function (k) { return ids.indexOf(k) !== -1; });
            var cand = qs.map(function (q, i) { return toIndex(map[byId ? ids[i] : i], q, ros[i], false); });
            var score = cand.filter(function (a) { return a >= 0; }).length;
            if (score > bestScore) { best = cand; bestScore = score; }
          });
          if (best) answers = best; else return null;
        }

        var questions = [], picked = {};
        qs.forEach(function (q, i) {
          if (correct[i] < 0) return;
          var notes = pick(q, ["optionNotes", "optionExplanations", "rationales"]);
          if (answers[i] >= 0) picked[questions.length] = { selected: answers[i] };
          questions.push({
            number: i + 1,
            topic: plain(pick(q, ["topic", "category", "section"])),
            lecture: plain(pick(q, ["lecture", "lec", "chapter", "source"])),
            slide: plain(pick(q, ["slide", "slides", "slideRef", "page", "reference", "ref"])),
            question: plain(pick(q, Q_KEYS)),
            options: ros[i].list.map(plain),
            correctIndex: correct[i],
            optionNotes: Array.isArray(notes) ? notes.map(plain) : [],
            enExplanation: plain(pick(q, ["enExplanation", "explanation", "explain", "rationale", "feedback"])),
            arExplanation: plain(pick(q, ["arExplanation", "explanationAr", "arabicExplanation", "explanation_ar", "ar"])),
            takeaway: plain(pick(q, ["takeaway", "zatoona", "summary", "tip", "keyPoint"]))
          });
        });
        return { questions: questions, answers: picked };
      }

      window.addEventListener("message", function (ev) {
        var d = ev.data;
        if (ev.source !== parent || !d || d.type !== "PM_GET_RESULTS") return;
        var data = null;
        try { data = extract(); } catch (e) {}
        parent.postMessage({ type: "PM_RESULTS", id: d.id, data: data }, "*");
      });
    }

    function buildSafeHtmlBlobUrl(rawHtml) {
      if (activeBlobUrl) {
        try { URL.revokeObjectURL(activeBlobUrl); } catch (e) {}
        activeBlobUrl = null;
      }

      const tagOpen = String.fromCharCode(60) + "script>";
      const tagClose = String.fromCharCode(60) + "/script>";

      const headShim = [
        tagOpen,
        "(function(){",
        "  if (true) {",
        "    var m={};",
        "    Object.defineProperty(window,'localStorage',{value:{",
        "      getItem:function(k){return Object.prototype.hasOwnProperty.call(m,k)?m[k]:null;},",
        "      setItem:function(k,v){m[k]=String(v);},",
        "      removeItem:function(k){delete m[k];},",
        "      clear:function(){m={};}",
        "    },configurable:true});",
        "  }",
        "  window.__tsDomHandlers = [];",
        "  var _origWinAdd = window.addEventListener.bind(window);",
        "  window.addEventListener = function(type, fn, opts) {",
        "    if (type === 'DOMContentLoaded' && typeof fn === 'function') {",
        "      window.__tsDomHandlers.push(fn);",
        "      if (document.readyState !== 'loading') {",
        "        setTimeout(function(){ try { fn(); } catch(e){} }, 10);",
        "      }",
        "      return;",
        "    }",
        "    return _origWinAdd(type, fn, opts);",
        "  };",
        "  var _origDocAdd = document.addEventListener.bind(document);",
        "  document.addEventListener = function(type, fn, opts) {",
        "    if (type === 'DOMContentLoaded' && typeof fn === 'function') {",
        "      window.__tsDomHandlers.push(fn);",
        "      if (document.readyState !== 'loading') {",
        "        setTimeout(function(){ try { fn(); } catch(e){} }, 10);",
        "      }",
        "      return;",
        "    }",
        "    return _origDocAdd(type, fn, opts);",
        "  };",
        "})();",
        tagClose
      ].join("\n");

      const tailShim = [
        tagOpen,
        "(function(){",
        "  function bootExamIfNeeded() {",
        "    if (Array.isArray(window.__tsDomHandlers)) {",
        "      window.__tsDomHandlers.forEach(function(fn){ try { fn(); } catch(e){} });",
        "    }",
        "    var stem = document.getElementById('q-stem-text');",
        "    if (stem && stem.textContent.indexOf('Loading') !== -1) {",
        "      if (typeof window.initApp === 'function') { try { window.initApp(); } catch(e){} }",
        "      if (typeof window.renderExamView === 'function') { try { window.renderExamView(); } catch(e){} }",
        "    }",
        "  }",
        "  setTimeout(bootExamIfNeeded, 50);",
        "  setTimeout(bootExamIfNeeded, 300);",
        "})();",
        tagClose
      ].join("\n");

      const captureShim = tagOpen + "(" + pmExamBridge.toString() + ")();" + tagClose;

      let cleanHtml = String(rawHtml || "").trim();
      const fence = String.fromCharCode(96, 96, 96);
      if (cleanHtml.startsWith(fence)) {
        cleanHtml = cleanHtml.replace(/^```[a-zA-Z]*\n?/, "").replace(/```$/, "").trim();
      }

      const bodyCloseIdx = cleanHtml.toLowerCase().lastIndexOf(String.fromCharCode(60) + "/body>");
      if (bodyCloseIdx !== -1) {
        cleanHtml = cleanHtml.slice(0, bodyCloseIdx) + "\n" + tailShim + "\n" + captureShim + "\n" + cleanHtml.slice(bodyCloseIdx);
      } else {
        cleanHtml = cleanHtml + "\n" + tailShim + "\n" + captureShim;
      }

      const finalHtml = headShim + "\n" + cleanHtml;
      const blob = new Blob([finalHtml], { type: "text/html;charset=utf-8" });
      activeBlobUrl = URL.createObjectURL(blob);
      return activeBlobUrl;
    }

    window.setDeviceLayout = (mode) => {
      state.deviceLayout = mode;
      state.isManualLayoutOverride = true;
      localStorage.setItem("therapystation_layout", mode);
      applyDeviceLayout();
      if (state.view === "exam" && state.activeExam && state.activeExam.examMode === "html") {
        return;
      }
      render();
    };

    function applyDeviceLayout() {
      const isMobile = state.deviceLayout === "mobile";
      document.body.classList.toggle("mobile-layout-mode", isMobile);
      document.body.classList.toggle("desktop-layout-mode", !isMobile);

      const btnD = document.getElementById("btnDesktopMode");
      const btnM = document.getElementById("btnMobileMode");
      if (btnD && btnM) {
        btnD.className = !isMobile
          ? "px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold bg-slate-900 text-white shadow-sm transition flex items-center gap-1.5"
          : "px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold text-slate-600 hover:text-slate-900 transition flex items-center gap-1.5";
        btnM.className = isMobile
          ? "px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold bg-emerald-600 text-white shadow-sm transition flex items-center gap-1.5"
          : "px-2 sm:px-2.5 py-1.5 rounded-lg text-[11px] sm:text-xs font-extrabold text-slate-600 hover:text-slate-900 transition flex items-center gap-1.5";
      }
    }

    window.addEventListener("resize", () => {
      if (state.isManualLayoutOverride) return;
      const autoMode = window.innerWidth < 768 ? "mobile" : "desktop";
      if (state.deviceLayout !== autoMode) {
        state.deviceLayout = autoMode;
        applyDeviceLayout();
        if (state.view !== "exam" || state.activeExam?.examMode !== "html") {
          render();
        }
      }
    });

    applyDeviceLayout();
    applyThemeButtonsUI();
    updateSiteTitleUI();

    function loadExamsFromLocalCache() {
      try {
        const raw = localStorage.getItem(CACHE_KEY_EXAMS);
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) ? parsed : null;
      } catch (e) {
        return null;
      }
    }

    function saveExamsToLocalCache(examsList, versionNum) {
      try {
        const slimList = examsList.map(ex => {
          const copy = { ...ex };
          if (copy.customHtml) {
            payloadMemoryCache.set(copy.id, copy.customHtml);
            copy._hasInlineHtml = true;
            delete copy.customHtml;
          }
          return copy;
        });
        localStorage.setItem(CACHE_KEY_EXAMS, JSON.stringify(slimList));
        if (versionNum !== undefined && versionNum !== null) {
          localStorage.setItem(CACHE_KEY_VERSION, String(versionNum));
        }
      } catch (e) {
        console.warn("Cache save skipped:", e);
      }
    }

    async function bumpCloudSyncVersion() {
      if (!db) return;
      try {
        const settingsDoc = doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "site_settings", "config");
        await setDoc(settingsDoc, {
          syncVersion: increment(1),
          updatedAt: new Date().toISOString()
        }, { merge: true });
      } catch (e) {}
    }

    function safeRender() {
      if (state.view === "exam" && state.activeExam && state.activeExam.examMode === "html") {
        return;
      }
      render();
    }

    async function fetchAllExamsFromFirestoreOnce(newVersion) {
      if (!db) {
        state.cloudStatus = "error";
        state.cloudErrorMsg = "Firebase DB not initialized";
        safeRender();
        return;
      }
      try {
        const mergedMap = new Map();
        const canonicalCol = collection(db, "artifacts", STORAGE_APP_ID, "public", "data", "exams");
        const snap1 = await getDocs(canonicalCol);
        snap1.forEach((docSnap) => {
          const data = docSnap.data() || {};
          if (data.customHtml) {
            payloadMemoryCache.set(docSnap.id, data.customHtml);
          }
          const cleanExam = { ...data, id: docSnap.id, _pathAppId: STORAGE_APP_ID };
          delete cleanExam.customHtml;
          mergedMap.set(docSnap.id, cleanExam);
        });

        if (runtimeAppId && runtimeAppId !== STORAGE_APP_ID) {
          try {
            const runtimeCol = collection(db, "artifacts", runtimeAppId, "public", "data", "exams");
            const snap2 = await getDocs(runtimeCol);
            snap2.forEach((docSnap) => {
              const data = docSnap.data() || {};
              if (data.customHtml) {
                payloadMemoryCache.set(docSnap.id, data.customHtml);
              }
              const cleanExam = { ...data, id: docSnap.id, _pathAppId: runtimeAppId };
              delete cleanExam.customHtml;
              mergedMap.set(docSnap.id, cleanExam);
            });
          } catch (e) {}
        }

        const fetchedList = Array.from(mergedMap.values());
        state.cloudExams = fetchedList;
        saveExamsToLocalCache(fetchedList, newVersion);
        state.cloudStatus = "connected";
        state.cloudErrorMsg = "";
        renderAdminPublishedList();
        safeRender();
      } catch (err) {
        console.error("Firestore fetch error:", err);
        if (state.cloudExams.length === 0) {
          state.cloudStatus = "error";
          state.cloudErrorMsg = err.message || "Failed to fetch exams";
        } else {
          state.cloudStatus = "connected";
        }
        safeRender();
      }
    }

    window.refreshExamsNow = async () => {
      state.cloudStatus = "connecting";
      safeRender();
      await fetchAllExamsFromFirestoreOnce(null);
      showAdminBanner(`✅ تم تحديث القائمة من السحابة (${state.cloudExams.length} امتحان)!`);
    };

    function initCloudExamsSync() {
      const cachedExams = loadExamsFromLocalCache();
      if (cachedExams && cachedExams.length > 0) {
        state.cloudExams = cachedExams;
        state.cloudStatus = "connected";
        renderAdminPublishedList();
        safeRender();
      } else {
        state.cloudStatus = "connecting";
        safeRender();
      }

      if (!db) {
        if (!cachedExams || cachedExams.length === 0) {
          state.cloudStatus = "error";
          state.cloudErrorMsg = "Firebase DB not initialized";
          safeRender();
        }
        return;
      }

      fetchAllExamsFromFirestoreOnce(null);

      try {
        const canonicalExamsCol = collection(db, "artifacts", STORAGE_APP_ID, "public", "data", "exams");
        onSnapshot(canonicalExamsCol, (snap) => {
          const liveMap = new Map();
          state.cloudExams.forEach((ex) => {
            if (ex._pathAppId && ex._pathAppId !== STORAGE_APP_ID) {
              liveMap.set(ex.id, ex);
            }
          });
          snap.forEach((docSnap) => {
            const data = docSnap.data() || {};
            if (data.customHtml) {
              payloadMemoryCache.set(docSnap.id, data.customHtml);
            }
            const cleanExam = { ...data, id: docSnap.id, _pathAppId: STORAGE_APP_ID };
            delete cleanExam.customHtml;
            liveMap.set(docSnap.id, cleanExam);
          });
          const liveList = Array.from(liveMap.values());
          state.cloudExams = liveList;
          saveExamsToLocalCache(liveList, null);
          state.cloudStatus = "connected";
          state.cloudErrorMsg = "";
          renderAdminPublishedList();
          safeRender();
        }, () => {});
      } catch (e) {}

      try {
        const settingsDoc = doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "site_settings", "config");
        onSnapshot(settingsDoc, async (snap) => {
          const data = snap.exists() ? snap.data() : {};
          let shouldReRender = false;

          if (data.siteTitle && data.siteTitle !== state.siteTitle) {
            state.siteTitle = data.siteTitle;
            localStorage.setItem("therapystation_sitename", state.siteTitle);
            updateSiteTitleUI();
            shouldReRender = true;
          }

          if (data.adminPassHash && typeof data.adminPassHash === "string" && data.adminPassHash !== state.adminPassHash) {
            state.adminPassHash = data.adminPassHash;
            try {
              localStorage.setItem(CACHE_KEY_ADMIN_HASH, state.adminPassHash);
            } catch (e) {}
          }

          if (data.customCategoryTitles && typeof data.customCategoryTitles === "object") {
            state.customCategoryTitles = data.customCategoryTitles;
            try {
              localStorage.setItem(CACHE_KEY_CAT_TITLES, JSON.stringify(state.customCategoryTitles));
            } catch (e) {}
            updateAdminCategoryOptions();
            renderAdminPublishedList();
            renderAdminCategoriesEditor();
            shouldReRender = true;
          }

          const remoteVersion = data.syncVersion;
          const localVersion = localStorage.getItem(CACHE_KEY_VERSION);
          if (remoteVersion !== undefined && String(remoteVersion) !== String(localVersion)) {
            await fetchAllExamsFromFirestoreOnce(remoteVersion);
            return;
          }

          if (shouldReRender) {
            safeRender();
          }
        }, () => {});
      } catch (e) {}
    }

    function applyMood(moodClass, isDark) {
      document.body.classList.remove(
        "mood-hub-light", "mood-hub-dark",
        "mood-electro", "mood-biomech", "mood-eval",
        "mood-thera", "mood-neuroanat", "mood-neurophys"
      );
      document.body.classList.add(moodClass);
      const nav = document.getElementById("topNavbar");
      if (isDark) {
        nav.className = "sticky top-0 z-40 backdrop-blur-md border-b border-slate-800 bg-slate-950/90 text-white transition-colors duration-300";
      } else {
        nav.className = "sticky top-0 z-40 backdrop-blur-md border-b border-slate-200/80 bg-white/90 text-slate-900 transition-colors duration-300";
      }
      const titleEl = document.getElementById("brandSiteTitle");
      if (titleEl) {
        titleEl.className = `${isDark ? "luxury-brand-title-dark" : "luxury-brand-title"} font-black text-sm sm:text-lg tracking-wide leading-none`;
      }
    }

    window.goHome = () => {
      state.view = "hub";
      state.activeSubjectId = null;
      state.activeExam = null;
      state.mountedHtmlExamId = null;
      state.focusMode = false;
      applyFocusModeUI();
      applyMood(state.themeMode === "dark" ? "mood-hub-dark" : "mood-hub-light", state.themeMode === "dark");
      render();
    };

    window.openElectroFlashcards = (startMode = "study") => {
      state.view = "flashcards";
      state.activeSubjectId = "electro";
      state.activeExam = null;
      state.mountedHtmlExamId = null;
      state.focusMode = false;
      applyFocusModeUI();
      applyMood("mood-electro", true);
      if (startMode === "trial") {
        state.flashcardsState.showPrimer = false;
        window.startFlashcardTrial();
      } else {
        state.flashcardsState.showPrimer = true;
        state.flashcardsState.primerPage = 0;
        state.flashcardsState.mode = "study";
        state.flashcardsState.trialCompleted = false;
        rebuildStudyDeck(false);
        render();
      }
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    function rebuildStudyDeck(keepCurrent = false) {
      const fc = state.flashcardsState;
      let filtered = DERMATOME_MYOTOME_DECK.filter(c => {
        const regOk = fc.regionFilter === "all" || c.region === fc.regionFilter;
        const typeOk = fc.typeFilter === "all" || c.category === fc.typeFilter;
        const notMastered = !fc.masteredIds.includes(c.id);
        return regOk && typeOk && notMastered;
      });
      if (filtered.length === 0) {
        filtered = DERMATOME_MYOTOME_DECK.filter(c => {
          const regOk = fc.regionFilter === "all" || c.region === fc.regionFilter;
          const typeOk = fc.typeFilter === "all" || c.category === fc.typeFilter;
          return regOk && typeOk;
        });
      }
      fc.deck = filtered;
      if (!keepCurrent || fc.currentIndex >= fc.deck.length) {
        fc.currentIndex = 0;
      }
      fc.isFlipped = false;
    }

    window.setFlashcardFilter = (filterGroup, val) => {
      const fc = state.flashcardsState;
      if (filterGroup === "region") fc.regionFilter = val;
      if (filterGroup === "type") fc.typeFilter = val;
      rebuildStudyDeck(false);
      render();
    };

    window.setPrimerPage = (pageIdx) => {
      state.flashcardsState.primerPage = Math.max(0, Math.min(2, pageIdx));
      render();
    };

    window.finishPrimerAndStartCards = (mode = "study") => {
      state.flashcardsState.showPrimer = false;
      if (mode === "trial") {
        window.startFlashcardTrial();
      } else {
        state.flashcardsState.mode = "study";
        state.flashcardsState.trialCompleted = false;
        rebuildStudyDeck(false);
        render();
      }
    };

    window.openPrimerFromCards = () => {
      state.flashcardsState.showPrimer = true;
      state.flashcardsState.primerPage = 0;
      render();
    };

    window.toggleFlashcardReverse = () => {
      state.flashcardsState.reverseMode = !state.flashcardsState.reverseMode;
      state.flashcardsState.isFlipped = false;
      render();
    };

    window.shuffleFlashcardDeck = () => {
      const fc = state.flashcardsState;
      fc.deck = [...fc.deck].sort(() => Math.random() - 0.5);
      fc.currentIndex = 0;
      fc.isFlipped = false;
      render();
    };

    window.flipFlashcard = () => {
      state.flashcardsState.isFlipped = !state.flashcardsState.isFlipped;
      const inner = document.getElementById("activeFlashcardInner");
      if (inner) {
        inner.classList.toggle("is-flipped", state.flashcardsState.isFlipped);
      } else {
        render();
      }
    };

    window.nextFlashcard = () => {
      const fc = state.flashcardsState;
      if (!fc.deck.length) return;
      fc.isFlipped = false;
      fc.slideDir = "next";
      if (fc.currentIndex < fc.deck.length - 1) {
        fc.currentIndex++;
      } else if (fc.mode === "trial") {
        fc.trialCompleted = true;
      } else {
        fc.currentIndex = 0;
      }
      render();
    };

    window.prevFlashcard = () => {
      const fc = state.flashcardsState;
      if (!fc.deck.length || fc.currentIndex <= 0) return;
      fc.isFlipped = false;
      fc.slideDir = "prev";
      fc.currentIndex--;
      render();
    };

    // Gallery-like Horizontal Swipe / Drag Gesture (Preserves smooth vertical page scrolling!)
    let galleryDragStartX = 0;
    let galleryDragStartY = 0;
    let galleryDragging = false;
    let galleryMovedHorizontally = false;

    window.onGalleryPointerDown = (e) => {
      const pt = e.touches ? e.touches[0] : e;
      galleryDragStartX = pt.clientX;
      galleryDragStartY = pt.clientY;
      galleryDragging = true;
      galleryMovedHorizontally = false;
      const stage = document.getElementById("flashcardSwipeStage");
      if (stage) stage.style.transition = "none";
    };

    window.onGalleryPointerMove = (e) => {
      if (!galleryDragging) return;
      const pt = e.touches ? e.touches[0] : e;
      const dx = pt.clientX - galleryDragStartX;
      const dy = pt.clientY - galleryDragStartY;

      // Only engage horizontal gallery slide if user clearly drags horizontally (> 14px & wider than vertical scroll)
      if (!galleryMovedHorizontally) {
        if (Math.abs(dx) > 14 && Math.abs(dx) > Math.abs(dy) * 1.35) {
          galleryMovedHorizontally = true;
        } else {
          return;
        }
      }

      const stage = document.getElementById("flashcardSwipeStage");
      if (stage) {
        const clamped = Math.max(-150, Math.min(150, dx));
        const tilt = clamped * 0.035;
        stage.style.transform = `translateX(${clamped}px) rotate(${tilt}deg)`;
        stage.style.opacity = String(Math.max(0.65, 1 - Math.abs(clamped) / 420));
      }
    };

    window.onGalleryPointerUp = (e) => {
      if (!galleryDragging) return;
      galleryDragging = false;
      const pt = e.changedTouches ? e.changedTouches[0] : e;
      const dx = pt.clientX - galleryDragStartX;
      const stage = document.getElementById("flashcardSwipeStage");

      if (galleryMovedHorizontally) {
        if (dx <= -55) {
          window.nextFlashcard();
          return;
        } else if (dx >= 55 && state.flashcardsState.currentIndex > 0) {
          window.prevFlashcard();
          return;
        }
      }

      if (stage) {
        stage.style.transition = "transform 0.25s ease, opacity 0.25s ease";
        stage.style.transform = "translateX(0px) rotate(0deg)";
        stage.style.opacity = "1";
      }
    };

    window.handleFlashcardClick = () => {
      if (galleryMovedHorizontally) {
        galleryMovedHorizontally = false;
        return;
      }
      window.flipFlashcard();
    };

    window.markFlashcardMastered = () => {
      const fc = state.flashcardsState;
      const card = fc.deck[fc.currentIndex];
      if (!card) return;
      if (!fc.masteredIds.includes(card.id)) {
        fc.masteredIds.push(card.id);
      }
      fc.reviewAgainIds = fc.reviewAgainIds.filter(id => id !== card.id);

      if (fc.mode === "trial") {
        fc.trialScore.known++;
        if (fc.currentIndex < fc.deck.length - 1) {
          fc.currentIndex++;
          fc.isFlipped = false;
        } else {
          fc.trialCompleted = true;
        }
      } else {
        if (fc.deck.length > 1) {
          fc.deck.splice(fc.currentIndex, 1);
          if (fc.currentIndex >= fc.deck.length) fc.currentIndex = 0;
          fc.isFlipped = false;
        } else {
          fc.isFlipped = false;
        }
      }
      render();
    };

    window.markFlashcardReviewAgain = () => {
      const fc = state.flashcardsState;
      const card = fc.deck[fc.currentIndex];
      if (!card) return;
      if (!fc.reviewAgainIds.includes(card.id)) {
        fc.reviewAgainIds.push(card.id);
      }
      fc.masteredIds = fc.masteredIds.filter(id => id !== card.id);

      if (fc.mode === "trial") {
        fc.trialScore.missed++;
        if (!fc.trialScore.missedCards.some(c => c.id === card.id)) {
          fc.trialScore.missedCards.push(card);
        }
        if (fc.currentIndex < fc.deck.length - 1) {
          fc.currentIndex++;
          fc.isFlipped = false;
        } else {
          fc.trialCompleted = true;
        }
      } else {
        const currentCard = fc.deck.splice(fc.currentIndex, 1)[0];
        const reinsertAt = Math.min(fc.deck.length, fc.currentIndex + 3);
        fc.deck.splice(reinsertAt, 0, currentCard);
        if (fc.currentIndex >= fc.deck.length) fc.currentIndex = 0;
        fc.isFlipped = false;
      }
      render();
    };

    window.startFlashcardTrial = () => {
      const fc = state.flashcardsState;
      fc.mode = "trial";
      fc.trialCompleted = false;
      fc.trialScore = { known: 0, missed: 0, missedCards: [] };
      const shuffled = [...DERMATOME_MYOTOME_DECK].sort(() => Math.random() - 0.5);
      fc.deck = shuffled.slice(0, 20);
      fc.currentIndex = 0;
      fc.isFlipped = false;
      render();
    };

    window.resetStudyMastery = () => {
      const fc = state.flashcardsState;
      fc.masteredIds = [];
      fc.reviewAgainIds = [];
      fc.mode = "study";
      fc.trialCompleted = false;
      rebuildStudyDeck(false);
      render();
    };

    window.addEventListener("keydown", (e) => {
      if (state.view !== "flashcards") return;
      if (e.target && (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA")) return;
      if (e.code === "Space") {
        e.preventDefault();
        window.flipFlashcard();
      } else if (e.code === "ArrowRight") {
        window.nextFlashcard();
      } else if (e.code === "ArrowLeft") {
        window.prevFlashcard();
      }
    });

    window.openTerm = (termId) => {
      state.view = "term";
      state.activeTermId = termId;
      state.activeSubjectId = null;
      state.activeExam = null;
      state.mountedHtmlExamId = null;
      state.focusMode = false;
      applyFocusModeUI();
      applyMood(state.themeMode === "dark" ? "mood-hub-dark" : "mood-hub-light", state.themeMode === "dark");
      render();
    };

    window.openSubject = (subjectId) => {
      const sub = SUBJECT_CONFIG[subjectId];
      if (!sub) return;
      state.view = "subject";
      state.activeSubjectId = subjectId;
      state.activeExam = null;
      state.mountedHtmlExamId = null;
      state.focusMode = false;
      applyFocusModeUI();
      if (state.themeMode === "light" && sub.id === "eval") {
        applyMood("mood-eval", false);
      } else if (state.themeMode === "dark") {
        applyMood(sub.moodClass, true);
      } else {
        applyMood(sub.moodClass, sub.isDark);
      }
      render();
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    window.goBackStep = () => {
      if (state.view === "results") {
        state.view = "exam";
        applyFocusModeUI();
        render();
      } else if (state.view === "flashcards") {
        openSubject("electro");
      } else if (state.view === "exam") {
        state.mountedHtmlExamId = null;
        state.focusMode = false;
        applyFocusModeUI();
        if (state.activeSubjectId) {
          openSubject(state.activeSubjectId);
        } else {
          openTerm(state.activeTermId || "second_term1");
        }
      } else if (state.view === "subject") {
        openTerm(state.activeTermId || "second_term1");
      } else if (state.view === "term") {
        goHome();
      }
    };

    window.launchEmbeddedExam = async (examId) => {
      const exam = state.cloudExams.find(e => e.id === examId);
      if (!exam) return;

      let resolvedHtml = exam.customHtml || payloadMemoryCache.get(examId) || "";
      if (exam.examMode === "html" && !resolvedHtml && db) {
        const pathId = exam._pathAppId || STORAGE_APP_ID;
        try {
          const payloadPromise = getDoc(doc(db, "artifacts", pathId, "public", "data", "exam_payloads", examId));
          const timeoutPromise = new Promise(resolve => setTimeout(() => resolve(null), 400));
          const quickSnap = await Promise.race([payloadPromise, timeoutPromise]);

          if (quickSnap && quickSnap.exists && quickSnap.exists() && quickSnap.data().customHtml) {
            resolvedHtml = quickSnap.data().customHtml;
            payloadMemoryCache.set(examId, resolvedHtml);
          } else {
            state.view = "exam";
            state.mountedHtmlExamId = null;
            state.activeExam = { ...exam, _loadingPayload: true };
            render();

            const payloadSnap = quickSnap || await payloadPromise;
            if (payloadSnap && payloadSnap.exists && payloadSnap.exists() && payloadSnap.data().customHtml) {
              resolvedHtml = payloadSnap.data().customHtml;
            } else {
              const legacySnap = await getDoc(doc(db, "artifacts", pathId, "public", "data", "exams", examId));
              if (legacySnap.exists() && legacySnap.data().customHtml) {
                resolvedHtml = legacySnap.data().customHtml;
              }
            }
            if (resolvedHtml) {
              payloadMemoryCache.set(examId, resolvedHtml);
            }
          }
        } catch (err) {
          console.error("Error lazy-loading exam payload:", err);
        }
      }

      state.view = "exam";
      state.mountedHtmlExamId = null;
      state.focusMode = false;
      applyFocusModeUI();
      state.activeExam = { ...exam, customHtml: resolvedHtml, _loadingPayload: false };
      state.currentQIndex = 0;
      state.answers = {};
      state.reviewFilter = "all";
      state.tutorMessages = [
        {
          sender: "doctor",
          text: `أهلاً بيك يا دكتور في امتحان "${exam.title}". خد وقتك بالكامل مفيش تايمر، وبعد ما تخلص هراجع معاك كل غلطة بالتفصيل من سلايدات المحاضرة!`
        }
      ];
      render();
    };

    window.selectOption = (optIndex) => {
      const idx = state.currentQIndex;
      if (state.answers[idx]?.submitted) return;
      state.answers[idx] = { selected: optIndex, submitted: false };
      render();
    };

    window.submitCurrentQuestion = () => {
      const idx = state.currentQIndex;
      if (state.answers[idx]?.selected === undefined) {
        const warnEl = document.getElementById("jsonSelectWarning");
        if (warnEl) {
          warnEl.classList.remove("hidden");
          setTimeout(() => warnEl.classList.add("hidden"), 3000);
        }
        return;
      }
      state.answers[idx].submitted = true;
      render();
    };

    window.jumpToQuestion = (idx) => {
      state.currentQIndex = idx;
      render();
    };

    window.finishExam = () => {
      state.view = "results";
      state.focusMode = false;
      applyFocusModeUI();
      render();
    };

    window.setReviewFilter = (filter) => {
      state.reviewFilter = filter;
      render();
    };

    function pdfEsc(v) {
      return String(v === undefined || v === null ? "" : v)
        .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    const REPORT_CSS = `
      #rptRoot { font-family:'Cairo','Segoe UI',Tahoma,sans-serif; color:#0f172a; font-size:14px; line-height:1.65; width:640px; background:#fff; direction:rtl; text-align:right; }
      #rptRoot * { box-sizing:border-box; }
      #rptRoot .rpt-block { padding:3px 0; background:#fff; }
      #rptRoot h1 { font-size:21px; margin:0; font-weight:800; }
      #rptRoot h2 { font-size:17px; margin:10px 0 4px; padding-bottom:4px; border-bottom:2px solid #047857; color:#065f46; font-weight:800; }
      #rptRoot .head { border-bottom:3px solid #047857; padding-bottom:8px; }
      #rptRoot .muted { color:#475569; font-size:12px; }
      #rptRoot .score { margin-top:8px; background:#ecfdf5; border:1px solid #10b981; border-radius:8px; padding:7px 12px; font-weight:700; }
      #rptRoot .qbox { border:1px solid #94a3b8; border-radius:8px; padding:8px 11px; }
      #rptRoot .qmeta { font-size:11.5px; color:#475569; font-weight:700; unicode-bidi:plaintext; }
      #rptRoot .qtext, #rptRoot .bad, #rptRoot .good, #rptRoot .tx { unicode-bidi:plaintext; text-align:start; overflow-wrap:anywhere; }
      #rptRoot .qtext { font-weight:700; margin:2px 0 4px; }
      #rptRoot .bad { color:#be123c; font-weight:700; }
      #rptRoot .good { color:#047857; font-weight:700; }
      #rptRoot .why { margin-top:4px; background:#f8fafc; border-radius:6px; padding:4px 8px; }
      #rptRoot .why b { display:block; font-size:12px; color:#334155; }
      #rptRoot .lec { border:1px solid #6ee7b7; background:#f0fdf4; border-radius:8px; padding:6px 11px; }
      #rptRoot .lech { font-weight:800; color:#065f46; unicode-bidi:plaintext; text-align:start; }
      #rptRoot .z { border-bottom:1px solid #cbd5e1; padding:4px 2px; display:flex; gap:8px; }
      #rptRoot .z b { color:#065f46; white-space:nowrap; direction:ltr; }
      #rptRoot .z .tx { flex:1; }
      #rptRoot.compact { font-size:12.5px; line-height:1.5; }
      #rptRoot.compact .qbox { padding:5px 9px; }
      #rptRoot.compact .why { margin-top:2px; padding:2px 7px; }
    `;

    const ANALYSIS_API_URL = "https://physio-analysis.3marking010.workers.dev";
    const PDF_MAX_PAGES = 15;

    function buildAnalysisPayload(data) {
      const exam = state.activeExam;
      const clip = (t, n) => String(t || "").slice(0, n);
      return {
        examTitle: clip(exam.title, 150),
        subject: clip((SUBJECT_CONFIG[exam.subjectId] || {}).name, 80),
        questions: data.questions.map((q, idx) => {
          const st = data.answers[idx];
          const answered = st && st.selected !== undefined;
          const isCorrect = !!(answered && st.selected === q.correctIndex);
          return {
            n: idx + 1,
            topic: clip(q.topic, 120),
            lecture: clip(q.lecture, 80),
            slide: clip(q.slide, 80),
            question: clip(q.question, 600),
            options: (q.options || []).map(o => clip(o, 250)),
            studentAnswer: answered ? clip(q.options[st.selected], 250) : null,
            correctAnswer: clip(q.options[q.correctIndex], 250),
            isCorrect,
            reference: isCorrect ? "" : clip([q.enExplanation, q.arExplanation, q.takeaway].filter(Boolean).join(" | "), 900)
          };
        })
      };
    }

    async function fetchAiAnalysis(payload) {
      if (!ANALYSIS_API_URL) return null;
      const ctrl = new AbortController();
      const timer = setTimeout(() => ctrl.abort(), 60000);
      try {
        const r = await fetch(ANALYSIS_API_URL, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload),
          signal: ctrl.signal
        });
        if (!r.ok) throw new Error("HTTP " + r.status);
        const data = await r.json();
        if (!data || !Array.isArray(data.mistakes)) throw new Error("Unexpected response");
        return data;
      } catch (e) {
        console.warn("AI analysis unavailable, using built-in analysis:", e);
        return null;
      } finally {
        clearTimeout(timer);
      }
    }

    function buildReportParts(data, ai, maxChars = Infinity) {
      const exam = state.activeExam;
      const sub = SUBJECT_CONFIG[exam.subjectId] || {};
      const total = data.questions.length;
      const cut = (t, n = maxChars) => {
        const s = String(t || "").trim();
        return s.length > n ? s.slice(0, n).replace(/\s+\S*$/, "") + "…" : s;
      };
      let correct = 0, skipped = 0;
      const wrongList = [];
      data.questions.forEach((q, idx) => {
        const st = data.answers[idx];
        if (!st || st.selected === undefined) { skipped++; return; }
        if (st.selected === q.correctIndex) { correct++; return; }
        const aiM = ai && Array.isArray(ai.mistakes) ? ai.mistakes.find(m => Number(m.index) === idx + 1) : null;
        wrongList.push({ q, n: q.number || idx + 1, pickedIdx: st.selected, aiM: aiM || {} });
      });
      const pct = total ? Math.round((correct / total) * 100) : 0;
      const siteName = pdfEsc(state.siteTitle || "Physio Matics");
      const where = q => [q.lecture, q.slide].filter(Boolean).join(" • ");
      const blocks = [];

      blocks.push({ html: `
        <div class="head"><h1>${siteName} — مراجعة أخطائك</h1>
          <div class="tx">${pdfEsc(exam.title)}${sub.name ? " • " + pdfEsc(sub.name) : ""}</div>
          <div class="muted">${pdfEsc(new Date().toLocaleString("ar-EG"))}</div></div>
        <div class="score">النتيجة: ${correct} من ${total} (${pct}%) — غلط: ${wrongList.length}${skipped ? ` — من غير إجابة: ${skipped}` : ""}</div>` });

      if (!wrongList.length) {
        blocks.push({ html: `<div class="score">${skipped ? "مفيش إجابات غلط في الأسئلة اللي جاوبتها." : "🎉 كل إجاباتك صحيحة، مفيش أخطاء تراجعها."}</div>` });
        return { title: exam.title, blocks };
      }

      blocks.push({ keepNext: true, html: `<h2>❌ أولاً: إجاباتك الغلط وشرحها (${wrongList.length})</h2>` });
      wrongList.forEach(({ q, n, pickedIdx, aiM }) => {
        const notes = Array.isArray(q.optionNotes) ? q.optionNotes : [];
        const explain = q.arExplanation || q.enExplanation || "";
        const whyWrong = aiM.whyWrong || notes[pickedIdx] || "";
        const whyRight = aiM.whyCorrect || notes[q.correctIndex] || explain;
        if (!maxChars) {
          blocks.push({ html: `<div class="z"><b>Q${n}</b><div class="tx">${pdfEsc(cut(q.question, 70))} — ✅ ${pdfEsc(cut(q.options[q.correctIndex], 60))}</div></div>` });
          return;
        }
        blocks.push({ html: `
          <div class="qbox">
            <div class="qmeta">Q${n}${q.topic ? " • " + pdfEsc(q.topic) : ""}${where(q) ? " • 📍 " + pdfEsc(where(q)) : ""}</div>
            <div class="qtext">${pdfEsc(q.question)}</div>
            <div class="bad">❌ إجابتك: ${pdfEsc(q.options[pickedIdx])}</div>
            ${whyWrong ? `<div class="why"><b>ليه غلط؟</b><div class="tx">${pdfEsc(cut(whyWrong))}</div></div>` : ""}
            <div class="good">✅ الصح: ${pdfEsc(q.options[q.correctIndex])}</div>
            ${whyRight ? `<div class="why"><b>الشرح</b><div class="tx">${pdfEsc(cut(whyRight))}</div></div>` : ""}
          </div>` });
      });

      blocks.push({ keepNext: true, html: `<h2>🎯 ثانياً: محتاج تذاكر إيه من السلايدات</h2>` });
      const byLec = {};
      wrongList.forEach(({ q, n }) => {
        const lec = q.lecture || "المحاضرة";
        const key = (q.slide || "") + "||" + (q.topic || "");
        const group = byLec[lec] || (byLec[lec] = { count: 0, items: {} });
        group.count++;
        (group.items[key] || (group.items[key] = { slide: q.slide, topic: q.topic, nums: [] })).nums.push(n);
      });
      Object.keys(byLec).sort((x, y) => byLec[y].count - byLec[x].count).forEach(lec => {
        const rows = Object.values(byLec[lec].items).map(t =>
          `<div class="tx">• ${pdfEsc([t.slide, t.topic].filter(Boolean).join(" — ") || "راجع فكرة الأسئلة دي")} (${t.nums.map(n => "Q" + n).join("، ")})</div>`);
        for (let i = 0; i < rows.length; i += 12) {
          blocks.push({ html: `<div class="lec"><div class="lech">📖 ${pdfEsc(lec)}${i ? " (تابع)" : ` — ${byLec[lec].count} غلط`}</div>${rows.slice(i, i + 12).join("")}</div>` });
        }
      });

      if (!maxChars) return { title: exam.title, blocks };

      blocks.push({ keepNext: true, html: `<h2>🫒 ثالثاً: الزتونة</h2>` });
      const seen = new Set();
      wrongList.forEach(({ q, n, aiM }) => {
        const explain = String(q.arExplanation || q.enExplanation || "");
        const firstSentence = explain.split(/(?<=[.!؟?])\s+/)[0];
        const gist = q.takeaway || aiM.tip || firstSentence || `${q.question} ← ${q.options[q.correctIndex]}`;
        if (seen.has(gist)) return;
        seen.add(gist);
        blocks.push({ html: `<div class="z"><b>Q${n}</b><div class="tx">${pdfEsc(cut(gist, Math.min(maxChars, 260)))}</div></div>` });
      });

      return { title: exam.title, blocks };
    }

    function paginateBlocks(heights, blocks, pageH) {
      const pages = [[]];
      let y = 0;
      heights.forEach((h, i) => {
        const need = h + (blocks[i].keepNext ? (heights[i + 1] || 0) : 0);
        if (y > 0 && y + need > pageH) { pages.push([]); y = 0; }
        const height = Math.min(h, pageH);
        pages[pages.length - 1].push({ i, y, h: height, full: h });
        y += height;
      });
      return pages;
    }

    function layoutReport(root, data, ai) {
      const M = 28, cw = 595.28 - 2 * M, contentH = 841.89 - 2 * M - 14;
      const levels = [
        { width: 640, max: Infinity, compact: false },
        { width: 640, max: Infinity, compact: true },
        { width: 680, max: 450, compact: true },
        { width: 720, max: 280, compact: true },
        { width: 760, max: 170, compact: true },
        { width: 800, max: 90, compact: true },
        { width: 860, max: 45, compact: true },
        { width: 760, max: 0, compact: true }
      ];
      let result;
      for (const lv of levels) {
        const parts = buildReportParts(data, ai, lv.max);
        root.style.width = lv.width + "px";
        root.className = lv.compact ? "compact" : "";
        root.innerHTML = `<style>${REPORT_CSS}</style>` + parts.blocks.map(b => `<div class="rpt-block">${b.html}</div>`).join("");
        const els = Array.from(root.querySelectorAll(".rpt-block"));
        const heights = els.map(e => e.getBoundingClientRect().height);
        const pages = paginateBlocks(heights, parts.blocks, contentH * lv.width / cw);
        result = { parts, els, pages, width: lv.width, M, cw };
        if (pages.length <= PDF_MAX_PAGES) break;
      }
      return result;
    }

    const _pdfScriptPromises = {};
    function loadScriptOnce(url) {
      if (!_pdfScriptPromises[url]) {
        _pdfScriptPromises[url] = new Promise((resolve, reject) => {
          const el = document.createElement("script");
          el.src = url;
          el.onload = resolve;
          el.onerror = () => { delete _pdfScriptPromises[url]; reject(new Error("Failed to load " + url)); };
          document.head.appendChild(el);
        });
      }
      return _pdfScriptPromises[url];
    }

    window.addEventListener("message", (ev) => {
      const frame = document.getElementById("customExamFrame");
      if (!frame || ev.source !== frame.contentWindow || !ev.data || ev.data.type !== "PM_STATUS") return;
      const btn = document.getElementById("examPdfBtn");
      if (btn) btn.classList.toggle("hidden", !ev.data.finished);
    });

    function requestFrameResults(frame) {
      return new Promise((resolve) => {
        const id = String(Date.now());
        const done = (v) => { clearTimeout(timer); window.removeEventListener("message", onMsg); resolve(v); };
        const timer = setTimeout(() => done(null), 8000);
        function onMsg(ev) {
          if (ev.source !== frame.contentWindow || !ev.data || ev.data.type !== "PM_RESULTS" || ev.data.id !== id) return;
          done(ev.data.data);
        }
        window.addEventListener("message", onMsg);
        frame.contentWindow.postMessage({ type: "PM_GET_RESULTS", id }, "*");
      });
    }

    window.downloadExamFramePdf = async () => {
      const frame = document.getElementById("customExamFrame");
      if (!frame || !frame.contentWindow || window.__pdfBusy) return;
      const data = await requestFrameResults(frame);
      if (!data || !data.questions.length) {
        return;
      }
      await generateReportPdf(data);
    };

    window.downloadResultsPdf = async () => {
      const exam = state.activeExam;
      if (!exam || !Array.isArray(exam.questions)) return;
      await generateReportPdf({ questions: exam.questions, answers: state.answers });
    };

    async function generateReportPdf(data) {
      if (window.__pdfBusy) return;
      window.__pdfBusy = true;

      const overlay = document.createElement("div");
      overlay.style.cssText = "position:fixed;inset:0;z-index:99999;background:#0f172a;color:#fff;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px;font-family:Cairo,Tahoma,sans-serif;font-size:16px;font-weight:700;";
      overlay.innerHTML = '<div><div id="pdfStage">🧠 بيحلل إجاباتك...</div><small id="pdfProgress" style="opacity:.7;font-weight:400"></small></div>';
      document.body.appendChild(overlay);
      const stage = (t) => { const el = document.getElementById("pdfStage"); if (el) el.textContent = t; };
      const prog = (t) => { const el = document.getElementById("pdfProgress"); if (el) el.textContent = t; };
      let root = null;

      try {
        const wrongExists = data.questions.some((q, i) => data.answers[i] && data.answers[i].selected !== undefined && data.answers[i].selected !== q.correctIndex);
        const ai = wrongExists ? await fetchAiAnalysis(buildAnalysisPayload(data)) : null;

        stage("📄 بيجهز ملف الـ PDF...");
        await Promise.all([
          loadScriptOnce("https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"),
          loadScriptOnce("https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js")
        ]);

        await new Promise(res => {
          if (document.getElementById("rptFontLink")) return res();
          const l = document.createElement("link");
          l.id = "rptFontLink"; l.rel = "stylesheet";
          l.href = "https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap";
          l.onload = res; l.onerror = res;
          document.head.appendChild(l);
          setTimeout(res, 2500);
        });
        try {
          await Promise.race([
            Promise.all([document.fonts.load("400 14px Cairo", "ابج"), document.fonts.load("700 14px Cairo", "ابج")]),
            new Promise(r => setTimeout(r, 2500))
          ]);
        } catch (e) {}

        root = document.createElement("div");
        root.id = "rptRoot";
        root.setAttribute("dir", "rtl");
        root.setAttribute("lang", "ar");
        root.style.cssText = "position:absolute;left:0;top:0;z-index:99998;";
        document.body.appendChild(root);

        const { parts, els, pages, width, M, cw } = layoutReport(root, data, ai);
        const { jsPDF } = window.jspdf;
        const pdf = new jsPDF({ unit: "pt", format: "a4", compress: true });
        const k = cw / width;
        const total = Math.min(pages.length, PDF_MAX_PAGES);

        for (let p = 0; p < total; p++) {
          if (p) pdf.addPage();
          prog("صفحة " + (p + 1) + " / " + total);
          for (const it of pages[p]) {
            const canvas = await window.html2canvas(els[it.i], { scale: 3.5, backgroundColor: "#ffffff", useCORS: true, logging: false });
            if (!canvas.width || !canvas.height) continue;
            const fit = Math.min(1, it.h / it.full);
            pdf.addImage(canvas.toDataURL("image/png"), "PNG", M + (cw * (1 - fit)) / 2, M + it.y * k, cw * fit, it.full * k * fit, undefined, "FAST");
            canvas.width = canvas.height = 0;
            await new Promise(r => setTimeout(r, 0));
          }
          pdf.setFontSize(9);
          pdf.setTextColor(100);
          pdf.text((p + 1) + " / " + total, 297.64, 841.89 - 16, { align: "center" });
        }

        const safeName = String(parts.title || "exam").replace(/[\\/:*?"<>|]+/g, "_").trim() || "exam";
        pdf.save(safeName + " - مراجعة الأخطاء.pdf");
      } catch (err) {
        console.error("PDF generation failed:", err);
      } finally {
        if (root) root.remove();
        overlay.remove();
        window.__pdfBusy = false;
      }
    }

    window.askDoctorTutor = () => {
      const input = document.getElementById("tutorInput");
      if (!input) return;
      const qText = input.value.trim();
      if (!qText) return;
      state.tutorMessages.push({ sender: "student", text: qText });
      input.value = "";

      const exam = state.activeExam;
      const lowerQ = qText.toLowerCase();
      const matchedQ = Array.isArray(exam?.questions)
        ? exam.questions.find(q => {
            const topicMatch = q.topic && lowerQ.includes(String(q.topic).toLowerCase());
            const wordMatch = q.question && String(q.question).toLowerCase().split(/\s+/).some(w => w.length > 4 && lowerQ.includes(w));
            return topicMatch || wordMatch;
          })
        : null;

      let reply = "";
      if (matchedQ) {
        const locText = [matchedQ.lecture, matchedQ.slide].filter(Boolean).join(" • ") || "المحاضرة";
        reply = `بص يا دكتور بناءً على **${locText}** في نقطة **${matchedQ.topic || "الموضوع"}**:\n${matchedQ.arExplanation || matchedQ.enExplanation || ""}\n\nالخلاصة: ${matchedQ.takeaway || matchedQ.options?.[matchedQ.correctIndex] || ""}`;
      } else {
        reply = "المعلومة دي مش موجودة بشكل واضح في ملفات المحاضرة المرفوعة لهذا الامتحان، ومش هضيف معلومة من خارج المنهج. اسألني في أي نقطة من أسئلة الامتحان وهشرحهالك من السلايد بتاعتها فوراً!";
      }
      state.tutorMessages.push({ sender: "doctor", text: reply });
      render();
    };

    let adminUnlocked = false;
    let adminExamMode = "json";

    function showAdminBanner(msg, isError = false) {
      const banner = document.getElementById("adminActionBanner");
      if (!banner) return;
      banner.textContent = msg;
      banner.className = isError
        ? "p-3 rounded-xl text-xs font-bold ar bg-rose-950/90 text-rose-300 border border-rose-500/50"
        : "p-3 rounded-xl text-xs font-bold ar bg-emerald-950/90 text-emerald-300 border border-emerald-500/50";
      banner.classList.remove("hidden");
      setTimeout(() => banner.classList.add("hidden"), 5000);
    }

    window.switchAdminTab = (tab) => {
      const isAdd = tab === "add";
      const isManage = tab === "manage";
      const isCategories = tab === "categories";
      const isSettings = tab === "settings";
      document.getElementById("adminPanelAdd").classList.toggle("hidden", !isAdd);
      document.getElementById("adminPanelManage").classList.toggle("hidden", !isManage);
      document.getElementById("adminPanelCategories").classList.toggle("hidden", !isCategories);
      document.getElementById("adminPanelSettings").classList.toggle("hidden", !isSettings);

      document.getElementById("tabAdminAdd").className = isAdd
        ? "py-2 rounded-xl text-xs font-extrabold bg-amber-500 text-slate-950 transition"
        : "py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition";
      document.getElementById("tabAdminManage").className = isManage
        ? "py-2 rounded-xl text-xs font-extrabold bg-rose-600 text-white transition"
        : "py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition";
      document.getElementById("tabAdminCategories").className = isCategories
        ? "py-2 rounded-xl text-xs font-extrabold bg-purple-600 text-white transition"
        : "py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition";
      document.getElementById("tabAdminSettings").className = isSettings
        ? "py-2 rounded-xl text-xs font-extrabold bg-cyan-500 text-slate-950 transition"
        : "py-2 rounded-xl text-xs font-extrabold text-slate-300 hover:text-white transition";

      if (isManage) renderAdminPublishedList();
      if (isCategories) renderAdminCategoriesEditor();
      if (isSettings) {
        const siteInput = document.getElementById("adminSiteNameInput");
        if (siteInput) siteInput.value = state.siteTitle;
      }
    };

    window.renderAdminCategoriesEditor = () => {
      const subSelect = document.getElementById("adminCatRenameSubjectSelect");
      const listEl = document.getElementById("adminCategoriesEditorList");
      if (!subSelect || !listEl) return;
      const subId = subSelect.value;
      const sub = SUBJECT_CONFIG[subId];
      if (!sub) return;

      listEl.innerHTML = sub.categories.map(cat => {
        const currentTitle = getCategoryDisplayTitle(subId, cat);
        const isCustomized = Boolean(state.customCategoryTitles[`${subId}__${cat.id}`]);
        return `
          <div class="p-3 rounded-2xl bg-slate-900 border border-slate-700 space-y-2">
            <div class="flex items-center justify-between text-[11px] text-slate-400">
              <span>الاسم الافتراضي: <strong class="text-slate-300">${cat.arTitle}</strong></span>
              ${isCustomized ? `<span class="text-purple-400 font-bold">✨ اسم معدّل</span>` : `<span>افتراضي</span>`}
            </div>
            <div class="flex items-center gap-2">
              <input id="catTitleInput_${subId}_${cat.id}" type="text" value="${currentTitle.replace(/"/g, '&quot;')}" class="flex-1 px-3 py-2 rounded-xl bg-slate-950 border border-slate-600 text-xs text-white font-bold ar" />
              <button onclick="saveCategoryCustomTitle('${subId}', '${cat.id}')" class="px-3.5 py-2 rounded-xl bg-purple-600 hover:bg-purple-500 text-white text-xs font-extrabold shrink-0">
                💾 حفظ
              </button>
              ${isCustomized ? `
                <button onclick="resetCategoryCustomTitle('${subId}', '${cat.id}')" title="استعادة الاسم الافتراضي" class="px-2.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-bold shrink-0">
                  ↺
                </button>
              ` : ""}
            </div>
          </div>
        `;
      }).join("");
    };

    window.saveCategoryCustomTitle = async (subjectId, categoryId) => {
      const inputEl = document.getElementById(`catTitleInput_${subjectId}_${categoryId}`);
      if (!inputEl) return;
      const newTitle = inputEl.value.trim();
      if (!newTitle) {
        showAdminBanner("❌ من فضلك اكتب اسم الخانة أولاً!", true);
        return;
      }

      const key = `${subjectId}__${categoryId}`;
      state.customCategoryTitles[key] = newTitle;
      try {
        localStorage.setItem(CACHE_KEY_CAT_TITLES, JSON.stringify(state.customCategoryTitles));
      } catch (e) {}

      updateAdminCategoryOptions();
      renderAdminPublishedList();
      renderAdminCategoriesEditor();
      safeRender();

      if (db) {
        try {
          await setDoc(doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "site_settings", "config"), {
            customCategoryTitles: state.customCategoryTitles,
            updatedAt: new Date().toISOString()
          }, { merge: true });
          showAdminBanner(`✅ تم تغيير اسم الخانة إلى "${newTitle}" وتحديثه عند كل الطلاب!`);
        } catch (e) {
          showAdminBanner("✅ تم الحفظ محلياً (ملاحظة السحابة: " + e.message + ")");
        }
      }
    };

    window.resetCategoryCustomTitle = async (subjectId, categoryId) => {
      const key = `${subjectId}__${categoryId}`;
      delete state.customCategoryTitles[key];
      try {
        localStorage.setItem(CACHE_KEY_CAT_TITLES, JSON.stringify(state.customCategoryTitles));
      } catch (e) {}

      updateAdminCategoryOptions();
      renderAdminPublishedList();
      renderAdminCategoriesEditor();
      safeRender();

      if (db) {
        try {
          await setDoc(doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "site_settings", "config"), {
            customCategoryTitles: state.customCategoryTitles,
            updatedAt: new Date().toISOString()
          }, { merge: true });
          showAdminBanner("✅ تم استعادة الاسم الافتراضي للخانة!");
        } catch (e) {}
      }
    };

    window.saveSiteSettings = async () => {
      const newTitle = document.getElementById("adminSiteNameInput").value.trim();
      if (!newTitle) {
        showAdminBanner("❌ من فضلك اكتب اسم الموقع أولاً!", true);
        return;
      }
      state.siteTitle = newTitle;
      localStorage.setItem("therapystation_sitename", newTitle);
      updateSiteTitleUI();
      safeRender();
      if (db) {
        try {
          await setDoc(doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "site_settings", "config"), {
            siteTitle: newTitle,
            updatedAt: new Date().toISOString()
          }, { merge: true });
          showAdminBanner(`✅ تم تغيير اسم الموقع إلى "${newTitle}" عند كل الطلاب بنجاح!`);
        } catch (e) {
          showAdminBanner("✅ تم الحفظ محلياً (ملاحظة السحابة: " + e.message + ")");
        }
      }
    };

    window.updateAdminPassword = async () => {
      const newPass = document.getElementById("adminNewPassInput").value.trim();
      const confirmPass = document.getElementById("adminConfirmPassInput").value.trim();
      if (!newPass || newPass.length < 8) {
        showAdminBanner("❌ الباسورد الجديد يجب أن يكون 8 أحرف/أرقام على الأقل!", true);
        return;
      }
      if (newPass !== confirmPass) {
        showAdminBanner("❌ الباسورد غير متطابق في الخانتين!", true);
        return;
      }
      if (!auth || !auth.currentUser) {
        showAdminBanner("❌ لازم تسجل دخول الأدمن الأول.", true);
        return;
      }
      try {
        await updatePassword(auth.currentUser, newPass);
        document.getElementById("adminNewPassInput").value = "";
        document.getElementById("adminConfirmPassInput").value = "";
        showAdminBanner("✅ تم تغيير باسورد الأدمن بنجاح!");
      } catch (e) {
        if (e && e.code === "auth/requires-recent-login") {
          showAdminBanner("⚠️ سجّل خروج (Logout) وادخل تاني، وبعدها غيّر الباسورد.", true);
        } else {
          showAdminBanner("❌ تعذر تغيير الباسورد: " + (e.message || e), true);
        }
      }
    };

    window.setAdminExamMode = (mode) => {
      adminExamMode = mode;
      const isJson = mode === "json";
      document.getElementById("jsonInputBox").classList.toggle("hidden", !isJson);
      document.getElementById("htmlInputBox").classList.toggle("hidden", isJson);
      document.getElementById("modeJsonBtn").className = isJson
        ? "py-2 px-3 rounded-xl text-xs font-extrabold bg-emerald-600 text-white border border-emerald-400"
        : "py-2 px-3 rounded-xl text-xs font-extrabold bg-slate-800 text-slate-300 border border-slate-700";
      document.getElementById("modeHtmlBtn").className = !isJson
        ? "py-2 px-3 rounded-xl text-xs font-extrabold bg-sky-600 text-white border border-sky-400"
        : "py-2 px-3 rounded-xl text-xs font-extrabold bg-slate-800 text-slate-300 border border-slate-700";
    };

    window.handleHtmlFileUpload = (event) => {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        const text = e.target.result || "";
        document.getElementById("adminHtmlInput").value = text;
        const statusEl = document.getElementById("htmlFileStatus");
        if (statusEl) {
          statusEl.textContent = `✅ تم تحميل الملف بنجاح: ${file.name} (${Math.round(text.length / 1024)} KB)`;
          statusEl.classList.remove("hidden");
        }
        const titleInput = document.getElementById("adminExamTitle");
        if (titleInput && !titleInput.value.trim()) {
          titleInput.value = file.name.replace(/\.[^/.]+$/, "");
        }
      };
      reader.readAsText(file);
    };

    window.openAdminModal = () => {
      document.getElementById("adminModal").classList.remove("hidden");
      if (adminUnlocked) {
        document.getElementById("adminLockBox").classList.add("hidden");
        document.getElementById("adminFormBox").classList.remove("hidden");
        updateAdminCategoryOptions();
        renderAdminPublishedList();
        renderAdminCategoriesEditor();
      } else {
        setTimeout(() => document.getElementById("adminPinInput")?.focus(), 50);
      }
    };

    window.closeAdminModal = () => {
      document.getElementById("adminModal").classList.add("hidden");
    };

    function showAdminPanelUnlocked() {
      adminUnlocked = true;
      const pinInput = document.getElementById("adminPinInput");
      if (pinInput) pinInput.value = "";
      document.getElementById("adminPinError").classList.add("hidden");
      document.getElementById("adminLockBox").classList.add("hidden");
      document.getElementById("adminFormBox").classList.remove("hidden");
      updateAdminCategoryOptions();
      renderAdminPublishedList();
      renderAdminCategoriesEditor();
    }

    window.unlockAdmin = async () => {
      const email = (document.getElementById("adminEmailInput")?.value || "").trim();
      const pin = document.getElementById("adminPinInput")?.value || "";
      const errEl = document.getElementById("adminPinError");
      if (!email || !pin) return;
      if (!auth) {
        errEl.textContent = "❌ Firebase Auth not available.";
        errEl.classList.remove("hidden");
        return;
      }
      try {
        const cred = await signInWithEmailAndPassword(auth, email, pin);
        const ADMIN_EMAILS = ["menna@gmail.com", "3marking5651@gmail.com", "abdoadmin@gmail.com"];
        const signedEmail = String((cred.user && cred.user.email) || "").toLowerCase();
        if (!ADMIN_EMAILS.includes(signedEmail)) {
          await signOut(auth);
          errEl.textContent = "❌ This account is not an admin.";
          errEl.classList.remove("hidden");
          return;
        }
        showAdminPanelUnlocked();
      } catch (e) {
        errEl.textContent = "❌ Incorrect email or password.";
        errEl.classList.remove("hidden");
      }
    };

    window.logoutAdmin = async () => {
      try { if (auth) await signOut(auth); } catch (e) {}
      adminUnlocked = false;
      document.getElementById("adminFormBox").classList.add("hidden");
      document.getElementById("adminLockBox").classList.remove("hidden");
    };

    if (auth) {
      onAuthStateChanged(auth, (user) => {
        if (user && !adminUnlocked) adminUnlocked = true;
        if (!user) adminUnlocked = false;
      });
    }

    window.updateAdminCategoryOptions = () => {
      const subSelect = document.getElementById("adminSubjectSelect");
      const catSelect = document.getElementById("adminCategorySelect");
      if (!subSelect || !catSelect) return;
      const subId = subSelect.value;
      const sub = SUBJECT_CONFIG[subId];
      if (!sub) return;
      catSelect.innerHTML = sub.categories
        .map(c => `<option value="${c.id}">${getCategoryDisplayTitle(subId, c)}</option>`)
        .join("");
    };

    window.moveCloudExamCategory = async (examId, pathAppId, newCatId) => {
      if (!db || !newCatId) return;
      try {
        await updateDoc(doc(db, "artifacts", pathAppId || STORAGE_APP_ID, "public", "data", "exams", examId), {
          categoryId: newCatId
        });
        const target = state.cloudExams.find(e => e.id === examId);
        if (target) target.categoryId = newCatId;
        saveExamsToLocalCache(state.cloudExams, null);
        await bumpCloudSyncVersion();
        safeRender();
        showAdminBanner("✅ تم نقل الامتحان للخانة الجديدة بنجاح!");
      } catch (e) {
        showAdminBanner("❌ فشل نقل الامتحان: " + e.message, true);
      }
    };

    window.renameCloudExam = async (examId, pathAppId) => {
      const inputEl = document.getElementById(`renameInput_${examId}`);
      if (!db || !inputEl) return;
      const newTitle = inputEl.value.trim();
      if (!newTitle) {
        showAdminBanner("❌ من فضلك اكتب اسم الامتحان الجديد أولاً!", true);
        return;
      }
      try {
        await updateDoc(doc(db, "artifacts", pathAppId || STORAGE_APP_ID, "public", "data", "exams", examId), {
          title: newTitle
        });
        const target = state.cloudExams.find(e => e.id === examId);
        if (target) target.title = newTitle;
        saveExamsToLocalCache(state.cloudExams, null);
        await bumpCloudSyncVersion();
        safeRender();
        showAdminBanner(`✅ تم تغيير اسم الامتحان إلى "${newTitle}" بنجاح!`);
      } catch (e) {
        showAdminBanner("❌ فشل تعديل اسم الامتحان: " + e.message, true);
      }
    };

    window.deleteCloudExam = async (examId, pathAppId) => {
      if (!db) return;
      try {
        const targetAppId = pathAppId || STORAGE_APP_ID;
        await deleteDoc(doc(db, "artifacts", targetAppId, "public", "data", "exams", examId));
        deleteDoc(doc(db, "artifacts", targetAppId, "public", "data", "exam_payloads", examId)).catch(() => {});
        payloadMemoryCache.delete(examId);
        if (runtimeAppId && runtimeAppId !== STORAGE_APP_ID) {
          deleteDoc(doc(db, "artifacts", runtimeAppId, "public", "data", "exams", examId)).catch(() => {});
          deleteDoc(doc(db, "artifacts", runtimeAppId, "public", "data", "exam_payloads", examId)).catch(() => {});
        }
        state.cloudExams = state.cloudExams.filter(e => e.id !== examId);
        saveExamsToLocalCache(state.cloudExams, null);
        await bumpCloudSyncVersion();
        renderAdminPublishedList();
        safeRender();
        showAdminBanner("✅ تم مسح الامتحان نهائياً من السحابة ومن عند كل الطلاب!");
      } catch (e) {
        showAdminBanner("❌ فشل المسح: " + e.message, true);
      }
    };

    window.askDeleteAllExams = () => {
      document.getElementById("confirmDeleteAllBox").classList.remove("hidden");
    };

    window.cancelDeleteAllExams = () => {
      document.getElementById("confirmDeleteAllBox").classList.add("hidden");
    };

    window.executeDeleteAllExams = async () => {
      document.getElementById("confirmDeleteAllBox").classList.add("hidden");
      if (!db || state.cloudExams.length === 0) return;
      try {
        for (const ex of state.cloudExams) {
          const targetAppId = ex._pathAppId || STORAGE_APP_ID;
          await deleteDoc(doc(db, "artifacts", targetAppId, "public", "data", "exams", ex.id));
          deleteDoc(doc(db, "artifacts", targetAppId, "public", "data", "exam_payloads", ex.id)).catch(() => {});
          payloadMemoryCache.delete(ex.id);
        }
        state.cloudExams = [];
        saveExamsToLocalCache([], null);
        await bumpCloudSyncVersion();
        renderAdminPublishedList();
        safeRender();
        showAdminBanner("✅ تم مسح جميع الامتحانات المنشورة بالكامل!");
      } catch (e) {
        showAdminBanner("❌ حدث خطأ أثناء المسح: " + e.message, true);
      }
    };

    function renderAdminPublishedList() {
      const countBadge = document.getElementById("adminManageCount");
      if (countBadge) countBadge.textContent = state.cloudExams.length;

      const listEl = document.getElementById("adminPublishedList");
      if (!listEl) return;
      if (state.cloudExams.length === 0) {
        listEl.innerHTML = `<div class="text-xs text-slate-400 text-center py-6 ar">لا توجد امتحانات منشورة حالياً على السحابة.</div>`;
        return;
      }
      listEl.innerHTML = state.cloudExams.map(ex => {
        const subObj = SUBJECT_CONFIG[ex.subjectId];
        const subLabel = subObj ? subObj.name : ex.subjectId;
        const catChoices = subObj
          ? subObj.categories.map(c => ({ id: c.id, label: getCategoryDisplayTitle(ex.subjectId, c) }))
          : [];
        const normalizedCatId = (ex.categoryId === "lectures_quiz1" || ex.categoryId === "lectures_quiz2")
          ? "lectures"
          : ex.categoryId;

        return `
          <div class="bg-slate-800/90 hover:bg-slate-800 px-3.5 py-3 rounded-2xl border border-slate-700 text-xs space-y-2.5">
            <div class="flex items-center justify-between gap-2">
              <div class="truncate">
                <div class="font-extrabold text-white truncate">${ex.title}</div>
                <div class="text-[11px] text-slate-400 mt-0.5">
                  <span class="text-amber-400 font-bold">${subLabel}</span> • ${ex.examMode === "html" ? "Custom HTML" : (ex.questions?.length || 0) + " Qs"}
                </div>
              </div>
              <button onclick="deleteCloudExam('${ex.id}', '${ex._pathAppId || STORAGE_APP_ID}')" class="px-3 py-1.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold shrink-0 shadow">
                🗑️ مسح
              </button>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-700/70">
              <span class="text-[11px] text-slate-300 font-bold shrink-0 ar">الاسم:</span>
              <input id="renameInput_${ex.id}" type="text" value="${ex.title.replace(/"/g, '&quot;')}" class="flex-1 px-2.5 py-1.5 rounded-xl bg-slate-950 border border-slate-600 text-[11px] text-white font-bold" />
              <button onclick="renameCloudExam('${ex.id}', '${ex._pathAppId || STORAGE_APP_ID}')" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-extrabold shrink-0 ar">
                ✏️ حفظ
              </button>
            </div>
            <div class="flex items-center gap-2 pt-2 border-t border-slate-700/70">
              <span class="text-[11px] text-slate-300 font-bold shrink-0 ar">نقل إلى:</span>
              <select onchange="moveCloudExamCategory('${ex.id}', '${ex._pathAppId || STORAGE_APP_ID}', this.value)" class="flex-1 px-2.5 py-1.5 rounded-xl bg-slate-950 border border-slate-600 text-[11px] text-amber-300 font-bold ar">
                ${catChoices.map(ch => `<option value="${ch.id}" ${normalizedCatId === ch.id ? "selected" : ""}>${ch.label}</option>`).join("")}
              </select>
            </div>
          </div>
        `;
      }).join("");
    }

    window.fillSampleJson = () => {
      const sample = [
        {
          type: "mcq",
          topic: "Strength-Duration Curve",
          lecture: "Lecture 2",
          slide: "Slide 14",
          question: "Which parameter on the Strength-Duration curve represents the minimum current intensity required to excite a nerve with an infinitely long pulse duration?",
          options: ["Chronaxie", "Rheobase", "Utilization Time", "Accommodation Quotient"],
          correctIndex: 1,
          enExplanation: "Rheobase is the minimum intensity (in mA or V) needed to elicit a threshold response when using a long-duration pulse.",
          arExplanation: "الـ Rheobase هو أقل شدة تيار (Intensity) نحتاجها عشان نعمل استثارة للعصب لما نستخدم مدة نبضة طويلة.",
          takeaway: "Rheobase = Minimum Intensity; Chronaxie = Double Rheobase Duration."
        }
      ];
      document.getElementById("adminJsonInput").value = JSON.stringify(sample, null, 2);
    };

    window.publishNewExam = async () => {
      const subjectId = document.getElementById("adminSubjectSelect").value;
      const categoryId = document.getElementById("adminCategorySelect").value;
      const title = document.getElementById("adminExamTitle").value.trim();
      const slidesInfo = document.getElementById("adminExamSlides").value.trim();

      if (!title) {
        showAdminBanner("❌ من فضلك اكتب اسم الامتحان!", true);
        return;
      }

      const publishBtn = document.getElementById("publishBtn");
      publishBtn.disabled = true;
      publishBtn.textContent = "⏳ Publishing to Cloud...";

      try {
        const examId = `exam_${Date.now()}`;
        const examDocRef = doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "exams", examId);

        if (adminExamMode === "html") {
          const customHtml = document.getElementById("adminHtmlInput").value.trim();
          if (!customHtml || customHtml.length < 50) {
            throw new Error("من فضلك الصق كود الـ HTML الكامل أو ارفع ملف HTML أولاً.");
          }
          const payloadDocRef = doc(db, "artifacts", STORAGE_APP_ID, "public", "data", "exam_payloads", examId);
          await setDoc(payloadDocRef, {
            customHtml,
            updatedAt: new Date().toISOString()
          });
          const newMeta = {
            subjectId,
            categoryId,
            title,
            slidesInfo: slidesInfo || "Custom Interactive Exam",
            examMode: "html",
            hasSeparatePayload: true,
            questions: [],
            createdAt: new Date().toISOString()
          };
          await setDoc(examDocRef, newMeta);
          payloadMemoryCache.set(examId, customHtml);
          state.cloudExams.push({ id: examId, _pathAppId: STORAGE_APP_ID, ...newMeta });
          document.getElementById("adminHtmlInput").value = "";
        } else {
          const rawJson = document.getElementById("adminJsonInput").value.trim();
          if (!rawJson) {
            throw new Error("من فضلك الصق أسئلة الـ JSON أولاً.");
          }
          const parsedQuestions = JSON.parse(rawJson);
          if (!Array.isArray(parsedQuestions) || parsedQuestions.length === 0) {
            throw new Error("JSON must be a non-empty array of questions.");
          }
          const newMeta = {
            subjectId,
            categoryId,
            title,
            slidesInfo: slidesInfo || `${parsedQuestions.length} Questions`,
            examMode: "json",
            questions: parsedQuestions,
            createdAt: new Date().toISOString()
          };
          await setDoc(examDocRef, newMeta);
          state.cloudExams.push({ id: examId, _pathAppId: STORAGE_APP_ID, ...newMeta });
          document.getElementById("adminJsonInput").value = "";
        }

        saveExamsToLocalCache(state.cloudExams, null);
        await bumpCloudSyncVersion();
        document.getElementById("adminExamTitle").value = "";
        document.getElementById("adminExamSlides").value = "";
        closeAdminModal();
        openSubject(subjectId);
      } catch (e) {
        showAdminBanner("❌ خطأ أثناء النشر: " + e.message, true);
      } finally {
        publishBtn.disabled = false;
        publishBtn.textContent = "🚀 Publish Live to All Students (Same Link)";
      }
    };

    function renderSubjectCardHtml(sub, isDarkHub) {
      const count = state.cloudExams.filter(e => e.subjectId === sub.id).length;
      const styles = {
        electro: "bg-slate-950 text-white border-cyan-500/60 shadow-lg shadow-cyan-950/30 hover:border-cyan-400",
        biomech: "bg-slate-900 text-amber-50 border-amber-500/60 shadow-lg shadow-amber-950/30 hover:border-amber-400",
        thera: "bg-slate-950 text-emerald-50 border-teal-500/60 shadow-lg shadow-teal-950/30 hover:border-teal-400",
        neuroanat: "bg-slate-950 text-purple-50 border-purple-500/60 shadow-lg shadow-purple-950/30 hover:border-purple-400",
        neurophys: "bg-slate-950 text-indigo-50 border-indigo-500/60 shadow-lg shadow-indigo-950/30 hover:border-indigo-400",
        eval: isDarkHub
          ? "bg-slate-900 text-emerald-50 border-emerald-500/60 shadow-lg shadow-emerald-950/30 hover:border-emerald-400"
          : "bg-white text-slate-900 border-emerald-200 hover:border-emerald-500 shadow-sm"
      };
      const cardStyle = styles[sub.id] || styles.eval;
      const isCardDark = sub.id !== "eval" || isDarkHub;

      return `
        <div onclick="openSubject('${sub.id}')" class="subject-card cursor-pointer rounded-2xl border-2 p-5 transition-all duration-300 hover:-translate-y-1 flex flex-col justify-between ${cardStyle}">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="text-3xl">${sub.icon}</span>
              <span class="text-[11px] font-extrabold px-2.5 py-1 rounded-full" style="background:${sub.accentHex}25; color:${sub.accentHex};">
                ${count} Exams
              </span>
            </div>
            <div class="text-[11px] font-bold uppercase tracking-wider opacity-60">${sub.code}</div>
            <div class="flex items-baseline justify-between gap-2 mt-0.5">
              <h3 class="text-lg sm:text-xl font-extrabold">${sub.name}</h3>
              <span class="text-sm font-bold ar" style="color:${sub.accentHex};">${sub.arName}</span>
            </div>
            <p class="text-xs opacity-75 mt-2 leading-relaxed">${sub.tagline}</p>
          </div>
          <div class="mt-4 pt-3 border-t ${isCardDark ? 'border-slate-800' : 'border-slate-100'} flex items-center justify-between text-xs font-extrabold">
            <span>Enter Subject Lab</span>
            <span>→</span>
          </div>
        </div>
      `;
    }

    function renderHubView() {
      const isDarkHub = state.themeMode === "dark";
      let syncBadge = `<span class="text-xs font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800">🟢 ${state.cloudExams.length} Live Exams</span>`;
      if (state.cloudStatus === "connecting") {
        syncBadge = `<span class="text-xs font-bold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800 animate-pulse">⏳ Syncing Cloud...</span>`;
      } else if (state.cloudStatus === "error") {
        syncBadge = `<span class="text-xs font-bold px-2.5 py-1 rounded-full bg-rose-100 text-rose-800" title="${state.cloudErrorMsg}">⚠️ Cloud Offline</span>`;
      }

      return `
        <div class="space-y-6 sm:space-y-8">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h1 class="text-2xl sm:text-4xl font-black tracking-wide ${isDarkHub ? 'luxury-brand-title-dark' : 'luxury-brand-title'}">${state.siteTitle}</h1>
              <p class="text-xs sm:text-sm opacity-75 ar mt-1">اختر الفرقة الدراسية والترم للوصول إلى جميع المواد والامتحانات</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button onclick="openAboutModal()" class="text-xs font-black px-3.5 py-1.5 rounded-full bg-gradient-to-r from-emerald-500 to-teal-600 hover:from-emerald-400 hover:to-teal-500 text-slate-950 shadow-md shadow-emerald-900/25 ring-1 ring-emerald-300/60 transition ar">
                ✨ عن المنصة — إيه الموقع ده؟
              </button>
              ${syncBadge}
            </div>
          </div>

          <section class="rounded-3xl border-2 p-5 sm:p-7 ${isDarkHub ? 'bg-slate-900/90 border-slate-700 text-white' : 'bg-white border-slate-200 text-slate-900 shadow-sm'} space-y-5">
            <div class="flex items-center justify-between border-b ${isDarkHub ? 'border-slate-800' : 'border-slate-100'} pb-4 ar">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-700 text-white flex items-center justify-center text-2xl shadow">
                  🎓
                </div>
                <div>
                  <span class="text-[11px] font-extrabold uppercase tracking-wider text-emerald-500">Academic Year 2</span>
                  <h2 class="text-xl sm:text-2xl font-black">سنة تانية (Second Year)</h2>
                </div>
              </div>
              <span class="text-xs font-extrabold px-3 py-1.5 rounded-full ${isDarkHub ? 'bg-slate-800 text-emerald-400' : 'bg-emerald-50 text-emerald-700'}">
                6 Subjects Active
              </span>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-5 ar">
              <div onclick="openTerm('second_term1')" class="cursor-pointer group rounded-2xl border-2 p-5 sm:p-6 transition-all duration-300 hover:-translate-y-1 ${isDarkHub ? 'bg-slate-950 border-emerald-500/60 hover:border-emerald-400 shadow-lg shadow-emerald-950/30' : 'bg-gradient-to-br from-emerald-50/80 to-white border-emerald-300 hover:border-emerald-500 shadow-sm'} flex flex-col justify-between gap-4">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-emerald-500/20 text-emerald-500">🟢 متاح الآن</span>
                    <span class="text-2xl">📘</span>
                  </div>
                  <h3 class="text-xl sm:text-2xl font-black">الترم الأول (First Term)</h3>
                  <p class="text-xs opacity-75 mt-1.5 leading-relaxed">
                    يشمل <strong>مواد الـ Basics</strong> (Evaluation, Therapeutic Exercise, Electrotherapy) + <strong>Biomechanics, Neuroanatomy, Neurophysiology</strong>.
                  </p>
                </div>
                <div class="pt-3 border-t ${isDarkHub ? 'border-slate-800' : 'border-emerald-200/70'} flex items-center justify-between text-xs font-extrabold text-emerald-500">
                  <span>دخول مواد الترم الأول (6 مواد)</span>
                  <span>←</span>
                </div>
              </div>

              <div onclick="openTerm('second_term2')" class="cursor-pointer rounded-2xl border-2 p-5 sm:p-6 transition-all duration-300 hover:-translate-y-1 ${isDarkHub ? 'bg-slate-950/60 border-slate-800 hover:border-slate-600' : 'bg-slate-50 border-slate-200 hover:border-slate-400'} flex flex-col justify-between gap-4">
                <div>
                  <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full ${isDarkHub ? 'bg-slate-800 text-amber-400' : 'bg-amber-100 text-amber-800'}">⏳ قريباً</span>
                    <span class="text-2xl">📙</span>
                  </div>
                  <h3 class="text-xl sm:text-2xl font-black">الترم الثاني (Second Term)</h3>
                  <p class="text-xs opacity-75 mt-1.5 leading-relaxed">
                    مجهّز لإضافة مواد وامتحانات الترم الثاني فور بداية الدراسة.
                  </p>
                </div>
                <div class="pt-3 border-t ${isDarkHub ? 'border-slate-800' : 'border-slate-200'} flex items-center justify-between text-xs font-extrabold opacity-70">
                  <span>عرض حالة الترم الثاني</span>
                  <span>←</span>
                </div>
              </div>
            </div>
          </section>
        </div>
      `;
    }

    function renderTermView() {
      const isDarkHub = state.themeMode === "dark";

      if (state.activeTermId === "second_term2") {
        return `
          <div class="space-y-6 ar">
            <div class="rounded-3xl border-2 p-6 sm:p-8 ${isDarkHub ? 'bg-slate-900 border-slate-700 text-white' : 'bg-white border-slate-200 text-slate-900'} flex flex-wrap items-center justify-between gap-4">
              <div>
                <span class="text-xs font-extrabold px-3 py-1 rounded-full bg-amber-500/20 text-amber-500">سنة تانية • الترم الثاني</span>
                <h1 class="text-2xl sm:text-3xl font-black mt-2">الترم الثاني (Second Term)</h1>
                <p class="text-xs sm:text-sm opacity-75 mt-1">سيتم تفعيل وإضافة مواد الترم الثاني هنا قريباً.</p>
              </div>
              <button onclick="goBackStep()" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold border border-current/25 hover:bg-white/10 transition">
                → رجوع للرئيسية
              </button>
            </div>
          </div>
        `;
      }

      const basicsSubjects = ["eval", "thera", "electro"].map(id => SUBJECT_CONFIG[id]);
      const coreSubjects = ["biomech", "neuroanat", "neurophys"].map(id => SUBJECT_CONFIG[id]);

      return `
        <div class="space-y-8">
          <div class="rounded-3xl border-2 p-5 sm:p-7 ${isDarkHub ? 'bg-slate-900 border-slate-700 text-white' : 'bg-white border-slate-200 text-slate-900 shadow-sm'} flex flex-wrap items-center justify-between gap-4">
            <div class="ar">
              <div class="text-xs font-extrabold text-emerald-500">🎓 سنة تانية (Second Year) ➔ الترم الأول</div>
              <h1 class="text-xl sm:text-3xl font-black mt-1">مواد الترم الأول (First Term Subjects)</h1>
              <p class="text-xs sm:text-sm opacity-75 mt-1">مقسّمة إلى مجموعة مواد الـ Basics وباقي المواد الأساسية</p>
            </div>
            <button onclick="goBackStep()" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold border border-current/25 hover:bg-white/10 transition flex items-center gap-1.5">
              <span>←</span> <span>رجوع</span>
            </button>
          </div>

          <section class="rounded-3xl border-2 p-5 sm:p-7 ${isDarkHub ? 'bg-slate-900/70 border-teal-500/40' : 'bg-teal-50/40 border-teal-200'} space-y-5">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b ${isDarkHub ? 'border-slate-800' : 'border-teal-200/70'} ar">
              <div>
                <span class="text-[11px] font-extrabold px-3 py-1 rounded-full bg-teal-500/20 text-teal-500">🧩 BUNDLE</span>
                <h2 class="text-lg sm:text-2xl font-black mt-1 ${isDarkHub ? 'text-white' : 'text-slate-900'}">مواد الـ Basics (Evaluation • Therapeutic • Electro)</h2>
              </div>
              <span class="text-xs font-extrabold px-3 py-1 rounded-full ${isDarkHub ? 'bg-slate-800 text-teal-300' : 'bg-white text-teal-800 border border-teal-200'}">
                3 Subjects
              </span>
            </div>

            <div class="device-grid grid grid-cols-1 md:grid-cols-3 gap-5">
              ${basicsSubjects.map(sub => renderSubjectCardHtml(sub, isDarkHub)).join("")}
            </div>
          </section>

          <section class="rounded-3xl border-2 p-5 sm:p-7 ${isDarkHub ? 'bg-slate-900/70 border-indigo-500/40' : 'bg-indigo-50/30 border-indigo-200'} space-y-5">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b ${isDarkHub ? 'border-slate-800' : 'border-indigo-200/70'} ar">
              <div>
                <span class="text-[11px] font-extrabold px-3 py-1 rounded-full bg-indigo-500/20 text-indigo-400">🧠 CORE SCIENCES</span>
                <h2 class="text-lg sm:text-2xl font-black mt-1 ${isDarkHub ? 'text-white' : 'text-slate-900'}">باقي مواد الترم الأول (Biomechanics • Neuroanatomy • Neurophysiology)</h2>
              </div>
              <span class="text-xs font-extrabold px-3 py-1 rounded-full ${isDarkHub ? 'bg-slate-800 text-indigo-300' : 'bg-white text-indigo-800 border border-indigo-200'}">
                3 Subjects
              </span>
            </div>

            <div class="device-grid grid grid-cols-1 md:grid-cols-3 gap-5">
              ${coreSubjects.map(sub => renderSubjectCardHtml(sub, isDarkHub)).join("")}
            </div>
          </section>
        </div>
      `;
    }

    function renderSubjectView() {
      const sub = SUBJECT_CONFIG[state.activeSubjectId];
      const subExams = state.cloudExams.filter(e => e.subjectId === sub.id);

      return `
        <div class="space-y-6 sm:space-y-8">
          <div class="rounded-3xl p-5 sm:p-8 ${sub.cardClass}">
            <div class="flex flex-wrap items-center justify-between gap-4">
              <div>
                <div class="inline-flex items-center gap-2 text-xs font-extrabold px-3 py-1 rounded-full mb-2" style="background-color: ${sub.accentHex}25; color: ${sub.accentHex};">
                  <span>${sub.icon}</span>
                  <span>${sub.code} • IMMERSIVE LAB MODE</span>
                </div>
                <h1 class="text-xl sm:text-4xl font-extrabold flex items-center gap-2.5">
                  <span>${sub.name}</span>
                  <span class="text-lg sm:text-2xl ar" style="color: ${sub.accentHex};">(${sub.arName})</span>
                </h1>
                <p class="text-xs sm:text-sm opacity-80 mt-1.5">${sub.tagline}</p>
              </div>
              <button onclick="goBackStep()" class="px-4 py-2.5 rounded-xl text-xs sm:text-sm font-extrabold border border-current/25 hover:bg-white/10 transition flex items-center gap-1.5">
                <span>←</span> <span>رجوع للمواد</span>
              </button>
            </div>
          </div>

          ${sub.id === "electro" ? `
            <!-- FEATURED ELECTROTHERAPY INTERACTIVE FLASHCARDS LAUNCHER -->
            <div class="relative overflow-hidden rounded-3xl border-2 border-cyan-400/75 bg-gradient-to-r from-slate-950 via-cyan-950/60 to-blue-950/70 p-5 sm:p-7 shadow-2xl shadow-cyan-950/50">
              <div class="electro-scanline"></div>
              <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-5">
                <div class="space-y-2 ar">
                  <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-500/20 border border-cyan-400/40 text-cyan-300 text-[11px] font-extrabold">
                    <span>⚡ INTERACTIVE NEURO-MAP STUDIO</span>
                    <span>•</span>
                    <span>مرجع Magee &amp; ASIA</span>
                  </div>
                  <h2 class="text-xl sm:text-3xl font-black text-white tracking-tight">
                    Dermatomes &amp; Myotomes
                  </h2>
                  <p class="text-xs sm:text-sm text-cyan-100/80 max-w-2xl leading-relaxed">
                    فلاش كاردز تفاعلية 3D لحفظ الـ Dermatomes والـ Myotomes والـ Reflexes بسهولة تامة مع تريكات الحفظ بالمصري ووضع <strong>اختبر نفسك (20 كارت تريال)</strong>.
                  </p>
                </div>

                <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 shrink-0">
                  <button onclick="openElectroFlashcards('study')" class="px-6 py-4 rounded-2xl bg-gradient-to-r from-cyan-400 to-blue-500 hover:from-cyan-300 hover:to-blue-400 text-slate-950 font-black text-sm sm:text-base shadow-lg shadow-cyan-500/30 transition transform hover:-translate-y-0.5 flex items-center justify-center gap-2.5">
                    <span class="text-xl">⚡</span>
                    <span>Dermatomes &amp; Myotomes</span>
                  </button>
                  <button onclick="openElectroFlashcards('trial')" class="px-5 py-4 rounded-2xl bg-slate-900/90 hover:bg-slate-800 text-amber-300 border-2 border-amber-400/60 font-extrabold text-xs sm:text-sm shadow-lg transition flex items-center justify-center gap-2 ar">
                    <span>🎯</span>
                    <span>اختبر نفسك (20 كارت)</span>
                  </button>
                </div>
              </div>
            </div>
          ` : ""}

          <div class="space-y-6 sm:space-y-8">
            ${sub.categories.map(cat => {
              const catExams = cat.id === "lectures"
                ? subExams.filter(e => e.categoryId === "lectures" || e.categoryId === "lectures_quiz1" || e.categoryId === "lectures_quiz2")
                : subExams.filter(e => e.categoryId === cat.id);
              const displayCatTitle = getCategoryDisplayTitle(sub.id, cat);

              return `
                <section class="rounded-3xl border-2 p-4 sm:p-6 ${cat.styleClass} transition-all">
                  <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-3 border-b border-current/10">
                    <div>
                      <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full ${sub.isDark ? 'bg-black/30' : 'bg-slate-200/70 text-slate-800'}">${cat.badge}</span>
                      <h3 class="text-lg sm:text-2xl font-black ar mt-1">${displayCatTitle}</h3>
                      <p class="text-xs opacity-70">${cat.enSub}</p>
                    </div>
                    <span class="text-xs font-extrabold px-3 py-1 rounded-full border border-current/20">
                      ${catExams.length} Available
                    </span>
                  </div>

                  ${catExams.length === 0 ? `
                    <div class="text-center py-6 opacity-75 text-xs sm:text-sm ar">
                      لسه مفيش امتحانات مضافة في الخانة دي حالياً — أول ما الدكتور يرفع امتحان هيظهر هنا تلقائياً!
                    </div>
                  ` : `
                    <div class="device-grid grid grid-cols-1 md:grid-cols-2 gap-4">
                      ${catExams.map(ex => `
                        <div class="rounded-2xl p-4 sm:p-5 border border-current/15 ${sub.isDark ? 'bg-black/15 hover:bg-black/25' : 'bg-slate-50 hover:bg-slate-100'} transition flex flex-col justify-between gap-4">
                          <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                              <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full" style="background:${sub.accentHex}20; color:${sub.accentHex};">
                                ${ex.examMode === "html" ? "✨ Custom Interactive Exam" : `${ex.questions.length} Questions • No Timer`}
                              </span>
                              <span class="text-[11px] opacity-65 font-semibold">${ex.slidesInfo || ""}</span>
                            </div>
                            <h5 class="text-base sm:text-lg font-extrabold leading-snug">${ex.title}</h5>
                          </div>

                          <button onclick="launchEmbeddedExam('${ex.id}')" class="w-full py-3 rounded-xl font-extrabold text-xs sm:text-sm ${sub.isDark ? 'text-slate-950' : 'text-white'} shadow-md transition hover:brightness-110" style="background-color: ${sub.accentHex};">
                            ▶ Start Interactive Exam Now
                          </button>
                        </div>
                      `).join("")}
                    </div>
                  `}
                </section>
              `;
            }).join("")}
          </div>
        </div>
      `;
    }

    function renderFlashcardsView() {
      const fc = state.flashcardsState;

      // =====================================================================
      // STEP 0: CONCEPT PRIMER SCREEN (3 ORGANIZED HIGHLIGHTED PAGES)
      // Explains Dermatome vs Myotome clearly before memorizing nerve roots
      // =====================================================================
      if (fc.showPrimer) {
        const page = fc.primerPage || 0;
        const primerPages = [
          {
            stepBadge: "صفحة 1 من 3 • الأساس التشريحي",
            title: "يعني إيه Dermatome (ديرماتوم) أصلاً؟",
            subtitle: "فهم خريطة الإحساس في الجلد قبل ما تحفظ حرف واحد",
            contentHtml: `
              <div class="space-y-4 ar">
                <div class="p-5 sm:p-6 rounded-2xl bg-[#0c1526] border border-cyan-500/30 shadow-inner space-y-3">
                  <div class="flex items-center gap-2 text-sm sm:text-base font-extrabold text-cyan-300">
                    <span>🖐️</span>
                    <span>التعريف المبسط:</span>
                  </div>
                  <p class="text-sm sm:text-base text-slate-200 leading-loose">
                    كلمة
                    <span class="inline-flex items-center px-2.5 py-0.5 mx-0.5 rounded-lg bg-cyan-500/15 text-cyan-200 font-bold border border-cyan-400/25">Derma = جلد</span>
                    و
                    <span class="inline-flex items-center px-2.5 py-0.5 mx-0.5 rounded-lg bg-cyan-500/15 text-cyan-200 font-bold border border-cyan-400/25">Tome = شريحة / منطقة</span>.
                    يعني الـ <strong class="text-white font-extrabold">Dermatome</strong> هو
                    <span class="px-2 py-0.5 rounded-md bg-teal-500/15 text-teal-200 font-bold border-b-2 border-teal-400/60">مساحة محددة من الجلد بياخد إحساسها (لمس، ألم، حرارة) جذر عصبي واحد (Single Spinal Nerve Root)</span>
                    طالع من الحبل الشوكي.
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div class="p-4 sm:p-5 rounded-2xl bg-[#0c1526] border border-emerald-500/25 space-y-2">
                    <div class="text-xs sm:text-sm font-extrabold text-emerald-300">✅ ليه بنحتاجه في الـ Electrotherapy؟</div>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                      لو مريض عنده انزلاق غضروفي ضاغط على جذر
                      <span class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-200 font-bold">L5</span>،
                      هتحط أقطاب الـ
                      <span class="px-1.5 py-0.5 rounded bg-cyan-500/15 text-cyan-200 font-bold">TENS</span>
                      على مسار الـ Dermatome بتاعه، وكمان تتأكد إن مفيش فقدان إحساس يسبب حرق كهربائي.
                    </p>
                  </div>
                  <div class="p-4 sm:p-5 rounded-2xl bg-[#0c1526] border border-rose-500/25 space-y-2">
                    <div class="text-xs sm:text-sm font-extrabold text-rose-300">⚠️ تريكة امتحان (Dermatome vs Peripheral Nerve):</div>
                    <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                      الـ <span class="px-1.5 py-0.5 rounded bg-cyan-500/15 text-cyan-200 font-bold">Dermatome</span> خاص بـ
                      <span class="text-white font-bold underline decoration-cyan-400/60 underline-offset-4">جذر العصب عند العمود الفقري (مثل C6)</span>،
                      أما الـ <span class="px-1.5 py-0.5 rounded bg-purple-500/15 text-purple-200 font-bold">Cutaneous Nerve</span> خاص بـ
                      <span class="text-white font-bold underline decoration-purple-400/60 underline-offset-4">عصب طرفي كامل (مثل Radial Nerve)</span>.
                    </p>
                  </div>
                </div>
              </div>
            `
          },
          {
            stepBadge: "صفحة 2 من 3 • الحركة والقوة العضلية",
            title: "يعني إيه Myotome (مياتوم)؟",
            subtitle: "إزاي تختبر سلامة الجذر العصبي من حركة المريض",
            contentHtml: `
              <div class="space-y-4 ar">
                <div class="p-5 sm:p-6 rounded-2xl bg-[#0c1526] border border-amber-500/30 shadow-inner space-y-3">
                  <div class="flex items-center gap-2 text-sm sm:text-base font-extrabold text-amber-300">
                    <span>⚡</span>
                    <span>التعريف المبسط:</span>
                  </div>
                  <p class="text-sm sm:text-base text-slate-200 leading-loose">
                    كلمة
                    <span class="inline-flex items-center px-2.5 py-0.5 mx-0.5 rounded-lg bg-amber-500/15 text-amber-200 font-bold border border-amber-400/25">Myo = عضلة</span>.
                    يعني الـ <strong class="text-white font-extrabold">Myotome</strong> هو
                    <span class="px-2 py-0.5 rounded-md bg-amber-500/15 text-amber-200 font-bold border-b-2 border-amber-400/60">مجموعة العضلات أو الحركة الأساسية اللي بيغذيها جذر عصبي واحد (Single Spinal Nerve Root)</span>.
                  </p>
                </div>

                <div class="p-4 sm:p-5 rounded-2xl bg-[#0c1526] border border-sky-500/25 space-y-2.5">
                  <div class="text-xs sm:text-sm font-extrabold text-sky-300">🧬 قاعدة ذهبية في التشخيص والإلكترو:</div>
                  <ul class="space-y-2.5 text-xs sm:text-sm text-slate-300 leading-relaxed">
                    <li class="flex items-start gap-2">
                      <span class="text-cyan-400 mt-0.5">•</span>
                      <span>كل عضلة في الجسم غالباً بتاخد من <strong class="text-white">جذرين أو تلاتة</strong>، لكن ليها <span class="px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-200 font-bold">جذر رئيسي (Key Root)</span> بنختبره في العيادة (مثلاً: رفع المشط = <span class="text-cyan-300 font-bold">L4</span>).</span>
                    </li>
                    <li class="flex items-start gap-2">
                      <span class="text-cyan-400 mt-0.5">•</span>
                      <span>ضعف الـ Myotome + اختفاء الـ Reflex = علامة أكيدة على <span class="px-1.5 py-0.5 rounded bg-rose-500/15 text-rose-200 font-bold">Lower Motor Neuron Lesion (LMNL)</span> عند الجذر ده.</span>
                    </li>
                    <li class="flex items-start gap-2">
                      <span class="text-cyan-400 mt-0.5">•</span>
                      <span>في الإلكترو بنحدد الـ <span class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-200 font-bold">Motor Point</span> للعضلة الضعيفة عشان نشغلها بجهاز <strong class="text-white">NMES / FES</strong>.</span>
                    </li>
                  </ul>
                </div>
              </div>
            `
          },
          {
            stepBadge: "صفحة 3 من 3 • دليل الاستخدام السريع",
            title: "إزاي تحفظهم بسرعة من غير ما تنساهم؟",
            subtitle: "خطة المذاكرة جوا الفلاش كاردز والتريال",
            contentHtml: `
              <div class="space-y-3.5 ar">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                  <div class="p-3.5 rounded-2xl bg-slate-900/95 border border-cyan-500/35 space-y-1">
                    <div class="text-sm font-black text-cyan-300">1. قلّب زي الصور 👈👉</div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                      اسحب الكارت يمين وشمال بإصبعك (أو بالأسهم) للتنقل بين الجذور، واضغط في نص الكارت عشان يتقلب 3D.
                    </p>
                  </div>
                  <div class="p-3.5 rounded-2xl bg-slate-900/95 border border-amber-500/35 space-y-1">
                    <div class="text-sm font-black text-amber-300">2. اربط الإحساس بالحركة ⚡</div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                      في كل كارت هتلاقي <strong>الإحساس + الحركة الأساسية + العضلة + تريكة بالمصري</strong> مكتوبين بوضوح.
                    </p>
                  </div>
                  <div class="p-3.5 rounded-2xl bg-slate-900/95 border border-emerald-500/35 space-y-1">
                    <div class="text-sm font-black text-emerald-300">3. اختبر نفسك (20 كارت) 🎯</div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                      بعد ما تخلص، اضغط على زرار التريال وهيختبرك في 20 كارت عشوائي ويطلعلك الكروت اللي وقعت منك.
                    </p>
                  </div>
                </div>

                <div class="p-3.5 rounded-2xl bg-slate-900/95 border border-cyan-500/30 space-y-2">
                  <div class="text-xs font-black text-cyan-300">⚡ خريطة الحركة السريعة لكل جذر عصبي (Root Motor Map):</div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-[11px] text-slate-200">
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-amber-300">C4:</strong> رفع الكتف (Shoulder Shrug)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-amber-300">C5:</strong> إبعاد الكتف وثني الكوع (Deltoid/Biceps)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-amber-300">C6:</strong> فرد الرسغ لأعلى (Wrist Extension)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-amber-300">C7:</strong> فرد الكوع للخلف (Triceps Extension)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-amber-300">C8 / T1:</strong> قبضة اليد (C8) وتبعيد الأصابع (T1)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-cyan-300">L2 / L3:</strong> ثني الفخذ (L2) وفرد الركبة (L3)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-cyan-300">L4 / L5:</strong> رفع مشط القدم (L4) والصباع الكبير (L5)</div>
                    <div class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-800"><strong class="text-cyan-300">S1 / S2:</strong> الوقوف على أطراف الأصابع (S1) وثني الركبة (S2)</div>
                  </div>
                </div>

                <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/40 text-xs text-emerald-200 font-bold text-center">
                  ✨ كل المعلومات معتمدة من مرجع <strong>Magee's Orthopedic Physical Assessment</strong> و <strong>ASIA Standards</strong>
                </div>
              </div>
            `
          }
        ];

        const activeP = primerPages[page];

        return `
          <div class="max-w-3xl mx-auto space-y-5">
            <div class="rounded-3xl p-5 sm:p-8 electro-card-glow border-2 border-cyan-400/65 space-y-6">
              <!-- Top Progress Steps -->
              <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-4">
                <button onclick="openSubject('electro')" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-300 text-xs font-extrabold">
                  ← رجوع للإلكترو
                </button>
                <div class="flex items-center gap-1.5">
                  ${[0, 1, 2].map(idx => `
                    <button onclick="setPrimerPage(${idx})" class="h-2.5 rounded-full transition-all ${page === idx ? 'w-8 bg-cyan-400' : 'w-2.5 bg-slate-700 hover:bg-slate-600'}"></button>
                  `).join("")}
                </div>
                <button onclick="finishPrimerAndStartCards('study')" class="text-xs font-extrabold text-slate-400 hover:text-cyan-300 ar">
                  تخطي الشرح ←
                </button>
              </div>

              <!-- Page Header -->
              <div class="space-y-1.5 ar">
                <span class="inline-block text-[11px] font-extrabold px-3 py-1 rounded-full bg-cyan-500/20 text-cyan-300 border border-cyan-400/35">
                  ${activeP.stepBadge}
                </span>
                <h2 class="text-xl sm:text-3xl font-black text-white">${activeP.title}</h2>
                <p class="text-xs sm:text-sm text-slate-400">${activeP.subtitle}</p>
              </div>

              <!-- Page Body -->
              ${activeP.contentHtml}

              <!-- Bottom Navigation -->
              <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-slate-800 ar">
                <button onclick="setPrimerPage(${page - 1})" ${page === 0 ? "disabled" : ""} class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-extrabold disabled:opacity-35">
                  → السابق
                </button>

                ${page < 2 ? `
                  <button onclick="setPrimerPage(${page + 1})" class="px-6 py-3 rounded-2xl bg-gradient-to-r from-cyan-400 to-blue-500 hover:from-cyan-300 hover:to-blue-400 text-slate-950 font-black text-xs sm:text-sm shadow-lg">
                    التالي ←
                  </button>
                ` : `
                  <div class="flex flex-wrap items-center gap-2">
                    <button onclick="finishPrimerAndStartCards('study')" class="px-6 py-3 rounded-2xl bg-gradient-to-r from-cyan-400 to-emerald-400 hover:brightness-110 text-slate-950 font-black text-xs sm:text-sm shadow-lg">
                      ⚡ ابدأ حفظ الجذور الآن
                    </button>
                    <button onclick="finishPrimerAndStartCards('trial')" class="px-4 py-3 rounded-2xl bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-400/50 font-extrabold text-xs">
                      🎯 ادخل تريال 20 كارت مباشرة
                    </button>
                  </div>
                `}
              </div>
            </div>
          </div>
        `;
      }

      const isTrial = fc.mode === "trial";
      const totalInDeck = fc.deck.length;
      const currentCard = fc.deck[fc.currentIndex];
      const masteredCount = fc.masteredIds.length;
      const totalDbCount = DERMATOME_MYOTOME_DECK.length;
      const progressPct = isTrial
        ? Math.round(((fc.currentIndex + (fc.trialCompleted ? 1 : 0)) / Math.max(1, totalInDeck)) * 100)
        : Math.round((masteredCount / totalDbCount) * 100);

      if (isTrial && fc.trialCompleted) {
        const score = fc.trialScore.known;
        const pct = Math.round((score / Math.max(1, totalInDeck)) * 100);
        let verdict = "🏆 أسطورة الإلكترو — حفظك للـ Dermatomes & Myotomes ممتاز!";
        if (pct < 60) verdict = "⚠️ محتاج تراجع الكروت اللي وقعت منك تاني قبل العملي!";
        else if (pct < 85) verdict = "👍 مستوى كويس جداً — راجع الكروت المتبقية وهتقفلها!";

        return `
          <div class="space-y-6">
            <div class="rounded-3xl p-6 sm:p-8 electro-card-glow border border-cyan-500/50 text-center space-y-5">
              <div class="inline-block px-4 py-1.5 rounded-full bg-cyan-500/20 text-cyan-300 text-xs font-extrabold ar">
                🎯 نتيجة تريال الـ 20 فلاش كارد (Dermatomes &amp; Myotomes)
              </div>
              <h2 class="text-3xl sm:text-5xl font-black text-white">${score} / ${totalInDeck} (${pct}%)</h2>
              <p class="text-sm sm:text-base font-bold text-amber-300 ar">${verdict}</p>

              <div class="flex flex-wrap justify-center gap-4 text-xs sm:text-sm font-extrabold ar">
                <span class="px-3.5 py-1.5 rounded-xl bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">✅ محفوظ صح: ${fc.trialScore.known}</span>
                <span class="px-3.5 py-1.5 rounded-xl bg-rose-500/20 text-rose-300 border border-rose-500/40">🔁 محتاج مراجعة: ${fc.trialScore.missed}</span>
              </div>

              <div class="flex flex-wrap justify-center gap-3 pt-3 ar">
                <button onclick="startFlashcardTrial()" class="px-6 py-3 rounded-2xl bg-gradient-to-r from-amber-400 to-orange-500 text-slate-950 font-black text-xs sm:text-sm shadow-lg">
                  🔄 تريال 20 كارت جديد
                </button>
                <button onclick="openElectroFlashcards('study')" class="px-6 py-3 rounded-2xl bg-cyan-500 text-slate-950 font-black text-xs sm:text-sm shadow-lg">
                  ⚡ العودة لوضع المذاكرة الحرة
                </button>
                <button onclick="openSubject('electro')" class="px-5 py-3 rounded-2xl bg-slate-800 text-slate-200 border border-slate-700 font-bold text-xs sm:text-sm">
                  ← رجوع للإلكترو
                </button>
              </div>
            </div>

            ${fc.trialScore.missedCards.length > 0 ? `
              <div class="rounded-3xl p-5 sm:p-7 electro-card-glow border border-rose-500/40 space-y-4 ar">
                <h3 class="text-lg font-black text-rose-300">📌 الكروت اللي اتلخبطت فيها في التريال (${fc.trialScore.missedCards.length}):</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
                  ${fc.trialScore.missedCards.map(mc => `
                    <div class="p-4 rounded-2xl bg-slate-900/90 border border-rose-500/30 space-y-1.5">
                      <div class="flex items-center justify-between">
                        <span class="text-base font-black text-cyan-400">${mc.root}</span>
                        <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full ${mc.category === 'dermatome' ? 'bg-cyan-500/20 text-cyan-300' : 'bg-amber-500/20 text-amber-300'}">
                          ${mc.category === 'dermatome' ? 'Dermatome (إحساس)' : 'Myotome (حركة)'}
                        </span>
                      </div>
                      <div class="text-xs font-bold text-white ltr" dir="ltr">${mc.targetEn}</div>
                      <div class="text-xs text-slate-300">${mc.targetAr}</div>
                      <div class="text-[11px] text-amber-300 pt-1">💡 ${mc.mnemonicAr}</div>
                    </div>
                  `).join("")}
                </div>
              </div>
            ` : ""}
          </div>
        `;
      }

      const isDermatome = currentCard?.category === "dermatome";
      const badgeColor = isDermatome
        ? "bg-cyan-500/20 text-cyan-300 border-cyan-400/40"
        : "bg-amber-500/20 text-amber-300 border-amber-400/40";
      const enterAnimClass = fc.slideDir === "next" ? "card-enter-next" : (fc.slideDir === "prev" ? "card-enter-prev" : "");
      fc.slideDir = "";

      return `
        <div class="space-y-5 sm:space-y-6">
          <div class="rounded-3xl p-4 sm:p-6 electro-card-glow border border-cyan-500/50 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <button onclick="openSubject('electro')" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-cyan-500/30 text-xs font-extrabold transition flex items-center gap-1.5">
                <span>←</span> <span>رجوع للإلكترو</span>
              </button>
              <div class="ar">
                <div class="text-[11px] font-extrabold text-cyan-400">⚡ ELECTROTHERAPY NEURO-LAB • مرجع Magee &amp; ASIA</div>
                <h1 class="text-lg sm:text-2xl font-black text-white">
                  ${isTrial ? "🎯 Trial Quiz — 20 Flashcards" : "Dermatomes & Myotomes"}
                </h1>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-2 ar">
              <button onclick="openPrimerFromCards()" class="px-3.5 py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-400/40 font-extrabold text-xs transition">
                📖 شرح المفهوم الأول
              </button>
              ${!isTrial ? `
                <button onclick="startFlashcardTrial()" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-300 hover:to-orange-400 text-slate-950 font-black text-xs sm:text-sm shadow-lg shadow-amber-950/40 transition flex items-center gap-1.5">
                  <span>🎯</span> <span>اختبر نفسك (20 كارت)</span>
                </button>
              ` : `
                <button onclick="openElectroFlashcards('study')" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-cyan-500/40 font-extrabold text-xs transition">
                  📚 وضع المذاكرة الحرة
                </button>
              `}
            </div>
          </div>

          ${!isTrial ? `
            <div class="rounded-2xl p-3.5 sm:p-4 bg-slate-900/90 border border-slate-800 flex flex-wrap items-center justify-between gap-3">
              <div class="flex flex-wrap items-center gap-1.5">
                <button onclick="setFlashcardFilter('region', 'all')" class="px-3 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.regionFilter === 'all' ? 'bg-cyan-500 text-slate-950' : 'bg-slate-800 text-slate-300 hover:bg-slate-700'}">
                  All Regions
                </button>
                <button onclick="setFlashcardFilter('region', 'upper')" class="px-3 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.regionFilter === 'upper' ? 'bg-cyan-500 text-slate-950' : 'bg-slate-800 text-slate-300 hover:bg-slate-700'}">
                  💪 Upper Limb (C4–T1)
                </button>
                <button onclick="setFlashcardFilter('region', 'lower')" class="px-3 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.regionFilter === 'lower' ? 'bg-cyan-500 text-slate-950' : 'bg-slate-800 text-slate-300 hover:bg-slate-700'}">
                  🦵 Lower Limb (L1–S2)
                </button>
              </div>

              <div class="flex flex-wrap items-center gap-1.5">
                <button onclick="setFlashcardFilter('type', 'all')" class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.typeFilter === 'all' ? 'bg-blue-500 text-white' : 'bg-slate-800 text-slate-300'}">
                  الكل
                </button>
                <button onclick="setFlashcardFilter('type', 'dermatome')" class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.typeFilter === 'dermatome' ? 'bg-cyan-600 text-white' : 'bg-slate-800 text-cyan-300'}">
                  🖐️ Dermatomes
                </button>
                <button onclick="setFlashcardFilter('type', 'myotome')" class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold transition ${fc.typeFilter === 'myotome' ? 'bg-amber-500 text-slate-950' : 'bg-slate-800 text-amber-300'}">
                  ⚡ Myotomes
                </button>
                <button onclick="toggleFlashcardReverse()" title="اعكس السؤال: يعرضلك المنطقة أو الحركة وتخمن العصب" class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold border transition ${fc.reverseMode ? 'bg-purple-600 text-white border-purple-400' : 'bg-slate-800 text-purple-300 border-purple-500/30'}">
                  🔄 Reverse
                </button>
                <button onclick="shuffleFlashcardDeck()" title="لخبطة الكروت" class="px-2.5 py-1.5 rounded-xl text-xs font-extrabold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700">
                  🔀
                </button>
              </div>
            </div>
          ` : ""}

          <div class="space-y-1.5">
            <div class="flex items-center justify-between text-xs font-extrabold">
              <span class="text-cyan-300">
                ${isTrial
                  ? `Trial Progress: Card ${fc.currentIndex + 1} of ${totalInDeck}`
                  : `Active Deck: ${fc.currentIndex + 1} / ${totalInDeck} • Mastered: ${masteredCount} / ${totalDbCount}`}
              </span>
              ${!isTrial && masteredCount > 0 ? `
                <button onclick="resetStudyMastery()" class="text-[11px] text-amber-400 hover:underline ar">↺ إعادة ضبط الحفظ</button>
              ` : `<span class="text-slate-400">${progressPct}%</span>`}
            </div>
            <div class="w-full h-2.5 rounded-full bg-slate-800 overflow-hidden border border-slate-700">
              <div class="h-full bg-gradient-to-r from-cyan-400 via-blue-500 to-emerald-400 transition-all duration-300" style="width: ${progressPct}%;"></div>
            </div>
          </div>

          ${currentCard ? `
            <div class="flashcard-perspective max-w-3xl mx-auto">
              <!-- Gallery Horizontal Swipe Stage (Drag Left/Right like Photo Album) -->
              <div id="flashcardSwipeStage"
                   ontouchstart="onGalleryPointerDown(event)"
                   ontouchmove="onGalleryPointerMove(event)"
                   ontouchend="onGalleryPointerUp(event)"
                   onmousedown="onGalleryPointerDown(event)"
                   onmousemove="onGalleryPointerMove(event)"
                   onmouseup="onGalleryPointerUp(event)"
                   class="flashcard-swipe-stage ${enterAnimClass}">
                <div id="activeFlashcardInner" onclick="handleFlashcardClick()" class="flashcard-inner ${fc.isFlipped ? 'is-flipped' : ''}">
                  
                  <!-- FRONT FACE -->
                  <div class="flashcard-face flashcard-front electro-card-glow border-2 border-cyan-400/70 p-6 sm:p-8 relative overflow-hidden">
                    <div class="electro-scanline"></div>
                    <div class="flex items-center justify-between gap-2">
                      <span class="text-xs font-extrabold px-3 py-1 rounded-full border ${badgeColor}">
                        ${isDermatome ? "🖐️ DERMATOME (Sensory)" : "⚡ MYOTOME (Motor Action)"}
                      </span>
                      <span class="text-xs font-bold px-3 py-1 rounded-full bg-slate-900/90 text-slate-300 border border-slate-700">
                        ${currentCard.region === "upper" ? "Upper Limb & Cervical" : "Trunk & Lower Limb"}
                      </span>
                    </div>

                    <div class="my-auto text-center py-6 space-y-3">
                      ${!fc.reverseMode ? `
                        <div class="text-xs font-extrabold uppercase tracking-widest text-cyan-400">Nerve Root Level</div>
                        <div class="text-5xl sm:text-7xl font-black text-white tracking-tight drop-shadow-[0_8px_24px_rgba(34,211,238,0.55)]">
                          ${currentCard.root}
                        </div>
                        <div class="text-sm sm:text-base font-bold text-slate-300 ar">
                          ${isDermatome ? "ما هي المنطقة الجلدية (Dermatome) والحركة المرتبطة بهذا الجذر؟" : "ما هي الحركة الأساسية والعضلات (Myotome) لهذا الجذر؟"}
                        </div>
                      ` : `
                        <div class="text-xs font-extrabold uppercase tracking-widest text-purple-400">Reverse Recall • Identify Nerve Root</div>
                        <div class="text-xl sm:text-2xl font-black text-white leading-snug px-2">
                          ${currentCard.targetEn}
                        </div>
                        <div class="text-sm sm:text-base font-bold text-cyan-300 ar">
                          ${currentCard.targetAr}
                        </div>
                      `}
                    </div>

                    <div class="flex flex-wrap items-center justify-between gap-2 text-[11px] font-bold text-cyan-300/85 border-t border-cyan-500/20 pt-3">
                      <span>👈👉 اسحب يمين وشمال للتقليب أو اضغط للقلب</span>
                      <span>${currentCard.reference}</span>
                    </div>
                  </div>

                  <!-- BACK FACE -->
                  <div class="flashcard-face flashcard-back bg-gradient-to-br from-slate-900 via-slate-950 to-cyan-950/95 border-2 border-emerald-400/75 p-5 sm:p-7">
                    <div class="flex items-center justify-between gap-2 border-b border-slate-800 pb-3">
                      <div class="flex items-center gap-2">
                        <span class="px-3.5 py-1 rounded-xl bg-cyan-400 text-slate-950 font-black text-base shadow">${currentCard.root}</span>
                        <span class="text-xs font-extrabold ${isDermatome ? 'text-cyan-300' : 'text-amber-300'}">
                          ${isDermatome ? "DERMATOME" : "MYOTOME"}
                        </span>
                      </div>
                      ${currentCard.reflex && currentCard.reflex !== "None" ? `
                        <span class="text-[11px] font-extrabold px-2.5 py-1 rounded-lg bg-purple-500/20 text-purple-200 border border-purple-400/30">
                          🔨 ${currentCard.reflex}
                        </span>
                      ` : ""}
                    </div>

                    <div class="space-y-3 my-auto py-3">
                      <!-- HERO EYE-CATCHING MOTOR ACTION BANNER -->
                      <div class="p-4 sm:p-5 rounded-2xl bg-gradient-to-r from-amber-500/20 via-amber-400/10 to-orange-500/15 border-2 border-amber-400/75 shadow-[0_0_25px_rgba(251,191,36,0.2)] text-center space-y-1">
                        <div class="text-[10px] font-black uppercase tracking-widest text-amber-300">
                          ⚡ KEY MOTOR ACTION (الحركة الأساسية)
                        </div>
                        <div class="text-xl sm:text-3xl font-black text-amber-200 tracking-tight leading-snug ltr" dir="ltr">
                          ${currentCard.motorActionEn || currentCard.targetEn}
                        </div>
                        <div class="text-sm sm:text-base font-extrabold text-white ar">
                          ${currentCard.motorActionAr || currentCard.targetAr}
                        </div>
                      </div>

                      <!-- CONCISE SENSORY DERMATOME & KEY MUSCLES -->
                      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div class="p-3 rounded-2xl bg-slate-900/95 border border-cyan-500/35 space-y-1">
                          <div class="text-[10px] font-black uppercase tracking-wider text-cyan-400">
                            🖐️ Sensory Area (الجلد)
                          </div>
                          <div class="text-xs sm:text-sm font-extrabold text-white leading-snug ltr" dir="ltr">
                            ${isDermatome ? currentCard.targetEn : (DERMATOME_MYOTOME_DECK.find(c => c.category === "dermatome" && c.region === currentCard.region && currentCard.root.includes(c.root.split(" ")[0]))?.targetEn || currentCard.targetEn)}
                          </div>
                          <div class="text-xs font-bold text-cyan-300 ar">
                            ${isDermatome ? currentCard.targetAr : (DERMATOME_MYOTOME_DECK.find(c => c.category === "dermatome" && c.region === currentCard.region && currentCard.root.includes(c.root.split(" ")[0]))?.targetAr || "")}
                          </div>
                        </div>

                        <div class="p-3 rounded-2xl bg-emerald-500/10 border border-emerald-400/40 space-y-1 ar">
                          <div class="text-[10px] font-black uppercase tracking-wider text-emerald-300">
                            💡 الزتونة (بالمصري)
                          </div>
                          <p class="text-xs sm:text-sm font-bold text-emerald-100 leading-snug">
                            ${currentCard.mnemonicAr}
                          </p>
                        </div>
                      </div>
                    </div>

                    <div class="text-center text-[11px] font-bold text-slate-400 pt-2 border-t border-slate-800">
                      👈👉 اسحب للتقليب • اضغط للعودة
                    </div>
                  </div>

                </div>
              </div>
            </div>

            <div class="max-w-3xl mx-auto space-y-3">
              <div class="grid grid-cols-2 gap-3 ar">
                <button onclick="markFlashcardReviewAgain()" class="py-3.5 px-4 rounded-2xl bg-rose-950/90 hover:bg-rose-900 text-rose-200 border-2 border-rose-500/50 font-extrabold text-xs sm:text-sm shadow-lg transition flex items-center justify-center gap-2">
                  <span>🔁</span> <span>لسه بيتلخبط (رجّعه تاني)</span>
                </button>
                <button onclick="markFlashcardMastered()" class="py-3.5 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-slate-950 font-black text-xs sm:text-sm shadow-lg shadow-emerald-950/40 transition flex items-center justify-center gap-2">
                  <span>✅</span> <span>حفظته تمام</span>
                </button>
              </div>

              <div class="flex items-center justify-between gap-2 pt-1">
                <button onclick="prevFlashcard()" ${fc.currentIndex === 0 ? "disabled" : ""} class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-700 text-xs font-extrabold disabled:opacity-40">
                  ← السابق
                </button>
                <button onclick="flipFlashcard()" class="px-5 py-2.5 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 border border-cyan-400/40 text-xs font-extrabold ar">
                  🔄 اقلب الكارت
                </button>
                <button onclick="nextFlashcard()" class="px-4 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-700 text-xs font-extrabold">
                  التالي →
                </button>
              </div>
            </div>
          ` : `
            <div class="rounded-3xl p-8 text-center electro-card-glow border border-cyan-500/40 ar space-y-3">
              <div class="text-3xl">🎉</div>
              <div class="text-lg font-black text-white">أنهيت كل الكروت في هذا الفلتر!</div>
              <button onclick="resetStudyMastery()" class="px-5 py-2.5 rounded-xl bg-cyan-500 text-slate-950 font-extrabold text-xs">
                ↺ إعادة عرض جميع الكروت
              </button>
            </div>
          `}
        </div>
      `;
    }

    function renderExamView() {
      const exam = state.activeExam;
      const sub = SUBJECT_CONFIG[exam.subjectId] || SUBJECT_CONFIG.electro;
      const isDark = sub.isDark;

      if (exam._loadingPayload) {
        return `
          <div class="rounded-3xl p-12 text-center ${sub.cardClass} space-y-3">
            <div class="text-3xl animate-bounce">⚡</div>
            <div class="text-base sm:text-lg font-extrabold">جاري تحميل الامتحان التفاعلي...</div>
            <div class="text-xs opacity-70">Loading "${exam.title}" on demand...</div>
          </div>
        `;
      }

      if (exam.examMode === "html" && exam.customHtml) {
        return `
          <div id="floatingFocusExitBar" class="${state.focusMode ? "flex" : "hidden"} items-center justify-between gap-2 mb-3 px-4 py-2.5 rounded-2xl bg-amber-500 text-slate-950 shadow-lg">
            <span class="text-xs font-black ar">🎯 وضع التركيز الكامل مفعّل — ${exam.title}</span>
            <button onclick="toggleFocusMode()" class="px-3.5 py-1.5 rounded-xl bg-slate-950 text-amber-300 hover:bg-slate-900 text-xs font-extrabold transition">
              ✕ Exit Focus
            </button>
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div class="flex flex-wrap items-center gap-2">
              <button onclick="goBackStep()" class="px-3.5 py-2 rounded-xl text-xs font-extrabold ${isDark ? "bg-slate-800 text-slate-200 hover:bg-slate-700" : "bg-white border border-slate-200 text-slate-700 hover:bg-slate-50"} flex items-center gap-1.5">
                <span>←</span> <span>رجوع لـ ${sub.name}</span>
              </button>
              <button onclick="toggleFocusMode()" class="px-3.5 py-2 rounded-xl text-xs font-extrabold border transition flex items-center gap-1.5 ${state.focusMode ? "bg-amber-500 text-slate-950 border-amber-300 shadow" : (isDark ? "bg-slate-900 text-amber-300 border-amber-500/40 hover:bg-slate-800" : "bg-amber-50 text-amber-900 border-amber-300 hover:bg-amber-100")}">
                <span>🎯</span> <span id="focusModeBtnLabel">${state.focusMode ? "Exit Focus" : "Focus Mode"}</span>
              </button>
              <button id="examPdfBtn" onclick="downloadExamFramePdf()" class="hidden px-3.5 py-2 rounded-xl text-xs font-extrabold bg-emerald-600 hover:bg-emerald-500 text-white flex items-center gap-1.5 ar">
                <span>📄</span> <span>حمّل مراجعة أخطائك PDF</span>
              </button>
            </div>
            <span class="text-xs font-extrabold px-3 py-1 rounded-full" style="background:${sub.accentHex}20; color:${sub.accentHex};">
              ✨ ${exam.title}
            </span>
          </div>
          <div id="customExamFrameWrapper" class="w-full rounded-3xl overflow-hidden shadow-2xl border ${isDark ? "border-slate-700" : "border-slate-200"}" style="height: ${state.focusMode ? "88vh" : "82vh"};">
            <iframe id="customExamFrame" class="w-full h-full border-0 bg-white" sandbox="allow-scripts allow-forms allow-modals allow-same-origin"></iframe>
          </div>
        `;
      }

      const q = exam.questions[state.currentQIndex];
      const ansState = state.answers[state.currentQIndex] || {};
      const isSubmitted = ansState.submitted === true;
      const isCorrect = isSubmitted && ansState.selected === q.correctIndex;

      return `
        <div class="space-y-6">
          <div id="floatingFocusExitBar" class="${state.focusMode ? "flex" : "hidden"} items-center justify-between gap-2 px-4 py-2.5 rounded-2xl bg-amber-500 text-slate-950 shadow-lg">
            <span class="text-xs font-black ar">🎯 وضع التركيز الكامل مفعّل — ${exam.title}</span>
            <button onclick="toggleFocusMode()" class="px-3.5 py-1.5 rounded-xl bg-slate-950 text-amber-300 hover:bg-slate-900 text-xs font-extrabold transition">
              ✕ Exit Focus
            </button>
          </div>
          <div class="rounded-2xl p-4 ${sub.cardClass} flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <button onclick="goBackStep()" class="px-3 py-2 rounded-xl text-xs font-extrabold border border-current/25 hover:bg-white/10 transition flex items-center gap-1">
                <span>←</span> <span>رجوع</span>
              </button>
              <div>
                <div class="text-xs font-extrabold opacity-70">${sub.name} • ${q.lecture || ""} (${q.slide || ""})</div>
                <h2 class="text-base sm:text-lg font-extrabold">${exam.title}</h2>
              </div>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <button onclick="toggleFocusMode()" class="px-3 py-1.5 rounded-xl text-xs font-extrabold border transition flex items-center gap-1 ${state.focusMode ? "bg-amber-500 text-slate-950 border-amber-300 shadow" : "border-current/25 hover:bg-white/10"}">
                <span>🎯</span> <span id="focusModeBtnLabel">${state.focusMode ? "Exit Focus" : "Focus Mode"}</span>
              </button>
              <span class="text-xs font-bold px-3 py-1.5 rounded-xl bg-emerald-500/20 text-emerald-500">⏱️ No Timer</span>
              <button onclick="finishExam()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold shadow">
                Submit Exam
              </button>
            </div>
          </div>

          <div class="rounded-2xl p-4 ${sub.cardClass}">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3 text-xs">
              <span class="font-extrabold">Smart Question Navigator (${state.currentQIndex + 1} / ${exam.questions.length})</span>
              <div class="flex flex-wrap gap-2 text-[11px] font-bold">
                <span class="px-2 py-0.5 rounded bg-emerald-500 text-white">Green = Correct</span>
                <span class="px-2 py-0.5 rounded bg-rose-500 text-white">Red = Wrong</span>
                <span class="px-2 py-0.5 rounded bg-orange-500 text-white">Orange = Selected</span>
                <span class="px-2 py-0.5 rounded bg-amber-300 text-slate-950">Yellow = Unanswered</span>
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              ${exam.questions.map((item, i) => {
                const st = state.answers[i];
                let colorClass = "bg-amber-300 text-slate-950";
                if (st?.submitted) {
                  colorClass = st.selected === item.correctIndex ? "bg-emerald-500 text-white" : "bg-rose-500 text-white";
                } else if (st?.selected !== undefined) {
                  colorClass = "bg-orange-500 text-white";
                }
                const ring = i === state.currentQIndex ? "ring-4 ring-sky-400 scale-110" : "";
                return `
                  <button onclick="jumpToQuestion(${i})" class="w-9 h-9 rounded-xl font-extrabold text-xs transition ${colorClass} ${ring}">
                    ${i + 1}
                  </button>
                `;
              }).join("")}
            </div>
          </div>

          <div class="rounded-3xl p-5 sm:p-8 ${sub.cardClass} space-y-6">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold px-3 py-1 rounded-full" style="background:${sub.accentHex}25; color:${sub.accentHex};">
                Question ${state.currentQIndex + 1} • ${q.type === "tf" ? "True / False" : "MCQ"}
              </span>
              <span class="text-xs font-bold opacity-70">${q.topic || ""}</span>
            </div>

            <h3 class="text-base sm:text-xl font-extrabold leading-relaxed">${q.question}</h3>

            <div class="space-y-3">
              ${q.options.map((opt, idx) => {
                const selected = ansState.selected === idx;
                let btnStyle = isDark
                  ? "border-slate-700 bg-slate-800/70 hover:border-slate-500"
                  : "border-slate-200 bg-slate-50 hover:border-emerald-400";

                if (isSubmitted) {
                  if (idx === q.correctIndex) {
                    btnStyle = "border-emerald-500 bg-emerald-500/20 text-emerald-500 font-extrabold";
                  } else if (selected && idx !== q.correctIndex) {
                    btnStyle = "border-rose-500 bg-rose-500/20 text-rose-500 font-extrabold";
                  }
                } else if (selected) {
                  btnStyle = "border-orange-500 bg-orange-500/20 font-extrabold";
                }

                return `
                  <button onclick="selectOption(${idx})" ${isSubmitted ? "disabled" : ""} class="w-full text-left p-4 rounded-2xl border-2 transition flex items-center gap-3 ${btnStyle}">
                    <span class="w-7 h-7 rounded-lg flex items-center justify-center text-xs font-black border border-current/30">
                      ${String.fromCharCode(65 + idx)}
                    </span>
                    <span class="text-sm sm:text-base">${opt}</span>
                  </button>
                `;
              }).join("")}
            </div>

            <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-current/10">
              <button onclick="jumpToQuestion(${Math.max(0, state.currentQIndex - 1)})" ${state.currentQIndex === 0 ? "disabled" : ""} class="px-4 py-2.5 rounded-xl text-xs font-extrabold border border-current/25 disabled:opacity-40">
                ← Previous
              </button>

              ${!isSubmitted ? `
                <div class="flex flex-col items-center gap-1.5">
                  <button onclick="submitCurrentQuestion()" class="px-6 py-3 rounded-xl text-xs sm:text-sm font-extrabold ${isDark ? 'text-slate-950' : 'text-white'} shadow-lg" style="background-color:${sub.accentHex};">
                    ✓ Submit Answer
                  </button>
                  <span id="jsonSelectWarning" class="hidden text-xs font-extrabold text-amber-500 ar">⚠️ اختر إجابة أولاً قبل التأكيد!</span>
                </div>
              ` : `
                <span class="text-xs sm:text-sm font-extrabold ${isCorrect ? "text-emerald-500" : "text-rose-500"}">
                  ${isCorrect ? "✅ Correct Answer!" : "❌ Incorrect — Review Explanation Below"}
                </span>
              `}

              <button onclick="jumpToQuestion(${Math.min(exam.questions.length - 1, state.currentQIndex + 1)})" ${state.currentQIndex === exam.questions.length - 1 ? "disabled" : ""} class="px-4 py-2.5 rounded-xl text-xs font-extrabold border border-current/25 disabled:opacity-40">
                Next →
              </button>
            </div>

            ${isSubmitted ? `
              <div class="mt-6 rounded-2xl p-5 border-2 ${isCorrect ? "border-emerald-500/50 bg-emerald-500/10" : "border-rose-500/50 bg-rose-500/10"} space-y-4">
                <div>
                  <div class="text-xs font-extrabold uppercase tracking-wider opacity-75 mb-1">📘 Academic Explanation (${q.lecture || ""} • ${q.slide || ""})</div>
                  <p class="text-xs sm:text-sm leading-relaxed">${q.enExplanation || ""}</p>
                </div>
                <div class="pt-3 border-t border-current/15 ar">
                  <div class="text-xs font-extrabold text-amber-500 mb-1">🇪🇬 الشرح المبسط بالمصري:</div>
                  <p class="text-sm leading-relaxed">${q.arExplanation || ""}</p>
                </div>
              </div>
            ` : ""}
          </div>
        </div>
      `;
    }

    function renderResultsView() {
      const exam = state.activeExam;
      const sub = SUBJECT_CONFIG[exam.subjectId] || SUBJECT_CONFIG.electro;
      let correct = 0, incorrect = 0, unanswered = 0;

      exam.questions.forEach((q, idx) => {
        const st = state.answers[idx];
        if (!st || st.selected === undefined) unanswered++;
        else if (st.selected === q.correctIndex) correct++;
        else incorrect++;
      });

      const pct = exam.questions.length ? Math.round((correct / exam.questions.length) * 100) : 0;
      let statusBanner = "";
      if (pct >= 85) statusBanner = "🏆 EXCELLENT – READY FOR THE NEXT LECTURE";
      else if (pct >= 70) statusBanner = "👍 GOOD – REVIEW WEAK TOPICS";
      else statusBanner = "⚠️ RETURN TO STUDY – THIS LECTURE NEEDS MORE REVISION";

      const filteredQuestions = exam.questions
        .map((q, idx) => ({ q, idx, st: state.answers[idx] }))
        .filter(({ q, st }) => {
          if (state.reviewFilter === "incorrect") return st && st.selected !== undefined && st.selected !== q.correctIndex;
          if (state.reviewFilter === "unanswered") return !st || st.selected === undefined;
          return true;
        });

      return `
        <div class="space-y-8">
          <div class="rounded-3xl p-6 sm:p-8 ${sub.cardClass} text-center space-y-4">
            <button onclick="downloadResultsPdf()" class="w-full sm:w-auto px-6 py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-black text-sm sm:text-base shadow-lg ar">
              📄 حمّل مراجعة أخطائك PDF (الشرح + تذاكر إيه + الزتونة)
            </button>
            <div class="inline-block px-4 py-1.5 rounded-full text-xs font-extrabold bg-emerald-500/20 text-emerald-500">
              ${statusBanner}
            </div>
            <h2 class="text-3xl sm:text-5xl font-black">${correct} / ${exam.questions.length} (${pct}%)</h2>
            <div class="flex flex-wrap justify-center gap-4 text-xs sm:text-sm font-extrabold">
              <span class="text-emerald-500">✅ Correct: ${correct}</span>
              <span class="text-rose-500">❌ Incorrect: ${incorrect}</span>
              <span class="text-amber-500">⏳ Unanswered: ${unanswered}</span>
            </div>
            <div class="pt-3 flex flex-wrap justify-center gap-3">
              <button onclick="goBackStep()" class="px-5 py-2.5 rounded-xl border border-current/30 font-extrabold text-xs">
                ← رجوع للامتحان
              </button>
              <button onclick="launchEmbeddedExam('${exam.id}')" class="px-5 py-2.5 rounded-xl bg-amber-500 text-slate-950 font-extrabold text-xs">
                🔄 Retake Exam
              </button>
              <button onclick="openSubject('${sub.id}')" class="px-5 py-2.5 rounded-xl border border-current/30 font-extrabold text-xs">
                📚 Back to ${sub.name}
              </button>
            </div>
          </div>

          <div class="rounded-3xl p-6 ${sub.cardClass} space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="text-lg sm:text-xl font-black ar">🩺 MY PERSONAL AI TUTOR – الدكتور اللي بيشرحلي</h3>
              <span class="text-xs font-bold opacity-70">Strict Lecture-Grounded</span>
            </div>
            <div class="space-y-3 max-h-64 overflow-y-auto p-3 rounded-2xl bg-black/10">
              ${state.tutorMessages.map(m => `
                <div class="p-3 rounded-2xl text-xs sm:text-sm ar ${m.sender === "doctor" ? "bg-emerald-500/15 border border-emerald-500/30" : "bg-slate-800 text-amber-200"}">
                  <div class="font-extrabold mb-1">${m.sender === "doctor" ? "🩺 الدكتور:" : "👨‍🎓 إنت:"}</div>
                  <div class="whitespace-pre-line leading-relaxed">${m.text}</div>
                </div>
              `).join("")}
            </div>
            <div class="flex gap-2">
              <input id="tutorInput" type="text" onkeydown="if(event.key==='Enter') askDoctorTutor()" placeholder="اسأل الدكتور: ليه إجابتي غلط؟ أو اشرحلي نقطة معينة..." class="flex-1 px-4 py-3 rounded-xl bg-black/10 border border-current/20 text-xs sm:text-sm ar focus:outline-none" />
              <button onclick="askDoctorTutor()" class="px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs">
                اسأل
              </button>
            </div>
          </div>

          <div class="rounded-3xl p-6 ${sub.cardClass} space-y-5">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <h3 class="text-lg font-extrabold">COMPLETE MISTAKE ANALYSIS &amp; REVISION CENTER</h3>
              <div class="flex gap-2 text-xs font-extrabold">
                <button onclick="setReviewFilter('all')" class="px-3 py-1.5 rounded-xl ${state.reviewFilter === 'all' ? 'bg-emerald-600 text-white' : 'bg-black/10'}">All (${exam.questions.length})</button>
                <button onclick="setReviewFilter('incorrect')" class="px-3 py-1.5 rounded-xl ${state.reviewFilter === 'incorrect' ? 'bg-rose-600 text-white' : 'bg-black/10'}">Incorrect (${incorrect})</button>
                <button onclick="setReviewFilter('unanswered')" class="px-3 py-1.5 rounded-xl ${state.reviewFilter === 'unanswered' ? 'bg-amber-500 text-slate-950' : 'bg-black/10'}">Unanswered (${unanswered})</button>
              </div>
            </div>

            <div class="space-y-4">
              ${filteredQuestions.map(({ q, idx, st }) => {
                const studentAns = st && st.selected !== undefined ? q.options[st.selected] : "Unanswered";
                const correctAns = q.options[q.correctIndex];
                return `
                  <div class="p-4 rounded-2xl border border-current/15 bg-black/5 space-y-2">
                    <div class="text-xs font-extrabold opacity-75">Q${idx + 1} • ${q.topic || ""} (${q.lecture || ""} - ${q.slide || ""})</div>
                    <div class="font-bold text-sm sm:text-base">${q.question}</div>
                    <div class="text-xs font-bold text-rose-500">Your Answer: ${studentAns}</div>
                    <div class="text-xs font-bold text-emerald-500">Correct Answer: ${correctAns}</div>
                    <p class="text-xs opacity-85 pt-1">${q.enExplanation || ""}</p>
                    <p class="text-xs text-amber-600 ar pt-1">🇪🇬 ${q.arExplanation || ""}</p>
                  </div>
                `;
              }).join("")}
            </div>
          </div>
        </div>
      `;
    }

    function render() {
      const root = document.getElementById("appRoot");
      const homeBtn = document.getElementById("homeNavBtn");
      const backBtn = document.getElementById("topBackArrowBtn");
      applyFocusModeUI();

      if (state.view === "hub") {
        homeBtn.classList.add("hidden");
        if (backBtn) {
          backBtn.classList.add("hidden");
          backBtn.classList.remove("flex");
        }
        root.innerHTML = renderHubView();
      } else if (state.view === "term") {
        homeBtn.classList.remove("hidden");
        if (backBtn) {
          backBtn.classList.remove("hidden");
          backBtn.classList.add("flex");
        }
        root.innerHTML = renderTermView();
      } else if (state.view === "subject") {
        homeBtn.classList.remove("hidden");
        if (backBtn) {
          backBtn.classList.remove("hidden");
          backBtn.classList.add("flex");
        }
        root.innerHTML = renderSubjectView();
      } else if (state.view === "flashcards") {
        homeBtn.classList.remove("hidden");
        if (backBtn) {
          backBtn.classList.remove("hidden");
          backBtn.classList.add("flex");
        }
        root.innerHTML = renderFlashcardsView();
      } else if (state.view === "exam") {
        homeBtn.classList.remove("hidden");
        if (backBtn) {
          backBtn.classList.remove("hidden");
          backBtn.classList.add("flex");
        }
        if (state.activeExam && state.activeExam.examMode === "html" && state.activeExam.customHtml && state.mountedHtmlExamId === state.activeExam.id && document.getElementById("customExamFrame")) {
          return;
        }
        root.innerHTML = renderExamView();
        if (state.activeExam && state.activeExam.examMode === "html" && state.activeExam.customHtml) {
          const frame = document.getElementById("customExamFrame");
          if (frame) {
            state.mountedHtmlExamId = state.activeExam.id;
            frame.src = buildSafeHtmlBlobUrl(state.activeExam.customHtml);
          }
        }
      } else if (state.view === "results") {
        homeBtn.classList.remove("hidden");
        if (backBtn) {
          backBtn.classList.remove("hidden");
          backBtn.classList.add("flex");
        }
        root.innerHTML = renderResultsView();
      }
    }

    render();
    initCloudExamsSync();
  </script>
</body>
</html>
