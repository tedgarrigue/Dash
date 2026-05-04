<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tableau de bord — Portefeuille PEA</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;0,9..144,800;0,9..144,900;1,9..144,400&family=JetBrains+Mono:wght@300;400;500;600&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #f4ecdf;
    --bg-tint: #ede2cf;
    --surface: #faf3e6;
    --ink: #1a1a1a;
    --ink-soft: #4a4a4a;
    --ink-mute: #8a8278;
    --rule: #d4c4a8;
    --rule-soft: #e3d6bd;
    --gain: #2d6a4f;
    --gain-soft: #c5e0c8;
    --loss: #a02434;
    --loss-soft: #e8c5c5;
    --accent: #b8541f;
    --accent-deep: #7a3814;
    --highlight: #f7e094;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  html { -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }

  body {
    font-family: 'Inter', -apple-system, sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.5;
    font-size: 15px;
    background-image:
      radial-gradient(circle at 20% 0%, rgba(184, 84, 31, 0.04) 0%, transparent 50%),
      radial-gradient(circle at 80% 100%, rgba(45, 106, 79, 0.03) 0%, transparent 50%);
    min-height: 100vh;
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 32px 20px 80px;
  }

  /* === MASTHEAD === */
  .masthead {
    border-top: 3px solid var(--ink);
    border-bottom: 1px solid var(--ink);
    padding: 18px 0 14px;
    margin-bottom: 24px;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    flex-wrap: wrap;
    gap: 12px;
  }

  .masthead-left { display: flex; flex-direction: column; gap: 4px; }

  .edition {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--ink-mute);
  }

  h1.title {
    font-family: 'Fraunces', serif;
    font-weight: 800;
    font-size: clamp(32px, 6vw, 52px);
    line-height: 0.95;
    letter-spacing: -0.025em;
    font-style: italic;
  }

  h1.title .amp {
    font-weight: 400;
    font-style: italic;
    color: var(--accent);
  }

  .masthead-right {
    text-align: right;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-soft);
    letter-spacing: 0.05em;
  }

  .masthead-right .lead {
    font-size: 13px;
    color: var(--ink);
    font-weight: 500;
  }

  /* === SECTION HEADERS === */
  .section { margin-top: 48px; }

  .section-head {
    display: flex;
    align-items: baseline;
    gap: 16px;
    margin-bottom: 20px;
    border-bottom: 1px solid var(--rule);
    padding-bottom: 10px;
  }

  .section-num {
    font-family: 'Fraunces', serif;
    font-style: italic;
    font-weight: 400;
    font-size: 36px;
    color: var(--accent);
    line-height: 1;
  }

  .section-title {
    font-family: 'Fraunces', serif;
    font-size: 24px;
    font-weight: 600;
    letter-spacing: -0.01em;
    line-height: 1.1;
  }

  .section-kicker {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--ink-mute);
    margin-left: auto;
    align-self: flex-end;
  }

  /* === SUMMARY CARDS === */
  .summary-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1px;
    background: var(--rule);
    border: 1px solid var(--rule);
  }

  .stat {
    background: var(--surface);
    padding: 18px 16px;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .stat-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink-mute);
  }

  .stat-value {
    font-family: 'Fraunces', serif;
    font-size: 28px;
    font-weight: 600;
    line-height: 1.1;
    letter-spacing: -0.02em;
    font-variant-numeric: tabular-nums;
  }

  .stat-sub {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-soft);
    font-variant-numeric: tabular-nums;
  }

  .stat-sub.gain { color: var(--gain); }
  .stat-sub.loss { color: var(--loss); }

  /* === HOLDINGS TABLE === */
  .holdings {
    background: var(--surface);
    border: 1px solid var(--rule);
  }

  .holdings table {
    width: 100%;
    border-collapse: collapse;
    font-variant-numeric: tabular-nums;
  }

  .holdings thead th {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink-mute);
    text-align: right;
    padding: 12px 14px;
    border-bottom: 1px solid var(--rule);
    background: var(--bg-tint);
  }

  .holdings thead th:first-child { text-align: left; }

  .holdings tbody td {
    padding: 14px;
    border-bottom: 1px solid var(--rule-soft);
    font-size: 14px;
    text-align: right;
  }

  .holdings tbody td:first-child { text-align: left; }
  .holdings tbody tr:last-child td { border-bottom: none; }

  .holdings tbody tr:hover { background: var(--bg-tint); }

  .asset-name {
    font-weight: 500;
    color: var(--ink);
  }

  .asset-tag {
    display: inline-block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 2px 6px;
    margin-left: 6px;
    border-radius: 2px;
    background: var(--bg-tint);
    color: var(--ink-soft);
    border: 1px solid var(--rule);
    vertical-align: middle;
  }

  .asset-tag.etf { background: var(--gain-soft); color: var(--gain); border-color: var(--gain); }
  .asset-tag.spec { background: #f4d9c5; color: var(--accent-deep); border-color: var(--accent); }
  .asset-tag.fr { background: #e3e8f0; color: #2c4a6e; border-color: #b8c5d6; }

  .num { font-family: 'JetBrains Mono', monospace; font-size: 13px; }

  .perf-cell {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    font-weight: 500;
    white-space: nowrap;
  }

  .perf-cell.gain { color: var(--gain); }
  .perf-cell.loss { color: var(--loss); }

  .perf-cell::before {
    content: '';
    display: inline-block;
    width: 0;
    height: 0;
    margin-right: 6px;
    vertical-align: 1px;
  }

  .perf-cell.gain::before {
    border-left: 4px solid transparent;
    border-right: 4px solid transparent;
    border-bottom: 6px solid var(--gain);
  }

  .perf-cell.loss::before {
    border-left: 4px solid transparent;
    border-right: 4px solid transparent;
    border-top: 6px solid var(--loss);
  }

  .weight-bar {
    display: inline-block;
    width: 60px;
    height: 4px;
    background: var(--rule-soft);
    border-radius: 2px;
    overflow: hidden;
    vertical-align: middle;
    margin-right: 8px;
  }

  .weight-fill {
    height: 100%;
    background: var(--ink);
    border-radius: 2px;
  }

  .recent-badge {
    display: inline-block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    background: var(--highlight);
    color: var(--accent-deep);
    padding: 2px 6px;
    margin-left: 6px;
    border-radius: 2px;
    font-weight: 600;
    letter-spacing: 0.05em;
  }

  /* === ALLOCATION === */
  .allocation-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    align-items: start;
  }

  .alloc-chart-wrap {
    background: var(--surface);
    border: 1px solid var(--rule);
    padding: 24px;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .alloc-list {
    display: flex;
    flex-direction: column;
    gap: 0;
  }

  .alloc-row {
    display: grid;
    grid-template-columns: auto 1fr auto auto;
    gap: 12px;
    align-items: center;
    padding: 12px 0;
    border-bottom: 1px solid var(--rule-soft);
  }

  .alloc-row:last-child { border-bottom: none; }

  .alloc-dot {
    width: 12px;
    height: 12px;
    border-radius: 2px;
  }

  .alloc-name {
    font-size: 13px;
    font-weight: 500;
  }

  .alloc-value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    color: var(--ink-soft);
  }

  .alloc-pct {
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
    font-weight: 600;
    min-width: 56px;
    text-align: right;
  }

  /* === SIMULATOR === */
  .simulator {
    background: var(--surface);
    border: 1px solid var(--rule);
    padding: 28px 24px;
  }

  .sim-grid {
    display: grid;
    grid-template-columns: 320px 1fr;
    gap: 32px;
  }

  .sim-controls {
    display: flex;
    flex-direction: column;
    gap: 22px;
  }

  .control-group { display: flex; flex-direction: column; gap: 10px; }

  .control-label {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink-mute);
  }

  .control-value {
    font-family: 'Fraunces', serif;
    font-size: 22px;
    font-weight: 600;
    color: var(--ink);
    letter-spacing: -0.01em;
    font-variant-numeric: tabular-nums;
    text-transform: none;
  }

  input[type="range"] {
    -webkit-appearance: none;
    appearance: none;
    width: 100%;
    height: 4px;
    background: var(--rule);
    border-radius: 2px;
    outline: none;
  }

  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    appearance: none;
    width: 18px;
    height: 18px;
    background: var(--ink);
    border-radius: 50%;
    cursor: pointer;
    border: 3px solid var(--surface);
    box-shadow: 0 0 0 1px var(--ink);
  }

  input[type="range"]::-moz-range-thumb {
    width: 18px;
    height: 18px;
    background: var(--ink);
    border-radius: 50%;
    cursor: pointer;
    border: 3px solid var(--surface);
    box-shadow: 0 0 0 1px var(--ink);
  }

  .scenario-pills {
    display: flex;
    gap: 6px;
    flex-wrap: wrap;
  }

  .pill {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 6px 10px;
    border: 1px solid var(--rule);
    background: transparent;
    color: var(--ink-soft);
    cursor: pointer;
    transition: all 0.15s;
    border-radius: 2px;
  }

  .pill:hover { border-color: var(--ink); color: var(--ink); }
  .pill.active {
    background: var(--ink);
    color: var(--bg);
    border-color: var(--ink);
  }

  .sim-output {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .sim-result {
    background: var(--bg-tint);
    border: 1px solid var(--rule);
    padding: 18px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }

  .result-item { display: flex; flex-direction: column; gap: 4px; }

  .result-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink-mute);
  }

  .result-value {
    font-family: 'Fraunces', serif;
    font-size: 22px;
    font-weight: 700;
    line-height: 1.05;
    letter-spacing: -0.02em;
    font-variant-numeric: tabular-nums;
  }

  .result-value.accent { color: var(--accent-deep); }
  .result-value.gain { color: var(--gain); }

  .chart-wrap {
    background: var(--bg-tint);
    border: 1px solid var(--rule);
    padding: 16px;
  }

  /* === CONSIDERATIONS === */
  .considerations {
    columns: 2;
    column-gap: 32px;
    column-rule: 1px solid var(--rule);
  }

  .consid {
    break-inside: avoid;
    margin-bottom: 24px;
    padding-left: 0;
  }

  .consid-num {
    font-family: 'Fraunces', serif;
    font-style: italic;
    font-size: 14px;
    color: var(--accent);
    font-weight: 500;
  }

  .consid-title {
    font-family: 'Fraunces', serif;
    font-size: 18px;
    font-weight: 600;
    line-height: 1.2;
    margin: 4px 0 8px;
    letter-spacing: -0.01em;
  }

  .consid-body {
    font-size: 14px;
    line-height: 1.55;
    color: var(--ink-soft);
  }

  .consid-body strong { color: var(--ink); font-weight: 600; }

  .pull-quote {
    break-inside: avoid;
    border-top: 2px solid var(--ink);
    border-bottom: 2px solid var(--ink);
    padding: 18px 0;
    margin: 24px 0;
    font-family: 'Fraunces', serif;
    font-style: italic;
    font-size: 22px;
    line-height: 1.3;
    text-align: center;
    letter-spacing: -0.01em;
  }

  .pull-quote::before, .pull-quote::after {
    content: '"';
    color: var(--accent);
    font-size: 32px;
  }

  /* === DCA PLAN === */
  .dca-plan {
    background: var(--surface);
    border: 1px solid var(--rule);
    padding: 24px;
  }

  .plan-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0;
    margin-top: 12px;
  }

  .plan-col {
    padding: 18px 16px;
    border-right: 1px solid var(--rule);
    position: relative;
  }

  .plan-col:last-child { border-right: none; }

  .plan-col h4 {
    font-family: 'Fraunces', serif;
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 4px;
  }

  .plan-col .pct {
    font-family: 'JetBrains Mono', monospace;
    font-size: 28px;
    font-weight: 500;
    color: var(--accent);
    letter-spacing: -0.02em;
  }

  .plan-col .desc {
    font-size: 13px;
    color: var(--ink-soft);
    margin-top: 8px;
    line-height: 1.45;
  }

  /* === DISCLAIMER === */
  .disclaimer {
    margin-top: 48px;
    padding: 16px 18px;
    background: var(--bg-tint);
    border-left: 3px solid var(--accent);
    font-size: 12px;
    color: var(--ink-soft);
    line-height: 1.5;
    font-style: italic;
  }

  .disclaimer strong { color: var(--ink); font-style: normal; }

  /* === FOOTER === */
  .colophon {
    margin-top: 56px;
    padding-top: 20px;
    border-top: 1px solid var(--ink);
    display: flex;
    justify-content: space-between;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--ink-mute);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  /* === RESPONSIVE === */
  @media (max-width: 760px) {
    .container { padding: 20px 14px 60px; }
    .summary-grid { grid-template-columns: 1fr 1fr; }
    .allocation-grid { grid-template-columns: 1fr; }
    .sim-grid { grid-template-columns: 1fr; gap: 24px; }
    .sim-result { grid-template-columns: 1fr; }
    .considerations { columns: 1; }
    .plan-grid { grid-template-columns: 1fr; }
    .plan-col { border-right: none; border-bottom: 1px solid var(--rule); }
    .plan-col:last-child { border-bottom: none; }
    .holdings { overflow-x: auto; }
    .holdings table { min-width: 600px; }
    .pull-quote { font-size: 18px; }
    .stat-value { font-size: 22px; }
  }

  /* === Scrollable hint for mobile table === */
  .table-hint {
    display: none;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--ink-mute);
    text-align: right;
    padding: 6px 0 0;
  }
  @media (max-width: 760px) {
    .table-hint { display: block; }
  }
