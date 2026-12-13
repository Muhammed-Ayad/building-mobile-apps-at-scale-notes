<div dir="rtl">

# التحدي الثامن من كتاب <span dir="ltr">Building Mobile Apps at Scale</span>: <span dir="ltr">Accessibility</span> ♿

🔗 [البوست على LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7536739903745773568/)

---

إحنا دايما بنهتم بالـ UI والـ UX لكن فيه جانب مهم بيتنسي وهو Accessibility

ببساطة: إزاي نخلي التطبيق سهل الاستخدام ومتاح للجميع بما فيهم الأشخاص اللي عندهم صعوبات في الرؤية أو السمع أو التفاعل مع الجهاز؟

### 1. أهمية Accessibility

مش مجرد Nice to Have لكنها جزء أساسي من جودة التطبيق وبتحسن تجربة الاستخدام لمختلف المستخدمين

### 2. قارئات الشاشة (Screen Readers)

VoiceOver على iOS

TalkBack على Android

الأدوات دي بتساعد المستخدمين المكفوفين وضعاف البصر على فهم محتوى الشاشة والتنقل بين عناصرها

الـ Widgets في Flutter زي Text وElevatedButton بتوفر معلومات للـ Screen Reader تلقائيا، ولو احتجنا نضيف وصف أو نغير اللي بيقراه بنلف العنصر بـ Widget اسمه Semantics

### 3. تباين الألوان (Color Contrast)

لازم يكون فيه تباين مناسب بين النص والخلفية، والمعيار الشائع (WCAG AA) بيطلب 4.5:1 للنص العادي و3:1 للنص الكبير

وكمان ما نعتمدش على اللون وحده لتوصيل المعلومة، مثلا لو فيه Error في Form مش كفاية نغير لون الـ Border للأحمر، الأفضل نعرض رسالة توضح المشكلة

(معيار WCAG AA) هو المستوى اللي المفروض نلتزم بيه كحد أدنى لإتاحة التطبيق للجميع

### 4. تكبير حجم الخط (Font Scaling)

Flutter بيحترم إعدادات تكبير الخط تلقائيا عن طريق TextScaler، لكن الـ Layout لازم يستوعب الحجم الجديد من غير ما النص يتقص أو يخرج بره العناصر

علشان كده لازم ناخد بالنا من Fixed Heights ونختبر الشاشات بأحجام خطوط مختلفة

### 5. الاهتمام بإمكانية الوصول من البداية (Accessibility from the Start)

إضافتها أثناء التصميم والتخطيط أسهل بكتير من تأجيلها لما بعد اكتمال التطبيق

ممكن ندخلها ضمن الـ Feature Planning بدل ما نضطر نعدل عدد كبير من الـ Widgets والـ Layouts بعدين

### 6. اختبار Accessibility

ممكن نختبرها بأكتر من طريقة:

- **Automated Testing:** زي التحقق من وجود Accessibility Labels
- **Manual Testing:** باستخدام VoiceOver وTalkBack
- **Beta Testing:** الحصول على Feedback من مستخدمين بيعتمدوا على تقنيات Accessibility
- **During Development:** الاختبار المستمر أثناء التطوير

### 7. من تجربتي مع Flutter 👨‍💻

**التجربة الأولى: Font Scaling في Production App**

اشتغلت على تطبيق Production فيه Features كتير واتطلب مني دعم Font Scaling

حاولت أتحكم في Text Scaling من مستوى MaterialApp لكن الحل ماكانش مناسب لاحتياج الـ Business

اضطريت أعدل عدد كبير من الـ Widgets لأن أجزاء كتير من الـ UI كانت مبنية على Fixed Heights وDimensions

ومع تكبير الخط ظهرت مشاكل زي قص النصوص وخروجها من حدود العناصر

**التجربة التانية: TalkBack في تطبيق Freelance**

اشتغلت على تطبيق Android وكان مطلوب دعم المستخدمين المكفوفين

استخدمت TalkBack لاختبار التطبيق واستفدت من Semantics لتحسين الأوصاف للعناصر اللي محتاجة توضيح

التعديلات كانت محدودة نسبيا مقارنة بتجربة Font Scaling

**الدرس من التجربتين:**

تكلفة تطبيق Accessibility بتختلف حسب طبيعة التطبيق وطريقة بنائه، لكن الاهتمام بيها من البداية بيوفر تعديلات كتير بعدين

---

جربت قبل كده تشتغل على Accessibility؟ إيه أكتر حاجة وقفت قدامك؟

#BuildingMobileAppsAtScale #Flutter #Accessibility #MobileDevelopment

</div>
