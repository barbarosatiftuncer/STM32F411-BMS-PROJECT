# 4S Li-Ion Battery Monitor on STM32F411

A battery management system (BMS) monitor for a 4S1P lithium-ion pack. It measures cell voltages, pack current and ambient conditions, reports them over UART, and stops the load when a limit is exceeded.

The peripheral drivers (ADC, I2C, USART, PWM and GPIO) are written at register level in C for the NUCLEO-F411RE. HAL is used only for start-up, the millisecond tick and clock queries.

<img width="480" alt="BMS circuit soldered on perfboard" src="https://github.com/user-attachments/assets/cd03aa26-2ced-4d3f-9d52-62889de37645" />

## Features

- **Cell monitoring:** four node voltages are read through dividers (ratio 5.545). Cell voltages are the differences between neighbouring nodes.
- **State of charge:** a linear estimate per cell, from 3.2 V (0 %) to 4.2 V (100 %).
- **Pack voltage and current:** INA226 over I2C.
- **Ambient conditions:** temperature and pressure from a BME280, humidity from a DHT22 timed with the DWT cycle counter.
- **Motor load:** speed set by a potentiometer, driven by TIM2 PWM through a 2N2222.
- **Telemetry:** all values once per second over USART2 at 115200 baud.

## Protection limits

The motor stops, the red LED turns on and a fault message is sent when any of these is true:

| Measurement | Fault condition |
|---|---|
| Pack voltage | below 12.0 V or above 17.2 V |
| Temperature | above 30 °C |
| Humidity | above 68 % |
| Pressure | below 900 hPa or above 1100 hPa |
| Motor demand | 75 % or more |
| Stop button | pressed (latched; press again to release) |

## Pin map

| Pin | Function |
|---|---|
| PA0, PA1, PA4, PA6 | Battery nodes 1–4 (ADC1) |
| PA7 | Speed potentiometer (ADC1) |
| PA8 | DHT22 data |
| PA15 | Motor PWM (TIM2_CH1, inverted) |
| PA2, PA3 | USART2 TX, RX |
| PB6, PB7 | I2C1 SCL, SDA (INA226 at 0x40, BME280 at 0x76) |
| PB0 | Stop button (internal pull-up) |
| PB4, PB5 | Green LED, red LED |

## Schematic

Simulated in Proteus before it was soldered.

<img width="571" alt="Proteus schematic" src="https://github.com/user-attachments/assets/4c28564d-b9bf-40ec-9037-c30a49631db9" />

## UART output

<img width="568" alt="UART telemetry in the terminal" src="https://github.com/user-attachments/assets/a418660d-8573-4ee6-bf92-2c3d3d615a99" />

<img width="423" alt="UART telemetry in the terminal" src="https://github.com/user-attachments/assets/5a9b398d-ba02-497c-b634-2776a5bf98bc" />

## Repository structure

```
Core/
├── Inc/main.h
└── Src/
    ├── main.c                Application and register-level drivers
    └── system_stm32f4xx.c    CMSIS system file (STMicroelectronics)
```

## Building

This repository holds the application sources, not a complete IDE project.

1. Create a NUCLEO-F411RE project with HAL in STM32CubeIDE.
2. Replace the generated files in `Core/` with the ones here.
3. Enable float support for `printf` (linker flag `-u _printf_float`).
4. Build, flash, and open a serial terminal at 115200 baud.

## Limitations

- Inputs are processed once per second, so a fault or the stop button can take up to about a second to stop the motor.
- Protection acts on total pack voltage. There is no per-cell cut-off, over-current limit or cell balancing.
- This is an educational prototype, not a certified battery protection circuit.
