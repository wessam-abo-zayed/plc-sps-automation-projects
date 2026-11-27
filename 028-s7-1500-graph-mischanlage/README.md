# 028 – S7-1500 Mischanlage mit S7-GRAPH

**Automatisierung einer dreistufigen Mischanlage mit parallelen Prozessabläufen, Füllstandsüberwachung, temperaturgeführter Schaltfolge und Analogwertskalierung.**

| Merkmal | Beschreibung |
| --- | --- |
| Steuerung | Siemens SIMATIC S7-1500 – CPU 1516F-3 PN/DP |
| Engineering | TIA Portal V17 / STEP 7 |
| Programmiersprachen | S7-GRAPH (Schrittkette) und FUP (Bausteinaufruf / Skalierung) |
| Ablaufbaustein | `Ablauf_Mischanlage [FB125]` mit `Ablauf_Mischanlage_DB [DB125]` |
| Hilfsbaustein | `Skalieung Analogeingänge [FC300]` (Schreibweise im Projekt) |
| Prozess | Dosieren, Mischen, Erwärmen, Umfüllen und Entleeren |
| Projekttyp | SPS-Lern- und Dokumentationsprojekt |

## 1. Projektübersicht

In diesem Projekt wird eine Mischanlage mit **drei Vorratsbehältern und drei Prozessbehältern** automatisiert. Die Anlage soll zwei Teilprozesse parallel ausführen, die Produkte anschließend in einem dritten Behälter zusammenführen, aufheizen und als Fertigprodukt ablassen.

Das Projekt zeigt insbesondere die Modellierung einer **Parallelverzweigung mit anschließender Synchronisation** in S7-GRAPH. Die Aktoren werden durch GRAPH-Schrittaktionen angesteuert; Prozesswerte werden über Merkerwörter und einen FUP-Skalierungsbaustein verarbeitet.

### Anlagenschema

![Technologisches Schema der Mischanlage](docs/images/anlagenschema.png)

*Abbildung aus der mitgelieferten Aufgabenstellung `Mischanlage.pdf`.*

## 2. Funktionsablauf

Nach dem Einschalten über `S0` und einer Startanforderung über `S1` werden – bei leeren Prozessbehältern – zwei Teilprozesse parallel gestartet.

**Teilprozess A – Behälter 1**

1. Vorratsbehälter 1 füllt Behälter 1 bis zum Wert **4.000** (`1Y1`).
2. Vorratsbehälter 2 füllt Behälter 1 anschließend bis **10.000** (`2Y1`).
3. Rührwerk `M1` und `Heizung1` werden eingeschaltet, bis der programmierte Temperatur-Sollwert **60 °C** erreicht ist.

**Teilprozess B – Behälter 2**

1. Vorratsbehälter 3 befüllt Behälter 2 bis **10.000** (`3Y1`).
2. Anschließend wird Rührwerk `M2` eingeschaltet.

**Gemeinsamer Folgeprozess – Behälter 3**

1. Nach der Synchronisation der parallelen Zweige öffnen `4Y1` und `5Y1` zum Umfüllen beider Inhalte in Behälter 3.
2. Die implementierte Übergangsbedingung verlangt, dass Behälter 1 und 2 leer sind und Behälter 3 einen Füllstand von mindestens **20.000** erreicht hat.
3. Rührwerk `M3` und `Heizung2` werden aktiviert, bis **90 °C** erreicht sind.
4. Danach wird das Fertigprodukt über `6Y1` abgelassen. Wenn Behälter 3 leer ist, springt die Ablaufkette in den Warte-/Startschritt zurück.

> Die Zahlen 4.000, 10.000 und 20.000 sind die im Projekt verwendeten Füllstandswerte. Eine physikalische Einheit (z. B. Liter) ist in der Aufgabenstellung nicht angegeben.

## 3. S7-GRAPH: Schrittfolge und Parallelverzweigung

Der Funktionsbaustein `FB125` enthält **10 Schritte (S1–S10)** und **9 Transitionen (T1–T9)**. S1 ist der Initialschritt.

![S7-GRAPH-Schrittkette mit parallelen Zweigen](docs/images/graph-schrittkette.png)

| Schritt | Funktion | Aktion im GRAPH-Baustein |
| --- | --- | --- |
| **S1** | Initialschritt / Freigabe abwarten | – |
| **S2** | Start- und Leerstandsbedingungen prüfen | – |
| **S3** | Behälter 1 aus Vorratsbehälter 1 füllen | `1Y1` (N) |
| **S4** | Behälter 1 aus Vorratsbehälter 2 weiterfüllen | `2Y1` (N) |
| **S5** | Inhalt in Behälter 1 rühren und erwärmen | `M1`, `Heizung1` (N) |
| **S6** | Behälter 2 aus Vorratsbehälter 3 füllen | `3Y1` (N) |
| **S7** | Inhalt in Behälter 2 rühren | `M2` (N) |
| **S8** | Inhalte von Behälter 1 und 2 umfüllen | `4Y1`, `5Y1` (N) |
| **S9** | Mischung in Behälter 3 rühren und auf 90 °C erwärmen | `M3`, `Heizung2` (N) |
| **S10** | Fertigprodukt aus Behälter 3 ablassen | `6Y1` (N) |

