<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WRINDIAZ LIVE | Football Show Live Betting</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --bg-dark: #121619;
      --bg-card: #1b2226;
      --bg-header: #0d1012;
      --betika-green: #69be28;
      --betika-green-hover: #58a31f;
      --betika-yellow: #f5c400;
      --text-main: #ffffff;
      --text-muted: #9aa5ad;
      --border: #2a343b;
      --danger: #e53935;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg-dark); color: var(--text-main); min-height: 100vh; display: flex; flex-direction: column; }

    /* Top Navbar */
    header {
      background: var(--bg-header);
      border-bottom: 2px solid var(--betika-green);
      padding: 12px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 50;
    }
    .brand { font-size: 1.35rem; font-weight: 900; letter-spacing: 0.5px; display: flex; align-items: center; gap: 6px; }
    .brand span.green { color: var(--betika-green); }
    .brand span.badge { background: var(--betika-yellow); color: #000; font-size: 0.65rem; padding: 2px 6px; border-radius: 3px; font-weight: 800; }

    .nav-actions { display: flex; align-items: center; gap: 10px; }
    .balance-pill { background: #1e272c; border: 1px solid var(--betika-green); padding: 6px 12px; border-radius: 4px; font-weight: 700; font-size: 0.85rem; color: var(--betika-yellow); }
    .btn { border: none; padding: 8px 14px; border-radius: 4px; font-weight: 700; cursor: pointer; font-size: 0.85rem; transition: 0.15s; }
    .btn-green { background: var(--betika-green); color: #000; }
    .btn-green:hover { background: var(--betika-green-hover); }
    .btn-yellow { background: var(--betika-yellow); color: #000; }
    .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text-main); }
    .btn-danger { background: var(--danger); color: #fff; }

    /* Sub-nav Tabs */
    .sub-nav { background: #171d21; padding: 0 20px; display: flex; gap: 20px; border-bottom: 1px solid var(--border); overflow-x: auto; }
    .tab { padding: 12px 4px; font-size: 0.85rem; font-weight: 700; color: var(--text-muted); cursor: pointer; border-bottom: 3px solid transparent; white-space: nowrap; }
    .tab.active { color: var(--betika-yellow); border-bottom-color: var(--betika-yellow); }

    /* Main Grid */
    .container { max-width: 1200px; width: 100%; margin: 16px auto; padding: 0 16px; display: grid; grid-template-columns: 1fr 340px; gap: 20px; flex: 1; }
    @media (max-width: 860px) { .container { grid-template-columns: 1fr; } }

    /* Match Cards (Betika Style) */
    .section-title { font-size: 0.9rem; text-transform: uppercase; color: var(--betika-green); font-weight: 800; margin-bottom: 10px; display: flex; justify-content: space-between; }
    .match-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 6px; padding: 12px 14px; margin-bottom: 10px; }
    .match-meta { display: flex; justify-content: space-between; font-size: 0.75rem; color: var(--text-muted); margin-bottom: 8px; }
    .live-dot { color: #ff3b30; font-weight: 800; }
    .match-row { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }
    .teams { flex: 1; min-width: 180px; }
    .team-line { display: flex; justify-content: space-between; font-weight: 700; font-size: 0.95rem; margin: 3px 0; }
    .score { color: var(--betika-yellow); font-weight: 900; }

    .odds-group { display: grid; grid-template-columns: repeat(3, 76px); gap: 6px; }
    .odd-btn { background: #252f35; border: 1px solid #344149; color: #fff; padding: 8px 4px; border-radius: 4px; cursor: pointer; text-align: center; transition: 0.15s; }
    .odd-btn:hover { border-color: var(--betika-green); }
    .odd-btn.selected { background: var(--betika-green); color: #000; border-color: var(--betika-green); font-weight: 800; }
    .odd-label { display: block; font-size: 0.68rem; opacity: 0.8; }
    .odd-val { display: block; font-size: 0.9rem; font-weight: 800; margin-top: 2px; }

    /* Betslip Sidebar */
    .betslip { background: var(--bg-card); border: 1px solid var(--border); border-radius: 6px; overflow: hidden; height: fit-content; position: sticky; top: 72px; }
    .betslip-header { background: var(--betika-green); color: #000; padding: 10px 14px; font-weight: 900; display: flex; justify-content: space-between; font-size: 0.9rem; }
    .betslip-body { padding: 14px; }
    .slip-item { background: #14191c; border-left: 3px solid var(--betika-yellow); padding: 8px 10px; border-radius: 4px; margin-bottom: 8px; font-size: 0.82rem; position: relative; }
    .slip-remove { position: absolute; right: 8px; top: 6px; color: var(--text-muted); cursor: pointer; font-weight: bold; }
    .stake-box { margin-top: 12px; border-top: 1px solid var(--border); padding-top: 12px; }
    .stake-input { width: 100%; background: #121619; border: 1px solid var(--border); color: #fff; padding: 10px; border-radius: 4px; font-size: 0.95rem; font-weight: 700; margin: 6px 0 10px; }
    .summary-row { display: flex; justify-content: space-between; font-size: 0.85rem; margin-bottom: 6px; color: var(--text-muted); }
    .summary-row strong { color: var(--betika-yellow); }

    /* Modal */
    .modal-backdrop { position: fixed; inset: 0; background: rgba(0,0,0,0.8); display: none; align-items: center; justify-content: center; z-index: 100; padding: 16px; }
    .modal-backdrop.open { display: flex; }
    .modal { background: var(--bg-card); border: 1px solid var(--border); width: 100%; max-width: 400px; border-radius: 8px; padding: 20px; }
    .modal h3 { margin-bottom: 14px; color: var(--betika-green); }
    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 0.8rem; color: var(--text-muted); margin-bottom: 4px; }
    .form-group input, .form-group select { width: 100%; padding: 10px; background: #121619; border: 1px solid var(--border); color: #fff; border-radius: 4px; }

    /* Admin Panel (Hidden unless is_admin === true) */
    .admin-box { background: #182024; border: 1px solid var(--betika-yellow); border-radius: 6px; padding: 16px; margin-bottom: 16px; }
    .admin-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 8px; margin-bottom: 10px; }
    .hidden { display: none !important; }
    .badge-won { color: var(--betika-green); font-weight: 800; }
    .badge-lost { color: var(--danger); font-weight: 800; }
    .badge-pending { color: var(--betika-yellow); font-weight: 800; }
  </style>
</head>
<body>

  <header>
    <div class="brand">
      WRINDIAZ<span class="green">LIVE</span> <span class="badge">SHOW EDITION</span>
    </div>
    <div class="nav-actions" id="authHeaderArea">
      <button class="btn btn-outline" onclick="openAuth('login')">Log In</button>
      <button class="btn btn-green" onclick="openAuth('signup')">Register</button>
    </div>
  </header>

  <div class="sub-nav">
    <div class="tab active" id="tabMatches" onclick="switchView('matches')">LIVE & UPCOMING</div>
    <div class="tab" id="tabMyBets" onclick="switchView('mybets')">MY BETS</div>
    <div class="tab" id="tabLeaderboard" onclick="switchView('leaderboard')">SHOW LEADERBOARD</div>
    <div class="tab hidden" id="tabAdmin" onclick="switchView('admin')" style="color: var(--betika-yellow);">🔒 ADMIN CONTROL</div>
  </div>

  <div class="container">
    <!-- Left Column: Matches / My Bets / Leaderboard / Private Admin -->
    <div>
      <!-- MATCHES VIEW -->
      <div id="viewMatches">
        <div class="section-title">
          <span>Football Show Live Markets (1X2)</span>
          <span style="color: var(--text-muted); font-size: 0.75rem;">Tap odds to add to betslip</span>
        </div>
        <div id="matchesList">Loading matches...</div>
      </div>

      <!-- MY BETS VIEW -->
      <div id="viewMyBets" class="hidden">
        <div class="section-title"><span>My Bet History</span></div>
        <div id="myBetsList">Sign in to view your bets.</div>
      </div>

      <!-- LEADERBOARD VIEW -->
      <div id="viewLeaderboard" class="hidden">
        <div class="section-title"><span>Football Show Fans Standings</span></div>
        <div id="leaderboardList">Loading standings...</div>
      </div>

      <!-- PRIVATE ADMIN PANEL (Only rendered & accessible if profile.is_admin === true) -->
      <div id="viewAdmin" class="hidden">
        <div class="admin-box">
          <h3 style="color: var(--betika-yellow); margin-bottom: 10px;">Post New Show Match</h3>
          <div class="admin-grid">
            <input id="admLeague" placeholder="League (e.g. EPL)" value="Premier League" />
            <input id="admHome" placeholder="Home Team" />
            <input id="admAway" placeholder="Away Team" />
            <input id="admKickoff" placeholder="Time / LIVE" value="LIVE" />
            <input id="admOdd1" type="number" step="0.01" placeholder="1 (Home Odd)" />
            <input id="admOddX" type="number" step="0.01" placeholder="X (Draw Odd)" />
            <input id="admOdd2" type="number" step="0.01" placeholder="2 (Away Odd)" />
          </div>
          <button class="btn btn-yellow" onclick="adminAddMatch()">+ Publish Match Live</button>
        </div>

        <div class="section-title"><span>Manage Live Scores, Odds & Settle Winners</span></div>
        <div id="adminMatchesList"></div>

        <div class="section-title" style="margin-top:20px;"><span>Fan Balances (Top-Up / Reset)</span></div>
        <div id="adminUsersList"></div>
      </div>
    </div>

    <!-- Right Column: Betika Betslip -->
    <aside class="betslip">
      <div class="betslip-header">
        <span>BETSLIP</span>
        <span id="slipCount">0</span>
      </div>
      <div class="betslip-body">
        <div id="slipItems">
          <p style="color: var(--text-muted); font-size: 0.85rem; text-align: center; padding: 20px 0;">
            Click on any match odds (1, X, 2) to build your ticket.
          </p>
        </div>

        <div class="stake-box" id="stakeSection" style="display:none;">
          <label style="font-size: 0.78rem; color: var(--text-muted);">STAKE (POINTS / KES)</label>
          <input type="number" id="stakeInput" class="stake-input" value="100" min="1" oninput="renderSlip()" />
          <div class="summary-row"><span>Total Odds:</span> <strong id="totalOddsDisplay">1.00</strong></div>
          <div class="summary-row"><span>Possible Win:</span> <strong id="possibleWinDisplay">0.00</strong></div>
          <button class="btn btn-green" style="width:100%; margin-top:8px; padding:12px;" onclick="submitBet()">PLACE BET</button>
        </div>
      </div>
    </aside>
  </div>

  <!-- Login / Register Modal -->
  <div class="modal-backdrop" id="authModal">
    <div class="modal">
      <h3 id="authTitle">Log In to WRINDIAZ LIVE</h3>
      <div class="form-group" id="usernameGroup" style="display:none;">
        <label>Fan Nickname (Shown on Leaderboard)</label>
        <input type="text" id="authUsername" placeholder="e.g. CoachDiaz" />
      </div>
      <div class="form-group">
        <label>Email Address</label>
        <input type="email" id="authEmail" placeholder="you@example.com" />
      </div>
      <div class="form-group">
        <label>Password</label>
        <input type="password" id="authPassword" placeholder="Minimum 6 characters" />
      </div>
      <div style="display:flex; gap:8px; margin-top:14px;">
        <button class="btn btn-green" style="flex:1;" onclick="handleAuthSubmit()">Continue</button>
        <button class="btn btn-outline" onclick="closeAuth()">Cancel</button>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. SUPABASE CONFIGURATION (PASTE YOUR KEYS)
    // ==========================================
    const SUPABASE_URL = "YOUR_SUPABASE_URL";
    const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
    const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);

    // App State
    let currentUser = null;
    let currentProfile = null;
    let matches = [];
    let betslip = []; // { matchId, matchName, pick, odd }
    let authMode = 'login';

    // Initialize
    async function init() {
      const { data: { session } } = await db.auth.getSession();
      if (session) await loadUserProfile(session.user);
      await fetchMatches();

      // Realtime updates when admin posts matches, updates live scores, or changes odds
      db.channel('public:matches')
        .on('postgres_changes', { event: '*', schema: 'public', table: 'matches' }, () => {
          fetchMatches();
        })
        .subscribe();
    }

    async function loadUserProfile(user) {
      currentUser = user;
      const { data } = await db.from('profiles').select('*').eq('id', user.id).single();
      currentProfile = data;

      const header = document.getElementById('authHeaderArea');
      header.innerHTML = `
        <span class="balance-pill">KES ${Number(data?.balance || 0).toLocaleString()}</span>
        <button class="btn btn-outline" onclick="logout()">Logout</button>
      `;

      // Strictly show admin tab ONLY if database confirms is_admin = true
      if (data && data.is_admin === true) {
        document.getElementById('tabAdmin').classList.remove('hidden');
      } else {
        document.getElementById('tabAdmin').classList.add('hidden');
      }
    }

    // Auth Modal Controls
    function openAuth(mode) {
      authMode = mode;
      document.getElementById('authTitle').innerText = mode === 'login' ? 'Log In to WRINDIAZ LIVE' : 'Join the Football Show';
      document.getElementById('usernameGroup').style.display = mode === 'signup' ? 'block' : 'none';
      document.getElementById('authModal').classList.add('open');
    }
    function closeAuth() { document.getElementById('authModal').classList.remove('open'); }

    async function handleAuthSubmit() {
      const email = document.getElementById('authEmail').value.trim();
      const password = document.getElementById('authPassword').value.trim();
      const username = document.getElementById('authUsername').value.trim();

      if (!email || !password) return alert("Enter email and password.");

      if (authMode === 'signup') {
        const { data, error } = await db.auth.signUp({
          email,
          password,
          options: { data: { username: username || email.split('@')[0] } }
        });
        if (error) return alert(error.message);
        alert("Account created! You can now log in.");
        closeAuth();
        if (data.session) await loadUserProfile(data.user);
      } else {
        const { data, error } = await db.auth.signInWithPassword({ email, password });
        if (error) return alert(error.message);
        closeAuth();
        await loadUserProfile(data.user);
      }
    }

    async function logout() {
      await db.auth.signOut();
      location.reload();
    }

    // Navigation Tabs
    function switchView(view) {
      ['viewMatches', 'viewMyBets', 'viewLeaderboard', 'viewAdmin'].forEach(id => document.getElementById(id).classList.add('hidden'));
      ['tabMatches', 'tabMyBets', 'tabLeaderboard', 'tabAdmin'].forEach(id => document.getElementById(id).classList.remove('active'));

      if (view === 'matches') {
        document.getElementById('viewMatches').classList.remove('hidden');
        document.getElementById('tabMatches').classList.add('active');
        fetchMatches();
      } else if (view === 'mybets') {
        document.getElementById('viewMyBets').classList.remove('hidden');
        document.getElementById('tabMyBets').classList.add('active');
        loadMyBets();
      } else if (view === 'leaderboard') {
        document.getElementById('viewLeaderboard').classList.remove('hidden');
        document.getElementById('tabLeaderboard').classList.add('active');
        loadLeaderboard();
      } else if (view === 'admin' && currentProfile?.is_admin) {
        document.getElementById('viewAdmin').classList.remove('hidden');
        document.getElementById('tabAdmin').classList.add('active');
        loadAdminData();
      }
    }

    // Fetch & Render Matches
    async function fetchMatches() {
      const { data, error } = await db.from('matches').select('*').neq('status', 'FINISHED').order('created_at', { ascending: false });
      if (error) return;
      matches = data || [];
      const container = document.getElementById('matchesList');

      if (!matches.length) {
        container.innerHTML = `<div class="match-card" style="color:var(--text-muted); text-align:center;">No live matches posted yet. Tune into the show!</div>`;
        return;
      }

      container.innerHTML = matches.map(m => {
        const isLive = m.status === 'LIVE';
        const sel = betslip.find(b => b.matchId === m.id)?.pick;
        return `
          <div class="match-card">
            <div class="match-meta">
              <span>${m.league}</span>
              <span class="${isLive ? 'live-dot' : ''}">${isLive ? '● LIVE' : m.kickoff}</span>
            </div>
            <div class="match-row">
              <div class="teams">
                <div class="team-line"><span>${m.home_team}</span><span class="score">${isLive ? m.home_score : ''}</span></div>
                <div class="team-line"><span>${m.away_team}</span><span class="score">${isLive ? m.away_score : ''}</span></div>
              </div>
              <div class="odds-group">
                <button class="odd-btn ${sel === '1' ? 'selected' : ''}" onclick="togglePick('${m.id}', '${m.home_team} vs ${m.away_team}', '1', ${m.odd_1})">
                  <span class="odd-label">1</span>
                  <span class="odd-val">${Number(m.odd_1).toFixed(2)}</span>
                </button>
                <button class="odd-btn ${sel === 'X' ? 'selected' : ''}" onclick="togglePick('${m.id}', '${m.home_team} vs ${m.away_team}', 'X', ${m.odd_x})">
                  <span class="odd-label">X</span>
                  <span class="odd-val">${Number(m.odd_x).toFixed(2)}</span>
                </button>
                <button class="odd-btn ${sel === '2' ? 'selected' : ''}" onclick="togglePick('${m.id}', '${m.home_team} vs ${m.away_team}', '2', ${m.odd_2})">
                  <span class="odd-label">2</span>
                  <span class="odd-val">${Number(m.odd_2).toFixed(2)}</span>
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    // Betslip Logic
    function togglePick(matchId, matchName, pick, odd) {
      const idx = betslip.findIndex(item => item.matchId === matchId);
      if (idx > -1) {
        if (betslip[idx].pick === pick) betslip.splice(idx, 1);
        else betslip[idx] = { matchId, matchName, pick, odd };
      } else {
        betslip.push({ matchId, matchName, pick, odd });
      }
      fetchMatches();
      renderSlip();
    }

    function renderSlip() {
      document.getElementById('slipCount').innerText = betslip.length;
      const itemsDiv = document.getElementById('slipItems');
      const stakeSec = document.getElementById('stakeSection');

      if (!betslip.length) {
        itemsDiv.innerHTML = `<p style="color: var(--text-muted); font-size: 0.85rem; text-align: center; padding: 20px 0;">Click on any match odds (1, X, 2) to build your ticket.</p>`;
        stakeSec.style.display = 'none';
        return;
      }

      stakeSec.style.display = 'block';
      itemsDiv.innerHTML = betslip.map((item, i) => `
        <div class="slip-item">
          <span class="slip-remove" onclick="betslip.splice(${i},1); fetchMatches(); renderSlip();">✕</span>
          <div style="font-weight:700; padding-right:16px;">${item.matchName}</div>
          <div style="color:var(--betika-green); margin-top:3px;">Pick: <strong>${item.pick}</strong> @ <strong>${Number(item.odd).toFixed(2)}</strong></div>
        </div>
      `).join('');

      const totalOdds = betslip.reduce((acc, item) => acc * Number(item.odd), 1);
      const stake = Number(document.getElementById('stakeInput').value || 0);
      document.getElementById('totalOddsDisplay').innerText = totalOdds.toFixed(2);
      document.getElementById('possibleWinDisplay').innerText = 'KES ' + (stake * totalOdds).toFixed(2);
    }

    async function submitBet() {
      if (!currentUser) return openAuth('login');
      const stake = Number(document.getElementById('stakeInput').value);
      const totalOdds = Number(betslip.reduce((acc, item) => acc * Number(item.odd), 1).toFixed(2));

      const { error } = await db.rpc('place_bet', {
        p_stake: stake,
        p_total_odds: totalOdds,
        p_selections: betslip
      });

      if (error) return alert(error.message);

      alert("Bet placed successfully!");
      betslip = [];
      renderSlip();
      fetchMatches();
      await loadUserProfile(currentUser);
    }

    // My Bets
    async function loadMyBets() {
      if (!currentUser) return;
      const { data } = await db.from('bets').select('*').eq('user_id', currentUser.id).order('created_at', { ascending: false });
      const list = document.getElementById('myBetsList');
      if (!data?.length) {
        list.innerHTML = `<div class="match-card">You haven't placed any bets yet.</div>`;
        return;
      }
      list.innerHTML = data.map(b => `
        <div class="match-card">
          <div class="match-meta">
            <span>Stake: KES ${b.stake} | Odds: ${b.total_odds}</span>
            <span class="badge-${b.status.toLowerCase()}">${b.status}</span>
          </div>
          ${b.selections.map(s => `<div style="font-size:0.85rem; margin:3px 0;">• ${s.matchName} — <strong>Pick ${s.pick}</strong> (${s.odd})</div>`).join('')}
          <div style="margin-top:8px; font-size:0.85rem; color:var(--betika-yellow); font-weight:700;">Possible Win: KES ${b.potential_win}</div>
        </div>
      `).join('');
    }

    // Leaderboard
    async function loadLeaderboard() {
      const { data } = await db.from('profiles').select('username, balance').order('balance', { ascending: false }).limit(25);
      document.getElementById('leaderboardList').innerHTML = (data || []).map((u, idx) => `
        <div class="match-card" style="display:flex; justify-content:space-between; align-items:center;">
          <div><strong>#${idx + 1}</strong> &nbsp; ${u.username}</div>
          <div style="color:var(--betika-green); font-weight:800;">KES ${Number(u.balance).toLocaleString()}</div>
        </div>
      `).join('');
    }

    // ==========================================
    // PRIVATE ADMIN FUNCTIONS (Server-verified via RLS)
    // ==========================================
    async function adminAddMatch() {
      const payload = {
        league: document.getElementById('admLeague').value,
        home_team: document.getElementById('admHome').value,
        away_team: document.getElementById('admAway').value,
        kickoff: document.getElementById('admKickoff').value,
        status: document.getElementById('admKickoff').value.toUpperCase() === 'LIVE' ? 'LIVE' : 'UPCOMING',
        odd_1: Number(document.getElementById('admOdd1').value),
        odd_x: Number(document.getElementById('admOddX').value),
        odd_2: Number(document.getElementById('admOdd2').value)
      };
      const { error } = await db.from('matches').insert(payload);
      if (error) return alert(error.message);
      alert("Match published!");
      loadAdminData();
    }

    async function loadAdminData() {
      const { data: allMatches } = await db.from('matches').select('*').order('created_at', { ascending: false });
      document.getElementById('adminMatchesList').innerHTML = (allMatches || []).map(m => `
        <div class="match-card">
          <div style="display:flex; justify-content:space-between; margin-bottom:8px;">
            <strong>${m.home_team} vs ${m.away_team}</strong>
            <span>Status: <strong>${m.status}</strong></span>
          </div>
          <div style="display:flex; gap:6px; flex-wrap:wrap; align-items:center;">
            <input type="number" id="hs_${m.id}" value="${m.home_score}" style="width:55px; padding:5px; background:#121619; color:#fff; border:1px solid #333;" />
            <span>-</span>
            <input type="number" id="as_${m.id}" value="${m.away_score}" style="width:55px; padding:5px; background:#121619; color:#fff; border:1px solid #333;" />
            <button class="btn btn-outline" onclick="adminUpdateScore('${m.id}', 'LIVE')">Set LIVE & Score</button>
            ${m.status !== 'FINISHED' ? `
              <button class="btn btn-green" onclick="adminSettle('${m.id}', '1')">Settle 1</button>
              <button class="btn btn-green" onclick="adminSettle('${m.id}', 'X')">Settle X</button>
              <button class="btn btn-green" onclick="adminSettle('${m.id}', '2')">Settle 2</button>
            ` : `<span style="color:var(--betika-yellow);">Result: ${m.result}</span>`}
          </div>
        </div>
      `).join('');

      const { data: users } = await db.from('profiles').select('*').order('created_at', { ascending: false });
      document.getElementById('adminUsersList').innerHTML = (users || []).map(u => `
        <div class="match-card" style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
          <div><strong>${u.username}</strong> <span style="color:var(--text-muted); font-size:0.8rem;">(${u.email})</span></div>
          <div style="display:flex; gap:6px;">
            <input type="number" id="bal_${u.id}" value="${u.balance}" style="width:100px; padding:5px; background:#121619; color:#fff; border:1px solid #333;" />
            <button class="btn btn-yellow" onclick="adminUpdateBalance('${u.id}')">Save</button>
          </div>
        </div>
      `).join('');
    }

    async function adminUpdateScore(id, status) {
      const home_score = Number(document.getElementById(`hs_${id}`).value);
      const away_score = Number(document.getElementById(`as_${id}`).value);
      const { error } = await db.from('matches').update({ home_score, away_score, status }).eq('id', id);
      if (error) return alert(error.message);
      alert("Live score updated!");
      loadAdminData();
    }

    async function adminSettle(id, result) {
      if (!confirm(`Confirm final result is "${result}" and pay out winners?`)) return;
      const { error } = await db.rpc('settle_match', { p_match_id: id, p_result: result });
      if (error) return alert(error.message);
      alert("Match settled and winners credited!");
      loadAdminData();
    }

    async function adminUpdateBalance(userId) {
      const balance = Number(document.getElementById(`bal_${userId}`).value);
      const { error } = await db.from('profiles').update({ balance }).eq('id', userId);
      if (error) return alert(error.message);
      alert("Balance updated!");
    }

    init();
  </script>
</body>
</html>
