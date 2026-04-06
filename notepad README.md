# YOLO Object Detection Pipeline 

## Overview

This project implements an end-to-end object detection pipeline using YOLOv8.

## Features

* Dataset preparation (YOLO format)
* GPU training (RTX 3050)
* Model evaluation using mAP metrics
* Inference on images
* JSON structured output generation

## Model Details

* Model: YOLOv8s
* Epochs: 20
* Image Size: 640

## Results

* mAP50: 0.80
* Precision: 0.69
* Recall: 0.78

### Class-wise Performance

* forklift: 0.90
* traffic_cone: 0.98
* person: 0.83
* pallet_lifter: 0.48

## How to Run

### Train

yolo detect train model=yolov8s.pt data=data.yaml epochs=20 imgsz=640 device=0

### Predict

yolo detect predict model=runs/detect/train4/weights/best.pt source=dataset/images/val

## Tech Stack

* Python
* PyTorch
* Ultralytics YOLOv8

## Dataset

Dataset sourced from Roboflow:
https://universe.roboflow.com/iit-palakkad-oyaqj/congestion-point-detection

## Author

Dhina
