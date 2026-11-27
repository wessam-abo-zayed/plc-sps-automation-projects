# 🚀 Industrielle Ethernet-Kommunikation zwischen Siemens S7-1500 und S7-300

### ISO-on-TCP (RFC 1006) | TCP | UDP — TIA Portal

## 📌 Projektübersicht

In diesem Projekt wird die **industrielle Ethernet-Kommunikation zwischen zwei Siemens-SPS-Steuerungen** anhand von drei Kommunikationsverfahren untersucht:

- **ISO-on-TCP** (ISO-Transport über TCP / RFC 1006)
- **TCP** (Transmission Control Protocol)
- **UDP** (User Datagram Protocol)

Die Konfiguration wurde im **Siemens TIA Portal** mit einer **S7-1500, CPU 1516F-3 PN/DP**, und einer **S7-300, CPU 314C-2 DP**, erstellt. Auf der S7-300-Seite wird der Ethernet-Kommunikationsprozessor **CP 343-1** verwendet.

Ziel ist es, Kommunikationsverbindungen zu projektieren, Sende- und Empfangsdaten vorzubereiten und die zugehörigen Status- und Diagnosesignale in den SPS-Programmbausteinen zu beobachten.

> **Wichtig:** Laut Projektnotizen wurden die SPS-Programme mit den jeweils verwendeten **USB-/MPI-Programmierkabeln** übertragen. Die **ISO-on-TCP-, TCP- und UDP-Verbindungen** sind hingegen für die industrielle Ethernet-Kommunikation projektiert. Das Laden der SPS-Programme und der Datenaustausch zwischen den Steuerungen sind zwei unterschiedliche Vorgänge.

---

## 🎯 Projektziele

- Eine Kommunikationsverbindung zwischen zwei unterschiedlichen Siemens-SPS-Generationen konfigurieren.
- Die Projektierung von **ISO-on-TCP**, **TCP** und **UDP** im TIA Portal vergleichen.
- Das Senden und Empfangen von Daten mithilfe von Kommunikationsbausteinen umsetzen.
- Strukturierte Datenbausteine als Sende- und Empfangspuffer verwenden.
- Kommunikationszustände wie `DONE`, `BUSY`, `ERROR` und `STATUS` überwachen.
- Die Fehlersuche bei Verbindungs-IDs, IP-Adressen, Partnerzuordnung und Kommunikationsparametern üben.

---

## ⚙️ Hauptfunktionen

- Drei projektierte Verbindungstypen: **ISO-on-TCP, TCP und UDP**.
- Zwei SPS-Stationen: **S7-1500** und **S7-300**.
- Ethernet-Kommunikation über die PROFINET-/Ethernet-Schnittstelle der S7-1500 und den **CP 343-1** der S7-300.
- Einsatz von `TSEND_C` und `TRCV_C` auf der S7-1500.
- Verwendung von `AG_SEND` und `AG_RECV` auf der S7-300, wie in den Programm-Screenshots dargestellt.
- Eigene Datenbausteine für Sende-/Empfangsarrays und Diagnoseinformationen.
- Beispiel für einen Datenaustausch mit einem **Array aus drei Bytes**.
- Diagnose anhand von Statusbits und Statuswörtern im TIA Portal.

---

## 🔌 Hardware und Software

| Komponente | Beschreibung |
|---|---|
| **SPS 1** | Siemens S7-1500 — CPU **1516F-3 PN/DP** |
| **SPS 2** | Siemens S7-300 — CPU **314C-2 DP** |
| **Ethernet-Kommunikationsprozessor** | **CP 343-1** in der S7-300-Station |
| **Engineering-Software** | Siemens **TIA Portal** |
| **Industrielle Kommunikation** | ISO-on-TCP, TCP und UDP über Ethernet |
| **Programmübertragung** | Laut Projektnotizen USB-/MPI-Programmierkabel für beide Steuerungen |

### Netzwerkstruktur

```text
       Station_1                                  Station_2_BUS
  S7-1500 CPU 1516F-3 PN/DP                 S7-300 CPU 314C-2 DP
  PROFINET / Ethernet X1                     Ethernet über CP 343-1
            |                                         |
            +------ Industrielles Ethernet (PN/IE_1) +
                         ISO-on-TCP / TCP / UDP
```

