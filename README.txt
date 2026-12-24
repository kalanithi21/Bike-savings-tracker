N160 SS Brooklyn Black Savings Tracker — Android installable web app

PACKAGE CONTENTS
- index.html: savings tracker
- manifest.webmanifest: install/app identity and icons
- sw.js: offline app-shell cache
- icons/: home-screen icons

IMPORTANT
This is an installable Progressive Web App (PWA), not an APK. Android Chrome requires the app to be served from a secure HTTPS website (or localhost) before it can be installed. Opening index.html directly from Downloads will run the tracker as a webpage but will NOT enable PWA installation/offline service-worker features.

INSTALL ON ANDROID
1. Publish the contents of this folder to an HTTPS static host. Keep index.html, manifest.webmanifest, sw.js, and the icons folder together at the site root.
2. Open that HTTPS site in Google Chrome on your Android phone.
3. Open Chrome's ⋮ menu and choose "Install app" or "Add to Home screen".
4. Confirm. The N160 Savings icon will appear on your home screen and open in app-style full screen.
5. Open the app once while online; the app shell will then be available offline.

DATA
Deposits and goal use browser localStorage. They remain on that browser/device and are not synced between devices. Avoid clearing Chrome site data if you want to keep your savings history. Bike photos are stored locally by the tracker where browser storage allows.

For updates, publish the new files to the same HTTPS location and reload the installed app while online.
