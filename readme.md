# RTOS_14_Tickless

## Introduction

This project is based on the STM32F103 series MCU, STM32 HAL library, and **FreeRTOS** (CMSIS-RTOS v2) real-time operating system. It demonstrates the implementation and verification of **FreeRTOS Tickless Idle** low-power mode alongside concurrent multi-task execution.

When all application tasks are blocked/delayed, the FreeRTOS kernel automatically stops the periodic SysTick timer interrupt, calculates the expected sleep duration, configures the timer to wake up at the next scheduled unblock time, and places the MCU into a low-power sleep mode (`WFI`).

## Key Features

- **Tickless Idle Low-Power Mode (`configUSE_TICKLESS_IDLE = 1`)**: Suppresses periodic SysTick interrupts during idle periods to enter low-power sleep mode, waking up only upon peripheral interrupts or when the next task is ready to run.
- **Pre/Post-Sleep Hooks**:
  - `PreSleepProcessing()`: Executed right before entering sleep mode, updating the OLED display with `"Entry Tickless."`.
  - `PostSleepProcessing()`: Executed immediately upon waking up, clearing the sleep status string.
- **FreeRTOS Multi-Tasking**:
  - **LED Task (`LEDTask`)**: Controls the onboard LED on pin `PC13`, toggling its state every 1000ms (Priority: Normal).
  - **UART Task (`UARTTask`)**: Transmits `"UART Sending...\r\n"` via USART1 every 2000ms (Priority: Low).
  - **OLED Task (`OLEDTask`)**: Drives the OLED display via software I2C (`PB8`=SCL, `PB9`=SDA), refreshing an incrementing hex counter and blinking status text every 250ms (Priority: Low).
- **Run-Time Statistics Support**: Configured with Cortex-M3 DWT cycle counter (`DWT->CYCCNT`) for high-resolution timing statistics (`configGENERATE_RUN_TIME_STATS = 1`).
- **Dedicated HAL Timebase**: Uses hardware timer `TIM4` as the HAL timebase source, leaving `SysTick` dedicated to FreeRTOS kernel scheduling and tickless suppression.
- **Modular Software Architecture**: Seamlessly integrates STM32CubeMX HAL/FreeRTOS configuration with custom user drivers.

## Key Files

- `CMakeLists.txt`: Root CMake build script.
- `CMakePresets.json`: Configuration and build presets supporting `Debug` and `Release`.
- `config.ioc`: STM32CubeMX project configuration file.
- `Core/Src/main.c`: Main entry point initializing HAL, system clock, peripherals, and starting the FreeRTOS scheduler.
- `Core/Src/freertos.c`: FreeRTOS task definitions, entry functions, runtime stats hooks, and `PreSleepProcessing` / `PostSleepProcessing` hooks.
- `Core/Inc/FreeRTOSConfig.h`: FreeRTOS configuration header enabling Tickless Idle (`configUSE_TICKLESS_IDLE 1`), DWT runtime stats, and sleep hooks.
- `Core/Src/stm32f1xx_hal_timebase_tim.c`: TIM4 timebase initialization and ISR for HAL tick.
- `Core/Src/OLED.c`: OLED display control logic and software I2C driver implementation.
- `Core/Inc/OLED.h`: Header file declaring OLED functions.
- `Core/Inc/OLED_Font.h`: Font library data for ASCII character display.
- `cmake/user_sources.cmake`: Registration script for custom user source files and include directories.
- `Middlewares/Third_Party/FreeRTOS/`: FreeRTOS kernel source code and CMSIS-RTOS v2 wrapper layer.
- `Drivers/`: STM32 HAL drivers and CMSIS headers.

## Build Environment & Dependencies

- CMake 3.22 or higher
- Ninja build tool
- ARM GCC Cross Compiler (e.g., `arm-none-eabi-gcc`)
- STM32 HAL Library & FreeRTOS (included in `Drivers/` and `Middlewares/`)

## Build Instructions

Recommended using VS Code CMake Tools or executing commands in terminal:

```bash
cd d:/Electronics/RTOS/RTOS_Projects/RTOS_14_Tickless
cmake --preset Debug
cmake --build --preset Debug
```

## Flashing & Running

1. After a successful build, flash the generated binary file (`.elf`, `.hex`, or `.bin`) to the target board using ST-Link, DAP-Link, or J-Link.
2. Upon system reset or power-up:
   - Onboard LED (`PC13`) toggles every 1 second.
   - Serial terminal connected to USART1 (115200 8N1) receives `"UART Sending...\r\n"` every 2 seconds.
   - OLED screen displays an incrementing hexadecimal value (`Line 1`) and blinking status `"OLED Refreshing"` (`Line 2`).
   - When all tasks enter delay/blocked states, the MCU enters Tickless Idle sleep mode, indicated by `"Entry Tickless."` on OLED `Line 3`.

## Hardware Specification

- **Target MCU**: STM32F103 series (e.g., STM32F103C8T6)
- **LED Pin**: `PC13`
- **USART1 Pins**: `PA9` (TX), `PA10` (RX)
- **OLED (Software I2C)**:
  - `PB8`: SCL (Clock)
  - `PB9`: SDA (Data)
- **HAL Timebase Timer**: `TIM4`

## License

MIT License
