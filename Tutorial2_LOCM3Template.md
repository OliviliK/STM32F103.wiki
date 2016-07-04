# LibOpenCM3 User Template

The purpose of this step is to demonstrate how the STM Standard Peripheral Library (SPL) can be replaced with LibOpenCM3 when used with EmBitz IDE.  A user project template is used to reduce the effort in setting up new projects using **LOCM3**.

It is assumed that the reader is familiar with tutorial step 1 or the practices used in EmBlock or EmBitz.  The initial steps for a project setup are not shown here.  Differences compared to Hello World application in tutorial step 1 are:
  * semihosting is not used
  * SPL is not used
  * instead of STM32F103C8T6 the target platform is STM32F103R8T6

## LOCM3 Installation

The LOCM3 in GitHub cannot be used directly due to a set of missing files.  Those files are created with make procedure and a Python program.  This can be done on Linux platform.  If done on Windows, the make system is not working as expected.

A fix for the LOCM3 installation on Windows is shown in a [Blog Posting](http://olliesworkshops.blogspot.com/2016/07/libopencm3-installation.html).  Once the libopencm3 directory, it is copied into a fixed location.  In this tutorial, I have created directory **C:\CommonLibs** and then mapped drive S to this location.  In **S:\** there are:
  * libopencm3 directory
  * contiki directory
  * STM32 directory

At the moment, the only file in STM32 is STM32F103xx.svd, but the initialization and loading files that are now stored in project directories could be moved there.  The contiki directory will be filled once the tutorial demonstrated the protothread usage.