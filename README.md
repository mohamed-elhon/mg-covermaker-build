# MG Cover Maker — build pipeline

هذا الريبو العام يحتوي فقط على workflow البناء و README. الكود المصدري كامل في الريبو الخاص
`mohamed-elhon/mg-covermaker` ولا يظهر هنا أبداً.

## إزاي البناء بيشتغل

1. الـworkflow (`.github/workflows/android-release.yml`) يعمل checkout للريبو الخاص باسم
   `mohamed-elhon/mg-covermaker` عن طريق `actions/checkout` بالتوكن المخزن في السيكرت `SRC_TOKEN`.
2. يجهز الأدوات: Java 17 + Flutter 3.24.5 (نفس نسخة باقي تطبيقات MG).
3. يشغّل `app/tool/fetch_fonts.sh` (ينزّل الخطوط المفتوحة OFL من google/fonts) ثم
   `app/tool/make_assets.py` (يولّد مكتبة العناصر والخلفيات والأيقونات).
4. يشغّل `flutter pub get` ثم `flutter analyze` ثم `flutter test` (أي فشل يوقف البناء).
5. يبني نسختين موقّعتين: `app-release.apk` (universal) و APKs مفصولة لكل ABI
   (`app-arm64-v8a-release.apk` وغيرها) بنفس الـkeystore الثابت في الريبو الخاص.
6. لو التشغيل من تاج `v*` أو من Run workflow مع خانة `version` مكتوبة (مثال `1.0.0`)
   ينشر GitHub Release باسم `v<version>` في هذا الريبو ويارفع عليه الـAPKات.
7. التطبيق نفسه بيقرأ `releases/latest` من هذا الريبو ويعرض التحديث مع حجمه وشريط تحميل
   وزر تثبيت (نفس آلية MG GX Remote).

مفيش أي خطوة بترفع كود مصدري في هذا الريبو: الـartifact الوحيد هو APKات البناء.

## خطوة واحدة مطلوبة: إضافة SRC_TOKEN

الـworkflow محتاج توكن يقدر يقرأ الريبو الخاص `mg-covermaker`:

1. اعمل Personal Access Token (fine-grained) من GitHub → Settings → Developer settings →
   Personal access tokens → Fine-grained tokens → Generate new token.
2. Repository access: اختر **Only select repositories** → `mohamed-elhon/mg-covermaker`.
3. Permissions → Repository permissions → **Contents: Read-only** (و **Metadata: Read-only**
   بتتضاف تلقائي). اعمل Generate وانسخ التوكن.
4. افتح ريبو `mg-covermaker-build` → **Settings → Secrets and variables → Actions →
   New repository secret**.
   - Name: `SRC_TOKEN`
   - Secret: الصق التوكن.

> التوكن الكلاسيكي (classic PAT) بمستوى `repo` كمان بيشتغل، بس الـfine-grained أنضف.

## إزاي تشغّل البناء

- أول مرة (أو أي إصدار جديد): تبويب **Actions** → **Android Release** → **Run workflow** →
  اكتب `version` (مثلاً `1.0.0`) → Run. لو سبته فاضي هيعمل بناء بس من غير Release.
- أي push على `main` في هذا الريبو أو على تاج `v*` يشغّل البناء كمان.
- بعد ما البناء ينجح، الـRelease بيظهر في **Releases** وبيبقى متاح فوراً كتحديث جوه التطبيق.

## ملاحظات

- التوقيع بنفس `app/android/app/covermaker-release.p12` الموجود في الريبو الخاص، فالتحديث
  يتركب فوق القديم بدون مسح التطبيق.
- تطوير الكود نفسه يكون في `mohamed-elhon/mg-covermaker` (الريبو الخاص) ثم تشغيل البناء هنا.
