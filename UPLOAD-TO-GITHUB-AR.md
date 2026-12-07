# رفع DevHub إلى GitHub من الهاتف

1. أنشئ مستودعاً جديداً باسم DevHub واجعله على الفرع main.
2. فك ضغط ملف المشروع على جهازك.
3. ارفع محتويات مجلد DevHub-app إلى جذر المستودع، وليس ملف ZIP نفسه.
4. تأكد أن المسار التالي موجود كما هو:
   .github/workflows/build-apk.yml
5. افتح تبويب Actions وانتظر انتهاء Build APK.
6. افتح عملية البناء الناجحة، ثم نزّل devhub-apk من Artifacts.

## مفتاح OpenAI

لا تضع المفتاح في HTML أو JavaScript أو داخل GitHub repository.
ملف backend/.env.example مثال فقط.

بعد نشر backend على استضافة Node.js تدعم HTTPS،
أضف OPENAI_API_KEY في إعدادات استضافة الخادم.

لا تستخدم المفتاح الذي سبق إرساله في المحادثة؛ ألغِه وأنشئ مفتاحاً جديداً.

## ملاحظة

GitHub Actions يبني APK فقط.
خادم AI منفصل ويجب نشره على استضافة Node.js.