# 042 – S7-1500F: Zweihand-Bedienpult mit integriertem Not-Halt

## Projektübersicht

Dieses Projekt behandelt die **sicherheitsgerichtete Zweihandbedienung einer Maschine mit integriertem Not-Halt** auf Basis einer **SIMATIC S7-1500F** und **STEP 7 Safety im TIA Portal**. Die beiden Bedientaster müssen innerhalb eines vorgegebenen Zeitfensters betätigt werden. Zusätzlich werden die Not-Halt-Funktion, die Rückführkontakte der Schütze sowie Fehler und Quittierungen berücksichtigt.

Die Funktionsbeschreibung orientiert sich am Siemens-Anwendungsbeispiel **„Zweihand-Bedienpult mit integriertem Not-Halt in SIL 3 / PL e“ (Beitrags-ID 21331100, V4.0, 03/2021)**. Zum Projekt gehört ein archiviertes TIA-Portal-V17-Projekt vom 18.09.2026. Die im Folgenden beschriebenen Funktionsabläufe stammen aus dem Anwendungsbeispiel; der tatsächliche Stand des archivierten SPS-Codes ist vor der praktischen Verwendung im TIA Portal zu prüfen.

> **Sicherheitshinweis:** Dieses Repository dient Lern-, Dokumentations- und Demonstrationszwecken. Ein Beispielprogramm, ein erfolgreicher Übersetzungslauf oder eine Simulation sind **kein Nachweis einer validierten Sicherheitsfunktion**. Für den Einsatz an einer realen Maschine sind eine anlagenbezogene Risikobeurteilung, vollständige Validierung, Prüfung der Verdrahtung und der Reaktionszeiten sowie eine dokumentierte Inbetriebnahme erforderlich. Die Bezeichnung *SIL 3 / PL e* bezieht sich auf das Siemens-Anwendungsbeispiel und ist keine eigenständige Zertifizierung dieses Projektarchivs.

## Ziele und Lerninhalte

- Zweihandsteuerung mit zwei **Antivalenttastern** (je ein Schließer und ein Öffner)
- Überwachung der **Gleichzeitigkeit** der linken und rechten Betätigung
- **Diskrepanzüberwachung** der Kontakte jedes Antivalenttasters
- Zweikanalige **Not-Halt-Auswertung** mit Quittierung
- Ansteuerung eines sicheren Ausgangs für einen simulierten Aktor
- Überwachung des **Rückführkreises** zweier Schütze (K1 und K2)
- Fehlerbehandlung, Passivierung und **Wiedereingliederung** der F-Peripherie
- Strukturierung von Standardprogramm und fehlersicherem Programm in STEP 7 Safety

## Verwendete Technik

| Komponente | Beschreibung |
| --- | --- |
| Steuerung | Siemens SIMATIC **CPU 1516F-3 PN/DP** |
| Dezentrale Peripherie | **ET 200SP**, Kommunikation über PROFINET/PROFIsafe |
| Standard-Eingänge | DI 8x24 V DC ST |
| Sichere Eingänge | F-DI 8x24 V DC HF |
| Sichere Ausgänge | F-DQ 4x24 V DC / 2 A PM HF |
| Bediengerät | SIRIUS Zweihand-Bedienpult mit linkem und rechtem Antivalenttaster und integriertem Not-Halt |
| Quittierung | Separater Quittiertaster |
| Rückführung | Zwei Schütze **K1/K2** mit Rücklesekontakten |
| Aktor im Beispiel | Leuchtmelder als Simulation der Maschine |
| Engineering | **TIA Portal / STEP 7 Safety**; das bereitgestellte Archiv enthält ein Projektformat für **V17** |

*Hinweis zur Versionshistorie:* Die Siemens-Dokumentation V4.0 beschreibt das ursprüngliche Anwendungsbeispiel unter STEP 7 Professional / Safety Advanced **V13 SP1**. Das hier abgelegte Projektarchiv hat das Format **`.zap17.sec`**; deshalb sind bei einer Öffnung bzw. Migration die tatsächlich verwendeten Geräte-, Firmware- und Safety-Versionen im TIA Portal zu kontrollieren.

## Funktionsweise

### 1. Zweihandbedienung

Das Zweihand-Bedienpult verhindert, dass die Maschine allein durch einen einzelnen Bedientaster gestartet wird:

1. Vor der ersten Freigabe wird die erforderliche **Quittierung** ausgeführt.
2. Beide Antivalenttaster müssen innerhalb des zulässigen Zeitfensters betätigt werden. Im Siemens-Beispiel gilt für die Gleichzeitigkeit der beiden Bedienungen **maximal 500 ms**.
3. Jeder Antivalenttaster besitzt einen Öffner- und einen Schließerkontakt. Die F-DI überwacht deren Plausibilität und die eingestellte **Diskrepanzzeit**.
4. Sind alle Freigabebedingungen erfüllt und liegt kein Sicherheits- oder Rückführfehler vor, wird die simulierte Maschine gestartet.
5. Die Simulation bleibt **maximal 4 Sekunden** aktiv. Wird einer der beiden Taster vorher losgelassen, stoppt sie unmittelbar.
6. Für einen erneuten Start müssen beide Taster losgelassen und danach erneut betätigt werden.

### 2. Not-Halt

Der integrierte Not-Halt wird über zwei sichere Eingangskanäle überwacht. Bei Betätigung wird der sichere Freigabepfad abgeschaltet. Nach dem Entriegeln ist vor einem erneuten Start eine **Quittierung** erforderlich. Das Entriegeln allein darf keinen automatischen Wiederanlauf bewirken.

### 3. Rückführkreisüberwachung

Die Rücklesesignale der Schütze **K1** und **K2** werden kontrolliert. Dadurch kann beispielsweise erkannt werden, wenn ein Schütz nicht erwartungsgemäß abfällt. Bei einem Rückführfehler wird die Freigabe gesperrt; eine erneute Aktivierung setzt die Fehlerbeseitigung und Quittierung voraus.

### 4. Fehlerbehandlung und Wiedereingliederung

Nach bestimmten Fehlern oder der Passivierung eines F-Moduls muss der Fehler beseitigt und das Modul wieder eingegliedert werden. Im Siemens-Beispiel ist dafür eine separate Quittierfunktion vorgesehen. Je nach Fehlerzustand sind nach der Wiedereingliederung weitere Quittierungen erforderlich.

## F-DI-Kanalzuordnung im Siemens-Anwendungsbeispiel

| Kanalpaar | Signal | Auswertung |
| --- | --- | --- |
| **0 und 4** | Antivalenttaster **links** | Schließer/Öffner, Diskrepanzüberwachung |
| **1 und 5** | Antivalenttaster **rechts** | Schließer/Öffner, Diskrepanzüberwachung |
| **2 und 6** | **Not-Halt** | Zweikanalige Auswertung |

Die konkrete E/A-Adressierung, F-Adressen, Geberversorgung und Diskrepanzzeiten sind in der **Hardwarekonfiguration des geöffneten Projekts** zu verifizieren. Die Tabelle zeigt die Kanalpaare aus der Siemens-Dokumentation, nicht eine unabhängig geprüfte Verdrahtung des bereitgestellten Archivs.

## Programmstruktur des Siemens-Beispiels

| Baustein | Aufgabe |
| --- | --- |
| `Main [OB1]` | Standard-Anwenderprogramm; im dokumentierten Originalbeispiel ohne eigentliche Anwenderlogik |
| `RTG1` | Zyklischer F-Organisationsbaustein, ruft die F-Ablaufgruppe auf |
| `MainSafetyRTG1` | Zentraler Main-Safety-Baustein zur Koordination der Sicherheitsfunktionen |
| `TwoHandWithEStop` | Zweihand- und Not-Halt-Auswertung |
| `Start` | Zeitlich begrenzte Aktivierung der simulierten Maschine |
| `Feedback` | Überwachung der Rückmeldungen von Schütz K1 und K2 |
| `Reintegration` | Wiedereingliederung passivierter F-Peripherie |

Die Struktur ist in der Siemens-Dokumentation, **Kapitel 3**, erläutert. Bei einer abweichenden Version oder Anpassung können Bausteinnamen und Instanzen im archivierten Projekt abweichen.

### Wesentliche Safety-Anweisungen

- `ESTOP1`: Auswertung einer Not-Halt-Funktion mit entsprechender Quittierlogik
- `TWO_H_EN`: Zweihandüberwachung und Gleichzeitigkeit der Betätigungen
- `FDBACK`: Rückführkreisüberwachung von Schützen bzw. Aktoren
- Funktionen zur Quittierung und Wiedereingliederung der fehlersicheren Peripherie

## Parameter aus der Dokumentation

