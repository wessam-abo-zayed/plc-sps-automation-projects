# 🚀 PROFIBUS-DP-Kommunikation zwischen Siemens S7-1500 und S7-300

## 📌 Projektübersicht

In diesem Projekt wird die **industrielle PROFIBUS-DP-Kommunikation zwischen zwei Siemens-SPS-Steuerungen** in **TIA Portal V17** konfiguriert und programmiert:

- **Siemens S7-1500, CPU 1516F-3 PN/DP** als **PROFIBUS-DP-Master**
- **Siemens S7-300, CPU 314C-2 DP** mit **Kommunikationsprozessor CP342-5** als **PROFIBUS-DP-Slave**

Ziel des Projekts ist der strukturierte, bidirektionale Austausch von Prozessdaten über ein PROFIBUS-DP-Netzwerk. Hierzu werden zwei Transferbereiche sowie SPS-Bausteine zur Datenübertragung und -verarbeitung eingesetzt.

> **Hinweis:** Die Beschreibung basiert auf der aus dem TIA-Portal-Projektarchiv auslesbaren Konfiguration. Ein erfolgreicher Online-Test mit realer Hardware lässt sich anhand des Archivs allein nicht abschließend nachweisen.

---

## 🎯 Projektziele

- Aufbau einer PROFIBUS-DP-Verbindung zwischen S7-1500 und S7-300
- Konfiguration der Master-Slave-Kommunikation über den CP342-5
- Einrichtung von Transferbereichen für beide Kommunikationsrichtungen
- Übertragung und Verarbeitung von Sende- und Empfangsdaten
- Strukturierte SPS-Programmierung mit OB, FC und DB
- Diagnose der Kommunikation über Status- und Fehlersignale

---

## ⚙️ Hauptfunktionen

- **Bidirektionaler Datenaustausch** über PROFIBUS DP
- **DP-Master-/DP-Slave-Konfiguration** in der Gerätesicht und Netzsicht
- **Zwei konfigurierte Transferbereiche** für die Prozessdaten
- **DP_SEND und DP_RECV** auf der S7-300-Seite
- **Sende- und Empfangsdatenbausteine** für eine nachvollziehbare Datenstruktur
- **Byteweiser Datenaustausch** und lokale Weiterverarbeitung der empfangenen Werte
- **Fehler- und Statusauswertung** in den Kommunikationsbausteinen

---

## 🔌 Hardware- und Softwarekonfiguration

| Komponente | Beschreibung |
|---|---|
| Station 1 | SIMATIC S7-1500 – CPU 1516F-3 PN/DP |
| Station 2 | SIMATIC S7-300 – CPU 314C-2 DP |
| Kommunikationsprozessor | CP342-5 (PROFIBUS), Firmware V6.0 |
| Netzwerk | `PROFIBUS_1` |
| Engineering-Software | Siemens TIA Portal V17 |
| Kommunikation | PROFIBUS DP, Master-Slave |
| Projektname in TIA Portal | `02_PROFIBUS_CPi_mit_CP342-5` |

Die S7-1500 verfügt über die PROFIBUS-DP-Schnittstelle. Die S7-300 wird über den **CP342-5** in das DP-System eingebunden.

---

## 🌐 Netzwerk- und Kommunikationsstruktur

```text
        Station 1                               Station 2
  ┌─────────────────────┐                 ┌──────────────────────┐
  │ Siemens S7-1500     │                 │ Siemens S7-300       │
  │ CPU 1516F-3 PN/DP   │                 │ CPU 314C-2 DP       │
  │                     │                 │ + CP342-5            │
  │ PROFIBUS-DP-Master  │◄───────────────►│ PROFIBUS-DP-Slave   │
  └─────────────────────┘   PROFIBUS_1    └──────────────────────┘
             │                                        │
             └──────── Zwei Transferbereiche ────────┘
```

Die **PROFIBUS-DP-Verbindung** ist von einer Ethernet-/PROFINET-Kommunikation zu unterscheiden: In diesem Projekt wird der Prozessdatenaustausch über den PROFIBUS-Bus projektiert.

---

