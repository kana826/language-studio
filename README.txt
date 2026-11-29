Language Studio PWA prototype (v5.2 based)

Files:
- index.html: study app
- manifest.webmanifest: home-screen app metadata
- sw.js: basic offline cache
- icons/: PWA icons

To install on iPhone, this must be hosted on an HTTPS website. Once hosted, open the URL in Safari and use Share > Add to Home Screen.

The vocabulary and study data still use browser localStorage in this prototype. Cloud sync between PC and iPhone is not yet enabled. Export JSON from your current legacy version before migration, and import the JSON into this hosted copy after deployment. Do not assume localStorage automatically moves between versions or devices.
