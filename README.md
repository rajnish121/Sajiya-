# Sajiya — Portfolio Website

A single-page portfolio with a live 3D scene (an icy sea with real waves, ice crystals, snow and a scroll-driven camera), inspired by igloo.inc. Plain HTML, CSS and JavaScript, no build step. The 3D engine (three.js) is bundled in `assets/vendor/`, so the site does not depend on outside servers.

## Photo
Your photo is in `assets/photo.jpg` (portrait) and `assets/avatar.jpg` (small round avatar).
To change it, replace those two files and keep the same names.

## Add your reels
Put up to 10 vertical (9:16) MP4 videos in **`assets/reels/`** named
`reel-1.mp4`, `reel-2.mp4` … `reel-10.mp4`.
Keep each under ~8 MB so the page stays fast. Reels without a video show an animated cover.

## Edit your details
Open `index.html` and find the `CONFIG` block near the bottom (search for "EDIT YOUR DETAILS HERE"):
- `linkedin`: paste your LinkedIn profile URL to show a LinkedIn button
- `ads`: add your Meta ads results (for example `roas: "3.2x"`, `cpl: "₹85"`, `ctr: "2.4%"`)
- `reels`: change reel titles, tags and colours

## Deploy on Netlify
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page
3. Your site is live. Rename it under Site settings → Change site name.

Or push the folder to a GitHub repo and connect it in Netlify (no build command, publish directory `/`).