**Hinweis:** Das Projekt behandelt **Open User Communication** über Ethernet. Eine PROFINET-fähige Schnittstelle bedeutet nicht automatisch, dass die hier gezeigten Kommunikationsverfahren einen zyklischen PROFINET-IO-Datenaustausch verwenden.

---

## 🌐 Verbindungskonfiguration

Die Verbindungstabelle im TIA Portal zeigt für alle drei Protokolle Verbindungseinträge in beiden Stationsrichtungen:

| Protokoll | Verbindung im TIA Portal | Sichtbare lokale Verbindungs-IDs in der Tabelle |
|---|---|---|
| ISO-on-TCP | `ISOonTCP_Verbindung_1` | S7-300: `1` / S7-1500: `100` (Tabellenwerte in Hexadezimaldarstellung) |
| TCP | `TCP_Verbindung_1` | S7-300: `2` / S7-1500: `101` (Tabellenwerte in Hexadezimaldarstellung) |
| UDP | `UDP_Verbindung_1` | S7-300: `3` / S7-1500: `102` (Tabellenwerte in Hexadezimaldarstellung) |

In den Konfigurationsfenstern der Kommunikationsbausteine werden die Verbindungs-IDs außerdem **dezimal** angezeigt, zum Beispiel:

- **ISO-on-TCP:** `256` in der Konfiguration der S7-1500.
- **TCP:** `257` in der Konfiguration der S7-1500.

Es handelt sich um unterschiedliche Zahlendarstellungen bzw. Parameteransichten im TIA Portal. Beim Aufruf eines Kommunikationsbausteins ist die tatsächlich konfigurierte Verbindungs-ID zu prüfen.

### IP-Adressen aus den Projekt-Screenshots

| Konfigurationsansicht | Station 1 (S7-1500) | Station 2 (S7-300 / CP 343-1) |
|---|---|---|
| ISO-on-TCP | `172.16.0.30` | `172.16.0.20` |
| TCP | `172.16.0.30` | `172.16.0.40` |

Die Screenshots zeigen **unterschiedliche Projektierungsstände**. Die IP-Adresse der S7-300 ist in den ISO-on-TCP- und TCP-Ansichten nicht identisch. Vor einem Test oder Download muss deshalb die aktuelle Hardwarekonfiguration kontrolliert werden. Eine UDP-Partner-IP-Adresse lässt sich aus der bereitgestellten Verbindungsübersicht nicht eindeutig ableiten.

### 📷 Netzwerk und Verbindungen

![Projektierte UDP-Verbindung zwischen S7-1500 und S7-300](docs/images/01-network-udp-connection.png)

*Netzsicht — die UDP-Verbindung zwischen Station_1 und Station_2_BUS ist hervorgehoben.*

![Verfügbare und projektierte Kommunikationsverbindungen](docs/images/02-connection-types-overview.png)

*Verbindungstypen im TIA Portal, einschließlich ISO-on-TCP, TCP und UDP.*

---

## 🧱 SPS-Programmstruktur

### 🔹 Station 1 — S7-1500 (CPU 1516F-3 PN/DP)

| Baustein | Funktion |
|---|---|
| `Main [OB1]` | Zyklischer Hauptorganisationsbaustein mit Netzwerken zur lokalen Anzeige und für Sendedaten |
| `ISO-on-TCP [FC101]` | ISO-on-TCP-Kommunikation mit `TSEND_C` und `TRCV_C` |
| `ISO_on_TCP_DB [DB101]` | Sende-/Empfangsdaten und Diagnosewerte für ISO-on-TCP |
| `TCP [FC102]` | TCP-Kommunikationslogik mit `TSEND_C` und `TRCV_C` |
| `TCP_DB [DB102]` | TCP-Sende-/Empfangspuffer und Statusinformationen |
| `TSEND_C [FB1030]` | Siemens-Kommunikationsbaustein zum Senden von Daten |
| `TRCV_C [FB1031]` | Siemens-Kommunikationsbaustein zum Empfangen von Daten |

