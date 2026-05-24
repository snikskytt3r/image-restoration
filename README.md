# Image Restoration

```bash
image-restoration/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── docs/
│   ├── project_proposal.md
│   ├── reading_notes.md
│   ├── methodology.md
│   └── experiment_log.md
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── degraded/
│   └── restored/
│
├── src/
│   ├── degradation/
│   │   ├── motion_blur.py
│   │   ├── downsampling.py
│   │   └── gaussian_noise.py
│   │
│   ├── restoration/
│   │   ├── richardson_lucy.py
│   │   └── wiener.py
│   │
│   ├── metrics/
│   │   ├── perceptual_metrics.py
│   │   └── detection_metrics.py
│   │
│   ├── downstream/
│   │   └── detector.py
│   │
│   ├── pipeline/
│   │   └── run_pipeline.py
│   │
│   └── utils/
│       ├── io.py
│       ├── plotting.py
│       └── config.py
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_degradation_tests.ipynb
│   ├── 03_restoration_tests.ipynb
│   └── 04_downstream_evaluation.ipynb
│
└── results/
├── figures/
├── tables/
└── logs/
```