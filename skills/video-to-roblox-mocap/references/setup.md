# Setup

Tested on Windows 11 with Blender 5.2.1, RGB MoCap (toyxyz), Python 3.14 and an AMD Radeon RX 7800 XT. RGB MoCap is
a Windows app built for NVIDIA cards; AMD cards work with the step below.

## What's needed

| Piece | Why | Check |
|---|---|---|
| RGB MoCap | video to 3D motion (the capture, the mannequin export, the hand keypoints) | `mocap.py setup` |
| Blender 5.x | everything after the capture runs in it, in the background | `BLENDER` or on PATH |
| ffmpeg and ffprobe, with libvpx-vp9 | cutting clips, composing videos, transparent WebMs | `ffmpeg -encoders` lists libvpx-vp9 |
| Python 3 with numpy, opencv-python, Pillow | the driver, the weapon fit, the composer | `pip install numpy opencv-python pillow` |
| keyframe-coach | the audit; bundled here, `init` installs it if missing | `~/.claude/skills/keyframe-coach` |

Blender 5.x changed animation data (curves sit in an action's channel bag, `action.fcurves` is gone); the scripts use
the 5.x API, so Blender 4 won't run them.

## RGB MoCap

1. `git clone https://github.com/toyxyz/toyxyz_RGBMocap.git C:\RGBMoCap`, then follow its README (`install.cmd`).
   Keep the path short: its README warns about long paths. If it lives elsewhere, set `RGBMOCAP` to its folder.
2. Its command line, as the driver calls it: from its folder, `runtime\python.exe -I -X utf8 -u -B cli_boot.py <command>`
   (the same as its `RGBMoCapCLI.cmd`).
3. Models: `RGBMoCapCLI.cmd models list --json`, then `RGBMoCapCLI.cmd models download <key>` for each one not ready
   (or RGB MoCap's Model Manager: Download All, or Manual Download... > Import... for one file). Where it stops for
   the user, in this order:
   - **SAM 3D Body** (used by both ExMR and FlowHMR, and by this skill's weapon fit) is a **gated** model on Hugging
     Face (`facebook/sam-3d-body-dinov3`): the user signs in at huggingface.co, requests access on that page, and
     once Meta grants it, downloads the files and imports them (`model.ckpt`, `model_config.yaml`,
     `assets/mhr_model.pt`, each in its Model Manager row).
   - **FlowHMR** needs the AMASS SMPL-H neutral body: the **Extended SMPL+H** model from the MANO site
     (https://mano.is.tue.mpg.de, registration). A SMPL-X file can't replace it. Its own checkpoint downloads
     directly; VGGT-Omega is only for a moving camera.
   - **ExMR** (SMPL-X body with MANO hands) needs the SMPL-X and MANO files: the user registers at
     https://smpl-x.is.tue.mpg.de and https://mano.is.tue.mpg.de, accepts their licences, downloads the zips, and
     imports them. Then `RGBMoCapCLI.cmd check --model exmr --json`.
   - Every one of these sign-ins and licence acceptances is the user's own: tell them where, and wait.
   - **SAM 3.1** (the person tracker that holds through blur and flips): the user runs `Setup_SAM31.cmd` and accepts
     Meta's licence themselves (never answer that prompt for them), then downloads its model key from `models list`
     (the file is `sam3.1_multiplex_fp16.safetensors`, about 1.75 GB). Its guide: `docs\models\SAM31.md` in RGB MoCap.
4. **Licences:** the body models (ExMR, FlowHMR, SMPL, SMPL-X, MANO) are for non-commercial use. Tell the user once.

## AMD cards

RGB MoCap pins CUDA builds of PyTorch. AMD's own PyTorch for Windows shows a Radeon to PyTorch as a CUDA device, so
the app's code runs unchanged once its runtimes have AMD's builds:

```
python SKILL_DIR/scripts/rgbmocap_amd.py C:\RGBMoCap
```

It installs AMD's torch and torchvision (with their ROCm libraries) into RGB MoCap's two runtimes, pins those versions
in its runtime registry, and updates the hash its launcher checks. It is written for RX 7000-series cards (gfx1101,
tested on an RX 7800 XT); other AMD cards need their own device packages in its list. **Run it again after every
RGB MoCap install or update**: both put the CUDA builds back. It changes another app's files, so ask the user first.
The driver sets `TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1`, which AMD's builds want and NVIDIA ignores.

SAM 3.1's guide says it needs an NVIDIA card with bfloat16; on the RX 7800 XT it tracked fine.

## Memory

RGB MoCap's Resource Safety stops a job when Windows runs low on memory (open game engines and browsers eat it).
Running the same command again reuses the finished stages, and the third try usually passes; `capture` retries by
itself. Turning Resource Safety off is the user's call, never yours.

## Timings seen (RX 7800 XT, 10 s clips)

- ExMR with SAM 3.1: about 5 to 10 minutes a clip. FlowHMR: about 8 to 9.
- SAM 3D Body keypoints for a weapon fit: about 2.4 s a frame (10 minutes for 241 frames).
- `bake`: 1 to 2 minutes. `weapon` or `figures`, full: 2 to 3 minutes each.
