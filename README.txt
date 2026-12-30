NEXUS Science Hub — Installable Teacher App (PWA)
=================================================

FILES INCLUDED:
- index.html      (Attendance Portal + Install App button)
- manifest.json   (App name, colors & icons)
- sw.js           (Offline shell caching; never caches stale Sheet data)
- icon-192.png    (Phone home-screen icon)
- icon-512.png    (Splash / high-res icon)

HOW TO PUBLISH FOR FREE (2 MINUTES):
1. Open index.html in Notepad/VS Code (optional) and paste your deployed
   Google Apps Script /exec URL into:
     const DEFAULT_CLOUD_API_URL = '';
   (Skip this if you prefer sharing the ?api=... link from Admin -> Cloud Setup.)
2. Go to https://app.netlify.com/drop (free, no credit card).
3. Drag & drop this entire folder onto Netlify Drop.
4. Share the generated https://...netlify.app link with your teachers!

HOW TEACHERS INSTALL IT ON THEIR PHONES:
- Android (Chrome): Open the link -> tap "Install App" in the top bar
  (or Chrome menu -> Add to Home screen / Install app).
- iPhone (Safari): Open the link -> tap Share -> "Add to Home Screen".

DEFAULT DEMO PINS:
- Teacher PIN: 1234
- Admin PIN:   2026
