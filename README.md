<p align="center">
  <img src="assets/banner.svg?v=2" width="100%" alt="Albert Oganga — Mechanical Engineering and Mathematics at Alfred University, Class of 2029. Build. Measure. Understand." />
</p>

<p align="center">
  <a href="https://ogangaalbert.github.io/albert-oganga-portfolio/"><img src="https://img.shields.io/badge/Portfolio-Visit_Website-1C5F96?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Albert Oganga's Engineering Portfolio" /></a>
  <a href="https://www.linkedin.com/in/albert-oganga/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
  <a href="mailto:ogangaalbert005@gmail.com"><img src="https://img.shields.io/badge/Email-ogangaalbert005%40gmail.com-167D8D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Albert" /></a>
</p>

<p align="center">
  <a href="#at-a-glance">At a glance</a> ·
  <a href="#open-source-repositories">Repositories</a> ·
  <a href="#engineering-and-research-work">Projects &amp; Research</a> ·
  <a href="#toolbox">Toolbox</a> ·
  <a href="#experience-and-coursework">Experience</a> ·
  <a href="#beyond-the-lab">Beyond the lab</a>
</p>

I build and test mechanical and sensing systems, and I use computation to understand how materials and measurements behave — from **SolidWorks CAD, embedded C++, and Python mapping** to **MATLAB dashboards, UV-Vis spectroscopy, and atomistic glass simulations on HPC clusters**.

---

## At a glance

| Education | Academic Standing | Research Focus |
| :--- | :--- | :--- |
| **B.S. Mechanical Engineering & Mathematics**<br>Alfred University · Expected May 2029 | **4.00 / 4.00 GPA** · **87 credits earned**<br>Dean's List (Fall 2025, Spring 2026, Fall 2026) | **Computational & Experimental Materials**<br>Glass science · Ionic transport · IR spectroscopy · HPC |

---

## Open-source repositories

