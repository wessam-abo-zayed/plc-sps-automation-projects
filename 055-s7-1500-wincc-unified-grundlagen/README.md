# 🚀 Projekt 055 – WinCC Unified Grundlagen mit Siemens S7-1500

**TIA Portal V17 · WinCC Unified PC Runtime · HMI/PLC-Kommunikation · Dynamisierung · Meldungen · Parametersätze · Online- und Archivkurven**

## 📌 Projektübersicht

Dieses Projekt dokumentiert die praktische Entwicklung einer **SIMATIC-WinCC-Unified-Visualisierung** mit einer **Siemens S7-1500** in **TIA Portal V17**. Die HMI läuft als **WinCC Unified PC Runtime** in einem Webbrowser. Ziel der Übungen ist die Kombination aus **symbolischer PLC-Kommunikation**, grafischer Bedienung, **Variablendynamisierung**, Alarmbehandlung, Parametersatzverwaltung, Trendaufzeichnung und Systemdiagnose.

Die beigefügten **zehn Runtime-Screenshots** zeigen die real aufgerufenen HMI-Bilder und ergänzen den exportierten TIA-Portal-Projektbericht um eine visuelle Dokumentation der Bedienoberfläche.

![WinCC Unified – Startbild mit Navigation und Benutzeranzeige](docs/bilder/01_Startbild_WinCC_Unified.png)

*Abbildung 1 – Startbild „Willkommen bei WinCC Unified“ mit Navigationsleiste, Benutzeranzeige und Uhr.*

### Projektfunktionen im Überblick

| Bereich | Inhalt |
| --- | --- |
| **Externe Variablen** | Datenaustausch HMI ↔ SPS, Analoganzeigen und bitweise Auswahlfelder |
| **Symbolische EA-Felder** | Text- und Grafiklisten mit wertabhängigen Darstellungen |
| **Animationen** | Farben, Transparenz, Positionierung, Motorzustand und Füllmuster |
| **Meldungen** | Bit- und Grenzwertmeldungen in einer Meldeanzeige |
| **Parametersätze** | Anzeige und Bedienung strukturierter Produkt-/Rezepturdaten |
| **Online-Kurven** | Visualisierung eines generierten Sinussignals und eines Taktsignals |
| **Archiv-Kurven analog** | Historische Trenddarstellung kontinuierlicher Werte |
| **Archiv-Kurven binär** | Zeitverlauf eines digitalen Schaltsignals |
| **Systemdiagnose** | Siemens-Systemmeldungen, Verbindungs- und Stationsstatus |
| **Benutzerverwaltung** | Anmeldung/Abmeldung und Anzeige des angemeldeten Benutzers |

---

## ⚙️ Hardware- und Softwarekonfiguration

| Komponente | Konfiguration im TIA-Projekt |
| --- | --- |
| **SPS** | SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| **Artikelnummer** | `6ES7 516-3FN01-0AB0` |
| **Firmware** | V2.9 |
| **PLC-Station** | `station-3-1516f` |
| **Engineering-Software** | Siemens **TIA Portal V17** |
| **PLC-Programmiersprache** | **FUP (Funktionsplan)** |
| **HMI-Station** | `Unified_MTP700` – im Projekt als **SIMATIC PC station** angelegt |
| **HMI-Runtime** | `HMI_RT_1 [WinCC Unified PC RT]`, V17.0.0.1 |
| **HMI-Verbindung** | `HMI_Verbindung_1` – Treiber `SIMATIC S7 1200/1500` |
| **PLC-IP-Adresse** | `192.168.0.1` |
| **HMI-IP-Adresse** | `192.168.0.3` |
| **Zugangspunkt** | `S7ONLINE` |
| **Projektarchiv** | `Grundlagen_Unified_20261117_20261117_1327.zap17` |

> **Wichtig:** Obwohl die PC-Station `Unified_MTP700` heißt, handelt es sich laut Projektbericht um **WinCC Unified PC Runtime**, nicht um den Nachweis eines physischen MTP700-Panels. Die Bildschirmfotos zeigen die Web-Runtime im Browser. Die CPU ist eine F-CPU; das Projekt dokumentiert keine sicherheitsgerichtete F-Anwendung.

## 🧩 SPS-Programmstruktur

Die folgenden Bausteine und ihre Aufgaben sind im mitgelieferten **TIA-Projektbericht** erkennbar:

