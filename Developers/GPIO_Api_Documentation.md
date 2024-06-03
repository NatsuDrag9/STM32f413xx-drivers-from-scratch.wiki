## Overview

This is a documentation for GPIO handle structure, GPIO pin configuration structure and the various GPIO prototypes in [gpio_driver.h](https://github.com/NatsuDrag9/STM32f413xx-drivers-from-scratch/blob/main/code/drivers/inc/usr_stm32f413xx_gpio_driver.h).

### GPIO Handle Structure (`GPIO_Handle_t`)

The GPIO handle structure (`GPIO_Handle_t`) is used to manage GPIO pins. It contains the following fields:

- `pGPIOx`: Pointer to the base address of the GPIO peripheral.
- `GPIO_PinConfig`: Configuration settings for the GPIO pin.

**Example Usage**:

    GPIO_Handle_t GPIO_Handle;
    GPIO_Handle.pGPIOx = GPIOA;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinNumber = GPIO_PIN_NO_0;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinMode = GPIO_MODE_OUT;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinSpeed = GPIO_SPEED_HIGH;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinPuPdControl = GPIO_NO_PUPD;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinOPType = GPIO_OP_TYPE_PP;
    GPIO_Handle.GPIO_PinConfig.GPIO_PinAltFunMode = GPIO_MODE_ALTFN;

### GPIO Pin Configuration Structure (`GPIO_PinConfig_t`)

The GPIO pin configuration structure (GPIO_PinConfig_t) is used to configure individual GPIO pins. It contains the following fields:

- `GPIO_PinNumber`: GPIO pin number.
- `GPIO_PinMode`: Pin mode (input, output, alternate function, etc.).
- `GPIO_PinSpeed`: Output speed of the GPIO pin.
- `GPIO_PinPuPdControl`: Pull-up/pull-down configuration for the pin.
- `GPIO_PinOPType`: Output type (push-pull or open-drain).
- `GPIO_PinAltFunMode`: Alternate function mode for the pin.

**Example Usage**:

    GPIO_PinConfig_t PinConfig;
    PinConfig.GPIO_PinNumber = GPIO_PIN_NO_0;
    PinConfig.GPIO_PinMode = GPIO_MODE_OUT;
    PinConfig.GPIO_PinSpeed = GPIO_SPEED_HIGH;
    PinConfig.GPIO_PinPuPdControl = GPIO_NO_PUPD;
    PinConfig.GPIO_PinOPType = GPIO_OP_TYPE_PP;
    PinConfig.GPIO_PinAltFunMode = GPIO_MODE_ALTFN;

### GPIO APIs

#### Peripheral Clock Control

`void GPIO_PeriClock_Control(GPIO_RegDef_t* pGPIOx, uint8_t EnorDi)`

- **Description**: Enables or disables the peripheral clock for the given GPIO port.
- **Parameters**:
  - `pGPIOx`: Base address of the GPIO peripheral (`GPIO_RegDef_t*`).
  - `EnorDi`: Enable or disable macros (`uint8_t`).
- **Return**: None.
- **Note**: None.

#### GPIO Initialization

`void GPIO_Init(GPIO_Handle_t *pGPIOHandle)`

- **Description**: Initializes the GPIO port and pin based on the provided configuration.
- **Parameters**:
  - `pGPIOHandle`: Pointer to a structure containing GPIO pin configuration (`GPIO_Handle_t*`).
- **Return**: None.
- **Note**: None.

#### GPIO De-initialization

`void GPIO_DeInit(GPIO_RegDef_t *pGPIOx)`

- **Description**: De-initializes the GPIO registers by resetting them to the default state.
- **Parameters**:
  - `pGPIOx`: Pointer to the GPIO port (`GPIO_RegDef_t*`).
- **Return**: None.
- **Note**: None.

#### Read value from a pin

`uint8_t GPIO_ReadFromInputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber)`

- **Description**: Reads the value from the given GPIO pin.
- **Parameters**:
  - `pGPIOx`: GPIO port of the pin (`GPIO_RegDef_t*`).
  - `PinNumber`: GPIO pin number (`uint8_t`).
- **Return**: Pin value (`uint8_t`).
- **Note**: None.

#### Read value from all pins of a port

`uint16_t GPIO_ReadFromInputPort(GPIO_RegDef_t *pGPIOx)`

- **Description**: Reads the values from all pins of the given GPIO port.
- **Parameters**:
  - `pGPIOx`: GPIO port (`GPIO_RegDef_t*`).
- **Return**: Values read from all 16 pins (`uint16_t`).
- **Note**: None.

### 6. `void GPIO_WriteToOutputPin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber, uint8_t Value)`

- **Description**: Writes a value to the specified GPIO pin.
- **Parameters**:
  - `pGPIOx`: GPIO port of the pin (`GPIO_RegDef_t*`).
  - `PinNumber`: GPIO pin number (`uint8_t`).
  - `Value`: 8-bit value to be written (`uint8_t`).
- **Return**: None.
- **Note**: None.

#### Write to output port

`void GPIO_WriteToOutputPort(GPIO_RegDef_t *pGPIOx, uint16_t Value)`

- **Description**: Writes a 16-bit value to the specified GPIO port.
- **Parameters**:
  - `pGPIOx`: GPIO port (`GPIO_RegDef_t*`).
  - `Value`: 16-bit value to be written (`uint16_t`).
- **Return**: None.
- **Note**: None.

#### Toggle pin state

`void GPIO_TogglePin(GPIO_RegDef_t *pGPIOx, uint8_t PinNumber)`

- **Description**: Toggles the state of the specified GPIO pin.
- **Parameters**:
  - `pGPIOx`: GPIO port of the pin (`GPIO_RegDef_t*`).
  - `PinNumber`: GPIO pin number (`uint8_t`).
- **Return**: None.
- **Note**: None.

#### Configure GPIO interrupt

`void GPIO_IRQInterruptConfig(uint8_t IRQNumber, uint8_t EnorDi)`

- **Description**: Configures the GPIO interrupt in the NVIC registers.
- **Parameters**:
  - `IRQNumber`: Interrupt number.
  - `EnorDi`: Enable or disable macro.
- **Return**: None.
- **Note**: None.

#### Configure GPIO interrupt priority

`void GPIO_IRQPriorityConfig(uint32_t IRQNumber, uint8_t IRQPriority)`

- **Description**: Configures the GPIO interrupt priority in the NVIC IPRx registers.
- **Parameters**:
  - `IRQNumber`: Interrupt number.
  - `IRQPriority`: Interrupt priority.
- **Return**: None.
- **Note**: None.

#### GPIO interrupt request handler

`void GPIO_IRQHandler(uint8_t PinNumber)`

- **Description**: Clears the EXTI PR register corresponding to the pin number.
- **Parameters**:
  - `PinNumber`: GPIO pin on which the interrupt occurred.
- **Return**: None.
- **Note**: None.
