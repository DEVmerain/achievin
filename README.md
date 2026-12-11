
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0b0d12">
<title>Achievin' — Become who you want to be</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  --bg:#0b0d12;
  --panel:#12151d;
  --panel2:#181c26;
  --panel3:#202532;
  --border:#292f3c;
  --text:#f3f5fa;
  --muted:#929bad;
  --accent:#9b8cff;
  --accent2:#7461ef;
  --green:#62d6a2;
  --red:#ff777f;
  --yellow:#f4c76b;
  --radius:17px;
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--text);
  font-family:'DM Sans',sans-serif;min-height:100vh;
}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
.app{min-height:100vh;display:flex}
.sidebar{
  width:245px;background:#0e1016;border-right:1px solid var(--border);
  padding:27px 17px;position:fixed;inset:0 auto 0 0;
  display:flex;flex-direction:column;z-index:10;
}
.brand{font-family:Manrope,sans-serif;font-size:23px;font-weight:800;
  letter-spacing:-1px;padding:0 12px 35px}
.brand span{color:var(--accent)}
.brand small{display:block;font-size:10px;color:var(--muted);
  font-weight:500;letter-spacing:2px;margin-top:3px}
.nav-label{font-size:10px;color:#6e7788;font-weight:700;
  letter-spacing:1.6px;padding:0 12px;margin:8px 0 12px}
