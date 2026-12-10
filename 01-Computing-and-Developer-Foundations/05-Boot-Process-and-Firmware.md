# Lesson 5 — Boot Process and Firmware

**Programme:** Daedalus Forge — From Knowledge to Creation  
**Track:** A — Core Technical Knowledge  
**Phase:** 0 — Computing and Developer Foundations  
**Parent lesson:** 1.1 — Understanding Computers

## Learning objectives

Explain firmware, expand BIOS and UEFI, describe the simplified boot sequence and distinguish firmware from the operating system.

## 1. Firmware

**Firmware** is software stored in a device that helps control or initialise that device's hardware. A computer uses firmware during startup, before the operating system has fully loaded.

## 2. BIOS and UEFI

**BIOS** means **Basic Input/Output System**. **UEFI** means **Unified Extensible Firmware Interface**. Both are firmware interfaces involved in starting a computer. UEFI is the modern interface used by many computers.

## 3. Simplified boot sequence

The **boot process** is the sequence through which a computer starts and loads its operating system.

1. The computer receives power.
2. Firmware begins initialising and checking essential hardware.
3. Firmware identifies a suitable boot device.
4. A bootloader begins the operating-system loading process.
5. The operating system loads into memory.
6. System services and startup processes begin.
7. The user can interact with the computer.

Actual startup processes contain more detail and can vary by system.

## 4. Firmware versus operating system

| Firmware | Operating system |
|---|---|
| Helps initialise hardware and begin startup | Manages the computer during normal operation |
| Runs early in the boot process | Loads after the boot process begins |
| Example: UEFI firmware | Example: Windows or Linux |

Firmware helps the computer get started. The operating system takes over broader management of the computer.

## Review questions

1. What is firmware?
2. What does BIOS stand for?
3. What does UEFI stand for?
4. What is the boot process?
5. Does the operating system load before or after the initial firmware stage?

## Answers

1. Software stored in a device that helps control or initialise its hardware.
2. Basic Input/Output System.
3. Unified Extensible Firmware Interface.
4. The sequence through which a computer starts and loads its operating system.
5. After the initial firmware stage.

## Key takeaways

- Firmware helps initialise a computer.
- BIOS and UEFI are firmware interfaces.
- The bootloader begins the operating-system loading process.
- The operating system loads after the early firmware stage.
