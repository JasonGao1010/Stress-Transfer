# Reproducing the analysis

The repository contains the detector-derived inputs needed to recompute scene-level transfer and item-level failure analysis. The computation uses CPU-based NumPy, pandas, PyArrow, SciPy, scikit-learn, and Matplotlib.

## Environment

Python 3.13 is the tested interpreter. Dependency versions are recorded in [requirements.txt](requirements.txt).

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Scene-level transfer

```bash
python reproduce.py
```

The runner creates `artifacts/` and refuses to overwrite an existing run. Pass `--output artifacts/second` to repeat the analysis in a new directory.

For each partition, this command computes:

1. Top-10%, top-20%, and top-30% source scene sets with exact averaging over boundary ties.
2. Identity overlap, target-loss coverage, and target-oracle efficiency for three loss definitions.
3. Acquisition-log and clean-detection-opportunity references, using 10,000 conditional randomization replicates.
4. Source-choice regret decomposition and leave-one-log-out sensitivity.
5. An independent arithmetic reconstruction and comparison with the released primary summaries.

Outputs appear in `artifacts/`: `development.json`, `followup.json`, their Markdown tables, arithmetic-validation records, and `figures/transfer.png` / `transfer.svg` / `regret.csv`.

The independent validator reconstructs **216 development cells and 108 follow-up cells**, together with **216 and 108 source-choice checks**. The runner compares **1,022 numerical summary values** with the released results. The randomization seed is 20260724.

## Failure-sharing references and target-risk ranking

```bash
python reproduce.py --references --output artifacts/extended
```

This adds analyses of the target-level Parquet tables: common clean-detection eligibility; fixed detector/condition/log failure margins; target-, family-, signed-axis-, and context-conditioned references; and cross-fitted source-to-target failure ranking. Reference-chain outputs contain convergence and mixing statistics. The held-log models fit all score transformations and learned parameters inside their training folds.

The additional outputs are `artifacts/extended/development-references.json` and `artifacts/extended/followup-references.json`, with corresponding Markdown summaries. This option has a longer runtime than scene-level analysis because it reconstructs item-level references and cross-fitted models.

## Figures

Figures use Times New Roman. Install its regular and bold faces before drawing the figures. SVG exports preserve the glyph outlines for consistent display across systems.

To redraw the method diagram:

```bash
python analysis/method_figure.py
```

This diagram illustrates matched evaluation, source-based scene selection, and the three transfer measures. Scene identities and rankings in the diagram are schematic. Outputs are `assets/method.png`, `method.svg`, and `method.pdf`; mathematical notation uses STIX fonts.

To redraw the quantitative results figure directly from the released results:

```bash
python analysis/figures.py --results results --output assets
```

Panel A shows all 72 development detector-pair/perturbation cells for lost-clean-TP counts at a 20% scene budget; the diamonds mark medians. Panel B divides mean reuse regret into availability and selection components for each partition and loss definition. The CSV contains the exact values plotted in Panel B.

### Camera views

The [source figure](assets/qualitative.pdf) contains the ground truth, original detections and shifted detections for three keyframes. Use Poppler to render the full figure and the [paired view](assets/scene.png) of scene 0332 at 400 dpi.

```bash
pdftoppm -png -singlefile -r 400 assets/qualitative.pdf assets/qualitative
pdftoppm -png -singlefile -r 400 -x 1230 -y 136 -W 1644 -H 460 assets/qualitative.pdf assets/scene
```

The [interactive comparison](https://jasongao1010.github.io/transfer/) uses the same two columns for scenes 0332, 0915 and 0039. Its [extractor](https://github.com/JasonGao1010/JasonGao1010.github.io/blob/main/transfer/extract.py) joins the scene and perturbation to the three detectors’ full-scene records in `data/mechanism.json`. The 50-scene replay uses the 216 ordered comparisons in `results/development.json`.

## Tests

```bash
python -m pytest -q
```

The 52 portable tests cover exact top-k ties, conditional references, coverage–efficiency identities, regret decomposition, failure-frequency constraints, class-aware matching metadata, and training-fold construction. The included derived-data corpus is the input to these analyses. Detector inference uses the original nuScenes data and the upstream detector implementations cited in [METHOD.md](METHOD.md).
