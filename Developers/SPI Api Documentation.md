## Overview

This is a documentation for SPI handle structure, SPI configuration structure and the various SPI prototypes in [spi_driver.h](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx_spi_driver.h).

### SPI Handle Structure (`SPI_Handle_t`)

This structure holds the handle for the SPI peripheral and related configuration settings.

- `pSPIx`: Pointer holds the base address of the SPI peripheral.
- `SPIConfig`: Holds the SPI configuration settings.
- `pTxBuffer`: Stores the application's transmit buffer address in interrupt mode.
- `pRxBuffer`: Stores the application's receive buffer address in interrupt mode.
- `txLen`: Stores the length of application's data being sent in interrupt mode.
- `rxLen`: Stores the length of application's data being received in interrupt mode.
- `txState`: Stores the current state of transmission in interrupt mode.
- `rxState`: Stores the current state of reception in interrupt mode.

**Example Usage**:

    // Initialize an SPI handle structure
    SPI_Handle_t spiHandle;

    // Assign SPI peripheral base address
    spiHandle.pSPIx = SPI1; // Assuming SPI1 is used

    // Assign SPI configuration settings
    spiHandle.SPIConfig = spiConfig; // Assuming spiConfig is already initialized

    // Assign transmit and receive buffer addresses
    uint8_t txBuffer[10]; // Example transmit buffer
    uint8_t rxBuffer[10]; // Example receive buffer
    spiHandle.pTxBuffer = txBuffer;
    spiHandle.pRxBuffer = rxBuffer;

    // Assign transmit and receive buffer lengths
    spiHandle.txLen = 10; // Example length
    spiHandle.rxLen = 10; // Example length

    // Initialize other states (optional)
    spiHandle.txState = SPI_READY;
    spiHandle.rxState = SPI_READY;

### SPI Configuration Structure

This structure holds the configuration settings for the SPI peripheral.

- `SPI_DeviceMode`: Specifies the device mode of the SPI peripheral.
- `SPI_BusConfig`: Specifies the bus configuration of the SPI peripheral.
- `SPI_Dff`: Specifies the data frame format of the SPI peripheral.
- `SPI_CPHA`: Specifies the clock phase of the SPI peripheral.
- `SPI_CPOL`: Specifies the clock polarity of the SPI peripheral.
- `SPI_SSM`: Specifies the software slave management of the SPI peripheral.
- `SPI_SClkSpeed`: Specifies the serial clock speed of the SPI peripheral.

**Example Usage**:

    // Initialize an SPI configuration structure
    SPI_Config_t spiConfig;

    // Set SPI configuration parameters
    spiConfig.SPI_DeviceMode = SPI_DEVICE_MODE_MASTER;
    spiConfig.SPI_BusConfig = SPI_BUS_CONFIG_FD;
    spiConfig.SPI_Dff = SPI_DFF_8BITS;
    spiConfig.SPI_CPHA = SPI_CPHA_LOW;
    spiConfig.SPI_CPOL = SPI_CPOL_LOW;
    spiConfig.SPI_SSM = SPI_SSM_EN;
    spiConfig.SPI_SClkSpeed = SPI_SCLK_SPEED_DIV4;

### SPI APIs

#### SPI Peripheral Clock Control

`void SPI_PeriClock_Control(SPI_RegDef_t *pSPIx, uint8_t EnorDi);`

- **Description**: Enables or disables the clock for the specified SPI peripheral.
- **Parameters**:
- **pSPIx**: Base address of the SPI peripheral to control the clock (e.g., SPI1, SPI2, SPI3, SPI4).
- **EnorDi**: Enable or disable macros (ENABLE or DISABLE).
- **Return**: None
- **Note**: None

#### SPI initialization

`void SPI_Init(SPI_Handle_t *pSPIHandle);`

- **Description**: Initializes the SPI peripheral by setting its configuration.
- **Parameters**:
  - **pSPIHandle**: Pointer to the SPI handle to set the SPI configuration.
- **Return**: None
- **Note**: None

#### SPI De-initialization

