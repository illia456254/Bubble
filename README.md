<!DOCTYPE html>
<html lang="ru" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bubble Bank — Платформа команды</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-page: #f1f5f9;
      --bg-card: #ffffff;
      --bg-sub: #f8fafc;
      --text-main: #0f172a;
      --text-muted: #64748b;
      --border-col: #e2e8f0;
      --accent: #2563eb;
      --accent-hover: #1d4ed8;
    }
    html[data-theme="dark"] {
      --bg-page: #0b1120;
      --bg-card: #111827;
      --bg-sub: #1e293b;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border-col: #334155;
      --accent: #3b82f6;
      --accent-hover: #2563eb;
    }
    * {
      box-sizing: border-box;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100vh;
      background-color: var(--bg-page);
      color: var(--text-main);
      transition: background-color 0.2s ease, color 0.2s ease;
    }
    .bb-card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-col);
      border-radius: 1.5rem;
    }
    .bb-sub {
      background-color: var(--bg-sub);
      border: 1px solid var(--border-col);
      border-radius: 1rem;
    }
    .bb-input {
      background-color: var(--bg-sub);
      color: var(--text-main);
      border: 1px solid var(--border-col);
      border-radius: 0.875rem;
      padding: 0.65rem 0.9rem;
      font-size: 0.875rem;
      width: 100%;
      outline: none;
      transition: border-color 0.15s ease;
    }
    .bb-input:focus {
      border-color: var(--accent);
    }
    .bb-btn {
      border-radius: 0.875rem;
      font-weight: 700;
      font-size: 0.875rem;
      padding: 0.65rem 1.1rem;
      cursor: pointer;
      transition: transform 0.1s ease, opacity 0.15s ease, background-color 0.15s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      user-select: none;
    }
    .bb-btn:active {
      transform: scale(0.98);
    }
    .bb-btn-primary {
      background-color: var(--accent);
      color: #ffffff;
    }
    .bb-btn-primary:hover {
      background-color: var(--accent-hover);
    }
    .bb-btn-soft {
      background-color: var(--bg-sub);
      color: var(--text-main);
      border: 1px solid var(--border-col);
    }
    .bb-btn-soft:hover {
      opacity: 0.88;
    }
    .bb-tab-active {
      background-color: var(--accent) !important;
      color: #ffffff !important;
      border-color: var(--accent) !important;
    }
    .virtual-card {
      background: linear-gradient(135deg, #1d4ed8 0%, #2563eb 50%, #0ea5e9 100%);
      color: #ffffff;
      border-radius: 1.5rem;
      box-shadow: 0 12px 30px -10px rgba(37, 99, 235, 0.45);
    }
    .virtual-card-premium {
      background: linear-gradient(135deg, #0f172a 0%, #312e81 55%, #b45309 100%);
      color: #ffffff;
      border-radius: 1.5rem;
      box-shadow: 0 14px 32px -10px rgba(180, 83, 9, 0.45);
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body>
  <!-- Зелёные всплывающие уведомления -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Модальное окно постоянных уведомлений (колокольчик) -->
  <div id="notifModal" class="hidden fixed inset-0 z-40 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bb-card w-full max-w-lg p-5 sm:p-6 shadow-2xl max-h-[85vh] flex flex-col">
      <div class="flex items-center justify-between gap-2 pb-3 border-b" style="border-color: var(--border-col);">
        <h3 class="text-lg font-extrabold" data-i18n="notifTitle">Уведомления</h3>
        <div class="flex items-center gap-2">
          <button type="button" id="btnMarkAllNotifRead" class="bb-btn bb-btn-soft text-xs py-1.5 px-3" data-i18n="markAllRead">Прочитать все</button>
          <button type="button" id="btnClearAllNotif" class="bb-btn text-xs py-1.5 px-3 bg-rose-100 text-rose-700" data-i18n="clearAll">Очистить</button>
          <button type="button" id="btnCloseNotifModal" class="bb-btn bb-btn-soft text-xs py-1.5 px-3">✕</button>
        </div>
      </div>
      <div id="notifListContainer" class="mt-4 space-y-2.5 overflow-y-auto flex-1 pr-1"></div>
    </div>
  </div>

  <!-- Модальное окно двухшагового подтверждения удаления аккаунта -->
  <div id="deleteConfirmModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bb-card w-full max-w-md p-6 shadow-2xl space-y-4">
      <div class="w-12 h-12 rounded-2xl bg-rose-100 text-rose-600 flex items-center justify-center text-xl font-extrabold">!</div>
      <h3 id="deleteModalTitle" class="text-lg font-extrabold text-rose-600">Подтверждение удаления</h3>
      <p id="deleteModalText" class="text-sm" style="color: var(--text-muted);"></p>
      <div class="flex items-center justify-end gap-2 pt-2">
        <button type="button" id="btnCancelDeleteModal" class="bb-btn bb-btn-soft">Отмена</button>
        <button type="button" id="btnConfirmDeleteStep" class="bb-btn bg-rose-600 hover:bg-rose-700 text-white">Подтвердить</button>
      </div>
    </div>
  </div>

  <!-- Верхняя шапка -->
  <header class="sticky top-0 z-30 border-b backdrop-blur-md" style="background-color: var(--bg-card); border-color: var(--border-col);">
    <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-2xl bg-blue-600 text-white flex items-center justify-center font-extrabold text-lg shadow-sm">B</div>
        <div>
          <div class="font-extrabold text-base sm:text-lg leading-tight tracking-tight">Bubble Bank</div>
          <div class="text-xs flex items-center gap-2 flex-wrap" style="color: var(--text-muted);">
            <span class="inline-flex items-center gap-1.5">
              <span id="syncStatusDot" class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
              <span id="syncStatusText" data-i18n="syncReady">Firebase подключён</span>
            </span>
            <span id="headerAdminGmailBadge" class="hidden px-2 py-0.5 rounded-md bg-blue-50 text-blue-700 font-semibold"></span>
          </div>
        </div>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <!-- Переключатель 4 языков -->
        <div class="flex items-center rounded-xl p-1 border" style="background-color: var(--bg-sub); border-color: var(--border-col);">
          <button type="button" data-set-lang="ru" class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition">RU</button>
          <button type="button" data-set-lang="ua" class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition">UA</button>
          <button type="button" data-set-lang="de" class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition">DE</button>
          <button type="button" data-set-lang="en" class="lang-btn px-2.5 py-1 rounded-lg text-xs font-bold transition">EN</button>
        </div>

        <!-- Переключение темы -->
        <button type="button" id="btnToggleTheme" class="bb-btn bb-btn-soft px-3 py-2 text-xs">
          <span id="themeIcon">🌙</span>
          <span id="themeLabel" class="hidden sm:inline" data-i18n="themeDark">Тёмная</span>
        </button>

        <!-- Колокольчик уведомлений -->
        <button type="button" id="btnOpenNotif" class="hidden bb-btn bb-btn-soft px-3 py-2 text-xs relative">
          <span>🔔</span>
          <span id="notifBadge" class="hidden px-1.5 py-0.5 text-[10px] font-extrabold rounded-full bg-rose-600 text-white">0</span>
        </button>

        <!-- Выход -->
        <button type="button" id="btnLogout" class="hidden bb-btn bg-rose-50 text-rose-600 border border-rose-200 px-3 py-2 text-xs hover:bg-rose-100" data-i18n="logout">
          Выйти
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 py-6">
    <!-- ЭКРАН ВХОДА И РЕГИСТРАЦИИ -->
    <section id="authSection" class="max-w-md mx-auto mt-6 sm:mt-10">
      <div class="bb-card p-6 sm:p-8 shadow-sm space-y-6">
        <div class="text-center space-y-1">
          <div class="w-14 h-14 rounded-2xl bg-blue-600 text-white flex items-center justify-center font-extrabold text-2xl mx-auto mb-3 shadow-md">B</div>
          <h1 class="text-2xl font-extrabold tracking-tight">Bubble Bank</h1>
          <p class="text-xs sm:text-sm" style="color: var(--text-muted);" data-i18n="authSubtitle">Внутренний банк и рабочая платформа команды</p>
        </div>

        <div class="grid grid-cols-2 gap-2 p-1 rounded-2xl border" style="background-color: var(--bg-sub); border-color: var(--border-col);">
          <button type="button" id="tabLoginBtn" class="bb-btn py-2 text-xs bb-tab-active" data-i18n="tabLogin">Вход</button>
          <button type="button" id="tabRegisterBtn" class="bb-btn py-2 text-xs" style="color: var(--text-muted);" data-i18n="tabRegister">Регистрация</button>
        </div>

        <div id="loginFormBox" class="space-y-4">
          <div>
            <label class="block text-xs font-bold mb-1.5" data-i18n="labelLogin">Логин</label>
            <input type="text" id="loginInput" class="bb-input" autocomplete="off" />
          </div>
          <div>
            <label class="block text-xs font-bold mb-1.5" data-i18n="labelPassword">Пароль</label>
            <input type="password" id="passwordInput" class="bb-input" autocomplete="off" />
          </div>
          <button type="button" id="btnSubmitLogin" class="bb-btn bb-btn-primary w-full py-3" data-i18n="btnSignIn">Войти в аккаунт</button>
        </div>

        <div id="registerFormBox" class="hidden space-y-3.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="labelFirstName">Имя</label>
              <input type="text" id="regFirstName" class="bb-input" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="labelLastName">Фамилия</label>
              <input type="text" id="regLastName" class="bb-input" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1" data-i18n="labelLogin">Логин для входа</label>
            <input type="text" id="regLogin" class="bb-input" />
          </div>
          <div>
            <label class="block text-xs font-bold mb-1" data-i18n="labelPassword">Пароль</label>
            <input type="password" id="regPassword" class="bb-input" />
          </div>
          <div>
            <label class="block text-xs font-bold mb-1" data-i18n="labelGmailOpt">Gmail (необязательно)</label>
            <input type="email" id="regGmail" class="bb-input" placeholder="name@gmail.com" />
          </div>
          <button type="button" id="btnSubmitRegister" class="bb-btn bb-btn-primary w-full py-3" data-i18n="btnCreateAcc">Создать аккаунт</button>
        </div>
      </div>
    </section>

    <!-- КАБИНЕТ УЧАСТНИКА -->
    <section id="userSection" class="hidden space-y-6">
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
        <button type="button" data-user-tab="wallet" class="user-nav-btn bb-btn bb-btn-soft whitespace-nowrap bb-tab-active" data-i18n="navWallet">Карта и Переводы</button>
        <button type="button" data-user-tab="shop" class="user-nav-btn bb-btn bb-btn-soft whitespace-nowrap">
          <span data-i18n="navShop">Магазин, Корзина и Обмен</span>
          <span id="userCartNavBadge" class="hidden px-2 py-0.5 text-[11px] font-extrabold rounded-full bg-emerald-500 text-white">0</span>
        </button>
        <button type="button" data-user-tab="shoots" class="user-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="navShoots">Съёмки и Сценарии</button>
        <button type="button" data-user-tab="mail" class="user-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="navMail">Почта и Поддержка</button>
        <button type="button" data-user-tab="profile" class="user-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="navProfile">Профиль и Google</button>
      </div>

      <!-- Вкладка 1: Карта и Переводы -->
      <div id="userTab-wallet" class="user-tab-pane space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div id="userVirtualCard" class="virtual-card p-6 sm:p-7 flex flex-col justify-between min-h-[215px]">
            <div class="flex items-center justify-between">
              <span class="font-extrabold tracking-wider text-sm uppercase opacity-90">BUBBLE BANK CARD</span>
              <span id="userCardPremiumBadge" class="hidden px-3 py-1 rounded-full text-xs font-extrabold bg-amber-400 text-slate-950">★ BUBBLE PREMIUM</span>
            </div>
            <div class="my-4">
              <div class="text-xs opacity-80" data-i18n="currentBalance">Текущий баланс</div>
              <div class="text-3xl sm:text-4xl font-extrabold tracking-tight mt-0.5"><span id="userBalanceValue">0</span> BC</div>
            </div>
            <div class="flex items-end justify-between gap-2 pt-2 border-t border-white/20">
              <div>
                <div class="text-[11px] opacity-75" data-i18n="cardHolder">Владелец</div>
                <div id="userCardHolderName" class="font-bold text-sm sm:text-base">—</div>
              </div>
              <div class="text-right">
                <div class="text-[11px] opacity-75" data-i18n="cardNumber">Номер карты</div>
                <div id="userCardNumberDisplay" class="font-mono font-bold text-sm sm:text-base tracking-wider">0000 0000 0000 0000</div>
              </div>
            </div>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="transferTitle">Перевод Bubble Coins</h3>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="selectRecipient">Получатель</label>
              <select id="transferRecipientSelect" class="bb-input"></select>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="amountBc">Сумма (BC)</label>
              <input type="number" id="transferAmountInput" min="1" class="bb-input" placeholder="50" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="comment">Комментарий</label>
              <input type="text" id="transferCommentInput" class="bb-input" placeholder="За помощь со съёмкой" />
            </div>
            <button type="button" id="btnSendTransfer" class="bb-btn bb-btn-primary w-full" data-i18n="sendTransferBtn">Отправить перевод</button>
          </div>
        </div>

        <div class="bb-card p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-base font-extrabold" data-i18n="historyTitle">История операций</h3>
            <button type="button" id="btnCleanUserHistory" class="bb-btn bb-btn-soft text-xs py-1.5 px-3" data-i18n="cleanBroken">Очистить битые записи</button>
          </div>
          <div id="userHistoryList" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Вкладка 2: Магазин, Корзина, Бабл Премиум и Обмен -->
      <div id="userTab-shop" class="user-tab-pane hidden space-y-6">
        <!-- Карточка Бабл Премиум (что даёт + купить) -->
        <div class="bb-card p-5 sm:p-6 border-amber-300 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-extrabold mb-1">★ BUBBLE PREMIUM</div>
              <h3 class="text-lg font-extrabold" data-i18n="premiumCardTitle">Подписка Бабл Премиум и её преимущества</h3>
            </div>
            <div id="userPremiumActionArea"></div>
          </div>
          <div id="userPremiumPerksList" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5"></div>
        </div>

        <!-- КОРЗИНА ПОКУПОК УЧАСТНИКА -->
        <div class="bb-card p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-base font-extrabold">🛒 <span data-i18n="myCartTitle">Моя корзина</span> (<span id="cartHeaderCount">0</span>)</h3>
            <button type="button" id="btnClearCart" class="bb-btn bb-btn-soft text-xs py-1.5 px-3" data-i18n="clearCart">Очистить корзину</button>
          </div>

          <div id="userCartItemsContainer" class="space-y-2.5"></div>

          <div id="userCartCheckoutPanel" class="hidden pt-3 border-t space-y-4" style="border-color: var(--border-col);">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="space-y-2">
                <label class="block text-xs font-bold" data-i18n="promoInCart">Промокод (бонус BC, скидка или бесплатный Премиум)</label>
                <div class="flex gap-2">
                  <input type="text" id="userPromoInput" class="bb-input uppercase" placeholder="BUBBLE2026" />
                  <button type="button" id="btnApplyPromo" class="bb-btn bb-btn-soft whitespace-nowrap" data-i18n="activate">Применить</button>
                </div>
                <div id="userActiveDiscountBanner" class="hidden p-2.5 rounded-xl bg-emerald-50 text-emerald-800 text-xs font-bold border border-emerald-200"></div>
              </div>

              <div class="space-y-2">
                <label class="block text-xs font-bold" data-i18n="deliveryAddressLabel">Адрес или комментарий к доставке заказа</label>
                <input type="text" id="cartDeliveryAddressInput" class="bb-input" placeholder="Например: передать на следующей съёмке / адрес" />
              </div>
            </div>

            <div class="bb-sub p-4 flex flex-wrap items-center justify-between gap-4">
              <div class="space-y-1 text-xs">
                <div>Товары: <b id="cartSubtotalText">0 BC</b></div>
                <div>Доставка: <b id="cartDeliveryFeeText">0 BC</b></div>
                <div class="text-sm font-extrabold text-blue-600 pt-1">Итого к оплате: <span id="cartGrandTotalText">0 BC</span></div>
              </div>
              <button type="button" id="btnCheckoutCart" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white py-3 px-6" data-i18n="checkoutBtn">Оформить и оплатить заказ</button>
            </div>
          </div>
        </div>

        <!-- Витрина магазина -->
        <div class="bb-card p-5 sm:p-6 space-y-4">
          <h3 class="text-base font-extrabold" data-i18n="shopProductsTitle">Магазин наград и товаров</h3>
          <div id="userShopGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </div>

        <!-- Двусторонний обмен валют -->
        <div class="bb-card p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-base font-extrabold" data-i18n="exchangeTitle">Обмен валют (BC ↔ EUR)</h3>
            <span id="exchangeRateBadge" class="text-xs font-bold px-2.5 py-1 rounded-lg bg-blue-50 text-blue-700"></span>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="exchangeDir">Направление</label>
              <select id="exchangeDirectionSelect" class="bb-input">
                <option value="bc_to_eur">BC → EUR (Вывод в евро)</option>
                <option value="eur_to_bc">EUR → BC (Пополнение BC)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="exchangeAmount">Сумма</label>
              <input type="number" id="exchangeAmountInput" min="1" step="any" class="bb-input" placeholder="100" />
            </div>
          </div>
          <div class="bb-sub p-3 text-xs font-bold flex items-center justify-between">
            <span data-i18n="youWillGet">К получению:</span>
            <span id="exchangePreviewResult" class="text-blue-600 text-sm">0</span>
          </div>
          <button type="button" id="btnSubmitExchange" class="bb-btn bb-btn-primary w-full" data-i18n="submitExchange">Отправить заявку на обмен</button>
        </div>

        <!-- Тарифы и мои заказы -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3">
            <h3 class="text-base font-extrabold" data-i18n="tariffsTitle">Тарифы начислений и карт</h3>
            <div id="userTariffsList" class="space-y-2"></div>
          </div>
          <div class="bb-card p-5 sm:p-6 space-y-3">
            <h3 class="text-base font-extrabold" data-i18n="myOrdersTitle">Мои заказы и заявки на обмен</h3>
            <div id="userOrdersList" class="space-y-2.5"></div>
          </div>
        </div>
      </div>

      <!-- Вкладка 3: Съёмки и Сценарии -->
      <div id="userTab-shoots" class="user-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="shootsSchedule">Расписание съёмок и встреч</h3>
            <div id="userShootsList" class="space-y-3"></div>
          </div>
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="scriptsList">Сценарии и задания команды</h3>
            <div id="userScriptsList" class="space-y-3"></div>
          </div>
        </div>
      </div>

      <!-- Вкладка 4: Почта и Поддержка -->
      <div id="userTab-mail" class="user-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="sendMailTitle">Отправить сообщение и письмо на Gmail</h3>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="recipient">Кому</label>
              <select id="userMailRecipientSelect" class="bb-input"></select>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="subject">Тема</label>
              <input type="text" id="userMailSubject" class="bb-input" placeholder="Вопрос по сценарию" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="messageText">Текст сообщения</label>
              <textarea id="userMailBody" rows="3" class="bb-input" placeholder="Напишите ваше сообщение..."></textarea>
            </div>
            <button type="button" id="btnUserSendMail" class="bb-btn bb-btn-primary w-full" data-i18n="sendMailBtn">Отправить на сайт и Gmail</button>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="supportTitle">Поддержка (Support)</h3>
            <p class="text-xs" style="color: var(--text-muted);" data-i18n="supportDesc">Если что-то работает не так или нужна помощь — напишите сюда. Обращение улетит администратору на сайт и на его Gmail.</p>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="issueTitle">Тема обращения</label>
              <input type="text" id="supportSubjectInput" class="bb-input" placeholder="Проблема с заказом / балансом" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="issueDetails">Описание проблемы</label>
              <textarea id="supportBodyInput" rows="3" class="bb-input" placeholder="Опишите подробно..."></textarea>
            </div>
            <button type="button" id="btnSendSupport" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white w-full" data-i18n="sendSupportBtn">Отправить в поддержку</button>
          </div>
        </div>

        <div class="bb-card p-5 sm:p-6 space-y-4">
          <h3 class="text-base font-extrabold" data-i18n="inboxTitle">Входящие сообщения</h3>
          <div id="userInboxList" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Вкладка 5: Профиль и Google -->
      <div id="userTab-profile" class="user-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="personalData">Личные данные и пароль</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold mb-1" data-i18n="labelFirstName">Имя</label>
                <input type="text" id="profFirstName" class="bb-input" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1" data-i18n="labelLastName">Фамилия</label>
                <input type="text" id="profLastName" class="bb-input" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="newPassword">Новый пароль (оставьте пустым, если не меняете)</label>
              <input type="password" id="profNewPassword" class="bb-input" />
            </div>
            <button type="button" id="btnSaveUserBio" class="bb-btn bb-btn-primary" data-i18n="saveChanges">Сохранить изменения</button>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="googleSyncTitle">Привязка Gmail для уведомлений</h3>
            <div>
              <label class="block text-xs font-bold mb-1">Ваш Gmail</label>
              <input type="email" id="profGmailInput" class="bb-input" placeholder="example@gmail.com" />
            </div>
            <label class="flex items-center gap-2 text-xs font-semibold cursor-pointer">
              <input type="checkbox" id="profNotifyGmailCheck" class="w-4 h-4 rounded" />
              <span data-i18n="receiveGmailCheck">Получать уведомления о начислениях, письмах и съёмках на Gmail</span>
            </label>
            <div class="flex flex-wrap items-center gap-2.5">
              <button type="button" id="btnSaveUserGmail" class="bb-btn bb-btn-primary" data-i18n="saveGmail">Сохранить Gmail</button>
              <button type="button" id="btnUnlinkUserGmail" class="bb-btn bg-rose-50 text-rose-600 border border-rose-200 hover:bg-rose-100" data-i18n="unlinkGmail">Отвязать Gmail</button>
            </div>
          </div>
        </div>

        <div class="bb-card p-5 sm:p-6 border-rose-300 flex flex-wrap items-center justify-between gap-4">
          <div>
            <h4 class="text-sm font-extrabold text-rose-600" data-i18n="dangerZone">Удаление аккаунта</h4>
            <p class="text-xs" style="color: var(--text-muted);" data-i18n="dangerZoneDesc">Ваш аккаунт, карта и баланс будут безвозвратно удалены после двойного подтверждения.</p>
          </div>
          <button type="button" id="btnUserSelfDelete" class="bb-btn bg-rose-600 hover:bg-rose-700 text-white text-xs" data-i18n="deleteMyAccount">Удалить мой аккаунт</button>
        </div>
      </div>
    </section>

    <!-- ПАНЕЛЬ АДМИНИСТРАТОРА -->
    <section id="adminSection" class="hidden space-y-6">
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
        <button type="button" data-admin-tab="members" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap bb-tab-active" data-i18n="admNavMembers">Участники и Баланс</button>
        <button type="button" data-admin-tab="orders" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="admNavOrders">Заказы и Обмены</button>
        <button type="button" data-admin-tab="shop" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="admNavShop">Магазин, Премиум и Доставка</button>
        <button type="button" data-admin-tab="shoots" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="admNavShoots">Съёмки и Сценарии</button>
        <button type="button" data-admin-tab="mail" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="admNavMail">Почта и Поддержка</button>
        <button type="button" data-admin-tab="google" class="admin-nav-btn bb-btn bb-btn-soft whitespace-nowrap" data-i18n="admNavGoogle">Google, Gmail и Код</button>
      </div>

      <!-- Админ Вкладка 1: Участники и Баланс -->
      <div id="adminTab-members" class="admin-tab-pane space-y-6">
        <!-- Карточка Gmail Главного Администратора -->
        <div class="bb-card p-5 sm:p-6 border-blue-300 flex flex-wrap items-center justify-between gap-4">
          <div class="space-y-1">
            <div class="text-xs font-extrabold text-blue-600 uppercase">Главный Администратор (Admin)</div>
            <div class="text-sm font-bold">
              Gmail для получения заказов, обменов и поддержки:
              <span id="admProfileGmailDisplay" class="text-blue-600 underline">не привязан</span>
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <input type="email" id="admQuickGmailInput" class="bb-input py-1.5 text-xs w-56" placeholder="admin@gmail.com" />
            <button type="button" id="btnAdmQuickSaveGmail" class="bb-btn bb-btn-primary py-1.5 px-3 text-xs">Сохранить Gmail</button>
            <button type="button" id="btnAdmQuickUnlinkGmail" class="bb-btn py-1.5 px-3 text-xs bg-rose-50 text-rose-600 border border-rose-200">Отвязать</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="quickBalanceTitle">Начислить или списать Bubble Coins</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold mb-1" data-i18n="member">Участник</label>
                <select id="admBalanceUserSelect" class="bb-input"></select>
              </div>
              <div>
                <label class="block text-xs font-bold mb-1" data-i18n="amountBc">Сумма BC</label>
                <input type="number" id="admBalanceAmount" class="bb-input" placeholder="100" />
              </div>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="reason">Причина операции</label>
              <input type="text" id="admBalanceReason" class="bb-input" placeholder="За выпуск ролика" />
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <button type="button" id="btnAdmAddCoins" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white" data-i18n="addCoins">+ Начислить</button>
              <button type="button" id="btnAdmSubCoins" class="bb-btn bg-rose-600 hover:bg-rose-700 text-white" data-i18n="subCoins">- Списать</button>
            </div>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="createMemberTitle">Добавить нового участника</h3>
            <div class="grid grid-cols-2 gap-3">
              <input type="text" id="admNewFirstName" class="bb-input" placeholder="Имя" />
              <input type="text" id="admNewLastName" class="bb-input" placeholder="Фамилия" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <input type="text" id="admNewLogin" class="bb-input" placeholder="Логин" />
              <input type="text" id="admNewPassword" class="bb-input" placeholder="Пароль" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <input type="email" id="admNewGmail" class="bb-input" placeholder="Gmail (необязательно)" />
              <input type="number" id="admNewBalance" class="bb-input" placeholder="Начальный баланс (0)" />
            </div>
            <button type="button" id="btnAdmCreateMember" class="bb-btn bb-btn-primary w-full" data-i18n="createMemberBtn">Создать аккаунт участника</button>
          </div>
        </div>

        <div class="bb-card p-5 sm:p-6 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-base font-extrabold" data-i18n="allMembersFullEdit">Все участники (полное управление)</h3>
              <p class="text-xs" style="color: var(--text-muted);" data-i18n="allMembersHint">Меняйте имена, фамилии, логины, пароли, номера карт, баланс, Gmail и подключайте бесплатный Бабл Премиум.</p>
            </div>
            <button type="button" id="btnAdmPurgeBadOps" class="bb-btn bg-amber-100 text-amber-800 text-xs py-1.5 px-3 hover:bg-amber-200" data-i18n="purgeAllBadOps">Очистить некорректные операции у всех</button>
          </div>
          <div id="adminUsersContainer" class="space-y-4"></div>
        </div>
      </div>

      <!-- Админ Вкладка 2: Заказы и Обмены -->
      <div id="adminTab-orders" class="admin-tab-pane hidden space-y-6">
        <div class="bb-card p-5 sm:p-6 space-y-4">
          <h3 class="text-base font-extrabold" data-i18n="ordersAndExchangesTitle">Заказы магазина (из корзин) и заявки на обмен валют</h3>
          <div id="adminOrdersList" class="space-y-3"></div>
        </div>
      </div>

      <!-- Админ Вкладка 3: Магазин, Премиум, Доставка, Курс и Промокоды -->
      <div id="adminTab-shop" class="admin-tab-pane hidden space-y-6">
        <!-- Настройки Доставки и Бабл Премиум (что даёт + цена) -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="deliveryAndPremPriceTitle">Настройки доставки и цена Бабл Премиум</h3>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold mb-1">Стоимость доставки заказа (BC)</label>
                <input type="number" id="admDeliveryCostInput" min="0" class="bb-input" placeholder="30" />
              </div>
              <div>
                <label class="block text-xs font-bold mb-1">Цена подписки Бабл Премиум (BC)</label>
                <input type="number" id="admPremiumPriceInput" min="1" class="bb-input" placeholder="500" />
              </div>
            </div>
            <label class="flex items-center gap-2 text-xs font-bold cursor-pointer">
              <input type="checkbox" id="admFreeDeliveryPremCheck" class="w-4 h-4 rounded" />
              <span>Бесплатная доставка для владельцев Бабл Премиум (0 BC)</span>
            </label>
            <button type="button" id="btnAdmSaveDeliveryAndPrem" class="bb-btn bb-btn-primary w-full">Сохранить стоимость доставки и Премиум</button>
          </div>

          <!-- Редактор списка преимуществ: Что даёт Бабл Премиум -->
          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="premPerksEditTitle">Что даёт Бабл Премиум (преимущества)</h3>
            <p class="text-xs" style="color: var(--text-muted);">Выпишите пункты — они будут видны всем участникам в карточке Бабл Премиум.</p>
            <div class="flex gap-2">
              <input type="text" id="admNewPerkInput" class="bb-input" placeholder="Например: Бесплатная доставка всех товаров" />
              <button type="button" id="btnAdmAddPerk" class="bb-btn bg-amber-500 hover:bg-amber-600 text-slate-950 whitespace-nowrap">+ Добавить</button>
            </div>
            <div id="adminPremiumPerksList" class="space-y-2 max-h-48 overflow-y-auto pr-1"></div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="addProductTitle">Добавить товар в магазин</h3>
            <input type="text" id="admProdTitle" class="bb-input" placeholder="Название товара (например: Премиум худи)" />
            <div class="grid grid-cols-2 gap-3">
              <input type="number" id="admProdPrice" min="1" class="bb-input" placeholder="Цена в BC" />
              <input type="text" id="admProdDesc" class="bb-input" placeholder="Краткое описание" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="productPhoto">Фото товара (ссылка URL или загрузка файла)</label>
              <input type="text" id="admProdPhotoUrl" class="bb-input mb-2" placeholder="https://... ссылка на фото" />
              <input type="file" id="admProdPhotoFile" accept="image/*" class="text-xs" />
              <img id="admProdPhotoPreview" class="hidden mt-2 h-24 w-24 object-cover rounded-xl border" alt="Preview" />
            </div>
            <button type="button" id="btnAdmAddProduct" class="bb-btn bb-btn-primary w-full" data-i18n="addProductBtn">Добавить товар</button>
          </div>

          <div class="space-y-6">
            <div class="bb-card p-5 sm:p-6 space-y-3.5">
              <h3 class="text-base font-extrabold" data-i18n="rateConfigTitle">Двусторонний курс обмена (EUR ↔ BC)</h3>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold mb-1">1 EUR = ? BC</label>
                  <input type="number" id="admRateEurToBc" min="0.01" step="any" class="bb-input" />
                </div>
                <div>
                  <label class="block text-xs font-bold mb-1">? BC = 1 EUR</label>
                  <input type="number" id="admRateBcToEur" min="0.01" step="any" class="bb-input" />
                </div>
              </div>
              <button type="button" id="btnAdmSaveRates" class="bb-btn bb-btn-primary w-full" data-i18n="saveRates">Сохранить оба курса</button>
            </div>

            <div class="bb-card p-5 sm:p-6 space-y-3.5">
              <h3 class="text-base font-extrabold" data-i18n="createPromoTitle">Создать промокод</h3>
              <div class="grid grid-cols-2 gap-3">
                <input type="text" id="admPromoCode" class="bb-input uppercase" placeholder="КОД (напр. VIP2026)" />
                <select id="admPromoType" class="bb-input">
                  <option value="bonus">Бонус Bubble Coins</option>
                  <option value="discount">Скидка % на товар</option>
                  <option value="premium">Бесплатный Бабл Премиум</option>
                </select>
              </div>
              <div id="admPromoValueRow" class="grid grid-cols-2 gap-3">
                <input type="number" id="admPromoValue" min="1" class="bb-input" placeholder="Сумма BC или % скидки" />
                <select id="admPromoTargetProduct" class="bb-input">
                  <option value="all">На любой товар</option>
                </select>
              </div>
              <button type="button" id="btnAdmAddPromo" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white w-full" data-i18n="createPromoBtn">Создать промокод</button>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3">
            <h3 class="text-base font-extrabold" data-i18n="currentProducts">Товары в магазине</h3>
            <div id="adminProductsList" class="space-y-2.5"></div>
          </div>
          <div class="space-y-6">
            <div class="bb-card p-5 sm:p-6 space-y-3">
              <h3 class="text-base font-extrabold" data-i18n="activePromos">Активные промокоды</h3>
              <div id="adminPromosList" class="space-y-2"></div>
            </div>
            <div class="bb-card p-5 sm:p-6 space-y-3">
              <h3 class="text-base font-extrabold" data-i18n="tariffsManage">Тарифы и услуги</h3>
              <div class="flex gap-2">
                <input type="text" id="admTariffTitle" class="bb-input" placeholder="Название тарифа / услуги" />
                <input type="text" id="admTariffReward" class="bb-input w-36" placeholder="+150 BC / Бесплатно" />
                <button type="button" id="btnAdmAddTariff" class="bb-btn bb-btn-primary">+</button>
              </div>
              <div id="adminTariffsList" class="space-y-2"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Админ Вкладка 4: Съёмки и Сценарии -->
      <div id="adminTab-shoots" class="admin-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="addShootTitle">Назначить съёмку / созвон</h3>
            <input type="text" id="admShootTitle" class="bb-input" placeholder="Название съёмки" />
            <div class="grid grid-cols-2 gap-3">
              <input type="datetime-local" id="admShootDate" class="bb-input" />
              <input type="text" id="admShootLocation" class="bb-input" placeholder="Место / Студия / Онлайн" />
            </div>
            <input type="url" id="admShootMeetLink" class="bb-input" placeholder="Ссылка на Google Meet (https://meet.google.com/...)" />
            <input type="url" id="admShootDocLink" class="bb-input" placeholder="Ссылка на Google Документ сценария (https://docs.google.com/...)" />
            <textarea id="admShootNotes" rows="2" class="bb-input" placeholder="Заметки для команды..."></textarea>
            <button type="button" id="btnAdmAddShoot" class="bb-btn bb-btn-primary w-full" data-i18n="createShootBtn">Создать съёмку и отправить в Календарь / Gmail</button>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="addScriptTitle">Опубликовать сценарий / задание</h3>
            <input type="text" id="admScriptTitle" class="bb-input" placeholder="Название сценария" />
            <div class="grid grid-cols-2 gap-3">
              <input type="number" id="admScriptReward" min="0" class="bb-input" placeholder="Награда BC (напр. 200)" />
              <input type="url" id="admScriptDocLink" class="bb-input" placeholder="Ссылка на Google Документ" />
            </div>
            <textarea id="admScriptBody" rows="4" class="bb-input" placeholder="Краткое описание задачи и сцены..."></textarea>
            <button type="button" id="btnAdmAddScript" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white w-full" data-i18n="publishScriptBtn">Опубликовать сценарий</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3">
            <h3 class="text-base font-extrabold" data-i18n="shootsSchedule">Запланированные съёмки</h3>
            <div id="adminShootsList" class="space-y-3"></div>
          </div>
          <div class="bb-card p-5 sm:p-6 space-y-3">
            <h3 class="text-base font-extrabold" data-i18n="scriptsList">Опубликованные сценарии</h3>
            <div id="adminScriptsList" class="space-y-3"></div>
          </div>
        </div>
      </div>

      <!-- Админ Вкладка 5: Почта и Поддержка -->
      <div id="adminTab-mail" class="admin-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="adminMailSendTitle">Отправить сообщение и письмо на Gmail</h3>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="recipient">Получатель</label>
              <select id="admMailRecipientSelect" class="bb-input"></select>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="subject">Тема письма</label>
              <input type="text" id="admMailSubject" class="bb-input" placeholder="Важная новость для команды" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1" data-i18n="messageText">Текст</label>
              <textarea id="admMailBody" rows="3" class="bb-input" placeholder="Введите сообщение..."></textarea>
            </div>
            <button type="button" id="btnAdmSendMail" class="bb-btn bb-btn-primary w-full" data-i18n="sendMailBtn">Отправить на сайт и Gmail</button>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-3.5">
            <h3 class="text-base font-extrabold" data-i18n="supportTicketsTitle">Обращения в Поддержку</h3>
            <div id="adminSupportTicketsList" class="space-y-3 max-h-[380px] overflow-y-auto pr-1"></div>
          </div>
        </div>

        <div class="bb-card p-5 sm:p-6 space-y-3">
          <h3 class="text-base font-extrabold" data-i18n="adminInboxTitle">Входящие сообщения администратору</h3>
          <div id="adminInboxList" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Админ Вкладка 6: Google Apps Script, Gmail и Экспорт кода -->
      <div id="adminTab-google" class="admin-tab-pane hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="googleAppsScriptTitle">Подключение Google Apps Script и Gmail</h3>
            <p class="text-xs" style="color: var(--text-muted);" data-i18n="googleAppsScriptDesc">Укажите ваш Gmail главного администратора и ссылку веб-приложения Google Apps Script (/exec), чтобы сайт отправлял реальные письма и встречи в Google Календарь.</p>
            <div>
              <label class="block text-xs font-bold mb-1">Gmail главного администратора</label>
              <input type="email" id="admSettingsGmail" class="bb-input" placeholder="admin@gmail.com" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">URL Google Apps Script (/exec)</label>
              <input type="url" id="admSettingsScriptUrl" class="bb-input" placeholder="https://script.google.com/macros/s/.../exec" />
            </div>
            <div class="flex flex-wrap gap-2.5">
              <button type="button" id="btnSaveGoogleSettings" class="bb-btn bb-btn-primary" data-i18n="saveGoogleBtn">Сохранить настройки Google</button>
              <button type="button" id="btnTestGoogleEmail" class="bb-btn bg-emerald-600 hover:bg-emerald-700 text-white" data-i18n="sendTestEmailBtn">Отправить проверочное письмо</button>
            </div>
          </div>

          <div class="bb-card p-5 sm:p-6 space-y-4">
            <h3 class="text-base font-extrabold" data-i18n="codeExportTitle">Код сайта и база Firebase</h3>
            <p class="text-xs" style="color: var(--text-muted);" data-i18n="codeExportDesc">База данных синхронизируется автоматически с Firebase. Вы можете в любой момент скопировать актуальный HTML-код сайта.</p>
            <div class="bb-sub p-3 text-xs font-mono break-all">
              https://were-1856b-default-rtdb.firebaseio.com/bubbleBankData.json
            </div>
            <div class="flex flex-wrap gap-2.5">
              <button type="button" id="btnCopyFullHtml" class="bb-btn bb-btn-primary" data-i18n="copyHtmlBtn">Скопировать весь код HTML</button>
              <button type="button" id="btnForceSyncFirebase" class="bb-btn bb-btn-soft" data-i18n="syncNowBtn">Синхронизировать с Firebase</button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <script>
    (function () {
      'use strict';

      var FIREBASE_URL = 'https://were-1856b-default-rtdb.firebaseio.com/bubbleBankData.json';
      var LOCAL_KEY = 'bubble_bank_v6_state';
      var SESSION_KEY = 'bubble_bank_v6_session';
      var memoryStorage = {};

      function safeGetItem(key) {
        try {
          return window.localStorage.getItem(key);
        } catch (e) {
          return Object.prototype.hasOwnProperty.call(memoryStorage, key) ? memoryStorage[key] : null;
        }
      }
      function safeSetItem(key, val) {
        try {
          window.localStorage.setItem(key, val);
        } catch (e) {
          memoryStorage[key] = val;
        }
      }
      function safeRemoveItem(key) {
        try {
          window.localStorage.removeItem(key);
        } catch (e) {
          delete memoryStorage[key];
        }
      }

      var I18N = {
        ru: {
          syncReady: 'Firebase подключён',
          syncSaving: 'Сохранение...',
          syncOffline: 'Локальный режим',
          themeDark: 'Тёмная',
          themeLight: 'Светлая',
          logout: 'Выйти',
          notifTitle: 'Уведомления',
          markAllRead: 'Прочитать все',
          clearAll: 'Очистить',
          authSubtitle: 'Внутренний банк и рабочая платформа команды',
          tabLogin: 'Вход',
          tabRegister: 'Регистрация',
          labelLogin: 'Логин',
          labelPassword: 'Пароль',
          btnSignIn: 'Войти в аккаунт',
          labelFirstName: 'Имя',
          labelLastName: 'Фамилия',
          labelGmailOpt: 'Gmail (необязательно)',
          btnCreateAcc: 'Создать аккаунт',
          navWallet: 'Карта и Переводы',
          navShop: 'Магазин, Корзина и Обмен',
          navShoots: 'Съёмки и Сценарии',
          navMail: 'Почта и Поддержка',
          navProfile: 'Профиль и Google',
          currentBalance: 'Текущий баланс',
          cardHolder: 'Владелец',
          cardNumber: 'Номер карты',
          transferTitle: 'Перевод Bubble Coins',
          selectRecipient: 'Получатель',
          amountBc: 'Сумма (BC)',
          comment: 'Комментарий',
          sendTransferBtn: 'Отправить перевод',
          historyTitle: 'История операций',
          cleanBroken: 'Очистить битые записи',
          premiumCardTitle: 'Подписка Бабл Премиум и её преимущества',
          myCartTitle: 'Моя корзина',
          clearCart: 'Очистить корзину',
          promoInCart: 'Промокод (бонус BC, скидка или бесплатный Премиум)',
          deliveryAddressLabel: 'Адрес или комментарий к доставке заказа',
          checkoutBtn: 'Оформить и оплатить заказ',
          activate: 'Применить',
          exchangeTitle: 'Обмен валют (BC ↔ EUR)',
          exchangeDir: 'Направление',
          exchangeAmount: 'Сумма',
          youWillGet: 'К получению:',
          submitExchange: 'Отправить заявку на обмен',
          shopProductsTitle: 'Магазин наград и товаров',
          tariffsTitle: 'Тарифы начислений и карт',
          myOrdersTitle: 'Мои заказы и заявки на обмен',
          shootsSchedule: 'Расписание съёмок и встреч',
          scriptsList: 'Сценарии и задания команды',
          sendMailTitle: 'Отправить сообщение и письмо на Gmail',
          recipient: 'Кому',
          subject: 'Тема',
          messageText: 'Текст сообщения',
          sendMailBtn: 'Отправить на сайт и Gmail',
          supportTitle: 'Поддержка (Support)',
          supportDesc: 'Если что-то работает не так или нужна помощь — напишите сюда. Обращение улетит администратору на сайт и на его Gmail.',
          issueTitle: 'Тема обращения',
          issueDetails: 'Описание проблемы',
          sendSupportBtn: 'Отправить в поддержку',
          inboxTitle: 'Входящие сообщения',
          personalData: 'Личные данные и пароль',
          newPassword: 'Новый пароль (оставьте пустым, если не меняете)',
          saveChanges: 'Сохранить изменения',
          googleSyncTitle: 'Привязка Gmail для уведомлений',
          receiveGmailCheck: 'Получать уведомления о начислениях, письмах и съёмках на Gmail',
          saveGmail: 'Сохранить Gmail',
          unlinkGmail: 'Отвязать Gmail',
          dangerZone: 'Удаление аккаунта',
          dangerZoneDesc: 'Ваш аккаунт, карта и баланс будут безвозвратно удалены после двойного подтверждения.',
          deleteMyAccount: 'Удалить мой аккаунт',
          admNavMembers: 'Участники и Баланс',
          admNavOrders: 'Заказы и Обмены',
          admNavShop: 'Магазин, Премиум и Доставка',
          admNavShoots: 'Съёмки и Сценарии',
          admNavMail: 'Почта и Поддержка',
          admNavGoogle: 'Google, Gmail и Код',
          quickBalanceTitle: 'Начислить или списать Bubble Coins',
          member: 'Участник',
          reason: 'Причина операции',
          addCoins: '+ Начислить',
          subCoins: '- Списать',
          createMemberTitle: 'Добавить нового участника',
          createMemberBtn: 'Создать аккаунт участника',
          allMembersFullEdit: 'Все участники (полное управление)',
          allMembersHint: 'Меняйте имена, фамилии, логины, пароли, номера карт, баланс, Gmail и подключайте бесплатный Бабл Премиум.',
          purgeAllBadOps: 'Очистить некорректные операции у всех',
          ordersAndExchangesTitle: 'Заказы магазина (из корзин) и заявки на обмен валют',
          deliveryAndPremPriceTitle: 'Настройки доставки и цена Бабл Премиум',
          premPerksEditTitle: 'Что даёт Бабл Премиум (преимущества)',
          addProductTitle: 'Добавить товар в магазин',
          productPhoto: 'Фото товара (ссылка URL или загрузка файла)',
          addProductBtn: 'Добавить товар',
          rateConfigTitle: 'Двусторонний курс обмена (EUR ↔ BC)',
          saveRates: 'Сохранить оба курса',
          createPromoTitle: 'Создать промокод',
          createPromoBtn: 'Создать промокод',
          currentProducts: 'Товары в магазине',
          activePromos: 'Активные промокоды',
          tariffsManage: 'Тарифы и услуги',
          addShootTitle: 'Назначить съёмку / созвон',
          createShootBtn: 'Создать съёмку и отправить в Календарь / Gmail',
          addScriptTitle: 'Опубликовать сценарий / задание',
          publishScriptBtn: 'Опубликовать сценарий',
          adminMailSendTitle: 'Отправить сообщение и письмо на Gmail',
          supportTicketsTitle: 'Обращения в Поддержку',
          adminInboxTitle: 'Входящие сообщения администратору',
          googleAppsScriptTitle: 'Подключение Google Apps Script и Gmail',
          googleAppsScriptDesc: 'Укажите ваш Gmail главного администратора и ссылку веб-приложения Google Apps Script (/exec).',
          saveGoogleBtn: 'Сохранить настройки Google',
          sendTestEmailBtn: 'Отправить проверочное письмо',
          codeExportTitle: 'Код сайта и база Firebase',
          codeExportDesc: 'Вы можете в любой момент скопировать актуальный HTML-код сайта.',
          copyHtmlBtn: 'Скопировать весь код HTML',
          syncNowBtn: 'Синхронизировать с Firebase'
        },
        ua: {
          syncReady: 'Firebase підключено',
          syncSaving: 'Збереження...',
          syncOffline: 'Локальний режим',
          themeDark: 'Темна',
          themeLight: 'Світла',
          logout: 'Вийти',
          notifTitle: 'Сповіщення',
          markAllRead: 'Прочитати всі',
          clearAll: 'Очистити',
          authSubtitle: 'Внутрішній банк та робоча платформа команди',
          tabLogin: 'Вхід',
          tabRegister: 'Реєстрація',
          labelLogin: 'Логін',
          labelPassword: 'Пароль',
          btnSignIn: 'Увійти в акаунт',
          labelFirstName: 'Ім’я',
          labelLastName: 'Прізвище',
          labelGmailOpt: 'Gmail (необов’язково)',
          btnCreateAcc: 'Створити акаунт',
          navWallet: 'Картка та Перекази',
          navShop: 'Магазин, Кошик та Обмін',
          navShoots: 'Зйомки та Сценарії',
          navMail: 'Пошта та Підтримка',
          navProfile: 'Профіль і Google',
          currentBalance: 'Поточний баланс',
          cardHolder: 'Власник',
          cardNumber: 'Номер картки',
          transferTitle: 'Переказ Bubble Coins',
          selectRecipient: 'Отримувач',
          amountBc: 'Сума (BC)',
          comment: 'Коментар',
          sendTransferBtn: 'Надіслати переказ',
          historyTitle: 'Історія операцій',
          cleanBroken: 'Очистити биті записи',
          premiumCardTitle: 'Підписка Бабл Преміум та її переваги',
          myCartTitle: 'Мій кошик',
          clearCart: 'Очистити кошик',
          promoInCart: 'Промокод (бонус BC, знижка або безкоштовний Преміум)',
          deliveryAddressLabel: 'Адреса або коментар до доставки замовлення',
          checkoutBtn: 'Оформити та оплатити замовлення',
          activate: 'Застосувати',
          exchangeTitle: 'Обмін валют (BC ↔ EUR)',
          exchangeDir: 'Напрямок',
          exchangeAmount: 'Сума',
          youWillGet: 'До отримання:',
          submitExchange: 'Надіслати заявку на обмін',
          shopProductsTitle: 'Магазин нагород та товарів',
          tariffsTitle: 'Тарифи нарахувань та карток',
          myOrdersTitle: 'Мої замовлення та заявки на обмін',
          shootsSchedule: 'Розклад зйомок та зустрічей',
          scriptsList: 'Сценарії та завдання команди',
          sendMailTitle: 'Надіслати повідомлення та лист на Gmail',
          recipient: 'Кому',
          subject: 'Тема',
          messageText: 'Текст повідомлення',
          sendMailBtn: 'Надіслати на сайт і Gmail',
          supportTitle: 'Підтримка (Support)',
          supportDesc: 'Якщо щось працює не так — напишіть сюди. Звернення надійде адміністратору на сайт і Gmail.',
          issueTitle: 'Тема звернення',
          issueDetails: 'Опис проблеми',
          sendSupportBtn: 'Надіслати в підтримку',
          inboxTitle: 'Вхідні повідомлення',
          personalData: 'Особисті дані та пароль',
          newPassword: 'Новий пароль (залиште порожнім, якщо не змінюєте)',
          saveChanges: 'Зберегти зміни',
          googleSyncTitle: 'Прив’язка Gmail для сповіщень',
          receiveGmailCheck: 'Отримувати сповіщення на Gmail',
          saveGmail: 'Зберегти Gmail',
          unlinkGmail: 'Відв’язати Gmail',
          dangerZone: 'Видалення акаунта',
          dangerZoneDesc: 'Ваш акаунт, картка та баланс будуть видалені після подвійного підтвердження.',
          deleteMyAccount: 'Видалити мій акаунт',
          admNavMembers: 'Учасники та Баланс',
          admNavOrders: 'Замовлення та Обміни',
          admNavShop: 'Магазин, Преміум і Доставка',
          admNavShoots: 'Зйомки та Сценарії',
          admNavMail: 'Пошта та Підтримка',
          admNavGoogle: 'Google, Gmail і Код',
          quickBalanceTitle: 'Нарахувати або списати Bubble Coins',
          member: 'Учасник',
          reason: 'Причина операції',
          addCoins: '+ Нарахувати',
          subCoins: '- Списати',
          createMemberTitle: 'Додати нового учасника',
          createMemberBtn: 'Створити акаунт учасника',
          allMembersFullEdit: 'Усі учасники (повне керування)',
          allMembersHint: 'Змінюйте імена, прізвища, логіни, паролі, картки, баланс, Gmail та підключайте Бабл Преміум.',
          purgeAllBadOps: 'Очистити некоректні операції у всіх',
          ordersAndExchangesTitle: 'Замовлення магазину (з кошиків) та заявки на обмін',
          deliveryAndPremPriceTitle: 'Налаштування доставки та ціна Бабл Преміум',
          premPerksEditTitle: 'Що дає Бабл Преміум (переваги)',
          addProductTitle: 'Додати товар у магазин',
          productPhoto: 'Фото товару (посилання URL або файл)',
          addProductBtn: 'Додати товар',
          rateConfigTitle: 'Двосторонній курс обміну (EUR ↔ BC)',
          saveRates: 'Зберегти обидва курси',
          createPromoTitle: 'Створити промокод',
          createPromoBtn: 'Створити промокод',
          currentProducts: 'Товари в магазині',
          activePromos: 'Активні промокоди',
          tariffsManage: 'Тарифи та послуги',
          addShootTitle: 'Призначити зйомку / дзвінок',
          createShootBtn: 'Створити зйомку та надіслати в Календар / Gmail',
          addScriptTitle: 'Опублікувати сценарій / завдання',
          publishScriptBtn: 'Опублікувати сценарій',
          adminMailSendTitle: 'Надіслати повідомлення та лист на Gmail',
          supportTicketsTitle: 'Звернення до Підтримки',
          adminInboxTitle: 'Вхідні повідомлення адміністратору',
          googleAppsScriptTitle: 'Підключення Google Apps Script та Gmail',
          googleAppsScriptDesc: 'Вкажіть Gmail головного адміністратора та посилання Google Apps Script (/exec).',
          saveGoogleBtn: 'Зберегти налаштування Google',
          sendTestEmailBtn: 'Надіслати перевірочний лист',
          codeExportTitle: 'Код сайту та база Firebase',
          codeExportDesc: 'Ви можете будь-коли скопіювати актуальний HTML-код сайту.',
          copyHtmlBtn: 'Скопіювати весь код HTML',
          syncNowBtn: 'Синхронізувати з Firebase'
        },
        de: {
          syncReady: 'Firebase verbunden',
          syncSaving: 'Speichern...',
          syncOffline: 'Lokaler Modus',
          themeDark: 'Dunkel',
          themeLight: 'Hell',
          logout: 'Abmelden',
          notifTitle: 'Benachrichtigungen',
          markAllRead: 'Alle gelesen',
          clearAll: 'Leeren',
          authSubtitle: 'Internes Team-Banking & Arbeitsplattform',
          tabLogin: 'Anmelden',
          tabRegister: 'Registrieren',
          labelLogin: 'Benutzername',
          labelPassword: 'Passwort',
          btnSignIn: 'Einloggen',
          labelFirstName: 'Vorname',
          labelLastName: 'Nachname',
          labelGmailOpt: 'Gmail (optional)',
          btnCreateAcc: 'Konto erstellen',
          navWallet: 'Karte & Überweisung',
          navShop: 'Shop, Warenkorb & Wechsel',
          navShoots: 'Drehs & Skripte',
          navMail: 'Post & Support',
          navProfile: 'Profil & Google',
          currentBalance: 'Aktuelles Guthaben',
          cardHolder: 'Karteninhaber',
          cardNumber: 'Kartennummer',
          transferTitle: 'Bubble Coins senden',
          selectRecipient: 'Empfänger',
          amountBc: 'Betrag (BC)',
          comment: 'Kommentar',
          sendTransferBtn: 'Überweisung senden',
          historyTitle: 'Transaktionsverlauf',
          cleanBroken: 'Fehlerhafte Einträge bereinigen',
          premiumCardTitle: 'Bubble Premium & Vorteile',
          myCartTitle: 'Mein Warenkorb',
          clearCart: 'Warenkorb leeren',
          promoInCart: 'Promocode (Bonus-BC, Rabatt oder Gratis-Premium)',
          deliveryAddressLabel: 'Lieferadresse oder Hinweis zur Bestellung',
          checkoutBtn: 'Bestellung kostenpflichtig abschließen',
          activate: 'Einlösen',
          exchangeTitle: 'Währungswechsel (BC ↔ EUR)',
          exchangeDir: 'Richtung',
          exchangeAmount: 'Betrag',
          youWillGet: 'Sie erhalten:',
          submitExchange: 'Wechselanfrage senden',
          shopProductsTitle: 'Prämien- & Produkt-Shop',
          tariffsTitle: 'Tarife & Karten',
          myOrdersTitle: 'Meine Bestellungen & Wechsel',
          shootsSchedule: 'Dreh- & Terminplan',
          scriptsList: 'Skripte & Team-Aufgaben',
          sendMailTitle: 'Nachricht & Gmail senden',
          recipient: 'An',
          subject: 'Betreff',
          messageText: 'Nachricht',
          sendMailBtn: 'An Website & Gmail senden',
          supportTitle: 'Support-Hilfe',
          supportDesc: 'Bei Problemen hier schreiben. Die Anfrage geht direkt an den Admin.',
          issueTitle: 'Anliegen',
          issueDetails: 'Beschreibung',
          sendSupportBtn: 'An Support senden',
          inboxTitle: 'Posteingang',
          personalData: 'Persönliche Daten & Passwort',
          newPassword: 'Neues Passwort (leer lassen, wenn unverändert)',
          saveChanges: 'Änderungen speichern',
          googleSyncTitle: 'Gmail-Benachrichtigungen',
          receiveGmailCheck: 'Benachrichtigungen per Gmail erhalten',
          saveGmail: 'Gmail speichern',
          unlinkGmail: 'Gmail trennen',
          dangerZone: 'Konto löschen',
          dangerZoneDesc: 'Ihr Konto, Ihre Karte und Ihr Guthaben werden nach doppelter Bestätigung gelöscht.',
          deleteMyAccount: 'Mein Konto löschen',
          admNavMembers: 'Mitglieder & Guthaben',
          admNavOrders: 'Bestellungen & Wechsel',
          admNavShop: 'Shop, Premium & Lieferung',
          admNavShoots: 'Drehs & Skripte',
          admNavMail: 'Post & Support',
          admNavGoogle: 'Google, Gmail & Code',
          quickBalanceTitle: 'Bubble Coins gutschreiben / abziehen',
          member: 'Mitglied',
          reason: 'Grund',
          addCoins: '+ Gutschreiben',
          subCoins: '- Abziehen',
          createMemberTitle: 'Neues Mitglied hinzufügen',
          createMemberBtn: 'Mitgliedskonto erstellen',
          allMembersFullEdit: 'Alle Mitglieder (Vollverwaltung)',
          allMembersHint: 'Namen, Logins, Passwörter, Karten, Guthaben, Gmail bearbeiten und Bubble Premium aktivieren.',
          purgeAllBadOps: 'Fehlerhafte Buchungen bereinigen',
          ordersAndExchangesTitle: 'Warenkorb-Bestellungen & Wechselanfragen',
          deliveryAndPremPriceTitle: 'Lieferkosten & Bubble Premium Preis',
          premPerksEditTitle: 'Was bietet Bubble Premium (Vorteile)',
          addProductTitle: 'Produkt hinzufügen',
          productPhoto: 'Produktfoto (URL oder Datei)',
          addProductBtn: 'Produkt speichern',
          rateConfigTitle: 'Zwei-Wege-Wechselkurs (EUR ↔ BC)',
          saveRates: 'Beide Kurse speichern',
          createPromoTitle: 'Promocode erstellen',
          createPromoBtn: 'Promocode erstellen',
          currentProducts: 'Shop-Artikel',
          activePromos: 'Aktive Promocodes',
          tariffsManage: 'Tarife & Dienste',
          addShootTitle: 'Dreh / Meeting planen',
          createShootBtn: 'Termin erstellen & an Kalender / Gmail senden',
          addScriptTitle: 'Skript / Aufgabe veröffentlichen',
          publishScriptBtn: 'Skript veröffentlichen',
          adminMailSendTitle: 'Nachricht & Gmail senden',
          supportTicketsTitle: 'Support-Anfragen',
          adminInboxTitle: 'Admin-Posteingang',
          googleAppsScriptTitle: 'Google Apps Script & Gmail',
          googleAppsScriptDesc: 'Haupt-Admin Gmail und Google Apps Script Web-App-URL (/exec) eintragen.',
          saveGoogleBtn: 'Google-Einstellungen speichern',
          sendTestEmailBtn: 'Test-E-Mail senden',
          codeExportTitle: 'Website-Code & Firebase',
          codeExportDesc: 'Kopieren Sie jederzeit den vollständigen HTML-Code der Website.',
          copyHtmlBtn: 'Gesamten HTML-Code kopieren',
          syncNowBtn: 'Mit Firebase synchronisieren'
        },
        en: {
          syncReady: 'Firebase connected',
          syncSaving: 'Saving...',
          syncOffline: 'Local mode',
          themeDark: 'Dark',
          themeLight: 'Light',
          logout: 'Log out',
          notifTitle: 'Notifications',
          markAllRead: 'Mark all read',
          clearAll: 'Clear',
          authSubtitle: 'Internal Team Banking & Production Hub',
          tabLogin: 'Sign In',
          tabRegister: 'Register',
          labelLogin: 'Username',
          labelPassword: 'Password',
          btnSignIn: 'Sign In',
          labelFirstName: 'First Name',
          labelLastName: 'Last Name',
          labelGmailOpt: 'Gmail (optional)',
          btnCreateAcc: 'Create Account',
          navWallet: 'Card & Transfers',
          navShop: 'Shop, Cart & Exchange',
          navShoots: 'Shoots & Scripts',
          navMail: 'Mail & Support',
          navProfile: 'Profile & Google',
          currentBalance: 'Current Balance',
          cardHolder: 'Card Holder',
          cardNumber: 'Card Number',
          transferTitle: 'Transfer Bubble Coins',
          selectRecipient: 'Recipient',
          amountBc: 'Amount (BC)',
          comment: 'Comment',
          sendTransferBtn: 'Send Transfer',
          historyTitle: 'Transaction History',
          cleanBroken: 'Clean broken entries',
          premiumCardTitle: 'Bubble Premium Subscription & Perks',
          myCartTitle: 'My Shopping Cart',
          clearCart: 'Clear cart',
          promoInCart: 'Promo code (bonus BC, discount, or free Premium)',
          deliveryAddressLabel: 'Delivery address or order note',
          checkoutBtn: 'Place & Pay Order',
          activate: 'Apply',
          exchangeTitle: 'Currency Exchange (BC ↔ EUR)',
          exchangeDir: 'Direction',
          exchangeAmount: 'Amount',
          youWillGet: 'You receive:',
          submitExchange: 'Submit Exchange Request',
          shopProductsTitle: 'Rewards & Products Shop',
          tariffsTitle: 'Rates & Cards',
          myOrdersTitle: 'My Orders & Exchange Requests',
          shootsSchedule: 'Shoots & Meetings Schedule',
          scriptsList: 'Team Scripts & Tasks',
          sendMailTitle: 'Send Message & Gmail',
          recipient: 'To',
          subject: 'Subject',
          messageText: 'Message',
          sendMailBtn: 'Send to Site & Gmail',
          supportTitle: 'Support Desk',
          supportDesc: 'Need help or found an issue? Send a ticket directly to Admin on site and Gmail.',
          issueTitle: 'Subject',
          issueDetails: 'Details',
          sendSupportBtn: 'Submit Ticket',
          inboxTitle: 'Inbox Messages',
          personalData: 'Personal Info & Password',
          newPassword: 'New password (leave blank to keep current)',
          saveChanges: 'Save Changes',
          googleSyncTitle: 'Gmail Notifications',
          receiveGmailCheck: 'Receive notifications via Gmail',
          saveGmail: 'Save Gmail',
          unlinkGmail: 'Unlink Gmail',
          dangerZone: 'Delete Account',
          dangerZoneDesc: 'Your account, card, and balance will be permanently deleted after double confirmation.',
          deleteMyAccount: 'Delete My Account',
          admNavMembers: 'Members & Balance',
          admNavOrders: 'Orders & Exchanges',
          admNavShop: 'Shop, Premium & Delivery',
          admNavShoots: 'Shoots & Scripts',
          admNavMail: 'Mail & Support',
          admNavGoogle: 'Google, Gmail & Code',
          quickBalanceTitle: 'Add or Deduct Bubble Coins',
          member: 'Member',
          reason: 'Reason',
          addCoins: '+ Add Coins',
          subCoins: '- Deduct Coins',
          createMemberTitle: 'Add New Member',
          createMemberBtn: 'Create Member Account',
          allMembersFullEdit: 'All Members (Full Management)',
          allMembersHint: 'Edit names, logins, passwords, card numbers, balances, Gmail, and toggle free Bubble Premium.',
          purgeAllBadOps: 'Clean invalid operations for all',
          ordersAndExchangesTitle: 'Cart Orders & Currency Exchanges',
          deliveryAndPremPriceTitle: 'Delivery Fee & Bubble Premium Price',
          premPerksEditTitle: 'What Bubble Premium Gives (Perks)',
          addProductTitle: 'Add Product to Shop',
          productPhoto: 'Product Photo (Image URL or file upload)',
          addProductBtn: 'Add Product',
          rateConfigTitle: 'Two-Way Exchange Rate (EUR ↔ BC)',
          saveRates: 'Save Both Rates',
          createPromoTitle: 'Create Promo Code',
          createPromoBtn: 'Create Promo Code',
          currentProducts: 'Shop Products',
          activePromos: 'Active Promo Codes',
          tariffsManage: 'Tariffs & Services',
          addShootTitle: 'Schedule Shoot / Meeting',
          createShootBtn: 'Create Shoot & Send to Calendar / Gmail',
          addScriptTitle: 'Publish Script / Task',
          publishScriptBtn: 'Publish Script',
          adminMailSendTitle: 'Send Message & Gmail',
          supportTicketsTitle: 'Support Tickets',
          adminInboxTitle: 'Admin Inbox',
          googleAppsScriptTitle: 'Google Apps Script & Gmail Setup',
          googleAppsScriptDesc: 'Enter Main Admin Gmail and Google Apps Script Web App URL (/exec).',
          saveGoogleBtn: 'Save Google Settings',
          sendTestEmailBtn: 'Send Test Email',
          codeExportTitle: 'Website Code & Firebase',
          codeExportDesc: 'Copy the complete standalone HTML source code anytime.',
          copyHtmlBtn: 'Copy Full HTML Code',
          syncNowBtn: 'Sync with Firebase'
        }
      };

      function generateCardNumber() {
        var block = function () { return String(Math.floor(1000 + Math.random() * 9000)); };
        return '4400 ' + block() + ' ' + block() + ' ' + block();
      }

      function nowFormatted() {
        var d = new Date();
        var pad = function (n) { return String(n).padStart(2, '0'); };
        return pad(d.getDate()) + '.' + pad(d.getMonth() + 1) + '.' + d.getFullYear() + ' ' + pad(d.getHours()) + ':' + pad(d.getMinutes());
      }

      function isInvalidText(val) {
        if (val === undefined || val === null) return true;
        var s = String(val).trim();
        return !s || s === 'undefined' || s === 'null' || s === 'NaN' || s.indexOf('undefined') !== -1;
      }

      function sanitizeHistoryEntry(entry, idx) {
        if (!entry || typeof entry !== 'object') {
          return {
            id: 'op_' + Date.now() + '_' + (idx || 0),
            text: 'Операция по счёту',
            amount: 0,
            date: nowFormatted()
          };
        }
        var rawText = entry.text || entry.title || entry.description || entry.type;
        var cleanText = isInvalidText(rawText)
          ? 'Операция по счёту'
          : String(rawText).replace(/undefined|null/gi, '').trim() || 'Операция по счёту';
        var numAmt = Number(entry.amount);
        return {
          id: isInvalidText(entry.id) ? ('op_' + Date.now() + '_' + (idx || 0)) : String(entry.id),
          text: cleanText,
          amount: Number.isFinite(numAmt) ? numAmt : 0,
          date: isInvalidText(entry.date) ? nowFormatted() : String(entry.date).trim()
        };
      }

      function isGarbageHistoryEntry(entry) {
        if (!entry || typeof entry !== 'object') return true;
        var raw = String(entry.text || entry.title || entry.description || '');
        if (!raw.trim() || raw.indexOf('undefined') !== -1 || raw === 'null' || raw === 'NaN') return true;
        if (!Number.isFinite(Number(entry.amount))) return true;
        return false;
      }

      function defaultState() {
        return {
          users: [
            {
              id: 'u_admin',
              login: 'Admin',
              password: '456123',
              firstName: 'Главный',
              lastName: 'Администратор',
              role: 'admin',
              balance: 10000,
              cardNumber: '4400 0000 0000 0001',
              premium: true,
              gmail: '',
              notifyGmail: true,
              activeDiscount: null,
              cart: [],
              history: []
            },
            {
              id: 'u_nastya',
              login: 'Настя',
              password: '1234',
              firstName: 'Настя',
              lastName: 'Команда',
              role: 'member',
              balance: 350,
              cardNumber: '4400 2418 7710 1002',
              premium: false,
              gmail: '',
              notifyGmail: true,
              activeDiscount: null,
              cart: [],
              history: [
                { id: 'op_init_1', text: 'Стартовый бонус команды', amount: 350, date: nowFormatted() }
              ]
            },
            {
              id: 'u_vika',
              login: 'Віка',
              password: '5475',
              firstName: 'Віка',
              lastName: 'Команда',
              role: 'member',
              balance: 400,
              cardNumber: '4400 8821 3390 1003',
              premium: false,
              gmail: '',
              notifyGmail: true,
              activeDiscount: null,
              cart: [],
              history: [
                { id: 'op_init_2', text: 'Стартовый бонус команды', amount: 400, date: nowFormatted() }
              ]
            }
          ],
          products: [
            {
              id: 'prod_1',
              title: 'Пластиковая карта Bubble Bank',
              price: 250,
              description: 'Именная физическая карта участника с NFC',
              photo: 'https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=600&q=80'
            },
            {
              id: 'prod_2',
              title: 'Выходной от съёмок (1 день)',
              price: 300,
              description: 'Официальный день отдыха без штрафов',
              photo: 'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=600&q=80'
            },
            {
              id: 'prod_3',
              title: 'Фирменный мерч Bubble',
              price: 450,
              description: 'Стильный мерч с доставкой команде',
              photo: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=600&q=80'
            }
          ],
          tariffs: [
            { id: 'tar_1', title: 'Участие в основной съёмке', reward: '+150 BC' },
            { id: 'tar_2', title: 'Написание готового сценария', reward: '+200 BC' },
            { id: 'tar_3', title: 'Выпуск пластиковой карты', reward: '250 BC' }
          ],
          promos: [
            { id: 'pr_1', code: 'PREMIUMFREE', type: 'premium', value: 1, targetProductId: 'all', usedBy: [] },
            { id: 'pr_2', code: 'BONUS100', type: 'bonus', value: 100, targetProductId: 'all', usedBy: [] }
          ],
          orders: [],
          shoots: [
            {
              id: 'sh_1',
              title: 'Планирование и съёмка нового выпуска',
              date: '2026-12-12T16:00',
              location: 'Онлайн / Google Meet',
              meetLink: 'https://meet.google.com/',
              docLink: 'https://docs.google.com/',
              notes: 'Подготовить идеи и проверить звук'
            }
          ],
          scripts: [
            {
              id: 'sc_1',
              title: 'Сценарий: Челлендж команды #1',
              reward: 200,
              docLink: 'https://docs.google.com/',
              body: 'Ознакомьтесь с документом сценария перед съёмкой.'
            }
          ],
          messages: [],
          tickets: [],
          notifications: [],
          settings: {
            eurToBc: 50,
            bcToEur: 50,
            adminGmail: '',
            appsScriptUrl: '',
            deliveryCost: 30,
            freeDeliveryForPremium: true,
            premiumPrice: 500,
            premiumPerks: [
              'Эксклюзивная золотая карта Бабл Премиум',
              'Бесплатная доставка всех заказов из магазина',
              'Повышенные бонусы и приоритет при выборе ролей'
            ]
          }
        };
      }

      var state = defaultState();
      var currentLang = safeGetItem('bubble_bank_lang') || 'ru';
      var currentTheme = safeGetItem('bubble_bank_theme') || 'light';
      var currentUserId = safeGetItem(SESSION_KEY) || null;
      var activeUserTab = 'wallet';
      var activeAdminTab = 'members';
      var uploadedPhotoDataUrl = '';
      var pendingDeleteAction = null;
      var pendingDeleteStep = 0;

      function t(key) {
        var dict = I18N[currentLang] || I18N.ru;
        return dict[key] || I18N.ru[key] || key;
      }

      function applyTranslations() {
        document.querySelectorAll('[data-i18n]').forEach(function (el) {
          var k = el.getAttribute('data-i18n');
          if (k) el.textContent = t(k);
        });
        document.querySelectorAll('.lang-btn').forEach(function (btn) {
          var isAct = btn.getAttribute('data-set-lang') === currentLang;
          btn.classList.toggle('bb-tab-active', isAct);
        });
        var themeLabel = document.getElementById('themeLabel');
        var themeIcon = document.getElementById('themeIcon');
        if (themeLabel) themeLabel.textContent = currentTheme === 'dark' ? t('themeLight') : t('themeDark');
        if (themeIcon) themeIcon.textContent = currentTheme === 'dark' ? '☀️' : '🌙';
      }

      function applyTheme(theme) {
        currentTheme = theme === 'dark' ? 'dark' : 'light';
        document.documentElement.setAttribute('data-theme', currentTheme);
        safeSetItem('bubble_bank_theme', currentTheme);
        applyTranslations();
      }

      function showToast(text, kind) {
        var box = document.getElementById('toastContainer');
        if (!box) return;
        var div = document.createElement('div');
        var isErr = kind === 'error';
        div.className = 'pointer-events-auto px-4 py-3 rounded-2xl text-white text-xs sm:text-sm font-bold shadow-lg transition-all duration-300 ' +
          (isErr ? 'bg-rose-600' : 'bg-emerald-600');
        div.textContent = text;
        box.appendChild(div);
        setTimeout(function () {
          div.style.opacity = '0';
          div.style.transform = 'translateY(8px)';
          setTimeout(function () {
            if (div.parentNode) div.parentNode.removeChild(div);
          }, 260);
        }, 3200);
      }

      function getCurrentUser() {
        if (!currentUserId) return null;
        return state.users.find(function (u) { return u.id === currentUserId; }) || null;
      }

      function getAdminUser() {
        return state.users.find(function (u) { return u.role === 'admin'; }) || null;
      }

      function getAdminEffectiveGmail() {
        var adm = getAdminUser();
        return (state.settings && state.settings.adminGmail) || (adm && adm.gmail) || '';
      }

      function addNotification(targetUserId, title, text) {
        if (!Array.isArray(state.notifications)) state.notifications = [];
        state.notifications.unshift({
          id: 'nt_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          userId: targetUserId,
          title: title || 'Bubble Bank',
          text: text || '',
          date: nowFormatted(),
          read: false
        });
        if (state.notifications.length > 80) {
          state.notifications = state.notifications.slice(0, 80);
        }
      }

      function triggerAppsScript(payload) {
        var url = (state.settings && state.settings.appsScriptUrl || '').trim();
        if (!url || url.indexOf('http') !== 0) return;
        try {
          var encoded = encodeURIComponent(JSON.stringify(payload));
          var sep = url.indexOf('?') === -1 ? '?' : '&';
          fetch(url + sep + 'payload=' + encoded, { method: 'GET', mode: 'no-cors' }).catch(function () {});
          fetch(url, {
            method: 'POST',
            mode: 'no-cors',
            body: JSON.stringify(payload)
          }).catch(function () {});
        } catch (e) {}
      }

      function mergeRemoteData(remote) {
        if (!remote || typeof remote !== 'object') return;
        var base = defaultState();
        if (Array.isArray(remote.users) && remote.users.length > 0) {
          state.users = remote.users.map(function (u, idx) {
            return {
              id: u.id || ('u_' + idx + '_' + Math.random().toString(36).slice(2, 6)),
              login: isInvalidText(u.login) ? ('User' + (idx + 1)) : String(u.login).trim(),
              password: isInvalidText(u.password) ? '1234' : String(u.password),
              firstName: isInvalidText(u.firstName) ? (u.login || 'Участник') : String(u.firstName).trim(),
              lastName: isInvalidText(u.lastName) ? '' : String(u.lastName).trim(),
              role: u.role === 'admin' || String(u.login || '').toLowerCase() === 'admin' ? 'admin' : 'member',
              balance: Number.isFinite(Number(u.balance)) ? Number(u.balance) : 0,
              cardNumber: isInvalidText(u.cardNumber) ? generateCardNumber() : String(u.cardNumber).trim(),
              premium: Boolean(u.premium),
              gmail: isInvalidText(u.gmail) ? '' : String(u.gmail).trim(),
              notifyGmail: u.notifyGmail !== false,
              activeDiscount: u.activeDiscount || null,
              cart: Array.isArray(u.cart) ? u.cart : [],
              history: Array.isArray(u.history)
                ? u.history.filter(function (h) { return !isGarbageHistoryEntry(h); }).map(function (h, i) { return sanitizeHistoryEntry(h, i); })
                : []
            };
          });
          if (!state.users.some(function (u) { return u.role === 'admin'; })) {
            state.users.unshift(base.users[0]);
          }
        }
        if (Array.isArray(remote.products)) state.products = remote.products;
        if (Array.isArray(remote.tariffs)) state.tariffs = remote.tariffs;
        if (Array.isArray(remote.promos)) state.promos = remote.promos;
        if (Array.isArray(remote.orders)) state.orders = remote.orders;
        if (Array.isArray(remote.shoots)) state.shoots = remote.shoots;
        if (Array.isArray(remote.scripts)) state.scripts = remote.scripts;
        if (Array.isArray(remote.messages)) state.messages = remote.messages;
        if (Array.isArray(remote.tickets)) state.tickets = remote.tickets;
        if (Array.isArray(remote.notifications)) state.notifications = remote.notifications;
        if (remote.settings && typeof remote.settings === 'object') {
          var admGmail = remote.settings.adminGmail || '';
          var admUser = state.users.find(function (u) { return u.role === 'admin'; });
          if (!admGmail && admUser && admUser.gmail) admGmail = admUser.gmail;
          state.settings = {
            eurToBc: Number(remote.settings.eurToBc) > 0 ? Number(remote.settings.eurToBc) : 50,
            bcToEur: Number(remote.settings.bcToEur) > 0 ? Number(remote.settings.bcToEur) : 50,
            adminGmail: admGmail,
            appsScriptUrl: remote.settings.appsScriptUrl || '',
            deliveryCost: Number.isFinite(Number(remote.settings.deliveryCost)) ? Math.max(0, Number(remote.settings.deliveryCost)) : 30,
            freeDeliveryForPremium: remote.settings.freeDeliveryForPremium !== false,
            premiumPrice: Number(remote.settings.premiumPrice) > 0 ? Number(remote.settings.premiumPrice) : 500,
            premiumPerks: Array.isArray(remote.settings.premiumPerks) && remote.settings.premiumPerks.length > 0
              ? remote.settings.premiumPerks
              : base.settings.premiumPerks
          };
        }
      }

      async function loadState() {
        var cached = safeGetItem(LOCAL_KEY);
        if (cached) {
          try {
            mergeRemoteData(JSON.parse(cached));
          } catch (e) {}
        }
        try {
          var res = await fetch(FIREBASE_URL + '?t=' + Date.now());
          if (res.ok) {
            var data = await res.json();
            if (data) {
              mergeRemoteData(data);
              safeSetItem(LOCAL_KEY, JSON.stringify(state));
            } else {
              await saveState();
            }
            setSyncStatus('ready');
          } else {
            setSyncStatus('offline');
          }
        } catch (e) {
          setSyncStatus('offline');
        }
        renderAll();
      }

      async function saveState() {
        safeSetItem(LOCAL_KEY, JSON.stringify(state));
        setSyncStatus('saving');
        try {
          var res = await fetch(FIREBASE_URL, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(state)
          });
          setSyncStatus(res.ok ? 'ready' : 'offline');
        } catch (e) {
          setSyncStatus('offline');
        }
      }

      function setSyncStatus(mode) {
        var dot = document.getElementById('syncStatusDot');
        var txt = document.getElementById('syncStatusText');
        if (!dot || !txt) return;
        if (mode === 'saving') {
          dot.className = 'inline-block w-2 h-2 rounded-full bg-amber-500';
          txt.textContent = t('syncSaving');
        } else if (mode === 'offline') {
          dot.className = 'inline-block w-2 h-2 rounded-full bg-slate-400';
          txt.textContent = t('syncOffline');
        } else {
          dot.className = 'inline-block w-2 h-2 rounded-full bg-emerald-500';
          txt.textContent = t('syncReady');
        }
      }

      function escapeHtml(str) {
        return String(str == null ? '' : str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function renderNotificationsBadge() {
        var user = getCurrentUser();
        var badge = document.getElementById('notifBadge');
        if (!user || !badge) return;
        var myNotifs = (state.notifications || []).filter(function (n) {
          return n.userId === user.id || (user.role === 'admin' && n.userId === 'admin');
        });
        var unread = myNotifs.filter(function (n) { return !n.read; }).length;
        if (unread > 0) {
          badge.textContent = String(unread);
          badge.classList.remove('hidden');
        } else {
          badge.classList.add('hidden');
        }
      }

      function renderNotifModalList() {
        var user = getCurrentUser();
        var box = document.getElementById('notifListContainer');
        if (!user || !box) return;
        var myNotifs = (state.notifications || []).filter(function (n) {
          return n.userId === user.id || (user.role === 'admin' && n.userId === 'admin');
        });
        if (!myNotifs.length) {
          box.innerHTML = '<p class="text-xs text-center py-6" style="color: var(--text-muted);">Пока нет уведомлений</p>';
          return;
        }
        box.innerHTML = myNotifs.map(function (n) {
          return '<div class="bb-sub p-3.5 space-y-1 ' + (n.read ? 'opacity-75' : 'border-blue-400') + '">' +
            '<div class="flex items-center justify-between gap-2">' +
              '<span class="font-bold text-xs">' + escapeHtml(n.title) + '</span>' +
              '<span class="text-[11px]" style="color: var(--text-muted);">' + escapeHtml(n.date) + '</span>' +
            '</div>' +
            '<p class="text-xs" style="color: var(--text-muted);">' + escapeHtml(n.text) + '</p>' +
          '</div>';
        }).join('');
      }

      function updateExchangeCalculator() {
        var dirEl = document.getElementById('exchangeDirectionSelect');
        var amtEl = document.getElementById('exchangeAmountInput');
        var outEl = document.getElementById('exchangePreviewResult');
        if (!dirEl || !amtEl || !outEl) return;
        var val = parseFloat(amtEl.value) || 0;
        var eurToBc = Number(state.settings.eurToBc) || 50;
        var bcToEur = Number(state.settings.bcToEur) || 50;
        if (dirEl.value === 'bc_to_eur') {
          var resEur = val > 0 ? (val / bcToEur).toFixed(2) : '0.00';
          outEl.textContent = resEur + ' EUR';
        } else {
          var resBc = val > 0 ? Math.round(val * eurToBc) : 0;
          outEl.textContent = resBc + ' BC';
        }
      }

      function calculateUserCartTotals(user) {
        if (!Array.isArray(user.cart)) user.cart = [];
        var validCart = [];
        var subtotal = 0;
        var totalQty = 0;

        user.cart.forEach(function (item) {
          var prod = (state.products || []).find(function (p) { return p.id === item.productId; });
          if (!prod) return;
          var qty = Math.max(1, Math.floor(Number(item.qty) || 1));
          var unitPrice = Number(prod.price) || 0;
          if (user.activeDiscount && (user.activeDiscount.targetProductId === 'all' || user.activeDiscount.targetProductId === prod.id)) {
            unitPrice = Math.max(1, Math.round(unitPrice * (1 - user.activeDiscount.percent / 100)));
          }
          var lineTotal = unitPrice * qty;
          subtotal += lineTotal;
          totalQty += qty;
          validCart.push({
            product: prod,
            qty: qty,
            unitPrice: unitPrice,
            lineTotal: lineTotal
          });
        });

        user.cart = validCart.map(function (v) { return { productId: v.product.id, qty: v.qty }; });

        var deliveryFee = 0;
        if (validCart.length > 0) {
          var baseDelivery = Math.max(0, Number(state.settings.deliveryCost) || 0);
          if (user.premium && state.settings.freeDeliveryForPremium !== false) {
            deliveryFee = 0;
          } else {
            deliveryFee = baseDelivery;
          }
        }

        return {
          items: validCart,
          totalQty: totalQty,
          subtotal: subtotal,
          deliveryFee: deliveryFee,
          grandTotal: subtotal + deliveryFee
        };
      }

      function renderUserView(user) {
        document.querySelectorAll('.user-nav-btn').forEach(function (btn) {
          btn.classList.toggle('bb-tab-active', btn.getAttribute('data-user-tab') === activeUserTab);
        });
        document.querySelectorAll('.user-tab-pane').forEach(function (pane) {
          pane.classList.toggle('hidden', pane.id !== 'userTab-' + activeUserTab);
        });

        var cartTotals = calculateUserCartTotals(user);
        var navCartBadge = document.getElementById('userCartNavBadge');
        if (cartTotals.totalQty > 0) {
          navCartBadge.textContent = String(cartTotals.totalQty);
          navCartBadge.classList.remove('hidden');
        } else {
          navCartBadge.classList.add('hidden');
        }

        // Виртуальная карта
        var cardEl = document.getElementById('userVirtualCard');
        var premBadge = document.getElementById('userCardPremiumBadge');
        if (user.premium) {
          cardEl.className = 'virtual-card-premium p-6 sm:p-7 flex flex-col justify-between min-h-[215px]';
          premBadge.classList.remove('hidden');
        } else {
          cardEl.className = 'virtual-card p-6 sm:p-7 flex flex-col justify-between min-h-[215px]';
          premBadge.classList.add('hidden');
        }
        document.getElementById('userBalanceValue').textContent = String(user.balance || 0);
        var fullName = ((user.firstName || '') + ' ' + (user.lastName || '')).trim() || user.login;
        document.getElementById('userCardHolderName').textContent = fullName;
        document.getElementById('userCardNumberDisplay').textContent = user.cardNumber || '4400 0000 0000 0000';

        // Получатели перевода
        var recSel = document.getElementById('transferRecipientSelect');
        var others = state.users.filter(function (u) { return u.id !== user.id; });
        recSel.innerHTML = others.map(function (u) {
          var name = ((u.firstName || '') + ' ' + (u.lastName || '')).trim() || u.login;
          return '<option value="' + escapeHtml(u.id) + '">' + escapeHtml(name) + ' (@' + escapeHtml(u.login) + ')</option>';
        }).join('');

        // История операций
        var histBox = document.getElementById('userHistoryList');
        var cleanHist = (user.history || []).filter(function (h) { return !isGarbageHistoryEntry(h); }).map(function (h, i) { return sanitizeHistoryEntry(h, i); }).reverse();
        histBox.innerHTML = cleanHist.length
          ? cleanHist.map(function (h) {
              var isPos = h.amount >= 0;
              return '<div class="bb-sub p-3.5 flex items-center justify-between gap-3">' +
                '<div>' +
                  '<div class="font-bold text-xs sm:text-sm">' + escapeHtml(h.text) + '</div>' +
                  '<div class="text-[11px]" style="color: var(--text-muted);">' + escapeHtml(h.date) + '</div>' +
                '</div>' +
                '<div class="font-extrabold text-sm ' + (isPos ? 'text-emerald-600' : 'text-rose-600') + '">' +
                  (isPos ? '+' : '') + h.amount + ' BC' +
                '</div>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Операций пока нет.</p>';

        // Блок Бабл Премиум (преимущества и кнопка покупки)
        var premPerksBox = document.getElementById('userPremiumPerksList');
        var perks = state.settings.premiumPerks || [];
        premPerksBox.innerHTML = perks.length
          ? perks.map(function (pk) {
              return '<div class="bb-sub p-3 text-xs font-semibold flex items-start gap-2">' +
                '<span class="text-amber-500 font-extrabold">★</span>' +
                '<span>' + escapeHtml(pk) + '</span>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Администратор скоро добавит описание привилегий.</p>';

        var premActionBox = document.getElementById('userPremiumActionArea');
        var premPrice = Number(state.settings.premiumPrice) || 500;
        if (user.premium) {
          premActionBox.innerHTML = '<span class="px-4 py-2 rounded-xl bg-emerald-100 text-emerald-800 text-xs font-extrabold">✓ У вас подключён Бабл Премиум</span>';
        } else {
          premActionBox.innerHTML = '<button type="button" id="btnUserBuyPremium" class="bb-btn bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs py-2.5 px-4">★ Подключить Бабл Премиум за ' + premPrice + ' BC</button>';
        }

        // Корзина участника
        document.getElementById('cartHeaderCount').textContent = String(cartTotals.totalQty);
        var cartItemsBox = document.getElementById('userCartItemsContainer');
        var cartCheckoutPanel = document.getElementById('userCartCheckoutPanel');

        if (!cartTotals.items.length) {
          cartItemsBox.innerHTML = '<p class="text-xs py-3" style="color: var(--text-muted);">Ваша корзина пуста. Добавляйте нужные товары из магазина ниже!</p>';
          cartCheckoutPanel.classList.add('hidden');
        } else {
          cartCheckoutPanel.classList.remove('hidden');
          cartItemsBox.innerHTML = cartTotals.items.map(function (ci) {
            return '<div class="bb-sub p-3.5 flex flex-wrap items-center justify-between gap-3">' +
              '<div class="flex items-center gap-3">' +
                (ci.product.photo
                  ? '<img src="' + escapeHtml(ci.product.photo) + '" class="w-12 h-12 rounded-xl object-cover" alt="" />'
                  : '<div class="w-12 h-12 rounded-xl bg-blue-50 flex items-center justify-center text-lg">🛍️</div>') +
                '<div>' +
                  '<div class="font-extrabold text-xs sm:text-sm">' + escapeHtml(ci.product.title) + '</div>' +
                  '<div class="text-xs" style="color: var(--text-muted);">' + ci.unitPrice + ' BC × ' + ci.qty + ' шт. = <b class="text-blue-600">' + ci.lineTotal + ' BC</b></div>' +
                '</div>' +
              '</div>' +
              '<div class="flex items-center gap-1.5">' +
                '<button type="button" data-cart-dec="' + escapeHtml(ci.product.id) + '" class="bb-btn bb-btn-soft py-1 px-2.5 text-xs">−</button>' +
                '<span class="px-2 font-extrabold text-xs">' + ci.qty + '</span>' +
                '<button type="button" data-cart-inc="' + escapeHtml(ci.product.id) + '" class="bb-btn bb-btn-soft py-1 px-2.5 text-xs">+</button>' +
                '<button type="button" data-cart-rem="' + escapeHtml(ci.product.id) + '" class="bb-btn py-1 px-2.5 text-xs bg-rose-100 text-rose-700 ml-1">✕</button>' +
              '</div>' +
            '</div>';
          }).join('');

          document.getElementById('cartSubtotalText').textContent = cartTotals.subtotal + ' BC';
          document.getElementById('cartDeliveryFeeText').textContent = cartTotals.deliveryFee === 0
            ? (user.premium && state.settings.freeDeliveryForPremium !== false ? '0 BC (Бесплатно для Бабл Премиум)' : '0 BC')
            : (cartTotals.deliveryFee + ' BC');
          document.getElementById('cartGrandTotalText').textContent = cartTotals.grandTotal + ' BC';
        }

        // Активная скидка по промокоду
        var discBanner = document.getElementById('userActiveDiscountBanner');
        if (user.activeDiscount && user.activeDiscount.percent > 0) {
          discBanner.classList.remove('hidden');
          discBanner.textContent = 'Активна скидка ' + user.activeDiscount.percent + '% по промокоду ' + user.activeDiscount.code + '!';
        } else {
          discBanner.classList.add('hidden');
        }

        // Курс обмена
        var rBadge = document.getElementById('exchangeRateBadge');
        rBadge.textContent = '1 EUR = ' + state.settings.eurToBc + ' BC  |  ' + state.settings.bcToEur + ' BC = 1 EUR';
        updateExchangeCalculator();

        // Витрина магазина (кнопка "В корзину")
        var shopGrid = document.getElementById('userShopGrid');
        shopGrid.innerHTML = (state.products || []).map(function (p) {
          var finalPrice = Number(p.price) || 0;
          var discountTag = '';
          if (user.activeDiscount && (user.activeDiscount.targetProductId === 'all' || user.activeDiscount.targetProductId === p.id)) {
            finalPrice = Math.max(1, Math.round(finalPrice * (1 - user.activeDiscount.percent / 100)));
            discountTag = '<span class="px-2 py-0.5 rounded-md bg-emerald-100 text-emerald-800 text-[10px] font-extrabold">-' + user.activeDiscount.percent + '%</span>';
          }
          var inCartEntry = (user.cart || []).find(function (c) { return c.productId === p.id; });
          var imgHtml = p.photo
            ? '<img src="' + escapeHtml(p.photo) + '" alt="' + escapeHtml(p.title) + '" class="w-full h-36 object-cover rounded-xl mb-3" />'
            : '<div class="w-full h-36 rounded-xl mb-3 flex items-center justify-center bg-blue-50 text-blue-600 font-extrabold text-2xl">🛍️</div>';
          return '<div class="bb-sub p-4 flex flex-col justify-between">' +
            '<div>' +
              imgHtml +
              '<div class="flex items-start justify-between gap-2">' +
                '<h4 class="font-extrabold text-sm">' + escapeHtml(p.title) + '</h4>' +
                discountTag +
              '</div>' +
              '<p class="text-xs mt-1" style="color: var(--text-muted);">' + escapeHtml(p.description || '') + '</p>' +
            '</div>' +
            '<div class="mt-4 pt-3 border-t flex items-center justify-between gap-2" style="border-color: var(--border-col);">' +
              '<span class="font-extrabold text-blue-600 text-sm">' + finalPrice + ' BC</span>' +
              '<button type="button" data-add-to-cart="' + escapeHtml(p.id) + '" class="bb-btn bb-btn-primary py-1.5 px-3 text-xs">' +
                (inCartEntry ? '🛒 В корзине (' + inCartEntry.qty + ') +1' : '🛒 В корзину') +
              '</button>' +
            '</div>' +
          '</div>';
        }).join('');

        // Тарифы
        document.getElementById('userTariffsList').innerHTML = (state.tariffs || []).map(function (tr) {
          return '<div class="bb-sub p-3 flex items-center justify-between gap-2 text-xs">' +
            '<span class="font-semibold">' + escapeHtml(tr.title) + '</span>' +
            '<span class="font-extrabold text-emerald-600">' + escapeHtml(tr.reward) + '</span>' +
          '</div>';
        }).join('');

        // Заказы пользователя
        var myOrders = (state.orders || []).filter(function (o) { return o.userId === user.id; }).slice().reverse();
        document.getElementById('userOrdersList').innerHTML = myOrders.length
          ? myOrders.map(function (o) {
              return '<div class="bb-sub p-3 flex items-center justify-between gap-2 text-xs">' +
                '<div>' +
                  '<div class="font-bold">' + escapeHtml(o.title) + '</div>' +
                  '<div style="color: var(--text-muted);">' + escapeHtml(o.date) + '</div>' +
                '</div>' +
                '<span class="px-2.5 py-1 rounded-lg font-bold bg-blue-100 text-blue-800 whitespace-nowrap">' + escapeHtml(o.status) + '</span>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Заказов пока нет.</p>';

        // Съёмки и сценарии
        document.getElementById('userShootsList').innerHTML = (state.shoots || []).map(function (s) {
          var meetBtn = s.meetLink ? '<a href="' + escapeHtml(s.meetLink) + '" target="_blank" rel="noopener" class="bb-btn bb-btn-primary py-1.5 px-3 text-xs">🎥 Google Meet</a>' : '';
          var docBtn = s.docLink ? '<a href="' + escapeHtml(s.docLink) + '" target="_blank" rel="noopener" class="bb-btn bb-btn-soft py-1.5 px-3 text-xs">📄 Google Документ</a>' : '';
          return '<div class="bb-sub p-4 space-y-2">' +
            '<div class="font-extrabold text-sm">' + escapeHtml(s.title) + '</div>' +
            '<div class="text-xs" style="color: var(--text-muted);">📅 ' + escapeHtml((s.date || '').replace('T', ' ')) + ' • 📍 ' + escapeHtml(s.location || '') + '</div>' +
            (s.notes ? '<p class="text-xs">' + escapeHtml(s.notes) + '</p>' : '') +
            '<div class="flex flex-wrap gap-2 pt-1">' + meetBtn + docBtn + '</div>' +
          '</div>';
        }).join('') || '<p class="text-xs" style="color: var(--text-muted);">Съёмок пока не назначено.</p>';

        document.getElementById('userScriptsList').innerHTML = (state.scripts || []).map(function (sc) {
          var docBtn = sc.docLink ? '<a href="' + escapeHtml(sc.docLink) + '" target="_blank" rel="noopener" class="bb-btn bb-btn-primary py-1.5 px-3 text-xs">📄 Открыть Google Документ</a>' : '';
          return '<div class="bb-sub p-4 space-y-2">' +
            '<div class="flex items-center justify-between gap-2">' +
              '<span class="font-extrabold text-sm">' + escapeHtml(sc.title) + '</span>' +
              '<span class="px-2 py-0.5 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-extrabold">+' + (sc.reward || 0) + ' BC</span>' +
            '</div>' +
            '<p class="text-xs" style="color: var(--text-muted);">' + escapeHtml(sc.body || '') + '</p>' +
            '<div>' + docBtn + '</div>' +
          '</div>';
        }).join('') || '<p class="text-xs" style="color: var(--text-muted);">Сценариев пока нет.</p>';

        // Почта
        var mailSel = document.getElementById('userMailRecipientSelect');
        var mailOpts = '<option value="all">Всем участникам и администратору</option>';
        state.users.filter(function (u) { return u.id !== user.id; }).forEach(function (u) {
          var nm = ((u.firstName || '') + ' ' + (u.lastName || '')).trim() || u.login;
          mailOpts += '<option value="' + escapeHtml(u.id) + '">' + escapeHtml(nm) + (u.role === 'admin' ? ' (Админ)' : '') + '</option>';
        });
        mailSel.innerHTML = mailOpts;

        var inbox = (state.messages || []).filter(function (m) { return m.toId === user.id || m.toId === 'all'; }).slice().reverse();
        document.getElementById('userInboxList').innerHTML = inbox.length
          ? inbox.map(function (m) {
              return '<div class="bb-sub p-3.5 space-y-1">' +
                '<div class="flex items-center justify-between gap-2">' +
                  '<span class="font-extrabold text-xs">' + escapeHtml(m.subject) + ' (от: ' + escapeHtml(m.fromName) + ')</span>' +
                  '<span class="text-[11px]" style="color: var(--text-muted);">' + escapeHtml(m.date) + '</span>' +
                '</div>' +
                '<p class="text-xs">' + escapeHtml(m.body) + '</p>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Входящих писем пока нет.</p>';

        // Профиль
        var fnEl = document.getElementById('profFirstName');
        var lnEl = document.getElementById('profLastName');
        var gmEl = document.getElementById('profGmailInput');
        if (document.activeElement !== fnEl) fnEl.value = user.firstName || '';
        if (document.activeElement !== lnEl) lnEl.value = user.lastName || '';
        if (document.activeElement !== gmEl) gmEl.value = user.gmail || '';
        document.getElementById('profNotifyGmailCheck').checked = Boolean(user.gmail) && user.notifyGmail !== false;
        document.getElementById('btnUnlinkUserGmail').classList.toggle('hidden', !user.gmail);
      }

      function renderAdminView() {
        document.querySelectorAll('.admin-nav-btn').forEach(function (btn) {
          btn.classList.toggle('bb-tab-active', btn.getAttribute('data-admin-tab') === activeAdminTab);
        });
        document.querySelectorAll('.admin-tab-pane').forEach(function (pane) {
          pane.classList.toggle('hidden', pane.id !== 'adminTab-' + activeAdminTab);
        });

        var admGmail = getAdminEffectiveGmail();
        var admGmailDisp = document.getElementById('admProfileGmailDisplay');
        var admQuickInput = document.getElementById('admQuickGmailInput');
        if (admGmailDisp) admGmailDisp.textContent = admGmail || 'не привязан';
        if (admQuickInput && document.activeElement !== admQuickInput) admQuickInput.value = admGmail;

        var members = state.users.filter(function (u) { return u.role !== 'admin'; });

        var balSel = document.getElementById('admBalanceUserSelect');
        balSel.innerHTML = members.map(function (u) {
          var nm = ((u.firstName || '') + ' ' + (u.lastName || '')).trim() || u.login;
          return '<option value="' + escapeHtml(u.id) + '">' + escapeHtml(nm) + ' (' + u.balance + ' BC)</option>';
        }).join('');

        // Карточки участников
        var usersContainer = document.getElementById('adminUsersContainer');
        usersContainer.innerHTML = members.map(function (u) {
          var cleanOps = (u.history || []).filter(function (h) { return !isGarbageHistoryEntry(h); }).map(function (h, i) { return sanitizeHistoryEntry(h, i); });
          var opsHtml = cleanOps.length
            ? '<details class="text-xs pt-2">' +
                '<summary class="cursor-pointer font-bold" style="color: var(--text-muted);">Операции участника (' + cleanOps.length + ')</summary>' +
                '<div class="mt-2 space-y-1.5 max-h-40 overflow-y-auto pr-1">' +
                  cleanOps.slice().reverse().map(function (op) {
                    return '<div class="flex items-center justify-between px-3 py-1.5 rounded-xl border" style="background-color: var(--bg-card); border-color: var(--border-col);">' +
                      '<span class="truncate pr-2">' + escapeHtml(op.text) + ' (' + (op.amount >= 0 ? '+' : '') + op.amount + ' BC) • ' + escapeHtml(op.date) + '</span>' +
                      '<button type="button" data-adm-del-op="' + escapeHtml(u.id) + '|' + escapeHtml(op.id) + '" class="text-rose-600 font-extrabold px-1.5 hover:bg-rose-50 rounded">✕</button>' +
                    '</div>';
                  }).join('') +
                '</div>' +
              '</details>'
            : '';

          return '<div class="bb-sub p-4 sm:p-5 space-y-3" data-user-card="' + escapeHtml(u.id) + '">' +
            '<div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b" style="border-color: var(--border-col);">' +
              '<div class="flex items-center gap-2 flex-wrap">' +
                '<span class="font-extrabold text-sm">@' + escapeHtml(u.login) + '</span>' +
                '<span class="px-2.5 py-0.5 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-extrabold">' + u.balance + ' BC</span>' +
                (u.premium
                  ? '<span class="px-2.5 py-0.5 rounded-lg bg-amber-400 text-slate-950 text-xs font-extrabold">★ Бабл Премиум АКТИВЕН</span>'
                  : '<span class="px-2.5 py-0.5 rounded-lg bg-slate-200 text-slate-700 text-xs font-semibold">Обычный тариф</span>') +
                '<span class="text-xs font-semibold ' + (u.gmail ? 'text-blue-600' : 'text-slate-400') + '">' +
                  (u.gmail ? '📧 ' + escapeHtml(u.gmail) : '📧 Gmail не привязан') +
                '</span>' +
              '</div>' +
              '<div class="flex flex-wrap items-center gap-2">' +
                '<button type="button" data-adm-toggle-premium="' + escapeHtml(u.id) + '" class="bb-btn py-1.5 px-3 text-xs ' + (u.premium ? 'bg-amber-100 text-amber-900' : 'bg-indigo-600 text-white') + '">' +
                  (u.premium ? 'Отключить Премиум' : '★ Подключить Премиум бесплатно') +
                '</button>' +
                (u.gmail ? '<button type="button" data-adm-unlink-gmail="' + escapeHtml(u.id) + '" class="bb-btn py-1.5 px-3 text-xs bg-amber-50 text-amber-800 border border-amber-200">Отвязать Gmail</button>' : '') +
                '<button type="button" data-adm-delete-user="' + escapeHtml(u.id) + '" class="bb-btn py-1.5 px-3 text-xs bg-rose-600 text-white">Удалить</button>' +
              '</div>' +
            '</div>' +

            '<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs">' +
              '<div>' +
                '<label class="block font-bold mb-1">Имя</label>' +
                '<input type="text" data-edit-field="firstName" value="' + escapeHtml(u.firstName || '') + '" class="bb-input py-1.5 text-xs" />' +
              '</div>' +
              '<div>' +
                '<label class="block font-bold mb-1">Фамилия</label>' +
                '<input type="text" data-edit-field="lastName" value="' + escapeHtml(u.lastName || '') + '" class="bb-input py-1.5 text-xs" />' +
              '</div>' +
              '<div>' +
                '<label class="block font-bold mb-1">Логин</label>' +
                '<input type="text" data-edit-field="login" value="' + escapeHtml(u.login || '') + '" class="bb-input py-1.5 text-xs" />' +
              '</div>' +
              '<div>' +
                '<label class="block font-bold mb-1">Текущий пароль (виден админу)</label>' +
                '<input type="text" data-edit-field="password" value="' + escapeHtml(u.password || '') + '" class="bb-input py-1.5 text-xs font-mono" />' +
              '</div>' +
              '<div>' +
                '<label class="block font-bold mb-1">Номер карты</label>' +
                '<input type="text" data-edit-field="cardNumber" value="' + escapeHtml(u.cardNumber || '') + '" class="bb-input py-1.5 text-xs font-mono" />' +
              '</div>' +
              '<div>' +
                '<label class="block font-bold mb-1">Баланс (BC)</label>' +
                '<input type="number" data-edit-field="balance" value="' + escapeHtml(String(u.balance || 0)) + '" class="bb-input py-1.5 text-xs font-bold" />' +
              '</div>' +
              '<div class="sm:col-span-2">' +
                '<label class="block font-bold mb-1">Привязанный Gmail</label>' +
                '<input type="email" data-edit-field="gmail" value="' + escapeHtml(u.gmail || '') + '" placeholder="Не привязан" class="bb-input py-1.5 text-xs" />' +
              '</div>' +
              '<div class="flex items-end">' +
                '<button type="button" data-adm-save-user="' + escapeHtml(u.id) + '" class="bb-btn bb-btn-primary w-full py-2 text-xs">Сохранить данные участника</button>' +
              '</div>' +
            '</div>' +
            opsHtml +
          '</div>';
        }).join('') || '<p class="text-xs" style="color: var(--text-muted);">Участников пока нет.</p>';

        // Заказы и обмены
        var statuses = ['На рассмотрении', 'Отложено', 'На подготовке', 'Почти готово', 'В пути', 'Выполнено', 'Отклонено'];
        var ordersBox = document.getElementById('adminOrdersList');
        var allOrders = (state.orders || []).slice().reverse();
        ordersBox.innerHTML = allOrders.length
          ? allOrders.map(function (o) {
              var opts = statuses.map(function (st) {
                return '<option value="' + st + '"' + (o.status === st ? ' selected' : '') + '>' + st + '</option>';
              }).join('');
              return '<div class="bb-sub p-4 flex flex-wrap items-center justify-between gap-3">' +
                '<div>' +
                  '<div class="font-extrabold text-sm">' + escapeHtml(o.title) + '</div>' +
                  '<div class="text-xs" style="color: var(--text-muted);">От: <b>' + escapeHtml(o.userName) + '</b> • ' + escapeHtml(o.date) + '</div>' +
                '</div>' +
                '<div class="flex items-center gap-2">' +
                  '<select data-adm-order-status="' + escapeHtml(o.id) + '" class="bb-input py-1.5 text-xs w-44">' + opts + '</select>' +
                  '<button type="button" data-adm-del-order="' + escapeHtml(o.id) + '" class="bb-btn py-1.5 px-3 text-xs bg-rose-100 text-rose-700 hover:bg-rose-200">Удалить</button>' +
                '</div>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Заказов и заявок пока нет.</p>';

        // Настройки доставки и Бабл Премиум
        var delInput = document.getElementById('admDeliveryCostInput');
        var premPriceInput = document.getElementById('admPremiumPriceInput');
        if (document.activeElement !== delInput) delInput.value = state.settings.deliveryCost;
        if (document.activeElement !== premPriceInput) premPriceInput.value = state.settings.premiumPrice;
        document.getElementById('admFreeDeliveryPremCheck').checked = state.settings.freeDeliveryForPremium !== false;

        document.getElementById('adminPremiumPerksList').innerHTML = (state.settings.premiumPerks || []).map(function (pk, idx) {
          return '<div class="bb-sub p-2.5 flex items-center justify-between gap-2 text-xs">' +
            '<span>★ ' + escapeHtml(pk) + '</span>' +
            '<button type="button" data-adm-del-perk="' + idx + '" class="text-rose-600 font-bold px-2">✕</button>' +
          '</div>';
        }).join('');

        // Курсы обмена
        var r1 = document.getElementById('admRateEurToBc');
        var r2 = document.getElementById('admRateBcToEur');
        if (document.activeElement !== r1) r1.value = state.settings.eurToBc || 50;
        if (document.activeElement !== r2) r2.value = state.settings.bcToEur || 50;

        // Товары, промокоды, тарифы
        var promoTargetSel = document.getElementById('admPromoTargetProduct');
        promoTargetSel.innerHTML = '<option value="all">На любой товар</option>' +
          (state.products || []).map(function (p) { return '<option value="' + escapeHtml(p.id) + '">' + escapeHtml(p.title) + '</option>'; }).join('');

        document.getElementById('adminProductsList').innerHTML = (state.products || []).map(function (p) {
          return '<div class="bb-sub p-3 flex items-center justify-between gap-3">' +
            '<div class="flex items-center gap-3">' +
              (p.photo ? '<img src="' + escapeHtml(p.photo) + '" class="w-12 h-12 rounded-xl object-cover" alt="" />' : '<div class="w-12 h-12 rounded-xl bg-blue-50 flex items-center justify-center">🛍️</div>') +
              '<div>' +
                '<div class="font-bold text-xs">' + escapeHtml(p.title) + ' — <span class="text-blue-600">' + p.price + ' BC</span></div>' +
                '<div class="text-[11px]" style="color: var(--text-muted);">' + escapeHtml(p.description || '') + '</div>' +
              '</div>' +
            '</div>' +
            '<button type="button" data-adm-del-prod="' + escapeHtml(p.id) + '" class="bb-btn py-1 px-2.5 text-xs bg-rose-100 text-rose-700">✕</button>' +
          '</div>';
        }).join('');

        document.getElementById('adminPromosList').innerHTML = (state.promos || []).map(function (pr) {
          var label = '';
          if (pr.type === 'bonus') label = '+' + pr.value + ' BC';
          else if (pr.type === 'discount') label = 'Скидка ' + pr.value + '%';
          else label = 'Бесплатный Бабл Премиум';
          return '<div class="bb-sub p-2.5 flex items-center justify-between text-xs">' +
            '<span><b class="font-mono">' + escapeHtml(pr.code) + '</b> — ' + label + '</span>' +
            '<button type="button" data-adm-del-promo="' + escapeHtml(pr.id) + '" class="text-rose-600 font-bold px-2">✕</button>' +
          '</div>';
        }).join('');

        document.getElementById('adminTariffsList').innerHTML = (state.tariffs || []).map(function (tr) {
          return '<div class="bb-sub p-2.5 flex items-center justify-between text-xs">' +
            '<span>' + escapeHtml(tr.title) + ' — <b>' + escapeHtml(tr.reward) + '</b></span>' +
            '<button type="button" data-adm-del-tariff="' + escapeHtml(tr.id) + '" class="text-rose-600 font-bold px-2">✕</button>' +
          '</div>';
        }).join('');

        // Съёмки и сценарии
        document.getElementById('adminShootsList').innerHTML = (state.shoots || []).map(function (s) {
          return '<div class="bb-sub p-3.5 flex items-start justify-between gap-2 text-xs">' +
            '<div class="space-y-1">' +
              '<div class="font-extrabold text-sm">' + escapeHtml(s.title) + '</div>' +
              '<div style="color: var(--text-muted);">' + escapeHtml((s.date || '').replace('T', ' ')) + ' • ' + escapeHtml(s.location || '') + '</div>' +
              '<div class="flex flex-wrap gap-2 pt-1">' +
                (s.meetLink ? '<a href="' + escapeHtml(s.meetLink) + '" target="_blank" rel="noopener" class="text-blue-600 font-bold underline">Google Meet</a>' : '') +
                (s.docLink ? '<a href="' + escapeHtml(s.docLink) + '" target="_blank" rel="noopener" class="text-emerald-600 font-bold underline">Google Документ</a>' : '') +
              '</div>' +
            '</div>' +
            '<button type="button" data-adm-del-shoot="' + escapeHtml(s.id) + '" class="text-rose-600 font-bold px-2">✕</button>' +
          '</div>';
        }).join('');

        document.getElementById('adminScriptsList').innerHTML = (state.scripts || []).map(function (sc) {
          return '<div class="bb-sub p-3.5 flex items-start justify-between gap-2 text-xs">' +
            '<div class="space-y-1">' +
              '<div class="font-extrabold text-sm">' + escapeHtml(sc.title) + ' (+' + (sc.reward || 0) + ' BC)</div>' +
              '<p style="color: var(--text-muted);">' + escapeHtml(sc.body || '') + '</p>' +
              (sc.docLink ? '<a href="' + escapeHtml(sc.docLink) + '" target="_blank" rel="noopener" class="text-blue-600 font-bold underline">Google Документ</a>' : '') +
            '</div>' +
            '<button type="button" data-adm-del-script="' + escapeHtml(sc.id) + '" class="text-rose-600 font-bold px-2">✕</button>' +
          '</div>';
        }).join('');

        // Почта и Поддержка
        var admMailSel = document.getElementById('admMailRecipientSelect');
        var admOpts = '<option value="all">Всем участникам сразу</option>';
        members.forEach(function (u) {
          var nm = ((u.firstName || '') + ' ' + (u.lastName || '')).trim() || u.login;
          admOpts += '<option value="' + escapeHtml(u.id) + '">' + escapeHtml(nm) + ' (' + (u.gmail || 'без Gmail') + ')</option>';
        });
        admMailSel.innerHTML = admOpts;

        var ticketsBox = document.getElementById('adminSupportTicketsList');
        var tickets = (state.tickets || []).slice().reverse();
        ticketsBox.innerHTML = tickets.length
          ? tickets.map(function (tk) {
              return '<div class="bb-sub p-3.5 space-y-1.5 text-xs">' +
                '<div class="flex items-center justify-between gap-2">' +
                  '<span class="font-extrabold">' + escapeHtml(tk.subject) + '</span>' +
                  '<span class="px-2 py-0.5 rounded-md font-bold ' + (tk.status === 'Решено' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800') + '">' + escapeHtml(tk.status) + '</span>' +
                '</div>' +
                '<div style="color: var(--text-muted);">От: <b>' + escapeHtml(tk.userName) + '</b> • ' + escapeHtml(tk.date) + '</div>' +
                '<p>' + escapeHtml(tk.body) + '</p>' +
                '<div class="flex gap-2 pt-1">' +
                  '<button type="button" data-adm-ticket-done="' + escapeHtml(tk.id) + '" class="bb-btn py-1 px-2.5 text-[11px] bg-emerald-600 text-white">Отметить решённым</button>' +
                  '<button type="button" data-adm-ticket-del="' + escapeHtml(tk.id) + '" class="bb-btn py-1 px-2.5 text-[11px] bg-rose-100 text-rose-700">Удалить</button>' +
                '</div>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Обращений в поддержку пока нет.</p>';

        var adminInbox = (state.messages || []).filter(function (m) { return m.toId === 'u_admin' || m.toId === 'admin' || m.toId === 'all'; }).slice().reverse();
        document.getElementById('adminInboxList').innerHTML = adminInbox.length
          ? adminInbox.map(function (m) {
              return '<div class="bb-sub p-3.5 space-y-1 text-xs">' +
                '<div class="flex items-center justify-between">' +
                  '<span class="font-extrabold">' + escapeHtml(m.subject) + ' (от: ' + escapeHtml(m.fromName) + ')</span>' +
                  '<span style="color: var(--text-muted);">' + escapeHtml(m.date) + '</span>' +
                '</div>' +
                '<p>' + escapeHtml(m.body) + '</p>' +
              '</div>';
            }).join('')
          : '<p class="text-xs" style="color: var(--text-muted);">Сообщений пока нет.</p>';

        // Настройки Google
        var gMail = document.getElementById('admSettingsGmail');
        var gUrl = document.getElementById('admSettingsScriptUrl');
        if (document.activeElement !== gMail) gMail.value = admGmail;
        if (document.activeElement !== gUrl) gUrl.value = state.settings.appsScriptUrl || '';
      }

      function renderAll() {
        applyTranslations();
        var user = getCurrentUser();
        var authSec = document.getElementById('authSection');
        var userSec = document.getElementById('userSection');
        var adminSec = document.getElementById('adminSection');
        var btnNotif = document.getElementById('btnOpenNotif');
        var btnLogout = document.getElementById('btnLogout');
        var headerAdmBadge = document.getElementById('headerAdminGmailBadge');

        if (!user) {
          authSec.classList.remove('hidden');
          userSec.classList.add('hidden');
          adminSec.classList.add('hidden');
          btnNotif.classList.add('hidden');
          btnLogout.classList.add('hidden');
          if (headerAdmBadge) headerAdmBadge.classList.add('hidden');
          return;
        }

        authSec.classList.add('hidden');
        btnNotif.classList.remove('hidden');
        btnLogout.classList.remove('hidden');
        renderNotificationsBadge();

        if (user.role === 'admin') {
          adminSec.classList.remove('hidden');
          userSec.classList.add('hidden');
          var admMail = getAdminEffectiveGmail();
          if (headerAdmBadge) {
            if (admMail) {
              headerAdmBadge.textContent = 'Admin Gmail: ' + admMail;
              headerAdmBadge.classList.remove('hidden');
            } else {
              headerAdmBadge.classList.add('hidden');
            }
          }
          renderAdminView();
        } else {
          userSec.classList.remove('hidden');
          adminSec.classList.add('hidden');
          if (headerAdmBadge) headerAdmBadge.classList.add('hidden');
          renderUserView(user);
        }
      }

      function openTwoStepDelete(userId, userLabel) {
        pendingDeleteAction = { userId: userId, userLabel: userLabel };
        pendingDeleteStep = 1;
        document.getElementById('deleteModalTitle').textContent = 'Шаг 1 из 2: Удаление аккаунта';
        document.getElementById('deleteModalText').textContent = 'Точно вы хотите удалить аккаунт (' + userLabel + ')?';
        document.getElementById('deleteConfirmModal').classList.remove('hidden');
      }

      function initEvents() {
        document.querySelectorAll('.lang-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            currentLang = btn.getAttribute('data-set-lang') || 'ru';
            safeSetItem('bubble_bank_lang', currentLang);
            renderAll();
          });
        });

        document.getElementById('btnToggleTheme').addEventListener('click', function () {
          applyTheme(currentTheme === 'dark' ? 'light' : 'dark');
        });

        document.getElementById('btnOpenNotif').addEventListener('click', function () {
          renderNotifModalList();
          document.getElementById('notifModal').classList.remove('hidden');
        });
        document.getElementById('btnCloseNotifModal').addEventListener('click', function () {
          document.getElementById('notifModal').classList.add('hidden');
        });
        document.getElementById('btnMarkAllNotifRead').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          (state.notifications || []).forEach(function (n) {
            if (n.userId === user.id || (user.role === 'admin' && n.userId === 'admin')) n.read = true;
          });
          await saveState();
          renderNotificationsBadge();
          renderNotifModalList();
        });
        document.getElementById('btnClearAllNotif').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          state.notifications = (state.notifications || []).filter(function (n) {
            return !(n.userId === user.id || (user.role === 'admin' && n.userId === 'admin'));
          });
          await saveState();
          renderNotificationsBadge();
          renderNotifModalList();
        });

        document.getElementById('btnCancelDeleteModal').addEventListener('click', function () {
          pendingDeleteAction = null;
          pendingDeleteStep = 0;
          document.getElementById('deleteConfirmModal').classList.add('hidden');
        });
        document.getElementById('btnConfirmDeleteStep').addEventListener('click', async function () {
          if (!pendingDeleteAction) return;
          if (pendingDeleteStep === 1) {
            pendingDeleteStep = 2;
            document.getElementById('deleteModalTitle').textContent = 'Шаг 2 из 2: Окончательное подтверждение';
            document.getElementById('deleteModalText').textContent = 'Этот сайт точно удалит ваш аккаунт (' + pendingDeleteAction.userLabel + '). Продолжить?';
            return;
          }
          var targetId = pendingDeleteAction.userId;
          var isSelf = currentUserId === targetId;
          state.users = state.users.filter(function (u) { return u.id !== targetId; });
          pendingDeleteAction = null;
          pendingDeleteStep = 0;
          document.getElementById('deleteConfirmModal').classList.add('hidden');
          if (isSelf) {
            currentUserId = null;
            safeRemoveItem(SESSION_KEY);
          }
          await saveState();
          renderAll();
          showToast('Аккаунт успешно удалён', 'success');
        });

        var tabLoginBtn = document.getElementById('tabLoginBtn');
        var tabRegisterBtn = document.getElementById('tabRegisterBtn');
        var loginBox = document.getElementById('loginFormBox');
        var regBox = document.getElementById('registerFormBox');

        tabLoginBtn.addEventListener('click', function () {
          tabLoginBtn.classList.add('bb-tab-active');
          tabRegisterBtn.classList.remove('bb-tab-active');
          loginBox.classList.remove('hidden');
          regBox.classList.add('hidden');
        });
        tabRegisterBtn.addEventListener('click', function () {
          tabRegisterBtn.classList.add('bb-tab-active');
          tabLoginBtn.classList.remove('bb-tab-active');
          regBox.classList.remove('hidden');
          loginBox.classList.add('hidden');
        });

        document.getElementById('btnSubmitLogin').addEventListener('click', function () {
          var loginVal = document.getElementById('loginInput').value.trim();
          var passVal = document.getElementById('passwordInput').value.trim();
          if (!loginVal || !passVal) {
            showToast('Введите логин и пароль', 'error');
            return;
          }
          var found = state.users.find(function (u) {
            return u.login.toLowerCase() === loginVal.toLowerCase() && String(u.password) === passVal;
          });
          if (!found) {
            showToast('Неверный логин или пароль', 'error');
            return;
          }
          currentUserId = found.id;
          safeSetItem(SESSION_KEY, found.id);
          document.getElementById('loginInput').value = '';
          document.getElementById('passwordInput').value = '';
          renderAll();
          showToast('Вы вошли в аккаунт: ' + found.login, 'success');
        });

        document.getElementById('btnSubmitRegister').addEventListener('click', async function () {
          var firstName = document.getElementById('regFirstName').value.trim();
          var lastName = document.getElementById('regLastName').value.trim();
          var login = document.getElementById('regLogin').value.trim();
          var password = document.getElementById('regPassword').value.trim();
          var gmail = document.getElementById('regGmail').value.trim();

          if (!firstName || !login || !password) {
            showToast('Заполните имя, логин и пароль', 'error');
            return;
          }
          if (state.users.some(function (u) { return u.login.toLowerCase() === login.toLowerCase(); })) {
            showToast('Такой логин уже занят', 'error');
            return;
          }
          var newUser = {
            id: 'u_' + Date.now(),
            login: login,
            password: password,
            firstName: firstName,
            lastName: lastName,
            role: 'member',
            balance: 0,
            cardNumber: generateCardNumber(),
            premium: false,
            gmail: gmail,
            notifyGmail: Boolean(gmail),
            activeDiscount: null,
            cart: [],
            history: [{ id: 'op_' + Date.now(), text: 'Открытие счёта Bubble Bank', amount: 0, date: nowFormatted() }]
          };
          state.users.push(newUser);
          addNotification('admin', 'Новый участник', 'Зарегистрировался: ' + firstName + ' (@' + login + ')');
          currentUserId = newUser.id;
          safeSetItem(SESSION_KEY, newUser.id);
          await saveState();
          renderAll();
          showToast('Аккаунт создан! Добро пожаловать в Bubble Bank', 'success');
        });

        document.getElementById('btnLogout').addEventListener('click', function () {
          currentUserId = null;
          safeRemoveItem(SESSION_KEY);
          renderAll();
          showToast('Вы вышли из системы', 'success');
        });

        document.querySelectorAll('.user-nav-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            activeUserTab = btn.getAttribute('data-user-tab');
            renderAll();
          });
        });

        document.querySelectorAll('.admin-nav-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            activeAdminTab = btn.getAttribute('data-admin-tab');
            renderAll();
          });
        });

        // Перевод BC
        document.getElementById('btnSendTransfer').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var recId = document.getElementById('transferRecipientSelect').value;
          var amount = Math.floor(Number(document.getElementById('transferAmountInput').value));
          var comment = document.getElementById('transferCommentInput').value.trim() || 'Перевод команде';
          var recipient = state.users.find(function (u) { return u.id === recId; });

          if (!recipient || !amount || amount <= 0) {
            showToast('Укажите корректную сумму перевода', 'error');
            return;
          }
          if (user.balance < amount) {
            showToast('Недостаточно Bubble Coins на счёте', 'error');
            return;
          }
          user.balance -= amount;
          recipient.balance += amount;
          var dt = nowFormatted();
          user.history.push({ id: 'op_' + Date.now() + '_1', text: 'Перевод для ' + recipient.login + ': ' + comment, amount: -amount, date: dt });
          recipient.history.push({ id: 'op_' + Date.now() + '_2', text: 'Перевод от ' + user.login + ': ' + comment, amount: amount, date: dt });
          addNotification(recipient.id, 'Получен перевод +' + amount + ' BC', 'От ' + user.login + ': ' + comment);

          if (recipient.gmail && recipient.notifyGmail !== false) {
            triggerAppsScript({
              action: 'email',
              to: recipient.gmail,
              subject: 'Перевод +' + amount + ' BC в Bubble Bank',
              body: 'Вам перевели ' + amount + ' BC от ' + user.login + '.\nКомментарий: ' + comment
            });
          }

          document.getElementById('transferAmountInput').value = '';
          document.getElementById('transferCommentInput').value = '';
          await saveState();
          renderAll();
          showToast('Перевод ' + amount + ' BC отправлен!', 'success');
        });

        document.getElementById('btnCleanUserHistory').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          user.history = (user.history || []).filter(function (h) { return !isGarbageHistoryEntry(h); }).map(function (h, i) { return sanitizeHistoryEntry(h, i); });
          await saveState();
          renderAll();
          showToast('История операций очищена от некорректных записей', 'success');
        });

        // Покупка Бабл Премиум участником
        document.getElementById('userPremiumActionArea').addEventListener('click', async function (e) {
          var btn = e.target.closest('#btnUserBuyPremium');
          if (!btn) return;
          var user = getCurrentUser();
          if (!user || user.premium) return;
          var price = Number(state.settings.premiumPrice) || 500;
          if (user.balance < price) {
            showToast('Недостаточно BC для подключения Бабл Премиум (' + price + ' BC)', 'error');
            return;
          }
          user.balance -= price;
          user.premium = true;
          user.history.push({ id: 'op_' + Date.now(), text: 'Подключение подписки Бабл Премиум', amount: -price, date: nowFormatted() });
          addNotification('admin', 'Подключён Бабл Премиум', user.login + ' оформил Бабл Премиум за ' + price + ' BC');
          await saveState();
          renderAll();
          showToast('Поздравляем! Бабл Премиум активирован!', 'success');
        });

        // Добавление товара в корзину
        document.getElementById('userShopGrid').addEventListener('click', async function (e) {
          var btn = e.target.closest('[data-add-to-cart]');
          if (!btn) return;
          var user = getCurrentUser();
          if (!user) return;
          var prodId = btn.getAttribute('data-add-to-cart');
          var prod = (state.products || []).find(function (p) { return p.id === prodId; });
          if (!prod) return;
          if (!Array.isArray(user.cart)) user.cart = [];
          var existing = user.cart.find(function (c) { return c.productId === prodId; });
          if (existing) {
            existing.qty += 1;
          } else {
            user.cart.push({ productId: prodId, qty: 1 });
          }
          await saveState();
          renderAll();
          showToast('Добавлено в корзину: ' + prod.title, 'success');
        });

        // Управление количеством в корзине (+ / - / удалить)
        document.getElementById('userCartItemsContainer').addEventListener('click', async function (e) {
          var user = getCurrentUser();
          if (!user || !Array.isArray(user.cart)) return;
          var incBtn = e.target.closest('[data-cart-inc]');
          if (incBtn) {
            var id1 = incBtn.getAttribute('data-cart-inc');
            var it1 = user.cart.find(function (c) { return c.productId === id1; });
            if (it1) it1.qty += 1;
            await saveState();
            renderAll();
            return;
          }
          var decBtn = e.target.closest('[data-cart-dec]');
          if (decBtn) {
            var id2 = decBtn.getAttribute('data-cart-dec');
            var it2 = user.cart.find(function (c) { return c.productId === id2; });
            if (it2) {
              if (it2.qty > 1) it2.qty -= 1;
              else user.cart = user.cart.filter(function (c) { return c.productId !== id2; });
            }
            await saveState();
            renderAll();
            return;
          }
          var remBtn = e.target.closest('[data-cart-rem]');
          if (remBtn) {
            var id3 = remBtn.getAttribute('data-cart-rem');
            user.cart = user.cart.filter(function (c) { return c.productId !== id3; });
            await saveState();
            renderAll();
          }
        });

        document.getElementById('btnClearCart').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          user.cart = [];
          await saveState();
          renderAll();
          showToast('Корзина очищена', 'success');
        });

        // Оформление заказа из корзины
        document.getElementById('btnCheckoutCart').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var totals = calculateUserCartTotals(user);
          if (!totals.items.length) {
            showToast('Корзина пуста', 'error');
            return;
          }
          if (user.balance < totals.grandTotal) {
            showToast('Недостаточно Bubble Coins для оплаты корзины (' + totals.grandTotal + ' BC)', 'error');
            return;
          }
          var address = document.getElementById('cartDeliveryAddressInput').value.trim();
          var itemsSummary = totals.items.map(function (ci) {
            return ci.product.title + ' ×' + ci.qty;
          }).join(', ');
          var orderTitle = 'Корзина: ' + itemsSummary +
            ' | Доставка: ' + totals.deliveryFee + ' BC' +
            (address ? ' | Адрес: ' + address : '') +
            ' (Итого: ' + totals.grandTotal + ' BC)';

          user.balance -= totals.grandTotal;
          user.cart = [];
          if (user.activeDiscount) user.activeDiscount = null;
          user.history.push({ id: 'op_' + Date.now(), text: 'Оплата корзины (' + totals.totalQty + ' шт.)', amount: -totals.grandTotal, date: nowFormatted() });
          state.orders.push({
            id: 'ord_' + Date.now(),
            userId: user.id,
            userName: user.login,
            title: orderTitle,
            status: 'На рассмотрении',
            date: nowFormatted()
          });

          addNotification('admin', 'Новый заказ из корзины', user.login + ': ' + orderTitle);
          var admMail = getAdminEffectiveGmail();
          if (admMail) {
            triggerAppsScript({
              action: 'email',
              to: admMail,
              subject: 'Новый заказ из корзины — Bubble Bank',
              body: 'Участник ' + user.login + ' оформил заказ:\n' + orderTitle
            });
          }
          document.getElementById('cartDeliveryAddressInput').value = '';
          await saveState();
          renderAll();
          showToast('Заказ из корзины успешно оформлен и оплачен!', 'success');
        });

        // Промокод
        document.getElementById('btnApplyPromo').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var code = document.getElementById('userPromoInput').value.trim().toUpperCase();
          if (!code) return;
          var promo = (state.promos || []).find(function (p) { return p.code.toUpperCase() === code; });
          if (!promo) {
            showToast('Промокод не найден', 'error');
            return;
          }
          if (Array.isArray(promo.usedBy) && promo.usedBy.indexOf(user.id) !== -1) {
            showToast('Вы уже использовали этот промокод', 'error');
            return;
          }
          if (!Array.isArray(promo.usedBy)) promo.usedBy = [];
          promo.usedBy.push(user.id);

          if (promo.type === 'bonus') {
            var val = Number(promo.value) || 0;
            user.balance += val;
            user.history.push({ id: 'op_' + Date.now(), text: 'Промокод ' + code, amount: val, date: nowFormatted() });
            showToast('Промокод активирован! Начислено +' + val + ' BC', 'success');
          } else if (promo.type === 'discount') {
            user.activeDiscount = {
              code: code,
              percent: Number(promo.value) || 10,
              targetProductId: promo.targetProductId || 'all'
            };
            showToast('Скидка ' + user.activeDiscount.percent + '% применена к корзине!', 'success');
          } else if (promo.type === 'premium') {
            user.premium = true;
            user.history.push({ id: 'op_' + Date.now(), text: 'Бесплатный Бабл Премиум по промокоду ' + code, amount: 0, date: nowFormatted() });
            showToast('Бабл Премиум успешно активирован!', 'success');
          }

          document.getElementById('userPromoInput').value = '';
          await saveState();
          renderAll();
        });

        // Обмен валют
        document.getElementById('exchangeDirectionSelect').addEventListener('change', updateExchangeCalculator);
        document.getElementById('exchangeAmountInput').addEventListener('input', updateExchangeCalculator);
        document.getElementById('btnSubmitExchange').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var dir = document.getElementById('exchangeDirectionSelect').value;
          var amt = parseFloat(document.getElementById('exchangeAmountInput').value);
          if (!amt || amt <= 0) {
            showToast('Укажите сумму для обмена', 'error');
            return;
          }
          var eurToBc = Number(state.settings.eurToBc) || 50;
          var bcToEur = Number(state.settings.bcToEur) || 50;
          var title = '';
          if (dir === 'bc_to_eur') {
            var bcInt = Math.floor(amt);
            if (user.balance < bcInt) {
              showToast('Недостаточно BC для обмена', 'error');
              return;
            }
            user.balance -= bcInt;
            var eurVal = (bcInt / bcToEur).toFixed(2);
            title = 'Обмен ' + bcInt + ' BC → ' + eurVal + ' EUR';
            user.history.push({ id: 'op_' + Date.now(), text: title, amount: -bcInt, date: nowFormatted() });
          } else {
            var bcGot = Math.round(amt * eurToBc);
            title = 'Заявка на пополнение: ' + amt + ' EUR → ' + bcGot + ' BC';
          }

          state.orders.push({
            id: 'ord_' + Date.now(),
            userId: user.id,
            userName: user.login,
            title: title,
            status: 'На рассмотрении',
            date: nowFormatted()
          });
          addNotification('admin', 'Новая заявка на обмен', user.login + ': ' + title);
          var admMail = getAdminEffectiveGmail();
          if (admMail) {
            triggerAppsScript({
              action: 'email',
              to: admMail,
              subject: 'Заявка на обмен валют — Bubble Bank',
              body: 'Участник ' + user.login + ' оформил заявку:\n' + title
            });
          }
          document.getElementById('exchangeAmountInput').value = '';
          await saveState();
          renderAll();
          showToast('Заявка на обмен отправлена!', 'success');
        });

        // Почта участника
        document.getElementById('btnUserSendMail').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var toId = document.getElementById('userMailRecipientSelect').value;
          var subject = document.getElementById('userMailSubject').value.trim() || 'Сообщение из Bubble Bank';
          var body = document.getElementById('userMailBody').value.trim();
          if (!body) {
            showToast('Введите текст сообщения', 'error');
            return;
          }
          var senderName = ((user.firstName || '') + ' ' + (user.lastName || '')).trim() || user.login;
          state.messages.push({
            id: 'msg_' + Date.now(),
            fromId: user.id,
            fromName: senderName,
            toId: toId,
            subject: subject,
            body: body,
            date: nowFormatted()
          });

          var recipients = toId === 'all'
            ? state.users.filter(function (u) { return u.id !== user.id; })
            : state.users.filter(function (u) { return u.id === toId; });

          recipients.forEach(function (r) {
            addNotification(r.role === 'admin' ? 'admin' : r.id, 'Новое письмо от ' + senderName, subject + ': ' + body);
            var targetEmail = r.role === 'admin' ? getAdminEffectiveGmail() : r.gmail;
            if (targetEmail && r.notifyGmail !== false) {
              triggerAppsScript({
                action: 'email',
                to: targetEmail,
                subject: '[Bubble Bank] ' + subject,
                body: 'Отправитель: ' + senderName + '\n\n' + body
              });
            }
          });

          document.getElementById('userMailSubject').value = '';
          document.getElementById('userMailBody').value = '';
          await saveState();
          renderAll();
          showToast('Сообщение отправлено на сайт и Gmail!', 'success');
        });

        // Поддержка
        document.getElementById('btnSendSupport').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var subject = document.getElementById('supportSubjectInput').value.trim() || 'Обращение в поддержку';
          var body = document.getElementById('supportBodyInput').value.trim();
          if (!body) {
            showToast('Опишите вашу проблему', 'error');
            return;
          }
          state.tickets.push({
            id: 'tk_' + Date.now(),
            userId: user.id,
            userName: user.login,
            subject: subject,
            body: body,
            status: 'Открыто',
            date: nowFormatted()
          });
          addNotification('admin', 'Обращение в Поддержку от ' + user.login, subject + ': ' + body);
          var admMail = getAdminEffectiveGmail();
          if (admMail) {
            triggerAppsScript({
              action: 'email',
              to: admMail,
              subject: '[Поддержка Bubble Bank] ' + subject,
              body: 'От участника: ' + user.login + '\n\n' + body
            });
          }
          document.getElementById('supportSubjectInput').value = '';
          document.getElementById('supportBodyInput').value = '';
          await saveState();
          renderAll();
          showToast('Обращение отправлено администратору!', 'success');
        });

        // Профиль участника
        document.getElementById('btnSaveUserBio').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var fn = document.getElementById('profFirstName').value.trim();
          var ln = document.getElementById('profLastName').value.trim();
          var np = document.getElementById('profNewPassword').value.trim();
          if (fn) user.firstName = fn;
          user.lastName = ln;
          if (np) user.password = np;
          document.getElementById('profNewPassword').value = '';
          await saveState();
          renderAll();
          showToast('Личные данные сохранены', 'success');
        });

        document.getElementById('btnSaveUserGmail').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          var gm = document.getElementById('profGmailInput').value.trim();
          user.gmail = gm;
          user.notifyGmail = Boolean(gm) && document.getElementById('profNotifyGmailCheck').checked;
          await saveState();
          renderAll();
          showToast('Настройки Gmail сохранены', 'success');
        });

        document.getElementById('btnUnlinkUserGmail').addEventListener('click', async function () {
          var user = getCurrentUser();
          if (!user) return;
          user.gmail = '';
          user.notifyGmail = false;
          document.getElementById('profGmailInput').value = '';
          document.getElementById('profNotifyGmailCheck').checked = false;
          await saveState();
          renderAll();
          showToast('Gmail успешно отвязан от аккаунта', 'success');
        });

        document.getElementById('btnUserSelfDelete').addEventListener('click', function () {
          var user = getCurrentUser();
          if (!user) return;
          openTwoStepDelete(user.id, user.login);
        });

        // --- АДМИН: Gmail главного администратора ---
        document.getElementById('btnAdmQuickSaveGmail').addEventListener('click', async function () {
          var gm = document.getElementById('admQuickGmailInput').value.trim();
          state.settings.adminGmail = gm;
          var admUser = getAdminUser();
          if (admUser) admUser.gmail = gm;
          await saveState();
          renderAll();
          showToast(gm ? 'Gmail главного администратора сохранён!' : 'Gmail очищен', 'success');
        });
        document.getElementById('btnAdmQuickUnlinkGmail').addEventListener('click', async function () {
          state.settings.adminGmail = '';
          var admUser = getAdminUser();
          if (admUser) admUser.gmail = '';
          document.getElementById('admQuickGmailInput').value = '';
          await saveState();
          renderAll();
          showToast('Gmail главного администратора отвязан', 'success');
        });

        // Начисление / списание баланса
        async function handleAdminBalanceChange(sign) {
          var uid = document.getElementById('admBalanceUserSelect').value;
          var amt = Math.floor(Math.abs(Number(document.getElementById('admBalanceAmount').value)));
          var reason = document.getElementById('admBalanceReason').value.trim() || (sign > 0 ? 'Начисление от администратора' : 'Списание администратором');
          var u = state.users.find(function (x) { return x.id === uid; });
          if (!u || !amt || amt <= 0) {
            showToast('Укажите участника и сумму', 'error');
            return;
          }
          var delta = sign * amt;
          u.balance = Math.max(0, (u.balance || 0) + delta);
          u.history.push({ id: 'op_' + Date.now(), text: reason, amount: delta, date: nowFormatted() });
          addNotification(u.id, (delta > 0 ? 'Начислено +' : 'Списано ') + delta + ' BC', reason);
          if (u.gmail && u.notifyGmail !== false) {
            triggerAppsScript({
              action: 'email',
              to: u.gmail,
              subject: 'Изменение баланса (' + (delta > 0 ? '+' : '') + delta + ' BC) — Bubble Bank',
              body: 'Операция: ' + reason + '\nНовый баланс: ' + u.balance + ' BC'
            });
          }
          document.getElementById('admBalanceAmount').value = '';
          document.getElementById('admBalanceReason').value = '';
          await saveState();
          renderAll();
          showToast('Баланс участника обновлён!', 'success');
        }

        document.getElementById('btnAdmAddCoins').addEventListener('click', function () { handleAdminBalanceChange(1); });
        document.getElementById('btnAdmSubCoins').addEventListener('click', function () { handleAdminBalanceChange(-1); });

        // Создание участника
        document.getElementById('btnAdmCreateMember').addEventListener('click', async function () {
          var fn = document.getElementById('admNewFirstName').value.trim();
          var ln = document.getElementById('admNewLastName').value.trim();
          var login = document.getElementById('admNewLogin').value.trim();
          var pass = document.getElementById('admNewPassword').value.trim();
          var gm = document.getElementById('admNewGmail').value.trim();
          var bal = Math.max(0, Math.floor(Number(document.getElementById('admNewBalance').value) || 0));

          if (!login || !pass) {
            showToast('Введите логин и пароль', 'error');
            return;
          }
          if (state.users.some(function (u) { return u.login.toLowerCase() === login.toLowerCase(); })) {
            showToast('Такой логин уже существует', 'error');
            return;
          }
          state.users.push({
            id: 'u_' + Date.now(),
            login: login,
            password: pass,
            firstName: fn || login,
            lastName: ln,
            role: 'member',
            balance: bal,
            cardNumber: generateCardNumber(),
            premium: false,
            gmail: gm,
            notifyGmail: Boolean(gm),
            activeDiscount: null,
            cart: [],
            history: bal > 0 ? [{ id: 'op_' + Date.now(), text: 'Стартовый баланс', amount: bal, date: nowFormatted() }] : []
          });
          ['admNewFirstName', 'admNewLastName', 'admNewLogin', 'admNewPassword', 'admNewGmail', 'admNewBalance'].forEach(function (id) {
            document.getElementById(id).value = '';
          });
          await saveState();
          renderAll();
          showToast('Новый участник создан!', 'success');
        });

        document.getElementById('btnAdmPurgeBadOps').addEventListener('click', async function () {
          state.users.forEach(function (u) {
            u.history = (u.history || []).filter(function (h) { return !isGarbageHistoryEntry(h); }).map(function (h, i) { return sanitizeHistoryEntry(h, i); });
          });
          await saveState();
          renderAll();
          showToast('Некорректные операции у всех участников очищены', 'success');
        });

        // Редактирование карточек участников
        document.getElementById('adminUsersContainer').addEventListener('click', async function (e) {
          var saveBtn = e.target.closest('[data-adm-save-user]');
          if (saveBtn) {
            var uid = saveBtn.getAttribute('data-adm-save-user');
            var card = saveBtn.closest('[data-user-card]');
            var u = state.users.find(function (x) { return x.id === uid; });
            if (u && card) {
              u.firstName = card.querySelector('[data-edit-field="firstName"]').value.trim() || u.firstName;
              u.lastName = card.querySelector('[data-edit-field="lastName"]').value.trim();
              u.login = card.querySelector('[data-edit-field="login"]').value.trim() || u.login;
              u.password = card.querySelector('[data-edit-field="password"]').value.trim() || u.password;
              u.cardNumber = card.querySelector('[data-edit-field="cardNumber"]').value.trim() || u.cardNumber;
              u.balance = Math.max(0, Math.floor(Number(card.querySelector('[data-edit-field="balance"]').value) || 0));
              u.gmail = card.querySelector('[data-edit-field="gmail"]').value.trim();
              u.notifyGmail = Boolean(u.gmail);
              await saveState();
              renderAll();
              showToast('Данные участника ' + u.login + ' обновлены!', 'success');
            }
            return;
          }

          var premBtn = e.target.closest('[data-adm-toggle-premium]');
          if (premBtn) {
            var uid2 = premBtn.getAttribute('data-adm-toggle-premium');
            var u2 = state.users.find(function (x) { return x.id === uid2; });
            if (u2) {
              u2.premium = !u2.premium;
              addNotification(u2.id, u2.premium ? 'Подключён Бабл Премиум!' : 'Бабл Премиум отключён', 'Статус изменён администратором');
              await saveState();
              renderAll();
              showToast(u2.premium ? 'Бабл Премиум подключён бесплатно!' : 'Бабл Премиум отключён', 'success');
            }
            return;
          }

          var unlinkBtn = e.target.closest('[data-adm-unlink-gmail]');
          if (unlinkBtn) {
            var uid3 = unlinkBtn.getAttribute('data-adm-unlink-gmail');
            var u3 = state.users.find(function (x) { return x.id === uid3; });
            if (u3) {
              u3.gmail = '';
              u3.notifyGmail = false;
              await saveState();
              renderAll();
              showToast('Gmail отвязан от аккаунта ' + u3.login, 'success');
            }
            return;
          }

          var delOpBtn = e.target.closest('[data-adm-del-op]');
          if (delOpBtn) {
            var parts = delOpBtn.getAttribute('data-adm-del-op').split('|');
            var u4 = state.users.find(function (x) { return x.id === parts[0]; });
            if (u4) {
              u4.history = (u4.history || []).filter(function (h) { return String(h.id) !== parts[1]; });
              await saveState();
              renderAll();
              showToast('Операция удалена', 'success');
            }
            return;
          }

          var delUserBtn = e.target.closest('[data-adm-delete-user]');
          if (delUserBtn) {
            var uid5 = delUserBtn.getAttribute('data-adm-delete-user');
            var u5 = state.users.find(function (x) { return x.id === uid5; });
            if (u5) openTwoStepDelete(u5.id, u5.login);
          }
        });

        // Статусы заказов и удаление заказов
        document.getElementById('adminOrdersList').addEventListener('change', async function (e) {
          var sel = e.target.closest('[data-adm-order-status]');
          if (!sel) return;
          var oid = sel.getAttribute('data-adm-order-status');
          var ord = (state.orders || []).find(function (o) { return o.id === oid; });
          if (ord) {
            ord.status = sel.value;
            addNotification(ord.userId, 'Статус заказа обновлён', ord.title + ' → ' + ord.status);
            var buyer = state.users.find(function (u) { return u.id === ord.userId; });
            if (buyer && buyer.gmail && buyer.notifyGmail !== false) {
              triggerAppsScript({
                action: 'email',
                to: buyer.gmail,
                subject: 'Статус заказа изменён: ' + ord.status,
                body: 'Ваш заказ: ' + ord.title + '\nНовый статус: ' + ord.status
              });
            }
            await saveState();
            renderAll();
            showToast('Статус заказа обновлён: ' + ord.status, 'success');
          }
        });
        document.getElementById('adminOrdersList').addEventListener('click', async function (e) {
          var delBtn = e.target.closest('[data-adm-del-order]');
          if (!delBtn) return;
          var oid = delBtn.getAttribute('data-adm-del-order');
          state.orders = (state.orders || []).filter(function (o) { return o.id !== oid; });
          await saveState();
          renderAll();
          showToast('Заявка удалена', 'success');
        });

        // Настройки доставки и цены Бабл Премиум
        document.getElementById('btnAdmSaveDeliveryAndPrem').addEventListener('click', async function () {
          var dCost = Math.max(0, Math.floor(Number(document.getElementById('admDeliveryCostInput').value) || 0));
          var pPrice = Math.max(1, Math.floor(Number(document.getElementById('admPremiumPriceInput').value) || 500));
          var freePrem = document.getElementById('admFreeDeliveryPremCheck').checked;
          state.settings.deliveryCost = dCost;
          state.settings.premiumPrice = pPrice;
          state.settings.freeDeliveryForPremium = freePrem;
          await saveState();
          renderAll();
          showToast('Настройки доставки и цена Бабл Премиум сохранены!', 'success');
        });

        // Преимущества Бабл Премиум (что даёт)
        document.getElementById('btnAdmAddPerk').addEventListener('click', async function () {
          var txt = document.getElementById('admNewPerkInput').value.trim();
          if (!txt) return;
          if (!Array.isArray(state.settings.premiumPerks)) state.settings.premiumPerks = [];
          state.settings.premiumPerks.push(txt);
          document.getElementById('admNewPerkInput').value = '';
          await saveState();
          renderAll();
          showToast('Преимущество Бабл Премиум добавлено!', 'success');
        });

        // Загрузка фото товара
        document.getElementById('admProdPhotoFile').addEventListener('change', function (e) {
          var file = e.target.files && e.target.files[0];
          if (!file) return;
          var reader = new FileReader();
          reader.onload = function (ev) {
            var img = new Image();
            img.onload = function () {
              var canvas = document.createElement('canvas');
              var maxW = 480;
              var scale = img.width > maxW ? maxW / img.width : 1;
              canvas.width = Math.round(img.width * scale);
              canvas.height = Math.round(img.height * scale);
              var ctx = canvas.getContext('2d');
              ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
              uploadedPhotoDataUrl = canvas.toDataURL('image/jpeg', 0.8);
              var prev = document.getElementById('admProdPhotoPreview');
              prev.src = uploadedPhotoDataUrl;
              prev.classList.remove('hidden');
            };
            img.src = ev.target.result;
          };
          reader.readAsDataURL(file);
        });

        document.getElementById('btnAdmAddProduct').addEventListener('click', async function () {
          var title = document.getElementById('admProdTitle').value.trim();
          var price = Math.max(1, Math.floor(Number(document.getElementById('admProdPrice').value) || 0));
          var desc = document.getElementById('admProdDesc').value.trim();
          var urlPhoto = document.getElementById('admProdPhotoUrl').value.trim();
          var finalPhoto = uploadedPhotoDataUrl || urlPhoto;

          if (!title || !price) {
            showToast('Укажите название и цену товара', 'error');
            return;
          }
          state.products.push({
            id: 'prod_' + Date.now(),
            title: title,
            price: price,
            description: desc,
            photo: finalPhoto
          });
          document.getElementById('admProdTitle').value = '';
          document.getElementById('admProdPrice').value = '';
          document.getElementById('admProdDesc').value = '';
          document.getElementById('admProdPhotoUrl').value = '';
          document.getElementById('admProdPhotoFile').value = '';
          uploadedPhotoDataUrl = '';
          document.getElementById('admProdPhotoPreview').classList.add('hidden');
          await saveState();
          renderAll();
          showToast('Товар добавлен в магазин!', 'success');
        });

        document.getElementById('btnAdmSaveRates').addEventListener('click', async function () {
          var r1 = parseFloat(document.getElementById('admRateEurToBc').value);
          var r2 = parseFloat(document.getElementById('admRateBcToEur').value);
          if (r1 > 0) state.settings.eurToBc = r1;
          if (r2 > 0) state.settings.bcToEur = r2;
          await saveState();
          renderAll();
          showToast('Двусторонний курс обмена сохранён!', 'success');
        });

        document.getElementById('admPromoType').addEventListener('change', function (e) {
          document.getElementById('admPromoValueRow').classList.toggle('hidden', e.target.value === 'premium');
        });
        document.getElementById('btnAdmAddPromo').addEventListener('click', async function () {
          var code = document.getElementById('admPromoCode').value.trim().toUpperCase();
          var type = document.getElementById('admPromoType').value;
          var val = Math.max(1, Math.floor(Number(document.getElementById('admPromoValue').value) || 50));
          var target = document.getElementById('admPromoTargetProduct').value;
          if (!code) {
            showToast('Введите код промокода', 'error');
            return;
          }
          state.promos.push({
            id: 'pr_' + Date.now(),
            code: code,
            type: type,
            value: type === 'premium' ? 1 : val,
            targetProductId: target,
            usedBy: []
          });
          document.getElementById('admPromoCode').value = '';
          document.getElementById('admPromoValue').value = '';
          await saveState();
          renderAll();
          showToast('Промокод ' + code + ' создан!', 'success');
        });

        document.getElementById('btnAdmAddTariff').addEventListener('click', async function () {
          var title = document.getElementById('admTariffTitle').value.trim();
          var reward = document.getElementById('admTariffReward').value.trim();
          if (!title || !reward) return;
          state.tariffs.push({ id: 'tar_' + Date.now(), title: title, reward: reward });
          document.getElementById('admTariffTitle').value = '';
          document.getElementById('admTariffReward').value = '';
          await saveState();
          renderAll();
          showToast('Тариф добавлен', 'success');
        });

        document.getElementById('adminTab-shop').addEventListener('click', async function (e) {
          var delPerk = e.target.closest('[data-adm-del-perk]');
          if (delPerk) {
            var idx = Number(delPerk.getAttribute('data-adm-del-perk'));
            state.settings.premiumPerks.splice(idx, 1);
            await saveState();
            renderAll();
            return;
          }
          var delProd = e.target.closest('[data-adm-del-prod]');
          if (delProd) {
            state.products = state.products.filter(function (p) { return p.id !== delProd.getAttribute('data-adm-del-prod'); });
            await saveState();
            renderAll();
            return;
          }
          var delPromo = e.target.closest('[data-adm-del-promo]');
          if (delPromo) {
            state.promos = state.promos.filter(function (p) { return p.id !== delPromo.getAttribute('data-adm-del-promo'); });
            await saveState();
            renderAll();
            return;
          }
          var delTar = e.target.closest('[data-adm-del-tariff]');
          if (delTar) {
            state.tariffs = state.tariffs.filter(function (t) { return t.id !== delTar.getAttribute('data-adm-del-tariff'); });
            await saveState();
            renderAll();
          }
        });

        // Съёмки и сценарии
        document.getElementById('btnAdmAddShoot').addEventListener('click', async function () {
          var title = document.getElementById('admShootTitle').value.trim();
          var date = document.getElementById('admShootDate').value;
          var location = document.getElementById('admShootLocation').value.trim();
          var meetLink = document.getElementById('admShootMeetLink').value.trim();
          var docLink = document.getElementById('admShootDocLink').value.trim();
          var notes = document.getElementById('admShootNotes').value.trim();
          if (!title) {
            showToast('Укажите название съёмки', 'error');
            return;
          }
          state.shoots.unshift({
            id: 'sh_' + Date.now(),
            title: title,
            date: date,
            location: location,
            meetLink: meetLink,
            docLink: docLink,
            notes: notes
          });
          var members = state.users.filter(function (u) { return u.role !== 'admin'; });
          var guestEmails = [];
          members.forEach(function (m) {
            addNotification(m.id, 'Новая съёмка: ' + title, (date || '').replace('T', ' ') + ' • ' + location);
            if (m.gmail && m.notifyGmail !== false) {
              guestEmails.push(m.gmail);
              triggerAppsScript({
                action: 'email',
                to: m.gmail,
                subject: 'Новая съёмка: ' + title,
                body: 'Дата: ' + (date || '').replace('T', ' ') + '\nМесто: ' + location + '\nMeet: ' + meetLink + '\nДокумент: ' + docLink + '\n' + notes
              });
            }
          });
          if (date) {
            triggerAppsScript({
              action: 'calendar',
              title: title,
              startTime: date,
              location: location || meetLink,
              notes: notes + (docLink ? '\nСценарий: ' + docLink : ''),
              guests: guestEmails.join(',')
            });
          }
          ['admShootTitle', 'admShootDate', 'admShootLocation', 'admShootMeetLink', 'admShootDocLink', 'admShootNotes'].forEach(function (id) {
            document.getElementById(id).value = '';
          });
          await saveState();
          renderAll();
          showToast('Съёмка создана и отправлена команде!', 'success');
        });

        document.getElementById('btnAdmAddScript').addEventListener('click', async function () {
          var title = document.getElementById('admScriptTitle').value.trim();
          var reward = Math.max(0, Math.floor(Number(document.getElementById('admScriptReward').value) || 0));
          var docLink = document.getElementById('admScriptDocLink').value.trim();
          var body = document.getElementById('admScriptBody').value.trim();
          if (!title) {
            showToast('Введите название сценария', 'error');
            return;
          }
          state.scripts.unshift({
            id: 'sc_' + Date.now(),
            title: title,
            reward: reward,
            docLink: docLink,
            body: body
          });
          state.users.filter(function (u) { return u.role !== 'admin'; }).forEach(function (m) {
            addNotification(m.id, 'Новый сценарий: ' + title, 'Награда: +' + reward + ' BC');
          });
          ['admScriptTitle', 'admScriptReward', 'admScriptDocLink', 'admScriptBody'].forEach(function (id) {
            document.getElementById(id).value = '';
          });
          await saveState();
          renderAll();
          showToast('Сценарий опубликован!', 'success');
        });

        document.getElementById('adminTab-shoots').addEventListener('click', async function (e) {
          var delSh = e.target.closest('[data-adm-del-shoot]');
          if (delSh) {
            state.shoots = state.shoots.filter(function (s) { return s.id !== delSh.getAttribute('data-adm-del-shoot'); });
            await saveState();
            renderAll();
            return;
          }
          var delSc = e.target.closest('[data-adm-del-script]');
          if (delSc) {
            state.scripts = state.scripts.filter(function (s) { return s.id !== delSc.getAttribute('data-adm-del-script'); });
            await saveState();
            renderAll();
          }
        });

        // Почта админа
        document.getElementById('btnAdmSendMail').addEventListener('click', async function () {
          var toId = document.getElementById('admMailRecipientSelect').value;
          var subject = document.getElementById('admMailSubject').value.trim() || 'Сообщение от Администратора';
          var body = document.getElementById('admMailBody').value.trim();
          if (!body) {
            showToast('Введите текст сообщения', 'error');
            return;
          }
          state.messages.push({
            id: 'msg_' + Date.now(),
            fromId: 'u_admin',
            fromName: 'Администратор',
            toId: toId,
            subject: subject,
            body: body,
            date: nowFormatted()
          });
          var targets = toId === 'all'
            ? state.users.filter(function (u) { return u.role !== 'admin'; })
            : state.users.filter(function (u) { return u.id === toId; });

          targets.forEach(function (u) {
            addNotification(u.id, 'Письмо от Администратора', subject + ': ' + body);
            if (u.gmail && u.notifyGmail !== false) {
              triggerAppsScript({
                action: 'email',
                to: u.gmail,
                subject: '[Bubble Bank] ' + subject,
                body: body
              });
            }
          });
          document.getElementById('admMailSubject').value = '';
          document.getElementById('admMailBody').value = '';
          await saveState();
          renderAll();
          showToast('Письмо отправлено на сайт и Gmail!', 'success');
        });

        // Тикеты поддержки
        document.getElementById('adminSupportTicketsList').addEventListener('click', async function (e) {
          var doneBtn = e.target.closest('[data-adm-ticket-done]');
          if (doneBtn) {
            var tid = doneBtn.getAttribute('data-adm-ticket-done');
            var tk = (state.tickets || []).find(function (x) { return x.id === tid; });
            if (tk) {
              tk.status = 'Решено';
              addNotification(tk.userId, 'Обращение в поддержку решено', tk.subject);
              await saveState();
              renderAll();
              showToast('Обращение отмечено решённым', 'success');
            }
            return;
          }
          var delBtn = e.target.closest('[data-adm-ticket-del]');
          if (delBtn) {
            var tid2 = delBtn.getAttribute('data-adm-ticket-del');
            state.tickets = (state.tickets || []).filter(function (x) { return x.id !== tid2; });
            await saveState();
            renderAll();
          }
        });

        // Настройки Google и проверочное письмо
        document.getElementById('btnSaveGoogleSettings').addEventListener('click', async function () {
          var gm = document.getElementById('admSettingsGmail').value.trim();
          state.settings.adminGmail = gm;
          var admUser = getAdminUser();
          if (admUser) admUser.gmail = gm;
          state.settings.appsScriptUrl = document.getElementById('admSettingsScriptUrl').value.trim();
          await saveState();
          renderAll();
          showToast('Настройки Google и Apps Script сохранены!', 'success');
        });

        document.getElementById('btnTestGoogleEmail').addEventListener('click', async function () {
          var gmail = document.getElementById('admSettingsGmail').value.trim();
          var url = document.getElementById('admSettingsScriptUrl').value.trim();
          if (!gmail || !url) {
            showToast('Укажите Gmail администратора и URL скрипта /exec', 'error');
            return;
          }
          state.settings.adminGmail = gmail;
          var admUser = getAdminUser();
          if (admUser) admUser.gmail = gmail;
          state.settings.appsScriptUrl = url;
          await saveState();
          renderAll();
          triggerAppsScript({
            action: 'email',
            to: gmail,
            subject: 'Проверочное письмо Bubble Bank',
            body: 'Поздравляем! Связка Google Apps Script и Bubble Bank работает отлично.'
          });
          showToast('Проверочное письмо отправлено на ' + gmail, 'success');
        });

        // Копирование кода HTML
        document.getElementById('btnCopyFullHtml').addEventListener('click', function () {
          var fullCode = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
          var ta = document.createElement('textarea');
          ta.value = fullCode;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          try {
            document.execCommand('copy');
            showToast('Весь HTML-код сайта скопирован в буфер обмена!', 'success');
          } catch (e) {
            showToast('Не удалось скопировать автоматически', 'error');
          }
          document.body.removeChild(ta);
        });

        document.getElementById('btnForceSyncFirebase').addEventListener('click', async function () {
          await saveState();
          showToast('Синхронизация с Firebase выполнена!', 'success');
        });
      }

      function bootstrap() {
        applyTheme(currentTheme);
        initEvents();
        renderAll();
        loadState();
      }

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', bootstrap);
      } else {
        bootstrap();
      }
    })();
  </script>
</body>
</html>
