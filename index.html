<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>M-PESA</title>
  <style>
    :root {
      --primary-green: #27a844;
      --primary-dark: #1e8435;
      --accent-teal: #00b8d9;
      --bg-light: #f6f8fa;
      --card-bg: #ffffff;
      --text-dark: #1f2937;
      --text-muted: #6b7280;
      --border-light: #e5e7eb;
      --danger: #dc2626;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100%;
      width: 100%;
      background-color: var(--bg-light);
      color: var(--text-dark);
    }

    .app-container {
      width: 100%;
      max-width: 540px;
      min-height: 100vh;
      min-height: 100dvh;
      margin: 0 auto;
      background-color: var(--bg-light);
      display: flex;
      flex-direction: column;
      position: relative;
    }

    /* Header */
    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: calc(env(safe-area-inset-top, 14px) + 12px) 20px 16px;
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .avatar {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background-color: #e0f2fe;
      color: #0369a1;
      font-weight: 700;
      font-size: 15px;
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
    }

    .avatar-badge {
      position: absolute;
      bottom: -2px;
      right: -2px;
      width: 16px;
      height: 16px;
      background-color: #fff;
      border: 1.5px solid var(--primary-green);
      border-radius: 50%;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 9px;
      color: var(--primary-green);
    }

    .greeting p {
      font-size: 12px;
      color: var(--text-muted);
    }

    .greeting h2 {
      font-size: 17px;
      color: var(--text-dark);
      font-weight: 600;
    }

    .header-actions {
      display: flex;
      gap: 10px;
    }

    .icon-btn {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background-color: var(--card-bg);
      border: 1px solid var(--border-light);
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      color: var(--primary-green);
      position: relative;
    }

    .notif-dot {
      position: absolute;
      top: 8px;
      right: 9px;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background-color: var(--danger);
    }

    /* Balance Carousel */
    .carousel-wrapper {
      padding: 4px 20px 12px 20px;
      overflow-x: auto;
      display: flex;
      gap: 14px;
      scrollbar-width: none;
      scroll-snap-type: x mandatory;
    }

    .carousel-wrapper::-webkit-scrollbar {
      display: none;
    }

    .balance-card {
      min-width: 82%;
      background-color: var(--card-bg);
      border-radius: 16px;
      padding: 18px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
      border-left: 4px solid var(--accent-teal);
      position: relative;
      scroll-snap-align: start;
    }

    .balance-card.secondary {
      min-width: 58%;
    }

    .card-label {
      font-size: 12px;
      font-weight: 600;
      color: var(--primary-green);
      margin-bottom: 8px;
    }

    .balance-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 6px;
    }

    .balance-amount {
      font-size: 25px;
      font-weight: 700;
      color: var(--text-dark);
    }

    .toggle-eye {
      background: none;
      border: none;
      cursor: pointer;
      color: var(--text-muted);
      font-size: 16px;
    }

    .sub-balance {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 16px;
    }

    .sub-title {
      font-size: 13px;
      color: var(--text-dark);
      margin-bottom: 4px;
    }

    .statement-btn {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--primary-green);
      background-color: #fff;
      color: var(--primary-green);
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .statement-btn:hover {
      background-color: #f0fdf4;
    }

    /* Carousel Dots */
    .dots {
      display: flex;
      justify-content: center;
      gap: 6px;
      margin-bottom: 14px;
    }

    .dot {
      width: 6px;
      height: 6px;
      border-radius: 4px;
      background-color: #cbd5e1;
      transition: width 0.2s, background-color 0.2s;
    }

    .dot.active {
      width: 18px;
      background-color: var(--primary-green);
    }

    /* Quick Actions Container */
    .quick-actions-panel {
      flex: 1;
      background-color: var(--card-bg);
      border-top-left-radius: 26px;
      border-top-right-radius: 26px;
      padding: 22px 20px calc(env(safe-area-inset-bottom, 16px) + 20px);
      box-shadow: 0 -4px 16px rgba(0, 0, 0, 0.03);
      display: flex;
      flex-direction: column;
    }

    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }

    .section-header h3 {
      font-size: 16px;
      font-weight: 700;
      color: var(--text-dark);
    }

    .view-all {
      font-size: 13px;
      font-weight: 600;
      color: var(--primary-green);
      background: none;
      border: none;
      cursor: pointer;
    }

    .actions-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px 10px;
    }

    .action-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      cursor: pointer;
      transition: transform 0.15s;
    }

    .action-item:active {
      transform: scale(0.95);
    }

    .action-icon {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      background-color: #f8fafc;
      border: 1px solid #f1f5f9;
      display: flex;
      justify-content: center;
      align-items: center;
      margin-bottom: 8px;
      color: var(--primary-green);
      font-size: 19px;
      transition: background 0.2s;
    }

    .action-item:hover .action-icon {
      background-color: #f0fdf4;
      border-color: #bbf7d0;
    }

    .action-label {
      font-size: 11.5px;
      color: var(--text-muted);
      line-height: 1.3;
    }

    .action-item.faded {
      opacity: 0.72;
    }    /* Recent Mini Activity */
    .recent-strip {
      margin-top: auto;
      padding-top: 18px;
      border-top: 1px solid var(--border-light);
    }

    .recent-strip-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      font-size: 12px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .mini-tx {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--bg-light);
      padding: 12px 14px;
      border-radius: 12px;
      font-size: 12.5px;
    }

    .mini-tx-title {
      font-weight: 600;
      color: var(--text-dark);
    }

    .mini-tx-sub {
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .mini-tx-amt {
      font-weight: 700;
      color: var(--danger);
    }

    .mini-tx-amt.credit {
      color: var(--primary-green);
    }

    /* Modal Sheet */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(17, 24, 39, 0.55);
      display: none;
      flex-direction: column;
      justify-content: flex-end;
      z-index: 20;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-sheet {
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      background: #fff;
      border-top-left-radius: 26px;
      border-top-right-radius: 26px;
      padding: 22px 20px calc(env(safe-area-inset-bottom, 16px) + 20px);
      max-height: 85vh;
      overflow-y: auto;
      animation: slideUp 0.22s ease-out;
    }

    @keyframes slideUp {
      from { transform: translateY(100%); }
      to { transform: translateY(0); }
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .modal-header h3 {
      font-size: 17px;
      color: var(--text-dark);
    }

    .close-btn {
      background: #f3f4f6;
      border: none;
      width: 32px;
      height: 32px;
      border-radius: 50%;
      font-size: 18px;
      cursor: pointer;
      color: var(--text-dark);
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .form-group input,
    .form-group select {
      width: 100%;
      padding: 12px;
      border: 1px solid var(--border-light);
      border-radius: 10px;
      font-size: 15px;
      color: var(--text-dark);
      outline: none;
    }

    .form-group input:focus,
    .form-group select:focus {
      border-color: var(--primary-green);
    }

    .quick-pills {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 14px;
    }

    .pill-btn {
      padding: 7px 12px;
      border-radius: 999px;
      border: 1px solid var(--border-light);
      background: var(--bg-light);
      font-size: 12px;
      font-weight: 600;
      color: var(--text-dark);
      cursor: pointer;
    }

    .pill-btn:hover {
      border-color: var(--primary-green);
      color: var(--primary-green);
    }

    .primary-btn {
      width: 100%;
      padding: 13px;
      border: none;
      border-radius: 12px;
      background: var(--primary-green);
      color: #fff;
      font-weight: 700;
      font-size: 15px;
      cursor: pointer;
      margin-top: 6px;
    }

    .primary-btn:hover {
      background: var(--primary-dark);
    }

    .error-msg {
      color: var(--danger);
      font-size: 12px;
      margin-bottom: 10px;
      display: none;
    }

    /* Transaction List inside Modal */
    .tx-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .tx-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px;
      border: 1px solid var(--border-light);
      border-radius: 12px;
      font-size: 12.5px;
    }

    .tx-row-left strong {
      display: block;
      color: var(--text-dark);
      margin-bottom: 2px;
    }

    .tx-row-left span {
      font-size: 11px;
      color: var(--text-muted);
    }

    /* Toast */
    .toast {
      position: fixed;
      top: calc(env(safe-area-inset-top, 12px) + 12px);
      left: 16px;
      right: 16px;
      max-width: 508px;
      margin: 0 auto;
      background: #1f2937;
      color: #fff;
      padding: 13px 15px;
      border-radius: 12px;
      font-size: 13px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
      display: none;
      z-index: 30;
    }

    .toast.show {
      display: block;
      animation: fadeIn 0.2s ease-out;
      border-left: 4px solid var(--primary-green);
      font-weight: 700;
      line-height: 1.5;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(-8px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>

  <div class="app-container">
    <!-- Toast Notification -->
    <div class="toast" id="toastBox"></div>

    <!-- Header -->
    <div class="header">
      <div class="user-info">
        <div class="avatar">
          JB
          <span class="avatar-badge">⌄</span>
        </div>
        <div class="greeting">
          <p>Good morning,</p>
          <h2>Jayden 👋</h2>
        </div>
      </div>
      <div class="header-actions">
        <button class="icon-btn" id="notifBtn" title="Notifications">
          🔔
          <span class="notif-dot" id="notifDot"></span>
        </button>
        <button class="icon-btn" id="searchBtn" title="Search Transactions">🔍</button>
      </div>
    </div>

    <!-- Balance Cards -->
    <div class="carousel-wrapper" id="carousel">
      <div class="balance-card">
        <div class="card-label">M-PESA Balance</div>
        <div class="balance-row">
          <span class="balance-amount" id="mpesaBalanceText">Ksh 20,000</span>
          <button class="toggle-eye" id="toggleBalance" title="Hide/Show Balance">👁️</button>
        </div>
        <div class="sub-balance" id="fulizaText">Available Fuliza: Kshs 2,500</div>
        <button class="statement-btn" id="viewStatementsBtn">View Statements</button>
      </div>

      <div class="balance-card secondary">
        <div class="card-label">My Balances</div>
        <div class="sub-title">Airtime</div>
        <div class="balance-row">
          <span class="balance-amount" style="font-size: 21px;" id="airtimeBalanceText">Ksh 1,000</span>
        </div>
        <div style="height: 16px;"></div>
        <button class="statement-btn" id="topupFromCardBtn">Top Up</button>
      </div>
    </div>

    <!-- Pagination Indicators -->
    <div class="dots">
      <span class="dot active" id="dot0"></span>
      <span class="dot" id="dot1"></span>
    </div>

    <!-- Quick Actions -->
    <div class="quick-actions-panel">
      <div class="section-header">
        <h3>Quick Actions</h3>
        <button class="view-all" id="depositBtn">+ Deposit</button>
      </div>

      <div class="actions-grid">
        <div class="action-item" data-action="send">
          <div class="action-icon">➤</div>
          <span class="action-label">Send<br>Money</span>
        </div>
        <div class="action-item" data-action="lipa">
          <div class="action-icon">🧺</div>
          <span class="action-label">Lipa na<br>M-PESA</span>
        </div>
        <div class="action-item" data-action="withdraw">
          <div class="action-icon">🏧</div>
          <span class="action-label">Withdraw<br>Money</span>
        </div>
        <div class="action-item" data-action="bundles">
          <div class="action-icon">⇅</div>
          <span class="action-label">Buy<br>Bundles</span>
        </div>

        <!-- Second Row -->
        <div class="action-item faded" data-action="intl">
          <div class="action-icon">🌐</div>
          <span class="action-label">International<br>Transfers</span>
        </div>
        <div class="action-item faded" data-action="airtime">
          <div class="action-icon">📞</div>
          <span class="action-label">Airtime<br>Top up</span>
        </div>
        <div class="action-item faded" data-action="tunukiwa">
          <div class="action-icon">🎁</div>
          <span class="action-label">Tunukiwa<br>Bundles</span>
        </div>
        <div class="action-item faded" data-action="fibre">
          <div class="action-icon">🏠</div>
          <span class="action-label">Home<br>Fibre</span>
        </div>
      </div>

      <!-- Latest Activity Preview -->
      <div class="recent-strip">
        <div class="recent-strip-header">
          <span>Latest Transaction</span>
          <a href="#" id="seeAllTxLink" style="color: var(--primary-green); text-decoration: none;">See all</a>
        </div>
        <div class="mini-tx" id="latestTxCard"></div>
      </div>
    </div>
  </div>

  <!-- Bottom Sheet Modal -->
  <div class="modal-backdrop" id="modalBackdrop">
    <div class="modal-sheet">
      <div class="modal-header">
        <h3 id="modalTitle">Action</h3>
        <button class="close-btn" id="closeModalBtn">&times;</button>
      </div>
      <div id="modalBody"></div>
    </div>
  </div>  <script>
    // State
    let mpesaBalance = 20000;
    let fulizaLimit = 2500;
    let airtimeBalance = 1000;
    let isHidden = false;

    const transactions = [
      {
        id: "SL94K281P0",
        title: "Received from Grace Wanjiku",
        detail: "0712 ••• 890 • Personal Transfer",
        amount: 5000,
        type: "credit",
        time: "Today, 09:15 AM"
      },
      {
        id: "SL94J109M4",
        title: "Paid to Naivas Supermarket",
        detail: "Till 509231 • Lipa na M-PESA",
        amount: 1450,
        type: "debit",
        time: "Yesterday, 06:40 PM"
      }
    ];

    // DOM Elements
    const mpesaBalanceText = document.getElementById("mpesaBalanceText");
    const fulizaText = document.getElementById("fulizaText");
    const airtimeBalanceText = document.getElementById("airtimeBalanceText");
    const toggleBtn = document.getElementById("toggleBalance");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const modalTitle = document.getElementById("modalTitle");
    const modalBody = document.getElementById("modalBody");
    const toastBox = document.getElementById("toastBox");
    const latestTxCard = document.getElementById("latestTxCard");

    function formatKsh(num) {
      return "Ksh " + Number(num).toLocaleString("en-KE");
    }

    function updateBalancesUI() {
      if (isHidden) {
        mpesaBalanceText.textContent = "Ksh ••••••";
        airtimeBalanceText.textContent = "Ksh ••••";
      } else {
        mpesaBalanceText.textContent = formatKsh(mpesaBalance);
        airtimeBalanceText.textContent = formatKsh(airtimeBalance);
      }
      fulizaText.textContent = "Available Fuliza: Kshs " + Number(fulizaLimit).toLocaleString("en-KE");
      renderLatestTx();
    }

    function renderLatestTx() {
      const latest = transactions[0];
      if (!latest) return;
      const sign = latest.type === "credit" ? "+" : "-";
      const cls = latest.type === "credit" ? "credit" : "";
      latestTxCard.innerHTML = `
        <div>
          <div class="mini-tx-title">${latest.title}</div>
          <div class="mini-tx-sub">${latest.id} • ${latest.time}</div>
        </div>
        <div class="mini-tx-amt ${cls}">${sign}${formatKsh(latest.amount)}</div>
      `;
    }

    function showToast(msg) {
      toastBox.textContent = msg;
      toastBox.classList.add("show");
      clearTimeout(window.toastTimer);
      window.toastTimer = setTimeout(() => {
        toastBox.classList.remove("show");
      }, 3600);
    }

    function generateRef() {
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let ref = "SL";
      for (let i = 0; i < 8; i++) {
        ref += chars[Math.floor(Math.random() * chars.length)];
      }
      return ref;
    }

    function recordTransaction(title, detail, amount, type) {
      const now = new Date();
      const timeStr = "Today, " + now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
      const ref = generateRef();
      transactions.unshift({
        id: ref,
        title,
        detail,
        amount,
        type,
        time: timeStr
      });
      updateBalancesUI();
      return ref;
    }

    function spendFunds(amount) {
      if (amount <= mpesaBalance) {
        mpesaBalance -= amount;
        return true;
      } else if (amount <= mpesaBalance + fulizaLimit) {
        const shortfall = amount - mpesaBalance;
        mpesaBalance = 0;
        fulizaLimit -= shortfall;
        return true;
      }
      return false;
    }

    function openModal(title, html) {
      modalTitle.textContent = title;
      modalBody.innerHTML = html;
      modalBackdrop.classList.add("open");
    }

    function closeModal() {
      modalBackdrop.classList.remove("open");
    }

    // Event Listeners
    toggleBtn.addEventListener("click", () => {
      isHidden = !isHidden;
      updateBalancesUI();
    });

    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    modalBackdrop.addEventListener("click", (e) => {
      if (e.target === modalBackdrop) closeModal();
    });

    // Carousel dot sync
    const carousel = document.getElementById("carousel");
    carousel.addEventListener("scroll", () => {
      const activeIndex = carousel.scrollLeft > 90 ? 1 : 0;
      document.getElementById("dot0").classList.toggle("active", activeIndex === 0);
      document.getElementById("dot1").classList.toggle("active", activeIndex === 1);
    });

    // Action Handlers
    function openDeposit() {
      openModal("Deposit Cash", `
        <div class="form-group">
          <label>Agent Number</label>
          <input type="text" id="depAgent" placeholder="e.g. 245890" value="245890" />
        </div>
        <div class="form-group">
          <label>Amount (Ksh)</label>
          <input type="number" id="depAmount" min="50" placeholder="Enter deposit amount" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmDepBtn">Confirm Deposit</button>
      `);

      document.getElementById("confirmDepBtn").addEventListener("click", () => {
        const agent = document.getElementById("depAgent").value.trim() || "Agent";
        const amount = Number(document.getElementById("depAmount").value);
        const err = document.getElementById("formError");

        if (!amount || amount < 50) {
          err.textContent = "Minimum deposit amount is Ksh 50.";
          err.style.display = "block";
          return;
        }

        mpesaBalance += amount;
        const ref = recordTransaction(`Cash Deposit (${agent})`, `M-PESA Agent Deposit`, amount, "credit");
        closeModal();
        showToast(`${ref} Confirmed. ${formatKsh(amount)} deposited to your M-PESA account.`);
      });
    }

    function openSendMoney() {
      openModal("Send Money", `
        <div class="quick-pills">
          <button type="button" class="pill-btn" onclick="fillContact('0712345678', 'Brian Kamau')">Brian (0712...)</button>
          <button type="button" class="pill-btn" onclick="fillContact('0722987654', 'Faith Mutua')">Faith (0722...)</button>
          <button type="button" class="pill-btn" onclick="fillContact('0798112233', 'Kevin Ochieng')">Kevin (0798...)</button>
        </div>
        <div class="form-group">
          <label>Recipient Phone Number</label>
          <input type="tel" id="sendPhone" placeholder="e.g. 0712 345 678" />
        </div>
        <div class="form-group">
          <label>Recipient Name (Optional)</label>
          <input type="text" id="sendName" placeholder="e.g. Brian Kamau" />
        </div>
        <div class="form-group">
          <label>Amount (Ksh)</label>
          <input type="number" id="sendAmount" min="10" placeholder="Enter amount" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmSendBtn">Send Money Now</button>
      `);

      window.fillContact = (phone, name) => {
        document.getElementById("sendPhone").value = phone;
        document.getElementById("sendName").value = name;
      };

      document.getElementById("confirmSendBtn").addEventListener("click", () => {
        const phone = document.getElementById("sendPhone").value.trim();
        const name = document.getElementById("sendName").value.trim() || phone;
        const amount = Number(document.getElementById("sendAmount").value);
        const err = document.getElementById("formError");

        if (!phone || phone.length < 9) {
          err.textContent = "Please enter a valid phone number.";
          err.style.display = "block";
          return;
        }
        if (!amount || amount < 10) {
          err.textContent = "Minimum transfer amount is Ksh 10.";
          err.style.display = "block";
          return;
        }
        if (!spendFunds(amount)) {
          err.textContent = "Insufficient M-PESA and Fuliza balance.";
          err.style.display = "block";
          return;
        }

        const ref = recordTransaction(`Sent to ${name}`, `${phone} • Send Money`, amount, "debit");
        closeModal();
        showToast(`✓ CONFIRMED: +${formatKsh(amount)} sent to ${name}.`);
      });
    }    function openLipaNaMpesa() {
      openModal("Lipa na M-PESA", `
        <div class="form-group">
          <label>Payment Type</label>
          <select id="lipaType">
            <option value="Buy Goods (Till)">Buy Goods & Services (Till)</option>
            <option value="Paybill">Paybill</option>
          </select>
        </div>
        <div class="form-group">
          <label>Till or Paybill Number</label>
          <input type="text" id="lipaNumber" placeholder="e.g. 509231" />
        </div>
        <div class="form-group" id="accountGroup" style="display:none;">
          <label>Account Number</label>
          <input type="text" id="lipaAccount" placeholder="e.g. Meter / Account No." />
        </div>
        <div class="form-group">
          <label>Amount (Ksh)</label>
          <input type="number" id="lipaAmount" min="10" placeholder="Enter amount" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmLipaBtn">Pay Now</button>
      `);

      const typeSel = document.getElementById("lipaType");
      const accGrp = document.getElementById("accountGroup");
      typeSel.addEventListener("change", () => {
        accGrp.style.display = typeSel.value === "Paybill" ? "block" : "none";
      });

      document.getElementById("confirmLipaBtn").addEventListener("click", () => {
        const type = typeSel.value;
        const num = document.getElementById("lipaNumber").value.trim();
        const acc = document.getElementById("lipaAccount").value.trim();
        const amount = Number(document.getElementById("lipaAmount").value);
        const err = document.getElementById("formError");

        if (!num) {
          err.textContent = "Please enter a Till or Paybill number.";
          err.style.display = "block";
          return;
        }
        if (type === "Paybill" && !acc) {
          err.textContent = "Please enter an Account number.";
          err.style.display = "block";
          return;
        }
        if (!amount || amount < 10) {
          err.textContent = "Minimum payment is Ksh 10.";
          err.style.display = "block";
          return;
        }
        if (!spendFunds(amount)) {
          err.textContent = "Insufficient balance for this payment.";
          err.style.display = "block";
          return;
        }

        const label = type === "Paybill" ? `Paybill ${num} (${acc})` : `Till ${num}`;
        const ref = recordTransaction(`Paid to ${label}`, `Lipa na M-PESA`, amount, "debit");
        closeModal();
        showToast(`${ref} Confirmed. ${formatKsh(amount)} paid to ${label}.`);
      });
    }

    function openWithdraw() {
      openModal("Withdraw Money", `
        <div class="form-group">
          <label>Agent Number</label>
          <input type="text" id="agentNum" placeholder="e.g. 245890" />
        </div>
        <div class="form-group">
          <label>Store Number</label>
          <input type="text" id="storeNum" placeholder="e.g. 11042" />
        </div>
        <div class="form-group">
          <label>Amount to Withdraw (Ksh)</label>
          <input type="number" id="withdrawAmount" min="50" placeholder="Minimum Ksh 50" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmWithdrawBtn">Withdraw Cash</button>
      `);

      document.getElementById("confirmWithdrawBtn").addEventListener("click", () => {
        const agent = document.getElementById("agentNum").value.trim();
        const store = document.getElementById("storeNum").value.trim();
        const amount = Number(document.getElementById("withdrawAmount").value);
        const err = document.getElementById("formError");

        if (!agent || !store) {
          err.textContent = "Enter both Agent and Store numbers.";
          err.style.display = "block";
          return;
        }
        if (!amount || amount < 50) {
          err.textContent = "Minimum withdrawal is Ksh 50.";
          err.style.display = "block";
          return;
        }
        if (amount > mpesaBalance) {
          err.textContent = "Insufficient M-PESA cash balance (Fuliza cannot be withdrawn).";
          err.style.display = "block";
          return;
        }

        mpesaBalance -= amount;
        const ref = recordTransaction(`Agent Withdrawal (${agent})`, `Store ${store}`, amount, "debit");
        closeModal();
        showToast(`${ref} Confirmed. Withdraw ${formatKsh(amount)} from Agent ${agent}.`);
      });
    }

    function openBundles(isTunukiwa = false) {
      const title = isTunukiwa ? "Tunukiwa Offers" : "Buy Data Bundles";
      openModal(title, `
        <div class="form-group">
          <label>Select Bundle Package</label>
          <select id="bundleSelect">
            <option value="20|150MB Daily Bundle">Ksh 20 — 150MB (24 Hrs)</option>
            <option value="50|1.5GB Daily Bundle">Ksh 50 — 1.5GB (24 Hrs)</option>
            <option value="250|3GB Weekly Bundle">Ksh 250 — 3GB (7 Days)</option>
            <option value="1000|15GB Monthly Bundle">Ksh 1,000 — 15GB (30 Days)</option>
          </select>
        </div>
        <div class="form-group">
          <label>Recipient Number</label>
          <input type="tel" id="bundlePhone" value="0700123456" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmBundleBtn">Buy Bundle</button>
      `);

      document.getElementById("confirmBundleBtn").addEventListener("click", () => {
        const [costStr, name] = document.getElementById("bundleSelect").value.split("|");
        const cost = Number(costStr);
        const phone = document.getElementById("bundlePhone").value.trim();
        const err = document.getElementById("formError");

        if (!spendFunds(cost)) {
          err.textContent = "Insufficient balance to buy bundle.";
          err.style.display = "block";
          return;
        }

        const ref = recordTransaction(name, `For ${phone}`, cost, "debit");
        closeModal();
        showToast(`${ref} Confirmed. ${name} activated for ${phone}.`);
      });
    }

    function openAirtime() {
      openModal("Airtime Top Up", `
        <div class="quick-pills">
          <button type="button" class="pill-btn" onclick="document.getElementById('airtimeAmt').value=50">Ksh 50</button>
          <button type="button" class="pill-btn" onclick="document.getElementById('airtimeAmt').value=100">Ksh 100</button>
          <button type="button" class="pill-btn" onclick="document.getElementById('airtimeAmt').value=250">Ksh 250</button>
          <button type="button" class="pill-btn" onclick="document.getElementById('airtimeAmt').value=500">Ksh 500</button>
        </div>
        <div class="form-group">
          <label>Phone Number (Leave as My Number to credit Airtime card)</label>
          <input type="tel" id="airtimePhone" value="My Number" />
        </div>
        <div class="form-group">
          <label>Amount (Ksh)</label>
          <input type="number" id="airtimeAmt" min="5" placeholder="Enter amount" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmAirtimeBtn">Buy Airtime</button>
      `);

      document.getElementById("confirmAirtimeBtn").addEventListener("click", () => {
        const phone = document.getElementById("airtimePhone").value.trim() || "My Number";
        const amount = Number(document.getElementById("airtimeAmt").value);
        const err = document.getElementById("formError");

        if (!amount || amount < 5) {
          err.textContent = "Minimum airtime purchase is Ksh 5.";
          err.style.display = "block";
          return;
        }
        if (!spendFunds(amount)) {
          err.textContent = "Insufficient M-PESA balance.";
          err.style.display = "block";
          return;
        }

        if (phone.toLowerCase() === "my number") {
          airtimeBalance += amount;
        }
        const ref = recordTransaction(`Airtime Top Up`, `For ${phone}`, amount, "debit");
        closeModal();
        showToast(`${ref} Confirmed. ${formatKsh(amount)} airtime purchased for ${phone}.`);
      });
    }

    function openInternational() {
      openModal("International Transfer", `
        <div class="form-group">
          <label>Destination Country</label>
          <select id="intlCountry">
            <option value="Uganda (UGX)">Uganda (Mobile Money)</option>
            <option value="Tanzania (TZS)">Tanzania (M-PESA)</option>
            <option value="Rwanda (RWF)">Rwanda (MTN MoMo)</option>
            <option value="United Kingdom (GBP)">United Kingdom (Bank/Wallet)</option>
          </select>
        </div>
        <div class="form-group">
          <label>Recipient Details</label>
          <input type="text" id="intlRecipient" placeholder="Name or Mobile/IBAN" />
        </div>
        <div class="form-group">
          <label>Amount in Ksh</label>
          <input type="number" id="intlAmount" min="100" placeholder="Minimum Ksh 100" />
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmIntlBtn">Send International</button>
      `);

      document.getElementById("confirmIntlBtn").addEventListener("click", () => {
        const country = document.getElementById("intlCountry").value;
        const recipient = document.getElementById("intlRecipient").value.trim();
        const amount = Number(document.getElementById("intlAmount").value);
        const err = document.getElementById("formError");

        if (!recipient) {
          err.textContent = "Please enter recipient details.";
          err.style.display = "block";
          return;
        }
        if (!amount || amount < 100) {
          err.textContent = "Minimum international transfer is Ksh 100.";
          err.style.display = "block";
          return;
        }
        if (!spendFunds(amount)) {
          err.textContent = "Insufficient balance.";
          err.style.display = "block";
          return;
        }

        const ref = recordTransaction(`Intl Transfer: ${recipient}`, country, amount, "debit");
        closeModal();
        showToast(`${ref} Confirmed. Sent ${formatKsh(amount)} to ${recipient} (${country}).`);
      });
    }

    function openHomeFibre() {
      openModal("Home Fibre Payment", `
        <div class="form-group">
          <label>Fibre Account Number</label>
          <input type="text" id="fibreAcc" placeholder="e.g. 10045892" />
        </div>
        <div class="form-group">
          <label>Select Plan</label>
          <select id="fibrePlan">
            <option value="2999|Bronze 15 Mbps">Ksh 2,999 — Bronze (15 Mbps)</option>
            <option value="4100|Silver 30 Mbps">Ksh 4,100 — Silver (30 Mbps)</option>
            <option value="6299|Gold 60 Mbps">Ksh 6,299 — Gold (60 Mbps)</option>
          </select>
        </div>
        <div class="error-msg" id="formError"></div>
        <button class="primary-btn" id="confirmFibreBtn">Pay Home Fibre</button>
      `);

      document.getElementById("confirmFibreBtn").addEventListener("click", () => {
        const acc = document.getElementById("fibreAcc").value.trim();
        const [costStr, plan] = document.getElementById("fibrePlan").value.split("|");
        const cost = Number(costStr);
        const err = document.getElementById("formError");

        if (!acc) {
          err.textContent = "Please enter your Fibre account number.";
          err.style.display = "block";
          return;
        }
        if (!spendFunds(cost)) {
          err.textContent = "Insufficient balance for this plan.";
          err.style.display = "block";
          return;
        }

        const ref = recordTransaction(`Home Fibre (${plan})`, `Account ${acc}`, cost, "debit");
        closeModal();
        showToast(`${ref} Confirmed. ${plan} renewed for Account ${acc}.`);
      });
    }

    function openStatements(filterQuery = "") {
      const filtered = transactions.filter(t =>
        t.title.toLowerCase().includes(filterQuery.toLowerCase()) ||
        t.id.toLowerCase().includes(filterQuery.toLowerCase()) ||
        t.detail.toLowerCase().includes(filterQuery.toLowerCase())
      );

      const rowsHtml = filtered.length
        ? filtered.map(tx => {
            const sign = tx.type === "credit" ? "+" : "-";
            const color = tx.type === "credit" ? "var(--primary-green)" : "var(--danger)";
            return `
              <div class="tx-row">
                <div class="tx-row-left">
                  <strong>${tx.title}</strong>
                  <span>${tx.id} • ${tx.detail} • ${tx.time}</span>
                </div>
                <div style="font-weight:700; color:${color};">${sign}${formatKsh(tx.amount)}</div>
              </div>
            `;
          }).join("")
        : `<p style="font-size:13px; color:var(--text-muted); text-align:center; padding:16px 0;">No matching transactions.</p>`;

      openModal("M-PESA Statements", `
        <div class="form-group">
          <input type="text" id="txSearchInput" placeholder="Search by name, ref, or number..." value="${filterQuery}" />
        </div>
        <div class="tx-list" id="txListContainer">${rowsHtml}</div>
      `);

      document.getElementById("txSearchInput").addEventListener("input", (e) => {
        openStatements(e.target.value);
        const inp = document.getElementById("txSearchInput");
        inp.focus();
        inp.setSelectionRange(inp.value.length, inp.value.length);
      });
    }

    // Bind Quick Action Grid
    document.querySelectorAll(".action-item").forEach(item => {
      item.addEventListener("click", () => {
        const action = item.dataset.action;
        if (action === "send") openSendMoney();
        else if (action === "lipa") openLipaNaMpesa();
        else if (action === "withdraw") openWithdraw();
        else if (action === "bundles") openBundles(false);
        else if (action === "tunukiwa") openBundles(true);
        else if (action === "airtime") openAirtime();
        else if (action === "intl") openInternational();
        else if (action === "fibre") openHomeFibre();
      });
    });

    // Bind Statements, Search, Notifications & Deposit
    document.getElementById("viewStatementsBtn").addEventListener("click", () => openStatements());
    document.getElementById("seeAllTxLink").addEventListener("click", (e) => {
      e.preventDefault();
      openStatements();
    });
    document.getElementById("searchBtn").addEventListener("click", () => openStatements());
    document.getElementById("topupFromCardBtn").addEventListener("click", openAirtime);
    document.getElementById("depositBtn").addEventListener("click", openDeposit);

    document.getElementById("notifBtn").addEventListener("click", () => {
      document.getElementById("notifDot").style.display = "none";
      openModal("Notifications", `
        <div class="tx-list">
          <div class="tx-row">
            <div class="tx-row-left">
              <strong>Fuliza Limit Active</strong>
              <span>You have Kshs ${fulizaLimit.toLocaleString()} available overdraft protection.</span>
            </div>
          </div>
          <div class="tx-row">
            <div class="tx-row-left">
              <strong>Account Ready</strong>
              <span>Welcome back, Jayden. Your M-PESA wallet is active.</span>
            </div>
          </div>
        </div>
      `);
    });

    // Initialize UI
    updateBalancesUI();
  </script>

</body>
</html>
