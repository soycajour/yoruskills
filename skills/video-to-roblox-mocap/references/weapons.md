# Held weapons

```
python -P SKILL_DIR/scripts/mocap.py weapon <ws> <take> --weapon <model.blend> --paint <texture.png|#rrggbb>
       --kind blade|gun --length <metres> [--keys "frame:deg,..."] [--label "Name"] [--test] [-- <weapon_apply options>]
```

It runs, in order: SAM 3D Body over every frame (`sam_keypoints.py`, through RGB MoCap's own runtime: both hands'
2D and 3D keypoints, saved once per take), the direction fit (`weapon_fit.py`), the weapon pass on R15, R6 and Manny
(`weapon_apply.py`), the grid, keyframe-coach's audit, the stab check and the shake check.

## The weapon model

- A `.blend` whose mesh parts sit at the origin, untransformed (multi-part models are joined).
- Its axes, in Blender: the blade or barrel runs along **-Y** (toward the tip or muzzle), **+Z** is the top.
- The grip (where the hand holds) at the origin, or given with `--grip-at x,y,z` in "gun space" (x right, y up,
  z back; Blender (-x, z, y)).
- `--paint` a texture laid on the model's UVs, or one flat colour `#rrggbb`.
- For a reload with a magazine change, the magazine is its own part named `Mag`.

## Options (after `--`)

| Option | What | Used |
|---|---|---|
| `--manny-length <m>` | the weapon's real length on the UE5 mannequin | longsword 1.25, greatsword 1.6, rifle 0.84 |
| `--weapon-scale <x>`, `--manny-scale <x>` | bigger on the Roblox rigs / on Manny | rifle 1.5 and 1.3 (the guns read small) |
| `--upright` | guns: the top always toward the sky, no cant | rifles |
| `--grip-at x,y,z` | where the hand holds, in gun space | rifle `0,-0.33,0.6` |
| `--handoff <m>` | where the fists are further apart than this, the weapon hand is away (fetching a magazine) and the other hand carries the weapon, frozen in its hold at the release | reload 0.42 |
| `--mag-drop` | the reload's magazine drops and a new one comes in (below) | reload |
| `--grip-shift <u>` | slide the weapon along its length in the hand | |
| `--no-other-hand` | never put the other hand on the weapon | |
| `--old-smoothing` | the first smoothing (one video frame, straight lines between video frames, per-frame edge roll): how the approved knight-sword take was made | |
| `--no-turn`, `--no-edge`, `--no-clear`, `--rigs R15,R6`, `--no-render` | leave a pass out, or render/save less: for before-and-after films | |

Settings that gave the approved takes: longsword `--kind blade --length 1.0 -- --manny-length 1.25`; greatsword
`--kind blade --length 1.5 -- --manny-length 1.6`; M4 rifle `--kind gun --length 0.55 -- --grip-at 0,-0.33,0.6
--upright --manny-length 0.84 --weapon-scale 1.5 --manny-scale 1.3`, plus `--handoff 0.42 --mag-drop` for the reload.

## How the direction is found (`weapon_fit.py`)

- From the weapon fist in each frame, every direction is scored by the thin straight ridge running along it (a
  blade, a barrel), with the forearms and the body masked out by the keypoints (their outlines read as blades) and
  single-step edges penalised.
- Dynamic programming picks the whole clip's directions together, so clear frames bridge blurred ones; swords may
  turn 40 degrees a frame.
- Where the picture is weak, the fist's own estimate weighs more (a blade out of the thumb side of the fist; a gun
  from this fist toward the other).
- **Hand keys** for blurred swings: `--keys "56:300,58:260,..."` (video frame : angle in the picture, 0 = right,
  90 = down, 180 = left, 270 = up). Read them by eye off close-ups of the frames with an angle guide drawn over them;
  `check-fit.jpg` shows the fit over the video at ten frames.
