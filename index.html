<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ASTRAL AEGIS</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+JP:wght@400;600;700;800&family=Orbitron:wght@600;700;800;900&display=swap');

    :root {
      color-scheme: dark;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', 'Noto Sans JP', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 22% 14%, #171647 0%, #080d22 52%, #03050d 100%);
      color: #f1f5f9;
      min-height: 100vh;
      margin: 0;
      overflow-x: hidden;
    }

    .font-hud {
      font-family: 'Orbitron', 'Inter', 'Noto Sans JP', sans-serif;
    }

    #space-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
    }

    .nebula-layer {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      background:
        radial-gradient(ellipse 54% 42% at 14% 20%, rgba(34, 211, 238, 0.14), transparent 72%),
        radial-gradient(ellipse 50% 44% at 86% 24%, rgba(168, 85, 247, 0.17), transparent 72%),
        radial-gradient(ellipse 58% 44% at 50% 88%, rgba(251, 191, 36, 0.1), transparent 75%);
      animation: nebulaDrift 13s ease-in-out infinite alternate;
    }

    @keyframes nebulaDrift {
      0% {
        opacity: 0.75;
        transform: scale(1) translate3d(0, 0, 0);
      }
      50% {
        opacity: 1;
        transform: scale(1.03) translate3d(8px, -6px, 0);
      }
      100% {
        opacity: 0.85;
        transform: scale(0.99) translate3d(-6px, 6px, 0);
      }
    }

    .cockpit-panel {
      background: linear-gradient(155deg, rgba(12, 23, 46, 0.9) 0%, rgba(6, 11, 25, 0.96) 100%);
      border: 1px solid rgba(56, 189, 248, 0.28);
      box-shadow:
        0 0 0 1px rgba(168, 85, 247, 0.14) inset,
        0 14px 36px rgba(2, 6, 23, 0.72),
        0 0 24px rgba(34, 211, 238, 0.08);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
    }

    .cockpit-panel-purple {
      border-color: rgba(192, 132, 252, 0.42);
      box-shadow:
        0 0 0 1px rgba(56, 189, 248, 0.14) inset,
        0 14px 36px rgba(2, 6, 23, 0.74),
        0 0 28px rgba(168, 85, 247, 0.16);
    }

    .gauge-fill {
      transition: width 0.3s cubic-bezier(0.22, 1, 0.36, 1), background 0.3s ease;
    }

    /* 神獣アニメーション */
    @keyframes guardianHover {
      0%, 100% {
        transform: translateY(0px) scale(1);
      }
      50% {
        transform: translateY(-7px) scale(1.02);
      }
    }

    .guardian-idle {
      animation: guardianHover 3.1s ease-in-out infinite;
    }

    @keyframes guardianVictory {
      0%, 100% {
        transform: translateY(0px) scale(1);
        filter: drop-shadow(0 0 12px rgba(251, 191, 36, 0.55));
      }
      40% {
        transform: translateY(-12px) scale(1.09);
        filter: drop-shadow(0 0 22px rgba(251, 191, 36, 0.9));
      }
      70% {
        transform: translateY(-4px) scale(1.04);
      }
    }

    .guardian-victory {
      animation: guardianVictory 0.85s ease-in-out 2;
    }

    @keyframes guardianRecoil {
      0%, 100% {
        transform: translateX(0) rotate(0deg);
        filter: brightness(1);
      }
      22% {
        transform: translateX(11px) rotate(4deg);
        filter: brightness(1.45) saturate(1.3);
      }
      50% {
        transform: translateX(-8px) rotate(-3deg);
        filter: brightness(1.2);
      }
      78% {
        transform: translateX(5px) rotate(2deg);
        filter: brightness(1.05);
      }
    }

    .guardian-hit {
      animation: guardianRecoil 0.45s ease-out;
    }

    @keyframes auraSpin {
      from {
        transform: rotate(0deg);
      }
      to {
        transform: rotate(360deg);
      }
    }

    .aura-spin {
      transform-origin: 60px 60px;
      animation: auraSpin 14s linear infinite;
    }

    @keyframes hitShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-7px); }
      40% { transform: translateX(7px); }
      60% { transform: translateX(-5px); }
      80% { transform: translateX(5px); }
    }

    .hit-shake {
      animation: hitShake 0.36s ease-in-out;
    }

    @keyframes energyBeam {
      0% {
        opacity: 0;
        transform: translateX(-24px) scaleX(0.5);
      }
      35% {
        opacity: 1;
        transform: translateX(0px) scaleX(1.12);
      }
      100% {
        opacity: 0;
        transform: translateX(44px) scaleX(0.82);
      }
    }

    .beam-player-hit {
      animation: energyBeam 0.55s ease-out forwards;
    }

    @keyframes enemyBeam {
      0% {
        opacity: 0;
        transform: translateX(24px) scaleX(0.5);
      }
      35% {
        opacity: 1;
        transform: translateX(0px) scaleX(1.12);
      }
      100% {
        opacity: 0;
        transform: translateX(-44px) scaleX(0.82);
      }
    }

    .beam-enemy-hit {
      animation: enemyBeam 0.55s ease-out forwards;
    }

    @keyframes podLaunch {
      0% {
        opacity: 0;
        transform: translateY(26px) scale(0.75) rotate(-12deg);
      }
      55% {
        opacity: 1;
        transform: translateY(-8px) scale(1.06) rotate(4deg);
      }
      100% {
        opacity: 1;
        transform: translateY(0px) scale(1) rotate(0deg);
      }
    }

    .gacha-pod-enter {
      animation: podLaunch 0.45s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    @keyframes shipFloat {
      0%, 100% {
        transform: translateY(0px);
      }
      50% {
        transform: translateY(-5px);
      }
    }

    .ship-float {
      animation: shipFloat 3.4s ease-in-out infinite;
    }

    @keyframes ssrGlow {
      0%, 100% {
        box-shadow: 0 0 14px rgba(251, 191, 36, 0.38), 0 0 28px rgba(244, 114, 182, 0.22);
      }
      50% {
        box-shadow: 0 0 22px rgba(251, 191, 36, 0.75), 0 0 38px rgba(192, 132, 252, 0.45);
      }
    }

    .ssr-card-glow {
      animation: ssrGlow 2.2s ease-in-out infinite;
    }

    @keyframes pageFadeIn {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .page-enter {
      animation: pageFadeIn 0.22s ease-out;
    }

    .custom-scroll::-webkit-scrollbar {
      width: 6px;
    }

    .custom-scroll::-webkit-scrollbar-track {
      background: rgba(15, 23, 42, 0.55);
      border-radius: 999px;
    }

    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(56, 189, 248, 0.38);
      border-radius: 999px;
    }

    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(192, 132, 252, 0.58);
    }
  </style>
