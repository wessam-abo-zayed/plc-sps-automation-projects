# 🚀 Projekt 054 – WinCC Unified: Seitenwechsel und lineare Variablenskalierung (S7-1500)

**Siemens TIA Portal V17 · SIMATIC S7-1500 · MTP700 Unified Comfort · Bildfenster · HMI-Tags · Skalierung**

## 📌 Projektübersicht

Dieses Projekt beschäftigt sich mit der **Strukturierung einer WinCC-Unified-Bedienoberfläche** und der **Verknüpfung von HMI-Variablen mit einer SIMATIC S7-1500** in **TIA Portal V17**. Es zeigt ein Grundbild mit eingebetteten **Bildfenstern (Bildfenster/Bildschirmfenster)** sowie die symbolische Anbindung von HMI-Variablen an die SPS.

Ein weiterer Schwerpunkt ist die **lineare Skalierung** eines SPS-Rohwerts aus dem Bereich **0 bis 27648** auf einen für die HMI besser lesbaren Bereich von **0 bis 100**. Die beiden Screenshots dokumentieren die Engineering-Konfiguration, nicht einen abgeschlossenen Funktionstest im Runtime-Betrieb.

> **Wichtig:** Im TIA-Portal-Archiv lautet der ursprüngliche Projektname `13_SCLA_Seiten_Wechsel_261105`. Die Screenshots zeigen in der Titelleiste `Projekt1`. Daher wird die abgebildete Konfiguration als begleitende Projektansicht behandelt, ohne eine bytegenaue Identität zwischen Screenshotstand und archivierter Revision zu behaupten.

---

## 🎯 Projektziele

- **WinCC Unified** mit einem **MTP700 Unified Comfort** projektieren.
- Ein übersichtliches **Grundbild** als zentrale HMI-Bedienoberfläche anlegen.
- **Bildfenster** in einer HMI-Seite nutzen, um unterschiedliche Anlagenansichten strukturiert darzustellen.
- Mehrere Anlagendarstellungen bzw. Bildfenster anlegen und für einen **Seitenwechsel** vorbereiten.
- HMI-Tags über eine **symbolische S7-Verbindung** mit PLC-Variablen verknüpfen.
- Eine **lineare Skalierung von 0–27648 auf 0–100** konfigurieren.
- Die Unterschiede zwischen **WinCC Unified** und klassischen Comfort-Panel-Projekten kennenlernen.
- Die Konfiguration in TIA Portal prüfen und die Funktion später in Runtime testen.

---

## ⚙️ Hardware und Software

| Komponente | Konfiguration im Screenshot / Archiv |
|---|---|
| Engineering | **Siemens TIA Portal V17** |
| Steuerung | **SIMATIC S7-1500 – CPU 1516F-3 PN/DP** (`PLC_1`) |
| Unified-HMI | **MTP700 Unified Comfort** (`HMI_1`) |
| Weiteres projektiertes HMI | **TP700 Comfort** (`HMI_2`) |
| Unified-Bilder | `Bild_1_Grundbild`, `BF_Mitte` und weitere Bildfenster |
| HMI-Variablentyp | `WORD` |
| Kommunikation | Symbolische HMI-Verknüpfung mit `PLC_1` |
| Rohwertbereich PLC | `0 … 27648` |
| Wertebereich HMI | `0 … 100` |
| Projektarchiv | `13_SCLA_Seiten_Wechsel_261105_20261105_1330.zap17` |

**Gerätehinweis:** `HMI_1` gehört zur Unified-Familie, während `HMI_2` ein **klassisches Comfort Panel** ist. Ob dieselbe Bildfunktion auf beiden Geräten umgesetzt wurde, ist durch die bereitgestellten Screenshots nicht nachgewiesen. Die CPU ist eine F-CPU; eine sicherheitsgerichtete F-Anwendung wird hier nicht dokumentiert.

---

## 🖥️ 1. HMI-Grundbild und Bildfenster

![WinCC Unified – Grundbild mit Bildfenstern und Ebenen](docs/Bilder/01_WinCC_Unified_Bildfenster_Grundbild.png)

