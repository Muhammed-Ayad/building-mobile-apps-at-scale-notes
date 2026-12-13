<div dir="rtl">

# التحدي التاسع من كتاب <span dir="ltr">Building Mobile Apps at Scale</span>: <span dir="ltr">CI/CD & The Build Train</span> 🚂

🔗 [البوست على LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7537849249850441728/)

---

إصدار نسخة جديدة مش مجرد Build ورفع على المتجر، لازم يبقى عندنا Release Process واضحة

### 1. التكامل والتسليم المستمر (CI/CD)

الـ CI/CD بيساعدنا نأتمت خطوات زي Build وTesting وDeployment

وiOS وAndroid ليهم Build Systems مختلفة، بينما App Store Review محتاج موافقة Apple

### 2. خدمة جاهزة ولا نظام داخلي؟ (Managed vs. In-house)

ممكن نستخدم خدمات زي Bitrise أو نبني Infrastructure داخلية، الكتاب ذكر تجربة Uber في بناء نظامها، لكن الحل الداخلي محتاج فريق يصونه ويطوره ومش مناسب لكل الشركات

### 3. قطار الإصدارات (The Build Train)

تخيل إن كل Release قطار لازم يعدي على محطات قبل ما يوصل للمستخدمين: Automated Tests وManual Testing وLocalization وPerformance Checks وBeta Testing وStore Submission

مش شرط كل فريق يستخدم نفس المحطات، لكن المهم نعرف كل إصدار وصل لفين

اوبر Uber بنت نظام داخلي للمتابعة اسمه Metro

### 4. مراحل الإصدار (Release Stages)

- **Dev / Nightly:** نسخ داخلية لاكتشاف المشاكل بدري
- **Dogfood / Beta:** تجربة النسخة داخليا أو مع مجموعة مختبرين
- **General Availability / Staged Rollout:** إتاحة التطبيق للمستخدمين أحيانا بشكل تدريجي

### 5. معدل الإصدارات (Release Cadence)

هل ننشر كل أسبوع ولا كل أسبوعين؟ مفيش اختيار يناسب كل الفرق، المهم نراعي طبيعة التطبيق وقدرة الفريق على الاختبار

تأخير الإصدارات بيخلي التغييرات تتراكم ويصعب تتبع الـ Regression

### 6. بوابات الجودة (Release Quality Gates)

قبل ما ننشر أي نسخة لازم نتأكد إن الـ Features الأساسية شغالة كويس، ومفيش Crashes جديدة، وإن كل حاجة تمام قبل ما الإصدار يوصل للمستخدمين

### 7. من تجربتي: عملية إصدار نسخة (Release Process)

في مشروع اشتغلت عليه كنا بنشتغل Sprints مدتها أسبوعين، بنحاول نخلص الـ Features يوم الثلاثاء ونطلع Build لفريق QA

لو ظهرت Bugs بنصلحها ونطلع نسخة جديدة، بعد موافقة QA بنسلمها للـ Business لمراجعة الـ Features، وبعد موافقتهم QA بيعمل Quick Test على الوظائف الأساسية قبل النشر

### 8. تجربتي مع أتمتة الإصدار (Release Automation)

استخدمت Fastlane مع Firebase App Distribution في مشروع Android، كنت بشغل Script من الـ Terminal يعمل Build ويرفع النسخة على Firebase ويبعت Email للـ Testers بوجود إصدار جديد

التشغيل كان يدوي لكن خطوات الـ Build والـ Distribution مؤتمتة، وممكن ربط الـ Workflow بأحداث زي Push أو Merge باستخدام GitHub Actions أو Codemagic علشان يبدأ تلقائيا

وده الفرق بين Script بنشغله بنفسنا وبين CI/CD Pipeline بتبدأ حسب أحداث محددة

الكتاب عن Mobile Development عموما، مش Flutter تحديدا

#Flutter #MobileDevelopment #CICD #Fastlane

</div>
