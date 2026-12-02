# All Bat — یک‌بار نصب، همگام‌سازی خودکار در هر Build

**مخزن Android:** https://github.com/a38845522760-coder/-  
**منبع مرجع ربات و رابط:** https://huggingface.co/spaces/Mohamad1039/Bot.gemini

## رفتار پس از نصب

این Workflow فقط یک بار در مخزن GitHub جایگزین می‌شود. از آن به بعد، در هر اجرای زیر بدون تغییر دوبارهٔ کد:

- مسیر `Actions → Build All Bat APK → Run workflow` را اجرا کن.
- Workflow آخرین commit شاخهٔ `main` در Space را پیدا می‌کند.
- تمام فایل‌های Space را از همان commit ثابت دریافت می‌کند؛ فایل‌های تازه‌ای که بعداً به Space اضافه شوند نیز خودکار وارد snapshot می‌شوند.
- UI جدید را با اسکریپت اصلی Android در `app/src/main/assets/index.html` ادغام می‌کند.
- پروژهٔ Native Android را با همان سورس موجود در `all-bat-android-source.zip` می‌سازد.
- APK و ZIP کامل سورس همگام‌شده را به‌عنوان Artifact منتشر می‌کند.

## حفاظت از قابلیت‌های Android

فایل‌های Hugging Face فقط در پوشهٔ جداگانهٔ `huggingface-space/` قرار می‌گیرند و روی ریشهٔ پروژه یا فایل‌های Native کپی نمی‌شوند. فقط رابط وب فعلی برای آماده‌سازی WebView به اسکریپت اصلی پروژه داده می‌شود. پیش از اجرای اسکریپت، Workflow از فایل‌های Native و تنظیمات Android اثرانگشت SHA-256 می‌گیرد و پس از آن بررسی می‌کند که Manifest و مجوزها، کدهای Java/Kotlin، منابع Android، تنظیمات Gradle و `native-bridge.js` تغییر نکرده باشند. اگر تغییری ناخواسته رخ دهد، Build متوقف می‌شود.

در نتیجه قابلیت‌هایی مانند Android Assistant/Voice Interaction، سرویس تشخیص گفتار، Session Service، دسترسی‌ها و پل ارتباطی Native حفظ می‌شوند؛ این Workflow آن‌ها را با کدهای سمت وب جایگزین نمی‌کند.

## نصب یک‌باره

1. این ZIP را استخراج کن.
2. فایل `.github/workflows/build-apk.yml` را در همان مسیر مخزن GitHub جایگزین فایل هم‌نام کن.
3. فایل `README.md` را هم در ریشهٔ مخزن قرار بده.
4. هر دو فایل را در شاخهٔ `main` Commit کن.
5. یک بار `Actions → Build All Bat APK → Run workflow` را اجرا کن.

پس از این نصب یک‌باره، برای دریافت نسخه‌های جدید ربات از Hugging Face فقط اجرای دوبارهٔ Workflow کافی است؛ لازم نیست فایل یا کد دیگری را ویرایش یا دوباره بارگذاری کنی.

## خروجی‌ها

- `all-bat-debug-apk` — APK ساخته‌شده با UI جاری Space و کد Native Android موجود
- `all-bat-android-source-synced` — ZIP سورس Android به‌همراه snapshot همان commit از Hugging Face

## Secrets

هیچ API Key، توکن بله یا Secret از Hugging Face به GitHub منتقل نمی‌شود. دریافت فایل‌ها از Space عمومی و با commit SHA ثابت انجام می‌شود. Secrets فعلی در تنظیمات Hugging Face بدون تغییر باقی می‌مانند.

## نکتهٔ مهم

برای این چرخه، منبع Native Android همان `all-bat-android-source.zip` در GitHub است؛ منبع backend و رابط وب همان Space معرفی‌شده در بالاست. Workflow هر بار نسخهٔ جدید Space را می‌گیرد، اما عمداً فایل‌های Native را بازنویسی نمی‌کند.
