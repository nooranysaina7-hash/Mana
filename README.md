# Mana
Personal Planner

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MANA | برنامه‌ریز شخصی</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700&display=swap');

:root {
  --bg:#f8f6f1;
  --card:#fffefa;
  --text:#393832;
  --muted:#99958b;
  --accent:#9b8970;
  --line:#eae6dd;
  --soft:#eee9df;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:'Vazirmatn',sans-serif;
}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
.app{max-width:1100px;margin:auto;padding:24px}
header{
  display:flex;justify-content:space-between;
  align-items:center;margin-bottom:30px;
}
.logo{font-size:25px;letter-spacing:5px;font-weight:600}
.date{font-size:12px;color:var(--muted)}
nav{
  display:flex;gap:8px;overflow:auto;
  padding-bottom:15px;margin-bottom:25px;
}
nav button{
  border:1px solid var(--line);background:transparent;
  color:var(--muted);padding:10px 17px;
  border-radius:12px;white-space:nowrap;
}
nav button.active{background:var(--text);color:white;border-color:var(--text)}
h1{font-size:23px;font-weight:500;margin:0 0 8px}
h2{font-size:17px;font-weight:500}
.subtitle{font-size:13px;color:var(--muted);margin-bottom:25px}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px}
.card{
  background:var(--card);border:1px solid var(--line);
  border-radius:18px;padding:20px;margin-bottom:16px;
}
.stat{font-size:27px;margin-top:12px}
.small{font-size:12px;color:var(--muted)}
.progress{height:6px;background:var(--soft);border-radius:10px;margin-top:12px;overflow:hidden}
.progress span{display:block;height:100%;background:var(--accent);width:0}
input,select,textarea{
  width:100%;padding:12px;border:1px solid var(--line);
  border-radius:10px;background:#fffefa;outline:none;color:var(--text);
  margin:6px 0 12px;
}
textarea{resize:vertical;min-height:100px}
.primary{
  background:var(--text);color:white;border:0;
  border-radius:10px;padding:11px 18px;
}
.secondary{
  background:var(--soft);color:var(--text);
  border:0;border-radius:10px;padding:10px 15px;
}
.task{
  display:flex;align-items:center;gap:12px;
  border-bottom:1px solid var(--line);padding:13px 0;
}
.task:last-child{border:0}
.task input{width:18px;margin:0;accent-color:var(--accent)}
.task.done .task-name{text-decoration:line-through;color:var(--muted)}
.task-name{flex:1;font-size:14px}
.delete{border:0;background:transparent;color:#b4a99a;font-size:18px}
.section{display:none}
.section.active{display:block}
.item{
  padding:13px 0;border-bottom:1px solid var(--line);
  display:flex;justify-content:space-between;align-items:center;
}
.item:last-child{border:0}
footer{text-align:center;color:var(--muted);font-size:11px;padding:25px}
@media(max-width:600px){
 .app{padding:17px}
 .grid{grid-template-columns:1fr}
 header{margin-bottom:22px}
}
</style>
</head>
<body>
<div class="app">

<header>
  <div>
    <div class="logo">MANA</div>
    <div class="small">Your personal space</div>
  </div>
  <div class="date" id="today"></div>
</header>

<nav>
  <button class="active" onclick="showPage('home',this)">خانه</button>
  <button onclick="showPage('planner',this)">برنامه‌ریز</button>
  <button onclick="showPage('habits',this)">عادت‌ها</button>
  <button onclick="showPage('goals',this)">اهداف</button>
  <button onclick="showPage('notes',this)">یادداشت‌ها</button>
  <button onclick="showPage('reports',this)">گزارش‌ها</button>
  <button onclick="showPage('settings',this)">تنظیمات</button>
</nav>

<section id="home" class="section active">
  <h1>روزت به‌خیر 🌿</h1>
  <p class="subtitle">به فضای شخصی خودت خوش آمدی.</p>
  <div class="grid">
    <div class="card">
      <div class="small">برنامه‌های امروز</div>
      <div class="stat" id="totalTasks">۰</div>
      <div class="small">تعداد فعالیت‌ها</div>
    </div>
    <div class="card">
      <div class="small">فعالیت‌های انجام‌شده</div>
      <div class="stat" id="completedTasks">۰</div>
      <div class="progress"><span id="homeProgress"></span></div>
    </div>
  </div>
  <div class="card">
    <h2>برنامه امروز</h2>
    <div id="homeTasks"></div>
  </div>
</section>

<section id="planner" class="section">
  <h1>برنامه‌ریز من</h1>
  <p class="subtitle">برنامه‌هایت را ثبت کن و قدم‌به‌قدم پیش برو.</p>
  <div class="card">
    <h2>افزودن فعالیت جدید</h2>
    <input id="taskTitle" placeholder="عنوان فعالیت">
    <div class="grid">
      <div>
        <label class="small">تاریخ</label>
        <input type="date" id="taskDate">
      </div>
      <div>
        <label class="small">ساعت (اختیاری)</label>
        <input type="time" id="taskTime">
      </div>
      <div>
        <label class="small">دسته‌بندی</label>
        <select id="taskCategory">
          <option>شخصی</option>
          <option>تحصیل</option>
          <option>کار</option>
          <option>سلامتی</option>
          <option>خانواده</option>
          <option>متفرقه</option>
        </select>
      </div>
      <div>
        <label class="small">اولویت</label>
        <select id="taskPriority">
          <option>معمولی</option>
          <option>مهم</option>
          <option>ضروری</option>
        </select>
      </div>
    </div>
    <input id="taskDuration" type="number" min="0" placeholder="مدت زمان تقریبی (دقیقه)">
    <textarea id="taskDetails" placeholder="توضیحات فعالیت (اختیاری)"></textarea>
    <button class="primary" onclick="addTask()">افزودن به برنامه</button>
  </div>
  <div class="card">
    <h2>فهرست فعالیت‌ها</h2>
    <input type="date" id="filterDate" onchange="renderTasks()">
    <select id="filterStatus" onchange="renderTasks()">
      <option value="all">همه فعالیت‌ها</option>
      <option value="open">انجام‌نشده</option>
      <option value="done">انجام‌شده</option>
    </select>
    <div id="taskList"></div>
  </div>
</section>

<section id="habits" class="section">
  <h1>عادت‌های من</h1>
  <p class="subtitle">تغییرهای کوچک، نتیجه‌های بزرگ.</p>
  <div class="card">
    <h2>عادت جدید</h2>
    <input id="habitTitle" placeholder="مثلاً مطالعه روزانه">
    <button class="primary" onclick="addHabit()">ثبت عادت</button>
  </div>
  <div class="card">
    <h2>فهرست عادت‌ها</h2>
    <div id="habitList"></div>
  </div>
</section>

<section id="goals" class="section">
  <h1>اهداف من</h1>
  <p class="subtitle">برای چیزهایی که می‌خواهی بسازی، برنامه داشته باش.</p>
  <div class="card">
    <h2>هدف جدید</h2>
    <input id="goalTitle" placeholder="عنوان هدف">
    <input id="goalDate" type="date">
    <button class="primary" onclick="addGoal()">ثبت هدف</button>
  </div>
  <div class="card">
    <h2>اهداف ثبت‌شده</h2>
    <div id="goalList"></div>
  </div>
</section>

<section id="notes" class="section">
  <h1>یادداشت‌های من</h1>
  <p class="subtitle">جایی برای فکرها، ایده‌ها و نوشته‌هایت.</p>
  <div class="card">
    <input id="noteTitle" placeholder="عنوان یادداشت">
    <textarea id="noteText" placeholder="هر چیزی که دوست داری بنویس..."></textarea>
    <button class="primary" onclick="addNote()">ذخیره یادداشت</button>
  </div>
  <div class="card">
    <h2>یادداشت‌های قبلی</h2>
    <div id="noteList"></div>
  </div>
</section>

<section id="reports" class="section">
  <h1>گزارش عملکرد</h1>
  <p class="subtitle">مروری بر فعالیت‌های ثبت‌شده.</p>
  <div class="grid">
    <div class="card">
      <div class="small">کل فعالیت‌ها</div>
      <div class="stat" id="reportTotal">۰</div>
    </div>
    <div class="card">
      <div class="small">فعالیت‌های تکمیل‌شده</div>
      <div class="stat" id="reportDone">۰</div>
    </div>
  </div>
  <div class="card">
    <h2>درصد تکمیل برنامه‌ها</h2>
    <div class="stat" id="reportPercent">۰٪</div>
    <div class="progress"><span id="reportProgress"></span></div>
  </div>
</section>

<section id="settings" class="section">
  <h1>تنظیمات</h1>
  <p class="subtitle">مدیریت فضای شخصی MANA.</p>
  <div class="card">
    <h2>پشتیبان‌گیری از اطلاعات</h2>
    <p class="small">می‌توانی نسخه‌ای از اطلاعات ثبت‌شده را دریافت کنی.</p>
    <button class="primary" onclick="backup()">دریافت نسخه پشتیبان</button>
  </div>
  <div class="card">
    <h2>بازیابی اطلاعات</h2>
    <input type="file" id="restoreFile" accept=".json">
    <button class="secondary" onclick="restore()">بازیابی نسخه پشتیبان</button>
  </div>
  <div class="card">
    <h2>حریم خصوصی</h2>
    <p class="small">اطلاعات این نسخه در حافظه مرورگر همین دستگاه ذخیره می‌شود.</p>
  </div>
</section>

<footer>MANA · A space to plan, grow and become.</footer>
</div>

<script>
const KEY='mana_data_v1';
let data=JSON.parse(localStorage.getItem(KEY)||'{"tasks":[],"habits":[],"goals":[],"notes":[]}');

function save(){
 localStorage.setItem(KEY,JSON.stringify(data));
 renderAll();
}
function showPage(id,btn){
 document.querySelectorAll('.section').forEach(x=>x.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));
 btn.classList.add('active');
 renderAll();
}
function today(){
 let d=new Date();
 return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
}
document.getElementById('today').textContent=new Date().toLocaleDateString('fa-IR');
document.getElementById('taskDate').value=today();
document.getElementById('filterDate').value=today();

