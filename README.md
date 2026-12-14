# StartUp Module

The **StartUp** module is a fundamental component of the embedded system that ensures proper initialization of the microcontroller immediately after a reset or power-up. This module prepares the hardware and memory environment before handing control over to the user-defined `main()` function.

## Purpose

The StartUp module is responsible for setting up the essential environment required for the application to run correctly. It is tightly coupled with the microcontroller’s architecture and typically executes directly after the reset vector is triggered.

## Features

- **Stack Pointer and Vector Table Initialization**  
  Sets the initial stack pointer and configures the interrupt vector table to ensure correct exception and interrupt handling.

- **Memory Section Initialization**  
  Copies initialized data from flash to RAM and clears the `.bss` section to zero-initialize uninitialized variables.

- **Constructor Execution**  
  Automatically calls static constructors (e.g., C++ global objects) before `main()` is invoked, ensuring proper setup of runtime environments.

- **RCC (Reset and Clock Control) Initialization**  
  Configures system clocks (HSE, PLL, etc.) to ensure the microcontroller and peripherals operate at the desired frequencies.

- **Main Application Launch**  
  Transfers execution to the `AppMain()` function, which contains the user application logic.

## Implementation Details

- The module typically includes a `startup_<device>.s` assembly file and C source files for low-level initialization.
- Standard memory sections handled:
  - `.data` – copied from flash to RAM
  - `.bss` – zero-initialized in RAM
- Custom initialization functions may be provided for clock setup or peripheral preparation.

## Multi-core MCU

Every core has its own project; the project gives the core of the project (`TARGET_CORE`) and the cores running on
the MCU (`TARGET_CORES`).

With more than one core in `TARGET_CORES` the **first core of the list is the system core**, the others are waiting
cores (`TARGET_CORES` `"CM7;CM4"`: system core Cortex-M7, waiting core Cortex-M4). The projects of all cores have to
give the cores in the same order.

The cores synchronize the start by the module `CoreSync` (`Mcal/Core`) of the MCU family: the system core initializes
the system and then calls `CoreSync_Set_SystemReady()`, a waiting core waits (without a limit) in
`CoreSync_Wait_SystemReady()` and sets only its SysTick. How the cores synchronize (STM32H7: HSEM semaphore 0, reserved
for it) is described in the README of `CoreSync`.

STM32H745 / H747 / H755 / H757: the boot of the cores after reset (option bytes `BCM7` / `BCM4`) is an option byte of
the project: the platform takes an empty `OPTION_BYTE_BCM7` / `OPTION_BYTE_BCM4` of the project of a core from
`TARGET_CORES` and its flash writes it (option bytes of EmBi_Platform).

## Dependencies

- CMSIS (ARM Cortex-M core support)
- MCAL (for RCC and NVIC configuration)
- Linker script (defines memory regions and startup symbols)

## Usage

Include this module at the very beginning of your embedded application. Ensure the vector table and reset handler symbols are defined in the linker script, and that the startup assembly is the entry point in your project.

## License

This project is licensed under the **Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)**.

You are free to use, modify, and share this work for **non-commercial purposes**, provided appropriate credit is given.

See [LICENSE.md](LICENSE.md) for full terms or visit [creativecommons.org/licenses/by-nc/4.0](https://creativecommons.org/licenses/by-nc/4.0/).

---

## Authors

- **Mr.Nobody** — [embedbits.com](https://embedbits.com)

Contributions are welcome! Please open a pull request.

---

## 🌐 Useful Links

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
- [Embedbits Github](https://github.com/Embedbits)
- [CC BY-NC 4.0 License](https://creativecommons.org/licenses/by-nc/4.0/)