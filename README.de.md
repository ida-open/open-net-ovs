# Open NET Open vSwitch Adapter

**Sprache:** [English](README.md)

## Was ist Open NET Open vSwitch Adapter?

Der Open NET Open vSwitch Adapter soll eine unabhängig veröffentlichbare
Bibliothek zur Provisionierung genehmigter Kommunikationsregeln in Open vSwitch
über das OVSDB-Verwaltungsprotokoll mit JSON-RPC und transaktionalen
`transact`-Operationen werden. Open NET bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation; der Adapter soll den produktunabhängigen Zielvertrag
des Open-NET-Frameworks implementieren, ohne eigene Runtime, eigene Datenbank
oder Änderungen am Kern. Er verwaltet erlaubende ACL-Einträge an freigegebenen
Ports einer gebundenen OVS-Instanz; fremde ACL-Einträge, Ports und Brücken sowie
direkte OpenFlow-Schreibzugriffe und allgemeine Switch-Konfiguration sind nicht
Gegenstand.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open NET Open vSwitch Adapter?

Open NET formuliert genehmigte Kommunikationsregeln; Open vSwitch bildet sie als
ACL-Einträge ab, die über die ACL-Beziehung eines Ports wirksam werden. Dieser
Adapter soll genau diese Port-Bindungen verwalten, ohne Brücken, Ports oder
OpenFlow-Flüsse direkt zu konfigurieren. Fremde additive Regeln werden erkannt
und gemeldet; ohne nachgewiesene Durchsetzung wird keine Isolationszusage
abgegeben.

## Kerngedanke

Open NET bleibt führend für Sollzustand, Freigaben und Verifikation; der Adapter
setzt ausschließlich die freigegebene Zielvorgabe um. Verwaltete ACL-Einträge
sollen über ein festes Kennzeichnungsfeld erkannt werden; ihre UUID in der OVSDB
identifiziert die Regel, sodass Priorität, Reihenfolge oder gleiche
Match-Ausdrücke allein nicht zur Übernahme fremder Regeln führen.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
