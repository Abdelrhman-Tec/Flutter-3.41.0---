# Flutter 3.41.0 - ملاحظات الإصدار

## نظرة عامة
إصدار Flutter 3.41.0 يجلب تحسينات كبيرة عبر جميع المنصات مع التركيز على الأداء، إمكانية الوصول، والوظائف الجديدة.

---

## أبرز المميزات الجديدة

### 1. نظام النوافذ المتعدد (Multi-Window System)
- دعم النوافذ العادية على Linux و macOS و Windows
- دعم نوافذ الحوار (Dialog Windows) على جميع المنصات
- دعم نوافذ التلميحات (Tooltip Windows)
- دعم النوافذ المنبثقة (Popup Windows)

**الفائدة:** يمكنك الآن بناء تطبيقات سطح مكتب أكثر احترافية مع نوافذ متعددة!

---

### 2. تحسينات واجهة المستخدم (UI Enhancements)

#### Material Design
- `FloatingActionButtonTheme` - إدارة أفضل لأزرار الإجراءات العائمة
- `SnackBarTheme` - تخصيص موحد لرسائل SnackBar
- `DropdownMenu` محسّن مع خيارات جديدة:
  - `decorationBuilder` - تخصيص الشكل الخارجي
  - `errorBuilder` - معالجة الأخطاء
  - `selectOnly` - وضع القراءة فقط

#### Cupertino (iOS Style)
- دعم السحب (Drag Handle) في `CupertinoSheet`
- فجوة علوية قابلة للتخصيص في `CupertinoSheet`
- تحسينات في `CupertinoSwitch` للانجذاب للجوانب عند السحب

---

### 3. إمكانية الوصول (Accessibility) - تحسينات ضخمة

- دعم `RadioGroup` مع إعلانات صوتية محسّنة
- مستويات العناوين (Heading Levels) للقراء الصوتية
- تحسين إعلانات الحالة لـ VoiceOver و TalkBack
- دعم `blockAccessibilityFocus` لمنع التركيز على عناصر معينة
- تحسينات في جداول الدلالات للخلايا

**أمثلة:**
```dart
// RadioGroup الجديد
RadioGroup(
  children: [
    Radio(value: 1),
    Radio(value: 2),
  ],
)

// مؤشرات التحميل مع إمكانية الوصول
CircularProgressIndicator(
  semanticsLabel: 'جاري التحميل',
)
```

---

### 4. أدوات جديدة (New Widgets)

#### `DeviceOrientationBuilder`
```dart
DeviceOrientationBuilder(
  builder: (context, orientation) {
    if (orientation == Orientation.portrait) {
      return PortraitLayout();
    }
    return LandscapeLayout();
  },
)
```

#### `RepeatingAnimationBuilder`
```dart
RepeatingAnimationBuilder(
  duration: Duration(seconds: 2),
  builder: (context, value) {
    return Transform.rotate(
      angle: value * 2 * pi,
      child: Icon(Icons.refresh),
    );
  },
)
```

#### `CarouselView.builder`
```dart
CarouselView.builder(
  itemCount: 10,
  itemBuilder: (context, index) {
    return Card(child: Text('Item $index'));
  },
)
```

---

### 5. الأداء والتحسينات التقنية

#### الصور والرسومات
- إيقاف مؤقت لصور GIF
- تحسين التخزين المؤقت للصور مع Headers
- دعم `ColorFilter.saturation` للتشبع
- دعم `ImageFilter` مع تأثيرات الضبابية على iOS

#### الأداء العام
- تحسين حساب `Semantics` للأطفال
- تحسينات في `MatrixUtils.forceToPoint`
- تحسين `ColoredBox` للأداء
- دعم الرسومات المتجهة بأسماء المتغيرات

---

### 6. منصة Android

- رفع الحد الأدنى لـ SDK إلى 24 (Android 7.0)
- تحسين تغيير حجم المحتوى الديناميكي
- تحسين دعم HEIF لفك تشفير الصور
- دعم Gradle 9 مع إزالة التحذيرات
- تحسين معالجة أحداث اللمس المتعدد
- دعم `SetSemanticsTreeEnabled` لشجرة الدلالات

---

### 7. منصة iOS

- دعم UIScene Migration في القوالب الجديدة
- تحسين دورة حياة Autofill
- دعم تغيير حجم المحتوى الديناميكي
- توليد ExportOptions.plist تلقائياً للتوقيع اليدوي
- تحسينات في `FlutterSceneLifeCycleProvider`

