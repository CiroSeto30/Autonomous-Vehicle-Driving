# 🚗 AutoDriveX – Autonomous Driving Agent in CARLA

**AutoDriveX** is my personal journey into building an intelligent **autonomous driving agent** in simulation.  
The system navigates complex urban scenarios inside [CARLA](https://carla.org/), handling traffic rules, pedestrians, intersections, and unpredictable events — aiming to push closer to safe and human-like driving.

---

## ✨ Features

- 🛣️ **Scenario Handling** – lane merging, lane changing, intersections, roundabouts  
- 🚦 **Traffic Rules** – respects traffic lights, stop signs, and speed limits  
- 🚑 **Emergency Vehicle Awareness** – yields when ambulances or police cars approach  
- 🚶 **Pedestrian Safety** – detects and avoids pedestrians and cyclists  
- 🚗 **Car Interaction** – collision avoidance, car-following, and tailgating management  
- 🤖 **Adaptive Driving Styles** – behaviors from cautious to aggressive, depending on context  

---

## 🧩 System Architecture

- **Behavior Agent** – decision-making and route planning  
- **Perception Layer** – traffic light detection, vehicle & pedestrian awareness  
- **Control Module** – longitudinal (PID) and lateral controllers  
- **Infraction Monitor** – detects and penalizes unsafe actions  
- **Result Logger** – exports metrics, infractions, and driving scores  

---

## 📊 Evaluation Metrics

The agent is scored on:
- **Driving Score** – global metric combining route completion and penalties  
- **Route Completion** – percentage of distance successfully driven  
- **Infraction Penalty** – reduced score when committing errors such as:  
  - Collisions (pedestrians, vehicles, objects)  
  - Running red lights or stop signs  
  - Failure to yield to emergency vehicles  
  - Getting stuck or timing out  

---

## 🚀 Quick Start

Clone the repo:
```bash
git clone https://github.com/your-username/autodrivex.git
cd autodrivex
Install dependencies:

bash
Copia codice
pip install -r requirements.txt
Launch CARLA simulator, then run:

bash
Copia codice
python run_agent.py --scenario town03 --behavior cautious
