<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>The Sites Services</title>
<meta name="claude:search" content="Tela inicial do site da empresa The Sites Services. Fundo preto com o nome da empresa em fonte serifada branca, empilhado e centralizado, e um botão ENTRAR com borda brilhante. Página de abertura minimalista, também chamada de intro ou splash. Depois de entrar, mostra um painel com menu lateral (Painel inicial, Desenvolvimento, Sites finalizados, Salários) e um traço vertical no item atual. O painel inicial explica a função de scripters, idealistas e designers. A aba Desenvolvimento descreve o acompanhamento de projetos. A aba Sites finalizados descreve o registro de sites entregues. A aba Salários descreve o registro de pagamentos.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500&family=EB+Garamond:wght@500&display=swap" rel="stylesheet">
<style>
  :root {
    color-scheme: dark;
    --bg: #000;
    --fg: #fff;
    --glow: rgba(255, 255, 255, .55);
    --serif: "Cormorant Garamond", "Cormorant", Garamond, "Times New Roman", serif;
    --text: "EB Garamond", Garamond, Georgia, "Times New Roman", serif;
    box-sizing: border-box;
    padding-top: env(safe-area-inset-top, 0px);
    padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  html { scroll-padding-top: env(safe-area-inset-top, 0px); height: 100%; }
  *, *::before, *::after { box-sizing: inherit; }
  body {
    margin: 0;
    height: 100%;
    background: var(--bg);
    color: var(--fg);
    font-family: var(--serif);
  }
  .view {
    min-height: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: clamp(2.5rem, 9vh, 5rem);
    padding: 2rem 1.25rem;
    text-align: center;
  }
  .view[hidden] { display: none; }

  h1 {
    margin: 0;
    font-weight: 500;
    font-size: clamp(2.4rem, 7vw, 4.2rem);
    line-height: 1.22;
    letter-spacing: .01em;
  }
  h1 span { display: block; }

  .btn {
    appearance: none;
    background: transparent;
    color: var(--fg);
    font-family: var(--serif);
    font-size: 1rem;
    font-weight: 500;
    letter-spacing: .12em;
    padding: .8rem 2.6rem;
    border: 1.5px solid var(--fg);
    border-radius: 10px;
    cursor: pointer;
    box-shadow: 0 0 6px var(--glow), 0 0 16px rgba(255,255,255,.25), inset 0 0 6px rgba(255,255,255,.18);
    transition: box-shadow .25s ease, transform .15s ease;
  }
  .btn:hover { box-shadow: 0 0 10px var(--glow), 0 0 28px rgba(255,255,255,.4), inset 0 0 10px rgba(255,255,255,.28); }
  .btn:active { transform: scale(.97); }
  .btn:focus-visible { outline: 2px solid var(--fg); outline-offset: 5px; }

  /* um único momento de entrada */
  @keyframes in { from { opacity: 0; } to { opacity: 1; } }
  @media (prefers-reduced-motion: reduce) {
    #intro { animation: none; }
    .btn { transition: none; }
  }

  .panel { min-height: 100%; display: grid; grid-template-columns: 15rem 1fr; }
  .panel[hidden] { display: none; }
  .panel nav { padding: 2.5rem 0 2rem 1.5rem; }
  .panel nav a {
    display: block;
    position: relative;
    margin-right: 1.5rem;
    padding: .95rem 1rem .95rem 1.1rem;
    color: var(--fg);
    text-decoration: none;
    font-size: 1.05rem;
    line-height: 1.3;
    border-bottom: 1px solid rgba(255, 255, 255, .35);
  }
  .panel nav a::before {
    content: "";
    position: absolute;
    left: 0;
    top: 50%;
    width: 2px;
    height: 1.4em;
    background: var(--fg);
    transform: translateY(-50%) scaleY(0);
    transition: transform .2s ease;
  }
  .panel nav a.on::before { transform: translateY(-50%) scaleY(1); }
  .panel nav a:hover { opacity: .8; }
  .panel nav a:focus-visible { outline: 2px solid var(--fg); outline-offset: 2px; }
  .panel section { padding: 2.5rem 2rem; }
  .panel h2 { margin: 0 0 1rem; font-weight: 500; font-size: 2rem; }
  .panel section p { margin: 0; opacity: .7; font-size: 1.15rem; }
  @media (max-width: 640px) {
    .panel { grid-template-columns: 1fr; }
    .panel nav { padding: 1.5rem 1rem 0; }
    .panel nav a { margin-right: 0; }
    .panel section { padding: 2rem 1.25rem; }
  }
  @media (prefers-reduced-motion: reduce) { .panel nav a::before { transition: none; } }

  [hidden] { display: none !important; }
  .roles {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.5fr);
    grid-template-areas: "scr intro" "scr ide" "scr des";
    gap: 1.25rem;
    max-width: 62rem;
    margin-top: 1.5rem;
  }
  .box { border: 2px solid var(--fg); padding: 1.25rem 1.5rem; }
  .box.intro { grid-area: intro; }
  .box.idealistas { grid-area: ide; }
  .box.designers { grid-area: des; }
  .box.scripters { grid-area: scr; }
  .box h3 { margin: 0 0 .5rem; font-weight: 500; font-size: 1.6rem; line-height: 1.25; }
  .box ul { margin: 0; padding: 0; list-style: none; }
  .box li { padding: .8rem 0; font-size: 1.2rem; font-weight: 500; line-height: 1.45; }
  .box li + li { border-top: 1px solid rgba(255, 255, 255, .3); }
  .box p.lead { margin: 0; opacity: 1; font-size: 1.35rem; font-weight: 500; line-height: 1.4; }
  .who { display: grid; grid-template-columns: repeat(auto-fit, minmax(9rem, 1fr)); gap: 1rem; margin-top: 1rem; }
  .who li { padding: 0 0 0 .8rem; border-left: 2px solid var(--fg); border-top: 0 !important; }
  .who strong { display: block; font-size: 1.3rem; font-weight: 500; }
  .roles.single { grid-template-columns: minmax(0, 28rem); grid-template-areas: none; justify-content: end; max-width: none; }
  @media (min-width: 641px) { .roles.single { margin-right: -1rem; } }
  .roles.single > .box { grid-area: auto; }
  @media (max-width: 900px) {
    .roles { grid-template-columns: 1fr; grid-template-areas: none; }
    .roles > .box { grid-area: auto; }
  }

  /* acabamento e animações */
  body::before {
    content: ""; position: fixed; inset: -10%; z-index: -1; pointer-events: none;
    background: radial-gradient(48rem 34rem at 18% 12%, rgba(255,255,255,.08), transparent 62%), radial-gradient(44rem 34rem at 86% 92%, rgba(255,255,255,.06), transparent 62%);
    animation: drift 16s ease-in-out infinite alternate;
  }
  @keyframes drift { to { transform: translate3d(-3%, 2%, 0) scale(1.08); } }
  @keyframes rise { from { opacity: 0; transform: translateY(14px); filter: blur(6px); } to { opacity: 1; transform: none; filter: none; } }
  @keyframes fade { from { opacity: 0; } to { opacity: 1; } }
  @keyframes titleIn { from { opacity: 0; transform: translateY(24px); letter-spacing: .3em; filter: blur(8px); } to { opacity: 1; transform: none; letter-spacing: .01em; filter: none; } }
  @keyframes line { to { width: 9rem; } }
  @keyframes ring { 0% { opacity: .7; transform: scale(1); } 100% { opacity: 0; transform: scale(1.18, 1.55); } }

  #intro { transition: opacity .45s ease, transform .45s ease; }
  #intro.leaving { opacity: 0; transform: scale(1.03); }
  #intro h1 span { animation: titleIn 1.1s cubic-bezier(.2,.7,.2,1) backwards; }
  #intro h1 span:nth-child(1) { animation-delay: .2s; }
  #intro h1 span:nth-child(2) { animation-delay: .4s; }
  #intro h1 span:nth-child(3) { animation-delay: .6s; }
  #intro h1::after {
    content: ""; display: block; width: 0; height: 1px; margin: 1.6rem auto 0;
    background: linear-gradient(90deg, transparent, #fff, transparent);
    animation: line 1.4s .9s cubic-bezier(.2,.7,.2,1) forwards;
  }
  #intro .btn { position: relative; animation: rise .9s 1.1s backwards; transition: box-shadow .25s ease, transform .15s ease, letter-spacing .3s ease; }
  #intro .btn::before {
    content: ""; position: absolute; inset: -6px; border: 1px solid rgba(255,255,255,.4); border-radius: 14px;
    pointer-events: none; animation: ring 2.8s 2s ease-out 3;
  }
  #intro .btn:hover { letter-spacing: .2em; }

  .panel:not([hidden]) { animation: fade .6s ease both; }
  .panel:not([hidden]) nav a { animation: rise .6s cubic-bezier(.2,.7,.2,1) backwards; }
  .panel nav a:nth-of-type(2) { animation-delay: .08s; }
  .panel nav a:nth-of-type(3) { animation-delay: .16s; }
  .panel nav a:nth-of-type(4) { animation-delay: .24s; }
  .panel nav a { transition: padding-left .25s ease, opacity .2s ease; }
  .panel nav a:hover { padding-left: 1.5rem; opacity: 1; }
  .swap { animation: rise .6s cubic-bezier(.2,.7,.2,1) backwards; }

  .roles:not([hidden]) .box { animation: rise .7s cubic-bezier(.2,.7,.2,1) backwards; }
  .roles .box:nth-child(2) { animation-delay: .1s; }
  .roles .box:nth-child(3) { animation-delay: .2s; }
  .roles .box:nth-child(4) { animation-delay: .3s; }
  .box { position: relative; overflow: hidden; transition: transform .3s ease, box-shadow .3s ease; }
  .box:hover { transform: translateY(-4px); box-shadow: 0 0 0 1px rgba(255,255,255,.4), 0 14px 44px rgba(255,255,255,.09); }
  .box::before {
    content: ""; position: absolute; inset: 0; pointer-events: none; opacity: 0; transition: opacity .3s ease;
    background: radial-gradient(18rem circle at var(--mx, 50%) var(--my, 50%), rgba(255,255,255,.11), transparent 62%);
  }
  .box:hover::before { opacity: 1; }
  .box ul:not(.who) li { transition: padding-left .25s ease; }
  .box ul:not(.who) li:hover { padding-left: .5rem; }

  /* marca, texto mais legível e fundo das abas */
  .panel nav a, .box li, .who li, .panel section p { font-family: var(--text); }
  .box li { font-size: 1.25rem; }
  .panel nav .brand {
    display: block; width: calc(100% - 1.5rem); margin: 0 0 1rem; padding: 0 0 1.2rem 1.1rem;
    background: none; border: 0; border-bottom: 1px solid rgba(255,255,255,.7);
    color: var(--fg); font-family: var(--serif); font-size: 1.4rem; font-weight: 500;
    line-height: 1.15; text-align: left; cursor: pointer; transition: opacity .2s ease;
  }
  .panel nav .brand:hover { opacity: .75; }
  .panel nav .brand:focus-visible { outline: 2px solid var(--fg); outline-offset: 4px; }
  .panel section { position: relative; }
  .panel section > h2, .panel section > .sub, .panel section > .roles { position: relative; z-index: 1; }
  .panel section .sub { margin-top: -.5rem; }
  .ghost {
    position: absolute; left: 2rem; bottom: 1rem; z-index: 0; max-width: calc(100% - 3rem);
    overflow: hidden; white-space: nowrap; font-family: var(--serif); font-size: clamp(3.5rem, 11vw, 9rem);
    line-height: 1; color: transparent; -webkit-text-stroke: 1px rgba(255,255,255,.1);
    pointer-events: none; user-select: none;
  }
  @media (max-width: 640px) { body::before { animation: none; } }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
    #intro h1::after { width: 9rem; }
  }
