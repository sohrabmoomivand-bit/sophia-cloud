# طرح فنی Schema حقوق و دستمزد برای Cloudflare D1

وضعیت: طرح فنی بازبینی‌پذیر؛ **Migration اجرایی نیست**.
شاخه: `feature/payroll-design`
مبنای ذخیره پول: ریال صحیح (INTEGER). پایگاه داده: Cloudflare D1 / SQLite.

## 1) تصمیم‌های قطعی برای پیاده‌سازی

- کلیدهای اصلی شناسه‌های متنی تولیدشده در برنامه باشند؛ در تمام جدول‌های tenant-owned ستون `company_id TEXT NOT NULL` وجود داشته باشد.
- مبالغ پولی با `INTEGER NOT NULL` و واحد ریال ذخیره شوند. استفاده از `REAL`، `FLOAT` یا تبدیل ضمنی تومان ممنوع است.
- زمان کارکرد با دقیقه صحیح و تاریخ‌های تقویمی با متن استاندارد `YYYY-MM-DD` ذخیره شوند.
- زمان رخدادها UTC و ISO-8601 باشد؛ در صورت نیاز به مرتب‌سازی دقیق، قالب ثابت UTC استفاده شود.
- روی جدول‌های tenant-owned قیدهای یکتایی و FK مرکب شامل `company_id` اعمال شود؛ صرفاً فیلترکردن در کد کافی نیست.
- `PRAGMA foreign_keys = ON` در مسیر اتصال/اجرای مهاجرت و آزمون‌های D1 بررسی شود؛ رفتار واقعی محیط استقرار باید تست شود.
- از قابلیت‌های اختصاصی PostgreSQL مانند `CREATE INDEX CONCURRENTLY`، `INCLUDE`، نوع `UUID` و `JSONB` استفاده نشود.
- JSON فقط برای payload خام، snapshot و trace؛ فیلدهای قابل جست‌وجو/قید باید ستون مستقل داشته باشند.
- مقادیر وضعیت با `CHECK` محدود شوند؛ تغییر وضعیت فقط از مسیر سرویس مجاز انجام شود.

## 2) نقشه وابستگی موجودیت‌ها

```mermaid
erDiagram
  payroll_employees ||--o{ payroll_contracts : has
  payroll_contracts ||--o{ payroll_salary_versions : governs
  payroll_periods ||--o{ payroll_attendance : contains
  payroll_periods ||--o{ payroll_attendance_imports : receives
  payroll_attendance_imports ||--o{ payroll_attendance_import_rows : stages
  payroll_periods ||--o{ payroll_runs : calculates
  payroll_runs ||--o{ payroll_run_employees : includes
  payroll_run_employees ||--o{ payroll_run_items : details
  payroll_run_employees ||--o| payroll_slips : issues
  payroll_runs ||--o{ payroll_approvals : reviews
  payroll_runs ||--o{ payroll_payments : pays
  payroll_runs ||--o| payroll_accounting_links : drafts
  payroll_legal_table_versions ||--o{ payroll_legal_table_brackets : defines
```

این ERD فقط روابط ماژول را نشان می‌دهد. اتصال به اشخاص، حساب‌ها، اسناد، کاربران و شرکت‌های موجود باید پس از دریافت Schema واقعی Sophia با FKهای واقعی جایگزین شود؛ جدول موازی برای دفتر کل یا اشخاص ساخته نشود.

## 3) قرارداد کلیدها و قیود tenant

برای هر جدول فرزند که به موجودیت tenant-owned اشاره می‌کند:
- کلید یکتای والد به شکل `UNIQUE(company_id, id)` تعریف شود.
- ارجاع فرزند با `FOREIGN KEY(company_id, parent_id) REFERENCES parent(company_id, id)` انجام شود.
- حذف والدهای مالی/حقوقی با `ON DELETE RESTRICT` باشد؛ پاک‌سازی آبشاری برای run، فیش، پرداخت، audit یا اسناد مالی ممنوع.
- برای داده‌های staging قابل حذف، سیاست حذف محدود و صریح تعریف شود؛ هرگز از cascade به جدول‌های قطعی استفاده نشود.
- در API، company scope از نشست احراز هویت‌شده استخراج شود؛ `company_id` ارسالی کلاینت مرجع مجوز نیست.

الگوی پیشنهادی:
```sql
CREATE TABLE example_parent (
  id TEXT NOT NULL,
  company_id TEXT NOT NULL,
  created_at TEXT NOT NULL,
  PRIMARY KEY (id),
  UNIQUE (company_id, id)
);

CREATE TABLE example_child (
  id TEXT NOT NULL PRIMARY KEY,
  company_id TEXT NOT NULL,
  parent_id TEXT NOT NULL,
  FOREIGN KEY (company_id, parent_id)
    REFERENCES example_parent(company_id, id)
    ON UPDATE RESTRICT ON DELETE RESTRICT,
  UNIQUE (company_id, id)
);
```

