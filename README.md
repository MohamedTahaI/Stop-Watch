# Stop Watch

A 6-digit stopwatch built on the ATmega32 microcontroller in C. It counts hours, minutes, and seconds using Timer1 in CTC mode, and shows the time on six multiplexed 7-segment displays driven by a 7447 BCD-to-7-segment decoder. Three push buttons, wired to external interrupts, control reset, pause, and resume.

## Features

- Counts time in hours, minutes, and seconds across six 7-segment digits
- Accurate one-second tick using Timer1 in CTC mode with a 1024 prescaler
- Multiplexed display: one BCD decoder drives all six digits
- Reset, pause, and resume through external interrupts INT0, INT1, and INT2
- Wraps around to `00:00:00` after `99:59:59`

## Circuit Schematic

![Circuit Schematic](schematic.png)

## Hardware Components

- ATmega32 microcontroller
- 6-digit 7-segment display (multiplexed)
- 7447 BCD-to-7-segment decoder
- 3 push buttons (reset, pause, resume)

## Pin Mapping

| Pin | Function |
|---|---|
| PA0 – PA5 | Digit select: enables one of the six displays at a time |
| PC0 – PC3 | BCD output to the 7447 decoder |
| PD2 (INT0) | Reset button |
| PD3 (INT1) | Pause button |
| PB2 (INT2) | Resume button |

## How It Works

- **Timer1 (CTC mode)** generates an interrupt about once per second (1 MHz clock, compare value 977). The ISR sets a flag, and the main loop then increments the time.
- **Display multiplexing:** the main loop cycles through the six digits, enabling one digit at a time and sending its value to the decoder, with a 1 ms delay per digit.
- **INT0 (Reset):** clears the timer counter and all time digits.
- **INT1 (Pause):** disables the Timer1 compare interrupt, so the time stops counting.
- **INT2 (Resume):** re-enables the Timer1 compare interrupt.

## Project Structure

```
Stop Watch/
├── Project_Eclipse_WS/
│   └── stopwatch/
│       ├── Debug/          # Build output (generated)
│       └── stopwatch.c     # Main source file
└── Proteus/
    └── New Project.pdsprj  # Proteus simulation project
```

## Getting Started

### Prerequisites

- Eclipse IDE with an AVR toolchain (or `avr-gcc`)
- Proteus (licensed, or the official Demo version)

### Build

1. In Eclipse, create a new AVR C project for the `atmega32` with a clock frequency of 1000000 Hz.
2. Add `Stop Watch/Project_Eclipse_WS/stopwatch/stopwatch.c`.
3. Build the project.

### Run the Simulation

1. Open `Stop Watch/Proteus/New Project.pdsprj` in Proteus.
2. Double-click the ATmega32 and set **Program File** to your build output, or to the prebuilt `Debug/stopwatch.elf`.
3. Run the simulation and use the buttons to reset, pause, and resume the stopwatch.

