Welcome to the Curso_Crea wiki!

Resumen de las Funciones HAL para STM32
### GPIO (General Purpose Input/Output)
Las funciones HAL para GPIO permiten configurar y manejar pines como entradas o salidas digitales.
- **Inicialización y configuración:**
  - `HAL_GPIO_Init(GPIO_TypeDef *GPIOx, GPIO_InitTypeDef *GPIO_InitStruct)`: Configura un puerto GPIO específico.
  - `HAL_GPIO_DeInit(GPIO_TypeDef *GPIOx, uint32_t GPIO_Pin)`: Desinicializa un pin GPIO.
- **Operación básica:**
  - `HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState)`: Escribe un valor alto o bajo en un pin.
  - `HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin)`: Cambia el estado del pin (toggle).
  - `HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin)`: Lee el estado del pin.

### SPI (Serial Peripheral Interface)
El HAL para SPI permite configurar y operar periféricos en modo maestro o esclavo.
- **Inicialización:**
  - `HAL_SPI_Init(SPI_HandleTypeDef *hspi)`: Configura el periférico SPI.
  - `HAL_SPI_DeInit(SPI_HandleTypeDef *hspi)`: Desinicializa el periférico SPI.
- **Transmisión/Recepción:**
  - **Modo bloqueante:**
    - `HAL_SPI_Transmit(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size, uint32_t Timeout)`: Transmite datos en modo bloqueante.
    - `HAL_SPI_Receive(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size, uint32_t Timeout)`: Recibe datos en modo bloqueante.
  - **Modo no bloqueante:**
    - `HAL_SPI_Transmit_IT(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size)`: Transmisión en modo no bloqueante usando interrupciones.
    - `HAL_SPI_Receive_IT(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size)`: Recepción en modo no bloqueante usando interrupciones.
  - **DMA:**
    - `HAL_SPI_Transmit_DMA(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size)`: Transmite datos usando DMA.
    - `HAL_SPI_Receive_DMA(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size)`: Recibe datos usando DMA.

### ADC (Analog-to-Digital Converter)
El HAL para ADC facilita la configuración y captura de datos analógicos.
- **Inicialización:**
  - `HAL_ADC_Init(ADC_HandleTypeDef *hadc)`: Inicializa el periférico ADC.
  - `HAL_ADC_DeInit(ADC_HandleTypeDef *hadc)`: Desinicializa el ADC.
- **Conversión:**
  - `HAL_ADC_Start(ADC_HandleTypeDef *hadc)`: Inicia la conversión.
  - `HAL_ADC_Stop(ADC_HandleTypeDef *hadc)`: Detiene la conversión.
  - `HAL_ADC_PollForConversion(ADC_HandleTypeDef *hadc, uint32_t Timeout)`: Espera a que termine la conversión en modo bloqueante.
  - `HAL_ADC_GetValue(ADC_HandleTypeDef *hadc)`: Obtiene el valor convertido.
- **Modo DMA:**
  - `HAL_ADC_Start_DMA(ADC_HandleTypeDef *hadc, uint32_t *pData, uint32_t Length)`: Inicia la conversión y transfiere los datos mediante DMA.

### DMA (Direct Memory Access)
El HAL para DMA permite mover datos entre periféricos y memoria sin intervención del procesador.
- **Inicialización:**
  - `HAL_DMA_Init(DMA_HandleTypeDef *hdma)`: Configura el canal DMA.
  - `HAL_DMA_DeInit(DMA_HandleTypeDef *hdma)`: Desinicializa el canal DMA.
- **Operación:**
  - `HAL_DMA_Start(DMA_HandleTypeDef *hdma, uint32_t SrcAddress, uint32_t DstAddress, uint32_t DataLength)`: Inicia la transferencia DMA.
  - `HAL_DMA_Abort(DMA_HandleTypeDef *hdma)`: Detiene una transferencia en curso.
- **Callbacks:**
  - `HAL_DMA_IRQHandler(DMA_HandleTypeDef *hdma)`: Maneja interrupciones DMA.
  - `HAL_DMA_RegisterCallback()`: Registra una función de callback personalizada.

### Temporizadores (TIM)
El HAL para temporizadores soporta configuraciones como temporización básica, PWM, captura/compare, entre otros.
- **Inicialización:**
  - `HAL_TIM_Base_Init(TIM_HandleTypeDef *htim)`: Configura el temporizador básico.
  - `HAL_TIM_PWM_Init(TIM_HandleTypeDef *htim)`: Configura el temporizador en modo PWM.
  - `HAL_TIM_IC_Init(TIM_HandleTypeDef *htim)`: Configura el temporizador para captura de entrada.
- **Operación básica:**
  - `HAL_TIM_Base_Start(TIM_HandleTypeDef *htim)`: Inicia el temporizador en modo básico.
  - `HAL_TIM_Base_Stop(TIM_HandleTypeDef *htim)`: Detiene el temporizador.
- **PWM:**
  - `HAL_TIM_PWM_Start(TIM_HandleTypeDef *htim, uint32_t Channel)`: Inicia la señal PWM.
  - `HAL_TIM_PWM_Stop(TIM_HandleTypeDef *htim, uint32_t Channel)`: Detiene la señal PWM.
- **Captura/Compare:**
  - `HAL_TIM_IC_Start(TIM_HandleTypeDef *htim, uint32_t Channel)`: Inicia captura de entrada.
  - `HAL_TIM_OC_Start(TIM_HandleTypeDef *htim, uint32_t Channel)`: Inicia comparación de salida.