| Baustein | Funktion |
| --- | --- |
| `Main [OB1]` | Zyklische Abarbeitung der FUP-Netzwerke |
| `DB_Meldungen [DB1]` | Bitfelder für Meldungen `Meldungen-01-16` und `Meldungen-17-32` |
| `DB_Brotteig [DB2]` | Strukturierte Beispieldaten für Zutaten und Mengen |
| `Sinus-Gen [FB100]` | Erzeugung eines Signals für die Kurvenanzeige |
| `Sinus-Gen_Instanz-DB [DB3]` | Instanzdaten für `FB100` |
| `Rezeptur_Brot` (UDT) | Strukturierter PLC-Datentyp für Produkt-/Zutatendaten |

### Funktionen von `Main [OB1]`

1. Übertragung des Systemtaktmerkerbytes `Clock_Byte` auf `%AB0`.
2. Kopieren von `Var_von_HMI [%MW10]` nach `Var_zum_HMI [%MW12]` mit `MOVE`.
3. Übertragung von Eingangswerten auf die Meldewörter im `DB_Meldungen`.
4. Aufruf des `Sinus-Gen [FB100]` mit der Zeitvorgabe `T#15s`; Bereitstellung von `Sinus-Kurve [%MW24]`.
5. Rücksetzen der vom HMI gesetzten Anforderungen nach deren Verarbeitung.

**Hinweis:** Die Screenshots belegen HMI-Ansichten in der Runtime. Sie ersetzen weder einen vollständigen PLC-Programmtest noch eine Prüfung aller einzelnen Funktionen auf physischer Hardware.

---

## 🖥️ 1. Startbild und Navigation

![Startbild – Willkommen bei WinCC Unified](docs/bilder/01_Startbild_WinCC_Unified.png)

Das Grundbild besteht aus einer Überschrift, einem zentralen Anzeigebereich, einer **Benutzeranzeige**, einer analogen Uhr sowie einer wiederkehrenden **Navigationsleiste**. Der Screenshot zeigt den angemeldeten Benutzer `admin` und die Schaltfläche **Abmelden**.

Über die Navigation gelangt man zu **Externe Variablen**, **Symbolische EA-Felder**, **Animationen**, **Meldungen**, **Parametersätze**, **Online-Kurven**, **Archiv-Kurven analog**, **Archiv-Kurven binär** und weiteren Ansichten. Der Button **System-Diag** öffnet die Systemdiagnose.

---

## 🔌 2. Externe Variablen und Datenaustausch zwischen PLC und HMI

![Externe Variablen – Anzeigen, Checkboxen, Options- und Listenfelder](docs/bilder/02_Externe_Variablen.png)

Diese Seite demonstriert die **symbolische Variablenanbindung an die S7-1500** und die Darstellung von PLC-Werten über verschiedene Bedienelemente:

- **Variablen zur PLC:** Eingabe bzw. Vorgabe eines Werts über ein Eingabefeld sowie eine grafische Rund-/Skalenanzeige.
- **Variablen von PLC:** Anzeige des übertragenen bzw. zurückgelesenen Werts.
- **Checkbox:** Bitweise Auswahl für die Bits 0 bis 7.
- **Optionsfeld:** Auswahl einer Option aus mehreren Bitpositionen.
- **Listenfeld:** Auswahl bzw. Darstellung von Einträgen für einzelne Bits.
- **Binär-/Dezimalwerte:** Zusätzliche Wertfelder dienen zur Kontrolle der jeweiligen Bitmuster.

### Relevante PLC-Variablen

| Variable | PLC-Adresse | Datentyp | Rolle |
| --- | --- | --- | --- |
| `Var_von_HMI` | `%MW10` | `Int` | Wert vom HMI in die SPS |
| `Var_zum_HMI` | `%MW12` | `Int` | PLC-Rückgabewert an das HMI |
| `Var_Checkbox` | `%MB14` | `Byte` | Checkbox-Bitfeld |
| `Var_Optionsfeld` | `%MB15` | `Byte` | Optionsfeld-Bitfeld |
| `Var_Listenfeld` | `%MB16` | `Byte` | Listenfeld-Bitfeld |

Die dargestellte Runtime zeigt beispielhaft einen eingegebenen/angezeigten Wert um `6230` sowie weitere Anzeigen. Diese Werte sind **Momentaufnahmen**; sie definieren keine festen Sollwerte.

