# besouro-app<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#142015">
<title>Besouro: A Última Corrida — App</title>
<style>
*{box-sizing:border-box;user-select:none;-webkit-user-select:none}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#0c120c;color:#f2ead7;font-family:system-ui,Arial;touch-action:none}
canvas{display:block;width:100vw;height:100vh;background:#263426}
#rotateHint{position:fixed;inset:0;background:#0c120cf5;display:none;align-items:center;justify-content:center;text-align:center;z-index:100;padding:24px;color:#f5e5ab;font-size:18px;font-weight:800}
@media (orientation: portrait) and (max-width: 820px){#rotateHint{display:flex}}
#hud{position:fixed;top:8px;left:8px;right:156px;display:flex;gap:6px;align-items:flex-start;pointer-events:none;text-shadow:0 1px 2px #000;z-index:5;flex-wrap:wrap}
.panel{background:#101710b8;border:1px solid #8b987266;border-radius:8px;padding:6px 8px;font-size:11px;min-width:108px}
.bar{height:7px;background:#3a3930;border-radius:8px;overflow:hidden;margin-top:3px}
.fill{height:100%;width:100%;background:#b84c42;transition:width 0.1s}
.miniBtn{pointer-events:auto;background:#25331f;border:1px solid #9ab86888;color:#eff8d5;border-radius:6px;padding:3px 6px;font-size:9.5px;font-weight:700;cursor:pointer;margin-top:3px;margin-right:3px}
.miniBtn:hover{background:#374c2f}
#minimapWrap{position:fixed;top:8px;right:8px;background:#101710c8;border:1px solid #8b987266;border-radius:8px;padding:4px;z-index:6;pointer-events:none}
#minimap{display:block;width:132px;height:94px;border-radius:5px;background:#1a261b}
#minimapLabel{font-size:8.5px;text-align:center;color:#dce5c8;margin-top:2px}
#boss{position:fixed;top:8px;left:50%;transform:translateX(-50%);width:min(310px,42vw);text-align:center;pointer-events:none;font-size:11px;text-shadow:0 1px 3px #000;z-index:5}
#boss .bar{height:8px}#bossfill{background:#b74c83;transition:background 0.25s}
#phaseTag{display:inline-block;margin-left:5px;padding:1px 5px;border-radius:999px;font-size:8.5px;font-weight:800;background:#2b3a2c;border:1px solid #96b89988;color:#d6f5d8}
#phaseTag.p2{background:#661327;border-color:#ff5c7d;color:#ffd4de}
#mapBadge{font-size:9.5px;opacity:.9;margin-top:2px}
#attackAlert,#npcDialogue,#promptBox{position:fixed;left:50%;transform:translateX(-50%);display:none;border-radius:9px;padding:7px 14px;font-size:12px;text-align:center;z-index:18;pointer-events:none;max-width:92vw}
#attackAlert{top:19%;background:#3b1717e0;border:1.5px solid #f0b36a;font-weight:800}
#npcDialogue{top:30%;background:#132114ec;border:1.5px solid #d8f59b;max-width:min(520px,92vw)}
#promptBox{bottom:106px;background:#132114e0;border:1px solid #c7d98b99;font-weight:700}
#titleOverlay{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;padding:14px;background:#060a07b8;z-index:35}
.titleCard{background:#142015f2;border:1.5px solid #a8be82;border-radius:14px;padding:16px;width:min(680px,96vw);max-height:92vh;overflow:auto;text-align:center}
.titleCard h1{margin:0;font-size:clamp(19px,4vw,26px);color:#f5e5ab}
.titleCard p{margin:6px 0 10px;font-size:12.5px;color:#dce5c8}
#message{position:fixed;left:50%;top:36%;transform:translate(-50%,-50%);text-align:center;font-weight:700;font-size:clamp(18px,4vw,26px);text-shadow:0 3px 5px #000;width:90%;z-index:25;pointer-events:none;display:none}
#start,#enterVillageFromMenu{border:0;border-radius:8px;padding:10px 18px;font-weight:800;font-size:14px;cursor:pointer;margin-top:10px}
#start{background:#d2bd83;color:#171b13}#enterVillageFromMenu{background:#4b6d8a;color:#f4f9ff;margin-left:8px}
#restart{position:fixed;left:50%;top:56%;transform:translateX(-50%);background:#d2bd83;color:#171b13;border:0;border-radius:8px;padding:12px 22px;font-weight:800;font-size:14px;z-index:40;cursor:pointer;display:none}
.modal{position:fixed;inset:0;background:#0a100ae6;display:none;align-items:center;justify-content:center;z-index:50;padding:14px}
.modalCard{background:#172217;border:1.5px solid #9ab078;border-radius:12px;width:min(640px,96vw);max-height:88vh;overflow:auto;padding:14px}
.modalHeader{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:10px}
.modalHeader h2{margin:0;font-size:17px;color:#f3e1a6}
.nectarBadge{background:#2d3d22;border:1px solid #a6c96a;border-radius:999px;padding:4px 10px;font-weight:800;font-size:12px;color:#d8f59b}
.shopGrid,.charGrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:8px;text-align:left}
.upg,.charCard{background:#101910;border:1px solid #596b49;border-radius:9px;padding:9px;display:flex;flex-direction:column;justify-content:space-between;gap:6px}
.upg.active,.charCard.active{border-color:#d8f59b}
.upg b,.charCard b{font-size:12.5px;color:#f5ebd0}.upg small,.charCard small{font-size:10.5px;color:#c3ccb3;line-height:1.25}
.upg button,.charCard button,.mpRow button{background:#c7ad67;color:#171b13;border:0;border-radius:6px;padding:6px 9px;font-weight:800;cursor:pointer;font-size:11.5px}
.upg button:disabled,.charCard button:disabled{opacity:.4;cursor:not-allowed}
.tradeBox{margin-top:12px;padding-top:10px;border-top:1px solid #3c4f37}
.tradeBox h3{margin:0 0 8px;font-size:13px;color:#f5e5ab}
.invStats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:8px;margin-bottom:10px}
.statBox{background:#101910;border:1px solid #48593c;border-radius:8px;padding:7px 9px;font-size:11.5px}
.modalActions{display:flex;gap:8px;justify-content:flex-end;margin-top:12px;flex-wrap:wrap}
.modalActions button{border:0;border-radius:7px;padding:9px 14px;font-weight:800;cursor:pointer;font-size:12px;background:#3a4b39;color:#f2ead7}
#resetSaveBtn{background:#662d2d;color:#ffe6e6}#openShopFromInv{background:#c7ad67;color:#171b10}#goGarden{background:#7ed175;color:#111910}
.mpRow{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0}
.mpRow input{flex:1;min-width:160px;padding:7px 10px;border-radius:6px;border:1px solid #7f9663;background:#0e160e;color:#f2ead7;font-size:12px}
#help{position:fixed;bottom:6px;left:50%;transform:translateX(-50%);font-size:10.5px;background:#101710a8;padding:4px 8px;border-radius:6px;white-space:nowrap;pointer-events:none;z-index:5}
#mobile{position:fixed;inset:auto 0 14px 0;display:flex;justify-content:space-between;align-items:end;padding:0 14px;pointer-events:none;z-index:20}
.pad{width:116px;height:116px;border-radius:50%;background:#d9dfc01a;border:1.5px solid #d9dfc055;position:relative;pointer-events:auto;touch-action:none}
.knob{position:absolute;width:42px;height:42px;left:37px;top:37px;border-radius:50%;background:#d9dfc088;pointer-events:none}
.actions{display:grid;grid-template-columns:repeat(4,52px);gap:7px;pointer-events:auto}
.actions button{height:52px;width:52px;border-radius:50%;border:1.5px solid #fff5;background:#233125c8;color:#f6f3e8;font-weight:800;font-size:9px;line-height:1.1;touch-action:none;cursor:pointer}
#specialBtn{border-color:#ff9f5a;background:#4a2414d8}#specialBtn.ready{border-color:#7ef59b;background:#1e5932ee;box-shadow:0 0 10px #52f29c66}
#lock.active{background:#8c5a18e0;border-color:#ffd166;color:#fff8dc}
@media(max-width:720px),(max-height:460px){.panel{padding:5px 7px;font-size:10px;min-width:92px}#minimap{width:108px;height:76px}#help{display:none}}
</style>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
</head>
<body>
<div id="rotateHint">📱 Gire o celular para a horizontal para jogar</div>
<canvas id="game"></canvas>

<div id="hud">
 <div class="panel"><b>VIDA</b><div class="bar"><div id="hp" class="fill"></div></div><b style="display:block;margin-top:5px">VIGOR</b><div class="bar"><div id="sp" class="fill" style="background:#d3b75d"></div></div></div>
 <div class="panel"><b>CALOR</b><div class="bar"><div id="heat" class="fill" style="background:#60b9c7"></div></div><b style="display:block;margin-top:5px">CARGA [Q] <span id="spPct">0%</span></b><div class="bar"><div id="spBar" class="fill" style="background:#ff8c42;width:0%"></div></div><span id="state">Pronto</span></div>
 <div class="panel"><b>SCORE</b> <span id="scoreHud" style="font-weight:900;color:#ffe599">0</span> • <b>NÉCTAR</b> <span id="nectarHud" style="font-weight:900;color:#d8f59b">0</span><br><span id="charHud" style="font-size:9.5px;opacity:.9">Besouro-Tigre</span><br>
  <button class="miniBtn" id="charMenuBtn" type="button">Besouros [C]</button>
  <button class="miniBtn" id="mpBtn" type="button">Co-op P2P</button>
  <button class="miniBtn" id="villageBtn" type="button">Vila</button>
  <button class="miniBtn" id="muteBtn" type="button">Som</button>
  <button class="miniBtn" id="fsBtn" type="button">Tela</button>
 </div>
</div>

<div id="minimapWrap"><canvas id="minimap" width="132" height="94"></canvas><div id="minimapLabel">MAPA</div></div>
<div id="boss"><b id="bossName">TARÂNTULA — A TECELÃ</b><span id="phaseTag">FASE 1</span><div class="bar"><div id="bossfill" class="fill"></div></div><div id="mapBadge">CHEFE 1/10</div></div>
<div id="attackAlert"></div><div id="npcDialogue"></div><div id="promptBox"></div>

<div id="titleOverlay">
  <div class="titleCard">
    <h1>BESOURO: A ÚLTIMA CORRIDA</h1>
    <p id="titleSub">10 Chefes até o Sapo • Loja de Armaduras • Co-op P2P opcional</p>
    <div class="charGrid" id="titleCharGrid"></div>
    <button id="start" type="button">COMEÇAR NA ARENA</button>
    <button id="enterVillageFromMenu" type="button">IR PARA A VILA</button>
  </div>
</div>

<div id="message"></div><button id="restart" type="button">Jogar novamente</button>

<div class="modal" id="charModal"><div class="modalCard"><div class="modalHeader"><h2>Besouros & Especiais</h2><div class="nectarBadge">Néctar: <span id="charNectar">0</span></div></div><div class="charGrid" id="charSelectGrid"></div><div class="modalActions"><button id="closeChar">Fechar [C]</button></div></div></div>
<div class="modal" id="invModal"><div class="modalCard"><div class="modalHeader"><h2>Inventário</h2><div class="nectarBadge">Néctar: <span id="invNectar">0</span></div></div><div class="invStats" id="invStats"></div><div class="charGrid" id="charGrid"></div><div class="modalActions"><button id="resetSaveBtn">Resetar</button><button id="openShopFromInv">Loja</button><button id="closeInv">Fechar</button></div></div></div>
<div class="modal" id="shopModal"><div class="modalCard"><div class="modalHeader"><h2>Loja da Vila</h2><div class="nectarBadge">Néctar: <span id="shopNectar">0</span></div></div><div class="shopGrid" id="shopGrid"></div><div class="tradeBox"><h3>Trocar Besouro (45 Néctar + Refil)</h3><div class="charGrid" id="tradeGrid"></div></div><div class="modalActions"><button id="closeShop">Fechar</button></div></div></div>
<div class="modal" id="armorModal"><div class="modalCard"><div class="modalHeader"><h2>Loja de Armaduras</h2><div class="nectarBadge">Néctar: <span id="armorNectar">0</span></div></div><div class="shopGrid" id="armorGrid"></div><div class="modalActions"><button id="closeArmor">Fechar</button></div></div></div>
<div class="modal" id="guardModal"><div class="modalCard"><div class="modalHeader"><h2>Guarda do Portão</h2><div class="nectarBadge">Néctar: <span id="guardNectar">0</span></div></div><p style="margin:6px 0 12px;line-height:1.4;color:#e7eed9">"Quer seguir para o próximo chefe ou treinar mais na Vila?"</p><div class="modalActions"><button id="stayTrain">Treinar</button><button id="goGarden">Abrir Portão Norte</button></div></div></div>
<div class="modal" id="mpModal"><div class="modalCard"><div class="modalHeader"><h2>Multiplayer P2P (Opcional)</h2><div class="nectarBadge" id="mpStatus">Offline</div></div><p style="font-size:12px;color:#dce5c8;margin:4px 0 8px">Jogue solo normalmente ou conecte 2º besouro via código de sala (WebRTC).</p><div class="mpRow"><button id="hostRoomBtn" type="button">Criar Sala</button><input id="roomCodeInput" placeholder="Código da sala do amigo"><button id="joinRoomBtn" type="button">Entrar</button><button id="leaveRoomBtn" type="button">Desconectar</button></div><div id="myRoomCode" style="font-size:12px;color:#9cf09d;word-break:break-all"></div><div class="modalActions"><button id="closeMp">Fechar</button></div></div></div>

<div id="help">WASD • ESPAÇO: Dash • J: Golpe • Q: Especial (100%) • SHIFT: Mirar • H: Curar • E: Agir</div>
<div id="mobile">
 <div class="pad" id="pad"><div class="knob" id="knob"></div></div>
 <div class="actions">
   <button id="dash">DASH</button><button id="attack">GOLPE</button><button id="specialBtn">ESP</button>
   <button id="lock">MIRA</button><button id="heal">CURA<br>(3)</button><button id="interactBtn">AGIR</button><button id="invBtn">INV</button>
 </div>
</div>

<script>
(()=>{
const SAVE_KEY='besouro_save_v2';
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
const miniCanvas=document.getElementById('minimap'),mctx=miniCanvas.getContext('2d');
let W,H,scale=1;
function resize(){W=innerWidth;H=innerHeight;scale=devicePixelRatio||1;canvas.width=W*scale;canvas.height=H*scale;ctx.setTransform(scale,0,0,scale,0,0)}
addEventListener('resize',resize);resize();

let audioCtx=null,muted=false,bgmTimer=null,bgmMode=null,bgmStep=0;
function initAudio(){if(!audioCtx){const AC=window.AudioContext||window.webkitAudioContext;if(AC)audioCtx=new AC()}if(audioCtx&&audioCtx.state==='suspended')audioCtx.resume();startBgmLoop()}
function playTone(f,d,t='sine',v=.04,delay=0){if(!audioCtx||muted)return;const now=audioCtx.currentTime+delay,o=audioCtx.createOscillator(),g=audioCtx.createGain();o.connect(g);g.connect(audioCtx.destination);o.type=t;o.frequency.setValueAtTime(f,now);g.gain.setValueAtTime(.0001,now);g.gain.linearRampToValueAtTime(v,now+.02);g.gain.exponentialRampToValueAtTime(.0001,now+d);o.start(now);o.stop(now+d+.03)}
function getDesiredBgmMode(){return(!started||gameover||won||zone==='village')?'calm':'boss'}
function startBgmLoop(){if(bgmTimer)return;bgmTimer=setInterval(()=>{const m=getDesiredBgmMode();if(m!==bgmMode){bgmMode=m;bgmStep=0}if(!audioCtx||muted||audioCtx.state!=='running')return;playTone(m==='calm'?[261.6,329.6,392,329.6][bgmStep%4]:[73.4,73.4,87.3,65.4][bgmStep%4],.24,m==='calm'?'sine':'sawtooth',.025);bgmStep++},290)}
function playSfx(type){if(!audioCtx||muted)return;const now=audioCtx.currentTime,o=audioCtx.createOscillator(),g=audioCtx.createGain();o.connect(g);g.connect(audioCtx.destination);const map={dash:['triangle',220,640,.14],overheat:['sawtooth',320,95,.4],swing:['sine',340,110,.12],hit:['square',180,55,.14],hurt:['sawtooth',140,48,.24],lunge:['triangle',480,90,.2],shoot:['sine',520,190,.15],roar:['sawtooth',95,52,.6],coin:['triangle',680,1040,.11],gate:['triangle',160,340,.3],bomb:['sawtooth',320,110,.08],ram:['square',120,380,.22],slam:['square',130,36,.22],splash:['sine',260,120,.13],laser:['sawtooth',880,220,.25],radar:['sine',520,980,.28],heal:['sine',330,660,.22]};const c=map[type];if(!c)return;o.type=c[0];o.frequency.setValueAtTime(c[1],now);o.frequency.exponentialRampToValueAtTime(c[2],now+c[3]);g.gain.setValueAtTime(.13,now);g.gain.exponentialRampToValueAtTime(.005,now+c[3]+.01);o.start(now);o.stop(now+c[3]+.02)}

const CHARACTERS={
  tiger:{id:'tiger',name:'Besouro-Tigre',specialName:'Radar Sombrio',desc:'Esp [Q]: Radar em tela cheia, setas e rastro verde.',color:'#d1a64c',thorax:'#33433a',hpBonus:0,dmgBonus:0,dmgReduction:0,speed:218},
  bombardier:{id:'bombardier',name:'Besouro Bombardeiro',specialName:'Laser Térmico',desc:'Esp [Q]: Laser contínuo de alto dano.',color:'#d96b38',thorax:'#2b2220',hpBonus:15,dmgBonus:-6,dmgReduction:0,speed:162},
  hercules:{id:'hercules',name:'Besouro-Hércules',specialName:'Carga Titânica',desc:'Esp [Q]: Investida blindada com chifre.',color:'#8a6b38',thorax:'#252019',hpBonus:45,dmgBonus:14,dmgReduction:.1,speed:182},
  rhino:{id:'rhino',name:'Besouro-Rinoceronte',specialName:'Tremor Sísmico',desc:'Esp [Q]: Onda de choque em área.',color:'#7a6a58',thorax:'#2c2620',hpBonus:65,dmgBonus:6,dmgReduction:.18,speed:172},
  diabolic:{id:'diabolic',name:'Besouro Diabólico',specialName:'Chama do Abismo',desc:'Esp [Q]: Explosão sombria + escudo.',color:'#59171e',thorax:'#1d080b',hpBonus:95,dmgBonus:-12,dmgReduction:.35,speed:128}
};
const ARMORS=[
  {id:'none',name:'Quitina Base',desc:'Sem placa extra.',cost:0,red:0,hp:0,trim:'#18140f'},
  {id:'moss',name:'Couraça de Musgo',desc:'-10% dano, +20 Vida.',cost:75,red:.10,hp:20,trim:'#69c96b'},
  {id:'amber',name:'Placa de Âmbar',desc:'-20% dano, +45 Vida.',cost:150,red:.20,hp:45,trim:'#ffbe44'},
  {id:'abyss',name:'Manto do Abismo',desc:'-30% dano, +75 Vida.',cost:260,red:.30,hp:75,trim:'#ff4d6d'}
];
const UPGRADES=[
  {id:'dmg',name:'Mandíbula Afiada',desc:'+10 dano.',base:40,mult:1.5,max:6},
  {id:'hp',name:'Quitina Espessa',desc:'+25 Vida Máx.',base:45,mult:1.45,max:6},
  {id:'heat',name:'Dissipador',desc:'-5 calor/dash.',base:40,mult:1.45,max:5},
  {id:'st',name:'Motor de Vigor',desc:'+20 Vigor Máx.',base:35,mult:1.45,max:5},
  {id:'heal',name:'Refil de Néctar',desc:'+1 cura.',base:60,mult:1.65,max:4}
];
const BOSS_ROSTER=[
  {id:'spider',name:'TARÂNTULA — A TECELÃ',hp:360,r:42,color:'#5c3b4c',bar:'#c85a94',bg:'#1e2524',accent:'#d97ab0',reward:95,proj:'web',dmg:24},
  {id:'mantis',name:'LOUVA-A-DEUS',hp:440,r:38,color:'#479140',bar:'#5fd167',bg:'#233a24',accent:'#92f086',reward:130,proj:'thorn',dmg:27},
  {id:'scorpion',name:'ESCORPIÃO',hp:500,r:42,color:'#734935',bar:'#f09335',bg:'#38281c',accent:'#ffb057',reward:155,proj:'venom',dmg:29},
  {id:'centipede',name:'LACRAIA',hp:540,r:40,color:'#943535',bar:'#eb5b5b',bg:'#311d1c',accent:'#ff7a6b',reward:175,proj:'thorn',dmg:30},
  {id:'rhino',name:'RINOCERONTE COLOSSO',hp:620,r:46,color:'#5c5244',bar:'#c9ae77',bg:'#2a2c24',accent:'#e3cb96',reward:200,proj:'web',dmg:33},
  {id:'wasp',name:'VESPA-CAÇADORA',hp:580,r:36,color:'#d9a829',bar:'#f5ce3d',bg:'#33301c',accent:'#ffdf5e',reward:220,proj:'thorn',dmg:32},
  {id:'widow',name:'VIÚVA-NEGRA',hp:640,r:40,color:'#372633',bar:'#e83e5d',bg:'#1c1620',accent:'#ff5c7d',reward:245,proj:'venom',dmg:34},
  {id:'ant_queen',name:'FORMIGA RAINHA',hp:740,r:48,color:'#822c26',bar:'#ff7454',bg:'#381e1b',accent:'#ff9175',reward:280,proj:'venom',dmg:36},
  {id:'bee_queen',name:'ABELHA RAINHA',hp:820,r:48,color:'#e3ac1b',bar:'#ffe352',bg:'#3a3418',accent:'#fff07d',reward:330,proj:'thorn',dmg:38},
  {id:'frog',name:'SAPO — PÂNTANO',hp:1000,r:56,color:'#379458',bar:'#53eb8a',bg:'#172f29',accent:'#6ef2a1',reward:500,proj:'tongue',dmg:44}
];
const VILLAGE_HOUSES=[{x:250,y:230,w:165,h:115,roof:'#8c3b2b',label:'Néctar'},{x:1460,y:230,w:170,h:115,roof:'#5a7d3b',label:'Musgo'},{x:250,y:990,w:165,h:115,roof:'#8f6b2e',label:'Oficina'},{x:1460,y:990,w:170,h:115,roof:'#4e6b8a',label:'Estalagem'}];
const VILLAGE_NPCS=[{id:'weevil',name:'Velho Gorgulho',x:780,y:560,color:'#9c8456',line:'Use o Dash para pular entre vitórias-régias na luta do Sapo.'},{id:'ladybug',name:'Dona Joaninha',x:1140,y:770,color:'#d9383a',line:'Bata e elimine insetos para encher a Carga [Q].'},{id:'firefly',name:'Vaga-Lume',x:950,y:430,color:'#d9e067',line:'O Radar Sombrio mostra paredes, inimigos e setas na tela toda.'},{id:'beetle_smith',name:'Mestre Escaravelho',x:490,y:920,color:'#4c8c74',line:'Visite a Loja de Armaduras ao lado da Loja de Néctar.'},{id:'mantis_scout',name:'Batedora Louva',x:1380,y:540,color:'#69c96b',line:'Use Co-op P2P no topo se quiser um amigo na arena.'}];
const VILLAGE_SIGN={x:950,y:840,title:'Placa',line:'[Q] Especial • [C] Besouros • [E] Loja/Armadura/NPC'};

const world={w:1900,h:1350};
let zone='boss_arena',bossIdx=0,bossGateOpen=false,gardenGateUnlocked=false;
let invOpen=false,shopOpen=false,armorOpen=false,guardOpen=false,charOpen=false,mpOpen=false;
let player,remotePlayer=null,peer=null,mpConn=null,mpSyncTimer=0;
let enemies,obstacles,lilyPads=[],particles,ambientMotes=[],projectiles=[],webPools=[],radarTrail=[],keys={},joy={x:0,y:0};
let lock=false,gameover=false,won=false,started=false,alertTimer=0,dialogueTimer=0,waterPenaltyCd=0,hasSave=false,attackHeld=false;
let suplexTarget=null,suplexT=0,suplexMax=.35,score=0,specialCharge=0,specialMax=100,tigerRadarT=0,laserT=0,laserHitTick=0,abyssShieldT=0;

const hpEl=document.querySelector('#hp'),spEl=document.querySelector('#sp'),heatEl=document.querySelector('#heat'),spBarEl=document.querySelector('#spBar'),spPctEl=document.querySelector('#spPct');
const scoreHud=document.querySelector('#scoreHud'),nectarHud=document.querySelector('#nectarHud'),charHud=document.querySelector('#charHud'),specialBtn=document.querySelector('#specialBtn');
const stateEl=document.querySelector('#state'),bossEl=document.querySelector('#bossfill'),bossNameEl=document.querySelector('#bossName'),phaseTagEl=document.querySelector('#phaseTag');
const mapBadgeEl=document.querySelector('#mapBadge'),minimapLabel=document.querySelector('#minimapLabel'),msg=document.querySelector('#message'),restart=document.querySelector('#restart');
const startBtn=document.querySelector('#start'),titleOverlay=document.querySelector('#titleOverlay'),titleSub=document.querySelector('#titleSub');
const alertBox=document.querySelector('#attackAlert'),npcDialogue=document.querySelector('#npcDialogue'),promptBox=document.querySelector('#promptBox'),healBtn=document.querySelector('#heal'),lockBtn=document.querySelector('#lock');

function isAnyModalOpen(){return invOpen||shopOpen||armorOpen||guardOpen||charOpen||mpOpen}
function closeAllModals(){invOpen=shopOpen=armorOpen=guardOpen=charOpen=mpOpen=false;document.querySelectorAll('.modal').forEach(m=>m.style.display='none')}
function addScoreAndCharge(pts,c){score+=Math.max(0,Math.round(pts));if(tigerRadarT<=0&&laserT<=0)specialCharge=Math.min(specialMax,specialCharge+Math.max(0,c))}
function clearSuplex(){if(suplexTarget)suplexTarget.grabbed=false;suplexTarget=null;suplexT=0}
function pushWebPool(p){if(p.kind==='web'){const i=webPools.findIndex(w=>w.kind==='web');if(i!==-1)webPools.splice(i,1)}else if(webPools.length>=3)webPools.shift();webPools.push(p)}
function seedMotes(){ambientMotes=[];for(let i=0;i<36;i++)ambientMotes.push({x:Math.random()*world.w,y:Math.random()*world.h,r:1.5+Math.random()*2.5,phase:Math.random()*6.28,vx:(Math.random()-.5)*12,vy:(Math.random()-.5)*10})}
seedMotes();

function saveGame(){if(!player)return;try{localStorage.setItem(SAVE_KEY,JSON.stringify({v:2,char:player.char,armor:player.armor||'none',ownedArmors:player.ownedArmors||['none'],nectar:player.nectar|0,score:score|0,specialCharge:Math.round(specialCharge),upgrades:{...player.upgrades},bossIdx}))}catch(_){}}
function loadSave(){try{const d=JSON.parse(localStorage.getItem(SAVE_KEY));return(d&&typeof d==='object')?d:null}catch(_){return null}}
function clearSave(){try{localStorage.removeItem(SAVE_KEY)}catch(_){}hasSave=false}

function applyUpgradesToPlayer(upg){
  const dmgLv=upg.dmg||0,hpLv=upg.hp||0,heatLv=upg.heat||0,stLv=upg.st||0,healLv=upg.heal||0;
  const b=(CHARACTERS[player.char]?.hpBonus||0)+(ARMORS.find(a=>a.id===(player.armor||'none'))?.hp||0);
  player.upgrades={dmg:dmgLv,hp:hpLv,heat:heatLv,st:stLv,heal:healLv};
  player.dmg=32+dmgLv*10;player.maxHp=100+hpLv*25+b;player.hp=player.maxHp;
  player.dashHeat=Math.max(14,32-heatLv*5);player.coolRate=24+heatLv*6;
  player.maxSt=100+stLv*20;player.st=player.maxSt;player.stRegen=20+stLv*6;
  player.maxHeals=3+healLv;player.heals=player.maxHeals;
}
function getTotalDmg(){return Math.max(6,player.dmg+CHARACTERS[player.char].dmgBonus)}
function damagePlayer(raw){const armor=ARMORS.find(a=>a.id===(player.armor||'none'))||ARMORS[0];const red=Math.min(.75,(CHARACTERS[player.char]?.dmgReduction||0)+armor.red+(abyssShieldT>0?.35:0));player.hp-=raw*(1-red)}
function updateHealBtn(){healBtn.innerHTML=`CURA<br>(${player.heals})`;healBtn.style.opacity=player.heals>0?'1':'.45'}
function updateLockBtn(){lockBtn.classList.toggle('active',lock)}
function updateHudMeta(){
  const c=CHARACTERS[player.char],a=ARMORS.find(x=>x.id===(player.armor||'none'))||ARMORS[0];
  nectarHud.textContent=player.nectar;scoreHud.textContent=score;
  charHud.textContent=`${c.name} • ${a.name} • ATK ${getTotalDmg()}`;
  const pct=Math.floor((specialCharge/specialMax)*100);
  spPctEl.textContent=`${pct}%`;spBarEl.style.width=`${pct}%`;spBarEl.style.background=pct>=100?'#52f29c':'#ff8c42';
  specialBtn.classList.toggle('ready',pct>=100);
  document.querySelectorAll('#charNectar,#invNectar,#shopNectar,#armorNectar,#guardNectar').forEach(el=>el.textContent=player.nectar);
}
function showAlert(t,d=1.1,p2=false){alertBox.textContent=t;alertBox.style.borderColor=p2?'#ff4d6d':'#f0b36a';alertBox.style.display='block';alertTimer=d}
function showNpcDialogue(n,l){npcDialogue.innerHTML=`<b>${n}:</b> "${l}"`;npcDialogue.style.display='block';dialogueTimer=3.5}

function buildCharCards(container,isTrade=false){
  container.innerHTML='';const cost=45;
  for(const c of Object.values(CHARACTERS)){
    const active=player.char===c.id,card=document.createElement('div');card.className=`charCard ${active?'active':''}`;
    card.innerHTML=`<div><b>${c.name}</b><br><small>${c.specialName}: ${c.desc}</small></div>`;
    const btn=document.createElement('button');
    if(isTrade){btn.textContent=active?'Atual':`Trocar • ${cost}`;btn.disabled=active||player.nectar<cost;btn.onclick=()=>{if(active||player.nectar<cost)return;player.nectar-=cost;selectCharacter(c.id);player.heals=Math.min(player.maxHeals,player.heals+1);updateHealBtn();renderShop()}}
    else{btn.textContent=active?'Selecionado':'Selecionar';btn.disabled=active;btn.onclick=()=>selectCharacter(c.id)}
    card.appendChild(btn);container.appendChild(card);
  }
}
function selectCharacter(id){
  if(!CHARACTERS[id]||player.char===id)return;
  const oldC=CHARACTERS[player.char],newC=CHARACTERS[id];
  player.char=id;player.maxHp=Math.max(80,player.maxHp-oldC.hpBonus+newC.hpBonus);player.hp=Math.min(player.maxHp,player.hp);
  clearSuplex();tigerRadarT=0;laserT=0;radarTrail=[];saveGame();updateHudMeta();
  if(charOpen)buildCharCards(document.querySelector('#charSelectGrid'),false);
  if(invOpen)renderInventory();if(shopOpen)renderShop();if(!started)buildCharCards(document.querySelector('#titleCharGrid'),false);
}
function renderInventory(){updateHudMeta();document.querySelector('#invStats').innerHTML=`<div class="statBox">Vida: ${Math.ceil(player.hp)}/${player.maxHp}</div><div class="statBox">Score: ${score}</div><div class="statBox">Curas: ${player.heals}/${player.maxHeals}</div><div class="statBox">Chefe: ${bossIdx+1}/10</div>`;buildCharCards(document.querySelector('#charGrid'),false)}
function renderShop(){updateHudMeta();const g=document.querySelector('#shopGrid');g.innerHTML='';for(const u of UPGRADES){const lv=player.upgrades[u.id]||0,maxed=lv>=u.max,cost=Math.round(u.base*Math.pow(u.mult,lv));const card=document.createElement('div');card.className='upg';card.innerHTML=`<div><b>${u.name} (${lv}/${u.max})</b><br><small>${u.desc}</small></div>`;const btn=document.createElement('button');btn.textContent=maxed?'MÁX':`Comprar • ${cost}`;btn.disabled=maxed||player.nectar<cost;btn.onclick=()=>{if(maxed||player.nectar<cost)return;player.nectar-=cost;player.upgrades[u.id]=lv+1;if(u.id==='dmg')player.dmg+=10;if(u.id==='hp'){player.maxHp+=25;player.hp=Math.min(player.maxHp,player.hp+30)}if(u.id==='heat'){player.dashHeat=Math.max(14,player.dashHeat-5);player.coolRate+=6}if(u.id==='st'){player.maxSt+=20;player.st=player.maxSt;player.stRegen+=6}if(u.id==='heal'){player.maxHeals+=1;player.heals=player.maxHeals}saveGame();playSfx('coin');updateHealBtn();renderShop();renderInventory()};card.appendChild(btn);g.appendChild(card)}buildCharCards(document.querySelector('#tradeGrid'),true)}
function renderArmorShop(){
  updateHudMeta();const g=document.querySelector('#armorGrid');g.innerHTML='';const owned=new Set(player.ownedArmors||['none']);
  for(const a of ARMORS){
    const eq=(player.armor||'none')===a.id,has=owned.has(a.id);
    const card=document.createElement('div');card.className=`upg ${eq?'active':''}`;card.innerHTML=`<div><b>${a.name}</b><br><small>${a.desc}</small></div>`;
    const btn=document.createElement('button');
    if(eq){btn.textContent='Equipado';btn.disabled=true}
    else if(has){btn.textContent='Equipar';btn.onclick=()=>equipArmor(a.id)}
    else{btn.textContent=`Comprar • ${a.cost}`;btn.disabled=player.nectar<a.cost;btn.onclick=()=>{if(player.nectar<a.cost)return;player.nectar-=a.cost;owned.add(a.id);player.ownedArmors=[...owned];equipArmor(a.id);playSfx('coin')}}
    card.appendChild(btn);g.appendChild(card);
  }
}
function equipArmor(id){const prev=ARMORS.find(a=>a.id===(player.armor||'none'))||ARMORS[0],next=ARMORS.find(a=>a.id===id)||ARMORS[0];player.armor=next.id;player.maxHp=Math.max(80,player.maxHp-prev.hp+next.hp);player.hp=Math.min(player.maxHp,player.hp);saveGame();updateHudMeta();if(armorOpen)renderArmorShop()}
function openInventory(){if(!started||gameover||won)return;closeAllModals();invOpen=true;renderInventory();document.querySelector('#invModal').style.display='flex'}
function openCharMenu(){if(!started||gameover||won)return;closeAllModals();charOpen=true;updateHudMeta();buildCharCards(document.querySelector('#charSelectGrid'),false);document.querySelector('#charModal').style.display='flex'}
function openShop(){if(!started||gameover||won)return;closeAllModals();shopOpen=true;renderShop();document.querySelector('#shopModal').style.display='flex'}
function openArmorShop(){if(!started||gameover||won)return;closeAllModals();armorOpen=true;renderArmorShop();document.querySelector('#armorModal').style.display='flex'}
function openGuard(){if(!started||gameover||won)return;closeAllModals();guardOpen=true;updateHudMeta();document.querySelector('#guardModal').style.display='flex'}
function openMpModal(){closeAllModals();mpOpen=true;document.querySelector('#mpModal').style.display='flex'}

function bindPeerConn(conn){
  mpConn=conn;
  document.querySelector('#mpStatus').textContent='Conectado';
  showAlert('CO-OP P2P CONECTADO!',1.4,false);
  conn.on('data',d=>{
    if(d&&d.type==='state')remotePlayer={x:d.x,y:d.y,face:d.face,char:d.char,armor:d.armor,walkTime:d.walkTime};
    if(d&&d.type==='atk'&&remotePlayer)burst(remotePlayer.x+Math.cos(remotePlayer.face)*32,remotePlayer.y+Math.sin(remotePlayer.face)*32,'#9cf09d',8);
  });
  conn.on('close',()=>{mpConn=null;remotePlayer=null;document.querySelector('#mpStatus').textContent='Offline'});
}
function hostRoom(){
  if(!window.Peer){showAlert('PeerJS indisponível (sem internet)',1.4,true);return}
  if(peer)peer.destroy();
  const code='BES-'+Math.random().toString(36).slice(2,7).toUpperCase();
  peer=new Peer(code);
  peer.on('open',id=>{document.querySelector('#myRoomCode').textContent=`Seu código: ${id}`;document.querySelector('#mpStatus').textContent='Aguardando'});
  peer.on('connection',bindPeerConn);
}
function joinRoom(){
  if(!window.Peer){showAlert('PeerJS indisponível (sem internet)',1.4,true);return}
  const code=document.querySelector('#roomCodeInput').value.trim();if(!code)return;
  if(peer)peer.destroy();peer=new Peer();
  peer.on('open',()=>{bindPeerConn(peer.connect(code))});
}
function leaveRoom(){if(mpConn)mpConn.close();if(peer)peer.destroy();mpConn=peer=remotePlayer=null;document.querySelector('#mpStatus').textContent='Offline';document.querySelector('#myRoomCode').textContent=''}

function spawnBees(coords,hp=52,reward=18){coords.forEach(([x,y],i)=>enemies.push({x,y,r:18,hp,max:hp,boss:false,kind:'bee',face:Math.PI,cd:1.2+i*.25,wind:0,windMax:.48,hit:0,walkTime:0,wingPhase:i*2.1,reward,dead:false,grabbed:false}))}
function loadBossArena(idx,silent=false){
  zone='boss_arena';bossIdx=Math.max(0,Math.min(BOSS_ROSTER.length-1,idx));bossGateOpen=false;
  const b=BOSS_ROSTER[bossIdx];particles=[];projectiles=[];webPools=[];radarTrail=[];lilyPads=[];alertTimer=0;waterPenaltyCd=0;tigerRadarT=0;laserT=0;clearSuplex();
  player.x=180;player.y=675;player.dash=0;player.ramT=0;player.stun=0;player.inv=.5;enemies=[];
  if(b.id==='frog'){obstacles=[];lilyPads=[{x:220,y:675,r:92},{x:480,y:545,r:78},{x:480,y:805,r:78},{x:770,y:675,r:92},{x:1060,y:525,r:82},{x:1060,y:825,r:82},{x:1430,y:675,r:155}]}
  else obstacles=[[430,190,46,270],[430,890,46,270],[940,420,120,110],[940,820,120,110],[1360,220,48,250],[1360,880,48,250]];
  enemies.push({x:1540,y:675,r:b.r,hp:b.hp,max:b.hp,boss:true,kind:b.id,cfg:b,phase2:false,face:Math.PI,cd:1.1,wind:0,windMax:.75,hit:0,move:0,patternStep:0,lungeT:0,lungeDir:{x:0,y:0},lungeHit:false,walkTime:0,reward:b.reward,dead:false});
  spawnBees(b.id==='ant_queen'||b.id==='bee_queen'||b.id==='frog'?[[770,675],[1060,525],[1060,825]]:[[760,420],[1180,920]],62,24);
  bossNameEl.textContent=b.name;phaseTagEl.textContent='FASE 1';phaseTagEl.classList.remove('p2');bossEl.style.background=b.bar;bossEl.style.width='100%';
  mapBadgeEl.textContent=`CHEFE ${bossIdx+1}/10`;minimapLabel.textContent=`ARENA ${bossIdx+1}/10`;saveGame();
  if(!silent)showAlert(`CHEFE ${bossIdx+1}: ${b.name}`,1.6,bossIdx>=7);
}
function loadVillage(silent=false){
  zone='village';particles=[];projectiles=[];webPools=[];radarTrail=[];lilyPads=[];alertTimer=0;waterPenaltyCd=0;tigerRadarT=0;laserT=0;clearSuplex();
  player.x=140;player.y=675;player.hp=player.maxHp;player.st=player.maxSt;player.heat=0;player.stun=0;player.heals=player.maxHeals;updateHealBtn();
  enemies=[];obstacles=VILLAGE_HOUSES.map(h=>[h.x,h.y,h.w,h.h]);spawnBees([[340,540],[1520,540]],45,15);
  bossNameEl.textContent='VILA DOS INSETOS';bossEl.style.width='0%';mapBadgeEl.textContent=`PRÓXIMO: ${bossIdx+1}/10`;minimapLabel.textContent='VILA';saveGame();
  if(!silent)showAlert('VILA: VIDA E CURA RESTAURADOS',1.5,false);
}
function reset(useSaved=true,silent=false){
  const saved=useSaved?loadSave():null;hasSave=!!saved;
  const charId=(saved&&CHARACTERS[saved.char])?saved.char:'tiger';
  player={char:charId,armor:saved?.armor||'none',ownedArmors:saved?.ownedArmors||['none'],x:180,y:675,r:16,hp:100,maxHp:100,st:100,maxSt:100,stRegen:20,heat:0,dashHeat:32,coolRate:24,dmg:32,nectar:saved?Math.max(0,saved.nectar|0):0,upgrades:{},heals:3,maxHeals:3,healCd:0,face:0,dash:0,dashDir:{x:1,y:0},ramT:0,ramDir:{x:1,y:0},ramHitSet:new Set(),stun:0,inv:0,atk:0,attackCd:0,walkTime:0,inWeb:false,grabbedEnemy:null};
  applyUpgradesToPlayer(saved?.upgrades||{});bossIdx=saved?Math.max(0,Math.min(9,saved.bossIdx|0)):0;
  score=saved?Math.max(0,saved.score|0):0;specialCharge=saved?Math.max(0,Math.min(specialMax,Number(saved.specialCharge)||0)):0;
  tigerRadarT=laserT=abyssShieldT=0;gameover=won=lock=false;clearSuplex();closeAllModals();
  msg.style.display='none';restart.style.display='none';updateHealBtn();updateLockBtn();updateHudMeta();loadBossArena(bossIdx,silent);
}
function beginGame(fresh=false,toVillage=false){initAudio();titleOverlay.style.display='none';if(fresh){clearSave();reset(false,true);started=true;if(toVillage)loadVillage();return}if(!started||gameover||won){if(gameover||won){clearSave();reset(false,true)}started=true;if(toVillage)loadVillage()}}
reset(true,true);started=false;titleOverlay.style.display='flex';buildCharCards(document.querySelector('#titleCharGrid'),false);
if(hasSave){startBtn.textContent=`CONTINUAR (${bossIdx+1}/10)`;titleSub.textContent=`Save: Chefe ${bossIdx+1}/10 • Score ${score} • ${player.nectar} Néctar`}

function norm(x,y){const l=Math.hypot(x,y)||1;return{x:x/l,y:y/l}}
function burst(x,y,c,n=8){for(let i=0;i<n;i++){const a=Math.random()*6.28,s=40+Math.random()*180;particles.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s,t:.35+Math.random()*.4,c})}}
function hitsWall(x,y,r=6){if(x<28+r||x>world.w-28-r||y<28+r||y>world.h-28-r)return true;for(const [ox,oy,ow,oh] of obstacles)if(x+r>ox&&x-r<ox+ow&&y+r>oy&&y-r<oy+oh)return true;return false}
function keepInsideAndObstacles(ent,ignore=false){
  if(ent.x<35)ent.x=35;else if(ent.x>world.w-35)ent.x=world.w-35;
  if(ent.y<35)ent.y=35;else if(ent.y>world.h-35)ent.y=world.h-35;
  if(ignore)return;
  for(const [x,y,w,h] of obstacles){const cx=Math.max(x,Math.min(ent.x,x+w)),cy=Math.max(y,Math.min(ent.y,y+h)),dx=ent.x-cx,dy=ent.y-cy,d=Math.hypot(dx,dy);if(d<ent.r&&d>0){ent.x+=dx/d*(ent.r-d);ent.y+=dy/d*(ent.r-d)}}
}
function hitEnemy(e,dmg,knock=0){
  if(!e||e.dead)return;e.hp-=dmg;e.hit=.16;burst(e.x,e.y,'#e4c17b',8);playSfx('hit');addScoreAndCharge(Math.round(dmg*.4),12);
  if(knock>0&&!e.boss){const v=norm(e.x-player.x,e.y-player.y);e.x+=v.x*knock;e.y+=v.y*knock;keepInsideAndObstacles(e)}
  if(e.boss&&!e.phase2&&e.hp>0&&e.hp<=e.max*.5){e.phase2=true;e.cd=.5;playSfx('roar');phaseTagEl.textContent='FÚRIA';phaseTagEl.classList.add('p2');bossEl.style.background='#ff3b5c';showAlert('FASE 2!',2,true)}
  if(e.hp<=0){if(suplexTarget===e)clearSuplex();e.hp=0;e.dead=true;player.nectar+=(e.reward||18);addScoreAndCharge(e.boss?500:120,e.boss?45:26);playSfx('coin');updateHudMeta();if(e.boss){projectiles=[];webPools=[];bossEl.style.width='0%';if(bossIdx===BOSS_ROSTER.length-1){won=true;clearSave();msg.innerHTML='VITÓRIA SUPREMA!';msg.style.display='block';restart.style.display='inline-block'}else{bossGateOpen=true;playSfx('gate');saveGame();showAlert('PORTÃO LESTE ABERTO!',2.2,false)}}else saveGame()}
}
function useSpecial(){
  initAudio();if(!started){beginGame(false,false);return}
  if(gameover||won||isAnyModalOpen()||player.stun>0)return;
  if(specialCharge<specialMax){showAlert(`CARGA ${Math.floor(specialCharge)}% / 100%`,.8,false);return}
  specialCharge=0;
  if(player.char==='tiger'){tigerRadarT=4.2;player.dash=0;player.inv=4.2;player.heat=0;radarTrail=[];let dx=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0)+joy.x,dy=(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0)+joy.y;const v=Math.hypot(dx,dy)>.1?norm(dx,dy):{x:Math.cos(player.face),y:Math.sin(player.face)};player.dashDir=v;player.face=Math.atan2(v.y,v.x);playSfx('radar');showAlert('RADAR SOMBRIO!',1.1,false)}
  else if(player.char==='bombardier'){laserT=1.35;laserHitTick=0;playSfx('laser');showAlert('LASER TÉRMICO!',1.1,false)}
  else if(player.char==='hercules'){player.ramT=.55;player.inv=.65;player.ramDir={x:Math.cos(player.face),y:Math.sin(player.face)};player.ramHitSet=new Set();playSfx('ram');showAlert('CARGA TITÂNICA!',1,false)}
  else if(player.char==='rhino'){burst(player.x,player.y,'#ffbe6b',34);playSfx('slam');player.inv=.5;for(const e of enemies)if(!e.dead&&Math.hypot(e.x-player.x,e.y-player.y)<220)hitEnemy(e,getTotalDmg()*2.1,65);showAlert('TREMOR SÍSMICO!',1,false)}
  else if(player.char==='diabolic'){abyssShieldT=4.5;burst(player.x,player.y,'#ff4d6d',36);playSfx('roar');for(const e of enemies)if(!e.dead&&Math.hypot(e.x-player.x,e.y-player.y)<190)hitEnemy(e,getTotalDmg()*2.3,40);showAlert('CHAMA DO ABISMO!',1.1,true)}
}
function attack(){
  initAudio();if(!started){beginGame(false,false);return}
  if(gameover||won||isAnyModalOpen()||player.attackCd>0||player.stun>0||player.ramT>0)return;
  if(mpConn&&mpConn.open)mpConn.send({type:'atk'});
  const dmg=getTotalDmg();
  if(player.char==='hercules'){player.attackCd=.65;player.atk=.24;player.st=Math.max(0,player.st-16);player.ramT=.22;player.ramDir={x:Math.cos(player.face),y:Math.sin(player.face)};player.ramHitSet=new Set();playSfx('ram');return}
  if(player.char==='bombardier'){if(player.heat>=100)return;player.attackCd=.13;player.heat=Math.min(100,player.heat+10);playSfx('bomb');const a=player.face+(Math.random()-.5)*.08;projectiles.push({x:player.x+Math.cos(a)*22,y:player.y+Math.sin(a)*22,vx:Math.cos(a)*500,vy:Math.sin(a)*500,t:.52,kind:'playerBomb',dmg:Math.max(5,dmg*.32)});if(player.heat>=100){player.heat=100;player.stun=1.7;playSfx('overheat')}return}
  player.attackCd=player.char==='diabolic'?.6:.4;player.atk=.18;player.st=Math.max(0,player.st-11);let hit=false;
  for(const e of enemies){if(e.dead)continue;const dx=e.x-player.x,dy=e.y-player.y,d=Math.hypot(dx,dy),a=Math.atan2(dy,dx),diff=Math.atan2(Math.sin(a-player.face),Math.cos(a-player.face));if(d<98&&Math.abs(diff)<1.28){hitEnemy(e,e.boss?dmg*.85:dmg,player.char==='diabolic'?26:0);hit=true}}
  if(!hit)playSfx('swing');
}
function dash(){initAudio();if(!started){beginGame(false,false);return}if(gameover||won||isAnyModalOpen()||player.stun>0||player.dash>0||player.st<18||player.heat>=100)return;let dx=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0)+joy.x,dy=(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0)+joy.y;const v=Math.hypot(dx,dy)>.1?norm(dx,dy):{x:Math.cos(player.face),y:Math.sin(player.face)};player.dashDir=v;player.face=Math.atan2(v.y,v.x);player.dash=.28;player.st-=18;player.heat+=player.dashHeat;if(player.heat>=100){player.heat=100;player.dash=0;player.stun=1.3;playSfx('overheat')}else playSfx('dash')}
function useHeal(){initAudio();if(!started){beginGame(false,false);return}if(gameover||won||isAnyModalOpen()||player.healCd>0||player.heals<=0||player.hp>=player.maxHp)return;player.heals--;player.healCd=.8;player.hp=Math.min(player.maxHp,player.hp+48);playSfx('heal');updateHealBtn()}
function interact(){
  initAudio();if(!started){beginGame(false,false);return}
  if(gameover||won||isAnyModalOpen()||zone!=='village')return;
  if(Math.hypot(player.x-620,player.y-670)<135){openShop();return}
  if(Math.hypot(player.x-760,player.y-670)<135){openArmorShop();return}
  if(Math.hypot(player.x-950,player.y-170)<175){openGuard();return}
  if(Math.hypot(player.x-VILLAGE_SIGN.x,player.y-VILLAGE_SIGN.y)<120){showNpcDialogue(VILLAGE_SIGN.title,VILLAGE_SIGN.line);return}
  const npc=VILLAGE_NPCS.find(n=>Math.hypot(player.x-n.x,player.y-n.y)<120);if(npc)showNpcDialogue(npc.name,npc.line);
}

function update(dt){
  for(const m of ambientMotes){m.x+=m.vx*dt;m.y+=m.vy*dt;m.phase+=dt*2;if(m.x<0)m.x+=world.w;if(m.x>world.w)m.x-=world.w;if(m.y<0)m.y+=world.h;if(m.y>world.h)m.y-=world.h}
  if(!started){player.walkTime+=dt*4;for(const e of enemies){e.walkTime+=dt*8;e.wingPhase+=dt*40}return}
  if(gameover||won||isAnyModalOpen())return;
  if(alertTimer>0&&(alertTimer-=dt)<=0)alertBox.style.display='none';
  if(dialogueTimer>0&&(dialogueTimer-=dt)<=0)npcDialogue.style.display='none';
  if(waterPenaltyCd>0)waterPenaltyCd-=dt;
  tigerRadarT=Math.max(0,tigerRadarT-dt);abyssShieldT=Math.max(0,abyssShieldT-dt);
  player.inv=Math.max(0,player.inv-dt);player.attackCd=Math.max(0,player.attackCd-dt);player.atk=Math.max(0,player.atk-dt);player.stun=Math.max(0,player.stun-dt);player.healCd=Math.max(0,player.healCd-dt);
  if(tigerRadarT<=0&&laserT<=0&&specialCharge<specialMax)specialCharge=Math.min(specialMax,specialCharge+2.4*dt);

  player.inWeb=false;for(const w of webPools){w.t-=dt;if(Math.hypot(player.x-w.x,player.y-w.y)<w.r)player.inWeb=true}webPools=webPools.filter(w=>w.t>0);
  const bossTarget=enemies.find(e=>e.boss&&!e.dead);
  if(lock||laserT>0){const aim=enemies.find(e=>!e.dead&&Math.hypot(e.x-player.x,e.y-player.y)<680)||bossTarget;if(aim)player.face=Math.atan2(aim.y-player.y,aim.x-player.x)}
  if(laserT>0){laserT-=dt;laserHitTick-=dt;if(laserHitTick<=0){laserHitTick=.14;const lx=Math.cos(player.face),ly=Math.sin(player.face);for(const e of enemies){if(e.dead)continue;const dx=e.x-player.x,dy=e.y-player.y,proj=dx*lx+dy*ly;if(proj>0&&proj<650&&Math.abs(dx*ly-dy*lx)<e.r+26)hitEnemy(e,getTotalDmg()*.55,0)}}}

  if(tigerRadarT>0){
    player.heat=0;let dx=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0)+joy.x,dy=(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0)+joy.y;
    if(Math.hypot(dx,dy)>.1){player.dashDir=norm(dx,dy);player.face=Math.atan2(player.dashDir.y,player.dashDir.x)}
    const step=540*dt;player.x+=player.dashDir.x*step;keepInsideAndObstacles(player,false);player.y+=player.dashDir.y*step;keepInsideAndObstacles(player,false);player.walkTime+=dt*38;
    radarTrail.push({x:player.x,y:player.y,t:.55,max:.55});if(radarTrail.length>26)radarTrail.shift();
  } else if(player.ramT>0){
    player.ramT-=dt;player.x+=player.ramDir.x*790*dt;player.y+=player.ramDir.y*790*dt;player.walkTime+=dt*36;
    for(const e of enemies)if(!e.dead&&!player.ramHitSet.has(e)&&Math.hypot(e.x-player.x,e.y-player.y)<e.r+38){player.ramHitSet.add(e);hitEnemy(e,getTotalDmg()*1.25,52)}
  } else if(player.dash>0){
    player.dash-=dt;player.x+=player.dashDir.x*690*dt;player.y+=player.dashDir.y*690*dt;player.walkTime+=dt*34;player.heat=Math.min(100,player.heat+32*dt);
    if(player.char==='rhino'&&!suplexTarget)for(const e of enemies)if(!e.dead&&!e.boss&&Math.hypot(e.x-player.x,e.y-player.y)<e.r+player.r+18){suplexTarget=e;e.grabbed=true;suplexMax=.35;suplexT=.35;player.dash=0;break}
  } else {
    player.heat=Math.max(0,player.heat-player.coolRate*dt);player.st=Math.min(player.maxSt,player.st+player.stRegen*dt);
    let dx=(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0)+joy.x,dy=(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0)+joy.y,mag=Math.hypot(dx,dy);
    const spd=CHARACTERS[player.char].speed*(player.inWeb?.55:1);
    if(mag>.08&&player.stun<=0){const v=norm(dx,dy);player.x+=v.x*spd*dt;player.y+=v.y*spd*dt;if(!lock&&laserT<=0)player.face=Math.atan2(v.y,v.x);player.walkTime+=dt*20}
  }
  if((attackHeld||keys.j||keys.J)&&player.char==='bombardier')attack();
  keepInsideAndObstacles(player);
  for(const r of radarTrail)r.t-=dt;radarTrail=radarTrail.filter(r=>r.t>0);

  if(zone==='boss_arena'&&BOSS_ROSTER[bossIdx]?.id==='frog'&&player.dash<=0&&player.ramT<=0&&tigerRadarT<=0&&!suplexTarget&&waterPenaltyCd<=0){
    const onPad=lilyPads.some(p=>Math.hypot(player.x-p.x,player.y-p.y)<=p.r+6);
    if(!onPad){waterPenaltyCd=.55;player.st=Math.max(0,player.st-12);const pad=lilyPads[0];if(pad){const a=Math.atan2(pad.y-player.y,pad.x-player.x);player.x+=Math.cos(a)*58;player.y+=Math.sin(a)*58}playSfx('splash');showAlert('ÁGUA FUNDA! -12 VIGOR',.7,false)}
  }
  if(suplexTarget){if(!enemies.includes(suplexTarget)||suplexTarget.dead)clearSuplex();else{suplexT-=dt;const p=1-(suplexT/suplexMax);suplexTarget.x=player.x+Math.cos(player.face)*(42-p*88);suplexTarget.y=player.y+Math.sin(player.face)*(42-p*88)-Math.sin(p*Math.PI)*58;if(suplexT<=0){const t=suplexTarget;clearSuplex();playSfx('slam');hitEnemy(t,getTotalDmg()*1.75,45)}}}

  if(zone==='boss_arena'&&bossGateOpen&&player.x>world.w-65&&Math.abs(player.y-675)<115){bossIdx=Math.min(9,bossIdx+1);gardenGateUnlocked=false;loadVillage()}
  else if(zone==='village'&&gardenGateUnlocked&&player.y<68&&Math.abs(player.x-950)<120)loadBossArena(bossIdx);

  let pText='';
  if(zone==='boss_arena'&&bossGateOpen)pText='Portão Leste aberto → Vila';
  else if(zone==='village'){
    if(Math.hypot(player.x-620,player.y-670)<135)pText='[E] Loja de Néctar';
    else if(Math.hypot(player.x-760,player.y-670)<135)pText='[E] Loja de Armaduras';
    else if(Math.hypot(player.x-950,player.y-170)<175)pText='[E] Guarda';
    else if(Math.hypot(player.x-VILLAGE_SIGN.x,player.y-VILLAGE_SIGN.y)<120)pText='[E] Ler Placa';
    else{const n=VILLAGE_NPCS.find(x=>Math.hypot(player.x-x.x,player.y-x.y)<120);if(n)pText=`[E] Falar com ${n.name}`}
  }
  promptBox.style.display=pText?'block':'none';promptBox.textContent=pText;

  for(const e of enemies){
    if(e.dead)continue;e.hit=Math.max(0,e.hit-dt);e.cd-=dt;if(e.grabbed)continue;
    const dx=player.x-e.x,dy=player.y-e.y,d=Math.hypot(dx,dy),v=norm(dx,dy);
    if(e.boss){
      const p2=e.phase2,cfg=e.cfg,pats=e.kind==='spider'?['leap','web_fan','leap']:['leap','quake','web_fan'],atkType=pats[(e.patternStep||0)%pats.length];
      if(e.lungeT>0){e.lungeT-=dt;e.x+=e.lungeDir.x*840*dt;e.y+=e.lungeDir.y*840*dt;e.walkTime+=dt*38;keepInsideAndObstacles(e);if(!e.lungeHit&&Math.hypot(player.x-e.x,player.y-e.y)<e.r+28&&player.inv<=0){damagePlayer(cfg.dmg);player.inv=.7;e.lungeHit=true;playSfx('hurt')}}
      else if(e.wind>0){e.wind-=dt;if(e.wind>.18)e.lungeDir=v;e.face=Math.atan2(dy,dx);if(e.wind<=0){e.patternStep++;if(atkType==='leap'){e.lungeT=.24;e.lungeHit=false;playSfx('lunge')}else if(atkType==='quake'){burst(e.x,e.y,'#ff9442',18);if(d<e.r+125&&player.inv<=0){damagePlayer(cfg.dmg);player.inv=.7;playSfx('hurt')}}else{const a=Math.atan2(dy,dx),kind=e.kind==='spider'?'web_shot':cfg.proj;for(let k=-1;k<=1;k++)projectiles.push({x:e.x,y:e.y,vx:Math.cos(a+k*.22)*330,vy:Math.sin(a+k*.22)*330,t:1.7,kind,dmg:cfg.dmg*.75});playSfx('shoot')}}}
      else{e.face=Math.atan2(dy,dx);if(e.cd<=0&&d<780){e.move=atkType;e.windMax=.72;e.wind=.72;e.cd=(e.kind==='spider'?2.55:1.7)*(p2?.78:1)}if(d>105){e.x+=v.x*80*dt;e.y+=v.y*80*dt;e.walkTime+=dt*24;keepInsideAndObstacles(e)}}
    } else {
      e.wingPhase+=dt*58;e.face=Math.atan2(dy,dx);
      if(e.wind>0){e.wind-=dt;if(e.wind<=0&&Math.hypot(player.x-e.x,player.y-e.y)<80&&player.inv<=0){damagePlayer(12);player.inv=.6;playSfx('hurt')}}
      else if(d<310){if(e.cd<=0){e.wind=.46;e.cd=1.75}else if(d>44){e.x+=v.x*112*dt;e.y+=v.y*112*dt;keepInsideAndObstacles(e)}}
    }
  }
  enemies=enemies.filter(e=>!e.dead);

  for(const q of projectiles){q.x+=q.vx*dt;q.y+=q.vy*dt;q.t-=dt;if(hitsWall(q.x,q.y,6)){q.t=0;continue}if(q.kind==='playerBomb'){for(const e of enemies)if(!e.dead&&Math.hypot(q.x-e.x,q.y-e.y)<e.r+12){hitEnemy(e,q.dmg);q.t=0;break}continue}if(Math.hypot(q.x-player.x,q.y-player.y)<22&&player.inv<=0){if(q.kind==='web')pushWebPool({x:q.x,y:q.y,r:54,t:1.4,kind:'web'});damagePlayer(q.dmg||16);player.inv=.65;q.t=0;playSfx('hurt')}}
  projectiles=projectiles.filter(q=>q.t>0);
  for(const q of particles){q.x+=q.vx*dt;q.y+=q.vy*dt;q.t-=dt}particles=particles.filter(q=>q.t>0);

  if(mpConn&&mpConn.open){mpSyncTimer-=dt;if(mpSyncTimer<=0){mpSyncTimer=.06;mpConn.send({type:'state',x:player.x,y:player.y,face:player.face,char:player.char,armor:player.armor||'none',walkTime:player.walkTime})}}

  if(player.hp<=0){player.hp=0;gameover=true;msg.innerHTML='VOCÊ FOI DERROTADO';msg.style.display='block';restart.style.display='inline-block'}
  hpEl.style.width=(player.hp/player.maxHp*100)+'%';spEl.style.width=(player.st/player.maxSt*100)+'%';heatEl.style.width=Math.min(100,player.heat)+'%';
  stateEl.textContent=tigerRadarT>0?'RADAR':laserT>0?'LASER':specialCharge>=specialMax?'ESPECIAL PRONTO!':'Pronto';
  if(bossTarget)bossEl.style.width=Math.max(0,(bossTarget.hp/bossTarget.max*100))+'%';
  updateHudMeta();
}

function envHash(x,y){const n=Math.sin(x*12.9898+y*78.233)*43758.5453;return n-Math.floor(n)}
function drawGroundProps(isVillage,accent){
  ctx.save();
  for(let gx=90;gx<world.w-90;gx+=115)for(let gy=90;gy<world.h-90;gy+=115){
    const h=envHash(gx,gy);if(h<.22)continue;const px=gx+(h-.5)*58,py=gy+(envHash(gy,gx)-.5)*58;
    if(Math.abs(py-675)<42&&!isVillage)continue;
    if(h<.52){ctx.strokeStyle=isVillage?'rgba(154,212,118,.28)':`${accent}36`;ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(px,py);ctx.lineTo(px-6,py-9);ctx.moveTo(px,py);ctx.lineTo(px+1,py-11);ctx.moveTo(px,py);ctx.lineTo(px+7,py-8);ctx.stroke()}
    else if(h<.78){ctx.fillStyle='rgba(0,0,0,.22)';ctx.beginPath();ctx.ellipse(px+2,py+3,7,4,0,0,7);ctx.fill();ctx.fillStyle=isVillage?'rgba(176,164,136,.34)':'rgba(210,202,185,.20)';ctx.beginPath();ctx.ellipse(px,py,6.5,4,.2,0,7);ctx.fill()}
    else{ctx.save();ctx.translate(px,py);ctx.rotate(h*6.28);ctx.fillStyle=isVillage?'rgba(199,138,68,.26)':'rgba(120,145,88,.20)';ctx.beginPath();ctx.ellipse(0,0,7,3.5,0,0,7);ctx.fill();ctx.restore()}
  }
  ctx.restore();
}
function drawThemedArena(cfg,isP2){
  ctx.fillStyle=zone==='village'?'#2c3d27':cfg.bg;ctx.fillRect(0,0,world.w,world.h);
  const rad=ctx.createRadialGradient(world.w/2,world.h/2,160,world.w/2,world.h/2,1250);rad.addColorStop(0,'rgba(255,255,255,0.06)');rad.addColorStop(1,'rgba(0,0,0,0.52)');ctx.fillStyle=rad;ctx.fillRect(0,0,world.w,world.h);
  drawGroundProps(zone==='village',cfg.accent||'#a8be82');
  ctx.save();
  if(zone==='village'){
    ctx.fillStyle='rgba(196,174,126,0.16)';ctx.beginPath();ctx.arc(950,675,220,0,7);ctx.fill();
    for(const [bx,by] of [[150,150],[1740,150],[150,1190],[1740,1190],[510,430],[1390,910]]){ctx.fillStyle='#3b6634';ctx.beginPath();ctx.arc(bx-10,by,16,0,7);ctx.arc(bx+10,by+2,15,0,7);ctx.arc(bx,by-9,17,0,7);ctx.fill()}
  } else if(cfg.id==='frog'){
    ctx.fillStyle='rgba(30,112,132,0.46)';ctx.fillRect(100,100,world.w-200,world.h-200);const t=performance.now()*.0015;
    for(const pad of lilyPads){const rWave=pad.r+18+Math.sin(t*2+pad.x*.01)*7;ctx.strokeStyle='rgba(155,238,255,0.14)';ctx.lineWidth=2;ctx.beginPath();ctx.arc(pad.x,pad.y,rWave,0,7);ctx.stroke();ctx.fillStyle='rgba(58,155,82,0.78)';ctx.strokeStyle='#9cf09d';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(pad.x,pad.y);ctx.arc(pad.x,pad.y,pad.r,.22,Math.PI*2-.22);ctx.closePath();ctx.fill();ctx.stroke()}
  } else if(cfg.id==='spider'||cfg.id==='widow'){
    ctx.strokeStyle=isP2?'rgba(255,77,109,0.25)':'rgba(235,232,222,0.13)';ctx.lineWidth=2;
    for(let i=0;i<12;i++){const a=i*Math.PI/6;ctx.beginPath();ctx.moveTo(1260,675);ctx.lineTo(1260+Math.cos(a)*680,675+Math.sin(a)*680);ctx.stroke()}
  } else if(cfg.id==='wasp'||cfg.id==='bee_queen'){
    ctx.strokeStyle='rgba(255,223,77,0.16)';ctx.lineWidth=2;
    for(let x=140;x<world.w;x+=130)for(let y=140;y<world.h;y+=112){ctx.beginPath();for(let k=0;k<6;k++){const a=k*Math.PI/3,px=x+Math.cos(a)*46,py=y+Math.sin(a)*46;k?ctx.lineTo(px,py):ctx.moveTo(px,py)}ctx.closePath();ctx.stroke()}
  }
  ctx.restore();
}
function drawArticulatedLegs(count,reach,phase,color,width=4){ctx.save();ctx.strokeStyle=color;ctx.lineWidth=width;ctx.lineCap='round';for(const s of [-1,1])for(let i=0;i<count;i++){const t=count===1?0:(i/(count-1)-.5)*2,sw=Math.sin(phase+i*1.35+(s>0?0:Math.PI))*8;ctx.beginPath();ctx.moveTo(t*reach*.36,s*reach*.24);ctx.lineTo(t*reach*.61+sw*.45,s*reach*.72);ctx.lineTo(t*reach*.89+sw,s*reach*1.06);ctx.stroke()}ctx.restore()}
function drawBossBody(e){
  const k=e.kind,hit=e.hit>0,p2=!!e.phase2,legCol=p2?'#ff5c7d':'#1b1412';
  ctx.fillStyle='rgba(0,0,0,0.34)';ctx.beginPath();ctx.ellipse(0,e.r*.62,e.r*1.1,e.r*.42,0,0,7);ctx.fill();ctx.rotate(e.face);
  drawArticulatedLegs(k==='centipede'?6:3,e.r*.88,e.walkTime,legCol,4);
  ctx.fillStyle=hit?'#fff':(p2?'#ff4d6d':e.cfg.color);ctx.beginPath();ctx.ellipse(0,0,e.r*.95,e.r*.72,0,0,7);ctx.fill();ctx.strokeStyle='#18140f';ctx.lineWidth=2.5;ctx.stroke();
}
function drawBeetleEntity(ent,isRemote=false){
  const c=CHARACTERS[ent.char]||{color:'#d1a64c',thorax:'#33433a'},armor=ARMORS.find(a=>a.id===(ent.armor||'none'))||ARMORS[0];
  ctx.save();ctx.translate(ent.x,ent.y);
  ctx.fillStyle='rgba(0,0,0,0.3)';ctx.beginPath();ctx.ellipse(0,14,18,7.5,0,0,7);ctx.fill();
  ctx.rotate(ent.face);if(!isRemote&&ent.inv>0&&Math.floor(ent.inv*18)%2===0)ctx.globalAlpha=.35;
  drawArticulatedLegs(3,22,ent.walkTime||0,'#221a12',2.8);
  if(!isRemote&&abyssShieldT>0){ctx.strokeStyle='#ff4d6d';ctx.lineWidth=3;ctx.beginPath();ctx.arc(0,0,28,0,7);ctx.stroke()}
  ctx.fillStyle=c.color;ctx.beginPath();ctx.ellipse(-2,0,19.5,13.5,0,0,7);ctx.fill();ctx.strokeStyle=armor.trim;ctx.lineWidth=armor.id==='none'?2.2:3.6;ctx.stroke();
  ctx.fillStyle=c.thorax;ctx.beginPath();ctx.ellipse(9.5,0,9,10.5,0,0,7);ctx.fill();
  if(isRemote){ctx.rotate(-ent.face);ctx.fillStyle='#9cf09d';ctx.font='bold 10px system-ui';ctx.textAlign='center';ctx.fillText('P2',0,-24)}
  ctx.restore();
}
function drawMinimap(){
  const mw=miniCanvas.width,mh=miniCanvas.height,sx=mw/world.w,sy=mh/world.h;
  mctx.clearRect(0,0,mw,mh);mctx.fillStyle='#1e2e20';mctx.fillRect(0,0,mw,mh);
  mctx.fillStyle='rgba(120,104,78,.65)';for(const o of obstacles)mctx.fillRect(o[0]*sx,o[1]*sy,o[2]*sx,o[3]*sy);
  for(const e of enemies){if(e.dead)continue;mctx.fillStyle=e.boss?'#ff5c8a':'#f5c542';mctx.beginPath();mctx.arc(e.x*sx,e.y*sy,e.boss?4.5:2.5,0,7);mctx.fill()}
  if(remotePlayer){mctx.fillStyle='#9cf09d';mctx.beginPath();mctx.arc(remotePlayer.x*sx,remotePlayer.y*sy,3.5,0,7);mctx.fill()}
  mctx.fillStyle='#7bf59b';mctx.beginPath();mctx.arc(player.x*sx,player.y*sy,3.8,0,7);mctx.fill();
}
function draw(){
  const cfg=BOSS_ROSTER[bossIdx]||BOSS_ROSTER[0],bossEntity=enemies.find(e=>e.boss&&!e.dead);
  ctx.clearRect(0,0,W,H);
  const sx=Math.max(0,Math.min(world.w-W,player.x-W/2)),sy=Math.max(0,Math.min(world.h-H,player.y-H/2));
  ctx.save();ctx.translate(-sx,-sy);
  drawThemedArena(cfg,!!bossEntity?.phase2);
  for(const m of ambientMotes){ctx.fillStyle=`rgba(235,245,190,${.14+.12*Math.sin(m.phase)})`;ctx.beginPath();ctx.arc(m.x,m.y,m.r,0,7);ctx.fill()}
  for(const w of webPools){ctx.fillStyle='rgba(235,232,222,.22)';ctx.beginPath();ctx.arc(w.x,w.y,w.r,0,7);ctx.fill()}
  ctx.fillStyle='#141c16';ctx.fillRect(0,0,world.w,28);ctx.fillRect(0,world.h-28,world.w,28);ctx.fillRect(0,0,28,world.h);ctx.fillRect(world.w-28,0,28,world.h);
  if(zone==='boss_arena'){ctx.fillStyle=bossGateOpen?'#2d4a2b':'#5e2c2c';ctx.fillRect(world.w-32,575,32,200)}
  if(zone==='village'){
    ctx.fillStyle='#78552b';ctx.fillRect(585,635,70,70);ctx.fillStyle='#fff3c4';ctx.font='bold 10.5px system-ui';ctx.textAlign='center';ctx.fillText('LOJA [E]',620,674);
    ctx.fillStyle='#3b4f63';ctx.fillRect(725,635,70,70);ctx.strokeStyle='#9ec5e8';ctx.lineWidth=1.5;ctx.strokeRect(725,635,70,70);ctx.fillStyle='#eef7ff';ctx.fillText('ARMADURA',760,674);
    ctx.fillStyle='#6b4c2a';ctx.fillRect(VILLAGE_SIGN.x-26,VILLAGE_SIGN.y-12,52,24);ctx.fillStyle='#fff';ctx.fillText('PLACA',VILLAGE_SIGN.x,VILLAGE_SIGN.y+4);
    ctx.fillStyle='#4b6d8a';ctx.beginPath();ctx.arc(950,170,20,0,7);ctx.fill();ctx.fillStyle='#fff';ctx.fillText('GUARDA',950,140);
    for(const h of VILLAGE_HOUSES){ctx.fillStyle='#5c4632';ctx.fillRect(h.x,h.y,h.w,h.h);ctx.fillStyle=h.roof;ctx.fillRect(h.x-4,h.y-10,h.w+8,28);ctx.fillStyle='#fff5d6';ctx.fillText(h.label,h.x+h.w/2,h.y+h.h-12)}
    for(const n of VILLAGE_NPCS){ctx.fillStyle=n.color;ctx.beginPath();ctx.arc(n.x,n.y,14,0,7);ctx.fill();ctx.fillStyle='#eff8d5';ctx.fillText(n.name,n.x,n.y-20)}
  } else {
    for(const [ox,oy,ow,oh] of obstacles){ctx.fillStyle='rgba(0,0,0,0.35)';ctx.fillRect(ox+6,oy+10,ow,oh);ctx.fillStyle='#574a38';ctx.fillRect(ox,oy,ow,oh);ctx.strokeStyle='#a89066';ctx.lineWidth=2.2;ctx.strokeRect(ox,oy,ow,oh)}
  }
  if(laserT>0){ctx.save();ctx.strokeStyle='#ff5a36';ctx.lineWidth=14;ctx.beginPath();ctx.moveTo(player.x,player.y);ctx.lineTo(player.x+Math.cos(player.face)*650,player.y+Math.sin(player.face)*650);ctx.stroke();ctx.strokeStyle='#fff3b0';ctx.lineWidth=5;ctx.stroke();ctx.restore()}
  if(radarTrail.length>1){ctx.save();ctx.lineCap='round';for(let i=1;i<radarTrail.length;i++){const p0=radarTrail[i-1],p1=radarTrail[i],a=Math.max(0,p1.t/p1.max);ctx.strokeStyle=`rgba(82,242,156,${a*.55})`;ctx.lineWidth=10*a+3;ctx.beginPath();ctx.moveTo(p0.x,p0.y);ctx.lineTo(p1.x,p1.y);ctx.stroke()}ctx.restore()}
  for(const e of enemies){
    if(e.dead)continue;ctx.save();ctx.translate(e.x,e.y);
    if(e.boss)drawBossBody(e);
    else{
      const hoverY=Math.sin(e.wingPhase*.15)*4;ctx.fillStyle='rgba(0,0,0,0.26)';ctx.beginPath();ctx.ellipse(0,17,11.5,5.5,0,0,7);ctx.fill();ctx.translate(0,hoverY);ctx.rotate(e.face);
      drawArticulatedLegs(3,18,e.wingPhase*.35,'#1c1712',2.3);ctx.fillStyle=e.hit>0?'#fff':'#f2c138';ctx.beginPath();ctx.ellipse(-2,0,14.5,9.5,0,0,7);ctx.fill();
      ctx.fillStyle='#1f1d18';ctx.fillRect(-10,-7.5,3.5,15);ctx.fillRect(-3,-9,3.5,18);ctx.fillRect(4,-7.5,3.5,15);
      const flap=Math.sin(e.wingPhase)*.55;ctx.fillStyle='rgba(235,248,255,0.72)';
      for(const s of [-1,1]){ctx.save();ctx.translate(2,s*5);ctx.rotate(s*(.6-flap));ctx.beginPath();ctx.ellipse(0,s*10.5,5.5,12.5,0,0,7);ctx.fill();ctx.restore()}
    }
    ctx.restore();
  }
  for(const q of projectiles){ctx.fillStyle=q.kind==='playerBomb'?'#ff8c42':'#e5e0d4';ctx.beginPath();ctx.arc(q.x,q.y,5,0,7);ctx.fill()}
  for(const q of particles){ctx.fillStyle=q.c;ctx.beginPath();ctx.arc(q.x,q.y,3,0,7);ctx.fill()}
  if(remotePlayer)drawBeetleEntity(remotePlayer,true);
  drawBeetleEntity(player,false);
  ctx.restore();

  if(tigerRadarT>0){
    const px=player.x-sx,py=player.y-sy,sweep=(performance.now()*.004)%(Math.PI*2),maxR=Math.hypot(W,H)*.65;
    ctx.save();ctx.fillStyle='rgba(3,12,8,0.72)';ctx.fillRect(0,0,W,H);
    ctx.strokeStyle='rgba(82,242,156,0.35)';ctx.lineWidth=2;ctx.beginPath();ctx.moveTo(px,py);ctx.lineTo(px+Math.cos(sweep)*maxR,py+Math.sin(sweep)*maxR);ctx.stroke();
    ctx.fillStyle='rgba(82,242,156,0.36)';ctx.strokeStyle='#52f29c';ctx.lineWidth=1.5;
    for(const [ox,oy,ow,oh] of obstacles){const rx=ox-sx,ry=oy-sy;if(rx+ow<0||ry+oh<0||rx>W||ry>H)continue;ctx.fillRect(rx,ry,ow,oh);ctx.strokeRect(rx,ry,ow,oh)}
    for(const e of enemies){if(e.dead)continue;const ex=e.x-sx,ey=e.y-sy;if(ex<-30||ey<-30||ex>W+30||ey>H+30)continue;ctx.fillStyle=e.boss?'#ff4d6d':'#ffd166';ctx.beginPath();ctx.arc(ex,ey,e.boss?6:3.5,0,7);ctx.fill()}
    const margin=26;
    for(const e of enemies){if(e.dead)continue;const ex=e.x-sx,ey=e.y-sy;if(ex>=0&&ex<=W&&ey>=0&&ey<=H)continue;const ang=Math.atan2(ey-py,ex-px),cos=Math.cos(ang),sin=Math.sin(ang);const tx=cos!==0?((cos>0?(W-margin-px):(margin-px))/cos):Infinity,ty=sin!==0?((sin>0?(H-margin-py):(margin-py))/sin):Infinity,t=Math.max(0,Math.min(tx,ty));const ix=Math.max(margin,Math.min(W-margin,px+cos*t)),iy=Math.max(margin,Math.min(H-margin,py+sin*t)),size=e.boss?12:8;ctx.save();ctx.translate(ix,iy);ctx.rotate(ang);ctx.fillStyle=e.boss?'#ff4d6d':'#ffd166';ctx.beginPath();ctx.moveTo(size,0);ctx.lineTo(-size*.75,-size*.65);ctx.lineTo(-size*.4,0);ctx.lineTo(-size*.75,size*.65);ctx.closePath();ctx.fill();ctx.restore()}
    ctx.restore();
  }
  drawMinimap();
}

let last=performance.now();
function loop(t){const dt=Math.min(.033,(t-last)/1000);last=t;update(dt);draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);

startBtn.onclick=()=>beginGame(false,false);
document.getElementById('enterVillageFromMenu').onclick=()=>beginGame(false,true);
restart.onclick=()=>beginGame(true,false);
document.getElementById('muteBtn').onclick=()=>{initAudio();muted=!muted;document.getElementById('muteBtn').textContent=muted?'Mudo':'Som'};
document.getElementById('fsBtn').onclick=async()=>{try{if(!document.fullscreenElement)await document.documentElement.requestFullscreen();else await document.exitFullscreen()}catch(_){}};
document.getElementById('villageBtn').onclick=()=>{if(!started){beginGame(false,true);return}if(zone==='village')loadBossArena(bossIdx);else loadVillage()};
document.getElementById('charMenuBtn').onclick=()=>charOpen?closeAllModals():openCharMenu();
document.getElementById('mpBtn').onclick=()=>mpOpen?closeAllModals():openMpModal();
document.getElementById('hostRoomBtn').onclick=hostRoom;document.getElementById('joinRoomBtn').onclick=joinRoom;document.getElementById('leaveRoomBtn').onclick=leaveRoom;
document.getElementById('closeMp').onclick=closeAllModals;document.getElementById('closeChar').onclick=closeAllModals;document.getElementById('closeInv').onclick=closeAllModals;document.getElementById('closeShop').onclick=closeAllModals;document.getElementById('closeArmor').onclick=closeAllModals;
document.getElementById('openShopFromInv').onclick=openShop;
document.getElementById('resetSaveBtn').onclick=()=>{clearSave();reset(false,false);started=true};
document.getElementById('stayTrain').onclick=()=>{closeAllModals();spawnBees([[460,560],[1460,560]],50,22)};
document.getElementById('goGarden').onclick=()=>{closeAllModals();gardenGateUnlocked=true;playSfx('gate')};

addEventListener('keydown',e=>{if(!started&&e.key!=='Enter')beginGame(false,false);keys[e.key]=true;if(e.key===' '){e.preventDefault();dash()}if(e.key.toLowerCase()==='j')attack();if(e.key.toLowerCase()==='q')useSpecial();if(e.key.toLowerCase()==='h')useHeal();if(e.key.toLowerCase()==='e')interact();if(e.key.toLowerCase()==='c'){charOpen?closeAllModals():openCharMenu()}if(e.key==='Shift'){lock=true;updateLockBtn()}});
addEventListener('keyup',e=>{keys[e.key]=false;if(e.key==='Shift'){lock=false;updateLockBtn()}});
document.querySelector('#dash').addEventListener('pointerdown',e=>{e.preventDefault();dash()});
const atkBtn=document.querySelector('#attack');atkBtn.addEventListener('pointerdown',e=>{e.preventDefault();attackHeld=true;attack()});['pointerup','pointercancel','pointerleave'].forEach(ev=>atkBtn.addEventListener(ev,()=>{attackHeld=false}));
specialBtn.addEventListener('pointerdown',e=>{e.preventDefault();useSpecial()});
lockBtn.addEventListener('pointerdown',e=>{e.preventDefault();lock=!lock;updateLockBtn()});
healBtn.addEventListener('pointerdown',e=>{e.preventDefault();useHeal()});
document.querySelector('#interactBtn').addEventListener('pointerdown',e=>{e.preventDefault();interact()});
document.querySelector('#invBtn').addEventListener('pointerdown',e=>{e.preventDefault();invOpen?closeAllModals():openInventory()});

const pad=document.querySelector('#pad'),knob=document.querySelector('#knob');
function updateJoy(cx0,cy0){if(!started)beginGame(false,false);const r=pad.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;let dx=cx0-cx,dy=cy0-cy,dist=Math.hypot(dx,dy),max=38;if(dist>max){dx=dx/dist*max;dy=dy/dist*max}joy.x=dx/max;joy.y=dy/max;const k=(pad.clientWidth-knob.offsetWidth)/2;knob.style.left=(k+dx)+'px';knob.style.top=(k+dy)+'px'}
function resetJoy(){joy={x:0,y:0};const k=(pad.clientWidth-knob.offsetWidth)/2;knob.style.left=k+'px';knob.style.top=k+'px'}
pad.addEventListener('touchstart',e=>{e.preventDefault();const t=e.changedTouches[0];updateJoy(t.clientX,t.clientY)},{passive:false});
pad.addEventListener('touchmove',e=>{e.preventDefault();for(let t of e.changedTouches)updateJoy(t.clientX,t.clientY)},{passive:false});
['touchend','touchcancel'].forEach(ev=>pad.addEventListener(ev,resetJoy));

if('serviceWorker' in navigator){window.addEventListener('load',()=>{navigator.serviceWorker.register('./service-worker.js').catch(()=>{})})}
})();
</script>
</body>
</html>
