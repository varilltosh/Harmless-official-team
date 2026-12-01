# Thanabhum Kunmas (Pooh) 👋

**Robotics & AI Engineer | Electrical Engineering | Intelligent Automation**  
🔗 **GitHub:** [@thanabhumk](https://github.com/thanabhumk) · **Location:** Thailand

Electrical Engineering student at Kasetsart University (International Undergraduate Program) focused on Robotics, Artificial Intelligence, Computer Vision, and Industrial Automation. Experience includes an international research internship at Kyushu Institute of Technology (Japan), humanoid robot motion imitation, industrial surface defect detection, and IoT- and PLC-based autonomous material delivery systems.

> **Engineering Philosophy:** *Connecting electrical engineering, intelligent algorithms, and robotics to create practical solutions for real-world problems.*

---

## 🛠️ Technical Skills
- **Programming & Development:** Python, C, MATLAB, Arduino
- **Artificial Intelligence & Computer Vision:** Deep Learning, Unsupervised Anomaly Detection, Image Processing & Segmentation, Object Detection, Motion Estimation & Retargeting
- **Robotics & Industrial Automation:** ROS 2 Humble, Gazebo Fortress & Webots, Unitree G1 Humanoid Robot, MiR200 Autonomous Mobile Robot, Mitsubishi MELSEC iQ-R PLC, Advantech WISE-4012, Node-RED, MQTT (Mosquitto), InfluxDB, Grafana, REST API & Industrial Communication, Sensor Integration & Control Systems
- **Engineering Tools:** AutoCAD, Atollic TrueSTUDIO, MATLAB, Arduino IDE, Google Colab, Git & GitHub

---

## 🚀 Featured Engineering Projects

### 1. [OPPA-HUMANOID — Video to Unitree G1 Dance](../team-project/oppa-humanoid/)
*Humanoid Robotics | Motion Imitation | AI*
- Developed a video-to-robot motion imitation pipeline translating human dance movements into Unitree G1 humanoid robot motions.
- **Tech Stack:** Python, GVHMR, GMR, PyTorch, Motion Retargeting, Reinforcement Learning (PPO).
- **Highlights:** Human motion estimation from video input, motion retargeting for humanoid control, and AI-driven motion generation.

### 2. Smart Logistics System for Factory & Warehouse Automation (Senior Project II)
*Industrial Automation | Autonomous Mobile Robotics | IIoT & Edge Computing*  
*Faculty of Engineering, Kasetsart University — Advisor: Assoc. Prof. Dr. Chowarit Mitsantisuk*
- Engineered an event-driven intralogistics system that eliminates manual dispatch delays by automatically triggering **MiR200 Autonomous Mobile Robot (AMR)** missions from real-time sensor events using edge intelligence.
- **Hardware & Field Layer:** KEYENCE photoelectric sensor (`PZ-G51PR` / `PZ-G51T`), Omron `MY2N` 24VDC relay with Mean Well `LRS-35-24` power supply for electrical isolation, Advantech `WISE-4012` IoT I/O module (`DI0` dry-contact acquisition via HTTP `GET` REST API), and MiR200 AMR (LiDAR SLAM navigation, dynamic obstacle avoidance, and station docking).
- **Edge Processing & Observability:** Node-RED edge gateway and Mosquitto MQTT broker polling `WISE-4012` at 1s intervals with **falling-edge detection (`1 → 0`)** and a **5-second cooldown lockout** to prevent duplicate dispatches, triggering missions via HTTP `POST` (`/api/v2.0.0/missions`) alongside a custom manual web-trigger UI, with full telemetry logging in **InfluxDB** and live monitoring in **Grafana**.
- **Key Outcomes:** Achieved millisecond-level sensor-to-mission edge latency, prevented duplicate triggers through edge filtering, and delivered end-to-end operational observability.

### 3. Industrial Surface Defect Detection — MVTec AD
*Computer Vision | Deep Learning | Unsupervised Learning*
- Evaluated defect classification and pixel-level segmentation on the MVTec Anomaly Detection dataset (Wood and Metal Nut categories) using IoU, Precision, Recall, and F1-score.
- **Methods:** HSV Color Space Analysis, Thresholding, Canny & Laplacian Edge Detection, Autoencoder (AE), and PaDiM (achieving ~0.405 mean IoU on Metal Nut).

### 4. Colon Cancer Detection Using Endoscope Imaging — Japan
*International Research Internship | Kyushu Institute of Technology (KIT)*
- Developed deep learning models for colon cancer detection in endoscopic images during an international research internship at Kyushu Institute of Technology (KIT), Japan.
- **Methods & Models:** **DenseNet** and **YOLOv5** for automated classification, feature extraction, and lesion detection in medical endoscopy imaging.

### 5. Harmless Official Team — Robotics & AI Collaboration
*Team Development | Engineering Collaboration*
- Collaborative robotics and AI engineering initiative with structured GitHub documentation across team members and humanoid projects.

---

## 🎓 Education & Certifications

### Kasetsart University *(Expected Graduation: 2027)*
**Bachelor of Engineering (B.Eng.) — Electrical Engineering (International Undergraduate Program)**
- **Academic Focus:** Electrical & Electronic Engineering, Robotics and Automation, Control Systems, Artificial Intelligence, Image Processing, Renewable Energy Systems

### Certifications & Continuous Learning
- **Project-Based Focus:** ROS 2 & Robot Simulation, Humanoid Robotics & Motion Imitation, Computer Vision & Deep Learning, Industrial Automation & PLC, IIoT & Industrial Communication, Python Algorithms

---

## 🔬 Currently Exploring
- Humanoid Robot Control & Motion Planning
- ROS 2 Development & Reinforcement Learning for Robotics
- AI-Based Computer Vision & Autonomous Mobile Robotics
- Smart Manufacturing, Industry 4.0 & Industrial IoT

---

## 🤝 Let's Connect
- **GitHub:** [@thanabhumk](https://github.com/thanabhumk)
- **Location:** Thailand
- **Interests:** Robotics | AI | Automation | Electrical Engineering

<p align="center">
  <i>"Engineering the connection between intelligence, machines, and the real world."</i>
</p>
