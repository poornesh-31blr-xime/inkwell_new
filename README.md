# Inkwell — campus literary magazine portal (P05)

Single-page site (`index.html`) backed by Supabase (project `Inkwell-Development`).

## Deploy on Netlify
1. Netlify → Add new site → Import from Git → choose this repo.
2. Build command: leave empty. Publish directory: `.` (already set in `netlify.toml`).
3. In Supabase → Authentication → URL Configuration, set the Site URL and a Redirect URL to your Netlify address, so sign-up and password-reset emails link back to the site.

## Roles
Writer, Reviewer and Scrum tester can be chosen at sign-up. The faculty editor role is granted with the editor code on the Account page.

See `docs/TEST-REPORT.md` for the backend (81) and browser (60) test results.
