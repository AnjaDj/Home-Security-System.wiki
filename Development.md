### Project objective

The main idea behind choosing this project topic was to cover the material learned during the semester, particularly related to cross-compiling, writing drivers in kernel space and using them, and logically integrating a system capable of responding to the required real-time demands. The implementation of such a system was suitable because the topic itself is accessible and widely understood, can be practically applied, and is well-aligned with the course objectives. Alongside the covered material, communication protocols and electronics knowledge are also applied, creating a connection between various fields of expertise.

***

### Project Scope

This project includes the development of a security system for a business facility, which comprises the following components and functionalities:

- **Hardware Components:**
   1. Raspberry Pi 3B V1.2 as the central control unit.
   2. Door motion detection sensor (ADC12 click and converter).
   3. Buzzer (piezo speaker) that activates in case of failed access validation.
   4. Red LED light that activates in an alarm situation.
   5. Green LED light that activates upon correct entry of access credentials.
   6. Camera, to capture a photo in case of unauthorized access.

- **Software Functionalities:**
   1. **Presence detection:** The sensor detects the presence of a person upon entry into the facility.
   2. **Password validation:** The user must enter the correct password within 30 seconds. Upon successful entry, the system deactivates.
   3. **Alarm activation:** If the user enters an incorrect password or does not enter it within the set time, the system activates an alarm and notifies the head of security via SMS or email.
   4. **Photo transmission:** A photo of the individual attempting unauthorized access is sent along with the message to the head of security.

- **Notification Interface:**
   1. SMS or email to notify the responsible person of a potential security incident.

- **Real-World Testing:**
   1. Testing functionalities in conditions similar to real-world scenarios (presence detection, password validation, alarm activation).

The project does not include:

- Advanced verification methods, such as biometrics.
- Remote control capability through a mobile app.
- Integration with existing surveillance systems.

The goal is to implement a basic security system that is flexible and can later be upgraded with additional functionalities to meet specific user needs.


***

### Technologies and Tools

- **Development Tools:** <br>
The central development tool is the Raspberry Pi 3B V1.2, whose GPIO pins are used for communication and system component connections. It enables hardware linking of modules and implementation of communication protocols at the physical layer. Other hardware components include LED diodes, a piezo buzzer, an ADC12 click sensor, and an ADC converter.

- **Software Tools:** <br>
The code is written in the C programming language. The integrated development environments used are Visual Studio Code and Notepad++ with a C language plugin. The compiler used is GCC (GNU Compiler Collection) version 12.2.0. The `gpio.h` library is used to facilitate working with GPIO pins. Interaction with the Raspberry Pi is conducted through the command line.

- **Operating System:** <br>
The installed operating system is 32-bit Raspbian, version 6.6.51.


***

### Architecture 


The architecture diagram is shown in Figure 1.

![arhitektura](https://github.com/user-attachments/assets/28a97e52-7db3-4090-aa1f-bfe116bd0ecb)

*Figure 1. Architecture Diagram*

The central component is the Raspberry Pi, which connects all parts of the system. Communication occurs through GPIO pins (for the buzzer, LEDs, and ADC) using the I2C communication protocol (for the ADC). Control over the LEDs, buzzer, and ADC converter is managed through drivers, with each component’s functions and actions clearly defined. Since drivers operate in kernel space, it is necessary to implement user applications that communicate with the kernel. For this purpose, both combined and individual test applications have been implemented.

The system architecture aligns with the problem description—each component should enable integration into the system while functioning as an independent (sub)unit.


***


### Components


| Name               | Value   | Description                                                                                                                                           |
|--------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Raspberry Pi 3B](https://us.rs-online.com/m/d/4252b1ecd92888dbb9d8a39b536e7bf2.pdf?srsltid=AfmBOopuMWE__UlFEXB8Dg3E9I9QXQBhpF5_x_ZwLhZAAsZbnHFg1q5O)    | /       | **Processor:** ARM Cortex-A53 64-bit quad-core processor. Clock frequency: 1.2 GHz. <br> **Memory:** 1 GB LPDDR2 SDRAM. <br> **Storage:** microSD card slot for OS and data storage. <br> **Ports:** 4 x USB 2.0 ports, standard HDMI, 10/100 Mbps Ethernet, 3.5mm audio output.<br> **Wireless:** Built-in Wi-Fi 802.11n and Bluetooth 4.2. <br> **GPIO:** 40-pin header, compatible with previous models for sensor and device connections. <br> **OS Support:** Supports Raspberry Pi OS (formerly Raspbian) and other Linux distros like Ubuntu Mate, OSMC, LibreELEC, etc. |
| [Red LED](https://www.farnell.com/datasheets/1498852.pdf)            | $ \lambda $ = 635nm    | A red LED that emits light when current flows through it. <br> **Voltage:** Typically between 1.8V and 2.2V. <br> **Current:** Typically 20 mA. <br> **Use:** Indicates errors or prohibited states. |
| [Yellow LED](https://www.farnell.com/datasheets/1660999.pdf)         | $ \lambda $ = 590nm    | **Voltage:** Typically between 2.0V and 2.5V. <br> **Current:** Typically 20 mA. <br> **Use:** Commonly used in traffic lights or as a warning indicator. |
| [Green LED](https://www.farnell.com/datasheets/2724776.pdf)          | $ \lambda $ = 520nm    | **Voltage:** Typically between 2.0V and 3.5V. <br> **Current:** Typically 20 mA. <br> **Use:** Often used in various devices as a status indication (e.g., successful operation). |
| ADC                | /       | ADC is a device that converts an analog signal to a digital signal. <br> **Resolution:** Expressed in bits (e.g., 8-bit, 10-bit, 12-bit). <br> **Max Frequency:** Indicates the speed of conversion. <br> **Use:** Used in projects requiring voltage, temperature, or humidity measurement. |
| [ADC12 Click](https://www.mikroe.com/adc-12-click?srsltid=AfmBOor6yvzt1cRAqaWoot99PDD1cWEmNeLn-xHVp58l0q1EZwqQ5ENH)        | /       | ADC12 Click is an add-on board for Raspberry Pi or MikroBUS platforms containing a 12-bit Analog-to-Digital Converter. <br> **Resolution:** 12-bit for precise measurement. <br> **Interface:** Communicates via I2C or SPI. <br> **Use:** Commonly used to measure temperature, voltage, or other analog signals. |
| [Buzzer](https://www.farnell.com/datasheets/2171929.pdf)             | I= ≥85dB       | Buzzer is a device that produces sound when current passes through it. <br> **Voltage:** Typically operates at 5V. <br> **Tone:** Can produce various frequencies depending on operation mode (active or passive); <br> **Here:** Active. <br> **Use:** Used in alarms, signaling, and notification systems. |
| Passive Components | R= ~270Ω   | Resistors used for current limiting, in a pull-down configuration.                                                                                   |
| Wires              | /       | Conductive components that enable proper electrical connections within the system.                                                                   |
