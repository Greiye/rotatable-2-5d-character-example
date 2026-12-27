# Rotatable 2.5D Character Example

A browser example of the 2.5D character technique: 2D pixel art on top, a 3D rig underneath. You animate in 3D, you see in 2D.

Open `index.html` in a browser — no build step and no server needed. Drag to orbit, scroll or pinch to zoom.

## How it works

Three layers stacked:

1. **Skeleton + orange proxy mesh.** A biped rig (Head, Torso, Pelvis, Arm_L/R, Calf_L/R, …) carries the animation. The hidden proxy mesh casts the real shadow on the disc.
2. **One flat card per body part.** Each bone carries a flat plane textured with that part's pixel art. Pose the bone and the card follows, with real occlusion and parallax between parts — no redrawn animation frames.
3. **16 directions per card.** Every card's art exists in 16 facings, 22.5° apart. Each frame the page measures camera yaw vs. character yaw, quantizes it to a step 0–15, and shows that frame on every card at once.

## Controls

- **Spin / Step / Hold** — auto-orbit, step direction by direction (‹ ›), or hold still. The counter shows the current direction 0–15.
- **Poses** — Idle, Arms up, Walk, Wave. All skeletal; no per-frame sprite animation.
- **Character yaw slider** — turn the character under a fixed camera.
- **Layer toggles** — Cards, Shadows, Mesh, Props, Bones, Bone names, Bone axes, Card axes, Card outlines, Part colors.
- **X-Ray** — cards go see-through and Mesh + Bones switch on, so the skeleton and proxy mesh show through the art.

## Editing the card art

Card art lives in `assets/cards/` — one PNG per body part (head, torso, pelvis, upper-arm / forearm / hand / thigh / calf / foot left and right, plus the held sword prop).

Inside each PNG the 16 directions are one left-to-right strip: frame 0 = front, 4 = side, 8 = back, 12 = other side. Repaint frames in place in any pixel-art editor, keep the canvas size identical, keep RGBA transparency and hard pixel edges (the page renders with nearest-neighbour filtering), save over the file, and reload. No code changes needed.

Frame sizes per file are listed in [`assets/cards/README.txt`](assets/cards/README.txt). Each strip is also previewed on the page itself, with a download link under it, and the page can pack the whole project into a `.zip` from its "Download the whole project" section.

## Files

```
index.html                  the page: viewer, poses, X-ray, layer toggles, zip export
assets/three.min.js         Three.js (MIT-licensed, bundled)
assets/cards/*.png          16 card sprite sheets, one per body part
assets/cards/README.txt     frame sizes and direction order
```

The in-page zip export loads JSZip from a CDN; everything else runs from the local files.
