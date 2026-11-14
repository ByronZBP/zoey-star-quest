# Zoey's Star Quest

A small platform game made for Zoey. Run, jump, push boxes, find keys,
press buttons and ride clouds to collect stars and get to the little house.

## Play

Open `index.html` in any web browser (Safari, Chrome, Firefox). There's nothing to install.

If GitHub Pages is turned on for this repo, it can also be played at
`https://<your-username>.github.io/zoey-star-quest/`.

## Controls

| Key | Action |
| --- | --- |
| ← → (or A / D) | Run |
| Space, ↑ (or W) | Jump |
| R | Start the level over |
| Esc | Back to the level list |

On a tablet, on-screen buttons appear.

## Levels

1. Hello, Zoey! (running, jumping, springs, slimes)
2. The Lost Key (keys and locked doors)
3. Box Buddy (push a box to climb a tall wall)
4. Button Bridge (a box on a button makes a bridge)
5. Big Adventure (everything so far)
6. Cloud Ride (moving cloud platforms)
7. Two Boxes (two buttons that must both be pressed)
8. Slime Valley (lots of slimes and springs)
9. Key Castle (two keys, two doors)
10. Zoey's Grand Journey (the big finale)

## Adding a level

Levels live in the `LEVELS` array in `index.html`. Each one is built with a small helper:

```js
{ name: "My Level", hint: "Spoken out loud at the start.",
  movers: [{x: 13, y: 10, w: 3, range: 6}],   // optional cloud platforms (tile units)
  map: makeLevel(60, L => {
    L.ground(0, 59);      // solid ground from column 0 to 59
    L.set(2, 9, 'S');     // start
    L.set(55, 9, 'H');    // the house (goal)
  })}
```

Tile letters: `#` ground, `=` plank, `*` star, `K` key, `D` locked door, `B` box,
`P` button, `b` bridge (appears when every button is pressed), `~` water,
`^` spring, `E` slime, `C` checkpoint, `S` start, `H` house.
