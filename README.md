# a1
for web and app development
 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/.htaccess b/.htaccess
new file mode 100644
index 0000000000000000000000000000000000000000..e556344fc5c9bd1e028237703ff64e3280a81852
--- /dev/null
+++ b/.htaccess
@@ -0,0 +1,36 @@
+Options -Indexes
+DirectoryIndex index.html index.php
+
+<IfModule mod_rewrite.c>
+  RewriteEngine On
+
+  # فرض HTTPS
+  RewriteCond %{HTTPS} !=on
+  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
+
+  # توحيد الدومين بدون www (عدّل الدومين إذا لزم)
+  RewriteCond %{HTTP_HOST} ^www\.stylorista\.site$ [NC]
+  RewriteRule ^ https://stylorista.site%{REQUEST_URI} [L,R=301]
+</IfModule>
+
+<IfModule mod_headers.c>
+  Header set X-Content-Type-Options "nosniff"
+  Header set X-Frame-Options "SAMEORIGIN"
+  Header set Referrer-Policy "strict-origin-when-cross-origin"
+  Header set X-XSS-Protection "1; mode=block"
+</IfModule>
+
+<IfModule mod_deflate.c>
+  AddOutputFilterByType DEFLATE text/html text/plain text/css application/javascript application/json image/svg+xml
+</IfModule>
+
+<IfModule mod_expires.c>
+  ExpiresActive On
+  ExpiresByType text/css "access plus 7 days"
+  ExpiresByType application/javascript "access plus 7 days"
+  ExpiresByType image/svg+xml "access plus 30 days"
+  ExpiresByType image/png "access plus 30 days"
+  ExpiresByType image/jpeg "access plus 30 days"
+  ExpiresByType image/webp "access plus 30 days"
+  ExpiresDefault "access plus 1 day"
+</IfModule>
diff --git a/DEPLOYMENT_GUIDE.md b/DEPLOYMENT_GUIDE.md
new file mode 100644
index 0000000000000000000000000000000000000000..274a864047e534e18af0aa121da8ab688f112561
--- /dev/null
+++ b/DEPLOYMENT_GUIDE.md
@@ -0,0 +1,42 @@
+# دليل التشغيل النهائي على هوستنجر
+
+## 1) نوع المشروع
+- الموقع **Static** (HTML/CSS/JS) ويعمل على Shared Hosting مباشرة.
+- لا يحتاج Node.js.
+
+## 2) DNS
+1. من hPanel > Domains > DNS Zone.
+2. أضف/تحقق من سجل A للدومين الرئيسي إلى IP الاستضافة.
+3. أضف سجل CNAME لـ `www` إلى `@`.
+4. انتظر انتشار DNS (من دقائق إلى 24 ساعة).
+
+## 3) SSL
+1. من hPanel > Security > SSL.
+2. فعّل SSL مجاني للدومين.
+3. تأكد أن الموقع يعمل على `https://`.
+
+## 4) Redirects
+- تم تضمين تحويل إجباري إلى HTTPS وتوحيد الدومين داخل `.htaccess`.
+
+## 5) تحسين السرعة
+- ضغط GZIP مفعّل في `.htaccess`.
+- Caching للملفات الثابتة مفعّل.
+- استخدم صور WebP/JPG محسنة الحجم للمشاريع.
+
+## 6) SEO
+- يوجد `meta description` و JSON-LD محلي في الصفحة الرئيسية.
+- أضف `robots.txt` و `sitemap.xml` في الجذر.
+- راجع Search Console بعد الإطلاق وأرسل Sitemap.
+
+## 7) خطوات الرفع
+1. ارفع كامل المشروع داخل `public_html`.
+2. تأكد من وجود `index.html` في الجذر.
+3. افتح الموقع واختبر:
+   - الصفحة الرئيسية
+   - المدونة `blog.html`
+   - لوحة التحكم `dashboard.html`
+   - بروفايل الشركة `assets/profile/company-profile.html`
+
+## 8) ملاحظة حول لوحة التحكم
+- اللوحة الحالية خفيفة وتعتمد على LocalStorage (بدون قاعدة بيانات).
+- مناسبة للإدارة السريعة محليًا، وللحل الإنتاجي الكامل يفضل Backend حقيقي.
diff --git a/README.md b/README.md
index 60cb1f8f551ec07352ad6c205a3b69af7e0b099d..3a8504b56ecc730c0a231135c8ff34f41990f7d2 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,36 @@
-# a1
-for web and app development
+# ستايلوريستا — موقع شركة ديكورات حديثة
+
+موقع عربي احترافي (RTL) بتصميم فاخر مينيمال مخصص لشركة:
+**ستايلوريستا لأعمال الديكورات الحديثة والجيبسنبورد**.
+
+## مكونات المشروع
+- `index.html` الصفحة الرئيسية.
+- `blog.html` صفحة المدونة.
+- `dashboard.html` لوحة تحكم خفيفة لإدارة المشاريع والمقالات (LocalStorage).
+- `assets/profile/company-profile.html` بروفايل شركة مع زر طباعة/تحميل PDF.
+- `assets/css/style.css` التنسيقات.
+- `assets/js/main.js` منطق الواجهة والإدارة الخفيفة.
+- `assets/img/projects/` صور المشاريع (يمكن استبدالها بصورك الفعلية).
+- `.htaccess` إعدادات SSL/redirect/speed/security.
+- `robots.txt` و`sitemap.xml` لعناصر SEO الأساسية.
+- `DEPLOYMENT_GUIDE.md` دليل DNS + SSL + redirects + speed + SEO.
+
+## مميزات النسخة
+- تصميم Corporate فاخر بألوان: أبيض/أسود ولمسة ذهبية.
+- أقسام تحويلية كاملة + معرض مشاريع + آراء عملاء.
+- مدونة قابلة للنشر من لوحة التحكم.
+- بروفايل شركة احترافي قابل للتحميل PDF عبر الطباعة.
+- زران عائمان ثابتان: واتساب واتصال.
+
+## النشر على Hostinger (Business Shared Hosting)
+1. افتح hPanel ثم File Manager.
+2. ادخل على `public_html`.
+3. ارفع ملفات المشروع كما هي.
+4. تأكد أن `index.html` داخل جذر `public_html`.
+5. فعّل SSL واتبع `DEPLOYMENT_GUIDE.md`.
+
+## ملف مضغوط جاهز للرفع (ZIP)
+لتوليد ملف مضغوط واحد:
+```bash
+zip -r release/stylorista-site.zip . -x ".git/*" "release/*"
+```
diff --git a/assets/css/style.css b/assets/css/style.css
new file mode 100644
index 0000000000000000000000000000000000000000..031e4afddb78ee747e681c46e0fb9b7a53809057
--- /dev/null
+++ b/assets/css/style.css
@@ -0,0 +1,657 @@
+:root {
+  --white: #ffffff;
+  --black: #000000;
+  --accent: #c7a27c;
+  --accent-soft: #f3eade;
+  --muted: #4d4d4d;
+  --line: #ececec;
+  --radius: 22px;
+  --section-space: clamp(5.4rem, 11vw, 9.4rem);
+  --container: 1180px;
+}
+
+* { box-sizing: border-box; }
+html, body { margin: 0; padding: 0; }
+html { scroll-behavior: smooth; }
+
+body {
+  font-family: "Tajawal", sans-serif;
+  background: var(--white);
+  color: var(--black);
+  line-height: 1.9;
+  letter-spacing: .08px;
+}
+
+.container {
+  width: min(var(--container), calc(100% - 2rem));
+  margin-inline: auto;
+}
+
+.site-header {
+  position: sticky;
+  top: 0;
+  z-index: 80;
+  background: rgba(255, 255, 255, 0.95);
+  border-bottom: 1px solid var(--line);
+  backdrop-filter: blur(8px);
+}
+
+.nav-wrap {
+  min-height: 94px;
+  display: flex;
+  justify-content: space-between;
+  align-items: center;
+  gap: 1rem;
+}
+
+.logo {
+  text-decoration: none;
+  color: var(--black);
+  font-size: 1.6rem;
+  font-weight: 800;
+  letter-spacing: .25px;
+}
+
+nav {
+  display: flex;
+  gap: .75rem;
+  flex-wrap: wrap;
+}
+
+nav a {
+  text-decoration: none;
+  color: var(--black);
+  font-weight: 500;
+  padding: .58rem .9rem;
+  border-radius: 999px;
+  transition: background-color .25s ease, color .25s ease;
+}
+
+nav a:hover {
+  background: #f7f3ef;
+  color: #6e553a;
+}
+
+.hero {
+  position: relative;
+  isolation: isolate;
+  min-height: 96vh;
+  display: grid;
+  align-items: center;
+  border-bottom: 1px solid #dbc8b4;
+  background-image: linear-gradient(118deg, rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0.64)), url("../img/hero-texture.svg");
+  background-size: cover;
+  background-position: center;
+}
+
+.hero-overlay {
+  position: absolute;
+  inset: 0;
+  background: radial-gradient(circle at 20% 16%, rgba(199, 162, 124, 0.34), transparent 37%);
+  z-index: -1;
+}
+
+.hero-content {
+  max-width: 820px;
+  padding: clamp(7rem, 15vw, 13rem) 0;
+  color: var(--white);
+  animation: rise .85s ease both;
+}
+
+.hero-kicker {
+  display: inline-flex;
+  margin: 0;
+  padding: .36rem .8rem;
+  border-radius: 999px;
+  color: #f8ecdf;
+  background: rgba(199, 162, 124, 0.2);
+  border: 1px solid rgba(199, 162, 124, 0.42);
+  font-weight: 700;
+  font-size: .94rem;
+}
+
+h1 {
+  margin: 1.35rem 0 0;
+  max-width: 15ch;
+  font-size: clamp(2.55rem, 6.2vw, 5rem);
+  line-height: 1.16;
+  font-weight: 800;
+  letter-spacing: -.2px;
+}
+
+.hero p {
+  margin: 1.35rem 0 0;
+  max-width: 48ch;
+  color: #efe8df;
+  font-size: clamp(1rem, 2.1vw, 1.14rem);
+}
+
+.btn-primary {
+  display: inline-flex;
+  align-items: center;
+  justify-content: center;
+  text-decoration: none;
+  margin-top: 2.3rem;
+  border: 1px solid var(--accent);
+  border-radius: 999px;
+  background: var(--accent);
+  color: #161616;
+  padding: 1.08rem 1.95rem;
+  font-weight: 800;
+  transition: transform .25s ease, box-shadow .25s ease;
+}
+
+.btn-primary:hover {
+  transform: translateY(-2px);
+  box-shadow: 0 14px 32px rgba(199, 162, 124, 0.36);
+}
+
+.section {
+  padding: var(--section-space) 0;
+}
+
+.alt {
+  background: #fcfcfc;
+  border-top: 1px solid var(--line);
+  border-bottom: 1px solid var(--line);
+}
+
+.section-head {
+  max-width: 790px;
+  margin-bottom: 3.35rem;
+}
+
+.section-label {
+  display: inline-block;
+  margin-bottom: .7rem;
+  color: #866444;
+  font-size: .92rem;
+  font-weight: 700;
+}
+
+.services-section {
+  background: linear-gradient(180deg, #ffffff 0%, #fdfcfb 100%);
+}
+
+.services-head {
+  margin-bottom: 3.35rem;
+}
+
+.services-grid {
+  display: grid;
+  gap: 1.8rem;
+}
+
+.services-grid .service-card {
+  position: relative;
+  overflow: hidden;
+  min-height: 238px;
+  padding: 2rem;
+  border-color: #e9e4de;
+}
+
+.services-grid .service-card::before {
+  content: "";
+  position: absolute;
+  inset-inline-start: 0;
+  top: 0;
+  width: 100%;
+  height: 3px;
+  background: linear-gradient(90deg, transparent, var(--accent), transparent);
+  opacity: .7;
+}
+
+.services-grid .icon {
+  width: 2.2rem;
+  height: 2.2rem;
+  margin-bottom: 1rem;
+  font-size: .8rem;
+  color: #6f5034;
+}
+
+.services-grid h3 {
+  font-size: 1.24rem;
+  line-height: 1.55;
+}
+
+.services-grid p {
+  margin-top: .8rem;
+  font-size: 1.04rem;
+  color: #565656;
+}
+
+h2 {
+  margin: 0;
+  font-size: clamp(1.82rem, 4.2vw, 2.9rem);
+  line-height: 1.28;
+  font-weight: 800;
+}
+
+.section-head p {
+  margin: .9rem 0 0;
+  color: var(--muted);
+  font-size: 1.04rem;
+}
+
+h3 {
+  margin: 0;
+  font-size: 1.2rem;
+  line-height: 1.5;
+  font-weight: 700;
+}
+
+.values-grid,
+.projects-grid,
+.footer-grid {
+  display: grid;
+  gap: 1.65rem;
+}
+
+.services-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
+.values-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
+.projects-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
+.testimonials-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
+.footer-grid { grid-template-columns: 1.2fr 1fr 1fr; gap: 2.2rem; }
+
+.service-card,
+.values-grid article,
+.project,
+.testimonial {
+  border: 1px solid var(--line);
+  border-radius: var(--radius);
+  padding: 1.85rem;
+  background: var(--white);
+  transition: transform .25s ease, border-color .25s ease, box-shadow .25s ease;
+}
+
+.service-card:hover,
+.values-grid article:hover,
+.project:hover,
+.testimonial:hover {
+  transform: translateY(-4px);
+  border-color: #d9c4ad;
+  box-shadow: 0 24px 48px rgba(0, 0, 0, 0.075);
+}
+
+.icon {
+  display: inline-flex;
+  width: 2.05rem;
+  height: 2.05rem;
+  border-radius: 50%;
+  align-items: center;
+  justify-content: center;
+  background: var(--accent-soft);
+  color: #7f5e3e;
+  font-size: .72rem;
+  margin-bottom: .9rem;
+}
+
+.service-card p,
+.values-grid p,
+.testimonial p {
+  margin: .74rem 0 0;
+  color: var(--muted);
+}
+
+.project {
+  min-height: 292px;
+  display: grid;
+  place-items: center;
+  text-align: center;
+  font-weight: 700;
+  color: #3a3a3a;
+  background: linear-gradient(180deg, #ffffff, #f8f8f8);
+}
+
+.stars {
+  color: var(--accent);
+  letter-spacing: 2px;
+  font-size: 1.12rem;
+}
+
+.testimonial h3 {
+  margin-top: 1rem;
+  font-size: 1rem;
+  color: #242424;
+}
+
+.testimonials-section {
+  background: linear-gradient(180deg, #fcfcfc 0%, #ffffff 100%);
+}
+
+.testimonials-head {
+  margin-bottom: 3.35rem;
+}
+
+.testimonials-grid {
+  display: grid;
+  gap: 1.8rem;
+}
+
+.testimonials-grid .testimonial {
+  padding: 1.8rem;
+  border-color: #e8e2db;
+  position: relative;
+}
+
+.testimonials-grid .testimonial::after {
+  content: "";
+  position: absolute;
+  inset-inline-start: 1.2rem;
+  top: 1rem;
+  width: 34px;
+  height: 2px;
+  background: var(--accent);
+  opacity: .45;
+}
+
+.testimonials-grid .testimonial.featured {
+  background: linear-gradient(180deg, #ffffff, #fbf7f2);
+  border-color: #dcc5ab;
+}
+
+.testimonials-grid .testimonial.wide {
+  grid-column: span 2;
+}
+
+.testimonials-grid .stars {
+  margin: 0;
+  color: var(--accent);
+  letter-spacing: 2.4px;
+  font-size: 1.14rem;
+}
+
+.testimonials-grid .testimonial p {
+  margin-top: .9rem;
+  line-height: 1.9;
+}
+
+.testimonials-grid .testimonial h3 {
+  margin-top: 1.1rem;
+  font-size: .98rem;
+  color: #2d2d2d;
+}
+
+.cta-strip {
+  border-top: 1px solid var(--line);
+  border-bottom: 1px solid var(--line);
+  background: linear-gradient(90deg, #ffffff, #f9f4ee);
+}
+
+.cta-wrap {
+  min-height: 292px;
+  display: flex;
+  align-items: center;
+  justify-content: space-between;
+  gap: 2rem;
+}
+
+.cta-wrap h2 {
+  font-size: clamp(1.72rem, 3.8vw, 2.45rem);
+}
+
+.cta-wrap p {
+  margin-top: .6rem;
+  color: var(--muted);
+}
+
+.site-footer {
+  background: #fff;
+  padding: 3.9rem 0 7.4rem;
+}
+
+.site-footer h2 { font-size: 1.6rem; }
+.site-footer h3 { margin-bottom: .75rem; }
+
+.site-footer p,
+.site-footer li {
+  margin: 0;
+  color: var(--muted);
+}
+
+.site-footer ul {
+  list-style: none;
+  margin: 0;
+  padding: 0;
+  display: grid;
+  gap: .56rem;
+}
+
+.site-footer a {
+  text-decoration: none;
+  color: var(--black);
+}
+
+.site-footer a:hover {
+  color: var(--accent);
+}
+
+.social-list a {
+  width: fit-content;
+  border-bottom: 1px dashed #d8d8d8;
+}
+
+.floating-btn {
+  position: fixed;
+  left: 1rem;
+  z-index: 90;
+  min-width: 136px;
+  text-align: center;
+  text-decoration: none;
+  border-radius: 999px;
+  padding: .82rem 1.04rem;
+  font-weight: 700;
+  border: 1px solid transparent;
+  box-shadow: 0 12px 22px rgba(0, 0, 0, 0.12);
+  transition: transform .2s ease;
+}
+
+.floating-btn:hover { transform: translateY(-2px); }
+
+.floating-btn.whatsapp {
+  bottom: 5.4rem;
+  background: var(--black);
+  color: var(--white);
+}
+
+.floating-btn.call {
+  bottom: 1.2rem;
+  background: var(--white);
+  color: var(--black);
+  border-color: #d9d9d9;
+}
+
+@keyframes rise {
+  from { opacity: 0; transform: translateY(12px); }
+  to { opacity: 1; transform: translateY(0); }
+}
+
+@media (max-width: 1080px) {
+  .services-grid,
+  .projects-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
+
+  .values-grid,
+  .testimonials-grid,
+  .footer-grid { grid-template-columns: 1fr 1fr; }
+
+  .cta-wrap {
+    flex-direction: column;
+    align-items: flex-start;
+    justify-content: center;
+    padding: 2.2rem 0;
+  }
+}
+
+@media (max-width: 720px) {
+  .nav-wrap {
+    min-height: 74px;
+    padding: .6rem 0;
+  }
+
+  .logo { font-size: 1.32rem; }
+  nav { gap: .32rem; }
+
+  nav a {
+    font-size: .9rem;
+    padding: .45rem .64rem;
+  }
+
+  .hero {
+    min-height: auto;
+    background-position: 62% center;
+  }
+
+  .hero-content {
+    padding: 5rem 0 5.4rem;
+  }
+
+  h1 { max-width: none; }
+
+  .services-grid,
+  .values-grid,
+  .projects-grid,
+  .testimonials-grid,
+  .footer-grid { grid-template-columns: 1fr; }
+
+  .project { min-height: 205px; }
+
+  .testimonials-grid .testimonial.wide {
+    grid-column: auto;
+  }
+
+  .services-head { margin-bottom: 2rem; }
+
+  .services-grid .service-card {
+    min-height: auto;
+    padding: 1.45rem;
+  }
+
+  .floating-btn {
+    left: .75rem;
+    min-width: 112px;
+    padding: .66rem .9rem;
+    font-size: .93rem;
+  }
+
+  .floating-btn.whatsapp { bottom: 4.9rem; }
+  .floating-btn.call { bottom: 1rem; }
+}
+
+.hero-actions {
+  display: flex;
+  gap: .8rem;
+  flex-wrap: wrap;
+}
+
+.btn-secondary {
+  display: inline-flex;
+  align-items: center;
+  justify-content: center;
+  text-decoration: none;
+  margin-top: 2.3rem;
+  border: 1px solid rgba(255,255,255,.45);
+  border-radius: 999px;
+  color: #fff;
+  padding: 1.08rem 1.6rem;
+  font-weight: 700;
+  background: rgba(255,255,255,.08);
+}
+
+.project-media {
+  padding: 0;
+  overflow: hidden;
+  min-height: auto;
+}
+
+.project-media img {
+  width: 100%;
+  aspect-ratio: 4 / 3;
+  object-fit: cover;
+  display: block;
+}
+
+.project-media figcaption {
+  padding: .9rem 1rem;
+  font-weight: 700;
+  color: #3b2e24;
+}
+
+.blog-main,
+.dashboard-main {
+  padding: calc(var(--section-space) * .6) 0 var(--section-space);
+}
+
+.blog-grid {
+  display: grid;
+  grid-template-columns: repeat(3, minmax(0,1fr));
+  gap: 1.4rem;
+}
+
+.blog-card,
+.panel {
+  border: 1px solid var(--line);
+  border-radius: var(--radius);
+  background: #fff;
+  padding: 1.4rem;
+  box-shadow: 0 16px 30px rgba(0,0,0,.04);
+}
+
+.blog-card time {
+  color: #7a7a7a;
+  font-size: .9rem;
+}
+
+.dashboard-grid {
+  display: grid;
+  grid-template-columns: 1fr 1fr;
+  gap: 1.4rem;
+}
+
+.dashboard-main form {
+  display: grid;
+  gap: .65rem;
+}
+
+.dashboard-main input,
+.dashboard-main textarea,
+.dashboard-main button {
+  font-family: inherit;
+  border-radius: 10px;
+}
+
+.dashboard-main input,
+.dashboard-main textarea {
+  border: 1px solid #ddd;
+  padding: .7rem;
+}
+
+.dashboard-main button {
+  border: 0;
+  padding: .75rem .9rem;
+  background: #111;
+  color: #fff;
+  cursor: pointer;
+}
+
+.helper {
+  color: #666;
+  font-size: .9rem;
+}
+
+.profile-print {
+  max-width: 900px;
+  margin: 1.5rem auto;
+  background: #fff;
+  border: 1px solid #ddd;
+  border-radius: 16px;
+  padding: 1.6rem;
+}
+
+.profile-print .actions {
+  margin-bottom: 1rem;
+}
+
+@media (max-width: 1080px) {
+  .blog-grid,
+  .dashboard-grid { grid-template-columns: 1fr; }
+}
diff --git a/assets/img/favicon.svg b/assets/img/favicon.svg
new file mode 100644
index 0000000000000000000000000000000000000000..057f25ff2e62a0099fc804a8669d31f16421789c
--- /dev/null
+++ b/assets/img/favicon.svg
@@ -0,0 +1,4 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
+  <rect width="64" height="64" rx="14" fill="#000"/>
+  <path d="M14 47L32 14L50 47H42L32 29L22 47H14Z" fill="#C7A27C"/>
+</svg>
diff --git a/assets/img/hero-texture.svg b/assets/img/hero-texture.svg
new file mode 100644
index 0000000000000000000000000000000000000000..ae0fe4f0f4f43e734455e90e3cb33137f1bc051a
--- /dev/null
+++ b/assets/img/hero-texture.svg
@@ -0,0 +1,15 @@
+<svg width="1920" height="1080" viewBox="0 0 1920 1080" fill="none" xmlns="http://www.w3.org/2000/svg">
+  <rect width="1920" height="1080" fill="#0C0C0C"/>
+  <g opacity="0.32">
+    <path d="M0 884C225 765 448 738 677 815C874 881 1017 949 1201 928C1455 899 1664 685 1920 688V1080H0V884Z" fill="#C7A27C"/>
+    <path d="M0 693C207 590 397 577 611 637C838 701 983 810 1218 789C1452 768 1664 571 1920 553V1080H0V693Z" fill="#3A3027"/>
+  </g>
+  <g opacity="0.17" stroke="#C7A27C" stroke-width="1.5">
+    <path d="M1260 0V1080"/>
+    <path d="M1370 0V1080"/>
+    <path d="M1480 0V1080"/>
+    <path d="M1590 0V1080"/>
+    <path d="M1700 0V1080"/>
+    <path d="M1810 0V1080"/>
+  </g>
+</svg>
diff --git a/assets/img/projects/project-01.svg b/assets/img/projects/project-01.svg
new file mode 100644
index 0000000000000000000000000000000000000000..a01295b2dc4ba3917f561bb3a215d9297589701b
--- /dev/null
+++ b/assets/img/projects/project-01.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 01</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-02.svg b/assets/img/projects/project-02.svg
new file mode 100644
index 0000000000000000000000000000000000000000..2a78c5c0a9a5d63b22a51715d9b49216f3227d5e
--- /dev/null
+++ b/assets/img/projects/project-02.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 02</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-03.svg b/assets/img/projects/project-03.svg
new file mode 100644
index 0000000000000000000000000000000000000000..1b2b84996adf45943d1b866902e145d6346eb8be
--- /dev/null
+++ b/assets/img/projects/project-03.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 03</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-04.svg b/assets/img/projects/project-04.svg
new file mode 100644
index 0000000000000000000000000000000000000000..79fe905d689ec3276c1abf504ed182cf18c95a2b
--- /dev/null
+++ b/assets/img/projects/project-04.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 04</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-05.svg b/assets/img/projects/project-05.svg
new file mode 100644
index 0000000000000000000000000000000000000000..70ec670a2e3330ba32bb1864443c00afdbfb2853
--- /dev/null
+++ b/assets/img/projects/project-05.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 05</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-06.svg b/assets/img/projects/project-06.svg
new file mode 100644
index 0000000000000000000000000000000000000000..b5551649c149f6a814896cdca7e781c4c60dbcea
--- /dev/null
+++ b/assets/img/projects/project-06.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 06</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-07.svg b/assets/img/projects/project-07.svg
new file mode 100644
index 0000000000000000000000000000000000000000..c5b997f643749225c38494c51749a041d015cb47
--- /dev/null
+++ b/assets/img/projects/project-07.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 07</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-08.svg b/assets/img/projects/project-08.svg
new file mode 100644
index 0000000000000000000000000000000000000000..ab21db121025c476a3f0760dcec0c2af4ea09a7a
--- /dev/null
+++ b/assets/img/projects/project-08.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 08</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-09.svg b/assets/img/projects/project-09.svg
new file mode 100644
index 0000000000000000000000000000000000000000..1a46a3384f8f93760df5c10a202bcea12d9c4255
--- /dev/null
+++ b/assets/img/projects/project-09.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 09</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-10.svg b/assets/img/projects/project-10.svg
new file mode 100644
index 0000000000000000000000000000000000000000..c557892f214e07efceac1b4193d49c628f1963fa
--- /dev/null
+++ b/assets/img/projects/project-10.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 10</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-11.svg b/assets/img/projects/project-11.svg
new file mode 100644
index 0000000000000000000000000000000000000000..df495df9b3929142e2f31ee4731449fca097c2d2
--- /dev/null
+++ b/assets/img/projects/project-11.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 11</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-12.svg b/assets/img/projects/project-12.svg
new file mode 100644
index 0000000000000000000000000000000000000000..bc72e2b0912983c3f0b2d16a3b12dcdba2b2a574
--- /dev/null
+++ b/assets/img/projects/project-12.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 12</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-13.svg b/assets/img/projects/project-13.svg
new file mode 100644
index 0000000000000000000000000000000000000000..6c8c77524ea1dee3993796b9b6ac49bb6fb426b7
--- /dev/null
+++ b/assets/img/projects/project-13.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 13</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-14.svg b/assets/img/projects/project-14.svg
new file mode 100644
index 0000000000000000000000000000000000000000..66920f814f5aec4e596d79f658224ebc1ac33ba2
--- /dev/null
+++ b/assets/img/projects/project-14.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 14</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-15.svg b/assets/img/projects/project-15.svg
new file mode 100644
index 0000000000000000000000000000000000000000..eed5dce4c46adfe684ea761599007f158552f7dd
--- /dev/null
+++ b/assets/img/projects/project-15.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 15</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-16.svg b/assets/img/projects/project-16.svg
new file mode 100644
index 0000000000000000000000000000000000000000..e606c208779b4ff2fa7b560962e1f4a32ac4ea2c
--- /dev/null
+++ b/assets/img/projects/project-16.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 16</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-17.svg b/assets/img/projects/project-17.svg
new file mode 100644
index 0000000000000000000000000000000000000000..92a0b8f8d86648c9333e9ba0492f125295296b3d
--- /dev/null
+++ b/assets/img/projects/project-17.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 17</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/img/projects/project-18.svg b/assets/img/projects/project-18.svg
new file mode 100644
index 0000000000000000000000000000000000000000..66ab7453639bc21a63d9cc83a872344dbbddba40
--- /dev/null
+++ b/assets/img/projects/project-18.svg
@@ -0,0 +1,7 @@
+<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 900">
+<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#f2ece4"/><stop offset="1" stop-color="#d8c6b1"/></linearGradient></defs>
+<rect width="1200" height="900" fill="url(#g)"/>
+<rect x="80" y="80" width="1040" height="740" fill="none" stroke="#c7a27c" stroke-width="6"/>
+<text x="600" y="430" text-anchor="middle" fill="#3b2f24" font-size="58" font-family="Arial">مشروع رقم 18</text>
+<text x="600" y="500" text-anchor="middle" fill="#5b4a38" font-size="30" font-family="Arial">استبدال هذه الصورة من لوحة التحكم بالصور الفعلية</text>
+</svg>
\ No newline at end of file
diff --git a/assets/js/main.js b/assets/js/main.js
new file mode 100644
index 0000000000000000000000000000000000000000..a635062cf5573c78dadd22a55f28560467d94b77
--- /dev/null
+++ b/assets/js/main.js
@@ -0,0 +1,125 @@
+(function () {
+  const header = document.querySelector('.site-header');
+  if (header) {
+    const onScroll = () => {
+      header.style.boxShadow = window.scrollY > 12 ? '0 8px 24px rgba(0,0,0,.08)' : 'none';
+    };
+    window.addEventListener('scroll', onScroll, { passive: true });
+    onScroll();
+  }
+
+  const defaultPosts = [
+    {
+      title: 'اختيار الإضاءة المثالية للمجالس الحديثة',
+      excerpt: 'دليل عملي سريع لاختيار حرارة اللون وتوزيع الإضاءة بما يحقق الراحة والفخامة.',
+      date: '2026-02-15'
+    },
+    {
+      title: 'أفضل حلول الجيبسنبورد للأسقف المعلقة',
+      excerpt: 'نوضح أكثر الأخطاء الشائعة في التنفيذ وكيف تتجنبها لضمان تشطيب متقن طويل العمر.',
+      date: '2026-02-12'
+    },
+    {
+      title: 'تنسيق الألوان في الديكور الداخلي السعودي',
+      excerpt: 'خريطة ألوان عملية تساعدك على الوصول إلى هوية داخلية متوازنة وراقية.',
+      date: '2026-02-08'
+    }
+  ];
+
+  const defaultProjects = Array.from({ length: 18 }, (_, i) => ({
+    title: `مشروع تنفيذي ${String(i + 1).padStart(2, '0')}`,
+    image: `assets/img/projects/project-${String(i + 1).padStart(2, '0')}.svg`
+  }));
+
+  const getData = (key, fallback) => {
+    try {
+      const raw = localStorage.getItem(key);
+      return raw ? JSON.parse(raw) : fallback;
+    } catch {
+      return fallback;
+    }
+  };
+
+  const setData = (key, value) => {
+    localStorage.setItem(key, JSON.stringify(value));
+  };
+
+  const blogList = document.getElementById('blogList');
+  if (blogList) {
+    const posts = getData('stylorista_blog_posts', defaultPosts);
+    blogList.innerHTML = posts
+      .map(
+        (p) => `
+          <article class="blog-card">
+            <time datetime="${p.date}">${p.date}</time>
+            <h3>${p.title}</h3>
+            <p>${p.excerpt}</p>
+          </article>`
+      )
+      .join('');
+  }
+
+  const projectsGrid = document.getElementById('projectsGrid');
+  if (projectsGrid) {
+    const projects = getData('stylorista_projects', defaultProjects);
+    projectsGrid.innerHTML = projects
+      .map(
+        (p) => `
+          <figure class="project project-media">
+            <img src="${p.image}" alt="${p.title}" loading="lazy" />
+            <figcaption>${p.title}</figcaption>
+          </figure>`
+      )
+      .join('');
+  }
+
+  const postForm = document.getElementById('postForm');
+  if (postForm) {
+    postForm.addEventListener('submit', (e) => {
+      e.preventDefault();
+      const form = new FormData(postForm);
+      const posts = getData('stylorista_blog_posts', defaultPosts);
+      posts.unshift({
+        title: form.get('title'),
+        excerpt: form.get('excerpt'),
+        date: form.get('date') || new Date().toISOString().slice(0, 10)
+      });
+      setData('stylorista_blog_posts', posts);
+      alert('تم حفظ المقال بنجاح.');
+      postForm.reset();
+    });
+  }
+
+  const projectForm = document.getElementById('projectForm');
+  if (projectForm) {
+    projectForm.addEventListener('submit', (e) => {
+      e.preventDefault();
+      const title = document.getElementById('projectTitle').value.trim();
+      const file = document.getElementById('projectImage').files[0];
+      if (!title || !file) {
+        alert('يرجى إدخال عنوان واختيار صورة.');
+        return;
+      }
+
+      const reader = new FileReader();
+      reader.onload = () => {
+        const projects = getData('stylorista_projects', defaultProjects);
+        projects.unshift({ title, image: reader.result });
+        setData('stylorista_projects', projects.slice(0, 30));
+        alert('تمت إضافة المشروع بنجاح.');
+        projectForm.reset();
+      };
+      reader.readAsDataURL(file);
+    });
+  }
+
+  const resetBtn = document.getElementById('resetData');
+  if (resetBtn) {
+    resetBtn.addEventListener('click', () => {
+      if (!confirm('سيتم حذف التعديلات المحلية للمدونة والمشاريع. هل أنت متأكد؟')) return;
+      localStorage.removeItem('stylorista_blog_posts');
+      localStorage.removeItem('stylorista_projects');
+      alert('تمت إعادة البيانات الافتراضية.');
+    });
+  }
+})();
diff --git a/assets/profile/company-profile.html b/assets/profile/company-profile.html
new file mode 100644
index 0000000000000000000000000000000000000000..d96741f3daaf22e6b70c78df8f7f27977e26928b
--- /dev/null
+++ b/assets/profile/company-profile.html
@@ -0,0 +1,43 @@
+<!doctype html>
+<html lang="ar" dir="rtl">
+<head>
+  <meta charset="UTF-8" />
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <title>بروفايل شركة ستايلوريستا</title>
+  <style>
+    body{font-family:Tahoma,Arial,sans-serif;background:#f6f6f6;margin:0;padding:18px;line-height:1.9}
+    .card{max-width:920px;margin:auto;background:#fff;border:1px solid #ddd;border-radius:16px;padding:24px}
+    h1,h2{margin:.2rem 0}
+    .muted{color:#555}
+    .btn{display:inline-block;background:#000;color:#fff;text-decoration:none;padding:.6rem 1rem;border-radius:9px}
+    .actions{display:flex;gap:.6rem;flex-wrap:wrap;margin-bottom:1rem}
+    ul{margin:0;padding-inline-start:1.2rem}
+    @media print{.actions{display:none} body{background:#fff;padding:0}.card{border:0;max-width:none}}
+  </style>
+</head>
+<body>
+  <div class="card">
+    <div class="actions">
+      <button class="btn" onclick="window.print()">تحميل البروفايل PDF</button>
+      <a class="btn" href="../../index.html">العودة للموقع</a>
+    </div>
+    <h1>بروفايل شركة ستايلوريستا</h1>
+    <p class="muted">لأعمال الديكورات الحديثة والجيبسنبورد</p>
+    <h2>من نحن</h2>
+    <p>ستايلوريستا شركة متخصصة في تقديم حلول التصميم الداخلي والديكورات الحديثة والجبسنبورد بتنفيذ احترافي يخدم احتياجات العملاء في السعودية بنبرة مؤسسية عالية الثقة.</p>
+    <h2>رؤيتنا</h2>
+    <p>صناعة مساحات داخلية راقية تعكس هوية العميل وتجمع بين الجمال، الدقة، والاستدامة.</p>
+    <h2>خدماتنا</h2>
+    <ul>
+      <li>التصميم الداخلي الشامل</li>
+      <li>الإضاءة الذكية</li>
+      <li>أعمال الديكورات المنزلية الحديثة</li>
+      <li>أعمال الجيبسنبورد للأسقف المعلقة</li>
+      <li>أعمال الدهانات الحديثة</li>
+      <li>الصيانة المستمرة</li>
+    </ul>
+    <h2>بيانات التواصل</h2>
+    <p>الهاتف: +966510499242<br>واتساب: +966507372654<br>البريد: info@stylorista.site<br>ساعات العمل: من 9 ص حتى 11 م</p>
+  </div>
+</body>
+</html>
diff --git a/blog.html b/blog.html
new file mode 100644
index 0000000000000000000000000000000000000000..64eb35c19d596973d116faae409fecbe38c33f1d
--- /dev/null
+++ b/blog.html
@@ -0,0 +1,32 @@
+<!doctype html>
+<html lang="ar" dir="rtl">
+<head>
+  <meta charset="UTF-8" />
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <title>مدونة ستايلوريستا</title>
+  <link rel="icon" type="image/svg+xml" href="assets/img/favicon.svg" />
+  <link rel="stylesheet" href="assets/css/style.css" />
+</head>
+<body>
+  <header class="site-header">
+    <div class="container nav-wrap">
+      <a class="logo" href="index.html">ستايلوريستا</a>
+      <nav>
+        <a href="index.html">الرئيسية</a>
+        <a href="dashboard.html">لوحة التحكم</a>
+      </nav>
+    </div>
+  </header>
+
+  <main class="blog-main container">
+    <header class="section-head">
+      <span class="section-label">مقالات احترافية</span>
+      <h1>مدونة ستايلوريستا</h1>
+      <p>نصائح عملية في التصميم الداخلي والجبسنبورد والإضاءة الحديثة. يمكن إضافة المقالات الجديدة من لوحة التحكم.</p>
+    </header>
+    <section class="blog-grid" id="blogList"></section>
+  </main>
+
+  <script src="assets/js/main.js"></script>
+</body>
+</html>
diff --git a/dashboard.html b/dashboard.html
new file mode 100644
index 0000000000000000000000000000000000000000..e6b1cf6539cda9dbf5a5f24deedab3a82a1ed59b
--- /dev/null
+++ b/dashboard.html
@@ -0,0 +1,59 @@
+<!doctype html>
+<html lang="ar" dir="rtl">
+<head>
+  <meta charset="UTF-8" />
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <title>لوحة التحكم | ستايلوريستا</title>
+  <link rel="icon" type="image/svg+xml" href="assets/img/favicon.svg" />
+  <link rel="stylesheet" href="assets/css/style.css" />
+</head>
+<body>
+  <header class="site-header">
+    <div class="container nav-wrap">
+      <a class="logo" href="index.html">ستايلوريستا</a>
+      <nav>
+        <a href="index.html">الرئيسية</a>
+        <a href="blog.html">المدونة</a>
+      </nav>
+    </div>
+  </header>
+
+  <main class="dashboard-main container">
+    <header class="section-head">
+      <span class="section-label">إدارة المحتوى</span>
+      <h1>لوحة التحكم</h1>
+      <p>هذه لوحة تحكم خفيفة تعمل محليًا داخل المتصفح لإضافة المشاريع والمقالات سريعًا بدون قاعدة بيانات.</p>
+      <p class="helper">مهم: بعد الإضافة قم بتصدير أو نسخ المحتوى النهائي يدويًا قبل مسح المتصفح لأن البيانات تُحفظ في LocalStorage.</p>
+    </header>
+
+    <section class="dashboard-grid">
+      <article class="panel">
+        <h3>إضافة مقال جديد للمدونة</h3>
+        <form id="postForm">
+          <input name="title" required placeholder="عنوان المقال" />
+          <input type="date" name="date" />
+          <textarea name="excerpt" rows="5" required placeholder="ملخص المقال"></textarea>
+          <button type="submit">حفظ المقال</button>
+        </form>
+      </article>
+
+      <article class="panel">
+        <h3>إضافة مشروع جديد للمعرض</h3>
+        <form id="projectForm">
+          <input id="projectTitle" required placeholder="عنوان المشروع" />
+          <input id="projectImage" type="file" accept="image/*" required />
+          <button type="submit">حفظ المشروع</button>
+        </form>
+      </article>
+    </section>
+
+    <section class="panel" style="margin-top:1.2rem">
+      <h3>أدوات سريعة</h3>
+      <p class="helper">- افتح الصفحة الرئيسية لمشاهدة المشاريع الجديدة. <br>- افتح صفحة المدونة لمشاهدة المقالات الجديدة. <br>- استخدم هذا الخيار عند الرغبة في العودة للنسخة الافتراضية.</p>
+      <button id="resetData" type="button">إعادة البيانات الافتراضية</button>
+    </section>
+  </main>
+
+  <script src="assets/js/main.js"></script>
+</body>
+</html>
diff --git a/index.html b/index.html
new file mode 100644
index 0000000000000000000000000000000000000000..5bf24049a49c30a0366574504f711794e51a134c
--- /dev/null
+++ b/index.html
@@ -0,0 +1,140 @@
+<!doctype html>
+<html lang="ar" dir="rtl">
+<head>
+  <meta charset="UTF-8" />
+  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
+  <title>ستايلوريستا لأعمال الديكورات الحديثة والجيبسنبورد</title>
+  <meta name="description" content="ستايلوريستا تقدم خدمات الديكورات الحديثة والجبسنبورد في السعودية بجودة تنفيذ دقيقة ونبرة مؤسسية عالية الثقة.">
+  <meta name="theme-color" content="#000000">
+  <link rel="icon" type="image/svg+xml" href="assets/img/favicon.svg" />
+  <link rel="preconnect" href="https://fonts.googleapis.com">
+  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
+  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
+  <link rel="stylesheet" href="assets/css/style.css" />
+  <script type="application/ld+json">
+  {
+   "@context": "https://schema.org",
+   "@type": "LocalBusiness",
+   "name": "ستايلوريستا",
+   "areaServed": "Jeddah",
+   "telephone": "+966510499242",
+   "url": "https://stylorista.site"
+  }
+  </script>
+</head>
+<body>
+  <header class="site-header">
+    <div class="container nav-wrap">
+      <a class="logo" href="#الرئيسية" aria-label="ستايلوريستا">ستايلوريستا</a>
+      <nav aria-label="التنقل الرئيسي">
+        <a href="#الخدمات">الخدمات</a>
+        <a href="#المشاريع">المشاريع</a>
+        <a href="blog.html">المدونة</a>
+        <a href="dashboard.html">لوحة التحكم</a>
+        <a href="#تواصل">تواصل</a>
+      </nav>
+    </div>
+  </header>
+
+  <main id="الرئيسية">
+    <section class="hero" aria-label="مقدمة ستايلوريستا">
+      <div class="hero-overlay"></div>
+      <div class="container hero-content">
+        <p class="hero-kicker">ستايلوريستا | تميز تنفيذي في الديكور الداخلي الحديث</p>
+        <h1>نصنع جودة داخلية عصرية تعكس الفخامة وتُترجم هوية المكان بثقة</h1>
+        <p>حلول تصميم وتنفيذ راقية بمعايير سعودية دقيقة، تمنح المساحة حضورًا احترافيًا متوازنًا بين الجمال والوظيفة.</p>
+        <div class="hero-actions">
+          <a class="btn-primary" href="https://wa.me/966507372654" target="_blank" rel="noopener">اطلب الخدمة الآن</a>
+          <a class="btn-secondary" href="assets/profile/company-profile.html" target="_blank" rel="noopener">تحميل بروفايل الشركة PDF</a>
+        </div>
+      </div>
+    </section>
+
+    <section id="الخدمات" class="section services-section">
+      <div class="container">
+        <header class="section-head services-head">
+          <span class="section-label">خدمات تنفيذية متكاملة</span>
+          <h2>خدماتنا</h2>
+          <p>حلول داخلية راقية تُنفذ بمنهج احترافي يضمن التوازن بين الجودة الجمالية والدقة الوظيفية.</p>
+        </header>
+        <div class="services-grid" aria-label="شبكة الخدمات">
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>التصميم الداخلي الشامل</h3><p>تصميم متكامل يترجم هوية المكان إلى تجربة عملية أنيقة.</p></article>
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>الإضاءة الذكية</h3><p>معالجة ضوئية مدروسة تعزز الراحة وتُظهر تفاصيل الديكور.</p></article>
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>أعمال الديكورات المنزلية الحديثة</h3><p>تنفيذ حلول ديكور عصرية تمنح المساحة طابعًا فاخرًا ثابتًا.</p></article>
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>أعمال الجيبسنبورد للأسقف المعلقة</h3><p>تشطيبات دقيقة بخطوط نظيفة ومستوى هندسي عالي الانضباط.</p></article>
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>أعمال الدهانات الحديثة</h3><p>دهانات احترافية بتناسق لوني أنيق وجودة ثابتة تدوم.</p></article>
+          <article class="service-card"><span class="icon" aria-hidden="true">◈</span><h3>الصيانة المستمرة</h3><p>متابعة دورية تحفظ جودة التنفيذ وتضمن استمرارية المظهر الراقي.</p></article>
+        </div>
+      </div>
+    </section>
+
+    <section id="المشاريع" class="section">
+      <div class="container">
+        <header class="section-head">
+          <span class="section-label">مشاريعنا السابقة</span>
+          <h2>معرض المشاريع</h2>
+          <p>تم إدراج صور مبدئية داخل الموقع. يمكنك استبدالها مباشرة بصورك الفعلية من لوحة التحكم.</p>
+        </header>
+        <div class="projects-grid" id="projectsGrid"></div>
+      </div>
+    </section>
+
+    <section id="آراء-العملاء" class="section alt testimonials-section">
+      <div class="container">
+        <header class="section-head testimonials-head">
+          <span class="section-label">تجارب موثوقة</span>
+          <h2>آراء العملاء</h2>
+          <p>شهادات حقيقية من عملائنا داخل المملكة تعكس جودة التنفيذ والانضباط في كل مرحلة.</p>
+        </header>
+
+        <div class="testimonials-grid" aria-label="تقييمات العملاء">
+          <article class="testimonial featured"><p class="stars" aria-label="تقييم خمس نجوم">★★★★★</p><p>نفّذوا تصميم المجلس عندنا بشكل راقٍ جدًا، وأكثر شيء أعجبني دقة التفاصيل وسلاسة التواصل من البداية للنهاية.</p><h3>م. خالد العتيبي — الرياض</h3></article>
+          <article class="testimonial"><p class="stars" aria-label="تقييم خمس نجوم">★★★★★</p><p>التشطيب ممتاز والالتزام بالوقت كان واضح.</p><h3>أميرة القحطاني — جدة</h3></article>
+          <article class="testimonial"><p class="stars" aria-label="تقييم خمس نجوم">★★★★★</p><p>فريق محترف في أعمال الجيبسنبورد والإضاءة، والنتيجة النهائية طلعت أنيقة وتناسب ذوقنا بالكامل.</p><h3>عبدالله الشهري — الدمام</h3></article>
+        </div>
+      </div>
+    </section>
+
+    <section class="cta-strip" aria-label="دعوة للتواصل">
+      <div class="container cta-wrap">
+        <div>
+          <h2>ابدأ مشروعك بثقة مع فريق تنفيذي يفهم مستوى تطلعاتك</h2>
+          <p>تواصل الآن عبر واتساب للحصول على استشارة سريعة تناسب طبيعة مشروعك.</p>
+        </div>
+        <a class="btn-primary" href="https://wa.me/966507372654" target="_blank" rel="noopener">تواصل عبر واتساب</a>
+      </div>
+    </section>
+  </main>
+
+  <footer id="تواصل" class="site-footer">
+    <div class="container footer-grid">
+      <section>
+        <h2>ستايلوريستا</h2>
+        <p>لأعمال الديكورات الحديثة والجيبسنبورد</p>
+      </section>
+      <section>
+        <h3>بيانات التواصل</h3>
+        <ul>
+          <li>الهاتف: <a href="tel:+966510499242">+966510499242</a></li>
+          <li>واتساب: <a href="https://wa.me/966507372654" target="_blank" rel="noopener">+966507372654</a></li>
+          <li>البريد: <a href="mailto:info@stylorista.site">info@stylorista.site</a></li>
+          <li>ساعات العمل: من 9 ص حتى 11 م</li>
+        </ul>
+      </section>
+      <section>
+        <h3>روابط مهمة</h3>
+        <ul>
+          <li><a href="blog.html">المدونة</a></li>
+          <li><a href="dashboard.html">لوحة التحكم</a></li>
+          <li><a href="assets/profile/company-profile.html" target="_blank">بروفايل الشركة</a></li>
+        </ul>
+      </section>
+    </div>
+  </footer>
+
+  <a class="floating-btn whatsapp" href="https://wa.me/966507372654" target="_blank" rel="noopener" aria-label="تواصل عبر واتساب">واتساب</a>
+  <a class="floating-btn call" href="tel:+966510499242" aria-label="اتصال الآن">اتصال الآن</a>
+
+  <script src="assets/js/main.js"></script>
+</body>
+</html>
diff --git a/release/stylorista-site.zip b/release/stylorista-site.zip
new file mode 100644
index 0000000000000000000000000000000000000000..54d502ca7da1b928d3f87a7e0724688333082589
GIT binary patch
literal 27011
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

literal 0
HcmV?d00001

diff --git a/robots.txt b/robots.txt
new file mode 100644
index 0000000000000000000000000000000000000000..8d10fdbd56f19e39acddaddea1bced561b132956
--- /dev/null
+++ b/robots.txt
@@ -0,0 +1,4 @@
+User-agent: *
+Allow: /
+
+Sitemap: https://stylorista.site/sitemap.xml
diff --git a/sitemap.xml b/sitemap.xml
new file mode 100644
index 0000000000000000000000000000000000000000..a8a467fe257bdbfd8651a8aa399dacc1132b6985
--- /dev/null
+++ b/sitemap.xml
@@ -0,0 +1,7 @@
+<?xml version="1.0" encoding="UTF-8"?>
+<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
+  <url><loc>https://stylorista.site/</loc></url>
+  <url><loc>https://stylorista.site/blog.html</loc></url>
+  <url><loc>https://stylorista.site/dashboard.html</loc></url>
+  <url><loc>https://stylorista.site/assets/profile/company-profile.html</loc></url>
+</urlset>
 
EOF
)