</style>
</head>
<body>
<div class="container">

  <!-- ========== MASTHEAD ========== -->
  <div class="masthead">
    <div class="masthead-left">
      <div class="edition">N° 01 · ÉDITION PERSONNELLE · PEA</div>
      <h1 class="title">Le Bilan <span class="amp">&</span> la Trajectoire</h1>
    </div>
    <div class="masthead-right">
      <div class="lead">Tableau de bord</div>
      <div id="today-date">—</div>
    </div>
  </div>

  <!-- ========== SECTION 1 — ÉTAT DU PORTEFEUILLE ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">I.</div>
      <div class="section-title">État du portefeuille</div>
      <div class="section-kicker">Vue synthétique</div>
    </div>

    <div class="summary-grid">
      <div class="stat">
        <div class="stat-label">Valeur totale</div>
        <div class="stat-value" id="total-value">—</div>
        <div class="stat-sub">Hors Hopscotch (valeur masquée)</div>
      </div>
      <div class="stat">
        <div class="stat-label">Plus-value latente</div>
        <div class="stat-value" id="total-gain">—</div>
        <div class="stat-sub gain" id="total-gain-pct">—</div>
      </div>
      <div class="stat">
        <div class="stat-label">Lignes</div>
        <div class="stat-value" id="lines-count">—</div>
        <div class="stat-sub">Dont 2 ETF, 7 actions</div>
      </div>
      <div class="stat">
        <div class="stat-label">Apports récents</div>
        <div class="stat-value">+900 €</div>
        <div class="stat-sub">MSCI World &middot; S&amp;P 500</div>
      </div>
    </div>
  </div>

  <!-- ========== SECTION 2 — DÉTAIL DES POSITIONS ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">II.</div>
      <div class="section-title">Détail des positions</div>
      <div class="section-kicker">Triées par valeur</div>
    </div>

    <div class="holdings">
      <table>
        <thead>
          <tr>
            <th>Actif</th>
            <th>Valeur</th>
            <th>Poids</th>
            <th>Performance</th>
          </tr>
        </thead>
        <tbody id="holdings-tbody"></tbody>
      </table>
    </div>
    <div class="table-hint">↔ faites glisser pour voir toutes les colonnes</div>
  </div>

  <!-- ========== SECTION 3 — ALLOCATION ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">III.</div>
      <div class="section-title">Allocation par typologie</div>
      <div class="section-kicker">Diversification</div>
    </div>

    <div class="allocation-grid">
      <div class="alloc-chart-wrap">
        <svg id="donut" viewBox="0 0 200 200" width="100%" style="max-width:300px;"></svg>
      </div>
      <div class="alloc-list" id="alloc-list"></div>
    </div>
  </div>

  <!-- ========== SECTION 4 — SIMULATEUR ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">IV.</div>
      <div class="section-title">Simulateur — Intérêts composés</div>
      <div class="section-kicker">Long terme</div>
    </div>

    <div class="simulator">
      <div class="sim-grid">

        <div class="sim-controls">
          <div class="control-group">
            <div class="control-label">
              <span>Capital initial</span>
              <span class="control-value" id="lbl-initial">13 558 €</span>
            </div>
            <input type="range" id="initial" min="0" max="50000" step="500" value="13558">
          </div>

          <div class="control-group">
            <div class="control-label">
              <span>Versement mensuel</span>
              <span class="control-value" id="lbl-monthly">300 €</span>
            </div>
            <input type="range" id="monthly" min="0" max="2000" step="50" value="300">
          </div>

          <div class="control-group">
            <div class="control-label">
              <span>Horizon</span>
              <span class="control-value" id="lbl-years">25 ans</span>
            </div>
            <input type="range" id="years" min="1" max="40" step="1" value="25">
          </div>

          <div class="control-group">
            <div class="control-label">
              <span>Rendement annuel</span>
              <span class="control-value" id="lbl-rate">7,0 %</span>
            </div>
            <input type="range" id="rate" min="2" max="12" step="0.5" value="7">
            <div class="scenario-pills">
              <button class="pill" data-rate="4">Prudent 4%</button>
              <button class="pill active" data-rate="7">Marché 7%</button>
              <button class="pill" data-rate="9">Optimiste 9%</button>
            </div>
          </div>
        </div>

        <div class="sim-output">
          <div class="sim-result">
            <div class="result-item">
              <div class="result-label">Capital final</div>
              <div class="result-value accent" id="res-final">—</div>
            </div>
            <div class="result-item">
              <div class="result-label">Versé au total</div>
              <div class="result-value" id="res-invested">—</div>
            </div>
            <div class="result-item">
              <div class="result-label">Intérêts générés</div>
              <div class="result-value gain" id="res-interest">—</div>
            </div>
          </div>

          <div class="chart-wrap">
            <svg id="growth-chart" viewBox="0 0 600 280" width="100%" preserveAspectRatio="xMidYMid meet"></svg>
          </div>
        </div>

      </div>
    </div>
  </div>

  <!-- ========== SECTION 5 — PLAN D'INVESTISSEMENT ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">V.</div>
      <div class="section-title">Cadre d'investissement long terme</div>
      <div class="section-kicker">Une grille de lecture</div>
    </div>

    <div class="dca-plan">
      <p style="font-size: 14px; color: var(--ink-soft); margin-bottom: 8px; max-width: 700px;">
        Une répartition <strong style="color:var(--ink)">cœur–satellite</strong> pour orienter vos prochains versements mensuels.
        Les pourcentages sont une grille de réflexion, pas une prescription.
      </p>
      <div class="plan-grid">
        <div class="plan-col">
          <div class="pct">70 %</div>
          <h4>Cœur — ETF mondiaux</h4>
          <div class="desc">MSCI World, S&amp;P 500 (capitalisant). Diversification automatique sur 1 500+ entreprises. Le moteur silencieux du portefeuille.</div>
        </div>
        <div class="plan-col">
          <div class="pct">20 %</div>
          <h4>Satellites — convictions</h4>
          <div class="desc">Vos actions individuelles à conviction (Air Liquide, Safran, Dassault…). Limiter chaque ligne à 5–7 % du total.</div>
        </div>
        <div class="plan-col">
          <div class="pct">10 %</div>
          <h4>Spéculatif — optionnel</h4>
          <div class="desc">Ce qui est imprévisible (small caps, paris). Argent dont la perte totale n'affecterait pas le projet long terme.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- ========== SECTION 6 — PISTES DE RÉFLEXION ========== -->
  <div class="section">
    <div class="section-head">
      <div class="section-num">VI.</div>
      <div class="section-title">Pistes de réflexion</div>
      <div class="section-kicker">À votre discrétion</div>
    </div>

    <div class="considerations">

      <div class="consid">
        <div class="consid-num">i.</div>
        <div class="consid-title">Le cœur ETF s'étoffe — bonne direction</div>
        <div class="consid-body">
          Vos derniers apports (<strong>+600 € MSCI World, +300 € S&amp;P 500</strong>) renforcent le socle indiciel.
          Avec ces ajouts, les ETF pèsent désormais plus de la moitié du portefeuille — la base d'un compounding tranquille sur 20–30 ans.
        </div>
      </div>

      <div class="consid">
        <div class="consid-num">ii.</div>
        <div class="consid-title">Recouvrement S&amp;P 500 / MSCI World</div>
        <div class="consid-body">
          Le MSCI World contient déjà ~70 % d'actions américaines, dont la plupart figurent dans le S&amp;P 500.
          <strong>Concentrer sur un seul des deux</strong> simplifie le suivi sans sacrifier la diversification.
          Le MSCI World est le plus universel ; le S&amp;P 500 est plus concentré sur les méga-caps US.
        </div>
      </div>

      <div class="consid">
        <div class="consid-num">iii.</div>
        <div class="consid-title">Les pertes lourdes : Novo-Nordisk, Hopscotch</div>
        <div class="consid-body">
          Novo-Nordisk (-26,72 %) et Hopscotch (-26,55 %) sont vos plus gros reculs. Avant tout arbitrage,
          posez la question simple : <strong>« Si je n'avais pas la position, l'achèterais-je aujourd'hui ? »</strong>
          Si la réponse est non, c'est un signal. Si c'est oui, le marché vous offre un rabais.
        </div>
      </div>

      <div class="consid">
        <div class="consid-num">iv.</div>
        <div class="consid-title">DCA : la régularité bat le timing</div>
        <div class="consid-body">
          Le <em>Dollar-Cost Averaging</em> — investir un montant fixe chaque mois quel que soit le marché —
          lisse le coût d'achat et neutralise l'émotion. Sur 20 ans de S&amp;P 500, manquer les 10 meilleures séances
          divise le rendement par deux. Rester investi, toujours.
        </div>
      </div>

      <div class="consid">
        <div class="consid-num">v.</div>
        <div class="consid-title">Le PEA, votre meilleur allié fiscal</div>
        <div class="consid-body">
          Après <strong>5 ans de détention</strong>, plus-values exonérées d'impôt sur le revenu (17,2 % de prélèvements
          sociaux uniquement). Plafond : 150 000 €. À ce stade, capitaliser est plus rentable que d'arbitrer fréquemment.
        </div>
      </div>

      <div class="consid">
        <div class="consid-num">vi.</div>
        <div class="consid-title">Solocal : +37,88 %, mais…</div>
        <div class="consid-body">
          Belle performance, mais ce type de small cap connaît des amplitudes spectaculaires dans les deux sens.
          <strong>Encaisser une partie de la plus-value</strong> et la redéployer vers le cœur ETF est une option
          pour cristalliser le gain sans sortir du marché.
        </div>
      </div>

    </div>

    <div class="pull-quote">
      Le temps dans le marché bat largement le timing du marché.
    </div>
  </div>

  <!-- ========== DISCLAIMER ========== -->
  <div class="disclaimer">
    <strong>Note importante.</strong> Ce tableau de bord est un outil personnel d'analyse et de simulation.
    Je ne suis pas conseiller en investissement financier. Les performances passées ne préjugent pas des
    performances futures. Les rendements simulés sont des hypothèses, pas des promesses. Toute décision
    relève de votre responsabilité et idéalement d'un échange avec un CGP indépendant si l'enjeu le justifie.
  </div>

  <!-- ========== COLOPHON ========== -->
  <div class="colophon">
    <div>PORTEFEUILLE PEA · ANALYSE PERSONNELLE</div>
    <div id="footer-date">—</div>
  </div>

