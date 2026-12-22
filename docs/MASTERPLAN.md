# MAGICKS · Masterplan (Konzeptübersicht)

**Stand:** Konzept-Checkpoint P4.11 · **2026-12-22**  
**Typ:** Planungs- und Entscheidungsstand — **kein** ausführbarer Implementierungsplan

## Status auf einen Blick

| Phase | Thema | Status |
| --- | --- | --- |
| **P0** | Bestand / Auditgrenzen (21.12.2026) | Dokumentiert |
| **P1** | Produktvision & Geschäftsmodell | Konzept abgeschlossen |
| **P2** | Pakete, Preise, Monetarisierung | Konzept abgeschlossen |
| **P3** | Kundenreise & Onboarding | Konzept abgeschlossen (Teile durch P4.7.1 **ersetzt**) |
| **P4** | Website Engine & Designqualität | **Bis P4.11 besprochen, offen** (Planung fortsetzbar) |
| **P4B** | Skills, QA, Agentenanweisungen | SPÄTER |
| **P4C** | Kataloge & Integrationen | SPÄTER |
| **P5** | Änderungen nach Bestellung | SPÄTER |
| **P6–P16** | siehe Roadmap unten | SPÄTER |

**Nächster Gesprächspunkt:** [P4.12](concept/P4-Website-Engine.md#p412--ausblick-nicht-festgelegt) Versionsverwaltung und Wiederherstellung  
**Danach:** P4.13 Portabilität, Export, Ablöse

## Dokumentenindex

| Dokument | Inhalt |
| --- | --- |
| [concept/P0-Bestand.md](concept/P0-Bestand.md) | Trennung Altbestand, Auditgrenzen, Infrastruktur-Ausschlüsse |
| [concept/P1-Produkt.md](concept/P1-Produkt.md) | P1.1–P1.10 |
| [concept/P2-Pricebook.md](concept/P2-Pricebook.md) | P2.1–P2.11, Tarife & Wirtschaftlichkeit |
| [concept/P3-Kundenreise.md](concept/P3-Kundenreise.md) | P3.1–P3.13 inkl. ERSETZT-Verweise |
| [concept/P4-Website-Engine.md](concept/P4-Website-Engine.md) | P4.1–P4.11 inkl. P4.3.1 & P4.7.1 |
| [decisions/REGISTER.md](decisions/REGISTER.md) | Entscheidungsregister mit IDs |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | Offene Fragen |
| [admin/HILFE.md](admin/HILFE.md) | Master-Admin-Hilfe (Entwurf) |

## Phasenfolge (Planung, nicht freigegeben)

```text
P0 Bestand
  → P1 Produkt → P2 Pricebook → P3 Kundenreise
  → P4 Website Engine (P4.1–… laufend)
      → P4B Skills & QA-Regeln
      → P4C Kataloge
  → P5 Änderungen
  → P6 KI-Rollen & Governance
  → P7 Modelle & Kostenvergleich
  → P8 Hosting / Domains / Deployment
  → P9 Backend / Daten
  → P10 Master Admin & Kundenportal
  → P10B Dokumentationsstelle (durchsuchbare Hilfe)
  → P11 Billing
  → P12 Datenschutz / Recht / Sicherheit
  → P13 Wirtschaftlichkeit
  → P14 Zielarchitektur
  → P14B Doku- & Entwicklungsregeln
  → P15 Implementierungsplan
  → P16 ggf. autonomer Start (gesonderte Freigabe)
```

**Cursor:** Cloud Agents für Einzelaufträge; **Cursor Projects** für koordinierte Ausführung erst nach Freigabe. Keine Freigaben aus SYNQDRIVE übernehmen.

## Wichtige Querbezüge

| Thema | Primäre Fundstelle |
| --- | --- |
| Akquise-Vorschau (ersetzt alte P3.1/3.8/3.9) | P4.7.1, [DEC-P4-7-001](decisions/REGISTER.md#dec-p4-7-001) |
| SEO/GEO Paketbasis | P4.10, [DEC-P4-10-001](decisions/REGISTER.md#dec-p4-10-001) |
| Keine Komponenten-Bibliothek zum Start | P4.3.1, [DEC-P4-3-001](decisions/REGISTER.md#dec-p4-3-001) |
| QA & Freigabe | P4.11 |
| Pricebook-Zahlen | P2 (PLANWERTE) |

## Geplante Prüffälle (Konzepttests)

Siehe Abschnitt „Prüffälle“ in [P4-Website-Engine.md](concept/P4-Website-Engine.md#prüffälle-konzept--für-spätere-tests) und Tabellen in [P3-Kundenreise.md](concept/P3-Kundenreise.md#prüfbeispiele-für-die-spätere-umsetzung).

## Änderungsnachweis (Doku-PR)

| Feld | Wert |
| --- | --- |
| Dokumentations-Operation | `MAGICKS_CONCEPT_CHECKPOINT_P4_11` |
| Basis-Repository | `FATIHS-MGCKS/MAGICKS-alpha` |
| Maßgebliche Quelle im Repo | [decisions/REGISTER.md](decisions/REGISTER.md) + [concept/](concept/) — Herkunft Owner-Planung 22.12.2026 |

*Implementierung, Merge und Deploy aus diesem Stand: **NEIN**.*