این قطعه الگوی توضیحی است و نباید بدون تطبیق نام و کلیدهای جداول واقعی به‌عنوان migration اجرا شود.

## 4) تعریف منطقی جدول‌ها و قواعد D1

| جدول | قیود/ایندکس‌های ضروری |
|---|---|
| payroll_employees | `UNIQUE(company_id, employee_code)`; ایندکس `(company_id, status, last_name)`; شناسه ملی در صورت الزام، رمزنگاری/ماسک و کنترل دسترسی |
| payroll_contracts | FK مرکب به کارمند؛ ایندکس `(company_id, employee_id, start_date, end_date)`; بازه معتبر با start <= end |
| payroll_salary_versions | FK مرکب به کارمند و قرارداد؛ `UNIQUE(company_id, employee_id, version_no)`; ایندکس تاریخ اعتبار؛ عدم هم‌پوشانی با trigger یا منطق تراکنشی |
| payroll_item_types | `UNIQUE(company_id, code)`; category و calculation_method با CHECK |
| payroll_item_rules | FK مرکب به نوع قلم و نسخه جدول قانونی؛ ایندکس `(company_id, item_type_id, effective_from)` |
| payroll_legal_table_versions | `UNIQUE(company_id, jurisdiction, tax_year, version)`; وضعیت draft/published/retired؛ نسخه منتشرشده immutable |
| payroll_legal_table_brackets | FK مرکب به نسخه جدول؛ CHECK برای حدود و نرخ؛ ایندکس `(company_id, legal_table_version_id, rule_code, lower_bound_irr)` |
| payroll_periods | `UNIQUE(company_id, year, month)`; CHECK ماه 1..12 و start_date <= end_date |
| payroll_attendance_imports | FK مرکب به دوره؛ `UNIQUE(company_id, idempotency_key)`; checksum و وضعیت import |
| payroll_attendance_import_rows | FK مرکب به import؛ `UNIQUE(company_id, import_id, row_number)`; raw_payload فقط staging |
| payroll_attendance | FK مرکب به دوره و کارمند؛ تمام دقیقه‌ها CHECK >= 0؛ یکتایی `(company_id, period_id, employee_id)` برای رکورد تجمیعی تأییدشده |
| payroll_runs | FK مرکب به دوره و نسخه قانونی؛ `UNIQUE(company_id, period_id, run_no)` و `UNIQUE(company_id, idempotency_key)`; status با CHECK |
| payroll_run_employees | FK مرکب به run و کارمند؛ `UNIQUE(company_id, run_id, employee_id)`; مبالغ صحیح و snapshot محاسبه |
| payroll_run_items | FK مرکب به run_employee؛ amount و پایه‌ها INTEGER؛ ایندکس `(company_id, run_employee_id)` |
| payroll_slips | FK مرکب به run_employee؛ `UNIQUE(company_id, slip_no)` و در صورت یک فیش به‌ازای هر کارمند/run، `UNIQUE(company_id, run_employee_id)` |
| payroll_approvals | FK مرکب به run؛ ایندکس `(company_id, run_id, created_at)`; نگهداری تاریخچه، بدون overwrite |
| payroll_payments | FK مرکب به run و کارمند؛ amount > 0؛ `UNIQUE(company_id, idempotency_key)`; ایندکس وضعیت/تاریخ |
| payroll_accounting_links | FK مرکب به run؛ `UNIQUE(company_id, run_id)` برای یک draft فعال در هر run، با سیاست نسخه‌بندی روشن |
| payroll_audit_logs | append-only؛ ایندکس `(company_id, entity_type, entity_id, created_at)`; عدم cascade و عدم update/delete در مسیر عادی |

## 5) محدودیت‌هایی که CHECK ساده حل نمی‌کند

SQLite نمی‌تواند با یک CHECK ساده هم‌پوشانی دو بازه را بین ردیف‌ها کنترل کند. برای قراردادها و احکام حقوق:
1. عملیات درج/اصلاح باید در یک تراکنش انجام شود.
2. ردیف‌های فعال همان employee و company با شرط هم‌پوشانی بازه جست‌وجو شوند.
3. در صورت وجود هم‌پوشانی، عملیات با خطای دامنه رد شود.
4. برای جلوگیری از race، مسیر نوشتن باید سریال‌پذیری عملیاتی و retry محدود داشته باشد؛ رفتار D1 در آزمون رقابتی بررسی شود.
5. اگر trigger انتخاب شد، تست‌های trigger روی نسخه SQLite سازگار با D1 الزامی است.

شرط هم‌پوشانی دو بازه بسته: `existing.start_date <= new.end_date AND new.start_date <= existing.end_date`؛ برای بازه باز، NULL انتهای بازه باید صریح مدیریت شود.

## 6) مبالغ، نرخ‌ها و گردکردن

