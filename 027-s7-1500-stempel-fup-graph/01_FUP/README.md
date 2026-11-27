# Version 01 – Barcode-Stempeleinrichtung in FUP

[⬅ Zurück zur Projektübersicht](../README.md)

## Überblick

Diese Implementierung bildet die Barcode-Stempelsteuerung in **FUP** als Schrittkette aus BOOL-Speicherbits und Set-/Reset-Verknüpfungen ab. Die konfigurierte SPS ist eine **Siemens S7-1500 CPU 1516F-3 PN/DP** (TIA Portal V17).

## Programmstruktur

| Baustein | Funktion |
|---|---|
| `Main (OB1)` | Zyklischer Aufruf von `Ablauf_Stempel` |
| `Ablauf_Stempel (FB1)` | Ablauf- und Aktorlogik mit `Startschritt` und `Schritt_1` bis `Schritt_8` |
| `Ablauf_Stempel_DB (DB1)` | Speichert Schrittmerker, Ablaufzustände und Timerdaten |
| `TON` | Stempelhaltezeit `T#2s` |

Der Startschritt wird mit einer Startimpuls-/Sperrlogik initialisiert. Die Ablaufstufen setzen die Magnetventile für Vorschub, Stempel und Anschlag sowie den Motorschütz. Ein `Reset`-Eingang dient zum Zurücksetzen der gespeicherten Schritte und Ausgänge.

![FUP-Ausschnitt](../docs/images/02-fup-ablauf.png)

## Projektarchiv

[Graph_Uebung_Stempel_FUP_20260827_0825.zap17](Graph_Uebung_Stempel_FUP_20260827_0825.zap17)

## Referenz

[TIA-Portal-Bericht – FUP](../docs/A02_FUP_Stempel_20260826.pdf)

**Hinweis:** Das Archiv konnte als ZIP-Datei geprüft werden. Eine erfolgreiche Übersetzung und Ausführung in TIA Portal V17 ist hier nicht nachgewiesen.
