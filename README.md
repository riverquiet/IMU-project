# IMU Data Collection Project with ESP32 and MPU6050

## Overview

This project aims to build a complete IMU (Inertial Measurement Unit) data collection platform for future research in:

- Human Activity Recognition (HAR)
- Gait Analysis
- Edge AI
- TinyML
- Wearable Sensing
- Motion Classification (Standing, Walking, Running)

The system collects raw motion data from an MPU6050 sensor using an ESP32 microcontroller, stores the data either directly to a computer or in onboard flash memory, and exports the data into CSV format for later analysis using Python.

The long-term goal is to create a wearable sensing platform that can support machine learning, TinyML, and Edge AI applications.

---

# System Architecture

```text
MPU6050
   ↓
ESP32
   ↓
Raw IMU Data
   ↓
+----------------------+
|  Serial Streaming    |
|  (Standing/Walking)  |
+----------------------+
           OR
+----------------------+
|  LittleFS Logging    |
|  (Running)           |
+----------------------+
   ↓
Python
   ↓
CSV Dataset
   ↓
Data Analysis / ML
```

---

# Hardware Components

## ESP32

The ESP32 serves as the central sensing and data acquisition platform.

Responsibilities:

- Sensor communication
- Data sampling
- Timestamp generation
- Flash storage management
- Serial communication
- Data export

Typical resources:

```text
Flash Memory: 4 MB
RAM: ~320 KB
LittleFS Storage: ~1.4 MB
```

---

## MPU6050

The MPU6050 is a 6-axis IMU.

### Accelerometer

Measures:

```text
ax
ay
az
```

Units:

```text
m/s²
```

### Gyroscope

Measures:

```text
gx
gy
gz
```

Units:

```text
rad/s
```

or

```text
deg/s
```

depending on configuration.

---

## Battery Power

Battery power enables:

- Running experiments
- Outdoor testing
- Wearable sensing applications
- Cable-free motion data collection

---

## 3D Printed Enclosure

A custom 3D printed enclosure will be designed to:

- Securely hold the ESP32
- Mount the MPU6050
- Protect electronics during running tests
- Improve repeatability of sensor placement

Potential mounting locations:

- Shoe
- Ankle
- Waist
- Wrist

Future improvements:

- Battery compartment integration
- Waterproof enclosure
- Modular sensor mounting system

---

# Software Components

## Arduino IDE

Used for:

- Firmware development
- Compilation
- Uploading code
- Serial debugging

Libraries:

```cpp
Adafruit_MPU6050
Adafruit_Sensor
Wire
LittleFS
```

---

## Python

Used for:

- Serial communication
- Dataset download
- CSV generation
- Data visualization
- Machine learning preprocessing

Typical libraries:

```python
pyserial
numpy
pandas
matplotlib
scipy
```

---

## MIT App Inventor

MIT App Inventor is being explored as a lightweight mobile application platform.

Potential features:

- Bluetooth connection to ESP32
- Start/Stop data collection
- Sensor status monitoring
- Real-time IMU visualization
- Dataset download
- Experiment labeling

Future workflow:

```text
ESP32
   ↓
Bluetooth
   ↓
MIT App Inventor App
   ↓
CSV Export
   ↓
Cloud / Local Storage
```

Benefits:

- Rapid mobile application development
- No advanced Android programming required
- Useful for field testing and demonstrations

---

# Data Collection Modes

The firmware supports two operating modes.

---

## Mode 1: Serial Streaming

```cpp
#define MODE_SERIAL_STREAM 1
```

Purpose:

```text
Standing
Walking
Indoor experiments
```

Workflow:

```text
ESP32 boot
↓
MPU6050 initializes
↓
Sample at 100 Hz
↓
Stream data through Serial
↓
Python saves CSV in real time
```

Advantages:

- Unlimited recording time
- Immediate visualization
- Easy debugging

Disadvantages:

- Requires USB connection
- Not suitable for running

---

## Mode 2: LittleFS Logging

