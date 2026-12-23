# PracticalZen iOS — Interface Replica

This is an iPhone-friendly Progressive Web App (PWA) based on the uploaded PracticalZen ZIP's README, settings.json, and profiles/Example.json.

## Included
- Shoot, Dribble, and Profiles tabs
- Ping target curve from the original README
- Example profile defaults: 90% meter target and -6.5 point manual offset
- Manual and ping-based timing displays
- Local shot-practice log and move planner
- Theme preferences, local storage, profile export
- Offline service worker and iPhone home-screen icon

## Important compatibility limits
This is an interface/practice replica, not a conversion of the Windows executable. It does not perform Windows screen scanning, Roblox overlays, live ping reading, license validation, keyboard/controller input injection, or automatic dribble playback. iOS PWAs cannot directly inspect or control another app's gameplay.

## Install on iPhone 14
1. Upload the entire `PracticalZen-iOS` folder to a static web host that serves HTTPS (for example, GitHub Pages).
2. Open the published HTTPS address in Safari on the iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch PracticalZen from the new Home Screen icon.

The PWA must be served from HTTPS (or localhost) for service-worker offline support. Opening index.html directly from Files will show the page but will not provide full PWA installation/offline behavior.

## Files
- index.html — app structure
- styles.css — responsive styling
- app.js — interface behavior and local settings
- manifest.webmanifest — PWA metadata
- sw.js — offline cache
- icons/ — home-screen icons
