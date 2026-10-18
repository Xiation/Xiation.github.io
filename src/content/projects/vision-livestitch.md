---
title: VISION-LIVESTITCH
description: >-
  VISION-LIVESTITCH is a project focused on creating orthomosaics, or performing continuous,
  real-time aerial image stitching. Designed to be computationally efficient, making it highly
  suitable for live transmission between an edge node (drone) and a Ground Control Station (GCS).
  The development of this project is geared towards ultimately serving as the backend
  microservices for a custom, hand-made GCS in the future.
techStack:
  - Python
  - FastAPI
  - OpenCV
  - SIFT
  - Sockets
links:
  - type: github
    href: https://github.com/BIMA-TAIL-SITTER/VISION-LIVESTITCH.git
order: 1
---

## Key Features & Architecture

### 1. Feature Detection & Extraction

Utilizes the SIFT (Scale-Invariant Feature Transform) algorithm for local frame-to-frame feature
detection and extraction, ensuring high accuracy when pairing image iterations.

### 2. Flexible Geometric Transformation (`Combiner.py`)

By default, relies on Affine Transformation for fast and constant camera angle-change
computations between frames. If the Affine matrix fails, the system falls back to a Localized
Improved Homography Estimation approach. Rather than heavy global optimization techniques (like
bundle adjustment), this program maintains geometric coherence and global tracking by multiplying
transformation matrices chronologically (chained approach).

### 3. Localized Feather Blending (`blending.py`)

Implements Localized Frame-to-Frame Feather Blending — transition blending (ROI Feather) is
calculated exclusively over the overlapping regions between local frames. The main advantage is a
drastic reduction in computational load, dropping the need for global blending arrays to support
true real-time capabilities.

### 4. Optional Geometry Correction (`geometry.py` & `utilities.py`)

An unrotation matrix computation corrects pitch, roll, and yaw when hardware orientation data
comes with IMU (telemetry) data — if absent, the visual frame-to-frame algorithmic computation
acts as the primary structural compass. Warp perspective & padding preserves scale integrity by
dynamically adjusting the coordinate boundary canvas during each warp iteration. Also includes
functions for GPS coordinate extraction via EXIF metadata.

### 5. Microservices Architecture & Live Transmission (`service.py`)

A prototype microservices architecture:

- **Backend API & Watcher** (`service.py`) — monitors incoming image availability and
  automatically stitches newly arrived images continuously via Threads / Background Tasks
  (powered by FastAPI).
- **Socket Receiver** (`receiver_socket.py`) — a listener interface (Socket) that receives
  incoming image packets from the airborne edge device.
- **Simulated Socket Sender** (`sender_socket_sim.py`) — a dummy sender program that simulates
  continuous image transmission from the drone (edge) to the GCS application.
