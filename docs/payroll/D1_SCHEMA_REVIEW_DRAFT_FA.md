# پیش‌نویس فنی Schema حقوق و دستمزد برای Cloudflare D1

وضعیت: **Draft برای بازبینی معماری؛ Migration اجرایی نیست.**
شاخه: `feature/payroll-design`
هدف: تبدیل مدل منطقی حقوق و دستمزد به قیود قابل پیاده‌سازی در SQLite/D1، بدون فرض‌گرفتن نام جداول هسته Sophia که هنوز در مخزن موجود نیست.

## 1) تصمیم‌های قطعی این پیش‌نویس

- سازگاری با SQLite در Cloudflare D1؛ از `CREATE INDEX CONCURRENTLY`، نوع‌های اختصاصی PostgreSQL، `INCLUDE` و قابلیت‌های اختصاصی PostgreSQL استفاده نشود.
- کلیدهای شناسه `TEXT`؛ زمان ثبت رویداد `TEXT` با قالب ISO-8601 UTC و پسوند `Z`؛ تاریخ‌های مؤثر `TEXT` با قالب `YYYY-MM-DD`.
- همه مبالغ به ریال و از نوع `INTEGER`؛ مدت کارکرد به دقیقه صحیح.
- هر جدول tenant-owned دارای `company_id` است. کلیدهای خارجی داخلی به‌صورت مرکب از `company_id` و شناسه رکورد تعریف می‌شوند.
- `CHECK` برای مقادیر غیرمنفی و وضعیت‌ها؛ `UNIQUE` برای جلوگیری از تکرار کلیدهای کسب‌وکاری.
- `PRAGMA foreign_keys=ON` باید در مسیر اجرای migration/test و اتصال‌های مورد استفاده بررسی شود؛ رفتار واقعی D1 در تست staging تأیید شود.

## 2) طرح SQL پیشنهادی (برای بازبینی، نه اجرا)

