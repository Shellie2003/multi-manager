# Modèle de données (version fonctionnelle)

## Entités transversales

- `Tenant(id, name, plan, status)`
- `Site(id, tenant_id, type, name, location)`
- `User(id, tenant_id, email, phone, status)`
- `Role(id, tenant_id, name)`
- `Permission(id, module, action)`
- `UserRole(user_id, role_id)`

## Domaine Stock

- `InventoryItem(id, tenant_id, site_id, sku, name, unit, min_level)`
- `Batch(id, item_id, lot_number, expiry_date, quantity)`
- `StockMovement(id, item_id, type, qty, source, destination, created_at)`
- `Supplier(id, tenant_id, name, contact)`

## Domaine Scolaire

- `Student(id, tenant_id, site_id, registration_no, full_name, level)`
- `Teacher(id, tenant_id, site_id, full_name, subject)`
- `Classroom(id, tenant_id, site_id, label, level)`
- `Attendance(id, student_id, date, status)`
- `Grade(id, student_id, subject, term, score)`

## Domaine RH

- `Employee(id, tenant_id, site_id, employee_code, full_name, department)`
- `Contract(id, employee_id, type, start_date, end_date, salary_base)`
- `LeaveRequest(id, employee_id, leave_type, start_date, end_date, status)`
- `PayrollRecord(id, employee_id, month, gross, deductions, net)`

## Règles de base

1. Toutes les entités métier incluent `tenant_id`.
2. Les données opérationnelles incluent `site_id` quand applicable.
3. Les suppressions doivent être logiques (`deleted_at`) pour audit.
4. Les changements sensibles doivent être historisés.
