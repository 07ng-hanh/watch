# Smart Watch PCB — ESP8266 Biometric & Motion Wearable

![KiCad](https://img.shields.io/badge/EDA-KiCad%209%2F10-314CB0?logo=kicad&logoColor=white)
![PCB](https://img.shields.io/badge/PCB-4--Layer%20FR4%20(41.5×31.5%20mm)-2E7D32)
![MCU](https://img.shields.io/badge/MCU-ESP8266%20(ESP--12F)-E7352C?logo=espressif&logoColor=white)
![Sensor](https://img.shields.io/badge/HR%2FSpO2-MAX30102%20%2F%20MAX30100-0288D1)
![IMU](https://img.shields.io/badge/Accelerometer-MMA8452QT%20(GY--45)-6A1B9A)
![Charger](https://img.shields.io/badge/Power-LiPo%20%2B%20TP4056%20%2B%20DW01A-EF6C00)

Tài liệu thiết kế phần cứng cho dự án **đồng hồ đeo tay thông minh (Smart Watch)** sử dụng vi điều khiển **ESP8266 (ESP-12F)**, tích hợp cảm biến sinh trắc học đo nhịp tim/SpO₂, cảm biến gia tốc 3 trục, mạch sạc/bảo vệ pin LiPo và giao tiếp màn hình OLED 0.96 inch qua bus I2C.

---

## 1. Tổng quan & Kiến trúc phần cứng

Dựa trên kiến trúc BOM cốt lõi của dự án, mạch PCB hiện tại ánh xạ trực tiếp sang các linh kiện SMD nhỏ gọn để phù hợp kích thước đeo tay:

| Khối chức năng | BOM cốt lõi (Concept) | Linh kiện trên Schematic / PCB | Ghi chú kỹ thuật |
| :--- | :--- | :--- | :--- |
| **Vi điều khiển (MCU)** | ESP8266 (module ESP-12F) | `U1`: `ESP-12F` | Wi-Fi 802.11 b/g/n, footprint `RF_Module:ESP-12E`, đặt mặt `F.Cu` |
| **Cảm biến sinh trắc học** | MAX30100 (HR & SpO₂) | `U3`: `MAX30102` (14-OLGA) | Phiên bản nâng cấp cùng dòng với MAX30100, cấp nguồn kép `+1V8` & `+3V3`, đặt mặt `B.Cu` hướng về cổ tay |
| **Cảm biến chuyển động** | GY-45 / MMA8452Q (3-axis) | `U2`: `MMA8452QT` (16-QFN) | IC lõi của module GY-45, địa chỉ I2C `0x1C` (`SA0 = GND`), đặt mặt `B.Cu` |
| **Hiển thị** | OLED 0.96 inch (I2C) | Module rời ngoài PCB | Giao tiếp qua bus I2C chung (`SCL`, `SDA`) và nguồn `+3V3`/`GND` |
| **Quản lý nguồn & Sạc** | Pin LiPo + TP4056 | `U4`: `TP4056-42-ESOP8`<br>`U5`: `DW01A` + `Q1`: `FS8205A`<br>`U6`: `AP2112K-3.3`<br>`U7`: `XC6206PxxxMR` | Sạc tuyến tính LiPo 1-cell, bảo vệ quá sạc/xả/quá dòng, ổn áp LDO 3.3V (600 mA) & 1.8V |

### Sơ đồ khối hệ thống

```mermaid
flowchart LR
    USB["+5V USB (TP1/TP2)"] --> TP4056["U4: TP4056\nSạc LiPo ~255 mA\n+ LED báo trạng thái"]
    TP4056 --> BAT["Pin LiPo 3.7V\n(VBAT / BAT_N)"]
    BAT --- PROT["U5: DW01A + Q1: FS8205A\nBảo vệ pin 1-cell"]
    BAT --> LDO33["U6: AP2112K-3.3\n(+3V3 / 600 mA)"]
    BAT -->|"Cầu phân áp\nR5 100k / R10 24k"| ADC["U1: ADC (A0)"]

    LDO33 --> MCU["U1: ESP-12F\n(ESP8266 MCU)"]
    LDO33 --> LDO18["U7: XC6206\n(+1V8 LDO)"]
    LDO33 --> MMA["U2: MMA8452QT\n(3-Axis Accel, 0x1C)"]
    LDO33 --> MAX["U3: MAX30102\n(VLED+ 3.3V)"]
    LDO18 --> MAX_D["U3: MAX30102\n(VDD 1.8V)"]
    LDO33 --> OLED["OLED 0.96 inch\n(I2C ngoài PCB)"]

    MCU <-->|"I2C: SCL (GPIO9) / SDA (GPIO10)\nPull-up R8, R9 (4.7kΩ)"| MMA
    MCU <-->|"I2C"| MAX
    MCU <-->|"I2C"| OLED
    MMA -->|"INT1 → GPIO4"| MCU
    MAX -->|"INT_MAX → GPIO5\nPull-up R14 (4.7kΩ)"| MCU
    UART["TP5..TP9\nTXD / RXD / RST / GND / GPIO0"] <-->|"Nạp & Debug"| MCU
```

---

## 2. Sơ đồ nguyên lý (Schematic)

File nguồn: [`watch.kicad_sch`](./watch.kicad_sch) *(KiCad 10.0, khổ A4)*

![Schematic](./sch.png)

### Chi tiết các khối mạch

#### 2.1. Khối MCU (`U1: ESP-12F`)
- **Mạch kéo (Strapping / Boot):** `R6` (10 kΩ kéo `RST` lên `+3V3`), `R7` (10 kΩ kéo `EN` lên `+3V3`), `R11` (10 kΩ kéo `GPIO0` lên `+3V3`), `R12` (10 kΩ kéo `GPIO15` xuống `GND`).
- **Tụ lọc nguồn:** `C1` (100 nF) và `C2` (10 µF) đặt sát chân `VCC` (`+3V3`).
- **Pull-up I2C:** `R8` (4.7 kΩ cho `SCL`) và `R9` (4.7 kΩ cho `SDA`) kéo lên `+3V3`.
- **Đo điện áp pin qua ADC (`A0`):** Cầu phân áp `R5` (100 kΩ) và `R10` (24 kΩ) cho tỉ số:
  $$V_{A0} = V_{BAT} \times \frac{24}{100 + 24} \approx 0.1935 \times V_{BAT}$$
  Khi pin đầy `4.2 V`, điện áp đưa vào chân `A0` khoảng `0.813 V` (an toàn dưới ngưỡng tối đa `1.0 V` của ADC trên ESP-12F).

| Chân `U1` | Tên chân ESP-12F | Net trên Schematic/PCB | Chức năng |
| :---: | :--- | :--- | :--- |
| 1 | `RST` | `RST` *(xem mục 7)* | Reset chip |
| 2 | `ADC` | `/A0` | Đọc điện áp pin LiPo qua cầu phân áp |
| 3 | `EN` | `Net-(U1-EN)` | Chip enable (kéo lên `+3V3` qua `R7`) |
| 8 | `VCC` | `+3V3` | Nguồn chính 3.3V |
| 11 | `GPIO9` | `/SCL` | Xung nhịp I2C |
| 12 | `GPIO10` | `/SDA` | Dữ liệu I2C |
| 15 | `GND` | `GND` | Mass |
| 16 | `GPIO15` | `Net-(U1-GPIO15)` | Kéo xuống `GND` qua `R12` (chế độ boot) |
| 18 | `GPIO0` | `/GPIO0` | Vào chế độ nạp firmware (kéo lên `+3V3` qua `R11`) |
| 19 | `GPIO4` | `/INT1` | Ngắt từ cảm biến gia tốc `U2` |
| 20 | `GPIO5` | `/INT_MAX` | Ngắt từ cảm biến `U3` (pull-up `R14` 4.7 kΩ) |
| 21 | `GPIO3 / RXD` | `/RXD` | UART RX nạp/debug |
| 22 | `GPIO1 / TXD` | `/TXD` | UART TX nạp/debug |

#### 2.2. Khối cảm biến sinh trắc học (`U3: MAX30102` + `U7: XC6206PxxxMR`)
- Nguồn số `+1V8` cấp bởi LDO `U7` (`XC6206PxxxMR`, SOT-23-3), lọc đầu vào bằng `C12` (100 nF) & `C13` (4.7 µF) và lọc đầu ra/chân `VDD` bằng `C9` (100 nF) & `C14` (100 nF).
- Nguồn LED `VLED+` dùng trực tiếp `+3V3`, lọc bằng `C10` (10 µF) & `C11` (100 nF).
- Chân ngắt `INT` (active-low, open-drain) được kéo lên `+3V3` qua `R14` (4.7 kΩ) và nối về `GPIO5` (`INT_MAX`).

#### 2.3. Khối cảm biến gia tốc 3 trục (`U2: MMA8452QT`)
- Cấp nguồn `+3V3` cho `VDD` và `VDDIO`; chân `BYP` nối tụ decoupling `C8` (100 nF) xuống `GND`.
- Chân `SA0` nối `GND`, cố định địa chỉ I2C là `0x1C`.
- Chân ngắt `INT1` nối trực tiếp về `GPIO4` của ESP-12F; `INT2` để hở.

#### 2.4. Khối nguồn, sạc & bảo vệ (`U4`, `U5`, `Q1`, `U6`)
- **Mạch sạc `U4` (`TP4056-42-ESOP8`):**
  - Tụ lọc đầu vào `+5V`: `C3` (10 µF); tụ đầu ra pin `VBAT`: `C4` (10 µF) & `C6` (10 µF).
  - Điện trở cài dòng sạc `R3 = 4.7 kΩ` tại chân `PROG`:
    $$I_{BAT} \approx \frac{1200}{R_{PROG}} = \frac{1200}{4700} \approx 255\text{ mA}$$
    Mức dòng sạc phù hợp cho pin LiPo dung lượng nhỏ trên đồng hồ đeo tay (khoảng 250–500 mAh).
  - Bảo vệ nhiệt độ pin: cầu phân áp `R4` (10 kΩ) và thermistor `TH1` (10 kΩ NTC) nối vào chân `TEMP`.
  - Đèn LED báo trạng thái (SMD 0402): `D2` (Red LED + `R1` 1 kΩ) báo đang sạc (`~CHRG`); `D1` (Green LED + `R2` 1 kΩ) báo sạc đầy (`~STDBY`, silkscreen `FULL`).
- **Mạch bảo vệ pin `U5` (`DW01A`) + `Q1` (`FS8205A`):**
  - Chống quá sạc, quá xả và quá dòng/ngắn mạch cho cell LiPo 1S.
  - Mạch lọc/giới hạn dòng cho DW01A: `R15` (100 Ω), `C5` (100 nF) và `R13` (1 kΩ) tại chân `CS`.
  - Điều khiển hai MOSFET kênh N tích hợp trong `Q1` qua chân `OD` và `OC`.
- **Ổn áp hệ thống `U6` (`AP2112K-3.3`):**
  - LDO 3.3V dòng tối đa 600 mA, chân `EN` nối với `VBAT` (luôn bật khi có pin), tụ đầu ra `C7` (10 µF).

---

## 3. Thiết kế PCB & 3D Render

File nguồn: [`watch.kicad_pcb`](./watch.kicad_pcb) *(KiCad 9.0)*

![PCB Layout](./pcb.png)

### Hình ảnh 3D Render

| Mặt trước — Top (`F.Cu`) | Mặt sau — Bottom (`B.Cu`) |
| :---: | :---: |
| ![3D PCB Top View](./3d_f.png) | ![3D PCB Bottom View](./3d_b.png) |

### Thông số kỹ thuật PCB

| Thông số | Giá trị |
| :--- | :--- |
| **Kích thước bo mạch** | `41.50 mm × 31.50 mm` |
| **Độ dày bo** | `1.60 mm` (FR4, đồng `35 µm` / 1 oz) |
| **Số lớp (Layers)** | `4 lớp` (`F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`) |
| **Cấu trúc lớp (Stackup)** | `F.Cu`: Signal & Power (Top)<br>`In1.Cu`: Solid Plane `GND`<br>`In2.Cu`: Solid Plane `+3V3`<br>`B.Cu`: Signal & Sensors (Bottom) |
| **Số lượng footprint** | `55` (`34` mặt Top / `21` mặt Bottom) |
| **Số đoạn mạch (Segments)** | `310` (`190` `F.Cu`, `120` `B.Cu`) |
| **Độ rộng đường mạch** | Tín hiệu: `0.25–0.30 mm` • Nguồn: `0.60–1.00 mm` |
| **Số Via** | `28` (`19` via `0.8/0.4 mm`, `9` via `0.6/0.3 mm`) |
| **Đặc điểm thiết kế** | Vùng **Antenna Keep-Out Zone** cho ESP-12F; `6` fiducial (`FID1`–`FID6`, 3 mỗi mặt); silkscreen `@07ng.hanh` |

> Bố trí mặt sau (`B.Cu`) đặt `MAX30102` (`U3`) và `MMA8452QT` (`U2`) cùng các test point nguồn/nạp (`TP1`, `TP2`, `TP5`–`TP9`) giúp cảm biến sinh trắc học tiếp xúc trực tiếp với mặt cổ tay khi lắp vào vỏ đồng hồ.

---

## 4. Danh mục linh kiện (BOM)

| Designator | SL | Giá trị / Mã linh kiện | Footprint | Vai trò |
| :--- | :---: | :--- | :--- | :--- |
| `U1` | 1 | `ESP-12F` | `RF_Module:ESP-12E` | Vi điều khiển Wi-Fi ESP8266 |
| `U2` | 1 | `MMA8452QT` | `watch:XDCR_MMA8452QT` | Cảm biến gia tốc 3 trục I2C (GY-45 IC) |
| `U3` | 1 | `MAX30102` | `OptoDevice:Maxim_OLGA-14_3.3x5.6mm_P0.8mm` | Cảm biến nhịp tim & SpO₂ |
| `U4` | 1 | `TP4056-42-ESOP8` | `SOIC-8-1EP_3.9x4.9mm_P1.27mm_ThermalVias` | IC sạc pin LiPo 1-cell |
| `U5` | 1 | `DW01A` | `SOT-23-6` | IC bảo vệ pin LiPo |
| `U6` | 1 | `AP2112K-3.3` | `SOT-23-5` | LDO ổn áp 3.3V / 600 mA |
| `U7` | 1 | `XC6206PxxxMR` | `SOT-23-3` | LDO ổn áp 1.8V cho `MAX30102` |
| `Q1` | 1 | `FS8205A` | `watch:SOP65P640X120-8N` | Dual N-MOSFET bảo vệ pin |
| `D1` | 1 | Green LED | `LED_0402_1005Metric` | Báo sạc đầy (`~STDBY` / `FULL`) |
| `D2` | 1 | Red LED | `LED_0402_1005Metric` | Báo đang sạc (`~CHRG`) |
| `TH1` | 1 | `10K NTC` | `R_0603_1608Metric` | Cảm biến nhiệt pin cho `TP4056` |
| `R1`, `R2`, `R13` | 3 | `1K` | `R_0603_1608Metric` | Hạn dòng LED sạc & chân `CS` của `DW01A` |
| `R3`, `R8`, `R9`, `R14` | 4 | `4.7K` | `R_0603_1608Metric` | `RPROG` (`TP4056`), pull-up I2C & `INT_MAX` |
| `R4`, `R6`, `R7`, `R11`, `R12` | 5 | `10K` | `R_0603_1608Metric` | Cầu NTC, pull-up/down `RST`, `EN`, `GPIO0`, `GPIO15` |
| `R5` | 1 | `100K` | `R_0603_1608Metric` | Cầu phân áp đo pin (`VBAT → A0`) |
| `R10` | 1 | `24K` | `R_0603_1608Metric` | Cầu phân áp đo pin (`A0 → GND`) |
| `R15` | 1 | `100R` | `R_0603_1608Metric` | Điện trở nguồn `DW01A` (`VCC`) |
| `C1`, `C5`, `C8`, `C9`, `C11`, `C12`, `C14` | 7 | `100nF` | `C_0603_1608Metric` | Tụ decoupling / bypass |
| `C2`, `C3`, `C4`, `C6`, `C7`, `C10` | 6 | `10uF` | `C_0603_1608Metric` | Tụ lọc nguồn chính (`+5V`, `VBAT`, `+3V3`) |
| `C13` | 1 | `4.7uF` | `C_0603_1608Metric` | Tụ lọc đầu vào `U7` |
| `TP1`–`TP4` | 4 | TestPoint Ø2.0 mm | `TestPoint_Pad_D2.0mm` | Pad hàn nguồn `+5V`, `GND`, pin |
| `TP5`–`TP9` | 5 | TestPoint Ø1.5 mm | `TestPoint_Pad_D1.5mm` | Pad nạp UART & debug |
| `FID1`–`FID6` | 6 | Fiducial | `Fiducial_1mm_Mask2mm` | Điểm căn chỉnh SMT (3 Top / 3 Bottom) |

**Linh kiện / module ngoài PCB:**
- Màn hình **OLED 0.96 inch** giao tiếp I2C (SSD1306 / SH1106)
- **Pin LiPo 3.7 V** (1-cell)

---

## 5. Test Points & Hướng dẫn nạp Firmware

| Pad | Mặt PCB | Đường kính | Net | Chức năng |
| :---: | :---: | :---: | :--- | :--- |
| `TP1` | `B.Cu` | 2.0 mm | `+5V` | Cấp nguồn sạc USB 5V |
| `TP2` | `B.Cu` | 2.0 mm | `GND` | Mass nguồn sạc |
| `TP3` | `F.Cu` | 2.0 mm | `Net-(C6-Pad2)` | Pad cực dương pin `B+` *(xem mục 7)* |
| `TP4` | `F.Cu` | 2.0 mm | `/BAT_N` | Pad cực âm pin `B-` |
| `TP5` | `B.Cu` | 1.5 mm | `/TXD` | UART TX (nối RX của USB-UART 3.3V) |
| `TP6` | `B.Cu` | 1.5 mm | `/RXD` | UART RX (nối TX của USB-UART 3.3V) |
| `TP7` | `B.Cu` | 1.5 mm | `/<NO NET>` | Chân `RST` *(xem mục 7)* |
| `TP8` | `B.Cu` | 1.5 mm | `GND` | Mass nạp firmware |
| `TP9` | `B.Cu` | 1.5 mm | `/GPIO0` | Chọn chế độ bootloader |

**Quy trình nạp qua USB-UART (3.3 V):**
1. Nối `TP5 (TXD) ↔ RX`, `TP6 (RXD) ↔ TX`, `TP8 (GND) ↔ GND`.
2. Giữ `TP9 (GPIO0)` nối `GND` và kích xung `LOW` ngắn trên `TP7 (RST)` để đưa ESP-12F vào chế độ Flash.
3. Nạp firmware (chọn Flash Mode `DIO` hoặc `DOUT` — xem lưu ý bên dưới).
4. Thả `GPIO0` nổi (kéo lên `3.3 V` qua `R11`) và reset để chạy chương trình.

---

## 6. Cấu trúc Repository

| File | Mô tả |
| :--- | :--- |
| [`watch.kicad_sch`](./watch.kicad_sch) | File sơ đồ nguyên lý (KiCad Schematic) |
| [`watch.kicad_pcb`](./watch.kicad_pcb) | File thiết kế mạch in 4 lớp (KiCad PCB) |
| [`sch.png`](./sch.png) | Ảnh chụp sơ đồ nguyên lý |
| [`pcb.png`](./pcb.png) | Ảnh layout PCB 2D |
| [`3d_f.png`](./3d_f.png) | Ảnh 3D render PCB mặt trước (`F.Cu`) |
| [`3d_b.png`](./3d_b.png) | Ảnh 3D render PCB mặt sau (`B.Cu`) |

---

## 7. Ghi chú kỹ thuật & Checklist trước sản xuất

1. **Kết nối màn hình OLED 0.96 inch:** PCB hiện chưa có header riêng cho OLED; khi lắp ráp hoặc ở phiên bản kế tiếp cần câu/bổ sung 4 pad cho bus I2C (`+3V3`, `GND`, `SCL`, `SDA`).
2. **Chân I2C trên ESP-12F (`GPIO9`/`GPIO10`):** Hiện `SCL` và `SDA` dùng chân 11/12 của module ESP-12F. Trên ESP8266, các chân này dùng chung với SPI flash chế độ `QIO`, nên firmware cần biên dịch ở chế độ **`DIO`/`DOUT`** (hoặc ở bản rev sau cân nhắc chuyển I2C sang `GPIO4`/`GPIO5` để dùng ổn định hơn).
3. **Đồng bộ Schematic ↔ PCB cần kiểm tra trước khi đặt mạch:**
   - Trong [`sch.png`](./sch.png), hai nhãn khung văn bản **`BPM/SPO2 sensor`** và **`ACCELEROMETER SENSOR`** đang đặt hoán đổi vị trí nhau (`U2: MMA8452QT` nằm trong khung ghi BPM/SPO2 và `U3: MAX30102` nằm trong khung ghi Accelerometer).
   - Net `RST` trên PCB đang hiển thị tên `/<NO NET>` tại `U1.1`, `R6.2` và `TP7.1` — nên kiểm tra lại nhãn net và chạy **Update PCB from Schematic** + **DRC/ERC**.
   - Pad test pin dương `TP3` hiện gắn với `C6.2` (`Net-(C6-Pad2)`) thay vì nối trực tiếp vào `/VBAT`; cần xác nhận lại kết nối trên schematic trước khi xuất Gerber.
