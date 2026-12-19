# Thejamroom
Together jammen

<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>De Open Browser Klank-Box</title>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    :root {
      --bg: #0f1210;
      --panel: #171c19;
      --panel-2: #1f2722;
      --text: #eef2ee;
      --muted: #a3b0a6;
      --accent: #7ec49b;
      --accent-soft: rgba(126, 196, 155, 0.16);
      --warn: #e0a958;
      --err: #e07a67;
      --border: rgba(255, 255, 255, 0.1);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, #1b241e 0%, var(--bg) 60%);
      color: var(--text);
      min-height: 100vh;
      padding: 14px;
    }
    .wrap {
      max-width: 800px;
      margin: 0 auto;
      display: grid;
      gap: 12px;
    }
    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 15px;
    }
    h1 { margin: 0 0 4px; font-size: 1.3rem; }
    h2 { margin: 0 0 8px; font-size: 1rem; }
    p { margin: 0; color: var(--muted); line-height: 1.45; font-size: 0.92rem; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 10px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 8px; }
    button, input[type="text"] {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 13px;
      font-size: 0.92rem;
    }
    button { cursor: pointer; }
    button.primary {
      background: var(--accent);
      color: #0b140f;
      border-color: transparent;
      font-weight: 600;
    }
    button.active {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: #d8f5e3;
    }
    input[type="text"] { flex: 1; min-width: 170px; }
    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 10px;
      border-radius: 999px;
      background: var(--panel-2);
      border: 1px solid var(--border);
      font-size: 0.82rem;
      color: var(--muted);
    }
    .dot {
      width: 9px; height: 9px; border-radius: 50%;
      background: #637067;
    }
    .dot.live { background: var(--accent); box-shadow: 0 0 10px var(--accent); }
    .seat, .box-tile {
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
    }
    .box-tile.selected { border-color: var(--accent); background: var(--accent-soft); }
    .seat-title { font-weight: 600; margin-bottom: 4px; }
    label { display: grid; gap: 6px; font-size: 0.86rem; color: var(--muted); }
    input[type="range"] { width: 100%; accent-color: var(--accent); }
    .note {
      font-size: 0.84rem;
      color: var(--warn);
      background: rgba(224, 169, 88, 0.1);
      border: 1px solid rgba(224, 169, 88, 0.25);
      border-radius: 12px;
      padding: 10px 12px;
      margin-top: 10px;
    }
    .diag {
      display: none;
      margin-top: 10px;
      font-size: 0.84rem;
      color: #f6c9c0;
      background: rgba(224, 122, 103, 0.12);
      border: 1px solid rgba(224, 122, 103, 0.35);
      border-radius: 12px;
      padding: 10px 12px;
      line-height: 1.45;
    }
    .diag.show { display: block; }
    .bench {
      margin-top: 10px;
      font-size: 0.85rem;
      color: var(--muted);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      align-items: center;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <div class="row" style="justify-content: space-between; margin-bottom: 6px;">
        <div>
          <h1 id="boxTitle">Box 1 · Open Klank-Box</h1>
          <p>Tegelijk jammen op één anker · 2 stoelen + wachtbank · Eigen mic-monitor
