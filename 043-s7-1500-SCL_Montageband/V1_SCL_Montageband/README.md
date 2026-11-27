# 🚀 SCL-Montagebandsteuerung – Version 1 (Siemens S7-1500)

**Förderbandsteuerung mit Produktzählung, Lichtschranke, Blinkleuchten und WinCC-Visualisierung**

## 📌 Übersicht

Dieses Projekt zeigt die Programmierung einer vereinfachten **Montage- bzw. Förderbandanlage** mit einer Siemens **S7-1500 (CPU 1516F-3 PN/DP)** in **TIA Portal V17**. Die eigentliche Ablaufsteuerung wurde in **SCL (Structured Control Language)** realisiert. Über eine **WinCC Runtime Advanced**-Visualisierung lassen sich Starttaster, Lichtschranke, Statusleuchten und eine Bewegungsanzeige darstellen.

Die Anlage transportiert Produkte zu einer Lichtschranke (`LS1`). Jedes neu erkannte Produkt wird gezählt. Sobald **vier Produkte** erfasst wurden, gilt der Karton als voll und das Förderband bleibt abgeschaltet, bis der Zähler zurückgesetzt und erneut gestartet wird.

> **Version 1:** Dies ist die erste Projektfassung. Sie liegt zusammen mit einer späteren Version 2 im Repository `043-s7-1500-SCL_Montageband` vor bzw. ist dafür vorgesehen. Aussagen zu Unterschieden oder Verbesserungen von V2 werden erst nach deren Prüfung getroffen.

---

## ⚙️ Verwendete Technologien

| Komponente | Beschreibung |
| --- | --- |
| SPS | Siemens SIMATIC S7-1500, CPU 1516F-3 PN/DP |
| Engineering | TIA Portal V17 |
| SPS-Programmierung | **SCL** (FB1 und FC2), **FUP** (OB1) |
| HMI | WinCC Runtime Advanced auf einer SIMATIC PC-Station |
| Simulation | Mitgeliefertes **S7-PLCSIM-V17**-Simulationsprojekt |
| Produktzähler | IEC-Zähler `CTU_INT`, Sollwert `PV := 4` |
| Flankenerkennung | `R_TRIG` für das Lichtschrankensignal |
| Zeitfunktionen | Zwei `TP_TIME`-Instanzen mit jeweils `T#500ms` |
| Förderband-Ausgang | `Band` (`%A0.4`) |

Die konfigurierte CPU ist eine fehlersichere CPU vom Typ *F*, jedoch ist die **F-Aktivierung im dokumentierten Projekt deaktiviert**. Eine sicherheitsgerichtete Bandabschaltung wird hier nicht beansprucht.

## 🎯 Funktionen

- **Bandstart** durch einen der Taster `S1`, `S2` oder `S3`, solange der Karton nicht voll ist.
- **Automatischer Bandstopp**, sobald `LS1` ein aktives Signal meldet.
- **Flankengesteuerte Produktzählung** mit `R_TRIG` und `CTU_INT`: eine steigende Flanke von `LS1` erhöht den Zähler um eins.
- **Karton-voll-Erkennung nach vier Produkten** mit gesperrtem Wiederanlauf bis zum Zählerrücksetzen.
- **Reset über `S4`**, um den Produktzähler zurückzusetzen.
- **Statusanzeige über H1–H4** mit unterschiedlichen Leucht- und Blinkzuständen.
- **Separate Bewegungsanzeige** im HMI, erzeugt über einen zweiten Zähler im Baustein `FC2`.

## 🧱 SPS-Programmstruktur

| Baustein | Sprache | Aufgabe |
| --- | --- | --- |
| `Main [OB1]` | FUP | Zyklischer Aufruf von `Ontageband [FB1]` und `Baustein_2 [FC2]` |
| `Ontageband [FB1]` | **SCL** | Hauptablauf: Bandstart/-stopp, Produktzählung und Leuchtensteuerung |
| `Ontageband_DB [DB1]` | DB | Instanzdaten für `FB1`, darunter Zähler-, Flanken- und Timerzustände |
| `HMI_Vis [DB2]` | DB | Austausch von Bedien- und Anzeigesignalen mit der HMI |
| `Baustein_2 [FC2]` | **SCL** | Zusätzliche Bewegungszählung für `HMI_Vis.Bewegung` |
| `Baustein_1 [FC1]` | FUP | Im Projekt vorhandener weiterer Zählerbaustein; im dokumentierten `OB1` **nicht aufgerufen** |

**Hinweis zu Bausteinnamen:** Die Originalbezeichnung `Ontageband` (ohne „M“) wird im TIA-Projekt übernommen, damit die Verweise auf die Dateien und Bausteine stimmen.

### Ablaufübersicht

