# روتيني — مشروع تحويل إلى APK

## الطريقة 1: بدون تثبيت شيء (GitHub Actions)
1. أنشئ حسابًا في github.com ثم مستودعًا جديدًا (New repository).
2. فك الضغط عن المشروع وارفع كل محتوياته (بما فيها مجلد .github) عبر Add file > Upload files من الكمبيوتر.
3. افتح تبويب Actions > Build APK > Run workflow، وانتظر نحو 5 دقائق.
4. من صفحة العملية حمّل routini-apk، فك الضغط وستجد app-debug.apk وثبّته على الهاتف.

## الطريقة 2: على الكمبيوتر
المتطلبات: Node.js 18+ وJDK 17 وAndroid Studio (أو Android SDK).
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
الملف الناتج: android/app/build/outputs/apk/debug/app-debug.apk

## التعديل
عدّل www/index.html ثم أعد npx cap sync android وابنِ من جديد.