</div>

<script>
// ============= DATA =============
// Holdings AFTER recent contributions (+600 MSCI World, +300 S&P 500)
const holdings = [
  { name: "S&P 500 EUR (Acc)", value: 6127.44, perf: 6.13, type: "etf", tagLabel: "ETF" },
  { name: "Air Liquide", value: 1829.60, perf: 16.31, type: "fr", tagLabel: "FR" },
  { name: "Safran", value: 1624.80, perf: 0.38, type: "fr", tagLabel: "FR" },
  { name: "TotalEnergies", value: 1177.35, perf: 30.39, type: "fr", tagLabel: "FR" },
  { name: "Dassault Systèmes", value: 1161.44, perf: 4.58, type: "fr", tagLabel: "FR" },
  { name: "MSCI World Swap PEA", value: 800.64, perf: 3.59, type: "etf", tagLabel: "ETF" },
  { name: "Solocal Group", value: 464.55, perf: 37.88, type: "spec", tagLabel: "SPEC" },
  { name: "Thales", value: 229.90, perf: -9.91, type: "fr", tagLabel: "FR" },
  { name: "Novo-Nordisk (B)", value: 142.78, perf: -26.72, type: "intl", tagLabel: "EU" },
];

const recentlyAdded = new Set(["S&P 500 EUR (Acc)", "MSCI World Swap PEA"]);

