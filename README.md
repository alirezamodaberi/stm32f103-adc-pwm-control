# STM32 Potentiometer to PWM Controller

An STM32F103 project that reads a potentiometer via **ADC1 on PA0** and
generates a PWM signal on **PA8 (TIM1_CH1)** whose duty cycle follows the
input voltage. A control input on **PB7** gates the PWM output.

![Circuit Schematic](schematic.PNG)
*Figure 1: Circuit schematic and wiring diagram*

## Features

- Reads analog input from a potentiometer on **PA0 (ADC1_IN0)**
- Outputs PWM on **PA8 (TIM1_CH1)**
- 12-bit ADC resolution (0–4095), continuous conversion mode
- PWM period = 1023 → PWM frequency ≈ 7.8 kHz (8 MHz HSI)
- **PB7** control pin (see Behavior)
- Fast duty updates via `__HAL_TIM_SET_COMPARE`

## Hardware Requirements

- STM32F103C8T6 "Blue Pill" board (or compatible STM32F103)
- Potentiometer (10 kΩ recommended)
- Optional: LED + resistor on PA8 for visual feedback
- Optional: switch / jumper on PB7 (control input)
- ST-Link for flashing, jumper wires

## Pinout

| Pin | Function             | Description                                   |
|-----|----------------------|-----------------------------------------------|
| PA0 | ADC1_IN0 (Analog In) | Potentiometer wiper (0–3.3 V)                 |
| PA8 | TIM1_CH1 (PWM Out)   | PWM output, duty follows input                |
| PB7 | GPIO Input           | PWM control pin (see Behavior)                |
| PB6 | GPIO Input           | (unused, reserved)                            |
| PB8 | GPIO Output          | (unused, driven LOW)                          |
| PB9 | GPIO Output          | (unused, driven LOW)                          |

## Behavior / Logic

```
loop():
    adc = ADC_Read(PA0)                    // 0 .. 4095
    if (PB7 == HIGH):
        CCR = adc / 4                      // 0 .. 1023, proportional to input
    else:
        CCR = 4095                         // > ARR (1023) -> 100% duty
```

- **PB7 == HIGH**: PWM duty is **proportional** to the input voltage
  (input 0 V → 0 %, input 3.3 V → 100 %).
- **PB7 == LOW**: `CCR = 4095` is greater than `TIM1.Init.Period` (1023),
  so in PWM mode 1 the output is **100 % duty** (always HIGH).

> ⚠️ If your external circuit inverts the PWM signal (e.g. a PNP driver or a
> common-anode LED), the visible brightness will be inverted even though the
> PWM duty itself is proportional. Check the schematic.

## Build & Flash

1. Open the project in **STM32CubeIDE**.
2. Build the project (`Project > Build All`).
3. Connect the board via ST-Link.
4. Flash the firmware (`Run > Debug` or `Run`).

## Project Structure

```
Core/Inc/          Header files
Core/Src/main.c    Application code
schematic.PNG      Circuit schematic (at repository root)
```

## Notes & Known Issues

- **PB7 is configured as `GPIO_NOPULL`** (floating input). When the switch is
  open, PB7 may read HIGH or LOW unpredictably. Change to `GPIO_PULLDOWN` so
  the default state is LOW.
- **`CCR = 4095` in the `else` branch** exceeds `TIM1.Init.Period` (1023),
  producing 100 % duty. If you intended "disabled = 0 %", change it to `0`.
- **Proportional vs. inverted**: `CCR = adc / 4` is *proportional*
  (higher input → higher duty). For *inverted* mapping, use
  `(4095 - adc) / 4` instead.
- **Code placement**: `HAL_ADC_PollForConversion`, `HAL_ADC_GetValue`, and
  the `if` branch are placed *outside* `USER CODE` blocks. STM32CubeMX may
  overwrite them when regenerating code. Move them inside
  `USER CODE BEGIN 3` / `USER CODE END 3`.
- **`HAL_TIM_PWM_Start` and `HAL_ADC_Start`** are also outside
  `USER CODE 2` — same regeneration risk.
- **PB6, PB8, PB9** are configured but unused; can be removed from the
  CubeMX project to keep it clean.
- **`HAL_GPIO_ReadPin(GPIOB, (1 << 7))`** works because `(1 << 7) == GPIO_PIN_7`,
  but writing `GPIO_PIN_7` is clearer and more portable.
- **`== 1`** works because `GPIO_PIN_SET == 1`, but `== GPIO_PIN_SET` is the
  documented way.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).

## Author

- Alireza Modaberi — [GitHub Profile](https://github.com/alirezamodaberi)
