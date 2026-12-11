# بورسک Android Native 0.6.3 — شروع سریع ساخت APK

این بسته برای ساخت APK از طریق GitHub Actions آماده شده است. Android Studio، Gradle یا Android SDK روی رایانه شما لازم نیست.

## سه مرحله اصلی

۱. ZIP را استخراج کنید و `GITHUB_UPLOAD_GUIDE_FA.md` را بخوانید.

۲. تمام محتویات پوشه استخراج‌شده را با GitHub Desktop داخل ریشه مخزن تازه‌ساخته و ترجیحاً Private کپی و Push کنید. پوشه `.github` باید حفظ شود.

۳. در GitHub وارد Actions شوید، Workflow با نام **Boursek Android — Build Debug APK** را انتخاب و Run workflow را اجرا کنید. پس از موفقیت، Artifact با نام `Boursek-Android-Native-0.6.3-debug` در پایین اجرای Workflow قابل دریافت است.

## اتصال API بورس

در نسخه 0.6.3 یک کلید حساب BRS برای تمام سرویس‌های TSETMC، کدال و بورس کالا کافی است. کلید را پس از نصب مستقیماً در گوشی وارد کنید؛ آن را در GitHub، سورس یا گزارش قرار ندهید. برنامه از گوشی مستقیماً به BrsApi متصل می‌شود و برای دریافت مستقیم BRS نیازی به VPS ندارد.

ابتدا AllSymbols را یک‌بار دریافت کنید. این endpoint در DataCore نرمال می‌شود و فیلدهای قیمت، عمق سفارش، حقیقی/حقوقی، EPS، P/E، ارزش بازار، تعداد سهام، حجم مبنا و تغییرات قیمت را ذخیره می‌کند. سایر endpointها فعلاً snapshot خامِ redactشده می‌سازند؛ نرمال‌سازی کامل آن‌ها پس از بررسی نمونه واقعی پاسخ‌ها انجام می‌شود.

## امضای پایدار APK

پیش از اولین نصب، پیشنهاد می‌شود بخش **امضای پایدار** در `GITHUB_UPLOAD_GUIDE_FA.md` را اجرا کنید. اگر بدون keystore پایدار APK بسازید، GitHub از کلید موقت runner استفاده می‌کند و Buildهای بعدی ممکن است برای به‌روزرسانی روی همان نصب قابل استفاده نباشند.

## محل سورس

```text
.github/workflows/build-debug-apk.yml
app/
tests/
build.gradle.kts
settings.gradle.kts
gradle.properties
```

این بسته سورس و Workflow است؛ APK از پیش ساخته‌شده داخل ZIP نیست. GitHub پس از اجرای موفق Workflow فایل Debug APK را تولید می‌کند.
