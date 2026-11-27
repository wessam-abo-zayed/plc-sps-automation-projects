# 🚀 Projekt 046 – Analoge Messwertaufnahme (S7-1500 / SCL / WinCC)

## 📌 Projektübersicht

Dieses Projekt realisiert eine **zyklische Aufnahme und Auswertung analoger Messwerte** mit einer Siemens **S7-1500 (CPU 1516F-3 PN/DP)** in **TIA Portal V17**. Ein analoger Rohwert wird auf den Bereich **0 bis 100 %** skaliert und im Sekundentakt in einem Datenbaustein gespeichert.

Die Datenerfassung ist als **Ringspeicher mit 60 Einträgen** ausgeführt: Sobald der letzte Speicherplatz beschrieben wurde, beginnt die Aufnahme wieder bei Eintrag 1 und überschreibt die ältesten Werte. Nach jeder Aufnahme wird der **Mittelwert der gültigen gespeicherten Werte** neu berechnet.

Die Bedienung und Darstellung erfolgt über **SIMATIC WinCC Runtime Advanced**. Die HMI-Oberfläche zeigt Messwerte, Anzahl und Mittelwert sowie die Bedienelemente **Start**, **Stopp** und **Loeschen**.

![WinCC Runtime Advanced – Analoge Messwertaufnahme](images/WinCC_Messwertaufnahme.png)

---

## ⚙️ Funktionen

- Erfassen eines Analogwertes im Abstand von **1 Sekunde** über den Zeit-OB `Messwertaufnahme_1s [OB30]`.
- Normieren eines Rohwertes von **0 bis 27648** und Skalieren auf **0,0 bis 100,0 %** mit `NORM_X` und `SCALE_X`.
- Begrenzung auf den zulässigen Bereich durch `LIMIT`.
- Speichern von bis zu **60 Datensätzen** aus laufender Nummer (`INT`) und Messwert (`REAL`).
- Zyklisches Überschreiben bereits gespeicherter Werte (**Ringpuffer**).
- Neuberechnung des arithmetischen Mittelwertes nach jeder Messwertaufnahme.
- Starten, Stoppen und vollständiges Löschen der Messdaten.
- Visualisierung von Messwerten und Statistik in WinCC Runtime Advanced.

---

## 🧰 Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | Siemens SIMATIC S7-1500, CPU 1516F-3 PN/DP |
| Engineering | TIA Portal V17 / STEP 7 |
| Programmiersprache | SCL für `OB30`; `OB1` ist im Projekt als KOP-Baustein ausgewiesen |
| HMI | SIMATIC WinCC Runtime Advanced |
| Analogwert | `INT`-Rohwert, projektierter Eingang `%EW4` |
| Messintervall | 1 Sekunde laut Aufgabenstellung und Zeit-OB-Konzept |
| Speicher | `DB_Messung [DB2]` mit `Array[1..60]` |
| Simulations-/Testumgebung | HMI-Screenshot aus WinCC Runtime Advanced vorhanden; ein physischer SPS-Test ist damit nicht belegt |

---

## 🧱 SPS-Programmstruktur

| Baustein | Typ | Aufgabe |
|---|---|---|
| `Main [OB1]` | OB / KOP | Bedienlogik für Start, Stopp und Löschen; Setzen von `AufnahmeAktiv` |
| `Messwertaufnahme_1s [OB30]` | Zeit-OB / SCL | Analogwert skalieren, in Ringspeicher schreiben und Mittelwert berechnen |
| `DB_Messung [DB2]` | Globaler DB | Messwertarray, Mittelwert, Anzahl, Schreibindex und Aufnahmestatus |
| `HMI_DB [DB3]` | Globaler DB | HMI-Steuerbefehle und Eingabewert |
| `UDT_Messung` | PLC-Datentyp | Datensatz mit laufender Nummer und Messwert |

### Datenstruktur

Der projektierte PLC-Datentyp `UDT_Messung` enthält:

