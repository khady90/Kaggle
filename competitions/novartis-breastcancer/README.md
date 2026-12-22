# Novartis - Breast Cancer Progression Prediction

Kaggle competition: https://www.kaggle.com/competitions/novartis-breastcancer

Rank breast cancer patients by their risk of earlier disease progression, using tabular, longitudinal clinical records. This is a survival problem: some patients have no recorded progression yet (censored), so their time is a lower bound, not a missing value.

- **Metric:** mean of Harrell's C-index for study type 1 and for study type 2. A higher prediction means higher risk.
- **Format:** code competition. The final submission runs in a Kaggle notebook (internet off), which writes `submission.csv` with `USUBJID,prediction`.
- **Deadline:** final submission 18 March 2027.

## Setup

```
uv sync                                                        # creates .venv from pyproject.toml and uv.lock
kaggle competitions download -c novartis-breastcancer -p data/
unzip data/novartis-breastcancer.zip -d data/
```

The competition data is not in this repository: `data/` is git-ignored and the data stays on Kaggle and my laptop.

## Validation

To be written: how the CV split is built and how the shift to study type 1 is checked.

## Results

| Experiment | CV C-index (type 2) | Type 1 check | Leaderboard | Decision |
| --- | --- | --- | --- | --- |

## Next steps

To be written.
