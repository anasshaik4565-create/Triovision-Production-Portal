# Triovision Production Portal for Android

This Android app opens the Triovision Production Register Portal in a WebView. The portal and department registers continue to run as Apps Script web apps and save data to their existing Google Sheets. An internet connection is required.

## Portal URL

The project is preconfigured with the existing Production Registers portal `/exec` URL. If that deployment changes later, set a GitHub Actions repository variable named `PRODUCTION_PORTAL_URL` under **Settings → Secrets and variables → Actions → Variables** to override it.

## Build the APK on GitHub

1. Create a GitHub repository and upload all files and folders from this project to its root.
2. Open **Actions**, enable Actions if prompted, and run **Build Triovision Production Portal APK**. A push to `main` also starts a build.
3. Open the successful run and download the `triovision-production-portal-apk` artifact. It contains `app-debug.apk`.
4. Transfer the APK to an Android phone and install it. Android may ask you to allow installation from that download source.

## Apps Script access

The wrapper does not bypass Apps Script access settings. Configure the web app deployment so the intended users can open it. If Google sign-in is required, test that flow on the device; Google may restrict sign-in inside embedded WebViews. For a straightforward shop-floor deployment, an organization-approved access policy that works in the device's browser is needed.

## Project configuration

- Application name: Triovision Production Portal
- Package ID: `com.triovision.productionportal`
- Android minimum: API 23
- APK type: debug-signed APK for internal installation
- Launcher icon: Triovision three-gear logo
- Android back navigation returns through the open register pages to the portal home page.
- GitHub workflow: `.github/workflows/build-apk.yml`

The debug APK is suitable for internal testing. Publishing on Google Play requires a separately signed release build and Play Console setup.
