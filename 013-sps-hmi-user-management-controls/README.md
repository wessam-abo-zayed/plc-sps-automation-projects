# 🛡️ PLC–HMI User Management, Access Control \& Process Monitoring (S7-300 / TP700 Comfort)

## 📌 Overview

This project demonstrates a **role-based HMI operator interface** for a **Siemens S7-300 PLC (CPU 314C-2 DP)** and a **SIMATIC TP700 Comfort** panel, configured in **TIA Portal V17 / WinCC Comfort**.

It combines **user authorization**, protected HMI controls, process-value visualization, **live and archived trends**, alarm handling, and **recipe management**. A tank-level example converts a raw analog value into a **0–300 L** engineering range.

The original TIA Portal project is named 05\_Benutzerberechtigungen\_Controls.

\---

## 🎯 Project Objectives

* Configure users, authorization groups, and access rights in the HMI.
* Restrict sensitive actions such as user administration and Runtime shutdown.
* Monitor and scale PLC process values for operator visualization.
* Display online trends, archived trends, active alarms, and alarm history.
* Create and manage beverage recipes with structured PLC data.
* Store process and alarm logs on an HMI storage card.

\---

## ⚙️ Features

* 🔐 **Role-based access control** with five user groups.
* 👤 **HMI user administration**, including login/logout and automatic logout settings.
* 💾 **Import/export of user management data** using a configured USB storage path.
* 🖥️ **Six HMI screens** with authorization-controlled screen navigation.
* 📊 **Analog scaling** from raw input values (0–27648) to tank volume (0–300 L).
* 📈 **Online trends** and **historical trend curves**.
* 🚨 **Discrete and analog alarms**, with alarm classes and archive views.
* 🧪 **Recipes for beer and juice** with named datasets.
* 🗃️ **CSV process and alarm archiving** on an SD storage card.

\---

## 🧱 PLC Program Structure

|Block|Name|Function|
|-|-|-|
|OB1|Main|Cyclic FUP program: reads analog input, scales tank level, and calls the counter.|
|FC105|SCALE|Converts raw analog input to the configured engineering-unit range.|
|DB1|DB\_Daten\_für\_HMI|Stores values, HMI text, an alarm word, and a status flag.|
|DB2|IEC\_Counter\_0\_DB|Instance data for the CTU counter.|
|DB3|DB\_Rezepte|Stores structured beer and juice recipe parameters.|
|UDT1|Typ\_Saft|Defines juice ingredients and mixing time.|
|UDT2|Typ\_Bier|Defines beer ingredients, fermentation time, and a valve flag.|

### 🔹 Analog Signal Processing

OB1 reads %EW752 (the analog input Messwert) and copies the raw value to DB1.Zahl\[1]. The SCALE block converts the **unipolar** raw range **0–27648** to **0.0–300.0 L** and stores the result in %MD40 (Realzahl).

text
Analog input %EW752
        │
        ├── MOVE ──> DB1.Zahl\[1]  (raw INT)
        │
        └── SCALE (LO\_LIM=0.0, HI\_LIM=300.0, BIPOLAR=FALSE)
                    └──> %MD40 / Realzahl (REAL, liters)


An IEC CTU counter is also configured in OB1 with a preset value of **250**. Its current value is mapped to %MW24 (Zählwert), and the threshold flag is mapped to %M4.0 (Grenzwert erreicht).

\---

## 🖥️ HMI Screen Structure

|Screen|Function|
|-|-|
|Bild\_1|**Benutzerverwaltung** – user administration and configuration import/export.|
|Bild\_2|**Kurve\_online** – online visualization of process values.|
|Bild\_3|**Kurve\_archiv** – trend display based on archived process values.|
|Bild\_4|**Meldung\_online** – current alarm and event display.|
|Bild\_5|**Meldung\_archiv** – archived alarm/event history.|
|Bild\_6|**Rezepte** – recipe selection, editing, and transfer controls.|

