
# Laundry Machine Monitor

An ESP32-based IoT system that monitors washing machine activity using vibration data. The system detects when a laundry cycle starts and finishes, displays its current status locally, and sends telemetry to a ThingSpeak cloud dashboard over a secure MQTT connection.

## Features

- **Vibration monitoring:** Uses an MPU6050 accelerometer to measure washing machine vibrations.
- **Automatic cycle detection:** Identifies machine activity using a vibration threshold and a three-state finite state machine.
- **OLED display:** Displays the current machine status and monitoring information.
- **Adjustable threshold:** Uses a potentiometer to adjust the vibration sensitivity.
- **Completion notification:** Activates a buzzer when a laundry cycle finishes.
- **LED indicators:** Provides visual feedback for machine status and errors.
- **Cloud monitoring:** Publishes sensor readings and machine status to ThingSpeak using MQTT over TLS.
- **Offline buffering:** Temporarily stores telemetry in a RAM-based FIFO buffer during network interruptions and publishes it after reconnection.
- **Hardware security:** Uses an ATECC608A secure element for telemetry signing support.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 development board | Main controller and Wi-Fi communication |
| MPU6050 accelerometer | Measures machine vibration |
| OLED display | Displays machine status |
| Potentiometer | Adjusts vibration threshold |
| LEDs | Visual status indicators |
| Buzzer | Cycle completion notification |
| ATECC608A secure element | Cryptographic signing support |

## Hardware Connections

The following connections are confirmed:

| Component | ESP32 Connection |
|---|---|
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| MPU6050 I2C address | 0x68 |
| Potentiometer output | GPIO 34 |
| ATECC608A I2C address | 0x60 |

The MPU6050 and ATECC608A share the I2C bus. Check the firmware configuration for the remaining OLED, LED, and buzzer pin assignments before wiring.

## How It Works

1. The MPU6050 continuously measures acceleration.
2. The ESP32 calculates the magnitude of acceleration and evaluates vibration over a rolling window of samples.
3. The firmware compares vibration levels against the configured threshold.
4. A finite state machine tracks the laundry machine:
   - **IDLE:** No active laundry cycle detected.
   - **RUNNING:** Sustained vibration indicates an active cycle.
   - **DONE:** The machine has remained sufficiently quiet for the configured completion period.
5. The OLED and LEDs provide local status feedback.
6. When a cycle completes, the buzzer plays a notification.
7. Telemetry is published to ThingSpeak for remote monitoring.

## Software Requirements

- Arduino IDE
- ESP32 Arduino board support package
- ThingSpeak account and channel
- Wi-Fi network
- Required Arduino libraries used by the firmware:
  - Adafruit MPU6050
  - Adafruit Unified Sensor
  - PubSubClient
  - SparkFun ATECCX08A Arduino Library
  - Additional libraries included by the source code

Use the library dependencies and versions specified by the project source when available.

## Installation and Setup

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

### 2. Configure credentials

Create the required `secrets.h` file using the project's configuration template.

Configure:

- Wi-Fi SSID and password
- ThingSpeak channel ID
- ThingSpeak MQTT username and password
- Required ThingSpeak TLS root certificate

**Do not commit `secrets.h`, Wi-Fi passwords, or MQTT credentials to GitHub.**

### 3. Configure ThingSpeak

1. Create a ThingSpeak account.
2. Create a new channel.
3. Enable the eight telemetry fields used by the firmware.
4. Configure the MQTT credentials for the channel.
5. Add the channel ID and MQTT credentials to your local configuration.

The firmware publishes to:

```text
channels/<CHANNEL_ID>/publish
```

The MQTT connection uses TLS on port `8883`.

### 4. Connect the hardware

Wire the ESP32 to the sensors and peripherals using the pin assignments in the hardware section and the remaining pin definitions in the firmware.

### 5. Upload the firmware

1. Open the project in Arduino IDE.
2. Install the required libraries.
3. Select the appropriate ESP32 board and serial port.
4. Verify that your local credentials and certificate are configured.
5. Compile and upload the firmware.
6. Open the Serial Monitor to check initialization, sensor readings, and network connectivity.

## Cloud Telemetry

The ThingSpeak channel receives eight fields:

| Field | Data |
|---|---|
| Field 1 | Vibration |
| Field 2 | Machine state |
| Field 3 | Vibration threshold |
| Field 4 | Completed cycles |
| Field 5 | Sequence number |
| Field 6 | Wi-Fi RSSI |
| Field 7 | Backlog at capture |
| Field 8 | Uptime |

Additional MQTT status information includes buffering status, dropped-message count, reset reason, signing method, and signature. Timestamps are included when time synchronization is available.

## Reliability

The firmware includes:

- Automatic Wi-Fi and MQTT reconnection.
- A RAM-based FIFO buffer for temporary network outages.
- A hardware watchdog.
- I2C recovery and sensor reinitialization after repeated communication errors.
- Rate limiting to respect ThingSpeak publishing requirements.

The system was tested using a continuous 72-hour monitoring period. During the analyzed period, telemetry sequence numbers remained continuous, no dropped messages were reported, and the maximum observed backlog was three records.

## Troubleshooting

| Issue | Things to Check |
|---|---|
| MPU6050 not detected | Check SDA/SCL wiring, power, and I2C address `0x68`. |
| ATECC608A not detected | Check shared I2C wiring and address `0x60`. |
| Wi-Fi connection fails | Verify SSID and password in `secrets.h`. |
| ThingSpeak receives no data | Check channel ID, MQTT credentials, TLS certificate, and publishing interval. |
| Machine does not detect activity | Check accelerometer placement and adjust the vibration threshold. |
| OLED does not display information | Check its wiring, I2C configuration, and initialization. |

## Future Improvements

- Persistent telemetry storage across power cycles.
- Server-side signature verification.
- Improved vibration classification for different washing machines.
- Power consumption measurement and optimization.
- Additional monitoring and notification features.

## Team

**Project and Lab Group 16**

- Anna Lee
- Alan Yuen
- Alejandro Olivares-Lopez
