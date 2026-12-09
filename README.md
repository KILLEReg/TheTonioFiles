# The Tonio Files

A static site (plain HTML, CSS and JS). No build step.

## Put it on GitHub
1. Create a new repository on GitHub. Make it **Private** (the passwords and pictures are visible to anyone who can read the code).
2. Click "Add file" > "Upload files" and drag in the **contents** of this folder: `index.html`, `vercel.json`, `robots.txt` and the `assets` folder. Commit.
   (Updating later? Upload the new files the same way and choose to replace the old ones.)

## Connect it to Vercel
1. On vercel.com click "Add New" > "Project" and import the GitHub repository.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.
3. Every time you push to GitHub, Vercel redeploys automatically.

## Things you can change (all in `index.html`)
- Unlock time: search for `UNLOCK_AT` and set a UTC time, for example `2026-12-14T18:00:00Z`.
- Secret mission passwords: `PWS=[...]`. Early unlock password (click "unknown" on the lock page): `KEYPW`.
- Tab icon: replace `assets/img/favicon.png`.
- Test it: add `#preview` to the end of the link. The countdown becomes 8 seconds, the 3-tries lock and hints reset, and the hacking puzzle gets a skip button.
