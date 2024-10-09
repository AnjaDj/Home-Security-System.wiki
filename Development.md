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

**Raspberry Pi 3B**  
- **Processor**: ARM Cortex-A53, 64-bit quad-core processor.  
  Clock Frequency: 1.2 GHz.  
- **Memory**: 1 GB LPDDR2 SDRAM.  
- **Storage**: microSD card for OS installation and data storage.  
- **Ports**:  
  - USB Ports: 4 x USB 2.0 ports.  
  - HDMI: Standard HDMI for connecting to monitors and TVs.  
  - Ethernet: 10/100 Mbps Ethernet port.  
  - Audio: 3.5mm audio output.  
- **Wireless Connection**:  
  - Built-in Wi-Fi 802.11n.  
  - Built-in Bluetooth 4.2 for connecting to wireless devices.  
- **GPIO**: 40-pin GPIO header, compatible with previous models, for connecting various sensors and devices.  
- **Operating System**: Supports Raspberry Pi OS (formerly known as Raspbian) but can run other Linux distributions like Ubuntu Mate, OSMC, LibreELEC, etc.

**LED Red**  
- 5 mm Red LED (Light Emitting Diode), a semiconductor component that emits light (red color) when current flows through it.  
- **Characteristics**:  
  - Voltage: Typically between 1.8V and 2.2V.  
  - Current: Typically 20 mA.  
  - **Application**: Error or unauthorized state signaling.

**LED Yellow**  
- 5 mm Yellow LED  
- **Characteristics**:  
  - Voltage: Typically between 2.0V and 2.5V.  
  - Current: Typically 20 mA.  
  - **Application**: Commonly used in traffic lights or as a warning indicator.

**LED Green**  
- 5 mm Green LED  
- **Characteristics**:  
  - Voltage: Typically between 2.0V and 3.5V.  
  - Current: Typically 20 mA.  
  - **Application**: Commonly used in various devices as a status indicator (indicating successful action).

**ADC**  
- ADC is a device that converts an analog signal to a digital signal.  
- **Characteristics**:  
  - Resolution: Expressed in bits (e.g., 8-bit, 10-bit, 12-bit).  
  - Max Frequency: How quickly it can convert an analog signal.  
  - **Application**: Used in projects where voltage, temperature, humidity, etc., need to be measured.

**ADC12 Click**  
- ADC12 Click is an additional board (click board) for Raspberry Pi or MikroBUS platforms that includes a 12-bit ADC (Analog-to-Digital Converter).  
- **Characteristics**:  
  - Resolution: 12 bits, enabling precise measurement.  
  - Interface: Typically communicates over I2C or SPI.  
  - **Application**: Commonly used to measure temperature, voltage, or other analog signals.

**Buzzer**  
- A buzzer is a device that produces sound when current flows through it.  
- **Characteristics**:  
  - Voltage: Typically operates at 5V.  
  - Tone: Can produce various frequencies depending on operation mode (active or passive).  
    - In this case: Active.  
  - **Application**: Used in alarms, signaling, notifications, and other projects requiring sound production.

**Passive Components**  
- ~270Ω Resistors used to limit current in a pull-down configuration.

**Wires (Jumpers)**  
- Conductive components enabling proper system connection and operation.