| Repository | Stack | Highlights |
| :--- | :--- | :--- |
| [**`titan-ev-battery-cooling`**](https://github.com/ogangaalbert/titan-ev-battery-cooling) | `ANSYS Fluent` `SolidWorks` `FEA` `Python` | **EV Battery Cold Plate Optimization** — 7 liquid-cooling topologies for a 24-cell module (`48–96 W`), `53` 3D CHT CFD runs (`38` `.cas.h5/.dat.h5` pairs), `6` editable Al 6061-T6 CAD bodies, `50 kPa` lid FEA (`SF = 21.1×`), and DFM/bench plan. |
| [**`smart-cooling-duct`**](https://github.com/ogangaalbert/smart-cooling-duct) | `SolidWorks v01` `C++` `Mega 2560` `Python` | Adaptive thermal cooling duct: 10 printable `STEP`/`STL` parts (`0` interferences, `0°–90°` butterfly damper motion study), `A3` drawing, Modes `A–E` feedback firmware (`DHT11`, `L293D`, `SG90`), live Matplotlib dashboard, and 87-sample Mode `D` bench data. |
| [**`ultrasonic-mapping-system`**](https://github.com/ogangaalbert/ultrasonic-mapping-system) | `C++` `Arduino` `Python` `SolidWorks v03` | Complete servo-driven 2D ultrasonic scanner: [`scanner.ino`](https://github.com/ogangaalbert/ultrasonic-mapping-system/blob/main/arduino/scanner.ino), USB serial & polar-to-Cartesian [`mapper.py`](https://github.com/ogangaalbert/ultrasonic-mapping-system/blob/main/python/mapper.py), printable `STEP`/`STL` CAD (`0` real clashes across `30°–150°`), motion studies, and bench photos. |
| [**`smart-fuel-gauge-budget-tracker`**](https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker) | `MATLAB` `uifigure` `CSV / TXT` | **FuelSense** — single-file MATLAB dashboard ([`SmartFuelGaugeApp.m`](https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker/blob/main/SmartFuelGaugeApp.m)) with dynamic tank gauge, 4-tier warnings, 14-day depletion forecast, trip planner, usage history, and export reports. |

---

## Engineering and research work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://ogangaalbert.github.io/albert-oganga-portfolio/portfolio/ev-battery-cold-plate-optimization/">
  <img src="assets/projects/ev-battery-cold-plate.png" width="100%" alt="ANSYS Fluent 2027 R1 mid-plane velocity and temperature contours for EV Battery Cold Plate Optimization" />
</a>
<h3><a href="https://ogangaalbert.github.io/albert-oganga-portfolio/portfolio/ev-battery-cold-plate-optimization/">EV Battery Cold Plate Optimization</a></h3>
<p><strong>Completed (CFD + FEA + CAD)</strong> · Thermal · ANSYS Fluent · SolidWorks · FEA</p>
<p>Designing and evaluating liquid cooling architectures for a 24-cell battery module to improve temperature uniformity and minimize pumping power. Compares 7 topologies across <strong>53 3D CHT runs</strong>, 6 SolidWorks 2026 bodies, and a <code>50 kPa</code> thermo-elastic lid FEA (<code>SF = 21.1×</code>); halving TIM cuts peak <code>T</code> by <code>1.58 K</code> at <code>0 mW</code> extra pump power.</p>
<p><a href="https://ogangaalbert.github.io/albert-oganga-portfolio/portfolio/ev-battery-cold-plate-optimization/"><strong>Case Study ↗</strong></a> · <a href="https://github.com/ogangaalbert/titan-ev-battery-cooling">Repo</a> · <a href="https://github.com/ogangaalbert/titan-ev-battery-cooling/blob/main/reports/titan_progress_report.pdf">PDF Report</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ogangaalbert/smart-cooling-duct">
  <img src="assets/projects/smart-cooling-duct-cad.png" width="100%" alt="SolidWorks v01 assembly of the Smart Cooling Duct system" />
</a>
<h3><a href="https://github.com/ogangaalbert/smart-cooling-duct">Smart Cooling Duct &amp; Adaptive Airflow Control</a></h3>
<p><strong>CAD + Bench Validated</strong> · Thermal · CAD · Mega 2560 · Python</p>
<p>Modular <strong>SolidWorks <code>v01</code></strong> cooling duct (10 printable <code>STEP</code>/<code>STL</code> parts, <code>0</code> interferences, <code>0°–90°</code> damper motion study, <code>A3</code> drawing) paired with an <strong>ELEGOO Mega 2560</strong>, <code>DHT11</code>, <code>L293D</code>, and <code>SG90</code> running Modes <code>A–E</code> with a live Python dashboard (87-sample Mode <code>D</code> test, fail-safe verified).</p>
<p><a href="https://github.com/ogangaalbert/smart-cooling-duct"><strong>Repo ↗</strong></a> · <a href="https://github.com/ogangaalbert/smart-cooling-duct/blob/main/firmware/cooling_controller/cooling_controller.ino">C++</a> · <a href="https://github.com/ogangaalbert/smart-cooling-duct/blob/main/python/dashboard.py">Python</a> · <a href="https://github.com/ogangaalbert/smart-cooling-duct/tree/main/cad">CAD v01</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ogangaalbert/ultrasonic-mapping-system">
  <img src="assets/projects/ultrasonic-v03-cad.png" width="100%" alt="SolidWorks v03 assembly of the ultrasonic mapping system" />
</a>
<h3><a href="https://github.com/ogangaalbert/ultrasonic-mapping-system">Servo-Driven Ultrasonic Mapping System</a></h3>
<p><strong>Completed</strong> · Hardware · CAD · Firmware · Python</p>
<p>Integrates an <strong>ELEGOO Mega 2560</strong>, <strong>HC-SR04</strong>, and <strong>SG90 servo</strong> with a verified 3-part <strong>SolidWorks <code>v03</code></strong> mount (<code>74.8 mm</code> tall, <code>0</code> real clashes across <code>30°–150°</code>), embedded C++ sweep firmware (<code>10°</code> steps), and a Python polar-to-Cartesian 2D mapper.</p>
<p><a href="https://github.com/ogangaalbert/ultrasonic-mapping-system"><strong>Repo ↗</strong></a> · <a href="https://github.com/ogangaalbert/ultrasonic-mapping-system/blob/main/arduino/scanner.ino">C++</a> · <a href="https://github.com/ogangaalbert/ultrasonic-mapping-system/blob/main/python/mapper.py">Python</a> · <a href="https://github.com/ogangaalbert/ultrasonic-mapping-system/tree/main/cad">CAD v03</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker">
  <img src="assets/projects/fuelsense-ui.png" width="100%" alt="FuelSense MATLAB Dashboard showing 60.0% Healthy state" />
</a>
<h3><a href="https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker">FuelSense — Smart Fuel Gauge &amp; Budget Tracker</a></h3>
<p><strong>Completed</strong> · MATLAB · GUI · Engineering Modeling</p>
<p>Single-file, 3-tab MATLAB application linking input validation, range/time-to-empty calculations, dynamic tank visualization with 4-tier warning thresholds, trip feasibility checks, 14-day depletion forecast, timestamped history, and CSV/TXT export.</p>
<p><a href="https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker"><strong>Repo ↗</strong></a> · <a href="https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker/blob/main/SmartFuelGaugeApp.m">MATLAB Code</a> · <a href="https://github.com/ogangaalbert/smart-fuel-gauge-budget-tracker/blob/main/demo/fuelsense-demo.mp4">Demo Video</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/projects/cas-oxygen-deconv.png" width="100%" alt="IRIDIA oxygen-species IR deconvolution at R = 4.0 showing oxygen tricluster surge" />
<h3>Computational IR Spectroscopy of CAS Glasses</h3>
<p><strong>Summer Research</strong> · May–Aug 2026 · Advisor: Dr. Rebecca Welch</p>
<p>Combined <strong>LAMMPS (SHIK potential)</strong> melt-quench MD, <strong>CHGNet</strong> relaxation, and <strong>IRIDIA</strong> normal-mode deconvolution across six <code>CaO–Al₂O₃–SiO₂</code> compositions (<code>R = 0.4–4.0</code>, ~1,000 atoms). Found oxygen triclusters (<code>TBO</code>) drive charge balance in peraluminous glasses while <code>Al[4]</code> remains dominant.</p>
<p><code>LAMMPS</code> <code>SHIK</code> <code>CHGNet</code> <code>IRIDIA</code> <code>PyTorch/CUDA</code> <code>Slurm</code></p>
</td>
<td width="50%" valign="top">
<img src="assets/projects/ai-digital-twin-au.jpg" width="100%" alt="Albert Oganga presenting the AI-Powered Digital Twin poster at the Alfred University Energy Conference" />
<h3>AI-Powered Digital Twin for Smart Battery Management</h3>
<p><strong>Conference Poster</strong> · Oct 2025 · Alfred University Energy Conference</p>
<p>Co-authored with Johnson Jasson. Proposed a 5-stage CNN-driven digital twin architecture connecting IoT battery telemetry (<code>V, I, T</code>) to real-time <code>SOC/SOH</code> estimation and smart BMS control loops for renewable microgrids, comparing CNN, DNN, and traditional ML tradeoffs.</p>
<p><code>Digital Twins</code> <code>CNNs</code> <code>BMS</code> <code>Energy Systems</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/projects/thermal-response.png" width="100%" alt="Plot of mean wax melting time versus hollow iron rod diameter across 60 trials" />
<h3>Thermal Transport in Hollow Metal Rods</h3>
<p><strong>Experimental Study</strong> · 2024–2025 · 60 Trials</p>
<p>Controlled investigation across 10 hollow iron rod diameters (<code>5.04–17.40 mm</code>, fixed length and wall thickness). Mean thermal response time dropped <strong>46.8%</strong> (<code>75.82 s → 40.31 s</code>) with strong log-linear fit (<code>R = −0.982</code>, <code>R² = 0.964</code>) and <code>1.77%–2.20%</code> propagated uncertainty.</p>
<p><code>Heat Transfer</code> <code>Regression</code> <code>Uncertainty Analysis</code></p>
</td>
<td width="50%" valign="top">
<img src="assets/projects/iron-corrosion-uvvis.png" width="100%" alt="Bar chart of UV-Vis corrosion rate by cation ionic radius with error bars" />
<h3>Spectrophotometric Analysis of Iron Corrosion</h3>
<p><strong>Experimental Study</strong> · 2023–2024 · UV-Vis Spectroscopy</p>
<p>Compared four <code>0.5 M</code> chloride electrolytes (<code>Mg²⁺</code>, <code>Ca²⁺</code>, <code>Na⁺</code>, <code>K⁺</code>) across 20 six-day immersion trials using Beer–Lambert UV-Vis calibration at <code>509.9 nm</code> (<code>R² = 0.998</code>). <code>K⁺</code> drove the highest corrosion rate (<code>0.0751 mm/yr</code> vs <code>0.0094</code> for <code>Mg²⁺</code>); UV-Vis cut uncertainty from <strong>40–72% → 2.1–2.6%</strong>.</p>
<p><code>UV-Vis</code> <code>Beer–Lambert</code> <code>Materials</code> <code>Error Propagation</code></p>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<h3>Atomic Packing &amp; Ionic Transport in Lithium Silicate Glasses</h3>
<p><strong>Ongoing ARGUS Fellowship</strong> · Aug 2026 – Present · <code>$748.18</code> Award · Advisor: Dr. Caio Bragatto</p>
<p>Designing six <code>Li₂O–SiO₂</code> glass compositions (<code>0.30 ≤ x ≤ 0.50</code>) using density measurements and impedance spectroscopy (<code>50–400 °C</code>) to compare <code>APF</code> and <code>RUPF</code> packing metrics against ionic conductivity. <code>Glass Science</code> <code>Impedance Spectroscopy</code> <code>ARGUS Fellowship</code></p>
</td>
</tr>
</table>

---

## Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,c,matlab,arduino,pytorch,linux,git,github&amp;theme=dark&amp;perline=9" alt="Python, C++, C, MATLAB, Arduino, PyTorch, Linux, Git and GitHub" />
</p>

| Area | Tools & Methods |
| :--- | :--- |
| **Design & Build** | SolidWorks (`CAD`, `STEP`/`STL`, motion studies) · ELEGOO Mega 2560 / Arduino · ESP32 · HC-SR04 · SG90 Servo · Breadboarding · Serial I/O |
| **Code & Compute** | Python (`NumPy`, `SciPy`, `Matplotlib`, `pyserial`) · MATLAB (`uifigure`) · C/C++ · PyTorch · CUDA · Linux · Slurm / HPC · LAMMPS · CHGNet · IRIDIA |
| **Test & Analyze** | Experimental design · UV-Vis spectrophotometry · Impedance spectroscopy · Thermal testing · Calibration · Regression · Error propagation |

---

## Experience and coursework

**ARGUS Undergraduate Research Fellow · Alfred University**  
*Aug 2026 – Present · Advisor: Dr. Caio Bragatto · `$748.18` Award*  
Investigating atomic packing (`APF` / `RUPF`) and ionic conductivity across six lithium silicate glass compositions.

**Summer Undergraduate Researcher · Alfred University**  
*May 2026 – Aug 2026 · Advisor: Dr. Rebecca Welch*  
Built, debugged, and ran 72-hour Slurm/CUDA `LAMMPS + CHGNet + IRIDIA` simulations across six calcium aluminosilicate compositions, presenting final findings on oxygen triclusters and IR peak assignments.

**Leadership & Community**
- **NSBE (Alfred University):** Co-President & Founder *(Feb 2026 – Present)*
- **Mug Drop Club:** Vice President Shadow *(Aug 2025 – Present)* — helped grow active membership by 20%
- **Student Enrichment Program:** Co-founder *(Sept 2023)* — mentored 200+ students in STEM and university applications

<details>
<summary><strong>Completed coursework (87 earned credits · 4.00 GPA · Dean's List 3×)</strong></summary>

- **Mechanical & Engineering Core:** Statics (`MECH 211`), Thermodynamics I (`MECH 320`), Structure & Properties of Materials (`ENGR 204`), CAD (`ENGR 102`), CAE (`ENGR 104`), Engineering Statistics (`ENGR 305`), Emerging Nanoelectronics (`ELEC 453`), Engineering Foundations (`ENGR 117`), Intro to Engineering (`ENGR 101`), Technical Communications (`ENGR 110`)
- **Mathematics:** Calculus I–III (`MATH 151, 152, 253`), Discrete Mathematics (`MATH 181`, Washington Univ. transfer)
- **Physics & Chemistry:** Physics I & II (`PHYS 111, 125, 126`), General Chemistry I & II + Lab (`CHEM 105, 106, 106L`)
- **Languages & Humanities:** French I (`FREN 101`), Kiswahili A: Literature (`SWHL 311`), Writing I (`ENGL 101`), Philosophy (`PHIL 101`), Psychology (`PSYC 101`), Geography (`GEOG 100`)

</details>

---

## Beyond the lab

<p align="center">
  <img src="assets/rubiks-cube.gif" width="49%" alt="A gently rotating 3D Rubik's cube" />
  <img src="assets/chess.gif" width="49%" alt="A chess knight following an eight-move legal loop around the board" />
</p>

<p align="center">Rubik's cubes · Chess · Hiking · Traveling · Piano · Aviation</p>

---

<p align="center"><strong>Interested in collaborating on mechanical design, embedded sensing, thermal systems, or computational materials?</strong><br><a href="https://ogangaalbert.github.io/albert-oganga-portfolio/"><strong>Portfolio Website ↗</strong></a> · <a href="mailto:ogangaalbert005@gmail.com">ogangaalbert005@gmail.com</a> · <a href="https://www.linkedin.com/in/albert-oganga/">LinkedIn ↗</a></p>

<!-- Banner & hobby GIFs local; technology icons by skillicons.dev; badges by shields.io -->
