# ESP-32-guide-for-everyone
• Complete ESP32 hardware &amp; pinout reference covering internal architecture, voltage regulation, communication protocols (I2C, SPI, UART), and safe GPIO selection rules.

![ESP32 Pinout Diagram](./Esp32-diagram.svg)


📋 Guide Overview

1. Architecture & Core Specifications
2. Board Components & Buttons
3. Power Supply & Voltage Regulation
4. Complete GPIO Pinout Breakdown
5. Communication Protocols (I2C, SPI, UART)
6. Pin Selection Cheat Sheet

1. Architecture & Core Specifications

The ESP32 (specifically the popular ESP32-WROOM-32 module found on most development boards) is a full System-on-Chip (SoC) engineered for high-speed processing and wireless applications.
• CPU Cores: Dual-Core 32-bit Tensilica Xtensa LX6 microprocessor (80 MHz up to 240 MHz).
	• Core 0 (PRO_CPU): Dedicated to handling wireless tasks (Wi-Fi and Bluetooth protocol stacks).
	• Core 1 (APP_CPU): Runs main user applications, sensor polling, and peripheral logic.
• Ultra-Low-Power (ULP) Co-processor: Secondary low-power processor that remains active during Deep Sleep, capable of reading ADC values and GPIOs while consuming microamps (µA).
• Memory Architecture:
	• 448 KB ROM: Stores core bootloaders and low-level system functions.
	• 520 KB SRAM: Divided into data and instruction memory for runtime variables and execution.
	• 4 MB External SPI Flash: Stores compiled firmware, file systems, and persistent storage (variants exist with 8 MB or 16 MB).
• Wireless Capabilities:
	• Wi-Fi: 802.11 b/g/n (2.4 GHz band only; 5 GHz is not supported) with Station (STA), Access Point (AP), and Wi-Fi Direct modes.
	• Bluetooth: Dual-mode Bluetooth v4.2 supporting Classic Bluetooth and Bluetooth Low Energy (BLE).
[!CAUTION]
3.3V Logic Level Only: Every GPIO pin on the ESP32 operates strictly at 3.3V. The pins are NOT 5V tolerant—applying 5V directly to any GPIO pin will permanently damage the chip.

2. Board Components & Buttons

A standard ESP32 DevKit (30-pin or 38-pin) integrates essential support hardware alongside the metal-shielded module:

Component	Function	Technical Details
USB-to-UART Bridge
	Serial Communication	Converts USB data to TX/RX serial signals (CP2102 or CH340).
Voltage Regulator
	Power Step-Down	AMS1117-3.3 drops 5V input down to a regulated 3.3V rail.
EN Button
	Hardware Reset	Pulls EN pin LOW to immediately reboot the chip.
BOOT Button
	Flashing Mode	Wired to GPIO 0. Hold while pressing EN to enter serial bootloader mode.
Power LED (Red)
	Power Indicator	Lights up whenever the 3.3V rail is active.
Status LED (Blue)
	User Indicator	Internally connected to GPIO 2 on most DevKit boards.

2. Board Components & ButtonsE-Tablolar'a aktar

3. Power Supply & Voltage Regulation

• USB Port (5V): Safest power input; routes current through a protection diode and the onboard 3.3V regulator.
• VIN / 5V Pin:
	• As Input: Accepts regulated 5V (or 7V–12V external supply, though 5V is recommended to avoid regulator overheating).
	• As Output: Outputs ~4.7V–5V when powered via USB.
• 3V3 Pin:
	• As Output: Delivers regulated 3.3V to external sensors (keep total draw under 500 mA).
	• As Input: Accepts a clean, externally regulated 3.3V source, bypassing the onboard regulator.
• GND Pins: Multiple ground pins distributed across both headers; all are internally tied together.
[!WARNING]
Wi-Fi Current Spikes (Brownout Risk): Activating the Wi-Fi radio causes sudden current spikes of 250 mA – 500 mA. Thin USB cables or weak power sources cause voltage drops, triggering the internal Brownout Detector and forcing random reboots.

4. Complete GPIO Pinout Breakdown


🔒 Input-Only Pins

• Pins: GPIO 34, GPIO 35, GPIO 36 (VP), GPIO 39 (VN)
• Rules: Strictly input only. Cannot be configured as outputs and lack internal pull-up or pull-down resistors. Always wire external 10kΩ resistors when using buttons on these pins.

