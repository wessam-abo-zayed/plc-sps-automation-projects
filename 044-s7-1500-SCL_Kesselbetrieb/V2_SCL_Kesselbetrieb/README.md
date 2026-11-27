# 🏭 SCL-Kesselbetrieb – Version 2 (S7-1500)

**Projekt 044 | Siemens SIMATIC S7-1500 | SCL | WinCC Runtime Advanced | TIA Portal V17**

## 📌 Projektübersicht

Diese zweite Projektversion (**`V2_SCL_Kesselbetrieb`**) erweitert eine HMI-visualisierte Kesselüberwachung um die **statistische Auswertung gespeicherter Prozessdaten**. Eine Siemens **S7-1500 CPU 1516F-3 PN/DP** verarbeitet die Prozessgrößen **Druck**, **Temperatur** und **Füllstand**. Die erfassten Werte werden in einem **Ringspeicher mit 60 Einträgen** abgelegt und mit separaten SCL-Funktionen analysiert.

Die wesentlichen Auswertungen dieser Version sind:

- **Durchschnittsdruck** aus den gespeicherten Druckwerten
- **Minimale Temperatur** innerhalb der gespeicherten Messwerte
- **Maximaler Füllstand** innerhalb der gespeicherten Messwerte

Die Ergebnisse werden zusätzlich zu den aktuellen Prozesswerten auf einer **WinCC-Runtime-Advanced-Oberfläche** angezeigt. Weitere Bestandteile sind eine Betriebsfreigabe, eine Überdrucküberwachung, eine Warnlampe und ein simuliertes Ventilverhalten.

> **Hinweis zur Projektbenennung:** Das bereitgestellte TIA-Portal-Archiv und die PDF-Datei sind als Kesselbetrieb V2 benannt. **Innerhalb** der TIA-Dokumentation bzw. des `.zap17`-Archivs ist der ursprüngliche Projektname jedoch `A03_SCL_Montageband_SCL_V2_260925_20260928_1245` erhalten geblieben. Die enthaltenen Bausteine und die HMI-Ansicht beziehen sich tatsächlich auf den Kesselbetrieb. Der ursprüngliche Name wurde nicht nachträglich verändert.

---

## 🎯 Projektziele

- Industrielle Prozessdaten in **SCL (Structured Control Language)** verarbeiten
- Analoge Eingangsrohwerte in technische Einheiten umrechnen
- Drucküberschreitung mit Ventil- und Warnsignal verknüpfen
- Messwerte in einem **Ringpuffer (60 Datensätze)** speichern
- Statistikfunktionen mit unterschiedlichen **Schleifenarten** implementieren:
  - `FOR` – arithmetischer Mittelwert
  - `WHILE` – Minimumsuche
  - `REPEAT ... UNTIL` – Maximumsuche
- Aktuelle und berechnete Werte über **WinCC Runtime Advanced** visualisieren
- Datenhaltung in DBs, UDTs und Instanzdatenbausteinen strukturieren

---

## ⚙️ Hardware und Software

| Komponente | Konfiguration im Projekt |
|---|---|
| SPS | Siemens SIMATIC **S7-1500 CPU 1516F-3 PN/DP** |
| CPU-Firmware | **V2.9** |
| Engineering | **TIA Portal V17** |
| PLC-Programmiersprachen | **SCL** (Funktionen, Funktionsbaustein, OB35); **FUP** (OB1-Projekttyp) |
| Visualisierung | **SIMATIC WinCC Runtime Advanced V17** (PC-Station) |
| Analoge Eingänge | `AI 8xU/I/RTD/TC ST` |
| Analoge Ausgänge | `AQ 4xU/I ST` |
| Digitale E/A | `DI 32x24VDC HF`, `DQ 32x24VDC/0.5A HF` |
| Kommunikation | PROFINET / S7-HMI-Verbindung |
| HMI-/PLC-Adresse | HMI `192.168.0.2`, SPS-X1 `192.168.0.1` (Projektkonfiguration) |

Die CPU ist F-fähig, im dokumentierten Projekt ist die **F-Aktivierung jedoch deaktiviert**. Die dargestellte Drucküberwachung ist somit **keine nachgewiesene funktionale Sicherheitsschaltung**.

---

## 🖥️ HMI-Visualisierung – Version 2

![HMI-Visualisierung des Kesselbetriebs – Version 2](docs/images/kesselbetrieb-v2-hmi.png)

*Abbildung: HMI-Screenshot der Version 2 mit aktuellen Prozesswerten und Statistikfeldern.*

### Bedien- und Anzeigeelemente

