# End-to-End Deep Learning for Autonomous Racing 🚗💨

![Status](https://img.shields.io/badge/Status-Work_in_Progress-yellow) ![Tech](https://img.shields.io/badge/Stack-PyTorch_|_OpenCV-blue)

## 🚧 Project Overview
This project focuses on developing a **Self-Driving Car** model using Deep Learning and Computer Vision techniques. The goal is to implement a **Convolutional Neural Network (CNN)** that maps raw pixels from a front-facing camera directly to steering commands.

This work is based on the seminal paper by NVIDIA: **"End to End Learning for Self-Driving Cars"** (Bojarski et al., 2016).

## 🎯 Objective
To train an autonomous agent capable of driving a vehicle within a simulation environment (Udacity Self-Driving Car Simulator) by learning from human driving behavior (**Behavioral Cloning**).

## 🛠️ Tech Stack & Tools
* **Deep Learning Framework:** PyTorch
* **Computer Vision:** OpenCV (for image preprocessing and augmentation)
* **Data Handling:** Pandas, NumPy
* **Simulation:** Udacity Self-Driving Car Simulator
* **Visualization:** Matplotlib

## 🗺️ Project Roadmap
I am currently building this project step-by-step. Below is the development plan:

- [x] **Phase 1: Research & Architecture Design**
    - Study the NVIDIA CNN architecture.
    - Analyze the input/output requirements for the model.
- [ ] **Phase 2: Data Collection**
    - Generate training data using the simulator (recording steering angles and camera images).
    - Collect recovery data (driving back from the edge of the track) to teach the model how to recover.
- [ ] **Phase 3: Data Preprocessing & Augmentation**
    - Implement image cropping (ROI selection).
    - Apply random flips, brightness adjustments, and shadow augmentation to improve model generalization.
- [ ] **Phase 4: Model Implementation**
    - Build the CNN architecture using `torch.nn`.
    - Define the Loss Function (MSE) and Optimizer (Adam).
- [ ] **Phase 5: Training & Validation**
    - Train the model on the collected dataset.
    - Monitor Training vs. Validation Loss to prevent overfitting.
- [ ] **Phase 6: Deployment & Testing**
    - Integrate the trained model with the simulator via Python SocketIO.
    - Test the car's performance in "Autonomous Mode".

## 🧠 Model Architecture (Planned)
The network will consist of:
1.  **Normalization Layer:** To handle input scaling.
2.  **Convolutional Layers:** 5 layers (3 with 5x5 kernels, 2 with 3x3 kernels) to extract features from the road.
3.  **Fully Connected Layers:** 3-4 layers to map features to the final steering angle (Regression).

---

### 📅 Current Status
*Currently working on **Phase 2: Data Collection**. The repository will be updated regularly with new code and training logs.*

---
*Developed by Emre Elmas - Computer Engineering Student @ Hacettepe University*