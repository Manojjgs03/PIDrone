# 🚁 PIDrone — 3-Axis UAV Attitude Control Simulator

A Python-based flight dynamics simulator that models a drone's 
rotational motion and stabilizes it using PID controllers on 
all 3 axes — Roll, Pitch, and Yaw.

---

## 🎯 Features

- 3-axis attitude control using PID controllers
- Euler equation based drone dynamics (6-DOF)
- Disturbance recovery — simulates wind gust and auto-recovery
- IMU sensor noise simulation for realistic behavior
- PID gain tuning comparison graphs (Kp analysis)
- 3D animated drone visualization

---

## 🛠️ Tech Stack

- Python 3
- NumPy — dynamics and matrix math
- Matplotlib — plotting and 3D animation
- Google Colab — development environment

---

## 🚀 How to Run

1. Open `PIDrone.ipynb` in Google Colab
2. Run all cells top to bottom (Ctrl+F9)
3. View stabilization graphs
4. View 3D animation GIF

---

## 📊 Results

| Axis  | Initial Angle | Settled At | Time Taken |
|-------|--------------|------------|------------|
| Roll  | 20°          | 0°         | ~0.1s      |
| Pitch | 15°          | 0°         | ~0.1s      |
| Yaw   | 10°          | 0°         | ~0.15s     |

- PID successfully recovers from mid-flight disturbance (wind gust)
- Sensor noise handled without losing stability
- Kp tuning comparison shows optimal gain selection

---

## 📚 What I Learned

- Drone rotational dynamics using Euler's equations
- PID controller design and tuning (Kp, Ki, Kd)
- Integral windup problem and clamping solution
- IMU sensor noise modeling
- 3D rotation matrices for visualization
- Numerical integration for physics simulation

---

## 👨‍💻 Author

Manoj — B.Tech Aeronautical Engineering, MRCET Hyderabad
