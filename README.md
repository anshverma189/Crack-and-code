```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Crackers and Code — Math Vault Adventure</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=JetBrains+Mono:wght@600;700;800&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #0b1021;
      --bg-panel: rgba(19, 27, 54, 0.85);
      --gold-light: #fde047;
      --gold-mid: #f59e0b;
      --gold-dark: #b45309;
    }

    * {
      box-sizing: border-box;
      user-select: none;
    }

    body {
      margin: 0;
      padding: 0;
      background-color: var(--bg-deep);
      color: #f8fafc;
      font-family: 'Plus Jakarta Sans', sans-serif;
      overflow-x: hidden;
      min-height: 100vh;
    }

    .font-display {
      font-family: 'Fredoka', cursive, sans-serif;
    }

    .font-mono-code {
      font-family: 'JetBrains Mono', monospace;
    }

    /* Fullscreen Background Math & Fireworks Canvases */
    #math-bg-canvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    #fireworks-canvas {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 40;
      pointer-events: none;
    }

    /* Glassmorphism Panels */
    .glass-card {
      background: linear-gradient(145deg, rgba(24, 34, 68, 0.88), rgba(13, 19, 40, 0.92));
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.15);
    }

    /* Concept Selection Cards */
    .concept-card {
      transition: all 0.22s cubic-bezier(0.34, 1.56, 0.64, 1);
      border: 2px solid rgba(255, 255, 255, 0.1);
      background: rgba(30, 41, 82, 0.65);
    }

    .concept-card:hover {
      transform: translateY(-4px) scale(1.02);
      border-color: rgba(250, 204, 21, 0.6);
      background: rgba(41, 56, 108, 0.85);
    }

    .concept-card.selected {
      border-color: #facc15;
      background: linear-gradient(145deg, rgba(234, 179, 8, 0.25), rgba(30, 41, 82, 0.95));
      box-shadow: 0 0 25px rgba(250, 204, 21, 0.35), inset 0 0 12px rgba(250, 204, 21, 0.2);
      transform: translateY(-3px) scale(1.03);
    }

    /* 3D Glossy Game Buttons */
    .btn-gold {
      background: linear-gradient(180deg, #fde047 0%, #f59e0b 100%);
      color: #1e1b4b;
      border-bottom: 4px solid #b45309;
      box-shadow: 0 8px 20px rgba(245, 158, 11, 0.4);
      transition: all 0.15s ease;
    }

    .btn-gold:hover:not(:disabled) {
      transform: translateY(-2px);
      filter: brightness(1.06);
      box-shadow: 0 12px 26px rgba(245, 158, 11, 0.55);
    }

    .btn-gold:active:not(:disabled) {
      transform: translateY(2px);
      border-bottom-width: 1px;
    }

    .btn-gold:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      filter: grayscale(0.4);
    }

    .btn-emerald {
      background: linear-gradient(180deg, #34d399 0%, #059669 100%);
      color: #ffffff;
      border-bottom: 4px solid #065f46;
      box-shadow: 0 8px 20px rgba(16, 185, 129, 0.35);
      transition: all 0.15s ease;
    }

    .btn-emerald:hover {
      transform: translateY(-2px);
      filter: brightness(1.07);
    }

    .btn-emerald:active {
      transform: translateY(2px);
      border-bottom-width: 1px;
    }

    /* Digit Combination Slot Animation */
    .digit-slot {
      perspective: 600px;
      transition: all 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .digit-slot.active-stage {
      border-color: #38bdf8;
      box-shadow: 0 0 20px rgba(56, 189, 248, 0.5);
      transform: scale(1.06);
    }

    .digit-slot.unlocked {
      border-color: #facc15;
      background: linear-gradient(180deg, #fef08a 0%, #eab308 100%);
      color: #1e1b4b;
      box-shadow: 0 0 25px rgba(250, 204, 21, 0.7);
      animation: popUnlock 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    @keyframes popUnlock {
      0% { transform: scale(0.7) rotateY(90deg); }
      60% { transform: scale(1.18) rotateY(-10deg); }
      100% { transform: scale(1) rotateY(0deg); }
    }

    /* Wrong Answer Shake */
    @keyframes shakeError {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px); }
      40% { transform: translateX(10px); }
      60% { transform: translateX(-7px); }
      80% { transform: translateX(7px); }
    }

    .animate-shake {
      animation: shakeError 0.4s ease-in-out;
    }

    /* Treasure Chest SVG Animations */
    #chest-lid {
      transform-origin: 150px 108px;
      transition: transform 0.9s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .chest-open #chest-lid {
      transform: translateY(-28px) rotate(-22deg) scaleY(0.85);
    }

    #chest-glow-rays {
      opacity: 0;
      transform-origin: 150px 115px;
      transform: scale(0.5);
      transition: all 0.8s ease-out 0.2s;
    }

    .chest-open #chest-glow-rays {
      opacity: 1;
      transform: scale(1.15);
      animation: pulseRays 2.5s infinite alternate ease-in-out;
    }

    #chest-treasures {
      opacity: 0;
      transform: translateY(15px);
      transition: all 0.7s cubic-bezier(0.34, 1.56, 0.64, 1) 0.25s;
    }

    .chest-open #chest-treasures {
      opacity: 1;
      transform: translateY(0px);
    }

    @keyframes pulseRays {
      0% { opacity: 0.75; transform: scale(1.08) rotate(-2deg); }
      100% { opacity: 1; transform: scale(1.22) rotate(2deg); }
    }

    @keyframes floatChest {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }

    .chest-idle {
      animation: floatChest 3.2s ease-in-out infinite;
    }

    /* Custom Number Input Styling */
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type="number"] {
      -moz-appearance: textfield;
      user-select: text;
    }
  </style>
</head>
<body class="flex flex-col min-h-screen relative">

  <!-- Animated Mathematical Blueprint & Symbol Canvas Background -->
  <canvas id="math-bg-canvas"></canvas>

  <!-- Fireworks & Crackers Celebration Canvas -->
  <canvas id="fireworks-canvas"></canvas>

  <!-- Top Navigation / Sound Controls -->
  <header class="relative z-20 w-full max-w-6xl mx-auto px-4 pt-4 pb-2 flex items-center justify-between">
    <div class="flex items-center gap-2.5">
      <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center shadow-lg border border-amber-200/40">
        <span class="font-display text-xl text-slate-950 font-bold">🔐</span>
      </div>
      <div>
        <span class="font-display text-lg sm:text-xl tracking-wide text-amber-300 font-bold block leading-none">CRACKERS & CODE</span>
        <span class="text-[11px] uppercase tracking-widest text-sky-300/80 font-semibold">Math Vault Challenge</span>
      </div>
    </div>

    <div class="flex items-center gap-2">
      <button id="btn-home-nav" onclick="returnToMenu()" class="hidden px-3.5 py-2 rounded-xl bg-slate-800/80 hover:bg-slate-700/90 border border-slate-600/60 text-xs sm:text-sm font-semibold text-slate-200 transition flex items-center gap-1.5 shadow">
        <span>←</span> <span>Concepts</span>
      </button>
      <button id="btn-sound-toggle" onclick="toggleSound()" aria-label="Toggle Sound" class="p-2.5 rounded-xl bg-slate-800/80 hover:bg-slate-700/90 border border-slate-600/60 text-amber-300 transition shadow" title="Toggle Sound Effects">
        <svg id="icon-sound-on" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"/>
        </svg>
        <svg id="icon-sound-off" class="w-5 h-5 hidden text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6"/>
        </svg>
      </button>
    </div>
  </header>

  <!-- MAIN CONTENT CONTAINER -->
  <main class="relative z-10 flex-1 flex items-center justify-center w-full max-w-5xl mx-auto px-4 py-4 sm:py-6">

    <!-- =========================================================
         SCREEN 1: CONCEPT SELECTION / MAIN MENU
         ========================================================= -->
    <section id="screen-menu" class="w-full glass-card rounded-3xl p-6 sm:p-10 text-center transition-all duration-300">
      <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-amber-400/15 border border-amber-400/30 text-amber-300 text-xs sm:text-sm font-bold tracking-wide mb-4">
        <span>🎆</span> SCHOOL MATHEMATICS PROJECT EDITION <span>🔓</span>
      </div>

      <h1 class="font-display text-4xl sm:text-6xl font-bold tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-amber-200 via-yellow-400 to-orange-400 drop-shadow-sm mb-3">
        Crackers and Code
      </h1>

      <p class="text-slate-300 text-sm sm:text-base max-w-2xl mx-auto mb-7 leading-relaxed">
        Select a mathematical discipline below to approach the Vault Chest. Solve <strong class="text-amber-300">3 timed puzzles</strong> (<span class="text-sky-300 font-semibold">25s</span>, <span class="text-sky-300 font-semibold">35s</span>, and <span class="text-sky-300 font-semibold">45s</span>) to uncover all three secret digits and ignite the victory crackers!
      </p>

      <!-- Math Concept Grid -->
      <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 mb-8 text-left">
        <!-- Addition -->
        <button type="button" onclick="selectConcept('addition')" data-concept="addition" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-2xl font-display font-bold text-emerald-300 mb-3">
            +
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Addition</h3>
            <p class="text-xs text-slate-400 mt-0.5">Sum & mental totals</p>
          </div>
        </button>

        <!-- Subtraction -->
        <button type="button" onclick="selectConcept('subtraction')" data-concept="subtraction" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-sky-500/20 border border-sky-400/40 flex items-center justify-center text-2xl font-display font-bold text-sky-300 mb-3">
            −
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Subtraction</h3>
            <p class="text-xs text-slate-400 mt-0.5">Differences & gaps</p>
          </div>
        </button>

        <!-- Multiplication -->
        <button type="button" onclick="selectConcept('multiplication')" data-concept="multiplication" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-purple-500/20 border border-purple-400/40 flex items-center justify-center text-2xl font-display font-bold text-purple-300 mb-3">
            ×
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Multiplication</h3>
            <p class="text-xs text-slate-400 mt-0.5">Products & multiples</p>
          </div>
        </button>

        <!-- Division -->
        <button type="button" onclick="selectConcept('division')" data-concept="division" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-pink-500/20 border border-pink-400/40 flex items-center justify-center text-2xl font-display font-bold text-pink-300 mb-3">
            ÷
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Division</h3>
            <p class="text-xs text-slate-400 mt-0.5">Clean integer quotients</p>
          </div>
        </button>

        <!-- Square Roots -->
        <button type="button" onclick="selectConcept('squareroot')" data-concept="squareroot" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-2xl font-display font-bold text-amber-300 mb-3">
            √x
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Square Roots</h3>
            <p class="text-xs text-slate-400 mt-0.5">Perfect square roots</p>
          </div>
        </button>

        <!-- Cube Roots -->
        <button type="button" onclick="selectConcept('cuberoot')" data-concept="cuberoot" class="concept-card rounded-2xl p-4 flex flex-col justify-between cursor-pointer">
          <div class="w-11 h-11 rounded-xl bg-orange-500/20 border border-orange-400/40 flex items-center justify-center text-2xl font-display font-bold text-orange-300 mb-3">
            ∛x
          </div>
          <div>
            <h3 class="font-display text-lg text-white font-semibold">Cube Roots</h3>
            <p class="text-xs text-slate-400 mt-0.5">Perfect cube roots</p>
          </div>
        </button>

        <!-- All / Mixed Concepts -->
        <button type="button" onclick="selectConcept('mixed')" data-concept="mixed" class="concept-card col-span-2 sm:col-span-3 lg:col-span-2 rounded-2xl p-4 flex items-center gap-4 cursor-pointer">
          <div class="w-12 h-12 shrink-0 rounded-xl bg-gradient-to-br from-amber-400/30 to-rose-500/30 border border-amber-300/50 flex items-center justify-center text-2xl font-display font-bold text-amber-200">
            ∑∞
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h3 class="font-display text-lg text-amber-200 font-semibold">All Concepts (Mixed Vault)</h3>
              <span class="px-2 py-0.5 text-[10px] font-bold uppercase rounded bg-amber-400/20 text-amber-300 border border-amber-400/30">Master</span>
            </div>
            <p class="text-xs text-slate-300 mt-0.5">A surprise mix of +, −, ×, ÷, √, and ∛ across the 3 locks!</p>
          </div>
        </button>
      </div>

      <!-- Start Game CTA -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
        <button id="btn-start-game" onclick="startGame()" disabled class="btn-gold w-full sm:w-auto px-10 py-4 rounded-2xl font-display text-xl font-bold tracking-wide flex items-center justify-center gap-3 cursor-pointer">
          <span>UNLOCK THE CHEST</span>
          <span class="text-2xl">→</span>
        </button>
      </div>
      <p id="selected-hint" class="text-xs text-slate-400 mt-3">Choose any math category above to begin</p>
    </section>

    <!-- =========================================================
         SCREEN 2: VAULT CHEST & 3-STAGE CODE CRACKING GAMEPLAY
         ========================================================= -->
    <section id="screen-game" class="hidden w-full glass-card rounded-3xl p-5 sm:p-8 transition-all duration-300">

      <!-- Top Status Row: Mode Badge & Stage Indicator -->
      <div class="flex flex-wrap items-center justify-between gap-3 pb-4 mb-5 border-b border-slate-700/70">
        <div class="flex items-center gap-2.5">
          <span id="badge-concept" class="px-3.5 py-1.5 rounded-xl bg-sky-500/20 border border-sky-400/40 text-sky-300 font-bold text-xs sm:text-sm tracking-wide">
            Category: Addition
          </span>
          <span id="badge-stage" class="px-3.5 py-1.5 rounded-xl bg-amber-500/20 border border-amber-400/40 text-amber-300 font-bold text-xs sm:text-sm">
            Lock 1 of 3
          </span>
        </div>

        <!-- Countdown Timer Pill -->
        <div class="flex items-center gap-3 bg-slate-900/90 px-4 py-2 rounded-2xl border border-slate-700">
          <span class="text-xs uppercase tracking-wider text-slate-400 font-bold">Time Left</span>
          <span id="timer-text" class="font-mono-code text-2xl sm:text-3xl font-extrabold text-emerald-400">25s</span>
        </div>
      </div>

      <!-- Visual Timer Progress Bar -->
      <div class="w-full h-3 bg-slate-900 rounded-full overflow-hidden mb-6 border border-slate-700/80 p-0.5">
        <div id="timer-bar" class="h-full rounded-full bg-gradient-to-r from-emerald-400 to-teal-300 transition-all duration-200" style="width: 100%;"></div>
      </div>

      <!-- Main Split Arena: Chest + Combination Code on Left, Math Challenge on Right -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">

        <!-- Left Column: Interactive Treasure Chest & 3-Digit Code Display -->
        <div class="lg:col-span-5 flex flex-col items-center justify-center bg-slate-900/60 rounded-2xl p-5 border border-slate-700/60 relative overflow-hidden">
          <div class="text-xs uppercase tracking-widest text-amber-300/90 font-bold mb-2">Secret Vault Combination</div>

          <!-- 3-Digit Lock Slots -->
          <div class="flex items-center justify-center gap-3 sm:gap-4 mb-4 z-10">
            <div id="slot-0" class="digit-slot active-stage w-16 h-20 sm:w-20 sm:h-24 rounded-2xl bg-slate-800/95 border-2 border-slate-600 flex flex-col items-center justify-center shadow-inner">
              <span class="text-[10px] uppercase tracking-wider opacity-70 font-bold mb-0.5">Digit 1</span>
              <span id="digit-val-0" class="font-mono-code text-3xl sm:text-4xl font-extrabold">?</span>
            </div>
            <div id="slot-1" class="digit-slot w-16 h-20 sm:w-20 sm:h-24 rounded-2xl bg-slate-800/95 border-2 border-slate-600 flex flex-col items-center justify-center shadow-inner">
              <span class="text-[10px] uppercase tracking-wider opacity-70 font-bold mb-0.5">Digit 2</span>
              <span id="digit-val-1" class="font-mono-code text-3xl sm:text-4xl font-extrabold">?</span>
            </div>
            <div id="slot-2" class="digit-slot w-16 h-20 sm:w-20 sm:h-24 rounded-2xl bg-slate-800/95 border-2 border-slate-600 flex flex-col items-center justify-center shadow-inner">
              <span class="text-[10px] uppercase tracking-wider opacity-70 font-bold mb-0.5">Digit 3</span>
              <span id="digit-val-2" class="font-mono-code text-3xl sm:text-4xl font-extrabold">?</span>
            </div>
          </div>

          <!-- Detailed Custom Vector Treasure Chest -->
          <div id="chest-container" class="chest-idle w-56 sm:w-64 h-48 sm:h-52 flex items-center justify-center">
            <svg viewBox="0 0 300 240" class="w-full h-full drop-shadow-2xl overflow-visible">
              <defs>
                <linearGradient id="woodDark" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#92400e"/>
                  <stop offset="100%" stop-color="#451a03"/>
                </linearGradient>
                <linearGradient id="woodLight" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#b45309"/>
                  <stop offset="100%" stop-color="#78350f"/>
                </linearGradient>
                <linearGradient id="goldTrim" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#fef08a"/>
                  <stop offset="50%" stop-color="#f59e0b"/>
 
