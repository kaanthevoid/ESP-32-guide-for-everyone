🧠 Internal SoC Architecture Diagram

FLOWCHART
flowchart TB
    subgraph SOC["ESP32 / ESP32-S3 System-on-Chip (3.3V Logic)"]
        direction TB
        subgraph CORES["Dual-Core 32-Bit Processor (Up to 240 MHz)"]
            C0["Core 0 (PRO_CPU)<br/>Wi-Fi & Bluetooth Stacks"]
            C1["Core 1 (APP_CPU)<br/>User App & AI Vector SIMD (S3)"]
            ULP["ULP Co-Processor<br/>Deep Sleep Sensor Monitor"]
        end

        subgraph MEM["Memory Subsystem"]
            ROM["Internal ROM<br/>Bootloader"]
            SRAM["Internal SRAM<br/>520 KB / 512 KB"]
            FLASH["External SPI Flash & Octal PSRAM<br/>(GPIO 6-11 on ESP32 | GPIO 26-37 on S3)"]
        end

        subgraph PERIPH["Hardware Peripherals"]
            ADC["12-Bit SAR ADC<br/>ADC1 (Wi-Fi Safe) & ADC2"]
            COMM["GPIO Matrix Buses<br/>I2C / SPI / UART / I2S / PWM"]
            USB["Native USB OTG (S3 Only)<br/>GPIO 19 (D-) & GPIO 20 (D+)"]
        end
    end

    PWR["5V USB / VIN Input"] --> REG["3.3V Voltage Regulator (AMS1117 / LDO)"]
    REG --> SOC
Kodu dikkatli kullanın.

📋 Guide Overview

1. ESP32 vs ESP32-S3 Hardware Comparison
2. Board Components & Buttons
3. Power Supply & Voltage Regulation
4. Classic ESP32 (WROOM-32) Pinout & Rules
5. ESP32-S3 (WROOM-1 / N16R8) Pinout & Rules
6. Communication Protocols (I2C, SPI, UART)
7. Master Pin Selection Cheat Sheet

1. ESP32 vs ESP32-S3 Hardware Comparison


Feature	Classic ESP32 (WROOM-32)	ESP32-S3 (WROOM-1)
CPU Architecture
	Dual-Core Xtensa LX6 (240 MHz)	Dual-Core Xtensa LX7 (240 MHz) + AI Vector SIMD
Internal SRAM
	520 KB	512 KB
External PSRAM
	Usually none on standard DevKits	Up to 8 MB / 16 MB Octal PSRAM (N8R8 / N16R8)
Bluetooth
	Bluetooth v4.2 (Classic + BLE)	Bluetooth 5.0 (BLE only — no Classic BT audio)
Native USB OTG
	❌ No (requires CP2102 / CH340 chip)	✅ Yes (GPIO 19 D-, GPIO 20 D+ built-in USB)
True DAC Output
	✅ Yes (GPIO 25, GPIO 26)	❌ No (must use PWM or external DAC)
GPIO Count
	34 physical GPIOs (4 input-only)	45 programmable GPIOs (all bidirectional)
Logic Voltage
	3.3V strictly	3.3V strictly

1. ESP32 vs ESP32-S3 Hardware ComparisonE-Tablolar'a aktar
[!CAUTION]
3.3V Logic Level Only: Every GPIO pin on both the ESP32 and ESP32-S3 operates strictly at 3.3V. The pins are NOT 5V tolerant—applying 5V directly to any GPIO pin will permanently destroy the chip.

2. Board Components & Buttons


Component	Function	Technical Details
USB Interface
	Serial & Flashing	Classic ESP32 uses CP2102/CH340. ESP32-S3 DevKits often feature two USB-C ports (UART bridge + native USB OTG).
Voltage Regulator
	Power Step-Down	AMS1117-3.3 (or LDO) drops 5V input down to a regulated 3.3V rail.
EN / RST Button
	Hardware Reset	Pulls EN pin LOW to immediately reboot the microcontroller.
BOOT Button
	Flashing Mode	Wired to GPIO 0. Hold while pressing EN/RST to enter serial bootloader mode.
Onboard LED / RGB
	Status Indicator	Classic ESP32 has a blue LED on GPIO 2. ESP32-S3 DevKits feature an addressable WS2812 RGB LED on GPIO 48 (or GPIO 38).

2. Board Components & ButtonsE-Tablolar'a aktar

3. Power Supply & Voltage Regulation

• USB Port (5V): Safest power input; routes current through a protection diode and the onboard 3.3V regulator.
• VIN / 5V Pin:
	• As Input: Accepts regulated 5V (recommended to prevent regulator overheating).
	• As Output: Outputs ~4.7V–5V when powered via USB.
• 3V3 Pin:
	• As Output: Delivers regulated 3.3V to external sensors (keep total draw under 500 mA).
	• As Input: Accepts a clean, externally regulated 3.3V source, bypassing the onboard regulator.
• GND Pins: Multiple ground pins distributed across both headers; all are internally tied together.
[!WARNING]
Wi-Fi Current Spikes (Brownout Risk): Activating the Wi-Fi radio causes sudden current spikes of 250 mA – 500 mA. Thin USB cables or weak power sources cause voltage drops, triggering the internal Brownout Detector and forcing random reboots.

4. Classic ESP32 (WROOM-32) Pinout & Rules


🔒 Input-Only Pins

• Pins: GPIO 34, GPIO 35, GPIO 36 (VP), GPIO 39 (VN)
• Rules: Strictly input only. Cannot be configured as outputs and lack internal pull-up or pull-down resistors. Always wire external 10kΩ resistors when using buttons on these pins.

⚙️ Strapping (Boot) Pins