| Variable | Typ | Beschreibung |
|---|---|---|
| `Lfd_Nummer` | `INT` | Speicherplatznummer 1 bis 60 |
| `Messwert` | `REAL` | Skalierter Analogwert im Bereich 0–100 |

Die relevanten Variablen in `DB_Messung [DB2]` sind:

| Variable | Typ | Beschreibung |
|---|---|---|
| `Werte` | `Array[1..60] of UDT_Messung` | Datenspeicher mit 60 Einträgen |
| `Mittelwert` | `REAL` | Aktueller Mittelwert der gültigen Einträge |
| `Anzahl` | `INT` | Anzahl gültiger Einträge, maximal 60 |
| `Schreibindex` | `INT` | Position der nächsten Speicherung, 1 bis 60 |
| `AufnahmeAktiv` | `BOOL` | Freigabe der Messwertaufnahme |

Die HMI-Schnittstelle `HMI_DB [DB3]` enthält die Variablen `Start`, `Stopp`, `Loeschen` (`BOOL`) sowie `Analogwert` (`INT`).

---

## 🔌 Signalübersicht

Die PLC-Variablentabelle enthält folgende Zuordnungen:

| Signal | PLC-Adresse | Datentyp | Funktion |
|---|---|---|---|
| `Start` | `%E0.0` | `BOOL` | Messung starten |
| `Stopp` | `%E0.1` | `BOOL` | Messung stoppen |
| `Loeschen` | `%E0.2` | `BOOL` | Daten löschen und Aufnahme stoppen |
| `Analogwert` | `%EW4` | `INT` | Analoges Eingangswort |

**Wichtig:** Im exportierten SCL-Code von `OB30` wird der Wert **`HMI_DB.Analogwert`** verarbeitet. Der Rohwert wird dort nicht unmittelbar aus `%EW4` eingelesen. Für den Betrieb mit einem realen Analogeingang muss die Übergabe von `%EW4` an den verwendeten Eingang überprüft werden.

---

## 🔄 Funktionsablauf

1. **Start:** Über `HMI_DB.Start` wird `DB_Messung.AufnahmeAktiv` aktiviert.
2. **Abtastung:** Im Zeit-OB `OB30` wird bei aktiver Aufnahme ein Analogwert verarbeitet.
3. **Skalierung:** `NORM_X` rechnet den Eingang von 0–27648 in einen normierten Wert um; `SCALE_X` bildet diesen auf 0–100 % ab. `LIMIT` begrenzt das Ergebnis.
4. **Speicherung:** Der berechnete `REAL`-Wert wird im aktuellen Feld `Werte[Schreibindex]` gespeichert.
5. **Mittelwert:** Alle aktuell gültigen Array-Einträge werden summiert und durch `Anzahl` geteilt.
6. **Ringpuffer:** Nach Eintrag 60 wird `Schreibindex` auf 1 zurückgesetzt.
7. **Stopp:** `HMI_DB.Stopp` deaktiviert die Aufnahme, ohne die Werte zu löschen.
8. **Löschen:** `HMI_DB.Loeschen` stoppt die Aufnahme, setzt die 60 Einträge sowie Mittelwert und Anzahl zurück und initialisiert den Schreibindex auf 1.

### Vereinfachtes Ablaufdiagramm

```mermaid
flowchart TD
    A[Start] --> B[AufnahmeAktiv = TRUE]
    B --> C{Zeit-OB OB30 / Aufnahme aktiv?}
    C -- Nein --> C
    C -- Ja --> D[Analogwert normieren und skalieren]
    D --> E[Messwert im Ringspeicher ablegen]
    E --> F[Anzahl aktualisieren]
    F --> G[Mittelwert berechnen]
    G --> H{Schreibindex >= 60?}
    H -- Ja --> I[Schreibindex = 1]
    H -- Nein --> J[Schreibindex + 1]
    I --> C
    J --> C
```

---

## 💻 SCL-Programmauszüge

### Analogwert normieren und skalieren – `OB30`

Auszug aus dem in TIA Portal dokumentierten Programm:

```scl
#Normiert := NORM_X(
    MIN := 0,
    VALUE := "HMI_DB".Analogwert,
    MAX := 27648
);

#NeuerWert := SCALE_X(
    MIN := 0.0,
    VALUE := #Normiert,
    MAX := 100.0
);

#NeuerWert := LIMIT(
    MN := 0.0,
    IN := #NeuerWert,
    MX := 100.0
);
```

### Ringspeicher und Mittelwert – `OB30`

```scl
#Index := "DB_Messung".Schreibindex;

"DB_Messung".Werte[#Index].Lfd_Nummer := #Index;
"DB_Messung".Werte[#Index].Messwert := #NeuerWert;

IF "DB_Messung".Anzahl < 60 THEN
    "DB_Messung".Anzahl := "DB_Messung".Anzahl + 1;
END_IF;

#Summe := 0.0;
FOR #i := 1 TO "DB_Messung".Anzahl DO
    #Summe := #Summe + "DB_Messung".Werte[#i].Messwert;
END_FOR;

"DB_Messung".Mittelwert :=
    #Summe / INT_TO_REAL("DB_Messung".Anzahl);

IF #Index >= 60 THEN
    "DB_Messung".Schreibindex := 1;
ELSE
    "DB_Messung".Schreibindex := #Index + 1;
END_IF;
```

### Start, Stopp und Löschen – `OB1`

```scl
IF "HMI_DB".Loeschen THEN
    "DB_Messung".AufnahmeAktiv := FALSE;

    FOR #i := 1 TO 60 DO
        "DB_Messung".Werte[#i].Lfd_Nummer := 0;
        "DB_Messung".Werte[#i].Messwert := 0.0;
    END_FOR;

    "DB_Messung".Mittelwert := 0.0;
    "DB_Messung".Anzahl := 0;
    "DB_Messung".Schreibindex := 1;

ELSIF "HMI_DB".Stopp THEN
    "DB_Messung".AufnahmeAktiv := FALSE;

ELSIF "HMI_DB".Start THEN
    "DB_Messung".AufnahmeAktiv := TRUE;
END_IF;
```

Der oben gezeigte Inhalt stammt aus dem Projektbericht; `OB1` ist dort in der Bausteinübersicht als **KOP** gekennzeichnet.

---

## 🖥️ HMI-Visualisierung

Die WinCC-Oberfläche bietet:

- **30 sichtbare Messwertfelder** (01–30); der SPS-Ringspeicher besitzt **60 Einträge**.
- Anzeige von **`Mittelwert`** und **`Anzahl`**.
- Tasten **Start**, **Stopp** und **Loeschen**.
- Schieberegler zur Vorgabe bzw. Darstellung eines analogen Rohwertes.

**Beispiel aus dem Screenshot:** Es sind zehn Messwerte sichtbar, die Anzahl beträgt `10` und der angezeigte Mittelwert liegt bei `62,44`.

![Anzeige der Messwerte in WinCC Runtime Advanced](docs/images/WinCC_Messwertaufnahme.png)

---

## ✅ Vorgesehene Funktionstests

| Testfall | Erwartetes Verhalten |
|---|---|
| Start | `AufnahmeAktiv` wird gesetzt; Messwerte werden sekündlich gespeichert |
| Stopp | Die Aufnahme wird angehalten, vorhandene Daten bleiben gespeichert |
| Eingangswert 0 | Skalierter Wert = 0,0 |
| Eingangswert 13824 | Skalierter Wert = 50,0 |
| Eingangswert 27648 | Skalierter Wert = 100,0 |
| 60 Werte aufgenommen | `Anzahl` erreicht maximal 60 |
| 61. Messwert | Speicherplatz 1 wird überschrieben |
| Mittelwert | Berechnung aus den aktuell gültigen Werten |
| Löschen | Aufnahme stoppt; alle Werte, Anzahl und Mittelwert werden zurückgesetzt |

Die Tabelle beschreibt **Prüfszenarien bzw. Sollverhalten**. Der beigefügte HMI-Screenshot dokumentiert einen Beispielzustand, nicht sämtliche Testfälle.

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
