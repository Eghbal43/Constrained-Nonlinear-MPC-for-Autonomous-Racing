#  Autonomous Racing Control with Obstacle Avoidance

![Demo](assets/1.gif)

![bicycleMPC](https://img.shields.io/badge/bicycle-MPC-blue)
![Primary language](https://img.shields.io/badge/MATLAB-100.0%25-orange)
![License](https://img.shields.io/badge/license-MIT-red)


This project implements model predictive control (MPC) and trajectory optimization for autonomous navigation of a nonlinear bicycle model on a pre-defined race track. The vehicle is tasked with completing the Circuit of the Americas track as quickly and safely as possible, using both offline planning and real-time control strategies.

**Time-Optimal Trajectory Planning**

the controller is optimized to minimize lap time on an obstacle-free map. 

**Real-Time Obstacle-Aware MPC**

the controller is extended to a receding-horizon control framework to dynamically avoid randomly placed obstacles detected within a limited sensing range (150 meters).

**Key Features**
  -	Nonlinear bicycle dynamics with lateral tire forces using the Pacejka “Magic Formula”
  -	Trajectory optimization with constraints on traction and steering
  -	Receding horizon control for real-time reactive obstacle avoidance
  -	MATLAB implementation using provided simulation tools (e.g., forwardIntegrateControlInput, senseObstacles, generateRandomObstacles)