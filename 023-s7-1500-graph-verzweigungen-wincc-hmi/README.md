# 🚀 Projekt 023 – S7-GRAPH-Verzweigungen mit Siemens S7-1500 und WinCC Runtime Advanced

### Ablaufsteuerung mit Alternativverzweigungen, Schritten und Transitionen sowie HMI-Anbindung einer SIMATIC PC-Station

**GitHub-Repository:** `023-s7-1500-GRAPH-Verzweigungen-wincc-hmi`

![TIA Portal](https://img.shields.io/badge/TIA%20Portal-V17-0078D4)
![PLC](https://img.shields.io/badge/SPS-S7--1500-087E8B)
![Programmiersprache](https://img.shields.io/badge/Programmierung-S7--GRAPH-6A4C93)
![HMI](https://img.shields.io/badge/HMI-WinCC%20RT%20Advanced-486C9D)
![Kommunikation](https://img.shields.io/badge/Kommunikation-Industrial%20Ethernet-0077A8)

---

## 📌 Projektübersicht

Das Projekt **`T03_verzweigungen_260828`** beschäftigt sich mit der **grafischen Ablaufsteuerung in S7-GRAPH** auf einer **Siemens SIMATIC S7-1500 (CPU 1516F-3 PN/DP)**.

Im Mittelpunkt stehen **Schritte, Transitionen und Verzweigungen** einer Schrittkette. Das bereitgestellte TIA-Portal-Projekt enthält mehrere GRAPH-Demovarianten (`Demo_Verzweigungen_V1`, `V2` und `V3`) und eine projektierte HMI-Anbindung an **WinCC Runtime Advanced** auf einer SIMATIC PC-Station.

Die beigefügten Screenshots dokumentieren einen Ausschnitt der dritten GRAPH-Variante, die HMI-Verbindung, die Runtime-Konfiguration sowie die Zuordnung der PC-Netzwerkschnittstelle.

> **Dokumentationsstand:** Die Projektstruktur und die beschriebenen Einstellungen sind in den mitgelieferten Dateien bzw. Screenshots erkennbar. Ein erfolgreicher Online-Ablauftest oder ein durchgängig laufender HMI-Runtime-Datenaustausch ist durch diese Unterlagen **nicht** nachgewiesen.

---

## ⚙️ Hauptfunktionen

- Ablaufprogrammierung mit **S7-GRAPH** und schrittbasierter Prozesslogik
- Darstellung von **Alternativverzweigungen** innerhalb einer Schrittkette
- Verknüpfung der Ablaufschritte über **Transitionen**
- Vergleich von drei GRAPH-Demovarianten (`FB1`, `FB2`, `FB3`)
- Verwendung eines **Instanz-Datenbausteins** für GRAPH-Zustände
- Vorbereitung der **Sichtbarkeit und Erreichbarkeit interner GRAPH-Parameter aus dem HMI**
- Projektierung einer **HMI-Verbindung** zwischen S7-1500 und PC-basierter WinCC Runtime Advanced
- Konfiguration der **PG/PC-Schnittstelle** und der PC-Ethernet-Parameter

---

## 🧱 Hardware und Software

| Komponente | Projektkonfiguration |
|---|---|
| SPS | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** (`1500_STN`) |
| HMI-Gerät | **SIMATIC PC-Station** (`Mein_PC`) |
| HMI-Runtime | **HMI_RT_1 – WinCC RT Advanced** |
| Programmierung | **S7-GRAPH** |
| Engineering | **TIA Portal V17** (Projektdatei `.ap17`) |
| HMI-Verbindung | Projektierte Ethernet-Verbindung `HMI_Verbindung_1` |
| PC-Netzwerkadapter im Screenshot | Realtek USB FE Family Controller |
| HMI-Design | `WinCC Dark` |
| HMI-Auflösung | `480 × 800` Pixel |

Die CPU 1516F-3 PN/DP ist eine fehlersichere Gerätevariante. Die gezeigte GRAPH-Demonstration ist **kein Nachweis einer projektierten oder geprüften Safety-Funktion**.

---

## 🌐 Netzwerk- und HMI-Kommunikation

Die Geräteansicht zeigt eine projektierte Verbindung zwischen der SPS und `Mein_PC` mit WinCC Runtime Advanced. Die HMI-Kommunikation ist über das Ethernet-Subnetz **`PN/IE_1`** dargestellt.

| Teilnehmer | Projektierter Wert laut Screenshots |
|---|---|
| SPS | `1500_STN` – CPU 1516F-3 PN/DP |
| SPS-IP auf der gezeigten Verbindung | `172.16.0.1` |
| HMI/PC | `Mein_PC` / `HMI_RT_1` |
| PC-IP für die HMI-Verbindung | `172.16.0.241` |
| Subnetzmaske des gezeigten PC-Adapters | `255.255.255.0` |
| Verbindungsname | `HMI_Verbindung_1` |

```text
      Siemens S7-1500                         SIMATIC PC-Station
       1500_STN                                  Mein_PC
  CPU 1516F-3 PN/DP                         WinCC RT Advanced
      172.16.0.1                                172.16.0.241
          |                                          |
          +-------- PN/IE_1 / Industrial Ethernet ---+
                       HMI_Verbindung_1
```

In der Netzansicht ist zusätzlich eine PROFIBUS-Schnittstelle der CPU zu erkennen. **Die dargestellte HMI-Verbindung selbst läuft über PN/IE, nicht über PROFIBUS.**

![TIA Portal – projektierte HMI-Verbindung](docs/images/02_hmi_verbindung.png)

### PG/PC-Schnittstelle und Netzwerkadapter

Für die Zuordnung der Online-Kommunikation zeigt ein Screenshot den Zugriffspunkt `S7ONLINE (STEP 7)` mit dem Netzwerkadapter **`Realtek USB FE Family Controller.TCPIP.1`**. In der Auswahlliste sind außerdem PLCSIM-Schnittstellen aufgeführt.

Die Windows-Netzwerkdetails zeigen für den Realtek-Adapter `172.16.0.241` und zusätzlich `192.168.0.250`. Die zweite Adresse ist **nicht** als zusätzliche SPS-Verbindung dokumentiert und sollte nicht mit der HMI-Projektadresse verwechselt werden.

![PG/PC-Schnittstelle – Zugriffsweg](docs/images/04_pg_pc_schnittstelle.png)

![PC-Ethernet-Konfiguration und Adapterdetails](docs/images/05_pc_ip_konfiguration.png)

---

## 🧩 S7-GRAPH-Programmstruktur

| Baustein | Typ | Dokumentierte Funktion |
|---|---|---|
| `Demo_Verzweigungen_V1 [FB1]` | GRAPH-FB | Erste Demo-Variante im Projekt |
| `Demo_Verzweigungen_V2 [FB2]` | GRAPH-FB | Zweite Demo-Variante im Projekt |
| `Demo_Verzweigungen_V3 [FB3]` | GRAPH-FB | Dritte Demo-Variante; im Screenshot geöffnet |
| `Demo_Verzweigungen_V3_DB [DB1]` | Instanz-DB | Instanzdaten der dritten GRAPH-Variante |

Ein zyklischer Aufruf der einzelnen FBs sollte nach dem Öffnen **in der tatsächlichen OB-Aufrufstruktur** kontrolliert werden. Die vorhandenen Screenshots bestätigen die Bausteinexistenz und den GRAPH-Editor, aber nicht alle Aufrufpfade.

### Beispiel: Alternativverzweigung in `FB3`

Der GRAPH-Ausschnitt zeigt eine Verzweigung nach dem Schritt **`S1 (Step1)`**:

- Übergang über **`T15`** zu **`S13 (Step13)`**
- Alternativer Übergang über **`T28`** zu **`S22 (Step22)`**
- Auf dem linken Zweig führt **`T16`** weiter zu einem Bereich mit den Schritten **`S14`** und **`S21`**

```text
                      S1 (Step1)
                          |
                 +--------+--------+
                 |                 |
                T15               T28
                 |                 |
            S13 (Step13)      S22 (Step22)
                 |
                T16
                 |
            +----+----+
            |         |
           S14       S21
```

**Hinweis:** Dies ist eine vereinfachte Skizze des sichtbaren Ausschnitts. Die genauen Übergangsbedingungen und die vollständige Sequenz werden ausschließlich durch den geöffneten GRAPH-Baustein definiert.

![GRAPH FB3 – Schrittkette und Verzweigungen](docs/images/03_graph_fb3_alternativverzweigung.png)

### Prinzip der Ablaufsteuerung

1. Ein **aktiver Schritt** beschreibt den aktuellen Zustand der Ablaufkette.
2. Eine **Transition** enthält die Bedingung für den Schrittwechsel.
3. An einer **Alternativverzweigung** wird abhängig von den erfüllten Übergangsbedingungen ein möglicher Folgepfad ausgeführt.
4. Die Folgeschritte besitzen ihre eigenen Übergangsbedingungen und setzen den Ablauf entsprechend fort.
5. Schrittstatus und ausgewählte interne Daten können nach geeigneter Projektierung dem HMI zugänglich gemacht werden.

Dies ist die grundsätzliche Funktionsweise von S7-GRAPH; konkrete Prioritäten, Konflikte und Rücksprünge hängen von der implementierten Kette ab.

---

## 🖥️ WinCC Runtime Advanced

Die HMI-Runtime ist als PC-basierte Visualisierung `HMI_RT_1` eingerichtet. Im Screenshot der **Runtime-Einstellungen** sind folgende Werte erkennbar:

| Einstellung | Wert in der Abbildung |
|---|---|
| Bedienstil | `WinCC Dark` |
| Bildschirmauflösung | `480 × 800` |
| Vollbildmodus | **Deaktiviert** |
| Namen laden | **Aktiviert** |
| Standardstil des Projekts | **Aktiviert** |

Das Feld für das **Startbild** ist im Screenshot farblich markiert. Vor dem Test sollte daher geprüft werden, welches Bild als Runtime-Startbild ausgewählt ist.

![WinCC Runtime Advanced – Runtime-Einstellungen](docs/images/01_runtime_einstellungen.png)

### GRAPH-Parameter für HMI sichtbar machen

Der Screenshot des GRAPH-Editors zeigt die Funktion **„Interne Parameter sichtbar/erreichbar aus HMI“** sowie die Spalten für die HMI-Erreichbarkeit und Sichtbarkeit.

Für die Visualisierung ist zu prüfen, ob die benötigten GRAPH-Informationen tatsächlich für den HMI-Zugriff freigegeben und mit den gewünschten HMI-Variablen verknüpft sind. Die gezeigte Einstellung allein beweist noch keine funktionierende Runtime-Anzeige.

---

## ▶️ Projekt öffnen und prüfen

1. Das Projektverzeichnis unter `tia-portal-project/` bereithalten.
2. **TIA Portal V17** öffnen und die Datei `03-GRAPH_Verzweigungen_20260828.ap17` aus dem Projektordner auswählen.
3. Die Hardwarekonfiguration von `1500_STN` und `Mein_PC` prüfen.
4. In den GRAPH-Bausteinen `FB1`, `FB2` und `FB3` Schritte, Transitionen und Verzweigungen vergleichen.
5. Die tatsächliche Aufrufstruktur der GRAPH-Bausteine und die zugehörigen Instanz-DBs kontrollieren.
6. Die PC-/HMI-Adressen und die Einstellung von `S7ONLINE` mit dem verwendeten physischen oder virtuellen Adapter abgleichen.
7. In WinCC das **Startbild**, die Bildschirmauflösung und die benötigten GRAPH-HMI-Variablen prüfen.
8. Erst anschließend SPS und Runtime starten und Schrittstatus, Transitionen und Verbindung online kontrollieren.

> **Testhinweis:** Die Screenshots zeigen Einstellungen und Diagnosefenster; sie belegen nicht, dass sämtliche GRAPH-Schritte online durchlaufen wurden oder die HMI-Verbindung ohne Fehler arbeitet. Der Windows-Hinweis „Kein Netzwerkzugriff“ in einer Adapteransicht bedeutet für sich genommen auch nicht zwingend, dass eine direkte lokale SPS-Verbindung unmöglich ist.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Plattform | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Praxis-/Lernprojekt im Bereich Automatisierungstechnik, S7-GRAPH und HMI-Kommunikation.*
