[index (1).html](https://github.com/user-attachments/files/36108842/index.1.html)
# -<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="dashboard">
  <meta name="design-style" content="showroom">
  <title>研鐵工程行 — 施工前後實績對比紀錄</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@1.43.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      color-scheme: light;

      /* Page and surfaces */
      --background: #f8fafc;
      --surface-card: #ffffff;
      --surface-container-low: #f1f5f9;
      --surface-container: #e2e8f0;
      --surface-container-high: #cbd5e1;

      /* Ink */
      --on-surface: #0f172a;
      --on-surface-variant: #475569;
      --on-surface-muted: #64748b;

      /* Rules */
      --outline: #cbd5e1;
      --outline-variant: #e2e8f0;

      /* Accents */
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --on-primary: #ffffff;
      --primary-container: #dbeafe;
      --on-primary-container: #1e40af;
      --secondary: #475569;
      --tertiary: #0f172a;
      --error: #dc2626;
      --error-bg: #fef2f2;
      --on-error: #ffffff;

      /* Badges & floating admin */
      --badge-before-bg: rgb(51 65 85 / 0.92);
      --badge-before-ink: #ffffff;
      --badge-after-bg: rgb(37 99 235 / 0.94);
      --badge-after-ink: #ffffff;
      --admin-btn-bg: #0f172a;
      --admin-btn-hover: #1e293b;
      --admin-btn-ink: #ffffff;
      --modal-backdrop: rgb(15 23 42 / 0.72);
      --slider-handle-bg: #ffffff;
      --slider-handle-ring: rgb(15 23 42 / 0.16);

      /* Data series */
      --data-1: #2563eb;
      --data-2: #0f172a;
      --data-3: #16a34a;
      --data-4: #d97706;
      --data-context: #94a3b8;

      /* Semantic */
      --positive: #16a34a;
      --positive-bg: #f0fdf4;
      --warning: #d97706;
      --warning-bg: #fffbeb;
      --focus: #2563eb;

      /* Engineering SVG palette tokens */
      --svg-sky-old-top: #cbd5e1;
      --svg-sky-old-bot: #e2e8f0;
      --svg-sky-new-top: #bae6fd;
      --svg-sky-new-bot: #f0f9ff;
      --svg-rust-dark: #7c2d12;
      --svg-rust-mid: #9a3412;
      --svg-rust-light: #c2410c;
      --svg-rust-stain: #a16207;
      --svg-old-metal: #78716c;
      --svg-old-metal-dark: #57534e;
      --svg-old-concrete: #94a3b8;
      --svg-old-concrete-dark: #64748b;
      --svg-steel-clean: #334155;
      --svg-steel-clean-light: #475569;
      --svg-steel-highlight: #94a3b8;
      --svg-panel-clean: #f1f5f9;
      --svg-panel-rib: #cbd5e1;
      --svg-panel-blue: #1e3a8a;
      --svg-panel-accent: #2563eb;
      --svg-glass-old: #d6d3d1;
      --svg-glass-new: #e0f2fe;
      --svg-glass-glint: #ffffff;
      --svg-stainless: #e2e8f0;
      --svg-stainless-dark: #94a3b8;
      --svg-safety-yellow: #eab308;
      --svg-green-led: #22c55e;
      --svg-red-led: #ef4444;
      --svg-basement-dark: #1e293b;
      --svg-basement-wall: #334155;
      --svg-basement-floor: #475569;
      --svg-warm-tile: #fef3c7;

      /* Fonts */
      --font-headline: 'Noto Sans TC', 'Inter Tight', sans-serif;
      --font-body: 'Noto Sans TC', 'Inter', sans-serif;
      --font-label: 'JetBrains Mono', 'Noto Sans TC', monospace;

      /* Type scale (Dashboard / Explorer) */
      --display-size: clamp(1.75rem, 1.4rem + 1.2vw, 2.25rem);
      --headline-size: clamp(1.25rem, 1.1rem + 0.5vw, 1.5rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.25vw, 1.1875rem);
      --body-size: clamp(0.9375rem, 0.9rem + 0.15vw, 1rem);
      --label-size: 0.75rem;

      /* Shape */
      --rounded-sm: 0.5rem;
      --rounded-md: 0.75rem;
      --rounded-lg: 1.25rem;
      --rounded-full: 9999px;

      /* Style effects */
      --headline-tracking: -0.02em;
      --figure-tracking: -0.02em;
      --card-shadow: 0 4px 20px rgb(15 23 42 / 0.05), 0 1px 3px rgb(15 23 42 / 0.04);
      --tile-shadow-hover: 0 12px 32px rgb(15 23 42 / 0.09);
      --floating-shadow: 0 10px 25px rgb(15 23 42 / 0.22);

      /* Spacing scale (4pt base) */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;
      --space-3xl: 6rem;

      /* Motion */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    /* Base reset */
    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    header { position: static !important; }
    button, input, select, textarea {
      font-family: inherit;
      font-size: inherit;
    }

    /* Focus rings */
    :focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }

    /* Main container */
    .page-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-lg);
      padding: var(--space-xl) var(--space-lg) var(--space-3xl);
      max-width: 1120px;
      margin: 0 auto;
      overflow: hidden;
    }
    .page-grid * { min-width: 0; }

    /* Top Header */
    .site-header {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      justify-content: space-between;
      gap: var(--space-md);
      padding-bottom: var(--space-lg);
      border-bottom: 1px solid var(--outline-variant);
    }
    .brand-block {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .brand-title {
      margin: 0;
      font-family: var(--font-headline);
      font-size: var(--display-size);
      font-weight: 700;
      line-height: 1.15;
      letter-spacing: var(--headline-tracking);
      color: var(--on-surface);
    }
    .brand-subtitle {
      margin: 0;
      font-size: var(--subhead-size);
      font-weight: 400;
      color: var(--on-surface-variant);
    }

    /* Mode Switcher */
    .mode-switcher {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      background: var(--surface-container-low);
      padding: var(--space-xs);
      border-radius: var(--rounded-full);
      border: 1px solid var(--outline-variant);
    }
    .mode-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border: 0;
      border-radius: var(--rounded-full);
      background: transparent;
      color: var(--on-surface-variant);
      font-weight: 500;
      font-size: 0.9375rem;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-in-out), color var(--dur-micro) var(--ease-in-out);
    }
    .mode-btn:hover {
      color: var(--on-surface);
      background: var(--surface-container);
    }
    .mode-btn.is-active {
      background: var(--primary);
      color: var(--on-primary);
      font-weight: 600;
    }

    /* Cases List */
    .cases-list {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: var(--space-xl);
    }

    /* Case Card */
    .case-card {
      background: var(--surface-card);
      border-radius: var(--rounded-lg);
      padding: var(--space-xl);
      box-shadow: var(--card-shadow);
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
      transition: box-shadow var(--dur-short) var(--ease-out);
    }
    .case-card-header {
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .case-meta-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .case-code-badge {
      display: inline-flex;
      align-items: center;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      background: var(--surface-container-low);
      color: var(--on-surface-variant);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 600;
    }
    .pair-count-badge {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      background: var(--primary-container);
      color: var(--on-primary-container);
      font-size: var(--label-size);
      font-weight: 600;
    }
    .case-title {
      margin: 0;
      font-family: var(--font-headline);
      font-size: var(--headline-size);
      font-weight: 700;
      line-height: 1.3;
      color: var(--on-surface);
    }
    .case-desc {
      margin: 0;
      color: var(--on-surface-variant);
      max-width: 68ch;
      line-height: 1.65;
    }

    /* Comparison Pair Section */
    .pairs-stack {
      display: flex;
      flex-direction: column;
      gap: var(--space-xl);
    }
    .pair-block {
      container-type: inline-size;
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
      padding-top: var(--space-lg);
      border-top: 1px solid var(--outline-variant);
    }
    .pair-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .pair-title {
      margin: 0;
      font-size: var(--subhead-size);
      font-weight: 600;
      color: var(--on-surface);
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
    }
    .pair-dot {
      width: 8px;
      height: 8px;
      border-radius: var(--rounded-full);
      background: var(--primary);
      flex-shrink: 0;
    }

    /* Zoom Trigger Button */
    .btn-zoom {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      border: 1px solid var(--outline);
      background: var(--surface-card);
      color: var(--on-surface);
      font-size: 0.875rem;
      font-weight: 500;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out), color var(--dur-micro) var(--ease-out);
    }
    .btn-zoom:hover {
      background: var(--primary-container);
      border-color: var(--primary);
      color: var(--on-primary-container);
    }

    /* Side-by-Side Layout */
    .side-by-side-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-md);
    }
    @container (max-width: 560px) {
      .side-by-side-grid {
        grid-template-columns: minmax(0, 1fr);
      }
    }

    .media-frame {
      position: relative;
      border-radius: var(--rounded-md);
      overflow: hidden;
      background: var(--surface-container-low);
      aspect-ratio: 16 / 10;
      cursor: pointer;
      border: 1px solid var(--outline-variant);
      transition: transform var(--dur-short) var(--ease-out), box-shadow var(--dur-short) var(--ease-out);
    }
    .media-frame:hover {
      transform: translateY(-2px);
      box-shadow: var(--tile-shadow-hover);
    }
    .media-frame svg,
    .media-frame img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    /* Pill Badges over images */
    .pill-badge {
      position: absolute;
      top: var(--space-sm);
      z-index: 4;
      display: inline-flex;
      align-items: center;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded-full);
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-weight: 600;
      pointer-events: none;
      letter-spacing: 0;
    }
    .pill-badge.before {
      left: var(--space-sm);
      background: var(--badge-before-bg);
      color: var(--badge-before-ink);
    }
    .pill-badge.after {
      left: var(--space-sm);
      background: var(--badge-after-bg);
      color: var(--badge-after-ink);
    }
    .slider-stage .pill-badge.after {
      left: auto;
      right: var(--space-sm);
    }

    /* Interactive Before/After Slider */
    .slider-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: var(--rounded-md);
      overflow: hidden;
      background: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      user-select: none;
      touch-action: none;
      cursor: ew-resize;
    }
    .slider-layer {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
    }
    .slider-layer svg,
    .slider-layer img {
      display: block;
      width: 100%;
      height: 100%;
      object-fit: cover;
      pointer-events: none;
    }
    .slider-before-layer {
      z-index: 2;
      clip-path: inset(0 calc(100% - var(--pos, 50%)) 0 0);
    }
    .slider-after-layer {
      z-index: 1;
    }
    .slider-divider {
      position: absolute;
      top: 0;
      bottom: 0;
      left: var(--pos, 50%);
      width: 3px;
      margin-left: -1.5px;
      background: var(--slider-handle-bg);
      z-index: 5;
      pointer-events: none;
      box-shadow: 0 0 12px var(--slider-handle-ring);
    }
    .slider-handle {
      position: absolute;
      top: 50%;
      left: var(--pos, 50%);
      transform: translate(-50%, -50%);
      width: 44px;
      height: 44px;
      border-radius: var(--rounded-full);
      background: var(--slider-handle-bg);
      color: var(--primary);
      border: 2px solid var(--primary);
      box-shadow: 0 4px 14px var(--slider-handle-ring);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 6;
      cursor: ew-resize;
      padding: 0;
    }
    .slider-hint-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.8125rem;
      color: var(--on-surface-muted);
      padding-top: var(--space-xs);
    }

    /* Empty State */
    .empty-state {
      background: var(--surface-card);
      border-radius: var(--rounded-lg);
      padding: var(--space-2xl) var(--space-lg);
      text-align: center;
      box-shadow: var(--card-shadow);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: var(--space-md);
    }
    .empty-state p {
      margin: 0;
      color: var(--on-surface-variant);
      max-width: 48ch;
    }

    /* Floating Admin Button */
    .floating-admin-btn {
      position: fixed;
      right: var(--space-lg);
      bottom: var(--space-lg);
      z-index: 40;
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border: 0;
      border-radius: var(--rounded-full);
      background: var(--admin-btn-bg);
      color: var(--admin-btn-ink);
      font-size: 0.9375rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: var(--floating-shadow);
      transition: transform var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .floating-admin-btn:hover {
      background: var(--admin-btn-hover);
      transform: translateY(-2px);
    }

    /* Modals */
    .modal-overlay {
      position: fixed;
      inset: 0;
      z-index: 100;
      background: var(--modal-backdrop);
      display: none;
      align-items: center;
      justify-content: center;
      padding: var(--space-md);
      overflow-y: auto;
    }
    .modal-overlay.is-open {
      display: flex;
    }
    .modal-dialog {
      background: var(--surface-card);
      border-radius: var(--rounded-lg);
      width: 100%;
      max-width: 460px;
      max-height: 92vh;
      overflow-y: auto;
      box-shadow: var(--tile-shadow-hover);
      padding: var(--space-xl);
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
    }
    .modal-dialog.lightbox-dialog {
      max-width: 980px;
    }
    .modal-dialog.admin-dialog {
      max-width: 920px;
    }
    .modal-head {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: var(--space-md);
      padding-bottom: var(--space-md);
      border-bottom: 1px solid var(--outline-variant);
    }
    .modal-title {
      margin: 0;
      font-size: var(--headline-size);
      font-weight: 700;
      color: var(--on-surface);
    }
    .modal-subtitle {
      margin: var(--space-xs) 0 0;
      font-size: 0.875rem;
      color: var(--on-surface-variant);
    }
    .btn-icon-close {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 44px;
      min-height: 44px;
      border-radius: var(--rounded-full);
      border: 1px solid var(--outline-variant);
      background: var(--surface-container-low);
      color: var(--on-surface);
      cursor: pointer;
      flex-shrink: 0;
    }
    .btn-icon-close:hover {
      background: var(--surface-container);
    }

    /* Buttons */
    .btn-primary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      border: 0;
      background: var(--primary);
      color: var(--on-primary);
      font-weight: 600;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .btn-primary:hover { background: var(--primary-hover); }

    .btn-secondary {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      border: 1px solid var(--outline);
      background: var(--surface-card);
      color: var(--on-surface);
      font-weight: 500;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .btn-secondary:hover { background: var(--surface-container-low); }

    .btn-danger {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-xs);
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded-full);
      border: 1px solid var(--error);
      background: var(--error-bg);
      color: var(--error);
      font-weight: 600;
      cursor: pointer;
    }
    .btn-danger.is-armed {
      background: var(--error);
      color: var(--on-error);
    }

    /* Forms */
    .form-stack {
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .field-group {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .field-label {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--on-surface);
    }
    .field-input,
    .field-textarea,
    .field-select {
      width: 100%;
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded-sm);
      border: 1px solid var(--outline);
      background: var(--surface-card);
      color: var(--on-surface);
      transition: border-color var(--dur-micro) var(--ease-out);
    }
    .field-select {
      padding-right: var(--space-xl);
    }
    .field-textarea {
      min-height: 96px;
      resize: vertical;
      line-height: 1.5;
    }
    .field-input:focus,
    .field-textarea:focus,
    .field-select:focus {
      border-color: var(--primary);
      outline: 2px solid var(--primary-container);
    }

    .inline-alert {
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded-sm);
      font-size: 0.875rem;
      font-weight: 500;
      display: none;
    }
    .inline-alert.is-visible { display: block; }
    .inline-alert.is-error {
      background: var(--error-bg);
      color: var(--error);
      border: 1px solid var(--error);
    }
    .inline-alert.is-success {
      background: var(--positive-bg);
      color: var(--positive);
      border: 1px solid var(--positive);
    }
    .credential-hint-box {
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded-sm);
      background: var(--primary-container);
      color: var(--on-primary-container);
      font-size: 0.875rem;
      font-weight: 500;
      display: none;
    }
    .credential-hint-box.is-visible {
      display: block;
    }

    /* Admin Dashboard Sections */
    .admin-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
    }
    .admin-stats-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(180px, 100%), 1fr));
      gap: var(--space-md);
    }
    .admin-stat-tile {
      background: var(--surface-container-low);
      border-radius: var(--rounded-md);
      padding: var(--space-md);
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .admin-stat-label {
      font-size: var(--label-size);
      color: var(--on-surface-variant);
      font-weight: 500;
    }
    .admin-stat-value {
      font-family: var(--font-label);
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--on-surface);
    }

    .admin-section {
      background: var(--surface-container-low);
      border-radius: var(--rounded-md);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .admin-section-head {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .admin-section-title {
      margin: 0;
      font-size: var(--subhead-size);
      font-weight: 700;
      color: var(--on-surface);
    }

    /* Toggle Switch */
    .toggle-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
      background: var(--surface-card);
      padding: var(--space-md);
      border-radius: var(--rounded-sm);
      border: 1px solid var(--outline-variant);
    }
    .toggle-info {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
    }
    .toggle-title {
      font-weight: 600;
      color: var(--on-surface);
    }
    .toggle-desc {
      font-size: 0.875rem;
      color: var(--on-surface-variant);
    }
    .switch-btn {
      position: relative;
      width: 56px;
      height: 32px;
      min-height: 44px;
      padding: 6px 0;
      border: 0;
      background: transparent;
      cursor: pointer;
      flex-shrink: 0;
      display: inline-flex;
      align-items: center;
    }
    .switch-track {
      width: 56px;
      height: 32px;
      border-radius: var(--rounded-full);
      background: var(--surface-container-high);
      position: relative;
      transition: background-color var(--dur-micro) var(--ease-in-out);
    }
    .switch-btn[aria-checked="true"] .switch-track {
      background: var(--primary);
    }
    .switch-thumb {
      position: absolute;
      top: 4px;
      left: 4px;
      width: 24px;
      height: 24px;
      border-radius: var(--rounded-full);
      background: var(--surface-card);
      box-shadow: var(--card-shadow);
      transition: transform var(--dur-micro) var(--ease-in-out);
    }
    .switch-btn[aria-checked="true"] .switch-thumb {
      transform: translateX(24px);
    }

    /* Admin Cases Table/List */
    .admin-case-list {
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .admin-case-item {
      background: var(--surface-card);
      border-radius: var(--rounded-sm);
      border: 1px solid var(--outline-variant);
      padding: var(--space-md);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
    }
    .admin-case-info {
      display: flex;
      flex-direction: column;
      gap: var(--space-xs);
      flex: 1 1 280px;
    }
    .admin-case-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-sm);
    }

    /* Admin Pair Editor */
    .pair-editor-card {
      background: var(--surface-card);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded-sm);
      padding: var(--space-md);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .pair-editor-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-md);
      align-items: end;
    }
    .upload-preview-thumb {
      width: 100%;
      aspect-ratio: 16 / 9;
      border-radius: var(--rounded-sm);
      border: 1px solid var(--outline-variant);
      overflow: hidden;
      background: var(--surface-container-low);
    }
    .upload-preview-thumb svg,
    .upload-preview-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    /* Lightbox controls */
    .lightbox-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .lightbox-stage {
      width: 100%;
    }

    /* Responsive Page Rules */
    @media (max-width: 640px) {
      .page-grid {
        padding: var(--space-md) var(--space-md) var(--space-3xl);
        gap: var(--space-md);
      }
      .site-header {
        align-items: flex-start;
      }
      .mode-switcher {
        width: 100%;
      }
      .mode-btn {
        flex: 1 1 0;
        padding: var(--space-sm);
      }
      .case-card {
        padding: var(--space-md);
      }
      .modal-dialog {
        padding: var(--space-md);
      }
      .floating-admin-btn {
        right: var(--space-md);
        bottom: var(--space-md);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }

    /* ==========================================================
       研鐵擴充樣式：多張照片、縮圖列、相簿計數、儲存提示
       （僅新增，不覆蓋原設計）
       ========================================================== */

    /* 多張照片：主圖 + 縮圖列 */
    .media-stack {
      display: flex;
      flex-direction: column;
      gap: var(--space-sm);
    }
    .media-count {
      position: absolute;
      right: var(--space-sm);
      bottom: var(--space-sm);
      z-index: 4;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px var(--space-sm);
      border-radius: var(--rounded-full);
      background: rgb(15 23 42 / 0.72);
      color: #fff;
      font-family: var(--font-label);
      font-size: 0.6875rem;
      font-weight: 600;
      pointer-events: none;
    }
    .thumb-strip {
      display: flex;
      gap: var(--space-xs);
      overflow-x: auto;
      padding-bottom: 2px;
      scrollbar-width: thin;
    }
    .thumb-strip::-webkit-scrollbar { height: 5px; }
    .thumb-strip::-webkit-scrollbar-thumb { background: var(--surface-container-high); border-radius: 99px; }
    .thumb-strip button {
      flex: 0 0 auto;
      width: 62px;
      height: 44px;
      padding: 0;
      border: 2px solid transparent;
      border-radius: var(--rounded-sm);
      overflow: hidden;
      background: var(--surface-container-low);
      cursor: pointer;
      transition: border-color var(--dur-micro) var(--ease-out);
    }
    .thumb-strip button img,
    .thumb-strip button svg {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      pointer-events: none;
    }
    .thumb-strip button.is-current {
      border-color: var(--primary);
    }

    /* 後台：照片管理格 */
    .photo-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(104px, 1fr));
      gap: var(--space-sm);
    }
    .photo-cell {
      position: relative;
      aspect-ratio: 4 / 3;
      border-radius: var(--rounded-sm);
      overflow: hidden;
      border: 1px solid var(--outline-variant);
      background: var(--surface-container-low);
    }
    .photo-cell img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      cursor: zoom-in;
    }
    .photo-cell .pc-index {
      position: absolute;
      left: 4px;
      top: 4px;
      padding: 0 5px;
      border-radius: 3px;
      background: rgb(15 23 42 / 0.8);
      color: #fff;
      font-family: var(--font-label);
      font-size: 0.625rem;
      font-weight: 600;
    }
    .photo-cell .pc-del {
      position: absolute;
      right: 3px;
      top: 3px;
      width: 22px;
      height: 22px;
      min-height: 0;
      padding: 0;
      border: 0;
      border-radius: var(--rounded-full);
      background: rgb(15 23 42 / 0.85);
      color: #fff;
      font-size: 12px;
      line-height: 1;
      display: grid;
      place-items: center;
      cursor: pointer;
    }
    .photo-cell .pc-del:hover { background: var(--error); }
    .photo-cell .pc-move {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      display: flex;
      justify-content: space-between;
      padding: 3px;
      background: linear-gradient(transparent, rgb(15 23 42 / 0.66));
    }
    .photo-cell .pc-move button {
      width: 22px;
      height: 20px;
      min-height: 0;
      padding: 0;
      border: 0;
      border-radius: 3px;
      background: rgb(255 255 255 / 0.94);
      color: var(--on-surface);
      font-size: 11px;
      font-weight: 700;
      display: grid;
      place-items: center;
      cursor: pointer;
    }
    .photo-cell .pc-move button:hover { background: var(--primary); color: #fff; }
    .photo-cell .pc-move button:disabled { opacity: 0.35; cursor: default; }

    .upload-drop {
      border: 1.5px dashed var(--outline);
      border-radius: var(--rounded-sm);
      background: var(--surface-container-low);
      padding: var(--space-md);
      text-align: center;
      transition: border-color var(--dur-micro), background var(--dur-micro);
    }
    .upload-drop.is-drag {
      border-color: var(--primary);
      background: var(--primary-container);
    }
    .upload-drop p {
      margin: 0 0 var(--space-sm);
      font-size: 0.8125rem;
      color: var(--on-surface-variant);
    }

    .side-label-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-xs);
    }
    .side-count {
      font-family: var(--font-label);
      font-size: 0.6875rem;
      font-weight: 600;
      color: var(--on-surface-muted);
    }

    /* 儲存狀態小標 */
    .save-status {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.75rem;
      color: var(--on-surface-muted);
    }
    .save-status .dot-live {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--positive);
      box-shadow: 0 0 0 3px rgb(22 163 74 / 0.14);
    }

    .toast-bar {
      position: fixed;
      left: 50%;
      bottom: var(--space-xl);
      transform: translate(-50%, 12px);
      z-index: 200;
      background: var(--on-surface);
      color: #fff;
      padding: var(--space-sm) var(--space-lg);
      border-radius: var(--rounded-full);
      font-size: 0.875rem;
      font-weight: 500;
      opacity: 0;
      pointer-events: none;
      transition: opacity var(--dur-short) var(--ease-out), transform var(--dur-short) var(--ease-out);
      box-shadow: var(--floating-shadow);
      max-width: calc(100% - var(--space-xl));
      text-align: center;
    }
    .toast-bar.is-visible {
      opacity: 1;
      transform: translate(-50%, 0);
    }

  </style>
