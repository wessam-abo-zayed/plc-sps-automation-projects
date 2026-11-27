# 🖥️ PLC–HMI Visualization \& Operator Interface – Version 2 (S7-300 / TP700 Comfort)

## 📌 Overview

This project demonstrates **PLC–HMI communication, operator control, and dynamic visualization** using a **Siemens SIMATIC S7-300 PLC (CPU 314C-2 DP)** and a **SIMATIC TP700 Comfort HMI panel**, configured in **TIA Portal V17 / WinCC**.

**Version 2** extends the original HMI demonstration with **event-driven buttons, Set/Reset and toggle operations, PLC self-holding (SR) logic, additional visualization instruments, internal HMI tags, and linear scaling**.

The configured PLC–HMI connection uses **MPI at 187.5 kbit/s**.

\---

## 🎯 Project Objective

* Develop a multi-screen operator interface for a Siemens S7-300 PLC.
* Connect HMI elements to PLC inputs, outputs, markers, and data blocks.
* Demonstrate differences between **PLC tags** and **internal HMI tags**.
* Configure event-driven commands for buttons and touchscreen controls.
* Visualize numeric values, bit states, text lists, graphics, and animated objects.
* Implement and operate **SR self-holding logic** from the HMI.

\---

## ⚙️ Features

* **MPI communication** between S7-300 and TP700 Comfort.
* **Four HMI screens:** Startbild, Bild\\\_1, Bild\\\_2, and Bild\\\_3.
* Digital input/output visualization and operator controls.
* Decimal, WORD, REAL, and string input/output examples.
* Decimal and hexadecimal display of the same PLC WORD.
* Dynamic object movement, color changes, and conditional visibility.
* Symbolic I/O fields using **text lists** and graphical I/O fields using **graphics lists**.
* **Bar graph (Balken)**, **slider (Schieberegler)**, and **analog gauge (Zeigerinstrument)** examples.
* Event-controlled functions: **SetzeBit**, **RücksetzeBit**, and **InvertiereBit**.
* Momentary **NO/NC-style push buttons** with separate press and release events.
* **SR latching (self-holding)** logic in PLC OB1.
* Internal HMI tags with limit-value configuration.
* Linear scaling of a PLC value **0–1000** to HMI value **0–200**.
* HMI system actions: stop Runtime, calibrate touchscreen, open system control panel.
* Screen navigation and shared date/time header (Permanentbereich).

\---

## 🆕 What's New in Version 2?

|Area|Version 1|Version 2|
|-|-|-|
|HMI screens|Startbild, Bild\\\_1|Adds Bild\\\_2 and Bild\\\_3|
|PLC logic|Input/HMI selection in OB1|Adds **SR self-holding** network|
|Operator commands|Basic HMI control|Adds Set, Reset, Toggle, NO and NC button events|
|Visualization|Numeric fields, slider, moving objects, text/graphics lists|Adds bar and analog gauge examples|
|HMI tags|PLC-linked tags|Adds internal HMI variables and scaling example|
|System actions|Screen navigation|Adds Runtime, calibration, and control-panel actions|

\---

## 🧱 PLC Program Structure

### 🔹 OB1 – Main Cycle (FUP / Function Block Diagram)

**Network 1 – Operator input selection**

* Evaluates HMI\\\_Bedienung, Eingang\\\_0\\\_0, and Merker\\\_0\\\_0.
* Writes the selected result to HMI\\\_Eingang.
* Demonstrates selection between the physical input path and an HMI-related marker.

**Network 2 – SR self-holding (new in V2)**

* Uses an **SR (Set/Reset) element** to control Ausgang\\\_0\\\_3 (%A0.3).
* M\\\_Ein\\\_NO (%M2.0) is connected to the **Set** input.
* M\\\_Aus\\\_NC (%M2.1) is connected to the **Reset** input.
* HMI buttons write to the markers via **press/release events**.

### 🔹 DB1 – DB\\\_Daten\\\_für\\\_HMI

Stores the sample data used by HMI fields, sliders, and dynamic graphics.

