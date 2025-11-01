# Control Systems Lab

MATLAB/Simulink lab projects focused on control systems, compensator design, and system analysis.

---

## 1. Lag Compensator Design

**Objective:**  
Design a lag compensator to enhance steady-state accuracy while keeping the system stable.

**Approach:**
- Started by testing a proportional controller.
- Designed a lag compensator to increase low-frequency gain.
- Compared three cases:
  - K < 30 → system too slow, high steady-state error  
  - K = 30 → balanced response  
  - K > 30 → faster response but overshoot increases

**Result:**  
The lag compensator improved steady-state accuracy without sacrificing stability.

---

## 2. System Behavior Analysis

**Objective:**  
Analyze a feedback system under different gain values and controller designs.

**Approach:**
- Tested several system configurations in Simulink.  
- Observed how gain variations affect output response.  
- Implemented compensator design to improve performance.

**Result:**  
The compensator reduced steady-state error while maintaining a stable and fast response.

---

### 🧩 Files
- `control_lab_project.slx` → Simulink model  
- `simulation_result.png` → system response screenshot  
- `README.md` → documentation file

---

### 🔧 Usage
1. Open `control_lab_project.slx` in MATLAB/Simulink  
2. Run the simulation and observe the response  
3. Modify gain values to see performance changes