// ============= UTILITIES =============
const fmtEur = (n, dec=0) => new Intl.NumberFormat('fr-FR', {
  minimumFractionDigits: dec, maximumFractionDigits: dec
}).format(n) + ' €';

const fmtEurSmart = (n) => {
  if (Math.abs(n) >= 1000) return fmtEur(Math.round(n));
  return fmtEur(n, 2);
};

const fmtPct = (n) => (n >= 0 ? '+' : '') + n.toFixed(2).replace('.', ',') + ' %';

// ============= TODAY =============
const today = new Date();
const monthNames = ['janvier','février','mars','avril','mai','juin','juillet','août','septembre','octobre','novembre','décembre'];
const dateStr = `${today.getDate()} ${monthNames[today.getMonth()]} ${today.getFullYear()}`;
document.getElementById('today-date').textContent = dateStr.toUpperCase();
document.getElementById('footer-date').textContent = dateStr.toUpperCase();

// ============= SUMMARY =============
const totalValue = holdings.reduce((s, h) => s + h.value, 0);

// Estimate purchase value (current / (1+perf%))
const totalCost = holdings.reduce((s, h) => s + (h.value / (1 + h.perf/100)), 0);
const totalGain = totalValue - totalCost;
const totalGainPct = (totalGain / totalCost) * 100;

