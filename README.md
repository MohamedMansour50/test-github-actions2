تخيل إنك واقف داخل:

~/test-github-actions2

ونفذت:

npm test

اللي بيحصل بالترتيب:

Step 1: npm

تقرأ package.json.

وتكتشف إن الـ Test Script هي:

bash src/test.sh

Step 2: Bash

تشغّل ملف test.sh.

Step 3: test.sh

تطلب من Node.js تنفيذ الـ Function الموجودة في app.js:

greet("Test")

Step 4: app.js

الـ Function ترجع:

Hello, Test!

Step 5: test.sh

تقارن النتيجة بـ:

Hello, Test!

Step 6: النتيجة

بما إن القيمتين متساويتين:

Test passed!

والـ Script ترجع:

exit 0

وبالتالي npm test تنتهي بنجاح.

7. نرجع بقى لـ GitHub Actions

فاكر الـ Workflow اللي كتبته؟

jobs:
  test-job:
    runs-on: ubuntu-latest
 
    steps:
      - name: Checkout code
        uses: actions/checkout@v4.4.0
 
      - name: Run tests
        run: npm test

الـ Workflow مش محتاجة تعرف تفاصيل الـ Function ولا طريقة الاختبار.

هي بتعمل حاجتين:

أولًا: تنزّل ملفات المشروع على الـ Runner باستخدام checkout.

ثانيًا: تنفذ:

npm test

ومن هنا بيبدأ نفس التسلسل اللي شرحناه.

GitHub Actions بتشوف الـ Exit Code النهائي:

0 → الـ Step نجحت ✅
Non-zero → الـ Step فشلت ❌

بافتراض إن Node.js وnpm متاحين وإن مفيش أخطاء تشغيل أخرى.

app.js: الكود اللي بنختبره.
test.sh: بيستدعي الكود ويقارن النتيجة بالمتوقع.
package.json: بيعرّف أمر npm test اللي بيشغّل test.sh.
GitHub Actions: بتشغّل npm                       test تلقائيًا على الـ Runner وبتعرض نجاح أو فشل الاختبار.
