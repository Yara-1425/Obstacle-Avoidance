# Real-Time Obstacle Avoidance System

A computer vision project designed to detect and avoid obstacles in real-time using **YOLOv8**, aimed at enhancing safety and enabling autonomous navigation.

## Objective
The primary goal is to create an intelligent "eye" that scans the environment through a camera to identify obstacles. By providing precise, real-time feedback on object positions, the system empowers the user (or a robot) to navigate safely and **avoid obstacles** before any contact occurs.

## Why YOLOv8?
I chose **YOLOv8** for this project due to its exceptional performance:
*   **Real-Time Speed:** Optimized for high-speed inference, which is critical for reactive obstacle avoidance.
*   **High Accuracy:** Delivers reliable bounding box detection in dynamic environments.
*   **Color Preservation:** Unlike traditional methods that require grayscale conversion, YOLOv8 performs best with **RGB (color) images**. Keeping the original color data allows the model to utilize full visual features for superior detection reliability.

## Performance
*   **Confidence Thresholding:** Configured to filter out low-confidence detections, ensuring high precision.

## 📊 Output
<img width="1252" height="633" alt="cv_ex" src="https://github.com/user-attachments/assets/0d1cb272-5453-413c-8fea-530ff51b4702" />


## note
 Install the required dependencies:
   ```bash
  py -m pip install ultralytics opencv-python