</head>
<body class="p-2.5 sm:p-4 antialiased selection:bg-cyan-400/30 selection:text-cyan-100">
  <canvas id="space-canvas" aria-hidden="true"></canvas>
  <div class="nebula-layer" aria-hidden="true"></div>

  <div class="relative z-10 max-w-6xl mx-auto flex flex-col gap-3">
    <!-- トップコックピットヘッダー -->
    <header class="cockpit-panel rounded-2xl p-3 sm:p-4 flex flex-col gap-3">
      <div class="flex flex-wrap items-center justify-between gap-2.5">
        <div class="flex items-center gap-3 min-w-0">
          <!-- ASTRAL AEGIS 宇宙×魔法陣 SVGエンブレムロゴ -->
          <div class="relative w-12 h-12 rounded-xl bg-gradient-to-br from-[#070b1e] via-[#13113c] to-[#040714] flex items-center justify-center shadow-[0_0_18px_rgba(129,140,248,0.35)] border border-purple-400/50 shrink-0 overflow-hidden">
            <div class="absolute inset-0 bg-[radial-gradient(circle_at_50%_50%,rgba(168,85,247,0.32),rgba(34,211,238,0.12)_55%,transparent_75%)]"></div>
            <svg viewBox="0 0 64 64" class="w-11 h-11 relative z-10 select-none" role="img" aria-label="ASTRAL AEGIS 宇宙魔法陣ロゴ">
              <defs>
                <linearGradient id="cosmicCircleGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" stop-color="#38bdf8" />
                  <stop offset="50%" stop-color="#c084fc" />
                  <stop offset="100%" stop-color="#fbbf24" />
                </linearGradient>
                <radialGradient id="cosmicCoreGrad" cx="50%" cy="50%" r="50%">
                  <stop offset="0%" stop-color="#ffffff" />
                  <stop offset="45%" stop-color="#fde047" />
                  <stop offset="100%" stop-color="#a855f7" stop-opacity="0" />
                </radialGradient>
              </defs>

              <!-- 背景の小さな星々 -->
              <circle cx="11" cy="14" r="1.1" fill="#bae6fd" opacity="0.9" />
              <circle cx="53" cy="13" r="1.2" fill="#f5d0fe" opacity="0.9" />
              <circle cx="13" cy="51" r="1.0" fill="#fde68a" opacity="0.85" />
              <circle cx="51" cy="50" r="1.1" fill="#67e8f9" opacity="0.9" />

              <!-- 回転する外周ルーン魔法陣リング -->
              <g style="transform-origin: 32px 32px; animation: auraSpin 20s linear infinite;">
                <circle cx="32" cy="32" r="27" fill="none" stroke="url(#cosmicCircleGrad)" stroke-width="1.2" stroke-dasharray="4 2.5" />
                <circle cx="32" cy="32" r="23.5" fill="none" stroke="#818cf8" stroke-width="0.7" stroke-dasharray="1.5 3" />
                <!-- 四方位の星霊ルーン点 -->
                <circle cx="32" cy="5" r="1.6" fill="#38bdf8" />
                <circle cx="59" cy="32" r="1.6" fill="#e879f9" />
                <circle cx="32" cy="59" r="1.6" fill="#fbbf24" />
                <circle cx="5" cy="32" r="1.6" fill="#38bdf8" />
              </g>

              <!-- 宇宙の惑星軌道リング（斜め楕円） -->
              <ellipse cx="32" cy="32" rx="28" ry="9.5" transform="rotate(-24 32 32)" fill="none" stroke="#67e8f9" stroke-width="1.1" opacity="0.78" />
              <circle cx="54" cy="22" r="2" fill="#38bdf8" />

              <!-- 魔法陣の六芒星（二重三角形） -->
              <polygon points="32,11 49,41 15,41" fill="none" stroke="#c084fc" stroke-width="1.35" opacity="0.9" />
              <polygon points="32,53 49,23 15,23" fill="none" stroke="#fbbf24" stroke-width="1.25" opacity="0.85" />

              <!-- 中央の星霊コア＆十字閃光 -->
              <circle cx="32" cy="32" r="8" fill="url(#cosmicCoreGrad)" />
              <polygon points="32,22 34.2,29.8 42,32 34.2,34.2 32,42 29.8,34.2 22,32 29.8,29.8" fill="#ffffff" />
            </svg>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2 flex-wrap">
              <h1 class="font-hud text-base sm:text-lg lg:text-xl font-black tracking-wider bg-gradient-to-r from-cyan-200 via-purple-200 to-amber-200 bg-clip-text text-transparent drop-shadow-[0_0_12px_rgba(192,132,252,0.5)] truncate">
                ASTRAL AEGIS
              </h1>
              <span id="header-view-badge" class="font-hud px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-cyan-500/15 text-cyan-200 border border-cyan-400/40">
                HOME
              </span>
              <span id="header-pilot-badge" class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-indigo-500/20 text-indigo-200 border border-indigo-300/40">
                🧑‍🚀 ゲストパイロット
              </span>
              <span id="header-title-badge" class="px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-amber-400/20 text-amber-200 border border-amber-300/45">
                🏅 星界の新米航行士
              </span>
              <span id="header-spark-badge" class="font-hud px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-fuchsia-500/20 text-fuchsia-200 border border-fuchsia-300/45">
                ⚡ SPARK 0%
              </span>
            </div>
          </div>
        </div>

        <div class="flex items-center gap-1.5 sm:gap-2 flex-wrap">
          <button
            id="sound-toggle-btn"
            type="button"
            onclick="toggleMute()"
            aria-label="効果音のオン・オフ切り替え"
            class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-slate-900/85 hover:bg-slate-800 text-cyan-200 border border-cyan-400/35 transition cursor-pointer"
          >
            🔊 音ON
          </button>
          <button
            type="button"
            onclick="navigateTo('home')"
            class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-200 border border-cyan-400/40 transition cursor-pointer"
          >
            🏠 ホーム
          </button>
          <button
            type="button"
            onclick="navigateTo('explore')"
            class="px-2.5 py-1.5 rounded-xl text-xs font-bold bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-100 border border-indigo-400/40 transition cursor-pointer"
          >
            🧩 謎解き
          </button>
          <button
            type="button"
            onclick="openLoginModal()"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-200 border border-emerald-300/45 transition cursor-pointer"
          >
            🪪 ログイン／切替
          </button>
          <button
            type="button"
            onclick="openGroupModal()"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-sky-500/20 hover:bg-sky-500/30 text-sky-200 border border-sky-300/45 transition cursor-pointer"
          >
            👥 グループ
          </button>
          <button
            type="button"
            onclick="navigateTo('gacha')"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-purple-500/25 hover:bg-purple-500/35 text-purple-100 border border-purple-300/45 transition cursor-pointer"
          >
            🎰 機体ガチャ
          </button>
          <button
            type="button"
            onclick="navigateTo('dex')"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-amber-400/15 hover:bg-amber-400/25 text-amber-200 border border-amber-300/45 transition flex items-center gap-1.5 cursor-pointer"
          >
            <span>🌌 星図鑑</span>
            <span id="header-dex-badge" class="font-hud px-1.5 py-0.5 rounded bg-amber-300/20 text-amber-100 text-[11px]">
              0/6
            </span>
          </button>
          <button
            type="button"
            onclick="openGuideModal()"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900/85 hover:bg-slate-800 text-slate-100 border border-slate-600/60 transition cursor-pointer"
          >
            ガイド
          </button>
          <button
            type="button"
            onclick="resetCurrentPilotData()"
            class="px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900/85 hover:bg-rose-950/75 text-slate-300 hover:text-rose-200 border border-slate-600/60 transition cursor-pointer"
          >
            初期化
          </button>
        </div>
      </div>

      <!-- 星のかけら（✦）通貨＆パイロット戦績表示 -->
      <div class="grid grid-cols-1 md:grid-cols-12 gap-2.5">
        <div class="md:col-span-7 bg-slate-950/80 border border-cyan-400/25 rounded-xl px-3.5 py-2.5 flex flex-col justify-center gap-1.5">
          <div class="flex items-center justify-between gap-2 flex-wrap">
            <span class="text-xs sm:text-sm font-extrabold text-cyan-100">🧭 航行ステータス＆ひらめきゲージ</span>
            <span id="spark-state-badge" class="font-hud text-[10px] font-bold px-2 py-0.5 rounded-full bg-fuchsia-400/20 text-fuchsia-200 border border-fuchsia-300/35">
              SPARK 0/100
            </span>
          </div>
          <div id="pilot-stats-mini" class="text-xs text-slate-300">
            ステージ 0/60クリア ／ 正解 0回 ／ 連続 0
          </div>
          <div class="w-full h-2 rounded-full bg-slate-900 overflow-hidden border border-slate-700/70">
            <div id="spark-gauge-fill" class="gauge-fill h-full bg-gradient-to-r from-cyan-400 via-fuchsia-400 to-amber-300" style="width:0%"></div>
          </div>
        </div>

        <div class="md:col-span-5 bg-slate-950/85 border border-amber-300/35 rounded-xl px-3.5 py-2.5 flex items-center justify-between gap-2">
          <div>
            <div class="text-xs font-extrabold text-amber-200">✦ 星のかけら（ガチャ通貨）</div>
            <div class="text-[11px] text-slate-400">正解・ステージ攻略で獲得／機体ガチャに使用</div>
          </div>
          <div class="text-right">
            <div id="shard-count-value" class="font-hud text-xl sm:text-2xl font-extrabold text-amber-300">40 ✦</div>
            <button
              type="button"
              onclick="navigateTo('gacha')"
              class="text-[11px] font-extrabold text-purple-300 hover:text-purple-200 underline cursor-pointer"
            >
              ガチャを引く →
            </button>
          </div>
        </div>
      </div>
    </header>

    <!-- 通信ステータス帯 -->
    <div id="status-banner" class="cockpit-panel rounded-xl px-3.5 py-2 border-l-4 border-l-cyan-400 flex items-center justify-between gap-3 text-xs sm:text-sm">
      <div id="status-message" class="font-semibold text-slate-100 leading-snug">
        星系マップ起動！神獣の星を選んでStage 1から順番に「謎解き」10段階を攻略しよう。
      </div>
      <span id="status-tag" class="font-hud px-2.5 py-0.5 rounded-full text-[10px] sm:text-[11px] font-bold bg-cyan-400/15 text-cyan-200 border border-cyan-300/35 shrink-0">
        STAR MAP
      </span>
    </div>

    <!-- 専用ページ切り替えコンテナ -->
    <main id="page-container" class="page-enter flex flex-col gap-3"></main>

    <!-- コックピット航行ログ -->
    <section class="cockpit-panel rounded-2xl p-3.5 flex flex-col gap-2">
      <div class="flex items-center justify-between">
        <span class="text-xs font-extrabold text-slate-200">📡 コックピット航行ログ</span>
        <span class="font-hud text-[10px] text-cyan-300/80">TELEMETRY LOG</span>
      </div>
      <div id="log-list" class="custom-scroll max-h-28 overflow-y-auto flex flex-col gap-1.5 pr-0.5"></div>
    </section>
  </div>

  <!-- モーダル -->
  <div
    id="modal-backdrop"
    class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-md p-3 sm:p-4"
    onclick="onModalBackdropClick(event)"
  >
    <div
      id="modal-content"
      class="cockpit-panel rounded-2xl max-w-xl w-full max-h-[88vh] overflow-y-auto custom-scroll p-4 sm:p-5 flex flex-col gap-4 border border-cyan-300/40"
    ></div>
  </div>

  <script>
    /**
     * ゲーム基本定数・星系データ・機体パーツデータ
     */
    const STAGES_PER_PLANET = 10;
    const INITIAL_SHARDS = 35;
    const SINGLE_GACHA_COST = 12;
    const FIVE_GACHA_COST = 55;
    const FIFTY_FIFTY_COST = 3;
    const STORAGE_REGISTRY_KEY = 'astral_aegis_pilots_v1';
    const STORAGE_CURRENT_PILOT_KEY = 'astral_aegis_current_pilot_v1';
    const STORAGE_GROUPS_KEY = 'astral_aegis_groups_v1';
    const STORAGE_FRIENDS_KEY = 'astral_aegis_friends_v1';
    const PLANETS = [
      {
        id: 'aquaria',
        name: 'アクアリア星',
        tag: 'SECTOR-01 / OCEAN',
        guardianName: 'アビス・リヴァイアサン',
        guardianTitle: '深淵の魔導海竜',
        badgeClass: 'bg-cyan-500/20 text-cyan-200 border-cyan-400/45',
        description: '蒼き星海と禁忌の渦潮に君臨する海竜の神獣。言葉のひびきを見抜くひらめきが試される。'
      },
      {
        id: 'pyros',
        name: 'パイロス星',
        tag: 'SECTOR-02 / INFERNO',
        guardianName: 'イフリート・ゼノス',
        guardianTitle: '劫火の双角獣王',
        badgeClass: 'bg-rose-500/20 text-rose-200 border-rose-400/45',
        description: '灼熱のマグマ大地と紅蓮の魔陣を司る炎の神獣。熱さに惑わされない発想力が鍵となる。'
      },
      {
        id: 'crystalia',
        name: 'クリスタリア星',
        tag: 'SECTOR-03 / PRISM',
        guardianName: 'ファントム・ヴァルキリー',
        guardianTitle: '万華鏡の星霊獣',
        badgeClass: 'bg-purple-500/20 text-purple-200 border-purple-400/45',
        description: '無数の光晶と鏡像魔法陣が交錯する星。別の意味や形に気づく柔軟な視点が求められる。'
      },
      {
        id: 'chronos',
        name: 'クロノス星',
        tag: 'SECTOR-04 / ETERNITY',
        guardianName: 'クロノス・ケルベロス',
        guardianTitle: '刻限の冥界番犬',
        badgeClass: 'bg-amber-500/20 text-amber-200 border-amber-400/45',
        description: '時を刻む歯車と黄金の魔導環が巡る星。時間や言葉の二重の意味を解き明かそう。'
      },
      {
        id: 'nebularia',
        name: 'ネビュラリア星',
        tag: 'SECTOR-05 / NEBULA',
        guardianName: 'ノクス・バハムート',
        guardianTitle: '星雲の漆黒翼竜',
        badgeClass: 'bg-indigo-500/20 text-indigo-200 border-indigo-400/45',
        description: '紫紺の星雲と闇の魔力が渦巻く星。文字や音のつながりをたどる直感が冴えわたる。'
      },
      {
        id: 'zenith',
        name: 'ゼニス星',
        tag: 'SECTOR-06 / APEX',
        guardianName: 'アストラル・カオス',
        guardianTitle: '星界頂点の禁忌神獣',
        badgeClass: 'bg-fuchsia-500/20 text-fuchsia-200 border-fuchsia-400/45',
        description: '全星系の頂点に座す最上位の神獣。王道からひっかけまで、すべてのひらめきをぶつけよう。'
      }
    ];

    const SLOTS = {
      cockpit: { key: 'cockpit', label: 'コクピット', icon: '🛸' },
      wing: { key: 'wing', label: 'ウイング', icon: '🪽' },
      thruster: { key: 'thruster', label: 'スラスター', icon: '🔥' },
      scanner: { key: 'scanner', label: 'スキャナ', icon: '📡' }
    };

    /**
     * 称号データ定義（初期称号・星系制覇称号・実績称号）
     */
    const TITLES = [
      {
        id: 'title_rookie',
        name: '星界の新米航行士',
        badgeClass: 'bg-slate-700/80 text-slate-200 border-slate-500/60',
        auraColor: '#94a3b8',
        conditionText: '最初から所持している基本称号'
      },
      {
        id: 'title_aquaria',
        name: '深淵のひらめき使い',
        badgeClass: 'bg-cyan-500/20 text-cyan-200 border-cyan-400/50',
        auraColor: '#22d3ee',
        conditionText: 'アクアリア星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_pyros',
        name: '紅蓮の閃き王',
        badgeClass: 'bg-rose-500/20 text-rose-200 border-rose-400/50',
        auraColor: '#fb7185',
        conditionText: 'パイロス星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_crystalia',
        name: '万華鏡の星霊導師',
        badgeClass: 'bg-purple-500/25 text-purple-200 border-purple-400/55',
        auraColor: '#e879f9',
        conditionText: 'クリスタリア星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_chronos',
        name: '刻限を解き明かす者',
        badgeClass: 'bg-amber-500/20 text-amber-200 border-amber-400/50',
        auraColor: '#fbbf24',
        conditionText: 'クロノス星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_nebularia',
        name: '漆黒星雲の賢者',
        badgeClass: 'bg-indigo-500/25 text-indigo-200 border-indigo-400/55',
        auraColor: '#818cf8',
        conditionText: 'ネビュラリア星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_zenith',
        name: '星界頂点のマスター',
        badgeClass: 'bg-amber-400/25 text-amber-200 border-amber-300/70',
        auraColor: '#fde047',
        conditionText: 'ゼニス星を Stage 10 まで完全攻略'
      },
      {
        id: 'title_streak_5',
        name: '5連続ひらめきストリーム',
        badgeClass: 'bg-emerald-500/20 text-emerald-200 border-emerald-400/50',
        auraColor: '#34d399',
        conditionText: 'なぞなぞに5回連続で正解する'
      },
      {
        id: 'title_ssr_pilot',
        name: '黄金光翼のカスタム乗り',
        badgeClass: 'bg-amber-400/25 text-amber-100 border-amber-300/75',
        auraColor: '#fbbf24',
        conditionText: 'SSRレアリティの機体パーツを1つ以上獲得する'
      }
    ];

    const PLANET_TITLE_MAP = {
      aquaria: 'title_aquaria',
      pyros: 'title_pyros',
      crystalia: 'title_crystalia',
      chronos: 'title_chronos',
      nebularia: 'title_nebularia',
      zenith: 'title_zenith'
    };

    const RARITIES = {
      N: {
        key: 'N',
        weight: 48,
        badgeClass: 'bg-slate-700/80 text-slate-200 border-slate-500/60',
        cardClass: 'bg-slate-900/80 border-slate-700/80'
      },
      R: {
        key: 'R',
        weight: 30,
        badgeClass: 'bg-cyan-500/20 text-cyan-200 border-cyan-400/50',
        cardClass: 'bg-slate-900/85 border-cyan-400/40'
      },
      SR: {
        key: 'SR',
        weight: 15,
        badgeClass: 'bg-purple-500/25 text-purple-200 border-purple-400/55',
        cardClass: 'bg-slate-900/90 border-purple-400/50'
      },
      SSR: {
        key: 'SSR',
        weight: 7,
        badgeClass: 'bg-amber-400/25 text-amber-200 border-amber-300/70',
        cardClass: 'bg-slate-900/95 border-amber-300/70 ssr-card-glow'
      }
    };

    const SHIP_PARTS = [
      {
        id: 'cp_n_01',
        slot: 'cockpit',
        rarity: 'N',
        name: 'スターバウンド標準キャノピー',
        appearance: '流線型の蒼い強化ガラスキャノピーと白銀フレーム',
        bonus: { shardBonus: 0 }
      },
      {
        id: 'cp_r_01',
        slot: 'cockpit',
        rarity: 'R',
        name: 'クリスタル・バイザークックピット',
        appearance: 'シアン発光ライン入りの複層装甲キャノピー',
        bonus: { shardBonus: 1 }
      },
      {
        id: 'cp_sr_01',
        slot: 'cockpit',
        rarity: 'SR',
        name: 'ネビュラ・ファントムポッド',
        appearance: '紫電の魔導シールドを纏う鋭角ステルス操縦席',
        bonus: { shardBonus: 2 }
      },
      {
        id: 'cp_ssr_01',
        slot: 'cockpit',
        rarity: 'SSR',
        name: 'アストラル・ソヴリンコア',
        appearance: '黄金の王冠装甲と星霊光輪を備えた最高峰コクピット',
        bonus: { shardBonus: 4 }
      },
      {
        id: 'wg_n_01',
        slot: 'wing',
        rarity: 'N',
        name: 'デルタ・グライド主翼',
        appearance: 'シンプルな後退翼シルエットの標準ウイング',
        bonus: { shardBonus: 0 }
      },
      {
        id: 'wg_r_01',
        slot: 'wing',
        rarity: 'R',
        name: 'エアロ・ブレードウイング',
        appearance: '鋭い刃状の翼端とシアン光条を持つ高速主翼',
        bonus: { shardBonus: 1 }
      },
      {
        id: 'wg_sr_01',
        slot: 'wing',
        rarity: 'SR',
        name: 'ヴァルキリー・ファング翼',
        appearance: '上下二段の牙状ウイングと紫紺の推進フィン',
        bonus: { shardBonus: 2 }
      },
      {
        id: 'wg_ssr_01',
        slot: 'wing',
        rarity: 'SSR',
        name: 'セラフィム・光翼アーマー',
        appearance: '黄金と紅蓮の光の羽根を広げる神聖ウイング',
        bonus: { shardBonus: 4 }
      },
      {
        id: 'th_n_01',
        slot: 'thruster',
        rarity: 'N',
        name: 'イオン・バーナーMk1',
        appearance: '安定した青白いプラズマ噴射ノズル',
        bonus: { shardBonus: 0 }
      },
      {
        id: 'th_r_01',
        slot: 'thruster',
        rarity: 'R',
        name: 'ターボ・パルススラスター',
        appearance: '二重リング噴射口から鋭いシアン光炎を放つ推進器',
        bonus: { shardBonus: 1 }
      },
      {
        id: 'th_sr_01',
        slot: 'thruster',
        rarity: 'SR',
        name: 'ヴォイド・ドライブ炉',
        appearance: '紫炎の渦を巻き起こす高出力ワープ推進ユニット',
        bonus: { shardBonus: 2 }
      },
      {
        id: 'th_ssr_01',
        slot: 'thruster',
        rarity: 'SSR',
        name: 'ゼニス・オーバードライブ',
        appearance: '金色の魔導リングと超輝度ジェットを噴射する究極機関',
        bonus: { shardBonus: 4 }
      },
      {
        id: 'sc_n_01',
        slot: 'scanner',
        rarity: 'N',
        name: 'パルス・レーダーアンテナ',
        appearance: '機首上部のシンプルな探査センサー',
        bonus: { shardBonus: 0 }
      },
      {
        id: 'sc_r_01',
        slot: 'scanner',
        rarity: 'R',
        name: 'プリズム・アナライザー',
        appearance: '青く脈動するクリスタル索敵レンズ',
        bonus: { shardBonus: 1 }
      },
      {
        id: 'sc_sr_01',
        slot: 'scanner',
        rarity: 'SR',
        name: 'エクリプス・魔導アイ',
        appearance: '紫の魔眼ユニットで謎の波動を捉える高感度スキャナ',
        bonus: { shardBonus: 2 }
      },
      {
        id: 'sc_ssr_01',
        slot: 'scanner',
        rarity: 'SSR',
        name: 'オムニ・アストラルクラウン',
        appearance: '黄金の星冠センサーが全宇宙のひらめきを増幅',
        bonus: { shardBonus: 4 }
      }
    ];

    /**
     * 各星10段階（Stage 1〜10）のなぞなぞプール（各星10問・王道「〇〇は〇〇でも〜」系なぞなぞ）
     */
    const RIDDLE_BANK = {
      aquaria: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🐟 タイ', 'は', 'タイでも', '食べられない', '？'],
          prompt: 'タイはタイでも、お刺身やお寿司で食べられないタイはなんだ？',
          choices: ['タイヤ', 'まだい', 'くろだい', 'きんめだい'],
          ans: 0,
          hint: '車のまるいゴムのパーツだよ！',
          explain: 'タイはタイでも、食べられないタイは「タイヤ」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🌊 カニ', 'は', 'カニでも', '歩かない', '？'],
          prompt: 'カニはカニでも、横歩きせずに空の上をスーッと飛ぶカニはなんだ？',
          choices: ['カーニバル', 'ずわいがに', 'たこかに', 'さわがに'],
          ans: 0,
          hint: 'お祭りやカーニバルの「カーニ」だよ！',
          explain: 'カニはカニでも、空やお祭りで盛り上がる「カーニバル」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['🐙 タコ', 'は', 'タコでも', '足が8本じゃない', '？'],
          prompt: 'タコはタコでも、海にはいなくて学校のテストによく出るタコはなんだ？',
          choices: ['たこつぼ', 'まだこ', 'いいだこ', 'みずだこ'],
          ans: 0,
          hint: '（この問題ではテストや勉強にちなんだ言葉を探してみよう）',
          explain: '言葉あそびのタコでした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['🐠 イカ', 'は', 'イカでも', '墨を吐かない', '？'],
          prompt: 'イカはイカでも、海にはいなくて、とっても怖い（いかつい）ものはなんだ？',
          choices: ['いかつい顔', 'するめいか', 'ほたるいか', 'やりいか'],
          ans: 0,
          hint: '「いか」から始まる言葉を探してみよう！',
          explain: 'イカはイカでも、こわもての「いかつい顔」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['🐬 クジラ', 'は', 'クジラでも', '潮を吹かない', '？'],
          prompt: 'クジラはクジラでも、海ではなく空を飛ぶ大きな「くじら」はなんだ？',
          choices: ['くじらぐも', 'しろながすくじら', 'ざとうくじら', 'まっっこうくじら'],
          ans: 0,
          hint: '空に浮かぶ白い雲のことを思い浮かべよう！',
          explain: 'クジラはクジラでも、空に浮かぶ「くじらぐも」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🐚 カイ', 'は', 'カイでも', '貝殻がない', '？'],
          prompt: 'カイはカイでも、海にはいなくて、パソコンやスマホで打つカイはなんだ？',
          choices: ['キーボード', 'ほたてがい', 'あさりがい', 'しじみがい'],
          ans: 0,
          hint: '文字を「打つ（うつ）」つながりで考えてみよう！',
          explain: 'カイはカイでも、文字を打つ「キーボード」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['⛵ フネ', 'は', 'フネでも', '海に浮かばない', '？'],
          prompt: 'フネはフネでも、波の上ではなく、ごはんをよそって食べるフネはなんだ？',
          choices: ['ちゃわん（茶碗）', 'かもつせん', 'ヨット', 'いかだ'],
          ans: 0,
          hint: '食卓にある「ふね」みたいな形の食器だよ！',
          explain: 'フネはフネでも、ごはんを入れる「ちゃわん（茶碗）」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['🌊 ナミ', 'は', 'ナミでも', '海岸に打ち寄せない', '？'],
          prompt: 'ナミはナミでも、海ではなく、学校のテストや成績表によく出てくるナミはなんだ？',
          choices: ['なみだ（涙）', 'おおなみ', 'さざなみ', 'つなみ'],
          ans: 0,
          hint: 'テストの結果を見てポロッと出るものかもしれないね！',
          explain: 'ナミはナミでも、テストのあとにこぼれる「なみだ（涙）」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['🦈 サメ', 'は', 'サメでも', '泳がない', '？'],
          prompt: 'サメはサメでも、海を泳がずに、熱いものがだんだん「さめる」ときのサメはなんだ？',
          choices: ['おふろがさめる', 'ほほじろざめ', 'ジンベエザメ', 'のこぎりざめ'],
          ans: 0,
          hint: '「熱がさめる（冷める）」の「さめ」だよ！',
          explain: 'サメはサメでも、湯船やスープが「さめる」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['🌊 ウミ', 'は', 'ウミでも', 'しょっぱくない', '？'],
          prompt: 'ウミはウミでも、魚が泳いでいなくて、甘いものがたくさんあるウミはなんだ？',
          choices: ['おちゃのうみ', 'にわとりのかい', 'にほんかい', 'ちちゅうかい'],
          ans: 0,
          hint: '温かい飲み物の「お茶」とつなげてみよう！',
          explain: 'ウミはウミでも、しょっぱくない「おちゃのうみ」でした！'
        }
      ],
      pyros: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🔥 ヒ', 'は', 'ヒでも', '消えない', '？'],
          prompt: 'ヒはヒでも、水をかけてもフーッと吹いても絶対消えないヒはなんだ？',
          choices: ['かようび（火曜日）', 'ろうそくのひ', 'せんこうはなび', 'たきび'],
          ans: 0,
          hint: '1週間の曜日の名前を思い浮かべてみよう！',
          explain: 'ヒはヒでも、水では消えない「かようび（火曜日）」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['☀️ ヒ', 'は', 'ヒでも', '夜に出てこない', '？'],
          prompt: 'ヒはヒでも、毎朝空からピカッと照らしてくるヒはなんだ？',
          choices: ['たいよう（日・太陽）', 'げつようび', 'きんようび', 'どようび'],
          ans: 0,
          hint: '「日がのぼる」の「日」だよ！',
          explain: 'ヒはヒでも、朝空を照らす「たいよう（日）」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['🍖 ニク', 'は', 'ニクでも', '焼くと増える', '？'],
          prompt: 'ニクはニクでも、フライパンで焼いても食べられない「にく」はなんだ？',
          choices: ['にくにくしい', 'ぎゅうにく', 'ぶたにく', 'とりにく'],
          ans: 0,
          hint: '「にく」がつく言葉を探してみよう！',
          explain: 'ニクはニクでも、食べられない「にくにくしい」でした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['🔥 ホノオ', 'は', 'ホノオでも', '熱くない', '？'],
          prompt: 'ホノオはホノオでも、さわっても全然熱くない「ほのお」はなんだ？',
          choices: ['やる気のほのお', 'ガスコンロの火', 'キャンプファイヤー', 'バーナーの火'],
          ans: 0,
          hint: '心の中でメラメラ燃えるものだよ！',
          explain: 'ホノオはホノオでも、さわっても熱くない「やる気のほのお」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['🌋 ヤマ', 'は', 'ヤマでも', '登れない', '？'],
          prompt: 'ヤマはヤマでも、山登りできなくて、お店でたくさん積まれた「やま」はなんだ？',
          choices: ['商品のやま', 'ふじさん', 'たかおさん', 'ろっこうさん'],
          ans: 0,
          hint: '「山積み（やまづみ）」になっているものを思い浮かべよう！',
          explain: 'ヤマはヤマでも、登れない「商品のやま」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🎇 ハナビ', 'は', 'ハナビでも', '夏じゃない', '？'],
          prompt: 'ハナビはハナビでも、夜空にドーンと打ち上がらないハナビはなんだ？',
          choices: ['せんこうはなび', 'うちあげはなび', 'しかけはなび', 'ふきだしはなび'],
          ans: 0,
          hint: '手で持ってパチパチと小さく光る花火だよ！',
          explain: 'ハナビはハナビでも、打ち上がらない「せんこうはなび」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['🌶️ カライ', 'は', 'カライでも', '唐辛子じゃない', '？'],
          prompt: 'カライはカライでも、舌がヒリヒリしない「からい」はなんだ？',
          choices: ['つらい（辛い）', 'カレーライス', 'キムチ', 'とうばんじゃん'],
          ans: 0,
          hint: '漢字で書くと「辛い」と書く言葉だよ！',
          explain: 'カライはカライでも、漢字の読み方が同じ「つらい（辛い）」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['🔥 カジ', 'は', 'カジでも', '火事じゃない', '？'],
          prompt: 'カジはカジでも、消防車が駆けつけない「かじ」はなんだ？',
          choices: ['船のかじ（舵）', 'たきびのかじ', 'キャンプのかじ', 'こんろのかじ'],
          ans: 0,
          hint: '船の進む向きを変えるハンドルのようなものだよ！',
          explain: 'カジはカジでも、船の進む方向を決める「かじ（舵）」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['☀️ アツイ', 'は', 'アツイでも', '気温じゃない', '？'],
          prompt: 'アツイはアツイでも、温度計がいくら上がっても関係ない「あつい」はなんだ？',
          choices: ['あつい友情（厚い）', 'ま夏の太陽', 'ゆでたてたまご', 'あついお風呂'],
          ans: 0,
          hint: '「熱い」じゃなくて「厚い」と書く言葉もあるよね！',
          explain: 'アツイはアツイでも、心のつながりを表す「あつい友情（厚い）」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['🔥 モエル', 'は', 'モエルでも', 'ゴミじゃない', '？'],
          prompt: 'モエルはモエルでも、ゴミ収集車に持っていかれない「もえる」はなんだ？',
          choices: ['恋にもえるハート', 'もえるゴミ', '新聞紙', '枯れ葉'],
          ans: 0,
          hint: 'ワクワクしたりドキドキしたりするときに燃えるものだよ！',
          explain: 'モエルはモエルでも、ゴミじゃない「恋にもえるハート」でした！'
        }
      ],
      crystalia: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['💎 ダイヤ', 'は', 'ダイヤでも', '宝石じゃない', '？'],
          prompt: 'ダイヤはダイヤでも、指輪にはついていなくてトランプにあるダイヤはなんだ？',
          choices: ['トランプのダイヤ', 'ダイヤモンド', 'ガラスダイヤ', 'ダイヤの原石'],
          ans: 0,
          hint: 'ハートやスペードの仲間だよ！',
          explain: 'ダイヤはダイヤでも、トランプのマーク「ダイヤ」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['✨ ホシ', 'は', 'ホシでも', '空にない', '？'],
          prompt: 'ホシはホシでも、夜空ではなく海の底でじっとしているホシはなんだ？',
          choices: ['ヒトデ', 'ながれぼし', 'いちばんぼし', 'きたぼし'],
          ans: 0,
          hint: '星の形をした海の生き物だよ！',
          explain: 'ホシはホシでも、海にいる「ヒトデ」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['🔮 カガミ', 'は', 'カガミでも', '割れない', '？'],
          prompt: 'カガミはカガミでも、落としても絶対に割れない「かがみ」はなんだ？',
          choices: ['みんなの鏡（手本）', 'すがたみ', '手かがみ', 'ミラーボール'],
          ans: 0,
          hint: '「みんなの模範（手本）になる」という意味の「かがみ」だよ！',
          explain: 'カガミはカガミでも、落としても割れない「みんなの鏡（手本）」でした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['🌈 ニジ', 'は', 'ニジでも', '7色じゃない', '？'],
          prompt: 'ニジはニジでも、雨上がりの空ではなく、英語の「2」を表すニジはなんだ？',
          choices: ['TWO（2）', 'おおにじ', 'ふたごのにじ', 'あさにじ'],
          ans: 0,
          hint: '1、2、3 の「2」を英語で言うと…？',
          explain: 'ニジはニジでも、数字の「2（に）」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['🔑 カギ', 'は', 'カギでも', 'ドアが開かない', '？'],
          prompt: 'カギはカギでも、鍵穴にささなくて、音楽の楽譜に描かれているカギはなんだ？',
          choices: ['ト音記号', 'じてんしゃのカギ', 'へやのカギ', 'きんこのカギ'],
          ans: 0,
          hint: 'ドレミファソラシドの音の高さを示す記号だよ！',
          explain: 'カギはカギでも、楽譜に描かれる「ト音記号」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🦁 シシ', 'は', 'シシでも', 'ライオンじゃない', '？'],
          prompt: 'シシはシシでも、サバンナにはいなくて、お正月に踊るシシはなんだ？',
          choices: ['ししまい（獅子舞）', 'インドライオン', 'アフリカライオン', 'ピューマ'],
          ans: 0,
          hint: 'お正月に頭を噛まれると縁起がいいと言われているよ！',
          explain: 'シシはシシでも、お正月の縁起物「ししまい（獅子舞）」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['🔔 カネ', 'は', 'カネでも', 'お金じゃない', '？'],
          prompt: 'カネはカネでも、お財布には入らなくて、ゴーンと鳴るカネはなんだ？',
          choices: ['お寺のつりがね', 'こばん', '100円玉', '500円玉'],
          ans: 0,
          hint: '除夜の鐘などで鳴らす大きな鐘だよ！',
          explain: 'カネはカネでも、ゴーンと鳴る「お寺のつりがね」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['👓 メガネ', 'は', 'メガネでも', '目につけない', '？'],
          prompt: 'メガネはメガネでも、顔にかけるのではなく、将棋や囲碁で使うメガネはなんだ？',
          choices: ['めがね（二枚継ぎの駒・手筋）', 'サングラス', 'だてめがね', 'すいちゅうめがね'],
          ans: 0,
          hint: '（この問題では「めがね」という言葉の別の使われ方を探してみよう）',
          explain: 'メガネはメガネでも、顔にかける以外の「めがね」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['✨ ヒカリ', 'は', 'ヒカリでも', '電気じゃない', '？'],
          prompt: 'ヒカリはヒカリでも、スイッチを押してもつかなくて、人の名前にもあるヒカリはなんだ？',
          choices: ['ひかりという名前', '懐中電灯', 'LEDライト', 'ネオンサイン'],
          ans: 0,
          hint: '「光（ひかり）」というかっこいい名前もあるよね！',
          explain: 'ヒカリはヒカリでも、電気じゃない「ひかりという名前」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['💎 タマ', 'は', 'タマでも', '丸くない', '？'],
          prompt: 'タマはタマでも、ボールみたいに丸くなくて、「たまにはいいよね」と使うタマはなんだ？',
          choices: ['たまには（偶には）', '野球のたま', 'サッカーボール', 'ビー玉'],
          ans: 0,
          hint: '「たまに」の「たま」だよ！',
          explain: 'タマはタマでも、丸くない「たまには（偶には）」でした！'
        }
      ],
      chronos: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['⏰ ハリ', 'は', 'ハリでも', '縫えない', '？'],
          prompt: 'ハリはハリでも、糸を通して服を縫えないハリはなんだ？',
          choices: ['とけいのハリ', 'ぬいばり', 'まちばり', 'あんぜんぴん'],
          ans: 0,
          hint: '今が何時か教えてくれるハリだよ！',
          explain: 'ハリはハリでも、服を縫えない「とけいのハリ」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🌙 ツキ', 'は', 'ツキでも', '夜空にない', '？'],
          prompt: 'ツキはツキでも、お月様ではなく、カレンダーに12個あるツキはなんだ？',
          choices: ['1年のつき（月）', 'まんげつ', 'みかづき', 'はんげつ'],
          ans: 0,
          hint: '1月、2月、3月…の「つき（月）」だよ！',
          explain: 'ツキはツキでも、カレンダーにある「1年のつき（月）」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['⏳ スナ', 'は', 'スナでも', '砂場じゃない', '？'],
          prompt: 'スナはスナでも、公園の砂場ではなく、ひっくり返して時間を測るスナはなんだ？',
          choices: ['すなどけいのスナ', 'かわらやのすな', 'うみのすな', 'さばくのすな'],
          ans: 0,
          hint: 'サラサラ落ちて3分や1分を測るよ！',
          explain: 'スナはスナでも、時間を測る「すなどけいのスナ」でした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['📅 ハル', 'は', 'ハルでも', '季節じゃない', '？'],
          prompt: 'ハルはハルでも、桜の季節ではなく、シールや絆創膏をペタッと「はる」のハルはなんだ？',
          choices: ['シールをはること', 'はる一番', 'はるがすみ', 'はるかぜ'],
          ans: 0,
          hint: '「貼る（はる）」の動作を思い浮かべよう！',
          explain: 'ハルはハルでも、ペタッと「シールをはること」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['🐺 オオカミ', 'は', 'オオカミでも', '森にいない', '？'],
          prompt: 'オオカミはオオカミでも、牙をむかないで、夜空に光っているオオカミはなんだ？',
          choices: ['おおかみ座', 'しんりんおおかみ', 'ほっかいおおかみ', 'しろおおかみ'],
          ans: 0,
          hint: '星座の名前を思い出してみよう！',
          explain: 'オオカミはオオカミでも、夜空の「おおかみ座」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🌅 アサ', 'は', 'アサでも', '朝ごはんじゃない', '？'],
          prompt: 'アサはアサでも、1日の始まりではなく、夏に青い花を咲かせるアサはなんだ？',
          choices: ['あさがお（朝顔）', 'あさねぼう', 'あさもや', 'あさひ'],
          ans: 0,
          hint: '夏休みの観察でおなじみの花だよ！',
          explain: 'アサはアサでも、夏に咲く「あさがお（朝顔）」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['⏱️ トキ', 'は', 'トキでも', '時間じゃない', '？'],
          prompt: 'トキはトキでも、時計が進む「時」ではなく、白い羽を持つ鳥のトキはなんだ？',
          choices: ['鳥のトキ', 'いまどき', 'よるどき', 'ひるどき'],
          ans: 0,
          hint: '佐渡島などで知られる鳥の名前だよ！',
          explain: 'トキはトキでも、羽ばたく「鳥のトキ」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['🗓️ キョウ', 'は', 'キョウでも', 'きのうとあしたの間じゃない', '？'],
          prompt: 'キョウはキョウでも、カレンダーの日付ではなく、お寺でお坊さんが読むキョウはなんだ？',
          choices: ['おきょう（お経）', 'きょうの予定', 'きょうの天気', 'きょうの給食'],
          ans: 0,
          hint: '「経」と書く言葉だよ！',
          explain: 'キョウはキョウでも、お寺で唱える「おきょう（お経）」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['🕰️ ベル', 'は', 'ベルでも', '鳴らない', '？'],
          prompt: 'ベルはベルでも、チリンチリンと鳴らないで、外国の男の人の名前にもあるベルはなんだ？',
          choices: ['人の名前のベル', 'ドアベル', '自転車のベル', '学校のベル'],
          ans: 0,
          hint: 'ベルという名前の人もいたよね！',
          explain: 'ベルはベルでも、鳴らない「人の名前のベル」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['⏳ コン', 'は', 'コンでも', '今夜じゃない', '？'],
          prompt: 'コンはコンでも、今夜という意味ではなく、キツネが鳴くときの声みたいなコンはなんだ？',
          choices: ['キツネの鳴き声（コン）', 'こんや（今夜）', 'こんかい（今回）', 'こんげつ（今月）'],
          ans: 0,
          hint: 'キツネの声に掛けてみよう！',
          explain: 'コンはコンでも、キツネの声の「コン」でした！'
        }
      ],
      nebularia: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🐍 ヘビ', 'は', 'ヘビでも', 'ニョロニョロしない', '？'],
          prompt: 'ヘビはヘビでも、生き物じゃなくて、後ろから読むと「びへ」になるヘビはなんだ？',
          choices: ['「へび」という言葉', 'ニシキヘビ', 'コブラ', 'マムシ'],
          ans: 0,
          hint: 'ひらがな2文字の言葉そのものだよ！',
          explain: 'ヘビはヘビでも、動かない「『へび』という言葉」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['⭐ ホシ', 'は', 'ホシでも', '夜空じゃない', '？'],
          prompt: 'ホシはホシでも、ピカピカ光る星ではなく、警察が探している「犯人」を表すホシはなんだ？',
          choices: ['事件のホシ（犯人）', 'オリオン座', 'シリウス', '北極星'],
          ans: 0,
          hint: '推理ドラマなどでよく聞く言葉だよ！',
          explain: 'ホシはホシでも、事件の「ホシ（犯人）」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['☁️ クモ', 'は', 'クモでも', '空に浮かばない', '？'],
          prompt: 'クモはクモでも、空の雲ではなく、糸を出して巣を作るクモはなんだ？',
          choices: ['クモの糸のクモ', 'わたぐも', 'あまぐも', 'にゅうどうぐも'],
          ans: 0,
          hint: '8本足の小さな生き物のことだよ！',
          explain: 'クモはクモでも、空にない「クモの糸のクモ」でした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['🌙 ソラ', 'は', 'ソラでも', '宇宙じゃない', '？'],
          prompt: 'ソラはソラでも、見上げる空ではなく、暗記してスラスラ言える「そら」はなんだ？',
          choices: ['そらで言える（暗唱）', 'あおぞら', 'ほしぞら', 'ゆうぞら'],
          ans: 0,
          hint: '「そらで歌う」「そらで覚える」の「そら」だよ！',
          explain: 'ソラはソラでも、見上げない「そらで言える（暗唱）」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['🌀 ワ', 'は', 'ワでも', '丸い輪じゃない', '？'],
          prompt: 'ワはワでも、フラフープみたいな輪ではなく、みんなで仲良く作る「わ」はなんだ？',
          choices: ['なかよしの「わ」', 'うきわ', 'かみのわ', 'くびわ'],
          ans: 0,
          hint: '「和」と書くこともある言葉だよ！',
          explain: 'ワはワでも、丸い輪じゃない「なかよしの『わ』」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🪐 ワ', 'は', 'ワでも', '土星の輪じゃない', '？'],
          prompt: 'ワはワでも、惑星の輪ではなく、英語の「私（I）」と同じ発音のワはなんだ？',
          choices: ['I（アイ・私）', 'おおわ', 'ちいさなわ', 'ひかりのわ'],
          ans: 0,
          hint: '（ここでは文字・音の遊びとして考えてみよう）',
          explain: '言葉あそびの「ワ」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['🌌 ウズ', 'は', 'ウズでも', '水にない', '？'],
          prompt: 'ウズはウズでも、お風呂や川のうずまきではなく、体の中でムズムズする「うず」はなんだ？',
          choices: ['うずうずする', 'うずしお', 'なるとのうず', 'せんたくきのうず'],
          ans: 0,
          hint: '早くやりたくて「うずうず」するときの気持ちだよ！',
          explain: 'ウズはウズでも、水じゃない「うずうずする」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['✨ キラ', 'は', 'キラでも', '光らない', '？'],
          prompt: 'キラはキラでも、宝石みたいにピカピカ光らないで、とても元気なキラはなんだ？',
          choices: ['キラキラした笑顔', 'ダイヤのきらめき', '金箔', 'スパンコール'],
          ans: 0,
          hint: '表情がキラキラ輝いている様子を思い浮かべよう！',
          explain: 'キラはキラでも、光る物じゃない「キラキラした笑顔」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['🌙 カゲ', 'は', 'カゲでも', '黒い影じゃない', '？'],
          prompt: 'カゲはカゲでも、太陽に照らされてできる影ではなく、こっそり助ける「かげ」はなんだ？',
          choices: ['かげながら応援する', '建物の影', '木陰', '自分の影'],
          ans: 0,
          hint: '「影ながら」という言い回しを思い出してみよう！',
          explain: 'カゲはカゲでも、黒い影じゃない「かげながら応援する」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['🌌 ユメ', 'は', 'ユメでも', '寝ているときじゃない', '？'],
          prompt: 'ユメはユメでも、布団の中で見る夢ではなく、将来かなえたい大きな「ゆめ」はなんだ？',
          choices: ['将来のゆめ（夢）', 'こわいゆめ', 'たのしいゆめ', 'ねぼけゆめ'],
          ans: 0,
          hint: '「夢をかなえる」の「ゆめ」だよ！',
          explain: 'ユメはユメでも、寝て見る夢じゃない「将来のゆめ」でした！'
        }
      ],
      zenith: [
        {
          stage: 1,
          difficultyLabel: 'Stage 1 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['👑 オウ', 'は', 'オウでも', '王様じゃない', '？'],
          prompt: 'オウはオウでも、お城にいる王様ではなく、将棋の盤上で一番大切なコマのオウはなんだ？',
          choices: ['将棋の「王将」', '国の王様', '伝説の王', '星の王'],
          ans: 0,
          hint: '「王将（おうしょう）」の「王」だよ！',
          explain: 'オウはオウでも、将棋の「王将」でした！'
        },
        {
          stage: 2,
          difficultyLabel: 'Stage 2 ★☆☆☆☆ 王道なぞなぞ',
          displayNodes: ['🏆 カチ', 'は', 'カチでも', '勝ち負けじゃない', '？'],
          prompt: 'カチはカチでも、試合に「勝つ」ではなく、時計やスイッチが鳴る音の「かち」はなんだ？',
          choices: ['カチッという音', '優勝の勝ち', 'じゃんけんの勝ち', '勝負の勝ち'],
          ans: 0,
          hint: 'ボタンを押したときなどに鳴る音だよ！',
          explain: 'カチはカチでも、勝ち負けじゃない「カチッという音」でした！'
        },
        {
          stage: 3,
          difficultyLabel: 'Stage 3 ★★☆☆☆ 言葉あそび',
          displayNodes: ['⛰️ チョウ', 'は', 'チョウでも', '山の頂上じゃない', '？'],
          prompt: 'チョウはチョウでも、高い山の「頂」ではなく、ヒラヒラと空を飛ぶチョウはなんだ？',
          choices: ['ちょうちょ（蝶）', 'さんちょう', 'ぜっちょう', 'やまのてっぺん'],
          ans: 0,
          hint: 'モンシロチョウなどの虫だよ！',
          explain: 'チョウはチョウでも、空を飛ぶ「ちょうちょ（蝶）」でした！'
        },
        {
          stage: 4,
          difficultyLabel: 'Stage 4 ★★☆☆☆ ひらめき',
          displayNodes: ['🌟 イチ', 'は', 'イチでも', '数字の1じゃない', '？'],
          prompt: 'イチはイチでも、1・2・3の「1」ではなく、宝物が埋まっている「いち」はなんだ？',
          choices: ['場所の「いち（位置）」', '1位', '1番', '1個'],
          ans: 0,
          hint: '「現在地（げんざいち）」などの「いち（位置）」だよ！',
          explain: 'イチはイチでも、数字じゃない「場所の『いち（位置）』」でした！'
        },
        {
          stage: 5,
          difficultyLabel: 'Stage 5 ★★★☆☆ 言葉あそび',
          displayNodes: ['👑 カン', 'は', 'カンでも', '王冠じゃない', '？'],
          prompt: 'カンはカンでも、頭に乗せる冠ではなく、ジュースが入っている「かん」はなんだ？',
          choices: ['ジュースのかん（缶）', 'おうかん', 'はなかんむり', 'ティアラ'],
          ans: 0,
          hint: '空き缶（あきかん）の「かん」だよ！',
          explain: 'カンはカンでも、頭に乗らない「ジュースのかん（缶）」でした！'
        },
        {
          stage: 6,
          difficultyLabel: 'Stage 6 ★★★☆☆ ひらめき',
          displayNodes: ['🦁 オウジャ', 'は', 'オウジャでも', '百獣の王じゃない', '？'],
          prompt: 'オウジャはオウジャでも、ライオンではなく、大会で優勝したチームを表すオウジャはなんだ？',
          choices: ['大会の王者（チャンピオン）', 'ジャングルの王者', '野生の王者', '砂漠の王者'],
          ans: 0,
          hint: 'スポーツ大会などで頂点に立ったチームのことだよ！',
          explain: 'オウジャはオウジャでも、優勝した「大会の王者」でした！'
        },
        {
          stage: 7,
          difficultyLabel: 'Stage 7 ★★★★☆ 言葉あそび',
          displayNodes: ['✨ キワ', 'は', 'キワでも', 'ギリギリじゃない', '？'],
          prompt: 'キワはキワでも、崖っぷちの「きわ」ではなく、布の端を折り返して縫うときの「きわ」はなんだ？',
          choices: ['縫い目の「きわ」', '瀬戸際', '際どい勝負', '限界のきわ'],
          ans: 0,
          hint: '端っこ（はしっこ）のことを「きわ」と言うこともあるよね！',
          explain: 'キワはキワでも、裁縫や端っこを表す「縫い目の『きわ』」でした！'
        },
        {
          stage: 8,
          difficultyLabel: 'Stage 8 ★★★★☆ ひらめき',
          displayNodes: ['🎯 マト', 'は', 'マトでも', '弓矢の的じゃない', '？'],
          prompt: 'マトはマトでも、矢を当てる的ではなく、話を「まとめる」の「まと」はなんだ？',
          choices: ['意見をまとめること', '射的のまと', 'ダーツのまと', '弓道のまと'],
          ans: 0,
          hint: 'バラバラの考えをひとつに「まとめる」だよ！',
          explain: 'マトはマトでも、矢を当てない「意見をまとめること」でした！'
        },
        {
          stage: 9,
          difficultyLabel: 'Stage 9 ★★★★★ ひっかけ',
          displayNodes: ['👑 ホン', 'は', 'ホンでも', '本屋さんじゃない', '？'],
          prompt: 'ホンはホンでも、ページをめくって読む本ではなく、「本物」や「本当」のホンはなんだ？',
          choices: ['「本当」のホン', 'マンガ本', '絵本', '図鑑'],
          ans: 0,
          hint: 'ウソじゃない「本当（ほんとう）」の「ホン」だよ！',
          explain: 'ホンはホンでも、ページがない「『本当』のホン」でした！'
        },
        {
          stage: 10,
          difficultyLabel: 'Stage 10 ★★★★★ ラストなぞなぞ',
          displayNodes: ['🌟 ナゾ', 'は', 'ナゾでも', '解けないナゾじゃない', '？'],
          prompt: 'ナゾはナゾでも、いま君がピコーンとひらめいて正解した「なぞ」はなんだ？',
          choices: ['なぞなぞの答え', '未確認の謎', '暗号の謎', '遺跡の謎'],
          ans: 0,
          hint: 'いま目の前で解いたばかりの「答え」そのものだよ！',
          explain: 'ナゾはナゾでも、君のひらめきで解けた「なぞなぞの答え」でした！'
        }
      ]
    };

    /**
     * Web Audio API 効果音エンジン
     */
    class SoundEffects {
      constructor() {
        this.ctx = null;
        this.muted = false;
      }

      ensureContext() {
        if (this.muted) return null;
        try {
          if (!this.ctx) {
            const AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (AudioCtx) this.ctx = new AudioCtx();
          }
          if (this.ctx && this.ctx.state === 'suspended') {
            this.ctx.resume().catch(() => {});
          }
          return this.ctx;
        } catch {
          return null;
        }
      }

      playTone(freq, duration = 0.14, type = 'sine', gainVal = 0.08, delay = 0) {
        const ctx = this.ensureContext();
        if (!ctx) return;
        try {
          const now = ctx.currentTime + delay;
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, now);
          gain.gain.setValueAtTime(0.0001, now);
          gain.gain.exponentialRampToValueAtTime(gainVal, now + 0.015);
          gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
          osc.connect(gain);
          gain.connect(ctx.destination);
          osc.start(now);
          osc.stop(now + duration + 0.02);
        } catch {
          // 音声再生エラーは無視
        }
      }

      warp() {
        this.playTone(320, 0.12, 'triangle', 0.07, 0);
        this.playTone(540, 0.16, 'sine', 0.07, 0.07);
      }

      correct() {
        this.playTone(523.25, 0.11, 'triangle', 0.09, 0);
        this.playTone(659.25, 0.11, 'triangle', 0.09, 0.08);
        this.playTone(783.99, 0.18, 'sine', 0.1, 0.16);
      }

      wrong() {
        this.playTone(230, 0.16, 'sawtooth', 0.07, 0);
        this.playTone(165, 0.22, 'sawtooth', 0.07, 0.12);
      }

      stageClear() {
        this.playTone(587.33, 0.12, 'triangle', 0.09, 0);
        this.playTone(783.99, 0.12, 'triangle', 0.09, 0.1);
        this.playTone(987.77, 0.24, 'sine', 0.1, 0.2);
      }

      gacha() {
        this.playTone(440, 0.1, 'triangle', 0.08, 0);
        this.playTone(660, 0.1, 'triangle', 0.08, 0.08);
        this.playTone(880, 0.2, 'sine', 0.09, 0.16);
      }
    }

    const sfx = new SoundEffects();

    function toggleMute() {
      sfx.muted = !sfx.muted;
      if (!sfx.muted) {
        sfx.warp();
      }
      renderTopHud();
    }

    /**
     * 背景宇宙キャンバス初期化＆アニメーション
     */
    function initSpaceCanvas() {
      const canvas = document.getElementById('space-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      if (!ctx) return;

      let width = 0;
      let height = 0;
      let stars = [];
      let shootingStar = null;
      let lastShootingSpawn = 0;

      function createStars() {
        const count = Math.min(180, Math.max(70, Math.floor((width * height) / 8500)));
        stars = Array.from({ length: count }, () => ({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 1.6 + 0.4,
          alpha: Math.random() * 0.75 + 0.2,
          twinkleSpeed: Math.random() * 0.025 + 0.005,
          phase: Math.random() * Math.PI * 2,
          driftY: Math.random() * 0.18 + 0.04
        }));
      }

      function resize() {
        width = window.innerWidth;
        height = window.innerHeight;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        createStars();
      }

      resize();
      window.addEventListener('resize', resize);

      function step(now) {
        ctx.clearRect(0, 0, width, height);

        for (const s of stars) {
          s.y += s.driftY;
          s.phase += s.twinkleSpeed;
          if (s.y > height + 4) {
            s.y = -4;
            s.x = Math.random() * width;
          }
          const a = Math.max(0.08, Math.min(0.95, s.alpha + Math.sin(s.phase) * 0.25));
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(226, 242, 255, ${a.toFixed(3)})`;
          ctx.fill();
        }

        if (!shootingStar && now - lastShootingSpawn > 4800 && Math.random() < 0.02) {
          lastShootingSpawn = now;
          shootingStar = {
            x: Math.random() * width * 0.75 + width * 0.1,
            y: Math.random() * height * 0.35 + 20,
            vx: -(Math.random() * 4 + 5),
            vy: Math.random() * 2.5 + 2.2,
            life: 0,
            maxLife: 38
          };
        }

        if (shootingStar) {
          shootingStar.x += shootingStar.vx;
          shootingStar.y += shootingStar.vy;
          shootingStar.life += 1;
          const progress = shootingStar.life / shootingStar.maxLife;
          const alpha = Math.sin(progress * Math.PI) * 0.85;

          const grad = ctx.createLinearGradient(
            shootingStar.x,
            shootingStar.y,
            shootingStar.x - shootingStar.vx * 9,
            shootingStar.y - shootingStar.vy * 9
          );
          grad.addColorStop(0, `rgba(186, 230, 253, ${alpha.toFixed(3)})`);
          grad.addColorStop(1, 'rgba(186, 230, 253, 0)');

          ctx.beginPath();
          ctx.moveTo(shootingStar.x, shootingStar.y);
          ctx.lineTo(shootingStar.x - shootingStar.vx * 9, shootingStar.y - shootingStar.vy * 9);
          ctx.strokeStyle = grad;
          ctx.lineWidth = 2;
          ctx.stroke();

          if (shootingStar.life >= shootingStar.maxLife) {
            shootingStar = null;
          }
        }

        requestAnimationFrame(step);
      }

      requestAnimationFrame(step);
    }

    /**
     * パイロット状態生成＆保存・復元
     */
    function createFreshPilotState(pilotId = 'guest', pilotName = 'ゲストパイロット') {
      const progress = {};
      for (const p of PLANETS) {
        progress[p.id] = {
          highestClearedStage: 0,
          stageCorrect: 0,
          askedStages: []
        };
      }

      return {
        pilotId,
        pilotName,
        currentView: 'map',
        selectedPlanetId: 'aquaria',
        selectedStageNumber: 1,
        shards: INITIAL_SHARDS,
        ownedParts: ['cp_n_01', 'wg_n_01', 'th_n_01', 'sc_n_01'],
        equipped: {
          cockpit: 'cp_n_01',
          wing: 'wg_n_01',
          thruster: 'th_n_01',
          scanner: 'sc_n_01'
        },
        unlockedTitles: ['title_rookie'],
        equippedTitleId: 'title_rookie',
        friends: ['friend_sora', 'friend_mira', 'friend_ren'],
        currentGroupId: null,
        progress,
        stats: {
          totalCorrect: 0,
          totalWrong: 0,
          streak: 0,
          bestStreak: 0
        },
        logs: [
          {
            time: getNowTimeStr(),
            tone: 'info',
            text: `${pilotName} がコックピットに着任。全6星×10段階の謎解き攻略を開始！`
          }
        ]
      };
    }

    function getNowTimeStr() {
      const now = new Date();
      const hh = String(now.getHours()).padStart(2, '0');
      const mm = String(now.getMinutes()).padStart(2, '0');
      const ss = String(now.getSeconds()).padStart(2, '0');
      return `${hh}:${mm}:${ss}`;
    }

    /**
     * 厨二病テイストの神獣SVGアート生成（6体それぞれ異なる専用シルエット・翼・魔導陣）
     */
    function renderGuardianSvg(planetId, sizeClass = 'w-24 h-24') {
      const themes = {
        aquaria: {
          glow: '#22d3ee',
          core: '#0284c7',
          accent: '#a5f3fc',
          dark: '#081b2e',
          rune: '#38bdf8'
        },
        pyros: {
          glow: '#fb7185',
          core: '#ea580c',
          accent: '#fde047',
          dark: '#2a0912',
          rune: '#f97316'
        },
        crystalia: {
          glow: '#e879f9',
          core: '#7c3aed',
          accent: '#f5d0fe',
          dark: '#1b092e',
          rune: '#c084fc'
        },
        chronos: {
          glow: '#fbbf24',
          core: '#d97706',
          accent: '#fef08a',
          dark: '#291a05',
          rune: '#f59e0b'
        },
        nebularia: {
          glow: '#818cf8',
          core: '#4f46e5',
          accent: '#c7d2fe',
          dark: '#0e102e',
          rune: '#6366f1'
        },
        zenith: {
          glow: '#f472b6',
          core: '#9333ea',
          accent: '#fde047',
          dark: '#1c0929',
          rune: '#e879f9'
        }
      };
      const t = themes[planetId] || themes.aquaria;
      const auraId = `aura_${planetId}`;
      const gradId = `grad_${planetId}`;

      const beastDesigns = {
        // 1. アクアリア星：アビス・リヴァイアサン（うねる深淵の海竜＋水霊のヒレ）
        aquaria: `
          <g class="aura-spin" opacity="0.78">
            <circle cx="60" cy="60" r="48" fill="none" stroke="${t.glow}" stroke-width="1.4" stroke-dasharray="6 4" />
            <circle cx="60" cy="60" r="41" fill="none" stroke="${t.accent}" stroke-width="0.9" stroke-dasharray="2 4" />
          </g>
          <!-- 水流の左右ヒレ翼 -->
          <path d="M46 44 Q16 32 14 54 Q30 56 44 62 Z" fill="${t.glow}" fill-opacity="0.75" stroke="${t.accent}" stroke-width="1.2" />
          <path d="M74 44 Q104 32 106 54 Q90 56 76 62 Z" fill="${t.glow}" fill-opacity="0.75" stroke="${t.accent}" stroke-width="1.2" />
          <path d="M44 66 Q18 72 22 90 Q36 82 48 78 Z" fill="${t.core}" fill-opacity="0.85" />
          <path d="M76 66 Q102 72 98 90 Q84 82 72 78 Z" fill="${t.core}" fill-opacity="0.85" />
          <!-- うねる海竜の胴体と尾 -->
          <path d="M56 20 Q72 28 66 44 Q50 58 68 74 Q76 86 58 100 Q46 90 54 76 Q38 60 54 42 Q46 30 56 20 Z" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.6" />
          <!-- 竜頭と水角 -->
          <polygon points="56,10 62,22 50,22" fill="${t.accent}" />
          <path d="M50 20 L38 12 L46 25 Z" fill="${t.glow}" />
          <path d="M62 20 L74 12 L66 25 Z" fill="${t.glow}" />
          <!-- 蒼い竜眼と水玉オーブ -->
          <circle cx="53" cy="27" r="2.2" fill="${t.accent}" />
          <circle cx="60" cy="27" r="2.2" fill="${t.accent}" />
          <circle cx="60" cy="58" r="6" fill="${t.glow}" stroke="#ffffff" stroke-width="1.2" />
        `,

        // 2. パイロス星：イフリート・ゼノス（剛腕と巨大な双角を持つ劫火の獣王）
        pyros: `
          <g class="aura-spin" opacity="0.82">
            <polygon points="60,10 104,84 16,84" fill="none" stroke="${t.glow}" stroke-width="1.5" />
            <circle cx="60" cy="60" r="47" fill="none" stroke="${t.accent}" stroke-width="1.2" stroke-dasharray="3 3" />
          </g>
          <!-- 炎のたてがみ・肩アーマー -->
          <path d="M42 40 L12 28 L26 52 L14 66 L42 62 Z" fill="${t.core}" fill-opacity="0.88" stroke="${t.accent}" stroke-width="1.3" />
          <path d="M78 40 L108 28 L94 52 L106 66 L78 62 Z" fill="${t.core}" fill-opacity="0.88" stroke="${t.accent}" stroke-width="1.3" />
          <!-- 重厚な獣王ボディ -->
          <polygon points="60,26 82,44 76,88 60,98 44,88 38,44" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.8" />
          <!-- 巨大な双角（バッファロー／悪魔角） -->
          <path d="M46 32 Q24 22 26 8 Q36 18 50 26 Z" fill="${t.accent}" stroke="${t.glow}" stroke-width="1.2" />
          <path d="M74 32 Q96 22 94 8 Q84 18 70 26 Z" fill="${t.accent}" stroke="${t.glow}" stroke-width="1.2" />
          <!-- 鋭い眼光と胸の灼熱コア -->
          <polygon points="48,38 57,42 49,44" fill="${t.accent}" />
          <polygon points="72,38 63,42 71,44" fill="${t.accent}" />
          <polygon points="60,52 70,64 60,76 50,64" fill="${t.glow}" stroke="${t.accent}" stroke-width="1.5" />
        `,

        // 3. クリスタリア星：ファントム・ヴァルキリー（6枚の結晶翼を持つ万華鏡の星霊獣）
        crystalia: `
          <g class="aura-spin" opacity="0.85">
            <rect x="26" y="26" width="68" height="68" fill="none" stroke="${t.accent}" stroke-width="1.2" />
            <rect x="26" y="26" width="68" height="68" transform="rotate(45 60 60)" fill="none" stroke="${t.glow}" stroke-width="1.2" />
          </g>
          <!-- 6枚の結晶プリズム翼 -->
          <polygon points="46,42 12,18 34,48" fill="${t.accent}" fill-opacity="0.85" />
          <polygon points="74,42 108,18 86,48" fill="${t.accent}" fill-opacity="0.85" />
          <polygon points="44,56 8,54 34,64" fill="${t.glow}" fill-opacity="0.82" />
          <polygon points="76,56 112,54 86,64" fill="${t.glow}" fill-opacity="0.82" />
          <polygon points="46,68 18,86 42,78" fill="${t.core}" fill-opacity="0.85" />
          <polygon points="74,68 102,86 78,78" fill="${t.core}" fill-opacity="0.85" />
          <!-- スリムな星霊シルエット＆ティアラ -->
          <polygon points="60,16 70,42 66,94 60,102 54,94 50,42" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.3" />
          <polygon points="60,8 65,20 60,17 55,20" fill="${t.accent}" />
          <polygon points="60,48 68,60 60,72 52,60" fill="${t.accent}" stroke="#ffffff" stroke-width="1.2" />
          <circle cx="55" cy="34" r="1.8" fill="${t.accent}" />
          <circle cx="65" cy="34" r="1.8" fill="${t.accent}" />
        `,

        // 4. クロノス星：クロノス・ケルベロス（三つ首の冥界番犬＋刻限の歯車リング）
        chronos: `
          <g class="aura-spin" opacity="0.85">
            <circle cx="60" cy="60" r="48" fill="none" stroke="${t.accent}" stroke-width="1.6" stroke-dasharray="8 4" />
            <line x1="60" y1="12" x2="60" y2="22" stroke="${t.accent}" stroke-width="2" />
            <line x1="60" y1="98" x2="60" y2="108" stroke="${t.accent}" stroke-width="2" />
            <line x1="12" y1="60" x2="22" y2="60" stroke="${t.accent}" stroke-width="2" />
            <line x1="98" y1="60" x2="108" y2="60" stroke="${t.accent}" stroke-width="2" />
          </g>
          <!-- 冥界の胴体 -->
          <polygon points="60,36 80,54 74,92 46,92 40,54" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.5" />
          <!-- 左の犬頭 -->
          <polygon points="34,26 44,36 42,52 28,48 26,34" fill="${t.dark}" stroke="${t.glow}" stroke-width="2" />
          <polygon points="28,26 32,16 36,27" fill="${t.accent}" />
          <circle cx="33" cy="37" r="1.8" fill="${t.accent}" />
          <!-- 右の犬頭 -->
          <polygon points="86,26 76,36 78,52 92,48 94,34" fill="${t.dark}" stroke="${t.glow}" stroke-width="2" />
          <polygon points="92,26 88,16 84,27" fill="${t.accent}" />
          <circle cx="87" cy="37" r="1.8" fill="${t.accent}" />
          <!-- 中央の主頭 -->
          <polygon points="60,16 72,30 68,48 52,48 48,30" fill="${t.dark}" stroke="${t.accent}" stroke-width="2.3" />
          <polygon points="52,20 55,10 59,18" fill="${t.accent}" />
          <polygon points="68,20 65,10 61,18" fill="${t.accent}" />
          <circle cx="56" cy="31" r="2" fill="${t.accent}" />
          <circle cx="64" cy="31" r="2" fill="${t.accent}" />
          <!-- 胸の砂時計／時計コア -->
          <polygon points="52,58 68,58 60,68 68,78 52,78 60,68" fill="${t.glow}" stroke="${t.accent}" stroke-width="1.2" />
        `,

        // 5. ネビュラリア星：ノクス・バハムート（巨大なコウモリ型漆黒翼竜）
        nebularia: `
          <g class="aura-spin" opacity="0.78">
            <circle cx="60" cy="60" r="49" fill="none" stroke="${t.glow}" stroke-width="1.3" stroke-dasharray="3 5" />
            <polygon points="60,14 98,80 22,80" fill="none" stroke="${t.accent}" stroke-width="1.1" />
          </g>
          <!-- 巨大な悪魔翼（左右に大きく広がるコウモリ翼） -->
          <path d="M48 46 L8 20 L16 48 L26 44 L24 64 L38 56 L46 68 Z" fill="${t.core}" fill-opacity="0.88" stroke="${t.accent}" stroke-width="1.4" />
          <path d="M72 46 L112 20 L104 48 L94 44 L96 64 L82 56 L74 68 Z" fill="${t.core}" fill-opacity="0.88" stroke="${t.accent}" stroke-width="1.4" />
          <!-- 翼竜の鋭い体躯と尻尾 -->
          <polygon points="60,20 71,44 66,84 60,102 54,84 49,44" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.5" />
          <!-- 竜角 -->
          <path d="M53 24 L42 10 L57 20 Z" fill="${t.accent}" />
          <path d="M67 24 L78 10 L63 20 Z" fill="${t.accent}" />
          <!-- 星雲の魔眼と胸コア -->
          <path d="M51 34 L58 37 L52 39 Z" fill="${t.accent}" />
          <path d="M69 34 L62 37 L68 39 Z" fill="${t.accent}" />
          <circle cx="60" cy="60" r="7.5" fill="${t.dark}" stroke="${t.accent}" stroke-width="2" />
          <circle cx="60" cy="60" r="3.5" fill="${t.glow}" />
        `,

        // 6. ゼニス星：アストラル・カオス（太陽光輪・王冠・八芒星コアを持つ最上位神獣）
        zenith: `
          <g class="aura-spin" opacity="0.9">
            <circle cx="60" cy="60" r="50" fill="none" stroke="${t.accent}" stroke-width="1.6" stroke-dasharray="5 3" />
            <polygon points="60,10 103,85 17,85" fill="none" stroke="${t.glow}" stroke-width="1.4" />
            <polygon points="60,110 103,35 17,35" fill="none" stroke="${t.accent}" stroke-width="1.4" />
          </g>
          <!-- 神聖な4枚の光翼 -->
          <path d="M46 42 L10 14 L32 48 Z" fill="${t.accent}" fill-opacity="0.9" />
          <path d="M74 42 L110 14 L88 48 Z" fill="${t.accent}" fill-opacity="0.9" />
          <path d="M44 62 L10 82 L36 74 Z" fill="${t.glow}" fill-opacity="0.88" />
          <path d="M76 62 L110 82 L84 74 Z" fill="${t.glow}" fill-opacity="0.88" />
          <!-- 皇帝の体躯 -->
          <polygon points="60,22 78,44 72,90 60,102 48,90 42,44" fill="${t.dark}" stroke="url(#${gradId})" stroke-width="2.7" />
          <!-- 三つ峰の星界王冠 -->
          <polygon points="60,6 64,21 56,21" fill="${t.accent}" />
          <polygon points="44,14 52,24 46,27" fill="${t.accent}" />
          <polygon points="76,14 68,24 74,27" fill="${t.accent}" />
          <!-- 八芒星のアストラルコア -->
          <polygon points="60,50 65,60 75,62 65,66 60,76 55,66 45,62 55,60" fill="${t.accent}" stroke="#ffffff" stroke-width="1.1" />
          <path d="M48 39 L57 42 L49 44 Z" fill="${t.accent}" />
          <path d="M72 39 L63 42 L71 44 Z" fill="${t.accent}" />
        `
      };

      const beastLayer = beastDesigns[planetId] || beastDesigns.aquaria;

      return `
        <svg viewBox="0 0 120 120" class="${sizeClass} select-none overflow-visible" role="img" aria-label="守護神獣">
          <defs>
            <radialGradient id="${auraId}" cx="50%" cy="50%" r="52%">
              <stop offset="0%" stop-color="${t.glow}" stop-opacity="0.48" />
              <stop offset="65%" stop-color="${t.core}" stop-opacity="0.16" />
              <stop offset="100%" stop-color="${t.glow}" stop-opacity="0" />
            </radialGradient>
            <linearGradient id="${gradId}" x1="15%" y1="10%" x2="85%" y2="95%">
              <stop offset="0%" stop-color="${t.accent}" />
              <stop offset="45%" stop-color="${t.glow}" />
              <stop offset="100%" stop-color="${t.dark}" />
            </linearGradient>
          </defs>

          <!-- 背景魔導オーラ -->
          <circle cx="60" cy="60" r="56" fill="url(#${auraId})" />

          <!-- 各星固有の神獣シルエット＆魔法陣 -->
          ${beastLayer}

          <!-- 浮遊する禁忌の紋章リング（足元） -->
          <ellipse cx="60" cy="103" rx="24" ry="5.5" fill="none" stroke="${t.accent}" stroke-width="1.3" stroke-dasharray="4 3" />
        </svg>
      `;
    }

    /**
     * 装備パーツ（コクピット・ウイング・スラスター・スキャナ）を反映した宇宙船SVG描画
     */
    function renderShipSvg() {
      const cp = SHIP_PARTS.find((p) => p.id === state.equipped.cockpit);
      const wg = SHIP_PARTS.find((p) => p.id === state.equipped.wing);
      const th = SHIP_PARTS.find((p) => p.id === state.equipped.thruster);
      const sc = SHIP_PARTS.find((p) => p.id === state.equipped.scanner);

      const getRarityColor = (part, fallback) => {
        if (!part) return fallback;
        if (part.rarity === 'SSR') return '#fbbf24';
        if (part.rarity === 'SR') return '#c084fc';
        if (part.rarity === 'R') return '#22d3ee';
        return '#94a3b8';
      };

      const cpColor = getRarityColor(cp, '#64748b');
      const wgColor = getRarityColor(wg, '#475569');
      const thColor = getRarityColor(th, '#38bdf8');
      const scColor = getRarityColor(sc, '#22d3ee');

      return `
        <svg viewBox="0 0 180 120" class="w-44 h-28 ship-float select-none overflow-visible" role="img" aria-label="宇宙船機体プレビュー">
          <!-- スラスター噴射 -->
          ${
            th
              ? `
            <polygon points="48,54 18,48 26,60 18,72 48,66" fill="${thColor}" fill-opacity="0.85" />
            <polygon points="48,57 28,60 48,63" fill="#ffffff" fill-opacity="0.9" />
          `
              : ''
          }

          <!-- ウイング -->
          ${
            wg
              ? `
            <path d="M84 56 L46 20 L62 56 Z" fill="${wgColor}" fill-opacity="0.45" stroke="${wgColor}" stroke-width="2" />
            <path d="M84 64 L46 100 L62 64 Z" fill="${wgColor}" fill-opacity="0.45" stroke="${wgColor}" stroke-width="2" />
          `
              : `
            <path d="M84 56 L58 34 L68 56 Z" fill="#1e293b" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 2" />
            <path d="M84 64 L58 86 L68 64 Z" fill="#1e293b" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 2" />
          `
          }

          <!-- 機体メインハル -->
          <path
            d="M46 52 L92 46 L146 60 L92 74 L46 68 Z"
            fill="#0f172a"
            stroke="#e2e8f0"
            stroke-width="2"
          />

          <!-- スラスターノズル -->
          <rect x="44" y="51" width="10" height="18" rx="2" fill="#1e293b" stroke="${thColor}" stroke-width="2" />

          <!-- コクピット -->
          ${
            cp
              ? `
            <ellipse cx="104" cy="60" rx="18" ry="8" fill="${cpColor}" fill-opacity="0.75" stroke="#ffffff" stroke-width="1.4" />
          `
              : `
            <ellipse cx="104" cy="60" rx="16" ry="7" fill="#1e293b" stroke="#475569" stroke-width="1.5" stroke-dasharray="3 2" />
          `
          }

          <!-- スキャナ -->
          ${
            sc
              ? `
            <line x1="122" y1="53" x2="138" y2="42" stroke="${scColor}" stroke-width="2.2" />
            <circle cx="139" cy="41" r="4" fill="${scColor}" />
          `
              : `
            <line x1="122" y1="53" x2="132" y2="46" stroke="#475569" stroke-width="1.5" stroke-dasharray="2 2" />
          `
          }
        </svg>
      `;
    }

    function normalizePilotState(raw, pilotId, pilotName) {
      const base = createFreshPilotState(pilotId, pilotName);
      if (!raw || typeof raw !== 'object') return base;

      const validViews = ['home', 'map', 'explore', 'gacha', 'dex'];
      const currentView = validViews.includes(raw.currentView) ? raw.currentView : 'home';
      const selectedPlanetId = PLANETS.some((p) => p.id === raw.selectedPlanetId)
        ? raw.selectedPlanetId
        : 'aquaria';
      const selectedStageNumber = Math.min(
        STAGES_PER_PLANET,
        Math.max(1, Number(raw.selectedStageNumber) || 1)
      );

      const progress = {};
      for (const p of PLANETS) {
        const pRaw = raw.progress && raw.progress[p.id] ? raw.progress[p.id] : {};
        progress[p.id] = {
          highestClearedStage: Math.min(
            STAGES_PER_PLANET,
            Math.max(0, Number(pRaw.highestClearedStage) || 0)
          ),
          stageCorrect: Math.max(0, Number(pRaw.stageCorrect) || 0),
          askedStages: Array.isArray(pRaw.askedStages)
            ? Array.from(
                new Set(
                  pRaw.askedStages
                    .map((n) => Number(n))
                    .filter((n) => Number.isInteger(n) && n >= 1 && n <= STAGES_PER_PLANET)
                )
              )
            : []
        };
      }

      const validPartIds = new Set(SHIP_PARTS.map((part) => part.id));
      const ownedSet = new Set(
        Array.isArray(raw.ownedParts)
          ? raw.ownedParts.filter((id) => validPartIds.has(id))
          : ['cp_n_01', 'wg_n_01', 'th_n_01', 'sc_n_01']
      );
      ownedSet.add('cp_n_01');

      const validTitleIds = new Set(TITLES.map((t) => t.id));
      const titleSet = new Set(
        Array.isArray(raw.unlockedTitles)
          ? raw.unlockedTitles.filter((id) => validTitleIds.has(id))
          : ['title_rookie']
      );
      titleSet.add('title_rookie');

      const equippedTitleId =
        raw.equippedTitleId && titleSet.has(raw.equippedTitleId)
          ? raw.equippedTitleId
          : 'title_rookie';

      const friends = Array.isArray(raw.friends)
        ? Array.from(new Set(raw.friends.map((id) => String(id).trim()).filter(Boolean)))
        : ['friend_sora', 'friend_mira', 'friend_ren'];

      const equipped = {
        cockpit: 'cp_n_01',
        wing: null,
        thruster: null,
        scanner: null
      };
      if (raw.equipped && typeof raw.equipped === 'object') {
        for (const slotKey of Object.keys(SLOTS)) {
          const partId = raw.equipped[slotKey];
          if (partId && validPartIds.has(partId) && ownedSet.has(partId)) {
            const partObj = SHIP_PARTS.find((sp) => sp.id === partId);
            if (partObj && partObj.slot === slotKey) {
              equipped[slotKey] = partId;
            }
          }
        }
      }

      const stats = raw.stats && typeof raw.stats === 'object' ? raw.stats : {};
      const logs = Array.isArray(raw.logs) && raw.logs.length > 0 ? raw.logs.slice(-40) : base.logs;

      return {
        pilotId,
        pilotName: (raw.pilotName || pilotName || base.pilotName).trim() || base.pilotName,
        currentView,
        selectedPlanetId,
        selectedStageNumber,
        shards: Math.max(0, Number(raw.shards) ?? INITIAL_SHARDS),
        ownedParts: Array.from(ownedSet),
        equipped,
        unlockedTitles: Array.from(titleSet),
        equippedTitleId,
        friends,
        currentGroupId: typeof raw.currentGroupId === 'string' && raw.currentGroupId ? raw.currentGroupId : null,
        progress,
        stats: {
          totalCorrect: Math.max(0, Number(stats.totalCorrect) || 0),
          totalWrong: Math.max(0, Number(stats.totalWrong) || 0),
          streak: Math.max(0, Number(stats.streak) || 0),
          bestStreak: Math.max(0, Number(stats.bestStreak) || 0)
        },
        logs
      };
    }

    function loadPilotRegistry() {
      try {
        const raw = localStorage.getItem(STORAGE_REGISTRY_KEY);
        if (!raw) return {};
        const parsed = JSON.parse(raw);
        return parsed && typeof parsed === 'object' ? parsed : {};
      } catch {
        return {};
      }
    }

    function savePilotRegistry(registry) {
      try {
        localStorage.setItem(STORAGE_REGISTRY_KEY, JSON.stringify(registry));
      } catch {
        // ストレージ容量超過時は無視
      }
    }

    /**
     * 初期状態ロード＆コックピット共通ヘルパー関数群
     */
    function loadInitialState() {
      const registry = loadPilotRegistry();
      let savedPilotId = 'guest';
      try {
        const rawCurrent = localStorage.getItem(STORAGE_CURRENT_PILOT_KEY);
        if (rawCurrent) {
          const parsed = JSON.parse(rawCurrent);
          if (typeof parsed === 'string' && parsed) savedPilotId = parsed;
          else if (parsed && typeof parsed === 'object' && parsed.pilotId) {
            savedPilotId = parsed.pilotId;
          }
        }
      } catch {
        savedPilotId = 'guest';
      }

      if (savedPilotId === 'guest' && !registry.guest) {
        registry.guest = createFreshPilotState('guest', 'ゲストパイロット');
        savePilotRegistry(registry);
      }

      const rawPilot = registry[savedPilotId];
      if (rawPilot) {
        return normalizePilotState(
          rawPilot,
          savedPilotId,
          rawPilot.pilotName || (savedPilotId === 'guest' ? 'ゲストパイロット' : savedPilotId)
        );
      }
      return createFreshPilotState('guest', 'ゲストパイロット');
    }

    let state = loadInitialState();
    let currentQuestion = null;
    let isAnswered = false;
    let selectedChoiceIndex = null;
    let showHint = false;
    let eliminatedChoices = [];
    let guardianAnimClass = 'guardian-idle';
    let lastGachaResults = [];
    let modalType = null;

    function shuffleQuestionChoices(rawQuestion) {
      if (!rawQuestion || !Array.isArray(rawQuestion.choices)) return rawQuestion;
      const indexed = rawQuestion.choices.map((text, origIdx) => ({
        text,
        isCorrect: origIdx === rawQuestion.ans
      }));
      for (let i = indexed.length - 1; i > 0; i -= 1) {
        const j = Math.floor(Math.random() * (i + 1));
        const tmp = indexed[i];
        indexed[i] = indexed[j];
        indexed[j] = tmp;
      }
      const nextAns = indexed.findIndex((item) => item.isCorrect);
      return {
        ...rawQuestion,
        choices: indexed.map((item) => item.text),
        ans: nextAns >= 0 ? nextAns : 0
      };
    }

    function persistState() {
      try {
        localStorage.setItem(STORAGE_CURRENT_PILOT_KEY, JSON.stringify(state.pilotId));
        const registry = loadPilotRegistry();
        registry[state.pilotId] = state;
        savePilotRegistry(registry);
      } catch {
        // ストレージ容量超過時は無視
      }
    }

    function appendLog(text, tone = 'info') {
      if (!Array.isArray(state.logs)) state.logs = [];
      state.logs.push({
        time: getNowTimeStr(),
        tone,
        text
      });
      if (state.logs.length > 40) {
        state.logs = state.logs.slice(-40);
      }
    }

    function setBanner(message, tag = 'INFO') {
      const msgEl = document.getElementById('status-message');
      const tagEl = document.getElementById('status-tag');
      if (msgEl) msgEl.textContent = message;
      if (tagEl) tagEl.textContent = tag;
    }

    function getTotalClearedStages() {
      return PLANETS.reduce(
        (sum, p) => sum + (state.progress?.[p.id]?.highestClearedStage || 0),
        0
      );
    }

    function getCompletedPlanetsCount() {
      return PLANETS.filter(
        (p) => (state.progress?.[p.id]?.highestClearedStage || 0) >= STAGES_PER_PLANET
      ).length;
    }

    function getEquippedShardBonus() {
      return Object.values(SLOTS).reduce((sum, slot) => {
        const partId = state.equipped?.[slot.key];
        const part = partId ? SHIP_PARTS.find((p) => p.id === partId) : null;
        return sum + (part?.bonus?.shardBonus || 0);
      }, 0);
    }

    function getRequiredCorrectForStage(_stageNumber) {
      return 1;
    }

    function isStageUnlocked(planetId, stageNumber) {
      const s = Number(stageNumber) || 1;
      if (s <= 1) return true;
      const highest = state.progress?.[planetId]?.highestClearedStage || 0;
      return s <= highest + 1;
    }

    function getEquippedTitle() {
      return TITLES.find((t) => t.id === state.equippedTitleId) || TITLES[0];
    }

    function unlockTitle(titleId, autoEquip = false) {
      if (!TITLES.some((t) => t.id === titleId)) return false;
      if (!Array.isArray(state.unlockedTitles)) state.unlockedTitles = ['title_rookie'];
      if (state.unlockedTitles.includes(titleId)) return false;

      state.unlockedTitles.push(titleId);
      const titleObj = TITLES.find((t) => t.id === titleId);
      if (titleObj) {
        appendLog(`🏅 新しい称号「${titleObj.name}」を獲得しました！`, 'success');
      }
      if (autoEquip) {
        state.equippedTitleId = titleId;
      }
      return true;
    }

    function checkAndUnlockTitles() {
      const newlyUnlocked = [];
      for (const planet of PLANETS) {
        const cleared = state.progress?.[planet.id]?.highestClearedStage || 0;
        const titleId = PLANET_TITLE_MAP[planet.id];
        if (cleared >= STAGES_PER_PLANET && titleId) {
          if (unlockTitle(titleId, true)) {
            newlyUnlocked.push(titleId);
          }
        }
      }

      if ((state.stats?.bestStreak || 0) >= 5) {
        if (unlockTitle('title_streak_5', false)) {
          newlyUnlocked.push('title_streak_5');
        }
      }

      const hasSsr = Array.isArray(state.ownedParts) &&
        state.ownedParts.some((id) => {
          const part = SHIP_PARTS.find((p) => p.id === id);
          return part && part.rarity === 'SSR';
        });
      if (hasSsr) {
        if (unlockTitle('title_ssr_pilot', false)) {
          newlyUnlocked.push('title_ssr_pilot');
        }
      }

      return newlyUnlocked;
    }

    function equipTitle(titleId) {
      if (!state.unlockedTitles.includes(titleId)) return;
      state.equippedTitleId = titleId;
      const titleObj = getEquippedTitle();
      sfx.warp();
      appendLog(`🏅 称号を「${titleObj.name}」に変更しました。`, 'info');
      setBanner(`🏅 称号を「${titleObj.name}」に装備しました！`, 'TITLE');
      syncCurrentPilotInGroups();
      persistState();
      renderAll();
    }

    function getTodayKey() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function getDailyQuestions() {
      const todayKey = getTodayKey();
      const seedNum = todayKey.split('').reduce((acc, ch) => acc + ch.charCodeAt(0), 0);
      const allQs = Object.entries(RIDDLE_BANK).flatMap(([planetId, list]) => {
        const pObj = PLANETS.find((p) => p.id === planetId);
        return list.map((q) => ({
          ...q,
          planetId,
          planetName: pObj ? pObj.name : planetId
        }));
      });
      const picked = [];
      for (let i = 0; i < 3; i += 1) {
        const idx = (seedNum * 7 + i * 19) % allQs.length;
        picked.push(allQs[idx]);
      }
      return picked;
    }

    function ensureDailyState() {
      const todayKey = getTodayKey();
      if (!state.daily || state.daily.dateKey !== todayKey) {
        state.daily = {
          dateKey: todayKey,
          index: 0,
          correctCount: 0,
          answeredCount: 0,
          claimed: false
        };
      }
      return state.daily;
    }

    function getSparkGauge() {
      return Math.min(100, Math.max(0, Number(state.stats?.spark || 0)));
    }

    function getEquippedSetBonus() {
      const slotKeys = Object.keys(SLOTS);
      const equippedParts = slotKeys
        .map((k) => SHIP_PARTS.find((p) => p.id === state.equipped?.[k]))
        .filter(Boolean);
      if (equippedParts.length < 4) {
        return { label: 'セット効果なし', extraShards: 0, sparkBoost: 0 };
      }
      const rarities = equippedParts.map((p) => p.rarity);
      if (rarities.every((r) => r === 'SSR')) {
        return { label: '🌟 黄金光翼フルセット（+6✦ / スパーク+25%）', extraShards: 6, sparkBoost: 25 };
      }
      if (rarities.every((r) => r === 'SR' || r === 'SSR')) {
        return { label: '🔮 星霊上位セット（+3✦ / スパーク+15%）', extraShards: 3, sparkBoost: 15 };
      }
      if (new Set(rarities).size === 1) {
        return { label: `✨ ${rarities[0]}統一セット（+2✦ / スパーク+10%）`, extraShards: 2, sparkBoost: 10 };
      }
      return { label: '🚀 4部位カスタム完成（+1✦）', extraShards: 1, sparkBoost: 5 };
    }

    function useFiftyFiftySupport() {
      if (isAnswered || !currentQuestion) return;
      if (eliminatedChoices.length > 0) {
        setBanner('すでに2択絞り込みを発動しています！', '50/50');
        return;
      }
      const cost = FIFTY_FIFTY_COST;
      if (state.shards < cost) {
        sfx.wrong();
        setBanner(`50/50サポートには星のかけらが ${cost} ✦ 必要です。`, 'NO SHARDS');
        return;
      }
      state.shards -= cost;
      const wrongIndices = currentQuestion.choices
        .map((_, i) => i)
        .filter((i) => i !== currentQuestion.ans);
      wrongIndices.sort(() => Math.random() - 0.5);
      eliminatedChoices = wrongIndices.slice(0, 2);
      showHint = true;
      sfx.warp();
      appendLog(`🎯 50/50サポートを発動（-${cost} ✦）：誤答2つを消去しました！`, 'info');
      setBanner('🎯 50/50発動！誤答2つを消去＆ヒントを表示しました！', '50/50');
      persistState();
      renderAll();
    }

    function navigateTo(viewName) {
      const validViews = ['home', 'map', 'explore', 'gacha', 'dex'];
      if (!validViews.includes(viewName)) return;
      state.currentView = viewName;
      if (viewName === 'explore') {
        prepareQuestionForStage(state.selectedPlanetId, state.selectedStageNumber);
      }
      sfx.warp();
      persistState();
      renderAll();
    }

    function nextStageOrQuestion() {
      const planet = PLANETS.find((p) => p.id === state.selectedPlanetId) || PLANETS[0];
      const pProg = state.progress[planet.id] || {
        highestClearedStage: 0,
        stageCorrect: 0,
        askedStages: []
      };
      const reqCorrect = getRequiredCorrectForStage(state.selectedStageNumber);

      guardianAnimClass = 'guardian-idle';
      beamAnimClass = '';

      if (pProg.stageCorrect >= reqCorrect && state.selectedStageNumber < STAGES_PER_PLANET) {
        state.selectedStageNumber += 1;
        pProg.stageCorrect = 0;
        setBanner(`${planet.name} Stage ${state.selectedStageNumber} の謎解きに挑戦！`, 'NEXT STAGE');
      } else if (pProg.stageCorrect >= reqCorrect) {
        pProg.stageCorrect = 0;
        setBanner(`${planet.name} Stage ${state.selectedStageNumber} に再挑戦！`, 'EXPLORE');
      }

      prepareQuestionForStage(planet.id, state.selectedStageNumber);
      sfx.warp();
      persistState();
      renderAll();
    }

    /**
     * フレンド制度＆友達成績管理
     */
    function createDefaultFriendDirectory(pilotState) {
      const me = getPilotSummarySnapshot(pilotState);
      return {
        [me.pilotId]: {
          ...me,
          bestStreak: pilotState.stats?.bestStreak || 0,
          streak: pilotState.stats?.streak || 0,
          totalWrong: pilotState.stats?.totalWrong || 0,
          favoritePlanet: 'アクアリア星'
        },
        friend_sora: {
          pilotId: 'friend_sora',
          pilotName: 'ソラ',
          titleName: '深淵のひらめき使い',
          clearedStages: 14,
          totalCorrect: 18,
          totalWrong: 2,
          streak: 4,
          bestStreak: 7,
          shards: 95,
          favoritePlanet: 'アクアリア星',
          updatedAt: Date.now()
        },
        friend_mira: {
          pilotId: 'friend_mira',
          pilotName: 'ミラ',
          titleName: '万華鏡の星霊導師',
          clearedStages: 24,
          totalCorrect: 28,
          totalWrong: 3,
          streak: 6,
          bestStreak: 9,
          shards: 140,
          favoritePlanet: 'クリスタリア星',
          updatedAt: Date.now()
        },
        friend_ren: {
          pilotId: 'friend_ren',
          pilotName: 'レン',
          titleName: '紅蓮の閃き王',
          clearedStages: 10,
          totalCorrect: 12,
          totalWrong: 2,
          streak: 2,
          bestStreak: 5,
          shards: 70,
          favoritePlanet: 'パイロス星',
          updatedAt: Date.now()
        },
        friend_kaito: {
          pilotId: 'friend_kaito',
          pilotName: 'カイト',
          titleName: '刻限を解き明かす者',
          clearedStages: 18,
          totalCorrect: 21,
          totalWrong: 4,
          streak: 3,
          bestStreak: 6,
          shards: 110,
          favoritePlanet: 'クロノス星',
          updatedAt: Date.now()
        }
      };
    }

    function loadFriendDirectory() {
      try {
        const raw = localStorage.getItem(STORAGE_FRIENDS_KEY);
        const defaults = createDefaultFriendDirectory(state);
        if (!raw) {
          saveFriendDirectory(defaults);
          return defaults;
        }
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed !== 'object') {
          saveFriendDirectory(defaults);
          return defaults;
        }
        return { ...defaults, ...parsed };
      } catch {
        return createDefaultFriendDirectory(state);
      }
    }

    function saveFriendDirectory(directory) {
      try {
        localStorage.setItem(STORAGE_FRIENDS_KEY, JSON.stringify(directory));
      } catch {
        // 無視
      }
    }

    function syncMyFriendRecord() {
      const dir = loadFriendDirectory();
      const snap = getPilotSummarySnapshot(state);
      const favPlanet =
        PLANETS.find((p) => p.id === state.selectedPlanetId)?.name || 'アクアリア星';
      dir[state.pilotId] = {
        ...snap,
        bestStreak: state.stats?.bestStreak || 0,
        streak: state.stats?.streak || 0,
        totalWrong: state.stats?.totalWrong || 0,
        favoritePlanet: favPlanet
      };
      saveFriendDirectory(dir);
      return dir;
    }

    function getFriendRecords() {
      const dir = syncMyFriendRecord();
      const friendIds = Array.isArray(state.friends) ? state.friends : [];
      return friendIds
        .map((id) => {
          if (dir[id]) return dir[id];
          const reg = loadPilotRegistry();
          if (reg[id]) {
            const snap = getPilotSummarySnapshot(reg[id]);
            return {
              ...snap,
              bestStreak: reg[id].stats?.bestStreak || 0,
              streak: reg[id].stats?.streak || 0,
              totalWrong: reg[id].stats?.totalWrong || 0,
              favoritePlanet: 'アクアリア星'
            };
          }
          return null;
        })
        .filter(Boolean);
    }

    function calcAccuracyRate(rec) {
      const correct = Number(rec?.totalCorrect || 0);
      const wrong = Number(rec?.totalWrong || 0);
      const total = correct + wrong;
      if (total <= 0) return 100;
      return Math.round((correct / total) * 100);
    }

    function handleAddFriendSubmit(event) {
      event.preventDefault();
      const nameInput = document.getElementById('add-friend-name');
      const idInput = document.getElementById('add-friend-id');
      const rawName = (nameInput ? nameInput.value : '').trim();
      if (!rawName) return;

      const rawId = (idInput ? idInput.value : '').trim();
      const friendId = rawId
        ? sanitizePilotId(rawId, rawName)
        : `friend_${sanitizePilotId(rawName, 'buddy')}`;

      if (friendId === state.pilotId) {
        sfx.wrong();
        setBanner('自分自身はフレンドに追加できません。', 'FRIEND');
        return;
      }

      if (!Array.isArray(state.friends)) state.friends = [];
      if (!state.friends.includes(friendId)) {
        state.friends.push(friendId);
      }

      const dir = loadFriendDirectory();
      const reg = loadPilotRegistry();
      if (reg[friendId]) {
        const snap = getPilotSummarySnapshot(reg[friendId]);
        dir[friendId] = {
          ...snap,
          bestStreak: reg[friendId].stats?.bestStreak || 0,
          streak: reg[friendId].stats?.streak || 0,
          totalWrong: reg[friendId].stats?.totalWrong || 0,
          favoritePlanet: 'アクアリア星'
        };
      } else if (!dir[friendId]) {
        const seedCleared = Math.floor(Math.random() * 16) + 2;
        const seedCorrect = seedCleared + Math.floor(Math.random() * 4);
        dir[friendId] = {
          pilotId: friendId,
          pilotName: rawName.slice(0, 16),
          titleName: '星界の新米航行士',
          clearedStages: seedCleared,
          totalCorrect: seedCorrect,
          totalWrong: Math.floor(Math.random() * 3),
          streak: Math.floor(Math.random() * 4) + 1,
          bestStreak: Math.max(3, Math.floor(Math.random() * 6) + 2),
          shards: INITIAL_SHARDS + seedCleared * 5,
          favoritePlanet: PLANETS[Math.floor(Math.random() * PLANETS.length)].name,
          updatedAt: Date.now()
        };
      } else if (rawName) {
        dir[friendId].pilotName = rawName.slice(0, 16);
      }

      saveFriendDirectory(dir);
      appendLog(`🤝 「${dir[friendId].pilotName}」をフレンドに追加しました！`, 'success');
      setBanner(`🤝 「${dir[friendId].pilotName}」をフレンドに追加しました！`, 'FRIEND ADDED');
      persistState();
      sfx.correct();
      openGroupModal();
      renderAll();
    }

    function removeFriend(friendId) {
      if (!Array.isArray(state.friends)) return;
      const dir = loadFriendDirectory();
      const targetName = dir[friendId]?.pilotName || friendId;
      state.friends = state.friends.filter((id) => id !== friendId);
      appendLog(`フレンド「${targetName}」をリストから外しました。`, 'info');
      setBanner(`フレンド「${targetName}」をリストから外しました。`, 'FRIEND');
      persistState();
      sfx.warp();
      openGroupModal();
      renderAll();
    }

    function inviteFriendToActiveGroup(friendId) {
      const activeGroup = getActiveGroup();
      if (!activeGroup) {
        sfx.wrong();
        setBanner('先にグループを作成または参加してください！', 'GROUP');
        return;
      }
      const friendRec = getFriendRecords().find((f) => f.pilotId === friendId);
      if (!friendRec) return;

      const groups = loadGroupRegistry();
      const grp = groups[activeGroup.id];
      if (!grp) return;

      if (!Array.isArray(grp.members)) grp.members = [];
      if (grp.members.some((m) => m.pilotId === friendRec.pilotId)) {
        setBanner(`${friendRec.pilotName} はすでにグループに参加しています。`, 'GROUP');
        return;
      }

      grp.members.push({
        pilotId: friendRec.pilotId,
        pilotName: friendRec.pilotName,
        titleName: friendRec.titleName,
        clearedStages: friendRec.clearedStages,
        totalCorrect: friendRec.totalCorrect,
        shards: friendRec.shards,
        updatedAt: Date.now()
      });

      grp.cheers = Array.isArray(grp.cheers) ? grp.cheers : [];
      grp.cheers.push({
        from: state.pilotName,
        message: `フレンドの ${friendRec.pilotName} をグループに招待しました！`,
        time: getNowTimeStr()
      });

      saveGroupRegistry(groups);
      appendLog(`👥 フレンド「${friendRec.pilotName}」をグループ「${grp.name}」に招待しました！`, 'success');
      setBanner(`👥 ${friendRec.pilotName} をグループに招待しました！`, 'INVITED');
      persistState();
      sfx.stageClear();
      openGroupModal();
      renderAll();
    }

    /**
     * 友達グループ（SQUADRON）管理
     */
    function getPilotSummarySnapshot(pilotState) {
      const eqTitle = TITLES.find((t) => t.id === pilotState.equippedTitleId) || TITLES[0];
      const cleared = PLANETS.reduce(
        (sum, p) => sum + (pilotState.progress?.[p.id]?.highestClearedStage || 0),
        0
      );
      return {
        pilotId: pilotState.pilotId,
        pilotName: pilotState.pilotName,
        titleName: eqTitle.name,
        clearedStages: cleared,
        totalCorrect: pilotState.stats?.totalCorrect || 0,
        shards: pilotState.shards || 0,
        updatedAt: Date.now()
      };
    }

    function createDefaultGroupsForPilot(pilotState) {
      const me = getPilotSummarySnapshot(pilotState);
      return {
        grp_starlight: {
          id: 'grp_starlight',
          name: 'スターライト探査隊',
          code: 'STAR-01',
          leaderId: pilotState.pilotId,
          members: [
            me,
            {
              pilotId: 'friend_sora',
              pilotName: 'ソラ',
              titleName: '深淵のひらめき使い',
              clearedStages: 14,
              totalCorrect: 16,
              shards: 85,
              updatedAt: Date.now()
            },
            {
              pilotId: 'friend_mira',
              pilotName: 'ミラ',
              titleName: '万華鏡の星霊導師',
              clearedStages: 22,
              totalCorrect: 25,
              shards: 120,
              updatedAt: Date.now()
            }
          ],
          cheers: [
            { from: 'ソラ', message: '今日も謎解きガンバろう！', time: getNowTimeStr() }
          ]
        }
      };
    }

    function loadGroupRegistry() {
      try {
        const raw = localStorage.getItem(STORAGE_GROUPS_KEY);
        if (!raw) {
          const initial = createDefaultGroupsForPilot(state);
          saveGroupRegistry(initial);
          return initial;
        }
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed !== 'object') {
          const initial = createDefaultGroupsForPilot(state);
          saveGroupRegistry(initial);
          return initial;
        }
        return parsed;
      } catch {
        return createDefaultGroupsForPilot(state);
      }
    }

    function saveGroupRegistry(groups) {
      try {
        localStorage.setItem(STORAGE_GROUPS_KEY, JSON.stringify(groups));
      } catch {
        // 無視
      }
    }

    function syncCurrentPilotInGroups() {
      const groups = loadGroupRegistry();
      const snap = getPilotSummarySnapshot(state);
      let changed = false;

      for (const grp of Object.values(groups)) {
        if (!Array.isArray(grp.members)) grp.members = [];
        const idx = grp.members.findIndex((m) => m.pilotId === state.pilotId);
        if (idx >= 0) {
          grp.members[idx] = { ...grp.members[idx], ...snap };
          changed = true;
        }
      }

      if (changed) {
        saveGroupRegistry(groups);
      }
      return groups;
    }

    function getActiveGroup() {
      const groups = syncCurrentPilotInGroups();
      if (state.currentGroupId && groups[state.currentGroupId]) {
        const grp = groups[state.currentGroupId];
        if (Array.isArray(grp.members) && grp.members.some((m) => m.pilotId === state.pilotId)) {
          return grp;
        }
      }
      const firstJoined = Object.values(groups).find(
        (g) => Array.isArray(g.members) && g.members.some((m) => m.pilotId === state.pilotId)
      );
      if (firstJoined) {
        state.currentGroupId = firstJoined.id;
        return firstJoined;
      }
      return null;
    }

    function generateGroupInviteCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let code = '';
      for (let i = 0; i < 6; i += 1) {
        code += chars[Math.floor(Math.random() * chars.length)];
      }
      return code;
    }

    function handleCreateGroupSubmit(event) {
      event.preventDefault();
      const nameInput = document.getElementById('create-group-name');
      const friendInput = document.getElementById('create-group-friend');
      const groupName = (nameInput ? nameInput.value : '').trim();
      const friendRaw = (friendInput ? friendInput.value : '').trim();
      if (!groupName) return;

      const groups = loadGroupRegistry();
      const groupId = `grp_${Date.now().toString(36)}_${Math.random().toString(36).slice(2, 6)}`;
      const inviteCode = generateGroupInviteCode();
      const me = getPilotSummarySnapshot(state);

      const members = [me];
      if (friendRaw) {
        const friendNames = friendRaw
          .split(/[,、\s]+/)
          .map((n) => n.trim())
          .filter(Boolean);
        friendNames.forEach((fName, idx) => {
          members.push({
            pilotId: `friend_${groupId}_${idx}`,
            pilotName: fName.slice(0, 16),
            titleName: '星界の新米航行士',
            clearedStages: 0,
            totalCorrect: 0,
            shards: INITIAL_SHARDS,
            updatedAt: Date.now()
          });
        });
      }

      groups[groupId] = {
        id: groupId,
        name: groupName.slice(0, 24),
        code: inviteCode,
        leaderId: state.pilotId,
        members,
        cheers: [
          {
            from: 'システム',
            message: `グループ「${groupName.slice(0, 24)}」を結成しました！（招待コード: ${inviteCode}）`,
            time: getNowTimeStr()
          }
        ]
      };

      state.currentGroupId = groupId;
      saveGroupRegistry(groups);
      appendLog(`👥 新グループ「${groups[groupId].name}」を作成しました（コード: ${inviteCode}）。`, 'success');
      setBanner(`👥 グループ「${groups[groupId].name}」を作成しました！`, 'GROUP CREATED');
      persistState();
      sfx.stageClear();
      openGroupModal();
      renderAll();
    }

    function handleJoinGroupSubmit(event) {
      event.preventDefault();
      const codeInput = document.getElementById('join-group-code');
      const rawCode = (codeInput ? codeInput.value : '').trim().toUpperCase();
      if (!rawCode) return;

      const groups = loadGroupRegistry();
      const target = Object.values(groups).find(
        (g) => String(g.code || '').toUpperCase() === rawCode
      );

      if (!target) {
        sfx.wrong();
        setBanner(`招待コード「${rawCode}」のグループが見つかりませんでした。`, 'NOT FOUND');
        return;
      }

      if (!Array.isArray(target.members)) target.members = [];
      const me = getPilotSummarySnapshot(state);
      const existsIdx = target.members.findIndex((m) => m.pilotId === state.pilotId);
      if (existsIdx >= 0) {
        target.members[existsIdx] = { ...target.members[existsIdx], ...me };
      } else {
        target.members.push(me);
      }

      target.cheers = Array.isArray(target.cheers) ? target.cheers : [];
      target.cheers.push({
        from: state.pilotName,
        message: 'グループに参加しました！よろしくお願いします！',
        time: getNowTimeStr()
      });
      if (target.cheers.length > 20) {
        target.cheers = target.cheers.slice(-20);
      }

      state.currentGroupId = target.id;
      saveGroupRegistry(groups);
      appendLog(`👥 グループ「${target.name}」に参加しました！`, 'success');
      setBanner(`👥 グループ「${target.name}」に参加しました！`, 'GROUP JOINED');
      persistState();
      sfx.warp();
      openGroupModal();
      renderAll();
    }

    function switchActiveGroup(groupId) {
      const groups = loadGroupRegistry();
      if (!groups[groupId]) return;
      state.currentGroupId = groupId;
      syncCurrentPilotInGroups();
      syncMyFriendRecord();
      persistState();
      renderAll();
    }

    function selectPlanetForExplore(planetId) {
      const planet = PLANETS.find((p) => p.id === planetId);
      if (!planet) return;
      state.selectedPlanetId = planetId;
      const highest = state.progress[planetId]?.highestClearedStage || 0;
      const unlockedStage = Math.min(STAGES_PER_PLANET, highest + 1);
      state.selectedStageNumber = unlockedStage;
      state.currentView = 'explore';
      prepareQuestionForStage(planetId, unlockedStage);
      appendLog(`${planet.name}（${planet.guardianName}）の Stage ${unlockedStage} へワープしました。`, 'info');
      sfx.warp();
      setBanner(`${planet.name}：${planet.guardianName} の Stage ${unlockedStage} 謎解き開始！`, 'WARP');
      persistState();
      renderAll();
    }

    function selectStage(stageNumber) {
      const planetId = state.selectedPlanetId;
      if (!isStageUnlocked(planetId, stageNumber)) {
        sfx.wrong();
        setBanner(`Stage ${stageNumber} はまだロックされています。前のステージをクリアしよう！`, 'LOCKED');
        return;
      }
      state.selectedStageNumber = stageNumber;
      prepareQuestionForStage(planetId, stageNumber);
      sfx.warp();
      setBanner(`Stage ${stageNumber} の謎解きをロードしました。`, 'STAGE');
      persistState();
      renderAll();
    }

    function prepareQuestionForStage(planetId, stageNumber) {
      const bank = RIDDLE_BANK[planetId] || RIDDLE_BANK.aquaria;
      const clampedStage = Math.min(STAGES_PER_PLANET, Math.max(1, stageNumber));
      const pProg = state.progress[planetId] || { askedStages: [] };
      if (!Array.isArray(pProg.askedStages)) {
        pProg.askedStages = [];
      }

      // まだ出題されていないステージの問題を優先的に選ぶ（すべて出題済みなら履歴をリセット）
      let available = bank.filter((item) => !pProg.askedStages.includes(item.stage));
      if (available.length === 0) {
        pProg.askedStages = [];
        available = [...bank];
      }

      const preferred = available.find((item) => item.stage === clampedStage);
      const chosen = preferred || available[0] || bank[0];

      if (chosen && !pProg.askedStages.includes(chosen.stage)) {
        pProg.askedStages.push(chosen.stage);
      }

      currentQuestion = shuffleQuestionChoices(chosen);
      isAnswered = false;
      selectedChoiceIndex = null;
      showHint = false;
      eliminatedChoices = [];
    }

    function toggleHint() {
      showHint = !showHint;
      renderPage();
    }

    function submitAnswer(choiceIdx) {
      if (isAnswered || !currentQuestion) return;
      isAnswered = true;
      selectedChoiceIndex = choiceIdx;

      const planet = PLANETS.find((p) => p.id === state.selectedPlanetId) || PLANETS[0];
      const pProg = state.progress[planet.id];
      const stageNum = state.selectedStageNumber;
      const reqCorrect = getRequiredCorrectForStage(stageNum);

      if (choiceIdx === currentQuestion.ans) {
        state.stats.totalCorrect += 1;
        state.stats.streak += 1;
        state.stats.bestStreak = Math.max(state.stats.bestStreak, state.stats.streak);

        const setBonus = getEquippedSetBonus();
        const currentSpark = getSparkGauge();
        const isSparkCharged = currentSpark >= 100;
        const baseShardGain = 2 + Math.floor(stageNum / 5) + getEquippedShardBonus() + setBonus.extraShards;
        const streakBonus = state.stats.streak >= 3 ? 1 : 0;
        const shardGain = isSparkCharged ? Math.ceil((baseShardGain + streakBonus) * 1.5) : (baseShardGain + streakBonus);
        state.shards += shardGain;

        if (!state.stats || typeof state.stats !== 'object') state.stats = {};
        if (isSparkCharged) {
          state.stats.spark = 0;
        } else {
          const sparkGain = Math.min(100, 20 + state.stats.streak * 5 + setBonus.sparkBoost);
          state.stats.spark = Math.min(100, currentSpark + sparkGain);
        }

        pProg.stageCorrect += 1;

        guardianAnimClass = 'guardian-hit';
        beamAnimClass = 'beam-player-hit';
        sfx.correct();

        if (pProg.stageCorrect >= reqCorrect) {
          const wasAlreadyCleared = stageNum <= pProg.highestClearedStage;
          if (!wasAlreadyCleared) {
            pProg.highestClearedStage = Math.max(pProg.highestClearedStage, stageNum);
            const clearBonus = 3 + Math.floor(stageNum * 0.8);
            state.shards += clearBonus;
            sfx.stageClear();
            appendLog(
              `${planet.name} Stage ${stageNum} 突破！（+${shardGain + clearBonus} ✦獲得）`,
              'success'
            );
            setBanner(
              `🎉 ${planet.name} Stage ${stageNum} クリア！星のかけら +${shardGain + clearBonus} ✦ 獲得！`,
              'STAGE CLEAR'
            );
            if (pProg.highestClearedStage >= STAGES_PER_PLANET) {
              appendLog(
                `★ ${planet.name} の守護神獣「${planet.guardianName}」を完全攻略！星図鑑に登録されました！`,
                'success'
              );
            }
          } else {
            appendLog(
              `${planet.name} Stage ${stageNum} の謎解きに正解！（+${shardGain} ✦獲得）`,
              'success'
            );
            setBanner(`✨ 正解！星のかけら +${shardGain} ✦ 獲得！`, 'CORRECT');
          }
        } else {
          appendLog(
            `${planet.name} Stage ${stageNum} 正解（${pProg.stageCorrect}/${reqCorrect}問達成／+${shardGain} ✦）`,
            'success'
          );
          setBanner(
            `✨ 正解！（${pProg.stageCorrect}/${reqCorrect}問達成）星のかけら +${shardGain} ✦`,
            'CORRECT'
          );
        }
      } else {
        state.stats.totalWrong += 1;
        state.stats.streak = 0;
        guardianAnimClass = 'guardian-victory';
        beamAnimClass = 'beam-enemy-hit';
        sfx.wrong();
        appendLog(`${planet.name} Stage ${stageNum} の謎解きで不正解。ヒントも活用してみよう！`, 'warn');
        setBanner('💥 残念！神獣の謎に弾かれた。解説とヒントを確認して再挑戦しよう！', 'MISS');
      }

      const unlockedNow = checkAndUnlockTitles();
      if (unlockedNow.length > 0) {
        const firstNew = TITLES.find((t) => t.id === unlockedNow[0]);
        if (firstNew) {
          setBanner(`🏅 新称号「${firstNew.name}」解放！ホームや称号一覧から確認・装備できます！`, 'NEW TITLE');
        }
      }

      syncCurrentPilotInGroups();
      persistState();
      renderAll();
    }

    /**
     * ガチャ＆機体パーツ装備ロジック
     */
    function rollSingleGachaPart() {
      const entries = Object.values(RARITIES);
      const totalWeight = entries.reduce((sum, r) => sum + r.weight, 0);
      let roll = Math.random() * totalWeight;
      let chosenRarity = 'N';
      for (const r of entries) {
        roll -= r.weight;
        if (roll <= 0) {
          chosenRarity = r.key;
          break;
        }
      }

      const pool = SHIP_PARTS.filter((p) => p.rarity === chosenRarity);
      const fallbackPool = pool.length > 0 ? pool : SHIP_PARTS;
      const picked = fallbackPool[Math.floor(Math.random() * fallbackPool.length)];
      const isNew = !state.ownedParts.includes(picked.id);
      if (isNew) {
        state.ownedParts.push(picked.id);
      } else {
        state.shards += 5;
      }
      return { part: picked, isNew };
    }

    function pullGacha(count = 1) {
      const cost = count === 5 ? FIVE_GACHA_COST : SINGLE_GACHA_COST;
      if (state.shards < cost) {
        sfx.wrong();
        setBanner(`星のかけらが足りません（必要: ${cost} ✦）。謎解きをクリアして集めよう！`, 'NO SHARDS');
        renderPage();
        return;
      }

      state.shards -= cost;
      const results = [];
      for (let i = 0; i < count; i += 1) {
        results.push(rollSingleGachaPart());
      }
      lastGachaResults = results;
      sfx.gacha();

      const names = results.map((r) => `[${r.part.rarity}]${r.part.name}`).join('、');
      appendLog(`${count}連ガチャを実行：${names} を獲得！`, 'success');
      checkAndUnlockTitles();
      setBanner(`🎰 ${count}連ガチャ完了！新しいパーツや強化を確認しよう！`, 'GACHA RESULT');
      persistState();
      renderAll();
    }

    function equipPart(partId) {
      if (!state.ownedParts.includes(partId)) return;
      const part = SHIP_PARTS.find((p) => p.id === partId);
      if (!part) return;
      state.equipped[part.slot] = part.id;
      sfx.warp();
      appendLog(`「${part.name}」を${SLOTS[part.slot].label}に装備しました。`, 'info');
      setBanner(`🔧 ${SLOTS[part.slot].label} に「${part.name}」を装備しました！`, 'EQUIPPED');
      persistState();
      renderAll();
    }

    /**
     * モーダル制御
     */
    function openModal(type) {
      modalType = type;
      const backdrop = document.getElementById('modal-backdrop');
      const content = document.getElementById('modal-content');
      if (!backdrop || !content) return;

      if (type === 'login') {
        const reg = loadPilotRegistry();
        const pilotEntries = Object.entries(reg).map(([id, data]) => ({
          id,
          name: data.pilotName || (id === 'guest' ? 'ゲストパイロット' : id),
          shards: Number(data.shards ?? INITIAL_SHARDS),
          cleared: PLANETS.reduce(
            (s, p) => s + (data.progress?.[p.id]?.highestClearedStage || 0),
            0
          )
        }));

        content.innerHTML = `
          <div class="flex items-center justify-between gap-2 border-b border-slate-700/70 pb-3">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-white">🪪 パイロットログイン／切替</h2>
              <p class="text-xs text-slate-400">ログインすると進行状況・星のかけら・機体パーツが保存・復元されます。</p>
            </div>
            <button type="button" onclick="closeModal()" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 cursor-pointer">
              ✕
            </button>
          </div>

          <form onsubmit="handlePilotLoginSubmit(event)" class="flex flex-col gap-3">
            <div class="flex flex-col gap-1">
              <label for="login-pilot-name" class="text-xs font-bold text-cyan-200">パイロット名（必須）</label>
              <input
                id="login-pilot-name"
                type="text"
                required
                maxlength="20"
                value="${escapeAttr(state.pilotName)}"
                placeholder="例：レン・アストラル"
                class="w-full px-3 py-2 rounded-xl bg-slate-950 border border-cyan-400/35 text-sm text-white focus:outline-none focus:border-cyan-300"
              />
            </div>
            <div class="flex flex-col gap-1">
              <label for="login-pilot-id" class="text-xs font-bold text-cyan-200">パイロットID（半角英数字・省略可）</label>
              <input
                id="login-pilot-id"
                type="text"
                maxlength="24"
                value="${escapeAttr(state.pilotId)}"
                placeholder="例：pilot_ren_01"
                class="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-sm text-slate-100 focus:outline-none focus:border-cyan-300"
              />
            </div>
            <div class="flex items-center gap-2 flex-wrap">
              <button type="submit" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-gradient-to-r from-cyan-500 to-indigo-600 hover:from-cyan-400 hover:to-indigo-500 text-white shadow cursor-pointer">
                ログイン／記録読込
              </button>
              <button type="button" onclick="loginAsGuest()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-600 cursor-pointer">
                ゲストで続行
              </button>
            </div>
          </form>

          <div class="flex flex-col gap-2 border-t border-slate-700/70 pt-3">
            <div class="text-xs font-extrabold text-slate-300">保存済みパイロット一覧</div>
            <div class="flex flex-col gap-2 max-h-48 overflow-y-auto custom-scroll">
              ${pilotEntries
                .map(
                  (p) => `
                <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-900/90 border ${
                  p.id === state.pilotId ? 'border-cyan-400/70' : 'border-slate-700/70'
                }">
                  <div class="min-w-0">
                    <div class="text-xs sm:text-sm font-extrabold text-white truncate">
                      ${escapeHtml(p.name)}
                      <span class="text-[11px] font-normal text-slate-400">(${escapeHtml(p.id)})</span>
                    </div>
                    <div class="text-[11px] text-slate-400">
                      クリア: ${p.cleared}/60 ／ 所持: ${p.shards} ✦
                    </div>
                  </div>
                  <button
                    type="button"
                    onclick="switchToPilot('${escapeAttr(p.id)}')"
                    class="px-3 py-1.5 rounded-lg text-xs font-bold ${
                      p.id === state.pilotId
                        ? 'bg-cyan-500/25 text-cyan-200 border border-cyan-400/40'
                        : 'bg-indigo-500/25 hover:bg-indigo-500/35 text-indigo-100 border border-indigo-400/40'
                    } shrink-0 cursor-pointer"
                  >
                    ${p.id === state.pilotId ? '搭乗中' : '切替'}
                  </button>
                </div>
              `
                )
                .join('')}
            </div>
          </div>
        `;
      } else if (type === 'group') {
        const groups = syncCurrentPilotInGroups();
        const friendRecords = getFriendRecords();
        const myGroups = Object.values(groups).filter(
          (g) => Array.isArray(g.members) && g.members.some((m) => m.pilotId === state.pilotId)
        );
        const activeGroup = getActiveGroup();
        const sortedMembers = activeGroup
          ? [...(activeGroup.members || [])].sort(
              (a, b) => (b.clearedStages || 0) - (a.clearedStages || 0)
            )
          : [];
        const groupTotalCleared = sortedMembers.reduce(
          (sum, m) => sum + (m.clearedStages || 0),
          0
        );
        const cheers = activeGroup && Array.isArray(activeGroup.cheers) ? activeGroup.cheers : [];

        content.innerHTML = `
          <div class="flex items-center justify-between gap-2 border-b border-slate-700/70 pb-3">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-white">🤝 フレンド＆グループ（SQUADRON）</h2>
              <p class="text-xs text-slate-400">フレンドの成績確認・フレンド追加・グループ作成・招待コード参加＆エール</p>
            </div>
            <button type="button" onclick="closeModal()" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 cursor-pointer">
              ✕
            </button>
          </div>

          <!-- フレンド成績ボード＆追加 -->
          <div class="rounded-2xl bg-slate-950/85 border border-emerald-400/35 p-3.5 flex flex-col gap-3">
            <div class="flex items-center justify-between gap-2 flex-wrap">
              <div>
                <div class="text-xs sm:text-sm font-black text-emerald-200">📊 フレンド成績一覧（${friendRecords.length}人）</div>
                <div class="text-[11px] text-slate-400">クリアステージ・正解率・最大連続正解・称号を確認できます</div>
              </div>
              <span class="font-hud text-[11px] font-bold px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-200 border border-emerald-400/40">
                FRIEND STATS
              </span>
            </div>

            ${
              friendRecords.length > 0
                ? `<div class="flex flex-col gap-2 max-h-48 overflow-y-auto custom-scroll pr-0.5">
                     ${friendRecords
                       .map((fr) => {
                         const acc = calcAccuracyRate(fr);
                         const alreadyInGroup =
                           activeGroup &&
                           Array.isArray(activeGroup.members) &&
                           activeGroup.members.some((m) => m.pilotId === fr.pilotId);
                         return `
                           <div class="px-3 py-2.5 rounded-xl bg-slate-900/95 border border-slate-700/80 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
                             <div class="min-w-0">
                               <div class="flex items-center gap-2 flex-wrap">
                                 <span class="font-extrabold text-white">${escapeHtml(fr.pilotName)}</span>
                                 <span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-400/15 text-amber-200 border border-amber-300/35">
                                   🏅 ${escapeHtml(fr.titleName || '星界の新米航行士')}
                                 </span>
                                 <span class="text-[10px] text-cyan-300">🪐 ${escapeHtml(fr.favoritePlanet || 'アクアリア星')}</span>
                               </div>
                               <div class="text-[11px] text-slate-300 mt-1 flex items-center gap-3 flex-wrap">
                                 <span>クリア: <strong class="font-hud text-cyan-200">${fr.clearedStages || 0}/60</strong></span>
                                 <span>正解: <strong class="font-hud text-emerald-300">${fr.totalCorrect || 0}回</strong></span>
                                 <span>正解率: <strong class="font-hud text-amber-200">${acc}%</strong></span>
                                 <span>最大連続: <strong class="font-hud text-purple-200">${fr.bestStreak || 0}</strong></span>
                               </div>
                             </div>
                             <div class="flex items-center gap-1.5 shrink-0 self-end sm:self-center">
                               ${
                                 activeGroup
                                   ? alreadyInGroup
                                     ? `<span class="px-2 py-1 rounded-lg text-[10px] font-bold bg-slate-800 text-slate-400 border border-slate-700">グループ参加中</span>`
                                     : `<button type="button" onclick="inviteFriendToActiveGroup('${escapeAttr(fr.pilotId)}')" class="px-2.5 py-1 rounded-lg text-[11px] font-extrabold bg-cyan-500/20 hover:bg-cyan-500/35 text-cyan-100 border border-cyan-400/40 cursor-pointer">グループ招待</button>`
                                   : ''
                               }
                               <button
                                 type="button"
                                 onclick="removeFriend('${escapeAttr(fr.pilotId)}')"
                                 class="px-2 py-1 rounded-lg text-[11px] font-bold bg-slate-800 hover:bg-rose-950/80 text-slate-300 hover:text-rose-200 border border-slate-700 cursor-pointer"
                               >
                                 解除
                               </button>
                             </div>
                           </div>
                         `;
                       })
                       .join('')}
                   </div>`
                : `<div class="rounded-xl bg-slate-900/70 border border-slate-800 p-2.5 text-xs text-slate-400">
                     まだフレンドが登録されていません。下のフォームから友達を追加しましょう！
                   </div>`
            }

            <form onsubmit="handleAddFriendSubmit(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-2 pt-1 border-t border-slate-800">
              <input
                id="add-friend-name"
                type="text"
                required
                maxlength="16"
                placeholder="友達の名前（例：ヒナタ）"
                class="sm:col-span-5 px-2.5 py-1.5 rounded-lg bg-slate-900 border border-slate-700 text-xs text-white focus:outline-none focus:border-emerald-300"
              />
              <input
                id="add-friend-id"
                type="text"
                maxlength="24"
                placeholder="ID（任意・例：friend_kaito）"
                class="sm:col-span-4 px-2.5 py-1.5 rounded-lg bg-slate-900 border border-slate-700 text-xs text-white focus:outline-none focus:border-emerald-300"
              />
              <button
                type="submit"
                class="sm:col-span-3 py-1.5 px-3 rounded-lg text-xs font-extrabold bg-gradient-to-r from-emerald-500 to-cyan-600 hover:from-emerald-400 hover:to-cyan-500 text-white cursor-pointer"
              >
                + フレンド追加
              </button>
            </form>
          </div>
        `;
      } else {
        content.innerHTML = `
          <div class="flex items-center justify-between gap-2 border-b border-slate-700/70 pb-3">
            <h2 class="text-base sm:text-lg font-extrabold text-white">🧭 ASTRAL AEGIS 航行ガイド</h2>
            <button type="button" onclick="closeModal()" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-slate-200 cursor-pointer">
              ✕
            </button>
          </div>
          <div class="flex flex-col gap-3 text-xs sm:text-sm text-slate-200 leading-relaxed">
            <div class="p-3 rounded-xl bg-slate-900/80 border border-cyan-400/25">
              <div class="font-extrabold text-cyan-200 mb-1">1. 全6星 × 各10段階ステージの順番攻略</div>
              <p class="text-slate-300">各星には Stage 1〜Stage 10 があり、1つずつクリアすることで次のステージが解放されます。後半のステージほど必要な正解数が増え、なぞなぞもひねりが効いてきます。</p>
            </div>
            <div class="p-3 rounded-xl bg-slate-900/80 border border-purple-400/25">
              <div class="font-extrabold text-purple-200 mb-1">2. 星のかけら（✦）と機体パーツガチャ</div>
              <p class="text-slate-300">謎解きに正解すると「星のかけら（✦）」を獲得できます。「機体ガチャ」でパーツを入手し、装備すると宇宙船の見た目と獲得かけらボーナスが変化します。</p>
            </div>
            <div class="p-3 rounded-xl bg-slate-900/80 border border-amber-300/25">
              <div class="font-extrabold text-amber-200 mb-1">3. 星図鑑コンプリート</div>
              <p class="text-slate-300">各星の Stage 10 まで完全攻略すると、その星を守る守護神獣が「星図鑑」に登録されます。</p>
            </div>
          </div>
        `;
      }

      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
    }

    function openLoginModal() {
      openModal('login');
    }

    function openGroupModal() {
      openModal('group');
    }

    function closeModal() {
      modalType = null;
      const backdrop = document.getElementById('modal-backdrop');
      if (backdrop) {
        backdrop.classList.add('hidden');
        backdrop.classList.remove('flex');
      }
    }

    function onModalBackdropClick(event) {
      if (event.target && event.target.id === 'modal-backdrop') {
        closeModal();
      }
    }

    function sanitizePilotId(rawId, fallbackName) {
      const cleaned = String(rawId || '')
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9_-]/g, '_');
      if (cleaned) return cleaned.slice(0, 24);
      const encoded = Array.from(String(fallbackName || 'pilot'))
        .map((ch) => ch.codePointAt(0).toString(36))
        .join('')
        .slice(0, 16);
      return `pilot_${encoded || 'user'}`;
    }

    function handlePilotLoginSubmit(event) {
      event.preventDefault();
      const nameInput = document.getElementById('login-pilot-name');
      const idInput = document.getElementById('login-pilot-id');
      const nameVal = (nameInput ? nameInput.value : '').trim();
      if (!nameVal) return;

      const targetId = sanitizePilotId(idInput ? idInput.value : '', nameVal);
      const registry = loadPilotRegistry();

      if (registry[targetId]) {
        const loaded = normalizePilotState(registry[targetId], targetId, nameVal);
        loaded.pilotName = nameVal;
        state = loaded;
        appendLog(`パイロット「${state.pilotName}」の記録を復元しました。`, 'success');
        setBanner(`おかえりなさい、${state.pilotName} パイロット！`, 'LOGIN');
      } else {
        state = createFreshPilotState(targetId, nameVal);
        appendLog(`新規パイロット「${state.pilotName}」を登録しました。`, 'success');
        setBanner(`ようこそ、${state.pilotName} パイロット！`, 'NEW PILOT');
      }

      if (state.currentView === 'explore') {
        prepareQuestionForStage(state.selectedPlanetId, state.selectedStageNumber);
      }
      persistState();
      closeModal();
      sfx.warp();
      renderAll();
    }

    function loginAsGuest() {
      switchToPilot('guest');
    }

    function switchToPilot(targetId) {
      const registry = loadPilotRegistry();
      if (targetId === 'guest' && !registry.guest) {
        registry.guest = createFreshPilotState('guest', 'ゲストパイロット');
        savePilotRegistry(registry);
      }
      const raw = registry[targetId];
      if (!raw) return;

      const fallbackName = targetId === 'guest' ? 'ゲストパイロット' : targetId;
      state = normalizePilotState(raw, targetId, raw.pilotName || fallbackName);
      if (state.currentView === 'explore') {
        prepareQuestionForStage(state.selectedPlanetId, state.selectedStageNumber);
      }
      appendLog(`${state.pilotName} に搭乗を切り替えました。`, 'info');
      setBanner(`${state.pilotName} に切り替えました。`, 'PILOT');
      persistState();
      closeModal();
      sfx.warp();
      renderAll();
    }

    function resetCurrentPilotData() {
      const pilotId = state.pilotId;
      const pilotName = state.pilotName;
      state = createFreshPilotState(pilotId, pilotName);
      lastGachaResults = [];
      if (state.currentView === 'explore') {
        prepareQuestionForStage(state.selectedPlanetId, state.selectedStageNumber);
      }
      persistState();
      sfx.warp();
      setBanner(`${pilotName} のデータを初期化しました。`, 'RESET');
      renderAll();
    }

    /**
     * ヘッダー・HUD・ナビゲーション描画
     */
    function renderTopHud() {
      const viewBadgeMap = {
        home: 'HOME',
        map: 'STAR MAP',
        explore: 'EXPLORE',
        gacha: 'GACHA',
        dex: 'STAR DEX'
      };
      const viewEl = document.getElementById('header-view-badge');
      if (viewEl) viewEl.textContent = viewBadgeMap[state.currentView] || 'HOME';

      const pilotEl = document.getElementById('header-pilot-badge');
      if (pilotEl) {
        pilotEl.textContent =
          state.pilotId === 'guest'
            ? `🧑‍🚀 ${state.pilotName}`
            : `🪪 ${state.pilotName}`;
      }

      const titleBadgeEl = document.getElementById('header-title-badge');
      if (titleBadgeEl) {
        const eqTitle = getEquippedTitle();
        titleBadgeEl.textContent = `🏅 ${eqTitle.name}`;
        titleBadgeEl.className = `px-2.5 py-0.5 rounded-full text-[11px] font-extrabold border ${eqTitle.badgeClass}`;
      }

      const soundBtn = document.getElementById('sound-toggle-btn');
      if (soundBtn) {
        soundBtn.textContent = sfx.muted ? '🔇 音OFF' : '🔊 音ON';
      }

      const totalStages = PLANETS.length * STAGES_PER_PLANET;
      const cleared = getTotalClearedStages();
      const statsMiniEl = document.getElementById('pilot-stats-mini');
      if (statsMiniEl) {
        statsMiniEl.textContent = `ステージ ${cleared}/${totalStages}クリア ／ 正解 ${state.stats.totalCorrect}回 ／ 連続 ${state.stats.streak}`;
      }

      const shardEl = document.getElementById('shard-count-value');
      if (shardEl) {
        shardEl.textContent = `${state.shards} ✦`;
      }

      const dexBadgeEl = document.getElementById('header-dex-badge');
      if (dexBadgeEl) {
        dexBadgeEl.textContent = `${getCompletedPlanetsCount()}/${PLANETS.length}`;
      }
    }

    function renderNavTabs() {
      const tabs = [
        { id: 'home', label: '🏠 ホーム' },
        { id: 'explore', label: '🧩 謎解き' },
        { id: 'gacha', label: '🎰 ガチャ' },
        { id: 'map', label: '🪐 星系マップ' },
        { id: 'dex', label: '🌌 星図鑑' }
      ];

      return `
        <nav aria-label="メインナビゲーション" class="cockpit-panel rounded-2xl p-1.5 flex items-center gap-1.5 overflow-x-auto">
          ${tabs
            .map((t) => {
              const active = state.currentView === t.id;
              return `
                <button
                  type="button"
                  onclick="navigateTo('${t.id}')"
                  class="px-3.5 py-2 rounded-xl text-xs sm:text-sm font-extrabold transition shrink-0 cursor-pointer ${
                    active
                      ? 'bg-gradient-to-r from-cyan-500/35 to-indigo-600/35 text-white border border-cyan-300/60 shadow'
                      : 'text-slate-300 hover:text-white hover:bg-slate-800/70 border border-transparent'
                  }"
                >
                  ${t.label}
                </button>
              `;
            })
            .join('')}
        </nav>
      `;
    }

    /**
     * ホーム画面描画
     */
    function renderHomePage() {
      const totalStages = PLANETS.length * STAGES_PER_PLANET;
      const cleared = getTotalClearedStages();
      const overallPct = Math.round((cleared / totalStages) * 100);
      const completedPlanets = getCompletedPlanetsCount();
      const shardBonus = getEquippedShardBonus();
      const eqTitle = getEquippedTitle();
      const targetPlanet =
        PLANETS.find((p) => p.id === state.selectedPlanetId) || PLANETS[0];
      const targetCleared = state.progress[targetPlanet.id]?.highestClearedStage || 0;
      const targetNextStage = Math.min(STAGES_PER_PLANET, targetCleared + 1);

      return `
        ${renderNavTabs()}
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-3 items-stretch">
          <div class="lg:col-span-7 cockpit-panel rounded-2xl p-5 flex flex-col justify-between gap-4">
            <div class="flex flex-col gap-3">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <span class="inline-block w-fit font-hud text-[10px] font-bold px-2.5 py-0.5 rounded-full bg-cyan-500/20 text-cyan-200 border border-cyan-400/40">
                  COMMAND BRIDGE / HOME
                </span>
                <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold border ${eqTitle.badgeClass}">
                  🏅 ${escapeHtml(eqTitle.name)}
                </span>
              </div>
              <div>
                <h2 class="text-lg sm:text-2xl font-black text-white">
                  ようこそ、${escapeHtml(state.pilotName)} パイロット
                </h2>
                <p class="text-xs sm:text-sm text-slate-300 leading-relaxed mt-1">
                  ホーム画面では現在の航行ステータスや称号を確認し、「謎解き」「ガチャ」「星系マップ」「星図鑑」の各専用ページへ移動できます。
                </p>
              </div>

              <div class="rounded-xl bg-slate-950/80 border border-cyan-400/25 p-3 flex flex-col gap-1.5">
                <div class="flex items-center justify-between text-xs">
                  <span class="font-extrabold text-cyan-100">全星系ステージ攻略率</span>
                  <span class="font-hud font-bold text-cyan-300">${cleared}/${totalStages} (${overallPct}%)</span>
                </div>
                <div class="w-full h-2.5 rounded-full bg-slate-900 overflow-hidden border border-slate-700/70">
                  <div class="gauge-fill h-full bg-gradient-to-r from-cyan-400 via-indigo-400 to-amber-300" style="width:${overallPct}%"></div>
                </div>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <div class="rounded-xl bg-slate-950/80 border border-cyan-400/25 p-3">
                  <div class="text-[11px] text-slate-400">ステージ突破</div>
                  <div class="font-hud text-base sm:text-lg font-extrabold text-cyan-200 mt-0.5">${cleared}/${totalStages}</div>
                </div>
                <div class="rounded-xl bg-slate-950/80 border border-purple-400/25 p-3">
                  <div class="text-[11px] text-slate-400">神獣制覇</div>
                  <div class="font-hud text-base sm:text-lg font-extrabold text-purple-200 mt-0.5">${completedPlanets}/${PLANETS.length}</div>
                </div>
                <div class="rounded-xl bg-slate-950/80 border border-amber-300/25 p-3">
                  <div class="text-[11px] text-slate-400">星のかけら</div>
                  <div class="font-hud text-base sm:text-lg font-extrabold text-amber-300 mt-0.5">${state.shards} ✦</div>
                </div>
                <div class="rounded-xl bg-slate-950/80 border border-emerald-300/25 p-3">
                  <div class="text-[11px] text-slate-400">かけらボーナス</div>
                  <div class="font-hud text-base sm:text-lg font-extrabold text-emerald-300 mt-0.5">+${shardBonus} ✦</div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <button
                type="button"
                onclick="navigateTo('explore')"
                class="p-3.5 rounded-2xl bg-gradient-to-br from-cyan-500/30 to-indigo-600/30 hover:from-cyan-500/45 hover:to-indigo-600/45 border border-cyan-300/50 text-left flex flex-col gap-1 transition cursor-pointer"
              >
                <span class="text-sm sm:text-base font-extrabold text-white">🧩 謎解きへ</span>
                <span class="text-[11px] text-cyan-100">${targetPlanet.name} S${targetNextStage}</span>
              </button>
              <button
                type="button"
                onclick="navigateTo('gacha')"
                class="p-3.5 rounded-2xl bg-gradient-to-br from-purple-500/30 to-fuchsia-600/25 hover:from-purple-500/45 hover:to-fuchsia-600/35 border border-purple-300/50 text-left flex flex-col gap-1 transition cursor-pointer"
              >
                <span class="text-sm sm:text-base font-extrabold text-white">🎰 ガチャへ</span>
                <span class="text-[11px] text-purple-100">所持 ${state.shards} ✦</span>
              </button>
              <button
                type="button"
                onclick="openGroupModal()"
                class="p-3.5 rounded-2xl bg-gradient-to-br from-emerald-500/20 to-slate-800/70 hover:from-emerald-500/30 hover:to-slate-800/90 border border-emerald-300/40 text-left flex flex-col gap-1 transition cursor-pointer"
              >
                <span class="text-sm sm:text-base font-extrabold text-white">🤝 フレンド・隊列</span>
                <span class="text-[11px] text-emerald-100">成績＆グループ</span>
              </button>
            </div>
          </div>

          <div class="lg:col-span-5 flex flex-col gap-3 justify-between">
            <div class="cockpit-panel cockpit-panel-purple rounded-2xl p-4 flex flex-col items-center justify-between gap-3">
              <div class="w-full flex items-center justify-between">
                <span class="text-xs font-extrabold text-purple-200">🚀 搭乗機体ステータス</span>
                <button
                  type="button"
                  onclick="navigateTo('gacha')"
                  class="text-xs font-bold text-cyan-300 hover:text-cyan-200 underline cursor-pointer"
                >
                  カスタマイズ →
                </button>
              </div>
              ${renderShipSvg()}
              <div class="w-full grid grid-cols-2 gap-2 text-xs">
                ${Object.values(SLOTS)
                  .map((slot) => {
                    const eqId = state.equipped[slot.key];
                    const part = eqId ? SHIP_PARTS.find((p) => p.id === eqId) : null;
                    return `
                      <div class="rounded-xl bg-slate-950/80 border border-slate-700/70 px-3 py-2">
                        <div class="text-[10px] text-slate-400">${slot.icon} ${slot.label}</div>
                        <div class="font-bold text-white truncate">${part ? escapeHtml(part.name) : '未装備'}</div>
                      </div>
                    `;
                  })
                  .join('')}
              </div>
            </div>

            <!-- 称号コレクション＆切替カード -->
            <div class="cockpit-panel rounded-2xl p-4 flex flex-col gap-2.5">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-extrabold text-amber-200">
                  🏅 称号コレクション（${state.unlockedTitles.length}/${TITLES.length}）
                </span>
                <span class="text-[11px] text-slate-400">クリックで装備切替</span>
              </div>
              <div class="flex flex-col gap-1.5 max-h-48 overflow-y-auto custom-scroll pr-0.5">
                ${TITLES.map((t) => {
                  const unlocked = state.unlockedTitles.includes(t.id);
                  const isEquipped = state.equippedTitleId === t.id;
                  return `
                    <div class="rounded-xl px-3 py-2 border flex items-center justify-between gap-2 ${
                      unlocked
                        ? 'bg-slate-950/85 border-slate-700/80'
                        : 'bg-slate-950/45 border-slate-800/80 opacity-65'
                    }">
                      <div class="min-w-0">
                        <div class="flex items-center gap-1.5 flex-wrap">
                          <span class="px-2 py-0.5 rounded-full text-[11px] font-extrabold border ${t.badgeClass}">
                            ${unlocked ? escapeHtml(t.name) : '？？？'}
                          </span>
                        </div>
                        <div class="text-[11px] text-slate-400 mt-0.5 truncate">
                          条件：${escapeHtml(t.conditionText)}
                        </div>
                      </div>
                      <div class="shrink-0">
                        ${
                          !unlocked
                            ? `<span class="text-[10px] font-bold text-slate-500">未解放</span>`
                            : isEquipped
                            ? `<span class="px-2.5 py-1 rounded-lg text-[11px] font-extrabold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40">装備中</span>`
                            : `<button type="button" onclick="equipTitle('${t.id}')" class="px-2.5 py-1 rounded-lg text-[11px] font-extrabold bg-cyan-500/20 hover:bg-cyan-500/35 text-cyan-100 border border-cyan-400/40 transition cursor-pointer">装備</button>`
                        }
                      </div>
                    </div>
                  `;
                }).join('')}
              </div>
            </div>
          </div>
        </section>
      `;
    }

    /**
     * 星系マップページ描画
     */
    function renderStarMapPage() {
      return `
        ${renderNavTabs()}
        <section class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
          ${PLANETS.map((planet) => {
            const pProg = state.progress[planet.id] || { highestClearedStage: 0 };
            const cleared = pProg.highestClearedStage;
            const nextStage = Math.min(STAGES_PER_PLANET, cleared + 1);
            const isCompleted = cleared >= STAGES_PER_PLANET;
            const pct = Math.round((cleared / STAGES_PER_PLANET) * 100);

            return `
              <article class="cockpit-panel rounded-2xl p-4 flex flex-col justify-between gap-3 hover:border-cyan-300/60 transition">
                <div class="flex items-start justify-between gap-2">
                  <div class="min-w-0">
                    <span class="inline-block font-hud text-[10px] font-bold px-2 py-0.5 rounded-full border ${
                      planet.badgeClass
                    }">${planet.tag}</span>
                    <h2 class="text-base sm:text-lg font-extrabold text-white mt-1">${planet.name}</h2>
                    <div class="text-xs font-bold text-cyan-200">守護神獣：${planet.guardianName}</div>
                  </div>
                  <div class="shrink-0">
                    ${renderGuardianSvg(planet.id, 'w-20 h-20')}
                  </div>
                </div>

                <p class="text-xs text-slate-300 leading-relaxed">${planet.description}</p>

                <div class="flex flex-col gap-1.5">
                  <div class="flex items-center justify-between text-xs">
                    <span class="font-bold text-slate-200">攻略進捗：Stage ${cleared}/${STAGES_PER_PLANET}</span>
                    <span class="font-hud text-cyan-300">${pct}%</span>
                  </div>
                  <div class="w-full h-2 rounded-full bg-slate-900 overflow-hidden border border-slate-700/70">
                    <div class="gauge-fill h-full bg-gradient-to-r from-cyan-400 to-purple-400" style="width:${pct}%"></div>
                  </div>
                </div>

                <button
                  type="button"
                  onclick="selectPlanetForExplore('${planet.id}')"
                  class="w-full py-2.5 px-3 rounded-xl text-xs sm:text-sm font-extrabold bg-gradient-to-r from-cyan-500/80 to-indigo-600/80 hover:from-cyan-400 hover:to-indigo-500 text-white border border-cyan-300/40 transition cursor-pointer"
                >
                  ${
                    isCompleted
                      ? `${planet.name} を再探索（Stage ${nextStage}）`
                      : `${planet.name} へワープ（Stage ${nextStage}）`
                  }
                </button>
              </article>
            `;
          }).join('')}
        </section>
      `;
    }

    /**
     * 謎解きページ描画（Stage 1〜10 選択＋なぞなぞ出題）
     */
    function renderExplorePage() {
      const planet = PLANETS.find((p) => p.id === state.selectedPlanetId) || PLANETS[0];
      const pProg = state.progress[planet.id] || {
        highestClearedStage: 0,
        stageCorrect: 0,
        askedStages: []
      };
      const stageNum = state.selectedStageNumber;
      const reqCorrect = getRequiredCorrectForStage(stageNum);
      if (!currentQuestion) {
        prepareQuestionForStage(planet.id, stageNum);
      }
      const q = currentQuestion;

      return `
        ${renderNavTabs()}
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-3 items-stretch">
          <!-- 左：ステージセレクター＆守護神獣 -->
          <div class="lg:col-span-5 cockpit-panel rounded-2xl p-4 flex flex-col justify-between gap-3">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="inline-block font-hud text-[10px] font-bold px-2 py-0.5 rounded-full border ${
                  planet.badgeClass
                }">${planet.tag}</span>
                <h2 class="text-base sm:text-lg font-extrabold text-white mt-1">${planet.name}</h2>
                <div class="text-xs font-bold text-cyan-200">${planet.guardianName}</div>
                <div class="text-[11px] text-slate-400">${planet.guardianTitle}</div>
              </div>
              <div class="${guardianAnimClass} shrink-0">
                ${renderGuardianSvg(planet.id, 'w-24 h-24')}
              </div>
            </div>

            <div class="flex flex-col gap-1.5">
              <div class="flex items-center justify-between text-xs">
                <span class="font-bold text-slate-200">ステージ選択（1〜10）</span>
                <span class="font-hud text-cyan-300">
                  クリア ${pProg.highestClearedStage}/${STAGES_PER_PLANET}
                </span>
              </div>
              <div class="grid grid-cols-5 gap-1.5">
                ${Array.from({ length: STAGES_PER_PLANET }, (_, i) => i + 1)
                  .map((s) => {
                    const unlocked = isStageUnlocked(planet.id, s);
                    const cleared = s <= pProg.highestClearedStage;
                    const active = s === stageNum;
                    return `
                      <button
                        type="button"
                        ${unlocked ? `onclick="selectStage(${s})"` : 'disabled'}
                        class="py-2 rounded-xl font-hud text-xs font-bold border transition ${
                          active
                            ? 'bg-cyan-500/30 text-white border-cyan-300 shadow cursor-pointer'
                            : cleared
                            ? 'bg-emerald-500/15 text-emerald-200 border-emerald-400/40 hover:bg-emerald-500/25 cursor-pointer'
                            : unlocked
                            ? 'bg-slate-900/85 text-slate-200 border-slate-700 hover:border-cyan-400/50 cursor-pointer'
                            : 'bg-slate-950/60 text-slate-600 border-slate-800/80 cursor-not-allowed'
                        }"
                      >
                        ${unlocked ? `S${s}` : '🔒'}
                      </button>
                    `;
                  })
                  .join('')}
              </div>
            </div>

            <div class="rounded-xl bg-slate-950/80 border border-cyan-400/25 p-3 text-xs flex items-center justify-between">
              <span class="text-slate-300">現在のステージ達成度</span>
              <span class="font-hud font-bold text-amber-300">
                ${Math.min(reqCorrect, pProg.stageCorrect)} / ${reqCorrect} 問正解
              </span>
            </div>

            <div class="rounded-xl bg-indigo-950/35 border border-indigo-400/25 p-3 text-xs text-indigo-100 leading-relaxed">
              <div class="font-extrabold text-indigo-200 mb-0.5">💬 守護神獣の声</div>
              <div>
                ${
                  isAnswered
                    ? selectedChoiceIndex === q.ans
                      ? `「見事な閃きだ……！言葉の奥にある真実を射抜いたな。」`
                      : `「ふふっ、その解釈ではまだ届かぬ。言葉の別の顔を思い描くのだ。」`
                    : `「『${escapeHtml(q.prompt.slice(0, 18))}…』この謎、汝のひらめきで解き明かせるか？」`
                }
              </div>
            </div>
          </div>

          <!-- 右：なぞなぞ出題パネル -->
          <div class="lg:col-span-7 cockpit-panel cockpit-panel-purple rounded-2xl p-4 sm:p-5 flex flex-col justify-between gap-4">
            <div class="flex flex-col gap-3">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <span class="font-hud text-xs font-bold px-2.5 py-1 rounded-full bg-purple-500/20 text-purple-200 border border-purple-400/40">
                  ${escapeHtml(q.difficultyLabel || `Stage ${stageNum}`)}
                </span>
                <div class="flex items-center gap-1.5 flex-wrap">
                  <button
                    type="button"
                    ${isAnswered || eliminatedChoices.length > 0 ? 'disabled' : 'onclick="useFiftyFiftySupport()"'}
                    class="px-2.5 py-1 rounded-lg text-xs font-bold bg-cyan-500/15 hover:bg-cyan-500/25 disabled:opacity-45 text-cyan-200 border border-cyan-300/40 transition cursor-pointer"
                  >
                    🎯 50/50（${FIFTY_FIFTY_COST}✦）
                  </button>
                  <button
                    type="button"
                    onclick="toggleHint()"
                    class="px-2.5 py-1 rounded-lg text-xs font-bold bg-amber-400/15 hover:bg-amber-400/25 text-amber-200 border border-amber-300/40 transition cursor-pointer"
                  >
                    ${showHint ? '💡 ヒントを隠す' : '💡 ヒントを見る'}
                  </button>
                </div>
              </div>

              ${
                Array.isArray(q.displayNodes) && q.displayNodes.length > 0
                  ? `<div class="flex items-center gap-1.5 flex-wrap">
                       ${q.displayNodes
                         .map(
                           (node) => `
                         <span class="px-2.5 py-1 rounded-lg text-xs sm:text-sm font-extrabold bg-slate-900/90 text-cyan-100 border border-cyan-400/30">
                           ${escapeHtml(node)}
                         </span>
                       `
                         )
                         .join('')}
                     </div>`
                  : ''
              }

              <p class="text-sm sm:text-base font-extrabold text-white leading-relaxed">
                ${escapeHtml(q.prompt)}
              </p>

              ${
                showHint
                  ? `<div class="rounded-xl bg-amber-950/40 border border-amber-300/40 px-3.5 py-2.5 text-xs sm:text-sm text-amber-100">
                       💡 ヒント：${escapeHtml(q.hint)}
                     </div>`
                  : ''
              }

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
                ${q.choices
                  .map((choice, idx) => {
                    const isEliminated = !isAnswered && eliminatedChoices.includes(idx);
                    let styleClass =
                      'bg-slate-900/85 hover:bg-slate-800 text-white border-slate-700 hover:border-cyan-400/60';
                    if (isEliminated) {
                      styleClass = 'bg-slate-950/40 text-slate-600 border-slate-800/70 line-through opacity-40';
                    } else if (isAnswered) {
                      if (idx === q.ans) {
                        styleClass =
                          'bg-emerald-500/25 text-emerald-100 border-emerald-400 shadow-[0_0_16px_rgba(52,211,153,0.28)]';
                      } else if (idx === selectedChoiceIndex) {
                        styleClass = 'bg-rose-500/25 text-rose-100 border-rose-400';
                      } else {
                        styleClass = 'bg-slate-900/50 text-slate-400 border-slate-800';
                      }
                    }

                    return `
                      <button
                        type="button"
                        ${isAnswered || isEliminated ? 'disabled' : `onclick="submitAnswer(${idx})"`}
                        class="p-3 rounded-xl text-left text-xs sm:text-sm font-bold border transition flex items-center gap-2.5 ${styleClass} ${
                          isAnswered || isEliminated ? 'cursor-default' : 'cursor-pointer'
                        }"
                      >
                        <span class="font-hud text-xs px-2 py-0.5 rounded bg-slate-950/70 border border-white/15 shrink-0">
                          ${idx + 1}
                        </span>
                        <span>${escapeHtml(choice)}</span>
                      </button>
                    `;
                  })
                  .join('')}
              </div>
            </div>

            ${
              isAnswered
                ? `<div class="rounded-xl bg-slate-950/85 border border-cyan-400/35 p-3.5 flex flex-col gap-3">
                     <div class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                       <span class="font-extrabold ${
                         selectedChoiceIndex === q.ans ? 'text-emerald-300' : 'text-rose-300'
                       }">
                         ${selectedChoiceIndex === q.ans ? '✓ 正解！' : '✕ 残念！'}
                       </span>
                       ${escapeHtml(q.explain)}
                     </div>
                     <div class="flex justify-end">
                       <button
                         type="button"
                         onclick="nextStageOrQuestion()"
                         class="px-4 py-2 rounded-xl text-xs sm:text-sm font-extrabold bg-gradient-to-r from-cyan-500 to-indigo-600 hover:from-cyan-400 hover:to-indigo-500 text-white shadow cursor-pointer"
                       >
                         ${
                           pProg.stageCorrect >= reqCorrect && stageNum < STAGES_PER_PLANET
                             ? `Stage ${stageNum + 1} へ進む →`
                             : '次の謎解きへ →'
                         }
                       </button>
                     </div>
                   </div>`
                : `<div class="text-[11px] text-slate-400">
                     キーボードの <span class="font-hud text-cyan-300">1</span>〜<span class="font-hud text-cyan-300">4</span> キーでも解答できます。
                   </div>`
            }
          </div>
        </section>
      `;
    }

    /**
     * 機体ガチャ＆装備ページ描画
     */
    function renderGachaPage() {
      const shardBonus = getEquippedShardBonus();

      return `
        ${renderNavTabs()}
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-3">
          <!-- 左：機体プレビュー＆ガチャ操作 -->
          <div class="lg:col-span-5 cockpit-panel cockpit-panel-purple rounded-2xl p-4 flex flex-col gap-4">
            <div class="flex items-center justify-between">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold text-white">🚀 ASTRAL AEGIS 機体ドック</h2>
                <p class="text-xs text-slate-400">装備パーツで機体外観と獲得かけらボーナスが変化</p>
              </div>
              <span class="font-hud text-sm font-extrabold text-amber-300">${state.shards} ✦</span>
            </div>

            <div class="rounded-2xl bg-slate-950/80 border border-purple-400/25 p-4 flex flex-col items-center justify-center gap-2">
              ${renderShipSvg()}
              <div class="text-xs font-bold text-cyan-200">
                正解時かけらボーナス：<span class="font-hud text-amber-300">+${shardBonus} ✦</span>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <button
                type="button"
                onclick="pullGacha(1)"
                class="py-3 px-3 rounded-xl text-xs sm:text-sm font-extrabold bg-gradient-to-r from-cyan-500 to-blue-600 hover:from-cyan-400 hover:to-blue-500 text-white shadow cursor-pointer"
              >
                1回ガチャ（${SINGLE_GACHA_COST} ✦）
              </button>
              <button
                type="button"
                onclick="pullGacha(5)"
                class="py-3 px-3 rounded-xl text-xs sm:text-sm font-extrabold bg-gradient-to-r from-purple-500 to-amber-500 hover:from-purple-400 hover:to-amber-400 text-white shadow cursor-pointer"
              >
                5連ガチャ（${FIVE_GACHA_COST} ✦）
              </button>
            </div>

            ${
              lastGachaResults.length > 0
                ? `<div class="flex flex-col gap-2 border-t border-slate-700/70 pt-3">
                     <div class="text-xs font-extrabold text-amber-200">最新のガチャ結果</div>
                     <div class="flex flex-col gap-1.5 max-h-48 overflow-y-auto custom-scroll">
                       ${lastGachaResults
                         .map(
                           (item) => `
                         <div class="gacha-pod-enter px-3 py-2 rounded-xl bg-slate-900/90 border border-purple-400/30 flex items-center justify-between gap-2 text-xs">
                           <div class="flex items-center gap-2 min-w-0">
                             <span class="font-hud px-1.5 py-0.5 rounded border ${
                               RARITIES[item.part.rarity].badgeClass
                             }">${item.part.rarity}</span>
                             <span class="font-bold text-white truncate">${escapeHtml(item.part.name)}</span>
                           </div>
                           <span class="text-[11px] font-bold ${
                             item.isNew ? 'text-emerald-300' : 'text-amber-300'
                           } shrink-0">
                             ${item.isNew ? 'NEW!' : '重複 +5✦'}
                           </span>
                         </div>
                       `
                         )
                         .join('')}
                     </div>
                   </div>`
                : ''
            }
          </div>

          <!-- 右：スロット別装備＆所持パーツ一覧 -->
          <div class="lg:col-span-7 cockpit-panel rounded-2xl p-4 flex flex-col gap-3">
            <div class="flex items-center justify-between">
              <h2 class="text-base sm:text-lg font-extrabold text-white">🔧 パーツ装備＆所持リスト</h2>
              <span class="text-xs text-slate-400">
                所持 ${state.ownedParts.length} / ${SHIP_PARTS.length}
              </span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              ${Object.values(SLOTS)
                .map((slot) => {
                  const eqId = state.equipped[slot.key];
                  const eqPart = eqId ? SHIP_PARTS.find((p) => p.id === eqId) : null;
                  return `
                    <div class="rounded-xl bg-slate-950/80 border border-cyan-400/25 p-3 flex flex-col gap-1">
                      <div class="text-xs font-extrabold text-cyan-200">${slot.icon} ${slot.label}</div>
                      <div class="text-sm font-bold text-white">
                        ${eqPart ? escapeHtml(eqPart.name) : '未装備'}
                      </div>
                      <div class="text-[11px] text-slate-400">
                        ${eqPart ? escapeHtml(eqPart.appearance) : 'ガチャでパーツを獲得して装備しましょう'}
                      </div>
                    </div>
                  `;
                })
                .join('')}
            </div>

            <div class="flex flex-col gap-2 max-h-80 overflow-y-auto custom-scroll pr-0.5">
              ${SHIP_PARTS.map((part) => {
                const owned = state.ownedParts.includes(part.id);
                const isEq = state.equipped[part.slot] === part.id;
                const rMeta = RARITIES[part.rarity];

                return `
                  <div class="rounded-xl p-3 border ${
                    owned ? rMeta.cardClass : 'border-slate-800 bg-slate-950/50 opacity-60'
                  } flex items-center justify-between gap-3">
                    <div class="min-w-0 flex flex-col gap-0.5">
                      <div class="flex items-center gap-2 flex-wrap">
                        <span class="font-hud text-[10px] px-1.5 py-0.5 rounded border ${
                          rMeta.badgeClass
                        }">${part.rarity}</span>
                        <span class="text-xs font-bold text-cyan-200">${SLOTS[part.slot].label}</span>
                        <span class="text-xs sm:text-sm font-extrabold text-white">${escapeHtml(
                          part.name
                        )}</span>
                      </div>
                      <div class="text-[11px] text-slate-300">${escapeHtml(part.appearance)}</div>
                      <div class="text-[11px] text-amber-300">
                        かけらボーナス: +${part.bonus.shardBonus} ✦
                      </div>
                    </div>
                    <div class="shrink-0">
                      ${
                        !owned
                          ? `<span class="text-[11px] font-bold text-slate-500">未所持</span>`
                          : isEq
                          ? `<span class="px-3 py-1.5 rounded-lg text-xs font-extrabold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40">装備中</span>`
                          : `<button type="button" onclick="equipPart('${part.id}')" class="px-3 py-1.5 rounded-lg text-xs font-extrabold bg-cyan-500/25 hover:bg-cyan-500/35 text-cyan-100 border border-cyan-300/45 transition cursor-pointer">装備する</button>`
                      }
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        </section>
      `;
    }

    /**
     * 星図鑑ページ描画
     */
    function renderDexPage() {
      return `
        ${renderNavTabs()}
        <section class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3">
          ${PLANETS.map((planet) => {
            const cleared = state.progress[planet.id]?.highestClearedStage || 0;
            const unlocked = cleared >= STAGES_PER_PLANET;

            return `
              <article class="cockpit-panel rounded-2xl p-4 flex flex-col justify-between gap-3 border ${
                unlocked ? 'border-amber-300/60' : 'border-slate-700/70'
              }">
                <div class="flex items-center justify-between gap-2">
                  <div>
                    <span class="text-[11px] font-extrabold px-2 py-0.5 rounded-full border ${
                      unlocked
                        ? 'bg-amber-400/20 text-amber-200 border-amber-300/50'
                        : 'bg-slate-800 text-slate-400 border-slate-700'
                    }">
                      ${unlocked ? '★ 図鑑登録済み' : `未登録（${cleared}/${STAGES_PER_PLANET}）`}
                    </span>
                    <h2 class="text-base font-extrabold text-white mt-1">${planet.name}</h2>
                    <div class="text-xs font-bold ${
                      unlocked ? 'text-cyan-200' : 'text-slate-400'
                    }">
                      ${unlocked ? `${planet.guardianName} — ${planet.guardianTitle}` : '？？？'}
                    </div>
                  </div>
                  <div class="${unlocked ? '' : 'grayscale opacity-35'}">
                    ${renderGuardianSvg(planet.id, 'w-20 h-20')}
                  </div>
                </div>

                <p class="text-xs text-slate-300 leading-relaxed">
                  ${
                    unlocked
                      ? planet.description
                      : 'この星の Stage 1 から Stage 10 まで順番にクリアすると、守護神獣の記録が解放されます。'
                  }
                </p>

                <button
                  type="button"
                  onclick="selectPlanetForExplore('${planet.id}')"
                  class="w-full py-2 px-3 rounded-xl text-xs font-extrabold bg-slate-900/90 hover:bg-slate-800 text-cyan-200 border border-cyan-400/35 transition cursor-pointer"
                >
                  ${planet.name} へ行く →
                </button>
              </article>
            `;
          }).join('')}
        </section>
      `;
    }

    /**
     * コックピット航行ログ描画
     */
    function renderLogs() {
      const listEl = document.getElementById('log-list');
      if (!listEl) return;

      const toneMap = {
        success: 'text-emerald-200 border-emerald-400/30 bg-emerald-950/35',
        warn: 'text-amber-200 border-amber-400/30 bg-amber-950/35',
        info: 'text-slate-200 border-slate-700/70 bg-slate-900/65'
      };

      const items = [...state.logs].reverse();
      listEl.innerHTML = items
        .map(
          (entry) => `
        <div class="px-2.5 py-1.5 rounded-lg border text-xs flex items-center justify-between gap-2 ${
          toneMap[entry.tone] || toneMap.info
        }">
          <span class="truncate">${escapeHtml(entry.text)}</span>
          <span class="font-hud text-[10px] opacity-70 shrink-0">${escapeHtml(entry.time)}</span>
        </div>
      `
        )
        .join('');
    }

    /**
     * メインページ描画
     */
    function renderPage() {
      const container = document.getElementById('page-container');
      if (!container) return;

      if (state.currentView === 'home') {
        container.innerHTML = renderHomePage();
      } else if (state.currentView === 'explore') {
        container.innerHTML = renderExplorePage();
      } else if (state.currentView === 'gacha') {
        container.innerHTML = renderGachaPage();
      } else if (state.currentView === 'dex') {
        container.innerHTML = renderDexPage();
      } else {
        container.innerHTML = renderStarMapPage();
      }

      container.classList.remove('page-enter');
      void container.offsetWidth;
      container.classList.add('page-enter');
    }

    /**
     * 全体描画
     */
    function renderAll() {
      renderTopHud();
      renderPage();
      renderLogs();
    }

    /**
     * HTMLエスケープヘルパー
     */
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function escapeAttr(str) {
      return escapeHtml(str).replace(/`/g, '&#96;');
    }

    /**
     * キーボードショートカット（謎解き画面で 1〜4 キーで解答）
     */
    window.addEventListener('keydown', (event) => {
      if (modalType) {
        if (event.key === 'Escape') {
          closeModal();
        }
        return;
      }
      if (state.currentView === 'explore' && !isAnswered) {
        if (event.key === '1') submitAnswer(0);
        else if (event.key === '2') submitAnswer(1);
        else if (event.key === '3') submitAnswer(2);
        else if (event.key === '4') submitAnswer(3);
      }
    });

    /**
     * 初期化起動
     */
    window.addEventListener('DOMContentLoaded', () => {
      initSpaceCanvas();
      if (state.currentView === 'explore') {
        prepareQuestionForStage(state.selectedPlanetId, state.selectedStageNumber);
      }
      renderAll();
    });
  </script>
</body>
</html>
