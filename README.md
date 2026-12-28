# Ryan Chen

Mechanical Engineering at the University of Waterloo · [Portfolio](https://ryanch3nn.github.io/) · [LinkedIn](https://www.linkedin.com/in/ryanch3n/)

I build robots and write control software. I'm interested in undergraduate research on robotic manipulation, especially how well a motion planned in simulation transfers to physical hardware.

## [Talos](https://github.com/lucaschi2026-code/Talos) · Five-axis desktop robot arm

Lucas Chi and I built a 3D-printed arm with 420 mm of reach and six servos, including one for the gripper. I worked on the MuJoCo simulation, inverse kinematics and Python controls.

<p align="center">
  <img src="talos.png" width="53%" alt="Talos CAD assembly showing the base, arm links and gripper">
  <img src="demo.gif" width="25%" alt="Keyboard-controlled Talos lifting a green part from a chair and placing it on the table">
</p>
<p align="center"><em>CAD assembly and keyboard-controlled pick-and-place on the physical arm (2× speed).</em></p>

- **Hardware.** I wrote a [keyboard controller](https://github.com/lucaschi2026-code/Talos/blob/main/control/drive_real.py) that mirrors the arm's motion in MuJoCo. During [calibration](https://github.com/lucaschi2026-code/Talos/blob/main/control/CALIBRATION.md), we verified all six servo zero readings to within eight encoder counts (about 0.7°).
- **Simulation.** I implemented [inverse kinematics](https://github.com/lucaschi2026-code/Talos/blob/main/sim/autopick.py) to plan a top-down grasp from a known block position. The controller checks joint limits and uses the same movement commands as the keyboard driver to pick up and transfer the block.

[STEP assembly](https://github.com/lucaschi2026-code/Talos/blob/main/cad/step/talos_arm_assembly.step) · [Design calculations](https://github.com/lucaschi2026-code/Talos/blob/main/calcs/README.md) · [Simulation tests](https://github.com/lucaschi2026-code/Talos/blob/main/sim/test_autopick.py)

## Other engineering work

**Waterloo Rocketry** — I worked with two teammates to redesign and machine parts for the electrical ground support equipment. We cut the time to move the unit one metre in the bay by about **75%**, from roughly 60 seconds to 15.

**[Planet Hunters](https://github.com/ryanch3nn/planet-hunters) · Inspirit AI** — I used a Streamlit dashboard to explore a convolutional neural network's predictions on stellar brightness data. I compared confusion matrices to see where the classifier missed potential exoplanets.

**Embedded systems** — I built a Raspberry Pi alarm with colour-based input, an LCD countdown and an audible alert.

**Tools** · SOLIDWORKS (CSWA), Python, MuJoCo, Java, Arduino and Raspberry Pi

**Machining** · Lathe turning, taper turning, drill press operation and end milling
