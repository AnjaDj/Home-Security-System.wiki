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
<br>
![arhitektura_manja](https://github.com/user-attachments/assets/16b7f1be-1c53-44c7-b92d-03a0560bca0c) <br>

*Figure 1. Architecture Diagram*

The central component is the Raspberry Pi, which connects all parts of the system. Communication occurs through GPIO pins (for the buzzer, LEDs, and ADC) using the I2C communication protocol (for the ADC). Control over the LEDs, buzzer, and ADC converter is managed through drivers, with each component’s functions and actions clearly defined. Since drivers operate in kernel space, it is necessary to implement user applications that communicate with the kernel. For this purpose, both combined and individual test applications have been implemented.

The system architecture aligns with the problem description—each component should enable integration into the system while functioning as an independent (sub)unit.


***


### Components


| Name               | Value   | Description                                                                                                                                           |
|--------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Raspberry Pi 3B](https://us.rs-online.com/m/d/4252b1ecd92888dbb9d8a39b536e7bf2.pdf?srsltid=AfmBOopuMWE__UlFEXB8Dg3E9I9QXQBhpF5_x_ZwLhZAAsZbnHFg1q5O)    | /       | **Processor:** ARM Cortex-A53 64-bit quad-core processor. Clock frequency: 1.2 GHz. <br> **Memory:** 1 GB LPDDR2 SDRAM. <br> **Storage:** microSD card slot for OS and data storage. <br> **Ports:** 4 x USB 2.0 ports, standard HDMI, 10/100 Mbps Ethernet, 3.5mm audio output.<br> **Wireless:** Built-in Wi-Fi 802.11n and Bluetooth 4.2. <br> **GPIO:** 40-pin header, compatible with previous models for sensor and device connections. <br> **OS Support:** Supports Raspberry Pi OS (formerly Raspbian) and other Linux distros like Ubuntu Mate, OSMC, LibreELEC, etc. |
| [Red LED](https://www.farnell.com/datasheets/1498852.pdf)            | λ = 635nm    | A red LED that emits light when current flows through it. <br> **Voltage:** Typically between 1.8V and 2.2V. <br> **Current:** Typically 20 mA. <br> **Use:** Indicates errors or prohibited states. |
| [Yellow LED](https://www.farnell.com/datasheets/1660999.pdf)         | λ = 590nm    | **Voltage:** Typically between 2.0V and 2.5V. <br> **Current:** Typically 20 mA. <br> **Use:** Commonly used in traffic lights or as a warning indicator. |
| [Green LED](https://www.farnell.com/datasheets/2724776.pdf)          | λ = 520nm    | **Voltage:** Typically between 2.0V and 3.5V. <br> **Current:** Typically 20 mA. <br> **Use:** Often used in various devices as a status indication (e.g., successful operation). |
| ADC                | /       | ADC is a device that converts an analog signal to a digital signal. <br> **Resolution:** Expressed in bits (e.g., 8-bit, 10-bit, 12-bit). <br> **Max Frequency:** Indicates the speed of conversion. <br> **Use:** Used in projects requiring voltage, temperature, or humidity measurement. |
| [ADC12 Click](https://www.mikroe.com/adc-12-click?srsltid=AfmBOor6yvzt1cRAqaWoot99PDD1cWEmNeLn-xHVp58l0q1EZwqQ5ENH)        | /       | ADC12 Click is an add-on board for Raspberry Pi or MikroBUS platforms containing a 12-bit Analog-to-Digital Converter. <br> **Resolution:** 12-bit for precise measurement. <br> **Interface:** Communicates via I2C or SPI. <br> **Use:** Commonly used to measure temperature, voltage, or other analog signals. |
| [Buzzer](https://www.farnell.com/datasheets/2171929.pdf)             | I = ≥85dB       | Buzzer is a device that produces sound when current passes through it. <br> **Voltage:** Typically operates at 5V. <br> **Tone:** Can produce various frequencies depending on operation mode (active or passive); <br> **Here:** Active. <br> **Usage:** Used in alarms, signaling, and notification systems. |
| Passive Components | R = ~270Ω   | Resistors used for current limiting, in a pull-down configuration.                                                                                   |
| Wires              | /       | Conductive components that enable proper electrical connections within the system.                                                                   |


***


### Detailed Description of the System

A more detailed overview of the system, its components, and mechanisms for achieving the required functionalities is given in the following subsections.

- **Sensors, Diodes, and Buzzer**

The ADC12 Click generates a voltage at its output that is sensitive to movement above the motion sensor. Optimal sensitivity is achieved by positioning the sensor at a maximum of 15 centimeters from the object of interest (in this case, the ceiling and the upper part of the door). Movement is recognized based on the change in voltage generated at the output. To determine the voltage value that will be generated in conditions where there is no movement (let's call this the resting state), it is necessary to establish the lower and upper measurement limits of the sensor and place the value from the resting state within the obtained range.

Once the basic parameters are set, it is necessary to establish communication with the sensor and act according to its measurements. Since the voltage at the sensor output is analog, a 12-bit ADC is used to convert the analog voltage to digital. The ADC communicates with the Raspberry Pi via I2C communication protocol. What is important is that the 12-bit data on the Raspberry Pi will be converted into 16-bit data, which is easier for representation and manipulation. A driver for the ADC has been written in the kernel, addressing all aspects of the converter's operation—data reception, processing and interpretation of data, and generating necessary actions and responses.

After motion detection, a system of actions is triggered in case the presence of a person in the room is detected. The yellow diode lights up for two seconds, signaling that the process of entering and validating the password has begun, along with a countdown. A screen is displayed for the person to register as an employee or tenant (depending on the application area). In the implemented system, a test replacement application communicates with the user via a command prompt. For practical uses, it would be necessary to either integrate a mechanical-electrical keyboard into the system or some form of a screen where the user could interact with the system.

The user is allowed to enter the password within a defined time interval. Here, it is set to 30 seconds. If the user enters the correct password within this period, the green diode lights up for two seconds, indicating that the password is correct and access is granted. If the incorrect password is entered, the red diode lights up for two seconds. Password entry is allowed until the defined period expires.

After the expiration of the password entry and validation period, the buzzer starts buzzing for ten seconds to indicate an attempted unauthorized access, and a photo is taken with the camera and sent to the head of security.

Manipulation of the used components is carried out through functions defined within the driver for each of them. Thus, the functions `read`, `write`, `open`, `exit`, `release`, `stop`, and `start` implemented in the driver are called when needed, which is a relatively simple and easily understandable process, suitable for explaining and eventually approaching the end user.

- **Communication and Control Implementation**

For the system to function as expected, timely and uninterrupted communication is required. 

Direct communication between the Raspberry Pi and the diodes is established through GPIO pins. When it is necessary to turn on a diode, the pin value is directly set to a high logic level. This is enabled by built-in functions within the `gpio.h` library. Pin mapping is performed through the driver, requiring attention to the pin layout, their configuration for specific operating modes, and so on. Manipulating the state of the diodes is straightforward; it is necessary to call specific, predefined functions and ensure proper resource management.

The same type of communication is used for the buzzer.

In the case of the ADC, I2C communication is utilized. The ADC is connected to ports that deliver data to the Raspberry Pi. 

The communication process involves the following steps:
1. **Start Condition**: The Raspberry Pi sends a start condition to signal the beginning of a data transmission.
2. **Slave Address**: The address of the ADC12 click is sent, indicating which device the Raspberry Pi intends to communicate with.
3. **Register Selection**: The Raspberry Pi selects the appropriate register within the ADC12 for reading the desired data.
4. **Data Transmission**: The ADC sends the requested data back to the Raspberry Pi. The data is in digital format, allowing for easy manipulation and processing.
5. **Stop Condition**: Finally, the Raspberry Pi sends a stop condition to end the communication.

The ADC12 click provides a 12-bit resolution, which the Raspberry Pi can convert to a 16-bit format for easier representation and manipulation. The driver written for the ADC in the kernel manages all aspects of data reception, processing, interpretation, and the generation of required actions and responses. This ensures that the system can efficiently detect motion and respond accordingly.

- **Real-Time Control**

The system is designed to operate as a real-time system. For this reason, it must execute within certain deadlines. Specifically, this system can tolerate potential response delays, as the time taken for sending and receiving responses is not of primary importance. To ensure reliability and accuracy, a high-precision embedded timer of the Raspberry Pi is used, which can be started or stopped via system calls. A driver has been written to facilitate the connection through system calls, mapping the functions to be invoked when the user application writes a command to the system file.

- **User Interaction**

User interaction in the implemented system is at a low level. For the needs of this system, the interface must be simple and user-friendly, as it only implements password entry.

- **Physical Connection of the System**

Figure 2 shows the system diagram, along with the connected components.

![system](https://github.com/user-attachments/assets/1bc700d9-7dbb-4165-bedc-5cc0fbca9e61)

*Figure 2. System in real life*



***

###  Implementation

- **Rough Analysis**

Drivers are implemented in the kernel. Their implementation consists of several common segments. Figure 3 shows the general process of implementation.

![driver_manji](https://github.com/user-attachments/assets/2f715736-1461-421d-b192-060aa920c69c)

*Figure 3. Basic Steps in Writing a Driver*

- **Code Snippets of Significant Parts**

Here are some important code snippets that reflect individual functionalities.<br>

Listing 1 shows the part related to communication between the Raspberry Pi and the ADC converter. First, a request for establishing communication is sent, then a one-second wait for a response occurs, and data reception from the sensor begins. The data reception starts, with readings taken twenty times, after which the average value of the obtained data is calculated for accuracy and precision.


> ```c
> /* Slanje poruke za pokretanje ADC konverzije  */
> i2c_master_send(i2c_client_device, &INIT_ADC_CONVERSION_MESSAGE, 1);
> 
> hrtimer_start(&mytimer, ktime_set(1,0), CLOCK_MONOTONIC);
> 
> /* Citanje podataka sa senzora (I2C klijenta) u 2B buffer  */
> i2c_master_recv(i2c_client_device, digital_voltage_value, 2);
> 
> i2c_master_send(i2c_client_device, &SHUTDOWN_ADC_CONVERSION_MESSAGE, 1);
> 
> data_size = strlen(digital_voltage_value);
> uint16_t temp = digital_voltage_value[0]<<8 | digital_voltage_value[1];
> avg += temp;
> ```

_**Listing 1.** Part of the function for reading related to communication via the I2C protocol_


The activation of the diodes is performed in parallel with the timer's operation, meaning that it simultaneously checks which diode should be activated. The color of the diode is chosen in the user space, and the `write` function is used to signal which diode should be turned on.

> ```c
> enum hrtimer_restart timer_callback(struct hrtimer* timer)
> {
>     printk(KERN_INFO "hrtimer handler called!\n");
>     if (strcmp(flag,"YELLOW")==0){
>         printk(KERN_INFO "YELLOW LED (GPIO_06) ON\n");
>         ClearGpioPin(GPIO_06);
>     }
>     else if (strcmp(flag,"GREEN")==0){
>         printk(KERN_INFO "GREEN LED (GPIO_13) ON\n");
>         ClearGpioPin(GPIO_13);
>     }
>     else if(strcmp(flag,"RED")==0){
>         printk(KERN_INFO "RED LED (GPIO_19) ON\n");
>         ClearGpioPin(GPIO_19);
>     }
>     kfree(flag);
>     return HRTIMER_NORESTART;
> }
> ```

_**Listing 2.** Activating LEDs with simultaneous timer execution_

To sound the buzzer, it is necessary to explicitly call the `write` function from user space, after which the buzzer is activated for one hundred seconds. This signals that an unauthorized access 

> ```c
> static void buzz(int duration) 
> {
>     double period = 1 / FREQUENCY;
>     period *= MULTIPLIER;
>     long int end_time = jiffies + msecs_to_jiffies(duration);
>     while (time_before(jiffies, end_time)) 
>     {
>         SetGpioPin(GPIO_21);
>         hrtimer_start(&mytimer, ktime_set(1,0), CLOCK_MONOTONIC);
>     }
> }
> ```

_**Listing 3.** Activating the Buzzer_

The timer stop is performed in a separate driver that serves for communication between the kernel and user space. The implementation in the communication and kernel driver of the timer is shown in Listing 4 and Listing 5.


> ```c
> static ssize_t stop_timer_store(struct kobject *kobj, struct kobj_attribute *attr, const char *buf, size_t count) {
>     if (strncmp(buf, "stop", 4) == 0) {
>         // Implement your timer stop functionality here
>         printk(KERN_INFO "Timer stopped\n");
>     }
>     return count;
> } 
> ```


_**Listing 4.** Part of the Driver Showing Timer Stop Implementation_


> ```c
> static ssize_t stop_timer(struct device *dev, struct device_attribute *attr, const char *buf, size_t count) 
> {
>     printk(KERN_INFO "Timer interrupted by user.\n");
>     running = false;
>     hrtimer_cancel(&countdown_timer); 
>     running = 0;
>     return count;
> }
> ```

_**Listing 5.** Stopping the Timer in the Driver_


The function for taking a photograph after the alarm is activated is implemented as shown in Listing 6. The execution flow is tied to the parent and child process, requiring checks to determine whether the process has completed and how it has concluded.


> ```c
> void takePic (char* filename)
> {
>         // ako je povratna vrijednost fork()=0, nalazimo se u child procesu
>         if((pid = fork()) == 0){
>                 execl("/usr/bin/rpicam-still",
>                         "/usr/bin/rpicam-still",
>                         "-n",
>                         "-o",
>                         filename,
>                         NULL);
>                 // Ako execl ne uspije, exit sa greskom
>                 _exit(1);
>         }
> 
>         /*ako je povratna vrijednost fork() pozitivno, znaci da se nalazimo
>         u parent procesu i povratna vrijednost je PID child procesa
>         */ 
>         else if (pid > 0){
>                 int status;
>                 waitpid(pid, &status, 0); // Cekaj da child proces zavrsi
>         }
>         else{
>         // Ako fork ne uspije
>         perror("Fork failed");
>         }
> }
> ```

_**Listing 6.** Taking a Photograph After Alarm Activation_