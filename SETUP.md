# خطوات إعداد "مخططي"

## ١) الرفع على GitHub Pages
ارفع الملفات دي في نفس الـrepository: `index.html`، `privacy.html`، `manifest.webmanifest`، `sw.js`، `icon.svg`، `icon-192.png`، `icon-512.png`، `og-image.png`.
- من Settings ثم Pages: Deploy from a branch، الفرع `main`.
- في `og-image.png` داخل `index.html` (سطر `og:image`) غيّر المسار للينك كامل، مثلًا `https://اسمك.github.io/planner/og-image.png`.
- في `privacy.html` غيّر `[حط بريدك هنا]` ببريدك.

## ٢) حفظ Drive التلقائي (Client ID)
1. Google Cloud Console ثم New Project.
2. APIs & Services ثم Library ثم فعّل **Google Drive API**.
3. OAuth consent screen: External، واملا اسم التطبيق وبريدك، وحط رابط الموقع ورابط `privacy.html`.
4. Scopes: ضيف `.../auth/drive.appdata` بس، وبعدها اضغط **Publish app**.
5. Credentials ثم Create credentials ثم OAuth client ID، النوع Web application، و Authorized JavaScript origins: `https://اسمك.github.io`.
6. انسخ الـClient ID وحطه في `index.html` مكان `YOUR_CLIENT_ID.apps.googleusercontent.com`.

## ٣) التحدي الجماعي (Supabase)
1. اعمل مشروع على supabase.com (مجاني).
2. Authentication ثم Providers ثم فعّل **Anonymous sign-ins**.
3. SQL Editor: الزق محتوى `supabase.sql` وشغّله.
4. بعدين ضيف أول كتاب بالسطر اللي في آخر الملف (insert into challenges ...).
5. Project Settings ثم API: انسخ **Project URL** و**anon public key** وحطهم في `index.html` مكان `YOUR_SUPABASE_URL` و`YOUR_SUPABASE_ANON_KEY`.

## ٤) قايمة اختبار على موبايلك (مهمة)
- [ ] الصفحة بتفتح، والـ١٠ تبويبات شغالة.
- [ ] الخلفية المتحركة ظاهرة، ولو لأ جرب تفتح في Chrome.
- [ ] "ستوري اليوم (صورة)" بتفتح قايمة المشاركة وبتبعت الصورة لإنستجرام.
- [ ] "Day One (كتابة)" بتفتح التطبيق بالنص.
- [ ] زرار "اربط Google Drive" بيطلب الإذن، وبعد تعديل صغير بتلاقي الملف اتحفظ (Drive ثم Manage apps).
- [ ] تنبيهات المتصفح بتظهر في الوقت، وملف التقويم بيتفتح في Google Calendar.
- [ ] الصفحة بتفتح بدون إنترنت بعد أول زيارة.
- [ ] التحدي: اسجل صفحة من جهازين مختلفين وتشوف الترتيب في الاتنين.
- [ ] ثبّت الصفحة على الشاشة الرئيسية، واضغط مطولًا على الأيقونة وجرب الاختصارات.
