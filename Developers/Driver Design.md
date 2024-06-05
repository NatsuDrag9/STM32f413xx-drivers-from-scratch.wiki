## Overview

In a complex system, this library would essentially act as the driver layer. Keeping this structure in mind, it has a modular design and provides the client (typically, the application layer of an embedded system) with easily accessible APIs.

### Driver Layer

The driver layer consists of header files for each of the four peripherals which act as an interface for the client as well as the [MCU specific header file](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx.h).

This MCU specific header file contains:

- Base addresses of flash, SRAM1, ROM, peripheral buses and the various peripherals
- Peripheral register definition structure and peripheral definitions
- System clock and peripheral clock enable/disable
- Peripheral interrupt position number in the vector table
- Bit positions of various registers for each peripheral

The header file of each peripheral driver contains:

- Peripheral handle structure (\*\_Handle_t) to encapsulate peripheral management, including configuration and communication state (for serial communication protocols).
- Peripheral configuration structure (\*\_Config_t) to encapsulate various configuration modes for each peripheral.
- API prototypes
- And, macros for various modes that need to be configured

<img src="./assets/driver_layer.webp" alt="driver-layer"></img>

### Implementation of Driver Layer (APIs)

The implementation is structured as follows:

1. Driver layer - An abstraction layer containing one or more functions that call the APIs based on input parameters.<br>
   **Note** - _Currently, this layer is not implemented yet and is under development_

2. APIs - An abstraction layer over the code that directly interacts with the hardware
3. Firmware - Code that directly interacts with the hardware by setting/clearing registers

The drivers for the following ports (for GPIO) / peripherals (for serial protocols) in any STM32F413ZZ board were implemented:

- GPIOx (x = A, B, C, D, E, F, G, H)
- SPIx (x = 1, 2, 3, 4)
- I2Cx (x = 1, 2, 3)
- USARTx (x = 1, 2, 3, 6)
- USARTx (x = 4, 5, 7, 8, 9, 10)

<img src="./assets/gpio_driver_layer.webp" alt="gpio-driver-layer"></img>

<img src="./assets/i2c_driver_layer.webp" alt="i2c-driver-layer"></img>

<img src="./assets/spi_driver_layer.webp" alt="spi-driver-layer"></img>

<img src="./assets/usart_driver_layer.webp" alt="usart-driver-layer"></img>

The second block contains a list of APIs defined in the header file. The third block indicates the implementation of the APIs to be used to interact with the corresponding peripheral in .c files.

For instance, the [GPIO header file](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx_gpio_driver.h) a list of APIs implemented in [usr_stm32f413xx_gpio_driver.c](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/src/usr_stm32f413xx_gpio_driver.c) to control the GPIOx peripheral on the hardware (where x = A, B, C, D, E, F, G, H).

### Configurable Items in each Peripheral

The client/user can configure a list of items in each peripheral:

1. GPIOx
   - GPIO port name
   - GPIO pin number
   - GPIO mode
   - GPIO speed
   - GPIO outputtype
   - GPIO pullup-pulldown
   - GPIO alt. Function mode
2. SPIx
   - SPI_DeviceMode
   - SPI_BusConfig
   - SPI_DFF
   - SPI_CPHA
   - SPI_CPOL
   - SPI_SSM
   - SPI_Speed
3. I2Cx

   - I2C_SCLSpeed
   - I2C_DeviceAddress
   - I2C_ACKControl
   - I2C_FMDutyCycle

4. USARTx
   - USART_Mode
   - USART_Baud
   - USART_NoOfStopBits
   - USART_WordLength
   - USART_ParityControl
   - USART_HWFlowContro
