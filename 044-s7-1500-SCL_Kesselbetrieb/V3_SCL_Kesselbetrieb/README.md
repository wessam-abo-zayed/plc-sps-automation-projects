# 🏭 SCL-Kesselbetrieb – Version 3 (S7-1500)

**Projekt 044 | Siemens SIMATIC S7-1500 | SCL | WinCC Runtime Advanced | TIA Portal V17**

## 📌 Projektübersicht

Diese dritte Version (**`V3_SCL_Kesselbetrieb`**) erweitert eine SPS-basierte Kesselüberwachung um ein **HMI-Meldesystem mit Überdruckalarm, Meldearchivierung und Benutzerverwaltung**. Die Prozessgrößen **Druck**, **Temperatur** und **Füllstand** werden eingelesen, skaliert, angezeigt und für statistische Auswertungen gespeichert. Bei einem Druck **größer als 3,0 bar** reagiert die SPS mit einem Ventilsignal und einer taktgeführten Warnanzeige; zusätzlich wird über WinCC eine **analoge Überdruckmeldung** erzeugt.

Die Visualisierung umfasst zwei miteinander verknüpfte Ansichten: das **Startbild** mit Kessel und Prozesswerten sowie die **Archivansicht** mit einer chronologischen Meldeanzeige. Ein konfiguriertes CSV-Meldearchiv dient zur Protokollierung. Eine Benutzerverwaltung mit unterschiedlichen Rollen ist Bestandteil der HMI-Projektierung.

> **Wichtig zur Namensgebung:** Der Repository-Ordner heißt bewusst `V3_SCL_Kesselbetrieb`. Das bereitgestellte TIA-Portal-Archiv und die PDF-Datei tragen V3 im Dateinamen; der **interne TIA-Projektname** lautet jedoch weiterhin `A03_SCL_Montageband_SCL_V2_260925_20260928_1245`. Die tatsächlich dokumentierten SPS-Bausteine und HMI-Bilder behandeln den Kesselbetrieb. Der interne Projektname wurde hier nicht nachträglich geändert.

---

## 🎯 Projektziele

- Kesselprozess mit einer **Siemens S7-1500** überwachen und über WinCC visualisieren.
- Analoge Eingänge in die physikalischen Einheiten **bar**, **°C** und **m** skalieren.
- Eine Überdruckgrenze von **3,0 bar** in SPS und HMI auswerten.
- Bei Überdruck eine Ventil- und Warnlichtreaktion simulieren.
- Messwerte in einem **Ringspeicher mit 60 Datensätzen** sammeln.
- Durchschnittsdruck, minimale Temperatur und maximalen Füllstand berechnen.
- Einen **HMI-Alarm** mit Meldestatus, Zeitstempel und quittierungsfähiger Meldeklasse konfigurieren.
- Ein **Meldearchiv in CSV-Form** und eine separate Alarmhistorie einrichten.
- Benutzergruppen und Bedienrechte in **WinCC Runtime Advanced** einsetzen.

---

## ⚙️ Hardware und Software

| Komponente | Konfiguration im Projekt |
|---|---|
| SPS | Siemens SIMATIC **S7-1500 CPU 1516F-3 PN/DP** |
| CPU-Firmware | **V2.9** |
| Engineering | **TIA Portal V17** |
| SPS-Programmierung | **SCL**, mit `Main [OB1]` als FUP-Baustein |
| Bedienoberfläche | **SIMATIC WinCC Runtime Advanced V17** auf einer PC-Station |
| Digitale Eingänge | `DI 32x24VDC HF` |
| Digitale Ausgänge | `DQ 32x24VDC/0.5A HF` |
| Analoge Eingänge | `AI 8xU/I/RTD/TC ST` |
| Analoge Ausgänge | `AQ 4xU/I ST` |
| PLC-/HMI-Netzwerk | Projektierte PROFINET-/Ethernet-Verbindung; SPS `192.168.0.1`, HMI-PC `192.168.0.2` |

