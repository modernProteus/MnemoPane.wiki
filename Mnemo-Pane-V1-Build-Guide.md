# 🛠 MnemoPane – V1 Build Guide (Feather ESP32-S3 TFT)

This guide walks through assembling the V1 MnemoPane hardware platform using the Adafruit Feather ESP32-S3 TFT and the Waveshare 7.3" color e-paper display.

V1 is designed to be clean, modular, and upgrade-friendly.

---

# 1️⃣ Bill of Materials

## Core Components

1. [Adafruit ESP32-S3 Reverse TFT Feather - 4MB Flash, 2MB PSRAM, STEMMA QT](https://www.adafruit.com/product/5691)
2. [7.3inch_e-Paper_HAT_(E)](https://www.waveshare.com/wiki/7.3inch_e-Paper_HAT_(E))
3. microSD SPI module
     * [UMLIFE Micro SD SDHC TF Card Adapter Reader Module with SPI Interface Level Conversion Chip Compatible with Arduino Raspberry PI 10pcs](https://a.co/d/0bvY8AvM)
     * [2PCS Micro SD Card Module TF Card Memory Storage Adapter Reader Board SPI Interface with Integrated Circuit Breakout for Arduino for Raspberry Pi](https://a.co/d/0eVf8N4y)
4. [MakerHawk 3.7V 3000mAh LiPo Battery](https://a.co/d/0hyACJzb)
5. Passive NFC tag (optional)

## Recommended Supporting Items

* Short JST extension cable (optional)
* 26–28 AWG stranded wire
* Heat shrink tubing
* M2.5 / M3 standoffs
* 3D printed electronics tray (or mounting plate)

---

# 2️⃣ System Architecture Overview

LiPo → Feather onboard charger → 3.3V system rail
Feather → SPI → e-paper display
Feather → SPI → microSD module

Single shared SPI bus with separate chip select (CS) lines.

No external boost module required for V1.

---

# 3️⃣ Wiring Plan

## SPI Bus (Shared)

* SCK → Feather SCK
* MOSI → Feather MOSI

## e-Paper Connections

* CS_EPD → Dedicated GPIO
* DC → Dedicated GPIO
* RST → Dedicated GPIO
* BUSY → Dedicated GPIO
* VCC → 3.3V
* GND → GND

## microSD Connections

* CS_SD → Dedicated GPIO
* VCC → 3.3V
* GND → GND

⚠ Use separate CS lines for SD and e-paper.

⚠ Keep SPI wires short to reduce signal instability.

(GPIO assignments defined in firmware documentation.)

---

# 4️⃣ Power Setup

1. Connect LiPo to Feather JST port.
2. Verify USB-C charging functionality.
3. Confirm battery polarity before first power-up.
4. Ensure battery is not under mechanical stress in enclosure.

The Feather handles charging automatically.

Future expansion: MAX17048 fuel gauge (I2C).

---

# 5️⃣ Initial Hardware Validation (Before Mounting)

Perform these tests before installing into enclosure:

### ✅ Test 1 – Feather Boot

* Power via USB
* Confirm serial output

### ✅ Test 2 – e-Paper Initialization

* Run display test sketch
* Confirm panel refresh completes
* Ensure BUSY pin behavior is correct

### ✅ Test 3 – SD Card Mount

* Format microSD (FAT32)
* Confirm file read/write

### ✅ Test 4 – Power Stability

* Trigger display refresh
* Confirm no brownout or reset

Do not proceed to enclosure mounting until all tests pass.

---

# 6️⃣ Enclosure Integration

## Mounting Strategy

* Use a removable electronics tray
* Avoid placing pressure directly on display surface
* Provide cable channel for ribbon/wires
* Keep USB-C port accessible for service

## Battery Placement

* Flat against back panel
* Secured with strap or foam
* Avoid sharp edges contacting pouch

## NFC Placement (Optional)

* Behind lower corner of frame
* Avoid placing behind metal

---

# 7️⃣ Firmware Bring-Up Sequence

Recommended order of development:

1. Display test pattern
2. SD file access
3. Single-image render pipeline
4. Setup AP + Wi-Fi pairing
5. Admin UI upload
6. Slideshow scheduler
7. Deep sleep cycle
8. OTA integration

---

# 8️⃣ Operational Guidelines

* Do not refresh display more frequently than recommended (≥15 minutes).
* Always send panel to sleep after refresh.
* Never remove power during active refresh.
* Ensure SD card is properly seated before boot.

---

# 9️⃣ Future Upgrade Path

V1 enclosure is designed to support:

* Larger PSRAM ESP32 board (V2)
* External power subsystem
* Fuel gauge integration
* Physical buttons (optional)

Maintain modular wiring to simplify future transitions.

---

MnemoPane V1 is intentionally minimal — a calm foundation for future evolution.