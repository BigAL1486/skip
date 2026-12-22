# SKIP

Skip a stone across a mountain lake at golden hour.

**[Play it →](https://bigal1486.github.io/skip/)**

[![A slate leaving the water at golden hour](preview.jpg)](https://bigal1486.github.io/skip/)

Pull back for power, slide left or right to tilt the stone, and let go when the mark is in the gold.

Every stone wants its own angle. Too flat and it digs in, too steep and it pops up and stalls. The closer you are to the middle of the gold, the more skips you get. The stone sways a little in your hand, more the harder you pull. The rings on the water show where it will touch. You can flick forward instead of letting go, and a curved flick makes it curl. Your best throw is saved in your browser.

| Key | |
|---|---|
| `H` | Hide all text, for recording |
| `M` | Sound on or off |

## One file

The whole game is [`index.html`](index.html). There is no game engine, no library, no image and no audio file: the lake, the light, the stone and every sound are made by the code while you play.

- **Water:** each splash sends out rings worked out from how real water carries short and long ripples at different speeds. A wave simulation on the graphics card adds the small ones, and the ones that bounce off the rocks.
- **The shore:** tens of thousands of stones are sorted into a real pile, half buried in grit, with the light bent and focused by the water above them.
- **Skipping:** each hop depends on the stone's speed and how close its tilt is to the right angle. Each touch costs it speed, so the hops shorten until one is too low to clear the water. Every splash you see is one skip on the counter.
- **Sound:** every plip is synthesised on the spot. The pitch climbs with each skip, and a harder hit is louder.

It needs a browser with WebGL2 and runs best on a computer with a decent graphics card. If it struggles, add `?low` to the address: [lighter version](https://bigal1486.github.io/skip/?low).

Built with Claude Opus 5.6.
