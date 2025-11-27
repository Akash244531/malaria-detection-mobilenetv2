Malaria Cell Detection using MobileNetV2

This project implements a deep learning model based on MobileNetV2 to classify microscopic blood smear images as Parasitized or Uninfected. The goal is to provide an efficient and lightweight malaria detection system using transfer learning, enabling fast and reliable classification even on low-resource devices.

The dataset consists of labeled microscopic cell images, which were preprocessed through resizing, normalization, and augmentation to improve model robustness. MobileNetV2 is used as the feature extractor, followed by custom classification layers for binary prediction. The model was trained and evaluated on separate sets of images, achieving high accuracy in identifying infected cells.

The project includes scripts for preprocessing, training, evaluation, and visualization of results such as accuracy and loss curves. The trained model demonstrates strong performance and can be extended for mobile deployment using TensorFlow Lite or integrated into diagnostic tools.

This repository provides an end-to-end pipeline suitable for academic, research, and healthcare-focused machine learning applications involving medical image analysis.
