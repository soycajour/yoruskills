# Third-party notices

## keyframe-coach (bundled)

`keyframe-coach/` is a copy of the keyframe-coach skill: its guidance (`KEYFRAME-COACH.md`, renamed from its
`SKILL.md` so it isn't loaded as a second skill), its references and its audit script, used unchanged.

MIT License, Copyright (c) 2026 Guilherme Mateus. The full licence text is in `keyframe-coach/LICENSE` and applies to
everything in `keyframe-coach/`.

## Used, not bundled

- **RGB MoCap** by toyxyz, https://github.com/toyxyz/toyxyz_RGBMocap: installed by the user from its repository,
  under its own licence. This skill calls its command line.
- **Body and hand models** RGB MoCap downloads or imports (ExMR, FlowHMR, SMPL, SMPL-X, MANO, SAM 3D Body,
  SAM 3.1): each under its owner's licence, several of them non-commercial. The user accepts each one themselves.
- **Blender**, **ffmpeg** (with libvpx), **NumPy**, **OpenCV**, **Pillow**: installed separately, under their own
  licences.
- **AMD's PyTorch builds for Windows** (`scripts/rgbmocap_amd.py` installs them into RGB MoCap's runtimes, only when
  the user runs it): AMD's licences.

## Measured, not copied

`workspace/work/block-limb-test/measurement.json` holds the sizes and placements of the R6 limb blocks, measured off
Roblox's own R6 mannequin (Roblox Studio's content folder); no Roblox file is included. The plain R15 and R6 rigs
are built by `scripts/make_rigs.py` from numbers (bone placements and part boxes) in `assets/rig_spec.json`.
