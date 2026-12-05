##  CoreMark Tests

Tests for different microcontrollers with projects for Keil, IAR, VSCode+EIDE.


The test results are available in a spreadsheet in the cloud.<br>
(sheets 'Coremark','Tests')

[Spreadsheet](https://docs.google.com/spreadsheets/d/1Efv9o9Q0RhQnE3t0KpEYy8XxTBr_Hkxc-rqZPL5IJyA/edit?usp=sharing)

### Testing chips
```
  CH32V006E8R6   - RV32EmC,     48MHz,  64K Flash,  8K RAM,  qsop-24   //  UART1 TX - PD5  /pin 12
  CH32V305FBP6   - RV32IMACF,  144MHz, 128K Flash, 32K RAM, tssop-20   //  UART3 TX - PB10 /pin 3
  CH32X035G8R6   - RV32IMAC,    48MHz,  62K Flash, 20K RAM,  qsop-28   //  UART1 TX - PB10 /pin 25

  CW32L010F8P6   - Cortex-M0+,  48MHz,  64K Flash,  4K RAM, tssop-20   //  UART2 TX - PB05 /pin 2
  CW32L031F8P6   - Cortex-M0+,  48MHz,  64K Flash,  8K RAM, tssop-20   //  UART3 TX - PA02 /pin 8
  GD32E230K8T6   - Cortex-M23,  72MHz,  64K Flash,  8K RAM,  lqfp-32   //  UART1 TX - PA9  /pin 19
  HC32L130E8PA   - Cortex-M0+,  48MHz,  64K Flash,  8K RAM,  qsop-28   //  UART0 TX - PA09 /pin 22
  HK32L084KBT6   - Cortex-M0,   48MHz, 128K Flash, 20K RAM,  lqfp-32   //  UART2 TX - PA2  /pin 8
  N32G430F8S7    - Cortex-M4F, 128MHz,  64K Flash, 16K RAM, tssop-20   //  UART1 TX - PA4  /pin 10
  N32L406CBL7    - Cortex-M4F,  64MHz, 128K Flash, 24K RAM,  lqfp-48   //  UART1 TX - PA9  /pin 30
  PY32F002BW15T6 - Cortex-M0+,  48MHz,  24K Flash,  3K RAM,   sop-16   //  UART1 TX - PA6  /pin 12
  PY32F030K28T6  - Cortex-M0+,  48MHz,  64K Flash,  8K RAM,  lqfp-32   //  UART2 TX - PA2  /pin 8
  PY32F040C1BT6  - Cortex-M0+,  72MHz, 128K Flash, 16K RAM,  lqfp-48   //  UART2 TX - PA2  /pin 12
  STM32C011F6P6  - Cortex-M0+,  48MHz,  32K Flash,  6K RAM, tssop-20   //  UART2 TX - PA2  /pin 9
  STM32F042K6T6  - Cortex-M0,   48MHz,  32K Flash,  6K RAM,  lqfp-32   //  UART2 TX - PA2  /pin 8
  STM32F103C6T6  - Cortex-M3,   72MHz,  32K Flash, 10K RAM,  lqfp-48   //  UART2 TX - PA2  /pin 12
```  

### New: 

PY32F002B - minimum Coremark - 24K Flash 3K RAM

PY32F040  - update - add test in RAM  

- RUN_TEST_SRAM  -  global define for test Coremark in RAM
- VECT_TAB_SRAM  -  global define for relocate vector table to RAM 

CH32X035  - update - add test in RAM

- RUN_TEST_SRAM  -  global define for test Coremark in RAM
- SysTick timer handler define as VTF0 
- Feature - standart module "save-restore.o" also move in RAM