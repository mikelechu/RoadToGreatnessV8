ROAD TO GREATNESS — V12 PURPLE NEON
====================================

Files
-----
index.html       Main application
manifest.json    Installable PWA metadata
sw.js            Service worker (cache v12)
icon.png         New purple app icon (512 x 512)

Publish on GitHub Pages
-----------------------
1. Back up your existing app data from Account / Settings before updating.
2. Replace the files in the ROOT of your existing GitHub repository with these files.
3. Commit the changes to the main branch.
4. Wait for GitHub Pages to finish deploying.
5. Open the same GitHub Pages URL and refresh. If an old screen remains cached,
   close the installed PWA completely and reopen it; the service worker cache has
   been versioned to rtg-v12-purple.

Notes
-----
- This is still a client-side PWA. User data is stored in the browser's local storage
  on the device; it is not synchronised to a server or across devices.
- The profile wizard allows age and weight to be skipped. Until supplied, calculations
  use estimates and the app shows a reminder to complete the profile.
- Exercise, nutrition and weight calculations are estimates, not medical advice.
- Map and GPS support still depend on browser location permission, HTTPS and the
  configured OpenStreetMap tile service availability.
- Chat synchronisation and commercial subscriptions require a separate backend,
  account system, privacy/security design and payment integration.
