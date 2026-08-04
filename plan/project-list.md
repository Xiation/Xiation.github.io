LIST project (mix indonesian and english)

- Web-based GIS for Rejoagung village, Banyuwangi, East java
    Platform Web GIS interaktif untuk Desa Rejoagung (Banyuwangi), dibangun bareng Tim Geodesi & IT KKN-PPM UGM 2026. Mendigitalisasi hasil analisis spasial jadi peta yang bisa diakses
    perangkat desa dan warga — 5 modul peta (Aset & Fasum, Potensi Lahan & SDA, Aksesibilitas Sekolah, Perubahan Suhu Permukaan/LST, Kesehatan Vegetasi Kelapa) plus Analytics Dashboard,       
    semuanya zero-backend/zero-database (sementara), 100% client-side, static export ke Cloudflare Pages.

    Highlight teknis: render layer raster GeoTIFF (LST delta, kesehatan vegetasi) langsung di browser pakai georaster + custom pane Leaflet, network-analysis service-area buffer buat
    aksesibilitas sekolah, dan dashboard analytics dengan agregasi data runtime di client (tanpa API).

    Tech stack: Next.js 16 (App Router, static export) · React 19 · React-Leaflet 5 / Leaflet.js · Tailwind CSS v4 + shadcn/ui · Recharts · georaster + georaster-layer-for-leaflet + proj4 ·
    TypeScript · pnpm.

    link: www.petarejoagung.com (valid for 2 years)


- 📦 Warehouse System - CIHUY Team 🚀
A comprehensive, full-stack Warehouse Management System built for the Bootcamp STECHOQ program. This system is designed to streamline inventory tracking, manage storage distribution, and provide high-level visibility into warehouse operations.
✨ Key Features

📊 Advanced Analytics Dashboard: Real-time stock visualization with intuitive charts and dynamic filtering by warehouse and storage bins.
🏷️ Asset & Inventory Control: Comprehensive management of assets, categories, and supplier tracking.
🔄 Inbound & Outbound Tracking: Full audit trails for incoming and outgoing work orders, mapped precisely to unique physical asset labels.
📑 Excel Export Integration: One-click automated report generation for transaction logs.
🔐 Enterprise-Grade Security: Robust authentication flow utilizing JWT, Express-Session, and Passport.js for Google OAuth 2.0 integration.


🛠️ Tech Stack
Frontend (Client-Side)

Framework: Vue.js 3 (Composition API)
Build Tool: Vite (Super-fast dev server & bundler)
State Management: Pinia
Router: Vue Router
HTTP Client: Axios
Styling: Bootstrap 5 & Custom CSS

Backend (Server-Side)

Runtime: Node.js (ES Modules)
Framework: Express.js 5
Database: PostgreSQL
ORM: Sequelize
Authentication: - JWT (JSON Web Tokens - Access & Refresh Tokens)

Express-Session
Passport.js (Google OAuth 2.0 Integration)


Security & Logging: Helmet, Morgan, Bcryptjs

link: https://gitlab.com/bootcamp-stechoq/warehouse-system-cihuy

NOTE: for this warehouse managements system, please make the description of this project a bit shorter but not too short



- 🚁 VISION-LIVESTITCH: Aerial Live Image Stitching

VISION-LIVESTITCH is a project focused on creating orthomosaics or performing continuous, real-time aerial image stitching. This project is designed to be computationally efficient, making it highly suitable for live transmission between an edge node (drone) and a Ground Control Station (GCS).

The development of this project is geared towards ultimately serving as the backend microservices for a custom, hand-made GCS in the future.
✨ Key Features & Architecture
1. Feature Detection & Extraction

    Utilizes the SIFT (Scale-Invariant Feature Transform) algorithm for local frame-to-frame feature detection and extraction to ensure high accuracy when pairing image iterations.