*Abbildung 1: Bearbeitung von `Bild_1_Grundbild` für `HMI_1` in TIA Portal V17. Das Bildfenster `BF_Mitte` ist ausgewählt; rechts ist die Objekt- und Ebenenübersicht sichtbar.*

Der Bildeditor zeigt folgende Bestandteile:

| Element | Funktion bzw. Rolle im Projekt |
|---|---|
| `Bild_1_Grundbild` | Zentrale HMI-Seite |
| `BF_Mitte` | Bildfenster innerhalb des Grundbilds |
| `BF_1_Anlage_1` | Weiteres Bildfenster / Anlagenbereich |
| `BF_2_Anlage_2` | Weiteres Bildfenster / Anlagenbereich |
| `BF_3_Anlage_3` | Weiteres Bildfenster / Anlagenbereich |
| `Grafikanzeige_1` | Grafisches Anzeigeobjekt |
| `Uhr_1` | Uhranzeige |
| `Schieberegler_1` | Schieberegler-Bedienelement |
| `Balken_1` | Balkenanzeige |

### Konzept des Seitenwechsels

Ein **Bildfenster** dient als Container, in dem eine andere HMI-Seite oder ein Anlagenteil angezeigt werden kann. Mit diesem Konzept kann beispielsweise ein Grundbild mit dauerhaft sichtbaren Kopf-/Bedienelementen erstellt werden, während im mittleren Bereich die aktuell gewünschte Ansicht wechselt.

```text
HMI_1 – MTP700 Unified Comfort
└── Bild_1_Grundbild
    ├── Kopfbereich (Grafik / Uhr / Bedienobjekte)
    └── BF_Mitte (Bildfenster)
        ├── mögliche Ansicht: Anlage 1
        ├── mögliche Ansicht: Anlage 2
        └── mögliche Ansicht: Anlage 3
```

**Abgrenzung:** Die Screenshots zeigen die **Anordnung und Projektierung** der Bildfenster. Welche Bedienelemente oder Ereignisse den Bildwechsel tatsächlich auslösen und ob der Wechsel in der Runtime erfolgreich funktioniert, lässt sich daraus noch nicht überprüfen. Die obige Darstellung beschreibt deshalb das **Navigationskonzept** und kein verifiziertes Laufzeitverhalten.

### Weiterführender Funktionstest

Für einen vollständigen Seitenwechseltest sollten insbesondere die Ereignisse der Navigationselemente, das zugewiesene Zielbild jedes Bildfensters und die Anzeige des aktiven Bildes in der WinCC-Unified-Runtime kontrolliert werden.

---

## 🔗 2. Symbolische Kommunikation zwischen PLC und HMI

Im zweiten Screenshot sind zwei HMI-Variablen in der **Standard-Variablentabelle** von `HMI_1` sichtbar:

| HMI-Variable | Datentyp | PLC-Variable | Zugriffsart |
|---|---|---|---|
| `PLC_1_Var_von_HMI` | `Word` | `Var_von_HMI` | Symbolischer Zugriff |
| `PLC_1_Var_zur_HMI` | `Word` | `Var_zum_HMI` | Symbolischer Zugriff |

Die Variablen werden über die projektierte HMI-Verbindung der Station **`PLC_1`** zugeordnet.

**Hinweis:** Die Namen deuten auf Datenrichtungen „von der HMI“ beziehungsweise „zur HMI“ hin. Die tatsächliche Schreib-/Leselogik hängt jedoch von der PLC-Programmierung und der Dynamisierung der HMI-Objekte ab; eine durchgängige Datenübertragung ist auf dem Screenshot nicht nachgewiesen.

---

## 📏 3. Lineare Skalierung der HMI-Variablen

![HMI-Variablentabelle – Lineare Skalierung von 0 bis 27648 auf 0 bis 100](docs/Bilder/02_HMI_Variablen_Lineare_Skalierung.png)

*Abbildung 2: Eigenschaften der HMI-Variablen mit aktivierter Option „Lineare Skalierung“ in TIA Portal.*

Die im Screenshot ausgewählte Variable `PLC_1_Var_zur_HMI` hat folgende Konfiguration:

| Eigenschaft | Wert |
|---|---:|
| Lineare Skalierung | **Aktiviert** |
| SPS-Anfangswert | `0` |
| SPS-Endwert | `27648` |
| HMI-Anfangswert | `0` |
| HMI-Endwert | `100` |

