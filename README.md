# **Robotic knee joint simulation platform**
## Purpose
This platform is developed aiming at providing an easier way for researchers to do biomechanical tests and experiments on joints.
## Functions
The platform is able to do coordinate registration with two control mode through user interface.

Displacement control mode: Tell robot where to go in any coordinate (global/tool/sample)

Force control mode: According to given force, the robot arm is able to reach the equilibrium and find the neutral path

User interface: Allow force data reading and storage, camera real-time visualization and robot control

## Robot
Our robot model is Ufactory Xarm 850. All python scripts are developed based on python API: https://github.com/xArm-Developer/xArm-Python-SDK

Before user interface usage, set python excutable path and python functional scripts in LabView back panel 