```sql
-- 01. پرونده پرسنلی
CREATE TABLE payroll_employees (
  id TEXT NOT NULL,
  company_id TEXT NOT NULL,
  employee_code TEXT NOT NULL,
  first_name TEXT NOT NULL,
  last_name TEXT NOT NULL,
  national_id TEXT,
  insurance_number TEXT,
  employment_date TEXT NOT NULL,
  termination_date TEXT,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('active','suspended','terminated')),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  PRIMARY KEY (id),
  UNIQUE (company_id, id),
  UNIQUE (company_id, employee_code),
  CHECK (termination_date IS NULL OR termination_date >= employment_date)
);

-- 02. قراردادهای پرسنلی
CREATE TABLE payroll_contracts (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  employee_id TEXT NOT NULL,
  contract_no TEXT NOT NULL,
  contract_type TEXT NOT NULL,
  start_date TEXT NOT NULL,
  end_date TEXT,
  status TEXT NOT NULL DEFAULT 'active'
    CHECK (status IN ('draft','active','expired','terminated')),
  created_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, id, employee_id),
  UNIQUE (company_id, contract_no),
  FOREIGN KEY (company_id, employee_id)
    REFERENCES payroll_employees(company_id, id),
  CHECK (end_date IS NULL OR end_date >= start_date)
);
CREATE INDEX idx_payroll_contracts_employee_dates
  ON payroll_contracts(company_id, employee_id, start_date, end_date);

-- 03. نسخه‌های حکم حقوق؛ مبلغ‌ها ریال صحیح
CREATE TABLE payroll_salary_versions (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  employee_id TEXT NOT NULL,
  contract_id TEXT NOT NULL,
  version_no INTEGER NOT NULL CHECK (version_no > 0),
  effective_from TEXT NOT NULL,
  effective_to TEXT,
  base_salary_irr INTEGER NOT NULL CHECK (base_salary_irr >= 0),
  daily_wage_irr INTEGER CHECK (daily_wage_irr IS NULL OR daily_wage_irr >= 0),
  approval_status TEXT NOT NULL DEFAULT 'draft'
    CHECK (approval_status IN ('draft','approved','rejected')),
  approved_by TEXT,
  approved_at TEXT,
  created_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, employee_id, version_no),
  FOREIGN KEY (company_id, employee_id)
    REFERENCES payroll_employees(company_id, id),
  FOREIGN KEY (company_id, contract_id, employee_id)
    REFERENCES payroll_contracts(company_id, id, employee_id),
  CHECK (effective_to IS NULL OR effective_to >= effective_from),
  CHECK (
    (approval_status = 'approved' AND approved_at IS NOT NULL)
    OR approval_status <> 'approved'
  )
);
CREATE INDEX idx_payroll_salary_effective
  ON payroll_salary_versions(company_id, employee_id, effective_from, effective_to);

-- 04. دوره حقوق؛ فقط یک دوره برای هر ماه/شرکت
CREATE TABLE payroll_periods (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  calendar_system TEXT NOT NULL DEFAULT 'jalali' CHECK (calendar_system = 'jalali'),
  jalali_year INTEGER NOT NULL CHECK (jalali_year BETWEEN 1300 AND 1600),
  jalali_month INTEGER NOT NULL CHECK (jalali_month BETWEEN 1 AND 12),
  start_date TEXT NOT NULL,
  end_date TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'open'
    CHECK (status IN ('open','attendance_locked','payroll_review','closed')),
  created_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, calendar_system, jalali_year, jalali_month),
  CHECK (end_date >= start_date)
);

-- 05. کارکرد تأییدشده؛ ورودی خام import در جدول جدا نگهداری می‌شود
CREATE TABLE payroll_attendance (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  period_id TEXT NOT NULL,
  employee_id TEXT NOT NULL,
  work_minutes INTEGER NOT NULL DEFAULT 0 CHECK (work_minutes >= 0),
  overtime_minutes INTEGER NOT NULL DEFAULT 0 CHECK (overtime_minutes >= 0),
  night_minutes INTEGER NOT NULL DEFAULT 0 CHECK (night_minutes >= 0),
  holiday_minutes INTEGER NOT NULL DEFAULT 0 CHECK (holiday_minutes >= 0),
  leave_minutes INTEGER NOT NULL DEFAULT 0 CHECK (leave_minutes >= 0),
  absence_minutes INTEGER NOT NULL DEFAULT 0 CHECK (absence_minutes >= 0),
  source_type TEXT NOT NULL CHECK (source_type IN ('manual','spreadsheet','device','api')),
  source_ref TEXT,
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','validated','approved','locked')),
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, period_id, employee_id),
  FOREIGN KEY (company_id, period_id)
    REFERENCES payroll_periods(company_id, id),
  FOREIGN KEY (company_id, employee_id)
    REFERENCES payroll_employees(company_id, id)
);
CREATE INDEX idx_payroll_attendance_employee
  ON payroll_attendance(company_id, employee_id, period_id);

-- 06. اجرای محاسبه؛ snapshot نسخه قانونی و موتور باید immutable شود
CREATE TABLE payroll_runs (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  period_id TEXT NOT NULL,
  run_no INTEGER NOT NULL CHECK (run_no > 0),
  engine_version TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft','submitted','approved','rejected','finalized','cancelled')),
  currency TEXT NOT NULL DEFAULT 'IRR' CHECK (currency = 'IRR'),
  gross_total_irr INTEGER NOT NULL DEFAULT 0 CHECK (gross_total_irr >= 0),
  deductions_total_irr INTEGER NOT NULL DEFAULT 0 CHECK (deductions_total_irr >= 0),
  net_total_irr INTEGER NOT NULL DEFAULT 0 CHECK (net_total_irr >= 0),
  idempotency_key TEXT NOT NULL,
  input_hash TEXT NOT NULL,
  created_by TEXT NOT NULL,
  created_at TEXT NOT NULL,
  finalized_at TEXT,
  UNIQUE (company_id, id),
  UNIQUE (company_id, period_id, run_no),
  UNIQUE (company_id, period_id, idempotency_key),
  FOREIGN KEY (company_id, period_id)
    REFERENCES payroll_periods(company_id, id),
  CHECK (
    (status = 'finalized' AND finalized_at IS NOT NULL)
    OR status <> 'finalized'
  )
);

-- 06-a. snapshot نسخه‌های قانونی؛ هر run می‌تواند چند domain مستقل داشته باشد
-- شناسه نسخه‌ها تا زمان اتصال به schema نهایی legal tables به‌صورت opaque نگهداری می‌شوند.
CREATE TABLE payroll_run_legal_table_versions (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  run_id TEXT NOT NULL,
  domain TEXT NOT NULL,
  jurisdiction TEXT NOT NULL DEFAULT 'IR',
  legal_table_version_id TEXT NOT NULL,
  effective_on TEXT NOT NULL,
  source_document_hash TEXT NOT NULL,
  data_hash TEXT NOT NULL,
  version_snapshot_json TEXT NOT NULL CHECK (json_valid(version_snapshot_json)),
  created_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, run_id, domain),
  FOREIGN KEY (company_id, run_id)
    REFERENCES payroll_runs(company_id, id)
);
CREATE INDEX idx_payroll_run_legal_versions_parent
  ON payroll_run_legal_table_versions(company_id, run_id);

-- 07. خروجی هر کارمند در یک run؛ snapshot برای بازتولیدپذیری
CREATE TABLE payroll_run_employees (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  run_id TEXT NOT NULL,
  employee_id TEXT NOT NULL,
  gross_irr INTEGER NOT NULL CHECK (gross_irr >= 0),
  employee_insurance_irr INTEGER NOT NULL DEFAULT 0 CHECK (employee_insurance_irr >= 0),
  employer_insurance_irr INTEGER NOT NULL DEFAULT 0 CHECK (employer_insurance_irr >= 0),
  tax_irr INTEGER NOT NULL DEFAULT 0 CHECK (tax_irr >= 0),
  deductions_irr INTEGER NOT NULL DEFAULT 0 CHECK (deductions_irr >= 0),
  net_irr INTEGER NOT NULL CHECK (net_irr >= 0),
  snapshot_json TEXT NOT NULL CHECK (json_valid(snapshot_json)),
  created_at TEXT NOT NULL,
  UNIQUE (company_id, id),
  UNIQUE (company_id, run_id, employee_id),
  FOREIGN KEY (company_id, run_id)
    REFERENCES payroll_runs(company_id, id),
  FOREIGN KEY (company_id, employee_id)
    REFERENCES payroll_employees(company_id, id)
);

-- 08. ریز اقلام محاسبه؛ trace برای ممیزی و توضیح فیش
CREATE TABLE payroll_run_items (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  run_employee_id TEXT NOT NULL,
  item_code TEXT NOT NULL,
  quantity_scaled INTEGER,
  rate_scaled INTEGER,
  amount_irr INTEGER NOT NULL,
  taxable_base_irr INTEGER NOT NULL DEFAULT 0 CHECK (taxable_base_irr >= 0),
  insurable_base_irr INTEGER NOT NULL DEFAULT 0 CHECK (insurable_base_irr >= 0),
  calculation_trace_json TEXT NOT NULL CHECK (json_valid(calculation_trace_json)),
  created_at TEXT NOT NULL,
  FOREIGN KEY (company_id, run_employee_id)
    REFERENCES payroll_run_employees(company_id, id)
);
CREATE INDEX idx_payroll_run_items_parent
  ON payroll_run_items(company_id, run_employee_id);

-- 09. رویدادهای تأیید
CREATE TABLE payroll_approvals (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  run_id TEXT NOT NULL,
  action TEXT NOT NULL CHECK (action IN ('submit','approve','reject','finalize','cancel')),
  actor_id TEXT NOT NULL,
  comment TEXT,
  created_at TEXT NOT NULL,
  FOREIGN KEY (company_id, run_id)
    REFERENCES payroll_runs(company_id, id)
);
CREATE INDEX idx_payroll_approvals_run
  ON payroll_approvals(company_id, run_id, created_at);

-- 10. ردپای ممیزی؛ append-only در سطح سرویس و دسترسی دیتابیس
CREATE TABLE payroll_audit_logs (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  actor_id TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  action TEXT NOT NULL,
  before_json TEXT CHECK (before_json IS NULL OR json_valid(before_json)),
  after_json TEXT CHECK (after_json IS NULL OR json_valid(after_json)),
  created_at TEXT NOT NULL
);
CREATE INDEX idx_payroll_audit_entity
  ON payroll_audit_logs(company_id, entity_type, entity_id, created_at);
```

