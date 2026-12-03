
DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wrin Diaz Bet | Free-to-Play Kenyan Virtual Sportsbook & Admin Arena</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        wrin: {
                            bg: '#0B1219',
                            card: '#131C26',
                            elevated: '#192533',
                            border: '#233244',
                            green: '#00E676',
                            greenDark: '#00C853',
                            gold: '#FFB300',
                            goldLight: '#FFD54F',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0B1219; }
        ::-webkit-scrollbar-thumb { background: #233244; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #334861; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

        @keyframes pulseLive {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.35; transform: scale(0.9); }
        }
        .live-dot { animation: pulseLive 1.4s infinite ease-in-out; }
    </style>
</head>
<body class="bg-wrin-bg text-slate-100 font-sans antialiased selection:bg-wrin-green selection:text-wrin-bg min-h-screen flex flex-col overflow-x-hidden">

    <!-- Toast Notifications Stack -->
    <div id="toast-container" class="fixed top-16 right-4 z-[70] flex flex-col gap-2 pointer-events-none max-w-sm w-full px-4 sm:px-0"></div>

    <!-- ===================================================================== -->
    <!-- 1. AUTHENTICATION & PARTICIPANT LOGIN GATE                            -->
    <!-- ===================================================================== -->
    <div id="auth-screen" class="min-h-screen flex items-center justify-center p-4 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-[#0f2922] via-wrin-bg to-wrin-bg">
        <div class="w-full max-w-md bg-wrin-card border border-wrin-border rounded-3xl shadow-2xl overflow-hidden">
            <!-- Brand Header -->
            <div class="bg-gradient-to-r from-[#0e261f] via-[#132d25] to-[#262011] p-6 text-center border-b border-wrin-border">
                <div class="inline-flex items-center gap-1.5 bg-wrin-green/15 border border-wrin-green/40 text-wrin-green text-[11px] font-extrabold uppercase tracking-widest px-3 py-1 rounded-full mb-3">
                    <i class="fa-solid fa-shield-halved"></i> ARENA • FREE-TO-PLAY VIRTUAL PTS
                </div>
                <div class="flex items-center justify-center gap-2.5">
                    <div class="w-11 h-11 rounded-2xl bg-wrin-green text-wrin-bg flex items-center justify-center font-black text-xl shadow-lg shadow-wrin-green/25">
                        <i class="fa-solid fa-bolt"></i>
                    </div>
                    <div class="text-left">
                        <h1 class="text-2xl sm:text-3xl font-black tracking-tight text-white leading-none">
                            WRIN DIAZ <span class="text-wrin-green">BET</span>
                        </h1>
                        <span class="text-[10px] font-extrabold uppercase tracking-[0.2em] text-wrin-gold">Kenyan Virtual Sportsbook</span>
                    </div>
                </div>
                <p class="text-xs text-slate-300 mt-3 leading-relaxed">
                    Predict Kenyan & global fixtures using free Virtual Points (<strong class="text-wrin-green">PTS</strong>). No real money wagering.
                </p>
            </div>

            <!-- Login / Register Switcher -->
            <div class="p-6">
                <div class="grid grid-cols-3 bg-wrin-bg p-1 rounded-xl border border-wrin-border mb-5 gap-1">
                    <button id="auth-tab-login" onclick="switchAuthMode('login')" class="py-2 rounded-lg text-xs font-extrabold transition-all bg-wrin-green text-wrin-bg">
                        Player Login
                    </button>
                    <button id="auth-tab-register" onclick="switchAuthMode('register')" class="py-2 rounded-lg text-xs font-extrabold transition-all text-slate-400 hover:text-white">
                        Register
                    </button>
                    <button id="auth-tab-admin" onclick="switchAuthMode('admin')" class="py-2 rounded-lg text-xs font-extrabold transition-all text-wrin-gold hover:bg-wrin-gold/10">
                        <i class="fa-solid fa-crown mr-1"></i>Admin
                    </button>
                </div>

                <!-- PARTICIPANT / ADMIN LOGIN FORM -->
                <form id="login-form" onsubmit="handleLogin(event)" class="flex flex-col gap-3.5">
                    <div id="admin-mode-banner" class="hidden bg-wrin-gold/15 border border-wrin-gold/40 rounded-xl px-3.5 py-2 text-xs text-wrin-goldLight font-semibold flex items-center gap-2">
                        <i class="fa-solid fa-crown text-wrin-gold"></i>
                        <span>Admin Host Login Mode (Default: <strong>admin</strong> / PIN <strong>1234</strong>)</span>
                    </div>
                    <div>
                        <label class="block text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">Username / Nickname</label>
                        <div class="relative">
                            <i class="fa-solid fa-user absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                            <input type="text" id="login-username" required placeholder="Enter username..." class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-9 pr-4 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                    </div>
                    <div>
                        <label class="block text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">4-Digit PIN / Password</label>
                        <div class="relative">
                            <i class="fa-solid fa-lock absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                            <input type="password" id="login-pin" required placeholder="Enter 4-digit PIN..." class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-9 pr-4 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                    </div>
                    <button type="submit" id="login-submit-btn" class="mt-1 w-full bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-sm py-3 rounded-xl transition-all shadow-lg shadow-wrin-green/20 active:scale-[0.99]">
                        Enter Wrin Diaz Bet <i class="fa-solid fa-arrow-right ml-1"></i>
                    </button>
                </form>

                <!-- PARTICIPANT REGISTER FORM -->
                <form id="register-form" onsubmit="handleRegister(event)" class="hidden flex-col gap-3.5">
                    <div id="reg-closed-notice" class="hidden bg-red-500/15 border border-red-500/40 text-red-300 text-xs font-semibold p-3 rounded-xl">
                        <i class="fa-solid fa-lock mr-1.5"></i>New participant registrations are currently paused by the Admin.
                    </div>
                    <div>
                        <label class="block text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">Choose Nickname / Username</label>
                        <div class="relative">
                            <i class="fa-solid fa-at absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                            <input type="text" id="reg-username" required minlength="3" maxlength="20" placeholder="e.g., nairobi_king" class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-9 pr-4 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                    </div>
                    <div>
                        <label class="block text-[11px] font-extrabold uppercase tracking-wider text-slate-400 mb-1.5">Create 4-Digit PIN</label>
                        <div class="relative">
                            <i class="fa-solid fa-key absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                            <input type="password" id="reg-pin" required minlength="4" maxlength="12" placeholder="4-digit PIN (e.g. 2540)" class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-9 pr-4 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                    </div>
                    <div class="bg-wrin-bg border border-wrin-border rounded-xl p-3 text-xs text-slate-300 flex items-center justify-between">
                        <span>Welcome Bonus Allocation:</span>
                        <span id="reg-welcome-pts" class="font-mono font-extrabold text-wrin-green">5,000 PTS</span>
                    </div>
                    <button type="submit" id="reg-submit-btn" class="mt-1 w-full bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-sm py-3 rounded-xl transition-all shadow-lg shadow-wrin-green/20 active:scale-[0.99]">
                        Create Free Account <i class="fa-solid fa-user-plus ml-1"></i>
                    </button>
                </form>

                <!-- 1-CLICK DEMO LOGIN BUTTONS -->
                <div class="mt-6 pt-5 border-t border-wrin-border">
                    <p class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400 text-center mb-3">
                        Instant 1-Click Demo Access
                    </p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <button type="button" onclick="quickLogin('kipchoge_fan')" class="bg-wrin-elevated hover:bg-slate-800 border border-wrin-border hover:border-wrin-green/50 rounded-xl p-3 text-left transition-all group">
                            <div class="flex items-center justify-between">
                                <span class="text-[11px] font-extrabold uppercase text-wrin-green">Demo Participant</span>
                                <i class="fa-solid fa-user-check text-wrin-green text-xs"></i>
                            </div>
                            <div class="text-xs font-mono font-bold text-white mt-0.5">kipchoge_fan</div>
                        </button>
                        <button type="button" onclick="quickLogin('admin')" class="bg-wrin-elevated hover:bg-slate-800 border border-wrin-gold/40 hover:border-wrin-gold rounded-xl p-3 text-left transition-all group">
                            <div class="flex items-center justify-between">
                                <span class="text-[11px] font-extrabold uppercase text-wrin-gold">Demo Admin</span>
                                <i class="fa-solid fa-crown text-wrin-gold text-xs"></i>
                            </div>
                            <div class="text-xs font-mono font-bold text-white mt-0.5">admin</div>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 2. MAIN APPLICATION SHELL (AUTHENTICATED VIEW)                        -->
    <!-- ===================================================================== -->
    <div id="app-shell" class="hidden flex-col min-h-screen">

        <!-- Top Free-to-Play Strip -->
        <div class="bg-wrin-card border-b border-wrin-border text-[11px] sm:text-xs text-slate-300 py-1.5 px-4 flex items-center justify-center gap-2 text-center">
            <span class="inline-block w-2 h-2 rounded-full bg-wrin-green"></span>
            <span><strong class="text-wrin-green font-extrabold">WRIN DIAZ BET ARENA:</strong> Free-to-Play Virtual Points (<strong class="text-white">PTS</strong>) Competition • Zero Real Money Involved.</span>
        </div>

        <!-- Sticky Top Header -->
        <header class="sticky top-0 z-40 bg-wrin-card/95 backdrop-blur border-b border-wrin-border shadow-lg">
            <div class="max-w-[1440px] mx-auto px-3 sm:px-6 h-16 flex items-center justify-between gap-2">

                <!-- Brand Logo + Navigation Tabs -->
                <div class="flex items-center gap-5">
                    <a href="#" onclick="switchMainView('sports'); return false;" class="flex items-center gap-2.5 group">
                        <div class="w-9 h-9 sm:w-10 sm:h-10 rounded-xl bg-wrin-green text-wrin-bg flex items-center justify-center font-black text-lg shadow-md shadow-wrin-green/20 group-hover:scale-105 transition-transform">
                            <i class="fa-solid fa-bolt"></i>
                        </div>
                        <div class="flex flex-col">
                            <div class="flex items-center gap-1.5">
                                <span class="text-base sm:text-xl font-black tracking-tight leading-none text-white">WRIN DIAZ <span class="text-wrin-green">BET</span></span>
                                <span class="hidden sm:inline-block bg-wrin-gold/20 border border-wrin-gold/40 text-wrin-gold text-[9px] font-black uppercase px-1.5 py-0.5 rounded">ARENA</span>
                            </div>
                            <span class="text-[10px] font-bold uppercase tracking-widest text-slate-400">Free-to-Play Sportsbook</span>
                        </div>
                    </a>

                    <!-- Desktop Nav Tabs -->
                    <nav class="hidden lg:flex items-center gap-1 bg-wrin-bg p-1 rounded-xl border border-wrin-border">
                        <button onclick="switchMainView('sports')" id="d-tab-sports" class="main-nav-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold transition-all bg-wrin-green text-wrin-bg">
                            <i class="fa-solid fa-futbol mr-1.5"></i>Sports
                        </button>
                        <button onclick="switchMainView('live')" id="d-tab-live" class="main-nav-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-slate-300 hover:text-white transition-all flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-red-500 live-dot"></span>Live
                            <span id="live-count-badge" class="bg-wrin-elevated text-slate-200 px-1.5 py-0.2 rounded text-[10px] font-mono">0</span>
                        </button>
                        <button onclick="switchMainView('leaderboard')" id="d-tab-leaderboard" class="main-nav-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-slate-300 hover:text-white transition-all">
                            <i class="fa-solid fa-trophy text-wrin-gold mr-1.5"></i>Leaderboard
                        </button>
                        <button onclick="switchMainView('mybets')" id="d-tab-mybets" class="main-nav-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-slate-300 hover:text-white transition-all flex items-center gap-1.5">
                            <i class="fa-solid fa-receipt mr-1"></i>My Bets
                            <span id="d-open-bets-badge" class="hidden bg-wrin-gold text-wrin-bg font-black px-1.5 rounded-full text-[10px]">0</span>
                        </button>
                        <button onclick="switchMainView('admin')" id="d-tab-admin" class="hidden main-nav-btn px-3.5 py-1.5 rounded-lg text-xs font-extrabold text-wrin-gold hover:bg-wrin-gold/15 border border-wrin-gold/40 transition-all">
                            <i class="fa-solid fa-crown mr-1.5"></i>Admin Panel
                        </button>
                    </nav>
                </div>

                <!-- Right: User PTS Wallet & Logout/Switch -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <div class="bg-wrin-bg border border-wrin-border rounded-xl px-3 py-1.5 flex items-center gap-2.5">
                        <div class="flex flex-col text-right">
                            <span id="header-user-label" class="text-[10px] font-bold text-slate-400">@participant</span>
                            <span id="header-pts-label" class="font-mono font-extrabold text-xs sm:text-sm text-wrin-green">5,000 PTS</span>
                        </div>
                        <div class="w-7 h-7 rounded-lg bg-wrin-green/15 text-wrin-green flex items-center justify-center text-xs">
                            <i class="fa-solid fa-coins"></i>
                        </div>
                    </div>

                    <button onclick="logoutUser()" title="Switch Account / Logout" class="bg-wrin-elevated hover:bg-red-500/20 hover:text-red-400 border border-wrin-border text-slate-200 text-xs font-extrabold px-3 py-2 rounded-xl transition-colors flex items-center gap-1.5">
                        <i class="fa-solid fa-right-from-bracket"></i>
                        <span class="hidden sm:inline">Logout</span>
                    </button>
                </div>
            </div>

            <!-- Mobile Sub-Header Nav Bar -->
            <div class="lg:hidden flex items-center justify-between border-t border-wrin-border bg-wrin-card px-2 py-1.5 gap-1 overflow-x-auto no-scrollbar">
                <button onclick="switchMainView('sports')" id="m-tab-sports" class="m-nav-btn flex-1 py-1.5 px-2 rounded-lg text-[11px] font-extrabold text-center bg-wrin-green text-wrin-bg whitespace-nowrap">
                    Sports
                </button>
                <button onclick="switchMainView('live')" id="m-tab-live" class="m-nav-btn flex-1 py-1.5 px-2 rounded-lg text-[11px] font-extrabold text-center text-slate-300 flex items-center justify-center gap-1 whitespace-nowrap">
                    <span class="w-1.5 h-1.5 rounded-full bg-red-500 live-dot"></span>Live
                </button>
                <button onclick="switchMainView('leaderboard')" id="m-tab-leaderboard" class="m-nav-btn flex-1 py-1.5 px-2 rounded-lg text-[11px] font-extrabold text-center text-slate-300 whitespace-nowrap">
                    Leaderboard
                </button>
                <button onclick="switchMainView('mybets')" id="m-tab-mybets" class="m-nav-btn flex-1 py-1.5 px-2 rounded-lg text-[11px] font-extrabold text-center text-slate-300 flex items-center justify-center gap-1 whitespace-nowrap">
                    My Bets <span id="m-open-bets-badge" class="hidden bg-wrin-gold text-wrin-bg text-[9px] font-black px-1.5 rounded-full">0</span>
                </button>
                <button onclick="switchMainView('admin')" id="m-tab-admin" class="hidden m-nav-btn flex-1 py-1.5 px-2 rounded-lg text-[11px] font-extrabold text-center text-wrin-gold border border-wrin-gold/40 whitespace-nowrap">
                    <i class="fa-solid fa-crown mr-1"></i>Admin
                </button>
            </div>
        </header>

        <!-- ================================================================= -->
        <!-- 3. PARTICIPANT SPORTSBOOK WORKSPACE (3-COLUMN GRID)               -->
        <!-- ================================================================= -->
        <div id="sportsbook-workspace" class="max-w-[1440px] w-full mx-auto px-3 sm:px-6 py-4 flex-1 grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">

            <!-- LEFT SIDEBAR: Sports & Top Leagues -->
            <aside class="lg:col-span-3 xl:col-span-2 flex flex-col gap-4">
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-3">
                    <h2 class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400 px-2 mb-2 hidden lg:block">Sports</h2>
                    <div id="sport-filter-list" class="flex lg:flex-col gap-1.5 overflow-x-auto no-scrollbar"></div>
                </div>

                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-3 hidden lg:block">
                    <div class="flex items-center justify-between px-2 mb-2">
                        <h2 class="text-[11px] font-extrabold uppercase tracking-wider text-slate-400">Top Leagues</h2>
                        <button onclick="setLeagueFilter('ALL')" class="text-[11px] text-wrin-green hover:underline font-bold">Reset</button>
                    </div>
                    <div id="league-filter-list" class="flex flex-col gap-1"></div>
                </div>
            </aside>

            <!-- CENTER COLUMN: Matches / Leaderboard / My Bets -->
            <main class="lg:col-span-6 xl:col-span-7 flex flex-col gap-4 pb-24 lg:pb-8">

                <!-- VIEW A: SPORTS & LIVE FIXTURES -->
                <div id="view-sports" class="flex flex-col gap-4">
                    <!-- Arena Promo Banner -->
                    <div class="rounded-2xl bg-gradient-to-r from-[#0e2920] via-[#13352a] to-[#29210e] border border-wrin-green/30 p-4 sm:p-5 shadow-lg flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div>
                            <span class="inline-flex items-center gap-1.5 bg-wrin-gold text-wrin-bg text-[10px] font-black uppercase tracking-wider px-2.5 py-0.5 rounded-full mb-2">
                                <i class="fa-solid fa-fire"></i> Wrin Diaz Multibet Boost
                            </span>
                            <h2 class="text-lg sm:text-xl font-black text-white leading-tight">
                                Stack 3+ Picks for up to <span class="text-wrin-green">+30% BONUS PTS</span>!
                            </h2>
                            <p class="text-xs text-slate-300 mt-1">
                                Predict FKF Premier League & European clashes. Climb the Leaderboard to #1!
                            </p>
                        </div>
                        <button onclick="switchMainView('leaderboard')" class="shrink-0 bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-xs px-4 py-2.5 rounded-xl transition-all shadow self-start sm:self-center">
                            Leaderboard <i class="fa-solid fa-trophy ml-1"></i>
                        </button>
                    </div>

                    <!-- Search & Mobile League Selector -->
                    <div class="bg-wrin-card border border-wrin-border rounded-2xl p-3 flex flex-col sm:flex-row gap-2.5">
                        <div class="relative flex-1">
                            <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500 text-xs"></i>
                            <input type="text" id="match-search-input" oninput="renderMatchesFeed()" placeholder="Search teams or leagues (e.g., Gor Mahia, Arsenal, Lakers)..." class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-9 pr-4 py-2 text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none">
                        </div>
                        <select id="mobile-league-dropdown" onchange="setLeagueFilter(this.value)" class="lg:hidden bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-xs font-bold text-slate-200 focus:outline-none">
                            <option value="ALL">All Top Leagues</option>
                            <option value="FKF Premier League">🇰🇪 FKF Premier League</option>
                            <option value="Premier League">🏴󠁧󠁢󠁥󠁮󠁧󠁿 Premier League</option>
                            <option value="UEFA Champions League">🇪🇺 UEFA Champions League</option>
                            <option value="La Liga">🇪🇸 La Liga</option>
                            <option value="Serie A">🇮🇹 Serie A</option>
                        </select>
                    </div>

                    <!-- Matches Section Header -->
                    <div class="flex items-center justify-between px-1">
                        <h3 id="matches-section-title" class="text-sm sm:text-base font-black text-white flex items-center gap-2">
                            <i class="fa-solid fa-bolt text-wrin-green"></i> Featured Fixtures
                        </h3>
                        <span id="matches-count-label" class="text-xs text-slate-400 font-semibold">0 fixtures</span>
                    </div>

                    <!-- Match Cards Container -->
                    <div id="matches-feed-container" class="flex flex-col gap-3"></div>
                </div>

                <!-- VIEW B: LIVE LEADERBOARD -->
                <div id="view-leaderboard" class="hidden flex-col gap-4">
                    <div class="bg-gradient-to-r from-wrin-elevated to-wrin-card border border-wrin-gold/30 rounded-2xl p-5 flex items-center justify-between">
                        <div>
                            <span class="text-[11px] font-extrabold uppercase tracking-wider text-wrin-gold">Wrin Diaz Bet Standings</span>
                            <h2 class="text-xl sm:text-2xl font-black text-white mt-0.5">Arena Leaderboard</h2>
                            <p class="text-xs text-slate-300 mt-1">Participants ranked by Virtual Points balance, net profit, and win rate.</p>
                        </div>
                        <div class="w-12 h-12 rounded-2xl bg-wrin-gold/15 border border-wrin-gold/40 text-wrin-gold flex items-center justify-center text-2xl shrink-0">
                            <i class="fa-solid fa-trophy"></i>
                        </div>
                    </div>

                    <div class="bg-wrin-card border border-wrin-border rounded-2xl overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left border-collapse">
                                <thead>
                                    <tr class="bg-wrin-elevated border-b border-wrin-border text-[11px] font-extrabold uppercase tracking-wider text-slate-400">
                                        <th class="py-3 px-4">Rank</th>
                                        <th class="py-3 px-4">Participant</th>
                                        <th class="py-3 px-4 text-center">W / L</th>
                                        <th class="py-3 px-4 text-center">Win Rate</th>
                                        <th class="py-3 px-4 text-right">Net Profit</th>
                                        <th class="py-3 px-4 text-right">Balance</th>
                                    </tr>
                                </thead>
                                <tbody id="leaderboard-tbody" class="divide-y divide-wrin-border text-xs sm:text-sm"></tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <!-- VIEW C: MY BETS -->
                <div id="view-mybets" class="hidden flex-col gap-4">
                    <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
                        <div>
                            <h2 class="text-lg font-black text-white flex items-center gap-2">
                                <i class="fa-solid fa-receipt text-wrin-green"></i> My Bet Tickets
                            </h2>
                            <p class="text-xs text-slate-400">Inspect leg-by-leg statuses and Admin-settled payouts.</p>
                        </div>
                        <div class="flex gap-1 bg-wrin-bg p-1 rounded-xl border border-wrin-border">
                            <button onclick="filterMyBets('ALL')" id="bet-filter-ALL" class="bet-subfilter px-3 py-1 rounded-lg text-xs font-extrabold bg-wrin-green text-wrin-bg">All</button>
                            <button onclick="filterMyBets('PENDING')" id="bet-filter-PENDING" class="bet-subfilter px-3 py-1 rounded-lg text-xs font-extrabold text-slate-400 hover:text-white">Open</button>
                            <button onclick="filterMyBets('WON')" id="bet-filter-WON" class="bet-subfilter px-3 py-1 rounded-lg text-xs font-extrabold text-slate-400 hover:text-white">Won</button>
                            <button onclick="filterMyBets('LOST')" id="bet-filter-LOST" class="bet-subfilter px-3 py-1 rounded-lg text-xs font-extrabold text-slate-400 hover:text-white">Lost</button>
                        </div>
                    </div>

                    <div id="mybets-list-container" class="flex flex-col gap-3"></div>
                </div>

            </main>

            <!-- RIGHT SIDEBAR: STICKY MULTIBET SLIP (DESKTOP) -->
            <aside class="hidden lg:block lg:col-span-3 sticky top-20">
                <div id="desktop-betslip-container" class="bg-wrin-card border border-wrin-border rounded-2xl shadow-xl overflow-hidden flex flex-col max-h-[calc(100vh-6rem)]"></div>
            </aside>

        </div>

        <!-- ================================================================= -->
        <!-- 4. FULL ADMIN CONTROL PANEL (ADMIN ACCOUNT ONLY)                  -->
        <!-- ================================================================= -->
        <div id="admin-workspace" class="hidden max-w-[1440px] w-full mx-auto px-3 sm:px-6 py-5 flex-1 flex-col gap-5 pb-12">

            <!-- Admin Header Banner -->
            <div class="bg-gradient-to-r from-[#29200c] via-wrin-card to-wrin-card border border-wrin-gold/40 rounded-2xl p-5 flex flex-col md:flex-row md:items-center justify-between gap-4 shadow-lg">
                <div>
                    <div class="inline-flex items-center gap-1.5 bg-wrin-gold/20 text-wrin-gold text-[11px] font-black uppercase tracking-wider px-2.5 py-0.5 rounded-full mb-1.5">
                        <i class="fa-solid fa-crown"></i> Wrin Diaz Bet Host Command Center
                    </div>
                    <h1 class="text-xl sm:text-2xl font-black text-white">Admin Control Panel</h1>
                    <p class="text-xs text-slate-300 mt-0.5">Manage fixtures & live odds, settle final scores (auto-paying winners), and control participant points & PINs.</p>
                </div>
                <button onclick="switchMainView('sports')" class="self-start md:self-center bg-wrin-elevated hover:bg-slate-800 border border-wrin-border text-white text-xs font-extrabold px-4 py-2.5 rounded-xl transition-colors flex items-center gap-2">
                    <i class="fa-solid fa-arrow-left text-wrin-green"></i> Back to Sportsbook
                </button>
            </div>

            <!-- Admin KPI Strip -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4">
                    <span class="text-[11px] font-extrabold uppercase text-slate-400">Active Fixtures</span>
                    <div id="admin-kpi-matches" class="font-mono font-black text-2xl text-white mt-1">0</div>
                </div>
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4">
                    <span class="text-[11px] font-extrabold uppercase text-slate-400">Open Tickets</span>
                    <div id="admin-kpi-openbets" class="font-mono font-black text-2xl text-wrin-gold mt-1">0</div>
                </div>
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4">
                    <span class="text-[11px] font-extrabold uppercase text-slate-400">Participants</span>
                    <div id="admin-kpi-users" class="font-mono font-black text-2xl text-wrin-green mt-1">0</div>
                </div>
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4">
                    <span class="text-[11px] font-extrabold uppercase text-slate-400">Signup Bonus</span>
                    <div id="admin-kpi-bonus" class="font-mono font-black text-2xl text-sky-400 mt-1">5,000 PTS</div>
                </div>
            </div>

            <!-- Admin Sub-Tabs -->
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar bg-wrin-card border border-wrin-border p-1.5 rounded-2xl">
                <button onclick="switchAdminTab('fixtures')" id="adm-tab-fixtures" class="adm-tab-btn px-4 py-2.5 rounded-xl text-xs font-extrabold transition-all bg-wrin-gold text-wrin-bg whitespace-nowrap">
                    <i class="fa-solid fa-futbol mr-1.5"></i>1. Fixtures & Live Odds
                </button>
                <button onclick="switchAdminTab('settle')" id="adm-tab-settle" class="adm-tab-btn px-4 py-2.5 rounded-xl text-xs font-extrabold transition-all text-slate-300 hover:text-white whitespace-nowrap">
                    <i class="fa-solid fa-gavel mr-1.5"></i>2. Match Settlement Engine
                </button>
                <button onclick="switchAdminTab('users')" id="adm-tab-users" class="adm-tab-btn px-4 py-2.5 rounded-xl text-xs font-extrabold transition-all text-slate-300 hover:text-white whitespace-nowrap">
                    <i class="fa-solid fa-users-gear mr-1.5"></i>3. Participants & Points
                </button>
                <button onclick="switchAdminTab('settings')" id="adm-tab-settings" class="adm-tab-btn px-4 py-2.5 rounded-xl text-xs font-extrabold transition-all text-slate-300 hover:text-white whitespace-nowrap">
                    <i class="fa-solid fa-sliders mr-1.5"></i>4. Platform Settings
                </button>
            </div>

            <!-- ADMIN TAB 1: FIXTURES & LIVE ODDS MANAGER -->
            <div id="admin-panel-fixtures" class="grid grid-cols-1 xl:grid-cols-12 gap-5 items-start">
                <!-- Create Match Form -->
                <div class="xl:col-span-4 bg-wrin-card border border-wrin-border rounded-2xl p-5">
                    <h3 class="text-base font-black text-white mb-3 flex items-center gap-2">
                        <i class="fa-solid fa-plus-circle text-wrin-green"></i> Create Custom Fixture
                    </h3>
                    <form onsubmit="adminAddMatch(event)" class="flex flex-col gap-3 text-xs">
                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">Sport</label>
                                <select id="new-match-sport" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white font-semibold">
                                    <option value="Football">Football</option>
                                    <option value="Basketball">Basketball</option>
                                    <option value="Tennis">Tennis</option>
                                    <option value="Rugby">Rugby</option>
                                    <option value="eSports">eSports</option>
                                </select>
                            </div>
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">League</label>
                                <input type="text" id="new-match-league" required value="FKF Premier League" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white">
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">Home Team</label>
                                <input type="text" id="new-match-home" required placeholder="e.g., Shabana FC" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white">
                            </div>
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">Away Team</label>
                                <input type="text" id="new-match-away" required placeholder="e.g., Bandari FC" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white">
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">Kickoff Time / Clock</label>
                                <input type="text" id="new-match-time" required value="Today, 19:00" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white">
                            </div>
                            <div>
                                <label class="block font-bold text-slate-400 mb-1">Status</label>
                                <select id="new-match-status" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3 py-2 text-white font-semibold">
                                    <option value="UPCOMING">Upcoming</option>
                                    <option value="LIVE">Live In-Play</option>
                                    <option value="LOCKED">Locked (Suspended)</option>
                                </select>
                            </div>
                        </div>

                        <div class="border-t border-wrin-border pt-2">
                            <span class="block font-bold text-wrin-green mb-1.5">1X2 Main Odds</span>
                            <div class="grid grid-cols-3 gap-2">
                                <div>
                                    <label class="text-[10px] text-slate-400">Home (1)</label>
                                    <input type="number" step="0.01" min="1.01" id="new-odd-1" required value="2.10" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2.5 py-1.5 font-mono text-white">
                                </div>
                                <div>
                                    <label class="text-[10px] text-slate-400">Draw (X)</label>
                                    <input type="number" step="0.01" min="0" id="new-odd-x" value="3.25" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2.5 py-1.5 font-mono text-white">
                                </div>
                                <div>
                                    <label class="text-[10px] text-slate-400">Away (2)</label>
                                    <input type="number" step="0.01" min="1.01" id="new-odd-2" required value="3.40" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2.5 py-1.5 font-mono text-white">
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-2 gap-3 border-t border-wrin-border pt-2">
                            <div>
                                <span class="block font-bold text-slate-300 mb-1">O/U 2.5 Odds</span>
                                <div class="grid grid-cols-2 gap-1.5">
                                    <input type="number" step="0.01" min="1.01" id="new-odd-over" value="1.85" title="Over 2.5" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2 py-1.5 font-mono text-white">
                                    <input type="number" step="0.01" min="1.01" id="new-odd-under" value="1.95" title="Under 2.5" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2 py-1.5 font-mono text-white">
                                </div>
                            </div>
                            <div>
                                <span class="block font-bold text-slate-300 mb-1">GG / NG Odds</span>
                                <div class="grid grid-cols-2 gap-1.5">
                                    <input type="number" step="0.01" min="1.01" id="new-odd-gg" value="1.78" title="GG (Yes)" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2 py-1.5 font-mono text-white">
                                    <input type="number" step="0.01" min="1.01" id="new-odd-ng" value="2.02" title="NG (No)" class="w-full bg-wrin-bg border border-wrin-border rounded-lg px-2 py-1.5 font-mono text-white">
                                </div>
                            </div>
                        </div>

                        <button type="submit" class="mt-2 w-full bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black py-2.5 rounded-xl transition-all shadow">
                            Publish Fixture to Wrin Diaz Bet
                        </button>
                    </form>
                </div>

                <!-- Inline Odds, Score & Status Controller -->
                <div class="xl:col-span-8 bg-wrin-card border border-wrin-border rounded-2xl p-5">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-base font-black text-white">Live Fixtures, Scores & Odds Controller</h3>
                        <span class="text-xs text-slate-400">Changes reflect immediately for all participants</span>
                    </div>
                    <div id="admin-fixtures-list" class="flex flex-col gap-3"></div>
                </div>
            </div>

            <!-- ADMIN TAB 2: MATCH SETTLEMENT ENGINE -->
            <div id="admin-panel-settle" class="hidden flex-col gap-4">
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-5">
                    <h3 class="text-base font-black text-white mb-1 flex items-center gap-2">
                        <i class="fa-solid fa-gavel text-wrin-gold"></i> Official Match Settlement Engine
                    </h3>
                    <p class="text-xs text-slate-400 mb-4">
                        Enter a final score (e.g., <code class="text-wrin-green">2 - 1</code>) to auto-suggest 1X2, Over/Under 2.5, and GG/NG results—or select outcomes manually—and click <strong class="text-wrin-green">Settle Match & Pay Winners</strong> to automatically grade all single & multibet legs and credit winning PTS!
                    </p>
                    <div id="admin-settle-list" class="flex flex-col gap-3"></div>
                </div>
            </div>

            <!-- ADMIN TAB 3: PARTICIPANTS & POINTS MANAGER -->
            <div id="admin-panel-users" class="hidden flex-col gap-4">
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-5">
                    <div class="mb-4">
                        <h3 class="text-base font-black text-white">Participants & Virtual Points Manager</h3>
                        <p class="text-xs text-slate-400">Grant bonus points (+500 PTS, +1,000 PTS, or custom), deduct points, reset a participant's PIN, or delete an account.</p>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-wrin-elevated border-b border-wrin-border text-[11px] font-extrabold uppercase text-slate-400">
                                    <th class="py-3 px-4">Participant</th>
                                    <th class="py-3 px-4">PIN</th>
                                    <th class="py-3 px-4">Balance (PTS)</th>
                                    <th class="py-3 px-4">Record (W/L)</th>
                                    <th class="py-3 px-4 text-right">Admin Actions</th>
                                </tr>
                            </thead>
                            <tbody id="admin-users-tbody" class="divide-y divide-wrin-border text-xs sm:text-sm"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- ADMIN TAB 4: PLATFORM SETTINGS -->
            <div id="admin-panel-settings" class="hidden grid-cols-1 md:grid-cols-2 gap-5">
                <div class="bg-wrin-card border border-wrin-border rounded-2xl p-5 flex flex-col gap-4">
                    <h3 class="text-base font-black text-white flex items-center gap-2">
                        <i class="fa-solid fa-sliders text-wrin-green"></i> Wrin Diaz Bet Platform Settings
                    </h3>
                    <div>
                        <label class="block text-xs font-bold text-slate-300 mb-1">Welcome Bonus for New Signups (PTS)</label>
                        <input type="number" id="setting-welcome-pts" min="100" step="100" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3.5 py-2.5 font-mono text-sm text-white">
                    </div>
                    <div class="flex items-center justify-between bg-wrin-bg border border-wrin-border rounded-xl p-3.5">
                        <div>
                            <div class="text-xs font-extrabold text-white">Allow New Participant Registrations</div>
                            <div class="text-[11px] text-slate-400">Toggle whether new players can register on the login screen</div>
                        </div>
                        <input type="checkbox" id="setting-allow-reg" class="w-5 h-5 accent-[#00E676] rounded cursor-pointer">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-300 mb-1">Admin Host PIN / Password</label>
                        <input type="text" id="setting-admin-pin" minlength="4" class="w-full bg-wrin-bg border border-wrin-border rounded-xl px-3.5 py-2.5 font-mono text-sm text-white">
                    </div>
                    <button onclick="savePlatformSettings()" class="bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-xs sm:text-sm py-3 rounded-xl transition-all shadow">
                        Save Platform Settings
                    </button>
                </div>

                <div class="bg-wrin-card border border-red-500/30 rounded-2xl p-5 flex flex-col justify-between gap-4">
                    <div>
                        <h3 class="text-base font-black text-red-400 flex items-center gap-2">
                            <i class="fa-solid fa-triangle-exclamation"></i> Reset Wrin Diaz Bet Demo Data
                        </h3>
                        <p class="text-xs text-slate-300 mt-2 leading-relaxed">
                            Restore the default Kenyan & international fixtures, demo participants (<code class="text-wrin-green">kipchoge_fan</code>, <code class="text-wrin-green">nairobi_pro</code>, <code class="text-wrin-green">eldoret_runner</code>), and reset Admin PIN to <code class="text-wrin-gold">1234</code>.
                        </p>
                    </div>
                    <button onclick="confirmResetDemoData()" class="bg-red-500/20 hover:bg-red-500 hover:text-white border border-red-500/50 text-red-400 font-black text-xs sm:text-sm py-3 rounded-xl transition-all">
                        <i class="fa-solid fa-rotate-left mr-1.5"></i> Reset Demo Data
                    </button>
                </div>
            </div>

        </div>

        <!-- ================================================================= -->
        <!-- 5. FOOTER DISCLAIMER                                              -->
        <!-- ================================================================= -->
        <footer class="bg-wrin-card border-t border-wrin-border py-5 px-4 sm:px-6 text-center text-xs text-slate-400 mt-auto mb-14 lg:mb-0">
            <div class="max-w-[1440px] mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
                <div class="font-extrabold text-slate-200">
                    <span class="text-wrin-green">WRIN DIAZ BET</span> • Kenyan Virtual Sportsbook Arena
                </div>
                <p class="text-[11px] text-slate-400">
                    Disclaimer: Wrin Diaz Bet is a free-to-play virtual points (<strong class="text-slate-300">PTS</strong>) prediction arena managed by the Admin with zero real money wagering, deposits, or cash payouts.
                </p>
            </div>
        </footer>

        <!-- ================================================================= -->
        <!-- 6. MOBILE FLOATING BETSLIP BAR & DRAWER                           -->
        <!-- ================================================================= -->
        <div id="mobile-betslip-dock" class="lg:hidden fixed bottom-0 inset-x-0 z-40">
            <button onclick="toggleMobileSlipDrawer()" class="w-full bg-wrin-green text-wrin-bg font-black px-4 py-3.5 flex items-center justify-between shadow-[0_-6px_25px_rgba(0,0,0,0.75)]">
                <div class="flex items-center gap-2.5">
                    <span id="mob-slip-count" class="bg-wrin-bg text-wrin-green font-mono text-xs font-extrabold w-6 h-6 rounded-full flex items-center justify-center">0</span>
                    <span class="text-xs sm:text-sm uppercase tracking-wider">Wrin Diaz Betslip</span>
                </div>
                <div class="flex items-center gap-3">
                    <span id="mob-slip-odds" class="font-mono text-xs bg-wrin-bg/15 px-2.5 py-1 rounded-lg font-extrabold">Odds: 0.00</span>
                    <i id="mob-slip-arrow" class="fa-solid fa-chevron-up transition-transform"></i>
                </div>
            </button>
            <div id="mobile-slip-drawer" class="hidden bg-wrin-card border-t border-wrin-border max-h-[82vh] overflow-y-auto shadow-2xl">
                <div id="mobile-betslip-container"></div>
            </div>
        </div>

    </div>

    <!-- Reusable Admin Modal -->
    <div id="custom-modal" class="hidden fixed inset-0 z-[80] bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-wrin-card border border-wrin-border rounded-2xl max-w-sm w-full p-5 shadow-2xl">
            <h3 id="modal-title" class="text-base font-black text-white mb-2">Confirm Action</h3>
            <p id="modal-desc" class="text-xs text-slate-300 mb-4">Are you sure?</p>
            <div id="modal-input-wrap" class="hidden mb-4">
                <input type="text" id="modal-input" class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl px-3.5 py-2 text-sm text-white font-mono focus:outline-none">
            </div>
            <div class="flex items-center justify-end gap-2">
                <button onclick="closeCustomModal()" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-300 hover:bg-wrin-elevated">Cancel</button>
                <button id="modal-confirm-btn" class="px-4 py-2 rounded-xl text-xs font-black bg-wrin-green text-wrin-bg hover:bg-wrin-greenDark">Confirm</button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- JAVASCRIPT APPLICATION ENGINE                                         -->
    <!-- ===================================================================== -->
    <script>
        const STORAGE_KEY = 'wrin_diaz_bet_arena_v1';

        // --- 1. PRE-POPULATED REALISTIC KENYAN & INTERNATIONAL SEED DATA ---
        const DEFAULT_DATA = {
            settings: {
                welcomeBonus: 5000,
                allowRegistration: true
            },
            users: [
                { username: 'admin', pin: '1234', role: 'admin', balance: 999999, initialBalance: 999999, wins: 0, losses: 0 },
                { username: 'kipchoge_fan', pin: '1234', role: 'participant', balance: 6850, initialBalance: 5000, wins: 5, losses: 1 },
                { username: 'nairobi_pro', pin: '1234', role: 'participant', balance: 5940, initialBalance: 5000, wins: 3, losses: 2 },
                { username: 'eldoret_runner', pin: '1234', role: 'participant', balance: 4450, initialBalance: 5000, wins: 2, losses: 3 }
            ],
            matches: [
                {
                    id: 'match_1',
                    sport: 'Football',
                    league: 'FKF Premier League',
                    flag: '🇰🇪',
                    home: 'Gor Mahia',
                    away: 'AFC Leopards',
                    time: "64'",
                    score: '2 - 1',
                    status: 'LIVE',
                    odds: { '1': 1.52, 'X': 3.70, '2': 6.00 },
                    ou25: { over: 1.42, under: 2.65 },
                    ggng: { gg: 1.48, ng: 2.45 },
                    result: null
                },
                {
                    id: 'match_2',
                    sport: 'Football',
                    league: 'FKF Premier League',
                    flag: '🇰🇪',
                    home: 'Tusker FC',
                    away: 'Kenya Police FC',
                    time: 'Today, 16:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 2.35, 'X': 3.10, '2': 3.00 },
                    ou25: { over: 2.05, under: 1.72 },
                    ggng: { gg: 1.88, ng: 1.85 },
                    result: null
                },
                {
                    id: 'match_3',
                    sport: 'Football',
                    league: 'Premier League',
                    flag: '🏴󠁧󠁢󠁥󠁮󠁧󠁿',
                    home: 'Arsenal',
                    away: 'Liverpool',
                    time: "41'",
                    score: '1 - 1',
                    status: 'LIVE',
                    odds: { '1': 2.25, 'X': 3.25, '2': 3.10 },
                    ou25: { over: 1.35, under: 2.90 },
                    ggng: { gg: 1.20, ng: 4.00 },
                    result: null
                },
                {
                    id: 'match_4',
                    sport: 'Football',
                    league: 'La Liga',
                    flag: '🇪🇸',
                    home: 'Real Madrid',
                    away: 'Barcelona',
                    time: 'Today, 23:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 2.10, 'X': 3.60, '2': 3.30 },
                    ou25: { over: 1.55, under: 2.35 },
                    ggng: { gg: 1.45, ng: 2.55 },
                    result: null
                },
                {
                    id: 'match_5',
                    sport: 'Football',
                    league: 'UEFA Champions League',
                    flag: '🇪🇺',
                    home: 'Bayern Munich',
                    away: 'Inter Milan',
                    time: 'Tomorrow, 23:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 1.88, 'X': 3.65, '2': 3.95 },
                    ou25: { over: 1.68, under: 2.12 },
                    ggng: { gg: 1.62, ng: 2.20 },
                    result: null
                },
                {
                    id: 'match_6',
                    sport: 'Football',
                    league: 'Serie A',
                    flag: '🇮🇹',
                    home: 'AC Milan',
                    away: 'Juventus',
                    time: 'Tomorrow, 20:45',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 2.45, 'X': 3.15, '2': 2.90 },
                    ou25: { over: 1.95, under: 1.82 },
                    ggng: { gg: 1.80, ng: 1.95 },
                    result: null
                },
                {
                    id: 'match_7',
                    sport: 'Basketball',
                    league: 'NBA Arena',
                    flag: '🇺🇸',
                    home: 'Los Angeles Lakers',
                    away: 'Boston Celtics',
                    time: 'Today, 23:30',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 2.15, 'X': 14.00, '2': 1.75 },
                    ou25: { over: 1.90, under: 1.90 },
                    ggng: { gg: 1.85, ng: 1.85 },
                    result: null
                },
                {
                    id: 'match_8',
                    sport: 'Rugby',
                    league: 'Kenya Cup',
                    flag: '🇰🇪',
                    home: 'Kabras Sugar',
                    away: 'KCB Rugby',
                    time: 'Sat, 16:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 1.72, 'X': 15.00, '2': 2.20 },
                    ou25: { over: 1.80, under: 1.95 },
                    ggng: { gg: 1.80, ng: 1.95 },
                    result: null
                },
                {
                    id: 'match_9',
                    sport: 'Tennis',
                    league: 'ATP Tour',
                    flag: '🎾',
                    home: 'Carlos Alcaraz',
                    away: 'Jannik Sinner',
                    time: 'Tomorrow, 18:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 1.92, 'X': 0, '2': 1.92 },
                    ou25: { over: 1.85, under: 1.90 },
                    ggng: { gg: 1.85, ng: 1.90 },
                    result: null
                },
                {
                    id: 'match_10',
                    sport: 'eSports',
                    league: 'FC 26 eChampions',
                    flag: '🎮',
                    home: 'Man City eSports',
                    away: 'PSG eSports',
                    time: 'Today, 21:00',
                    score: '',
                    status: 'UPCOMING',
                    odds: { '1': 2.00, 'X': 3.70, '2': 3.25 },
                    ou25: { over: 1.50, under: 2.45 },
                    ggng: { gg: 1.45, ng: 2.55 },
                    result: null
                }
            ],
            bets: [
                {
                    id: 'WD-904182',
                    username: 'kipchoge_fan',
                    timestamp: 'Today, 14:25',
                    stake: 500,
                    totalOdds: 3.19,
                    bonusPct: 0,
                    potentialPayout: 1595,
                    status: 'PENDING',
                    legs: [
                        { matchId: 'match_1', matchName: 'Gor Mahia vs AFC Leopards', market: '1X2', pick: '1', label: 'Gor Mahia (1)', odds: 1.52, status: 'PENDING' },
                        { matchId: 'match_4', matchName: 'Real Madrid vs Barcelona', market: '1X2', pick: '1', label: 'Real Madrid (1)', odds: 2.10, status: 'PENDING' }
                    ]
                }
            ]
        };

        // --- 2. RUNTIME STATE ---
        let db = loadDatabase();
        let session = {
            currentUser: null,
            authMode: 'login',
            mainView: 'sports',
            adminTab: 'fixtures',
            sportFilter: 'ALL',
            leagueFilter: 'ALL',
            myBetsFilter: 'ALL',
            expandedMatches: {},
            betslip: [],
            stake: 200,
            mobileSlipOpen: false
        };

        function loadDatabase() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) return JSON.parse(raw);
            } catch (e) {
                console.error('Error loading localStorage:', e);
            }
            const fresh = JSON.parse(JSON.stringify(DEFAULT_DATA));
            saveDatabase(fresh);
            return fresh;
        }

        function saveDatabase(data = db) {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
            } catch (e) {
                console.error('Error saving localStorage:', e);
            }
        }

        function getCurrentUser() {
            return db.users.find(u => u.username === session.currentUser) || null;
        }

        function formatPTS(val) {
            return Math.round(Number(val) || 0).toLocaleString('en-US') + ' PTS';
        }

        function showToast(msg, type = 'success') {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            const colors = {
                success: 'border-wrin-green text-white',
                warning: 'border-wrin-gold text-white',
                error: 'border-red-500 text-white'
            };
            const icons = {
                success: '<i class="fa-solid fa-circle-check text-wrin-green"></i>',
                warning: '<i class="fa-solid fa-triangle-exclamation text-wrin-gold"></i>',
                error: '<i class="fa-solid fa-circle-xmark text-red-400"></i>'
            };
            el.className = `pointer-events-auto bg-wrin-card border-l-4 ${colors[type]} px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3 text-xs sm:text-sm font-bold transition-all duration-300`;
            el.innerHTML = `${icons[type]}<span class="flex-1">${msg}</span>`;
            container.appendChild(el);
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-x-4');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // --- 3. AUTHENTICATION & PARTICIPANT LOGIN GATE ---
        function switchAuthMode(mode) {
            session.authMode = mode;
            const loginForm = document.getElementById('login-form');
            const regForm = document.getElementById('register-form');
            const adminBanner = document.getElementById('admin-mode-banner');
            const submitBtn = document.getElementById('login-submit-btn');

            ['login', 'register', 'admin'].forEach(t => {
                const btn = document.getElementById(`auth-tab-${t}`);
                btn.classList.remove('bg-wrin-green', 'bg-wrin-gold', 'text-wrin-bg');
                if (t === 'admin') btn.classList.add('text-wrin-gold');
                else btn.classList.add('text-slate-400');
            });

            if (mode === 'register') {
                loginForm.classList.add('hidden');
                regForm.classList.remove('hidden');
                regForm.classList.add('flex');

                const regTab = document.getElementById('auth-tab-register');
                regTab.classList.add('bg-wrin-green', 'text-wrin-bg');
                regTab.classList.remove('text-slate-400');

                document.getElementById('reg-welcome-pts').textContent = formatPTS(db.settings.welcomeBonus);
                const allowed = db.settings.allowRegistration !== false;
                document.getElementById('reg-closed-notice').classList.toggle('hidden', allowed);
                document.getElementById('reg-submit-btn').disabled = !allowed;
                document.getElementById('reg-submit-btn').classList.toggle('opacity-50', !allowed);
            } else {
                regForm.classList.add('hidden');
                regForm.classList.remove('flex');
                loginForm.classList.remove('hidden');

                if (mode === 'admin') {
                    const admTab = document.getElementById('auth-tab-admin');
                    admTab.classList.add('bg-wrin-gold', 'text-wrin-bg');
                    admTab.classList.remove('text-wrin-gold');
                    adminBanner.classList.remove('hidden');
                    document.getElementById('login-username').value = 'admin';
                    submitBtn.className = 'mt-1 w-full bg-wrin-gold hover:bg-wrin-goldLight text-wrin-bg font-black text-sm py-3 rounded-xl transition-all shadow-lg shadow-wrin-gold/20 active:scale-[0.99]';
                    submitBtn.innerHTML = 'Enter Admin Control Panel <i class="fa-solid fa-crown ml-1"></i>';
                } else {
                    const logTab = document.getElementById('auth-tab-login');
                    logTab.classList.add('bg-wrin-green', 'text-wrin-bg');
                    logTab.classList.remove('text-slate-400');
                    adminBanner.classList.add('hidden');
                    if (document.getElementById('login-username').value === 'admin') {
                        document.getElementById('login-username').value = '';
                    }
                    submitBtn.className = 'mt-1 w-full bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-sm py-3 rounded-xl transition-all shadow-lg shadow-wrin-green/20 active:scale-[0.99]';
                    submitBtn.innerHTML = 'Enter Wrin Diaz Bet <i class="fa-solid fa-arrow-right ml-1"></i>';
                }
            }
        }

        function handleLogin(e) {
            e.preventDefault();
            const uname = document.getElementById('login-username').value.trim().toLowerCase();
            const pin = document.getElementById('login-pin').value.trim();

            const user = db.users.find(u => u.username.toLowerCase() === uname && u.pin === pin);
            if (!user) {
                showToast('Invalid Username or 4-digit PIN!', 'error');
                return;
            }
            if (session.authMode === 'admin' && user.role !== 'admin') {
                showToast('That account does not have Admin privileges.', 'error');
                return;
            }
            completeLogin(user);
        }

        function handleRegister(e) {
            e.preventDefault();
            if (db.settings.allowRegistration === false) {
                showToast('New registrations are currently disabled by Admin.', 'error');
                return;
            }
            const cleanName = document.getElementById('reg-username').value.trim().replace(/\s+/g, '_');
            const pin = document.getElementById('reg-pin').value.trim();

            if (cleanName.length < 3) {
                showToast('Nickname must be at least 3 characters.', 'error');
                return;
            }
            if (db.users.some(u => u.username.toLowerCase() === cleanName.toLowerCase())) {
                showToast('That nickname is already taken!', 'error');
                return;
            }

            const bonus = Number(db.settings.welcomeBonus) || 5000;
            const newUser = {
                username: cleanName,
                pin,
                role: 'participant',
                balance: bonus,
                initialBalance: bonus,
                wins: 0,
                losses: 0
            };
            db.users.push(newUser);
            saveDatabase();
            showToast(`Welcome to Wrin Diaz Bet, @${newUser.username}! Credited ${formatPTS(bonus)}`, 'success');
            completeLogin(newUser);
        }

        function quickLogin(username) {
            const user = db.users.find(u => u.username === username);
            if (user) completeLogin(user);
        }

        function completeLogin(user) {
            session.currentUser = user.username;
            session.betslip = [];

            document.getElementById('auth-screen').classList.add('hidden');
            document.getElementById('app-shell').classList.remove('hidden');
            document.getElementById('app-shell').classList.add('flex');

            const isAdmin = user.role === 'admin';
            document.getElementById('d-tab-admin').classList.toggle('hidden', !isAdmin);
            document.getElementById('m-tab-admin').classList.toggle('hidden', !isAdmin);

            updateHeaderUserUI();
            switchMainView(isAdmin ? 'admin' : 'sports');
            showToast(`Logged into Wrin Diaz Bet as @${user.username}`, 'success');
        }

        function logoutUser() {
            session.currentUser = null;
            session.betslip = [];
            document.getElementById('app-shell').classList.add('hidden');
            document.getElementById('app-shell').classList.remove('flex');
            document.getElementById('auth-screen').classList.remove('hidden');
            document.getElementById('login-pin').value = '';
            switchAuthMode('login');
        }

        function updateHeaderUserUI() {
            const user = getCurrentUser();
            if (!user) return;
            document.getElementById('header-user-label').innerHTML = user.role === 'admin'
                ? '<span class="text-wrin-gold font-black"><i class="fa-solid fa-crown"></i> ADMIN HOST</span>'
                : `@${user.username}`;
            document.getElementById('header-pts-label').textContent = user.role === 'admin'
                ? 'HOST MODE'
                : formatPTS(user.balance);

            const openCount = db.bets.filter(b => b.username === user.username && b.status === 'PENDING').length;
            const dBadge = document.getElementById('d-open-bets-badge');
            const mBadge = document.getElementById('m-open-bets-badge');
            if (openCount > 0) {
                dBadge.textContent = openCount;
                dBadge.classList.remove('hidden');
                mBadge.textContent = openCount;
                mBadge.classList.remove('hidden');
            } else {
                dBadge.classList.add('hidden');
                mBadge.classList.add('hidden');
            }
        }

        // --- 4. MAIN NAVIGATION & VIEW SWITCHER ---
        function switchMainView(view) {
            const user = getCurrentUser();
            if (view === 'admin' && (!user || user.role !== 'admin')) {
                showToast('Admin access only!', 'error');
                return;
            }
            session.mainView = view;

            document.querySelectorAll('.main-nav-btn').forEach(b => {
                b.classList.remove('bg-wrin-green', 'bg-wrin-gold', 'text-wrin-bg');
                if (!b.id.includes('admin')) b.classList.add('text-slate-300');
            });
            document.querySelectorAll('.m-nav-btn').forEach(b => {
                b.classList.remove('bg-wrin-green', 'bg-wrin-gold', 'text-wrin-bg');
                if (!b.id.includes('admin')) b.classList.add('text-slate-300');
            });

            const activeD = document.getElementById(`d-tab-${view}`);
            const activeM = document.getElementById(`m-tab-${view}`);
            const activeBg = view === 'admin' ? 'bg-wrin-gold' : 'bg-wrin-green';
            if (activeD) {
                activeD.classList.add(activeBg, 'text-wrin-bg');
                activeD.classList.remove('text-slate-300');
            }
            if (activeM) {
                activeM.classList.add(activeBg, 'text-wrin-bg');
                activeM.classList.remove('text-slate-300');
            }

            const sbWork = document.getElementById('sportsbook-workspace');
            const admWork = document.getElementById('admin-workspace');
            const mobDock = document.getElementById('mobile-betslip-dock');

            if (view === 'admin') {
                sbWork.classList.add('hidden');
                mobDock.classList.add('hidden');
                admWork.classList.remove('hidden');
                admWork.classList.add('flex');
                renderAdminDashboard();
            } else {
                admWork.classList.add('hidden');
                admWork.classList.remove('flex');
                sbWork.classList.remove('hidden');
                mobDock.classList.remove('hidden');

                document.getElementById('view-sports').classList.add('hidden');
                document.getElementById('view-leaderboard').classList.add('hidden');
                document.getElementById('view-mybets').classList.add('hidden');

                if (view === 'sports' || view === 'live') {
                    document.getElementById('view-sports').classList.remove('hidden');
                    document.getElementById('matches-section-title').innerHTML = view === 'live'
                        ? '<span class="w-2.5 h-2.5 rounded-full bg-red-500 live-dot inline-block"></span> Live In-Play Fixtures'
                        : '<i class="fa-solid fa-bolt text-wrin-green"></i> Featured Fixtures';
                    renderSidebarFilters();
                    renderMatchesFeed();
                    renderBetslip();
                } else if (view === 'leaderboard') {
                    document.getElementById('view-leaderboard').classList.remove('hidden');
                    document.getElementById('view-leaderboard').classList.add('flex');
                    renderLeaderboard();
                    renderBetslip();
                } else if (view === 'mybets') {
                    document.getElementById('view-mybets').classList.remove('hidden');
                    document.getElementById('view-mybets').classList.add('flex');
                    renderMyBets();
                    renderBetslip();
                }
            }
        }

        // --- 5. SIDEBAR FILTERS & MATCH CARDS ---
        function renderSidebarFilters() {
            const sports = [
                { id: 'ALL', name: 'All Sports', icon: 'fa-layer-group' },
                { id: 'Football', name: 'Football', icon: 'fa-futbol' },
                { id: 'Basketball', name: 'Basketball', icon: 'fa-basketball' },
                { id: 'Tennis', name: 'Tennis', icon: 'fa-table-tennis-paddle-ball' },
                { id: 'Rugby', name: 'Rugby', icon: 'fa-football' },
                { id: 'eSports', name: 'eSports', icon: 'fa-gamepad' }
            ];

            document.getElementById('sport-filter-list').innerHTML = sports.map(s => {
                const active = session.sportFilter === s.id;
                return `
                    <button onclick="setSportFilter('${s.id}')" class="shrink-0 flex items-center gap-2.5 px-3 py-2 rounded-xl text-xs font-extrabold transition-all ${active ? 'bg-wrin-green text-wrin-bg shadow-sm' : 'text-slate-300 hover:bg-wrin-elevated hover:text-white'}">
                        <i class="fa-solid ${s.icon} w-4 text-center"></i>
                        <span>${s.name}</span>
                    </button>
                `;
            }).join('');

            const leagues = [
                { name: 'FKF Premier League', flag: '🇰🇪' },
                { name: 'Premier League', flag: '🏴󠁧󠁢󠁥󠁮󠁧󠁿' },
                { name: 'UEFA Champions League', flag: '🇪🇺' },
                { name: 'La Liga', flag: '🇪🇸' },
                { name: 'Serie A', flag: '🇮🇹' }
            ];

            document.getElementById('league-filter-list').innerHTML = leagues.map(l => {
                const active = session.leagueFilter === l.name;
                return `
                    <button onclick="setLeagueFilter('${l.name}')" class="flex items-center gap-2 px-3 py-2 rounded-xl text-xs font-bold text-left transition-all ${active ? 'bg-wrin-elevated text-wrin-green border border-wrin-green/40' : 'text-slate-300 hover:bg-wrin-elevated hover:text-white'}">
                        <span>${l.flag}</span>
                        <span class="truncate">${l.name}</span>
                    </button>
                `;
            }).join('');
        }

        function setSportFilter(sport) {
            session.sportFilter = sport;
            if (session.mainView !== 'sports' && session.mainView !== 'live') switchMainView('sports');
            renderSidebarFilters();
            renderMatchesFeed();
        }

        function setLeagueFilter(league) {
            session.leagueFilter = league;
            const mobDrop = document.getElementById('mobile-league-dropdown');
            if (mobDrop) mobDrop.value = league;
            if (session.mainView !== 'sports' && session.mainView !== 'live') switchMainView('sports');
            renderSidebarFilters();
            renderMatchesFeed();
        }

        function toggleExpandMatch(matchId) {
            session.expandedMatches[matchId] = !session.expandedMatches[matchId];
            renderMatchesFeed();
        }

        function isPickSelected(matchId, market, pick) {
            return session.betslip.some(s => s.matchId === matchId && s.market === market && s.pick === pick);
        }

        function toggleSlipPick(matchId, market, pick, label, odds) {
            const match = db.matches.find(m => m.id === matchId);
            if (!match || match.status === 'LOCKED' || match.status === 'SETTLED') {
                showToast('This match is locked or suspended by Admin.', 'warning');
                return;
            }

            const idx = session.betslip.findIndex(s => s.matchId === matchId);
            if (idx !== -1) {
                const prev = session.betslip[idx];
                if (prev.market === market && prev.pick === pick) {
                    session.betslip.splice(idx, 1);
                } else {
                    session.betslip[idx] = {
                        matchId,
                        matchName: `${match.home} vs ${match.away}`,
                        market,
                        pick,
                        label,
                        odds: Number(odds)
                    };
                    showToast(`Switched pick on ${match.home} vs ${match.away}`, 'warning');
                }
            } else {
                session.betslip.push({
                    matchId,
                    matchName: `${match.home} vs ${match.away}`,
                    market,
                    pick,
                    label,
                    odds: Number(odds)
                });
            }

            renderMatchesFeed();
            renderBetslip();
        }

        function renderMatchesFeed() {
            const container = document.getElementById('matches-feed-container');
            const search = document.getElementById('match-search-input').value.trim().toLowerCase();

            const liveCount = db.matches.filter(m => m.status === 'LIVE').length;
            document.getElementById('live-count-badge').textContent = liveCount;

            const filtered = db.matches.filter(m => {
                if (m.status === 'SETTLED') return false;
                if (session.mainView === 'live' && m.status !== 'LIVE') return false;
                if (session.sportFilter !== 'ALL' && m.sport !== session.sportFilter) return false;
                if (session.leagueFilter !== 'ALL' && m.league !== session.leagueFilter) return false;
                if (search && !(`${m.home} ${m.away} ${m.league}`.toLowerCase().includes(search))) return false;
                return true;
            });

            document.getElementById('matches-count-label').textContent = `${filtered.length} fixtures`;

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-wrin-card border border-wrin-border rounded-2xl p-8 text-center">
                        <i class="fa-solid fa-futbol text-3xl text-slate-600 mb-2"></i>
                        <p class="text-sm font-extrabold text-slate-200">No active fixtures match your filters.</p>
                        <button onclick="setSportFilter('ALL'); setLeagueFilter('ALL'); document.getElementById('match-search-input').value=''; renderMatchesFeed();" class="mt-3 bg-wrin-green text-wrin-bg font-black text-xs px-4 py-2 rounded-xl">
                            Show All Fixtures
                        </button>
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(m => {
                const isLocked = m.status === 'LOCKED';
                const isLive = m.status === 'LIVE';
                const expanded = !!session.expandedMatches[m.id];
                const scores = m.score && m.score.includes('-') ? m.score.split('-') : null;

                return `
                    <div class="bg-wrin-card border ${isLocked ? 'border-red-500/30 opacity-80' : 'border-wrin-border hover:border-slate-700'} rounded-2xl p-3.5 sm:p-4 transition-all">
                        <!-- League & Status Row -->
                        <div class="flex items-center justify-between text-xs text-slate-400 mb-2.5">
                            <div class="flex items-center gap-2 truncate">
                                <span>${m.flag || '⚽'}</span>
                                <span class="font-bold truncate">${m.league}</span>
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                ${isLocked
                                    ? `<span class="bg-red-500/15 text-red-400 border border-red-500/30 font-extrabold px-2 py-0.5 rounded text-[10px] uppercase"><i class="fa-solid fa-lock mr-1"></i>Locked</span>`
                                    : isLive
                                        ? `<span class="inline-flex items-center gap-1.5 bg-red-500/15 text-red-400 border border-red-500/30 font-mono font-bold px-2 py-0.5 rounded text-[11px]">
                                            <span class="w-1.5 h-1.5 rounded-full bg-red-500 live-dot"></span>LIVE ${m.time}
                                           </span>`
                                        : `<span class="font-mono text-[11px] text-slate-400">${m.time}</span>`
                                }
                                <button onclick="toggleExpandMatch('${m.id}')" class="bg-wrin-elevated hover:bg-slate-700 text-slate-200 font-extrabold px-2 py-0.5 rounded text-[11px] transition-colors flex items-center gap-1">
                                    <span>+2</span>
                                    <i class="fa-solid fa-chevron-${expanded ? 'up' : 'down'} text-[9px]"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Teams & 1X2 Grid -->
                        <div class="grid grid-cols-1 md:grid-cols-12 gap-3 items-center">
                            <div class="md:col-span-5 flex flex-col gap-1">
                                <div class="flex items-center justify-between">
                                    <span class="font-extrabold text-sm text-white truncate">${m.home}</span>
                                    ${scores ? `<span class="font-mono font-black text-sm text-wrin-green">${scores[0].trim()}</span>` : ''}
                                </div>
                                <div class="flex items-center justify-between">
                                    <span class="font-extrabold text-sm text-white truncate">${m.away}</span>
                                    ${scores ? `<span class="font-mono font-black text-sm text-wrin-green">${scores[1].trim()}</span>` : ''}
                                </div>
                            </div>

                            <div class="md:col-span-7 grid ${m.odds['X'] > 0 ? 'grid-cols-3' : 'grid-cols-2'} gap-2">
                                <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', '1X2', '1', '${m.home} (1)', ${m.odds['1']})" class="py-2.5 px-3 rounded-xl border text-xs font-bold flex items-center justify-between transition-all active:scale-95 disabled:cursor-not-allowed ${isPickSelected(m.id, '1X2', '1') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black shadow-md shadow-wrin-green/20' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                    <span class="opacity-70">1</span>
                                    <span class="font-mono font-extrabold">${Number(m.odds['1']).toFixed(2)}</span>
                                </button>

                                ${m.odds['X'] > 0 ? `
                                    <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', '1X2', 'X', 'Draw (X)', ${m.odds['X']})" class="py-2.5 px-3 rounded-xl border text-xs font-bold flex items-center justify-between transition-all active:scale-95 disabled:cursor-not-allowed ${isPickSelected(m.id, '1X2', 'X') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black shadow-md shadow-wrin-green/20' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                        <span class="opacity-70">X</span>
                                        <span class="font-mono font-extrabold">${Number(m.odds['X']).toFixed(2)}</span>
                                    </button>
                                ` : ''}

                                <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', '1X2', '2', '${m.away} (2)', ${m.odds['2']})" class="py-2.5 px-3 rounded-xl border text-xs font-bold flex items-center justify-between transition-all active:scale-95 disabled:cursor-not-allowed ${isPickSelected(m.id, '1X2', '2') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black shadow-md shadow-wrin-green/20' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                    <span class="opacity-70">2</span>
                                    <span class="font-mono font-extrabold">${Number(m.odds['2']).toFixed(2)}</span>
                                </button>
                            </div>
                        </div>

                        <!-- Expandable +2 Markets Drawer -->
                        ${expanded ? `
                            <div class="mt-3 pt-3 border-t border-wrin-border grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div class="bg-wrin-bg/75 p-2.5 rounded-xl border border-wrin-border/70">
                                    <div class="text-[10px] font-extrabold uppercase tracking-wider text-slate-400 mb-2">Total Goals (Over / Under 2.5)</div>
                                    <div class="grid grid-cols-2 gap-2">
                                        <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', 'O/U 2.5', 'OVER', 'Over 2.5 Goals', ${m.ou25.over})" class="py-2 px-2.5 rounded-lg border text-xs font-bold flex items-center justify-between transition-all ${isPickSelected(m.id, 'O/U 2.5', 'OVER') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                            <span>Over 2.5</span>
                                            <span class="font-mono">${Number(m.ou25.over).toFixed(2)}</span>
                                        </button>
                                        <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', 'O/U 2.5', 'UNDER', 'Under 2.5 Goals', ${m.ou25.under})" class="py-2 px-2.5 rounded-lg border text-xs font-bold flex items-center justify-between transition-all ${isPickSelected(m.id, 'O/U 2.5', 'UNDER') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                            <span>Under 2.5</span>
                                            <span class="font-mono">${Number(m.ou25.under).toFixed(2)}</span>
                                        </button>
                                    </div>
                                </div>

                                <div class="bg-wrin-bg/75 p-2.5 rounded-xl border border-wrin-border/70">
                                    <div class="text-[10px] font-extrabold uppercase tracking-wider text-slate-400 mb-2">Both Teams To Score (GG / NG)</div>
                                    <div class="grid grid-cols-2 gap-2">
                                        <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', 'GG/NG', 'GG', 'Yes (GG)', ${m.ggng.gg})" class="py-2 px-2.5 rounded-lg border text-xs font-bold flex items-center justify-between transition-all ${isPickSelected(m.id, 'GG/NG', 'GG') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                            <span>Yes (GG)</span>
                                            <span class="font-mono">${Number(m.ggng.gg).toFixed(2)}</span>
                                        </button>
                                        <button ${isLocked ? 'disabled' : ''} onclick="toggleSlipPick('${m.id}', 'GG/NG', 'NG', 'No (NG)', ${m.ggng.ng})" class="py-2 px-2.5 rounded-lg border text-xs font-bold flex items-center justify-between transition-all ${isPickSelected(m.id, 'GG/NG', 'NG') ? 'bg-wrin-green border-wrin-green text-wrin-bg font-black' : 'bg-wrin-elevated border-wrin-border text-slate-200 hover:border-wrin-green/60'}">
                                            <span>No (NG)</span>
                                            <span class="font-mono">${Number(m.ggng.ng).toFixed(2)}</span>
                                        </button>
                                    </div>
                                </div>
                            </div>
                        ` : ''}
                    </div>
                `;
            }).join('');
        }

        // --- 6. INTERACTIVE BETSLIP (SINGLE & MULTIBET) ---
        function calcBetslipMath() {
            const count = session.betslip.length;
            const stake = Math.max(0, Number(session.stake) || 0);
            if (count === 0) return { totalOdds: 0, stake: 0, baseReturn: 0, bonusPct: 0, bonusPts: 0, totalPayout: 0 };

            const totalOdds = session.betslip.reduce((acc, s) => acc * s.odds, 1);
            const baseReturn = stake * totalOdds;

            // Progressive Multibet Boost: +5% at 3 legs up to +30% at 8+ legs
            const bonusPct = count >= 3 ? Math.min(30, (count - 2) * 5) : 0;
            const bonusPts = (baseReturn - stake) * (bonusPct / 100);
            const totalPayout = Math.round(baseReturn + bonusPts);

            return { totalOdds, stake, baseReturn, bonusPct, bonusPts, totalPayout };
        }

        function setSlipStake(val) {
            session.stake = Math.max(0, parseInt(val, 10) || 0);
            renderBetslip(false);
        }

        function setQuickStake(pts) {
            session.stake = pts;
            renderBetslip();
        }

        function setMaxStake() {
            const u = getCurrentUser();
            if (!u || u.role === 'admin') return;
            session.stake = Math.max(0, Math.floor(u.balance));
            renderBetslip();
        }

        function removeSlipLeg(idx) {
            session.betslip.splice(idx, 1);
            renderMatchesFeed();
            renderBetslip();
        }

        function clearAllSlip() {
            session.betslip = [];
            renderMatchesFeed();
            renderBetslip();
        }

        function toggleMobileSlipDrawer() {
            session.mobileSlipOpen = !session.mobileSlipOpen;
            document.getElementById('mobile-slip-drawer').classList.toggle('hidden', !session.mobileSlipOpen);
            document.getElementById('mob-slip-arrow').classList.toggle('rotate-180', session.mobileSlipOpen);
        }

        function renderBetslip(reRenderDesktopInput = true) {
            const math = calcBetslipMath();
            const count = session.betslip.length;

            document.getElementById('mob-slip-count').textContent = count;
            document.getElementById('mob-slip-odds').textContent = `Odds: ${math.totalOdds.toFixed(2)}`;

            const html = `
                <div class="bg-wrin-elevated px-4 py-3 border-b border-wrin-border flex items-center justify-between">
                    <div class="flex items-center gap-2">
                        <span class="bg-wrin-green text-wrin-bg font-mono font-black text-xs px-2 py-0.5 rounded">${count}</span>
                        <h3 class="font-black text-xs uppercase tracking-wider text-white">Betslip</h3>
                        <span class="text-[11px] text-slate-400">${count > 1 ? 'Multibet' : 'Single'}</span>
                    </div>
                    ${count > 0 ? `<button onclick="clearAllSlip()" class="text-xs text-slate-400 hover:text-red-400 font-bold">Clear</button>` : ''}
                </div>

                ${count === 0 ? `
                    <div class="p-8 text-center flex flex-col items-center">
                        <div class="w-12 h-12 rounded-2xl bg-wrin-elevated border border-wrin-border flex items-center justify-center text-slate-500 text-lg mb-3">
                            <i class="fa-solid fa-ticket"></i>
                        </div>
                        <p class="text-xs font-extrabold text-slate-200">Your Betslip is Empty</p>
                        <p class="text-[11px] text-slate-400 mt-1 max-w-[210px]">Tap any odds on Wrin Diaz Bet to build a Single or Multibet ticket.</p>
                    </div>
                ` : `
                    <div class="p-3 flex flex-col gap-2 overflow-y-auto max-h-60 lg:max-h-72">
                        ${session.betslip.map((leg, i) => `
                            <div class="bg-wrin-bg border border-wrin-border rounded-xl p-2.5 relative">
                                <button onclick="removeSlipLeg(${i})" class="absolute top-2 right-2 text-slate-500 hover:text-red-400 p-1">
                                    <i class="fa-solid fa-xmark text-xs"></i>
                                </button>
                                <div class="text-[11px] text-slate-400 pr-5 truncate">${leg.matchName}</div>
                                <div class="flex items-center justify-between mt-1">
                                    <span class="text-xs font-bold text-white"><span class="text-wrin-green">${leg.market}:</span> ${leg.label}</span>
                                    <span class="font-mono font-extrabold text-xs bg-wrin-elevated text-wrin-green px-2 py-0.5 rounded border border-wrin-border">${leg.odds.toFixed(2)}</span>
                                </div>
                            </div>
                        `).join('')}
                    </div>

                    <div class="p-3.5 border-t border-wrin-border bg-wrin-elevated/50 flex flex-col gap-3">
                        <div>
                            <div class="flex justify-between text-xs mb-1.5">
                                <span class="font-bold text-slate-300">Stake (PTS)</span>
                                <span class="text-[11px] text-slate-400">Min: 50 PTS</span>
                            </div>
                            <div class="relative">
                                <input type="number" min="50" step="50" value="${session.stake}" oninput="setSlipStake(this.value)" class="w-full bg-wrin-bg border border-wrin-border focus:border-wrin-green rounded-xl pl-3 pr-12 py-2 font-mono font-extrabold text-sm text-white text-right focus:outline-none">
                                <span class="absolute right-3 top-1/2 -translate-y-1/2 font-mono text-xs font-extrabold text-wrin-green">PTS</span>
                            </div>
                            <div class="grid grid-cols-5 gap-1 mt-2">
                                <button onclick="setQuickStake(100)" class="bg-wrin-bg hover:bg-wrin-border border border-wrin-border text-[10px] font-mono font-bold text-slate-200 py-1.5 rounded-lg">100</button>
                                <button onclick="setQuickStake(250)" class="bg-wrin-bg hover:bg-wrin-border border border-wrin-border text-[10px] font-mono font-bold text-slate-200 py-1.5 rounded-lg">250</button>
                                <button onclick="setQuickStake(500)" class="bg-wrin-bg hover:bg-wrin-border border border-wrin-border text-[10px] font-mono font-bold text-slate-200 py-1.5 rounded-lg">500</button>
                                <button onclick="setQuickStake(1000)" class="bg-wrin-bg hover:bg-wrin-border border border-wrin-border text-[10px] font-mono font-bold text-slate-200 py-1.5 rounded-lg">1000</button>
                                <button onclick="setMaxStake()" class="bg-wrin-gold/20 hover:bg-wrin-gold hover:text-wrin-bg border border-wrin-gold/40 text-[10px] font-mono font-black text-wrin-gold py-1.5 rounded-lg">MAX</button>
                            </div>
                        </div>

                        <div class="bg-wrin-bg/90 border border-wrin-border rounded-xl p-3 flex flex-col gap-1.5 text-xs">
                            <div class="flex justify-between text-slate-300">
                                <span>Total Odds</span>
                                <span class="font-mono font-bold text-white">${math.totalOdds.toFixed(2)}</span>
                            </div>
                            ${math.bonusPct > 0 ? `
                                <div class="flex justify-between text-wrin-gold font-bold">
                                    <span>Multibet Boost (+${math.bonusPct}%)</span>
                                    <span class="font-mono">+${formatPTS(math.bonusPts)}</span>
                                </div>
                            ` : `
                                <div class="flex justify-between text-slate-500 text-[11px]">
                                    <span>Multibet Boost (3+ legs)</span>
                                    <span>Add ${Math.max(0, 3 - count)} more</span>
                                </div>
                            `}
                            <div class="border-t border-wrin-border pt-2 mt-1 flex justify-between items-center">
                                <span class="font-extrabold text-slate-200">Potential Payout</span>
                                <span class="font-mono font-black text-sm text-wrin-green">${formatPTS(math.totalPayout)}</span>
                            </div>
                        </div>

                        <button onclick="placeParticipantBet()" class="w-full bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-sm py-3 rounded-xl transition-all shadow-lg shadow-wrin-green/20 active:scale-[0.99]">
                            Place Bet (${formatPTS(math.stake)})
                        </button>
                    </div>
                `}
            `;

            const desktopWrap = document.getElementById('desktop-betslip-container');
            if (reRenderDesktopInput) {
                desktopWrap.innerHTML = html;
            } else {
                const activeEl = document.activeElement;
                const focused = activeEl && desktopWrap.contains(activeEl) && activeEl.tagName === 'INPUT';
                if (!focused) {
                    desktopWrap.innerHTML = html;
                } else {
                    const pos = activeEl.selectionStart;
                    desktopWrap.innerHTML = html;
                    const inp = desktopWrap.querySelector('input[type="number"]');
                    if (inp) {
                        inp.focus();
                        inp.setSelectionRange(pos, pos);
                    }
                }
            }
            document.getElementById('mobile-betslip-container').innerHTML = html;
        }

        function placeParticipantBet() {
            const user = getCurrentUser();
            if (!user) return;
            if (user.role === 'admin') {
                showToast('Switch to a Participant account to place bets!', 'warning');
                return;
            }
            if (session.betslip.length === 0) return;

            const math = calcBetslipMath();
            if (math.stake < 50) {
                showToast('Minimum stake is 50 PTS.', 'error');
                return;
            }
            if (math.stake > user.balance) {
                showToast('Insufficient PTS balance!', 'error');
                return;
            }

            for (const leg of session.betslip) {
                const m = db.matches.find(x => x.id === leg.matchId);
                if (!m || m.status === 'LOCKED' || m.status === 'SETTLED') {
                    showToast(`"${leg.matchName}" is locked or settled. Remove it first.`, 'error');
                    return;
                }
            }

            user.balance -= math.stake;
            const ticket = {
                id: 'WD-' + Math.floor(100000 + Math.random() * 900000),
                username: user.username,
                timestamp: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
                stake: math.stake,
                totalOdds: math.totalOdds,
                bonusPct: math.bonusPct,
                potentialPayout: math.totalPayout,
                status: 'PENDING',
                legs: session.betslip.map(l => ({ ...l, status: 'PENDING' }))
            };

            db.bets.unshift(ticket);
            saveDatabase();

            session.betslip = [];
            if (session.mobileSlipOpen) toggleMobileSlipDrawer();

            updateHeaderUserUI();
            renderMatchesFeed();
            renderBetslip();
            showToast(`Ticket ${ticket.id} placed! Good luck on Wrin Diaz Bet!`, 'success');
        }

        // --- 7. LEADERBOARD & MY BETS ---
        function renderLeaderboard() {
            const participants = db.users
                .filter(u => u.role === 'participant')
                .sort((a, b) => b.balance - a.balance);

            document.getElementById('leaderboard-tbody').innerHTML = participants.map((p, idx) => {
                const total = p.wins + p.losses;
                const winRate = total > 0 ? Math.round((p.wins / total) * 100) : 0;
                const startBal = p.initialBalance || db.settings.welcomeBonus || 5000;
                const netProfit = p.balance - startBal;
                const isMe = p.username === session.currentUser;

                let rankHTML = `<span class="font-mono font-bold text-slate-400">#${idx + 1}</span>`;
                if (idx === 0) rankHTML = `<span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-wrin-gold text-wrin-bg font-black text-xs">1</span>`;
                if (idx === 1) rankHTML = `<span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-slate-300 text-wrin-bg font-black text-xs">2</span>`;
                if (idx === 2) rankHTML = `<span class="inline-flex items-center justify-center w-6 h-6 rounded-full bg-amber-700 text-white font-black text-xs">3</span>`;

                return `
                    <tr class="${isMe ? 'bg-wrin-green/10' : 'hover:bg-wrin-elevated/50'} transition-colors">
                        <td class="py-3.5 px-4">${rankHTML}</td>
                        <td class="py-3.5 px-4 font-extrabold text-white">
                            @${p.username}
                            ${isMe ? '<span class="ml-1.5 text-[10px] bg-wrin-green text-wrin-bg font-black px-1.5 py-0.5 rounded">YOU</span>' : ''}
                        </td>
                        <td class="py-3.5 px-4 text-center font-mono text-slate-300">${p.wins}W / ${p.losses}L</td>
                        <td class="py-3.5 px-4 text-center font-mono font-bold text-slate-200">${winRate}%</td>
                        <td class="py-3.5 px-4 text-right font-mono font-bold ${netProfit >= 0 ? 'text-wrin-green' : 'text-red-400'}">
                            ${netProfit >= 0 ? '+' : ''}${Math.round(netProfit).toLocaleString()}
                        </td>
                        <td class="py-3.5 px-4 text-right font-mono font-black text-white">${formatPTS(p.balance)}</td>
                    </tr>
                `;
            }).join('');
        }

        function filterMyBets(filter) {
            session.myBetsFilter = filter;
            document.querySelectorAll('.bet-subfilter').forEach(b => {
                b.classList.remove('bg-wrin-green', 'text-wrin-bg');
                b.classList.add('text-slate-400');
            });
            const active = document.getElementById(`bet-filter-${filter}`);
            if (active) {
                active.classList.add('bg-wrin-green', 'text-wrin-bg');
                active.classList.remove('text-slate-400');
            }
            renderMyBets();
        }

        function renderMyBets() {
            const container = document.getElementById('mybets-list-container');
            const tickets = db.bets.filter(b => {
                if (b.username !== session.currentUser) return false;
                if (session.myBetsFilter !== 'ALL' && b.status !== session.myBetsFilter) return false;
                return true;
            });

            if (tickets.length === 0) {
                container.innerHTML = `
                    <div class="bg-wrin-card border border-wrin-border rounded-2xl p-10 text-center">
                        <i class="fa-solid fa-receipt text-3xl text-slate-600 mb-2"></i>
                        <p class="text-sm font-extrabold text-slate-200">No bet tickets found here.</p>
                        <button onclick="switchMainView('sports')" class="mt-3 bg-wrin-green text-wrin-bg font-black text-xs px-4 py-2 rounded-xl">
                            Explore Fixtures
                        </button>
                    </div>
                `;
                return;
            }

            container.innerHTML = tickets.map(b => {
                const badges = {
                    PENDING: 'bg-wrin-gold/15 text-wrin-gold border-wrin-gold/30',
                    WON: 'bg-wrin-green/15 text-wrin-green border-wrin-green/30',
                    LOST: 'bg-red-500/15 text-red-400 border-red-500/30'
                };

                return `
                    <div class="bg-wrin-card border border-wrin-border rounded-2xl p-4">
                        <div class="flex items-center justify-between border-b border-wrin-border pb-2.5 mb-3">
                            <div>
                                <span class="font-mono font-extrabold text-xs text-slate-200">${b.id}</span>
                                <span class="text-xs text-slate-400 ml-2">• ${b.legs.length > 1 ? `Multibet (${b.legs.length} Legs)` : 'Single'} • ${b.timestamp}</span>
                            </div>
                            <span class="text-[11px] font-black uppercase px-2.5 py-0.5 rounded-lg border ${badges[b.status]}">${b.status === 'PENDING' ? 'OPEN' : b.status}</span>
                        </div>

                        <div class="flex flex-col gap-2 mb-3">
                            ${b.legs.map(leg => `
                                <div class="flex items-center justify-between text-xs bg-wrin-bg/80 px-3 py-2 rounded-xl border border-wrin-border/60">
                                    <div class="flex items-center gap-2">
                                        ${leg.status === 'WON' ? '<i class="fa-solid fa-circle-check text-wrin-green"></i>' :
                                          leg.status === 'LOST' ? '<i class="fa-solid fa-circle-xmark text-red-400"></i>' :
                                          '<i class="fa-regular fa-clock text-slate-500"></i>'}
                                        <div>
                                            <div class="font-bold text-slate-200">${leg.matchName}</div>
                                            <div class="text-[11px] text-slate-400">${leg.market}: <span class="text-white font-semibold">${leg.label}</span></div>
                                        </div>
                                    </div>
                                    <span class="font-mono font-bold text-slate-300">${leg.odds.toFixed(2)}</span>
                                </div>
                            `).join('')}
                        </div>

                        <div class="grid grid-cols-3 gap-2 pt-2 border-t border-wrin-border text-xs">
                            <div>
                                <span class="text-slate-400 block text-[11px]">Stake</span>
                                <span class="font-mono font-bold text-white">${formatPTS(b.stake)}</span>
                            </div>
                            <div class="text-center">
                                <span class="text-slate-400 block text-[11px]">Total Odds</span>
                                <span class="font-mono font-bold text-wrin-gold">${b.totalOdds.toFixed(2)}</span>
                            </div>
                            <div class="text-right">
                                <span class="text-slate-400 block text-[11px]">${b.status === 'WON' ? 'Paid Out' : 'Potential Payout'}</span>
                                <span class="font-mono font-black ${b.status === 'LOST' ? 'text-slate-500 line-through' : 'text-wrin-green'}">${formatPTS(b.potentialPayout)}</span>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // --- 8. FULL ADMIN CONTROL PANEL ---
        function switchAdminTab(tab) {
            session.adminTab = tab;
            document.querySelectorAll('.adm-tab-btn').forEach(b => {
                b.classList.remove('bg-wrin-gold', 'text-wrin-bg');
                b.classList.add('text-slate-300');
            });
            const active = document.getElementById(`adm-tab-${tab}`);
            if (active) {
                active.classList.add('bg-wrin-gold', 'text-wrin-bg');
                active.classList.remove('text-slate-300');
            }

            document.getElementById('admin-panel-fixtures').classList.add('hidden');
            document.getElementById('admin-panel-settle').classList.add('hidden');
            document.getElementById('admin-panel-users').classList.add('hidden');
            document.getElementById('admin-panel-settings').classList.add('hidden');

            if (tab === 'fixtures') {
                document.getElementById('admin-panel-fixtures').classList.remove('hidden');
                renderAdminFixtures();
            } else if (tab === 'settle') {
                document.getElementById('admin-panel-settle').classList.remove('hidden');
                document.getElementById('admin-panel-settle').classList.add('flex');
                renderAdminSettlements();
            } else if (tab === 'users') {
                document.getElementById('admin-panel-users').classList.remove('hidden');
                document.getElementById('admin-panel-users').classList.add('flex');
                renderAdminUsers();
            } else if (tab === 'settings') {
                document.getElementById('admin-panel-settings').classList.remove('hidden');
                document.getElementById('admin-panel-settings').classList.add('grid');
                const adminUser = db.users.find(u => u.role === 'admin');
                document.getElementById('setting-welcome-pts').value = db.settings.welcomeBonus;
                document.getElementById('setting-allow-reg').checked = db.settings.allowRegistration !== false;
                document.getElementById('setting-admin-pin').value = adminUser ? adminUser.pin : '1234';
            }
        }

        function renderAdminDashboard() {
            document.getElementById('admin-kpi-matches').textContent = db.matches.filter(m => m.status !== 'SETTLED').length;
            document.getElementById('admin-kpi-openbets').textContent = db.bets.filter(b => b.status === 'PENDING').length;
            document.getElementById('admin-kpi-users').textContent = db.users.filter(u => u.role === 'participant').length;
            document.getElementById('admin-kpi-bonus').textContent = formatPTS(db.settings.welcomeBonus);
            switchAdminTab(session.adminTab);
        }

        // 8A. Fixtures & Live Odds Manager
        function adminAddMatch(e) {
            e.preventDefault();
            const sport = document.getElementById('new-match-sport').value;
            const flags = { Football: '⚽', Basketball: '🏀', Tennis: '🎾', Rugby: '🏉', eSports: '🎮' };

            const match = {
                id: 'match_' + Date.now(),
                sport,
                league: document.getElementById('new-match-league').value.trim(),
                flag: flags[sport] || '🏆',
                home: document.getElementById('new-match-home').value.trim(),
                away: document.getElementById('new-match-away').value.trim(),
                time: document.getElementById('new-match-time').value.trim(),
                score: document.getElementById('new-match-status').value === 'LIVE' ? '0 - 0' : '',
                status: document.getElementById('new-match-status').value,
                odds: {
                    '1': parseFloat(document.getElementById('new-odd-1').value) || 2.00,
                    'X': parseFloat(document.getElementById('new-odd-x').value) || 0,
                    '2': parseFloat(document.getElementById('new-odd-2').value) || 2.00
                },
                ou25: {
                    over: parseFloat(document.getElementById('new-odd-over').value) || 1.85,
                    under: parseFloat(document.getElementById('new-odd-under').value) || 1.95
                },
                ggng: {
                    gg: parseFloat(document.getElementById('new-odd-gg').value) || 1.78,
                    ng: parseFloat(document.getElementById('new-odd-ng').value) || 2.02
                },
                result: null
            };

            db.matches.unshift(match);
            saveDatabase();
            document.getElementById('new-match-home').value = '';
            document.getElementById('new-match-away').value = '';
            renderAdminDashboard();
            showToast(`Published ${match.home} vs ${match.away}!`, 'success');
        }

        function adminUpdateOdd(matchId, field, value) {
            const m = db.matches.find(x => x.id === matchId);
            if (!m) return;
            const num = Math.max(1.01, parseFloat(value) || 1.01);
            if (field === '1' || field === 'X' || field === '2') m.odds[field] = num;
            if (field === 'over' || field === 'under') m.ou25[field] = num;
            if (field === 'gg' || field === 'ng') m.ggng[field] = num;
            saveDatabase();
            showToast(`Updated odds for ${m.home} vs ${m.away}`, 'success');
        }

        function adminUpdateMatchMeta(matchId, field, value) {
            const m = db.matches.find(x => x.id === matchId);
            if (!m) return;
            m[field] = value;
            if (field === 'status' && value === 'LIVE' && !m.score) m.score = '0 - 0';
            saveDatabase();
            renderAdminDashboard();
            showToast(`Updated ${m.home} vs ${m.away}`, 'success');
        }

        function adminDeleteMatch(matchId) {
            db.matches = db.matches.filter(m => m.id !== matchId);
            saveDatabase();
            renderAdminDashboard();
            showToast('Fixture deleted.', 'warning');
        }

        function renderAdminFixtures() {
            const list = document.getElementById('admin-fixtures-list');
            const active = db.matches.filter(m => m.status !== 'SETTLED');
            if (active.length === 0) {
                list.innerHTML = `<p class="text-xs text-slate-400 py-6 text-center">No active fixtures. Create one on the left!</p>`;
                return;
            }

            list.innerHTML = active.map(m => `
                <div class="bg-wrin-bg border border-wrin-border rounded-xl p-3.5 flex flex-col gap-3">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <span class="text-[11px] font-bold text-slate-400">${m.sport} • ${m.league}</span>
                            <h4 class="font-extrabold text-sm text-white">${m.home} vs ${m.away}</h4>
                        </div>
                        <div class="flex items-center gap-2">
                            <input type="text" value="${m.score || ''}" placeholder="Score (2-1)" onchange="adminUpdateMatchMeta('${m.id}', 'score', this.value)" class="w-24 bg-wrin-card border border-wrin-border rounded-lg px-2 py-1 text-xs font-mono text-wrin-green text-center" title="Score">
                            <select onchange="adminUpdateMatchMeta('${m.id}', 'status', this.value)" class="bg-wrin-card border border-wrin-border rounded-lg px-2.5 py-1 text-xs font-bold text-white">
                                <option value="UPCOMING" ${m.status === 'UPCOMING' ? 'selected' : ''}>Upcoming</option>
                                <option value="LIVE" ${m.status === 'LIVE' ? 'selected' : ''}>Live</option>
                                <option value="LOCKED" ${m.status === 'LOCKED' ? 'selected' : ''}>Locked</option>
                            </select>
                            <button onclick="adminDeleteMatch('${m.id}')" title="Delete Match" class="bg-red-500/15 hover:bg-red-500 text-red-400 hover:text-white px-2.5 py-1 rounded-lg text-xs transition-colors">
                                <i class="fa-solid fa-trash"></i>
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-3 sm:grid-cols-7 gap-2 text-[11px]">
                        <div>
                            <label class="text-slate-500 block">1</label>
                            <input type="number" step="0.01" value="${m.odds['1']}" onchange="adminUpdateOdd('${m.id}', '1', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">X</label>
                            <input type="number" step="0.01" value="${m.odds['X']}" onchange="adminUpdateOdd('${m.id}', 'X', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">2</label>
                            <input type="number" step="0.01" value="${m.odds['2']}" onchange="adminUpdateOdd('${m.id}', '2', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">O 2.5</label>
                            <input type="number" step="0.01" value="${m.ou25.over}" onchange="adminUpdateOdd('${m.id}', 'over', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">U 2.5</label>
                            <input type="number" step="0.01" value="${m.ou25.under}" onchange="adminUpdateOdd('${m.id}', 'under', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">GG</label>
                            <input type="number" step="0.01" value="${m.ggng.gg}" onchange="adminUpdateOdd('${m.id}', 'gg', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                        <div>
                            <label class="text-slate-500 block">NG</label>
                            <input type="number" step="0.01" value="${m.ggng.ng}" onchange="adminUpdateOdd('${m.id}', 'ng', this.value)" class="w-full bg-wrin-card border border-wrin-border rounded px-2 py-1 font-mono text-white">
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // 8B. Match Settlement Engine with Final Score Auto-Suggestion
        function autoSuggestFromScore(matchId, scoreStr) {
            const parts = scoreStr.split('-').map(s => parseInt(s.trim(), 10));
            if (parts.length !== 2 || isNaN(parts[0]) || isNaN(parts[1])) return;
            const [homeGoals, awayGoals] = parts;

            const sel1X2 = document.getElementById(`settle-1x2-${matchId}`);
            const selOU = document.getElementById(`settle-ou-${matchId}`);
            const selGG = document.getElementById(`settle-gg-${matchId}`);

            if (sel1X2) sel1X2.value = homeGoals > awayGoals ? '1' : homeGoals < awayGoals ? '2' : 'X';
            if (selOU) selOU.value = (homeGoals + awayGoals) > 2.5 ? 'OVER' : 'UNDER';
            if (selGG) selGG.value = (homeGoals > 0 && awayGoals > 0) ? 'GG' : 'NG';
        }

        function renderAdminSettlements() {
            const list = document.getElementById('admin-settle-list');
            const active = db.matches.filter(m => m.status !== 'SETTLED');
            if (active.length === 0) {
                list.innerHTML = `<p class="text-xs text-slate-400 py-6 text-center">All matches have been settled!</p>`;
                return;
            }

            list.innerHTML = active.map(m => {
                const pendingLegs = db.bets.reduce((sum, b) => {
                    if (b.status !== 'PENDING') return sum;
                    return sum + b.legs.filter(l => l.matchId === m.id && l.status === 'PENDING').length;
                }, 0);

                return `
                    <div class="bg-wrin-bg border border-wrin-border rounded-xl p-4 flex flex-col xl:flex-row xl:items-center justify-between gap-4">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="text-xs font-bold text-slate-400">${m.league}</span>
                                <span class="bg-wrin-gold/15 text-wrin-gold text-[10px] font-extrabold px-2 py-0.5 rounded">
                                    ${pendingLegs} Open Bet Pick(s)
                                </span>
                            </div>
                            <h4 class="font-black text-base text-white mt-0.5">${m.home} vs ${m.away}</h4>
                        </div>

                        <div class="flex flex-wrap items-end gap-2.5">
                            <div>
                                <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">Final Score</label>
                                <input type="text" id="settle-score-${m.id}" value="${m.score || ''}" oninput="autoSuggestFromScore('${m.id}', this.value)" placeholder="e.g. 2 - 1" class="w-24 bg-wrin-card border border-wrin-border focus:border-wrin-green rounded-lg px-2.5 py-2 text-xs font-mono text-wrin-green text-center focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">1X2 Result</label>
                                <select id="settle-1x2-${m.id}" class="bg-wrin-card border border-wrin-border rounded-lg px-2.5 py-2 text-xs font-bold text-white">
                                    <option value="1">Home Win (1)</option>
                                    <option value="X">Draw (X)</option>
                                    <option value="2">Away Win (2)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">O/U 2.5</label>
                                <select id="settle-ou-${m.id}" class="bg-wrin-card border border-wrin-border rounded-lg px-2.5 py-2 text-xs font-bold text-white">
                                    <option value="OVER">Over 2.5</option>
                                    <option value="UNDER">Under 2.5</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-[10px] font-bold uppercase text-slate-400 mb-1">GG / NG</label>
                                <select id="settle-gg-${m.id}" class="bg-wrin-card border border-wrin-border rounded-lg px-2.5 py-2 text-xs font-bold text-white">
                                    <option value="GG">Yes (GG)</option>
                                    <option value="NG">No (NG)</option>
                                </select>
                            </div>
                            <button onclick="adminSettleMatch('${m.id}')" class="bg-wrin-green hover:bg-wrin-greenDark text-wrin-bg font-black text-xs px-4 py-2 rounded-lg transition-all shadow">
                                Settle Match & Pay Winners
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            // Trigger auto-suggest if any match already has a live score
            active.forEach(m => {
                if (m.score) autoSuggestFromScore(m.id, m.score);
            });
        }

        function adminSettleMatch(matchId) {
            const match = db.matches.find(m => m.id === matchId);
            if (!match) return;

            const finalScore = document.getElementById(`settle-score-${matchId}`).value.trim();
            const res1X2 = document.getElementById(`settle-1x2-${matchId}`).value;
            const resOU = document.getElementById(`settle-ou-${matchId}`).value;
            const resGG = document.getElementById(`settle-gg-${matchId}`).value;

            if (finalScore) match.score = finalScore;
            match.status = 'SETTLED';
            match.result = { '1X2': res1X2, 'O/U 2.5': resOU, 'GG/NG': resGG };

            let gradedTickets = 0;
            let winnersPaid = 0;

            db.bets.forEach(ticket => {
                if (ticket.status !== 'PENDING') return;

                let touched = false;
                ticket.legs.forEach(leg => {
                    if (leg.matchId === matchId && leg.status === 'PENDING') {
                        touched = true;
                        leg.status = (leg.pick === match.result[leg.market]) ? 'WON' : 'LOST';
                    }
                });

                if (!touched) return;

                const anyLost = ticket.legs.some(l => l.status === 'LOST');
                const allWon = ticket.legs.every(l => l.status === 'WON');

                if (anyLost) {
                    ticket.status = 'LOST';
                    gradedTickets++;
                    const owner = db.users.find(u => u.username === ticket.username);
                    if (owner) owner.losses += 1;
                } else if (allWon) {
                    ticket.status = 'WON';
                    gradedTickets++;
                    winnersPaid++;
                    const owner = db.users.find(u => u.username === ticket.username);
                    if (owner) {
                        owner.balance += ticket.potentialPayout;
                        owner.wins += 1;
                    }
                }
            });

            saveDatabase();
            renderAdminDashboard();
            showToast(`Settled ${match.home} vs ${match.away}! Graded ${gradedTickets} ticket(s) & paid ${winnersPaid} winner(s).`, 'success');
        }

        // 8C. Participants & Points Manager
        function renderAdminUsers() {
            const participants = db.users.filter(u => u.role === 'participant');
            document.getElementById('admin-users-tbody').innerHTML = participants.map(u => `
                <tr class="hover:bg-wrin-elevated/40">
                    <td class="py-3 px-4 font-extrabold text-white">@${u.username}</td>
                    <td class="py-3 px-4 font-mono text-slate-400">${u.pin}</td>
                    <td class="py-3 px-4 font-mono font-black text-wrin-green">${formatPTS(u.balance)}</td>
                    <td class="py-3 px-4 font-mono text-slate-300">${u.wins}W / ${u.losses}L</td>
                    <td class="py-3 px-4 text-right">
                        <div class="inline-flex flex-wrap justify-end gap-1.5">
                            <button onclick="adminAdjustPoints('${u.username}', 500)" class="bg-wrin-green/15 hover:bg-wrin-green text-wrin-green hover:text-wrin-bg font-mono font-bold text-[11px] px-2 py-1 rounded-lg transition-colors">
                                +500 PTS
                            </button>
                            <button onclick="adminAdjustPoints('${u.username}', 1000)" class="bg-wrin-green/15 hover:bg-wrin-green text-wrin-green hover:text-wrin-bg font-mono font-bold text-[11px] px-2 py-1 rounded-lg transition-colors">
                                +1,000 PTS
                            </button>
                            <button onclick="adminPromptCustomPoints('${u.username}')" class="bg-wrin-elevated hover:bg-slate-700 border border-wrin-border text-white font-bold text-[11px] px-2.5 py-1 rounded-lg">
                                Custom
                            </button>
                            <button onclick="adminPromptResetPin('${u.username}')" class="bg-wrin-elevated hover:bg-slate-700 border border-wrin-border text-wrin-gold font-bold text-[11px] px-2.5 py-1 rounded-lg">
                                Reset PIN
                            </button>
                            <button onclick="adminDeleteUser('${u.username}')" class="bg-red-500/15 hover:bg-red-500 text-red-400 hover:text-white font-bold text-[11px] px-2.5 py-1 rounded-lg">
                                Delete
                            </button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        function adminAdjustPoints(username, delta) {
            const u = db.users.find(x => x.username === username);
            if (!u) return;
            u.balance = Math.max(0, u.balance + delta);
            saveDatabase();
            renderAdminUsers();
            showToast(`Updated @${username} balance to ${formatPTS(u.balance)}`, 'success');
        }

        function adminPromptCustomPoints(username) {
            openCustomModal(
                `Adjust Points for @${username}`,
                'Enter a positive number to grant bonus points or negative (e.g. -500) to deduct:',
                true,
                '2000',
                (val) => {
                    const delta = parseInt(val, 10);
                    if (!isNaN(delta)) adminAdjustPoints(username, delta);
                }
            );
        }

        function adminPromptResetPin(username) {
            openCustomModal(
                `Reset PIN for @${username}`,
                'Enter a new 4-digit PIN for this participant:',
                true,
                '1234',
                (val) => {
                    const clean = val.trim();
                    if (clean.length >= 4) {
                        const u = db.users.find(x => x.username === username);
                        if (u) {
                            u.pin = clean;
                            saveDatabase();
                            renderAdminUsers();
                            showToast(`PIN reset for @${username}`, 'success');
                        }
                    } else {
                        showToast('PIN must be at least 4 characters.', 'error');
                    }
                }
            );
        }

        function adminDeleteUser(username) {
            openCustomModal(
                `Delete Participant @${username}?`,
                'This will permanently remove the participant from Wrin Diaz Bet.',
                false,
                '',
                () => {
                    db.users = db.users.filter(u => u.username !== username);
                    saveDatabase();
                    renderAdminDashboard();
                    showToast(`Deleted @${username}`, 'warning');
                }
            );
        }

        // 8D. Platform Settings & Reset
        function savePlatformSettings() {
            const bonus = Math.max(100, parseInt(document.getElementById('setting-welcome-pts').value, 10) || 5000);
            const allowReg = document.getElementById('setting-allow-reg').checked;
            const newAdminPin = document.getElementById('setting-admin-pin').value.trim();

            if (newAdminPin.length < 4) {
                showToast('Admin PIN must be at least 4 characters.', 'error');
                return;
            }

            db.settings.welcomeBonus = bonus;
            db.settings.allowRegistration = allowReg;
            const adminUser = db.users.find(u => u.role === 'admin');
            if (adminUser) adminUser.pin = newAdminPin;

            saveDatabase();
            renderAdminDashboard();
            showToast('Wrin Diaz Bet platform settings updated!', 'success');
        }

        function confirmResetDemoData() {
            openCustomModal(
                'Reset Wrin Diaz Bet Demo Data?',
                'This will restore default fixtures, demo participants, and reset Admin PIN to 1234.',
                false,
                '',
                () => {
                    db = JSON.parse(JSON.stringify(DEFAULT_DATA));
                    saveDatabase(db);
                    renderAdminDashboard();
                    showToast('Demo data restored!', 'warning');
                }
            );
        }

        // --- 9. MODAL HELPER ---
        let modalConfirmFn = null;
        function openCustomModal(title, desc, showInput, defaultVal, onConfirm) {
            document.getElementById('modal-title').textContent = title;
            document.getElementById('modal-desc').textContent = desc;
            const wrap = document.getElementById('modal-input-wrap');
            const inp = document.getElementById('modal-input');
            if (showInput) {
                wrap.classList.remove('hidden');
                inp.value = defaultVal;
            } else {
                wrap.classList.add('hidden');
            }
            modalConfirmFn = onConfirm;
            document.getElementById('custom-modal').classList.remove('hidden');
        }

        function closeCustomModal() {
            document.getElementById('custom-modal').classList.add('hidden');
            modalConfirmFn = null;
        }

        document.getElementById('modal-confirm-btn').addEventListener('click', () => {
            const val = document.getElementById('modal-input').value;
            if (modalConfirmFn) modalConfirmFn(val);
            closeCustomModal();
        });

        // --- 10. BOOT ---
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('reg-welcome-pts').textContent = formatPTS(db.settings.welcomeBonus);
        });
    </script>
</body>
</html>