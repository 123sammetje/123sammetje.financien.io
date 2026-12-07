<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>My Pretty Piggy Bank</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48dGV4dCB5PSIuOWVtIiBmb250LXNpemU9IjkwIj7wn4y3PC90ZXh0Pjwvc3ZnPg==">
<style>
:root{--bg:#ffe4ef;--card:#fff8fb;--ink:#5a2540;--soft:#a05a7c;--pink:#f06fa4;--line:#f9c6dc;--up:#1faa59;--down:#e0364f;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#3a1530;--card:#4b1d3e;--ink:#ffe4f0;--soft:#e8a9c8;--pink:#ff8fbd;--line:#6d3057;--up:#4ade80;--down:#ff6b81;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#3a1530;--card:#4b1d3e;--ink:#ffe4f0;--soft:#e8a9c8;--pink:#ff8fbd;--line:#6d3057;--up:#4ade80;--down:#ff6b81;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Quicksand',system-ui,sans-serif;min-height:100vh}
#deco{position:fixed;inset:0;overflow:hidden;pointer-events:none;z-index:0}
#deco span{position:absolute;opacity:.35;user-select:none}
main{position:relative;z-index:1;max-width:980px;margin:0 auto;padding:20px 14px 60px}
h1{text-align:center;font-size:2.1rem;margin:10px 0 2px;color:var(--pink)}
.sub{text-align:center;color:var(--soft);margin:0 0 18px}
.card{background:var(--card);border:2px solid var(--line);border-radius:22px;padding:16px 18px;margin-bottom:18px;box-shadow:0 6px 18px rgba(240,111,164,.18)}
h2{margin:0 0 10px;font-size:1.25rem;color:var(--pink)}
label{display:flex;flex-direction:column;font-size:.8rem;font-weight:600;color:var(--soft);gap:3px}
input{font:inherit;padding:8px 10px;border-radius:12px;border:2px solid var(--line);background:var(--bg);color:var(--ink);min-width:0}
input:focus{outline:none;border-color:var(--pink)}
.row{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:10px;align-items:end}
button{font:inherit;font-weight:700;border:0;border-radius:14px;padding:10px 16px;background:var(--pink);color:#fff;cursor:pointer}
button:hover{filter:brightness(1.07)}
button.ghost{background:transparent;color:var(--soft);padding:2px 8px;font-size:1rem}
.hint{font-size:.8rem;color:var(--soft);margin:8px 0 0}
.tablewrap{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-size:.9rem;white-space:nowrap}
th,td{padding:6px 10px;text-align:right;border-bottom:1px solid var(--line)}
th:first-child,td:first-child{text-align:left}
th{color:var(--soft);font-size:.78rem;text-transform:uppercase;letter-spacing:.04em}
tr.stat td{font-weight:700;background:rgba(240,111,164,.08)}
tr.total td{font-weight:700;background:rgba(240,111,164,.18)}
.charts{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:14px}
.chart h3{margin:0 0 4px;font-size:1rem;color:var(--ink)}
svg text{fill:var(--soft);font-family:inherit;font-size:11px}
.legend{font-size:.8rem;color:var(--soft)}
.g{color:var(--up);font-weight:700}.r{color:var(--down);font-weight:700}
.tx{display:flex;gap:8px;align-items:center;border-bottom:1px solid var(--line);padding:6px 0;font-size:.9rem;flex-wrap:wrap}
.tx .d{width:92px;color:var(--soft)}.tx .n{flex:1;min-width:80px;color:var(--soft)}
.empty{color:var(--soft);text-align:center;padding:12px}
#status{text-align:center;font-size:.8rem;color:var(--soft);min-height:1.2em}
</style>
</head>
<body>
<div id="deco" aria-hidden="true"></div>
<main>
  <h1>🌸 My Pretty Piggy Bank 🐷</h1>
  <p class="sub">Track what comes in, what goes out and what you tuck away ♡</p>
  <div id="status"></div>

  <section class="card">
    <h2>💌 Add a transaction</h2>
    <div class="row">
      <label>Date<input type="date" id="f-date"></label>
      <label>Income (€)<input type="number" step="0.01" id="f-in" placeholder="0.00"></label>
      <label>Output (€)<input type="number" step="0.01" id="f-out" placeholder="0.00"></label>
      <label>To savings (€)<input type="number" step="0.01" id="f-sav" placeholder="0.00"></label>
      <label>Note (optional)<input type="text" id="f-note" maxlength="60"></label>
      <button id="add">Add 💗</button>
    </div>
    <p class="hint">Money moved to savings leaves your bank account. Use a negative number to take money back out of savings.</p>
  </section>

  <section class="card">
    <h2>🌷 Starting balances</h2>
    <div class="row">
      <label>Bank account before your first entry (€)<input type="number" step="0.01" id="s-bank" value="0"></label>
      <label>Savings account before your first entry (€)<input type="number" step="0.01" id="s-sav" value="0"></label>
    </div>
  </section>

  <section class="card">
    <h2>📈 Balance at the end of each month</h2>
    <p class="legend">Line goes up = <span class="g">green</span>, goes down = <span class="r">red</span>.</p>
    <div class="charts" id="charts"></div>
  </section>

  <div id="years"></div>

  <section class="card">
    <h2>🧾 All transactions</h2>
    <div id="list"></div>
  </section>

  <section class="card">
    <h2>💾 Backup</h2>
    <div class="row">
      <button id="export">Export backup</button>
      <button id="import">Import backup</button>
      <input type="file" id="import-file" accept=".json,application/json" hidden>
    </div>
    <p class="hint">Export saves all your data to a small file you can keep. Importing a backup replaces everything currently on this page.</p>
  </section>
</main>

<script>
const KEY='piggybank-v1';
const MN=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
const eur=n=>new Intl.NumberFormat('nl-BE',{style:'currency',currency:'EUR'}).format(n);
const pct=n=>n==null?'–':Math.round(n*100)+'%';
const $=id=>document.getElementById(id);
let state={start:{bank:0,sav:0},tx:[]};
let db=null,docRef=null,saveTimer=null;

/* ---------- cute background ---------- */
(function(){
  const shapes=['🌸','🌷','💗','✨','🌼','💕','🎀','🌺','🦋','⭐','💖','🌹'];
  const d=$('deco');let seed=7;const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
  for(let i=0;i<46;i++){
    const s=document.createElement('span');
    s.textContent=shapes[i%shapes.length];
    s.style.left=(rnd()*100)+'%';s.style.top=(rnd()*100)+'%';
    s.style.fontSize=(16+rnd()*34)+'px';
    s.style.transform='rotate('+Math.round(rnd()*60-30)+'deg)';
    d.appendChild(s);
  }
})();

/* ---------- saving ---------- */
function setStatus(t){$('status').textContent=t}
function persist(){
  try{localStorage.setItem(KEY,JSON.stringify(state))}catch(e){}
  clearTimeout(saveTimer);
  saveTimer=setTimeout(async()=>{
    if(!docRef)return;
    try{await docRef.set({json:JSON.stringify(state)});setStatus('Saved ♡')}catch(e){setStatus('Saved on this device only')}
  },400);
}
function loadLocal(){
  try{const s=JSON.parse(localStorage.getItem(KEY)||'null');if(s&&Array.isArray(s.tx))state=s}catch(e){}
}
async function connectDb(){
  try{
    if(!window.claude)return;
    const [d,u]=await Promise.all([claude.use('db'),claude.use('user')]);
    if(!d||!u)return;
    const id=await u.id();if(!id)return;
    db=d;docRef=db.doc('data/users/'+id+'/budget/main');
    const snap=await docRef.get();
    if(snap.exists){
      const s=JSON.parse(snap.data().json||'null');
      if(s&&Array.isArray(s.tx)){state=s;try{localStorage.setItem(KEY,JSON.stringify(state))}catch(e){}}
    }else if(state.tx.length){await docRef.set({json:JSON.stringify(state)})}
    syncInputs();render();setStatus('Saved privately to your account ♡');
  }catch(e){setStatus('Saved on this device only')}
}

/* ---------- maths ---------- */
function monthsData(){
  if(!state.tx.length)return [];
  const tx=[...state.tx].sort((a,b)=>a.date.localeCompare(b.date));
  const by={};
  tx.forEach(t=>{const k=t.date.slice(0,7);const m=by[k]||(by[k]={income:0,output:0,saved:0});m.income+=t.income;m.output+=t.output;m.saved+=t.saved});
  let [y,m]=tx[0].date.slice(0,7).split('-').map(Number);
  const last=tx[tx.length-1].date.slice(0,7);
  let bank=state.start.bank,sav=state.start.sav;const out=[];
  for(;;){
    const k=y+'-'+String(m).padStart(2,'0');
    const v=by[k]||{income:0,output:0,saved:0};
    bank+=v.income-v.output-v.saved;sav+=v.saved;
    out.push({key:k,year:y,month:m,income:v.income,output:v.output,saved:v.saved,pct:v.income>0?v.output/v.income:null,bank,sav});
    if(k===last)break;
    m++;if(m>12){m=1;y++}
  }
  return out;
}
const COLS=['income','output','saved','pct','bank','sav'];
function stat(rows,c,fn){const v=rows.map(r=>r[c]).filter(x=>x!=null);return v.length?fn(v):null}
const avg=v=>v.reduce((a,b)=>a+b,0)/v.length;

/* ---------- rendering ---------- */
function fmt(c,v){return v==null?'–':c==='pct'?pct(v):eur(v)}
function renderYears(ms){
  const box=$('years');box.innerHTML='';
  if(!ms.length)return;
  const years=[...new Set(ms.map(m=>m.year))];
  years.forEach(y=>{
    const rows=ms.filter(m=>m.year===y);
    const tot={income:rows.reduce((a,r)=>a+r.income,0),output:rows.reduce((a,r)=>a+r.output,0),saved:rows.reduce((a,r)=>a+r.saved,0)};
    let h='<section class="card"><h2>🌼 '+y+'</h2><div class="tablewrap"><table><thead><tr><th>Month</th><th>Income</th><th>Output</th><th>Saved</th><th>% spent</th><th>Bank</th><th>Savings</th></tr></thead><tbody>';
    rows.forEach(r=>{h+='<tr><td>'+MN[r.month-1]+'</td>'+COLS.map(c=>'<td>'+fmt(c,r[c])+'</td>').join('')+'</tr>'});
    [['Average',avg],['Minimum',v=>Math.min(...v)],['Maximum',v=>Math.max(...v)]].forEach(([n,fn])=>{
      h+='<tr class="stat"><td>'+n+'</td>'+COLS.map(c=>'<td>'+fmt(c,stat(rows,c,fn))+'</td>').join('')+'</tr>';
    });
    h+='<tr class="total"><td>Total '+y+'</td><td>'+eur(tot.income)+'</td><td>'+eur(tot.output)+'</td><td>'+eur(tot.saved)+'</td><td>'+pct(tot.income>0?tot.output/tot.income:null)+'</td><td>–</td><td>–</td></tr>';
    h+='</tbody></table></div></section>';
    box.insertAdjacentHTML('beforeend',h);
  });
}
function chartSvg(ms,key){
  const W=460,H=240,L=58,R=14,T=14,B=34;
  const vals=ms.map(m=>m[key]);
  let lo=Math.min(...vals),hi=Math.max(...vals);
  if(lo===hi){lo-=1;hi+=1}
  const pad=(hi-lo)*.12;lo-=pad;hi+=pad;
  const x=i=>ms.length===1?L+(W-L-R)/2:L+i*(W-L-R)/(ms.length-1);
  const y=v=>T+(hi-v)*(H-T-B)/(hi-lo);
  let s='<svg viewBox="0 0 '+W+' '+H+'" width="100%" role="img" aria-label="Balance per month">';
  for(let i=0;i<=4;i++){
    const v=lo+(hi-lo)*i/4,yy=y(v);
    s+='<line x1="'+L+'" x2="'+(W-R)+'" y1="'+yy+'" y2="'+yy+'" stroke="var(--line)" stroke-dasharray="3 4"/><text x="'+(L-6)+'" y="'+(yy+4)+'" text-anchor="end">'+Math.round(v)+'</text>';
  }
  const step=Math.ceil(ms.length/7);
  ms.forEach((m,i)=>{if(i%step===0||i===ms.length-1)s+='<text x="'+x(i)+'" y="'+(H-12)+'" text-anchor="middle">'+MN[m.month-1]+" ’"+String(m.year).slice(2)+'</text>'});
  for(let i=1;i<ms.length;i++){
    const up=vals[i]>=vals[i-1];
    s+='<line x1="'+x(i-1)+'" y1="'+y(vals[i-1])+'" x2="'+x(i)+'" y2="'+y(vals[i])+'" stroke="'+(up?'var(--up)':'var(--down)')+'" stroke-width="3" stroke-linecap="round"/>';
  }
  ms.forEach((m,i)=>{
    const up=i===0?true:vals[i]>=vals[i-1];
    s+='<circle cx="'+x(i)+'" cy="'+y(vals[i])+'" r="4.5" fill="'+(i===0?'var(--pink)':up?'var(--up)':'var(--down)')+'" stroke="var(--card)" stroke-width="2"><title>'+MN[m.month-1]+' '+m.year+': '+eur(vals[i])+'</title></circle>';
  });
  return s+'</svg>';
}
function renderCharts(ms){
  const c=$('charts');
  if(!ms.length){c.innerHTML='<div class="empty">Add your first transaction to see your chart 🌸</div>';return}
  c.innerHTML='<div class="chart"><h3>🏦 Bank account</h3>'+chartSvg(ms,'bank')+'</div><div class="chart"><h3>🐷 Savings account</h3>'+chartSvg(ms,'sav')+'</div>';
}
function renderList(){
  const l=$('list');l.innerHTML='';
  if(!state.tx.length){l.innerHTML='<div class="empty">Nothing here yet — add your first one above 💗</div>';return}
  [...state.tx].sort((a,b)=>b.date.localeCompare(a.date)).forEach(t=>{
    const r=document.createElement('div');r.className='tx';
    const d=document.createElement('span');d.className='d';d.textContent=t.date;
    const n=document.createElement('span');n.className='n';n.textContent=t.note||'';
    const a=document.createElement('span');a.textContent='+'+eur(t.income)+'  −'+eur(t.output)+'  🐷'+eur(t.saved);
    const b=document.createElement('button');b.className='ghost';b.textContent='✕';b.title='Delete';
    b.onclick=()=>{state.tx=state.tx.filter(x=>x.id!==t.id);persist();render()};
    r.append(d,n,a,b);l.appendChild(r);
  });
}
function render(){const ms=monthsData();renderCharts(ms);renderYears(ms);renderList()}
function syncInputs(){$('s-bank').value=state.start.bank;$('s-sav').value=state.start.sav}

/* ---------- backup ---------- */
async function exportBackup(){
  const json=JSON.stringify({app:'piggybank',version:1,exported:new Date().toISOString(),data:state},null,2);
  const filename='piggybank-backup-'+new Date().toISOString().slice(0,10)+'.json';
  try{
    const dl=window.claude?await claude.use('downloads'):null;
    if(dl){await dl.save({filename,data:json});setStatus('Backup ready ♡');return}
  }catch(e){setStatus('Backup was not saved');return}
  const url=URL.createObjectURL(new Blob([json],{type:'application/json'}));
  const a=document.createElement('a');a.href=url;a.download=filename;
  document.body.appendChild(a);a.click();a.remove();
  setTimeout(()=>URL.revokeObjectURL(url),1000);
  setStatus('Backup downloaded ♡');
}
function importBackup(file){
  const rd=new FileReader();
  rd.onload=()=>{
    try{
      const o=JSON.parse(rd.result);const d=o&&o.data;
      if(!d||!Array.isArray(d.tx))throw new Error('bad');
      const num=x=>Number.isFinite(parseFloat(x))?parseFloat(x):0;
      const tx=d.tx.filter(t=>t&&/^\d{4}-\d{2}-\d{2}$/.test(t.date)).map(t=>({
        id:String(t.id||Date.now()+Math.random().toString(36).slice(2,6)),date:t.date,
        income:num(t.income),output:num(t.output),saved:num(t.saved),note:String(t.note||'').slice(0,60)}));
      state={start:{bank:num(d.start&&d.start.bank),sav:num(d.start&&d.start.sav)},tx};
      syncInputs();persist();render();setStatus('Backup loaded ♡ ('+tx.length+' transactions)');
    }catch(e){setStatus('That file doesn’t look like a backup from this site')}
  };
  rd.readAsText(file);
}
$('export').onclick=exportBackup;
$('import').onclick=()=>$('import-file').click();
$('import-file').onchange=e=>{const f=e.target.files[0];if(f)importBackup(f);e.target.value=''};

/* ---------- events ---------- */
$('f-date').value=new Date().toISOString().slice(0,10);
$('add').onclick=()=>{
  const date=$('f-date').value;if(!date){setStatus('Pick a date first 🌸');return}
  const n=id=>parseFloat($(id).value)||0;
  const t={id:Date.now()+Math.random().toString(36).slice(2,6),date,income:n('f-in'),output:Math.abs(n('f-out')),saved:n('f-sav'),note:$('f-note').value.trim()};
  if(!t.income&&!t.output&&!t.saved){setStatus('Fill in at least one amount 🌸');return}
  state.tx.push(t);['f-in','f-out','f-sav','f-note'].forEach(i=>$(i).value='');
  persist();render();setStatus('Added ♡');
};
['s-bank','s-sav'].forEach(id=>$(id).addEventListener('input',()=>{
  state.start.bank=parseFloat($('s-bank').value)||0;state.start.sav=parseFloat($('s-sav').value)||0;persist();render();
}));

loadLocal();syncInputs();render();connectDb();
</script>
</body>
</html>