**Wesentliche Übergangsbedingungen aus der Implementierung:**

| Transition | Bedingung |
| --- | --- |
| `T1` | `S0` eingeschaltet |
| `T2` | `S1` betätigt und `MW20 = 0`, `MW22 = 0`, `MW24 = 0` |
| `T3` | `MW20 >= 4000` |
| `T4` | `MW20 >= 10000` |
| `T5` | `MW26 == 60` **und** `MW22 >= 10000` (Synchronisation) |
| `T6` | `MW22 >= 10000` |
| `T7` | `MW20 == 0` und `MW22 == 0` und `MW24 >= 20000` |
| `T8` | `MW28 >= 90` |
| `T9` | `MW24 == 0` → Rückkehr zu S2 |

Die Verzweigung entsteht **nach S2**: Der linke Zweig bearbeitet Behälter 1 (`S3`–`S5`), der rechte Behälter 2 (`S6`–`S7`). Über `T5` wird die Fortsetzung nach `S8` koordiniert.

## 4. Bausteinstruktur

| Baustein | Sprache | Aufgabe |
| --- | --- | --- |
| `Main [OB1]` | FUP | Zyklischer Programmaufruf |
| `Ablauf_Mischanlage [FB125]` | GRAPH | Schrittkette, Parallelverzweigung und Aktoraktionen |
| `Ablauf_Mischanlage_DB [DB125]` | DB | Instanzdaten des GRAPH-Funktionsbausteins |
| `Skalieung Analogeingänge [FC300]` | FUP | Skalierung der beiden analogen Temperaturwerte |

In `OB1` wird zuerst `FC300` zur Analogwertskalierung und anschließend `FB125` aufgerufen. Die im Baustein verwendete Kennung `N` bedeutet, dass die jeweilige Aktion während des aktiven Schritts angesteuert wird.

## 5. E/A-Belegung und Prozesswerte

### Digitale Eingänge

| Adresse | Symbol | Funktion |
| --- | --- | --- |
| `%E0.0` | `S0 Hauptschalter` | Hauptschalter |
| `%E0.1` | `S1 Start` | Starttaster |

### Digitale Ausgänge

| Adresse | Symbol | Funktion |
| --- | --- | --- |
| `%A0.0` | `1Y1` | Ablassventil Vorratsbehälter 1 |
| `%A0.1` | `2Y1` | Ablassventil Vorratsbehälter 2 |
| `%A0.2` | `3Y1` | Ablassventil Vorratsbehälter 3 |
| `%A0.3` | `4Y1` | Ablassventil Behälter 1 |
| `%A0.4` | `5Y1` | Ablassventil Behälter 2 |
| `%A0.5` | `6Y1` | Ablassventil Behälter 3 |
| `%A0.6` | `M1` | Rührwerk Behälter 1 |
| `%A0.7` | `M2` | Rührwerk Behälter 2 |
| `%A1.0` | `M3` | Rührwerk Behälter 3 |
| `%A1.1` | `Heizung1` | Heizung Behälter 1 |
| `%A1.2` | `Heizung2` | Heizung Behälter 3 |

### Analogeingänge und Prozesswerte

| Adresse | Projektvariable | Bedeutung |
| --- | --- | --- |
| `%EW4` | `Temperaturwert_Beh1_roh` | Analoger Rohwert der Temperatur in Behälter 1 |
| `%EW6` | `Temperaturwert_Beh3_roh` | Analoger Rohwert der Temperatur in Behälter 3 |
| `%MW20` | `Inhalt Behälter 1` | Füllstand Behälter 1 |
| `%MW22` | `Inhalt Behälter 2` | Füllstand Behälter 2 |
| `%MW24` | `Inhalt Behälter 3` | Füllstand Behälter 3 |
| `%MW26` | `Temperaturwert Beh 1` | Skalierte Temperatur Behälter 1 |
| `%MW28` | `Temperaturwert Beh 3` | Skalierte Temperatur Behälter 3 |

## 6. Analogwertskalierung

Im Baustein `FC300` werden die Temperaturrohwerte mit den Siemens-Anweisungen `NORM_X` und `SCALE_X` verarbeitet:

```text
Temperatur Behälter 1: %EW4 → NORM_X (0 ... 27648)
                                → SCALE_X (0 ... 100 °C) → %MW26

Temperatur Behälter 3: %EW6 → NORM_X (0 ... 27648)
                                → SCALE_X (0 ... 100 °C) → %MW28
```

Dadurch können die skalierten Werte direkt in den GRAPH-Transitionen mit den Temperatur-Sollwerten verglichen werden.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Plattform | Kontakt |
| --- | --- |
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |