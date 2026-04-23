<h1 align="center">YOLOv8 Object Detection, Latency Benchmarking, and TFLite Export</h1>

<p align="center">
  <b>Google Colab project for pretrained inference, custom YOLOv8 training, latency evaluation, and lightweight TFLite deployment.</b>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-blue">
  <img alt="Ultralytics" src="https://img.shields.io/badge/Ultralytics-YOLOv8-purple">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-TFLite-orange">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Google%20Colab-yellow">
  <img alt="Task" src="https://img.shields.io/badge/Task-Object%20Detection-green">
</p>

<hr>

<h2>Overview</h2>
<p>
This project implements an end-to-end <b>YOLOv8 object detection workflow</b> in <b>Google Colab</b>. The notebook starts with
pretrained inference using <code>yolov8n.pt</code>, then measures inference latency at different input resolutions,
trains a custom object detection model on a user-provided dataset, evaluates the trained model on test images,
and finally exports a lightweight <b>INT8 TFLite</b> model for deployment-oriented use cases.
</p>

<p>
The notebook is structured as a practical embedded-vision pipeline, making it useful for students, researchers,
and developers interested in real-time object detection, model compression, and edge deployment preparation.
</p>

<hr>

<h2>Key Features</h2>
<ul>
  <li>Runs <b>pretrained YOLOv8 inference</b> on a sample image</li>
  <li>Visualizes object detection results using <b>Matplotlib</b></li>
  <li>Benchmarks inference latency at multiple image sizes: <code>640</code>, <code>320</code>, and <code>224</code></li>
  <li>Mounts Google Drive and loads a <b>custom dataset</b> from a zipped archive</li>
  <li>Trains a custom <b>YOLOv8 nano</b> detector using a <code>data.yaml</code> configuration</li>
  <li>Tests the trained model on sample images from the test split</li>
  <li>Exports the model to <b>TFLite</b> with <b>INT8 quantization</b> for lightweight deployment</li>
  <li>Saves trained weights and training outputs back to Google Drive</li>
</ul>

<hr>

<h2>Notebook Workflow</h2>

<h3>1. Install Dependencies</h3>
<p>The notebook installs the required libraries:</p>
<pre><code>pip install -q ultralytics tensorflow</code></pre>

<h3>2. Run Pretrained Inference</h3>
<p>
A pretrained <code>YOLO("yolov8n.pt")</code> model is loaded and used to perform object detection on a sample image.
The predictions are rendered and displayed using Matplotlib.
</p>

<h3>3. Benchmark Latency</h3>
<p>
Inference time is measured for multiple image sizes to observe the performance trade-off between speed and input resolution:
</p>
<ul>
  <li><code>imgsz = 640</code></li>
  <li><code>imgsz = 320</code></li>
  <li><code>imgsz = 224</code></li>
</ul>

<h3>4. Export Pretrained Model to TFLite</h3>
<p>
The notebook exports the YOLOv8 model to a quantized TFLite format using:
</p>
<pre><code>model.export(format="tflite", imgsz=224, int8=True)</code></pre>

<h3>5. Train a Custom Model</h3>
<p>
The custom dataset is loaded from Google Drive, extracted into Colab storage, and configured using
a <code>data.yaml</code> file. The model is then trained with the following settings:
</p>

<pre><code>model.train(
    data="/content/dataset/data.yaml",
    epochs=30,
    imgsz=224,
    batch=16
)</code></pre>

<h3>6. Test the Trained Model</h3>
<p>
After training, the notebook loads <code>best.pt</code> and runs inference on a sample image from the test split.
</p>

<h3>7. Measure Custom Model Latency</h3>
<p>
The trained detector is benchmarked again at multiple input resolutions to compare deployment efficiency.
</p>

<h3>8. Export Trained Model to TFLite</h3>
<p>
The final trained model is exported to a lightweight TFLite version using INT8 quantization for edge-friendly inference.
</p>

<hr>

<h2>Project Structure</h2>
<pre><code>.
├── MLES_Lab3 Basit.ipynb          # Main Colab notebook
├── runs/
│   └── detect/
│       └── train/
│           ├── weights/
│           │   ├── best.pt
│           │   └── last.pt
│           └── ...                # Training logs and results
├── dataset/
│   ├── train/
│   ├── valid/
│   ├── test/
│   └── data.yaml
└── *.tflite                       # Exported TFLite models
</code></pre>