| Element | Beschreibung |
|---|---|
| **Bereit** | Grüne Betriebsbereitschaftsanzeige |
| **Warnlicht** | Optische Warnanzeige bei Überdruck, im Programm taktgeführt |
| **Ventil** | Visualisierung des Ventilzustands |
| **Druck** | Einstell-/Simulationsschieberegler und aktuelle Druckanzeige in `bar` |
| **Temperatur** | Einstell-/Simulationsschieberegler und Temperaturanzeige in `°C` |
| **Füllstand** | Grafische Füllstandsanzeige und numerischer Wert in `m` |
| **Druck_Durchschnitt** | Berechneter Mittelwert gespeicherter Druckmessungen |
| **Temperatur_Minimum** | Kleinster gespeicherter Temperaturwert |
| **Fuellstand_Maximum** | Größter gespeicherter Füllstandswert |
| **Statusfeld** | Textanzeige des Betriebszustands |

### Im Screenshot sichtbare Beispielwerte

| Messgröße | Aktueller Prozesswert | Berechnete Statistik |
|---|---:|---:|
| Druck | `0,77 bar` | Durchschnitt: `3,05 bar` |
| Temperatur | `91,1 °C` | Minimum: `13,7 °C` |
| Füllstand | `2,50 m` | Maximum: `2,50 m` |

Die Werte stammen aus **einer HMI-Momentaufnahme**. Die verschiedenen aktuellen und statistischen Werte beziehen sich auf unterschiedliche Auswertungen und müssen nicht identisch sein. Die im Bild sichtbare Beschriftung „Nicht Bereit“ und die grüne Bereitschaftsanzeige werden hier nicht als bestätigter Online-Zustand interpretiert.

---

## 🧱 SPS-Programmstruktur

| Programmbaustein | Sprache | Aufgabe |
|---|---|---|
| `Main [OB1]` | FUP / eingebetteter SCL-Text | Zyklische Betriebsfreigabe und Drucküberwachung über `FC_Druck` |
| `FC_Druck [FC1]` | SCL | Druckskalierung, Überdruckerkennung und Blinksignal |
| `FB_Erfassen [FB1]` | SCL | Temperatur-/Füllstandsskalierung und Ringpufferbefüllung |
| `Cyclic interrupt [OB35]` | SCL | Zyklischer Aufruf der Erfassung, Drucksimulation und aller drei Statistikfunktionen |
| `FC_Durchschnitt [FC2]` | SCL | Arithmetischer Mittelwert des Drucks (`FOR`) |
| `FC_Minimum [FC3]` | SCL | Minimale Temperatur (`WHILE`) |
| `FC_Maximum [FC4]` | SCL | Maximaler Füllstand (`REPEAT ... UNTIL`) |
| `DB_Messung [DB1]` | DB | Aktuelle Werte, Messwertspeicher, Anzahl, Status und Statistik |
| `DB_HMI [DB2]` | DB | Bedien-, Zustands- und Rohwertvariablen |
| `FB_Erfassen_DB [DB3]` | Instanz-DB | Zustandsdaten des Erfassungs-FB, insbesondere `Index` |
| `UDT_Messwerte` | UDT | Struktur aus Druck, Temperatur und Füllstand |

### Datenhaltung

Der UDT fasst zusammengehörige Prozesswerte zusammen:

```scl
// Schematische Darstellung des dokumentierten UDT
TYPE UDT_Messwerte :
STRUCT
    Druck       : Real;
    Temperatur  : Real;
    Fuellstand  : Real;
END_STRUCT;
END_TYPE
```

In `DB_Messung [DB1]` sind insbesondere folgende Elemente hinterlegt:

| Variable | Typ | Bedeutung |
|---|---|---|
| `Aktuell` | `UDT_Messwerte` | Zuletzt berechnete Prozesswerte |
| `Werte` | `ARRAY[0..59] OF UDT_Messwerte` | Ringspeicher mit 60 Datensätzen |
| `Anzahl` | `INT` | Anzahl gültiger Einträge (bis 60) |
| `Fehler_Druck` | `WORD` | Rückgabestatus der Druckskalierung |
| `Fehler_Temperatur` | `WORD` | Rückgabestatus der Temperaturskalierung |
| `Fehler_Fuellstand` | `WORD` | Rückgabestatus der Füllstandsskalierung |
| `Druck_Durchschnitt` | `REAL` | Berechneter Druckmittelwert |
| `Temperatur_Minimum` | `REAL` | Kleinste aufgezeichnete Temperatur |
| `Fuellstand_Maximum` | `REAL` | Größter aufgezeichneter Füllstand |

---

## 🔌 Signalübersicht

Die folgenden Adressen stammen aus der PLC-Variablentabelle `Kesselbetrieb` des TIA-Projekts:

