# AI Security Consulting Skill | اسکیل مشاورهٔ امنیت هوش مصنوعی

A Persian-first, evidence-based Agent Skill for defensive security consulting on LLM applications, AI vendors, and agents. It turns discovery into a scoped risk register, control acceptance criteria, and a go-live decision. It does not scan systems, change controls, or certify compliance.

‏این اسکیل برای مشاورهٔ دفاعی طراحی شده است: از جلسهٔ کشف تا گزارش ریسک، معیار پذیرش کنترل‌ها و تصمیم آمادگی بهره‌برداری. این مخزن شامل هیچ دادهٔ مشتری، ترافیک واقعی یا جزئیات پروژهٔ خصوصی نیست.

## ‏موارد استفاده

| سناریو | خروجی مورد انتظار |
| --- | --- |
| ‏ارزیابی یک ایجنت سازمانی پیش از راه‌اندازی | ‏نقشهٔ اختیارات، داده و ابزار؛ فهرست موارد مسدودکنندهٔ بهره‌برداری |
| ‏بازبینی فروشندهٔ هوش مصنوعی | ‏پرسش‌های مقصد پردازش، نگهداری، حذف، مجوز و شواهد |
| ‏بازبینی یک کنترل موجود | ‏تفکیک سیاست مکتوب از اجرای واقعی و معیار پذیرش قابل اندازه‌گیری |
| ‏جلسهٔ مشاوره با شواهد ناکافی | ‏فهرست اطلاعات لازم، مالک پیگیری و تصمیم مشروط بدون ادعای قطعی |

## ‏روش استفاده

1. ‏بستهٔ نسخهٔ ثابت را از [Releases](../../releases) بگیرید یا نسخهٔ تگ‌شده را کلون کنید.
2. ‏پوشهٔ `ai-security-consulting` را به‌صورت کامل، همراه `references/`، در مسیر مهارت‌های پشتیبانی‌شدهٔ میزبان خود قرار دهید. مسیر نصب به میزبان بستگی دارد. اگر میزبان از مهارت‌ها پشتیبانی نمی‌کند، فایل `SKILL.md` و مراجع مرتبط را به‌صورت ورودی صریح به ایجنت بدهید.
3. ‏دامنه، تصمیم موردنیاز، شواهد مجاز و کارهای ممنوع را در درخواست بنویسید. با دادهٔ ساختگی یا پالایش‌شده شروع کنید.
4. ‏نتیجه را قبل از استفادهٔ حرفه‌ای مرور کنید: آیا ادعا، مشاهده و فرضیه جدا هستند؟ هر یافته شاهد و معیار پذیرش دارد؟ مسئولیت انسانی روشن است؟

```text
Use ai-security-consulting to review a synthetic internal assistant before launch.
It reads a mock knowledge base and drafts tickets; it must not submit them.
No live access, config changes, or external transfer is authorized.
Give me an evidence ledger, prioritized risk register, and a go-live recommendation.
State what you could not verify.
```

‏[مثال کامل با دادهٔ ساختگی](examples/synthetic-assistant.md) · [دستور اسکیل](ai-security-consulting/SKILL.md) · [منابع و معیارهای پذیرش](ai-security-consulting/references/assessment.md)

## ‏منابع و حدود استفاده

- ‏[Cyber Security Services، صفحهٔ خدمات](https://cybersecurityservices.com/ai-security/): منبع الهام برای دامنهٔ خدمت، نه شاهد اثربخشی یا انطباق. ادعاهای تبلیغاتی وارد اسکیل نشده‌اند.
- ‏[NIST AI RMF 1.0](https://doi.org/10.6028/NIST.AI.100-1) و [نمایهٔ هوش مصنوعی مولد](https://doi.org/10.6028/NIST.AI.600-1): مبنای دسته‌بندی و مدیریت ریسک.
- ‏[ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html): مرجع نظام مدیریت، بدون ادعای ممیزی یا گواهی.
- ‏[OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/): واژگان دسته‌بندی ریسک فنی، نه ادعای پوشش کامل.
- ‏[Agent Skills specification](https://agentskills.io/specification): قالب بسته. [Book-to-Skill](https://github.com/virgiliojr94/book-to-skill): استخراج متن پالایش‌شده؛ اسکیل و مثال‌ها بر اساس آن تدوین و بازبینی شده‌اند.

## ‏نسخه‌بندی و اعتبارسنجی

‏نسخه در `SKILL.md` و `CHANGELOG.md` ثبت و هر انتشار با تگ ثابت `vMAJOR.MINOR.PATCH` مشخص می‌شود. از [SemVer 2.0.0](https://semver.org/) پیروی می‌کنیم: تغییر ناسازگار در ورودی، نوع خروجی یا قرارداد ارزیابی، نسخهٔ اصلی؛ قابلیت سازگار، نسخهٔ فرعی؛ اصلاح سازگار، نسخهٔ وصله. تگ منتشرشده جابه‌جا نمی‌شود.

‏برای نسخهٔ اول، ساختار، مراجع داخلی و آرشیو بسته بررسی شده‌اند. سناریوهای رفتاری نوشته شده‌اند اما ارزیابی مستقل چندمیزبانه هنوز انجام نشده است. خروجی اسکیل گزارش مشورتی است، نه مجوز اجرای تست یا نظر حقوقی.
