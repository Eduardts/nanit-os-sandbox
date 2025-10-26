# Nanit OS Sandbox

A minimal RTOS kernel for RISC-V targeting neuromorphic computing applications, running in QEMU.

## Project Structure

```
nanit-os-sandbox/
├── kernel/
│   ├── main.c                 # Minimal RTOS kernel for RISC-V
│   ├── scheduler.c            # Simple task scheduler
│   └── ipc.c                  # Message passing interface
├── demos/
│   └── neuromorphic_task.c    # Example neuromorphic task (spike-timing)
├── qemu_config/
│   └── nanit_board.cfg        # QEMU configuration for RISC-V emulation
├── build.sh                   # Script to compile kernel and run in QEMU
├── README.md
└── Makefile
```

## Overview

Minimal real-time operating system for RISC-V architecture with support for neuromorphic computing tasks.

## License

MIT License
