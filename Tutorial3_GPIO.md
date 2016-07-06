# GPIO Input, Output, Blink LED

This tutorial demonstrates how the template created in [tutorial step 2](https://github.com/OliviliK/STM32F103/wiki/Tutorial2_LOCM3Template) is used to enable **General Purpose I/O** access using the LibOpenCM3 library functions.

Additional demonstrations are for 
  * Bit-Banding usage with LOCM3
  * Data Watchpoint and Trace Unit (DWT) usage for time measurements and delays
  * EmBitz optimization impact to performance


![New Project](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/01_New_Project.png)

![New_From_User Template](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/02_New_From_UserTemplate.png)

![New_Project_Location](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/03_New_Project_Location.png)

![Basic IO](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/04_Basic_IO.png)

![Default_Compiled_Code](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/05_Default_Compiled_Code.png)

![Default_Optimization](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/06_Default_Optimizatioon.png)

![Optimized_Speed](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/07_Optimized_Speed.png)

![Optimized_Compilation](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/08_Optimized_Compilation.png)

![BitBand_IO](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/09_BitBand_IO.png)

![BB_Default_Optimization](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/10_BB_Default_Optimization.png)

![BB_Speed_Optimized](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/11_BB_Speed_Optimized.png)

![Blink](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/12_Blink.png)

![Speed Measurement](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/13_SpeedMeasurement.png)

![Speed Opt0 bb](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/14_SpeedO0_bb.png)

![Speed Opt0 gpio](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/15_SpeedO0_gpio.png)

![Speed Opt0 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/16_SpeedO0_results.png)

![Speed Opt1 bb](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/17_SpeedO1_bb.png)

![Speed Opt1 gpio](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/18_SpeedO1_gpio.png)

![Speed Opt1 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/19_SpeedO1_results.png)

![Speed Opt2 results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/20_SpeedO2_results.png)

![Use Macro](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/21_UseMacro.png)

![Speed Opt2 macro](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/22_SpeedO2_Macro.png)

![Speed Opt2 macro results](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/23_SpeedO2_Macro_Results.png)

![Bit-Band Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/24_BB_Waveform.png)

![Opt2 Macro Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/25_MacroO2_Waveform.png)

![Opt2 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/26_GpioO2_Waveform.png)

![Opt1 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/27_GpioO1_Waveform.png)

![Opt0 gpio Waveform](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/GPIO/28_GpioO0_Waveform.png)



