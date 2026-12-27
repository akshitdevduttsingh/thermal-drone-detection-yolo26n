# Thermal drone detection with YOLO26n

Can a thermal drone detector learn to find people partly hidden by vegetation while keeping its ability to detect people and cars in other aerial scenes?

After 20 more epochs with POP and HIT-UAV, **person AP50 on POP rose from 34.93% to 86.10%**. On HIT-UAV, both scores stayed within 0.4 percentage points of the original model.

## Validation results

| Dataset · object | AP50 before | AP50 after | Change (points) | AP50–95 before → after |
|---|---:|---:|---:|---:|
| POP · person | 34.93% | **86.10%** | +51.16 | 15.65% → 59.05% |
| HIT-UAV · person | 91.97% | **91.61%** | −0.35 | 49.88% → 49.61% |
| HIT-UAV · car | 98.69% | **98.53%** | −0.16 | 73.81% → 73.14% |

[View the recorded scores](results/validation-comparison.csv). Changes use the unrounded values. AP50 measures average precision at 50% bounding-box overlap. AP50–95 averages over increasingly strict overlap thresholds.

Both columns use the same Ultralytics evaluation in the second notebook. The combined validation set determined which checkpoint to keep. POP includes trees and open ground and labels only people. Performance in new dense forests remains unverified. Both test splits remain unused.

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

## Data sources

- [HIT-UAV](https://github.com/suojiashun/HIT-UAV-Infrared-Thermal-Dataset/tree/c5ce70a049d38036fe767b68692c3411ef04e900) supplies the original training and validation splits. The notebooks retain person and car annotations.
- [POP](https://doi.org/10.17605/OSF.IO/KMCVA) supplies 5,548 training frames from scenes F1–F12 and 2,320 validation frames from F13–F16.

The repository contains the training notebooks and validation summary. Datasets and trained weights stay outside Git. See each dataset source and [Ultralytics](https://github.com/ultralytics/ultralytics) for usage terms.
