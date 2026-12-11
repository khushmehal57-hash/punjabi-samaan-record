Punjabi Samaan Record – Improved Offline PWA

Files:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg

Features:
1. Clean Punjabi interface and Gurmukhi labels.
2. Search records by customer name or phone.
3. Date automatically filled; can be changed.
4. Edit and delete saved records.
5. JSON backup and restore.
6. Create PNG record image.
7. PDF: open a saved record and choose PDF / Print, then use Android/Chrome "Save as PDF".

Install/update:
1. Extract this ZIP.
2. Upload/replace all four files in the ROOT of the same GitHub Pages repository.
3. Commit changes and wait for GitHub Pages to publish.
4. On Android, open the same Pages URL in Chrome, refresh. If the old version remains, close the app, open Chrome site settings for the Pages site and clear cache/site data only after exporting a backup; then reload and install/add to Home screen again if needed.
5. After one successful online load, the app shell works offline.

IMPORTANT:
- Records are stored locally in this browser/app installation. Export JSON backup regularly.
- PNG uses the device's browser font shaping. Gurmukhi rendering can vary by Android/browser font support.
- PDF action uses the browser print dialog; choose "Save as PDF".
- Do not delete old records or clear app data without a backup.
