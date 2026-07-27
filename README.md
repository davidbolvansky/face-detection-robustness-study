# Face Detection Robustness Study

Academic computer vision project from the Biometric Systems course at the Faculty of Information Technology, Brno University of Technology.

The project evaluates how image resolution and brightness affect face-detection accuracy across classical and neural-network-based detectors.

## What This Project Covers

- Face detection benchmarking on a curated image dataset.
- Comparison of MTCNN, Haar cascades, HOG, CNN, and DNN detectors.
- Image degradation experiments using downscaling and brightness changes.
- Accuracy analysis using true positives, true negatives, false positives, and false negatives.
- Discussion of detector robustness and accuracy/performance tradeoffs.

## Detectors

The project compares five detector families:

- **MTCNN** - Multi-task Cascaded Convolutional Networks.
- **Haar cascade** - OpenCV classical cascade classifier.
- **HOG** - dlib frontal face detector.
- **CNN** - dlib CNN face detector.
- **DNN** - cvlib/OpenCV deep neural network detector.

## Implementation

The project includes Python tooling for:

- filtering dataset images by detected face width,
- generating downscaled image variants,
- generating brightness-adjusted image variants,
- running all configured detectors,
- aggregating classification outcomes,
- plotting accuracy graphs.

Main files:

- `BIO_project.py` - command-line experiment runner.
- `Detectors.py` - wrappers for the evaluated face detectors.
- `report.pdf` - original academic report with methodology, graphs, and conclusions.
- `README.sk.md` - original Slovak usage notes.
- `haarcascade_frontalface_default.xml` - OpenCV Haar cascade model.
- `mmod_human_face_detector.dat` - dlib CNN face detector model.

## Authors

- Lukas Dekret
- David Bolvansky

## Dependencies

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Some dependencies, especially `dlib` and `face_recognition`, may require system build tools and CMake:

```bash
sudo apt install build-essential cmake
```

## Usage

Filter images by face width:

```bash
python3 BIO_project.py -i imagedir/ -o outimg -ffw 90 -ffl 50
```

Generate downscaled image variants:

```bash
python3 BIO_project.py -i imagedir/ -o downscaled/ -df 0.4 0.7 0.9
```

Evaluate detector accuracy under resolution changes:

```bash
python3 BIO_project.py -i downscaled/ -deaf
```

Generate brightness-adjusted variants:

```bash
python3 BIO_project.py -i imagedir/ -o lightened/ -cbf 2.0 5.0 6.0
python3 BIO_project.py -i imagedir/ -o dimmed/ -cbf 0.5 0.8
```

Evaluate detector accuracy under brightness changes:

```bash
python3 BIO_project.py -i lightened/ -beaf
python3 BIO_project.py -i dimmed/ -beaf
```

## Extracted Report Summary

The original academic report is written in Slovak and is included as `report.pdf`. The summary below extracts the main technical content in English.

### Objective

The goal of the project was to study how changes in image resolution and brightness affect face-detection accuracy. The project compares five popular face-detection approaches under less-than-ideal input conditions.

### Dataset

The experiments used images selected from the Face Detection Data Set and Benchmark (FDDB). The selected test set contained:

- 100 positive images with exactly one human face,
- fixed face width of 90 pixels for controlled resolution experiments,
- 72 Caucasian, 14 East Asian, and 14 Black subjects,
- 14 negative images containing objects that visually resembled faces but did not contain human faces.

The final evaluation set therefore contained 114 images.

### Detector Implementations

The report compares these detector implementations:

- MTCNN using the `mtcnn` Python package.
- Haar cascade using OpenCV's `haarcascade_frontalface_default.xml`.
- HOG using dlib's frontal face detector.
- CNN using dlib's `mmod_human_face_detector.dat`.
- DNN using cvlib/OpenCV deep neural network face detection.

### Experiment Design

The Python tooling generated modified image sets and then evaluated all five detectors on each set.

Resolution experiments used downscale factors:

```text
0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.8, 1.0
```

Brightness experiments used brightness factors:

```text
0.1, 0.3, 0.6, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0
```

The report evaluates detector quality using accuracy computed from:

- true positives,
- true negatives,
- false positives,
- false negatives.

False-face images were used to evaluate whether detectors incorrectly reported faces in non-human images.

### Key Findings

- Moderate resolution reduction did not strongly affect detector accuracy because several detectors use preprocessing, image pyramids, or related techniques.
- At very low resolutions, MTCNN and DNN performed best among the evaluated detectors.
- CNN and HOG behavior was influenced by the `upsample_count` parameter. Increasing it can improve detection on smaller images, but increases runtime cost.
- Haar cascade behavior depends heavily on scale-factor configuration; tuning can improve accuracy but also increases detection time.
- Brightness changes had a stronger negative effect than moderate resolution reduction for several detectors.
- HOG, CNN, and DNN were generally stronger than Haar and MTCNN in the brightness-change experiments.
- MTCNN, HOG, and CNN were easier to fool with false-face images, while DNN was more robust in those negative-image experiments.
- The report highlights a practical accuracy/performance tradeoff: detector parameters can improve accuracy, but often by increasing runtime.

See `report.pdf` for the full original report, graphs, and detailed discussion.

## Academic Context

This project was created as coursework, not as a production library. The source is preserved to show the experiment design, Python implementation, detector comparison, and analysis methodology.

## Third-Party Assets

This repository includes detector model files used by the original coursework:

- `haarcascade_frontalface_default.xml` from OpenCV, including its original license header.
- `mmod_human_face_detector.dat` from dlib's face detector model distribution.

Before reusing these assets outside academic review or portfolio context, verify the applicable upstream licenses.
