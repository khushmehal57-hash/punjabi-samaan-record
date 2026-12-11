# Punjabi Samaan Record — Offline Android install

This is an offline-first installable web app (PWA), not a compiled APK.

## Install on Android
1. Upload the contents of this folder to an HTTPS website (for example, your own hosting).
2. Open that HTTPS address in Chrome on your Android phone.
3. Open Chrome menu (⋮) → **Install app** or **Add to Home screen**.
4. Open the installed app once while online. The service worker caches the app.
5. After that, the app can be used offline. Customer records are stored locally in that phone/browser.

## Features
- Punjabi customer name, phone, function and notes
- 19 standard inventory items, quantity and remaining quantity
- Save, reopen, edit and delete customer records
- Generate a PNG image and use Android's share sheet / WhatsApp
- Offline use after first successful load

## Important
- Records stay on this device. Clearing Chrome/site data or uninstalling may erase them.
- Use **Generate Image** or **Share** to keep/send a copy of important records.
- A true APK has not been compiled in this package. For a signed APK, open this project as a PWA in Android Studio/Bubblewrap or wrap it in a native Android WebView project.
