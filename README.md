# becky-books
Becky's Books - Academic Companion
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Becky's Books</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400&family=Nunito:wght@300;400;500;600;700&display=swap" rel="stylesheet"/>
<style>
:root {
  --pink0: #fff0f4;
  --pink1: #ffd6e3;
  --pink2: #ffb3cb;
  --pink3: #ff85a8;
  --pink4: #e85d82;
  --dark:  #3a1f2a;
  --mid:   #7a4a5e;
  --muted: #b07a90;
  --white: #ffffff;
  --card:  #fff8fa;
  --border:#f0c0d0;
  --shadow: 0 4px 24px rgba(232,93,130,.10);
}
*{box-sizing:border-box;margin:0;padding:0;}
body{
  font-family:'Nunito',sans-serif;
  background:var(--pink0);
  color:var(--dark);
  min-height:100vh;
  overflow-x:hidden;
  position:relative;
}
body.splash-blocked{overflow:hidden!important;}

/* ── SPLASH OVERLAY ── */
#splash-overlay {
  position:fixed;inset:0;width:100vw;height:100vh;z-index:9999;
  background:var(--pink0);
  display:flex;flex-direction:column;justify-content:center;align-items:center;
  transition:opacity 1s ease;
}
#splash-overlay.hidden{opacity:0;pointer-events:none;}

#yin-yang-centerpiece {
  width:180px;height:180px;margin-bottom:40px;
  position:relative;z-index:1;
  transition:transform 1s cubic-bezier(.58,.01,.33,1.05),opacity 1s cubic-bezier(.58,.01,.33,1.05);
}
#yin-yang-centerpiece.splash-animate-out {
  transform:scale(1.4) rotate(720deg);
  opacity:0;
}

#splash-password-block {
  display:flex;flex-direction:column;align-items:center;width:290px;gap:12px;
}

#splash-password-input {
  font-size:1.25rem;letter-spacing:2px;
  border:1.5px solid var(--border);border-radius:10px;padding:11px 16px;
  width:100%;text-align:center;background:#fff;color:var(--dark);font-family:'Nunito',sans-serif;
  transition:.2s;
}
#splash-password-input:focus {
  border-color:var(--pink3);outline:none;box-shadow:0 0 0 3px rgba(255,133,168,.15);
}

#splash-password-submit {
  background:var(--pink4);color:#fff;border:none;border-radius:20px;padding:9px 24px;
  font-family:'Nunito',sans-serif;font-size:.98rem;font-weight:700;cursor:pointer;transition:.2s;
}
#splash-password-submit:hover{background:var(--pink3);}

.splash-err-msg {
  color:#D90030;font-size:.97rem;background:#fff2f6;
  border-radius:8px;margin-top:4px;padding:3px 10px;text-align:center;display:none;
}
.splash-err-msg.show{display:block;}

/* ── YIN YANG BACKGROUND ── */
.yy-bg{
  position:fixed;inset:0;pointer-events:none;z-index:0;overflow:hidden;
}
.yy{
  position:absolute;
  border-radius:50%;
  opacity:.06;
  animation:yyspin linear infinite;
}
@keyframes yyspin{from{transform:rotate(0deg);}to{transform:rotate(360deg);}}

/* ── LAYOUT ── */
#app{position:relative;z-index:1;display:flex;min-height:100vh;}

/* SIDEBAR */
#sidebar{
  width:240px;flex-shrink:0;
  background:linear-gradient(180deg,#ffe0eb 0%,#ffc8da 100%);
  border-right:2px solid var(--border);
  display:flex;flex-direction:column;
  padding:32px 18px;
  position:fixed;top:0;left:0;bottom:0;
  box-shadow:4px 0 20px rgba(232,93,130,.08);
}
.logo-wrap{text-align:center;margin-bottom:36px;}
.logo-wrap h1{
  font-family:'Playfair Display',serif;
  font-size:1.55rem;font-weight:900;
  color:var(--pink4);
  line-height:1.2;
  letter-spacing:-.3px;
}
.logo-wrap p{font-size:.75rem;color:var(--muted);margin-top:4px;font-style:italic;}
.logo-yy{font-size:2.2rem;margin-bottom:8px;display:block;}

.nav-btn{
  display:flex;align-items:center;gap:10px;
  width:100%;padding:11px 14px;border-radius:14px;
  font-family:'Nunito',sans-serif;font-size:.9rem;font-weight:600;
  color:var(--mid);background:none;border:none;cursor:pointer;
  transition:.2s;margin-bottom:4px;text-align:left;
}
.nav-btn:hover{background:rgba(255,255,255,.6);color:var(--pink4);}
.nav-btn.active{background:var(--white);color:var(--pink4);box-shadow:0 2px 12px rgba(232,93,130,.15);}
.nav-icon{font-size:1.1rem;width:24px;text-align:center;}

.sidebar-footer{margin-top:auto;text-align:center;font-size:.73rem;color:var(--muted);padding-top:16px;border-top:1px solid var(--border);}

/* MAIN */
#main{margin-left:240px;flex:1;padding:36px 40px;min-height:100vh;}
.page{display:none;}
.page.active{display:block;animation:fadeIn .3s ease;}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}

