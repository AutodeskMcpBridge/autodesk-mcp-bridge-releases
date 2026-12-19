# Autodesk MCP Bridge

اربط **Claude Desktop** (أو أي برنامج AI بيدعم MCP) ببرامج الشغل بتاعتك، وكلّمه وهو بيقرا الرسومات والموديلات ويعدّل فيها.

| البرنامج | الإصدارات |
|---|---|
| AutoCAD · Civil 3D · Revit · Navisworks | 2020 → 2027 |
| Autodesk Structural Detailing (ASD) | 2015 |
| Advance Steel | على محرك AutoCAD |
| SYNCHRO 4D Pro | ملفات الجداول الزمنية + Bentley Cloud |

## ⬇️ التحميل

من صفحة **[Releases](../../releases/latest)** نزّل ملف `AutodeskMcpBridge-Setup-x.y.z.exe`.

## التسطيب

1. شغّل الملف واضغط **Install**. مش محتاج صلاحيات Admin، ولا Node.js، ولا .NET.
2. الـ Setup بيلاقي لوحده البرامج المتسطبة عندك، ويضيف نفسه لـ Claude Desktop.
3. اقفل Claude Desktop وافتحه تاني، وافتح AutoCAD أو Revit أو Navisworks.
4. اكتب لـ Claude: **"شوف مين متصل"**.

> لو Windows طلّع رسالة "Windows protected your PC"، اضغط **More info** وبعدين **Run anyway**. الرسالة دي بتظهر لأن الملف لسه مش موقّع بشهادة.

## تقدر تعمل إيه

- **جداول حصر وإكسيل:** حصر AutoCAD بالليير، و Schedules بتاعة Revit، وجدول مناسيب وقطع وردم من Civil 3D، وتقرير كلاشات.
- **حل كلاشات Navisworks جوه Revit:** بيفتح الكلاش في 3D بـ Section Box، ويقترح الحل، ويعلّمه Resolved.
- **من AutoCAD لـ Revit:** الحوائط والبلاطات والمحاور، ومعاها معاينة قبل التنفيذ.
- **من إصدار Revit لإصدار تاني**، ونقل قيم الباراميترز بين الموديلات.
- **مراجعة الموديل:** تحذيرات Revit وحالة الموديل، ومشاكل رسومات AutoCAD.
- **Undo** لأي تعديل عمله الـ AI.
- **SYNCHRO 4D Pro:** جدول زمني جاهز للاستيراد، مربوط بأدوار الموديل.
- أكتر من إصدار مفتوحين مع بعض، زي Revit 2024 و 2026.

## أمثلة

- "صدّرلي حصر الحوائط والبلاطات من Revit لإكسيل بالمساحة لكل دور."
- "هات كلاشات MEP vs STR الجديدة وافتحلي أول واحد في Revit."
- "حوّل ليير A-WALL من الأوتوكاد لحوائط في Revit على Level 1، وورّيني الأول."
- "راجع الموديل وقولي أهم التحذيرات."
- "اللي عملته غلط، ارجع خطوة."

## الأمان

- كل حاجة بتشتغل على جهازك. البوابة بتسمع على `127.0.0.1` بس، ومحدش من الشبكة يقدر يوصلها.
- كل طلب محمي برمز سري بيتعمل على جهازك.
- الحذف والأوامر الخطيرة بتطلب موافقتك الأول.

## حل المشاكل

- **البرنامج مش ظاهر:** في AutoCAD اكتب `MCPBRIDGESTATUS`. في Revit شوف تبويب Add-Ins.
- **Structural Detailing 2015:** لو الإضافة ماتحمّلتش لوحدها، اكتب `NETLOAD` واختار
  `%APPDATA%\Autodesk\ApplicationPlugins\AutodeskMcpBridge.bundle\Contents\R20\AutodeskMcpBridge.AutoCAD.dll`.
- **"is busy":** اقفل أي أمر أو dialog مفتوح في البرنامج وجرّب تاني.
- **مشكلة تانية:** افتح [Issue](../../issues) واكتب فيها إصدار البرنامج ورسالة الخطأ.

---

**English:** Connects Claude Desktop and other MCP clients to AutoCAD, Civil 3D, Advance Steel, Structural Detailing, Revit, Navisworks (2020–2027) and SYNCHRO 4D Pro. Download the Setup.exe from [Releases](../../releases/latest), run it, restart Claude Desktop, then open your Autodesk program. It runs locally and is free to use.

Not affiliated with Autodesk or Bentley. Product names are trademarks of their owners.
