# Mechanix

A free 3D sandbox: build any vehicle block by block (cars, trucks, bikes, tanks, helis, planes, jets, boats, subs, hovercraft, rockets, spacecraft, mechs), drive/fly/sail it, crash it, blow it up. Peer-to-peer multiplayer (2-8) with voice chat. Everything unlocked.

Single file: `index.html` (no build step, no server).

## Put it on GitHub Pages
1. Create a repo, add `index.html` (and the empty `.nojekyll`) to the root.
2. Repo Settings -> Pages -> Deploy from branch -> `main` / root.
3. Open `https://<you>.github.io/<repo>/`.

## Multiplayer + voice
- Multiplayer -> Create Room -> send the 5-letter code or the invite link (`...#join=CODE`).
- Voice chat: mic button in the "Online" list (or key `K`). Tap a player to mute them.
- Uses WebRTC through the free PeerJS cloud + public STUN/TURN. It loads PeerJS from jsDelivr on first use. To self-host, put `peerjs.min.js` (v1.5.x) next to `index.html`.
- Override ICE servers with `window.MX_ICE = [{urls:'turn:...',username:'..',credential:'..'}]` before the game script.
- Workshop builds are saved on your device (share builds with build codes).

## Controls
WASD/arrows drive, X enter/exit, Space jump/brake, V camera, B builder, K mic, T chat, R hold = respawn. Touch: on-screen sticks and buttons (Settings -> Interface size).