### Lineare HMI-Skalierung

Im Projekt ist für `Var_von_PLC` eine Skalierung von **0–27648 (PLC)** nach **0–100 (HMI)** vorgesehen:

```text
HMI_Wert = PLC_Rohwert / 27648 * 100
```

| PLC-Rohwert | HMI-Anzeige |
| ---: | ---: |
| `0` | `0` |
| `6912` | `25` |
| `13824` | `50` |
| `20736` | `75` |
| `27648` | `100` |

Dies stellt eine **projektierte lineare Abbildung** dar. Das konkrete Rundungs- und Grenzwertverhalten kann je nach Datentyp und HMI-Objekt variieren.

---

## 🧾 3. Symbolische EA-Felder – Text- und Grafiklisten

![Symbolische EA-Felder – Textliste und Grafikliste](docs/bilder/03_Symbolische_EA_Felder.png)

Mit symbolischen E/A-Feldern werden **numerische Variablenwerte** in für den Bediener besser verständliche **Texte oder Grafiken** umgesetzt.

- Die **Text-Liste** zeigt im Screenshot den Zustand **„Grundstellung“**.
- Die **Grafik-Liste** verwendet grafische Symbole, darunter eine Darstellung eines Hauses.
- Die Bedienseite zeigt sowohl die **HMI-Seite** als auch eine **PLC-Seite** mit einem numerischen Wert.

Das Beispiel demonstriert die Verwendung wertabhängiger HMI-Objekte ohne manuelle Eingabe von Klartext für jeden Zustand.

---

## 🎨 4. Animationen – Farbe, Transparenz, Position und Füllstand

![Animationen – Farbsteuerung, Motor, Füllmuster und Tank](docs/bilder/04_Animationen.png)

Die Animationsseite enthält mehrere unabhängige Beispiele für die **Dynamisierung grafischer HMI-Objekte**:

| Funktion | Visualisierung / Bedienobjekt |
| --- | --- |
| **Farbsteuerung** | RGB-Eingabewerte **Rot, Grün, Blau** sowie Hex-Farbfeld |
| **Transparenz** | Einstellbarer Transparenzwert in Prozent |
| **Position** | Eingabe von `Position X` für die horizontale Verschiebung |
| **Motorstatus** | Motorgrafik mit Schalter `Aus` / Aktivierung |
| **Füllmuster** | Auswahl verschiedener Füll-/Darstellungsmuster |
| **Tankanzeige** | Grafischer Tank und skalierte Füllstandsanzeige |

Der Screenshot zeigt z. B. eine **grüne Farbanzeige** und die Werte `Rot = 0`, `Grün = 255`, `Blau = 0`.

### Farbvariablen im PLC-Projekt

| Variable | Adresse | Datentyp |
| --- | --- | --- |
| `Var_Farbe-PLC` | `%MD20` | `DWord` |
| `Var_Farbe_Tranparenz` | `%MB20` | `USInt` |
| `Var_Farbe_rot` | `%MB21` | `USInt` |
| `Var_Farbe_grün` | `%MB22` | `USInt` |
| `Var_Farbe_blau` | `%MB23` | `USInt` |

> `%MD20` umfasst die Einzelbytes `%MB20` bis `%MB23`. Diese **Adressüberlagerung ist für den zusammengesetzten Farbwert beabsichtigt bzw. bei Änderungen zu beachten**. Die Originalbezeichnung `Var_Farbe_Tranparenz` wird hier trotz Schreibabweichung übernommen.

---

## 🚨 5. Meldungen – Bitmeldungen, Analogmeldungen und Quittierung

![Meldeanzeige – WinCC Unified Alarme und Warnungen](docs/bilder/05_Meldungen.png)

Die Meldeanzeige bietet eine tabellarische Übersicht mit **Meldetext, Zeitstempel, Quittierstatus und Meldestatus**. Die Screenshot-Ansicht zeigt sowohl **Systemmeldungen** als auch projektierte **Analogmeldungen**.

### Bitmeldungen

Im `DB_Meldungen [DB1]` werden zwei `WORD`-Variablen für Meldebits bereitgestellt:

```text
DB_Meldungen
├── Meldungen-01-16 : WORD
└── Meldungen-17-32 : WORD
```

Die Projektierung verwendet einzelne Triggerbits und Meldeklassen wie **Alarm**, **Warning** und **Notification**.

### Analogmeldungen

| Meldung | HMI-Variable | Grenzwertbedingung | Klasse |
| --- | --- | --- | --- |
| `Analogmeldung_1` | `Var_von_PLC` | Wert **> 90** | Warning |
| `Analogmeldung_2` | `Var_von_PLC` | Wert **< 10** | Warning |

Die gelb hinterlegten Zeilen zeigen Grenzwertwarnungen; weitere Zeilen im Screenshot illustrieren **System- bzw. Kommunikationsereignisse**. Das Meldefenster bietet außerdem Steuerelemente zum Navigieren, Filtern und – je nach Berechtigung und Meldeart – Quittieren.

---

## 🧪 6. Parametersatz-Anzeige – strukturierte Produktdaten

![Parametersatz-Anzeige – Datensatz mit Zutaten und Mengen](docs/bilder/06_Parametersatz_Anzeige.png)

Auf der Seite **Parametersatz-Anzeige** können Parametersätze über eine Auswahlliste und eine Datensatznummer aufgerufen bzw. bearbeitet werden. Die Tabelle enthält die Felder **Name**, **Wert** und **Maßeinheit**. Sichtbar sind beispielsweise **Wasser**, **Salz**, **Treibmittel** und **Gewürzmischung**.

Der Screenshot zeigt einen beispielhaften Parametersatz mit der Bezeichnung **„salat“**, Nummer `1`, sowie unten die Statusmeldung **„Speichern erfolgreich“**. Das dokumentiert den angezeigten Speicherstatus dieser Runtime-Aufnahme, jedoch nicht einen separat geprüften späteren Wiederladevorgang.

### PLC-Datentyp `Rezeptur_Brot`

Im TIA-Projektbericht wird darüber hinaus ein UDT `Rezeptur_Brot` mit folgenden Bestandteilen beschrieben:

| Feld | Datentyp | Einheit im Projekt |
| --- | --- | --- |
| `Weizenmehl` | `Int` | kg |
| `Roggenmehl` | `Int` | kg |
| `Dinkelmehl` | `Int` | kg |
| `Wasser` | `Int` | Liter |
| `Salz` | `Int` | Gramm |
| `Treibmittel` | `Int` | Gramm |
| `Gewürzmischung` | `Int` | Gramm |

Der zugehörige PLC-DB ist `DB_Brotteig [DB2]`. Die angezeigte Bezeichnung **„salat“** ist eine Runtime-Auswahl und darf nicht als Name des PLC-UDT interpretiert werden.

---

## 📈 7. Online-Kurven – aktuelle Signale

![Online-Kurven – Sinus-Kurve und Clock-Kurve](docs/bilder/07_Online_Kurven.png)

Die Seite **Online-Kurven** stellt zwei laufende Signale in einem Zeitdiagramm dar:

- **`Clock-Kurve` (blau):** periodische Taktwertdarstellung.
- **`Sinus-Kurve` (rot):** Sinussignal eines SPS-Funktionsbausteins.
- **Bedienfunktionen:** Start/Stopp, Zeitfenster, Zoom und Navigation entlang der Zeitachse.
- **`Generator Aus`:** Schaltfläche zur Steuerung des Signalgenerators.

### Erzeugung im SPS-Programm

`Sinus-Gen [FB100]` wird von `Main [OB1]` mit der Zeitvorgabe **`T#15s`** aufgerufen. Die projektierte Variable `Sinus-Kurve` liegt auf `%MW24`; eine Takt-/Clock-Darstellung nutzt den Merkerbereich um `%MW26`.

Der Screenshot dokumentiert **sichtbare Kurvenwerte in der aktiven Runtime**. Er belegt nicht, dass die Signale von realer Messtechnik stammen – es handelt sich im Projekt um eine Signal-/Kurvensimulation.

---

## 📊 8. Archiv-Kurven analog – historische Trends

![Archiv-Kurven analog – historische Zeitverläufe](docs/bilder/08_Archiv_Kurven_Analog.png)

Die analoge Archivseite zeigt **gespeicherte Zeitverläufe** des Taktsignals und der Sinuskurve. Im Unterschied zur Online-Kurve dient die Archivdarstellung dazu, Daten zu einem bereits vergangenen Zeitpunkt **rückblickend** zu betrachten.

