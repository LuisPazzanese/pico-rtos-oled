# pico-rtos-oled

FreeRTOS-based starter project for the Raspberry Pi Pico 2 demonstrating round-robin task synchronization with binary semaphores. Set up as a quality-gated baseline for building OLED/UI applications on top of an RTOS.

## Overview

The project boots FreeRTOS on a single core of the RP2350 and creates four tasks that pass a "token" between each other using a chain of binary semaphores. Each task blocks on its own semaphore, prints a message when it runs, then releases the next task in the ring. It serves as a minimal, working scaffold for adding OLED output, button/LED I/O, and additional FreeRTOS primitives.

## Features

- **Single-core FreeRTOS scheduler** running on the RP2350 (`configNUMBER_OF_CORES=1`)
- **Heap4 dynamic allocator** for task/semaphore creation
- **Four cooperating tasks** synchronized via a ring of binary semaphores — clean producer/consumer-style hand-off pattern
- **`pico_async_context_freertos` integration** so the Pico SDK's asynchronous APIs play well with the RTOS
- Preconfigured pin map (`pins.h`) for an RGB button + RGB LED expansion board
- Vendored FreeRTOS-Kernel as a submodule-style directory for reproducible builds

## Tech Stack

- **Language:** C (C11)
- **RTOS:** FreeRTOS-Kernel (vendored)
- **SDK:** Raspberry Pi Pico SDK
- **Hardware:** Raspberry Pi Pico 2 (RP2350)
- **Build system:** CMake

## Architecture

```
.
├── FreeRTOS-Kernel/           # Vendored FreeRTOS kernel sources
├── main/
│   ├── main.c                 # Four-task semaphore relay demo
│   ├── FreeRTOSConfig.h       # Scheduler / heap / hook configuration
│   ├── FreeRTOS_Kernel_import.cmake
│   ├── pins.h                 # RGB button + LED pin assignments
│   └── CMakeLists.txt
└── CMakeLists.txt             # Top-level Pico SDK + FreeRTOS setup
```

## Pinout (from `pins.h`)

| Signal     | GPIO |
| ---------- | ---- |
| Button R/G/B | 4 / 5 / 6 |
| LED R/G/B    | 7 / 8 / 9 |

## How to Build

Requires the [Pico SDK](https://github.com/raspberrypi/pico-sdk) and the ARM toolchain. The FreeRTOS kernel is vendored in-tree, so `FREERTOS_KERNEL_PATH` should point at `./FreeRTOS-Kernel`.

```bash
export FREERTOS_KERNEL_PATH=$PWD/FreeRTOS-Kernel
mkdir build && cd build
cmake ..
make
```

Flash the resulting `.uf2` to the Pico 2 in BOOTSEL mode.

---
*Developed as part of the Embedded Systems course at [Insper](https://www.insper.edu.br/).*
