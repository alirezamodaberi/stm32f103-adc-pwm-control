# STM32 Potentiometer to PWM Controller (Inverted Mapping)

An STM32 project that reads a potentiometer via ADC and generates a PWM signal
whose duty cycle is **inversely proportional** to the input voltage.
PWM output is **disabled (0%)** unless the enable pin (PB7) is HIGH.

![Circuit Schematic](schematic.PNG)
*Figure 1: Circuit schematic and wiring diagram*

## Features

- Reads analog input from potentiometer on **PA0 (ADC1_IN0)**
- Outputs PWM on **PA8 (TIM1_CH1)**
- **Inverted mapping**: higher input voltage -> lower PWM duty cycle
- **Enable control**: PWM is active only when **PB7 == HIGH**; otherwise output is 0
- 12-bit ADC resolution (0-4095)

## Hardware Requirements

- STM32 board (e.g., STM32F103C8T6 "Blue Pill")
- Potentiometer (10 kOhm recommended)
- Optional: LED + resistor on PWM output for testing
- Jumper wires

## Pinout

| Pin  | Function              | Description                          |
|------|-----------------------|--------------------------------------|
| PA0  | ADC1_IN0 (Analog In)  | Potentiometer wiper (0-3.3V)         |
| PA8  | TIM1_CH1 (PWM Out)    | PWM output, inverted to input        |
| PB7  | GPIO Input            | Enable pin (active HIGH, pull-down)  |

## Behavior / Logic

```
if (PB7 == HIGH):
    adc_value = ADC_Read(PA0)          // 0 .. 4095
    duty = (1 - adc_value / 4095) * MAX_DUTY
    PWM_SetDuty(PA8, duty)
else:
    PWM_SetDuty(PA8, 0)                // output forced to 0
```

- Input voltage UP   -> PWM duty DOWN
- Input voltage DOWN -> PWM duty UP
- PB7 LOW            -> PWM output = 0

## Build & Flash

1. Open the project in **STM32CubeIDE** (or your preferred toolchain).
2. Build the project (`Project > Build All`).
3. Connect your STM32 board via ST-Link.
4. Flash the firmware (`Run > Debug` or `Run`).

## Project Structure

```
Core/       Application source code (main.c, etc.)
Drivers/    STM32 HAL / CMSIS drivers
docs/       Schematic and wiring images
```

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE).

## Author

- Alireza Modaberi - [GitHub Profile](https://github.com/alirezamodaberi)
