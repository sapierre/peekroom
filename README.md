# Peekroom

A one-time video room for two people. Camera only, no sound, no accounts.

Open the page, turn on your camera and send the link. The link works for one person and dies when either of you leaves.

- `index.html` is the whole site, served by GitHub Pages from the root of `main`. There is no build step.
- [PeerJS](https://peerjs.com) 1.5.5 is included in the page. Its free public server introduces the two browsers. The video then goes directly between them, or through a relay when a direct connection fails.
- It needs an https address, because browsers block the camera without one.
- Phones cache the page. When you change it, raise `VERSION` in `index.html` and put the same number in `version.txt`, so open phones load the new copy.
