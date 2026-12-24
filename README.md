# Digital Twin for Solar Power Plant

**Monitor · Simulate · Optimize**

A web dashboard that compares the power a solar setup produces with the
power its digital twin expects, and flags possible problems.

## Features
- Live readings from an ESP32 over local Wi-Fi, no database needed
- Actual vs expected power for 3 panels
- Alerts for low output, overheating, smoke and abnormal tilt or vibration
- Suggested actions and CSV download
- Demo version with simulated data

## Sensors
3 voltage sensors, 3 current sensors, DS18B20, DHT22, MPU6050, smoke sensor, BH1750

## Files
- `Solar_Digital_Twin_Dashboard.html`: dashboard for the ESP32
- `Solar_Digital_Twin_Demo.html`: simulated demo
- `ESP32_Solar_Twin.ino`: ESP32 code

## Status
The dashboard has been tested with sample data. The ESP32 code has not yet
been compiled or tested on hardware.
