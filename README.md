# **Vertical-Shaft Multi-Sensor Bearing Run-to-Failure Dataset**

Official dataset portal for the manuscript:

> **When and What to Fuse: Stage-Decoupled Adaptive Gated Fusion for Multi-Sensor Bearing Remaining Useful Life Prediction**\
>
> &#x20; Hai Huang, Gaoping Xu\*, Kaiqi Wang, Yujie Chen, Yize Sun\
>
> &#x20; *College of Mechanical Engineering, Donghua University, Shanghai 201620, China*

---

## **Release Status**

- &#x20;Dataset specifications, sensor channel definitions, and experimental protocol documentation
- &#x20;Full raw waveform archives and aligned multi-sensor feature tables (**scheduled for full public release upon manuscript publication**)

---

## **1. Test Rig & Sensor Channels**

The dataset was acquired on a vertical-shaft bearing run-to-failure test rig equipped with a drive motor (fixed at **3,000 rpm**), a two-stage planetary gearbox (total transmission ratio **27.4**, spindle speed **\~110 rpm**), a vertical spindle, and coupled radial loading on **ER16K** test bearings.

| Channel           | Physical Quantity                       | Sensor / Source                   | Sampling Specification                                                |
| ----------------- | --------------------------------------- | --------------------------------- | --------------------------------------------------------------------- |
| `Vib_H`, `Vib_V`  | Horizontal & vertical housing vibration | Accelerometers on bearing housing | **25.6 kHz**, 524,288 points (20.48 s) per record; \~322.5 s interval |
| `Temp` (`T`)      | Bearing housing temperature             | Thermocouple on bearing housing   | Median interval **1 s**                                               |
| `Torque` (`\tau`) | Spindle input torque                    | Inline spindle torque sensor      | Median interval **1 s**                                               |
| `Current` (`I`)   | Drive motor current                     | Drive controller / PLC            | Median interval **1 s**                                               |
| `Voltage` (`U`)   | Drive supply voltage                    | Drive controller / PLC            | Median interval **1 s**                                               |

**Failure termination criterion:** Vibration acceleration RMS exceeds **3×** its initial steady-state baseline value.

---

## **2. Run-to-Failure Trajectory Specifications**

Five full-lifecycle trajectories (\~425 h cumulative operating duration) across three radial load conditions:

| Condition     | Radial Load | Bearing ID | Number of Records | Actual Lifetime |
| ------------- | ----------- | ---------- | ----------------- | --------------- |
| Condition I   | 12 kN       | `B1_1`     | 1,850             | 165 h 40 min    |
| Condition II  | 14 kN       | `B2_1`     | 660               | 59 h 02 min     |
| Condition II  | 14 kN       | `B2_2`     | 705               | 63 h 09 min     |
| Condition II  | 14 kN       | `B2_3`     | 873               | 78 h 08 min     |
| Condition III | 15 kN       | `B3_1`     | 658               | 58 h 52 min     |

---

## **3. Data Hosting & License**

Upon publication, the complete raw high-frequency vibration records and synchronized low-rate process streams will be archived on **Zenodo / Mendeley Data** (to accommodate multi-gigabyte raw waveform files) and linked directly in this repository under the **CC BY 4.0** license.

## **Contact**

For inquiries regarding the dataset or code, please contact the corresponding author: **Gaoping Xu** (`xgp@dhu.edu.cn`).