- مبالغ نهایی و پایه‌ها integer ریال باشند.
- نرخ درصدی به‌صورت basis points یا صورت/مخرج صحیح ذخیره شود؛ از اعشار دودویی استفاده نشود.
- اگر حاصل ضرب از محدوده امن integer فراتر می‌رود، محاسبه در سرویس با BigInt انجام و قبل از ذخیره range-check شود؛ D1 مقدار نهایی قابل‌ذخیره را به INTEGER محدود کند.
- قرارداد گردکردن برای هر قلم (floor/half-up/...) مستند و در موتور واحد باشد.
- `quantity_scaled` و `rate_scaled` فقط همراه با تعریف دقیق scale/version استفاده شوند؛ ترجیحاً نرخ‌های قانونی در صورت/مخرج صحیح یا basis points نگهداری شوند.
- مقدار `net_irr` باید از جمع دقیق اقلام و کسورات بازتولیدپذیر باشد؛ reconciliation در سرویس و تست الزامی است.

## 7) تراکنش‌ها و idempotency

هر عملیات چندجدولی باید در یک تراکنش D1 با batch/transaction pattern پشتیبانی‌شده در Worker انجام شود:
- import commit: ثبت وضعیت import و درج attendance با کلید یکتای منبع؛ تکرار درخواست نباید رکورد جدید بسازد.
- calculate: ایجاد run و ردیف‌های run employee/items با یک idempotency key؛ retry همان پاسخ منطقی را بازیابی کند.
- finalize: بررسی approval quorum، قفل دوره و تغییر وضعیت نهایی به‌صورت اتمیک؛ اجرای دوباره نباید دوباره‌کاری کند.
- payment: هر پرداخت یک idempotency key مستقل؛ پرداخت جزئی مجاز اما مجموع پرداخت‌ها نباید از خالص قابل پرداخت تجاوز کند.
- accounting draft: یک draft قابل ردیابی به ازای run؛ تولید مجدد باید نسخه یا همان نتیجه را برگرداند و ثبت قطعی انجام ندهد.

## 8) ایندکس‌ها و محدودیت‌های SQLite

- هر ایندکس با الگوی query واقعی طراحی شود؛ از ایندکس‌های تکراری و پرهزینه پرهیز شود.
- ستون‌های FK پرکاربرد در child index شوند؛ SQLite الزاماً برای FK فرزند index خودکار نمی‌سازد.
- ایندکس یکتا/جزئی فقط پس از تعیین دقیق وضعیت‌های فعال و semantics آن تعریف شود.
- از `ALTER TABLE` محدود SQLite آگاه باشید؛ تغییر ساختارهای پیچیده ممکن است نیازمند create-copy-rename باشد.
- Migrationها افزایشی، کوچک و قابل بازگشت عملیاتی طراحی شوند؛ rollback تخریبی برای داده حقوق و دستمزد ممنوع.
- پیش از اعمال migration در محیط، نسخه SQLite/D1 و پشتیبانی syntax در D1 واقعی بررسی شود.

## 9) حداقل مجموعه تست Schema

1. ساخت دو شرکت و رد تمام FKهای cross-company.
2. رد employee_code تکراری در یک شرکت و پذیرش همان کد در شرکت دیگر.
3. رد ماه نامعتبر و بازه تاریخ معکوس.
4. رد دقیقه منفی و مبلغ اعشاری/متنی نامعتبر.
5. رد بازه‌های قرارداد/حکم هم‌پوشان، شامل مرزهای یکسان و NULL end_date.
6. جلوگیری از تغییر نسخه قانونی منتشرشده.
7. رد run employee تکراری برای یک run.
8. idempotency برای import، calculate، finalize، payment و accounting draft.
9. جلوگیری از حذف cascade روی run، slip، payment و audit.
10. reconciliation جمع اقلام و پرداخت‌های جزئی.
11. تست رقابتی دو درخواست همزمان برای finalize و ثبت پرداخت.
12. آزمون migration از صفر و ارتقای نسخه موجود روی D1 staging.

## 10) موانع پیش از نوشتن Migration 0012

- لازم است سورس واقعی و migrationهای 0001 تا 0011 وارد مخزن شوند.
- باید ساختار واقعی شرکت‌ها، اشخاص، کاربران/نقش‌ها، حساب‌ها، اسناد و API envelope مشخص شود.
- باید تصمیم گرفته شود employee به person موجود متصل می‌شود یا فقط شناسه خارجی دارد؛ پیش‌فرض این طرح ساخت person table جدید نیست.
- باید مدل journal و account dimensions برای accounting draft بررسی شود.
- باید قرارداد دقیق D1 binding، الگوی migration و تست Worker از سورس واقعی استخراج شود.
- پس از این بررسی‌ها، جدول‌های حداقلی و FKها تثبیت و سپس migration افزایشی ساخته شود.

**معیار خروج این مرحله:** بازبینی این طرح و تطبیق با Schema واقعی. تا پیش از آن، این سند نباید به‌عنوان schema نهایی یا migration قابل اجرا تلقی شود.
