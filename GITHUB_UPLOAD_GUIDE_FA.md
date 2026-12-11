# راهنمای ساخت APK بورسک با GitHub Actions

این راهنما مخصوص همین بسته `Boursek Android Native 0.6.3` است. لازم نیست Android Studio، Android SDK یا Gradle را روی رایانه خود نصب کنید؛ ساخت روی Runnerهای GitHub انجام می‌شود.

## پیش از شروع

- یک حساب GitHub لازم است.
- پیشنهاد امنیتی: مخزن را **Private** بسازید.
- برای ساخت APK هیچ API Key بورس لازم نیست. برای امضای پایدار و به‌روزرسانی بدون حذف برنامه، چهار GitHub Actions Secret اختیاری اما قویاً توصیه‌شده‌اند؛ بخش «امضای پایدار APK» را پیش از اولین Build بخوانید. کلیدهای BRS و Fundai را هرگز در مخزن یا GitHub Secrets قرار ندهید.
- فایل ZIP را استخراج کنید. فایل `.github/workflows/build-debug-apk.yml` باید در پوشه `.github/workflows` باقی بماند.

## روش پیشنهادی: GitHub Desktop

۱. وارد `https://github.com/new` شوید و یک مخزن با نامی مانند `Boursek-Android-Native` بسازید. گزینه **Private** را انتخاب کنید. گزینه‌های افزودن README، `.gitignore` و License را در زمان ساخت مخزن فعال نکنید؛ این کیت آن‌ها را دارد.

۲. GitHub Desktop را باز کنید و از **File → Clone repository** مخزن تازه‌ساخته را انتخاب و روی رایانه Clone کنید.

۳. تمام محتویات پوشه استخراج‌شده کیت را داخل پوشه مخزن Cloneشده کپی کنید. فایل‌ها باید مستقیماً در ریشه مخزن قرار بگیرند؛ نباید یک پوشه اضافی مانند `Boursek_Android_Native_GitHub_Kit_v0.6.3` ایجاد شود.

۴. مطمئن شوید پوشه مخفی `.github` هم کپی شده است. ساختار ریشه باید شبیه این باشد:

```text
Boursek-Android-Native/
  .github/
    workflows/
      build-debug-apk.yml
  app/
  tests/
  build.gradle.kts
  settings.gradle.kts
  gradle.properties
  GITHUB_UPLOAD_GUIDE_FA.md
```

۵. در GitHub Desktop تغییرات را با پیام `Add Boursek Android Native 0.6.3` ثبت کنید و **Commit to main** را بزنید؛ سپس **Push origin** را انتخاب کنید.

## اجرای ساخت APK

۱. صفحه مخزن را در وب‌سایت GitHub باز کنید و وارد تب **Actions** شوید.

۲. Workflow با نام **Boursek Android — Build Debug APK** را انتخاب کنید.

۳. روی **Run workflow** و سپس دکمه سبز **Run workflow** کلیک کنید. اولین Push به شاخه `main` یا `master` نیز Workflow را خودکار اجرا می‌کند.

۴. اجرای Workflow را باز کنید. ابتدا آزمون‌های Python اجرا می‌شوند؛ در صورت موفقیت، Android SDK، Gradle و وابستگی‌های برنامه دریافت و APK ساخته می‌شود.

۵. پس از سبز شدن همه مراحل، به صفحه خلاصه همان اجرای Workflow برگردید. در پایین صفحه، قسمت **Artifacts** ظاهر می‌شود. فایل `Boursek-Android-Native-0.6.3-debug` را دانلود کنید.

۶. ZIP دانلودشده را Extract کنید. فایل زیر APK نصب‌شدنی است:

```text
Boursek-Android-Native-0.6.3-debug.apk
```

فایل `.sha256` برای بررسی صحت دانلود همراه APK قرار دارد.

## نصب روی گوشی

۱. APK را به گوشی Android منتقل کنید.
۲. فایل را باز کنید. اگر Android اجازه نصب از این منبع را خواست، فقط برای برنامه Files یا مرورگری که فایل را باز می‌کند، اجازه **Install unknown apps** بدهید.
۳. نصب را کامل و بورسک را اجرا کنید.
۴. در اولین اجرا کلید BRS را داخل خود برنامه وارد کنید؛ آن را در GitHub، Issue، فایل متنی یا Commit قرار ندهید.
۵. ابتدا دریافت دستی اطلاعات بازار را اجرا کنید و پس از بررسی وضعیت اتصال، پایش را فعال کنید.

