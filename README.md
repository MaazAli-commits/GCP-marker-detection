<div align="center">

<h1>GCP Marker Detection using YOLOv8</h1>

</div>

<hr>

<h2>Overview</h2>

<p>
This project detects Ground Control Point (GCP) markers in aerial drone imagery and predicts:
</p>

<ul>
<li>Marker location (x, y coordinates)</li>
<li>Marker shape:
    <ul>
        <li>Cross</li>
        <li>Square</li>
        <li>L-Shape</li>
    </ul>
</li>
</ul>

<p>
The solution was developed using YOLOv8 and includes both model training and inference pipelines.
</p>

<hr>

<h2>Repository Structure</h2>

<pre>
GCP_Marker_Detection/

├── notebooks/
│   ├── training_colab.ipynb
│   └── inference_jupyter.ipynb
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
</pre>

<hr>

<h2>Approach</h2>

<h3>Dataset Preparation</h3>

<p>
The provided annotations consisted of marker coordinates and verified marker shapes.
</p>

<p>
For YOLO training, point annotations were converted into fixed-size bounding boxes centered on the annotated GCP location.
</p>

<p><strong>Classes:</strong></p>

<table>
<tr>
<th>Class ID</th>
<th>Shape</th>
</tr>

<tr>
<td>0</td>
<td>Cross</td>
</tr>

<tr>
<td>1</td>
<td>Square</td>
</tr>

<tr>
<td>2</td>
<td>L-Shape</td>
</tr>

</table>

<hr>

<h3>Model Training</h3>

<p><strong>Model:</strong> YOLOv8n</p>

<p><strong>Training Configuration:</strong></p>

<ul>
<li>Epochs: 30</li>
<li>Image Size: 1280</li>
<li>Batch Size: 4</li>
<li>Workers: 2</li>
</ul>

<p>
Training and validation datasets were generated automatically from the provided annotations.
</p>

<hr>

<h2>Experiments</h2>

<h3>Baseline YOLO Inference</h3>

<p>
The highest-confidence YOLO detection was used to determine:
</p>

<ul>
<li>Marker location</li>
<li>Marker shape</li>
</ul>

<h3>Sliding Window Inference</h3>

<p>
A sliding-window inference pipeline was implemented using:
</p>

<ul>
<li>640×640 tiles</li>
<li>320-pixel stride</li>
<li>Detection clustering</li>
<li>Confidence-weighted coordinate fusion</li>
<li>Confidence-weighted class voting</li>
</ul>

<h3>Evaluation</h3>

<p>
Both methods were evaluated on a randomly sampled subset of training images containing ground-truth annotations.
</p>

<p><strong>Results:</strong></p>

<table>
<tr>
<th>Metric</th>
<th>Value</th>
</tr>

<tr>
<td>Baseline Mean Distance</td>
<td>98.28</td>
</tr>

<tr>
<td>Sliding Window Mean Distance</td>
<td>1667.01</td>
</tr>

<tr>
<td>Baseline Median Distance</td>
<td>2.19</td>
</tr>

<tr>
<td>Sliding Window Median Distance</td>
<td>1613.62</td>
</tr>

<tr>
<td>Baseline Shape Accuracy</td>
<td>100%</td>
</tr>

<tr>
<td>Sliding Window Shape Accuracy</td>
<td>24%</td>
</tr>

<tr>
<td>Baseline Wins</td>
<td>48</td>
</tr>

<tr>
<td>Sliding Window Wins</td>
<td>2</td>
</tr>

</table>

<br>

<p>
Based on these results, the baseline YOLO approach was selected for final prediction generation.
</p>

<hr>

<h2>Assumptions</h2>

<ul>
<li>Each image contains one primary GCP marker.</li>

<li>Marker shape belongs to one of:
    <ul>
        <li>Cross</li>
        <li>Square</li>
        <li>L-Shape</li>
    </ul>
</li>

<li>Ground-truth annotations are correct.</li>

<li>Bounding-box center approximates marker location.</li>

<li>Training and test datasets follow a similar distribution.</li>

<li>The highest-confidence YOLO detection corresponds to the target marker.</li>
</ul>

<hr>

<h2>Output</h2>

<p>
The final submission file is:
</p>

<pre>
predictions.json
</pre>

<p>
Each entry follows the format:
</p>

<pre>
{
  "mark": {
    "x": 1234.56,
    "y": 789.01
  },
  "verified_shape": "Cross"
}
</pre>

<hr>

<h2>Requirements</h2>

<p>
See <code>requirements.txt</code>.
</p>
