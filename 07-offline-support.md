<div dir="rtl">

# التحدي السابع من كتاب <span dir="ltr">Building Mobile Apps at Scale</span>: <span dir="ltr">Offline Support</span> 📡

🔗 [البوست على LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7535280760312774656/)

---

تخيل إن المستخدم بيستخدم تطبيقك وفجأة الإنترنت قطع أو بقى بطيء
هل التطبيق هيقف؟ هل البيانات هتضيع؟ ولو النت رجع، إزاي نكمل من آخر نقطة؟
دي تحديات لازم نفكر فيها وإحنا بنبني تطبيقات الموبايل

### 1. نتاكد من الاتصال الحقيقي (Reliable Connectivity)
اتصال الجهاز بـ Wi-Fi مش معناه إن الإنترنت شغال فعلا
ممكن يكون متصل بشبكة محتاجة تسجيل دخول او مفيش نت اصلا وبالتالي الجهاز Online لكن مش قادر يوصل للـ Backend
عشان كده ممكن نحتاج  للوصول إلى Endpoint أو Domain معروف ونتاكد هل شغل ولا ايه

### 2. سرعة الاتصال ومده الاستجابة (Network Speed & Latency)
لازم نفرق بين:
Network Speed: سرعة نقل البيانات
Latency: الوقت اللي الطلب بيستغرقه عشان يوصل للسيرفر ويرجع الرد
المهم إن التطبيق يتعامل مع جودة الشبكة مش مجرد كونه Online أو Offline

### 3. حفظ البيانات والمزامنة (Local Persistence & Sync)
لو المستخدم عدل بيانات وهو Offline لازم نحفظ التغييرات محليا ونزامنها مع الـ Backend لما الاتصال يرجع
ولو شكل البيانات اتغير بعد تحديث التطبيق هنحتاج Data Migrations للتعامل مع البيانات القديمة

### 4. نحدد الوظائف المتاحه في حاله عدم وجود إنترنت (Offline Feature Scope)
مش لازم كل Features التطبيق تشتغل Offline نحدد الوظائف الأساسية ونبدأ بيها وبعدها نوسع الدعم حسب الاستخدام والـ Feedback وكل ده بيرجع Business Requirements

### 5. إعادة المحاولة (Timeouts & Retries)
تخيل إننا بعتنا Request ومفيش Response رجع في الوقت المتوقع فقررنا نعمل Retry
لكن ممكن الطلب الأول يكون لسه بيتنفذ على السيرفر وده ممكن يسبب تكرار العملية أو Race Conditions
لازم نحدد إمتى نعمل Timeout أو Retry وإزاي نفرق بين بطء الشبكة ومشكلة في الـ Backend

### 6. اختلاف البيانات بين الأجهزة (Multi-device Sync)
لو المستخدم عدل نفس البيانات من جهازين واحد Offline والتاني Online أنهي تعديل نعتمده؟
لازم يكون عندنا Conflict Resolution Strategy واضحة
الكتاب بيذكر ETag وIf-Match كوسيلة لاكتشاف التعديلات الأحدث قبل تحديث البيانات

### 7. إعادة المحاولة بأمان (Idempotency)
تخيل إن المستخدم عمل Payment Request والسيرفر نفذ الدفع لكن الـ Response ما وصلش للتطبيق
لو بعتنا الطلب تاني ممكن المستخدم يتخصم منه مرتين
الحل إن الـ Backend يدعم Idempotency Keys عشان يمنع تنفيذ نفس العملية أكتر من مرة ولازم المفتاح يفضل محفوظ حتى بعد إغلاق التطبيق أو حدوث Crash وده محتاج تنسيق بين فريق الـ Mobile وفريق الـ Backend

### 8. البساطة والاختبار (Keep It Simple & Test)
الكتاب بينصح باستخدام Immutable States وSync Strategies واضحة واختبار التطبيق في ظروف شبكة مختلفة
من الأدوات:
iOS: Network Link Conditioner
Android: Network Speed Settings في Emulator

هل حد اشتغل قبل كده على Offline Support او  Offline-First في Flutter؟ وإيه المشاكل اللي قبلتك؟

#BuildingMobileAppsAtScale #Flutter #MobileDevelopment #SoftwareEngineering

</div>
