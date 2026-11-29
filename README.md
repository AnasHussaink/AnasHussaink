<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:7C2D12,100:D97706&height=230&section=header&text=Anas%20Hussain%20Khan&fontSize=54&fontColor=FFFFFF&fontAlignY=36&desc=Electronics%20Engineer%20%C2%B7%20Innovator%20%C2%B7%20Problem%20Solver&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Anas Hussain Khan — Electronics Engineer · Innovator · Problem Solver"/>

<a href="https://github.com/AnasHussaink">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=900&color=D97706&center=true&vCenter=true&width=640&lines=Turning+ideas+into+practical+solutions.;Embedded+Systems+%26+Firmware;FPGA+%26+SoC+Design;Processor+Architecture+%C2%B7+Custom+RISC-V;Industrial+Automation+%26+Robotics" alt="Typing animation: Turning ideas into practical solutions"/>
</a>

**Embedded Systems · FPGA & SoC · Processor Architecture · Industrial Automation**

🎓 M.Sc. Electrical Engineering — Electronics Design and Technology · **University of Siegen, Germany**

<br/>

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-Explore_my_work-D97706?style=for-the-badge&logo=notion&logoColor=white)](https://app.notion.com/p/Anas-Hussain-Khan-2bbcc46b30a080e39611d4e9058fe91e?source=copy_link)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-Let%27s_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anas-hussain-khan-k1/)
[![Email](https://img.shields.io/badge/EMAIL-Get_in_touch-374151?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anashussaink1@gmail.com)

![Gold Medalist](https://img.shields.io/badge/%F0%9F%A5%87_Gold_Medalist-Ranked_1st_of_52-B45309?style=flat-square)
![Location](https://img.shields.io/badge/Based_in-Siegen%2C_Germany-30363D?style=flat-square)
![Profile views](https://komarev.com/ghpvc/?username=AnasHussaink&label=Profile%20views&color=D97706&style=flat-square)

<br/>

<sub>
<a href="#-about-me">About</a> &nbsp;•&nbsp;
<a href="#%EF%B8%8F-what-i-work-with">Tech stack</a> &nbsp;•&nbsp;
<a href="#-selected-engineering-projects">Projects</a> &nbsp;•&nbsp;
<a href="#-engineering-experience">Experience</a> &nbsp;•&nbsp;
<a href="#-awards--recognition">Awards</a> &nbsp;•&nbsp;
<a href="#-leadership-teaching--community">Leadership</a> &nbsp;•&nbsp;
<a href="#-github-activity">Activity</a> &nbsp;•&nbsp;
<a href="#-lets-build-something-useful">Contact</a>
</sub>

</div>

<br/>

<!-- ═══════════════════════════════  ABOUT  ═══════════════════════════════ -->

## 👨‍💻 About me

I build engineering systems that connect **electronics, embedded software, digital hardware, and useful interfaces**. I enjoy the complete development process: understanding the problem, connecting hardware, implementing the logic, testing the system, and making it usable.

My work ranges from **STM32 sensor firmware and ESP32 audio systems** to **FPGA accelerators, a custom RISC-V processor, Raspberry Pi voice assistants, and industrial control systems**. I like understanding how each part works—and solving the integration problems that appear when those parts come together.

```systemverilog
module anas_hussain_khan #(
  parameter string BASE      = "Siegen, Germany",
  parameter string STUDY     = "M.Sc. Electronics Design and Technology",
  parameter string LANGUAGES = "English C1 · German A2 · Urdu native"
) (
  input  logic clk,        // curiosity
  input  logic idea,
  output logic solution    // practical, tested, usable
);
  // Build. Experiment. Learn. Repeat.
  always_ff @(posedge clk)
    solution <= learn(experiment(build(idea)));
endmodule
```

- 🎓 Pursuing an **M.Sc. in Electrical Engineering — Electronics Design and Technology** at the University of Siegen.
- 🥇 **B.E. in Industrial Electronics · CGPA 3.682/4.00 — Gold Medalist · Ranked 1st out of 52 students**, IIEE / NED University.
- 🔬 **Student Lab Supervisor at eLab Siegen**, helping students develop electronics and embedded-system prototypes.
- 🏭 Practical experience in **industrial automation, control systems, and robotics** at The Automators and Indus Motor Company.
- 🌍 **Erasmus+ Youth Exchange participant**, with experience in technical communities, entrepreneurship, and student leadership.

<br/>

<!-- ═══════════════════════════════  TECH STACK  ═══════════════════════════════ -->

## 🛠️ What I work with

### 🔌 Embedded systems & firmware

![Embedded C](https://img.shields.io/badge/Embedded_C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white)

I develop firmware that connects microcontrollers to sensors, displays, audio devices, and desktop applications.

<details>
<summary><b>Full toolkit</b></summary>
<br/>

- **Platforms:** STM32F103 / ARM Cortex-M3, ESP32, ESP32-S3, Arduino, and LEGO EV3.
- **Firmware tools:** STM32 HAL, STM32CubeIDE, STM32CubeMX, Arduino environment, and Pybricks.
- **Interfaces:** SPI, I²C, UART/USART, I²S, GPIO, and serial command/telemetry protocols.
- **Practical work:** peripheral configuration, IMU acquisition, gyroscope calibration, complementary filtering, LCD integration, audio buffering, and hardware–firmware debugging.

</details>

> [!TIP]
> **In practice:** AeroPulse connects STM32 firmware and an MPU6500 IMU to an LCD and a live Python 3D interface. VoiceCore handles microphone capture, WAV data, network requests, and speaker playback on ESP32-S3.

### 🧩 FPGA, RTL & processor architecture

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-7C3AED?style=for-the-badge)
![Verilog](https://img.shields.io/badge/Verilog-6D28D9?style=for-the-badge)
![VHDL](https://img.shields.io/badge/VHDL-5B21B6?style=for-the-badge)
![Vivado](https://img.shields.io/badge/AMD_Vivado-C62828?style=for-the-badge&logo=amd&logoColor=white)
![Vitis](https://img.shields.io/badge/AMD_Vitis-C62828?style=for-the-badge&logo=amd&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=F9B21D)

I design digital systems in RTL and take them through simulation, synthesis, implementation, timing analysis, and physical FPGA testing.

<details>
<summary><b>Full toolkit</b></summary>
<br/>

- **Platforms:** Digilent Arty Artix-7 / Arty A7-35T and Zybo Z7-20 / Zynq-7000.
- **RTL design:** combinational and sequential logic, parameterized modules, counters, registers, Mealy/Moore FSMs, ALUs, and control/datapath integration.
- **Processor design:** single-cycle RV32I-subset architecture, instruction decoding, register files, load/store logic, branches, write-back, and a custom signed INT8 DOT4 instruction.
- **SoC integration:** ARM processing systems, MicroBlaze, AXI/AXI4-Lite peripherals, GPIO, Block RAM, and ARM–MicroBlaze shared-memory communication.
- **Verification and implementation:** self-checking testbenches, Python reference models, waveform inspection, XDC constraints, setup/hold timing analysis, Clocking Wizard/MMCM, and ILA/VIO debugging.

</details>

> [!TIP]
> **In practice:** My RISC-V DOT4 project combines a custom CPU, arithmetic instruction, UART execution controller, and a Python verification interface. FIR Studio explores pipelined fixed-point filtering on FPGA hardware.

### 🐍 Python applications & hardware integration

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-41A552?style=for-the-badge&logo=qt&logoColor=white)
![QML](https://img.shields.io/badge/QML-238636?style=for-the-badge&logo=qt&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-333333?style=for-the-badge&logo=linux&logoColor=white)

I build software that makes hardware easier to operate, inspect, and verify.

<details>
<summary><b>Full toolkit</b></summary>
<br/>

- **Desktop interfaces:** PySide6, Qt Quick 3D, QML, PyQtGraph, Tkinter, and Matplotlib.
- **Communication:** PySerial, binary packet parsing, checksum validation, QThread/signals, and background acquisition.
- **Data and testing:** NumPy, pandas, CSV logging, reference calculations, live plots, and FPGA-versus-software comparisons.
- **Application integration:** FastAPI, WebSocket, REST interfaces, MQTT with Paho, ThingsBoard telemetry, and TLS.
- **Linux systems:** Raspberry Pi setup, ALSA audio configuration, Python environments, systemd user services, and browser kiosk deployment.

</details>

> [!TIP]
> **In practice:** I have developed interfaces for 3D orientation display, EEG acquisition, programmable FPGA filtering, and interactive execution of a custom CPU instruction.

### 🎧 AI, audio & signal processing

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-B45309?style=for-the-badge)

I work on integrating AI and signal-processing methods into practical electronics and software prototypes.

<details>
<summary><b>Full toolkit</b></summary>
<br/>

- **Local voice systems:** openWakeWord, Faster-Whisper, Ollama/Qwen, Piper, and Vosk in a separate Raspberry Pi 3 project.
- **Embedded audio:** INMP441 microphones, MAX98357A speaker output, I²S, PSRAM/DMA buffers, WAV handling, loopback, signal scaling, and noise gates.
- **Signal processing:** FIR filters, fixed-point Q1.7 arithmetic, multiply–accumulate datapaths, EEG feature visualization, and sensor filtering.
- **AI experiments:** OpenCV-based vision applications and TensorFlow/Keras CNN–BiLSTM experiments using public EEG data.

</details>

> [!TIP]
> **In practice:** AURA integrates local speech recognition, language-model responses, and speech synthesis. The EEG classroom team project combines wearable acquisition and dashboards with separate public-data classification experiments.

### 🏭 Electronics, automation & robotics

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Altium Designer](https://img.shields.io/badge/Altium_Designer-8D6E36?style=for-the-badge&logo=altiumdesigner&logoColor=white)
![PLC](https://img.shields.io/badge/PLC-007A78?style=for-the-badge&logo=siemens&logoColor=white)
![SCADA](https://img.shields.io/badge/SCADA-006B68?style=for-the-badge)

<details open>
<summary><b>Full toolkit</b></summary>
<br/>

- **Electronics:** schematic/layout work, PCB design, circuit assembly, soldering, analog circuits, component selection, and prototype troubleshooting; Altium Designer, KiCad, Proteus, and Multisim.
- **Industrial control:** Siemens S7-1200, Honeywell Experion PKS / HC-900, Siemens WinCC, Wonderware InTouch, and PLC/DCS/SCADA communication troubleshooting.
- **Industrial systems:** ultrasonic and inductive sensors, process monitoring, P&ID interpretation, conveyor monitoring, and Kawasaki KJ-264 robot maintenance.
- **Robotics and control:** EV3/Pybricks, homing, RGB calibration, geometric inverse kinematics, encoder-based positioning, PID concepts, and pick-and-place sequencing.
- **Semiconductor measurement:** MPI probe-station alignment/contacting, optical microscopy, and BC141 BJT measurements using Keysight B1500A and EasyEXPERT.

</details>

<br/>

<!-- ═══════════════════════════════  PROJECTS  ═══════════════════════════════ -->

## 🚀 Selected engineering projects

| Project | Focus | Hardware | Highlight |
| :-- | :-- | :-- | :-- |
| 🧮 **[RISC-V DOT4](https://github.com/AnasHussaink/RISC-V-DOT4-Studio)** | Processor architecture | Arty A7-35T | Custom INT8 instruction · 493 LUTs |
| ⚡ **[FIR Studio](https://github.com/AnasHussaink/FIR-Studio-FPGA-DSP)** | FPGA DSP & verification | FPGA hardware | 432 sim checks · 69/69 HW samples |
| 📡 **[AeroPulse](https://github.com/AnasHussaink/AeroPulse-STM32-Attitude-Estimation-3D-Telemetry)** | Attitude estimation & telemetry | STM32F103 · MPU6500 | Live 3D UI · MQTT/TLS |
| 🧠 **[AURA](https://github.com/AnasHussaink/Autonomous-Ubiquitous-Robotic-Assistant-on-the-Edge)** | Local AI voice assistant | Raspberry Pi 4 | Fully local voice pipeline |
| 🎙️ **[VoiceCore](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant)** | Embedded voice interface | ESP32-S3 | I²S capture & playback |
| 🤖 **[Color-Sorting Robot](https://github.com/AnasHussaink/Intelligent-Color-Sorting-Robot-Using-LEGO-EV3)** | Robotics & kinematics | LEGO EV3 | Geometric inverse kinematics |
| 🔬 **[EEG–AI Classroom](https://github.com/AnasHussaink/Enhancing-Student-Performance-Through-an-EEG-AI-Classroom-Device)** | Biosignals & dashboards | TGAM wearable | Team final-year project |

<br/>

### 🧮 [RISC-V DOT4 — Single-Cycle CPU with a Custom INT8 Instruction ↗](https://github.com/AnasHussaink/RISC-V-DOT4-Studio)

![RV32I](https://img.shields.io/badge/RV32I-subset-283272?style=flat-square&logo=riscv&logoColor=F9B21D)
![Board](https://img.shields.io/badge/Arty_A7--35T-50_MHz-C62828?style=flat-square&logo=amd&logoColor=white)
![Resources](https://img.shields.io/badge/493_LUTs-358_FFs-D97706?style=flat-square)
![Timing](https://img.shields.io/badge/Setup_%2F_Hold-positive_margin-2EA043?style=flat-square)

Designed a **32-bit RV32I-subset processor** and integrated a four-lane signed INT8 dot-product instruction. Implemented the interactive system on **Arty A7-35T at 50 MHz**.

- Developed the processor datapath, decoder, register file, memory, branch logic, and custom arithmetic unit in SystemVerilog.
- Built UART command/execution control and a Python/PySide6 GUI to send operands, execute on physical hardware, and verify returned results.
- Reported **493 LUTs and 358 flip-flops**, with positive setup and hold timing margins in the final interactive implementation.
- Recorded **171 versus 5 simulated whole-program cycles** against a repeated-addition software baseline—a **34.2× cycle-count ratio** for that benchmark, not measured end-to-end speedup.

```asm
# One custom instruction: four signed INT8 multiplies + accumulate
DOT4  x5, x2, x3        # encoding 0x0031028B
# x2 = [1, 2, 3, 4]   x3 = [5, 6, 7, 8]
# x5 = 1·5 + 2·6 + 3·7 + 4·8 = 70
```

<details>
<summary><b>How the interactive system works</b></summary>
<br/>

```mermaid
flowchart LR
  GUI["PySide6 GUI<br/>operands + Python reference"] -- "9-byte request<br/>0xA5 + 8 × INT8" --> RX["UART RX<br/>115200 8N1"]
  RX --> CTRL["Command /<br/>execution FSM"]
  CTRL -- "load x2, x3 · run" --> CPU["RV32I single-cycle core<br/>+ DOT4 unit"]
  CPU -- "x5 result" --> CTRL
  CTRL --> TX["UART TX"]
  TX -- "6-byte response<br/>0x5A + status + INT32" --> GUI
```

| Clock | LUTs | Flip-flops | Setup WNS | Hold WHS | Failing endpoints |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 50 MHz (MMCM) | 493 (2.37 %) | 358 (0.86 %) | +4.811 ns | +0.048 ns | 0 |

New operands go in over USB-UART without reprogramming the FPGA; the GUI compares every hardware result against an independent Python calculation (PASS/FAIL).

</details>

`SystemVerilog` `Computer architecture` `Custom ISA` `Artix-7` `UART` `Python`

### ⚡ [FIR Studio — FPGA DSP & Verification ↗](https://github.com/AnasHussaink/FIR-Studio-FPGA-DSP)

![Taps](https://img.shields.io/badge/4--tap_FIR-Q1.7-7C3AED?style=flat-square)
![Pipeline](https://img.shields.io/badge/Pipeline-3_stages-6D28D9?style=flat-square)
![Sim](https://img.shields.io/badge/Simulation-432_checks_passing-2EA043?style=flat-square)
![HW](https://img.shields.io/badge/Hardware-69%2F69_samples-D97706?style=flat-square)
![Resources](https://img.shields.io/badge/2_DSP48E1-153_LUTs_%C2%B7_96_FFs-C62828?style=flat-square&logo=amd&logoColor=white)

Developed a **programmable four-tap FIR accelerator** with signed 8-bit samples, Q1.7 coefficients, and a three-stage pipelined datapath.

- Implemented runtime coefficient updates and UART communication with a Python signal-analysis dashboard, using custom UART RX/TX at 115200 baud and an `S`/`C` command protocol.
- Implemented the programmable design on Arty A7-35T using **2 DSP48E1 blocks, 153 LUTs, and 96 flip-flops**, with placement-and-routing timing closure.
- Developed self-checking testbenches and a golden-reference model, reporting **432 passing simulation checks**.
- Reported **69/69 matching samples** during a hardware dashboard session.
- Compared post-synthesis setup timing margin: **+3.190 ns to +5.576 ns at a 100 MHz target**. This is a timing-margin improvement, not a throughput measurement.

`SystemVerilog` `Fixed-point DSP` `Pipelining` `Vivado` `PySide6` `Verification`

### 📡 [AeroPulse — STM32 Attitude Estimation & 3D Telemetry ↗](https://github.com/AnasHussaink/AeroPulse-STM32-Attitude-Estimation-3D-Telemetry)

![MCU](https://img.shields.io/badge/STM32F103-Cortex--M3-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![IMU](https://img.shields.io/badge/IMU-MPU6500-30363D?style=flat-square)
![UI](https://img.shields.io/badge/PySide6_%2F_QML-3D_UI-41A552?style=flat-square&logo=qt&logoColor=white)
![Cloud](https://img.shields.io/badge/ThingsBoard-MQTT%2FTLS-660066?style=flat-square&logo=mqtt&logoColor=white)

Built a complete sensor-to-interface system using **STM32F103, an MPU6500 IMU, an I²C LCD, and a Python desktop application**.

- Implemented Embedded C firmware, 500-sample stationary gyroscope calibration, complementary roll/pitch filtering, and relative-yaw integration.
- Built a PySide6/QML interface with 3D visualization, an artificial horizon, plots, and serial worker threads.
- Added CSV logging and ThingsBoard telemetry through MQTT/TLS.
- Implemented **host-side PID and four-channel motor-mixing simulation** for control visualization.

`Embedded C` `STM32 HAL` `SPI / I²C / UART` `PySide6 / QML` `MQTT / TLS`

### 🧠 [AURA — Local AI Voice Assistant ↗](https://github.com/AnasHussaink/Autonomous-Ubiquitous-Robotic-Assistant-on-the-Edge)

![Pi](https://img.shields.io/badge/Raspberry_Pi_4-Edge_AI-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Stack](https://img.shields.io/badge/Whisper_%C2%B7_Qwen_%C2%B7_Piper-local-30363D?style=flat-square)
![API](https://img.shields.io/badge/FastAPI-WebSocket-009688?style=flat-square&logo=fastapi&logoColor=white)

Built a **Raspberry Pi 4 desk companion** with physical I²S audio, locally running AI services, and an expressive touchscreen interface.

- Integrated openWakeWord, Faster-Whisper, Ollama/Qwen, and Piper into a voice-interaction pipeline.
- Connected the Python backend and browser interface through FastAPI and WebSocket.
- Configured ALSA audio, startup services, and kiosk mode.
- Implemented mute, interruption, and failure recovery; tested offline operation after setup and reboot behavior.

`Raspberry Pi` `Python` `Linux / ALSA` `Local AI` `FastAPI` `WebSocket`

### 🎙️ [VoiceCore — ESP32-S3 AI Voice Assistant ↗](https://github.com/AnasHussaink/Voice_Core_ESP32_Edge_AI_Voice-Assistant)

![MCU](https://img.shields.io/badge/ESP32--S3-PSRAM-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Audio](https://img.shields.io/badge/I%C2%B2S-INMP441_%2B_MAX98357A-30363D?style=flat-square)
![Cloud](https://img.shields.io/badge/Cloud_AI-STT_%C2%B7_LLM_%C2%B7_TTS-D97706?style=flat-square)

Developed an embedded voice interface with an **INMP441 microphone, MAX98357A speaker output, and ESP32-S3**.

- Implemented I²S capture/playback, PSRAM recording buffers, WAV generation/parsing, and HTTP audio transfer.
- Managed local voice triggering, audio scaling, silence buffers, and playback/feedback handling.
- Integrated cloud-based speech recognition, language-model responses, and speech synthesis.

`Embedded C++` `ESP32-S3` `Arduino` `I²S / DMA` `PSRAM` `Cloud AI integration`

### 🤖 [Intelligent Color-Sorting Robot ↗](https://github.com/AnasHussaink/Intelligent-Color-Sorting-Robot-Using-LEGO-EV3)

![EV3](https://img.shields.io/badge/LEGO_EV3-Pybricks-FFCF00?style=flat-square&logoColor=black&labelColor=D01012)
![IK](https://img.shields.io/badge/Inverse_kinematics-geometric-30363D?style=flat-square)

Developed a LEGO EV3 manipulator, gripper, and conveyor system for sensor-driven pick-and-place operation.

- Implemented homing, RGB calibration, object classification, and geometric inverse kinematics.
- Coordinated multiple motors using encoder feedback and documented operating sequences.

`MicroPython` `Pybricks` `LEGO EV3` `Inverse kinematics` `Motor control`

### 🔬 [EEG–AI Classroom Device ↗](https://github.com/AnasHussaink/Enhancing-Student-Performance-Through-an-EEG-AI-Classroom-Device)

![Team](https://img.shields.io/badge/Team-Final--year_project-30363D?style=flat-square)
![Sensor](https://img.shields.io/badge/TGAM-EEG_wearable-7C2D12?style=flat-square)
![ML](https://img.shields.io/badge/CNN--BiLSTM-public_EEG_data-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

Contributed to a **team final-year project** exploring EEG acquisition and educational interfaces, which also formed the technical foundation of MindTrack Innovators.

- Worked on TGAM wearable integration, Bluetooth serial acquisition, enclosure design, and a Python dashboard.
- Implemented packet reception, checksum validation, background acquisition, and timestamped CSV logging.
- Explored CNN–BiLSTM classification using **public EEG data**, separately from the wearable's device-generated attention scores.

`Python` `PySerial` `Tkinter / Matplotlib` `TGAM` `TensorFlow / Keras` `EEG`

<br/>

### 📂 More hardware work

| Project | What it covers | Link |
| :-- | :-- | :-- |
| 🧱 **Zynq SoC embedded systems** · University of Siegen lab | Zybo Z7-20 · ARM + MicroBlaze shared memory · custom AXI4-Lite IP · GPIO/BRAM · ILA/VIO | Lab work |
| 🚦 **FPGA traffic-light controller** | Verilog FSM · 1 s enable from 100 MHz clock · XDC · tested on Arty Artix-7 | Lab work |
| 🔬 **BC141 BJT characterization** | Cleanroom · MPI probe station · Keysight B1500A / EasyEXPERT | [Repo ↗](https://github.com/AnasHussaink/BC141-BJT-Characterization-in-a-Cleanroom-Laboratory) |
| 🔊 **ESP32-S3 I²S audio system** | INMP441 mic · MAX98357A speaker · loopback · noise gate | [Repo ↗](https://github.com/AnasHussaink/ESP32-S3-I2S-Audio-System-Microphone-Speaker-Loopback) |
| 🗣️ **Raspberry Pi 3 offline voice assistant** | Vosk speech recognition · ALSA · hybrid grammar commands | — |
| 🌐 **Siegen student jobs guide** | Responsive HTML5/CSS3 single-page guide | [Repo ↗](https://github.com/AnasHussaink/Siegen_Jobs) |

<br/>

<!-- ═══════════════════════════════  EXPERIENCE  ═══════════════════════════════ -->

## 💼 Engineering experience

### 🔬 Student Lab Supervisor · eLab Siegen
![Current](https://img.shields.io/badge/Current_role-2EA043?style=flat-square) *University of Siegen, Germany · February 2026–present*

Guide students from project ideas to working electronics prototypes. Support Arduino, ESP32, and STM32 workshops; assist with firmware, sensor integration, PCB layouts, soldering, measurement equipment, and hardware–software troubleshooting. Support PCB fabrication and 3D-printing workflows.

### ⚙️ Trainee Control System Engineer · The Automators
*Karachi, Pakistan · April–September 2025*

Worked on Honeywell Experion PKS / HC-900 integration and communication recovery between controllers, field stations, and servers. Configured Wonderware InTouch, modified Siemens WinCC interfaces, and supported Siemens S7-1200 PLC troubleshooting and logic updates; also worked with Allen-Bradley control systems.

### 🦾 Trainee Engineer — Industrial Automation & Robotics · Indus Motor Company
*Karachi, Pakistan · October 2024–April 2025*

Supported Kawasaki KJ-264 robot maintenance and industrial equipment troubleshooting. Worked on Siemens sensor/PLC sludge-pool automation, conveyor-chain monitoring, Python-based PPE detection, I-Board digital operations tracking, and paint-shop process analysis.

### 🔧 Electronic Engineering Intern · Load Services
*Karachi, Pakistan · May–June 2024*

Developed microcontroller/sensor prototypes, programmed in C/C++ and Arduino, diagnosed PCB faults, and supported circuit testing and PLC/HMI work.

<br/>

<!-- ═══════════════════════════════  AWARDS  ═══════════════════════════════ -->

## 🏆 Awards & recognition

| | Recognition | Year |
| :-: | :-- | :-: |
| 🥇 | **Gold Medal** — ranked 1st of 52, B.E. Industrial Electronics (IIEE / NED University) | 2024 |
| 🏅 | **Presidential recognition** for AI-based educational innovation, Pakistan | 2024 |
| 🏆 | **SEE Pakistan — World Startup Championship**, winner · Lahore | 2024 |
| 🏆 | **Zindagi Prize**, Sindh regional winner · Jamshoro | 2024 |
| 🎖️ | **AI Conference Award** · Pak-Austria Fachhochschule, Haripur | 2024 |
| 🎖️ | **National Idea Bank III**, finalist | 2024 |
| 🏆 | **Pitch Your Idea**, winner · Teknofest Pakistan, Karachi | 2023 |
| 🎖️ | **Innovation Flair Award** · Generation | 2023 |
| 🚀 | **Top 10 Emerging Startups**, NEP Cohort 5 — MindTrack Innovators | 2023 |

<br/>

<!-- ═══════════════════════════════  LEADERSHIP  ═══════════════════════════════ -->

## 🌍 Leadership, teaching & community

| Role | Period | What I did |
| :-- | :-- | :-- |
| **MindTrack Innovators** · Founder & Director | Mar 2023 – Oct 2024 | Educational technology prototyping, R&D, and partnership development; NEP-NIC incubation and a Top 10 Emerging Startup in NEP Cohort 5. |
| **IEEE IIEE Karachi Chapter** · Chairperson | 2023 – 2024 | Technical seminars, workshops, and student engineering activities. |
| **NEP-NIC Karachi** · Innovation Program Lead | Oct 2023 – Apr 2024 | Mentored 10+ startups on product development and scaling. |
| **Teknofest Pakistan** · Project & Operations Management | — | Event planning, sponsorship, logistics, technical workshops, and team coordination. |
| **Powering Connections** · Founder & Project Lead | Jun 2021 – Jan 2023 | USB-cable production using PLC-assisted soldering, quality control, and supply-chain coordination. |
| **Erasmus+ Youth Exchange** · Germany | Jan 2026 | *Online Smart: Create, Engage, Protect*—digital responsibility and intercultural collaboration. |

**Community contribution:** STEM teaching and robotics/IoT workshops, student mentoring with Study Aid Project, Al-Khidmat flood-relief support, Indus Hospital blood-donation drives, and humanitarian initiatives.

<br/>

<!-- ═══════════════════════════════  EXPLORING  ═══════════════════════════════ -->

## 🌱 Continuing to explore

![](https://img.shields.io/badge/Embedded_firmware_architecture-1F2937?style=flat-square)
![](https://img.shields.io/badge/FPGA%2FSoC_integration-1F2937?style=flat-square)
![](https://img.shields.io/badge/RISC--V_%26_hardware_acceleration-1F2937?style=flat-square)
![](https://img.shields.io/badge/Fixed--point_DSP-1F2937?style=flat-square)
![](https://img.shields.io/badge/Local_AI_%26_voice_interfaces-1F2937?style=flat-square)
![](https://img.shields.io/badge/Practical_robotics-1F2937?style=flat-square)

<br/>

<!-- ═══════════════════════════════  GITHUB ACTIVITY  ═══════════════════════════════ -->

## 📊 GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=AnasHussaink&show_icons=true&hide_rank=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0D1117&title_color=D97706&icon_color=F59E0B&text_color=C9D1D9&ring_color=D97706">
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=AnasHussaink&show_icons=true&hide_rank=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=FFFFFF&title_color=B45309&icon_color=D97706&text_color=24292F&ring_color=D97706">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=AnasHussaink&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=D97706&text_color=C9D1D9">
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AnasHussaink&layout=compact&langs_count=8&hide_border=true&bg_color=FFFFFF&title_color=B45309&text_color=24292F">
</picture>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AnasHussaink/AnasHussaink/output/github-snake-dark.svg">
  <img alt="Contribution snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/AnasHussaink/AnasHussaink/output/github-snake.svg">
</picture>

</div>

<br/>

<!-- ═══════════════════════════════  CONTACT  ═══════════════════════════════ -->

<div align="center">

## 🤝 Let's build something useful

I'm interested in exchanging ideas and collaborating on electronics, embedded systems,<br/>
digital hardware, robotics, and practical AI applications.

[![Portfolio](https://img.shields.io/badge/Explore_my_portfolio-D97706?style=for-the-badge&logo=notion&logoColor=white)](https://app.notion.com/p/Anas-Hussain-Khan-2bbcc46b30a080e39611d4e9058fe91e?source=copy_link)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anas-hussain-khan-k1/)
[![Email](https://img.shields.io/badge/Email_me-374151?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anashussaink1@gmail.com)

📍 Siegen, Germany &nbsp;·&nbsp; 🗣️ English C1 (IELTS Academic 7.0) · German A2 · Urdu native

**Build. Experiment. Learn. Repeat.** ⚡

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D97706,45:7C2D12,100:0D1117&height=120&section=footer" width="100%" alt=""/>

</div>
