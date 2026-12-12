# قرارداد API پیشنهادی — حقوق و دستمزد Sophia Cloud

وضعیت: پیش‌نویس قرارداد؛ هنوز در Worker پیاده‌سازی نشده است.
Base path: /api/v1/payroll
Content-Type: application/json
Currency: IRR
تمام درخواست‌ها باید از authentication، authorization، company scope، validation و audit عبور کنند.

## پاسخ خطا
ساختار ثابت:
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "شرح قابل نمایش",
    "details": []
  },
  "requestId": "..."
}

## کارکنان و قراردادها
- GET /employees?status=active&cursor=...
- POST /employees
- GET /employees/{employeeId}
- PATCH /employees/{employeeId}
- POST /employees/{employeeId}/contracts
- GET /employees/{employeeId}/contracts
- POST /employees/{employeeId}/salary-versions
- GET /employees/{employeeId}/salary-versions?asOf=YYYY-MM-DD

POST employee حداقل employeeCode، firstName، lastName و employmentDate می‌گیرد. nationalId و شماره بیمه محرمانه‌اند و در پاسخ فقط برای نقش مجاز نمایش داده شوند.

## عوامل و جداول قانونی — چرخه عمر کامل
- GET /item-types
- POST /item-types
- POST /item-types/{itemTypeId}/rules
- GET /legal-tables?domain=...&effectiveOn=YYYY-MM-DD
- GET /legal-tables/{versionId}
- POST /legal-tables (ایجاد draft؛ همراه domain، jurisdiction و بازه اعتبار)
- POST /legal-tables/{versionId}/source (ثبت metadata و بارگذاری/ارجاع فایل مرجع خصوصی)
- POST /legal-tables/{versionId}/validate
- GET /legal-tables/{versionId}/diff?againstVersionId=...
- POST /legal-tables/{versionId}/submit-review
- POST /legal-tables/{versionId}/approve
- POST /legal-tables/{versionId}/publish
- POST /legal-tables/{versionId}/withdraw

ایجاد نسخه، بارگذاری منبع، اعتبارسنجی، بازبینی، تأیید و انتشار عملیات جدا هستند. draft و reviewed برای محاسبه قابل انتخاب نیستند. انتشار فقط پس از تکمیل provenance، اعتبارسنجی، آزمون‌های مرزی و مجوزهای لازم مجاز است. اگر سیاست تأیید دوم فعال باشد، ایجادکننده نمی‌تواند نسخه خود را تأیید نهایی کند.

انتخاب جدول در محاسبه باید با domain و تاریخ کسب‌وکار انجام شود؛ API نباید «آخرین نسخه» را به‌صورت ضمنی انتخاب کند. نبود نسخه published منطبق یا وجود چند نسخه مبهم باید خطای صریح ایجاد کند. نسخه published immutable است؛ اصلاح با نسخه جدید و withdrawal با دلیل و audit انجام می‌شود.

## دوره و کارکرد
- GET /periods
- POST /periods
- GET /periods/{periodId}
- PUT /periods/{periodId}/attendance/{employeeId}
- POST /periods/{periodId}/attendance/imports
- GET /attendance/imports/{importId}
- POST /attendance/imports/{importId}/validate
- POST /attendance/imports/{importId}/commit

شروع import باید checksum، نام فایل، نوع منبع و شناسه دوره را ثبت کند. validate خطاها را بدون تغییر attendance نهایی برمی‌گرداند. commit نیازمند Idempotency-Key و تأیید کاربر است.

## محاسبات و تأیید
- POST /periods/{periodId}/runs
- GET /runs/{runId}
- GET /runs/{runId}/employees
- GET /runs/{runId}/employees/{employeeId}/items
- POST /runs/{runId}/submit
- POST /runs/{runId}/approve
- POST /runs/{runId}/reject
- POST /runs/{runId}/finalize

درخواست ساخت run:
{
  "employeeIds": [],
  "legalTableVersionIds": [],
  "recalculateFromSource": false
}

ساخت run باید Idempotency-Key داشته باشد. سرور باید برای هر domain موردنیاز، نسخه published معتبر را بر اساس تاریخ دوره انتخاب و در snapshot ثبت کند؛ کلاینت نباید بتواند با ارسال شناسه دلخواه، نسخه نامعتبر یا منقضی را تحمیل کند. اگر قرارداد API اجازه ارسال version ID را حفظ کند، سرور باید آن را با domain، وضعیت انتشار و بازه اعتبار تطبیق دهد.

خروجی پیش‌نویس شامل runId، status=draft، currency=IRR، employeeCount، grossTotalIrr، deductionsTotalIrr، netTotalIrr و postingEnabled=false است.

## فیش، پرداخت و حسابداری
- GET /runs/{runId}/slips
- GET /slips/{slipId}
- POST /runs/{runId}/payments
- GET /runs/{runId}/payments
- POST /runs/{runId}/accounting-draft
- GET /runs/{runId}/accounting-draft

ثبت پرداخت و ایجاد سند باید idempotent باشد. accounting-draft فقط باید از حساب‌ها و اشخاص موجود Sophia استفاده کند؛ هیچ ثبت قطعی یا posting خودکار در این مرحله مجاز نیست.

## ورودی حضور و غیاب
Adapterها قرارداد داخلی یکسان داشته باشند:
{
  "externalEmployeeCode": "E-100",
  "workMinutes": 10560,
  "overtimeMinutes": 420,
  "nightMinutes": 0,
  "holidayMinutes": 0,
  "leaveMinutes": 480,
  "absenceMinutes": 0,
  "sourceRecordId": "device-record-123"
}
مقادیر دقیقه صحیح هستند. نگاشت شناسه پرسنل باید در محدوده همان company انجام شود. تکرار sourceRecordId نباید رکورد کارکرد تکراری ایجاد کند.

## الزامات عمومی
- pagination برای فهرست‌ها.
- optimistic concurrency یا version برای ویرایش احکام و کارکرد.
- عدم اعتماد به companyId ارسالی کاربر؛ tenant از نشست معتبر استخراج شود.
- محدودیت اندازه فایل، نوع MIME، بررسی ساختار و محافظت در برابر فایل مخرب.
- پاسخ‌ها شامل requestId و خطاهای قابل پیگیری باشند.
- هر endpoint تغییر‌دهنده، مجوز دقیق و audit trail داشته باشد.
- تمام عملیات تغییر وضعیت و بارگذاری دارای Idempotency-Key یا شناسه فرمان قابل تکرار ایمن باشند.
- API قرارداد پیشنهادی است و باید با router، envelope و الگوی auth فعلی Sophia همسان شود.

## تطبیق‌های لازم با Schema Draft
این قرارداد کامل‌تر از DDL پیش‌نویس فعلی است. پیش از Migration باید جداول/مدل‌های مفقود برای legal table sets و versions، source provenance، legal brackets/rows، item types/rules، attendance imports و import rows، slips، payments و accounting links طراحی شوند. هیچ route در این سند به‌معنای وجود جدول یا endpoint اجرایی نیست.
