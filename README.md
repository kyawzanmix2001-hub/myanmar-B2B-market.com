# myanmar-B2B-market.com<!DOCTYPE html>
<html lang="my">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Myanmar B2B Market — Complete Platform</title>
  <style>
    :root {
      --primary: #0f766e;
      --primary-dark: #115e59;
      --accent: #f59e0b;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .topbar {
      background: #0f172a;
      color: #fff;
      padding: 12px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      position: sticky;
      top: 0;
      z-index: 50;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 16px;
    }
    .badge {
      background: var(--accent);
      color: #000;
      font-size: 11px;
      padding: 2px 8px;
      border-radius: 999px;
      font-weight: 700;
    }
    .nav-tabs {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .tab-btn {
      background: rgba(255,255,255,0.1);
      color: #e2e8f0;
      border: 1px solid rgba(255,255,255,0.15);
      padding: 7px 13px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 13px;
      font-weight: 600;
    }
    .tab-btn.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }
    .controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    select, input, textarea {
      font-family: inherit;
      font-size: 13px;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #fff;
      color: var(--text);
    }
    .container {
      max-width: 1120px;
      margin: 20px auto;
      padding: 0 16px 60px;
    }
    .hero {
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));
      color: #fff;
      border-radius: 16px;
      padding: 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      box-shadow: 0 8px 24px rgba(15, 118, 110, 0.18);
    }
    .hero-left {
      display: flex;
      align-items: center;
      gap: 16px;
    }
    .shop-avatar {
      width: 64px;
      height: 64px;
      border-radius: 14px;
      background: rgba(255,255,255,0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      font-weight: 800;
      border: 2px solid rgba(255,255,255,0.4);
    }
    .pill {
      display: inline-block;
      background: rgba(255,255,255,0.18);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      margin-top: 6px;
    }
    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 18px;
      margin-top: 20px;
    }
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
      margin-top: 16px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }
    .card h3 {
      margin: 0 0 12px;
      font-size: 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .btn {
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 9px 15px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 13px;
    }
    .btn:hover { opacity: 0.92; }
    .btn-secondary {
      background: #e2e8f0;
      color: #0f172a;
    }
    .btn-danger {
      background: #dc2626;
      color: #fff;
    }
    .product-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }
    .price {
      font-size: 17px;
      font-weight: 700;
      color: var(--primary);
    }
    .muted { color: var(--muted); font-size: 12.5px; }
    .form-row {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 10px;
    }
    .form-row label {
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }
    th, td {
      text-align: left;
      padding: 10px 8px;
      border-bottom: 1px solid var(--border);
    }
    th { color: var(--muted); font-weight: 600; }
    .status-tag {
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
    }
    .status-ok { background: #dcfce7; color: #166534; }
    .status-warn { background: #fef3c7; color: #92400e; }
    .status-risk { background: #fee2e2; color: #991b1b; }
    .chat-box {
      background: #f1f5f9;
      border-radius: 10px;
      padding: 12px;
      height: 180px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 10px;
      font-size: 13px;
    }
    .msg-user {
      align-self: flex-end;
      background: var(--primary);
      color: #fff;
      padding: 8px 12px;
      border-radius: 10px 10px 2px 10px;
      max-width: 80%;
    }
    .msg-ai {
      align-self: flex-start;
      background: #fff;
      border: 1px solid var(--border);
      padding: 8px 12px;
      border-radius: 10px 10px 10px 2px;
      max-width: 85%;
    }
    .kpi-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }
    .kpi {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
    }
    .kpi-val {
      font-size: 22px;
      font-weight: 800;
      margin-top: 4px;
    }
    .hidden { display: none !important; }
    .toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #0f172a;
      color: #fff;
      padding: 12px 18px;
      border-radius: 10px;
      font-size: 13px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.25);
      z-index: 100;
    }
  </style>
