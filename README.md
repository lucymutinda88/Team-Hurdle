<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Your Growth, Your Story</title>
<style>
*{box-sizing:border-box}
:root{--green:#244737;--paper:#f7f5ee;--muted:#6d786d;--edge:#d9dfd1}
body{margin:0;background:var(--paper);font-family:Arial,sans-serif;color:var(--green)}
button,input,select{font:inherit}
button{cursor:pointer}
button:disabled{opacity:.4;cursor:default}
button:focus-visible,input:focus-visible,summary:focus-visible,select:focus-visible{outline:3px solid #b88d55;outline-offset:3px}
header{display:flex;align-items:center;justify-content:space-between;gap:14px;padding:20px 29px;border-bottom:1px solid var(--edge)}
.brand{font-family:Georgia,serif;font-size:25px}
.header-actions{display:flex;align-items:center;gap:12px}
.header-count{font-size:11px;color:var(--muted)}
.layout{display:grid;grid-template-columns:290px minmax(0,1fr);min-height:calc(100vh - 80px)}
aside{padding:27px 21px;border-right:1px solid var(--edge)}
.label{font-size:10px;letter-spacing:1.6px;text-transform:uppercase;font-weight:bold;color:var(--muted)}
input[type=search],.name-input{width:100%;padding:13px;border:1px solid #cbd3c2;border-radius:8px;background:#fffef9;color:var(--green)}
input[type=search]{margin-top:12px}
.search-results{display:grid;gap:3px;max-height:215px;overflow:auto;margin-top:7px}
.search-results:empty{display:none}
.person{display:flex;justify-content:space-between;gap:8px;align-items:center;border:0;background:#eef0e6;border-radius:7px;padding:12px;text-align:left;color:var(--green)}
.person:hover{background:#e0e7d6}
.person small{font-size:10px}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:8px}
.primary,.secondary{padding:12px 17px;border-radius:7px;border:1px solid #bdc9b6}
.primary{background:var(--green);border-color:var(--green);color:#fffbed;font-weight:bold}
.primary:hover{background:#36634b}
.secondary{background:transparent;color:var(--green)}
.secondary:hover{background:#e6ebdd}
.small-button{padding:9px 11px;font-size:11px}
.wide{width:100%;margin-top:13px}
.progress{height:5px;background:#e0e6d9;margin:23px 0 9px;border-radius:9px;overflow:hidden}
.progress span{display:block;height:100%;background:#789264;transition:width .3s}
.caption{font-size:11px;color:var(--muted);display:flex;justify-content:space-between;gap:8px}
details{font-size:12px;margin-top:22px;color:var(--muted)}
summary{cursor:pointer;padding:8px 0;color:var(--green)}
details p{font-size:11px;line-height:1.7}
.register-wrap{max-height:320px;overflow:auto;margin-top:12px;border:1px solid var(--edge);border-radius:6px;background:#fcfbf6}
table{width:100%;border-collapse:collapse;font-size:11px}
th{position:sticky;top:0;background:#e8eddf;font-weight:normal;font-size:10px;padding:10px 6px;text-align:center;color:var(--green)}
th:first-child{text-align:left;padding-left:10px}
td{padding:10px 6px;border-top:1px solid #e4e7dd;text-align:center}
td:first-child{text-align:left;padding-left:10px;line-height:1.4}
td small{display:block;font-size:9px;color:var(--muted);margin-top:2px}
input[type=checkbox]{accent-color:var(--green);width:15px;height:15px;cursor:pointer}
.register-actions{display:flex;gap:8px;margin-top:12px}
.add-person{display:flex;gap:6px;margin:12px 0}
.add-person input{font-size:11px;padding:10px;min-width:0}
.add-person button{white-space:nowrap}
.sound-row{display:flex;gap:8px;align-items:center;justify-content:space-between;margin:12px 0}
select{padding:8px;border:1px solid #cbd3c2;border-radius:5px;background:#fffdf7;color:var(--green);font-size:12px}
.upload{display:block;font-size:11px;line-height:1.6}
input[type=file]{width:100%;font-size:10px;margin-top:7px}
.link{background:none;border:0;text-decoration:underline;color:var(--muted);padding:10px 0;font-size:11px;margin-top:14px}
main{min-width:0;padding:27px 33px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px}
.stage{width:100%;max-width:850px;min-height:425px;display:grid;place-items:center}
.welcome{text-align:center;padding:27px 10px;max-width:630px}
.sprout{font-size:65px;line-height:1;color:#698361;margin-bottom:24px}
.eyebrow{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:#9a7c47;font-weight:bold}
h1{font:normal clamp(42px,5.5vw,70px)/1.06 Georgia,serif;letter-spacing:-2px;margin:22px 0}
.welcome p{font-size:15px;line-height:1.9;color:var(--muted)}
.steps{display:flex;gap:20px;justify-content:center;margin-top:28px;font-size:11px;color:var(--muted)}
.steps b{color:#a27f4a;margin-right:5px}
.palette{display:flex;gap:9px;justify-content:center;margin-top:27px}
.palette i{width:12px;height:12px;border-radius:50%}
.cover,.card{width:100%;position:relative;overflow:hidden;background:var(--bg);color:var(--fg);border:1px solid var(--line);min-height:440px}
.cover{border-radius:12px;text-align:center;padding:60px 30px;display:flex;align-items:center;justify-content:center;flex-direction:column}
.cover .eyebrow{color:var(--accent)}
.cover h2{font:normal clamp(42px,5.8vw,68px) Georgia,serif;margin:24px 0 10px;overflow-wrap:anywhere}
.cover p{font-size:14px;opacity:.85}
.cover:after{content:"";position:absolute;width:280px;height:280px;border:1px solid var(--line);border-radius:50%;bottom:-200px;right:-70px;box-shadow:0 0 0 40px #ffffff08,0 0 0 80px #ffffff05;pointer-events:none}
.reveal{background:var(--accent);color:var(--accentInk);border:0;border-radius:7px;padding:15px 27px;font-weight:bold;margin-top:22px;position:relative;z-index:1}
.card{padding:38px 61px 91px;text-align:center;box-shadow:0 14px 40px #243c3015;animation:reveal .5s ease}
.card:before{content:"";position:absolute;inset:11px;border:1px solid var(--line);pointer-events:none}
.card .content{position:relative;z-index:1}
.line{height:2px;width:46px;margin:0 auto 22px;background:var(--accent)}
.name{font:normal 26px Georgia,serif;margin-bottom:18px;overflow-wrap:anywhere}
.card h2{font:bold clamp(31px,4vw,49px)/1.13 Georgia,serif;letter-spacing:-1px;text-wrap:balance;margin:0 auto 22px;max-width:630px}
.message{font:normal clamp(18px,2vw,22px)/1.6 Georgia,serif;margin:0 auto;max-width:570px}
.card .bottomline{margin:25px auto 0}
.leaf{position:absolute;bottom:-8px;width:145px;height:175px;opacity:.8;pointer-events:none}
.leaf.left{left:-10px}
.leaf.right{right:-10px;transform:scaleX(-1)}
.prompt{width:100%;max-width:850px;border-left:3px solid #a68549;background:#ecefe3;padding:13px 20px}
.prompt p{font:normal 20px/1.45 Georgia,serif;margin:8px 0 6px}
.prompt small{font-size:11px;color:var(--muted)}
.controls{display:flex;align-items:center;justify-content:center;gap:9px;flex-wrap:wrap}
.timer{display:flex;align-items:center;gap:9px;padding:9px 13px;border:1px solid var(--edge);border-radius:7px;font-size:10px;color:var(--muted)}
.timer-label{line-height:1.5}
.timer output{font-size:24px;min-width:50px;font-variant-numeric:tabular-nums;color:var(--green)}
.timer.ended{background:#f3e4d6;border-color:#ccaa81}
.timer button{background:none;border:0;text-decoration:underline;color:var(--green);font-size:11px;padding:8px 1px}
.status{min-height:22px;text-align:center;font-size:12px;color:var(--muted);display:flex;align-items:center;justify-content:center;gap:10px;flex-wrap:wrap}
.undo{background:#e4eadc;border:1px solid #c9d5bd;padding:6px 11px;border-radius:5px;color:var(--green);font-size:11px}
.empty{font-size:12px;line-height:1.7;padding:8px;color:var(--muted)}
.finish{text-align:center;max-width:600px;padding:30px}
.finish h2{font:normal 50px/1.1 Georgia,serif}
.finish p{line-height:1.8;color:var(--muted)}
body.present header{padding-top:13px;padding-bottom:13px}
body.present main{min-height:calc(100vh - 67px)}
@keyframes reveal{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@media(max-width:800px){
header{padding:17px}.brand{font-size:21px}.header-count{display:none}
.layout{grid-template-columns:1fr}aside{border-right:0;border-bottom:1px solid var(--edge);padding:19px}
main{padding:22px 15px}.stage{min-height:340px}.card{padding:33px 28px 87px}
.card h2{font-size:34px}.message{font-size:19px}.leaf{width:100px;height:130px;opacity:.5}
.steps{gap:12px}.register-wrap{max-height:260px}
}
</style>
</head>
<body>
<header>
 <div class="brand">Your Growth, Your Story</div>
 <div class="header-actions">
  <span class="header-count" id="headerCount"></span>
  <button class="secondary small-button" id="presentButton">Present</button>
 </div>
</header>
<div class="layout">
<aside>
 <label class="label" for="search">Search a name</label>
 <input id="search" type="search" placeholder="Type a first or last name…" autocomplete="off" aria-controls="results">
 <div class="search-results" id="results"></div>
 <button class="primary wide" id="surprise">Surprise me</button>

 <details id="registerDetails">
  <summary>Who’s here? · Attendance & progress</summary>
  <p>Confirm attendance under <strong>Present</strong>. Check or uncheck <strong>Shared</strong> anytime to correct the progress.</p>
  <div class="register-wrap">
   <table>
    <thead><tr><th scope="col">Name</th><th scope="col">Present</th><th scope="col">Shared</th></tr></thead>
    <tbody id="registerRows"></tbody>
   </table>
  </div>
  <form class="add-person" id="addPerson">
   <input class="name-input" id="newName" aria-label="Add a missing participant" placeholder="Add a missing name…" maxlength="60" required>
   <button class="secondary small-button" type="submit">Add</button>
  </form>
  <div class="register-actions">
   <button class="secondary small-button" id="download">Download register</button>
  </div>
  <p>CSV includes names, attendance and sharing status. Download it before closing the page to keep your record.</p>
 </details>

 <div class="progress"><span id="bar"></span></div>
 <div class="caption"><span id="count"></span><span>stories shared</span></div>

 <details>
  <summary>Sound effects</summary>
  <div class="sound-row">
   <label for="sound">Story shared sound</label>
   <select id="sound">
    <option value="applause">Applause</option>
    <option value="chime">Celebration chime</option>
    <option value="off">Off</option>
   </select>
  </div>
  <button class="secondary small-button" id="testSound">Preview sound</button>
  <p id="soundStatus"></p>
  <label class="upload">Or upload your own sound:
   <input id="soundFile" type="file" accept="audio/*">
  </label>
 </details>

 <details>
  <summary>Host notes</summary>
  <p>“Each card carries a different message about growth. Share what resonates and a work experience from this year that connects with it. There’s no right answer - the story is yours.”</p>
  <p>Let the person read their card first, then click <strong>Start sharing</strong> to begin their two minutes. The timer never advances the card automatically.</p>
  <p>Search, choose the next person and edit the register without leaving presentation mode.</p>
 </details>
 <button class="link" id="restart">Reset sharing progress</button>
</aside>
<main>
 <div class="stage" id="stage"></div>
 <section class="prompt" id="reflection" hidden>
  <div class="label">Your reflection</div>
  <p>What does this message mean to you, and what experience from your work this year connects with it?</p>
  <small>Take a moment to read. Your two minutes begin when the host clicks “Start sharing.”</small>
 </section>
 <div class="controls" id="controls"></div>
 <div class="status" id="status" role="status" aria-live="polite"></div>
</main>
</div>
<script>
const initial=[
["Brenda","Brenda Oneya","The small wins are big things.","A new skill. A fresh perspective. A moment when something clicks. There is so much growth worth celebrating."],
["Christine","Christine Mburu","Here’s to the breakthroughs.","The ideas that take shape, the lessons that stay, and the moments that open up new possibilities. Each one is cause for celebration."],
["Damiana","Damiana Mutuku","So much can grow from one experience.","One conversation, one challenge, one discovery. The ordinary moments often leave us with something extraordinary."],
["Diana","Diana Mukiri","A fresh perspective is a kind of growth.","Seeing a familiar challenge in a new way is a milestone of its own. Here’s to the discoveries that change how we think."],
["Jackline","Jackline Kamungu","Every lesson adds something.","An insight, a useful skill, a different way of seeing things. Growth has many forms, and each one deserves its moment."],
["Kelvin","Kelvin Mutula","The first time. The next time. The difference.","There is something special about seeing learning become experience. Here’s to the moments when a new skill starts to feel familiar."],
["Marion","Marion Chepngetich","More than a milestone.","Growth lives in the process too: the questions, the experiments, and the discoveries along the way. There is plenty to celebrate before the finish line."],
["Mercy","Mercy Agini","A little progress. A lasting difference.","Small improvements have a way of adding up. Here’s to the everyday moments that become meaningful change."],
["Monicah Ivy","Monicah Ivy Ndung’u","When learning comes to life.","An idea put into practice. A lesson that suddenly makes sense. Those moments of connection are worth celebrating."],
["Rhodah","Rhodah Makori","New possibilities. New reasons to celebrate.","Every fresh perspective expands what seems possible. Here’s to the discoveries that make the journey of growth so rewarding."],
["Ruth","Ruth Atieno","The moments that add up.","A useful lesson here. A small breakthrough there. Together, they tell a story of growth worth celebrating."],
["Sandra","Sandra Mukami","A good question can change so much.","It can spark an idea, start a conversation, or reveal a better way. Here’s to curiosity and everything that grows from it."],
["Sharon","Sharon Gathoni","Some wins stay with us.","The lesson that becomes a habit. The skill that becomes second nature. Here’s to growth that becomes part of everyday life."],
["Violet","Violet Nyaguthi","Growth has many ways to bloom.","In what we learn, what we notice, and what we bring to each new experience. There is more than one way to flourish."],
["Alice","Alice","Experience becomes wisdom.","The moments that teach us something have a way of staying with us. Here’s to the insights this year has added to the story."],
["Teammate","Teammate","Every story brings something new.","Different experiences. Different discoveries. A whole collection of moments worth celebrating. There is room for every story of growth."]
];
const palettes=[
["#173e32","#fff8e9","#e5bf79","#173e32","#658976","#9eb88c","#567664"],
["#f6dfd6","#602f29","#a84e3c","#fff8ef","#c57d64","#dfab8d","#cf9b88"],
["#513448","#fff2e8","#eeb392","#513448","#946681","#c599b4","#956f87"],
["#e1e9d8","#294329","#58773d","#fff9ef","#8da476","#b2c799","#9bad87"],
["#963f35","#fff6e9","#f1c297","#60271f","#ca8061","#e5a581","#bd7863"],
["#eaddcc","#473c2e","#8c663c","#fff8ec","#ae976b","#c8b185","#baa27d"],
["#1f5555","#f4f5e5","#e7bf8d","#254442","#5f9390","#9bbdb0","#5d8e88"],
["#efd6db","#612d40","#a84e70","#fff5ef","#bd7d92","#dba4b4","#c88c9e"],
["#674765","#fff2e8","#e6c18c","#493146","#a87e9e","#c8a3b9","#a17b9c"],
["#f3e6c9","#59452d","#9a7135","#fff9ef","#baa275","#d5c29b","#c6ad7b"],
["#3b4b31","#fff7e6","#d9bd84","#35402c","#7e9468","#afbb8c","#82916c"],
["#e1ece6","#254b42","#39776a","#fff8ed","#7eab9c","#accbb8","#94b9a4"],
["#a15c43","#fff6e6","#f2d09a","#603a29","#cc9671","#e3b591","#c99578"],
["#e8def0","#523360","#936299","#fff8ef","#b28bb5","#cdb3cf","#ba9cc1"],
["#3c3a48","#fff3e6","#e6b9a3","#38313b","#8c7b94","#b6a0b6","#8e7d95"],
["#f1c9b6","#623a2b","#9e4f35","#fff5e7","#c98160","#e2a284","#c98d72"]
];
let team=initial.map((p,i)=>({id:i,name:p[0],full:p[1],title:p[2],message:p[3],palette:i,present:i!==15,shared:false,later:false}));
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
let current=null,view="home",tick=null,remaining=120,deadline=0,clockStarted=false;
let undo=null,statusText="",resetDeadline=0,audioContext=null,customURL=null,customAudio=null;
const active=()=>team.filter(p=>p.present);
const get=id=>team.find(p=>p.id===id);
function button(text,cls,fn){const b=document.createElement("button");b.type="button";b.textContent=text;b.className=cls;b.onclick=fn;return b}
function stop(){clearInterval(tick);tick=null}
function resetClock(){stop();remaining=120;clockStarted=false}
function clock(){return Math.floor(remaining/60)+":"+String(remaining%60).padStart(2,"0")}
function paint(el,p){["bg","fg","accent","accentInk","leaf1","leaf2","line"].forEach((k,n)=>el.style.setProperty("--"+k,palettes[p.palette%palettes.length][n]))}
function snapshot(){return team.map(p=>({id:p.id,present:p.present,shared:p.shared,later:p.later}))}
function remember(label){undo={state:snapshot(),label}}
function renderStatus(){
 $("status").replaceChildren();
 const t=document.createElement("span");t.textContent=statusText;$("status").append(t);
 if(undo)$("status").append(button("Undo last change","undo",()=>{
  const previous=undo;undo=null;
  previous.state.forEach(s=>{const p=get(s.id);if(p)Object.assign(p,s)});
  if(current!==null&&!get(current)?.present){current=null;view="home";resetClock()}
  statusText="Last change undone.";render();
 }));
}
function say(text){statusText=text;renderStatus()}
function setPresent(id,value){
 const p=get(id);remember("attendance");
 p.present=value;
 if(!value){p.shared=false;p.later=false}
 if(current===id&&!value){current=null;view="home";resetClock()}
 if(view==="finish"&&active().some(x=>!x.shared))view="home";
 statusText=value?p.name+" marked present.":p.name+" marked absent.";
 render();
}
function setShared(id,value,withSound=false){
 const p=get(id);remember("sharing progress");
 p.shared=value;if(value){p.present=true;p.later=false}
 if(view==="finish"&&!value)view="home";
 statusText=p.name+(value?" marked as shared.":" marked as not yet shared.");
 if(withSound&&value)playSound();
 render();
}
function select(id){
 const p=get(id);if(!p||!p.present)return;
 current=id;view="cover";resetClock();statusText="";render();
}
function home(focus=false){
 current=null;view="home";resetClock();$("search").value="";statusText="";render();
 if(focus)$("search").focus();
}
function searchResults(){
 const q=$("search").value.trim().toLowerCase();$("results").replaceChildren();
 if(!q)return;
 const matches=active().filter(p=>p.full.toLowerCase().includes(q));
 matches.forEach(p=>{
  const b=button("","person",()=>{$("search").value="";select(p.id)});
  const n=document.createElement("span"),d=document.createElement("i"),s=document.createElement("small");
  d.className="dot";d.style.background=palettes[p.palette%palettes.length][0];
  n.append(d,document.createTextNode(p.name));
  s.textContent=p.shared?"Shared":p.later?"Return later":"Reveal";
  b.append(n,s);$("results").append(b);
 });
 if(!matches.length){
  const e=document.createElement("p");e.className="empty";
  e.textContent="No present participant matches. Open “Who’s here?” to confirm attendance or add a name.";
  $("results").append(e);
 }
}
function renderRegister(){
 $("registerRows").replaceChildren();
 team.forEach(p=>{
  const tr=document.createElement("tr"),name=document.createElement("td"),presentCell=document.createElement("td"),sharedCell=document.createElement("td");
  name.textContent=p.full;
  if(p.id===15){const note=document.createElement("small");note.textContent="Generic card";name.append(note)}
  const presentBox=document.createElement("input");
  presentBox.type="checkbox";presentBox.checked=p.present;presentBox.setAttribute("aria-label",p.full+": present");
  presentBox.onchange=()=>setPresent(p.id,presentBox.checked);
  const sharedBox=document.createElement("input");
  sharedBox.type="checkbox";sharedBox.checked=p.shared;sharedBox.disabled=!p.present;sharedBox.setAttribute("aria-label",p.full+": shared");
  sharedBox.onchange=()=>setShared(p.id,sharedBox.checked);
  presentCell.append(presentBox);sharedCell.append(sharedBox);tr.append(name,presentCell,sharedCell);$("registerRows").append(tr);
 });
}
function updateProgress(){
 const people=active(),done=people.filter(p=>p.shared).length;
 $("count").textContent=done+" / "+people.length;
 $("headerCount").textContent=people.length+" present · "+done+" shared";
 $("bar").style.width=(people.length?100*done/people.length:0)+"%";
 $("surprise").disabled=!people.some(p=>!p.shared);
}
function surprise(){
 let candidates=active().filter(p=>!p.shared&&!p.later);
 if(!candidates.length)candidates=active().filter(p=>!p.shared);
 if(candidates.length){$("search").value="";select(candidates[Math.floor(Math.random()*candidates.length)].id)}
}
function done(){
 const p=get(current);remember("sharing progress");
 p.shared=true;p.later=false;resetClock();playSound();
 current=null;$("search").value="";
 view=active().every(x=>x.shared)?"finish":"home";
 statusText=p.name+"’s story marked as shared.";render();
}
function pass(){
 const p=get(current);p.later=true;
 home();say("We’ll come back to "+p.name+".");
}
function updateTimer(){
 if($("clock"))$("clock").textContent=clock();
 if($("timerToggle"))$("timerToggle").textContent=tick?"Pause":remaining===0?"Start again":clockStarted?"Resume":"Start sharing";
 if($("timerBox"))$("timerBox").classList.toggle("ended",remaining===0);
}
function toggleTimer(){
 if(tick){
  remaining=Math.max(0,Math.ceil((deadline-Date.now())/1000));
  stop();updateTimer();return;
 }
 if(remaining===0)remaining=120;
 clockStarted=true;deadline=Date.now()+remaining*1000;
 tick=setInterval(()=>{
  remaining=Math.max(0,Math.ceil((deadline-Date.now())/1000));
  if(!remaining){stop();say("Two minutes. Wrap up whenever you’re ready.")}
  updateTimer();
 },200);
 updateTimer();
}
async function playSound(){
 const mode=$("sound").value;
 if(mode==="off")return;
 try{
  if(mode==="custom"&&customURL){
   if(customAudio){customAudio.pause();customAudio.currentTime=0}
   customAudio=new Audio(customURL);customAudio.volume=.65;await customAudio.play();return;
  }
  const AC=window.AudioContext||window.webkitAudioContext;
  if(!AC)throw new Error("Audio unavailable");
  audioContext=audioContext||new AC();await audioContext.resume();
  const ctx=audioContext,start=ctx.currentTime;
  if(mode==="chime"){
   [523.25,659.25,783.99,1046.5].forEach((freq,i)=>{
    const osc=ctx.createOscillator(),gain=ctx.createGain();
    osc.type="sine";osc.frequency.value=freq;
    const at=start+i*.12;
    gain.gain.setValueAtTime(0,at);gain.gain.linearRampToValueAtTime(.11,at+.015);gain.gain.exponentialRampToValueAtTime(.001,at+.7);
    osc.connect(gain);gain.connect(ctx.destination);osc.start(at);osc.stop(at+.75);
   });
  }else{
   const duration=1.9,buffer=ctx.createBuffer(1,Math.ceil(ctx.sampleRate*duration),ctx.sampleRate),data=buffer.getChannelData(0);
   for(let i=0;i<data.length;i++)data[i]=Math.random()*2-1;
   for(let j=0;j<38;j++){
    const source=ctx.createBufferSource(),filter=ctx.createBiquadFilter(),gain=ctx.createGain();
    source.buffer=buffer;filter.type="bandpass";filter.frequency.value=850+Math.random()*1400;filter.Q.value=.6;
    const at=start+.03+j*.039+Math.random()*.035,life=.07+Math.random()*.1;
    gain.gain.setValueAtTime(.001,at);
    gain.gain.linearRampToValueAtTime(.11+Math.random()*.07,at+.006);
    gain.gain.exponentialRampToValueAtTime(.001,at+life);
    source.connect(filter);filter.connect(gain);gain.connect(ctx.destination);
    source.start(at,Math.random(),life);source.stop(at+life);
   }
  }
  $("soundStatus").textContent="";
 }catch(e){$("soundStatus").textContent="Sound couldn’t play. Try Preview sound or choose another audio file."}
}
const leaf=`<svg viewBox="0 0 155 190" fill="none" aria-hidden="true">
<path d="M14 193C38 144 41 84 112 17M27 162C67 146 91 130 127 88" stroke="var(--leaf2)" stroke-width="2"/>
<path d="M40 136C1 124 8 88 16 83C44 95 49 113 40 136Z" fill="var(--leaf1)"/>
<path d="M47 119C47 81 83 65 96 68C93 99 72 113 47 119Z" fill="var(--leaf2)"/>
<path d="M68 78C39 71 44 42 50 32C72 46 78 61 68 78Z" fill="var(--leaf1)"/>
<path d="M83 53C83 24 105 9 123 7C117 35 103 50 83 53Z" fill="var(--leaf2)"/>
<path d="M31 165C36 133 65 123 78 127C72 149 55 162 31 165Z" fill="var(--leaf2)"/>
<path d="M76 134C77 108 98 95 110 97C108 119 94 132 76 134Z" fill="var(--leaf1)"/>
<path d="M100 113C103 90 124 73 139 76C130 99 118 109 100 113Z" fill="var(--leaf2)"/>
<path d="M60 101C58 88 56 79 52 73" stroke="var(--accent)"/>
<ellipse cx="52" cy="71" rx="4" ry="7" fill="var(--accent)"/></svg>`;
function render(){
 searchResults();renderRegister();updateProgress();
 const stage=$("stage"),controls=$("controls");stage.replaceChildren();controls.replaceChildren();$("reflection").hidden=true;
 if(view==="home"){
  const w=document.createElement("section");w.className="welcome";
  w.innerHTML=`<div class="sprout" aria-hidden="true">❧</div><div class="eyebrow">${active().some(p=>p.shared)?"The next story awaits":"Your reflection moment"}</div>
  <h1>Your growth.<br>Your story.</h1>
  <p>A lesson that stayed. A breakthrough that mattered.<br>A small win worth remembering.</p>
  <div class="steps"><span><b>01</b> Find a name</span><span><b>02</b> Reveal the card</span><span><b>03</b> Share a story</span></div>
  <div class="palette" aria-hidden="true">${["#173e32","#c57d64","#674765","#8da476","#1f5555","#bd7d92","#b39a5e","#a15c43"].map(c=>`<i style="background:${c}"></i>`).join("")}</div>`;
  stage.append(w);
  const b=button("Search the next person","primary",()=>{$("search").focus();$("search").scrollIntoView({block:"nearest",behavior:"smooth"})});
  controls.append(b);
  if(active().length&&active().every(p=>p.shared))controls.append(button("Closing reflection","secondary",()=>{view="finish";render()}));
 }else if(view==="finish"){
  const w=document.createElement("section");w.className="finish";
  w.innerHTML=`<div class="eyebrow">Every story adds something</div><h2>Look at all that growth.</h2><p>The lessons, the discoveries, the everyday wins.<br>Thank you for sharing the moments behind them.</p><p><strong>One final thought:</strong><br>What is one thing you heard today that you’ll take with you?</p>`;
  stage.append(w);
  controls.append(button("Revisit the cards","secondary",()=>home(true)),button("Download register","primary",downloadRegister));
 }else{
  const p=get(current);
  if(!p||!p.present){home();return}
  if(view==="cover"){
   const w=document.createElement("section");w.className="cover";paint(w,p);
   w.innerHTML=`<div class="eyebrow">A moment for</div><h2>${esc(p.name)}</h2><p>Your reflection card is ready.</p>`;
   w.append(button("Reveal the card","reveal",()=>{view="card";render()}));stage.append(w);
   controls.append(button("Choose another person","secondary",()=>home(true)));
  }else{
   const w=document.createElement("article");w.className="card";paint(w,p);
   w.setAttribute("aria-label",p.name+"’s reflection card");
   w.innerHTML=`<div class="leaf left">${leaf}</div><div class="leaf right">${leaf}</div><div class="content"><div class="line"></div><div class="name">${esc(p.name)},</div><h2>${esc(p.title)}</h2><p class="message">${esc(p.message)}</p><div class="line bottomline"></div></div>`;
   stage.append(w);$("reflection").hidden=false;
   if(!p.shared){
    controls.append(button("Story shared ✓","primary",done),button("Come back later","secondary",pass));
   }else{
    controls.append(button("Mark as not shared","secondary",()=>setShared(p.id,false)));
   }
   controls.append(button("Next person","secondary",()=>home(true)));
   const timer=document.createElement("div");timer.className="timer";timer.id="timerBox";
   timer.innerHTML=`<span class="timer-label">Sharing time<br>2 minutes</span><output id="clock" aria-label="Sharing time remaining">${clock()}</output>`;
   const toggle=button("Start sharing","",toggleTimer);toggle.id="timerToggle";
   timer.append(toggle,button("Reset","",()=>{resetClock();updateTimer()}));controls.append(timer);updateTimer();
  }
 }
 renderStatus();
}
function downloadRegister(){
 const cell=value=>{
  let text=String(value);
  if(/^[=+\-@\t\r]/.test(text))text="'"+text;
  return '"'+text.replace(/"/g,'""')+'"';
 };
 const rows=[["Name","Present","Shared"],...team.map(p=>[p.full,p.present?"Yes":"No",p.shared?"Yes":"No"])];
 const csv="\uFEFF"+rows.map(row=>row.map(cell).join(",")).join("\r\n");
 const url=URL.createObjectURL(new Blob([csv],{type:"text/csv;charset=utf-8;"}));
 const a=document.createElement("a");a.href=url;a.download="your-growth-your-story-register.csv";document.body.append(a);a.click();a.remove();
 setTimeout(()=>URL.revokeObjectURL(url),30000);
 say("Register download requested.");
}
function exitPresentation(){
 document.body.classList.remove("present");$("presentButton").textContent="Present";
 if(document.fullscreenElement&&document.exitFullscreen)document.exitFullscreen().catch(()=>{});
}
$("presentButton").onclick=async()=>{
 if(document.body.classList.contains("present")){exitPresentation();return}
 document.body.classList.add("present");$("presentButton").textContent="Exit presentation";
 try{if(document.documentElement.requestFullscreen)await document.documentElement.requestFullscreen()}catch(e){}
};
document.addEventListener("fullscreenchange",()=>{
 if(!document.fullscreenElement){document.body.classList.remove("present");$("presentButton").textContent="Present"}
});
document.addEventListener("keydown",e=>{if(e.key==="Escape")exitPresentation()});
$("search").oninput=searchResults;
$("search").onkeydown=e=>{
 if(e.key!=="Enter")return;
 const q=$("search").value.trim().toLowerCase();
 if(!q)return;
 const matches=active().filter(p=>p.full.toLowerCase().includes(q));
 const exact=matches.find(p=>p.name.toLowerCase()===q||p.full.toLowerCase()===q);
 if(exact||matches.length===1){e.preventDefault();$("search").value="";select((exact||matches[0]).id)}
};
$("surprise").onclick=surprise;
$("download").onclick=downloadRegister;
$("testSound").onclick=playSound;
$("soundFile").onchange=()=>{
 const file=$("soundFile").files[0];if(!file)return;
 if(file.type&&!file.type.startsWith("audio/")){$("soundStatus").textContent="Choose an audio file.";return}
 if(customAudio){customAudio.pause();customAudio=null}
 if(customURL)URL.revokeObjectURL(customURL);
 customURL=URL.createObjectURL(file);
 if(!$("sound").querySelector('option[value="custom"]')){
  const o=document.createElement("option");o.value="custom";o.textContent="Uploaded sound";$("sound").append(o);
 }
 $("sound").value="custom";$("soundStatus").textContent="Ready: "+file.name;
};
$("addPerson").onsubmit=e=>{
 e.preventDefault();
 const name=$("newName").value.trim();if(!name)return;
 const existing=team.find(p=>p.full.toLowerCase()===name.toLowerCase()||p.name.toLowerCase()===name.toLowerCase());
 if(existing){
  if(!existing.present)setPresent(existing.id,true);
  say(name+" is already on the register.");$("newName").value="";return;
 }
 const template=team[15];
 const id=Math.max(...team.map(p=>p.id))+1;
 team.push({id,name,full:name,title:template.title,message:template.message,palette:team.length%palettes.length,present:true,shared:false,later:false});
 $("newName").value="";statusText=name+" added and marked present.";render();
};
$("restart").onclick=()=>{
 if(Date.now()>resetDeadline){
  resetDeadline=Date.now()+5000;$("restart").textContent="Click again to reset shared stories";
  setTimeout(()=>{if(Date.now()>=resetDeadline)$("restart").textContent="Reset sharing progress"},5100);return;
 }
 remember("sharing progress");team.forEach(p=>{p.shared=false;p.later=false});
 resetDeadline=0;$("restart").textContent="Reset sharing progress";home();say("Sharing progress reset. Attendance and added names kept.");
};
render();
</script>
</body>
</html>
