# CrewDay

Award-style interactive web prototype for private, temporary birthday crews.

## Included
- `index.html` — self-contained SEO-ready landing page and interactive demo
- `manifest.webmanifest` — installable PWA manifest
- `icon.svg` — scalable app icon
- `robots.txt` — crawler policy
- `sitemap.xml` — single-origin sitemap

## Product decisions captured
- Temporary groups, not permanent communities
- Invite-link access only
- Many members supported
- Equal member permissions
- Birthday text drafts require approval before scheduling/sending
- Group archive after the celebration

## Launch notes
Replace `https://crewday.app/` in `index.html`, `robots.txt`, and `sitemap.xml` with the production domain before deployment. The demo uses localStorage only and does not send real messages.
