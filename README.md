# محاكي الامتحان العملي — CSTE4103 Cloud Computing

موقع ثابت (HTML + CSS + JavaScript) لاختبار النفس على مختبرات Lab 1, 2, 3, 4, 6. لا يحتاج خادماً ولا تسجيل دخول، والتقدم محفوظ في المتصفح (localStorage).

- `index.html` — الواجهة والمنطق كاملاً.
- `questions.json` — بنك الأسئلة. عدّله لإضافة أسئلة دون لمس الكود.

## إضافة سؤال

كل مختبر قسم (section) داخل `sections`. أضف السؤال داخل `questions` للقسم المناسب، وأعطه `id` فريداً (مثل `L4-082`).
في `mcq` و `command` و `scenario` ضع الإجابة الصحيحة في `answer` (رقم الخيار يبدأ من 0)؛ الخيارات تُخلط تلقائياً في كل محاولة.

| type | الحقول |
|---|---|
| `mcq` — اختيار من متعدد | `q`, `options[]`, `answer`, `explain` |
| `tf` — صح / خطأ | `q`, `answer` (true / false), `explain` |
| `command` — أي أمر مناسب؟ | مثل `mcq` (الخيارات تظهر بخط الأوامر) |
| `scenario` — ما المناسب؟ | مثل `mcq` |
| `order` — ترتيب الخطوات | `q`, `steps[]` بالترتيب الصحيح، `explain` |
| `compare` — مقارنة | `q`, `a`, `b`, `rows[{c, a, b}]`, `model`, `explain` |

```json
{"id":"L6-085","lab":"Lab 6","type":"tf","q":"docker ps -a lists stopped containers too.","answer":true,"explain":"صحيح."}
```

> عند فتح `index.html` مباشرة من الجهاز (file://) يطلب الموقع اختيار `questions.json` يدوياً، لأن المتصفح يمنع قراءة الملفات تلقائياً. على الرابط المنشور يعمل مباشرة.
