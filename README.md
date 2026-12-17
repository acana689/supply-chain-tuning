# Supply chain: hyperparameter tuning and model evaluation

Class exercise (Module 3). Question: will a shipment arrive late? It uses a fictional dataset of 650 shipments, where 25.5% are late.

## What is inside
- `Supply_Chain_Tuning_Allan_Canales.ipynb`: the notebook with code, charts and my answers
- `Supply_Chain_Tuning_Allan_Canales.pdf`: the same notebook as a PDF
- `supply_chain_deliveries.csv`: the data

## What I did
1. Trained a baseline Decision Tree and compared it with Random Forest and Logistic Regression.
2. Tuned the tree with GridSearchCV on the training data only.
3. Explored the training data, tried new features and class weights.

## Results (test set, 42 late shipments)
| Model | Recall | F1 |
|---|---|---|
| Baseline tree | 0.071 | 0.118 |
| Tuned tree | 0.357 | 0.395 |
| Random Forest | 0.286 | 0.393 |
| Logistic Regression | 0.452 | 0.535 |
| Logistic Regression, balanced classes | 0.738 | 0.569 |

The balanced model was tried after I had already seen the first test results, so its score is a bit optimistic. It also gives more false alarms (36 instead of 10).

## How to run
```bash
pip install pandas scikit-learn matplotlib
jupyter notebook Supply_Chain_Tuning_Allan_Canales.ipynb
```
Keep the CSV in the same folder as the notebook.

Author: Allan Antonio Canales Corea
