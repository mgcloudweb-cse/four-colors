# Four Colors

A free, single-file card game for the browser. Play against 1 bot, 3 bots, or online with 1 to 6 friends.

## Put it online with GitHub Pages
1. Create a new public repository on GitHub (for example `four-colors`).
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick branch `main` and folder `/ (root)`, then save.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/four-colors/`.

## Online play
Online rooms use PeerJS (peer-to-peer WebRTC), so no server of your own is needed. The host creates a room and shares the 5-letter code. Friends open the same page and join with the code. The host must keep their tab open. Some strict networks block peer-to-peer connections; if joining fails, try another network.

## Note
The card art is generic and uses no official UNO logo or artwork.
