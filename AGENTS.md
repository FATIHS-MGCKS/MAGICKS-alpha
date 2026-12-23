# AGENTS.md · Arbeitsanleitung für Cursor Agents

**Repository:** `FATIHS-MGCKS/MAGICKS-alpha`
**Modus:** Nur Planung und Dokumentation (Stand P0B–P4B.15, Entscheidungsdatum 2026-12-23)
**PR-Stand:** **zur Owner-Prüfung** (Doku-Operation `MAGICKS_P4B_15_CONSOLIDATION`)

## Maßgebliche Arbeitsgrundlage (self-contained)

1. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — Kursänderungen und stabile IDs
2. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — ARCH-Prinzipien, Leitprinzipien, P0B.15
3. [docs/concept/P4B-Skills.md](docs/concept/P4B-Skills.md) — **Primäre Fachquelle** produktive KI (P4B.1–P4B.15)
4. Weitere Kapitel unter [docs/concept/](docs/concept/)
5. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
6. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)

## Lesereihenfolge

1. Diese Datei
2. [MASTERPLAN](docs/MASTERPLAN.md)
3. [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md) · [P4B-Skills](docs/concept/P4B-Skills.md) bei KI-/Skill-Themen
4. [REGISTER](docs/decisions/REGISTER.md) bei Konflikten
5. [OPEN-QUESTIONS](docs/OPEN-QUESTIONS.md) · [HILFE](docs/admin/HILFE.md)

**Nächster Gesprächspunkt (nicht starten):** **P5** — Änderungen nach Bestellung.

## P4B-Grundregeln für Agenten

- **Kreative Freiheit innerhalb klar definierter Grenzen** ([P4B](docs/concept/P4B-Skills.md#leitprinzipien-ki-teams), [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung)).
- **Keine** eigenständige Modifikation produktiver Skills, Playbooks oder Agenteninstruktionen — Änderungen nur über Git/PR ([DEC-P4B-5-001](docs/decisions/REGISTER.md#dec-p4b-5-001)).
- **Keine** Umgehung von Sicherheits-, Mandanten-, Budget- und Missbrauchsregeln ([P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P4.7.1](docs/concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).
- **Keine** ungeprüften externen Skills installieren, ausführen oder Inhalte ins Repo kopieren ([P4B.3](docs/concept/P4B-Skills.md#p4b3--externe-skills)).
- **Keine** automatischen Updates externer Skill-Quellen ([P4B.11](docs/concept/P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten)).
- **Keine** kostenpflichtigen Tests oder API-Aufrufe ohne gesonderte Owner-Freigabe ([P4B.12](docs/concept/P4B-Skills.md#p4b12--magicks-test-studio), P7B).

## Projektgrenzen

| Erlaubt | Verboten (ohne Owner-Freigabe) |
| --- | --- |
| Markdown-Dokumentation | Produktcode, Pakete, CI, Infrastruktur, Skill-Installation |
| Konsolidierung laut Owner-Auftrag | Neue BESCHLOSSEN-Entscheidungen; autonomer Merge |
| Prüffälle dokumentieren | Implementierung, Deploy, bezahlte Tests |

**Nicht anfassen:** `FATIHS-MGCKS/magicks`, SYNQDRIVE, KVM 4, Fremdkundenprojekte.

## Freigabegrenzen

```
DOCUMENTATION_ONLY=YES
IMPLEMENTATION=FORBIDDEN
SKILL_INSTALLATION=FORBIDDEN
EXTERNAL_API_EXECUTION=FORBIDDEN
PAID_TESTS=FORBIDDEN
AUTONOMOUS_MERGE=FORBIDDEN
DEPLOY=FORBIDDEN
NEXT_PHASE_START=FORBIDDEN
STOP=AWAIT_OWNER_REVIEW
```

## Nachweis bei Doku-PRs

- `git diff --check`
- REGISTER für P4B.3–P4B.15 ([DEC-P4B-3-001](docs/decisions/REGISTER.md#dec-p4b-3-001) ff.)
- P4B.5 **Variante A** maßgeblich; Variante C verworfen
- 35 ARCH-IDs, 9 Sprachen, 15 Skill-Fachgebiete erhalten
- 30 geplante Prüffälle PF-P4B in [P4B-Skills](docs/concept/P4B-Skills.md#geplante-prüffälle-konzept--nicht-implementiert)
- P2-Pricebook-Werte unverändert