• Pins: GPIO 0, GPIO 2, GPIO 5, GPIO 12, GPIO 15
• Rules:
	• GPIO 0: Must be HIGH for normal boot; pulling LOW enters firmware flashing mode.
	• GPIO 2: Must be LOW or floating during flashing (wired to onboard blue LED).
	• GPIO 5: Controls SDIO slave timing; outputs brief PWM at boot.
	• GPIO 12 (MTDI): Selects flash voltage. If pulled HIGH at boot, sets flash voltage to 1.8V instead of 3.3V, causing boot failure. Never pull GPIO 12 HIGH at startup.
	• GPIO 15 (MTDO): Controls serial boot log output; outputs brief PWM at boot.

🚫 SPI Flash Pins (Do Not Use)

• Pins: GPIO 6, GPIO 7, GPIO 8, GPIO 9, GPIO 10, GPIO 11
• Rules: Wired internally to the integrated SPI Flash chip. Connecting anything to these pins will crash the system or corrupt firmware.

📊 ADC, DAC & Touch Pins (Classic ESP32)

• ADC1 (Safe with Wi-Fi): GPIO 32, GPIO 33, GPIO 34, GPIO 35, GPIO 36, GPIO 39 (plus GPIO 37, GPIO 38 if exposed).
• ADC2 (Disabled during Wi-Fi): GPIO 0, GPIO 2, GPIO 4, GPIO 12–15, GPIO 25–27.
• True 8-Bit DAC: GPIO 25 (DAC1), GPIO 26 (DAC2).
• Capacitive Touch (T0–T9): GPIO 4, GPIO 0, GPIO 2, GPIO 15, GPIO 13, GPIO 12, GPIO 14, GPIO 27, GPIO 33, GPIO 32.

5. ESP32-S3 (WROOM-1 / N16R8) Pinout & Rules

The ESP32-S3 has no input-only pins (all exposed GPIOs support both input and output), but introduces strict rules for Octal PSRAM and Native USB:

🚫 SPI Flash & Octal PSRAM Pins (Do Not Use)

• Internal SPI Flash Pins: GPIO 26, GPIO 27, GPIO 28, GPIO 29, GPIO 30, GPIO 31, GPIO 32 — Never use these pins.
• Octal PSRAM Pins (N8R8 / N16R8 Boards): GPIO 33, GPIO 34, GPIO 35, GPIO 36, GPIO 37
	• Rule: On boards equipped with 8 MB Octal PSRAM (such as ESP32-S3-WROOM-1-N16R8), GPIO 35, GPIO 36, and GPIO 37 are physically occupied by the PSRAM data bus. Do not connect external hardware to GPIO 35–37 on R8 models.

🔌 Native USB OTG Pins

• Pins: GPIO 19 (USB_D-), GPIO 20 (USB_D+)
• Rule: Dedicated to the built-in USB transceiver. Avoid wiring external sensors here if you use the native USB port for programming, serial output, or USB HID emulation.

⚙️ Strapping (Boot) Pins (ESP32-S3)

• Pins: GPIO 0, GPIO 3, GPIO 45, GPIO 46
• Rules:
	• GPIO 0: Boot mode select (HIGH = normal boot, LOW = USB/UART download mode).
	• GPIO 3: JTAG signal source selection.
	• GPIO 45: Selects VDD_SPI flash voltage (LOW = 3.3V, HIGH = 1.8V). Never pull GPIO 45 HIGH at startup.
	• GPIO 46: Input-only strapping pin during boot; controls ROM serial boot log printing.

📊 ADC & Touch Pins (ESP32-S3)

• ADC1 (Safe with Wi-Fi — 10 Channels): GPIO 1 through GPIO 10.
• ADC2 (Disabled during Wi-Fi — 10 Channels): GPIO 11 through GPIO 20.
• Capacitive Touch (T1–T14): GPIO 1 through GPIO 14.
• No Internal DAC: Unlike the classic ESP32, the ESP32-S3 has no internal DAC pins (use PWM or external I2S DAC).
[!IMPORTANT]
On both chips, the Wi-Fi driver monopolizes ADC2. Always use ADC1 pins (GPIO 32–39 on Classic ESP32; GPIO 1–10 on ESP32-S3) for analog sensors whenever Wi-Fi is enabled.

6. Communication Protocols (I2C, SPI, UART)


Classic ESP32 Default Buses

• I2C: GPIO 21 (SDA), GPIO 22 (SCL)
• VSPI (Primary SPI): GPIO 23 (MOSI), GPIO 19 (MISO), GPIO 18 (SCLK), GPIO 5 (CS)
• HSPI (Secondary SPI): GPIO 13 (MOSI), GPIO 12 (MISO), GPIO 14 (SCLK), GPIO 15 (CS)
• UART0 (USB): GPIO 1 (TX0), GPIO 3 (RX0)
• UART2 (Free): GPIO 17 (TX2), GPIO 16 (RX2)

ESP32-S3 Default Buses

(Note: The S3 GPIO Matrix allows remapping peripherals to almost any safe GPIO, but common DevKit defaults are:)
• I2C: GPIO 8 (SDA), GPIO 9 (SCL)
• SPI (FSPI / SPI2): GPIO 11 (MOSI), GPIO 13 (MISO), GPIO 12 (SCLK), GPIO 10 (CS)
• UART0 (UART USB Bridge): GPIO 43 (TX0), GPIO 44 (RX0)

7. Master Pin Selection Cheat Sheet

text
=== CLASSIC ESP32 (WROOM-32) ===
✅ SAFE ALL-PURPOSE (IN/OUT) : GPIO 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33
📥 INPUT ONLY (NO PULL-UP)   : GPIO 34, 35, 36, 39  (Requires external 10kΩ resistor)
Kodu dikkatli kullanın.
