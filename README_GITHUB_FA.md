# راهنمای ساخت APK با GitHub Actions

1. تمام محتویات این پوشه را در ریشه مخزن GitHub قرار بده (نه خود پوشه Battify را به‌عنوان یک پوشه تو در تو).
2. بررسی کن فایل `.github/workflows/battify-android.yml` در مخزن وجود داشته باشد.
3. در GitHub وارد تب Actions شو و workflow با نام **Battify Android APK** را انتخاب کن.
4. روی **Run workflow** بزن (یا پس از Push، اجرای خودکار را باز کن).
5. اجرای مربوط به **Battify Android APK** را باز کن. باید مرحله‌های Checkout، Java، Android SDK، Gradle و Build APK را ببینی.
6. پس از سبز شدن اجرا، در پایین صفحه بخش **Artifacts** فایل **Battify-APK** را دانلود کن.
7. ZIP آرتیفکت را استخراج کن؛ فایل `app-debug.apk` داخل آن است.

اگر workflow دیگری مثل `CI` اجرا شد، آن اجرای ساخت Battify نیست. اجرای درست باید نام **Battify Android APK** داشته باشد.
