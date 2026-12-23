# Kiln Time

A brick-breaking roguelite for the browser. A googly-eyed clay paddle, a wall of glazed bricks, and a fire pit underneath.

**[Play it](https://mihai-molnar.github.io/kiln-time/)**

![A duck storm hitting the first wall](media/play.jpg)

## How it works

- Bricks fill the **pot** and streaks raise the **heat**. Catch the ball to cash in pot × heat. Lose your last ball and the pot shatters.
- There are fifteen walls, each with its own layout. Later ones have tricks: turning rings, spores that grow bricks back, a locked vault, a descending press and a three-stage phoenix.
- After the phoenix come a landslide, a wall in the dark, a marching army, two ovens you can only enter through portals, and a golem that has been watching you all along.
- Between walls you spend coins on foil packs at the night market. What you pull starts falling from bricks, or stays on for good if it is a charm.
- There are 90 upgrades. Get one you already own and it levels up.

![The golem, taking a punch](media/golem.jpg)

![The night market](media/market.jpg)

## Controls

| | |
|---|---|
| Move | Mouse, finger or arrow keys |
| Launch | Click, tap or space |
| Pause, collection, main menu | P or Esc |
| Mute | M |

Progress is saved in your browser each time you reach the night market.

## Running it locally

The whole game is `index.html`, with no build step. It loads three.js and its fonts from the web, so you need to be online.

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

Walls are drawn as text grids in `LEVELS`, and upgrades are listed in `UP`, both near the top of the script.