/* PAGE HEADER */
.pg-header{margin-bottom:28px;}
.pg-header h2{
  font-family:'Playfair Display',serif;
  font-size:2rem;font-weight:900;color:var(--pink4);
  letter-spacing:-.4px;
}
.pg-header p{color:var(--muted);margin-top:4px;font-size:.9rem;}

/* CARDS */
.card{
  background:var(--card);
  border:1.5px solid var(--border);
  border-radius:20px;
  padding:22px 24px;
  box-shadow:var(--shadow);
}
.card-title{
  font-family:'Playfair Display',serif;
  font-size:1.05rem;font-weight:700;color:var(--dark);
  margin-bottom:16px;display:flex;align-items:center;gap:8px;
}

/* GRID */
.g2{display:grid;grid-template-columns:1fr 1fr;gap:20px;}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:18px;}

/* INPUTS */
input,select,textarea{
  background:#fff;border:1.5px solid var(--border);
  color:var(--dark);border-radius:12px;
  padding:10px 14px;font-family:'Nunito',sans-serif;font-size:.9rem;
  width:100%;outline:none;transition:.2s;
}
input:focus,select:focus,textarea:focus{border-color:var(--pink3);box-shadow:0 0 0 3px rgba(255,133,168,.15);}
label{display:block;font-size:.8rem;color:var(--muted);margin-bottom:5px;font-weight:600;}
.fg{margin-bottom:13px;}

