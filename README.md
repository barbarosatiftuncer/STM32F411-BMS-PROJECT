# 4S Li-Ion Battery Monitor on STM32F411

A battery management system (BMS) monitor for a 4S1P lithium-ion pack. It measures cell voltages, pack voltage and ambient conditions, reports them over UART once per second, and stops the load when a limit is exceeded.

The peripheral drivers (ADC, I2C, USART, PWM and GPIO) are written at register level in C for the NUCLEO-F411RE. HAL is used only for start-up, the millisecond tick, delays and clock queries.

*EEE316 Microprocessors term project, Izmir Katip Celebi University, spring 2026.*

<img width="480" alt="BMS prototype on perfboard with four 18650 cells, sensors and a NUCLEO-F411RE" src="docs/images/board.jpg" />

## How it works

```mermaid
flowchart LR
    B[4S 18650 pack] --> D[Voltage dividers] -- ADC --> M[STM32F411RE]
    B --> I[INA226] -- I2C --> M
    E[BME280] -- I2C --> M
    H[DHT22] -- 1 wire --> M
    P[Speed potentiometer] -- ADC --> M
    S[Stop button] --> M
    M -- PWM --> T[Driver stage<br/>IRLZ44N MOSFET] --> F[DC fan]
    M --> L[Status LEDs]
    M -- UART --> C[PC terminal]
```

- **Cell voltages:** four node voltages are read through dividers (ratio 5.545). Each cell voltage is the difference between neighbouring nodes.
- **State of charge:** a linear estimate per cell, from 3.2 V (0 %) to 4.2 V (100 %).
- **Pack voltage and current:** INA226.
- **Ambient conditions:** temperature and pressure from a BME280, humidity from a DHT22 timed with the DWT cycle counter.
- **Load:** a DC fan with PWM speed control from TIM2, set by the potentiometer.

## Protection limits

The fan stops, the red LED turns on and a fault message is sent when any of these is true:

| Measurement | Fault condition |
|---|---|
| Pack voltage | below 12.0 V or above 17.2 V |
| Temperature | above 30 °C |
| Humidity | above 68 % |
| Pressure | below 900 hPa or above 1100 hPa |
| Fan demand | 75 % or more |
| Stop button | pressed (latched; press again to release) |

## UART output

| Fan running at 27 % | Fault: limit exceeded, fan stopped |
|:---:|:---:|
| ![UART telemetry with the fan running](docs/images/uart-running.png) | ![UART telemetry with the fan stopped by a fault](docs/images/uart-fault.png) |

The pack voltage from the dividers (node 4) agrees with the INA226 to within 0.1 V. The node 1 reading is wrong in both captures; see [Known issues](#known-issues).

## Pin map

| Pin | Function |
|---|---|
| PA0, PA1, PA4, PA6 | Battery nodes 1–4 (ADC1) |
| PA7 | Speed potentiometer (ADC1) |
| PA8 | DHT22 data |
| PA15 | Fan PWM (TIM2_CH1, inverted) |
| PA2, PA3 | USART2 TX, RX |
| PB6, PB7 | I2C1 SCL, SDA (INA226 at 0x40, BME280 at 0x76) |
| PB0 | Stop button (internal pull-up) |
| PB4, PB5 | Green LED, red LED |

> [!IMPORTANT]
> The PWM output is inverted: PA15 stays **high** when the fan should be off. The driver stage must invert this signal. If PA15 drives an N-channel MOSFET directly, a fault turns the fan fully on instead of off.

## Hardware

| Part | Quantity |
|---|:---:|
| NUCLEO-F411RE board | 1 |
| 18650 Li-ion cell and holder | 4 |
| INA226 current and voltage module | 1 |
| BME280 temperature and pressure module | 1 |
| DHT22 humidity sensor | 1 |
| IRLZ44N MOSFET | 1 |
| DC fan | 1 |
| 10 kΩ potentiometer | 1 |
| Push button | 1 |
| Green and red LED | 1 each |
| Voltage divider resistors (10 kΩ and 47 kΩ) | 8 |
| TP4056 module for charging single cells | 1 |

## Building

1. Clone the repository and open it in STM32CubeIDE with *File > Import > Existing Projects into Workspace*.
2. Build the project and flash it to a NUCLEO-F411RE over USB.
3. Open a serial terminal at 115200 baud.

The firmware prints floating-point values, so the linker flag `-u _printf_float` must stay enabled. It is already set in the project.

## Simulation

The concept was first simulated in Proteus. This early version is **not** the wiring of the final board: it uses a different STM32, an INA219 and a 74HC4051 multiplexer, and its pins do not match the firmware. Use the pin map above to build the circuit.

<img width="560" alt="Early Proteus simulation of the battery monitor" src="docs/images/proteus-simulation.png" />

## Known issues

- **Node 1 reading:** the captures show 4.79 V and 7.97 V for cell 1, which is not possible for a Li-ion cell. This points to the PA0 input or its divider, and it also shifts the value of cell 2.
- **Current reading:** the INA226 shows 0 mA even with the fan running, so current measurement is not verified.

## Limitations

- Inputs are processed once per second, so a fault or the stop button can take up to about a second to stop the fan.
- Protection acts on total pack voltage. There is no per-cell cut-off, over-current limit or cell balancing.
- This is an educational prototype, not a certified battery protection circuit.

## Repository structure

```
Core/
├── Src/main.c             Application and register-level drivers
└── ...                    Start-up, interrupt and system files (STM32CubeIDE)
Drivers/                   CMSIS and STM32F4 HAL (STMicroelectronics and Arm, own licences)
docs/images/               Photos and captures used in this README
BMS_final_project.ioc      STM32CubeMX configuration
```

## Team

Barbaros Atıf Tunçer (team leader), Yahya Orçun Bilsel, Leyla Ebrar Özmen, Kemal Karabaş, Mehmet Emin Tatlı
