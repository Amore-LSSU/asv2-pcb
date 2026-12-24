# ASV Superior II power & control board

KiCad 10 files for the power and control board on Team AMORE's ASV Superior II. It
replaces the old two-Teensy NEMO board and fits the same 152 × 144 mm slot. It is a
4-layer board with 2 oz outer copper, built by JLCPCB.

- `kicad/`: the project (open `superior-pdb.kicad_pro`)
- `lib/`: LCSC symbols and footprints used by the project

The [user manual](https://docs.google.com/document/d/1oRVi7pmNaxK7CfFFvk0WK1kns6skMMZQFhnvc29K9vo/edit)
covers the circuits, wiring, operation and firmware requirements.

## What it does

| Block | Part |
|---|---|
| Input | 6S battery, 20 A fuse, LM74700 ideal diode, LM5069 hot-swap (18 A limit) |
| Power monitor | INA237, I2C 0x40 |
| 12 V 10 A | LM5146 buck: Jetson, LiDAR, pump, aux |
| 24 V 4 A | LM5176 buck-boost: Rocket M5 PoE, PoE switch, light tower |
| 5 V 5 A | TPS54560B buck: USB hub, GPS, receiver, sensors |
| 3.3 V | TLV75733 LDO, also fed from USB for bench flashing |
| Outputs | 6 × BTS7004 switches with current sense, VAUX eFuse (2 A) |
| Light tower | 2 × BTS7008 (red, yellow, green, buzzer) |
| RC | RadioLink R12DS socket, S.BUS to the ESP32 |
| MCU | ESP32-S3-WROOM-1-N8R2, USB-C to the Jetson |
| IO | 4 ESC + 2 aux PWM, GPS + compass, CAN, Qwiic, 2 leak, 3 Hall current, 3 battery sense |

## Kill chain

Meets the RobotX 2026 and RoboBoat 2026 kill rules (§5.2.3, §5.3.1).

- The E-stop buttons are wired in series in a loop that powers the SSR drive and the
  pump supply. Pressing one cuts both with no logic involved.
- The RC transmitter is the remote E-stop. Its CH8 is decoded in hardware: low (under
  ~1.24 ms) or no pulses for ~47 ms kills. The ESP32 is not in this path.
- A latch (74LVC1G74) holds ARMED. A kill, an open loop, a missed watchdog kick or the
  ESP32's KILL_RUN going low clears it, and only a new ARM edge from the ESP32 sets it again.
- The red light is forced on in hardware while killed.

Setup: put the E-stop on CH8, low = kill, and set the CH8 failsafe to low on the
transmitter. Wire the SSRs in parallel, one per terminal pair, switching each ESC's +
lead. Keep the total SSR input current under 150 mA.

## Load budget

The hot-swap limit is 16.2 A minimum. Typical draw is about 5 A and heavy use about 9 A.
Every rail at full load on a nearly flat pack can exceed the limit, so firmware should
shed loads at low battery.

## ESP32-S3 pin map

| GPIO | Signal | GPIO | Signal |
|---|---|---|---|
| 1 | V24 sense | 21 | S.BUS RX (UART1, inverted) |
| 2 | V12 sense | 35 / 36 | CAN TX / RX |
| 3 | V3V3 sense | 37 | PUMP PWM |
| 4 | V5 sense | 38 | ARM_CLK (rising edge arms) |
| 5 / 6 / 7 | B1 / B2 / B3 sense | 39 | WDT_KICK (falling edge every < 40 ms) |
| 8 / 9 | I2C SDA / SCL | 40 | KILL_RUN (high = run) |
| 10 | I2C INT | 41 | ARMED read-back |
| 11-14 | ESC1-4 PWM | 42 | LOOP_OK read-back |
| 15 / 16 | AUX5 / AUX6 PWM | 47 / 48 | LEAK1 / LEAK2 |
| 17 / 18 | GPS TX / RX (UART2) | 19 / 20 | USB D- / D+ |

PCA9555 (0x20):

| Port | Bit | Signal |
|---|---|---|
| P0 | 0-5 | enable JETSON, LIDAR, AUX12, POESW, RADIO, VAUX (high = on) |
| P0 | 6-7 | light red, yellow |
| P1 | 0 | light green |
| P1 | 1 | buzzer |
| P1 | 2 | light current-sense select |
| P1 | 3 | user LED |
| P1 | 4-6 | power good: hot-swap, 12 V, 24 V |
| P1 | 7 | USB VBUS present |

## Connectors

- Leak: JST-XH 3, pin 1 GND, 2 3V3, 3 signal
- Hall: JST-XH 3, pin 1 5V, 2 signal (0-5 V), 3 GND
- GPS + compass: JST-GH 6, Pixhawk GPS pinout (1 5V, 2 TX, 3 RX, 4 SCL, 5 SDA, 6 GND)
- CAN: JST-GH 4, Pixhawk pinout, VCC not connected; bridge CAN TERM to terminate
- Qwiic: 3.3 V

I2C addresses in use: 0x20, 0x40, 0x44, 0x48-0x4B.

## License

GPL-3.0
