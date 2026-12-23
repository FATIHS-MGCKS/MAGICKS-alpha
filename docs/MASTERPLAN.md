# MAGICKS · Masterplan (Konzeptübersicht)

**Stand:** P0B–P4B.2 · **2026-12-23** · **zur Owner-Prüfung**
**Typ:** Planungs- und Entscheidungsstand — **kein** ausführbarer Implementierungsplan

## Status auf einen Blick

| Phase | Thema | Status |
| --- | --- | --- |
| **P0** | Bestand / Auditgrenzen (21.12.2026) | Dokumentiert |
| **P0B** | Übergreifende Grundlagen (ARCH, i18n, Governance, …) | Dokumentiert · [GRUNDLAGEN.md](foundation/GRUNDLAGEN.md) |
| **P1** | Produktvision & Geschäftsmodell | Konzept abgeschlossen |
| **P2** | Pakete, Preise, Monetarisierung | Konzept abgeschlossen (inkl. P2.12 Portal/Mail) |
| **P3** | Kundenreise & Onboarding | Konzept abgeschlossen (Teile durch P4.7.1 **ersetzt**) |
| **P4** | Website Engine & Designqualität | **P4.1–P4.13** beschlossen (Konzeptdoku) |
| **P4B** | Skills & Wissensarchitektur | **P4B.1–P4B.2** beschlossen; P4B.3+ Planung |
| **P4C** | Kataloge & Integrationen | SPÄTER |
| **P7B** | Benchmarking (Messung vor Produktionsbudgets) | Planung — siehe unten |
| **P8B** | MAGICKS Mail zum Marktstart | Planung — siehe unten |
| **P12B** | Rechtstexte | Planung — siehe unten |
| **P5–P16** | siehe Roadmap unten | SPÄTER |

