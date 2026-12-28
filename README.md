📘 ESP32 and ESP32-S3 Development Guide

This document is prepared to introduce the core technical specifications, hardware capabilities, pin usage guidelines, and development ecosystems of the ESP32 and ESP32-S3 microcontroller families developed by Espressif Systems.

🔹 What is ESP32?

ESP32 is a versatile microcontroller designed for Internet of Things (IoT) and embedded system projects, offering low power consumption, high processing capacity, and integrated wireless connectivity.

⚙️ Core Hardware Features

• Processor Architecture: Dual-core Xtensa LX6 microprocessor operating at up to 240 MHz.
• Memory Structure: 520 KB internal SRAM and external SPI Flash memory support.
• Wireless Communication: Integrated 2.4 GHz Wi-Fi (802.11 b/g/n) and dual-mode Bluetooth (Classic Bluetooth and BLE 4.2).
• Peripherals: Multi-channel ADC (Analog-to-Digital Converter), DAC (Digital-to-Analog Converter), PWM, I2C, SPI, UART, and I2S interfaces.
• Operating Voltage: 3.3V logic level voltage.

💡 Primary Use Cases

• Smart home and building automation systems
• Wireless sensor networks and telemetry devices
• Audio streaming and Bluetooth-based control applications
• Industrial monitoring and remote data acquisition solutions

🔹 What is ESP32-S3?

ESP32-S3 is a next-generation microcontroller engineered to support high-speed data processing, native USB communication, and Edge AI applications on end devices.

⚙️ Core Hardware Features

• Processor Architecture: Dual-core Xtensa LX7 microprocessor reaching clock speeds up to 240 MHz.
• AI Acceleration: Vector instruction extensions that accelerate neural network computing and signal processing.
• Memory Structure: 512 KB internal SRAM with high-speed Octal SPI Flash and PSRAM support.
• Wireless Communication: Integrated 2.4 GHz Wi-Fi (802.11 b/g/n) and Bluetooth 5 (LE) with long-range communication support.
• Connectivity & Interfaces: Native USB OTG (On-The-Go) interface requiring no external converter, LCD display interfaces, camera interface (DVP), I2C, SPI, UART, I2S, and capacitive touch sensing pins.
• Operating Voltage: 3.3V logic level voltage.

💡 Primary Use Cases

• Voice recognition and image processing-based Edge AI projects
• Graphical user interface (GUI) touchscreens and Human-Machine Interface (HMI) systems
• USB HID (keyboard, game controller, steering wheel set, etc.) device emulations
• Advanced embedded systems requiring high memory and multiple pins

📌 Pin Usage Guidelines (Safe vs. Restricted Pins)

Selecting the right GPIO pins is essential to prevent boot failures, unexpected resets, or hardware malfunctions.

🟢 ESP32 Pin Guidelines

• Safe General-Purpose Pins: GPIO 4, GPIO 13, GPIO 14, GPIO 16, GPIO 17, GPIO 18, GPIO 19, GPIO 21 (Default I2C SDA), GPIO 22 (Default I2C SCL), GPIO 23, GPIO 25, GPIO 26, GPIO 27, GPIO 32, and GPIO 33 are generally safe for sensors, relays, and LEDs.
• Input-Only Pins (No Output/Pull-up): GPIO 34, GPIO 35, GPIO 36 (VP), and GPIO 39 (VN) can only be used as digital or analog inputs. They do not support output signals or internal pull-up/pull-down resistors.
• Strapping Pins (Use with Caution): GPIO 0, GPIO 2, GPIO 5, GPIO 12, and GPIO 15 determine the boot mode during startup. Pulling GPIO 12 HIGH or GPIO 2 HIGH at boot can prevent the board from starting properly.
• Pins to Avoid (Connected to Internal Flash): GPIO 6 through GPIO 11 are connected to the integrated SPI Flash memory. Connecting external components to these pins will crash the microcontroller.

🟢 ESP32-S3 Pin Guidelines

• Safe General-Purpose Pins: GPIO 1, GPIO 2, GPIO 4 through GPIO 18, GPIO 21, and GPIO 38 through GPIO 42 are well-suited for general digital, PWM, I2C, and SPI tasks.
• Native USB Pins (Keep Free for USB): GPIO 19 (USB D-) and GPIO 20 (USB D+) handle native USB communication. Avoid using them for external peripherals if you rely on USB programming or Serial Monitor debugging.
• Strapping Pins (Use with Caution): GPIO 0, GPIO 3, GPIO 45, and GPIO 46 control boot and voltage configurations. Avoid forcing their logic states during power-up.
• Pins to Avoid (Flash & Octal PSRAM): GPIO 26 through GPIO 32 are reserved for internal SPI Flash. Additionally, on boards equipped with Octal PSRAM (such as N16R8 models), GPIO 33 through GPIO 37 are occupied by PSRAM and must not be used.

🛠️ Development Environments and Software Support

Both microcontroller families can be programmed with full compatibility across widely used software development tools and libraries:
• ESP-IDF (Espressif IoT Development Framework): The official C/C++-based development framework provided by the manufacturer.
• Arduino IDE & PlatformIO: Popular development platforms offering rapid prototyping and extensive library support.
• MicroPython & CircuitPython: Interpreter environments enabling embedded system development using the Python language.

⚠️ Hardware Usage Notes

• Power Supply: Even when powered via the USB port or the 5V / VIN pin on development boards, the GPIO pins of the microcontrollers operate at a 3.3V logic level.
• Pin Safety: Applying 5V voltage directly to signal pins can cause permanent damage to the hardware; therefore, using a Logic Level Shifter is recommended when interfacing with 5V peripherals.
