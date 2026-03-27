# DC Fault Detection System with Edge AI (ESP32)

This repository contains the complete ML pipeline and edge-device firmware for detecting DC line faults (Open Circuit, Short Circuit, and Line-to-Ground) in real-time. It uses an ESP32 for current sensing and relay control, streaming data to a PC that runs a quantized TensorFlow Lite model for fault classification. 

## Structure

- `src/` - Python scripts for running inference, training, and data collection.
  - `main.py`: Real-time serial reading, anomaly detection via TFLite, and Telegram alerts. It controls a relay (via ESP32) for isolation.
  - `collect_data.py`: Gathers current readings over Serial and saves them to a CSV dataset.
  - `train_model.py`: Trains a Conv1D neural network on the sequential dataset.
- `firmware/` - ESP32 Arduino sketch for reading sensors and driving the load isolation relay.
- `models/` - Pre-trained TensorFlow Lite (.tflite) models ready for deployment.
- `data/` - Example dataset and arrays used during model training.
- `dashboard/` - Front-end templates for visual monitoring.

## Setup Requirements

1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Flash the ESP32 code located in `firmware/esp32_node/esp32_node.ino` using the Arduino IDE.
3. Verify your `COM` port and update it in `src/main.py` and `src/collect_data.py`.

## Running the Monitoring System

Run the main execution script to start listening to the ESP32 and predicting faults:
```bash
python src/main.py
```
This will automatically isolate the fault by turning off the relay and notify you via Telegram.
