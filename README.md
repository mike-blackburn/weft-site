# Weft website

The public home, support and privacy pages for Weft, the cross stitch and needlepoint calculator. Plain HTML and CSS, served by GitHub Pages at https://mike-blackburn.github.io/weft-site/ (the app's code lives in a separate private repo).

- `index.html` home page. When the App Store listing exists, swap the "Coming soon" line for the commented-out App Store button and put in the real app link.
- `support.html` contact email (weft@canecrow.net, a Porkbun forward) and FAQ.
- `privacy.html` privacy policy. If the app ever adds analytics, accounts, iCloud sync or any network feature, update this page (and the App Store privacy answers) first.

## Optional: use your own domain (for example weft.yourdomain.com)

1. In Porkbun, open the domain's DNS records and add a **CNAME** record: host `weft`, answer `mike-blackburn.github.io`.
2. In this repo on GitHub: Settings > Pages > Custom domain, type `weft.yourdomain.com`, Save. GitHub adds a `CNAME` file to the repo.
3. Wait for the DNS check to pass (minutes to a few hours), then tick **Enforce HTTPS**.
4. Update the two links in the app (`AppLinks` in Weft/Views/SettingsView.swift) and in App Store Connect to the new address. The old github.io address redirects automatically, so nothing breaks in the meantime.
