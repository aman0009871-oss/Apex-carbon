# APEX CARBON — Ready-to-Host Static Website

This folder contains everything needed to deploy **APEX CARBON** as a live website with zero backend setup.

## Files Included
- `index.html` — Complete self-contained 3D game (all UI icons embedded)
- `manifest.json` — Fullscreen landscape mobile web app manifest

## 1-Minute Free Hosting Options
1. **Netlify Drop (Easiest):** Go to https://app.netlify.com/drop and drag-and-drop this extracted folder. You get a live HTTPS link instantly.
2. **GitHub Pages:** Create a new GitHub repo, upload `index.html` and `manifest.json` to the root, then go to **Settings → Pages → Deploy from branch (main / root)**.
3. **Vercel / Cloudflare Pages:** Upload the folder or connect your GitHub repo as a static site (no build command needed).

## Next Step: Serverless Multiplayer
Firebase Realtime Database (`apex-carbon`, Asia-Southeast1) is already pre-configured inside `index.html`! Players can tap **ONLINE** directly to Create Room, Join by Room Code, or Auto-Join Public Lobby.

## 3D Car Models
- **My Car (CC0)**: `free_ai_based_conceptcar_050_public_domain_cc0.glb` (Public Domain CC0, optimized & embedded directly inside `index.html`).
- **Sci-Fi X7 (Unlockable after Level 5)**: *FREE Sci-Fi Vehicle 007 - public domain (CC0)* by [Unity Fan (unityfan777)](https://sketchfab.com/unityfan777) (CC0 / CC-BY 4.0).
