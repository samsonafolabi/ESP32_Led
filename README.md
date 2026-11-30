# ESP32 LED Blink

A beginner embedded systems experiment using the ESP32 to control an LED through a GPIO output pin.

## Objective

Understand how a microcontroller controls an external electronic component using a digital output.

## Components

- ESP32 development board
- LED
- 220 Ω resistor
- Breadboard
- Jumper wires

## Circuit Connections

| Component | ESP32 connection |
|---|---|
| GPIO 4 | 220 Ω resistor |
| Resistor | LED anode (+) |
| LED cathode (-) | GND |

## How It Works

The ESP32 configures GPIO 4 as an output pin.

- `HIGH` sets the pin to a high logic level, allowing current to flow through the LED circuit.
- `LOW` sets the pin to a low logic level, switching the LED off.
- `delay(1000)` pauses execution for approximately one second.

The `loop()` function repeats these operations continuously, producing a blinking effect.

## Code

See `ESP32_Led.ino`.

## Concepts Explored

- GPIO output
- Digital HIGH and LOW states
- Voltage and current
- Current-limiting resistors
- Basic Arduino program structure: `setup()` and `loop()`

## Learning Outcome

Built an initial understanding of how firmware controls physical hardware through a microcontroller's GPIO pins.