## اگر Workflow قرمز شد

- اجرای قرمز را باز کنید و Job با نام **Test and build APK** را انتخاب کنید.
- اولین مرحله قرمز را باز کنید و متن خطا را کپی کنید.
- کل صفحه لاگ را بفرستید، اما اگر هرگونه API Key، token یا داده شخصی به‌اشتباه در آن ظاهر شد، پیش از ارسال آن را حذف/پوشانده کنید.
- تا رفع خطا، APK ساخته‌شده‌ای وجود ندارد؛ ZIP سورس را با APK اشتباه نگیرید.

## امضای پایدار APK — این بخش را پیش از اولین نصب انجام دهید

GitHub Runner در هر اجرا موقت است. اگر keystore ثابت معرفی نشود، Gradle از کلید Debug موقت همان Runner استفاده می‌کند و APK ساخته‌شده در اجرای بعدی ممکن است روی نصب قبلی به‌عنوان به‌روزرسانی پذیرفته نشود.

برای حفظ امکان به‌روزرسانی و جلوگیری از حذف برنامه، بهتر است پیش از اولین Build یک keystore شخصی بسازید و آن را در GitHub Actions Secrets ذخیره کنید.

۱. روی رایانه‌ای که Java/JDK دارد، PowerShell را باز کنید و اجرا کنید:

```powershell
keytool -genkeypair -v -storetype PKCS12 -keystore boursek-signing.p12 -alias boursek -keyalg RSA -keysize 2048 -validity 10000
```

رمزها را در Password Manager نگهداری کنید. فایل `boursek-signing.p12` را در یک محل امن آفلاین نیز پشتیبان بگیرید؛ هرگز آن را Commit یا داخل ZIP سورس قرار ندهید.

۲. مقدار Base64 فایل را در Clipboard کپی کنید:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes(".\boursek-signing.p12")) | Set-Clipboard
```

۳. در مخزن GitHub به **Settings → Secrets and variables → Actions → New repository secret** بروید و این چهار Secret را اضافه کنید:

| نام Secret | مقدار |
|---|---|
| `BOURSEK_KEYSTORE_BASE64` | مقدار Base64 کپی‌شده |
| `BOURSEK_STORE_PASSWORD` | رمز keystore |
| `BOURSEK_KEY_ALIAS` | `boursek` |
| `BOURSEK_KEY_PASSWORD` | رمز کلید |

۴. پس از ذخیره چهار Secret، Workflow را اجرا کنید. Workflow فقط فایل رمزگذاری‌نشده keystore را به‌صورت موقت در Runner می‌سازد، از آن برای امضای APK استفاده می‌کند و آن را در Artifact قرار نمی‌دهد.

**هشدار مهاجرت:** اگر قبلاً APK را با کلید موقت GitHub نصب کرده‌اید، APK امضاشده با keystore جدید ممکن است روی آن نصب نشود. پیش از حذف نصب قبلی، از دیتابیس بورسک در خود برنامه پشتیبان بگیرید؛ حذف برنامه، داده خصوصی SQLite را پاک می‌کند. نسخه‌های بعدی را همیشه با همین keystore ثابت امضا کنید.

کلید BRS/Fundai هیچ ارتباطی با امضای APK ندارد و نباید در GitHub Secrets یا فایل keystore قرار گیرد؛ کلید BRS را فقط داخل خود اپ وارد کنید.

## تفاوت Debug و Release

این Workflow APK نسخه **Debug** می‌سازد تا نصب و آزمایش اولیه ساده باشد. اگر چهار Secret امضای پایدار تعریف شده باشند، همان کلید ثابت برای Debug استفاده می‌شود؛ در غیر این صورت کلید موقت Runner به کار می‌رود. این APK برای انتشار عمومی یا Google Play آماده نیست.

## حریم خصوصی مخزن

این کیت کلید BRS/Fundai ندارد و Workflow هم به هیچ Secret نیاز ندارد. با این حال Private بودن مخزن انتخاب محافظه‌کارانه‌تری است. هرگز فایل دیتابیس واقعی بورسک، پشتیبان معاملات یا اطلاعات ورود را در مخزن قرار ندهید.