<p>
<b>Note:</b> The exact folder structure depends on how the dataset is extracted and how Colab stores runtime outputs.
</p>

<hr>

<h2>Tech Stack</h2>
<ul>
  <li><b>Python</b></li>
  <li><b>Google Colab</b></li>
  <li><b>Ultralytics YOLOv8</b></li>
  <li><b>TensorFlow / TFLite</b></li>
  <li><b>Matplotlib</b></li>
  <li><b>Google Drive</b> for dataset and artifact storage</li>
</ul>

<hr>

<h2>Training Configuration Used in the Notebook</h2>
<table>
  <tr>
    <th align="left">Parameter</th>
    <th align="left">Value</th>
  </tr>
  <tr>
    <td>Base Model</td>
    <td><code>yolov8n.pt</code></td>
  </tr>
  <tr>
    <td>Epochs</td>
    <td><code>30</code></td>
  </tr>
  <tr>
    <td>Image Size</td>
    <td><code>224</code></td>
  </tr>
  <tr>
    <td>Batch Size</td>
    <td><code>16</code></td>
  </tr>
  <tr>
    <td>Export Format</td>
    <td><code>TFLite</code></td>
  </tr>
  <tr>
    <td>Quantization</td>
    <td><code>INT8</code></td>
  </tr>
</table>

<hr>

<h2>How to Run</h2>

<h3>Option 1: Open in Google Colab</h3>
<ol>
  <li>Upload the notebook to your GitHub repository</li>
  <li>Open it in <b>Google Colab</b></li>
  <li>Install dependencies</li>
  <li>Mount Google Drive</li>
  <li>Update dataset paths if needed</li>
  <li>Run all cells in sequence</li>
</ol>

<h3>Option 2: Run Manually in Colab</h3>
<ol>
  <li>Upload your dataset zip file to Google Drive</li>
  <li>Edit the dataset path inside the notebook if your folder name differs</li>
  <li>Make sure <code>data.yaml</code> is correctly configured</li>
  <li>Train the model</li>
  <li>Export the trained weights to TFLite</li>
</ol>

<hr>

<h2>Expected Outputs</h2>
<ul>
  <li>Detection visualizations on sample images</li>
  <li>Latency measurements for different input sizes</li>
  <li>Trained YOLOv8 weights:
    <ul>
      <li><code>best.pt</code></li>
      <li><code>last.pt</code></li>
    </ul>
  </li>
  <li>Exported quantized <code>.tflite</code> model</li>
  <li>Training logs and run artifacts inside <code>/content/runs/detect/train</code></li>
</ul>

<hr>

<h2>Use Cases</h2>
<ul>
  <li>Learning YOLOv8 training and inference in Colab</li>
  <li>Benchmarking image-size vs latency trade-offs</li>
  <li>Preparing object detection models for embedded deployment</li>
  <li>Building lightweight detection pipelines for edge devices</li>
</ul>

<hr>

<h2>Notes</h2>
<ul>
  <li>The notebook uses <code>yolov8n</code>, which is the nano variant and is suitable for lightweight experimentation.</li>
  <li>Latency values depend on the runtime environment, Colab session type, and hardware availability.</li>
  <li>The dataset is loaded from a zipped archive in Google Drive, so paths may need adjustment before reuse.</li>
  <li>The notebook includes a placeholder copy command for a TFLite file path that should be replaced with the actual exported file path.</li>
</ul>

<hr>

<h2>Repository Description</h2>
<p>
YOLOv8-based object detection pipeline in Google Colab with pretrained inference, custom training, latency benchmarking, and INT8 TFLite export for lightweight deployment.
</p>

<hr>

<h2>Author</h2>
<p>
<b>Abdul Basit</b><br>
Machine Learning for Embedded Systems Project
</p>

<hr>

<h2>License</h2>
<p>
This project is intended for educational and research purposes. Add a formal license if you plan to distribute or reuse it publicly.
</p>

<hr>
