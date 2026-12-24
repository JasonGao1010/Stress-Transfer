# Stress-set transfer results

[Reproduction](README.md#reproduce-the-analysis) · [Definitions](theory.md) · [Evaluation and matching](METHOD.md#detector-and-dataset-provenance)

All measurements below use the [released revision 39f70f1](https://github.com/JasonGao1010/Stress-Transfer/tree/39f70f1dc30bebabf1b416f3dea83835109b15e9). The [runner](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/reproduce.py) reads fixed detector outputs for the [recorded nuScenes partitions](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/data/scene_split.json). The analysis changes the calibration condition, scene budget and scoring rule while holding the detector fits fixed.

## When more overlap catches fewer failures

Take **SparseFusion** under a **+1° yaw error** on the nuScenes development split. A lost detection is an object it matched under clean calibration and missed after the shift.

**DeepInteraction** selected eight of SparseFusion’s ten hardest scenes. **BEVFusion** selected seven. Yet BEVFusion’s scenes caught **462** lost detections, eight more than the **454** caught by DeepInteraction’s scenes.

Both lists share seven scenes, accounting for 392 losses. The other three choices explain the reversal.

- DeepInteraction included one more top-ten scene, `0036` (39 losses). Its other choices, `0520` and `0553`, caught 18 and 5. Together they added **62**.
- BEVFusion’s three other scenes, `0904`, `0794` and `0909`, all fell outside the target’s top ten. Together they added **25 + 24 + 21 = 70**.

A top-ten overlap score gives every scene below the cutoff the same weight of zero. A test engineer still benefits from finding the 25 missed detections in scene 0904. This example illustrates the distinction between **which scenes recur**, **how much loss they capture** and **how close that comes to the best selection at the same budget**.

### Reproduce the example with the Python standard library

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

Inputs: [selected scenes](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/results/development.json) and [scene-level counts](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/data/mechanism.json). Scene identifiers in the text omit the `scene-` prefix.

### How common is the reversal?

The example isolates a strict reversal. For the development split, count loss and 20% budget, **3 of 36** decisions reversed strictly. Overlap tied on another four decisions. The mean gap due to source choice was **0.0056** for the overlap rule versus **0.0323** for uniform random choice. Overlap therefore helped on average even though it sometimes selected the less useful set.

Source: [development record](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/results/development.json), `outcomes.lost_clean_tp_count.fractions["0.20"].decision_consequence.rules.raw_overlap.summary`. Inspect `strict_reversals`, `selection_ties`, `mean_selection_regret` and `mean_random_selection_regret`.

## What transfers across the scene pool?

For each comparison, count clean detections lost after the calibration shift. The [matching rule](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/METHOD.md#detector-and-dataset-provenance) uses class-aware one-to-one assignment with score ≥0.25 and center distance ≤2 m. The table gives medians over directed model pairs and shifts at the 20% budget. Each row links to its measured cells.

| Partition | Budget | Comparisons | Overlap | Coverage | Efficiency | Opportunity-adjusted efficiency |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [Development](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/results/development.json) | 10 of 50 scenes | 72 | 65.8% | 42.2% | 86.0% | 0.326 |
| [Rotation follow-up](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/results/followup.json) | 4 of 18 scenes | 36 | 75.0% | 37.7% | 90.0% | 0.501 |

To recompute these summaries with the Python standard library:

```python
import json
from pathlib import Path
from statistics import median

fields = ("raw_overlap", "absolute_target_risk_coverage", "raw_RiskCoverage",
          "log_opportunity_adjusted_RiskCoverage")
for split in ("development", "followup"):
    study = json.loads(Path(f"results/{split}.json").read_text())
    cells = study["outcomes"]["lost_clean_tp_count"]["fractions"]["0.20"]["cells"]
    print(split, cells[0]["top_k"], cells[0]["n_scenes"], len(cells))
    for field in fields:
        print(field, median(c[field] for c in cells))
```

The adjusted quantity asks how much of the headroom above a log- and opportunity-matched reference the reused set captures. A crowded scene offers more chances to lose a detection, which can make a source selection look effective even without shared object-level weaknesses. See the [reference derivation](theory.md#reference-selections).

The [development design](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/METHOD.md#detector-and-dataset-provenance) includes 2,007 keyframes from nine logs under ±1° roll, pitch and yaw and ±0.10 m translations along each axis. The follow-up uses 725 keyframes from nine separate logs. The rotation family was chosen after inspecting development results. The follow-up tests those rotations on different recordings, leaving transfer to new translation conditions open.

## Which part of the gap could better source choice close?

Choose between two source sets by raw scene overlap at the 20% budget. For lost detection counts in development, the [mean gap](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/results/development.json) to the target’s best set was **0.1165**. Even selecting the better available set for every target and condition leaves **0.1109**. The remaining **0.0056** comes from which set was selected.

Across three losses and both partitions, **87.6–96.3%** of the mean gap remained after perfect choice between the two sets. The low endpoint is the follow-up count loss. The high endpoint is development NDS-like loss. The [six exact ratios](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/assets/regret.csv) are recorded in `candidate_set_share`. They use the [decomposition](theory.md#candidate-sets-and-source-choice) computed by [the transfer analysis](https://github.com/JasonGao1010/Stress-Transfer/blob/39f70f1dc30bebabf1b416f3dea83835109b15e9/analysis/transfer.py).

These results concern intact, fixed-budget sets. A useful next comparison would allow a new selection from the union of their scenes to test whether recombination closes the gap. The available measurements leave that question open.
