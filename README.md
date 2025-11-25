# 🕳️ Pothole Detection Using YOLOv8

This project presents an efficient deep learning–based system for automatic pothole detection using the YOLOv8 object detection architecture. Traditional pothole detection approaches—such as manual inspection, vibration sensors, and classical image processing—often lack accuracy, scalability, and real-time capabilities. To address these limitations, this work employs YOLOv8 to detect potholes from 2D road images with high precision and robustness.

The model was trained in three phases: initial training (30 & 90 epochs, LR=0.01) followed by fine-tuning (105 epochs, LR=0.001, batch size=16) with early stopping. The final model achieved **0.788 precision**, **0.657 recall**, **0.746 mAP@0.5**, and **0.463 mAP@0.5:0.95**, outperforming YOLOv7 in overall detection performance.

This approach demonstrates a scalable and accurate solution for automated road-condition monitoring, supporting smarter transportation infrastructure management.

**Keywords:** Pothole Detection, Object Detection, Road Safety, YOLOv8, YOLOv7, Deep Learning
