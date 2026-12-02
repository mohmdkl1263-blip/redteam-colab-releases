# RedTeam Co-Lab — Releases

هذا المستودع يحتوي **ملفات EXE المنشورة فقط** للنسخة المقفلة من RedTeam Co-Lab.
كود المصدر محفوظ في مستودع خاص منفصل.

## أحدث إصدار

https://github.com/mohmdkl1263-blip/redteam-colab-releases/releases/latest

## التشغيل

1. نزّل `RedTeamCoLab-Locked.exe`.
2. ضعه في مجلد عادي مثل `Downloads` أو `Desktop` (وليس داخل `Program Files`).
3. نزّل `server.txt.example` وأعد تسميته إلى `server.txt` إذا كنت تحتاج تحديد خادم الوساطة/المحتوى.
4. شغّل الـ EXE.

## تحديث الخادم

ضع `server.txt` بجانب الـ EXE:

```text
192.168.1.10:50500
```

أو:

```text
relay=192.168.1.10:50500
hub=http://192.168.1.10:50501
```

## التحديث التلقائي

التطبيق يفحص هذا المستودع عند التشغيل ويعرض تثبيت أي إصدار أحدث. يمكن أيضاً استخدام زر **تحديث** في الشريط العلوي.