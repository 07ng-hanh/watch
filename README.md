# Smart Watch PCB — ESP8266 Biometric & Motion Wearable

![KiCad](https://img.shields.io/badge/EDA-KiCad%209%2F10-314CB0?logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB-4--Layer%20FR4%20(41.5×31.5%20mm)-2E7D32)
![MCU](https://img.shields.io/badge/MCU-ESP8266%20(ESP--12F)-E7352C?logo=espressif&logoColor=white)
![Sensor](https://img.shields.io/badge/HR%2FSpO2-MAX30102%20%2F%20MAX30100-0288D1)
![IMU](https://img.shields.io/badge/Accelerometer-MMA8452QT%20(GY--45)-6A1B9A)
![Charger](https://img.shields.io/badge/Power-LiPo%20%2B%20TP4056%20%2B%20DW01A-EF6C00)

Hardware design documentation for a **Smart Watch** wearable built around the **ESP8266 (ESP-12F)** microcontroller, integrating a biometric heart-rate/SpO₂ sensor, a 3-axis accelerometer, LiPo charging and protection circuitry, and an I2C interface for a 0.96-inch OLED display.

---

## 1. Overview & Hardware Architecture

Based on the project's core BOM architecture, the PCB maps directly to compact SMD components suitable for a wearable form factor:

| Functional Block | Core BOM (Concept) | Schematic / PCB Components | Technical Notes |
| :--- | :--- | :--- | :--- |
| **Microcontroller (MCU)** | ESP8266 (ESP-12F module) | `U1`: `ESP-12F` | 802.11 b/g/n Wi-Fi, `RF_Module:ESP-12E` footprint, placed on `F.Cu` |
| **Biometric Sensor** | MAX30100 (HR & SpO₂) | `U3`: `MAX30102` (14-OLGA) | Upgraded part in the same family as MAX30100, dual `+1V8` & `+3V3` rails, placed on `B.Cu` facing the wrist |
| **Motion Sensor** | GY-45 / MMA8452Q (3-axis) | `U2`: `MMA8452QT` (16-QFN) | Core IC of the GY-45 module, I2C address `0x1C` (`SA0 = GND`), placed on `B.Cu` |
| **Display** | 0.96-inch OLED (I2C) | External module (off-board) | Connected via the shared I2C bus (`SCL`, `SDA`) and `+3V3`/`GND` |
| **Power & Charging** | LiPo Battery + TP4056 | `U4`: `TP4056-42-ESOP8`<br>`U5`: `DW01A` + `Q1`: `FS8205A`<br>`U6`: `AP2112K-3.3`<br>`U7`: `XC6206PxxxMR` | Single-cell LiPo linear charger, overcharge/overdischarge/overcurrent protection, 3.3V (600 mA) & 1.8V LDO regulators |

### System Block Diagram

```mermaid
flowchart LR
    USB["+5V USB (TP1/TP2)"] --> TP4056["U4: TP4056\nLiPo Charger ~255 mA\n+ Status LEDs"]
    TP4056 --> BAT["3.7V LiPo Battery\n(VBAT / BAT_N)"]
    BAT --- PROT["U5: DW01A + Q1: FS8205A\n1-Cell Battery Protection"]
    BAT --> LDO33["U6: AP2112K-3.3\n(+3V3 / 600 mA)"]
    BAT -->|"Voltage Divider\nR5 100k / R10 24k"| ADC["U1: ADC (A0)"]

    LDO33 --> MCU["U1: ESP-12F\n(ESP8266 MCU)"]
    LDO33 --> LDO18["U7: XC6206\n(+1V8 LDO)"]
    LDO33 --> MMA["U2: MMA8452QT\n(3-Axis Accel, 0x1C)"]
    LDO33 --> MAX["U3: MAX30102\n(VLED+ 3.3V)"]
    LDO18 --> MAX_D["U3: MAX30102\n(VDD 1.8V)"]
    LDO33 --> OLED["0.96-inch OLED\n(Off-board I2C)"]

    MCU <-->|"I2C: SCL (GPIO9) / SDA (GPIO10)\nPull-ups R8, R9 (4.7kΩ)"| MMA
    MCU <-->|"I2C"| MAX
    MCU <-->|"I2C"| OLED
    MMA -->|"INT1 → GPIO4"| MCU
    MAX -->|"INT_MAX → GPIO5\nPull-up R14 (4.7kΩ)"| MCU
    UART["TP5..TP9\nTXD / RXD / RST / GND / GPIO0"] <-->|"Flashing & Debug"| MCU
```

---

## 2. Schematic

Source file: [`watch.kicad_sch`](./watch.kicad_sch) *(KiCad 10.0, A4 sheet)*

![Schematic](./sch.png)

### Circuit Block Details

#### 2.1. MCU Block (`U1: ESP-12F`)
- **Strapping / Boot Resistors:** `R6` (10 kΩ pull-up on `RST` to `+3V3`), `R7` (10 kΩ pull-up on `EN` to `+3V3`), `R11` (10 kΩ pull-up on `GPIO0` to `+3V3`), `R12` (10 kΩ pull-down on `GPIO15` to `GND`).
- **Decoupling Capacitors:** `C1` (100 nF) and `C2` (10 µF) placed near `VCC` (`+3V3`).
- **I2C Pull-Ups:** `R8` (4.7 kΩ on `SCL`) and `R9` (4.7 kΩ on `SDA`) tied to `+3V3`.
- **Battery Voltage Sensing (`A0`):** Resistor divider `R5` (100 kΩ) and `R10` (24 kΩ) scales `VBAT` as:
  $$V_{A0} = V_{BAT} \times \frac{24}{100 + 24} \approx 0.1935 \times V_{BAT}$$
  At a full charge of `4.2 V`, `A0` reads approximately `0.813 V` (safely below the ESP-12F ADC `1.0 V` maximum).

| `U1` Pin | ESP-12F Pin Name | Schematic / PCB Net | Function |
| :---: | :--- | :--- | :--- |
| 1 | `RST` | `RST` | Hardware reset |
| 2 | `ADC` | `/A0` | Battery voltage measurement via divider |
| 3 | `EN` | `Net-(U1-EN)` | Chip enable (pulled up to `+3V3` via `R7`) |
| 8 | `VCC` | `+3V3` | Main 3.3V supply |
| 11 | `GPIO9` | `/SCL` | I2C clock |
| 12 | `GPIO10` | `/SDA` | I2C data |
| 15 | `GND` | `GND` | Ground |
| 16 | `GPIO15` | `Net-(U1-GPIO15)` | Pulled down to `GND` via `R12` (boot mode) |
| 18 | `GPIO0` | `/GPIO0` | Flash mode select (pulled up to `+3V3` via `R11`) |
| 19 | `GPIO4` | `/INT1` | Interrupt from `U2` accelerometer |
| 20 | `GPIO5` | `/INT_MAX` | Interrupt from `U3` biometric sensor (`R14` 4.7 kΩ pull-up) |
| 21 | `GPIO3 / RXD` | `/RXD` | UART RX for flashing/debug |
| 22 | `GPIO1 / TXD` | `/TXD` | UART TX for flashing/debug |

#### 2.2. Biometric Sensor Block (`U3: MAX30102` + `U7: XC6206PxxxMR`)
- Digital rail `+1V8` is regulated by `U7` (`XC6206PxxxMR`, SOT-23-3), filtered with `C12` (100 nF) and `C13` (4.7 µF) on the input and `C9` (100 nF) and `C14` (100 nF) on the output/`VDD` rail.
- Optical LED rail `VLED+` runs directly from `+3V3`, bypassed with `C10` (10 µF) and `C11` (100 nF).
- Open-drain active-low `INT` output is pulled up to `+3V3` via `R14` (4.7 kΩ) and routed to `GPIO5` (`INT_MAX`).

#### 2.3. 3-Axis Accelerometer Block (`U2: MMA8452QT`)
- Supplied from `+3V3` on `VDD` and `VDDIO`; internal regulator bypass pin `BYP` uses `C8` (100 nF) to `GND`.
- `SA0` is tied to `GND`, selecting I2C address `0x1C`.
- `INT1` routes directly to `GPIO4` on the ESP-12F; `INT2` is left unconnected.

#### 2.4. Power, Charging & Protection Block (`U4`, `U5`, `Q1`, `U6`)
- **Charger `U4` (`TP4056-42-ESOP8`):**
  - Input decoupling on `+5V`: `C3` (10 µF); battery output capacitors on `VBAT`: `C4` (10 µF) & `C6` (10 µF).
  - Charge current programming resistor `R3 = 4.7 kΩ` on `PROG`:
    $$I_{BAT} \approx \frac{1200}{R_{PROG}} = \frac{1200}{4700} \approx 255\text{ mA}$$
    Suitable for compact smartwatch LiPo cells (typically 250–500 mAh).
  - Thermal monitoring: `R4` (10 kΩ) and thermistor `TH1` (10 kΩ NTC) form a divider connected to `TEMP`.
  - Status LEDs (0402 SMD): `D2` (Red LED + `R1` 1 kΩ) indicates charging (`~CHRG`); `D1` (Green LED + `R2` 1 kΩ) indicates charge complete (`~STDBY`, silkscreen `FULL`).
- **Battery Protection `U5` (`DW01A`) + `Q1` (`FS8205A`):**
  - Protects the 1S LiPo cell against overcharge, overdischarge, and overcurrent/short-circuit events.
  - Current-sense and supply filtering: `R15` (100 Ω), `C5` (100 nF), and `R13` (1 kΩ) on `CS`.
  - Controls the dual N-channel MOSFET in `Q1` via `OD` and `OC`.
- **System Regulator `U6` (`AP2112K-3.3`):**
  - 3.3V, 600 mA low-dropout regulator with `EN` tied to `VBAT` (always enabled while a battery is connected) and `C7` (10 µF) output capacitor.

---

## 3. PCB Layout & 3D Renders

Source file: [`watch.kicad_pcb`](./watch.kicad_pcb) *(KiCad 9.0)*

![PCB Layout](./pcb.png)

### 3D PCB Renders

| Top Side (`F.Cu`) | Bottom Side (`B.Cu`) |
| :---: | :---: |
| ![3D PCB Top View](./3d_f.png) | ![3D PCB Bottom View](./3d_b.png) |

### PCB Specifications

| Parameter | Value |
| :--- | :--- |
| **Board Dimensions** | `41.50 mm × 31.50 mm` |
| **Board Thickness** | `1.60 mm` (FR4, `35 µm` / 1 oz copper) |
| **Layer Count** | `4 layers` (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) |
| **Stackup** | `F.Cu`: Signal & Power (Top)<br>`In1.Cu`: Solid `GND` Plane<br>`In2.Cu`: Solid `+3V3` Plane<br>`B.Cu`: Signal & Sensors (Bottom) |
| **Footprint Count** | `55` (`34` Top / `21` Bottom) |
| **Trace Segments** | `310` (`190` on `F.Cu`, `120` on `B.Cu`) |
| **Trace Widths** | Signal: `0.25–0.30 mm` • Power: `0.60–1.00 mm` |
| **Via Count** | `28` (`19` vias at `0.8/0.4 mm`, `9` vias at `0.6/0.3 mm`) |
| **Design Features** | Dedicated **Antenna Keep-Out Zone** for ESP-12F; `6` fiducials (`FID1`–`FID6`, 3 per side); silkscreen `@07ng.hanh` |

> Placing `MAX30102` (`U3`) and `MMA8452QT` (`U2`) along with the power/programming test points (`TP1`, `TP2`, `TP5`–`TP9`) on the bottom side (`B.Cu`) lets the optical heart-rate/SpO₂ sensor sit directly against the wrist when mounted in a watch enclosure.

---

## 4. Bill of Materials (BOM)

| Designator | Qty | Value / Part | Footprint | Function |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | `ESP-12F` | `RF_Module:ESP-12E` | ESP8266 Wi-Fi microcontroller |
| `U2` | 1 | `MMA8452QT` | `watch:XDCR_MMA8452QT` | 3-axis I2C accelerometer (GY-45 IC) |
| `U3` | 1 | `MAX30102` | `OptoDevice:Maxim_OLGA-14_3.3x5.6mm_P0.8mm` | Heart-rate & SpO₂ biometric sensor |
| `U4` | 1 | `TP4056-42-ESOP8` | `SOIC-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` | Single-cell LiPo battery charger |
| `U5` | 1 | `DW01A` | `SOT-23-6` | LiPo battery protection IC |
| `U6` | 1 | `AP2112K-3.3` | `SOT-23-5` | 3.3V / 600 mA LDO regulator |
| `U7` | 1 | `XC6206PxxxMR` | `SOT-23-3` | 1.8V LDO regulator for `MAX30102` |
| `Q1` | 1 | `FS8205A` | `watch:SOP65P640X120-8N` | Dual N-MOSFET for battery protection |
| `D1` | 1 | Green LED | `LED_0402_1005Metric` | Charge complete indicator (`~STDBY` / `FULL`) |
| `D2` | 1 | Red LED | `LED_0402_1005Metric` | Charging indicator (`~CHRG`) |
| `TH1` | 1 | `10K NTC` | `R_0603_1608Metric` | Battery temperature thermistor for `TP4056` |
| `R1`, `R2`, `R13` | 3 | `1K` | `R_0603_1608Metric` | LED current limiting & `DW01A` `CS` resistor |
| `R3`, `R8`, `R9`, `R14` | 4 | `4.7K` | `R_0603_1608Metric` | `RPROG` (`TP4056`), I2C & `INT_MAX` pull-ups |
| `R4`, `R6`, `R7`, `R11`, `R12` | 5 | `10K` | `R_0603_1608Metric` | NTC divider, `RST`/`EN`/`GPIO0`/`GPIO15` strapping |
| `R5` | 1 | `100K` | `R_0603_1608Metric` | Battery divider high-side (`VBAT → A0`) |
| `R10` | 1 | `24K` | `R_0603_1608Metric` | Battery divider low-side (`A0 → GND`) |
| `R15` | 1 | `100R` | `R_0603_1608Metric` | `DW01A` supply filter resistor (`VCC`) |
| `C1`, `C5`, `C8`, `C9`, `C11`, `C12`, `C14` | 7 | `100nF` | `C_0603_1608Metric` | Decoupling / bypass capacitors |
| `C2`, `C3`, `C4`, `C6`, `C7`, `C10` | 6 | `10uF` | `C_0603_1608Metric` | Bulk supply capacitors (`+5V`, `VBAT`, `+3V3`) |
| `C13` | 1 | `4.7uF` | `C_0603_1608Metric` | Input filter capacitor for `U7` |
| `TP1`–`TP4` | 4 | TestPoint Ø2.0 mm | `TestPoint_Pad_D2.0mm` | `+5V`, `GND`, and battery solder pads |
| `TP5`–`TP9` | 5 | TestPoint Ø1.5 mm | `TestPoint_Pad_D1.5mm` | UART flashing & debug pads |
| `FID1`–`FID6` | 6 | Fiducial | `Fiducial_1mm_Mask2mm` | SMT alignment markers (3 Top / 3 Bottom) |

**Off-board Components / Modules:**
- **0.96-inch OLED display** (I2C, SSD1306 / SH1106)
- **3.7 V LiPo battery** (1-cell)

---

## 5. Test Points & Firmware Flashing

| Pad | PCB Side | Diameter | Net | Function |
| :---: | :---: | :---: | :--- | :--- |
| `TP1` | `B.Cu` | 2.0 mm | `+5V` | 5V USB charging input |
| `TP2` | `B.Cu` | 2.0 mm | `GND` | Charging input ground |
| `TP3` | `F.Cu` | 2.0 mm | `Net-(C6-Pad2)` | Battery positive pad (`B+`) |
| `TP4` | `F.Cu` | 2.0 mm | `/BAT_N` | Battery negative pad (`B-`) |
| `TP5` | `B.Cu` | 1.5 mm | `/TXD` | UART TX (connect to USB-UART 3.3V RX) |
| `TP6` | `B.Cu` | 1.5 mm | `/RXD` | UART RX (connect to USB-UART 3.3V TX) |
| `TP7` | `B.Cu` | 1.5 mm | `/<NO NET>` | Reset (`RST`) |
| `TP8` | `B.Cu` | 1.5 mm | `GND` | Programming ground |
| `TP9` | `B.Cu` | 1.5 mm | `/GPIO0` | Bootloader mode select |

**USB-UART (3.3 V) Flashing Procedure:**
1. Wire `TP5 (TXD) ↔ RX`, `TP6 (RXD) ↔ TX`, and `TP8 (GND) ↔ GND`.
2. Pull `TP9 (GPIO0)` to `GND` and pulse `TP7 (RST)` `LOW` briefly to enter UART bootloader mode.
3. Upload firmware using `DIO` or `DOUT` flash mode.
4. Release `GPIO0` (pulled high to `3.3 V` via `R11`) and reset the board to boot into the application.

---

## 6. Repository Structure

| File | Description |
| :--- | :--- |
| [`watch.kicad_sch`](./watch.kicad_sch) | KiCad schematic source file |
| [`watch.kicad_pcb`](./watch.kicad_pcb) | 4-layer KiCad PCB layout file |
| [`sch.png`](./sch.png) | Exported schematic diagram image |
| [`pcb.png`](./pcb.png) | 2D PCB layout image |
| [`3d_f.png`](./3d_f.png) | 3D PCB top render (`F.Cu`) |
| [`3d_b.png`](./3d_b.png) | 3D PCB bottom render (`B.Cu`) |