---

### 8. منصة Web

- تطبيق Impeller على الويب (WIMP)
- تحسين تحميل Service Worker
- دعم WASM بخيط واحد في Chrome Extensions
- تحسين `resizeToAvoidBottomInset` على Android Web
- إصلاح مشاكل التركيز في Chrome الحديث
- دعم `--web-define` لحقن المتغيرات في البناء

---

### 9. Linux و Windows و macOS

#### Linux
- دمج خيوط المنصة و UI بشكل افتراضي
- دعم قناة `/accessibility`
- إضافة خطClaude's response was interruptedRetryملف redme كامل4:09 AMتمام! هنا الملف الكامل بدون أي إيموجي:
markdown# Flutter 3.41.0 - ملاحظات الإصدار

## نظرة عامة
إصدار Flutter 3.41.0 يجلب تحسينات كبيرة عبر جميع المنصات مع التركيز على الأداء، إمكانية الوصول، والوظائف الجديدة.

---

## أبرز المميزات الجديدة

### 1. نظام النوافذ المتعدد (Multi-Window System)
- دعم النوافذ العادية على Linux و macOS و Windows
- دعم نوافذ الحوار (Dialog Windows) على جميع المنصات
- دعم نوافذ التلميحات (Tooltip Windows)
- دعم النوافذ المنبثقة (Popup Windows)

**الفائدة:** يمكنك الآن بناء تطبيقات سطح مكتب أكثر احترافية مع نوافذ متعددة!

---

### 2. تحسينات واجهة المستخدم (UI Enhancements)

#### Material Design
- `FloatingActionButtonTheme` - إدارة أفضل لأزرار الإجراءات العائمة
- `SnackBarTheme` - تخصيص موحد لرسائل SnackBar
- `DropdownMenu` محسّن مع خيارات جديدة:
  - `decorationBuilder` - تخصيص الشكل الخارجي
  - `errorBuilder` - معالجة الأخطاء
  - `selectOnly` - وضع القراءة فقط

#### Cupertino (iOS Style)
- دعم السحب (Drag Handle) في `CupertinoSheet`
- فجوة علوية قابلة للتخصيص في `CupertinoSheet`
- تحسينات في `CupertinoSwitch` للانجذاب للجوانب عند السحب

---

### 3. إمكانية الوصول (Accessibility) - تحسينات ضخمة

- دعم `RadioGroup` مع إعلانات صوتية محسّنة
- مستويات العناوين (Heading Levels) للقراء الصوتية
- تحسين إعلانات الحالة لـ VoiceOver و TalkBack
- دعم `blockAccessibilityFocus` لمنع التركيز على عناصر معينة
- تحسينات في جداول الدلالات للخلايا

**أمثلة:**
```dart
// RadioGroup الجديد
RadioGroup(
  children: [
    Radio(value: 1),
    Radio(value: 2),
  ],
)

// مؤشرات التحميل مع إمكانية الوصول
CircularProgressIndicator(
  semanticsLabel: 'جاري التحميل',
)
```

---

### 4. أدوات جديدة (New Widgets)

#### `DeviceOrientationBuilder`
```dart
DeviceOrientationBuilder(
  builder: (context, orientation) {
    if (orientation == Orientation.portrait) {
      return PortraitLayout();
    }
    return LandscapeLayout();
  },
)
```

#### `RepeatingAnimationBuilder`
```dart
RepeatingAnimationBuilder(
  duration: Duration(seconds: 2),
  builder: (context, value) {
    return Transform.rotate(
      angle: value * 2 * pi,
      child: Icon(Icons.refresh),
    );
  },
)
```

#### `CarouselView.builder`
```dart
CarouselView.builder(
  itemCount: 10,
  itemBuilder: (context, index) {
    return Card(child: Text('Item $index'));
  },
)
```

---

### 5. الأداء والتحسينات التقنية

#### الصور والرسومات
- إيقاف مؤقت لصور GIF
- تحسين التخزين المؤقت للصور مع Headers
- دعم `ColorFilter.saturation` للتشبع
- دعم `ImageFilter` مع تأثيرات الضبابية على iOS

#### الأداء العام
- تحسين حساب `Semantics` للأطفال
- تحسينات في `MatrixUtils.forceToPoint`
- تحسين `ColoredBox` للأداء
- دعم الرسومات المتجهة بأسماء المتغيرات

---

### 6. منصة Android

