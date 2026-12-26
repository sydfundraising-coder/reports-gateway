# reports-gateway — reports.bapsanz.org.au

A tiny Vercel project that owns **reports.bapsanz.org.au** and sends each path to its own system.
Each system stays its own Vercel project (and its own Supabase project); nothing here holds data.

| Path | Goes to |
|---|---|
| /jholi/ | Sponsorship Reporting Portal (Vercel project serving https://sponsorship-ten.vercel.app) |

## Adding a new system (no DNS change)
1. In `vercel.json` add — replacing `donors` and the address:
   ```json
   { "source": "/donors", "destination": "/donors/", "permanent": false }          // under "redirects"
   { "source": "/donors/", "destination": "https://<donors-app>.vercel.app/" },    // under "rewrites"
   { "source": "/donors/:path*", "destination": "https://<donors-app>.vercel.app/:path*" }
   ```
2. Add a link to it in `index.html`.
3. Upload both files to this Vercel project.
4. In that system's Supabase project → Authentication → URL Configuration: Site URL `https://reports.bapsanz.org.au/donors/`, Redirect URL `https://reports.bapsanz.org.au/donors/**`.
The new app must use relative links (or its own base path), since it is served under /donors/.