</style>
</head>
<body>

<main class="view" id="intro">
  <h1><span>The</span><span>Sites</span><span>Services</span></h1>
  <button class="btn" id="enter" type="button">ENTRAR</button>
</main>

<div class="panel" id="panel" hidden>
  <nav aria-label="Painel">
    <button class="brand" type="button" aria-label="Voltar à tela inicial">The Sites Services</button>
    <a href="#painel">Painel inicial</a>
    <a href="#desenvolvimento">Desenvolvimento</a>
    <a href="#sites-finalizados">Sites finalizados</a>
    <a href="#salarios">Salários</a>
  </nav>
  <section>
    <div class="ghost" id="ghost" aria-hidden="true"></div>
    <h2 id="section-title"></h2>
    <p class="sub" id="sub"></p>
    <p id="empty">Esta seção ainda está vazia.</p>
    <div class="roles" id="home" hidden>
      <div class="box intro">
        <p class="lead">Cada funcionário tem uma função. Veja quem faz o quê:</p>
        <ul class="who">
          <li><strong>Ideias</strong>Os idealistas</li>
          <li><strong>Design</strong>Os designers</li>
          <li><strong>Scripts e sites</strong>Os scripters</li>
        </ul>
      </div>
      <div class="box idealistas">
        <h3>Função dos idealistas</h3>
        <ul>
          <li>Criar ideias para novos projetos.</li>
          <li>Planejar as funcionalidades dos sites.</li>
          <li>Definir como os projetos devem funcionar antes do desenvolvimento.</li>
        </ul>
      </div>
      <div class="box designers">
        <h3>Função dos designers</h3>
        <ul>
          <li>Criar o visual dos sites.</li>
          <li>Organizar menus, botões e páginas.</li>
          <li>Manter o estilo minimalista e profissional.</li>
        </ul>
      </div>
      <div class="box scripters">
        <h3>Função dos scripters</h3>
        <ul>
          <li>Transformar as ideias em sistemas funcionais.</li>
          <li>Desenvolver as funções dos sites.</li>
          <li>Corrigir erros e testar o funcionamento.</li>
          <li>Garantir que tudo funcione corretamente.</li>
        </ul>
      </div>
    </div>
    <div class="roles single" id="dev" hidden>
      <div class="box">
        <h3>Função</h3>
        <ul>
          <li>Mostrar projetos ativos.</li>
          <li>Identificar responsáveis e prazos.</li>
          <li>Acompanhar o progresso de cada projeto.</li>
        </ul>
      </div>
    </div>
    <div class="roles single" id="done" hidden>
      <div class="box">
        <h3>Função</h3>
        <ul>
          <li>Registrar sites entregues.</li>
          <li>Organizar informações dos clientes e datas de entrega.</li>
        </ul>
      </div>
    </div>
    <div class="roles single" id="pay" hidden>
      <div class="box">
        <h3>Função</h3>
        <ul>
          <li>Registrar pagamentos.</li>
          <li>Mostrar valores, datas e situação dos pagamentos.</li>
          <li>Organizar os ganhos dos integrantes.</li>
        </ul>
      </div>
    </div>
  </section>
