# Hasheem Suppliers - Document Generator (PWA)

Quotations, receipts and delivery notes with PDF export. Works offline, installs like an app.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (libraries and logo are built in) |
| `manifest.json` | PWA details PWABuilder reads (name, colours, icons) |
| `service-worker.js` | Makes the app work offline |
| `icons/` | 192, 512, maskable-512, 1024 (App Store), 180 (iPhone), favicon |
| `assets/` | Original logo and a rounded version |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## 1. Put it on GitHub Pages (free HTTPS link)
1. Create a new **public** repository on GitHub, e.g. `hasheem-suppliers`.
2. Upload everything in this folder to the repository root (keep the `icons` and `assets` folders and the `.nojekyll` file).
3. Repository **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`, then Save.
4. After about a minute the app is live at `https://YOUR-USERNAME.github.io/hasheem-suppliers/`. Open it once and check it loads.

## 2. Build the iOS app with PWABuilder
1. Go to https://www.pwabuilder.com and paste your GitHub Pages link.
2. It should show the manifest and service worker as found. Fix anything it flags.
3. Choose **Package for stores > iOS** and download the Xcode project.
4. On a Mac, open the project in Xcode, sign in with your Apple Developer account, and run it on a device or upload it to TestFlight / the App Store.

You need an Apple Developer account (paid, yearly) and a Mac with Xcode to publish an iOS app.

## Install without the App Store
Open the GitHub Pages link in Safari on the iPhone, tap **Share > Add to Home Screen**.

## Updating the app
After changing any file, open `service-worker.js` and change `CACHE_VERSION` (for example `hasheem-v2`) so phones pick up the new version.
