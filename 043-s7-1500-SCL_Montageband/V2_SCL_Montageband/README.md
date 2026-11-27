# 🚀 SCL-Montagebandsteuerung – Version 2 (Siemens S7-1500)

**Förderbandsteuerung mit wählbarer Kartongröße (4/6 Produkte), Lichtschranke, Produktzählung, BCD-Anzeige und WinCC-Visualisierung**

## 📌 Übersicht

Dieses Projekt erweitert die erste Version einer **Montage- bzw. Förderbandsteuerung** auf einer Siemens **SIMATIC S7-1500 (CPU 1516F-3 PN/DP)**. Die Ablauflogik ist überwiegend in **SCL (Structured Control Language)** implementiert; das zyklische Hauptprogramm `OB1` verwendet FUP. Die Bedienung und Visualisierung erfolgen über eine projektierte **WinCC Runtime Advanced**-Oberfläche.

Die wesentliche Neuerung ist die **umschaltbare Kartongröße**: Über den HMI-Schalter `S5` kann zwischen **4 und 6 Produkten pro Karton** gewählt werden. Die Lichtschranke `LS1` zählt eintreffende Produkte; bei erreichter Sollmenge stoppt die Anlage. Ein numerisches Ausgabefeld zeigt den Produktzähler an. Zusätzlich wurden sechs interne Belegungsmerker (`Box_1` bis `Box_6`) für die Kartondarstellung ergänzt.

> **Version 2:** Die README basiert auf der bereitgestellten TIA-Portal-Projektdokumentation (141 Seiten) und dem WinCC-Screenshot. Die enthaltene `.zap17`-Datei ist das originale Projektarchiv. Ein erneuter Online-/Hardware-Abnahmetest wurde nicht durchgeführt.

---

## ⚙️ Verwendete Technologien

| Komponente | Beschreibung |
| --- | --- |
| Steuerung | SIMATIC S7-1500 – **CPU 1516F-3 PN/DP** (6ES7 516-3FN01-0AB0) |
| CPU-Firmware in der Projektierung | V2.9 |
| Engineering | **TIA Portal V17** |
| Programmiersprachen | **SCL** (FB1 und FC2), **FUP** (OB1) |
| Visualisierung | **SIMATIC PC-Station mit WinCC Runtime Advanced**, `HMI_RT_1` |
| Hauptsteuerung | `Ontageband [FB1]` |
| Produktzähler | IEC-Zähler `CTU_INT`, dynamischer Sollwert `PV := #S_SollAnzahl` |
| Flankenerkennung | `R_TRIG` auf `HMI_Vis.LS1` |
| Blinkfunktion | Zwei `TP_TIME`-Instanzen mit jeweils `T#500ms` |
| Bandfreigabe | `Band` (`%A0.4`) |
| Kartonauswahl | `S5 = FALSE` → 4 Produkte; `S5 = TRUE` → 6 Produkte |
| Numerische Anzeige | `HMI_Vis.BCD_Anzeige` (`WORD`) |

Die CPU ist zwar eine **F-CPU**, doch die F-Aktivierung ist laut Projektkonfiguration **deaktiviert**. Das Projekt ist kein Nachweis einer sicherheitsgerichteten Förderbandabschaltung.

## ✨ Erweiterungen gegenüber Version 1

| Merkmal | Version 1 | Version 2 |
| --- | --- | --- |
| Kartongröße | 4 Produkte, fester Zählervorgabewert | **4 oder 6 Produkte**, wählbar über `S5` |
| Zähler-Preset | `PV := 4` | `PV := #S_SollAnzahl` |
| Auswahlvariable | Nicht vorhanden | `S_SollAnzahl : INT` |
| Anzeige des Produktzählstands | Keine separate `BCD_Anzeige` im ursprünglichen `FB1` | **`BCD_Anzeige : WORD`** |
| Kartonbelegung | Keine `Box_1`–`Box_6` in `FB1` | **Sechs Belegungsmerker** mit Grenzwertabfragen |
| HMI-Oberfläche | Förderband, Taster, Lichtschranke, Leuchten | Zusätzlich **S5-Auswahlschalter und Kartondarstellung** |
| Bewegungszähler | Vorhanden über `FC2` | Weiterhin vorhanden |