- رفع الحد الأدنى لـ SDK إلى 24 (Android 7.0)
- تحسين تغيير حجم المحتوى الديناميكي
- تحسين دعم HEIF لفك تشفير الصور
- دعم Gradle 9 مع إزالة التحذيرات
- تحسين معالجة أحداث اللمس المتعدد
- دعم `SetSemanticsTreeEnabled` لشجرة الدلالات

---

### 7. منصة iOS

- دعم UIScene Migration في القوالب الجديدة
- تحسين دورة حياة Autofill
- دعم تغيير حجم المحتوى الديناميكي
- توليد ExportOptions.plist تلقائياً للتوقيع اليدوي
- تحسينات في `FlutterSceneLifeCycleProvider`

---

### 8. منصة Web

- تطبيق Impeller على الويب (WIMP)
- تحسين تحميل Service Worker
- دعم WASM بخيط واحد في Chrome Extensions
- تحسين `resizeToAvoidBottomInset` على Android Web
- إصلاح مشاكل التركيز في Chrome الحديث
- دعم `--web-define` لحقن المتغيرات في البناء

---

### 9. Linux و Windows و macOS

#### Linux
- دمج خيوط المنصة و UI بشكل افتراضي
- دعم قناة `/accessibility`
- إضافة خط Adwaita Sans كخط احتياطي
- دعم نصوص وتلميحات إدخال النص

#### Windows
- دعم Visual Studio 2026
- إصلاح مشكلة مفتاح Enter بعد فقدان التركيز
- تحسينات في سحب شريط العنوان
- دعم GPUs عالية الطاقة

#### macOS
- تطبيق النوافذ العادية ونوافذ الحوار
- تحديثات في أنماط قوالب Linux Runner

---

### 10. أدوات التطوير (Developer Tools)

- معاينة الأدوات (Widget Preview) مع Inspector مدمج
- دعم `flutter run -d all` محسّن
- تحسين رسائل الخطأ ل Gradle
- دعم `--cross-origin-isolation` لتطبيقات الويب
- تحسينات في Hot Reload/Restart
- إضافة دعم لوحة المفاتيح السيريلية

---

## إصلاحات مهمة

### إصلاحات الأداء
- إصلاح تعطل `EditableText` في بيئة 0x0
- إصلاح قفزة عناصر `ReorderableList` عند عكس الاتجاه
- إصلاح مشاكل `DropdownMenu` مع التصفية
- إصلاح تسرب الذاكرة في عدة أدوات

### إصلاحات إمكانية الوصول
- VoiceOver لا يعلن عن حالة `ButtonSegment`
- تحسين إعلانات `ExpansionTile`
- إصلاح معلومات القوائم في TalkBack

### إصلاحات المنصات
- تشغيل WebView في Android بعد التكبير
- أخطاء Xcode Cache على iOS
- تحسين استقرار Windows

---

## تحديثات التبعيات

- **Dart SDK:** تحديث إلى 3.9
- **Gradle:** دعم Gradle 9
- **AGP:** تحديث قوالب Android Gradle Plugin
- **Kotlin:** تحديث نسخة Kotlin

---

## تغييرات مهمة (Breaking Changes)

1. **Android:** الحد الأدنى لـ SDK الآن 24 (كان 21)
2. **بعض الأدوات:** إزالة `activeColor` (استخدم `fillColor` بدلاً منه)
3. **Material:** تغيير المؤشر الافتراضي للفأرة في الأزرار

---

## موارد إضافية

- [الوثائق الرسمية](https://docs.flutter.dev)
- [دليل الترقية](https://docs.flutter.dev/release/upgrade)
- [قناة Discord](https://discord.gg/flutter)

---

## خلاصة

Flutter 3.41.0 يمثل قفزة نوعية مع:
- دعم متقدم للنوافذ المتعددة
- تحسينات ضخمة في إمكانية الوصول
- أداء محسّن عبر جميع المنصات
- أدوات جديدة تسهل التطوير
- دعم أفضل لمنصات سطح المكتب

**نوصي بالتحديث لجميع المطورين للاستفادة من هذه التحسينات!**

---

## المساهمون

شكراً لأكثر من 200 مساهم جديد في هذا الإصدار! 

لمزيد من التفاصيل، راجع [ملاحظات الإصدار الكاملة](https://github.com/flutter/flutter/releases).

---

**تاريخ الإصدار:** فبراير 2026
**النسخة:** 3.41.0
**نوع الإصدار:** Stable Release
