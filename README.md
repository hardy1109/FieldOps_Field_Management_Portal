# FieldOps — Field Management Portal v2.1

A polished field-service operations portal built with React, TypeScript, Vite, Tailwind CSS and Supabase.

## Features

- Supabase email/password authentication
- Role model: Admin, Manager, Technician, Customer
- Role-aware navigation
- Operations dashboard
- Work order lifecycle
- Dispatch & schedule
- Technician management
- Customer management
- Inventory and low-stock tracking
- Service request intake
- Reports and CSV export
- Work-order history
- Responsive desktop/mobile layout

## Run in IntelliJ IDEA

1. Extract the ZIP.
2. Open the `project` folder in IntelliJ IDEA.
3. Open IntelliJ Terminal.
4. Run:

```bash
npm install
npm run dev
```

5. Open `http://localhost:5173`.

## Supabase setup

The `.env` file contains the `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` values expected by the frontend. Keep this file private.

Run these SQL migrations in Supabase SQL Editor in order:

1. `supabase/migrations/20260818171640_create_field_management_schema.sql`
2. `supabase/migrations/20260819000000_fieldops_v2.sql`
3. `supabase/migrations/20260819120000_auth_roles_rls.sql`

Then create an account from `/login`. New sign-ups are created as `customer` by default.

To promote a trusted account to manager/admin, use the authenticated user's UUID in Supabase SQL:

```sql
update public.profiles
set role = 'manager'
where id = 'YOUR_AUTH_USER_UUID';
```

For a technician or customer account, link the profile to the matching row:

```sql
update public.profiles
set role = 'technician', technician_id = 'TECHNICIAN_UUID'
where id = 'YOUR_AUTH_USER_UUID';
```

```sql
update public.profiles
set role = 'customer', customer_id = 'CUSTOMER_UUID'
where id = 'YOUR_AUTH_USER_UUID';
```

## Important security note

The original demo migration intentionally allowed anonymous CRUD access. The final migration replaces those policies with authenticated, role-aware RLS. Run the auth/RLS migration before using real data.