| Variable | Adresse | Typ | Funktion |
|---|---|---|---|
| `Aus_OK` | `%E0.0` | BOOL | Freigabe-/Stoppsignal |
| `Ein` | `%E0.1` | BOOL | Einschaltbefehl |
| `Bereit` | `%A0.0` | BOOL | Betriebsbereitschaftssignal |
| `Ventil` | `%A0.2` | BOOL | Ventilsignal |
| `Warnlicht` | `%A0.3` | BOOL | Optisches Warnsignal |
| `Roh_Druck` | `%EW4` | INT | Analogwert Druck |
| `Roh_Temperatur` | `%EW6` | INT | Analogwert Temperatur |
| `Roh_Fuellstand` | `%EW8` | INT | Analogwert Füllstand |

Die HMI arbeitet zusätzlich mit symbolischen Datenpunkten aus `DB_HMI` und `DB_Messung`.

---

## 💡 Funktionsbeschreibung

### 1. Betriebsfreigabe und Überdrucküberwachung

In `OB1` wird eine Selbsthaltung mit Ausschaltvorrang berechnet:

```scl
"DB_HMI".Bereit := "DB_HMI".Aus_OK
    AND ("DB_HMI".Ein OR "DB_HMI".Bereit);
```

Die Funktion `FC_Druck [FC1]` skaliert einen analogen Rohwert `0 ... 27648` auf `0 ... 4 bar` und meldet Überdruck ab **mehr als `3,0 bar`**:

```scl
// Codeauszug aus FC_Druck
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

Im Programm wird für `Takt` der PLC-Merker `Clock_1Hz` verwendet. Bei Überdruck setzt die Logik das Ventilsignal und erzeugt eine taktende Warnung.

### 2. Analogwertskalierung von Temperatur und Füllstand

`FB_Erfassen [FB1]` setzt die Messbereichsrohwerte um:

| Signal | Digitaler Rohwert | Prozesswertebereich |
|---|---|---|
| Druck | `0 ... 27648` | `0 ... 4 bar` |
| Temperatur | `0 ... 27648` | `0 ... 200 °C` |
| Füllstand | `0 ... 27648` | `0 ... 3 m` |

Die Skalierungsstatuswerte werden in `DB_Messung` abgelegt.

### 3. Messwerterfassung in einem Ringspeicher

Bei aktiver Freigabe werden die drei Prozesswerte in `DB_Messung.Werte[Index]` gespeichert. Nach dem letzten Eintrag beginnt die Aufzeichnung wieder bei Index `0`:

```scl
// Auszug aus FB_Erfassen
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

- Solange weniger als 60 Messungen vorliegen, wird `Anzahl` erhöht.
- Danach werden ältere Messwerte im Ringpuffer überschrieben.
- Die nachfolgende Statistik arbeitet mit den aktuell gespeicherten bis zu 60 Datensätzen.
- Die Messwertvariablen sind in der Dokumentation als **nicht remanent** konfiguriert.

### 4. Durchschnittlicher Druck – `FC_Durchschnitt [FC2]`

Der arithmetische Mittelwert wird über eine **`FOR`-Schleife** berechnet. Vor dem Teilen erfolgt eine Prüfung, ob eine gültige Anzahl von Messwerten vorliegt.

```scl
// Wesentlicher Codeauszug aus FC_Durchschnitt
#n := "DB_Messung".Anzahl;
#Summe := 0.0;
#FC_Durchschnitt := 0.0;

IF (#n > 0) AND (#n <= 60) THEN
    FOR #i := 0 TO #n - 1 DO
        #Summe := #Summe + "DB_Messung".Werte[#i].Druck;
    END_FOR;

    #FC_Durchschnitt := #Summe / INT_TO_REAL(#n);
END_IF;
```

### 5. Temperaturminimum – `FC_Minimum [FC3]`

Die erste gespeicherte Temperatur dient als Startwert. Mit einer **`WHILE`-Schleife** werden die weiteren Werte geprüft und bei Bedarf das Minimum aktualisiert.

```scl
// Kern der Minimumsuche in FC_Minimum
#Minimum := "DB_Messung".Werte[0].Temperatur;
#i := 1;

WHILE #i < #n DO
    IF "DB_Messung".Werte[#i].Temperatur < #Minimum THEN
        #Minimum := "DB_Messung".Werte[#i].Temperatur;
    END_IF;
    #i := #i + 1;
END_WHILE;
```

### 6. Füllstandsmaximum – `FC_Maximum [FC4]`

Die Auswertung verwendet **`REPEAT ... UNTIL`**, um alle gültigen Messwerte auf den höchsten Füllstand zu prüfen.

```scl
// Kern der Maximumsuche in FC_Maximum
#Maximum := "DB_Messung".Werte[0].Fuellstand;
#i := 0;

REPEAT
    IF "DB_Messung".Werte[#i].Fuellstand > #Maximum THEN
        #Maximum := "DB_Messung".Werte[#i].Fuellstand;
    END_IF;
    #i := #i + 1;
UNTIL #i >= #n
END_REPEAT;
```

