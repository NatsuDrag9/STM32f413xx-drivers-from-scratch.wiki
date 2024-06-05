## Overview

This is a documentation for I2C handle structure, I2C configuration structure and the various I2C prototypes in [i2c_driver.h](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx_i2c_driver.h).

### I2C Configuration Struct (`I2C_Config_t`)

This struct is used to hold the configuration settings for an I2C (Inter-Integrated Circuit) peripheral and has the following members:

- **uint32_t I2C_SCLSpeed**: Specifies the desired clock speed for the I2C communication.
- **uint8_t I2C_DeviceAddress**: Specifies the address of the target device with which communication will be established.
- **uint8_t I2C_ACKControl**: Specifies the desired ACK (Acknowledge) control method.
- **uint8_t I2C_FMDutyCycle**: Specifies the desired duty cycle for the I2C Fast Mode communication.

**Example Usage:**

    I2C_Config_t i2c_config;

    // Configure I2C communication settings
    i2c_config.I2C_SCLSpeed = I2C_SPEED_STANDARD;
    i2c_config.I2C_DeviceAddress = 0x50;
    i2c_config.I2C_ACKControl = I2C_ACK_ENABLE;
    i2c_config.I2C_FMDutyCycle = I2C_FM_DUTY_2;

### I2C Handle Struct (`I2C_Handle_t`)

This struct is used to manage the configuration and state of an I2C peripheral during communication.

- **I2C_RegDef_t \*pI2Cx**: Pointer to the base address of the I2C peripheral.
- **I2C_Config_t I2C_Config**: Configuration settings for the I2C peripheral.
- **uint8_t TxRxState**: Stores the communication state when operating as an interrupt.
- **uint8_t \*pTxBuffer**: Pointer to the application's transmit buffer address.
- **uint8_t \*pRxBuffer**: Pointer to the application's receive buffer address.
- **uint32_t TxLen**: Length of data being transmitted in bytes.
- **uint32_t RxLen**: Length of data being received in bytes.
- **uint32_t RxSize**: Size of the receive buffer.
- **uint8_t Sr**: Specifies whether to use repeated start or not.
- **uint8_t DevAddress**: Stores the slave/device address.

**Example Usage:**

    I2C_Handle_t i2c_handle;

    // Initialize I2C handle and configure settings
    i2c_handle.pI2Cx = I2C1_BASEADDR;
    i2c_handle.I2C_Config = i2c_config;
    i2c_handle.TxRxState = I2C_READY;
    i2c_handle.pTxBuffer = tx_buffer;
    i2c_handle.pRxBuffer = rx_buffer;
    i2c_handle.TxLen = TX_BUFFER_SIZE;
    i2c_handle.RxLen = RX_BUFFER_SIZE;
    i2c_handle.RxSize = RX_BUFFER_SIZE;
    i2c_handle.Sr = I2C_REPEATED_START_DISABLE;
    i2c_handle.DevAddress = DEVICE_ADDRESS;

### I2C APIs

#### I2C Peripheral Clock Configuration

`void I2C_PeriClock_Control(I2C_RegDef_t* pI2Cx, uint8_t EnorDi);`

- **Description**: Enables or disables the peripheral clock for the specified I2C peripheral.
- **Parameters**:
  - **pI2Cx**: Base address of the I2C peripheral whose clock needs to be enabled or disabled (I2C1, I2C2, I2C3, I2C4).
  - **EnorDi**: Enable or disable macros.
- **Return**: None
- **Note**: None

#### I2C Initialization

`void I2C_Init(I2C_Handle_t *pI2CHandle);`

- **Description**: Initializes the I2C peripheral by setting its configuration.
- **Parameters**:
  - **pI2CHandle**: Pointer to the I2C handle to set the I2C configuration.
- **Return**: None
- **Note**: Ensure that the I2Cx (x = 1, 2, 3) is disabled when configuring the peripheral.

#### I2C MasterSendData

`void I2C_MasterSendData(I2C_Handle_t *pI2CHandle, uint8_t *pTxBuffer, uint32_t length, uint8_t SlaveAddr)`

- **Description**: Sends data via the specified I2C peripheral as a master.
- **Parameters**:
  - `pI2CHandle`: Pointer to handle of the I2C peripheral from which data is being sent.
  - `pTxBuffer`: Pointer to the transmitter buffer containing the data being sent.
  - `length`: Number of bytes to transmit.
  - `SlaveAddr`: Address of the slave to which the data is to be sent.
- **Return**: None.
- **Note**: This is a blocking call (polling) as the function does not return until all the specified number of bytes are transferred.

#### I2C MasterReceiveData

`void I2C_MasterReceiveData(I2C_Handle_t *pI2CHandle, uint8_t *pRxBuffer, uint32_t length, uint8_t SlaveAddr)`

- **Description**: Receives data from the specified I2C peripheral as a master.
- **Parameters**:
  - `pI2CHandle`: Pointer to handle of the I2C peripheral to which data is being received.
  - `pRxBuffer`: Pointer to the receiver buffer in which the received data is stored.
  - `length`: Number of bytes to receive.
  - `SlaveAddr`: Address of the slave from which the data is to be received.