## 3) نکات مهمی که DDL به‌تنهایی تضمین نمی‌کند

1. **عدم هم‌پوشانی تاریخ‌ها:** SQLite قید exclusion ندارد. بازه قراردادها و احکام باید در transaction سرویس با query کنترل هم‌پوشانی بررسی شوند؛ آزمون هم‌زمانی نیز لازم است.
2. **immutability:** نهایی‌شدن run و نسخه منتشرشده جدول قانونی باید در لایه سرویس و در صورت نیاز با triggerهای SQLite محافظت شود. این پیش‌نویس هنوز trigger نهایی تعریف نمی‌کند.
3. **محرمانگی:** رمزنگاری/ماسک‌کردن شناسه ملی و اطلاعات بانکی باید با الگوی امنیتی هسته Sophia تعیین شود؛ نگهداری plaintext در این طرح مجوز اجرایی نیست.
4. **شناسه کاربر و حسابداری:** `created_by`، `approved_by`، `actor_id` و پیوند سند حسابداری هنوز به جدول‌های واقعی کاربران/اسناد Sophia متصل نشده‌اند.
5. **قواعد قانونی:** جدول مالیات، بیمه و مزایا باید جداگانه versioned شود و هر نسخه دارای منبع رسمی، تاریخ انتشار و بازه اعتبار باشد. این سند هیچ نرخ قانونی را تعیین نمی‌کند.
6. **تراکنش D1:** مسیرهای finalize، import commit و accounting draft باید atomic و idempotent باشند؛ در صورت استفاده از batch، ترتیب و rollback واقعی در تست D1 بررسی شود.
7. **JSON1:** استفاده از `json_valid` باید با قابلیت‌های SQLite runtime در D1 تست شود؛ اگر در محیط هدف در دسترس نبود، validation در Worker و constraint جایگزین انتخاب شود.

