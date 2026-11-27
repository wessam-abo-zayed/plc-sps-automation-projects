# 🖥️ PLC–HMI Function Keys, Screen Navigation \& Operating Hours (S7-300 / KP700 Comfort)

## 📌 Overview

This project demonstrates **HMI function-key programming and operator-interface navigation** using a **Siemens S7-300 PLC (CPU 314C-2 DP)** and a **SIMATIC KP700 Comfort operator panel**, configured in **TIA Portal V17 / WinCC Comfort**.

The application focuses on the interaction between **physical HMI function keys (F1–F18)**, screen-specific and global key assignments, reusable screen templates, and dynamic navigation. It also includes a **motor operating-time measurement** implemented in the PLC and displayed through an HMI pop-up window.

> \*\*Project type:\*\* PLC / HMI training and demonstration project. The supplied material documents the engineering configuration; it does not establish that every function was validated on physical hardware.

\---

## 🎯 Project Objectives

* Configure physical function keys on a KP700 Comfort panel.
* Differentiate **local**, **template-based**, and **global** function-key assignments.
* Build consistent HMI navigation using buttons, screen numbers, and text-based search.
* Use **Permanentbereich**, **Vorlagen**, **Globales Bild**, **Pop-up-Bilder**, and **Slide-in-Bilder**.
* Link PLC variables to HMI controls and dynamic object properties.
* Calculate motor run time in the PLC and visualize the resulting values in the HMI.

\---

## ⚙️ Features

* **Hardware function keys:** Demonstration of key events such as Taste drücken and Taste loslassen.
* **Context-sensitive functions:** Local assignments in a screen, template-wide assignments, and global assignments.
* **Screen navigation:** Switching with AktiviereBild and AktiviereBildMitNummer.
* **Search-based navigation:** A VBScript reads SearchText and attempts to open a matching screen.
* **Permanent area:** A common header with a date/time display, selection list, and navigation fields.
* **Screen templates:** Reusable navigation elements through Vorlage\_1 and Vorlage\_2.
* **Dynamic object visibility:** A function key changes the Kreis\_sichtbar tag while it is held down.
* **Motor pop-up:** Motor on/off controls and an operating-time display in Pop-up-Bild\_1.
* **Pump slide-in:** A screen-side panel opened through ZeigeSlideInBild.
* **PLC run-time calculation:** Positive/negative edge detection, system-clock reading, time-difference calculation, and accumulation.

\---

## 🧱 PLC Program Structure

|Block|Language|Description|
|-|-|-|
|OB1 – Main|FUP / FBD|Main cyclic program; calls FC1|
|FC1 – FC\_Betriebsstunden|FUP / FBD|Captures motor start/stop times and calculates accumulated run time|
|DB1 – DB\_Daten\_für\_HMI|DB|Stores HMI data, timestamps, time values, a numeric array, and status variables|

### 🔹 OB1 – Main Cycle

OB1 executes the PLC program cyclically and calls FC\_Betriebsstunden (FC1).

### 🔹 FC1 – Motor Operating-Time Calculation

The motor-state signal is Ausgang\_0\_0 (%A0.0).

1. A **positive edge** (P\_TRIG) detects a transition to ON.
2. RD\_SYS\_T captures the start date/time into DB1.Anfang.
3. A **negative edge** (N\_TRIG) detects a transition to OFF.
4. RD\_SYS\_T captures the stop date/time into DB1.Zeitende.
5. T\_DIFF calculates the elapsed interval.
6. T\_ADD / ADD operations update the stored time representations (Stunde\_0 and Zeit).

The project demonstrates time measurement and accumulation; the signed 32-bit PLC TIME format has a limited range and should **not** be treated as an unrestricted long-term operating-hours counter.

### 🔹 DB1 – PLC Data Block

|Variable|Type|DB offset|Function|
|-|-|-|-|
|Zahl|Array\[1..10] of Int|0.0|Numerical HMI data|
|Anfang|Date\_And\_Time|20.0|Motor start timestamp|
|Zeitende|Date\_And\_Time|28.0|Motor stop timestamp|
|Zeit|Time|36.0|Accumulated duration value|
|Uhrzeit|Time\_Of\_Day|40.0|Time-of-day data|
|Stunde\_0|Date\_And\_Time|44.0|Date/time-based duration representation|
|Text|String\[20]|52.0|Text field (initial value: Hallo)|
|Ende|Bool|74.0|Boolean state|

\---

## 🖥️ HMI Program Structure