- **Return**: None.
- **Note**: This is a blocking call (polling) as the function does not return until all the specified number of bytes are received.

#### I2C MasterSendDataIT

`uint8_t I2C_MasterSendDataIT(I2C_Handle_t *pI2CHandle, uint8_t *pTxBuffer, uint32_t length, uint8_t SlaveAddr, uint8_t Sr)`

- **Description**: Configures the interrupt bits for the selected master to send data via the specified I2C peripheral using interrupts.
- **Parameters**:
  - `pI2CHandle`: Pointer to handle of the I2C peripheral from which data is being sent.
  - `pTxBuffer`: Pointer to the transmitter buffer in which the data being sent is stored.
  - `length`: Number of bytes to transmit.
  - `SlaveAddr`: Address of the slave to which the data is to be sent.
  - `Sr`: Accepts repeated start from the application layer.
- **Return**: Busy state (I2C_BUSY_IN_TX or I2C_BUSY_IN_RX).
- **Note**: This is a non-blocking call.

#### I2C MasterReceiveDataIT

`uint8_t I2C_MasterReceiveDataIT(I2C_Handle_t *pI2CHandle, uint8_t *pRxBuffer, uint32_t length, uint8_t SlaveAddr, uint8_t Sr)`

- **Description**: Configures the interrupt bits for the selected master to receive data via the specified I2C peripheral using interrupts.
- **Parameters**:
  - `pI2CHandle`: Pointer to handle of the I2C peripheral from which data is being received.
  - `pRxBuffer`: Pointer to the receiver buffer in which the data being received is stored.
  - `length`: Number of bytes to receive.
  - `SlaveAddr`: Address of the slave from which the data is to be received.
  - `Sr`: Accepts repeated start from the application layer.
- **Return**: Busy state (I2C_BUSY_IN_TX or I2C_BUSY_IN_RX).
- **Note**: This is a non-blocking call.

#### I2C CloseSendData

`void I2C_CloseSendData(I2C_Handle_t* pI2CHandle)`

- **Description**: Disable all interrupt enable bits to prevent further generation of interrupts and resets member elements of the I2C handle structure to end transmission.
- **Parameters**:
  - `pI2CHandle`: Pointer to the I2C handle structure.
- **Return**: None
- **Note**: This function is used to end the transmission process.

#### I2C CloseReceiveData

`void I2C_CloseReceiveData(I2C_Handle_t* pI2CHandle)`

- **Description**: Disable all interrupt enable bits to prevent further generation of interrupts and resets member elements of the I2C handle structure to end reception.
- **Parameters**:
  - `pI2CHandle`: Pointer to the I2C handle structure.
- **Return**: None
- **Note**: This function is used to end the reception process.

#### I2C SlaveSendData

`void I2C_SlaveSendData(I2C_RegDef_t* pI2Cx, uint8_t data)`

- **Description**: Sends data to the master.
- **Parameters**:
  - `pI2Cx`: Base address of the I2C peripheral that sends data to the master.
  - `data`: Data to be sent to the master (byte-by-byte).
- **Return**: None
- **Note**: This function sends data to the master.

#### I2C SlaveReceiveData

`uint8_t I2C_SlaveReceiveData(I2C_RegDef_t* pI2Cx)`

- **Description**: Receives data from the master.
- **Parameters**:
  - `pI2Cx`: Base address of the I2C peripheral that receives data from the master.
- **Return**: Received data.
- **Note**: This function receives data from the master.

#### I2C IRQInterruptConfig

`void I2C_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi)`

- **Description**: Sets the I2C interrupt configuration in NVIC registers.
- **Parameters**:
  - `IRQNumber`: Interrupt number.
  - `EnorDi`: Enable or disable the interrupt.
- **Return**: None
- **Note**: This function sets the interrupt configuration in NVIC registers.

#### I2C IRQPriorityConfig

`void I2C_IRQPriorityConfig(uint32_t IRQNumber, uint8_t IRQPriority)`

- **Description**: Sets the I2C interrupt priority configuration in NVIC IPRx registers.
- **Parameters**:
  - `IRQNumber`: Interrupt number.
  - `IRQPriority`: Interrupt priority.
- **Return**: None
- **Note**: This function sets the interrupt priority configuration in NVIC IPRx registers.

#### I2C EV_IRQHandler

`void I2C_EV_IRQHandler(I2C_Handle_t *pI2CHandle)`

- **Description**: Handles various interrupt events generated by SR1 bit fields such as SB, ADDR, BTF, STOPF, TXE, and RXNE.
- **Parameters**:
  - `pI2CHandle`: Pointer to the handle of the I2C peripheral which generated the I2C_EV interrupt.
- **Return**: None
- **Note**: This EV interrupt handler is common for both master and slave mode of a device.

#### I2C ER_IRQHandler

`void I2C_ER_IRQHandler(I2C_Handle_t *pI2CHandle)`

- **Description**: Clears the EXTI PR register corresponding to the pin number.
- **Parameters**:
  - `pI2CHandle`: Pointer to the handle of the I2C peripheral which generated the I2C_ER interrupt.
- **Return**: None
- **Note**: This ER interrupt handler is common for both master and slave mode of a device.
