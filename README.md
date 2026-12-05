DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Wrindiaz Live | Private Match Club</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.120.0/dist/umd/supabase.min.js"></script>
  <style>
    body { background-color: #0b0f17; color: #f1f5f9; font-family: 'Inter', system-ui, sans-serif; }
    .betika-green { background-color: #65b32e; }
    .betika-green:hover { background-color: #569c25; }
    .betika-yellow { background-color: #facc15; color: #0f172a; }
    .card-dark { background-color: #131b2b; border: 1px solid #1e293b; }
    .odds-btn { background-color: #1e293b; border: 1px solid #334155; transition: all 0.15s; }
    .odds-btn:hover { border-color: #65b32e; background-color: #263449; }
    .odds-btn.active { background-color: #65b32e; color: #ffffff; border-color: #65b32e; font-weight: 700; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- TOP NAVBAR -->
  <header class="bg-[#0f1623] border-b border-slate-800 sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg betika-green flex items-center justify-center font-black text-white text-xl shadow">W</div>
        <div>
          <span class="font-extrabold text-lg tracking-tight text-white">WRINDIAZ<span class="text-[#65b32e]">LIVE</span></span>
          <span class="hidden sm:inline-block ml-2 text-xs px-2 py-0.5 rounded bg-slate-800 text-slate-300 border border-slate-700">Private Club</span>
        </div>
      </div>

      <div id="nav-user-area" class="flex items-center gap-3">
        <button onclick="openConfigModal()" class="text-xs px-3 py-1.5 rounded bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700">
          ⚙ Supabase Keys
        </button>
      </div>
    </div>
  </header>

  <!-- MAIN CONTAINER -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-6">

    <!-- 1. SUPABASE CONNECTION BANNER (Shown until configured) -->
    <div id="setup-alert" class="hidden card-dark rounded-xl p-6 mb-6 border-l-4 border-l-yellow-400">
      <h2 class="text-lg font-bold text-yellow-400 mb-1">Connect Your Supabase Project</h2>
      <p class="text-sm text-slate-300 mb-4">Enter your <strong>Project URL</strong> and <strong>Publishable Key</strong> (<code>sb_publishable_...</code>) from Supabase Settings &rarr; API Keys. Never use your secret key here.</p>
      <div class="grid sm:grid-cols-2 gap-3 mb-4">
        <input id="cfg-url" type="url" placeholder="https://your-project.supabase.co" class="w-full px-3 py-2 rounded bg-slate-900 border border-slate-700 text-sm text-white" />
        <input id="cfg-key" type="text" placeholder="sb_publishable_..." class="w-full px-3 py-2 rounded bg-slate-900 border border-slate-700 text-sm text-white" />
      </div>
      <button onclick="saveSupabaseConfig()" class="betika-green text-white font-semibold text-sm px-5 py-2.5 rounded-lg">Save & Connect</button>
    </div>

    <!-- 2. PRIVATE AUTH GATE (No outsider access; participants must sign in) -->
    <section id="auth-section" class="max-w-md mx-auto mt-8 card-dark rounded-2xl p-6 shadow-xl">
      <div class="flex border-b border-slate-800 mb-5">
        <button id="tab-login" onclick="switchAuthTab('login')" class="flex-1 pb-3 text-sm font-bold border-b-2 border-[#65b32e] text-white">Member Sign In</button>
        <button id="tab-register" onclick="switchAuthTab('register')" class="flex-1 pb-3 text-sm font-semibold text-slate-400">Request Invite / Register</button>
      </div>

      <form id="auth-form" onsubmit="handleAuthSubmit(event)" class="space-y-4">
        <div id="name-field" class="hidden">
          <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Display Name</label>
          <input id="auth-name" type="text" placeholder="e.g. Alex" class="w-full px-3 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-sm text-white" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Email Address</label>
          <input id="auth-email" type="email" required placeholder="member@example.com" class="w-full px-3 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-sm text-white" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-400 uppercase mb-1">Password</label>
          <input id="auth-password" type="password" required minlength="6" placeholder="••••••••" class="w-full px-3 py-2.5 rounded-lg bg-slate-900 border border-slate-700 text-sm text-white" />
        </div>
        <p id="auth-msg" class="text-xs text-rose-400 hidden"></p>
        <button type="submit" id="auth-submit-btn" class="w-full betika-green text-white font-bold py-2.5 rounded-lg text-sm">Sign In to Private Club</button>
      </form>
      <p class="mt-4 text-xs text-slate-400 leading-relaxed">
        <strong>Security Note:</strong> The very first account registered becomes the <strong>Single Admin</strong>. All subsequent registrations stay <em>Pending</em> until approved by the Admin.
      </p>
    </section>

    <!-- 3. PENDING APPROVAL SCREEN (Outsider / Unapproved Barrier) -->
    <section id="pending-section" class="hidden max-w-lg mx-auto mt-10 card-dark rounded-2xl p-8 text-center">
      <div class="w-12 h-12 rounded-full bg-yellow-500/20 text-yellow-400 flex items-center justify-center mx-auto mb-4 text-xl font-bold">⏳</div>
      <h2 class="text-xl font-bold text-white mb-2">Awaiting Admin Approval</h2>
      <p class="text-sm text-slate-300 mb-6">Your account is registered, but this is a private, closed-group dashboard. Only participants approved by the Admin can view matches or submit entries.</p>
      <button onclick="loadCurrentUser()" class="px-4 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-sm font-semibold text-white">Refresh Status</button>
    </section>

    <!-- 4. PARTICIPANT DASHBOARD (Main View — Strictly Participant-Focused) -->
    <section id="participant-dashboard" class="hidden">
      <!-- Role & Mode Switcher Bar (Admin Vault button ONLY rendered if profile.role === 'admin') -->
      <div class="flex flex-wrap items-center justify-between gap-3 mb-6 bg-slate-900/80 p-3 rounded-xl border border-slate-800">
        <div class="flex items-center gap-2">
          <button id="btn-view-participant" onclick="switchDashboardMode('participant')" class="px-4 py-2 rounded-lg text-xs font-bold betika-green text-white">
            Participant Match Board
          </button>
          <button id="btn-view-admin" onclick="switchDashboardMode('admin')" class="hidden px-4 py-2 rounded-lg text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40 hover:bg-amber-500/30">
            🔒 Private Admin Vault
          </button>
        </div>
        <div class="text-xs text-slate-400">
          Points Balance: <span id="user-balance" class="font-bold text-[#65b32e] text-sm">0.00</span> PTS
        </div>
      </div>

      <!-- PARTICIPANT VIEW GRID -->
      <div id="participant-view-grid" class="grid lg:grid-cols-3 gap-6">
        <!-- Left 2 Cols: Curated Matches -->
        <div class="lg:col-span-2 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-extrabold text-white">Curated Matches</h2>
            <button onclick="fetchMatches()" class="text-xs text-[#65b32e] hover:underline">↻ Refresh Odds</button>
          </div>
          <div id="matches-list" class="space-y-3"></div>
        </div>

        <!-- Right Col: Entry Slip & My History -->
        <div class="space-y-6">
          <!-- Active Entry Slip -->
          <div class="card-dark rounded-xl p-5">
            <h3 class="text-sm font-extrabold uppercase tracking-wider text-slate-300 mb-3">Entry Slip</h3>
            <div id="slip-empty" class="text-xs text-slate-400 py-4 text-center border border-dashed border-slate-700 rounded-lg">
              Select Home (1), Draw (X), or Away (2) on any open match to add to your slip.
            </div>
            <div id="slip-active" class="hidden space-y-3">
              <div class="p-3 rounded-lg bg-slate-900 border border-slate-800">
                <div class="flex justify-between items-start">
                  <div>
                    <p id="slip-match-title" class="text-sm font-bold text-white"></p>
                    <p id="slip-pick-label" class="text-xs text-[#65b32e] font-semibold mt-0.5"></p>
                  </div>
                  <button onclick="clearSlip()" class="text-xs text-slate-400 hover:text-rose-400">✕</button>
                </div>
              </div>
              <div>
                <label class="block text-xs text-slate-400 mb-1">Entry Points</label>
                <input id="slip-stake" type="number" min="1" step="1" value="100" oninput="updatePotentialReturn()" class="w-full px-3 py-2 rounded-lg bg-slate-900 border border-slate-700 text-sm font-bold text-white" />
              </div>
              <div class="flex justify-between text-xs text-slate-300 pt-1">
                <span>Potential Return:</span>
                <span id="slip-return" class="font-extrabold text-[#65b32e] text-sm">0.00 PTS</span>
              </div>
              <button onclick="submitEntry()" class="w-full betika-yellow font-extrabold py-2.5 rounded-lg text-sm shadow">
                Confirm Entry
              </button>
            </div>
          </div>

          <!-- Participant's Own Slips (Strictly Private to This User) -->
          <div class="card-dark rounded-xl p-5">
            <h3 class="text-sm font-extrabold uppercase tracking-wider text-slate-300 mb-3">My Private Entries</h3>
            <div id="my-slips-list" class="space-y-2.5 max-h-96 overflow-y-auto"></div>
          </div>
        </div>
      </div>

      <!-- 5. SEPARATE PRIVATE ADMIN VAULT (Hidden from Participant Dashboard; Enforced by Supabase RLS) -->
      <div id="admin-vault-view" class="hidden space-y-6">
        <div class="card-dark rounded-xl p-6 border-amber-500/30">
          <h2 class="text-lg font-extrabold text-amber-300 mb-1">Admin Match Fixer & Odds Control</h2>
          <p class="text-xs text-slate-400 mb-4">Create custom matches, set exact odds, lock entries before kickoff, and settle results.</p>

          <form onsubmit="handleCreateMatch(event)" class="grid sm:grid-cols-2 lg:grid-cols-6 gap-3">
            <input id="m-league" type="text" required placeholder="League / Event" value="Private Cup" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <input id="m-home" type="text" required placeholder="Home Team" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <input id="m-away" type="text" required placeholder="Away Team" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <input id="m-odd-1" type="number" step="0.01" min="1.01" required placeholder="1 (Home) e.g. 1.85" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <input id="m-odd-x" type="number" step="0.01" min="1.01" required placeholder="X (Draw) e.g. 3.40" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <input id="m-odd-2" type="number" step="0.01" min="1.01" required placeholder="2 (Away) e.g. 4.20" class="px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            <div class="sm:col-span-2 lg:col-span-4">
              <input id="m-kickoff" type="datetime-local" required class="w-full px-3 py-2 rounded bg-slate-900 border border-slate-700 text-xs text-white" />
            </div>
            <button type="submit" class="sm:col-span-2 betika-green text-white font-bold text-xs py-2.5 rounded-lg">
              + Publish Match
            </button>
          </form>
        </div>

        <!-- Admin Match Management & Settlement Table -->
        <div class="card-dark rounded-xl p-6">
          <h3 class="text-sm font-extrabold uppercase tracking-wider text-slate-300 mb-3">Manage & Settle Matches</h3>
          <div id="admin-matches-list" class="space-y-3"></div>
        </div>

        <!-- Admin Participant Access & Points Allocation -->
        <div class="card-dark rounded-xl p-6">
          <h3 class="text-sm font-extrabold uppercase tracking-wider text-slate-300 mb-3">Participant Access & Points Control</h3>
          <p class="text-xs text-slate-400 mb-3">Approve invited participants, suspend outsiders, or allocate club points.</p>
          <div id="admin-users-list" class="space-y-2.5"></div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // CONFIGURATION (Replace with your Supabase Project URL & Publishable Key)
    // =========================================================================
    const DEFAULT_SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
    const DEFAULT_SUPABASE_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";

    let supabaseClient = null;
    let currentUser = null;
    let currentProfile = null;
    let authMode = 'login';
    let selectedSlip = null;
    let cachedMatches = [];

    function getCredentials() {
      const url = localStorage.getItem('wrindiaz_sb_url') || DEFAULT_SUPABASE_URL;
      const key = localStorage.getItem('wrindiaz_sb_key') || DEFAULT_SUPABASE_KEY;
      return { url, key };
    }

    function openConfigModal() {
      const { url, key } = getCredentials();
      document.getElementById('cfg-url').value = url.startsWith('http') ? url : '';
      document.getElementById('cfg-key').value = key.startsWith('sb_') || key.startsWith('ey') ? key : '';
      document.getElementById('setup-alert').classList.remove('hidden');
    }

    function saveSupabaseConfig() {
      const url = document.getElementById('cfg-url').value.trim();
      const key = document.getElementById('cfg-key').value.trim();
      if (!url || !key) return alert('Enter both your Supabase Project URL and Publishable Key.');
      localStorage.setItem('wrindiaz_sb_url', url);
      localStorage.setItem('wrindiaz_sb_key', key);
      document.getElementById('setup-alert').classList.add('hidden');
      initApp();
    }

    async function initApp() {
      const { url, key } = getCredentials();
      if (!url.startsWith('http') || key === 'YOUR_SUPABASE_PUBLISHABLE_KEY') {
        document.getElementById('setup-alert').classList.remove('hidden');
        return;
      }
      supabaseClient = window.supabase.createClient(url, key);
      await loadCurrentUser();
    }

    // =========================================================================
    // AUTHENTICATION & ROLE ROUTING
    // =========================================================================
    function switchAuthTab(mode) {
      authMode = mode;
      document.getElementById('name-field').classList.toggle('hidden', mode === 'login');
      document.getElementById('tab-login').className = mode === 'login'
        ? 'flex-1 pb-3 text-sm font-bold border-b-2 border-[#65b32e] text-white'
        : 'flex-1 pb-3 text-sm font-semibold text-slate-400';
      document.getElementById('tab-register').className = mode === 'register'
        ? 'flex-1 pb-3 text-sm font-bold border-b-2 border-[#65b32e] text-white'
        : 'flex-1 pb-3 text-sm font-semibold text-slate-400';
      document.getElementById('auth-submit-btn').textContent = mode === 'login'
        ? 'Sign In to Private Club'
        : 'Submit Membership Request';
    }

    async function handleAuthSubmit(e) {
      e.preventDefault();
      if (!supabaseClient) return openConfigModal();
      const email = document.getElementById('auth-email').value.trim();
      const password = document.getElementById('auth-password').value;
      const displayName = document.getElementById('auth-name').value.trim();
      const msgEl = document.getElementById('auth-msg');
      msgEl.classList.add('hidden');

      let res;
      if (authMode === 'login') {
        res = await supabaseClient.auth.signInWithPassword({ email, password });
      } else {
        res = await supabaseClient.auth.signUp({
          email,
          password,
          options: { data: { display_name: displayName || email.split('@')[0] } }
        });
      }

      if (res.error) {
        msgEl.textContent = res.error.message;
        msgEl.classList.remove('hidden');
        return;
      }
      await loadCurrentUser();
    }

    async function signOut() {
      if (supabaseClient) await supabaseClient.auth.signOut();
      currentUser = null;
      currentProfile = null;
      selectedSlip = null;
      location.reload();
    }

    async function loadCurrentUser() {
      const { data: { session } } = await supabaseClient.auth.getSession();
      const authSec = document.getElementById('auth-section');
      const pendSec = document.getElementById('pending-section');
      const dashSec = document.getElementById('participant-dashboard');

      if (!session) {
        authSec.classList.remove('hidden');
        pendSec.classList.add('hidden');
        dashSec.classList.add('hidden');
        return;
      }

      currentUser = session.user;
      const { data: profile, error } = await supabaseClient
        .from('profiles')
        .select('*')
        .eq('id', currentUser.id)
        .single();

      if (error || !profile) {
        alert('Profile not found. Make sure you ran schema.sql in Supabase SQL Editor.');
        return;
      }

      currentProfile = profile;
      document.getElementById('nav-user-area').innerHTML = `
        <span class="text-xs text-slate-300 font-semibold">${escapeHtml(profile.display_name)}</span>
        <span class="text-[10px] uppercase px-2 py-0.5 rounded font-bold ${profile.role === 'admin' ? 'bg-amber-500/20 text-amber-300' : 'bg-emerald-500/20 text-emerald-300'}">${profile.role}</span>
        <button onclick="openConfigModal()" class="text-xs px-2.5 py-1 rounded bg-slate-800 text-slate-300">Keys</button>
        <button onclick="signOut()" class="text-xs px-2.5 py-1 rounded bg-rose-950 text-rose-300 border border-rose-800">Logout</button>
      `;

      authSec.classList.add('hidden');

      if (profile.role !== 'admin' && profile.role !== 'participant') {
        pendSec.classList.remove('hidden');
        dashSec.classList.add('hidden');
        return;
      }

      pendSec.classList.add('hidden');
      dashSec.classList.remove('hidden');
      document.getElementById('user-balance').textContent = Number(profile.points_balance).toFixed(2);

      // Show Private Admin Vault button ONLY if database profile.role === 'admin'
      document.getElementById('btn-view-admin').classList.toggle('hidden', profile.role !== 'admin');

      await Promise.all([fetchMatches(), fetchMySlips()]);
      if (profile.role === 'admin') {
        await fetchAllParticipants();
      }
    }

    function switchDashboardMode(mode) {
      const isAdminMode = mode === 'admin' && currentProfile?.role === 'admin';
      document.getElementById('participant-view-grid').classList.toggle('hidden', isAdminMode);
      document.getElementById('admin-vault-view').classList.toggle('hidden', !isAdminMode);
      document.getElementById('btn-view-participant').className = !isAdminMode
        ? 'px-4 py-2 rounded-lg text-xs font-bold betika-green text-white'
        : 'px-4 py-2 rounded-lg text-xs font-bold bg-slate-800 text-slate-300';
      document.getElementById('btn-view-admin').className = isAdminMode
        ? 'px-4 py-2 rounded-lg text-xs font-bold bg-amber-500 text-slate-950'
        : 'px-4 py-2 rounded-lg text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40';
    }

    // =========================================================================
    // PARTICIPANT MATCH BOARD & SLIP LOGIC
    // =========================================================================
    async function fetchMatches() {
      const { data, error } = await supabaseClient
        .from('matches')
        .select('*')
        .order('kickoff_time', { ascending: true });

      if (error) return console.error(error);
      cachedMatches = data || [];
      renderParticipantMatches();
      if (currentProfile?.role === 'admin') renderAdminMatches();
    }

    function renderParticipantMatches() {
      const list = document.getElementById('matches-list');
      if (!cachedMatches.length) {
        list.innerHTML = `<div class="card-dark rounded-xl p-8 text-center text-sm text-slate-400">No matches scheduled yet. Waiting for Admin to publish fixtures.</div>`;
        return;
      }

      list.innerHTML = cachedMatches.map(m => {
        const isOpen = m.status === 'open';
        const sel = selectedSlip?.matchId === m.id ? selectedSlip.selection : null;
        return `
          <div class="card-dark rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <div class="flex items-center gap-2 text-xs text-slate-400 mb-1">
                <span class="font-semibold text-[#65b32e]">${escapeHtml(m.league)}</span>
                <span>•</span>
                <span>${new Date(m.kickoff_time).toLocaleString()}</span>
                <span class="px-2 py-0.5 rounded text-[10px] uppercase font-bold ${isOpen ? 'bg-emerald-500/20 text-emerald-300' : 'bg-slate-800 text-slate-400'}">
                  ${m.status}${m.winning_outcome ? ' (' + m.winning_outcome + ')' : ''}
                </span>
              </div>
              <div class="text-base font-bold text-white">${escapeHtml(m.home_team)} <span class="text-slate-500 text-xs mx-1">vs</span> ${escapeHtml(m.away_team)}</div>
            </div>

            <div class="grid grid-cols-3 gap-2 min-w-[230px]">
              ${renderOddButton(m, 'HOME', '1', m.odds_home, isOpen, sel === 'HOME')}
              ${renderOddButton(m, 'DRAW', 'X', m.odds_draw, isOpen, sel === 'DRAW')}
              ${renderOddButton(m, 'AWAY', '2', m.odds_away, isOpen, sel === 'AWAY')}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderOddButton(match, code, label, odd, isOpen, isSelected) {
      return `
        <button
          ${!isOpen ? 'disabled' : ''}
          onclick="selectOdd('${match.id}', '${code}', ${odd})"
          class="odds-btn rounded-lg py-2 px-3 text-center ${isSelected ? 'active' : ''} ${!isOpen ? 'opacity-40 cursor-not-allowed' : ''}">
          <div class="text-[10px] text-slate-400 ${isSelected ? 'text-white' : ''}">${label}</div>
          <div class="text-sm font-extrabold">${Number(odd).toFixed(2)}</div>
        </button>
      `;
    }

    function selectOdd(matchId, selection, odds) {
      const match = cachedMatches.find(m => m.id === matchId);
      if (!match || match.status !== 'open') return;
      selectedSlip = {
        matchId,
        title: `${match.home_team} vs ${match.away_team}`,
        selection,
        odds: Number(odds)
      };
      document.getElementById('slip-empty').classList.add('hidden');
      document.getElementById('slip-active').classList.remove('hidden');
      document.getElementById('slip-match-title').textContent = selectedSlip.title;
      document.getElementById('slip-pick-label').textContent = `Pick: ${selection} @ ${selectedSlip.odds.toFixed(2)}`;
      updatePotentialReturn();
      renderParticipantMatches();
    }

    function clearSlip() {
      selectedSlip = null;
      document.getElementById('slip-empty').classList.remove('hidden');
      document.getElementById('slip-active').classList.add('hidden');
      renderParticipantMatches();
    }

    function updatePotentialReturn() {
      if (!selectedSlip) return;
      const stake = Number(document.getElementById('slip-stake').value || 0);
      document.getElementById('slip-return').textContent = (stake * selectedSlip.odds).toFixed(2) + ' PTS';
    }

    async function submitEntry() {
      if (!selectedSlip) return;
      const stake = Number(document.getElementById('slip-stake').value);
      if (stake <= 0) return alert('Enter a valid points amount.');

      const { error } = await supabaseClient.rpc('place_entry', {
        p_match_id: selectedSlip.matchId,
        p_selection: selectedSlip.selection,
        p_stake: stake
      });

      if (error) return alert(error.message);
      clearSlip();
      await loadCurrentUser();
    }

    async function fetchMySlips() {
      const { data, error } = await supabaseClient
        .from('slips')
        .select('*, matches(home_team, away_team)')
        .eq('user_id', currentUser.id)
        .order('created_at', { ascending: false });

      if (error) return;
      const box = document.getElementById('my-slips-list');
      if (!data.length) {
        box.innerHTML = `<p class="text-xs text-slate-400">No entries submitted yet.</p>`;
        return;
      }
      box.innerHTML = data.map(s => `
        <div class="p-3 rounded-lg bg-slate-900 border border-slate-800 text-xs">
          <div class="flex justify-between font-bold text-white mb-1">
            <span>${escapeHtml(s.matches?.home_team || '')} vs ${escapeHtml(s.matches?.away_team || '')}</span>
            <span class="uppercase ${s.status === 'won' ? 'text-emerald-400' : s.status === 'lost' ? 'text-rose-400' : 'text-amber-400'}">${s.status}</span>
          </div>
          <div class="flex justify-between text-slate-400">
            <span>Pick: <strong class="text-slate-200">${s.selection}</strong> @ ${Number(s.locked_odds).toFixed(2)}</span>
            <span>Stake: ${Number(s.stake).toFixed(0)} &rarr; <strong class="text-[#65b32e]">${Number(s.potential_return).toFixed(2)}</strong></span>
          </div>
        </div>
      `).join('');
    }

    // =========================================================================
    // ADMIN VAULT FUNCTIONS (Protected Server-Side by RLS & Admin RPCs)
    // =========================================================================
    async function handleCreateMatch(e) {
      e.preventDefault();
      const payload = {
        league: document.getElementById('m-league').value.trim(),
        home_team: document.getElementById('m-home').value.trim(),
        away_team: document.getElementById('m-away').value.trim(),
        odds_home: Number(document.getElementById('m-odd-1').value),
        odds_draw: Number(document.getElementById('m-odd-x').value),
        odds_away: Number(document.getElementById('m-odd-2').value),
        kickoff_time: new Date(document.getElementById('m-kickoff').value).toISOString(),
        created_by: currentUser.id
      };

      const { error } = await supabaseClient.from('matches').insert(payload);
      if (error) return alert(error.message);
      e.target.reset();
      await fetchMatches();
    }

    function renderAdminMatches() {
      const box = document.getElementById('admin-matches-list');
      box.innerHTML = cachedMatches.map(m => `
        <div class="p-4 rounded-lg bg-slate-900 border border-slate-800 flex flex-wrap items-center justify-between gap-3 text-xs">
          <div>
            <p class="font-bold text-white text-sm">${escapeHtml(m.home_team)} vs ${escapeHtml(m.away_team)}</p>
            <p class="text-slate-400">Odds: 1 (${m.odds_home}) | X (${m.odds_draw}) | 2 (${m.odds_away}) • Status: <strong class="uppercase text-amber-300">${m.status}</strong></p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            ${m.status === 'open' ? `<button onclick="lockMatch('${m.id}')" class="px-3 py-1.5 rounded bg-slate-700 hover:bg-slate-600 text-white font-semibold">Lock Entries</button>` : ''}
            ${m.status !== 'settled' ? `
              <button onclick="settleMatch('${m.id}', 'HOME')" class="px-2.5 py-1.5 rounded bg-emerald-700 hover:bg-emerald-600 text-white font-bold">Win: 1</button>
              <button onclick="settleMatch('${m.id}', 'DRAW')" class="px-2.5 py-1.5 rounded bg-emerald-700 hover:bg-emerald-600 text-white font-bold">Win: X</button>
              <button onclick="settleMatch('${m.id}', 'AWAY')" class="px-2.5 py-1.5 rounded bg-emerald-700 hover:bg-emerald-600 text-white font-bold">Win: 2</button>
            ` : `<span class="text-emerald-400 font-bold">Settled: ${m.winning_outcome}</span>`}
          </div>
        </div>
      `).join('');
    }

    async function lockMatch(matchId) {
      const { error } = await supabaseClient.from('matches').update({ status: 'locked' }).eq('id', matchId);
      if (error) return alert(error.message);
      await fetchMatches();
    }

    async function settleMatch(matchId, outcome) {
      if (!confirm(`Settle match with winning outcome ${outcome}? This will automatically credit winning participants.`)) return;
      const { error } = await supabaseClient.rpc('admin_settle_match', {
        p_match_id: matchId,
        p_winning_outcome: outcome
      });
      if (error) return alert(error.message);
      await loadCurrentUser();
    }

    async function fetchAllParticipants() {
      const { data, error } = await supabaseClient
        .from('profiles')
        .select('*')
        .order('created_at', { ascending: true });

      if (error) return;
      const box = document.getElementById('admin-users-list');
      box.innerHTML = data.map(u => `
        <div class="p-3 rounded-lg bg-slate-900 border border-slate-800 flex flex-wrap items-center justify-between gap-3 text-xs">
          <div>
            <span class="font-bold text-white">${escapeHtml(u.display_name)}</span>
            <span class="text-slate-400 ml-1">(${escapeHtml(u.email)})</span>
            <span class="ml-2 px-2 py-0.5 rounded uppercase font-bold ${u.role === 'admin' ? 'bg-amber-500/20 text-amber-300' : u.role === 'participant' ? 'bg-emerald-500/20 text-emerald-300' : 'bg-rose-500/20 text-rose-300'}">${u.role}</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-slate-300">Balance: <strong>${Number(u.points_balance).toFixed(2)}</strong></span>
            ${u.role !== 'admin' ? `
              <button onclick="updateParticipant('${u.id}', 'participant', ${Number(u.points_balance) + 1000})" class="px-2.5 py-1 rounded betika-green text-white font-bold">Approve +1000 PTS</button>
              <button onclick="updateParticipant('${u.id}', 'suspended', ${u.points_balance})" class="px-2.5 py-1 rounded bg-rose-900 text-rose-200">Suspend</button>
            ` : ''}
          </div>
        </div>
      `).join('');
    }

    async function updateParticipant(userId, role, newBalance) {
      const { error } = await supabaseClient
        .from('profiles')
        .update({ role, points_balance: newBalance })
        .eq('id', userId);
      if (error) return alert(error.message);
      await fetchAllParticipants();
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
