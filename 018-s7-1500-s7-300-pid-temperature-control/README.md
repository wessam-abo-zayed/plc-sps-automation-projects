# 🌡️ Temperaturregelung mit PID-Regler – Siemens S7-1500 & S7-300

### TIA Portal V17 | PID Classic Control (`CONT_C`) | OB32 | Regleroptimierung

## 📌 Projektübersicht

Dieses Projekt behandelt die **Temperaturregelung mithilfe eines kontinuierlichen PID-Reglers** in Siemens-SPS-Systemen. Im TIA-Portal-Projekt `05_Temperatur_1500_300` sind eine **S7-1500 (CPU 1516F-3 PN/DP)** und eine **S7-300 (CPU 314C-2 DP)** projektiert.

Im Mittelpunkt stehen der Siemens-Reglerbaustein **`CONT_C` (PID Classic Control)**, die zyklische Reglerbearbeitung, die Verarbeitung von Prozesswerten und die grafische Auswertung des Regelverhaltens. Das mitgelieferte Trendbild zeigt Sollwert, Istwert und Stellgröße sowie die eingestellten Reglerparameter.

> **Technischer Hinweis:** Das Projekt verwendet die klassische `CONT_C`-Regelung. Sie ist **nicht mit dem Technologieobjekt `PID_Compact` gleichzusetzen**. Die Projektdateien und die Abbildung dokumentieren die Konfiguration; ein vollständiger realer Anlagen- oder Abnahmetest ist damit nicht nachgewiesen.

---

## 🎯 Projektziele

- Grundlagen eines geschlossenen Temperaturregelkreises anwenden.
- Den klassischen PID-Regler `CONT_C` in TIA Portal einsetzen.
- Die Bearbeitung des Reglers in einem zyklischen Interrupt-OB nachvollziehen.
- Sollwert (`SP_INT`), Istwert (`PV`) und Stellgröße (`LMN`) unterscheiden und auswerten.
- Den Einfluss von P-, I- und D-Anteilen auf das Regelverhalten untersuchen.
- Signale für die Verarbeitung von Analogwerten skalieren bzw. rückskalieren.
- Regelverläufe grafisch beobachten und Parameter für die Regleroptimierung anpassen.

---

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| Engineering-System | Siemens Totally Integrated Automation Portal (TIA Portal) V17 |
| Station `PLC_1500` | SIMATIC S7-1500, CPU 1516F-3 PN/DP |
| Station `PLC_300` | SIMATIC S7-300, CPU 314C-2 DP |
| S7-1500 Analogbaugruppen | `AI 8xU/I/RTD/TC ST` und `AQ 4xU/I ST` (im Projekt enthalten) |
| S7-300 Kommunikation | CP 342-5 und CP 343-1 (im Hardwareprojekt enthalten) |
| Regler | `CONT_C` (Siemens PID Classic Control) |
| Zyklischer Organisationsbaustein | `CYC_INT2` / `OB32` |
| Visualisierung | PID-Regler-/Trendansicht mit `SP_INT`, `PV` und `LMN` |

**Abgrenzung:** Die beiden SPS-Stationen sind im Projekt vorhanden. Ein konkreter Datenaustausch **zwischen** S7-1500 und S7-300 wird durch die vorliegenden Unterlagen jedoch nicht belegt und deshalb hier nicht als implementierte Funktion aufgeführt.

---

## 🧱 SPS-Programmstruktur

| Baustein / Objekt | Aufgabe |
|---|---|
| `Main` / `OB1` | Zyklische Programmbearbeitung im SPS-Hauptprogramm |
| `CYC_INT2` / `OB32` | Zyklischer Interrupt für zeitbezogene Programmbearbeitung; im Projekt für die SPS-Stationen enthalten |
| `CONT_C` | Kontinuierlicher PID-Regler aus PID Classic Control |
| `CONT_C_1500` | Im S7-1500-Projekt vorhandene Reglerinstanz/-projektierung |
| `CONT_C_DB` | Datenbaustein für Reglerparameter und -zustände |
| `SCALE` / `SCALE_CLASSIC` | Skalierung von Rohwerten in technische Werte |
| `UNSCALE` / `UNSCALE_CLASSIC` | Rückskalierung technischer Werte in Rohwerte |
| `Var_Temperatur` | Im S7-1500-Projekt enthaltene Variablentabelle |

Die Bezeichnungen stammen aus den im Archiv enthaltenen Projektdateien. Die exakte Verschaltung und Parametrierung einzelner Netzwerke sollte beim Öffnen in TIA Portal V17 geprüft werden.

---

## 🔁 Funktionsprinzip der PID-Regelung

Ein geschlossener Regelkreis vergleicht den vorgegebenen **Sollwert** mit dem gemessenen **Istwert**. Aus der Regelabweichung bestimmt der PID-Regler eine **Stellgröße**, die auf die zu regelnde Strecke wirkt.

```text
      Sollwert (SP_INT)
              │
              ▼
      ┌────────────────┐
      │ PID-Regler     │◄──────────────┐
      │ CONT_C         │               │
      └───────┬────────┘               │
              │ Stellgröße (LMN)       │
              ▼                        │
      ┌────────────────┐               │
      │ Regelstrecke   │               │
      │ (Temperatur)   │               │
      └───────┬────────┘               │
              │ Istwert (PV)           │
              └────────────────────────┘
```

