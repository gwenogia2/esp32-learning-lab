# 01 - Getting Started with ESP32

## Overview

This is the first stage of my ESP32 learning journey.

The main objective is to set up the development environment, connect the ESP32 board to a computer, and successfully upload the first program using Arduino IDE.

## Hardware

- ESP32 DevKit V1.0 (USB Type-C)
- USB Type-C cable

## Development Environment

| Component | Configuration |
|---|---|
| IDE | Arduino IDE 2.3.10 |
| Board | ESP32 Dev Module |
| USB-to-UART | CP2102 |
| Serial Port | COM3 |
| Board Package | Arduino ESP32 |

Driver: https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers

## 1. Arduino IDE Setup

Installed Arduino IDE and added the ESP32 board package from Espressif Systems.

Selected `ESP32 Dev Module` as the target board.

## 2. USB Connection & Driver Installation

### Problem

Initially, the ESP32 was not detected as a serial port in Arduino IDE.

Windows Device Manager displayed:

`The drivers for this device are not installed. (Code 28)`

### Solution

1. Identified the USB-to-UART chip as CP2102.
2. Downloaded the official CP210x driver from Silicon Labs.
3. Extracted the driver package.
4. Installed the `silabser.inf` driver.
5. Reconnected the ESP32 to the computer.

### Result

Windows successfully recognized the CP2102 device, and Arduino IDE detected the board through COM3.

## 3. First Experiment: Blink

### Objective

Test the connection between Arduino IDE and ESP32 by uploading a simple program.

### Source Code

```cpp
#define LED_PIN 2

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(1000);

  digitalWrite(LED_PIN, LOW);
  delay(1000);
}
```

### Code Explanation

- `setup()` runs once when the ESP32 starts or resets.
- `pinMode()` configures GPIO 2 as an output.
- `loop()` executes repeatedly.
- `digitalWrite()` controls the output state.
- `delay(1000)` pauses execution for one second.

### Upload Result

The program was successfully uploaded and verified.

Arduino IDE output:

- Wrote 258032 bytes.
- Verifying written data.
- Hash of data verified.
- Hard resetting via RTS pin.

**Result: Upload successful.**

## 4. What I Learned

1. How to configure ESP32 in Arduino IDE.
2. The role of USB-to-UART drivers.
3. How to select a board and communication port.
4. The basic structure of an Arduino sketch.
5. How to upload a program to ESP32.

