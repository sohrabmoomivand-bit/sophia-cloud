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

## عوامل و جداول قانونی
- GET /item-types
- POST /item-types
- POST /item-types/{itemTypeId}/rules
- GET /legal-tables?taxYear=...
- POST /legal-tables (فقط نقش مدیر قانونی/سیستم)
- POST /legal-tables/{versionId}/publish

نسخه منتشرشده جدول قانونی immutable است. انتشار نسخه جدید نباید نتایج دوره‌های بسته‌شده را تغییر دهد.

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
  "legalTableVersionId": "version-id",
  "recalculateFromSource": false
}

ساخت run باید Idempotency-Key داشته باشد. خروجی پیش‌نویس شامل runId، status=draft، currency=IRR، employeeCount، grossTotalIrr، deductionsTotalIrr، netTotalIrr و postingEnabled=false است.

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
- API قرارداد پیشنهادی است و باید با router، envelope و الگوی auth فعلی Sophia همسان شود.
