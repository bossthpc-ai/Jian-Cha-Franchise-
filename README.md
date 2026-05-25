[index.html.html](https://github.com/user-attachments/files/28211922/index.html.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JIANCHA — Franchise Application</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --forest: #1a472a;
    --forest-mid: #2d6a4f;
    --forest-light: #52b788;
    --cream: #faf7f2;
    --cream-dark: #f0ebe0;
    --gold: #b8956a;
    --gold-light: #d4b896;
    --ink: #1c1c1a;
    --ink-mid: #3d3d3a;
    --ink-muted: #888880;
    --ink-faint: #c5c5be;
    --white: #ffffff;
    --danger: #c0392b;
    --success: #27ae60;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--cream);
    color: var(--ink);
    min-height: 100vh;
    font-size: 15px;
    line-height: 1.6;
  }

  /* HERO HEADER */
  .hero {
    background: var(--forest);
    padding: 48px 40px 40px;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 300px; height: 300px;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,0.06);
  }
  .hero::after {
    content: '';
    position: absolute;
    bottom: -80px; left: -40px;
    width: 220px; height: 220px;
    border-radius: 50%;
    border: 1px solid rgba(255,255,255,0.04);
  }
  .hero-top {
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 28px;
  }
  .logo-mark {
    width: 44px; height: 44px;
    border: 1.5px solid rgba(255,255,255,0.3);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'Cormorant Garamond', serif;
    font-size: 18px;
    color: rgba(255,255,255,0.9);
    letter-spacing: 0.02em;
  }
  .brand-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 20px;
    font-weight: 400;
    color: rgba(255,255,255,0.9);
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  .hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(28px, 5vw, 42px);
    font-weight: 300;
    color: var(--white);
    line-height: 1.2;
    margin-bottom: 12px;
    letter-spacing: -0.01em;
  }
  .hero h1 em {
    font-style: italic;
    color: var(--gold-light);
  }
  .hero-sub {
    font-size: 14px;
    color: rgba(255,255,255,0.55);
    max-width: 480px;
    line-height: 1.65;
  }
  .hero-meta {
    display: flex;
    gap: 24px;
    margin-top: 28px;
    padding-top: 24px;
    border-top: 1px solid rgba(255,255,255,0.1);
    flex-wrap: wrap;
  }
  .meta-item {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    color: rgba(255,255,255,0.5);
  }
  .meta-item span {
    color: rgba(255,255,255,0.8);
    font-weight: 500;
  }
  .meta-dot {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--gold);
    flex-shrink: 0;
  }

  /* PROGRESS */
  .progress-bar {
    background: var(--cream-dark);
    height: 3px;
    position: relative;
  }
  .progress-fill {
    height: 100%;
    background: var(--forest-light);
    width: 33.33%;
    transition: width 0.4s ease;
  }
  .step-tabs {
    display: flex;
    background: var(--white);
    border-bottom: 1px solid var(--cream-dark);
  }
  .step-tab {
    flex: 1;
    padding: 14px 8px;
    text-align: center;
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--ink-faint);
    cursor: pointer;
    border: none;
    background: transparent;
    position: relative;
    transition: color 0.2s;
  }
  .step-tab.active {
    color: var(--forest);
  }
  .step-tab.done {
    color: var(--forest-light);
  }
  .step-tab.active::after {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 2px;
    background: var(--forest);
  }
  .step-num {
    display: inline-flex;
    align-items: center; justify-content: center;
    width: 18px; height: 18px;
    border-radius: 50%;
    border: 1.5px solid currentColor;
    font-size: 10px;
    margin-right: 6px;
    vertical-align: middle;
  }
  .step-tab.done .step-num {
    background: var(--forest-light);
    border-color: var(--forest-light);
    color: var(--white);
  }

  /* FORM BODY */
  .form-body {
    max-width: 640px;
    margin: 0 auto;
    padding: 32px 24px 48px;
  }

  /* PAGES */
  .form-page { display: none; animation: fadeIn 0.25s ease; }
  .form-page.active { display: block; }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

  .page-heading {
    margin-bottom: 28px;
    padding-bottom: 20px;
    border-bottom: 1px solid var(--cream-dark);
  }
  .page-heading h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 26px;
    font-weight: 400;
    color: var(--ink);
    margin-bottom: 6px;
  }
  .page-heading p {
    font-size: 13px;
    color: var(--ink-muted);
  }

  /* FIELDS */
  .field-group { margin-bottom: 22px; }
  .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  @media(max-width: 520px) { .field-row { grid-template-columns: 1fr; } }

  label {
    display: block;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: var(--ink-mid);
    margin-bottom: 7px;
  }
  .req {
    color: var(--gold);
    margin-left: 2px;
  }
  .field-hint {
    font-size: 11px;
    color: var(--ink-muted);
    margin-top: 5px;
    font-weight: 400;
    text-transform: none;
    letter-spacing: 0;
  }

  input[type="text"],
  input[type="email"],
  input[type="tel"],
  select,
  textarea {
    width: 100%;
    padding: 11px 14px;
    border: 1px solid var(--ink-faint);
    border-radius: 8px;
    background: var(--white);
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    color: var(--ink);
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    -webkit-appearance: none;
  }
  input::placeholder, textarea::placeholder { color: var(--ink-faint); }
  input:focus, select:focus, textarea:focus {
    border-color: var(--forest);
    box-shadow: 0 0 0 3px rgba(26,71,42,0.08);
  }
  textarea { resize: vertical; min-height: 90px; }
  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23888880' d='M6 8L1 3h10z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    padding-right: 36px;
    cursor: pointer;
  }

  /* PILL SELECTORS */
  .pill-group {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .pill {
    padding: 8px 16px;
    border: 1px solid var(--ink-faint);
    border-radius: 40px;
    font-size: 13px;
    font-weight: 400;
    color: var(--ink-mid);
    background: var(--white);
    cursor: pointer;
    transition: all 0.15s;
    user-select: none;
  }
  .pill:hover { border-color: var(--forest-mid); color: var(--forest-mid); }
  .pill.selected {
    background: var(--forest);
    border-color: var(--forest);
    color: var(--white);
    font-weight: 500;
  }

  /* CARD SELECTORS */
  .card-group {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
    gap: 10px;
  }
  .sel-card {
    border: 1px solid var(--ink-faint);
    border-radius: 12px;
    padding: 16px 14px;
    background: var(--white);
    cursor: pointer;
    transition: all 0.15s;
    text-align: left;
    user-select: none;
  }
  .sel-card:hover { border-color: var(--forest-mid); }
  .sel-card.selected {
    border-color: var(--forest);
    background: #f0f7f3;
  }
  .sel-card .card-icon {
    font-size: 22px;
    margin-bottom: 10px;
    display: block;
    line-height: 1;
  }
  .sel-card .card-title {
    font-size: 13px;
    font-weight: 500;
    color: var(--ink);
    margin-bottom: 3px;
    line-height: 1.3;
  }
  .sel-card .card-sub {
    font-size: 11px;
    color: var(--ink-muted);
    line-height: 1.4;
  }
  .sel-card.selected .card-title { color: var(--forest); }

  /* BUDGET SLIDER */
  .budget-display {
    text-align: center;
    margin-bottom: 12px;
  }
  .budget-amount {
    font-family: 'Cormorant Garamond', serif;
    font-size: 32px;
    font-weight: 400;
    color: var(--forest);
    line-height: 1;
  }
  .budget-label { font-size: 12px; color: var(--ink-muted); margin-top: 4px; }
  input[type="range"] {
    -webkit-appearance: none;
    width: 100%;
    height: 4px;
    border-radius: 2px;
    background: linear-gradient(to right, var(--forest) 0%, var(--forest) var(--pct, 30%), var(--cream-dark) var(--pct, 30%), var(--cream-dark) 100%);
    border: none;
    box-shadow: none;
    outline: none;
    padding: 0;
  }
  input[type="range"]:focus { box-shadow: none; }
  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 20px; height: 20px;
    border-radius: 50%;
    background: var(--white);
    border: 2px solid var(--forest);
    cursor: pointer;
    box-shadow: 0 1px 4px rgba(0,0,0,0.12);
  }
  input[type="range"]::-moz-range-thumb {
    width: 20px; height: 20px;
    border-radius: 50%;
    background: var(--white);
    border: 2px solid var(--forest);
    cursor: pointer;
    box-shadow: 0 1px 4px rgba(0,0,0,0.12);
  }
  .range-labels {
    display: flex;
    justify-content: space-between;
    font-size: 11px;
    color: var(--ink-muted);
    margin-top: 6px;
  }

  /* SEMINAR CARDS */
  .seminar-card {
    border: 1px solid var(--ink-faint);
    border-radius: 12px;
    padding: 16px 18px;
    background: var(--white);
    cursor: pointer;
    transition: all 0.15s;
    display: flex;
    align-items: flex-start;
    gap: 14px;
    margin-bottom: 10px;
    user-select: none;
  }
  .seminar-card:hover { border-color: var(--forest-mid); }
  .seminar-card.selected { border-color: var(--forest); background: #f0f7f3; }
  .seminar-date {
    background: var(--forest);
    color: var(--white);
    border-radius: 8px;
    padding: 10px 12px;
    text-align: center;
    flex-shrink: 0;
    min-width: 52px;
  }
  .sem-day { font-family: 'Cormorant Garamond', serif; font-size: 24px; font-weight: 400; line-height: 1; }
  .sem-month { font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; opacity: 0.8; margin-top: 2px; }
  .seminar-info .sem-title { font-size: 14px; font-weight: 500; color: var(--ink); margin-bottom: 4px; }
  .seminar-info .sem-sub { font-size: 12px; color: var(--ink-muted); line-height: 1.5; }
  .sem-badge {
    display: inline-block;
    font-size: 10px;
    padding: 2px 8px;
    border-radius: 20px;
    background: #e8f5ee;
    color: var(--forest);
    font-weight: 500;
    margin-top: 6px;
  }

  /* DIVIDER */
  .section-divider {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 24px 0 18px;
  }
  .section-divider span {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--ink-muted);
    white-space: nowrap;
  }
  .section-divider::before, .section-divider::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--cream-dark);
  }

  /* CONTACT METHOD */
  .contact-opts {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }

  /* NAV BUTTONS */
  .form-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 36px;
    padding-top: 24px;
    border-top: 1px solid var(--cream-dark);
  }
  .btn-back {
    font-size: 13px;
    font-weight: 500;
    color: var(--ink-muted);
    background: transparent;
    border: none;
    cursor: pointer;
    padding: 10px 0;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: color 0.15s;
  }
  .btn-back:hover { color: var(--ink); }
  .btn-next, .btn-submit {
    padding: 12px 28px;
    background: var(--forest);
    color: var(--white);
    border: none;
    border-radius: 40px;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    letter-spacing: 0.02em;
    transition: background 0.2s, transform 0.1s;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .btn-next:hover, .btn-submit:hover { background: var(--forest-mid); }
  .btn-next:active, .btn-submit:active { transform: scale(0.98); }
  .btn-submit { background: var(--gold); }
  .btn-submit:hover { background: var(--gold-light); }

  /* SUCCESS */
  .success-page {
    display: none;
    text-align: center;
    padding: 48px 24px;
    animation: fadeIn 0.4s ease;
  }
  .success-page.active { display: block; }
  .success-icon {
    width: 72px; height: 72px;
    border-radius: 50%;
    background: #e8f5ee;
    margin: 0 auto 24px;
    display: flex; align-items: center; justify-content: center;
    font-size: 32px;
  }
  .success-page h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 32px;
    font-weight: 300;
    color: var(--ink);
    margin-bottom: 12px;
  }
  .success-page p { font-size: 14px; color: var(--ink-muted); max-width: 380px; margin: 0 auto 24px; line-height: 1.7; }
  .success-contact {
    display: inline-flex;
    flex-direction: column;
    gap: 8px;
    background: var(--white);
    border: 1px solid var(--cream-dark);
    border-radius: 12px;
    padding: 18px 24px;
    text-align: left;
    margin-top: 8px;
  }
  .success-contact .sc-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.06em; color: var(--ink-muted); font-weight: 500; margin-bottom: 4px; }
  .success-contact .sc-val { font-size: 14px; color: var(--ink); font-weight: 500; }

  /* VALIDATION */
  .field-error { border-color: var(--danger) !important; }
  .error-msg { font-size: 11px; color: var(--danger); margin-top: 5px; display: none; }
  .error-msg.show { display: block; }
