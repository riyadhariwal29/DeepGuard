# DeepGuard – Image-Based Deepfake Detection

## Project Overview
DeepGuard is a deep learning-based project that classifies face images as **REAL** or **FAKE**. It uses a custom Convolutional Neural Network (CNN) and MobileNetV2 transfer learning.

## Objectives
- Build an image-based deepfake detection model.
- Compare a custom CNN with MobileNetV2.
- Apply transfer learning and fine-tuning.
- Evaluate performance using classification metrics.
- Demonstrate predictions through an image-upload interface.

## Dataset
The project uses the **140K Real and Fake Faces** dataset from Kaggle.

A balanced subset of 14,000 images was used:
- Training: 10,000
- Validation: 2,000
- Testing: 2,000

Classes: FAKE (0) and REAL (1).

## Methodology
1. Dataset preparation.
2. Image resizing to 128 × 128 pixels.
3. RGB preprocessing and normalization.
4. Custom CNN baseline training.
5. MobileNetV2 transfer learning.
6. Fine-tuning and model evaluation.

## Technologies
Python · TensorFlow · Keras · NumPy · Matplotlib · Scikit-learn · Google Colab

## Results
**Final Fine-Tuned MobileNetV2 Test Accuracy: 78.90%**

Evaluation includes accuracy, precision, recall, F1-score and a confusion matrix.

## Project Features
- Real vs Fake face image classification.
- Custom CNN baseline.
- MobileNetV2 transfer learning and fine-tuning.
- Image-upload prediction demo.

## Limitations
- Supports image detection, not video detection.
- Performance depends on image quality and dataset diversity.
- Educational prototype; not a forensic verification tool.

## Future Scope
- Use larger and more diverse datasets.
- Explore advanced architectures.
- Improve model generalisation.
- Extend detection to videos.
- Develop a web application.

## Author
**Riya Dhariwal**  
BCA, Silver Oak University

## Dataset Source
[140K Real and Fake Faces – Kaggle](https://www.kaggle.com/datasets/xhlulu/140k-real-and-fake-faces)
## Project Results
### Baseline CNN

![Baseline CNN Accuracy](results/Baseline_CNN_Accuracy.png)

![Baseline CNN Loss](results/Baseline_CNN_Loss.png)

### Fine-Tuned MobileNetV2

![MobileNetV2 Accuracy](results/MobileNet_Finetuned_accuracy.png)

![MobileNetV2 Loss](results/MobileNet_Finetuned_loss.png)

### Final Evaluation

![Confusion Matrix](results/MobileNet_Confusion_Matrix.png)

![Classification Report](results/MobileNet_Finetuned_Evaluation.png)

### Live Demo

![DeepGuard Live Demo](screenshots/DeepGuard_Live_Demo.png)
### Live Demo
![DeepGuard Live Demo](DeepGuard_Live_Demo.png)