|Variable|Data type|Function|
|-|-|-|
|Zahl\\\[1..10]|ARRAY\\\[1..10] OF INT|Numeric HMI demonstration values|
|Zahl\\\[2]|INT|Slider-related visualization and movement|
|Zahl\\\[3]|INT|PLC value also referenced by the scaling example|
|Zahl\\\[4], Zahl\\\[5]|INT|Additional motion-related visualization values|
|Zahl\\\[6]|INT|Numeric HMI input/output field|
|Zahl\\\[7]|INT|Symbolic I/O using a text list|
|Zahl\\\[8]|INT|Graphical I/O using a graphics list|
|Text|STRING\\\[20]|String input/output example|
|Ende|BOOL|Boolean data-block variable|

\---

## 🖥️ HMI Screen Description

### 1\. Startbild – Main Operator Screen

* Digital input and output visualization.
* Input and output fields for numeric values.
* Decimal and hexadecimal display of %MW20.
* Slider-based value setting and animated object movement.
* Dynamic color display.
* Navigation buttons to the three additional screens.

!\[HMI V2 – Main screen](docs/images/hmi-startbild-v2.png)

### 2\. Bild\\\_1 – I/O Fields and Visualization Instruments

* Numeric and string input/output examples.
* Range-dependent color formatting for a REAL value.
* Symbolic text selection via a text list.
* Graphic selection via a graphics list.
* Bar graph, slider, and analog gauge demonstrations.

!\[HMI V2 – I/O fields](docs/images/hmi-io-fields-v2.png)

### 3\. Bild\\\_2 – Events and Push Buttons **(New in V2)**

* **Ein / Aus:** buttons trigger SetzeBit and RücksetzeBit on %A0.1.
* **Ein/Aus (Toggle):** InvertiereBit toggles %A0.2.
* **Ein\_NO:** button sets %M2.0 when pressed and resets it when released.
* **Aus\_NC:** button resets %M2.1 when pressed and sets it when released.
* Indicator elements visualize the associated bit states.
* System buttons demonstrate StoppeRuntime, KalibriereTouchscreen, and ÖffneSystemsteuerung.

!\[HMI V2 – Events and buttons](docs/images/hmi-events-v2.png)

### 4\. Bild\\\_3 – HMI Variable Properties **(New in V2)**

* Explains PLC-linked versus internal HMI variables.
* Demonstrates Intern\\\_Int with configured limit values.
* Introduces HMI tag creation and selection from PLC variables or data blocks.
* Refers to the scaled tag used on Startbild.

!\[HMI V2 – Variable properties](docs/images/hmi-variable-properties-v2.png)

\---

## 🔌 Hardware and Communication

|Component|Configuration|
|-|-|
|PLC|Siemens SIMATIC S7-300, **CPU 314C-2 DP**|
|HMI|**SIMATIC TP700 Comfort**|
|HMI screen resolution|**800 × 480**|
|Programming language|**FUP**|
|Engineering software|**TIA Portal V17 / WinCC**|
|Communication driver|**SIMATIC S7 300/400**|
|HMI–PLC connection|**MPI**|
|MPI baud rate|**187.5 kbit/s**|
|HMI address|1|
|PLC address|2|

**Note:** The hardware configuration also contains CP 342-5 (PROFIBUS) and CP 343-1 (Industrial Ethernet/PROFINET). The documented **HMI–PLC connection is MPI**; those additional communication modules are not the basis of this HMI link.

\---

## 🧠 Logic Summary

1. **OB1** executes the configured PLC logic cyclically.
2. The TP700 Comfort exchanges external HMI-tag values with the S7-300 via **MPI**.
3. **Startbild** shows PLC signals, numeric fields, and dynamic visualization.
4. **Bild\_1** demonstrates text/graphics lists and additional instrumentation.
5. **Bild\_2** uses click and press/release events to set, reset, and toggle bits.
6. The **SR element in OB1** controls %A0.3 using two HMI-operated markers.
7. **Bild\_3** demonstrates HMI variable categories, limits, and scaling.
8. Navigation buttons and a shared header make all screens accessible.

\---

## 👨‍💻 Autor

<div align="center">

### **Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

|Kontakt|Link|
|-|-|
|**E-Mail**|[abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com)|
|**LinkedIn**|[linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/)|
|**GitHub**|[github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed)|
|**Tableau Public**|[public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726)|



