# 🚀 Projekt 020 – Schrittregler mit Siemens S7-1500 (CONT_S / FB42)

**Temperaturregelung mit einem schrittweise arbeitenden Stellglied in TIA Portal V17**

## 📌 Projektübersicht

Dieses SPS-Projekt demonstriert die Anwendung eines **Schrittreglers** mit einer **Siemens SIMATIC S7-1500 (CPU 1516F-3 PN/DP)**. Im Mittelpunkt steht der Siemens-Regelungsbaustein **`CONT_S (FB42)`**, der aus dem Vergleich von Sollwert und Istwert zwei Stellsignale erzeugt:

- `QLMNUP`: Stellglied öffnen / Stellwert erhöhen
- `QLMNDN`: Stellglied schließen / Stellwert verringern

Die beiden Signale werden in der dokumentierten FUP-Logik verwendet, um den Analogausgang `Stellwert` (`%AW4`) schrittweise zu verändern. Damit lässt sich das Verhalten eines zeitgesteuerten motorischen Stellglieds in einer beispielhaften **Temperaturregelstrecke** untersuchen.

> **Abgrenzung:** Anders als ein kontinuierlicher Regler mit direkter Stellgrößenausgabe arbeitet `CONT_S` hier mit den Richtungssignalen **AUF** und **ZU**. Das Projekt verwendet den klassischen Siemens-Baustein `CONT_S`, nicht `PID_Compact`.

---

## 🎯 Projektziele

- Einen klassischen Schrittregler (`CONT_S`) in TIA Portal parametrieren
- Analoge Eingangsgrößen mit `SCALE (FC105)` auf einen Bereich von 0 bis 100 skalieren
- Sollwert und Istwert zyklisch vergleichen
- Richtungssignale zum Öffnen und Schließen eines Stellglieds verarbeiten
- Einen analogen Ausgang durch definierte Inkremente erhöhen oder verringern
- Reglerparameter, Schaltzeiten und die Totzone nachvollziehen
- SPS-Variablen und das Reglerverhalten über eine Beobachtungstabelle kontrollieren

---

## ⚙️ Hardware und Software

| Komponente | Projektkonfiguration |
|---|---|
| Engineering | Siemens TIA Portal V17 |
| Steuerung | SIMATIC S7-1500 – CPU 1516F-3 PN/DP |
| CPU-Firmware | V2.9 |
| Digital-Eingänge | DI 32x24VDC HF |
| Digital-Ausgänge | DQ 32x24VDC/0.5A ST |
| Analog-Eingänge | AI 8xU/I/RTD/TC ST |
| Analog-Ausgänge | AQ 4xU/I ST |
| Programmiersprache | FUP (Funktionsplan) |
| Regler | `CONT_S (FB42)` |
| Instanz-Datenbaustein | `CONT_S_DB (DB1)` |
| Projektbezeichnung in TIA Portal | `07_Schrittregler_1500_260819_MEINE` |

Die CPU ist eine fehlersichere Baugruppe. **Eine sicherheitsgerichtete Steuerungsfunktion wird mit dieser Projektdokumentation jedoch nicht nachgewiesen.**

---

## 🧱 SPS-Programmstruktur

| Baustein | Typ | Aufgabe |
|---|---|---|
| `Main (OB1)` | Organisationsbaustein | Zyklischer Hauptprogrammbereich |
| `Cyclic interrupt (OB30)` | Organisationsbaustein | Analoge Signalaufbereitung, Aufruf des Schrittreglers und Stellwertänderung |
| `SCALE (FC105)` | Funktion | Skalierung von analogen Rohwerten nach `REAL` |
| `CONT_S (FB42)` | Funktionsbaustein | Berechnung der Schrittreglersignale `QLMNUP` und `QLMNDN` |
| `CONT_S_DB (DB1)` | Datenbaustein | Instanzdaten und Parameter des Schrittreglers |

### Netzwerke in `OB30`

| Netzwerk | Inhalt |
|---|---|
| 1 – Regelgröße | `SCALE`: `%EW6` → `%MD40` (`Istwert_Real`) |
| 2 – Sollwert | `SCALE`: `%EW8` → `%MD44` (`Sollwert_Real`) |
| 3 – Schrittregler | Aufruf von `CONT_S (FB42)` mit `CONT_S_DB (DB1)` |
| 4 – `LMNUP` | Wenn zulässig: Erhöhung von `%AW4` um `2765` |
| 5 – `LMNDN` | Wenn zulässig: Verringerung von `%AW4` um `2765` |

