# Full Day

A tiny journal app: log at least one thing in each category every day. Each category is a stage lamp, and when all of them are lit you've had a full day.

This folder is the whole app. It's a Progressive Web App (PWA): a web page that installs onto your home screen, opens full screen with its own icon, and works offline. You don't need an app store, a developer account or a build step.

## Put it on your phone (about 10 minutes, free)

1. **Host the folder.** The easiest option is GitHub Pages:
   - Create a new repository on GitHub, e.g. `full-day`.
   - Upload everything in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, and the `icons` folder) to the repository root.
   - Go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, then save.
   - After a minute your app is live at `https://<your-username>.github.io/full-day/`.
   - Netlify, Cloudflare Pages or Vercel work just as well. Any static host is fine as long as it serves over HTTPS.
2. **Install it.**
   - **iPhone:** open the link in Safari, tap **Share → Add to Home Screen**, keep **Open as Web App** switched on, then tap **Add**.
   - **Android:** open the link in Chrome, tap the **⋮** menu, then **Install app** (or **Add to Home screen**).
3. Open it from the new icon. From then on it works with no signal.

## Where your data lives

- **The installed app** saves entries on the phone itself (in the browser's storage for that app). Nothing is sent anywhere, and the GitHub repo only holds the code, never your entries.
- On iPhone, the home-screen app has its own storage, separate from Safari. Deleting the app erases its data, so use **Setup → Save backup file** now and then.
- **The claude.ai version** saves to your Claude account and stays in sync on any device where you open it.
- **To move entries between them:** in one, go to Setup and choose **Save backup file** or **Copy backup**. In the other, choose **Restore from file** or **Paste a backup instead**. Restoring merges entries and never deletes anything.

## Changing the app later

- Edit `index.html` and upload it again. Then change the `VERSION` line at the top of `sw.js` (e.g. `fullday-v2`) and upload that too, so installed copies fetch the new version. Close and reopen the app once to pick it up.
- You can add, rename, reorder, recolour or hide categories in the app's **Setup** tab without touching code.

## If you ever want a "real" App Store-style app

You don't need one for this, but here's the path if you do: rebuild it in React Native with Expo, or wrap this same page with Capacitor. You can install it on your own iPhone for free from Xcode on a Mac, but free builds expire after 7 days. For a build that lasts, or for TestFlight or the App Store, you'll need the Apple Developer Program ($99/year). On Android, you can install a build directly with no fee.
