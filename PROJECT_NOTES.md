# Project notes

## Distance sensor

The ultrasonic sensor was connected to the Raspberry Pi Pico with the trigger on GPIO 3 and the echo on GPIO 2. We tested its distance readings during the practical work.

## Motor control

The JD Racer was tested with MicroPython motor-control routines. Our earlier project notes mention PWM and direction pins 12/13 for one motor and 15/14 for the other. The distance-and-movement scenario was reported working in the classroom tests.

## ESP8266 and MQTT

The ESP8266 ESP-01S ran AT firmware version 1.7.4.0. We used UART0 on the Pico (GPIO 0 and GPIO 1) to communicate with the Wi-Fi module.

The connection used a public MQTT broker for testing. The topic and the confirmed terminal output are recorded in `TEST_RESULTS.md`.

## Source code

The robot contained a group of MicroPython scripts, including `Ultrasonic.py`, `moteurs_bon_sens.py`, and `main.py`, alongside other hardware examples. Only the names and some snippets were recorded in the earlier notes. No complete source code has been copied into this folder.

The code can be added later if the original files are recovered and reviewed.
