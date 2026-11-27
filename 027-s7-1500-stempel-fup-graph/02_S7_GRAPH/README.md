# Version 02 – Barcode-Stempeleinrichtung mit S7-GRAPH

[⬅ Zurück zur Projektübersicht](../README.md)

## Überblick

Diese Variante verwendet die grafische Ablaufprogrammierung mit **S7-GRAPH**. Der Prozess wird als Schrittkette mit **S1–S9 (Initialschritt eingeschlossen)** und **T1–T9** dargestellt. Die konfigurierte SPS ist eine **Siemens S7-1500 CPU 1516F-3 PN/DP** in TIA Portal V17.

## Programmstruktur

| Baustein | Funktion |
|---|---|
| `Main (OB1)` | Aufruf des GRAPH-Funktionsbausteins |
| `Stempel_GRAPH (FB1)` | GRAPH-Schrittfolge mit Aktionen und Transitionen |
| `Stempel_GRAPH_DB (DB1)` | Instanzdaten der Schrittkette |
| `INIT_SQ` | GRAPH-Eingang zum Initialisieren der Kette |

Der Ablauf umfasst die Freigabe in Grundstellung, das Vorschieben des Deckels, das Absenken des Stempels, **2 Sekunden Haltezeit**, den Rückhub, das Absenken des Anschlags und den Weitertransport zum Auslauf. Schrittabhängige Aktionen setzen und rücksetzen die Ausgänge.

![GRAPH-Ablauf](../docs/images/03-s7-graph-ablauf-detail.png)

## Prüfhinweise

- Die letzte Transition `T9` ist im übergebenen PDF-Bericht nicht mit einer vollständigen Bedingung lesbar und sollte im TIA Portal geprüft werden.
- GRAPH-Standardfelder für Interlock und Supervision sind im Bericht sichtbar; `Meldungen aktivieren` steht dort auf `False`. Ein vollständiges Fehlerüberwachungskonzept ist damit nicht belegt.
- Das Originalarchiv ließ sich als ZIP prüfen; das Verhalten in TIA Portal und auf der realen SPS wurde nicht verifiziert.

## Projektarchiv

[Graph_Uebung_Stempel_Graph_20260828_0830.zap17](Graph_Uebung_Stempel_Graph_20260828_0830.zap17)

## Referenz

[TIA-Portal-Bericht – S7-GRAPH und FUP](../docs/A02_Graph_Stempel_260826.pdf)
