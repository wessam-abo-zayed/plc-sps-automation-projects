# 🚀 Projekt 050 – Rezeptverwaltung mit SCL, WinCC und Open User Communication (S7-1500)

**Siemens S7-1500 · TIA Portal V17 · SCL · WinCC Runtime Advanced · TCP/IP · Open User Communication (OUC)**

## 📌 Projektübersicht

Das Projekt implementiert eine **SPS-basierte Rezeptverwaltung mit Datenübertragung zwischen zwei Siemens-S7-1500-Steuerungen**. Auf der Sendesteuerung werden Rezeptdatensätze über eine WinCC-Oberfläche angelegt, angezeigt, geändert und gelöscht. Die ausgewählten Rezeptdaten lassen sich über **Open User Communication (TCP/IP)** an die Empfangssteuerung übertragen.

Die Empfängerseite übernimmt ankommende Rezeptdaten in einen **FIFO-Auftragsspeicher**. Damit kombiniert das Projekt **strukturierte SCL-Programmierung, UDT-basierte Datenhaltung, WinCC-Visualisierung, Multiinstanzen sowie TCP-Kommunikation über TCON/TSEND/TRCV**.

![WinCC Runtime Advanced – Rezeptdatenverwaltung](docs/WinCC_Rezeptverwaltung.png)

*Abbildung 1: WinCC Runtime Advanced mit Rezept-ID, Datensatznavigation, Rezeptparametern, Bedientasten, Fehlercode und Anzeige der aktuell belegten Speicherplätze.*

---

## 🎯 Projektziele und Funktionen

- **Rezept anlegen:** neuen Datensatz mit eindeutiger ID anlegen und im ersten freien Speicherplatz speichern.
- **Rezept anzeigen:** Datensatz anhand seiner ID suchen und auf dem HMI darstellen.
- **Rezept ändern:** bereits vorhandene Rezeptdaten anhand der ID aktualisieren.
- **Rezept löschen:** passenden Datensatz durch einen definierten Löschdatensatz ersetzen.
- **Datensätze durchblättern:** über Pfeiltasten durch die fünf Speicherpositionen navigieren.
- **Belegte Einträge zählen:** die Anzahl vorhandener Rezepte laufend ermitteln.
- **Fehlerbehandlung:** ungültige IDs, doppelte IDs, leere Bezeichnungen, volle Speicher und nicht gefundene Datensätze erkennen.
- **Rezept versenden:** einen Datensatz über TCP an eine zweite SPS übertragen.
- **Empfang und FIFO-Verarbeitung:** empfangene Datensätze puffern und einen abgeschlossenen Auftrag aus dem FIFO entfernen.

> Der Projektdatentyp und die Kommunikationsbausteine sind dokumentiert. Die beiden CPU-Modelle sind zwar fehlersichere S7-1500-Varianten, die **F-Aktivierung ist im Projekt deaktiviert**; es handelt sich nicht um eine sicherheitsgerichtete Applikation.

---

## ⚙️ Hardware und Software

| Komponente | Projektkonfiguration |
|---|---|
| **Sende-Steuerung** | SIMATIC S7-1500 **CPU 1516F-3 PN/DP**, Firmware V2.9 |
| **Empfangssteuerung** | SIMATIC S7-1500 **CPU 1516F-3 PN/DP**, Firmware V2.9 |
| **CPU-Artikelnummer** | `6ES7 516-3FN02-0AB0` (beide CPUs) |
| **Engineering** | TIA Portal **V17** |
| **Programmiersprachen** | SCL für Rezeptverwaltung und FIFO; FUP für TCP-Kommunikationsbausteine; KOP im Empfänger-OB1 |
| **Visualisierung** | **SIMATIC WinCC Runtime Advanced** auf einer PC-Station (`MNI_Bedienung`) |
| **Kommunikation** | Ethernet / TCP über **Open User Communication** |
| **Rezeptspeicher** | Array mit **5 Rezeptdatensätzen** |
| **Empfangspuffer** | FIFO-Array mit **5 Auftragseinträgen** |

---

## 🌐 Netzwerk und Kommunikation

| Einstellung | Sendesteuerung | Empfangssteuerung |
|---|---|---|
| Projektname | `SendeSteuerung` | `EmpfangsSteuerung` |
| IP-Adresse an PROFINET X1 | `172.16.0.1` | `172.16.0.20` |
| Subnetzmaske | `255.255.255.0` | `255.255.255.0` |
| Verbindungsart | TCP/IP (`16#0B`) | TCP/IP (`16#0B`) |
| Verbindungsaufbau | **Aktiv** (`ActiveEstablished = TRUE`) | **Passiv** (`ActiveEstablished = FALSE`) |
| Verbindungs-ID | `15` | `73` |
| Lokaler Port | automatisch (`0`) | **2000** |
| Partnerport | **2000** | `0` (passive Verbindung) |
| Partner-IP (Konfiguration) | `172.16.0.20` | `172.16.0.1` |

