## Project Overview

This is a firmware library written from scratch in C for ARM Cortex microprocessor for serial protocols. The library provides apis for I2C, SPI, GPIO and USART that an embedded systems's application layer (client) can use.

The apis were tested on STM32F413ZH Nucleo-144 containing ARM Cortex M4 and the communication protocols were tested with an Arduino Uno Rev3.

## Driver Design

In a complex system, this library would essentially act as the driver layer. Keeping this structure in mind, it has a modular design and provides the client with easily accessible APIs.

The driver layer consists of header files for each of the four peripherals which act as an interface for the client as well as the [MCU specific header file](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx.h).
This MCU specific header file contains macros and other constant definitions that are used everywhere. For instance, base address of SRAM1, ROM; system clock and peripheral clock enable/disable and so on.

The header file of each peripheral driver contains:

- Peripheral handle structure (\*\_Handle_t) to encapsulate peripheral management, including configuration and communication state (for serial communication protocols).
- Peripheral configuration structure (\*\_Config_t) to encapsulate various configuration modes for each peripheral.
- API prototypes
- And, macros for various modes that need to be configured

<img src="./assets/driver_layer.webp" alt="driver-layer"></img>

### Implementation of Driver Layer (APIs)

The implementation is structured as follows:

1. Driver layer - An abstraction layer containing one or more functions that call the APIs based on input parameters.<br>

2. APIs - An abstraction layer over the code that directly interacts with the hardware
3. Firmware - Code that directly interacts with the hardware by setting/clearing registers

For an in-depth description on design and apis, read the [Developers](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/wiki/Developers) page.

The drivers were tested with an Arduino. Click on this [link](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/tree/main/code/Src) for the tests and example usage.

## Credits and References

- [Mastering Microcontroller and Embedded Driver Development](https://www.udemy.com/course/mastering-microcontroller-with-peripheral-driver-development/?kw=mastering+microcontroller&src=sac) course by Kiran Nayak.

- Reference manual RM0430 for ARM cortex M4 can be found [here](https://www.st.com/en/microcontrollers-microprocessors/stm32f413zh.html#documentation).

- Datasheet and usermanual of STM32F413ZH board can be found [here](https://community.element14.com/products/devtools/product-pages/w/documents/22502/stm32-nucleo-144-development-board-with-stm32f413zh-mcu).
