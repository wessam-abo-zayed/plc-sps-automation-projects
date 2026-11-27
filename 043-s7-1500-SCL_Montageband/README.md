# 🚀 Projekt 043 – S7-1500 SCL-Montageband

**Zwei Versionen einer Förderbandsteuerung mit Siemens S7-1500, Structured Control Language (SCL) und WinCC Runtime Advanced**

Dieses Repository dokumentiert eine SCL-basierte Montagebandsteuerung mit Produktzählung, Lichtschranke, Bandfreigabe, Statusanzeigen und HMI-Visualisierung. Die Versionen zeigen die schrittweise Erweiterung von einer festen Kartonkapazität zur **umschaltbaren Produktanzahl (4/6)** mit einer zusätzlichen Zähler- und Belegungsanzeige.

![Montageband – WinCC Runtime Advanced, Version 2](V2_SCL_Montageband/docs/images/montageband_wincc_runtime_v2.png)

## 📁 Versionen

| Version | Schwerpunkt | Projektdateien |
| --- | --- | --- |
| **V1 – Grundsteuerung** | Vier Produkte pro Karton, Lichtschranke, Start/Stopp, Blinksignale und Bewegungsanzeige | [V1_SCL_Montageband](V1_SCL_Montageband/README.md) |
| **V2 – Erweiterte Kartonsteuerung** | Auswahl von 4 oder 6 Produkten über `S5`, dynamischer Zählervorgabewert, `BCD_Anzeige` und Kartonbelegung | [V2_SCL_Montageband](V2_SCL_Montageband/README.md) |

## ⚙️ Technik

**CPU:** SIMATIC S7-1500, CPU 1516F-3 PN/DP · **Software:** TIA Portal V17 · **SPS-Sprachen:** SCL, FUP · **HMI:** WinCC Runtime Advanced.

Die jeweiligen Verzeichnisse enthalten die ausführliche deutsche README, das ursprüngliche TIA-Portal-Projektarchiv (`.zap17`), die Projektdokumentation als PDF und passende Bilder. **V1** enthält darüber hinaus die bereitgestellte PLCSIM-Datei.

**Hinweis:** Eine sicherheitsgerichtete Steuerung ist nicht dokumentiert; die F-Aktivierung der CPU ist deaktiviert. Die Simulation/Online-Funktion wurde im Rahmen der Repository-Erstellung nicht erneut getestet.

## 👨‍💻 Autor und Kontakt

**Wessam Abo Zayed** – Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst  
[E-Mail](mailto:abozayed.wessam@gmail.com) · [LinkedIn](https://www.linkedin.com/in/wessam-abozayed/) · [GitHub](https://github.com/wessam-abo-zayed) · [Tableau Public](https://public.tableau.com/app/profile/wessam3726)
