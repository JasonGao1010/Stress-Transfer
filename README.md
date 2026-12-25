# Stress-Transfer

Which driving scenes should you replay after a detector update? This study tests how well difficult scenes selected by one 3D detector reveal failures in another. It compares BEVFusion, SparseFusion and DeepInteraction under camera–LiDAR calibration shifts on nuScenes.

[Try the interactive example](https://jasongao1010.github.io/transfer/) · [Method](theory.md) · [Results](results.md) · [Reproduction](REPRODUCE.md) · [Citation](CITATION.cff)

[![The same BEVFusion camera frame, first with the original calibration and then with a positive one-degree yaw shift.](assets/scene.png)](https://jasongao1010.github.io/transfer/)

*Scene 0332, BEVFusion. A +1° yaw error moves the box around the pedestrian on the right. [Drag to compare](https://jasongao1010.github.io/transfer/) · [Original annotated frames](assets/qualitative.pdf)*

## When more overlap catches fewer failures

With a +1° yaw error on the development split, DeepInteraction found **eight** of SparseFusion’s ten hardest scenes. BEVFusion found **seven**. Yet BEVFusion’s list exposed 462 lost detections, compared with 454 for DeepInteraction. The difference comes from three scenes on each list.

[Reproduce the ranking reversal](results.md#when-more-overlap-catches-fewer-failures) with the Python standard library. The [method diagram](assets/method.svg) shows how the same selection is scored for scene overlap, loss coverage and testing efficiency.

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
