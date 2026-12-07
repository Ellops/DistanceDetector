# DistanceDetector — Camera Calibration & Monocular Distance Estimation

Computer vision experiments in **C++** and **Python (OpenCV)** exploring camera intrinsic calibration, Haar/HOG face & people detection, and monocular object distance measurement.

---

## Repository Structure

| Directory | Contents | Description |
| :--- | :--- | :--- |
| `detectsub/` | `facedet.py`, `ppl.py`, `cal.txt`, `cface/`, `res/` | Python OpenCV HOG pedestrian detection (`cv2.HOGDescriptor`) and face detection scripts |
| `distance_measure/` | `calcam/`, `dist_res/` | C++ / OpenCV camera calibration utilities and monocular distance estimation experiments |

---

## Quick Start (Python Detection Demos)

```bash
pip install opencv-python numpy
python detectsub/ppl.py
```

---

**Author:** Ewerton Vasconcelos Lopes
