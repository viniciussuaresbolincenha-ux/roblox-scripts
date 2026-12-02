<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Maza Ink</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Barlow+Condensed:wght@600;700&family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#191513;--s1:#221d1a;--s2:#2c2622;--line:#3b332d;--tx:#f2ede4;--mut:#a89f92;--ac:#c8a96a;--acink:#1a1208;--hb:rgba(25,21,19,.92);
--script:"Dancing Script","Brush Script MT",cursive;--cond:"Barlow Condensed","Arial Narrow",sans-serif;
color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*,*::before,*::after{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:calc(72px + env(safe-area-inset-top,0px));height:100%}
body{margin:0;background:var(--bg);color:var(--tx);font:400 16px/1.6 "IBM Plex Sans",system-ui,sans-serif}
body.locked{overflow:hidden;height:100%}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--hb);z-index:30}
h1,h2,h3{margin:0;line-height:1.1}
a{color:inherit}
:focus-visible{outline:2px solid var(--ac);outline-offset:3px;border-radius:4px}
.wrap{max-width:1160px;margin:0 auto;padding:0 24px}

/* Intro */
#intro{position:fixed;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:28px;padding:32px;text-align:center;
background:radial-gradient(ellipse at 50% 45%,#2b1a0f 0%,#1a0f09 48%,#0b0604 100%);transition:transform 1.2s cubic-bezier(.77,0,.18,1),opacity 1.2s ease}
#intro.open{transform:translateY(-100%);opacity:0;pointer-events:none}
#intro::before{content:"";position:absolute;inset:18px;border:1px solid rgba(200,169,106,.3);pointer-events:none}
.big{font:700 clamp(72px,19vw,150px)/1.15 var(--script);margin:0;padding:.05em .15em;background:linear-gradient(180deg,#e6d29c,#b8975a);-webkit-background-clip:text;background-clip:text;color:transparent;-webkit-text-fill-color:transparent;animation:rise 1.4s ease both}
.rule{width:min(240px,50vw);height:1px;background:linear-gradient(90deg,transparent,var(--ac),transparent)}
#enter{font:500 14px "IBM Plex Sans",sans-serif;letter-spacing:.3em;text-transform:uppercase;color:var(--ac);background:none;border:1px solid var(--ac);padding:14px 34px;cursor:pointer;transition:background .3s,color .3s}
#enter:hover,#enter:focus-visible{background:var(--ac);color:var(--acink);outline:none}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}

/* Site */
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--hb);backdrop-filter:blur(8px);border-bottom:1px solid var(--line)}
header .wrap{display:flex;align-items:center;justify-content:space-between;height:64px;gap:16px}
.logo{display:flex;align-items:center;gap:10px;text-decoration:none;font:700 30px var(--script);color:var(--ac)}
.mark{width:32px;height:22px;border:2px solid var(--ac);border-radius:5px;display:grid;place-items:center;font:700 11px "IBM Plex Sans",sans-serif;color:var(--ac)}
nav{display:flex;gap:4px}
nav a{text-decoration:none;color:var(--mut);padding:8px 12px;border-radius:8px;font-size:15px;font-weight:500}
nav a:hover{color:var(--tx);background:var(--s1)}
.hero{padding:88px 0 56px}
.hero .wrap{display:grid;grid-template-columns:1.4fr 1fr;gap:48px;align-items:center}
.hero h1{font:700 clamp(52px,8vw,96px)/1.1 var(--script);color:var(--ac)}
.hero p{color:var(--mut);max-width:520px;font-size:18px;margin:20px 0 32px}
.btn{display:inline-block;text-decoration:none;font:600 15px "IBM Plex Sans",sans-serif;padding:12px 22px;border-radius:10px;border:1px solid var(--line);color:var(--tx)}
.btn.pri{background:var(--ac);border-color:var(--ac);color:var(--acink)}
.btn:hover{border-color:var(--ac)}
.plate{justify-self:center;width:min(100%,320px);background:#f4efe6;color:#1c1512;border:5px solid #1c1512;outline:3px solid var(--ac);border-radius:16px;padding:14px 18px 18px;text-align:center;transform:rotate(-4deg);box-shadow:0 18px 40px rgba(0,0,0,.35)}
.plate small{display:block;font:600 13px "IBM Plex Sans",sans-serif;letter-spacing:.2em;color:#6a5f52}
.plate b{display:block;font:700 64px/1.2 var(--script)}
.road{height:4px;margin-top:56px;background:repeating-linear-gradient(90deg,var(--ac) 0 36px,transparent 36px 64px);transform-origin:left;animation:draw 1.4s ease-out both}
@keyframes draw{from{transform:scaleX(0)}to{transform:scaleX(1)}}
section{padding:72px 0}
.head{margin-bottom:32px}
.head h2{font:700 clamp(34px,4.6vw,50px)/1.1 var(--cond);letter-spacing:.01em}
.head p{color:var(--mut);margin:10px 0 0;max-width:560px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:16px}
.card{background:var(--s1);border:1px solid var(--line);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;transition:border-color .3s}
.card:hover{border-color:var(--ac)}
.cover{aspect-ratio:4/3;background:var(--s2);display:grid;place-items:center;color:var(--ac);border-bottom:1px solid var(--line);font:700 64px var(--script)}
.card .b{padding:14px 16px 16px}
.card h3{font:700 22px var(--cond);letter-spacing:.02em}
.card span{font-size:14px;color:var(--mut)}
.about{background:var(--s1);border-block:1px solid var(--line)}
.about p{color:var(--mut);max-width:620px;font-size:18px;margin:0}
footer{padding:36px 0 48px;color:var(--mut);font-size:14px}
footer .wrap{display:flex;flex-wrap:wrap;gap:12px 32px;justify-content:space-between}
footer p{margin:0}
@media (max-width:820px){.hero .wrap{grid-template-columns:1fr;gap:36px}.plate{display:none}.hero{padding-top:56px}section{padding:56px 0}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition-duration:.01s!important}html{scroll-behavior:auto}}
</style>
</head>
<body class="locked">

<section id="intro" aria-label="Introdução" style="padding:32px">
  <h1 class="big">Maza Ink</h1>
  <div class="rule"></div>
  <button id="enter" type="button">Entrar</button>
</section>

<header>
  <div class="wrap">
    <a class="logo" href="#topo" aria-label="Maza Ink, início"><span class="mark">MI</span>Maza Ink</a>
    <nav aria-label="Principal"><a href="#obras">Obras</a><a href="#sobre">Sobre</a></nav>
  </div>
</header>

<main id="topo">
  <div class="hero">
    <div class="wrap">
      <div>
        <h1>Obras de Maza Ink</h1>
        <p>Uma coleção feita à mão, traço a traço, com tinta e paciência. Veja as obras e conheça o trabalho.</p>
        <a class="btn pri" href="#obras">Ver obras</a>
        <a class="btn" href="#sobre">Sobre</a>
      </div>
      <div class="plate" aria-hidden="true"><small>ATELIÊ</small><b>Maza Ink</b></div>
    </div>
    <div class="wrap"><div class="road"></div></div>
  </div>

  <section id="obras" style="padding-top:0">
    <div class="wrap">
      <div class="head"><h2>Obras</h2><p>Uma seleção das peças de Maza Ink.</p></div>
      <div class="grid" id="grid"></div>
    </div>
  </section>

  <section class="about" id="sobre">
    <div class="wrap">
      <div class="head" style="margin-bottom:16px"><h2>Sobre Maza Ink</h2></div>
      <p>Maza Ink reúne as obras em um só lugar, com cuidado em cada detalhe. Cada peça é feita à mão.</p>
    </div>
  </section>
</main>

<footer>
  <div class="wrap"><p>© 2026 Maza Ink · Todas as obras reservadas</p></div>
</footer>

<script>
(function(){
  var W=[["I","Obra I","Tinta sobre papel"],["II","Obra II","Nanquim e ouro"],["III","Obra III","Traço contínuo"],["IV","Obra IV","Pincel seco"],["V","Obra V","Sombra e luz"],["VI","Obra VI","Edição única"]];
  document.getElementById("grid").innerHTML=W.map(function(w){
    return '<article class="card"><div class="cover">'+w[0]+'</div><div class="b"><h3>'+w[1]+'</h3><span>'+w[2]+'</span></div></article>';
  }).join("");
  var intro=document.getElementById("intro");
  document.getElementById("enter").addEventListener("click",function(){
    intro.classList.add("open");
    document.body.classList.remove("locked");
    window.scrollTo(0,0);
    setTimeout(function(){intro.style.display="none"},1300);
  });
})();
</script>
</body>
</html>
