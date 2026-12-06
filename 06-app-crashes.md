<div dir="rtl">

# التحدي السادس من كتاب <span dir="ltr">Building Mobile Apps at Scale</span>: <span dir="ltr">App Crashes</span> 💥

🔗 [البوست على LinkedIn — الجزء الأول](https://www.linkedin.com/feed/update/urn:li:activity:7532727844511084544/)

🔗 [البوست على LinkedIn — الجزء الثاني](https://www.linkedin.com/feed/update/urn:li:activity:7533447581348265984/)

---

## الجزء الأول

تخيل إن المستخدم فاتح التطبيق وبيعمل حاجة مهمة وفجأة التطبيق يقفل لوحده
الموضوع مش مجرد Bug وخلاص ده ممكن يضايق المستخدم ويخليه يسيب التطبيق أو حتى يكتب عنه Review سلبي
عشان كده مهم نعرف الأعطال بتحصل ليه ونتابعها باستمرار

### 1. متابعة الأعطال (Track Your Crashes) 📊
مش كفاية إننا نعرف إن التطبيق وقع المهم نعرف إيه اللي حصل قبل ما يقع
عشان كده بنحتاج نجمع معلومات زي:
Exception وStack Trace
الأحداث اللي حصلت قبل الـ Crash
نوع الجهاز وإصدار الـ OS
إصدار التطبيق
كمان بنحتاج نتابع نسبة الـ Sessions اللي انتهت بـ Crash ونشوف هل النسبة دي بتتحسن مع كل Release ولا لأ
الكتاب بيذكر إن Uber كانت مهتمة بمتابعة معدلات الـ Crashes من مراحلها الأولى

### 2. أدوات تتبع الأعطال (Crash Reporting Tools) 🛠️
بدل ما نحاول نعرف كل مشكلة يدويا فيه أدوات بتساعدنا نجمع تقارير الأعطال ونحللها زي Firebase Crashlytics وSentry وBugsnag.
Firebase Crashlytics بيوفر حاجات زي:
Crash Reporting وتجميع المشاكل المتشابهة
Stack Traces ومعلومات الجهاز والـ OS
Custom Logs وKeys وNon-fatal Errors
Crash Insights وتنبيهات للمشاكل

أما Sentry فبيوفر:
Crash وError Monitoring
Breadcrumbs ودي بتساعدنا نعرف الأحداث اللي حصلت قبل المشكلة
Performance Monitoring وDistributed Tracing
Session Replay في المنصات المدعومة
Release Health وإدارة الـ Issues

طب أختار أنهي واحدة؟
مفيش واحدة أفضل في كل الحالات Firebase Crashlytics ممكن يكون كافي لو محتاج Crash Reporting بشكل أساسي لكن Sentry بيوفر إمكانيات أوسع في الـ Observability
فالأفضل تختار حسب احتياجات التطبيق مش لمجرد إن أداة فيها Features أكتر

### 3. تقارير الأعطال على المنصات (Crash Reports on iOS & Android)
حتى من غير أدوات خارجية كل منصة بتوفر طرق لمتابعة الأعطال

على iOS: النظام بيقدر يولد Crash Reports على الجهاز وApple ممكن تجمع تقارير التشخيص من المستخدمين اللي وافقوا على مشاركتها

على Android: عندنا Google Play Console وAndroid Vitals ومن خلالهم نقدر نتابع مؤشرات الاستقرار ونراجع Crash Reports وStack Traces

وطبعا ممكن نستخدم أدوات خارجية عشان نحصل على معلومات إضافية تساعدنا في التحليل

### 4. فوائد أدوات التتبع الخارجية (Third-party Crash Reporting)
استخدام الأدوات دي مش بس بيساعدنا نعرف إن فيه Crash لكنه بيوفر حاجات تانية مهمة:

More Diagnostic Information: نعرف الأحداث اللي حصلت قبل المشكلة
Better Reporting: نجمع التقارير ونقارن بين iOS وAndroid
Monitoring & Alerting: توصلنا تنبيهات لما تظهر مشكلة جديدة أو معدل مشكلة يزيد
Integrations: نربط الأدوات بخدمات زي GitHub وJira

وطبعا لازم نختار الأداة حسب احتياجاتنا لأن ممكن نحتاج نتابع ANRs أو Memory وPerformance كمان مش الـ Crashes بس
وده كان الجزء الأول، وفي الجزء التاني هنتكلم عن بناء نظام Crash Reporting داخلي وإعادة إنتاج الأعطال وتحليلها وتحديد أولويات الإصلاح وقياس استقرار التطبيق

سؤال:
بتستخدم Firebase Crashlytics ولا Sentry ولا أداة تانية؟ وإيه اللي بيخليك تختارها؟

#Flutter #MobileDevelopment #SoftwareEngineering #AppStability #CrashReporting #BuildingMobileAppsAtScale

## الجزء الثاني

في الجزء الأول اتكلمنا عن متابعة الـ Crashes والأدوات اللي بتساعدنا نعرف أسبابها
لكن معرفة إن فيه Crash مش كفاية محتاجين نفهم حصل ليه ونعرف نكرره ونحدد أولويات إصلاحه

### 5. هل نبني نظام Crash Reporting خاص بينا؟
في البداية استخدام أدوات جاهزة زي Firebase Crashlytics أو Sentry غالبا بيكون اختيار عملي
لكن مع نمو التطبيق ممكن احتياجاتنا تزيد ونحتاج إمكانيات مش متوفرة بالشكل المناسب وساعتها نفكر في بناء نظام داخلي
الكتاب بيذكر إن Uber بدأت بأدوات خارجية وبعد كده طورت نظام خاص يناسب احتياجاتها
وده مش معناه إن بناء نظام خاص أفضل دايما القرار بيعتمد على احتياجات التطبيق وتكلفة التطوير والصيانة

### 6. إعادة إنتاج المشكلة وفهمها (Reproducibility & Debuggability) 🔍
من أصعب المواقف إن Crash يظهر عند مستخدم لكن مانعرفش نكرره عندنا
ممكن يكون مرتبط بجهاز معين أو إصدار OS أو خطوات عملها المستخدم قبل المشكلة
عشان كده محتاجين معلومات تساعدنا نفهم اللي حصل زي:
Stack Trace عشان نحدد مكان المشكلة
Breadcrumbs وLogs للأحداث اللي سبقت الـ Crash
نوع الجهاز وإصدار التطبيق والـ OS
خطوات المستخدم وقت حدوث المشكلة لما تكون متاحة
كل ما المعلومات دي تكون أوضح هيكون أسهل علينا نعيد المشكلة ونفهم سببها

### 7. نصلح أنهي Crash الأول؟ (Prioritizing Crashes)
مش كل Crash ليه نفس الأولوية
ممكن مشكلة تأثر على آلاف المستخدمين ومشكلة تانية تحصل لمستخدم واحد بس لكن عدد المستخدمين مش العامل الوحيد

فيه عوامل تانية بنحتاج نبص عليها:
Impact: تأثير المشكلة على المستخدم
Affected Users: عدد المستخدمين المتأثرين
Feature Importance: أهمية الـ Feature اللي فيها المشكلة
Customer Lifetime Value (CLV): قيمة المستخدم على المدى الطويل
Cost to Fix: تكلفة ووقت الإصلاح
Opportunity Cost: إيه اللي هنأجله أو نسيبه عشان نصلح المشكلة دي؟

الهدف إننا نصلح المشاكل حسب تأثيرها وأولويتها مش لمجرد إنها ظاهرة في التقارير

### 8. استقرار التطبيق (App Stability) 📈
إزاي نعرف إن التطبيق مستقر؟ مش كفاية نتابع عدد الـ Crashes محتاجين كمان نقيس نسبة جلسات الاستخدام اللي انتهت من غير Crash
وده اللي بنسميه Crash-free Sessions
الـ Session هي فترة استخدام المستخدم للتطبيق وCrash-free Sessions بتوضح نسبة الجلسات اللي انتهت من غير Fatal Crash

بنحسبها كالتالي:
Crash-free Sessions (%) =
(Sessions without Fatal Crashes ÷ Total Sessions) × 100
مثال: لو عندنا 100,000 Session و10 منها انتهت بـ Fatal Crash، النتيجة هتكون 99.99%

طب كـ Flutter Developer أتابع الرقم ده إزاي؟
لو بتستخدم Firebase Crashlytics مش محتاج تحسبه بنفسك هتلاقيه في Dashboard داخل Firebase Console وتقدر تقارن استقرار إصدارات التطبيق المختلفة
مثلا لو النسبة قلت بعد Release جديد دي إشارة إنك محتاج تراجع الـ Crashes اللي ظهرت مع الإصدار ده
الكتاب بيعتبر الوصول لـ 99.99% أو أكتر مستوى World-class Reliability

لكن خد بالك المقياس ده بيركز على الـ Fatal Crashes ومش بيقيس كل الـ Non-fatal Errors أو الـ ANRs

ملحوظة: لو لسه مقريتش الجزء الأول أنصحك تبدأ بيه الأول لأن الجزئين مرتبطين ببعض وبيكملوا بعض 💡

#Flutter #MobileDevelopment #SoftwareEngineering #AppStability #CrashReporting #BuildingMobileAppsAtScale

</div>
