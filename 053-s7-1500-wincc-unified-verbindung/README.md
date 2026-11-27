# 🚀 Projekt 053 – WinCC Unified: HMI-Anbindung an eine Siemens S7-1500

**TIA Portal V17 · SIMATIC S7-1500 · MTP700 Unified Comfort · TP700 Comfort · HMI-Runtime-Simulation**

## 📌 Projektübersicht

Dieses Projekt beschäftigt sich mit den **Grundlagen der HMI-Projektierung und Kommunikation zwischen einer Siemens S7-1500 und SIMATIC-HMI-Geräten** in **TIA Portal V17**. Es zeigt die Auswahl und Projektierung zweier unterschiedlicher Bediengeräte sowie die Vorbereitung eines **WinCC-Unified-Runtime-Ladevorgangs im Simulationsmodus**.

Die Screenshots dokumentieren die Geräteauswahl und die Ladeprüfung der Runtime. Im zugehörigen TIA-Portal-Archiv sind die Steuerung `PLC_1` sowie die HMI-Geräte `HMI_1` und `HMI_2` enthalten.

> **Wichtig:** Das Bild zur Runtime zeigt **„Bereit für den Ladevorgang“**. Es bestätigt, dass die Ladeprüfung erreicht wurde, **nicht**, dass die Runtime bereits erfolgreich gestartet wurde oder der Online-Datenaustausch mit der SPS nachweislich funktioniert.

---

## 🎯 Projektziele

- Eine **S7-1500-CPU** als Kommunikationspartner für HMI-Bediengeräte projektieren.
- Die Gerätekataloge **SIMATIC Unified Comfort Panel** und **SIMATIC Comfort Panel** kennenlernen.
- Ein **MTP700 Unified Comfort** als `HMI_1` hinzufügen.
- Ein klassisches **TP700 Comfort** als `HMI_2` hinzufügen und die Gerätetypen unterscheiden.
- Die HMI-Konfiguration in **TIA Portal V17** vorbereiten.
- Die Runtime im **Simulationsmodus** für den Ladevorgang konfigurieren.
- Einstellungen zur Übernahme von Runtime-Werten, Meldungen, Benutzerverwaltungsdaten und Archiven verstehen.
- Typische Punkte bei der HMI-SPS-Kommunikation und Fehlerdiagnose dokumentieren.

---

## ⚙️ Verwendete Hardware und Software

| Komponente | Konfiguration im bereitgestellten Projekt bzw. Screenshot |
|---|---|
| Engineering | **Siemens TIA Portal V17** |
| SPS | **SIMATIC S7-1500 – CPU 1516F-3 PN/DP** |
| CPU-Artikelnummer | `6ES7 516-3FN00-0AB0` (im Archiv enthalten) |
| CPU-Firmware | **V1.8** (im Projektarchiv ausgewiesen) |
| SPS-Station | `PLC_1` |
| Unified-HMI | **MTP700 Unified Comfort**, `HMI_1` |
| Unified-Geräteversion | `17.0.1` |
| Klassisches HMI | **TP700 Comfort**, `HMI_2` |
| Comfort-Geräteversion | `17.0.0` |
| Projektarchiv | `01_Grunlagen_WinCC_Unified_20261104_1232.zap17` |

Die CPU ist eine F-CPU. Ob im Projekt sicherheitsgerichtete F-Funktionen implementiert oder aktiviert sind, wurde aus diesen Unterlagen **nicht verifiziert**.

**Hinweis zum Originalnamen:** Die Projektdatei enthält `Grunlagen` statt des sprachlich korrekten `Grundlagen`. Der Originaldateiname bleibt erhalten, damit das bereitgestellte Archiv eindeutig zugeordnet werden kann.

---

## 🧱 Projektstruktur

```text
01_Grunlagen_WinCC_Unified
├── PLC_1
│   └── CPU 1516F-3 PN/DP
├── HMI_1
│   └── MTP700 Unified Comfort
└── HMI_2
    └── TP700 Comfort
```

Das sind die aus dem Archiv bzw. den Geräteauswahlscreenshots identifizierbaren Projektgeräte. Detaillierte Bild-/Variablentabellen, vollständige Kommunikationsparameter und die Ausführung der Runtime werden hier nicht als geprüft dargestellt.

---

## 🖥️ HMI 1 – MTP700 Unified Comfort

![Geräteauswahl für HMI_1: MTP700 Unified Comfort](docs/Bilder/01_MTP700_Unified_Comfort_HMI1.png)

*Abbildung 1: Gerätekatalog in TIA Portal V17; Auswahl von `HMI_1` unter „SIMATIC Unified Comfort Panel → 7\" Display → MTP700 Unified Comfort“.*

