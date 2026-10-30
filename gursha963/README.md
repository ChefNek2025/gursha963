# Gursha 9·6·3 — launch guide

Web app for **gursha963bites.com**. People open the site and tap "Add to Home Screen" to install it. It works offline. Firebase handles stories, photos and backup.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | App name, icon and colors for "Add to Home Screen" |
| `sw.js` | Offline support and automatic updates |
| `icons/` | Home screen icons and the link preview image |
| `vercel.json` | Vercel settings (caching and security headers) |
| `firestore.rules` | Database rules: who can read and write stories |
| `storage.rules` | Rules for story photos and videos |

## 1. Buy the domain

Buy **gursha963bites.com** from Vercel (Domains → Buy) or any registrar, such as Namecheap or Cloudflare. Buying it on Vercel makes step 5 automatic.

## 2. Create the Firebase project

1. Go to console.firebase.google.com → **Add project** → name it `Gursha`.
2. **Build → Authentication → Get started.** Turn on **Anonymous** and **Google**.
3. **Authentication → Settings → Authorized domains.** Add `gursha963bites.com` and `www.gursha963bites.com`.
4. **Build → Firestore Database → Create database** (production mode). Open the **Rules** tab, paste in `firestore.rules` (your email is already in it), and click **Publish**.
5. **Build → Storage → Get started.** Firebase asks you to switch to the Blaze (pay-as-you-go) plan to turn on Storage. It still includes a free amount each month. Open the **Rules** tab, paste in `storage.rules` (your email is already in it), and click **Publish**.
6. **Project settings (gear) → Your apps → Web (</>)**. Register an app named `Gursha web` and copy the `firebaseConfig` values.

## 3. Fill in the settings in index.html

Near the top of the main script, under **CHEF NEK SETTINGS**:

- `FIREBASE_CONFIG`: paste your values from step 2.6.
- `ADMIN_EMAIL`: the Google account that approves stories. It must match the email in both rules files.
- `LINKS`: YouTube and TikTok are already set to @chefnek19 and @ingrediology19.
- `FOLLOW_REQUIRED`: `true` for the web app. Set it to `false` before any app store submission.

Until `FIREBASE_CONFIG` is filled in, the app still works fully on each phone. Only stories, photo uploads and backup stay off.

## 4. Push to GitHub (PowerShell)

```powershell
cd C:\Users\hailu\Desktop\gursha963
git init
git add .
git commit -m "Gursha 963 launch"
git branch -M main
git remote add origin https://github.com/ChefNek2025/gursha963.git
git push -u origin main
```

Create the empty `gursha963` repository on GitHub first.

## 5. Deploy on Vercel and connect the domain

1. vercel.com → **Add New → Project** → import `gursha963`. No build settings are needed. It's a static site.
2. **Project → Settings → Domains** → add `gursha963bites.com` and `www.gursha963bites.com`.
3. If you bought the domain somewhere else, add the DNS records Vercel shows you at your registrar.

## 6. Test on your phone

- **iPhone (Safari):** open gursha963bites.com → Share → **Add to Home Screen**.
- **Android (Chrome):** open gursha963bites.com → tap **Install** in the banner at the top, or use the menu → **Install app**.
- Sign in with Google on the Plan tab using your admin email. The **review stories** box then appears on the Stories tab.

## Updating the app later

Edit `index.html`, then commit and push. Vercel redeploys in about a minute. When you change `sw.js`, also change `VERSION` (for example `gursha-v2`) so phones pick up the update right away.
