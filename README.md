# Prize Claw

A randomized prize claw machine that runs in any browser and installs as a PWA. No build step, no dependencies.

## Deploy on GitHub Pages
1. Create a new repository on GitHub (for example `prize-claw`).
2. Upload every file in this folder, or from this folder run:
   ```
   git init && git add . && git commit -m "Prize Claw"
   git branch -M main
   git remote add origin https://github.com/<you>/prize-claw.git
   git push -u origin main
   ```
3. In the repository go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After about a minute the game is live at `https://<you>.github.io/prize-claw/`.
5. Install it: Android Chrome → menu → *Install app*. iOS Safari → Share → *Add to Home Screen*. Desktop Chrome/Edge → install icon in the address bar.

When you change files, bump `C='claw-v1'` in `sw.js` so installed copies refresh.

## How fairness works
Every turn the prizes get random sizes and random positions (`crypto.getRandomValues`), and all of them are covered with the sponsor's image so nobody can see which is which. The claw starts at a random spot. The player aims with LEFT/RIGHT, and the claw drops straight down with no auto-aim: it takes the prize it physically lands on, or misses if it lands on nothing. The prize is revealed only after it lands in the prize area, then recorded in history. Nothing is predetermined. The blower re-randomizes sizes and positions.

Players are drawn with the same RNG, and each player can win only once per session (misses don't count). When everyone has won, use Reset history to start a new session. Settings, images and history are stored in the browser's localStorage.