function addTask(){
 let title=document.getElementById('taskTitle').value.trim();
 if(!title)return alert('عنوان فعالیت را وارد کن.');
 data.tasks.push({
  id:Date.now(),title,
  date:document.getElementById('taskDate').value||today(),
  time:document.getElementById('taskTime').value,
  category:document.getElementById('taskCategory').value,
  priority:document.getElementById('taskPriority').value,
  duration:document.getElementById('taskDuration').value,
  details:document.getElementById('taskDetails').value,
  done:false
 });
 ['taskTitle','taskTime','taskDuration','taskDetails'].forEach(id=>document.getElementById(id).value='');
 save();
}
function toggleTask(id){
 let t=data.tasks.find(x=>x.id===id);
 if(t)t.done=!t.done;
 save();
}
function deleteTask(id){
 if(confirm('این فعالیت حذف شود؟')){
  data.tasks=data.tasks.filter(x=>x.id!==id);save();
 }
}
function taskHTML(t){
 return `<div class="task ${t.done?'done':''}">
 <input type="checkbox" ${t.done?'checked':''} onchange="toggleTask(${t.id})">
 <div class="task-name">
 <strong>${escapeHTML(t.title)}</strong>
 <div class="small">${t.date} ${t.time||''} · ${escapeHTML(t.category)} · ${escapeHTML(t.priority)}</div>
 </div>
 <button class="delete" onclick="deleteTask(${t.id})">×</button>
 </div>`;
}
function renderTasks(){
 let date=document.getElementById('filterDate').value;
 let status=document.getElementById('filterStatus').value;
 let list=data.tasks.filter(t=>(!date||t.date===date)&&(status==='all'||(status==='done'?t.done:!t.done)));
 list.sort((a,b)=>(a.time||'').localeCompare(b.time||''));
 document.getElementById('taskList').innerHTML=list.map(taskHTML).join('')||'<p class="small">فعالیتی برای نمایش وجود ندارد.</p>';
}
function addHabit(){
 let title=document.getElementById('habitTitle').value.trim();
 if(!title)return;
 data.habits.push({id:Date.now(),title,days:[]});
 document.getElementById('habitTitle').value='';save();
}
function checkHabit(id){
 let h=data.habits.find(x=>x.id===id);
 let d=today();
 h.days=h.days||[];
 h.days.includes(d)?h.days=h.days.filter(x=>x!==d):h.days.push(d);
 save();
}
function deleteHabit(id){
 data.habits=data.habits.filter(x=>x.id!==id);save();
}
function renderHabits(){
 document.getElementById('habitList').innerHTML=data.habits.map(h=>
 `<div class="item"><div>${escapeHTML(h.title)}<div class="small">${(h.days||[]).length} روز ثبت‌شده</div></div>
 <div><button class="secondary" onclick="checkHabit(${h.id})">ثبت امروز</button>
 <button class="delete" onclick="deleteHabit(${h.id})">×</button></div></div>`
 ).join('')||'<p class="small">هنوز عادتی ثبت نکرده‌ای.</p>';
}
function addGoal(){
 let title=document.getElementById('goalTitle').value.trim();
 if(!title)return;
 data.goals.push({id:Date.now(),title,date:document.getElementById('goalDate').value,progress:0});
 document.getElementById('goalTitle').value='';save();
}
function changeGoal(id,value){
 let g=data.goals.find(x=>x.id===id);
 g.progress=Number(value);save();
}
function deleteGoal(id){
 data.goals=data.goals.filter(x=>x.id!==id);save();
}
function renderGoals(){
 document.getElementById('goalList').innerHTML=data.goals.map(g=>
 `<div class="item"><div style="flex:1"><strong>${escapeHTML(g.title)}</strong>
 <div class="small">${g.date||'بدون تاریخ پایان'} · ${g.progress}%</div>
 <input type="range" min="0" max="100" value="${g.progress}" onchange="changeGoal(${g.id},this.value)"></div>
 <button class="delete" onclick="deleteGoal(${g.id})">×</button></div>`
 ).join('')||'<p class="small">هنوز هدفی ثبت نکرده‌ای.</p>';
}
function addNote(){
 let title=document.getElementById('noteTitle').value.trim();
 let content=document.getElementById('noteText').value.trim();
 if(!title&&!content)return;
 data.notes.unshift({id:Date.now(),title,content});
 document.getElementById('noteTitle').value='';
 document.getElementById('noteText').value='';
 save();
}
function deleteNote(id){
 data.notes=data.notes.filter(n=>n.id!==id);save();
}
function renderNotes(){
 document.getElementById('noteList').innerHTML=data.notes.map(n=>
 `<div class="item"><div><strong>${escapeHTML(n.title||'یادداشت بدون عنوان')}</strong>
 <p class="small">${escapeHTML(n.content)}</p></div>
 <button class="delete" onclick="deleteNote(${n.id})">×</button></div>`
 ).join('')||'<p class="small">یادداشتی ثبت نشده است.</p>';
}
function escapeHTML(s){
 return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function renderHome(){
 let tasks=data.tasks.filter(t=>t.date===today());
 let done=tasks.filter(t=>t.done).length;
 document.getElementById('totalTasks').textContent=tasks.length;
 document.getElementById('completedTasks').textContent=done;
 document.getElementById('homeProgress').style.width=(tasks.length?done/tasks.length*100:0)+'%';
 document.getElementById('homeTasks').innerHTML=tasks.map(taskHTML).join('')||'<p class="small">برای امروز هنوز برنامه‌ای ثبت نکرده‌ای.</p>';
}
function renderReports(){
 let total=data.tasks.length,done=data.tasks.filter(t=>t.done).length;
 let percent=total?Math.round(done/total*100):0;
 document.getElementById('reportTotal').textContent=total;
 document.getElementById('reportDone').textContent=done;
 document.getElementById('reportPercent').textContent=percent+'٪';
 document.getElementById('reportProgress').style.width=percent+'%';
}
function renderAll(){
 renderTasks();renderHabits();renderGoals();renderNotes();renderHome();renderReports();
}
function backup(){
 let blob=new Blob([JSON.stringify(data,null,2)],{type:'application/json'});
 let a=document.createElement('a');
 a.href=URL.createObjectURL(blob);
 a.download='mana-backup.json';a.click();
 URL.revokeObjectURL(a.href);
}
function restore(){
 let file=document.getElementById('restoreFile').files[0];
 if(!file)return alert('ابتدا فایل پشتیبان را انتخاب کن.');
 let reader=new FileReader();
 reader.onload=()=>{
  try{
   let restored=JSON.parse(reader.result);
   if(!restored.tasks||!restored.habits||!restored.goals||!restored.notes)throw Error();
   data=restored;save();alert('اطلاعات بازیابی شد.');
  }catch(e){alert('فایل انتخاب‌شده معتبر نیست.')}
 };
 reader.readAsText(file);
}
renderAll();
</script>
</body>
</html>