Im TCP-Beispiel wird der Sendeauftrag von `TSEND_C` durch das Taktbit `Clock_0.5Hz` (`%M0.7`) ausgelöst. Die Sendedaten stammen aus `TCP_DB.SendeByte`. Die Screenshots zeigen außerdem die Empfangslogik mit `TRCV_C`.

### 🔹 Station 2 — S7-300 (CPU 314C-2 DP + CP 343-1)

| Baustein | Funktion |
|---|---|
| `Main [OB1]` | Zyklische Ausführung des Hauptprogramms |
| `ISO_on_TCP [FC101]` | ISO-on-TCP-Kommunikationslogik |
| `ISO_on_TCP_DB [DB101]` | Daten für die ISO-on-TCP-Kommunikation |
| `TCP [FC102]` | TCP-Sende- und Empfangslogik |
| `TCP_DB [DB102]` | Sende-/Empfangspuffer und Kommunikationsstatus |
| `AG_SEND` | Datenversand über den projektierten Kommunikationsprozessor |
| `AG_RECV` | Datenempfang über den projektierten Kommunikationsprozessor |

Der Screenshot der S7-300 zeigt `AG_SEND` und `AG_RECV` in `TCP [FC102]`, mit Sende- und Empfangspuffern aus jeweils drei Bytes sowie zugehörigen Rückmeldesignalen.

---

## 📊 Datenbausteinstruktur

Der im TIA Portal dargestellte `TCP_DB [DB102]` enthält die folgenden wesentlichen Variablen:

| Variable | Datentyp | Beschreibung |
|---|---|---|
| `SendeByte` | `Array[1..3] of Byte` | Sendepuffer mit drei Bytes |
| `SendeByte[1..3]` | `Byte` | Einzelne zu übertragende Bytes |
| `EmpfangsByte` | `Array[1..3] of Byte` | Empfangspuffer mit drei Bytes |
| `EmpfangsByte[1..3]` | `Byte` | Einzelne empfangene Bytes |
| `TSEND_C.DONE` | `Bool` | Sendevorgang abgeschlossen |
| `TSEND_C.BUSY` | `Bool` | Sendevorgang läuft |
| `TSEND_C.ERROR` | `Bool` | Fehler beim Senden |
| `TSEND_C.STATUS` | `Word` | Status-/Diagnosecode des Sendebausteins |
| `TRCV_C.DONE` | `Bool` | Empfangsvorgang abgeschlossen |
| `TRCV_C.BUSY` | `Bool` | Empfangsvorgang läuft |
| `TRCV_C.ERROR` | `Bool` | Fehler beim Empfangen |
| `TRCV_C.STATUS` | `Word` | Status-/Diagnosecode des Empfangsbausteins |

Die S7-300-Version enthält zusätzlich die Rückmeldungen von `AG_SEND` (`done`, `error`, `status`) und `AG_RECV` (`ndr`, `error`, `status`, `len`).

---

## 💡 Kommunikationsverfahren

### 1️⃣ ISO-on-TCP (RFC 1006)

**ISO-on-TCP** bildet das ISO-Transportprotokoll auf TCP ab. In diesem Projekt ist es eines der projektierten Ethernet-Kommunikationsverfahren zwischen den beiden Siemens-Steuerungen.

- Verbindung: `ISOonTCP_Verbindung_1`.
- Auf der S7-1500 sind `TSEND_C` und `TRCV_C` dargestellt.
- Verwendet einen projektierten Kommunikationspartner und einen Verbindungsdatenbaustein.
- Bietet Rückmeldesignale zur Kommunikationsdiagnose.

![ISO-on-TCP-Sendebaustein und Partnerkonfiguration](docs/images/04-iso-on-tcp-send-configuration.png)

*ISO-on-TCP-Konfiguration von `TSEND_C` — S7-1500 und CP-343-1-Kommunikationspartner.*

![ISO-on-TCP-Empfangsbaustein](docs/images/05-iso-on-tcp-receive-configuration.png)

*Empfangsbaustein `TRCV_C` im ISO-on-TCP-Beispiel.*

### 2️⃣ TCP

**TCP** ist verbindungsorientiert und ermöglicht eine zuverlässige, geordnete Übertragung eines Bytestroms.