.nav{display:flex;flex-direction:column;gap:6px}
.nav button{
  background:transparent;border:0;color:var(--muted);padding:12px;
  border-radius:11px;text-align:left;display:flex;gap:12px;
  align-items:center;font-size:13px;font-weight:600;transition:.2s;
}
.nav button:hover,.nav button.active{background:#201d34;color:#c4baff}
.nav button.active{box-shadow:inset 3px 0 var(--accent)}
.nav-icon{width:20px;text-align:center;font-size:17px}
.sidebar-bottom{margin-top:auto}
.profile-mini{border-top:1px solid var(--border);padding:18px 8px 0;
  display:flex;align-items:center;gap:11px}
.avatar{width:36px;height:36px;border-radius:50%;display:grid;
  place-items:center;background:#292342;color:#c7bdff;font-weight:800}
.profile-mini strong{font-size:12px;display:block}
.profile-mini small{color:var(--muted);font-size:10px}
.main{margin-left:245px;width:calc(100% - 245px);padding:34px 42px 60px;
  max-width:1600px}
.topbar{display:flex;align-items:center;justify-content:space-between;
  margin-bottom:30px;gap:15px}
.page-eyebrow{color:var(--muted);font-size:11px;margin-bottom:6px}
h1{font-family:Manrope,sans-serif;font-size:27px;letter-spacing:-1px;margin:0}
.top-actions{display:flex;align-items:center;gap:10px}
.date-label{font-size:12px;color:var(--muted)}
.btn{
  border:1px solid var(--border);background:var(--panel2);color:var(--text);
  border-radius:10px;padding:10px 14px;font-size:12px;font-weight:700;
  transition:.2s;
}
.btn:hover{border-color:#7770b7;transform:translateY(-1px)}
.btn-primary{background:var(--accent2);border-color:var(--accent2);color:white}
.btn-primary:hover{background:#8878ff}
.btn-danger{color:var(--red)}
.page{display:none}
.page.active{display:block;animation:appear .25s ease}
@keyframes appear{from{opacity:0;transform:translateY(5px)}to{opacity:1;transform:none}}
.welcome{
  padding:28px 30px;border:1px solid #37304f;border-radius:var(--radius);
  background:radial-gradient(ellipse at 90% 10%,#39305d 0%,transparent 48%),
  linear-gradient(115deg,#1c1a2b,#151722 70%);
  margin-bottom:22px;position:relative;overflow:hidden;
}
.welcome h2{font:800 25px Manrope;margin:0 0 8px;letter-spacing:-.8px}
.welcome p{color:#b2b0c5;font-size:13px;margin:0;line-height:1.6}
.welcome .welcome-tag{font-size:10px;letter-spacing:1.5px;color:#b8aaff;
  font-weight:800;margin-bottom:12px}
.stats{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:14px;
  margin-bottom:22px}
.stat,.card{background:var(--panel);border:1px solid var(--border);
  border-radius:var(--radius)}
.stat{padding:19px}
.stat-top{display:flex;justify-content:space-between;align-items:center}
.stat-label{font-size:11px;color:var(--muted);font-weight:600}
.stat-icon{font-size:17px}
.stat-number{font:800 27px Manrope;margin:12px 0 4px}
.stat-sub{font-size:10px;color:var(--muted)}
.green{color:var(--green)}.purple{color:#b5a8ff}
.yellow{color:var(--yellow)}.red{color:var(--red)}
.content-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:17px}
.card{padding:21px;margin-bottom:17px;min-width:0}
.card-heading{display:flex;align-items:center;justify-content:space-between;
  gap:12px;margin-bottom:17px}
.card-heading h3{font:700 14px Manrope;margin:0}
.card-heading p{font-size:11px;color:var(--muted);margin:5px 0 0}
.text-btn{border:0;background:none;color:#b5a8ff;font-size:11px;font-weight:700}
.empty{padding:23px 10px;text-align:center;color:var(--muted);font-size:12px;
  line-height:1.7}
.goal-row,.habit-row{padding:13px 0;border-top:1px solid var(--border)}
.goal-row:first-child,.habit-row:first-child{border-top:0}
.row-main{display:flex;align-items:center;justify-content:space-between;gap:12px}
.row-title{font-size:12px;font-weight:700}
.row-meta{font-size:10px;color:var(--muted);margin-top:5px}
.progress-track{height:6px;background:#282d39;border-radius:20px;overflow:hidden;
  margin-top:11px}
.progress-fill{height:100%;background:linear-gradient(90deg,#7664ed,#b5a8ff);
  border-radius:20px;transition:width .3s}
.progress-value{font-size:10px;color:#b5a8ff;font-weight:700}
.habit-check{
  width:23px;height:23px;border:1px solid #4a5060;border-radius:7px;
  background:transparent;color:white;display:grid;place-items:center;
  flex-shrink:0;
}
.habit-check.done{background:var(--accent2);border-color:var(--accent2)}
.habit-row{display:flex;align-items:center;gap:12px}
.habit-info{flex:1;min-width:0}
.habit-name{font-size:12px;font-weight:700}
.habit-streak{font-size:10px;color:var(--muted);margin-top:4px}
.section-title{font:700 15px Manrope;margin:0 0 17px}
.toolbar{display:flex;justify-content:space-between;align-items:center;
  gap:12px;margin-bottom:18px;flex-wrap:wrap}
.toolbar h2{font:800 20px Manrope;margin:0}
.toolbar p{color:var(--muted);font-size:11px;margin:5px 0 0}
.filters{display:flex;gap:8px;align-items:center}
select,.field input,.field textarea{
  background:var(--panel2);border:1px solid var(--border);color:var(--text);
  border-radius:9px;padding:10px 12px;font-size:12px;width:100%;outline:none;
}
select:focus,.field input:focus,.field textarea:focus{border-color:var(--accent)}
.goal-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.goal-card{background:var(--panel);border:1px solid var(--border);
  border-radius:var(--radius);padding:19px}
.goal-card-top{display:flex;justify-content:space-between;gap:10px}
.goal-card h3{font:700 14px Manrope;margin:0 0 7px}
.goal-description{font-size:11px;color:var(--muted);line-height:1.6;
  min-height:17px}
.category{font-size:9px;color:#c1b7ff;background:#292443;
  padding:5px 8px;border-radius:20px;white-space:nowrap;height:max-content}
.goal-numbers{display:flex;justify-content:space-between;align-items:center;
  margin-top:17px;font-size:11px;color:var(--muted)}
.goal-numbers strong{color:var(--text);font-size:14px}
.goal-actions{display:flex;gap:7px;margin-top:16px}
.goal-actions button{flex:1}
.habit-list{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.habit-card{padding:16px;background:var(--panel);border:1px solid var(--border);
  border-radius:14px;display:flex;gap:13px;align-items:center}
.habit-card .habit-check{width:27px;height:27px}
.habit-card strong{font-size:12px;display:block}
.habit-card small{font-size:10px;color:var(--muted);display:block;margin-top:5px}
.analytics-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.chart{display:flex;align-items:flex-end;gap:10px;height:160px;padding-top:15px}
.bar-wrap{height:100%;flex:1;display:flex;flex-direction:column;
  align-items:center;justify-content:flex-end;gap:8px}
.bar{width:100%;max-width:34px;background:linear-gradient(180deg,#aa9cff,#6957d9);
  border-radius:6px 6px 2px 2px;min-height:3px;transition:height .3s}
.bar-label{font-size:9px;color:var(--muted)}
.bar-number{font-size:9px;color:#c6bdff}
.ring-wrap{display:flex;align-items:center;gap:22px;padding:14px 0}
.ring{width:112px;height:112px;border-radius:50%;display:grid;place-items:center;
  background:conic-gradient(var(--accent) var(--percent),#292d39 0);
  position:relative;flex-shrink:0}
.ring:before{content:"";position:absolute;inset:9px;border-radius:50%;
  background:var(--panel)}
.ring strong{position:relative;font:800 22px Manrope}
.legend{font-size:11px;color:var(--muted);line-height:2}
.legend span{color:var(--text);font-weight:700}
.profile-layout{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{margin-bottom:15px}
.field label{font-size:11px;color:var(--muted);display:block;margin-bottom:7px}
.field textarea{resize:vertical;min-height:75px}
.modal-backdrop{position:fixed;inset:0;background:#000b;display:none;
  align-items:center;justify-content:center;padding:18px;z-index:30}
.modal-backdrop.open{display:flex}
.modal{background:#171b25;border:1px solid var(--border);border-radius:18px;
  padding:24px;width:min(460px,100%);max-height:90vh;overflow:auto;
  box-shadow:0 25px 80px #0008}
.modal h2{font:800 19px Manrope;margin:0 0 20px}
.modal-actions{display:flex;justify-content:flex-end;gap:9px;margin-top:18px}
.toast{position:fixed;bottom:24px;right:24px;background:#24283a;
  border:1px solid #494265;padding:12px 17px;border-radius:11px;
  font-size:12px;z-index:50;opacity:0;transform:translateY(10px);
  transition:.25s;pointer-events:none}
.toast.show{opacity:1;transform:translateY(0)}
.mobile-header{display:none}
.footer-note{font-size:10px;color:#687184;text-align:center;padding:15px}
@media(max-width:1050px){
  .main{padding:28px 25px}
  .stats{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:760px){
  .sidebar{width:100%;height:66px;inset:auto 0 0;padding:5px 8px;
    border-right:0;border-top:1px solid var(--border);background:#10131b}
  .brand,.nav-label,.sidebar-bottom{display:none}
  .nav{height:100%;flex-direction:row;justify-content:space-around;gap:0}
  .nav button{flex:1;padding:8px 2px;flex-direction:column;gap:3px;
    justify-content:center;font-size:9px;border-radius:8px}
  .nav button.active{box-shadow:inset 0 2px var(--accent)}
  .nav-icon{font-size:17px}
  .main{margin:0;width:100%;padding:23px 16px 90px}
  .topbar{margin-bottom:20px}
  h1{font-size:22px}
  .date-label{display:none}
  .welcome{padding:22px}
  .welcome h2{font-size:21px}
  .stats{gap:9px}
  .stat{padding:14px}
  .stat-number{font-size:23px}
  .content-grid,.analytics-grid,.profile-layout{grid-template-columns:1fr}
  .goal-grid,.habit-list{grid-template-columns:1fr}
}
</style>
</head>
<body>
<div class="app">
<aside class="sidebar">
  <div class="brand">Achievin<span>'</span><small>YOUR GROWTH STARTS HERE</small></div>
  <div class="nav-label">WORKSPACE</div>
  <nav class="nav">
    <button class="active" data-page="dashboard"><span class="nav-icon">⌂</span>Dashboard</button>
    <button data-page="goals"><span class="nav-icon">◎</span>Goals</button>
    <button data-page="habits"><span class="nav-icon">✓</span>Habits</button>
    <button data-page="analytics"><span class="nav-icon">▥</span>Analytics</button>
    <button data-page="profile"><span class="nav-icon">◉</span>Profile</button>
  </nav>
  <div class="sidebar-bottom">
    <div class="profile-mini">
      <div class="avatar" id="miniAvatar">A</div>
      <div><strong id="miniName">Your Profile</strong><small>Keep moving forward</small></div>
    </div>
  </div>
</aside>

<main class="main">
  <header class="topbar">
    <div>
      <div class="page-eyebrow" id="eyebrow">YOUR PERSONAL GROWTH SPACE</div>
      <h1 id="pageTitle">Dashboard</h1>
    </div>
    <div class="top-actions">
      <span class="date-label" id="todayDate"></span>
      <button class="btn btn-primary" id="quickAdd">+ Create new</button>
    </div>
  </header>

  <section class="page active" id="dashboard">
    <div class="welcome">
      <div class="welcome-tag">A NEW DAY. A NEW OPPORTUNITY.</div>
      <h2 id="welcomeTitle">Make today count.</h2>
      <p id="welcomeMessage">Small steps every day lead to big changes. Start with one thing.</p>
    </div>
    <div class="stats">
      <div class="stat"><div class="stat-top"><span class="stat-label">ACTIVE GOALS</span><span class="stat-icon purple">◎</span></div><div class="stat-number" id="statGoals">0</div><div class="stat-sub">Goals you're working toward</div></div>
      <div class="stat"><div class="stat-top"><span class="stat-label">HABITS TODAY</span><span class="stat-icon green">✓</span></div><div class="stat-number" id="statHabits">0/0</div><div class="stat-sub">Daily habits completed</div></div>
      <div class="stat"><div class="stat-top"><span class="stat-label">GOAL PROGRESS</span><span class="stat-icon yellow">↗</span></div><div class="stat-number" id="statProgress">0%</div><div class="stat-sub">Average across your goals</div></div>
      <div class="stat"><div class="stat-top"><span class="stat-label">DAY STREAK</span><span class="stat-icon red">✦</span></div><div class="stat-number" id="statStreak">0</div><div class="stat-sub">Consecutive days with a completed habit</div></div>
    </div>
    <div class="content-grid">
      <div>
        <div class="card">
          <div class="card-heading"><div><h3>Your goals</h3><p>Keep your biggest ambitions in sight.</p></div><button class="text-btn" onclick="navigate('goals')">View all →</button></div>
          <div id="dashboardGoals"></div>
        </div>
        <div class="card">
          <div class="card-heading"><div><h3>Today's habits</h3><p>Consistency is built one day at a time.</p></div><button class="text-btn" onclick="navigate('habits')">View all →</button></div>
          <div id="dashboardHabits"></div>
        </div>
      </div>
      <div>
        <div class="card">
          <div class="card-heading"><div><h3>Daily completion</h3><p>Your habits for today.</p></div></div>
          <div class="ring-wrap">
            <div class="ring" id="dailyRing" style="--percent:0%"><strong id="dailyPercent">0%</strong></div>
            <div class="legend"><span id="dailyDone">0 completed</span><br><span id="dailyRemaining">0 remaining</span><br>Daily habits</div>
          </div>
        </div>
        <div class="card">
          <div class="card-heading"><div><h3>Your focus</h3><p>A reminder of what matters.</p></div></div>
          <p id="dashboardFocus" style="font-size:13px;line-height:1.8;color:#c1c6d2">Set your daily focus in your profile.</p>
          <button class="btn" onclick="navigate('profile')">Edit focus</button>
        </div>
      </div>
    </div>
  </section>

  <section class="page" id="goals">
    <div class="toolbar">
      <div><h2>Your goals</h2><p>Turn your ambitions into measurable progress.</p></div>
      <button class="btn btn-primary" onclick="openGoalModal()">+ Add goal</button>
    </div>
    <div class="filters">
      <select id="goalFilter" onchange="renderGoals()">
        <option value="all">All goals</option><option value="active">In progress</option><option value="completed">Completed</option>
      </select>
    </div>
    <div style="height:15px"></div>
    <div class="goal-grid" id="goalGrid"></div>
  </section>

  <section class="page" id="habits">
    <div class="toolbar">
      <div><h2>Your habits</h2><p>Build routines that move you forward.</p></div>
      <button class="btn btn-primary" onclick="openHabitModal()">+ Add habit</button>
    </div>
    <div class="card">
      <div class="card-heading"><div><h3>Today's checklist</h3><p id="habitDateText"></p></div><span class="progress-value" id="habitSummary">0/0 completed</span></div>
      <div id="habitList"></div>
    </div>
    <div class="footer-note">Your habits are personal. Focus on consistency, not perfection.</div>
  </section>

  <section class="page" id="analytics">
    <div class="toolbar"><div><h2>Your analytics</h2><p>See the progress behind your effort.</p></div></div>
    <div class="stats">
      <div class="stat"><div class="stat-label">COMPLETED GOALS</div><div class="stat-number" id="analyticsGoals">0</div><div class="stat-sub">Goals achieved</div></div>
      <div class="stat"><div class="stat-label">HABIT CHECK-INS</div><div class="stat-number" id="analyticsChecks">0</div><div class="stat-sub">Total completed check-ins</div></div>
      <div class="stat"><div class="stat-label">BEST HABIT STREAK</div><div class="stat-number" id="analyticsStreak">0</div><div class="stat-sub">Consecutive days</div></div>
      <div class="stat"><div class="stat-label">AVERAGE GOAL PROGRESS</div><div class="stat-number" id="analyticsProgress">0%</div><div class="stat-sub">Across all goals</div></div>
    </div>
    <div class="analytics-grid">
      <div class="card"><div class="card-heading"><div><h3>Habit activity</h3><p>Your completed habits over the last 7 days.</p></div></div><div class="chart" id="weeklyChart"></div></div>
      <div class="card"><div class="card-heading"><div><h3>Goal overview</h3><p>How your goals are progressing.</p></div></div><div id="goalAnalytics"></div></div>
    </div>
  </section>

  <section class="page" id="profile">
    <div class="toolbar"><div><h2>Your profile</h2><p>Make Achievin' your own space.</p></div></div>
    <div class="profile-layout">
      <div class="card">
        <div class="card-heading"><div><h3>Personal details</h3><p>Customize your profile.</p></div></div>
        <div class="field"><label for="profileName">Your name</label><input id="profileName" maxlength="35" placeholder="Enter your name"></div>
        <div class="field"><label for="profileFocus">Daily focus</label><textarea id="profileFocus" maxlength="180" placeholder="What matters most to you right now?"></textarea></div>
        <button class="btn btn-primary" onclick="saveProfile()">Save profile</button>
      </div>
      <div class="card">
        <div class="card-heading"><div><h3>Your Achievin' data</h3><p>Your progress, saved on this browser.</p></div></div>
        <p style="font-size:12px;color:var(--muted);line-height:1.8">Your goals, habits, and profile are stored locally in this browser. Clearing browser data may erase them. This version does not yet sync between devices.</p>
        <button class="btn" onclick="exportData()">Export my data</button>
        <div style="height:10px"></div>
        <button class="btn btn-danger" onclick="resetData()">Reset all data</button>
      </div>
    </div>
  </section>
</main>
</div>

<div class="modal-backdrop" id="modalBackdrop" onclick="backdropClose(event)">
  <div class="modal">
    <h2 id="modalTitle">Create a goal</h2>
    <form id="modalForm">
      <div id="modalFields"></div>
      <div class="modal-actions">
        <button type="button" class="btn" onclick="closeModal()">Cancel</button>
        <button type="submit" class="btn btn-primary">Save</button>
      </div>
    </form>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
const KEY = "achievin_v1_data";
const today = () => {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`;
};
const dateOffset = n => {
  const d = new Date();
  d.setDate(d.getDate()+n);
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`;
};
const defaultData = () => ({
  profile:{name:"",focus:""},
  goals:[],
  habits:[],
  history:{}
});
let data = loadData();
let editingId = null;
let modalType = null;

function loadData(){
  try{
    const saved = JSON.parse(localStorage.getItem(KEY));
    if(saved && saved.profile && Array.isArray(saved.goals) && Array.isArray(saved.habits))
      return {...defaultData(),...saved};
  }catch(e){}
  return defaultData();
}
function saveData(){
  localStorage.setItem(KEY,JSON.stringify(data));
}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,8)}
function escapeHTML(value){
  return String(value ?? "").replace(/[&<>"']/g,c=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
  })[c]);
}
function toast(message){
  const el=document.getElementById("toast");
  el.textContent=message;
  el.classList.add("show");
  clearTimeout(toast.timer);
  toast.timer=setTimeout(()=>el.classList.remove("show"),2400);
}
function navigate(page){
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.getElementById(page).classList.add("active");
  document.querySelectorAll(".nav button").forEach(b=>b.classList.toggle("active",b.dataset.page===page));
  const titles={dashboard:"Dashboard",goals:"Goals",habits:"Habits",analytics:"Analytics",profile:"Profile"};
  document.getElementById("pageTitle").textContent=titles[page];
  document.getElementById("eyebrow").textContent=page==="dashboard"?"YOUR PERSONAL GROWTH SPACE":"YOUR ACHIEVIN' WORKSPACE";
  renderAll();
}
document.querySelectorAll(".nav button").forEach(b=>b.addEventListener("click",()=>navigate(b.dataset.page)));
document.getElementById("quickAdd").addEventListener("click",()=>{
  openChoice();
});
function openChoice(){
  document.getElementById("modalTitle").textContent="What would you like to create?";
  document.getElementById("modalFields").innerHTML=`
    <button type="button" class="btn" style="width:100%;margin-bottom:10px;padding:16px" onclick="closeModal();openGoalModal()">◎ &nbsp; Create a goal</button>
    <button type="button" class="btn" style="width:100%;padding:16px" onclick="closeModal();openHabitModal()">✓ &nbsp; Create a habit</button>`;
  document.getElementById("modalForm").onsubmit=e=>e.preventDefault();
  document.getElementById("modalForm").querySelector(".modal-actions").style.display="none";
  document.getElementById("modalBackdrop").classList.add("open");
}
function openModal(title,fields,type,id=null){
  modalType=type;editingId=id;
  document.getElementById("modalTitle").textContent=title;
  document.getElementById("modalFields").innerHTML=fields;
  document.getElementById("modalForm").querySelector(".modal-actions").style.display="flex";
  document.getElementById("modalForm").onsubmit=handleModalSubmit;
  document.getElementById("modalBackdrop").classList.add("open");
}
function closeModal(){
  document.getElementById("modalBackdrop").classList.remove("open");
  editingId=null;modalType=null;
}
function backdropClose(e){if(e.target.id==="modalBackdrop")closeModal()}

function openGoalModal(id=null){
  const goal=data.goals.find(g=>g.id===id);
  const g=goal||{title:"",description:"",category:"Personal",target:10,progress:0,due:""};
  openModal(id?"Edit goal":"Create a goal",`
    <div class="field"><label>Goal name *</label><input name="title" required maxlength="65" value="${escapeHTML(g.title)}" placeholder="Example: Learn a new skill"></div>
    <div class="field"><label>Description</label><textarea name="description" maxlength="180" placeholder="What do you want to achieve?">${escapeHTML(g.description)}</textarea></div>
    <div class="field"><label>Category</label><select name="category">${["Personal","Education","Career","Fitness","Financial","Creative","Other"].map(c=>`<option ${g.category===c?"selected":""}>${c}</option>`).join("")}</select></div>
    <div class="field"><label>Target number</label><input name="target" type="number" min="1" max="1000000" required value="${g.target}"></div>
    <div class="field"><label>Current progress</label><input name="progress" type="number" min="0" max="1000000" required value="${g.progress}"></div>
    <div class="field"><label>Target date (optional)</label><input name="due" type="date" value="${escapeHTML(g.due)}"></div>
  `,"goal",id);
}
function openHabitModal(id=null){
  const habit=data.habits.find(h=>h.id===id);
  const h=habit||{name:"",description:"",category:"Personal"};
  openModal(id?"Edit habit":"Create a habit",`
    <div class="field"><label>Habit name *</label><input name="name" required maxlength="55" value="${escapeHTML(h.name)}" placeholder="Example: Read for 20 minutes"></div>
    <div class="field"><label>Description (optional)</label><textarea name="description" maxlength="120">${escapeHTML(h.description)}</textarea></div>
    <div class="field"><label>Category</label><select name="category">${["Personal","Education","Health","Fitness","Productivity","Other"].map(c=>`<option ${h.category===c?"selected":""}>${c}</option>`).join("")}</select></div>
  `,"habit",id);
}
function handleModalSubmit(e){
  e.preventDefault();
  const fd=new FormData(e.target);
  if(modalType==="goal"){
    const target=Math.max(1,Number(fd.get("target"))||1);
    const progress=Math.min(target,Math.max(0,Number(fd.get("progress"))||0));
    const obj={id:editingId||uid(),title:fd.get("title").trim(),description:fd.get("description").trim(),category:fd.get("category"),target,progress,due:fd.get("due")};
    if(editingId)data.goals=data.goals.map(g=>g.id===editingId?obj:g);
    else data.goals.push(obj);
    toast(editingId?"Goal updated":"Goal created");
  }else if(modalType==="habit"){
    const obj={id:editingId||uid(),name:fd.get("name").trim(),description:fd.get("description").trim(),category:fd.get("category"),created:today()};
    if(editingId)data.habits=data.habits.map(h=>h.id===editingId?{...h,...obj}:h);
    else data.habits.push(obj);
    toast(editingId?"Habit updated":"Habit created");
  }
  saveData();closeModal();renderAll();
}
function updateGoal(id,amount){
  const g=data.goals.find(x=>x.id===id);if(!g)return;
  g.progress=Math.max(0,Math.min(g.target,g.progress+amount));
  saveData();renderAll();
}
function deleteGoal(id){
  if(!confirm("Delete this goal?"))return;
  data.goals=data.goals.filter(g=>g.id!==id);
  saveData();renderAll();toast("Goal deleted");
}
function deleteHabit(id){
  if(!confirm("Delete this habit? Its check-in history will also be removed."))return;
  data.habits=data.habits.filter(h=>h.id!==id);
  Object.keys(data.history).forEach(d=>delete data.history[d][id]);
  saveData();renderAll();toast("Habit deleted");
}
function isDone(id,date=today()){return !!(data.history[date]&&data.history[date][id])}
function toggleHabit(id){
  const d=today();
  if(!data.history[d])data.history[d]={};
  data.history[d][id]=!data.history[d][id];
  saveData();renderAll();
}
function getStreak(id){
  let streak=0;
  let day=isDone(id)?0:-1;
  for(let i=day;i>=-3650;i--){
    if(isDone(id,dateOffset(i)))streak++;
    else break;
  }
  return streak;
}
function bestStreak(){
  return Math.max(0,...data.habits.map(h=>getStreak(h.id)));
}
function totalChecks(){
  return Object.values(data.history).reduce((sum,day)=>sum+Object.values(day||{}).filter(Boolean).length,0);
}
function averageProgress(){
  if(!data.goals.length)return 0;
  return Math.round(data.goals.reduce((s,g)=>s+(g.progress/g.target)*100,0)/data.goals.length);
}
function renderDashboard(){
  const name=data.profile.name.trim();
  document.getElementById("welcomeTitle").textContent=name?`Let's make it count, ${name}.`:"Make today count.";
  document.getElementById("welcomeMessage").textContent="Small steps every day lead to big changes. Keep showing up for yourself.";
  document.getElementById("statGoals").textContent=data.goals.filter(g=>g.progress<g.target).length;
  const done=data.habits.filter(h=>isDone(h.id)).length;
  document.getElementById("statHabits").textContent=`${done}/${data.habits.length}`;
  document.getElementById("statProgress").textContent=averageProgress()+"%";
  document.getElementById("statStreak").textContent=bestStreak();
  document.getElementById("dashboardFocus").textContent=data.profile.focus||"Set your daily focus in your profile.";
  document.getElementById("dailyPercent").textContent=(data.habits.length?Math.round(done/data.habits.length*100):0)+"%";
  document.getElementById("dailyRing").style.setProperty("--percent",(data.habits.length?done/data.habits.length*100:0)+"%");
  document.getElementById("dailyDone").textContent=done+" completed";
  document.getElementById("dailyRemaining").textContent=(data.habits.length-done)+" remaining";
  const goals=data.goals.slice(0,4);
  document.getElementById("dashboardGoals").innerHTML=goals.length?goals.map(g=>`
    <div class="goal-row"><div class="row-main"><div><div class="row-title">${escapeHTML(g.title)}</div><div class="row-meta">${escapeHTML(g.category)}</div></div><span class="progress-value">${Math.round(g.progress/g.target*100)}%</span></div>
    <div class="progress-track"><div class="progress-fill" style="width:${g.progress/g.target*100}%"></div></div></div>`).join(""):`<div class="empty">No goals yet.<br>Create your first goal to get started.</div>`;
  document.getElementById("dashboardHabits").innerHTML=data.habits.length?data.habits.slice(0,5).map(h=>`
    <div class="habit-row"><button class="habit-check ${isDone(h.id)?"done":""}" onclick="toggleHabit('${h.id}')">${isDone(h.id)?"✓":""}</button><div class="habit-info"><div class="habit-name">${escapeHTML(h.name)}</div><div class="habit-streak">${getStreak(h.id)} day streak</div></div></div>`).join(""):`<div class="empty">No habits yet.<br>Add one small routine to start building consistency.</div>`;
}
function renderGoals(){
  const filter=document.getElementById("goalFilter").value;
  let goals=data.goals;
  if(filter==="active")goals=goals.filter(g=>g.progress<g.target);
  if(filter==="completed")goals=goals.filter(g=>g.progress>=g.target);
  document.getElementById("goalGrid").innerHTML=goals.length?goals.map(g=>{
    const pct=Math.round(g.progress/g.target*100);
    return `<article class="goal-card">
      <div class="goal-card-top"><div><h3>${escapeHTML(g.title)}</h3><div class="goal-description">${escapeHTML(g.description||"Keep working toward your goal.")}</div></div><span class="category">${escapeHTML(g.category)}</span></div>
      <div class="progress-track"><div class="progress-fill" style="width:${pct}%"></div></div>
      <div class="goal-numbers"><span><strong>${g.progress}</strong> / ${g.target}</span><span class="progress-value">${pct}%</span></div>
      <div class="goal-numbers"><span>${g.due?"Target: "+escapeHTML(g.due):"No target date"}</span><span>${pct>=100?"Completed":"In progress"}</span></div>
      <div class="goal-actions"><button class="btn" onclick="updateGoal('${g.id}',1)">+1 progress</button><button class="btn" onclick="openGoalModal('${g.id}')">Edit</button><button class="btn btn-danger" onclick="deleteGoal('${g.id}')">Delete</button></div>
    </article>`;
  }).join(""):`<div class="empty" style="grid-column:1/-1">No goals in this view yet. Add a goal to get started.</div>`;
}
function renderHabits(){
  document.getElementById("habitDateText").textContent=new Date().toLocaleDateString(undefined,{weekday:"long",month:"long",day:"numeric"});
  const done=data.habits.filter(h=>isDone(h.id)).length;
  document.getElementById("habitSummary").textContent=`${done}/${data.habits.length} completed`;
  document.getElementById("habitList").innerHTML=data.habits.length?data.habits.map(h=>`
    <div class="habit-row">
      <button class="habit-check ${isDone(h.id)?"done":""}" onclick="toggleHabit('${h.id}')">${isDone(h.id)?"✓":""}</button>
      <div class="habit-info"><div class="habit-name">${escapeHTML(h.name)}</div><div class="habit-streak">${escapeHTML(h.category)} · ${getStreak(h.id)} day streak</div></div>
      <button class="btn" onclick="openHabitModal('${h.id}')">Edit</button>
      <button class="btn btn-danger" onclick="deleteHabit('${h.id}')">Delete</button>
    </div>`).join(""):`<div class="empty">Your habit checklist is empty.<br>Add a habit to begin building your routine.</div>`;
}
function renderAnalytics(){
  document.getElementById("analyticsGoals").textContent=data.goals.filter(g=>g.progress>=g.target).length;
  document.getElementById("analyticsChecks").textContent=totalChecks();
  document.getElementById("analyticsStreak").textContent=bestStreak();
  document.getElementById("analyticsProgress").textContent=averageProgress()+"%";
  const days=Array.from({length:7},(_,i)=>dateOffset(i-6));
  const counts=days.map(d=>Object.values(data.history[d]||{}).filter(Boolean).length);
  const max=Math.max(1,...counts);
  document.getElementById("weeklyChart").innerHTML=days.map((d,i)=>`
    <div class="bar-wrap"><span class="bar-number">${counts[i]}</span><div class="bar" style="height:${Math.max(3,counts[i]/max*105)}px"></div><span class="bar-label">${new Date(d+"T12:00:00").toLocaleDateString(undefined,{weekday:"short"})}</span></div>`).join("");
  const active=data.goals.filter(g=>g.progress<g.target).length;
  const complete=data.goals.length-active;
  document.getElementById("goalAnalytics").innerHTML=`
    <div style="display:flex;justify-content:space-between;padding:13px 0;border-bottom:1px solid var(--border);font-size:12px"><span style="color:var(--muted)">Total goals</span><strong>${data.goals.length}</strong></div>
    <div style="display:flex;justify-content:space-between;padding:13px 0;border-bottom:1px solid var(--border);font-size:12px"><span style="color:var(--muted)">In progress</span><strong>${active}</strong></div>
    <div style="display:flex;justify-content:space-between;padding:13px 0;border-bottom:1px solid var(--border);font-size:12px"><span style="color:var(--muted)">Completed</span><strong class="green">${complete}</strong></div>
    <div style="display:flex;justify-content:space-between;padding:13px 0;font-size:12px"><span style="color:var(--muted)">Average progress</span><strong class="purple">${averageProgress()}%</strong></div>`;
}
function renderProfile(){
  document.getElementById("profileName").value=data.profile.name||"";
  document.getElementById("profileFocus").value=data.profile.focus||"";
  document.getElementById("miniName").textContent=data.profile.name||"Your Profile";
  document.getElementById("miniAvatar").textContent=(data.profile.name||"A").trim().charAt(0).toUpperCase();
}
function saveProfile(){
  data.profile.name=document.getElementById("profileName").value.trim();
  data.profile.focus=document.getElementById("profileFocus").value.trim();
  saveData();renderAll();toast("Profile saved");
}
function exportData(){
  const blob=new Blob([JSON.stringify(data,null,2)],{type:"application/json"});
  const url=URL.createObjectURL(blob);
  const a=document.createElement("a");
  a.href=url;a.download="achievin-backup.json";a.click();
  URL.revokeObjectURL(url);toast("Your data backup was downloaded");
}
function resetData(){
  if(!confirm("This will permanently erase all goals, habits, check-ins, and profile details saved in this browser. Continue?"))return;
  data=defaultData();saveData();renderAll();toast("Your data has been reset");
}
function renderAll(){
  renderDashboard();renderGoals();renderHabits();renderAnalytics();renderProfile();
}
document.getElementById("todayDate").textContent=new Date().toLocaleDateString(undefined,{weekday:"short",month:"short",day:"numeric",year:"numeric"});
renderAll();
</script>
</body>
</html>
