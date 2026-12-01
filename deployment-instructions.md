# Deployment instructions — resumable checkpoint

This is a static, dependency-free web app. It is still a checkpoint, not the V1.0 release.

1. Extract the app files (index.html, questions.js, manifest.json, sw.js, icon.png, icon512.png) to a GitHub repository root or Pages-served subdirectory.
2. Enable GitHub Pages for the intended branch and folder in repository Settings → Pages.
3. Open the published HTTPS URL. Progress is stored locally under ph-pilot; no backend or subscription is needed.
4. Use Export backup before clearing storage or changing browser/device. Use Import backup to restore the JSON file.
5. For offline use, visit online once and allow the service worker to install, then reopen the same URL while offline. The service worker cache identifier and question-data query were advanced to v1001 for this checkpoint.
6. When publishing a later build, advance the service-worker cache name and the questions.js query together.

A real browser/GitHub Pages/offline check has not been completed. The local testing environment has no working Chromium binary; see the QA report.
