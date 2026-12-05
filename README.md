# DeepTruth: Deepfake Detection Using Deep Learning

**B.Sc. Graduation Project (team of six). Faculty of Computers and Artificial Intelligence, Sadat City University, 2024. Grade: Excellent (96%).**

DeepTruth detects manipulated (deepfake) **videos and images**. Users reach it through a **website** or a **mobile app**. Both upload media to a model service, which labels the file **REAL** or **FAKE** and returns a confidence score.

The project was presented on Egyptian national television.

> **About this repository:** it documents the project's approach, data, results and interfaces. The full project report is in [`docs/`](docs/DeepTruth-Graduation-Project-Documentation.pdf). The team's source code is kept in a separate private repository.

---

## Results

### Video model: pretrained CNN + LSTM

A pretrained CNN extracts a feature vector from each frame, and an LSTM models the sequence of frames over time. Four CNN backbones were trained and compared:

| CNN backbone + LSTM | Test accuracy | F1 (Real / Fake) |
|---|---|---|
| **EfficientNet-B1** | **96.6%** | 0.97 / 0.96 |
| RegNet_Y_16GF | 94.7% | 0.94 / 0.95 |
| EfficientNet-B2 | 90.4% | 0.91 / 0.90 |
| ResNet50 | 89.5% | 0.90 / 0.90 |

<p align="center">
  <img src="assets/efficientnet-b1-lstm-metrics.png" width="48%" />
  <img src="assets/efficientnet-b1-lstm-confusion-matrix.png" width="38%" />
</p>

### Image model: MobileNetV2 (transfer learning)

- Trained for 50 epochs.
- On the evaluation set, **1,248 of 1,314 images were classified correctly (≈95%)**.

<p align="center">
  <img src="assets/mobilenetv2-training-curves.png" width="45%" />
  <img src="assets/mobilenetv2-confusion-matrix.png" width="40%" />
</p>

---

## Data

### Videos

The video data totals **6,090 videos** from three public benchmarks:

- FaceForensics++
- Deepfake Detection Challenge (DFDC)
- Celeb-DF

Train/test splits were kept balanced between real and fake videos.

<p align="center"><img src="assets/dataset-split.png" width="75%" /></p>

**Pre-processing:**

1. Split each video into frames.
2. Detect and crop the face in each frame.
3. Discard frames with no face.
4. Save the first 150 face frames as a face-only clip, which becomes the input sequence for the LSTM.

<p align="center"><img src="assets/video-preprocessing.png" width="45%" /></p>

### Images

The image dataset was prepared by hand:

- Original photos of real people.
- Face-swapped versions of those photos, made with an online face-swap tool.

The split was 80/20 for train/test, with real and fake balanced 50/50.

---

## System

| Component | Stack |
|---|---|
| Video model | PyTorch: EfficientNet-B1 / B2, ResNet50, RegNet_Y_16GF feature extractors + LSTM |
| Image model | TensorFlow / Keras: MobileNetV2 |
| Model service | Flask (Python) |
| Website | Node.js (Express), MongoDB, MVC architecture |
| Mobile app | Flutter, Flask API, MongoDB |

**Features:**

- Drag-and-drop upload of videos and images.
- REAL/FAKE prediction with a confidence score.
- User accounts.
- Detection history, which users can keep private or make public.

<p align="center">
  <img src="assets/website-home.png" width="48%" />
  <img src="assets/website-check.png" width="48%" />
</p>
<p align="center">
  <img src="assets/app-welcome.png" width="22%" />
  <img src="assets/app-upload.png" width="22%" />
  <img src="assets/web-architecture-mvc.png" width="48%" />
</p>

---

## Team

**Team members:**

- Eman Mostafa Elsayed (team leader)
- Zeinab Mohy Tohamy
- Abdel Rahman Mostafa
- Fawzi Mohamed Fawzi
- **Samar Khalid Zidan**
- Munir Mohamed Atef

**Supervisors:**

- Prof. Tarek Moustafa Mahmoud
- Dr. Engy Elshafey

## References

- Rössler et al., *FaceForensics++: Learning to Detect Manipulated Facial Images*, ICCV 2019.
- Dolhansky et al., *The DeepFake Detection Challenge (DFDC) Dataset*, 2020.
- Li et al., *Celeb-DF: A Large-scale Challenging Dataset for DeepFake Forensics*, CVPR 2020.
- Tan & Le, *EfficientNet: Rethinking Model Scaling for CNNs*, ICML 2019.
- Sandler et al., *MobileNetV2: Inverted Residuals and Linear Bottlenecks*, CVPR 2018.