⚙️ Strapping (Boot) Pins

• Pins: GPIO 0, GPIO 2, GPIO 5, GPIO 12, GPIO 15
• Rules: Read during the first milliseconds of startup to set boot and flash voltage modes:
	• GPIO 0: Must be HIGH for normal boot; pulling LOW enters firmware flashing mode.
	• GPIO 2: Must be LOW or floating during flashing (wired to onboard blue LED).
	• GPIO 5: Controls SDIO slave timing; outputs brief PWM at boot.
	• GPIO 12 (MTDI): Selects flash voltage. If pulled HIGH at boot, sets flash voltage to 1.8V instead of 3.3V, causing boot failure. Never pull GPIO 12 HIGH at startup.
	• GPIO 15 (MTDO): Controls serial boot log output; outputs brief PWM at boot.

🚫 SPI Flash Pins (Do Not Use)

• Pins: GPIO 6, GPIO 7, GPIO 8, GPIO 9, GPIO 10, GPIO 11
• Rules: Wired internally to the integrated SPI Flash chip. Connecting anything to these pins will crash the system or corrupt firmware.

📊 ADC (Analog-to-Digital Converter) Pins

Two 12-bit SAR ADC blocks (0 to 4095 reading 0V to 3.3V):
• ADC1 (Safe with Wi-Fi): GPIO 32, GPIO 33, GPIO 34, GPIO 35, GPIO 36, GPIO 39 (plus GPIO 37, GPIO 38 if exposed).
• ADC2 (Disabled during Wi-Fi): GPIO 0, GPIO 2, GPIO 4, GPIO 12, GPIO 13, GPIO 14, GPIO 15, GPIO 25, GPIO 26, GPIO 27.
[!IMPORTANT]
Because the Wi-Fi driver monopolizes the ADC2 hardware block, always use ADC1 pins (GPIO 32–39) for analog sensors whenever Wi-Fi is enabled.

🎛️ DAC, Touch, PWM & RTC Pins

• True 8-Bit DAC (Analog Voltage Output 0V–3.3V): GPIO 25 (DAC1), GPIO 26 (DAC2)
• Capacitive Touch Sensors (T0–T9): GPIO 4, GPIO 0, GPIO 2, GPIO 15, GPIO 13, GPIO 12, GPIO 14, GPIO 27, GPIO 33, GPIO 32
• PWM (LEDC): 16 independent channels available on any output-capable GPIO (excludes GPIO 34–39 and GPIO 6–11).
• RTC GPIOs (Deep Sleep Wake-Up): GPIO 0, GPIO 2, GPIO 4, GPIO 12–15, GPIO 25–27, GPIO 32–39

5. Communication Protocols (I2C, SPI, UART)


I2C (Default Hardware Bus)

• SDA (Data): GPIO 21
• SCL (Clock): GPIO 22

SPI (Default Hardware Buses)


Signal	VSPI (Primary Default)	HSPI (Secondary)
MOSI
	GPIO 23	GPIO 13
MISO
	GPIO 19	GPIO 12
SCLK
	GPIO 18	GPIO 14
CS / SS
	GPIO 5	GPIO 15

SPI (Default Hardware Buses)E-Tablolar'a aktar

UART (Hardware Serial)

• UART0 (GPIO 1 TX0, GPIO 3 RX0): Wired to USB bridge for flashing and serial monitor debugging.
• UART1 (GPIO 10 TX1, GPIO 9 RX1): Reserved for SPI Flash by default; must be remapped in software before use.
• UART2 (GPIO 17 TX2, GPIO 16 RX2): Free hardware serial port ready for GPS, GSM, or external modules.

6. Pin Selection Cheat Sheet


✅ SAFE ALL-PURPOSE (IN/OUT) : GPIO 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32, 33
📥 BEST FOR INPUTS / BUTTONS : GPIO 34, 35, 36, 39  (Requires external pull-up/down)
📡 BEST FOR ANALOG + WI-FI   : GPIO 32, 33, 34, 35, 36, 39  (ADC1 block)
⚠️ USE WITH CAUTION (BOOT)   : GPIO 0, 1, 2, 3, 5, 12, 13, 14, 15
❌ NEVER USE (INTERNAL FLASH): GPIO 6, 7, 8, 9, 10, 11
Kodu dikkatli kullanın.
