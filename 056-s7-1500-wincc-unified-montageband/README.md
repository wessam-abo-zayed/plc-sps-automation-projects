# 056 – S7-1500 | WinCC Unified – Montageband

**SPS-Steuerung und browserbasierte HMI-Visualisierung eines Montage- bzw. Förderbands mit Produktzähler, Kartonfüllstand und Statusanzeigen.**

Das Übungsprojekt kombiniert eine **SIMATIC S7-1500** mit einer in **SCL** programmierten Bandsteuerung und einer **WinCC-Unified-Visualisierung**. Über die Oberfläche können Produkte gezählt, Bedienbefehle ausgelöst und unterschiedliche Kartongrößen dargestellt werden. Die beigefügten Screenshots zeigen die Bedienoberfläche im Webbrowser und den laufenden Simulationsstatus im SIMATIC Runtime Manager.

## 1. Projektübersicht

| Merkmal | Beschreibung |
| --- | --- |
| Projektnummer | `056` |
| GitHub-Ordner | `056-s7-1500-wincc-unified-montageband` |
| Engineering | Siemens **TIA Portal V17** |
| Steuerung | SIMATIC **S7-1500**, CPU **1516F-3 PN/DP** (projektierte CPU) |
| SPS-Programmierung | **SCL**, ergänzend **FUP** |
| Visualisierung | **SIMATIC WinCC Unified**, browserbasierte Runtime-Simulation |
| Übungsschwerpunkt | Förderbandsteuerung, Flankenerkennung, IEC-Zähler, Zeitglieder und HMI-Anbindung |
| Ursprünglicher TIA-Projektname | `A01_WinCC_Unified_Montageband` |

> **Hinweis zur Dokumentation:** Der mitgelieferte TIA-Portal-Bericht enthält zusätzlich Konfigurationen für **MTP700 Unified Comfort** und **WinCC RT Advanced**. Die hier gezeigte browserbasierte Bedienoberfläche sowie der Runtime Manager dokumentieren die **WinCC-Unified-Simulation**. Aus dem Screenshot allein lässt sich kein Betrieb an einer realen SPS nachweisen.

## 2. HMI-Visualisierung

![WinCC Unified – Montageband in der Browser-Runtime](docs/bilder/01_wincc_unified_montageband_runtime.png)

*Abb. 1: WinCC-Unified-Bedienbild mit Förderband, Lichtschranke LS1, Bedienfeldern S1–S5, Zählerstand und Kartondarstellung. Der Screenshot zeigt beispielhaft einen Zählerstand von 2 und die Auswahl mit dem angezeigten Wert 4.*

### Bedienelemente und Anzeigen

| Element | Funktion |
| --- | --- |
| **S1, S2, S3** | Startanforderung für das Förderband |
| **LS1** | Lichtschrankensignal; stoppt das Band und wird zur Produktzählung ausgewertet |
| **S4** | Setzt den Produktzähler zurück |
| **S5** | Umschaltung der Kartonkapazität: **4 oder 6 Produkte** |
| **Zähleranzeige** | Zeigt die aktuell erfasste Produktzahl an |
| **H1–H4** | Signalisierung des Anlagenzustands über Leuchtanzeigen |
| **Kartongrafik** | Visualisiert die Belegung der einzelnen Kartonplätze |

Die Kartongrafik stellt bis zu sechs Positionen dar. Die Belegung wird anhand des aktuellen Zählerstands aktualisiert.

## 3. Steuerungsablauf

1. **Kartongröße auswählen:** Über `S5` wird ein Sollwert von **4** oder **6** Produkten vorgegeben.
2. **Band starten:** `S1`, `S2` oder `S3` setzt das Band in Gang, sofern die gewählte Kartonkapazität noch nicht erreicht ist.
3. **Produkt erfassen:** Die Lichtschranke `LS1` liefert ein Signal beim Eintreffen eines Produkts.
4. **Zählen:** Eine positive Flanke von `LS1` erhöht den IEC-Produktzähler (`CTU_INT`).
5. **Band stoppen:** Bei aktivem `LS1` wird der Förderbandausgang ausgeschaltet.
6. **Karton voll:** Beim Erreichen des gewählten Zählsollwerts wird ein erneuter Bandstart gesperrt.
7. **Neuer Karton:** `S4` setzt den Produktzähler zurück. Danach ist ein neuer Zählvorgang möglich.

### Leuchtmeldungen

Im dokumentierten SCL-Baustein wird ein Blinksignal mit zwei IEC-Zeitgliedern und einer Parametrierung von jeweils **500 ms** gebildet. Bei laufendem Band werden die Signale `H1` bis `H3` mit diesem Blinktakt angesteuert. Ist der Karton voll, werden `H1` bis `H3` dauerhaft aktiviert und `H4` erhält das Blinksignal. Im Stillstand ohne vollen Karton werden die Leuchtsignale zurückgesetzt.

## 4. SPS-Programmstruktur

Die folgenden Bezeichnungen sind aus dem TIA-Portal-Projektbericht übernommen; die Schreibweise `Ontageband` entspricht dem originalen Bausteinnamen.

| Baustein | Sprache | Aufgabe |
| --- | --- | --- |
| `Main [OB1]` | FUP | Zyklischer Aufruf der Steuerungslogik |
| `Ontageband [FB1]` | SCL | Bandstart/-stopp, Produktzählung, Kartonauswahl, Leuchtanzeigen |
| `Ontageband_DB [DB1]` | DB | Instanzdaten für `FB1` |
| `HMI_Vis [DB2]` | DB | Variablen zur Kopplung zwischen SPS und HMI |
| `Baustein_1 [FC1]` | FUP | Zusätzlicher, im Projekt dokumentierter Zählerbaustein |
| `Baustein_2 [FC2]` | SCL | Im Projekt dokumentierte bewegungsbezogene Zählfunktion mit Taktmerker |

