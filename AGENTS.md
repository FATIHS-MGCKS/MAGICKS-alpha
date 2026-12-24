# AGENTS.md · Arbeitsanleitung für Cursor Agents

**Repository:** `FATIHS-MGCKS/MAGICKS-alpha`
**Modus:** Nur Planung und Dokumentation (Stand P0B–P5.20, Entscheidungsdatum 2026-12-24)
**PR-Stand:** **zur Owner-Prüfung** (Doku-Operation `MAGICKS_P5_20_CONSOLIDATION`)

## Maßgebliche Arbeitsgrundlage (self-contained)

Dieses Repository ist **ohne Chatverlauf, externe Anhänge oder lokale Owner-Dateien** lesbar. Verbindliche interne Quellen:

1. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — Kursänderungen und stabile IDs
2. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — P0B-Querschnitt inkl. **35 ARCH-***-Prinzipien, Leitprinzipien und [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci) Risikoablauf
3. [docs/concept/P4B-Skills.md](docs/concept/P4B-Skills.md) — **Primäre Fachquelle** produktive KI (P4B.1–P4B.15)
4. [docs/concept/P5-Aenderungen.md](docs/concept/P5-Aenderungen.md) — **Primäre Fachquelle** Änderungen & Vertrag (P5.1–P5.20)
5. Konsolidierte Fachkapitel unter [docs/concept/](docs/concept/)
6. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
7. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)

Historische Planungsphasen dürfen in REGISTER oder Fußnoten **zur Herkunft** genannt werden — sie sind **nicht** als separate Pflichtlektüre außerhalb dieses Repos vorausgesetzt.

## Lesereihenfolge

1. Diese Datei (`AGENTS.md`)
2. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)
3. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — bei Architektur-, i18n-, Budget- und Agentenregeln
4. [docs/concept/P4B-Skills.md](docs/concept/P4B-Skills.md) — bei KI-Teams, Skills, Test Studio, AI Center
5. [docs/concept/P5-Aenderungen.md](docs/concept/P5-Aenderungen.md) — bei Änderungen, Kontingenten, Pause, Kündigung
6. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — bei Konflikten zuerst
7. Relevante Kapitel unter `docs/concept/`
8. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
9. Bei Admin-/Prozessfragen: [docs/admin/HILFE.md](docs/admin/HILFE.md)

**Nächster Gesprächspunkt (Planung, nicht starten):** **P6** — KI-Rollen und Governance.

## Projektgrenzen

