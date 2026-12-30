# DRONE-DRISHTI

**3D reconstruction from drone video frames with COLMAP.**

The notebook takes a set of frames and runs sparse structure-from-motion on CPU:

1. Feature extraction (SIFT, OpenCV camera model)
2. Sequential matching across neighbouring frames
3. Mapping into a sparse 3D model

Open `ZENORA.ipynb` in Google Colab and upload your frames as a zip when asked. The input data is not included.
