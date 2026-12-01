<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Your Growth, Your Story</title>
<style>
*{box-sizing:border-box}
:root{--green:#244737;--paper:#f7f5ee;--muted:#6d786d}
body{margin:0;background:var(--paper);font-family:Arial,sans-serif;color:var(--green)}
button,input,select{font:inherit}
button{cursor:pointer}
button:focus-visible,input:focus-visible,summary:focus-visible{outline:3px solid #b88d55;outline-offset:4px}
button:disabled{opacity:.4;cursor:default}
header{display:flex;align-items:center;justify-content:space-between;gap:15px;padding:22px 32px;border-bottom:1px solid #dce0d4}
.brand{font-family:Georgia,serif;font-size:24px}
.brand small{display:block;font:9px Arial;letter-spacing:2.5px;color:var(--muted);margin-top:7px}
.layout{display:grid;grid-template-columns:280px 1fr;min-height:calc(100vh - 84px)}
aside{padding:27px 21px;border-right:1px solid #dce0d4}
.label{font-size:10px;letter-spacing:1.8px;text-transform:uppercase;font-weight:bold;color:var(--muted)}
input[type=search]{width:100%;padding:13px;margin:13px 0 14px;border:1px solid #cbd3c2;border-radius:8px;background:#fffef9;color:var(--green)}
.roster{display:grid;gap:4px;max-height:43vh;overflow:auto;padding:3px}
.person{display:flex;justify-content:space-between;gap:8px;align-items:center;border:0;background:transparent;border-radius:7px;padding:11px;text-align:left;color:var(--green)}
.person:hover{background:#e9ecdf}
.person.selected{background:var(--green);color:#fff8e9}
.person small{font-size:10px;opacity:.8}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:9px;box-shadow:0 0 0 2px #ffffff80}
.primary,.secondary{padding:12px 18px;border-radius:7px;border:1px solid #bdc9b6}
.primary{background:var(--green);border-color:var(--green);color:#fffbed;font-weight:bold}
.primary:hover{background:#36634b}
.secondary{background:transparent;color:var(--green)}
.secondary:hover{background:#e6ebdd}
.wide{width:100%;margin-top:16px}
.progress{height:5px;background:#e0e6d9;margin:23px 0 9px;border-radius:9px;overflow:hidden}
.progress span{display:block;height:100%;background:#789264;transition:width .3s}
.caption{font-size:11px;color:var(--muted);display:flex;justify-content:space-between}
details{font-size:12px;margin-top:22px;color:var(--muted)}
summary{cursor:pointer;padding:6px 0}
details p{font-size:12px;line-height:1.7}
.attendees{display:grid;gap:11px;margin-top:14px}
.attendees label{display:flex;align-items:center;gap:8px}
input[type=checkbox]{accent-color:var(--green)}
.link{background:none;border:0;text-decoration:underline;color:var(--muted);padding:10px 0;font-size:11px;margin-top:15px}
main{min-width:0;padding:27px 35px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:19px}
.stage{width:100%;max-width:850px;min-height:440px;display:grid;place-items:center}
.welcome{text-align:center;padding:30px 10px;max-width:620px}
.sprout{font-size:65px;line-height:1;color:#698361;margin-bottom:26px}
.eyebrow{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:#9a7c47;font-weight:bold}
h1{font:normal clamp(44px,6vw,73px)/1.06 Georgia,serif;letter-spacing:-2px;margin:22px 0}
.welcome p{font-size:15px;line-height:1.9;color:var(--muted)}
.steps{display:flex;gap:22px;justify-content:center;margin-top:30px;font-size:11px;color:var(--muted)}
.steps b{color:#a27f4a;margin-right:5px}
.palette{display:flex;gap:9px;justify-content:center;margin-top:28px}
.palette i{width:12px;height:12px;border-radius:50%}
.cover,.card{width:100%;position:relative;overflow:hidden;background:var(--bg);color:var(--fg);border:1px solid var(--line);min-height:455px}
.cover{border-radius:12px;text-align:center;padding:65px 30px;display:flex;align-items:center;justify-content:center;flex-direction:column}
.cover .eyebrow{color:var(--accent)}
.cover h2{font:normal clamp(45px,6vw,70px) Georgia,serif;margin:24px 0 10px}
.cover p{font-size:14px;opacity:.85}
.cover:after{content:"";position:absolute;width:280px;height:280px;border:1px solid var(--line);border-radius:50%;bottom:-200px;right:-70px;box-shadow:0 0 0 40px #ffffff08,0 0 0 80px #ffffff05;pointer-events:none}
.reveal{background:var(--accent);color:var(--accentInk);border:0;border-radius:7px;padding:15px 27px;font-weight:bold;margin-top:22px;position:relative;z-index:1}
.card{padding:40px 65px 100px;text-align:center;box-shadow:0 14px 40px #243c3015;animation:reveal .6s ease}
.card:before{content:"";position:absolute;inset:11px;border:1px solid var(--line);pointer-events:none}
.card .content{position:relative;z-index:1}
.line{height:2px;width:46px;margin:0 auto 22px;background:var(--accent)}
.name{font:normal 27px Georgia,serif;margin-bottom:20px}
.card h2{font:bold clamp(32px,4.4vw,53px)/1.13 Georgia,serif;letter-spacing:-1px;text-wrap:balance;margin:0 auto 24px;max-width:630px}
.message{font:normal clamp(18px,2.1vw,23px)/1.6 Georgia,serif;margin:0 auto;max-width:570px}
.card .bottomline{margin:27px auto 0}
.leaf{position:absolute;bottom:-8px;width:150px;height:180px;opacity:.8;pointer-events:none}
.leaf.left{left:-10px}
.leaf.right{right:-10px;transform:scaleX(-1)}
.prompt{width:100%;max-width:850px;border-left:3px solid #a68549;background:#ecefe3;padding:14px 22px}
.prompt p{font:normal 21px/1.45 Georgia,serif;margin:8px 0 6px}
.prompt small{font-size:11px;color:var(--muted)}
.controls{display:flex;align-items:center;justify-content:center;gap:10px;flex-wrap:wrap}
.timer{display:flex;align-items:center;gap:10px;border-left:1px solid #ccd5c3;padding-left:17px;margin-left:4px;font-size:11px;color:var(--muted)}
.timer output{font-size:20px;min-width:45px;font-variant-numeric:tabular-nums;color:var(--green)}
.timer button{background:none;border:0;text-decoration:underline;color:var(--green);font-size:11px;padding:8px 0}
.status{min-height:17px;text-align:center;font-size:12px;color:var(--muted)}
.empty{font-size:12px;line-height:1.7;padding:8px;color:var(--muted)}
.finish{text-align:center;max-width:600px;padding:30px}
.finish h2{font:normal 53px/1.1 Georgia,serif}
.finish p{line-height:1.8;color:var(--muted)}
.presentation-back{display:none}
body.present aside{display:none}
body.present .layout{grid-template-columns:1fr}
body.present main{min-height:calc(100vh - 84px)}
body.present .presentation-back{display:block}
@keyframes reveal{from{opacity:0;transform:translateY(13px)}to{opacity:1;transform:translateY(0)}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@media(max-width:760px){
header{padding:18px}.brand{font-size:20px}.brand small{font-size:8px}
.layout{grid-template-columns:1fr}aside{border-right:0;border-bottom:1px solid #dce0d4;padding:20px}
.roster{grid-template-columns:1fr 1fr;max-height:165px}
main{padding:22px 15px}.stage{min-height:350px}.card{padding:35px 28px 95px}
.card h2{font-size:35px}.message{font-size:19px}.leaf{width:110px;height:135px;opacity:.5}
.timer{border:0;margin:0;padding:0}.steps{gap:12px}
}
</style>
</head>
<body>
<header>
 <div class="brand">Your Growth, Your Story<small>A MOMENT TO CELEBRATE</small></div>
 <button class="secondary" id="presentButton">Present</button>
</header>
<div class="layout">
<aside>
 <label class="label" for="search">Find your next storyteller</label>
 <input id="search" type="search" placeholder="Search a name…" autocomplete="off">
 <nav class="roster" id="roster" aria-label="Participants"></nav>
 <button class="primary wide" id="surprise">Surprise me</button>
 <div class="progress"><span id="bar"></span></div>
 <div class="caption"><span id="count"></span><span>stories shared</span></div>
 <details>
  <summary>Who’s here? · Edit participants</summary>
  <p>Uncheck anyone who isn’t attending. Teammate is the reusable card for anyone missing from the list.</p>
  <div class="attendees" id="attendees"></div>
 </details>
 <details>
  <summary>Host notes</summary>
  <p>“Each card carries a different message about growth. Share what resonates and a work experience from this year that connects with it. There’s no right answer - the story is yours.”</p>
  <p>Allow 60-90 seconds per person. Anyone can pass and return later. The timer is optional.</p>
 </details>
 <button class="link" id="restart">Restart activity</button>
</aside>
<main>
 <div class="stage" id="stage"></div>
 <section class="prompt" id="reflection" hidden>
  <div class="label">Your reflection</div>
  <p>What does this message mean to you, and what experience from your work this year connects with it?</p>
  <small>One moment, one lesson, or one win. Share whatever resonates.</small>
 </section>
 <div class="controls" id="controls"></div>
 <div class="status" id="status" role="status" aria-live="polite"></div>
</main>
</div>
<script>
const team=[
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
const $=id=>document.getElementById(id),present=new Set(team.map((_,i)=>i)),shared=new Set(),later=new Set();
let current=null,view="home",remaining=90,tick=null,resetDeadline=0;
const leaf=`<svg viewBox="0 0 155 190" fill="none" aria-hidden="true">
<path d="M14 193C38 144 41 84 112 17M27 162C67 146 91 130 127 88" stroke="var(--leaf2)" stroke-width="2"/>
<path d="M40 136C1 124 8 88 16 83C44 95 49 113 40 136Z" fill="var(--leaf1)"/>
<path d="M47 119C47 81 83 65 96 68C93 99 72 113 47 119Z" fill="var(--leaf2)"/>
<path d="M68 78C39 71 44 42 50 32C72 46 78 61 68 78Z" fill="var(--leaf1)"/>
<path d="M83 53C83 24 105 9 123 7C117 35 103 50 83 53Z" fill="var(--leaf2)"/>
<path d="M31 165C36 133 65 123 78 127C72 149 55 162 31 165Z" fill="var(--leaf2)"/>
<path d="M76 134C77 108 98 95 110 97C108 119 94 132 76 134Z" fill="var(--leaf1)"/>
<path d="M100 113C103 90 124 73 139 76C130 99 118 109 100 113Z" fill="var(--leaf2)"/>
<path d="M19 188C9 166 1 160 0 146M60 101C58 88 56 79 52 73" stroke="var(--accent)"/>
<ellipse cx="52" cy="71" rx="4" ry="7" fill="var(--accent)"/></svg>`;
function makeButton(text,cls,fn){const b=document.createElement("button");b.textContent=text;b.className=cls;b.onclick=fn;return b}
function active(){return [...present].sort((a,b)=>a-b)}
function say(t){$("status").textContent=t}
function stop(){clearInterval(tick);tick=null}
function resetClock(){stop();remaining=90}
function clock(){return Math.floor(remaining/60)+":"+String(remaining%60).padStart(2,"0")}
function paint(el,i){["bg","fg","accent","accentInk","leaf1","leaf2","line"].forEach((k,n)=>el.style.setProperty("--"+k,palettes[i][n]))}
function select(i){if(!present.has(i))return;current=i;view="cover";resetClock();say("");render()}
function home(){current=null;view="home";resetClock();$("search").value="";say("");render()}
function list(){
 const q=$("search").value.trim().toLowerCase(),items=active().filter(i=>team[i][1].toLowerCase().includes(q));
 $("roster").replaceChildren();
 items.forEach(i=>{
  const b=makeButton("","person"+(current===i?" selected":""),()=>select(i));
  const n=document.createElement("span"),dot=document.createElement("i"),s=document.createElement("small");
  dot.className="dot";dot.style.background=palettes[i][0];
  n.append(dot,document.createTextNode(team[i][0]));
  s.textContent=shared.has(i)?"Shared":later.has(i)?"Return later":i===15?"Guest":"";
  b.setAttribute("aria-label",team[i][1]+(s.textContent?", "+s.textContent:""));
  b.append(n,s);$("roster").append(b);
 });
 if(!items.length){const e=document.createElement("p");e.className="empty";e.textContent=present.size?"No matching name. Try “Teammate” for someone missing from the list.":"Select participants under “Who’s here?”";$("roster").append(e)}
 const count=active().filter(i=>shared.has(i)).length;
 $("count").textContent=count+" / "+present.size;
 $("bar").style.width=(present.size?count/present.size*100:0)+"%";
 $("surprise").disabled=!active().some(i=>!shared.has(i));
}
function surprise(){
 let candidates=active().filter(i=>!shared.has(i)&&!later.has(i));
 if(!candidates.length)candidates=active().filter(i=>!shared.has(i));
 if(candidates.length){$("search").value="";select(candidates[Math.floor(Math.random()*candidates.length)])}
}
function done(){
 const name=team[current][0];shared.add(current);later.delete(current);resetClock();
 current=null;$("search").value="";
 view=active().every(i=>shared.has(i))?"finish":"home";render();say(name+"’s story marked as shared.");
}
function pass(){
 const name=team[current][0];later.add(current);home();say("We’ll come back to "+name+".");
}
function updateTimer(){
 if($("clock"))$("clock").textContent=clock();
 if($("timerToggle"))$("timerToggle").textContent=tick?"Pause":remaining===0?"Restart":"Start";
}
function toggleTimer(){
 if(tick){stop();updateTimer();return}
 if(!remaining)remaining=90;
 tick=setInterval(()=>{remaining--;if(remaining<=0){remaining=0;stop();say("90 seconds. Wrap up whenever you’re ready.")}updateTimer()},1000);
 updateTimer();
}
function render(){
 list();$("stage").replaceChildren();$("controls").replaceChildren();$("reflection").hidden=true;
 const stage=$("stage"),controls=$("controls");
 if(view==="home"){
  const w=document.createElement("section");w.className="welcome";
  w.innerHTML=`<div class="sprout" aria-hidden="true">❧</div><div class="eyebrow">${active().some(i=>shared.has(i))?"The next story awaits":"Your reflection moment"}</div>
  <h1>Your growth.<br>Your story.</h1>
  <p>A lesson that stayed. A breakthrough that mattered.<br>A small win worth remembering.</p>
  <div class="steps"><span><b>01</b> Find a name</span><span><b>02</b> Reveal the card</span><span><b>03</b> Share a story</span></div>
  <div class="palette" aria-hidden="true">${["#173e32","#c57d64","#674765","#8da476","#1f5555","#bd7d92","#b39a5e","#a15c43"].map(c=>`<i style="background:${c}"></i>`).join("")}</div>`;
  stage.append(w);
  const b=makeButton("Choose a storyteller","primary",surprise);b.disabled=!active().some(i=>!shared.has(i));controls.append(b);
  if(present.size&&active().every(i=>shared.has(i)))controls.append(makeButton("Closing reflection","secondary",()=>{view="finish";render()}));
 }else if(view==="finish"){
  const w=document.createElement("section");w.className="finish";
  w.innerHTML=`<div class="eyebrow">Every story adds something</div><h2>Look at all that growth.</h2><p>The lessons, the discoveries, the everyday wins.<br>Thank you for sharing the moments behind them.</p><p><strong>One final thought:</strong><br>What is one thing you heard today that you’ll take with you?</p>`;
  stage.append(w);controls.append(makeButton("Revisit the cards","secondary",home));
 }else if(current!==null){
  const [name,full,title,message]=team[current];
  if(view==="cover"){
   const w=document.createElement("section");w.className="cover";paint(w,current);
   w.innerHTML=`<div class="eyebrow">A moment for</div><h2>${name}</h2><p>Your reflection card is ready.</p>`;
   w.append(makeButton("Reveal the card","reveal",()=>{view="card";render()}));stage.append(w);
   controls.append(makeButton("Choose another name","secondary",home));
  }else{
   const w=document.createElement("article");w.className="card";paint(w,current);w.setAttribute("aria-label",name+"’s reflection card");
   w.innerHTML=`<div class="leaf left">${leaf}</div><div class="leaf right">${leaf}</div><div class="content"><div class="line"></div><div class="name">${name},</div><h2>${title}</h2><p class="message">${message}</p><div class="line bottomline"></div></div>`;
   stage.append(w);$("reflection").hidden=false;
   if(!shared.has(current))controls.append(makeButton("Story shared ✓","primary",done),makeButton("Come back later","secondary",pass));
   else controls.append(makeButton("Back to names","primary",home));
   if(current===15&&shared.has(15))controls.append(makeButton("Use for another teammate","secondary",()=>{shared.delete(15);later.delete(15);select(15)}));
   const timer=document.createElement("div");timer.className="timer";
   timer.innerHTML=`<span>Optional timer</span><output id="clock" aria-label="Time remaining">${clock()}</output>`;
   const b=makeButton(tick?"Pause":"Start","",toggleTimer);b.id="timerToggle";
   timer.append(b,makeButton("Reset","",()=>{resetClock();updateTimer()}));controls.append(timer);
  }
 }
 controls.append(makeButton("Choose a name","secondary presentation-back",()=>{exitPresentation();home();$("search").focus()}));
}
function attendance(){
 $("attendees").replaceChildren();
 team.forEach((p,i)=>{
  const l=document.createElement("label"),c=document.createElement("input");c.type="checkbox";c.checked=present.has(i);
  c.onchange=()=>{
   c.checked?present.add(i):present.delete(i);
   if(current!==null&&!present.has(current))home();
   else{if(view==="finish"&&active().some(j=>!shared.has(j)))view="home";render()}
  };
  l.append(c,document.createTextNode(p[1]));$("attendees").append(l);
 });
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
document.addEventListener("fullscreenchange",()=>{if(!document.fullscreenElement){document.body.classList.remove("present");$("presentButton").textContent="Present"}});
document.addEventListener("keydown",e=>{if(e.key==="Escape")exitPresentation()});
$("search").oninput=list;
$("search").onkeydown=e=>{
 if(e.key!=="Enter")return;
 const q=$("search").value.trim().toLowerCase();
 const matches=active().filter(i=>team[i][1].toLowerCase().includes(q));
 const exact=matches.find(i=>team[i][0].toLowerCase()===q||team[i][1].toLowerCase()===q);
 if(exact!==undefined||matches.length===1){e.preventDefault();select(exact!==undefined?exact:matches[0])}
};
$("surprise").onclick=surprise;
$("restart").onclick=()=>{
 if(Date.now()>resetDeadline){
  resetDeadline=Date.now()+5000;$("restart").textContent="Click again to clear shared stories";
  setTimeout(()=>{if(Date.now()>=resetDeadline)$("restart").textContent="Restart activity"},5100);return;
 }
 shared.clear();later.clear();resetDeadline=0;$("restart").textContent="Restart activity";home();say("Activity restarted. Participant selections kept.");
};
attendance();render();
</script>
</body>
</html>
