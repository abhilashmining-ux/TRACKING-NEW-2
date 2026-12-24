# Tipper Route Recorder — Android APK Project

Ready-to-compile Capacitor Android project combining **Route Recorder** GPS features with **Tipper No.**, **Contractor tags (`KKR`, `SLE`, `MKT`, `SSC`, `SSSC`, `VRL`, `EV`)**, **idle-time detection & reason tagging**, **route replay**, and **CSV / GPX / KML / JSON exports**.

## Fastest Way to Build Your APK (GitHub Actions — Same as Earlier)
1. Create a new repository on GitHub (e.g., `tipper-route-recorder`).
2. Upload `package.json`, `capacitor.config.json`, and the `www/` folder (`index.html`, `manifest.json`, `sw.js`, and 3 icon PNGs).
3. Create `.github/workflows/build-apk.yml` and paste the contents from this zip's `.github/workflows/build-apk.yml`.
4. Open the **Actions** tab, wait ~2–3 minutes for **Build Tipper Route Recorder APK** to turn green.
5. Download **Tipper-Route-Recorder-APK** from **Artifacts**, unzip it, and install `app-debug.apk`.
