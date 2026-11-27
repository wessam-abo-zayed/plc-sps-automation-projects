# 🚀 Temperaturregelung mit PI-Regler und Pulsbreitenmodulation (S7-1500 / S7-300)

## 📌 Projektübersicht

Dieses Projekt demonstriert eine **Temperaturregelung mit Siemens SIMATIC S7-1500 und S7-300** in **TIA Portal V17**. Im Mittelpunkt stehen die Verarbeitung analoger Soll- und Istwerte, ein kontinuierlicher Regler mit dem Baustein **`CONT_C (FB41)`** sowie die Umsetzung der berechneten Stellgröße in ein Pulssignal mit **`PULSEGEN (FB43)`**.

Das Projekt enthält zwei SPS-Stationen und zeigt insbesondere auf der **S7-1500** den Einsatz von **Pulsbreitenmodulation (PWM)** als Alternative zu einer kontinuierlichen analogen Stellgrößenausgabe. Die Vorgänge werden mithilfe der Regler-Trendansicht beobachtet.

> **Projektbezeichnung in TIA Portal:** `06_Temperatur_P_B_M_1500_300`  
> **GitHub-Projektnummer:** 019  
> **Schwerpunkt:** PI-Regelung, pulsierende Stellgrößenausgabe, analoge Signalverarbeitung und Trendanalyse

---

## 🎯 Projektziele

- Aufbau und Parametrierung eines kontinuierlichen Reglers mit `CONT_C`.
- Einlesen und Skalieren analoger Soll- und Istwerte mit `SCALE`.
- Berechnung einer Stellgröße (`LMN`) im Bereich von 0 bis 100 %.
- Umsetzen der Stellgröße in ein getaktetes Ausgangssignal mithilfe von `PULSEGEN`.
- Trennung von **Reglerabtastzeit (1 s)** und **Pulsgeneratorabtastzeit (50 ms)**.
- Ansteuerung und Untersuchung analoger beziehungsweise pulsierender Ausgangssignale.
- Analyse des Regelverlaufs anhand von Sollwert, Istwert und Stellgröße.

---

## 🧱 SPS-Programmstruktur

### 🔹 PLC_1500 – CPU 1516F-3 PN/DP

| Baustein | Funktion |
|---|---|
| `Main [OB1]` | Zyklische Signalverarbeitung und Skalierung der analogen Werte |
| `CYC_INT_Regler [OB32]` | Aufruf des Reglers `CONT_C` im **1-s-Takt** |
| `Cyclic interrupt [OB30]` | Aufruf des Pulsgenerators `PULSEGEN` im **50-ms-Takt** |
| `Cyclic interrupt_1 [OB31]` | Zusätzlich im Projekt vorhandener Weckalarm-OB; im PDF ohne dargestellte Netzwerke |
| `CONT_C [FB41]` | Kontinuierlicher Regler mit P-, I- und optionalem D-Anteil |
| `CONT_C_DB [DB1]` | Instanzdaten des Reglers |
| `PULSEGEN [FB43]` | Erzeugung einer pulsierenden Stellgrößenausgabe |
| `PULSEGEN_DB [DB2]` | Instanzdaten des Pulsgenerators |
| `SCALE [FC105]` | Umrechnung analoger Rohwerte in REAL-Werte |
| `UNSCALE [FC106]` | Umrechnung der REAL-Stellgröße in einen analogen Rohwert |

---

## 🔄 Funktionsprinzip

```mermaid
flowchart TD
    A[Analoger Sollwert und Istwert] --> B[SCALE FC105]
    B --> C[REAL-Werte: SP_INT und PV_IN]
    C --> D[CONT_C FB41 in OB32 / 1 s]
    D --> E[LMN: Stellwert_Real]
    E --> F[PULSEGEN FB43 in OB30 / 50 ms]
    F --> G[Digitales Pulssignal QPOS_P / A1.0]
    G --> H[Umschaltung des Ausgangswerts an AW4]
    E --> I[Alternativer analoger Pfad über UNSCALE]
```

1. Die SPS liest den **Istwert** und den **Sollwert** über Analogeingänge ein.
2. `SCALE` wandelt die Rohwerte in einen Wertebereich von **0 bis 100** um.
3. `CONT_C` verarbeitet die Regelgrößen und liefert die Stellgröße `LMN` beziehungsweise `Stellwert_Real`.
4. `PULSEGEN` verarbeitet diese Stellgröße in einem kürzeren Zeitraster und erzeugt ein binäres Pulssignal.
5. Das digitale Signal wird im gezeigten Programm zum Umschalten des Ausgabewerts verwendet.
6. In der TIA-Portal-Trendanzeige lassen sich Sollwert, Istwert und Stellgröße vergleichen.

### ⏱️ Unterschiedliche Abtastzeiten

| Parameter | Wert | Bedeutung |
|---|---|---|
| `CONT_C.CYCLE` | `T#1S` | Reglerabtastzeit |
| `PULSEGEN.CYCLE` | `T#50MS` | Aufruf-/Abtastzeit des Pulsgenerators |
| `PULSEGEN.PER_TM` | `T#1S` | Pulsperiode |
| `PULSEGEN.P_B_TM` | `T#50MS` | Mindest-Puls-/Pausenzeit |
| `PULSEGEN.RATIOFAC` | `1.0` | Faktor für die Pulsberechnung |
| `PULSEGEN.STEP3_ON` | `TRUE` | Dreipunktbetrieb im Baustein parametriert |
| `PULSEGEN.ST2BI_ON` | `FALSE` | Bipolarer Zweipunktbetrieb deaktiviert |
| `PULSEGEN.SYN_ON` | `TRUE` | Pulssynchronisierung aktiviert |

