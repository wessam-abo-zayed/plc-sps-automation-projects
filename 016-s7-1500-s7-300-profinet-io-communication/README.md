# 🚀 PROFINET-IO-Kommunikation zwischen Siemens S7-1500 und S7-300

### S7-1500 als IO-Controller | S7-300 mit CP 343-1 als IO-Device | TIA Portal V17

## 📌 Projektübersicht

Dieses Projekt demonstriert die **zyklische PROFINET-IO-Kommunikation zwischen zwei realen Siemens-SPS-Steuerungen**:

- **Siemens S7-1500 (CPU 1516F-3 PN/DP)** als **PROFINET IO-Controller**
- **Siemens S7-300 (CPU 314C-2 DP)** mit dem Ethernet-Kommunikationsprozessor **CP 343-1** als **PROFINET IO-Device**

Im TIA Portal wurden zwei Übertragungsbereiche eingerichtet, um Prozessdaten **bidirektional** zwischen den Steuerungen auszutauschen. Die S7-1500 greift auf diese Daten über ihre konfigurierten Ein- und Ausgangsadressen zu. Auf der S7-300 erfolgt der Austausch mit dem CP 343-1 über die Bausteine `PNIO_SEND` und `PNIO_RECV` sowie einen Datenbaustein als Sende- und Empfangspuffer.

Die Projektkonfiguration wurde nach der zuvor dokumentierten Durchführung **auf beide realen SPS-Steuerungen übertragen und online getestet**.

> **Abgrenzung:** Hier wird **PROFINET IO** mit zyklischem Prozessdatenaustausch verwendet. Das Projekt ist vom vorherigen Versuch zu **ISO-on-TCP, TCP und UDP** (Open User Communication) zu unterscheiden.

---

## 🎯 Projektziele

- Zwei Siemens-Steuerungen unterschiedlicher Baureihen über **PROFINET IO** miteinander verbinden.
- Die S7-1500 als **IO-Controller** und die S7-300 über den CP 343-1 als **IO-Device** konfigurieren.
- Den **bidirektionalen zyklischen Datenaustausch** über getrennte Transferbereiche realisieren.
- Prozessdaten zwischen den Ein-/Ausgangsbereichen der S7-1500 und den Datenpuffern der S7-300 zuordnen.
- `PNIO_SEND` und `PNIO_RECV` auf der S7-300 zyklisch ausführen.
- Die Übertragung anhand von **Beobachtungstabellen im Online-Betrieb** prüfen.

---

## ⚙️ Hauptfunktionen

- Zyklische PROFINET-IO-Kommunikation zwischen zwei SPS-Stationen
- Getrennter Sende- und Empfangsbereich mit jeweils **240 Byte**
- Bidirektionaler Datenaustausch über Ein-/Ausgangsadressen und Datenbausteinpuffer
- S7-1500: Zugriff auf die projektierten `AB`-/`EB`-Bereiche
- S7-300: Datentransfer mit `PNIO_SEND` und `PNIO_RECV`
- Zyklischer Bausteinaufruf über `OB1`
- Online-Prüfung der übertragenen Werte mit Beobachtungstabellen

---

## 🔌 Hardware und Software

| Komponente | Beschreibung |
|---|---|
| **Station 1** | Siemens S7-1500, **CPU 1516F-3 PN/DP** |
| **Station 2** | Siemens S7-300, **CPU 314C-2 DP** |
| **Kommunikationsprozessor** | Siemens **CP 343-1** in der S7-300-Station |
| **Kommunikationssystem** | **PROFINET IO** über Industrial Ethernet |
| **Engineering** | **Siemens TIA Portal V17** |
| **Programmiersprache** | Bausteinbasierte SPS-Programmierung / `OB1` |
| **Inbetriebnahme** | Konfiguration auf realen SPS-Steuerungen geladen und online geprüft (gemäß Projektdokumentation) |

### Netzwerkarchitektur

```text
         Station 1                                    Station 2
   Siemens S7-1500                                Siemens S7-300
   CPU 1516F-3 PN/DP                              CPU 314C-2 DP
   PROFINET IO-Controller                          + CP 343-1
            |                                   PROFINET IO-Device
            |                                          |
            +--------- Industrial Ethernet -----------+
                      Zyklischer PROFINET-IO-
                         Prozessdatenaustausch
```

**Wichtig:** Die S7-300 verwendet für die PROFINET-IO-Anbindung den **CP 343-1**. Die CPU 314C-2 DP selbst verfügt nicht über eine integrierte PROFINET-Schnittstelle.

---

## 🌐 PROFINET-IO-Konfiguration

Die S7-1500 übernimmt die Rolle des **IO-Controllers**. Die mit dem CP 343-1 eingebundene S7-300 wird als **IO-Device** in das PROFINET-IO-System aufgenommen.

### Transferbereiche

| Übertragungsrichtung | Bereich auf der S7-1500 | Datenlänge | Zuordnung auf der S7-300 |
|---|---|---|---|
| **S7-1500 → S7-300** | Ausgänge **A12–A251** | **240 Byte** | Empfangspuffer des CP über `PNIO_RECV` |
| **S7-300 → S7-1500** | Eingänge **E20–E259** | **240 Byte** | Sendepuffer des CP über `PNIO_SEND` |

Die beiden Richtungen sind unabhängig projektiert und bilden zusammen den bidirektionalen zyklischen Datenaustausch.

**Beispiel: Die ersten drei Byte der Datenübertragung**