document.getElementById('total-value').textContent = fmtEur(totalValue, 0);
document.getElementById('total-gain').textContent = (totalGain >= 0 ? '+' : '') + fmtEur(Math.round(totalGain));
const gpct = document.getElementById('total-gain-pct');
gpct.textContent = fmtPct(totalGainPct) + ' moyen pondéré';
gpct.className = 'stat-sub ' + (totalGain >= 0 ? 'gain' : 'loss');
document.getElementById('lines-count').textContent = holdings.length;

// ============= HOLDINGS TABLE =============
const tbody = document.getElementById('holdings-tbody');
holdings.forEach(h => {
  const weight = (h.value / totalValue) * 100;
  const tagClass = h.type === 'etf' ? 'etf' : (h.type === 'spec' ? 'spec' : 'fr');
  const recentBadge = recentlyAdded.has(h.name) ? '<span class="recent-badge">+ apport</span>' : '';
  const perfClass = h.perf >= 0 ? 'gain' : 'loss';

  const tr = document.createElement('tr');
  tr.innerHTML = `
    <td>
      <span class="asset-name">${h.name}</span>
      <span class="asset-tag ${tagClass}">${h.tagLabel}</span>
      ${recentBadge}
    </td>
    <td class="num">${fmtEur(h.value, 2)}</td>
    <td>
      <span class="weight-bar"><span class="weight-fill" style="width:${weight*2}%"></span></span>
      <span class="num">${weight.toFixed(1).replace('.', ',')} %</span>
    </td>
    <td class="perf-cell ${perfClass}">${fmtPct(h.perf)}</td>
  `;
  tbody.appendChild(tr);
});

