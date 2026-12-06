DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#111111">
<title>WRIN DIAZ LIVE | Predictions</title>
<style>
:root{--gold:#f5c542;--bg:#101010;--panel:#1b1b1b;--muted:#aaa;--line:#353535;--green:#21b66f;--red:#e34d4d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#fff;font-family:Arial,Helvetica,sans-serif}
header{background:#090909;border-bottom:2px solid var(--gold);padding:14px 5%;display:flex;align-items:center;justify-content:space-between;gap:12px;position:sticky;top:0;z-index:5}
.brand{font-weight:900;letter-spacing:1px;font-size:20px}.brand span{color:var(--gold)}
nav{display:flex;gap:8px;flex-wrap:wrap}button{border:0;border-radius:7px;padding:11px 14px;font-weight:700;cursor:pointer}
button:disabled{opacity:.5;cursor:not-allowed}.btn{background:var(--gold);color:#111}.btn-dark{background:#333;color:#fff}.btn-outline{background:transparent;color:var(--gold);border:1px solid var(--gold)}
main{max-width:1100px;margin:26px auto;padding:0 16px}.hero{background:linear-gradient(120deg,#29200c,#171717 65%);border:1px solid #594514;border-radius:14px;padding:28px;margin-bottom:20px}
h1{margin:0 0 8px;font-size:clamp(25px,5vw,38px)}h1 span,.gold{color:var(--gold)}p{color:#ccc;line-height:1.5}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:15px}.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:15px}
.card h2,.card h3{margin-top:0}.muted{color:var(--muted);font-size:13px}.field{margin:12px 0}.field label{display:block;margin-bottom:6px;color:#ddd;font-size:14px}
input{width:100%;padding:12px;border:1px solid #444;border-radius:7px;background:#111;color:#fff;font-size:15px}
.row{display:flex;gap:10px}.row>*{flex:1}.hidden{display:none!important}.pill{display:inline-block;padding:5px 9px;border-radius:20px;background:#3b3016;color:var(--gold);font-size:12px}
.match{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}.match:last-child{border:0}
.choice{display:flex;gap:8px;flex-wrap:wrap}.choice button{min-width:65px}.win{background:#174b35;color:#a5f3c8}.lose{background:#542525;color:#ffc0c0}
.stat{font-size:27px;font-weight:800;color:var(--gold)}.notice{background:#2b2414;border-left:3px solid var(--gold);padding:12px;border-radius:5px;color:#e9d9ae;font-size:13px;line-height:1.5}
.status{font-size:13px;margin-top:8px;line-height:1.5}.good{color:#7ce0a9}.bad{color:#ff8d8d}
footer{text-align:center;padding:25px;color:#888;font-size:12px}
@media(max-width:550px){header{align-items:flex-start;flex-direction:column}.row{flex-direction:column}.match{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header>
  <div class="brand">WRIN <span>DIAZ LIVE</span></div>
  <nav>
    <button class="btn-dark" onclick="show('home')">Home</button>
    <button class="btn-dark" id="memberNav" onclick="show('member')">Member sign in</button>
    <button class="btn-dark hidden" id="logoutNav" onclick="logout()">Sign out</button>
  </nav>
</header>
<main>
<section id="home">
  <div class="hero">
    <span class="pill">PREDICTIONS • VIRTUAL POINTS</span>
    <h1>Predict the match.<br><span>Track your points.</span></h1>
    <p>Welcome to WRIN DIAZ LIVE — a members prediction community. Make free Win or Lose predictions and follow your record.</p>
    <button class="btn" onclick="show('member')">Member sign in / Register</button>
  </div>
  <div class="grid">
    <div class="card"><h3 class="gold">Members area</h3><p>Sign in to view available matches and submit predictions.</p></div>
    <div class="card"><h3 class="gold">Points only</h3><p>No real-money stakes, deposits, payouts or withdrawals are supported.</p></div>
  </div>
</section>

<section id="member" class="hidden">
  <div class="card">
    <h2>Member access</h2>
    <div class="row">
      <button class="btn" onclick="setAuthMode('login')">Sign in</button>
      <button class="btn-dark" onclick="setAuthMode('register')">Create account</button>
    </div>
    <form id="memberForm">
      <div class="field"><label>Email address</label><input id="memberEmail" type="email" autocomplete="email" required></div>
      <div class="field"><label>Username</label><input id="memberUser" autocomplete="username" required minlength="3" maxlength="24"></div>
      <div class="field"><label>Password</label><input id="memberPass" type="password" autocomplete="current-password" required minlength="8"></div>
      <button class="btn" id="memberSubmit" type="submit">Sign in</button>
      <div class="status" id="authStatus" aria-live="polite"></div>
    </form>
    <p class="muted">New registrations require administrator approval before predictions become available. Use an email address you can access.</p>
  </div>
</section>

<section id="memberArea" class="hidden">
  <div class="grid">
    <div class="card"><div class="muted">SIGNED IN AS</div><h2 id="welcomeName">Member</h2><span class="pill">MEMBER</span></div>
    <div class="card"><div class="muted">VIRTUAL POINTS</div><div class="stat" id="points">100</div><div class="muted">Demo points only</div></div>
    <div class="card"><div class="muted">PREDICTIONS SUBMITTED</div><div class="stat" id="predictionCount">0</div></div>
  </div>
  <div class="card" id="approvalNotice"></div>
  <div class="card"><h2>Available matches</h2><div id="matchList"></div></div>
  <div class="card"><h2>My predictions</h2><div id="myPredictions" class="muted">No predictions yet.</div></div>
</section>

<section id="adminArea" class="hidden">
  <div class="hero"><span class="pill">PRIVATE OWNER AREA</span><h1>Admin <span>control panel</span></h1><p>Manage member approvals, publish matches and record outcomes.</p></div>
  <div class="grid">
    <div class="card"><div class="muted">REGISTERED MEMBERS</div><div class="stat" id="memberTotal">0</div></div>
    <div class="card"><div class="muted">PUBLISHED MATCHES</div><div class="stat" id="matchTotal">0</div></div>
    <div class="card"><div class="muted">PREDICTIONS</div><div class="stat" id="adminPredictionTotal">0</div></div>
  </div>
  <div class="card"><h2>Pending member approvals</h2><div id="pendingMembers"></div></div>
  <div class="card">
    <h2>Add a match</h2>
    <form id="matchForm">
      <div class="field"><label>Match title</label><input id="matchTitle" placeholder="Example: Team A vs Team B" required maxlength="120"></div>
      <button class="btn" type="submit">Publish match</button>
      <div id="matchStatus" class="status"></div>
    </form>
  </div>
  <div class="card"><h2>Manage matches and outcomes</h2><div id="adminMatches"></div></div>
  <div class="card"><h2>Member list</h2><div id="adminMembers" class="muted"></div></div>
</section>
</main>
<footer>© 2026 WRIN DIAZ LIVE • Free prediction platform • Virtual points only</footer>

<script type="module">
import { createClient } from 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm';

// 1. Replace these two placeholders with your Supabase Project URL and publishable (anon) key.
// Never put a service_role/secret key in this public HTML file.
const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY';
const configured = SUPABASE_URL.startsWith('https://') && !SUPABASE_URL.includes('YOUR_') && !SUPABASE_ANON_KEY.includes('YOUR_');
const supabase = configured ? createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;
const $ = id => document.getElementById(id);
let authMode = 'login', currentSession = null, profile = null, matches = [], predictions = [];

function show(id) {
  ['home','member','memberArea','adminArea'].forEach(x => $(x).classList.add('hidden'));
  $(id).classList.remove('hidden');
  $('logoutNav').classList.toggle('hidden', !currentSession);
  $('memberNav').classList.toggle('hidden', !!currentSession);
  if (id === 'memberArea') refreshMember();
  if (id === 'adminArea') refreshAdmin();
}
window.show = show;

function status(id, message, good=false) {
  $(id).textContent = message;
  $(id).className = 'status ' + (good ? 'good' : 'bad');
}
function setAuthMode(mode) {
  authMode = mode;
  $('memberSubmit').textContent = mode === 'login' ? 'Sign in' : 'Create account';
  $('authStatus').textContent = '';
  $('memberPass').setAttribute('autocomplete', mode === 'login' ? 'current-password' : 'new-password');
}
window.setAuthMode = setAuthMode;

async function loadProfile() {
  if (!currentSession) { profile = null; return; }
  const { data, error } = await supabase.from('profiles').select('id,username,role,approved').eq('id', currentSession.user.id).single();
  if (error) throw error;
  profile = data;
}

async function routeSignedInUser() {
  try {
    await loadProfile();
    if (profile.role === 'admin') show('adminArea');
    else show('memberArea');
  } catch (e) {
    status('authStatus', 'Could not load your member profile: ' + e.message);
    show('member');
  }
}

$('memberForm').addEventListener('submit', async e => {
  e.preventDefault();
  if (!supabase) return status('authStatus', 'Add your Supabase Project URL and publishable key in the setup section of this file.');
  const email = $('memberEmail').value.trim();
  const password = $('memberPass').value;
  const username = $('memberUser').value.trim();
  $('memberSubmit').disabled = true;
  try {
    if (authMode === 'register') {
      if (!/^[a-zA-Z0-9_]{3,24}$/.test(username)) throw new Error('Username must be 3–24 characters and use letters, numbers or underscores.');
      const { data, error } = await supabase.auth.signUp({
        email, password,
        options: { data: { username } }
      });
      if (error) throw error;
      if (data.session) {
        currentSession = data.session;
        await routeSignedInUser();
        status('authStatus', 'Account created. Your account may need email confirmation and administrator approval.', true);
      } else {
        status('authStatus', 'Registration received. Check your email to confirm your account, then sign in. Admin approval is also required.', true);
      }
    } else {
      const { data, error } = await supabase.auth.signInWithPassword({ email, password });
      if (error) throw error;
      currentSession = data.session;
      $('memberPass').value = '';
      await routeSignedInUser();
    }
  } catch (err) { status('authStatus', err.message); }
  finally { $('memberSubmit').disabled = false; }
});

async function logout() {
  if (supabase) await supabase.auth.signOut();
  currentSession = null; profile = null; matches = []; predictions = [];
  show('home');
}
window.logout = logout;

async function refreshMember() {
  if (!profile || profile.role === 'admin') return;
  $('welcomeName').textContent = profile.username || currentSession.user.email;
  const { data: m, error: me } = await supabase.from('matches').select('id,title,result,created_at').order('created_at', {ascending:false});
  if (me) return status('approvalNotice', me.message);
  const { data: p, error: pe } = await supabase.from('predictions').select('id,match_id,pick,created_at');
  if (pe) return status('approvalNotice', pe.message);
  matches = m || []; predictions = p || [];
  const correct = predictions.filter(p => matches.some(m => m.id === p.match_id && m.result !== 'Pending' && m.result === p.pick)).length;
  $('points').textContent = 100 + correct * 10;
  $('predictionCount').textContent = predictions.length;
  $('approvalNotice').innerHTML = profile.approved
    ? '<span class="good">Your account is approved. You can submit predictions.</span>'
    : '<span class="gold">Your registration is awaiting administrator approval. You can sign in, but predictions are locked until approval.</span>';
  $('matchList').innerHTML = matches.length ? matches.map(m => {
    const already = predictions.some(p => p.match_id === m.id);
    const canPick = profile.approved && m.result === 'Pending' && !already;
    return `<div class="match"><div><b>${esc(m.title)}</b><div class="muted">Result: ${esc(m.result)}</div></div><div class="choice">${already ? '<span class="pill">Prediction saved</span>' : canPick ? `<button class="win" data-id="${m.id}" data-pick="Win">Win</button><button class="lose" data-id="${m.id}" data-pick="Lose">Lose</button>` : '<span class="muted">Unavailable</span>'}</div></div>`;
  }).join('') : '<p class="muted">No matches have been published yet.</p>';
  $('matchList').querySelectorAll('button[data-id]').forEach(b => b.addEventListener('click', () => makePrediction(b.dataset.id, b.dataset.pick)));
  $('myPredictions').innerHTML = predictions.length ? predictions.map(p => {
    const m = matches.find(x => x.id === p.match_id);
    const result = m ? (m.result === 'Pending' ? 'Pending' : (m.result === p.pick ? 'Correct' : 'Incorrect')) : 'Match removed';
    return `<p>${m ? esc(m.title) : 'Match'} — <b>${esc(p.pick)}</b> <span class="muted">(${result})</span></p>`;
  }).join('') : 'No predictions yet.';
}

async function makePrediction(matchId, pick) {
  if (!profile?.approved) return;
  const { error } = await supabase.from('predictions').insert({ match_id: matchId, pick });
  if (error) alert(error.message);
  else await refreshMember();
}
async function refreshAdmin() {
  if (profile?.role !== 'admin') return show('home');
  const [usersRes, matchesRes, predsRes] = await Promise.all([
    supabase.from('profiles').select('id,username,role,approved'),
    supabase.from('matches').select('id,title,result,created_at').order('created_at',{ascending:false}),
    supabase.from('predictions').select('id')
  ]);
  for (const r of [usersRes,matchesRes,predsRes]) if (r.error) return alert(r.error.message);
  const users = usersRes.data || []; matches = matchesRes.data || [];
  $('memberTotal').textContent = users.filter(u => u.role === 'participant').length;
  $('matchTotal').textContent = matches.length;
  $('adminPredictionTotal').textContent = (predsRes.data || []).length;
  $('pendingMembers').innerHTML = users.filter(u => u.role === 'participant' && !u.approved).map(u =>
    `<div class="match"><div>${esc(u.username || 'Member')}<div class="muted">${esc(u.id)}</div></div><button class="btn" data-approve="${u.id}">Approve</button></div>`
  ).join('') || '<p class="muted">No pending approvals.</p>';
  $('pendingMembers').querySelectorAll('[data-approve]').forEach(b => b.addEventListener('click', () => approveMember(b.dataset.approve)));
  $('adminMembers').innerHTML = users.map(u => `<p>${esc(u.username || 'Member')} <span class="muted">— ${u.role}${u.approved ? ', approved' : ', awaiting approval'}</span></p>`).join('');
  $('adminMatches').innerHTML = matches.map(m => `<div class="match"><div><b>${esc(m.title)}</b><div class="muted">Current result: ${esc(m.result)}</div></div><div class="choice"><button class="win" data-result="${m.id}" data-value="Win">Set Win</button><button class="lose" data-result="${m.id}" data-value="Lose">Set Lose</button><button class="btn-dark" data-result="${m.id}" data-value="Pending">Pending</button><button class="btn-dark" data-delete="${m.id}">Delete</button></div></div>`).join('') || '<p class="muted">No matches yet.</p>';
  $('adminMatches').querySelectorAll('[data-result]').forEach(b => b.addEventListener('click', () => setResult(b.dataset.result,b.dataset.value)));
  $('adminMatches').querySelectorAll('[data-delete]').forEach(b => b.addEventListener('click', () => removeMatch(b.dataset.delete)));
}
async function approveMember(id) {
  const { error } = await supabase.from('profiles').update({approved:true}).eq('id',id);
  if (error) alert(error.message); else refreshAdmin();
}
async function setResult(id,result) {
  const { error } = await supabase.from('matches').update({result}).eq('id',id);
  if (error) alert(error.message); else refreshAdmin();
}
async function removeMatch(id) {
  if (!confirm('Delete this match and its predictions?')) return;
  const { error } = await supabase.from('matches').delete().eq('id',id);
  if (error) alert(error.message); else refreshAdmin();
}
$('matchForm').addEventListener('submit', async e => {
  e.preventDefault();
  const title = $('matchTitle').value.trim();
  const { error } = await supabase.from('matches').insert({title});
  if (error) status('matchStatus',error.message);
  else { $('matchTitle').value=''; status('matchStatus','Match published.',true); refreshAdmin(); }
});
function esc(s) { return String(s ?? '').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }

async function start() {
  if (!configured) {
    status('authStatus','Setup required: add your Supabase Project URL and publishable (anon) key to this file.');
    return;
  }
  const { data } = await supabase.auth.getSession();
  currentSession = data.session;
  if (currentSession) await routeSignedInUser();
  supabase.auth.onAuthStateChange((_event, session) => {
    currentSession = session;
    if (!session) { profile = null; show('home'); }
    else setTimeout(routeSignedInUser, 0);
  });
}
start();
show('home');
</script>
</body>
</html>