2. Flexible Geometric Transformation (Combiner.py)

    By default, it relies on Affine Transformation for fast and constant camera angle-change computations between frames.
    Fallback Mechanism: If the Affine matrix fails, the system falls back to a Localized Improved Homography Estimation approach.
    Chained Matrix Multiplication: Rather than utilizing heavy and time-consuming global optimization techniques (such as bundle adjustment), this program maintains geometric coherence and global tracking by multiplying transformation matrices chronologically (chained approach).

3. Localized Feather Blending (blending.py)

    Implements Localized Frame-to-Frame Feather Blending, meaning the transition blending (ROI Feather) is calculated exclusively over the overlapping regions between local frames.
    The main advantage is a drastic reduction in computational load, dropping the need for global blending arrays to support true real-time capabilities.

4. Optional Geometry Correction (geometry.py & utilities.py)

    Unrotation Matrix: This module includes an unrotation matrix computation to correct pitch, roll, and yaw. This can be enabled if the hardware orientation data comes complete with IMU (telemetry) data. If IMU data is absent, the visual frame-to-frame algorithmic computation will act as the primary structural compass.
    Warp Perspective & Padding: Preserves the scale integrity by dynamically adjusting the coordinate boundary canvas (width × height) during each warp iteration.
    Various additional functions for GPS coordinate extraction (via EXIF metadata) are also included in the utilities module.

5. Microservices Architecture & Live Transmission (service.py)

This project introduces a prototype for a microservices architecture:

    Backend API & Watcher (service.py): Responsible for monitoring incoming image availability and automatically stitching newly arrived images continuously via Threads / Background Tasks (powered by FastAPI).
    Socket Receiver (receiver_socket.py): A listener interface (Socket) that receives incoming image packets from the airborne edge device.
    Simulated Socket Sender (sender_socket_sim.py): A dummy/gimmick sender program that simulates continuous image transmission from the drone (edge) to the GCS application.

    link: https://github.com/BIMA-TAIL-SITTER/VISION-LIVESTITCH.git


NOTE: please make the shorter summary as well for the vision live stitch


- Tail-Sitter UAV Ground Control Station (GCS) software
(description in progress)

- Computer Vision System for Autonomous Underwater Vehicle (AUV)
(description in progress)

- Colorimetry Software for edge color analysis
https://github.com/jakditstudio/coloGAMA.git
# coloGAMA

<div align="center">

![coloGAMA Logo](frontend/src/assets/logo.png)

**Advanced Colorimetry Analysis System for Chemical Identification**