Die übrige Grundfunktion – Start, Stoppen an der Lichtschranke, Reset und Leuchtensteuerung – wird aus V1 weiterverwendet.

## 🎯 Funktionsumfang

- **Start des Förderbands** über `S1`, `S2` oder `S3`, solange der gewählte Karton noch nicht voll ist.
- **Automatisches Stoppen** des Bandes, wenn `LS1` ein aktives Signal liefert.
- **Erkennen steigender Flanken** an `LS1` durch `R_TRIG`, um ein Produkt nur einmal zu zählen.
- **Dynamische Sollmenge:** `S5` wählt zwischen vier und sechs Produkten.
- **Karton-voll-Erkennung** über den IEC-Aufwärtszähler `CTU_INT`.
- **Reset über `S4`** zum Rücksetzen des Produktzählers.
- **Numerische Anzeige des Zählerstands** über `HMI_Vis.BCD_Anzeige`.
- **Kartonbelegungsmerker** `Box_1` bis `Box_6` zur Anzeige bereits gezählter Produkte.
- **Lampensteuerung** über die Anzeigevariablen `H1` bis `H4` und ein intern erzeugtes Blinksignal.
- **Zusätzliche Bewegungsanzeige** durch die separate Zählung in `FC2`.

## 🧱 SPS-Programmstruktur

| Baustein | Sprache | Aufgabe |
| --- | --- | --- |
| `Main [OB1]` | FUP | Zyklischer Aufruf von `Ontageband [FB1]` und `Baustein_2 [FC2]` |
| `Ontageband [FB1]` | **SCL** | Auswahl der Kartongröße, Produktzählung, Bandsteuerung, Leuchten und Belegungsmerker |
| `Ontageband_DB [DB1]` | DB | Instanzdaten für `FB1`, einschließlich `S_SollAnzahl` und `Box_1` bis `Box_6` |
| `HMI_Vis [DB2]` | DB | HMI-Schnittstelle für `S1`–`S5`, `LS1`, `H1`–`H4`, `Bewegung` und `BCD_Anzeige` |
| `Baustein_2 [FC2]` | **SCL** | Getrennte Bewegungszählung über `Band` und `Clock_10Hz` |
| `Baustein_1 [FC1]` | FUP | Zusätzlich vorhandener Zählerbaustein; im dokumentierten `OB1` nicht aufgerufen |

**Wichtig:** Der Baustein heißt im Originalprojekt **`Ontageband`** (ohne führendes „M“). Dieser Originalname wurde in der Dokumentation nicht eigenmächtig verändert.

## 🔁 Ablaufbeschreibung

```text
                  Start: S1 / S2 / S3
                          │
                          ▼
                  Kartongröße auswählen
                    über HMI-Schalter S5
                      │           │
                 S5 = FALSE   S5 = TRUE
                      │           │
                   PV = 4       PV = 6
                      └─────┬─────┘
                            ▼
                    Karton schon voll?
                        │       │
                       Ja      Nein
                        │       │
                 Start gesperrt ▼
                            Band EIN
                               │
                               ▼
                          LS1 aktiv?
                          │       │
                         Nein     Ja
                          │       │
                          └─▶   Band AUS
                                  │
                                  ▼
                         Neue steigende Flanke?
                                  │
                                  ▼
                            Produktzähler +1
                                  │
                                  ▼
                          Zählwert >= 4 / 6?
                             │        │
                            Nein      Ja
                             │        │
                      Neuer Start     ▼
                                   Karton voll
                                   Band bleibt AUS
                                        │
                                   Reset mit S4
                                        │
                                   Zähler = 0
```

## 🧠 SCL-Steuerungslogik

### 1. Kartongröße auswählen (`S5`)

Der HMI-Schalter `S5` entscheidet über die Anzahl der Produkte, die in einen Karton geladen werden sollen. Die tatsächliche Implementierung in `FB1` lautet:

```scl
IF "HMI_Vis".S5 THEN
    #S_SollAnzahl := 6;
ELSE
    #S_SollAnzahl := 4;
END_IF;
```

Damit ändert sich die Zählervorgabe ohne Änderungen am Funktionsbaustein.

![SCL – Kartongröße auswählen](docs/images/scl_kartongroesse_s5.png)

*Abbildung: SCL-Code zur Auswahl der Kartongröße, TIA-Portal-Dokumentation S. 14.*

### 2. Produktzählung mit `R_TRIG` und `CTU_INT`

Die Lichtschranke liefert ein boolesches Signal. `R_TRIG` erzeugt einen Zählimpuls ausschließlich bei einer steigenden Flanke; `S4` setzt den Zähler zurück. Das Zähler-Preset hängt von `S5` ab.

```scl
#R_TRIG_Instance(CLK := "HMI_Vis".LS1);

#IEC_Counter_0_Instance(
    CU := #R_TRIG_Instance.Q,
    R  := "HMI_Vis".S4,
    PV := #S_SollAnzahl,
    Q  => #S_ZählwertGleichPV,
    CV => #S_AktuellerZählwert
);
```

- `CU`: positive Flanke von `LS1` → Produkt wird gezählt.
- `R`: Reset durch `S4`.
- `PV`: eingestellte Kartonkapazität (4 oder 6).
- `CV`: aktueller Produktzählerstand.
- `Q`: Karton-voll-Signal, wenn die Zählervorgabe erreicht ist.

### 3. Zählerstand als BCD-Wert für die HMI

Die Zählvariable wird in das HMI-Datenwort übernommen:

```scl
"HMI_Vis".BCD_Anzeige := INT_TO_WORD(#S_AktuellerZählwert);
```

Für einstellige Werte von **0 bis 6** entspricht die hexadezimale Ziffernfolge auch einer gültigen einstelligen BCD-Darstellung. Eine allgemeine Umwandlung von größeren Ganzzahlen in gepacktes BCD ist diese Anweisung **nicht**.

![SCL – Produktzähler und BCD-Übergabe](docs/images/scl_produktzaehler_bcd.png)

*Abbildung: Flankenzählung, dynamischer Zählervorgabewert und Übergabe an die Anzeige, TIA-Portal-Dokumentation S. 15.*

### 4. Starten und Stoppen des Förderbands

Die Starttaster sind gleichberechtigt. Das Band startet nur, wenn der Zähler die eingestellte Sollmenge noch nicht erreicht hat.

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

Der Bandstopp durch `LS1` und der Stopp bei vollem Karton stehen im SCL-Code nach der Startbedingung. Dadurch haben sie im jeweiligen SPS-Zyklus Vorrang gegenüber einem gleichzeitig aktiven Startsignal.

### 5. Statusleuchten und Blinksignal

Zwei IEC-Timer mit jeweils `T#500ms` erzeugen im Funktionsbaustein das Blinksignal `S_Blink`. Im dokumentierten SCL-Code gilt:

| Zustand | H1 | H2 | H3 | H4 |
| --- | --- | --- | --- | --- |
| Gewählte Kartonkapazität erreicht | Dauerlicht | Dauerlicht | Dauerlicht | Blinksignal `S_Blink` |
| Band läuft, Karton nicht voll | Blinkt | Blinkt | Blinkt | Im `ELSIF`-Zweig keine neue Zuweisung |
| Band steht, Karton nicht voll | AUS | AUS | AUS | AUS |

> Die Quelltextkommentare nennen teilweise „H1–H4 Dauerlicht“ bzw. „H1–H4 blinken“. Die tatsächliche Zuweisung für `H4` verwendet im Voll-Zustand `S_Blink`; im Band-läuft-Zweig ist die Zuweisung auskommentiert. Die Tabelle gibt die **implementierte** Logik wieder.

### 6. Belegungsanzeige mit `Box_1` bis `Box_6`

Sechs interne BOOL-Variablen repräsentieren die erreichte Produktanzahl. Bei einem Sechser-Karton werden sämtliche sechs Merker anhand des Zählerstands aktualisiert:

```scl
IF "HMI_Vis".S5 THEN
    // Großer Karton = 6 Produkte
    #Box_1 := #S_AktuellerZählwert >= 1;
    #Box_2 := #S_AktuellerZählwert >= 2;
    #Box_3 := #S_AktuellerZählwert >= 3;
    #Box_4 := #S_AktuellerZählwert >= 4;
    #Box_5 := #S_AktuellerZählwert >= 5;
    #Box_6 := #S_AktuellerZählwert >= 6;
ELSE
    // Kleiner Karton = 4 Produkte
    #Box_1 := #S_AktuellerZählwert >= 1;
    #Box_2 := #S_AktuellerZählwert >= 2;
    #Box_3 := #S_AktuellerZählwert >= 3;
    #Box_4 := #S_AktuellerZählwert >= 4;
END_IF;
```

![SCL – Kartonbelegung mit sechs BOOL-Variablen](docs/images/scl_kartonbelegung_box1_bis_box6.png)

*Abbildung: Berechnung der internen Belegungsmerker, TIA-Portal-Dokumentation S. 16.*

**Technischer Hinweis:** Im Originalcode ist die Zuweisung `#Box_5 := FALSE` und `#Box_6 := FALSE` für den Vierer-Karton **auskommentiert**. Beim Umschalten von sechs auf vier können deshalb die beiden zuvor gesetzten Merker erhalten bleiben. Das ist bei einer Weiterentwicklung zu beachten.

### 7. Separater Bewegungszähler (`FC2`)

Die aus V1 übernommene Bewegungsanzeige verwendet einen weiteren IEC-Zähler. Sie ist vom Produktzähler in `FB1` zu unterscheiden.

```scl
"IEC_Counter_0_DB_1".CTU(
    CU := "Band" AND "Clock_10Hz",
    R  := "HMI_Vis".LS1,
    PV := 25,
    CV => "HMI_Vis".Bewegung
);
```

Der Taktmerker `Clock_10Hz` (`%M0.0`) dient hier zur Fortschreibung der HMI-Bewegungsvariable, solange das Band läuft.

## 🖥️ WinCC Runtime Advanced – Bedienoberfläche

![WinCC Runtime Advanced – SCL-Montageband V2](docs/images/montageband_wincc_runtime_v2.png)

*Abbildung: bereitgestellte WinCC-Visualisierung von Version 2 mit S1–S5, LS1, H1–H4, Zählerfeld und zusätzlicher Kartonanzeige.*

Die im Projekt konfigurierte HMI ist `HMI_RT_1 [WinCC RT Advanced]` auf `PC-System_1`. Als Startbild wird `Bild_2` verwendet.

### Bedienelemente

| Element | Funktion |
| --- | --- |
| `S1`, `S2`, `S3` | Starttaster für das Förderband |
| `LS1` | Lichtschrankensignal zur Erkennung von Produkten |
| `S4` | Reset des Produktzählers |
| **`S5`** | **Umschalter für vier oder sechs Produkte**; HMI-Beschriftung „4“/„6“ |
| `H1`, `H2`, `H3` | Statusleuchten für Band-/Karton-Zustände |
| `H4` | Zusätzliche, im Voll-Zustand blinkende Anzeige |
| Numerisches Feld | Anzeige des aktuellen Produktzählstands |
| Kartondarstellung rechts | Grafische Darstellung der Kartonbelegung über dynamisierte Felder |

### Wichtige HMI-Variablen aus `HMI_Vis [DB2]`

| Variable | Typ | Bedeutung |
| --- | --- | --- |
| `S1`, `S2`, `S3` | `BOOL` | Startbefehle |
| `S4` | `BOOL` | Zähler zurücksetzen |
| **`S5`** | `BOOL` | Kartongröße auswählen (4/6) |
| `LS1` | `BOOL` | Lichtschranke |
| `H1` bis `H4` | `BOOL` | Leuchtenanzeige |
| `Bewegung` | `INT` | Bewegungszähler aus `FC2` |
| **`BCD_Anzeige`** | `WORD` | Numerischer Produktzählerstand |