- Verbindung: `TCP_Verbindung_1`.
- S7-1500: `TSEND_C` und `TRCV_C`.
- S7-300: `AG_SEND` und `AG_RECV`, dargestellt in `TCP [FC102]`.
- Beispiel-Nutzdaten: ein Sende-/Empfangspuffer mit drei Bytes.

![TCP-Sendekonfiguration](docs/images/06-tcp-send-configuration.png)

*TCP-Konfiguration von `TSEND_C` und `TCP_DB [DB102]`.*

![TCP-Empfangskonfiguration](docs/images/07-tcp-receive-configuration.png)

*TCP-Konfiguration von `TRCV_C` auf der S7-1500.*

![S7-300 mit AG_SEND und AG_RECV](docs/images/08-s7-300-ag-send-ag-recv.png)

*Auf der S7-300 sind `AG_SEND`/`AG_RECV` sowie die Bytepuffer in `FC102` und `DB102` dargestellt.*

### 3️⃣ UDP

**UDP** ist ein verbindungsloses, datagrammorientiertes Kommunikationsprotokoll. Es stellt – anders als TCP – keine integrierte Garantie für Zustellung und Reihenfolge der Daten bereit.

- Im Projekt als `UDP_Verbindung_1` in der Verbindungstabelle konfiguriert.
- Beide SPS-Stationen sind als Endpunkte des projektierten UDP-Verbindungseintrags aufgeführt.
- Die bereitgestellten Screenshots zeigen die **UDP-Verbindungskonfiguration**, jedoch **kein separates UDP-Sende-/Empfangsnetzwerk und keinen nachgewiesenen Laufzeittest**. Diese Informationen können ergänzt werden, sobald die zugehörigen Programmbausteine oder Testergebnisse vorliegen.

---

## 🔄 Funktionsablauf

1. Die Hardware der **S7-1500** und **S7-300 mit CP 343-1** im TIA Portal konfigurieren.
2. Die Ethernet-Schnittstellen im Subnetz `PN/IE_1` vernetzen.
3. Die gewünschte **ISO-on-TCP-, TCP- oder UDP-Verbindung** anlegen.
4. Passende lokale und entfernte Kommunikationsparameter sowie Verbindungs-IDs festlegen.
5. Sende- und Empfangsdaten in den SPS-Datenbausteinen vorbereiten.
6. Die entsprechenden Sende- und Empfangsanweisungen im SPS-Programm ausführen.
7. Übertragene und empfangene Werte sowie Statusbits bzw. Statuswörter überwachen.
8. Bei Kommunikationsproblemen Verbindungsstatus und Diagnoseinformationen prüfen.

---

## 🧪 Test und Diagnose

Das Projekt dient dazu, die Kommunikation zwischen zwei SPS-Stationen praktisch zu untersuchen und zu testen. Die bereitgestellten Unterlagen dokumentieren die projektierten Verbindungen und mehrere Sende-/Empfangsbausteine.

Für einen reproduzierbaren Test sollten die **Quelldaten**, der **Empfangspuffer** und die Rückmeldesignale auf beiden Steuerungen miteinander verglichen werden. Besonders wichtig sind:

- Richtiges Subnetz, passende IP-Adressen und korrekte Partnerschnittstelle.
- Übereinstimmende Verbindungskonfiguration und Verbindungs-IDs.
- Korrekte Datenlänge und kompatible Puffertypen auf Sender- und Empfängerseite.
- `DONE` / `BUSY` / `ERROR` / `STATUS` bei `TSEND_C` und `TRCV_C`.
- `DONE` / `NDR` / `ERROR` / `STATUS` / `LEN` bei `AG_SEND` und `AG_RECV`, soweit zutreffend.

**Umfang der Dokumentation:** Die bereitgestellten Screenshots enthalten weder ein vollständiges Online-Messprotokoll noch einen Paketmitschnitt. Deshalb dokumentiert dieses README die Konfiguration und den Testaufbau, ohne unbelegte Angaben zu Übertragungsraten oder erfolgreich verifizierten Testergebnissen für jedes Protokoll zu machen.

---


## 📚 Weiterführende Informationen

[Open User Communication in Siemens TIA Portal — SolisPLC](https://www.solisplc.com/tutorials/open-user-communication-in-siemens-tia-portal#prerequisites)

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