**Hinweis zur Zykluszeit:** Am Eingang `CYCLE` des Reglers ist `T#1S` eingetragen. Das tatsächliche Aufrufintervall von `OB30` muss in der CPU-Konfiguration mit diesem Wert übereinstimmen; die Bausteinparametrierung allein belegt das eingestellte Weckalarm-Intervall nicht.

---

## 🔄 Funktionsprinzip

1. Die SPS liest den analogen Istwert über `%EW6` und den Sollwert über `%EW8` ein.
2. Zwei `SCALE`-Aufrufe wandeln die Rohwerte in den Bereich **0 bis 100** um.
3. `CONT_S` verarbeitet die beiden `REAL`-Werte und bestimmt den Regelfehler.
4. Der Schrittregler setzt – abhängig vom Regelbedarf und seinen Zeitparametern – das Ausgangssignal `QLMNUP` oder `QLMNDN`.
5. Die FUP-Logik erhöht bzw. verringert `Stellwert` an `%AW4` in festen Schritten.
6. Bei ausbleibendem Stellbefehl erfolgt in den dokumentierten ADD-/SUB-Netzwerken keine Änderung des Stellwerts.

```text
Analoger Sollwert (%EW8) ── SCALE ─┐
                                   │
                                   ▼
                              CONT_S (FB42)
                                   ▲
                                   │
Analoger Istwert (%EW6) ─── SCALE ─┘
                                   │
                      ┌────────────┴────────────┐
                      ▼                         ▼
               QLMNUP (%M4.0)            QLMNDN (%M4.1)
                      │                         │
                  ADD +2765                 SUB -2765
                      └────────────┬────────────┘
                                   ▼
                          Stellwert (%AW4)
```

### Stellwertänderung in FUP

Die im Projekt dokumentierte Logik lässt sich vereinfacht so darstellen:

```text
Wenn QLMNUP = TRUE und Stellwert < 27650:
    Stellwert := Stellwert + 2765

Wenn QLMNDN = TRUE und Stellwert > 0:
    Stellwert := Stellwert - 2765
```

Der Wert `2765` entspricht ungefähr **10 %** des im Programm verwendeten Vergleichswerts `27650`. Die Grenzvergleiche erfolgen *vor* der Addition bzw. Subtraktion. Eine gesonderte Sättigungsfunktion, die jeden beliebigen Ausgangswert auf exakt `0 ... 27650` begrenzt, ist in diesen Netzwerken nicht dargestellt.

---

## 🧠 Parametrierung des Schrittreglers

Die folgenden Werte stammen aus dem Bausteinaufruf in `OB30`:

| Parameter | Wert | Funktion |
|---|---|---|
| `COM_RST` | `FALSE` | Kein kompletter Neustart angefordert |
| `LMNS_ON` | `FALSE` | Externe Stellbefehle nicht zugeschaltet |
| `PVPER_ON` | `FALSE` | Verwendung des skalierten Istwerts `PV_IN` |
| `CYCLE` | `T#1S` | Regler-Abtastzeit im Aufruf |
| `GAIN` | `2.0` | Proportionalverstärkung |
| `TI` | `T#20S` | Nachstellzeit |
| `DEADB_W` | `1.0` | Breite der Totzone |
| `PV_FAC` | `1.0` | Faktor für die Istwertverarbeitung |
| `PV_OFF` | `0.0` | Offset der Istwertverarbeitung |
| `PULSE_TM` | `T#3S` | Mindestdauer eines Stellimpulses |
| `BREAK_TM` | `T#3S` | Mindestpausenzeit zwischen Stellimpulsen |
| `MTR_TM` | `T#30S` | Motorlaufzeit für den Stellweg |
| `DISV` | `0.0` | Störgrößeneingang |

Die Parameter `LMNR_HS`, `LMNR_LS`, `LMNUP` und `LMNDN` sind im gezeigten Aufruf mit `FALSE` beschaltet. Dadurch ist in dieser Darstellung keine externe Endlagensignalisierung an den Reglereingängen erkennbar.

