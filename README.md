
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Syria Cash Points</title>

  <!-- Tailwind CSS (CDN) -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Nanoid for generating unique ref codes -->
  <script src="https://cdn.jsdelivr.net/npm/nanoid/nanoid.js"></script>

  <!-- Font Awesome for icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" integrity="sha512-iecdLmaskl7CVkqkXNQ/ZH/XLlvWZOJyj7Yy7tcenmpD1ypASozpmT/E0iPtmFIB46ZmdtAc9eNBvH0H/ZpiBw==" crossorigin="anonymous" referrerpolicy="no-referrer" />

  <style>
    body {
      background: linear-gradient(to bottom, #f0f2f5, #e0e7ff);
      max-width: 375px;
      margin: 0 auto;
      overflow-x: hidden;
      user-select: none;
      color: #111827;
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    body.dark {
      background: linear-gradient(to bottom, #1a202c, #2d3748);
      color: #e2e8f0;
    }
    .glass {
      background: rgba(255,255,255,0.9);
      backdrop-filter: blur(10px);
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      color: #111827;
    }
    body.dark .glass {
      background: rgba(45,55,72,0.9);
      color: #e2e8f0;
    }
    .btn {
      width: 100%;
      padding: 0.75rem;
      border-radius: 0.5rem;
      font-weight: 600;
      transition: all 0.3s;
      color: #fff;
    }
    .btn-primary {
      background: linear-gradient(to right, #1877f2, #3b82f6);
    }
    body.dark .btn-primary {
      background: linear-gradient(to right, #2b6cb0, #4c9be8);
    }
    .btn-primary:hover {
      background: linear-gradient(to right, #1659c7, #2563eb);
    }
    .btn-ghost {
      background: #e7f3ff;
      color: #1877f2;
    }
    body.dark .btn-ghost {
      background: #4a5568;
      color: #e2e8f0;
    }
    .input, select {
      width: 100%;
      padding: 0.75rem;
      border-radius: 0.5rem;
      background: #fff;
      border: 1px solid #d1d5db;
      color: #111827;
    }
    body.dark .input, body.dark select {
      background: #2d3748;
      border-color: #4a5568;
      color: #e2e8f0;
    }
    .card {
      background: rgba(255,255,255,0.9);
      border-radius: 0.75rem;
      padding: 1rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      color: #111827;
    }
    body.dark .card {
      background: rgba(30,41,59,0.8);
      color: #e2e8f0;
    }
    .tab {
      flex: 1;
      text-align: center;
      padding: 0.75rem;
      border-radius: 0.5rem;
      font-weight: 600;
      transition: all 0.3s;
      color: #606770;
    }
    .tab-active {
      background: linear-gradient(to right, #1877f2, #3b82f6);
      color: #fff;
    }
    .tab-inactive {
      background: rgba(255,255,255,0.1);
      color: #606770;
    }
    body.dark .tab-inactive {
      background: rgba(255,255,255,0.05);
      color: #e2e8f0;
    }
    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #333;
      color: #fff;
      padding: 12px 24px;
      border-radius: 8px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);
      display: none;
      z-index: 9999;
      text-align: center;
      font-size: 14px;
      max-width: 90%;
      min-width: 200px;
      transition: opacity 0.3s ease-in-out;
    }
    body.dark .toast {
      background: #4a5568;
      color: #e2e8f0;
    }
    .loader {
      display: none;
      border: 3px solid #f3f3f3;
      border-top: 3px solid #1877f2;
      border-radius: 50%;
      width: 24px;
      height: 24px;
      animation: spin 0.8s linear infinite;
      margin: auto;
      position: fixed;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 10000;
    }
    body.dark .loader {
      border: 3px solid #4a5568;
      border-top: 3px solid #63b3ed;
    }
    @keyframes spin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    .fade-in {
      animation: fadeIn 0.5s;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .form-container {
      transition: opacity 0.3s ease, transform 0.3s ease;
    }
    .form-hidden {
      opacity: 0;
      transform: translateY(10px);
      display: none;
    }
    .form-visible {
      opacity: 1;
      transform: translateY(0);
    }
    .toggle-switch {
      position: relative;
      display: inline-block;
      width: 48px;
      height: 24px;
    }
    .toggle-switch input {
      opacity: 0;
      width: 0;
      height: 0;
    }
    .slider {
      position: absolute;
      cursor: pointer;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
      background-color: #f0f2f5;
      transition: 0.4s;
      border-radius: 24px;
    }
    .slider:before {
      position: absolute;
      content: "";
      height: 20px;
      width: 20px;
      left: 2px;
      bottom: 2px;
      background-color: white;
      transition: 0.4s;
      border-radius: 50%;
    }
    input:checked + .slider {
      background-color: #1a202c;
    }
    input:checked + .slider:before {
      transform: translateX(24px);
    }
    .otp-timer {
      color: #606770;
      font-size: 14px;
      text-align: center;
      margin-top: 8px;
    }
    body.dark .otp-timer {
      color: #e2e8f0;
    }
    /* Additional beautiful styles */
    .icon {
      margin-left: 8px;
    }
    .balance-card {
      background: linear-gradient(to right, #1877f2, #3b82f6);
      color: #fff;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
    }
    body.dark .balance-card {
      background: linear-gradient(to right, #2b6cb0, #4c9be8);
    }
  </style>
</head>
<body class="text-gray-900 selection:bg-blue-200 selection:text-black">
  <!-- Loader -->
  <div id="globalLoader" class="loader"></div>

  <!-- Login Page -->
  <section id="loginPage" class="min-h-screen flex items-center justify-center p-4 fade-in">
    <div class="card max-w-md w-full">
      <div class="flex justify-center mb-6">
        <div class="w-16 h-16 rounded-full bg-blue-600 grid place-items-center font-black text-white text-3xl">S</div>
      </div>
      <h2 class="text-2xl font-bold text-center mb-6">Syria Cash Points</h2>

      <!-- Login Form -->
      <div id="loginForm" class="space-y-4 form-container form-visible">
        <input id="loginEmail" class="input" type="email" placeholder="البريد الإلكتروني">
        <input id="loginPass" class="input" type="password" placeholder="كلمة المرور">
        <button id="btnLogin" class="btn btn-primary">تسجيل الدخول</button>
        <button id="btnResetPass" class="btn btn-ghost text-base">نسيت كلمة المرور؟</button>
        <button id="tabRegister" class="btn btn-ghost text-base">إنشاء حساب جديد</button>
      </div>

      <!-- OTP Form for Password Reset -->
      <div id="otpForm" class="space-y-4 form-container form-hidden">
        <input id="otpEmail" class="input" type="email" placeholder="البريد الإلكتروني" disabled>
        <input id="otpCode" class="input" type="text" placeholder="أدخل رمز OTP (6 أرقام)">
        <p class="text-sm text-gray-600 text-center">تحقق من رمز التحقق في بريدك الإلكتروني أو خانة الرسائل المهملة</p>
        <button id="btnVerifyOtp" class="btn btn-primary">التحقق من الرمز</button>
        <button id="btnResendOtp" class="btn btn-ghost text-sm" disabled>إعادة إرسال OTP (60 ثانية)</button>
        <p id="otpTimer" class="otp-timer">الرمز صالح لـ 10:00 دقائق</p>
        <button id="backToLoginFromOtp" class="btn btn-ghost text-sm">العودة إلى تسجيل الدخول</button>
      </div>

      <!-- OTP Form for Signup -->
      <div id="signupOtpForm" class="space-y-4 form-container form-hidden">
        <input id="signupOtpEmail" class="input" type="email" placeholder="البريد الإلكتروني" disabled>
        <input id="signupOtpCode" class="input" type="text" placeholder="أدخل رمز OTP (6 أرقام)">
        <p class="text-sm text-gray-600 text-center">تحقق من رمز التحقق في بريدك الإلكتروني أو خانة الرسائل المهملات</p>
        <button id="btnVerifySignupOtp" class="btn btn-primary">التحقق من الرمز</button>
        <button id="btnResendSignupOtp" class="btn btn-ghost text-sm" disabled>إعادة إرسال OTP (60 ثانية)</button>
        <p id="signupOtpTimer" class="otp-timer">الرمز صالح لـ 10:00 دقائق</p>
        <button id="backToRegisterFromOtp" class="btn btn-ghost text-sm">العودة إلى إنشاء الحساب</button>
      </div>

      <!-- Reset Password Form -->
      <div id="resetPassForm" class="space-y-4 form-container form-hidden">
        <input id="newPass" class="input" type="password" placeholder="كلمة المرور الجديدة (6 محارف على الأقل)">
        <button id="btnConfirmNewPass" class="btn btn-primary">تأكيد كلمة المرور</button>
        <button id="backToLoginFromReset" class="btn btn-ghost text-sm">العودة إلى تسجيل الدخول</button>
      </div>

      <div class="flex items-center my-4">
        <div class="flex-grow h-px bg-gray-300"></div>
        <span class="mx-4 text-gray-500">أو</span>
        <div class="flex-grow h-px bg-gray-300"></div>
      </div>

      <!-- Register Form -->
      <div id="registerForm" class="space-y-4 form-container form-hidden">
        <input id="regEmail" class="input" type="email" placeholder="البريد الإلكتروني">
        <input id="regPass" class="input" type="password" placeholder="كلمة المرور (6 محارف على الأقل)">
        <input id="regConfirmPass" class="input" type="password" placeholder="تأكيد كلمة المرور">
        <button id="btnRegister" class="btn btn-primary">إنشاء حساب</button>
        <button id="backToLogin" class="btn btn-ghost text-sm">العودة إلى تسجيل الدخول</button>
      </div>

      <p class="text-xs text-gray-500 text-center mt-4">بالتسجيل، أنت توافق على شروط الخدمة وسياسة الخصوصية.</p>
    </div>
  </section>

  <!-- Main App -->
  <section id="mainApp" class="hidden fade-in">
    <header class="glass px-5 pt-6 pb-3 shadow">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-full bg-blue-600 grid place-items-center font-black text-white">S</div>
          <h1 class="text-xl font-extrabold">Syria Cash Points</h1>
        </div>
        <button id="btnSignOut" class="btn btn-ghost text-sm">تسجيل الخروج</button>
      </div>
    </header>

    <nav class="glass px-5 py-3 shadow fixed bottom-0 left-0 right-0 max-w-md mx-auto">
      <div class="grid grid-cols-4 gap-2">
        <button class="tab tab-active" data-tab="home">الرئيسية</button>
        <button class="tab tab-inactive" data-tab="earn">الأرباح</button>
        <button class="tab tab-inactive" data-tab="wallet">المحفظة</button>
        <button class="tab tab-inactive" data-tab="profile">الحساب</button>
      </div>
    </nav>

    <main class="p-5 space-y-4 pb-20">
      <section id="tab-home" class="space-y-4">
        <div class="card balance-card">
          <h3 class="font-bold mb-2">رصيدك الحالي (نقاط)</h3>
          <div class="text-3xl font-black" id="balance">0</div>
          <p class="text-xs text-white mt-2 opacity-80">كل 2000 نقطة = 0.1$</p>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div class="card">
            <h4 class="font-semibold mb-2"><i class="fas fa-calendar-day icon"></i>المهام اليومية</h4>
            <p class="text-sm text-gray-600 mb-3">ادخل يوميًا لتحصل على 400 نقطة.</p>
            <button id="btnDaily" class="btn btn-ghost">استلام المكافأة</button>
            <p id="dailyHint" class="text-xs text-gray-500 mt-2"></p>
          </div>
          <div class="card">
            <h4 class="font-semibold mb-2"><i class="fas fa-share-alt icon"></i>الإحالات</h4>
            <p class="text-sm text-gray-600 mb-3">شارك رابطك واكسب 500 نقطة لكل مستخدم يسجل باستخدام رابطك.</p>
            <button id="btnCopyRef" class="btn btn-ghost">نسخ رابط الإحالة</button>
            <p id="refCode" class="text-xs text-gray-500 mt-2 break-all"></p>
            <p id="referralCount" class="text-xs text-gray-500 mt-2">عدد الإحالات: 0</p>
          </div>
        </div>
      </section>

      <section id="tab-earn" class="hidden space-y-4">
        <div class="card">
          <h4 class="font-semibold mb-2"><i class="fas fa-video icon"></i>مشاهدة إعلان</h4>
          <p class="text-sm text-gray-600 mb-3">اضغط لتحصل على 200 نقطة (محاكاة).</p>
          <button id="btnWatchAd" class="btn btn-primary">شاهد إعلان</button>
          <p id="adHint" class="text-xs text-gray-500 mt-2"></p>
        </div>
      </section>

      <section id="tab-wallet" class="hidden space-y-4">
        <div class="card">
          <h4 class="font-semibold mb-2"><i class="fas fa-wallet icon"></i>سحب النقاط</h4>
          <input id="wdAmount" class="input mb-2" type="number" step="0.01" placeholder="المبلغ (دولار)">
          <select id="wdMethod" class="input mb-2">
            <option value="Syrian Wallet">محفظة محلية</option>
            <option value="USDT-TRC20">USDT (TRC20)</option>
            <option value="PayPal">PayPal</option>
          </select>
          <input id="wdAccount" class="input mb-3" type="text" placeholder="رقم الحساب">
          <button id="btnWithdraw" class="btn btn-primary">طلب السحب</button>
          <p class="text-xs text-gray-500 mt-2">يتم مراجعة الطلب خلال 48 ساعة.</p>
        </div>
        <div class="card">
          <h4 class="font-semibold mb-2"><i class="fas fa-history icon"></i>سجل العمليات</h4>
          <ul id="txList" class="text-sm text-gray-600 space-y-1"></ul>
        </div>
      </section>

      <section id="tab-profile" class="hidden space-y-4">
        <div class="card">
          <h4 class="font-semibold mb-2"><i class="fas fa-user icon"></i>معلومات الحساب</h4>
          <div class="text-sm text-gray-600 space-y-2">
            <p>المعرف: <span id="uid">جاري التحميل...</span></p>
            <p>البريد: <span id="email">جاري التحميل...</span></p>
            <p>تاريخ الإنشاء: <span id="createdAt">جاري التحميل...</span></p>
          </div>
        </div>
        <div class="card">
          <h4 class="font-semibold mb-2"><i class="fas fa-cog icon"></i>إعدادات</h4>
          <div class="space-y-3">
            <div class="flex items-center gap-2">
              <span>الوضع المظلم</span>
              <label class="toggle-switch">
                <input id="toggleDarkMode" type="checkbox">
                <span class="slider"></span>
              </label>
            </div>
            <button id="btnChangePass" class="btn btn-ghost">تغيير كلمة المرور</button>
            <button id="btnSignOut2" class="btn btn-ghost">تسجيل الخروج</button>
          </div>
        </div>
      </section>
    </main>
  </section>

  <div id="toast" class="toast"></div>

  <script>
    // Prevent text selection and context menu
    document.addEventListener('contextmenu', e => e.preventDefault());
    document.addEventListener('selectstart', e => e.preventDefault());

    // Supabase Configuration
    const supabaseUrl = 'https://jmlyufzcsqpwqfpnissr.supabase.co';
    const supabaseKey = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImptbHl1Znpjc3Fwd3FmcG5pc3NyIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NTcxNjQ1NjEsImV4cCI6MjA3Mjc0MDU2MX0._H4ypRA-0EDX_5bsH-q1RFe4qLSdO1iWw9YRH4xabWI';
    let supabase;

    // Initialize Supabase
    async function initSupabase() {
      try {
        const script = document.createElement('script');
        script.src = 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2';
        script.async = true;
        document.head.appendChild(script);
        await new Promise((resolve, reject) => {
          script.onload = resolve;
          script.onerror = () => reject(new Error('Failed to load Supabase'));
          setTimeout(() => reject(new Error('Supabase load timeout')), 5000);
        });
        supabase = window.supabase.createClient(supabaseUrl, supabaseKey, {
          auth: {
            persistSession: true,
            autoRefreshToken: false,
            detectSessionInUrl: true
          },
          realtime: {
            params: {
              eventsPerSecond: 10
            }
          }
        });
        console.log('Supabase initialized with autoRefreshToken disabled and realtime enabled');
        return true;
      } catch (e) {
        console.error('Supabase init error:', e);
        toast('فشل تحميل Supabase 😔');
        showLoader(false);
        return false;
      }
    }

    // UI Helpers
    const $ = s => document.querySelector(s);
    const $$ = s => document.querySelectorAll(s);
    const fmt = n => Number(n || 0).toFixed(0);

    function toast(message, duration = 3000) {
      const t = $('#toast');
      if (!t) return;
      t.textContent = message;
      t.style.display = 'block';
      t.style.opacity = '1';
      clearTimeout(t._timeout);
      t._timeout = setTimeout(() => {
        t.style.opacity = '0';
        setTimeout(() => t.style.display = 'none', 300);
      }, duration);
    }

    function showLoader(show) {
      const loader = $('#globalLoader');
      if (!loader) return;
      loader.style.display = show ? 'block' : 'none';
    }

    // Validate Email
    function isValidEmail(email) {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return emailRegex.test(email);
    }

    // Toggle Pages
    function togglePages(isLoggedIn) {
      const loginPage = $('#loginPage');
      const mainApp = $('#mainApp');
      if (loginPage && mainApp) {
        loginPage.classList.toggle('hidden', isLoggedIn);
        mainApp.classList.toggle('hidden', !isLoggedIn);
        if (isLoggedIn) mainApp.classList.add('fade-in');
      }
    }

    // Toggle Forms
    $('#tabRegister')?.addEventListener('click', () => {
      $('#loginForm').classList.remove('form-visible');
      $('#loginForm').classList.add('form-hidden');
      $('#registerForm').classList.remove('form-hidden');
      $('#registerForm').classList.add('form-visible');
      toast('إنشاء حساب جديد 📝');
    });

    $('#backToLogin')?.addEventListener('click', () => {
      $('#registerForm').classList.remove('form-visible');
      $('#registerForm').classList.add('form-hidden');
      $('#loginForm').classList.remove('form-hidden');
      $('#loginForm').classList.add('form-visible');
      toast('العودة إلى تسجيل الدخول 🔙');
    });

    $('#backToLoginFromOtp')?.addEventListener('click', () => {
      $('#otpForm').classList.remove('form-visible');
      $('#otpForm').classList.add('form-hidden');
      $('#loginForm').classList.remove('form-hidden');
      $('#loginForm').classList.add('form-visible');
      toast('العودة إلى تسجيل الدخول 🔙');
      clearInterval(window.otpTimerInterval);
      clearInterval(window.resendTimerInterval);
    });

    $('#backToRegisterFromOtp')?.addEventListener('click', () => {
      $('#signupOtpForm').classList.remove('form-visible');
      $('#signupOtpForm').classList.add('form-hidden');
      $('#registerForm').classList.remove('form-hidden');
      $('#registerForm').classList.add('form-visible');
      toast('العودة إلى إنشاء الحساب 🔙');
      clearInterval(window.signupOtpTimerInterval);
      clearInterval(window.resendSignupTimerInterval);
    });

    $('#backToLoginFromReset')?.addEventListener('click', () => {
      $('#resetPassForm').classList.remove('form-visible');
      $('#resetPassForm').classList.add('form-hidden');
      $('#loginForm').classList.remove('form-hidden');
      $('#loginForm').classList.add('form-visible');
      toast('العودة إلى تسجيل الدخول 🔙');
    });

    // OTP Resend Timer (Password Reset)
    function startResendTimer() {
      let seconds = 60;
      const btnResend = $('#btnResendOtp');
      btnResend.disabled = true;
      btnResend.textContent = `إعادة إرسال OTP (${seconds} ثانية)`;
      window.resendTimerInterval = setInterval(() => {
        seconds--;
        btnResend.textContent = `إعادة إرسال OTP (${seconds} ثانية)`;
        if (seconds <= 0) {
          clearInterval(window.resendTimerInterval);
          btnResend.textContent = 'إعادة إرسال OTP';
          btnResend.disabled = false;
        }
      }, 1000);
    }

    // OTP Validity Timer (Password Reset)
    function startOtpTimer() {
      let timeLeft = 10 * 60; // 10 minutes in seconds
      const timerEl = $('#otpTimer');
      window.otpTimerInterval = setInterval(() => {
        const minutes = Math.floor(timeLeft / 60);
        const seconds = timeLeft % 60;
        timerEl.textContent = `الرمز صالح لـ ${minutes}:${seconds.toString().padStart(2, '0')} دقائق`;
        timeLeft--;
        if (timeLeft < 0) {
          clearInterval(window.otpTimerInterval);
          timerEl.textContent = 'انتهت صلاحية الرمز';
        }
      }, 1000);
    }

    // OTP Resend Timer (Signup)
    function startResendSignupTimer() {
      let seconds = 60;
      const btnResend = $('#btnResendSignupOtp');
      btnResend.disabled = true;
      btnResend.textContent = `إعادة إرسال OTP (${seconds} ثانية)`;
      window.resendSignupTimerInterval = setInterval(() => {
        seconds--;
        btnResend.textContent = `إعادة إرسال OTP (${seconds} ثانية)`;
        if (seconds <= 0) {
          clearInterval(window.resendSignupTimerInterval);
          btnResend.textContent = 'إعادة إرسال OTP';
          btnResend.disabled = false;
        }
      }, 1000);
    }

    // OTP Validity Timer (Signup)
    function startSignupOtpTimer() {
      let timeLeft = 10 * 60; // 10 minutes in seconds
      const timerEl = $('#signupOtpTimer');
      window.signupOtpTimerInterval = setInterval(() => {
        const minutes = Math.floor(timeLeft / 60);
        const seconds = timeLeft % 60;
        timerEl.textContent = `الرمز صالح لـ ${minutes}:${seconds.toString().padStart(2, '0')} دقائق`;
        timeLeft--;
        if (timeLeft < 0) {
          clearInterval(window.signupOtpTimerInterval);
          timerEl.textContent = 'انتهت صلاحية الرمز';
        }
      }, 1000);
    }

    // Tabs Navigation
    $$('nav .tab').forEach(btn => {
      btn.addEventListener('click', async () => {
        const tabId = btn.dataset.tab;
        $$('main section').forEach(section => {
          section.classList.toggle('hidden', section.id !== `tab-${tabId}`);
          if (section.id === `tab-${tabId}`) section.classList.add('fade-in');
        });
        $$('nav .tab').forEach(b => {
          b.classList.toggle('tab-active', b.dataset.tab === tabId);
          b.classList.toggle('tab-inactive', b.dataset.tab !== tabId);
        });
        if (tabId === 'profile' && supabase) {
          const { data: user, error } = await supabase.auth.getUser();
          if (error || !user?.user) {
            toast('سجّل الدخول أولاً 😊');
            togglePages(false);
            return;
          }
          updateProfileData(user.user);
        }
      });
    });

    // Dark Mode
    $('#toggleDarkMode')?.addEventListener('change', () => {
      document.body.classList.toggle('dark');
      localStorage.setItem('theme', document.body.classList.contains('dark') ? 'dark' : 'light');
    });
    if (localStorage.getItem('theme') === 'dark') {
      document.body.classList.add('dark');
      $('#toggleDarkMode').checked = true;
    }

    // Update Profile Data
    async function updateProfileData(user) {
      console.log('Updating profile for user:', user.id);
      showLoader(true);
      const uidEl = $('#uid');
      const emailEl = $('#email');
      const createdAtEl = $('#createdAt');
      const refCodeEl = $('#refCode');
      const balanceEl = $('#balance');
      const referralCountEl = $('#referralCount');

      if (!uidEl || !emailEl || !createdAtEl || !refCodeEl || !balanceEl || !referralCountEl) {
        console.error('Missing profile elements');
        toast('خطأ في تحديث الواجهة 😔');
        showLoader(false);
        return;
      }

      uidEl.textContent = user.id || 'غير متوفر';
      emailEl.textContent = user.email || 'غير متوفر';
      createdAtEl.textContent = user.created_at ? new Date(user.created_at).toLocaleString('ar-EG') : 'غير متوفر';
      refCodeEl.textContent = location.origin + '/?ref=' + (user.id.slice(0, 6) || 'غير متوفر');
      balanceEl.textContent = '0';
      referralCountEl.textContent = 'عدد الإحالات: 0';

      const cached = localStorage.getItem('userCache');
      if (cached) {
        try {
          const data = JSON.parse(cached);
          if (Date.now() - data.timestamp < 24 * 60 * 60 * 1000) {
            console.log('Using cached data:', data);
            uidEl.textContent = data.id || 'غير متوفر';
            emailEl.textContent = data.email || 'غير متوفر';
            createdAtEl.textContent = data.created_at ? new Date(data.created_at).toLocaleString('ar-EG') : 'غير متوفر';
            refCodeEl.textContent = location.origin + '/?ref=' + (data.ref_code || data.id.slice(0, 6));
            balanceEl.textContent = fmt(data.balance || 0);
            referralCountEl.textContent = `عدد الإحالات: ${data.referral_count || 0}`;
          } else {
            localStorage.removeItem('userCache');
          }
        } catch (e) {
          console.error('Error parsing cache:', e);
          localStorage.removeItem('userCache');
        }
      }

      try {
        const { data: userData, error } = await supabase
          .from('users')
          .select('email, balance, created_at, ref_code')
          .eq('id', user.id)
          .single();

        if (error || !userData) {
          console.log('No user data, creating new record');
          const newRefCode = nanoid(6); // Use nanoid for unique ref_code
          const newUserData = {
            id: user.id,
            email: user.email || 'unknown@example.com',
            balance: 0,
            created_at: user.created_at || new Date().toISOString(),
            ref_code: newRefCode
          };
          const { error: upsertError } = await supabase
            .from('users')
            .upsert([newUserData], { onConflict: 'id' });
          if (upsertError) throw new Error('Failed to create user: ' + upsertError.message);

          uidEl.textContent = user.id;
          emailEl.textContent = newUserData.email;
          createdAtEl.textContent = new Date(newUserData.created_at).toLocaleString('ar-EG');
          refCodeEl.textContent = location.origin + '/?ref=' + newUserData.ref_code;
          balanceEl.textContent = '0';
          referralCountEl.textContent = 'عدد الإحالات: 0';
          localStorage.setItem('userCache', JSON.stringify({
            id: user.id,
            email: newUserData.email,
            created_at: newUserData.created_at,
            balance: 0,
            ref_code: newUserData.ref_code,
            referral_count: 0,
            timestamp: Date.now()
          }));
        } else {
          console.log('Fetched user data:', userData);
          uidEl.textContent = user.id;
          emailEl.textContent = userData.email;
          createdAtEl.textContent = new Date(userData.created_at).toLocaleString('ar-EG');
          refCodeEl.textContent = location.origin + '/?ref=' + (userData.ref_code || user.id.slice(0, 6));
          balanceEl.textContent = fmt(userData.balance || 0);

          // Fetch referral count
          const { data: referrals, error: refError } = await supabase
            .from('users')
            .select('id')
            .eq('referred_by', userData.ref_code || user.id.slice(0, 6));
          const referralCount = referrals ? referrals.length : 0;
          referralCountEl.textContent = `عدد الإحالات: ${referralCount}`;

          localStorage.setItem('userCache', JSON.stringify({
            id: user.id,
            email: userData.email,
            created_at: userData.created_at,
            balance: userData.balance,
            ref_code: userData.ref_code || user.id.slice(0, 6),
            referral_count: referralCount,
            timestamp: Date.now()
          }));
        }
        console.log('Profile updated successfully');

        // Setup realtime subscription for balance updates
        supabase.channel('users-balance').on('postgres_changes', { event: 'UPDATE', schema: 'public', table: 'users', filter: `id=eq.${user.id}` }, payload => {
          console.log('Realtime balance update:', payload);
          balanceEl.textContent = fmt(payload.new.balance);
          localStorage.setItem('userCache', JSON.stringify({
            ...JSON.parse(localStorage.getItem('userCache') || '{}'),
            balance: payload.new.balance,
            timestamp: Date.now()
          }));
          toast('تم تحديث الرصيد تلقائيًا! 🎉');
        }).subscribe();

      } catch (e) {
        console.error('Profile update error:', e);
        if (!cached) toast('فشل جلب بيانات الحساب 😔');
      } finally {
        showLoader(false);
      }
    }

    // Auth Actions
    $('#btnRegister')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#regEmail')?.value.trim();
      const pass = $('#regPass')?.value.trim();
      const confirmPass = $('#regConfirmPass')?.value.trim();
      if (!email || pass.length < 6 || confirmPass.length < 6) {
        toast('أدخل بريدًا إلكترونيًا وكلمة مرور (6 محارف على الأقل) 😊');
        return;
      }
      if (pass !== confirmPass) {
        toast('كلمتا المرور غير متطابقتين 🔐');
        return;
      }
      if (!isValidEmail(email)) {
        toast('البريد الإلكتروني غير صالح 📧');
        return;
      }
      const lastRegisterTime = localStorage.getItem('lastRegisterTime_' + email);
      if (lastRegisterTime && Date.now() - parseInt(lastRegisterTime) < 3600000) {
        toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
        return;
      }
      showLoader(true);
      try {
        console.log('Registering with email:', email);
        const { data, error } = await supabase.auth.signUp({
          email,
          password: pass,
          options: {
            emailRedirectTo: location.origin // Adjusted for AppCreator24 deployment
          }
        });
        if (error) {
          console.error('Register error details:', error);
          if (error.message.includes('rate limit')) {
            toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
            localStorage.setItem('lastRegisterTime_' + email, Date.now().toString());
          } else if (error.message.includes('already')) {
            toast('البريد مستخدم بالفعل 📧');
          } else {
            throw error;
          }
          showLoader(false);
          return;
        }
        localStorage.setItem('signupEmail', email);
        localStorage.setItem('signupPassword', pass);
        localStorage.setItem('lastRegisterTime_' + email, Date.now().toString());
        $('#registerForm').classList.remove('form-visible');
        $('#registerForm').classList.add('form-hidden');
        $('#signupOtpForm').classList.remove('form-hidden');
        $('#signupOtpForm').classList.add('form-visible');
        $('#signupOtpEmail').value = email;
        startResendSignupTimer();
        startSignupOtpTimer();
        toast('تم إرسال رمز OTP إلى بريدك 📧');
      } catch (e) {
        console.error('Register error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnVerifySignupOtp')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#signupOtpEmail')?.value.trim();
      const code = $('#signupOtpCode')?.value.trim();
      if (!email || !code || code.length !== 6 || !/^\d{6}$/.test(code)) {
        toast('أدخل رمز OTP مكون من 6 أرقام 😊');
        return;
      }
      showLoader(true);
      try {
        console.log('Verifying signup OTP for email:', email, 'Code:', code);
        const { data, error } = await supabase.auth.verifyOtp({
          email,
          token: code,
          type: 'signup'
        });
        if (error) {
          console.error('Verify signup OTP error details:', error);
          throw error;
        }
        const user = data.user;
        if (user) {
          const refCode = localStorage.getItem('referralCode'); // استرجاع رمز الإحالة
          const newRefCode = nanoid(6); // Use nanoid for unique ref_code
          const userData = {
            id: user.id,
            email,
            balance: 0,
            created_at: new Date().toISOString(),
            ref_code: newRefCode
          };
          if (refCode) {
            userData.referred_by = refCode; // إضافة رمز الإحالة
          }
          await supabase.from('users').upsert([userData], { onConflict: 'id' });
          
          // مكافأة المستخدم المُحيل إذا وجد
          if (refCode) {
            const { data: referrer, error: referrerError } = await supabase
              .from('users')
              .select('id, balance')
              .eq('ref_code', refCode)
              .single();
            if (referrer && !referrerError) {
              const referralPoints = 500; // عدد النقاط الممنوحة للإحالة (قابل للتعديل)
              await supabase
                .from('users')
                .update({ balance: referrer.balance + referralPoints })
                .eq('id', referrer.id);
              await supabase
                .from('transactions')
                .insert([{
                  user_id: referrer.id,
                  amount: referralPoints,
                  method: 'referral',
                  account: 'N/A',
                  status: 'completed',
                  created_at: new Date().toISOString()
                }]);
              console.log(`Added ${referralPoints} points to referrer ${referrer.id}`);
            }
          }

          localStorage.setItem('userCache', JSON.stringify({
            id: user.id,
            email,
            created_at: new Date().toISOString(),
            balance: 0,
            ref_code: newRefCode,
            referral_count: 0,
            timestamp: Date.now()
          }));
          localStorage.removeItem('signupEmail');
          localStorage.removeItem('signupPassword');
          localStorage.removeItem('referralCode'); // إزالة رمز الإحالة بعد الاستخدام
          $('#signupOtpForm').classList.remove('form-visible');
          $('#signupOtpForm').classList.add('form-hidden');
          $('#loginForm').classList.remove('form-hidden');
          $('#loginForm').classList.add('form-visible');
          clearInterval(window.signupOtpTimerInterval);
          clearInterval(window.resendSignupTimerInterval);
          toast('تم تأكيد الحساب بنجاح! سجل الدخول الآن ✅');
        }
      } catch (e) {
        console.error('Verify signup OTP error:', e.message, e);
        toast('رمز OTP غير صحيح أو منتهي الصلاحية 😔');
      } finally {
        showLoader(false);
      }
    });

    $('#btnResendSignupOtp')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#signupOtpEmail')?.value.trim();
      if (!email || !isValidEmail(email)) {
        toast('البريد الإلكتروني غير صالح 📧');
        return;
      }
      const lastRegisterTime = localStorage.getItem('lastRegisterTime_' + email);
      if (lastRegisterTime && Date.now() - parseInt(lastRegisterTime) < 3600000) {
        toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
        return;
      }
      showLoader(true);
      try {
        console.log('Resending signup OTP for email:', email);
        const password = localStorage.getItem('signupPassword');
        if (!password) {
          toast('خطأ: كلمة المرور غير متوفرة، حاول التسجيل من جديد 😔');
          $('#signupOtpForm').classList.remove('form-visible');
          $('#signupOtpForm').classList.add('form-hidden');
          $('#registerForm').classList.remove('form-hidden');
          $('#registerForm').classList.add('form-visible');
          showLoader(false);
          return;
        }
        const { error } = await supabase.auth.signUp({
          email,
          password,
          options: {
            emailRedirectTo: location.origin
          }
        });
        if (error) {
          console.error('Resend signup OTP error details:', error);
          if (error.message.includes('rate limit')) {
            toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
            localStorage.setItem('lastRegisterTime_' + email, Date.now().toString());
          } else if (error.message.includes('already')) {
            toast('البريد مستخدم بالفعل 📧');
          } else {
            throw error;
          }
          showLoader(false);
          return;
        }
        localStorage.setItem('lastRegisterTime_' + email, Date.now().toString());
        startResendSignupTimer();
        startSignupOtpTimer();
        toast('تم إعادة إرسال رمز OTP إلى بريدك 📧');
      } catch (e) {
        console.error('Resend signup OTP error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnLogin')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#loginEmail')?.value.trim();
      const pass = $('#loginPass')?.value.trim();
      if (!email || !pass) {
        toast('أدخل البريد وكلمة المرور 😊');
        return;
      }
      if (!isValidEmail(email)) {
        toast('البريد الإلكتروني غير صالح 📧');
        return;
      }
      showLoader(true);
      try {
        console.log('Logging in with email:', email);
        const { data, error } = await supabase.auth.signInWithPassword({ email, password: pass });
        if (error) {
          console.error('Login error details:', error);
          throw error;
        }
        if (!data.user.email_confirmed_at) {
          toast('يرجى تأكيد بريدك الإلكتروني أولاً 📧');
          showLoader(false);
          return;
        }
        togglePages(true);
        updateProfileData(data.user);
        toast('تسجيل دخول ناجح ✅');
      } catch (e) {
        console.error('Login error:', e.message, e);
        toast('بريد أو كلمة مرور غير صحيحة 😔');
      } finally {
        showLoader(false);
      }
    });

    $('#btnResetPass')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = prompt('أدخل بريدك الإلكتروني:')?.trim();
      if (!email) {
        toast('لم يتم إدخال بريد إلكتروني 😊');
        return;
      }
      if (!isValidEmail(email)) {
        toast('البريد الإلكتروني غير صالح 📧');
        return;
      }
      const lastResetTime = localStorage.getItem('lastResetTime_' + email);
      if (lastResetTime && Date.now() - parseInt(lastResetTime) < 3600000) {
        toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
        return;
      }
      showLoader(true);
      try {
        console.log('Attempting to reset password for email:', email);
        const { error } = await supabase.auth.resetPasswordForEmail(email, {
          redirectTo: location.origin
        });
        if (error) {
          console.error('Reset password error details:', error);
          if (error.message.includes('rate limit')) {
            toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
            localStorage.setItem('lastResetTime_' + email, Date.now().toString());
          } else {
            throw error;
          }
          showLoader(false);
          return;
        }
        localStorage.setItem('resetEmail', email);
        localStorage.setItem('lastResetTime_' + email, Date.now().toString());
        $('#loginForm').classList.remove('form-visible');
        $('#loginForm').classList.add('form-hidden');
        $('#otpForm').classList.remove('form-hidden');
        $('#otpForm').classList.add('form-visible');
        $('#otpEmail').value = email;
        startResendTimer();
        startOtpTimer();
        toast('تم إرسال رمز OTP إلى بريدك 📧');
      } catch (e) {
        console.error('Reset password error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnResendOtp')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#otpEmail')?.value.trim();
      if (!email || !isValidEmail(email)) {
        toast('البريد الإلكتروني غير صالح 📧');
        return;
      }
      const lastResetTime = localStorage.getItem('lastResetTime_' + email);
      if (lastResetTime && Date.now() - parseInt(lastResetTime) < 3600000) {
        toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
        return;
      }
      showLoader(true);
      try {
        console.log('Resending OTP for email:', email);
        const { error } = await supabase.auth.resetPasswordForEmail(email, {
          redirectTo: location.origin
        });
        if (error) {
          console.error('Resend OTP error details:', error);
          if (error.message.includes('rate limit')) {
            toast('تم تجاوز حد الرسائل، حاول بعد ساعة ⏳');
            localStorage.setItem('lastResetTime_' + email, Date.now().toString());
          } else {
            throw error;
          }
          showLoader(false);
          return;
        }
        localStorage.setItem('lastResetTime_' + email, Date.now().toString());
        startResendTimer();
        startOtpTimer();
        toast('تم إعادة إرسال رمز OTP إلى بريدك 📧');
      } catch (e) {
        console.error('Resend OTP error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnVerifyOtp')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const email = $('#otpEmail')?.value.trim();
      const code = $('#otpCode')?.value.trim();
      if (!email || !code || code.length !== 6 || !/^\d{6}$/.test(code)) {
        toast('أدخل رمز OTP مكون من 6 أرقام 😊');
        return;
      }
      showLoader(true);
      try {
        console.log('Verifying OTP for email:', email, 'Code:', code);
        const { error } = await supabase.auth.verifyOtp({
          email,
          token: code,
          type: 'recovery'
        });
        if (error) {
          console.error('Verify OTP error details:', error);
          throw error;
        }
        $('#otpForm').classList.remove('form-visible');
        $('#otpForm').classList.add('form-hidden');
        $('#resetPassForm').classList.remove('form-hidden');
        $('#resetPassForm').classList.add('form-visible');
        clearInterval(window.otpTimerInterval);
        clearInterval(window.resendTimerInterval);
        toast('رمز OTP صحيح! أدخل كلمة المرور الجديدة 🔐');
      } catch (e) {
        console.error('Verify OTP error:', e.message, e);
        toast('رمز OTP غير صحيح أو منتهي الصلاحية 😔');
      } finally {
        showLoader(false);
      }
    });

    $('#btnConfirmNewPass')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const newPass = $('#newPass')?.value.trim();
      if (!newPass || newPass.length < 6) {
        toast('كلمة المرور قصيرة جدًا 🔐');
        return;
      }
      showLoader(true);
      try {
        console.log('Updating password for user');
        const { error } = await supabase.auth.updateUser({ password: newPass });
        if (error) {
          console.error('Confirm new password error details:', error);
          throw error;
        }
        $('#resetPassForm').classList.remove('form-visible');
        $('#resetPassForm').classList.add('form-hidden');
        $('#loginForm').classList.remove('form-hidden');
        $('#loginForm').classList.add('form-visible');
        localStorage.removeItem('resetEmail');
        toast('تم تغيير كلمة المرور بنجاح ✅');
      } catch (e) {
        console.error('Confirm new password error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnChangePass')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const newPass = prompt('أدخل كلمة المرور الجديدة (6 محارف على الأقل):')?.trim();
      if (!newPass || newPass.length < 6) {
        toast('كلمة المرور قصيرة جدًا 🔐');
        return;
      }
      showLoader(true);
      try {
        console.log('Changing password via profile settings');
        const { error } = await supabase.auth.updateUser({ password: newPass });
        if (error) {
          console.error('Change password error details:', error);
          throw error;
        }
        toast('تم تغيير كلمة المرور بنجاح ✅');
      } catch (e) {
        console.error('Change password error:', e.message, e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    $('#btnSignOut')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      showLoader(true);
      try {
        await supabase.auth.signOut();
        localStorage.removeItem('userCache');
        togglePages(false);
        $('#uid').textContent = 'جاري التحميل...';
        $('#email').textContent = 'جاري التحميل...';
        $('#createdAt').textContent = 'جاري التحميل...';
        $('#balance').textContent = '0';
        $('#referralCount').textContent = 'عدد الإحالات: 0';
        toast('تم تسجيل الخروج 👋');
      } catch (e) {
        console.error('Sign out error:', e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });
    $('#btnSignOut2')?.addEventListener('click', () => $('#btnSignOut').click());

    // Daily Bonus
    $('#btnDaily')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      showLoader(true);
      try {
        const { data: user, error: userError } = await supabase.auth.getUser();
        if (userError || !user?.user) {
          toast('سجّل الدخول أولاً 😊');
          togglePages(false);
          showLoader(false);
          return;
        }
        if (!user.user.email_confirmed_at) {
          toast('يرجى تأكيد بريدك الإلكتروني أولاً 📧');
          togglePages(false);
          showLoader(false);
          return;
        }
        const { data, error } = await supabase
          .from('users')
          .select('last_daily, balance')
          .eq('id', user.user.id)
          .single();
        if (error) throw error;
        const lastDaily = data?.last_daily ? new Date(data.last_daily) : null;
        const now = new Date();
        if (lastDaily && lastDaily.toDateString() === now.toDateString()) {
          toast('لقد استلمت المكافأة اليومية بالفعل ✅');
          $('#dailyHint').textContent = 'لقد استلمت المكافأة اليومية';
          showLoader(false);
          return;
        }
        const { error: updateError } = await supabase
          .from('users')
          .update({ balance: data.balance + 400, last_daily: now.toISOString() })
          .eq('id', user.user.id);
        if (updateError) throw updateError;
        $('#balance').textContent = fmt(data.balance + 400);
        $('#dailyHint').textContent = '+400 نقاط مكافأة يومية 🎉';
        toast('تم استلام المكافأة اليومية 🎉');
        localStorage.setItem('userCache', JSON.stringify({
          ...JSON.parse(localStorage.getItem('userCache') || '{}'),
          balance: data.balance + 400,
          timestamp: Date.now()
        }));
      } catch (e) {
        console.error('Daily bonus error:', e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    // Referral Link
    $('#btnCopyRef')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      const { data: user, error } = await supabase.auth.getUser();
      if (error || !user?.user) {
        toast('سجّل الدخول أولاً 😊');
        togglePages(false);
        return;
      }
      if (!user.user.email_confirmed_at) {
        toast('يرجى تأكيد بريدك الإلكتروني أولاً 📧');
        togglePages(false);
        return;
      }
      const refLink = location.origin + '/?ref=' + user.user.id.slice(0, 6);
      try {
        await navigator.clipboard.writeText(refLink);
        toast('تم نسخ رابط الإحالة 📋');
      } catch (e) {
        console.error('Copy error:', e);
        toast('انسخ يدويًا: ' + refLink);
      }
    });

    // Watch Ad
    $('#btnWatchAd')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      showLoader(true);
      try {
        const { data: user, error: userError } = await supabase.auth.getUser();
        if (userError || !user?.user) {
          toast('سجّل الدخول أولاً 😊');
          togglePages(false);
          showLoader(false);
          return;
        }
        if (!user.user.email_confirmed_at) {
          toast('يرجى تأكيد بريدك الإلكتروني أولاً 📧');
          togglePages(false);
          showLoader(false);
          return;
        }
        const lastAd = localStorage.getItem('lastAd') ? new Date(parseInt(localStorage.getItem('lastAd'))) : null;
        const now = new Date();
        if (lastAd && now - lastAd < 60 * 1000) {
          toast(`انتظر ${Math.ceil((60 * 1000 - (now - lastAd)) / 1000)} ثوانٍ`);
          showLoader(false);
          return;
        }
        const { data, error } = await supabase
          .from('users')
          .select('balance')
          .eq('id', user.user.id)
          .single();
        if (error) throw error;
        const { error: updateError } = await supabase
          .from('users')
          .update({ balance: data.balance + 200 })
          .eq('id', user.user.id);
        if (updateError) throw updateError;
        $('#balance').textContent = fmt(data.balance + 200);
        localStorage.setItem('lastAd', Date.now());
        localStorage.setItem('userCache', JSON.stringify({
          ...JSON.parse(localStorage.getItem('userCache') || '{}'),
          balance: data.balance + 200,
          timestamp: Date.now()
        }));
        toast('+200 نقاط مضافة 🎉');
        $('#adHint').textContent = 'تمت العملية، حاول لاحقًا';
        setTimeout(() => $('#adHint').textContent = '', 60 * 1000);
      } catch (e) {
        console.error('Ad error:', e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    // Withdraw
    $('#btnWithdraw')?.addEventListener('click', async () => {
      if (!supabase) return toast('فشل تحميل Supabase 😔');
      showLoader(true);
      try {
        const { data: user, error: userError } = await supabase.auth.getUser();
        if (userError || !user?.user) {
          toast('سجّل الدخول أولاً 😊');
          togglePages(false);
          showLoader(false);
          return;
        }
        if (!user.user.email_confirmed_at) {
          toast('يرجى تأكيد بريدك الإلكتروني أولاً 📧');
          togglePages(false);
          showLoader(false);
          return;
        }
        const amount = parseFloat($('#wdAmount')?.value);
        const method = $('#wdMethod')?.value;
        const account = $('#wdAccount')?.value?.trim();
        if (!amount || amount <= 0 || !account) {
          toast('أدخل مبلغًا وحسابًا صحيحًا 😊');
          showLoader(false);
          return;
        }
        const { data, error } = await supabase
          .from('users')
          .select('balance')
          .eq('id', user.user.id)
          .single();
        if (error) throw error;
        const pointsNeeded = amount * 20000;
        if (data.balance < pointsNeeded) {
          toast('رصيدك غير كافٍ ⚠️');
          showLoader(false);
          return;
        }
        const { error: updateError } = await supabase
          .from('users')
          .update({ balance: data.balance - pointsNeeded })
          .eq('id', user.user.id);
        if (updateError) throw updateError;
        const { error: txError } = await supabase
          .from('transactions')
          .insert([{
            user_id: user.user.id,
            amount: -pointsNeeded,
            method,
            account,
            status: 'pending',
            created_at: new Date().toISOString()
          }]);
        if (txError) throw txError;
        $('#balance').textContent = fmt(data.balance - pointsNeeded);
        localStorage.setItem('userCache', JSON.stringify({
          ...JSON.parse(localStorage.getItem('userCache') || '{}'),
          balance: data.balance - pointsNeeded,
          timestamp: Date.now()
        }));
        toast('تم إرسال طلب السحب ✅');
        $('#wdAmount').value = '';
        $('#wdAccount').value = '';
        updateTransactionHistory(user.user.id);
      } catch (e) {
        console.error('Withdraw error:', e);
        toast('خطأ: ' + (e.message || 'غير معروف'));
      } finally {
        showLoader(false);
      }
    });

    // Transaction History
    async function updateTransactionHistory(userId) {
      const txList = $('#txList');
      if (!txList) return;
      try {
        const { data, error } = await supabase
          .from('transactions')
          .select('*')
          .eq('user_id', userId)
          .order('created_at', { ascending: false });
        if (error) throw error;
        txList.innerHTML = data.length
          ? data.map(tx => `<li>${new Date(tx.created_at).toLocaleString('ar-EG')}: ${tx.amount} نقاط (${tx.method}, ${tx.status})</li>`).join('')
          : '<li>لا توجد عمليات</li>';
      } catch (e) {
        console.error('Transaction history error:', e);
        txList.innerHTML = '<li>خطأ في جلب السجل</li>';
      }
    }

    // Handle Email Confirmation Redirect (Deprecated)
    async function handleAuthRedirect() {
      const urlParams = new URLSearchParams(window.location.search);
      const accessToken = urlParams.get('access_token');
      const refreshToken = urlParams.get('refresh_token');
      const type = urlParams.get('type');

      if (accessToken && refreshToken && type === 'signup') {
        try {
          const { error } = await supabase.auth.setSession({
            access_token: accessToken,
            refresh_token: refreshToken
          });
          if (error) throw error;
          const { data: user } = await supabase.auth.getUser();
          if (user?.user) {
            togglePages(true);
            updateProfileData(user.user);
            toast('تم تأكيد الحساب بنجاح ✅');
            window.history.replaceState({}, document.title, location.pathname);
          }
        } catch (e) {
          console.error('Auth redirect error:', e);
          toast('خطأ في تأكيد الحساب 😔');
        }
      }
    }

    // Initialize App
    async function init() {
      if (!(await initSupabase())) return;

      // التقاط رمز الإحالة من عنوان URL
      const urlParams = new URLSearchParams(window.location.search);
      const refCode = urlParams.get('ref');
      if (refCode) {
        localStorage.setItem('referralCode', refCode); // تخزين رمز الإحالة مؤقتًا
      }

      await handleAuthRedirect();
      const { data: session, error: sessionError } = await supabase.auth.getSession();
      if (sessionError) {
        console.error('Session error:', sessionError);
        togglePages(false);
        return;
      }
      if (session?.session?.user && session.session.user.email_confirmed_at) {
        console.log('Restored session for user:', session.session.user.id);
        togglePages(true);
        await updateProfileData(session.session.user);
        await updateTransactionHistory(session.session.user.id);
      } else {
        togglePages(false);
      }
    }

    document.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