| Parameter | Wert im Siemens-Beispiel | Bedeutung |
| --- | --- | --- |
| Gleichzeitigkeit beider Taster | **≤ 500 ms** | Zulässiger Zeitabstand zwischen den Betätigungen |
| Simulierte Maschinenlaufzeit | **4 s** | Maximale Einschaltdauer des Leuchtmelders |
| F-Ablaufgruppe | **50 ms** | Zyklischer Aufruf des Sicherheitsprogramms |
| Warnschwelle F-Zykluszeit | **80 ms** | Überwachung der Ausführungszeit |
| Maximale F-Zykluszeit | **120 ms** | Oberer Wert aus der ursprünglichen Projektierung |
| F-Überwachungszeit der ET 200SP | **105 ms** | In der dokumentierten Konfiguration verwendeter Wert |

**Wichtig:** Die Werte wurden aus dem Siemens-Anwendungsbeispiel übernommen. Sie dürfen nicht ohne Prüfung der konkreten Sicherheitsanforderungen und Reaktionszeiten auf andere Anlagen übertragen werden.

## Projektdatei

```text
042-s7-1500f-zweihand-bedienpult-not-halt/
├── README.md
└── Zweihand_Bedienpult_20260918_1056zap17.sec
```

Das TIA-Portal-Archiv wurde als ZIP-basiertes Archiv erkannt und enthält unter anderem eine Projektdatei im Format **`.ap17`**. Die interne SPS-Logik wurde für diese README nicht vollständig im TIA Portal geöffnet oder online geprüft. Ob die Dateiendung `.zap17.sec` in der verwendeten TIA-Installation direkt importiert werden kann, muss dort geprüft werden.

## Inbetriebnahme und Prüfung

Für eine reale Inbetriebnahme ist die Siemens-Dokumentation, insbesondere **Kapitel 4 und 5**, heranzuziehen. Der folgende Ablauf ist eine Übersicht, keine Freigabeanweisung:

1. Geräteaufbau, Modulversionen, F-Parameter und Verdrahtung mit der Projektierung abgleichen.
2. PROFINET-/PROFIsafe-Teilnehmer sowie deren Namen und F-Adressen kontrollieren.
3. Das Projekt in STEP 7 Safety übersetzen und die Sicherheitsdiagnose sowie F-Signaturen prüfen.
4. An einer dafür geeigneten, abgesicherten Testumgebung alle Signal- und Fehlerfälle systematisch validieren.
5. Prüfprotokolle erstellen und die vollständige Sicherheitsfunktion vor Nutzung an einer realen Maschine fachlich abnehmen lassen.

### Beispiele für funktionale Prüffälle

| Prüffall | Erwartetes Verhalten |
| --- | --- |
| Nur linker oder nur rechter Taster betätigt | Kein Start |
| Beide Taster gültig und innerhalb des Zeitfensters betätigt | Startfreigabe bei erfüllten übrigen Bedingungen |
| Einer der Taster wird losgelassen | Sofortige Deaktivierung der simulierten Maschine |
| Maximale Laufzeit erreicht | Maschine stoppt nach 4 s |
| Not-Halt betätigt | Sichere Freigabe wird zurückgenommen |
| Not-Halt entriegelt, aber nicht quittiert | Kein automatischer Neustart |
| Diskrepanz zwischen zusammengehörenden Kontakten | Fehlerbehandlung und Sperrung gemäß F-Parametrierung |
| Rückführkontakt eines Schützes fehlerhaft | Erneute Freigabe wird verhindert |
| F-Peripherie passiviert | Sicherer Zustand bis Fehlerbeseitigung und erforderlicher Wiedereingliederung |

Diese Tabelle beschreibt das **Sollverhalten** des Beispiels, keine bereits nachgewiesenen Testergebnisse des hier abgelegten Archivs.

## Quelle und weiterführende Dokumentation

**Siemens Industry Online Support** – „Zweihand-Bedienpult mit integriertem Not-Halt in SIL 3 / PL e“, Beitrags-ID **21331100**, Dokumentation **V4.0 (03/2021)**:

https://support.industry.siemens.com/cs/ww/de/view/21331100

Verwendete Unterlagen:

- `21331100_TwoHandControlPanel_DOKU_v40_de.pdf`
- `Zweihand_Bedienpult_20260918_1056zap17.sec`

---

**Projektkategorie:** Automatisierungstechnik · SPS-Programmierung · SIMATIC S7-1500F · STEP 7 Safety · Zweihandbedienung · Not-Halt · PROFIsafe
