# LibOpenCM3 User Template

The purpose of this step is to demonstrate how the STM Standard Peripheral Library (SPL) can be replaced with LibOpenCM3 when used with EmBitz IDE.  A user project template is used to reduce the effort in setting up new projects using **LOCM3**.

It is assumed that the reader is familiar with tutorial step 1 or the practices used in EmBlock or EmBitz.  The initial steps for a project setup are not shown here.  Differences compared to Hello World application in tutorial step 1 are:
  * semihosting is not used
  * SPL is not used
  * instead of STM32F103C8T6 the target platform is STM32F103R8T6

## 1. LOCM3 Installation

The LOCM3 in GitHub cannot be used directly due to a set of missing files.  Those files are created with make procedure and a Python program.  This can be done on Linux platform.  If done on Windows, the make system is not working as expected.

A fix for the LOCM3 installation on Windows is shown in a [Blog Posting](http://olliesworkshops.blogspot.com/2016/07/libopencm3-installation.html).  Once the libopencm3 directory, it is copied into a fixed location.  In this tutorial, I have created directory **C:\CommonLibs** and then mapped drive S to this location.  In **S:\** there are:
  * libopencm3 directory
  * contiki directory
  * STM32 directory

At the moment, the only file in STM32 is STM32F103xx.svd, but the initialization and loading files that are now stored in project directories could be moved there.  The contiki directory will be filled once the tutorial demonstrated the protothread usage.

## 2. New Project, LOCM3_F103RB

Use the standard STM32 template in EmBitz to create a new STM32F103RB project without using SPL and without enabling semihosting.

### 2.1 Clean the Main.c File

Update the file header comments and clean up the code.

![Empty Main.c](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/01_Main_c.png)

### 2.2 Build and Upload the File

With debugger disassembly pane, review that the application is really the smallest possible.

![Smallest Application](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/02_Disassembly.png)

### 2.3 Modify Project Settings

Check that the semihosting is not enabled.

![Semihosting is Disabled](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/03_NoSemiHosting.png)

Show the current **Search Directories**.

![View the Default Search Directories](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/04_ProjectBuild_Default.png)

Remove .\cmsis and add **S:\libopencm3\include**

![Update Default Search Directories](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/05_ProjectBuild_Modified.png)

In Project Build Options add #define **STM32F1** both for debug and release targets.  This symbol is used in LOCM3 files. By default debug target is selected and no symbols are shown.  When selecting project name (LOCM3_F103RB), the existing symbols, **STM32F103RB** and **STM32F10x_MD**, are shown.  The first symbol defines the used memory sizes and the second symbol defines which registers are available for applications.

![#define Symbols](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/06_ProjectBuild_Defines.png)

## 2.4 Update Project Directory Tree

After starting the project with EmBitz template, there are items that will not be used.

![Default Tree](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/07_ProjectTree_Default.png)

Use the **remove file from project** command (right click on file name and remove the following files:
  * all 3 cmsis files
  * readme.txt
  * stm32F103rb_sram.ld

![Cleaned Tree](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/08_ProjectTree_Cleaned.png)

Add the LOCM3 lib files at **S:\libopencm3\lib\stm32\f1**.

![Add Recursive Command](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/09_ProjectTree_AddRecursively.png)

Observe that some files are excluded by default.

![List all the files in the selected directory](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/10_ProjectTree_MultipleSelection.png)

Add all files both for debug and release targets.

### 2.4.1 Remove D files and vector_nvic.c

Use a wild card command to remove all the D files.  These were created by the make command, but are not used by EmBitz.

![Remove D Files](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/11_ProjectTree_RemoveDSources.png)

The **vector_nvic.c** has to be removed because it is not compatible with the framwork supported by EnBitz.

![Remove vector_nvic.c](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/12_ProjectTree_RemoveVectorNVIC.png)

### 2.4.2 Add CM3 C files

Add the LOCM3 lib files at **S:\libopencm3\lib\cm3**.

### 2.4.3 Add Common C files

Add the LOCM3 lib files at **S:\libopencm3\lib\stm32\common**.

Remove all common files that are not used by f1 processors, such as those that are used by
  * f24, that means STM32F2xx and STM32F4xx
  * f234
  * f0234
  * l01
  * l01f024

Remove also the following
  * adc_common_v2
  * adc_common_v2_multi
  * crs_common_all
  * hash_common
  * usart_common_v2

After this, the remaining C files are
  * adc_common_v1.c
  * crc_common_all.c
  * dac_common_all.c
  * dma_common_l1f013.c
  * exti_common_all.c
  * flash_common_f01.c
  * gpio_common_all.c
  * i2c_common_all.c
  * iwdg_common_all.c
  * pwr_common_all.c
  * rcc_common_all.c
  * spi_common_all.c
  * spi_common_l1f124.c
  * st_usbfs_core.c
  * timer_common_all.c
  * usart_common_all.c
  * usart_common_f124.c

After these addition and cleanup steps, the updated project tree is

![Project Tree](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/13_ProjectTree_Updated.png)

# 3. Save Project Template

After these steps, the project can be saved as a template to expedite the setup of projects using LOCM3.

## 3.1 Save Command

Use the save project as template command in File menu.

![Save Project as Template](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/14_SaveAsTemplate.png)

For simplicity, we can leave the project name as the template name.

![Template Name](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/15_TemplateName.png)

These steps will create directories and files in **C:\Users\<user name>\AppData\Roaming\EmBitz\0.40\UserTemplates\LOCM3_F103RB**.

![Template Files and Directories](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/16_Template_Directory.png)

## 4. Use Template

Next time, when starting a new project use **new from template** command.

![New From Template](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/17_UseTemplate.png)

Create a new directory for the new project.  You can use the same name for directory and project as is common practice.  In this case, the directory name is UseTemplate and project name is LOCM3_Test.

![Template based New Project](https://github.com/OliviliK/STM32F103/blob/master/BLOB/Images/LOCM3Template/18_TargetLocation.png)

The next pages in this tutorial demonstrate the LOCM3 functionality using this template.
