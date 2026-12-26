MiniCut Studio — Installable App Package (PWA + Icon)
======================================================

Files inside this ZIP:
- index.html     (Poora MiniCut Studio video editor app)
- manifest.json  (App name, icon, fullscreen standalone settings)
- sw.js          (Service worker - app install + offline shell ke liye)
- icon-192.png   (Phone/Laptop app icon)
- icon-512.png   (High-res app icon / splash icon)

Phone / Laptop par ICON ke saath App kaise Install karein:
-----------------------------------------------------------
1. Is ZIP file ko extract (unzip) karein.
2. Netlify Drop (app.netlify.com/drop) ya GitHub Pages open karein.
3. Extracted folder (jisme index.html, manifest.json, sw.js aur icons hain)
   ko seedha drag-and-drop karke upload karein — aapko ek HTTPS link milega.
4. Us link ko apne phone ya laptop ke Chrome/Edge browser mein open karein:
   - Header mein "Install App" button aa jayega (ya menu ⋮ -> "Install app" / "Add to Home screen" dabao).
   - Phone/Laptop ki home screen par MiniCut Studio ka glowing icon ban jayega!

Direct Android .APK banana ho toh:
- Wahi HTTPS link PWABuilder (pwabuilder.com) par paste karke "Package for Stores -> Android" se .APK download kar sakte hain.
