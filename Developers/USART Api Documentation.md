## Overview

This is a documentation for Universal Synchronous and Asynchronous Receiver-Transmitter (USART) handle structure, USART configuration structure and the various USART prototypes in [usart_driver.h](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx_usart_driver.h).

### USART Handle Structure (`USART_Handle_t`)

This structure holds the handle for the USART peripheral and related configuration settings.

- **pUSARTx**: Pointer holds the base address of the USART peripheral.
- **USART_Config**: Holds the USART configuration settings.
- **pTxBuffer**: Stores the application's transmit buffer address in interrupt mode.
- **pRxBuffer**: Stores the application's receive buffer address in interrupt mode.
- **txLen**: Stores the length of application's data being sent in interrupt mode.
- **txSize**: Stores the length of application's data being sent in interrupt mode.
- **rxLen**: Stores the length of application's data being received in interrupt mode.
- **txState**: Stores the current state of transmission in interrupt mode.
- **rxState**: Stores the current state of reception in interrupt mode.

**Example Usage:**

    // Initialize a USART handle structure
    USART_Handle_t usartHandle;

    // Assign USART peripheral base address
    usartHandle.pUSARTx = USART1; // Assuming USART1 is used

    // Assign USART configuration settings
    usartHandle.USART_Config = usartConfig; // Assuming usartConfig is already initialized

    // Assign transmit and receive buffer addresses
    uint8_t txBuffer[10]; // Example transmit buffer
    uint8_t rxBuffer[10]; // Example receive buffer
    usartHandle.pTxBuffer = txBuffer;
    usartHandle.pRxBuffer = rxBuffer;

    // Assign transmit and receive buffer lengths
    usartHandle.txLen = 10; // Example length
    usartHandle.rxLen = 10; // Example length

    // Initialize other states (optional)
    usartHandle.txState = USART_READY;
    usartHandle.rxState = USART_READY;

### USART Configuration Structure (`USART_Config_t`)

This structure holds the configuration settings for the USART peripheral.

- **USART_Mode**: Specifies the operating mode of the USART peripheral.
- **USART_Baud**: Specifies the baud rate of the USART peripheral.
- **USART_ParityControl**: Specifies the parity control configuration of the USART peripheral.
- **USART_NoOfStopBits**: Specifies the number of stop bits for the USART peripheral.
- **USART_HWFlowControl**: Specifies the hardware flow control configuration of the USART peripheral.
- **USART_WordLength**: Specifies the word length configuration of the USART peripheral.
- **USART_OverSampling**: Specifies the oversampling configuration of the USART peripheral.

**Example Usage:**

// Initialize a USART configuration structure
USART_Config_t usartConfig;

// Set USART configuration parameters
usartConfig.USART_Mode = USART_MODE_TX_RX;
usartConfig.USART_Baud = USART_BAUDRATE_9600;
usartConfig.USART_ParityControl = USART_PARITY_DISABLE;
usartConfig.USART_NoOfStopBits = USART_STOPBITS_1;
usartConfig.USART_HWFlowControl = USART_HW_FLOW_CTRL_NONE;
usartConfig.USART_WordLength = USART_WORDLEN_8BITS;
usartConfig.USART_OverSampling = USART_OVERSAMPLING_16;

### USART APIs

#### USART Peripheral Clock Configuration

`void USART_PeriClock_Control(USART_RegDef_t* pUSARTx, uint8_t EnorDi);`

- **Description**: Enables or disables the peripheral clock for the specified USART peripheral.
- **Parameters**:
  - **pUSARTx**: Base address of the USART peripheral whose clock needs to be enabled or disabled (USART1, USART2, USART3, USART6, UART4, UART5, UART7, UART8, UART9, UART10).
  - **EnorDi**: Enable or disable macros.
- **Return**: None
- **Note**: None

#### USART Initialization

`void USART_Init(USART_Handle_t \*pUSARTHandle);`

- **Description**: Initializes the USART peripheral by setting its configuration.
- **Parameters**:
  - **pUSARTHandle**: Pointer to the USART handle to set the USART configuration.
- **Return**: None
- **Note**: None

