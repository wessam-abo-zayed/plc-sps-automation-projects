# 🏭 SCL-Kesselbetrieb – Version 1 (S7-1500)

**Projekt 044 | Siemens SIMATIC S7-1500 | SCL | WinCC Runtime Advanced | TIA Portal V17**

## 📌 Projektübersicht

Dieses Projekt beschäftigt sich mit der **Visualisierung und Steuerung eines industriellen Kesselbetriebs** mit einer Siemens-S7-1500-Steuerung. Die erste Version (*V1_SCL_Kesselbetrieb*) zeigt eine Kesselanlage mit Bedien- und Anzeigeelementen für **Druck**, **Temperatur** und **Füllstand** sowie einer Ventildarstellung, einer Bereitschaftsanzeige und einem Warnlicht.

Die HMI-Visualisierung unterstützt das Verständnis des Zusammenspiels zwischen **SPS-Variablen**, **analogen Prozessgrößen** und **WinCC-Bedienobjekten**. Der Schwerpunkt dieser ersten dokumentierten Ansicht liegt auf der übersichtlichen Prozessdarstellung.

> **Wichtiger Versionshinweis:** Der Screenshot ist als **V1** vom Projektinhaber bezeichnet. Die zusätzlich bereitgestellten TIA-Portal-Dateien tragen dagegen **`V2`** im Dateinamen; innerhalb dieser Dateien lautet der Projektname sogar `A03_SCL_Montageband_SCL_V2_260925_20260928_1245`, obwohl die Programmlogik und das HMI einen **Kesselbetrieb** zeigen. Eine zweifelsfreie Zuordnung dieses Archivs zu **V1** liegt daher nicht vor. Die folgenden *V1*-Angaben beruhen auf dem bereitgestellten HMI-Screenshot. Technische Details aus dem abweichend benannten Archiv sind weiter unten als **Referenzstand (nicht als V1 bestätigt)** gekennzeichnet.

---

## 🎯 Projektziele

- Entwicklung einer übersichtlichen Kesselvisualisierung in WinCC Runtime Advanced.
- Darstellung relevanter Prozessgrößen: **Druck**, **Temperatur** und **Füllstand**.
- Visualisierung von **Ventilstellung**, **Betriebsbereitschaft** und **Warnanzeige**.
- Verknüpfung von SPS-Prozesswerten mit HMI-Anzeige- und Bedienelementen.
- Anwendung der Grundlagen strukturierter Programmierung in **SCL (Structured Control Language)**.
- Vorbereitung einer klaren Versionierung für die spätere Gegenüberstellung von V1, V2 und V3.

---

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS-Familie | Siemens **SIMATIC S7-1500** |
| Engineering | **TIA Portal V17** (Version der beigefügten Referenzdateien) |
| Programmiersprache | **SCL** (in den beigefügten SPS-Referenzbausteinen) |
| HMI | **WinCC Runtime Advanced** (in den beigefügten Referenzdateien) |
| Visualisierte Prozessgrößen | Druck, Temperatur, Füllstand |
| Visualisierte Aktorik / Zustände | Ventil, `Bereit`, `Warnlicht` |

Die genaue CPU-Bestellnummer **für V1** lässt sich aus dem Screenshot nicht bestimmen. Im beigefügten, als V2 bezeichneten Referenzarchiv ist eine **CPU 1516F-3 PN/DP** (Firmware V2.9) projektiert.

---

## 🖥️ HMI-Visualisierung – Version 1

![HMI-Visualisierung des Kesselbetriebs – V1](docs/images/kesselbetrieb-v1-hmi.png)

*Abbildung: Vom Projektinhaber bereitgestellter HMI-Screenshot der Version 1.*

### Anzeige- und Bedienelemente

| Element | Beschreibung |
|---|---|
| **Bereit** | Grüne Signalleuchte für die Betriebsbereitschaft |
| **Warnlicht** | Rote Signalleuchte für Warn- bzw. Störzustände |
| **Ventil** | Grafische Darstellung eines Ventils mit Zustandsanzeige (`ON`) |
| **Druck** | Schieberegler zur Anzeige bzw. Vorgabe eines Druckwertes |
| **Temperatur** | Schieberegler zur Anzeige bzw. Vorgabe eines Temperaturwertes |
| **Füllstand** | Grafische Darstellung des Füllstands im Kessel |
| **Messwertanzeige** | Numerische Prozesswerte mit Einheiten |
| **Statusfeld** | Textanzeige, im Screenshot mit `Nicht Bereit` beschriftet |

### Im Screenshot sichtbare Werte

| Prozessgröße | Angezeigter Wert | Einheit |
|---|---:|---|
| Druck | **3,30** | bar |
| Füllstand | **2,11** | m |
| Temperatur | **157,5** | °C (in der Darstellung als `C°`) |

Die sichtbaren Werte und Farben sind eine **Momentaufnahme der HMI-Anzeige**. Ohne einen zugehörigen Online-Variablenstatus lässt sich daraus nicht sicher ableiten, welche SPS-Ausgänge in diesem Moment tatsächlich aktiv waren.

---

## 🔄 Grundsätzlicher Funktionszusammenhang