**Der Pulsgenerator wird 20-mal häufiger aufgerufen als der Regler** (`1000 ms / 50 ms = 20`). Dadurch kann innerhalb einer Reglerperiode eine feinere zeitliche Pulsansteuerung erfolgen.

### 💡 Pulsierende und analoge Stellgrößenausgabe

Im dokumentierten `OB30` der S7-1500 ist folgende Zuordnung zu sehen:

- `INV` von `PULSEGEN` erhält `Stellwert_Real` (`%MD48`).
- `QPOS_P` ist mit dem digitalen Ausgang `%A1.0` (`Tag_1`) verbunden.
- Bei aktivem `%A1.0` wird der Wert **27648** nach `%AW4` geschrieben.
- Bei inaktivem `%A1.0` wird der Wert **0** nach `%AW4` geschrieben.
- Im Regler-OB ist zusätzlich ein `UNSCALE`-Pfad für eine direkte analoge Stellwertausgabe dokumentiert.

Damit lässt sich der Unterschied zwischen einem **kontinuierlichen Stellwert** und einer **zeitlich getakteten Ausgangsansteuerung** untersuchen. Bei einer Anpassung des Programms ist darauf zu achten, dass derselbe Ausgang nicht widersprüchlich von mehreren Programmteilen beschrieben wird.

---

## 🧠 Reglerparametrierung (`CONT_C`)

| Parameter | Projektwert | Bedeutung |
|---|---|---|
| `GAIN` | `2.0` | Proportionalverstärkung |
| `TI` | `T#20S` | Nachstellzeit des I-Anteils |
| `TD` | `T#10S` | Parametrierte Vorhaltezeit |
| `TM_LAG` | `T#2S` | Verzögerungszeit des D-Anteils |
| `P_SEL` | `TRUE` | P-Anteil freigegeben |
| `I_SEL` | `TRUE` | I-Anteil freigegeben |
| `D_SEL` | `FALSE` | D-Anteil **nicht aktiv** |
| `LMN_HLM` | `100.0` | Obergrenze des Stellwerts |
| `LMN_LLM` | `0.0` | Untergrenze des Stellwerts |
| `CYCLE` | `T#1S` | Abtastzeit des Reglers |

**Wichtig:** `CONT_C` unterstützt zwar einen PID-Regler, in der dokumentierten Konfiguration sind jedoch **P- und I-Anteil aktiviert und der D-Anteil deaktiviert**. Die Parametrierung entspricht daher hinsichtlich der Regleranteile einem **PI-Regler**.

Im Ausdruck der Programmbausteine steht außerdem `MAN_ON = TRUE` am `CONT_C`-Aufruf. Der tatsächlich aktive Betriebsmodus kann während einer Online-Bedienung von der dokumentierten Parametrierung abweichen. Für die Beurteilung des geschlossenen Regelkreises sollte der Onlinezustand von `MAN_ON` überprüft werden.

---

## 📈 Trendaufzeichnung und Beobachtung

![Regler-Trend mit Sollwert, Istwert und Stellgröße](docs/images/temperaturregelung-cont-c-trend.png)

*Original-Screenshot aus TIA Portal: Trendansicht des `CONT_C_DB` mit Sollwert, Istwert und Stellgröße.*

| Signal | Farbe | Bedeutung |
|---|---|---|
| `SP_INT` | Schwarz | Sollwert |
| `PV` | Grün | Istwert |
| `LMN` | Rot | Stellgröße |

In der dargestellten Aufzeichnung wird der Sollwert im Laufe des Versuchs verändert. Der Istwert reagiert zeitverzögert und zeigt zu Beginn ein Überschwingen; anschließend nähert er sich dem vorgegebenen Wert. Die Stellgröße passt sich entsprechend an. Nach der späteren Sollwertabsenkung folgt der Istwert erneut mit Verzögerung.

Im Screenshot sind beispielsweise ungefähr folgende **Momentanwerte** zu erkennen:

| Anzeige | Momentanwert |
|---|---:|
| Sollwert | `16.15307` |
| Istwert | `16.13136` |
| Stellwert | `7.503254` |

Diese Werte sind **eine Momentaufnahme**, keine vollständige quantitative Gütebewertung. Die Abbildung zeigt den Verlauf von `SP_INT`, `PV` und `LMN`, jedoch **nicht direkt das hochfrequente Pulssignal `QPOS_P`**.

---

## 🧪 Tests und Diagnose

Die bereitgestellte Trendaufzeichnung dokumentiert die Beobachtung eines zeitlich veränderlichen Sollwerts mit zugehöriger Istwert- und Stellwertreaktion. Für weitere Tests sind insbesondere folgende Prüfungen relevant:

1. Funktion der Analogskalierung anhand der Rohwerte und Rückgabecodes prüfen.
2. Reglerparameter und Online-Betriebsart (`MAN_ON`) kontrollieren.
3. `QPOS_P` und das Ausgangswort `%AW4` getrennt beobachten.
4. Pulsperiode und Puls-/Pausenzeiten bei unterschiedlichen Stellwerten messen.
5. Reaktion auf Sollwertsprünge sowie Stellwertbegrenzung analysieren.

Die Unterlagen belegen die Projektierung und eine aufgezeichnete Regleransicht. **Eine vollständige Hardware- und Funktionsabnahme ist daraus nicht nachweisbar.**

---


## 👨‍💻 Autor

**Wessam Abo Zayed**  
Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst

## 📬 Kontakt

| Plattform | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
