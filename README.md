# esp32cam-lite-ov2640-
This project is an ESP32-CAM wireless camera web server.  It connects the AI Thinker ESP32-CAM to WiFi and creates a web page where you can view the camera feed and control camera settings from a phone or computer browser. An OLED display is not needed.
# ESP32 Camera Web Server

A working implementation of an ESP32-based camera web server using the AI Thinker camera module. This project creates a wireless camera that streams video over your local WiFi network.

## Features

- **WiFi Streaming**: Real-time camera feed accessible over WiFi
- **Web Interface**: Built-in web interface for viewing and controlling the camera
- **Multiple Camera Support**: Configured for AI Thinker module (can support other ESP32 camera boards)
- **PSRAM Support**: Optimized for boards with PSRAM for higher resolution and better performance
- **LED Flash Control**: Integrated LED flash functionality

## Hardware Requirements

- **ESP32 Camera Module**: AI Thinker ESP32-CAM (or compatible board with OV2640 camera)
- **PSRAM**: Recommended for UXGA resolution and high JPEG quality
- **USB to Serial Adapter**: For programming the ESP32
- **Micro USB Cable**: For power supply
- **WiFi Network**: For wireless connectivity
- **OLED or other display**: Not required. The camera is controlled through a web browser.

## Required Software and Libraries

- **Arduino IDE** (or another Arduino-compatible IDE)
- **ESP32 board package by Espressif Systems**
- `WiFi.h` (included with the ESP32 board package)
- `esp_camera.h` (included with the ESP32 board package)
- **Adafruit GFX Library**
- **Adafruit SSD1306**

The Adafruit display libraries are included by the sketch but no OLED display is required or used by this project.

## Project Structure

```
CameraWebServer_copy_/
├── CameraWebServer_copy_.ino       # Main sketch file
├── board_config.h                  # Camera model and pin configuration
├── camera_pins.h                   # Pin definitions for camera modules
├── camera_index.h                  # Web interface HTML/JavaScript
├── app_httpd.cpp                   # HTTP server implementation
├── partitions.csv                  # ESP32 partition scheme
└── ci.yml                          # CI configuration
```

## Setup Instructions

### 1. WiFi Configuration
Edit the WiFi credentials in `CameraWebServer_copy_.ino`:
```cpp
const char *ssid = "YourSSID";
const char *password = "YourPassword";
```

### 2. Camera Model Selection
Select your camera model in `board_config.h`. Currently configured for:
- `CAMERA_MODEL_AI_THINKER` (with PSRAM)

Other supported models are listed but commented out.

### 3. Partition Scheme
Ensure you select a partition scheme with at least 3MB APP space when flashing to the ESP32.

### 4. Upload
Use Arduino IDE with ESP32 board support installed:
1. Select appropriate board (ESP32 Wrover Module or similar)
2. Configure upload parameters
3. Compile and upload the sketch

## Access the Camera

Once programmed and connected to WiFi:
1. Open Arduino Serial Monitor to find the IP address
2. Navigate to `http://[ESP32_IP_ADDRESS]` in your web browser
3. View the live camera feed and adjust settings

## Pin Configuration

Camera pins are automatically configured based on the selected model in `board_config.h`. Check `camera_pins.h` for detailed pin mappings for your specific module.

## Notes

- **PSRAM Required**: UXGA resolution requires PSRAM. Lower resolutions work without it
- **Network**: Camera must be on the same WiFi network to stream video
- **Power Supply**: Ensure adequate power supply (2A recommended) to avoid brownout resets
- **Image Buffer**: Partial images will be transmitted if image exceeds buffer size

## References

- ESP32 Camera Module: Espressif ESP32-CAM
- Web Server: Built-in HTTP implementation
- Camera Driver: ESP camera driver with OV2640 sensor support


