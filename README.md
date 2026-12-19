<div align="center">

<img src="assets/hero-scene.svg" width="100%" alt="Ujjwal Kumar - Silicon, UAV Autonomy, Edge ML"/>

<br/>

<img src="assets/uav-radar.gif" width="420" alt="C-UAS autonomous tracking and MAVLink telemetry HUD"/>

<sub><code>C-UAS // live autonomous tracking, 8-state Kalman prediction &amp; MAVLink telemetry loop</code></sub>

<br/><br/>

<a href="https://readme-typing-svg.demolab.com">
  <img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&weight=500&size=21&duration=3200&pause=900&color=FFFFFF&center=true&vCenter=true&width=780&lines=Counter-UAS+Autonomy%3A+YOLO11n+%2B+Kalman+%2B+MAVLink+on+Jetson+%26+Pixhawk;VLSI+%26+Silicon%3A+90nm+RTL-to-GDSII+%26+125+MHz+RV32I+RISC-V;Embedded+%26+UAV%3A+Bare-Metal+ATmega2560%2C+ESP32+%26+Raspberry+Pi;Edge+ML%3A+Multispectral+UAV+NPK+Mapping+%26+Real-Time+Vision" alt="Typing animation"/>
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-ujjwal339.vercel.app-1c1c22?style=for-the-badge&logo=vercel&logoColor=white&labelColor=09090d)](https://portfolio-ujjwal339.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ujjwal%20Kumar-1c1c22?style=for-the-badge&logo=linkedin&logoColor=93c5fd&labelColor=09090d)](https://www.linkedin.com/in/ujjwal-kumar-07b4322a6)
[![Email](https://img.shields.io/badge/Email-kaushalujjwal261%40gmail.com-1c1c22?style=for-the-badge&logo=gmail&logoColor=f0abfc&labelColor=09090d)](mailto:kaushalujjwal261@gmail.com)
[![Certificates](https://img.shields.io/badge/Certificates-View_Repo-1c1c22?style=for-the-badge&logo=github&logoColor=fdba74&labelColor=09090d)](https://github.com/Ujjwal339/certificates)

<br/>

<sub><i>from 90nm CMOS layouts to autonomous flight controllers and edge inference</i></sub>

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-about.svg" width="100%" alt="Chapter 01: About &amp; Identity"/>

</div>

<img align="right" height="250" src="assets/silicon-scope.gif" alt="Silicon and Embedded Logic Analyzer Scope"/>

I am **Ujjwal Kumar**, a B.Tech **Electronics & Communication Engineering** undergraduate at **IIIT Manipur** (2023–2027, CGPA **8.02**) working across the boundary of **custom silicon**, **drone & embedded hardware**, and **edge ML deployment**. My work spans from taking an 11-tap CSHM FIR filter through a full **90nm CMOS RTL-to-GDSII** tape-out and closing timing on a **5-stage RV32I RISC-V core**, to building onboard **Counter-UAS perception & MAVLink guidance** pipelines for **NVIDIA Jetson Orin + Pixhawk** and **lightweight UAV multispectral ML models** for offline field deployment.

- **NIELIT Virtual Academy (MeitY):** Online Internships in **RTL Design (Verilog HDL)** & **HLS Programming (C/C++)**
- **IIT (ISM) Dhanbad:** Bootcamp on **Electronics for Unmanned Aerial Systems** (Pixhawk quadcopter build)
- **NetElixir AIgnition 3.0:** **Top 10** Finalist (Probabilistic Revenue Forecasting)
- **Hardware Competitions:** **2nd Place** Circuit Design (NIELIT Imphal), **3rd Place** Line Follower & Innovation Expo (MTU)

```systemverilog
module ujjwal_kumar (
    input  logic        clk,          // 200 MHz ASIC | 125 MHz FPGA | UAV loop
    input  logic        rst_n,
    output logic [31:0] silicon_out,  // CSHM 90nm GDSII & RV32I Zybo Z7
    output logic [31:0] edge_uav_out  // C-UAS Jetson/Pixhawk & UAV NPK Edge ML
);
    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            silicon_out  <= 32'd0;
            edge_uav_out <= 32'd0;
        end else begin
            silicon_out  <= silicon_out  + 32'd1;
            edge_uav_out <= edge_uav_out + 32'd1;
        end
    end
endmodule
```

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-now.svg" width="100%" alt="Chapter 02: Active Missions"/>

<img src="assets/missions.svg" width="100%" alt="C-UAS, 90nm CSHM &amp; RV32I, UAV Soil NPK, IIIT Manipur"/>

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-arsenal.svg" width="100%" alt="Chapter 03: Tech Arsenal"/>

<img src="assets/loadout.svg" width="100%" alt="Silicon &amp; EDA, UAV &amp; Embedded, Edge ML &amp; Vision, Software &amp; Ops"/>

<br/>

<img src="https://skillicons.dev/icons?i=py,c,cpp,ts,fastapi,tensorflow,opencv,linux,git&theme=dark" height="34" alt="Python, C, C++, TypeScript, FastAPI, TensorFlow, OpenCV, Linux, Git"/>

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-works.svg" width="100%" alt="Chapter 04: Selected Systems"/>

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/C-UAS">
        <img src="assets/card-cuas.gif" width="100%" alt="C-UAS Unified - Edge Counter-UAS Perception and MAVLink Guidance"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/Multi-spectral-image-processing-for-NPK-prediction">
        <img src="assets/card-npk.gif" width="100%" alt="Spatial Soil NPK Prediction - Multi-Spectral Regression"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/CSHM-fir-filter-asic">
        <img src="assets/card-asic.gif" width="100%" alt="CSHM 11-Tap FIR Filter - 90nm RTL-to-GDSII"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/RISC-V">
        <img src="assets/card-riscv.gif" width="100%" alt="RV32I 5-Stage Pipelined Processor"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/Dino_game_atmega2560">
        <img src="assets/card-dino.gif" width="100%" alt="ATmega2560 Bare-Metal LCD Runner"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/home-automation">
        <img src="assets/card-esp32.gif" width="100%" alt="ESP32 Smart 4-Relay Controller"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/servillance-camera-using-telegram-bot-and-rasberry-pi3">
        <img src="assets/card-rpi.gif" width="100%" alt="Raspberry Pi 3 Telegram Surveillance Node"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/object-detection-using-yolo">
        <img src="assets/card-yolo.gif" width="100%" alt="YOLOv3-SPP Real-Time Vision Server"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/NetElixir-Revenue-Forecaster">
        <img src="assets/card-forecaster.gif" width="100%" alt="NetElixir Quantile Revenue Forecaster"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/tcl-vlsi-programming">
        <img src="assets/card-eda.gif" width="100%" alt="VLSI EDA Report Parsers and Timing Utilities"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/5-ir-sensor-array-line-follower">
        <img src="assets/card-linefollower.gif" width="100%" alt="5-Channel IR Array Line Follower"/>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/Ujjwal339/robo-war-bot">
        <img src="assets/card-robowar.gif" width="100%" alt="Robo-War High-Torque Drive Controller"/>
      </a>
    </td>
  </tr>
</table>

<sub>Also on GitHub: <a href="https://github.com/Ujjwal339/perl-vlsi-programming">Perl VLSI Scripting</a> · <a href="https://github.com/Ujjwal339/portfolio">Portfolio Source</a> · <a href="https://github.com/Ujjwal339/certificates">Certificates</a> · <a href="https://github.com/Ujjwal339/cyber-security">Cyber Security</a></sub>

</div>

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-flow.svg" width="100%" alt="Chapter 05: System Architecture"/>

</div>

```mermaid
flowchart LR
    subgraph Silicon["Silicon & FPGA"]
        A[Verilog / Vitis HLS] --> B[Self-Checking TB]
        B --> C[Vivado Zybo Z7 / Genus-Innovus 90nm]
    end
    subgraph Drone["UAV & Embedded Targets"]
        D[Jetson Orin · Pixhawk · ATmega2560 · ESP32] --> E[Kalman Tracker · Safety FSM · MAVLink]
    end
    subgraph EdgeML["Edge Inference"]
        F[Camera & Spectral Streams] --> G[YOLO11n · MobileNetV3 · XGBoost]
        G --> H[FastAPI HUD / Offline Field Maps]
    end

    C --> D
    F --> G
    G --> E

    style A fill:#0a0a10,stroke:#f0abfc,color:#fff
    style B fill:#0a0a10,stroke:#a855f7,color:#fff
    style C fill:#0a0a10,stroke:#ffffff,color:#fff
    style D fill:#0a0a10,stroke:#fdba74,color:#fff
    style E fill:#0a0a10,stroke:#ea580c,color:#fff
    style F fill:#0a0a10,stroke:#93c5fd,color:#fff
    style G fill:#0a0a10,stroke:#2563eb,color:#fff
    style H fill:#0a0a10,stroke:#ffffff,color:#fff
```

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

<img src="assets/h-records.svg" width="100%" alt="Chapter 06: Telemetry &amp; Records"/>

[![Followers](https://img.shields.io/github/followers/Ujjwal339?style=for-the-badge&label=FOLLOWERS&color=1c1c22&labelColor=09090d)](https://github.com/Ujjwal339?tab=followers)
[![Public Repos](https://img.shields.io/badge/PUBLIC%20REPOS-17-1c1c22?style=for-the-badge&labelColor=09090d)](https://github.com/Ujjwal339?tab=repositories)
[![Contributions](https://img.shields.io/badge/1Y%20CONTRIBUTIONS-158-1c1c22?style=for-the-badge&labelColor=09090d)](https://github.com/Ujjwal339)

<br/>

<img src="assets/stats.svg" alt="GitHub snapshot for Ujjwal339" height="194"/>
<img src="assets/languages.svg" alt="Languages across repositories for Ujjwal339" height="194"/>

<br/><br/>

<img src="https://streak-stats.demolab.com/?user=Ujjwal339&theme=dark&hide_border=true&background=09090d&ring=f0abfc&fire=fdba74&currStreakLabel=93c5fd&sideLabels=c8c8d4&currStreakNum=ffffff&sideNums=ffffff&dates=8e8e9c" height="170" alt="GitHub Streak Stats"/>

<br/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Ujjwal339&theme=transparent" width="84%" alt="GitHub Profile Details Summary"/>

<br/>

<img src="assets/activity-graph.svg" width="92%" alt="12-month Contribution Activity Graph for Ujjwal339"/>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ujjwal339/Ujjwal339/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ujjwal339/Ujjwal339/output/github-contribution-grid-snake.svg">
  <img alt="contribution snake graph" src="https://raw.githubusercontent.com/Ujjwal339/Ujjwal339/output/github-contribution-grid-snake-dark.svg" width="100%"/>
</picture>

<br/><br/>

<img src="assets/footer-scene.svg" width="100%" alt="Silicon to Autonomous Edge - Ujjwal Kumar"/>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Ujjwal339&style=for-the-badge&color=1c1c22&labelColor=09090d)

<img src="assets/trace-divider.svg" alt="circuit trace divider" width="100%"/>

<sub><code>// Ujjwal Kumar | IIIT Manipur | VLSI, UAV &amp; Embedded Systems, Edge ML</code></sub>

</div>
