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