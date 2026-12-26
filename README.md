# لعبة بارشي — تطبيق Android

يُبنى تطبيق Android من ملف `index.html` باستخدام Capacitor. لا يلزم تعديل نسخة اللعبة المنسوخة: سير العمل ينسخ الملف إلى مجلد الويب قبل إنشاء التطبيق.

## تنزيل APK تجريبي

1. افتح تبويب **Actions** واختر **Build Android APK**.
2. شغّل **Run workflow**، أو انتظر انتهاء البناء الذي يبدأ تلقائيًا بعد تحديث الفرع `main`.
3. افتح عملية البناء الناجحة ونزّل `parchi-debug-apk` من قسم **Artifacts**.
4. فك الضغط وثبّت `app-debug.apk` على جهاز Android.

هذه نسخة `debug` للاختبار وليست موقّعة للنشر في Google Play. اللعب المحلي يعمل دون إعداد إضافي؛ ميزات Firebase عبر الإنترنت تحتاج إلى إعداد Firebase صالح.

## البناء محليًا

يتطلب Node.js 22 أو أحدث وAndroid SDK وJava 21:

```bash
npm ci
mkdir -p www
cp index.html www/index.html
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

ملف APK الناتج: `android/app/build/outputs/apk/debug/app-debug.apk`.