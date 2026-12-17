# ChromaGuard

## Hack the Microscope 2026 — Qatar / AISCIA

Physics-guided colour correction and machine learning
anomaly detection for autonomous laboratories.

### Architecture

- Plate-reference RGB colour normalization
- Visual anomaly feature extraction
- Extra Trees classifier with 96 estimators
- Group-disjoint cross-validation
- Standalone NumPy/OpenCV inference
- Hash-verified model and submission packaging

### Local experimental results

Hard evaluation, seed 17, 435 public photographs:

| Candidate | Score | Anomaly F1 |
|---|---:|---:|
| Official starter | 6.848 | 0.000 |
| ChromaGuard v0.1 | 6.073 | 0.572 |
| ChromaGuard v0.2 hybrid | 5.704 | 0.572 |
| ChromaGuard v0.2 conservative | 5.502 | 0.673 |
| ChromaGuard v0.3 learned | 4.860 | 0.994 |

Relative score improvement: 29.03%.

### Training

- Original photographs: 435
- Well examples: 31,320
- Positive examples: 1,333
- Hard group-disjoint OOF F1: 0.97923
- Hard OOF precision: 0.99221
- Hard OOF recall: 0.96659
- Plain OOF F1: 0.17391

### Reproduction

Clone the official challenge repository into upstream/.
Check out the exact commit recorded in PROVENANCE.txt.

    git clone https://github.com/souhilsid/SDL-Filter-Challenge.git upstream
    python -m pip install -r upstream/requirements.txt
    python -m pip install opencv-python-headless scikit-learn

Train:

    python train_detector_v03.py --upstream upstream --seeds 31 47 --workers 2

Evaluate:

    python benchmark_v03.py --mode hard --seeds 17 --candidates learned --out reproduction.json

Validate:

    python benchmark_v03.py --mode both --seeds 101 211 --candidates starter conservative learned --out validation_v03.json --resume

Package:

    python pack_v03.py learned --results results_v03.json

### Scientific limitations

The reported scores are local development measurements,
not hidden leaderboard or live robot results.

Independent augmentation seeds still reuse the same
underlying public photographs. Group-disjoint OOF
threshold selection is a development diagnostic.

Generalization to new real-world laboratory images remains
unverified. Plain-image anomaly detection needs improvement.

### Attribution

Official dataset, evaluator and starter colour correction:
https://github.com/souhilsid/SDL-Filter-Challenge

The official dataset and upstream repository are not
redistributed in this repository.

### Competition

https://challenge.aiscia.com/microscopy-hackathon-1

## Quantum Nexus — Competition presentation

Authors:
- Mohamed Othman Ayari (First Author)
- Mohamed Othman Awsat Ayari
- Ahmed Othman Ayari

Supporting materials:
- [Scientific report](docs/ChromaGuard_Technical_Summary.pdf)
- [Presentation](docs/ChromaGuard_Presentation.pptx)
- [Interactive digital twin](demo/index.html)
- [Demo instructions](demo/README.md)

The interactive digital twin is a synthetic demonstration.
Its simulation metrics are separate from the official
local benchmark results.

