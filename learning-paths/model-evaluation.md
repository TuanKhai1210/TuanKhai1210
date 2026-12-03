# Model evaluation · Where does the CNN improve on a linear classifier?

A reviewer has two Fashion-MNIST classifiers and wants to know which mistakes change when moving from a linear model to a CNN. Use the saved predictions from one seed to write a paired evaluation. A spreadsheet is sufficient for the whole capstone.

## Learning path

| Step | Study | Apply it to the comparison |
| --- | --- | --- |
| 1. Understand the labels | Read the Fashion-MNIST dataset and class-label section in [Dive into Deep Learning](https://github.com/TuanKhai1210/d2l-en/blob/23d7a5aecceee57d1292c56e90cce307f183bb0a/chapter_linear-classification/image-classification-dataset.md). | Build a lookup from numeric labels to garment names. Use those names when describing errors. |
| 2. Choose what to measure | Inspect the overall and per-class evaluations in [Made With ML](https://github.com/TuanKhai1210/Made-With-ML/blob/3361aeb8ddfc2affdba9f545c978c38c85cee764/madewithml/evaluate.py). | Before inspecting the predictions, define accuracy, macro F1, and the support for each class. Explain how equal class weights in macro F1 affect interpretation. |
| 3. Pair the predictions | Open the seed-67 test exports for the [linear classifier](https://github.com/TuanKhai1210/Deep-Learning-Benchmark-Suite/tree/95c200528fd727e128c203d0f34cd665df69adb6/checkpoints/a1/postprocess_v1/cpu-0bd6ba8e08e9/a1_linear_main_seed67_20261023-003924_612a81/test) and the [CNN](https://github.com/TuanKhai1210/Deep-Learning-Benchmark-Suite/tree/95c200528fd727e128c203d0f34cd665df69adb6/checkpoints/a1/postprocess_v1/cpu-0bd6ba8e08e9/a1_cnn_main_seed67_20261023-030133_702c4e/test) in the Deep Learning Benchmark Suite. Each folder contains `predictions_test.csv` and `metrics.json`. | Join on `sample_id`, confirm the targets agree, and compare `predicted_label` for each model. Count cases where both were right, only the linear model was right, only the CNN was right, or both were wrong. |

## Capstone brief

**Question.** Which garment class gained the most correct predictions overall, and which errors still deserve investigation?

**Deliverable.** Write a one-page evaluation memo with overall accuracy and macro F1 for both models, the four paired outcome counts, and a short table by true garment class. For each class, subtract the number of newly introduced errors from the number of corrected baseline errors. Give the largest net gain and cite two sample IDs that illustrate different outcomes. Conclude with one follow-up to evaluate on validation data.

**Completion check.** Both exports contain 10,000 distinct test sample IDs. Your four outcome counts should sum to 10,000. As a cross-check against the published run artifacts, the CNN has 9,092 correct predictions and the linear classifier has 7,833. Corrections minus newly introduced errors should therefore equal 1,259. State the split and seed so readers can tell how far the conclusion applies. [Linear run](https://github.com/TuanKhai1210/Deep-Learning-Benchmark-Suite/tree/95c200528fd727e128c203d0f34cd665df69adb6/checkpoints/a1/postprocess_v1/cpu-0bd6ba8e08e9/a1_linear_main_seed67_20261023-003924_612a81/test) · [CNN run](https://github.com/TuanKhai1210/Deep-Learning-Benchmark-Suite/tree/95c200528fd727e128c203d0f34cd665df69adb6/checkpoints/a1/postprocess_v1/cpu-0bd6ba8e08e9/a1_cnn_main_seed67_20261023-030133_702c4e/test)
