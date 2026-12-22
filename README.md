# SKIP

Skip a stone across a mountain lake at golden hour.

**[Play it →](https://bigal1486.github.io/skip/)**

[![A slate leaving the water at golden hour](preview.jpg)](https://bigal1486.github.io/skip/)

Drag down to pull back, then flick up to throw. A longer pull flattens the stone, sideways aims it, and a curved flick adds spin. Your best throw is saved in your browser.

| Key | |
|---|---|
| `H` | Hide the counter, for recording |
| `M` | Sound on or off |

## One file

The whole game is [`index.html`](index.html). There is no game engine, no library, no image and no audio file: the lake, the light, the stone and every sound are made by the code while you play.

- **Water:** a wave simulation runs on the graphics card, so rings spread, cross and bounce off the rocks.
- **Skipping:** lift depends on the stone's speed and tilt. Each touch costs it speed, so the hops shorten on their own until it sinks.
- **Sound:** every plip is synthesised on the spot. The pitch climbs with each skip, and a harder hit is louder.

It needs a browser with WebGL2 and runs best on a computer with a decent graphics card. If it struggles, add `?low` to the address: [lighter version](https://bigal1486.github.io/skip/?low).

Built with Claude Opus 5.6.