</div>

<script>
  var intro = document.getElementById('intro');
  var panel = document.getElementById('panel');
  var links = panel.querySelectorAll('nav a');
  var title = document.getElementById('section-title');
  var home = document.getElementById('home');
  var empty = document.getElementById('empty');
  var dev = document.getElementById('dev');
  var done = document.getElementById('done');
  var pay = document.getElementById('pay');
  var sub = document.getElementById('sub');
  var ghost = document.getElementById('ghost');
  var subs = {
    'painel': 'Quem faz o quê na equipe.',
    'desenvolvimento': 'Acompanhamento dos projetos em andamento.',
    'sites-finalizados': 'Registro dos sites já entregues.',
    'salarios': 'Controle dos pagamentos da equipe.'
  };
  var routes = ['painel', 'desenvolvimento', 'sites-finalizados', 'salarios'];
  var current = '';

  function show() {
    var name = current;
    var inside = routes.indexOf(name) !== -1;
    intro.hidden = inside;
    panel.hidden = !inside;
    home.hidden = name !== 'painel';
    dev.hidden = name !== 'desenvolvimento';
    done.hidden = name !== 'sites-finalizados';
    pay.hidden = name !== 'salarios';
    empty.hidden = true;
    ghost.hidden = name === 'painel';
    if (inside) {
      links.forEach(function (a) {
        var on = a.getAttribute('href') === '#' + name;
        a.classList.toggle('on', on);
        if (on) { a.setAttribute('aria-current', 'page'); title.textContent = a.textContent; title.classList.remove('swap'); void title.offsetWidth; title.classList.add('swap'); sub.textContent = subs[name]; ghost.textContent = a.textContent; }
        else { a.removeAttribute('aria-current'); }
      });
    }
    window.scrollTo(0, 0);
  }

  function go(name) {
    if (name === current) return;
    current = name;
    show();
    try { history.pushState({ r: name }, ''); } catch (e) {}
  }
  window.addEventListener('popstate', function (e) { current = (e.state && e.state.r) || ''; show(); });
  document.querySelector('.brand').addEventListener('click', function () { go(''); });

  document.getElementById('enter').addEventListener('click', function () {
    intro.classList.add('leaving');
    setTimeout(function () { intro.classList.remove('leaving'); go('painel'); }, 450);
  });
  document.querySelectorAll('.box').forEach(function (b) {
    b.addEventListener('pointermove', function (e) {
      var r = b.getBoundingClientRect();
      b.style.setProperty('--mx', (e.clientX - r.left) + 'px');
      b.style.setProperty('--my', (e.clientY - r.top) + 'px');
    });
  });
  links.forEach(function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); go(a.getAttribute('href').slice(1)); });
  });

  // o estado fica só na memória: ao abrir ou recarregar, sempre começa na tela inicial
  try { history.replaceState(null, ''); } catch (e) {}
  show();
</script>
</body>
</html>
