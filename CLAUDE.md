# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ProgressLabeller (Chen, Zhang, Yu, Lewis, Jenkins, IROS 2022): a **Blender 2.92 add-on** for
annotating 6D object poses on RGB(-D) video streams, including transparent objects. Workflow:
reconstruct the camera trajectory (KinectFusion in pycuda, COLMAP, ORB-SLAM2/3 through pybind11
extensions), place object meshes in the reconstructed scene by aligning their silhouettes with
several RGB views (interactive, in Blender), save the object poses (`label_pose.yaml`), then
propagate them to every frame and render per-frame masks / poses in BOP, YCB-V or
ProgressLabeller format. No neural networks are trained here (the labels are meant to train
pose estimators elsewhere).

## Layout

- `__init__.py` - add-on entry (`bl_info`, `register()`); `registeration/` registers all
  operators/panels and the per-workspace `configuration` property group.
- `file/` - import/export operators (configuration `.json`, models `.obj`, models from
  `label_pose.yaml`, reconstruction package, data export).
- `operators/` - `ReconstructionOperator.py` (KinectFusion / COLMAP / ORB-SLAM2/3 dispatch),
  `ObjectPropertyOperator.py` (plane alignment, ICP of models, import RGB-D cameras, ...).
- `panel/` - Blender UI panels, the floating per-camera image panel used for silhouette alignment.
- `kernel/` - core code: `loader.py` (workspace/models/cameras into Blender), `reconstruction.py`,
  `kf_pycuda/` (TSDF fusion, ray casting, ICP on CUDA via pycuda; kernels compiled with nvcc at
  runtime), `colmap/`, `orb_slam/`, `orb_slam3/` (C++ pybind11 extensions, need external builds),
  `ply_importer/`, `geometry.py`, `render.py`, `exporter.py`.
- `offline/` - Blender-free batch export: `main.py <config.json> <outdir> <BOP|YCBV|ProgressLabeller>`
  (`offlineRecon` writes `campose_all_all.txt`, `offlineRender` renders masks with pyrender/EGL).
- `docker/Dockerfile` - upstream (auto-generated, broken today, see below).

Dataset conventions (README "Data structure"): `<data>/rgb`, `<data>/depth` (same file names),
`<model>/<obj>/<obj>.obj` + `object_label.json`, `<recon>/campose.txt` (`id qw qx qy qz tx ty tz
[cam] name`), `fused.ply`, `label_pose.yaml`.

## Build / run (native)

Blender 2.92 with its bundled Python 3.7; install `requirements.txt` into Blender's
`site-packages`; run `blender --python __init__.py` from the repo root, or zip the folder and
install as add-on. Offline export: `python offline/main.py config.json outdir BOP`.

## Docker (replication)

`docker/Dockerfile.demo` (CUDA 11.8 devel / Ubuntu 20.04, Blender 2.92.0, deps pinned for
Python 3.7, pycuda 2022.1 built against Blender's Python, pyrender on NVIDIA EGL).

```bash
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/huijiezh__progresslabeller:demo .
docker run --rm --name osrr_progresslabeller --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all \
  -v /path/to/cache:/data osrr/huijiezh__progresslabeller:demo
```

`docker/demo/run_demo.sh`:
0. `fetch_demo_subset.py` reads only the needed members of the 2.96 GB demo zip (Dropbox) with
   HTTP range requests: models, `recon/`, first N rgb/depth pairs (~1.6 MB per pair), cached in `/data`.
1. `blender_addon_check.py` (Blender UI on Xvfb; `-b` disables the gpu module the add-on draws with): registers the add-on, creates the workspace from the
   configuration, loads the 9 labelled models at their poses + reconstruction cameras/point
   cloud, saves `/data/run/demo.blend`.
2. `kf_recon_eval.py`: KinectFusion (pycuda, GPU) on the first `DEMO_FRAMES` frames; compares the
   trajectory with the dataset's ORB-SLAM3 trajectory (ATE-RMSE, rotation error).
3. `offline/main.py` BOP export for `DEMO_RENDER_FRAMES` frames from the shipped human labels;
   `check_export.py` validates `scene_gt*.json`/masks and writes `overlay_000000.png`.
Ends with `[demo] RESULT: PASS|FAIL`. GPU is required (pycuda KinectFusion, EGL rendering).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/huijiezh__progresslabeller:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/huijiezh__progresslabeller:demo osrr/huijiezh__progresslabeller:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