## 🧱 SPS-Programmstruktur

| Baustein / Bereich | Funktion |
|---|---|
| `OB1` | Zyklischer Aufruf der SPS-Programmlogik |
| `Datenaustausch` (`FC100`) | Anwenderbaustein für die Verarbeitung des Datenaustauschs |
| `DP_SEND` (`FC1`, S7-300) | Übergabe der Sendedaten an den PROFIBUS-CP |
| `DP_RECV` (`FC2`, S7-300) | Übernahme der empfangenen Daten vom PROFIBUS-CP |
| `DB_SEND` (`DB2`, S7-300) | Datenbereich zum Senden |
| `DB_RECV` (`DB1`, S7-300) | Datenbereich zum Empfangen |

### 🔹 DP_SEND

Der Baustein `DP_SEND` dient dazu, Prozessdaten über den CP342-5 für den PROFIBUS-DP-Datenaustausch bereitzustellen. Zu den relevanten Schnittstellensignalen gehören `CPLADDR`, `SEND`, `DONE`, `ERROR` und `STATUS`.

### 🔹 DP_RECV

Der Baustein `DP_RECV` übernimmt Empfangsdaten vom CP342-5. Für die Auswertung stehen unter anderem `CPLADDR`, `RECV`, `ERROR`, `STATUS` und `DPSTATUS` zur Verfügung.

---

## 📊 Datenbereiche und Variablen

### S7-1500 – Sende- und Empfangsbytes

| Variable | Adresse | Datentyp | Beschreibung |
|---|---|---|---|
| `Sendebyte_1` | `%AB100` | BYTE | Sendebyte 1 |
| `Sendebyte_2` | `%AB101` | BYTE | Sendebyte 2 |
| `Sendebyte_3` | `%AB102` | BYTE | Sendebyte 3 |
| `Empfangsbyte_1` | `%EB100` | BYTE | Empfangsbyte 1 |
| `Empfangsbyte_2` | `%EB101` | BYTE | Empfangsbyte 2 |
| `Empfangsbyte_3` | `%EB102` | BYTE | Empfangsbyte 3 |

Im Projekt sind außerdem die zwei PROFIBUS-Transferbereiche `Transferbereich_1` und `Transferbereich_2` projektiert. Die S7-300-Datenbausteine verwenden Byte-Arrays zur Verarbeitung der Sende- und Empfangsdaten.

---

## 🔄 Funktionsbeschreibung

1. Die S7-1500 und der CP342-5 der S7-300 werden dem PROFIBUS-Netzwerk zugeordnet.
2. Die S7-1500 übernimmt die Funktion des **DP-Masters**; der CP342-5 ist als **DP-Slave** in das System eingebunden.
3. Für die beiden Datenrichtungen werden separate Transferbereiche konfiguriert.
4. Die SPS-Programme stellen die zu sendenden Daten in den jeweiligen Datenbereichen bereit.
5. Auf der S7-300-Seite werden `DP_SEND` und `DP_RECV` für die Kommunikation mit dem CP342-5 verwendet.
6. Die empfangenen Daten werden in der SPS übernommen und können für weitere Steuerungsfunktionen ausgewertet werden.
7. Status- und Fehlersignale ermöglichen die Überprüfung des Kommunikationszustands.

---

## 🧪 Test und Diagnose

Für die Inbetriebnahme sollten insbesondere folgende Punkte überprüft werden:

- Die Stationen sind im PROFIBUS-Netz korrekt vernetzt.
- Die Master-Slave-Zuordnung ist konsistent.
- Die Adressen und Längen der Transferbereiche stimmen auf beiden Seiten überein.
- `DP_SEND` und `DP_RECV` melden keine Kommunikationsfehler.
- Die übertragenen Bytes erscheinen korrekt im jeweiligen Empfangsbereich.
- Die Statusausgaben der Kommunikationsbausteine werden online beobachtet.

**Dokumentationsstand:** Das bereitgestellte Archiv enthält die Projektkonfiguration und Programmbausteine. Messergebnisse, Online-Screenshots oder ein separates Testprotokoll sind nicht beigefügt.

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