```cpp
#define MODE_SERIAL_STREAM 0
```

Purpose:

```text
Running
Outdoor testing
Battery-powered experiments
```

Workflow:

```text
ESP32 boot
↓
Initialize LittleFS
↓
Delete old CSV
↓
Create new CSV
↓
Record IMU data
↓
Store data in onboard flash
↓
Stop recording
↓
Wait for EXPORT command
↓
Python downloads dataset
```

Advantages:

- No USB cable required
- Suitable for wearable sensing

Disadvantages:

- Limited storage capacity
- Requires export step

---

# Compile-Time Mode Selection

The firmware uses:

```cpp
#if MODE_SERIAL_STREAM
```

This is a compile-time selection mechanism.

When:

```cpp
#define MODE_SERIAL_STREAM 1
```

only Serial Streaming code is compiled.

When:

```cpp
#define MODE_SERIAL_STREAM 0
```

only LittleFS Logging code is compiled.

After changing the mode, the firmware must be re-uploaded.

---

# Dataset Format

Raw IMU data is stored as:

```csv
time_ms,ax,ay,az,gx,gy,gz,temp_c
```

Example:

```csv
12,0.034,-0.015,9.812,0.021,-0.012,0.007,28.4
22,0.029,-0.010,9.805,0.018,-0.011,0.006,28.4
32,0.031,-0.013,9.809,0.020,-0.010,0.008,28.5
```

---

# Why Store Raw Data?

The project intentionally stores only raw IMU data.

Not stored:

```text
step count
cadence
velocity
motion magnitude
activity labels
```

Reason:

All of these features can be computed later from the raw IMU data.

Benefits:

```text
Reusable datasets
Algorithm flexibility
Future ML training
Future TinyML deployment
```

This follows common research practice.

---

# Sampling Configuration

Current configuration:

```cpp
sampleInterval = 10 ms
```

Result:

```text
100 Hz
```

sampling frequency.

Meaning:

```text
100 samples per second
```

---

# Storage Estimation

A raw IMU CSV row typically occupies:

```text
70–110 bytes
```

At:

```text
100 Hz
```

storage usage is approximately:

```text
7–11 KB/s
```

---

## ESP32 LittleFS Capacity

Measured:

```text
~1.4 MB
```

Theoretical recording duration:

```text
1.4 MB / 8 KB/s
≈ 175 seconds
≈ 3 minutes
```

of raw IMU CSV data.

---

# Current File Management Strategy

Current filename:

```text
/imu_log.csv
```

At every boot:

```cpp
LittleFS.remove(filename);
```

Behavior:

```text
Delete previous dataset
Create new dataset
Record experiment
```

This ensures:

```text
One experiment
=
One clean dataset
```

without mixing data from previous runs.

---

# Python Export Workflow

After recording:

```text
ESP32 connected to PC
↓
Python sends EXPORT command
↓
ESP32 transmits CSV
↓
Python saves dataset
```

Example:

```text
===EXPORT_START===
time_ms,ax,ay,az,gx,gy,gz,temp_c
...
===EXPORT_END===
```

---

# Future Development

## Phase 1

Dataset Collection

- Standing
- Walking
- Running

---

## Phase 2

Signal Processing

- Filtering
- Step Detection
- Cadence Estimation
- Motion Segmentation

---

## Phase 3

Machine Learning

- Activity Classification
- Walking vs Running Detection
- Gait Feature Extraction

---

## Phase 4

Edge AI

- TinyML Deployment
- On-device Inference
- Real-time Motion Recognition
- Wearable AI Applications

---

# Project Outcome

This project establishes a complete embedded sensing pipeline:

```text
MPU6050
↓
ESP32
↓
Raw IMU Logging
↓
LittleFS / Serial
↓
Python
↓
CSV Dataset
↓
Machine Learning
↓
Edge AI
```

The resulting platform provides a foundation for future research in:

- Embedded Systems
- Wearable Computing
- IoT Sensing
- TinyML
- Edge AI
- Human Activity Recognition
- Gait Analysis