// ============= ALLOCATION DONUT =============
const allocations = [
  { label: 'ETF mondiaux',     color: '#2d6a4f', value: holdings.filter(h => h.type === 'etf').reduce((s,h) => s+h.value, 0) },
  { label: 'Actions FR',       color: '#2c4a6e', value: holdings.filter(h => h.type === 'fr').reduce((s,h) => s+h.value, 0) },
  { label: 'Spéculatif',       color: '#b8541f', value: holdings.filter(h => h.type === 'spec').reduce((s,h) => s+h.value, 0) },
  { label: 'International EU', color: '#7a3814', value: holdings.filter(h => h.type === 'intl').reduce((s,h) => s+h.value, 0) },
];

const totalAlloc = allocations.reduce((s,a) => s+a.value, 0);
const cx = 100, cy = 100, rOuter = 80, rInner = 50;

function arc(startAng, endAng, r) {
  const x1 = cx + r * Math.cos(startAng);
  const y1 = cy + r * Math.sin(startAng);
  const x2 = cx + r * Math.cos(endAng);
  const y2 = cy + r * Math.sin(endAng);
  const large = endAng - startAng > Math.PI ? 1 : 0;
  return { x1, y1, x2, y2, large };
}

const donut = document.getElementById('donut');
let cumAng = -Math.PI / 2;

allocations.forEach(a => {
  const ang = (a.value / totalAlloc) * 2 * Math.PI;
  const startAng = cumAng;
  const endAng = cumAng + ang;
  const outer = arc(startAng, endAng, rOuter);
  const inner = arc(startAng, endAng, rInner);

  const path = `
    M ${outer.x1} ${outer.y1}
    A ${rOuter} ${rOuter} 0 ${outer.large} 1 ${outer.x2} ${outer.y2}
    L ${inner.x2} ${inner.y2}
    A ${rInner} ${rInner} 0 ${outer.large} 0 ${inner.x1} ${inner.y1}
    Z
  `;

  const p = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  p.setAttribute('d', path);
  p.setAttribute('fill', a.color);
  p.setAttribute('stroke', 'var(--surface)');
  p.setAttribute('stroke-width', '2');
  donut.appendChild(p);

  cumAng = endAng;
});