---

## 📊 Signalübersicht und SPS-Adressen

| Variable | Datentyp | Adresse | Beschreibung |
|---|---|---|---|
| `Istwert` | `INT` | `%EW6` | Analoger Istwert (Rohwert) |
| `Tag_2` | `INT` | `%EW8` | Analoger Sollwert (Rohwert) |
| `Istwert_Real` | `REAL` | `%MD40` | Skalierter Istwert |
| `Sollwert_Real` | `REAL` | `%MD44` | Skalierter Sollwert |
| `Stellglied_öffnen` | `BOOL` | `%M4.0` | Öffnen / Stellwert erhöhen (`QLMNUP`) |
| `Stellglied_schließen` | `BOOL` | `%M4.1` | Schließen / Stellwert verringern (`QLMNDN`) |
| `Stellwert` | `INT` | `%AW4` | Schrittweise veränderter Analogausgang |
| `Kontrolle_Istwert` | `REAL` | `%MD48` | Kontrollwert der Regelgröße (`PV`) |
| `Kontrolle_Differenz` | `REAL` | `%MD52` | Regelfehler (`ER`) |
| `Fehler_SCALE_Istwert` | `WORD` | `%MW80` | Status der Istwertskalierung |
| `Fehler_SCALE_Sollwert` | `WORD` | `%MW82` | Status der Sollwertskalierung |

Zur Überwachung enthält das Projekt eine **Beobachtungstabelle** für `Istwert` (`%EW6`), `Tag_2` (`%EW8`) und `Stellwert` (`%AW4`). Die analoge Ausgangsbaugruppe ist in der Hardwareprojektierung als Spannungsmodul mit **±10 V** projektiert.

---

## 🖼️ Programmausschnitte aus der Projektdokumentation

### Schrittregler `CONT_S` in `OB30`

![CONT_S-Aufruf im FUP-Netzwerk](Dokumentation/Abbildungen/CONT_S_Aufruf_OB30.png)

### Ausgang erhöhen (`QLMNUP`)

![Schrittweise Erhöhung des Analogausgangs](Dokumentation/Abbildungen/Stellwert_erhoehen_FUP.png)

### Ausgang verringern (`QLMNDN`)

![Schrittweise Verringerung des Analogausgangs](Dokumentation/Abbildungen/Stellwert_verringern_FUP.png)

Die Ausschnitte stammen aus der mitgelieferten **72-seitigen TIA-Portal-Projektdokumentation**, Seiten 14 und 15.

---

## 🧪 Inbetriebnahme und Prüfhinweise

Für eine reproduzierbare Prüfung in TIA Portal sind insbesondere folgende Schritte vorgesehen:

1. Das TIA-Portal-Archiv (`.zap17`) in **TIA Portal V17** dearchivieren.
2. Hardwarekonfiguration und Programmbausteine übersetzen und mögliche Meldungen prüfen.
3. Für die eingesetzte CPU das tatsächliche Aufrufintervall von `OB30` kontrollieren und mit `CYCLE = T#1S` abgleichen.
4. Die Zuordnung der analogen Eingänge `%EW6`, `%EW8` und des Ausgangs `%AW4` überprüfen.
5. Die Beobachtungstabelle für `Istwert`, `Tag_2` und `Stellwert` öffnen.
6. Den Sollwert kontrolliert ändern und die Signale `QLMNUP` sowie `QLMNDN` beobachten.
7. Die Schrittweite, die Grenzen, das Verhalten in der Totzone und die Mindestimpuls-/Pausenzeiten prüfen.
8. Vor Anschluss realer Aktoren geeignete Hardware-Endlagen, Abschaltbedingungen und Schutzfunktionen vorsehen.

**Teststatus:** Die Projektdateien und die Dokumentation liegen vor. Ein erfolgreicher Online-Test, eine reale Temperaturmessung und eine vollständige Hardware-Inbetriebnahme sind durch die bereitgestellten Unterlagen allein **nicht nachgewiesen**.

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

*Projekt aus einer SPS-Weiterbildung – Dokumentation auf Grundlage des TIA-Portal-Projektreports und des bereitgestellten Projektarchivs.*
