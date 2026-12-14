# Road scene segmentation and anomaly detection

Can a model that labels roads, cars and pedestrians also spot an object it has never learned to name? We compared **ERFNet** and **EoMT** on five road anomaly validation sets and fine-tuned a COCO-pretrained EoMT model on Cityscapes.

[![A Cityscapes street scene, its semantic prediction and its panoptic prediction](segmentation-example.png)](step_04.ipynb)

*Look at the parked cars. The semantic mask in the center labels them all as cars. The panoptic mask on the right separates them by color. [See the three validation examples](step_04.ipynb).*

## Detecting unfamiliar objects

With the same pixel scoring rule, the Cityscapes-trained EoMT model beat ERFNet on **all five validation sets**. The largest gap was on RoadObstacle21, where EoMT reached **84.27%** average precision and ERFNet reached **2.71%**.

[![EoMT outscored ERFNet on all five sets. Its average precision ranged from 16.85% on Fishyscapes Lost and Found to 84.27% on RoadObstacle21.](anomaly-comparison.svg)](step_07.ipynb)

We scored each pixel using one minus the maximum softmax probability (MSP). [Step 7](step_07.ipynb) reports average precision as AuPRC and also measures the false positive rate at 95% recall. The evaluation skips images without labeled anomaly pixels.

On Fishyscapes Lost & Found, [the fine-tuned COCO model](Step_08.ipynb) achieved higher MSP average precision than the Cityscapes model (58.67% vs. 16.85%). At 95% recall, it also flagged far more normal pixels as anomalies (79.86% vs. 10.18%).

## Adapting EoMT to Cityscapes

We replaced the COCO classification head and fine-tuned the model using PyTorch, AdamW and mixed precision. The [10-epoch training log](Step_05.ipynb) shows a peak of **75.39% mean intersection over union (mIoU)** at epoch 8 across 19 classes on 500 validation images. The [Cityscapes reference model](step_04.ipynb) scored 81.68%.

The shorter experiment in Step 5 reports 65.72% mIoU with just the prediction heads and 71.78% after unfreezing the last four transformer blocks. We evaluated the original COCO model separately on eight shared classes in Step 4.

## Explore the experiments

| Notebook | What to look for |
| --- | --- |
| [04 · Model comparison](step_04.ipynb) | Semantic and panoptic predictions, shared-class mapping and per-class IoU |
| [05 · Fine-tuning](Step_05.ipynb) | Training checkpoints, validation scores and progressive unfreezing |
| [07 · Pixel scores](step_07.ipynb) | MSP, MaxLogit and entropy for ERFNet and EoMT |
| [08 · Mask-based models](Step_08.ipynb) | Cached predictions for three EoMT checkpoints, RbA and temperature scaling |

<details>
<summary>Run the notebooks in Google Colab</summary>

1. Make a copy of the notebook, select a GPU runtime and review the setup cells. They clone the original course repository. To use this version, replace the clone URL with `https://github.com/Mostafa-Seyedi/MaskArchitectureAnomaly_CourseProject.git`.
2. Update the Google Drive paths under `MLDL_NewVersionProject` for your data and weights. Steps 4 and 5 use [Cityscapes](https://www.cityscapes-dataset.com/). Steps 7 and 8 use `Validation_Dataset.zip` from the [evaluation guide](eval/README.md).
3. The [ERFNet weights](trained_models/) are included. Supply the EoMT checkpoints for the models you want to run (`eomt_cityscapes.bin`, `eomt_coco.bin` or `checkpoints_2/finetune_coco_best.bin`). See the [EoMT dependencies](eomt/requirements.txt) for Step 7's second model.
4. On a fresh Step 8 run, skip the two cache cleanup cells immediately before “Load Models One at a Time”. They delete saved files. Run the model inference section before evaluating the cached scores.

</details>

## Team and references

Seyed Mostafa Seyedi, Soroush Khayyami, Cristian Sician and Fatemeh Saleh completed this course project using the supplied [ERFNet evaluation code](eval/) and [EoMT implementation](eomt/).

### Course briefs

[Mask Architecture Anomaly Segmentation for Road Scenes](https://drive.google.com/file/d/1Vz08DHsP_mojpCTAQTR6NHVq-2rEqAZM/view?usp=sharing) · [Comprehensive Road Scene Understanding for Autonomous Driving](https://drive.google.com/file/d/1tq5F_j_8O2vlGWbkU1ayPjYvCml1VEwr/view?usp=sharing)