#### USART De-initialization

`void USART_DeInit(USART_RegDef_t \*pUSARTx);`

- **Description**: De-initializes the specified USART peripheral by resetting it to the default state.
- **Parameters**:
  - **pUSARTx**: Base address of the USART peripheral which needs to be de-initialized.
- **Return**: None
- **Note**: None

#### USART Data Send

`void USART_SendData(USART_Handle_t *pUSARTHandle, uint8_t *pTxBuffer, uint32_t length);`

- **Description**: Sends data via the specified USART peripheral.
- **Parameters**:
  - **pUSARTHandle**: USART peripheral handle from which data is being sent.
  - **pTxBuffer**: Pointer to the transmitter buffer where the data being sent is stored.
  - **length**: Number of bytes to transmit.
- **Return**: None
- **Note**: This is a blocking call (polling) as the function does not return until all the length number of bytes are transferred.

#### USART Data Receive

`void USART_ReceiveData(USART_Handle_t *pUSARTHandle, uint8_t *pRxBuffer, uint32_t length);`

- **Description**: Receives data from the specified USART peripheral.
- **Parameters**:
  - **pUSARTHandle**: Handle to the USART peripheral from which data is being received.
  - **pRxBuffer**: Pointer to the receiver buffer where the received data will be stored.
  - **length**: Length of the data to be received in bytes.
- **Return**: None
- **Note**: This is a blocking call (polling) as the function does not return until all the length number of bytes are received.

#### USART Data Send (Interrupt Mode)

`uint8_t USART_SendDataIT(USART_Handle_t *pUSARTHandle, uint8_t *pTxBuffer, uint32_t length);`

- **Description**: Sends data via the specified USART peripheral in interrupt mode.
- **Parameters**:
  - **pUSARTHandle**: USART handle of the USART peripheral from which data is being sent.
  - **pTxBuffer**: Pointer to the transmitter buffer where the data being sent is stored.
  - **length**: Number of bytes to transmit.
- **Return**: Returns whether the USART is busy in transmission.
- **Note**: This is a non-blocking operation as it only sets the registers.

#### USART Data Receive (Interrupt Mode)

`uint8_t USART_ReceiveDataIT(USART_Handle_t *pUSARTHandle, uint8_t *pRxBuffer, uint32_t length);`

- **Description**: Receives data via the specified USART peripheral in interrupt mode.
- **Parameters**:
  - **pUSARTHandle**: USART handle of the USART peripheral from which data is being received.
  - **pRxBuffer**: Pointer to the receiver buffer where the received data will be stored.
  - **length**: Number of bytes to receive.
- **Return**: Returns whether the USART is busy in reception.
- **Note**: This is a non-blocking operation as it only sets the registers.

#### USART IRQ Interrupt Configuration

`void USART_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi);`

- **Description**: Sets the USART interrupt configuration in NVIC registers. Details about the NVIC registers are mentioned in pg-220 of Cortex M4 user guide. The range of IRQNumbers (from 0 to 101) is taken from table 40 from pg 250-253 in STM32F413_RM.
- **Parameters**:
  - **IRQNumber**: Interrupt number.
  - **EnorDi**: Enable or disable macros.
- **Return**: None
- **Note**: None

#### USART IRQ Priority Configuration

`void USART_IRQPriorityConfig(uint32_t IRQNumber, uint8_t IRQPriority);`

- **Description**: Sets the USART interrupt priority configuration in NVIC IPRx registers. Details about the NVIC IPRx registers are mentioned in pg-220 of Cortex M4 user guide. The shift_amount is computed according to the steps mentioned in pg-224 of Cortex M4 user guide.
- **Parameters**:
  - **IRQNumber**: Interrupt number.
  - **IRQPriority**: Interrupt priority.
- **Return**: None
- **Note**: None

#### USART Interrupt Handler

`void USART_IRQHandler(USART_Handle_t \*pUSARTHandle);`

- **Description**: Handles the various interrupt events generated by the USART peripheral.
- **Parameters**:
  - **pUSARTHandle**: Pointer to the handle of USART peripheral which generated the interrupt event.
- **Return**: None
- **Note**: None
