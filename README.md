# ESP32 GPIO Blink

A minimal ESP-IDF and FreeRTOS example that initializes GPIO2 as an output and alternates its level every 500 ms (approximately one complete cycle per second).

## Source

`main/blink.c` demonstrates GPIO initialization, output control and task delays. Use an appropriate LED and resistor if the board has no compatible onboard LED.

## Build and run

With the ESP-IDF environment activated, from the repository root:

```sh
idf.py set-target esp32
idf.py build
idf.py -p <PORT> flash monitor
```

Replace `<PORT>` with your serial port. Check the target and ESP-IDF component compatibility for your board. These are intended build steps; no fresh build or hardware validation is recorded here.

## Repository hygiene

The existing `build/` directory contains generated artifacts from a previous build. Reconfigure and build locally rather than relying on those binaries. Generated files should not be committed in future.
