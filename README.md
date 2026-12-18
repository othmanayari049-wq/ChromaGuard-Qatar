# ChromaGuard — Quantum Nexus

**Physics-guided colour correction and intelligent anomaly detection for self-driving laboratories**

Machine Learning for Microscopy Hackathon 3 (2026) / Hack the Microscope — AISCIA Qatar, SDL Digital Twin / Camera Filter Challenge. Developed in Qatar.

**Team / authors (in author order):**
- Mohamed Othman Ayari — first author, Computer Engineering
- Mohamed Othman Awsat Ayari — Computer Science
- Ahmed Othman Ayari — Science

## Start here

- [Latest technical handoff for Claude and reviewers](docs/INTERNATIONAL_HANDOFF.md) — start here before writing a report, video or submission.
- [Complete development record and limitations](results/DEVELOPMENT_HISTORY.md)
- [Comparable benchmark results (CSV)](results/local_benchmarks_transcribed.csv)
- [Latest same-seed evaluation (exact terminal transcription)](results/v12_seed877477.txt)
- [Latest v0.12 filter package](releases/v0.12/ChromaGuard_v12_Adaptive_Illumination.zip), [readable source](releases/v0.12/filter.py)
- [Conservative v0.4 package](releases/v0.4/ChromaGuard_v04_robust_global_submission.zip)
- [Established v0.3 package](ChromaGuard_learned_submission.zip)
- [Original two-page technical report (v0.3)](docs/ChromaGuard_Technical_Summary.pdf), [illustrated version](docs/ChromaGuard_Illustrated_Technical_Report_v03.pdf)
- [Original presentation](docs/ChromaGuard_Presentation.pptx)
- [Original 114-second Qatar pitch, historical v0.3](docs/media/Quantum_Nexus_ChromaGuard_Local_114s.mp4) — reference for the new international video, not the new export.
- Prototype screenshots: [digital twin](docs/media/ChromaGuard_Web_POC_preview.png), [synthetic experiments](docs/media/ChromaGuard_experiments_preview.png), [historical measured evidence](docs/media/ChromaGuard_evidence_preview.png).
- [Interactive digital twin / Research Studio](demo/index.html), [instructions](demo/README.md), [downloadable demo](demo/ChromaGuard_Quantum_Nexus_Web_POC.zip)
- [ChromaGuard logo](demo/assets/chromaguard-logo.svg) and [Quantum Nexus logo](demo/assets/quantum-nexus-logo.svg)
- [New-file SHA-256 manifest](RESULTS_UPDATE_MANIFEST_SHA256.json)

## Problem and approach

In a self-driving paint-mixing laboratory, a camera may report different colours for the same liquid because illumination changes, spatial reflections and camera response distort the observation. Obstructions and glare make some wells untrustworthy. Real pigment settling and genuine recipe differences must be retained.

The filter accepts one RGB photograph, 24-well geometry and the known white plastic reference. It returns a corrected RGB image and names unreliable wells.

- v0.3: starter-based global colour normalization plus a learned detector (33 absolute and 33 relative appearance features; 96 Extra Trees; probability threshold 0.625).
- v0.4: robust global reference calibration from bare plastic, keeping the detector unchanged.
- v0.12: spatial illumination correction conditional on leave-one-reference-out internal prediction checks. Falls back to v0.4 if the spatial field lacks sufficient evidence. Uses only the current image and provided geometry/reference; does not read recipes or target well colours. Detector unchanged.
- Deployment: CPU-only NumPy/OpenCV inference; scikit-learn needed for training, not inference.

## Verified local development results

**Lower score is better. Comparisons must use the same seed and mode.**

| Comparison (435 public photos) | Method | Score | Anomaly F1 |
|---|---|---:|---:|
| Hard seed 17 | Official starter | 6.848 | 0.000 |
| Hard seed 17 | v0.3 learned | 4.860 | 0.99373 |
| Hard seed 877477 | v0.4 robust global | 7.21 | 1.00 (rounded) |
| Hard seed 877477 | v0.11 optical reflection | 7.21 | 1.00 (rounded) |
| Hard seed 877477 | v0.12 adaptive illumination | 7.01 | 1.00 (rounded) |

v0.3 relative reduction vs starter: (6.848 − 4.860) / 6.848 = 29.03% (rounded). This gain comes from anomaly detection; baseline colour metrics were unchanged.

v0.12 relative reduction vs v0.4 on seed 877477: (7.21 − 7.01) / 7.21 = 2.77% (rounded). Both colour Match (4.98 → 4.82 ΔE00) and Stable (4.44 → 4.36 ΔE00) improved. Kept remained 105%, and anomaly F1 remained 1.00 at the evaluator's two-decimal reporting precision. Slowest photo: 4.27 s → 1.18 s on the participant's machine (not a controlled speed study). There were 641 planted anomalous wells. v0.12 has only one reported matched hard seed; do not claim universal superiority or a hidden leaderboard result.

The official score is Match + Stable/2 + 20 × max(0, 0.85 − Kept) + 2 × (1 − Flags), with Kept and Flags expressed as fractions.

## Training evidence

- 435 underlying photographs in six groups.
- 31,320 well examples; 1,333 positives.
- Training augmentation seeds 31 and 47; three-fold group-disjoint cross-validation.
- Hard group-disjoint out-of-fold F1 0.9792307692, precision 0.9922057677, recall 0.9665907365.
- Plain OOF F1 only 0.1739130435; generalization to real anomalies is not established.
- The exported model's SHA-256 remains 4085fe3296cadd554d02ac83e64985e526f1b6dbaeb55ed62ae9a34638932f43 across the available v0.4, v0.11 and v0.12 ZIPs.

## Reproduce

From this repository root, clone the official challenge kit and use the recorded upstream commit in PROVENANCE.txt:

```bash
git clone https://github.com/souhilsid/SDL-Filter-Challenge.git upstream
python -m pip install -r upstream/requirements.txt
python -m pip install opencv-python-headless scikit-learn
python train_detector_v03.py --upstream upstream --seeds 31 47 --workers 2
python benchmark_v03.py --mode hard --seeds 17 --candidates learned --out reproduction.json
```

To run the exact v0.4/v0.12 comparison with upstream's official evaluator:

```bash
cd upstream
python evaluate.py ../releases/v0.4/ChromaGuard_v04_robust_global_submission.zip --hard --seed 877477
python evaluate.py ../releases/v0.12/ChromaGuard_v12_Adaptive_Illumination.zip --hard --seed 877477
```

The public dataset is obtained from upstream, not redistributed here. Inference requires the ZIP's filter.py and detector_v03.npz at its root. Historical root-level scripts and v0.3 ZIP are preserved unchanged; v0.4–v0.12 are archived in experiments/ and releases/. Do not run training if you only need to reproduce the frozen release.

## Scientific limitations and attribution

All results here are development measurements on public photographs, or explicitly identified synthetic tests. Augmentation seeds reuse the underlying photographs. The official held-back leaderboard and live physical robot ranking are separate. Neither final rank nor real-world calibration performance is established by these experiments. The website is an interactive simulated demonstration, not a validated live microscope/lab deployment.

Original data, baseline normalization and official scorer: [SDL Filter Challenge](https://github.com/souhilsid/SDL-Filter-Challenge). [AISCIA problem and rules](https://challenge.aiscia.com/microscopy-hackathon-1). [International hackathon submission instructions](https://kaliningroup.github.io/mic_hackathon_3/submissions/).

The original v0.3 PDF and slide deck describe the historical v0.3 results; consult the latest handoff for new v0.12 evidence. No invented results, hidden-data access, recipe lookup, or unsupported claim of first place.
