# Single-image person-to-object distance estimation

Code for the Cameron Building study. The input is one RGB frame, a designated person and target, a reviewed foot and corner, and a visible reference height. YOLO11s-seg supplies candidate masks. Fine-tuned Depth Anything V2 Small supplies relative inverse depth. A known target height sets the frame's metric scale.

## Quick geometry example

From the repository root, run these commands with Python 3.11 or newer:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install numpy Pillow opencv-python
python example.py
```

The synthetic example returns a reference depth of **3.000 m** and a foot-to-corner distance of **1.000 m**. It checks the geometry without loading the neural networks.

## Reproduce the paper's measurements

Extract the study handoff, `Cameron_Study.zip`, on your computer. The archive contains the reviewed frames, masks, endpoint and height annotations, ground truth, checkpoints, and cached depth maps. Pass the absolute path to its extracted `Cameron_Study` directory:

```sh
python reproduce.py /path/to/Cameron_Study
```

This runs the repository's scoring code and checks its summary against the archived results. The primary pooled analysis contains **465 pairs** and gives **0.588 m MAE**. The separate held-out depth test used **96 pairs** and gave **0.491 m MAE**. Six exploratory car estimates used approximate height anchors.

## Regenerate depth from the original RGB inputs

From this repository, install the model dependencies and point the scripts at your extracted archive. Start with an empty work directory to rerun inference. These commands use the packaged model cache and the epoch-67 depth head:

```sh
python -m pip install -r requirements.txt
export CAMERON_DATA=/absolute/path/to/Cameron_Study
export HF_HUB_CACHE="$CAMERON_DATA/model_cache"
export CAMERON_HEIGHT_WORK="$CAMERON_DATA/regenerated"
python runs/full_height_review/scripts/prepare.py
python runs/full_height_review/scripts/cache_depth.py
python runs/full_height_review/scripts/refine.py
python runs/full_height_review/scripts/score.py
```

The final two commands refine the reviewed native-resolution height marks and produce per-pair predictions under `$CAMERON_HEIGHT_WORK/output/`. The study uses a 3,840 × 2,160 RGB frame and a 960 × 540 depth grid. The scoring code keeps the fractional working-grid span obtained by dividing the native height by four. It takes the reference median within the target mask and a local 3 × 3 median at each endpoint, back-projects both pixels, and measures their Euclidean separation.

## Training and mask proposals

- `pipeline/train_seg.py` fine-tunes YOLO11s-seg. The paper's data are in `data/distance_two_tests/` in the handoff. The recorded settings are in `runs/distance_two_tests_seg/args.yaml`.
- `pipeline/propose_660.py` exports detector proposals. The archived reviewed masks identify the two study participants and designated target.
- `runs/depth_finetune/two_layers/finetune_depth.py` trains the last two depth-head convolutions. The sample list is `data/depth_training.json`. Run the training script with the extracted data root as the working directory so its relative image paths resolve. Use `--help` for training arguments.
- `data/two_people_object_660/scripts/sample_visible.py` handles frame extraction and `pipeline/inspect_mov_camera.py` reads recording metadata. Video extraction requires FFmpeg and ffprobe.

The [original recordings](https://drive.google.com/drive/folders/1SY2mLNzarxQoyr-KnEY3E-6IkG9N1kV3) are organized by scene. Access to participant images and study data is managed separately from the code.