```text
┌─────────────────────────────────────┐
│ Sendesteuerung – S7-1500           │
│ 172.16.0.1                         │
│                                     │
│ FB1001 Rezepte_verwalten           │
│ DB1000 Rezeptspeicher [1..5]       │
│ DB150  VISU_Austausch (WinCC)      │
│                                     │
│ FB500  COM_Sende_ST                 │
│ TCON → TSEND                        │
└─────────────────┬───────────────────┘
                  │ TCP, Port 2000
                  ▼
┌─────────────────────────────────────┐
│ Empfangssteuerung – S7-1500       │
│ 172.16.0.20                        │
│                                     │
│ FB500 Com_Empfang_ST                │
│ TCON → TRCV                        │
│                                     │
│ Arbeitsdaten → FB251 FIFO_Bearbeitung│
│ FIFO-Auftragsspeicher [1..5]       │
└─────────────────────────────────────┘
```

**Kommunikationsprinzip:** Die Sendeseite fordert den aktiven Verbindungsaufbau über `TCON` an und überträgt den Datensatz bei Sendeanforderung mit `TSEND`. Auf der Empfangsseite verarbeitet `TRCV` die eingehenden Daten; das `NDR`-Signal (*New Data Received*) wird zum Eintragen in den FIFO weitergegeben. Der Kommunikationsbaustein enthält außerdem Logik zum Trennen der Verbindung mit `TDISCON`.

> Die IP-Adressen und Portangaben stammen aus der TIA-Projektkonfiguration. Für einen Test auf anderer Hardware müssen Schnittstellen, IP-Adressen und physische beziehungsweise simulierte Verbindungen angepasst werden.

---

## 🧩 Rezeptdatenstruktur (UDT `Rezeptstruktur`)

Jeder Datensatz hat eine einheitliche Struktur, die sowohl für den Rezeptspeicher als auch für die Datenübertragung verwendet wird.

| Variable | Datentyp | Beschreibung |
|---|---|---|
| `Position` | `UInt` | Index im Rezeptspeicher |
| `Rezept_ID` | `UInt` | Eindeutige Rezeptnummer (`0` = freier Speicherplatz) |
| `Rezeptname` | `String[20]` | Bezeichnung des Rezepts |
| `Menge` | `UInt` | Vorgesehene Menge |
| `Rührzeit` | `Time` | Rührdauer als SPS-Zeitwert |
| `Zutat_1` | `Real` | Parameter für die erste Zutat |
| `Zutat_2` | `Real` | Parameter für die zweite Zutat |
| `Zutat_3` | `Real` | Parameter für die dritte Zutat |

Der **Rezeptspeicher ist ein Array `Rezept[1..5]`** in `Rezeptspeicher [DB1000]`. Der Löschdatensatz enthält die Kennung `0` und eine leere beziehungsweise zurückgesetzte Rezeptbelegung. Die Datenfelder werden in `VISU_Austausch [DB150]` für das HMI bereitgestellt.

---

## 🧱 SPS-Programmstruktur

### Sendesteuerung

| Baustein | Sprache | Funktion |
|---|---|---|
| `Main_SCL [OB1]` | SCL | Zyklischer Aufruf der Rezeptverwaltung und der Sendekommunikation |
| `Rezepte_verwalten [FB1001]` | SCL | Zentraler Verwaltungsbaustein mit Multiinstanzen |
| `Rezept_anlegen [FB1002]` | SCL | Rezept speichern, ID und Speicherplatz prüfen |
| `Rezept_löschen [FB1003]` | SCL | Rezept anhand der ID entfernen |
| `Datensatz_anzeigen [FB1004]` | SCL | Rezept anhand der ID lesen und anzeigen |
| `Datensatz_ändern [FB1005]` | SCL | Vorhandene Rezeptdaten aktualisieren |
| `Datensatz_blättern [FB1006]` | SCL | Zwischen den fünf Rezeptpositionen navigieren |
| `COM_Sende_ST [FB500]` | FUP | Aktiver TCP-Verbindungsaufbau und Versand mit `TSEND` |
| `Rezeptspeicher [DB1000]` | DB | Rezeptdatensätze und Löschvorgabe |
| `Rezepte_verwalten_DB [DB1001]` | Instanz-DB | Zustände und Multiinstanzen des Rezeptverwalters |
| `VISU_Austausch [DB150]` | DB | HMI-Datenaustausch, Steuerbits, Fehlercode und Belegungszahl |
| `COM_Sende_ST_DB [DB500]` | Instanz-DB | TCP-Kommunikationszustände |
| `SendeSteuerung_Connection_DB [DB1]` | DB | TCP-Verbindungsparameter |

