<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DUO PHOTOGRAPHY | استوديو تصوير</title>
<link href="https://fonts.googleapis.com/css2?family=El+Messiri:wght@600;700&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--black:#050505;--panel:#121110;--gold:#d4a94e;--gold2:#f3d58a;--white:#f6f4ef}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{background:var(--black);color:var(--white);font:17px/1.8 Tajawal,sans-serif}
img{max-width:100%;display:block}
h1,h2,h3{font-family:"El Messiri",serif;line-height:1.4}
h1{font-size:clamp(1.8rem,4.5vw,3.2rem);margin-bottom:28px}
h2{font-size:2.2rem;text-align:center;margin-bottom:36px;color:var(--gold2)}
a{color:inherit;text-decoration:none}
header{position:sticky;top:0;z-index:5;display:flex;justify-content:space-between;align-items:center;padding:12px 5%;background:#050505f2;border-bottom:1px solid #d4a94e44}
.brand{color:var(--gold);font-weight:700;letter-spacing:2px;direction:ltr}
nav{display:flex;gap:24px;align-items:center}
#menu{display:none;background:none;border:0;color:var(--gold);font-size:1.7rem}
.btn{display:inline-block;background:linear-gradient(120deg,var(--gold),var(--gold2));color:#111!important;border:0;padding:10px 30px;font:700 1rem Tajawal,sans-serif;cursor:pointer}
section{padding:80px 6%;max-width:1200px;margin:auto}
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:40px;align-items:center;min-height:90vh}
.logo{width:340px;margin-bottom:16px;mix-blend-mode:screen}
.frame{border-block:28px solid #000;outline:1px solid var(--gold);overflow:hidden}
.frame img{width:100%;height:65vh;object-fit:cover;object-position:top;animation:zoom 9s ease-out both}
@keyframes zoom{from{transform:scale(1.12)}}
.team,.grid,.contact{display:grid;gap:22px;grid-template-columns:repeat(auto-fit,minmax(240px,1fr))}
article{background:var(--panel);padding:18px;text-align:center}
.shots{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:14px}
.shots>*{width:100%;aspect-ratio:4/5;object-fit:cover}
.ph,.tile{background:radial-gradient(circle at 50% 30%,#4a3a17,#121110 70%);display:grid;place-items:center;color:var(--gold2)}
.gold{color:var(--gold)}
.tile{position:relative;aspect-ratio:4/3;overflow:hidden;border:0;font:700 1.15rem Tajawal,sans-serif;width:100%}
.tile img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transition:transform .6s}
.tile:hover img{transform:scale(1.06)}
.tile span{position:absolute;bottom:0;inset-inline:0;background:#000b;padding:6px}
button.tile{cursor:zoom-in}
.filters{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-bottom:24px}
.filters button{background:none;color:var(--white);border:1px solid var(--gold);padding:5px 18px;font-family:inherit;cursor:pointer}
.filters button.on{background:var(--gold);color:#111}
form{display:grid;grid-template-columns:1fr 1fr;gap:18px;background:var(--panel);padding:28px;border-top:3px solid var(--gold)}
.wide,fieldset{grid-column:1/-1}
input,select,textarea{display:block;width:100%;margin-top:4px;padding:11px;background:var(--black);color:var(--white);border:1px solid #555;font:inherit;color-scheme:dark}
:focus-visible{outline:2px solid var(--gold2)}
fieldset{border:1px solid #555;padding:14px}
#options{display:flex;flex-wrap:wrap;gap:16px}
#options input{display:inline;width:auto;margin-inline-end:6px;accent-color:var(--gold)}
#error{color:#ff8a80}
.contact a{border:1px solid var(--gold);padding:22px;text-align:center}
footer{text-align:center;padding:24px;color:var(--gold)}
dialog{margin:auto;background:#000;border:1px solid var(--gold);padding:8px}
dialog::backdrop{background:#000e}
dialog img{max-height:80vh;max-width:90vw}
dialog button{background:none;border:0;color:var(--gold);font-size:1.4rem;cursor:pointer}
@media(max-width:800px){
 #menu{display:block}
 nav{display:none;position:absolute;top:100%;inset-inline:0;background:var(--black);flex-direction:column;padding:20px}
 nav.open{display:flex}
 .hero,form{grid-template-columns:1fr}
 .logo{margin-inline:auto}
 .hero{text-align:center}
}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<header>
  <a href="#home" class="brand">DUO PHOTOGRAPHY</a>
  <button id="menu" aria-label="القائمة" aria-expanded="false">☰</button>
  <nav id="nav">
    <a href="#team">المصورون</a><a href="#services">الخدمات</a><a href="#gallery">أعمالنا</a><a href="#contact">تواصل معنا</a><a href="#booking" class="btn">احجز الآن</a>
  </nav>
</header>

<main>
<section id="home" class="hero">
  <div>
    <img src="images/logo.jpg" alt="DUO PHOTOGRAPHY" class="logo">
    <h1>نحن لا نلتقط الصور فقط، بل نوثّق أجمل لحظات حياتكم</h1>
    <a href="#booking" class="btn">احجز الآن</a>
  </div>
  <figure class="frame"><img src="images/houssien-work.jpg" alt="المصور HOUSSIEN أثناء التصوير"></figure>
</section>

<section id="team">
  <h2>تعرّف على المصورين</h2>
  <div class="team">
    <article>
      <div class="shots"><img src="images/houssien-portrait.jpg" alt="صورة HOUSSIEN"><img src="images/houssien-work.jpg" alt="HOUSSIEN أثناء التصوير"></div>
      <h3>HOUSSIEN</h3>
      <p class="gold">المصور الرئيسي: الأعراس والمناسبات والبورتريه</p>
      <p>مصور يهتم بالتفاصيل واللحظات العفوية، ويحوّل كل مناسبة إلى ذكرى تدوم.</p>
    </article>
    <article>
      <div class="shots"><div class="ph">صورة شخصية</div><div class="ph">أثناء التصوير</div></div>
      <h3>المصور الثاني</h3>
      <p class="gold">تصوير الفيديو والمونتاج</p>
      <p>أضف هنا اسم ونبذة المصور الثاني وصوره الحقيقية.</p>
    </article>
  </div>
</section>

<section id="services">
  <h2>خدمات التصوير</h2>
  <div class="grid" id="serviceCards"></div>
</section>

<section id="gallery">
  <h2>معرض الأعمال</h2>
  <div class="filters" id="filters"></div>
  <div class="grid" id="works"></div>
</section>

<section id="booking">
  <h2>احجز خدمة التصوير</h2>
  <form id="form">
    <label>الاسم الكامل<input name="name" required autocomplete="name"></label>
    <label>رقم الهاتف<input name="phone" type="tel" required dir="ltr" pattern="(0|\+213)[5-7][0-9]{8}" title="مثال: 0551234567" placeholder="05XXXXXXXX"></label>
    <label>نوع المناسبة<select name="type" id="type" required><option value="">اختر المناسبة</option></select></label>
    <label>تاريخ المناسبة<input name="date" id="date" type="date" required></label>
    <label>مكان المناسبة<input name="place" required placeholder="قاعة، منزل، محل..."></label>
    <label>المدينة أو المنطقة<input name="city" required></label>
    <fieldset><legend>الخدمة المطلوبة (يمكن اختيار أكثر من واحدة)</legend><div id="options"><p>اختر نوع المناسبة أولاً.</p></div></fieldset>
    <label class="wide">تفاصيل إضافية أو ملاحظات<textarea name="notes" rows="4"></textarea></label>
    <p id="error" class="wide" role="alert"></p>
    <button class="btn wide" type="submit">إرسال طلب الحجز</button>
  </form>
</section>

<section id="contact">
  <h2>تواصل معنا</h2>
  <div class="contact">
    <a href="https://wa.me/213551812990" target="_blank" rel="noopener">واتساب</a>
    <a id="insta" target="_blank" rel="noopener">إنستغرام</a>
    <a id="map" target="_blank" rel="noopener">موقعنا الجغرافي</a>
    <a href="tel:+213551812990">اتصل بنا: <bdi>0551812990</bdi></a>
  </div>
</section>
</main>
<footer>© DUO PHOTOGRAPHY</footer>

<dialog id="lightbox"><button aria-label="إغلاق">✕</button><img alt=""></dialog>

<script>
// ===== الإعدادات: عدّلها هنا =====
const WHATSAPP = "213551812990";
const INSTAGRAM = ""; // ضع رابط حسابك
const MAP = "";       // ضع رابط موقعك من خرائط Google

const $ = s => document.querySelector(s);

// الخدمات: [الاسم، ملف الصورة داخل images/services]
const services = [["تصوير الأعراس","wedding"],["تصوير أعياد الميلاد","birthday"],["تصوير الفاتحة","fatiha"],["تصوير الخطوبة","engagement"],["تصوير المناسبات العائلية","family"],["جلسات التصوير الشخصية","portrait"],["تصوير المنتجات والمحلات","product"],["تصوير الفيديو والمونتاج","video"]];
$("#serviceCards").innerHTML = services.map(([n,f]) =>
  `<div class="tile"><img src="images/services/${f}.jpg" alt="${n}" onerror="this.remove()"><span>${n}</span></div>`).join("");

// المعرض: ضع صورك في images/gallery بنفس الأسماء
const cats = {all:"الكل",wedding:"الأعراس",events:"المناسبات",portrait:"البورتريه",product:"المنتجات",video:"لقطات الفيديو"};
const works = Object.keys(cats).slice(1).flatMap(c => [1,2].map(i => ({c, src:`images/gallery/${c}-${i}.jpg`})));
works.push({c:"portrait", src:"images/houssien-work.jpg"});

function showWorks(filter){
  $("#works").innerHTML = works.filter(w => filter==="all" || w.c===filter).map(w =>
    `<button type="button" class="tile" data-src="${w.src}">قريباً<img src="${w.src}" alt="${cats[w.c]}" onerror="this.parentNode.disabled=true;this.remove()"></button>`).join("");
  document.querySelectorAll("#filters button").forEach(b => b.classList.toggle("on", b.dataset.f===filter));
}
$("#filters").innerHTML = Object.entries(cats).map(([k,v]) => `<button type="button" data-f="${k}">${v}</button>`).join("");
$("#filters").onclick = e => e.target.dataset.f && showWorks(e.target.dataset.f);
showWorks("all");

const box = $("#lightbox");
$("#works").onclick = e => {
  const t = e.target.closest("[data-src]");
  if(!t) return;
  box.querySelector("img").src = t.dataset.src;
  box.showModal();
};
box.onclick = e => { if(e.target.tagName !== "IMG") box.close(); };

// خيارات الخدمة حسب نوع المناسبة
const photo="تصوير فوتوغرافي", video="تصوير فيديو", edit="مونتاج", album="ألبوم صور";
const types = {
  "عرس":[photo,video,edit,album,"تصوير العروسين"],
  "خطوبة":[photo,video,edit,"جلسة للخطيبين"],
  "فاتحة":[photo,video,edit],
  "عيد ميلاد":[photo,video,edit,album],
  "مناسبة عائلية":[photo,video,edit,album],
  "جلسة شخصية":[photo,"تعديل الصور","طباعة الصور"],
  "منتجات ومحلات":["تصوير المنتجات","تصوير المحل","فيديو إشهاري",edit],
  "فيديو ومونتاج":[video,edit]
};
$("#type").innerHTML += Object.keys(types).map(t => `<option>${t}</option>`).join("");
$("#type").onchange = e => {
  $("#options").innerHTML = (types[e.target.value] || []).map(s =>
    `<label><input type="checkbox" name="service" value="${s}">${s}</label>`).join("") || "<p>اختر نوع المناسبة أولاً.</p>";
};

const now = new Date();
$("#date").min = new Date(now - now.getTimezoneOffset()*60000).toISOString().slice(0,10);

$("#form").onsubmit = e => {
  e.preventDefault();
  const d = new FormData(e.target), chosen = d.getAll("service");
  $("#error").textContent = chosen.length ? "" : "اختر خدمة واحدة على الأقل.";
  if(!chosen.length) return;
  const msg = `طلب حجز جديد – DUO PHOTOGRAPHY

الاسم: ${d.get("name")}
رقم الهاتف: ${d.get("phone")}
نوع المناسبة: ${d.get("type")}
التاريخ: ${d.get("date")}
المكان: ${d.get("place")}
المدينة: ${d.get("city")}
الخدمة المطلوبة: ${chosen.join("، ")}
ملاحظات: ${d.get("notes") || "لا توجد"}`;
  location.href = `https://wa.me/${WHATSAPP}?text=${encodeURIComponent(msg)}`;
};

// القائمة وروابط التواصل
$("#menu").onclick = () => $("#menu").setAttribute("aria-expanded", $("#nav").classList.toggle("open"));
$("#nav").onclick = () => $("#nav").classList.remove("open");
[["#insta",INSTAGRAM],["#map",MAP]].forEach(([id,url]) => url ? $(id).href=url : $(id).hidden=true);
</script>
</body>
</html>
