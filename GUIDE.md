# دليل الاستخدام التفصيلي للموقع

## 1. تثبيت الموقع محلياً

### الطريقة الأولى: الملفات الثابتة (الأسهل)
ببساطة انسخ جميع الملفات إلى مجلد على جهازك وافتح `index.html` في المتصفح.

### الطريقة الثانية: باستخدام خادم محلي

#### مع Python 3:
```bash
cd "c:\Users\THE DEV NINJA\Desktop\Web_Site_in"
python -m http.server 8000
```
ثم افتح: `http://localhost:8000`

#### مع Node.js:
```bash
npm install -g http-server
cd "c:\Users\THE DEV NINJA\Desktop\Web_Site_in"
http-server
```

#### مع VS Code:
1. ثبت extension: Live Server
2. انقر بزر اليمين على `index.html`
3. اختر "Open with Live Server"

## 2. إضافة والصور والفيديوهات

### إنشاء مجلد الصور:
```
images/
├── logo.png              (الحد الأدنى: 200x200px)
├── about.jpg             (الحد الأدنى: 600x400px)
├── hero-bg.mp4           (فيديو اختياري)
├── news1.jpg - news3.jpg  (400x250px)
└── gallery1-6.jpg        (300x300px مربع)
```

### نصائح لتحسين الصور:
- استخدم صيغ مضغوطة: JPG للصور، PNG للشفافية
- الأحجام الموصى بها:
  - الشعار: 200x200 بكسل (PNG)
  - صور الأخبار: 400x250 بكسل (JPG)
  - صور المعرض: 300x300 بكسل (JPG)

## 3. تعديل محتوى الصفحة الرئيسية

### تغيير اسم المعهد:
افتح `index.html` وابحث عن:
```html
<h1>المعهد الوطني المتخصص في التكوين المهني</h1>
<h2>عامر عامر الجيلالي - بن داود</h2>
```

استبدلها باسم المعهد الخاص بك.

### تحديث بيانات الاتصال:
ابحث عن قسم Contact وأكمل البيانات:
```html
<p>+213 XX XXX XXXX</p>  <!-- رقم الهاتف -->
<p>info@institut.dz</p>   <!-- البريد الإلكتروني -->
<p>الجزائر، بن داود</p>  <!-- العنوان -->
```

### إضافة برامج تدريبية جديدة:
انسخ هذا الكود في قسم البرامج:
```html
<div class="program-card">
    <i class="fas fa-[icon-name]"></i>
    <h3>اسم البرنامج</h3>
    <p>وصف البرنامج</p>
</div>
```

قائمة الأيقونات المتاحة: [Font Awesome Icons](https://fontawesome.com/icons)

## 4. إضافة أخبار جديدة

في قسم الأخبار، أضف:
```html
<article class="news-card">
    <img src="images/news-new.jpg" alt="الخبر">
    <div class="news-content">
        <span class="news-date">2026-05-10</span>
        <h3>عنوان الخبر</h3>
        <p>وصف الخبر...</p>
        <a href="#" class="read-more">اقرأ المزيد</a>
    </div>
</article>
```

## 5. تخصيص الألوان

### الطريقة السهلة:
في `css/style.css`، غيّر أول 5 سطور:
```css
:root {
    --primary-color: #EF2B2D;   /* اللون الأساسي (أحمر) */
    --secondary-color: #00A651; /* اللون الثانوي (أخضر) */
    --accent-color: #FFFFFF;    /* اللون المميز (أبيض) */
    --dark-bg: #1a1a1a;        /* خلفية داكنة */
    --light-bg: #f5f5f5;       /* خلفية فاتحة */
}
```

## 6. تفعيل وسائل التواصل الاجتماعي

في القسم Footer، ابحث عن Social Links وحدّث الروابط:
```html
<a href="https://www.facebook.com/yourpage" target="_blank">
    <i class="fab fa-facebook"></i>
</a>
```

استبدل `yourpage` برابط صفحتك الفعلي.

## 7. إضافة نموذج اتصال فعال

الكود الحالي يعرض رسالة فقط. لجعله فعالاً حقاً:

### خيار 1: استخدام FormSubmit
```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### خيار 2: استخدام Netlify Forms
```html
<form class="contact-form" netlify>
```

## 8. تحسين الأداء

### ضغط الصور:
استخدم أدوات مثل:
- [TinyJPG](https://tinyjpg.com/)
- [ImageOptim](https://imageoptim.com/)

### تحسين السرعة:
1. استخدم صيغ WebP للصور
2. استخدم CDN لـ Font Awesome
3. فعّل caching في المتصفح

## 9. نشر الموقع

### على Netlify:
1. ارفع ملفات المشروع إلى GitHub
2. اذهب إلى netlify.com
3. اختر "Connect from Git"
4. اربط مستودع GitHub

### على GitHub Pages:
```bash
# أنشئ repository اسمه: username.github.io
git add .
git commit -m "Initial commit"
git push origin main
```

### على خادم تقليدي:
ارفع الملفات عبر FTP إلى مجلد عام الويب.

## 10. الصيانة والتحديثات

### فحص الأخطاء:
1. افتح المتصفح
2. اضغط F12 (Developer Tools)
3. انظر إلى Console tab

### تحديث المحتوى بانتظام:
- أضف أخبار جديدة شهرياً
- حدّث المعرض بصور جديدة
- تحقق من روابط التواصل

## 11. نصائح إضافية

### تحسين SEO:
أضف في `<head>` من `index.html`:
```html
<meta name="description" content="وصف المعهد...">
<meta name="keywords" content="التكوين المهني، الجزائر">
<meta name="author" content="المعهد">
```

### إضافة Favicon:
```html
<link rel="icon" type="image/png" href="images/favicon.png">
```

### إضافة Manifest:
```html
<link rel="manifest" href="manifest.json">
```

## 12. المشاكل الشائعة والحلول

| المشكلة | الحل |
|--------|------|
| الصور لا تظهر | تحقق من مسار الملف بالضبط |
| القائمة لا تتحرك بسلاسة | تأكد من تحميل JavaScript |
| الموقع بطيء | ضغّط الصور والفيديوهات |
| المحتوى ملتصق على الهاتف | تحقق من `viewport` meta tag |

## 13. الدعم الإضافي

للمزيد من الموارد:
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Tricks](https://css-tricks.com/)
- [JavaScript Tutorial](https://javascript.info/)

---

**ملاحظة**: تذكر حفظ نسخة احتياطية من الملفات قبل إجراء تعديلات كبيرة!
