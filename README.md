# POSE_TopDown_ViTPose

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-MOTS pedestrian boxes (from GT masks) |
| Verdict | **pass** - better than the trivial reference |
| Metric | plausible poses = **1.0** (reference: chance / trivial baseline = 0.0) |
| Compute | 0.01 GPU-h on one RTX 4090, seed 777 |


## Notes

60 pedestrian boxes from GT masks (>= 60 px); plausible = >= 10 confident keypoints inside the box and nose above the ankles

## Method and Workshop deviations

See the docstring at the top of `code/infer.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/infer.py --task pose --model vitpose
python - <<'EOF'
import json; print(json.load(open("runs/pose_vitpose/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
