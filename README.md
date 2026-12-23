# AKTR-RL

Code for knowledge tracing and reinforcement-learning sequencing of mathematics practice.

## Contents

```
notebooks/01_knowledge_tracing.ipynb             knowledge-tracing model (AKTR-KT)
notebooks/02_policy_simulator.ipynb              policy learning in a fitted learner simulator
notebooks/03_policy_simulator_forgetting.ipynb   the same with forgetting
data/expert_unit_graphs.json                     prerequisite graphs of two Junyi units
data/junyi_graphs.pkl                            log-derived graphs
models/aktr_kt_junyi.pt                          trained model from notebook 01
```

## Requirements

Python 3.10 or newer and a CUDA GPU for full runs.

```
pip install -r requirements.txt
```

## Data

The raw datasets are public and are not included. Download them and place them in one folder:

- ASSISTments 2009-10 skill builder and ASSISTments 2012-13: https://sites.google.com/site/assistmentsdata
- Junyi Academy: https://www.kaggle.com/datasets/junyiacademy/learning-activity-public-dataset-by-junyi-academy

## Running

1. Notebook 01: set `KT_DATA_ROOT` to the raw-data folder and `KT_OUT` to an output folder, then run the notebook.
2. Notebooks 02 and 03: put `aktr_kt_junyi.pt`, `processed/junyi_interactions.pkl` (from notebook 01), `expert_unit_graphs.json` and `junyi_graphs.pkl` in one folder, set `KT_ROOT2` to that folder and `KT_OUT3` to an output folder, then run the notebook.

Optional settings: `KT_RUN` selects experiment groups (listed at the top of each notebook), `KT_SENS_SEEDS` sets the seeds of the sweep groups, and `KT_QUICK=1` (notebook 01) or `KT_QUICK3=1` (notebooks 02 and 03) runs a short test on a CPU.

## Licence

MIT (see `LICENSE`). The raw datasets remain under their providers' terms.
