# AI CSV Lab — Dataset inventory

The site presents six full datasets. The table preview is intentionally limited to the first 12 records; the browser reads the full record set for training and CSV export.

| Dataset | Records | Storage in this repository |
|---|---:|---|
| Titanic training set | 891 | `data/titanic.csv` |
| Pima Indians Diabetes | 768 | `data/pima-diabetes.csv` |
| Adult Income training partition | 32,561 | Fetched on demand from the public raw source linked in the app |
| UCI Bank Marketing (bank-full) | 45,211 | Fetched on demand from the public raw source linked in the app |
| Red Wine Quality | 1,599 | `data/wine-quality-red.csv` |
| California Housing | 20,640 | `data/california-housing.csv` |

## Notes

- Adult Income: the app uses the 32,561-row training partition. UCI reports 48,842 records for the complete train + test collection.
- Bank Marketing: the original CSV uses semicolon separators. The app parser supports this format.
- The Bank Marketing model excludes `duration` because call duration is only known after the call and would leak future information into a pre-call prediction.
- The Diabetes predictor is for educational modelling only and must not be used for medical diagnosis.
- Classification models use a random train/test split and report balanced accuracy. Large datasets use the entire 80% training split, subject to the model's training limit shown in the page code.
- California Housing uses regression and reports MAE and R² on a held-out test set.

## Dataset references

- Titanic training CSV: https://github.com/kaggle-crew/titanic/blob/master/data/train.csv
- Pima Indians Diabetes CSV: https://github.com/zhouzhiqi/PimaIndiansDiabetes/blob/master/data/diabetes.csv
- Adult Income (UCI): https://archive.ics.uci.edu/dataset/2/adult
- Bank Marketing (UCI): https://archive.ics.uci.edu/dataset/222/bank+marketing
- Wine Quality (UCI): https://archive.ics.uci.edu/dataset/186/wine+quality
- California Housing (scikit-learn / StatLib): https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset
