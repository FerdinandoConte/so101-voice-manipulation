# Nano Banana: the talking claw

Each scene needs **one image**: the scene without the lower jaw. The jaw itself is cut from the
original by `make_ui_assets.py`, so it stays pixel-identical and aligned. Nano Banana is only asked
to erase the jaw and repaint the background behind it.

## Steps (once per scene)

1. Open Nano Banana (Gemini image model) in a **new chat** for each scene.
2. Upload **only** `input_tN.png` from this folder: the original scene with the jaw to remove
   painted solid magenta.
3. Paste that scene's prompt (below) as is.
4. Download the result **at full resolution** and save it here as `nano_clean_t1.png`,
   `nano_clean_t2.png`, `nano_clean_t3.png`.
5. **Check before saving:** no magenta left, no piece of the claw in the erased area, the rest of
   the scene unchanged. Otherwise regenerate.

With the three files in place, from `laptop/`:

```bash
python scripts/make_ui_assets.py
```

The script writes `scene_taskN_clean.jpg` and `claw_jaw_tN.png` into `assets/`, and the page
switches to the talking claw by itself.

## Prompt Task 1 (`input_t1.png`)

```text
Edit this image. The area painted solid magenta (#FF00FF) is one finger of the robot gripper and it
must disappear. Remove the magenta area completely and repaint what is behind it, continuing the
surrounding background exactly: the red brick wall, the wooden window frame, the snowy window and
the top of the grey conveyor belt. Keep the same hand-drawn cartoon style, black outlines, colours
and lighting. Do not draw any gripper part, claw, arm, hand or new object in that area, and leave no
magenta pixels. Change nothing outside the magenta area: same framing, same size (4:3), same
characters, same objects. Return the full image.
```

## Prompt Task 2 (`input_t2.png`)

```text
Edit this image. The area painted solid magenta (#FF00FF) is one finger of the robot gripper and it
must disappear. Remove the magenta area completely and repaint what is behind it, continuing the
surrounding background exactly: the light beige brick wall, the window with the snowy mountain and
the wooden window sill. Keep the same hand-drawn cartoon style, black outlines, colours and
lighting. Do not draw any gripper part, claw, arm, hand or new object in that area, and leave no
magenta pixels. Change nothing outside the magenta area: same framing, same size (4:3), same
characters, same objects. Return the full image.
```

## Prompt Task 3 (`input_t3.png`)

```text
Edit this image. The area painted solid magenta (#FF00FF) is one finger of the robot gripper and it
must disappear. Remove the magenta area completely and repaint what is behind it, continuing the
surrounding background exactly: the dark blue night sky with small falling snowflakes, the
snow-covered pine trees and the snowy hill. Keep the same hand-drawn cartoon style, colours and
lighting. Do not draw any gripper part, claw, arm, hand or new object in that area, and leave no
magenta pixels. Change nothing outside the magenta area: same framing, same size (4:3), same
characters, same gifts. Return the full image.
```

## If Nano Banana gets it wrong

- **It changes the whole image** (colours, positions): harmless. The script takes only the area that
  was magenta from Nano Banana; everything else stays the original.
- **It leaves claw pieces or magenta:** regenerate, or append *"The magenta area must become plain
  background only."* to the prompt.
- **Still wrong after 2-3 tries:** keep the claw static. SO Claus's bauble still shows when the
  voice is speaking.
