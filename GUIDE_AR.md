# الدليل (هذا يلغي أي دليل قبله)

## مين شو
- صهيب: القطعة، الإشارة، كشف السقوط
- آدم: الخادم، السحابة، التطبيق، أدوات البيانات
- سوا: شكل الرسائل، جمع البيانات، الاختبار، التقرير

## صهيب: أول مرة
ارفع الملفات (في نافذة أوامر داخل ciminaresp):
```
git checkout -B setup/manager
git add .
git commit -m "add agents and plan"
git push -u origin setup/manager
```
على GitHub: زر Compare & pull request، ثم Create، ثم Merge.
ثم: Settings > Collaborators (أضف آدم).
وبعدها: Settings > Branches > قاعدة على main: طلب دمج مع موافقة واحدة.

## آدم: أول مرة
```
git clone https://github.com/HAJJAJ5/ESP32-S3.git
cd ESP32-S3
git checkout -b adam/hub-setup
```

## كل يوم (الاثنين)
قبل البدء احفظ شغلك، ثم:
```
git checkout main
git pull origin main
git checkout اسم-فرعك
git merge main
```
ثم في OpenCode اختر مساعدك (sohaib-dev أو adam-dev) واكتب /today واسمك.

## لما تخلص مهمة
```
git add .
git commit -m "وصف قصير"
git push -u origin اسم-فرعك
```
- صهيب (نسخة التيرمنال، reviewer): لشغله /review اسم-فرعه ، ولشغل آدم /pull-review اسم-فرع-آدم
- فيه أخطاء: صاحب الشغل يصلح ويرفع، ثم مراجعة من جديد
- نظيف: صاحب الشغل يفتح Pull Request، والثاني يوافق ويدمج

## المدير (صهيب، نسخة التيرمنال)
بعد دمج شغل جديد، كل يومين أو ثلاثة: /sync
ثم ارفع ملفات plan و briefs بنفس طريقة أي شغل.

## تنبيه
نسخة التيرمنال ونسخة سطح المكتب على نفس المجلد، فتغيير الفرع في واحدة يغيره للثانية.
احفظ شغلك (commit) قبل ما تبدل الفرع.
