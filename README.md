# Laundry Machine Monitor

An ESP32-based IoT system that monitors washing machine activity using vibration data. The system detects when a laundry cycle starts and finishes, displays its current status locally, and sends telemetry to a ThingSpeak cloud dashboard over a secure MQTT connection.

## Features

- **Vibration monitoring:** Uses an MPU6050 accelerometer to measure washing machine vibrations.
- **Automatic cycle detection:** Identifies machine activity using vibration measurements, an adjustable threshold, and a three-state finite state machine.
- **OLED display:** Displays the current machine status and monitoring information.
- **Adjustable threshold:** Uses a potentiometer to adjust vibration sensitivity.
- **Completion notification:** Activates a buzzer with a three-beep notification when a laundry cycle finishes.
- **LED indicators:** Provides visual feedback for machine status and errors.
- **Cloud monitoring:** Publishes sensor readings and machine status to ThingSpeak using MQTT over TLS.
- **Offline buffering:** Temporarily stores telemetry in a RAM-based FIFO buffer during network interruptions and publishes it after reconnection.
- **Reliability:** Includes automatic reconnection, a hardware watchdog, I2C recovery, and telemetry rate limiting.
- **Hardware security:** Includes an ATECC608A secure element for hardware-assisted telemetry signing, with an HMAC-based fallback when the chip is unavailable during initialization.

## Hardware Components

| Component | Purpose | Quantity |
|---|---|---:|
| ESP32 development board | Main controller, sensor processing, and Wi-Fi communication | 1 |
| MPU6050 accelerometer | Measures three-axis washing machine vibration | 1 |
| ATECC608A secure element | Hardware-assisted cryptographic operations | 1 |
| OLED display | Displays machine status and monitoring information | 1 |
| Potentiometer | Adjusts vibration detection threshold | 1 |
| Push button | Resets DONE state and locks/unlocks threshold adjustment | 1 |
| Green, yellow, and red LEDs | Visual status and error indicators | 3 |
| Buzzer | Provides cycle completion notification | 1 |
| 5 V USB wall adapter and cable | Supplies continuous power | 1 |
| Breadboard and jumper wires | Hardware interconnections | 1 set |

## Hardware Connections

The ESP32 acts as the main controller and communicates with the sensors and peripherals. The MPU6050 and ATECC608A share the I2C bus.

| Component | ESP32 Connection |
|---|---|
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| MPU6050 I2C address | `0x68` |
| ATECC608A SDA | GPIO 21 |
| ATECC608A SCL | GPIO 22 |
| ATECC608A I2C address | `0x60` |
| Potentiometer output | GPIO 34 |
| OLED connections | Verify final firmware configuration |
| Green LED | Verify final firmware configuration |
| Yellow LED | Verify final firmware configuration |
| Red LED | Verify final firmware configuration |
| Buzzer | Verify final firmware configuration |
| Push button | Verify final firmware configuration |

> **Note:** Verify the remaining GPIO assignments against the final firmware before wiring. Connect all components to the appropriate power and ground connections.

## How It Works

1. The MPU6050 continuously measures three-axis acceleration at approximately 50 Hz and sends readings to the ESP32 over I2C.
2. The ESP32 calculates the magnitude of the acceleration vector using the three acceleration axes.
3. The firmware calculates the standard deviation of acceleration magnitude over one-second intervals to estimate vibration intensity.
4. The vibration measurement is smoothed using an exponential filter and compared against an adjustable threshold.
5. A three-state finite state machine determines the washing machine's status:
   - **IDLE:** No active laundry cycle is detected.
   - **RUNNING:** Sustained vibration indicates an active washing cycle.
   - **DONE:** The machine has remained sufficiently quiet for the configured completion period.
6. The OLED displays the current status and monitoring information, while LEDs provide visual feedback.
7. When the machine transitions to DONE, the buzzer plays a three-beep completion notification.
8. The ESP32 queues telemetry and publishes measurements to ThingSpeak using MQTT over TLS. If connectivity is interrupted, records are temporarily stored in a RAM-based FIFO buffer and transmitted after reconnection.

## Software Requirements

- Arduino IDE
- ESP32 Arduino board support package
- ThingSpeak account and channel
- Wi-Fi network with 2.4 GHz support
- Required Arduino libraries:
  - Adafruit MPU6050
  - Adafruit Unified Sensor
  - PubSubClient
  - SparkFun ATECCX08A Arduino Library
  - Additional libraries included by the firmware source code

Install the library dependencies required by the project firmware before compiling.

## Installation and Setup

### 1. Clone the Repository

Clone the project from GitHub:

```bash
git clone https://github.com/aolivareslopez/laundry_monitor.git
cd laundry_monitor
```

### 2. Configure Credentials

Create a local `secrets.h` file using the configuration template provided in the repository, if available.

Configure the required values:

- Wi-Fi SSID and password
- ThingSpeak channel ID
- ThingSpeak MQTT username
- ThingSpeak MQTT password
- Required TLS root certificate configuration

Use the exact variable names and format expected by the firmware.

> **Security:** Do not commit `secrets.h`, Wi-Fi passwords, MQTT credentials, or private cryptographic keys to GitHub. Keep local credentials separate from the public source code.

