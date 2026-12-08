# Smart Walking Cane - ME305: Mechatronic Systems

An assistive mechatronic walking cane built around an ESP32 microcontroller to help visually impaired individuals navigate safely. Developed as a course project for ME305: Mechatronic Systems at the Department of Mechanical Engineering, NITK Surathkal.

## Key Features

- Obstacle Detection: Uses an HC-SR04 ultrasonic sensor (40 kHz) mounted near the cane tip to detect forward obstacles within 50 cm (readings outside 2 to 400 cm are filtered out).
- Multi-Modal Alerts: Triggers three alerts together when an obstacle is within 50 cm:
  - Auditory: Active piezo buzzer
  - Haptic: Coin vibration motor on the handle
  - Visual: RGB LED (Blue on boot, Green when clear, Red on alert)
- Offline Wi-Fi Dashboard: The ESP32 creates a local Wi-Fi network named SmartCane-NITK and hosts a live dashboard at http://192.168.4.1 without needing internet.
- GPS Telemetry: Uses a Ublox NEO-6M GPS module over UART2 (9600 baud) to stream satellite count, fix status, and coordinates to the dashboard.
- Power Supply: Powered by two 18650 Li-ion cells in series (7.4 to 8.4 V) in a bridged 4-slot L18650X4 holder, controlled by an SPST switch and regulated to 5.0 V via an LM7805 regulator.

## Pin Connections

- 2x 18650 Battery Pack: Positive through SPST switch to LM7805 IN, Negative to Common GND
- LM7805 Regulator: IN from switch, GND to Common GND, OUT to +5V power rail
- ESP32 Dev Module: VIN to +5V rail, GND to Common GND
- HC-SR04 Ultrasonic Sensor: VCC to +5V, GND to GND, TRIG to GPIO 5, ECHO to GPIO 18
- NEO-6M GPS Module: VCC to +5V, GND to GND, TX to GPIO 16 (RX2), RX to GPIO 17 (TX2)
- Active Piezo Buzzer: Positive to GPIO 19, Negative to GND
- Coin Vibration Motor: Positive to GPIO 21, Negative to GND
- RGB LED (Common Cathode): R, G, B to GPIO 22, 23, 25 (via 220 Ohm resistors), Cathode to GND

Power Safety Note: Only 2 cells are installed in the 4-slot L18650X4 series holder, with one jumper wire bridging the two empty slots to keep the output at 7.4 to 8.4 V. Keep the SPST battery switch OFF whenever Micro-USB is plugged in.

## How to Use

1. Disconnect the Micro-USB cable and turn the SPST switch ON.
2. Wait for the RGB LED to flash Blue and settle on steady Green.
3. Connect a phone or laptop to the Wi-Fi network SmartCane-NITK.
4. Open http://192.168.4.1 in a browser to view live distance, alert status, and GPS telemetry.

## Repository Files

- Smart_Walking_Cane.ino - ESP32 Arduino code for obstacle sensing, alerts, GPS parsing, and the Wi-Fi web dashboard.
- Smart_Walking_Cane___ME305_Project.pdf - Complete ME305 project report with methodology, pin mapping, BOM, equations, circuit diagram, and test results.

## Project Team (NITK Surathkal)

- T Venika Chowdary (241ME258)
- Thrisha (241ME218)
- Vathsala V (241ME264)
- Shreeya (241ME253)
- Sripurna (241ME256)
