# Jetson Nano People Analytics

Real-time human detection, counting, and tracking pipeline built on Jetson Nano using:

- YOLOv5
- CSI Camera
- CUDA GPU inference
- GStreamer
- OpenCV
- Centroid Tracking

## Features

- Human-only detection
- Real-time people counting
- Persistent tracking IDs
- CSI camera support
- Automated startup pipeline
- GPU acceleration on Jetson Nano

## Pipeline

CSI Camera
→ GStreamer
→ v4l2loopback
→ YOLOv5
→ Human Detection
→ Counting
→ Tracking

## References
- YOLOv5 by Ultralytics
- ByteTrack by ifzhang
