# Iris Flower Classifier

A beginner machine learning project classifying Iris flowers (`setosa`, `versicolor`, `virginica`) using `scikit-learn`.

## How to Run
1. Open `iris_starter.ipynb` in Google Colab.
2. Click **Runtime → Run all**. No external dataset download is needed since Iris is included in `scikit-learn`.

## Results
| Model | Test Accuracy |
| --- | --- |
| Baseline (`DummyClassifier`) | 0.33 |
| k-NN (`n_neighbors=5`) | 1.00 |
| Decision Tree (`max_depth=3`) | 0.97 |

## Conclusion
Both k-NN and the Decision Tree dramatically outperform the baseline (0.33). On this 80/20 stratified split, **k-NN** achieves a perfect 1.00 test accuracy, while the **Decision Tree** reaches 0.97 and offers easier interpretability on larger datasets.
