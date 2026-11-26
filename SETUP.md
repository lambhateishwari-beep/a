# Golden Sip: fix for menu changes not saving (changes only)

## Files (only these are new/changed; do NOT touch anything else)
- `app.js`        -> REPLACE the existing app.js in your GitHub repo
- `api/menu.js`   -> NEW  (folder `api` + file)
- `api/auth.js`   -> NEW
- `api/health.js` -> NEW
- `api/_lib.js`   -> NEW
All other files (index.html, styles.css, images.js, menu-data.js, menu.json ...) stay exactly as they are.

## Step 1: put the files in GitHub (repo root, same place as index.html)
Unzip this package on your computer first.
- app.js: open app.js in GitHub -> pencil icon -> select all, paste the new app.js -> Commit.
- api files: Add file -> Create new file -> in the name box type  api/menu.js  (typing the "/" makes the folder),
  paste the content of menu.js -> Commit. Repeat for api/auth.js, api/health.js, api/_lib.js.
  (Or Add file -> Upload files and drag the whole `api` folder.)
Check: your repo file list must now show an `api` folder next to index.html.

## Step 2: database (free) in Vercel
Your project -> Storage -> Marketplace -> Upstash Redis (free) -> Connect to this project.

## Step 3: one setting in Vercel
Settings -> Environment Variables -> add  SESSION_SECRET = any long random text -> Save.

## Step 4: Redeploy
Deployments -> latest -> three dots -> Redeploy. (Settings only apply after a redeploy.)

## Step 5: check
1. Open  your-site.vercel.app/api/health   -> it must show {"db":true}
2. Open  your-site.vercel.app/#owner, sign in with your SAME email/phone + password.
   Under the heading you will see a bar: green = live saving works, red = it tells you what is missing.
3. Change a price / add a dish / add or delete a category (bin icon, tap twice) -> open the site on your phone:
   the change is there.

## Notes
- Same password and login as before. Nothing else on the website changes.
- Until the first save, the site keeps showing menu.json as before.
- Use the vercel.app address. GitHub Pages cannot run the api folder.
