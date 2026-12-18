طريقة الرفع:
1) ارفع الملفات: index.html و package.json و capacitor.config.json على المستودع.
2) ملف البناء لازم يكون بالمسار .github/workflows/build.yml
   إذا ما قدرت ترفع المجلد من الموبايل: Add file ثم Create new file
   اكتب الاسم: .github/workflows/build.yml  والصق محتوى الملف BUILD-WORKFLOW.yml
3) افتح تبويب Actions، وبعد ما يخلص البناء افتح العملية ونزّل الـ APK من قسم Artifacts.
4) إذا فشل البناء، ابعث رسالة الخطأ لكلود.