### Empfangssteuerung

| Baustein | Sprache | Funktion |
|---|---|---|
| `Main [OB1]` | KOP | Aufruf von Empfangskommunikation und FIFO-Verarbeitung |
| `Com_Empfang_ST [FB500]` | FUP | Passiver TCP-Empfang mit `TRCV` |
| `FIFO_Bearbeitung [FB251]` | SCL | Neue Aufträge in einen FIFO eintragen und erledigte Aufträge entfernen |
| `Com_Empfang_ST_DB [DB500]` | Instanz-DB | Kommunikationszustände und Empfangsschnittstelle |
| `FIFO_Bearbeitung_DB [DB251]` | Instanz-DB | FIFO-Array, Anzahl, Ein-/Ausgabeindizes und Fehlercodes |
| `EmpfangsSteuerung_Connection_DB [DB1]` | DB | TCP-Verbindungsparameter der Empfangs-SPS |
| `Arbeitsdaten` | Datenstruktur/DB | Empfangene Daten und Auftragsübergabe (in `OB1` verwendet) |

---

## 💻 SCL-Logik: Rezepte verwalten

### 1. Rezept anlegen

`FB1002` arbeitet mit einer positiven Flanke am Befehl `Anforderung`. Der Baustein prüft die ID auf `0`, sucht nach bereits vorhandenen IDs, kontrolliert den Rezeptnamen und speichert in den ersten freien der fünf Datensätze.

Auszug aus dem Projektcode:

```scl
// ID 0 ist als freier Speicherplatz reserviert
IF #Visu_Rezeptdaten.Rezept_ID = 0 THEN
    #Fehlercode := -80;
    RETURN;
END_IF;

// Eindeutigkeit der Rezept-ID prüfen
FOR #index := 1 TO 5 DO
    IF #Datenspeicher[#index].Rezept_ID = #Visu_Rezeptdaten.Rezept_ID THEN
        #Fehlercode := -90;
        RETURN;
    END_IF;
END_FOR;

// Freie Speicherposition ermitteln
FOR #index := 1 TO 5 DO
    IF #Datenspeicher[#index].Rezept_ID = 0 THEN
        #Datenspeicher[#index] := #Visu_Rezeptdaten;
        #Datenspeicher[#index].Position := #index;
        #Visu_Rezeptdaten.Position := #index;
        RETURN;
    END_IF;
END_FOR;
```

### 2. Rezept anzeigen, ändern und löschen

- **Anzeigen (`FB1004`):** Die Rezept-ID wird in `Rezept[1..5]` gesucht. Bei einem Treffer wird der Datensatz in die HMI-Anzeige kopiert.
- **Ändern (`FB1005`):** Die Rezept-ID bestimmt den zu aktualisierenden Datensatz. Die Daten werden bei einem Treffer überschrieben.
- **Löschen (`FB1003`):** Der passende Datensatz wird durch `Rezeptspeicher.Löschblock` ersetzt, sodass die Speicherposition wieder frei wird.
- **Blättern (`FB1006`):** Die Position wird bei jeder Tastenflanke erhöht oder verringert. Nach Fach 5 folgt Fach 1 und umgekehrt.

### 3. Zentrale Verwaltung in `FB1001`

`Rezepte_verwalten [FB1001]` ruft die einzelnen Funktionsbausteine als **Multiinstanzen** auf und führt die Anzahl belegter Speicherplätze nach. Zusätzlich setzt eine positive Flanke am HMI-Signal `ACK_Fehler` den angezeigten Fehlercode zurück.

```scl
// Anzahl belegter Datensätze ermitteln (Originalauszug)
"VISU_Austausch".Anzahl_Rezepteinträge := 0;
FOR #index := 1 TO 5 DO
    IF "Rezeptspeicher".Rezept[#index].Rezept_ID <> 0 THEN
        "VISU_Austausch".Anzahl_Rezepteinträge :=
            "VISU_Austausch".Anzahl_Rezepteinträge + 1;
    END_IF;
END_FOR;
```

---

## 📥 Empfang und FIFO-Auftragsspeicher

Die Empfangssteuerung empfängt einen Datensatz über den Baustein `Com_Empfang_ST [FB500]`. Nach einem neuen Empfangsereignis (`NDR`) übergibt `OB1` die Daten an `FIFO_Bearbeitung [FB251]`.

Der FIFO unterstützt **fünf Aufträge**. Der SCL-Code führt für die Verwaltung die Variablen `Inputindex`, `Outputindex`, `Anzahl_Inhalt` sowie die Löschvorgabe. Beim Empfangen wird der Datensatz am Eingabeindex gespeichert, die Anzahl erhöht und der Eingabeindex weitergestellt. Nach dem Signal `Auftrag_erledigt` wird der älteste Eintrag am Ausgabeindex zurückgesetzt und die Anzahl reduziert.

