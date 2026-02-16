# Constrained Nonlinear MPC for Autonomous Racing

![Demo](assets/1.gif)

![MPC](https://img.shields.io/badge/Control-MPC-blue)
![MATLAB](https://img.shields.io/badge/Language-MATLAB-orange)


## Project Summary

This project implements a high-performance Model Predictive Control (MPC) framework for autonomous racing on the Circuit of the Americas track. The controller combines time-optimal trajectory planning with real-time obstacle avoidance while enforcing nonlinear vehicle dynamics and safety constraints.

The objective is to complete the track as quickly as possible without violating steering, traction, or collision limits.

---

## Key Capabilities

- Nonlinear bicycle vehicle model  
- Pacejka tire force modeling for realistic lateral dynamics  
- Time-optimal trajectory generation  
- Receding-horizon MPC for real-time control  
- Dynamic obstacle avoidance with 150 m sensing range  
- Steering, traction, and track boundary constraint handling  

---

## Control Architecture

### Offline Phase – Time-Optimal Planning  
An optimal control problem is solved to compute the fastest feasible racing line on an obstacle-free track while respecting dynamic and actuation constraints.

### Online Phase – Obstacle-Aware MPC  
A receding-horizon controller updates control inputs at each time step, reacting to randomly generated obstacles while maintaining feasibility and performance.

---

## Implementation

- MATLAB-based simulation environment  
- Nonlinear vehicle dynamics integration  
- Constrained MPC formulation  
- Integrated obstacle sensing and control update pipeline  

---

## Applications

- Autonomous racing systems  
- High-speed vehicle control  
- Advanced driver assistance systems (ADAS)  
- Nonlinear constrained control validation
