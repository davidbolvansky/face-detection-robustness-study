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

## Report Summary

The study found that detector accuracy was generally resilient to moderate resolution reduction because detectors use preprocessing and image-pyramid-like techniques. Brightness changes had a stronger negative effect on several detectors. The report also discusses how detector parameters can improve accuracy at the cost of runtime performance.

See `report.pdf` for the full methodology and results.

## Academic Context

This project was created as coursework, not as a production library. The source is preserved to show the experiment design, Python implementation, detector comparison, and analysis methodology.

## Third-Party Assets

This repository includes detector model files used by the original coursework:

- `haarcascade_frontalface_default.xml` from OpenCV, including its original license header.
- `mmod_human_face_detector.dat` from dlib's face detector model distribution.

Before reusing these assets outside academic review or portfolio context, verify the applicable upstream licenses.
