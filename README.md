Underpass Water Logging Detection System
Overview
This project implements an IoT-based solution to monitor water levels in underpasses during heavy rainfall. The system ensures safety by activating alarms, controlling gates and pumps, and updating real-time water level data to Firebase. A React-based dashboard visualizes the data for easy monitoring and decision-making.

Features
Real-Time Water Level Monitoring: Uses a water level sensor connected to an ESP32 to measure water levels in real-time.
Automatic Alert System: Activates a buzzer when water levels exceed a critical threshold (e.g., 60 cm).
Gate and Pump Control: Automatically closes the underpass gate and activates a water pump to drain water.
Data Visualization: Real-time and historical water level data displayed on a React dashboard with charts and filters.
Firebase Integration: Stores water level data with timestamps for analysis and monitoring.
Technology Stack
Hardware: ESP32, water level sensor, relays, buzzer, water pump.
IoT Protocols: Wi-Fi for ESP32 connectivity.
Backend: Firebase Realtime Database for storing and retrieving data.
Frontend: React for the dashboard interface.
Programming Languages: C++ (Arduino), JavaScript (React).
How It Works
Water Level Measurement: The water level sensor measures water depth and sends analog readings to the ESP32.
Data Processing: The ESP32 processes sensor data, tracks the highest and lowest water levels, and applies thresholds for actions like activating alarms or pumps.
Firebase Integration: Real-time data is uploaded to Firebase Realtime Database with timestamps.
Alerts and Automation:
Activates a buzzer when water exceeds critical levels.
Closes gates and turns on pumps to prevent waterlogging.
Visualization: The React dashboard visualizes water levels (current, highest, and lowest) and allows users to filter data by daily, weekly, or monthly views.
Installation and Setup
Prerequisites:
Install the latest version of Arduino IDE.
Install the following libraries: Firebase ESP32 Client, NTP Client, WiFi.h, ESP32 board drivers in Arduino IDE.
Set up a React environment for the dashboard.
Hardware Setup: Connect the water level sensor, relays, and buzzer to ESP32 as per the hardware connections.
Code Configuration: Replace placeholder credentials with your Wi-Fi and Firebase project details in the main.ino file.
Firebase Realtime Database Structure: Ensure your database structure matches the project requirements.
