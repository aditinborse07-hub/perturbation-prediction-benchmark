# perturbation-prediction-benchmark
# Do Deep Models Beat Simple Baselines at Predicting Unseen Single-Cell Perturbations?

A benchmark on Norman et al. 2019 (Perturb-seq, K562 cells) comparing additive,
train-mean, ridge, and MLP-ensemble predictors, with conformal prediction intervals,
ablations and a failure analysis.

## Research question
For perturbations never seen in training (unseen gene pairs, or pairs with one unseen gene),
does a deep model beat additive and linear baselines, and can its uncertainty be trusted?

## Method (short)
- Data: Norman 2019 via scPerturb (Zenodo record 7041849)
- Gene panel: top 2,000 highly variable genes + all perturbed genes
- Target: pseudobulk delta (perturbation mean minus control mean)
- Baselines: Train-mean, Additive, Ridge on gene embeddings
- Deep model: 5-seed MLP ensemble; uncertainty via split conformal intervals
- Evaluation: 5 random splits x 2 scenarios (seen2, seen1), paired bootstrap

## How to run
1. Open `perturbation_prediction.ipynb` in Google Colab (CPU is enough).
2. Run the cells top to bottom.

## Results
(Fill in after running: paste the main table from Step 14 and link the figures.)

## Limitations
Pseudobulk targets hide cell-level variation; one cell line; small test sets.

## Citation
Norman et al., Science 2019; scPerturb (Peidli et al., 2024).
