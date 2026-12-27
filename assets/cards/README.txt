CARD ART — EDITABLE SPRITE SHEETS
==================================
One PNG per body part. Each PNG is a horizontal strip of 16 frames.
Frame order (left to right): direction 0 to 15.
  dir 0  = FRONT          dir 4  = SIDE (profile)
  dir 8  = BACK           dir 12 = SIDE (other profile)
  dirs 1-3, 5-7, 9-11, 13-15 = the 3/4 views in between (22.5 deg steps).

To edit a part: open its PNG in any pixel-art editor, repaint any of the
16 frames in place, keep the canvas size and frame width exactly the same,
save over the file, then reload the page. No code changes needed.

Files:
  head.png         36x36 per frame
  torso.png        40x36 per frame
  pelvis.png       36x20 per frame
  upper-arm-l.png / upper-arm-r.png   16x32 per frame
  forearm-l.png   / forearm-r.png     16x32 per frame
  hand-l.png      / hand-r.png        16x18 per frame
  thigh-l.png     / thigh-r.png       18x34 per frame
  calf-l.png      / calf-r.png        18x34 per frame
  foot-l.png      / foot-r.png        20x14 per frame
  prop-sword.png                      24x44 per frame (held prop)

Keep transparency (RGBA) and use hard pixel edges — the page renders
with nearest-neighbour filtering, so no smoothing is applied.
This folder (assets/cards/) is the only copy of the card art — it is the
folder the page loads. Each file can also be downloaded from the page
itself, via the Download link under its strip preview.
