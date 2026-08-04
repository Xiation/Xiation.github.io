---
title: Colorimetry Software for edge color analysis
description: >-
  coloGAMA — Advanced Colorimetry Analysis System for Chemical Identification. A web-based RGB
  color analysis system powered by Raspberry Pi and computer vision for precise chemical
  identification through colorimetric measurements. Captures multiple images under controlled
  lighting, performs colorimetric analysis, and generates comprehensive PDF reports with RGB
  values and histograms.
techStack:
  - Raspberry Pi 5
  - ArduCam IMX519
  - React
  - Tailwind CSS
  - Chart.js
  - FastAPI
  - OpenCV
  - Picamera2
links:
  - type: github
    href: https://github.com/jakditstudio/coloGAMA.git
status: done
order: 4
---

**coloGAMA** is an image processing system designed for RGB color-based chemical identification.
The system captures multiple images under controlled lighting conditions, performs colorimetric
analysis, and generates comprehensive reports with RGB values and histograms. Integrates custom
Raspberry Pi camera hardware, a web-based interface for real-time analysis, and seamless
communication between frontend and backend.

## Key Features

- **Automated Image Capture** — sequential capture of 5 images with precise timing, ArduCam
  camera module.
- **RGB Analysis** — extract and analyze average RGB values from cropped regions of interest.
- **Multi-Channel Histograms** — separate histogram analysis for R, G, B channels.
- **PDF Report Generation** — comprehensive reports with embedded images, histograms, and RGB
  data.
- **History Browser** — browse, view, and download past analyses.
- **LED Lighting Control** — NeoPixel LED ring for consistent illumination across captures.

## Hardware

Raspberry Pi 5 (4GB RAM) as the main processing unit, ArduCam IMX519 (16MP) for high-resolution
capture, a NeoPixel LED ring (7 LEDs) for consistent illumination, and a custom 3D-printed
enclosure for the camera and LED setup.

## Software Stack

**Frontend:** React, Tailwind CSS, React Router, Chart.js (react-chartjs-2), react-pdf (PDF.js),
Vite.

**Backend:** FastAPI (Python), OpenCV, Picamera2, Matplotlib, ReportLab, Adafruit NeoPixel,
Uvicorn.

**System:** Raspberry Pi OS (64-bit, Debian-based), systemd / bash scripts for auto-start on boot.
