<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PushUp Squad</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
  :root{
    --bg:#080d1a; --panel:#11182b; --panel2:#172139; --line:#26324f;
    --text:#f4f7ff; --muted:#92a0c0; --accent:#ff6b35; --accent2:#ffb703;
    --green:#3ddc97; --blue:#5aa9ff; --red:#ff5c7a;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{
    font-family:'Segoe UI',system-ui,-apple-system,sans-serif;
    background:radial-gradient(900px 500px at 8% -10%,#1c2a50 0%,transparent 60%),
               radial-gradient(700px 450px at 95% 0%,#3c1d2b 0%,transparent 55%),var(--bg);
    color:var(--text);min-height:100vh;padding:22px 16px 60px;
  }
  .wrap{max-width:1100px;margin:0 auto}
  .hidden{display:none!important}
  header{display:flex;justify-content:space-between;align-items:flex-start;gap:16px;flex-wrap:wrap;margin-bottom:22px}
  .brand{display:flex;align-items:center;gap:12px}
  .logo{width:48px;height:48px;border-radius:14px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:grid;place-items:center;font-size:25px;box-shadow:0 8px 24px rgba(255,107,53,.3)}
  h1{font-size:1.6rem;letter-spacing:-.6px}
  .sub{color:var(--muted);font-size:.86rem;margin-top:3px}
  .actions{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
  button{
    font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--panel2);
    color:var(--text);padding:10px 14px;border-radius:10px;transition:.15s;font-weight:650;
  }
  button:hover{transform:translateY(-1px);border-color:#3b4b78}
  button:disabled{opacity:.55;cursor:not-allowed;transform:none}
  button.primary{background:linear-gradient(135deg,var(--accent),#ff8a3d);border:none;color:#fff;box-shadow:0 6px 18px rgba(255,107,53,.28)}
  button.ghost{background:transparent}
  button.small{padding:8px 11px;font-size:.82rem}
  .code-chip{display:flex;align-items:center;gap:8px;background:#121b30;border:1px dashed #3b4b78;padding:8px 12px;border-radius:10px;font-size:.82rem;color:var(--muted)}
  .code-chip b{color:var(--accent2);letter-spacing:.16em;font-size:.95rem}
  .stats{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin-bottom:20px}
  .stat{background:linear-gradient(160deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:16px;padding:16px}
  .stat .label{color:var(--muted);font-size:.74rem;text-transform:uppercase;letter-spacing:.09em}
  .stat .value{font-size:1.75rem;font-weight:800;margin-top:5px;letter-spacing:-1px}
  .stat .value small{font-size:.85rem;color:var(--muted);font-weight:500}
  .grid{display:grid;grid-template-columns:1.22fr .78fr;gap:18px;align-items:start}
  .card{background:linear-gradient(160deg,var(--panel),#0e1527);border:1px solid var(--line);border-radius:18px;padding:20px}
  .card h2{font-size:1.02rem;margin-bottom:15px;display:flex;align-items:center;gap:8px}
  .log-form{display:grid;grid-template-columns:1fr .8fr auto;gap:10px;align-items:end}
  .field label{display:block;color:var(--muted);font-size:.72rem;text-transform:uppercase;letter-spacing:.07em;margin-bottom:6px}
  input,select{
    width:100%;font:inherit;padding:11px 12px;border-radius:10px;border:1px solid var(--line);
    background:#0b1222;color:var(--text);outline:none;
  }
  input:focus,select:focus{border-color:var(--accent)}
  .log-form button{height:43px}
  .today-list{margin-top:15px;display:flex;flex-direction:column;gap:8px}
  .today-row{display:flex;justify-content:space-between;align-items:center;background:#0d1528;border:1px solid #1e2a48;border-radius:10px;padding:10px 12px;font-size:.9rem}
  .today-row b{color:var(--accent2)}
  .leaderboard{display:flex;flex-direction:column;gap:8px}
  .lead-row{display:flex;align-items:center;gap:11px;padding:11px;border-radius:12px;background:#0d1528;border:1px solid transparent}
  .lead-row.top{background:linear-gradient(90deg,rgba(255,183,3,.14),#0d1528);border-color:rgba(255,183,3,.32)}
  .rank{width:27px;height:27px;display:grid;place-items:center;border-radius:8px;background:var(--panel2);font-weight:800;font-size:.78rem;color:var(--muted);flex-shrink:0}
  .rank.gold{background:linear-gradient(135deg,#ffd166,#f4a261);color:#191919}
  .rank.silver{background:linear-gradient(135deg,#e2e2e2,#9aa8c7);color:#191919}
  .rank.bronze{background:linear-gradient(135deg,#e8a87c,#b06a3b);color:#191919}
  .avatar{width:36px;height:36px;border-radius:50%;display:grid;place-items:center;font-weight:800;background:linear-gradient(135deg,#2d3d6b,#1c2848);flex-shrink:0;font-size:.82rem}
  .who{flex:1;min-width:0}
  .who .name{font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-size:.92rem}
  .who .meta{font-size:.71rem;color:var(--muted);margin-top:2px}
  .total{font-weight:800;font-size:1rem;color:var(--accent2);white-space:nowrap}
  .total small{display:block;font-size:.61rem;color:var(--muted);font-weight:500;text-align:right}
  .bars{display:flex;align-items:flex-end;gap:10px;height:135px;padding-top:8px}
  .bar-col{flex:1;display:flex;flex-direction:column;align-items:center;gap:6px;height:100%;justify-content:flex-end}
  .bar{width:100%;max-width:42px;border-radius:8px 8px 4px 4px;background:linear-gradient(180deg,var(--accent),#b33a12);min-height:4px;transition:.3s}
  .bar-label{font-size:.63rem;color:var(--muted)}
  .badges{display:flex;flex-wrap:wrap;gap:8px;margin-top:11px}
  .badge{font-size:.7rem;padding:6px 10px;border-radius:99px;background:#182342;border:1px solid var(--line);color:#687596}
  .badge.earned{background:rgba(61,220,151,.12);border-color:rgba(61,220,151,.35);color:var(--green)}
  .empty{color:var(--muted);font-size:.86rem;text-align:center;padding:24px 10px}
  .auth-shell{max-width:430px;margin:8vh auto 0}
  .auth-card{background:linear-gradient(160deg,var(--panel),#0d1425);border:1px solid var(--line);border-radius:20px;padding:26px;box-shadow:0 30px 80px rgba(0,0,0,.3)}
  .auth-card h2{font-size:1.35rem;margin-bottom:5px}
  .auth-card p{color:var(--muted);font-size:.86rem;margin-bottom:20px;line-height:1.5}
  .tabs{display:flex;gap:6px;background:#0a1020;padding:5px;border-radius:11px;margin-bottom:18px}
  .tabs button{flex:1;background:transparent;border:none;padding:9px;border-radius:8px;color:var(--muted);font-size:.86rem}
  .tabs button.active{background:var(--panel2);color:var(--text);box-shadow:0 2px 8px rgba(0,0,0,.25)}
  .form-stack{display:flex;flex-direction:column;gap:12px}
  .form-stack button{margin-top:4px}
  .switch{text-align:center;font-size:.82rem;color:var(--muted);margin-top:14px}
  .switch a{color:var(--accent2);cursor:pointer;text-decoration:none}
  .msg{font-size:.82rem;border-radius:9px;padding:10px 12px;display:none;line-height:1.45}
  .msg.show{display:block}
  .msg.error{background:rgba(255,92,122,.12);border:1px solid rgba(255,92,122,.3);color:#ff9caf}
  .msg.ok{background:rgba(61,220,151,.1);border:1px solid rgba(61,220,151,.28);color:#8df0c2}
  .onboard-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px;max-width:780px;margin:0 auto}
  .onboard-card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:22px}
  .onboard-card .icon{font-size:1.8rem;margin-bottom:10px}
  .onboard-card h3{font-size:1.05rem;margin-bottom:6px}
  .onboard-card p{color:var(--muted);font-size:.83rem;line-height:1.5;margin-bottom:16px}
  .toast{position:fixed;left:50%;bottom:24px;transform:translate(-50%,20px);background:#1f2b4d;border:1px solid #354574;color:#fff;padding:12px 18px;border-radius:12px;opacity:0;pointer-events:none;transition:.25s;z-index:100;font-size:.88rem;max-width:90vw;text-align:center}
  .toast.show{opacity:1;transform:translate(-50%,0)}
  .loading{text-align:center;padding:18vh 20px;color:var(--muted)}
  .spinner{width:30px;height:30px;border:3px solid #26324f;border-top-color:var(--accent);border-radius:50%;animation:spin .8s linear infinite;margin:0 auto 14px}
  @keyframes spin{to{transform:rotate(360deg)}}
  .setup-box{max-width:640px;margin:8vh auto;background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:24px}
  .setup-box h2{margin-bottom:8px}.setup-box p{color:var(--muted);line-height:1.6;font-size:.9rem}.setup-box code{background:#0a1020;padding:2px 6px;border-radius:5px;color:var(--accent2)}
  .muted{color:var(--muted)}
  @media(max-width:850px){.stats{grid-template-columns:repeat(2,1fr)}.grid{grid-template-columns:1fr}.onboard-grid{grid-template-columns:1fr}.log-form{grid-template-columns:1fr 1fr}.log-form button{grid-column:1/-1}}
  @media(max-width:480px){.stats{grid-template-columns:1fr 1fr}.stat .value{font-size:1.4rem}.code-chip{width:100%;justify-content:center}}
</style>
</head>
<body>
<div class="wrap">
  <div id="setupWarning" class="setup-box hidden">
    <h2>Connect Supabase first</h2>
    <p>Open this file in a text editor and replace <code>YOUR_SUPABASE_URL</code> and <code>YOUR_SUPABASE_ANON_KEY</code> near the bottom of the file with the values from your Supabase project settings. Then run <code>supabase-setup.sql</code> in the Supabase SQL Editor.</p>
  </div>

  <div id="loadingView" class="loading"><div class="spinner"></div>Warming up...</div>

  <section id="authView" class="auth-shell hidden">
    <div class="brand" style="justify-content:center;margin-bottom:20px">
      <div class="logo">💪</div>
      <div><h1>PushUp Squad</h1><div class="sub">One rep at a time. Together.</div></div>
    </div>
    <div class="auth-card">
      <h2 id="authTitle">Welcome back</h2>
      <p id="authSub">Sign in to see your squad and today's leaderboard.</p>
      <div class="tabs">
        <button id="tabSignin" class="active" onclick="switchAuth('signin')">Sign in</button>
        <button id="tabSignup" onclick="switchAuth('signup')">Create account</button>
      </div>
      <div id="authMsg" class="msg"></div>
      <div class="form-stack">
        <div class="field hidden" id="nameField"><label>Your name</label><input id="authName" placeholder="e.g. Alex" maxlength="24"></div>
        <div class="field"><label>Email</label><input id="authEmail" type="email" placeholder="you@example.com" autocomplete="email"></div>
        <div class="field"><label>Password</label><input id="authPassword" type="password" placeholder="At least 6 characters" autocomplete="current-password" onkeydown="if(event.key==='Enter')submitAuth()"></div>
        <button class="primary" id="authBtn" onclick="submitAuth()">Sign in</button>
      </div>
      <div class="switch" id="authSwitch">New here? <a onclick="switchAuth('signup')">Create an account</a></div>
    </div>
  </section>

  <section id="onboardingView" class="hidden">
    <header>
      <div class="brand"><div class="logo">💪</div><div><h1>PushUp Squad</h1><div class="sub">Let's get you into a squad.</div></div></div>
      <button class="ghost small" onclick="signOut()">Sign out</button>
    </header>
    <div id="onboardMsg" class="msg" style="max-width:780px;margin:0 auto 16px"></div>
    <div class="onboard-grid">
      <div class="onboard-card">
        <div class="icon">🚀</div>
        <h3>Start a squad</h3>
        <p>Create a squad, then share the invite code with your friends. Everyone sees the same live leaderboard.</p>
        <div class="form-stack">
          <input id="squadName" placeholder="Squad name, e.g. Morning Crew" maxlength="60">
          <button class="primary" onclick="createSquad()">Create squad</button>
        </div>
      </div>
      <div class="onboard-card">
        <div class="icon">🔗</div>
        <h3>Join a squad</h3>
        <p>Got an invite code from a friend? Enter the 6-character code to join their squad.</p>
        <div class="form-stack">
          <input id="joinCode" placeholder="ABC123" maxlength="6" style="text-transform:uppercase;letter-spacing:.15em" onkeydown="if(event.key==='Enter')joinSquad()">
          <button onclick="joinSquad()">Join squad</button>
        </div>
      </div>
    </div>
  </section>

  <section id="appView" class="hidden">
    <header>
      <div class="brand"><div class="logo">💪</div><div><h1 id="squadTitle">PushUp Squad</h1><div class="sub" id="squadSub">Live squad leaderboard</div></div></div>
      <div class="actions">
        <div class="code-chip">Invite code <b id="inviteCode">------</b><button class="small" onclick="copyCode()">Copy</button></div>
        <button class="ghost small" onclick="signOut()">Sign out</button>
      </div>
    </header>

    <section class="stats">
      <div class="stat"><div class="label">Squad total</div><div class="value" id="statTotal">0 <small>reps</small></div></div>
      <div class="stat"><div class="label">Today</div><div class="value" id="statToday">0 <small>reps</small></div></div>
      <div class="stat"><div class="label">Your total</div><div class="value" id="statMine">0 <small>reps</small></div></div>
      <div class="stat"><div class="label">Best streak</div><div class="value" id="statStreak">0 <small>days</small></div></div>
    </section>

    <div class="grid">
      <div>
        <section class="card">
          <h2>🔥 Log today's pushups</h2>
          <div class="log-form">
            <div class="field"><label>Reps</label><input type="number" id="repInput" min="1" max="10000" placeholder="e.g. 50" onkeydown="if(event.key==='Enter')logPushups()"></div>
            <div class="field"><label>Date</label><input type="date" id="dateInput"></div>
            <button class="primary" onclick="logPushups()">Add reps</button>
          </div>
          <div class="today-list" id="todayList"></div>
        </section>
        <section class="card" style="margin-top:18px">
          <h2>📈 Squad's last 7 days</h2>
          <div class="bars" id="chart"></div>
        </section>
      </div>
      <aside>
        <section class="card">
          <h2>🏆 Leaderboard</h2>
          <div class="leaderboard" id="leaderboard"></div>
        </section>
        <section class="card" style="margin-top:18px">
          <h2>🎖️ Your achievements</h2>
          <div class="muted" style="font-size:.83rem" id="badgeOwner">Log your first rep to start earning badges.</div>
          <div class="badges" id="badges"></div>
        </section>
      </aside>
    </div>
  </section>
</div>
<div class="toast" id="toast"></div>

<script>
const SUPABASE_URL = 'https://supabase.com/dashboard/project/kmuaghgkfuntqptxyoiw/sql/9070c6ba-0674-4e67-a915-a80b0cb8c304';
const SUPABASE_ANON_KEY = 'sb_publishable_zEdtw4oRzdwkxoSLHGwlFA_dID5Ot2A';

const configured = !SUPABASE_URL.includes('YOUR_') && !SUPABASE_ANON_KEY.includes('YOUR_');
let db = null, session = null, me = null, profile = null, squad = null, members = [], logs = [], channel = null, authMode = 'signin';

function $(id){ return document.getElementById(id); }
function esc(s){ return String(s ?? '').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function toast(msg){ const t=$('toast'); t.textContent=msg; t.classList.add('show'); clearTimeout(window._tt); window._tt=setTimeout(()=>t.classList.remove('show'),2600); }
function todayStr(d=new Date()){ return new Date(d.getTime()-d.getTimezoneOffset()*60000).toISOString().slice(0,10); }
function show(view){
  ['loadingView','authView','onboardingView','appView','setupWarning'].forEach(v=>$(v).classList.add('hidden'));
  $(view).classList.remove('hidden');
}
function showMsg(el, text, type='error'){ el.textContent=text; el.className='msg show '+type; }
function hideMsg(el){ el.className='msg'; }

async function init(){
  if(!configured){ show('setupWarning'); return; }
  db = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
  const { data } = await db.auth.getSession();
  session = data.session;
  db.auth.onAuthStateChange((_event, s)=>{ session = s; if(!s){ show('authView'); } });
  if(!session){ show('authView'); return; }
  await bootUser();
}

async function bootUser(){
  show('loadingView');
  me = session.user;
  const { data: p } = await db.from('profiles').select('id,display_name').eq('id', me.id).maybeSingle();
  profile = p || { display_name: me.email.split('@')[0] };
  const { data: membership, error } = await db.from('squad_members').select('squad_id, squads(id,name,join_code)').eq('user_id', me.id).limit(1).maybeSingle();
  if(error){ show('authView'); return; }
  if(!membership){ show('onboardingView'); return; }
  squad = membership.squads;
  await openSquad();
}

function switchAuth(mode){
  authMode = mode;
  $('tabSignin').classList.toggle('active', mode==='signin');
  $('tabSignup').classList.toggle('active', mode==='signup');
  $('nameField').classList.toggle('hidden', mode==='signin');
  $('authTitle').textContent = mode==='signin' ? 'Welcome back' : 'Join the squad';
  $('authSub').textContent = mode==='signin' ? "Sign in to see your squad and today's leaderboard." : 'Create an account, then start or join a squad.';
  $('authBtn').textContent = mode==='signin' ? 'Sign in' : 'Create account';
  $('authSwitch').innerHTML = mode==='signin' ? 'New here? <a onclick="switchAuth(\'signup\')">Create an account</a>' : 'Already have an account? <a onclick="switchAuth(\'signin\')">Sign in</a>';
  hideMsg($('authMsg'));
}

async function submitAuth(){
  const email = $('authEmail').value.trim();
  const password = $('authPassword').value;
  const name = $('authName').value.trim();
  const btn = $('authBtn');
  hideMsg($('authMsg'));
  if(!email || !password){ showMsg($('authMsg'), 'Enter your email and password.'); return; }
  if(password.length < 6){ showMsg($('authMsg'), 'Password must be at least 6 characters.'); return; }
  if(authMode==='signup' && !name){ showMsg($('authMsg'), 'Enter a display name.'); return; }
  btn.disabled = true; btn.textContent = 'Please wait...';
  try{
    if(authMode==='signin'){
      const { error } = await db.auth.signInWithPassword({ email, password });
      if(error) throw error;
      const { data } = await db.auth.getSession();
      session = data.session;
      await bootUser();
    } else {
      const { data, error } = await db.auth.signUp({ email, password, options:{ data:{ display_name:name } } });
      if(error) throw error;
      if(!data.session){
        showMsg($('authMsg'), 'Account created. Check your email to confirm your address, then come back and sign in.', 'ok');
      } else {
        session = data.session;
        await bootUser();
      }
    }
  }catch(err){
    showMsg($('authMsg'), err.message || 'Something went wrong.');
  }finally{
    btn.disabled = false;
    btn.textContent = authMode==='signin' ? 'Sign in' : 'Create account';
  }
}

async function createSquad(){
  const name = $('squadName').value.trim();
  hideMsg($('onboardMsg'));
  if(!name){ showMsg($('onboardMsg'), 'Give your squad a name.'); return; }
  const { data, error } = await db.rpc('create_squad', { p_name:name });
  if(error){ showMsg($('onboardMsg'), error.message); return; }
  squad = data; await openSquad();
}

async function joinSquad(){
  const code = $('joinCode').value.trim().toUpperCase();
  hideMsg($('onboardMsg'));
  if(code.length !== 6){ showMsg($('onboardMsg'), 'Enter the 6-character invite code.'); return; }
  const { data, error } = await db.rpc('join_squad', { p_code:code });
  if(error){ showMsg($('onboardMsg'), error.message); return; }
  squad = data; await openSquad();
}

async function openSquad(){
  show('appView');
  $('squadTitle').textContent = squad.name;
  $('squadSub').textContent = 'Live squad leaderboard · ' + (profile.display_name || 'You');
  $('inviteCode').textContent = squad.join_code;
  $('dateInput').value = todayStr();
  await refreshAll();
  subscribeRealtime();
}

async function refreshAll(){
  await Promise.all([loadMembers(), loadLogs()]);
  render();
}

async function loadMembers(){
  const { data: rows, error } = await db.from('squad_members').select('user_id,joined_at').eq('squad_id', squad.id);
  if(error){ toast(error.message); return; }
  const ids = rows.map(r=>r.user_id);
  let names = {};
  if(ids.length){
    const { data: profiles } = await db.from('profiles').select('id,display_name').in('id', ids);
    (profiles||[]).forEach(p=>names[p.id]=p.display_name);
  }
  members = rows.map(r=>({ ...r, name:names[r.user_id] || 'Squad member' }));
}

async function loadLogs(){
  const { data, error } = await db.from('pushup_logs').select('id,user_id,log_date,reps,created_at').eq('squad_id', squad.id).order('log_date',{ascending:false});
  if(error){ toast(error.message); return; }
  logs = data || [];
}

function subscribeRealtime(){
  if(channel) db.removeChannel(channel);
  channel = db.channel('squad-'+squad.id)
    .on('postgres_changes', { event:'*', schema:'public', table:'pushup_logs', filter:'squad_id=eq.'+squad.id }, ()=>refreshAll())
    .on('postgres_changes', { event:'*', schema:'public', table:'squad_members', filter:'squad_id=eq.'+squad.id }, ()=>refreshAll())
    .subscribe();
}

function totals(){
  const map = {};
  members.forEach(m=>map[m.user_id]={ total:0, today:0, byDay:{} });
  logs.forEach(l=>{
    if(!map[l.user_id]) map[l.user_id]={ total:0, today:0, byDay:{} };
    map[l.user_id].total += l.reps;
    map[l.user_id].byDay[l.log_date] = (map[l.user_id].byDay[l.log_date]||0) + l.reps;
    if(l.log_date === todayStr()) map[l.user_id].today += l.reps;
  });
  return map;
}

function streakFor(userId, byDay){
  const days = new Set(Object.keys(byDay).filter(d=>byDay[d]>0));
  let streak=0; const d=new Date();
  if(!days.has(todayStr(d))) d.setDate(d.getDate()-1);
  while(days.has(todayStr(d))){ streak++; d.setDate(d.getDate()-1); }
  return streak;
}

function render(){
  const t = totals();
  const ranked = members.map(m=>({ ...m, ...(t[m.user_id]||{total:0,today:0,byDay:{}}) }))
    .map(m=>({ ...m, streak:streakFor(m.user_id,m.byDay) }))
    .sort((a,b)=>b.total-a.total);
  const squadTotal = logs.reduce((a,l)=>a+l.reps,0);
  const todayTotal = logs.filter(l=>l.log_date===todayStr()).reduce((a,l)=>a+l.reps,0);
  const mine = t[me.id] || {total:0,byDay:{}};
  $('statTotal').innerHTML = squadTotal.toLocaleString()+' <small>reps</small>';
  $('statToday').innerHTML = todayTotal.toLocaleString()+' <small>reps</small>';
  $('statMine').innerHTML = mine.total.toLocaleString()+' <small>reps</small>';
  $('statStreak').innerHTML = Math.max(0,...ranked.map(r=>r.streak),0)+' <small>days</small>';

  $('leaderboard').innerHTML = ranked.length ? ranked.map((m,i)=>{
    const rc = i===0?'gold':i===1?'silver':i===2?'bronze':'';
    return `<div class="lead-row ${i===0&&m.total>0?'top':''}">
      <div class="rank ${rc}">${i+1}</div>
      <div class="avatar">${esc(m.name.slice(0,2).toUpperCase())}</div>
      <div class="who"><div class="name">${esc(m.name)}${m.user_id===me.id?' <span class="muted" style="font-weight:500">(you)</span>':''}</div><div class="meta">${m.today} today · ${m.streak} day streak</div></div>
      <div class="total">${m.total.toLocaleString()}<small>total reps</small></div>
    </div>`;
  }).join('') : '<div class="empty">No members yet.</div>';

  const entries = logs.filter(l=>l.log_date===todayStr()).sort((a,b)=>b.reps-a.reps);
  $('todayList').innerHTML = entries.length ? entries.map(l=>{
    const m = members.find(x=>x.user_id===l.user_id);
    return `<div class="today-row"><span>${esc(m?m.name:'Member')}</span><b>+${l.reps} reps</b></div>`;
  }).join('') : '<div class="empty">No reps logged today yet. Be the first.</div>';

  const days=[]; const d=new Date();
  for(let i=6;i>=0;i--){ const x=new Date(d); x.setDate(d.getDate()-i); days.push(x); }
  const vals = days.map(day=>logs.filter(l=>l.log_date===todayStr(day)).reduce((a,l)=>a+l.reps,0));
  const max = Math.max(1,...vals);
  $('chart').innerHTML = days.map((day,i)=>{
    const h = Math.max(4,Math.round(vals[i]/max*100));
    return `<div class="bar-col"><div class="bar" style="height:${h}%" title="${vals[i]} reps"></div><div class="bar-label">${day.toLocaleDateString(undefined,{weekday:'short'})}</div></div>`;
  }).join('');

  renderBadges(mine);
}

function renderBadges(mine){
  const total = mine.total || 0;
  const byDay = mine.byDay || {};
  const streak = streakFor(me.id, byDay);
  const best = Math.max(0,...Object.values(byDay));
  const activeDays = Object.keys(byDay).length;
  const defs = [
    { n:'First Rep', e:total>0, i:'🌱' },
    { n:'Century Club', e:total>=100, i:'💯' },
    { n:'500 Club', e:total>=500, i:'🔥' },
    { n:'1K Club', e:total>=1000, i:'🚀' },
    { n:'7-Day Streak', e:streak>=7, i:'📅' },
    { n:'Big Day 100+', e:best>=100, i:'⚡' },
    { n:'Consistency', e:activeDays>=10, i:'🧱' }
  ];
  $('badgeOwner').innerHTML = `<b style="color:var(--text)">${esc(profile.display_name)}</b> · ${total.toLocaleString()} total reps`;
  $('badges').innerHTML = defs.map(b=>`<span class="badge ${b.e?'earned':''}">${b.i} ${b.n}</span>`).join('');
}

async function logPushups(){
  const reps = parseInt($('repInput').value,10);
  const date = $('dateInput').value || todayStr();
  if(!reps || reps<1 || reps>10000){ toast('Enter a rep count between 1 and 10,000.'); return; }
  const { error } = await db.from('pushup_logs').insert({ squad_id:squad.id, user_id:me.id, log_date:date, reps });
  if(error){ toast(error.message); return; }
  $('repInput').value='';
  toast(`Logged ${reps} reps. Nice work.`);
  await refreshAll();
  $('repInput').focus();
}

function copyCode(){
  navigator.clipboard.writeText(squad.join_code).then(()=>toast('Invite code copied.')).catch(()=>toast('Code: '+squad.join_code));
}

async function signOut(){
  if(channel && db){ await db.removeChannel(channel); channel=null; }
  await db.auth.signOut();
  squad=null; members=[]; logs=[]; profile=null; me=null; session=null;
  show('authView');
}

$('dateInput').addEventListener('change',()=>{});
init();
</script>
</body>
</html>
- Custom squad challenges and targets.
- Global leaderboards.
- Team-versus-team competitions.
- Personal fitness milestones and analytics.
