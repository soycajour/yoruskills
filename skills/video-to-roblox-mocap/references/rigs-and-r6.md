# The rigs, the keyer, the R6 standard, and into Roblox

## The plain rigs

`init` builds `<ws>/art/motion/2026-12-01-parkour/plain-rigs.blend` from `assets/rig_spec.json` with
`scripts/make_rigs.py`: numbers only (each bone's rest matrix and rotation mode, each part's box and how it hangs on
its armature, the floor, the keyer's three cameras, and two custom properties), so nothing in it comes from another
model. The parts are plain rounded boxes.

- **R15:** 15 parts on 16 bones (HumanoidRootPart, LowerTorso, UpperTorso, Head, and upper, lower and hand or foot
  for each limb), facing -Y in Blender (Roblox -Z), 5.2 units tall, 1 unit = 1 Roblox stud. Roblox (x, y, z) is
  Blender (-x, z, y).
- **R6:** 7 bones, standing 4.5 units to +X, with the same 15 parts bound to its 6 limbs. The bake swaps its limbs
  for Roblox's own square 1 x 2 x 1 blocks.
- **The custom properties matter.** `R6["offset"] = (4.5, 0, 0)` tells the keyer where R6's bones stand off R15's;
  without it the keyer assumes 0.7 and puts the whole R6 2 to 5 studs off (found while rebuilding the rigs). Each part
  carries `"R15 segment"`, the R15 piece it stands for.

Rebuilt this way, the unarmed combo's final take came out with every R15 joint within 0.001 studs of the original and
the R6 limbs identical; only the parts' own shapes differ (plain boxes).

## The keyer and the bake

`bake` runs, in the workspace:

1. `tools/motion/combos/rgbmocap.py` (the keyer's driver): `bvh_in.py` reads the BVH (turns it to face -Y, finds the
   floor and the hips, plants running steps from RGB MoCap's contacts), then `rgbmocap_keys.py` adds the take to
   `combos.py`'s keyer as a combo, with one added pass, the swing lift (a foot swinging between two holds clears the
   floor by an arc). The keyer keys R15 and derives R6 from it, with its clip and jump checks. Out:
   `<ws>/art/motion/2026-12-01-rgbmocap/<id>/<id>.blend` and `<id>.json` (every frame of both rigs).
2. `work/mocap/kling/bake_cine.py`:
   - R15 polish (`work/mocap/final_pass/polish15.py`): weight shifts from the swing and the step, a gentle spiral
     through the spine, overlap on the trailing side; it first runs the R6 pass (`work/mocap/r6_polish/polish.py`:
     captured leg targets, the hip leading, a delayed head).
   - R15's soles held to their spots wherever RGB MoCap says a foot is down, solved up the leg without scaling.
     Checked: `R15-check.json` (plant and floor error, normally around a millionth of a stud).
   - The R6 standard (`work/block6050/bake.py`), below. Checked: `qa.json`.
   Out: `<ws>/out/Kling-cinematic/<take>/<Name> - R6 L60 A50.blend`.

These scripts patch each other by text (that is how they were built and approved), so change them only knowing that:
a line one of them searches for must stay as it is.

## The R6 standard (legs 60%, arms 50%)

- Limbs are Roblox's own square 1 x 2 x 1 blocks (measured off its shipped R6 mannequin:
  `work/block-limb-test/measurement.json`), never rounded.
- A rigid limb fakes its joint by sliding: each leg's top moves 60% of the way from the hip toward the R15 knee,
  each arm's top 50% from the shoulder toward the R15 elbow, and the block then aims at the R15 ankle or wrist.
- The tops don't stay glued to the torso; the torso keeps its captured motion; feet stay locked in their contacts.
- Verified per take in `qa.json`: torso, top, contact and floor errors (around a millionth of a stud), contact
  samples, and `reach_limited` (frames where a leg couldn't reach its spot: normally 0).
- Why: a straight R6 retarget turns stiff blocks in place. Sliding the tops reads as knees and elbows bending.

## Bodies that tip over

The slide and the floor-locked feet assume a standing body. Lying down (prone, a dive, a roll, a cartwheel, a flip),
they pull the blocks off the hips. `bake --lying legs|arms --tilt t0,t1` runs `r6_lying_fix.py`: wherever the torso
tips past t0 degrees (fully by t1), each limb blends to plain R6, its top on the torso's joint, aimed at the R15
ankle or wrist. Upright frames are untouched; the original is kept as `... - before lying fix.blend`.
Used: prone and acrobatics `--lying arms --tilt 35,60`; a run with a roll `--lying arms --tilt 50,75`.

## Into Roblox

- `<id>.json` (from the keyer) holds every frame of both rigs; the final scenes hold the polished keys.
- `tools/motion/combos/keyframes.luau` builds KeyframeSequences in Studio from such a take, for an R15 or R6 rig (it
  reads both Motor6Ds and AnimationConstraints); its header says how to run it through a Studio connection.
- An R6 weapon needs a Motor6D grip; a reload's hand-off needs a second grip on the other hand.
