# Lastenheft — Open NET Open vSwitch Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-18

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open NET Open vSwitch Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
genehmigter Kommunikationsregeln in Open vSwitch. Open NET bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation; der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und
implementiert den produktunabhängigen Zielvertrag des Open-Net-Frameworks (LH-FA-13 des
Open-Net-Lastenhefts). Keine eigene Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Open vSwitch **als Netzwerk-Zielsystem** über das OVSDB-Verwaltungsprotokoll
(JSON-RPC, transaktionale `transact`-Operationen). Er verwaltet erlaubende Regeln als
ACL-Einträge an freigegebenen Ports; fremde ACL-Einträge, Ports und Brücken bleiben
unberührt. Routing, Tunnel, QoS, sFlow und allgemeine Switch-Konfiguration sind nicht Gegenstand.

Bezugsgrundlage: <https://github.com/ida-open/open-net> (LH-FA-06, LH-FA-07, LH-FA-08, LH-FA-09,
LH-FA-13 des Open-Net-Lastenhefts; die Port-Verträge der BLF-Provisionierung).

**Geltungsbereich im Ziel:**

- Eine OVS-Verwaltungsinstanz (OVSDB) je Zielbindung; der Verwaltungsbereich (Brücken,
  Ports) ist Bestandteil der Bindung.
- Ein Switch ist kein Open-NET-Mandant; die Mandanten der Open-NET-Installation gehören zu deren
  Datenhaltung, welchen ein Auftrag meint, trägt der Aufruf.
- Physisches Löschen von fremdem Regelbestand ist nicht vorgesehen.

## 2. Stakeholder

| Stakeholder            | Erwartung                                             |
| ---------------------- | ----------------------------------------------------- |
| Maintainer             | Unabhängige Releases                                  |
| Netzwerkbetrieb        | Kontrollierte Änderungen und Schutz des Fremdbestands |
| Informationssicherheit | Least Privilege, Entzug, Funktionstrennung            |
| Open-NET-Integratoren  | Stabile Ports, unabhängige Bibliothek                 |
| Auditoren              | Nachvollziehbare Zielzustände                         |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Netzwerk-Ziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag des Open-Net-Frameworks
ohne Änderungen am Kern; das Framework stellt das Testkit und den simulierten Netzwerk-Zieladapter
als Nachweisgegenstand, der Adapter das produktkonforme Gegenstück.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine kompatible Komposition. Wenn: ein Ziel registriert wird. Dann: ist
  der Zieltyp `ovs` verfügbar.
- **Boundary:** Gegeben: Mehrere Zielbindungen auf verschiedene OVS-Instanzen. Wenn: Aufträge
  ausgeführt werden. Dann: bleiben Sitzungen und Verwaltungsbereiche getrennt.
- **Negative:** Gegeben: Eine nicht erreichbare oder inkompatible OVSDB-Schnittstelle. Wenn: die
  Bindung geprüft wird. Dann: wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; instanzübergreifende Aufträge.

### LH-FA-02 — Betreiberbindung, Instanz und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt die Verwaltungsgegenstelle (lokal über Unix-Socket oder
ferner über TLS mit Zertifikatsprüfung), den Verwaltungsbereich und die technische Identität;
Zugangsdaten und Zertifikate kommen ausschließlich über den Secret-Port, nie aus Quelltext oder
Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Bindung. Wenn: ein Auftrag ausgeführt wird. Dann: wird nur
  die gebundene OVS-Instanz im gebundenen Verwaltungsbereich angesprochen.
- **Boundary:** Gegeben: Ein Wechsel des Verwaltungsbereichs im Ziel. Wenn: derselbe Auftrag erneut
  läuft. Dann: bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Gegeben: Ungültige Zugangsdaten oder ein abgelaufenes Client-Zertifikat. Wenn: ein
  Schreiben verlangt wird. Dann: werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung der OVS-Administratoren; Konfiguration der Datenbankverbindung selbst.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Selektoren, Aktionen und Richtungen werden vor Ausführung
