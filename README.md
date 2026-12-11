# Cameron single-image distance estimation

This repository holds the source in `cameron-distance-estimation-source.zip`. Unpack that zip, then run the scripts below. The zip is code only. The study images, masks, tape readings, and depth maps stay in a separate archive named `Cameron_Study.zip`.

## Extract the code

From the folder where you downloaded this repository:

```sh
unzip cameron-distance-estimation-source.zip -d cameron-distance
cd cameron-distance
python -m venv .venv
source .venv/bin/activate
```

The files land directly in `cameron-distance/`. There is no extra folder inside the zip.

## Check the geometry

This does not need the study images or the networks.

```sh
python -m pip install numpy Pillow opencv-python
python example.py
```

`example.py` calls `geometry/height_anchor.py` on a synthetic frame. It prints an anchor depth of 3.000 m and a foot-to-corner distance of 1.000 m.

## Reproduce the manuscript scores

Extract `Cameron_Study.zip` somewhere on disk. From the unpacked code directory, with NumPy, Pillow, and OpenCV installed:

```sh
python reproduce.py /absolute/path/to/Cameron_Study
```

`reproduce.py` runs `runs/full_height_review/scripts/score.py` on the saved depth maps, reviewed masks, 4K height marks, endpoints, and tape readings inside that folder. It checks the new summary against `Cameron_Study/runs/full_height_review/results.json`.

The primary result is 465 pairs with MAE 0.588 m. The held-out depth test is 96 pairs with MAE 0.491 m. Six car estimates are exploratory and use an approximate roof-to-tire height.

## Other entry points

Install the full environment first when you leave the geometry check:

```sh
python -m pip install -r requirements.txt
```

| Goal | Command | Needs |
| --- | --- | --- |
| Reported scores | `python reproduce.py /path/to/Cameron_Study` | Saved maps, masks, marks, and tape readings in `Cameron_Study` |
| Rebuild depth maps, then score again | `prepare.py`, then `cache_depth.py`, then `refine.py`, then `score.py` in `runs/full_height_review/scripts/` | The same study folder, plus the epoch-67 head and the Depth Anything weights in its `model_cache/` |
| Retrain the depth head | `python runs/depth_finetune/two_layers/finetune_depth.py --help` | `data/depth_training.json` and the frames, run from the extracted `Cameron_Study` directory. The manuscript run used `--layers 2 --learning-rate 5e-5` |
| Fine-tune YOLO11s-seg | `python pipeline/train_seg.py` | `data/distance_two_tests/` and `runs/distance_two_tests_seg/args.yaml` in the study folder |
| Export detector proposals | `python pipeline/propose_660.py` | The reviewed masks already identify the two participants and the designated target |
| Read camera metadata | `python pipeline/inspect_mov_camera.py` | The original videos. Frame extraction also needs FFmpeg |

For a fresh depth pass, point the scripts at the study folder and a new work directory:

```sh
export CAMERON_DATA=/absolute/path/to/Cameron_Study
export HF_HUB_CACHE="$CAMERON_DATA/model_cache"
export CAMERON_HEIGHT_WORK="$CAMERON_DATA/regenerated"
python runs/full_height_review/scripts/prepare.py
python runs/full_height_review/scripts/cache_depth.py
python runs/full_height_review/scripts/refine.py
python runs/full_height_review/scripts/score.py
```

`prepare.py` builds the frame index. `cache_depth.py` writes 960×540 relative-depth maps from the epoch-67 checkpoint. `refine.py` places the height marks on the original 3840×2160 frames. `score.py` writes the distances under `$CAMERON_HEIGHT_WORK/output/`.

The original recordings are in [Cameron Building recordings](https://drive.google.com/drive/folders/1SY2mLNzarxQoyr-KnEY3E-6IkG9N1kV3), arranged by scene.
