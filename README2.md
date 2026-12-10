# GitHub Actions CI Practice | شرح بسيط بالعربي والإنجليزي

المشروع ده مثال صغير لفهم **Continuous Integration (CI)** باستخدام **GitHub Actions** و **Node.js**. الهدف مش تعلم JavaScript بالتفصيل، لكن فهم مين بيشغّل مين، وإزاي GitHub يعرف إن الاختبار نجح أو فشل.

## 1. Project Structure | شكل المشروع

```text
test-github-actions2/
├── .github/
│   └── workflows/
│       └── push-pr.yml   # GitHub Actions workflow
├── package.json          # npm project settings and test command
├── README.md             # This guide
└── src/
    ├── app.js            # Application code
    └── test.sh           # Bash test script
```

## 2. مين مسؤول عن إيه؟

| File | Role | شرح بسيط |
|---|---|---|
| `src/app.js` | Application | الكود الأساسي: Function بتستقبل اسم وترجع رسالة ترحيب. |
| `src/test.sh` | Test | بيشغّل الـ Function ويقارن النتيجة الفعلية بالمتوقعة. |
| `package.json` | npm configuration | بيعرّف أمر `npm test` وبيخليه يشغّل `bash src/test.sh`. |
| `.github/workflows/push-pr.yml` | CI automation | بيحدد إمتى GitHub Actions تشغّل الاختبار على Runner. |

## 3. The Flow | مين بينادي على مين؟

لما نكتب `npm test` من **root directory** بتاع المشروع:

1. **npm** تقرأ `package.json` وتدور على `scripts.test`.
2. تلاقي الأمر `bash src/test.sh` فتشغّله.
3. **Bash** ينفذ `test.sh`، والـ Script يستخدم **Node.js** علشان يستدعي `greet('Test')` من `app.js`.
4. الـ Function ترجع `Hello, Test!`، وNode.js تطبعها.
5. الـ Script يحفظ النص في `OUTPUT` ويقارنه بـ `EXPECTED`.
6. لو متساويين، يرجع `exit 0` (**Success**). لو مختلفين، يرجع `exit 1` (**Failure**).
7. `npm test` بترجع نتيجة الاختبار، وGitHub Actions بتحدد حالة الـ Step بناءً عليها.

**Short version:** `GitHub Actions → npm test → package.json → test.sh → app.js → test.sh (compare) → exit code → GitHub Actions`

## 4. Application | app.js

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

module.exports = greet;

if (require.main === module) {
  console.log(greet("World"));
}
```

- `greet(name)` هي Function بتاخد اسم وترجع نص.
- `module.exports = greet` بتسمح لملف تاني إنه يستورد الـ Function.
- `node src/app.js` يشغّل الملف مباشرة ويطبع `Hello, World!`.
- لما ملف تاني يعمل `require('./src/app')`، الجزء داخل `if (require.main === module)` **مش بيتنفذ**. الاختبار هو اللي بينادي `greet('Test')`.

## 5. Test Script | test.sh

```bash
#!/bin/bash
EXPECTED="Hello, Test!"
OUTPUT=$(node -e "console.log(require('./src/app')('Test'))")

if [ "$OUTPUT" == "$EXPECTED" ]; then
  echo "Test passed!"
  exit 0
else
  echo "Test failed! Expected '$EXPECTED' but got '$OUTPUT'"
  exit 1