/* BUTTONS */
.btn{
  display:inline-flex;align-items:center;gap:6px;
  padding:9px 20px;border-radius:30px;
  font-family:'Nunito',sans-serif;font-size:.88rem;font-weight:700;
  border:none;cursor:pointer;transition:.2s;
}
.btn-pink{background:var(--pink4);color:#fff;}
.btn-pink:hover{background:var(--pink3);}
.btn-ghost{background:#fff;color:var(--mid);border:1.5px solid var(--border);}
.btn-ghost:hover{border-color:var(--pink3);color:var(--pink4);}
.btn-sm{padding:6px 14px;font-size:.8rem;}
.btn-danger{background:#ff6b8a;color:#fff;}

/* BADGE */
.badge{display:inline-block;padding:2px 10px;border-radius:20px;font-size:.75rem;font-weight:700;}
.badge-A{background:#d4f5e2;color:#1a7a45;}
.badge-B{background:#d4e8ff;color:#1a4a8a;}
.badge-C{background:#fff3cd;color:#8a6000;}
.badge-D{background:#ffe0cc;color:#8a3800;}
.badge-F{background:#ffd6d6;color:#8a0000;}

/* MODAL */
.modal-bg{position:fixed;inset:0;background:rgba(58,31,42,.35);
  backdrop-filter:blur(4px);z-index:500;display:none;
  align-items:center;justify-content:center;}
.modal-bg.open{display:flex;}
.modal{background:var(--white);border-radius:24px;padding:30px;width:440px;max-width:95vw;
  border:2px solid var(--border);box-shadow:0 16px 60px rgba(232,93,130,.18);}
.modal h3{font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--pink4);margin-bottom:20px;}

/* SCROLLBAR */
::-webkit-scrollbar{width:5px;}
::-webkit-scrollbar-thumb{background:var(--pink2);border-radius:10px;}

/* GPA DISPLAY */
.gpa-big{
  font-family:'Playfair Display',serif;
  font-size:4.5rem;font-weight:900;
  color:var(--pink4);line-height:1;
  text-align:center;
}
.gpa-label{text-align:center;color:var(--muted);font-size:.85rem;margin-top:4px;}
.gpa-bar-bg{background:var(--pink1);border-radius:20px;height:14px;overflow:hidden;margin:14px 0;}
.gpa-bar-fill{height:100%;border-radius:20px;
  background:linear-gradient(90deg,var(--pink3),var(--pink4));transition:.6s;}

/* CLASS ROW */
.class-row{
  background:#fff;border:1.5px solid var(--border);border-radius:14px;
  padding:14px 16px;margin-bottom:10px;
}
.class-row-top{display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;}
.class-name{font-weight:700;font-size:.97rem;color:var(--dark);}
.class-row-actions{display:flex;gap:6px;align-items:center;}
.grade-display{
  font-family:'Playfair Display',serif;font-weight:900;font-size:1.3rem;color:var(--pink4);
  min-width:38px;text-align:right;
}
.grade-entries{margin-top:10px;display:none;}
.grade-entries.open{display:block;}
.grade-entry-row{
  display:flex;align-items:center;gap:8px;
  padding:6px 10px;border-radius:8px;background:var(--pink0);
  margin-bottom:5px;font-size:.83rem;
}
.grade-entry-row span{flex:1;}
.score-pill{
  padding:2px 10px;border-radius:20px;font-weight:700;font-size:.82rem;
  background:var(--pink1);color:var(--pink4);
}
.add-grade-row{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap;}
.add-grade-row input{flex:1;min-width:80px;}

/* ASSIGN ROW */
.assign-row{
  background:#fff;border:1.5px solid var(--border);border-radius:14px;
  padding:13px 16px;margin-bottom:9px;
  display:flex;align-items:flex-start;justify-content:space-between;gap:12px;
}
.assign-check{
  width:22px;height:22px;border-radius:7px;border:2px solid var(--border);
  display:flex;align-items:center;justify-content:center;cursor:pointer;flex-shrink:0;
  margin-top:2px;transition:.2s;
}
.assign-check.done{background:var(--pink3);border-color:var(--pink3);color:#fff;}
.assign-info{flex:1;}
.assign-title{font-weight:600;font-size:.93rem;}
.assign-title.done-txt{text-decoration:line-through;color:var(--muted);}
.assign-meta{font-size:.78rem;color:var(--muted);margin-top:3px;}
.due-soon{color:#e85d82;font-weight:700;}

/* SCHEDULE */
.sched-card{
  background:#fff;border:1.5px solid var(--border);border-radius:14px;
  padding:16px 18px;position:relative;overflow:hidden;
}
.sched-card::before{
  content:'';position:absolute;left:0;top:0;bottom:0;width:4px;
  background:var(--pink3);border-radius:4px 0 0 4px;
}
.sched-class-name{font-weight:700;font-size:.97rem;color:var(--dark);}
.sched-meta{font-size:.82rem;color:var(--muted);margin-top:5px;display:flex;flex-direction:column;gap:3px;}
.day-pills{display:flex;gap:4px;flex-wrap:wrap;margin-top:6px;}
.day-pill{
  padding:2px 9px;border-radius:20px;font-size:.73rem;font-weight:700;
  background:var(--pink1);color:var(--pink4);
}

/* EXAM */
.exam-card{
  background:#fff;border:1.5px solid var(--border);border-radius:16px;
  padding:18px 20px;
}
.exam-countdown{
  font-family:'Playfair Display',serif;font-weight:900;
  font-size:2.6rem;color:var(--pink4);line-height:1;
}
.exam-countdown.urgent{color:#e83030;}
.exam-day-label{font-size:.78rem;color:var(--muted);}

/* SUMMARY STATS */
.stat-box{
  background:#fff;border:1.5px solid var(--border);border-radius:16px;
  padding:18px;text-align:center;
}
.stat-num{font-family:'Playfair Display',serif;font-size:2.4rem;font-weight:900;color:var(--pink4);}
.stat-lbl{font-size:.78rem;color:var(--muted);margin-top:4px;}

/* empty */
.empty{text-align:center;color:var(--muted);padding:28px 0;font-size:.9rem;}

/* delete btn */
.del-btn{background:none;border:none;color:var(--border);cursor:pointer;font-size:1rem;transition:.2s;padding:2px 5px;border-radius:6px;}
.del-btn:hover{color:#e83030;background:#fff0f0;}

/* expand btn */
.expand-btn{background:none;border:none;color:var(--muted);cursor:pointer;font-size:.85rem;font-family:'Nunito',sans-serif;font-weight:600;padding:4px 10px;border-radius:8px;border:1.5px solid var(--border);transition:.2s;}
.expand-btn:hover{border-color:var(--pink3);color:var(--pink4);}
</style>
</head>
<body class="splash-blocked">

<!-- SPLASH OVERLAY -->
<div id="splash-overlay">
  <div id="yin-yang-centerpiece">
    <svg viewBox="0 0 100 100" width="100%" height="100%">
      <circle cx="50" cy="50" r="50" fill="#c06080"/>
      <path d="M50,0 A50,50,0,0,1,50,100 A25,25,0,0,1,50,50 A25,25,0,0,0,50,0Z" fill="#fff"/>
      <circle cx="50" cy="25" r="12" fill="#c06080"/>
      <circle cx="50" cy="75" r="12" fill="#fff"/>
      <circle cx="50" cy="25" r="4" fill="#fff"/>
      <circle cx="50" cy="75" r="4" fill="#c06080"/>
    </svg>
  </div>
  <form id="splash-password-block" onsubmit="return false;">
    <input type="password" maxlength="32" id="splash-password-input" placeholder="Enter password" aria-label="Password"/>
    <button id="splash-password-submit" type="button">Enter</button>
    <div id="splash-err-msg" class="splash-err-msg"></div>
  </form>
</div>

<!-- YIN YANG BACKGROUND -->
<div class="yy-bg" id="yyBg"></div>

<div id="app">
<!-- SIDEBAR -->
<nav id="sidebar">
  <div class="logo-wrap">
    <span class="logo-yy">☯</span>
    <h1>Becky's<br>Books</h1>
    <p>your academic companion ✨</p>
  </div>
  <button class="nav-btn active" onclick="nav('dashboard',this)"><span class="nav-icon">🌸</span> Dashboard</button>
  <button class="nav-btn" onclick="nav('gpa',this)"><span class="nav-icon">📊</span> Grades & GPA</button>
  <button class="nav-btn" onclick="nav('assignments',this)"><span class="nav-icon">📝</span> Assignments</button>
  <button class="nav-btn" onclick="nav('schedule',this)"><span class="nav-icon">🗓</span> Schedule</button>
  <button class="nav-btn" onclick="nav('exams',this)"><span class="nav-icon">📋</span> Exams & Tests</button>
  <div class="sidebar-footer">made with 🩷 for Becky</div>
</nav>

<!-- MAIN -->
<main id="main">

  <!-- DASHBOARD -->
  <div class="page active" id="page-dashboard">
    <div class="pg-header">
      <h2>Welcome back, Becky! 🌸</h2>
      <p id="dashDate"></p>
    </div>

    <div class="g3" style="margin-bottom:20px;">
      <div class="stat-box"><div class="stat-num" id="dGPA">—</div><div class="stat-lbl">Current GPA</div></div>
      <div class="stat-box"><div class="stat-num" id="dPending">0</div><div class="stat-lbl">Pending Assignments</div></div>
      <div class="stat-box"><div class="stat-num" id="dExams">0</div><div class="stat-lbl">Upcoming Exams</div></div>
    </div>

    <div class="g2">
      <div class="card">
        <div class="card-title">📋 Due Soon</div>
        <div id="dashDue"></div>
      </div>
      <div class="card">
        <div class="card-title">⏳ Exam Countdowns</div>
        <div id="dashExams"></div>
      </div>
    </div>
  </div>

  <!-- GPA / GRADES -->
  <div class="page" id="page-gpa">
    <div class="pg-header">
      <h2>Grades & GPA</h2>
      <p>Add your classes, enter grades, and watch your GPA update instantly.</p>
    </div>

    <div class="g2" style="margin-bottom:24px;">
      <div class="card" style="display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;">
        <div class="gpa-big" id="gpaDisplay">—</div>
        <div class="gpa-label">Cumulative GPA (4.0 scale)</div>
        <div class="gpa-bar-bg" style="width:100%;">
          <div class="gpa-bar-fill" id="gpaBar" style="width:0%"></div>
        </div>
        <div id="gpaLetterLabel" style="font-size:.85rem;color:var(--muted);"></div>
      </div>
      <div class="card">
        <div class="card-title">➕ Add a New Class</div>
        <div class="fg"><label>Class Name</label><input id="gcName" placeholder="e.g. AP Chemistry"/></div>
        <div class="fg"><label>Credit Hours</label>
          <select id="gcCredits">
            <option value="1">1 credit</option>
            <option value="2">2 credits</option>
            <option value="3" selected>3 credits</option>
            <option value="4">4 credits</option>
            <option value="5">5 credits</option>
          </select>
        </div>
        <button class="btn btn-pink" onclick="addClass()">+ Add Class</button>
      </div>
    </div>

    <div id="classList"><div class="empty">No classes yet — add one above! 🌸</div></div>
  </div>

  <!-- ASSIGNMENTS -->
  <div class="page" id="page-assignments">
    <div class="pg-header">
      <h2>Assignments & Homework</h2>
      <p>Track everything due — never miss a deadline again.</p>
    </div>
    <div style="display:flex;gap:10px;margin-bottom:20px;flex-wrap:wrap;">
      <button class="btn btn-pink" onclick="openModal('assignModal')">+ Add Assignment</button>
      <select id="assignFilter" onchange="renderAssignments()" style="width:auto;">
        <option value="all">All classes</option>
      </select>
    </div>
    <div id="assignList"><div class="empty">No assignments yet! 🌸</div></div>
  </div>

  <!-- SCHEDULE -->
  <div class="page" id="page-schedule">
    <div class="pg-header">
      <h2>Classes & Schedule</h2>
      <p>Your weekly class schedule at a glance.</p>
    </div>
    <button class="btn btn-pink" onclick="openModal('schedModal')" style="margin-bottom:20px;">+ Add Class to Schedule</button>
    <div id="schedGrid" class="g2"></div>
  </div>

  <!-- EXAMS -->
  <div class="page" id="page-exams">
    <div class="pg-header">
      <h2>Exams & Tests</h2>
      <p>Every upcoming test with a live countdown.</p>
    </div>
    <button class="btn btn-pink" onclick="openModal('examModal')" style="margin-bottom:20px;">+ Add Exam / Test</button>
    <div id="examGrid" style="display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:16px;"></div>
  </div>

</main>
</div>

<!-- MODALS -->

<!-- Assignment Modal -->
<div class="modal-bg" id="assignModal">
  <div class="modal">
    <h3>Add Assignment 📝</h3>
    <div class="fg"><label>Assignment Title</label><input id="aTitle" placeholder="e.g. Chapter 5 Essay"/></div>
    <div class="fg"><label>Class</label>
      <select id="aClass"><option value="">— select class —</option></select>
    </div>
    <div class="fg"><label>Due Date</label><input type="date" id="aDue"/></div>
    <div class="fg"><label>Notes (optional)</label><input id="aNotes" placeholder="Any extra details..."/></div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-pink" onclick="saveAssignment()">Save</button>
      <button class="btn btn-ghost" onclick="closeModal('assignModal')">Cancel</button>
    </div>
  </div>
</div>

<!-- Schedule Modal -->
<div class="modal-bg" id="schedModal">
  <div class="modal">
    <h3>Add to Schedule 🗓</h3>
    <div class="fg"><label>Class Name</label><input id="scName" placeholder="e.g. US History"/></div>
    <div class="fg"><label>Days (select all that apply)</label>
      <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:4px;" id="dayPickers">
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:.85rem;color:var(--dark);margin:0;">
          <input type="checkbox" value="Mon" style="width:auto;" class="day-cb"> Mon
        </label>
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:.85rem;color:var(--dark);margin:0;">
          <input type="checkbox" value="Tue" style="width:auto;" class="day-cb"> Tue
        </label>
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:.85rem;color:var(--dark);margin:0;">
          <input type="checkbox" value="Wed" style="width:auto;" class="day-cb"> Wed
        </label>
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:.85rem;color:var(--dark);margin:0;">
          <input type="checkbox" value="Thu" style="width:auto;" class="day-cb"> Thu
        </label>
        <label style="display:flex;align-items:center;gap:4px;cursor:pointer;font-size:.85rem;color:var(--dark);margin:0;">
          <input type="checkbox" value="Fri" style="width:auto;" class="day-cb"> Fri
        </label>
      </div>
    </div>
    <div class="fg"><label>Start Time</label><input type="time" id="scStart"/></div>
    <div class="fg"><label>End Time</label><input type="time" id="scEnd"/></div>
    <div class="fg"><label>Room / Location</label><input id="scRoom" placeholder="e.g. Room 204"/></div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-pink" onclick="saveSched()">Save</button>
      <button class="btn btn-ghost" onclick="closeModal('schedModal')">Cancel</button>
    </div>
  </div>
</div>

<!-- Exam Modal -->
<div class="modal-bg" id="examModal">
  <div class="modal">
    <h3>Add Exam / Test 📋</h3>
    <div class="fg"><label>Exam Name</label><input id="exName" placeholder="e.g. AP Bio Unit 3 Test"/></div>
    <div class="fg"><label>Class</label>
      <select id="exClass"><option value="">— select class —</option></select>
    </div>
    <div class="fg"><label>Date</label><input type="date" id="exDate"/></div>
    <div class="fg"><label>Notes (optional)</label><input id="exNotes" placeholder="Topics to focus on..."/></div>
    <div style="display:flex;gap:10px;">
      <button class="btn btn-pink" onclick="saveExam()">Save</button>
      <button class="btn btn-ghost" onclick="closeModal('examModal')">Cancel</button>
    </div>
  </div>
</div>

<script>
// PASSWORD SPLASH SCREEN
(function() {
  const overlay = document.getElementById('splash-overlay');
  const input = document.getElementById('splash-password-input');
  const submitBtn = document.getElementById('splash-password-submit');
  const errMsg = document.getElementById('splash-err-msg');
  const form = document.getElementById('splash-password-block');
  const yinYang = document.getElementById('yin-yang-centerpiece');
  const PASSWORD = 'beckybooks';

  function allowEntry() {
    yinYang.classList.add("splash-animate-out");
    overlay.style.pointerEvents = "none";
    setTimeout(() => {
      overlay.classList.add('hidden');
      setTimeout(() => {
        overlay.style.display = 'none';
        document.body.classList.remove('splash-blocked');
      }, 1000);
    }, 600);
  }

  form.addEventListener('submit', function(e){
    e.preventDefault();
    if (input.value === PASSWORD) {
      errMsg.classList.remove('show');
      allowEntry();
    } else {
      errMsg.textContent = "Incorrect password. Try again.";
      errMsg.classList.add('show');
      input.value = '';
      input.focus();
    }
  });

  submitBtn.addEventListener('click', function() {
    form.dispatchEvent(new Event('submit'));
  });

  input.addEventListener('keydown', function(ev) {
    if(ev.key === 'Enter') {
      form.dispatchEvent(new Event('submit'));
    }
  });

  setTimeout(() => {input.focus();}, 300);
})();

// YIN YANG BACKGROUND
(function(){
  const bg = document.getElementById('yyBg');
  const positions = [
    {x:5,y:8,size:120,dur:28},{x:80,y:5,size:90,dur:22},
    {x:55,y:60,size:160,dur:35},{x:15,y:75,size:80,dur:18},
    {x:88,y:72,size:110,dur:30},{x:42,y:20,size:70,dur:25},
    {x:70,y:40,size:100,dur:20},{x:25,y:45,size:130,dur:40},
  ];
  positions.forEach(p=>{
    const el = document.createElementNS('http://www.w3.org/2000/svg','svg');
    el.setAttribute('viewBox','0 0 100 100');
    el.style.cssText = `position:absolute;left:${p.x}%;top:${p.y}%;
      width:${p.size}px;height:${p.size}px;opacity:.07;
      animation:yyspin ${p.dur}s linear infinite;`;
    el.innerHTML = `
      <circle cx="50" cy="50" r="50" fill="#c06080"/>
      <path d="M50,0 A50,50,0,0,1,50,100 A25,25,0,0,1,50,50 A25,25,0,0,0,50,0Z" fill="#fff"/>
      <circle cx="50" cy="25" r="12" fill="#c06080"/>
      <circle cx="50" cy="75" r="12" fill="#fff"/>
      <circle cx="50" cy="25" r="4" fill="#fff"/>
      <circle cx="50" cy="75" r="4" fill="#c06080"/>
    `;
    bg.appendChild(el);
  });
})();

// STATE & STORAGE
let S = {
  classes: [],
  assigns: [],
  sched:   [],
  exams:   [],
};
try { const saved = JSON.parse(localStorage.getItem('beckysbooks')||'{}'); Object.assign(S,saved); } catch(e){}
function save(){ try{localStorage.setItem('beckysbooks',JSON.stringify(S));}catch(e){} }
function uid(){ return Date.now()+Math.random().toString(36).slice(2,7); }

// NAVIGATION
function nav(id, btn){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('page-'+id).classList.add('active');
  if(btn) btn.classList.add('active');
  if(id==='dashboard') renderDash();
  if(id==='gpa') renderGPA();
  if(id==='assignments') renderAssignments();
  if(id==='schedule') renderSched();
  if(id==='exams') renderExams();
}

// HELPERS
function daysUntil(ds){
  const now=new Date();now.setHours(0,0,0,0);
  const t=new Date(ds+'T00:00:00');return Math.round((t-now)/86400000);
}
function fmtDate(ds){
  if(!ds) return '';
  return new Date(ds+'T00:00:00').toLocaleDateString('en-US',{month:'short',day:'numeric',year:'numeric'});
}
function fmtTime(t){
  if(!t) return '';
  const [h,m]=t.split(':');
  const hr=+h; const ampm=hr>=12?'PM':'AM';
  return `${hr%12||12}:${m} ${ampm}`;
}
function openModal(id){document.getElementById(id).classList.add('open');populateClassSelects();}
function closeModal(id){document.getElementById(id).classList.remove('open');}

function gradeToGPA(pct){
  if(pct>=93) return 4.0;
  if(pct>=90) return 3.7;
  if(pct>=87) return 3.3;
  if(pct>=83) return 3.0;
  if(pct>=80) return 2.7;
  if(pct>=77) return 2.3;
  if(pct>=73) return 2.0;
  if(pct>=70) return 1.7;
  if(pct>=67) return 1.3;
  if(pct>=63) return 1.0;
  if(pct>=60) return 0.7;
  return 0.0;
}
function pctToLetter(p){
  if(p>=90) return 'A'; if(p>=80) return 'B'; if(p>=70) return 'C';
  if(p>=60) return 'D'; return 'F';
}
function classPct(cls){
  if(!cls.grades||!cls.grades.length) return null;
  const earned = cls.grades.reduce((s,g)=>s+g.score,0);
  const total  = cls.grades.reduce((s,g)=>s+g.maxScore,0);
  return total>0 ? (earned/total*100) : null;
}
function cumulativeGPA(){
  const withGrades = S.classes.filter(c=>classPct(c)!==null);
  if(!withGrades.length) return null;
  const totalCredits = withGrades.reduce((s,c)=>s+c.credits,0);
  const weightedSum  = withGrades.reduce((s,c)=>{
    return s + gradeToGPA(classPct(c)) * c.credits;
  },0);
  return totalCredits>0 ? (weightedSum/totalCredits) : null;
}

function populateClassSelects(){
  ['aClass','exClass'].forEach(id=>{
    const el=document.getElementById(id); if(!el) return;
    el.innerHTML='<option value="">— select class —</option>'+
      S.classes.map(c=>`<option value="${c.id}">${c.name}</option>`).join('');
  });
  const af=document.getElementById('assignFilter');
  if(af) af.innerHTML='<option value="all">All classes</option>'+
    S.classes.map(c=>`<option value="${c.id}">${c.name}</option>`).join('');
}

// DASHBOARD
function renderDash(){
  document.getElementById('dashDate').textContent =
    new Date().toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});

  const gpa = cumulativeGPA();
  document.getElementById('dGPA').textContent = gpa!==null ? gpa.toFixed(2) : '—';

  const pending = S.assigns.filter(a=>!a.done).length;
  document.getElementById('dPending').textContent = pending;

  const upcoming = S.exams.filter(e=>daysUntil(e.date)>=0);
  document.getElementById('dExams').textContent = upcoming.length;

  const dd = document.getElementById('dashDue');
  const due = S.assigns.filter(a=>!a.done).sort((a,b)=>new Date(a.due)-new Date(b.due)).slice(0,4);
  dd.innerHTML = due.length ? due.map(a=>{
    const d=daysUntil(a.due);
    const cls = S.classes.find(c=>c.id===a.classId);
    return `<div style="padding:10px 0;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;">
      <div><div style="font-weight:600;font-size:.9rem;">${a.title}</div>
      <div style="font-size:.78rem;color:var(--muted);">${cls?cls.name:'—'}</div></div>
      <div class="${d<=2?'due-soon':''}" style="font-size:.8rem;font-weight:700;">${d===0?'Today!':d===1?'Tomorrow':d<0?'Overdue':d+' days'}</div>
    </div>`;
  }).join('') : '<div class="empty" style="padding:12px 0;">All caught up! 🌸</div>';

  const de = document.getElementById('dashExams');
  de.innerHTML = upcoming.length ? upcoming.slice(0,4).map(e=>{
    const d=daysUntil(e.date);
    return `<div style="padding:10px 0;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;">
      <div><div style="font-weight:600;font-size:.9rem;">${e.name}</div>
      <div style="font-size:.78rem;color:var(--muted);">${fmtDate(e.date)}</div></div>
      <div style="font-family:'Playfair Display',serif;font-weight:900;font-size:1.4rem;color:${d<=3?'#e83030':'var(--pink4)'};">${d}d</div>
    </div>`;
  }).join('') : '<div class="empty" style="padding:12px 0;">No upcoming exams 🌸</div>';
}

// GPA / CLASSES
function addClass(){
  const name=document.getElementById('gcName').value.trim();
  const credits=parseInt(document.getElementById('gcCredits').value);
  if(!name){alert('Please enter a class name.');return;}
  S.classes.push({id:uid(),name,credits,grades:[]});
  document.getElementById('gcName').value='';
  save(); renderGPA(); populateClassSelects();
}

function renderGPA(){
  const gpa = cumulativeGPA();
  const gpaEl = document.getElementById('gpaDisplay');
  const barEl = document.getElementById('gpaBar');
  const lblEl = document.getElementById('gpaLetterLabel');
  if(gpa!==null){
    gpaEl.textContent = gpa.toFixed(2);
    barEl.style.width = (gpa/4.0*100)+'%';
    lblEl.textContent = gpa>=3.7?'A / A+':gpa>=3.3?'A-':gpa>=3.0?'B+':gpa>=2.7?'B':gpa>=2.3?'B-':gpa>=2.0?'C+':'C or below';
  } else {
    gpaEl.textContent='—'; barEl.style.width='0%'; lblEl.textContent='Enter grades to calculate GPA';
  }

  const cl = document.getElementById('classList');
  if(!S.classes.length){cl.innerHTML='<div class="empty">No classes yet — add one above! 🌸</div>';return;}

  cl.innerHTML = S.classes.map(cls=>{
    const pct = classPct(cls);
    const letter = pct!==null ? pctToLetter(pct) : '—';
    const gp = pct!==null ? gradeToGPA(pct).toFixed(2) : '—';
    return `<div class="class-row" id="cr-${cls.id}">
      <div class="class-row-top">
        <div>
          <div class="class-name">${cls.name}</div>
          <div style="font-size:.78rem;color:var(--muted);">${cls.credits} credit${cls.credits!==1?'s':''} · GPA pts: ${gp}</div>
        </div>
        <div class="class-row-actions">
          ${pct!==null?`<span class="badge badge-${letter}" style="font-size:.9rem;padding:3px 12px;">${letter} · ${pct.toFixed(1)}%</span>`:'<span style="font-size:.8rem;color:var(--muted);">No grades yet</span>'}
          <button class="expand-btn" onclick="toggleGrades('${cls.id}')">Grades ▾</button>
          <button class="del-btn" onclick="deleteClass('${cls.id}')">🗑</button>
        </div>
      </div>
      <div class="grade-entries" id="ge-${cls.id}">
        ${cls.grades.map((g,i)=>`
          <div class="grade-entry-row">
            <span>${g.label}</span>
            <span class="score-pill">${g.score} / ${g.maxScore} (${(g.score/g.maxScore*100).toFixed(1)}%)</span>
            <button class="del-btn" onclick="deleteGrade('${cls.id}',${i})">×</button>
          </div>`).join('')}
        <div class="add-grade-row">
          <input placeholder="Assignment name" id="gl-${cls.id}" style="flex:2;"/>
          <input type="number" placeholder="Score" id="gs-${cls.id}" min="0"/>
          <input type="number" placeholder="Out of" id="gm-${cls.id}" min="1"/>
          <button class="btn btn-pink btn-sm" onclick="addGrade('${cls.id}')">+ Add</button>
        </div>
      </div>
    </div>`;
  }).join('');
}

function toggleGrades(id){
  const el=document.getElementById('ge-'+id);
  el.classList.toggle('open');
}
function addGrade(classId){
  const label=document.getElementById('gl-'+classId).value.trim();
  const score=parseFloat(document.getElementById('gs-'+classId).value);
  const maxScore=parseFloat(document.getElementById('gm-'+classId).value);
  if(!label||isNaN(score)||isNaN(maxScore)||maxScore<=0){alert('Please fill in all grade fields.');return;}
  const cls=S.classes.find(c=>c.id===classId);
  if(!cls) return;
  cls.grades.push({label,score,maxScore});
  save(); renderGPA();
  setTimeout(()=>{const ge=document.getElementById('ge-'+classId);if(ge)ge.classList.add('open');},10);
}
function deleteGrade(classId,idx){
  const cls=S.classes.find(c=>c.id===classId);
  if(!cls) return;
  cls.grades.splice(idx,1);
  save(); renderGPA();
  setTimeout(()=>{const ge=document.getElementById('ge-'+classId);if(ge)ge.classList.add('open');},10);
}
function deleteClass(id){
  if(!confirm('Delete this class and all its grades?')) return;
  S.classes=S.classes.filter(c=>c.id!==id);
  save(); renderGPA(); populateClassSelects();
}

// ASSIGNMENTS
function saveAssignment(){
  const title=document.getElementById('aTitle').value.trim();
  const classId=document.getElementById('aClass').value;
  const due=document.getElementById('aDue').value;
  const notes=document.getElementById('aNotes').value.trim();
  if(!title||!due){alert('Please enter a title and due date.');return;}
  S.assigns.push({id:uid(),title,classId,due,notes,done:false});
  document.getElementById('aTitle').value='';
  document.getElementById('aNotes').value='';
  save(); closeModal('assignModal'); renderAssignments();
}
function renderAssignments(){
  const filter=document.getElementById('assignFilter')?.value||'all';
  const list=document.getElementById('assignList');
  let items=S.assigns.filter(a=>filter==='all'||a.classId===filter)
    .sort((a,b)=>a.done-b.done||(new Date(a.due)-new Date(b.due)));
  if(!items.length){list.innerHTML='<div class="empty">No assignments! 🌸</div>';return;}
  list.innerHTML=items.map(a=>{
    const d=daysUntil(a.due);
    const cls=S.classes.find(c=>c.id===a.classId);
    const urgent=d<=2&&!a.done;
    return `<div class="assign-row" style="${urgent?'border-color:#ffb3cb;background:#fff5f8;':''}">
      <div class="assign-check ${a.done?'done':''}" onclick="toggleAssign('${a.id}')">${a.done?'✓':''}</div>
      <div class="assign-info">
        <div class="assign-title ${a.done?'done-txt':''}">${a.title}</div>
        <div class="assign-meta">
          ${cls?`<span>📚 ${cls.name}</span> · `:''}
          <span class="${urgent&&!a.done?'due-soon':''}">📅 Due ${fmtDate(a.due)}${!a.done?' ('+( d===0?'Today':d<0?'Overdue':d+' days away')+')'  :''}</span>
          ${a.notes?` · 📝 ${a.notes}`:''}
        </div>
      </div>
      <button class="del-btn" onclick="deleteAssign('${a.id}')">🗑</button>
    </div>`;
  }).join('');
}
function toggleAssign(id){
  const a=S.assigns.find(x=>x.id===id); if(!a) return;
  a.done=!a.done; save(); renderAssignments();
}
function deleteAssign(id){
  S.assigns=S.assigns.filter(x=>x.id!==id); save(); renderAssignments();
}

// SCHEDULE
function saveSched(){
  const name=document.getElementById('scName').value.trim();
  const days=[...document.querySelectorAll('.day-cb:checked')].map(c=>c.value);
  const start=document.getElementById('scStart').value;
  const end=document.getElementById('scEnd').value;
  const room=document.getElementById('scRoom').value.trim();
  if(!name||!days.length||!start){alert('Enter class name, at least one day, and start time.');return;}
  S.sched.push({id:uid(),name,days,start,end,room});
  save(); closeModal('schedModal'); renderSched();
}
function renderSched(){
  const grid=document.getElementById('schedGrid');
  if(!S.sched.length){grid.innerHTML='<div class="empty" style="grid-column:1/-1">No classes scheduled yet 🌸</div>';return;}
  const sorted=[...S.sched].sort((a,b)=>a.start.localeCompare(b.start));
  grid.innerHTML=sorted.map(s=>`
    <div class="sched-card">
      <div style="display:flex;justify-content:space-between;align-items:flex-start;">
        <div class="sched-class-name">${s.name}</div>
        <button class="del-btn" onclick="deleteSched('${s.id}')">🗑</button>
      </div>
      <div class="sched-meta">
        <span>🕐 ${fmtTime(s.start)}${s.end?' – '+fmtTime(s.end):''}</span>
        ${s.room?`<span>📍 ${s.room}</span>`:''}
      </div>
      <div class="day-pills">${s.days.map(d=>`<span class="day-pill">${d}</span>`).join('')}</div>
    </div>`).join('');
}
function deleteSched(id){S.sched=S.sched.filter(s=>s.id!==id);save();renderSched();}

// EXAMS
function saveExam(){
  const name=document.getElementById('exName').value.trim();
  const classId=document.getElementById('exClass').value;
  const date=document.getElementById('exDate').value;
  const notes=document.getElementById('exNotes').value.trim();
  if(!name||!date){alert('Please enter a name and date.');return;}
  S.exams.push({id:uid(),name,classId,date,notes});
  document.getElementById('exName').value='';
  document.getElementById('exNotes').value='';
  save(); closeModal('examModal'); renderExams();
}
function renderExams(){
  const grid=document.getElementById('examGrid');
  if(!S.exams.length){grid.innerHTML='<div class="empty" style="grid-column:1/-1">No exams added yet 🌸</div>';return;}
  const sorted=[...S.exams].sort((a,b)=>new Date(a.date)-new Date(b.date));
  grid.innerHTML=sorted.map(e=>{
    const d=daysUntil(e.date);
    const cls=S.classes.find(c=>c.id===e.classId);
    return `<div class="exam-card">
      <div style="display:flex;justify-content:space-between;align-items:flex-start;">
        <div style="font-weight:700;font-size:1rem;color:var(--dark);flex:1;padding-right:8px;">${e.name}</div>
        <button class="del-btn" onclick="deleteExam('${e.id}')">🗑</button>
      </div>
      ${cls?`<div style="font-size:.78rem;color:var(--muted);margin-top:3px;">📚 ${cls.name}</div>`:''}
      <div class="exam-countdown ${d<=5&&d>=0?'urgent':''}" style="margin:12px 0 2px;">${d<0?'Past':d}</div>
      <div class="exam-day-label">${d<0?'exam has passed':'days remaining'}</div>
      <div style="font-size:.8rem;color:var(--muted);margin-top:8px;">📅 ${fmtDate(e.date)}</div>
      ${e.notes?`<div style="margin-top:10px;font-size:.8rem;color:var(--muted);border-top:1px solid var(--border);padding-top:8px;">📝 ${e.notes}</div>`:''}
    </div>`;
  }).join('');
}
function deleteExam(id){S.exams=S.exams.filter(e=>e.id!==id);save();renderExams();}

// INITIALIZATION
populateClassSelects();
renderDash();
document.getElementById('dashDate').textContent=
  new Date().toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});
</script>
</body>
</html>