**Hinweis:** Die CPU ist grundsätzlich fehlersicher ausgeführt, die **F-Aktivierung ist laut Projektkonfiguration deaktiviert**. Die hier beschriebene Überdrucklogik ist daher eine normale Steuerungs-/Simulationsfunktion und **keine validierte Sicherheitsfunktion** für einen realen Druckbehälter.

---

## 🖥️ HMI-Visualisierung

### 1. Startbild – Kesselüberwachung

![WinCC Runtime Advanced – Kesselbetrieb V3, Startbild](docs/images/kesselbetrieb-v3-hmi-start.png)

*Abbildung 1: WinCC-Startbild mit Kessel, Prozesswerten, Statistik, Statusanzeigen und der Schaltfläche „Archive“.*

| HMI-Element | Aufgabe |
|---|---|
| **Bereit** | Grüne Betriebsbereitschaftsanzeige |
| **Warnlicht** | Zustandsanzeige für die taktgeführte Überdruckwarnung |
| **Ventil** | Visualisierung des Ventilzustands |
| **Druck** | Einstellbarer Simulationsrohwert und Anzeige des aktuellen Drucks in `bar` |
| **Temperatur** | Einstellbarer Simulationsrohwert und aktuelle Temperatur in `°C` |
| **Füllstand** | Grafische und numerische Füllstandsanzeige in `m` |
| **Druck_Durchschnitt** | Mittelwert der im Ringpuffer abgelegten Druckwerte |
| **Temperatur_Minimum** | Niedrigster gespeicherter Temperaturwert |
| **Fuellstand_Maximum** | Höchster gespeicherter Füllstandswert |
| **Archive** | Wechsel in das Melde-/Archivbild |
| **Login / Logout** | Benutzeranmeldung und -abmeldung in WinCC Runtime |

**Beispielwerte des bereitgestellten Screenshots:** Aktueller Druck `1,96 bar`, aktuelle Temperatur `43,8 °C`, Füllstand `2,06 m`, Durchschnittsdruck `3,00 bar`, Temperaturminimum `43,8 °C` und Füllstandmaximum `2,06 m`.

> Das Bild zeigt „Nicht Bereit“, obwohl die grüne Bereitschaftsleuchte aktiv erscheint. Ohne einen zusätzlichen Laufzeittest sollte daraus kein eindeutiger Betriebsstatus abgeleitet werden.

### 2. Archivbild – Überdruckmeldungen

![WinCC Runtime Advanced – Kesselbetrieb V3, Meldearchiv](docs/images/kesselbetrieb-v3-hmi-alarme.png)

*Abbildung 2: Meldeliste mit mehrfachen Überdruckereignissen, Uhrzeit, Datum und Zustandskürzeln.*

Die Archivansicht enthält eine **Meldeanzeige** für Meldungen der Klassen `Errors`, `Warnings` und `System`. In der Projektierung sind sowohl **anstehende** als auch **nicht quittierte** Meldungen aktiviert. Das Archiv `Archiv_Kessel` ist als Datenquelle zugewiesen. Die Meldungen können nach Uhrzeit absteigend dargestellt werden.

Eine über das HMI erfasste Überdruckmeldung lautet:

> **Überdruck! Der Druck ist höher als 3 bar.**

In der gezeigten Meldehistorie sind u. a. folgende Statuskennzeichen zu sehen: `K` (*Gekommen*), `G` (*Gegangen*) und `Q` (*Quittiert*) sowie Kombinationen wie `KQ` und `KQG`. Die Darstellung enthält zudem die Meldenummer, Datum, Uhrzeit und den Meldetext.

Mit **`Start_Bild`** gelangt man zurück zur Kesselübersicht.

---

## 🆕 Erweiterungen gegenüber Version 2

