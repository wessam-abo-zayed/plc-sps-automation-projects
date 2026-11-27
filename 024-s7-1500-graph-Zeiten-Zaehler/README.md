# 🚀 S7-GRAPH – Zeit- und Zählerfunktionen (Siemens S7-1500)

## 📌 Projektübersicht

Dieses TIA-Portal-Projekt demonstriert die Umsetzung von **Zeit- und Zählerfunktionen in einer grafischen Ablaufsteuerung mit S7-GRAPH**. Die Anwendung wurde für eine **Siemens S7-1500 (CPU 1516F-3 PN/DP)** projektiert und zeigt, wie Schrittketten über zeitabhängige Aktionen, Transitionen und Zählerstände gesteuert werden.

Im Mittelpunkt stehen zwei GRAPH-Ketten: **„Zeiten“** und **„Zähler“**. Ergänzend werden ein IEC-Timer und ein separater Funktionsbaustein zur Bereitstellung eines Zählerwertes als `INT` verwendet.

---

## 🎯 Projektziele

- Aufbau und Ausführung von Schrittketten in **S7-GRAPH**.
- Vergleich verschiedener zeitabhängiger GRAPH-Aktionen.
- Verwendung von **Impulsverlängerung**, **speichernder Einschaltverzögerung** und **Ausschaltverzögerung**.
- Kennenlernen des Aufrufverhaltens von **IEC-Timern** innerhalb eines GRAPH-Schritts.
- Zähler setzen, hochzählen, herunterzählen und für die Ablaufsteuerung auswerten.
- Bedingte Verzweigungen anhand von Zählerständen realisieren.
- Zusammenspiel von `OB1`, GRAPH-`FB1`, Instanz-`DB1` und `FC1` nachvollziehen.

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| Steuerung | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| Projektstation | `1500_STN` |
| Engineering-Software | **TIA Portal V17** / STEP 7 |
| Ablaufprogrammierung | **S7-GRAPH**, im Report als Bausteinversion **V6.0** ausgewiesen |
| Hauptzyklus | `Main [OB1]` in **FUP** |
| GRAPH-Programm | `Demo_Zeiten_Zähler [FB1]` in **GRAPH** |
| Datenhaltung | `Demo_Zeiten_Zähler_DB [DB1]` (Instanz-DB) |
| Hilfsfunktion | `FC_Counter_To_INT [FC1]` |

Die Dokumentation zeigt die projektierte SPS-Software. **Ein erfolgreicher Test an einer realen Anlage ist daraus nicht nachgewiesen.**

---

## 🧱 SPS-Programmstruktur

| Baustein | Typ / Sprache | Aufgabe |
|---|---|---|
| `Main [OB1]` | OB / FUP | Zyklischer Aufruf der GRAPH-Ablaufsteuerung |
| `Demo_Zeiten_Zähler [FB1]` | FB / GRAPH | Schrittketten „Zeiten“ und „Zähler“, Aktionen und Transitionen |
| `Demo_Zeiten_Zähler_DB [DB1]` | Instanz-DB | Zustands-, Zeit- und Zählerdaten der GRAPH-Instanz |
| `FC_Counter_To_INT [FC1]` | FC / FUP (mit Anweisungsliste im Bericht) | Übergabe eines `Counter`-Wertes an einen `INT`-Ausgang |

### OB1 – Hauptprogramm

In `OB1` wird `FB1` mit dem zugehörigen Instanz-DB aufgerufen. Der Eingang `INIT_SQ` ist im Bericht mit der Variable `%E0.7` (`Reset_Schrittkette`) verbunden.

![Aufruf von GRAPH-FB1 in OB1](docs/images/01-ob1-aufruf.png)

---

## ⏱️ GRAPH-Kette 1 – Zeiten

Die erste Ablaufkette enthält die Schritte **S1 bis S8** und veranschaulicht unterschiedliche zeitabhängige Aktionen. Der Schrittablauf wird über Transitionen gesteuert; in mehreren Transitionen wird der Eingang `%E1.0` (`Weiterschalten`) verwendet.

