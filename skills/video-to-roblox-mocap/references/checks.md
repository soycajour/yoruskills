# Checks, and what to do about each

The bar, in Roblox terms: no teleports, no twitches, no frame skips, no body snapping round, feet that don't slide or
float, nothing through the body. A hand a little through a prop is fine. Numbers are hints; always look at the
render beside the video before calling a take done, and say plainly what was checked and what wasn't.

| Check | Where | What it means | What to do |
|---|---|---|---|
| Untracked stretches | `capture.json` `source_gaps` | video frames where the person wasn't tracked: the motion there is interpolated, not captured | SAM 3.1 tracking; cut the clip; or accept and say so |
| Teleports and sharp frames | `mocap.py check` (the keyer's `jump_check.py`) | a body part jumping between frames (a frame skip, a tracking flip) | find the frame in the video; a tracking flip needs SAM 3.1 or a recut; one bad frame is removed by the polish |
| Parts through each other | `clip_check.py` | a limb through the torso or another limb | small and brief: fine; large: look at the capture there |
| One-frame twitches | `polish-report.json` (`spikes_rot`, `worst_spike_deg`) | keys more than 10 degrees off the midpoint of their neighbours, removed | a large worst (over 90 degrees) means a flip in the capture: look at that moment |
| Root jumps | `polish-report.json` `root_jump` | the largest frame-to-frame move of the root (units a frame; Manny's in cm) | compare with the move's speed: a sprint moves fast; a standing take shouldn't |
| Body snapping round | sheets and grids | a 180-degree flip of the torso (capture confusion front/back) | recapture with SAM 3.1, or cut that stretch |
| Foot slide | `coach-audit.txt` `FOOT SLIDE ... drifts N units during contact` | how far a planted foot moves while down | R15 feet are planted by the bake; on R6, drift under about 0.3 studs in a step is the norm; large drift on a take that slides in the video (a roll, a dive) is real |
| Feet in the floor or floating | `R15-check.json`, `qa.json` `floor_error` | soles against the floor while planted (normally about a millionth of a stud) | over 0.001: the bake reported a failure; rerun it |
| R6 reach | `qa.json` `reach_limited` | frames where an R6 leg couldn't reach its spot | normally 0; many: check the rigs file (the R6 `offset` property) |
| Interpolation | `coach-audit.txt` `INTERPOLATION` | linear or constant keys | baked takes key every frame: expected |
| Weapon in the body | `stab-check.json` | frames inside the body on the saved scene, deepest in % of body height | 0, apart from a support hand on its handguard; any other: rerun the weapon pass (it runs the turn out of the body last) |
| Weapon shake | `shake-check.json` (`HELD`) | wobble while the weapon is held still | direction under about 1.5 degrees and roll under about 6 at the 95th percentile read as steady; more: the weapon pass's steadying should be on (no `--old-smoothing`) |
| Edge first | `shake-check.json` (`EDGE`) | share of swing frames where the edge leads | 80 to 95% is good; the rest are swing reversals |
| Off the video's line | `apply-report.json`, `clear-frames.json` | degrees off the video's weapon direction on screen | a median under a degree is normal; runs over 10: look at those frames, add hand keys if the video is blurred there |

## keyframe-coach's audit

`keyframe-coach/scripts/audit.py` (bundled) runs on every saved scene, R15 with `LeftFoot`/`RightFoot` and R6 with
`Left Leg`/`Right Leg` as the feet, engine `roblox`, not a loop. Each line it prints says what it measured and by how
much. It changes nothing.

## Seeing it

- `sheet.jpg` beside each `grid.mp4`: the video beside Manny, R15 and R6 at several moments. Look at it first.
- `workspace/work/mocap/kling/strip.py <video> <weapon dir> <out.jpg> <video frame>...`: a strip of chosen video
  frames over the same frames on the rigs (for a fast spin, a magazine change, a doubtful moment).
- `shake_check.py` and `stab_check.py` run on any saved scene: `blender -b <scene> -P <script> -- [--grip-at ...]`.