```text
            S1 / S2 / S3 betätigen
                     │
                     ▼
             Karton voll (4)?
              │          │
             Ja         Nein
              │          │
        Start gesperrt   ▼
                      Band EIN
                         │
                         ▼
                    LS1 aktiv?
                     │      │
                    Nein    Ja
                     │      │
                   weiter   ▼
                         Band AUS
                            │
                            ▼
                     Steigende Flanke
                        an LS1?
                            │
                            ▼
                      Zähler + 1
                            │
                            ▼
                       4 erreicht?
                       │        │
                      Nein      Ja
                       │        │
                Erneut starten   ▼
                             Karton voll
                             Band bleibt AUS
                                  │
                            S4 (Reset)
                                  │
                             Zähler = 0
```

## 🧠 SCL-Steuerungslogik

### 1. Produktzählung mit steigender Flanke

Die Zählung erfolgt ausschließlich auf der **positiven Flanke** von `LS1`. Dadurch wird ein über mehrere SPS-Zyklen anstehendes Signal nur einmal gezählt.

```scl
#R_TRIG_Instance(CLK := "HMI_Vis".LS1);

#IEC_Counter_0_Instance(
    CU := #R_TRIG_Instance.Q,
    R  := "HMI_Vis".S4,
    PV := 4,
    Q  => #S_ZählwertGleichPV,
    CV => #S_AktuellerZählwert
);
```

### 2. Starten und Stoppen des Förderbands

Die drei Starttaster wirken gleichberechtigt. Das Band darf nur starten, wenn der Zähler den Grenzwert noch nicht erreicht hat.

```scl
IF ("HMI_Vis".S1 OR "HMI_Vis".S2 OR "HMI_Vis".S3)
   AND NOT #S_ZählwertGleichPV THEN
    "Band" := TRUE;
END_IF;

IF "HMI_Vis".LS1 THEN
    "Band" := FALSE;
END_IF;

IF #S_ZählwertGleichPV THEN
    "Band" := FALSE;
END_IF;
```

Die Abfragen stehen im ursprünglichen Funktionsbaustein nacheinander. **LS1 und „Karton voll“ haben dadurch Vorrang vor den Starttastern**, auch wenn im selben Zyklus ein Startsignal anliegt.

### 3. Blinksignal und Leuchtensteuerung

Zwei IEC-Impulstimer werden mit `T#500ms` verschaltet. Der Ausgang des ersten Timers (`S_Timer1`) dient als internes Blinksignal `S_Blink`.

Die **tatsächlich implementierte** Zuordnung lautet:

| Betriebszustand | H1 | H2 | H3 | H4 |
| --- | --- | --- | --- | --- |
| Karton voll (`CV ≥ 4`) | EIN | EIN | EIN | Blinkt |
| Band läuft | Blinkt | Blinkt | Blinkt | Im entsprechenden `ELSIF`-Zweig **keine Zuweisung** |
| Band steht, Karton nicht voll | AUS | AUS | AUS | AUS |

**Wichtig:** Im Quelltext wird bei „Karton voll“ zwar „H1–H4 zeigen Dauerlicht“ kommentiert, tatsächlich blinkt `H4`, weil es `S_Blink` zugewiesen wird. Auch die H4-Zuweisung im Zweig „Band läuft“ ist auskommentiert. Die Tabelle folgt der **implementierten Logik**, nicht nur den Kommentaren.

![SCL-Quelltext der Förderbandsteuerung](docs/images/scl_steuerlogik_fb1.png)

*Auszug aus der automatischen TIA-Portal-Dokumentation, Seite 15.*

### 4. Bewegungsanzeige mit FC2

Im zusätzlich aufgerufenen `Baustein_2 [FC2]` wird `HMI_Vis.Bewegung` über einen separaten IEC-Zähler aktualisiert. Der Zählimpuls basiert auf `Band AND Clock_10Hz`; bei `LS1` erfolgt der Reset. In diesem Baustein ist `PV := 25` hinterlegt.

```scl
"IEC_Counter_0_DB_1".CTU(
    CU := "Band" AND "Clock_10Hz",
    R  := "HMI_Vis".LS1,
    PV := 25,
    CV => "HMI_Vis".Bewegung
);
```

Diese Bewegungszählung ist **nicht** mit dem vierteiligen Produktzähler in `FB1` zu verwechseln.

![Separater Bewegungszähler in SCL](docs/images/scl_bewegungszaehler_fc2.png)

*Auszug aus der Dokumentation, Seite 20.*

## 🕹️ HMI – Bedienung und Visualisierung

Die Bedienoberfläche zeigt das Förderband, drei Startstationen, die Lichtschranke `LS1`, die Anzeigeleuchten `H1` bis `H4`, den Reset-Taster `S4` und ein numerisches Anzeigefeld.

