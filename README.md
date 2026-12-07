```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Petualangan ASAS Bahasa Indonesia — 45 Soal PG + 5 Esai Auto-Deteksi</title>
  <style>
    /* =====================================================================
       1. VARIABEL TEMA & SISTEM 5 WARNA STATUS NOMOR (MANDIRI TANPA CDN)
       ===================================================================== */
    :root {
      --bg-page: #f4f6fb;
      --bg-card: #ffffff;
      --text-main: #0f172a;
      --text-muted: #475569;
      --border-soft: #e2e8f0;
      --accent: #4f46e5;
      --accent-dark: #3730a3;

      /* 5 Warna Wajib Status Nomor 1–50 */
      --st-untouched: #ffffff;       /* Putih: Belum pernah disentuh */
      --st-untouched-bd: #cbd5e1;
      --st-unanswered: #0f172a;      /* Hitam: Sudah disentuh tapi belum terjawab */
      --st-correct: #16a34a;         /* Hijau: Benar */
      --st-partial: #f97316;         /* Jingga: Setengah / sebagian benar */
      --st-wrong: #dc2626;           /* Merah: Salah */
    }

    @keyframes floatUpBadge {
      0% {
        opacity: 0;
        transform: translateY(10px) scale(0.92);
      }
      18% {
        opacity: 1;
        transform: translateY(0) scale(1.04);
      }
      82% {
        opacity: 1;
        transform: translateY(-22px) scale(1);
      }
      100% {
        opacity: 0;
        transform: translateY(-38px) scale(0.95);
      }
    }

    @keyframes confettiFall {
      0% {
        opacity: 1;
        transform: translateY(-10px) rotate(0deg);
      }
      100% {
        opacity: 0;
        transform: translateY(140px) rotate(260deg);
      }
    }

    @keyframes mascotBounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-3px); }
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-main);
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    button, input, textarea {
      font-family: inherit;
      touch-action: manipulation;
    }

    .hidden {
      display: none !important;
    }

    /* =====================================================================
       2. HUD ATAS RINGKAS BERGAYA PETUALANGAN / RPG
       ===================================================================== */
    .hud-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: rgba(255, 255, 255, 0.97);
      border-bottom: 1px solid var(--border-soft);
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.05);
    }

    .hud-inner {
      max-width: 980px;
      margin: 0 auto;
      padding: 8px 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .hud-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .hud-brand {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .hud-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, #6366f1, #7c3aed);
      color: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 16px;
      font-weight: 900;
      flex-shrink: 0;
    }

    .hud-title-col {
      display: flex;
      flex-direction: column;
      gap: 2px;
      min-width: 0;
    }

    .hud-title {
      font-size: 13.5px;
      font-weight: 900;
      color: var(--text-main);
      line-height: 1.15;
    }

    .hud-badges {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-wrap: wrap;
    }

    .rank-pill {
      font-size: 10px;
      font-weight: 800;
      padding: 1px 7px;
      border-radius: 999px;
      background: #fef3c7;
      color: #78350f;
      border: 1px solid #fde68a;
    }

    .save-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 10px;
      font-weight: 700;
      padding: 1px 7px;
      border-radius: 999px;
      background: #ecfdf5;
      color: #047857;
      border: 1px solid #a7f3d0;
      max-width: 185px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .save-dot {
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: #10b981;
      flex-shrink: 0;
    }

    .hud-actions {
      display: flex;
      align-items: center;
      gap: 4px;
      flex-wrap: wrap;
    }

    .hud-btn {
      border: 1px solid #cbd5e1;
      background: #ffffff;
      color: #1e293b;
      font-size: 10.5px;
      font-weight: 800;
      padding: 4px 8px;
      border-radius: 8px;
      cursor: pointer;
      white-space: nowrap;
    }

    .hud-btn:hover { background: #f1f5f9; }
    .hud-btn.primary { background: #eef2ff; border-color: #c7d2fe; color: #3730a3; }
    .hud-btn.email {
      background: #eff6ff;
      border-color: #bfdbfe;
      color: #1d4ed8;
      max-width: 165px;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .hud-stats {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 6px;
    }

    @media (min-width: 640px) {
      .hud-stats {
        grid-template-columns: repeat(4, minmax(0, 1fr));
      }
    }

    .stat-box {
      border-radius: 10px;
      padding: 5px 8px;
      border: 1px solid transparent;
      display: flex;
      flex-direction: column;
      gap: 1px;
    }

    .stat-box.hp { background: #fff1f2; border-color: #fecdd3; }
    .stat-box.streak { background: #fff7ed; border-color: #fed7aa; }
    .stat-box.xp { background: #fefce8; border-color: #fef08a; }
    .stat-box.mission { background: #eef2ff; border-color: #c7d2fe; }

    .stat-lbl {
      font-size: 9.5px;
      font-weight: 900;
      text-transform: uppercase;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 4px;
    }

    .stat-box.hp .stat-lbl { color: #9f1239; }
    .stat-box.streak .stat-lbl { color: #9a3412; }
    .stat-box.xp .stat-lbl { color: #854d0e; }
    .stat-box.mission .stat-lbl { color: #3730a3; }

    .stat-val {
      font-size: 12.5px;
      font-weight: 900;
      color: #0f172a;
      font-variant-numeric: tabular-nums;
    }

    .btn-refill {
      border: none;
      background: #dc2626;
      color: #ffffff;
      font-size: 9px;
      font-weight: 900;
      padding: 1px 6px;
      border-radius: 5px;
      cursor: pointer;
    }

    .hud-time-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 4px 8px;
      border-radius: 9px;
      background: #ecfdf5;
      border: 1px solid #a7f3d0;
      font-size: 11px;
      font-weight: 800;
      color: #065f46;
    }

    .btn-jeda {
      border: none;
      background: #059669;
      color: #ffffff;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 6px;
      cursor: pointer;
    }

    .btn-jeda.paused { background: #d97706; }

    .stage-map-wrap {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .stage-map-labels {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 4px;
      flex-wrap: wrap;
      font-size: 9.5px;
      font-weight: 800;
      color: #475569;
    }

    .prog-track {
      width: 100%;
      height: 6px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }

    .prog-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #4f46e5, #0ea5e9, #16a34a);
      border-radius: 999px;
      transition: width 0.2s ease;
    }

    /* =====================================================================
       3. KONTAINER UTAMA, MASKOT, PENCAPAIAN & GRID NOMOR 1–50
       ===================================================================== */
    .main-wrap {
      max-width: 980px;
      margin: 0 auto;
      padding: 12px 10px 36px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .card-box {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 12px 14px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    .mascot-card {
      background: linear-gradient(135deg, #eef2ff 0%, #f5f3ff 60%, #ecfeff 100%);
      border: 1px solid #c7d2fe;
      border-radius: 16px;
      padding: 10px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .mascot-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
      flex: 1 1 260px;
    }

    .mascot-avatar {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: linear-gradient(135deg, #4f46e5, #7c3aed);
      color: #ffffff;
      font-size: 20px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      animation: mascotBounce 2.4s ease-in-out infinite;
    }

    .mascot-name {
      font-size: 11px;
      font-weight: 900;
      color: #3730a3;
    }

    .mascot-text {
      font-size: 12px;
      font-weight: 600;
      color: #1e293b;
      line-height: 1.4;
    }

    .ach-strip {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-wrap: wrap;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px dashed #cbd5e1;
    }

    .ach-chip {
      font-size: 10px;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 999px;
      border: 1px solid #cbd5e1;
      background: #f8fafc;
      color: #64748b;
    }

    .ach-chip.unlocked {
      background: #fef3c7;
      border-color: #f59e0b;
      color: #78350f;
    }

    .nav-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }

    .nav-heading {
      font-size: 12px;
      font-weight: 900;
      color: var(--text-main);
    }

    .legend-list {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      font-size: 10px;
      font-weight: 800;
    }

    .lg-pill {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 7px;
      border-radius: 999px;
      border: 1px solid transparent;
    }

    .lg-swatch {
      width: 9px;
      height: 9px;
      border-radius: 3px;
      display: inline-block;
    }

    .lg-correct { background: #dcfce7; color: #14532d; border-color: #86efac; }
    .lg-correct .lg-swatch { background: #16a34a; }

    .lg-partial { background: #ffedd5; color: #7c2d12; border-color: #fdba74; }
    .lg-partial .lg-swatch { background: #f97316; }

    .lg-wrong { background: #fee2e2; color: #7f1d1d; border-color: #fca5a5; }
    .lg-wrong .lg-swatch { background: #dc2626; }

    .lg-unanswered { background: #0f172a; color: #ffffff; border-color: #0f172a; }
    .lg-unanswered .lg-swatch { background: #0f172a; border: 1px solid #94a3b8; }

    .lg-untouched { background: #ffffff; color: #0f172a; border-color: #cbd5e1; }
    .lg-untouched .lg-swatch { background: #ffffff; border: 1.5px solid #0f172a; }

    .filter-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      flex-wrap: wrap;
      margin-bottom: 8px;
    }

    .btn-group {
      display: flex;
      align-items: center;
      gap: 4px;
      flex-wrap: wrap;
    }

    .flt-btn {
      border: 1px solid #cbd5e1;
      background: #f8fafc;
      color: #334155;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 8px;
      border-radius: 8px;
      cursor: pointer;
    }

    .flt-btn.active {
      background: var(--accent);
      border-color: var(--accent-dark);
      color: #ffffff;
    }

    .flt-btn.reset-btn {
      background: #fff1f2;
      border-color: #fecdd3;
      color: #be123c;
    }

    .num-grid {
      display: grid;
      grid-template-columns: repeat(10, minmax(0, 1fr));
      gap: 5px;
    }

    @media (min-width: 640px) {
      .num-grid {
        grid-template-columns: repeat(15, minmax(0, 1fr));
        gap: 6px;
      }
    }

    .num-btn {
      height: 30px;
      border-radius: 8px;
      font-size: 11.5px;
      font-weight: 900;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      border: 2px solid transparent;
      transition: transform 0.1s ease;
      font-variant-numeric: tabular-nums;
    }

    /* 5 Warna Status Wajib Nomor 1–50 */
    .st-untouched {
      background-color: #ffffff;
      color: #0f172a;
      border-color: #cbd5e1;
    }

    .st-unanswered {
      background-color: #0f172a;
      color: #ffffff;
      border-color: #0f172a;
    }

    .st-correct {
      background-color: #16a34a;
      color: #ffffff;
      border-color: #15803d;
    }

    .st-partial {
      background-color: #f97316;
      color: #ffffff;
      border-color: #ea580c;
    }

    .st-wrong {
      background-color: #dc2626;
      color: #ffffff;
      border-color: #b91c1c;
    }

    .num-btn.is-current {
      box-shadow: 0 0 0 2px #ffffff, 0 0 0 4px #4f46e5;
      transform: scale(1.04);
      z-index: 2;
    }

    /* =====================================================================
       4. KARTU SOAL (45 SOAL PG + 5 SOAL ESAI AUTO-DETEKSI)
       ===================================================================== */
    .q-card {
      position: relative;
      overflow: hidden;
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: 18px;
      padding: 16px;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.05);
    }

    @media (min-width: 640px) {
      .q-card {
        padding: 22px 24px;
      }
    }

    .q-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      padding-bottom: 10px;
      margin-bottom: 12px;
      border-bottom: 1px solid #f1f5f9;
    }

    .q-tags {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .tag-num {
      background: var(--accent);
      color: #ffffff;
      font-size: 11.5px;
      font-weight: 900;
      padding: 4px 10px;
      border-radius: 8px;
    }

    .tag-status {
      font-size: 11px;
      font-weight: 900;
      padding: 3px 9px;
      border-radius: 999px;
    }

    .tag-stage {
      background: #f3e8ff;
      color: #6b21a8;
      border: 1px solid #e9d5ff;
      font-size: 11px;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 7px;
    }

    .tag-topic {
      background: #f1f5f9;
      color: #334155;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 8px;
      border-radius: 7px;
    }

    .power-btns {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .pwr-btn {
      border: 1px solid #fcd34d;
      background: #fffbeb;
      color: #92400e;
      font-size: 11px;
      font-weight: 800;
      padding: 4px 9px;
      border-radius: 8px;
      cursor: pointer;
    }

    .pwr-btn.hint {
      border-color: #7dd3fc;
      background: #f0f9ff;
      color: #075985;
    }

    .pwr-btn:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }

    .hint-panel {
      margin-bottom: 12px;
      padding: 10px 12px;
      border-radius: 12px;
      background: #f0f9ff;
      border: 1px solid #bae6fd;
      color: #0c4a6e;
      font-size: 12.5px;
      line-height: 1.5;
    }

    .q-prompt {
      font-size: 15px;
      font-weight: 700;
      line-height: 1.55;
      color: var(--text-main);
      margin-bottom: 14px;
    }

    @media (min-width: 640px) {
      .q-prompt {
        font-size: 16.5px;
      }
    }

    .opt-list {
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .opt-btn {
      width: 100%;
      text-align: left;
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
      padding: 11px 13px;
      border-radius: 12px;
      border: 2px solid #cbd5e1;
      background: #ffffff;
      color: #0f172a;
      cursor: pointer;
      transition: border-color 0.14s ease, background 0.14s ease;
    }

    .opt-btn:hover:not(:disabled) {
      border-color: #6366f1;
      background: #f8faff;
    }

    .opt-btn:disabled {
      cursor: default;
    }

    .opt-left {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      min-width: 0;
    }

    .opt-key {
      width: 26px;
      height: 26px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      background: #f1f5f9;
      color: #1e293b;
      font-size: 12px;
      font-weight: 900;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      margin-top: 1px;
    }

    .opt-txt {
      font-size: 13.5px;
      font-weight: 500;
      line-height: 1.45;
    }

    .opt-badge {
      font-size: 10px;
      font-weight: 900;
      padding: 2px 8px;
      border-radius: 999px;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .opt-btn.is-right {
      border-color: #16a34a;
      background: #f0fdf4;
    }
    .opt-btn.is-right .opt-key {
      background: #16a34a;
      border-color: #16a34a;
      color: #ffffff;
    }
    .opt-btn.is-right .opt-badge {
      background: #16a34a;
      color: #ffffff;
    }

    .opt-btn.is-wrong {
      border-color: #dc2626;
      background: #fef2f2;
    }
    .opt-btn.is-wrong .opt-key {
      background: #dc2626;
      border-color: #dc2626;
      color: #ffffff;
    }
    .opt-btn.is-wrong .opt-badge {
      background: #dc2626;
      color: #ffffff;
    }

    .opt-btn.is-picked {
      border-color: #4f46e5;
      background: #eef2ff;
    }
    .opt-btn.is-picked .opt-key {
      background: #4f46e5;
      border-color: #4f46e5;
      color: #ffffff;
    }
    .opt-btn.is-picked .opt-badge {
      background: #4f46e5;
      color: #ffffff;
    }

    .opt-btn.is-elim {
      opacity: 0.45;
      text-decoration: line-through;
      background: #f8fafc;
    }

    /* =====================================================================
       5. PANEL ESAI + AUTO-DETEKSI (SOAL 46–50 / ESAI 1–5)
       ===================================================================== */
    .essay-wrap {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .essay-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      font-size: 12px;
      font-weight: 700;
    }

    .essay-input {
      width: 100%;
      min-height: 125px;
      padding: 12px;
      border-radius: 12px;
      border: 2px solid #cbd5e1;
      background: #f8fafc;
      color: #0f172a;
      font-size: 13.5px;
      line-height: 1.55;
      resize: vertical;
    }

    .essay-input:focus {
      outline: none;
      border-color: #4f46e5;
      background: #ffffff;
    }

    .ad-box {
      padding: 12px;
      border-radius: 12px;
      background: #f8fafc;
      border: 1.5px solid #c7d2fe;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .ad-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .ad-tag {
      background: #4f46e5;
      color: #ffffff;
      font-size: 10px;
      font-weight: 900;
      padding: 2px 7px;
      border
