# Test results

Selected outputs recorded during the practical work on 4 November 2026.

## Sensor and robot tests

The ultrasonic sensor and a basic distance/movement scenario were tested on the JD Racer. The movement scenario was reported as working.

## ESP8266 communication

- Module: ESP8266 ESP-01S
- Firmware: AT 1.7.4.0
- Pico link: UART0, GPIO 0 / GPIO 1
- Test broker: `broker.emqx.io`
- Port: `1883`

## Successful MQTT publish

The terminal reported:

```text
Distance mesuree : 47.3 cm
Connexion MQTT acceptee
Message publie : jdracer/demo/suiveur_7f29/distance = 47.3
```

This confirms one successful measurement and publication in the test setup. It does not establish long-term reliability or repeatability.

Wi-Fi credentials and network details are intentionally omitted.
