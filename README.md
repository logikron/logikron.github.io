# logikron.com

The Logikron website. Plain HTML, no build step, hosted free on GitHub Pages from this repository.

| File | What it is |
|---|---|
| index.html | Home page |
| privacy.html | Privacy policy |
| 404.html | "Page not found" page (GitHub Pages serves it automatically) |
| favicon.ico, favicon.svg, apple-touch-icon.png, icon-192.png, icon-512.png, site.webmanifest | Browser and phone icons |
| og-image.png | Preview image shown when the link is shared on WhatsApp, LinkedIn and similar |
| robots.txt, sitemap.xml | For search engines |
| .nojekyll | Tells GitHub Pages to publish the files exactly as they are |
| CNAME | Added by GitHub when the custom domain logikron.com is set |

## How it is hosted

- Repository: `logikron/logikron.github.io`, branch `main`. Every commit to `main` goes live within a minute or two.
- Custom domain: **Settings → Pages → Custom domain → logikron.com**, with "Enforce HTTPS" ticked once the certificate is issued.

## DNS records at GoDaddy

Leave the Google Workspace mail records (MX, SPF, DKIM, google-site-verification) alone.

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | logikron.github.io |

Remove GoDaddy's parking / forwarding records for `@` and `www` first.

## Contact form

GitHub Pages cannot receive form posts, so the form builds an email instead: pressing
"Request a working session" opens the visitor's email app with a message to
info@logikron.com already filled in. To collect submissions without the visitor's
email app, connect a form service and change the submit handler at the bottom of index.html.

## Updating the site

Edit a file on GitHub (pencil icon) or upload a replacement (**Add file → Upload files**) and commit to `main`.

If you later add Google Analytics or any other tracking, change the "Cookies" section of privacy.html first.
