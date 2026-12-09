# LVR Health

A static web app (no server or build step needed). It installs on a phone as an app (PWA).

## Files
- index.html - the whole app
- manifest.webmanifest, sw.js, icons/ - make it installable and work offline

## Deploy (pick one)
1. Netlify: go to app.netlify.com/drop and drag this folder in.
2. Vercel: run `npx vercel` inside this folder.
3. GitHub Pages: upload the files to a repo, then Settings > Pages > deploy from the main branch.
4. Firebase Hosting: `firebase init hosting` (public folder = this folder), then `firebase deploy`.

The site must be served over HTTPS (all of the above do this) for the install option and offline mode to work.

## Install on phone
- Android Chrome: menu > Install app
- iPhone Safari: Share > Add to Home Screen

## Notes
- Files, medications, photos and theme are saved in the browser on that device (localStorage). They are not synced between devices.
- Turn it into a store app later with Capacitor (`npx cap init`), pointing the web directory to this folder.