### Umrechnungsformel

Die lineare Zuordnung zwischen Rohwert und Anzeigewert lautet für die konfigurierten Grenzwerte:

$$
\text{HMI-Wert} = \frac{\text{PLC-Rohwert}}{27648} \times 100
$$

Beispiele für Werte **innerhalb** des konfigurierten Bereichs:

| PLC-Rohwert | Erwarteter skalierter HMI-Wert |
|---:|---:|
| `0` | `0` |
| `6912` | `25` |
| `13824` | `50` |
| `20736` | `75` |
| `27648` | `100` |

Eine solche Skalierung ist beispielsweise für die Darstellung eines normierten Analogsignals über einen **Balken**, **Schieberegler** oder eine numerische Anzeige geeignet. Da die im Screenshot gezeigte HMI-Variable den Datentyp `WORD` hat, sind in der Runtime insbesondere die ganzzahlige Darstellung und das Verhalten bei Zwischenwerten zu prüfen.

**Technischer Hinweis:** Der Bereich `0–27648` ist ein typischer unipolarer Siemens-Analogwertbereich. Die Screenshots zeigen allerdings **keinen eindeutigen Nachweis eines real angeschlossenen Analogsensors**. Die Werte werden hier daher als projektiertes Skalierungsbeispiel behandelt.

---

## 🧱 Projektstruktur im TIA Portal (aus den Bildern)

```text
Projektansicht „Projekt1“ (Screenshots)
├── PLC_1 [CPU 1516F-3 PN/DP]
├── HMI_1 [MTP700 Unified Comfort]
│   ├── Bilder
│   │   ├── Bild_1_Grundbild
│   │   └── BF_Mitte
│   │       ├── BF_1_Anlage_1
│   │       ├── BF_2_Anlage_2
│   │       └── BF_3_Anlage_3
│   ├── HMI-Variablen
│   │   ├── PLC_1_Var_von_HMI
│   │   └── PLC_1_Var_zur_HMI
│   └── Verbindungen
└── HMI_2 [TP700 Comfort]
```

Die Darstellung fasst die in den beiden Screenshots erkennbaren Objekte zusammen; sie ist **kein vollständiger Export der Geräte- und Bildhierarchie** aus TIA Portal.

---

## 🧪 Empfohlene Funktionstests

| Testfall | Erwartetes Ergebnis / zu prüfen |
|---|---|
| Grundbild starten | `Bild_1_Grundbild` erscheint in der Runtime |
| Bildfenster auswählen | Das vorgesehene Anlagenbild wird in `BF_Mitte` angezeigt |
| Zwischen Ansichten wechseln | Navigationselemente wechseln in das richtige Zielbild |
| Symbolischen Zugriff prüfen | HMI-Variablen werden ohne Kommunikationsfehler aktualisiert |
| PLC-Rohwert `0` | HMI-Wert `0` |
| PLC-Rohwert `13824` | HMI-Wert `50` |
| PLC-Rohwert `27648` | HMI-Wert `100` |
| Variable in Runtime ändern | Je nach vorgesehener Zugriffsrichtung ist die PLC-Änderung nachweisbar |
| Runtime-Neustart | Bilder und Verbindungen werden korrekt initialisiert |

**Teststatus:** Die Screenshots belegen die Engineering-Konfiguration für Bildfenster und HMI-Tags. Eine erfolgreich durchgeführte WinCC-Runtime-Simulation, ein abgeschlossener Seitenwechsel oder ein vollständiger Online-Datenaustausch zwischen HMI und SPS sind durch diese Aufnahmen **noch nicht bestätigt**.

---


## 📚 Lerninhalte

`SIMATIC S7-1500` · `TIA Portal V17` · `WinCC Unified` · `MTP700 Unified Comfort` · `Bildfenster` · `Seitenwechsel` · `HMI-Tags` · `symbolische Kommunikation` · `lineare Skalierung` · `HMI-Visualisierung`

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Übungsprojekt zur HMI-Projektierung und WinCC-Unified-Navigation. Der Inhalt basiert auf dem bereitgestellten Projektarchiv und den zwei Engineering-Screenshots.*
