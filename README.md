!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#111111">
<title>WRIN DIAZ LIVE | Predictions</title>
<style>
:root{--gold:#f5c542;--gold2:#d99b13;--bg:#101010;--panel:#1b1b1b;--panel2:#242424;--muted:#aaa;--line:#353535;--green:#21b66f;--red:#e34d4d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#fff;font-family:Arial,Helvetica,sans-serif}
header{background:#090909;border-bottom:2px solid var(--gold);padding:14px 5%;display:flex;align-items:center;justify-content:space-between;gap:12px;position:sticky;top:0;z-index:5}
.brand{font-weight:900;letter-spacing:1px;font-size:20px}.brand span{color:var(--gold)}
nav{display:flex;gap:8px;flex-wrap:wrap}button{border:0;border-radius:7px;padding:11px 14px;font-weight:700;cursor:pointer}
.btn{background:var(--gold);color:#111}.btn-dark{background:#333;color:#fff}.btn-outline{background:transparent;color:var(--gold);border:1px solid var(--gold)}
main{max-width:1100px;margin:26px auto;padding:0 16px}.hero{background:linear-gradient(120deg,#29200c,#171717 65%);border:1px solid #594514;border-radius:14px;padding:28px;margin-bottom:20px}
h1{margin:0 0 8px;font-size:clamp(25px,5vw,38px)}h1 span,.gold{color:var(--gold)}p{color:#ccc;line-height:1.5}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:15px}.card{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:15px}
.card h2,.card h3{margin-top:0}.muted{color:var(--muted);font-size:13px}.field{margin:12px 0}.field label{display:block;margin-bottom:6px;color:#ddd;font-size:14px}
input,select{width:100%;padding:12px;border:1px solid #444;border-radius:7px;background:#111;color:#fff;font-size:15px}
.row{display:flex;gap:10px}.row>*{flex:1}.hidden{display:none!important}.pill{display:inline-block;padding:5px 9px;border-radius:20px;background:#3b3016;color:var(--gold);font-size:12px}
.match{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}.match:last-child{border:0}
.choice{display:flex;gap:8px}.choice button{min-width:65px}.win{background:#174b35;color:#a5f3c8}.lose{background:#542525;color:#ffc0c0}
.stat{font-size:27px;font-weight:800;color:var(--gold)}.notice{background:#2b2414;border-left:3px solid var(--gold);padding:12px;border-radius:5px;color:#e9d9ae;font-size:13px;line-height:1.5}
.status{font-size:13px;margin-top:8px}.good{color:#7ce0a9}.bad{color:#ff8d8d}
footer{text-align:center;padding:25px;color:#888;font-size:12px}
@media(max-width:550px){header{align-items:flex-start;flex-direction:column}.row{flex-direction:column}.match{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header>
  <div class="brand">WRIN <span>DIAZ LIVE</span></div>
  <nav>
    <button class="btn-dark" id="homeNav" onclick="show('home')">Home</button>
    <button class="btn-dark" id="memberNav" onclick="show('member')">Member sign in</button>
    <button class="btn-outline" id="adminNav" onclick="show('adminLogin')">Admin</button>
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
    <div class="card"><h3 class="gold">Private admin area</h3><p>Manage member requests, publish matches and record outcomes.</p></div>
    <div class="card"><h3 class="gold">Points only</h3><p>No real-money stakes, deposits, payouts or withdrawals are supported.</p></div>
  </div>
</section>

<section id="member" class="hidden">
  <div class="card" id="authCard">
    <h2>Member access</h2>
    <div class="row">
      <button class="btn" onclick="setAuthMode('login')">Sign in</button>
      <button class="btn-dark" onclick="setAuthMode('register')">Create account</button>
    </div>
    <form id="memberForm">
      <div class="field"><label>Username</label><input id="memberUser" autocomplete="username" required minlength="3"></div>
      <div class="field"><label>Password</label><input id="memberPass" type="password" autocomplete="current-password" required minlength="6"></div>
      <button class="btn" id="memberSubmit" type="submit">Sign in</button>
      <div class="status" id="authStatus"></div>
    </form>
    <p class="muted">Prototype only: accounts in this sample are stored in this browser. Do not use a real or reused password.</p>
  </div>
</section>

<section id="memberArea" class="hidden">
  <div class="grid">
    <div class="card"><div class="muted">SIGNED IN AS</div><h2 id="welcomeName">Member</h2><span class="pill">MEMBER</span></div>
    <div class="card"><div class="muted">VIRTUAL POINTS</div><div class="stat" id="points">100</div><div class="muted">Demo points only</div></div>
    <div class="card"><div class="muted">PREDICTIONS SUBMITTED</div><div class="stat" id="predictionCount">0</div></div>
  </div>
  <div class="card"><h2>Available matches</h2><div id="matchList"></div></div>
  <div class="card"><h2>My predictions</h2><div id="myPredictions" class="muted">No predictions yet.</div></div>
</section>

<section id="adminLogin" class="hidden">
  <div class="card">
    <h2>Admin sign in</h2>
    <p class="muted">Administrative access is intended for the platform owner.</p>
    <form id="adminForm">
      <div class="field"><label>Admin username</label><input id="adminUser" required autocomplete="username"></div>
      <div class="field"><label>Admin password</label><input id="adminPass" type="password" required autocomplete="current-password"></div>
      <button class="btn" type="submit">Open admin panel</button>
      <div id="adminStatus" class="status"></div>
    </form>
    <p class="notice">Security note: this standalone preview cannot securely protect an admin panel. Do not publish it as a live admin system. Connect Supabase Auth and database Row Level Security before real deployment.</p>
  </div>
</section>

<section id="adminArea" class="hidden">
  <div class="hero"><span class="pill">OWNER AREA</span><h1>Admin <span>control panel</span></h1><p>Manage demo members, publish matches and record match results.</p></div>
  <div class="grid">
    <div class="card"><div class="muted">REGISTERED MEMBERS</div><div class="stat" id="memberTotal">0</div></div>
    <div class="card"><div class="muted">PUBLISHED MATCHES</div><div class="stat" id="matchTotal">0</div></div>
    <div class="card"><div class="muted">PREDICTIONS</div><div class="stat" id="adminPredictionTotal">0</div></div>
  </div>
  <div class="card">
    <h2>Add a match</h2>
    <form id="matchForm">
      <div class="field"><label>Match title</label><input id="matchTitle" placeholder="Example: Team A vs Team B" required></div>
      <button class="btn" type="submit">Publish match</button>
    </form>
  </div>
  <div class="card"><h2>Manage matches and outcomes</h2><div id="adminMatches"></div></div>
  <div class="card"><h2>Member list</h2><div id="adminMembers" class="muted"></div></div>
</section>
</main>
<footer>© 2026 WRIN DIAZ LIVE • Free prediction platform • Virtual points only</footer>

<script>
const DB='wrindia_live_demo_v1';
const $=id=>document.getElementById(id);
const read=()=>{try{return JSON.parse(localStorage.getItem(DB))||{users:[],matches:[],predictions:[]}}catch(e){return {users:[],matches:[],predictions:[]}}};
const save=d=>localStorage.setItem(DB,JSON.stringify(d));
let authMode='login', currentUser=null, adminOn=false;
function show(id){
  ['home','member','memberArea','adminLogin','adminArea'].forEach(x=>$(x).classList.add('hidden'));
  if(id==='member' && currentUser) id='memberArea';
  if(id==='adminLogin' && adminOn) id='adminArea';
  $(id).classList.remove('hidden');
  $('logoutNav').classList.toggle('hidden',!currentUser&&!adminOn);
  if(id==='memberArea') renderMember();
  if(id==='adminArea') renderAdmin();
}
function setAuthMode(mode){authMode=mode;$('memberSubmit').textContent=mode==='login'?'Sign in':'Create account';$('authStatus').textContent='';$('memberPass').setAttribute('autocomplete',mode==='login'?'current-password':'new-password')}
$('memberForm').addEventListener('submit',e=>{
 e.preventDefault();let d=read(),u=$('memberUser').value.trim(),p=$('memberPass').value;
 let found=d.users.find(x=>x.username.toLowerCase()===u.toLowerCase());
 if(authMode==='register'){
  if(found){$('authStatus').textContent='That username is already registered.';return}
  d.users.push({username:u,password:p,points:100});save(d);currentUser=u;
 }else{
  if(!found||found.password!==p){$('authStatus').textContent='Incorrect username or password.';return}
  currentUser=found.username;
 }
 $('memberPass').value='';show('memberArea');
});
$('adminForm').addEventListener('submit',e=>{
 e.preventDefault();
 // DEMO ONLY. Replace with server-verified Supabase authentication before deployment.
 if($('adminUser').value==='owner' && $('adminPass').value==='ChangeThisDemoPassword!'){
  adminOn=true;$('adminPass').value='';show('adminArea');
 }else $('adminStatus').textContent='Access denied. Check the demo credentials shown in the setup notes.';
});
$('matchForm').addEventListener('submit',e=>{
 e.preventDefault();let d=read();d.matches.unshift({id:Date.now(),title:$('matchTitle').value.trim(),result:'Pending'});
 save(d);$('matchTitle').value='';renderAdmin();
});
function makePrediction(id,pick){
 let d=read(),m=d.matches.find(x=>x.id===id);
 if(!currentUser||!m||m.result!=='Pending')return;
 if(d.predictions.some(x=>x.matchId===id&&x.username===currentUser)){alert('You have already predicted this match.');return}
 d.predictions.push({id:Date.now(),matchId:id,username:currentUser,pick});
 save(d);renderMember();
}
function renderMember(){
 let d=read(),u=d.users.find(x=>x.username===currentUser);if(!u)return;
 $('welcomeName').textContent=currentUser;$('points').textContent=u.points??100;
 let mine=d.predictions.filter(x=>x.username===currentUser);$('predictionCount').textContent=mine.length;
 $('matchList').innerHTML=d.matches.length?d.matches.map(m=>{
  let done=mine.some(x=>x.matchId===m.id);
  return `<div class="match"><div><b>${esc(m.title)}</b><div class="muted">Result: ${esc(m.result)}</div></div><div class="choice">${done?'<span class="pill">Prediction saved</span>':m.result==='Pending'?`<button class="win" onclick="makePrediction(${m.id},'Win')">Win</button><button class="lose" onclick="makePrediction(${m.id},'Lose')">Lose</button>`:'<span class="muted">Closed</span>'}</div></div>`;
 }).join(''):'<p class="muted">No matches have been published yet.</p>';
 $('myPredictions').innerHTML=mine.length?mine.map(p=>{let m=d.matches.find(x=>x.id===p.matchId);return `<p>${m?esc(m.title):'Match'} — <b>${p.pick}</b> <span class="muted">(${m?esc(m.result):'removed'})</span></p>`}).join(''):'No predictions yet.';
}
function setResult(id,result){let d=read(),m=d.matches.find(x=>x.id===id);if(!m)return;m.result=result;save(d);renderAdmin()}
function removeMatch(id){if(!confirm('Delete this match and its predictions?'))return;let d=read();d.matches=d.matches.filter(x=>x.id!==id);d.predictions=d.predictions.filter(x=>x.matchId!==id);save(d);renderAdmin()}
function renderAdmin(){
 let d=read();$('memberTotal').textContent=d.users.length;$('matchTotal').textContent=d.matches.length;$('adminPredictionTotal').textContent=d.predictions.length;
 $('adminMatches').innerHTML=d.matches.length?d.matches.map(m=>`<div class="match"><div><b>${esc(m.title)}</b><div class="muted">Current result: ${esc(m.result)}</div></div><div class="choice"><button class="win" onclick="setResult(${m.id},'Win')">Set Win</button><button class="lose" onclick="setResult(${m.id},'Lose')">Set Lose</button><button class="btn-dark" onclick="setResult(${m.id},'Pending')">Pending</button><button class="btn-dark" onclick="removeMatch(${m.id})">Delete</button></div></div>`).join(''):'<p class="muted">No matches yet.</p>';
 $('adminMembers').innerHTML=d.users.length?d.users.map(u=>`<p>${esc(u.username)} <span class="muted">— ${d.predictions.filter(p=>p.username===u.username).length} predictions</span></p>`).join(''):'No members registered.';
}
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function logout(){currentUser=null;adminOn=false;show('home')}
show('home');
</script>
</body>
</html>