A web-based RGB color analysis system powered by Raspberry Pi and computer vision for precise chemical identification through colorimetric measurements.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688.svg)](https://fastapi.tiangolo.com/)

[Features](#features) • [Hardware](#hardware-requirements) • [Installation](#installation) • [Usage](#usage) • [API](#api-documentation)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Software Stack](#software-stack)
- [Installation](#installation)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Authors](#authors)

---

## 🎯 Overview

**coloGAMA** is an image processing system designed for RGB color-based chemical identification. The system captures multiple images under controlled lighting conditions, performs colorimetric analysis, and generates comprehensive reports with RGB values and histograms.

This project integrates:
- **Hardware Design**: Custom camera setup with Raspberry Pi
- **Software Development**: Web-based interface for real-time analysis
- **System Integration**: Seamless communication between frontend and backend

### Key Capabilities

- 📸 **Automated Image Capture**: Sequential capture of 5 images with precise timing
- 🎨 **RGB Analysis**: Extract and analyze average RGB values from cropped regions
- 📊 **Histogram Generation**: Visualize color distribution across all channels
- 📄 **PDF Report Generation**: Comprehensive reports with images, histograms, and RGB data
- 🌐 **Web Interface**: User-friendly dashboard for control and visualization
- 📚 **History Management**: Browse, view, and download past analyses

---

## ✨ Features

### Core Functionality

- ✅ **Real-time Color Capture**: Automated capture with ArduCam camera module
- ✅ **RGB Value Extraction**: Precise average RGB calculation from defined regions
- ✅ **Multi-Channel Histograms**: Separate histogram analysis for R, G, B channels
- ✅ **PDF Report Generation**: Professional reports with embedded images and data
- ✅ **Responsive Web Interface**: Access from any device on the network
- ✅ **History Browser**: View and download all past analyses
- ✅ **LED Lighting Control**: NeoPixel LED ring for consistent illumination

### Technical Features

- 🔄 **Auto-start on Boot**: Services automatically start with Raspberry Pi
- 🖼️ **PDF.js Viewer**: In-browser PDF viewing with fallback to iframe
- 📱 **Mobile Responsive**: Works on tablets and mobile devices
- 🎯 **Image Cropping**: Focus on specific region of interest (160x360px)
- ⚡ **Fast Processing**: Results available in ~30 seconds
- 💾 **Persistent Storage**: All data saved locally with timestamps

---

## 🛠️ Hardware Requirements

### Main Components

| Component | Model/Spec | Purpose |
|-----------|-----------|---------|
| **SBC** | Raspberry Pi 5 (4GB RAM) | Main processing unit |
| **Camera** | ArduCam IMX519 (16MP) | High-resolution image capture |
| **Lighting** | NeoPixel LED Ring (7 LEDs) | Consistent illumination |
| **Power Supply** | 5V 3A USB-C | Power for Raspberry Pi |
| **Storage** | microSD Card (32GB+) | OS and data storage |

### Optional Components

- **Case**: Custom 3D-printed enclosure for camera and LED setup
- **Cooling**: Heatsink or fan for Raspberry Pi (recommended)
- **Display**: HDMI monitor for initial setup (optional after configuration)

### Wiring Diagram

```
Raspberry Pi GPIO Layout:
┌─────────────────────────────┐
│  GPIO 18 (Pin 12) → NeoPixel Data
│  5V Power       → NeoPixel VCC
│  GND            → NeoPixel GND
│  CSI Port       → ArduCam Ribbon Cable
└─────────────────────────────┘
```

---

## 💻 Software Stack

### Frontend
- **Framework**: React 18+
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **Charts**: Chart.js with react-chartjs-2
- **PDF Viewer**: react-pdf (PDF.js)
- **Build Tool**: Vite

### Backend
- **Framework**: FastAPI (Python 3.9+)
- **Image Processing**: OpenCV (cv2)
- **Camera Control**: Picamera2
- **Visualization**: Matplotlib
- **PDF Generation**: ReportLab
- **LED Control**: Adafruit NeoPixel
- **Server**: Uvicorn (ASGI)

### System
- **OS**: Raspberry Pi OS (64-bit, Debian-based)
- **Runtime**: Node.js 18+, Python 3.9+
- **Process Management**: systemd / custom bash scripts

---

## 🚀 Installation

### Prerequisites

1. **Raspberry Pi Setup**
   ```bash
   # Update system
   sudo apt update && sudo apt upgrade -y
   
   # Install system dependencies
   sudo apt install -y python3-pip python3-venv nodejs npm git
   ```

2. **Enable Camera**
   ```bash
   sudo raspi-config
   # Navigate to: Interface Options → Camera → Enable
   sudo reboot
   ```

### Backend Setup

```bash
# Clone repository
cd ~/Documents
git clone https://github.com/jakditstudio/coloGAMA.git
cd coloGAMA/backend

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install Python dependencies
pip install --upgrade pip
pip install fastapi uvicorn picamera2 opencv-python-headless matplotlib reportlab
pip install adafruit-circuitpython-neopixel

# Test camera
python -c "from picamera2 import Picamera2; print('Camera OK')"
```

### Frontend Setup

```bash
# Navigate to frontend
cd ~/Documents/coloGAMA/frontend

# Install dependencies
npm install

# Test build
npm run build
```

### Auto-Start Configuration

#### Option 1: Bash Scripts (Simple)

```bash
# Create start script
nano ~/start-cologama.sh
```

Paste this content:

```bash
#!/bin/bash

echo "Starting coloGAMA services..."

# Kill any existing processes first
sudo pkill -f "python main.py" 2>/dev/null
pkill -f "npm run dev" 2>/dev/null
sleep 2

# Start backend in background
echo "Starting backend..."
cd /home/admin/Documents/coloGAMA/backend
nohup sudo python main.py > /tmp/cologama-backend.log 2>&1 &
BACKEND_PID=$!
echo "Backend started with PID: $BACKEND_PID"

# Wait for backend to start
sleep 5

# Start frontend in background
echo "Starting frontend..."
cd /home/admin/Documents/coloGAMA/frontend
nohup npm run dev -- --host 0.0.0.0 > /tmp/cologama-frontend.log 2>&1 &
FRONTEND_PID=$!
echo "Frontend started with PID: $FRONTEND_PID"

# Save PIDs
echo $BACKEND_PID > /tmp/cologama-backend.pid
echo $FRONTEND_PID > /tmp/cologama-frontend.pid

echo "✓ coloGAMA services started!"
echo "Access at: http://localhost:5173"
```

```bash
# Make executable
chmod +x ~/start-cologama.sh

# Add to crontab for auto-start
crontab -e
# Add this line:
@reboot /home/admin/start-cologama.sh

# Create stop script
nano ~/stop-cologama.sh
```

Paste stop script content:

```bash
#!/bin/bash

echo "Stopping coloGAMA services..."

if [ -f /tmp/cologama-backend.pid ]; then
    BACKEND_PID=$(cat /tmp/cologama-backend.pid)
    sudo kill $BACKEND_PID 2>/dev/null
    rm /tmp/cologama-backend.pid
fi

if [ -f /tmp/cologama-frontend.pid ]; then
    FRONTEND_PID=$(cat /tmp/cologama-frontend.pid)
    kill $FRONTEND_PID 2>/dev/null
    rm /tmp/cologama-frontend.pid
fi

sudo pkill -f "python main.py" 2>/dev/null
pkill -f "npm run dev" 2>/dev/null

echo "✓ coloGAMA services stopped!"
```

```bash
chmod +x ~/stop-cologama.sh
```

#### Option 2: Systemd Services (Production)

See [docs/systemd-setup.md](docs/systemd-setup.md) for systemd configuration.

---

## 📖 Usage

### Starting the System

```bash
# Manual start
~/start-cologama.sh

# Or if using systemd
sudo systemctl start cologama-backend cologama-frontend
```

### Accessing the Interface

1. **On Raspberry Pi**:
   - Open Chromium browser
   - Navigate to: `http://localhost:5173`

2. **From Another Device**:
   - Find Raspberry Pi IP: `hostname -I`
   - Navigate to: `http://192.168.x.x:5173`

### Capturing Images

1. Click **"CAPTURE COLOR"** button on home page
2. Wait for 5 sequential captures (~30 seconds)
3. View results automatically displayed
4. Review RGB values, histograms, and captured images
5. Download PDF report if needed

### Viewing History

1. Navigate to **"History"** page
2. Filter by file type (All, PDFs, Images, Histograms)
3. Click **"View"** to preview files in browser
4. Click **"Download"** to save files locally

### Stopping the System

```bash
# Manual stop
~/stop-cologama.sh

# Or if using systemd
sudo systemctl stop cologama-backend cologama-frontend
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:8000
```

### Endpoints

#### `GET /`
Health check endpoint.

**Response:**
```json
{
  "message": "Colometry API is running!"
}
```

#### `POST /capture`
Trigger a new colorimetry capture sequence.

**Response:**
```json
{
  "message": "Colometry process completed successfully.",
  "pdf_url": "http://localhost:8000/files/pdf/output_20251219_123456.pdf",
  "captures": [
    {
      "capture_number": 1,
      "timestamp": "20251219_123456",
      "image_url": "/files/captures_image/captured_image_20251219_123456.jpg",
      "histogram_url": "/files/histogram/histogram_20251219_123456.png",
      "rgb_values": {
        "R": 203,
        "G": 177,
        "B": 214
      },
      "histogram_data": {
        "red": [/* 256 values */],
        "green": [/* 256 values */],
        "blue": [/* 256 values */]
      }
    }
    // ... 4 more captures
  ]
}
```

#### `GET /history`
Get list of all historical captures.

**Response:**
```json
{
  "pdfs": [
    {
      "name": "output_20251219_123456.pdf",
      "url": "http://localhost:8000/history/pdf/output_20251219_123456.pdf"
    }
  ],
  "images": [/* ... */],
  "histograms": [/* ... */]
}
```

#### `GET /files/{file_path}`
Serve static files (images, PDFs, histograms).

#### `GET /history/pdf/{filename}`
Get specific PDF file.

#### `GET /history/image/{filename}`
Get specific image file.

#### `GET /history/histogram/{filename}`
Get specific histogram file.

---

## 📁 Project Structure

```
coloGAMA/
├── backend/
│   ├── main.py                 # FastAPI server
│   ├── colometry.py            # Image capture & processing logic
│   ├── requirements.txt        # Python dependencies
│   └── history/                # Output directory
│       ├── captures_image/     # Captured images
│       ├── histogram/          # Histogram PNGs
│       └── pdf/                # Generated PDF reports
│
├── frontend/
│   ├── src/
│   │   ├── Components/
│   │   │   ├── Hero/           # Landing page
│   │   │   ├── Results/        # Results display
│   │   │   ├── NavBar/
│   │   │   │   └── History/    # History browser
│   │   │   └── Footer/
│   │   ├── App.jsx             # Main app component
│   │   ├── main.jsx            # Entry point
│   │   └── index.css           # Global styles
│   ├── package.json            # NPM dependencies
│   └── vite.config.js          # Vite configuration
│
├── start-cologama.sh           # Start script
├── stop-cologama.sh            # Stop script
├── README.md                   # This file
└── LICENSE                     # MIT License
```

---

## 📸 Screenshots

### Home Page
![Home Page](docs/screenshots/home.png)
*Landing page with capture button*

### Results Page
![Results Page](docs/screenshots/results.png)
*RGB values, captured images, and histograms*

### History Browser
![History Browser](docs/screenshots/history.png)
*Browse and view past analyses*

---

## 🐛 Troubleshooting

### Camera Not Detected

```bash
# Check camera connection
vcgencmd get_camera

# Should output: supported=1 detected=1

# Test with libcamera
libcamera-hello
```

### Permission Denied Errors    

```bash
# Add user to required groups
sudo usermod -aG video,gpio,i2c $USER

# Reboot to apply
sudo reboot
```

### LED Not Working

```bash
# Check GPIO permissions
sudo chown root:gpio /dev/gpiomem
sudo chmod g+rw /dev/gpiomem

# Run backend with sudo
sudo python main.py
```

### Port Already in Use

```bash
# Find and kill process on port 8000
sudo lsof -ti:8000 | xargs kill -9

# Find and kill process on port 5173
lsof -ti:5173 | xargs kill -9
```

### Frontend Won't Start

```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### View Logs

```bash
# Backend logs
tail -f /tmp/cologama-backend.log

# Frontend logs
tail -f /tmp/cologama-frontend.log
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 for Python code
- Use ESLint for JavaScript code
- Write descriptive commit messages
- Add comments for complex logic
- Update documentation for new features

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

- **Abyan Raditya Raka Pasha** - [Xiation](https://github.com/Xiation)
- **Dzaky Radhitya Abimanyu** - [dzakyradithyaa](https://github.com/dzakyradithyaa)

### Acknowledgments

- Raspberry Pi Foundation for hardware support
- ArduCam for camera modules
- FastAPI and React communities
- OpenCV contributors

---

## 📞 Support

For support, email abyanradityarakapasha@mail.ugm.ac.id or open an issue on GitHub.

---

## 🗺️ Roadmap

- [ ] Machine learning for chemical classification
- [ ] Multi-language support
- [ ] Cloud storage integration
- [ ] Mobile app version
- [ ] Real-time video streaming
- [ ] Database integration (PostgreSQL)
- [ ] User authentication
- [ ] Batch processing mode
- [ ] Export to CSV/Excel
- [ ] Calibration wizard

---

<div align="center">

**Made with ❤️ for Chemical Analysis**

</div>