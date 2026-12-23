# AGENTS.md · Arbeitsanleitung für Cursor Agents

**Repository:** `FATIHS-MGCKS/MAGICKS-alpha`
**Modus:** Nur Planung und Dokumentation (Stand P0B–P4B.2, Entscheidungsdatum 2026-12-23)
**PR-Stand:** **zur Owner-Prüfung** (Doku-Operation `MAGICKS_P0B_16_CONSOLIDATION`)

## Maßgebliche Arbeitsgrundlage (self-contained)

Dieses Repository ist **ohne Chatverlauf, externe Anhänge oder lokale Owner-Dateien** lesbar. Verbindliche interne Quellen:

1. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — Kursänderungen und stabile IDs
2. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — P0B-Querschnitt inkl. **35 ARCH-***-Prinzipien und [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci) Risikoablauf
3. Konsolidierte Fachkapitel unter [docs/concept/](docs/concept/)
4. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
5. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)

Historische Planungsphasen dürfen in REGISTER oder Fußnoten **zur Herkunft** genannt werden — sie sind **nicht** als separate Pflichtlektüre außerhalb dieses Repos vorausgesetzt.

## Lesereihenfolge

1. Diese Datei (`AGENTS.md`)
2. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)
3. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — bei Architektur-, i18n-, Budget- und Agentenregeln
4. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — bei Konflikten zuerst
5. Relevante Kapitel unter `docs/concept/`
6. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
7. Bei Admin-/Prozessfragen: [docs/admin/HILFE.md](docs/admin/HILFE.md)

**Nächster Gesprächspunkt (Planung, nicht starten):** [P4B.3](docs/concept/P4B-Skills.md#p4b3--planungsausblick) — externe Skills beurteilen.

## Projektgrenzen

| Erlaubt | Verboten (ohne gesonderte Owner-Freigabe) |
| --- | --- |
| Markdown-Dokumentation in diesem Repo | Produktcode, Pakete, CI-Workflows, Infrastruktur |
| Korrekturen und Konsolidierung der Konzeptdoku | Autonomes Merge auf `main` |
| Neue **OFFEN**-Einträge bei erkannten Lücken | Neue **BESCHLOSSEN**-Produktentscheidungen |
| Verweise auf externe Prüfkandidaten (Skills) | Einbindung externer Skills ohne Lizenzprüfung ([P4B.3](docs/concept/P4B-Skills.md#p4b3--planungsausblick)) |
| Dokumentation von Prüffällen für spätere Tests | Behauptete Implementierung, Deploy, Benchmark-**Ausführung** |

**Nicht anfassen:** `FATIHS-MGCKS/magicks` (laufender Agenturauftritt), SYNQDRIVE, KVM 4, Fremdkundenprojekte.

## Quellenpriorität bei Konflikten

1. Einträge in [REGISTER.md](docs/decisions/REGISTER.md) und explizite **ERSETZT**-Markierungen
2. [GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) für ARCH- und P0B-Querschnittsregeln
3. Konsolidierte Kapitel `docs/concept/`
4. [OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md), wenn zwei gleichwertige Regeln ohne REGISTER-Eintrag kollidieren

## Statussprache

- Unterscheide **BESCHLOSSEN**, **PLANWERT** / **Startwert**, **Vorschlag**, **UNBESTÄTIGTE VORSCHLÄGE**, **OFFEN**, **SPÄTER**, **ERSETZT**.
- Tabellen mit Preisen, Budgets und Kontingenten sind **PLANWERTE**, sofern nicht explizit als BESCHLOSSEN markiert.
- Anbieterlisten sind **Kandidaten**, keine Beschaffungsfreigabe.

## Zahlungs- und Mietterminologie (verbindlich in Doku)

- **Prüfung des hinterlegten Zahlungsmittels** ≠ Belastung der Website-Miete ([DEC-GEM-003](docs/decisions/REGISTER.md#dec-gem-003)).
- **Website-Miete** beginnt erst mit erfolgreicher Veröffentlichung auf der Kundendomain ([DEC-GEM-002](docs/decisions/REGISTER.md#dec-gem-002)).
- Vorschau-Subdomains: **keine** Miete.

## Risikobasierter Ablauf (P0B.15)

Vor jeder inhaltlichen Änderung: Umfang und Risikoklasse (**LOW** / **MEDIUM** / **HIGH**) einschätzen; bei **HIGH** unabhängige Gegenprüfung einplanen. Details: [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci).

## Änderungen an Entscheidungen

Änderungen am Status **BESCHLOSSEN** nur nach **ausdrücklichem Owner-Beschluss**. Agenten dürfen Tippfehler, Links, Konsolidierung und OFFEN-Präzisierung; nicht Tarife, Freigabeabläufe oder QA-Schwellen eigenständig ändern.

## Freigabegrenzen (Planungsstand)

```
DOCUMENTATION_ONLY=YES
IMPLEMENTATION=FORBIDDEN
AUTONOMOUS_MERGE=FORBIDDEN
DEPLOY=FORBIDDEN
INFRASTRUCTURE_CHANGES=FORBIDDEN
NEXT_PHASE_START=FORBIDDEN   # z. B. Implementierung, P4B.3-Umsetzung, Benchmark-Läufe
STOP=AWAIT_OWNER_REVIEW        # nach Doku-PR
```

Ein Dokumentations-PR enthält **nur** vereinbarte Markdown-Änderungen.

## Nachweis bei Doku-PRs

- `git diff --check` (kein trailing whitespace)
- Relative Links und Überschriftenanker prüfen
- REGISTER bei jeder Kursänderung mitpflegen
- Abdeckung: P0B.1–16, P1.1–10, P2.1–12, P3.1–13 (inkl. ERSETZT), P4.1–13, P4B.1–2
- **35** ARCH-IDs in [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien); **9** Plattformsprachen P0B.2; **15** Skill-Fachgebiete P4B.2
- Trennung prüfen: P0B.8 ≠ P8B Mail; P0B.12 ≠ P12B Recht; P0B.4 Zugriff ≠ P4B Skills
- Commit nur Dokumentationsdateien; Titelschema: `docs: …`

## Cursor-Arbeitsweise (Zielbild)

- **Cursor Cloud Agents:** abgegrenzte Aufträge (Doku; später Implementierung nur nach Freigabe)
- **Cursor Projects:** koordinierte Ausführung erst nach gesonderter Freigabe (z. B. P16)

Produktive KI-Team-Regeln: [P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance) und [P4B](docs/concept/P4B-Skills.md) — nicht aus SYNQDRIVE übernehmen.