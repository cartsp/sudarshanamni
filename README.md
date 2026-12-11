# Sudarshanam Hindu Samajam — static copy

A like-for-like copy of <https://www.sudarshanamni.com/>, taken on 2026-12-11 and
served from GitHub Pages. The first commit holds the pages exactly as crawled.
Every change after that is listed below.

## Changes from the original

| Change | Why |
| --- | --- |
| Each page gets `<meta http-equiv="Content-Security-Policy" content="upgrade-insecure-requests">` | The original host sends this as an HTTP header. Without it, the `http://` embeds (Google Fonts, QuickGallery, Albumizr, Facebook, Maps) are blocked as mixed content on HTTPS. |
| Absolute `http://www.sudarshanamni.com/...` links now point to the local files (`images/...`, `index.html`) | The copy doesn't depend on the old host. |
| `Registration/signup.php` removed | No visible link goes to it (the original's broken `<!––` comment leaves only the plain text "Register"), and the live page only shows a database error. |
| `.nojekyll` added | GitHub Pages serves the files as they are. |

These broken bits are kept on purpose, to match the original:

- Missing icon fonts and images (Glyphicons, flexslider-icon, fancybox sprites)
- The hidden contact-form Submit button
- The `#googleMap` script that has no map element to draw in

## Moving to Cloudflare Pages

Deploy this directory as it is (no build step). You can then send the CSP from a
`_headers` file instead (`/*` → `Content-Security-Policy: upgrade-insecure-requests`).
The contact form can be wired to a Pages Function once its Submit button is re-enabled.
