# طراحی اجرایی ماژول حقوق و دستمزد Sophia Cloud

وضعیت: طراحی پیشنهادی؛ هنوز Migration یا کد اجرایی نیست.
شاخه: feature/payroll-design

## دامنه نسخه جامع ایران
- چندشرکتی و چنددوره‌ای؛ تمام رکوردهای عملیاتی tenant-scoped با company_id.
- ورود کارکرد دستی، فایل اکسل/CSV و اتصال Adapter به دستگاه یا سامانه حضور و غیاب.
- پرونده پرسنلی، قرارداد، احکام تاریخ‌دار، عوامل حقوق، جداول قانونی نسخه‌بندی‌شده، محاسبات، فیش، پرداخت، تأیید و سند حسابداری.
- واحد پول ذخیره‌سازی: ریال صحیح (INTEGER). زمان کارکرد: دقیقه صحیح. از SQLite REAL برای مبالغ و نرخ‌های حساس استفاده نشود.

## اصول مدل داده
1. شناسه رکوردها TEXT؛ زمان‌ها ISO-8601 UTC؛ تاریخ‌های کاری به صورت YYYY-MM-DD.
2. همه جداول tenant-owned دارای company_id و قیدهای مرکب برای جلوگیری از ارجاع بین شرکت‌ها باشند.
3. قرارداد و حکم حقوق دارای effective_from و effective_to؛ هم‌پوشانی بازه‌های معتبر برای یک کارمند/نوع حکم ممنوع.
4. جداول قانونی immutable و versioned باشند؛ هر run نسخه دقیق هر domain قانونی موردنیاز و موتور محاسبه را snapshot کند.
5. داده خام import از attendance نهایی جدا باشد؛ commit ورودی فقط پس از validate و تأیید کاربر.
6. run نهایی‌شده غیرقابل ویرایش باشد؛ اصلاح با run تعدیلی جدید و audit trail.
7. کلید idempotency برای محاسبه، import commit، پرداخت و تولید سند حسابداری الزامی است.
8. تمام عملیات تغییر وضعیت با کنترل دسترسی، تراکنش D1 و ثبت audit انجام شوند.

## موجودیت‌ها و فیلدهای اصلی

| جدول | فیلدهای اصلی و ملاحظات |
|---|---|
| payroll_employees | id, company_id, employee_code, first_name, last_name, national_id, insurance_number, employment_date, termination_date, status |
| payroll_contracts | id, company_id, employee_id, contract_no, contract_type, start_date, end_date, work_schedule_id, status |
| payroll_salary_versions | id, company_id, employee_id, contract_id, effective_from, effective_to, base_salary_irr, daily_wage_irr, version_no, approved_at |
| payroll_item_types | id, company_id, code, title, category, calculation_method, active |
| payroll_item_rules | id, company_id, item_type_id, effective_from, effective_to, taxable, insurable, formula_key, legal_table_version_id |
| payroll_legal_table_versions | id, company_id, jurisdiction, tax_year, version, effective_from, effective_to, source_reference, published_at |
| payroll_legal_table_brackets | id, company_id, legal_table_version_id, rule_code, lower_bound_irr, upper_bound_irr, rate_basis_points, fixed_amount_irr |
| payroll_periods | id, company_id, year, month, start_date, end_date, status |
| payroll_attendance_imports | id, company_id, period_id, source_type, file_name, checksum, status, created_by, committed_at |
| payroll_attendance_import_rows | id, company_id, import_id, row_number, external_employee_code, raw_payload_json, validation_status, error_json |
| payroll_attendance | id, company_id, period_id, employee_id, work_minutes, overtime_minutes, night_minutes, holiday_minutes, leave_minutes, absence_minutes, source_type, source_ref, status |
| payroll_runs | id, company_id, period_id, run_no, engine_version, status, input_hash, totals_irr, idempotency_key, created_by, finalized_at |
| payroll_run_legal_table_versions | id, company_id, run_id, domain, jurisdiction, legal_table_version_id, effective_on, source_document_hash, data_hash, version_snapshot_json |
| payroll_run_employees | id, company_id, run_id, employee_id, gross_irr, employee_insurance_irr, employer_insurance_irr, tax_irr, deductions_irr, net_irr, snapshot_json |
| payroll_run_items | id, company_id, run_employee_id, item_type_code, quantity_scaled, rate_scaled, amount_irr, taxable_base_irr, insurable_base_irr, calculation_trace_json |
| payroll_slips | id, company_id, run_employee_id, slip_no, issued_at |
| payroll_approvals | id, company_id, run_id, action, actor_id, comment, created_at |
| payroll_payments | id, company_id, run_id, employee_id, amount_irr, payment_date, bank_reference, status, idempotency_key |
| payroll_accounting_links | id, company_id, run_id, journal_id, status, created_at |
| payroll_audit_logs | id, company_id, actor_id, entity_type, entity_id, action, before_json, after_json, created_at |

