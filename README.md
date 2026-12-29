# Modelo-especial-com-raiz-econ-mica-da-poda-combinat-ria
Modelo especial com raiz econômica da poda combinatória
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="color-scheme" content="light">
<title>A raiz econômica da poda combinatória</title>
<style>
:root{--bg:#f8f7f0;--paper:#fffefa;--ink:#123c37;--green:#006750;--line:#d4dfd6;--muted:#506860;--mint:#e2f2e9;--warm:#a54421;--peach:#fceade;--gold:#f1c77c;--forest:#073e34;--num:Georgia,'Times New Roman',serif}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 'Segoe UI','Helvetica Neue',Arial,sans-serif;font-variant-numeric:tabular-nums}
main{width:min(1140px,93%);margin:auto;padding:20px 0 36px}
[hidden]{display:none!important}
a{color:var(--green);text-underline-offset:3px}
button,select,input{font:inherit;accent-color:var(--green)}
button,select{color:var(--ink);cursor:pointer;border:1px solid #b9d0c4;background:var(--paper);border-radius:9px;font-weight:600;font-size:14px;min-height:36px;padding:6px 13px;touch-action:manipulation}
button:hover,select:hover{background:#e2efe8;border-color:var(--green)}
:focus-visible{outline:3px solid #da8a27;outline-offset:3px}
p,h1,h2,h3,h4,figure{margin:0}p{color:var(--muted)}
strong,b{color:var(--ink);font-weight:680}
h1,h2,.serif{font-family:var(--num);font-weight:400;letter-spacing:-.03em;line-height:1.12}
h1{font-size:clamp(40px,4.6vw,59px);margin:24px 0 10px}
h1 em{color:var(--green)}
h2{font-size:clamp(28px,3vw,36px)}
h3{font-size:18px;line-height:1.3;font-weight:680}
.row,.mast,.brand,.tools,.sectionhead,label,.node,.signal{display:flex;align-items:center;gap:12px}
.mast,.row,.sectionhead,label{justify-content:space-between}
.mast{border-bottom:1px solid var(--line);padding-bottom:13px}
.brand,.eyebrow,.number,.tag{font-size:11px;font-weight:730;text-transform:uppercase;letter-spacing:.14em;color:var(--green)}
.brand svg{width:35px;height:31px}
.brand i{height:4px;width:4px;border-radius:50%;background:#bd633e}
.tools{gap:5px}.tools button{border:0;background:none;display:flex;align-items:center;gap:7px;padding:5px 10px}
.tools button:hover{background:#e7ede4}
.tools svg{width:17px;height:17px}
.lead{font-size:17px;max-width:935px;line-height:1.55}
.card{background:var(--paper);border:1px solid var(--line);border-radius:18px;padding:23px 25px;min-width:0}
.hero{display:grid;grid-template-columns:1.2fr 1fr;gap:18px;margin-top:24px;align-items:stretch}
.controlhead{margin-bottom:17px}
.controlhead label{font-weight:500;color:var(--muted);gap:7px}
.controlhead select{padding:3px 8px;min-height:33px}
label{font-size:14px;font-weight:620}
output{font-size:17px;color:var(--green);font-weight:700}
.ranges,.risks{display:grid;grid-template-columns:1fr 1fr;column-gap:33px;row-gap:11px}
input[type=range]{--pct:0%;-webkit-appearance:none;cursor:pointer;width:100%;display:block;appearance:none;height:23px;background:linear-gradient(to right,var(--green) var(--pct),#dbe5dd var(--pct)) center / 100% 4px no-repeat;margin:1px 0 0}
input[type=range]::-webkit-slider-thumb{appearance:none;height:15px;width:15px;border-radius:50%;background:var(--green);box-shadow:0 0 0 2px white}
input[type=range]::-moz-range-thumb{height:15px;width:15px;border-radius:50%;background:var(--green);border:2px solid white}
input[type=range]:hover::-webkit-slider-thumb{background:#0a8a68}
.risks{border-top:1px solid var(--line);padding-top:12px;margin-top:14px}
.note,.detail p,.tip{font-size:14px;line-height:1.5}
.tip{margin-top:12px;font-size:13px}
.outcome{padding:25px 29px 22px;background:var(--forest);color:white;display:flex;flex-direction:column;justify-content:space-between;border-color:var(--forest);position:relative;overflow:hidden}
.outcome .eyebrow{color:#b1d9c9;letter-spacing:.12em}
.outcome p{color:#deece6}
.outcome b,.outcome strong{color:white}
.signal{display:inline-flex;align-self:flex-start;font-size:13px;font-weight:650;gap:8px;padding:5px 12px;border-radius:18px;background:#fce6cd;color:#813b18}
.signal.ok{background:#c5f0d6;color:#0d503e}
.signal:before{content:"";background:currentColor;width:7px;height:7px;border-radius:50%}
.big{font-family:var(--num);font-size:clamp(61px,6.6vw,89px);line-height:.98;letter-spacing:-.045em}
.big small{font:400 20px/1 'Segoe UI',Arial,sans-serif;letter-spacing:0;margin-left:10px;color:#cce4d9}
.metric{margin:16px 0 10px;display:flex;flex-wrap:wrap;align-items:flex-end;gap:15px}
.metric p{margin-bottom:6px;color:#cce4d9;font-size:14px}
.outcome .row{flex-wrap:wrap;gap:9px}
#answer{font-size:16px;line-height:1.55}
.use{border-top:1px solid #ffffff36;margin-top:18px;padding-top:15px}
.use p{font-size:14px;line-height:1.5}
.use .row{justify-content:flex-start;margin-top:13px}
.use button{background:transparent;color:white;border-color:#79a89a;padding:7px 12px;line-height:1.3;font-size:13px}
.use button:first-child{background:#f5dda4;color:#153f37;border-color:#f5dda4}
.use button:hover{background:white;color:var(--ink);border-color:white}
.sectionhead{margin:37px 0 16px;align-items:baseline;flex-wrap:wrap}
.heading{display:flex;align-items:baseline;gap:13px}
.number{color:#a64721;font-size:13px;letter-spacing:.08em}
.sectionhead p{font-size:14px}
.board{display:grid;grid-template-columns:minmax(320px, .86fr) 1.14fr;gap:22px;padding:24px}
.split{display:grid;grid-template-columns:repeat(3,1fr);margin:0 0 20px;column-gap:10px}
.split>div{display:flex;align-items:center;gap:12px;padding:0 12px}
.split span{font:400 34px/1.1 var(--num);letter-spacing:-.03em}
.split p{font-size:14px;line-height:1.32}
.split>div:not(:first-child){border-left:1px solid var(--line);padding-left:25px}
.split>div:nth-child(2) span{color:var(--warm)}
.split>div:last-child span{color:var(--green)}
#meter{display:flex;overflow:hidden;gap:3px;border-radius:4px;height:7px;margin:0 0 15px}
#meter div{height:100%}
#meter .budget{background:#a4b6b1}
#meter .cut{background:#c5653f}
#meter .pass{background:var(--green)}
.partition{grid-column:1/-1;border-bottom:1px solid var(--line)}
.trunk{margin:0 0 10px;position:relative;display:inline-flex;gap:10px;align-items:center;padding:8px 15px;border-radius:10px;font-size:14px;font-weight:600;background:var(--ink);color:#fff}
.trunk svg{width:21px;height:19px}.tree{padding-left:31px}
.node{width:100%;gap:7px;position:relative;text-align:left;min-height:47px;line-height:1.15;border:1px solid var(--line);border-radius:10px;margin:0 0 7px;padding:9px 12px;font-size:14px;font-weight:600}
.node:before{content:"";position:absolute;display:block;left:-15px;top:-12px;height:calc(50% + 12px);width:14px;border:0 solid #9eb4a9;border-bottom-width:1.5px;border-left-width:1.5px;border-bottom-left-radius:7px}
.node:not(:last-child):after{content:"";position:absolute;left:-15px;top:0;bottom:-10px;border-left:1.5px solid #9eb4a9}
.node .unit{width:56px}.node .count{color:var(--muted);font-weight:400;font-size:13px}
.node .result{margin-left:auto;font-size:13px}
.node.pass .result{color:var(--green)}
.node.cut .result{color:var(--warm)}
.node.budget .result{color:#576865}
.node[aria-pressed=true]{background:#edf5ef;border-color:var(--green);box-shadow:inset 0 0 0 .6px var(--green)}
.node.cut[aria-pressed=true]{border-color:#bd6239;background:#fdf1e7;box-shadow:inset 0 0 0 .6px #bd6239}
.node.budget[aria-pressed=true]{border-color:#657970;box-shadow:inset 0 0 0 .6px #657970;background:#edf0ed}
.node:hover{border-color:#23755f}
.node .arrow{margin-left:3px;color:#647a72;font-size:18px}
.node[aria-pressed=true] .arrow{color:var(--ink)}
.detail{border-radius:14px;padding:20px 22px;background:#f4f6f0;min-width:0;align-self:start}
.detail .eyebrow{margin-bottom:8px}
.detail .formula{margin:12px 0 9px}
.formula{font-size:clamp(21px,2.3vw,27px);line-height:1.3;font-family:var(--num);color:var(--ink);letter-spacing:-.01em}
.neq{color:var(--warm)}.eq{color:var(--green)}
.mini{border-spacing:0;width:100%;border-collapse:collapse;margin-top:10px;font-size:14px;text-align:right}
.mini th{font-size:12px;color:var(--muted);font-weight:550}
.mini td,.mini th{padding:8px 4px;border-bottom:1px solid #d7e2d7;line-height:1.3}
.mini th:first-child,.mini td:first-child{text-align:left;padding-left:0}
.mini tbody th{font-size:14px;color:var(--ink);font-weight:630}
.mini tbody tr:last-child>*{border:0}
.mini td:last-child{font-weight:680}.mini td small{font-size:12px;color:var(--muted)}
.sum{margin-top:14px;border-radius:10px;padding:13px 16px;background:var(--mint)}
.sum.cut{background:var(--peach)}.sum.budget{background:#e1e7e2}
.sum p{color:var(--ink)}
.sum h4{font-size:16px;margin-bottom:4px;line-height:1.3;color:var(--green)}
.sum.cut h4{color:var(--warm)}.sum.budget h4{color:#3e514c}
.note{margin-top:12px}
.detailsbox{margin-top:16px;border-top:1px solid var(--line)}
summary{font-size:15px;font-weight:640;display:flex;align-items:center;justify-content:space-between;gap:13px;cursor:pointer;list-style:none;line-height:1.4;padding:15px 0;color:var(--ink)}
summary::-webkit-details-marker{display:none}
summary:after{content:"+";color:var(--green);font-size:24px;font-weight:400;line-height:1}
details[open]>summary:after{content:"−"}
summary:hover{color:var(--green)}
#inspect{border-top:1px solid var(--line);grid-column:1/-1;margin-bottom:-10px}
#inspect[open]{padding-bottom:13px}
#validation{overflow:auto;max-height:355px}
#validation table{white-space:nowrap}
#validation .mini thead th{background:var(--paper);position:sticky;top:0}
#validation .mini td,#validation .mini th{padding:9px 10px}
#validation .approved{background:#e2f4e9}
#validation .marked{color:#973e1e}
.chartcard{display:grid;grid-template-columns:1.65fr 1fr;gap:22px;align-items:center}
#chart{width:100%;min-width:0}
#chart svg{display:block;width:100%;max-height:330px;overflow:visible}
.legend{display:flex;justify-content:center;align-items:center;gap:8px 20px;flex-wrap:wrap;font-size:13px;color:var(--muted);margin-top:6px}
.legend span{display:inline-flex;align-items:center;gap:7px}
.legend span:before{content:"";width:23px;border-top:3px solid var(--green)}
.legend span:nth-child(2):before{border-top:2px dashed #bb5027}
.legend span:nth-child(3):before{width:10px;height:10px;border:none;background:var(--forest);border-radius:50%}
.aside{border-left:1px solid var(--line);padding:5px 0 5px 25px}
.aside .serif{font-size:29px;color:var(--green);margin:8px 0 11px}
.aside p{font-size:15px}
.aside h3{font-size:15px;margin:16px 0 5px;border-top:1px solid var(--line);padding-top:15px}
.aside button{font-size:13px;margin-top:12px}
.theory{padding-top:4px;padding-bottom:4px}
.theory details+details{border-top:1px solid var(--line)}
.theory summary{padding:18px 0;font-size:16px}
.prose{max-width:915px;padding-bottom:20px}
.prose p+p,.prose .math+p,.prose ul+p{margin-top:12px}
.prose p,.prose li{font-size:15px}
.prose .math{padding:12px 18px;margin:15px 0;border-radius:8px;background:#eff4ed;font:400 21px/1.5 var(--num);overflow-wrap:anywhere}
.math sub,.math sup{line-height:0;font-size:.7em}
.prose li{margin:5px 0;color:var(--muted)}
.prose ul{padding-left:20px}
footer{margin-top:24px;border-top:1px solid var(--line);padding-top:15px;font-size:13px;color:var(--muted)}
footer a{white-space:nowrap}
@media(max-width:970px){
 .hero{grid-template-columns:1.1fr 1fr;gap:13px}.card{padding:19px}.board{grid-template-columns:minmax(315px, .92fr) 1.08fr;gap:16px}.detail{padding:17px}
 .ranges,.risks{column-gap:20px}label{font-size:13px}.split>div{padding:0 4px}.split>div:not(:first-child){padding-left:15px}
 .node{padding:8px;gap:4px}.node .unit{width:46px}.chartcard{grid-template-columns:1.4fr 1fr}
}
@media(max-width:790px){
 .hero,.board,.chartcard{grid-template-columns:1fr}.sectionhead{gap:9px;margin:28px 0 13px}.detail{align-self:auto}
 main{width:min(93%,660px)}.tools button#printer{display:none}.lead{font-size:16px}.tools button{padding:6px}.brand{gap:8px}
 .aside{border-left:0;border-top:1px solid var(--line);padding:18px 0 0}.node .unit{width:60px}.node{min-height:43px;padding-left:14px;padding-right:13px}
 .tree{display:grid;grid-template-columns:1fr}.node .result{font-size:14px}.split p{font-size:13px}.split>div{display:block}
 .split{margin-bottom:15px}.heading{gap:10px}h1{margin-top:19px}.outcome{padding:23px}
}
@media(max-width:510px){
 main{width:auto;margin:0 14px;padding-top:10px}
 .brand{font-size:10px;letter-spacing:.09em}.brand svg{width:29px}.brand i,.brand .spec{display:none}
 .mast{padding-bottom:7px}h1{font-size:clamp(32px,8.4vw,40px)}.lead{font-size:15px}
 .hero{margin-top:16px}.card{padding:16px;border-radius:14px}.controlhead{margin-bottom:12px}h3{font-size:16px}
 .controlhead label{font-size:12px}.controlhead select{font-size:14px}.ranges,.risks{column-gap:17px;row-gap:7px}
 label{gap:5px;font-size:13px;line-height:1.3}output{font-size:16px}.risks{margin-top:9px;padding-top:9px}.tip{font-size:12px;margin-top:7px}
 .outcome{padding:20px}.big{font-size:65px}.outcome .eyebrow{font-size:10px}.signal{font-size:12px}.metric{margin:12px 0 8px}
 .heading{gap:8px}h2{font-size:27px}.sectionhead p{line-height:1.4}
 .split span{font-size:29px}.split p{font-size:12px}.split{column-gap:6px}.split>div:not(:first-child){padding-left:9px}.split>div{padding:0}
 .detail{padding:15px 13px}.mini{font-size:13px}.mini td,.mini th{padding:8px 3px}.mini th{font-size:11px}.mini tbody th{font-size:13px}
 .sum{padding:11px}.trunk{font-size:13px}.tree{padding-left:24px}.node{padding:8px;gap:4px}.node .count,.node .result{font-size:12px}.node .unit{width:44px;font-size:13px}
 .node:before,.node:not(:last-child):after{left:-11px}.node:before{width:10px}.legend{font-size:12px;gap:6px 12px}.legend span:before{width:16px}
 .theory{padding-block:0}.theory summary{font-size:15px}.prose .math{font-size:18px;padding:10px 12px}
 footer.row{flex-wrap:wrap;gap:7px}
}
@media(max-width:365px){
 main{margin-inline:9px}.card{padding:13px}.controlhead{flex-wrap:wrap;gap:5px}
 .ranges label{flex-wrap:wrap;align-items:flex-end;gap:2px 4px}.node .count{font-size:11px}
 .node .result{font-size:11px}.node .arrow{display:none}.node .unit{width:40px}.brand{gap:6px}
}
@media print{
 @page{size:A4;margin:12mm}
 html{print-color-adjust:exact;-webkit-print-color-adjust:exact}
 body{background:white;font-size:13px}
 main{width:100%;max-width:none;padding:0;margin:0}
 .tools,button:not(.node),input,footer a,summary:after,.tip,#inspect{display:none!important}
 .mast{padding:0 0 7px}.lead{font-size:14px}h1{font-size:34px;margin:12px 0 7px}h2{font-size:25px}
 .hero{display:grid;grid-template-columns:1.05fr 1fr;gap:12px;margin-top:15px}
 .controlhead{margin-bottom:8px}.big{font-size:48px}.metric{margin:6px 0}.metric p{margin:0}.card{padding:13px}
 .ranges,.risks{gap:7px 17px}label,.controlhead label,.tip,.detail p,.note,.sectionhead p,.aside p,#answer,.use p{font-size:12px}
 output{font-size:14px}.use{margin-top:8px;padding-top:8px}.use .row{display:none}
 .sectionhead{margin-top:20px;margin-bottom:9px;break-after:avoid}
 .board{display:grid;grid-template-columns:.94fr 1.06fr;gap:12px}
 .detail{padding:13px}.formula{font-size:20px}.split{margin-bottom:10px}.split>div{display:flex}.split p{font-size:12px}
 .trunk{padding:5px 10px}.node{min-height:29px;padding:4px 7px;margin-bottom:5px;font-size:12px}.node .result,.node .count{font-size:11px}.node .unit{width:42px}
 .chartcard{display:grid;grid-template-columns:1.4fr 1fr}.aside{padding:0 0 0 15px;border:0;border-left:1px solid var(--line)}
 .theory{padding-block:0}.theory summary{padding:12px 0}.prose{padding-bottom:13px}.prose p,.prose li{font-size:13px}.prose .math{font-size:17px}
 .hero,.board,.chartcard,.theory details,.detail,.tree{break-inside:avoid}
}
</style>
</head>
<body>
<main id="inicio">
<header>
  <div class="mast">
    <div class="brand">
      <svg viewBox="0 0 38 33" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M19 5v8M5 25v-7q0-5 5-5h18q5 0 5 5v7M19 13v12" fill="none" stroke="currentColor" stroke-width="2"/><g fill="currentColor"><circle cx="19" cy="5" r="4.5"/><circle cx="5" cy="27" r="4"/><circle cx="19" cy="27" r="4"/></g><path d="M29 24l8 7m0-7-8 7" fill="none" stroke="#b8542e" stroke-width="2.5"/></svg>
      Teoria dos jogos <i></i><span class="spec">Modelo especial</span>
    </div>
    <div class="tools">
      <button id="reset"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 11a8 8 0 1 1 1.5 6M4 4v7h7" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>Restaurar</button>
      <button id="printer"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M6 8V3h12v5M6 17H3V8h18v9h-3M6 14h12v7H6zM16 11h2" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/></svg>Imprimir</button>
    </div>
  </div>
  <h1>A <em>raiz econômica</em> da poda combinatória</h1>
  <p class="lead">Uma empresa parte de <strong>100 de margem</strong> e decide quanto investir em cada mercado. O rival observa a defesa e escolhe um único mercado para disputar. Que margem a empresa consegue preservar em qualquer ataque?</p>
</header>
<noscript><style>.tools,.use button,#inspect,input[type=range]{display:none}.node{pointer-events:none}</style><p class="note">Abra este arquivo em um navegador com JavaScript para alterar os valores. No caso inicial, uma defesa em A e outra em B garantem 70. A seção sobre a regra de poda apresenta a demonstração.</p></noscript>
<section class="hero" aria-label="Decisões econômicas e resultado">
  <div class="card" id="inputs">
    <div class="row controlhead">
      <h3>Condições iniciais</h3>
      <label for="n">Mercados <select id="n"><option selected>2</option><option>3</option><option>4</option><option>5</option><option>6</option></select></label>
    </div>
    <div class="ranges">
      <div><label for="budget">Orçamento <output id="obudget" for="budget">10</output></label><input type="range" id="budget" min="0" max="100" step="1" value="10"></div>
      <div><label for="goal">Meta de margem <output id="ogoal" for="goal">71</output></label><input type="range" id="goal" min="40" max="100" step="1" value="71"></div>
      <div><label for="cost">Custo unitário <output id="ocost" for="cost">5</output></label><input type="range" id="cost" min="1" max="10" value="5"></div>
      <div><label for="gain">Proteção por unidade <output id="ogain" for="gain">20</output></label><input type="range" id="gain" min="5" max="30" value="20"></div>
    </div>
    <div id="losses" class="risks"><div id="area0"><label for="risk0">Perda em A <output id="orisk0" for="risk0">40</output></label><input type="range" id="risk0" min="0" max="60" value="40"></div><div id="area1"><label for="risk1">Perda em B <output id="orisk1" for="risk1">30</output></label><input type="range" id="risk1" min="0" max="60" value="30"></div><div id="area2" hidden><label for="risk2">Perda em C <output id="orisk2" for="risk2">25</output></label><input type="range" id="risk2" min="0" max="60" value="25"></div><div id="area3" hidden><label for="risk3">Perda em D <output id="orisk3" for="risk3">20</output></label><input type="range" id="risk3" min="0" max="60" value="20"></div><div id="area4" hidden><label for="risk4">Perda em E <output id="orisk4" for="risk4">35</output></label><input type="range" id="risk4" min="0" max="60" value="35"></div><div id="area5" hidden><label for="risk5">Perda em F <output id="orisk5" for="risk5">15</output></label><input type="range" id="risk5" min="0" max="60" value="15"></div></div>
    <p class="tip">Cada mercado recebe 0, 1 ou 2 unidades inteiras de defesa. A proteção só reduz a perda local. Os planos indicam as quantidades na ordem dos mercados, a partir de A.</p>
  </div>
  <article class="outcome card" aria-live="polite" aria-atomic="true">
    <div>
      <div class="row"><div class="eyebrow">Garantia máxima</div><span id="status" class="signal">Sem garantia de 71</span></div>
      <div class="metric"><div class="big"><span id="value">70</span><small>u.m.</small></div><p id="distance">1 abaixo da meta</p></div>
      <p id="answer">Com uma unidade em A e outra em B, a empresa gasta 10. A margem final é 70 se o rival escolher A e 80 se escolher B.</p>
    </div>
    <div class="use">
      <p id="threshold">Para garantir <b>71</b>, a empresa precisaria de pelo menos <b>15</b> de orçamento. Faltam <b>5</b>.</p>
      <div class="row"><button id="setGoal">Testar meta 70</button><button id="setBudget">Testar orçamento 15</button></div>
    </div>
  </article>
</section>
<section aria-labelledby="treeTitle">
  <div class="sectionhead">
    <div class="heading"><span class="number">01</span><h2 id="treeTitle">Quais combinações a raiz elimina?</h2></div>
    <p>Selecione um ramo para conferir o cálculo.</p>
  </div>
  <div class="board card">
    <div class="partition">
      <div id="meter" aria-hidden="true"><div class="budget" style="flex:3"></div><div class="cut" style="flex:6"></div></div>
      <div class="split">
        <div><span id="over">3</span><p>Fora do orçamento</p></div>
        <div><span id="fail">6</span><p>Cabem no orçamento, mas falham na meta</p></div>
        <div><span id="success">0</span><p>Garantem a meta dentro do orçamento</p></div>
      </div>
    </div>
    <div>
      <div class="trunk">
        <svg viewBox="0 0 26 22" aria-hidden="true"><path d="M13 4v5M3 18v-5q0-4 4-4h12q4 0 4 4v5M13 9v9" fill="none" stroke="#d4e9dc" stroke-width="1.6"/><g fill="#d4e9dc"><circle cx="13" cy="3" r="3"/><circle cx="3" cy="18" r="2.8"/><circle cx="13" cy="18" r="2.8"/><circle cx="23" cy="18" r="2.8"/></g></svg>
        <span id="root">9 planos · Meta 71</span>
      </div>
      <div class="tree" id="tree" role="group" aria-label="Grupos por total de unidades compradas"><button type="button" class="node cut" aria-pressed="false" aria-controls="detail" data-k="0" aria-label="0 unidades, 1 plano. Descartado. Exige 2 > 0"><span class="unit">0 un.</span><span class="count">1 plano</span><span class="result">Exige 2 > 0</span><span class="arrow" aria-hidden="true">›</span></button><button type="button" class="node cut" aria-pressed="false" aria-controls="detail" data-k="1" aria-label="1 unidade, 2 planos. Descartado. Exige 2 > 1"><span class="unit">1 un.</span><span class="count">2 planos</span><span class="result">Exige 2 > 1</span><span class="arrow" aria-hidden="true">›</span></button><button type="button" class="node cut" aria-pressed="true" aria-controls="detail" data-k="2" aria-label="2 unidades, 3 planos. Descartado. Exige 3 > 2"><span class="unit">2 un.</span><span class="count">3 planos</span><span class="result">Exige 3 > 2</span><span class="arrow" aria-hidden="true">›</span></button><button type="button" class="node budget" aria-pressed="false" aria-controls="detail" data-k="3" aria-label="3 unidades, 2 planos. Excede o orçamento. Custo 15 > 10"><span class="unit">3 un.</span><span class="count">2 planos</span><span class="result">Custo 15 > 10</span><span class="arrow" aria-hidden="true">›</span></button><button type="button" class="node budget" aria-pressed="false" aria-controls="detail" data-k="4" aria-label="4 unidades, 1 plano. Excede o orçamento. Custo 20 > 10"><span class="unit">4 un.</span><span class="count">1 plano</span><span class="result">Custo 20 > 10</span><span class="arrow" aria-hidden="true">›</span></button></div>
      <p id="treeText" class="note">Cada ramo agrupa planos com o mesmo número de unidades. <b>Nenhum dos 3 grupos</b> dentro do orçamento garante 71.</p>
    </div>
    <article class="detail" id="detail" aria-live="polite"><div class="eyebrow">Ramo selecionado · 2 unidades</div><h3>Quanto a empresa ainda pode perder?</h3><div class="formula">100 − 10 − 71 = <span class="eq">19</span></div><p>Após gastar 10 em defesa, a perda não pode ultrapassar <b>19</b> em nenhum mercado. Cada unidade evita até <b>20</b> de perda local.</p><table class="mini"><thead><tr><th scope="col">Mercado</th><th scope="col">Perda inicial</th><th scope="col">Redução exigida</th><th scope="col">Defesa mínima</th></tr></thead><tbody><tr><th scope="row">A</th><td>40</td><td>21</td><td class="">2 un.</td></tr><tr><th scope="row">B</th><td>30</td><td>11</td><td class="">1 un.</td></tr></tbody></table><div class="sum cut"><h4>2 + 1 = 3 > 2</h4><p>O ramo oferece 2 unidades, mas a meta exige pelo menos 3. Elimine os 3 planos de uma só vez.</p></div></article>
    <details id="inspect">
      <summary id="inspectName">Conferir os 3 planos do ramo de 2 unidades</summary>
      <p class="note" id="inspectNote"></p>
      <div id="validation" tabindex="0" aria-label="Planos do ramo escolhido"></div>
    </details>
  </div>
</section>
<section aria-labelledby="chartTitle">
  <div class="sectionhead">
    <div class="heading"><span class="number">02</span><h2 id="chartTitle">Quanto vale ampliar o orçamento?</h2></div>
    <p>O gasto efetivo já está descontado da margem.</p>
  </div>
  <div class="card chartcard">
    <figure>
      <div id="chart"><svg viewBox="0 0 540 270" role="img" aria-label="A garantia começa em 60 sem investimento. Com orçamento de 10 chega a 70. O maior patamar é 80." xmlns="http://www.w3.org/2000/svg" font-family="Segoe UI,Arial,sans-serif" font-size="12.5" fill="#49655c"><text x="0" y="14" font-weight="600">Margem garantida</text><path d="M35 222H524" stroke="#d6e1d9"/><text x="26" y="226" text-anchor="end">55</text><path d="M35 159.33333333333334H524" stroke="#d6e1d9"/><text x="26" y="163.33333333333334" text-anchor="end">65</text><path d="M35 96.66666666666667H524" stroke="#d6e1d9"/><text x="26" y="100.66666666666667" text-anchor="end">75</text><path d="M35 34H524" stroke="#d6e1d9"/><text x="26" y="38" text-anchor="end">85</text><path d="M35 34V222H524" fill="none" stroke="#abbfb7"/><text x="35" y="241" text-anchor="middle">0</text><text x="157.25" y="241" text-anchor="middle">5</text><text x="279.5" y="241" text-anchor="middle">10</text><text x="401.75" y="241" text-anchor="middle">15</text><text x="524" y="241" text-anchor="middle">20</text><text x="279.5" y="267" text-anchor="middle" font-weight="600">Orçamento disponível (u.m.)</text><path d="M35 190.66666666666666 H157.25 V159.33333333333334 H279.5 V128 H401.75 V96.66666666666667 H524 V65.33333333333331 H524 V222 H35 Z" fill="#daeee4" opacity=".68"/><path d="M35 190.66666666666666 H157.25 V159.33333333333334 H279.5 V128 H401.75 V96.66666666666667 H524 V65.33333333333331 H524" stroke="#087557" stroke-width="3" stroke-linejoin="round" fill="none"/><circle cx="35" cy="190.66666666666666" r="3" fill="#087557"><title>Orçamento 0 · Garantia 60</title></circle><circle cx="157.25" cy="159.33333333333334" r="3" fill="#087557"><title>Orçamento 5 · Garantia 65</title></circle><circle cx="279.5" cy="128" r="3" fill="#087557"><title>Orçamento 10 · Garantia 70</title></circle><circle cx="401.75" cy="96.66666666666667" r="3" fill="#087557"><title>Orçamento 15 · Garantia 75</title></circle><circle cx="524" cy="65.33333333333331" r="3" fill="#087557"><title>Orçamento 20 · Garantia 80</title></circle><path d="M35 121.73333333333333 H524" stroke="#b64c25" stroke-dasharray="6 5" stroke-width="2"/><path d="M279.5 128 V222" stroke="#19433c" stroke-dasharray="3 4"/><circle cx="279.5" cy="128" r="6.2" stroke="#fffefa" stroke-width="2" fill="#083f35"/><rect x="257.5" y="98" width="44" height="21" rx="5" fill="#083f35"/><text x="279.5" y="113" fill="white" font-weight="700" text-anchor="middle">70</text></svg></div>
      <figcaption class="legend"><span>Garantia máxima</span><span>Meta</span><span>Orçamento atual</span></figcaption>
    </figure>
    <div class="aside" id="sensitivity"><div class="eyebrow">Próxima melhora</div><div class="serif">De 70 para 75 de margem</div><p>Com mais <b>5 de orçamento</b>, a empresa pode adotar <b>(2, 1)</b>. O ganho líquido na garantia é <b>5</b>. Aumentos menores mantêm a garantia em 70.</p><h3>O que a defesa acrescenta?</h3><p>Sem defesa, a empresa garante <b>60</b>. O plano de maior garantia evita <b>20</b> de perda no pior caso e custa <b>10</b>. O ganho líquido é <b>10</b>.</p></div>
  </div>
</section>
<section aria-labelledby="ruleTitle">
  <div class="sectionhead">
    <div class="heading"><span class="number">03</span><h2 id="ruleTitle">A regra econômica de poda</h2></div>
  </div>
  <div class="card theory" id="theory">
    <details open>
      <summary>Da margem desejada à quantidade mínima de defesa</summary>
      <div class="prose">
        <p>Na raiz, a empresa conhece a margem inicial <b>M = 100</b>, o orçamento <b>B</b>, a meta <b>G</b>, o custo por unidade <b>c</b>, a redução local de perda <b>g</b> e as perdas potenciais <b>Lᵢ</b>. A empresa escolhe quantidades inteiras <b>xᵢ ∈ {0, 1, 2}</b> e compra ao todo <b>k = Σᵢ xᵢ</b>. Cada gasto reduz a margem uma única vez.</p>
        <div class="math">V(B) = máx<sub>x, ck ≤ B</sub> [M − ck − máx<sub>i</sub> (Lᵢ − gxᵢ)<sub>+</sub>]</div>
        <p>O símbolo (z)<sub>+</sub> significa máx(0, z). O rival observa a defesa e escolhe o mercado com a maior perda residual para a empresa. O valor <b>V(B)</b> é a maior margem que a empresa consegue garantir diante dessa escolha.</p>
        <p>Para testar uma meta, fixe apenas o total <b>k</b>. Depois do gasto, a perda admissível em qualquer mercado é <b>Rₖ = M − ck − G</b>. Se o gasto exceder B ou se Rₖ for negativo, elimine o ramo. Nos demais casos, calcule a defesa mínima por mercado.</p>
        <div class="math">qᵢ(k) = máx{0, ⌈(Lᵢ − Rₖ) / g⌉}</div>
        <p>Os símbolos ⌈ ⌉ indicam arredondamento para cima. Por exemplo, se é preciso evitar uma perda de 21 e cada unidade protege até 20, a empresa precisa de ⌈21 / 20⌉ = 2 unidades. Se <b>algum qᵢ(k) &gt; 2</b> ou se <b>Σᵢ qᵢ(k) &gt; k</b>, nenhuma distribuição desse total protege todos os mercados o suficiente. É seguro eliminar o grupo inteiro.</p>
        <p><b>Por que a regra é exata?</b> O rival pode escolher qualquer mercado. Logo, todos precisam do respectivo mínimo. Quando os mínimos cabem em k e nos limites locais, instale-os e distribua o restante pelas vagas livres. Há vagas suficientes porque k ≤ 2n. O gasto já foi fixado e a proteção extra só pode reduzir a perda. Assim, existe um plano que garante a meta. Quando a margem garantida é igual à meta, o plano é aceito.</p>
      </div>
    </details>
    <details>
      <summary>Quando é possível encerrar a busca na raiz?</summary>
      <div class="prose">
        <p>Há <b>3ⁿ</b> planos para n mercados. A raiz os agrupa em <b>2n + 1</b> totais de compra. O orçamento admite k de zero a K = mín(2n, ⌊B/c⌋). Se todos os totais admissíveis falharem, a meta não pode ser garantida. Se ao menos um passar, a empresa já dispõe de uma forma de garantir a meta.</p>
        <p>Para uma decisão parcial com k fixado, compare cada mercado já definido com seu mínimo. Se um deles ficar abaixo dele, descarte todas as continuações. Entre os mercados livres, a quantidade restante precisa cobrir a soma dos mínimos e caber nas vagas disponíveis. Assim, a mesma prova vale dentro de cada ramo.</p>
        <p><b>Exemplo inicial.</b> Para uma meta de 71, compras de 0, 1 ou 2 unidades exigiriam, respectivamente, ao menos 2, 2 ou 3 unidades. As três quantidades são insuficientes. Se a meta cair para 70, duas unidades bastam. Uma em A e uma em B deixam perdas de 20 e 10, de modo que a garantia é 100 − 10 − 20 = 70. Com o mesmo plano, o rival pode escolher B e a margem chegar a 80.</p>
        <p>Um ramo pode falhar para uma meta e conter a melhor decisão disponível. Por isso, ao maximizar o resultado, a empresa testa outras metas. Uma poda baseada apenas num resultado parcial desfavorável poderia excluir uma decisão ótima.</p>
      </div>
    </details>
    <details>
      <summary>Orçamento mínimo, custo de busca e limites do modelo</summary>
      <div class="prose">
        <p>Chame de <b>F(G)</b> o conjunto dos totais k entre 0 e 2n que passam nos testes de margem e de quantidades, deixando o limite orçamentário de lado. O menor orçamento que viabiliza a garantia é <b>B<sub>mín</sub>(G) = c · mín F(G)</b>. Se o conjunto for vazio, ampliar o orçamento por si só não resolve.</p>
        <p>Para uma única meta, cada um dos K + 1 totais exige no máximo n testes locais. O custo é <b>O(n(K + 1))</b>, no máximo quadrático em n, com O(n) de memória para guardar um plano. O teste pode parar na primeira solução. O limite vale para esta estrutura especial, com o mesmo custo unitário em todos os mercados e até duas unidades por mercado.</p>
        <p>O gráfico usa busca binária para encontrar a maior garantia inteira de cada total e mantém o melhor resultado entre todos os gastos admissíveis. Se duas defesas dão a mesma garantia, o painel escolhe a de menor gasto. Para contar planos, o painel soma as maneiras de distribuir k por programação dinâmica. Para cada mercado, testa as quantidades entre o mínimo local e dois. Esses cálculos adicionais ficam fora do custo do teste de uma meta. A lista explícita de planos é gerada apenas ao abrir a conferência de um ramo e pode crescer exponencialmente.</p>
        <p>Essa contagem mede possibilidades lógicas. A economia de tempo ou dinheiro no processamento exigiria medir também o custo de calcular os limites e de organizar a busca.</p>
        <p><b>Alcance econômico.</b> O exercício usa uma única decisão com instalação imediata, defesa inteira, perdas locais e um rival que observa a distribuição. O saldo não gasto permanece na margem. Com vários ataques simultâneos, proteção compartilhada, prazos de instalação ou reembolso, é preciso recalcular o limite antes de podar.</p>
      </div>
    </details>
    <details>
      <summary>Fundamentos e relação com os jogos diferenciais</summary>
      <div class="prose">
        <p>A formulação aplica a escolha <b>maximin</b> à defesa dos mercados e usa um teste de viabilidade sobre grupos de decisões. Na poda alfa-beta, a comparação se dá entre valores observados durante a busca no jogo. Aqui, o custo e as perdas toleráveis permitem rejeitar distribuições antes de simular os ataques.</p>
        <p>O modelo retoma a decisão inteira e imediata do estudo de dois mercados. No jogo diferencial, o tempo de instalação altera a perda acumulada. Para uma trajetória de proteção x(t), compare a perda integrada no pior caso com a margem disponível após os gastos e a meta. O teste por unidades finais, sozinho, não controla quanto se perdeu durante a implantação.</p>
        <p>Para aprofundar os métodos gerais, consulte a <a href="https://ocw.mit.edu/courses/15-053-optimization-methods-in-management-science-spring-2013/resources/mit15_053s13_lec12/" target="_blank" rel="noopener noreferrer">aula de programação inteira sobre ramificação e limites do MIT</a> e o <a href="https://inst.eecs.berkeley.edu/~cs188/textbook/games/minimax.html" target="_blank" rel="noopener noreferrer">capítulo da UC Berkeley sobre minimax e poda alfa-beta</a>. A regra por quantidade mínima foi deduzida para as hipóteses deste exemplo.</p>
      </div>
    </details>
  </div>
</section>
<footer class="row"><span>Exercício com valores fictícios em unidades monetárias (u.m.). Todos os cálculos são locais.</span><a href="#inicio">Voltar ao início ↑</a></footer>
</main>
<script>
'use strict';
const $=id=>document.getElementById(id);
const text=(id,value)=>$(id).textContent=value;
const put=(id,value)=>$(id).innerHTML=value;
const num=n=>n.toLocaleString('pt-BR');
const how=(n,a,b)=>num(n)+' '+(n===1?a:b);
const plans=n=>how(n,'plano','planos');
const units=n=>how(n,'unidade','unidades');
const letter=i=>String.fromCharCode(65+i);
const vector=x=>'('+x.join(', ')+')';
const M=100;
function assess(s,k,G) {
  const R=M-s.c*k-G;
  if(R<0) return {R,ok:false,why:'margin'};
  const q=s.L.map(l=>Math.max(0,Math.ceil((l-R)/s.g)));
  const need=q.reduce((a,b)=>a+b,0);
  const why=q.some(x=>x>2)?'capacity':need>k?'short':'ok';
  return {R,q,need,why,ok:why==='ok'};
}
function witness(q,k) {
  const x=q.slice();
  let r=k-q.reduce((u,v)=>u+v,0);
  for(let i=0;i<x.length&&r>0;i++){
    const extra=Math.min(r,2-x[i]);
    x[i]+=extra;r-=extra;
  }
  return x;
}
function payoff(s,x) {
  const spending=x.reduce((u,v)=>u+v,0)*s.c;
  const margins=s.L.map((l,i)=>M-spending-Math.max(0,l-s.g*x[i]));
  return {margins,worst:Math.min(...margins),best:Math.max(...margins)};
}
// O gasto é fixo neste ramo. Quanto maior a meta, mais difícil satisfazê-la.
function optimum(s,k) {
  let lo=M-k*s.c-Math.max(...s.L),hi=M-k*s.c;
  while(lo<hi){
    const goal=Math.ceil((lo+hi)/2);
    if(assess(s,k,goal).ok)lo=goal;else hi=goal-1;
  }
  const x=witness(assess(s,k,lo).q,k);
  return {k,x,cost:k*s.c,...payoff(s,x)};
}
// Coeficientes de produto de polinômios com expoentes de q_i até 2.
function counts(q){
  let ways=[1];
  for(const a of q){
    const next=Array(ways.length+2).fill(0);
    for(let t=0;t<ways.length;t++)
      for(let i=a;i<=2;i++)next[t+i]+=ways[t];
    ways=next;
  }
  return ways;
}
function solve(s){
  const n=s.L.length,totals=counts(Array(n).fill(0)),groups=[],frontier=[];
  let first=null,ok=0,fail=0,over=0,record=null;
  for(let k=0;k<=2*n;k++){
    const cost=k*s.c, t=assess(s,k,s.G),cnt=totals[k];
    if(first===null&&t.ok) first=cost;
    const enough=cost<=s.B,good=t.ok?counts(t.q)[k]:0;
    if(enough){ok+=good;fail+=cnt-good}else over+=cnt;
    const state=!enough?'budget':t.ok?'pass':'cut';
    const best=optimum(s,k);
    if(!record||best.worst>record.worst)record=best;
    groups.push({k,cost,cnt,good,t,state,best});
    frontier.push({B:cost,plan:record});
  }
  const K=Math.min(2*n,Math.floor(s.B/s.c)),champ=frontier[K].plan;
  return {s,n,groups,K,total:3**n,first,ok,fail,over,frontier,champ};
}
let model,selected=2;
const loss0=[40,30,25,20,35,15];
put('losses',loss0.map((l,i)=>'<div id="area'+i+'"><label for="risk'+i+'">Perda em '+letter(i)+' <output id="orisk'+i+'" for="risk'+i+'">'+l+'</output></label><input type="range" id="risk'+i+'" min="0" max="60" value="'+l+'"></div>').join(''));
function read(){
  const n=+$('n').value;
  for(let i=0;i<6;i++)$('area'+i).hidden=i>=n;
  for(const input of document.querySelectorAll('input[type=range]')){
    const t=+input.value;
    text('o'+input.id,t);
    input.style.setProperty('--pct',100*(t-input.min)/(input.max-input.min)+'%');
  }
  return {L:Array.from({length:n},(_,i)=>+$('risk'+i).value),B:+$('budget').value,G:+$('goal').value,c:+$('cost').value,g:+$('gain').value};
}
function summary(){
  const {s,champ:a,n,first,groups}=model;
  const gap=a.worst-s.G;
  text('value',a.worst);
  text('distance',gap===0?'Exatamente na meta':Math.abs(gap)+(gap>0?' acima':' abaixo')+' da meta');
  text('status',gap>=0?'Meta garantida':'Sem garantia de '+s.G);
  $('status').className='signal'+(gap>=0?' ok':'');
  let plan='O plano <b>'+vector(a.x)+'</b> custa <b>'+a.cost+'</b>. ';
  if(n===2)plan+='A margem fica em <b>'+a.margins[0]+'</b> se o rival escolher A e em <b>'+a.margins[1]+'</b> se escolher B.';
  else {
    const worst=s.L.map((v,i)=>letter(i)).filter((v,i)=>a.margins[i]===a.worst).join(', ');
    plan+='Na ordem de A a '+letter(n-1)+', o pior resultado é <b>'+a.worst+'</b> (ataque em '+worst+'). O melhor é <b>'+a.best+'</b>.';
  }
  put('answer',plan);
  let note='';
  if(first===null)note='Mesmo com mais orçamento, a empresa só garante até <b>'+model.frontier.at(-1).plan.worst+'</b> com esses custos e limites de defesa.';
  else if(first>s.B)note='Para garantir <b>'+s.G+'</b>, a empresa precisaria de pelo menos <b>'+first+'</b> de orçamento. Faltam <b>'+(first-s.B)+'</b>.';
  else {
    const g=groups[first/s.c];
    note='O menor gasto para garantir <b>'+s.G+'</b> é <b>'+first+'</b>. O plano <b>'+vector(g.best.x)+'</b> atinge pelo menos essa margem.';
  }
  put('threshold',note);
  $('setGoal').hidden=a.worst===s.G&&a.worst===100;
  text('setGoal','Testar meta '+(gap===0?a.worst+1:a.worst));
  $('setBudget').hidden=first===null||first===s.B;
  if(first!==null)text('setBudget','Testar orçamento '+first);
}
function renderTree(){
  const {s,groups,total,ok,fail,over,K}=model;
  text('root',num(total)+' planos · Meta '+s.G);
  text('success',num(ok));text('over',num(over));text('fail',num(fail));
  put('meter',[[over,'budget'],[fail,'cut'],[ok,'pass']].filter(v=>v[0]>0).map(([count,cat])=>'<div class="'+cat+'" style="flex:'+count+'"></div>').join(''));
  put('tree',groups.map(r=>{
    const {state,k,cnt,t,good}=r;
    let label;
    if(state==='budget')label='Custo '+r.cost+' > '+s.B;
    else if(t.why==='margin')label='Margem insuficiente';
    else if(t.why==='capacity')label='Limite local';
    else if(!t.ok)label='Exige '+t.need+' > '+k;
    else label=how(good,'garante','garantem');
    const status=state==='budget'?'Excede o orçamento':state==='cut'?'Descartado':'Viável';
    return '<button type="button" class="node '+state+'" aria-pressed="'+(k===selected)+'" aria-controls="detail" data-k="'+k+'" aria-label="'+units(k)+', '+plans(cnt)+'. '+status+'. '+label+'"><span class="unit">'+k+' un.</span><span class="count">'+plans(cnt)+'</span><span class="result">'+label+'</span><span class="arrow" aria-hidden="true">›</span></button>';
  }).join(''));
  const feasible=groups.filter(g=>g.state==='pass').length;
  put('treeText', 'Cada ramo agrupa planos com o mesmo número de unidades. '+(feasible===0?'<b>Nenhum dos '+(K+1)+' grupos</b> dentro do orçamento garante '+s.G+'.':feasible===1?'Apenas <b>um grupo</b> contém planos que garantem '+s.G+'.':'Há planos que garantem '+s.G+' em <b>'+feasible+' grupos</b>.'));
  if(K===0&&feasible===0)put('treeText','Só é possível comprar <b>zero unidades</b>. O plano sem defesa não garante '+s.G+'.');
  inspectGroup();
}
function inspectGroup(){
  const {s,groups}=model;
  const r=groups[selected],{k,cost,t,cnt,state,good}=r;
  let h='<div class="eyebrow">Ramo selecionado · '+units(k)+'</div>';
  if(state==='budget'){
    h+='<h3>O gasto ultrapassa o orçamento</h3><div class="formula">'+k+' × '+s.c+' = <span class="neq">'+cost+' &gt; '+s.B+'</span></div><p>Cada unidade custa '+s.c+'. Mudar a distribuição entre os mercados mantém o custo total.</p><div class="sum budget"><h4>'+ (cnt===1?'Plano excluído':cnt+' planos excluídos')+'</h4><p>Faltam recursos no valor de '+(cost-s.B)+' para comprar '+units(k)+'. O teste de perda é dispensável para este ramo.</p></div>';
  }else{
    h+='<h3>Quanto a empresa ainda pode perder?</h3><div class="formula">100 − '+cost+' − '+s.G+' = <span class="'+(t.R<0?'neq':'eq')+'">'+String(t.R).replace('-','−')+'</span></div>';
    if(t.R<0){
      h+='<p>O custo de '+cost+' deixa '+(M-cost)+' de margem antes de qualquer ataque.</p><div class="sum cut"><h4>O gasto já impede a garantia</h4><p>Mesmo com perda zero, faltariam '+(-t.R)+' para a meta. Descarte o ramo inteiro.</p></div>';
    }else{
      h+='<p>Após gastar '+cost+' em defesa, a perda não pode ultrapassar <b>'+t.R+'</b> em nenhum mercado. Cada unidade evita até <b>'+s.g+'</b> de perda local.</p>';
      h+='<table class="mini"><thead><tr><th scope="col">Mercado</th><th scope="col">Perda inicial</th><th scope="col">Redução exigida</th><th scope="col">Defesa mínima</th></tr></thead><tbody>';
      h+=s.L.map((l,i)=>'<tr><th scope="row">'+letter(i)+'</th><td>'+l+'</td><td>'+Math.max(0,l-t.R)+'</td><td class="'+(t.q[i]>2?'neq':'')+'">'+t.q[i]+' un.</td></tr>').join('')+'</tbody></table>';
      let title,body;
      if(t.why==='capacity'){
        let i=t.q.findIndex(x=>x>2);
        title='Limite local excedido em '+letter(i);
        body='Seriam necessárias '+units(t.q[i])+' nesse mercado. Como cabem apenas duas, nenhuma distribuição deste ramo serve.';
      }else if(!t.ok){
        title=t.q.join(' + ')+' = '+t.need+' > '+k;
        body='O ramo oferece '+units(k)+', mas a meta exige pelo menos '+t.need+'. '+(cnt===1?'Elimine este plano.':'Elimine os '+cnt+' planos de uma só vez.');
      }else{
        const x=witness(t.q,k),a=payoff(s,x);
        title=t.q.join(' + ')+' = '+t.need+' ≤ '+k;
        body='A defesa <b>'+vector(x)+'</b> garante <b>'+a.worst+'</b>. '+(good===1?'É o único plano do ramo que atende à meta.':good+' dos '+cnt+' planos deste ramo atendem à meta.');
      }
      h+='<div class="sum '+state+'"><h4>'+title+'</h4><p>'+body+'</p></div>';
    }
  }
  put('detail',h);
  text('inspectName','Conferir '+(cnt===1?'o plano':'os '+cnt+' planos')+' do ramo de '+units(k));
  if($('inspect').open) enumerateSelected();else put('validation','');
}
// Só a conferência solicitada abre as distribuições de um ramo.
function enumerateSelected(){
  const {s,n,groups}=model,r=groups[selected],rows=[];
  function expand(x,left){
    if(left<0||left>2*(n-x.length))return;
    if(x.length===n){rows.push({x,...payoff(s,x)});return;}
    for(let a=0;a<=2;a++)expand([...x,a],left-a);
  }
  expand([],selected);
  const fits=r.cost<=s.B;
  put('inspectNote','O vetor indica a defesa de cada mercado na ordem de A a '+letter(n-1)+'. O gasto é '+r.cost+'. '+(fits?'A coluna de cada ataque mostra a margem final.':'Os valores são hipotéticos porque o gasto supera o orçamento.')+' Esta conferência é independente do teste na raiz.');
  put('validation','<table class="mini"><thead><tr><th scope="col">Plano</th>'+s.L.map((_,i)=>'<th scope="col">Ataque em '+letter(i)+'</th>').join('')+'<th scope="col">Pior caso</th><th scope="col">Melhor caso</th><th scope="col">Garantia de '+s.G+'</th></tr></thead><tbody>'+rows.map(a=>{
    const yes=fits&&a.worst>=s.G;
    return '<tr class="'+(yes?'approved':'')+'"><th scope="row">'+vector(a.x)+'</th>'+a.margins.map(u=>'<td>'+u+'</td>').join('')+'<td><strong>'+a.worst+'</strong></td><td>'+a.best+'</td><td class="'+(!yes?'marked':'')+'">'+(!fits?'Sem orçamento':yes?'Sim':'Não')+'</td></tr>';
  }).join('')+'</tbody></table>');
  $('validation').scrollTop=0;
}
function renderChart(){
  const {s,champ:a,frontier}=model;
  const f=frontier.filter(v=>v.B<=100);
  const w=Math.max(280,$('chart').clientWidth||540),small=w<460,h=small?237:270;
  const left=35,right=w-16,top=34,bottom=h-48;
  const last=f.at(-1).B,xmax=Math.max(last,s.B,s.c*2);
  const low=Math.max(0,Math.floor((Math.min(f[0].plan.worst,s.G)-3)/5)*5);
  const high=Math.min(105,Math.ceil((Math.max(f.at(-1).plan.worst,s.G)+3)/5)*5);
  const X=b=>left+b/xmax*(right-left),Y=v=>bottom-(v-low)/(high-low)*(bottom-top);
  const font=small?11.5:12.5;
  let z='<svg viewBox="0 0 '+w+' '+h+'" role="img" aria-label="A garantia começa em '+f[0].plan.worst+' sem investimento. Com orçamento de '+s.B+' chega a '+a.worst+'. O maior patamar é '+f.at(-1).plan.worst+'." xmlns="http://www.w3.org/2000/svg" font-family="Segoe UI,Arial,sans-serif" font-size="'+font+'" fill="#49655c">';
  z+='<text x="0" y="14" font-weight="600">Margem garantida</text>';
  const dy=high-low>42?15:high-low>25?10:5;
  for(let v=low;v<=high;v+=dy){
    z+='<path d="M'+left+' '+Y(v)+'H'+right+'" stroke="#d6e1d9"/><text x="'+(left-9)+'" y="'+(Y(v)+4)+'" text-anchor="end">'+v+'</text>';
  }
  z+='<path d="M'+left+' '+top+'V'+bottom+'H'+right+'" fill="none" stroke="#abbfb7"/>';
  let tickStep=Math.max(1,Math.ceil(xmax/(small?6:10)/s.c))*s.c;
  let ticks=[];
  for(let x=0;x<xmax;x+=tickStep)if(X(xmax)-X(x)>26)ticks.push(x);
  ticks.push(xmax);
  for(let v of ticks)z+='<text x="'+X(v)+'" y="'+(bottom+19)+'" text-anchor="middle">'+v+'</text>';
  z+='<text x="'+((left+right)/2)+'" y="'+(h-3)+'" text-anchor="middle" font-weight="600">Orçamento disponível (u.m.)</text>';
  let d='M'+left+' '+Y(f[0].plan.worst);
  for(let g of f.slice(1))d+=' H'+X(g.B)+' V'+Y(g.plan.worst);
  d+=' H'+right;
  z+='<path d="'+d+' V'+bottom+' H'+left+' Z" fill="#daeee4" opacity=".68"/><path d="'+d+'" stroke="#087557" stroke-width="3" stroke-linejoin="round" fill="none"/>';
  for(let g of f)z+='<circle cx="'+X(g.B)+'" cy="'+Y(g.plan.worst)+'" r="3" fill="#087557"><title>Orçamento '+g.B+' · Garantia '+g.plan.worst+'</title></circle>';
  z+='<path d="M'+left+' '+Y(s.G)+' H'+right+'" stroke="#b64c25" stroke-dasharray="6 5" stroke-width="2"/>';
  const x=X(s.B),y=Y(a.worst),cx=Math.min(right-24,Math.max(left+23,x)),cy=y-18;
  z+='<path d="M'+x+' '+y+' V'+bottom+'" stroke="#19433c" stroke-dasharray="3 4"/><circle cx="'+x+'" cy="'+y+'" r="6.2" stroke="#fffefa" stroke-width="2" fill="#083f35"/><rect x="'+(cx-22)+'" y="'+(cy-12)+'" width="44" height="21" rx="5" fill="#083f35"/><text x="'+cx+'" y="'+(cy+3)+'" fill="white" font-weight="700" text-anchor="middle">'+a.worst+'</text></svg>';
  put('chart',z);
}
function economics(){
  const {s,champ:a,frontier}=model;
  const next=frontier.find(r=>r.B>s.B&&r.plan.worst>a.worst);
  let h='<div class="eyebrow">Próxima melhora</div>';
  if(next){
    let delta=next.B-s.B,diff=next.plan.worst-a.worst;
    h+='<div class="serif">De '+a.worst+' para '+next.plan.worst+' de margem</div><p>Com mais <b>'+delta+' de orçamento</b>, a empresa pode adotar <b>'+vector(next.plan.x)+'</b>. O ganho líquido na garantia é <b>'+diff+'</b>.'+(delta>1?' Aumentos menores mantêm a garantia em '+a.worst+'.':'')+'</p>';
    if(next.B!==model.first)h+='<button type="button" data-budget="'+next.B+'">Testar orçamento '+next.B+'</button>';
  }else{
    h+='<div class="serif">Limite de '+a.worst+' alcançado</div><p>Com o custo e a proteção atuais, nenhum orçamento maior melhora a garantia. O gasto de <b>'+a.cost+'</b> já basta para esse resultado.</p>';
  }
  const base=frontier[0].plan.worst;
  h+='<h3>O que a defesa acrescenta?</h3><p>Sem defesa, a empresa garante <b>'+base+'</b>. O plano de maior garantia evita <b>'+(a.worst+a.cost-base)+'</b> de perda no pior caso e custa <b>'+a.cost+'</b>. O ganho líquido é <b>'+(a.worst-base)+'</b>.</p>';
  put('sensitivity',h);
  renderChart();
}
function update(){
  model=solve(read());
  selected=model.first!==null&&model.first<=model.s.B?model.first/model.s.c:model.champ.k;
  summary();renderTree();economics();
}
$('tree').addEventListener('click',e=>{
  const b=e.target.closest('button[data-k]');if(!b)return;
  selected=+b.dataset.k;
  document.querySelectorAll('#tree button').forEach(row=>row.setAttribute('aria-pressed',String(row===b)));
  inspectGroup();
});
$('inputs').addEventListener('input',update);
$('reset').addEventListener('click',()=>{
  document.querySelectorAll('input').forEach(input=>input.value=input.defaultValue);
  $('n').value=2;$('inspect').open=false;
  update();
});
$('inspect').addEventListener('toggle',()=>{
  if($('inspect').open)enumerateSelected();else put('validation','');
});
$('setGoal').addEventListener('click',()=>{
  $('goal').value=Math.min(100,model.champ.worst+(model.champ.worst===model.s.G?1:0));update();
});
$('setBudget').addEventListener('click',()=>{
  if(model.first!==null){$('budget').value=model.first;update()}
});
$('sensitivity').addEventListener('click',e=>{
  const b=e.target.closest('[data-budget]');if(!b)return;
  $('budget').value=b.dataset.budget;update();
  $('inicio').scrollIntoView({block:'start'});
});
$('printer').addEventListener('click',()=>window.print());
let openForPrint=[];
window.addEventListener('beforeprint',()=>{
  openForPrint=[...document.querySelectorAll('#theory details:not([open])')];
  openForPrint.forEach(d=>d.open=true);
  renderChart();
});
window.addEventListener('afterprint',()=>{
  openForPrint.forEach(d=>d.open=false);
  renderChart();
});
update();
if('ResizeObserver' in window)new ResizeObserver(()=>renderChart()).observe($('chart'));
else window.addEventListener('resize',renderChart);
</script>
</body>
</html>
