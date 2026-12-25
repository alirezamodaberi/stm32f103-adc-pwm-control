# stm32f103-adc-pwm-control
STM32f103 project: potentiometer ADC input → inverted PWM output, with PB7 enable pin
# STM32 Potentiometer to PWM Controller (Inverted Mapping)

An STM32 project that reads a potentiometer via ADC and generates a PWM signal
whose duty cycle is **inversely proportional** to the input voltage.
PWM output is **disabled (0%)** unless the enable pin (PB7) is HIGH.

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