The HMI uses a shared **Permanentbereich** (permanent area) with screen selection, a process-value display, Runtime exit, and logout elements.

\---

## 🔐 HMI User Roles \& Permissions

The project defines five user groups with different permissions:

|Group|User administration|Monitor|Operate|Change values|Navigate screens|Exit Runtime|
|-|:-:|:-:|:-:|:-:|:-:|:-:|
|Administratorengruppe|✅|✅|✅|✅|✅|✅|
|Techniker|—|✅|✅|✅|✅|✅|
|Vorarbeiter|✅|✅|✅|✅|✅|—|
|Bediener|—|✅|✅|✅|✅|—|
|Gast|—|—|—|—|✅|—|

The Techniker group also has an additional project-defined test permission named Irgendwas. Permissions are assigned to relevant HMI controls, such as the user import/export buttons and **Runtime exit** button.

> "Note:" This is a training/demo configuration. HMI authorization is "not" a replacement for machine safety functions or PLC access protection. Do not publish actual operator passwords or deploy the demonstrated configuration unchanged in production.

\---

## 🚨 Alarm Monitoring

### Discrete Alarms (Bitmeldungen)

|Alarm|Trigger|Example display message|
|-|-|-|
|Überdruck|%M27.0|Ventil öffnen|
|Druck\_zu\_gering|%M27.1|Druck im Behälter\_1 auffüllen|
|Pause|%M27.2|Gleich dürfen Sie in die Pause gehen|
|Warnung\_1|%DB1.DBX43.3|Es steht eine Warnung an|

### Analog Alarms (Analogmeldungen)

|Alarm|Process variable|Configured limit|
|-|-|-|
|Fast\_leer|Realzahl|Below **10**|
|Überlauf|Realzahl|Above **290**|
|Zähler|Zählwert|Above **150**|

Alarm classes include Errors, Warnings, Fehler, and Hinweis. The HMI provides both current alarm visualization and archive-based alarm history.

\---

## 🧪 Recipe Management

DB\_Rezepte \[DB3] contains two structured recipe data types:

|Recipe|PLC structure|Parameters|Configured HMI datasets|
|-|-|-|-|
|Juice (Saft)|Typ\_Saft|Wassser, Konzentrat, Zucker, Aroma, Rührzeit|Apfelsaft, Orangensaft, Kirsch/Banane|
|Beer (Bier)|Typ\_Bier|Wasser, Hopfen, Malz, Hefe, Gärzeit, Ventil|Pils, Weizen|

The HMI recipe screen allows operators to choose a recipe and dataset, display the assigned values, and use the configured recipe functions.

*The field spelling Wassser is retained exactly as it appears in the PLC data type.*

\---

## 💾 Data Archiving

The project configures process logs and alarm archives as **CSV files** under \\Storage Card SD\\Logs.

|Logged item|Source|Acquisition|
|-|-|-|
|Pew\_Real|Realzahl|Cyclic, every **1 s**|
|Zähler|Zählwert|Cyclic, every **2 s**|
|Sensor|Eingang\_0\_0|On value change|

The configured alarm archives are Meldearchiv\_1 and Meldearchiv\_2.

\---

## 🔌 Hardware \& Communication

|Component|Configuration|
|-|-|
|PLC|Siemens S7-300 **CPU 314C-2 DP**, firmware V3.3|
|HMI|Siemens **SIMATIC TP700 Comfort**|
|Engineering software|**TIA Portal V17** / WinCC Comfort|
|Communication|**MPI** (HMI\_zu\_PLC, SIMATIC S7 300/400 driver)|
|HMI address|**1**|
|PLC address|**2**|
|MPI data rate|**187.5 kbit/s**|
|Other configured modules|Digital I/O, analog I/O, CP 342-5, CP 343-1|

**Important:** CP 342-5 and CP 343-1 appear in the PLC hardware configuration, but the documented **HMI-to-PLC connection uses MPI**, not PROFINET.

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