| Schritt | Funktion im Beispiel | Auszug aus der projektierten Umsetzung |
|---|---|---|
| `S1` | Initialschritt / Vorbereitung | Rücksetzen der Demo-Zeitsignale |
| `S2 – Impuls` | Impuls bzw. Impulsverlängerung | Zeitaktion auf Ausgang `A_0_0` und Signal `Simatic_V_Impuls` |
| `S3` | Zwischenschritt | Weiterleitung über Transition |
| `S4 – Einschaltverzögerung` | Speichernde Einschaltverzögerung | Zeitaktionen `D` bzw. `TD` mit dem Signal `Simatic_SP_Einschaltverzögerung` |
| `S5` | Zwischenschritt | Übergang zum nächsten Zeitbeispiel |
| `S6 – Ausschaltverzögerung` | Ausschaltverzögerung | Zeitaktion `TF` für `Simatic_Ausschaltverzögerung` |
| `S7` | Lüfter-Beispiel | Ausgangssignal `Badlicht` und Lüfter-Startsignal |
| `S8 – IEC_Beispiel` | IEC-Timer innerhalb eines Schritts | Aufruf eines `TP_TIME`-Timers |

**Im Bericht verwendete Beispielzeiten** sind unter anderem `T#10s` für die Impuls- und Verzögerungsaktionen sowie `T#5s` als zeitliche Vorgabe für den Lüfterstart.

![GRAPH-Schrittkette Zeiten](docs/images/02-graph-zeiten.png)

### Unterschiedliche Zeitaktionen

**Impulsverlängerung:** Eine zeitabhängige Aktion bleibt nach dem auslösenden Ereignis für die konfigurierte Dauer wirksam.  
**Speichernde Einschaltverzögerung:** Der Zeitablauf wird über die entsprechende GRAPH-Aktionskennung realisiert.  
**Ausschaltverzögerung:** Das Signal wird nach Ende der aktivierenden Phase noch für die eingestellte Zeit beeinflusst.

![Einschaltverzögerung](docs/images/03-einschaltverzoegerung.png)

![Ausschaltverzögerung](docs/images/04-ausschaltverzoegerung.png)

### IEC-Timer: wichtiger Unterschied

In `S8` wird exemplarisch ein IEC-Impulstimer (`TP_TIME`) mit einer Vorgabe von `T#10s` verwendet. Der Projektkommentar weist ausdrücklich auf ein Problem hin: **Wenn der IEC-Timer ausschließlich innerhalb der Schrittaktion aufgerufen wird, kann nach dem Verlassen des Schritts die weitere Timerbearbeitung ausbleiben.** Dann werden Zeitwert und Ausgang bis zum nächsten Bausteinaufruf nicht weiter aktualisiert.

Dieses Beispiel ist daher als **Demonstration eines typischen Aufruffehler-Risikos** zu verstehen, nicht als allgemeine Empfehlung zur Einbindung von IEC-Timern. Bei einer realen Anwendung sollte die notwendige zyklische Ausführung des Timers unabhängig vom Aktivzustand eines einzelnen GRAPH-Schritts sichergestellt werden.

---

## 🔢 GRAPH-Kette 2 – Zähler

Die zweite Kette arbeitet mit den Schritten **S9 bis S14** und verwendet zwei Zählerobjekte sowie einen zusätzlichen `INT`-Wert für Vergleiche.

| Element | Funktion |
|---|---|
| `Zähler_1_50` | Erster Zähler, dessen Wert zur Verzweigung ausgewertet wird |
| `Zähler_2_51` | Zweiter Zähler, mit GRAPH-Zähleraktionen bearbeitet |
| `Zähler_1_Int` | Als `INT` verfügbarer Wert des ersten Zählers |
| `Zähler_mit_S1` | Integer-Zählvariable in einer Schrittaktion |
| `FC_Counter_To_INT [FC1]` | Hilfsfunktion zur Bereitstellung des Zählerstands als `INT` |

