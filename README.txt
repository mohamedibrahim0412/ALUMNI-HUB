AASTMT Alumni Hub — PWA starter package

WHAT THIS IS
- A mobile-first installable web-app version of the existing 8-service Hub home screen.
- Includes a web app manifest and service worker.
- Android/Chrome: native Install prompt when hosted correctly.
- iPhone/iPad: Safari > Share > Add to Home Screen.

IMPORTANT LIMITATIONS
1. This is a PWA-ready front-end package, not yet published or connected to a hosting provider.
2. The original Google Apps Script /exec URL remains a separate existing deployment. This package does not change it.
3. The eight service cards still have placeholder destinations in the supplied starter source. Replace them with confirmed official URLs before launch.
4. The official Academy/Alumni logo was not present in the supplied starter ZIP. The included AA icon is a temporary placeholder and must be replaced with the exact approved logo before public release.
5. PWA installation requires HTTPS hosting. A service worker cannot be installed from the Apps Script iframe/sandbox alone. Host these files on a suitable HTTPS static host, then connect service endpoints as required.

FILES
- index.html
- manifest.webmanifest
- service-worker.js
- icons/app-icon-192.png, app-icon-512.png, apple-touch-icon.png
