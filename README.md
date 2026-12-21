# GUILDBOTVERSE

Premium responsive guild marketplace UI with a Supabase-backed foundation for authentication, database records, RLS and private proof storage. Manual UPI only; no payment gateway is integrated. Glory values are advertised targets, never guaranteed outcomes.

## Local development

1. Install Node.js 20+ and run `npm install`.
2. Create a Supabase project; copy `.env.example` to `.env.local` and add the project URL and **anon/publishable** key. Do not put service-role credentials in client env or Git.
3. Apply `supabase/migrations/202612210001_initial.sql` in the Supabase SQL editor (or via Supabase CLI).
4. Configure Auth email verification and a production Site URL / redirect URLs in Supabase Auth.
5. Populate `server_regions` with only supported regions, configure UPI/payee/instructions/QR in `website_settings`, and provision the first admin with the operator procedure below.
6. Run `npm run dev`; production build: `npm run build`.

Without Supabase credentials, the public marketing pages render, but authentication and customer data are intentionally unavailable. This project must not be represented as a completed order/payment workflow until the backend checkout, payment-submission UI, admin verification UI, and deployment testing have been completed.

## Provisioning administrators securely

There is no public admin registration. Create and email-verify the auth user using the trusted Supabase dashboard/operator workflow, then use the SQL editor as project owner to assign a role:

```sql
insert into public.user_roles(user_id,role)
select id,'super_admin' from auth.users where email = 'ADMIN_EMAIL'
on conflict(user_id) do update set role='super_admin';
```

Substitute a real operator-managed email. Never put a password or service-role key in source. Admin authorization is determined by RLS-backed `user_roles`; the browser must never be considered an authorization boundary.

## Supabase notes

- Migration provisions initial plans, enums, tables, indexes, RLS and private `payment-proofs` / public `product-images` buckets.
- Do not make `payment-proofs` public. Use authenticated user-scoped access or short-lived signed URLs in the admin application.
- `approve_payment` is a transactional security-definer RPC for manual admin decisions, rejects repeat resolution, logs the action, and starts a seven-day membership only on verified approval. Test it against a staging project before production.
- Keep an eye on rate limits, email deliverability, backup/retention, and Supabase security advisor findings. Rate limiting for auth and support should be enforced at the edge/reverse proxy before launch.

## Netlify deployment

Connect this Git repository to Netlify; `netlify.toml` configures `npm run build`, `dist`, and SPA route fallback. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as Netlify environment variables. Apply migrations separately, configure Supabase Auth redirect URLs for the Netlify domain, and verify private storage policies. Never add secrets to GitHub or client-side variables. Use a preview/staging Supabase project before live data.

## Scope and testing status

Implemented: responsive public pages, plan display, plan pricing seeds, Supabase client initialization, email registration/login session calls, customer order-list read under RLS, schema/storage/RLS foundation, admin verification RPC, Netlify build configuration.

Not implemented and therefore **not complete / not production-ready**: checkout/order form and durable order creation, payment screenshot + UTR submission UI, customer order/payment detail and resubmission, forgot/reset password screens, separate protected admin UI, UPI and image management UI, support inbox/form, membership history/renewal UI, comprehensive edge-function validation/rate limiting/notifications, and end-to-end/mobile/database-policy tests. Do not accept customer payments until those capabilities are implemented and tested against staging. No successful/fake payment or fulfillment is simulated.