Das **MTP700 Unified Comfort** gehört zur **SIMATIC-Unified-Gerätefamilie**. In der Projektierung wird es als `HMI_1` angelegt. Die im Screenshot gewählte Version ist **17.0.1**.

### Projektierungsaspekte

- Gerätekonfiguration und Schnittstellen prüfen.
- Ethernet-/PROFINET-Schnittstelle passend zur SPS-Verbindung einrichten.
- HMI-Verbindung zur projektierten S7-1500 anlegen beziehungsweise überprüfen.
- Relevante HMI-Variablen mit SPS-Variablen verbinden.
- Runtime-Projekt übersetzen und anschließend die Simulation bzw. Übertragung vorbereiten.

**Hinweis:** Diese Punkte sind die für den vollständigen Verbindungstest erforderlichen Arbeitsschritte. Die Screenshots belegen nicht, dass alle Schritte bereits erfolgreich getestet wurden.

---

## 🖥️ HMI 2 – TP700 Comfort

![Geräteauswahl für HMI_2: TP700 Comfort](docs/Bilder/02_TP700_Comfort_HMI2.png)

*Abbildung 2: Geräteauswahl für `HMI_2` unter „SIMATIC Comfort Panel → 7\" Display → TP700 Comfort“, Version 17.0.0.*

Als zweites Bediengerät ist ein **TP700 Comfort** aus der klassischen Comfort-Panel-Familie projektiert. Damit können Unterschiede zwischen den beiden Gerätegenerationen nachvollzogen werden.

| Merkmal | `HMI_1` | `HMI_2` |
|---|---|---|
| Gerät | MTP700 Unified Comfort | TP700 Comfort |
| Gerätefamilie | SIMATIC Unified Comfort Panel | SIMATIC Comfort Panel |
| Engineering | WinCC Unified | Klassische WinCC-Comfort-Projektierung |
| Version in der Auswahl | 17.0.1 | 17.0.0 |
| Zweck im Projekt | Unified-HMI und Runtime-Ladeprüfung | Vergleichs- bzw. zweites HMI-Gerät |

**Wichtig:** Ein TP700 Comfort ist **kein Unified Comfort Panel**. HMI-Bilder und Funktionen sind daher nicht automatisch ohne Anpassungen zwischen den Geräten austauschbar.

---

## 🚀 WinCC Unified – Runtime im Simulationsmodus laden

![TIA Portal: HMI-Runtime-Ladevorschau für HMI_1](docs/Bilder/03_WinCC_Unified_Runtime_Ladevorschau.png)

*Abbildung 3: „Vorschau Laden – Vor dem Laden überprüfen“ für `HMI_1`.*

Das dritte Bild zeigt die vorbereiteten Einstellungen für den Runtime-Ladevorgang. In der Übersicht steht `HMI_1` auf **„Bereit für den Ladevorgang“**; als Zielaktion ist **`HMI_RT_1` laden** angegeben.

| Bereich | Einstellung / Anzeige im Screenshot |
|---|---|
| Ziel | `HMI_1` |
| Simulationsmodus | **Runtime im Simulationsmodus laden** |
| Runtime laden | **Runtime stoppen und komplett laden** |
| Runtime-Start | **Runtime nach dem Laden starten** |
| Runtime-Werte | Ausgewählte bestehende Werte beibehalten |
| Aktuelle Variablenwerte und anstehende Meldungen | **Beibehalten aktiviert** |
| Aktuelle Benutzerverwaltungsdaten | **Beibehalten nicht aktiviert** |
| Archive zurücksetzen | **Kein Rücksetzen** |
| Übertragung | **Unverschlüsselte Übertragung** – Warnhinweis vorhanden |

### Welche Bedeutung haben die markierten Optionen?

**1. Aktuelle Variablenwerte und Meldungen beibehalten**

Wenn die Option aktiv ist, sollen vorhandene Runtime-Werte und anstehende Meldungen beim Laden nicht einfach durch Startwerte überschrieben werden. Ob und welche Werte erhalten bleiben, hängt von der jeweiligen Runtime-Konfiguration ab.

**2. Aktuelle Benutzerverwaltungsdaten beibehalten**

Diese Option ist im Screenshot **nicht angehakt**. Damit sollte vor dem Laden geprüft werden, welche Benutzer- und Rechtekonfiguration nach dem Ladevorgang verwendet wird. Gerade bei bereits eingerichteten Benutzerkonten können geänderte bzw. zurückgesetzte Daten relevant sein.

**3. Archive nicht zurücksetzen**

