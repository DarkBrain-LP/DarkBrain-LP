<!--## Hi there 👋


**DarkBrain-LP/DarkBrain-LP** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<div align="center">

# Emmanuel (Yawo) Yovo

### Embedded Firmware Engineer · C/C++ on ARM Cortex-M · Real-Time Control for Energy & Transportation

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=20&duration=2800&pause=1200&color=2EBD8E&center=true&vCenter=true&width=680&lines=Real-time+firmware+for+power+electronics;FreeRTOS+%7C+ARM+Cortex-M4+%7C+CAN+%2F+Modbus+%2F+MQTT;Currently+finishing+an+engineering+double-degree+at+UTBM;Open+to+relocation+%E2%80%94+France+%2F+CH+%2F+LU+%2F+US+%2F+CA+%2F+SG+%2F+...)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-darkbrain--lp.github.io-2EBD8E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://darkbrain-lp.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yawo--yovo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yawo-yovo)
[![Email](https://img.shields.io/badge/Email-florentyovo0%40gmail.com-2EBD8E?style=for-the-badge&logo=gmail&logoColor=white)](mailto:florentyovo0@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-Download_PDF-1F6F54?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://darkbrain-lp.github.io/assets/Emmanuel_Yovo_CV.pdf)

</div>

<br>

## About me

I'm an embedded software engineer completing an engineering double-degree at **UTBM** (Computer Science — Embedded Systems & Robotics, plus a M.Sc. in Complex Systems / Mechatronics), based in Strasbourg, France, originally from Togo.

I write low-level C on ARM Cortex-M targets to close real-time control loops — power electronics, motor and current regulation — and design multi-task firmware architectures under FreeRTOS, wiring the communication stacks (CAN, Modbus, MQTT, gRPC) that let embedded systems talk to the rest of the world. I've built this across three placements: transforming a UPS into a high-performance test current source at **SOCOMEC**, developing the firmware of a connected air purifier at **TECHNOPURE**, and building microgrid control-command logic at **EDF R&D**.

**Currently looking for my first full-time role in embedded firmware — ideally energy or transportation (aerospace, rail, automotive) — anywhere in the world.** Open to relocating internationally.

<br>

## Tech stack

<div align="center">

**Embedded dev**
<br>
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ARM](https://img.shields.io/badge/ARM_Assembly-0091BD?style=flat-square&logo=arm&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Matlab](https://img.shields.io/badge/MATLAB%2FSimulink-0076A8?style=flat-square&logo=mathworks&logoColor=white)

**RTOS & frameworks**
<br>
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-2EBD8E?style=flat-square&logo=freertos&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Embedded Linux](https://img.shields.io/badge/Embedded_Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Hardware & MCUs**
<br>
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ARM Cortex-M4](https://img.shields.io/badge/ARM_Cortex--M4-0091BD?style=flat-square&logo=arm&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA_Xilinx-EE0000?style=flat-square&logo=xilinx&logoColor=white)

**Protocols & network**
<br>
![CAN+CANOpen](https://img.shields.io/badge/CAN%20%2F%20CANopen-444444?style=flat-square)
![LIN](https://img.shields.io/badge/LIN-444444?style=flat-square)
![Modbus](https://img.shields.io/badge/Modbus-444444?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=flat-square&logo=google&logoColor=white)
![I2C/SPI](https://img.shields.io/badge/I2C%20%2F%20SPI-444444?style=flat-square)

**Tools & quality**
<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

</div>

<br>

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**freertos**](https://github.com/DarkBrain-LP/freertos) — Multi-ECU automotive network | Two-node embedded network (STM32F407, ARM Cortex-M4) communicating over CAN and LIN under FreeRTOS: one "control" node, one "command" node — mirrors a distributed multi-ECU architecture close to real automotive/rail embedded networks | `C` `FreeRTOS` `CAN` `LIN` |
| [**technopure_air_purifier_embd_sys**](https://github.com/DarkBrain-LP/technopure_air_purifier_embd_sys) — Connected air purifier | Production firmware: multi-task FreeRTOS architecture on ESP32 acquiring CO₂/ozone/current sensor data, driving power relays, dual HTTPS + MQTT stack for auth, telemetry and remote control | `C` `ESP-IDF` `MQTT` `I2C` `PWM` |
| [**autonomous_turtlebot**](https://github.com/DarkBrain-LP/autonomous_turtlebot) — Autonomous mobile robot | Wi-Fi fingerprinting with a KNN model for corridor positioning, plus SLAM-based mapping and LiDAR obstacle avoidance | `Python` `ROS` `SLAM` `LiDAR` |
| [**ev3-robot-sensors**](https://github.com/DarkBrain-LP/ev3-robot-sensors) — Robot servo-control | Closed-loop control on LEGO EV3: line-following and obstacle avoidance using color/ultrasonic/gyroscopic sensors, Kalman filtering, logged PID tuning | `Python` `Kalman Filter` `PID` |
| [**ascenseur_labview**](https://github.com/DarkBrain-LP/ascenseur_labview) — Elevator control-command | 4-level teaching elevator on NI myRIO: hybrid FPGA (40 MHz) + ARM Cortex-A9 Real-Time architecture, state-machine floor logic, SCAN traffic optimization, safety interlocks | `LabVIEW` `FPGA` `Real-Time` |

Full portfolio with technical write-ups: **[darkbrain-lp.github.io](https://darkbrain-lp.github.io)**

<br>

## GitHub stats

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=DarkBrain-LP&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=2EBD8E&icon_color=2EBD8E&text_color=c9d1d9" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=DarkBrain-LP&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=2EBD8E&text_color=c9d1d9&langs_count=8" />
</div>

<br>

<div align="center">

💬 **Open to full-time embedded firmware roles — energy or transportation (aerospace, rail, automotive) — anywhere in the world.**
<br>
Reach out via [email](mailto:florentyovo0@gmail.com) or [LinkedIn](https://linkedin.com/in/yawo-yovo).

</div>
