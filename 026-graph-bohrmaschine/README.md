# 🛠️ Bohrmaschinensteuerung mit S7-GRAPH – Siemens S7-1500

**Projekt 026 · Fünf aufeinander aufbauende Versionen · TIA Portal V17**

Dieses Repository dokumentiert die schrittweise Entwicklung einer **automatisierten Bohrmaschinensteuerung** mit einer **Siemens SIMATIC S7-1500 (CPU 1516F-3 PN/DP)**. Ausgehend von der Grundsteuerung in **FUP und S7-GRAPH** wird das Projekt um **Interlock und Supervision**, **Betriebsarten**, **Handbedienung** sowie **Meldungen und Störungsdiagnose in WinCC Runtime Advanced** erweitert.

Jede Version befindet sich in einem eigenen Ordner und enthält eine separate, deutschsprachige `README.md` mit Projektbeschreibung, Programmstruktur und Abbildungen. Die verschiedenen Entwicklungsstände bleiben dadurch nachvollziehbar.

> **Projektcharakter:** Lern- und Portfolio-Projekt zur SPS-Programmierung und HMI-Visualisierung. Die bereitgestellten Projektdateien und Dokumentationen sind kein Nachweis für eine sicherheitsgerichtete Maschinensteuerung oder eine erfolgreiche Inbetriebnahme an einer realen Bohrmaschine.

---

## 📁 Projektversionen

| Version | Schwerpunkt | Wesentliche Erweiterung | Dokumentation |
|:---:|---|---|---|
| **01** | **Grundsteuerung in FUP und GRAPH** | Werkstück spannen, Bohrmotor starten, optionales Kühlmittel, Vorschub und Rückhub; Vergleich der Programmieransätze | [README Version 01](01_Graph_Bohrmaschine_FUP_graph/README.md) |
| **02** | **Interlock und Supervision** | Überwachung der Schrittaktionen und Übergangsbedingungen, Fehlererkennung und Quittierung | [README Version 02](02_Graph_Bohrmaschine_MIT_Interlock_Supervision/README.md) |
| **03** | **Betriebsarten und WinCC HMI** | Betriebsarten **AUTO, TAP, TOP, MAN**, GRAPH-Schnittstellenparameter und PC-basierte Visualisierung | [README Version 03](03_Graph_Bohrmaschine_Betriebsarten/README.md) |
| **04** | **Handbedienung und Aktorzuweisung** | Separate manuelle Ansteuerung, Trennung von Automatik- und Handanforderungen, zentrale Ausgangszuweisung | [README Version 04](04_Graph_Bohrmaschine_Handbedienung/README.md) |
| **05** | **Meldungen und Störungsdiagnose** | GRAPH-Interlock-/Supervision-Meldungen, WinCC-Meldeklassen, Meldepuffer und Meldefenster | [README Version 05](05_Bohrmaschine_Meldungen/README.md) |

### Verzeichnisstruktur

```text
026-graph-bohrmaschine/
├── README.md
├── 01_Graph_Bohrmaschine_FUP_graph/
│   └── README.md
├── 02_Graph_Bohrmaschine_MIT_Interlock_Supervision/
│   └── README.md
├── 03_Graph_Bohrmaschine_Betriebsarten/
│   └── README.md
├── 04_Graph_Bohrmaschine_Handbedienung/
│   └── README.md
└── 05_Bohrmaschine_Meldungen/
    └── README.md
```

Die Versionsordner enthalten zusätzlich **TIA-Portal-Projektarchive (`.zap17`)**, technische Dokumentationen und Screenshots. Die genaue Dateistruktur wird in der jeweiligen Versions-README beschrieben.

---

## 🎯 Projektziele

- Einen vollständigen Bohrzyklus als **Schrittkette** mit Schritten und Transitionen modellieren.
- Die Ablaufsteuerung in **FUP** und **S7-GRAPH** nachvollziehen und dokumentieren.
- Prozessbedingungen durch **Interlock** (Verriegelung von Schrittaktionen) berücksichtigen.
- Abweichungen und Zeitüberschreitungen über **Supervision** erkennen.
- **Automatische, halbautomatische und manuelle Betriebsarten** einbinden.
- Einzelne Aktoren über eine **WinCC-HMI** bedienen und ihre Anforderungssignale zentral zuordnen.
- GRAPH-Meldungen und Maschinenstörungen am Bedienplatz darstellen und unterscheiden.

## ⚙️ Technologie-Stack

| Bereich | Verwendete Technik |
|---|---|
| SPS | Siemens **S7-1500 – CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17 / STEP 7** |
| SPS-Programmierung | **FUP** und **S7-GRAPH** |
| Visualisierung (ab Version 03) | **WinCC Runtime Advanced V17** auf einer SIMATIC PC-Station |
| HMI-Kommunikation | Projektierte Verbindung über die **PROFINET-/Ethernet-Schnittstelle** |
| Projektformat | TIA-Portal-Archiv **`.zap17`** |

Die CPU ist **F-fähig**. Aus dem Einsatz einer F-CPU allein ergibt sich jedoch keine implementierte oder abgenommene Safety-Funktion.

## 🔄 Prozessablauf

Der automatische Bohrzyklus bildet folgende Funktionen ab:

1. **Grundstellung:** Werkstück einlegen und Startanforderung abwarten.
2. **Spannen:** Werkstück fixieren und Spanndruck prüfen.
3. **Bohrmotor einschalten:** Antrieb starten und Rückmeldung auswerten.
4. **Optionaler Kühlmittelzweig:** Kühlmittelversorgung einschalten und Druck prüfen.
5. **Senken:** Bohrvorrichtung bis zur unteren Endlage fahren.
6. **Warten:** Bearbeitungszeit abwarten (in der dokumentierten Implementierung **5 s**).
7. **Heben:** Bohrvorrichtung bis zur oberen Endlage zurückfahren.
8. **Motoren ausschalten und entspannen:** Antriebe stoppen, Spannvorrichtung lösen und zur Grundstellung zurückkehren.

**Versionshinweis:** Die Grundversion enthält **neun Schrittkennungen** einschließlich des optionalen Kühlmittelzweigs. Die ausgebauten GRAPH-Versionen verwenden **zwölf Schritte** mit separaten Kühlmittel-Schritten. Die individuellen Transitionen und Bedingungen sind in den Versionsdokumentationen beschrieben.

![Ablaufplan der Bohrmaschine – Version 01](01_Graph_Bohrmaschine_FUP_graph/docs/images/01-ablaufplan-bohrmaschine.png)

## 🧱 SPS-Softwarearchitektur

In den weiterentwickelten Projektständen ist die Steuerung funktional gegliedert:

| Baustein | Aufgabe |
|---|---|
| `OB1` | Zyklischer Programmaufruf |
| `Ablauf_Bohrmaschine (FB1)` und `DB1` | GRAPH-Ablaufkette mit Betriebsarten, Interlock und Supervision |
| `Handbedienung (FB2)` und `DB2` | Verarbeitung der Handbedienung (ab Version 04) |
| `Aktorzuweisung (FB85)` und `DB85` | Betriebsartenabhängige Ausgabe der Aktoranforderungen (ab Version 04) |
| `Aktoranforderung (DB60)` | Trennung der Automatik- und Handanforderungen (ab Version 04) |
| `VISU_Austausch (DB1000)` | Austausch der Bedien- und Statussignale mit WinCC (ab Version 03) |

Die genauen Bausteine und Signale können je nach Entwicklungsstand abweichen. Maßgeblich ist das jeweilige TIA-Portal-Projekt.

## 🖥️ Visualisierung und Diagnose

Ab **Version 03** wird die Bedienung schrittweise über **WinCC Runtime Advanced** erweitert: Betriebsartenwahl, Schrittfunktionen und Statusanzeigen. **Version 04** ergänzt ein eigenes HMI-Bedienfeld für die manuelle Ansteuerung. **Version 05** fügt ein Meldesystem mit **GRAPH-Interlock- und Supervision-Meldungen**, **Meldepuffer**, **Meldefenster** und **Meldeindikator** hinzu.

| HMI-Betriebsart | Bedeutung |
|---|---|
| `AUTO` | Automatischer Ablauf bei erfüllten Transitionen |
| `TAP` | Halbautomatisches Weiterschalten unter Berücksichtigung der Transition |
| `TOP` | Halbautomatisches Weiterschalten ohne Auswertung der Transition |
| `MAN` | Manuelle Schrittbedienung der GRAPH-Kette |

Die **separate Aktor-Handbedienung** aus Version 04 ist von der GRAPH-Betriebsart `MAN` zu unterscheiden.



![WinCC Runtime Advanced – Handbedienung (Version 04)](04_Graph_Bohrmaschine_Handbedienung/docs/images/01-wincc-startbild-handbedienung.png)


**Meldehinweis:** In der dokumentierten Version 05 sind **Interlock- und Supervision-Meldeklassen** mit unterschiedlichem Quittierverhalten konfiguriert. Für diese Meldeklassen ist **kein dauerhaftes Meldearchiv zugewiesen**. Die WinCC-Meldeanzeige und der Meldepuffer sind daher nicht mit einer langfristigen Archivierung gleichzusetzen.

---

## ▶️ Projekte in TIA Portal öffnen

1. Gewünschten **Versionsordner** auswählen.
2. Das dort abgelegte **`.zap17`-Projektarchiv** suchen (je nach Version unter `tia-portal/` oder `TIA-Projekt/`).
3. **TIA Portal V17** starten und die Funktion **Projekt dearchivieren** verwenden.
4. Zielverzeichnis auswählen und das Projekt öffnen.
5. Hardwarekonfiguration, Programmbausteine und gegebenenfalls die WinCC-HMI überprüfen.
6. Für Simulation oder reale Hardware die projektierten Geräte, Adressen, Verbindungen und Schutzbedingungen vor der Ausführung an die jeweilige Umgebung anpassen.

> **Sicherheit:** Die Programmbeispiele sind zu Ausbildungs- und Demonstrationszwecken dokumentiert. Interlock, Supervision und GRAPH-Betriebsarten ersetzen keine normgerechte Risikoanalyse oder sicherheitsgerichtete Schutzeinrichtungen. Eine Inbetriebnahme an realer Maschine erfordert separate Prüfung und Freigabe.

## 📚 Versionen im Vergleich

Die fünf Versionen bilden eine fortlaufende Entwicklung ab:

`Grundablauf (01)` → `Ablaufüberwachung (02)` → `Betriebsarten & HMI (03)` → `Handbedienung (04)` → `Meldungen & Diagnose (05)`

**Detaillierte Schaltpläne, Programmbilder, Variablen und Projektarchive:** siehe die jeweils verlinkte Versions-README.

---

## 👤 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
