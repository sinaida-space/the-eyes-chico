# the eyes, chico

An interactive web installation by [Sinaida](https://sinaida.eu) · [@theswansarenotwhattheyseem](https://www.instagram.com/theswansarenotwhattheyseem/)
LIVE VERSION https://the-eyes-chico.sinaida.eu/

A field of eyes, a field of poppies, a glowing figure you steer through it.
Fifty of the flowers hold questions you can only answer in your own head —
inspired by Arthur Aron's 36 questions, rewritten for an audience of one.

## Run

Static site, no build step. Serve the folder with any web server:

```
python3 -m http.server 4791
```

Open http://localhost:4791. Deployable as-is to GitHub Pages.

## Stack

- Three.js (vendored in `/vendor`) — instanced eyeball/poppy field, GPU-particle avatar
- Raymarched log-polar fBm nebula sky, rendered to a low-res target
- Single-pass VHS/RGB-delay/glitch post-processing
- MediaPipe Hands (lazy-loaded from `vendor/`, opt-in) — palm steer / fist dive / pinch pick
- Web Audio generative drone + vinyl crackle, no audio files
- Adaptive quality tiers (`?tier=0|1|2` to force) with a runtime FPS governor
- No analytics, no cookies; localStorage only, behind consent

© Sinaida Krivchenko. Artwork and text all rights reserved.

## License

Code: Apache 2.0, see [LICENSE](LICENSE).
Artwork, video and text: all rights reserved. The painting is by Alisa Feer
and is not licensed by this repository; see [LICENSE-ARTWORK](LICENSE-ARTWORK).
Third-party code: [THIRD-PARTY.md](THIRD-PARTY.md).

© 2026 Sinaida Krivchenko · [sinaida.eu](https://sinaida.eu)

This repo is a production mirror.

I develop in a private repo and publish releases here. Issues and ideas are welcome: I read them and carry them over. Pull requests stay open as suggestions; I carry good changes over by hand and then close the PR.

<!-- Je suis le spectre d'une rose que tu portais hier au bal. Théophile Gautier, 1837 -->
