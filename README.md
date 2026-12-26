# Graphic Atlas (PWA)

نسخه‌ی قابل نصب روی موبایل از دایرةالمعارف سبک‌های طراحی گرافیک. این اپ یک فایل HTML است که با GitHub Pages منتشر می‌شود.

## انتشار روی GitHub Pages

1. در GitHub یک ریپوی جدید بسازید (مثلاً `graphic-atlas`)، بدون README و بدون .gitignore، چون این‌ها در پوشه هست.
2. داخل همین پوشه این دستورات را اجرا کنید:

```bash
git init -b main
git add .
git commit -m "first version: PWA"
git remote add origin https://github.com/<username>/graphic-atlas.git
git push -u origin main
```

3. در ریپو: **Settings → Pages → Build and deployment → Source: Deploy from a branch**، سپس شاخه `main` و پوشه `/ (root)` را انتخاب کنید و Save بزنید.
4. حدود یک دقیقه بعد، اپ در این آدرس است:
   `https://<username>.github.io/graphic-atlas/`

## نصب روی گوشی

- **iPhone (Safari):** دکمه‌ی Share ← Add to Home Screen
- **Android (Chrome):** منوی ⋮ ← Install app یا Add to Home screen

بعد از اولین باز شدن کامل، اپ روی هوم‌اسکرین اجرا می‌شود و آفلاین هم کار می‌کند.

## نکات

- Service worker فقط روی HTTPS (یا localhost) فعال می‌شود. GitHub Pages این را دارد.
- اگر فایل‌های app shell (`index.html`, آیکون‌ها، manifest) را تغییر دادید، مقدار `VERSION` را در `sw.js` عوض کنید تا کش قدیمی پاک شود.
- Tailwind هنوز از CDN لود می‌شود و فونت‌ها از Google Fonts. بعد از اولین بازدید کش می‌شوند، ولی برای آفلاین کامل بهتر است Tailwind کامپایل و فونت‌ها کنار فایل‌ها ذخیره شوند.
- آیکون فعلی یک نشانه‌ی ساده (سه طاق) است. با آیکون نهایی خودتان جایگزین کنید: `icons/` را عوض کنید و نام فایل‌ها را نگه دارید.
