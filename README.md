# 📐 Shot Distance Calculator

This interactive HTML tool calculates precise camera-to-subject distances based on shot type, framing percentage, and altitude. It accounts for compositional space (negative space) around your subject and supports multiple drones with different field-of-view specifications.

---

## 🎯 How It Works

### 1. Input Subject & Shooting Parameters

Enter your subject's physical dimensions, set the point of interest (POI) altitude, choose your drone and camera orientation, and define minimum safe distance constraints.

![Calculator Screenshot 1](images/sc1.png)

The input panel collects subject dimensions, POI altitude, drone selection, and camera orientation for accurate distance calculations.

---

### 2. Define Shot Type Framing

Adjust the percentage of the frame each shot type should occupy — from XLS (10% subject fill) to CU (95% subject fill). The calculator automatically determines the total frame area needed to achieve proper cinematic composition.

![Calculator Screenshot 2](images/sc2.png)

Each shot type's framing percentage determines how much of the frame the subject fills, with the remaining space serving as compositional negative space.

---

### 3. View Calculated Distances Across Altitudes

The tool displays horizontal and 3D distances for every shot type across four altitude scenarios: Low Angle, Level with POI, High Angle, and Aerial View. Each card shows framing details, camera angle, and safety status.

![Calculator Screenshot 3](images/sc3.png)

Results show precise distances for each shot type, with altitude variations and safety indicators to help plan your drone mission.

---

## 📊 Key Outputs

For each drone and altitude scenario, the calculator provides:

| Output | Description |
|--------|-------------|
| **Horizontal Distance** | Ground-level distance from drone to subject |
| **3D Distance** | Actual straight-line distance accounting for altitude difference |
| **Camera Angle** | Tilt angle required to frame the subject properly |
| **Frame Coverage** | Total frame dimensions in real-world units |
| **Negative Space** | Percentage of frame reserved for composition |
| **Safety Status** | Alerts for distances below minimum or beyond transmission range |

---

## 🎬 Shot Type Reference

| Shot Type | Abbrev. | Subject Fill | Use Case |
|-----------|---------|-------------|----------|
| Extreme Long Shot | XLS | ~10% | Establishing wide context |
| Long Shot | LS | ~25% | Full subject with environment |
| Medium Shot | MS | ~50% | Subject with some surroundings |
| Medium Close-Up | MCU | ~75% | Subject detail emphasis |
| Close-Up | CU | ~95% | Tight detail / feature focus |

---

## 🚁 Supported Drones

The calculator supports multiple drone profiles, each with their own sensor size and field-of-view specifications. Select your drone model from the input panel to ensure accurate distance calculations tailored to your equipment.

---

## 🔧 Usage Notes

- Open `Shot_Distance_Calculator.html` directly in any modern browser — no installation required.
- All calculations update in real time as you adjust input parameters.
- Safety status indicators turn red when a calculated distance falls below your defined minimum safe distance or exceeds the drone's transmission range.
- Use the camera orientation toggle (landscape/portrait) to match your actual shooting configuration.
