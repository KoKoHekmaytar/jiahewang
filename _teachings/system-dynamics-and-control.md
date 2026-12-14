---
layout: course
title: "System Dynamics and Control"
description: "Supported MAE 318 by helping update and improve the laboratory experiments."
instructor: Dr. Ivy Chang
year: 2026
term: "2026 Fall"
course_id: mae-318-system-dynamics-and-control
---

## Teaching Assistant

**Teaching Assistant** for _MAE 318: System Dynamics and Control_.

**Instructor:** Dr. Ivy Chang

**Period:** 2026 Fall

- Helped update and improve laboratory experiments
- Supported hands-on learning in system dynamics and control

## Laboratory Updates

Selected lab modules updated for MAE 318, covering motor identification, plant modeling, and current-mode PID control on a cable-driven mass–spring platform.

{% include figure.liquid path="assets/img/teachings/mae318/lab_setup.png" class="img-fluid rounded z-depth-1" zoomable=true alt="MAE 318 cable-driven mass-spring laboratory setup" caption="Laboratory hardware: motor–pulley drive and sliding carriage with elastic elements." %}

### 1. Identify the motor without the mechanical load

Parameter identification of the motor alone (no carriage load), using a short torque pulse and free shaft-speed decay to estimate motor dynamics.

{% include figure.liquid path="assets/img/teachings/mae318/motor_identification.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Motor identification: measured torque pulse and shaft-speed decay" caption="Motor-only identification: measured torque pulse (a) and free speed decay after pulse end (b)." %}

### 2. System parameter identification

Equivalent mechanical model of the cable-driven carriage (\(x = r\theta\)) and identification of plant parameters (\(M\), \(D\), \(K\), friction) by comparing encoder response with model predictions under measured torque.

{% include figure.liquid path="assets/img/teachings/mae318/equivalent_model.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Equivalent mechanical model of the MAE 318 lab plant" caption="Equivalent mechanical model relating motor rotation \(\theta\) to carriage displacement \(x\)." %}

{% include figure.liquid path="assets/img/teachings/mae318/system_parameter_identification.png" class="img-fluid rounded z-depth-1" zoomable=true alt="System parameter identification: encoder vs model under current-mode torque pulse" caption="System parameter identification: encoder response versus model under measured torque and ideal impulse." %}

### 3. Current-mode based PID control

Closed-loop position control using current-mode torque actuation and PID on encoder feedback.

{% include figure.liquid path="assets/img/teachings/mae318/current_mode_pid.png" class="img-fluid rounded z-depth-1" zoomable=true alt="Current-mode PID control: setpoint versus encoder position and torque" caption="Current-mode PID experiment: setpoint versus relative encoder position, with commanded torque." %}