**Nächster Gesprächspunkt:** [P4B.3](concept/P4B-Skills.md#p4b3--planungsausblick) — externe Skills beurteilen
**Nicht automatisch starten** ohne neuen Owner-Auftrag.

## Dokumentenindex

| Dokument | Inhalt |
| --- | --- |
| [foundation/GRUNDLAGEN.md](foundation/GRUNDLAGEN.md) | P0B.1–P0B.16 · 35 ARCH-Prinzipien |
| [concept/P0-Bestand.md](concept/P0-Bestand.md) | Trennung Altbestand, Auditgrenzen |
| [concept/P1-Produkt.md](concept/P1-Produkt.md) | P1.1–P1.10 |
| [concept/P2-Pricebook.md](concept/P2-Pricebook.md) | P2.1–P2.12 |
| [concept/P3-Kundenreise.md](concept/P3-Kundenreise.md) | P3.1–P3.13 |
| [concept/P4-Website-Engine.md](concept/P4-Website-Engine.md) | P4.1–P4.13 |
| [concept/P4B-Skills.md](concept/P4B-Skills.md) | P4B.1–P4.2 |
| [decisions/REGISTER.md](decisions/REGISTER.md) | Entscheidungsregister |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | Offene Fragen |
| [admin/HILFE.md](admin/HILFE.md) | Master-Admin-Hilfe (Entwurf) |

## P7B · Benchmarking (Planung)

**Zweck:** Tatsächlichen Aufwand messen, **bevor** Produktionsbudgets final festgelegt werden ([P0B.13](foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung)).

Beratung, Recherche, Art Direction, Bildvorschau-Varianten, Text, Programmierung, Responsive, QA, Wiederholungen, Änderungen und Übersetzungen **getrennt** betrachten. Modell, Qualität, Kosten, Zeit, Fehlläufe, Ausreißer und Gesamtkosten je gewonnenem Kunden.

**PLANWERT:** 10 / 30 / 50 / 100 Websites als unverbindliche Teststufen (Technik, Modelle, Branchen, Wirtschaftlichkeit). Weder Gesamtumfang noch Ausgaben freigegeben. Höhere Testbudgets sind **UNBESTÄTIGTE VORSCHLÄGE** — keine Testfreigabe aus diesem Stand.

## P8B · MAGICKS Mail zum Marktstart (Planung)

**BESCHLOSSEN (Zielbild):** Eigenständiges, monatlich kündbares White-Label-Zusatzprodukt über **externen** Anbieter — **kein** eigener Mailserver. Einrichtung und Verwaltung im Kundenportal als Ziel.

Preise gebündelt in [P2.12](concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail). Mail bei Website-Pause weiter möglich; bei Kündigung/Ablöse/Hostingwechsel separat weiterbestehen, sofern Domain und Routing stimmen.

**OFFEN:** Reseller-Rechte, API, DNS, Schutz bestehender Postfächer, Zustellung, Migration, Support, Datenschutz, Gesamtkosten, Anbieter, Speichergröße, Einkaufskosten; Neuzuordnung innerhalb Abrechnungsperioden → **P11**.

**Abgrenzung:** [P0B.8](foundation/GRUNDLAGEN.md#p0b8--barrierefreiheit) Barrierefreiheit ≠ Mailprodukt.

## P12B · Rechtstexte (Planung)

**Ziel:** Keine geplante kostenpflichtige Partnerschaft **pro Website** zum Start. Eigene regelbasierte Lösung mit fachlich geprüften, versionierten Bausteinen für unterstützte Standardfälle. KI unterstützt Faktenaufnahme, Vollständigkeit, Sonderfallerkennung — **keine** autonome Rechtsfreigabe, **keine** Rechtsgarantie.

Impressum und Datenschutzerklärung im Standardumfang vorgesehen. Eigene Texte zulassen; Änderungen der Dienste erkennen; Aktualisierungsbedarf anzeigen; Kundenbestätigung vor Veröffentlichung.

**OFFEN:** Anwendbarkeit, Zulässigkeit, Prüfkosten, Länderabdeckung vor kommerzieller Freigabe; Zusammenspiel mit optionaler automatischer Veröffentlichung.

**Abgrenzung:** [P0B.12](foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) Ereignisprotokoll ≠ Rechtstextprodukt.

## Phasenfolge (Planung, nicht freigegeben)

```text
P0 Bestand → P0B Grundlagen
  → P1 Produkt → P2 Pricebook → P3 Kundenreise
  → P4 Website Engine (P4.1–P4.13)
      → P4B Skills (P4B.3+ offen)
      → P4C Kataloge
  → P5 Änderungen
  → P6 KI-Rollen & Governance (ergänzt P0B.7)
  → P7 Modelle & Kostenvergleich · P7B Benchmarking
  → P8 Hosting / Domains / Deployment · P8B Mail
  → P9 Backend / Daten
  → P10 Master Admin & Kundenportal
  → P11 Billing
  → P12 Datenschutz / Recht / Sicherheit · P12B Rechtstexte
  → P13 Wirtschaftlichkeit
  → P14 Zielarchitektur · P14B Doku- & Entwicklungsregeln
  → P15 Implementierungsplan
  → P16 ggf. autonomer Start (gesonderte Freigabe)
```

**Cursor:** Cloud Agents für Einzelaufträge; **Cursor Projects** für koordinierte Ausführung erst nach Freigabe.

## Wichtige Querbezüge

| Thema | Primäre Fundstelle |
| --- | --- |
| 35 Architekturprinzipien | [GRUNDLAGEN P0B.1](foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien) |
| Agenten- und CI-Risiko | [P0B.15](foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci), [AGENTS.md](../AGENTS.md) |
| Versionen & Wiederherstellung | P4.12, [DEC-P4-12-001](decisions/REGISTER.md#dec-p4-12-001) |
| Ablöse & Export | P4.13, [DEC-P4-13-001](decisions/REGISTER.md#dec-p4-13-001) |
| Skills & Kontext | P4B, [DEC-P4B-1-001](decisions/REGISTER.md#dec-p4b-1-001) |
| Portalbenutzer & Mailpreise | P2.12, P8B |
| Akquise-Vorschau | P4.7.1, [DEC-P4-7-001](decisions/REGISTER.md#dec-p4-7-001) |

## Änderungsnachweis (Doku-PR)

| Feld | Wert |
| --- | --- |
| Dokumentations-Operation | `MAGICKS_P0B_16_CONSOLIDATION` |
| Basis-Repository | `FATIHS-MGCKS/MAGICKS-alpha` |
| Basis-Commit (PR #1) | `e103121bd6187084ad073913deb129a1e7b3b270` |
| Entscheidungs-Snapshot | 2026-12-23 |

*Implementierung, autonomer Merge und Deploy aus diesem Stand: **NEIN**.*