</style>
</head>
<body>

<div class="hero">
  <div class="hero-top">
    <div class="logo-mark">JC</div>
    <div class="brand-name">Jian Cha Tea</div>
  </div>
  <h1>Franchise <em>Application</em><br>Form</h1>
  <p class="hero-sub">Thailand's fastest-growing premium fruit tea brand. Complete this short application and our team will be in touch within one business day.</p>
  <div class="hero-meta">
    <div class="meta-item"><div class="meta-dot"></div> <span>3 minutes</span> to complete</div>
    <div class="meta-item"><div class="meta-dot"></div> <span>3 steps</span> only</div>
    <div class="meta-item"><div class="meta-dot"></div> Response within <span>1 business day</span></div>
  </div>
</div>

<div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>

<div class="step-tabs">
  <button class="step-tab active" id="tab1" onclick="goToPage(1)">
    <span class="step-num" id="sn1">1</span>Your details
  </button>
  <button class="step-tab" id="tab2" onclick="goToPage(2)">
    <span class="step-num" id="sn2">2</span>Investment plan
  </button>
  <button class="step-tab" id="tab3" onclick="goToPage(3)">
    <span class="step-num" id="sn3">3</span>Background
  </button>
</div>

<div class="form-body">

  <!-- PAGE 1: PERSONAL DETAILS -->
  <div class="form-page active" id="page1">
    <div class="page-heading">
      <h2>Your details</h2>
      <p>ข้อมูลส่วนตัว · How should we reach you?</p>
    </div>

    <div class="field-row">
      <div class="field-group">
        <label>First name <span class="req">*</span></label>
        <input type="text" id="firstName" placeholder="Somchai" />
        <div class="error-msg" id="err-firstName">Please enter your first name</div>
      </div>
      <div class="field-group">
        <label>Last name <span class="req">*</span></label>
        <input type="text" id="lastName" placeholder="Srisuk" />
        <div class="error-msg" id="err-lastName">Please enter your last name</div>
      </div>
    </div>

    <div class="field-group">
      <label>Email address <span class="req">*</span></label>
      <input type="email" id="email" placeholder="somchai@example.com" />
      <div class="error-msg" id="err-email">Please enter a valid email address</div>
    </div>

    <div class="field-row">
      <div class="field-group">
        <label>Phone number <span class="req">*</span></label>
        <input type="tel" id="phone" placeholder="+66 8X-XXXX-XXXX" />
        <div class="field-hint">Include country code for international</div>
        <div class="error-msg" id="err-phone">Please enter your phone number</div>
      </div>
      <div class="field-group">
        <label>LINE ID <span class="req">*</span></label>
        <input type="text" id="lineId" placeholder="@your_line_id" />
        <div class="field-hint">Primary contact in Thailand</div>
        <div class="error-msg" id="err-lineId">LINE ID is required for quick follow-up</div>
      </div>
    </div>

    <div class="section-divider"><span>Location · ที่อยู่</span></div>

    <div class="field-row">
      <div class="field-group">
        <label>City / Province <span class="req">*</span></label>
        <select id="city">
          <option value="" disabled selected>Select city or province</option>
          <optgroup label="Bangkok & Vicinity">
            <option>Bangkok (Central)</option>
            <option>Bangkok (Suburban)</option>
            <option>Nonthaburi</option>
            <option>Samut Prakan</option>
            <option>Pathum Thani</option>
          </optgroup>
          <optgroup label="Major Cities">
            <option>Chiang Mai</option>
            <option>Chiang Rai</option>
            <option>Phuket</option>
            <option>Pattaya / Chonburi</option>
            <option>Khon Kaen</option>
            <option>Udon Thani</option>
            <option>Nakhon Ratchasima</option>
            <option>Hat Yai / Songkhla</option>
          </optgroup>
          <optgroup label="International">
            <option>Outside Thailand</option>
          </optgroup>
        </select>
        <div class="error-msg" id="err-city">Please select your city</div>
      </div>
      <div class="field-group">
        <label>Country <span class="req">*</span></label>
        <select id="country">
          <option value="Thailand" selected>Thailand 🇹🇭</option>
          <option value="Singapore">Singapore 🇸🇬</option>
          <option value="Malaysia">Malaysia 🇲🇾</option>
          <option value="Japan">Japan 🇯🇵</option>
          <option value="China">China 🇨🇳</option>
          <option value="USA">United States 🇺🇸</option>
          <option value="Australia">Australia 🇦🇺</option>
          <option value="Other">Other</option>
        </select>
      </div>
    </div>

    <div class="section-divider"><span>Preferred contact method</span></div>

    <div class="field-group">
      <label>How do you prefer we reach you? <span class="req">*</span></label>
      <div class="pill-group contact-opts" id="contactMethod">
        <div class="pill" data-group="contactMethod" onclick="selectPill(this)">LINE</div>
        <div class="pill" data-group="contactMethod" onclick="selectPill(this)">WhatsApp</div>
        <div class="pill" data-group="contactMethod" onclick="selectPill(this)">Phone call</div>
        <div class="pill" data-group="contactMethod" onclick="selectPill(this)">Email</div>
      </div>
      <div class="error-msg" id="err-contactMethod">Please select a contact method</div>
    </div>

    <div class="form-nav">
      <span></span>
      <button class="btn-next" onclick="nextPage(1)">
        Next: Investment plan
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>
  </div>

  <!-- PAGE 2: INVESTMENT PLAN -->
  <div class="form-page" id="page2">
    <div class="page-heading">
      <h2>Investment plan</h2>
      <p>แผนการลงทุน · Tell us about your plans and timeline</p>
    </div>

    <div class="field-group">
      <label>Preferred franchise location <span class="req">*</span></label>
      <select id="prefLocation">
        <option value="" disabled selected>Select your preferred area</option>
        <optgroup label="Bangkok — Premium Malls">
          <option>CentralWorld</option>
          <option>Siam Paragon</option>
          <option>ICONSIAM</option>
          <option>Central Rama 9 (MRT Rama 9)</option>
          <option>One Bangkok</option>
          <option>Mega Bangna</option>
          <option>The PARQ</option>
          <option>Other Bangkok premium mall</option>
        </optgroup>
        <optgroup label="Bangkok — Community Areas">
          <option>Bangkok community / neighborhood</option>
        </optgroup>
        <optgroup label="Upcountry">
          <option>Chiang Mai</option>
          <option>Phuket</option>
          <option>Pattaya / Chonburi</option>
          <option>Khon Kaen</option>
          <option>Other upcountry</option>
        </optgroup>
        <optgroup label="International">
          <option>International — specify in notes</option>
        </optgroup>
        <option>Open to recommendation</option>
      </select>
      <div class="field-hint">Don't see your preferred spot? Note it below</div>
      <div class="error-msg" id="err-prefLocation">Please select a preferred location</div>
    </div>

    <div class="field-group">
      <label>Do you already have a specific site secured?</label>
      <div class="pill-group" id="hasSite">
        <div class="pill" data-group="hasSite" onclick="selectPill(this)">Yes — site confirmed</div>
        <div class="pill" data-group="hasSite" onclick="selectPill(this)">Scouting options</div>
        <div class="pill" data-group="hasSite" onclick="selectPill(this)">Not yet</div>
      </div>
    </div>

    <div class="field-group">
      <label>Investment budget <span class="req">*</span></label>
      <div class="budget-display">
        <div class="budget-amount" id="budgetDisplay">฿ 4,000,000</div>
        <div class="budget-label">Thai Baht — approximate budget</div>
      </div>
      <input type="range" id="budgetSlider" min="1" max="5" step="1" value="2"
        oninput="updateBudget(this.value)" style="--pct:30%" />
      <div class="range-labels">
        <span>Under ฿2M</span>
        <span>฿2–4M</span>
        <span>฿4–7M</span>
        <span>฿7–10M</span>
        <span>฿10M+</span>
      </div>
      <div class="error-msg" id="err-budget">Please select a budget range</div>
    </div>

    <div class="field-group">
      <label>Investment readiness timeline <span class="req">*</span></label>
      <div class="pill-group" id="timeline">
        <div class="pill" data-group="timeline" onclick="selectPill(this)">Within 3 months</div>
        <div class="pill" data-group="timeline" onclick="selectPill(this)">3–6 months</div>
        <div class="pill" data-group="timeline" onclick="selectPill(this)">6–9 months</div>
        <div class="pill" data-group="timeline" onclick="selectPill(this)">9–12 months</div>
        <div class="pill" data-group="timeline" onclick="selectPill(this)">Exploring for now</div>
      </div>
      <div class="error-msg" id="err-timeline">Please select your timeline</div>
    </div>

    <div class="field-group">
      <label>Additional notes about your location or plans</label>
      <textarea id="locationNotes" placeholder="e.g. I have a specific mall space in mind near On Nut BTS, approximately 30 sqm..."></textarea>
    </div>

    <div class="form-nav">
      <button class="btn-back" onclick="goToPage(1)">
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M12 7H2M6 11l-4-4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
        Back
      </button>
      <button class="btn-next" onclick="nextPage(2)">
        Next: Background
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>
  </div>

  <!-- PAGE 3: BACKGROUND + SEMINAR -->
  <div class="form-page" id="page3">
    <div class="page-heading">
      <h2>About you</h2>
      <p>ข้อมูลเพิ่มเติม · Help us personalise your consultation</p>
    </div>

    <div class="field-group">
      <label>Which best describes you? <span class="req">*</span></label>
      <div class="card-group" id="profileType">
        <div class="sel-card" data-group="profileType" onclick="selectCard(this)" data-value="Employed professional">
          <span class="card-icon">💼</span>
          <div class="card-title">Employed professional</div>
          <div class="card-sub">Office, corporate, or specialist role</div>
        </div>
        <div class="sel-card" data-group="profileType" onclick="selectCard(this)" data-value="Business owner">
          <span class="card-icon">🏪</span>
          <div class="card-title">Business owner</div>
          <div class="card-sub">Running my own business</div>
        </div>
        <div class="sel-card" data-group="profileType" onclick="selectCard(this)" data-value="Current franchisee">
          <span class="card-icon">🔗</span>
          <div class="card-title">Current franchisee</div>
          <div class="card-sub">Already operating a franchise</div>
        </div>
        <div class="sel-card" data-group="profileType" onclick="selectCard(this)" data-value="Investor">
          <span class="card-icon">📈</span>
          <div class="card-title">Investor</div>
          <div class="card-sub">Deploying capital actively</div>
        </div>
      </div>
      <div class="error-msg" id="err-profileType">Please select one that fits you best</div>
    </div>

    <div class="field-group">
      <label>F&B / food business experience</label>
      <div class="pill-group" id="fbExp">
        <div class="pill" data-group="fbExp" onclick="selectPill(this)">No experience</div>
        <div class="pill" data-group="fbExp" onclick="selectPill(this)">1–3 years</div>
        <div class="pill" data-group="fbExp" onclick="selectPill(this)">3–5 years</div>
        <div class="pill" data-group="fbExp" onclick="selectPill(this)">5+ years</div>
      </div>
    </div>

    <div class="field-group">
      <label>How did you hear about JIANCHA? <span class="req">*</span></label>
      <div class="pill-group" id="hearAbout">
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Social media</div>
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Website</div>
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Friend / family</div>
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Advertisement</div>
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Franchise exhibition</div>
        <div class="pill" data-group="hearAbout" onclick="selectPill(this, true)">Visited a branch</div>
      </div>
      <div class="error-msg" id="err-hearAbout">Please select at least one</div>
    </div>

    <div class="section-divider"><span>Free seminar · งานสัมมนา</span></div>

    <div class="field-group">
      <label>Join our free franchise briefing</label>
      <p style="font-size:13px; color:var(--ink-muted); margin-bottom:14px; line-height:1.6;">Meet the founders, see live P&L projections, and get all your questions answered. Held at Groove CentralWorld, Bangkok — free to attend, no obligation.</p>

      <div class="seminar-card" data-group="seminar" onclick="selectSeminar(this)" data-value="14 June">
        <div class="seminar-date">
          <div class="sem-day">14</div>
          <div class="sem-month">June</div>
        </div>
        <div class="seminar-info">
          <div class="sem-title">Saturday · 1:30 – 3:00 PM</div>
          <div class="sem-sub">Groove CentralWorld, Bangkok<br>Presented in Thai & English</div>
          <span class="sem-badge">Limited seats</span>
        </div>
      </div>

      <div class="seminar-card" data-group="seminar" onclick="selectSeminar(this)" data-value="17 June">
        <div class="seminar-date">
          <div class="sem-day">17</div>
          <div class="sem-month">June</div>
        </div>
        <div class="seminar-info">
          <div class="sem-title">Tuesday · 1:30 – 3:00 PM</div>
          <div class="sem-sub">Groove CentralWorld, Bangkok<br>Presented in Thai & English</div>
          <span class="sem-badge">Limited seats</span>
        </div>
      </div>

      <div class="seminar-card" data-group="seminar" onclick="selectSeminar(this)" data-value="Cannot attend">
        <div class="seminar-date" style="background:var(--cream-dark);">
          <div class="sem-day" style="color:var(--ink-muted); font-size:18px; margin-top:4px;">—</div>
        </div>
        <div class="seminar-info">
          <div class="sem-title" style="color:var(--ink-muted);">Cannot attend either date</div>
          <div class="sem-sub">Our team will arrange a private online briefing for you</div>
        </div>
      </div>
    </div>

    <div class="field-group">
      <label>Anything else you'd like us to know?</label>
      <textarea id="extraNotes" placeholder="Questions, specific interests, a specific mall you have in mind, or anything that helps us prepare for our conversation..."></textarea>
    </div>

    <div class="form-nav">
      <button class="btn-back" onclick="goToPage(2)">
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M12 7H2M6 11l-4-4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
        Back
      </button>
      <button class="btn-submit" onclick="submitForm()">
        Submit application
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M2 7h10M8 3l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>
  </div>

  <!-- SUCCESS -->
  <div class="success-page" id="successPage">
    <div class="success-icon">🍵</div>
    <h2>Application received</h2>
    <p>Thank you for your interest in JIANCHA. Our franchise team will review your application and be in touch within <strong>one business day</strong> via your preferred contact method.</p>
    <div class="success-contact">
      <div class="sc-label">In the meantime, reach us directly</div>
      <div class="sc-val">🇹🇭 Thailand: +66 089-925-9147</div>
      <div class="sc-val">🌏 International: +66 082-992-5629</div>
      <div class="sc-val" style="font-size:12px; color:var(--ink-muted); font-weight:400;">Mon–Sat 9am–7pm · Sun 10am–7pm</div>
    </div>
  </div>

