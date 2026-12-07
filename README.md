# Saturn Ring Shadow

A procedural ASCII animation of a ringed planet: its shadow slides across the rings, the rings shade its cloud bands, two moons orbit (one in the ring gap), and comets, shooting stars and a soft nebula drift past. Pure HTML + canvas, no dependencies, no build step. Loops seamlessly every 16 seconds.

## Run it
Open `index.html` in a browser.

## Host on GitHub Pages
1. Create a repo and push `index.html` and `README.md`.
2. Settings → Pages → Deploy from a branch → `main` / root.
3. Your site goes live at `https://<user>.github.io/<repo>/`.

## Tweak it
All settings are at the top of `index.html`:
- `COLS`, `ROWS`, `CW`: grid size and cell width
- `PER`: loop length in seconds
- `MET`, `COM`: shooting stars and comets (start time, path)
- `moons`: orbit radius, speed, phase, size
- `neb()`: nebula shape and colours
