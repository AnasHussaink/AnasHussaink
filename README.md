<div align="center">

# Anas Hussain Khan

### Electronics Engineer · Innovator · Problem Solver

> Turning ideas into practical solutions.

M.Sc. Electrical Engineering — Electronics Design and Technology  
University of Siegen, Germany

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/anas-hussain-khan-k1/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-D97706?style=for-the-badge)](https://app.notion.com/p/Anas-Hussain-Khan-2bbcc46b30a080e39611d4e9058fe91e?source=copy_link)
[![Email](https://img.shields.io/badge/Email-Get_in_touch-333333?style=for-the-badge)](mailto:anashussaink1@gmail.com)

</div>

<p align="center">
  <a href="#selected-projects">Selected projects</a> ·
  <a href="#technical-toolkit">Technical toolkit</a> ·
  <a href="#engineering-experience">Experience</a> ·
  <a href="#lets-connect">Contact</a>
</p>

---

## About me

I'm an electronics engineer who enjoys building complete hardware–software systems: connecting sensors, writing firmware, designing digital hardware, and bringing everything together in a working prototype.

My experience spans **embedded systems, FPGA/SoC development, industrial automation, robotics, and AI applications**. Alongside my master's studies, I guide student electronics and embedded-system projects at **eLab Siegen**.

- 🎓 **B.E. in Industrial Electronics:** CGPA **3.682/4.00 — Gold Medalist**, ranked **1st out of 52 students**.
- 🔬 **Student Lab Supervisor:** project guidance, microcontroller workshops, debugging, and prototyping.
- 🛠️ **Practical focus:** taking a system from circuit connections and code to testing and a usable interface.
- 🌍 **International engagement:** Erasmus+ youth exchange participant, Germany, 2026.

## Selected projects

Explore four areas of my work, from digital hardware to complete interactive systems.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Processor architecture</h3>
      <p><strong>RISC-V DOT4</strong><br>A custom CPU and signed INT8 instruction, running on physical FPGA hardware.</p>
      <p><code>SystemVerilog</code> <code>RISC-V</code> <code>Artix-7</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · Digital signal processing</h3>
      <p><a href="https://github.com/AnasHussaink/FIR-Studio-FPGA-DSP"><strong>FIR Studio ↗</strong></a><br>Programmable FPGA filtering with a Python verification workbench.</p>
      <p><code>RTL</code> <code>Fixed-point DSP</code> <code>Python</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Embedded sensing</h3>
      <p><a href="https://github.com/AnasHussaink/AeroPulse-STM32-Attitude-Estimation-3D-Telemetry"><strong>AeroPulse ↗</strong></a><br>Sensor firmware, attitude estimation, and a live 3D desktop interface.</p>
      <p><code>STM32</code> <code>Embedded C</code> <code>PySide6</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>04 · Local AI systems</h3>
      <p><a href="https://github.com/AnasHussaink/Autonomous-Ubiquitous-Robotic-Assistant-on-the-Edge"><strong>AURA ↗</strong></a><br>Local voice interaction and an expressive touchscreen on Raspberry Pi.</p>
      <p><code>Linux</code> <code>Python</code> <code>Local inference</code></p>
    </td>
  </tr>
</table>

<details>
<summary><strong>01 · RISC-V DOT4 — Custom CPU & INT8 Accelerator — engineering details</strong></summary>

A **32-bit single-cycle RV32I-subset processor** with a custom four-lane signed INT8 dot-product instruction, implemented on an **Arty A7-35T at 50 MHz**.

- Developed modular SystemVerilog RTL, including the decoder, register file, ALU, memory, and control logic.
- Integrated UART execution control and a Python/PySide6 interface for physical FPGA results and independent verification.
- Recorded **171 versus 5 simulated whole-program cycles** against a repeated-addition software baseline: a **34.2× cycle-count ratio** for that benchmark, not measured end-to-end hardware speedup.

**Stack:** SystemVerilog · RISC-V · Artix-7 · Vivado · UART · Python

</details>

<details>
<summary><strong>02 · FIR Studio — FPGA DSP & Verification — engineering details</strong></summary>

A **four-tap FIR accelerator** with signed 8-bit samples, Q1.7 coefficients, runtime coefficient updates, and a three-stage pipeline.

- Developed self-checking SystemVerilog testbenches and a Python golden-reference model.
- Connected the FPGA to a desktop dashboard for coefficient programming, waveform display, and hardware-output comparisons.
- Reported **432 passing simulation checks** and **69/69 matching samples** in a hardware dashboard session.

**Stack:** SystemVerilog · Artix-7 · Vivado · Fixed-point DSP · UART · PySide6

</details>

<details>
<summary><strong>03 · AeroPulse — STM32 Attitude Estimation & 3D Telemetry — engineering details</strong></summary>

An integrated sensor and visualization system built around **STM32F103 and an MPU6500 IMU**.

- Implemented gyroscope-bias calibration, complementary roll/pitch filtering, and relative-yaw estimation.
- Built a Python/PySide6 interface with QML-based 3D visualization and serial communication.
- Added ThingsBoard telemetry over MQTT/TLS and **host-side PID and motor-mixing simulation**.

**Stack:** Embedded C · STM32 HAL · SPI/I²C/UART · Python · QML · MQTT

</details>

<details>
<summary><strong>04 · AURA — Local AI Voice Assistant — engineering details</strong></summary>

A **Raspberry Pi 4 voice assistant** combining local speech processing, local language-model responses, and an expressive touchscreen interface.

- Integrated openWakeWord, Faster-Whisper, Ollama/Qwen, and Piper.
- Connected a Python backend to the interface through FastAPI and WebSocket.
- Implemented Linux audio integration, startup services, mute/interruption handling, and recovery from service failures.

**Stack:** Raspberry Pi · Python · Linux · Local AI · FastAPI · WebSocket

</details>

### More to explore

| Project | What I explored |
| :--- | :--- |
| [**VoiceCore — ESP32-S3 Voice Assistant**](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant) | I²S audio, local voice triggering, PSRAM buffers, and cloud-based speech/AI services |
| [**Intelligent Color-Sorting Robot**](https://github.com/AnasHussaink/Intelligent-Color-Sorting-Robot-Using-LEGO-EV3) | LEGO EV3, MicroPython/Pybricks, inverse kinematics, calibration, and pick-and-place control |
| [**EEG–AI Classroom Device**](https://github.com/AnasHussaink/Enhancing-Student-Performance-Through-an-EEG-AI-Classroom-Device) | Team project: TGAM EEG acquisition, serial validation, Python visualization, and classification experiments using public EEG data |
| [**BC141 BJT Characterization**](https://github.com/AnasHussaink/BC141-BJT-Characterization-in-a-Cleanroom-Laboratory) | Probe-station alignment, electrical contacting, and semiconductor measurements with Keysight B1500A/EasyEXPERT |
| [**ESP32-S3 I²S Audio System**](https://github.com/AnasHussaink/ESP32-S3-I2S-Audio-System-Microphone-Speaker-Loopback) | Microphone capture, speaker output, loopback, signal scaling, and audio diagnostics |

## Technical toolkit

| Area | Technologies and practical experience |
| :--- | :--- |
| **Embedded systems** | Embedded C/C++, STM32 HAL, ESP32/ESP32-S3, Arduino, Raspberry Pi, MicroPython |
| **Interfaces & sensors** | GPIO, SPI, I²C, UART, I²S, sensor integration, calibration, serial protocols |
| **FPGA & digital design** | SystemVerilog, Verilog, VHDL, Vivado, Vitis, Artix-7, Zynq-7000, RTL, FSMs |
| **Processor & SoC development** | RV32I-subset CPU design, custom ISA extensions, AXI4-Lite, ARM–MicroBlaze shared memory |
| **Verification & debugging** | Self-checking testbenches, Python reference models, waveform analysis, timing analysis, ILA/VIO |
| **Python & interfaces** | PySide6, QML, PySerial, PyQtGraph, Tkinter, FastAPI, WebSocket |
| **AI & signal processing** | Local inference, speech interfaces, OpenCV, TensorFlow/Keras experiments, NumPy, FIR filtering |
| **Electronics & automation** | KiCad, Altium Designer, PLC/DCS/SCADA, Siemens S7-1200, WinCC, Honeywell Experion PKS, HC-900 |

## Engineering experience

**Student Lab Supervisor · eLab Siegen**  
*University of Siegen, Germany · February 2026–present*

Guide student projects in electronics and embedded systems, support Arduino/ESP32/STM32 workshops, and assist with circuit debugging, PCB design, soldering, and rapid prototyping.

**Trainee Control System Engineer · The Automators**  
*Karachi, Pakistan · April–September 2025*

Worked with Honeywell Experion PKS and HC-900 integration, SCADA communication troubleshooting, Wonderware InTouch, Siemens WinCC, and PLC systems.

**Trainee Engineer — Industrial Automation & Robotics · Indus Motor Company**  
*Karachi, Pakistan · October 2024–April 2025*

Supported Kawasaki robot maintenance, Siemens sensor/PLC automation, conveyor monitoring, computer-vision PPE detection, and paint-shop process troubleshooting.

## Leadership & engagement

<details>
<summary><strong>Entrepreneurship, technical communities & international exchange</strong></summary>

- **Founder & Director, MindTrack Innovators** · March 2023–October 2024 — EEG-based educational technology initiative.
- **Chairperson, IEEE IIEE Karachi Chapter** · 2023–2024 — technical workshops and student activities.
- **Innovation Program Lead, NEP-NIC Karachi** · October 2023–April 2024 — startup mentoring and product-development support.
- **Teknofest Pakistan** — project and operations management, technical events, and workshops.
- **Erasmus+ Youth Exchange** · January 2026 — *Online Smart: Create, Engage, Protect*, Osterholz-Scharmbeck, Germany.

</details>

## What I'm exploring

- Embedded firmware architecture and reliable hardware–software integration.
- FPGA/SoC systems, processor architecture, and custom hardware acceleration.
- Fixed-point DSP and efficient signal-processing datapaths.
- Local AI, speech interfaces, and practical intelligent electronics.

---

<div align="center">

### Let's connect

Interested in electronics, embedded systems, digital hardware, or practical engineering projects?  
I'm happy to exchange ideas, discuss projects, and explore collaborations.

[LinkedIn](https://www.linkedin.com/in/anas-hussain-khan-k1/) · [Portfolio](https://app.notion.com/p/Anas-Hussain-Khan-2bbcc46b30a080e39611d4e9058fe91e?source=copy_link) · [Email](mailto:anashussaink1@gmail.com)

**Build. Experiment. Learn. Repeat.**

Siegen, Germany · English C1 · German A2 · Urdu native

</div>
