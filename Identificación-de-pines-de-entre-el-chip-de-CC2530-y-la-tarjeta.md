# Relación entre los pines de la tarjeta y el chip del CC2530

* `RESET_N <-> RESET`
* `RESET_N + R3 <-> VCC`
* `DVDD1 <-> VCC`
* `AVDD6 <-> VCC`
* `AVDD4 <-> VCC`
* `AVDD4 + L1 <-> VCC`
* `AVDD1 <-> AVDD4`
* `AVDD2 <-> AVDD4`
* `AVDD3 <-> VCC`
* `AVDD5 <-> VCC`
* `P0_0 <-> DTR`
* `P0_1 <-> RTS`
* `P0_2 <-> DIN`
* `P0_3 <-> DOUT`
* `P0_4 <-> IO5`
* `P0_5 <-> CTS`
* `P0_6 <-> SLP`
* `P0_7 <-> VREF`
* `P1_2 <-> DO8`
* `P1_3 <-> RSSI`
* `P1_4 <-> I00`
* `P1_5 <-> I01`
* `P2_2 <-> RSV`
* `P2_1 <-> PWM`
* `P2_0 <-> IO4`
* `P1_7 <-> IO2`
* `P1_6 <-> IO3`
* `GND x4 <-> VSS`

# Leds
* `Derecho: DVDD2 -> LED + R2 -> P1_0`
* `Izquierdo: DVDD2 -> LED + R1 -> P1_1`

# Circuitos extras
* `DCOUPL + C14 -> GND`
* `DVDD1 + C391 -> GND`
* `AVDD4 + C6 -> GND`
* `AVDD4 + C5 -> GND`
* `AVDD4 + C1 -> GND`
* `AVDD3 + C241 -> GND`
* `AVDD5 + C211 -> GND`
* `AVDD6 + C12 -> GND`
* `RBIAS + R5 -> GND`
* `XOSC_Q1 -> XTAL1`
* `XOSC_Q1 + C8 -> GND`
* `XOSC_Q2 -> XTAL1`
* `XOSC_Q2 + C9 -> GND`
* `P2_3/XOSC32K_Q2 -> XTAL2`
* `P2_3/XOSC32K_Q2 + CX -> GND`
* `P2_4/XOSC32K_Q1 -> XTAL2`
* `P2_4/XOSC32K_Q1 + CY -> GND`
* `RF_N + CW + CZ + CU -> Antena`
* `RF_N + CW + LY -> GND`
* `RF_P + CV + LX + CU -> Antena`
* `RF_P + CT -> GND`