Das HMI verwendet außerdem Belegungsvariablen des Instanz-DBs zur farblichen Darstellung der Kartonpositionen.

### PLC-Ein-/Ausgänge in der Standard-Variablentabelle

| PLC-Variable | Adresse | Beschreibung |
| --- | --- | --- |
| `S1` | `%E0.0` | Eingang S1 |
| `S2` | `%E0.1` | Eingang S2 |
| `S3` | `%E0.2` | Eingang S3 |
| `S4` | `%E0.3` | Eingang S4 |
| `S5` | `%E0.4` | Eingang S5 |
| `LS1` | `%E0.6` | Lichtschranke |
| `H1` | `%A0.0` | Ausgang H1 |
| `H2` | `%A0.1` | Ausgang H2 |
| `H3` | `%A0.2` | Ausgang H3 |
| `H4` | `%A0.3` | Ausgang H4 |
| `Band` | `%A0.4` | Bandfreigabe |
| `Clock_10Hz` | `%M0.0` | Taktmerker für `FC2` |

**Hinweis zur Adressierung:** Die SCL-Hauptlogik greift auf `HMI_Vis`-Variablen im DB zu. Gleichnamige globale PLC-Variablen mit `%E`-/`%A`-Adressen sind nicht automatisch dieselben Speicherstellen. Eine zusätzliche Kopplung zwischen physikalischen Eingängen und HMI-Bits muss gesondert geprüft werden.

## ▶️ Projekt öffnen und in Betrieb nehmen

1. **TIA Portal V17** starten.
2. **Projekt → Dearchivieren** auswählen.
3. Das Archiv `A03_SCL_Montageband_SCL_V2_260925_20260928_1245.zap17` öffnen.
4. In der Station `PLC_1` die Bausteine `Main [OB1]`, `Ontageband [FB1]`, `Baustein_2 [FC2]` und `HMI_Vis [DB2]` prüfen.
5. Unter `PC-System_1` die Visualisierung `HMI_RT_1` mit `Bild_2` öffnen.
6. Hardware- und HMI-Verbindung an die lokale Testumgebung anpassen.
7. Bei einer SPS-Simulation die Schnittstelle zu **S7-PLCSIM V17** konfigurieren und die Signale kontrolliert testen.

> Das Projektarchiv wurde als ZIP-Container auf Lesbarkeit geprüft. Eine erneute Kompilierung, Übertragung auf die CPU oder Ausführung in WinCC Runtime Advanced wurde für diese README-Erstellung nicht durchgeführt.

## 🧪 Empfohlene Prüffälle

| Test | Erwartetes Verhalten laut SCL-Programm |
| --- | --- |
| `S5 = FALSE`, vier steigende Flanken an `LS1` | Zähler erreicht 4, Karton wird als voll erkannt |
| `S5 = TRUE`, sechs steigende Flanken an `LS1` | Zähler erreicht 6, Karton wird als voll erkannt |
| `S1`, `S2` oder `S3` bei noch nicht vollem Karton | `Band = TRUE` |
| `LS1` aktiv | `Band = FALSE` |
| `LS1` bleibt dauerhaft aktiv | Keine weitere Zählung ohne neue steigende Flanke |
| Kartonkapazität erreicht | `Band = FALSE`, Start wird blockiert |
| `S4` betätigt | Produktzähler wird zurückgesetzt |
| Karton voll | `H1`–`H3` dauerhaft ein, `H4` mit Blinksignal |
| Umschalten von sechs auf vier während des Betriebs | Zählervorgabe ändert sich sofort; Verhalten von `Box_5`/`Box_6` gesondert prüfen |

Die Tabelle beschreibt das aus dem Programm abgeleitete Verhalten, **keinen bereits protokollierten Abnahmetest**. Für einen reproduzierbaren Ablauf sollte die Kartongröße vor Beginn eines neuen Kartons gewählt und der Zähler bei Bedarf zurückgesetzt werden.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
| --- | --- |
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

*Lern- und Demonstrationsprojekt zur Ablaufsteuerung, SCL-Programmierung und HMI-Visualisierung mit Siemens TIA Portal V17.*
