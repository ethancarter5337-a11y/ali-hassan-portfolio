# Portfolio Supabase setup

This version stores project and experience content in the shared Supabase table `public.portfolio_content`.

## Environment variables
Set these in Vercel for Production, Preview, and Development:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (Supabase publishable key)

## First admin account
Open `/admin`, use `ethancarter5337@gmail.com`, enter a strong password, and click **Create admin account (first time only)**. Confirm the email using the Supabase Auth email. Then sign in.

The database RLS policies permit public reads but restrict inserts, updates, and deletes to the exact admin email above. Never put a Supabase service-role key in frontend code.
