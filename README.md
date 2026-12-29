# Thermal drone detection with YOLO26n

Can a thermal drone detector learn to find people partly hidden by vegetation while keeping its ability to detect people and cars in other aerial scenes?

After 20 more epochs with POP and HIT-UAV, **person AP50 on POP rose from 34.93% to 86.10%**. On HIT-UAV, both scores stayed within 0.4 percentage points of the original model.

On unfamiliar BIRDSAI nighttime flights, the same model reached only **4.15% person AP50**. The [one-page visual review](results/birdsai/BIRDSAI-Visual-Review.pdf) shows a correct detection, three missed people and animals mistaken for people.

## Validation results

| Dataset · object | AP50 before | AP50 after | Change (points) | AP50–95 before → after |
|---|---:|---:|---:|---:|
| POP · person | 34.93% | **86.10%** | +51.16 | 15.65% → 59.05% |
| HIT-UAV · person | 91.97% | **91.61%** | −0.35 | 49.88% → 49.61% |
| HIT-UAV · car | 98.69% | **98.53%** | −0.16 | 73.81% → 73.14% |

[View the recorded scores](results/validation-comparison.csv). Changes use the unrounded values. AP50 measures average precision at 50% bounding-box overlap. AP50–95 averages over increasingly strict overlap thresholds.

Both columns use the same Ultralytics evaluation in the second notebook. The combined validation set determined which checkpoint to keep. POP includes trees and open ground and labels only people. Performance in new dense forests remains unverified. The HIT-UAV and POP test splits remain unused.

## BIRDSAI nighttime evaluation

### TestReal · Independent test

All three models saw the same 15,494 available labeled frames from 16 videos. The archive lacked 87 labeled frames, so we excluded those frames and their 261 person boxes. The remaining 21,853 boxes count repeated appearances across frames.

| YOLO26n checkpoint | Person AP50 | Precision | Recall | Animal-only frames with a person alert |
|---|---:|---:|---:|---:|
| Pretrained | 4.08% | 25.53% | 3.66% | 924 / 9,088 |
| HIT-UAV | 0.29% | 2.20% | 2.68% | 2,804 / 9,088 |
| HIT-UAV + POP | 4.15% | 9.65% | 16.42% | 5,420 / 9,088 |

[TestReal scores](results/birdsai/testreal-summary.csv) use 640-pixel inputs. Precision, recall and alert counts use 25% confidence and one-to-one matching at 0.50 IoU. AP uses COCO evaluation with scores down to 0.001. An alert on an animal-only frame can fall anywhere in the image.

### TrainReal · Exploratory error analysis

[Download the offline gallery](results/birdsai/Review.html) using GitHub's **Download raw file** button and open it in a browser. All 21 comparisons are embedded. Each shows the same crop with dataset labels, HIT-UAV predictions and HIT-UAV + POP predictions.

We sampled 100 labeled frames from each of 11 source IDs. At 25% confidence, the combined model matched **52 of 723** person boxes at 640 pixels, **62** at 960 and **29** at 1280. At 640, a single source accounted for 43 of the 52 matches. These frames were used to explore settings and are separate from the independent test.

[Compare thresholds and input sizes](results/birdsai/trainreal-settings.csv) · [Inspect results by source at 640 pixels](results/birdsai/trainreal-by-source.csv)

## Run in Google Colab

Download the notebooks below. In [Colab](https://colab.research.google.com/), choose **File → Upload notebook**, select a hosted GPU such as a T4, then choose **Runtime → Run all**. Mount the same Google Drive account for both stages. Each notebook installs Ultralytics 8.4.173 and downloads its datasets on the hosted machine.

| Order | Notebook | Starting weights | Train / validation images | Epochs | Batch |
|---|---|---|---:|---:|---:|
| 1 | [HIT-UAV baseline](notebooks/HIT-UAV-YOLO26n-Colab.ipynb) | Pretrained YOLO26n | 2,029 / 290 | 50 | 8 |
| 2 | [POP + HIT-UAV fine-tuning](notebooks/Forest-YOLO26n-Colab.ipynb) | Stage 1 best checkpoint | 7,577 / 2,610 | 20 | 16 |

Both runs use a 640-pixel input size and seed 42. Stage 2 starts a new AdamW optimizer with a learning rate of 0.0003. It keeps the original person and car classes and maps POP person labels to class 0.

1. Finish stage 1 first. Stage 2 reads `My Drive/Minor Project/HIT-UAV/yolo26n-640-run1/best.pt`. If that file already exists from the completed baseline, start at stage 2.
2. Open stage 2 in a fresh hosted GPU session. Find the new `best.pt`, training curves, validation CSV and four side-by-side examples in `My Drive/Minor Project/Forest/yolo26n-pop-hit-640-run1/`.
3. After a disconnect, reconnect and rerun the same notebook to resume. Use one session per run. For a new experiment, change the run identifiers and update the stage 2 source path to match.

Stage 1 also includes a separate COCO evaluation that ignores HIT-UAV DontCare regions. Use the stage 2 CSV for the comparison above.

### Reproduce the BIRDSAI results

Use the same Drive account with both saved checkpoints. Neither notebook trains a model. Each writes a new folder under `My Drive/Minor Project/BIRDSAI/`.

1. [Independent evaluation](notebooks/BIRDSAI-YOLO26n-TestReal.ipynb) requires a hosted GPU. It downloads the real test archive, compares three checkpoints, then scores an earlier 160-frame TrainReal pilot separately.
2. [Visual review](notebooks/BIRDSAI-Visual-Review.ipynb) supports hosted GPU or CPU. It generates the 1,100-frame diagnostics and comparison images. In the CSV files, HIT means stage 1 and POP means stage 2.

## Data sources

- [HIT-UAV](https://github.com/suojiashun/HIT-UAV-Infrared-Thermal-Dataset/tree/c5ce70a049d38036fe767b68692c3411ef04e900) supplies the original training and validation splits. The notebooks retain person and car annotations.
- [POP](https://doi.org/10.17605/OSF.IO/KMCVA) supplies 5,548 training frames from scenes F1–F12 and 2,320 validation frames from F13–F16.
- [BIRDSAI](https://lila.science/datasets/conservationdrones/) supplies nighttime thermal video and annotations. Credit to Bondi et al., *BIRDSAI: A Dataset for Detection and Tracking in Aerial Thermal Infrared Videos*. The source data uses [CDLA-Permissive-1.0](https://cdla.dev/permissive-1-0/). We reformatted selected pilot labels and cropped, enlarged and annotated example frames for comparison.

Full datasets and trained weights stay outside Git. See each dataset source and [Ultralytics](https://github.com/ultralytics/ultralytics) for usage terms.