abgelehnt; eine Vorgabe wird nie abgeschwächt, um ausführbar zu werden (LH-FA-07 des
Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine unterstützte Regelvorgabe. Wenn: die Abbildungsprüfung des
  Zielvertrags aufgerufen wird. Dann: wird sie ohne Netzwerk geprüft.
- **Boundary:** Gegeben: Ein Grenzfall. Wenn: der Vertrag ausgeführt wird. Dann: bleiben fehlende
  optionale Angaben unverändert.
- **Negative:** Gegeben: Ein nicht unterstützter Selektor oder eine nicht unterstützte Aktion.
  Wenn: die Vorgabe geprüft wird. Dann: wird sie mit Feldpfad abgewiesen.

**Out-of-Scope:** beliebige OVSDB-Tabellen; OpenFlow-Flüsse direkt; Stateful-Firewall-Funktionen
jenseits der freigegebenen Regeln.

### LH-FA-04 — Istzustand und Regelidentifikation

**Beschreibung:** Verwaltete Regeln werden eindeutig identifiziert; Wiederverwendung von Namen
oder Match-Ausdrücken darf keine fremden Regeln übernehmen. Stabile Kennung ist die UUID des
ACL-Eintrags in der OVSDB; Priorität und Reihenfolge sind keine Kennung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwalteter ACL-Eintrag. Wenn: der Istzustand gelesen wird. Dann:
  werden Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Gegeben: Ein geänderter Match-Ausdruck am selben Ort. Wenn: der Vorab-Abgleich
  läuft. Dann: wird der Eintrag über die stabile Kennung erkannt.
- **Negative:** Gegeben: Mehrdeutige Treffer im Vorab-Abgleich. Wenn: geschrieben werden soll.
  Dann: findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Regelanlage und -pflege

**Beschreibung:** Der Adapter legt erlaubende ACL-Einträge gemäß Auftrag an freigegebenen Ports
an und setzt die freigegebenen Match-Selektoren, Richtungen, Aktionen und Prioritäten. Die
Zuordnung eines Eintrags erfolgt über die ACL-Beziehung des Ports; Brücken sind kein
Anwendungsort.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Anlageauftrag. Wenn: er ausgeführt wird. Dann: entsteht
  genau der verlangte ACL-Eintrag am gebundenen Anwendungsort.
- **Boundary:** Gegeben: Ein erneuter Auftrag für denselben Eintrag. Wenn: er erneut ausgeführt
  wird. Dann: entsteht kein zweiter Eintrag.
- **Negative:** Gegeben: Ein fehlender Eigentumsnachweis. Wenn: ein fremder Eintrag betroffen wäre.
  Dann: verhindert der Adapter die Änderung.

**Out-of-Scope:** Connection Tracking und Stateful-Regelwerke; QoS; Regelziel jenseits
erlaubender Zugriffsregeln.

### LH-FA-06 — Entzug und Verbindungsverhalten

**Beschreibung:** Der Adapter entfernt verwaltete ACL-Einträge gemäß Auftrag. Der Entzug wirkt auf
nachfolgende Pakete; eine Zusage über die Beendigung bestehender Verbindungen wird nicht
ausgesprochen, sondern das Verhalten des Ziels im Anwendungsfall ausgewiesen (LH-FA-07 des
Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwalteter ACL-Eintrag. Wenn: sein Entzug verlangt wird. Dann: wird
  er entfernt und der Zielzustand gelesen.
- **Boundary:** Gegeben: Ein bereits entfernter Eintrag. Wenn: derselbe Auftrag wiederholt wird.
  Dann: erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Gegeben: Ein fremder oder geschützter Eintrag. Wenn: sein Entzug verlangt wird.
  Dann: wird er nicht verändert.

**Out-of-Scope:** aktives Beenden bestehender Verbindungen; Eingriffe in Verbindungsstände
außerhalb des verwalteten Regelumfangs.

### LH-FA-07 — Anwendungsorte

**Beschreibung:** Verwaltete ACL-Einträge werden an freigegebenen Anwendungsorten (Ports) gebunden
und abgeglichen; die Bindung ist Teil der Regelvorgabe und der Positivliste.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Anwendungsort. Wenn: eine Regel gebunden wird. Dann:
  ist die Bindung eingerichtet und lesbar.
- **Boundary:** Gegeben: Ein nicht verwalteter Anwendungsort. Wenn: der Abgleich läuft. Dann:
  bleibt er unverändert.
- **Negative:** Gegeben: Ein nicht freigegebener oder fremder Anwendungsort. Wenn: eine Bindung
  verlangt wird. Dann: wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Konfiguration von Brücken, Ports und Schnittstellen selbst.

### LH-FA-08 — Isolations- und Semantiknachweis

**Beschreibung:** Der Adapter weist je Ziel nach: Regelkombination, Rückverkehr und Wirkung
verwalteter Regeln; fremde additive Regeln, die eine Isolationszusage beeinträchtigen, werden
erkannt und gemeldet, nicht stillschweigend ignoriert. Eine Default-Deny-Zusage gilt nur für
einen nachweislich isolierten Verwaltungsbereich; eine Konfiguration ohne nachgewiesene
Durchsetzung der ACL-Einträge begründet keine Isolationszusage.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein geeigneter Verwaltungsbereich. Wenn: die Semantik nachgewiesen
  wird. Dann: ist der verwaltete Eintrag eingerichtet und gelesen.
- **Boundary:** Gegeben: Eine fremde additive Regel erlaubt weiteren Verkehr. Wenn: die eigene
  Regel verifiziert wird. Dann: wird keine vollständige Isolation bestätigt.
- **Negative:** Gegeben: Eine Zielkonfiguration ohne nachgewiesene Durchsetzung. Wenn: der Bereich
  für eine Isolationszusage freigegeben werden soll. Dann: wird die Freigabe verweigert.

**Out-of-Scope:** aktive Erreichbarkeitstests als Teil der Konfigurationsverifikation.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Regelbestand im zugesagten Umfang wird vollständig und ohne
Schreibzugriff erfasst; Abweichungen und verwaiste Einträge werden erkannt, fremde Einträge gemeldet
(LH-FA-08 und LH-FA-09 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Mehrere verwaltete ACL-Einträge. Wenn: der Bestand aufgezogen wird.
  Dann: werden alle Einträge im Umfang geliefert.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden
  fehlende Einträge nicht als entfernt gewertet.
- **Negative:** Gegeben: Eine abgeschnittene Antwort. Wenn: sie erkannt wird. Dann: wird sie nicht
  als vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht lesbarer Zielbereiche; Erfassung von Konfiguration
außerhalb des Regelumfangs.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession. Der
Adapter nutzt die transaktionale Semantik der OVSDB (`transact`): eine Transaktion wirkt vollständig
oder gar nicht; Erfolg gilt erst mit gelesenem Zielzustand.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Auftrag. Wenn: ein Schreibschritt ansteht. Dann: wird
  die Sitzung vor dem Schreiben geprüft und die Transaktion nur vollständig ausgeführt.
- **Boundary:** Gegeben: STOP nach Teilerfolg. Wenn: die Sitzung unterbrochen wird. Dann: wird keine
  weitere Transaktion begonnen; die bereits abgeschickte bleibt unangetastet.
- **Negative:** Gegeben: Ein unbekannter Ausgang (Timeout nach der Transaktion). Wenn: er eintritt.
  Dann: führt er nicht zu blindem Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; instanzübergreifende Atomarität.

### LH-FA-11 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte und fremde Einträge bleiben
unberührt. OVSDB-Fehler werden auf die Fehlercodes des Vertrags abgebildet, ohne Secrets oder
interne Angaben weiterzugeben; Teilwirkungen werden nicht als vollständiger Erfolg gemeldet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein OVSDB-Fehler. Wenn: eine Antwort ausgewertet wird. Dann: wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Gegeben: Eine fehlschlagende Transaktion nach Teilschritten. Wenn: sie gemeldet
  wird. Dann: wird keine Wirkung des nicht übernommenen Zustands als Erfolg gemeldet.
- **Negative:** Gegeben: Ein Timeout nach dem Schreiben. Wenn: es eintritt. Dann: wird es als
  unbekannter Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-12 — Eigentumsnachweis

**Beschreibung:** Der Adapter kennzeichnet verwaltete ACL-Einträge über ein festes
Kennzeichnungsfeld des Eintrags (Kandidat: das Namensfeld der ACL; die Festlegung ist in der
Specification zu pinnen), damit Eigentumsnachweis und freigegebener Änderungsumfang getrennt
geprüft werden können (LH-FA-08 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwalteter Eintrag. Wenn: er angelegt wird. Dann: trägt er die
  Eigentums-Merkmale.
- **Boundary:** Gegeben: Ein Eintrag ohne Merkmale mit gleichem Match. Wenn: der Vorab-Abgleich
  läuft. Dann: wird er als fremd behandelt.
- **Negative:** Gegeben: Widersprüchliche oder fremde Merkmale. Wenn: sie gelesen werden. Dann:
  führt das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Zusatzfelder im Ziel.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** Ferne Gegenstellen nur über TLS mit Hostprüfung; lokale Gegenstellen nur über die
freigegebene Socket-Verbindung; keine Rechteerhöhung durch den Adapter.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Regelbestände; Grenzen der Datenbank und
der Durchsetzung werden respektiert und gemeldet.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit von Open NET verwenden.

**Nachweis:** Alle anwendbaren Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare OVS-Testinstanz (Container mit Open vSwitch, bei Bedarf im
Userspace-Datenpfad ohne Kernelmodul) mit synthetischem Regelbestand; Anlage, Abgleich, Entzug,
Drift und Wiederholung gegen die echte Instanz prüfen.

**Nachweis:** E2E-Lauf gegen gepinntes Container-Image.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte OVS-Versionen, Grenzen, Semantiknachweis und
Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Zertifikat oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Netzwerk-Zielsysteme mit den Risiken von
Verwaltungszugangsdaten, unkoordinierten Schreibern, Fremdbestand und Drift.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; OVS-Testimage separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** OVSDB-Verwaltungsprotokoll (JSON-RPC, `transact`) als Kandidat; keine direkten
OpenFlow-Schreibzugriffe; Zugangsdaten ausschließlich über den Secret-Port, nie aus Quelltext oder
Repository.

**Nachweis:** API-Vertrag und unterstützte OVS-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die für den Verwaltungsbereich erforderlichen
Rechte; die Positivliste für ACL-Einträge, Anwendungsorte und Aktionen ist Bestandteil der
Zielbindung; überlappende unkoordinierte Schreibbereiche werden nicht freigegeben.

**Nachweis:** Prüfung der Rechte gegen die Positivliste; Negativtest mit überhöhten Rechten und
überlappenden Bindungen.

## 5. Globale Out-of-Scope-Punkte

Routing, NAT, Load Balancing, TLS-Terminierung, Gateway-Konfiguration (Open-Net-Grenzen), Tunnel
und Verschlüsselung, QoS, sFlow und Telemetrie, direkte OpenFlow-Flussverwaltung, Verwaltung von
Brücken und Ports selbst, aktive Erreichbarkeitstests, Benutzeroberflächen, physisches Löschen
außerhalb des Regelumfangs, Quelladapter.

## 6. Glossar

- **Open vSwitch:** Software-Switch mit OVSDB-Verwaltungsdatenbank.
- **OVSDB:** JSON-RPC-Verwaltungsprotokoll mit atomaren Transaktionen.
- **ACL-Eintrag:** Regel (Richtung, Priorität, Match, Aktion) in der OVSDB.
- **Brücke/Port:** Struktur des Switches; Anwendungsort verwalteter Regeln ist der Port.
- **UUID:** stabile Kennung einer Datenbankzeile.
- **Verwaltungsbereich:** freigegebener Umfang der Zielbindung (Instanz, Brücken, Ports).
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Regeln und Anwendungsorte.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->
