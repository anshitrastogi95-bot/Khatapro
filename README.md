[SmartLedger.html](https://github.com/user-attachments/files/29713515/SmartLedger.html)
<!doctype html> 
<html lang="en">
<head>
<meta charset="utf-8"/>
<title>SmartLedger — Pro Edition</title>
<meta name="viewport" content="width=device-width,initial-scale=1" />
<style>
  :root{
    --bg:#f6f7fb; --card:#fff; --ink:#1f2937; --muted:#6b7280; --accent:#0f62fe;
    --success:#0f9d58; --danger:#d32f2f; --line:#e6e9ee; --hover:rgba(2,6,23,.04);
    --selected: #eff6ff;
    --magic: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
    --bar-fill: #6366f1;
  }
  [data-theme="dark"]{
    --bg:#0b1220; --card:#0f1724; --ink:#e5e7eb; --muted:#9aa4b2; --accent:#6ea8ff;
    --line:#1f2a44; --hover:rgba(255,255,255,.04);
    --selected: #1e293b;
  }
  *{box-sizing:border-box}
  body{font-family:Inter,Segoe UI,Roboto,Arial,sans-serif; margin:0; background:var(--bg); color:var(--ink); height: 100vh; overflow: hidden; display: flex; flex-direction: column;}

  /* --- HEADER --- */
  header{border-bottom:1px solid var(--line); background:var(--card); flex-shrink: 0; z-index: 50;}
  .bar{width: 100%; padding: 12px 24px; display:grid; grid-template-columns: auto 1fr auto; align-items:center; gap: 20px;}
  .brand {cursor: pointer; display: flex; flex-direction: column;}
  .brand:hover { opacity: 0.8; }
  .brand h1{margin:0; font-size:22px; color:var(--accent); line-height: 1;}
  .brand .sub{font-size:11px; color:var(--muted); margin-top: 4px;}
  .center-slot{display:flex; justify-content:center; align-items:center;}
  #user-select{min-width:200px; padding:8px 10px; border-radius:8px; border:1px solid var(--line); background:var(--bg); color:inherit}
  .actions-slot {display: flex; align-items: center; gap: 12px; justify-content: flex-end;}

  /* --- MENU --- */
  .menu-wrapper { position: relative; }
  .avatar-btn{display:flex; align-items:center; gap:8px; padding:6px 10px; border-radius:999px; border:1px solid var(--line); background:var(--bg); cursor:pointer; color:inherit}
  .avatar{width:28px; height:28px; border-radius:50%; display:grid; place-items:center; background:rgba(15,98,254,.12)}
  .menu-panel{position:absolute; top:100%; right:0; margin-top: 8px; background:var(--card); border:1px solid var(--line); border-radius:12px; box-shadow:0 10px 28px rgba(2,6,23,.12); width:280px; padding:10px; z-index:60}
  .menu-title{font-size:11px; text-transform:uppercase; letter-spacing:.06em; color:var(--muted); margin:6px 8px}
  .menu-row{display:flex; gap:8px; align-items:center; padding:6px 8px; border-radius:8px; cursor:pointer}
  .menu-row:hover{background:var(--hover)}
  .menu-grid{display:grid; gap:8px}
  .divider{height:1px; background:var(--line); margin:8px 0}
  
  /* --- UI ELEMENTS --- */
  .btn{background:var(--accent); color:#fff; padding:8px 12px; border-radius:8px; border:0; cursor:pointer; font-weight:600}
  .btn.ghost{background:transparent; color:inherit; border:1px solid var(--line)}
  .chip{padding:6px 10px; border-radius:8px; border:1px solid var(--line); background:transparent; font:inherit; color:inherit; cursor:pointer}
  .btn-magic { background: var(--magic); color: white; border: none; font-weight: 700; }
  .btn-magic:hover { opacity: 0.9; }
  .wrap{width:100%; flex: 1; position: relative; overflow: hidden;}
  
  /* --- LEDGER VIEW --- */
  #ledger-view {height: 100%; overflow-y: auto; padding: 20px;}
  .ledger-container {max-width: 1200px; margin: 0 auto;}
  .layout{display:grid; grid-template-columns: 320px 1fr; gap:16px}
  .card{background:var(--card); border:1px solid var(--line); border-radius:10px; padding:12px}
  .tabs{display:flex; gap:8px; margin-bottom:8px}
  .tab{padding:6px 10px; border-radius:8px; cursor:pointer; border:1px solid var(--line); color:var(--muted); background:transparent}
  .tab.active{border-color:var(--accent); color:var(--accent); font-weight:700}
  .search{width:100%; padding:8px 10px; border-radius:8px; border:1px solid var(--line); margin-bottom:8px; background:transparent; color:inherit}
  .person{display:flex; justify-content:space-between; align-items:center; padding:8px; border-radius:8px; cursor:pointer}
  .person:hover{background:var(--hover)}
  .name{font-weight:700}
  .small{font-size:12px; color:var(--muted)}
  .balance{font-weight:800}
  .dm-top{display:flex; justify-content:space-between; align-items:center; margin-bottom:8px}
  .dm-meta{display:flex; flex-direction:column}
  .dm-window{height:480px; overflow:auto; padding:8px; border:1px dashed var(--line); border-radius:8px}
  .msg{display:flex; justify-content:space-between; align-items:center; gap:8px; padding:8px; border-radius:8px; margin-bottom:8px}
  .msg.debit{background:rgba(211,47,47,0.06); border-left:4px solid var(--danger); color:var(--danger)}
  .msg.credit{background:rgba(15,157,88,0.08); border-left:4px solid var(--success); color:var(--success)}
  .msg .meta{font-size:12px; color:var(--muted)}
  .entry-row{display:grid; grid-template-columns: 200px 1fr 160px 1fr 90px; gap:8px; align-items:center; margin-top:10px}
  select,input{padding:8px 10px; border-radius:8px; border:1px solid var(--line); background:transparent; color:inherit; font-size:14px}
  .row-2{display:flex; gap:8px; align-items:center}
  .footer{margin:30px auto; font-size:12px; text-align:center; color:var(--muted)}
  .hidden{display:none}
  .dm-action{background:transparent; border:1px solid var(--line); padding:8px 10px; border-radius:8px; cursor:pointer;}
  .sort-select{width:100%; padding:8px 10px; border-radius:8px; border:1px solid var(--line); background:transparent; color:inherit; margin-bottom:8px}

  /* --- CASHBOOK SPLIT --- */
  #cashbook-view {height: 100%; background: var(--card); display: grid; grid-template-columns: 400px 1fr 280px;}
  .cash-left-pane {border-right: 1px solid var(--line); display: flex; flex-direction: column; background: #f9fafb;}
  [data-theme="dark"] .cash-left-pane { background: #0f1724; }
  .detail-placeholder { flex:1; display:flex; align-items:center; justify-content:center; text-align:center; color:var(--muted); font-size:13px; padding:20px; }
  .detail-content { display:none; flex-direction:column; gap:12px; padding: 24px; }
  .detail-content.active { display:flex; }
  .detail-big-amount { font-size: 32px; font-weight: 800; margin-bottom: 10px; }
  .detail-row { display:flex; justify-content:space-between; border-bottom:1px solid var(--line); padding-bottom:12px; margin-bottom: 4px; }
  .detail-label { color:var(--muted); font-size:12px; text-transform: uppercase; letter-spacing: 0.5px; }
  .detail-val { font-weight:600; font-size: 15px; }
  .cash-right-pane {display: flex; flex-direction: column; height: 100%; position: relative; border-right: 1px solid var(--line);}
  .cash-future-pane {background: var(--bg); display: flex; flex-direction: column; padding: 16px; gap: 16px;}
  .feature-btn {width: 100%; padding: 14px; border-radius: 12px; border: 1px solid var(--line); background: var(--card); color: var(--ink); font-weight: 600; text-align: left; cursor: pointer; transition: all 0.2s; display: flex; align-items: center; gap: 10px; box-shadow: 0 1px 2px rgba(0,0,0,0.05);}
  .feature-btn:hover {transform: translateY(-2px); box-shadow: 0 4px 12px rgba(0,0,0,0.08); border-color: var(--accent);}
  .cash-header-bar {padding: 16px 24px; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; align-items: center; background: var(--card);}
  .cash-controls {padding: 12px 24px; border-bottom: 1px solid var(--line); display: flex; gap: 16px; align-items: center; background: var(--bg);}
  .daily-summary-bar {padding: 12px 24px; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; align-items: center; background: var(--card);}
  
  .cashbook-balance-value { font-size: 20px; font-weight: 900; letter-spacing: -0.5px; }

  .cash-list-area {flex: 1; overflow-y: auto; padding: 0;}
  .cash-item {padding: 14px 24px; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; align-items: center; cursor: pointer; transition: background 0.1s;}
  .cash-item:hover { filter: brightness(95%); }
  .cash-item.is-selected { background: var(--selected) !important; box-shadow: inset 3px 0 0 var(--accent); }
  .cash-item.debit { background:rgba(211,47,47,0.06); border-left:4px solid var(--danger); }
  .cash-item.credit { background:rgba(15,157,88,0.08); border-left:4px solid var(--success); }
  .text-danger { color: var(--danger); }
  .text-success { color: var(--success); }
  .cash-tag{ padding:2px 8px; border-radius:4px; border:1px solid var(--line); font-size:11px; background:var(--card); }
  .cash-footer-actions {padding: 16px 24px; border-top: 1px solid var(--line); background: var(--card); display: flex; gap: 12px;}
  .cash-add-btn{ flex:1; font-weight:700; font-size:15px; border-radius:8px; border:1px solid transparent; padding:12px 10px; cursor:pointer; }
  .cash-add-out{ background:#fee2e2; border-color:#fecaca; color:#b91c1c; }
  .cash-add-in{ background:#dcfce7; border-color:#bbf7d0; color:#15803d; }
  .view-screen{ width: 100%; height: 100%; transition:opacity .2s ease; }
  .hidden-view{ display: none !important; opacity:0; }

  /* Animation */
  @keyframes popIn { 0% { opacity: 0; transform: scale(0.95) translateY(10px); } 60% { opacity: 1; transform: scale(1.02) translateY(0); } 100% { transform: scale(1); } }
  .spicy-open { animation: popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
  
  /* Feature Pages */
  .feature-page {background: var(--bg); display: flex; flex-direction: column; align-items: center; justify-content: start; height: 100%; text-align: center; width: 100%;}
  .feature-header {width: 100%; padding: 16px 24px; display: flex; justify-content: space-between; align-items: center; background: var(--card); border-bottom: 1px solid var(--line);}

  /* Monthly & Yearly Grids */
  .month-grid {
      display: grid; grid-template-columns: repeat(5, 1fr); gap: 20px; width: 100%; max-width: 1000px; padding: 40px; margin: 0 auto;
  }
  .month-card, .year-card {
      background: var(--card); border: 1px solid var(--line); border-radius: 16px; padding: 30px 10px; 
      font-weight: 700; font-size: 18px; cursor: pointer; transition: all 0.2s ease; 
      box-shadow: 0 2px 5px rgba(0,0,0,0.05); display:flex; flex-direction: column; 
      align-items:center; justify-content:center; position: relative; overflow: hidden;
  }
  .month-card:hover, .year-card:hover {transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.1); border-color: var(--accent); color: var(--accent);}
  .month-card.has-data::after, .year-card.has-data::after { content: ''; width: 6px; height: 6px; background: var(--accent); border-radius: 50%; position: absolute; bottom: 10px; }

  /* Detail Views */
  .monthly-detail-container {width: 100%; display: flex; flex-direction: column; height: 100%; padding: 0;}
  .graph-container {height: 240px; display: flex; align-items: flex-end; justify-content: space-around; padding: 20px 40px 0 40px; border-bottom: 1px solid var(--line); background: var(--card); width: 100%; position:relative;}
  .bar-wrapper {display: flex; flex-direction: column; align-items: center; flex: 1; height: 100%; justify-content: flex-end; position: relative; cursor: pointer;}
  .bar-wrapper:hover::after { content: ''; position: absolute; top: 0; bottom: 0; left: 50%; width: 1px; background: repeating-linear-gradient(to bottom, var(--ink) 0, var(--ink) 4px, transparent 4px, transparent 8px); opacity: 0.3; pointer-events: none; }
  .graph-bar {width: 24px; background: var(--bar-fill); border-radius: 4px 4px 0 0; transition: height 0.3s ease; min-height: 4px; position: relative;}
  .graph-bar.hollow { background: transparent; border: 2px solid var(--bar-fill); border-bottom: none; display: flex; align-items: flex-end; justify-content: center; overflow: hidden; }
  .bar-label-inside { font-size: 10px; color: var(--muted); margin-bottom: 4px; font-weight: 700; text-transform: uppercase; }
  .bar-wrapper:hover .graph-tooltip {opacity: 1; transform: translateY(-5px) translateX(-50%);}
  .graph-tooltip {position: absolute; bottom: 100%; left: 50%; transform: translateX(-50%); background: var(--ink); color: var(--bg); padding: 6px 10px; border-radius: 6px; font-size: 12px; white-space: nowrap; opacity: 0; pointer-events: none; transition: all 0.2s; margin-bottom: 8px; z-index: 10; font-weight: 600; box-shadow: 0 4px 10px rgba(0,0,0,0.2);}

  .stats-row {display: flex; border-bottom: 1px solid var(--line); background: var(--bg); padding: 15px 40px; align-items: center; gap: 20px;}
  .stat-cell {flex: 1; padding: 0 10px; text-align: center; font-size: 14px; font-weight: 600; border-right: 1px solid var(--line);}
  .stat-cell:last-child { border-right: none; }
  .stat-select {border: 1px solid var(--line); background: var(--card); font-weight: 700; color: inherit; cursor: pointer; padding: 6px 10px; border-radius: 6px;}
  
  .monthly-list {flex: 1; overflow-y: auto; padding: 0; background: var(--card);}
  .monthly-item {display: flex; justify-content: space-between; padding: 16px 40px; border-bottom: 1px solid var(--line); font-size: 16px; align-items: center; cursor: pointer; transition: background 0.1s;}
  .monthly-item:hover { background: var(--hover); }
  .monthly-item:last-child { border-bottom: none; }
  .monthly-total-bar {padding: 20px 40px; font-size: 24px; font-weight: 800; text-align: right; background: var(--card); border-top: 2px solid var(--line); color: var(--ink);}

  /* Modals */
  #cash-modal-overlay, #day-detail-overlay, #port-modal-overlay { position:fixed; inset:0; background:rgba(0,0,0,0.5); z-index:100; display:flex; align-items:center; justify-content:center; backdrop-filter:blur(2px); }
  #cash-modal-overlay.hidden, #day-detail-overlay.hidden, #port-modal-overlay.hidden { display:none; }
  .modal-box { background:var(--card); width:90%; max-width:400px; padding:20px; border-radius:12px; box-shadow:0 20px 25px -5px rgba(0,0,0,0.1); }
  .modal-title { font-size:18px; font-weight:700; margin-bottom:16px; }
  .modal-field { margin-bottom:16px; }
  .modal-label { display:block; font-size:12px; color:var(--muted); margin-bottom:6px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px;}
  .modal-input-bold { font-weight:700; font-size:16px; width:100%; }
  .modal-input-note { font-size:14px; width:100%; color: var(--muted); }
  .radio-group { display:flex; gap:16px; }
  .radio-opt { display:flex; align-items:center; gap:6px; cursor:pointer; padding:8px 12px; border:1px solid var(--line); border-radius:8px; }
  
  #day-tx-list { max-height: 300px; overflow-y: auto; margin-top: 10px; border: 1px solid var(--line); border-radius: 8px; }
  .day-tx-item { padding: 10px; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; font-size: 14px; }
  .day-tx-item:last-child { border-bottom: none; }

  /* --- PORTFOLIO ANIMATIONS & TABS --- */
  .portfolio-container { width: 100%; max-width: 1000px; padding: 20px; margin: 0 auto; display: flex; flex-direction: column; flex: 1; overflow: hidden; }
  .port-tabs { display: flex; gap: 12px; border-bottom: 2px solid var(--line); padding-bottom: 8px; flex-shrink: 0; }
  .port-tab { flex: 1; padding: 14px; font-size: 15px; font-weight: 700; background: transparent; border: none; border-radius: 8px 8px 0 0; cursor: pointer; color: var(--muted); transition: all 0.3s ease; position: relative; overflow: hidden; }
  
  .port-tab::before { content: ''; position: absolute; bottom: 0; left: 0; width: 100%; height: 3px; transform: scaleX(0); transition: transform 0.3s ease; }
  .port-tab.active { color: var(--ink); }
  .port-tab.active::before { transform: scaleX(1); }
  
  .port-tab-inv:hover { background: linear-gradient(to top, rgba(15, 157, 88, 0.08), transparent); color: var(--success); }
  .port-tab-inv.active { color: var(--success); }
  .port-tab-inv.active::before { background: var(--success); }
  
  .port-tab-div:hover { background: linear-gradient(to top, rgba(15, 98, 254, 0.08), transparent); color: var(--accent); }
  .port-tab-div.active { color: var(--accent); }
  .port-tab-div.active::before { background: var(--accent); }
  
  .port-tab-sold:hover { background: linear-gradient(to top, rgba(211, 47, 47, 0.08), transparent); color: var(--danger); }
  .port-tab-sold.active { color: var(--danger); }
  .port-tab-sold.active::before { background: var(--danger); }

  .port-panel { display: none; height: 100%; flex-direction: column; flex: 1; overflow: hidden; width: 100%; }
  .port-panel.active { display: flex; animation: portPopIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards; }
  
  @keyframes portPopIn {
      0% { opacity: 0; transform: translateY(20px) scale(0.98); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
  }
  @keyframes rowFadeIn {
      from { opacity: 0; transform: translateX(-10px); }
      to { opacity: 1; transform: translateX(0); }
  }

  .port-card { background: var(--card); border: 1px solid var(--line); border-radius: 12px; display: flex; flex-direction: column; flex: 1; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.03); }
  .inv-card { border-top: 4px solid var(--success); }
  .div-card { border-top: 4px solid var(--accent); }
  .sold-card { border-top: 4px solid var(--danger); }
  
  .port-card-header { padding: 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--line); background: var(--bg); flex-shrink: 0; }
  .port-card-header h3 { margin: 0; font-size: 20px; }
  
  /* Spreadsheet Table Styling (Fix for scrolling) */
  .table-wrapper { flex: 1; overflow-y: auto; background: var(--card); }
  .spreadsheet-table { width: 100%; border-collapse: collapse; text-align: left; font-size: 14px; }
  .spreadsheet-table th { background: var(--bg); padding: 14px 20px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; border-bottom: 2px solid var(--line); position: sticky; top: 0; z-index: 10; }
  .spreadsheet-table td { padding: 14px 20px; border-bottom: 1px solid var(--line); transition: background 0.2s; cursor: pointer; }
  .spreadsheet-table tbody tr { animation: rowFadeIn 0.3s ease-out forwards; }
  .spreadsheet-table tbody tr:hover td { background: var(--hover); }
  
  .port-footer-total { padding: 20px; text-align: right; background: var(--bg); border-top: 2px solid var(--line); flex-shrink: 0; }

  @media(max-width:900px){
    .layout{grid-template-columns:1fr}
    #cashbook-view { grid-template-columns: 1fr; grid-template-rows: auto 1fr; }
    .cash-left-pane { display: none; }
    .cash-right-pane { border-right: none; }
    .cash-future-pane { display: none; }
    .cashbook-layout { display:flex; flex-direction:column-reverse; } 
    .bar { grid-template-columns: 1fr; gap: 10px; justify-items: center; }
    .actions-slot { justify-content: center; width: 100%; }
    .stats-row { flex-wrap: wrap; padding: 10px; }
    .stat-cell { border-right: none; min-width: 45%; }
    .graph-container { padding: 10px; height: 180px; }
    .monthly-item, .monthly-total-bar { padding: 10px 16px; }
    .month-grid { grid-template-columns: repeat(3, 1fr); }
    .spreadsheet-table th, .spreadsheet-table td { padding: 10px; font-size: 12px; }
  }
</style>
</head>
<body data-theme="light">

<div id="page-loader" class="hidden">
  <div class="loader-spinner"></div>
  <div class="loader-text" id="loader-msg">Loading...</div>
</div>

<div id="cash-modal-overlay" class="hidden">
  <div class="modal-box">
    <div class="modal-title" id="modal-title-text">Add Transaction</div>
    <div class="modal-field"><label class="modal-label">Date</label><input type="date" id="modal-date" class="cashfield-control" style="width:100%;"></div>
    <div class="modal-field"><label class="modal-label">Amount (₹)</label><input type="number" id="modal-amount" class="cashfield-control" style="width:100%; font-size:18px;" placeholder="0.00"></div>
    <div class="modal-field"><label class="modal-label">Title (Short Summary)</label><input type="text" id="modal-title" class="cashfield-control modal-input-bold" placeholder="E.g. Chai, Rent, Salary"></div>
    <div class="modal-field"><label class="modal-label">Note / Description (Optional)</label><input type="text" id="modal-note" class="cashfield-control modal-input-note" placeholder="Additional details..."></div>
    <div class="modal-field"><label class="modal-label">Payment Mode</label>
      <div class="radio-group">
        <label class="radio-opt"><input type="radio" name="modal-mode" value="inhand" checked><span>Cash</span></label>
        <label class="radio-opt"><input type="radio" name="modal-mode" value="online"><span>Online</span></label>
      </div>
    </div>
    <input type="hidden" id="modal-dir-hidden" value="in"><input type="hidden" id="modal-edit-id" value="">
    <div style="display:flex; gap:10px; margin-top:20px;">
      <button id="modal-cancel" class="btn ghost" style="flex:1">Cancel</button><button id="modal-save" class="btn" style="flex:1">Save Entry</button>
    </div>
  </div>
</div>

<div id="port-modal-overlay" class="hidden">
    <div class="modal-box">
      <div class="modal-title" id="port-modal-title">Add Asset</div>
      <input type="hidden" id="port-type-hidden">
      <input type="hidden" id="port-edit-id">
      
      <div class="modal-field"><label class="modal-label">Date</label><input type="date" id="port-date" class="cashfield-control" style="width:100%;"></div>
      <div class="modal-field"><label class="modal-label">Share Name</label><input type="text" id="port-share" class="cashfield-control modal-input-bold" style="width:100%;" placeholder="E.g. Reliance, Tata Motors"></div>
      
      <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div class="modal-field"><label class="modal-label" id="port-lbl1">Value 1</label><input type="number" id="port-val1" class="cashfield-control" style="width:100%;" placeholder="0"></div>
          <div class="modal-field" id="port-val2-container"><label class="modal-label" id="port-lbl2">Quantity</label><input type="number" id="port-val2" class="cashfield-control" style="width:100%;" placeholder="0"></div>
      </div>
      
      <div class="modal-field"><label class="modal-label" id="port-lbl-total">Total Value (₹)</label><input type="number" id="port-total" class="cashfield-control" style="width:100%; font-size:18px; font-weight:800;" placeholder="0.00" readonly></div>
      
      <div id="port-edit-actions" class="hidden" style="margin-top: 10px; text-align: right;">
          <button id="port-btn-delete" class="btn ghost" style="border-color:var(--danger); color:var(--danger); width:100%;">Delete this Entry</button>
      </div>
      
      <div style="display:flex; gap:10px; margin-top:20px;">
        <button id="port-modal-cancel" class="btn ghost" style="flex:1">Cancel</button><button id="port-modal-save" class="btn" style="flex:1">Confirm & Save</button>
      </div>
    </div>
</div>

<div id="day-detail-overlay" class="hidden">
    <div class="modal-box">
        <div class="modal-title" id="day-detail-title">Transactions</div>
        <div id="day-tx-list"></div>
        <div style="margin-top:16px; text-align:right"><button id="day-detail-close" class="btn">Close</button></div>
    </div>
</div>

<header>
  <div class="bar">
    <div class="brand" id="app-logo" title="Go Home"><h1>SmartLedger</h1><div class="sub">Pro Edition — Money-lending manager & Cashbook</div></div>
    <div class="center-slot"><select id="user-select" title="Profile"></select></div>
    <div class="actions-slot">
      <button id="open-cashbook" class="btn ghost">Cashbook</button>
      <div class="menu-wrapper">
          <button id="menu-btn" class="avatar-btn" aria-haspopup="true" aria-expanded="false" title="Menu"><div class="avatar">🙂</div><span class="small">Hi <span id="hello-name">User</span></span></button>
          <div id="menu-panel" class="menu-panel hidden" role="menu" aria-label="App menu">
            <div class="menu-title">Quick actions</div>
            <div class="menu-grid"><button id="add-user" class="chip">Add user</button><button id="delete-user" class="chip">Delete user</button></div>
            <div class="divider"></div>
            <div class="menu-title">Theme</div><div class="menu-row"><input type="checkbox" id="dark-toggle" /><label for="dark-toggle">Dark mode</label></div>
            <div class="divider"></div>
            <div class="menu-title">Data</div>
            <div class="menu-grid">
                <button id="export-all" class="chip">Export CSV</button>
                <button id="clear-all" class="chip" style="border-color:var(--danger); color:var(--danger)">Clear all</button>
            </div>
          </div>
      </div>
    </div>
  </div>
</header>

<main class="wrap">
    <div id="ledger-view" class="view-screen">
      <div class="ledger-container">
        <div class="layout">
          <aside class="card">
            <div class="tabs"><div id="tab-customers" class="tab active">Customers</div><div id="tab-suppliers" class="tab">Suppliers</div></div>
            <input id="search-input" class="search" placeholder="Search by name...">
            <select id="sort-select" class="sort-select" title="Sort people"><option value="name_asc">Name A → Z</option><option value="name_desc">Name Z → A</option><option value="last_updated">Last updated</option></select>
            <div style="display:flex; gap:8px; margin-bottom:8px" class="row-2"><input id="new-name" type="text" placeholder="New person name"><button id="add-person" class="btn">Add</button></div>
            <div id="person-list"></div>
            <div style="margin-top:10px" class="small">
                <div id="totals-customers">Total Customers Bakaya: ₹0.00</div>
                <div id="totals-suppliers">Total Suppliers Bakaya: ₹0.00</div>
                <div id="totals-investment">Total Investment (given to customers): ₹0.00</div>
                <div id="totals-debt">Total Debt (cash taken from suppliers): ₹0.00</div>
            </div>
          </aside>

          <section class="card">
            <div id="dm-instruction"><strong>Select a person to view their DM ledger.</strong></div>
            <div id="dm-panel" class="hidden">
              <div class="dm-top">
                <div class="dm-meta"><div id="dm-name" style="font-weight:800"></div><div id="dm-phone" class="small" style="display:none"></div><div class="small">Role: <span id="dm-role"></span> • Bakaya: <span id="dm-balance" class="balance">₹0</span></div></div>
                <div style="display:flex; gap:8px; align-items:center"><button id="dm-edit" class="dm-action">Edit</button><button id="dm-delete" class="dm-action" style="border-color:rgba(211,47,47,0.18); color:var(--danger)">Delete</button><button id="dm-export" class="btn ghost">Export Person CSV</button><button id="back-to-list" class="btn ghost">Back</button></div>
              </div>
              <div id="dm-window" class="dm-window"></div>
              <div class="entry-row"><select id="entry-type"></select><input id="entry-amount" type="number" placeholder="Amount"><input id="entry-date" type="date"><input id="entry-note" type="text" placeholder="Note"><button id="add-entry" class="btn">Add</button></div>
            </div>
          </section>
        </div>
        <div class="footer">SmartLedger © Built By Anshit — Offline data only</div>
      </div>
    </div>

    <div id="cashbook-view" class="view-screen hidden-view">
        
        <aside class="cash-left-pane">
          <div id="cash-detail-placeholder" class="detail-placeholder">Click a transaction from the list<br>to view details here.</div>
          <div id="cash-detail-content" class="detail-content">
             <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom: 20px;">
                <span class="small" style="text-transform:uppercase; letter-spacing:1px; font-weight:700;">Transaction Details</span>
                <button id="close-cash-detail" class="btn ghost" style="padding:4px 8px; font-size:12px;">Close</button>
             </div>
             <div class="detail-big-amount" id="cd-amount">₹0.00</div>
             <div class="detail-row"><span class="detail-label">Type</span><span class="detail-val" id="cd-type">IN</span></div>
             <div class="detail-row"><span class="detail-label">Date & Time</span><span class="detail-val" id="cd-date">--</span></div>
             <div class="detail-row"><span class="detail-label">Title</span><span class="detail-val" id="cd-title" style="font-weight:800;">--</span></div>
             <div class="detail-row"><span class="detail-label">Description</span><span class="detail-val" id="cd-note" style="color:var(--muted); font-size:13px; max-width: 60%; text-align: right;">--</span></div>
             <div class="detail-row"><span class="detail-label">Payment Mode</span><span class="detail-val" id="cd-mode">Cash</span></div>
             <div style="margin-top:auto; display:grid; gap:10px;"><button id="btn-edit-cash" class="btn ghost">Edit Entry</button><button id="btn-delete-cash" class="btn ghost" style="border-color:var(--danger); color:var(--danger)">Delete Entry</button></div>
          </div>
        </aside>

        <section class="cash-right-pane">
          <div class="cash-header-bar">
            <div><div style="font-weight:700; font-size:18px;">Cashbook</div><div class="small">Daily Cash & Online Tracker</div></div>
            <div style="display:flex; align-items:center; gap:12px;"><div class="cashbook-balance"><div class="cashbook-balance-label">Today's Balance</div><div id="cash-today-balance" class="cashbook-balance-value">₹0.00</div></div><button id="cashbook-back" class="btn ghost">Back</button></div>
          </div>
          <div class="cash-controls">
            <div style="display:flex; flex-direction:column;">
              <span class="cashfield-label">Date</span>
              <div style="display:flex; align-items:center; gap:4px;">
                 <button class="btn ghost" style="padding:4px 8px;" id="date-prev">←</button>
                 <input id="cashbook-date" type="date" class="cashfield-control">
                 <button class="btn ghost" style="padding:4px 8px;" id="date-next">→</button>
              </div>
            </div>
            <div style="display:flex; flex-direction:column;"><span class="cashfield-label">Filter Mode</span><select id="cashbook-mode" class="cashfield-control"><option value="all">All</option><option value="inhand">Cash</option><option value="online">Online</option></select></div>
          </div>
          
          <div class="daily-summary-bar">
              <div style="display:flex; flex-direction:column; gap:4px;">
                  <span class="cashfield-label" style="font-weight:700; color:var(--ink);">Daily Summary</span>
                  <span id="daily-summary-text" class="small" style="color:var(--muted); font-weight:600;"></span>
              </div>
              <div style="display:flex; align-items:center; gap:8px;">
                  <select id="summary-lang" class="cashfield-control" style="padding:4px; font-size:12px; border-radius:6px; background:var(--bg); border:1px solid var(--line);">
                      <option value="en-US">English</option>
                      <option value="hi-IN">Hindi</option>
                  </select>
                  <button id="summary-speak" class="btn ghost" style="padding:4px 8px; font-size:16px; border-radius:6px;" title="Listen to summary">🔊</button>
              </div>
          </div>

          <div id="cashbook-entries" class="cash-list-area"></div>
          <div class="cash-footer-actions"><button id="cash-add-out" class="cash-add-btn cash-add-out">OUT (Expense)</button><button id="cash-add-in" class="cash-add-btn cash-add-in">IN (Income)</button></div>
        </section>
        
        <aside class="cash-future-pane">
            <div class="small" style="text-transform:uppercase; margin-bottom:10px; color:var(--muted);">Quick Access</div>
            <button id="feat-monthly" class="feature-btn">📅 Monthly Transactions</button>
            <button id="feat-yearly" class="feature-btn">🗓️ Yearly Transactions</button>
            <button id="feat-portfolio" class="feature-btn">💼 Portfolio</button>
        </aside>
    </div>
    
    <div id="view-monthly" class="view-screen hidden-view feature-page">
        <div id="month-list-container" style="width:100%; height:100%; overflow-y:auto;">
            <div class="feature-header"><h2>Select Period</h2><button class="btn ghost close-feature">Close</button></div>
            <div class="year-selector-row">
                <button class="btn ghost" id="month-year-prev">←</button>
                <span style="font-weight:800; font-size:18px;" id="month-year-display">2025</span>
                <button class="btn ghost" id="month-year-next">→</button>
            </div>
            <div class="month-grid" id="month-grid"></div>
        </div>
        
        <div id="month-detail-container" class="hidden" style="width:100%; height:100%; overflow:hidden; display:none; flex-direction:column;">
            <div class="feature-header">
                <div style="display:flex; align-items:center; gap:16px; width: 100%; justify-content: flex-end;">
                    <div style="margin-right: auto; display:flex; align-items:center; gap:12px;">
                         <button class="btn ghost" id="back-to-months" style="padding:6px 10px;">←</button>
                         <h2 id="month-detail-title" style="margin:0;">Dec 2025</h2>
                    </div>
                    <button class="btn ghost close-feature">Close</button>
                </div>
            </div>
            
            <div class="monthly-detail-container">
                <div id="monthly-graph" class="graph-container"></div>
                <div class="stats-row">
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Sort</span><select id="monthly-sort" class="stat-select"><option value="newest">Newest First</option><option value="oldest">Oldest First</option><option value="highest">Highest Bal</option><option value="lowest">Lowest Bal</option></select></div>
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Net Cash</span><span id="monthly-cash-total" style="font-weight:800;">₹0</span></div>
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Net Online</span><span id="monthly-online-total" style="font-weight:800;">₹0</span></div>
                </div>
                <div id="monthly-tx-list" class="monthly-list"></div>
                <div class="monthly-total-bar">Total Balance: <span id="monthly-grand-total">₹0</span></div>
            </div>
        </div>
    </div>
    
    <div id="view-yearly" class="view-screen hidden-view feature-page">
        <div id="year-list-container" style="width:100%; height:100%; overflow-y:auto;">
            <div class="feature-header"><h2>Select Year</h2><button class="btn ghost close-feature">Close</button></div>
            <div class="year-selector-row">
                <button class="btn ghost" id="yearly-nav-prev">← Prev</button>
                <span style="font-weight:800; font-size:18px;" id="yearly-nav-display">2020 - 2030</span>
                <button class="btn ghost" id="yearly-nav-next">Next →</button>
            </div>
            <div class="month-grid" id="year-grid"></div>
        </div>
        
        <div id="year-detail-container" class="hidden" style="width:100%; height:100%; overflow:hidden; display:none; flex-direction:column;">
             <div class="feature-header">
                <div style="display:flex; align-items:center; gap:16px; width: 100%; justify-content: flex-end;">
                    <div style="margin-right: auto; display:flex; align-items:center; gap:12px;">
                         <button class="btn ghost" id="back-to-years" style="padding:6px 12px;">←</button>
                         <h2 id="year-detail-title" style="margin:0;">2025</h2>
                    </div>
                    <button class="btn ghost close-feature">Close</button>
                </div>
            </div>
            
             <div class="monthly-detail-container">
                <div id="yearly-graph" class="graph-container"></div>
                <div class="stats-row">
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Sort</span><select id="yearly-sort" class="stat-select"><option value="newest">Newest Month</option><option value="oldest">Oldest Month</option><option value="highest">Highest Bal</option><option value="lowest">Lowest Bal</option></select></div>
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Net Cash</span><span id="yearly-cash-total" style="font-weight:800;">₹0</span></div>
                    <div class="stat-cell"><span class="small" style="display:block; color:var(--muted);">Net Online</span><span id="yearly-online-total" style="font-weight:800;">₹0</span></div>
                </div>
                <div id="yearly-tx-list" class="monthly-list"></div>
                <div class="monthly-total-bar">Yearly Balance: <span id="yearly-grand-total">₹0</span></div>
            </div>
        </div>
    </div>
    
    <div id="view-portfolio" class="view-screen hidden-view feature-page">
        <div class="feature-header">
            <h2>Portfolio & Assets</h2>
            <div style="display:flex; gap:12px;">
                <button id="btn-export-portfolio" class="btn ghost" style="border-color:var(--accent); color:var(--accent);">📄 Download PDF</button>
                <button class="btn ghost close-feature">Close</button>
            </div>
        </div>
        
        <div class="portfolio-container">
            <div class="port-tabs">
                <button class="port-tab active port-tab-inv" data-target="port-inv">Investment</button>
                <button class="port-tab port-tab-div" data-target="port-div">Dividend</button>
                <button class="port-tab port-tab-sold" data-target="port-sold">Sold</button>
            </div>
            
            <div style="flex: 1; position: relative; margin-top: 24px; width: 100%; display: flex; flex-direction: column; overflow: hidden;">
                
                <div id="port-inv" class="port-panel active">
                    <div class="port-card inv-card">
                        <div class="port-card-header">
                            <h3 style="color:var(--success)">Active Investments</h3>
                            <button class="btn" style="background:var(--success)" onclick="openPortModal('inv')">+ Add Investment</button>
                        </div>
                        <div class="table-wrapper">
                            <table class="spreadsheet-table">
                                <thead>
                                    <tr><th>Sr.no.</th><th>Date</th><th>Shares</th><th>Initial Value</th><th>Quantity</th><th>Total</th></tr>
                                </thead>
                                <tbody id="tbody-inv"></tbody>
                            </table>
                        </div>
                        <div class="port-footer-total" style="color:var(--success); display: flex; flex-direction: column; align-items: flex-end; gap: 6px;">
                            <div>Total Invested: <span id="total-inv" style="font-size: 20px;">₹0.00</span></div>
                            <div style="font-size: 15px; color: var(--ink);">Current Asset Value: <span id="current-asset-value" style="font-size: 18px;">₹0.00</span></div>
                        </div>
                    </div>
                </div>
                
                <div id="port-div" class="port-panel">
                    <div class="port-card div-card">
                        <div class="port-card-header">
                            <h3 style="color:var(--accent)">Dividends Received</h3>
                            <button class="btn" style="background:var(--accent)" onclick="openPortModal('div')">+ Add Dividend</button>
                        </div>
                        <div class="table-wrapper">
                            <table class="spreadsheet-table">
                                <thead>
                                    <tr><th>Sr.no.</th><th>Date</th><th>Shares</th><th>Dividend Value</th></tr>
                                </thead>
                                <tbody id="tbody-div"></tbody>
                            </table>
                        </div>
                        <div class="port-footer-total" style="color:var(--accent)">
                            Total Dividend: <span id="total-div" style="font-size: 20px;">₹0.00</span>
                        </div>
                    </div>
                </div>
                
                <div id="port-sold" class="port-panel">
                    <div class="port-card sold-card">
                        <div class="port-card-header">
                            <h3 style="color:var(--danger)">Sold Assets</h3>
                            <button class="btn" style="background:var(--danger)" onclick="openPortModal('sold')">+ Add Sold Asset</button>
                        </div>
                        <div class="table-wrapper">
                            <table class="spreadsheet-table">
                                <thead>
                                    <tr><th>Sr.no.</th><th>Date</th><th>Shares</th><th>Quantity</th><th>Value per share</th><th>Total value</th></tr>
                                </thead>
                                <tbody id="tbody-sold"></tbody>
                            </table>
                        </div>
                        <div class="port-footer-total" style="color:var(--danger)">
                            Total Sold: <span id="total-sold" style="font-size: 20px;">₹0.00</span>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </div>

</main>

<script>
window.onerror = function(msg, src, line, col, err){console.error(msg, src, line+":"+col, err);};
function createSafeStorage(){const mem={};try{const t="__sl_test__";localStorage.setItem(t,"1");localStorage.removeItem(t);return{getItem:k=>localStorage.getItem(k),setItem:(k,v)=>localStorage.setItem(k,v),removeItem:k=>localStorage.removeItem(k),keys:()=>Object.keys(localStorage)};}catch(e){return{getItem:k=>mem[k],setItem:(k,v)=>{mem[k]=String(v)},removeItem:k=>{delete mem[k]},keys:()=>Object.keys(mem)};}}
const storage = createSafeStorage();

document.addEventListener('DOMContentLoaded', () => {
  const LS_PREFIX="smartledger_user_";
  let currentUser = (storage.getItem("sl_current_user") || "Default");
  
  // Database Structure updated to support Portfolio
  let DB = { people: [], transactions: [], cashbook: [], portfolio: { inv: [], div: [], sold: [] } };
  
  let currentTab = "customer", selectedPersonId=null, selectedCashId=null; 
  let currentMonthlyViewMonth = null, currentMonthlyViewYear = new Date().getFullYear();
  let currentYearlyViewYear = null;
  let yearlyGridStartYear = 2020; 

  function loadDB(){
    try{
      const raw = storage.getItem(LS_PREFIX+currentUser);
      DB = raw ? JSON.parse(raw) : {people:[],transactions:[],cashbook:[], portfolio: { inv: [], div: [], sold: [] }};
      if(!DB.portfolio) DB.portfolio = { inv: [], div: [], sold: [] };
      if(!DB.portfolio.inv) DB.portfolio.inv = [];
      if(!DB.portfolio.div) DB.portfolio.div = [];
      if(!DB.portfolio.sold) DB.portfolio.sold = [];
      if(!Array.isArray(DB.people)) DB.people = [];
      if(!Array.isArray(DB.transactions)) DB.transactions = [];
      if(!Array.isArray(DB.cashbook)) DB.cashbook = [];
      DB.people = DB.people.map(p=>{const base=Object.assign({},p); if(base.phone===undefined)base.phone=""; if(!base.createdAt)base.createdAt=new Date().toISOString(); if(!base.updatedAt)base.updatedAt=base.createdAt; return base;});
    }catch(e){DB={people:[],transactions:[],cashbook:[], portfolio: { inv: [], div: [], sold: [] }};}
  }
  function saveDB(){storage.setItem(LS_PREFIX+currentUser, JSON.stringify(DB));}
  function ensureDefaultUser(){if(!storage.getItem(LS_PREFIX+"Default")){storage.setItem(LS_PREFIX+"Default", JSON.stringify({people:[],transactions:[],cashbook:[],portfolio: { inv: [], div: [], sold: [] }}));}}
  function storageUsernames(){return storage.keys().filter(k=>k.startsWith(LS_PREFIX) && !k.endsWith("_meta")).map(k=>k.replace(LS_PREFIX,""));}
  function uid(p){return p+"_"+Date.now()+"_"+Math.floor(Math.random()*9999)}
  function formatINR(n){return "₹"+Number(n||0).toFixed(2);}
  function toDMY(iso){ if(!iso) return ""; const [y,m,d]=iso.split("-"); return `${d}-${m}-${String(y).slice(2)}`; }
  function fromAnyDate(s){
    if(!s) return ""; s=String(s).trim(); if(/^\d{4}-\d{2}-\d{2}$/.test(s)) return s;
    const m=s.match(/^(\d{1,2})-(\d{1,2})-(\d{2}|\d{4})$/);
    if(m){ const d=m[1].padStart(2,"0"), mo=m[2].padStart(2,"0"); let y=m[3]; if(y.length===2) y="20"+y; return `${y}-${mo}-${d}`; }
    return s;
  }
  function formatTimeIST(timeStr) {if(!timeStr) return ""; const [h, m] = timeStr.split(":"); const d = new Date(); d.setHours(parseInt(h), parseInt(m)); return d.toLocaleTimeString('en-IN', {hour: '2-digit', minute: '2-digit', hour12: true});}
  function getLocalIsoDate() {
      const now = new Date();
      return new Date(now.getTime() - (now.getTimezoneOffset() * 60000)).toISOString().slice(0, 10);
  }
  function csvTypeLabel(typeKey){if(typeKey === "jama") return "diya"; if(typeKey === "prapt") return "prapt"; return typeKey;}
  function normalizePhoneInput(raw){
    if(!raw) return ""; const digits = String(raw).replace(/\D/g,'');
    if(digits.length===10) return '+91' + digits; if(digits.length===12 && digits.startsWith('91')) return '+' + digits;
    return digits;
  }

  const helloName=document.getElementById("hello-name"), menuBtn=document.getElementById("menu-btn"), menuPanel=document.getElementById("menu-panel"), appLogo=document.getElementById("app-logo");
  const userSelect=document.getElementById("user-select"), addUserBtn=document.getElementById("add-user"), deleteUserBtn=document.getElementById("delete-user"), darkT=document.getElementById("dark-toggle"), clearAll=document.getElementById("clear-all");
  const tabC=document.getElementById("tab-customers"), tabS=document.getElementById("tab-suppliers"), personList=document.getElementById("person-list"), newName=document.getElementById("new-name"), addPerson=document.getElementById("add-person"), search=document.getElementById("search-input");
  const dmPanel=document.getElementById("dm-panel"), dmInstr=document.getElementById("dm-instruction"), dmName=document.getElementById("dm-name"), dmPhone=document.getElementById("dm-phone"), dmRole=document.getElementById("dm-role"), dmBal=document.getElementById("dm-balance");
  const dmWin=document.getElementById("dm-window"), entryType=document.getElementById("entry-type"), entryAmt=document.getElementById("entry-amount"), entryDate=document.getElementById("entry-date"), entryNote=document.getElementById("entry-note"), addEntry=document.getElementById("add-entry");
  const backBtn=document.getElementById("back-to-list"), dmExport=document.getElementById("dm-export"), totalsCustomersEl=document.getElementById("totals-customers"), totalsSuppliersEl=document.getElementById("totals-suppliers"), totalsInvestmentEl=document.getElementById("totals-investment"), totalsDebtEl=document.getElementById("totals-debt");
  const dmEditBtn = document.getElementById("dm-edit"), dmDeleteBtn = document.getElementById("dm-delete"), sortSelect = document.getElementById("sort-select"), txSort = document.getElementById("tx-sort");
  const exportAllBtn = document.getElementById("export-all");
  
  const ledgerView = document.getElementById("ledger-view"), cashbookView = document.getElementById("cashbook-view");
  const openCashbookBtn = document.getElementById("open-cashbook"), cashBackBtn = document.getElementById("cashbook-back"), cashDateInput = document.getElementById("cashbook-date"), cashModeSelect = document.getElementById("cashbook-mode");
  const cashEntries = document.getElementById("cashbook-entries"), cashTodayBalanceEl = document.getElementById("cash-today-balance"), cashAddInBtn = document.getElementById("cash-add-in"), cashAddOutBtn = document.getElementById("cash-add-out");
  const datePrev = document.getElementById("date-prev"), dateNext = document.getElementById("date-next");

  const summaryLang = document.getElementById("summary-lang");
  const summarySpeak = document.getElementById("summary-speak");
  const dailySummaryText = document.getElementById("daily-summary-text");

  const featMonthly = document.getElementById("feat-monthly"), featYearly = document.getElementById("feat-yearly"), featPortfolio = document.getElementById("feat-portfolio");
  const monthListContainer = document.getElementById("month-list-container"), monthDetailContainer = document.getElementById("month-detail-container"), monthGrid = document.getElementById("month-grid"), monthDetailTitle = document.getElementById("month-detail-title"), backToMonthsBtn = document.getElementById("back-to-months");
  const monthYearDisplay = document.getElementById("month-year-display"), monthYearPrev = document.getElementById("month-year-prev"), monthYearNext = document.getElementById("month-year-next");
  const yearListContainer = document.getElementById("year-list-container"), yearDetailContainer = document.getElementById("year-detail-container"), yearGrid = document.getElementById("year-grid"), yearDetailTitle = document.getElementById("year-detail-title"), backToYearsBtn = document.getElementById("back-to-years");
  const yearlyNavPrev = document.getElementById("yearly-nav-prev"), yearlyNavNext = document.getElementById("yearly-nav-next"), yearlyNavDisplay = document.getElementById("yearly-nav-display");
  const monthlyGraph = document.getElementById("monthly-graph"), monthlySort = document.getElementById("monthly-sort"), monthlyCashTotal = document.getElementById("monthly-cash-total"), monthlyOnlineTotal = document.getElementById("monthly-online-total"), monthlyTxList = document.getElementById("monthly-tx-list"), monthlyGrandTotal = document.getElementById("monthly-grand-total");
  const yearlyGraph = document.getElementById("yearly-graph"), yearlySort = document.getElementById("yearly-sort"), yearlyCashTotal = document.getElementById("yearly-cash-total"), yearlyOnlineTotal = document.getElementById("yearly-online-total"), yearlyTxList = document.getElementById("yearly-tx-list"), yearlyGrandTotal = document.getElementById("yearly-grand-total");
  
  const cashDetailPlaceholder = document.getElementById("cash-detail-placeholder"), cashDetailContent = document.getElementById("cash-detail-content"), closeCashDetailBtn = document.getElementById("close-cash-detail"), cdAmount = document.getElementById("cd-amount"), cdType = document.getElementById("cd-type"), cdDate = document.getElementById("cd-date"), cdTitle = document.getElementById("cd-title"), cdNote = document.getElementById("cd-note"), cdMode = document.getElementById("cd-mode"), btnEditCash = document.getElementById("btn-edit-cash"), btnDeleteCash = document.getElementById("btn-delete-cash");
  const cashModalOverlay = document.getElementById("cash-modal-overlay"), modalTitleText = document.getElementById("modal-title-text"), modalDate = document.getElementById("modal-date"), modalAmount = document.getElementById("modal-amount"), modalTitle = document.getElementById("modal-title"), modalNote = document.getElementById("modal-note"), modalCancel = document.getElementById("modal-cancel"), modalSave = document.getElementById("modal-save"), modalDirHidden = document.getElementById("modal-dir-hidden"), modalEditId = document.getElementById("modal-edit-id");
  const dayDetailOverlay = document.getElementById("day-detail-overlay"), dayDetailTitle = document.getElementById("day-detail-title"), dayTxList = document.getElementById("day-tx-list"), dayDetailClose = document.getElementById("day-detail-close");

  const portModalOverlay = document.getElementById("port-modal-overlay");
  const portModalTitle = document.getElementById("port-modal-title");
  const portTypeHidden = document.getElementById("port-type-hidden");
  const portEditId = document.getElementById("port-edit-id");
  const portDate = document.getElementById("port-date");
  const portShare = document.getElementById("port-share");
  const portVal1 = document.getElementById("port-val1");
  const portVal2 = document.getElementById("port-val2");
  const portTotal = document.getElementById("port-total");
  const portLbl1 = document.getElementById("port-lbl1");
  const portLbl2 = document.getElementById("port-lbl2");
  const portVal2Container = document.getElementById("port-val2-container");
  const portModalCancel = document.getElementById("port-modal-cancel");
  const portModalSave = document.getElementById("port-modal-save");
  const portEditActions = document.getElementById("port-edit-actions");
  const portBtnDelete = document.getElementById("port-btn-delete");

  function on(el, ev, fn){ if(el) el.addEventListener(ev, fn); }
  function hideDM(){ dmPanel.classList.add("hidden"); dmInstr.classList.remove("hidden"); dmPhone.style.display = "none"; selectedPersonId=null; }
  function closeMenu(){ menuPanel.classList.add("hidden"); menuBtn.setAttribute("aria-expanded","false"); }
  
  on(menuBtn,'click',(e)=>{ e.stopPropagation(); const open=menuPanel.classList.contains("hidden"); document.querySelectorAll(".menu-panel").forEach(p=>p.classList.add("hidden")); if(open){ menuPanel.classList.remove("hidden"); menuBtn.setAttribute("aria-expanded","true"); }else{ closeMenu(); } });
  document.addEventListener('click', (e)=>{ if(!menuPanel.contains(e.target) && !menuBtn.contains(e.target)) closeMenu(); });
  document.addEventListener('keydown', (e)=>{ if(e.key==="Escape") closeMenu(); });
  
  function setTheme(mode){ document.body.dataset.theme = mode; darkT.checked=(mode==="dark"); storage.setItem("smartledger_theme", mode); }
  on(darkT,'change',()=> setTheme(darkT.checked?"dark":"light"));
  setTheme(storage.getItem("smartledger_theme")||"light");

  function refreshUserList(){ userSelect.innerHTML=""; ensureDefaultUser(); const names=storageUsernames(); if(!names.includes("Default")) names.push("Default"); for(const u of names.sort()){ const opt=document.createElement("option"); opt.value=u; opt.textContent=u; if(u===currentUser) opt.selected=true; userSelect.appendChild(opt); } helloName.textContent=currentUser; }
  function switchUser(u){ currentUser=u; storage.setItem("sl_current_user",u); helloName.textContent=u; loadDB(); renderList(); hideDM(); updateTotals(); renderCashbook(); renderPortfolio(); }
  function switchView(target){
    document.querySelectorAll('.view-screen').forEach(el => { el.classList.add('hidden-view'); el.classList.remove('spicy-open'); });
    if(target === "ledger") { ledgerView.classList.remove("hidden-view"); } 
    else if(target === "cashbook") { cashbookView.classList.remove("hidden-view"); cashDateInput.value = getLocalIsoDate(); renderCashbook(); } 
    else { const el = document.getElementById("view-" + target); if(el) { el.classList.remove("hidden-view"); el.classList.add("spicy-open"); if(target === "monthly") initMonthlyView(); if(target === "yearly") initYearlyView(); if(target === "portfolio") renderPortfolio(); } }
  }

  const portTabs = document.querySelectorAll('.port-tab');
  const portPanels = document.querySelectorAll('.port-panel');
  portTabs.forEach(tab => {
      on(tab, 'click', () => {
          portTabs.forEach(t => t.classList.remove('active')); portPanels.forEach(p => p.classList.remove('active'));
          tab.classList.add('active'); const targetId = tab.getAttribute('data-target'); const targetPanel = document.getElementById(targetId);
          if(targetPanel) { targetPanel.classList.add('active'); }
      });
  });

  on(featMonthly, 'click', ()=> switchView("monthly")); on(featYearly, 'click', ()=> switchView("yearly")); on(featPortfolio, 'click', ()=> switchView("portfolio"));
  document.querySelectorAll('.close-feature').forEach(btn => btn.addEventListener('click', ()=> switchView("cashbook")));
  on(appLogo, 'click', ()=> switchView('ledger'));
  
  on(addUserBtn,'click',()=>{ const name = prompt("New user:"); if(!name) return; if(storage.getItem(LS_PREFIX+name)){alert("Exists");return;} storage.setItem(LS_PREFIX+name, JSON.stringify({people:[],transactions:[],cashbook:[],portfolio: { inv: [], div: [], sold: [] }})); switchUser(name); closeMenu(); });
  on(userSelect,'change',()=>{ switchUser(userSelect.value); });
  
  on(deleteUserBtn,'click', ()=>{ 
      if(currentUser==="Default") return alert("Cannot delete the Default user."); 
      if(confirm(`Delete user "${currentUser}" and all their data? This cannot be undone.`)) { 
          storage.removeItem(LS_PREFIX+currentUser); ensureDefaultUser(); switchUser("Default"); closeMenu(); 
      }
  });

  function computeBal(pid){ const p=DB.people.find(x=>x.id===pid); if(!p) return 0; const tx=DB.transactions.filter(t=>t.personId===pid); let b=0; tx.forEach(t=>{ if(p.role==="customer"){ if(t.type==="jama") b+=t.amount; else if(t.type==="prapt") b-=t.amount; }else{ if(t.type==="add_bakaya") b+=t.amount; else if(t.type==="pay_supplier") b-=t.amount; } }); return +b.toFixed(2); }
  function renderEntryOptions(role){ entryType.innerHTML = role==="customer" ? `<option value="jama">Diya hua (debit)</option><option value="prapt">Prapt hua (credit)</option>` : `<option value="add_bakaya">Add Bakaya</option><option value="pay_supplier">Pay Supplier</option>`; }
  
  // RESTORED FULL RENDER LIST
  function renderList(){
      personList.innerHTML="";
      const q=(search.value||"").toLowerCase();
      let arr = DB.people.filter(p=>p.role===currentTab && p.name.toLowerCase().includes(q));
      const s = (sortSelect.value || "name_asc");
      if(s === "name_asc") arr.sort((a,b)=>a.name.localeCompare(b.name));
      else if(s === "name_desc") arr.sort((a,b)=>b.name.localeCompare(a.name));
      else if(s === "last_updated") arr.sort((a,b)=> (b.updatedAt||"").localeCompare(a.updatedAt||""));
      else if(s === "first_updated") arr.sort((a,b)=> (a.createdAt||"").localeCompare(b.createdAt||""));

      for(const p of arr){
          const div=document.createElement("div"); div.className="person";
          const left=document.createElement("div");
          left.innerHTML = `<div class="name">${p.name}</div><div class="small">Bakaya: ${formatINR(computeBal(p.id))}</div>`;
          const right=document.createElement("div"); right.style.display="flex"; right.style.gap="8px";
          const openBtn=document.createElement("button"); openBtn.className="btn ghost"; openBtn.style.padding="6px 10px"; openBtn.style.fontSize="13px"; openBtn.textContent="Open"; openBtn.type="button";
          openBtn.onclick = (ev)=>{ ev.stopPropagation(); openDM(p.id); };
          right.appendChild(openBtn); div.appendChild(left); div.appendChild(right); div.onclick = ()=> openDM(p.id);
          personList.appendChild(div);
      }
      if(arr.length===0) personList.innerHTML="<div class='small'>No entries</div>";
      updateTotals();
  }

  // RESTORED FULL ADD PERSON WITH PHONE PROMPT
  on(addPerson,'click',()=>{
      let phoneRaw = null;
      while(true){
          phoneRaw = prompt("Phone number for this person (optional). Enter digits only (10-digit for local). Leave blank to skip:", "");
          if(phoneRaw === null) { break; }
          phoneRaw = String(phoneRaw).trim();
          if(phoneRaw === "") { break; }
          if(/^\d+$/.test(phoneRaw)) { break; }
          alert("Only digits allowed. Please enter numbers only (no +, spaces or letters).");
      }
      let phone = "";
      if(phoneRaw && /^\d+$/.test(phoneRaw)) phone = normalizePhoneInput(phoneRaw);
      let name = (newName.value||"").trim();
      if(!name){
          const namePrompt = prompt("Enter new person name:", "");
          if(namePrompt === null) return;
          name = (namePrompt||"").trim();
      }
      if(!name){ alert("Please enter a name."); return; }
      const now = new Date().toISOString();
      DB.people.push({id:uid("p"),name:name,role:currentTab, phone: phone, createdAt: now, updatedAt: now});
      saveDB(); newName.value=""; renderList();
  });

  on(search,'input',renderList); on(sortSelect,'change',renderList); on(txSort,'change', ()=> { if(selectedPersonId) renderDM(selectedPersonId); }); on(tabC,'click',()=>{currentTab="customer";tabC.classList.add("active");tabS.classList.remove("active");renderList();}); on(tabS,'click',()=>{currentTab="supplier";tabS.classList.add("active");tabC.classList.remove("active");renderList();});
  on(openCashbookBtn,"click", ()=> switchView("cashbook")); on(cashBackBtn,"click", ()=> switchView("ledger")); on(cashDateInput,"change", renderCashbook); on(cashModeSelect,"change", renderCashbook);
  
  on(datePrev, 'click', () => changeDate(-1));
  on(dateNext, 'click', () => changeDate(1));
  function changeDate(days) {
      const current = new Date(cashDateInput.value);
      current.setDate(current.getDate() + days);
      cashDateInput.value = current.toISOString().slice(0, 10);
      renderCashbook();
  }

  function openDM(pid){ 
      selectedPersonId=pid; const p=DB.people.find(x=>x.id===pid); if(!p) return; dmInstr.classList.add("hidden"); dmPanel.classList.remove("hidden"); dmName.textContent=p.name;
      if(p.phone){ dmPhone.style.display = "block"; dmPhone.textContent = p.phone; } else { dmPhone.style.display = "none"; dmPhone.textContent = ""; }
      dmRole.textContent=p.role; renderEntryOptions(p.role); renderDM(pid); dmExport.onclick=()=> exportPersonCSVandPDF(pid); dmEditBtn.onclick = ()=> editPerson(pid); dmDeleteBtn.onclick = ()=> deletePerson(pid); 
  }
  
  function editPerson(personId){
      const pIndex = DB.people.findIndex(x=>x.id===personId);
      if(pIndex === -1) return alert("Person not found.");
      const p = Object.assign({}, DB.people[pIndex]);
      const newNameVal = (prompt("Edit name:", p.name) || "").trim();
      if(newNameVal === "") return alert("Name cannot be empty.");
      let phoneRaw = null;
      while(true){
          phoneRaw = prompt("Edit phone (digits only). Leave blank to clear:", p.phone || "");
          if(phoneRaw === null) return;
          phoneRaw = String(phoneRaw).trim();
          if(phoneRaw === "") break;
          if(/^\d+$/.test(phoneRaw)) break;
          alert("Only digits allowed. Please enter numbers only (no +, spaces or letters).");
      }
      let normalizedPhone = ""; if(phoneRaw !== "") normalizedPhone = normalizePhoneInput(phoneRaw);
      let roleAns = (prompt("Role: enter 'customer' or 'supplier':", p.role) || "").trim().toLowerCase();
      if(!roleAns) roleAns = p.role;
      if(roleAns !== "customer" && roleAns !== "supplier") return alert("Invalid role. Must be 'customer' or 'supplier'.");
      DB.people[pIndex].name = newNameVal; DB.people[pIndex].phone = normalizedPhone; DB.people[pIndex].role = roleAns; DB.people[pIndex].updatedAt = new Date().toISOString();
      saveDB(); currentTab = roleAns; renderList(); openDM(DB.people[pIndex].id); updateTotals();
  }
  
  function deletePerson(personId){
      const p = DB.people.find(x=>x.id===personId);
      if(!p) { alert("Person not found"); return; }
      if(!confirm(`Delete "${p.name}" (${p.role}) and all their transactions? This cannot be undone.`)) return;
      DB.people = DB.people.filter(x=>x.id!==personId);
      DB.transactions = DB.transactions.filter(t=>t.personId!==personId);
      saveDB(); if(selectedPersonId === personId) hideDM(); renderList(); updateTotals();
  }
  
  // RESTORED FULL RENDER DM WITH SHARE BUTTON
  function renderDM(pid){
      dmWin.innerHTML="";
      const mode = (txSort && txSort.value) ? txSort.value : "new_first";
      let txs = DB.transactions.filter(t=>t.personId===pid);
      txs.sort((a,b)=>{ const da = a.date||""; const db = b.date||""; if(mode === "new_first") return db.localeCompare(da); return da.localeCompare(db); });
      dmBal.textContent=formatINR(computeBal(pid));
      txs.forEach(t=>{
          const div=document.createElement("div"); const inc=(t.type==="jama"||t.type==="add_bakaya"); div.className="msg "+(inc?"debit":"credit");
          const left=document.createElement("div"); left.innerHTML=`<div style="font-weight:600">${formatINR(t.amount)} — ${toDMY(t.date||"")}</div><div class="meta">${t.note||""}</div>`;
          const right=document.createElement("div"); right.style.display="flex"; right.style.gap="6px";
          const editBtn=document.createElement("button"); editBtn.className="btn ghost"; editBtn.style.padding="4px 8px"; editBtn.style.fontSize="12px"; editBtn.textContent="Edit"; editBtn.onclick=()=>editTx(t.id);
          const shareBtn=document.createElement("button"); shareBtn.className="btn ghost"; shareBtn.style.padding="4px 8px"; shareBtn.style.fontSize="12px"; shareBtn.textContent="Share"; shareBtn.onclick=()=>exportSingleTransactionPDF(t.id);
          right.appendChild(shareBtn); right.appendChild(editBtn); div.append(left, right); dmWin.appendChild(div);
      });
  }

  // RESTORED FULL EDIT TRANSACTION
  function editTx(txId){
      const t=DB.transactions.find(x=>x.id===txId); if(!t) return alert("Entry not found.");
      const person=DB.people.find(x=>x.id===selectedPersonId);
      const currentLabel = person?.role === "customer" ? (t.type==="jama" ? "Diya hua (debit)" : "Prapt hua (credit)") : (t.type==="add_bakaya" ? "Add Bakaya (debit)" : "Pay Supplier (credit)");
      const typeAns = prompt(`Change type (leave blank to keep)\nFor customers: D = Diya (debit), P = Prapt (credit)\nFor suppliers: D = Add Bakaya (debit), P = Pay Supplier (credit)\nCurrent: ${currentLabel}`,"");
      if(typeAns != null && typeAns.trim() !== ""){
          const k = typeAns.trim().toLowerCase();
          if(k === "d" || k === "diya" || k === "debit") t.type = (person?.role === "customer") ? "jama" : "add_bakaya";
          else if(k === "p" || k === "prapt" || k === "credit") t.type = (person?.role === "customer") ? "prapt" : "pay_supplier";
          else return alert("Invalid type. Use D or P.");
      }
      const amtStr = prompt("Edit amount:", String(t.amount)); if(amtStr == null) return;
      const amt = parseFloat(amtStr); if(isNaN(amt) || amt <= 0) return alert("Invalid amount.");
      const dateStr = prompt("Edit date (dd-mm-yy or dd-mm-yyyy):", toDMY(t.date||"")); if(dateStr == null) return;
      const iso = fromAnyDate(dateStr); if(!/^[0-9]{4}-[0-9]{2}-[0-9]{2}$/.test(iso)) return alert("Invalid date format.");
      const noteStr = prompt("Edit note:", t.note||""); if(noteStr == null) return;
      const delAns = prompt("Type 'D' or 'delete' to DELETE this transaction. Leave blank to save changes:", "");
      if(delAns != null && delAns.trim() !== ""){
          const kk = delAns.trim().toLowerCase();
          if(kk === "d" || kk === "delete"){ DB.transactions = DB.transactions.filter(x=>x.id!==txId); saveDB(); renderDM(selectedPersonId); renderList(); updateTotals(); return; }
      }
      t.amount = +amt.toFixed(2); t.date = iso; t.note = noteStr;
      saveDB(); renderDM(selectedPersonId); renderList(); updateTotals();
  }

  // RESTORED FULL ADD ENTRY
  on(addEntry,'click',()=>{
      if(!selectedPersonId) return;
      const type=entryType.value, amt=parseFloat(entryAmt.value||0), date=entryDate.value||new Date().toISOString().slice(0,10), note=entryNote.value||"";
      if(amt<=0){ alert("Invalid amount"); return; }
      DB.transactions.push({id:uid("t"),personId:selectedPersonId,type,amount:amt,date,note});
      saveDB(); entryAmt.value=""; entryNote.value="";
      const p = DB.people.find(x=>x.id===selectedPersonId);
      if(p){ p.updatedAt = new Date().toISOString(); saveDB(); }
      renderDM(selectedPersonId); renderList(); updateTotals();
  });

  on(backBtn,'click',hideDM);

  // ==========================================
  // --- RESTORED EXPORT PDF & CSV FUNCTIONS ---
  // ==========================================
  function downloadCSV(rows,name){
      const csv=rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(",")).join("\n");
      const blob=new Blob([csv],{type:"text/csv"});
      const a=document.createElement("a");
      a.href=URL.createObjectURL(blob); a.download=name; document.body.appendChild(a); a.click();
      setTimeout(()=>{ URL.revokeObjectURL(a.href); a.remove(); }, 400);
  }
  function tableHTML(rows){
      const esc = s => String(s==null?"":s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;");
      const head = rows[0] || []; const body = rows.slice(1);
      return `<table style="width:100%; border-collapse:collapse; font:12px system-ui;">
        <thead><tr>${head.map(h=>`<th style="text-align:left; padding:8px; border-bottom:1px solid #e5e7eb; background:#f9fafb;">${esc(h)}</th>`).join("")}</tr></thead>
        <tbody>${body.map(r=>`<tr>${r.map((c, i)=>`<td style="padding:8px; border-bottom:1px solid #f1f5f9; ${i===r.length-1?'font-weight:700':''}">${esc(c)}</td>`).join("")}</tr>`).join("")}</tbody>
      </table>`;
  }
  function openPDFDoc(title, subtitle, rows){
      const win=window.open("", "_blank");
      const when=new Date().toLocaleString();
      win.document.write(`<html><head><meta charset="utf-8"><title>${title}</title>
      <style>@page{size:A4;margin:16mm} body{font-family:system-ui,Segoe UI,Roboto,Arial;color:#111}
      h1{margin:0 0 6px;font-size:18px} .muted{color:#6b7280;font-size:12px;margin-bottom:12px}</style></head>
      <body><h1>${title}</h1><div class="muted">${subtitle} • Generated: ${when}</div>${tableHTML(rows)}
      <script>setTimeout(()=>window.print(),300);<\/script></body></html>`);
      win.document.close();
  }
  function exportSingleTransactionPDF(txId){
      const t = DB.transactions.find(x=>x.id===txId); if(!t) return alert("Transaction not found.");
      const p = DB.people.find(x=>x.id===t.personId) || {name:"", role:""};
      const rows = [["person","role","type","amount","date","note"]];
      rows.push([p.name, p.role, csvTypeLabel(t.type), t.amount, toDMY(t.date||""), t.note||""]);
      openPDFDoc(`SmartLedger — ${p.name} — single transaction`, "Single transaction export", rows);
  }
  on(exportAllBtn,'click',()=>{
      const pdf=[["person","role","type","amount","date","note"]];
      const csv=[["person","role","type","amount","date","note"]];
      DB.transactions.forEach(t=>{
          const p=DB.people.find(x=>x.id===t.personId)||{};
          pdf.push([p.name||"",p.role||"", csvTypeLabel(t.type), t.amount, toDMY(t.date||""), t.note||""]);
          csv.push([p.name||"",p.role||"", csvTypeLabel(t.type), t.amount, t.date||"", t.note||""]);
      });
      downloadCSV(csv,`${currentUser}_SmartLedger.csv`);
      openPDFDoc(`SmartLedger — ${currentUser} (All Transactions)`, "Full export for profile", pdf);
      closeMenu();
  });
  window.exportPersonCSVandPDF = function(personId){
      const p=DB.people.find(x=>x.id===personId); if(!p){ alert("Person not found"); return; }
      const txs=DB.transactions.filter(t=>t.personId===personId).sort((a,b)=> (b.date||"").localeCompare(a.date||""));
      const pdf=[["person","role","type","amount","date","note"]];
      const csv=[["person","role","type","amount","date","note"]];
      txs.forEach(t=>{
          pdf.push([p.name,p.role,csvTypeLabel(t.type),t.amount,toDMY(t.date||""),t.note||""]);
          csv.push([p.name,p.role,csvTypeLabel(t.type),t.amount,t.date||"",t.note||""]);
      });
      downloadCSV(csv, `${currentUser}_SmartLedger_${p.name.replace(/\s+/g,'_')}.csv`);
      openPDFDoc(`SmartLedger — ${p.name} (${p.role})`, "Per-person ledger export", pdf);
  }

  // ==========================================
  // --- CASHBOOK SYSTEM LOGIC ---
  // ==========================================
  on(cashAddInBtn,"click", ()=> openCashModal("in")); on(cashAddOutBtn,"click", ()=> openCashModal("out")); on(modalCancel, "click", closeCashModal); on(modalSave, "click", saveCashEntry);
  function openCashModal(dir, entry){ modalEditId.value=""; modalDirHidden.value=dir; modalAmount.value=""; modalTitle.value=""; modalNote.value=""; modalDate.value=cashDateInput.value||getLocalIsoDate(); 
    if(entry){ modalTitleText.textContent="Edit"; modalEditId.value=entry.id; modalDirHidden.value=entry.dir; modalAmount.value=entry.amount; modalTitle.value=entry.title||""; modalNote.value=entry.note||""; modalDate.value=entry.date; }
    else { modalTitleText.textContent=dir==="in"?"Add Income":"Add Expense"; }
    cashModalOverlay.classList.remove("hidden"); if(!entry) modalAmount.focus(); 
  }
  function closeCashModal(){ cashModalOverlay.classList.add("hidden"); }
  
  function saveCashEntry(){ const d=modalDate.value, a=parseFloat(modalAmount.value), t=modalTitle.value, n=modalNote.value, m=document.querySelector('input[name="modal-mode"]:checked').value; 
    if(!d || isNaN(a) || a<=0) return alert("Invalid");
    const eid=modalEditId.value; if(eid){ const x=DB.cashbook.find(z=>z.id===eid); if(x){x.date=d; x.amount=a; x.title=t; x.note=n; x.mode=m;} }
    else { DB.cashbook.push({id:uid("c"),date:d,time:new Date().toTimeString().slice(0,5),dir:modalDirHidden.value,mode:m,amount:a,title:t,note:n}); }
    saveDB(); closeCashModal(); cashDateInput.value=d; renderCashbook(); 
  }
  
  function renderCashbook(){ 
    if(!cashDateInput.value) cashDateInput.value=getLocalIsoDate();
    const iso=cashDateInput.value, mode=cashModeSelect.value; 
    cashEntries.innerHTML=""; 
    let bal=0; let inTotal=0; let outTotal=0; 
    const rows=[];
    
    DB.cashbook.forEach(c=>{ 
        if(c.date===iso && (mode==="all"||c.mode===mode)){ 
            const a=parseFloat(c.amount); 
            if(c.dir==="in") { bal+=a; inTotal+=a; } else { bal-=a; outTotal+=a; } 
            rows.push(c); 
        } 
    });
    
    cashTodayBalanceEl.textContent=formatINR(bal); cashTodayBalanceEl.className="cashbook-balance-value "+(bal>=0?"text-success":"text-danger");
    
    dailySummaryText.dataset.in = inTotal;
    dailySummaryText.dataset.out = outTotal;
    dailySummaryText.innerHTML = `<span style="color:var(--success)">IN: ${formatINR(inTotal)}</span> | <span style="color:var(--danger)">OUT: ${formatINR(outTotal)}</span>`;

    if(rows.length===0) cashEntries.innerHTML='<div class="small" style="padding:20px; text-align:center">No entries</div>';
    rows.sort((a,b)=>a.time.localeCompare(b.time));
    rows.forEach(r=>{ const d=document.createElement("div"); d.className="cash-item "+(r.dir==="out"?"debit":"credit"); 
      d.innerHTML=`<div><span class="small" style="margin-right:10px">${formatTimeIST(r.time)}</span><span class="cash-tag">${r.mode==='inhand'?'Cash':'Online'}</span> <span style="font-weight:700; margin-left:8px">${r.title||r.note||"-"}</span></div><div style="font-weight:700" class="${r.dir==='in'?'text-success':'text-danger'}">${r.dir==='in'?'+':'-'} ${formatINR(r.amount)}</div>`;
      d.onclick=()=>showCashDetail(r.id); cashEntries.appendChild(d); });
  }

  window.speechSynthesis.onvoiceschanged = () => { window.speechSynthesis.getVoices(); };
  function getBestVoice(lang) {
      const voices = window.speechSynthesis.getVoices();
      if (!voices.length) return null;
      let matchingVoices = voices.filter(v => v.lang.includes(lang) || v.lang.startsWith(lang.split('-')[0]));
      let bestVoice = matchingVoices.find(v => v.name.toLowerCase().includes('natural') && v.name.toLowerCase().includes('female')) ||
                      matchingVoices.find(v => v.name.toLowerCase().includes('female')) ||
                      matchingVoices.find(v => v.name.includes('Google') || v.name.includes('Microsoft')) ||
                      matchingVoices[0];
      return bestVoice || voices[0];
  }

  on(summarySpeak, "click", () => {
      const inAmt = dailySummaryText.dataset.in || 0;
      const outAmt = dailySummaryText.dataset.out || 0;
      const lang = summaryLang.value;
      let speechText = "";
      if(lang === "hi-IN") { speechText = `Aaj ki summary. Aapki total income hai ${inAmt} rupaye, aur kharch hai ${outAmt} rupaye.`; } 
      else { speechText = `Today's summary. Your total income is ${inAmt} rupees, and expenses are ${outAmt} rupees.`; }
      
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(speechText);
      utterance.lang = lang;
      const bestVoice = getBestVoice(lang);
      if (bestVoice) { utterance.voice = bestVoice; }
      utterance.pitch = 1.1; utterance.rate = 0.95;
      window.speechSynthesis.speak(utterance);
  });
  
  function showCashDetail(cid){ const e=DB.cashbook.find(x=>x.id===cid); if(!e)return; selectedCashId=cid; cashDetailPlaceholder.style.display="none"; cashDetailContent.classList.add("active"); 
    cdAmount.textContent=formatINR(e.amount); cdAmount.className="detail-big-amount "+(e.dir==="in"?"text-success":"text-danger"); cdType.textContent=e.dir.toUpperCase(); cdDate.textContent=e.date; cdTitle.textContent=e.title||"--"; cdNote.textContent=e.note||"--"; cdMode.textContent=(e.mode==='inhand'?'Cash':'Online');
  }
  on(closeCashDetailBtn,'click',()=>{selectedCashId=null; cashDetailContent.classList.remove("active"); cashDetailPlaceholder.style.display="flex";});
  on(btnDeleteCash,'click',()=>{if(confirm("Delete?")){DB.cashbook=DB.cashbook.filter(x=>x.id!==selectedCashId); saveDB(); closeCashDetailBtn.click(); renderCashbook();}});
  on(btnEditCash,'click',()=>{ const e=DB.cashbook.find(x=>x.id===selectedCashId); if(e) openCashModal(e.dir,e); });

  on(clearAll,'click', ()=>{ 
      if(confirm(`Are you sure you want to clear all data for user "${currentUser}"? This cannot be undone.`)) {
          storage.removeItem(LS_PREFIX + currentUser);
          DB = { people: [], transactions: [], cashbook: [], portfolio: { inv: [], div: [], sold: [] } };
          location.reload(); 
      }
  });

  // RESTORED FULL MAIN TOTALS FUNCTION
  function updateTotals(){
      let custTotal=0, suppTotal=0;
      let totalInvestment = 0; 
      let totalDebt = 0; 

      for(const p of DB.people){
          const b=computeBal(p.id);
          if(p.role==="customer") {
              custTotal += Math.max(0, b);
              const txs = DB.transactions.filter(t=>t.personId===p.id && t.type==="jama");
              txs.forEach(t => totalInvestment += Number(t.amount||0));
          }
          else if(p.role==="supplier") {
              suppTotal += Math.max(0, b);
              const txs = DB.transactions.filter(t=>t.personId===p.id && t.type==="add_bakaya");
              txs.forEach(t => totalDebt += Number(t.amount||0));
          }
      }

      totalsCustomersEl.textContent="Total Customers Bakaya: "+formatINR(+custTotal.toFixed(2));
      totalsSuppliersEl.textContent="Total Suppliers Bakaya: "+formatINR(+suppTotal.toFixed(2));
      if(totalsInvestmentEl) totalsInvestmentEl.textContent = "Total Investment (given to customers): " + formatINR(+totalInvestment.toFixed(2));
      if(totalsDebtEl) totalsDebtEl.textContent = "Total Debt (cash taken from suppliers): " + formatINR(+totalDebt.toFixed(2));
  }

  // ==========================================
  // --- MONTHLY & YEARLY VIEW LOGIC ---
  // ==========================================
  function initMonthlyView() { monthListContainer.style.display="block"; monthDetailContainer.style.display="none"; updateMonthYearDisplay(); renderMonthGrid(); }
  function updateMonthYearDisplay() { monthYearDisplay.textContent = currentMonthlyViewYear; }
  on(monthYearPrev, 'click', () => { currentMonthlyViewYear--; updateMonthYearDisplay(); renderMonthGrid(); });
  on(monthYearNext, 'click', () => { currentMonthlyViewYear++; updateMonthYearDisplay(); renderMonthGrid(); });

  function renderMonthGrid() { 
      monthGrid.innerHTML=""; 
      const ms=["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"]; 
      const dataMonths = new Set(DB.cashbook.filter(t=>new Date(t.date).getFullYear()===currentMonthlyViewYear).map(t=>new Date(t.date).getMonth()));
      ms.forEach((m,i)=>{ 
          const b=document.createElement("div"); b.className="month-card" + (dataMonths.has(i) ? " has-data" : ""); 
          b.textContent=m; b.onclick=()=>openMonthDetail(i); monthGrid.appendChild(b); 
      }); 
  }
  function openMonthDetail(idx){ currentMonthlyViewMonth=idx; monthListContainer.style.display="none"; monthDetailContainer.style.display="flex"; const ms=["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"]; monthDetailTitle.textContent=`${ms[idx]} ${currentMonthlyViewYear}`; renderMonthDetailData(); }
  on(backToMonthsBtn,'click',initMonthlyView); on(monthlySort,'change',renderMonthDetailData);

  function renderMonthDetailData(){
      const mIdx=currentMonthlyViewMonth, yr=currentMonthlyViewYear; const sort=monthlySort.value;
      const txs = DB.cashbook.filter(t => { const d=new Date(t.date); return d.getMonth()===mIdx && d.getFullYear()===yr; });
      let cashNet=0, onlineNet=0, grandTotal=0; const dailyData = {}; 

      txs.forEach(t => {
          const amt = parseFloat(t.amount); const val = t.dir==="in" ? amt : -amt; grandTotal += val;
          if(t.mode==="inhand") cashNet += val; else onlineNet += val;
          const day = parseInt(t.date.split('-')[2]);
          if(!dailyData[day]) dailyData[day] = { net: 0, txs: [] };
          dailyData[day].net += val; dailyData[day].txs.push(t);
      });
      
      monthlyCashTotal.textContent=formatINR(cashNet); monthlyCashTotal.style.color=cashNet>=0?"var(--success)":"var(--danger)";
      monthlyOnlineTotal.textContent=formatINR(onlineNet); monthlyOnlineTotal.style.color=onlineNet>=0?"var(--success)":"var(--danger)";
      monthlyGrandTotal.textContent=formatINR(grandTotal); monthlyGrandTotal.style.color=grandTotal>=0?"var(--success)":"var(--danger)";

      monthlyGraph.innerHTML=""; const days = Object.keys(dailyData).sort((a,b)=>a-b);
      if(days.length>0){
          const maxVal = Math.max(...Object.values(dailyData).map(d => Math.abs(d.net)));
          days.forEach(day => {
              const net = dailyData[day].net; const h = maxVal > 0 ? (Math.abs(net)/maxVal)*80 : 0;
              const w = document.createElement("div"); w.className="bar-wrapper";
              const tip = document.createElement("div"); tip.className="graph-tooltip"; tip.textContent=`${formatINR(net)} (${day}/${mIdx+1})`;
              const b = document.createElement("div"); b.className="graph-bar"; b.style.height=Math.max(h,4)+"%"; b.style.background=net>=0?"var(--success)":"var(--danger)";
              w.appendChild(tip); w.appendChild(b); monthlyGraph.appendChild(w);
          });
      } else { monthlyGraph.innerHTML="<div class='small'>No activity</div>"; }

      monthlyTxList.innerHTML=""; let listArr = Object.entries(dailyData).map(([d, data]) => ({ day: parseInt(d), net: data.net, txs: data.txs }));
      if(sort==="newest") listArr.sort((a,b)=>b.day-a.day); else if(sort==="oldest") listArr.sort((a,b)=>a.day-b.day); else if(sort==="highest") listArr.sort((a,b)=>b.net-a.net); else if(sort==="lowest") listArr.sort((a,b)=>a.net-b.net);
      listArr.forEach(item => {
          const row = document.createElement("div"); row.className="monthly-item"; const dStr = `${item.day}/${mIdx+1}/${yr}`;
          row.innerHTML = `<span>${dStr}</span><span style="font-weight:700; color:${item.net>=0?'var(--success)':'var(--danger)'}">${item.net>=0?'+':''}${formatINR(item.net)}</span>`;
          row.onclick = () => openDayDetail(dStr, item.txs); monthlyTxList.appendChild(row);
      });
  }
  
  function initYearlyView() { yearListContainer.style.display = "block"; yearDetailContainer.style.display = "none"; yearlyGridStartYear = Math.floor(new Date().getFullYear() / 10) * 10; updateYearlyNav(); renderYearGrid(); }
  function updateYearlyNav() { yearlyNavDisplay.textContent = `${yearlyGridStartYear} - ${yearlyGridStartYear + 11}`; }
  on(yearlyNavPrev, 'click', () => { yearlyGridStartYear -= 12; updateYearlyNav(); renderYearGrid(); });
  on(yearlyNavNext, 'click', () => { yearlyGridStartYear += 12; updateYearlyNav(); renderYearGrid(); });
  
  function renderYearGrid() {
      yearGrid.innerHTML = ""; const currentYear = new Date().getFullYear();
      for(let i=0; i<12; i++) {
          const y = yearlyGridStartYear + i; if(y > 2099) break; 
          const btn = document.createElement("div"); btn.className = "month-card"; btn.textContent = y;
          const hasData = DB.cashbook.some(t => new Date(t.date).getFullYear() === y);
          if(hasData) btn.className += " has-data";
          if(y === currentYear) btn.style.borderColor = "var(--accent)";
          btn.onclick = () => openYearDetail(y); yearGrid.appendChild(btn);
      }
  }
  function openYearDetail(year) { currentYearlyViewYear = year; yearListContainer.style.display = "none"; yearDetailContainer.style.display = "flex"; yearDetailTitle.textContent = year; renderYearDetailData(); }
  on(backToYearsBtn, 'click', initYearlyView); on(yearlySort, 'change', renderYearDetailData);
  
  function renderYearDetailData() {
      const year = currentYearlyViewYear; if(!year) return; const sort = yearlySort.value;
      const txs = DB.cashbook.filter(t => new Date(t.date).getFullYear() === year);
      let cashNet=0, onlineNet=0, grandTotal=0; const monthlyData = {}; 
      for(let i=0; i<12; i++) monthlyData[i] = { net: 0, label: ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"][i] };

      txs.forEach(t => {
          const amt = parseFloat(t.amount); const val = t.dir==="in" ? amt : -amt; grandTotal += val;
          if(t.mode==="inhand") cashNet += val; else onlineNet += val;
          const m = new Date(t.date).getMonth(); monthlyData[m].net += val;
      });
      
      yearlyCashTotal.textContent=formatINR(cashNet); yearlyCashTotal.style.color=cashNet>=0?"var(--success)":"var(--danger)";
      yearlyOnlineTotal.textContent=formatINR(onlineNet); yearlyOnlineTotal.style.color=onlineNet>=0?"var(--success)":"var(--danger)";
      yearlyGrandTotal.textContent=formatINR(grandTotal); yearlyGrandTotal.style.color=grandTotal>=0?"var(--success)":"var(--danger)";
      
      yearlyGraph.innerHTML = ""; const mIndices = Object.keys(monthlyData).map(Number).sort((a,b)=>a-b);
      const maxVal = Math.max(...Object.values(monthlyData).map(d => Math.abs(d.net)));
      
      mIndices.forEach(i => {
          const data = monthlyData[i];
          if(maxVal > 0) { 
              const h = (Math.abs(data.net)/maxVal)*80; const w = document.createElement("div"); w.className="bar-wrapper";
              const tip = document.createElement("div"); tip.className="graph-tooltip"; tip.textContent=`${formatINR(data.net)}`;
              const b = document.createElement("div"); b.className="graph-bar hollow"; b.style.height = (data.net !== 0 ? Math.max(h, 15) : 15) + "%"; 
              const color = data.net > 0 ? "var(--success)" : (data.net < 0 ? "var(--danger)" : "var(--muted)"); b.style.borderColor = color;
              const lbl = document.createElement("span"); lbl.className="bar-label-inside"; lbl.textContent = data.label; lbl.style.color = color;
              b.appendChild(lbl); w.appendChild(tip); w.appendChild(b); yearlyGraph.appendChild(w);
          } else {
               const w = document.createElement("div"); w.className="bar-wrapper"; const b = document.createElement("div"); b.className="graph-bar hollow"; 
               b.style.height = "15%"; b.style.borderColor = "var(--line)"; const lbl = document.createElement("span"); lbl.className="bar-label-inside"; 
               lbl.textContent = data.label; b.appendChild(lbl); w.appendChild(b); yearlyGraph.appendChild(w);
          }
      });
      
      yearlyTxList.innerHTML = ""; let listArr = Object.entries(monthlyData).map(([i, d]) => ({ idx: parseInt(i), net: d.net, label: d.label })).filter(x => x.net !== 0);
      if(sort==="newest") listArr.sort((a,b)=>b.idx-a.idx); else if(sort==="oldest") listArr.sort((a,b)=>a.idx-b.idx); else if(sort==="highest") listArr.sort((a,b)=>b.net-a.net); else if(sort==="lowest") listArr.sort((a,b)=>a.net-b.net);
      listArr.forEach(item => {
         const row = document.createElement("div"); row.className="monthly-item";
         row.innerHTML = `<span>${item.label}</span><span style="font-weight:700; color:${item.net>=0?'var(--success)':'var(--danger)'}">${item.net>=0?'+':''}${formatINR(item.net)}</span>`;
         yearlyTxList.appendChild(row);
      });
      if(listArr.length === 0) yearlyTxList.innerHTML = "<div class='small' style='padding:20px; text-align:center'>No data for this year</div>";
  }

  function openDayDetail(dateStr, txs) {
      dayDetailTitle.textContent = `Transactions on ${dateStr}`; dayTxList.innerHTML = "";
      txs.forEach(t => {
          const d = document.createElement("div"); d.className = "day-tx-item";
          d.innerHTML = `<span>${t.title||t.note||"-"} (${t.mode==='inhand'?'Cash':'Online'})</span><span style="font-weight:600; color:${t.dir==='in'?'var(--success)':'var(--danger)'}">${t.dir==='in'?'+':'-'}${formatINR(t.amount)}</span>`;
          dayTxList.appendChild(d);
      });
      dayDetailOverlay.classList.remove("hidden");
  }
  on(dayDetailClose, 'click', ()=> dayDetailOverlay.classList.add("hidden"));

  // ==========================================
  // --- PORTFOLIO SYSTEM LOGIC ---
  // ==========================================
  window.openPortModal = function(type, id = null) {
      portEditId.value = id || ""; portTypeHidden.value = type;
      portDate.value = getLocalIsoDate(); portShare.value = ""; portVal1.value = ""; portVal2.value = ""; portTotal.value = "";

      let entry = null;
      if (id) { entry = DB.portfolio[type].find(x => x.id === id); if (entry) { portDate.value = entry.date; portShare.value = entry.share; } }
      
      if(type === 'inv') {
          portModalTitle.textContent = id ? "Edit Investment" : "Add Investment";
          portLbl1.textContent = "Initial Value (₹)"; portLbl2.textContent = "Quantity"; portVal2Container.style.display = "block";
          if(entry) { portVal1.value = entry.val1; portVal2.value = entry.val2; portTotal.value = entry.total; }
      } 
      else if(type === 'div') {
          portModalTitle.textContent = id ? "Edit Dividend" : "Add Dividend";
          portLbl1.textContent = "Dividend Amount (₹)"; portVal2Container.style.display = "none";
          if(entry) { portVal1.value = entry.val1; portTotal.value = entry.total; }
      } 
      else if(type === 'sold') {
          portModalTitle.textContent = id ? "Edit Sold Asset" : "Add Sold Asset";
          portLbl1.textContent = "Quantity"; portLbl2.textContent = "Value per share (₹)"; portVal2Container.style.display = "block";
          if(entry) { portVal1.value = entry.val1; portVal2.value = entry.val2; portTotal.value = entry.total; }
      }
      
      if (id) { portEditActions.classList.remove("hidden"); } else { portEditActions.classList.add("hidden"); }
      portModalOverlay.classList.remove("hidden");
  }

  function calcPortTotal() {
      const type = portTypeHidden.value; const v1 = parseFloat(portVal1.value) || 0; const v2 = parseFloat(portVal2.value) || 0;
      if(type === 'inv') portTotal.value = (v1 * v2).toFixed(2);
      if(type === 'div') portTotal.value = (v1).toFixed(2);
      if(type === 'sold') portTotal.value = (v1 * v2).toFixed(2);
  }
  on(portVal1, 'input', calcPortTotal); on(portVal2, 'input', calcPortTotal);
  on(portModalCancel, 'click', () => portModalOverlay.classList.add("hidden"));
  
  on(portModalSave, 'click', () => {
      const type = portTypeHidden.value; const id = portEditId.value; const d = portDate.value; const s = portShare.value.trim();
      const v1 = parseFloat(portVal1.value) || 0; const v2 = parseFloat(portVal2.value) || 0; const tot = parseFloat(portTotal.value) || 0;
      
      if(!d || !s || v1 <= 0) return alert("Please fill all fields correctly.");
      if((type === 'inv' || type === 'sold') && v2 <= 0) return alert("Quantity must be greater than 0.");
      
      if(id) { const idx = DB.portfolio[type].findIndex(x => x.id === id); if(idx !== -1) { DB.portfolio[type][idx] = { id: id, date: d, share: s, val1: v1, val2: v2, total: tot }; } } 
      else { DB.portfolio[type].push({ id: uid("port"), date: d, share: s, val1: v1, val2: v2, total: tot }); }
      
      saveDB(); portModalOverlay.classList.add("hidden"); renderPortfolio();
  });
  
  on(portBtnDelete, 'click', () => {
      const type = portTypeHidden.value; const id = portEditId.value;
      if(confirm("Delete this entry entirely?")) { DB.portfolio[type] = DB.portfolio[type].filter(x => x.id !== id); saveDB(); portModalOverlay.classList.add("hidden"); renderPortfolio(); }
  });

  function renderPortfolio() {
      let invTot = 0; let divTot = 0; let soldTot = 0;

      // Render Investments
      const tbodyInv = document.getElementById('tbody-inv'); let invHtml = '';
      DB.portfolio.inv.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach((item, i) => {
          invTot += item.total;
          invHtml += `<tr onclick="openPortModal('inv', '${item.id}')"><td>${i+1}</td><td>${toDMY(item.date)}</td><td><b>${item.share}</b></td><td>${formatINR(item.val1)}</td><td>${item.val2}</td><td style="font-weight:700;">${formatINR(item.total)}</td></tr>`;
      });
      tbodyInv.innerHTML = invHtml || '<tr><td colspan="6" style="text-align:center; padding: 20px;">No entries yet</td></tr>';
      document.getElementById('total-inv').textContent = formatINR(invTot);

      // Render Dividends
      const tbodyDiv = document.getElementById('tbody-div'); let divHtml = '';
      DB.portfolio.div.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach((item, i) => {
          divTot += item.total;
          divHtml += `<tr onclick="openPortModal('div', '${item.id}')"><td>${i+1}</td><td>${toDMY(item.date)}</td><td><b>${item.share}</b></td><td style="font-weight:700;">${formatINR(item.total)}</td></tr>`;
      });
      tbodyDiv.innerHTML = divHtml || '<tr><td colspan="4" style="text-align:center; padding: 20px;">No entries yet</td></tr>';
      document.getElementById('total-div').textContent = formatINR(divTot);

      // Render Sold
      const tbodySold = document.getElementById('tbody-sold'); let soldHtml = '';
      DB.portfolio.sold.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach((item, i) => {
          soldTot += item.total;
          soldHtml += `<tr onclick="openPortModal('sold', '${item.id}')"><td>${i+1}</td><td>${toDMY(item.date)}</td><td><b>${item.share}</b></td><td>${item.val1}</td><td>${formatINR(item.val2)}</td><td style="font-weight:700;">${formatINR(item.total)}</td></tr>`;
      });
      tbodySold.innerHTML = soldHtml || '<tr><td colspan="6" style="text-align:center; padding: 20px;">No entries yet</td></tr>';
      document.getElementById('total-sold').textContent = formatINR(soldTot);

      // Current Asset Value Logic
      const currentAssetVal = invTot - soldTot;
      const cavEl = document.getElementById('current-asset-value');
      if(cavEl) {
          cavEl.textContent = formatINR(currentAssetVal);
          cavEl.style.color = currentAssetVal >= 0 ? "var(--success)" : "var(--danger)";
      }
  }

  on(document.getElementById('btn-export-portfolio'), 'click', () => {
      const activeTab = document.querySelector('.port-tab.active').getAttribute('data-target');
      if(activeTab === 'port-inv') {
          const rows = [["Date", "Shares", "Initial Value", "Quantity", "Total"]];
          DB.portfolio.inv.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach(i => { rows.push([toDMY(i.date), i.share, formatINR(i.val1), i.val2, formatINR(i.total)]); });
          openPDFDoc("Portfolio — Active Investments", "Exported Investment Report", rows);
      } 
      else if(activeTab === 'port-div') {
          const rows = [["Date", "Shares", "Dividend Value"]];
          DB.portfolio.div.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach(i => { rows.push([toDMY(i.date), i.share, formatINR(i.total)]); });
          openPDFDoc("Portfolio — Dividends", "Exported Dividend Report", rows);
      } 
      else if(activeTab === 'port-sold') {
          const rows = [["Date", "Shares", "Quantity", "Value per share", "Total value"]];
          DB.portfolio.sold.sort((a,b) => new Date(b.date) - new Date(a.date)).forEach(i => { rows.push([toDMY(i.date), i.share, i.val1, formatINR(i.val2), formatINR(i.total)]); });
          openPDFDoc("Portfolio — Sold Assets", "Exported Sold Assets Report", rows);
      }
  });

  // Initial Boot Sequence
  ensureDefaultUser(); refreshUserList(); loadDB();
  const localTodayIso = getLocalIsoDate();
  const d=document.getElementById("entry-date"); if(d) d.value=localTodayIso; 
  if(cashDateInput) cashDateInput.value = localTodayIso;
  renderList(); updateTotals(); hideDM(); renderCashbook(); renderPortfolio();
});
</script>
</body>
</html>