| Erlaubt | Verboten (ohne gesonderte Owner-Freigabe) |
| --- | --- |
| Markdown-Dokumentation in diesem Repo | Produktcode, Pakete, CI-Workflows, Infrastruktur |
| Korrekturen und Konsolidierung der Konzeptdoku | Autonomes Merge auf `main` |
| Neue **OFFEN**-Einträge bei erkannten Lücken | Neue **BESCHLOSSEN**-Produktentscheidungen |
| Verweise auf externe Prüfkandidaten (Skills) | Einbindung/Installation/Ausführung externer Skills ohne Lizenzprüfung ([P4B.3](docs/concept/P4B-Skills.md#p4b3--externe-skills)) |
| Dokumentation von Prüffällen für spätere Tests | Behauptete Implementierung, Deploy, Benchmark-**Ausführung**, bezahlte Tests |

**Nicht anfassen:** `FATIHS-MGCKS/magicks` (laufender Agenturauftritt), SYNQDRIVE, KVM 4, Fremdkundenprojekte.

## Quellenpriorität bei Konflikten

1. Einträge in [REGISTER.md](docs/decisions/REGISTER.md) und explizite **ERSETZT**-Markierungen
2. [GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) für ARCH- und P0B-Querschnittsregeln
3. Konsolidierte Kapitel `docs/concept/` (P4B maßgeblich für produktive KI)
4. [OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md), wenn zwei gleichwertige Regeln ohne REGISTER-Eintrag kollidieren

Wenn zwei Regeln widersprüchlich sind und keine REGISTER-Zuordnung existiert: **beide Fundstellen** in OPEN-QUESTIONS mit konkreter Frage dokumentieren; **nicht** selbst entscheiden.

## Statussprache

- Unterscheide **BESCHLOSSEN**, **PLANWERT** / **Startwert**, **Vorschlag**, **UNBESTÄTIGTE VORSCHLÄGE**, **OFFEN**, **SPÄTER**, **ERSETZT**.
- Tabellen mit Preisen, Budgets und Kontingenten sind **PLANWERTE**, sofern nicht explizit als BESCHLOSSEN markiert.
- Anbieterlisten sind **Kandidaten**, keine Beschaffungsfreigabe.

## Zahlungs- und Mietterminologie (verbindlich in Doku)

- **Prüfung des hinterlegten Zahlungsmittels** ≠ Belastung der Website-Miete ([DEC-GEM-003](docs/decisions/REGISTER.md#dec-gem-003)).
- **Website-Miete / erste Mietperiode** beginnt erst mit **erfolgreicher Veröffentlichung** auf der vereinbarten **Kundendomain** ([DEC-GEM-002](docs/decisions/REGISTER.md#dec-gem-002)).
- Vorschau-Subdomains: **keine** Miete.

## P4B-Grundregeln für Agenten

- **Kreative Freiheit innerhalb klar definierter Grenzen** ([P4B](docs/concept/P4B-Skills.md#leitprinzipien-ki-teams), [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung)).
- **Keine** eigenständige Modifikation produktiver Skills, Playbooks oder Agenteninstruktionen — nur über Git/PR ([DEC-P4B-5-001](docs/decisions/REGISTER.md#dec-p4b-5-001)).
- **Keine** Umgehung von Sicherheits-, Mandanten-, Budget- und Missbrauchsregeln ([P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P4.7.1](docs/concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).
- **Keine** ungeprüften externen Skills installieren, ausführen oder Inhalte ins Repo kopieren ([P4B.3](docs/concept/P4B-Skills.md#p4b3--externe-skills)).
- **Keine** automatischen Updates externer Skill-Quellen ([P4B.11](docs/concept/P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten)).
- **Keine** kostenpflichtigen Tests oder API-Aufrufe ohne gesonderte Owner-Freigabe ([P4B.12](docs/concept/P4B-Skills.md#p4b12--magicks-test-studio), P7B).

## Risikobasierter Ablauf (P0B.15)

Vor jeder inhaltlichen Änderung: Umfang und Risikoklasse (**LOW** / **MEDIUM** / **HIGH**) einschätzen.

| Risiko | Maßnahme |
| --- | --- |
| **LOW** | Eigenprüfung + relevante CI |
| **MEDIUM** | Gezielte Gegenprüfung |
| **HIGH** | **Verpflichtende** unabhängige Gegenprüfung + erweiterte Tests |

Details: [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci).

## Änderungen an Entscheidungen

Änderungen am Status **BESCHLOSSEN** nur nach **ausdrücklichem Owner-Beschluss**. Agenten dürfen:

- Tippfehler, Links und Verweise korrigieren
- Konsolidierung und ERSETZT-Kennzeichnung ergänzen
- OFFEN-Fragen präzisieren

Agenten dürfen **nicht**:

- Tarife, Freigabeabläufe oder QA-Schwellen eigenständig verschärfen oder lockern
- Implementierung, Kauf, Migration, Deployment, Skill-Installation oder bezahlte Tests aus diesem Repo ableiten
- Secrets, interne Tokens oder Kundenbeispiele übernehmen

## Freigabegrenzen (Planungsstand)

```
DOCUMENTATION_ONLY=YES
IMPLEMENTATION=FORBIDDEN
SKILL_INSTALLATION=FORBIDDEN
EXTERNAL_API_EXECUTION=FORBIDDEN
PAID_TESTS=FORBIDDEN
INFRASTRUCTURE_CHANGES=FORBIDDEN
AUTONOMOUS_MERGE=FORBIDDEN
DEPLOY=FORBIDDEN
NEXT_PHASE_START=FORBIDDEN   # z. B. P6, Implementierung, Benchmark-Läufe
STOP=AWAIT_OWNER_REVIEW        # nach Doku-PR
```

Ein Dokumentations-PR enthält **nur** vereinbarte Markdown-Änderungen.

## Nachweis bei Doku-PRs

- `git diff --check` (kein trailing whitespace)
- Relative Links und Überschriftenanker prüfen
- REGISTER bei jeder Kursänderung mitpflegen
- Abdeckung dokumentierter Konzeptphasen wahren: P0B.1–16, P1.1–10, P2.1–12, P3.1–13 (inkl. ERSETZT), P4.1–13, P4B.1–15, P5.1–20
- **35** ARCH-IDs in [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien); **9** Plattformsprachen P0B.2; **15** Skill-Fachgebiete P4B.2
- Trennung prüfen: **P0B.8** ≠ P8B Mail; **P0B.12** ≠ P12B Recht; **P0B.4** Zugriff ≠ P4B Skills
- Commit nur Dokumentationsdateien; Titelschema: `docs: …`

Bei P4B-Doku-PRs zusätzlich die betroffenen Abschnitte und Register-Einträge gegen den Owner-Auftrag spiegeln — **ohne** die allgemeine Liste oben durch eine ausschließlich P4B-spezifische Checkliste zu ersetzen.

## Cursor-Arbeitsweise (Zielbild)

- **Cursor Cloud Agents:** einzelne, abgegrenzte Aufträge (Doku; später ggf. umsetzungsbezogen nach Freigabe)
- **Cursor Projects:** koordinierte Ausführung erst nach gesonderter Freigabe (z. B. P16)

Produktive KI-Team-Regeln: [P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance) und [P4B](docs/concept/P4B-Skills.md) — **nicht** aus SYNQDRIVE übernehmen.