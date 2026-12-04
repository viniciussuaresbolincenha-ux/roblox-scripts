<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>EX</title>
<style>
:root{--bg:#174486;--bg2:#13386e;--bg3:#0f2c57;--pur:#7d5dd9;--acc:#beaeec;--text:#eef1fb;--muted:#b9c6e4;--ok:#8be8b4;--bad:#ffa3b1;--line:rgba(177,158,232,.35);
--mg:linear-gradient(135deg,#9e86e2,#beaeec 55%,#9e86e2);
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
:root[data-theme="light"]{--bg:#174486}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--bg:#174486}}
:root[data-theme="dark"]{--bg:#174486}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;margin:0}
html,body{height:100%}
body{background:var(--bg);color:var(--text);font-family:"Cormorant Garamond",Georgia,serif;overflow:hidden}
button,input,textarea{font:inherit}
.sans{font-family:"Manrope",system-ui,-apple-system,"Segoe UI",sans-serif}
.lg{display:block;border-radius:12px;box-shadow:0 4px 18px rgba(0,0,0,.35)}
#loader{position:fixed;inset:0;z-index:50;display:grid;place-items:center;background:var(--bg);animation:out .8s ease 1.9s forwards}
#loader .lg{width:clamp(96px,22vw,150px);border-radius:24px;animation:pop 1.2s ease both}
@keyframes pop{from{opacity:0;transform:scale(.8)}to{opacity:1;transform:none}}
@keyframes out{to{opacity:0;visibility:hidden}}
#intro{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:clamp(20px,4vh,40px) 20px;
background:radial-gradient(ellipse 75% 60% at 50% 46%,var(--bg) 0%,var(--bg2) 100%);transition:opacity .6s,visibility .6s}
#intro.gone{opacity:0;visibility:hidden}
#intro .lg{width:60px}
.stage{position:relative;flex:1;width:100%;max-width:560px;min-height:200px}
.stage canvas{position:absolute;inset:0;width:100%;height:100%;display:block}
.glow{position:absolute;left:50%;top:50%;width:70%;aspect-ratio:1;transform:translate(-50%,-50%);border-radius:50%;background:radial-gradient(circle,rgba(177,158,232,.3),transparent 65%);animation:pulse 4s ease-in-out infinite;pointer-events:none}
@keyframes pulse{50%{opacity:.55;transform:translate(-50%,-50%) scale(1.12)}}
.cta,.row{display:flex;gap:12px;flex-wrap:wrap;justify-content:center}
.btn{min-width:160px;padding:15px 34px;border-radius:2px;cursor:pointer;font-size:15px;font-weight:700;letter-spacing:.04em;transition:transform .2s,box-shadow .2s,background-position .4s;border:1px solid var(--acc);color:var(--text);background:transparent}
.btn:focus-visible{outline:2px solid var(--text);outline-offset:3px}
.btn.fill{background:var(--mg);background-size:220% 100%;color:#0c1f40;border-color:transparent}
.btn.fill:hover{background-position:100% 0;box-shadow:0 0 28px rgba(177,158,232,.5);transform:translateY(-2px)}
.btn.line:hover{background:rgba(177,158,232,.15);transform:translateY(-2px)}
.btn:disabled{opacity:.45;cursor:not-allowed;transform:none!important;box-shadow:none!important}
.sm{min-width:0;padding:10px 20px}
#modal,#sell{position:fixed;inset:0;z-index:30;display:none;place-items:center;background:rgba(5,15,35,.65);backdrop-filter:blur(6px);padding:20px}
#modal.open,#sell.open{display:grid}
.card{width:100%;max-width:400px;max-height:94vh;overflow:auto;padding:30px 28px;background:linear-gradient(160deg,var(--bg2),var(--bg3));border:1px solid var(--line);box-shadow:0 20px 60px rgba(0,0,0,.45);color-scheme:dark}
.hd{display:flex;align-items:center;justify-content:space-between;margin-bottom:6px}
.card h2{font-size:30px;font-weight:600;background:var(--mg);-webkit-background-clip:text;background-clip:text;color:transparent}
.age{border:2px solid var(--acc);color:var(--acc);border-radius:6px;padding:2px 8px;font-weight:800;font-size:14px}
.card label{display:block;font-size:13px;color:var(--muted);margin:14px 0 6px}
.card input{width:100%;padding:12px 14px;background:var(--bg3);border:1px solid var(--line);color:var(--text);border-radius:2px}
.card input:focus{outline:none;border-color:var(--acc)}
.card .btn{width:100%;margin-top:20px}
.card .x{background:none;border:0;color:var(--muted);cursor:pointer;margin-top:12px;font-size:14px;width:100%}
.badge{font-size:13px;margin-top:6px;min-height:18px}
.badge.ok{color:var(--ok)}.badge.bad{color:var(--bad)}
.hint{font-size:12px;color:var(--muted);margin-top:6px}
#msg{margin-top:12px;font-size:13px;color:var(--bad);min-height:18px}
#prev{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
#prev div{position:relative}
#prev img{width:64px;height:64px;object-fit:cover;border-radius:3px;border:1px solid var(--line)}
#prev button{position:absolute;top:-6px;right:-6px;width:22px;height:22px;border-radius:50%;border:0;background:var(--acc);color:#0c1f40;cursor:pointer;font-size:14px;line-height:1}
#shop{position:fixed;inset:0;display:none;flex-direction:column;background:linear-gradient(180deg,var(--bg),var(--bg3));padding-top:env(safe-area-inset-top,0px);overflow:auto}
#shop.open{display:flex}
#shop header{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;padding:14px clamp(18px,4vw,48px);border-bottom:1px solid var(--line);background:rgba(0,0,0,.15)}
#shop header .lg{width:42px}
#shop header small{color:var(--muted);font-size:12px}
.empty{flex:1;display:grid;place-content:center;padding:24px}
#grid{display:none;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px;padding:clamp(18px,4vw,48px)}
.item{background:var(--bg2);border:1px solid var(--line);border-radius:6px;overflow:hidden}
.item .main{aspect-ratio:1;width:100%;object-fit:cover;background:var(--bg3);display:block}
.thumbs{display:flex;gap:6px;padding:8px 10px 0}
.thumbs img{width:38px;height:38px;object-fit:cover;border:2px solid transparent;border-radius:3px;cursor:pointer}
.thumbs img:focus-visible{outline:2px solid var(--acc)}
.thumbs img.on{border-color:var(--acc)}
.info{padding:10px 12px 14px}
.ttl{font-size:17px;font-weight:700;line-height:1.3}
.meta{margin-top:6px;font-size:13px;color:var(--muted);word-break:break-all}
#pay,#sup,#cap{position:fixed;inset:0;z-index:30;display:none;place-items:center;background:rgba(5,15,35,.65);backdrop-filter:blur(6px);padding:20px}
#pay.open,#sup.open,#cap.open{display:grid}
#cap{z-index:45;background:rgba(5,15,35,.92)}
.note{margin-top:12px;font-size:13px;color:var(--bad);min-height:18px}
.chips{display:flex;gap:8px;flex-wrap:wrap}
.card label.chip{position:relative;display:inline-block;margin:0}
.chip input{position:absolute;opacity:0;width:1px;height:1px;padding:0}
.chip span{display:inline-block;padding:8px 14px;border:1px solid var(--line);border-radius:20px;cursor:pointer;font-size:14px;background:var(--bg3)}
.chip input:checked+span{background:var(--acc);color:#0c1f40;border-color:var(--acc);font-weight:700}
.chip input:focus-visible+span{outline:2px solid var(--text);outline-offset:2px}
.card textarea{width:100%;padding:12px 14px;background:var(--bg3);border:1px solid var(--line);color:var(--text);border-radius:2px;min-height:90px;resize:vertical}
.card textarea:focus{outline:none;border-color:var(--acc)}
details{margin-top:10px;font-size:14px}
summary{cursor:pointer;font-weight:700}
details p{color:var(--muted);margin-top:6px}
.price{font-size:24px;font-weight:700}
@media (prefers-reduced-motion:reduce){*{animation-duration:.01s!important}}
</style>
</head>
<body>
<div id="loader"><img class="lg" alt="EX"></div>

<main id="intro">
  <span class="age sans" id="ag2" style="position:absolute;top:calc(20px + env(safe-area-inset-top,0px));left:16px"></span>
  <button class="btn line sm sans" id="bSup0" style="position:absolute;top:calc(14px + env(safe-area-inset-top,0px));right:16px">Suporte</button>
  <img class="lg" alt="EX">
  <div class="stage"><div class="glow"></div><canvas id="gem" aria-label="Dragão 3D"></canvas></div>
  <div class="cta sans">
    <button class="btn fill" id="bLogin">Entrar</button>
    <button class="btn line" id="bGuest">Entrar como visitante</button>
  </div>
</main>

<section id="shop" aria-label="Vitrine">
  <header class="sans">
    <img class="lg" alt="EX">
    <div class="row">
      <small id="saved" role="status"></small><small id="hello"></small>
      <button class="btn line sm" id="bSup">Suporte</button>
      <button class="btn line sm" id="bBack">Voltar</button>
      <button class="btn line sm" id="bLogin2">Entrar</button>
      <button class="btn fill sm" id="bSell">Vender produto</button>
    </div>
  </header>
  <div class="empty" id="empty"><button class="btn fill sans" id="bSell2">Vender produto</button></div>
  <div id="grid"></div>
</section>

<div id="modal" role="dialog" aria-modal="true" aria-label="Entrar">
  <form class="card sans" id="loginForm" novalidate>
    <div class="hd"><h2 id="mt" style="font-family:'Cormorant Garamond',Georgia,serif">Entrar</h2><span class="age" id="ag"></span></div>
    <div id="extra" hidden>
      <label for="nm">Nome completo</label><input id="nm" autocomplete="name" maxlength="60">
      <label for="dob">Data de nascimento</label><input id="dob" type="date" min="1900-01-01" autocomplete="bday">
    </div>
    <label for="em">E-mail (Gmail ou iCloud)</label><input id="em" inputmode="email" autocomplete="email" placeholder="Gmail ou iCloud">
    <div class="badge" id="eb" aria-live="polite"></div>
    <button class="btn fill" type="submit" id="go">Entrar</button>
    <div id="msg" role="status"></div>
    <button class="x" type="button" id="sw">Criar conta</button>
    <button class="x" type="button" id="bClose">Cancelar</button>
  </form>
</div>

<div id="sell" role="dialog" aria-modal="true" aria-label="Vender produto">
  <form class="card sans" id="sellForm">
    <h2 style="font-family:'Cormorant Garamond',Georgia,serif">Vender produto</h2>
    <label for="ph">Fotos (mínimo 2, até 6)</label>
    <input id="ph" type="file" accept="image/*" multiple>
    <div id="prev"></div>
    <div class="hint" id="phHint">Adicione pelo menos 2 fotos (0 de 2).</div>
    <label for="ti">Nome do produto</label>
    <input id="ti" maxlength="80" placeholder="Ex.: Teclado digital 61 teclas">
    <label for="sg">E-mail do vendedor (Gmail ou iCloud)</label>
    <input id="sg" inputmode="email" placeholder="Gmail ou iCloud">
    <div class="badge" id="gb" aria-live="polite"></div>
    <div class="hint">O e-mail aparece no anúncio. A checagem confere só o formato, não se a conta existe.</div>
    <label for="pr">Preço (R$)</label>
    <input id="pr" type="number" min="0.01" step="0.01" inputmode="decimal">
    <button class="btn fill" id="pub" type="submit" disabled>Publicar produto</button>
    <button class="x" type="button" id="sClose">Cancelar</button>
  </form>
</div>

<div id="cap" role="dialog" aria-modal="true" aria-label="Verificação">
  <form class="card sans" id="capForm" novalidate>
    <h2 style="font-family:'Cormorant Garamond',Georgia,serif">Você é humano?</h2>
    <label for="cq" id="cql"></label>
    <input id="cq" inputmode="numeric" autocomplete="off">
    <button class="btn fill" type="submit">Continuar</button>
    <div class="note" id="cmsg" role="status"></div>
  </form>
</div>

<div id="pay" role="dialog" aria-modal="true" aria-label="Pagamento">
  <form class="card sans" id="payForm">
    <h2 style="font-family:'Cormorant Garamond',Georgia,serif">Pagamento</h2>
    <p id="psum" style="margin-top:8px;font-size:15px"></p>
    <label>Forma de pagamento</label>
    <div class="chips">
      <label class="chip"><input type="radio" name="pm" value="Pix" checked><span>Pix</span></label>
      <label class="chip"><input type="radio" name="pm" value="Cartão"><span>Cartão</span></label>
      <label class="chip"><input type="radio" name="pm" value="Boleto"><span>Boleto</span></label>
    </div>
    <button class="btn fill" type="submit">Pagar</button>
    <div class="note" id="pmsg" role="status"></div>
    <button class="x" type="button" id="pClose">Fechar</button>
  </form>
</div>

<div id="sup" role="dialog" aria-modal="true" aria-label="Suporte">
  <form class="card sans" id="supForm" novalidate>
    <h2 style="font-family:'Cormorant Garamond',Georgia,serif">Suporte</h2>
    <details><summary>Como vendo um produto?</summary><p>Entre ou crie uma conta, toque em Vender produto e envie 2 fotos, o nome, o preço e o seu e-mail (Gmail ou iCloud).</p></details>
    <details><summary>Como entro?</summary><p>Em Entrar, informe só o seu e-mail (Gmail ou iCloud). Na primeira vez, toque em Criar conta.</p></details>
    <details><summary>Qual é a idade mínima?</summary><p id="faqAge"></p></details>
    <label for="sgm">Seu e-mail (Gmail ou iCloud)</label><input id="sgm" inputmode="email">
    <label for="sas">Assunto</label><input id="sas" maxlength="80">
    <label for="smm">Mensagem</label><textarea id="smm" maxlength="800"></textarea>
    <button class="btn fill" type="submit">Enviar mensagem</button>
    <div class="note" id="smsg" role="status"></div>
    <button class="x" type="button" id="supClose">Fechar</button>
  </form>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function(){
var LOGO='data:image/png;base64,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',MIN_AGE=16,$=function(i){return document.getElementById(i)};
Array.prototype.forEach.call(document.querySelectorAll('.lg'),function(i){i.src=LOGO});
$('ag').textContent=MIN_AGE+'+';
function ld(k,d){try{return JSON.parse(localStorage.getItem(k))||d}catch(e){return d}}
var items=ld('ex_items2',[]),accts=ld('ex_accts',{}),user=ld('ex_user',null),photos=[],mode='in',pend=false;
function save(){try{localStorage.setItem('ex_items2',JSON.stringify(items));localStorage.setItem('ex_accts',JSON.stringify(accts));
  if(user)localStorage.setItem('ex_user',JSON.stringify(user));else localStorage.removeItem('ex_user');return true}catch(e){return false}}
function stamp(ok){$('saved').textContent=ok?'Salvo às '+new Date().toLocaleTimeString('pt-BR'):'Não foi possível salvar'}
setInterval(function(){stamp(save())},10000);

function gm(v){v=v.trim().toLowerCase();var m=v.match(/^([^@]+)@(gmail\.com|googlemail\.com|icloud\.com|me\.com|mac\.com)$/);
  if(!m)return v.indexOf('@')<0?'Digite o e-mail completo, com @gmail.com ou @icloud.com.':'O e-mail precisa terminar em @gmail.com ou @icloud.com.';
  var l=m[1],ic=/^(icloud|me|mac)\./.test(m[2]);
  if(l.indexOf('+')>-1)return 'Use o endereço principal, sem o sinal +.';
  if(!(ic?/^[a-z0-9._-]+$/:/^[a-z0-9.]+$/).test(l))return ic?'Só letras, números, ponto, _ e - antes do @.':'Só letras, números e pontos antes do @.';
  if(ic?(l.length<3||l.length>64):(l.length<6||l.length>30))return ic?'Antes do @ precisa ter de 3 a 64 caracteres.':'Antes do @ precisa ter de 6 a 30 caracteres.';
  if(l[0]==='.'||l[l.length-1]==='.'||l.indexOf('..')>-1)return 'Sem ponto no começo, no fim ou dois seguidos.';
  return ''}
function bind(inp,bd,cb){function f(){var v=inp.value.trim(),e=gm(v);bd.className='badge '+(!v?'':e?'bad':'ok');
  bd.textContent=!v?'':e?'✕ '+e:'✓ Formato de e-mail válido';if(cb)cb()}inp.addEventListener('input',f);return f}
function age(d){var p=d.split('-');if(p.length<3)return NaN;var n=new Date(),a=n.getFullYear()-p[0],m=n.getMonth()+1-p[1];
  if(m<0||(m===0&&n.getDate()<+p[2]))a--;return a}

var modal=$('modal'),intro=$('intro'),shop=$('shop'),sell=$('sell'),msg=$('msg');
function setMode(m){mode=m;var up=m==='up';$('extra').hidden=!up;$('nm').required=up;$('dob').required=up;
  $('mt').textContent=up?'Criar conta':'Entrar';$('go').textContent=up?'Criar conta':'Entrar';$('sw').textContent=up?'Já tenho conta':'Criar conta';
  msg.textContent=''}
function openM(m){setMode(m||'in');modal.classList.add('open');setTimeout(function(){(m==='up'?$('nm'):$('em')).focus()},50)}
function closeM(){modal.classList.remove('open')}
function closeS(){sell.classList.remove('open')}
function chk(){$('pub').disabled=photos.length<2||!$('ti').value.trim()||!!gm($('sg').value)||!(parseFloat($('pr').value)>0)}
var fe=bind($('em'),$('eb')),fg=bind($('sg'),$('gb'),chk);
function openS(){
  if(!user){pend=openS;openM('in');msg.textContent='Entre ou crie uma conta para vender.';return}
  sell.classList.add('open');if(!$('sg').value){$('sg').value=user.g;fg()}chk()}
function auth(){$('hello').textContent=user?'Olá, '+user.n.split(' ')[0]:'';$('bLogin2').textContent=user?'Sair':'Entrar'}
function login(g,n){user={g:g,n:n};save();closeM();intro.classList.add('gone');shop.classList.add('open');auth();render();if(pend){var f=pend;pend=false;f()}}

$('bLogin').onclick=function(){openM('in')};
$('bLogin2').onclick=function(){if(user){user=null;save();auth();closeS()}else openM('in')};
$('bClose').onclick=closeM;$('sClose').onclick=closeS;$('bSell').onclick=openS;$('bSell2').onclick=openS;
$('sw').onclick=function(){setMode(mode==='in'?'up':'in')};
modal.addEventListener('click',function(e){if(e.target===modal)closeM()});
sell.addEventListener('click',function(e){if(e.target===sell)closeS()});
document.addEventListener('keydown',function(e){if(e.key==='Escape'){closeM();closeS();['pay','sup'].forEach(function(id){$(id).classList.remove('open')})}});
$('bGuest').onclick=function(){intro.classList.add('gone');shop.classList.add('open')};
$('bBack').onclick=function(){shop.classList.remove('open');intro.classList.remove('gone')};
$('dob').max=new Date().toISOString().slice(0,10);

$('loginForm').addEventListener('submit',function(e){
  e.preventDefault();var g=$('em').value.trim().toLowerCase(),er=gm(g),ac=accts[g];
  if(er){msg.textContent=er;return}
  if(mode==='in'){
    if(!ac){msg.textContent='Conta não encontrada. Toque em “Criar conta”.';return}
    login(g,ac.n);return}
  if(!$('nm').value.trim()){msg.textContent='Informe seu nome completo.';return}
  var a=age($('dob').value);
  if(isNaN(a)||a<0||a>120){msg.textContent='Informe uma data de nascimento válida.';return}
  if(a<MIN_AGE){msg.textContent='A idade mínima para usar o EX é '+MIN_AGE+' anos.';return}
  if(ac){msg.textContent='Esse e-mail já tem conta. Toque em “Já tenho conta”.';return}
  accts[g]={n:$('nm').value.trim()};login(g,accts[g].n)});

function drawPrev(){
  var p=$('prev');p.textContent='';
  photos.forEach(function(src,i){
    var d=document.createElement('div'),im=document.createElement('img'),b=document.createElement('button');
    im.src=src;im.alt='Foto '+(i+1);b.type='button';b.textContent='×';b.setAttribute('aria-label','Remover foto '+(i+1));
    b.onclick=function(){photos.splice(i,1);drawPrev()};
    d.appendChild(im);d.appendChild(b);p.appendChild(d)});
  $('phHint').textContent=photos.length<2?'Adicione pelo menos 2 fotos ('+photos.length+' de 2).':photos.length+' fotos adicionadas.';
  chk()}
function shrink(file){return new Promise(function(res){
  var r=new FileReader();
  r.onload=function(){var im=new Image();
    im.onload=function(){var s=Math.min(1,700/Math.max(im.width,im.height)),c=document.createElement('canvas');
      c.width=Math.round(im.width*s);c.height=Math.round(im.height*s);
      c.getContext('2d').drawImage(im,0,0,c.width,c.height);res(c.toDataURL('image/jpeg',.78))};
    im.onerror=function(){res(null)};im.src=r.result};
  r.onerror=function(){res(null)};r.readAsDataURL(file)})}
$('ph').addEventListener('change',function(){
  var inp=this,files=Array.prototype.slice.call(inp.files,0,6-photos.length);
  Promise.all(files.map(shrink)).then(function(r){r.forEach(function(x){if(x&&photos.length<6)photos.push(x)});inp.value='';drawPrev()})});
$('ti').addEventListener('input',chk);$('pr').addEventListener('input',chk);

function el(tag,cls,txt){var n=document.createElement(tag);if(cls)n.className=cls;if(txt!=null)n.textContent=txt;return n}
function render(){
  var g=$('grid');g.textContent='';
  $('empty').style.display=items.length?'none':'grid';
  g.style.display=items.length?'grid':'none';
  $('bSell').style.display=items.length?'':'none';
  items.forEach(function(it){
    var a=el('article','item sans'),m=el('img','main'),th=el('div','thumbs'),inf=el('div','info');
    m.src=it.f[0];m.alt=it.t;a.appendChild(m);
    it.f.forEach(function(s,i){
      var t=el('img',i?'':'on');t.src=s;t.alt='Foto '+(i+1)+' de '+it.t;t.tabIndex=0;
      t.onclick=function(){m.src=s;Array.prototype.forEach.call(th.children,function(x){x.className=''});t.className='on'};
      t.onkeydown=function(e){if(e.key==='Enter')t.onclick()};
      th.appendChild(t)});
    a.appendChild(th);
    if(it.p)inf.appendChild(el('div','price',brl(it.p)));
    inf.appendChild(el('div','ttl',it.t));
    inf.appendChild(el('div','meta','Vendedor: '+it.g));
    var bb=el('button','btn fill sm','Comprar');bb.type='button';bb.disabled=!it.p;bb.style.cssText='width:100%;margin-top:12px';bb.onclick=function(){buy(it)};inf.appendChild(bb);
    a.appendChild(inf);g.appendChild(a)})}
$('sellForm').addEventListener('submit',function(e){
  e.preventDefault();if($('pub').disabled)return;
  items.unshift({t:$('ti').value.trim(),g:$('sg').value.trim().toLowerCase(),p:parseFloat($('pr').value),f:photos.slice()});
  stamp(save());render();closeS();this.reset();photos=[];drawPrev();fg()});
auth();render();

function brl(v){return v.toLocaleString('pt-BR',{style:'currency',currency:'BRL'})}
$('ag2').textContent=MIN_AGE+'+';$('faqAge').textContent=MIN_AGE+' anos.';

/* captcha: só na primeira visita */
var capA=0,capB=0;
function newCap(){capA=2+Math.floor(Math.random()*8);capB=2+Math.floor(Math.random()*8);$('cql').textContent='Quanto é '+capA+' + '+capB+'?';$('cq').value=''}
function human(){try{return localStorage.getItem('ex_human')==='1'}catch(e){return false}}
if(!human()){newCap();$('cap').classList.add('open')}
$('capForm').addEventListener('submit',function(e){
  e.preventDefault();
  if(parseInt($('cq').value,10)===capA+capB){try{localStorage.setItem('ex_human','1')}catch(x){}$('cap').classList.remove('open')}
  else{$('cmsg').textContent='Resposta errada. Tente de novo.';newCap()}});

/* comprar + gateway (ainda sem provedor conectado) */
var GATEWAY=null,pay=$('pay');
function buy(it){
  if(!user){pend=function(){buy(it)};openM('in');msg.textContent='Entre ou crie uma conta para comprar.';return}
  $('psum').textContent=it.t+', '+brl(it.p);$('pmsg').textContent='';pay.classList.add('open')}
$('pClose').onclick=function(){pay.classList.remove('open')};
$('payForm').addEventListener('submit',function(e){
  e.preventDefault();
  $('pmsg').textContent=GATEWAY?'':'Gateway ainda não conectado: nenhum valor foi cobrado e nenhum pedido foi criado.'});

/* suporte */
var sup=$('sup');
function openSup(){$('smsg').textContent='';$('smsg').style.color='';if(user)$('sgm').value=user.g;sup.classList.add('open')}
$('bSup0').onclick=openSup;$('bSup').onclick=openSup;$('supClose').onclick=function(){sup.classList.remove('open')};
$('supForm').addEventListener('submit',function(e){
  e.preventDefault();var m=$('smsg'),er=gm($('sgm').value);m.style.color='';
  if(er){m.textContent=er;return}
  if(!$('smm').value.trim()){m.textContent='Escreva sua mensagem.';return}
  var tx=ld('ex_tix',[]);tx.push({g:$('sgm').value.trim().toLowerCase(),s:$('sas').value.trim(),m:$('smm').value.trim(),d:Date.now()});
  try{localStorage.setItem('ex_tix',JSON.stringify(tx))}catch(x){}
  this.reset();m.style.color='var(--ok)';m.textContent='Mensagem registrada neste navegador. Ainda não existe envio para uma equipe.'});

if(!window.THREE){return}
var CT=[[0,[601,31,600,34,609,60,629,93,654,123,676,144,702,165,708,172,705,173,679,162,672,161,655,154,624,145,593,139,564,136,514,136,476,142,446,152,411,170,401,179,402,182,420,182,427,180,487,181,508,186,521,187,552,197,564,204,560,207,550,208,510,219,475,233,470,237,453,244,425,260,381,292,352,320,340,334,318,366,308,387,301,416,304,416,313,408,315,404,331,389,369,363,401,350,427,344,431,347,416,370,396,416,388,447,386,470,386,490,389,517,399,549,408,567,412,571,414,570,415,543,417,532,426,500,440,475,451,463,453,463,467,491,480,510,501,531,526,549,548,559,576,569,590,571,611,577,747,593,795,604,824,614,845,623,862,633,874,642,890,658,899,677,899,698,889,717,871,731,849,738,819,739,786,732,765,722,714,690,679,672,659,666,654,663,640,660,601,655,559,656,523,663,499,672,475,686,471,690,470,694,474,696,501,696,540,704,548,708,549,711,543,714,504,723,469,735,454,742,421,761,391,786,366,815,345,855,336,886,335,925,337,929,340,929,355,904,365,892,382,876,398,865,407,862,411,867,414,886,420,902,429,920,438,932,465,959,476,967,503,981,536,992,579,999,611,1000,681,996,724,998,768,1007,773,1010,788,1014,818,1030,822,1030,824,1028,822,1017,811,1001,801,990,777,970,742,951,737,950,731,946,697,936,660,930,653,927,625,923,597,916,557,902,535,890,517,875,507,858,506,842,513,826,526,813,540,806,560,800,577,798,612,798,655,803,762,831,809,837,855,836,887,831,917,822,946,809,961,800,979,786,1001,763,1011,748,1022,724,1026,705,1027,677,1022,648,1009,621,987,594,971,580,945,562,908,543,854,523,822,516,815,513,809,513,757,501,738,499,727,495,682,486,680,484,666,481,630,468,611,458,591,444,574,427,562,407,557,394,555,383,555,368,559,350,567,333,581,316,600,301,621,291,651,285,679,286,708,291,735,300,758,311,762,315,762,318,753,328,734,341,732,344,734,349,749,356,793,368,846,372,871,372,915,377,940,383,957,391,971,401,982,414,989,433,989,447,987,456,991,461,1000,461,1024,449,1043,434,1058,418,1075,395,1090,364,1096,344,1097,313,1094,307,1090,305,1039,305,999,297,985,290,967,278,955,267,924,231,902,210,839,175,719,115,685,96,643,68,619,48,603,31]],[1,[823,231,825,229,833,230,844,238,862,246,885,261,905,277,923,295,923,298,920,300,890,297,858,287,836,261,824,237]]],canvas=$('gem'),stage=canvas.parentElement;
var renderer=new THREE.WebGLRenderer({canvas:canvas,alpha:true,antialias:true});
renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
var scene=new THREE.Scene(),camera=new THREE.PerspectiveCamera(35,1,0.1,50);camera.position.set(0,0,8.4);
var group=new THREE.Group();scene.add(group);

var main=CT[0][1],x0=1e9,x1=-1e9,y0=1e9,y1=-1e9,k;
for(k=0;k<main.length;k+=2){x0=Math.min(x0,main[k]);x1=Math.max(x1,main[k]);y0=Math.min(y0,main[k+1]);y1=Math.max(y1,main[k+1])}
var sc=3.7/(y1-y0),cx=(x0+x1)/2,cy=(y0+y1)/2;
function pts(a){var r=[],j;for(j=0;j<a.length;j+=2)r.push(new THREE.Vector2((a[j]-cx)*sc,(cy-a[j+1])*sc));return r}
var shape=new THREE.Shape(pts(main));
CT.slice(1).forEach(function(c){shape.holes.push(new THREE.Path(pts(c[1])))});
var geo=new THREE.ExtrudeGeometry(shape,{depth:.5,bevelEnabled:true,bevelThickness:.06,bevelSize:.03,bevelOffset:-.03,bevelSegments:3,curveSegments:1});
geo.translate(0,0,-.28);
var dragon=new THREE.Mesh(geo,new THREE.MeshPhongMaterial({color:0x7d5dd9,specular:0xffffff,shininess:90}));
group.add(dragon);
CT.slice(1).forEach(function(c){
  var hp=pts(c[1]),ex=0,ey=0;hp.forEach(function(q){ex+=q.x/hp.length;ey+=q.y/hp.length});
  var eg=new THREE.ExtrudeGeometry(new THREE.Shape(hp.map(function(q){return new THREE.Vector2(ex+(q.x-ex)*1.08,ey+(q.y-ey)*1.08)})),{depth:.52,bevelEnabled:false,curveSegments:1});
  eg.translate(0,0,-.28);group.add(new THREE.Mesh(eg,new THREE.MeshBasicMaterial({color:0x000000})))});

scene.add(new THREE.AmbientLight(0x9a90ee,0.75));
var l1=new THREE.PointLight(0xffffff,1.6,40);l1.position.set(4,4,6);scene.add(l1);
var l2=new THREE.PointLight(0xb7a9ff,1.4,40);l2.position.set(-5,-2,5);scene.add(l2);

function size(){var w=stage.clientWidth,h=stage.clientHeight;renderer.setSize(w,h,false);camera.aspect=w/h;camera.updateProjectionMatrix();group.scale.setScalar(Math.max(.55,Math.min(1.1,w/h*1.05)))}
size();window.addEventListener('resize',size);
var mx=0,my=0,reduce=matchMedia('(prefers-reduced-motion: reduce)').matches,t0=performance.now();
window.addEventListener('pointermove',function(e){mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5});
(function loop(now){
  var t=reduce?0:(now-t0)/1000;
  group.rotation.y=Math.sin(t*.7)*.7+mx*.4;
  group.rotation.x=.08+my*.25;
  group.position.y=Math.sin(t*1.2)*.08;
  l1.position.x=Math.cos(t*.9)*5;
  renderer.render(scene,camera);requestAnimationFrame(loop)})(t0);

})();
</script>
</body>
</html>
