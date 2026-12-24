# Stress-Transfer

**Can one 3D detector’s hardest scenes test another?**

Suppose you can replay only ten scenes after a detector update. Two older detectors each offer a list of ten. Which list will expose more of the new detector’s failures?

[Worked example](results.md#when-more-overlap-catches-fewer-failures) · [Theory](theory.md) · [Results](results.md) · [Data contract](METHOD.md#released-inputs) · [Citation](CITATION.cff)

This repository compares **BEVFusion, SparseFusion and DeepInteraction** under camera–LiDAR calibration shifts on nuScenes. The source detector selects difficult scenes. The target detector measures how much damage those scenes reveal, keeping the test budget fixed.

[![Three camera–LiDAR detectors evaluate the same scenes. The source detector selects the hardest scenes, and the target detector measures overlap, coverage and efficiency.](assets/method.png)](assets/method.svg)

## When more overlap catches fewer failures

Under a positive yaw shift, one source picked more of SparseFusion’s hardest scenes. The other exposed more lost detections. The difference comes down to which scenes fell just outside the target’s cutoff.

[Reproduce the ranking reversal](results.md#when-more-overlap-catches-fewer-failures) with the Python standard library. The example reads the released scene records directly. [Compare the camera views](assets/qualitative.pdf) to see how calibration changes the projected detections.

## Reproduce the analysis

The CPU analysis starts from the released detector-derived records. Figure generation requires Times New Roman in regular and bold. The tested environment uses Python 3.13 and the versions in [requirements.txt](requirements.txt).

```bash
git clone https://github.com/JasonGao1010/Stress-Transfer.git
cd Stress-Transfer
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python reproduce.py
python -m pytest -q
```

[The runner](reproduce.py) evaluates both partitions, validates the arithmetic against an independent implementation and checks the primary summaries against the [recorded results](results/). Outputs go to `artifacts/`. For subsequent runs, choose a new directory with `--output artifacts/replay`. For the object-level failure analysis and risk ranking on held-out driving logs, use `python reproduce.py --references --output artifacts/extended` in place of the basic command.

[Reproduction guide](REPRODUCE.md) · [Supplementary explorer](https://jasongao1010.github.io/transfer/)

## Where to look

| Question | Entry point |
| --- | --- |
| What does a transfer score measure? | [Derivations and controls](theory.md) |
| Which comparisons change the conclusion? | [Evidence, counterexamples and limitations](results.md) |
| How are scenes selected and boundary ties handled? | [Scene transfer](analysis/transfer.py) |
| Do detectors fail on the same objects? | [Object-level references and ranking](analysis/reference_models.py) |
| How can I check the implementation? | [Independent validation](analysis/validate.py) and [tests](tests/) |

## Citation and data

Use [CITATION.cff](CITATION.cff) to cite the analysis. The [MIT License](LICENSE) covers the code. nuScenes-derived records and imagery retain the [dataset’s terms](https://www.nuscenes.org/terms-of-use). See [METHOD.md](METHOD.md) for data provenance, detector implementations and field definitions.