### 3. Configure ThingSpeak

1. Create a ThingSpeak account.
2. Create a new channel.
3. Enable the eight telemetry fields used by the firmware.
4. Configure the MQTT credentials for the channel.
5. Add the channel ID and MQTT credentials to your local configuration.

The firmware publishes telemetry to:

```text
channels/<CHANNEL_ID>/publish
```

The MQTT connection uses TLS over port `8883` with root certificate validation.

### 4. Connect the Hardware

Connect the ESP32, MPU6050, ATECC608A, OLED display, potentiometer, LEDs, buzzer, and push button according to the [Hardware Connections](#hardware-connections) table and final firmware pin definitions.

Verify the GPIO assignments, I2C addresses, power connections, and shared ground connections before powering on the board.

### 5. Upload the Firmware

1. Open the project in Arduino IDE.
2. Install the required libraries.
3. Select the appropriate ESP32 development board.
4. Select the correct serial port.
5. Verify that your local credentials and TLS certificate are configured.
6. Compile and upload the firmware.
7. Open the Serial Monitor to check initialization, sensor readings, and network connectivity.

Once the device connects to Wi-Fi and ThingSpeak, verify that telemetry appears in the channel dashboard.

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

Additional MQTT status information includes buffering status, dropped-message count, reset reason, signing method, and signature.

Timestamps are included when time synchronization is available.

## Reliability

The firmware includes several mechanisms to improve reliability during continuous operation:

- **Automatic reconnection:** Attempts to restore Wi-Fi and MQTT connectivity after network interruptions.
- **RAM-based FIFO buffer:** Temporarily stores telemetry during network outages and publishes queued records after reconnection.
- **Hardware watchdog:** Helps recover from firmware execution problems.
- **I2C recovery:** Attempts to recover sensor communication and reinitialize devices after repeated communication errors.
- **Rate limiting:** Respects ThingSpeak publishing requirements.

### 72-Hour Reliability Test

The system completed a continuous 72-hour monitoring test from November 25 to November 28, 2026.

During the test:

- 8,654 telemetry messages were received out of 8,654 expected messages.
- No sequence number gaps were observed.
- No dropped messages were reported.
- The maximum observed telemetry backlog was three records.
- The device maintained 100% uptime during the test.
- One Wi-Fi interruption lasted approximately two minutes, during which telemetry was temporarily buffered and successfully transmitted after reconnection.

These results demonstrate that the system maintained continuous sensing and recovered from the observed network interruption without losing telemetry.

### Telemetry Signing

The firmware supports telemetry signing using the ATECC608A secure element, with an HMAC-based fallback when the hardware security chip is unavailable during initialization.

During the 72-hour reliability test, the ATECC608A was not detected at boot. Consequently, all telemetry records during that test used the HMAC fallback rather than hardware-backed signing.

Although the firmware generates signed telemetry, the ThingSpeak receiving endpoint does not independently verify these signatures. Implementing server-side signature verification and replay protection remains an important security improvement.

## Security Considerations

The system uses several security measures:

- MQTT communication is protected using TLS.
- The TLS connection validates the configured root certificate.
- MQTT credentials are stored separately from the public source code.
- Telemetry signing is supported through the ATECC608A, with HMAC fallback.
- The MQTT client is configured for publishing telemetry rather than receiving remote control commands.
- OTA firmware updates are disabled.

There are also limitations. The receiving endpoint does not currently verify telemetry signatures, the RAM-based queue is lost after a reset, and physical access to the ESP32 could expose firmware or stored configuration.

## Troubleshooting

| Issue | Things to Check |
|---|---|
| MPU6050 not detected | Check SDA/SCL wiring, power, and I2C address `0x68`. |
| ATECC608A not detected | Check shared I2C wiring, power, and address `0x60`. |
| Wi-Fi connection fails | Verify SSID and password in `secrets.h`. |
| ThingSpeak receives no data | Check channel ID, MQTT credentials, TLS certificate, and publishing interval. |
| Machine does not detect activity | Check accelerometer placement and adjust the vibration threshold. |
| OLED does not display information | Check its wiring, I2C configuration, and initialization. |
| Telemetry backlog increases | Check Wi-Fi signal strength and MQTT connectivity. |

## Future Improvements

Several improvements could make the system more secure and reliable:

1. **Server-side signature verification:** Implement a receiving service that verifies telemetry signatures and rejects replayed or out-of-order messages.
2. **Persistent telemetry storage:** Store the telemetry queue and sequence counter in nonvolatile memory so queued records survive power interruptions and resets.
3. **ATECC608A integration:** Verify secure element detection and provisioning during initialization and record which signing method is used for each telemetry record.
4. **Physical and firmware security:** Add an enclosure, secure boot, and flash encryption to protect the device and stored credentials.
5. **Improved vibration classification:** Explore frequency analysis and labeled test loads to distinguish different washing machine conditions.

## Team

**Project and Lab Group 16**

- Anna Lee
- Alan Yuen
- Alejandro Olivares-Lopez

**Repository:** [github.com/aolivareslopez/laundry_monitor](https://github.com/aolivareslopez/laundry_monitor)
