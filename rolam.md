---
layout: page
title: Rólam
permalink: /rolam
---
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'UA-45281172-4');
</script>
<style>
:root { --ts-red:#842f3c; --ts-green:#204c40; --ts-green2:#306253; --ts-bg:#f3f5f2; --ts-link:#bce5cd; }
body { background:var(--ts-bg); color:#203b33; }
nav, nav .nav-wrapper, footer, footer.page-footer, .page-footer .footer-copyright { background-color:var(--ts-red) !important; color:white !important; }
nav a, footer a, footer p, footer h5 { color:white !important; }
.card.ts-panel { background:var(--ts-green) !important; color:white !important; border-radius:14px; box-shadow:0 5px 18px #18382c20; overflow:hidden; }
.ts-panel p, .ts-panel h2, .ts-panel h3, .ts-panel h5, .ts-panel .card-title { color:white !important; }
.ts-panel a { color:var(--ts-link) !important; text-decoration:underline; }
.ts-panel .card-content { padding:26px; }
.ts-hero { padding:32px 0 20px; }
.ts-hero img { width:100px; height:auto; }
.ts-hero h1 { font-size:clamp(2rem,4vw,3rem); margin:12px 0; font-weight:700; }
.ts-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:22px; align-items:stretch; }
.ts-grid .card { margin:0; }
.ts-chart { position:relative; height:310px; margin:22px 0 8px; }
.ts-note { font-size:.9rem; opacity:.9; }
.ts-about p { line-height:1.75; margin-bottom:12px !important; }
@media(max-width:700px){ .ts-grid {grid-template-columns:1fr;} .ts-panel .card-content{padding:18px;} .ts-chart{height:280px;} }

/* Uniform footer, including Materialize utility classes and copyright strip. */
html body footer, html body footer.page-footer, html body .page-footer, html body .page-footer .footer-copyright, html body footer .footer-copyright, html body footer [class*="darken-"], html body footer [class*="lighten-"] { background: #842f3c !important; background-image:none !important; color:#fff !important; box-shadow:none !important; }
html body footer .container, html body footer .row, html body footer .col { background:transparent !important; }
html body footer::before, html body footer::after { background:transparent !important; }

.ts-profile {display:grid;grid-template-columns:minmax(0,2fr) minmax(0,1fr);gap:28px;align-items:start;}
.ts-profile figure {box-sizing:border-box;min-width:0;width:100%;max-width:352px;justify-self:center;margin:0;text-align:center;background:var(--ts-green2);padding:16px;border-radius:12px;overflow:hidden;}
.ts-profile figure img {display:block !important;box-sizing:border-box;width:100% !important;max-width:100% !important;height:auto !important;max-height:none !important;object-fit:contain !important;object-position:center;border-radius:9px;margin:0 auto 14px !important;float:none !important;}
.ts-profile figcaption {color:white;line-height:1.6;}
.ts-publications {display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:22px;margin:24px 0 36px;}
.ts-publications .card {margin:0;}
.ts-publications .ts-entry {display:block;padding:15px 0;border-bottom:1px solid #ffffff30;line-height:1.55;}
.ts-publications .ts-entry:last-child {border-bottom:0;}
.ts-entry a {display:block;text-decoration:none!important;color:white!important;font-weight:600;}
.ts-entry a:hover {text-decoration:underline!important;}
.ts-entry small {display:block;color:var(--ts-link);margin-top:5px;}
.ts-about-heading {margin:24px 0 8px;font-size:2.4rem;font-weight:700;}
@media(max-width:700px){.ts-profile,.ts-publications{grid-template-columns:1fr;}.ts-profile figure{grid-row:1;}}
</style>
<section class="ts-about">
<h1 class="ts-about-heading">{{ page.title | escape }}</h1>
<p>Választási előrejelzések, politikai elemzés és mandátumbecslés.</p>
<section class="card ts-panel"><div class="card-content ts-profile">
<div><h2 class="card-title">Ki készíti az előrejelzéseket?</h2>
<p>Sanyó Ádám vagyok és adatelemzőként dolgozom egy multicégnél. 2009 óta politikai és civil aktivistaként tevékenykedem, és a 2026-os országgyűlési kampány lesz a tizedik választási kampány, amelyet figyelemmel kísérek.</p>
<p>2009-ben Magyarországon az európai parlamenti választásokon voltam aktivista, 2010-ben pedig egy civil szervezetnek gyűjtöttem aláírásokat egy népszavazási kezdeményezéshez.</p>
<p>2012-2016 között Angliában éltem és dolgoztam. 2014-2016 között angol politikai pártok kampányában segítettem, illetve a 2016-os Brexit népszavazásban az EU-párti kampány egyik önkéntes-koordinátora voltam Cambridge-ben.</p>
<p>A politika és a mandátumbecslés a hobbim, a 2015-ös angliai választások óta foglalkozom választási előrejelzések kutatásával, felhasználásával. A választások előrejelzése mindig is érdekelt, Angliában ennek nagy hagyománya van, ezért is gondoltam, hogy létrehozom ezt az oldalt.</p>
<p>Elérhetőség, sajtómegkeresés: <a href="mailto:taktikaiszavazas.hu@gmail.com">taktikaiszavazas.hu@gmail.com</a></p></div>
<figure><img src="/images/adam_3.jpg" alt="Sanyó Ádám portréja"><figcaption><strong>Sanyó Ádám</strong><br>Adatelemző, választási előrejelzések készítője</figcaption></figure>
</div></section>
<h2 class="ts-about-heading">Publikációk és sajtómegjelenések</h2>
<div class="ts-publications">
<section class="card ts-panel"><div class="card-content"><h3 class="card-title">Saját cikkeim</h3><p>2019-es önkormányzati választás</p>
<div class="ts-entry"><a href="https://merce.hu/2019/04/07/ellenzeki-eselyek-a-megyei-jogu-varosokban">Ellenzéki esélyek megyei jogú városokban &#8599;</a><small>Mérce.hu </small></div>
<div class="ts-entry"><a href="https://merce.hu/2019/02/21/visszanyerheto-e-a-fovaros-a-fidesztol">Visszanyerhető-e a főváros a Fidesztől? &#8599;</a><small>Mérce.hu </small></div>
<div class="ts-entry"><a href="https://merce.hu/2019/03/31/a-2276-onkormanyzati-kepviselohely-varhato-sorsa/">2276 önkormányzati képviselőhely várható sorsa &#8599;</a><small>Mérce.hu </small></div>
<div class="ts-entry"><a href="https://merce.hu/2019/06/08/az-ellenzeki-eroviszonyok-az-ep-valasztasok-utan//">Ellenzéki erőviszonyok az EP-választások után &#8599;</a><small>Mérce.hu </small></div></div></section>
<section class="card ts-panel"><div class="card-content"><h3 class="card-title">Cikkek és tanulmányok az oldalról</h3>
<div class="ts-entry"><a href="https://444.hu/2018/03/24/honnan-tudhatjuk-hogy-ki-az-eselyes-ellenzeki-jelolt">Honnan tudhatjuk, hogy ki az esélyes ellenzéki jelölt? &#8599;</a><small>444.hu </small></div>
<div class="ts-entry"><a href="https://merce.hu/2018/04/11/a-taktikai-szavazas-lett-a-rendszervaltas-utani-magyar-politika-egyik-legnagyobb-mozgalma/">A taktikai szavazás lett a rendszerváltás utáni magyar politika egyik legnagyobb mozgalma &#8599;</a><small>Mérce.hu </small></div>
<div class="ts-entry">Böcskei Balázs és Szabó Andrea: Várakozások és valóságok - Parlamenti választás 2018 (Napvilág Kiadó) - több tanulmány is elemzi a taktikai szavazás hatásait</div>
<div class="ts-entry"><a href="https://www.szabadeuropa.hu/a/tiz-tizenot-valasztokeruletben-kevesebb-mint-ezer-szavazat-fog-donteni/31519241.html">Tíz-tizenöt választókerületben kevesebb mint ezer szavazat fog dönteni &#8599;</a><small>Szabad Európa  (2021 októberi interjú)</small></div></div></section></div></section>
