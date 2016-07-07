# GPIO Input, Output, Blink LED

This tutorial demonstrates how the template created in [tutorial step 2](https://github.com/OliviliK/STM32F103/wiki/Tutorial2_LOCM3Template) is used to enable **General Purpose I/O** access using the LibOpenCM3 library functions.

Additional demonstrations are for 
  * Bit-Banding usage with LOCM3
  * Data Watchpoint and Trace Unit (DWT) usage for time measurements and delays
  * EmBitz optimization impact to performance

## 1. GPIO Project

The first project is for a Nucleo-F103RB program that copes the value of the blue user button (PC13) to the green LED (PA5).  If you are using different board, adjust these pin assignments accordingly.

### 1.1 GPIO_in_out Project

When starting EmBitz, you see the New from template dialog when creating a **New project**.

![New Project](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/01_New_Project.png)

Select the **User templates** and **LOCM3_F103RB**

![New_From_User Template](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/02_New_From_UserTemplate.png)

**Make new folder** for the new project. After creating the folder, select it again to get rigth text into Folder field. Use **GPIO_in_out** both as the folder name and the project name.

![New_Project_Location](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/03_New_Project_Location.png)

### 1.2 GPIO_in_out Program

Open the main.c program and modify the template text to the following.

#### 1.2.1 Update Header Text

Don't forget to enter GPIO_in_out in front of Main.c because quite often you will have multiple main.c programs open and you need to avoid the hazard to modify a wrong one.

![Basic IO](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/04_Basic_IO.png)

#### 1.2.2 Include Files

Add paths for Reset and Clock Control (**rcc**) and General Purpose I/O (**gpio**). Look [tutorial 2](https://github.com/OliviliK/STM32F103/wiki/Tutorial2_LOCM3Template) step 2.3 to see how **S:\libopencm3\include** was added as search directory.  In other words <libopencm3/stm32/rcc.h> is located at _S:/libopencm3/include/libopencm3/stm32/rcc.h_, where S: is a Windows drive mapped to the real location of libopencm3.

#### 1.2.3 RCC Initialization

The STM MCU devices are intended for battery operated applications where power consumption is critical.  For that reason there are several mechanisms to manage power usage.  One of those is the clock signal for peripheral devices.  Each GPIO port has its own clock signal. The Port A and Port C are activated by

  `rcc_peripheral_clcok_enable(RCC_GPIOA);`

  `rcc_peripheral_clcok_enable(RCC_GPIOC);`

#### 1.2.4 GPIO Setup

After the MCU reset, all GPIO pins are set to Floating Digital Inputs.  This means that a setup is not required for active inputs where the voltage is driven both towards GND and VCC.  Due to static charges, an unconnected Floating Digital Input can read either 0 or 1.

The setup has two parameter **mode** and **configuration**. The available modes are

  * Input (default after reset)
  * Output mode at 10 MHz maximum speed
  * Output mode at 2 MHz maximum speed
  * Output mode at 50 MHz maximum speed

If mode specifies input, configuration can be

  * Analog input
  * Floating input
  * Pull up/down input

If mode specifies output, configuration can be

  * Digital push-pull
  * Digital open drain
  * Alternate function push-pull or analog output
  * Alternate function open drain or analog output

If node/configuration specifies pull up/down input, then a gpio_clear call is used to select pull down resistor and gpio_set call is used to select pull down resistor.  For example if a simple button is used, then it can be

  * connected to VCC and the input should use pull down resistor (default after reset)
  * connected to GND and the input should use pull up resistor using **gpio_set** call

#### 1.2.5 GPIO Read and Write

The 'gpio_port_read(GPIOC)' function reads the current value of all 16 pins connected to Port C. A mask, such as '& BIT13', has to be used to read a single pin (or multiple pins). The blue user button is a switch connected between the input and GND.  Externally, the input is connected to VCC through a resistor that is charging a capacitor connected to ground for filtering.  In other words, the capacitor is parallel with the switch.

When the blue user button is pressed, the pin value is 0. An unpressed button returns 1.

The 'gpio_set(GPIOA,GPIO5)' and 'gpio_clear(GPIOA,GPIO5)' functions are used to write 1 or 0 to pin PA5.  The green LED and a resistor is connected between the output and GND.  In other words, by writing 1 turns the LED on.

#### 1.2.6 Button Wave Forms

The PC13 is used as an digital input, but the actual signal is an analog voltage.  When the button is pressed, the perceived value goes from 1 to 0 "immediately" and the capacitor filters out all the bouncing effects. This is not guaranteed in all conditions. This screenshot shows that it takes around 0.7 microseconds to copy the button value into LED.

![Falling Edge](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/04a_PC13_FallingEdge.png)

If PC13 is connected with pull down resistor to GND then it is working against the external resistor.  When the button is released, there are some bouncing effects as can be seen below.  See the 3 shark teeth before a continuous starts.  Another observation is that the MCU uses a lower threshold value than the logic analyzer.  This creates the illusion that the LED is turned on, before the button is released.

![Rising Edge ODR = 0](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/04b_PC13_RisingEdge_ODR0.png)

If PC13 is connected with pull up resistor to VCC then it is supporting the external resistor.  This can be done with

**`gpio_set(GPIOC,GPIO13);`**

When the button is released, the are less bouncing effects.  There are two smaller shark teeth.

![Rising Edge ODR = 1](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/04c_PC13_RisingEdge_ODR1.png)

### 1.3 Compiled Code

By default, the code is compiled without any optimization. You can observe the main pattern, how the parameters are transferred through registers r0 - r3 and the return value is transferred through r0.  The code size in the while loop is 0x204 - 0x1e2 = 34 bytes.

![Default_Compiled_Code](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/05_Default_Compiled_Code.png)

Press **Alt-F7** to see Project build options.  Those can be changed to every target, such as debug and release, individually or by selecting project name in left upper corner, all targets at the same time.  The Optimization dialog is not selected as default, the dialog selection is in field called categories.

![Default_Optimization](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/06_Default_Optimizatioon.png)

Change the optimization for speed.

![Optimized_Speed](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/07_Optimized_Speed.png)

Load the optimized code to target (use F8) and observe how the size is reduce to 0x1FE - 0x1E0 = 30 bytes.

![Optimized_Compilation](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/08_Optimized_Compilation.png)

## 2. Bit-banding Usage for GPIO Read and Write

This technology is defined for Cortex M3 and M4.  It has it's unique advantages as described in [blog post](http://olliesworkshops.blogspot.com/2016/06/cortex-m3-gbio-register-access-with.html). It is not supported in Cortex M7. It is faster than any library call mechanism.  It is slower than macro based invocations in case the target pin is known at build time.

If a target pin is identified at run-time, then two parameter values (port and pin) have to be processed.  In that case bit-banding is faster and simpler.

Because Bit-banding is not widely known and understood, it would be better to use the standard methods for readability.

Here is the same program that copies blue user button into green led. The bit-banding functions, such as BBIO_PERIPH is defined in <libopencm3/cm3/common.h>.

![BitBand_IO](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/09_BitBand_IO.png)

In the input_pin and output_pin functions, the magic numbers have the following explanations

  * 0x42210100 = 0x4200 0000 for peripheral bit band area, 0x21 0000 for GPIO offset in that area, 0x100 for IDR offset
  * 0x42210180 = 0x4200 0000 for peripheral bit band area, 0x21 0000 for GPIO offset in that area, 0x180 for ODR offset
  * 0x8000 = number of bytes used by each GPIO port in bit-banding area
  * 4 = allocate a full 32-bit word for every bit in peripheral registers


### 2.1 Compiled BB Default Code

The while loop code size is reduced to 0x296 - 0x28C = 10 bytes.

![BB_Default_Optimization](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/10_BB_Default_Optimization.png)

### 2.2 Compiled Optimized BB Code

After optimaztion, the while loop code size is 0x214 - 0x20C = 8 bytes.

![BB_Speed_Optimized](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/11_BB_Speed_Optimized.png)

## 3. Blink Program

The delay mechanism is implmented by using Data Watchpoint and Trace Unit functions.

  * dwt_enable_cycle_counter() does the required initialization
  * dwt_read_cycle_counter() returns a value of the consumed CPU cycles

In this simplified implementation of microsecond delay (delay_us), a rough assumption is made that the STM32F103 nominal speed of 72 MHz is used.  In coming tutorial steps for GD32F103, it will be shown how other clock speeds are used and how the delay_us works properly.

![Blink](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/12_Blink.png)

The delay value is controlled by the blue user button (PC13).

  * when button is down, the pin value is 1, and the delay value is 50000 us (= 50 ms)
  * when button is up, the pin value is 0, and the delay value is 200000 us (= 200 ms)

In other words, the button allows changing the blinking frequency between 2.5 Hz and 10 Hz.

## 4. Speed Measurements

This program allows easy performance comparison between the bit-banding and normal library calls.  In both cases, the output is changed without any delays 10 times generating 5 narrow pulses.

![Speed Measurement](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/13_SpeedMeasurement.png)

### 4.1 Optimization Level 0, No Optimization

#### 4.1.1 Level 0 Code

Bit-Banding code

![Speed Opt0 bb](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/14_SpeedO0_bb.png)

Gpio library call code

![Speed Opt0 gpio](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/15_SpeedO0_gpio.png)

#### 4.1.2 Level 0 Results

The bit-banding takes 132 cycles (less than 2 us) and the library calls take 410 cycles (less than 6 us).

![Speed Opt0 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/16_SpeedO0_results.png)

### 4.2 Level 1 Optimization

Bit-banding code.

![Speed Opt1 bb](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/17_SpeedO1_bb.png)

Library call code.

![Speed Opt1 gpio](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/18_SpeedO1_gpio.png)

#### 4.2.1 Level 1 Results

The bit-banding takes 77 cycles (1 us) and the library calls take 145 cycles (2 us).

![Speed Opt1 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/19_SpeedO1_results.png)

### 4.3 Level 2 Optimization Results

These results were not as expected. The performance is lower than with level 1.
The bit-banding takes 78 cycles (1 us) and the library calls take 219 cycles (3 us).
 

![Speed Opt2 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/20_SpeedO2_results.png)

## 5. Using Macros to Read and Write GPIO Pins

To avoid the library calls, code can be generated locally by using macros.  In this example, the macros are created to be compatible with the library calls.  This methodology allows a quick sifting between macros and library calls without application code changes.  By commenting out the macro definitions, the library calls will be used.

![Use Macro](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/21_UseMacro.png)

### 5.1 Level 2 Macro Code
 
![Speed Opt2 macro](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/22_SpeedO2_Macro.png)

### 5.2 Level 2 Macro results

The bit-banding takes 76 cycles (1 us) and the library calls take 45 cycles (0.6 us).

![Speed Opt2 macro results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/23_SpeedO2_Macro_Results.png)

## 6. Measurements with Logic Analyzer

### 6.1 Bit-Banding

Generated frequency is 6.1 MHz.

![Bit-Band Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/24_BB_Waveform.png)

### 6.2 Level 2 Macros

Generated frequency is 17.9 MHz.

![Opt2 Macro Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/25_MacroO2_Waveform.png)

### 6.3 Level 2 Library Calls

Generated frequency is 1.9 MHz.

![Opt2 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/26_GpioO2_Waveform.png)

### 6.4 Level 1 Library Calls

Generated frequency is 3.0 MHz.

![Opt1 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/27_GpioO1_Waveform.png)

### 6.4 Level 0 Library Calls

Generated frequency is 1.0 MHz.

![Opt0 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/28_GpioO0_Waveform.png)

### 6.5 Summary

By using macros the I/O speed can be improved by a factor close to 20 compared to unoptimized code.

