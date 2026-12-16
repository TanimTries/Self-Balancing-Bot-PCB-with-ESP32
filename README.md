# ESP32 Self-Balancing Robot PCB

A two-layer carrier board for a two-wheeled self-balancing robot, designed in KiCad 10. It connects ready-made modules using through-hole parts.

> **Status:** design stage. The board has not yet been manufactured or tested, and this repository does not include firmware.

## Specifications

| Item | Value |
|---|---|
| Board size | 88 × 83 mm |
| Layers | 2 |
| Thickness | 1.6 mm |
| Mounting | 4 × M3 corner holes |

## Parts

| Ref | Part |
|---|---|
| U1 | ESP32 DevKit V1 (30-pin, 25.4 mm row spacing) |
| U2 | MPU6050 (GY-521) IMU |
| U3 | TB6612FNG motor driver module |
| U4 | SSD1306 I²C OLED (4-pin) |
| U6 | 5 V buck converter module |
| SW2 | KY-040 rotary encoder (menu knob) |
| J1 | Battery, JST XH 2-pin |
| J2, J3 | Left and right motors, JST XH 2-pin |
| R3 | 10 kΩ pull-down on STBY |
| C4, C5, C8, C9 | 100 nF decoupling |
| C6, C7 | 100 nF, leave unpopulated (fit at the motor terminals instead) |
| C10 | 470 nF |

## Pin map

| Function | ESP32 GPIO |
|---|---|
| I²C SDA (OLED, IMU) | 21 |
| I²C SCL (OLED, IMU) | 22 |
| IMU interrupt | 19 |
| Motor A PWM / IN1 / IN2 | 25 / 26 / 33 |
| Motor B PWM / IN1 / IN2 | 14 / 4 / 13 |
| Motor driver standby | 27 |
| Knob CLK / DT / SW | 18 / 16 / 17 |

The IMU's AD0 pin is tied to ground, so its I²C address is `0x68`.

## Power

The battery feeds the buck converter, whose 5 V output powers both the ESP32 and the motors.

- Set the buck output to 5.0 V **before** connecting the other modules.
- Solder a 470–1000 µF capacitor across the TB6612FNG's VM and GND pins. It is not on the board.
- Add an inline switch and fuse on the battery lead. The board has no reverse-polarity protection.
- Disconnect the battery while programming over USB.

## Known limitations

- No wheel encoder inputs.
- No copper keepout under the ESP32 antenna, so wireless range may be reduced.
- Module fit (especially the OLED, knob and buck converter) has not been verified on a physical board.