</head>
<body>

  <!-- Top Navigation -->
  <header class="topbar">
    <div class="brand">
      <span>🇲🇲 Myanmar B2B Market</span>
      <span class="badge" id="roleBadge">SELLER MODE</span>
    </div>

    <nav class="nav-tabs">
      <button class="tab-btn active" onclick="switchTab('minisite', this)" data-i18n="tabMiniSite">Mini Website (ဝယ်ယူရန်)</button>
      <button class="tab-btn" onclick="switchTab('seller', this)" data-i18n="tabSeller">Seller Center (ဆိုင်စီမံရန်)</button>
      <button class="tab-btn" onclick="switchTab('athena', this)" data-i18n="tabAthena">Athena AI & RFQ</button>
      <button class="tab-btn" onclick="switchTab('admin', this)" data-i18n="tabAdmin">Owner Security & AI</button>
    </nav>

    <div class="controls">
      <button class="tab-btn" onclick="toggleRole()" id="roleSwitchBtn">Switch to Buyer</button>
      <select id="langSelect" onchange="changeLang(this.value)">
        <option value="my">မြန်မာ (MY)</option>
        <option value="en">English (EN)</option>
        <option value="zh">中文 (ZH)</option>
        <option value="th">ไทย (TH)</option>
      </select>
    </div>
  </header>

  <main class="container">
    <!-- Shop Hero Banner -->
    <section class="hero" id="heroBanner">
      <div class="hero-left">
        <div class="shop-avatar" id="shopLogoText">B2B</div>
        <div>
          <h2 style="margin:0;font-size:22px;" id="displayShopName">Myanmar B2B Wholesale Hub</h2>
          <div class="pill" id="displayShopLink">🔗 b2bmarket.mm/s/myanmar-b2b-hub • Verified Shop ✅</div>
        </div>
      </div>
      <div style="text-align:right;">
        <div style="font-size:12px;opacity:0.9;" id="visibilityLabel">Visibility: Public</div>
        <div style="font-size:12px;margin-top:4px;" id="guestCheckoutBadge">Guest Checkout: Enabled (FB / TikTok / IG)</div>
      </div>
    </section>

    <!-- TAB 1: MINI WEBSITE & GUEST CHECKOUT -->
    <section id="tab-minisite">
      <div class="grid-3" id="productGrid"></div>

      <div class="grid-2">
        <div class="card">
          <h3 data-i18n="guestTitle">⚡ Social Link Guest Checkout (Register လုပ်စရာမလို)</h3>
          <p class="muted" data-i18n="guestSub">Facebook, TikTok, Instagram Link မှ လာသော ဖောက်သည်များ တိုက်ရိုက် မှာယူနိုင်ပါသည်။</p>
          <form onsubmit="submitGuestOrder(event)">
            <div class="form-row">
              <label>ကုန်ပစ္စည်း ရွေးချယ်ပါ (Product)</label>
              <select id="orderProductSelect"></select>
            </div>
            <div class="grid-2" style="margin-top:0;gap:10px;">
              <div class="form-row">
                <label>အရေအတွက် (Qty)</label>
                <input type="number" id="orderQty" value="2" min="1" required />
              </div>
              <div class="form-row">
                <label>ဝင်ရောက်သည့် လမ်းကြောင်း (Channel)</label>
                <select id="orderChannel">
                  <option value="Facebook">Facebook Link</option>
                  <option value="TikTok">TikTok Link</option>
                  <option value="Instagram">Instagram Link</option>
                  <option value="Mini-Site">Direct Mini-Site</option>
                </select>
              </div>
            </div>
            <div class="grid-2" style="margin-top:0;gap:10px;">
              <div class="form-row">
                <label>ဝယ်ယူသူ အမည် (Customer Name)</label>
                <input type="text" id="guestName" placeholder="ဥပမာ - ဦးအောင်ကျော်" required />
              </div>
              <div class="form-row">
                <label>ဖုန်းနံပါတ် (Phone)</label>
                <input type="text" id="guestPhone" placeholder="09xxxxxxxxx" required />
              </div>
            </div>
            <div class="form-row">
              <label>ငွေပေးချေမှု စနစ် (Local Payment Gateway)</label>
              <select id="paymentMethod">
                <option value="KBZPay">KBZPay (Instant Webhook)</option>
                <option value="WavePay">WavePay</option>
                <option value="AYA Pay">AYA Pay</option>
                <option value="CB Pay">CB Pay</option>
              </select>
            </div>
            <button type="submit" class="btn" style="width:100%;" data-i18n="placeOrderBtn">အော်ဒါတင်မည် (Place Guest Order)</button>
          </form>
        </div>

        <div class="card">
          <h3>🎨 Mini Website & Privacy ချိန်ညှိရန်</h3>
          <div class="form-row">
            <label>ဆိုင်နာမည် (Shop Name)</label>
            <input type="text" id="editShopName" value="Myanmar B2B Wholesale Hub" oninput="updateBranding()" />
          </div>
          <div class="grid-2" style="margin-top:0;gap:10px;">
            <div class="form-row">
              <label>ဆိုင်အရောင် (Brand Theme Color)</label>
              <input type="color" id="editBrandColor" value="#0f766e" onchange="updateBranding()" style="height:38px;width:100%;" />
            </div>
            <div class="form-row">
              <label>Privacy & Visibility</label>
              <select id="editVisibility" onchange="updateBranding()">
                <option value="Public">Public (အများမြင်နိုင်သည်)</option>
                <option value="Link-Only">Link-Only (Link ရှိသူသာ)</option>
                <option value="Private">Private (ယာယီပိတ်ထားသည်)</option>
              </select>
            </div>
          </div>
          <div class="form-row">
            <label>Personal Shop Link မျှဝေရန်</label>
            <div style="display:flex;gap:8px;">
              <input type="text" readonly value="https://b2bmarket.mm/s/myanmar-b2b-hub" style="flex:1;background:#f8fafc;" />
              <button type="button" class="btn btn-secondary" onclick="showToast('Shop Link ကို Copy ကူးပြီးပါပြီ!')">Copy Link</button>
            </div>
          </div>
          <p class="muted" style="margin-top:12px;">
            * ဆိုင်ရှင်စိတ်ကြိုက် Logo, Color, Privacy နှင့် Social Media Direct Link များကို အချိန်မရွေး ပြောင်းလဲနိုင်ပါသည်။
          </p>
        </div>
      </div>
    </section>

    <!-- TAB 2: PROFESSIONAL SELLER CENTER -->
    <section id="tab-seller" class="hidden">
      <div class="grid-2">
        <div class="card">
          <h3>📦 ကုန်ပစ္စည်းနှင့် Stock အသစ်ထည့်ရန်</h3>
          <form onsubmit="addProduct(event)">
            <div class="form-row">
              <label>ကုန်ပစ္စည်း အမည် (Product Title)</label>
              <input type="text" id="newProdTitle" placeholder="ဥပမာ - Solar Inverter 5KW" required />
            </div>
            <div class="grid-2" style="margin-top:0;gap:10px;">
              <div class="form-row">
                <label>ဈေးနှုန်း (MMK)</label>
                <input type="number" id="newProdPrice" placeholder="850000" required />
              </div>
              <div class="form-row">
                <label>လက်ကျန် Stock</label>
                <input type="number" id="newProdStock" value="30" min="1" required />
              </div>
            </div>
            <button type="submit" class="btn">+ ပစ္စည်းအသစ် ထည့်မည်</button>
          </form>
        </div>

        <div class="card">
          <h3>👥 ဝန်ထမ်းစီမံခန့်ခွဲမှု (Staff RBAC)</h3>
          <table>
            <thead>
              <tr><th>ဝန်ထမ်းအမည်</th><th>Role</th><th>အခွင့်အရေး</th></tr>
            </thead>
            <tbody>
              <tr><td>မသီတာ</td><td>Manager</td><td><span class="status-tag status-ok">Full Operations</span></td></tr>
              <tr><td>ကိုကျော်ဇင်</td><td>Inventory Staff</td><td><span class="status-tag status-warn">Stock Only</span></td></tr>
              <tr><td>မအေးမြတ်</td><td>Order Handler</td><td><span class="status-tag status-ok">Orders & Chat</span></td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="card" style="margin-top:18px;">
        <h3>🧾 ဝင်ရောက်ထားသော အော်ဒါများ (Live Orders)</h3>
        <table>
          <thead>
            <tr>
              <th>Order ID</th>
              <th>ဝယ်ယူသူ (Channel)</th>
              <th>ပစ္စည်း & အရေအတွက်</th>
              <th>စုစုပေါင်း (MMK)</th>
              <th>Payment</th>
              <th>အခြေအနေ</th>
            </tr>
          </thead>
          <tbody id="ordersTableBody"></tbody>
        </table>
      </div>
    </section>

    <!-- TAB 3: ATHENA AI & REAL-TIME RFQ -->
    <section id="tab-athena" class="hidden">
      <div class="grid-2">
        <div class="card">
          <h3>
            <span>🤖 Athena AI Shop Assistant</span>
            <span class="status-tag status-ok" id="aiQuotaBadge">Quota: 24 / 1000</span>
          </h3>
          <p class="muted">ဆိုင်၏ Stock၊ အရောင်းစာရင်းနှင့် ဘာသာစကား ၄ မျိုး ဘာသာပြန်ခြင်းကို ကူညီပေးပါသည်။</p>
          <div class="chat-box" id="aiChatBox">
            <div class="msg-ai">မင်္ဂလာပါ! ကျွန်မက Athena AI ပါ။ ဆိုင်ရဲ့ Stock အခြေအနေ၊ ဈေးနှုန်းတွက်ချက်မှု ဒါမှမဟုတ် တရုတ်/ထိုင်း ဖောက်သည်တွေနဲ့ စကားပြောဖို့ ဘာသာပြန်ပေးရမလဲရှင့်။</div>
          </div>
          <div style="display:flex;gap:8px;">
            <input type="text" id="aiInput" placeholder="ဥပမာ - လက်ကျန် Stock စာရင်း စစ်ပေးပါ..." style="flex:1;" onkeydown="if(event.key==='Enter') sendAiMessage()" />
            <button class="btn" onclick="sendAiMessage()">ပို့မည်</button>
          </div>
        </div>

        <div class="card">
          <h3>🌐 Auto-Translated B2B RFQ & Chat</h3>
          <p class="muted">တရုတ်/ထိုင်း ဝယ်သူများ မေးမြန်းမှုကို မြန်မာဘာသာသို့ အလိုအလျောက် ပြန်ဆိုပေးထားပါသည်။</p>
          <div class="chat-box" id="rfqBox">
            <div class="msg-ai">
              <strong>[Buyer · ZH → MY]:</strong> 您好，500卷工业包装膜有现货吗？<br/>
              <span style="color:#0f766e;font-weight:600;">ဘာသာပြန်: မင်္ဂလာပါ၊ စက်မှုလုပ်ငန်းသုံး ထုပ်ပိုးဖလင်လိပ် ၅၀၀ အဆင်သင့်ရှိပါသလား။</span>
            </div>
          </div>
          <div style="display:flex;gap:8px;">
            <input type="text" id="rfqReplyInput" placeholder="မြန်မာလို ပြန်ဖြေပါ (တရုတ်ဘာသာသို့ အလိုအလျောက် ပြန်ပေးမည်)..." style="flex:1;" />
            <button class="btn" onclick="sendRfqReply()">RFQ ပြန်ပို့မည်</button>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 4: PLATFORM OWNER SECURITY & AI ANALYTICS -->
    <section id="tab-admin" class="hidden">
      <div class="kpi-row">
        <div class="kpi">
          <div class="muted">Active Verified Shops</div>
          <div class="kpi-val">1,248</div>
        </div>
        <div class="kpi">
          <div class="muted">Total AI Requests (Today)</div>
          <div class="kpi-val" id="adminAiTotal">18,420</div>
        </div>
        <div class="kpi">
          <div class="muted">Blocked Fraud Attempts</div>
          <div class="kpi-val" style="color:#dc2626;" id="adminFraudCount">3</div>
        </div>
        <div class="kpi">
          <div class="muted">Payment Webhook Health</div>
          <div class="kpi-val" style="color:#16a34a;">99.98%</div>
        </div>
      </div>

      <div class="card">
        <h3>🛡️ AI Fraud Detection & Security Monitoring Logs</h3>
        <table>
          <thead>
            <tr>
              <th>အချိန်</th>
              <th>ဆိုင် / အကောင့်</th>
              <th>စစ်ဆေးတွေ့ရှိချက်</th>
              <th>Risk Score</th>
              <th>AI Action</th>
            </tr>
          </thead>
          <tbody id="securityTableBody">
            <tr>
              <td>14:20</td>
              <td>Yangon Tech Supply</td>
              <td>ပုံမှန်ထက် ၁၀ ဆ များသော Guest Order စမ်းသပ်မှု</td>
              <td><span class="status-tag status-risk">88 / 100</span></td>
              <td>Auto-Held for Review</td>
            </tr>
            <tr>
              <td>13:05</td>
              <td>Mandalay Agro Export</td>
              <td>KBZPay Webhook Signature စစ်ဆေးအောင်မြင်</td>
              <td><span class="status-tag status-ok">08 / 100</span></td>
              <td>Approved</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </main>

  <div id="toast" class="toast hidden"></div>

  <script>
    const state = {
      role: "SELLER",
      lang: "my",
      aiUsed: 24,
      aiLimit: 1000,
      fraudCount: 3,
      products: [
        { id: "P-101", title: "Industrial Packaging Film (Roll)", price: 45000, stock: 120 },
        { id: "P-102", title: "Commercial LED Floodlight 200W", price: 68000, stock: 65 },
        { id: "P-103", title: "Heavy Duty Pallet Stretch Wrap", price: 32000, stock: 210 }
      ],
      orders: [
        { id: "ORD-8801", customer: "ဒေါ်ခင်မာလာ (Facebook)", item: "Industrial Packaging Film x 5", total: 225000, pay: "KBZPay", status: "Confirmed" }
      ]
    };

    const i18n = {
      my: {
        tabMiniSite: "Mini Website (ဝယ်ယူရန်)",
        tabSeller: "Seller Center (ဆိုင်စီမံရန်)",
        tabAthena: "Athena AI & RFQ",
        tabAdmin: "Owner Security & AI",
        guestTitle: "⚡ Social Link Guest Checkout (Register လုပ်စရာမလို)",
        guestSub: "Facebook, TikTok, Instagram Link မှ လာသော ဖောက်သည်များ တိုက်ရိုက် မှာယူနိုင်ပါသည်။",
        placeOrderBtn: "အော်ဒါတင်မည် (Place Guest Order)"
      },
      en: {
        tabMiniSite: "Mini Website (Storefront)",
        tabSeller: "Seller Center",
        tabAthena: "Athena AI & RFQ",
        tabAdmin: "Owner Security & AI",
        guestTitle: "⚡ Social Link Guest Checkout (No Registration Required)",
        guestSub: "Customers from Facebook, TikTok, or Instagram links can order directly.",
        placeOrderBtn: "Place Guest Order"
      },
      zh: {
        tabMiniSite: "迷你网站（买家商店）",
        tabSeller: "卖家中心",
        tabAthena: "Athena AI 与询盘",
        tabAdmin: "平台安全与 AI 监控",
        guestTitle: "⚡ 社交链接访客直接下单（无需注册）",
        guestSub: "来自 Facebook、TikTok、Instagram 链接的客户可直接下单。",
        placeOrderBtn: "立即提交订单"
      },
      th: {
        tabMiniSite: "มินิเว็บไซต์ร้านค้า",
        tabSeller: "ศูนย์ผู้ขาย (Seller Center)",
        tabAthena: "Athena AI & RFQ",
        tabAdmin: "ความปลอดภัยเจ้าของแพลตฟอร์ม",
        guestTitle: "⚡ สั่งซื้อผ่านลิงก์โซเชียลโดยไม่ต้องสมัครสมาชิก",
        guestSub: "ลูกค้าจาก Facebook, TikTok, Instagram สามารถสั่งซื้อได้ทันที",
        placeOrderBtn: "ยืนยันการสั่งซื้อ"
      }
    };

    function switchTab(tabId, btn) {
      ["minisite", "seller", "athena", "admin"].forEach(id => {
        document.getElementById("tab-" + id).classList.add("hidden");
      });
      document.getElementById("tab-" + tabId).classList.remove("hidden");
      document.querySelectorAll(".nav-tabs .tab-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }

    function toggleRole() {
      state.role = state.role === "SELLER" ? "BUYER" : "SELLER";
      document.getElementById("roleBadge").textContent = state.role + " MODE";
      document.getElementById("roleSwitchBtn").textContent = state.role === "SELLER" ? "Switch to Buyer" : "Switch to Seller";
      showToast("အကောင့် Role ကို " + state.role + " သို့ ပြောင်းလဲလိုက်ပါပြီ");
    }

    function changeLang(lang) {
      state.lang = lang;
      const dict = i18n[lang];
      document.querySelectorAll("[data-i18n]").forEach(el => {
        const key = el.getAttribute("data-i18n");
        if (dict[key]) el.textContent = dict[key];
      });
      showToast("Language switched to " + lang.toUpperCase());
    }

    function updateBranding() {
      const name = document.getElementById("editShopName").value || "Myanmar B2B Hub";
      const color = document.getElementById("editBrandColor").value;
      const vis = document.getElementById("editVisibility").value;
      document.documentElement.style.setProperty("--primary", color);
      document.getElementById("displayShopName").textContent = name;
      document.getElementById("shopLogoText").textContent = name.slice(0, 3).toUpperCase();
      document.getElementById("visibilityLabel").textContent = "Visibility: " + vis;
    }

    function renderProducts() {
      const grid = document.getElementById("productGrid");
      const select = document.getElementById("orderProductSelect");
      grid.innerHTML = "";
      select.innerHTML = "";

      state.products.forEach(p => {
        grid.innerHTML += `
          <div class="product-card">
            <div>
              <div class="muted">${p.id} • Stock: ${p.stock}</div>
              <h4 style="margin:6px 0;">${p.title}</h4>
            </div>
            <div style="display:flex;justify-content:space-between;align-items:center;">
              <span class="price">${p.price.toLocaleString()} MMK</span>
              <button class="btn btn-secondary" onclick="quickSelect('${p.id}')">ရွေးချယ်မည်</button>
            </div>
          </div>
        `;
        select.innerHTML += `<option value="${p.id}">${p.title} (${p.price.toLocaleString()} MMK)</option>`;
      });
    }

    function quickSelect(id) {
      document.getElementById("orderProductSelect").value = id;
      document.getElementById("guestName").focus();
      showToast("အောက်ပါ Guest Checkout ဖောင်တွင် အချက်အလက်ဖြည့်ပြီး မှာယူနိုင်ပါပြီ");
    }

    function submitGuestOrder(e) {
      e.preventDefault();
      const prodId = document.getElementById("orderProductSelect").value;
      const qty = Number(document.getElementById("orderQty").value);
      const channel = document.getElementById("orderChannel").value;
      const name = document.getElementById("guestName").value;
      const phone = document.getElementById("guestPhone").value;
      const pay = document.getElementById("paymentMethod").value;

      const prod = state.products.find(p => p.id === prodId);
      if (!prod || prod.stock < qty) {
        showToast("လက်ကျန် Stock မလုံလောက်ပါ!");
        return;
      }

      prod.stock -= qty;
      const total = prod.price * qty;
      const isHighRisk = total >= 5000000;

      state.orders.unshift({
        id: "ORD-" + Math.floor(1000 + Math.random() * 9000),
        customer: `${name} (${channel} · ${phone})`,
        item: `${prod.title} x ${qty}`,
        total,
        pay,
        status: isHighRisk ? "Held (AI Review)" : "Paid via Webhook"
      });

      if (isHighRisk) {
        state.fraudCount += 1;
        document.getElementById("adminFraudCount").textContent = state.fraudCount;
        document.getElementById("securityTableBody").innerHTML = `
          <tr>
            <td>ယခုလေးတင်</td>
            <td>${name} (${channel})</td>
            <td>ပမာဏကြီးမားသော Guest Order (${total.toLocaleString()} MMK)</td>
            <td><span class="status-tag status-risk">84 / 100</span></td>
            <td>AI Flagged</td>
          </tr>
        ` + document.getElementById("securityTableBody").innerHTML;
      }

      renderProducts();
      renderOrders();
      document.getElementById("guestName").value = "";
      document.getElementById("guestPhone").value = "";
      showToast("✅ Guest Order အောင်မြင်စွာ တင်ပြီးပါပြီ! Seller Center တွင် စစ်ဆေးနိုင်ပါသည်။");
    }

    function addProduct(e) {
      e.preventDefault();
      const title = document.getElementById("newProdTitle").value;
      const price = Number(document.getElementById("newProdPrice").value);
      const stock = Number(document.getElementById("newProdStock").value);

      state.products.unshift({
        id: "P-" + Math.floor(104 + Math.random() * 890),
        title,
        price,
        stock
      });

      renderProducts();
      document.getElementById("newProdTitle").value = "";
      document.getElementById("newProdPrice").value = "";
      showToast("ကုန်ပစ္စည်းအသစ် ထည့်သွင်းပြီးပါပြီ");
    }

    function renderOrders() {
      const tbody = document.getElementById("ordersTableBody");
      tbody.innerHTML = state.orders.map(o => `
        <tr>
          <td><strong>${o.id}</strong></td>
          <td>${o.customer}</td>
          <td>${o.item}</td>
          <td>${o.total.toLocaleString()}</td>
          <td>${o.pay}</td>
          <td><span class="status-tag ${o.status.includes('Held') ? 'status-risk' : 'status-ok'}">${o.status}</span></td>
        </tr>
      `).join("");
    }

    function sendAiMessage() {
      const input = document.getElementById("aiInput");
      const text = input.value.trim();
      if (!text) return;

      if (state.aiUsed >= state.aiLimit) {
        showToast("လစဉ် Athena AI Quota ပြည့်သွားပါပြီ");
        return;
      }

      state.aiUsed += 1;
      document.getElementById("aiQuotaBadge").textContent = `Quota: ${state.aiUsed} / ${state.aiLimit}`;
      document.getElementById("adminAiTotal").textContent = (18420 + state.aiUsed - 24).toLocaleString();

      const box = document.getElementById("aiChatBox");
      box.innerHTML += `<div class="msg-user">${text}</div>`;
      const summary = state.products.map(p => `${p.title} (${p.stock} ခု)`).join(", ");
      box.innerHTML += `<div class="msg-ai"><strong>Athena AI:</strong> လက်ရှိဆိုင်တွင် ${summary} ကျန်ရှိပြီး စုစုပေါင်း အော်ဒါ ${state.orders.length} ခု လက်ခံရရှိထားပါသည်။</div>`;
      box.scrollTop = box.scrollHeight;
      input.value = "";
    }

    function sendRfqReply() {
      const input = document.getElementById("rfqReplyInput");
      const text = input.value.trim();
      if (!text) return;

      const box = document.getElementById("rfqBox");
      box.innerHTML += `
        <div class="msg-user">
          ${text}<br/>
          <span style="font-size:11px;opacity:0.9;">[Auto-Translated ZH]: 您好，我们有现货，欢迎下单。</span>
        </div>
      `;
      box.scrollTop = box.scrollHeight;
      input.value = "";
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.remove("hidden");
      setTimeout(() => t.classList.add("hidden"), 3200);
    }

    renderProducts();
    renderOrders();
  </script>
</body>
</html>
