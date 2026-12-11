# Dor Jung — online kite fighting

Upload these 4 files to GitHub and deploy on Vercel (same as your portfolio). Without Firebase it runs offline with bots.

## Turn on online play for everyone (free, ~10 minutes)
1. Go to https://console.firebase.google.com → Add project (any name; Analytics off).
2. Build → Authentication → Get started → Sign-in method → enable **Anonymous**.
3. Build → Realtime Database → Create database → pick a region → start in locked mode.
4. Realtime Database → **Rules** tab → paste the contents of `database.rules.json` → Publish.
5. Project settings (gear) → Your apps → Web (`</>`) → register app → copy the `firebaseConfig` values.
6. Paste them into `config.js` (see the example inside), commit, and Vercel redeploys.
7. Authentication → Settings → Authorized domains → add your Vercel domain (e.g. dorjung.vercel.app).

Play online = public sky (max 10 per sky). Create room = 6-letter code + share link + WhatsApp button.
Free Spark plan: 100 simultaneous connections and 10 GB/month — enough to launch; upgrade to Blaze if it grows.
