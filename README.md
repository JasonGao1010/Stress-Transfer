# Do hard driving scenes transfer across 3D detectors?

**[Jinze Gao](https://github.com/JasonGao1010) · Jie Ma** · Submitted to AAAI 2027

*When Does a Model-Mined Stress Set Transfer? A Utility- and Reference-Aware Audit in 3D Detection*

[Worked example](#when-more-overlap-catches-fewer-failures) · [Method and data](METHOD.md) · [Reproduction guide](REPRODUCE.md) · [Citation](CITATION.cff)

You can retest a new detector on ten driving scenes. Two older detectors each offer a list of ten. Which list should you use?

## When more overlap catches fewer failures

Take **SparseFusion** under a **+1° yaw error** on the nuScenes development split. A lost detection is an object it matched under clean calibration and missed after the shift.

**DeepInteraction** selected eight of SparseFusion’s ten hardest scenes. **BEVFusion** selected seven. Yet BEVFusion’s scenes caught **462** lost detections, eight more than the **454** caught by DeepInteraction’s scenes.

Both lists share seven scenes, accounting for 392 losses. The other three choices explain the reversal.

- DeepInteraction included one more top-ten scene, `0036` (39 losses). Its other choices, `0520` and `0553`, caught 18 and 5. Together they added **62**.
- BEVFusion’s three other scenes, `0904`, `0794` and `0909`, all fell outside the target’s top ten. Together they added **25 + 24 + 21 = 70**.

A top-ten overlap score gives every scene below the cutoff the same weight of zero. A test engineer still benefits from finding the 25 missed detections in scene 0904. This example illustrates the distinction between **which scenes recur**, **how much loss they capture** and **how close that comes to the best selection at the same budget**.

<details>
<summary><strong>Reproduce this example with the Python standard library</strong></summary>

Run from the repository root. The source and target rankings have no ties at the cutoff in this example.

```python
import json
from pathlib import Path

study = json.loads(Path("results/development.json").read_text())
cells = study["outcomes"]["lost_clean_tp_count"]["fractions"]["0.20"]["cells"]
target, shift = "sparsefusion_r50", "D_RZ_POSITIVE_LOW"
pair = [c for c in cells if c["target"] == target and c["condition"] == shift]
assert len(pair) == 2
shared = set.intersection(*(set(c["source_top_scenes"]) for c in pair))
rows = json.loads(Path("data/mechanism.json").read_text())
loss = {r["scene"]: r["lost_clean_tp_count"]
        for r in rows["deep_mechanism"]["tail_concentration"]
        if r["model"] == target and r["condition"] == shift}

print("Shared:", len(shared), sum(loss[s] for s in shared))
for c in pair:
    assert c["source_boundary_tie_size"] == c["target_boundary_tie_size"] == 1
    chosen = set(c["source_top_scenes"])
    hits = len(chosen.intersection(c["target_top_scenes"]))
    total = sum(loss[s] for s in chosen)
    assert total == c["observed_target_risk_mass"]
    print(c["source"], hits, total, sorted((s, loss[s]) for s in chosen - shared))
```

Inputs: [selected scenes](results/development.json) and [scene-level counts](data/mechanism.json). Scene identifiers in the text omit the `scene-` prefix.

</details>

[![Three camera–LiDAR detectors evaluate the same scenes. The source detector selects the hardest scenes, and the target detector measures overlap, coverage and efficiency.](assets/method.png)](assets/method.svg)

## What transfers?

We tested **BEVFusion, SparseFusion and DeepInteraction** on identical frames. A lost detection is an object the detector matched under clean calibration and missed after a camera–LiDAR calibration shift.

| Question | Measure | Median |
| --- | --- | ---: |
| How many of the target’s hardest scenes did the source also select? | Scene overlap | 65.8% |
| How many of the target’s lost detections fell in the reused scenes? | Loss coverage | 42.2% |
| How much did they capture relative to the target’s best ten scenes? | Efficiency | 86.0% |

These [development results](results/development.json) cover six ordered detector pairs and 12 calibration shifts. We average over ties at the selection boundary. After adjusting for which driving logs the scenes came from and how many objects the target detected under clean calibration, median efficiency on the reference-adjusted scale was **0.326**. The [method notes](METHOD.md) describe the reference distributions.

### Where does reuse fall short?

For each target, the other two detectors produce two candidate sets. We retrospectively selected the set with greater overlap with the target’s hardest scenes. Then we asked how much the choice could improve if we always picked the set that captured more target loss.

**Even the better of the two sets left 87.6–96.3% of the mean efficiency gap to the target’s own selection.** The range spans three loss measures across two partitions at a 20% scene budget. For lost detection counts in development, the mean gap was 0.1165. The available sets accounted for 0.1109 and the choice between them for 0.0056. Expanding the pool of candidate scenes is a promising next experiment.

[Supplementary explorer](https://jasongao1010.github.io/transfer/) · [Quantitative figure](assets/transfer.svg) · [Exact values for the gap breakdown](assets/regret.csv) · [Development results](results/development.json) · [Rotation follow-up](results/followup.json)

## Study design

| nuScenes validation split | Scenes | Keyframes | Driving logs | Calibration |
| --- | ---: | ---: | ---: | --- |
| Development | 50 | 2,007 | 9 | Clean + 12 shifts |
| Rotation follow-up | 18 | 725 | 9 | Clean + 6 rotations |

We selected scenes using metadata and ground truth, with separate driving logs for each split. The development study varied roll, pitch and yaw by ±1° and translation along each axis by ±0.10 m. Rotations had stronger effects, so we studied them further on the second split.

The analysis covers 10%, 20% and 30% scene budgets, with three measures of loss — the count and fraction of clean detections lost, and an NDS-like score drop. It includes conditional randomization and a sensitivity check that omits one driving log at a time.

<details>
<summary><strong>Compare clean and perturbed predictions on nuScenes</strong></summary>

[![Camera views comparing detections before and after calibration shifts.](assets/qualitative.png)](assets/qualitative.pdf)

[View full-resolution PDF](assets/qualitative.pdf) · Images from nuScenes, Caesar et al., CVPR 2020.

</details>

## Reproduce the results

The analysis runs on a CPU using the [detector outputs included here](data/). Use Python 3.13. The plotting step requires Times New Roman in regular and bold.

```bash
git clone https://github.com/JasonGao1010/stress-set-transfer.git
cd stress-set-transfer
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py
python -m pytest -q
```

The runner reconstructs **324 transfer comparisons** and **324 source-choice checks**, compares **1,022 numerical results** with the released summaries and writes reports and figures to `artifacts/`. The suite includes 52 tests.

Run `python reproduce.py --references` for object-level failure sharing and risk ranking on held-out driving logs. The [reproduction guide](REPRODUCE.md) also explains how to regenerate each figure.

<details>
<summary><strong>Explore the implementation</strong></summary>

| File | What to look for |
| --- | --- |
| [transfer.py](analysis/transfer.py) | Top-k selection, transfer metrics, conditional references and regret decomposition |
| [reference_models.py](analysis/reference_models.py) | Failure sharing, matching sensitivity and cross-fitted risk ranking |
| [validate.py](analysis/validate.py) | Independent reconstruction of the arithmetic for each comparison |
| [figures.py](analysis/figures.py) · [method_figure.py](analysis/method_figure.py) | Results plot and study diagram |
| [data](data/) · [results](results/) · [tests](tests/) | Scene partitions, detector-derived records, results and tests |

</details>

## Citation and data

Use [CITATION.cff](CITATION.cff) to cite the analysis. The [MIT License](LICENSE) covers the code. nuScenes-derived records and imagery retain the [dataset’s terms](https://www.nuscenes.org/terms-of-use). See [METHOD.md](METHOD.md) for data provenance, detector implementations and field definitions.
