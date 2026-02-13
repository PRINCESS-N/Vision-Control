# Vision-Control System

An intelligent robotics system that combines computer vision with IoT actuation for real-time face tracking and servo control.

## 🚀 Overview

This distributed system enables a PC to track human faces using advanced computer vision techniques and control servo motors remotely through MQTT messaging. The system consists of two main components:

- **Vision Engine** (PC): Face detection, recognition, and tracking
- **Edge Controller** (ESP8266): Servo motor control based on vision commands

## ✨ Features

- **Real-time Face Tracking**: Advanced face detection and recognition using MediaPipe and ArcFace
- **MQTT Communication**: Reliable messaging between vision and control components
- **Web Dashboard**: Live monitoring and visualization system
- **Modular Architecture**: Clean separation between vision processing and actuation
- **Cross-platform**: Works on Windows, macOS, and Linux

## 🛠️ Technology Stack

### Vision Engine
- **Python 3.11+**
- **OpenCV**: Computer vision processing
- **MediaPipe**: Face detection and landmark extraction
- **ArcFace**: Face recognition and embedding
- **Paho-MQTT**: MQTT client communication

### Edge Controller
- **ESP8266**: WiFi-enabled microcontroller
- **Arduino IDE**: Firmware development
- **PubSubClient**: MQTT communication
- **ArduinoJson**: JSON data handling

## 📋 Prerequisites

### Hardware Requirements
- ESP8266 development board (NodeMCU recommended)
- SG90 or compatible servo motor
- Micro-USB cable
- Jumper wires
- PC with webcam

### Software Requirements
- Python 3.11 or higher
- Arduino IDE 2.0+
- Internet connection for MQTT broker access

## 🚀 Quick Start

### 1. Clone and Setup Environment

```bash
git clone https://github.com/PRINCESS-N/Vision-Control.git
cd Vision-Control
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download Face Recognition Model

```bash
mkdir -p models
curl -L -o models/embedder_arcface.onnx "https://github.com/yakhyo/facial-analysis/releases/download/v0.0.1/w600k_r50.onnx"
```

### 4. Enroll Target Face

```bash
python src/enroll.py
```

Follow the prompts to capture face samples for the target person.

### 5. Configure ESP8266

1. Open `src/esp8266_servo.ino` in Arduino IDE
2. Update WiFi credentials:
   ```cpp
   const char* ssid = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";
   ```
3. Install required libraries:
   - PubSubClient by Nick O'Leary
   - ArduinoJson by Benoit Blanchon
4. Upload firmware to ESP8266

### 6. Run the System

```bash
python src/face_locking.py
```

## 🔧 Configuration

### MQTT Settings
- **Broker**: `157.173.101.159`
- **Command Topic**: `robotics/culers11/servo`
- **Event Topic**: `robotics/culers11/events`

### Hardware Connections
```
Servo → ESP8266
- Brown/Black → GND
- Red → VIN (5V)
- Orange/Yellow → D4 (GPIO2)
```

## 📊 Data Format

### Command Message (PC → ESP8266)
```json
{
  "angle": 90,
  "nose_x": 320.5,
  "timestamp": 1640995200
}
```

### Event Message (ESP8266 → PC)
```json
{
  "status": "moved",
  "angle": 90,
  "timestamp": 1640995200
}
```

## 🌐 Web Dashboard

Access the real-time dashboard at `http://157.173.101.159:9335` to monitor:
- Face tracking status
- Servo position
- System events
- Performance metrics

## 📁 Project Structure

```
Vision-Control/
├── src/
│   ├── enroll.py              # Face enrollment script
│   ├── face_locking.py        # Main vision tracking
│   └── esp8266_servo.ino      # ESP8266 firmware
├── models/
│   └── embedder_arcface.onnx  # Face recognition model
├── data/
│   └── db/                    # Face database
├── dashboard/
│   └── index.html             # Web dashboard
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## 🎮 Controls

### Vision Engine
- `q`: Quit application
- `r`: Reload face database
- `s`: Save current frame

### Debug Mode
Enable verbose logging by setting environment variable:
```bash
export DEBUG=1
python src/face_locking.py
```

## 🔍 Troubleshooting

### Common Issues

**Face not detected**
- Ensure proper lighting conditions
- Check webcam permissions
- Verify face enrollment was successful

**MQTT connection failed**
- Confirm internet connectivity
- Verify broker IP address
- Check firewall settings

**Servo not responding**
- Verify hardware connections
- Check ESP8266 power supply
- Monitor serial output for errors

### Debug Commands

```bash
# Test MQTT connection
python -c "import paho.mqtt.client as mqtt; client=mqtt.Client(); client.connect('157.173.101.159'); print('MQTT OK')"

# Check webcam
python -c "import cv2; cap=cv2.VideoCapture(0); print('Camera OK' if cap.isOpened() else 'Camera Failed')"
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is part of the Intelligent Robotics course assignment. Please refer to the course guidelines for usage terms.

## 📞 Support

For technical support or questions:
- Check the troubleshooting section above
- Review the Arduino IDE serial monitor
- Monitor the Python console output

---

**Intelligent Robotics - Phase 1**  
*Team ID: culers11*
