# How Much Data Does a Small Detector Need?

🇮🇹 [Leggi in italiano](README.it.md)

A learning-curve experiment with YOLO11n on the public African Wildlife dataset. I trained the same small detector on 16, 32, 64 … up to 1,027 images and measured how the gap between training score and test score (overfitting) closes as data grows

The point of this repo is the method (one variable at a time, a fixed test set, several seeds, a hypothesis written down before running) and what the numbers say, not a finished wildlife detector

## Questions

1. How big is the overfitting gap with only 16 images, and how fast does it close?
2. At which training size does the test score start to flatten?
3. With 64 images, how much does Ultralytics' default augmentation matter?
4. *Elephant* and *zebra* are already COCO classes, *buffalo* and *rhino* are not. Does the COCO-pretrained model learn the known classes with fewer images? (Hypothesis written before running)
5. How much does the result change just by changing the seed?

## Results

### A. Learning curve

Mean ± std over 3 seeds. mAP50-95 everywhere unless noted. Test = 216 fixed images never used for training or for choosing a checkpoint

| Training images | Train | Test | Test mAP50 | Gap (train − test) | Seed range (test) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 16 | 0.992 ± 0.006 | 0.342 ± 0.020 | 0.516 | **0.651** | 0.038 |
| 32 | 0.989 ± 0.003 | 0.512 ± 0.014 | 0.715 | 0.477 | 0.028 |
| 64 | 0.990 ± 0.006 | 0.612 ± 0.047 | 0.822 | 0.378 | 0.088 |
| 128 | 0.964 ± 0.016 | 0.679 ± 0.016 | 0.866 | 0.285 | 0.031 |
| 256 | 0.931 ± 0.005 | 0.760 ± 0.007 | 0.938 | 0.170 | 0.014 |
| 512 | 0.911 ± 0.003 | 0.790 ± 0.005 | 0.953 | 0.121 | 0.009 |
| 1,027 | 0.905 ± 0.001 | 0.820 ± 0.005 | 0.967 | **0.085** | 0.009 |

![Learning curve and overfitting gap](figures/learning_curve.png)

### B. Augmentation at 64 images

Same 64 images, same 3 seeds, only augmentation changes

| Augmentation | Train | Test | Gap |
| :--- | :---: | :---: | :---: |
| Ultralytics default | 0.990 ± 0.006 | **0.612 ± 0.047** | 0.378 |
| none | 0.944 ± 0.014 | **0.343 ± 0.035** | 0.601 |

### C. Per-class test score

Mean of 3 seeds, test mAP50-95

| Training images | buffalo (new) | elephant (COCO) | rhino (new) | zebra (COCO) |
| :--- | :---: | :---: | :---: | :---: |
| 16 | 0.367 | 0.301 | 0.299 | 0.401 |
| 64 | 0.613 | 0.564 | 0.693 | 0.577 |
| 256 | 0.755 | 0.729 | 0.857 | 0.701 |
| 1,027 | 0.815 | 0.801 | **0.909** | **0.754** |

![Per-class test score](figures/per_class.png)

## What stood out