</div>

<script>
let currentPage = 1;
const budgetLabels = ['Under ฿2,000,000', '฿2,000,000 – ฿4,000,000', '฿4,000,001 – ฿7,000,000', '฿7,000,001 – ฿10,000,000', 'Above ฿10,000,000'];
const budgetPcts = ['0%','25%','50%','75%','100%'];

function updateBudget(val) {
  document.getElementById('budgetDisplay').textContent = budgetLabels[val - 1];
  const pct = ((val - 1) / 4 * 100).toFixed(0) + '%';
  document.getElementById('budgetSlider').style.setProperty('--pct', pct);
}

function selectPill(el, multi) {
  const group = el.dataset.group;
  if (!multi) {
    document.querySelectorAll('.pill[data-group="' + group + '"]').forEach(p => p.classList.remove('selected'));
  }
  el.classList.toggle('selected');
}

function selectCard(el) {
  const group = el.dataset.group;
  document.querySelectorAll('.sel-card[data-group="' + group + '"]').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}

let selectedSeminar = null;
function selectSeminar(el) {
  document.querySelectorAll('.seminar-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  selectedSeminar = el.dataset.value;
}

function goToPage(n) {
  if (n > currentPage) return;
  showPage(n);
}

function showPage(n) {
  document.querySelectorAll('.form-page').forEach(p => p.classList.remove('active'));
  document.getElementById('page' + n).classList.add('active');
  document.querySelectorAll('.step-tab').forEach((t, i) => {
    t.classList.remove('active', 'done');
    if (i + 1 === n) t.classList.add('active');
    else if (i + 1 < n) t.classList.add('done');
  });
  const fills = ['33.33%', '66.66%', '100%'];
  document.getElementById('progressFill').style.width = fills[n - 1];
  currentPage = n;
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function showErr(id, show) {
  const el = document.getElementById('err-' + id);
  const input = document.getElementById(id);
  if (!el) return;
  if (show) {
    el.classList.add('show');
    if (input) input.classList.add('field-error');
  } else {
    el.classList.remove('show');
    if (input) input.classList.remove('field-error');
  }
}

function val(id) { const el = document.getElementById(id); return el ? el.value.trim() : ''; }
function hasPill(group) { return !!document.querySelector('.pill[data-group="' + group + '"].selected'); }
function hasCard(group) { return !!document.querySelector('.sel-card[data-group="' + group + '"].selected'); }

function nextPage(from) {
  let ok = true;
  if (from === 1) {
    if (!val('firstName')) { showErr('firstName', true); ok = false; } else showErr('firstName', false);
    if (!val('lastName')) { showErr('lastName', true); ok = false; } else showErr('lastName', false);
    if (!val('email') || !val('email').includes('@')) { showErr('email', true); ok = false; } else showErr('email', false);
    if (!val('phone')) { showErr('phone', true); ok = false; } else showErr('phone', false);
    if (!val('lineId')) { showErr('lineId', true); ok = false; } else showErr('lineId', false);
    if (!val('city')) { showErr('city', true); ok = false; } else showErr('city', false);
    if (!hasPill('contactMethod')) { showErr('contactMethod', true); ok = false; } else showErr('contactMethod', false);
  }
  if (from === 2) {
    if (!val('prefLocation')) { showErr('prefLocation', true); ok = false; } else showErr('prefLocation', false);
    if (!hasPill('timeline')) { showErr('timeline', true); ok = false; } else showErr('timeline', false);
  }
  if (ok) showPage(from + 1);
  else window.scrollTo({ top: 0, behavior: 'smooth' });
}

function submitForm() {
  let ok = true;
  if (!hasCard('profileType')) { showErr('profileType', true); ok = false; } else showErr('profileType', false);
  if (!hasPill('hearAbout')) { showErr('hearAbout', true); ok = false; } else showErr('hearAbout', false);
  if (!ok) return;
  document.querySelectorAll('.form-page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.step-tab').forEach(t => { t.classList.remove('active'); t.classList.add('done'); });
  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('successPage').classList.add('active');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

updateBudget(2);
</script>
</body>
</html>
