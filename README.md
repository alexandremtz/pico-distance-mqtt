# Pico distance sensor and MQTT

Small electronics project completed as part of a university practical assignment.

The setup uses a Raspberry Pi Pico to read an ultrasonic distance sensor and an ESP8266 module to send the measurements over Wi-Fi. We also tested motor control on the JD Racer robot.

## Hardware

- Raspberry Pi Pico (RP2040), MicroPython 1.18
- Ultrasonic distance sensor: TRIG on GPIO 3, ECHO on GPIO 2
- ESP8266 ESP-01S with AT firmware 1.7.4.0
- Adeept JD Racer mobile robot

## Tests

We first checked the sensor readings and robot movement, then worked on the wireless link. The Pico communicated with the ESP8266 using UART0 (GPIO 0 and GPIO 1).

The MQTT test used a public broker at `broker.emqx.io` on port `1883`. A distance measurement of **47.3 cm** was successfully published and confirmed in the terminal.

## Project status

The original MicroPython programs were saved on the robot used during the practical work. They are not part of this folder, so this is a record of the setup and tests rather than a complete code repository.

The circuit and test notes are included in `PROJECT_NOTES.md` and `TEST_RESULTS.md`.
