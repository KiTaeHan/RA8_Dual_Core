# EK-RA8P1 Inter-Processor Communication (IPC) Example

![EK-RA8P1 Board](./ek-ra8p1-top.png)

This repository contains a dual-core Inter-Processor Communication (IPC) example project for the Renesas **EK-RA8P1** evaluation kit. The project demonstrates how to establish communication and share data between the two processor cores.

## Project Structure

This workspace consists of three main directories:

* **`dual_core/`**: The top-level system project that manages the dual-core configuration.
* **`dual_core_CPU0/`**: The project for CPU0 (Primary Core). This core typically handles main system initialization and orchestrates the IPC.
* **`dual_core_CPU1/`**: The project for CPU1 (Secondary Core). This core runs alongside CPU0 and responds to IPC messages or performs concurrent tasks.

## Hardware Requirements

*   **Renesas EK-RA8P1** Evaluation Kit
*   USB cables for debugging and power (J-Link OB)
*   e2 studio IDE (or compatible Renesas development environment) with Flexible Software Package (FSP) installed.

## Getting Started

### 1. Import the Projects
1. Open e2 studio IDE.
2. Select `File` > `Import...`.
3. Choose `General` > `Existing Projects into Workspace` and click **Next**.
4. Browse to the root directory of this repository and select it.
5. Make sure all three projects (`dual_core`, `dual_core_CPU0`, and `dual_core_CPU1`) are checked.
6. Click **Finish** to import them into your workspace.

### 2. Build the Projects
It is recommended to build the projects in the following order to ensure dependencies are resolved correctly:
1. Build `dual_core_CPU1` (Secondary core).
2. Build `dual_core_CPU0` (Primary core).
*(Alternatively, building the top-level `dual_core` system project may automatically build both in the required sequence).*

### 3. Debugging
To debug the dual-core application:
1. Ensure your EK-RA8P1 board is connected to your PC.
2. Launch the debug configuration for **CPU0**.
3. Once CPU0 is running or paused at `main`, launch the debug configuration for **CPU1**.
4. Both debug sessions will run concurrently in e2 studio, allowing you to monitor the IPC interactions between the cores.

## Overview of Operation

The example demonstrates the use of the hardware IPC mechanisms (e.g., hardware semaphores/spinlocks, interrupts) provided by the RA8 MCU to send data and synchronize behavior. 
* CPU0 typically initializes the shared memory and shared peripherals.
* CPU1 is booted and released from reset by CPU0.
* Messages and signals are passed between CPU0 and CPU1 to showcase synchronization and data exchange.

> **Note:** For specific implementation details, refer to the source code comments within the `hal_entry.c` or main application files of both CPU0 and CPU1.

## License

This project is provided as an example. Please refer to the specific license terms provided by Renesas for the FSP and generated code.