// Center text
const total = document.createElementNS('http://www.w3.org/2000/svg', 'text');
total.setAttribute('x', cx);
total.setAttribute('y', cy - 4);
total.setAttribute('text-anchor', 'middle');
total.setAttribute('font-family', 'Fraunces, serif');
total.setAttribute('font-weight', '600');
total.setAttribute('font-size', '18');
total.setAttribute('fill', 'var(--ink)');
total.textContent = (totalValue/1000).toFixed(1).replace('.', ',') + 'k€';
donut.appendChild(total);

const totalSub = document.createElementNS('http://www.w3.org/2000/svg', 'text');
totalSub.setAttribute('x', cx);
totalSub.setAttribute('y', cy + 14);
totalSub.setAttribute('text-anchor', 'middle');
totalSub.setAttribute('font-family', 'JetBrains Mono, monospace');
totalSub.setAttribute('font-size', '8');
totalSub.setAttribute('letter-spacing', '0.15em');
totalSub.setAttribute('fill', 'var(--ink-mute)');
totalSub.textContent = 'TOTAL';
donut.appendChild(totalSub);

// Legend list
const allocList = document.getElementById('alloc-list');
allocations.forEach(a => {
  const pct = (a.value / totalAlloc) * 100;
  const row = document.createElement('div');
  row.className = 'alloc-row';
  row.innerHTML = `
    <div class="alloc-dot" style="background:${a.color}"></div>
    <div class="alloc-name">${a.label}</div>
    <div class="alloc-value">${fmtEur(Math.round(a.value))}</div>
    <div class="alloc-pct">${pct.toFixed(1).replace('.', ',')} %</div>
  `;
  allocList.appendChild(row);
});

// ============= COMPOUND INTEREST SIMULATOR =============
const initialEl = document.getElementById('initial');
const monthlyEl = document.getElementById('monthly');
const yearsEl = document.getElementById('years');
const rateEl = document.getElementById('rate');

const lblInitial = document.getElementById('lbl-initial');
const lblMonthly = document.getElementById('lbl-monthly');
const lblYears = document.getElementById('lbl-years');
const lblRate = document.getElementById('lbl-rate');

function simulate() {
  const P = parseFloat(initialEl.value);
  const PMT = parseFloat(monthlyEl.value);
  const years = parseInt(yearsEl.value);
  const annualRate = parseFloat(rateEl.value) / 100;
  const monthlyRate = annualRate / 12;
  const months = years * 12;

  // Build year-by-year series
  const yearSeries = [];
  yearSeries.push({ year: 0, value: P, invested: P });

  let value = P;
  let invested = P;
  for (let m = 1; m <= months; m++) {
    value = value * (1 + monthlyRate) + PMT;
    invested += PMT;
    if (m % 12 === 0) {
      yearSeries.push({ year: m / 12, value, invested });
    }
  }

  const finalValue = value;
  const totalInvested = invested;
  const interest = finalValue - totalInvested;

  // Update labels
  lblInitial.textContent = fmtEur(P);
  lblMonthly.textContent = fmtEur(PMT);
  lblYears.textContent = years + ' an' + (years > 1 ? 's' : '');
  lblRate.textContent = annualRate.toFixed(3).replace(/0$/, '').replace('.', ',') * 1 + ' %';
  lblRate.textContent = (annualRate * 100).toFixed(1).replace('.', ',') + ' %';

  // Update results
  document.getElementById('res-final').textContent = fmtEurSmart(finalValue);
  document.getElementById('res-invested').textContent = fmtEurSmart(totalInvested);
  document.getElementById('res-interest').textContent = '+ ' + fmtEurSmart(interest);

  // Update chart
  drawGrowthChart(yearSeries);

  // Update scenario pills
  document.querySelectorAll('.pill').forEach(p => {
    p.classList.toggle('active', parseFloat(p.dataset.rate) === parseFloat(rateEl.value));
  });
}

