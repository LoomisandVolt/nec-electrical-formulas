# nec-electrical-formulas
Quick-reference National Electrical Code (NEC) calculation formulas for voltage drop, conduit fill, motor sizing, and exam prep.

# NEC Electrical Calculation Formulas & Field Reference

Quick-reference National Electrical Code (NEC) calculation formulas for field troubleshooting, load sizing, and journeyman/master exam preparation.

Live interactive calculators and searchable NEC code articles: **[Loomis & Volt](https://www.loomisandvolt.com)**

---

## 1. Voltage Drop (NEC Chapter 9, Table 8)
* **Single-Phase:** `VD = (2 × K × I × D) / CM`
* **Three-Phase:** `VD = (1.732 × K × I × D) / CM`
  * `K` = Conductor resistivity constant (~12.9 Ω·cmil/ft for copper, ~21.2 Ω·cmil/ft for aluminum at 75°C)
  * `I` = Load current in amperes
  * `D` = One-way circuit length in feet
  * `CM` = Conductor circular mil area (NEC Chapter 9, Table 8)
* Interactive tool: [NEC Voltage Drop Calculator](https://www.loomisandvolt.com)

## 2. Conduit Fill (NEC Chapter 9, Table 1 & Table 4)
* **1 Conductor:** `53%` max cross-sectional area
* **2 Conductors:** `31%` max cross-sectional area
* **3 or More Conductors:** `40%` max cross-sectional area
* **Nipples (≤ 24 inches):** `60%` max cross-sectional area (Chapter 9, Note 4)

## 3. Box Fill Volume (NEC 314.16)
* Each current-carrying conductor entering box: **1× volume allowance** (Table 314.16(B))
* All equipment grounding conductors combined: **1× largest EGC volume allowance**
* Internal cable clamps (all combined): **1× largest conductor allowance**
* Each yoke/strap (switch or receptacle): **2× largest conductor allowance**

## 4. Three-Phase Power & Motor Sizing (NEC Article 430)
* **Three-Phase kVA:** `kVA = (V × I × 1.732) / 1000`
* **Continuous Load Conductor Sizing (NEC 210.19 / 215.2):** `125% of continuous load + 100% of noncontinuous load`
* **Motor Branch-Circuit Conductors (NEC 430.22):** `125% × Motor Full-Load Current (FLC)` from Tables 430.247–430.250

---

## Additional NEC Tools & Exam Drills
* **19 Interactive Calculators & 2,390+ NEC Wiki Entries:** [https://www.loomisandvolt.com](https://www.loomisandvolt.com)
* **Journeyman & Master Exam Prep Hub:** [https://www.loomisandvolt.com/exam-prep](https://www.loomisandvolt.com/exam-prep)
