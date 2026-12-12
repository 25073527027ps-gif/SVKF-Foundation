# SVKF Foundation

Website for the Sharda Virendra Kanyadan Foundation.

- `index.html`: the whole website (HTML, CSS, JavaScript)
- `schema.sql`: the Supabase database schema and access rules

## Deploy
Import this repository in Vercel. Framework preset: Other. No build command needed.

## Admin access
After creating and confirming your account, run this in the Supabase SQL Editor:

    insert into public.admins select id from auth.users where email='you@example.com';