Im `OB1` sind die Aufrufe von `FB1` und `FC2` dokumentiert. Die Zähllogik im `FB1` verwendet `R_TRIG` zur Erkennung positiver Flanken und einen IEC-Zähler des Typs `CTU_INT`.

**Ausschnitt aus dem dokumentierten Zählprinzip (vereinfacht):**

```scl
// Auswahl der Kartongröße
IF "HMI_Vis".S5 THEN
    #S_SollAnzahl := 6;
ELSE
    #S_SollAnzahl := 4;
END_IF;

// Nur die positive Flanke der Lichtschranke zählen
#R_TRIG_Instance(CLK := "HMI_Vis".LS1);

#IEC_Counter_0_Instance(
    CU := #R_TRIG_Instance.Q,
    R  := "HMI_Vis".S4,
    PV := #S_SollAnzahl,
    Q  => #S_ZählwertGleichPV,
    CV => #S_AktuellerZählwert
);
```

Die Zählerausgabe wird im Projekt in die HMI-Variable `BCD_Anzeige` übertragen. Für Zählerstände von 0 bis 6 entspricht die einstellige Binärdarstellung zugleich der BCD-Darstellung.

## 5. SPS-E/A-Zuordnung

Die folgende E/A-Belegung stammt aus der PLC-Variablentabelle im Projektbericht. Die HMI-Visualisierung verwendet daneben gleichnamige Datenbausteinvariablen aus `HMI_Vis`.

| Symbol | Adresse | Datentyp | Bedeutung |
| --- | --- | --- | --- |
| `S1` | `%E0.0` | BOOL | Starttaster 1 |
| `S2` | `%E0.1` | BOOL | Starttaster 2 |
| `S3` | `%E0.2` | BOOL | Starttaster 3 |
| `S4` | `%E0.3` | BOOL | Rücksetzen |
| `S5` | `%E0.4` | BOOL | Kartonauswahl |
| `LS1` | `%E0.6` | BOOL | Lichtschranke |
| `H1` | `%A0.0` | BOOL | Leuchte 1 |
| `H2` | `%A0.1` | BOOL | Leuchte 2 |
| `H3` | `%A0.2` | BOOL | Leuchte 3 |
| `H4` | `%A0.3` | BOOL | Leuchte 4 |
| `Band` | `%A0.4` | BOOL | Förderbandantrieb |
| `Clock_10Hz` | `%M0.0` | BOOL | Taktmerker für zusätzliche Zählfunktion |

## 6. Runtime-Simulation

![SIMATIC Runtime Manager – Montageband-Simulation aktiv](docs/bilder/02_simatic_runtime_manager.png)

*Abb. 2: SIMATIC Runtime Manager mit dem Projekt `A01_WinCC_Unified_Montageband`. Der Laufzeitstatus ist **Running**, der Typ ist **Simulation**.*

Das Bedienbild ist im Browser über eine WinCC-Unified-Runtime-Seite (`WebRH`) erreichbar. Die Simulation ermöglicht die Beobachtung der HMI-Oberfläche ohne hier dokumentierten Nachweis einer angeschlossenen realen Anlage.

## 7. Projekt öffnen und nachvollziehen

1. **TIA Portal V17** mit den erforderlichen WinCC-Komponenten installieren bzw. bereitstellen.
2. Das Projektarchiv aus `project/` in TIA Portal über **Projekt > Dearchivieren** wiederherstellen.
3. Die projektierte S7-1500 und die vorhandenen HMI-/Runtime-Komponenten in der Projektnavigation prüfen.
4. Projekt übersetzen und je nach eingesetzter Simulationsumgebung die PLC-Simulation sowie die passende WinCC Runtime starten.
5. In der Browser-Oberfläche die Bedienbefehle `S1`–`S5`, den Zähler und die Kartonanzeige testen.

Die benötigten Siemens-Lizenzen, Simulationstreiber und Einstellungen können sich je nach System unterscheiden. Die Screenshots belegen einen Lauf der HMI-Runtime-Simulation, nicht eine allgemeine Plug-and-play-Funktion auf jeder TIA-Installation.

## 8. Testbeispiele

| Test | Aktion | Erwartetes Verhalten laut SPS-Logik |
| --- | --- | --- |
| 1 | Kartongröße 4 wählen, `S1` betätigen | Band kann starten, sofern der Zähler unter 4 steht |
| 2 | `LS1` mit positiver Flanke auslösen | Zähler erhöht sich um 1, Band stoppt |
| 3 | Zähler erreicht den Sollwert | Bandstart wird gesperrt; Vollmeldung über Leuchten |
| 4 | `S4` betätigen | Produktzähler wird zurückgesetzt |
| 5 | `S5` umschalten | Zählsollwert wechselt zwischen 4 und 6 |
| 6 | Laufzeit im Runtime Manager überprüfen | Projektstatus zeigt bei gestarteter Simulation `Running` |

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

**Technologien:** `TIA Portal V17` · `SIMATIC S7-1500` · `SCL` · `FUP` · `WinCC Unified` · `HMI` · `S7-PLCSIM` · `IEC Counter` · `Runtime Simulation`