> **Implementierungshinweis:** Im dokumentierten SCL-Code werden Eingabe- und Ausgabeindex nur dann auf `1` gesetzt, wenn sie außerhalb von `1..5` liegen. Beim Schreiben wird der Index anschließend erhöht. Die zyklische Funktion ist daher anhand von Online-Tests zu prüfen; der FIFO ist als Übungsimplementierung und nicht als bereits validierter Produktions-Auftragspuffer zu verstehen.

---

## 🖥️ HMI-Bedienung – WinCC Runtime Advanced

![WinCC Runtime Advanced – Rezeptdaten](docs/WinCC_Rezeptverwaltung.png)

Die gelbe Bedienoberfläche zeigt folgende Elemente:

| HMI-Element | Aufgabe |
|---|---|
| **Position** (Pfeiltasten) | Zwischen Rezeptpositionen wechseln |
| **ID Nummer** | Eindeutige Rezept-ID eingeben |
| **Anlegen** | Neue Rezeptdaten speichern |
| **Löschen** | Datensatz anhand der ID löschen |
| **Anzeigen** | Vorhandenen Datensatz abrufen |
| **Ändern** | Aktuelle Werte im gespeicherten Rezept aktualisieren |
| **Versenden** | Angezeigten Rezeptdatensatz an den Kommunikationsbaustein übergeben |
| **Rezeptname** | Rezeptbezeichnung eingeben/anzeigen |
| **Menge** | Menge des Rezepts |
| **Rührzeit in s** | Rührdauer anzeigen bzw. eingeben |
| **Zutat 1–3** | Drei Rezeptparameter |
| **aktuell belegt** | Anzahl gespeicherter Rezeptdatensätze |
| **Fehlercode** | Fehlerstatus der Rezeptverwaltung |
| **quittieren** | Fehlercode zurücksetzen |

**Beispiel aus dem Screenshot:** Die Anzeige zeigt `aktuell belegt = 2`, `Fehlercode = 0` und `Position = 0`. Dieser Wert entspricht einer dargestellten Momentaufnahme; die gespeicherten Rezeptpositionen im DB haben die Indizes **1 bis 5**.

---

## ⚠️ Fehlercodes und Plausibilitätsprüfungen

| Fehlercode | Quelle / Bedeutung |
|---|---|
| `0` | Kein angezeigter Fehler bzw. Fehler zurückgesetzt |
| `-10` | Rezeptspeicher voll (`FB1002`); beim FIFO: kein zu entfernender Auftrag |
| `-20` | Rezept-ID nicht gefunden (`FB1003/FB1004/FB1005`); beim FIFO: Auftragspuffer voll |
| `-80` | Rezept-ID `0` nicht zulässig |
| `-90` | Rezept-ID bereits vergeben |
| `-100` | Rezeptname fehlt |

**Wichtig:** Die Fehlercodes sind **bausteinabhängig**. In der Rezeptverwaltung und im FIFO können dieselben negativen Zahlen unterschiedliche Bedeutungen haben.

---

## 🧪 Testfälle und Funktionsprüfung

| Test | Erwartetes Ergebnis |
|---|---|
| Neues Rezept mit eindeutiger ID und Name anlegen | Rezept wird auf freiem Platz gespeichert |
| ID `0` anlegen | Fehlermeldung `-80` |
| Vorhandene ID erneut anlegen | Fehlermeldung `-90` |
| Rezeptname leer lassen | Fehlermeldung `-100` |
| Mehr als fünf Rezepte anlegen | Speicher-voll-Meldung `-10` |
| Rezept über ID anzeigen | Rezeptparameter werden in WinCC geladen |
| Vorhandenes Rezept ändern | Neue Daten werden an derselben Rezept-ID gespeichert |
| Rezept über ID löschen | Platz wird frei; `aktuell belegt` sinkt |
| Position mit Pfeilen wechseln | Anzeige springt zyklisch durch die fünf Positionen |
| Versenden | `TSEND` überträgt Rezeptdaten, `TRCV` meldet Empfang |
| FIFO mit fünf offenen Aufträgen befüllen | Weitere Eintragung wird abgewiesen (`-20` im FIFO) |
| Empfangenen Auftrag als erledigt markieren | FIFO-Eintrag wird entfernt und die Anzahl reduziert |

Die Tabelle beschreibt **Prüfszenarien**. Der bereitgestellte Screenshot dokumentiert die WinCC-Bedienoberfläche, jedoch kein vollständiges Prüfprotokoll für sämtliche Kommunikations- und Fehlerfälle. Das Projekt wurde hier nicht in TIA Portal geladen oder online ausgeführt.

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

---

*Dokumentation eines SPS-Lernprojekts zur strukturierten Rezeptverwaltung und Kommunikation zwischen zwei S7-1500-Steuerungen.*