**In `FC_Minimum` und `FC_Maximum` wird der Schleifenteil wie im TIA-Projekt nur ausgeführt, wenn `0 < Anzahl <= 60` gilt.** Bei fehlenden Messwerten liefern die Funktionen `0.0` zurück.

### 7. Zyklische Berechnung über `OB35`

In `Cyclic interrupt [OB35]` erfolgt der Aufruf von `FB_Erfassen_DB`, eine modellierte Reduzierung des Druckrohwerts bei Ventilaktivierung und anschließend die Berechnung der statistischen Kennwerte:

```scl
// Auszug aus OB35: Statistikaufrufe
"DB_Messung".Druck_Durchschnitt := "FC_Durchschnitt"();
"DB_Messung".Temperatur_Minimum := "FC_Minimum"();
"DB_Messung".Fuellstand_Maximum := "FC_Maximum"();
```

Die Reduzierung des simulierten Druckrohwerts wird in der Projektlogik durch eine Verringerung um `691` pro Ausführung bzw. einen unteren Ersatzwert `20736` beschrieben. Dies ist **Simulationslogik**, nicht die dokumentierte Ansteuerung eines realen Druckregelventils.

---

## 🔄 Programmablauf (vereinfacht)

```text
          Start / Betriebsfreigabe
                     |
                     v
          OB1: Druck überwachen
                     |
              Druck > 3 bar?
                /        \
              ja          nein
              |            |
     Ventil-/Warnsignal    Normalzustand
                \        /
                     v
            OB35 (zyklisch)
                     |
        Temperatur und Füllstand skalieren
                     |
        Bei Freigabe: Messwerte speichern
                     |
           Ringpuffer (max. 60)
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
      FOR          WHILE        REPEAT
     Mittelwert    Minimum       Maximum
       |             |             |
       +-------------+-------------+
                     |
                     v
           DB_Messung / WinCC HMI
```

---

## 🧪 Test und Diagnose

Sinnvolle Prüffälle für die Simulation in **S7-PLCSIM und WinCC Runtime Advanced**:

| Test | Erwartetes Verhalten laut Programmlogik |
|---|---|
| Druck kleiner/gleich `3,0 bar` | Kein Überdrucksignal durch `FC_Druck` |
| Druck größer als `3,0 bar` | `Ueberdruck = TRUE`, Warnung mit `Clock_1Hz` getaktet |
| Aufzeichnung ohne Freigabe | `FB_Erfassen` schreibt keine neuen Ringpuffereinträge |
| Erste gültige Messung | `Anzahl = 1`, Statistik basiert auf dem ersten Wert |
| 60 Messungen | Ringpuffer ist vollständig belegt |
| Weitere Messungen | Älteste Werte werden überschrieben; `Anzahl` bleibt bei 60 |
| Variierende Druckwerte | `FC_Durchschnitt` liefert arithmetischen Mittelwert |
| Variierende Temperaturen | `FC_Minimum` liefert den kleinsten gespeicherten Wert |
| Variierende Füllstände | `FC_Maximum` liefert den größten gespeicherten Wert |

**Testnachweis:** Der mitgelieferte HMI-Screenshot zeigt berechnete Statistikwerte. Eine vollständige Hardwareabnahme oder ein verifiziertes Protokoll aller oben genannten Testfälle liegt mit den hier dokumentierten Unterlagen nicht vor.

**Technische Prüfpunkte:** In `OB1` wird `"DB_HMI".Bereit` gebildet, während `OB35` das separate Symbol `"Bereit"` (`%A0.0`) verwendet. Vor einem realen Einsatz sollte die Signalzuordnung gezielt geprüft werden. Der Alarm- und Ventilmechanismus dient hier als Lern- und Simulationsprojekt und ist **nicht als sicherheitsgerichtete Kesselschutzfunktion** nachgewiesen.

---


## 🧠 Lernergebnisse

- Modulare SPS-Programmierung mit **Funktionen (FC), Funktionsbausteinen (FB), OBs und Datenbausteinen (DB)**
- Unterschiedliche Schleifenkonstrukte in **SCL**: `FOR`, `WHILE`, `REPEAT ... UNTIL`
- Mathematische Auswertung von gespeicherten **Prozessmesswerten**
- Anwendung eines **zyklischen Ringspeichers** mit 60 Elementen
- Analoge Messwertskalierung und Überdrucküberwachung
- **WinCC-HMI** zur Beobachtung aktueller und berechneter Prozessdaten
- Strukturierte Dokumentation und Versionierung von TIA-Portal-Projekten für GitHub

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