payroll_runs نباید یک legal_table_version_id منفرد داشته باشد؛ هر run می‌تواند به چند domain قانونی وابسته باشد. نسخه‌های انتخاب‌شده باید در payroll_run_legal_table_versions به‌ازای هر domain ثبت شوند و snapshot هر نسخه همراه hash منبع و داده حفظ شود. قید یکتای پیشنهادی برای این رابطه (company_id, run_id, domain) است و ارجاع به run باید با FK مرکب tenant-scoped انجام شود.

این فهرست منطقی است؛ پیش از Migration باید با مدل حساب‌ها، اشخاص، اسناد و نقش‌های موجود Sophia تطبیق داده شود. از ساخت جدول موازی برای دفتر کل یا پرداخت خودداری شود. فیلدهای این جدول‌ها هنوز طرح مفهومی‌اند و باید با DDL نهایی و قراردادهای موجود تطبیق داده شوند.

## قواعد محاسبات
- محاسبه ناخالص از اجزای حکم و کارکرد تأییدشده تشکیل شود.
- هر قلم دارای روش محاسبه و قواعد شمول مالیات/بیمه با تاریخ اعتبار باشد.
- نرخ‌ها و حدود قانونی در کد hard-code نشوند؛ از نسخه جدول قانونی دوره استفاده شود.
- خروجی هر run شامل ریز اقلام، پایه‌های مشمول، نرخ/قاعده اعمال‌شده و trace قابل بازبینی باشد.
- مالیات پلکانی و سقف‌های بیمه باید با الگوریتم integer/rational و گردکردن مستند محاسبه شوند.
- سهم کارفرما و سهم کارمند جداگانه محاسبه و گزارش شوند.
- محاسبه مجدد روی run تأیید/نهایی‌شده ممنوع؛ run جدید با شماره جدید ساخته شود.

## گردش وضعیت
period: open -> attendance_locked -> payroll_review -> closed
run: draft -> submitted -> approved -> finalized
payment: pending -> partially_paid -> paid (یا failed/cancelled با ثبت علت)
هیچ API عمومی نباید run را بدون تأیید مجاز finalized کند.

## کنترل‌های امنیتی
- مجوزها به تفکیک employee, payroll_operator, payroll_approver, accountant, treasury و auditor.
- کارمند فقط فیش خود را ببیند.
- اطلاعات هویتی و بانکی در پاسخ‌های عمومی حذف/ماسک شوند.
- تغییر حساب بانکی، حکم، وضعیت قرارداد و نهایی‌سازی نیازمند audit event باشد.
- تمام queryها و foreign keyها به company_id محدود شوند.

## برنامه تحویل
1. بررسی Schema واقعی Sophia و قرارداد حسابداری/اشخاص/کاربران.
2. تثبیت ERD و نام‌گذاری نهایی؛ سپس Migration افزایشی D1.
3. تست tenant isolation، تاریخ اعتبار، duplicate import و محاسبات مرزی.
4. API پرونده و قرارداد، سپس attendance/import.
5. موتور محاسبات و جداول قانونی با تست‌های golden.
6. تأیید، فیش، پرداخت و پیش‌نویس سند حسابداری.
7. آزمون Staging و بازبینی امنیت؛ فقط پس از تأیید انتشار.

## معیار پذیرش
- هیچ داده‌ای بین دو company قابل خواندن یا ارجاع نباشد.
- یک کارمند در یک شرکت برای یک دوره attendance نهایی یکتا داشته باشد.
- import تکراری با checksum/idempotency تشخیص داده شود.
- محاسبه برای ورودی و نسخه قانونی یکسان deterministic باشد.
- جمع اقلام با ناخالص، کسورات و خالص reconcile شود.
- سند حسابداری پیشنهادی متوازن باشد و تا تأیید نهایی ثبت قطعی نشود.
- هیچ نرخ/معافیت قانونی بدون منبع و تاریخ اعتبار فعال نشود.
