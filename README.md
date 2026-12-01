
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101827">
<title>Kestrel OTC Simulator</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1220;color:#eef2f8;font-family:Arial,sans-serif;padding:16px}
main{max-width:650px;margin:auto}
header,.panel{background:#151f30;border:1px solid #29374c;border-radius:13px;padding:16px;margin-bottom:13px}
header{text-align:center}
h1{margin:0;color:#55d6a4;letter-spacing:3px}
.sub{font-size:11px;color:#f0b45b;margin-top:7px}
h2{font-size:14px;color:#55d6a4;margin:0 0 13px}
.stats{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.stat{background:#0d1727;padding:12px;border-radius:9px}
.stat small{display:block;color:#9aa9bd;font-size:11px}
.stat strong{display:block;font-size:21px;margin-top:5px}
.signal{text-align:center;padding:15px;background:#0d1727;border-radius:10px}
#signal{font-size:29px;font-weight:bold;color:#f0b45b}
#reason{font-size:12px;color:#aab8ca;margin-top:7px}
label{display:block;font-size:12px;color:#b8c5d6;margin:12px 0 5px}
input{width:100%;padding:12px;background:#0b1423;color:white;border:1px solid #40516a;border-radius:7px;font-size:16px}
button{width:100%;padding:13px;border:0;border-radius:8px;background:#278b70;color:white;font-weight:bold;font-size:14px;margin-top:12px}
button.secondary{background:#34435a}
button.danger{background:#8b3b48}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.check{display:flex;align-items:center;gap:9px}
.check input{width:auto}
.check label{margin:0}
table{width:100%;border-collapse:collapse;font-size:11px}
td,th{padding:9px 4px;text-align:left;border-bottom:1px solid #2c394b}
th{color:#9eb0c6}
.good{color:#55d6a4}
.bad{color:#ff7777}
.muted{color:#98a8bc;font-size:12px;line-height:1.5}
</style>
</head>
<body>
<main>
<header>
<h1>KESTREL OTC</h1>
<div class="sub">SIMULATION ONLY — NO BROKER CONNECTION</div>
</header>

<section class="panel">
<h2>DEMO ACCOUNT</h2>
<div class="stats">
<div class="stat"><small>Demo balance</small><strong id="balance">£1,000.00</strong></div>
<div class="stat"><small>Net profit/loss</small><strong id="pnl">£0.00</strong></div>
<div class="stat"><small>Win rate</small><strong id="winrate">—</strong></div>
<div class="stat"><small>Virtual trades</small><strong id="trades">0</strong></div>
<div class="stat"><small>Recorded candles</small><strong id="count">10</strong></div>
<div class="stat"><small>Latest score</small><strong id="score">0/100</strong></div>
</div>
</section>

<section class="panel">
<h2>ORIGINAL STRATEGY — OHLC ADAPTATION</h2>
<div class="signal">
<div id="signal">WAIT</div>
<div id="reason">Preparing analysis</div>
</div>
<div class="grid">
<div>
<label>Signal threshold</label>
<input id="threshold" type="number" value="88" min="1" max="100">
</div>
<div>
<label>Virtual stake (£)</label>
<input id="stake" type="number" value="10" min="1" step="1">
</div>
<div>
<label>Demo payout (%)</label>
<input id="payout" type="number" value="85" min="1" max="100">
</div>
<div>
<label>Auto candle speed</label>
<select id="speed" style="width:100%;padding:12px;background:#0b1423;color:white;border:1px solid #40516a;border-radius:7px">
<option value="3000">3 seconds</option>
<option value="5000">5 seconds</option>
<option value="10000">10 seconds</option>
</select>
</div>
</div>
<div class="check">
<input id="auto" type="checkbox">
<label for="auto">Auto Simulation — generate fictional candles</label>
</div>
<button id="toggle">START AUTO SIMULATION</button>
<button class="secondary" id="addDemo">ADD ONE DEMO CANDLE</button>
</section>

<section class="panel">
<h2>ENTER ONE-MINUTE CANDLE</h2>
<div class="grid">
<div><label>Open</label><input id="open" type="number" step="any" placeholder="1.1000"></div>
<div><label>High</label><input id="high" type="number" step="any" placeholder="1.1020"></div>
<div><label>Low</label><input id="low" type="number" step="any" placeholder="1.0990"></div>
<div><label>Close</label><input id="close" type="number" step="any" placeholder="1.1015"></div>
</div>
<button id="add">ADD CANDLE AND ANALYSE</button>
<p class="muted">Enter consecutive OHLC candles from one market. A signal on one candle is entered at the next candle's open and settled at that candle's close.</p>
</section>

<section class="panel">
<h2>VIRTUAL POSITION</h2>
<div id="position" class="muted">No open position</div>
<h2 style="margin-top:18px">TRADE HISTORY</h2>
<div style="overflow-x:auto">
<table>
<thead><tr><th>Side</th><th>Entry</th><th>Exit</th><th>Result</th><th>P/L</th></tr></thead>
<tbody id="history"><tr><td colspan="5">No trades yet</td></tr></tbody>
</table>
</div>
</section>

<section class="panel">
<h2>STRATEGY NOTES</h2>
<p class="muted">This is an OHLC adaptation of your supplied scanner. It retains its momentum, structure, support/resistance, candle body, wick and exhaustion checks. The original chart-pixel reader is not used. Automatic candles are fictional test data, not live market prices.</p>
<button class="danger" id="reset">RESET DEMO</button>
</section>
</main>

<script>
const $=id=>document.getElementById(id);
let candles=[],history=[],balance=1000,pending=null,timer=null,lastSignal="WAIT";

function makeCandle(prev,move){
 const o=prev;
 const c=o+move;
 const spread=Math.max(0.00015,Math.abs(move)*0.8+Math.random()*0.0003);
 return {open:o,high:Math.max(o,c)+spread*Math.random(),low:Math.min(o,c)-spread*Math.random(),close:c};
}
function seed(){
 candles=[];
 let p=1.1000;
 for(let i=0;i<10;i++){
  let move=(Math.random()-.49)*.0010;
  let c=makeCandle(p,move);
  candles.push(c);p=c.close;
 }
}
function fmt(n){return Number(n).toFixed(5)}
function money(n){return "£"+n.toFixed(2)}
function analyse(){
 if(candles.length<9)return {sig:"WAIT",score:0,why:"NEED AT LEAST 9 CANDLES"};
 const a=candles;
 const k1=a.at(-7),k2=a.at(-6),k3=a.at(-5);
 const b1=a.at(-4),b2=a.at(-3),b3=a.at(-2),b4=a.at(-1);
 const bull=c=>c.close>=c.open;
 const ranges=a.map(c=>c.high-c.low);
 const avgVol=ranges.reduce((x,y)=>x+y,0)/ranges.length;
 const rng=b4.high-b4.low;
 const body=Math.abs(b4.close-b4.open);
 const bodyRatio=rng>0?body/rng:0;
 const wickTotal=Math.max(0,rng-body);
 const threshold=Math.max(1,Math.min(100,Number($("threshold").value)||88));
 if(avgVol<=0)return {sig:"WAIT",score:0,why:"NO VOLATILITY"};
 if(rng>avgVol*1.9)return {sig:"WAIT",score:30,why:"SPIKE EXHAUSTION"};
 const zone=a.slice(-14,-1);
 const zRes=Math.max(...zone.map(c=>c.high));
 const zSup=Math.min(...zone.map(c=>c.low));
 const s3=(b4.high+b3.high+b2.high)/3;
 const s7=(s3*3+b1.high+k3.high+k2.high+k1.high)/7;
 const p3=(b3.high+b2.high+b1.high)/3;
 const p7=(p3*3+k3.high+k2.high+k1.high+a.at(-8).high)/7;
 const momU=s3>s7&&(s3-s7)>=(p3-p7)-0.00001;
 const momD=s3<s7&&(s7-s3)>=(p7-p3)-0.00001;
 const structU=b4.high>b1.high&&b4.low>=Math.min(b1.low,b2.low,b3.low)-avgVol*.08;
 const structD=b4.low<b1.low&&b4.high<=Math.max(b1.high,b2.high,b3.high)+avgVol*.08;
 const supHold=b4.low<=zSup+avgVol*.8&&b4.low>=zSup-avgVol*.08;
 const resHold=b4.high>=zRes-avgVol*.8&&b4.high<=zRes+avgVol*.08;
 const roomU=zRes-b4.high>rng*.3;
 const roomD=b4.low-zSup>rng*.3;
 const exhU=bull(k3)&&bull(b1)&&bull(b2)&&bull(b3);
 const exhD=!bull(k3)&&!bull(b1)&&!bull(b2)&&!bull(b3);
 let sig="WAIT",sc=0,why="NO SETUP";
 if(bull(b4)&&!exhU){
  const pBody=bodyRatio>=.45?15:0;
  const pWick=(wickTotal>=rng*.12&&bodyRatio>=.45&&(supHold||b4.low<b3.low))?15:(bodyRatio>=.6?12:0);
  const pSR=(supHold||roomU)?15:0;
  const pPrev=(!bull(b3)&&b4.high>b3.high)?10:(bull(b3)&&b4.high>b3.high?8:0);
  sc=(structU?15:5)+(momU?15:5)+pBody+pWick+pSR+pPrev+15;
  if(!pBody){why="WEAK BODY";sc=Math.min(sc,45)}
  else if(!pSR){why="AT RESISTANCE";sc=Math.min(sc,45)}
  else if(!pWick){why="NO WICK REJECTION";sc=Math.min(sc,60)}
  else if(sc>=threshold){sig="BUY";why=supHold?"SUPPORT REJECTION + BODY":"BUY CONFIRMATION"}
  else why=!momU?"WEAK MOMENTUM":"WEAK STRUCTURE";
 }else if(!bull(b4)&&!exhD){
  const pBody=bodyRatio>=.45?15:0;
  const pWick=(wickTotal>=rng*.12&&bodyRatio>=.45&&(resHold||b4.high>b3.high))?15:(bodyRatio>=.6?12:0);
  const pSR=(resHold||roomD)?15:0;
  const pPrev=(bull(b3)&&b4.low<b3.low)?10:(!bull(b3)&&b4.low<b3.low?8:0);
  sc=(structD?15:5)+(momD?15:5)+pBody+pWick+pSR+pPrev+15;
  if(!pBody){why="WEAK BODY";sc=Math.min(sc,45)}
  else if(!pSR){why="AT SUPPORT";sc=Math.min(sc,45)}
  else if(!pWick){why="NO WICK REJECTION";sc=Math.min(sc,60)}
  else if(sc>=threshold){sig="SELL";why=resHold?"RESISTANCE REJECTION + BODY":"SELL CONFIRMATION"}
  else why=!momD?"WEAK MOMENTUM":"WEAK STRUCTURE";
 }else if(exhU||exhD){sc=30;why="4-BAR EXHAUSTED"}
 return {sig,score:Math.min(100,Math.round(sc)),why};
}
function settle(c){
 if(!pending)return;
 const entry=c.open,exit=c.close;
 const won=pending.side==="BUY"?exit>entry:exit<entry;
 const stake=pending.stake;
 const profit=won?stake*pending.payout/100:-stake;
 balance+=profit;
 history.unshift({side:pending.side,entry,exit,won,profit});
 pending=null;
}
function addCandle(c){
 if(![c.open,c.high,c.low,c.close].every(Number.isFinite)||c.high<c.low||c.high<Math.max(c.open,c.close)||c.low>Math.min(c.open,c.close)){
  alert("Please check the candle prices. High must be highest and Low must be lowest.");return;
 }
 settle(c);
 candles.push(c);
 if(candles.length>300)candles.shift();
 const result=analyse();
 lastSignal=result.sig;
 if(result.sig==="BUY"||result.sig==="SELL"){
  if(!pending){
   pending={side:result.sig,stake:Math.max(1,Number($("stake").value)||10),payout:Math.max(1,Number($("payout").value)||85)};
  }
 }
 render(result);
}
function render(r=analyse()){
 $("balance").textContent=money(balance);
 const net=balance-1000;
 $("pnl").textContent=(net>=0?"+":"")+money(net);
 $("pnl").className=net>=0?"good":"bad";
 $("count").textContent=candles.length;
 $("score").textContent=r.score+"/100";
 $("signal").textContent=r.sig;
 $("signal").style.color=r.sig==="BUY"?"#55d6a4":r.sig==="SELL"?"#ff7777":"#f0b45b";
 $("reason").textContent=r.why;
 $("trades").textContent=history.length;
 const wins=history.filter(t=>t.won).length;
 $("winrate").textContent=history.length?Math.round(wins/history.length*100)+"%":"—";
 $("position").textContent=pending?"Next candle: "+pending.side+" (virtual order queued)":"No open position";
 $("history").innerHTML=history.length?history.slice(0,30).map(t=>`<tr><td>${t.side}</td><td>${fmt(t.entry)}</td><td>${fmt(t.exit)}</td><td class="${t.won?"good":"bad"}">${t.won?"WIN":"LOSS"}</td><td class="${t.profit>=0?"good":"bad"}">${money(t.profit)}</td></tr>`).join(""):'<tr><td colspan="5">No trades yet</td></tr>';
}
function randomCandle(){
 const prev=candles.at(-1).close;
 const move=(Math.random()-.5)*.0012;
 return makeCandle(prev,move);
}
function start(){
 if(timer)return;
 $("auto").checked=true;
 $("toggle").textContent="STOP AUTO SIMULATION";
 timer=setInterval(()=>addCandle(randomCandle()),Number($("speed").value));
}
function stop(){
 if(timer)clearInterval(timer);
 timer=null;
 $("auto").checked=false;
 $("toggle").textContent="START AUTO SIMULATION";
}
$("toggle").onclick=()=>timer?stop():start();
$("auto").onchange=()=> $("auto").checked?start():stop();
$("speed").onchange=()=>{if(timer){stop();start()}};
$("addDemo").onclick=()=>addCandle(randomCandle());
$("add").onclick=()=>{
 const vals=["open","high","low","close"].map(id=>Number($(id).value));
 if(vals.some((v,i)=>$(["open","high","low","close"][i]).value==="")){alert("Please enter all four prices.");return}
 addCandle({open:vals[0],high:vals[1],low:vals[2],close:vals[3]});
 ["open","high","low","close"].forEach(id=>$(id).value="");
};
$("reset").onclick=()=>{
 if(!confirm("Reset the demo balance, candles and trade history?"))return;
 stop();balance=1000;history=[];pending=null;seed();render();
};
seed();render();
</script>
</body>
</html>