### Bedeutung der Regleranteile

| Anteil | Bedeutung | Einfluss |
|---|---|---|
| **P** | Proportionalanteil | Reagiert unmittelbar auf die Regelabweichung |
| **I** | Integralanteil | Baut eine bleibende Regelabweichung über die Zeit ab |
| **D** | Differentialanteil | Berücksichtigt die Änderungsrate der Regelabweichung bzw. des Messsignals, abhängig von der Reglerstruktur |

Die konkrete Wirkung hängt von der Parametrierung und den Eigenschaften der Regelstrecke ab.

---

## 📊 Signalübersicht

| Signal | Datentyp / Darstellung | Funktion |
|---|---|---|
| `SP_INT` | REAL | Interner Sollwert des PID-Reglers |
| `PV` | Trendanzeige | Dargestellter Istwert der Regelgröße |
| `LMN` | REAL / Trendanzeige | Stellgröße des Reglers |
| `PV_IN` | REAL | Eingang für einen bereits skalierten Istwert |
| `PV_PER` | Peripherie-Eingang | Alternativer peripherer Istwerteingang des `CONT_C` |
| `LMN_PER` | Peripherie-Ausgang | Rückskalierte Stellgröße für einen Peripherieausgang |
| `MAN_ON` | BOOL | Umschaltung zur Handbetriebsart am Reglerbaustein |
| `COM_RST` | BOOL | Initialisierung/Reset des Reglerbausteins |

**Hinweis:** `SP_INT`, `PV` und `LMN` sind im Screenshot sichtbar. Die weiteren Bezeichnungen gehören zur im Projekt vorhandenen `CONT_C`-Bausteinschnittstelle; ihre aktive Nutzung in jeder Verschaltung ist aus dem Screenshot allein nicht ersichtlich.

---

## 🧪 Regleroptimierung und Trendaufzeichnung

![PID-Regelverlauf in der Siemens-Regleroptimierung](docs/images/pid-regelverlauf.png)

*Abbildung: Originalaufnahme der PID-Regleroberfläche vom 20.08.2026 mit Sollwert, Istwert und Stellgröße.*

### Auf der Aufnahme eingestellte Parameter

| Parameter | Angezeigter Wert |
|---|---:|
| P-Verstärkung | `2,0` |
| I-Zeit | `20,000 s` |
| D-Zeit | `10,000 s` |
| Verzögerungszeit | `2,000 s` |

### Interpretation der Trendkurven

- **Schwarz – `SP_INT`:** Sollwert; nach der Anfangsphase nahezu konstant bei etwa 22 auf der dargestellten Skala.
- **Grün – `PV`:** Istwert; zunächst deutlicher Anstieg und anschließend kleinere, wiederkehrende Schwankungen um den Sollwertbereich.
- **Rot – `LMN`:** Stellgröße; nach einer hohen Ansteuerung zu Beginn erscheinen wiederkehrende Stellimpulse.

Die dargestellte Beobachtungsdauer beträgt etwa **16 Minuten**. Der Verlauf eignet sich zur Diskussion von Einschwingverhalten, verbleibenden Schwingungen und Parametereinflüssen. **Eine quantitative Bewertung von Regelgüte oder Stabilitätsreserven ist ohne weitere Mess- und Streckendaten nicht möglich.** Die Abbildung weist keine eindeutig belegte physikalische Temperatureinheit aus; deshalb werden die Kurvenwerte nicht pauschal als °C angegeben.

---

## 🧠 Ablauf und Arbeitsschritte

1. SPS-Hardware in TIA Portal V17 projektieren.
2. Prozesssignale und ggf. Analogwertskalierung vorbereiten.
3. `CONT_C` mit seinen Eingangs-, Ausgangs- und Parameterdaten verwenden.
4. Eine geeignete zyklische Reglerbearbeitung über `CYC_INT2` (`OB32`) berücksichtigen.
5. Sollwert, Istwert und Stellgröße in der Regleroberfläche beobachten.
6. P-, I- und D-Parameter anpassen und das Regelverhalten anhand der Trendkurve beurteilen.

Dieser Ablauf beschreibt den technischen Projektzusammenhang und die Auswertung. Er ist **kein Nachweis**, dass jeder Schritt in einem vollständigen Hardware-Funktionstest erfolgreich durchgeführt wurde.

---

## 📚 Lernergebnisse

Das Projekt veranschaulicht insbesondere:

- Klassische PID-Regelung mit Siemens `CONT_C`
- Zyklische Reglerbearbeitung in `OB32`
- Verwendung von Instanzdatenbausteinen
- Skalierung und Rückskalierung von Analogwerten
- Interpretation von Prozesswert, Sollwert und Stellgröße
- Grundlagen der Reglerparametrierung und Trendanalyse
- Arbeit mit S7-1500 und S7-300 in TIA Portal V17

---

## 👨‍💻 Autor

<div align="center">

### **Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Lern- und Demonstrationsprojekt zur industriellen Temperaturregelung mit Siemens SPS. Vor einem Einsatz in produktiven Anlagen sind Steuerung, Sicherheitsfunktionen, Parameter und Prozesssignale gesondert zu prüfen.*
