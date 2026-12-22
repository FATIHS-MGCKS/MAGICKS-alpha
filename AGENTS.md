# AGENTS.md · Arbeitsanleitung für Cursor Agents

**Repository:** `FATIHS-MGCKS/MAGICKS-alpha`
**Modus:** Nur Planung und Dokumentation (Stand P4.11, Entscheidungsdatum 2026-12-22)

## Maßgebliche Arbeitsgrundlage (self-contained)

Dieses Repository ist **ohne Chatverlauf, externe Anhänge oder lokale Owner-Dateien** lesbar. Verbindliche interne Quellen:

1. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — Kursänderungen und stabile IDs
2. Konsolidierte Fachkapitel unter [docs/concept/](docs/concept/)
3. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md) — ungeklärte Punkte
4. [docs/MASTERPLAN.md](docs/MASTERPLAN.md) — Übersicht und Wiedereinstieg

Historische Planungsphasen (P1–P3 Ursprungstexte, Owner-Checkpoint vom 22.12.2026) dürfen in REGISTER oder Fußnoten **zur Herkunft** genannt werden — sie sind **nicht** als separate Pflichtlektüre außerhalb dieses Repos vorausgesetzt.

## Lesereihenfolge

1. Diese Datei (`AGENTS.md`)
2. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)
3. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — bei Konflikten zuerst
4. Relevante Kapitel unter `docs/concept/`
5. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
6. Bei Admin-/Prozessfragen: [docs/admin/HILFE.md](docs/admin/HILFE.md)

## Projektgrenzen

| Erlaubt | Verboten (ohne gesonderte Owner-Freigabe) |
| --- | --- |
| Markdown-Dokumentation in diesem Repo | Produktcode, Pakete, CI-Workflows, Infrastruktur |
| Korrekturen und Konsolidierung der Konzeptdoku | Änderungen an `main` ohne PR |
| Neue **OFFEN**-Einträge bei erkannten Lücken | Neue **BESCHLOSSEN**-Produktentscheidungen |
| Verweise auf externe Prüfkandidaten (Skills) | Einbindung externer Skills ohne Lizenzprüfung |
| Dokumentation von Prüffällen für spätere Tests | Behauptete Implementierung, Deploy, Merge |

**Nicht anfassen:** `FATIHS-MGCKS/magicks` (laufender Agenturauftritt), SYNQDRIVE, KVM 4, Fremdkundenprojekte.

## Quellenpriorität bei Konflikten

1. Einträge in [REGISTER.md](docs/decisions/REGISTER.md) und explizite **ERSETZT**-Markierungen in den Konzeptkapiteln
2. Konsolidierte Kapitel `docs/concept/P0`–`P4`
3. [OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md), wenn zwei gleichwertige Regeln ohne REGISTER-Eintrag kollidieren

Wenn zwei Regeln widersprüchlich sind und keine REGISTER-Zuordnung existiert: **beide Fundstellen** in OPEN-QUESTIONS mit konkreter Frage dokumentieren; **nicht** selbst entscheiden.

## Statussprache

- Unterscheide **Zielprodukt (beschlossen)**, **Machbarkeit (offen)** und **Implementierung (nicht gestartet)**.
- Tabellen mit Preisen, Budgets und Kontingenten sind **PLANWERTE**, sofern nicht explizit als BESCHLOSSEN markiert.
- Anbieterlisten (Supabase, Metronic, Hostinger, Zahlungsanbieter, KI-Modelle) sind **Kandidaten**, keine Beschaffungsfreigabe.

## Zahlungs- und Mietterminologie (verbindlich in Doku)

- **Prüfung des hinterlegten Zahlungsmittels** = Validierung vor Programmierung/Bestellabschluss — **nicht** gleichbedeutend mit Belastung der Website-Miete.
- **Website-Miete / erste Mietperiode** beginnt erst mit **erfolgreicher Veröffentlichung** auf der vereinbarten **Kundendomain** (siehe P3.10, DEC-GEM-002).
- Vorschau-Subdomains: **keine** Miete.

## Änderungen an Entscheidungen

Änderungen am Status **BESCHLOSSEN** nur nach **ausdrücklichem Owner-Beschluss**. Agenten dürfen:

- Tippfehler, Links und Verweise korrigieren
- Konsolidierung und ERSETZT-Kennzeichnung ergänzen
- OFFEN-Fragen präzisieren

Agenten dürfen **nicht**:

- Tarife, Freigabeabläufe oder QA-Schwellen eigenständig verschärfen oder lockern
- Implementierung, Kauf, Migration oder Deployment aus diesem Repo ableiten
- Secrets, interne Tokens, Kundenbeispiele oder Serveradressen aus Audits übernehmen

## Freigabegrenzen (Planungsstand P4.11)

```
IMPLEMENTATION=FORBIDDEN
MERGE (autonom)=FORBIDDEN
DEPLOY=FORBIDDEN
NEXT_PHASE_START=FORBIDDEN   # z. B. P4.12+ ohne neuen Owner-Auftrag
```

Ein Dokumentations-PR **erstellt und aktualisiert** nur die vereinbarten Markdown-Dateien.

## Nachweis bei Doku-PRs

- Relative Links und Anker prüfen
- REGISTER bei jeder Kursänderung mitpflegen
- Abdeckung P1.1–10, P2.1–11, P3.1–13 (inkl. ERSETZT-Hinweise), P4.1–11 (inkl. P4.3.1, P4.7.1)
- Commit nur Dokumentationsdateien; Titelschema: `docs: …`

## Cursor-Arbeitsweise (Zielbild)

- **Cursor Cloud Agents:** einzelne, abgegrenzte Aufträge (Doku, später ggf. umsetzungsbezogen nach Freigabe)
- **Cursor Projects:** koordinierte Ausführung erst nach gesonderter Freigabe (z. B. P16)

Produktive KI-Team-Regeln werden in **P6 / P4B** geplant — nicht aus diesem Zwischenstand ableiten.