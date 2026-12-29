
# Kishor Arvind

**Embedded Software & Firmware Engineer**

MSc Computer and Embedded Systems Engineering — TU Delft  
BTech Electronics and Communication Engineering — VIT Vellore

Engineering background in embedded software, real-time systems, automotive electronics and hardware/software integration. Professional experience at Bosch and Tata Technologies, complemented by hands-on projects in robotics, flight control, processor design and embedded sensing systems.

## Technical Skills

| Category | Technologies |
|---|---|
| Programming | C, C++, Rust, Python |
| Embedded Systems | Bare-metal firmware, Zephyr RTOS, FreeRTOS, Embedded Linux, Yocto |
| Hardware Platforms | STM32, ARM Cortex-M, nRF51, ESP32, Qualcomm RB3 Gen2 |
| Communication | CAN, UART, SPI, I2C, I2S/TDM |
| Automotive | UDS, ECU flashing, OTA/FOTA, CAN analysis |
| Hardware Design | RISC-V, Verilog, FPGA, Vivado |
| Development & Debugging | Git, GDB, CANoe, Oscilloscope, Logic Analyser |

## Selected Projects

### [Quadcopter Flight Controller](https://github.com/kishorarvind1999/Quadcopter-drone)

Bare-metal flight controller developed in Rust for an nRF51822 ARM Cortex-M0 microcontroller.

- Fixed-point PID controllers for yaw, pitch and roll stabilization.
- Bidirectional UART communication with packet framing, serialization and checksum validation.
- Nominal 100 Hz control loop with finite-state-machine-based flight modes and safety mechanisms.

**Technologies:** Rust, ARM Cortex-M0, UART, PID, IMU, Real-time Control

---

### [Real-Time Music Synthesizer](https://github.com/kishorarvind1999/Realtime-systems)

Real-time audio synthesizer on STM32, transitioning from a superloop architecture to a multithreaded Zephyr RTOS implementation.

- Timer-driven task scheduling and execution-time profiling.
- Double buffering for I2S audio output.
- Interrupt-driven peripheral handling, software debouncing and deferred processing.
- Team-developed deadline monitoring and overload recovery.

**Technologies:** C/C++, Zephyr RTOS, STM32, I2S, DMA, GPIO, I2C

---

### [RISC-V Processor Design](https://github.com/kishorarvind1999/Processor-design)

Hardware acceleration of AES cryptographic operations on an open-source RISCY processor.

- Integration of scalar cryptographic instructions into the processor pipeline.
- Instruction decoding, operand routing, control signals and register write-back.
- Functional verification through RTL simulation and FPGA implementation.
- Team implementation achieved a **91.1% reduction in AES-128 benchmark execution cycles**.

**Technologies:** RISC-V, Verilog, SystemVerilog, FPGA, Vivado, C, Assembly

---

### RoboCup Small Size League

Development of embedded firmware for autonomous football robots as part of a university robotics team.

- Bare-metal firmware development on STM32 microcontrollers.
- Sensor and peripheral interfacing through GPIO, I2C and CAN.
- IMU integration for motion feedback and closed-loop control.
- Work on transitioning firmware towards an RTOS-based architecture.

**Technologies:** C, STM32, CAN, I2C, IMU, FreeRTOS

---

### [Master's Thesis — Multi-Modal Sensor Calibration and Diagnostics](https://github.com/kishorarvind1999/model_code)

Development of a software framework for improving the accuracy and reliability of distributed embedded sensing systems.

- Sensor data processing and synchronization across five ESP32-based environmental monitoring nodes.
- Processing of over 1.2 million sensor measurement records.
- Reference-free sensor fault detection using cross-sensor redundancy and statistical diagnostics.
- Automated fault injection, calibration and cross-device validation.

**Technologies:** Python, Sensor Systems, Signal Processing, Fault Detection, IoT, Data Analysis

[Full Thesis Report](https://resolver.tudelft.nl/uuid:f9320641-224f-44f7-aa1e-8df837d54e5e)

## Publications

**Data-Driven Calibration and Reference-Free Drift Detection for Multi-Modal Sensor Systems**

Kishor Arvind et al. — Sensors, 2026, 26(21), 7016.

[Published Article](https://doi.org/10.3390/s26217016)

## Areas of Interest

- Embedded Software and Firmware Development
- Real-Time Operating Systems
- Automotive Electronics and ECU Software
- Robotics and Autonomous Systems
- Computer Architecture and Hardware/Software Co-design
- Sensor Systems and Diagnostics

<!--
**kishorarvind1999/kishorarvind1999** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
