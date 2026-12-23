# Hello!

I’m learning robotics software engineering from scratch—no endless tutorial loops, just building real robots, breaking things, figuring out the math, and documenting everything along the way.

This organisation is my virtual lab bench setup. Instead of keeping everything hidden until it's "perfect," I’m sharing my messy yet exciting journey from "Hello, World" to full-stack robotics in the open. Will be updating my [logbook](https://ani-rudhan.github.io/) with my TILs and logs.

---

## The "Build-to-Learn" Plan

My roadmap is built around **4 hands-on capstone projects** that force me to pick up the fundamentals — Control Theory, ROS 2, Kinematics, Simulation (MuJoCo & Gazebo), State Estimation, and Edge Perception—in a structured order:

| # | Capstone Project | What I'm Building & Learning | Status |
|---|---|---|---|
| **P1** | **Self-Balancing Robot** | Stepper-based bot to learn basic motion control, IMU noise profiling, PID → LQR control, and core ROS 2 telemetry. | Up First |
| **P2** | **3-DOF / 4-DOF Desktop Arm** | 3D-printed manipulator to tackle URDF/Xacro, TF2 frames, `ros2_control` HAL, and FK/IK solvers. | Planned |
| **P3** | **Autonomous Diff-Drive Rover** | Mobile robot for Gazebo simulation, EKF sensor fusion, SLAM, and Nav2 autonomous navigation. | Planned |
| **P4** | **Vision-Guided Tracker / Sorter** | Mounting cameras and perception pipelines onto my arm/rover to connect pixels to physical motion. | Planned |

---

## Not Just Code

Robotics isn't just writing C++ or Python, so you'll find a mix of deliverables across the repos here:
* **Code & ROS 2 Packages** — Real-time firmware, C++ libraries, simulation setups, and control loops.
* **CAD & Hardware (`.step` / `.stl`)** — Mechanical designs and 3D-printable parts for the physical builds.
* **Math & Concept Notes (`.md` / `.ipynb`)** — My independent math track (Linear Algebra, Control Theory, Rigid Body Transforms) and plain-English summaries of what I've learned.

---

## How I Track Progress

I use a public **GitHub Project Board** (following the Alastair Method) to keep myself honest and focused. I limit myself to **max 2 active milestones** at a time, and nothing gets marked as **Demonstrated** until the code, CAD, or summary notes are tested and pushed here.

[Check out the live Robotics Engineering Roadmap Board](https://github.com/orgs/robotics-roadmap/projects/1)

---

## Say Hi!

I’m still learning and figuring a lot of this out as I go. If you’re on a similar robotics journey, spot a bug in my math, or just want to nerd out about control loops and ROS 2, feel free to poke around the repos or reach out!
