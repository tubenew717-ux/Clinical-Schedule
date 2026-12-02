# جدول العيادات الأسبوعي — مركز ناصر عبدالمحسن السعيد التخصصي لعلاج أسنان الأطفال

# Weekly Clinical Schedule — Naser Al-Saeed Specialized Pediatric Dentistry Center

صفحة واحدة (`index.html`) بدون أي مكتبات خارجية أو خادم.

A single static page (`index.html`) — no build step, no dependencies.

## الملفات / Files

| الملف | الوصف |
|---|---|
| `index.html` | التطبيق كاملاً (HTML + CSS + JavaScript) |
| `naser.png` | شعار المركز — **أضفه بنفسك** بجانب `index.html` |
| `moh.png` | شعار وزارة الصحة — **أضفه بنفسك** بجانب `index.html` |

## المميزات / Features

- ثلاث صفحات: **Weekly clinical schedule** (الشيفتان الصباحي والمسائي) و**Summary** (ورقة رسمية للطباعة) و**Vacation** (الإجازات).
- قوائم اختيار للأطباء (طبيب أو اثنان) والتمريض وحالة كل يوم (✓ / ✗ / Early Departure / Late Arrival / Shift Swap)، ولكل حالة لون.
- تصفية بالضغط على أي حالة في الدليل الملوّن.
- اختيار الأسبوع من قائمة (كل أسابيع 2026–2027)، ولكل أسبوع بياناته.
- تبديل تلقائي للشيفتات: كل أسبوع جديد يُبنى من أقرب أسبوع مع تبديل الصباحي بالمسائي.
- الإجازات: يُحسب عدد الأيام تلقائياً، ويظهر اسم الطبيب بالأحمر، وتُقفل أيامه في الجدول.
- طباعة A4 بالعرض لكل صفحة.

## التشغيل / Run

افتح `index.html` في المتصفح مباشرة، أو انشره على **GitHub Pages**:

1. ارفع الملفات إلى مستودع جديد.
2. من **Settings → Pages** اختر الفرع `main` والمجلد `/ (root)`.
3. سيظهر الرابط بعد دقائق.

## حفظ البيانات / Data storage

البيانات تُحفظ في `localStorage` داخل متصفح كل مستخدم فقط، ولا تُرسل إلى أي خادم ولا تُشارك بين الأجهزة.
Data lives in each user's browser (`localStorage`); it is not shared between devices.

## التعديل / Customizing

كل البيانات الابتدائية في `index.html` داخل الدوال `initial()` و`initialSOHP()` والمصفوفة `DOCTORS`.