</head>
<body>
  <main class="page-grid">
    <header class="site-header">
      <div class="brand-block">
        <h1 class="brand-title">研鐵工程行</h1>
        <p class="brand-subtitle">施工前後實績對比紀錄</p>
      </div>
      <div class="mode-switcher" role="group" aria-label="對比檢視模式切換">
        <button type="button" id="btn-mode-side" class="mode-btn is-active" onclick="setViewMode('side')">
          <i data-lucide="columns-2" aria-hidden="true"></i>
          <span>並排對比</span>
        </button>
        <button type="button" id="btn-mode-slider" class="mode-btn" onclick="setViewMode('slider')">
          <i data-lucide="sliders-horizontal" aria-hidden="true"></i>
          <span>拉桿對比</span>
        </button>
      </div>
    </header>

    <section id="cases-container" class="cases-list" aria-live="polite"></section>
  </main>

  <button type="button" id="floating-admin-btn" class="floating-admin-btn" onclick="openAdminEntry()">
    <i data-lucide="lock" aria-hidden="true"></i>
    <span id="floating-admin-label">管理員登入</span>
  </button>

  <!-- Lightbox Modal -->
  <div id="lightbox-modal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="lightbox-title" onclick="handleBackdropClick(event, 'lightbox-modal')">
    <div class="modal-dialog lightbox-dialog">
      <div class="modal-head">
        <div>
          <h2 id="lightbox-title" class="modal-title">放大檢視</h2>
          <p id="lightbox-subtitle" class="modal-subtitle"></p>
        </div>
        <button type="button" class="btn-icon-close" aria-label="關閉放大檢視" onclick="closeModal('lightbox-modal')">
          <i data-lucide="x" aria-hidden="true"></i>
        </button>
      </div>
      <div class="lightbox-controls">
        <div class="mode-switcher" role="group" aria-label="燈箱對比檢視模式">
          <button type="button" id="lb-btn-side" class="mode-btn is-active" onclick="setLightboxMode('side')">
            <i data-lucide="columns-2" aria-hidden="true"></i>
            <span>並排對比</span>
          </button>
          <button type="button" id="lb-btn-slider" class="mode-btn" onclick="setLightboxMode('slider')">
            <i data-lucide="sliders-horizontal" aria-hidden="true"></i>
            <span>拉桿對比</span>
          </button>
        </div>
        <div id="lightbox-nav-btns" class="admin-case-actions"></div>
      </div>
      <div id="lightbox-stage" class="lightbox-stage"></div>
    </div>
  </div>

  <!-- Admin Login Modal -->
  <div id="login-modal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="login-modal-title" onclick="handleBackdropClick(event, 'login-modal')">
    <div class="modal-dialog">
      <div class="modal-head">
        <div>
          <h2 id="login-modal-title" class="modal-title">管理員登入</h2>
          <p class="modal-subtitle">登入後可管理工程實績與系統設定</p>
        </div>
        <button type="button" class="btn-icon-close" aria-label="關閉登入視窗" onclick="closeModal('login-modal')">
          <i data-lucide="x" aria-hidden="true"></i>
        </button>
      </div>

      <div id="login-credential-hint" class="credential-hint-box" aria-live="polite">
        預設驗證資料：0966563483 / A3412a002
      </div>

      <form class="form-stack" onsubmit="handleLoginSubmit(event)">
        <div class="field-group">
          <label class="field-label" for="login-username">管理員帳號</label>
          <input id="login-username" class="field-input" type="text" autocomplete="username" required>
        </div>
        <div class="field-group">
          <label class="field-label" for="login-password">登入密碼</label>
          <input id="login-password" class="field-input" type="password" autocomplete="current-password" required>
        </div>
        <div id="login-error-msg" class="inline-alert is-error" role="alert"></div>
        <button type="submit" class="btn-primary">
          <i data-lucide="log-in" aria-hidden="true"></i>
          <span>確認登入</span>
        </button>
      </form>
    </div>
  </div>

  <!-- Admin Dashboard Modal -->
  <div id="admin-modal" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="admin-modal-title" onclick="handleBackdropClick(event, 'admin-modal')">
    <div class="modal-dialog admin-dialog">
      <div class="modal-head">
        <div>
          <h2 id="admin-modal-title" class="modal-title">研鐵工程行 — 管理後台</h2>
          <p class="modal-subtitle">新增、編輯、刪除工程實績案例與調整前台驗證顯示設定</p>
        </div>
        <div class="admin-case-actions">
          <button type="button" class="btn-secondary" onclick="handleLogout()">
            <i data-lucide="log-out" aria-hidden="true"></i>
            <span>登出</span>
          </button>
          <button type="button" class="btn-icon-close" aria-label="關閉管理後台" onclick="closeModal('admin-modal')">
            <i data-lucide="x" aria-hidden="true"></i>
          </button>
        </div>
      </div>

      <div class="admin-stats-row">
        <div class="admin-stat-tile">
          <span class="admin-stat-label">工程實績總數</span>
          <span id="stat-cases-count" class="admin-stat-value">0</span>
        </div>
        <div class="admin-stat-tile">
          <span class="admin-stat-label">對比圖組總數</span>
          <span id="stat-pairs-count" class="admin-stat-value">0</span>
        </div>
        <div class="admin-stat-tile">
          <span class="admin-stat-label">前台提示狀態</span>
          <span id="stat-hint-status" class="admin-stat-value">隱藏</span>
        </div>
      </div>

      <div id="admin-feedback-msg" class="inline-alert" role="status" aria-live="polite"></div>

      <!-- Account Settings -->
      <section class="admin-section" aria-labelledby="settings-heading">
        <div class="admin-section-head">
          <h3 id="settings-heading" class="admin-section-title">帳號設定</h3>
        </div>
        <div class="toggle-row">
          <div class="toggle-info">
            <span class="toggle-title">顯示預設驗證資料</span>
            <span class="toggle-desc">開啟後，前台登入視窗將顯示「預設驗證資料：0966563483 / A3412a002」；關閉時不顯示任何提示文字。</span>
          </div>
          <button type="button" id="toggle-hint-btn" class="switch-btn" role="switch" aria-checked="false" aria-label="顯示預設驗證資料" onclick="toggleDefaultCredentialHint()">
            <span class="switch-track">
              <span class="switch-thumb"></span>
            </span>
          </button>
        </div>
      </section>

      <!-- Case Editor Panel (hidden unless adding/editing) -->
      <section id="case-editor-section" class="admin-section" style="display: none;" aria-labelledby="editor-heading">
        <div class="admin-section-head">
          <h3 id="editor-heading" class="admin-section-title">新增工程案例</h3>
          <button type="button" class="btn-secondary" onclick="cancelCaseEditor()">取消編輯</button>
        </div>
        <form id="case-editor-form" class="form-stack" onsubmit="saveCaseEditor(event)">
          <div class="field-group">
            <label class="field-label" for="editor-case-title">工程案名</label>
            <input id="editor-case-title" class="field-input" type="text" required>
          </div>
          <div class="field-group">
            <label class="field-label" for="editor-case-desc">工程說明</label>
            <textarea id="editor-case-desc" class="field-textarea" required></textarea>
          </div>
          <div class="admin-section-head">
            <span class="field-label">對比圖組設定</span>
            <button type="button" class="btn-secondary" onclick="addEditorPair()">
              <i data-lucide="plus" aria-hidden="true"></i>
              <span>新增一組對比圖</span>
            </button>
          </div>
          <div id="editor-pairs-list" class="form-stack"></div>
          <div id="editor-error-msg" class="inline-alert is-error" role="alert"></div>
          <div class="admin-case-actions">
            <button type="submit" class="btn-primary">
              <i data-lucide="save" aria-hidden="true"></i>
              <span>儲存工程案例</span>
            </button>
            <button type="button" class="btn-secondary" onclick="cancelCaseEditor()">取消</button>
          </div>
        </form>
      </section>

      <!-- Cases Management List -->
      <section class="admin-section" aria-labelledby="cases-mgmt-heading">
        <div class="admin-section-head">
          <h3 id="cases-mgmt-heading" class="admin-section-title">工程實績列表管理</h3>
          <div class="admin-case-actions">
            <button type="button" id="btn-reset-defaults" class="btn-secondary" onclick="handleResetDefaults(this)">還原預設資料</button>
            <button type="button" class="btn-primary" onclick="openNewCaseEditor()">
              <i data-lucide="plus" aria-hidden="true"></i>
              <span>新增工程案例</span>
            </button>
          </div>
        </div>
        <div id="admin-case-list" class="admin-case-list"></div>
      </section>

      <!-- Backup -->
      <section class="admin-section" aria-labelledby="backup-heading">
        <div class="admin-section-head">
          <h3 id="backup-heading" class="admin-section-title">資料備份與移轉</h3>
          <span class="save-status"><span class="dot-live"></span><span id="save-status-text">已自動儲存</span></span>
        </div>
        <p style="margin: 0; color: var(--on-surface-variant); font-size: 0.875rem;">
          資料會自動儲存在這台裝置的瀏覽器中。若要換電腦、換瀏覽器或交給其他人維護，請先「匯出備份」，再到新裝置「匯入備份」。
        </p>
        <div class="admin-case-actions">
          <button type="button" class="btn-primary" onclick="exportBackup()">
            <i data-lucide="download" aria-hidden="true"></i>
            <span>匯出備份</span>
          </button>
          <button type="button" class="btn-secondary" onclick="document.getElementById('import-file').click()">
            <i data-lucide="upload" aria-hidden="true"></i>
            <span>匯入備份</span>
          </button>
          <input id="import-file" type="file" accept="application/json,.json" style="display: none;" onchange="importBackup(event)">
        </div>
      </section>
    </div>
  </div>

  <div id="image-viewer" class="modal-overlay" role="dialog" aria-modal="true" aria-labelledby="image-viewer-title" onclick="handleBackdropClick(event, 'image-viewer')">
    <div class="modal-dialog lightbox-dialog">
      <div class="modal-head">
        <div>
          <h2 id="image-viewer-title" class="modal-title">照片預覽</h2>
          <p id="image-viewer-subtitle" class="modal-subtitle"></p>
        </div>
        <button type="button" class="btn-icon-close" aria-label="關閉照片預覽" onclick="closeModal('image-viewer')">
          <i data-lucide="x" aria-hidden="true"></i>
        </button>
      </div>
      <div id="image-viewer-stage" class="lightbox-stage"></div>
    </div>
  </div>

  <div id="toast" class="toast-bar" role="status" aria-live="polite"></div>

  <script>

    /* =========================================================
       設定
       ========================================================= */
    const STORE_KEY = `yantie_showroom_v2`;
    const DEFAULT_USER = `0966563483`;
    const DEFAULT_PASS = `A3412a002`;

    const SCENE_TEMPLATES = [
      { id: `factory_facade`, label: `鋼構廠房立面外牆與主鋼架` },
      { id: `roof_truss`, label: `屋頂桁架與天溝收邊工程` },
      { id: `roller_door`, label: `地下室車道電動快速捲門` },
      { id: `glass_canopy`, label: `頂樓不鏽鋼格柵與玻璃採光罩` },
      { id: `steel_stair`, label: `工業廠房鋼構樓梯與安全護欄` },
      { id: `hbeam_reinforce`, label: `H 型鋼結構補強與防鏽塗裝` }
    ];

    const DEFAULT_CASES = [
      {
        id: `case_01`,
        title: `鋼構廠房外牆浪板與主架除鏽更新工程`,
        description: `拆除既有鏽蝕變形浪板與老舊角鐵，進行 H 型鋼結構噴砂除鏽及防鏽底漆塗裝，全面換裝雙層隔熱烤漆鋼板。`,
        pairs: [
          { id: `pair_01_1`, title: `立面外牆與主鋼架對比`, scene: `factory_facade`, before: [], after: [] },
          { id: `pair_01_2`, title: `屋頂桁架與天溝收邊對比`, scene: `roof_truss`, before: [], after: [] }
        ]
      },
      {
        id: `case_02`,
        title: `社區地下室車道電動快速捲門更新工程`,
        description: `汰換長期卡頓變形之傳統鍍鋅鐵捲門，升級高強度鋁合金消音快速捲門，並重新校正軌道垂直度與防壓紅外線感應。`,
        pairs: [
          { id: `pair_02_1`, title: `車道門體與軌道系統對比`, scene: `roller_door`, before: [], after: [] }
        ]
      },
      {
        id: `case_03`,
        title: `住宅頂樓不鏽鋼格柵與強化玻璃採光罩工程`,
        description: `拆除老化龜裂 PC 板與鏽蝕鐵窗，改採 304 不鏽鋼方管滿焊骨架搭配膠合強化玻璃，兼顧採光、排水與防墜安全。`,
        pairs: [
          { id: `pair_03_1`, title: `陽台遮雨棚與欄桿對比`, scene: `glass_canopy`, before: [], after: [] }
        ]
      }
    ];

    /* =========================================================
       狀態
       ========================================================= */
    let appState = {
      viewMode: `side`,
      showDefaultCredentials: false,
      auth: { user: DEFAULT_USER, pass: DEFAULT_PASS },
      cases: JSON.parse(JSON.stringify(DEFAULT_CASES))
    };

    let isAdminLoggedIn = false;
    let lightboxContext = { caseIdx: 0, pairIdx: 0, mode: `side`, sliderPos: 50, beforeIdx: 0, afterIdx: 0 };
    let sliderPositions = {};
    let editorContext = { editingIndex: null, pairs: [] };
    let thumbSelections = {};

    /* =========================================================
       工具
       ========================================================= */
    function escapeHtml(str) {
      return String(str == null ? `` : str)
        .replace(/&/g, `&amp;`)
        .replace(/</g, `&lt;`)
        .replace(/>/g, `&gt;`)
        .replace(/"/g, `&quot;`)
        .replace(/'/g, `&#39;`);
    }

    function uid(prefix) {
      return prefix + Date.now().toString(36) + Math.random().toString(36).slice(2, 5);
    }

    function deepClone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    let toastTimer = null;
    function showToast(message) {
      const el = document.getElementById(`toast`);
      if (!el) return;
      el.textContent = message;
      el.classList.add(`is-visible`);
      clearTimeout(toastTimer);
      toastTimer = setTimeout(function () {
        el.classList.remove(`is-visible`);
      }, 2400);
    }

    /* 壓縮上傳照片，控制 localStorage 容量 */
    function compressImage(file, maxSide, quality) {
      const limit = maxSide || 1500;
      const q = quality || 0.78;
      return new Promise(function (resolve, reject) {
        const reader = new FileReader();
        reader.onload = function () {
          const img = new Image();
          img.onload = function () {
            const scale = Math.min(1, limit / Math.max(img.width, img.height));
            const canvas = document.createElement(`canvas`);
            canvas.width = Math.round(img.width * scale);
            canvas.height = Math.round(img.height * scale);
            const ctx = canvas.getContext(`2d`);
            ctx.fillStyle = `#ffffff`;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL(`image/jpeg`, q));
          };
          img.onerror = reject;
          img.src = reader.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    /* =========================================================
       資料持久化（localStorage）
       ========================================================= */
    function normalizePair(p) {
      const scene = SCENE_TEMPLATES.some(function (t) { return t.id === p.scene; }) ? p.scene : `factory_facade`;
      return {
        id: p.id || uid(`pair_`),
        title: p.title || `施工前後對比`,
        scene: scene,
        before: Array.isArray(p.before) ? p.before.filter(Boolean) : [],
        after: Array.isArray(p.after) ? p.after.filter(Boolean) : []
      };
    }

    function normalizeState(raw) {
      const next = {
        viewMode: raw && raw.viewMode === `slider` ? `slider` : `side`,
        showDefaultCredentials: Boolean(raw && raw.showDefaultCredentials),
        auth: {
          user: (raw && raw.auth && raw.auth.user) ? String(raw.auth.user) : DEFAULT_USER,
          pass: (raw && raw.auth && raw.auth.pass) ? String(raw.auth.pass) : DEFAULT_PASS
        },
        cases: []
      };
      const cases = raw && Array.isArray(raw.cases) ? raw.cases : deepClone(DEFAULT_CASES);
      next.cases = cases.map(function (c, ci) {
        const pairs = Array.isArray(c.pairs) ? c.pairs : [];
        return {
          id: c.id || `case_${ci + 1}`,
          title: c.title || `未命名工程`,
          description: c.description || ``,
          pairs: pairs.map(normalizePair)
        };
      });
      return next;
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORE_KEY);
        if (raw) {
          appState = normalizeState(JSON.parse(raw));
          return true;
        }
      } catch (err) {
        console.warn(`讀取本機資料失敗，改用預設資料`, err);
      }
      appState = normalizeState(null);
      return false;
    }

    let saveQueued = false;
    function persistState() {
      try {
        localStorage.setItem(STORE_KEY, JSON.stringify(appState));
        const t = document.getElementById(`save-status-text`);
        if (t) t.textContent = `已自動儲存`;
        return true;
      } catch (err) {
        const t = document.getElementById(`save-status-text`);
        if (t) t.textContent = `儲存失敗`;
        showToast(`瀏覽器儲存空間不足，請減少照片數量或先匯出備份`);
        return false;
      }
    }

    function generateEngineeringSvg(sceneId, side) {
      const isAfter = side === `after`;
      if (sceneId === `factory_facade`) {
        if (!isAfter) {
          return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前立面外牆鏽蝕浪板與老舊角鐵">
            <defs>
              <linearGradient id="sky-old-ff" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="var(--svg-sky-old-top)"/>
                <stop offset="100%" stop-color="var(--svg-sky-old-bot)"/>
              </linearGradient>
              <pattern id="corrugated-old" width="24" height="500" patternUnits="userSpaceOnUse">
                <rect width="12" height="500" fill="var(--svg-old-metal)"/>
                <rect x="12" width="12" height="500" fill="var(--svg-old-metal-dark)"/>
              </pattern>
            </defs>
            <rect width="800" height="500" fill="url(#sky-old-ff)"/>
            <rect x="60" y="95" width="680" height="345" fill="url(#corrugated-old)"/>
            <polygon points="40,105 400,32 760,105 740,118 400,48 60,118" fill="var(--svg-rust-dark)"/>
            <rect x="110" y="130" width="170" height="190" fill="var(--svg-rust-mid)" opacity="0.58"/>
            <rect x="440" y="185" width="220" height="150" fill="var(--svg-rust-light)" opacity="0.45"/>
            <rect x="210" y="290" width="160" height="130" fill="var(--svg-rust-stain)" opacity="0.5"/>
            <rect x="75" y="105" width="22" height="335" fill="var(--svg-rust-dark)"/>
            <rect x="389" y="50" width="22" height="390" fill="var(--svg-rust-dark)"/>
            <rect x="703" y="105" width="22" height="335" fill="var(--svg-rust-dark)"/>
            <line x1="75" y1="190" x2="725" y2="195" stroke="var(--svg-rust-mid)" stroke-width="8"/>
            <line x1="75" y1="305" x2="725" y2="300" stroke="var(--svg-rust-mid)" stroke-width="8"/>
            <rect x="155" y="140" width="120" height="65" fill="var(--svg-old-concrete-dark)" stroke="var(--svg-rust-dark)" stroke-width="4"/>
            <line x1="155" y1="172" x2="275" y2="172" stroke="var(--svg-rust-light)" stroke-width="3"/>
            <rect x="520" y="140" width="120" height="65" fill="var(--svg-old-concrete-dark)" stroke="var(--svg-rust-dark)" stroke-width="4"/>
            <rect x="315" y="275" width="170" height="165" fill="var(--svg-old-metal-dark)" stroke="var(--svg-rust-dark)" stroke-width="5"/>
            <line x1="315" y1="315" x2="485" y2="322" stroke="var(--svg-rust-mid)" stroke-width="3"/>
            <line x1="315" y1="355" x2="485" y2="352" stroke="var(--svg-rust-mid)" stroke-width="3"/>
            <line x1="315" y1="395" x2="485" y2="402" stroke="var(--svg-rust-mid)" stroke-width="3"/>
            <rect x="0" y="440" width="800" height="60" fill="var(--svg-old-concrete)"/>
            <rect x="55" y="422" width="690" height="18" fill="var(--svg-old-concrete-dark)"/>
          </svg>`;
        }
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後雙層隔熱烤漆鋼板與除鏽塗裝 H 型鋼結構">
          <defs>
            <linearGradient id="sky-new-ff" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="var(--svg-sky-new-top)"/>
              <stop offset="100%" stop-color="var(--svg-sky-new-bot)"/>
            </linearGradient>
            <pattern id="corrugated-new" width="24" height="500" patternUnits="userSpaceOnUse">
              <rect width="14" height="500" fill="var(--svg-panel-clean)"/>
              <rect x="14" width="10" height="500" fill="var(--svg-panel-rib)"/>
            </pattern>
          </defs>
          <rect width="800" height="500" fill="url(#sky-new-ff)"/>
          <rect x="60" y="95" width="680" height="345" fill="url(#corrugated-new)"/>
          <rect x="60" y="95" width="680" height="52" fill="var(--svg-panel-blue)"/>
          <rect x="60" y="147" width="680" height="8" fill="var(--svg-panel-accent)"/>
          <polygon points="36,104 400,28 764,104 748,116 400,44 52,116" fill="var(--svg-steel-clean)"/>
          <rect x="75" y="102" width="24" height="338" fill="var(--svg-steel-clean)"/>
          <rect x="83" y="102" width="8" height="338" fill="var(--svg-steel-highlight)"/>
          <rect x="388" y="46" width="24" height="394" fill="var(--svg-steel-clean)"/>
          <rect x="396" y="46" width="8" height="394" fill="var(--svg-steel-highlight)"/>
          <rect x="701" y="102" width="24" height="338" fill="var(--svg-steel-clean)"/>
          <rect x="709" y="102" width="8" height="338" fill="var(--svg-steel-highlight)"/>
          <rect x="155" y="175" width="130" height="62" rx="4" fill="var(--svg-glass-new)" stroke="var(--svg-steel-clean)" stroke-width="4"/>
          <line x1="220" y1="175" x2="220" y2="237" stroke="var(--svg-steel-clean)" stroke-width="3"/>
          <rect x="515" y="175" width="130" height="62" rx="4" fill="var(--svg-glass-new)" stroke="var(--svg-steel-clean)" stroke-width="4"/>
          <line x1="580" y1="175" x2="580" y2="237" stroke="var(--svg-steel-clean)" stroke-width="3"/>
          <rect x="315" y="275" width="170" height="165" fill="var(--svg-steel-clean-light)" stroke="var(--svg-steel-clean)" stroke-width="5"/>
          <line x1="318" y1="305" x2="482" y2="305" stroke="var(--svg-panel-rib)" stroke-width="2"/>
          <line x1="318" y1="335" x2="482" y2="335" stroke="var(--svg-panel-rib)" stroke-width="2"/>
          <line x1="318" y1="365" x2="482" y2="365" stroke="var(--svg-panel-rib)" stroke-width="2"/>
          <line x1="318" y1="395" x2="482" y2="395" stroke="var(--svg-panel-rib)" stroke-width="2"/>
          <rect x="0" y="440" width="800" height="60" fill="var(--svg-old-concrete-dark)"/>
          <rect x="55" y="424" width="690" height="16" fill="var(--svg-steel-highlight)"/>
        </svg>`;
      }

      if (sceneId === `roof_truss`) {
        if (!isAfter) {
          return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前屋頂桁架鏽蝕與老舊天溝">
            <rect width="800" height="500" fill="var(--svg-sky-old-bot)"/>
            <polygon points="0,120 420,40 800,115 800,260 0,260" fill="var(--svg-old-metal-dark)"/>
            <line x1="40" y1="165" x2="760" y2="150" stroke="var(--svg-rust-dark)" stroke-width="18"/>
            <line x1="40" y1="245" x2="760" y2="250" stroke="var(--svg-rust-mid)" stroke-width="16"/>
            <polyline points="80,245 160,162 240,246 320,158 400,247 480,155 560,248 640,152 720,249" fill="none" stroke="var(--svg-rust-light)" stroke-width="10"/>
            <rect x="0" y="255" width="800" height="44" fill="var(--svg-rust-dark)"/>
            <rect x="90" y="260" width="180" height="34" fill="var(--svg-rust-stain)" opacity="0.7"/>
            <rect x="470" y="258" width="210" height="36" fill="var(--svg-rust-mid)" opacity="0.65"/>
            <rect x="0" y="299" width="800" height="201" fill="var(--svg-old-concrete)"/>
            <rect x="145" y="299" width="22" height="201" fill="var(--svg-rust-mid)"/>
            <rect x="625" y="299" width="22" height="201" fill="var(--svg-rust-mid)"/>
            <path d="M 180 299 Q 200 365 188 430" stroke="var(--svg-rust-stain)" stroke-width="8" fill="none" opacity="0.65"/>
            <path d="M 520 299 Q 535 370 524 445" stroke="var(--svg-rust-stain)" stroke-width="10" fill="none" opacity="0.65"/>
          </svg>`;
        }
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後防鏽桁架與不鏽鋼天溝收邊">
          <rect width="800" height="500" fill="var(--svg-sky-new-bot)"/>
          <polygon points="0,115 420,36 800,115 800,255 0,255" fill="var(--svg-steel-clean)"/>
          <line x1="30" y1="158" x2="770" y2="158" stroke="var(--svg-steel-highlight)" stroke-width="16"/>
          <line x1="30" y1="242" x2="770" y2="242" stroke="var(--svg-steel-highlight)" stroke-width="16"/>
          <polyline points="80,242 160,158 240,242 320,158 400,242 480,158 560,242 640,158 720,242" fill="none" stroke="var(--svg-panel-clean)" stroke-width="10"/>
          <rect x="0" y="252" width="800" height="40" fill="var(--svg-stainless)"/>
          <rect x="0" y="252" width="800" height="7" fill="var(--svg-panel-accent)"/>
          <rect x="0" y="286" width="800" height="6" fill="var(--svg-stainless-dark)"/>
          <rect x="0" y="292" width="800" height="208" fill="var(--svg-panel-clean)"/>
          <rect x="145" y="292" width="24" height="208" fill="var(--svg-steel-clean)"/>
          <rect x="625" y="292" width="24" height="208" fill="var(--svg-steel-clean)"/>
          <circle cx="160" cy="158" r="7" fill="var(--svg-panel-accent)"/>
          <circle cx="320" cy="158" r="7" fill="var(--svg-panel-accent)"/>
          <circle cx="480" cy="158" r="7" fill="var(--svg-panel-accent)"/>
          <circle cx="640" cy="158" r="7" fill="var(--svg-panel-accent)"/>
        </svg>`;
      }

      if (sceneId === `roller_door`) {
        if (!isAfter) {
          return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前傳統鍍鋅鐵捲門卡頓變形">
            <rect width="800" height="500" fill="var(--svg-basement-dark)"/>
            <rect x="70" y="65" width="660" height="355" fill="var(--svg-basement-wall)"/>
            <rect x="150" y="95" width="500" height="325" fill="var(--svg-old-metal)"/>
            <line x1="150" y1="135" x2="650" y2="142" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <line x1="150" y1="175" x2="650" y2="170" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <line x1="150" y1="215" x2="650" y2="225" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <line x1="150" y1="255" x2="650" y2="248" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <line x1="150" y1="295" x2="650" y2="304" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <line x1="150" y1="335" x2="650" y2="330" stroke="var(--svg-old-metal-dark)" stroke-width="4"/>
            <polygon points="240,210 380,230 350,315 220,280" fill="var(--svg-rust-mid)" opacity="0.5"/>
            <rect x="132" y="95" width="18" height="325" fill="var(--svg-rust-dark)"/>
            <rect x="650" y="95" width="18" height="325" fill="var(--svg-rust-dark)"/>
            <rect x="130" y="55" width="540" height="44" fill="var(--svg-old-metal-dark)"/>
            <polygon points="0,420 800,420 800,500 0,500" fill="var(--svg-old-concrete-dark)"/>
            <circle cx="695" cy="180" r="10" fill="var(--svg-red-led)"/>
          </svg>`;
        }
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後高強度鋁合金消音快速捲門與紅外線感應">
          <rect width="800" height="500" fill="var(--svg-basement-dark)"/>
          <rect x="70" y="65" width="660" height="355" fill="var(--svg-basement-wall)"/>
          <rect x="150" y="95" width="500" height="325" fill="var(--svg-stainless)"/>
          <rect x="150" y="190" width="500" height="48" fill="var(--svg-glass-new)" opacity="0.88"/>
          <line x1="150" y1="126" x2="650" y2="126" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <line x1="150" y1="158" x2="650" y2="158" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <line x1="150" y1="270" x2="650" y2="270" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <line x1="150" y1="302" x2="650" y2="302" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <line x1="150" y1="334" x2="650" y2="334" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <line x1="150" y1="366" x2="650" y2="366" stroke="var(--svg-stainless-dark)" stroke-width="3"/>
          <rect x="130" y="95" width="20" height="325" fill="var(--svg-steel-clean)"/>
          <rect x="650" y="95" width="20" height="325" fill="var(--svg-steel-clean)"/>
          <rect x="128" y="52" width="544" height="44" rx="6" fill="var(--svg-panel-blue)"/>
          <rect x="128" y="88" width="544" height="6" fill="var(--svg-panel-accent)"/>
          <circle cx="140" cy="360" r="8" fill="var(--svg-green-led)"/>
          <circle cx="660" cy="360" r="8" fill="var(--svg-green-led)"/>
          <line x1="148" y1="360" x2="652" y2="360" stroke="var(--svg-green-led)" stroke-width="2" stroke-dasharray="6 6"/>
          <polygon points="0,420 800,420 800,500 0,500" fill="var(--svg-basement-floor)"/>
          <rect x="150" y="424" width="500" height="10" fill="var(--svg-safety-yellow)"/>
        </svg>`;
      }

      if (sceneId === `glass_canopy`) {
        if (!isAfter) {
          return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前老化龜裂 PC 板與鏽蝕鐵窗">
            <rect width="800" height="500" fill="var(--svg-sky-old-bot)"/>
            <polygon points="80,145 720,90 760,185 110,235" fill="var(--svg-glass-old)" stroke="var(--svg-rust-dark)" stroke-width="6"/>
            <path d="M 240 130 L 295 190 L 265 215" stroke="var(--svg-rust-stain)" stroke-width="4" fill="none"/>
            <path d="M 520 110 L 575 165 L 540 192" stroke="var(--svg-rust-stain)" stroke-width="4" fill="none"/>
            <rect x="115" y="230" width="16" height="210" fill="var(--svg-rust-dark)"/>
            <rect x="685" y="185" width="16" height="255" fill="var(--svg-rust-dark)"/>
            <rect x="131" y="285" width="554" height="14" fill="var(--svg-rust-mid)"/>
            <rect x="131" y="424" width="554" height="16" fill="var(--svg-rust-mid)"/>
            <line x1="210" y1="285" x2="210" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <line x1="295" y1="285" x2="295" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <line x1="380" y1="285" x2="380" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <line x1="465" y1="285" x2="465" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <line x1="550" y1="285" x2="550" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <line x1="635" y1="285" x2="635" y2="435" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <rect x="0" y="440" width="800" height="60" fill="var(--svg-old-concrete)"/>
          </svg>`;
        }
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後 304 不鏽鋼格柵與膠合強化玻璃採光罩">
          <defs>
            <linearGradient id="sky-new-gc" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="var(--svg-sky-new-top)"/>
              <stop offset="100%" stop-color="var(--svg-sky-new-bot)"/>
            </linearGradient>
          </defs>
          <rect width="800" height="500" fill="url(#sky-new-gc)"/>
          <polygon points="80,140 720,86 760,180 110,230" fill="var(--svg-glass-new)" opacity="0.88" stroke="var(--svg-stainless-dark)" stroke-width="6"/>
          <line x1="245" y1="126" x2="275" y2="217" stroke="var(--svg-stainless-dark)" stroke-width="6"/>
          <line x1="410" y1="112" x2="440" y2="204" stroke="var(--svg-stainless-dark)" stroke-width="6"/>
          <line x1="575" y1="98" x2="605" y2="191" stroke="var(--svg-stainless-dark)" stroke-width="6"/>
          <polygon points="150,155 215,150 185,205 120,210" fill="var(--svg-glass-glint)" opacity="0.55"/>
          <polygon points="465,128 530,122 500,178 435,184" fill="var(--svg-glass-glint)" opacity="0.55"/>
          <rect x="115" y="226" width="18" height="214" fill="var(--svg-stainless)"/>
          <rect x="685" y="180" width="18" height="260" fill="var(--svg-stainless)"/>
          <rect x="133" y="284" width="552" height="14" fill="var(--svg-stainless)" stroke="var(--svg-stainless-dark)" stroke-width="2"/>
          <rect x="133" y="424" width="552" height="16" fill="var(--svg-stainless)" stroke="var(--svg-stainless-dark)" stroke-width="2"/>
          <rect x="195" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="265" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="335" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="405" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="475" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="545" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="615" y="298" width="12" height="126" fill="var(--svg-stainless)"/>
          <rect x="0" y="440" width="800" height="60" fill="var(--svg-warm-tile)"/>
        </svg>`;
      }

      if (sceneId === `steel_stair`) {
        if (!isAfter) {
          return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前老舊鏽蝕鋼構樓梯與扶手">
            <rect width="800" height="500" fill="var(--svg-sky-old-bot)"/>
            <polygon points="120,420 580,120 640,120 180,420" fill="var(--svg-rust-dark)"/>
            <line x1="120" y1="320" x2="580" y2="20" stroke="var(--svg-rust-mid)" stroke-width="10"/>
            <rect x="180" y="370" width="90" height="16" fill="var(--svg-rust-light)"/>
            <rect x="265" y="315" width="90" height="16" fill="var(--svg-rust-light)"/>
            <rect x="350" y="260" width="90" height="16" fill="var(--svg-rust-light)"/>
            <rect x="435" y="205" width="90" height="16" fill="var(--svg-rust-light)"/>
            <rect x="520" y="150" width="90" height="16" fill="var(--svg-rust-light)"/>
            <rect x="0" y="420" width="800" height="80" fill="var(--svg-old-concrete)"/>
          </svg>`;
        }
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後嶄新防滑鋼構樓梯與不鏽鋼護欄">
          <rect width="800" height="500" fill="var(--svg-sky-new-bot)"/>
          <polygon points="120,420 580,120 640,120 180,420" fill="var(--svg-steel-clean)"/>
          <line x1="120" y1="320" x2="580" y2="20" stroke="var(--svg-stainless-dark)" stroke-width="10"/>
          <rect x="180" y="370" width="95" height="16" fill="var(--svg-stainless)"/>
          <rect x="265" y="315" width="95" height="16" fill="var(--svg-stainless)"/>
          <rect x="350" y="260" width="95" height="16" fill="var(--svg-stainless)"/>
          <rect x="435" y="205" width="95" height="16" fill="var(--svg-stainless)"/>
          <rect x="520" y="150" width="95" height="16" fill="var(--svg-stainless)"/>
          <rect x="0" y="420" width="800" height="80" fill="var(--svg-old-concrete-dark)"/>
        </svg>`;
      }

      /* Default: hbeam_reinforce */
      if (!isAfter) {
        return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工前 H 型鋼表面鏽蝕剝落">
          <rect width="800" height="500" fill="var(--svg-sky-old-bot)"/>
          <rect x="110" y="60" width="90" height="380" fill="var(--svg-rust-dark)"/>
          <rect x="600" y="60" width="90" height="380" fill="var(--svg-rust-dark)"/>
          <rect x="110" y="120" width="580" height="72" fill="var(--svg-rust-mid)"/>
          <rect x="240" y="132" width="160" height="48" fill="var(--svg-rust-stain)" opacity="0.7"/>
          <rect x="0" y="440" width="800" height="60" fill="var(--svg-old-concrete)"/>
        </svg>`;
      }
      return `<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="施工後噴砂除鏽與環氧防鏽漆 H 型鋼">
        <rect width="800" height="500" fill="var(--svg-sky-new-bot)"/>
        <rect x="110" y="60" width="90" height="380" fill="var(--svg-steel-clean)"/>
        <rect x="145" y="60" width="20" height="380" fill="var(--svg-steel-highlight)"/>
        <rect x="600" y="60" width="90" height="380" fill="var(--svg-steel-clean)"/>
        <rect x="635" y="60" width="20" height="380" fill="var(--svg-steel-highlight)"/>
        <rect x="110" y="120" width="580" height="72" fill="var(--svg-steel-clean)"/>
        <rect x="110" y="148" width="580" height="16" fill="var(--svg-panel-accent)"/>
        <rect x="0" y="440" width="800" height="60" fill="var(--svg-old-concrete-dark)"/>
      </svg>`;
    }



    /* =========================================================
       媒體渲染：多張照片 → 主圖 + 縮圖列
       ========================================================= */
    function photoListOf(pair, side) {
      const list = pair && Array.isArray(pair[side]) ? pair[side] : [];
      return list;
    }

    function currentIndexOf(pair, side, key) {
      const list = photoListOf(pair, side);
      const picked = thumbSelections[key];
      if (typeof picked === `number` && picked >= 0 && picked < list.length) return picked;
      return 0;
    }

    /* 單張媒體（照片或示意圖） */
    function renderSingleMedia(pair, side, index, options) {
      const opts = options || {};
      const list = photoListOf(pair, side);
      if (list.length === 0) {
        return generateEngineeringSvg(pair.scene || `factory_facade`, side);
      }
      const safeIdx = Math.min(Math.max(index || 0, 0), list.length - 1);
      const src = list[safeIdx];
      const label = side === `before` ? `施工前` : `施工後`;
      const alt = `${pair.title} ${label} 照片 ${safeIdx + 1}`;
      if (opts.zoomable) {
        return `<img src="${escapeHtml(src)}" alt="${escapeHtml(alt)}" data-zoom-src="${escapeHtml(src)}" data-zoom-title="${escapeHtml(pair.title)}" data-zoom-label="${escapeHtml(label)} 第 ${safeIdx + 1} 張">`;
      }
      return `<img src="${escapeHtml(src)}" alt="${escapeHtml(alt)}">`;
    }

    /* 縮圖列（多張時才顯示） */
    function renderThumbStrip(pair, side, key, activeIdx) {
      const list = photoListOf(pair, side);
      if (list.length <= 1) return ``;
      return `<div class="thumb-strip" role="tablist" aria-label="${escapeHtml(pair.title)} ${side === 'before' ? '施工前' : '施工後'}照片選擇">
        ${list.map(function (src, i) {
          return `<button type="button" role="tab" aria-selected="${i === activeIdx}" class="${i === activeIdx ? `is-current` : ``}" onclick="selectThumb('${escapeHtml(key)}','${escapeHtml(side)}',${i})" title="第 ${i + 1} 張">
            <img src="${escapeHtml(src)}" alt="第 ${i + 1} 張縮圖">
          </button>`;
        }).join(``)}
      </div>`;
    }

    function selectThumb(key, side, idx) {
      thumbSelections[`${key}_${side}`] = idx;
      renderCases();
    }

    /* 前台：並排對比的單一側 */
    function renderSideFrame(pair, side, caseIdx, pairIdx) {
      const key = `main_${caseIdx}_${pairIdx}`;
      const list = photoListOf(pair, side);
      const idx = currentIndexOf(pair, side, `${key}_${side}`);
      const countBadge = list.length > 1 ? `<span class="media-count">${idx + 1} / ${list.length}</span>` : ``;
      const pill = `<span class="pill-badge ${side}">${side === `before` ? `BEFORE · 施工前` : `AFTER · 施工後`}</span>`;
      return `<div class="media-stack">
        <div class="media-frame" role="button" tabindex="0" aria-label="放大檢視 ${escapeHtml(pair.title)} ${side === 'before' ? '施工前' : '施工後'}" onclick="openLightbox(${caseIdx}, ${pairIdx})" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();openLightbox(${caseIdx}, ${pairIdx});}">
          ${pill}
          ${countBadge}
          ${renderSingleMedia(pair, side, idx, { zoomable: false })}
        </div>
        ${renderThumbStrip(pair, side, `${key}_${side}`, idx)}
      </div>`;
    }

    /* 前台：拉桿對比 */
    function renderSliderStage(pair, sliderKey, initialPos) {
      const pos = typeof initialPos === `number` ? initialPos : 50;
      const beforeList = photoListOf(pair, `before`);
      const afterList = photoListOf(pair, `after`);
      const bIdx = currentIndexOf(pair, `before`, `${sliderKey}_before`);
      const aIdx = currentIndexOf(pair, `after`, `${sliderKey}_after`);
      const counts = (beforeList.length > 1 || afterList.length > 1)
        ? `<span class="media-count">前 ${bIdx + 1}/${beforeList.length || 1}　後 ${aIdx + 1}/${afterList.length || 1}</span>`
        : ``;
      return `
        <div class="slider-stage" data-slider-key="${escapeHtml(sliderKey)}" style="--pos: ${pos}%;" role="slider" tabindex="0" aria-label="${escapeHtml(pair.title)} 施工前後拉桿對比" aria-valuemin="0" aria-valuemax="100" aria-valuenow="${Math.round(pos)}" onkeydown="handleSliderKeydown(event, '${escapeHtml(sliderKey)}')" onpointerdown="startSliderDrag(event, '${escapeHtml(sliderKey)}')">
          <span class="pill-badge before">BEFORE · 施工前</span>
          <span class="pill-badge after">AFTER · 施工後</span>
          ${counts}
          <div class="slider-layer slider-after-layer">
            ${renderSingleMedia(pair, `after`, aIdx, {})}
          </div>
          <div class="slider-layer slider-before-layer">
            ${renderSingleMedia(pair, `before`, bIdx, {})}
          </div>
          <div class="slider-divider" aria-hidden="true"></div>
          <div class="slider-handle" aria-hidden="true">
            <i data-lucide="move-horizontal" aria-hidden="true"></i>
          </div>
        </div>
        <div class="slider-hint-bar">
          <span>拖曳中央拉桿或點擊畫面左右檢視差異</span>
          <span>支援鍵盤左右方向鍵微調</span>
        </div>
      `;
    }

    /* =========================================================
       前台：工程實績
       ========================================================= */
    function renderCases() {
      const container = document.getElementById(`cases-container`);
      if (!container) return;

      const btnSide = document.getElementById(`btn-mode-side`);
      const btnSlider = document.getElementById(`btn-mode-slider`);
      if (btnSide) btnSide.classList.toggle(`is-active`, appState.viewMode === `side`);
      if (btnSlider) btnSlider.classList.toggle(`is-active`, appState.viewMode === `slider`);

      if (!appState.cases || appState.cases.length === 0) {
        container.innerHTML = `
          <div class="empty-state">
            <h2>目前尚無工程實績紀錄</h2>
            <p>請透過右下角管理員登入後台新增工程案例與施工前後對比圖組。</p>
          </div>
        `;
        refreshIcons();
        return;
      }

      container.innerHTML = appState.cases.map(function (c, cIdx) {
        const caseCode = `CASE ` + String(cIdx + 1).padStart(2, `0`);
        const pairs = c.pairs || [];
        const pairsHtml = pairs.map(function (p, pIdx) {
          const sliderKey = `main_${cIdx}_${pIdx}`;
          const currentPos = typeof sliderPositions[sliderKey] === `number` ? sliderPositions[sliderKey] : 50;
          const bodyHtml = appState.viewMode === `side`
            ? `<div class="side-by-side-grid">
                ${renderSideFrame(p, `before`, cIdx, pIdx)}
                ${renderSideFrame(p, `after`, cIdx, pIdx)}
              </div>`
            : renderSliderStage(p, sliderKey, currentPos);

          return `
            <div class="pair-block">
              <div class="pair-header">
                <h3 class="pair-title">
                  <span class="pair-dot" aria-hidden="true"></span>
                  <span>${escapeHtml(p.title)}</span>
                </h3>
                <button type="button" class="btn-zoom" onclick="openLightbox(${cIdx}, ${pIdx})">
                  <i data-lucide="maximize-2" aria-hidden="true"></i>
                  <span>放大檢視</span>
                </button>
              </div>
              ${bodyHtml}
            </div>
          `;
        }).join(``);

        return `
          <article class="case-card">
            <div class="case-card-header">
              <div class="case-meta-row">
                <span class="case-code-badge">${caseCode}</span>
                <span class="pair-count-badge">${pairs.length} 組對比圖</span>
              </div>
              <h2 class="case-title">${escapeHtml(c.title)}</h2>
              <p class="case-desc">${escapeHtml(c.description)}</p>
            </div>
            <div class="pairs-stack">
              ${pairsHtml}
            </div>
          </article>
        `;
      }).join(``);

      bindZoomImages(container);
      refreshIcons();
    }

    function bindZoomImages(scope) {
      (scope || document).querySelectorAll(`[data-zoom-src]`).forEach(function (img) {
        img.addEventListener(`click`, function (ev) {
          ev.stopPropagation();
          openImageViewer(img.getAttribute(`data-zoom-src`), img.getAttribute(`data-zoom-title`), img.getAttribute(`data-zoom-label`));
        });
      });
    }

    function refreshIcons() {
      if (window.lucide && typeof window.lucide.createIcons === `function`) {
        window.lucide.createIcons();
      }
    }

    function setViewMode(mode) {
      appState.viewMode = mode === `slider` ? `slider` : `side`;
      renderCases();
      persistState();
    }

    /* =========================================================
       拉桿互動
       ========================================================= */
    function updateSliderVisual(sliderKey, percent) {
      const clamped = Math.max(2, Math.min(98, percent));
      if (sliderKey === `lightbox`) {
        lightboxContext.sliderPos = clamped;
      } else {
        sliderPositions[sliderKey] = clamped;
      }
      const el = document.querySelector(`[data-slider-key="${sliderKey}"]`);
      if (el) {
        el.style.setProperty(`--pos`, `${clamped}%`);
        el.setAttribute(`aria-valuenow`, String(Math.round(clamped)));
      }
    }

    function startSliderDrag(event, sliderKey) {
      const stage = event.currentTarget;
      if (!stage) return;
      event.preventDefault();

      function calcPercent(clientX) {
        const rect = stage.getBoundingClientRect();
        if (!rect.width) return 50;
        return ((clientX - rect.left) / rect.width) * 100;
      }

      updateSliderVisual(sliderKey, calcPercent(event.clientX));

      function onMove(moveEvent) {
        updateSliderVisual(sliderKey, calcPercent(moveEvent.clientX));
      }
      function onUp() {
        window.removeEventListener(`pointermove`, onMove);
        window.removeEventListener(`pointerup`, onUp);
        window.removeEventListener(`pointercancel`, onUp);
      }

      window.addEventListener(`pointermove`, onMove);
      window.addEventListener(`pointerup`, onUp);
      window.addEventListener(`pointercancel`, onUp);
    }

    function handleSliderKeydown(event, sliderKey) {
      const current = sliderKey === `lightbox`
        ? lightboxContext.sliderPos
        : (typeof sliderPositions[sliderKey] === `number` ? sliderPositions[sliderKey] : 50);

      if (event.key === `ArrowLeft`) {
        event.preventDefault();
        updateSliderVisual(sliderKey, current - 4);
      } else if (event.key === `ArrowRight`) {
        event.preventDefault();
        updateSliderVisual(sliderKey, current + 4);
      }
    }

    /* =========================================================
       放大檢視（Lightbox）
       ========================================================= */
    function openLightbox(caseIdx, pairIdx) {
      lightboxContext.caseIdx = caseIdx;
      lightboxContext.pairIdx = pairIdx;
      lightboxContext.mode = appState.viewMode;
      lightboxContext.sliderPos = 50;
      lightboxContext.beforeIdx = 0;
      lightboxContext.afterIdx = 0;
      renderLightbox();
      openModal(`lightbox-modal`);
    }

    function setLightboxMode(mode) {
      lightboxContext.mode = mode === `slider` ? `slider` : `side`;
      renderLightbox();
    }

    function stepLightboxPair(delta) {
      const c = appState.cases[lightboxContext.caseIdx];
      if (!c || !c.pairs || c.pairs.length === 0) return;
      const len = c.pairs.length;
      lightboxContext.pairIdx = (lightboxContext.pairIdx + delta + len) % len;
      lightboxContext.sliderPos = 50;
      lightboxContext.beforeIdx = 0;
      lightboxContext.afterIdx = 0;
      renderLightbox();
    }

    function stepLightboxPhoto(side, delta) {
      const c = appState.cases[lightboxContext.caseIdx];
      if (!c) return;
      const p = (c.pairs || [])[lightboxContext.pairIdx];
      if (!p) return;
      const list = photoListOf(p, side);
      if (list.length <= 1) return;
      const key = side === `before` ? `beforeIdx` : `afterIdx`;
      lightboxContext[key] = (lightboxContext[key] + delta + list.length) % list.length;
      renderLightbox();
    }

    function renderLightbox() {
      const c = appState.cases[lightboxContext.caseIdx];
      if (!c) return;
      const pairs = c.pairs || [];
      const p = pairs[lightboxContext.pairIdx];
      if (!p) return;

      const titleEl = document.getElementById(`lightbox-title`);
      const subEl = document.getElementById(`lightbox-subtitle`);
      const stageEl = document.getElementById(`lightbox-stage`);
      const navEl = document.getElementById(`lightbox-nav-btns`);
      const btnSide = document.getElementById(`lb-btn-side`);
      const btnSlider = document.getElementById(`lb-btn-slider`);

      if (titleEl) titleEl.textContent = p.title;
      if (subEl) subEl.textContent = `CASE ${String(lightboxContext.caseIdx + 1).padStart(2, `0`)} · ${c.title}`;
      if (btnSide) btnSide.classList.toggle(`is-active`, lightboxContext.mode === `side`);
      if (btnSlider) btnSlider.classList.toggle(`is-active`, lightboxContext.mode === `slider`);

      const beforeCount = photoListOf(p, `before`).length;
      const afterCount = photoListOf(p, `after`).length;

      if (navEl) {
        let nav = ``;
        if (pairs.length > 1) {
          nav += `<button type="button" class="btn-secondary" onclick="stepLightboxPair(-1)">上一組</button>
                  <button type="button" class="btn-secondary" onclick="stepLightboxPair(1)">下一組</button>`;
        }
        if (beforeCount > 1) {
          nav += `<button type="button" class="btn-secondary" onclick="stepLightboxPhoto('before',-1)">前照片 ←</button>
                  <button type="button" class="btn-secondary" onclick="stepLightboxPhoto('before',1)">前照片 →</button>`;
        }
        if (afterCount > 1) {
          nav += `<button type="button" class="btn-secondary" onclick="stepLightboxPhoto('after',-1)">後照片 ←</button>
                  <button type="button" class="btn-secondary" onclick="stepLightboxPhoto('after',1)">後照片 →</button>`;
        }
        navEl.innerHTML = nav;
      }

      if (stageEl) {
        if (lightboxContext.mode === `side`) {
          stageEl.innerHTML = `<div class="side-by-side-grid">
            <div class="media-stack">
              <div class="media-frame" style="cursor: default;">
                <span class="pill-badge before">BEFORE · 施工前</span>
                ${beforeCount > 1 ? `<span class="media-count">${lightboxContext.beforeIdx + 1} / ${beforeCount}</span>` : ``}
                ${renderSingleMedia(p, `before`, lightboxContext.beforeIdx, { zoomable: true })}
              </div>
              ${renderThumbStripLightbox(p, `before`, lightboxContext.beforeIdx)}
            </div>
            <div class="media-stack">
              <div class="media-frame" style="cursor: default;">
                <span class="pill-badge after">AFTER · 施工後</span>
                ${afterCount > 1 ? `<span class="media-count">${lightboxContext.afterIdx + 1} / ${afterCount}</span>` : ``}
                ${renderSingleMedia(p, `after`, lightboxContext.afterIdx, { zoomable: true })}
              </div>
              ${renderThumbStripLightbox(p, `after`, lightboxContext.afterIdx)}
            </div>
          </div>`;
          bindZoomImages(stageEl);
        } else {
          stageEl.innerHTML = renderSliderStage(p, `lightbox`, lightboxContext.sliderPos);
        }
      }

      refreshIcons();
    }

    function renderThumbStripLightbox(pair, side, activeIdx) {
      const list = photoListOf(pair, side);
      if (list.length <= 1) return ``;
      return `<div class="thumb-strip">
        ${list.map(function (src, i) {
          return `<button type="button" class="${i === activeIdx ? `is-current` : ``}" onclick="setLightboxPhoto('${side}',${i})" title="第 ${i + 1} 張">
            <img src="${escapeHtml(src)}" alt="第 ${i + 1} 張縮圖">
          </button>`;
        }).join(``)}
      </div>`;
    }

    function setLightboxPhoto(side, idx) {
      if (side === `before`) lightboxContext.beforeIdx = idx;
      else lightboxContext.afterIdx = idx;
      renderLightbox();
    }

    /* 單張照片全螢幕預覽 */
    function openImageViewer(src, title, label) {
      const stage = document.getElementById(`image-viewer-stage`);
      const t = document.getElementById(`image-viewer-title`);
      const s = document.getElementById(`image-viewer-subtitle`);
      if (t) t.textContent = title || `照片預覽`;
      if (s) s.textContent = label || ``;
      if (stage) {
        stage.innerHTML = `<img src="${escapeHtml(src)}" alt="${escapeHtml(title || '照片')}" style="width:100%;max-height:70vh;object-fit:contain;display:block;border-radius:var(--rounded-md);background:var(--surface-container-low);">`;
      }
      openModal(`image-viewer`);
    }

    /* =========================================================
       Modal 輔助
       ========================================================= */
    function openModal(id) {
      const el = document.getElementById(id);
      if (el) {
        el.classList.add(`is-open`);
        document.body.style.overflow = `hidden`;
      }
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      if (el) {
        el.classList.remove(`is-open`);
        if (!document.querySelector(`.modal-overlay.is-open`)) {
          document.body.style.overflow = ``;
        }
      }
    }

    function handleBackdropClick(event, id) {
      if (event.target && event.target.id === id) {
        closeModal(id);
      }
    }

    /* =========================================================
       登入 / 登出
       ========================================================= */
    function updateFloatingAdminButton() {
      const label = document.getElementById(`floating-admin-label`);
      if (label) {
        label.textContent = isAdminLoggedIn ? `管理後台` : `管理員登入`;
      }
    }

    function syncLoginHintVisibility() {
      const hintEl = document.getElementById(`login-credential-hint`);
      if (hintEl) {
        hintEl.textContent = `預設驗證資料：${appState.auth.user} / ${appState.auth.pass}`;
        hintEl.classList.toggle(`is-visible`, Boolean(appState.showDefaultCredentials));
      }
    }

    function openAdminEntry() {
      if (isAdminLoggedIn) {
        renderAdminDashboard();
        openModal(`admin-modal`);
      } else {
        const userEl = document.getElementById(`login-username`);
        const passEl = document.getElementById(`login-password`);
        const errEl = document.getElementById(`login-error-msg`);
        if (userEl) userEl.value = ``;
        if (passEl) passEl.value = ``;
        if (errEl) {
          errEl.textContent = ``;
          errEl.classList.remove(`is-visible`);
        }
        syncLoginHintVisibility();
        openModal(`login-modal`);
      }
    }

    function handleLoginSubmit(event) {
      event.preventDefault();
      const userEl = document.getElementById(`login-username`);
      const passEl = document.getElementById(`login-password`);
      const errEl = document.getElementById(`login-error-msg`);

      const username = userEl ? userEl.value.trim() : ``;
      const password = passEl ? passEl.value : ``;

      if (username === appState.auth.user && password === appState.auth.pass) {
        isAdminLoggedIn = true;
        updateFloatingAdminButton();
        closeModal(`login-modal`);
        renderAdminDashboard();
        openModal(`admin-modal`);
      } else {
        if (errEl) {
          errEl.textContent = `帳號或密碼不正確，請重新確認後再試。`;
          errEl.classList.add(`is-visible`);
        }
      }
    }

    function handleLogout() {
      isAdminLoggedIn = false;
      updateFloatingAdminButton();
      cancelCaseEditor();
      closeModal(`admin-modal`);
    }

    /* =========================================================
       後台儀表板
       ========================================================= */
    function showAdminFeedback(message, isError) {
      const box = document.getElementById(`admin-feedback-msg`);
      if (!box) return;
      box.textContent = message;
      box.className = `inline-alert is-visible ${isError ? `is-error` : `is-success`}`;
      setTimeout(function () {
        if (box.classList.contains(`is-visible`)) box.classList.remove(`is-visible`);
      }, 3200);
    }

    function renderAdminDashboard() {
      const totalPairs = appState.cases.reduce(function (sum, c) {
        return sum + (c.pairs ? c.pairs.length : 0);
      }, 0);

      const statCases = document.getElementById(`stat-cases-count`);
      const statPairs = document.getElementById(`stat-pairs-count`);
      const statHint = document.getElementById(`stat-hint-status`);
      const toggleBtn = document.getElementById(`toggle-hint-btn`);

      if (statCases) statCases.textContent = String(appState.cases.length);
      if (statPairs) statPairs.textContent = String(totalPairs);
      if (statHint) statHint.textContent = appState.showDefaultCredentials ? `顯示中` : `已隱藏`;
      if (toggleBtn) toggleBtn.setAttribute(`aria-checked`, appState.showDefaultCredentials ? `true` : `false`);

      const listEl = document.getElementById(`admin-case-list`);
      if (!listEl) return;

      if (appState.cases.length === 0) {
        listEl.innerHTML = `<p style="margin: 0; color: var(--on-surface-variant);">目前沒有任何工程案例，請點擊右上方「新增工程案例」。</p>`;
        refreshIcons();
        return;
      }

      listEl.innerHTML = appState.cases.map(function (c, idx) {
        const code = `CASE ` + String(idx + 1).padStart(2, `0`);
        const pairCount = c.pairs ? c.pairs.length : 0;
        const photoCount = (c.pairs || []).reduce(function (sum, p) {
          return sum + ((p.before || []).length) + ((p.after || []).length);
        }, 0);
        return `
          <div class="admin-case-item">
            <div class="admin-case-info">
              <div class="admin-case-actions">
                <span class="case-code-badge">${code}</span>
                <span class="pair-count-badge">${pairCount} 組對比圖</span>
                <span class="pair-count-badge">${photoCount} 張照片</span>
              </div>
              <strong>${escapeHtml(c.title)}</strong>
              <span style="font-size: 0.875rem; color: var(--on-surface-variant);">${escapeHtml(c.description)}</span>
            </div>
            <div class="admin-case-actions">
              <button type="button" class="btn-secondary" onclick="moveCase(${idx}, -1)" ${idx === 0 ? `disabled style="opacity:.4"` : ``} aria-label="上移">
                <i data-lucide="arrow-up" aria-hidden="true"></i>
              </button>
              <button type="button" class="btn-secondary" onclick="moveCase(${idx}, 1)" ${idx === appState.cases.length - 1 ? `disabled style="opacity:.4"` : ``} aria-label="下移">
                <i data-lucide="arrow-down" aria-hidden="true"></i>
              </button>
              <button type="button" class="btn-secondary" onclick="openEditCaseEditor(${idx})">
                <i data-lucide="pencil" aria-hidden="true"></i>
                <span>編輯</span>
              </button>
              <button type="button" class="btn-danger" onclick="deleteCaseInline(this, ${idx})">
                <i data-lucide="trash-2" aria-hidden="true"></i>
                <span>刪除</span>
              </button>
            </div>
          </div>
        `;
      }).join(``);

      refreshIcons();
    }

    function moveCase(idx, delta) {
      const target = idx + delta;
      if (target < 0 || target >= appState.cases.length) return;
      const tmp = appState.cases[idx];
      appState.cases[idx] = appState.cases[target];
      appState.cases[target] = tmp;
      renderCases();
      renderAdminDashboard();
      persistState();
    }

    function toggleDefaultCredentialHint() {
      appState.showDefaultCredentials = !appState.showDefaultCredentials;
      syncLoginHintVisibility();
      renderAdminDashboard();
      persistState();
      showAdminFeedback(
        appState.showDefaultCredentials
          ? `已開啟：前台登入視窗將顯示預設驗證資料。`
          : `已關閉：前台登入視窗將隱藏預設驗證資料。`,
        false
      );
    }

    function deleteCaseInline(btn, idx) {
      if (!btn) return;
      if (btn.dataset.armed !== `true`) {
        btn.dataset.armed = `true`;
        btn.classList.add(`is-armed`);
        btn.innerHTML = `<span>確定刪除？</span>`;
        setTimeout(function () {
          if (btn.dataset.armed === `true` && btn.isConnected) {
            btn.dataset.armed = `false`;
            btn.classList.remove(`is-armed`);
            btn.innerHTML = `<i data-lucide="trash-2" aria-hidden="true"></i><span>刪除</span>`;
            refreshIcons();
          }
        }, 3200);
        return;
      }
      appState.cases.splice(idx, 1);
      renderCases();
      renderAdminDashboard();
      persistState();
      showAdminFeedback(`已刪除該筆工程案例。`, false);
    }

    function handleResetDefaults(btn) {
      if (!btn) return;
      if (btn.dataset.armed !== `true`) {
        btn.dataset.armed = `true`;
        btn.textContent = `點擊確認還原`;
        setTimeout(function () {
          if (btn.dataset.armed === `true` && btn.isConnected) {
            btn.dataset.armed = `false`;
            btn.textContent = `還原預設資料`;
          }
        }, 3200);
        return;
      }
      btn.dataset.armed = `false`;
      btn.textContent = `還原預設資料`;
      appState.cases = JSON.parse(JSON.stringify(DEFAULT_CASES));
      thumbSelections = {};
      renderCases();
      renderAdminDashboard();
      persistState();
      showAdminFeedback(`已還原為預設 3 筆工程實績資料。`, false);
    }


    /* =========================================================
       案例編輯器
       ========================================================= */
    function openNewCaseEditor() {
      editorContext.editingIndex = null;
      editorContext.pairs = [
        { id: uid(`pair_`), title: `施工前後全景對比`, scene: `factory_facade`, before: [], after: [] }
      ];
      const heading = document.getElementById(`editor-heading`);
      const titleInput = document.getElementById(`editor-case-title`);
      const descInput = document.getElementById(`editor-case-desc`);
      const section = document.getElementById(`case-editor-section`);
      const errBox = document.getElementById(`editor-error-msg`);

      if (heading) heading.textContent = `新增工程案例`;
      if (titleInput) titleInput.value = ``;
      if (descInput) descInput.value = ``;
      if (errBox) errBox.classList.remove(`is-visible`);
      if (section) section.style.display = `flex`;
      renderEditorPairs();
      if (section) section.scrollIntoView({ behavior: `smooth`, block: `start` });
    }

    function openEditCaseEditor(idx) {
      const target = appState.cases[idx];
      if (!target) return;
      editorContext.editingIndex = idx;
      editorContext.pairs = deepClone(target.pairs || []);
      if (editorContext.pairs.length === 0) {
        editorContext.pairs.push({ id: uid(`pair_`), title: `施工前後對比`, scene: `factory_facade`, before: [], after: [] });
      }

      const heading = document.getElementById(`editor-heading`);
      const titleInput = document.getElementById(`editor-case-title`);
      const descInput = document.getElementById(`editor-case-desc`);
      const section = document.getElementById(`case-editor-section`);
      const errBox = document.getElementById(`editor-error-msg`);

      if (heading) heading.textContent = `編輯 CASE ${String(idx + 1).padStart(2, `0`)}`;
      if (titleInput) titleInput.value = target.title;
      if (descInput) descInput.value = target.description;
      if (errBox) errBox.classList.remove(`is-visible`);
      if (section) section.style.display = `flex`;
      renderEditorPairs();
      if (section) section.scrollIntoView({ behavior: `smooth`, block: `start` });
    }

    function cancelCaseEditor() {
      editorContext.editingIndex = null;
      editorContext.pairs = [];
      const section = document.getElementById(`case-editor-section`);
      if (section) section.style.display = `none`;
    }

    function addEditorPair() {
      editorContext.pairs.push({
        id: uid(`pair_`),
        title: `施工前後對比 ${editorContext.pairs.length + 1}`,
        scene: `factory_facade`,
        before: [],
        after: []
      });
      renderEditorPairs();
    }

    function removeEditorPair(pIdx) {
      if (editorContext.pairs.length <= 1) {
        showAdminFeedback(`至少需要保留一組對比圖。`, true);
        return;
      }
      editorContext.pairs.splice(pIdx, 1);
      renderEditorPairs();
    }

    function updateEditorPairField(pIdx, field, value) {
      if (!editorContext.pairs[pIdx]) return;
      editorContext.pairs[pIdx][field] = value;
      if (field === `scene`) {
        renderEditorPairs();
      }
    }

    /* 照片上傳：支援多選與拖曳 */
    function handlePairImageUpload(pIdx, side, inputEl) {
      const pair = editorContext.pairs[pIdx];
      if (!pair || !inputEl || !inputEl.files || !inputEl.files.length) return;
      addPhotosToPair(pair, side, Array.prototype.slice.call(inputEl.files));
      inputEl.value = ``;
    }

    async function addPhotosToPair(pair, side, files) {
      const images = files.filter(function (f) { return f && f.type && f.type.indexOf(`image/`) === 0; });
      if (images.length === 0) {
        showAdminFeedback(`請選擇圖片檔案（JPG / PNG / WEBP）。`, true);
        return;
      }
      if (!Array.isArray(pair[side])) pair[side] = [];
      showAdminFeedback(`正在處理 ${images.length} 張照片…`, false);
      let failed = 0;
      for (let i = 0; i < images.length; i++) {
        try {
          const dataUrl = await compressImage(images[i]);
          pair[side].push(dataUrl);
        } catch (err) {
          failed += 1;
        }
      }
      renderEditorPairs();
      showAdminFeedback(
        failed
          ? `已加入 ${images.length - failed} 張照片，${failed} 張讀取失敗。`
          : `已加入 ${images.length} 張照片，記得按「儲存工程案例」。`,
        false
      );
    }

    function handlePairImageDrop(event, pIdx, side) {
      event.preventDefault();
      const zone = event.currentTarget;
      if (zone) zone.classList.remove(`is-drag`);
      const pair = editorContext.pairs[pIdx];
      if (!pair) return;
      const files = event.dataTransfer && event.dataTransfer.files ? Array.prototype.slice.call(event.dataTransfer.files) : [];
      addPhotosToPair(pair, side, files);
    }

    function handlePairImageDragOver(event, zone) {
      event.preventDefault();
      if (zone) zone.classList.add(`is-drag`);
    }

    function handlePairImageDragLeave(zone) {
      if (zone) zone.classList.remove(`is-drag`);
    }

    function removePairPhoto(pIdx, side, photoIdx) {
      const pair = editorContext.pairs[pIdx];
      if (!pair || !pair[side]) return;
      pair[side].splice(photoIdx, 1);
      renderEditorPairs();
      showAdminFeedback(`已移除 1 張照片。`, false);
    }

    function movePairPhoto(pIdx, side, photoIdx, delta) {
      const pair = editorContext.pairs[pIdx];
      if (!pair || !pair[side]) return;
      const list = pair[side];
      const target = photoIdx + delta;
      if (target < 0 || target >= list.length) return;
      const tmp = list[photoIdx];
      list[photoIdx] = list[target];
      list[target] = tmp;
      renderEditorPairs();
    }

    function renderPhotoCells(pIdx, side, list) {
      if (!list || list.length === 0) {
        return `<p style="margin: 0; font-size: 0.8125rem; color: var(--on-surface-muted);">尚未上傳照片，前台將顯示示意圖。</p>`;
      }
      return `<div class="photo-grid">
        ${list.map(function (src, i) {
          return `<div class="photo-cell">
            <span class="pc-index">${i + 1}</span>
            <img src="${escapeHtml(src)}" alt="第 ${i + 1} 張" data-zoom-src="${escapeHtml(src)}" data-zoom-title="${side === 'before' ? '施工前照片' : '施工後照片'}" data-zoom-label="第 ${i + 1} 張">
            <button type="button" class="pc-del" title="刪除此照片" aria-label="刪除第 ${i + 1} 張照片" onclick="removePairPhoto(${pIdx}, '${side}', ${i})">✕</button>
            <div class="pc-move">
              <button type="button" title="往前移" aria-label="往前移" onclick="movePairPhoto(${pIdx}, '${side}', ${i}, -1)" ${i === 0 ? `disabled` : ``}>←</button>
              <button type="button" title="往後移" aria-label="往後移" onclick="movePairPhoto(${pIdx}, '${side}', ${i}, 1)" ${i === list.length - 1 ? `disabled` : ``}>→</button>
            </div>
          </div>`;
        }).join(``)}
      </div>`;
    }

    function renderEditorPairs() {
      const list = document.getElementById(`editor-pairs-list`);
      if (!list) return;

      list.innerHTML = editorContext.pairs.map(function (pair, pIdx) {
        const optionsHtml = SCENE_TEMPLATES.map(function (tpl) {
          const selected = pair.scene === tpl.id ? ` selected` : ``;
          return `<option value="${tpl.id}"${selected}>${escapeHtml(tpl.label)}</option>`;
        }).join(``);

        const beforeList = pair.before || [];
        const afterList = pair.after || [];

        return `
          <div class="pair-editor-card">
            <div class="admin-section-head">
              <strong>對比組 #${pIdx + 1}</strong>
              ${editorContext.pairs.length > 1
                ? `<button type="button" class="btn-danger" onclick="removeEditorPair(${pIdx})"><span>移除此組</span></button>`
                : ``}
            </div>
            <div class="pair-editor-grid">
              <div class="field-group">
                <label class="field-label" for="pair-title-${pIdx}">對比項目名稱</label>
                <input id="pair-title-${pIdx}" class="field-input" type="text" value="${escapeHtml(pair.title)}" oninput="updateEditorPairField(${pIdx}, 'title', this.value)" required>
              </div>
              <div class="field-group">
                <label class="field-label" for="pair-scene-${pIdx}">未上傳照片時的示意圖</label>
                <select id="pair-scene-${pIdx}" class="field-select" onchange="updateEditorPairField(${pIdx}, 'scene', this.value)">
                  ${optionsHtml}
                </select>
              </div>
            </div>
            <div class="pair-editor-grid">
              <div class="field-group">
                <div class="side-label-row">
                  <span class="field-label">施工前照片</span>
                  <span class="side-count">${beforeList.length} 張</span>
                </div>
                <div class="upload-drop" ondragover="handlePairImageDragOver(event, this)" ondragleave="handlePairImageDragLeave(this)" ondrop="handlePairImageDrop(event, ${pIdx}, 'before')">
                  <p>可一次選多張，或把圖片拖進來</p>
                  <label class="btn-secondary" style="display:inline-flex;cursor:pointer;margin:0;">
                    <i data-lucide="image-plus" aria-hidden="true"></i>
                    <span>選擇施工前照片</span>
                    <input type="file" accept="image/*" multiple style="display:none;" onchange="handlePairImageUpload(${pIdx}, 'before', this)">
                  </label>
                </div>
                ${renderPhotoCells(pIdx, `before`, beforeList)}
              </div>
              <div class="field-group">
                <div class="side-label-row">
                  <span class="field-label">施工後照片</span>
                  <span class="side-count">${afterList.length} 張</span>
                </div>
                <div class="upload-drop" ondragover="handlePairImageDragOver(event, this)" ondragleave="handlePairImageDragLeave(this)" ondrop="handlePairImageDrop(event, ${pIdx}, 'after')">
                  <p>可一次選多張，或把圖片拖進來</p>
                  <label class="btn-secondary" style="display:inline-flex;cursor:pointer;margin:0;">
                    <i data-lucide="image-plus" aria-hidden="true"></i>
                    <span>選擇施工後照片</span>
                    <input type="file" accept="image/*" multiple style="display:none;" onchange="handlePairImageUpload(${pIdx}, 'after', this)">
                  </label>
                </div>
                ${renderPhotoCells(pIdx, `after`, afterList)}
              </div>
            </div>
          </div>
        `;
      }).join(``);

      bindZoomImages(list);
      refreshIcons();
    }

    function saveCaseEditor(event) {
      event.preventDefault();
      const titleInput = document.getElementById(`editor-case-title`);
      const descInput = document.getElementById(`editor-case-desc`);
      const errBox = document.getElementById(`editor-error-msg`);

      const title = titleInput ? titleInput.value.trim() : ``;
      const description = descInput ? descInput.value.trim() : ``;

      if (!title || !description) {
        if (errBox) {
          errBox.textContent = `請完整填寫工程案名與工程說明。`;
          errBox.classList.add(`is-visible`);
        }
        return;
      }

      const cleanedPairs = editorContext.pairs.map(function (p, i) {
        return {
          id: p.id || uid(`pair_`),
          title: (p.title || ``).trim() || `對比組 ${i + 1}`,
          scene: p.scene || `factory_facade`,
          before: Array.isArray(p.before) ? p.before.slice() : [],
          after: Array.isArray(p.after) ? p.after.slice() : []
        };
      });

      if (editorContext.editingIndex !== null && appState.cases[editorContext.editingIndex]) {
        appState.cases[editorContext.editingIndex].title = title;
        appState.cases[editorContext.editingIndex].description = description;
        appState.cases[editorContext.editingIndex].pairs = cleanedPairs;
        showAdminFeedback(`已更新工程案例資料。`, false);
      } else {
        appState.cases.push({
          id: uid(`case_`),
          title: title,
          description: description,
          pairs: cleanedPairs
        });
        showAdminFeedback(`已新增工程案例。`, false);
      }

      cancelCaseEditor();
      thumbSelections = {};
      renderCases();
      renderAdminDashboard();
      if (!persistState()) {
        showAdminFeedback(`照片太多，瀏覽器儲存空間不足，請減少張數。`, true);
      }
    }

    /* =========================================================
       帳號密碼修改
       ========================================================= */
    function handleChangeCredentials(event) {
      event.preventDefault();
      const curEl = document.getElementById(`cred-current-pass`);
      const userEl = document.getElementById(`cred-new-user`);
      const passEl = document.getElementById(`cred-new-pass`);
      const pass2El = document.getElementById(`cred-new-pass2`);
      const errEl = document.getElementById(`cred-error-msg`);

      const cur = curEl ? curEl.value : ``;
      const newUser = userEl ? userEl.value.trim() : ``;
      const newPass = passEl ? passEl.value : ``;
      const newPass2 = pass2El ? pass2El.value : ``;

      function fail(text) {
        if (errEl) {
          errEl.textContent = text;
          errEl.classList.add(`is-visible`);
        }
      }
      if (errEl) errEl.classList.remove(`is-visible`);

      if (cur !== appState.auth.pass) return fail(`目前密碼不正確。`);
      if (!newUser) return fail(`帳號不可空白。`);
      if (newPass && newPass.length < 6) return fail(`新密碼至少 6 碼。`);
      if (newPass !== newPass2) return fail(`兩次輸入的新密碼不一致。`);

      appState.auth.user = newUser;
      if (newPass) appState.auth.pass = newPass;
      persistState();
      syncLoginHintVisibility();

      if (curEl) curEl.value = ``;
      if (passEl) passEl.value = ``;
      if (pass2El) pass2El.value = ``;
      const toggle = document.getElementById(`toggle-hint-btn`);
      if (toggle) toggle.setAttribute(`aria-checked`, appState.showDefaultCredentials ? `true` : `false`);
      showAdminFeedback(`帳號密碼已更新，下次登入請使用新的帳密。`, false);
    }

    /* =========================================================
       備份匯出 / 匯入
       ========================================================= */
    function exportBackup() {
      try {
        const blob = new Blob([JSON.stringify(appState, null, 2)], { type: `application/json` });
        const a = document.createElement(`a`);
        const d = new Date();
        const stamp = `${d.getFullYear()}${String(d.getMonth() + 1).padStart(2, `0`)}${String(d.getDate()).padStart(2, `0`)}`;
        a.href = URL.createObjectURL(blob);
        a.download = `yantie-backup-${stamp}.json`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
        showAdminFeedback(`備份已匯出，請妥善保存該 JSON 檔。`, false);
      } catch (err) {
        showAdminFeedback(`匯出失敗，請稍後再試。`, true);
      }
    }

    function importBackup(event) {
      const input = event.target;
      const file = input.files && input.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function () {
        try {
          const parsed = JSON.parse(reader.result);
          if (!parsed || !Array.isArray(parsed.cases)) throw new Error(`格式不符`);
          appState = normalizeState(parsed);
          thumbSelections = {};
          persistState();
          renderCases();
          renderAdminDashboard();
          syncLoginHintVisibility();
          const hintToggle = document.getElementById(`toggle-hint-btn`);
          if (hintToggle) hintToggle.setAttribute(`aria-checked`, appState.showDefaultCredentials ? `true` : `false`);
          showAdminFeedback(`備份已匯入，共 ${appState.cases.length} 筆工程案例。`, false);
        } catch (err) {
          showAdminFeedback(`備份檔格式不正確，請確認是本網站匯出的 JSON。`, true);
        }
      };
      reader.readAsText(file);
      input.value = ``;
    }

    /* =========================================================
       初始化
       ========================================================= */
    document.addEventListener(`keydown`, function (event) {
      if (event.key === `Escape`) {
        closeModal(`lightbox-modal`);
        closeModal(`login-modal`);
        closeModal(`admin-modal`);
        closeModal(`image-viewer`);
      }
    });

    function initApp() {
      const hadSaved = loadState();
      renderCases();
      syncLoginHintVisibility();
      updateFloatingAdminButton();
      if (!hadSaved) persistState();
    }

    document.addEventListener(`DOMContentLoaded`, initApp);

  </script>
</body>
</html>
