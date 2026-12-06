<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Coronary Artery Disease: interactive Step 1 guide</title>
<style>
:root{
  --ink:#15212F;--paper:#EDF2F5;--card:#FFFFFF;--soft:#F5F8FA;--line:#D3DCE4;--muted:#55677A;
  --artery:#B3122D;--artery-d:#6F0B1D;--vein:#2E5C8A;--fat:#D9A41F;--muscle:#D26A80;
  --ok:#1F7A4D;--warn:#B8650B;--lad:#E0813A;--lcx:#7C5CE0;--rca:#2A86C8;
  --mon:#04100B;--phos:#46FFA4;
}
@media (prefers-color-scheme:dark){
  :root{--ink:#E8EEF3;--paper:#0B1218;--card:#141F29;--soft:#1A2733;--line:#2A3846;--muted:#9AABBA;
    --artery:#EE5870;--vein:#74A9DB;--fat:#EBC24F;--ok:#4CC088;--warn:#E8A04A;}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--paper);color:var(--ink);font:16px/1.6 "Segoe UI",system-ui,-apple-system,Roboto,sans-serif;-webkit-font-smoothing:antialiased}
h1,h2,h3,h4{font-family:"Iowan Old Style","Palatino Linotype",Palatino,Georgia,serif;line-height:1.15;margin:0;font-weight:700}
h2{font-size:clamp(1.7rem,3.6vw,2.4rem);letter-spacing:-.01em}
h3{font-size:1.25rem;margin-bottom:.4rem}
h4{font-size:1.02rem;margin:0 0 .3rem}
p{margin:.5rem 0}
a{color:var(--vein)}
.wrap{max-width:1140px;margin:0 auto;padding:0 20px}
section{padding:76px 0 6px;scroll-margin-top:54px}
.lead{max-width:68ch;color:var(--muted);font-size:1.05rem;margin:.7rem 0 1.6rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px;box-shadow:0 1px 0 rgba(0,0,0,.02)}
.card + .card{margin-top:0}
.stack{display:grid;gap:22px;margin-top:22px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:22px}
.grid-side{display:grid;grid-template-columns:minmax(280px,420px) 1fr;gap:22px;align-items:start}
@media(max-width:860px){.two,.grid-side{grid-template-columns:1fr}}
.muted{color:var(--muted)}
button{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--soft);color:var(--ink);padding:7px 13px;border-radius:9px;transition:background .15s,border-color .15s,transform .1s}
button:hover{border-color:var(--vein)}
button:active{transform:translateY(1px)}
button:focus-visible,input:focus-visible,textarea:focus-visible,a:focus-visible{outline:3px solid var(--vein);outline-offset:2px}
button.on{background:var(--artery);border-color:var(--artery);color:#fff}
button.primary{background:var(--ink);color:var(--paper);border-color:var(--ink)}
button:disabled{opacity:.45;cursor:not-allowed}
.seg{display:inline-flex;gap:0}
.seg button{border-radius:0}
.seg button:first-child{border-radius:9px 0 0 9px}
.seg button:last-child{border-radius:0 9px 9px 0}
.chip{display:inline-block;padding:3px 11px;border-radius:99px;background:var(--soft);border:1px solid var(--line);font-size:.86rem;font-weight:600}
.chip.red{background:color-mix(in srgb,var(--artery) 14%,var(--card));border-color:var(--artery);color:var(--artery)}
.chip.grn{background:color-mix(in srgb,var(--ok) 14%,var(--card));border-color:var(--ok);color:var(--ok)}
.chip.amb{background:color-mix(in srgb,var(--warn) 14%,var(--card));border-color:var(--warn);color:var(--warn)}
.pearl{border-left:4px solid var(--fat);background:color-mix(in srgb,var(--fat) 12%,var(--card));padding:9px 14px;border-radius:0 9px 9px 0;font-size:.95rem}
input[type=range]{width:100%;accent-color:var(--artery)}
canvas{display:block;width:100%}
svg text{font-family:inherit}

/* top bar */
.top{position:sticky;top:0;z-index:50;background:color-mix(in srgb,var(–paper) 88%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(–line)}
.bar{display:flex;align-items:center;gap:22px;height:52px}
.brand{font-family:“Iowan Old Style”,Palatino,Georgia,serif;font-weight:700;color:var(–ink);text-decoration:none;white-space:nowrap;display:flex;align-items:center;gap:8px}
.brand i{width:10px;height:10px;border-radius:50%;background:var(–artery);animation:bp 1s infinite}
@keyframes bp{0%,100%{transform:scale(1)}15%{transform:scale(1.5)}30%{transform:scale(1)}45%{transform:scale(1.3)}}
.top nav{display:flex;gap:4px;overflow-x:auto;scrollbar-width:none}
.top nav a{white-space:nowrap;padding:6px 11px;border-radius:8px;color:var(–muted);text-decoration:none;font-size:.92rem}
.top nav a:hover,.top nav a.cur{background:var(–soft);color:var(–ink)}
#prog{height:3px;background:var(–artery);width:0}

/* hero */
.hero{padding-top:44px;background:radial-gradient(900px 420px at 80% 10%,color-mix(in srgb,var(–artery) 10%,transparent),transparent 70%)}
.hero-grid{display:grid;grid-template-columns:1fr 1.05fr;gap:34px;align-items:center}
@media(max-width:900px){.hero-grid{grid-template-columns:1fr}}
.hero h1{font-size:clamp(2.3rem,5.6vw,4rem);letter-spacing:-.02em}
.hero .lead{font-size:1.12rem}
.ctl{display:flex;flex-wrap:wrap;gap:8px;margin:18px 0 10px}
.hr-row{display:flex;align-items:center;gap:12px;max-width:420px}
#rhythmNote{min-height:3.2em;font-size:.95rem;color:var(–muted);max-width:52ch}
.heart-wrap{position:relative}
.heart-wrap svg{width:100%;max-width:420px;display:block;margin:0 auto;overflow:visible}
.monitor{background:var(–mon);border-radius:14px;padding:12px 14px 10px;color:var(–phos);box-shadow:0 14px 40px -18px rgba(0,0,0,.6);margin-top:6px}
.mon-head{display:flex;justify-content:space-between;align-items:baseline;font:600 .85rem ui-monospace,Menlo,Consolas,monospace;opacity:.9}
.mon-head b{font-size:2rem;line-height:1}
.monitor canvas{height:150px}
.cor-flow{animation:flow 1.1s linear infinite}
@keyframes flow{to{stroke-dashoffset:-16}}

/* stage cards */
.steps{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:12px}
.steps button{padding:5px 10px;font-size:.88rem}
.legend{display:flex;flex-wrap:wrap;gap:6px 14px;font-size:.84rem;color:var(–muted);margin-top:8px}
.legend i{display:inline-block;width:11px;height:11px;border-radius:50%;margin-right:5px;vertical-align:-1px}
.chain{display:flex;gap:0;margin-top:24px;align-items:stretch}
.chain .n{flex:1;background:var(–card);border:1px solid var(–line);border-radius:12px;padding:12px;font-size:.9rem;position:relative;margin-right:26px;transition:transform .2s,border-color .2s}
.chain .n:hover{transform:translateY(-3px);border-color:var(–artery)}
.chain .n b{display:block;font-family:“Iowan Old Style”,Palatino,Georgia,serif;font-size:1rem;margin-bottom:3px}
.chain .n:not(:last-child)::after{content:””;position:absolute;right:-26px;top:50%;width:26px;height:3px;margin-top:-1px;background:repeating-linear-gradient(90deg,var(–artery) 0 6px,transparent 6px 10px);background-size:20px 3px;animation:march .6s linear infinite}
.chain .n:not(:last-child)::before{content:””;position:absolute;right:-30px;top:50%;margin-top:-6px;border:6px solid transparent;border-left:8px solid var(–artery);z-index:1}
.chain .n:last-child{margin-right:0;border-color:var(–artery)}
@keyframes march{to{background-position:20px 0}}
@media(max-width:900px){
.chain{flex-direction:column}
.chain .n{margin:0 0 26px}
.chain .n:not(:last-child)::after{right:auto;left:50%;top:auto;bottom:-26px;width:3px;height:26px;margin:0 0 0 -1px;background:repeating-linear-gradient(180deg,var(–artery) 0 6px,transparent 6px 10px)}
.chain .n:not(:last-child)::before{right:auto;left:50%;top:auto;bottom:-32px;margin:0 0 0 -6px;border:6px solid transparent;border-top:8px solid var(–artery);border-left-color:transparent}
}

/* lab */
.lab-grid{display:grid;grid-template-columns:1.7fr 1fr;gap:18px;margin-top:14px}
@media(max-width:860px){.lab-grid{grid-template-columns:1fr}}
.lab-top{display:grid;grid-template-columns:auto 1fr auto;gap:16px;align-items:center}
@media(max-width:700px){.lab-top{grid-template-columns:1fr}}
.lab-top output{font-weight:700;font-variant-numeric:tabular-nums;min-width:3ch;display:inline-block}
#vessel{height:210px;border-radius:10px;background:var(–soft)}
.bar2{height:14px;border-radius:7px;background:var(–soft);border:1px solid var(–line);position:relative;margin:4px 0 12px;overflow:visible}
.bar2 i{position:absolute;left:0;top:0;bottom:0;border-radius:7px;background:var(–vein);transition:width .25s}
.bar2 u{position:absolute;top:-5px;bottom:-5px;width:3px;background:var(–artery);transition:left .25s}
#miniEcg{height:82px;background:var(–mon);border-radius:9px}
.pulse{animation:pls .8s ease-in-out infinite}
@keyframes pls{50%{transform:scale(1.07);box-shadow:0 0 0 6px color-mix(in srgb,var(–artery) 25%,transparent)}}

/* infarct */
.inf-grid{display:grid;grid-template-columns:1fr 1.1fr;gap:22px}
@media(max-width:860px){.inf-grid{grid-template-columns:1fr}}
.pics{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.pics figure{margin:0}
.pics svg{width:100%;border-radius:10px;border:1px solid var(–line);background:#fff}
.pics figcaption{font-size:.8rem;color:var(–muted);margin-top:3px}
.kv{display:grid;grid-template-columns:auto 1fr;gap:6px 14px;font-size:.95rem;margin:12px 0}
.kv dt{font-weight:700}
.kv dd{margin:0}
.tick{display:flex;justify-content:space-between;font-size:.78rem;color:var(–muted);margin-top:2px}

/* tables */
.tbl{width:100%;border-collapse:separate;border-spacing:0;font-size:.93rem;background:var(–card);border:1px solid var(–line);border-radius:12px;overflow:hidden}
.tbl th{text-align:left;background:var(–ink);color:var(–paper);padding:10px 12px;font-weight:600;font-size:.88rem}
.tbl td{padding:10px 12px;border-top:1px solid var(–line);vertical-align:top}
.tbl tr:hover td{background:color-mix(in srgb,var(–artery) 5%,var(–card))}
.tbl td:first-child{font-weight:700}
.tbl svg{display:block}
.xs{overflow-x:auto;border-radius:12px}
.xs .tbl{min-width:760px}
.rowhead{display:flex;gap:10px;align-items:center}

/* pain map */
.pain{display:grid;grid-template-columns:230px 1fr;gap:20px;align-items:center}
@media(max-width:700px){.pain{grid-template-columns:1fr}.pain svg{max-width:230px;margin:0 auto}}
.hot{cursor:pointer;transform-box:fill-box;transform-origin:center;animation:hotp 1.6s ease-in-out infinite}
@keyframes hotp{50%{transform:scale(1.5);opacity:.55}}
.hot.sel{stroke:var(–ink);stroke-width:2}

/* territories */
.ter-btns{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0}
.ter-btns button{font-weight:700;border-width:2px}
.ter-btns button[data-a=LAD]{border-color:var(–lad)}
.ter-btns button[data-a=LCx]{border-color:var(–lcx)}
.ter-btns button[data-a=RCA]{border-color:var(–rca)}
.ter-btns button.sel[data-a=LAD]{background:var(–lad);color:#fff}
.ter-btns button.sel[data-a=LCx]{background:var(–lcx);color:#fff}
.ter-btns button.sel[data-a=RCA]{background:var(–rca);color:#fff}
.ter-btns button.right{background:var(–ok);color:#fff;border-color:var(–ok)}
.ter-btns button.wrong{background:var(–artery);color:#fff;border-color:var(–artery)}
#ecg12{height:330px;background:var(–mon);border-radius:12px;margin-top:6px}
.score{font-variant-numeric:tabular-nums;font-weight:700}

/* algorithm */
.algo{overflow-x:auto}
.algo svg{min-width:860px;width:100%;display:block}
.algo .ln{fill:none;stroke:var(–muted);stroke-width:2;stroke-dasharray:6 5;animation:flow .9s linear infinite}
.algo .nd{fill:var(–card);stroke:var(–ink);stroke-width:1.6}
.algo .nd.r{stroke:var(–artery);fill:color-mix(in srgb,var(–artery) 9%,var(–card))}
.algo .nd.g{stroke:var(–ok);fill:color-mix(in srgb,var(–ok) 9%,var(–card))}
.algo .nd.y{stroke:var(–warn);fill:color-mix(in srgb,var(–warn) 9%,var(–card))}
.algo text{fill:var(–ink);font-size:13px}
.algo text.b{font-weight:700}
.casc svg{width:100%;min-width:860px}
.casc{overflow-x:auto}
.cbox{fill:var(–card);stroke:var(–ink);stroke-width:1.5;transition:fill .2s,stroke .2s,stroke-width .2s}
.cbox.hl{fill:color-mix(in srgb,var(–fat) 30%,var(–card));stroke:var(–artery);stroke-width:3}
.casc text{fill:var(–ink);font-size:13px}
.drugs{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.drugs button{border-radius:99px;font-size:.88rem}
.drugs button.on{background:var(–ink);color:var(–paper);border-color:var(–ink)}

/* gantt */
.gantt{display:grid;grid-template-columns:200px repeat(6,1fr);gap:4px 3px;font-size:.88rem;min-width:760px}
.gantt .h{background:var(–ink);color:var(–paper);text-align:center;padding:6px 2px;border-radius:6px;font-weight:600}
.gantt .l{padding:6px 4px;font-weight:700;display:flex;align-items:center}
.gantt .b{border-radius:8px;padding:5px 8px;color:#fff;font-weight:600;font-size:.82rem;display:flex;align-items:center;min-height:34px;background:var(–artery);position:relative;overflow:hidden}
.gantt .b::after{content:””;position:absolute;inset:0;background:linear-gradient(100deg,transparent 30%,rgba(255,255,255,.28) 50%,transparent 70%);transform:translateX(-100%);animation:sheen 3.6s ease-in-out infinite}
@keyframes sheen{60%,100%{transform:translateX(100%)}}
.gantt .bg{background:repeating-linear-gradient(90deg,var(–soft) 0 100%);border-radius:6px;grid-row:span 1;min-height:34px}

/* vignettes */
.vig{padding:22px}
.vig h3{display:flex;gap:10px;align-items:center}
.vig textarea{width:100%;font:inherit;border:1px solid var(–line);background:var(–soft);color:var(–ink);border-radius:9px;padding:8px 10px;resize:vertical;min-height:54px}
.qa{margin:12px 0}
.qa label{font-weight:700;display:block;margin-bottom:4px;font-size:.95rem}
.ans{display:none;margin-top:6px;padding:9px 12px;border-left:4px solid var(–ok);background:color-mix(in srgb,var(–ok) 11%,var(–card));border-radius:0 9px 9px 0;font-size:.94rem}
.vig.rev .ans{display:block}
.grade{display:none;gap:6px;margin-top:6px}
.vig.rev .grade{display:flex}
.grade button.y.on{background:var(–ok);border-color:var(–ok)}
.grade button.n.on{background:var(–artery)}
.vrow{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.ring{display:flex;align-items:center;gap:14px}
footer{padding:50px 0 70px;color:var(–muted);font-size:.9rem}
.res{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:12px}
.res a{display:block;text-decoration:none;color:var(–ink);background:var(–card);border:1px solid var(–line);border-radius:12px;padding:14px;transition:border-color .15s,transform .15s}
.res a:hover{border-color:var(–artery);transform:translateY(-2px)}
.res b{display:block;font-family:“Iowan Old Style”,Palatino,Georgia,serif;margin-bottom:2px}
.res span{font-size:.88rem;color:var(–muted)}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
.three{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
@media(max-width:860px){.three{grid-template-columns:1fr}}
.tn{stroke-width:1.4;stroke:var(–line)}
.tn.grp{fill:var(–ink)}
.tn.sym{fill:color-mix(in srgb,var(–vein) 14%,var(–card));stroke:var(–vein)}
.tn.cond{fill:color-mix(in srgb,var(–vein) 7%,var(–card));stroke:var(–vein);stroke-dasharray:4 3}
.tn.dx{fill:color-mix(in srgb,var(–fat) 26%,var(–card));stroke:var(–fat);cursor:pointer}
.tn.dx:hover{stroke:var(–artery)}
.tn.on{stroke:var(–artery);stroke-width:3}
.tt{font-size:11.5px;fill:var(–ink);pointer-events:none;font-weight:600}
.tt.w{fill:var(–paper)}
.te{fill:none;stroke:var(–muted);stroke-width:1.6}
.te.on{stroke:var(–artery);stroke-width:3.2;stroke-dasharray:7 5;animation:flow .8s linear infinite}
.dxp{display:grid;grid-template-columns:100px 1fr;gap:16px;align-items:start}
@media(max-width:600px){.dxp{grid-template-columns:1fr}}
.casl{list-style:none;padding:0;margin:0}
.casl li{display:grid;grid-template-columns:22px 1fr;gap:8px;padding:7px 0;border-bottom:1px solid var(–line);opacity:.38;transition:opacity .3s}
.casl li.on{opacity:1}
.casl li i{width:14px;height:14px;border-radius:50%;background:var(–line);margin-top:5px;transition:background .3s}
.casl li.on i{background:var(–artery)}
.casl li span{font-size:.92rem;color:var(–muted)}
.stb{display:grid;grid-template-columns:38px 1fr 28px;gap:8px;align-items:center;font-size:.84rem;margin:3px 0;font-variant-numeric:tabular-nums}
.stb .tr{height:14px;background:var(–soft);border:1px solid var(–line);border-radius:7px;position:relative;overflow:hidden}
.stb .tr::before{content:””;position:absolute;left:50%;top:0;bottom:0;width:2px;background:var(–muted);opacity:.55}
.stb .fl{position:absolute;top:0;bottom:0;transition:left .45s,width .45s,background .3s}
.ccs{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
@media(max-width:860px){.ccs{grid-template-columns:1fr 1fr}}
.ccs .card{padding:14px}
.life{display:grid;grid-template-columns:repeat(5,1fr);gap:12px}
@media(max-width:860px){.life{grid-template-columns:1fr 1fr}}
.life .card{padding:12px;text-align:center;font-size:.88rem}
.gtn{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
@media(max-width:700px){.gtn{grid-template-columns:1fr}}
.gtn .s{border:2px solid var(–line);border-radius:12px;padding:12px;transition:border-color .3s,background .3s;font-size:.93rem}
.gtn .s.on{border-color:var(–artery);background:color-mix(in srgb,var(–artery) 8%,var(–card))}
.sl{display:grid;grid-template-columns:100px 1fr 58px;gap:8px;align-items:center;margin:6px 0;font-size:.9rem}
.mx td,.mx th{text-align:center}
.mx td:first-child,.mx th:first-child{text-align:left}
.mx .up{background:color-mix(in srgb,var(–artery) 18%,var(–card));font-weight:700}
.mx .dn{background:color-mix(in srgb,var(–vein) 22%,var(–card));font-weight:700}
.mx .eq{color:var(–muted)}
.pstrip svg{width:100%;display:block}
.tgrp,.tcg{flex-wrap:wrap}
.ladbox{cursor:pointer}
.ladbox rect{transition:fill .2s,stroke .2s}
.ladbox.on rect{stroke:var(–artery);stroke-width:3}
</style>

</head>
<body>
<header class="top">
  <div class="wrap bar">
    <a class="brand" href="#top"><i></i>CAD study guide</a>
    <nav id="nav"><a href="#chest">Chest pain</a><a href="#ischemia">Ischemia</a><a href="#patho">Pathophysiology</a><a href="#infarct">Infarct clock</a><a href="#present">Presentation</a><a href="#angtypes">Angina types</a><a href="#territory">ECG territories</a><a href="#ecglogic">ECG lab</a><a href="#triage">Troponin</a><a href="#workup">Workup</a><a href="#angina">Stable angina</a><a href="#acsnow">ACS first hour</a><a href="#manage">Drugs</a><a href="#longterm">After discharge</a><a href="#compl">Complications</a><a href="#cxsigns">Signs</a><a href="#vignettes">Vignettes</a><a href="#updates">Book vs guidelines</a><a href="#visuals">Visuals</a></nav>
  </div>
  <div id="prog"></div>
</header>

<main>
<!-- HERO -->
<section id="top" class="hero">
  <div class="wrap hero-grid">
    <div>
      <h1>Coronary artery disease, from foam cell to rupture</h1>
      <p class="lead">A Step 1 guide you can poke at. Change the rhythm and watch the heart, the coronary tree and the monitor respond together. Then scroll through the lesion, the infarct, the ECG, the drugs and the complications, and finish with six vignettes.</p>
      <div class="ctl" id="rhythmBtns" role="group" aria-label="Rhythm">
        <button data-m="normal" class="on">Normal sinus</button>
        <button data-m="stdep">Ischemia (ST depression)</button>
        <button data-m="stemi">Anterior STEMI</button>
        <button data-m="tinv">T inversion</button>
        <button data-m="vf">Ventricular fibrillation</button>
      </div>
      <div class="hr-row"><label for="hrIn" class="muted">Heart rate</label><input id="hrIn" type="range" min="40" max="160" value="72"><b id="hrOut" style="min-width:3ch">72</b></div>
      <p id="rhythmNote"></p>
    </div>
    <div class="heart-wrap">
      <div id="heroHeart"></div>
      <div class="monitor" aria-label="Simulated ECG monitor">
        <div class="mon-head"><span id="monLead">Lead V3, simulated</span><span><b id="monHR">72</b> bpm</span></div>
        <canvas id="monitor"></canvas>
      </div>
    </div>
  </div>
</section>

<!-- CHEST PAIN -->

<section id="chest">
  <div class="wrap">
    <h2>Start with the chest pain: the textbook decision tree, made clickable</h2>
    <p class="lead">This follows the differential in your textbook (page 63). Click any tan diagnosis at the bottom of the tree. The path from the root lights up, and the panel explains why each feature points there.</p>
    <div class="two">
      <div class="card">
        <h3>What “angina” means</h3>
        <p><b>Angina pectoris</b> comes from the Latin <i>angere</i> (to strangle) and <i>pectus</i> (chest): a strangling of the chest. Patients describe <b>pressure</b> or a <b>crushing</b> sensation behind the sternum. Pain that is stabbing, positional or sharp is less likely to be ischemic.</p>
        <p><b>Acute coronary syndrome (ACS)</b> is a group of conditions caused by a sudden, unpredictable disruption of coronary blood flow. It is a continuum: ischemia without necrosis (unstable angina), then infarction (NSTEMI, STEMI).</p>
        <p class="pearl">Logic to hold on to: the more complete and the longer the occlusion, the deeper the necrosis, and the more the ECG and troponin change.</p>
      </div>
      <div class="card"><h3>ACS is a continuum</h3><svg id="contSvg" viewBox="0 0 540 250" style="width:100%" role="img" aria-label="Continuum from stable angina to STEMI"></svg></div>
    </div>
    <div class="card algo" style="margin-top:22px"><svg id="treeSvg" viewBox="0 0 1100 440" role="img" aria-label="Chest pain differential diagnosis tree"></svg></div>
    <div class="card" style="margin-top:16px"><div class="dxp"><svg id="dxIcon" viewBox="0 0 80 80" width="96" height="96" aria-hidden="true"></svg>
      <div><h3 id="dxT">Choose a diagnosis</h3><p id="dxKey" class="muted" style="margin-top:0">Click a tan box in the tree. Features in blue are the history and examination clues that lead there.</p>
      <dl class="kv"><dt>Why</dt><dd id="dxWhy">The logic behind the clue appears here.</dd><dt>First tests</dt><dd id="dxTest">–</dd></dl><span class="chip" id="dxDanger">–</span></div></div></div>

```
<h3 style="margin-top:34px">Risk factors, and how each one hurts the artery</h3>
<p class="muted" style="margin-top:0">Click factors to switch them on. The chart estimates (illustratively) how much sooner a plaque becomes flow-limiting.</p>
<div class="two">
  <div class="card"><h4>Modifiable</h4><div class="drugs" id="rfMod"></div></div>
  <div class="card"><h4>Non-modifiable</h4><div class="drugs" id="rfNon"></div></div>
</div>
<div class="grid-side" style="margin-top:16px;grid-template-columns:1fr 1fr">
  <div class="card"><p class="pearl" id="rfMech" style="margin-top:0">Select a risk factor to see its mechanism.</p>
    <p class="muted" style="font-size:.88rem;margin-bottom:0">Chronic stable angina list in the textbook: hypertension, hypercholesterolemia, smoking, family history of premature CAD, diabetes.</p></div>
  <div class="card"><svg id="rfChart" viewBox="0 0 520 240" style="width:100%" role="img" aria-label="Plaque growth with age under chosen risk factors"></svg><p id="rfOut" style="margin:0;font-weight:700"></p></div>
</div>
```

  </div>
</section>

<!-- ISCHEMIA -->

<section id="ischemia">
  <div class="wrap">
    <h2>Ischemia: the order in which the heart fails</h2>
    <p class="lead">When flow stops, the heart does not just hurt. It fails in a fixed order, and the pain comes late. Drag the clock and watch the left ventricle, the ECG and the list respond.</p>
    <div class="card">
      <div class="lab-top"><div><label for="casRange">Time since flow was interrupted</label> <output id="casOut" style="min-width:5ch"></output></div><input id="casRange" type="range" min="0" max="100" value="0"><button id="casPlay" class="primary">Play</button></div>
      <div class="lab-grid" style="grid-template-columns:260px 1fr;margin-top:16px">
        <div><canvas id="lvCv" style="height:240px;background:var(--soft);border-radius:12px" aria-label="Short-axis view of the left ventricle contracting"></canvas>
          <canvas id="casEcg" style="height:80px;background:var(--mon);border-radius:9px;margin-top:8px" aria-label="Simulated ECG"></canvas></div>
        <div><ul class="casl" id="casL"></ul><p style="margin:10px 0 0"><span class="chip" id="casPain">No pain yet</span></p></div>
      </div>
    </div>

```
<h3 style="margin-top:30px">Other ways to unbalance supply and demand</h3>
<p class="muted" style="margin-top:0">The textbook lists non-atheromatic causes of angina. Each one pushes either the demand side or the supply side.</p>
<div class="three">
  <div class="card"><svg viewBox="0 0 200 130" style="width:100%" aria-hidden="true"><path d="M30 110 V40 C30 20 80 16 100 40 C120 16 170 20 170 40 V110" fill="#F2C3CB" stroke="#A04058" stroke-width="2"/><path d="M70 62 L100 100 L130 62" fill="none" stroke="#7A1D33" stroke-width="5"/><path d="M85 36 L100 54 L115 36" fill="#C11B34" opacity=".8"/><path d="M12 24 H30 M170 24 H188" stroke="#15212F" stroke-width="2.5" marker-end=""/><text x="100" y="124" text-anchor="middle" font-size="11" fill="var(--muted)">narrow aortic valve</text></svg>
    <h4>Aortic stenosis</h4><p style="font-size:.92rem;margin:0">Pressure overload thickens the LV, so wall tension and O₂ demand rise. Compressed coronaries and a low diastolic pressure cut supply. Exertional angina is a late symptom, with syncope and dyspnea.</p></div>
  <div class="card"><svg viewBox="0 0 200 130" style="width:100%" aria-hidden="true"><path d="M100 118 C30 90 24 30 70 22 C90 18 100 30 100 30 C100 30 110 18 130 22 C176 30 170 90 100 118Z" fill="#E58AA0" stroke="#A04058" stroke-width="2"/><path d="M96 28 C84 50 84 80 96 104 L124 100 C116 76 118 50 124 28Z" fill="#8E2640"/><path d="M130 40 L150 30 M130 50 L156 44" stroke="#2E5C8A" stroke-width="3" marker-end=""/><text x="100" y="128" text-anchor="middle" font-size="11" fill="var(--muted)">thick septum narrows the outflow</text></svg>
    <h4>Hypertrophic cardiomyopathy</h4><p style="font-size:.92rem;margin:0">A thickened septum obstructs the LV outflow, so the ventricle works harder against it. Hypertrophy raises demand while compressed intramural vessels limit supply.</p></div>
  <div class="card"><svg viewBox="0 0 200 130" style="width:100%" aria-hidden="true"><path d="M10 70 C50 40 90 100 130 70 C150 56 170 60 190 70" fill="none" stroke="#C4283F" stroke-width="30" stroke-linecap="round" opacity=".85"/><g fill="#F8D6DB" stroke="#C4283F" stroke-width="1.5"><ellipse cx="40" cy="62" rx="9" ry="6"/><ellipse cx="80" cy="82" rx="9" ry="6"/><ellipse cx="120" cy="72" rx="9" ry="6"/><ellipse cx="160" cy="64" rx="9" ry="6"/></g><text x="100" y="124" text-anchor="middle" font-size="11" fill="var(--muted)">pale, thin red cells carry little O₂</text></svg>
    <h4>Anemia</h4><p style="font-size:.92rem;margin:0">Fewer red cells means less O₂ per mL of blood, so the same flow delivers less. The heart compensates with a faster rate, which raises demand and shortens diastole.</p></div>
</div>
```

  </div>
</section>

<!-- PATHOPHYSIOLOGY -->

<section id="patho">
  <div class="wrap">
    <h2>Pathophysiology: how a vessel wall becomes a plaque</h2>
    <p class="lead">Step through the seven stages. The cross-section changes as the lesion grows, and the readout tells you when symptoms appear.</p>
    <div class="grid-side">
      <div class="card">
        <svg id="artSvg" viewBox="0 0 300 300" role="img" aria-label="Animated cross-section of a coronary artery at each stage of atherosclerosis">
          <defs>
            <radialGradient id="bloodG" cx="50%" cy="40%" r="70%"><stop offset="0" stop-color="#E8283F"/><stop offset="1" stop-color="#A30F25"/></radialGradient>
            <radialGradient id="thrG" cx="45%" cy="40%" r="70%"><stop offset="0" stop-color="#8A1830"/><stop offset="1" stop-color="#3A0610"/></radialGradient>
            <clipPath id="lumClip"><circle id="lumClipC" cx="150" cy="150" r="80"/></clipPath>
            <clipPath id="wallClip"><circle cx="150" cy="150" r="88"/></clipPath>
          </defs>
          <circle cx="150" cy="150" r="143" fill="#EBD5C5"/>
          <circle cx="150" cy="150" r="143" fill="none" stroke="#CDAE98" stroke-dasharray="2 6"/>
          <circle cx="150" cy="150" r="120" fill="#C9667A"/>
          <circle cx="150" cy="150" r="108" fill="none" stroke="#B04C67" stroke-width="1.5" stroke-dasharray="10 5"/>
          <circle cx="150" cy="150" r="94" fill="none" stroke="#F6E6BB" stroke-width="3"/>
          <circle id="intima" cx="150" cy="150" r="91" fill="#F2C9C5"/>
          <g clip-path="url(#wallClip)">
            <ellipse id="core" cx="150" cy="215" rx="40" ry="14" fill="#E9B93A" stroke="#B88A12" stroke-width="1.5" opacity="0"/>
            <g id="clefts" opacity="0" stroke="#9A7208" stroke-width="1.4" stroke-linecap="round">
              <line x1="120" y1="215" x2="132" y2="205"/><line x1="140" y1="222" x2="152" y2="209"/><line x1="160" y1="224" x2="170" y2="211"/><line x1="176" y1="216" x2="186" y2="208"/>
            </g>
            <g id="foam"></g>
          </g>
          <circle id="lumen" cx="150" cy="150" r="80" fill="url(#bloodG)" stroke="#F7DAD2" stroke-width="3"/>
          <g id="thr" clip-path="url(#lumClip)" opacity="0"><circle cx="150" cy="130" r="60" fill="url(#thrG)"/><g id="plts"></g></g>
          <g id="ldl"></g>
          <g id="rupt" opacity="0">
            <path d="M126 176 L136 170 L143 180 L152 168 L160 181 L170 171 L178 177" fill="none" stroke="#fff" stroke-width="2.4" stroke-linejoin="round"/>
            <circle cx="140" cy="184" r="4" fill="#E9B93A"/><circle cx="154" cy="188" r="3" fill="#E9B93A"/><circle cx="166" cy="183" r="4.5" fill="#E9B93A"/>
          </g>
          <text x="150" y="291" text-anchor="middle" font-size="11" fill="#6b5c52" opacity="0">adventitia</text>
        </svg>
        <div class="legend">
          <span><i style="background:#C11B34"></i>Lumen (blood)</span><span><i style="background:#E9B93A"></i>Lipid core</span>
          <span><i style="background:#F4DDA0;border:1px solid #C79A2E"></i>Foam cell</span><span><i style="background:#F2C9C5"></i>Intima / fibrous cap</span>
          <span><i style="background:#5A0A18"></i>Thrombus</span><span><i style="background:#C9667A"></i>Media</span>
        </div>
      </div>
      <div class="card">
        <div class="steps" id="stageBtns"></div>
        <h3 id="stTitle"></h3>
        <p id="stText"></p>
        <p style="display:flex;gap:8px;flex-wrap:wrap"><span class="chip" id="stSten"></span><span class="chip" id="stState"></span></p>
        <p class="pearl" id="stPearl"></p>
        <button id="stPlay" class="primary">Play the sequence</button>
      </div>
    </div>

```
<div class="chain" aria-label="Cascade from risk factors to acute coronary syndrome">
  <div class="n"><b>Risk factors</b>HTN, smoking, diabetes, LDL, age, family history</div>
  <div class="n"><b>Endothelial injury</b>↑ permeability, VCAM-1 expression, ↓ NO</div>
  <div class="n"><b>Oxidized LDL</b>trapped in the intima, attracts monocytes</div>
  <div class="n"><b>Foam cells</b>macrophages swallow oxLDL: fatty streak</div>
  <div class="n"><b>Fibrous plaque</b>PDGF and TGF-β pull in smooth muscle that makes collagen</div>
  <div class="n"><b>Rupture, then ACS</b>MMPs thin the cap, thrombus forms</div>
</div>

<div class="card" style="margin-top:28px">
  <h3>Stenosis lab: why angina is exertional</h3>
  <p class="muted" style="margin-top:0">Drag the stenosis. Resting flow holds steady until the lesion is severe, but the extra flow the heart can call on during exercise is used up first. This is a teaching model, not patient data.</p>
  <div class="lab-top">
    <div><label for="sten">Diameter stenosis</label> <output id="stenVal">0%</output></div>
    <input id="sten" type="range" min="0" max="99" value="0" aria-label="Diameter stenosis">
    <div class="seg" id="exSeg"><button id="bRest" class="on">Rest</button><button id="bEx">Exercise</button></div>
  </div>
  <div class="steps" style="margin:10px 0 0" id="stPresets"><button data-v="30">30%</button><button data-v="50">50%</button><button data-v="70">70%</button><button data-v="90">90%</button><button data-v="99">99%</button></div>
  <div class="lab-grid">
    <canvas id="vessel" aria-label="Animated blood flow through a narrowed artery"></canvas>
    <div>
      <div class="muted" style="font-size:.86rem">Maximum flow the vessel can deliver</div>
      <div class="bar2"><i id="barMax" style="width:0"></i><u id="barDem"></u></div>
      <div class="muted" style="font-size:.8rem;margin-top:-6px">Red line is what the myocardium needs right now</div>
      <canvas id="miniEcg" style="margin-top:10px" aria-label="Simulated ECG"></canvas>
      <p style="margin:10px 0 0"><span class="chip grn" id="labChip">Perfusion adequate</span></p>
    </div>
  </div>
  <p id="labMsg" style="margin-bottom:0"></p>
</div>
```

  </div>
</section>

<!-- INFARCT -->

<section id="infarct">
  <div class="wrap">
    <h2>The infarct clock: what the tissue looks like, and what breaks when</h2>
    <p class="lead">Drag through time after an untreated transmural infarct. Gross specimen and microscopy are schematic. The complications that peak in each window light up on the right.</p>
    <div class="card inf-grid">
      <div>
        <div class="pics">
          <figure><svg id="grossSvg" viewBox="0 0 300 200" role="img" aria-label="Schematic short-axis slice of the heart with infarct"></svg><figcaption>Gross, short axis (schematic)</figcaption></figure>
          <figure><svg id="histSvg" viewBox="0 0 300 200" role="img" aria-label="Schematic histology"></svg><figcaption>Microscopy (schematic, H&amp;E-like)</figcaption></figure>
        </div>
        <div style="margin-top:14px"><input id="infRange" type="range" min="0" max="5" step="1" value="0" aria-label="Time since infarct"></div>
        <div class="tick"><span>0–4 h</span><span>4–24 h</span><span>1–3 d</span><span>3–7 d</span><span>7–14 d</span><span>2 wk+</span></div>
      </div>
      <div>
        <h3 id="infTitle"></h3>
        <dl class="kv"><dt>Gross</dt><dd id="infGross"></dd><dt>Microscopy</dt><dd id="infMicro"></dd><dt>Why it matters</dt><dd id="infWhy"></dd></dl>
        <div style="font-weight:700;margin-bottom:6px">Complications at risk in this window</div>
        <div id="infRisk" style="display:flex;gap:6px;flex-wrap:wrap"></div>
        <p class="pearl" id="infPearl" style="margin-top:14px"></p>
      </div>
    </div>
  </div>
</section>

<!-- PRESENTATION -->

<section id="present">
  <div class="wrap">
    <h2>Clinical presentation, with the mechanism for each finding</h2>
    <p class="lead">Five syndromes sit on one spectrum of coronary obstruction. The drawings show the lumen in each.</p>
    <div class="xs"><table class="tbl" id="synTbl">
      <thead><tr><th>Syndrome</th><th>Lumen</th><th>Pain pattern</th><th>ECG</th><th>Troponin</th><th>Mechanism</th></tr></thead>
      <tbody></tbody>
    </table></div>

```
<div class="two" style="margin-top:22px">
  <div class="card">
    <h3>Where it hurts, and why</h3>
    <div class="pain">
      <svg id="painSvg" viewBox="0 0 220 330" role="img" aria-label="Body outline with pain locations">
        <ellipse cx="110" cy="38" rx="27" ry="31" fill="#E9D3C3" stroke="#B89B88"/>
        <path d="M92 66 L92 82 Q60 86 38 100 L22 205 L48 210 L58 150 L60 310 L108 310 L112 200 L116 310 L162 310 L164 150 L174 210 L198 205 L182 100 Q160 86 128 82 L128 66 Z" fill="#EBD9CC" stroke="#B89B88"/>
        <path d="M110 112 C100 98 80 106 86 126 C90 140 104 150 110 158 C116 150 130 140 134 126 C140 106 120 98 110 112 Z" fill="#C9506A" opacity=".85" class="hb"/>
        <circle class="hot" data-k="jaw" cx="110" cy="62" r="7" fill="#B3122D"/>
        <circle class="hot" data-k="chest" cx="106" cy="124" r="10" fill="#B3122D"/>
        <circle class="hot" data-k="arm" cx="160" cy="165" r="8" fill="#B3122D"/>
        <circle class="hot" data-k="rarm" cx="62" cy="165" r="6" fill="#B3122D" opacity=".7"/>
        <circle class="hot" data-k="epi" cx="110" cy="190" r="8" fill="#B3122D"/>
      </svg>
      <div><h4 id="painT">Tap a pulsing dot</h4><p id="painD" class="muted">Cardiac afferents enter the spinal cord at T1–T4, where they converge with somatic fibers from the chest wall, arm, neck and jaw. The brain misreads the source: referred pain.</p></div>
    </div>
  </div>
  <div class="card">
    <h3>Findings and mechanisms</h3>
    <div class="xs"><table class="tbl" style="min-width:0;font-size:.88rem"><thead><tr><th>Finding</th><th>Mechanism</th></tr></thead><tbody id="mechBody"></tbody></table></div>
  </div>
</div>
```

  </div>
</section>

<!-- ANGINA TYPES -->

<section id="angtypes">
  <div class="wrap">
    <h2>Three clinical pictures: stable, vasospastic and acute</h2>
    <p class="lead">The textbook's “diagnostic clues” are really a question about timing. The strips show a day in the life of each pain pattern.</p>
    <div class="three" id="painStrips"></div>
    <div class="xs" style="margin-top:20px"><table class="tbl">
      <thead><tr><th>Feature</th><th>Stable angina</th><th>Prinzmetal (variant)</th><th>ACS (UA, NSTEMI, STEMI)</th></tr></thead>
      <tbody>
        <tr><td>Who</td><td>Atherosclerosis is the commonest cause. Risk factors present.</td><td>Usually females.</td><td>Any age. Atypical (silent MI) in diabetics, elderly and females.</td></tr>
        <tr><td>Pain</td><td>Retrosternal pressure, discomfort or tightness, with or without dyspnea.</td><td>Central chest pain.</td><td>Severe crushing pain radiating to jaw, arms, epigastrium and back.</td></tr>
        <tr><td>Trigger</td><td>Exertion (also cold or a big meal).</td><td>At rest, early morning.</td><td>Crescendo pattern or at rest.</td></tr>
        <tr><td>Duration</td><td>Usually under 10 minutes.</td><td>Episodic.</td><td>30 minutes or more.</td></tr>
        <tr><td>Relief</td><td>Rest or nitroglycerin.</td><td>CCBs or nitrates.</td><td>Not relieved by rest or nitroglycerin.</td></tr>
        <tr><td>ECG</td><td>Usually normal at rest.</td><td>Transient ST elevation.</td><td>ST elevation, ST depression or T inversion.</td></tr>
        <tr><td>Other signs</td><td>Usually none.</td><td>Normal troponin, no fixed stenosis.</td><td>Sweating, pallor, nausea, tachycardia, sense of doom. Hypotension, raised JVP, basal crepitations, S3, edema.</td></tr>
      </tbody></table></div>

```
<h3 style="margin-top:30px">Grading limitation: Canadian Cardiovascular Society classes</h3>
<p class="muted" style="margin-top:0">Harrison and Davidson both grade stable angina by how much activity it takes to provoke pain. It tells you how disabling the disease is.</p>
<div class="ccs" id="ccs"></div>

<div class="card" style="margin-top:26px">
  <h3>Vasospasm lab: a normal-looking artery that squeezes shut</h3>
  <p class="muted" style="margin-top:0">Variant angina has no fixed plaque. Pick a trigger, and watch the lumen and ST segment. Then try the treatments.</p>
  <div class="steps" style="margin:6px 0 10px">
    <button id="vsHyp">Hyperventilation</button><button id="vsCold">Cold pressor test</button><button id="vsErg">Ergometrine challenge</button>
    <button id="vsGtn" class="primary">Give GTN or a CCB</button><button id="vsBB">Give propranolol</button>
  </div>
  <div class="lab-grid"><canvas id="vsCv" style="height:170px;background:var(--soft);border-radius:10px"></canvas><canvas id="vsEcg" style="height:120px;background:var(--mon);border-radius:9px" aria-label="Simulated ECG"></canvas></div>
  <p id="vsMsg" style="margin-bottom:0">Resting state. The artery is open and the ST segment is flat.</p>
</div>
```

  </div>
</section>

<!-- TERRITORIES -->

<section id="territory">
  <div class="wrap">
    <h2>Coronary territories and ECG localization</h2>
    <p class="lead">Pick an artery to see its territory and the leads that light up. Or press Quiz me, read the 12-lead, and name the culprit. The heart is drawn from the front, so the inferior wall sits behind what you see.</p>
    <div class="grid-side">
      <div class="card"><div id="terHeart"></div><p class="muted" style="font-size:.84rem;text-align:center;margin:0">Anterior view, schematic</p></div>
      <div class="card">
        <div class="ter-btns" id="terBtns"><button data-a="LAD" class="sel">LAD</button><button data-a="LCx">LCx</button><button data-a="RCA">RCA</button></div>
        <div style="display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-bottom:8px"><button id="quizBtn" class="primary">Quiz me</button><span class="score" id="quizScore"></span></div>
        <h3 id="terTitle"></h3>
        <dl class="kv"><dt>Supplies</dt><dd id="terSup"></dd><dt>ST elevation</dt><dd id="terLeads"></dd><dt>Reciprocal</dt><dd id="terRec"></dd><dt>Complications</dt><dd id="terCx"></dd></dl>
        <p class="pearl" id="terPearl"></p>
      </div>
    </div>
    <div class="card" style="margin-top:22px;padding:14px">
      <canvas id="ecg12" aria-label="Simulated 12-lead ECG"></canvas>
      <p class="muted" style="font-size:.84rem;margin:8px 4px 0">Shaded leads show ST elevation. Posterior MI appears as ST depression in V1–V3 with tall R waves, confirmed with V7–V9. RV infarct: right-sided leads (V4R).</p>
    </div>
  </div>
</section>

<!-- ECG LOGIC -->

<section id="ecglogic">
  <div class="wrap">
    <h2>ECG logic lab: why a lead sees what it sees</h2>
    <p class="lead">Injured muscle produces an “injury current” that points toward the damaged wall. A lead facing that wall records ST elevation. A lead on the opposite side records the mirror image, ST depression. Pick a wall and watch the leads respond.</p>
    <div class="card">
      <div class="steps" id="regBtns" style="margin-top:0"></div>
      <div class="lab-grid" style="grid-template-columns:1fr 1fr 1fr">
        <div><svg id="frontSvg" viewBox="0 0 300 300" style="width:100%" role="img" aria-label="Frontal plane leads"></svg><p class="muted" style="text-align:center;font-size:.84rem;margin:0">Limb leads (frontal plane)</p></div>
        <div><svg id="transSvg" viewBox="0 0 300 300" style="width:100%" role="img" aria-label="Chest leads in the transverse plane"></svg><p class="muted" style="text-align:center;font-size:.84rem;margin:0">Chest leads (looking up from the feet)</p></div>
        <div><div id="stBars"></div></div>
      </div>
      <p id="ecgWhy" class="pearl" style="margin-bottom:0"></p>
    </div>

```
<div class="two" style="margin-top:22px">
  <div class="card">
    <h3>Evolution of a STEMI</h3>
    <p class="muted" style="margin-top:0">The textbook strip, animated. Drag through time.</p>
    <canvas id="evoCv" style="height:150px;background:var(--mon);border-radius:10px"></canvas>
    <input id="evoRange" type="range" min="0" max="4" step="1" value="0" style="margin-top:10px">
    <div class="tick"><span>Onset</span><span>&lt; 1 h</span><span>After Rx</span><span>24 h</span><span>Days to months</span></div>
    <h4 id="evoT" style="margin-top:12px"></h4><p id="evoX" style="margin:0"></p>
  </div>
  <div class="card">
    <h3>Convex or concave?</h3>
    <p class="muted" style="margin-top:0">The textbook stresses ST elevation with <b>upward convexity</b> in MI. Pericarditis has a saddle shape.</p>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
      <div><canvas id="cvx" style="height:110px;background:var(--mon);border-radius:9px"></canvas><b>STEMI: convex (dome)</b></div>
      <div><canvas id="ccv" style="height:110px;background:var(--mon);border-radius:9px"></canvas><b>Pericarditis: concave (saddle)</b></div>
    </div>
    <p style="margin-bottom:0;font-size:.93rem">STEMI is regional and has reciprocal depression. Pericarditis is widespread, with PR depression and no reciprocal change.</p>
  </div>
</div>

<div class="three" style="margin-top:22px">
  <div class="card"><h4>ST elevation (STEMI)</h4><p style="margin:0;font-size:.93rem">More than 1 mm in at least 2 <b>contiguous</b> limb leads, or more than 2 mm in at least 2 contiguous chest leads, with ST depression in the reciprocal leads. “Contiguous” means the leads view the same territory.</p></div>
  <div class="card"><h4>NSTEMI</h4><p style="margin:0;font-size:.93rem">ST depression of 0.5 mm or more in at least 2 contiguous leads, and T-wave inversion over 1 mm in leads with a positive QRS. Troponin is raised. The ECG can also be normal.</p></div>
  <div class="card"><h4>Posterior STEMI</h4><p style="margin:0;font-size:.93rem">ST depression in at least 2 of V1 to V4 and ST elevation of 0.5 mm or more in any of V7 to V9. V1 to V4 look through the heart at the posterior wall, so they see the mirror image.</p></div>
</div>
```

  </div>
</section>

<!-- TRIAGE -->

<section id="triage">
  <div class="wrap">
    <h2>Troponin triage, the impostors, and choosing the test</h2>
    <p class="lead">Three inputs decide the next step in suspected ACS. Set them below, using the rules on page 65 of your textbook.</p>
    <div class="grid-side" style="grid-template-columns:1fr 1fr">
      <div class="card">
        <div class="qa"><label>Symptom onset</label><div class="seg tgrp" data-g="onset"><button data-v="lt3" class="on">Under 3 h ago</button><button data-v="gt3">Over 3 h ago</button></div></div>
        <div class="qa"><label>ECG</label><div class="seg tgrp" data-g="ecg"><button data-v="norm" class="on">Normal</button><button data-v="isch">ST depression or T inversion</button><button data-v="ste">ST elevation</button></div></div>
        <div class="qa"><label>Troponin</label><div class="seg tgrp" data-g="trop"><button data-v="norm" class="on">Normal</button><button data-v="raised">Raised</button><button data-v="vhigh">Very high (above 30 ng/L)</button></div></div>
      </div>
      <div class="card"><span class="chip" id="trChip"></span><h3 id="trT" style="margin-top:8px"></h3><p id="trX"></p><p class="pearl" id="trP" style="margin-bottom:0"></p></div>
    </div>

```
<div class="two" style="margin-top:22px">
  <div class="card">
    <h3>Raised troponin is not always a heart attack</h3>
    <p class="muted" style="margin-top:0">Troponin means myocyte injury, from any cause. The textbook lists these impostors, which tend to show persistently high levels.</p>
    <div class="drugs" id="impost"></div><p id="impMsg" class="pearl" style="margin-bottom:0">Click one to see why it leaks troponin.</p>
  </div>
  <div class="card">
    <h3>Takotsubo: the “broken heart” syndrome</h3>
    <svg viewBox="0 0 360 160" style="width:100%" role="img" aria-label="Normal left ventricle versus takotsubo ballooning">
      <g transform="translate(10 6)"><path d="M70 10 C20 20 14 100 50 140 C70 150 100 140 118 110 C130 70 118 20 70 10Z" fill="#E58AA0" stroke="#85213B" stroke-width="2"/><path d="M70 28 C46 40 44 96 62 120 C84 120 98 90 100 56 C100 40 86 30 70 28Z" fill="#F7E8E8"/><text x="70" y="156" text-anchor="middle" font-size="12" fill="var(--ink)">normal systole</text></g>
      <g transform="translate(190 6)"><path d="M70 10 C20 20 4 70 14 110 C26 150 96 150 124 110 C134 70 120 20 70 10Z" fill="#E58AA0" stroke="#85213B" stroke-width="2"/><path d="M64 30 C60 50 62 66 56 74 C34 84 30 120 56 130 C88 138 112 112 100 78 C90 68 82 52 80 30Z" fill="#F7E8E8"/><text x="70" y="156" text-anchor="middle" font-size="12" fill="var(--ink)">apical ballooning</text></g>
    </svg>
    <p style="margin:6px 0 0;font-size:.93rem">Symptoms and ECG look like STEMI, but the angiogram is normal. A catecholamine surge (often after emotional or physical stress) stuns the apex, which balloons while the base squeezes hard. Its shape resembles a Japanese octopus pot.</p>
  </div>
</div>

<div class="card" style="margin-top:22px">
  <h3>Which test for stable chest pain?</h3>
  <p class="muted" style="margin-top:0">From the textbook: stress tests are functional (they reproduce symptoms and show ST depression), CT coronary angiography is anatomical, and invasive angiography is the gold standard.</p>
  <div class="lab-grid" style="grid-template-columns:1fr 1.2fr">
    <div>
      <div class="qa"><label>Is this ACS?</label><div class="seg tcg" data-g="acs"><button data-v="no" class="on">No, stable</button><button data-v="yes">Yes</button></div></div>
      <div class="qa"><label>Pretest probability of CAD</label><div class="seg tcg" data-g="pre"><button data-v="low" class="on">Low</button><button data-v="high">Intermediate or high</button></div></div>
      <div class="qa"><label>Can exercise, and baseline ECG is normal</label><div class="seg tcg" data-g="ex"><button data-v="yes" class="on">Yes</button><button data-v="no">No</button></div></div>
    </div>
    <div><h4 id="tcT"></h4><p id="tcX"></p><svg id="tcSvg" viewBox="0 0 420 70" style="width:100%" aria-hidden="true"></svg></div>
  </div>
</div>
```

  </div>
</section>

<!-- WORKUP -->

<section id="workup">
  <div class="wrap">
    <h2>Workup: which test, what you expect, and why</h2>
    <p class="lead">Drag the clock to see which marker is detectable at each hour. Switch on re-infarction to see why CK-MB still has a job.</p>
    <div class="card">
      <svg id="bioSvg" viewBox="0 0 900 330" style="width:100%" role="img" aria-label="Cardiac biomarker curves"></svg>
      <div style="display:grid;grid-template-columns:1fr auto;gap:16px;align-items:center;margin-top:6px">
        <div><input id="bioRange" type="range" min="0" max="1000" value="120" aria-label="Time since symptom onset"></div>
        <label style="display:flex;gap:8px;align-items:center"><input type="checkbox" id="reinf"> Re-infarction on day 4</label>
      </div>
      <p id="bioMsg" style="margin:8px 0 0"></p>
    </div>

```
<div class="xs" style="margin-top:22px"><table class="tbl">
  <thead><tr><th>Test</th><th>Why we order it</th><th>What you expect</th></tr></thead>
  <tbody>
    <tr><td>12-lead ECG</td><td>First test, within 10 min of arrival. Sorts STEMI from the rest.</td><td>ST elevation: transmural injury. ST depression or T inversion: subendocardial ischemia. Q waves: old transmural infarct.</td></tr>
    <tr><td>Troponin I / T</td><td>Detects myocyte necrosis. Most sensitive and specific marker.</td><td>Normal in unstable angina, raised in NSTEMI and STEMI. Repeat at 3–6 h.</td></tr>
    <tr><td>CK-MB</td><td>Returns to normal in 48–72 h, so a second rise suggests reinfarction.</td><td>Raised 4–6 h, peak around 24 h.</td></tr>
    <tr><td>Echocardiogram</td><td>Shows regional wall motion and complications. Gives EF.</td><td>Akinetic segment in the culprit territory. Look for MR, VSD, effusion, thrombus.</td></tr>
    <tr><td>Stress test</td><td>Stable chest pain, to provoke supply-demand mismatch.</td><td>Exertional ST depression of 1 mm or more, or a new wall-motion defect.</td></tr>
    <tr><td>Coronary CTA</td><td>Rules out disease when pretest probability is low to intermediate.</td><td>Calcified or non-calcified plaque, degree of stenosis.</td></tr>
    <tr><td>Cardiac catheterization</td><td>Gold standard for anatomy. Treats at the same time.</td><td>Culprit stenosis or thrombus, then PCI or referral for CABG.</td></tr>
  </tbody>
</table></div>

<div class="two" style="margin-top:22px">
  <div class="card">
    <h3>Pharmacologic stress and coronary steal</h3>
    <p class="muted" style="margin-top:0">Adenosine and dipyridamole dilate healthy arterioles but a stenosed branch is already maximally dilated, so blood is diverted away from it.</p>
    <svg id="stealSvg" viewBox="0 0 420 210" style="width:100%" role="img" aria-label="Coronary steal diagram"></svg>
    <button id="stealBtn" class="primary">Give adenosine</button>
    <p id="stealMsg" class="muted" style="margin-bottom:0"></p>
  </div>
  <div class="card">
    <h3>Which stress test?</h3>
    <div class="xs"><table class="tbl" style="min-width:0;font-size:.9rem"><thead><tr><th>Patient</th><th>Choice</th><th>How it works</th></tr></thead>
    <tbody>
      <tr><td>Can exercise, normal baseline ECG</td><td>Treadmill ECG</td><td>Exercise raises HR and contractility, so demand rises past a fixed supply.</td></tr>
      <tr><td>Can exercise, abnormal ECG (LBBB, paced, digoxin)</td><td>Exercise plus echo or nuclear imaging</td><td>Imaging detects wall-motion or perfusion defects when ST changes are unreliable.</td></tr>
      <tr><td>Cannot exercise</td><td>Adenosine, dipyridamole or regadenoson</td><td>Coronary steal. Avoid in asthma or COPD with bronchospasm.</td></tr>
      <tr><td>Cannot exercise, vasodilator contraindicated</td><td>Dobutamine</td><td>β1 agonist raises HR and contractility, so demand rises.</td></tr>
    </tbody></table></div>
  </div>
</div>
```

  </div>
</section>

<!-- CHRONIC ANGINA -->

<section id="angina">
  <div class="wrap">
    <h2>Chronic stable angina: a treatment ladder you can reason out</h2>
    <p class="lead">Every step lowers demand, raises supply, or both. Learn the seesaw first, and the drug order becomes logical rather than memorized.</p>

```
<h3>Lifestyle and the GTN protocol</h3>
<div class="life" id="life"></div>
<div class="card" style="margin-top:16px">
  <h4>Using the GTN spray (textbook protocol)</h4>
  <div class="gtn" id="gtn"></div>
  <div class="vrow" style="margin-top:12px"><button id="gtnGo" class="primary">Run the protocol (sped up)</button><span class="muted" id="gtnMsg"></span></div>
  <div class="bar2" style="margin-top:12px"><i id="gtnBar" style="width:0;background:var(--artery)"></i></div>
</div>

<h3 style="margin-top:34px">The supply–demand seesaw</h3>
<p class="muted" style="margin-top:0">Set a patient with a 70% stenosis, move them into exertion, then add drugs. The beam tilts toward the heavier side. This is a teaching model, not patient data.</p>
<div class="card">
  <svg id="seeSvg" viewBox="0 0 400 210" style="width:100%;max-width:560px;display:block;margin:0 auto" role="img" aria-label="Seesaw balancing oxygen demand against supply"></svg>
  <p style="text-align:center;margin:0"><span class="chip" id="seeChip"></span></p>
  <div class="grid-side" style="grid-template-columns:1fr 1fr;margin-top:14px">
    <div>
      <div class="sl"><label>Heart rate</label><input type="range" id="sHR" min="50" max="160" value="70"><output id="oHR"></output></div>
      <div class="sl"><label>Contractility</label><input type="range" id="sC" min="60" max="200" value="100"><output id="oC"></output></div>
      <div class="sl"><label>Wall tension</label><input type="range" id="sT" min="60" max="200" value="100"><output id="oT"></output></div>
      <div class="sl"><label>Stenosis</label><input type="range" id="sS" min="0" max="95" value="70"><output id="oS"></output></div>
      <div class="sl"><label>Hemoglobin</label><input type="range" id="sH" min="5" max="16" value="14"><output id="oH"></output></div>
    </div>
    <div>
      <div class="steps" id="seePre" style="margin-top:0"></div>
      <div class="muted" style="font-size:.88rem;margin:8px 0 4px">Add drugs</div>
      <div class="drugs" id="seeDr" style="margin-top:0"></div>
      <p id="seeMsg" class="pearl"></p>
    </div>
  </div>
</div>

<h3 style="margin-top:34px">Stepwise anti-anginal therapy</h3>
<p class="muted" style="margin-top:0">Click a step. Each step is added only if angina persists.</p>
<div class="card"><svg id="ladSvg" viewBox="0 0 900 300" style="width:100%;min-width:640px" role="img" aria-label="Staircase of anti-anginal drug steps"></svg>
  <div class="xs"><p class="pearl" id="ladInfo" style="margin-bottom:0"></p></div></div>
<div class="xs" style="margin-top:16px"><table class="tbl mx" id="mxTbl"></table></div>
<p class="muted" style="font-size:.88rem">Arrows show the effect on each determinant of oxygen balance. Red up raises the value, blue down lowers it.</p>

<h3 style="margin-top:34px">Secondary prevention and comorbidities</h3>
<div class="three">
  <div class="card"><h4>Antiplatelet</h4><p style="margin:0;font-size:.93rem"><b>Aspirin 75 mg daily</b> (or clopidogrel). Low-dose COX-1 blockade cuts TXA₂ and platelet aggregation, so a ruptured plaque is less likely to become a thrombus.</p></div>
  <div class="card"><h4>Statin</h4><p style="margin:0;font-size:.93rem"><b>Atorvastatin, simvastatin or rosuvastatin</b>, even when cholesterol is normal. Benefit comes from LDL lowering and plaque stabilization: a smaller core and a thicker cap.</p></div>
  <div class="card"><h4>Comorbidities</h4><p style="margin:0;font-size:.93rem"><b>Hypertension:</b> aim for 130/80 or lower. <b>Diabetes:</b> ACE inhibitor (protects the kidney and the remodeling ventricle). Also weight, smoking and alcohol.</p></div>
</div>

<h3 style="margin-top:34px">Revascularization: opening or bypassing the blockage</h3>
<div class="card"><h4>When to consider it</h4>
  <div class="drugs" style="margin:6px 0"><span class="chip red">Left main or proximal LAD disease</span><span class="chip red">2–3 vessel disease with impaired LV function</span><span class="chip red">Limiting angina despite optimal medical therapy</span><span class="chip red">Large area (over 10%) of myocardium at risk</span></div></div>
<div class="two" style="margin-top:16px">
  <div class="card"><h4>PCI: balloon and stent</h4>
    <canvas id="pciCv" style="height:170px;background:var(--soft);border-radius:10px"></canvas>
    <div class="steps" id="pciBtns" style="margin:10px 0 6px"></div><p id="pciTxt" class="muted" style="margin:0"></p></div>
  <div class="card"><h4>CABG: grafts that bypass the blockage</h4>
    <div id="cabgHeart"></div><p class="muted" style="margin:0;font-size:.9rem">The left internal mammary artery (usually to the LAD) is the commonest and longest-lasting graft. Saphenous vein grafts connect the aorta to the other vessels.</p></div>
</div>
<div class="card" style="margin-top:16px">
  <h4>PCI or CABG? Tick what applies</h4>
  <div class="drugs" id="pcSel"></div>
  <div class="lab-grid" style="grid-template-columns:1fr 1.2fr"><svg id="pcBar" viewBox="0 0 300 70" style="width:100%" aria-hidden="true"></svg><p id="pcOut" style="margin:0"></p></div>
  <p class="muted" style="font-size:.86rem;margin-bottom:0">PCI may use a drug-eluting stent coated with sirolimus or paclitaxel to prevent neointimal hyperplasia.</p>
</div>
```

  </div>
</section>

<!-- ACS NOW -->

<section id="acsnow">
  <div class="wrap">
    <h2>ACS in the first hour: MONA, then decide how to reperfuse</h2>
    <p class="lead">Hospitalize, give immediate therapy, then split by the ECG. The reasons matter as much as the order.</p>
    <div class="xs"><table class="tbl">
      <thead><tr><th>Letter</th><th>Textbook</th><th>Logic</th><th>Watch out</th></tr></thead>
      <tbody>
        <tr><td>M: Morphine</td><td>IV opiate analgesia.</td><td>Relieves pain, calms the sympathetic surge, and dilates veins so preload and demand fall.</td><td>Hypotension, nausea, respiratory depression. It may slow absorption of oral antiplatelets.</td></tr>
        <tr><td>O: Oxygen</td><td>High-flow oxygen. Contraindicated in COPD.</td><td>Raises O₂ content when the myocardium is short of supply.</td><td>Current ESC and AHA guidance gives oxygen only if SpO₂ is below about 90% or the patient is breathless. In normoxic patients it can vasoconstrict.</td></tr>
        <tr><td>N: Nitroglycerin</td><td>GTN spray.</td><td>Venodilation lowers preload and wall tension. Coronary dilation helps supply.</td><td>Hypotension, RV infarct, recent PDE-5 inhibitor.</td></tr>
        <tr><td>A: Aspirin</td><td>300 mg chewed, or ticagrelor.</td><td>Irreversible COX-1 block stops TXA₂, so platelets stop amplifying the clot. Chewing speeds absorption.</td><td>Bleeding, aspirin allergy.</td></tr>
      </tbody></table></div>

```
<h3 style="margin-top:32px">STEMI: how to reperfuse</h3>
<p class="muted" style="margin-top:0">Set the patient. The textbook wording is “onset under 120 minutes and PCI available”, which in guidelines means first medical contact to PCI within 120 minutes.</p>
<div class="card">
  <div class="lab-grid" style="grid-template-columns:1fr 1.2fr">
    <div>
      <div class="sl"><label>Delay to PCI</label><input id="rpD" type="range" min="30" max="240" value="60" step="5"><output id="rpDo"></output></div>
      <div class="sl"><label>Since onset</label><input id="rpO" type="range" min="0" max="24" value="2" step="1"><output id="rpOo"></output></div>
      <label style="display:flex;gap:8px;align-items:center;margin-top:8px"><input type="checkbox" id="rpC"> Fibrinolysis contraindicated (for example recent bleeding or stroke)</label>
    </div>
    <div><span class="chip" id="rpChip"></span><h3 id="rpT" style="margin-top:8px"></h3><p id="rpX" style="margin-bottom:0"></p></div>
  </div>
  <svg id="rpSvg" viewBox="0 0 700 120" style="width:100%;margin-top:12px" role="img" aria-label="Time is muscle curve"></svg>
  <p class="muted" style="font-size:.84rem;margin:0">Illustrative curve: the earlier the vessel reopens, the more muscle survives. Not patient data.</p>
</div>

<h3 style="margin-top:32px">NSTEMI and unstable angina</h3>
<div class="chain" style="margin-top:12px">
  <div class="n"><b>No ST elevation</b>Treat as NSTE-ACS while troponin is pending</div>
  <div class="n"><b>Anticoagulate and relieve</b>Fondaparinux or LMWH, plus nitrate</div>
  <div class="n"><b>Dual antiplatelets</b>Aspirin plus ticagrelor, clopidogrel or prasugrel</div>
  <div class="n"><b>Calculate GRACE</b>Predicts in-hospital and 6-month mortality</div>
  <div class="n"><b>Medium to high risk</b>Mandated coronary angiography and revascularization</div>
</div>
<div class="two" style="margin-top:16px">
  <div class="card"><h4>GRACE score inputs</h4><div class="drugs" style="margin:6px 0"><span class="chip">Age</span><span class="chip">Heart rate</span><span class="chip">Systolic BP</span><span class="chip">Creatinine</span><span class="chip">Heart failure (Killip class)</span><span class="chip">Cardiac arrest on admission</span><span class="chip">ST-segment deviation</span><span class="chip">Raised cardiac markers</span></div><p class="muted" style="margin-bottom:0;font-size:.9rem">Local logistics decide how fast you angiograph, but STEMI gets primary PCI at once, while NSTEMI and unstable angina get inpatient catheterization as soon as feasible and before discharge.</p></div>
  <div class="card"><h4>Dual antiplatelet therapy: three practical points</h4><ul style="margin:6px 0 0;padding-left:20px"><li>Use a lower dose if bleeding risk is high (HAS-BLED).</li><li>Stop the P2Y12 inhibitor beforehand if going for CABG.</li><li>Add a PPI for GI protection if over 65 or with a history of GERD or ulcer.</li></ul></div>
</div>
```

  </div>
</section>

<!-- MANAGEMENT -->

<section id="manage">
  <div class="wrap">
    <h2>Management: every drug has a target in the pathway</h2>
    <p class="lead">Pick a drug and the step it blocks lights up in the thrombus pathway. Then follow the decision tree for chest pain.</p>
    <div class="card casc">
      <svg id="cascSvg" viewBox="0 0 900 380" role="img" aria-label="Platelet and coagulation pathway with drug targets"></svg>
    </div>
    <div class="drugs" id="drugBtns"></div>
    <p id="drugMsg" class="pearl"></p>

```
<div class="xs" style="margin-top:18px"><table class="tbl">
  <thead><tr><th>Drug</th><th>Rationale from the pathophysiology</th><th>Cautions</th></tr></thead>
  <tbody>
    <tr><td>Aspirin</td><td>Irreversibly blocks COX-1, so platelets stop making TXA2 and aggregate less.</td><td>GI bleeding. Give chewed, immediately.</td></tr>
    <tr><td>Clopidogrel, ticagrelor, prasugrel</td><td>Block the P2Y12 ADP receptor, so GpIIb/IIIa is not activated. Added to aspirin in ACS and after stenting.</td><td>Bleeding. Prasugrel is avoided after stroke or TIA.</td></tr>
    <tr><td>Heparin, enoxaparin</td><td>Activate antithrombin to inhibit Xa and thrombin, limiting clot propagation.</td><td>Bleeding, HIT.</td></tr>
    <tr><td>Nitroglycerin</td><td>NO raises cGMP and dilates veins, lowering preload and wall tension, so demand falls. Also dilates coronaries.</td><td>Avoid in RV infarct, hypotension, and recent PDE-5 inhibitor use.</td></tr>
    <tr><td>β-blockers</td><td>Lower HR and contractility, cutting O2 demand and lengthening diastolic filling. Reduce post-MI mortality.</td><td>Avoid in cocaine intoxication, acute decompensated HF, shock, high-grade block. Avoid nonselective agents in vasospasm.</td></tr>
    <tr><td>High-intensity statin</td><td>Lowers LDL and stabilizes plaque by shrinking the lipid core and thickening the cap.</td><td>Myopathy, raised LFTs.</td></tr>
    <tr><td>ACE inhibitor or ARB</td><td>Reduce afterload and block remodeling of the infarcted ventricle.</td><td>Hyperkalemia, angioedema (ACEi), AKI.</td></tr>
    <tr><td>Eplerenone</td><td>Aldosterone blockade adds mortality benefit after MI with EF 40% or less.</td><td>Hyperkalemia.</td></tr>
    <tr><td>Morphine</td><td>Venodilation and analgesia, used sparingly.</td><td>May mask symptoms and blunt antiplatelet absorption.</td></tr>
    <tr><td>Calcium channel blockers, nitrates</td><td>First-line for vasospastic angina because they relax smooth muscle.</td><td>Short-acting dihydropyridines can cause reflex tachycardia in ACS.</td></tr>
    <tr><td>Ranolazine</td><td>Blocks the late sodium current, reducing Ca overload in chronic angina without changing HR or BP.</td><td>QT prolongation.</td></tr>
  </tbody>
</table></div>

<h3 style="margin-top:34px">Decision tree for chest pain</h3>
<div class="card algo">
  <svg id="algoSvg" viewBox="0 0 960 640" role="img" aria-label="Flowchart for the management of chest pain and acute coronary syndrome"></svg>
</div>
<p class="muted" style="font-size:.88rem">Cutoffs follow current ACC/AHA teaching: door-to-balloon 90 min, transfer-based reperfusion within 120 min, fibrinolysis within 12 h of symptom onset. Check the latest guideline before you apply any of this clinically.</p>
```

  </div>
</section>

<!-- LONG TERM -->

<section id="longterm">
  <div class="wrap">
    <h2>After discharge: SCAAB, rehabilitation and devices</h2>
    <p class="lead">Five drug classes, remembered as SCAAB. Hover or tap a bar for the reason and the duration.</p>
    <div class="xs card" style="padding:14px"><div class="gantt" id="scaab" style="grid-template-columns:230px repeat(4,1fr)"></div></div>
    <p id="scMsg" class="pearl"></p>
    <div class="three" style="margin-top:18px">
      <div class="card"><h4>Lifestyle</h4><p style="margin:0;font-size:.93rem">Weight control, a lipid-lowering Mediterranean diet, and stopping smoking. This slows or stabilizes atherosclerosis.</p></div>
      <div class="card"><h4>Rehabilitation</h4><p style="margin:0;font-size:.93rem">Optimize physical, psychological and social function. Educate about risk factors, and start an exercise program. Return to work is usually after about 2 weeks, depending on the job.</p></div>
      <div class="card"><h4>Devices</h4><p style="margin:0;font-size:.93rem">An implantable cardiac defibrillator is considered for high-risk patients, for example those with a persistently low ejection fraction, because it shocks VF or VT back to rhythm.</p></div>
    </div>
  </div>
</section>

<!-- COMPLICATIONS -->

<section id="compl">
  <div class="wrap">
    <h2>Complications: when each one strikes</h2>
    <p class="lead">Time after infarct runs left to right. Bars are the window where each complication is most likely.</p>
    <div class="xs card" style="padding:14px"><div class="gantt" id="gantt"></div></div>
    <div class="xs" style="margin-top:22px"><table class="tbl">
      <thead><tr><th>Complication</th><th>Mechanism</th><th>Clue on the exam</th><th>Next step</th></tr></thead>
      <tbody id="cxBody"></tbody>
    </table></div>
  </div>
</section>

<!-- COMPLICATION SIGNS -->

<section id="cxsigns">
  <div class="wrap">
    <h2>Seeing and hearing the complications</h2>
    <p class="lead">Pick a complication to see its ECG and heart-sound signature, then look at the chest X-ray, the aneurysm types and the chronic heart failure ladder.</p>
    <div class="card">
      <div class="steps" id="pcgBtns" style="margin-top:0"></div>
      <canvas id="pcgCv" style="height:220px;background:var(--mon);border-radius:10px" aria-label="ECG and phonocardiogram"></canvas>
      <h4 id="pcgT" style="margin-top:10px"></h4><p id="pcgX" style="margin:0"></p>
    </div>

```
<div class="two" style="margin-top:22px">
  <div class="card">
    <h3>Chest X-ray in post-MI complications</h3>
    <svg id="cxrSvg" viewBox="0 0 300 250" style="width:100%;max-width:380px;display:block;margin:0 auto" role="img" aria-label="Schematic chest X-ray"></svg>
    <div class="steps" id="cxrBtns" style="justify-content:center"></div><p id="cxrTxt" style="margin:6px 0 0;font-size:.93rem"></p>
  </div>
  <div class="card">
    <h3>Tamponade: electrical alternans</h3>
    <canvas id="altCv" style="height:110px;background:var(--mon);border-radius:9px" aria-label="Alternating QRS amplitude"></canvas>
    <p style="font-size:.93rem">After free wall rupture, blood fills the pericardium. The heart swings in the fluid, so the QRS height alternates from beat to beat, and the complexes are small. Look for <b>Beck's triad</b>: hypotension, raised JVP and muffled heart sounds. ECHO confirms. Treat with ABC, IV fluids if unstable, then <b>urgent pericardiocentesis</b> and surgery.</p>
  </div>
</div>

<div class="card" style="margin-top:22px">
  <h3>Aneurysm or pseudoaneurysm?</h3>
  <svg id="aneSvg" viewBox="0 0 640 220" style="width:100%" role="img" aria-label="True aneurysm compared with pseudoaneurysm"></svg>
  <div class="two"><p style="font-size:.93rem;margin:0"><b>True aneurysm (weeks to months).</b> A thinned, scarred wall of all three layers bulges in systole. Wide neck. Gives persistent ST elevation, heart failure, arrhythmias and mural thrombus.</p><p style="font-size:.93rem;margin:0"><b>Pseudoaneurysm (1 to 2 weeks).</b> A free-wall tear contained by pericardium and clot. Narrow neck. It can rupture, so it needs surgery. Look for a bulge on the left heart border of the CXR, and confirm by echo.</p></div>
</div>

<h3 style="margin-top:34px">Chronic heart failure after MI</h3>
<p class="muted" style="margin-top:0">From 2 weeks onward, the infarcted ventricle remodels. Check BNP, then echo, and measure U&amp;E before starting an ACE inhibitor.</p>
<div class="chain" style="margin-top:14px">
  <div class="n"><b>All patients</b>ACEi or ARB, plus a β-blocker</div>
  <div class="n"><b>Add an MRA</b>Spironolactone</div>
  <div class="n"><b>Add SGLT2 inhibitor</b>Further mortality benefit</div>
</div>
<div class="three" style="margin-top:16px">
  <div class="card"><h4>With diabetes</h4><p style="margin:0;font-size:.93rem">ACE inhibitor or ARB.</p></div>
  <div class="card"><h4>With asthma</h4><p style="margin:0;font-size:.93rem">ACE inhibitor or ARB.</p></div>
  <div class="card"><h4>Fluid overload</h4><p style="margin:0;font-size:.93rem">Loop diuretic (furosemide) for ankle edema or pulmonary edema.</p></div>
</div>
<div class="card" style="margin-top:16px"><h4>With atrial fibrillation</h4><p style="margin:0;font-size:.93rem">Digoxin controls the rate. Its antidote for toxicity is digoxin-specific antibody fragments (Digibind).</p></div>
```

  </div>
</section>

<!-- VIGNETTES -->

<section id="vignettes">
  <div class="wrap">
    <h2>Six vignettes: work first, then check</h2>
    <p class="lead">Type your answers. The check button unlocks once you have written something. Then grade yourself honestly.</p>
    <div class="card ring" style="margin-bottom:18px">
      <svg width="74" height="74" viewBox="0 0 74 74" aria-hidden="true"><circle cx="37" cy="37" r="30" fill="none" stroke="var(--line)" stroke-width="8"/><circle id="ringArc" cx="37" cy="37" r="30" fill="none" stroke="var(--ok)" stroke-width="8" stroke-linecap="round" stroke-dasharray="188.5" stroke-dashoffset="188.5" transform="rotate(-90 37 37)" style="transition:stroke-dashoffset .5s"/></svg>
      <div><b id="ringTxt" style="font-size:1.2rem">0 of 18 parts correct</b><div class="muted" id="ringSub">Grade each part after you reveal the answers.</div></div>
    </div>
    <div class="stack" id="vigs"></div>
  </div>
</section>

<!-- UPDATES -->

<section id="updates">
  <div class="wrap">
    <h2>Where the book and current guidelines differ</h2>
    <p class="lead">Your EFY pages are the exam reference, so write the book's answer first. Where practice has moved on, these notes show how, so you do not get caught out in clinic or on a question that follows the newer guideline. Compared with the 2025 ACC/AHA ACS guideline and common teaching in Harrison's and Davidson's.</p>
    <div class="xs"><table class="tbl" id="updTbl">
      <thead><tr><th>Topic</th><th>Your textbook</th><th>Current guidance</th><th>What to do in an exam</th></tr></thead>
      <tbody>
        <tr><td>Oxygen in MI</td><td>MONA: high-flow oxygen, avoided in COPD (p.66).</td><td>Oxygen only if SpO2 is below 90%. Routine oxygen in normoxic patients shows no benefit and may harm.</td><td>Write MONA as the book does, and add that oxygen is now reserved for hypoxia.</td></tr>
        <tr><td>The 120-minute rule</td><td>Written as “symptom onset under 120 min and PCI available” (p.66).</td><td>The 120 minutes is the expected delay from first medical contact to PCI. If PCI can happen within 120 min, go to PCI (device within 90 min at a PCI center). If not, give fibrinolysis, within 12 h of symptoms and ideally within 30 min of arrival.</td><td>Read it as “time to PCI”, not time since symptoms began.</td></tr>
        <tr><td>Antiplatelet duration</td><td>P2Y12 inhibitor for 12 months, aspirin for life (p.66).</td><td>Aspirin plus a P2Y12 inhibitor for at least 12 months is the default. In high bleeding risk, shorter courses are accepted, including one month of DAPT then ticagrelor alone.</td><td>Same as the book. Mention the shorter strategy for high bleeding risk.</td></tr>
        <tr><td>Which vessels to open</td><td>Culprit-focused treatment, then revascularization by anatomy (pp.64, 66).</td><td>Complete revascularization is recommended for multivessel ACS. Radial access is preferred over femoral for PCI.</td><td>Know both. Radial access lowers bleeding.</td></tr>
        <tr><td>β-blocker duration</td><td>12 months after MI (p.66).</td><td>Guidelines differ on long-term use when ejection fraction is preserved. Continue long term if EF is 40% or less or in heart failure.</td><td>Follow the book, and say it is lifelong if EF is reduced.</td></tr>
        <tr><td>Lateral leads</td><td>I, aVL, V4 to V6 on p.63, and V5 to V6 on p.65.</td><td>Most references list I, aVL, V5 and V6 as lateral. V4 is a transition lead.</td><td>Use I, aVL, V5 to V6, and accept V4 if the question lists it.</td></tr>
        <tr><td>Vasospastic angina drugs</td><td>Aspirin and β-blockers may worsen vasospasm (p.64).</td><td>The firm rule is to avoid nonselective β-blockers such as propranolol, because unopposed α-stimulation constricts the coronaries. Some references allow low-dose aspirin.</td><td>Write the book's answer, and stress propranolol and unopposed α.</td></tr>
        <tr><td>Troponin timing</td><td>Serial troponin on admission and 6 to 12 h later (p.65).</td><td>High-sensitivity troponin pathways (for example ESC 0/1 h or 0/2 h) can rule MI in or out within 1 to 2 hours.</td><td>Write the book's timings. Mention high-sensitivity assays if asked about modern practice.</td></tr>
      </tbody>
    </table></div>
    <p class="muted" style="font-size:.9rem">Harrison's and Davidson's agree with the book on the core logic: plaque rupture and thrombosis cause ACS, the ECG sorts STEMI from the rest, troponin separates NSTEMI from unstable angina, and early reperfusion saves muscle. Check page-level details and drug doses in your own copies.</p>
  </div>
</section>

<!-- VISUALS -->

<section id="visuals">
  <div class="wrap">
    <h2>Pair this with real images</h2>
    <p class="lead">Everything above is schematic. Confirm the real appearance in these libraries.</p>
    <div class="res">
      <a href="https://litfl.com/ecg-library/" target="_blank" rel="noopener"><b>LITFL ECG library</b><span>STEMI localization, posterior and RV infarction, reciprocal change.</span></a>
      <a href="https://radiopaedia.org" target="_blank" rel="noopener"><b>Radiopaedia</b><span>Coronary angiograms, CT angiography, post-MI complications on echo and CT.</span></a>
      <a href="https://www.visiblebody.com" target="_blank" rel="noopener"><b>Visible Body</b><span>3D coronary anatomy you can rotate and dissect.</span></a>
      <a href="https://3d4medical.com" target="_blank" rel="noopener"><b>Complete Anatomy</b><span>3D heart models with vessel territories.</span></a>
      <a href="https://www.osmosis.org" target="_blank" rel="noopener"><b>Osmosis</b><span>Video walkthroughs of atherosclerosis and ACS.</span></a>
      <a href="https://www.sketchy.com" target="_blank" rel="noopener"><b>Sketchy Pathology</b><span>Infarct histology timeline as memory scenes.</span></a>
      <a href="https://www.amboss.com" target="_blank" rel="noopener"><b>AMBOSS</b><span>ACS case questions and linked articles.</span></a>
      <a href="https://www.uworld.com" target="_blank" rel="noopener"><b>UWorld</b><span>Step 1 question bank with image-based items.</span></a>
      <a href="https://www.bodyinteract.com" target="_blank" rel="noopener"><b>Body Interact</b><span>Virtual patient simulations for ACS.</span></a>
    </div>
  </div>
</section>

</main>
<footer><div class="wrap">Educational summary for exam preparation. Illustrations are schematic and simplified. It is not clinical advice, so confirm doses, cutoffs and indications against current guidelines and your institution's protocols.</div></footer>
<script>
(()=>{
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const RM=matchMedia('(prefers-reduced-motion: reduce)').matches;
const g=(x,m,s)=>Math.exp(-((x-m)**2)/(2*s*s));
const sig=x=>1/(1+Math.exp(-x));
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
const NS='http://www.w3.org/2000/svg';
function el(tag,attrs,parent){const e=document.createElementNS(NS,tag);for(const k in attrs)e.setAttribute(k,attrs[k]);if(parent)parent.appendChild(e);return e}
function tween(from,to,ms,fn,done){if(ms<=0){fn(to);done&&done();return}const t0=performance.now();(function f(n){let k=Math.min(1,(n-t0)/ms);k=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2;fn(from+(to-from)*k);if(k<1)requestAnimationFrame(f);else done&&done()})(t0)}
function watch(e){const o={v:true};if('IntersectionObserver' in window)new IntersectionObserver(en=>{o.v=en[0].isIntersecting},{rootMargin:'120px'}).observe(e);return o}

/* synthetic ECG beat: p in [0,1) */
function ecg(p,o){o=o||{};const st=o.st||0,ta=o.ta==null?0.3:o.ta,q=o.q||0,pr=o.pr||0,cv=o.cv||0,amp=o.amp==null?1:o.amp,R=o.r==null?1:o.r;
let v=0.12*g(p,.14,.024)-0.1*g(p,.265,.008)-q*g(p,.268,.011)+R*(1-.55*q)*g(p,.29,.011)-0.2*R*g(p,.315,.010);
v-=pr*(sig((p-.17)/.01)-sig((p-.255)/.008));
let w=sig((p-.33)/.008)-sig((p-.50)/.03);
if(o.shape===‘concave’)w=g(p,.36,.045)*1.15;
w*=1+.35*cv*g(p,.42,.05);
v+=st*w+ta*g(p,.55,.05);
return v*amp}
function vf(t){return (0.55*Math.sin(t*37)+0.4*Math.sin(t*23+1.3)+0.3*Math.sin(t*59+.4))*(0.65+0.35*Math.sin(t*2.6))}

/* animation loop */
const ticks=[];let last=performance.now();
function loop(n){const dt=Math.min(.05,(n-last)/1000);last=n;for(const f of ticks)f(dt);requestAnimationFrame(loop)}

/* scrolling scope */
const scopes=[];
class Scope{
constructor(cv,o){this.cv=cv;this.o=o;this.ctx=cv.getContext(‘2d’);this.ph=0;this.acc=0;this.vt=0;this.vis=watch(cv);this.resize();scopes.push(this)}
resize(){const r=this.cv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);
this.cv.width=Math.max(2,Math.round(r.width*d));this.cv.height=Math.max(2,Math.round(r.height*d));
this.W=r.width;this.H=r.height;this.ctx.setTransform(d,0,0,d,0,0);
this.len=Math.max(2,Math.floor(this.o.len?this.o.len(this):this.W));
this.buf=Array.from({length:this.o.lanes||1},()=>new Array(this.len).fill(0))}
tick(dt){if(!this.vis.v||!this.W)return;this.acc+=dt*this.o.speed;let n=Math.floor(this.acc);this.acc-=n;n=Math.min(n,this.len);
const hr=this.o.hr();
for(let i=0;i<n;i++){this.ph=(this.ph+hr/60/this.o.speed)%1;this.vt+=1/this.o.speed;
for(let l=0;l<this.buf.length;l++){const b=this.buf[l];b.push(this.o.val(this.ph,l,this.vt));b.shift()}}
this.o.draw(this)}
}
ticks.push(dt=>{for(const s of scopes)s.tick(dt)});
addEventListener(‘resize’,()=>scopes.forEach(s=>s.resize()));

function gridBg(c,W,H,step,col){c.strokeStyle=col;c.lineWidth=1;c.beginPath();for(let x=0;x<W;x+=step){c.moveTo(x,0);c.lineTo(x,H)}for(let y=0;y<H;y+=step){c.moveTo(0,y);c.lineTo(W,y)}c.stroke()}
function trace(c,b,x0,w,base,amp,color,lw,glow){c.save();c.strokeStyle=color;c.lineWidth=lw;c.lineJoin=‘round’;if(glow){c.shadowColor=color;c.shadowBlur=glow}
c.beginPath();for(let i=0;i<b.length;i++){const x=x0+i*w/(b.length-1),y=base-b[i]*amp;i?c.lineTo(x,y):c.moveTo(x,y)}c.stroke();c.restore()}

/* ––––– Heart drawing (reused in hero and territory section) ––––– */
const HB=‘M190 95 C140 45 65 75 70 160 C75 250 180 320 250 395 C300 320 345 255 340 170 C335 85 250 50 190 95 Z’;
const ART={
RCA:‘M196 114 C150 108 108 130 94 176 C84 218 108 272 150 312’,
LAD:‘M210 114 C216 180 230 280 247 378’,
LCx:‘M214 114 C262 108 306 140 322 196 C328 232 316 270 290 300’,
DIAG:‘M222 172 C250 176 276 192 292 218’
};
const TERR={
RCA:‘M30 30 L205 100 C212 180 228 280 246 420 L30 420 Z’,
LAD:‘M205 100 L305 150 C300 250 285 340 262 420 L246 420 C228 280 212 180 205 100 Z’,
LCx:‘M305 150 L380 70 L380 420 L262 420 C285 340 300 250 305 150 Z’
};
function heartMarkup(p){
const art=(k,w)=>`<g id="${p}a${k}"><path class="base" d="${ART[k]}" fill="none" stroke="#5E0A1A" stroke-width="${w+4}" stroke-linecap="round"/><path class="mid" d="${ART[k]}" fill="none" stroke="#E0364D" stroke-width="${w}" stroke-linecap="round"/><path d="${ART[k]}" fill="none" stroke="#FFC9D1" stroke-width="2" stroke-linecap="round" stroke-dasharray="3 13" class="cor-flow"/></g>`;
return `<svg viewBox="0 0 400 430" role="img" aria-label="Anterior view of the heart showing the three main coronary arteries"> <defs><radialGradient id="${p}hg" cx="38%" cy="28%" r="80%"><stop offset="0" stop-color="#EC95A5"/><stop offset=".55" stop-color="#C4506A"/><stop offset="1" stop-color="#85213B"/></radialGradient> <clipPath id="${p}clip"><path d="${HB}"/></clipPath></defs> <g id="${p}beat"> <path d="M128 118 L128 28" stroke="#7C9CC4" stroke-width="22" stroke-linecap="round"/> <path d="M186 110 C182 58 205 24 248 30 C284 35 304 64 296 106" stroke="#CF5E73" stroke-width="30" fill="none" stroke-linecap="round"/> <path d="${HB}" fill="url(#${p}hg)" stroke="#7A1D33" stroke-width="2"/> <ellipse cx="150" cy="130" rx="46" ry="26" fill="#fff" opacity=".13" transform="rotate(-22 150 130)"/> <g clip-path="url(#${p}clip)"> <path id="${p}tRCA" d="${TERR.RCA}" fill="#2A86C8" opacity="0" style="transition:opacity .35s"/> <path id="${p}tLAD" d="${TERR.LAD}" fill="#E0813A" opacity="0" style="transition:opacity .35s"/> <path id="${p}tLCx" d="${TERR.LCx}" fill="#7C5CE0" opacity="0" style="transition:opacity .35s"/> <path id="${p}isch" d="${TERR.LAD}" fill="#22082E" opacity="0" style="transition:opacity .5s"/> </g> ${art('RCA',6)}${art('LAD',6)}${art('LCx',6)}${art('DIAG',4)} <g id="${p}plq" opacity="0" style="transition:opacity .3s"><ellipse cx="226" cy="214" rx="9" ry="6" fill="#E7B83C" stroke="#8A6508" stroke-width="1.5"/></g> <g id="${p}thr" opacity="0" style="transition:opacity .3s"><circle cx="226" cy="214" r="9" fill="#33050F" stroke="#fff" stroke-width="2"/><path d="M219 207 L233 221 M233 207 L219 221" stroke="#fff" stroke-width="2"/></g> <g font-size="15" font-weight="700" fill="#fff" stroke="#3B0A17" stroke-width="3.5" paint-order="stroke" stroke-linejoin="round"> <text x="112" y="240">RCA</text><text x="258" y="300">LAD</text><text x="300" y="262">LCx</text> </g> </g></svg>`}
$(’#heroHeart’).innerHTML=heartMarkup(‘h_’);
$(’#terHeart’).innerHTML=heartMarkup(‘t_’);

/* ––––– Hero monitor ––––– */
const MODES={
normal:{st:0,ta:.3,note:‘Normal sinus rhythm: P wave, narrow QRS, ST segment on the baseline, upright T wave. The coronary tree is clear and the flowing dashes show blood moving down the vessels.’},
stdep:{st:-.32,ta:.3,note:‘Stable ischemia: a flow-limiting LAD plaque (yellow) cannot meet demand, so the subendocardium becomes ischemic and the ST segment sinks. Troponin stays normal.’},
stemi:{st:.55,ta:.45,note:‘Anterior STEMI: a thrombus occludes the LAD, so its territory (anterior wall, septum and apex, shown darkened) becomes transmurally ischemic. The ST segment rises with hyperacute T waves.’},
tinv:{st:0,ta:-.34,note:‘T-wave inversion: delayed repolarization of ischemic muscle. Nonspecific on its own, so correlate it with symptoms and serial troponin.’},
vf:{st:0,ta:0,note:‘Ventricular fibrillation: no organized contraction and no cardiac output. Defibrillate immediately. VF is the commonest cause of death in the first hours of an MI.’}
};
const hero={mode:‘normal’,hr:72};
const heroScope=new Scope($(’#monitor’),{speed:120,hr:()=>hero.hr,
val:(p,l,vt)=>{const M=MODES[hero.mode];return hero.mode===‘vf’?vf(vt):ecg(p,{st:M.st,ta:M.ta})},
draw:s=>{const c=s.ctx;c.clearRect(0,0,s.W,s.H);gridBg(c,s.W,s.H,15,‘rgba(70,255,164,.08)’);trace(c,s.buf[0],0,s.W,s.H*.66,s.H*.5,’#46FFA4’,2.2,8)}});
function setMode(m){hero.mode=m;$$(’#rhythmBtns button’).forEach(b=>b.classList.toggle(‘on’,b.dataset.m===m));
$(’#rhythmNote’).textContent=MODES[m].note;
const op=(id,v)=>{const e=document.getElementById(id);if(e)e.setAttribute(‘opacity’,v)};
op(‘h_isch’,m===‘stemi’?.6:0);op(‘h_thr’,m===‘stemi’?1:0);op(‘h_plq’,m===‘stdep’?1:0);
$(’#monHR’).textContent=m===‘vf’?’—’:hero.hr}
$$(’#rhythmBtns button’).forEach(b=>b.onclick=()=>setMode(b.dataset.m));
$(’#hrIn’).oninput=e=>{hero.hr=+e.target.value;$(’#hrOut’).textContent=hero.hr;if(hero.mode!==‘vf’)$(’#monHR’).textContent=hero.hr};
setMode(‘normal’);
{const beat=$(’#h_beat’);ticks.push(dt=>{let s=1,tx=0;if(!RM){if(hero.mode===‘vf’){s=1+(Math.random()-.5)*.035;tx=(Math.random()-.5)*3}else s=1+.05*g(heroScope.ph,.37,.05)}
beat.setAttribute(‘transform’,`translate(${200+tx} 240) scale(${s}) translate(-200 -240)`)})}

/* ––––– Pathophysiology stage viewer ––––– */
const STG=[
{n:‘Normal’,rl:80,foam:0,ldl:0,inj:0,tan:0,core:null,thr:0,sten:‘0% stenosis’,state:‘No symptoms’,cls:‘grn’,
t:‘Normal artery’,x:‘An intact endothelium makes nitric oxide and prostacyclin. These keep the vessel dilated and stop platelets from sticking.’,p:‘Healthy endothelium is antithrombotic. Lose it and every later step gets easier.’},
{n:‘Injury’,rl:80,foam:0,ldl:1,inj:1,tan:0,core:null,thr:0,sten:‘0% stenosis’,state:‘No symptoms’,cls:‘grn’,
t:‘Endothelial injury’,x:‘Hypertensive shear stress, smoking, hyperglycemia and high LDL damage the lining. It becomes leaky and expresses adhesion molecules, so LDL slips into the intima while monocytes stick and migrate in.’,p:‘This is the first step, and risk-factor control can still reverse it.’},
{n:‘Fatty streak’,rl:72,foam:1,ldl:1,inj:1,tan:0,core:null,thr:0,sten:‘About 10% stenosis’,state:‘No symptoms’,cls:‘grn’,
t:‘Fatty streak’,x:‘Trapped LDL is oxidized. Monocytes become macrophages, engulf oxLDL through scavenger receptors and turn into foam cells. The lesion is flat and does not block flow.’,p:‘Fatty streaks appear in childhood. No stenosis, no symptoms.’},
{n:‘Fibrous plaque’,rl:58,foam:.5,ldl:1,inj:0,tan:1,core:{cy:224,rx:30,ry:8},thr:0,sten:‘About 27% stenosis’,state:‘No symptoms’,cls:‘grn’,
t:‘Fibrous plaque’,x:‘Macrophages and platelets release PDGF and TGF-β. Smooth muscle cells migrate from the media into the intima and lay down collagen, building a fibrous cap over a growing lipid core.’,p:‘Plaques form in the intima. Favorite sites: proximal LAD, then RCA, then LCx.’},
{n:‘Stable stenosis’,rl:24,foam:0,ldl:0,inj:0,tan:1,core:{cy:214,rx:58,ry:20},thr:0,sten:‘About 70% stenosis’,state:‘Exertional angina’,cls:‘amb’,
t:‘Stable stenotic plaque’,x:‘A thick cap and a narrow lumen. At roughly 70% diameter stenosis the vessel can no longer raise flow with exertion, so demand outruns supply and ischemic metabolites trigger pain.’,p:‘Predictable pressure on exertion that fades with rest or nitroglycerin is stable angina.’},
{n:‘Vulnerable’,rl:44,foam:0,ldl:0,inj:0,tan:1,core:{cy:212,rx:62,ry:22},thr:0,sten:‘About 45% stenosis’,state:‘Often silent’,cls:‘amb’,
t:‘Vulnerable plaque’,x:‘A large lipid core under a thin cap. Macrophage MMPs digest collagen, and T-cell interferon-γ stops smooth muscle cells from repairing it.’,p:‘Most infarcts arise from plaques that were under 70% stenotic. Stenosis severity does not predict rupture.’},
{n:‘Rupture’,rl:44,foam:0,ldl:0,inj:0,tan:1,core:{cy:212,rx:62,ry:22},thr:1,sten:‘Occluded by thrombus’,state:‘ACS’,cls:‘red’,
t:‘Rupture and thrombosis’,x:‘The cap tears. Exposed collagen and tissue factor trigger platelet adhesion (GpIb with vWF), activation, GpIIb/IIIa aggregation and thrombin generation. Partial occlusion gives unstable angina or NSTEMI. Complete occlusion gives STEMI.’,p:‘Rupture clusters in the early morning, when sympathetic tone and platelet reactivity surge.’}
];
const art={lumen:$(’#lumen’),clip:$(’#lumClipC’),core:$(’#core’),clefts:$(’#clefts’),foam:$(’#foam’),thr:$(’#thr’),thrC:$(’#thr circle’),plts:$(’#plts’),ldl:$(’#ldl’),rupt:$(’#rupt’),intima:$(’#intima’)};
const cur={rl:80,ccy:215,crx:40,cry:14,cop:0,top:0,fo:0};
const foam=[],ldl=[];
for(let i=0;i<10;i++)foam.push(el(‘circle’,{r:5.5,fill:’#F4DDA0’,stroke:’#C79A2E’,‘stroke-width’:1.2,opacity:0},art.foam));
for(let i=0;i<10;i++)ldl.push(el(‘circle’,{r:3.6,fill:’#F6C945’,stroke:’#8A6A00’,‘stroke-width’:1,opacity:0},art.ldl));
{let s=11;const rn=()=>{s=(s*16807)%2147483647;return s/2147483647};
for(let i=0;i<26;i++){const a=rn()*6.283,r=Math.sqrt(rn())*44;el(‘circle’,{cx:150+Math.cos(a)*r,cy:130+Math.sin(a)*r,r:2+rn()*2,fill:’#F4EFEA’,opacity:.85},art.plts)}
for(let i=0;i<7;i++){const x=110+rn()*80,y=100+rn()*60;el(‘path’,{d:`M${x} ${y} l${14*(rn()-.5)} ${18*(rn()-.5)} l${14*(rn()-.5)} ${14*(rn()-.5)}`,stroke:’#D9A0A8’,fill:‘none’,‘stroke-width’:1.3,opacity:.7},art.plts)}}
let stageIdx=0;
function renderArt(){
const lcy=150-(80-cur.rl)*.55;
art.lumen.setAttribute(‘r’,cur.rl);art.lumen.setAttribute(‘cy’,lcy);
art.clip.setAttribute(‘r’,cur.rl);art.clip.setAttribute(‘cy’,lcy);
art.thrC.setAttribute(‘cy’,lcy);art.thrC.setAttribute(‘r’,cur.rl+3);
art.thr.setAttribute(‘opacity’,cur.top);art.rupt.setAttribute(‘opacity’,cur.top);
art.plts.setAttribute(‘transform’,`translate(0 ${lcy-130})`);
art.core.setAttribute(‘cy’,cur.ccy);art.core.setAttribute(‘rx’,cur.crx);art.core.setAttribute(‘ry’,cur.cry);art.core.setAttribute(‘opacity’,cur.cop);
art.clefts.setAttribute(‘opacity’,cur.cop*.8);art.clefts.setAttribute(‘transform’,`translate(0 ${cur.ccy-215})`);
foam.forEach((f,i)=>{const a=Math.PI*(.12+.76*i/9),r=cur.rl+7;f.setAttribute(‘cx’,150+Math.cos(a)*r);f.setAttribute(‘cy’,lcy+Math.sin(a)*r);f.setAttribute(‘opacity’,clamp(cur.fo*10-i,0,1))});
}
function goStage(i){stageIdx=i;const T=STG[i];
const tgt={rl:T.rl,ccy:T.core?T.core.cy:cur.ccy,crx:T.core?T.core.rx:cur.crx,cry:T.core?T.core.ry:cur.cry,cop:T.core?1:0,top:T.thr,fo:T.foam};
const from={…cur};tween(0,1,RM?0:700,k=>{for(const key in tgt)cur[key]=from[key]+(tgt[key]-from[key])*k;renderArt()});
art.intima.style.transition=‘fill .6s’;art.intima.setAttribute(‘fill’,T.tan?’#F1D9A9’:’#F2C9C5’);
art.lumen.setAttribute(‘stroke’,T.inj?’#FFB000’:’#F7DAD2’);art.lumen.setAttribute(‘stroke-dasharray’,T.inj?‘6 5’:‘0’);
$(’#stTitle’).textContent=T.t;$(’#stText’).textContent=T.x;$(’#stPearl’).textContent=T.p;
$(’#stSten’).textContent=T.sten;const sc=$(’#stState’);sc.textContent=T.state;sc.className=‘chip ‘+T.cls;
$$(’#stageBtns button’).forEach((b,j)=>b.classList.toggle(‘on’,j===i))}
STG.forEach((s,i)=>{const b=document.createElement(‘button’);b.textContent=s.n;b.onclick=()=>{stopPlay();goStage(i)};$(’#stageBtns’).appendChild(b)});
let playT=null;
function stopPlay(){if(playT){clearInterval(playT);playT=null;$(’#stPlay’).textContent=‘Play the sequence’}}
$(’#stPlay’).onclick=()=>{if(playT){stopPlay();return}$(’#stPlay’).textContent=‘Pause’;goStage(0);playT=setInterval(()=>{if(stageIdx>=STG.length-1){stopPlay();return}goStage(stageIdx+1)},3600)};
ticks.push(dt=>{const T=STG[stageIdx];if(!T.ldl&&!ldl[0].__on)return;const t=performance.now()/1000;const lcy=150-(80-cur.rl)*.55;
ldl.forEach((p,i)=>{if(!T.ldl){p.setAttribute(‘opacity’,0);return}const a=Math.PI*(.1+.8*i/9),u=(t*.35+i*.37)%1,r=(cur.rl-26)+u*40;
p.setAttribute(‘cx’,150+Math.cos(a)*r);p.setAttribute(‘cy’,lcy+Math.sin(a)*r);p.setAttribute(‘opacity’,(u<.1?u*10:u>.85?(1-u)*6.6:1)*.95)});
ldl[0].__on=!!T.ldl});
renderArt();goStage(0);

/* ––––– Stenosis lab ––––– */
const lab={s:0,ex:false};
const maxFlow=s=>s<=40?4:s<=90?4-3*(s-40)/50:Math.max(0,1-(s-90)/10);
const demand=()=>lab.ex?2.2:1;
const supplyRatio=()=>Math.min(1,Math.min(maxFlow(lab.s),demand())/demand());
function ischemic(){return maxFlow(lab.s)<demand()-.005}
function labUpdate(){
$(’#stenVal’).textContent=lab.s+’%’;
const mf=maxFlow(lab.s);
$(’#barMax’).style.width=(mf/4.2*100)+’%’;$(’#barDem’).style.left=(demand()/4.2*100)+’%’;
const chip=$(’#labChip’),m=$(’#labMsg’);
if(!ischemic()){chip.className=‘chip grn’;chip.textContent=‘Perfusion adequate’;chip.classList.remove(‘pulse’);
m.textContent=lab.ex?‘Even at peak exertion this vessel can deliver what the heart asks for.’:(lab.s>=40?‘Resting flow is normal, but the reserve is shrinking. You cannot see it at rest. Switch to Exercise.’:‘At rest demand is low, so supply is adequate.’)}
else if(mf>=1){chip.className=‘chip amb pulse’;chip.textContent=‘Exertional angina’;
m.textContent=‘Supply is capped by the stenosis and exertion raises demand past it. Ischemic metabolites (adenosine, lactate, bradykinin) excite cardiac afferents, and the subendocardium, which is farthest from supply, shows ST depression first.’}
else{chip.className=‘chip red pulse’;chip.textContent=‘Ischemia at rest’;
m.textContent=‘Even resting demand cannot be met. Expect rest angina, and a high chance that any thrombus on this plaque becomes an acute coronary syndrome.’}
}
$(’#sten’).oninput=e=>{lab.s=+e.target.value;labUpdate()};
$$(’#stPresets button’).forEach(b=>b.onclick=()=>{lab.s=+b.dataset.v;$(’#sten’).value=lab.s;labUpdate()});
$(’#bRest’).onclick=()=>{lab.ex=false;$(’#bRest’).classList.add(‘on’);$(’#bEx’).classList.remove(‘on’);labUpdate()};
$(’#bEx’).onclick=()=>{lab.ex=true;$(’#bEx’).classList.add(‘on’);$(’#bRest’).classList.remove(‘on’);labUpdate()};
const vc=$(’#vessel’),vx=vc.getContext(‘2d’);let vW=0,vH=0;const vVis=watch(vc);
function vsize(){const r=vc.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);vc.width=Math.max(2,r.width*d);vc.height=Math.max(2,r.height*d);vW=r.width;vH=r.height;vx.setTransform(d,0,0,d,0,0)}
vsize();addEventListener(‘resize’,vsize);
const parts=Array.from({length:80},()=>({x:Math.random(),u:Math.random()*1.8-.9}));
function rAt(x){const R0=vH*.23;return R0*(1-(lab.s/100)*Math.exp(-(((x-vW/2)/(vW*.11))**2)))}
ticks.push(dt=>{if(!vVis.v||!vW)return;const cy=vH/2,R0=vH*.23;
const sup=Math.min(maxFlow(lab.s),demand());
vx.clearRect(0,0,vW,vH);
vx.fillStyle=’#C9667A’;vx.fillRect(0,cy-R0-16,vW,16);vx.fillRect(0,cy+R0,vW,16);
vx.fillStyle=’#8E1228’;vx.fillRect(0,cy-R0,vW,R0*2);
vx.fillStyle=’#E3B53A’;vx.strokeStyle=’#A67B0F’;vx.lineWidth=1.5;
for(const dir of[-1,1]){vx.beginPath();vx.moveTo(0,cy+dir*R0);for(let x=0;x<=vW;x+=4)vx.lineTo(x,cy+dir*rAt(x));vx.lineTo(vW,cy+dir*R0);vx.closePath();vx.fill();}
vx.fillStyle=’#FF8D9C’;
for(const p of parts){const px=p.x*vW,r=Math.max(1.2,rAt(px));const f=clamp(Math.pow(R0/r,1.3),1,6);
p.x+=dt*(.14*sup+.02)*f*(vW>0?1:0)*(520/vW)*.5;
if(p.x>1){p.x=0;p.u=Math.random()*1.8-.9}
vx.beginPath();vx.arc(px,cy+p.u*r,3,0,6.283);vx.fill()}
vx.fillStyle=‘rgba(255,255,255,.9)’;vx.font=‘12px system-ui’;vx.fillText(‘flow →’,10,18);
vx.fillText(lab.s>=1?‘Stenosis’:’’,vW/2-22,cy-R0-22>12?cy-R0-22:12);
});
new Scope($(’#miniEcg’),{speed:95,hr:()=>lab.ex?130:70,
val:p=>ecg(p,{st:-.45*(1-supplyRatio()),ta:.3}),
draw:s=>{const c=s.ctx;c.clearRect(0,0,s.W,s.H);gridBg(c,s.W,s.H,12,‘rgba(70,255,164,.08)’);trace(c,s.buf[0],0,s.W,s.H*.66,s.H*.5,’#46FFA4’,2,6);
c.fillStyle=‘rgba(70,255,164,.8)’;c.font=‘11px ui-monospace,monospace’;c.fillText(lab.ex?‘130 bpm’:‘70 bpm’,8,14)}});
labUpdate();

/* ––––– Infarct clock ––––– */
const INF=[
{t:‘0 to 4 hours’,gross:‘No visible change.’,micro:‘Nothing on light microscopy. Irreversible injury starts after about 20 to 40 minutes of total occlusion, but H&E stays normal for hours.’,why:‘Troponin may already be rising while the tissue still looks normal. Reperfusion now saves the most muscle.’,risk:[‘Ventricular fibrillation’,‘Cardiogenic shock’],pearl:‘Ventricular arrhythmia is the commonest cause of death before the patient reaches hospital.’},
{t:‘4 to 24 hours’,gross:‘Dark mottling of the affected wall.’,micro:‘Coagulative necrosis begins: hypereosinophilic fibers, wavy fibers, nuclei fading. Contraction bands appear if the vessel reperfuses.’,why:‘This is the first histologic sign. ECG Q waves are developing.’,risk:[‘Arrhythmias’,‘Cardiogenic shock’],pearl:‘Reperfusion injury (calcium overload and free radicals) causes contraction band necrosis.’},
{t:‘1 to 3 days’,gross:‘Pale yellow-tan center with a hyperemic border.’,micro:‘Coagulative necrosis is complete, and a dense neutrophil infiltrate arrives.’,why:‘Inflammation can reach the overlying epicardium.’,risk:[‘Fibrinous pericarditis’,‘Arrhythmias’],pearl:‘Pleuritic chest pain with a friction rub 1 to 3 days after a transmural MI is fibrinous pericarditis.’},
{t:‘3 to 7 days’,gross:‘Maximal yellow softening with a red-brown border.’,micro:‘Macrophages clear the dead muscle. Granulation tissue begins at the edges.’,why:‘The wall is weakest now: enzymes and macrophages have digested muscle, but no scar has formed yet.’,risk:[‘Papillary muscle rupture’,‘Septal rupture’,‘Free wall rupture’],pearl:‘A new murmur or sudden hypotension this week means a mechanical complication until proven otherwise.’},
{t:‘7 to 14 days’,gross:‘Red-gray, depressed, thinner wall.’,micro:‘Granulation tissue: new capillaries, fibroblasts and macrophages.’,why:‘Scar is forming but is still fragile.’,risk:[‘Free wall rupture’,‘Septal rupture’],pearl:‘Free wall rupture peaks around days 5 to 7 and tails off by the end of week 2.’},
{t:‘2 weeks onward’,gross:‘Firm white scar.’,micro:‘Dense collagen with few cells. The scar is mature by about 2 months.’,why:‘Scar does not contract. An immune reaction to myocardial antigens can cause pericarditis.’,risk:[‘Dressler syndrome’,‘Ventricular aneurysm’,‘Mural thrombus’,‘Heart failure’],pearl:‘Dressler syndrome comes weeks later and is immune-mediated, unlike the early fibrinous pericarditis.’}
];
function polar(cx,cy,r,a){return[cx+r*Math.cos(a),cy+r*Math.sin(a)]}
function sector(cx,cy,r1,r2,a1,a2){const p=(r,a)=>polar(cx,cy,r,a).map(v=>v.toFixed(1)).join(’ ‘);
return `M${p(r2,a1)} A${r2} ${r2} 0 0 1 ${p(r2,a2)} L${p(r1,a2)} A${r1} ${r1} 0 0 0 ${p(r1,a1)} Z`}
function drawGross(i){
const cx=165,cy=100,d=Math.PI/180;
const col=[‘none’,’#8E3A4A’,’#D9B77A’,’#E4C45E’,’#B87A7A’,’#F4EEE6’][i];
const outer=[70,70,70,70,64,60][i];
let s=`<rect width="300" height="200" fill="#F7F3F0"/>`;
s+=`<ellipse cx="85" cy="100" rx="32" ry="56" fill="#E9C9C9" stroke="#C99" stroke-width="1.5"/><text x="60" y="104" font-size="12" fill="#7a5a5a">RV</text>`;
s+=`<circle cx="${cx}" cy="${cy}" r="72" fill="#C85A72" stroke="#85213B" stroke-width="2"/>`;
if(col!==‘none’){s+=`<path d="${sector(cx,cy,32,72,-125*d,-5*d)}" fill="#C85A72"/>`;
s+=`<path d="${sector(cx,cy,32,outer,-125*d,-5*d)}" fill="${col}" stroke="${i>=2&&i<=4?'#C2283F':'#85213B'}" stroke-width="${i>=2&&i<=4?3:1}"/>`;
if(i===1)for(let k=0;k<14;k++){const a=(-120+k*8.5)*d,r=38+((k*17)%26);const[x,y]=polar(cx,cy,r,a);s+=`<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="${2+k%3}" fill="#D6A0A8" opacity=".7"/>`}
if(i===5)s+=`<path d="${sector(cx,cy,34,outer-4,-115*d,-15*d)}" fill="none" stroke="#fff" stroke-width="1.5" stroke-dasharray="3 5" opacity=".9"/>`}
s+=`<circle cx="${cx}" cy="${cy}" r="32" fill="#EFE6E2" stroke="#85213B" stroke-width="1.5"/>`;
s+=`<circle cx="${cx-14}" cy="${cy+18}" r="7" fill="#C85A72" stroke="#85213B"/><circle cx="${cx+14}" cy="${cy+16}" r="7" fill="#C85A72" stroke="#85213B"/>`;
s+=`<text x="${cx-6}" y="${cy+3}" font-size="11" fill="#7a5a5a">LV</text>`;
if(col!==‘none’)s+=`<text x="${cx+40}" y="${cy-62}" font-size="11" fill="#2b1b20" font-weight="700">infarct</text>`;
else s+=`<text x="${cx+30}" y="${cy-62}" font-size="11" fill="#2b1b20">no visible change</text>`;
$(’#grossSvg’).innerHTML=s}
function rnd(seed){return()=>{seed|=0;seed=seed+0x6D2B79F5|0;let t=Math.imul(seed^seed>>>15,1|seed);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
function drawHist(i){const r=rnd(7+i*13);
const bg=[’#F8DDE6’,’#F4CFDA’,’#F3E7D2’,’#F6E8EA’,’#F8EDEE’,’#F7E6EA’][i];
let s=`<rect width="300" height="200" fill="${bg}"/>`;
const wave=(y,amp,per,col,w,extra)=>{let d=`M0 ${y}`;for(let x=0;x<=300;x+=6)d+=` L${x} ${(y+amp*Math.sin(x/per)).toFixed(1)}`;return `<path d="${d}" fill="none" stroke="${col}" stroke-width="${w}" stroke-linecap="round" ${extra||''}/>`};
const nuc=(x,y,c,rx,ry)=>`<ellipse cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" rx="${rx}" ry="${ry}" fill="${c}"/>`;
const neut=(x,y)=>`<circle cx="${(x-2.6).toFixed(1)}" cy="${y.toFixed(1)}" r="2.3" fill="#47287A"/><circle cx="${(x+2.2).toFixed(1)}" cy="${(y-1.8).toFixed(1)}" r="2.3" fill="#47287A"/><circle cx="${(x+1).toFixed(1)}" cy="${(y+2.5).toFixed(1)}" r="2.3" fill="#47287A"/>`;
if(i===0){for(let k=0;k<9;k++){const y=14+k*21;s+=wave(y,0,1,’#E58BA6’,15);for(let x=10;x<300;x+=7)s+=`<line x1="${x}" y1="${y-6}" x2="${x}" y2="${y+6}" stroke="#D96C8C" stroke-width=".8" opacity=".55"/>`;for(let n=0;n<4;n++)s+=nuc(20+n*72+r()*30,y,’#5C3C8F’,5.5,3.2)}}
if(i===1){for(let k=0;k<9;k++){const y=14+k*21;s+=wave(y,5,14+k,’#D63B68’,14);for(let n=0;n<4;n++)if(r()<.35)s+=nuc(20+n*72+r()*30,y,’#2E1B52’,2.4,2.4)}}
if(i===2){for(let k=0;k<9;k++){const y=14+k*21;s+=wave(y,3,16,’#EBBAC5’,13)}for(let n=0;n<60;n++)s+=neut(8+r()*284,8+r()*184)}
if(i===3){for(let k=0;k<9;k++){const y=14+k*21;s+=wave(y,3,16,’#EBC7CF’,12,‘stroke-dasharray=“38 22”’)}
for(let n=0;n<16;n++){const x=14+r()*272,y=14+r()*172;s+=`<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="8" fill="#F4DDE8" stroke="#8E6CB5" stroke-width="1"/>`+nuc(x+1,y,’#5C3C8F’,3.6,2.6)}
for(let n=0;n<12;n++)s+=neut(8+r()*284,8+r()*184)}
if(i===4){for(let n=0;n<11;n++){const x=14+r()*272,y=14+r()*172;s+=`<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="5.2" fill="#D6384E" stroke="#8E1228" stroke-width="1.4"/><circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="2" fill="#F8C0C8"/>`}
for(let n=0;n<34;n++){const x=10+r()*280,y=10+r()*180,a=r()*180;s+=`<ellipse cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" rx="9" ry="2.2" fill="#5C3C8F" opacity=".85" transform="rotate(${a.toFixed(0)} ${x.toFixed(1)} ${y.toFixed(1)})"/>`}
for(let n=0;n<6;n++){const x=14+r()*272,y=14+r()*172;s+=`<circle cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" r="7" fill="#F4DDE8" stroke="#8E6CB5"/>`+nuc(x,y,’#5C3C8F’,3.2,2.4)}}
if(i===5){for(let k=0;k<9;k++){const y=14+k*21;s+=wave(y,4,20+k*2,’#EBA5BD’,10,‘opacity=”.85”’);s+=wave(y+1,4,20+k*2,’#F6D3DF’,3)}
for(let n=0;n<9;n++){const x=14+r()*272,y=14+r()*172,a=r()*40-20;s+=`<ellipse cx="${x.toFixed(1)}" cy="${y.toFixed(1)}" rx="8" ry="2" fill="#5C3C8F" opacity=".8" transform="rotate(${a.toFixed(0)} ${x.toFixed(1)} ${y.toFixed(1)})"/>`}}
$(’#histSvg’).innerHTML=s}
function setInf(i){const T=INF[i];$(’#infTitle’).textContent=T.t;$(’#infGross’).textContent=T.gross;$(’#infMicro’).textContent=T.micro;$(’#infWhy’).textContent=T.why;$(’#infPearl’).textContent=T.pearl;
$(’#infRisk’).innerHTML=T.risk.map(r=>`<span class="chip red">${r}</span>`).join(’’);drawGross(i);drawHist(i)}
$(’#infRange’).oninput=e=>setInf(+e.target.value);setInf(0);

/* ––––– Presentation ––––– */
const LUM={
stable:’<circle cx="20" cy="20" r="18" fill="#F1D9A9" stroke="#B89B88"/><ellipse cx="20" cy="14" rx="7" ry="6" fill="#C11B34"/>’,
spasm:’<circle cx="20" cy="20" r="18" fill="#E3A4AE" stroke="#B89B88"/><circle cx="20" cy="20" r="3" fill="#C11B34"/><path d="M6 20 H12 M34 20 H28 M20 6 V12 M20 34 V28" stroke="#6F0B1D" stroke-width="2"/>’,
ua:’<circle cx="20" cy="20" r="18" fill="#F1D9A9" stroke="#B89B88"/><ellipse cx="20" cy="15" rx="8" ry="6" fill="#5A0A18"/><ellipse cx="20" cy="11" rx="4.5" ry="3" fill="#C11B34"/>’,
nstemi:’<circle cx="20" cy="20" r="18" fill="#F1D9A9" stroke="#B89B88"/><ellipse cx="20" cy="15" rx="8" ry="6.5" fill="#5A0A18"/><circle cx="20" cy="12" r="1.6" fill="#C11B34"/>’,
stemi:’<circle cx="20" cy="20" r="18" fill="#F1D9A9" stroke="#B89B88"/><ellipse cx="20" cy="15" rx="9" ry="7.5" fill="#33050F"/><path d="M15 11 L25 19 M25 11 L15 19" stroke="#fff" stroke-width="1.6"/>’};
const SYN=[
[‘Stable angina’,‘stable’,‘Exertional pressure for 2 to 15 minutes, relieved by rest or nitroglycerin.’,‘Normal at rest. ST depression with stress.’,‘Normal’,‘Fixed plaque of about 70% or more. Demand exceeds capped supply, and ischemic metabolites excite cardiac afferents.’],
[‘Vasospastic (Prinzmetal)’,‘spasm’,‘Rest or early-morning pain, often in a younger smoker.’,‘Transient ST elevation.’,‘Normal’,‘Smooth muscle hyperreactivity and endothelial dysfunction cause focal spasm. Triggers: smoking, cocaine, triptans.’],
[‘Unstable angina’,‘ua’,‘New-onset, crescendo, or at rest.’,‘ST depression or T inversion, or normal.’,‘Normal’,‘Plaque rupture with a partial, transient thrombus. No myocyte death.’],
[‘NSTEMI’,‘nstemi’,‘Prolonged rest pain, usually over 20 minutes.’,‘ST depression or T inversion.’,‘Raised’,‘Partial or intermittent occlusion causes subendocardial necrosis.’],
[‘STEMI’,‘stemi’,‘Crushing pain with diaphoresis, nausea and dyspnea.’,‘ST elevation, later Q waves.’,‘Raised’,‘Complete thrombotic occlusion causes transmural necrosis.’]];
$(’#synTbl tbody’).innerHTML=SYN.map(r=>`<tr><td>${r[0]}</td><td><svg width="38" height="38" viewBox="0 0 40 40" aria-hidden="true">${LUM[r[1]]}</svg></td><td>${r[2]}</td><td>${r[3]}</td><td><span class="chip ${r[4]==='Raised'?'red':'grn'}">${r[4]}</span></td><td>${r[5]}</td></tr>`).join(’’);
const MECH=[
[‘Pressure on exertion’,‘Demand exceeds fixed supply. Adenosine, lactate and bradykinin from ischemic muscle excite cardiac afferents.’],
[‘Relief with rest or nitroglycerin’,‘Rest lowers demand. Nitroglycerin dilates veins, so preload, wall tension and demand fall.’],
[‘Pain in the arm or jaw’,‘Cardiac and somatic afferents converge on the same spinal segments.’],
[‘Diaphoresis and tachycardia’,‘Sympathetic surge from pain and falling output.’],
[‘Nausea and bradycardia in inferior MI’,‘Bezold–Jarisch reflex: vagal afferents from the inferior wall.’],
[‘S4 gallop’,‘The atrium contracts against a stiff, ischemic ventricle.’],
[‘S3 gallop and crackles’,‘Volume overload from a failing LV.’],
[‘New holosystolic murmur’,‘Papillary muscle rupture (mitral regurgitation) or septal rupture (VSD).’],
[‘Hypotension, JVD, clear lungs’,‘Right ventricular infarct: low LV preload.’],
[‘Silent or atypical presentation’,‘Autonomic neuropathy in diabetics and the elderly blunts pain. Women more often report dyspnea, fatigue and nausea.’]];
$(’#mechBody’).innerHTML=MECH.map(r=>`<tr><td>${r[0]}</td><td style="font-weight:400">${r[1]}</td></tr>`).join(’’);
const PAIN={
chest:[‘Central chest pressure’,‘Visceral afferents from the heart enter the cord at T1 to T4. The brain assigns the pain to those dermatomes: the sternum and left chest.’],
arm:[‘Left arm, ulnar side’,‘C8 to T1 fibers share spinal segments with cardiac afferents, so the pain is felt in the medial arm.’],
rarm:[‘Right arm (less typical)’,‘Less common than the left arm but still seen, because afferents from both sides converge.’],
jaw:[‘Jaw and neck’,‘Vagal afferents and trigeminal and cervical pathways converge in the brainstem and upper cord.’],
epi:[‘Epigastrium’,‘Inferior wall ischemia (RCA) often feels like indigestion, with nausea from vagal activity.’]};
$$(’.hot’).forEach(h=>h.onclick=()=>{$$(’.hot’).forEach(x=>x.classList.remove(‘sel’));h.classList.add(‘sel’);const p=PAIN[h.dataset.k];$(’#painT’).textContent=p[0];$(’#painD’).textContent=p[1]});
$$(’.hot’).forEach(h=>{h.setAttribute(‘tabindex’,‘0’);h.setAttribute(‘role’,‘button’);h.setAttribute(‘aria-label’,PAIN[h.dataset.k][0]);h.onkeydown=e=>{if(e.key===‘Enter’||e.key===’ ‘){e.preventDefault();h.onclick()}}});
{let b=0;const hb=$(’.hb’);ticks.push(dt=>{b=(b+dt*1.2)%1;if(!RM)hb.setAttribute(‘transform’,`translate(110 135) scale(${1+.07*g(b,.15,.07)}) translate(-110 -135)`)})}

/* ––––– Territories and 12-lead ––––– */
const TER={
LAD:{t:‘Left anterior descending’,sup:‘Anterior LV wall, anterior two thirds of the septum, apex.’,leads:‘V1 to V4 (septal V1–V2, anterior V3–V4). Proximal occlusion adds I and aVL.’,rec:‘Small, in II, III and aVF.’,cx:‘Cardiogenic shock, VSD, free wall rupture, LV aneurysm, bundle branch block and Mobitz II or complete block from septal damage.’,pearl:‘LAD occlusion is the most dangerous because it supplies the most muscle.’},
LCx:{t:‘Left circumflex’,sup:‘Lateral wall. The posterior wall in left-dominant hearts. The anterolateral papillary muscle shares dual supply with the LAD.’,leads:‘I, aVL, V5 and V6.’,rec:‘III and aVF. V1 to V3 if the posterior wall is involved.’,cx:‘Mitral regurgitation, and AV block in left-dominant hearts.’,pearl:‘The LCx territory can be ECG-silent. If the ECG is normal but pain persists, check V7 to V9.’},
RCA:{t:‘Right coronary artery’,sup:‘Inferior wall, posterior third of the septum, right ventricle, SA node (about 60%), AV node (about 90%), posteromedial papillary muscle.’,leads:‘II, III and aVF, with III higher than II.’,rec:‘I and aVL.’,cx:‘Bradycardia and AV block (usually reversible), RV infarct, posteromedial papillary muscle rupture.’,pearl:‘Inferior MI plus hypotension with clear lungs: check right-sided leads for RV infarct and avoid nitrates.’}};
const LEADS=[‘I’,‘aVR’,‘V1’,‘V4’,‘II’,‘aVL’,‘V2’,‘V5’,‘III’,‘aVF’,‘V3’,‘V6’];
const LSC={I:1,aVR:-.7,V1:.55,V4:1,II:1,aVL:.8,V2:.8,V5:1,III:.8,aVF:.9,V3:1,V6:1};
const PAT={
LAD:{V1:.28,V2:.5,V3:.52,V4:.45,V5:.2,I:.12,aVL:.14,II:-.1,III:-.14,aVF:-.12},
LCx:{I:.3,aVL:.36,V5:.4,V6:.4,III:-.2,aVF:-.16,V1:-.1,V2:-.1},
RCA:{II:.34,III:.5,aVF:.42,I:-.2,aVL:-.3,V1:.1}};
const TCOL={LAD:’#E0813A’,LCx:’#7C5CE0’,RCA:’#2A86C8’};
const Q={on:false,ans:null,answered:false,n:0,ok:0,streak:0};
let sel=‘LAD’;
function viewArtery(){return Q.on?Q.ans:sel}
function showInfo(){const hide=Q.on&&!Q.answered;const a=viewArtery();const T=TER[a];
$(’#terTitle’).textContent=hide?‘Which artery is occluded?’:T.t;
$(’#terSup’).textContent=hide?’?’:T.sup;$(’#terLeads’).textContent=hide?‘Read the shaded leads on the ECG below.’:T.leads;
$(’#terRec’).textContent=hide?’?’:T.rec;$(’#terCx’).textContent=hide?’?’:T.cx;$(’#terPearl’).textContent=hide?‘Hint: group the leads. Anterior, lateral and inferior leads each point to one vessel.’:T.pearl;
[‘RCA’,‘LAD’,‘LCx’].forEach(k=>{const o=document.getElementById(‘t_t’+k);if(o)o.setAttribute(‘opacity’,(!hide&&a===k)?.5:0);
const ag=document.getElementById(‘t_a’+k);if(ag){ag.querySelector(’.mid’).setAttribute(‘stroke’,(!hide&&a===k)?TCOL[k]:’#E0364D’);ag.querySelector(’.base’).setAttribute(‘stroke-width’,(!hide&&a===k)?14:10)}});
$$(’#terBtns button’).forEach(b=>{b.classList.toggle(‘sel’,!Q.on&&b.dataset.a===sel)})}
$$(’#terBtns button’).forEach(b=>b.onclick=()=>{const a=b.dataset.a;
if(Q.on&&!Q.answered){Q.answered=true;Q.n++;const right=a===Q.ans;if(right){Q.ok++;Q.streak++}else Q.streak=0;
$$(’#terBtns button’).forEach(x=>x.classList.remove(‘right’,‘wrong’));b.classList.add(right?‘right’:‘wrong’);if(!right)$$(’#terBtns button’).forEach(x=>{if(x.dataset.a===Q.ans)x.classList.add(‘right’)});
$(’#quizScore’).textContent=`${right?'Correct.':'Not quite.'} ${Q.ok}/${Q.n} right, streak ${Q.streak}`;$(’#quizBtn’).textContent=‘Next case’;showInfo();return}
if(Q.on&&Q.answered){return}
sel=a;showInfo()});
$(’#quizBtn’).onclick=()=>{if(!Q.on||Q.answered){Q.on=true;Q.answered=false;let a;do{a=[‘LAD’,‘LCx’,‘RCA’][Math.floor(Math.random()*3)]}while(a===Q.ans&&Math.random()<.7);Q.ans=a;
$$(’#terBtns button’).forEach(x=>x.classList.remove(‘right’,‘wrong’));$(’#quizBtn’).textContent=‘Exit quiz’;if(!Q.n)$(’#quizScore’).textContent=‘Pick the culprit artery.’;showInfo()}
else{Q.on=false;Q.answered=false;$$(’#terBtns button’).forEach(x=>x.classList.remove(‘right’,‘wrong’));$(’#quizBtn’).textContent=‘Quiz me’;$(’#quizScore’).textContent=’’;showInfo()}};
// when answered in quiz, a click on Exit quiz still works because answered state toggles the button text
$(’#quizBtn’).addEventListener(‘click’,()=>{});
showInfo();
new Scope($(’#ecg12’),{speed:90,hr:()=>76,lanes:12,len:s=>Math.floor(s.W/4)-16,
val:(p,l)=>{const L=LEADS[l],a=viewArtery(),st=(PAT[a][L]||0);return LSC[L]*ecg(p,{st:st,ta:st>.2?.42:.3})},
draw:s=>{const c=s.ctx,W=s.W,H=s.H,cw=W/4,ch=H/3,a=viewArtery(),hide=Q.on&&!Q.answered;c.clearRect(0,0,W,H);
LEADS.forEach((L,l)=>{const col=l%4,row=Math.floor(l/4),x0=col*cw,y0=row*ch,st=PAT[a][L]||0;
if(st>.15){c.fillStyle=TCOL[a]+‘33’;c.fillRect(x0+2,y0+2,cw-4,ch-4)}
c.strokeStyle=‘rgba(70,255,164,.07)’;c.lineWidth=1;c.strokeRect(x0+.5,y0+.5,cw,ch);
trace(c,s.buf[l],x0+8,cw-16,y0+ch*.64,ch*.4,st>.15?’#FFE08A’:’#46FFA4’,1.8,st>.15?6:0);
c.fillStyle=‘rgba(70,255,164,.95)’;c.font=‘700 12px ui-monospace,Menlo,monospace’;c.fillText(L,x0+8,y0+16)})}});

/* ––––– Biomarkers ––––– */
const MK=[
{k:‘Myoglobin’,c:’#E8A33D’,tp:6,a:1.8,tau:7,note:‘earliest but nonspecific’},
{k:‘CK-MB’,c:’#2E8FD0’,tp:18,a:1.8,tau:16,note:‘normal by 48 to 72 h’},
{k:‘Troponin’,c:’#B3122D’,tp:24,a:1.8,tau:80,note:‘stays up 7 to 10 days’}];
const pulse=(t,tp,a,tau)=>t<=0?0:t<tp?Math.pow(t/tp,a):Math.exp(-(t-tp)/tau);
const level=(m,t,re)=>pulse(t,m.tp,m.a,m.tau)+(re&&m.k!==‘Myoglobin’?.9*pulse(t-96,m.tp,m.a,m.tau):0);
const BX=t=>60+820*Math.sqrt(t/240), BY=v=>20+240*(1-v/1.4), THR=.06;
const bio=$(’#bioSvg’);
{let s=`<rect x="60" y="20" width="820" height="240" fill="none" stroke="var(--line)"/>`;
[0,6,12,24,48,72,120,168,240].forEach(t=>{const x=BX(t);s+=`<line x1="${x}" y1="20" x2="${x}" y2="260" stroke="var(--line)" stroke-dasharray="3 4"/><text x="${x}" y="280" text-anchor="middle" font-size="12" fill="var(--muted)">${t===0?'0':t<48?t+' h':(t/24)+' d'}</text>`});
s+=`<text x="470" y="312" text-anchor="middle" font-size="12" fill="var(--muted)">time since symptom onset (square-root scale)</text><text x="16" y="140" font-size="12" fill="var(--muted)" transform="rotate(-90 16 140)" text-anchor="middle">relative level</text>`;
s+=`<line x1="60" y1="${BY(THR)}" x2="880" y2="${BY(THR)}" stroke="var(--muted)" stroke-dasharray="6 4"/><text x="884" y="${BY(THR)-4}" font-size="11" fill="var(--muted)" text-anchor="end">detection threshold</text>`;
MK.forEach((m,i)=>{s+=`<path id="bp${i}" fill="none" stroke="${m.c}" stroke-width="3.2" stroke-linejoin="round"/><rect x="${74+i*140}" y="30" width="12" height="12" rx="3" fill="${m.c}"/><text x="${92+i*140}" y="41" font-size="13" fill="var(--ink)">${m.k}</text>`});
s+=`<g id="bcur"><line id="bl" y1="20" y2="260" stroke="var(--ink)" stroke-width="1.5"/>${MK.map((m,i)=>`<circle id="bd${i}" r="5.5" fill="${m.c}" stroke="var(--card)" stroke-width="2"/>`).join('')}</g>`;
bio.innerHTML=s}
function bioDraw(){const re=$(’#reinf’).checked;MK.forEach((m,i)=>{let d=’’;for(let t=0;t<=240;t+=1.5){d+=(t?‘L’:‘M’)+BX(t).toFixed(1)+’ ‘+BY(level(m,t,re)).toFixed(1)}$(’#bp’+i).setAttribute(‘d’,d)});bioCur()}
function fmtT(h){return h<48?Math.round(h)+’ h’:(h/24).toFixed(1)+’ days’}
function bioCur(){const re=$(’#reinf’).checked,v=+$(’#bioRange’).value/1000,t=240*v*v,x=BX(t);
$(’#bl’).setAttribute(‘x1’,x);$(’#bl’).setAttribute(‘x2’,x);
const up=[];MK.forEach((m,i)=>{const L=level(m,t,re);$(’#bd’+i).setAttribute(‘cx’,x);$(’#bd’+i).setAttribute(‘cy’,BY(L));if(L>THR)up.push(m.k)});
let msg=`At ${fmtT(t)}: `;
if(!up.length)msg+=‘nothing is detectable yet. One early negative troponin does not exclude MI, so repeat at 3 to 6 hours.’;
else msg+=`${up.join(', ')} ${up.length>1?'are':'is'} raised.`;
if(re&&t>110&&t<200)msg+=’ Troponin is still high from the first infarct, so it cannot tell you about a second one. CK-MB fell and rose again, which flags reinfarction.’;
else if(!re&&t>60&&t<=170&&up.includes(‘Troponin’)&&!up.includes(‘CK-MB’))msg+=’ CK-MB has normalized, but troponin stays up for 7 to 10 days, which makes it the marker for a late presentation.’;
$(’#bioMsg’).textContent=msg}
$(’#bioRange’).oninput=bioCur;$(’#reinf’).onchange=bioDraw;bioDraw();

/* ––––– Coronary steal ––––– */
const st=$(’#stealSvg’);
st.innerHTML=`<defs><marker id="sa" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="#5E0A1A"/></marker></defs> <path id="sTr" d="M10 105 H110" stroke="#C4283F" stroke-width="22" fill="none" stroke-linecap="round"/> <path id="sTop" d="M110 105 C140 105 140 52 175 52 H320" stroke="#C4283F" stroke-width="14" fill="none" stroke-linecap="round" style="transition:stroke-width .5s"/> <path id="sBot" d="M110 105 C140 105 140 158 175 158 H320" stroke="#C4283F" stroke-width="14" fill="none" stroke-linecap="round" style="transition:opacity .5s"/> <path id="fTop" d="M20 105 H110 C140 105 140 52 175 52 H320" stroke="#FFC9D1" stroke-width="2" fill="none" stroke-dasharray="3 12" class="cor-flow"/> <path id="fBot" d="M110 105 C140 105 140 158 175 158 H320" stroke="#FFC9D1" stroke-width="2" fill="none" stroke-dasharray="3 12" class="cor-flow"/> <rect x="232" y="148" width="22" height="7" rx="3" fill="#E7B83C" stroke="#8A6508"/><rect x="232" y="161" width="22" height="7" rx="3" fill="#E7B83C" stroke="#8A6508"/> <text x="243" y="186" text-anchor="middle" font-size="12" fill="var(--ink)">stenosis</text> <circle id="tTop" cx="365" cy="52" r="30" fill="#D26A80" stroke="#85213B" stroke-width="2"/><text x="365" y="56" text-anchor="middle" font-size="12" fill="#fff" font-weight="700">normal</text> <circle id="tBot" cx="365" cy="158" r="30" fill="#D26A80" stroke="#85213B" stroke-width="2" style="transition:fill .6s"/><text id="tBotT" x="365" y="162" text-anchor="middle" font-size="12" fill="#fff" font-weight="700">stenosed</text>`;
let stealOn=false;
function stealSet(on){stealOn=on;
$(’#sTop’).style.strokeWidth=on?28:14;$(’#sBot’).style.opacity=on?.45:1;
$(’#fTop’).style.animationDuration=on?’.45s’:‘1.1s’;$(’#fBot’).style.animationDuration=on?‘3.4s’:‘1.1s’;
$(’#tBot’).setAttribute(‘fill’,on?’#4C3A63’:’#D26A80’);$(’#tBotT’).textContent=on?‘ischemic’:‘stenosed’;
$(’#stealBtn’).textContent=on?‘Reverse with aminophylline’:‘Give adenosine’;
$(’#stealMsg’).textContent=on?‘Adenosine dilates the healthy arteriole, so resistance drops there and blood is diverted away. The stenosed branch was already maximally dilated, so its territory is starved. That ischemia shows up as a perfusion or wall-motion defect.’:‘Baseline: both territories are perfused. Adenosine acts on A2A receptors to dilate resistance vessels. Avoid it in bronchospasm, and hold caffeine beforehand.’}
$(’#stealBtn’).onclick=()=>stealSet(!stealOn);stealSet(false);

/* ––––– Drug cascade ––––– */
const cs=$(’#cascSvg’);
function cbox(id,x,y,w,h,l1,l2){return `<g><rect id="${id}" class="cbox" x="${x}" y="${y}" width="${w}" height="${h}" rx="10"/><text x="${x+w/2}" y="${y+h/2-(l2?4:-4)}" text-anchor="middle" font-weight="700">${l1}</text>${l2?`<text x="${x+w/2}" y="${y+h/2+14}" text-anchor="middle" font-size="11" fill="var(--muted)">${l2}</text>`:''}</g>`}
function badge(x,y,w,t){return `<g><rect x="${x}" y="${y}" width="${w}" height="24" rx="12" fill="color-mix(in srgb,var(--artery) 12%,var(--card))" stroke="var(--artery)" stroke-width="1.4"/><text x="${x+w/2}" y="${y+16}" text-anchor="middle" font-size="12" font-weight="700" fill="var(--artery)">${t}</text></g>`}
cs.innerHTML=`<defs><marker id="ca" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--muted)"/></marker></defs> <g fill="none" stroke="var(--muted)" stroke-width="2" stroke-dasharray="6 5" class="flowg" marker-end="url(#ca)"> <path class="cl" d="M170 190 C200 190 200 55 230 55"/><path class="cl" d="M170 190 C200 190 200 305 230 305"/> <path class="cl" d="M380 55 H410"/><path class="cl" d="M560 55 H590"/><path class="cl" d="M740 55 H760"/> <path class="cl" d="M380 305 H410"/><path class="cl" d="M560 305 H590"/><path class="cl" d="M820 90 V150"/><path class="cl" d="M740 305 H820 V236"/></g> ${cbox('c_rupt',20,150,150,80,'Plaque rupture','collagen + tissue factor')} ${cbox('c_adh',230,20,150,70,'Adhesion','GpIb binds vWF')} ${cbox('c_act',410,20,150,70,'Activation','releases ADP, TXA2')} ${cbox('c_gp',590,20,150,70,'GpIIb/IIIa','receptor switches on')} ${cbox('c_agg',760,20,120,70,'Aggregation','fibrinogen bridges')} ${cbox('c_tf',230,270,150,70,'Tissue factor','VIIa activates X to Xa')} ${cbox('c_thr',410,270,150,70,'Thrombin (IIa)','Xa makes thrombin')} ${cbox('c_fib',590,270,150,70,'Fibrin mesh','fibrinogen to fibrin')} ${cbox('c_clot',760,150,120,86,'Occlusive','thrombus')} ${badge(410,100,150,'Aspirin: COX-1')}${badge(410,128,150,'P2Y12 blockers')}${badge(590,100,150,'GpIIb/IIIa blockers')} ${badge(410,348,150,'Heparin: antithrombin')}${badge(590,348,150,'Alteplase: plasmin')}`;
const DR=[
{n:‘Aspirin’,hl:[‘c_act’],m:‘Aspirin irreversibly acetylates COX-1, so platelets can no longer make TXA2, a platelet activator and vasoconstrictor. Give it chewed and early.’},
{n:‘P2Y12 inhibitors’,hl:[‘c_act’,‘c_gp’],m:‘ADP from platelet granules binds P2Y12 and amplifies GpIIb/IIIa activation. Clopidogrel, prasugrel and ticagrelor block that loop, and are added to aspirin in ACS and after stenting.’},
{n:‘GpIIb/IIIa inhibitors’,hl:[‘c_gp’,‘c_agg’],m:‘Abciximab, eptifibatide and tirofiban block the final common pathway of aggregation. Reserved for high-risk PCI because of bleeding.’},
{n:‘Heparin’,hl:[‘c_tf’,‘c_thr’],m:‘Heparin binds antithrombin and speeds inhibition of Xa and thrombin, so the clot stops growing. It does not dissolve the existing clot.’},
{n:‘Fibrinolytics’,hl:[‘c_fib’,‘c_clot’],m:‘Alteplase converts plasminogen to plasmin, which digests fibrin. Use for STEMI when PCI cannot happen in time, within 12 hours of onset. Screen for intracranial hemorrhage risk.’},
{n:‘Statins’,hl:[],m:‘Not a thrombus drug. High-intensity statins shrink the lipid core, thicken the cap and calm inflammation, so the next rupture is less likely.’},
{n:‘β-blockers’,hl:[],m:‘These act on demand, not on the clot. Lower heart rate and contractility reduce O2 use, and longer diastole improves coronary filling. They cut post-MI mortality.’},
{n:‘Nitrates’,hl:[],m:‘NO raises cGMP and relaxes venous smooth muscle, so preload and wall tension fall. Symptom relief only. Avoid in RV infarct, hypotension and after PDE-5 inhibitors.’}];
DR.forEach((d,i)=>{const b=document.createElement(‘button’);b.textContent=d.n;b.onclick=()=>pickDrug(i);$(’#drugBtns’).appendChild(b)});
function pickDrug(i){const d=DR[i];$$(’#drugBtns button’).forEach((b,j)=>b.classList.toggle(‘on’,j===i));$$(’.cbox’).forEach(r=>r.classList.remove(‘hl’));d.hl.forEach(id=>document.getElementById(id).classList.add(‘hl’));$(’#drugMsg’).textContent=d.m}
pickDrug(0);

/* ––––– Algorithm flowchart ––––– */
const al=$(’#algoSvg’);
function an(x,y,w,h,cls,lines){const bold=lines[0];let t=`<text text-anchor="middle" x="${x+w/2}" y="${y+h/2-(lines.length-1)*8+4}"><tspan class="b" font-weight="700">${bold}</tspan>${lines.slice(1).map(l=>`<tspan x="${x+w/2}" dy="16">${l}</tspan>`).join('')}</text>`;
return `<rect class="nd ${cls}" x="${x}" y="${y}" width="${w}" height="${h}" rx="10"/>${t}`}
const ln=d=>`<path class="ln" d="${d}" marker-end="url(#aa)"/>`;
const lnn=d=>`<path class="ln" d="${d}"/>`;
al.innerHTML=`<defs><marker id="aa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--muted)"/></marker></defs> ${lnn('M480 60 V84')}${lnn('M170 84 H790')}${ln('M170 84 V110')}${ln('M480 84 V110')}${ln('M790 84 V110')} ${ln('M170 180 V206')}${ln('M480 180 V206')}${ln('M790 180 V206')} ${lnn('M170 266 V290')}${lnn('M102 290 H237')}${ln('M102 290 V318')}${ln('M237 290 V318')} ${lnn('M480 266 V290')}${lnn('M412 290 H547')}${ln('M412 290 V318')}${ln('M547 290 V318')} ${ln('M790 266 V318')} ${ln('M102 410 V446')}${ln('M237 410 V446')}${ln('M412 410 V446')}${ln('M547 410 V446')}${ln('M790 410 V446')} ${an(330,10,300,50,'',['Chest pain','12-lead ECG within 10 min, plus troponin'])} ${an(40,110,260,70,'r',['STEMI','ST elevation in contiguous leads'])} ${an(350,110,260,70,'y',['NSTE-ACS','ST depression, T inversion or normal ECG','Troponin up: NSTEMI. Normal: unstable angina'])} ${an(660,110,260,70,'g',['Stable chest pain','Exertional, troponin normal'])} ${an(40,206,260,60,'',['PCI available within 120 min','of first medical contact?'])} ${an(350,206,260,60,'',['Unstable, refractory pain, HF,','arrhythmia or high risk score?'])} ${an(660,206,260,60,'',['Pretest probability, then exercise','ECG, stress imaging or CTA'])} <text x="70" y="308" font-size="12" font-weight="700" fill="var(--ok)">Yes</text><text x="246" y="308" font-size="12" font-weight="700" fill="var(--warn)">No</text> <text x="382" y="308" font-size="12" font-weight="700" fill="var(--artery)">Yes</text><text x="556" y="308" font-size="12" font-weight="700" fill="var(--warn)">No</text> ${an(40,318,125,92,'g',['Primary PCI','door-to-balloon','90 min or less'])} ${an(175,318,125,92,'y',['Fibrinolytics','30 min or less','if under 12 h,','then transfer'])} ${an(350,318,125,92,'r',['Immediate','invasive strategy','within 2 h'])} ${an(485,318,125,92,'y',['Early invasive','24 to 72 h','by risk score'])} ${an(660,318,260,92,'g',['Positive or high-risk result:','cath, then PCI or CABG','Negative: risk-factor control'])} ${an(40,446,570,92,'',['All ACS: start now','Aspirin chewed, P2Y12 inhibitor, heparin','β-blocker, high-intensity statin, ACE inhibitor','Nitroglycerin for pain unless RV infarct or hypotension'])} ${an(660,446,260,92,'g',['Chronic therapy','Aspirin, statin, β-blocker or CCB','Nitroglycerin as needed, ranolazine','Smoking, BP and glucose control'])} ${an(40,558,880,72,'r',['Pitfalls','No fibrinolytics in NSTE-ACS. No nitrates in RV infarct, hypotension or recent PDE-5 inhibitor use.','No β-blockers in cocaine intoxication or shock. Nonselective β-blockers worsen vasospasm.'])}`;

/* ––––– Complications ––––– */
const COLS=[‘0–24 h’,‘1–3 d’,‘3–7 d’,‘7–14 d’,‘2–6 wk’,‘Over 6 wk’];
const GR=[
[‘Ventricular fibrillation’,1,3,‘Peak in the first hours’,’#D9822B’],
[‘Cardiogenic shock’,1,3,‘Large infarct’,’#8A1F3D’],
[‘Fibrinous pericarditis’,2,3,‘Day 1 to 3’,’#7C5CE0’],
[‘Papillary muscle rupture’,3,4,‘Day 2 to 7’,’#B3122D’],
[‘Septal rupture (VSD)’,3,5,‘Day 3 to 14’,’#B3122D’],
[‘Free wall rupture’,3,5,‘Peak day 5 to 7’,’#6F0B1D’],
[‘Mural thrombus’,3,6,‘Akinetic wall’,’#2A86C8’],
[‘Dressler syndrome’,5,7,‘Week 2 to 10’,’#7C5CE0’],
[‘LV aneurysm’,5,7,‘Scarred bulge’,’#2A86C8’]];
{const gt=$(’#gantt’);let h=’<div></div>’+COLS.map(c=>`<div class="h">${c}</div>`).join(’’);
GR.forEach((r,i)=>{const row=i+2;h+=`<div class="l" style="grid-row:${row};grid-column:1">${r[0]}</div><div class="bg" style="grid-row:${row};grid-column:2/8"></div><div class="b" style="grid-row:${row};grid-column:${r[1]+1}/${r[2]+1};background:${r[4]}">${r[3]}</div>`});
gt.innerHTML=h}
const CX=[
[‘Ventricular fibrillation’,‘Ischemic myocardium is electrically unstable: re-entry and abnormal automaticity.’,‘Sudden collapse, pulseless.’,‘Defibrillation, then reperfusion and an electrolyte check.’],
[‘Cardiogenic shock’,‘Loss of more than about 40% of LV muscle.’,‘Hypotension, cool extremities, raised wedge pressure.’,‘Revascularize, inotropes, mechanical support.’],
[‘Fibrinous pericarditis’,‘Transmural necrosis inflames the overlying epicardium.’,‘Pleuritic pain better leaning forward, friction rub, day 1 to 3.’,‘Aspirin or NSAID.’],
[‘Papillary muscle rupture’,‘Necrotic muscle is weakest at days 2 to 7. The posteromedial head has a single supply from the PDA.’,‘New holosystolic apical murmur to the axilla, flash pulmonary edema.’,‘Echo, vasodilator and balloon pump, urgent surgery.’],
[‘Septal rupture (VSD)’,‘Necrosis perforates the septum.’,‘New harsh holosystolic murmur at the left sternal border, thrill, step-up in O2 saturation in the RV.’,‘Echo, balloon pump, surgical repair.’],
[‘Free wall rupture’,‘Neutrophil enzymes and macrophages soften the wall before scar forms.’,‘Sudden hypotension or PEA, JVD, muffled sounds (tamponade).’,‘Pericardiocentesis and emergency surgery.’],
[‘Dressler syndrome’,‘Immune reaction to myocardial antigens, 2 to 10 weeks later.’,‘Fever, pleuritic pain, friction rub, raised ESR.’,‘NSAID or aspirin, colchicine.’],
[‘LV aneurysm and mural thrombus’,‘A thin scarred wall bulges in systole and blood stagnates.’,‘Persistent ST elevation, heart failure, arrhythmia, embolic stroke.’,‘Anticoagulate if thrombus is present, ACE inhibitor.’]];
$(’#cxBody’).innerHTML=CX.map(r=>`<tr><td>${r[0]}</td><td style="font-weight:400">${r[1]}</td><td style="font-weight:400">${r[2]}</td><td style="font-weight:400">${r[3]}</td></tr>`).join(’’);

/* ––––– Vignettes ––––– */
const VG=[
{t:‘Hypotension with clear lungs’,s:‘A 62-year-old man has 40 minutes of crushing chest pain. BP is 80/50 mm Hg, the lungs are clear and the neck veins are distended. ECG shows ST elevation in II, III and aVF.’,h:‘Which vessel feeds the right ventricle, and what does the left ventricle need from it?’,
q:[[’(a) Which artery is occluded?’,‘The right coronary artery, proximal enough to involve the RV branches.’],
[’(b) Why is he hypotensive with clear lungs?’,‘Right ventricular infarct. A failing RV cannot fill the LV, so preload and output fall. The lungs stay clear because the LV is not failing. Hypotension, JVD and clear lungs is the classic triad.’],
[’(c) What should you avoid, and what do you give instead?’,‘Avoid nitrates (and diuretics), which cut preload further. Give IV normal saline to restore RV preload, plus aspirin, a P2Y12 inhibitor, heparin and emergent PCI. Confirm with V4R.’]]},
{t:‘Pulmonary edema five days after PCI’,s:‘A 68-year-old diabetic woman had an inferior STEMI treated with PCI 5 days ago. She suddenly develops severe dyspnea and pulmonary edema. There is a new holosystolic apical murmur radiating to the axilla.’,h:‘Think about which structure has only one blood supply.’,
q:[[’(a) What is the diagnosis?’,‘Acute mitral regurgitation from papillary muscle rupture.’],
[’(b) Which structure, and why is it vulnerable?’,‘The posteromedial papillary muscle. It has a single supply, the posterior descending artery, whereas the anterolateral muscle has dual supply from the LAD and LCx. Necrotic muscle is weakest at days 2 to 7.’],
[’(c) What is the next test, and what is the immediate management?’,‘Echocardiography shows a flail leaflet and severe MR. Stabilize with afterload reduction (nitroprusside) and an intra-aortic balloon pump, then urgent surgical repair.’]]},
{t:‘Rest pain in the early morning’,s:‘A 45-year-old woman who smokes has episodes of chest pain at rest, usually in the early morning. ECG during an episode shows transient ST elevation. Troponin is normal and angiography shows no fixed stenosis.’,h:‘The vessel is normal between episodes. What changes during one?’,
q:[[’(a) What is the diagnosis and mechanism?’,‘Vasospastic (Prinzmetal) angina. Smooth muscle hyperreactivity and endothelial dysfunction (less NO) cause focal spasm and transient transmural ischemia.’],
[’(b) What is first-line treatment?’,‘Calcium channel blockers (diltiazem, verapamil, amlodipine), nitrates for attacks, and smoking cessation.’],
[’(c) Which commonly used drug class may worsen this?’,‘Nonselective β-blockers such as propranolol: unopposed α stimulation causes vasoconstriction. Also avoid cocaine and triptans.’]]}];

VG.push(
{t:‘Sharp pain two days after an anterior STEMI’,s:‘A 58-year-old man had an anterior STEMI treated with PCI two days ago. He now has sharp chest pain that is worse on inspiration and better when he leans forward. A scratching sound is heard at the left sternal edge. ECG shows widespread concave ST elevation with PR depression.’,h:‘Think about what lies directly over a transmural infarct, and what shape the ST segment has.’,
q:[[’(a) What is the diagnosis and why now?’,‘Fibrinous (acute) pericarditis. Transmural necrosis inflames the overlying epicardium and pericardium, which happens 1 to 3 days after the infarct.’],
[’(b) How does the ECG tell this apart from re-infarction?’,‘Pericarditis gives widespread saddle-shaped (concave) ST elevation with PR depression and no reciprocal change. Re-infarction gives convex (dome-shaped) ST elevation in one territory with reciprocal depression, and a new rise in troponin or CK-MB.’],
[’(c) What is the treatment, and what is it called if it appears 6 weeks later?’,‘NSAIDs with or without colchicine first-line, steroids second-line if these fail. After 2 to 10 weeks it is Dressler syndrome, an immune-mediated pericarditis, treated the same way.’]]},
{t:‘A normal ECG and a normal first troponin’,s:‘A 55-year-old man arrives 2 hours after the onset of crushing central chest pain with sweating. The ECG is normal and the first troponin is normal. Six hours after onset the repeat troponin is raised. The ECG still shows no ST elevation.’,h:‘The book gives a rule for how long after onset a single troponin can be trusted.’,
q:[[’(a) Could you exclude ACS on arrival?’,‘No. With onset under 3 hours, a normal ECG and a normal troponin, repeat the troponin (3 hours after onset, and 1 hour after the last sample). Troponin takes hours to rise.’],
[’(b) What is the final diagnosis, and what is happening in the artery?’,‘NSTEMI: a partial or intermittent occlusion causes subendocardial necrosis, so troponin rises without ST elevation. Normal troponin with the same story would be unstable angina.’],
[’(c) What is your immediate management and next decision?’,‘Chewed aspirin 300 mg plus ticagrelor, a nitrate for pain, and fondaparinux or LMWH. Oxygen only if hypoxic. Calculate a GRACE score: medium or high risk means coronary angiography and revascularization. Long term: SCAAB.’]]},
{t:‘Exertional tightness in a woman with asthma’,s:‘A 62-year-old woman with asthma has had central chest tightness on climbing stairs for 3 months. It lasts about 5 minutes and settles with rest. Her resting ECG is normal.’,h:‘Which first-line anti-anginal drug is contraindicated in asthma, and what is the next rung of the ladder?’,
q:[[’(a) What is the diagnosis, mechanism, and the first test?’,‘Chronic stable angina. A fixed atheromatous stenosis (about 70% or more) cannot raise flow on exertion, so demand exceeds supply. The resting ECG is usually normal. Start with an exercise ECG (ST depression) or CT coronary angiography if pretest probability is low. Invasive angiography is the gold standard.’],
[’(b) Which drug would you normally start first, and what do you use instead?’,‘A β-blocker is first-line, but it is contraindicated here because it can cause bronchospasm. Use a calcium channel blocker (amlodipine, nifedipine or diltiazem), with GTN spray for attacks. If angina persists add a long-acting nitrate, nicorandil, ranolazine, trimetazidine or ivabradine.’],
[’(c) What secondary prevention is needed, and when is revascularization indicated?’,‘Aspirin 75 mg daily (clopidogrel if intolerant), a statin even with normal cholesterol, and BP below 130/80 with ACE inhibitor if diabetic. Revascularize for left main or proximal LAD disease, 2 to 3 vessel disease with impaired LV function, angina limiting life despite optimal drugs, or more than 10% of myocardium at risk. PCI suits discrete lesions in fewer than 3 vessels. CABG suits 3 or more vessels or diabetes.’]]});
const grades={};
function ring(){const n=Object.values(grades).filter(v=>v===1).length,d=Object.keys(grades).length;
$(’#ringArc’).style.strokeDashoffset=188.5*(1-n/(VG.length*3));$(’#ringTxt’).textContent=`${n} of ${VG.length*3} parts correct`;
$(’#ringSub’).textContent=d?`${d} of ${VG.length*3} graded`:‘Grade each part after you reveal the answers.’}
VG.forEach((v,vi)=>{const c=document.createElement(‘div’);c.className=‘card vig’;
c.innerHTML=`<h3>Vignette ${vi+1}: ${v.t}</h3><p>${v.s}</p>`+v.q.map((q,qi)=>`<div class="qa"><label for="a${vi}${qi}">${q[0]}</label><textarea id="a${vi}${qi}" rows="2" placeholder="Your answer"></textarea><div class="ans"><b>Answer:</b> ${q[1]}</div><div class="grade"><button class="y" data-g="1">I got it</button><button class="n" data-g="0">I missed it</button></div></div>`).join(’’)
+`<details><summary class="muted" style="cursor:pointer">Hint</summary><p class="muted">${v.h}</p></details><div class="vrow" style="margin-top:12px"><button class="primary chk" disabled>Check my answers</button><button class="skip muted">Show answers without trying</button></div>`;
$(’#vigs’).appendChild(c);
const chk=c.querySelector(’.chk’);
c.querySelectorAll(‘textarea’).forEach(t=>t.oninput=()=>{chk.disabled=![…c.querySelectorAll(‘textarea’)].some(x=>x.value.trim())});
const rev=()=>{c.classList.add(‘rev’);chk.disabled=true;c.querySelector(’.skip’).style.display=‘none’};
chk.onclick=rev;c.querySelector(’.skip’).onclick=rev;
c.querySelectorAll(’.qa’).forEach((qa,qi)=>qa.querySelectorAll(’.grade button’).forEach(b=>b.onclick=()=>{grades[vi+’-’+qi]=+b.dataset.g;qa.querySelectorAll(’.grade button’).forEach(x=>x.classList.toggle(‘on’,x===b));ring()}))});
ring();

/* ––––– Nav and progress ––––– */
const secs=$$(‘main section[id]’),links=$$(’#nav a’);
function onScroll(){const h=document.documentElement,max=h.scrollHeight-innerHeight;$(’#prog’).style.width=(max>0?scrollY/max*100:0)+’%’;
let cur=null;secs.forEach(s=>{if(s.getBoundingClientRect().top<innerHeight*.35)cur=s.id});links.forEach(a=>a.classList.toggle(‘cur’,a.getAttribute(‘href’)===’#’+cur))}
addEventListener(‘scroll’,onScroll,{passive:true});onScroll();

/* =============== NEW CONTENT (textbook-based) =============== */
const tx=(x,y,t,o)=>`<text x="${x}" y="${y}" ${o||''}>${t}</text>`;
function wrapT(t,n){const w=t.split(’ ‘);const L=[];let c=’’;w.forEach(x=>{if((c+’ ‘+x).trim().length>n&&c){L.push(c);c=x}else c=(c+’ ’+x).trim()});if(c)L.push(c);return L}

/* —– ACS continuum —– */
{const s=$(’#contSvg’);let h=’’;
const C=[[‘Stable angina’,‘stable’,‘Fixed plaque’,‘Normal at rest’,‘Normal’,0],[‘Unstable angina’,‘ua’,‘Partial, transient clot’,‘ST↓ or T↓’,‘Normal’,.12],[‘NSTEMI’,‘nstemi’,‘Partial or intermittent’,‘ST↓ or T↓’,‘Raised’,.45],[‘STEMI’,‘stemi’,‘Complete occlusion’,‘ST↑’,‘Raised’,1]];
C.forEach((c,i)=>{const x=10+i*130;
h+=`<svg x="${x+22}" y="6" width="66" height="66" viewBox="0 0 40 40">${LUM[c[1]]}</svg>`;
h+=tx(x+55,90,c[0],‘text-anchor=“middle” font-weight=“700” font-size=“13” fill=“var(–ink)”’);
h+=tx(x+55,106,c[2],‘text-anchor=“middle” font-size=“10.5” fill=“var(–muted)”’);
h+=tx(x+55,128,‘ECG: ‘+c[3],‘text-anchor=“middle” font-size=“11” fill=“var(–ink)”’);
h+=tx(x+55,146,‘Troponin: ‘+c[4],‘text-anchor=“middle” font-size=“11” fill=”’+(c[4]===‘Raised’?‘var(–artery)’:‘var(–ink)’)+’” font-weight=”’+(c[4]===‘Raised’?700:400)+’”’);
h+=`<rect x="${x+10}" y="160" width="90" height="16" rx="8" fill="var(--soft)" stroke="var(--line)"/><rect x="${x+10}" y="160" width="${Math.max(0,90*c[5])}" height="16" rx="8" fill="var(--artery)" opacity=".85"/>`;
h+=tx(x+55,192,c[5]<.2?‘no necrosis’:c[5]===.45?‘subendocardial’:‘transmural’,‘text-anchor=“middle” font-size=“10.5” fill=“var(–muted)”’)});
h+=`<defs><marker id="ctA" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L10 5 L0 10z" fill="var(--artery)"/></marker></defs><path d="M30 214 H500" stroke="var(--artery)" stroke-width="3" stroke-dasharray="7 5" class="cor-flow" marker-end="url(#ctA)" fill="none"/>`;
h+=tx(270,236,‘more occlusion, more necrosis’,‘text-anchor=“middle” font-size=“11.5” fill=“var(–muted)”’);
s.innerHTML=h}

/* —– Chest pain tree —– */
{const T=$(’#treeSvg’);
const HRT=‘M40 70 C8 48 12 14 40 30 C68 14 72 48 40 70Z’;
const ICON={
stable:`<path d="${HRT}" fill="#E07088" stroke="#7A1D33" stroke-width="2"/><path d="M4 38 H16 M12 33 L17 38 L12 43 M76 38 H64 M68 33 L63 38 L68 43" stroke="#15212F" stroke-width="2.4" fill="none" stroke-linecap="round"/>`,
unstable:`<path d="${HRT}" fill="#E07088" stroke="#7A1D33" stroke-width="2"/><path d="M45 22 L31 44 H42 L35 62 L53 38 H42 Z" fill="#FFD84A" stroke="#7A5A00"/>`,
mi:`<path d="${HRT}" fill="#E07088" stroke="#7A1D33" stroke-width="2"/><path d="M40 70 C24 60 20 44 30 34 C42 44 52 58 40 70Z" fill="#3A0A18"/><path d="M50 14 L42 28 H50 L44 40" stroke="#FFD84A" stroke-width="3" fill="none"/>`,
pneu:`<path d="M35 14 C21 20 11 44 13 66 C23 72 33 66 35 58Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><path d="M45 14 C59 20 69 44 67 66 C57 72 47 66 45 58Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><ellipse cx="24" cy="52" rx="9" ry="8" fill="#7C5CA8" opacity=".8"/><path d="M40 4 V34 M40 34 L32 44 M40 34 L48 44" stroke="#15212F" stroke-width="2.5" fill="none"/>`,
pe:`<path d="M35 14 C21 20 11 44 13 66 C23 72 33 66 35 58Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><path d="M45 14 C59 20 69 44 67 66 C57 72 47 66 45 58Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><path d="M40 8 V30 M40 30 L26 42 M40 30 L54 42" stroke="#2E5C8A" stroke-width="3.5" fill="none"/><ellipse cx="30" cy="39" rx="6" ry="3.5" fill="#5A0A18" transform="rotate(-38 30 39)"/><path d="M14 62 L22 48 L26 66Z" fill="#7C5CA8" opacity=".75"/>`,
ptx:`<path d="M31 14 C17 20 8 44 10 66 C20 72 29 66 31 58Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><path d="M52 32 C58 36 62 46 60 56 C56 60 52 56 52 50Z" fill="#F4B6C0" stroke="#A04058" stroke-width="2"/><path d="M48 14 C62 20 72 44 70 66" stroke="#8793A3" stroke-width="2" stroke-dasharray="3 3" fill="none"/><circle cx="64" cy="38" r="2" fill="#2E5C8A"/><circle cx="62" cy="48" r="2" fill="#2E5C8A"/><path d="M36 4 V32" stroke="#15212F" stroke-width="2.5"/>`,
peri:`<path d="M40 74 C0 50 4 4 40 22 C76 4 80 50 40 74Z" fill="none" stroke="#7C5CE0" stroke-width="3" stroke-dasharray="4 3"/><path d="${HRT}" fill="#E07088" stroke="#7A1D33" stroke-width="2" transform="translate(10 8) scale(.75)"/><path d="M62 40 q6 -4 0 -8 M66 44 q8 -6 0 -12" stroke="#7C5CE0" stroke-width="2" fill="none"/>`,
gerd:`<rect x="34" y="4" width="12" height="42" rx="6" fill="#E6A48F" stroke="#9B5B48" stroke-width="2"/><path d="M26 52 C18 74 58 80 62 60 C64 48 46 44 40 50Z" fill="#F0C0A8" stroke="#9B5B48" stroke-width="2"/><path d="M40 12 C32 24 34 32 40 38 C46 32 48 24 40 12Z" fill="#F7931E" stroke="#B45A00"/>`,
diss:`<rect x="26" y="4" width="28" height="72" rx="12" fill="#C4283F" stroke="#5E0A1A" stroke-width="2"/><path d="M40 10 L46 28 L36 46 L44 70" stroke="#fff" stroke-width="3.5" fill="none" stroke-linecap="round"/>`,
msk:`<path d="M8 22 C28 12 52 12 72 22 M6 36 C28 26 52 26 74 36 M6 50 C28 40 52 40 74 50 M10 64 C30 54 50 54 70 64" stroke="#B89B88" stroke-width="5" fill="none" stroke-linecap="round"/><rect x="36" y="10" width="8" height="58" rx="3" fill="#D9C4B3"/><circle cx="54" cy="38" r="8" fill="#B3122D"/><path d="M54 26 V16" stroke="#15212F" stroke-width="3" stroke-linecap="round"/>`};
const DX={
stable:[‘Stable angina’,ICON.stable,‘Retrosternal pressure only on effort, gone with rest or GTN, usually under 10 minutes.’,‘A fixed plaque limits flow reserve, so pain appears only when demand rises. Rest restores balance within minutes.’,‘Resting ECG is often normal. Exercise ECG (functional) or CT coronary angiography (anatomical).’,‘Chronic’,‘grn’],
unstable:[‘Unstable angina’,ICON.unstable,‘The same pain, but now also at rest, new in onset, or crescendo.’,‘A ruptured plaque with a partial, transient thrombus lowers supply even at rest. No myocytes die, so troponin stays normal.’,‘ECG may show ST depression or T inversion. Serial troponin stays normal.’,‘Urgent’,‘amb’],
mi:[‘Myocardial infarction’,ICON.mi,‘Pain with vomiting and sweating, the worst ever, lasting 30 minutes or more and unrelieved by rest or GTN.’,‘Prolonged occlusion causes necrosis. Pain triggers a sympathetic surge (sweating, pallor), and vagal stimulation from the inferior wall adds vomiting.’,‘ECG within 10 minutes, then serial troponin.’,‘Emergency’,‘red’],
pneu:[‘Pneumonia’,ICON.pneu,‘Pleuritic, lateralized pain with fever, cough or other signs of chest infection.’,‘Inflamed pleura over consolidated lung rubs with each breath, so pain is worse on inspiration.’,‘CXR consolidation, inflammatory markers.’,‘Urgent’,‘amb’],
pe:[‘Pulmonary embolus’,ICON.pe,‘Pleuritic pain with breathlessness, fast heart rate and cyanosis, but a clear chest.’,‘An embolus infarcts the lung periphery under the pleura, while the blocked vascular bed causes hypoxemia and tachycardia without airway signs.’,‘D-dimer if probability is low, CT pulmonary angiography or V/Q scan.’,‘Emergency’,‘red’],
ptx:[‘Pneumothorax’,ICON.ptx,‘Lateralized pleuritic pain, reduced air entry, breathlessness and, if tension, tracheal deviation.’,‘Air in the pleural space collapses the lung. Tension pushes the mediastinum away from the affected side and kinks venous return.’,‘CXR. Do not delay decompression in tension pneumothorax.’,‘Emergency if tension’,‘red’],
peri:[‘Pericarditis’,ICON.peri,‘Central chest pain that is better sitting forward, with a pericardial rub.’,‘Leaning forward moves the heart off the inflamed pericardium. The rub is two inflamed layers sliding.’,‘ECG: widespread saddle ST elevation with PR depression. Echo for effusion.’,‘Urgent’,‘amb’],
gerd:[‘Oesophageal reflux’,ICON.gerd,‘Burning pain provoked by lying flat and relieved by antacid.’,‘Lying flat lets stomach acid wash into the oesophagus. Antacid neutralizes it.’,‘Trial of acid suppression. Endoscopy in selected patients, after cardiac causes are excluded.’,‘Common’,‘grn’],
diss:[‘Aortic dissection’,ICON.diss,‘Sudden tearing pain at the front of the chest, spreading to the neck and then the back, severe within minutes.’,‘Blood splits the aortic wall, and the pain is maximal at onset, following the tear as it propagates.’,‘CT angiography in selected patients. Avoid anticoagulants or thrombolytics until excluded.’,‘Emergency’,‘red’],
msk:[‘Musculoskeletal pain’,ICON.msk,‘A tender spot that reproduces the pain.’,‘Chest wall pain is reproduced by pressing or moving the structure that is hurting.’,‘Diagnosis of exclusion once ECG and troponin are normal.’,‘Usually benign’,‘grn’]};
const NODES=[
[‘root’,null,450,6,120,‘Chest pain’,‘grp’],
[‘A’,‘root’,10,70,230,‘Retrosternal tight or ache, radiating to left arm or jaw’,‘sym’],
[‘A1’,‘A’,10,150,105,‘Only on effort’,‘sym’],[‘A2’,‘A’,125,150,115,’+ vomiting, sweating, worst pain ever’,‘sym’],
[‘stable’,‘A1’,10,225,105,‘Stable angina’,‘dx’],[‘rest’,‘stable’,10,285,105,‘Also at rest’,‘cond’],[‘unstable’,‘rest’,10,345,105,‘Unstable angina’,‘dx’],
[‘mi’,‘A2’,125,345,115,‘Myocardial infarct’,‘dx’],
[‘B’,‘root’,480,70,110,‘Pleuritic’,‘sym’],
[‘B1’,‘B’,270,150,190,‘Lateralized, with or without pleural rub’,‘sym’],
[‘B1a’,‘B1’,255,225,105,‘Symptoms and signs of chest infection’,‘sym’],[‘pneu’,‘B1a’,255,345,105,‘Pneumonia’,‘dx’],
[‘B1b’,‘B1’,370,225,105,‘Breathless, no chest signs, fast pulse, cyanosis’,‘sym’],[‘pe’,‘B1b’,370,345,105,‘Pulmonary embolus’,‘dx’],
[‘B1c’,‘B1’,485,225,105,‘Reduced air entry, breathless, tracheal deviation’,‘sym’],[‘ptx’,‘B1c’,485,345,105,‘Pneumothorax’,‘dx’],
[‘B2’,‘B’,610,150,150,‘Central chest, better sitting forward, pericardial rub’,‘sym’],[‘peri’,‘B2’,610,345,150,‘Pericarditis’,‘dx’],
[‘E’,‘root’,790,70,100,‘Tender spot replicates pain’,‘sym’],[‘msk’,‘E’,790,345,100,‘Musculoskeletal chest pain’,‘dx’],
[‘C’,‘root’,900,70,95,‘Burning, worse lying flat, relieved by antacid’,‘sym’],[‘gerd’,‘C’,900,345,95,‘Oesophageal reflux’,‘dx’],
[‘D’,‘root’,1005,70,90,‘Tearing, anterior chest to neck to back, within minutes, severe’,‘sym’],[‘diss’,‘D’,1005,345,90,‘Aortic dissection’,‘dx’]];
const M={};NODES.forEach(n=>{const L=wrapT(n[5],Math.floor((n[4]-10)/5.9));M[n[0]]={id:n[0],p:n[1],x:n[2],y:n[3],w:n[4],t:n[5],ty:n[6],L,h:Math.max(30,L.length*14+14)}});
let svg=’’;
NODES.forEach(n=>{const c=M[n[0]];if(!c.p)return;const p=M[c.p];const px=p.x+p.w/2,py=p.y+p.h,cx=c.x+c.w/2,cy=c.y,my=py+(cy-py)/2;
svg+=`<path class="te" id="e_${c.id}" d="M${px} ${py} V${my} H${cx} V${cy}"/>`});
NODES.forEach(n=>{const c=M[n[0]];
const L=c.L.map((l,i)=>`<tspan x="${c.x+c.w/2}" dy="${i?14:0}">${l}</tspan>`).join(’’);
svg+=`<g id="n_${c.id}" ${c.ty==='dx'?'tabindex="0" role="button" aria-label="'+c.t+'"':''}><rect class="tn ${c.ty}" x="${c.x}" y="${c.y}" width="${c.w}" height="${c.h}" rx="8"/><text class="tt ${c.ty==='grp'?'w':''}" text-anchor="middle" x="${c.x+c.w/2}" y="${c.y+(c.h-c.L.length*14)/2+11}">${L}</text></g>`});
svg+=`<rect x="10" y="398" width="1085" height="36" rx="8" fill="color-mix(in srgb,var(--artery) 10%,var(--card))" stroke="var(--artery)"/><text x="552" y="420" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--ink)">Useful investigations. In all: CXR, ECG, cardiac enzymes (troponin). In selected patients: ABG, CT, V/Q scan, D-dimer, endoscopy.</text>`;
T.innerHTML=svg;
function pick(id){$$(’#treeSvg .tn’).forEach(r=>r.classList.remove(‘on’));$$(’#treeSvg .te’).forEach(r=>r.classList.remove(‘on’));
let k=id;while(k){const n=document.getElementById(‘n_’+k);if(n)n.querySelector(‘rect’).classList.add(‘on’);const e=document.getElementById(‘e_’+k);if(e)e.classList.add(‘on’);k=M[k].p}
const d=DX[id];$(’#dxIcon’).innerHTML=d[1];$(’#dxT’).textContent=d[0];$(’#dxKey’).textContent=d[2];$(’#dxKey’).classList.remove(‘muted’);$(’#dxWhy’).textContent=d[3];$(’#dxTest’).textContent=d[4];const c=$(’#dxDanger’);c.textContent=d[5];c.className=’chip ‘+d[6]}
Object.keys(DX).forEach(id=>{const n=document.getElementById(‘n_’+id);n.onclick=()=>pick(id);n.onkeydown=e=>{if(e.key===‘Enter’||e.key===’ ’){e.preventDefault();pick(id)}}});
pick(‘mi’)}

/* —– Risk factor simulator —– */
{const RF=[
[‘Diabetes mellitus’,‘m’,1.5,‘Hyperglycemia glycates proteins and lipoproteins, impairs NO, favors small dense LDL and a prothrombotic state. Diabetic neuropathy also hides the pain.’],
[‘Obesity and sedentary life’,‘m’,1.25,‘Drives insulin resistance, hypertension, dyslipidemia and chronic inflammation.’],
[‘Smoking’,‘m’,1.55,‘Carbon monoxide and oxidants injure the endothelium, nicotine raises HR and BP, platelets become stickier and HDL falls.’],
[‘Hypertension’,‘m’,1.35,‘High shear stress injures the endothelium and favors LDL entry. LV hypertrophy raises demand.’],
[‘Dyslipidemia’,‘m’,1.55,‘Raised LDL supplies the lipid core. Low HDL means less reverse cholesterol transport.’],
[‘Age’,‘n’,1,‘Cumulative exposure and endothelial wear. It sets the baseline rather than the speed.’],
[‘Male sex’,‘n’,1.2,‘Disease comes earlier. Oestrogen protects until the menopause.’],
[‘South Asian ethnicity’,‘n’,1.3,‘Earlier, more diffuse disease: insulin resistance, central obesity, small dense LDL and high Lp(a).’],
[‘Family history’,‘n’,1.4,‘First-degree relative with cardiovascular disease under 55 (men) or 65 (women): premature CAD.’],
[‘Previous MI’,‘n’,1.5,‘Established atherosclerosis with a high recurrence risk.’]];
const on=new Set();
RF.forEach((r,i)=>{const b=document.createElement(‘button’);b.textContent=r[0];b.onclick=()=>{on.has(i)?on.delete(i):on.add(i);b.classList.toggle(‘on’);$(’#rfMech’).textContent=r[0]+’: ‘+r[3];draw()};$(r[1]===‘m’?’#rfMod’:’#rfNon’).appendChild(b)});
function draw(){let c=.0453;on.forEach(i=>c*=RF[i][2]);
const f=a=>Math.min(100,c*Math.pow(Math.max(0,a-20),1.7));
const X=a=>50+(a-20)/65*450,Y=v=>200-v*1.8;
let h=`<rect x="50" y="20" width="450" height="180" fill="none" stroke="var(--line)"/>`;
[20,30,40,50,60,70,80].forEach(a=>h+=`<text x="${X(a)}" y="216" text-anchor="middle" font-size="11" fill="var(--muted)">${a}</text>`);
[0,25,50,70,100].forEach(v=>h+=`<text x="44" y="${Y(v)+4}" text-anchor="end" font-size="11" fill="var(--muted)">${v}%</text>`);
h+=`<line x1="50" x2="500" y1="${Y(70)}" y2="${Y(70)}" stroke="var(--artery)" stroke-dasharray="6 4"/><text x="496" y="${Y(70)-5}" text-anchor="end" font-size="11" fill="var(--artery)">flow-limiting (about 70%)</text>`;
let d=’’;for(let a=20;a<=85;a+=1)d+=(a>20?‘L’:‘M’)+X(a).toFixed(1)+’ ‘+Y(f(a)).toFixed(1);
h+=`<path d="${d}" fill="none" stroke="var(--artery)" stroke-width="3.2"/>`;
const a70=20+Math.pow(70/c,1/1.7);
if(a70<=85)h+=`<circle cx="${X(a70)}" cy="${Y(70)}" r="6" fill="var(--artery)" stroke="var(--card)" stroke-width="2"/>`;
h+=`<text x="275" y="234" text-anchor="middle" font-size="11" fill="var(--muted)">age (years)</text>`;
$(’#rfChart’).innerHTML=h;$(’#rfOut’).textContent=a70<=85?`Reaches about 70% stenosis near age ${Math.round(a70)} (illustrative).`:‘Does not reach 70% within a normal lifespan (illustrative).’}
draw()}

/* —– Ischemic cascade —– */
{const rg=$(’#casRange’),cv=$(’#lvCv’),cx=cv.getContext(‘2d’);let W=0,H=0,v=0;const vis=watch(cv);
const STEPS=[[3,‘Perfusion mismatch’,‘Within seconds the subendocardium goes short first: highest wall tension, longest diffusion path, and squeezed by systole.’],
[10,‘Metabolic change’,‘Aerobic metabolism fails. Lactate rises, pH falls and ATP drops.’],
[25,‘Diastolic dysfunction’,‘Relaxation needs ATP to pump Ca²⁺ back into the sarcoplasmic reticulum. The wall stiffens, end-diastolic pressure rises and an S4 can appear.’],
[45,‘Systolic dysfunction’,‘Contraction weakens: regional hypokinesis, then akinesis. Wall-motion change shows on echo before any pain.’],
[65,‘ECG changes’,‘Ischemic injury current shifts the ST segment, with depression for subendocardial and elevation for transmural ischemia.’],
[82,‘Angina’,‘Pain is a late event, which is why silent ischemia is common, especially in diabetics.’],
[96,‘Necrosis if it persists’,‘After about 20 to 40 minutes of total occlusion, injury becomes irreversible.’]];
$(’#casL’).innerHTML=STEPS.map(s=>`<li><i></i><div><b>${s[1]}</b><br><span>${s[2]}</span></div></li>`).join(’’);
const lis=$$(’#casL li’);
function size(){const r=cv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);cv.width=r.width*d;cv.height=r.height*d;W=r.width;H=r.height;cx.setTransform(d,0,0,d,0,0)}
size();addEventListener(‘resize’,size);
function upd(){v=+rg.value;const m=v*.3;$(’#casOut’).textContent=m<1?Math.round(m*60)+’ s’:m.toFixed(0)+’ min’;lis.forEach((li,i)=>li.classList.toggle(‘on’,v>=STEPS[i][0]));
const p=$(’#casPain’);if(v>=96){p.className=‘chip red pulse’;p.textContent=‘Necrosis beginning’}else if(v>=82){p.className=‘chip red pulse’;p.textContent=‘Angina’}else{p.className=‘chip’;p.textContent=‘No pain yet’}}
let pt=null;function stopP(){if(pt){clearInterval(pt);pt=null;$(’#casPlay’).textContent=‘Play’}}
rg.oninput=()=>{stopP();upd()};upd();
$(’#casPlay’).onclick=()=>{if(pt){stopP();return}$(’#casPlay’).textContent=‘Pause’;rg.value=0;upd();pt=setInterval(()=>{if(+rg.value>=100){stopP();return}rg.value=+rg.value+1;upd()},150)};
let T=0;
ticks.push(dt=>{if(!vis.v||!W)return;T+=dt;const ph=(T*1.25)%1,c=sig((ph-.1)/.04)-sig((ph-.45)/.06);
cx.clearRect(0,0,W,H);const X0=W/2,Y0=H/2,sc=Math.min(W,H)/230;
const hypo=clamp((v-45)/25,0,1)*.95,dd=clamp((v-25)/20,0,1),isch=clamp(v/60,0,1);
for(let a=0;a<360;a+=4){const a1=a*Math.PI/180,a2=(a+4.5)*Math.PI/180;const dA=((a-(-60)+540)%360)-180;const m=Math.pow(clamp(1-Math.abs(dA)/55,0,1),.5);
const cl=c*(1-hypo*m),rin=(44-5*dd*m-20*cl)*sc,rout=rin+(16+8*cl)*sc;
const r=Math.round(200+(106-200)*isch*m),gg=Math.round(90+(74-90)*isch*m),b=Math.round(114+(124-114)*isch*m);
cx.fillStyle=`rgb(${r},${gg},${b})`;cx.beginPath();cx.moveTo(X0+Math.cos(a1)*rin,Y0+Math.sin(a1)*rin);cx.lineTo(X0+Math.cos(a1)*rout,Y0+Math.sin(a1)*rout);cx.lineTo(X0+Math.cos(a2)*rout,Y0+Math.sin(a2)*rout);cx.lineTo(X0+Math.cos(a2)*rin,Y0+Math.sin(a2)*rin);cx.closePath();cx.fill()}
cx.font=‘12px system-ui’;cx.fillStyle=’#7a5a5a’;cx.fillText(‘LV’,X0-7,Y0+4);
if(v>3){const ang=-60*Math.PI/180;cx.strokeStyle=’#E8283F’;cx.lineWidth=2;cx.setLineDash([4,4]);cx.beginPath();cx.arc(X0,Y0,74*sc,ang-.85,ang+.85);cx.stroke();cx.setLineDash([]);cx.fillStyle=’#E8283F’;cx.fillText(‘ischemic wall’,X0+22*sc,Y0-84*sc)}});
new Scope($(’#casEcg’),{speed:95,hr:()=>70+Math.round(v*.2),val:p=>{const k=clamp((v-62)/20,0,1);return ecg(p,{st:-.42*k,ta:.3-.5*k})},
draw:s=>{const c=s.ctx;c.clearRect(0,0,s.W,s.H);gridBg(c,s.W,s.H,12,‘rgba(70,255,164,.08)’);trace(c,s.buf[0],0,s.W,s.H*.66,s.H*.5,’#46FFA4’,2,6)}})}

/* —– Angina pain strips —– */
{const S=$(’#painStrips’);
const strip=(title,sub,peaks,col,plateau)=>{const W=300,Hh=110,X=h=>14+h/24*(W-28);let d=`M${X(0)} 90`;
for(let x=0;x<=24;x+=.1){let y=0;peaks.forEach(p=>{y+=p[1]*Math.exp(-((x-p[0])**2)/(2*p[2]*p[2]))});if(plateau){y+=plateau[2]*(sig((x-plateau[0])/.08)-sig((x-plateau[1])/.08))}d+=` L${X(x).toFixed(1)} ${(90-Math.min(y,70)).toFixed(1)}`}
let h=`<svg viewBox="0 0 ${W} ${Hh}" aria-hidden="true"><rect x="14" y="90" width="${W-28}" height="1" fill="var(--muted)"/>`;
[0,6,12,18,24].forEach(t=>h+=`<text x="${X(t)}" y="106" text-anchor="middle" font-size="10" fill="var(--muted)">${t}h</text>`);
h+=`<path d="${d} L${X(24)} 90Z" fill="${col}" opacity=".35"/><path d="${d}" fill="none" stroke="${col}" stroke-width="2.4"/></svg>`;
return `<div class="card pstrip"><h4>${title}</h4>${h}<p class="muted" style="margin:4px 0 0;font-size:.88rem">${sub}</p></div>`};
S.innerHTML=strip(‘Stable angina’,‘Brief spikes after effort: stairs, a brisk walk, a cold morning. Each lasts under 10 minutes.’,[[8,60,.18],[13,55,.15],[18,65,.18]],’#2E5C8A’)
+strip(‘Prinzmetal angina’,‘Clusters at rest in the small hours, when vagal tone is high and spasm is more likely.’,[[3.8,62,.25],[4.7,58,.2],[5.4,35,.2]],’#7C5CE0’)
+strip(‘Acute coronary syndrome’,‘A prolonged block of pain for 30 minutes or more that rest and GTN do not relieve.’,[],’#B3122D’,[13.2,14.2,66])}

/* —– CCS grading —– */
{const F={
run:`<circle cx="38" cy="12" r="6" fill="#15212F"/><path d="M38 18 L33 40 M36 26 L50 32 M36 26 L24 36 M33 40 L46 50 L44 63 M33 40 L20 48 L10 58" stroke="#15212F" stroke-width="3.2" stroke-linecap="round" fill="none"/>`,
stairs2:`<circle cx="26" cy="14" r="6" fill="#15212F"/><path d="M26 20 L26 40 M26 26 L18 36 M26 26 L34 34 M26 40 L20 60 M26 40 L35 56" stroke="#15212F" stroke-width="3.2" stroke-linecap="round" fill="none"/><path d="M38 64 H46 V56 H54 V48 H62 V40 H70" stroke="#8793A3" stroke-width="3" fill="none"/>`,
stairs1:`<circle cx="26" cy="16" r="6" fill="#15212F"/><path d="M27 22 L30 42 M28 28 L36 36 M28 28 L22 38 M30 42 L24 60 M30 42 L38 58" stroke="#15212F" stroke-width="3.2" stroke-linecap="round" fill="none"/><path d="M42 64 H52 V54 H62 V44" stroke="#8793A3" stroke-width="3" fill="none"/><path d="M20 22 l-8 -4 M19 28 l-9 0" stroke="#B3122D" stroke-width="2.4"/>`,
rest:`<circle cx="30" cy="16" r="6" fill="#15212F"/><path d="M30 22 L30 44 L50 44 L50 62 M30 30 L40 36" stroke="#15212F" stroke-width="3.2" stroke-linecap="round" fill="none"/><path d="M12 50 H22 V62 M22 50 L18 62" stroke="#8793A3" stroke-width="3" fill="none"/><path d="M20 24 l-8 -6 M18 30 l-9 -1 M20 36 l-8 4" stroke="#B3122D" stroke-width="2.6"/>`};
const C=[[‘I’,‘Ordinary activity (walking, climbing stairs) causes no angina. It appears only with strenuous, rapid or prolonged exertion.’,‘run’],
[‘II’,‘Slight limitation. Angina when walking more than two blocks on the level or climbing more than one flight at a normal pace.’,‘stairs2’],
[‘III’,‘Marked limitation. Angina after one or two blocks on the level or one flight of stairs.’,‘stairs1’],
[‘IV’,‘Unable to do any activity without angina. Pain may be present at rest.’,‘rest’]];
$(’#ccs’).innerHTML=C.map(c=>`<div class="card"><svg viewBox="0 0 80 70" width="100%" height="76" aria-hidden="true">${F[c[2]]}</svg><h4>Class ${c[0]}</h4><p style="margin:0;font-size:.9rem">${c[1]}</p></div>`).join(’’)}

/* —– Vasospasm lab —– */
{const cvv=$(’#vsCv’),x2=cvv.getContext(‘2d’);let W=0,H=0,sp=0;const vis=watch(cvv);
function size(){const r=cvv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);cvv.width=r.width*d;cvv.height=r.height*d;W=r.width;H=r.height;x2.setTransform(d,0,0,d,0,0)}
size();addEventListener(‘resize’,size);
const P=Array.from({length:60},()=>({x:Math.random(),u:Math.random()*1.8-.9}));
function go(t,ms,msg){const f=sp;tween(0,1,RM?0:ms,k=>{sp=f+(t-f)*k});$(’#vsMsg’).textContent=msg}
$(’#vsHyp’).onclick=()=>go(1,1400,‘Hyperventilation raises pH, which promotes smooth muscle contraction in a reactive artery. The lumen closes and the ST segment lifts transiently, with no fixed stenosis.’);
$(’#vsCold’).onclick=()=>go(1,1400,‘Cold pressor testing triggers a sympathetic α-adrenergic surge. In a reactive vessel, that causes vasospasm.’);
$(’#vsErg’).onclick=()=>go(1,1400,‘Ergometrine (ergonovine) stimulates smooth muscle serotonin and α receptors. It is given during angiography to provoke and confirm spasm. Angiography is the gold standard.’);
$(’#vsGtn’).onclick=()=>go(0,1500,‘Nitrates release NO, and CCBs block calcium entry, so smooth muscle relaxes. The lumen reopens and the ST segment settles. These are first-line treatment.’);
$(’#vsBB’).onclick=()=>go(1.25,1400,‘A non-selective β-blocker such as propranolol blocks vasodilating β2 receptors, leaving α1 stimulation unopposed, so the artery constricts more. Your textbook also lists aspirin as a possible aggravator, so check local guidance.’);
ticks.push(dt=>{if(!vis.v||!W)return;const cy=H/2,R0=H*.27,s=Math.min(.97,sp*.9);const r=x=>R0*(1-s*Math.exp(-(((x-W/2)/(W*.14))**2)));
x2.clearRect(0,0,W,H);x2.fillStyle=’#C9667A’;x2.fillRect(0,cy-R0-14,W,14);x2.fillRect(0,cy+R0,W,14);
x2.fillStyle=’#8E1228’;x2.fillRect(0,cy-R0,W,R0*2);
x2.fillStyle=’#C9667A’;x2.beginPath();x2.moveTo(0,cy-R0);for(let x=0;x<=W;x+=4)x2.lineTo(x,cy-r(x));x2.lineTo(W,cy-R0);x2.closePath();x2.fill();
x2.beginPath();x2.moveTo(0,cy+R0);for(let x=0;x<=W;x+=4)x2.lineTo(x,cy+r(x));x2.lineTo(W,cy+R0);x2.closePath();x2.fill();
x2.fillStyle=’#FF8D9C’;for(const p of P){const px=p.x*W,rr=Math.max(1,r(px));p.x+=dt*.2*clamp(R0/rr,1,5)*.5*(1-Math.min(.9,s*.5));if(p.x>1){p.x=0;p.u=Math.random()*1.8-.9}x2.beginPath();x2.arc(px,cy+p.u*rr,2.6,0,6.283);x2.fill()}
x2.fillStyle=‘rgba(255,255,255,.9)’;x2.font=‘12px system-ui’;x2.fillText(sp>.5?‘spasm’:‘open artery, no plaque’,10,16)});
new Scope($(’#vsEcg’),{speed:95,hr:()=>76,val:p=>ecg(p,{st:.5*Math.min(1,sp),ta:.3+.2*Math.min(1,sp)}),
draw:s=>{const c=s.ctx;c.clearRect(0,0,s.W,s.H);gridBg(c,s.W,s.H,12,‘rgba(70,255,164,.08)’);trace(c,s.buf[0],0,s.W,s.H*.7,s.H*.5,sp>.5?’#FFE08A’:’#46FFA4’,2,6)}})}

/* —– ECG logic lab —– */
{const REG={
‘Anteroseptal (LAD)’:{fr:[60,.15],tr:[100,1],why:‘The LAD supplies the anterior wall and septum, which face V1 to V4. Those leads look straight at the injured muscle, so their ST segments rise. The inferior leads look at the opposite wall and show small reciprocal changes.’},
‘Anterolateral (LCx)’:{fr:[-15,.9],tr:[0,1],why:‘The lateral wall faces the left side of the chest and the high lateral limb leads I and aVL, so ST rises there and in V4 to V6. Lead III looks from the opposite side and shows reciprocal depression.’},
‘Inferior (RCA)’:{fr:[100,1],tr:[0,.1],why:‘The inferior wall faces the feet. Leads II, III and aVF look up from below, so ST rises. Lead aVL looks from the opposite side and shows reciprocal depression, which is an early clue. RCA supplies this wall in about 80% of people.’},
‘Posterior (LCx or RCA)’:{fr:[100,.3],tr:[270,1],why:‘The posterior wall faces the back, and V1 to V4 sit on the chest looking through the heart toward it. They see a mirror image, so ST falls. Back leads V7 to V9 face the wall and show the elevation.’}};
const FR=[[‘I’,0],[‘II’,60],[‘III’,120],[‘aVR’,-150],[‘aVL’,-30],[‘aVF’,90]];
const TR=[[‘V1’,115],[‘V2’,95],[‘V3’,72],[‘V4’,50],[‘V5’,28],[‘V6’,6],[‘V7’,-16],[‘V8’,-38],[‘V9’,-60]];
let cur=‘Inferior (RCA)’;
const col=v=>v>.35?’#E8283F’:v<-.35?’#2E7BD0’:’#8793A3’;
const vals=()=>{const R=REG[cur],o={};FR.forEach(l=>o[l[0]]=R.fr[1]*Math.cos((l[1]-R.fr[0])*Math.PI/180));TR.forEach(l=>o[l[0]]=R.tr[1]*Math.cos((l[1]-R.tr[0])*Math.PI/180));return o};
function draw(){const R=REG[cur],V=vals();
// frontal
let f=`<circle cx="150" cy="150" r="118" fill="none" stroke="var(--line)"/>`;
FR.forEach(l=>{const a=l[1]*Math.PI/180,x=150+Math.cos(a)*108,y=150+Math.sin(a)*108;f+=`<line x1="150" y1="150" x2="${x}" y2="${y}" stroke="var(--line)" stroke-width="1.5"/><circle cx="${x}" cy="${y}" r="15" fill="${col(V[l[0]])}" style="transition:fill .4s"/><text x="${x}" y="${y+4}" text-anchor="middle" font-size="11" font-weight="700" fill="#fff">${l[0]}</text>`});
f+=`<circle cx="150" cy="150" r="34" fill="#E58AA0" stroke="#85213B" stroke-width="2"/>`;
const ia=R.fr[0]*Math.PI/180,m=R.fr[1];
f+=`<path d="M${150+Math.cos(ia-.5)*34} ${150+Math.sin(ia-.5)*34} A34 34 0 0 1 ${150+Math.cos(ia+.5)*34} ${150+Math.sin(ia+.5)*34}" stroke="#3A0A18" stroke-width="9" fill="none" opacity="${Math.min(1,m*1.5)}"/>`;
f+=`<path d="M150 150 L${150+Math.cos(ia)*(34+60*m)} ${150+Math.sin(ia)*(34+60*m)}" stroke="#15212F" stroke-width="3.4" marker-end="url(#ea)" opacity="${m>.2?1:.25}"/>`;
f=`<defs><marker id="ea" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L10 5 L0 10z" fill="#15212F"/></marker></defs>`+f;
$(’#frontSvg’).innerHTML=f;
// transverse (anterior up, patient’s left to the right of the picture)
let t=`<ellipse cx="150" cy="150" rx="128" ry="98" fill="var(--soft)" stroke="var(--line)" stroke-width="2"/>`;
t+=`<ellipse cx="150" cy="150" rx="22" ry="62" fill="none" transform="rotate(0 150 150)"/>`;
t+=`<circle cx="165" cy="146" r="36" fill="#E58AA0" stroke="#85213B" stroke-width="2"/><circle cx="165" cy="146" r="14" fill="#F7E8E8"/>`;
const ta=R.tr[0]*Math.PI/180,mm=R.tr[1];
t+=`<path d="M${165+Math.cos(ta-.55)*36} ${146-Math.sin(ta-.55)*36} A36 36 0 0 0 ${165+Math.cos(ta+.55)*36} ${146-Math.sin(ta+.55)*36}" stroke="#3A0A18" stroke-width="9" fill="none" opacity="${Math.min(1,mm*1.5)}"/>`;
t+=`<path d="M165 146 L${165+Math.cos(ta)*(36+50*mm)} ${146-Math.sin(ta)*(36+50*mm)}" stroke="#15212F" stroke-width="3.4" marker-end="url(#ea)" opacity="${mm>.2?1:.25}"/>`;
TR.forEach(l=>{const a=l[1]*Math.PI/180,x=150+Math.cos(a)*128,y=150-Math.sin(a)*98;t+=`<circle cx="${x}" cy="${y}" r="14" fill="${col(V[l[0]])}" style="transition:fill .4s"/><text x="${x}" y="${y+4}" text-anchor="middle" font-size="10.5" font-weight="700" fill="#fff">${l[0]}</text>`});
t+=`<text x="150" y="20" text-anchor="middle" font-size="10" fill="var(--muted)">front</text><text x="150" y="292" text-anchor="middle" font-size="10" fill="var(--muted)">back</text><text x="10" y="154" font-size="10" fill="var(--muted)">right</text><text x="262" y="154" font-size="10" fill="var(--muted)">left</text>`;
$(’#transSvg’).innerHTML=t;
// bars
const names=[‘I’,‘II’,‘III’,‘aVR’,‘aVL’,‘aVF’,‘V1’,‘V2’,‘V3’,‘V4’,‘V5’,‘V6’,‘V7’,‘V8’,‘V9’];
$(’#stBars’).innerHTML=names.map(n=>{const v=V[n],w=Math.min(1,Math.abs(v))*50;return `<div class="stb"><b>${n}</b><div class="tr"><div class="fl" style="left:${v>0?50:50-w}%;width:${w}%;background:${col(v)}"></div></div><span>${v>.35?'↑':v<-.35?'↓':''}</span></div>`}).join(’’)+`<p class="muted" style="font-size:.8rem;margin:6px 0 0">Red = ST elevation, blue = reciprocal ST depression.</p>`;
$(’#ecgWhy’).textContent=R.why;
$$(’#regBtns button’).forEach(b=>b.classList.toggle(‘on’,b.textContent===cur))}
Object.keys(REG).forEach(k=>{const b=document.createElement(‘button’);b.textContent=k;b.onclick=()=>{cur=k;draw()};$(’#regBtns’).appendChild(b)});
draw()}

/* —– STEMI evolution, convex vs concave —– */
{const ST=[
{t:‘At the onset of pain’,p:{st:0,ta:.3},x:‘The tracing is a normal sinus complex. Flow has just stopped and the injury currents have not yet developed.’},
{t:‘Within the first hour: ST elevation’,p:{st:.6,ta:.55},x:‘The transmural ischemic wall leaks injury current, so the ST segment lifts and the T wave becomes tall and broad (hyperacute). This is the window for reperfusion.’},
{t:‘After treatment: T-wave inversion and deep Q waves’,p:{st:.15,ta:-.3,q:.3,r:.75},x:‘As the ST segment settles, T waves invert because repolarization of the damaged muscle is reversed. Dead myocardium is electrically silent, so a deep Q wave appears and the R wave shrinks.’},
{t:‘24 hours later: ST normalized, T inversion persists’,p:{st:0,ta:-.35,q:.35,r:.6},x:‘The ST segment returns to baseline, but the inverted T wave and Q wave remain. This is the pattern seen on a ward round the next day.’},
{t:‘Days to months: deep Q wave’,p:{st:0,ta:.1,q:.42,r:.5},x:‘Scar leaves a permanent pathological Q wave, the electrical footprint of tissue death. T waves may eventually normalize.’}];
const cv=$(’#evoCv’),cx=cv.getContext(‘2d’);let W=0,H=0,idx=0;const vis=watch(cv);
function size(){const r=cv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);cv.width=r.width*d;cv.height=r.height*d;W=r.width;H=r.height;cx.setTransform(d,0,0,d,0,0)}
size();addEventListener(‘resize’,size);
let T=0;
function drawEvo(){cx.clearRect(0,0,W,H);gridBg(cx,W,H,15,‘rgba(70,255,164,.08)’);
const b=[];for(let x=0;x<W;x++)b.push(ecg(((x/W)*3)%1,ST[idx].p));
cx.strokeStyle=‘rgba(255,255,255,.25)’;cx.setLineDash([4,5]);cx.beginPath();cx.moveTo(0,H*.68);cx.lineTo(W,H*.68);cx.stroke();cx.setLineDash([]);
trace(cx,b,0,W,H*.68,H*.5,’#46FFA4’,2.4,8);
cx.fillStyle=‘rgba(255,255,255,.7)’;cx.font=‘11px system-ui’;cx.fillText(‘baseline’,6,H*.68-4)}
function set(i){idx=i;$(’#evoT’).textContent=ST[i].t;$(’#evoX’).textContent=ST[i].x;drawEvo()}
$(’#evoRange’).oninput=e=>set(+e.target.value);set(0);addEventListener(‘resize’,()=>drawEvo());
function shape(id,p){const c=$(id),x=c.getContext(‘2d’);const r=c.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);c.width=r.width*d;c.height=r.height*d;x.setTransform(d,0,0,d,0,0);const w=r.width,h=r.height;
gridBg(x,w,h,12,‘rgba(70,255,164,.08)’);const b=[];for(let i=0;i<w;i++)b.push(ecg(((i/w)*2.3+.05)%1,p));
x.strokeStyle=‘rgba(255,255,255,.25)’;x.setLineDash([4,5]);x.beginPath();x.moveTo(0,h*.7);x.lineTo(w,h*.7);x.stroke();x.setLineDash([]);
trace(x,b,0,w,h*.7,h*.5,’#46FFA4’,2.2,6)}
const sh=()=>{shape(’#cvx’,{st:.55,ta:.4,cv:1});shape(’#ccv’,{st:.45,ta:.3,cv:-1,pr:.12})};sh();addEventListener(‘resize’,sh)}

/* —– Troponin triage —– */
{const S={onset:‘lt3’,ecg:‘norm’,trop:‘norm’};
function res(){const{onset,ecg:e,trop}=S;
if(e===‘ste’)return[‘red’,‘STEMI’,‘ST elevation with upward convexity in contiguous leads means complete occlusion.’,‘Do not wait for the troponin. Start MONA, then reperfuse: primary PCI if available in time, otherwise thrombolysis.’];
if(e===‘isch’&&trop===‘norm’)return[‘amb’,‘Unstable angina (or early NSTEMI)’,‘ST depression or T inversion without a troponin rise fits a partial, transient occlusion with no necrosis.’,‘Repeat the troponin. Treat as NSTE-ACS while pending, and risk-stratify with GRACE.’];
if(e===‘isch’)return[‘red’,‘NSTEMI’,‘ST depression or T inversion with raised troponin means partial occlusion with subendocardial necrosis.’,‘Antiplatelets, anticoagulation, nitrate, GRACE score, then angiography by risk.’];
if(trop===‘vhigh’)return[‘red’,‘Likely ACS: begin treatment’,‘A normal ECG does not exclude NSTEMI when troponin is above 30 ng/L, even early after onset.’,‘Treat as NSTEMI and repeat the troponin. Consider the impostors (renal failure, PE, myocarditis, sepsis) if the story does not fit.’];
if(trop===‘raised’)return[‘red’,‘Raised troponin: NSTEMI until proven otherwise’,‘Myocyte injury is present even though the ECG is normal.’,‘Treat as ACS, repeat the troponin and look for mimics such as renal failure, myocarditis, PE or sepsis.’];
if(onset===‘gt3’)return[‘grn’,‘ACS unlikely’,‘Troponin rises 3 to 6 hours after onset. A normal ECG and a normal troponin more than 3 hours after symptoms makes ACS unlikely.’,‘Look for another cause using the chest pain tree.’];
return[‘amb’,‘Repeat the troponin’,‘Troponin is not detectable in the first hours, so a single early normal value does not rule out ACS.’,‘Repeat 3 hours after symptom onset and 1 hour after the last sample.’]}
function upd(){const r=res();$(’#trChip’).className=‘chip ‘+r[0];$(’#trChip’).textContent=r[0]===‘red’?‘Treat now’:r[0]===‘amb’?‘Not yet decided’:‘Reassuring’;$(’#trT’).textContent=r[1];$(’#trX’).textContent=r[2];$(’#trP’).textContent=r[3]}
$$(’.tgrp’).forEach(g=>g.querySelectorAll(‘button’).forEach(b=>b.onclick=()=>{S[g.dataset.g]=b.dataset.v;g.querySelectorAll(‘button’).forEach(x=>x.classList.toggle(‘on’,x===b));upd()}));upd();
const IM={‘Myocarditis or pericarditis’:‘Inflamed myocytes leak troponin without a coronary thrombus.’,‘Post-PCI’:‘Balloon and stent injure small side branches and microvasculature.’,‘Ventricular strain or heart failure’:‘Wall stress and subendocardial ischemia damage myocytes.’,‘Burns or sepsis’:‘Cytokines and hypotension injure the myocardium (demand ischemia).’,‘Pulmonary embolus’:‘Acute RV strain from a raised pulmonary pressure.’,‘Renal failure’:‘Reduced clearance and chronic myocardial injury keep levels persistently high.’};
Object.keys(IM).forEach(k=>{const b=document.createElement(‘button’);b.textContent=k;b.onclick=()=>{$(’#impMsg’).textContent=k+’: ‘+IM[k]+’ Levels are often persistently high rather than rising and falling.’};$(’#impost’).appendChild(b)});
const C={acs:‘no’,pre:‘low’,ex:‘yes’};
function tc(){let t,x,hl;
if(C.acs===‘yes’){t=‘Not a stress-test situation’;x=‘In ACS, do an ECG within 10 minutes, serial troponin and an echo. The textbook says CT coronary angiography is not for ACS. Go on to invasive angiography by risk.’;hl=3}
else if(C.pre===‘low’){t=‘CT coronary angiography first’;x=‘With a low pretest probability, CTCA is the first-line anatomical test to rule out angina. It shows plaque and obstruction. The textbook also lists an exercise ECG as the first-line functional test.’;hl=1}
else if(C.ex===‘yes’){t=‘Exercise ECG (treadmill)’;x=‘The first-line functional test reproduces symptoms and shows ST depression and T inversion during exertion. The patient must be asymptomatic before starting. Positive or high-risk results lead to invasive angiography.’;hl=0}
else{t=‘Stress imaging (echo or perfusion scan)’;x=‘When exercise or the baseline ECG will not work, add imaging: stress echocardiography or myocardial perfusion scanning, with pharmacologic stress if needed. Other options are intravascular ultrasound, MR or PET.’;hl=2}
$(’#tcT’).textContent=t;$(’#tcX’).textContent=x;
const L=[‘Exercise ECG’,‘CTCA’,‘Stress imaging’,‘Invasive angiography’];
$(’#tcSvg’).innerHTML=L.map((l,i)=>`<rect x="${6+i*104}" y="10" width="98" height="46" rx="9" fill="${i===hl?'var(--artery)':'var(--soft)'}" stroke="${i===hl?'var(--artery)':'var(--line)'}"/><text x="${55+i*104}" y="38" text-anchor="middle" font-size="11.5" font-weight="700" fill="${i===hl?'#fff':'var(--ink)'}">${l}</text>`).join(’’)}
$$(’.tcg’).forEach(g=>g.querySelectorAll(‘button’).forEach(b=>b.onclick=()=>{C[g.dataset.g]=b.dataset.v;g.querySelectorAll(‘button’).forEach(x=>x.classList.toggle(‘on’,x===b));tc()}));tc()}

/* —– Chronic angina: lifestyle, GTN, ladder, matrix —– */
{const I={
w:`<path d="M10 56 H62 L56 30 H16Z" fill="#E7B83C" stroke="#8A6508" stroke-width="2"/><circle cx="36" cy="40" r="6" fill="#fff" stroke="#8A6508"/><path d="M36 40 L40 36" stroke="#B3122D" stroke-width="2"/>`,
s:`<rect x="10" y="38" width="44" height="9" rx="3" fill="#E9D6B7" stroke="#8A6508"/><rect x="54" y="38" width="10" height="9" fill="#F07A3A"/><path d="M8 20 L66 66" stroke="#B3122D" stroke-width="5"/><path d="M52 34 q4 -8 -2 -14" stroke="#8793A3" stroke-width="2" fill="none"/>`,
e:`<circle cx="42" cy="14" r="6" fill="#15212F"/><path d="M42 20 L36 40 M40 28 L54 34 M40 28 L28 38 M36 40 L48 50 L46 64 M36 40 L24 48 L14 58" stroke="#15212F" stroke-width="3.2" stroke-linecap="round" fill="none"/>`,
g:`<rect x="26" y="26" width="22" height="38" rx="5" fill="#2E5C8A"/><rect x="31" y="14" width="12" height="14" rx="3" fill="#8793A3"/><path d="M48 18 L64 14 M50 22 L66 22 M48 26 L62 32" stroke="#7BB6E8" stroke-width="2.4" stroke-linecap="round"/>`,
f:`<path d="M36 22 C20 22 14 36 18 50 C22 62 34 66 36 62 C38 66 50 62 54 50 C58 36 52 22 36 22Z" fill="#7BC47F" stroke="#2F7A36" stroke-width="2"/><path d="M36 22 C36 14 42 10 48 10" stroke="#5A3A1A" stroke-width="3" fill="none"/>`};
const L=[[‘Ideal weight, BMI under 25’,‘w’],[‘Stop smoking and alcohol’,‘s’],[‘Exercise 30 to 60 min a day. Avoid severe exertion’,‘e’],[‘Sublingual nitrate before effort that may bring on angina’,‘g’],[‘Low-fat diet’,‘f’]];
$(’#life’).innerHTML=L.map(l=>`<div class="card"><svg viewBox="0 0 72 72" width="64" height="64" aria-hidden="true">${I[l[1]]}</svg><div>${l[0]}</div></div>`).join(’’);
const G=[[‘Sit down, take 1 to 2 puffs’,‘Sitting avoids a fall if the pressure drops, as nitrates dilate veins.’],[‘Wait 5 minutes. If symptoms persist, repeat 1 to 2 puffs’,‘Allow time for the first dose to act.’],[‘Wait 5 more minutes. If still symptomatic, call emergency services (1122 in your textbook)’,‘Persistent pain after two doses may be unstable angina or MI.’]];
$(’#gtn’).innerHTML=G.map((g,i)=>`<div class="s" id="g${i}"><b>Step ${i+1}.</b> ${g[0]}<br><span class="muted">${g[1]}</span></div>`).join(’’);
let gi=null;
$(’#gtnGo’).onclick=()=>{if(gi)return;let k=0;const bar=$(’#gtnBar’);bar.style.transition=‘none’;bar.style.width=‘0’;$$(’#gtn .s’).forEach(s=>s.classList.remove(‘on’));
const msgs=[‘Doing step 1 now.’,‘Five minutes pass. Repeating.’,‘Another five minutes. Time to call.’];
const run=()=>{$$(’#gtn .s’).forEach((s,i)=>s.classList.toggle(‘on’,i===k));$(’#gtnMsg’).textContent=msgs[k];bar.style.transition=‘width 2.2s linear’;bar.style.width=((k+1)/3*100)+’%’;k++;
if(k>=3){gi=setTimeout(()=>{gi=null;$(’#gtnMsg’).textContent=‘Protocol complete.’},2300);return}gi=setTimeout(run,2300)};run()};

const ST=[
[‘I’,‘β-blocker’,‘Metoprolol, bisoprolol, atenolol’,‘First line. Lowers heart rate (more diastolic filling time, so more coronary flow) and contractility, so demand falls. Avoid in asthma, severe bradycardia and heart block, and non-selective agents in vasospasm.’],
[‘II’,‘Calcium channel blocker’,‘Dihydropyridine (nifedipine, amlodipine) or diltiazem’,‘Used if a β-blocker is contraindicated. Dihydropyridines dilate arterioles (less afterload) and coronaries. Diltiazem also slows the heart rate.’],
[‘III’,‘Combination’,‘β-blocker plus a non-rate-limiting (dihydropyridine) CCB, or nitrates’,‘If angina persists. Never combine a β-blocker with diltiazem or verapamil, because the two together can cause severe bradycardia and heart block. Nitrates need a nitrate-free interval to avoid tolerance.’],
[‘IV’,‘Add new drugs’,‘Nicorandil, ranolazine or trimetazidine, ivabradine’,‘Nicorandil opens K-ATP channels and acts like a nitrate. Ranolazine blocks the late sodium current, easing calcium overload. Trimetazidine inhibits pFOX, so the heart burns glucose, which costs less O₂. Ivabradine blocks the If current to slow a sinus rhythm.’]];
let h=’’;const cols=[’#2E5C8A’,’#3E8EA0’,’#7C5CE0’,’#B3122D’];
ST.forEach((s,i)=>{const x=10+i*215,y=190-i*52;h+=`<g class="ladbox" data-i="${i}" tabindex="0" role="button"><rect x="${x}" y="${y}" width="205" height="${300-y-8}" rx="10" fill="${cols[i]}" opacity=".16" stroke="${cols[i]}" stroke-width="2"/><text x="${x+12}" y="${y+26}" font-size="15" font-weight="700" fill="${cols[i]}">Step ${s[0]}</text><text x="${x+12}" y="${y+46}" font-size="12.5" font-weight="700" fill="var(--ink)">${s[1]}</text>${wrapT(s[2],30).map((l,j)=>`<text x="${x+12}" y="${y+64+j*15}" font-size="11.5" fill="var(--muted)">${l}</text>`).join('')}</g>`});
h+=`<path d="M20 40 H860" stroke="var(--artery)" stroke-width="3" stroke-dasharray="7 5" class="cor-flow" fill="none"/>`;
h+=`<text x="440" y="30" text-anchor="middle" font-size="12" fill="var(--muted)">Add the next step only if angina persists. If still symptomatic: consider revascularization.</text>`;
$(’#ladSvg’).innerHTML=h;
function pk(i){$$(’#ladSvg .ladbox’).forEach((g,j)=>g.classList.toggle(‘on’,j===i));$(’#ladInfo’).innerHTML=`<b>Step ${ST[i][0]}: ${ST[i][1]}.</b> ${ST[i][3]}`}
$$(’#ladSvg .ladbox’).forEach(g=>{g.onclick=()=>pk(+g.dataset.i);g.onkeydown=e=>{if(e.key===‘Enter’||e.key===’ ‘){e.preventDefault();pk(+g.dataset.i)}}});pk(0);
const MX=[[‘β-blocker’,[‘dn’,‘dn’,‘eq’,‘dn’,‘up’],‘Slower rate lengthens diastole’],[‘Dihydropyridine CCB’,[‘eq’,‘eq’,‘eq’,‘dn’,‘up’],‘Arteriolar dilation’],[‘Diltiazem’,[‘dn’,‘dn’,‘eq’,‘dn’,‘up’],‘Rate-limiting CCB’],[‘Nitrates’,[‘eq’,‘eq’,‘dn’,‘eq’,‘up’],‘Venodilation lowers preload’],[‘Nicorandil’,[‘eq’,‘eq’,‘dn’,‘dn’,‘up’],‘K-ATP opener plus nitrate’],[‘Ranolazine’,[‘eq’,‘eq’,‘eq’,‘eq’,‘eq’],‘Blocks late Na⁺ current’],[‘Trimetazidine’,[‘eq’,‘eq’,‘eq’,‘eq’,‘eq’],‘Shifts metabolism toward glucose’],[‘Ivabradine’,[‘dn’,‘eq’,‘eq’,‘eq’,‘up’],‘Blocks If in the SA node’]];
const sym={up:‘↑’,dn:‘↓’,eq:’–’};
$(’#mxTbl’).innerHTML=`<thead><tr><th>Drug</th><th>Heart rate</th><th>Contractility</th><th>Preload</th><th>Afterload</th><th>Coronary flow</th><th>How</th></tr></thead><tbody>`+MX.map(r=>`<tr><td>${r[0]}</td>${r[1].map(c=>`<td class="${c}">${sym[c]}</td>`).join('')}<td style="font-weight:400;text-align:left">${r[2]}</td></tr>`).join(’’)+’</tbody>’}

/* —– Seesaw —– */
{const sv=$(’#seeSvg’);
sv.innerHTML=`<path d="M200 106 L172 176 H228Z" fill="var(--ink)" opacity=".85"/><rect x="140" y="176" width="120" height="10" rx="4" fill="var(--muted)"/> <g id="beam"><rect x="60" y="100" width="280" height="12" rx="6" fill="var(--ink)"/><circle cx="200" cy="106" r="9" fill="var(--artery)"/></g> <g id="panL"><path d="M-62 0 L-80 52 H80 L62 0Z" fill="#E58AA0" stroke="#85213B" stroke-width="2" transform="translate(0 0)"/><text y="22" text-anchor="middle" font-size="12" font-weight="700" fill="#3A0A18">Demand</text><text id="tD" y="40" text-anchor="middle" font-size="13" fill="#3A0A18"></text></g> <g id="panR"><path d="M-62 0 L-80 52 H80 L62 0Z" fill="#7BB6E8" stroke="#1E5E9A" stroke-width="2"/><text y="22" text-anchor="middle" font-size="12" font-weight="700" fill="#0B2E50">Supply</text><text id="tS" y="40" text-anchor="middle" font-size="13" fill="#0B2E50"></text></g>`;
const S={hr:70,c:100,t:100,s:70,h:14};const D={bb:0,nit:0,dhp:0,iva:0};
const mf=s=>s<=40?4:s<=90?4-3*(s-40)/50:Math.max(0,1-(s-90)/10);
function calc(){let hr=S.hr,c=S.c/100,t=S.t/100,sup=1;
if(D.bb){hr*=.75;c*=.8}if(D.nit){t*=.8;sup*=1.1}if(D.dhp){t*=.85;sup*=1.1}if(D.iva)hr*=.8;
const dem=Math.pow(hr/70,.7)*c*t,sp=mf(S.s)*(S.h/14)*Math.pow(70/hr,.25)*sup;return{dem,sp,hr}}
let ang=0,tgt=0;
function upd(){const r=calc();tgt=clamp((r.sp-r.dem)*14,-24,24);
$(’#tD’).textContent=r.dem.toFixed(1);$(’#tS’).textContent=r.sp.toFixed(1);
const ch=$(’#seeChip’);if(r.sp<r.dem-.02){ch.className=‘chip red pulse’;ch.textContent=‘Demand exceeds supply: angina’}else{ch.className=‘chip grn’;ch.textContent=‘Balanced: reserve ‘+(r.sp-r.dem).toFixed(1)}
$(’#oHR’).textContent=Math.round(r.hr)+’ bpm’;$(’#oC’).textContent=S.c+’%’;$(’#oT’).textContent=S.t+’%’;$(’#oS’).textContent=S.s+’%’;$(’#oH’).textContent=S.h+’ g/dL’;
const msgs=[];if(S.h<10)msgs.push(‘Anemia lowers O₂ per mL of blood, so supply falls.’);if(r.hr>110)msgs.push(‘A fast rate raises demand and shortens diastole, when the coronaries fill.’);if(S.s>=70)msgs.push(‘At 70% stenosis the vessel cannot raise flow with demand.’);if(S.t>140||S.c>140)msgs.push(‘Higher wall tension or contractility raises O₂ use, as in aortic stenosis or hypertrophy.’);
$(’#seeMsg’).textContent=msgs.length?msgs.join(’ ‘):‘Everything is within reserve. Add effort, anemia or drugs to see the beam move.’}
[[‘hr’,‘sHR’],[‘c’,‘sC’],[‘t’,‘sT’],[‘s’,‘sS’],[‘h’,‘sH’]].forEach(p=>{$(’#’+p[1]).oninput=e=>{S[p[0]]=+e.target.value;upd()}});
const PRE=[[‘Rest’,{hr:70,c:100,t:100,s:70,h:14}],[‘Exertion’,{hr:130,c:150,t:120,s:70,h:14}],[‘Aortic stenosis’,{hr:80,c:130,t:170,s:30,h:14}],[‘Anemia’,{hr:95,c:110,t:100,s:30,h:6}],[‘Normal artery, exertion’,{hr:130,c:150,t:120,s:0,h:14}]];
PRE.forEach(p=>{const b=document.createElement(‘button’);b.textContent=p[0];b.onclick=()=>{Object.assign(S,p[1]);$(’#sHR’).value=S.hr;$(’#sC’).value=S.c;$(’#sT’).value=S.t;$(’#sS’).value=S.s;$(’#sH’).value=S.h;upd()};$(’#seePre’).appendChild(b)});
[[‘bb’,‘β-blocker’],[‘nit’,‘Nitrate’],[‘dhp’,‘Dihydropyridine CCB’],[‘iva’,‘Ivabradine’]].forEach(d=>{const b=document.createElement(‘button’);b.textContent=d[1];b.onclick=()=>{D[d[0]]=D[d[0]]?0:1;b.classList.toggle(‘on’);upd()};$(’#seeDr’).appendChild(b)});
ticks.push(dt=>{ang+=(tgt-ang)*Math.min(1,dt*4);const a=-ang;
$(’#beam’).setAttribute(‘transform’,`rotate(${a} 200 106)`);const rad=a*Math.PI/180,L=140;
const lx=200-L*Math.cos(rad),ly=106-L*Math.sin(rad),rx=200+L*Math.cos(rad),ry=106+L*Math.sin(rad);
$(’#panL’).setAttribute(‘transform’,`translate(${lx} ${ly+6})`);$(’#panR’).setAttribute(‘transform’,`translate(${rx} ${ry+6})`)});
upd()}

/* —– PCI animation and CABG —– */
{const cv=$(’#pciCv’),x=cv.getContext(‘2d’);let W=0,H=0,k=0,step=0;const vis=watch(cv);
function size(){const r=cv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);cv.width=r.width*d;cv.height=r.height*d;W=r.width;H=r.height;x.setTransform(d,0,0,d,0,0)}
size();addEventListener(‘resize’,size);
const SP=[[‘Wire’,‘A guidewire crosses the narrowed segment.’],[‘Position’,‘A balloon carrying a collapsed stent is slid over the wire to the lesion.’],[‘Inflate’,‘The balloon inflates, compressing the plaque and expanding the stent against the wall.’],[‘Deflate’,‘The balloon is removed. The stent stays, holding the lumen open. A drug-eluting stent releases sirolimus or paclitaxel to stop neointimal hyperplasia.’]];
const tgtK=[0,0,1,.5],bal=[0,1,1,0],stent=[0,1,1,1];let state={b:0,s:0,w:0,infl:0};
SP.forEach((s,i)=>{const b=document.createElement(‘button’);b.textContent=(i+1)+’. ‘+s[0];b.onclick=()=>go(i);$(’#pciBtns’).appendChild(b)});
function go(i){step=i;$$(’#pciBtns button’).forEach((b,j)=>b.classList.toggle(‘on’,j===i));$(’#pciTxt’).textContent=SP[i][1];
const f={…state},t={w:1,b:bal[i],s:stent[i],infl:i===2?1:i===3?.45:0};tween(0,1,RM?0:900,q=>{for(const key in t)state[key]=f[key]+(t[key]-f[key])*q})}
go(0);
ticks.push(dt=>{if(!vis.v||!W)return;const cy=H/2,R0=H*.3;x.clearRect(0,0,W,H);
// plaque narrowing reduced when stent expanded
const comp=state.s*state.infl;const pn=.68*(1-comp*.85)+(step===3?-.0:0);
const wall=X=>R0*(1-pn*Math.exp(-(((X-W/2)/(W*.12))**2)));
x.fillStyle=’#C9667A’;x.fillRect(0,cy-R0-14,W,14);x.fillRect(0,cy+R0,W,14);x.fillStyle=’#8E1228’;x.fillRect(0,cy-R0,W,R0*2);
x.fillStyle=’#E3B53A’;x.strokeStyle=’#A67B0F’;[-1,1].forEach(d=>{x.beginPath();x.moveTo(0,cy+d*R0);for(let X=0;X<=W;X+=4)x.lineTo(X,cy+d*wall(X));x.lineTo(W,cy+d*R0);x.closePath();x.fill()});
const sx0=W/2-W*.2,sx1=W/2+W*.2;
if(state.b>.01){const rb=(3+ (R0*.85-3)*state.infl)*state.b;x.fillStyle=‘rgba(120,180,240,.85)’;x.beginPath();x.moveTo(sx0,cy);x.ellipse((sx0+sx1)/2,cy,(sx1-sx0)/2,Math.max(2,rb),0,0,6.283);x.fill()}
if(state.s>.01){const rs=(3+(R0*.88-3)*(step===3?.8:state.infl))*state.s;x.strokeStyle=’#E8EEF3’;x.lineWidth=1.6;for(let X=sx0;X<=sx1;X+=11){x.beginPath();x.moveTo(X,cy-rs);x.lineTo(X+5.5,cy+rs);x.moveTo(X+5.5,cy-rs);x.lineTo(X+11,cy+rs);x.stroke()}x.beginPath();x.moveTo(sx0,cy-rs);x.lineTo(sx1,cy-rs);x.moveTo(sx0,cy+rs);x.lineTo(sx1,cy+rs);x.stroke()}
if(state.w>.01){x.strokeStyle=’#15212F’;x.lineWidth=2;x.beginPath();x.moveTo(0,cy);x.lineTo(W*state.w,cy);x.stroke()}
x.lineWidth=1;x.fillStyle=‘rgba(255,255,255,.9)’;x.font=‘12px system-ui’;x.fillText(‘plaque’,W/2-18,cy-R0-18<10?12:cy-R0-18)});
// CABG
$(’#cabgHeart’).innerHTML=heartMarkup(‘g_’);
const sv=$(’#cabgHeart svg’);sv.insertAdjacentHTML(‘beforeend’,`<g><path d="M360 6 C382 90 340 190 247 252" fill="none" stroke="#17A397" stroke-width="7" stroke-linecap="round"/><path d="M360 6 C382 90 340 190 247 252" fill="none" stroke="#fff" stroke-width="2" stroke-dasharray="3 12" class="cor-flow"/> <path d="M226 38 C150 2 30 40 38 160 C44 240 100 290 150 314" fill="none" stroke="#8A5CC8" stroke-width="7" stroke-linecap="round"/><path d="M226 38 C150 2 30 40 38 160 C44 240 100 290 150 314" fill="none" stroke="#fff" stroke-width="2" stroke-dasharray="3 12" class="cor-flow"/> <path d="M226 205 l16 16 M242 205 l-16 16" stroke="#fff" stroke-width="4"/><path d="M92 215 l14 14 M106 215 l-14 14" stroke="#fff" stroke-width="4"/> <g font-size="13" font-weight="700" stroke="#fff" stroke-width="3.5" paint-order="stroke"><text x="262" y="30" fill="#0B6B63">LIMA to LAD</text><text x="40" y="360" fill="#5A3A94">Saphenous vein to RCA</text></g></g>`);
// PCI vs CABG chooser
const PC=[[‘Discrete narrowing’,‘p’],[‘Fewer than 3 vessels’,‘p’],[‘Frail patient’,‘p’],[‘Comorbidities that complicate recovery’,‘p’],[‘Patient prefers it after counselling’,‘p’],[‘3 or more vessels’,‘c’],[‘Diabetes’,‘c’],[‘Previous stents or narrowing’,‘c’],[‘Valve disease needing surgery’,‘c’]];
const on=new Set();
PC.forEach((c,i)=>{const b=document.createElement(‘button’);b.textContent=c[0];b.onclick=()=>{on.has(i)?on.delete(i):on.add(i);b.classList.toggle(‘on’);upd()};$(’#pcSel’).appendChild(b)});
function upd(){let p=0,c=0;on.forEach(i=>PC[i][1]===‘p’?p++:c++);
$(’#pcBar’).innerHTML=`<rect x="10" y="12" width="280" height="18" rx="9" fill="var(--soft)" stroke="var(--line)"/><rect x="10" y="12" width="${p?280*p/(p+c||1):0}" height="18" rx="9" fill="#2E5C8A"/><text x="10" y="52" font-size="12" fill="var(--ink)">PCI: ${p}</text><text x="290" y="52" text-anchor="end" font-size="12" fill="var(--ink)">CABG: ${c}</text>`;
$(’#pcOut’).textContent=!p&&!c?‘Tick the features that apply to the patient.’:p>c?‘Leans toward PCI: simpler, quicker recovery, and suited to focal disease or to patients for whom surgery is risky.’:c>p?‘Leans toward CABG: better long-term outcomes with multivessel disease, diabetes or when other cardiac surgery is needed. The LIMA graft to the LAD lasts the longest.’:‘Even. This is a heart-team decision, and patient choice is part of it.’}
upd()}

/* —– Reperfusion chooser —– */
{const D=$(’#rpD’),O=$(’#rpO’),C=$(’#rpC’);
function upd(){const d=+D.value,o=+O.value,ci=C.checked;$(’#rpDo’).textContent=d+’ min’;$(’#rpOo’).textContent=o+’ h’;
let chip,cls,t,x,tt;
if(o>12){cls=‘amb’;chip=‘Beyond 12 hours’;t=‘Late presentation’;x=‘Lytic benefit fades after 12 hours. If there is ongoing pain, heart failure, shock or arrhythmia, primary PCI is still appropriate. Otherwise treat as ACS and plan angiography (beyond the page-66 algorithm).’;tt=o+d/60}
else if(d<=120){cls=‘red’;chip=‘Primary PCI’;t=‘Take him straight to the cath lab’;x=‘PCI is available within about 120 minutes of first medical contact. Percutaneous angioplasty with stenting opens the artery mechanically and is preferred, with a target door-to-balloon time of about 90 minutes or less.’;tt=o+d/60}
else if(ci){cls=‘amb’;chip=‘Lysis contraindicated’;t=‘Transfer for PCI even though it is late’;x=‘Thrombolysis is unsafe (for example recent hemorrhage or stroke), so the delay to PCI is accepted. Give aspirin, a P2Y12 inhibitor and an anticoagulant while transferring.’;tt=o+d/60}
else{cls=‘grn’;chip=‘Thrombolysis’;t=‘IV thrombolytic (alteplase) now’;x=‘PCI is more than 120 minutes away, or not available, so give alteplase with fondaparinux or LMWH within about 30 minutes of arrival. Then transfer for angiography, with rescue PCI if reperfusion fails.’;tt=o+.5}
$(’#rpChip’).className=‘chip ‘+cls;$(’#rpChip’).textContent=chip;$(’#rpT’).textContent=t;$(’#rpX’).textContent=x;
const X=h=>40+h/24*640,Y=s=>100-s*80,f=h=>Math.exp(-h/4);
let p=’’;for(let h=0;h<=24;h+=.5)p+=(h?‘L’:‘M’)+X(h).toFixed(1)+’ ‘+Y(f(h)).toFixed(1);
const m=Math.min(24,tt),sv=Math.round(f(m)*100);
$(’#rpSvg’).innerHTML=`<line x1="40" x2="680" y1="100" y2="100" stroke="var(--muted)"/>${[0,6,12,18,24].map(h=>`<text x="${X(h)}" y="116" text-anchor="middle" font-size="11" fill="var(--muted)">${h} h</text>`).join('')}<path d="${p} L${X(24)} 100 L40 100Z" fill="var(--artery)" opacity=".18"/><path d="${p}" fill="none" stroke="var(--artery)" stroke-width="3"/><line x1="${X(12)}" x2="${X(12)}" y1="10" y2="100" stroke="var(--muted)" stroke-dasharray="4 4"/><text x="${X(12)+4}" y="20" font-size="11" fill="var(--muted)">12 h</text><circle cx="${X(m)}" cy="${Y(f(m))}" r="7" fill="var(--ink)" stroke="var(--card)" stroke-width="2"/><text x="${Math.min(600,X(m)+12)}" y="${Math.max(24,Y(f(m))-8)}" font-size="12.5" font-weight="700" fill="var(--ink)">reperfusion here: about ${sv}% of salvageable muscle (illustrative)</text>`}
[D,O,C].forEach(e=>e.oninput=upd);upd()}

/* —– SCAAB bars —– */
{const g=$(’#scaab’);const COLS=[‘0–1 month’,‘1–6 months’,‘6–12 months’,‘Beyond 12 months’];
const R=[[‘S  Statin’,1,5,‘Lifelong’,’#2E5C8A’,‘Lowers LDL and stabilizes plaque (a smaller core and a thicker cap), so the next rupture is less likely. It is lifelong and works even when cholesterol is normal.’],
[‘C  Clopidogrel, ticagrelor or prasugrel’,1,4,‘12 months’,’#B3122D’,‘A P2Y12 inhibitor with aspirin (dual antiplatelet therapy) stops platelets clumping on the ruptured plaque or new stent in the first year, when recurrence risk is highest.’],
[‘A  Aspirin’,1,5,‘Lifelong’,’#B3122D’,‘Irreversible COX-1 inhibition reduces TXA₂ for the life of every platelet. Low-dose aspirin continues indefinitely.’],
[‘A  ACE inhibitor or ARB’,1,5,‘Lifelong if LV function is impaired’,’#7C5CE0’,‘Blocks angiotensin II, so afterload falls and the infarcted ventricle remodels less, which reduces later heart failure.’],
[‘B  β-blocker’,1,4,‘12 months, for hypertension or tachycardia’,’#17A397’,‘Lowers heart rate and contractility, so demand falls, and reduces arrhythmia risk. Your textbook gives 12 months for hypertension or tachycardia. Longer use is common when ejection fraction is reduced.’]];
let h=’<div></div>’+COLS.map(c=>`<div class="h">${c}</div>`).join(’’);
R.forEach((r,i)=>{const row=i+2;h+=`<div class="l" style="grid-row:${row};grid-column:1">${r[0]}</div><div class="bg" style="grid-row:${row};grid-column:2/6"></div><div class="b" tabindex="0" role="button" data-i="${i}" style="grid-row:${row};grid-column:${r[1]+1}/${r[2]+1};background:${r[4]};cursor:pointer">${r[3]}${r[2]===5?'  →':''}</div>`});
g.innerHTML=h;const show=i=>{$(’#scMsg’).textContent=R[i][0].replace(/\s{2,}/,’: ‘)+’. ‘+R[i][5]};
g.querySelectorAll(’.b’).forEach(b=>{b.onclick=()=>show(+b.dataset.i);b.onmouseenter=()=>show(+b.dataset.i);b.onkeydown=e=>{if(e.key===‘Enter’||e.key===’ ’){e.preventDefault();show(+b.dataset.i)}}});show(0)}

/* —– Heart sound and ECG —– */
{const cv=$(’#pcgCv’),x=cv.getContext(‘2d’);let W=0,H=0,mode=‘n’,T=0;const vis=watch(cv);
function size(){const r=cv.getBoundingClientRect();const d=Math.min(2,devicePixelRatio||1);cv.width=r.width*d;cv.height=r.height*d;W=r.width;H=r.height;x.setTransform(d,0,0,d,0,0)}
size();addEventListener(‘resize’,size);
const M=[[‘n’,‘Normal’,‘Normal: S1 (mitral and tricuspid closure) just after the QRS, S2 (aortic and pulmonary closure) at the end of the T wave. The gap between them is systole.’],
[‘s3’,‘S3 gallop’,‘S3 comes in early diastole after S2. Blood rushes into a dilated, failing ventricle with volume overload. Expect crackles and a raised JVP in post-MI heart failure.’],
[‘s4’,‘S4 gallop’,‘S4 comes just before S1. The atrium contracts against a stiff, ischemic ventricle. It is absent when atrial fibrillation removes atrial contraction.’],
[‘mr’,‘Papillary rupture (MR)’,‘Pansystolic murmur at the apex, radiating to the axilla, because blood leaks back into the left atrium throughout systole. Breathlessness and hemodynamic instability follow. ECHO confirms.’],
[‘vsd’,‘Septal rupture (VSD)’,‘Pansystolic murmur at the left lower sternal border with a palpable thrill, as blood shunts from LV to RV. Cardiogenic shock and orthopnea follow. ECHO, then urgent surgical correction. O₂ saturation steps up in the RV.’],
[‘rub’,‘Pericardial rub’,‘Scratchy, to-and-fro sound of inflamed pericardial layers, with up to three components. It appears 1 to 3 days after a transmural MI. ECG shows widespread saddle ST elevation with PR depression.’]];
M.forEach(m=>{const b=document.createElement(‘button’);b.textContent=m[1];b.onclick=()=>set(m[0]);$(’#pcgBtns’).appendChild(b)});
function set(m){mode=m;const e=M.find(q=>q[0]===m);$$(’#pcgBtns button’).forEach(b=>b.classList.toggle(‘on’,b.textContent===e[1]));$(’#pcgT’).textContent=e[1];$(’#pcgX’).textContent=e[2]}
set(‘n’);
const rnd=i=>{const s=Math.sin(i*12.9898)*43758.5453;return(s-Math.floor(s))*2-1};
const bur=(p,c,w,f,a)=>a*Math.exp(-(((p-c)/w)**2))*Math.sin((p-c)*2*Math.PI*f);
const win=(p,a,b)=>sig((p-a)/.006)-sig((p-b)/.006);
function snd(p,i){let v=bur(p,.31,.011,60,.85)+bur(p,.55,.009,70,.6);
if(mode===‘s3’)v+=bur(p,.66,.02,34,.4);if(mode===‘s4’)v+=bur(p,.21,.02,34,.4);
if(mode===‘mr’)v+=rnd(i)*.36*win(p,.33,.54);
if(mode===‘vsd’)v+=rnd(i)*.5*win(p,.33,.54);
if(mode===‘rub’)v+=rnd(i)*.42*(win(p,.17,.24)+win(p,.34,.46)+win(p,.62,.72));
return v}
ticks.push(dt=>{if(!vis.v||!W)return;T+=dt;x.clearRect(0,0,W,H);gridBg(x,W,H,16,‘rgba(70,255,164,.06)’);
const e=[],s=[];for(let i=0;i<W;i++){const p=i/W;e.push(ecg(p,mode===‘rub’?{st:.35,cv:-1,pr:.1,ta:.2}:{ta:.3})*(mode===‘rub’?.9:1));s.push(snd(p,i))}
x.fillStyle=‘rgba(255,255,255,.65)’;x.font=‘11px system-ui’;x.fillText(‘ECG’,8,14);x.fillText(‘Heart sounds’,8,H*.52);
trace(x,e,0,W,H*.38,H*.25,’#46FFA4’,2,6);trace(x,s,0,W,H*.76,H*.2,’#FFD27A’,1.5,0);
x.setLineDash([3,5]);x.strokeStyle=‘rgba(255,255,255,.3)’;[[.31,‘S1’],[.55,‘S2’],mode===‘s3’?[.66,‘S3’]:mode===‘s4’?[.21,‘S4’]:null].forEach(q=>{if(!q)return;x.beginPath();x.moveTo(q[0]*W,H*.55);x.lineTo(q[0]*W,H*.98);x.stroke();x.fillStyle=’#FFD27A’;x.fillText(q[1],q[0]*W+4,H*.6)});x.setLineDash([]);
const cx=((T*.4)%1)*W;x.strokeStyle=‘rgba(70,255,164,.7)’;x.beginPath();x.moveTo(cx,0);x.lineTo(cx,H);x.stroke();
x.fillStyle=‘rgba(255,255,255,.6)’;if(mode===‘mr’||mode===‘vsd’)x.fillText(‘pansystolic’,W*.31,H*.9)})}

/* —– CXR —– */
{const sv=$(’#cxrSvg’);const MODES=[[‘norm’,‘Normal’],[‘edema’,‘Pulmonary edema’],[‘pseudo’,‘Pseudoaneurysm’],[‘tamp’,‘Tamponade’]];
const TXT={norm:‘Normal: clear lungs, heart under half the width of the chest.’,edema:‘Left heart failure after MI: perihilar “bat-wing” opacity from alveolar edema, Kerley B lines (fluid in the septa), blunted costophrenic angles from effusions, and cardiomegaly.’,pseudo:‘A contained ventricular wall rupture shows as a bulge on the left heart border. Echo confirms. It carries a high risk of rupture.’,tamp:‘A large pericardial effusion makes a globular, water-bottle heart with clear lungs. Echo is the test of choice, and the ECG shows electrical alternans.’};
let md=‘norm’;
function draw(){const e=md===‘edema’,t=md===‘tamp’,p=md===‘pseudo’;
const hx=t?150:162,hy=t?150:150,rx=t?64:e?56:44,ry=t?60:52;
let h=`<defs><filter id="cxb"><feGaussianBlur stdDeviation="6"/></filter></defs><rect width="300" height="250" rx="10" fill="#0C0F14"/> <path d="M40 30 C20 60 24 170 52 214 L130 214 L130 40 C100 20 60 18 40 30Z" fill="#232B36"/><path d="M260 30 C280 60 276 170 248 214 L170 214 L170 40 C200 20 240 18 260 30Z" fill="#232B36"/> <g stroke="#8793A3" stroke-width="2" opacity=".35" fill="none">${[50,80,110,140,170].map(y=>`<path d="M30 ${y} C70 ${y-22} 110 ${y-14} 148 ${y+4}"/><path d="M270 ${y} C230 ${y-22} 190 ${y-14} 152 ${y+4}"/>`).join('')}</g> <path d="M135 20 V214 M165 20 V214" stroke="#cfd6df" stroke-width="1" opacity=".0"/> <path d="M60 214 C90 200 120 204 140 214 M160 214 C180 204 210 200 240 214" stroke="#b9c2cd" stroke-width="2.5" fill="none" opacity=".6"/> <rect x="136" y="20" width="28" height="70" rx="8" fill="#b9c2cd" opacity=".55"/>`;
if(e)h+=`<ellipse cx="92" cy="122" rx="40" ry="34" fill="#fff" opacity=".4" filter="url(#cxb)"/><ellipse cx="228" cy="122" rx="40" ry="34" fill="#fff" opacity=".4" filter="url(#cxb)"/>${[0,1,2,3].map(i=>`<path d="M${34+i*0} ${150+i*13} h14 M${266-14} ${150+i*13} h14" stroke="#fff" stroke-width="1.6" opacity=".85"/>`).join('')}<path d="M44 196 C58 186 70 194 78 214 L52 214Z M256 196 C242 186 230 194 222 214 L248 214Z" fill="#fff" opacity=".45"/>`;
h+=`<ellipse cx="${hx}" cy="${hy}" rx="${rx}" ry="${ry}" fill="#cfd6df" opacity=".82"/>`;
if(p)h+=`<circle cx="214" cy="128" r="23" fill="#cfd6df" opacity=".82"/><path d="M240 100 l16 -14" stroke="#FFD27A" stroke-width="2"/><text x="258" y="84" font-size="11" fill="#FFD27A">bulge</text>`;
if(e||t)h+=`<path d="M${hx-rx} ${hy+ry+6} H${hx+rx}" stroke="#FFD27A" stroke-width="1.5" stroke-dasharray="3 3"/>`;
h+=`<text x="12" y="20" font-size="11" fill="#8793A3">R</text><text x="280" y="20" font-size="11" fill="#8793A3">L</text>`;
sv.innerHTML=h;$(’#cxrTxt’).textContent=TXT[md];$$(’#cxrBtns button’).forEach(b=>b.classList.toggle(‘on’,b.dataset.m===md))}
MODES.forEach(m=>{const b=document.createElement(‘button’);b.textContent=m[1];b.dataset.m=m[0];b.onclick=()=>{md=m[0];draw()};$(’#cxrBtns’).appendChild(b)});draw()}

/* —– Electrical alternans —– */
{let flip=false,last=0;new Scope($(’#altCv’),{speed:100,hr:()=>112,val:p=>{if(p<last)flip=!flip;last=p;return ecg(p,{r:flip?1:.5,ta:flip?.25:.12,st:0})*.8},
draw:s=>{const c=s.ctx;c.clearRect(0,0,s.W,s.H);gridBg(c,s.W,s.H,12,‘rgba(70,255,164,.08)’);trace(c,s.buf[0],0,s.W,s.H*.72,s.H*.5,’#46FFA4’,2,6);c.fillStyle=‘rgba(255,255,255,.7)’;c.font=‘11px system-ui’;c.fillText(‘tall, short, tall, short: electrical alternans’,8,14)}})}

/* —– Aneurysm vs pseudoaneurysm —– */
{let h=`<g transform="translate(10 6)"><path d="M110 20 C40 24 20 110 50 160 C80 200 150 190 170 150 C190 100 170 24 110 20Z" fill="#D9728A" stroke="#85213B" stroke-width="2"/><path d="M104 44 C66 50 56 104 72 140 C90 166 134 160 144 134 C154 100 142 46 104 44Z" fill="#F7E8E8"/> <path d="M160 126 C214 112 248 160 214 196 C196 210 168 196 156 174Z" fill="#E7A7B5" stroke="#85213B" stroke-width="2"/><path d="M164 132 C204 124 228 160 206 186 C192 198 174 186 164 170Z" fill="#F7E8E8"/> <text x="110" y="214" text-anchor="middle" font-size="13" font-weight="700" fill="var(--ink)">True aneurysm</text><text x="228" y="150" font-size="11" fill="var(--muted)">wide neck</text></g> <g transform="translate(330 6)"><path d="M110 20 C40 24 20 110 50 160 C80 200 150 190 170 150 C190 100 170 24 110 20Z" fill="#D9728A" stroke="#85213B" stroke-width="2"/><path d="M104 44 C66 50 56 104 72 140 C90 166 134 160 144 134 C154 100 142 46 104 44Z" fill="#F7E8E8"/> <path d="M164 150 L196 158 L196 176 L170 170Z" fill="#F7E8E8" stroke="#85213B" stroke-width="2"/> <circle cx="226" cy="170" r="34" fill="#F7E8E8" stroke="#7C5CE0" stroke-width="3" stroke-dasharray="5 4"/><ellipse cx="232" cy="176" rx="18" ry="14" fill="#5A0A18" opacity=".8"/> <text x="110" y="214" text-anchor="middle" font-size="13" font-weight="700" fill="var(--ink)">Pseudoaneurysm</text><text x="240" y="128" font-size="11" fill="#7C5CE0">pericardium and clot only</text><text x="190" y="150" font-size="11" fill="var(--muted)">narrow neck</text></g>`;
$(’#aneSvg’).innerHTML=h}

/* —– Textbook complications table (page 66) —– */
$(’#cxBody’).innerHTML=[
[‘Ventricular fibrillation (0 to 24 h, the most common)’,‘Ischemic myocardium is electrically unstable.’,‘ECG shows no identifiable QRS complexes, only distorted activity.’,‘Immediate defibrillation.’],
[‘Acute heart failure (0 to 24 h)’,‘A damaged ventricle cannot keep up, so pressure backs up into the lungs. Hypertension, valve disease, cardiomyopathy and alcohol also contribute.’,‘Breathlessness, ankle swelling, raised JVP. CXR: Kerley B lines, bat-wing pattern, alveolar edema, cardiomegaly.’,‘MONF: morphine, oxygen, nitroglycerin spray, IV furosemide.’],
[‘Fibrinous pericarditis (1 to 3 days)’,‘Inflammation of the epicardium over a transmural infarct (also viral, for example Coxsackie B, or uremia).’,‘Sharp pleuritic pain, worse on inspiration and better leaning forward. Friction rub. ECG: widespread saddle ST elevation with PR depression.’,‘NSAIDs with or without colchicine first line. Steroids second line.’],
[‘Cardiac tamponade (1 to 2 weeks)’,‘Rupture of the ventricular free wall fills the pericardium.’,‘Globular heart on CXR. ECG: electrical alternans and low QRS amplitude. ECHO is the most appropriate test.’,‘ABC, IV fluids if unstable, then urgent pericardiocentesis.’],
[‘Mitral regurgitation (1 to 2 weeks)’,‘Rupture of a papillary muscle of the valve.’,‘Breathlessness, hemodynamic instability, pansystolic murmur at the apex. ECHO.’,‘Stabilize, then surgery (from standard teaching).’],
[‘Ventricular septal defect (1 to 2 weeks)’,‘Rupture of the interventricular septum.’,‘Breathlessness, orthopnea, cardiogenic shock. Thrill and pansystolic murmur at the left lower sternal border. ECHO.’,‘Urgent surgical correction.’],
[‘LV pseudoaneurysm (1 to 2 weeks)’,‘Weakening of the LV wall lets a contained rupture bulge.’,‘ECG: persistent ST elevation. CXR: bulge at the left heart border. ECHO.’,‘Surgical repair is usual because it can rupture (from standard teaching).’],
[‘Dressler syndrome (2 weeks to months)’,‘Same as acute pericarditis, but later, and immune-mediated.’,‘Fever, pleuritic pain, friction rub, raised ESR.’,‘NSAIDs with or without colchicine.’],
[‘Ventricular aneurysm (2 weeks to months)’,‘A thin, scarred, non-contractile wall.’,‘Persistent ST elevation, heart failure, arrhythmias, mural thrombus.’,‘ACE inhibitor. Anticoagulate if thrombus (from standard teaching).’],
[‘Chronic HF with reduced EF (2 weeks to months)’,‘Remodeling of the infarcted ventricle.’,‘BNP, then ECHO. RFTs with U&E before starting an ACE inhibitor.’,‘See the ladder below: ACEi or ARB plus β-blocker, then spironolactone, then SGLT2 inhibitor.’]
].map(r=>`<tr><td>${r[0]}</td><td style="font-weight:400">${r[1]}</td><td style="font-weight:400">${r[2]}</td><td style="font-weight:400">${r[3]}</td></tr>`).join(’’);
setTimeout(()=>scopes.forEach(s=>s.resize()),300);
requestAnimationFrame(n=>{last=n;requestAnimationFrame(loop)});
})();

</script>
</body>
</html>
