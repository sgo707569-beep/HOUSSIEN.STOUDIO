<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>DUO PHOTOGRAPHY | التصوير الفوتوغرافي والسينمائي</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@700;800&family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#0a0a0a;--panel:#141414;--gold:#d4af37;--text:#fff;--muted:#b5b5b5}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{background:var(--bg);color:var(--text);font-family:Tajawal,sans-serif;line-height:1.8}
a{color:inherit;text-decoration:none}
h1,h2,h3{font-family:Cairo,sans-serif;line-height:1.4}
h2{color:var(--gold);font-size:2rem;margin-bottom:24px;text-align:center}
nav{position:sticky;top:0;z-index:5;background:#0a0a0af2;border-bottom:1px solid #d4af3740;display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:8px;padding:12px 5%}
nav b{font-family:Cairo;letter-spacing:2px;color:var(--gold)}
.links{display:flex;gap:16px;font-size:.9rem;overflow-x:auto;max-width:100%;white-space:nowrap}
header{min-height:80vh;display:grid;place-content:center;text-align:center;padding:40px 5%;background:linear-gradient(#000a,#0a0a0a),url("https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=1600&q=80") center/cover}
header h1{font-size:clamp(2rem,8vw,4.5rem)}
header p{color:var(--gold);font-size:1.3rem;margin:12px 0 28px}
.btn{display:inline-block;background:var(--gold);color:#000;border:0;border-radius:40px;padding:12px 32px;font:700 1rem Tajawal,sans-serif;cursor:pointer}
section{padding:64px 5%;max-width:1100px;margin:auto}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{background:var(--panel);border:1px solid #d4af3730;border-radius:16px;padding:20px}
.card h3{color:var(--gold)}
.card p{color:var(--muted)}
.tile{aspect-ratio:4/3;border-radius:16px;border:1px solid #d4af3730;background:var(--panel) center/cover;display:flex;align-items:flex-end;padding:14px;font-weight:700}
.team{max-width:340px;margin:auto;text-align:center}
.team img{width:100%;aspect-ratio:4/5;object-fit:cover;border-radius:12px;margin-bottom:12px}
form{display:grid;gap:12px;max-width:600px;margin:auto}
label{display:grid;gap:4px;font-weight:500}
input,select,textarea{width:100%;background:var(--panel);color:#fff;border:1px solid #444;border-radius:10px;padding:12px;font:inherit;color-scheme:dark}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
footer{text-align:center;padding:24px;border-top:1px solid #222;color:var(--muted)}
.card.service{padding:0;overflow:hidden;transition:transform .3s,border-color .3s}
.card.service:hover{transform:translateY(-6px);border-color:var(--gold)}
.service img{width:100%;aspect-ratio:4/3;object-fit:cover;display:block;background:#222}
.service div{padding:16px}
.service a{display:inline-block;margin-top:10px;color:var(--gold);font-weight:700}
.tile{position:relative;overflow:hidden;cursor:pointer}
.tile img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transition:transform .4s}
.tile:hover img{transform:scale(1.06)}
.tile span{position:relative;background:#000b;padding:2px 14px;border-radius:20px}
</style>
</head>
<body>

<nav>
  <b>DUO PHOTOGRAPHY</b>
  <div class="links">
    <a href="#home">الرئيسية</a><a href="#services">الخدمات</a><a href="#portfolio">الأعمال</a><a href="#team">المصور</a><a href="#booking">الحجز</a><a href="#contact">تواصل</a>
  </div>
</nav>

<header id="home">
  <h1>DUO PHOTOGRAPHY</h1>
  <p>«نحن لا نلتقط الصور فقط، بل نحفظ أجمل لحظاتكم»</p>
  <div><a class="btn" href="#booking">احجز جلسة تصوير</a></div>
</header>

<section id="services">
  <h2>خدماتنا</h2>
  <div class="grid" id="servicesGrid"></div>
</section>

<section id="portfolio">
  <h2>معرض الأعمال</h2>
  <div class="grid" id="gallery"></div>
</section>

<section id="team">
  <h2>المصور الرئيسي</h2>
  <div class="card team">
    <!-- ضع صورتك بجانب هذا الملف باسم houssien.jpg -->
    <img src="houssien.jpg" alt="HOUSSIEN" onerror="this.remove()">
    <h3>HOUSSIEN</h3>
    <p>المصور الرئيسي في DUO PHOTOGRAPHY</p>
  </div>
</section>

<section id="booking">
  <h2>احجز موعدك</h2>
  <form id="form">
    <label>الاسم الكامل<input name="name" required></label>
    <label>رقم الهاتف<input name="phone" type="tel" inputmode="tel" required></label>
    <label>نوع الخدمة<select name="service" id="serviceSelect" required><option value="">اختر الخدمة</option></select></label>
    <label>تاريخ المناسبة<input name="date" type="date" id="date" required></label>
    <label>المكان<input name="place" required></label>
    <label>ملاحظات<textarea name="notes" rows="3"></textarea></label>
    <button class="btn" type="submit">إرسال الطلب عبر واتساب</button>
  </form>
</section>

<section id="contact" style="text-align:center">
  <h2>تواصل معنا</h2>
  <p>الهاتف: <a href="tel:+213551812990" dir="ltr">0551 81 29 90</a></p>
  <p style="margin-top:16px"><a class="btn" href="https://wa.me/213551812990" target="_blank" rel="noopener">راسلنا على واتساب</a></p>
</section>

<footer>© <span id="year"></span> DUO PHOTOGRAPHY</footer>

<script>
// روابط الصور: استبدل أي رابط برابط صورتك (يبدأ بـ https وينتهي بالصورة مباشرة)
const link = id => `https://images.unsplash.com/photo-${id}?auto=format&fit=crop&w=900&q=80`;
const fallback = "https://placehold.co/900x675/141414/D4AF37?text=DUO";

const services = [
  ["تصوير الأعراس","توثيق ليلة العمر بالصور والفيديو.", link("1519741497674-611481863552")],
  ["تصوير الخطوبة","لقطات دافئة لبداية قصتكم.", link("1515934751635-c81c6bc9a2d8")],
  ["تصوير الفاتحة","تغطية هادئة تحترم خصوصية المناسبة.", link("1511795409834-ef04bbd61622")],
  ["تصوير أعياد الميلاد","لحظات الفرح كما حدثت.", link("1530103862676-de8c9debad1d")],
  ["جلسات شخصية","بورتريه بإضاءة مدروسة.", link("1531746020798-e6953c6e8e04")],
  ["منتجات وإعلانات","صور تُبرز منتجك.", link("1523275335684-37898b6baf30")],
  ["فيديو سينمائي","تصوير ومونتاج وتلوين.", link("1492691527719-9d1e07e534b4")]
];

const picture = (src, alt) => `<img src="${src}" alt="${alt}" loading="lazy" onerror="this.onerror=null;this.src='${fallback}'">`;

for (const [title, text, img] of services) {
  servicesGrid.insertAdjacentHTML("beforeend", `<article class="card service">${picture(img, title)}<div><h3>${title}</h3><p>${text}</p><a href="#booking" data-service="${title}">احجز هذه الخدمة</a></div></article>`);
  serviceSelect.add(new Option(title, title));
  gallery.insertAdjacentHTML("beforeend", `<a class="tile" href="${img}" target="_blank" rel="noopener">${picture(img, title)}<span>${title}</span></a>`);
}
servicesGrid.addEventListener("click", e => {
  if (e.target.dataset.service) serviceSelect.value = e.target.dataset.service;
});

const now = new Date();
document.getElementById("date").min = new Date(now - now.getTimezoneOffset() * 60000).toISOString().slice(0, 10);
year.textContent = now.getFullYear();

form.addEventListener("submit", e => {
  e.preventDefault();
  const d = Object.fromEntries(new FormData(form));
  const msg = `طلب حجز جديد - DUO PHOTOGRAPHY
الاسم: ${d.name}
الهاتف: ${d.phone}
الخدمة: ${d.service}
التاريخ: ${d.date}
المكان: ${d.place}
ملاحظات: ${d.notes || "لا يوجد"}`;
  location.href = "https://wa.me/213551812990?text=" + encodeURIComponent(msg);
});
</script>
</body>
</html>
