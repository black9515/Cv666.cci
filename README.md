# Cv666
.cc
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ArcadeHub — Mobile Mini-Game Portal</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #071e1e;
      color: #f8fafc;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes ticker {
      0% { transform: translateX(100%); }
      100% { transform: translateX(-100%); }
    }
    .animate-ticker {
      display: inline-block;
      white-space: nowrap;
      animation: ticker 18s linear infinite;
    }
  </style>
</head>
<body class="min-h-screen bg-[#061818] text-slate-100 flex justify-center">
  <!-- Mobile-First App Shell -->
  <div class="w-full max-w-md min-h-screen bg-[#0b2626] shadow-2xl flex flex-col relative pb-20 border-x border-teal-900/50">

    <!-- Top Header -->
    <header class="sticky top-0 z-30 bg-[#0d2e2e]/95 backdrop-blur border-b border-teal-800/60 px-3.5 py-2.5 flex items-center justify-between gap-2">
      <div class="flex items-center gap-2.5 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-yellow-600 text-slate-950 font-extrabold text-sm flex items-center justify-center shadow-md shrink-0">
          AH
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-1.5">
            <span class="font-extrabold text-base tracking-tight text-amber-400">ARCADE</span>
            <span class="font-extrabold text-base tracking-tight text-emerald-400">HUB</span>
          </div>
          <p class="text-[11px] text-teal-300/80 truncate">Free-to-Play Mini Games</p>
        </div>
      </div>

      <div id="auth-controls" class="flex items-center gap-2 shrink-0"></div>
    </header>

    <!-- Announcement Ticker -->
    <div class="bg-[#081f1f] border-b border-teal-900/70 px-3 py-1.5 flex items-center gap-2 overflow-hidden">
      <span class="text-amber-400 text-xs shrink-0">📢</span>
      <div class="overflow-hidden flex-1">
        <div class="animate-ticker text-xs text-teal-100/90 font-medium">
          স্বাগতম ArcadeHub-এ! প্রতিদিন ফ্রি বোনাস কয়েন সংগ্রহ করুন এবং মজার সব মিনি-গেম খেলুন। নতুন গেম শীঘ্রই আসছে!
        </div>
      </div>
    </div>

    <!-- Main Dynamic View -->
    <main id="main-content" class="flex-1 px-3.5 py-3.5 space-y-4 overflow-y-auto"></main>

    <!-- Bottom Navigation Bar -->
    <nav class="fixed bottom-0 w-full max-w-md z-30 bg-[#0a2222]/95 backdrop-blur border-t border-teal-800/70 px-2 py-1.5 grid grid-cols-5 items-end">
      <button type="button" data-nav="home" class="nav-btn flex flex-col items-center gap-0.5 py-1 text-xs font-medium transition">
        <span class="text-lg leading-none">🏠</span>
        <span>Home</span>
      </button>
      <button type="button" data-nav="events" class="nav-btn flex flex-col items-center gap-0.5 py-1 text-xs font-medium transition">
        <span class="text-lg leading-none">🎁</span>
        <span>Events</span>
      </button>
      <button type="button" data-nav="invite" class="nav-btn flex flex-col items-center gap-0.5 -mt-4 pb-1 text-xs font-semibold transition">
        <span class="w-11 h-11 rounded-full bg-gradient-to-br from-teal-400 to-emerald-500 text-slate-950 flex items-center justify-center shadow-lg border-4 border-[#0a2222] text-lg">🔗</span>
        <span class="mt-0.5">Invite</span>
      </button>
      <button type="button" data-nav="rewards" class="nav-btn flex flex-col items-center gap-0.5 py-1 text-xs font-medium transition">
        <span class="text-lg leading-none">🏅</span>
        <span>Rewards</span>
      </button>
      <button type="button" data-nav="profile" class="nav-btn flex flex-col items-center gap-0.5 py-1 text-xs font-medium transition">
        <span class="text-lg leading-none">👤</span>
        <span>Profile</span>
      </button>
    </nav>

    <!-- Modal Overlay (Auth / Playable Game) -->
    <div id="modal-overlay" class="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm hidden items-center justify-center p-4">
      <div id="modal-box" class="w-full max-w-sm rounded-2xl bg-[#0e2e2e] border border-teal-700/70 shadow-2xl overflow-hidden"></div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full bg-amber-400 text-slate-950 text-xs font-bold shadow-lg opacity-0 pointer-events-none transition-opacity duration-200"></div>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = 'arcade_hub_state_v1';

      const GAMES = [
        {
          id: 'sky_rocket',
          title: 'Sky Rocket',
          tag: 'HOT',
          category: 'arcade',
          icon: '🚀',
          gradient: 'from-rose-600 via-orange-500 to-amber-500',
          desc: 'Tap at the right moment to boost your rocket score!'
        },
        {
          id: 'lucky_wheel',
          title: 'Bonus Wheel',
          tag: 'FUN',
          category: 'arcade',
          icon: '🎡',
          gradient: 'from-emerald-600 via-teal-500 to-cyan-500',
          desc: 'Spin the free wheel to collect virtual fun coins.'
        },
        {
          id: 'treasure_flip',
          title: 'Treasure Flip',
          tag: 'NEW',
          category: 'puzzle',
          icon: '💎',
          gradient: 'from-indigo-600 via-violet-500 to-purple-500',
          desc: 'Pick the lucky chest to uncover hidden bonus points.'
        },
        {
          id: 'quick_math',
          title: 'Speed Math',
          tag: 'HOT',
          category: 'puzzle',
          icon: '⚡',
          gradient: 'from-amber-500 via-yellow-500 to-lime-500',
          desc: 'Solve quick equations to earn combo points.'
        },
        {
          id: 'dice_duel',
          title: 'Dice Duel',
          tag: 'CLASSIC',
          category: 'arcade',
          icon: '🎲',
          gradient: 'from-sky-600 via-blue-500 to-indigo-500',
          desc: 'Roll higher than the bot to win virtual trophies.'
        },
        {
          id: 'crown_tap',
          title: 'Crown Blitz',
          tag: 'TOP',
          category: 'arcade',
          icon: '👑',
          gradient: 'from-yellow-500 via-amber-500 to-orange-600',
          desc: 'Tap the target as fast as you can in 5 seconds!'
        }
      ];

      const BANNERS = [
        {
          badge: 'DAILY BONUS',
          title: 'CLAIM 500 FREE COINS',
          subtitle: 'Collect your daily virtual coins and try any mini-game!',
          cta: 'Claim Now',
          bg: 'from-emerald-700 via-teal-700 to-amber-600'
        },
        {
          badge: 'WEEKEND EVENT',
          title: 'DOUBLE SCORE RUSH',
          subtitle: 'Play Speed Math & Sky Rocket to unlock profile badges.',
          cta: 'Play Hot Games',
          bg: 'from-indigo-700 via-violet-700 to-fuchsia-600'
        },
        {
          badge: 'INVITE FRIENDS',
          title: 'SHARE & EARN BADGES',
          subtitle: 'Copy your invite code and challenge your friends.',
          cta: 'Go to Invite',
          bg: 'from-amber-600 via-orange-600 to-rose-600'
        }
      ];

      const defaultState = {
        activeNav: 'home',
        activeCategory: 'all',
        bannerIndex: 0,
        user: null,
        coins: 1200,
        gamesPlayed: 0,
        dailyClaimed: false,
        favorites: ['sky_rocket', 'treasure_flip'],
        claimedRewards: []
      };

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return structuredClone(defaultState);
          const parsed = JSON.parse(raw);
          return {
            ...structuredClone(defaultState),
            ...parsed,
            favorites: Array.isArray(parsed.favorites) ? parsed.favorites : ['sky_rocket'],
            claimedRewards: Array.isArray(parsed.claimedRewards) ? parsed.claimedRewards : []
          };
        } catch (e) {
          return structuredClone(defaultState);
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {}
      }

      let state = loadState();
      let toastTimer = null;
      let blitzTimer = null;

      const authControls = document.getElementById('auth-controls');
      const mainContent = document.getElementById('main-content');
      const modalOverlay = document.getElementById('modal-overlay');
      const modalBox = document.getElementById('modal-box');
      const toastEl = document.getElementById('toast');
      const navButtons = document.querySelectorAll('.nav-btn');

      function showToast(msg) {
        toastEl.textContent = msg;
        toastEl.classList.remove('opacity-0');
        toastEl.classList.add('opacity-100');
        if (toastTimer) clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastEl.classList.remove('opacity-100');
          toastEl.classList.add('opacity-0');
        }, 2200);
      }

      function closeModal() {
        if (blitzTimer) {
          clearInterval(blitzTimer);
          blitzTimer = null;
        }
        modalOverlay.classList.add('hidden');
        modalOverlay.classList.remove('flex');
        modalBox.innerHTML = '';
      }

      modalOverlay.addEventListener('click', (e) => {
        if (e.target === modalOverlay) closeModal();
      });

      function renderAuthControls() {
        if (state.user) {
          authControls.innerHTML = `
            <div class="flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-[#081f1f] border border-amber-500/40 text-xs font-bold text-amber-300">
              <span>🪙</span>
              <span>${state.coins.toLocaleString()}</span>
            </div>
            <button id="btn-logout" type="button" class="px-2.5 py-1.5 rounded-lg bg-teal-800/80 hover:bg-teal-700 text-xs font-semibold text-teal-100 transition">
              Logout
            </button>
          `;
          document.getElementById('btn-logout').addEventListener('click', () => {
            state.user = null;
            saveState();
            renderAll();
            showToast('Logged out');
          });
        } else {
          authControls.innerHTML = `
            <button id="btn-login" type="button" class="px-3 py-1.5 rounded-lg bg-teal-800/80 hover:bg-teal-700 text-xs font-semibold text-teal-100 border border-teal-600/50 transition">
              Login
            </button>
            <button id="btn-register" type="button" class="px-3 py-1.5 rounded-lg bg-gradient-to-r from-amber-400 to-yellow-500 hover:brightness-105 text-xs font-bold text-slate-950 transition shadow">
              Register
            </button>
          `;
          document.getElementById('btn-login').addEventListener('click', () => openAuthModal('login'));
          document.getElementById('btn-register').addEventListener('click', () => openAuthModal('register'));
        }
      }

      function openAuthModal(mode) {
        const isReg = mode === 'register';
        modalBox.innerHTML = `
          <div class="p-5 space-y-4">
            <div class="flex items-center justify-between">
              <h3 class="text-base font-bold text-amber-300">${isReg ? 'Create Player Account' : 'Player Login'}</h3>
              <button id="modal-close" type="button" class="text-teal-300 hover:text-white text-sm">✕</button>
            </div>
            <form id="auth-form" class="space-y-3">
              <div>
                <label class="block text-xs text-teal-200 mb-1">Username</label>
                <input id="auth-username" type="text" required placeholder="e.g. PlayerOne" class="w-full px-3 py-2 rounded-xl bg-[#071c1c] border border-teal-700 text-sm text-white focus:outline-none focus:ring-2 focus:ring-amber-400" />
              </div>
              <div>
                <label class="block text-xs text-teal-200 mb-1">PIN / Password</label>
                <input id="auth-pin" type="password" required placeholder="••••" class="w-full px-3 py-2 rounded-xl bg-[#071c1c] border border-teal-700 text-sm text-white focus:outline-none focus:ring-2 focus:ring-amber-400" />
              </div>
              <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-amber-400 to-yellow-500 text-slate-950 font-bold text-sm hover:brightness-105 transition">
                ${isReg ? 'Register & Get +200 Coins' : 'Login Now'}
              </button>
            </form>
          </div>
        `;
        modalOverlay.classList.remove('hidden');
        modalOverlay.classList.add('flex');
        document.getElementById('modal-close').addEventListener('click', closeModal);
        document.getElementById('auth-form').addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('auth-username').value.trim() || 'Player';
          state.user = { name };
          if (isReg) state.coins += 200;
          saveState();
          closeModal();
          renderAll();
          showToast(isReg ? `Welcome ${name}! +200 Bonus Coins` : `Welcome back, ${name}!`);
        });
      }

      function toggleFavorite(gameId) {
        if (state.favorites.includes(gameId)) {
          state.favorites = state.favorites.filter((id) => id !== gameId);
          showToast('Removed from Favorites');
        } else {
          state.favorites.push(gameId);
          showToast('Added to Favorites');
        }
        saveState();
        renderMain();
      }

      function openGameModal(game) {
        let bodyHtml = '';
        if (game.id === 'lucky_wheel') {
          bodyHtml = `
            <div class="text-center space-y-4">
              <div id="wheel-display" class="w-28 h-28 mx-auto rounded-full bg-gradient-to-br from-amber-400 to-emerald-500 flex items-center justify-center text-4xl shadow-lg border-4 border-teal-200/30">🎡</div>
              <p id="game-result" class="text-sm text-teal-100">Press Spin to win virtual coins!</p>
              <button id="play-action" type="button" class="w-full py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-sm transition">Spin Wheel</button>
            </div>
          `;
        } else if (game.id === 'dice_duel') {
          bodyHtml = `
            <div class="text-center space-y-4">
              <div class="flex justify-center gap-6 text-center">
                <div class="p-3 rounded-xl bg-[#071c1c] border border-teal-800 w-24">
                  <div class="text-[11px] text-teal-300">You</div>
                  <div id="dice-you" class="text-3xl font-bold mt-1">🎲</div>
                </div>
                <div class="p-3 rounded-xl bg-[#071c1c] border border-teal-800 w-24">
                  <div class="text-[11px] text-teal-300">Bot</div>
                  <div id="dice-bot" class="text-3xl font-bold mt-1">🤖</div>
                </div>
              </div>
              <p id="game-result" class="text-sm text-teal-100">Roll higher than the bot to earn +150 coins!</p>
              <button id="play-action" type="button" class="w-full py-2.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-bold text-sm transition">Roll Dice</button>
            </div>
          `;
        } else if (game.id === 'treasure_flip') {
          bodyHtml = `
            <div class="text-center space-y-4">
              <p id="game-result" class="text-sm text-teal-100">Pick one chest to reveal your virtual prize!</p>
              <div class="grid grid-cols-3 gap-2.5">
                <button type="button" class="chest-btn py-4 rounded-xl bg-[#071c1c] border border-amber-500/40 hover:border-amber-400 text-2xl transition">🧰</button>
                <button type="button" class="chest-btn py-4 rounded-xl bg-[#071c1c] border border-amber-500/40 hover:border-amber-400 text-2xl transition">🧰</button>
                <button type="button" class="chest-btn py-4 rounded-xl bg-[#071c1c] border border-amber-500/40 hover:border-amber-400 text-2xl transition">🧰</button>
              </div>
            </div>
          `;
        } else if (game.id === 'quick_math') {
          const a = Math.floor(Math.random() * 12) + 3;
          const b = Math.floor(Math.random() * 12) + 2;
          const ans = a + b;
          const opts = [ans, ans + 2, ans - 1].sort(() => Math.random() - 0.5);
          bodyHtml = `
            <div class="text-center space-y-4">
              <div class="text-3xl font-extrabold text-amber-300">${a} + ${b} = ?</div>
              <p id="game-result" class="text-xs text-teal-200">Pick the right answer for +100 virtual coins</p>
              <div class="grid grid-cols-3 gap-2">
                ${opts.map((o) => `<button type="button" data-ans="${o}" class="math-opt py-2.5 rounded-xl bg-[#071c1c] border border-teal-700 hover:border-amber-400 font-bold text-base transition">${o}</button>`).join('')}
              </div>
            </div>
          `;
          modalBox.dataset.mathAns = String(ans);
        } else {
          bodyHtml = `
            <div class="text-center space-y-4">
              <div class="text-4xl font-extrabold text-amber-300" id="blitz-score">0</div>
              <p id="game-result" class="text-sm text-teal-100">Tap the button 10 times to score +120 coins!</p>
              <button id="play-action" type="button" class="w-full py-3 rounded-xl bg-gradient-to-r from-amber-400 to-orange-500 text-slate-950 font-extrabold text-sm active:scale-95 transition">
                ${game.icon} TAP!
              </button>
            </div>
          `;
        }

        modalBox.innerHTML = `
          <div class="p-5 space-y-4">
            <div class="flex items-center justify-between border-b border-teal-800 pb-3">
              <div class="flex items-center gap-2">
                <span class="text-xl">${game.icon}</span>
                <h3 class="text-base font-bold text-white">${game.title}</h3>
              </div>
              <button id="modal-close" type="button" class="text-teal-300 hover:text-white text-sm">✕</button>
            </div>
            ${bodyHtml}
          </div>
        `;

        modalOverlay.classList.remove('hidden');
        modalOverlay.classList.add('flex');
        document.getElementById('modal-close').addEventListener('click', closeModal);

        if (game.id === 'lucky_wheel') {
          document.getElementById('play-action').addEventListener('click', () => {
            const prizes = [50, 100, 150, 250, 500];
            const won = prizes[Math.floor(Math.random() * prizes.length)];
            state.coins += won;
            state.gamesPlayed += 1;
            saveState();
            document.getElementById('game-result').textContent = `🎉 You won +${won} virtual coins!`;
            renderAuthControls();
          });
        } else if (game.id === 'dice_duel') {
          document.getElementById('play-action').addEventListener('click', () => {
            const you = Math.floor(Math.random() * 6) + 1;
            const bot = Math.floor(Math.random() * 6) + 1;
            document.getElementById('dice-you').textContent = String(you);
            document.getElementById('dice-bot').textContent = String(bot);
            state.gamesPlayed += 1;
            if (you > bot) {
              state.coins += 150;
              document.getElementById('game-result').textContent = '🏆 You win! +150 virtual coins';
            } else if (you === bot) {
              state.coins += 50;
              document.getElementById('game-result').textContent = '🤝 Draw! +50 virtual coins';
            } else {
              document.getElementById('game-result').textContent = '😅 Bot won this round. Try again!';
            }
            saveState();
            renderAuthControls();
          });
        } else if (game.id === 'treasure_flip') {
          document.querySelectorAll('.chest-btn').forEach((btn) => {
            btn.addEventListener('click', () => {
              const prizes = [80, 120, 300];
              const won = prizes[Math.floor(Math.random() * prizes.length)];
              btn.textContent = '💎';
              state.coins += won;
              state.gamesPlayed += 1;
              saveState();
              document.getElementById('game-result').textContent = `✨ Found +${won} virtual coins!`;
              renderAuthControls();
            });
          });
        } else if (game.id === 'quick_math') {
          document.querySelectorAll('.math-opt').forEach((btn) => {
            btn.addEventListener('click', () => {
              const picked = btn.getAttribute('data-ans');
              state.gamesPlayed += 1;
              if (picked === modalBox.dataset.mathAns) {
                state.coins += 100;
                document.getElementById('game-result').textContent = '✅ Correct! +100 virtual coins';
              } else {
                document.getElementById('game-result').textContent = `❌ Answer was ${modalBox.dataset.mathAns}`;
              }
              saveState();
              renderAuthControls();
            });
          });
        } else {
          let taps = 0;
          document.getElementById('play-action').addEventListener('click', () => {
            taps += 1;
            document.getElementById('blitz-score').textContent = String(taps);
            if (taps === 10) {
              state.coins += 120;
              state.gamesPlayed += 1;
              saveState();
              document.getElementById('game-result').textContent = '🔥 Goal reached! +120 virtual coins';
              renderAuthControls();
            }
          });
        }
      }

      function renderHome() {
        const banner = BANNERS[state.bannerIndex];
        const filteredGames = GAMES.filter((g) => {
          if (state.activeCategory === 'favorites') return state.favorites.includes(g.id);
          if (state.activeCategory === 'arcade') return g.category === 'arcade';
          if (state.activeCategory === 'puzzle') return g.category === 'puzzle';
          return true;
        });

        mainContent.innerHTML = `
          <!-- Promo / Feature Banner -->
          <section class="rounded-2xl bg-gradient-to-br ${banner.bg} p-4 shadow-lg border border-white/10 relative overflow-hidden">
            <div class="relative z-10 space-y-2">
              <span class="inline-block px-2.5 py-0.5 rounded-full bg-black/30 text-amber-300 text-[10px] font-bold tracking-wider">
                ${banner.badge}
              </span>
              <h2 class="text-xl font-extrabold tracking-tight text-white leading-tight">${banner.title}</h2>
              <p class="text-xs text-white/85 max-w-[85%]">${banner.subtitle}</p>
              <div class="pt-1 flex items-center justify-between">
                <button id="banner-cta" type="button" class="px-4 py-1.5 rounded-full bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold shadow transition">
                  ${banner.cta} ›
                </button>
                <div class="flex items-center gap-1.5">
                  ${BANNERS.map((_, i) => `
                    <button type="button" data-slide="${i}" class="banner-dot w-2 h-2 rounded-full transition ${i === state.bannerIndex ? 'bg-amber-300 w-4' : 'bg-white/40'}"></button>
                  `).join('')}
                </div>
              </div>
            </div>
          </section>

          <!-- Category Filter Pills -->
          <section class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
            <button type="button" data-cat="all" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 border transition ${state.activeCategory === 'all' ? 'bg-teal-600 border-teal-400 text-white shadow' : 'bg-[#0e2e2e] border-teal-800 text-teal-200'}">
              <span>🔥</span> HOT GAMES
            </button>
            <button type="button" data-cat="favorites" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 border transition ${state.activeCategory === 'favorites' ? 'bg-teal-600 border-teal-400 text-white shadow' : 'bg-[#0e2e2e] border-teal-800 text-teal-200'}">
              <span>❤️</span> FAVORITES (${state.favorites.length})
            </button>
            <button type="button" data-cat="arcade" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 border transition ${state.activeCategory === 'arcade' ? 'bg-teal-600 border-teal-400 text-white shadow' : 'bg-[#0e2e2e] border-teal-800 text-teal-200'}">
              <span>🕹️</span> ARCADE
            </button>
            <button type="button" data-cat="puzzle" class="cat-btn shrink-0 px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 border transition ${state.activeCategory === 'puzzle' ? 'bg-teal-600 border-teal-400 text-white shadow' : 'bg-[#0e2e2e] border-teal-800 text-teal-200'}">
              <span>🧩</span> PUZZLE
            </button>
          </section>

          <!-- Section Header -->
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-extrabold tracking-wide text-teal-200 uppercase">
              ${state.activeCategory === 'favorites' ? 'Your Favorites' : 'Featured Mini-Games'}
            </h3>
            <span class="text-xs text-teal-400 font-semibold">${filteredGames.length} Games</span>
          </div>

          <!-- Game Cards Grid -->
          <section class="grid grid-cols-3 gap-2.5">
            ${filteredGames.length === 0 ? `
              <div class="col-span-3 py-10 text-center rounded-2xl border border-dashed border-teal-800 text-xs text-teal-300">
                No games in this category yet. Tap ❤️ on any game to add it!
              </div>
            ` : filteredGames.map((game) => {
              const isFav = state.favorites.includes(game.id);
              return `
                <div class="group relative rounded-2xl bg-gradient-to-br ${game.gradient} p-2.5 h-36 flex flex-col justify-between shadow-md overflow-hidden border border-white/15">
                  <div class="flex items-start justify-between gap-1">
                    <span class="px-1.5 py-0.5 rounded bg-black/35 text-[9px] font-extrabold text-amber-300">${game.tag}</span>
                    <button type="button" data-fav="${game.id}" class="fav-btn w-6 h-6 rounded-full bg-black/35 flex items-center justify-center text-xs hover:scale-110 transition" aria-label="Favorite">
                      ${isFav ? '❤️' : '🤍'}
                    </button>
                  </div>

                  <div class="text-center my-auto">
                    <div class="text-3xl drop-shadow">${game.icon}</div>
                  </div>

                  <button type="button" data-play="${game.id}" class="play-btn w-full py-1 rounded-lg bg-black/45 hover:bg-black/65 text-[11px] font-bold text-white truncate px-1 transition">
                    ${game.title}
                  </button>
                </div>
              `;
            }).join('')}
          </section>
        `;

        document.getElementById('banner-cta').addEventListener('click', () => {
          if (state.bannerIndex === 0) {
            if (!state.dailyClaimed) {
              state.coins += 500;
              state.dailyClaimed = true;
              saveState();
              renderAuthControls();
              showToast('🎉 +500 Daily Virtual Coins Claimed!');
            } else {
              showToast('Daily bonus already claimed!');
            }
          } else if (state.bannerIndex === 1) {
            state.activeCategory = 'all';
            renderMain();
          } else {
            state.activeNav = 'invite';
            renderAll();
          }
        });

        document.querySelectorAll('.banner-dot').forEach((dot) => {
          dot.addEventListener('click', () => {
            state.bannerIndex = Number(dot.getAttribute('data-slide'));
            renderMain();
          });
        });

        document.querySelectorAll('.cat-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            state.activeCategory = btn.getAttribute('data-cat');
            renderMain();
          });
        });

        document.querySelectorAll('.fav-btn').forEach((btn) => {
          btn.addEventListener('click', (e) => {
            e.stopPropagation();
            toggleFavorite(btn.getAttribute('data-fav'));
          });
        });

        document.querySelectorAll('.play-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const game = GAMES.find((g) => g.id === btn.getAttribute('data-play'));
            if (game) openGameModal(game);
          });
        });
      }

      function renderEvents() {
        mainContent.innerHTML = `
          <div class="space-y-3">
            <h2 class="text-base font-extrabold text-amber-300">Daily Missions & Events</h2>
            <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-4 flex items-center justify-between gap-3">
              <div>
                <div class="text-sm font-bold">Daily Check-In Bonus</div>
                <div class="text-xs text-teal-300">Collect +500 virtual fun coins</div>
              </div>
              <button id="ev-daily" type="button" class="px-3.5 py-2 rounded-xl text-xs font-bold ${state.dailyClaimed ? 'bg-teal-900 text-teal-400' : 'bg-amber-400 text-slate-950'}">
                ${state.dailyClaimed ? 'Claimed' : 'Claim'}
              </button>
            </div>
            <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-4 flex items-center justify-between gap-3">
              <div>
                <div class="text-sm font-bold">Mini-Game Explorer</div>
                <div class="text-xs text-teal-300">Games played: ${state.gamesPlayed}</div>
              </div>
              <button id="ev-go-play" type="button" class="px-3.5 py-2 rounded-xl bg-teal-600 text-white text-xs font-bold">
                Play Now
              </button>
            </div>
          </div>
        `;
        document.getElementById('ev-daily').addEventListener('click', () => {
          if (!state.dailyClaimed) {
            state.coins += 500;
            state.dailyClaimed = true;
            saveState();
            renderAll();
            showToast('🎉 +500 Virtual Coins Claimed!');
          }
        });
        document.getElementById('ev-go-play').addEventListener('click', () => {
          state.activeNav = 'home';
          renderAll();
        });
      }

      function renderInvite() {
        const code = 'ARCADE-2026';
        mainContent.innerHTML = `
          <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-5 text-center space-y-4">
            <div class="text-4xl">🤝</div>
            <h2 class="text-lg font-extrabold text-amber-300">Invite Friends</h2>
            <p class="text-xs text-teal-200">Share your invite code so friends can join your ArcadeHub leaderboard.</p>
            <div class="px-4 py-3 rounded-xl bg-[#071c1c] border border-teal-700 font-mono text-sm font-bold tracking-widest text-emerald-300">
              ${code}
            </div>
            <button id="copy-invite" type="button" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-amber-400 to-yellow-500 text-slate-950 font-bold text-sm">
              Copy Invite Code
            </button>
          </div>
        `;
        document.getElementById('copy-invite').addEventListener('click', () => {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(code).then(() => showToast('Invite code copied!')).catch(() => fallbackCopy(code));
          } else {
            fallbackCopy(code);
          }
        });
      }

      function fallbackCopy(text) {
        const ta = document.createElement('textarea');
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); } catch (e) {}
        document.body.removeChild(ta);
        showToast('Invite code copied!');
      }

      function renderRewards() {
        const badges = [
          { id: 'b1', name: 'Rookie Star', cost: 300, icon: '⭐' },
          { id: 'b2', name: 'Speed Champ', cost: 800, icon: '🏆' },
          { id: 'b3', name: 'Royal Crown', cost: 1500, icon: '👑' }
        ];
        mainContent.innerHTML = `
          <div class="space-y-3">
            <div class="flex items-center justify-between">
              <h2 class="text-base font-extrabold text-amber-300">Virtual Badge Shop</h2>
              <span class="text-xs font-bold text-emerald-300">🪙 ${state.coins.toLocaleString()}</span>
            </div>
            ${badges.map((b) => {
              const owned = state.claimedRewards.includes(b.id);
              return `
                <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-4 flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <span class="text-2xl">${b.icon}</span>
                    <div>
                      <div class="text-sm font-bold">${b.name}</div>
                      <div class="text-xs text-amber-300">🪙 ${b.cost} Virtual Coins</div>
                    </div>
                  </div>
                  <button type="button" data-badge="${b.id}" data-cost="${b.cost}" class="unlock-badge px-3.5 py-2 rounded-xl text-xs font-bold ${owned ? 'bg-emerald-900/60 text-emerald-300' : 'bg-amber-400 text-slate-950'}">
                    ${owned ? 'Owned' : 'Unlock'}
                  </button>
                </div>
              `;
            }).join('')}
          </div>
        `;
        document.querySelectorAll('.unlock-badge').forEach((btn) => {
          btn.addEventListener('click', () => {
            const id = btn.getAttribute('data-badge');
            const cost = Number(btn.getAttribute('data-cost'));
            if (state.claimedRewards.includes(id)) return;
            if (state.coins < cost) {
              showToast('Not enough virtual coins! Play games to earn more.');
              return;
            }
            state.coins -= cost;
            state.claimedRewards.push(id);
            saveState();
            renderAll();
            showToast('🏅 Badge unlocked!');
          });
        });
      }

      function renderProfile() {
        mainContent.innerHTML = `
          <div class="space-y-4">
            <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-5 flex items-center gap-4">
              <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-400 to-teal-500 text-slate-950 font-extrabold text-xl flex items-center justify-center">
                ${state.user ? state.user.name[0].toUpperCase() : 'G'}
              </div>
              <div>
                <h2 class="text-base font-extrabold">${state.user ? state.user.name : 'Guest Player'}</h2>
                <p class="text-xs text-teal-300">Virtual Coins: 🪙 ${state.coins.toLocaleString()}</p>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-4 text-center">
                <div class="text-2xl font-extrabold text-amber-300">${state.gamesPlayed}</div>
                <div class="text-xs text-teal-300 mt-1">Games Played</div>
              </div>
              <div class="rounded-2xl bg-[#0e2e2e] border border-teal-800 p-4 text-center">
                <div class="text-2xl font-extrabold text-emerald-300">${state.claimedRewards.length}</div>
                <div class="text-xs text-teal-300 mt-1">Badges Owned</div>
              </div>
            </div>
          </div>
        `;
      }

      function renderNav() {
        navButtons.forEach((btn) => {
          const isActive = btn.getAttribute('data-nav') === state.activeNav;
          btn.classList.toggle('text-amber-400', isActive);
          btn.classList.toggle('text-teal-300/75', !isActive);
        });
      }

      function renderMain() {
        if (state.activeNav === 'home') renderHome();
        else if (state.activeNav === 'events') renderEvents();
        else if (state.activeNav === 'invite') renderInvite();
        else if (state.activeNav === 'rewards') renderRewards();
        else renderProfile();
      }

      function renderAll() {
        renderAuthControls();
        renderNav();
        renderMain();
      }

      navButtons.forEach((btn) => {
        btn.addEventListener('click', () => {
          state.activeNav = btn.getAttribute('data-nav');
          saveState();
          renderAll();
        });
      });

      renderAll();
    })();
  </script>
</body>
</html>
```