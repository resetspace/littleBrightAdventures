# LittleBright Adventures — GitHub Pages legal website

This is a **draft**, not final legal advice. It deliberately contains visible `[REPLACE BEFORE PUBLISH: ...]` markers. Do not publish publicly or submit the URLs to an app store until all markers and unverified statements are resolved and the documents have been reviewed for your jurisdictions and actual app configuration.

## Files

```
index.html                  # small homepage
privacy/index.html          # Privacy Policy -> /privacy/
terms/index.html            # Terms of Service -> /terms/
delete-account/index.html   # Account deletion request -> /delete-account/
styles.css                  # self-contained responsive design
.nojekyll                   # prevents Jekyll processing
README.md                   # this document
```

The pages are static. Only the Delete Account page uses JavaScript: a small inline script that prepares an email in the parent's own email app (no form data is sent to a server). When `styles.css` changes, increase the `?v=` number in the pages that link to it, so browsers don't pair a new page with an old cached stylesheet. To change the support address, update every occurrence in `delete-account/index.html`. No tracking scripts, cookies, external assets, or build tools are used by this website.

## Publishing steps — simplest route (no purchased domain)

1. Sign in to https://github.com and click **+** → **New repository**.
2. For the cleanest link, name the repository **YOUR_GITHUB_USERNAME.github.io** (replace with your actual username). Select **Public**, then create it. A project repository such as `littlebright-legal` also works, but adds the repository name to the URL.
3. Download and unzip the site bundle. Upload the **contents** of `littlebright-legal-site/` (not the parent folder) to your repository root via **Add file → Upload files**, then **Commit changes**.
4. In the repo, go to **Settings → Pages**.
5. Set **Source: Deploy from a branch**, **Branch: main**, **Folder: /(root)**; click **Save**.
6. Wait for GitHub to report the deployment, and follow the published-site URL from Settings → Pages. Test on a phone as well as desktop.
7. For a username repository, your links will be `https://YOUR_GITHUB_USERNAME.github.io/privacy/` and `/terms/`.
8. For a project repository named `littlebright-legal`, links will be `https://YOUR_GITHUB_USERNAME.github.io/littlebright-legal/privacy/` and `/littlebright-legal/terms/`.
9. Click both links and check that formatting and internal navigation work. The optional trailing slash is normal.

**Important:** GitHub Pages is public hosting. Do not upload your Flutter source code, keys, service credentials, or user/child data to the legal-site repository.

## Optional: your own domain

`https://yourdomain.com/privacy/` and `/terms/` work **only if you own and configure that domain**. `yourdomain.com` is merely an example.

1. Purchase or already own a domain through a registrar.
2. Go to your legal-site repo **Settings → Pages → Custom domain**, enter the domain you own, and save.
3. Configure the exact GitHub Pages DNS records at your domain registrar (see official GitHub docs linked below). For a `www` subdomain, a CNAME to `YOUR_GITHUB_USERNAME.github.io` is typical; for an apex domain, follow GitHub's A/AAAA/ALIAS instructions.
4. Wait for domain verification/DNS and HTTPS certificate provisioning. Enable **Enforce HTTPS** when available.
5. Test `https://YOUR_REAL_DOMAIN/privacy/` and `/terms/` in a private browser session.

Don't copy example DNS addresses without checking the current official docs.

## Before publishing — owner review checklist

- [ ] Confirm legal operator name, support/privacy email, required mailing address, effective date, governing law, and dispute language.
- [ ] Audit Flutter packages, native Android/iOS manifests, Supabase Auth/Storage, RevenueCat, app stores, logging, crash reporting, analytics, web views and device identifiers; align every privacy claim with actual behavior.
- [ ] Confirm what data is stored only locally versus uploaded, child age/birth data, consent, backup opt-in and account/child deletion mechanisms.
- [ ] Confirm launch countries, child privacy obligations, data transfers, retention periods, parental controls and family-plan limit.
- [ ] Confirm your subscription descriptions and auto-renewal/cancellation/refund statements against Apple/Google store products.
- [ ] Verify ownership/licenses for artwork and voice assets.
- [ ] Replace every `[REPLACE BEFORE PUBLISH: ...]` marker and remove the yellow draft notice in each legal document and the homepage.
- [ ] Review with a qualified legal professional for the jurisdictions where you intend to launch.
- [ ] Test public URLs, mobile readability, accessibility, and HTTP→HTTPS redirect.
- [ ] Add finalized HTTPS URLs to the **app Parent Centre**, **paywall**, **App Store Connect**, and **Google Play Console**.

## Official reference documentation

- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- https://developer.apple.com/app-store/review/guidelines/
- https://developer.apple.com/app-store/subscriptions/
- https://support.google.com/googleplay/android-developer/answer/9893335?hl=en