| Bereich | Version 2 | Version 3 |
|---|---|---|
| Prozessvisualisierung | Druck, Temperatur, Füllstand, Status | Beibehalten |
| Statistische Auswertung | Mittelwert / Minimum / Maximum | Beibehalten |
| Überdruck | SPS-seitige Ventil-/Warnlichtreaktion | Zusätzlich **analoge HMI-Meldung** |
| Meldeliste | Keine vergleichbare Alarmansicht in der zuvor dokumentierten V2 | **Eigenes Archivbild** |
| Ereignisprotokoll | Keine entsprechende Archivfunktion in der zuvor dokumentierten V2 | **CSV-Meldearchiv `Archiv_Kessel`** |
| Zugriffssteuerung | In V2 nicht als Neuerung hervorgehoben | **WinCC-Benutzer und Rollen** dokumentiert |
| Navigation | Kesselübersicht | Kesselübersicht ↔ **Archive**, Login / Logout |

---

## 🧱 SPS-Programmstruktur

| Baustein | Sprache | Funktion |
|---|---|---|
| `Main [OB1]` | FUP mit dokumentierter Anweisungslogik | Selbsthaltung der Bereitschaft, Aufruf der Drucküberwachung |
| `FC_Druck [FC1]` | SCL | Skalierung des Drucks, Überdruckgrenze, Blinksignal |
| `FB_Erfassen [FB1]` | SCL | Skalierung von Temperatur/Füllstand und Speicherung in Ringpuffer |
| `Cyclic interrupt [OB35]` | SCL | Zyklische Messwerterfassung, Drucksimulation, Statistik und Textmeldungen |
| `FC_Durchschnitt [FC2]` | SCL | Druckmittelwert mit `FOR`-Schleife |
| `FC_Minimum [FC3]` | SCL | Kleinste Temperatur mit `WHILE`-Schleife |
| `FC_Maximum [FC4]` | SCL | Größter Füllstand mit `REPEAT ... UNTIL` |
| `FC_Meldungen [FC5]` | SCL | Formatierte Prozesswerttexte mit `VAL_STRG` und `CONCAT` |
| `DB_Messung [DB1]` | DB | Aktuelle Werte, Ringpuffer, Statistik, Status und Meldungstexte |
| `DB_HMI [DB2]` | DB | HMI-Schnittstelle für Bedienbefehle und Rohwerte |
| `FB_Erfassen_DB [DB3]` | Instanz-DB | Speichert den Ringpufferindex des FB |
| `UDT_Messwerte` | UDT | Gemeinsamer Datentyp für Druck, Temperatur und Füllstand |

### Programmausführung

```text
Main [OB1]
 ├─ Betriebsbereitschaft mit Ausschaltvorrang
 └─ FC_Druck
     ├─ Rohdruck skalieren (0...27648 → 0...4 bar)
     ├─ Druck > 3,0 bar prüfen
     └─ Ventil- und Warnsignal bestimmen

Cyclic interrupt [OB35]
 ├─ FB_Erfassen [FB1] mit Instanz-DB3
 │   ├─ Temperatur skalieren (0...200 °C)
 │   ├─ Füllstand skalieren (0...3 m)
 │   └─ Messwerte bei Freigabe im Ringpuffer ablegen
 ├─ Simulierte Druckreduzierung bei Ventilsignal
 ├─ FC_Durchschnitt [FC2]
 ├─ FC_Minimum [FC3]
 ├─ FC_Maximum [FC4]
 └─ FC_Meldungen [FC5]

WinCC Runtime Advanced
 ├─ Start_Bild (Prozessübersicht)
 ├─ Analogmeldung_1 (Überdruck > 3 bar)
 ├─ Archive (Meldeanzeige)
 ├─ Archiv_Kessel (CSV-Umlaufarchiv)
 └─ Login / Logout mit Rollen und Rechten
```

---

## 🔧 Wichtige SCL-Logik

### Druckskalierung und Überdrucküberwachung – `FC_Druck [FC1]`

Das Originalprogramm verwendet die Siemens-Funktion `SCALE`, überprüft den skalierten Druck und verknüpft das Warnsignal mit einem 1-Hz-Taktmerker:

```scl
// Originalauszug aus FC_Druck [FC1]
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

- **Normbereich der Skalierung:** `0 ... 27648` Rohwerte entsprechen `0 ... 4,0 bar`.
- **Überdruckbedingung:** `Druck > 3,0 bar` (streng größer).
- **SPS-Reaktion:** `Ueberdruck` steuert das Ventilsignal; `Warnung` blinkt abhängig vom Takt.
- **Darstellung:** WinCC verwendet zusätzlich eine eigenständige analoge Grenzwertmeldung.

### Messwertaufzeichnung – `FB_Erfassen [FB1]`

Temperatur und Füllstand werden ebenfalls mit `SCALE` umgerechnet. Bei aktiver Freigabe speichert `FB_Erfassen` einen Messsatz in `DB_Messung.Werte`:

```scl
// Gekürzter Originalauszug aus FB_Erfassen [FB1]
IF #Freigabe THEN
    "DB_Messung".Werte[#Index].Druck := #Druck;
    "DB_Messung".Werte[#Index].Temperatur := #Temperatur;
    "DB_Messung".Werte[#Index].Fuellstand := #Fuellstand;

    IF "DB_Messung".Anzahl < 60 THEN
        "DB_Messung".Anzahl := "DB_Messung".Anzahl + 1;
    END_IF;

    #Index := #Index + 1;
    IF #Index >= 60 THEN
        #Index := 0;
    END_IF;
END_IF;
```

Es werden **bis zu 60 Messsätze** vorgehalten. Danach überschreibt der Index ältere Einträge. Solange die Messdatenerfassung freigegeben ist, aktualisiert `OB35` die Auswertungen.

### Statistische Auswertungen

| Funktion | Methode | Ergebnis in `DB_Messung` |
|---|---|---|
| `FC_Durchschnitt [FC2]` | `FOR`, Summierung und Division durch gültige Anzahl | `Druck_Durchschnitt` |
| `FC_Minimum [FC3]` | `WHILE`, Vergleich mit bisherigem Minimum | `Temperatur_Minimum` |
| `FC_Maximum [FC4]` | `REPEAT ... UNTIL`, Vergleich mit bisherigem Maximum | `Fuellstand_Maximum` |

### Textmeldungen – `FC_Meldungen [FC5]`

Die Funktion formatiert numerische Prozessgrößen mit `VAL_STRG` und setzt Meldungstexte mit `CONCAT` zusammen. Beispiele aus der programmierten Logik:

- `Der durchschnittliche Druck beträgt … bar`
- `Der Füllstand ist … cm hoch`
- `Die Temperatur beträgt … Grad`

Die Füllstandshöhe wird für die Textmeldung von **Meter in Zentimeter** umgerechnet. Diese **SPS-internen Textmeldungen** sind von der **separaten WinCC-Analogmeldung** zu unterscheiden.

---

## 🚨 HMI-Alarmkonfiguration (Version 3)

### `Analogmeldung_1`

| Parameter | Einstellung |
|---|---|
| Alarmname | `Analogmeldung_1` |
| Meldenummer | `1` |
| Trigger-Variable | `Druck_Aktuell` |
| Trigger-Modus | **Höher** |
| Grenzwert | **`3` bar** |
| Meldetext | `Überdruck! Der Druck ist höher als 3 bar.` |
| Meldeklasse | **`Errors`** |
| Verzögerung | `0 ms` |
| Totzone | **Aus / 0** |
| Bestätigung | Meldeklasse `Errors`: **Meldung mit Einfachquittierung** |
| Archivzuordnung | `Archiv_Kessel` |

Die Meldeanzeige nutzt als Quelle `AlarmLog` und ist zur Anzeige von `Errors`, `Warnings` und `System` projektiert. Statuszustände und Zeitstempel werden in der gezeigten Meldehistorie dargestellt.

> **Technischer Hinweis:** Da für die Analogmeldung keine Totzone projektiert ist, können bei schwankendem Druck in der Nähe von **3 bar** wiederholte Ein-/Aus-Ereignisse entstehen. Die Screenshot-Historie enthält tatsächlich mehrere Einträge derselben Überdruckmeldung. Bei einer produktiven Anlage wären Hysterese, Meldeverzögerung und Alarmmanagement gesondert zu prüfen.

---

## 🔐 HMI-Benutzerverwaltung

In WinCC Runtime Advanced sind Benutzer mit Gruppen- und Funktionsrechten projektiert:

| Benutzer | Gruppe | Rechte laut Projekt |
|---|---|---|
| `admin` | `Administratorengruppe` | Benutzerverwaltung, Überwachen, Bedienen |
| `user` | `Benutzer` | Überwachen, Bedienen |
| `Tom` | `Visitor` | Überwachen |

- Anmeldung und Abmeldung über **Login** / **Logout** im HMI-Permanentbereich.
- Automatische Abmeldung für die aufgeführten Benutzer: **aktiviert**, eingestellter Zeitpunkt **5** (WinCC-Einstellung).
- Die Konfiguration unterscheidet **Anzeigen/Überwachen**, **Bedienen** und **Benutzerverwaltung**.
- Die `Meldeanzeige_1` ist mit der Berechtigung **`Bedienen`** konfiguriert.

**Sicherheitshinweis:** Diese Projektierung dokumentiert die vorgesehenen Benutzerrechte. Ohne separate Runtime-Prüfung ist nicht belegt, dass jede einzelne Anzeige- und Bedienhandlung tatsächlich wie vorgesehen durch Rollen eingeschränkt wird. Zugangsdaten sind in dieser README bewusst nicht enthalten.

---

## 🔌 Relevante PLC-Signale

| Variable | Adresse | Datentyp | Aufgabe |
|---|---|---|---|
| `Aus_OK` | `%E0.0` | BOOL | Ausschalt-/Freigabebedingung |
| `Ein` | `%E0.1` | BOOL | Einschaltbefehl |
| `Bereit` | `%A0.0` | BOOL | Betriebsbereitschaft |
| `Ventil` | `%A0.2` | BOOL | Ventilsignal bei Überdruck |
| `Warnlicht` | `%A0.3` | BOOL | Warnlichtsignal |
| `Roh_Druck` | `%EW4` | INT | Analoger Druckrohwert |
| `Roh_Temperatur` | `%EW6` | INT | Analoger Temperaturrohwert |
| `Roh_Fuellstand` | `%EW8` | INT | Analoger Füllstandsrohwert |
| `Clock_1Hz` | `%M0.5` | BOOL | Taktgeber für Warnsignal |

Zusätzlich stellt `DB_HMI [DB2]` interne HMI-Variablen für Rohwerte sowie Ein-/Aus-, Bereitschafts-, Ventil- und Warnzustände bereit.

---

## 🧪 Nachvollziehbare Tests und Beobachtungen

Die bereitgestellten Screenshots belegen die Darstellung des **Startbilds** und der **Meldehistorie** in WinCC Runtime Advanced. Zu erkennen sind insbesondere:

1. Anzeige der aktuellen Prozesswerte und berechneten Statistikgrößen.
2. Navigation über die Schaltfläche `Archive` und zurück über `Start_Bild`.
3. Wiederholt erfasste Meldungen zum Überschreiten der 3-bar-Grenze.
4. Unterschiedliche Meldezustände mit Datum und Uhrzeit.
5. Vorhandensein der Login-/Logout-Bedienelemente.

**Nicht allein durch die Unterlagen belegt:** Eine vollständige Hardwareabnahme, ein End-to-End-Test der CSV-Dateiausgabe, E-Mail-Versand, die Prüfung aller Benutzerberechtigungen und die Eignung für einen realen Druckbehälter. Die Meldeklasse `Errors` enthält in der Projektierung eine E-Mail-Adresse; daraus folgt **kein Nachweis eines eingerichteten oder erfolgreichen E-Mail-Versands**.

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
