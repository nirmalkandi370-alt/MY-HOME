# NovaHome Smart Home – GitHub APK build

This project wraps the dashboard in an Android app using Capacitor. GitHub Actions builds a **debug APK for testing**, not a Play Store-signed release.

## Upload to GitHub
1. Create a new GitHub repository, e.g. `NovaHome-Smart-Home`.
2. Upload all files and folders in this project. Keep `.github/workflows/build-apk.yml`.
3. Commit to the `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build NovaHome Android APK** and press **Run workflow** (or wait for the push-triggered build).
6. When it succeeds, open the workflow run and download the `NovaHome-debug-apk` artifact.
7. Unzip it and install `app-debug.apk` on your Android phone. Allow installation from that source if Android asks.

## ESP32 requirements
- Firmware must provide `/ping` and `/set?d=DEVICE&s=0|1` HTTP endpoints.
- Phone and ESP32 must be on the same Wi-Fi network.
- The dashboard's BLE button is a placeholder in this APK build: Android WebView does not reliably expose Web Bluetooth. Use Wi-Fi, or integrate a native Capacitor BLE plugin for Bluetooth.
- HTTP local-network requests may require Android network security configuration depending on device/WebView. Do not expose the ESP32 control endpoint to the public internet.
- This workflow creates a debug APK. A signed release APK/AAB requires signing configuration.

## Local build (optional)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
