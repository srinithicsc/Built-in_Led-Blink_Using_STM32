# STM32F407VG - Push Button Controlled LED (Bare-Metal Programming)

## Overview

This project demonstrates GPIO programming on the STM32F407VG Discovery Board using bare-metal programming. The application directly accesses hardware registers without using the STM32 HAL or LL libraries.

The program reads the state of the onboard push button connected to PA0 and controls the onboard green LED connected to PD12.

## Objective

The objective of this project is to understand:

- Memory mapped I/O
- GPIO peripheral configuration
- RCC clock configuration
- Register-level programming
- Bitwise operations in Embedded C

## Hardware

- STM32F407VG Discovery Board
- STM32CubeIDE
- Embedded C

## Peripheral Configuration

### GPIOA

- PA0 configured as Input
- Used to read the onboard push button

### GPIOD

- PD12 configured as Output
- Used to drive the onboard green LED

## Registers Used

| Register | Address | Purpose |
|----------|-----------|---------|
| RCC AHB1ENR | 0x40023830 | Enable GPIOA and GPIOD clocks |
| GPIOA MODER | 0x40020000 | Configure PA0 as input |
| GPIOA IDR | 0x40020010 | Read push button status |
| GPIOD MODER | 0x40020C00 | Configure PD12 as output |
| GPIOD ODR | 0x40020C14 | Control LED |

## Working

1. Enable the clocks for GPIOA and GPIOD.
2. Configure PA0 as input.
3. Configure PD12 as output.
4. Continuously monitor the push button.
5. When the button is pressed, the LED turns ON.
6. When the button is released, the LED turns OFF.

## Project Structure

```
Inc/
Src/
Startup/
.project
.cproject
STM32F407VGTX_FLASH.ld
STM32F407VGTX_RAM.ld
README.md
```

## Expected Output

- LED remains OFF initially.
- Pressing the push button turns ON the LED.
- Releasing the button turns OFF the LED.

## Concepts Practiced

- Bare-Metal Programming
- GPIO Configuration
- RCC Clock Enable
- Input Data Register (IDR)
- Output Data Register (ODR)
- Bit Manipulation
- Embedded C

## Future Improvements

- Software Debouncing
- External Interrupts (EXTI)
- Timer Interrupts
- UART Communication
- ADC Interface

## Author

Srinithi Neha

This project is part of my embedded systems learning journey, where I am exploring STM32 peripherals through direct register-level programming.