|Component|Description|
|-|-|
|Bild\_1|Permanent-area demonstration and general navigation|
|Bild\_2|Screen template (Vorlagen) concept|
|Bild\_3|Global-screen (Globales Bild) concept|
|Bild\_4|Screen hierarchy and access to equipment views|
|Bild\_8|Screen-number list / navigation demonstration|
|Bild\_9|Physical function-key assignments and navigation|
|Bild\_10|Function-key priority and a visibility-controlled circle|
|Motor|Motor visualization with an operating-time pop-up|
|Pumpe|Pump visualization with a slide-in panel|
|Tank|Tank visualization|
|Vorlage\_1, Vorlage\_2|Reusable HMI templates|
|Globales Bild|Global softkey event assignments|
|Permanentbereich|Header shown across multiple screens|
|Pop-up-Bild\_1|Motor control and operating-time information|
|Slide-in-Bild rechts|Slide-in display opened from the pump screen|

### 🔹 Function-Key Logic

The engineering configuration contains examples of different key assignment scopes:

* **F3:** Example of screen-local navigation to Bild\_3.
* **F5:** Global-screen assignment to Pumpe.
* **F7:** Template-based navigation to Bild\_4.
* **F15:** Global-screen assignment to Tank.
* **F16:** Global-screen navigation to Motor; Bild\_10 also contains a **local F16 assignment** that sets Kreis\_sichtbar on key press and resets it on release.

The project illustrates how the placement and assignment scope of a key function affects its behavior.

### 🔹 Motor Pop-up and Control

On the Motor screen, clicking the motor graphic calls ZeigePopupBild to open Pop-up-Bild\_1. The pop-up includes:

* Motor\_ein: HMI SetzeBit action for Ausgang\_0\_0.
* Motor\_aus: HMI RücksetzeBit action for Ausgang\_0\_0.
* Operating-time display based on DB\_Daten\_für\_HMI.Zeit.
* A separate date/time-based time representation.

**Note:** These are educational HMI control functions; an actual industrial motor requires appropriate interlocks, electrical protection, and a separately designed safety concept.

### 🔹 Search-Based Screen Navigation

The VBFunktion\_1 VBScript reads the internal SearchText variable, removes leading/trailing whitespace, and performs a case-insensitive substring comparison. Its documented screen targets include Motor, Pumpe, and Tank.

**Configuration note:** The script also references Bilder\_1 and Bilder\_2, whereas the documented configured screens are named Bild\_1 and Bild\_2. Verify and align these names before relying on those search entries.

\---

## 📊 Selected Signal Overview

|Tag|Address / Scope|Type|Purpose|
|-|-|-|-|
|Ausgang\_0\_0|%A0.0|Bool|Motor state / monitored output|
|Eingang\_0\_0|%E0.0|Bool|PLC input|
|HM\_P\_TRIG|%M90.0|Bool|Positive-edge memory|
|HM\_N\_TRIG|%M90.1|Bool|Negative-edge memory|
|HM\_lesen|%M90.2|Bool|Edge-related marker|
|DB\_Daten\_für\_HMI.Zeit|%DB1.DBD36|Time|Operating-time value|
|DB\_Daten\_für\_HMI.Stunde\_0|DB1, offset 44.0|Date\_And\_Time|Alternative time display|
|Bildnummer|Internal HMI tag|Int|Screen number selection|
|Kreis\_sichtbar|Internal HMI tag|Bool|Visibility of a circle|
|SearchText|Internal HMI tag|WString|VBScript screen search|

\---

## 💡 Functional Workflow

1. Start the KP700 Comfort runtime (configured start screen: Bild\_1).
2. Navigate using the permanent-area controls or the hardware function keys.
3. Open the **Motor**, **Pumpe**, or **Tank** visualization through the available navigation methods.
4. In the **Motor** screen, open the pop-up and operate the example motor output using the HMI buttons.
5. When the monitored output turns ON, FC1 stores the start timestamp; when it turns OFF, it determines the elapsed interval.
6. Observe the time values in Pop-up-Bild\_1.
7. In the **Pumpe** screen, open the configured slide-in display.
8. Test local versus global function-key assignment on the function-key demonstration screens.

\---

## 🧰 Skills Demonstrated

* Siemens **S7-300** engineering in **TIA Portal V17**
* **WinCC Comfort / KP700 Comfort** HMI configuration
* Local, global, and template-based **function-key programming**
* HMI screen navigation, pop-ups, slide-in screens, and reusable templates
* HMI tag binding and object-property dynamization
* **VBScript** for operator-driven screen selection
* PLC programming in **FUP (FBD)**, edge detection, and date/time operations
* **MPI** communication between PLC and HMI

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