fi
```

- `node -e` بيشغّل JavaScript مباشرة من الـ Command Line.
- `require('./src/app')` بيستورد الـ Function اللي عملنا لها Export.
- `('Test')` بينادي الـ Function بالقيمة `Test`.
- `console.log` بتطبع الناتج، و`$(...)` بتخزّنه في Bash variable اسمه `OUTPUT`.
- `exit 0` نجاح، و`exit 1` فشل. **ده اللي CI بتفهمه**.

> **مهم:** المسار `./src/app` هنا بيتحل بالنسبة للـ working directory اللي بنشغّل منه أمر Node.js. في المثال بنشغّل `npm test` من جذر المشروع.

## 6. package.json | ليه محتاجينه؟

```json
{
  "name": "simple-node-app",
  "version": "1.0.0",
  "description": "A simple Node.js app for GitHub Actions PR testing",
  "main": "src/app.js",
  "scripts": {
    "test": "bash src/test.sh"
  },
  "dependencies": {}
}
```

الجزء الأهم:

```json
"scripts": {
  "test": "bash src/test.sh"
}
```

ده معناه إن `npm test` هو **shortcut** لتشغيل الـ Bash Script.

### سؤال مهم: لو شيلنا `scripts.test`؟

**`npm test` مش هيشغّل الاختبار اللي كتبناه**. npm ممكن يظهر رسالة عن عدم وجود test script أو يستخدم default behavior حسب حالة المشروع وإصدار npm، لكن مش هيعرف لوحده إن المطلوب هو `src/test.sh`.

عندنا اختيارين:

1. نرجّع `"test": "bash src/test.sh"` في `package.json` (الأفضل هنا).
2. أو نغيّر الـ Workflow لتنفذ `run: bash src/test.sh` مباشرة بدل `run: npm test`.

**إذن:** `app.js` و`test.sh` يقدروا يفضلوا موجودين ويشتغلوا، لكن أمر `npm test` محتاج تعريف الـ Script.

## 7. GitHub Actions Workflow | الـ CI

الـ Workflow اللي بنستخدمها فكرتها كده:

```yaml
name: PR-Push workflow

on:
  push:
    branches:
      - main
      - "feature/**"
    paths:
      - "src/**"
  pull_request:
    branches:
      - main
      - "feature/**"

jobs:
  test-job:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4.4.0
      - name: Run tests
        run: npm test
```

**إيه اللي بيحصل؟**

1. GitHub يستقبل Event مطابق للـ Trigger.
2. يبدأ Workflow Run، ويجهز Runner بنظام Ubuntu.
3. `actions/checkout` تنزل الكود في Workspace على الـ Runner.
4. `npm test` تشغّل نفس سلسلة الاختبار اللي شرحناها.
5. لو الـ Command انتهت بـ `0`، الـ Step تنجح. لو Non-zero، تفشل.

**Trigger rules:**

- `push`: لازم الـ Branch تكون `main` أو `feature/**` **وكمان** فيه تغيير تحت `src/**`.
- `pull_request`: الـ **target/base branch** تكون `main` أو `feature/**`، ومفيش `paths` filter للـ PR في المثال.
- Merge للـ PR إلى `main` بيحدّث `main` وبيعمل Push Event؛ لكن الـ Push Workflow دي مش هتشتغل إلا لو شرط `src/**` اتحقق.
- وجود ملف Workflow في الـ Repo مش معناه إنه بيشتغل مع كل Commit؛ لازم شروط الـ Event تتحقق.

> المثال بيفترض إن Node.js وnpm متاحين على الـ Runner. في مشاريع حقيقية الأفضل إضافة `actions/setup-node` وتحديد Node.js version صراحة.

## 8. Try It Locally | جرّب بنفسك

من جذر المشروع:

```bash
node --version
npm --version
node src/app.js
npm test
```

**Expected output:**

- `node src/app.js` → `Hello, World!`
- `npm test` → `Test passed!` (مع معلومات npm الإضافية).

### تجربة فشل الاختبار

غيّر في `src/app.js`:

```javascript
return `Welcome, ${name}!`;
```

دلوقتي `test.sh` لسه متوقع `Hello, Test!`، لكن الـ App بترجع `Welcome, Test!`، فـ `npm test` هتفشل. لو عملت Push يطابق الـ Trigger، GitHub Actions هتظهر Failed Run.

بعد التجربة ارجع الكود الأصلي:

```javascript
return `Hello, ${name}!`;
```

## 9. Important Notes | افتكر دول

- **Application code** مش هو **Test code**: بنختبر سلوك التطبيق من برّه.
- **npm** مش بيخترع Test؛ بيشغّل الأمر اللي متعرّف في `package.json`.
- **Runner** هي بيئة تنفيذ الـ Job، مش جهازك المحلي.
- **Checkout** مهم علشان ملفات المشروع تكون موجودة على الـ Runner.
- **Exit code** هو الإشارة الأساسية لنجاح أو فشل الـ Command.
- الاختبار ده بيغطي حالة واحدة بس (`greet('Test')`)؛ نجاحه مش معناه إن كل حالات التطبيق متغطية.

**One-line takeaway:** CI بتشغّل Tests بشكل أوتوماتيكي على تغييرات الكود، وبتعرف النتيجة من أوامر الاختبار والـ Exit Codes.
