# 9. Motor and Adapter Selection

This section details the mechanical load analysis, torque translation calculations, and electrical power requirements for the 2-axis lead-screw plotter machine.

---

## 📐 Linear Drive Load Estimation

Unlike rotary applications, this system uses M8 lead screws to translate rotational motor torque into linear motion along the X and Y axes. The primary load constraint occurs on the **Y-axis gantry assembly**, which must dynamically move the entire X-axis frame and tool carriage.

### Moving Gantry Mass Breakdown
| Component Description | Mass ($kg$) |
| :--- | :---: |
| Acrylic Gantry Cross-Plate | 0.083 |
| X-Axis Drive Motor & Coupler Assembly | 0.150 |
| X-Axis Steel Lead Screw & Support Guides | 0.168 |
| Pen Tool Holder Carriage & Marker Pen | 0.050 |
| **Total Moving Mass ($m$)** | **0.451 kg** |

### Static Weight Force Calculation
The weight force ($W$) acting downward on the linear guide channels is calculated as:

$$W = m \times g$$

$$W = 0.451 \text{ kg} \times 9.81 \text{ m/s}^2 = 4.42 \text{ N}$$

---

## ⚙️ Torque Translation Calculations

To calculate the required torque to turn the lead screw, we must account for the linear axial force required to overcome friction, the screw pitch, and efficiency losses.

### 1. Axial Force ($F_{\text{axial}}$)
Assuming a sliding friction coefficient ($\mu = 0.25$) for the nylon alignment blocks sliding over the aluminum frame channels:

$$F_{\text{axial}} = \mu \times W$$

$$F_{\text{axial}} = 0.25 \times 4.42 \text{ N} = 1.105 \text{ N}$$

### 2. Screw Torque Requirement ($T$)
For a standard M8 lead screw with a travel lead ($L = 0.008 \text{ m}$ per revolution) and a mechanical thread efficiency ($\eta = 0.45$):

$$T = \frac{F_{\text{axial}} \times L}{2 \times \pi \times \eta}$$

$$T = \frac{1.105 \times 0.008}{2 \times 3.1416 \times 0.45} = 0.0031 \text{ N}\cdot\text{m}$$

### 3. Design Torque ($T_{\text{design}}$) with Factor of Safety
Applying a **Factor of Safety (FOS) of 3.0** to accommodate starting inertia, misalignment friction peaks, and voltage ripple drops:

$$T_{\text{design}} = T \times \text{FOS}$$

$$T_{\text{design}} = 0.0031 \text{ N}\cdot\text{m} \times 3.0 = 0.0093 \text{ N}\cdot\text{m}$$

Converting the metric design torque to engineering unit centimeters ($\text{kg}\cdot\text{cm}$):

$$T_{\text{design}} \approx 0.095 \text{ kg}\cdot\text{cm}$$

### Selection Verification
The chosen dual-shaft yellow DC gear motors provide a rated output torque of approximately **$0.8 \text{ kg}\cdot\text{cm}$**. Since the motor's capability ($0.8 \text{ kg}\cdot\text{cm}$) is significantly higher than the calculated minimum design requirement ($0.095 \text{ kg}\cdot\text{cm}$), the motors will smoothly actuate the axes without stalling.

### Motor Parameter Summary
| Parameter | Specifications |
| :--- | :--- |
| **Motor Type** | Geared Yellow DC Motor (Dual Shaft) |
| **Operating Voltage Range** | 3.0V – 6.0V DC |
| **Rated Output Torque** | 0.8 kg-cm |
| **Mechanical System Function** | Continuous linear driving via M8 Lead Screw |

---

## 🔌 7.2 Adapter Calculations & Selection

### Power Supply Parameters
* **Selected Unit:** DC Wall Power Adapter
* **Output Voltage ($V$):** 12 V
* **Output Current ($I$):** 2 A

### Maximum Power Output Calculation
The maximum electrical power ($P$) deliverable by the selected adapter is:

$$P = V \times I$$

$$P = 12 \text{ V} \times 2 \text{ A} = 24 \text{ W}$$

> 📌 **System Integration Note:** The 12V input rail supplies power through the electronic relay module blocks down into the breadboard system loop, staying well within the peak power thresholds of the electronics.