## 3-b) دامنه یکتایی کلید Idempotency در run

10. کلید یکتای run باید `(company_id, period_id, idempotency_key)` باشد تا با قرارداد API که کلید را در محدوده شرکت و دوره تفسیر می‌کند هم‌خوان بماند. hash canonical ورودی همچنان باید در لایه سرویس ذخیره و کنترل شود؛ قید یکتا به‌تنهایی تشخیص استفاده مجدد از همان کلید با payload متفاوت را انجام نمی‌دهد. در چنین حالتی API باید `IDEMPOTENCY_CONFLICT` برگرداند و run جدید نسازد.

## 3-a) الزامات snapshot قوانین در run

8. **snapshot چنددامنه‌ای قوانین:** هر run برای هر domain موردنیاز دقیقاً یک ردیف در `payroll_run_legal_table_versions` نگه می‌دارد؛ انتخاب نسخه بر اساس تاریخ کسب‌وکار انجام و شناسه، hash منبع/داده و snapshot آن ثبت می‌شود. اتصال FK به جدول نسخه قانونی پس از طراحی و تثبیت آن جدول افزوده شود.
9. **کامل‌بودن دامنه‌ها:** پیش از finalize باید مجموعه domainهای الزامی run با ردیف‌های snapshot تطبیق داده شود؛ خالی‌بودن یا تکرار/ابهام domain باید محاسبه را متوقف کند.


## 3-c) یکسان‌سازی نوع زمان رخداد با قرارداد پایه

