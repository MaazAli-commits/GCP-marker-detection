\# GCP Marker Detection using YOLOv8



\## Overview



This project detects Ground Control Point (GCP) markers in aerial drone imagery and predicts:



\* Marker location (x, y coordinates)

\* Marker shape:



&#x20; \* Cross

&#x20; \* Square

&#x20; \* L-Shape



The solution was developed using YOLOv8 and includes both model training and inference pipelines.



\---



\## Repository Structure



```

GCP\_Marker\_Detection/

│

├── notebooks/

│   ├── training\_colab.ipynb

│   └── inference\_jupyter.ipynb

│

├── predictions/

│   └── predictions.json

│

├── weights/

│   └── best.pt

│

├── README.md

├── requirements.txt

└── .gitignore

```



\---



\## Approach



\### Dataset Preparation



The provided annotations consisted of marker coordinates and verified marker shapes.



For YOLO training, point annotations were converted into fixed-size bounding boxes centered on the annotated GCP location.



Classes:



| Class ID | Shape   |

| -------- | ------- |

| 0        | Cross   |

| 1        | Square  |

| 2        | L-Shape |



\---



\### Model Training



Model: YOLOv8n



Training configuration:



\* Epochs: 30

\* Image Size: 1280

\* Batch Size: 4

\* Workers: 2



Training and validation datasets were generated automatically from the provided annotations.



\---



\## Experiments



\### Baseline YOLO Inference



The highest-confidence YOLO detection was used to determine:



\* Marker location

\* Marker shape



\### Sliding Window Inference



A sliding-window inference pipeline was implemented using:



\* 640×640 tiles

\* 320-pixel stride

\* Detection clustering

\* Confidence-weighted coordinate fusion

\* Confidence-weighted class voting



\### Evaluation



Both methods were evaluated on a randomly sampled subset of training images containing ground-truth annotations.



Results:



\* Baseline mean distance: 98.28



\* Sliding-window mean distance: 1667.01



\* Baseline median distance: 2.19



\* Sliding-window median distance: 1613.62



\* Baseline shape accuracy: 100%



\* Sliding-window shape accuracy: 24%



\* Baseline wins: 48



\* Sliding-window wins: 2



Based on these results, the baseline YOLO approach was selected for final prediction generation.



\---



\## Assumptions



\* Each image contains one primary GCP marker.

\* Marker shape belongs to one of:



&#x20; \* Cross

&#x20; \* Square

&#x20; \* L-Shape

\* Ground-truth annotations are correct.

\* Bounding-box center approximates marker location.

\* Training and test datasets follow a similar distribution.

\* The highest-confidence YOLO detection corresponds to the target marker.



\---



\## Output



The final submission file is:



`predictions.json`



Each entry follows the format:



```json

{

&#x20; "mark": {

&#x20;   "x": 1234.56,

&#x20;   "y": 789.01

&#x20; },

&#x20; "verified\_shape": "Cross"

}

```



\---



\## Requirements



See `requirements.txt`.