- Darstellung der **`Clock-Kurve`** und **`Sinus-Kurve`** im gemeinsamen Zeitdiagramm.
- Zeitachse mit Datums- und Zeitangaben.
- Navigations-, Zoom- und Zeitfensterfunktionen.
- Auswahl und Betrachtung eines markierten Zeitpunkts.

Die Aufnahme zeigt eine sichtbare **historische Kurvendarstellung**. Einstellungen wie Aufzeichnungszyklus, Aufbewahrungsdauer und Speicherort können im TIA-Projekt nachgeprüft werden.

---

## 🔄 9. Archiv-Kurven binär – digitale Zustände

![Archiv-Kurven binär – digitale Signalzustände](docs/bilder/09_Archiv_Kurven_Binaer.png)

Die Seite **Archiv-Kurven binär** zeigt einen aufgezeichneten digitalen Zustandsverlauf. Im Screenshot ist der Signalname **`Binär_1`** zu sehen. Die Kurve wechselt zwischen zwei Zuständen und eignet sich damit zur Visualisierung von z. B. Schaltvorgängen, Taktbits oder Betriebszuständen.

Gegenüber einer analogen Kurve stehen hier die **Zustandswechsel** und ihre zeitliche Einordnung im Vordergrund. Die genaue PLC-Quelle von `Binär_1` ist aus dem Screenshot nicht eindeutig erkennbar und wird daher nicht behauptet.

---

## 🛠️ 10. System-Diagnose – Stationsstatus und Ereignisse

![System-Diagnose – Siemens Diagnosemeldungen](docs/bilder/10_System_Diagnose.png)

Die integrierte **System-Diagnose** zeigt eine Ereignisliste mit **Ereignisnummer**, **Datum/Uhrzeit**, **Ereignistext** und **Statussymbolen**. Die Ansicht umfasst Kommunikations- und Betriebsereignisse; am unteren Rand wird eine **S7-1500/ET200MP-Station** mit grünem Statusindikator dargestellt.

Damit können System- und Verbindungsinformationen während des Betriebs eingesehen werden. Der Screenshot dokumentiert die tatsächlich geöffnete Diagnoseansicht, ersetzt aber keine vollständige Auswertung des Diagnosepuffers oder einen Nachweis, dass während des gesamten Testzeitraums keinerlei Warnungen aufgetreten sind.

---

## 🧠 Technische Lerninhalte

Die Übung deckt mehrere Bereiche moderner Industrievisualisierung ab:

- **S7-1500 und WinCC Unified PC Runtime** über eine symbolische HMI-Verbindung koppeln.
- **Bedien- und Anzeigeobjekte** mit PLC- bzw. internen HMI-Variablen dynamisieren.
- **Byte-/Bitwerte** über Checkboxen, Optionsfelder und Listenfelder bedienen.
- **Grafische Dynamisierung** von Position, Farbe, Transparenz und Füllstand umsetzen.
- **Meldearchiv und Alarmklassen** einschließlich Bit- und Grenzwertmeldungen kennenlernen.
- **Parametersatzverwaltung** und strukturierte PLC-Datentypen einsetzen.
- **Online- und Archivkurven** für analoge bzw. binäre Signale verwenden.
- **Systemdiagnose und Benutzerverwaltung** in eine HMI-Oberfläche integrieren.

## ✅ Dokumentations- und Teststatus

Die **zehn Screenshots** zeigen die Anwendung in der **WinCC Unified PC Runtime im Webbrowser** und liefern visuelle Nachweise für die aufgerufenen Seiten, mehrere dargestellte Kurven, Alarmmeldungen, ein Parametersatzfenster sowie die Diagnoseanzeige.

**Verifiziert durch die bereitgestellten Unterlagen:** Projektstruktur, ausgewählte SPS-Bausteine, projektierte Verbindung, Variablennamen und Grenzwerte sowie das Erscheinungsbild der Runtime-Seiten.

**Nicht vollständig nachgewiesen:** Dauerstabilität der Kommunikation, Hardwarebetrieb außerhalb der Schulungsumgebung, vollständige Tests sämtlicher Speichern/Laden-/Quittierfunktionen und ein sicherheitstechnischer Abnahmetest.

---


## 👨‍💻 Projektbearbeitung und Dokumentation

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

*Dokumentation eines WinCC-Unified-Übungsprojekts, gestützt auf das Originalarchiv, den 160-seitigen TIA-Portal-Projektbericht und zehn Runtime-Aufnahmen.*
