# كتاب الكسور العشرية التفاعلي

موقع ويب ثابت للصف الرابع الأساسي، الوحدة السادسة. نقطة البداية `public/index.html`، وفهرس الوحدة `public/book/index.html`، وفصل Papermorph عند `public/book/ch01/index.html`.

الفصل يستخدم ملفات المحرك الأصلية من [DozenTwelve/Papermorph](https://github.com/DozenTwelve/Papermorph): مشغل SVG، التوقيت، الدعم العربي وواجهة التمرين. نسخة الترخيص محفوظة في `public/book/lib/PAPERMORPH-LICENSE.txt`. التفاصيل المنهجية في [PAPERMORPH-REVIEW.md](PAPERMORPH-REVIEW.md).

المحتوى المعاد شرحه مستند إلى صفحات الدرس والتمارين في الملف المرفق، ص ٥٤–٦١. لم تُضمَّن صفحات PDF الأصلية أو صورها داخل الموقع. يحتوي الفصل على تسجيلات عربية MP3 داخل `public/book/ch01/audio/ar/`، وملف `timings.js` يربط التعليق بالمشاهد.

الموقع لا يحتاج خادماً أو قاعدة بيانات لزوار النسخة المنشورة؛ ملف البناء ينسخ محتويات `public/` كما هي. للتشغيل المحلي فقط:

```bash
python3 -m http.server 3000 --bind 0.0.0.0 --directory public
```