Im Screenshot ist für Archive **„Kein Rücksetzen“** eingestellt. Das ist von der Option für Benutzerverwaltungsdaten zu unterscheiden.

**4. Unverschlüsselte Übertragung**

Die Ladeprüfung weist auf eine **unverschlüsselte Übertragung** hin. Bei produktiven Maschinen und Netzen sollte eine abgesicherte, zur eingesetzten Geräte-/Runtime-Version passende Übertragungsart verwendet werden. Die Warnung ist nicht mit einer erfolgreich getesteten sicheren Kommunikation gleichzusetzen.

---

## 🔌 HMI-SPS-Kommunikation – Vorgehen

Für einen vollständigen Kommunikationstest zwischen der S7-1500 und der jeweiligen HMI gelten folgende Prüfschritte:

1. **Hardwarekonfiguration:** CPU und HMI-Gerät in TIA Portal öffnen.
2. **Netzwerk:** Ethernet-/PROFINET-Schnittstellen konfigurieren und die logische Netzwerkzuordnung prüfen.
3. **HMI-Verbindung:** Eine passende S7-Verbindung zwischen HMI und `PLC_1` festlegen.
4. **Variablen:** Mindestens eine SPS-Testvariable anlegen und als externe HMI-Variable referenzieren.
5. **HMI-Bild:** Ein geeignetes Anzeige-/Eingabeobjekt mit der HMI-Variablen verbinden.
6. **Übersetzen:** PLC- und HMI-Projekt prüfen und übersetzen.
7. **Simulation:** Eine zur CPU- und TIA-Version passende SPS-Simulation starten; danach Unified Runtime laden bzw. starten.
8. **Online-Test:** Testvariable in der SPS ändern und die Aktualisierung im HMI überprüfen.
9. **Diagnose:** Bei fehlender Verbindung die HMI-Verbindungsdiagnose, SPS-Erreichbarkeit, PG/PC-Schnittstelle und Runtime-Meldungen kontrollieren.

Bei Einsatz von **S7-PLCSIM** muss die Kommunikationsschnittstelle der jeweiligen Installation entsprechen. Die Einstellung `S7ONLINE` bzw. die verfügbaren PLCSIM-Zugangspunkte können dabei relevant sein, sind aber **keine universell gültigen, aus diesem Screenshot nachgewiesenen Konfigurationswerte**.

### Typische Fehlerquellen

| Problem | Zu überprüfender Punkt |
|---|---|
| HMI zeigt keine aktuellen SPS-Werte | HMI-Verbindung, Adresse, SPS-Variablenzuordnung |
| HMI-Werte bleiben unverändert | SPS läuft nicht, falscher Zugangspunkt, Variablen nicht aktualisiert |
| Runtime kann nicht geladen werden | Ziel-/Simulationsauswahl, Versionskompatibilität, Runtime-Dienste |
| Projektierung zeigt falschen Gerätetyp | MTP700 Unified Comfort und TP700 Comfort nicht verwechseln |
| Benutzerdaten fehlen nach Laden | Option zum Beibehalten der Benutzerverwaltungsdaten prüfen |
| Warnung zu unverschlüsselter Übertragung | Gesicherten Übertragungsweg und Netzwerkschutz prüfen |

---

## 🧪 Nachweise und Projektstatus

Die bereitgestellten Unterlagen bestätigen:

- Das Archiv enthält die Steuerung `PLC_1` mit einer **CPU 1516F-3 PN/DP**.
- Die beiden Geräte `HMI_1` (**MTP700 Unified Comfort**) und `HMI_2` (**TP700 Comfort**) sind im Projektarchiv vorhanden.
- Die Screenshots dokumentieren die Auswahl beider Gerätetypen in TIA Portal V17.
- Der dritte Screenshot zeigt die **Ladevorschau für `HMI_1`** einschließlich Simulations- und Laufzeiteinstellungen.

**Nicht allein durch die Unterlagen belegt:** Eine vollständige erfolgreiche Runtime-Übertragung, die tatsächlich aufgebaute Online-HMI-SPS-Verbindung, ein verifiziertes Bedienbild mit Live-Daten sowie ein durchgeführter Hardware-Abnahmetest.


---

## 📚 Lerninhalte

`SIMATIC S7-1500` · `TIA Portal V17` · `WinCC Unified` · `MTP700 Unified Comfort` · `TP700 Comfort` · `HMI-Kommunikation` · `HMI-Runtime-Simulation` · `HMI-Variablen` · `Ladevorschau` · `Benutzerverwaltung` · `Archivierung` · `Verbindungsdiagnose`

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Technische Projektdokumentation auf Grundlage des TIA-Portal-V17-Projektarchivs und der drei mitgelieferten Screenshots.*
