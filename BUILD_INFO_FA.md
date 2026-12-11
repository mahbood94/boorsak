# مشخصات ساخت GitHub — بورسک 0.6.3

- Gradle: 8.13
- Android Gradle Plugin: 8.13.2
- Kotlin Android / Compose plugin: 2.4.21
- Chaquopy: 17.2.0
- Python build/runtime: 3.13
- Java: 17
- compileSdk: 36؛ Build Tools: 36.0.0
- minSdk: 24؛ targetSdk: 35
- خروجی Workflow: APK آزمایشی Debug؛ با امکان امضای پایدار از GitHub Actions Secrets
- اتصال داده: مستقیم از Android به `api.brsapi.ir`؛ بدون VPS اجباری و بدون Proxy در مسیر برنامه
- APIهای پوشش‌داده‌شده: 20 حالت/endpoint در TSETMC، Codal و IME
- کلید BRS: یک کلید شخصی برای تمام endpointهای BrsApi
- تست‌های خودکار Python: 44 موفق در آخرین اجرای محلی
- فاصله حداقلی داخلی درخواست‌ها: 1.25 ثانیه؛ درخواست‌ها در سطح اپ زمان‌بندی می‌شوند
- نگهداری کلید: AES-GCM و Android Keystore؛ کلید در Build/GitHub نیست
- AllSymbols: نرمال‌سازی DataCore شامل قیمت، order book، حقیقی/حقوقی و شاخص‌های ارزشی
- سایر endpointها: دریافت مستقیم و snapshot خام redactشده؛ نرمال‌سازی اختصاصی بعد از نمونه‌برداری واقعی پاسخ‌ها

ساخت کامل Android در محیط توسعه محلی این پروژه اجرا نشده است؛ نتیجه نهایی کامپایل و امضای APK باید در GitHub Actions تأیید شود.
