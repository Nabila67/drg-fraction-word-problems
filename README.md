# DRG: Diagnose-Retrieve-Generate for misconception-targeted fraction word problems

Code accompanying the manuscript "Diagnose-Retrieve-Generate: Misconception-Targeted Fraction Word-Problem Generation" (Nabila Ahmed Khodeir, Electronics Research Institute, Cairo).

## Contents
- `DRG_experiment.ipynb` – the full pipeline, run top to bottom (sections 1–32): problem pool and validation, grade filter, embeddings and retrieval (all-MiniLM-L6-v2, k=2, cosine cap 0.90), 130 test cases, four conditions (C0 seed only, C1 +misconception, C2 +random exemplars, C3 +retrieved exemplars), checking, trap-answer validation and negative controls, 50-case diagnosis experiment, second provider (GPT), statistics (exact McNemar with Holm correction, Wilson intervals, bootstrap) and the reproducibility record.
- `requirements.txt` – Python packages.

## Models
Generator and checker: `claude-sonnet-5-5` (anthropic SDK 2.3.0); second provider: `gpt-5.5-2026-04-23` (openai SDK 2.54.0). Seed 20261015.

## Running
1. Install: `pip install -r requirements.txt`.
2. Place the validated pool (`drg_validated_pool.json`) and the item bank in the working directory (see the data deposit).
3. API keys are requested at run time with `getpass`; **no keys are stored in this repository**. Set your own keys.
4. The notebook was written for Google Colab and saves to `/content/drive/MyDrive/drg_outputs` and `drg_backups`; change these paths for a local run.
5. All LLM calls are logged and cached in `llm_calls.jsonl` (keyed by model, prompt and tag), so reruns are resumable and reuse stored replies. Re-running without the cache incurs API costs (about USD 16 in the reported experiments) and model outputs may vary.

## Data
Raw model outputs, call logs and result tables (`drg_outputs`) are deposited on Zenodo: DOI to be added. `collect_deposit_files.ipynb` rebuilds that deposit from Google Drive.

`drg_validated_pool.json` (the validated item pool, the notebook's input) is included in this repository; in Colab, upload it to the session if you open the notebook on its own.

## Licence
Code: MIT. Please cite the Zenodo DOI and the paper.