در تمام ستون‌های زمان رخداد این پیش‌نویس، از جمله `created_at`، `updated_at`، `approved_at` و `finalized_at`، نوع `TEXT` با قالب canonical ISO-8601 UTC و پسوند `Z` استفاده می‌شود؛ نمونه: `2026-12-12T09:30:00.000Z`. مقدار Unix milliseconds در این ستون‌ها مجاز نیست. تاریخ‌های کسب‌وکار مانند `start_date` و `effective_from` همچنان `YYYY-MM-DD` هستند و نباید با زمان رخداد ادغام شوند. این اصلاح با `FOUNDATION_DATA_CONTRACT_FA.md` هم‌راستا است.


## 3-d) قرارداد صریح تقویم دوره حقوق

در جدول `payroll_periods`، `jalali_year` و `jalali_month` کلید تقویمی دوره هستند و هر دو به تقویم جلالی اشاره می‌کنند؛ مقدار `calendar_system` در نسخه فعلی فقط `jalali` است. قید یکتا باید بر اساس شرکت، تقویم، سال و ماه شمسی باشد. ستون‌های `start_date` و `end_date` تاریخ میلادی canonical با قالب `YYYY-MM-DD` و شامل ابتدا و انتهای دوره‌اند؛ این دو ستون باید توسط سرویس از سال/ماه شمسی محاسبه و با کنترل سازگاری ثبت شوند، نه اینکه کلاینت بتواند ترکیب متناقضی از سال/ماه و بازه تاریخ ارسال کند.

برای هر دوره ماهانه، `start_date` برابر روز اول ماه شمسی تبدیل‌شده به تاریخ میلادی و `end_date` برابر آخرین روز همان ماه شمسی تبدیل‌شده به تاریخ میلادی است. طول اسفند باید از الگوریتم معتبر تقویم جلالی و نسخه ثابت/آزموده‌شده آن به دست آید؛ از فرض ثابت ۲۹ یا ۳۰ روز خودداری شود. تاریخ‌های مؤثر و کارکرد همچنان به شکل تاریخ میلادی ذخیره می‌شوند، اما UI و API دوره، سال و ماه شمسی را صریحاً اعلام می‌کنند.

## 4) موارد باز پیش از تبدیل به Migration

- نام و کلید اصلی جدول شرکت‌ها و نحوه tenant scoping در schema فعلی.
- جدول اشخاص/کارکنان، کاربران و نقش‌ها؛ آیا employee باید به party/person موجود متصل شود؟
- ساختار سند حسابداری، سرفصل‌ها، تفصیلی‌ها و وضعیت posting در Sophia.
- استاندارد شناسه‌ها، زمان‌ها، soft-delete و audit موجود.
- سیاست محرمانگی و رمزنگاری داده‌های هویتی و بانکی.
- سیاست تقویم/سال مالی و تبدیل تاریخ شمسی به تاریخ ذخیره‌سازی.
- نسخه واقعی SQLite/D1 و پشتیبانی runtime از JSON functions و triggerها.

## 5) دروازه پذیرش قبل از Migration 0012

Migration فقط زمانی ساخته شود که schema پایه و migrationهای 0001 تا 0011 در دسترس باشند و موارد باز بالا پاسخ گرفته باشند. سپس باید:
- نام‌گذاری و FKها با schema واقعی تطبیق داده شوند؛
- تست tenant isolation و cross-company FK نوشته شود؛
- تست تاریخ‌های مرزی و overlap نوشته شود؛
- تست تکرار import و idempotency اجرا شود؛
- تست reconcile ناخالص، کسورات، بیمه، مالیات و خالص اضافه شود؛
- migration روی یک D1 آزمایشی خالی و یک D1 ارتقایافته اجرا و نتیجه بررسی شود.

**هشدار:** این فایل عمداً در مسیر `docs/` قرار دارد و فایل migration نیست. اجرای SQL بالا روی دیتابیس عملیاتی یا staging توصیه نمی‌شود.