Das Projekt zeigt die Zähleroperationen **`CR` (Rücksetzen)**, **`CU` (Hochzählen)**, **`CD` (Herunterzählen)** und **`CS` (Zähler setzen)**. In den Transitionen erfolgt eine bedingte Weiterschaltung abhängig vom Vergleich des Zählerstands. Beispielsweise werden in `T11` und `T15` Vergleiche von `Zähler_1_Int` mit dem Wert **3** verwendet.

![GRAPH-Schrittkette Zähler](docs/images/05-graph-zaehler.png)

![Zählerstandsabhängige Verzweigung](docs/images/06-zaehler-verzweigung.png)

### FC1 – Counter zu Integer

Die Hilfsfunktion `FC_Counter_To_INT [FC1]` besitzt einen Eingang `Zähler` vom Datentyp `Counter` und einen Ausgang `Wert` vom Datentyp `Int`. Sie überträgt den Zählerwert, sodass dieser in einer normalen Integer-Vergleichsanweisung verarbeitet werden kann.

---

## 📊 Ein- und Ausgangssignale (Auswahl)

Die folgenden Adressen sind **Auszüge aus dem Projektbericht** und keine vollständige E/A-Liste.

| Variable / Adresse | Typ | Verwendung |
|---|---|---|
| `%E0.7` – `Reset_Schrittkette` | BOOL | Initialisierung / Rücksetzen der GRAPH-Kette über `INIT_SQ` |
| `%E1.0` – `Weiterschalten` | BOOL | Transitionsbedingung in mehreren Schritten |
| `%A0.0` – `A_0_0` | BOOL | Anzeige bzw. Ausgabe des verlängerten Impulses |
| `%A0.3` – `A_0_3` | BOOL | Ausgabe für die speichernde Einschaltverzögerung |
| `%A0.4` – `A_0_4` | BOOL | Ausgabe für die Ausschaltverzögerung |
| `%A0.6` – `Lüfter` | BOOL | Lüfterausgang nach TOF-Timerbearbeitung |
| `%A0.7` – `A_0_7` | BOOL | Beispielausgang des IEC-Impulstimers |

Im Bericht ist außerdem ein `TOF`-Timer für `Lüfter` mit `T#10s` projektiert. Die Ausgänge werden in **nachgeschalteten permanenten Anweisungen** verarbeitet.

![Permanente Anweisungen und Ausgänge](docs/images/07-zeit-und-zaehler-ausgaenge.png)

---

## 🔄 Funktionsablauf

1. `OB1` ruft den GRAPH-Baustein `FB1` mit seinem Instanz-DB auf.
2. Die erste Kette aktiviert nacheinander die Zeitbeispiele und wertet die Transitionsbedingungen aus.
3. Zeitaktionen beeinflussen die zugeordneten Signale bzw. Ausgänge.
4. In der zweiten Kette werden Zählerstände verändert und mit Vergleichswerten abgeglichen.
5. Die Zählerstandvergleiche bestimmen, welchen Folgeschritt die GRAPH-Kette durchläuft.
6. Zusätzliche permanente Anweisungen dienen der Umwandlung und Zuordnung ausgewählter Signale.

## 🧪 Test und Beobachtung

Für die technische Überprüfung in TIA Portal bieten sich folgende Prüfungen an:

- Online-Status der aktiven GRAPH-Schritte und Transitionen beobachten.
- `%E1.0` gezielt betätigen und die Weiterschaltung prüfen.
- Impulsverlängerung, Ein- und Ausschaltverzögerung zeitlich vergleichen.
- IEC-Timer-Verhalten beim Verlassen von `S8` untersuchen.
- Zählerwerte erhöhen, verringern und die Schwellenwertverzweigungen beobachten.
- Rücksetzen der Ablaufkette über `%E0.7` kontrollieren.

**Verifikationsstand:** Projektarchiv und PDF-Dokumentation liegen vor. Ein erfolgreicher Online- oder Hardwaretest wurde hier nicht durchgeführt und wird daher nicht behauptet.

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
