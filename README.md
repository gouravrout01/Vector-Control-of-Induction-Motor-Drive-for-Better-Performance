# Vector-Control-of-Induction-Motor-Drive-for-Better-Performance
This `README.md` file is structured to showcase your project "Vector Control of Induction Motor Drive for Better Performance" on GitHub, highlighting the technical depth, methodology, and results described in your report.
# Vector Control of Induction Motor Drive for Better Performance

This project investigates the **Closed-Loop Vector Control (Field-Oriented Control)** of a three-phase induction motor to achieve superior dynamic performance. By decoupling torque and flux, the system transforms the complex dynamics of an AC motor into a structure that mimics the simplicity of a DC motor.
## 📌 Project Overview
Induction motors are widely used in industry due to their reliability, but precise control under variable loads is traditionally challenging. This research utilizes **Vector Control (FOC)** to:
* Independently regulate **Flux ($I_d$)** and **Torque ($I_q$)** components.
* Enhance dynamic response and stability in high-performance applications like robotics and EVs.
* Analyze and mitigate stator current harmonics using **low-pass filters**.
## ⚙️ Technical Principles
### The Concept of Decoupling
The core of Vector Control is separating the stator current into two orthogonal components:
**$I_d$ (Direct Axis):** Responsible for Flux Control, analogous to the field current in a DC motor.
**$I_q$ (Quadrature Axis):** Responsible for Torque Control, analogous to armature current in a DC motor.

### Mathematical Transformations
To process physical three-phase AC signals $(a, b, c)$ into a two-phase DC system $(d, q)$, the project employs the **Clarke Transformation**. This simplifies control by allowing standard **PID controllers** to track constant setpoints rather than sinusoidal signals.

## 🚀 Simulation Model
The project includes a comprehensive **MATLAB/Simulink** model.
**Motor Specs:** 50 HP, 460 V, 60 Hz, 1780 RPM squirrel-cage induction motor.
**Control Blocks:** Includes Reference Torque, $I_{abc}$ Calculation, $I_{abc}$ to $I_{dq}$ blocks, and PWM Generation.

## 📊 Results & Observations
The simulation demonstrated the following performance metrics:
**Startup:** High transient oscillation in stator current ($I_{abc}$) during the initial 1-second acceleration phase.
**Speed:** Linear acceleration from $0$ to the set point within approximately 1 second with no significant overshoot.
**Torque:** Sharp rise to ~200 N-m for acceleration, settling at the load torque level once synchronous speed is approached.

## 🛠 Challenges & Future Work
**PID Tuning:** Achieving optimal values for decoupled control remains a challenge due to parameter interdependency.
**Harmonic Reduction:** Future prospects include integrating more advanced low-pass filters to further reduce **Total Harmonic Distortion (THD)**.
## 👥 Authors
**Gourav Rout** (122EE0161) 
**Supervisor:** Dr. Kanungo Barada Mohanty, National Institute of Technology, Rourkela.



---

Would you like me to include the specific LaTeX equations for the synchronous speed calculation or the Clarke transformation in the README?