```text
          SPS / SCL-Verarbeitung
                    │
       ┌────────────┼─────────────┐
       ▼            ▼             ▼
     Druck       Temperatur    Füllstand
       │            │             │
       └────────────┼─────────────┘
                    ▼
            WinCC-HMI-Anzeige
                    │
            ┌───────┴────────┐
            ▼                ▼
       Bereit/Warnlicht    Ventilstatus
```

Die dargestellte Bedienoberfläche ist auf die Beobachtung und Bedienung von Prozessgrößen ausgerichtet. Die **konkreten Grenzwerte, die vollständigen Zustandsübergänge und die Programmlogik von V1** sind aus dem einzelnen Screenshot nicht vollständig rekonstruierbar.

---

## 🧱 SPS-Programmstruktur – beigefügter Referenzstand (Versionszuordnung offen)

Die hochgeladenen Dateien mit dem Suffix `V2` enthalten folgende **SCL-basierte Kesselbetriebsbausteine**. Diese Informationen sind als Referenz für die spätere technische Gegenüberstellung hilfreich, **aber nicht als identischer V1-Quellcode bestätigt**.

| Baustein | Funktion im Referenzarchiv |
|---|---|
| `Main [OB1]` | Selbsthaltung der Bereitschaft und Aufruf der Druckverarbeitung |
| `FC_Druck [FC1]` | Skalierung und Überwachung des Drucks |
| `FB_Erfassen [FB1]` | Skalierung von Temperatur und Füllstand sowie Speicherung von Messwerten |
| `Cyclic interrupt [OB35]` | Aufruf der Messwerterfassung und Simulation einer Druckreduzierung bei geöffnetem Ventil |
| `DB_Messung [DB1]` | Aktuelle Messwerte, Ringpuffer und Statuswörter |
| `DB_HMI [DB2]` | HMI-Befehle, Zustandsbits und analoge Rohwerte |
| `FB_Erfassen_DB [DB3]` | Instanzdaten für `FB_Erfassen` |
| `UDT_Messwerte` | Datentyp für Druck, Temperatur und Füllstand |

### Beispiel: Drucküberwachung im Referenzcode

Im referenzierten `FC_Druck` wird der analoge Rohwert auf **0 bis 4 bar** skaliert. Bei einem Druck über **3,0 bar** wird ein Überdrucksignal gebildet und ein Warnsignal mit einem Takt verknüpft:

```scl
// Auszug aus dem beigefügten Referenzprojekt (V2-Dateinamen)
#Status := SCALE(
    IN := #Rohwert,
    HI_LIM := 4.0,
    LO_LIM := 0.0,
    BIPOLAR := FALSE,
    OUT => #Druck
);

#Ueberdruck := #Druck > 3.0;
#Warnung := #Ueberdruck AND #Takt;
#FC_Druck := #Druck;
```

**Weitere im Referenzcode dokumentierte Werte:** Temperatur `0–200 °C`, Füllstand `0–3 m` und ein Ringpuffer mit **60 Einträgen**. Ob diese Funktionen schon in V1 enthalten sind, muss mit dem ursprünglichen V1-Projekt abgeglichen werden.

---

## 📊 Signalübersicht aus dem Referenzarchiv

| Symbol | SPS-Adresse | Datentyp | Bedeutung |
|---|---|---|---|
| `Aus_OK` | `%E0.0` | BOOL | Freigabe-/Stoppsignal |
| `Ein` | `%E0.1` | BOOL | Einschaltbefehl |
| `Bereit` | `%A0.0` | BOOL | Betriebsbereitschaft |
| `Ventil` | `%A0.2` | BOOL | Ventilsignal |
| `Warnlicht` | `%A0.3` | BOOL | Warnanzeige |
| `Roh_Druck` | `%EW4` | INT | Analoger Druckrohwert |
| `Roh_Temperatur` | `%EW6` | INT | Analoger Temperaturrohwert |
| `Roh_Fuellstand` | `%EW8` | INT | Analoger Füllstandsrohwert |

**Zuordnung:** Die Adressen stammen ausdrücklich aus den als V2 gekennzeichneten Unterlagen; sie sind für die eigenständige V1-Datei **noch zu verifizieren**.

---

## 🧪 Test und Verifikation

Für einen gezielten V1-Test sind folgende Schritte sinnvoll:

1. Das **originale V1-TIA-Projekt** in TIA Portal öffnen.
2. SPS-Variablen und die Verknüpfung der HMI-Objekte prüfen.
3. Die Wirkung der beiden Schieberegler auf die Prozessgrößen testen.
4. Bereitschaft, Warnlicht und Ventilanzeige bei unterschiedlichen Zuständen beobachten.
5. Den Vergleich mit der als V2 gekennzeichneten Referenzversion durchführen.

**Teststatus:** Der Screenshot dokumentiert die Visualisierung. Ein vollständiger Online- oder Hardwaretest von **V1** kann auf Basis der beigefügten Dateien derzeit nicht bestätigt werden. Das verwendete Projekt ist eine Demonstration; die dargestellten Warn- und Ventilfunktionen ersetzen keine zertifizierte Sicherheitsfunktion.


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
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
