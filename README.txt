مؤسسة عبدالمحسن علي السهلي - حائل | نظام شؤون الموظفين
=========================================================
الخطوات (مرة واحدة، حوالي ١٥ دقيقة، تحتاج كمبيوتر):

١) console.firebase.google.com ← Create project ← أي اسم.
٢) Build ← Authentication ← Get started ← فعّل Email/Password.
٣) Build ← Firestore Database ← Create database ← اختر منطقة قريبة (مثل me-central2) ← Production mode.
٤) Firestore ← Rules ← احذف المحتوى والصق محتوى ملف firestore.rules ← Publish.
٥) Project settings ← Your apps ← أيقونة </> (Web) ← سجّل التطبيق ← انسخ firebaseConfig والصقه في ملف config.js.
٦) الرفع (خياران):
   أ) Firebase Hosting: ثبّت Node.js ثم في مجلد التطبيق نفّذ:
        npm i -g firebase-tools
        firebase login
        firebase init hosting   (اختر المشروع، المجلد: . ، لا تستبدل index.html)
        firebase deploy
   ب) أسهل: افتح app.netlify.com/drop واسحب مجلد التطبيق. ثم من Firebase:
      Authentication ← Settings ← Authorized domains ← أضف رابط الموقع.
٧) من الآيفون: افتح الرابط في Safari ← زر المشاركة ← "إضافة إلى الشاشة الرئيسية".
٨) أول حساب تسجله من جوالك اضغط فيه "تفعيل حسابي" — يصبح صاحب صلاحية الاعتماد.
٩) من الموظفين: "تحميل الموظفين الـ١٢" ثم أضف الرواتب وبقية البيانات، وأضف الباقين يدوي أو إضافة جماعية.
١٠) الموظف يسجل حساباً بالرابط، وأنت تربطه ببطاقته من (الموظفون ← البطاقة ← الحساب المرتبط). بعدها يرفع إجازاته.
لمنح شخص آخر صلاحية القبول والرفض: تبويب "الصلاحيات" ← منح الصلاحية.