- **The gap closes from 0.65 to 0.09.** With 16 images the model memorises the training set (train 0.99) and reaches only 0.34 on new images. With the full set the gap almost disappears
- **The first images are worth the most.** Going from 16 to 32 images adds +0.17 test mAP50-95. Going from 512 to 1,027 (515 more images) adds only +0.03. The curve flattens after about 256 images, so beyond ~0.82 a bigger model is probably a better bet than more photos of the same kind
- **Augmentation is the biggest single effect in the experiment.** At 64 images, turning augmentation off drops the test score from 0.61 to 0.34, the same score as 16 images *with* augmentation. Here the default augmentation is worth roughly 4× the data. The difference (0.27) is far larger than the seed noise
- **The COCO hypothesis was wrong.** The two classes COCO already knows do not learn faster. Zebra starts highest with 16 images but ends lowest, and rhino, a new class, is the best class from 32 images on
- **A likely reason is the data, not the pretraining.** In the test set, zebra and elephant images contain more animals (zebra: 2.0 boxes per image vs 1.4 for rhino) and much smaller boxes (median box area 12% of the image for zebra vs 29% for rhino). Small, crowded objects are harder to box precisely, and mAP50-95 punishes loose boxes. This is a correlation I checked after seeing the results, not something the experiment was designed to prove
- **Seed noise shrinks with data.** With 64 images the three seeds differ by up to 0.09 on test, about as much as the whole step from 64 to 128 images. With the full set they differ by less than 0.01. With small data, one run is not enough to compare two settings
- **The experiment is reproducible.** Re-running the full notebook in a fresh Kaggle session gave the same scores, run by run
- **Open question:** without augmentation the *train* score is lower (0.944 vs 0.990), although memorising should be easier. One possible reason is that mosaic packs four images into each sample, so the model sees more objects per step. Not checked yet

## How it works

1. **Data**: [African Wildlife](https://docs.ultralytics.com/datasets/detect/african-wildlife/) (CC BY 4.0), 4 classes, 1,027 train / 220 val / 216 test images, downloaded automatically by Ultralytics
2. **Leakage check**: every image gets a 64-bit difference hash and each val/test image is compared with its closest train image. Near-duplicates across splits would inflate the test score. None were found
3. **Subsets**: for each seed, train images are shuffled within each class and interleaved, so every subset is class-balanced and **nested** (the 32-image set contains the 16-image set, and so on). A bigger run only adds data
4. **Training**: YOLO11n with COCO-pretrained weights, image size 640, batch 16, fixed seed and `deterministic=True`. Small subsets get more epochs (`epochs = clip(20000 / n, 60, 300)`) so every run gets a fair number of gradient steps. The rule was fixed before seeing any result
5. **No checkpoint picking**: no validation during training and no early stopping. Each run trains for its fixed number of epochs and the last weights are evaluated
6. **Evaluation**: each model is scored on its own training subset, on val and on test. Gap = train mAP50-95 − test mAP50-95
7. **Experiments**
   - **A, learning curve**: 7 sizes × 3 seeds, default augmentation
   - **B, augmentation**: 64 images, all augmentation off (mosaic, flips, HSV, scale, translate, erasing), same 3 seeds

## Repo contents

- `wildlife_learning_curve.ipynb`: the full pipeline with its outputs (download, EDA, leakage check, subsets, training, evaluation, plots)
- `results.csv`: one row per run (24 runs) with train/val/test precision, recall, mAP50, mAP50-95 and per-class test mAP50-95
- `figures/`: plots produced by the notebook

## Running it

On Kaggle: create a new notebook, *File → Import notebook*, upload `wildlife_learning_curve.ipynb`, set *Accelerator* to **GPU T4** and *Internet* to **On**, then *Save Version → Save & Run All*. The full run takes about 1 h 40 min on a T4 and runs in the background

Ultralytics is installed with `--no-deps` because upgrading Kaggle's preinstalled numpy/pandas inside a running session breaks the imports

## Limits

- One dataset, one model size. The curve describes YOLO11n on these photos, not detection in general
- 3 seeds give a rough idea of the noise, not a confidence interval
- The number of epochs changes with dataset size, so "more data" also means "a different number of passes" (the total number of images seen still grows with n)
- The per-class explanation (crowded scenes and small boxes) is a post-hoc observation, not a tested cause

## Next steps

- Repeat the curve with a larger model (YOLO11s) to see whether the plateau after ~256 images is a data limit or a model limit
- Test the crowding explanation directly: score each class separately on test images with one animal vs several
- Check the training-loss curves of experiment B to explain the lower train score without augmentation

## Tech

Python, Ultralytics YOLO11, PyTorch, OpenCV, pandas, matplotlib, Kaggle
