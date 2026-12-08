# ZenXSecurity

Elite offensive security website — ready for **GitHub → Vercel → GoDaddy**.

## Deploy in 3 steps

### 1. Push to GitHub
1. Create a new repository on GitHub (public or private).
2. Upload everything inside the `zenxsecurity` folder to the root of the repo  
   (so `index.html` sits at the root, not inside another folder).
3. Commit and push.

```bash
git init
git add .
git commit -m "Initial ZenXSecurity site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Click **Add New Project** → import your repository.
3. Framework Preset: **Other** (or leave default).
4. Root Directory: leave blank (files are at repo root).
5. Click **Deploy**.

Your site will be live on a `*.vercel.app` URL within seconds.

### 3. Connect GoDaddy domain
1. In Vercel → your project → **Settings** → **Domains**.
2. Add your domain (e.g. `zenxsecurity.com` and `www.zenxsecurity.com`).
3. Vercel will show the DNS records you need.
4. In GoDaddy → **DNS Management** for your domain:
   - For root domain (`@`): add an **A** record pointing to `76.76.21.21`
   - For `www`: add a **CNAME** record pointing to `cname.vercel-dns.com`
5. Wait for DNS propagation (usually 5–30 minutes).
6. Vercel issues a free SSL certificate automatically.

After the domain is live, update:
- `robots.txt` → replace `YOUR-DOMAIN.com`
- `sitemap.xml` → replace `YOUR-DOMAIN.com`
- Open Graph URL in `index.html` if desired

## Contact form
The form opens the visitor’s email client pre-filled to **zensec-xerot@proton.me**.  
No third-party form service required.

## Project structure
```
├── index.html          # Main site
├── 404.html            # Custom 404
├── favicon.svg
├── vercel.json         # Security headers + clean URLs
├── robots.txt
├── sitemap.xml
├── css/style.css
├── js/main.js
└── assets/
```

## Local preview
```bash
# Any static server works
python3 -m http.server 8000
# open http://localhost:8000
```

---
ZenXSecurity · Precision. Discretion. Impact.
