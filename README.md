# ملك 2027

نسخة قابلة لإعادة الاستخدام من موقع `marina-2027`: نفس التصميم والغنية، صور تانية، والاسم ملك، وزرار **تعديل** يخلّي أي حد يغيّر الكلام لنفسه.

## الملفات

| الملف | إيه هو |
| --- | --- |
| `index.html` | الموقع كله (تصميم + كود + الكلام) |
| `song.mp3` | الأغنية، زي ما هي بدون أي تغيير |
| `photo-1.jpg` … `photo-8.jpg` | صور المعرض الجديدة (مصادرها تحت) |
| `manifest.webmanifest` | بيانات التطبيق (الاسم، الأيقونات) |
| `sw.js` | Service worker للعمل أوفلاين |
| `icon-192.png`, `icon-512.png` | أيقونات التطبيق |

## الصور ومصادرها

كلها من **Pexels**، تحت [Pexels License](https://www.pexels.com/license/): مجانية للاستخدام الشخصي والتجاري، تعديل مسموح، ومش مطلوب ذكر المصدر (المصدر مكتوب هنا للأمانة).

| الملف | الصورة | الرابط |
| --- | --- | --- |
| `photo-1.jpg` | اتنين ماشيين في الشارع | https://www.pexels.com/photo/diverse-young-happy-couple-walking-and-smiling-on-street-6147182/ |
| `photo-2.jpg` | بورتريه بنت بتضحك | https://www.pexels.com/photo/portrait-of-smiling-woman-3958866/ |
| `photo-3.jpg` | اتنين بيضحكوا مع بعض | https://www.pexels.com/photo/couple-laughing-together-6706774/ |
| `photo-4.jpg` | بورتريه شاب | https://www.pexels.com/photo/casual-portrait-of-a-young-man-outdoors-36571600/ |
| `photo-5.jpg` | اتنين على رصيف المترو | https://www.pexels.com/photo/a-couple-hugging-each-other-8555075/ |
| `photo-6.jpg` | رقصة في البيت | https://www.pexels.com/photo/a-romantic-couple-hugging-6463534/ |
| `photo-7.jpg` | بورتريه بنت | https://www.pexels.com/photo/smiling-woman-portrait-15162040/ |
| `photo-8.jpg` | اتنين واقفين قدام محل | https://www.pexels.com/photo/stylish-young-hispanic-couple-holding-hands-and-walking-on-street-during-weekend-6533156/ |

الصور مش عليها علامة مائية، وكلها شباب، ومحدش فيهم هو أو هي.

## زرار تعديل

- زرار **✏️ تعديل** فوق على الشمال، بيظهر بعد ما الباب يتفتح.
- بيطلب كلمة سر خاصة بالتعديل، غير كلمة سر الباب (كلمة سر التعديل مع فادي).
- بعدها تقدر تغيّر: اسمه، اسمها، كابشن الصور الثمانية، ونص الرسالة.
- التغييرات بتتحفظ في `localStorage` على الجهاز اللي عدّلت منه بس (مفتاح `mk2027.settings.v1`)، وبتفضل بعد الـ reload.
- الصور ثابتة، مش بتتغير من التعديل.
- زرار **رجّع الأصلي** بيرجّع كل حاجة زي الأول.

## النشر على GitHub Pages

1. اعمل ريبو جديد اسمه `malak-2027` على حساب `hdgshn`.
2. ارفع كل الملفات اللي هنا في الروت.
3. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `root` → Save.
4. الرابط هيبقى: `https://hdgshn.github.io/malak-2027/`

## ملاحظات تقنية

- مفاتيح التخزين كلها بادئتها `mk2027.` عشان متتعارضش مع أي موقع تاني على نفس الدومين (`hdgshn.github.io`).
- المعرض بيقرأ أبعاد كل صورة ويظبط نسبة الإطار بين 0.72 و 1.5 مع `object-fit: contain`، فمفيش قص للصور.
- الشات بيحاول يتوصل بـ Supabase؛ لو الجدول مش موجود بيرجع لشات محلي شغّال على نفس الجهاز.
