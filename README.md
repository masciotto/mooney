# Mooney

A drag-and-drop arcade game for phone, tablet and desktop. One file, no dependencies.

## How to play

1. A square appears with **20 empty golden rings** (6 on each edge).
2. Coloured balls bounce inside the square. **Press and hold** one with your finger or mouse, drag it onto any empty ring and release.
3. Fill all 20 rings: they turn **gold**, shrink into the screen, and a golden token with **X** on one face and **Y** on the other spins in the centre before flying up into the score box.
4. Each token adds points to your **total score**, which is kept across sessions.

Every ball has a countdown ring and fades away if you wait too long — catch it in time.

## Levels

| Level | Speed | Balls in supply |
|-------|-------|-----------------|
| 1     | slow  | 55              |
| 2     | +     | 45              |
| 3     | +     | 36              |
| 4     | +     | 29              |
| 5     | fastest | **20 only** (they all appear once, very quickly) |

Lose a ball in the last level and you cannot finish the game — you can retry the level.

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

The project is a plain static site: **no build step**, publish directory `.`.
A ready-to-use Render Blueprint is included (`render.yaml`).