`void SPI_DeInit(SPI_RegDef_t *pSPIx);`

- **Description**: De-initializes the specified SPI peripheral by resetting it to the default state.
- **Parameters**:
  - **pSPIx**: Base address of the SPI peripheral to be de-initialized.
- **Return**: None
- **Note**: None

#### SPI Data Send

`void SPI_SendData(SPI_RegDef_t *pSPIx, uint8_t* pTxBuffer, uint32_t length);`

- **Description**: Sends data via the specified SPI peripheral.
- **Parameters**:
  - **pSPIx**: Handle to the SPI peripheral from which data is being sent.
  - **pTxBuffer**: Pointer to the transmitter buffer where the data being sent is stored.
  - **length**: Number of bytes to transmit.
  - **Return**: None
- **Note**: This is a blocking call (polling).

#### SPI Data Send in Interrupt Mode

`uint8_t SPI_SendData_IT(SPI_Handle_t *pSPIHandle, uint8_t* pTxBuffer, uint32_t length);`

- **Description**: Sends data via the specified SPI peripheral in interrupt mode.
- **Parameters**:
  - **pSPIHandle**: SPI handle of the SPI peripheral from which data is being sent.
  - **pTxBuffer**: Pointer to the transmitter buffer where the data being sent is stored.
  - **length**: Number of bytes to transmit.
  - **Return**: Returns whether the SPI is busy in transmission.
- **Note**: This is a non-blocking call.

#### SPI Data Receive

`void SPI_ReceiveData(SPI_RegDef_t *pSPIx, uint8_t* pRxBuffer, uint32_t length);
`

- **Description**: Receives data from the specified SPI peripheral.
- **Parameters**:
- **pSPIx**: Handle to the SPI peripheral from which data is being sent.
  - **pRxBuffer**: Pointer to the receiver buffer where the received data will be stored.
  - **length**: Length of the data to be received in bytes.
  - **Return**: None
- **Note**: This is a blocking call (polling).

#### SPI Data Receive in Interrupt Mode

`uint8_t SPI_ReceiveData_IT(SPI_Handle_t *pSPIHandle, uint8_t* pRxBuffer, uint32_t length);`

- **Description**: Receives data via the specified SPI peripheral in interrupt mode.
- **Parameters**:
  - **pSPIHandle**: SPI handle of the SPI peripheral from which data is being received.
  - **pRxBuffer**: Pointer to the receiver buffer where the received data will be stored.
  - **length**: Number of bytes to receive.
  - **Return**: Returns whether the SPI is busy in reception.
- **Note**: This is a non-blocking call

#### SPI Interrupt Configuration

`void SPI_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi);`

- **Description**: Sets the SPI interrupt configuration in NVIC registers.
- **Parameters**:
  - **IRQNumber**: Interrupt number.
  - **EnorDi**: Interrupt enable or disable (ENABLE or DISABLE).
  - **Return**: None
- **Note**: None

#### SPI Interrupt Priority Configuration

`void SPI_IRQPriorityConfig(uint32_t IRQNumber, uint8_t IRQPriority);`

- **Description**: Sets the SPI interrupt priority configuration in NVIC IPRx registers.
- **Parameters**:
  - **IRQNumber**: Interrupt number.
  - **IRQPriority**: Interrupt priority.
  - **Return**: None
- **Note**: None

#### Other Peripheral Control APIs

    void SPI_PeripheralControl(SPI_RegDef_t _pSPIx, uint8_t EnorDi);
    uint8_t SPI_GetFlagStatus(SPI_RegDef_t_ pSPIx, uint32_t FlagName);
    void SPI_ClearOVRFlag(SPI_RegDef_t *pSPIx);
    void SPI_CloseTransmission(SPI_Handle_t *pSPIHandle);
    void SPI_CloseReception(SPI_Handle_t *pSPIHandle);
    void SPI_IRQHandler(SPI_Handle_t *pSPIHandle);

- **Description**: Miscellaneous SPI peripheral control and handling APIs.
- **Parameters and Return**: Refer to the function definitions for detailed information.
- **Note**: None
