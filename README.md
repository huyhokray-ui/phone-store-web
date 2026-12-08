# PHONE_STORE Frontend v1

## What this is
A responsive Vietnamese-language frontend starter for the PHONE_STORE Supabase project. All displayed monetary values use Vietnamese đồng (VND):
- Vietnamese menus and labels; VND currency formatting
- Email/password login using Supabase Auth
- Loads employee profile via `ps_employees.auth_user_id`
- Loads role via `ps_employee_roles` -> `ps_roles`
- Shows role-filtered navigation
- Dashboard reads product count, in-stock IMEI count, active repairs, and outstanding debt view
- Module landing pages for products/IMEI, inventory, sales, repairs, customers, finance, reports
- Supabase URL and anon/publishable key configured in browser settings

## Run
1. Extract ZIP.
2. Serve `index.html` using a local static web server or deploy to a static host (avoid `file://` if browser blocks module/CDN requests).
3. Open Settings / Cấu hình kết nối and enter:
   - Supabase Project URL
   - Supabase anon/public key (never service_role)
4. Create an Auth user in Supabase.
5. Create `ps_employees` row and link `auth_user_id` to Auth user UUID.
6. Insert role assignment into `ps_employee_roles`.
7. Sign in.

## Important
This is a frontend starter, not a finished production app. It uses the existing REST/RPC objects. Detailed create/edit forms and complete transaction workflows are the next implementation step.
The role menu is a UX convenience; database RLS is the actual security boundary.
