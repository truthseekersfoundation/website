# Truth Seekers Foundation Website (`www.truthseekersfoundation.org.au`)

Clean, fast, \$0/month static website hosted on **GitHub Pages** for **Truth Seekers Foundation Limited** (`ABN 35 632 729 009`).

## Quick Customizations Before Going Live on Custom Domain
1. **Exact GiveNow Link:** In `index.html`, search for `id="givenow-link"` and replace `https://www.givenow.com.au/` with your exact GiveNow campaign URL.
2. **Optional BSB & Account Number:** Add your Australian charity bank details inside the `donate-panel` section of `index.html` whenever you're ready to display them publicly.

## Connecting `www.truthseekersfoundation.org.au` (GitHub Pages + Cloudflare Free)
1. In GitHub repo **Settings → Pages**:
   - Source: `Deploy from a branch` → Branch `main` / `/ (root)`
   - Custom domain: `www.truthseekersfoundation.org.au` (tick **Enforce HTTPS** once DNS propagates)
2. In **Cloudflare DNS** for `truthseekersfoundation.org.au`:
   - `CNAME` record: `www` → `truthseekersfoundation.github.io` (DNS only / grey cloud first until GitHub issues SSL)
   - `A` records for apex (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. In **Cloudflare Redirect Rules** for `truthseekersfoundation.org`:
   - Redirect `truthseekersfoundation.org/*` and `www.truthseekersfoundation.org/*` → `https://www.truthseekersfoundation.org.au/$1` (**301 Permanent**). *(Does NOT affect your Microsoft 365 `@truthseekersfoundation.org` MX email records!)*