![WinCC Runtime Advanced – Montageband V1](docs/images/montageband_wincc_runtime_v1.png)

*Abbildung: Montageband-V1-Visualisierung aus WinCC Runtime Advanced.*

In der TIA-Portal-Projektierung ist die **SIMATIC PC-Station `PC-System_1` mit `HMI_RT_1 [WinCC RT Advanced]`** enthalten; das Startbild lautet `Bild_2`. Die HMI-Kommunikation zur Steuerung ist über `HMI_Verbindung_2` (SIMATIC S7-1500) vorgesehen.

### HMI-Variablen (`HMI_Vis [DB2]`)

| Variable | Typ | Bedeutung |
| --- | --- | --- |
| `S1`, `S2`, `S3` | BOOL | Startsignale des Förderbands |
| `S4` | BOOL | Reset des Produktzählers |
| `LS1` | BOOL | Lichtschrankensignal |
| `H1`, `H2`, `H3`, `H4` | BOOL | Anzeigen für den Anlagenzustand |
| `Bewegung` | INT | Bewegungs-/Positionsanzeige aus `FC2` |

Weitere Variablen (`S5` bis `S7`) sind im DB vorhanden, werden aber in der gezeigten Hauptlogik von `FB1` nicht genutzt.

### Wichtige PLC-Adressen

| PLC-Variable | Adresse | Beschreibung |
| --- | --- | --- |
| `S1` | `%E0.0` | Physischer/abgebildeter Eingang S1 |
| `S2` | `%E0.1` | Physischer/abgebildeter Eingang S2 |
| `S3` | `%E0.2` | Physischer/abgebildeter Eingang S3 |
| `S4` | `%E0.3` | Eingang S4 |
| `LS1` | `%E0.6` | Eingang für die Lichtschranke |
| `H1` | `%A0.0` | Ausgang H1 |
| `H2` | `%A0.1` | Ausgang H2 |
| `H3` | `%A0.2` | Ausgang H3 |
| `H4` | `%A0.3` | Ausgang H4 |
| `Band` | `%A0.4` | Förderbandfreigabe |
| `Clock_10Hz` | `%M0.0` | Taktmerker für den Bewegungszähler |

**Achtung:** Im dokumentierten SCL-Hauptbaustein werden die Signale aus `HMI_Vis [DB2]` verwendet. Die zusätzlich vorhandenen PLC-Variablen mit `%E`-/`%A`-Adressen sind **nicht automatisch identisch** mit den DB-Variablen. Eine etwaige physikalische Kopplung muss separat überprüft werden.

## ▶️ Projekt öffnen und simulieren

1. **TIA Portal V17** öffnen.
2. Unter **Projekt → Dearchivieren** die Datei `A01_SCL_ontageband_in_SCL_260923.zap17` auswählen.
3. Die SPS `PLC_1`, `Main [OB1]`, `Ontageband [FB1]` und die WinCC-Visualisierung öffnen.
4. Für die virtuelle SPS die mitgelieferte Datei `A01_SCL_Montageband_PLCSIM.zip` entpacken und das enthaltene PLCSIM-Projekt (`.sim17`) mit einer kompatiblen **S7-PLCSIM-V17**-Installation verwenden.
5. Die Verbindung zwischen WinCC Runtime Advanced und der simulierten SPS entsprechend der lokalen Netzwerkkonfiguration herstellen.
6. Den Prozess schrittweise testen: Start → LS1 → Zählerstand → vier Produkte → Startverriegelung → Reset.

> Die Dateien sind Originalprojektartefakte der bereitgestellten Version. Das erneute Öffnen, Laden, Kompilieren und Simulieren in TIA Portal wurde für diese README-Erstellung nicht durchgeführt.

## 🧪 Prüffälle für die Simulation

| Test | Erwartetes Verhalten gemäß SCL-Quelltext |
| --- | --- |
| S1 oder S2 oder S3, Zähler kleiner 4 | `Band = TRUE` |
| LS1 wird aktiv | `Band = FALSE` |
| Steigende Flanke an LS1 | Produktzähler wird um 1 erhöht |
| LS1 bleibt durchgehend aktiv | Kein erneutes Hochzählen ohne neue steigende Flanke |
| Vier Produkte wurden gezählt | `Band = FALSE`, Start wird blockiert |
| S4 wird betätigt | Produktzähler wird zurückgesetzt |
| Karton voll | H1, H2 und H3 leuchten, H4 blinkt |

Die Tabelle beschreibt **Sollverhalten aus dem Programm**; sie ist kein protokollierter Abnahmetest.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
| --- | --- |
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Lern- und Demonstrationsprojekt zur SPS-Programmierung mit SCL und zur WinCC-Visualisierung einer einfachen Förderbandanlage.*