- The lean toward or away from the camera (which one camera can't see) comes from the fist's knuckle line, capped at
  40 degrees.
- **The other hand** is on the weapon when its fist lies on the weapon's line, either in 3D (within 0.10 m) or on
  screen (within 0.08 m at the fist's depth, the fists within 0.35 m). The 3D test alone missed long two-handed grips:
  the greatsword's left fist lay on the handle in 114 of 241 frames, and 3D found 16.

## What the weapon pass does (`weapon_apply.py`), and the failure behind each step

1. **Steady first.** The direction is smoothed per video frame by its own width (wide where the weapon turns
   slowly, almost none in a fast swing; wider for guns) and joined by curves, and the holding arm is smoothed the same
   way. Before: a fixed smoothing and straight lines between video frames made the weapon's speed kink 24 times a
   second, and the arm's own capture wobble carried the weapon. (`--old-smoothing` keeps the first way.)
2. **The hand turns the weapon to the direction** every frame; the R6 gets a `RightGrip` bone (a Motor6D in Roblox);
   the other hand reaches the hilt or handguard by a two-bone solve.
3. **Edge first** (blades): the roll each frame wants is worked out first and given out smoothly. Of the blade's two
   edges, the one nearer the roll already given leads (no flipping edges mid-swing), within 120 degrees of wrist
   turn; between swings the roll holds and eases back; the smoothing is wide only when slow. Before: frame-by-frame
   rolls flipped between edges and made a broad blade's flat flicker; a fixed smoothing lagged each swing's start.
4. **Feet and polish:** R15's feet held where they're down; one-frame twitches (over 10 degrees off the midpoint of
   their neighbours) removed; a light smoothing on the bones this pass keys.
5. **Out of the body, last.** Every frame the blade's line (24 points from 0.3 of its reach to its tip) is tested
   against the body (R15 and R6 parts as boxes moved by their bones, Manny as capsules). Where it is in, it turns out:
   first by changing only its lean toward or away from the camera (which keeps the line the video shows), else by the
   least turn on screen; eased over 6 frames either side; repeated until nothing is in; then touched up frame by
   frame; the other hand goes back on the handle within each round. Before, each of these failed: run before the
   polish, the twitch filter undid its one-frame turns (a sword stayed inside on 54 R15 frames, 8.8% of the body's
   height deep); the smallest turn swung a blade 105 degrees off the video in a jumping spin; 12 test points missed a
   corner between two; a neighbour's eased turn left a frame in; the left hand put back afterwards moved the arm
   into the blade.
6. **Magazine** (`--mag-drop`): at the hand-off the magazine drops out of the well, keeping a little of the rifle's
   motion, falls under gravity tumbling about its thin side, and settles flat on the floor. A new one appears in the
   free hand where that fist pauses lowest (the pouch), rides the hand back, and slides into the well over the last
   8 frames before the hands meet. Before: taking the pouch as the fist's furthest point came half a second late.
7. **Renders:** each figure through the source video's own camera (estimated from the torso as SAM saw it, held
   level), so directions on screen compare with the video.

## Reading the results

- `apply-report.json`: `hand_turn_deg` (how far the hands had to turn: a smaller median means the capture's wrists
  already point nearer the video's weapon), `edge`, `clearance` (frames turned; `inside_after` should be 0),
  `weapon_error_final_on_screen_deg` (degrees off the video's line, as the camera sees it), `magazine`.
- `stab-check.json`: frames with the weapon inside the body on the saved scene, and how deep. A support hand
  touching the handguard it holds shows as a small `LeftHand` depth (under 0.5% of the body's height): that is fine.
- `shake-check.json`: wobble where the weapon is held still (direction and roll, 95th percentile and most), the
  holding hand's wobble, and how often the edge leads a swing.
- `clear-frames.json`: the frames that end up more than 20 degrees (3D) or 10 degrees (on screen) off the video,
  in runs: look at those in the video before deciding they need hand keys.