```text
S7-1500 (IO-Controller)                  S7-300 (IO-Device)

AB12 ──────────────────────────────────► RECV_Byte[1]
AB13 ──────────────────────────────────► RECV_Byte[2]
AB14 ──────────────────────────────────► RECV_Byte[3]

EB20 ◄────────────────────────────────── SEND_Byte[1]
EB21 ◄────────────────────────────────── SEND_Byte[2]
EB22 ◄────────────────────────────────── SEND_Byte[3]
```

Die Darstellung zeigt die Zuordnung für die **ersten drei Byte**; die konfigurierten Transferbereiche sind jeweils **240 Byte** lang.

---

## 🧱 SPS-Programmstruktur

| Baustein / Element | Steuerung | Aufgabe |
|---|---|---|
| **OB1** | S7-1500 | Zyklische Verarbeitung und Nutzung der PROFINET-Ein-/Ausgangsbytes |
| **OB1** | S7-300 | Zyklischer Aufruf der Kommunikationsbausteine |
| **PNIO_SEND** | S7-300 / CP 343-1 | Daten aus dem SPS-Sendepuffer an den PROFINET IO-Controller übertragen |
| **PNIO_RECV** | S7-300 / CP 343-1 | Vom IO-Controller kommende Daten in den Empfangspuffer übernehmen |
| **PNIO_DB / DB1** | S7-300 | Datenbereich für Sende-/Empfangsdaten und Kommunikationsparameter |

### S7-300 – Kommunikationsparameter

Die im vorherigen Projektablauf dokumentierte Konfiguration verwendet die folgenden Parameter:

| Parameter | Projektwert | Bedeutung |
|---|---|---|
| `CPLADDR` | `W#16#130` | Logische Adresse des CP 343-1 (hexadezimal) |
| `MODE` | `0` | Projektierter Betriebsmodus |
| Sendedatenlänge | `240 Byte` | Größe des Sendebereichs |
| Empfangsdatenlänge | `240 Byte` | Größe des Empfangsbereichs |
| Sendepuffer | `DB1.DBX8.0` | Beginn des dokumentierten Sendedatenbereichs |
| Empfangspuffer | `DB1.DBX284.0` | Beginn des dokumentierten Empfangsdatenbereichs |

> Die Offsets beziehen sich auf den verwendeten Datenbaustein im dokumentierten SPS-Programm und nicht auf die Adressen des S7-1500-Prozessabbilds.

### Programmablauf auf der S7-300

1. Die zu sendenden Daten werden im Sendepuffer bereitgestellt.
2. `PNIO_SEND` überträgt den Puffer über den CP 343-1 in Richtung IO-Controller.
3. `PNIO_RECV` stellt die vom Controller empfangenen Bytes im Empfangspuffer bereit.
4. Beide Bausteine werden während der zyklischen Programmausführung aufgerufen.
5. Die Prozesswerte können online in Beobachtungstabellen kontrolliert werden.

---

## 🔄 Funktionsbeschreibung

1. Die S7-1500 und S7-300 werden in der **Geräte- und Netzsicht** des TIA Portals angelegt.
2. Die S7-1500 wird als **PROFINET IO-Controller** konfiguriert.
3. Der **CP 343-1** der S7-300 wird als **PROFINET IO-Device** eingebunden.
4. Für beide Übertragungsrichtungen werden **240-Byte-Transferbereiche** projektiert.
5. Die S7-1500 schreibt Daten in ihre Ausgangsbytes (`A12–A251`).
6. Auf der S7-300 werden diese Daten über `PNIO_RECV` in den Empfangspuffer übernommen.
7. Die S7-300 stellt eigene Daten bereit und überträgt sie über `PNIO_SEND`.
8. Die S7-1500 liest die empfangenen Daten aus ihren Eingangsbytes (`E20–E259`).
9. Die übertragenen Bytewerte werden im Online-Betrieb auf beiden Seiten verglichen.

---

## 🧪 Online-Test und Verifikation

Das Projekt wurde gemäß der zuvor dokumentierten Durchführung mit **zwei realen SPS-Steuerungen** geladen und online untersucht.

Für die Verifikation wurden die jeweils zusammengehörigen Sende- und Empfangsvariablen in **Beobachtungstabellen** verglichen. Insbesondere lassen sich die ersten Bytes wie folgt prüfen:

| Sender | Empfänger | Prüfkriterium |
|---|---|---|
| S7-1500 `AB12–AB14` | S7-300 `RECV_Byte[1..3]` | Die empfangenen Bytewerte entsprechen den gesendeten Werten. |
| S7-300 `SEND_Byte[1..3]` | S7-1500 `EB20–EB22` | Die eingelesenen Bytewerte entsprechen den vom IO-Device gesendeten Werten. |

**Hinweis:** Ein vollständiges Messprotokoll, Screenshots der Beobachtungstabellen und dokumentierte Laufzeitmessungen sind in den hier übergebenen Dateien nicht enthalten. Daher werden keine Durchsatz- oder Latenzwerte angegeben.

---

## 🧠 Technische Erkenntnisse

- **PROFINET IO** ermöglicht zyklischen Prozessdatenaustausch zwischen Controller und IO-Device.
- Die **Adressbereiche des Controllers** und die **Puffer im IO-Device** müssen korrekt einander zugeordnet sein.
- Der **CP 343-1** ermöglicht die Anbindung einer S7-300 an ein PROFINET-IO-System.
- `PNIO_SEND` und `PNIO_RECV` übernehmen den Datentransfer zwischen S7-300 und CP.
- **Beobachtungstabellen** helfen, die tatsächliche Datenzuordnung im laufenden System nachzuweisen.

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
