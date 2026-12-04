# NIGHT ROOT

تطبيق يشتغل ويا تيرمنال Kali. بيه تيرمنال حقيقي، وجنبه أوامر الأدوات جاهزة ومشروحة بالعربي، تضغط على الأمر وينكتب بالتيرمنال.

هذا المستودع بس للإصدارات. تنزّل آخر نسخة من صفحة [Releases](https://github.com/amor1r00/night-root-releases/releases).

## التثبيت على Kali

حزمة deb، وهي الأسهل لأن apt ينزّل المتطلبات وحده:

```bash
sudo apt install ./night-root_*_amd64.deb
```

بعدها تلكاه بقائمة التطبيقات باسم night-root.

أو AppImage إذا ما تريد تثبّت:

```bash
chmod +x night-root_*.AppImage
./night-root_*.AppImage
```

## التحديث

من داخل التطبيق: الإعدادات، بعدها التحديثات، وتضغط "تحقق من التحديثات". كل نسخة موقّعة، والتطبيق ما يثبّت أي ملف توقيعه غلط.

## التأكد من الملفات

ويا كل إصدار أكو ملف SHA256SUMS.txt:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

السورس كود خاص. جميع الحقوق محفوظة لفريق NIGHT ROOT.