// ============= GROWTH CHART =============
function drawGrowthChart(series) {
  const svg = document.getElementById('growth-chart');
  svg.innerHTML = '';

  const W = 600, H = 280;
  const ML = 60, MR = 20, MT = 20, MB = 36;
  const innerW = W - ML - MR;
  const innerH = H - MT - MB;

  const maxVal = Math.max(...series.map(s => s.value));
  const minVal = 0;

  const xScale = (i) => ML + (i / (series.length - 1)) * innerW;
  const yScale = (v) => MT + innerH - ((v - minVal) / (maxVal - minVal)) * innerH;

  // Grid lines
  const ticks = 4;
  for (let i = 0; i <= ticks; i++) {
    const y = MT + (i / ticks) * innerH;
    const v = maxVal - (i / ticks) * maxVal;
    const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
    line.setAttribute('x1', ML);
    line.setAttribute('x2', W - MR);
    line.setAttribute('y1', y);
    line.setAttribute('y2', y);
    line.setAttribute('stroke', '#d4c4a8');
    line.setAttribute('stroke-width', '0.5');
    line.setAttribute('stroke-dasharray', '2,2');
    svg.appendChild(line);

    const txt = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    txt.setAttribute('x', ML - 8);
    txt.setAttribute('y', y + 3);
    txt.setAttribute('text-anchor', 'end');
    txt.setAttribute('font-family', 'JetBrains Mono, monospace');
    txt.setAttribute('font-size', '9');
    txt.setAttribute('fill', '#8a8278');
    txt.textContent = (v >= 1000 ? (v/1000).toFixed(0) + 'k' : v.toFixed(0)) + '€';
    svg.appendChild(txt);
  }

  // X-axis labels (years)
  const xTicks = Math.min(8, series.length);
  for (let i = 0; i <= xTicks; i++) {
    const idx = Math.round((i / xTicks) * (series.length - 1));
    const x = xScale(idx);
    const txt = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    txt.setAttribute('x', x);
    txt.setAttribute('y', H - MB + 18);
    txt.setAttribute('text-anchor', 'middle');
    txt.setAttribute('font-family', 'JetBrains Mono, monospace');
    txt.setAttribute('font-size', '9');
    txt.setAttribute('fill', '#8a8278');
    txt.textContent = 'an ' + series[idx].year;
    svg.appendChild(txt);
  }

  // Invested area (lower)
  let pathInvested = `M ${xScale(0)} ${yScale(0)} `;
  series.forEach((s, i) => { pathInvested += `L ${xScale(i)} ${yScale(s.invested)} `; });
  pathInvested += `L ${xScale(series.length - 1)} ${yScale(0)} Z`;
  const pInv = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  pInv.setAttribute('d', pathInvested);
  pInv.setAttribute('fill', '#b8541f');
  pInv.setAttribute('opacity', '0.18');
  svg.appendChild(pInv);

  // Value area (upper, shows compound growth)
  let pathValue = `M ${xScale(0)} ${yScale(series[0].invested)} `;
  series.forEach((s, i) => { pathValue += `L ${xScale(i)} ${yScale(s.value)} `; });
  for (let i = series.length - 1; i >= 0; i--) {
    pathValue += `L ${xScale(i)} ${yScale(series[i].invested)} `;
  }
  pathValue += 'Z';
  const pVal = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  pVal.setAttribute('d', pathValue);
  pVal.setAttribute('fill', '#2d6a4f');
  pVal.setAttribute('opacity', '0.22');
  svg.appendChild(pVal);

  // Lines
  let lineInv = '';
  series.forEach((s, i) => { lineInv += (i === 0 ? 'M ' : 'L ') + xScale(i) + ' ' + yScale(s.invested) + ' '; });
  const lInv = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  lInv.setAttribute('d', lineInv);
  lInv.setAttribute('fill', 'none');
  lInv.setAttribute('stroke', '#b8541f');
  lInv.setAttribute('stroke-width', '1.5');
  svg.appendChild(lInv);

  let lineVal = '';
  series.forEach((s, i) => { lineVal += (i === 0 ? 'M ' : 'L ') + xScale(i) + ' ' + yScale(s.value) + ' '; });
  const lVal = document.createElementNS('http://www.w3.org/2000/svg', 'path');
  lVal.setAttribute('d', lineVal);
  lVal.setAttribute('fill', 'none');
  lVal.setAttribute('stroke', '#2d6a4f');
  lVal.setAttribute('stroke-width', '2.5');
  svg.appendChild(lVal);

  // End label
  const lastX = xScale(series.length - 1);
  const lastY = yScale(series[series.length - 1].value);
  const endDot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
  endDot.setAttribute('cx', lastX);
  endDot.setAttribute('cy', lastY);
  endDot.setAttribute('r', '4');
  endDot.setAttribute('fill', '#2d6a4f');
  svg.appendChild(endDot);

  // Legend
  const lg = document.createElementNS('http://www.w3.org/2000/svg', 'g');
  lg.innerHTML = `
    <rect x="${ML}" y="${MT - 4}" width="10" height="2" fill="#2d6a4f"/>
    <text x="${ML + 16}" y="${MT}" font-family="JetBrains Mono, monospace" font-size="9" fill="#1a1a1a">VALEUR</text>
    <rect x="${ML + 90}" y="${MT - 4}" width="10" height="2" fill="#b8541f"/>
    <text x="${ML + 106}" y="${MT}" font-family="JetBrains Mono, monospace" font-size="9" fill="#1a1a1a">VERSÉ</text>
  `;
  svg.appendChild(lg);
}

// ============= EVENT LISTENERS =============
[initialEl, monthlyEl, yearsEl, rateEl].forEach(el => el.addEventListener('input', simulate));

document.querySelectorAll('.pill').forEach(p => {
  p.addEventListener('click', () => {
    rateEl.value = p.dataset.rate;
    simulate();
  });
});

// Initial render
simulate();
</script>

</body>
</html>
