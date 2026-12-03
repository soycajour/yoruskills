# Getting a usable clip, and capturing it

## What makes a clip capturable

- **One continuous shot.** A camera cut breaks the capture. Cut the clip to one shot first:
  `ffmpeg -ss 12.5 -to 22.0 -i in.mp4 -c:v libx264 -crf 16 -an clip.mp4`.
- **One person, the whole body, the whole time.** Feet out of frame lose the contacts; a second person close by can
  be tracked instead (choose with `--person N`; list the people with RGB MoCap's `reconstruct ... --find-only`).
- **A steady camera.** `--camera static` (default) for a locked camera, `--camera moving` when it pans or follows.
- **3 to 12 seconds.** Longer works; it is slower, and one bad stretch spoils more.
- **Clothes and blur.** Plain clothes and little motion blur track best. A fast spin or flip blurs; SAM 3.1 holds the
  person through it, but a weapon in a blurred swing has to be keyed by hand (references/weapons.md).

## From YouTube

Only with the user's yes, and only the part needed:

```
yt-dlp --download-sections "*0:42-0:55" -f "bv*[height<=1080]+ba/b[height<=1080]" -o clip.mp4 <url>
```

Name the source in any public post the user makes; the clip itself stays private.

## AI-generated reference

Video models can make a clean, single-camera clip of exactly the move wanted. What worked (10 s clips at 1080p):

- **A start picture** of a plain grey wooden mannequin (jointed, featureless face) already in a strong pose for the
  move, full body in frame, on a plain dark stage. Making it with an image model first gives much better poses than
  text alone.
- **The prompt describes the move beat by beat**, with timing words ("winds up, then in one fast motion..."),
  and says "single continuous shot", "the whole body stays in frame", and either "static camera" or "the camera
  tracks smoothly beside him".
- **Say what may change.** A prompt that said the mannequin, the sword and the dummy "keep their exact shapes" made a
  greatsword that never cut its target; asking for the cut (and splinters) made it happen.
- **Generation is paid**: say the price and get a yes before each run, and submit once per approved request.
- Check the result before capturing: no cuts, no morphing limbs, feet visible.

## The capture

```
python -P SKILL_DIR/scripts/mocap.py capture <ws> <video> <take> [--model exmr|flowhmr] [--camera static|moving]
                                                                  [--person N] [--tracker sam31|default] [--prompt person]
```

It runs RGB MoCap's `reconstruct` (find the person, reconstruct, flat floor, foot locks, low-memory compute), then
`correct` if needed, then, for ExMR, RGB MoCap's own BVH export: ExMR's raw BVH is in centimetres with its own joint
names, and the export gives the unified 51-joint skeleton in metres that the keyer reads. It writes, in
`<ws>/out/Kling-cinematic/<take>/`:

- `capture.json`: the take's source video, RGB MoCap project, BVH, offset and duration in the video, frame rate, and
  `source_gaps` (stretches of the video where the person wasn't tracked: those frames have no real motion).
- `contacts.json`: RGB MoCap's foot-lock intervals, which the keyer and the bake hold the feet to.

## When the capture fails

| What you see | Why | What to do |
|---|---|---|
| "No stable person was found", or a person lost in a flip, split into two people | the default tracker (YOLO and re-identification) drops blurred or upside-down bodies and joins pieces only within 0.5 s | SAM 3.1 (the default here): `--tracker sam31 --prompt person` |
| SAM 3.1 finds nobody | the prompt "mannequin" finds nothing, even on a mannequin | `--prompt person` |
| The job stops for memory | Resource Safety | run it again (`capture` retries twice); close big apps |
| "Shared scene cameras are stale" on the mannequin export | takes made before an RGB MoCap update | `mannequin` rebuilds them with RGB MoCap's own scene worker first |
| `KeyError` on a joint name in the keyer | a raw ExMR BVH | use the exported unified BVH (`capture` does) |
| The figure drifts or the floor tilts | a moving camera captured as static | `--camera moving` |
| The take covers only part of the clip | untracked stretches at the ends | check `source_gaps`; SAM 3.1; or cut the clip to the tracked part |

Two capture models are worth comparing on any take that matters: see SKILL.md, "Two capture models".
