# Stepper Motor Driver

Steps a unipolar stepper motor continuously with a four-step sequence on PORTD
pins 3-6. Step delay is set by `MOTOR_SPEED` (1.45 ms) in `Main.c`.

## Hardware

- Motor coils: PD3, PD4, PD5, PD6, energised one at a time in order.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — the four-phase sequence in a `while (1)` loop, one `_delay_ms` per
  step.
- `MDIO/` — the DIO driver used by every project in this series
  (`MDIO_Interface.h`, `MDIO_Config.h`, `MDIO_Private.h`, `MDIO_Program.c`, plus
  `BIT_MATH.h` and `STD_Types.h`).
- `STD_Types.h` — fixed-width typedefs at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
