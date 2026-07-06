# Service Hub — الفيديوهات التعليمية لباقة Google AI Pro

صفحة عرض للفيديوهات التعليمية الخاصة بباقة **Google AI Pro**، مع زر طلب الباقة عبر واتساب.

## المحتوى
- `index.html` — الصفحة الكاملة (HTML + CSS + JS في ملف واحد، بدون أي اعتماديات باك-إند).

## النشر على Vercel
الموقع ثابت (static)، يكفي ربط الريبو بـ Vercel وسيتم خدمة `index.html` تلقائيًا على الروت.

1. ادخل على [vercel.com](https://vercel.com) وسجّل بحساب GitHub.
2. **Add New → Project** ثم اختر ريبو `Service-Video`.
3. اترك كل الإعدادات كما هي (Framework: **Other**) واضغط **Deploy**.

## إضافة فيديو جديد
افتح `index.html` وأضِف عنصرًا جديدًا في نهاية مصفوفة `videos` بنفس شكل باقي العناصر:

```js
{
  title: "اسم الأداة",
  desc: "وصف بسيط سطر واحد",
  link: "https://youtu.be/....",
  tools: ["Tool 1", "Tool 2"],
  points: ["نقطة 1", "نقطة 2"]
}
```
