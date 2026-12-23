# Planck Hacker

A retro browser game about scale and the laws of physics. Play it at **[planckhacker.com](https://planckhacker.com)**.

1. **Dive:** zoom from the observable universe (10²⁶ m) through galaxies, Earth, people, cells, DNA, atoms, nuclei and quarks down to the Planck length (10⁻³⁵ m).
2. **Hack:** flip the bits that set six laws of physics: space dimensions, gravity, the strong force, the electric force, electron mass and dark energy. Each setting is 3 bits, so a whole universe is 18 bits.
3. **Big Bang:** zoom back out and see, scale by scale, whether your universe can support life.

There are 14 endings to find, from Home Sweet Home to Black Hole City and Neutron Soup. The game has 16-bit graphics by default, with a switch to 8-bit.

It's a toy model: the physics is simplified from real fine-tuning arguments, and some of the what-ifs are still debated by cosmologists.

## Christmas edition

From 1 December to 5 January (by the player's own clock) the game dresses up: every scale gets festive art in both graphics modes, the endings become an advent calendar, and universes are judged naughty or nice. The physics doesn't change. Players can turn it off with the XMAS button on the title screen. Add `?xmas` to the URL to force it on at any time of year, or `?xmas=0` to force it off.

## Tech

One self-contained `public/index.html` (plain JavaScript and canvas, no build step), served as static assets by Cloudflare Workers (see `wrangler.jsonc`).
