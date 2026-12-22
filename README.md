# NEXORA Software Hub

Owner-controlled software distribution marketplace by MD RATUL.
Open `index.html` in a browser (or host the folder) to use it.

## What works now (local-first build)
- Public: Home, Explore, Categories, App Details, Latest, Popular, Recently
  Updated, Featured, Search (suggestions + ranked results), Favorites,
  Recently Viewed, About, Contact, Privacy, Terms, Disclaimer, DMCA,
  custom 404 and download-error pages.
- Dynamic catalog seeded with the owner's 12 apps (UCEP Plumbing is a DRAFT
  listing with download off — gift app, owner decides). Only published
  (or due-scheduled) apps are public.
- Admin (top-right "Admin"): dashboard with real local metrics, app
  create/edit/publish/unpublish/archive/delete, draft + scheduled publishing,
  category/tag management with reorder + enable/disable, media library,
  version history + publish new version + rollback, upload validation
  (extension allowlist, size limit, SHA-256, duplicate-hash warning,
  progress + cancel + retry message), screenshot uploads, review moderation,
  reports/contact inbox, analytics (clicks today/7/30 days, 14-day chart,
  by category, broken-link reports, local storage size), settings
  (branding, announcement, maintenance mode, reviews on/off, upload policy),
  admin profile + password change, login history + audit log,
  backup export / import JSON, sitemap generation.
- User: favorites, recently viewed, share/copy link, ratings via moderated
  reviews, report broken link / wrong info / DMCA, contact support.
- SEO: title/description/keywords, canonical, Open Graph, Twitter card,
  JSON-LD WebSite + SearchAction, robots.txt, sitemap.xml (published only),
  SEO slugs, per-app SEO title/description fields.
- PWA: manifest.webmanifest + sw.js (cache-first for same-origin GET,
  offline fallback). Service worker registers only over http(s).
- Dark navy/purple/blue/cyan theme + light mode toggle, mobile-first,
  bottom navigation on phones, keyboard focus states, semantic HTML.

## Admin login (IMPORTANT)
Default local password: `nexora123` — change it immediately in
Admin -> Settings. This is a DEMO GATE ONLY: anyone with the file can
read local data. It is NOT production security.

## Production: Firebase setup (required for real security + Google indexing)
1. Create a Firebase project (console.firebase.google.com).
2. Enable Authentication (Email/Password), create the owner account.
   Note the owner UID.
3. Create Cloud Firestore + Firebase Storage.
4. Paste the web config into `FIREBASE_CONFIG` at the top of the script
   in index.html. NEVER put service-account keys in client code.
5. Deploy `firestore.rules` and `storage.rules` from this folder,
   replacing `OWNER_UID_HERE` with the owner UID.
6. Migrate data: Admin -> Import/Export -> Export backup JSON, then import
   collections: applications, categories, application_versions,
   download_events, favorites, reviews, reports, website_settings,
   announcements, admin_logs, users.
7. Host on Firebase Hosting (or GitHub Pages) with your domain, submit
   sitemap.xml in Google Search Console.
8. Optional: Cloud Functions for privileged ops, App Check, billing alerts.
9. Test rules with the Firebase Emulator: anonymous users must be denied
   all writes/uploads; only the owner UID may write.

## Honest limits
- Download files are NOT bundled: owner attaches each release file URL
  (Firebase Storage / GitHub Releases) in the app editor. Until then the
  Download button records the click and shows the download-error page.
- AI Hub: verify the public copy contains NO private API keys before
  enabling its download.
- Analytics counts download CLICKS, not verified completed downloads.
- Storage/bandwidth are limited by the chosen hosting plan — never
  unlimited. Large files should be served from Storage/Releases, not
  proxied through an app server.
- Backups are real only after a tested restore.

## Files
- index.html — the whole app (single file)
- firestore.rules / storage.rules — owner-only production rules
- manifest.webmanifest, sw.js — PWA
- robots.txt, sitemap.xml — SEO (regenerate sitemap from Admin after hosting)
