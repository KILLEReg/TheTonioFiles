# The Tonio Files

A static site (plain HTML, CSS and JS). No build step.

## Put it on GitHub
1. Create a new repository on GitHub. Make it **Private**.
2. Click "Add file" > "Upload files" and drag in the **contents** of this folder: `index.html`, `vercel.json`, `robots.txt` and the `assets` folder. Commit.
   (Updating later? Upload the new files the same way and choose to replace the old ones. Delete the old `assets` folder first if you want to clear out old files.)

## Connect it to Vercel
1. On vercel.com click "Add New" > "Project" and import the GitHub repository.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.
3. Every time you push to GitHub, Vercel redeploys automatically.

## Passwords
The passwords are NOT written in the code. Only hashes are stored, and the whole secret room (its text, pictures and audio) is encrypted with the secret room password. To change a password, send it to Claude and ask for a rebuilt zip.

## Bait passwords
The old passwords are left in the page code on purpose as bait. Anyone who types them gets a fake chat from KILLER_EG ("hi", "oh you got the password wow", "oppsie that's not the password you were supposed to find"), then the horror screen, and then the page refreshes. The real secret room password is not in the code.

## Things you can change in `index.html`
- Unlock time: search for `UNLOCK_AT` and set a UTC time, for example `2026-12-14T18:00:00Z`.
- Tab icon: replace `assets/img/favicon.png`.
- Test it: add `#preview` to the end of the link. The countdown becomes 8 seconds, the 3-tries lock and hints reset, and the hacking puzzle gets a skip button.
