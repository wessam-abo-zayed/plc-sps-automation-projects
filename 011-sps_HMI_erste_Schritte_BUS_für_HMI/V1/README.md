# 🖥️ PLC–HMI Visualization \& Operator Interface (S7-300 / TP700 Comfort)

## 📌 Overview

This project demonstrates **PLC–HMI communication and basic operator interface design** using a **Siemens SIMATIC S7-300 PLC (CPU 314C-2 DP)** and a **SIMATIC TP700 Comfort HMI panel**, configured in **TIA Portal V17**.

The project focuses on connecting PLC variables to HMI controls and indicators, displaying different data types, using dynamic graphics, and navigating between HMI screens. The configured PLC–HMI connection uses the **MPI bus**.

\---

## ⚙️ Features

* PLC–HMI communication using **MPI (187.5 kbit/s)**
* Two HMI screens: **Startbild** and **Bild\_1**
* Digital output control and digital input status indication
* Numeric input/output fields for **INT, WORD, and REAL** values
* **Decimal and hexadecimal** representation of a PLC word
* **String** display and editing through an HMI I/O field
* **Slider control (Schieberegler)** connected to a PLC data block value
* Dynamic **object movement** and **color changes** based on PLC variables
* **Symbolic I/O field** linked to a text list
* **Graphical I/O field** linked to a graphics list
* Screen navigation buttons and a permanent **date/time** display

\---

## 🧱 PLC Program Structure

### 🔹 OB1 – Main Cycle (FUP)

* Runs cyclically on the S7-300 PLC.
* Demonstrates logical selection between a physical input and an internal HMI-related marker.
* Uses HMI\_Bedienung, HMI\_Eingang, Eingang\_0\_0, and Merker\_0\_0 in the control logic.

### 🔹 DB1 – DB\_Daten\_für\_HMI

Stores data used by the HMI demonstration.

|Variable|Data type|Description|
|-|-|-|
|Zahl\[1..10]|ARRAY of INT|Numeric values for HMI examples|
|Zahl\[2]|INT|Slider value and movement-related visualization|
|Zahl\[6]|INT|Numeric input and output fields|
|Zahl\[7]|INT|Symbolic I/O field with text list|
|Zahl\[8]|INT|Graphical I/O field with graphics list|
|Text|STRING\[20]|String input/output example|
|Ende|BOOL|Boolean variable in the data block|

### 🔹 HMI\_1 – TP700 Comfort

* **Startbild** – Digital signals, slider, dynamic graphics, numeric I/O, and different number formats.
* **Bild\_1** – Numeric and string I/O, symbolic text selection, and graphical selection.
* **Permanentbereich** – Common header area with the date and time.

\---

## 💡 Function Description

### 1\. Digital Signals

The main screen visualizes the state of a PLC input and output using switches and indicator circles.

* **%A0.0** – Digital output represented on the HMI.
* **%E0.0** – Physical digital input shown as a status signal. A physical input cannot be changed simply by writing to its HMI display.
* **%M10.1** – Marker used by the OB1 logic to select the input source.

### 2\. Slider and Dynamic Visualization

The Schieberegler operates with an **INT value from 0 to 1000** linked to DB\_Daten\_für\_HMI.Zahl\[2].

The value is used to demonstrate variable-dependent HMI animations, including horizontal movement of a circle. Additional screen elements illustrate other movement options.

### 3\. Numeric and String I/O

The HMI demonstrates numeric input and output, including **decimal and hexadecimal views of %MW20**, as well as a **REAL value (%MD40)** and a string from DB1.

The REAL-value field also demonstrates range-dependent color formatting.

### 4\. Symbolic and Graphical I/O

* The **symbolic I/O field** maps integer values or ranges to descriptions through a **text list**.
* The **graphical I/O field** maps integer values to images through a **graphics list**.

### 5\. Screen Navigation

Buttons allow navigation between Startbild and Bild\_1 while a shared permanent area displays the date and time.

\---

## 📊 PLC Signal Overview

|PLC tag|Address|Type|Purpose|
|-|-|-|-|
|Ausgang\_0\_0|%A0.0|BOOL|Digital output|
|Eingang\_0\_0|%E0.0|BOOL|Digital input|
|Merker\_0\_0|%M0.0|BOOL|Internal marker|
|HMI\_Eingang|%M10.0|BOOL|Selected input signal in OB1|
|HMI\_Bedienung|%M10.1|BOOL|HMI operation selection marker|
|M\_Word|%MW20|WORD|Decimal/hexadecimal I/O demonstration|
|Realzahl|%MD40|REAL|REAL-value I/O and color formatting|

\---

## 🧠 Logic Summary

1. The S7-300 executes the PLC logic cyclically in **OB1**.
2. The HMI exchanges variable values with the PLC over **MPI**.
3. Digital indicators display the PLC signal states.
4. Slider and I/O fields are used to enter, modify, or display connected values.
5. PLC values drive movement, colors, text selection, and image selection on the HMI.
6. Navigation buttons switch between the two configured HMI screens.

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



