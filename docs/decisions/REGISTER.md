# Entscheidungsregister (REGISTER)

**Stand:** Konzept P0B–P7B · **P7B.1–P7B.27** dokumentiert · **P8.1–P8.28** beschlossen (Konzept, **2026-12-30**) · Ausführung/Betrieb **ausstehend**
Stabile IDs für Verweise aus Konzeptkapiteln und Agenten-Anweisungen.

**Status-Legende:** BESCHLOSSEN · ERSETZT · PLANWERT · OFFEN · SPÄTER

---

## DEC-P0-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P0-001 |
| **Status** | **ERSETZT** (frühere Empfehlung) / **BESCHLOSSEN** (neu) |
| **Datum** | 2026-12-22 (Checkpoint) |
| **Titel** | KVM 4 und VPS-Mitnutzung |
| **Grund** | SYNQDRIVE-Infrastruktur trennen; Audit-Empfehlung VPS-Mitnutzung wirtschaftlich/organisatorisch aufgehoben |
| **Konsequenz** | KVM 4 **ausschließlich** SYNQDRIVE; MAGICKS-alpha ohne VPS-Mitnutzung planen |
| **Quelle** | Checkpoint P0; [P0-Bestand.md](../concept/P0-Bestand.md) |
| **Ersetzt** | Frühere Empfehlung MAGICKS-VPS-Mitnutzung |

---

## DEC-P3-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P3-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 (P3.13) |
| **Titel** | Insights statt kostenlosem Monatsbericht |
| **Grund** | Günstige Mietpreise halten; aufwendige Auswertung als Add-on |
| **Konsequenz** | Grundangebot = Hilfe + Wartung; MAGICKS Insights 14,90 €/Monat (Startwert) separat |
| **Quelle** | [P3-Kundenreise.md](../concept/P3-Kundenreise.md#p313--betreuung-insights-und-zusatzangebote) |
| **Ersetzt** | Früherer Vorschlag kostenloser Monatsbericht + drei Betreuungsmodi |

---

## DEC-P4-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-3-001 |
| **Status** | **BESCHLOSSEN** / Bibliothek **SPÄTER** |
| **Datum** | 2026-12-22 |
| **Titel** | Keine visuelle Komponenten-Bibliothek zum Start |
| **Grund** | Amortisation, Wartung, Vielfalt zweifelhaft |
| **Konsequenz** | Kein Aufbau 100–325-Komponenten-Bibliothek/R&D-Team zum Marktstart; individuelle Gestaltung + technische Funktionen |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p431--komponenten-bibliothek-zurückgestellt) |
| **Ersetzt** | P4.3-Konzept große wiederverwendbare Designbibliothek mit Quoten/Team |

---

## DEC-P4-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | Akquise-Vorschau und Bestelllogik (P4.7.1) |
| **Grund** | Missbrauch, unbezahlte Iterationen, Akquisekosten je Kunde |
| **Konsequenz** | Verifizierung vor Generierung; nur **Bildentwürfe** Startseite vor Bestellung; Programmierung erst nach Bestellung und Prüfung des **hinterlegten Zahlungsmittels** (noch keine Website-Mietabrechnung); Gründer-Ausnahme; Budget/Reservierung serverseitig |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) |
| **Ersetzt** | [P3.1](../concept/P3-Kundenreise.md#p31--erstkontakt-vor-der-registrierung), [P3.8](../concept/P3-Kundenreise.md#p38--kostenlose-vorschau), [P3.9](../concept/P3-Kundenreise.md#p39--korrekturen-vor-bestellung); abhängige Aussagen Paketwahl/Logo/Prüffälle überprüft |

---

## DEC-P4-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | SEO/GEO Grundausstattung alle Pakete |
| **Grund** | Professioneller Mindeststandard; Missverständnis „erweitert“ in P2.2 |
| **Konsequenz** | Gleiche Grundausstattung Start; keine Ranking-Garantie; Premium-SEO **SPÄTER** |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p410--seo-und-geo-grundausstattung) |
| **Ersetzt** | Interpretation „erweitert“ = laufende Premium-SEO-Leistung |

---

## DEC-P4-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | Unabhängige QA und Vier-Augen-Freigabe |
| **Grund** | Qualität, Haftung, Kostenkontrolle |
| **Konsequenz** | PASS/MINOR/MAJOR/CRITICAL; Entwickler nie allein final; max. **2** Auto-Korrekturrunden (**Startgrenze** — unabhängig von **P7B**-Testvorschlägen in [P4B.9](../concept/P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation)); QA-Steuerung inkl. Modellauswahl **nur aus git-freigegebenen Optionen** ([P7A Audit 03](../concept/P7A-Evaluierung.md#audit-03--modellverwaltung)) |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) |
| **Ersetzt** | — |

---

## DEC-P4-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-9-001 |
| **Status** | **PLANWERT** (Budget) + **BESCHLOSSEN** (Trennung) |
| **Datum** | 2026-12-22 |
| **Titel** | Produktionsbildbudget vs. Akquisevorschau |
| **Grund** | Kostensteuerung Erstellung |
| **Konsequenz** | 1 / 2,50 / 5 € intern pro Website (ONE/BUSINESS/PRO) — kein garantiertes Kontingent; getrennt von Akquise-KI |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p49--inhalte-medien-profile) |
| **Ersetzt** | — |

---

## DEC-P4-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | „Überrasch mich“ ohne vierte Gratisvariante |
| **Grund** | Fairness, Kosten |
| **Konsequenz** | Delegierte Stilwahl paketübergreifend; drei Bildkonzepte |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p42--stilwahl-und-bildkonzepte) |
| **Ersetzt** | — |

---

## DEC-GEM-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-GEM-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | Keine Übernahme alter Gemini-Integration |
| **Grund** | Alt-CRM magicks.de |
| **Konsequenz** | Neue Plattform ohne Legacy-Gemini-Pfad |
| **Quelle** | [P0-Bestand.md](../concept/P0-Bestand.md) |
| **Ersetzt** | — |

---

## DEC-GEM-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-GEM-002 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 |
| **Titel** | Mietbeginn nur nach Live-Veröffentlichung Kundendomain |
| **Grund** | Kundenschutz bei Verzögerung/HTTPS-Fehlern |
| **Konsequenz** | Vorschau-Subdomains ohne Miete; erste Mietperiode im Voraus **erst** nach erfolgreicher Veröffentlichung; P3.10/P3.12/P4.7.1 Ziff. 6 |
| **Quelle** | [P3-Kundenreise.md](../concept/P3-Kundenreise.md#p310--bestellung-und-abrechnung), [P3.12](../concept/P3-Kundenreise.md#p312--veröffentlichung-und-übergabe) |
| **Ersetzt** | — |

---

## DEC-GEM-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-GEM-003 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-22 (Remediation) |
| **Titel** | Zahlungsmittelprüfung ≠ Website-Mietabrechnung |
| **Grund** | Missverständliche Formulierung „geprüfte Zahlung“ |
| **Konsequenz** | Vor Programmierung/Bestellung nur **Prüfung des hinterlegten Zahlungsmittels**; **keine** vorzeitige Belastung der Website-Miete |
| **Quelle** | [P3.10](../concept/P3-Kundenreise.md#p310--bestellung-und-abrechnung), [P4.7.1](../concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39), [AGENTS.md](../../AGENTS.md) |
| **Ersetzt** | Unpräzise Kurzformulierungen „geprüfte Zahlung“ |

---

## DEC-P0B-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P0B-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-23 (P0B.10) |
| **Titel** | Vereinfachte Lizenzstrategie (Variante A) |
| **Grund** | Wirtschaftlichkeit und Vermeidung unnötiger Komplexität |
| **Konsequenz** | Keine umfangreiche Lizenzmanagement-Plattform zum Start; kostenfrei geeignete Ressourcen; einfache dokumentierte Ressourcenfreigabe (Quellenliste); spätere zentral erworbene Ressourcen nach Prüfung möglich; kein Agenten-Premium-Einkauf, kein Lizenz-Upsell, keine Prüf-KI |
| **Quelle** | [GRUNDLAGEN.md](../foundation/GRUNDLAGEN.md#p0b10--lizenzen-und-einfache-lösungen) |
| **Ersetzt** | Entwurf umfangreiches zentrales Lizenzmanagement |

---

## DEC-P4-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-23 (P4.12) |
| **Titel** | Versionsverwaltung und Wiederherstellung im aktiven Abo |
| **Grund** | Betriebssicherheit, Kundenschutz bei Fehlern |
| **Konsequenz** | Version je Veröffentlichung; Historie 7/30/90 Tage (ONE/BUSINESS/PRO); vollständige Wiederherstellung inklusive ohne Kontingent; 90-Tage-Fenster nach Vertragsende ≠ aktive Historie |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) |
| **Ersetzt** | Ausblick „P4.12 nicht festgelegt“ |

---

## DEC-P4-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4-13-001 |
| **Status** | **BESCHLOSSEN** (Rahmen) + **OFFEN** (Detailrechte/Technik) |
| **Datum** | 2026-12-23 (P4.13) |
| **Titel** | Statische Ablöse und Portabilität |
| **Grund** | Vertrauen, klare Grenzen zu Plattform und Laufzeitdiensten |
| **Konsequenz** | Export planbar; Ablösepreise P2.1; HOST/HOST PLUS Vorschläge; Übergabe- und Ausschlusslisten; Domain und Kundeninhalte auch ohne Kauf |
| **Quelle** | [P4-Website-Engine.md](../concept/P4-Website-Engine.md#p413--ablöse-und-portabilität), [P2.9](../concept/P2-Pricebook.md#p29--ablöse-und-optionales-hosting) |
| **Ersetzt** | Ausblick „P4.13 danach“ ohne Verfahren |

---

## DEC-P4B-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-23 (P4B.1) |
| **Titel** | Drei Ebenen Wissensarchitektur |
| **Grund** | Kontamination und Kosten vermeiden |
| **Konsequenz** | Trennung Entwicklungsagenten / produktive MAGICKS-KI / Mandantenkontext; minimaler Kontext; Backend erzwingt Rechte und Budgets |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b1--wissensarchitektur) |
| **Ersetzt** | — |

---

## DEC-P4B-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Datum** | 2026-12-23 (P4B.2) |
| **Titel** | Modularer Skill-Katalog (15 Fachgebiete) |
| **Grund** | Skalierbare Rollen ohne Agenten-Zwang |
| **Konsequenz** | Aufgabensteuerung lädt passende Skills; eigene/externe/angepasste Skills mit Herkunft und QA; **P4B.3** vor externer Einbindung |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b2--fähigkeiten-skill-katalog) |
| **Ersetzt** | Ungeprüfte Repository-Listen als verbindliche Quellen |

---

## DEC-P4B-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — externe Skills als Prüfgrundlage möglich |
| **Datum** | 2026-12-23 (P4B.3) |
| **Geltungsbereich** | Produktive KI-Fähigkeiten, Skill-Beschaffung |
| **Grund** | Wirtschaftliche Nutzung vorhandener Arbeit; Qualität durch Prüfung statt Pflicht-Neubau |
| **Konsequenz** | Kandidaten-URLs dokumentiert; keine Auto-Installation/Updates; Lizenz/Sicherheit vor Freigabe; P7B für Wirtschaftlichkeit; P0B.10 beachten; finale Auswahl **OFFEN** |
| **Relevante Alternativen** | Vollständige Eigenentwicklung; blindes Übernehmen externer Repos — **nicht** beschlossen |
| **Abgrenzungen** | Kein Produktcode/Skill-Inhalt in diesem Repo; P4B.4 Native/Extended/Custom |
| **Offene Details** | Endgültige Skill-Auswahl; Einzellizenzfreigaben |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b3--externe-skills) |
| **Ersetzt** | — |

---

## DEC-P4B-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Reihenfolge **Native → Extended → Custom** |
| **Datum** | 2026-12-23 (P4B.4) |
| **Geltungsbereich** | Skill-Entwicklung und -Pflege |
| **Grund** | Wiederverwendung vor Komplexität |
| **Konsequenz** | Erweiterung vor Neuentwicklung; keine Agenten-Selbstmodifikation; P7B-Vergleich |
| **Relevante Alternativen** | Immer Custom; sofortiges Forken — **nicht** bevorzugt |
| **Abgrenzungen** | P4B.3 externe Quellen; P4B.11 Versionierung |
| **Offene Details** | Konkrete Zuordnung je Fähigkeit nach Tests |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b4--eigene-und-erweiterte-skills) |
| **Ersetzt** | — |

---

## DEC-P4B-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante A mit Read-only im Master Admin** |
| **Datum** | 2026-12-23 (P4B.5) |
| **Geltungsbereich** | Agenteninstruktionen, Prompts, Playbooks (Inhalt) |
| **Grund** | Owner nutzt Cursor; Bearbeitungs-UI erhöht Aufwand, Fehler und Angriffsfläche; Lesen auch mobil |
| **Konsequenz** | Versioniert in Git/Quellcode; Master Admin Lesen geschützter Inhalte + betriebliche Steuerung **ohne** Instruktionsänderung; **Auswahl/Deaktivierung** von Haupt-/Ersatzmodellen nur aus git-freigegebenen Optionen je Aufgabe ([P7.3](../concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung), Präzisierung 27.12.2026) |
| **Relevante Alternativen** | **Variante C (bearbeitbar im Master Admin) — verworfen** |
| **Abgrenzungen** | Pricebook/Geschäftsregeln weiterhin im Master Admin änderbar (P2.11); keine Secrets in öffentlicher Doku |
| **Offene Details** | Geschützte Ablage vertraulicher Produktionsinstruktionen |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration) |
| **Ersetzt** | Variante C bearbeitbare Agenteninstruktionen im Master Admin |

---

## DEC-P4B-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Playbooks mit Kontrollschritten und kreativen Freiheiten |
| **Datum** | 2026-12-23 (P4B.6) |
| **Geltungsbereich** | Alle KI-Teams |
| **Grund** | Qualität und Missbrauchsschutz bei individueller Gestaltung |
| **Konsequenz** | Skill/Instruktion/Playbook getrennt; P4.7.1 maßgeblich; Playbooks versioniert im Code |
| **Relevante Alternativen** | Freie Abläufe ohne Kontrollen — **abgelehnt** |
| **Abgrenzungen** | P4.7.1 Akquise; P4B.8 QA |
| **Offene Details** | Konkrete Playbook-Dateien je Rolle |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b6--playbooks-und-arbeitsabläufe) |
| **Ersetzt** | — |

---

## DEC-P4B-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — individuelle Art Direction, drei unterscheidbare Richtungen |
| **Datum** | 2026-12-23 (P4B.7) |
| **Geltungsbereich** | Art Director, Akquise und Erstellung |
| **Grund** | Produktversprechen Individualität ohne Stil-Bibliothek |
| **Konsequenz** | Keine abschließende Liste fester Designstile/Komponentenbibliothek; P7B für Modellmix; keine Anbieterfestlegung jetzt |
| **Relevante Alternativen** | Standard-Branchenvorlagen; eine generische Variante — **nicht** beschlossen |
| **Abgrenzungen** | P4.3.1 Bibliothek zurückgestellt; P4.7.1 Vorschau |
| **Offene Details** | Konkrete Skill-/Prompt-Kombination |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b7--art-direction-und-kreative-intelligenz) |
| **Ersetzt** | — |

---

## DEC-P4B-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — mehrstufige QA (technisch/visuell/fachlich) |
| **Datum** | 2026-12-23 (P4B.8) |
| **Geltungsbereich** | Veröffentlichungsfreigabe |
| **Grund** | P4.11 erweitern ohne Qualität bei Budgetdruck zu lockern |
| **Konsequenz** | P4.11 unverändert gültig; Vier-Augen; deterministische Checks bevorzugt |
| **Relevante Alternativen** | Nur automatische Checks; ein Agent allein — **ausgeschlossen** |
| **Abgrenzungen** | P4.11; P4B.9 Korrekturen |
| **Offene Details** | Umfang kostenpflichtiger KI-QA in P7B |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b8--qualitätssicherung-und-designkritik) |
| **Ersetzt** | — |

---

## DEC-P4B-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Korrekturschleifen mit Budget und Grenzen |
| **Datum** | 2026-12-23 (P4B.9) |
| **Geltungsbereich** | QA-Nacharbeit bis Veröffentlichung |
| **Grund** | Kostenkontrolle bei Qualität |
| **Konsequenz** | Gezielte Fixes; keine Grenzumgehung; Master-Admin-Konfiguration; Eskalation intern |
| **Relevante Alternativen** | Unbegrenzte Korrekturen — **nicht** beschlossen |
| **Abgrenzungen** | P4.11; P4B.15 Budget; P0B.7 A4 |
| **Offene Details** | Numerische Grenzen (Planwerte P7B) |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation) |
| **Ersetzt** | — |

---

## DEC-P4B-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — strukturiertes Projektgedächtnis, 8 Informationsbereiche |
| **Datum** | 2026-12-23 (P4B.10) |
| **Geltungsbereich** | Kundenprojekte, KI-Kontext |
| **Grund** | Herstellerunabhängigkeit, Kosten, Mandantentrennung |
| **Konsequenz** | Auto-Pflege; keine Vektordatenbank zum Start; kein Geheimnis im Kontext |
| **Relevante Alternativen** | Roher Chat-Verlauf; getrennte Profile-DB ohne Konzept — **nicht** beschlossen |
| **Abgrenzungen** | P0B.11 Aufbewahrung; OQ-10 Profilstruktur technisch |
| **Offene Details** | Technische Speicher-/Kontextarchitektur |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b10--kontextmanagement-und-ki-gedächtnis) |
| **Ersetzt** | — |

---

## DEC-P4B-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Git-basierte Versionierung KI-Fähigkeiten |
| **Datum** | 2026-12-23 (P4B.11) |
| **Geltungsbereich** | Skills, Instruktionen, Playbooks, Modellreferenzen |
| **Grund** | Nachvollziehbarkeit ohne Zusatzplattform |
| **Konsequenz** | Keine Auto-Updates externer Skills; sichtbar im Master Admin; P4.12 Website getrennt |
| **Relevante Alternativen** | Separate Versions-DB; Silent Updates — **abgelehnt** |
| **Abgrenzungen** | P4.12 Kundenwebsite-Versionen |
| **Offene Details** | Technische Referenzspeicherung |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten) |
| **Ersetzt** | — |

---

## DEC-P4B-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-12-001 |
| **Status** | **BESCHLOSSEN** (Konzept) + Detail **P7B** |
| **Entscheidung** | **Variante C** — MAGICKS Test Studio, eine zentrale Seite |
| **Datum** | 2026-12-23 (P4B.12) |
| **Geltungsbereich** | Master Admin, interne Tests |
| **Grund** | Customer Journey und Benchmarks vor Produktionsfestlegung |
| **Konsequenz** | Isolierter Testkontext; Monitoring; Blindbewertung; keine Auto-Produktivschaltung; kostenpflichtige Tests nur mit Budgetfreigabe |
| **Relevante Alternativen** | Verteilte Testseiten; reine Mock-KI — **nicht** Endziel |
| **Abgrenzungen** | P7B Methodik; P4B.5 keine Instruktionsbearbeitung im Studio |
| **Offene Details** | UI-Architektur; Aufbewahrung Testdaten |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b12--magicks-test-studio) |
| **Ersetzt** | — |

---

## DEC-P4B-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — datengestützte Verbesserung mit menschlicher Freigabe |
| **Datum** | 2026-12-23 (P4B.13) |
| **Geltungsbereich** | Produkt- und KI-Optimierung |
| **Grund** | Lernen ohne autonome Selbstmodifikation |
| **Konsequenz** | Vorschläge only; Änderung via Cursor/Test Studio/Freigabe; kein Kundentraining |
| **Relevante Alternativen** | Selbstoptimierende Agenten — **ausgeschlossen** |
| **Abgrenzungen** | P4B.5; P4B.12 |
| **Offene Details** | Konkrete KPIs und Intervalle |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b13--kontinuierliche-verbesserung) |
| **Ersetzt** | — |

---

## DEC-P4B-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-14-001 |
| **Status** | **BESCHLOSSEN** (funktional) + UI **OFFEN** |
| **Entscheidung** | **Variante C** — **AI Center** mit 7 Seiten |
| **Datum** | 2026-12-23 (P4B.14) |
| **Geltungsbereich** | Master Admin KI-Betrieb |
| **Grund** | Zentrale Steuerung ohne redundante Oberflächen |
| **Konsequenz** | Test Studio auf Seite 4; Read-only Instruktionen; P0B.12 Audit wiederverwenden |
| **Relevante Alternativen** | Verstreute KI-Menüs — **nicht** beschlossen |
| **Abgrenzungen** | P10 Portal; keine zweite Audit-Plattform |
| **Offene Details** | Navigation, Datenmodelle, Komponenten |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b14--ai-center-im-master-admin) |
| **Ersetzt** | — |

---

## DEC-P4B-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P4B-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — dynamische Budgets mit geschützten Reserven |
| **Datum** | 2026-12-23 (P4B.15) |
| **Geltungsbereich** | KI-Teams Erstellung und Änderung |
| **Grund** | P2/P0B.13 respektieren; Qualität nicht an Kosten scheitern lassen |
| **Konsequenz** | Sechs Kostenbereiche; keine Pricebook-Änderung; Prozentbeispiel nur P7B; keine Agenten-Erhöhung |
| **Relevante Alternativen** | Starre Einzelbudgets ohne Reserve; 20/40/70-Testwerte als Produktion — **nicht** freigegeben |
| **Abgrenzungen** | P2.3; P0B.13; P4.7.1 Akquise getrennt |
| **Offene Details** | Finale Verteilung; Ziel vs. Obergrenze Detailregel |
| **Quelle** | [P4B-Skills.md](../concept/P4B-Skills.md#p4b15--kostensteuerung-der-ki-teams) |
| **Ersetzt** | — |

---

## DEC-P5-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Leistungskatalog mit intelligenter Einzelfallklassifizierung |
| **Datum** | 2026-12-24 (P5.1) |
| **Geltungsbereich** | Laufende Kundenänderungen nach Live-Gang |
| **Grund** | Kunden sollen vor Bestätigung Kategorie, Verbrauch und Restkontingent sehen; P2.4 sinnvoll zuordnen ohne starre Keyword-Listen |
| **Konsequenz** | MIA transparent; Pricebook steuert kommerzielle Grenzen; Klassifizierungslogik nur über Cursor/P4B.5; MAGICKS-Fehler kostenfrei; interne Tokenkosten intern |
| **Relevante Alternativen** | Starre Keyword-Listen ohne Einzelfall — **nicht** beschlossen |
| **Abgrenzungen** | P2.4 Kontingente; P4B.5; Post-Order P5.6; Paketkapazitäten separat |
| **Offene Details** | Feintuning Orientierungsbeispiele; P7B-Wirtschaftlichkeit |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p51--klassifizierung-von-änderungen) |
| **Ersetzt** | — |

## DEC-P5-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Fair Use mit transparenten, konfigurierbaren Grenzen |
| **Datum** | 2026-12-24 (P5.2) |
| **Geltungsbereich** | Einfache Änderungen je Paket |
| **Grund** | Großzügige Pflege ohne ökonomischen oder missbräuchlichen Blindflug |
| **Konsequenz** | Häufigkeit/Massen/Wiederholungen berücksichtigen; vor teurer KI begrenzen oder Zusatzleistung; technische Felder bevorzugen; QA verbindlich; interne Kostengrenzen keine stillschweigende Vertragsänderung |
| **Relevante Alternativen** | Unbegrenzte einfache Änderungen — **nicht** beschlossen |
| **Abgrenzungen** | P5.1; P4.11/P4B.8; P2.4 Fair-Use-Zeile |
| **Offene Details** | Konkrete Grenzwerte (P7B) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p52--fair-use-und-kostengünstige-bearbeitung) |
| **Ersetzt** | — |

## DEC-P5-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — Sammelaufträge sinnvoll bündeln |
| **Datum** | 2026-12-24 (P5.3) |
| **Geltungsbereich** | Mehrteilige Kundenanfragen |
| **Grund** | Nutzerfreundlichkeit und faire Kontingentzuordnung |
| **Konsequenz** | Transparente Aufteilung; gemeinsame Ausführung/QA; keine Mehrfachbelastung durch Teilschritte; Aufteilungsmissbrauch erkennen |
| **Relevante Alternativen** | Jede Mikroaufgabe einzeln belasten — **nicht** bevorzugt |
| **Abgrenzungen** | P5.1; P5.14 Reservierung |
| **Offene Details** | Keine weiteren offenen Details zum Beschlussstand |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p53--sammelaufträge) |
| **Ersetzt** | — |

## DEC-P5-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante A** — monatliche Inklusivkontingente verfallen periodenweise |
| **Datum** | 2026-12-24 (P5.4) |
| **Geltungsbereich** | Standard-/umfangreiche Monatskontingente P2.4 |
| **Grund** | Planbare Ökonomie; kein unbegrenztes Ansparen von Inklusivleistungen |
| **Konsequenz** | Fair Use nicht ansparbar; gekaufte Pakete eigene Gültigkeit; Reservierungen auftragsgebunden; Bestandsverträge geschützt |
| **Relevante Alternativen** | Unbegrenztes Übertragen von Inklusivkontingenten — **nicht** beschlossen |
| **Abgrenzungen** | P5.5 gekaufte Pakete; P5.14 |
| **Offene Details** | Keine weiteren offenen Details zum Beschlussstand |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p54--verfall-monatlicher-kontingente) |
| **Ersetzt** | — |

## DEC-P5-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Nachbuchung mit Wahl, ohne Auto-Kauf |
| **Datum** | 2026-12-24 (P5.5) |
| **Geltungsbereich** | Erschöpfte Monatskontingente |
| **Grund** | Kundenseitige Kontrolle und transparente Optionen |
| **Konsequenz** | Warten / Nachkauf / Tarifhinweis; Inklusiv zuerst; P2.5-Planpreise 4,90 € und 9,90 €; 12 Monate Gültigkeit Planwert; Rabattcodes |
| **Relevante Alternativen** | Automatische Nachbuchung oder Auto-Hochstufung — **ausgeschlossen** |
| **Abgrenzungen** | P2.5; P5.4 Verfall; P5.20 Vertragsende |
| **Offene Details** | Restguthaben bei Vertragsende (OQ-23) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p55--nachbuchungen) |
| **Ersetzt** | — |

## DEC-P5-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — gebündelte Korrekturphase bis Erstveröffentlichung |
| **Datum** | 2026-12-24 (P5.6) |
| **Geltungsbereich** | Zeitraum nach Bestellung bis Erstveröffentlichung |
| **Grund** | Erwartungsmanagement Entwurf vs. Live; Monatskontingent nicht vorzeitig belasten |
| **Konsequenz** | Plan 1/2/3 Runden je Paket; 14 Tage Rückmeldefrist Planwert; Abweichung/MAGICKS-Fehler kostenfrei; Designwechsel Zusatzleistung; kein Monatskontingent-Abzug |
| **Relevante Alternativen** | Unbegrenzte Post-Order-Korrekturen auf Monatskontingent — **nicht** beschlossen |
| **Abgrenzungen** | P4.7.1 Akquise; P4B.9; laufende P5.1 nach Live |
| **Offene Details** | Finale Rundenzahlen (P7B) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p56--korrekturen-nach-bestellung-bis-erstveröffentlichung) |
| **Ersetzt** | — |

## DEC-P5-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — keine Erstveröffentlichung ohne Autorisierung |
| **Datum** | 2026-12-24 (P5.7) |
| **Geltungsbereich** | Fertigstellung vor Erstveröffentlichung |
| **Grund** | Recht, Vertrag und Qualität; Schweigen ersetzt keine Zustimmung |
| **Konsequenz** | Manuelle Freigabe oder optionale Vorabautorisierung nach Prüfung; Eskalationskalender Planwert; Ruhen ohne Miete/KI; Tag 90 nur Aufbewahrungsprüfung, keine pauschale Löschung |
| **Relevante Alternativen** | Stillschweigende Veröffentlichung per Admin-Schalter — **ausgeschlossen** |
| **Abgrenzungen** | P5.19 bezahlte Pause; P5.20 Kündigung; DEC-GEM-002 |
| **Offene Details** | Finale Fristen/Kanäle (P7B/Recht) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung) |
| **Ersetzt** | — |

## DEC-P5-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — 0 € Einrichtung zum Marktstart |
| **Datum** | 2026-12-24 (P5.8) |
| **Geltungsbereich** | Erstauftrag Neukunden |
| **Grund** | Conversion und Wettbewerb; kontrolliertes Abbruchrisiko bei MAGICKS |
| **Konsequenz** | Pricebook einstellbar; DEC-GEM-002/003; Missbrauchsschutz P4.7.1; Abbruchkosten separat auswerten |
| **Relevante Alternativen** | Pflicht-Einrichtungsgebühr für alle — **nicht** zum Marktstart |
| **Abgrenzungen** | P4.7.1; P3 Bestellung |
| **Offene Details** | Detailregeln Abbruchkosten |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p58--einrichtungsgebühr-und-abbruchkosten) |
| **Ersetzt** | — |

## DEC-P5-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — drei Veröffentlichungsmodi mit verbindlichen Grenzen |
| **Datum** | 2026-12-24 (P5.9) |
| **Geltungsbereich** | Laufende Änderungen nach Live-Gang |
| **Grund** | Kundenwahl zwischen Kontrolle und Komfort ohne Sicherheits-/Compliance-Lücken |
| **Konsequenz** | Volle Kontrolle=manuell; Standard=einfach auto; Maximal=nur freigegebene Fälle; Preise Standard manuell, Maximal nur bei expliziter Risikofreigabe; Recht/Integration immer Freigabe; kostenpflichtig immer Auftragsbestätigung; Auftrag ≠ Veröffentlichungsfreigabe |
| **Relevante Alternativen** | Pauschale Auto-Veröffentlichung aller Änderungstypen — **nicht** beschlossen |
| **Abgrenzungen** | P4.11/P4B.8 QA; P4.12 Versionen; P12B Rechtstexte |
| **Offene Details** | Konkrete Risikokonfiguration Preise im Maximalmodus (Master Admin) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen) |
| **Ersetzt** | — |

## DEC-P5-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — terminierte Änderungen ab Marktstart |
| **Datum** | 2026-12-24 (P5.10) |
| **Geltungsbereich** | Alle Pakete |
| **Grund** | Marketing-/Saisonuse-Cases ohne manuelle Wiederholung |
| **Konsequenz** | Wunschtermin/Enddatum; Plan 3/10/30 parallele Termine; Kontingentlogik [P5.14](../concept/P5-Aenderungen.md#p514--reservierung-und-verbrauch). Ausführung: Möglichst ohne erneuten kostenpflichtigen KI-Aufruf ausführen. Keine Garantie vollständig kostenfreier technischer Ausführung. Der vereinbarte automatische Ablauf verursacht keinen zusätzlichen Kundenkontingentverbrauch. |
| **Relevante Alternativen** | Nur Sofortänderungen — **nicht** beschlossen |
| **Abgrenzungen** | P2.8 Saisonpause; P5.11 Selbstpflege |
| **Offene Details** | Wiederkehrende Kampagnen → SPÄTER |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p510--terminierte-änderungen) |
| **Ersetzt** | — |

## DEC-P5-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — strukturierte Selbstverwaltung „Meine Inhalte“ |
| **Datum** | 2026-12-24 (P5.11) |
| **Geltungsbereich** | Portalpflege ohne KI-Auftrag |
| **Grund** | Kostengünstige Stammdatenpflege; MIA für komplexe Fälle |
| **Konsequenz** | Definierte Felder ohne Layout/Code; ohne Kontingent innerhalb Grenzen; QA/Rechte weiterhin |
| **Relevante Alternativen** | Alles nur über KI-Aufträge — **nicht** beschlossen |
| **Abgrenzungen** | P5.1 Klassifizierung; P5.9 Veröffentlichung |
| **Offene Details** | Paketspezifische Grenzen (P7B Feintuning) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p511--meine-inhalte-selbstverwaltung) |
| **Ersetzt** | — |

## DEC-P5-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — kostenpflichtiges Redesign mit Treuerabatt |
| **Datum** | 2026-12-24 (P5.12) |
| **Geltungsbereich** | Grundlegendes Redesign laufender Website |
| **Grund** | Umsatz für großen Aufwand; Treue belohnen ohne Mietpreise zu vermischen |
| **Konsequenz** | Listen-Planpreise 99/149/199 € netto; Treuestaffel Planwert; alte Website bis Freigabe online; drei Richtungen + QA |
| **Relevante Alternativen** | Redesign in Monatskontingent — **ausgeschlossen** |
| **Abgrenzungen** | P4B.7 Art Direction; P4.12 Versionen; P2.1 Mietpreise unverändert |
| **Offene Details** | Wirtschaftlichkeit P7B |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p512--redesign-mit-treuevorteilen) |
| **Ersetzt** | Historische Redesign-Preisvorschläge P2.5: **29,90 €** (ONE) / **49,90 €** (BUSINESS) / **89,90 €** (PRO) netto einmalig |

## DEC-P5-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Änderungsverlauf und Rücknahme im Portal |
| **Datum** | 2026-12-24 (P5.13) |
| **Geltungsbereich** | Kundenhistorie und Korrekturen |
| **Grund** | Transparenz und faire Kontingentlogik bei Geschmackswechsel vs. Fehler |
| **Konsequenz** | Vorschau/Warnung; Fair-Use-Rücknahme kostenlos; MAGICKS-Fehler/irrtümliche Abzüge zurück; kein Kontingentrückgabe bei berechtigtem Verbrauch + Meinung |
| **Relevante Alternativen** | Stille Rollbacks ohne Historie — **nicht** beschlossen |
| **Abgrenzungen** | P4.12; P2.2 Versionshistorie |
| **Offene Details** | Grenze technische Rücknahme vs. selektive Neuarbeit (OQ-17) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p513--änderungsverlauf-und-rücknahme) |
| **Ersetzt** | — |

## DEC-P5-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Reservierung bei bestätigtem Auftrag |
| **Datum** | 2026-12-24 (P5.14) |
| **Geltungsbereich** | Kontingentbuchhaltung |
| **Grund** | Keine Doppelbuchung; Planbarkeit für Kunde |
| **Konsequenz** | Portal zeigt reserviert; Periodenwechsel behält Reservierung; Trennung KI-Intern vs. Kundenkontingent vs. Zahlung |
| **Relevante Alternativen** | Nur nachträgliche Verbuchung ohne Reservierung — **nicht** bevorzugt |
| **Abgrenzungen** | P0B.13; P2.3; P5.4/5.5 |
| **Offene Details** | Rundung und Fristablauf freigegebener Reservierungen |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p514--reservierung-und-verbrauch) |
| **Ersetzt** | — |

## DEC-P5-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Priorisierung nach Dringlichkeit und Paket |
| **Datum** | 2026-12-24 (P5.15) |
| **Geltungsbereich** | Auftragswarteschlangen |
| **Grund** | Sicherheit und zahlende Pakete fair bedienen |
| **Konsequenz** | Sicherheit/Ausfall sofort; PRO>BUSINESS>ONE regulär; Status im Portal; keine Zeitgarantien zum Start |
| **Relevante Alternativen** | Strikt FIFO ohne Sicherheitsausnahme — **nicht** beschlossen |
| **Abgrenzungen** | P5.16 Parallelität |
| **Offene Details** | Prognosen P7B |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p515--priorisierung) |
| **Ersetzt** | — |

## DEC-P5-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — parallele Aufträge mit Konfliktprüfung |
| **Datum** | 2026-12-24 (P5.16) |
| **Geltungsbereich** | Mehrere offene Aufträge |
| **Grund** | Durchsatz ohne stille Datenkonflikte |
| **Konsequenz** | Vor Publish Versionscheck; Widerspruch → Rückfrage; keine Doppelbelastung; P4.12/P4B.10 |
| **Relevante Alternativen** | Strikte Serialisierung aller Aufträge — **nicht** nötig |
| **Abgrenzungen** | P4.12; P4B.10; P5.14 |
| **Offene Details** | Keine weiteren offenen Details zum Beschlussstand |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p516--gleichzeitige-aufträge) |
| **Ersetzt** | — |

## DEC-P5-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — Eingangskanäle MIA, Formular, Selbst, E-Mail |
| **Datum** | 2026-12-24 (P5.17) |
| **Geltungsbereich** | Änderungsaufträge |
| **Grund** | Erreichbarkeit; eine zentrale Auftragslogik |
| **Konsequenz** | E-Mail nur nach Authentifizierung verbindlich; Dublettenprüfung; Kanäle steuerbar |
| **Relevante Alternativen** | Nur E-Mail als Kanal — **nicht** beschlossen |
| **Abgrenzungen** | P5.11; P5.14 |
| **Offene Details** | WhatsApp/Sprache → SPÄTER |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p517--eingangskanäle) |
| **Ersetzt** | — |

## DEC-P5-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Reklamationsablauf „Problem melden“ |
| **Datum** | 2026-12-24 (P5.18) |
| **Geltungsbereich** | Abgeschlossene Aufträge |
| **Grund** | Fehler vs. Meinungsänderung fair trennen |
| **Konsequenz** | Keine Belastung während Prüfung; MAGICKS-Fehler/Abweichung kostenlos; nur unberechtigte Abzüge zurück; keine allgemeine Menschprüfung auf Abruf |
| **Relevante Alternativen** | Automatische Rückerstattung jedes Verbrauchs bei Reklamation — **nicht** beschlossen |
| **Abgrenzungen** | P4B.13; P5.1 |
| **Offene Details** | Keine weiteren offenen Details zum Beschlussstand |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p518--reklamationen) |
| **Ersetzt** | — |

## DEC-P5-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Vertragspause ohne KI-Produktion |
| **Datum** | 2026-12-24 (P5.19) |
| **Geltungsbereich** | Bezahlte Pause |
| **Grund** | Kundenwunsch ruhen ohne Kündigung; Kostenkontrolle |
| **Konsequenz** | Kein KI/Veröffentlichung/Neukontingent; Entwürfe speicherbar; P2.8 erhalten; Termine nicht auto-nachholen |
| **Relevante Alternativen** | Voller Betrieb während Pause — **nicht** beschlossen |
| **Abgrenzungen** | P2.8; P5.7 Ruhen vor Erstveröffentlichung |
| **Offene Details** | Feintuning Portalfunktionen Pause (P10) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p519--vertragspause) |
| **Ersetzt** | — |

## DEC-P5-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P5-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Kündigung: Laufzeit vs. Vertragsende |
| **Datum** | 2026-12-24 (P5.20) |
| **Geltungsbereich** | Aboende und Restlaufzeit |
| **Grund** | Vertragstreue bis Periodenende; klare Grenzen danach |
| **Konsequenz** | Bis Ende online + Änderungen; danach offline/lesend/Export; keine Aufträge mit Fertigstellung nach Ende; Ablöse P4.13 bis 90 Tage; kein Auto-Verlängern durch Änderungsauftrag |
| **Relevante Alternativen** | Sofortige Abschaltung bei Kündigung — **nicht** beschlossen |
| **Abgrenzungen** | P1.7; P4.13; P5.7 Ruhen; P5.19 Pause |
| **Offene Details** | Restkontingente/Reservierungen über Ende; Zugriff/Löschung (OQ-23/OQ-14) |
| **Quelle** | [P5-Aenderungen.md](../concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende) |
| **Ersetzt** | — |

## DEC-P6-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — vier feste Rollen mit verbindlichen Content-Fähigkeiten; Backend-Koordination ohne KI-Projektmanager |
| **Datum** | 2026-12-26 (P6.1) |
| **Geltungsbereich** | Produktive KI-Teams und Rollenmodell |
| **Grund** | Klare Verantwortlichkeiten (MIA, Art Director, Website Developer, unabhängige QA); Content-Leistungen müssen abgedeckt sein, ohne unnötige Dauerprozesse oder Zusatzanbieter |
| **Konsequenz** | Vier Rollen verbindlich; Content-Fähigkeiten vorsehen; bedarfsgerechte Aktivierung; Backend steuert Playbooks, Aufgaben, Rechte, Budget, Übergaben, Status, Fehler und Freigaben; keine fünfte Pflichtrolle zum Start; Cursor-Entwicklungsagenten strikt von produktiven Rollen getrennt |
| **Relevante Alternativen** | Eigener KI-Projektmanager zum Start — **nicht** beschlossen |
| **Abgrenzungen** | P4B.1 Wissensarchitektur; P6.7 Content Brief; fünfte Rolle Content Specialist **OFFEN** bis P7B |
| **Offene Details** | Ob Content Specialist nötig oder Art Director/Developer übernehmen — Vergleich Qualität, Lokalisierung, SEO/GEO, Token, Kosten, Zeit, Nacharbeit in P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p61--organisation) |
| **Ersetzt** | — |

## DEC-P6-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — MIA als einheitliche zentrale Ansprechpartnerin |
| **Datum** | 2026-12-26 (P6.2) |
| **Geltungsbereich** | Alle unterstützten Sprachen, Phasen und Kundenkanäle |
| **Grund** | Wiedererkennbare Begleitung von Akquise bis Kündigung; Transparenz über beteiligte Rollen; Schutz vor eigenmächtigen Kommerz- und Vertragsentscheidungen |
| **Konsequenz** | MIA begleitet Vertrieb, Briefing, Onboarding, Projektbetreuung, Änderungen, Support, Status, Reklamationen, Pause, Tarifwechsel und Kündigung; erklärt Angebote und koordiniert Kundenaktionen innerhalb der Befugnisse; minimaler Datenzugriff und Skills je Aufgabe; keine eigenmächtigen Preis-, Rabatt-, Vertrags- oder Budgetänderungen; Kunden sehen Rollen und Schritte gemäß ARCH-28; Formular und E-Mail gleichwertig |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | ARCH-28 Rollentransparenz; P6.14 Berechtigungen; P6.5 Vertrieb |
| **Offene Details** | Feintuning kanalübergreifender Ton und Übergaben |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin) |
| **Ersetzt** | — |

## DEC-P6-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — definierter Kommunikations- und Transparenzstil für MIA |
| **Datum** | 2026-12-26 (P6.3) |
| **Geltungsbereich** | MIA-Sprache und Auftreten |
| **Grund** | Vertrauen durch Klarheit, Empathie und ehrliche KI-Kennzeichnung ohne erfundene Zusagen |
| **Konsequenz** | Modern, professionell, freundlich, selbstbewusst, empathisch; kurze Antworten, gezielte Rückfragen, dezenter Humor, sparsame Emojis; Du soweit angemessen, gewünschte Sie-Form übernehmen; keine erfundenen Versprechen oder Bearbeitungszeiten; bei Beschwerden ruhig und lösungsorientiert; **Vorschlag (nicht beschlossen):** Langform „MAGICKS Intelligent Assistant“ |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.4 Visuelle Identität; mehrsprachige Anpassung |
| **Offene Details** | Konkrete Lokalisierung je Markt/Sprache |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p63--persönlichkeit) |
| **Ersetzt** | — |

## DEC-P6-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — eigenständige animierte MIA-Bildmarke ohne Echtzeit-3D |
| **Datum** | 2026-12-26 (P6.4) |
| **Geltungsbereich** | Homepage, Portal und MIA-Zustandsdarstellung |
| **Grund** | Wiedererkennung an MAGICKS-Play-Identität bei kontrollierten Kosten und Barrierearmut |
| **Konsequenz** | Abstrakte orangefarbene Animation einheitlich mobil/desktop; Zustände bereit, Begrüßung, Verarbeitung, Antwort, Erfolg, Rückfrage, Fehler; wiederverwendbare Animationen ohne laufende KI-Generierung; reduzierte Bewegung; keine Echtzeit-3D-Infrastruktur zum Start; **Konzeptcheckpoint:** keine Asset-Erstellung in diesem Dokumentationsstand — **ohne** Ausschluss finaler Assets zum Marktstart; drei Designentwürfe **SPÄTER** vorgesehen |
| **Relevante Alternativen** | Aufwendige Echtzeit-3D-Infrastruktur zum Start — **nicht** beschlossen |
| **Abgrenzungen** | P6.3 Persönlichkeit; P10 Portal; **Sprachnachricht+Transkript** Marktstart; **gesprochene Antwort/Live-Sprache SPÄTER** ([P7A Audit 04](../concept/P7A-Evaluierung.md#audit-04--mia-sprachfunktionen)) ≠ mehrsprachige Texte (P0B.2) |
| **Offene Details** | Drei Designentwürfe; finale Asset-Produktion |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p64--visuelle-identität) |
| **Ersetzt** | — |

## DEC-P6-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — bedarfsorientierter Vertrieb ohne Drucktaktiken |
| **Datum** | 2026-12-26 (P6.5) |
| **Geltungsbereich** | Beratung, Paketwahl und Zusatzleistungen |
| **Grund** | Passende Lösung statt Umsatzmaximierung; Schutz bei Beschwerden und Kündigung |
| **Konsequenz** | Passendes Paket empfehlen, auch günstigeres; Zusätze nur mit erkennbarem Mehrwert; keine Doppelverkäufe, künstliche Verknappung, erfundenen Angebote, aggressive Verkauf bei Beschwerden oder Kündigungshürden; nur gültiges Pricebook und autorisierte Rabatte; Master Admin steuert Kampagnen, Zeiträume, Zusatzempfehlungen, Aktionen, Upselling, Häufigkeit und Marktbezug; geschützte Instruktionen P4B.5 |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P2 Pricebook; P4B.5; P6.2 MIA-Befugnisse |
| **Offene Details** | Konkrete Kampagnenkonfiguration im Betrieb |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p65--bedarfsorientierter-vertrieb) |
| **Ersetzt** | — |

## DEC-P6-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Art Director mit Creative Brief und drei Richtungen |
| **Datum** | 2026-12-26 (P6.6) |
| **Geltungsbereich** | Kreative Leitung und Gestaltungsgrundlage |
| **Grund** | Individuelle Qualität mit kontrollierten Freiheiten; verbindliche Basis für Developer und QA |
| **Konsequenz** | Recherche zu Branche, Markt, Wettbewerb, Zielgruppe, Material und Wirkung; drei eigenständige Richtungen mit Bildgenerierungsanweisungen P4.7.1/P4B.7; pro Richtung Creative Brief (Leitidee, Farben, Typografie, Hierarchie, Komposition, Bildsprache, Medien, Desktop/Mobile, Animation, Interaktion, Besonderheiten, Vermeidungen, Umsetzungsvorgaben); gewählter Brief und Bilder verbindlich; bei erheblichen Abweichungen erneute Beteiligung; keine permanente Begleitung, Programmierung oder eigenständige Veröffentlichung |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4B.7; P4.7.1; P6.8 Developer |
| **Offene Details** | Skill-/Modellkombination in P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p66--art-director-und-creative-brief) |
| **Ersetzt** | — |

## DEC-P6-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Content-Fähigkeiten mit verbindlichem Content Brief |
| **Datum** | 2026-12-26 (P6.7) |
| **Geltungsbereich** | Texte, Lokalisierung und SEO/GEO-Basis |
| **Grund** | Vollständige, ehrliche Inhalte ohne erfundene Fakten; SEO/GEO und Sprachqualität |
| **Konsequenz** | MIA erhebt Unternehmensinfos; bestehende Texte optimieren, fehlende Inhalte entwickeln; Content Brief mit bestätigten Fakten, Identität, Besonderheiten, Zielgruppe, Leistungen, Tonalität, Suchbegriffen, regionalem Bezug, Handlungszielen, ausgeschlossenen Aussagen und Übersetzungsregeln; keine erfundenen Referenzen, Bewertungen, Zertifikate, Erfahrungsjahre oder Leistungsversprechen |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.1 Rollenrahmen (eigene Content-Rolle **OFFEN**); P6.17 Recherche; P4B.10 Gedächtnis |
| **Offene Details** | Organisatorische Zuordnung Content Specialist vs. Rollenkombination — P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p67--content-fähigkeiten-und-content-brief) |
| **Ersetzt** | — |

## DEC-P6-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Website Developer mit Technical Brief und Standardfunktionen |
| **Datum** | 2026-12-26 (P6.8) |
| **Geltungsbereich** | Technische Umsetzung neuer und geänderter Websites |
| **Grund** | Individuelles Design innerhalb freigegebener Technik und Paketgrenzen bei nachvollziehbarer Wartbarkeit |
| **Konsequenz** | Responsive Umsetzung nach Briefs, Kundenauswahl und Budget; standardisierte Projektstruktur für Formulare, Sicherheit, Medien, SEO/GEO, Mehrsprachigkeit, Pflege, Versionen und Deployment; Gestaltungsfreiheit im gewählten Entwurf; keine Pflicht-Komponentenbibliothek P4.3.1; Technical Brief möglichst automatisch aus Umsetzung; Dokumentation von Struktur, Abhängigkeiten, Bibliotheken, Feldern, Interaktionen, Formularen, Integrationen und Wartung; keine eigene Live-Freigabe |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4.3.1; P4B.9; P6.9 QA; Stack **OFFEN** |
| **Offene Details** | Technologie-Stack; Automatisierungsgrad Technical Brief |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p68--website-developer-und-technical-brief) |
| **Ersetzt** | — |

## DEC-P6-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — unabhängige QA mit PASS/MINOR/MAJOR/CRITICAL |
| **Datum** | 2026-12-26 (P6.9) |
| **Geltungsbereich** | Qualitätssicherung vor Kundenpräsentation und Veröffentlichung |
| **Grund** | Unabhängige Gegenprüfung statt Entwickler-Selbstfreigabe; Schutz vor Budget- und Veröffentlichungsumgehung |
| **Konsequenz** | Eigener Prüfkontext mit Anforderungen, Entscheidungen, Briefs, Bildern und Ergebnis; Erstbewertung unabhängig vom Developer; technische Selbstprüfung plus unabhängige Gegenprüfung P4.11/P4B.8–9; automatisierte Tests zuerst, bei Bedarf visuelle/fachliche KI-Prüfung; PASS → Kundenpräsentation, MINOR korrigieren, MAJOR nacharbeiten, CRITICAL sperren; QA blockiert und fordert Nacharbeit, ändert nicht selbst, erhöht kein Budget, veröffentlicht nicht; Backend entscheidet inkl. Kundenfreigabe |
| **Relevante Alternativen** | Entwickler allein veröffentlicht; nur automatische Checks ohne unabhängige QA — **ausgeschlossen** |
| **Abgrenzungen** | P4.11; P4B.8–9; Modellvergleich P7B, kein zweiter Anbieter vorgeschrieben |
| **Offene Details** | Umfang kostenpflichtiger KI-QA in P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p69--unabhängige-qa) |
| **Ersetzt** | — |

## DEC-P6-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — strukturierte auftragsbezogene Übergaben über Backend |
| **Datum** | 2026-12-26 (P6.10) |
| **Geltungsbereich** | Kommunikation zwischen Rollen und Kunde |
| **Grund** | Nachvollziehbarkeit ohne offene Agentengespräche auf Projektkosten; Audit ohne Geheimnisleaks |
| **Konsequenz** | Backend vermittelt Übergaben: MIA Briefing, Art Director kreative Vorgaben, Content abgestimmte Inhalte, Developer Umsetzung/Referenzen, QA Fehler/Ergebnis; Status und nächste Kundenaktion an MIA; kontrollierte Rückfragen; einheitlich Auftrag, Projekt, Status, Änderungen, Ergebnis/Referenzen, offene Fragen, Probleme, Folgeschritt; Backend erfasst Kosten, Laufzeiten, Berechtigungen, Versionen; AI Center chronologisch mit Schritten; Master Admins sehen Anweisungen, Übergaben, Gründe, Fehler, Empfänger, Modell, Skills, Versionen, Token, Kosten, Dauer; vorhandenes Audit, keine zweite Plattform; keine Geheimnisse, unnötigen Rohdaten oder Modellgedanken protokollieren |
| **Relevante Alternativen** | Offene Agentengespräche ohne Backend-Kontrolle — **nicht** beschlossen |
| **Abgrenzungen** | P4B.14 AI Center; Aufbewahrung P0B.11 |
| **Offene Details** | Feintuning Sichtbarkeit je Rolle |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p610--strukturierte-übergaben) |
| **Ersetzt** | — |

## DEC-P6-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — Parallelität nur bei Unabhängigkeit |
| **Datum** | 2026-12-26 (P6.11) |
| **Geltungsbereich** | Auftragsausführung und Ressourcen |
| **Grund** | Durchsatz ohne Race Conditions, Budgetüberschreitung oder verfrühte Produktion |
| **Konsequenz** | Nur unabhängige Aufgaben parallel; Abhängigkeiten aus Playbooks; Budget vorab parallelitätssicher reservieren; Priorisierung P5.15; kein Website-Bau vor Kundenauswahl, Bestellung und Zahlungsmittelprüfung; keine Veröffentlichung vor QA und Freigaben; Master Admin steuert Parallelität global, je Projekt, Anbieter, Modell, Bildgenerierung und Auslastung; laufende Aufgaben im AI Center; kein zusätzlicher Koordinator |
| **Relevante Alternativen** | Zusätzlicher KI-Koordinator — **nicht** beschlossen |
| **Abgrenzungen** | P4.7.1; P5.15; P6.12 |
| **Offene Details** | Konkrete Parallelitätsgrenzen je Anbieter |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p611--parallelität) |
| **Ersetzt** | — |

## DEC-P6-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C (schlank)** — Wiederaufnahme vom letzten gültigen Stand |
| **Datum** | 2026-12-26 (P6.12) |
| **Geltungsbereich** | Fehler, Ausfälle und Fortsetzung von Aufträgen |
| **Grund** | Keine Doppelarbeit, Doppelabrechnung oder Doppelveröffentlichung bei Anbieter- und Systemfehlern |
| **Konsequenz** | Ab letztem gültigen Stand fortsetzen; Wartezeiten/Versuchslimits; nur freigegebene Ersatzmodelle; **unklarer Status: Sperre, Reservierung bleibt, keine fingierte Ausgabe, kein Folgeversuch**; **Audit 02** (deaktiviert bis Aktivierung): ein interner Gateway-Ersatz nur mit Zusatzdeckung, geschützte Reserven, Vollprüfung, eigener Nachweis, Ist-Kosten beider Versuche, max. ein Ergebnis, kein Doppelverbrauch, keine Ketten, Störungshäufung stoppt — [P7A](../concept/P7A-Evaluierung.md#audit-02--kontrollierte-interne-ki-ersatzversuche); 0,25 €/1 Versuch **P7B**; externe Wirkungen ausgeschlossen; Budgetende/QA P4B.9; AI Center; Sperren nach Neustart |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4B.9; P6.15 Not-Aus; P6.13 Eskalation |
| **Offene Details** | Numerische Versuchslimits (P7B/ Betrieb) |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme) |
| **Ersetzt** | — |

## DEC-P6-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Handlungsbedarf über gefilterte Eskalation, nicht Abruf-Menschprüfung |
| **Datum** | 2026-12-26 (P6.13) |
| **Geltungsbereich** | Menschliche Eingriffe bei blockierten oder kritischen Aufträgen |
| **Grund** | Gezielte Admin-Entscheidungen ohne allgemeine Mensch-on-Demand-Schleuse |
| **Konsequenz** | Eskalationen in bestehender Auftragsverwaltung; fehlende Infos über MIA; begrenzte Standardfehlerbehebung; Stillstand, kritische Sicherheit, unklare Rechtsfragen, strittige Reklamationen, Sonderentwicklung oder gefährdetes Budget stoppen/eskalieren; Projekt, Auftrag, Problem, Versuche, Kosten, Restbudget, Dringlichkeit und Empfehlungen sichtbar; mobil fortsetzen, Versuch genehmigen, Informationen einholen, Einzelanweisung, zulässige Budgetänderung A4, übernehmen, abbrechen, wiederherstellen; keine Änderung globaler Regeln; Prioritäten kritisch/sofort bis niedrig im AI Center; Kanäle und Intervalle konfigurierbar |
| **Relevante Alternativen** | Allgemein frei anforderbare menschliche Prüfung — **nicht** beschlossen |
| **Abgrenzungen** | P5.18 Reklamation; P0B.7 A4; P6.14 |
| **Offene Details** | Konkrete Benachrichtigungskanäle |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p613--handlungsbedarf) |
| **Ersetzt** | — |

## DEC-P6-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Berechtigungsmatrix Rolle × Aktion (A0–A4) |
| **Datum** | 2026-12-26 (P6.14) |
| **Geltungsbereich** | Alle KI-Rollen und Backend-Grenzen |
| **Grund** | Nachvollziehbare, durchsetzbare Befugnisse ohne Selbsterweiterung |
| **Konsequenz** | P0B.7: A0 lesen, A1 empfehlen, A2 vorbereiten, A3 ausführen innerhalb Vorgaben, A4 menschliche Freigabe (Pflicht, keine Vollmacht); Rollenzuordnung wie Konzept (MIA, Art Director, Content, Developer, QA); außerplanmäßige Budgeterhöhung nur A4; keine eigenmächtige Erweiterung von Rollen, Regeln, Budgets, Preisen, Skills oder Produktionszugriffen; keine fremden Mandantendaten oder Freigabeumgehung; Backend setzt durch; Matrix und Grenzen im AI Center lesbar; Master Admin darf einschränken und innerhalb ursprünglich freigegebener Grenzen reaktivieren, nicht über Quellcode-Vorgaben hinaus; Eingriffe protokollieren |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P0B.7; P4B.5; P6.19.1 Skills |
| **Offene Details** | Feintuning Einzelaktionen in Matrix-Darstellung |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p614--berechtigungsmatrix) |
| **Ersetzt** | — |

## DEC-P6-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Not-Aus und kontrollierter Wiederanlauf |
| **Datum** | 2026-12-26 (P6.15) |
| **Geltungsbereich** | KI-Betrieb, Akquise und kritische Eingriffe |
| **Grund** | Schneller Stopp bei Risiko bei Erhalt sicherer Kernfunktionen |
| **Konsequenz** | Abschaltung global oder nach Anbieter, Modell, Rolle, Skill, Funktion, Projekt und Geschäftsbereich; kostenlose Akquise unabhängig vom Bestand stoppbar; globale Sperre stoppt KI inkl. MIA und Generierung; statische Seiten, Formulare, Portale, Verträge, Abrechnung, Support und sichere Selbstpflege bleiben; laufende kostenpflichtige Aufrufe abbrechen oder Status/Kosten abgleichen; Wiederanlauf: nur neue Aufträge, pausierte kontrolliert fortsetzen oder einzeln prüfen, andere Sperren bleiben; kritische Eingriffe mit Re-Auth und Audit im AI Center; keine automatischen Doppelaktionen |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.12; P4.7.1 Akquise |
| **Offene Details** | Granularität Geschäftsbereich im UI |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf) |
| **Ersetzt** | — |

## DEC-P6-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — schlankes internes AI Gateway im Backend |
| **Datum** | 2026-12-26 (P6.16) |
| **Geltungsbereich** | Alle produktiven KI-Aufrufe |
| **Grund** | Zentrale Kontrolle von Berechtigung, Daten, Grenzen, Schlüsseln und Kosten ohne Parallelplattform |
| **Konsequenz** | Backend-Schnittstelle für Aufrufe, direkte Anbieter und optionale externe Gateways; freigegebene Auswahl- und Ersatzregeln, Anbieterwechsel, Token- und Kostenerfassung; Vorabprüfung Berechtigung, Datenübermittlung, Grenzen und Reservierung; Schlüsselschutz; bestehende Regeln wiederverwenden |
| **Relevante Alternativen** | Zweite eigenständige Gateway-Plattform — **nicht** beschlossen |
| **Abgrenzungen** | P4B.15; **Externe Modellanbindung Marktstart:** [DEC-P7A-9-19-001](#dec-p7a-9-19-001) (**OpenRouter**) — **keine** Beschaffungsfreigabe; Routing/Wirtschaftlichkeit **P7B** |
| **Offene Details** | Anbieterauswahl, Routing und Wirtschaftlichkeit in P7/P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p616--internes-ai-gateway) |
| **Ersetzt (teilweise)** | Abgrenzung „OpenRouter nur Kandidat“ — siehe [DEC-P7A-9-19-001](#dec-p7a-9-19-001) |

## DEC-P6-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — gemeinsame Recherche-Fähigkeit mit Research Brief |
| **Datum** | 2026-12-26 (P6.17) |
| **Geltungsbereich** | Recherche vor und während Projekten |
| **Grund** | Fundierte Briefs ohne zusätzliche Dauerrolle oder Pflicht-Recherchedienste |
| **Konsequenz** | Basic Research vor kostenloser Bildgenerierung (Existenz, Website, Branche, Standort, Plausibilität) mit Gründerregel P4.7.1; Standard/Deep Research nach Bedarf, Paket, Informationen und Budget, administrativ steuerbar; **keine Pflicht** zu kostenpflichtigen **allgemeinen** Recherchediensten; **gesonderte** bezahlte Keyword-/Wettbewerbsanalyse bei verbindlicher Erstellung **ONE/BUSINESS/PRO** gemäß [DEC-P7A-9-11-001](#dec-p7a-9-11-001) — **nicht** bei Gratisvorschau; Research Brief mit Profil, Wettbewerb, Positionierung, Suchbegriffen, Region, Quellen, Zeitpunkt, Widersprüchen und Unbestätigtem; Kundenangaben von Recherche trennen; keine ungeprüfte Übernahme; Wiederverwendung passender Daten; vier Briefs in P4B.10 referenziert |
| **Relevante Alternativen** | Zusätzliche permanente Recherche-Rolle — **nicht** beschlossen |
| **Abgrenzungen** | P4.7.1; P4B.10; P6.6/P6.7 Briefs |
| **Offene Details** | Tiefe und Kosten je Paket in P7B |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p617--recherche-und-research-brief) |
| **Ersetzt** | — |

## DEC-P6-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **P7A verbindlich einplanen** — Evaluierung vor Benchmarking und vor endgültiger technischer Übernahme (14 P7A-Punkte P6.18) |
| **Datum** | 2026-12-26 (P6.18) |
| **Geltungsbereich** | Roadmap P7, P7A, P7B und Technologieevaluierung |
| **Grund** | **P7.1–P7.20** ist dokumentiert; **P7A** liefert die Vorprüfung vor **P7B** und vor endgültiger Übernahme — informierte Integration statt voreiliger Frameworks/Skills; **startet P7B/Implementierung nicht** |
| **Konsequenz** | P7A vor P7B; [P7A-Evaluierung.md](../concept/P7A-Evaluierung.md) — **P7A.9.1–9.22**, **P7A.10**–**P7A.14** beschlossen (bis 29.12.2026); **P7B** nach gesondertem Auftrag; Kandidaten **keine Produktivfreigaben** ohne Nachweis; Vorprüfung vs. P7B-Tests trennen |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4B.3 externe Skills; P6.16 Gateway; P7B Benchmarks |
| **Offene Details** | Ergebnisse und Freigaben je Kandidat nach P7A |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen) |
| **Ersetzt** | — |

## DEC-P6-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Progressive Disclosure bei Skill-Auswahl |
| **Datum** | 2026-12-26 (P6.19) |
| **Geltungsbereich** | Skill-Laden je Rolle, Aufgabe und Auftrag |
| **Grund** | Qualität und Kostenkontrolle ohne Vollkatalog im Kontext |
| **Konsequenz** | Core Skills je Rolle, Task Skills je Aufgabe, Specialist Skills bei Bedarf; Backend begrenzt über Rolle, Playbook und Freigabe; zuerst Kurzbeschreibungen, dann benötigte Inhalte; Standardfälle regelbasiert zuordnen; Nutzung und Versionen je Auftrag nachvollziehbar; kein pauschales Laden des gesamten Katalogs |
| **Relevante Alternativen** | Pauschales Laden des gesamten Skill-Katalogs — **nicht** beschlossen |
| **Abgrenzungen** | P4B.2; P6.19.1 Administrative Grenzen; Zuordnung in P7A/P7B |
| **Offene Details** | Konkrete Core/Task/Specialist-Zuordnung nach Evaluierung |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p619--bedarfsgerechte-skill-auswahl) |
| **Ersetzt** | — |

## DEC-P6-19-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-19-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Maximale Transparenz, minimale Komplexität** — keine administrativen Skill-Profile zum Start |
| **Datum** | 2026-12-26 (P6.19.1) |
| **Geltungsbereich** | Master-Admin-Steuerung von Skills im Betrieb |
| **Grund** | Betriebliche Eingriffe ohne Umgehung von P4B.5 und P6.14; verworfene Profil-Lösung wäre fehleranfällig |
| **Konsequenz** | Skill-Inhalte, Versionen, Zuweisungen, Nutzung, Kosten und Token je Auftrag berechtigt lesbar; deaktivieren und kontrolliert reaktivieren; Kontext- und Budgetgrenzen konfigurierbar; Pflichtprüfungen dürfen nicht entfallen; Skill-Inhalte/Prioritäten/Zuweisungen und Modell-**Zulässigkeit** nur versioniert über Git/Cursor; **betriebliche Modellauswahl** aus freigegebenen Optionen im Master Admin ([P7.3](../concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung)); Test Studio; keine Skill-Profile zum Start |
| **Relevante Alternativen** | **Administrative Skill-Profile mit Prioritäten und frei veränderbaren Zuweisungen — verworfen** |
| **Abgrenzungen** | P4B.5; P4B.12 Test Studio; P6.14; P4.11 Prüfmodelle |
| **Offene Details** | Kriterien für spätere Profilentscheidung |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p6191--administrative-grenzen) |
| **Ersetzt** | — |

## DEC-P6-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P6-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Leitsatz **„KI nur bei tatsächlichem Mehrwert“** |
| **Datum** | 2026-12-26 (P6.20) |
| **Geltungsbereich** | AGENTS.md, GRUNDLAGEN und gesamte KI-Ausführung |
| **Grund** | Zuverlässige Backend-/Regellogik dort, wo Interpretation nicht nötig ist; KI dort, wo sie echten Nutzen bringt |
| **Konsequenz** | Regelbasierte Verarbeitung bevorzugen wenn zuverlässig; kein Zwang zu aufwendiger Ersatzlogik für seltene Sonderfälle; KI für Interpretation, Beratung, Recherche, Kreativität, Programmierung, visuelles Urteil; Beispiele: Kontingente/Rechnungen/Status aus Backend, strukturierte Feldänderungen technisch, Vorlagen für Erinnerungen, automatisierte technische Prüfungen, KI nur bei freien Anfragen; eindeutige Portalaktionen möglichst ohne Modell; ohne KI bleiben Rechte, Freigaben, Kontingente, QA und Versionsschutz gültig; KI-Verzicht ≠ automatisch kein Kontingentverbrauch; AI Center für Anteile regelbasiert/KI, mittlere Kosten je Vorgangsart und Automatisierungspotenzial — Schätzungen kennzeichnen; keine zusätzliche Analyseplattform, keine laufende Optimierungs-KI |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P5 Kontingente; P6.16 Gateway; OQ Automatisierungsquote |
| **Offene Details** | Messdetails und Zielquoten |
| **Quelle** | [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md#p620--ki-nur-bei-tatsächlichem-mehrwert) |
| **Ersetzt** | — |

---

## DEC-P7-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — regelbasierte Gateway-Auswahl ohne Auswahlagent |
| **Datum** | 2026-12-26 (P7.1) |
| **Geltungsbereich** | Internes AI Gateway und Master-Admin-Nachverfolgung |
| **Grund** | Vorhersehbare Kosten und Qualität; kein zusätzlicher Agent für Modellwahl |
| **Konsequenz** | Auswahl nach Aufgabe, Qualität, Freigabe und Budget; regelbasiert bevorzugt, sonst günstigstes ausreichendes Modell; Haupt-/Ersatzmodelle erst nach P7B; vollständige protokollierte Sicht je Aufruf ohne pauschale Rohspeicherung; fehlende Messwerte kennzeichnen; P0B für Zugriff und Löschung |
| **Relevante Alternativen** | Separater Auswahlagent — **nicht** beschlossen |
| **Abgrenzungen** | P6.16 Gateway; P6.20 Mehrwert; P7B Modellzuordnung |
| **Offene Details** | Finale Haupt-/Ersatzzuordnung nach P7B |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p71--modellstrategie) |
| **Ersetzt** | — |

## DEC-P7-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — schlanke Gateway-Schnittstelle, direkte APIs und optionale Aggregatoren |
| **Datum** | 2026-12-26 (P7.2) |
| **Geltungsbereich** | Alle produktiven KI-Aufrufe |
| **Grund** | Einheitliche Messung, Sicherheit und Budgetgrenzen unabhängig vom Bezugsweg |
| **Konsequenz** | Agenten nur über Gateway; gleiche Messung/Grenzen; **OpenRouter** einzige **externe** Modellanbindung ab Marktstart ([DEC-P7A-9-19-001](#dec-p7a-9-19-001)); direkte Anbieter-APIs später; Wirksamkeit/Nachweise **P7B** — **keine** Beschaffungsfreigabe |
| **Relevante Alternativen** | Zweite Gateway-Schicht — **verworfen** |
| **Abgrenzungen** | P6.16; P7.19 Einkaufspreise; OQ-25 nur noch Routing/Direktwege/Nachweise **OFFEN** |
| **Ersetzt (teilweise)** | Formulierung „OpenRouter nur Kandidat“ (Planungsstand ≤ P7A.9.11) — siehe [DEC-P7A-9-19-001](#dec-p7a-9-19-001) |
| **Offene Details** | Routing-Nachweis, Direkt-APIs, Beschaffung — **P7B** |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p72--anbieterstrategie) |

## DEC-P7-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Modellverwaltung im Master Admin mit Versionierung, Teststudio und Git-Grenzen |
| **Datum** | 2026-12-26 (P7.3) |
| **Geltungsbereich** | Modellkatalog, Zuordnungen, Test Studio |
| **Grund** | Operative Steuerung ohne unkontrollierte Produktivänderungen |
| **Konsequenz** | Zulässigkeit neuer Modelle/Aufgaben nur Git/Cursor; Modelle/Preise einsehen; Kalkulationspreise pflegen; **Haupt-/Ersatzmodelle je Aufgabe nur aus git-freigegebenen Optionen** wählen/deaktivieren/zurücksetzen mit Kostenvergleich; produktive Änderungen versionieren/rückgängig; keine Auto-Übernahme aus Tests; P6.14 und P6.19.1 — Präzisierung Audit 03, 27.12.2026 |
| **Relevante Alternativen** | UI-editierbare Sicherheitsregeln — **verworfen** |
| **Abgrenzungen** | P4B.5; P6.19.1 |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung) |
| **Ersetzt** | — |

## DEC-P7-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Economy, Standard, Premium, Spezial; Aufgabe bestimmt Qualität |
| **Datum** | 2026-12-26 (P7.4) |
| **Geltungsbereich** | Modellklassen und Paketgrenzen |
| **Grund** | Kostenorientierung ohne starre Rollenbindung |
| **Konsequenz** | Vier Klassen + Spezialmedien; regelbasiert ohne KI möglich; Paket/Budget begrenzen Umfang; Premium auch bei ONE wenn begründet |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P2 Pakete; P7.5 Eskalation |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p74--modellklassen) |
| **Ersetzt** | — |

## DEC-P7-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — begrenzte Eskalation mit Budgetprüfung und menschlicher Eskalation |
| **Datum** | 2026-12-26 (P7.5) |
| **Geltungsbereich** | Wiederholungen und Modellwechsel je Auftrag |
| **Grund** | Qualität ohne unkontrollierte Mehrkosten |
| **Konsequenz** | Kleine Fehler gleiche Klasse; wiederholtes Scheitern höher; schwierige Aufgaben passend starten; MIA-Rückfragen; P7.18 bei Technik; Budget vor jedem kostenpflichtigen Versuch; Teilschritte erhalten; kritische Mängel blockieren; Grenzstop mit zentraler Eskalation; Admin konfiguriert innerhalb Schutzgrenzen |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P7.18; P6.13 Handlungsbedarf |
| **Offene Details** | Zahlen nach P7B |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p75--modelleskalation) |
| **Ersetzt** | — |

## DEC-P7-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — bedarfsgerechtes Kontextladen, Prompt Caching mit Nachweis |
| **Datum** | 2026-12-26 (P7.6) |
| **Geltungsbereich** | Kontext und Skills je Auftrag |
| **Grund** | Token- und Kosteneffizienz ohne zusätzliches Memory-System |
| **Konsequenz** | Core/Task/Specialist Skills; relevante Ausschnitte; gezieltes Nachladen; Caching nur wirtschaftlich und zulässig; belegbare Einsparungen messen |
| **Relevante Alternativen** | Separates Memory-System — **nicht** zum Start |
| **Abgrenzungen** | P6.19; P4B.10; OQ-10 Speicher **OFFEN** |
| **Offene Details** | Technische Projektgedächtnis-Struktur |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p76--kontextmanagement) |
| **Ersetzt** | — |

## DEC-P7-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — P2-Budgetrahmen mit geschützten Reserven und ohne Auto-Erhöhung |
| **Datum** | 2026-12-26 (P7.7) |
| **Geltungsbereich** | Erstellungsbudgets je Paket |
| **Grund** | Wirtschaftlichkeit bei planbarer Qualitätssicherung |
| **Konsequenz** | 5/10/20 Ziel und 10/20/35 harte Obergrenzen; geschützte QA-/Korrekturreserven; nur freie Mittel umverteilen; Eskalation vor Grenze; Akquise getrennt; Budget kein Verbrauchsziel; BUSINESS-Beispiel nur Illustration |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P2; P4B.15; OQ-21 Detail **OFFEN** |
| **Offene Details** | Kalibrierung P7B; Ziel vs. harte Obergrenze |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p77--budgetverteilung) |
| **Ersetzt** | — |

## DEC-P7-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — regelbasierte Frühwarnung und abgestufte Limits |
| **Datum** | 2026-12-26 (P7.8) |
| **Geltungsbereich** | Kostenüberwachung und Ausgabenstopps |
| **Grund** | Frühzeitige Kontrolle ohne Stilllegung der Live-Seiten |
| **Konsequenz** | Überwachung auf mehreren Ebenen; konfigurierbare Schwellen; Not-Aus/Eskalation wiederverwenden; optionale Arbeit begrenzen; 70/85/95/100 nur Planwerte; keine Auto-Erhöhung |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.15; OQ-06 Fair-Use-Zahlen **P7B** |
| **Offene Details** | Produktive Schwellen nach P7B |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p78--frühwarnung) |
| **Ersetzt** | — |

## DEC-P7-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Deckungsbeitragsansicht ohne Vollkosten und ohne Auto-Kommerz |
| **Datum** | 2026-12-26 (P7.9) |
| **Geltungsbereich** | Master-Admin-Wirtschaftlichkeit |
| **Grund** | Steuerung ohne automatische Preis-/Vertragsänderungen |
| **Konsequenz** | Abrechnung + Gateway; getrennte Einmal-/laufende Kosten; Schätzungen kennzeichnen; erfolglose Akquise separat; Monats- und Kumulationsansichten |
| **Relevante Alternativen** | Vollkostenrechnung — **nicht** beschlossen |
| **Abgrenzungen** | P2 Umsatz; P7.15 Bild-KPIs |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p79--deckungsbeitrag) |
| **Ersetzt** | — |

## DEC-P7-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — regelbasierte Modellüberwachung ohne Auto-Produktivwechsel |
| **Datum** | 2026-12-26 (P7.10) |
| **Geltungsbereich** | Betriebsauswertung und Teststudio |
| **Grund** | Kontinuierliche Verbesserung ohne Hintergrund-KI-Kosten |
| **Konsequenz** | Auswertung vorhandener Daten; Hinweise im Gateway; manuelle Kandidaten; kein Überwachungsagent; Maßstab Kosten je erfolgreicher Aufgabe inkl. Fehlversuche |
| **Relevante Alternativen** | Permanente bezahlte Hintergrundtests — **nicht** |
| **Abgrenzungen** | P7.3 Teststudio; P7B |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p710--modellüberwachung) |
| **Ersetzt** | — |

## DEC-P7-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — dokumentierte Modellversionen, kein Auto-Upgrade |
| **Datum** | 2026-12-26 (P7.11) |
| **Geltungsbereich** | Laufende Projekte und Modelllebenszyklus |
| **Grund** | Stabilität und nachvollziehbare Builds |
| **Konsequenz** | Konkrete Versionen je Auftrag; Teststudio für neue Versionen; Warnung vor Abschaltung; Rückkehr nur zu zulässigen Versionen |
| **Relevante Alternativen** | Zusätzliche Versionsplattform — **nicht** |
| **Abgrenzungen** | P4.12 Versionierung Website |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p711--modellversionierung) |
| **Ersetzt** | — |

## DEC-P7-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Datenminimierung und Wegeprüfung vor jeder Übermittlung |
| **Datum** | 2026-12-26 (P7.12) |
| **Geltungsbereich** | Gateway-Datenflüsse und Ersatzwege |
| **Grund** | DSGVO und Geheimnisschutz bei austauschbaren Anbietern |
| **Konsequenz** | P0B-Klassen; keine Secrets an Modelle; Ersatzwege/Aggregatoren gleiche Regeln; Admin darf verschärfen |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P0B.3/7; P7.17 Schlüssel |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p712--datenklassen-und-zulässige-wege) |
| **Ersetzt** | — |

## DEC-P7-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Start mit externen APIs; Self-Hosting nur bei Bedarf |
| **Datum** | 2026-12-26 (P7.13) |
| **Geltungsbereich** | Infrastruktur und Modellhosting |
| **Grund** | Keine Vorabinvestition ohne nachgewiesenen Bedarf |
| **Konsequenz** | Keine GPU-Infrastruktur zum Start; spätere Prüfung über Gateway; SYNQDRIVE/KVM 4 ausgeschlossen |
| **Relevante Alternativen** | Eigene GPU zum Start — **nicht** |
| **Abgrenzungen** | DEC-P0-001 KVM; P6.16 |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p713--self-hosting) |
| **Ersetzt** | — |

## DEC-P7-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Kandidatenkatalog mit P7A vor P7B |
| **Datum** | 2026-12-26 (P7.14) |
| **Geltungsbereich** | Anbieter- und Modellvorauswahl |
| **Grund** | Strukturierte Evaluierung ohne vorzeitige Festlegung |
| **Konsequenz** | Beispielhafte Anbieter ohne Rang; kostenfreie Vorprüfung; Benchmark P7B; 2–4 Kandidaten Planwert; Bildmodelle getrennt; Haupt/Ersatz nach P7B |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.18 P7A; OQ-09/18/25 **OFFEN** |
| **Offene Details** | Konkrete Freigaben nach P7B |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p714--kandidatenkatalog) |
| **Ersetzt** | — |

## DEC-P7-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — getrennte Bildbudgets und KPIs je gewonnenem Kunden |
| **Datum** | 2026-12-26 (P7.15) |
| **Geltungsbereich** | Bildkosten Akquise, Produktion, Einzelleistungen |
| **Grund** | Akquisequalität und Wirtschaftlichkeit sichtbar machen |
| **Konsequenz** | Getrennte Bewertung Vorschau/Produktion/Bearbeitung/Logo; Kundenmaterial nutzen; Kosten je Bild/Entwurf/Kunde; OQ-09 Ansichten **OFFEN**; Akquiseregeln unverändert |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4.7.1; P4B.7 |
| **Offene Details** | 6 vs. 18 Ansichten |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p715--bildstrategie) |
| **Ersetzt** | — |

## DEC-P7-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — unabhängige QA mit risikogerechter Gegenprüfung |
| **Datum** | 2026-12-26 (P7.16) |
| **Geltungsbereich** | QA-Kosten und Modellwahl bei Prüfung |
| **Grund** | Qualität und Unabhängigkeit auch unter Kostendruck |
| **Konsequenz** | P4.11/P6.9; regelbasierte Tech-Checks; getrennte Kontexte; anderes Modell bei Erstellung wo sinnvoll; Desktop/Mobil-Render-Vergleich; kritische Befunde blockieren |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4B.8; P6.9 |
| **Offene Details** | P7B Aufwandsvergleich |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p716--unabhängige-qa) |
| **Ersetzt** | — |

## DEC-P7-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Backend-Secrets ohne Dashboard-Klartext |
| **Datum** | 2026-12-26 (P7.17) |
| **Geltungsbereich** | API-Schlüssel und Verbindungsstatus |
| **Grund** | Leak-Prävention in Code, Doku, Logs und Agentenkontext |
| **Konsequenz** | Getrennte Umgebungen; Infrastruktur-Austausch; Status/Verbrauch im Admin; kostenpflichtige Tests nur mit Bestätigung; keine eigene Secret-UI |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P7.12; P0B Geheimnisse |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p717--api-schlüssel) |
| **Ersetzt** | — |

## DEC-P7-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Ausfallsicherheit mit Klärung vor Folgekosten |
| **Datum** | 2026-12-26 (P7.18) |
| **Geltungsbereich** | Fehler, Wiederholung, Ersatzwege |
| **Grund** | Keine Doppelbelastung bei unklarem Status; Plattform ohne KI erreichbar |
| **Konsequenz** | Begrenzte Retries; Warten bei Limits; unklarer Status wie P6.12 (Reservierung, keine fingierte Ausgabe); Audit-02-Ersatz wie DEC-P6-12-001 (deaktiviert bis Aktivierung); Sperren; freigegebene Ersatzwege; P6-Mechanismen; KI-unabhängiger Basisbetrieb |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P6.12/15; P7.5 |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p718--ausfallsicherheit) |
| **Ersetzt** | — |

## DEC-P7-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Einkaufspreise versioniert, getrennt vom Kunden-Pricebook |
| **Datum** | 2026-12-26 (P7.19) |
| **Geltungsbereich** | Kalkulation und Budgetprüfung |
| **Grund** | Nachvollziehbare Margen ohne Auto-Tarifänderung |
| **Konsequenz** | Preisschnittstellen + manuelle Pflege; historische Versionen; Schätzung vs. Abrechnung vergleichen; konservative Budgetprüfung bei Erhöhungen; kein Scraping |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P2 Kundenpreise; P7.7 Budget |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p719--einkaufspreise) |
| **Ersetzt** | — |

## DEC-P7-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **15 verbindliche Leitprinzipien** Modelle und Kosten |
| **Datum** | 2026-12-26 (P7.20) |
| **Geltungsbereich** | AGENTS.md, GRUNDLAGEN, Entwicklung und Betriebsplanung |
| **Grund** | Einheitliche wirtschaftliche und sichere Modellführung neben ARCH-Prinzipien |
| **Konsequenz** | 15 Prinzipien in GRUNDLAGEN und AGENTS verankert; ARCH-35 unverändert; kein Testgewinn allein produktiv; u. a. günstigstes ausreichendes Modell, Kontextminimierung, unabhängige QA, Nachvollziehbarkeit kostenpflichtiger Ausführung |
| **Relevante Alternativen** | Parallele Governance — **verworfen** |
| **Abgrenzungen** | P6.20; P0B.1 ARCH |
| **Offene Details** | — |
| **Quelle** | [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md#p720--verbindliche-leitprinzipien) |
| **Ersetzt** | — |

## DEC-P7A-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **P7A.9-Rahmen** — Variante C (schlank); zwei Grundsätze Verantwortung und Wiederverwendung |
| **Datum** | 2026-12-27 (P7A.9) |
| **Geltungsbereich** | Überschneidungen und Abhängigkeiten externer Kandidaten |
| **Grund** | Kontrolle über Kosten und Auftrag ohne parallele Framework-Steuerung |
| **Konsequenz** | MAGICKS-Schritt verantwortet Ergebnis; Hilfsmittel mit klarer Aufgabe; Überschneidungshinweise ohne Zusatzbeschlüsse; 22 Teilfragen P7A.9.1–9.22 |
| **Quelle** | [P7A-Evaluierung.md](../concept/P7A-Evaluierung.md#p7a9--rahmen-variante-c-schlank) |
| **Ersetzt** | — |

## DEC-P7A-9-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Auftragssteuerung im MAGICKS-Backend** — AI Gateway als einziger KI-Versandweg; keine DeerFlow/AutoGPT/CrewAI/LangGraph zur Auftragssteuerung zum Start |
| **Datum** | 2026-12-27 (P7A.9.1 / Audit 01) |
| **Geltungsbereich** | Produktive Aufträge, Wiederanlauf, externe Wirkungen |
| **Grund** | Vertrag, Budget und Freigaben nur im Backend; Zustellung ≠ erneute Ausführungserlaubnis |
| **Konsequenz** | Verbindlicher Auftragsstand im Backend; unklare Ausgänge gesperrt; keine gestapelten Bibliotheks-Retries; nach Rücksicherung Abgleich vor ausgehenden Aktionen; Zustellweg siehe DEC-P7A-9-2-001; **LangGraph-Gegenprobe ERSETZT** |
| **Relevante Alternativen** | LangGraph-Vergleichsaufbau zum Start — **verworfen** |
| **Abgrenzungen** | P6.16 Gateway; P5 Mietbeginn/Reservierung; P7.18 |
| **Offene Details** | — (Developer-Umgebung: [DEC-P7A-9-22-001](#dec-p7a-9-22-001)) |
| **Quelle** | [P7A-Evaluierung.md](../concept/P7A-Evaluierung.md#p7a91--auftragssteuerung-audit-01) |
| **Ersetzt** | LangGraph-Gegenversuch für Auftragssteuerung (Planungsidee) |

## DEC-P7A-9-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Ein Zustellweg** für fällige Aufgaben; **pg-boss** erste Wahl, **PGMQ** Alternative; DBOS/Temporal zurückgestellt |
| **Datum** | 2026-12-27 (P7A.9.2) |
| **Geltungsbereich** | Warteschlange, zeitversetzte Jobs, technischer Wiederanlauf |
| **Grund** | Fälligkeit technisch, Zulässigkeit fachlich im Backend |
| **Konsequenz** | Sechs-Schritte-Ablauf Bestätigen–Überwachen; erneute Zustellung nur mit Prüfung; technische Wahl an P8/P9-Betriebsnachweis gebunden; Kandidaten 46–49 |
| **Relevante Alternativen** | Parallele Warteschlangen oder Temporal/DBOS zum Start — **zurückgestellt** |
| **Abgrenzungen** | DEC-P7A-9-1-001 Auftragsstand; Audit 02 interne KI-Ersatzversuche |
| **Offene Details** | Konkrete Host-/Rechte-Nachweise P8/P9 |
| **Quelle** | [P7A-Evaluierung.md](../concept/P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) |
| **Ersetzt** | — |

## DEC-P7A-9-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **ECC (03)** als begrenzte Cursor-Arbeitsmethoden — Planner, TDD, Code Reviewer, Verification Loop, E2E, Eval Harness; kein Produktimport |
| **Datum** | 2026-12-28 (P7A.9.3) |
| **Geltungsbereich** | Cursor-Entwicklung vs. produktive Website-Rollen |
| **Grund** | Gezielte Qualität ohne parallele Agenten oder verdeckte Prüfkosten |
| **Konsequenz** | Developer/QA/Backend/Teststudio-Rollen wie P7A-Evaluierung; HTTP≠Veröffentlichungsnachweis; Review-Stufen P0B.15 |
| **Relevante Alternativen** | Vollimport ECC — **verworfen** |
| **Abgrenzungen** | P7A.9.1 Auftrag; P7B Eval Harness Messung |
| **Offene Details** | — |
| **Quelle** | [P7A.9.3](../concept/P7A-Evaluierung.md#p7a93--entwicklung-in-cursor-und-ecc) |
| **Ersetzt** | — |

## DEC-P7A-9-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Recherche** mit einem Brief für drei Entwürfe; Tiefen Basic/Standard/Deep; GPT Researcher/Firecrawl als P7B-Vergleich/Kandidat |
| **Datum** | 2026-12-28 (P7A.9.4) |
| **Geltungsbereich** | Art Director, MIA, Backend, QA, P4.7.1 |
| **Grund** | Evidenz statt Vollrecherche; kumulative Zähler und Budget |
| **Konsequenz** | PLANWERTE Seiten/Suchen/Wettbewerber; SEO-Daten ≠ Webabrufe; Gründer-Ausnahme erhalten |
| **Relevante Alternativen** | Obligatorischer Doppelaufruf — **verworfen** |
| **Abgrenzungen** | DEC-P7A-9-11-001 SEO-Daten |
| **Offene Details** | Technische Zuordnung kombinierter Abrufe P7B |
| **Quelle** | [P7A.9.4](../concept/P7A-Evaluierung.md#p7a94--recherche-und-webseiteninhalte) |
| **Ersetzt** | Kleinere Test-Obergrenzen (Planwerte) |

## DEC-P7A-9-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Git** maßgeblich; Obsidian optional; P4B.10-Profile; kein zweiter Speicher — Mem0 zurückgestellt |
| **Datum** | 2026-12-28 (P7A.9.5) |
| **Geltungsbereich** | Projektgedächtnis, Briefs, Nachladen |
| **Grund** | Eine Wahrheit; Erinnerung ersetzt keine Freigabe |
| **Konsequenz** | Gezielte Textsuche nur bei Bedarf; Version/Wiederherstellung nachvollziehbar |
| **Relevante Alternativen** | Memory-Agent — **verworfen** |
| **Abgrenzungen** | P4B.10; P7A.7 |
| **Offene Details** | — |
| **Quelle** | [P7A.9.5](../concept/P7A-Evaluierung.md#p7a95--dokumentation-und-projektgedächtnis) |
| **Ersetzt** | — |

## DEC-P7A-9-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Taste 2.6** bevorzugt + fünf MAGICKS-Gestaltungsvorgaben; drei eigenständige Startseitenrichtungen |
| **Datum** | 2026-12-28 (P7A.9.6) |
| **Geltungsbereich** | Art Director, P4.7.1, Akquise |
| **Grund** | Eigenständigkeit vor Programmierung; Paket/Kunde begrenzen |
| **Konsequenz** | P7B-Vergleich T1–T4 verblindet; keine Mandanten-Stilgeschichte |
| **Relevante Alternativen** | Pflicht-Branchenscan — **entfällt** wenn geklärt |
| **Abgrenzungen** | P7A.9.8 Interaktion |
| **Offene Details** | Exakte Taste-Versionsbelegung am Inventar |
| **Quelle** | [P7A.9.6](../concept/P7A-Evaluierung.md#p7a96--leitidee-und-gestaltungsstil) |
| **Ersetzt** | — |

## DEC-P7A-9-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Developer darf KI-Bilder im Auftrag; **imagegen-skills** bevorzugt; Sharp/SVGO Kandidaten; ein Motiv mehrere Fassungen |
| **Datum** | 2026-12-28 (P7A.9.7) |
| **Geltungsbereich** | Bildproduktion, P2.2, P4.9 |
| **Grund** | Grundsatz 2 P7A.8; keine erneute Vorschau-Serie |
| **Konsequenz** | Gateway+Reservierung; keine Beweisfotos; P2.2-Gesamtbilder unverändert |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | Audit 02; P6.16 |
| **Offene Details** | Z-Inventar Lizenz |
| **Quelle** | [P7A.9.7](../concept/P7A-Evaluierung.md#p7a97--bildproduktion-und-aufbereitung) |
| **Ersetzt** | — |

## DEC-P7A-9-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Eine** gestalterische Führung; Taste führend; Skills 07–09 gezielt; Libraries.dev bedingt |
| **Datum** | 2026-12-28 (P7A.9.8) |
| **Geltungsbereich** | Interaktion, P4.8, Barrierefreiheit |
| **Grund** | Einfachste Technik; erhalten bis Mangel |
| **Konsequenz** | reduced motion; kein Motion-Agent |
| **Relevante Alternativen** | Pauschale Zweitprüfung — **verworfen** |
| **Abgrenzungen** | P7A.9.6 |
| **Offene Details** | — |
| **Quelle** | [P7A.9.8](../concept/P7A-Evaluierung.md#p7a98--interaktionen-und-bewegung) |
| **Ersetzt** | — |

## DEC-P7A-9-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | QA unabhängig; **Impeccable** und **Vercel Guidelines** gezielt; P7B-Vergleich |
| **Datum** | 2026-12-28 (P7A.9.9) |
| **Geltungsbereich** | Designkritik, UI-Prüfung |
| **Grund** | Mehrwert vor Dauerergänzung |
| **Konsequenz** | Kein Stil-Allein-Fehler; keine Prüfketten |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P4.11; P6.9 |
| **Offene Details** | P7B Messung |
| **Quelle** | [P7A.9.9](../concept/P7A-Evaluierung.md#p7a99--designkritik-und-technische-ui-prüfung) |
| **Ersetzt** | — |

## DEC-P7A-9-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Content Brief + Taste/Marketing Skills gezielt; zweiter Durchgang nur bei Lücke; Ryze zurückgestellt |
| **Datum** | 2026-12-28 (P7A.9.10) |
| **Geltungsbereich** | Werbetexte, Conversion |
| **Grund** | Belegte Aussagen; keine Auto-Kampagnen |
| **Konsequenz** | Content Specialist bleibt P7B-offen |
| **Relevante Alternativen** | Ryze — **zurückgestellt** |
| **Abgrenzungen** | P6.7; P7A.9.11 SEO-Texte |
| **Offene Details** | P7B Vergleich |
| **Quelle** | [P7A.9.10](../concept/P7A-Evaluierung.md#p7a910--werbetexte-und-kampagnenprüfung) |
| **Ersetzt** | — |

## DEC-P7A-9-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **OpenSEO** Eigenbetrieb + **DataForSEO**; Erstrecherche **ONE/BUSINESS/PRO**; Insights-Workstream separat; Claude SEO QA |
| **Datum** | 2026-12-28 (P7A.9.11) |
| **Geltungsbereich** | SEO/GEO Erstellung, P2.3, P4.10, P3.12, Insights |
| **Grund** | Qualität vs. Suchdaten trennen; eine Beschaffung pro Zweck |
| **Konsequenz** | PLANWERTE € Erstellung/Insights; Gateway-Pflicht; Inventar 19 erweitert; Rechte vor Produktiv |
| **Relevante Alternativen** | Hosted-OpenSEO-Pflicht — **verworfen** |
| **Abgrenzungen** | P7A.9.4 Webrecherche; [DEC-P7A-9-12-001](#dec-p7a-9-12-001) Grundstatistik |
| **Offene Details** | API-Anschluss, DataForSEO-Rechte, Insights-Metriken |
| **Quelle** | [P7A.9.11](../concept/P7A-Evaluierung.md#p7a911--seo-geo-ersterstellung-und-insights) |
| **Ersetzt** | OpenSEO nur Insights (Planungsannahme) |

## DEC-P7A-9-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Umami** zentral selbst gehostet + MAGICKS-Oberfläche; paketgestaffelte Grundauswertung; Insights separat |
| **Datum** | 2026-12-28 (P7A.9.12) |
| **Geltungsbereich** | Besucherstatistik Grundpaket, P12, Portal |
| **Grund** | Mandantentrennung, ehrliche Daten, Vertrieb vs. Add-on |
| **Konsequenz** | Die sichtbare Historie umfasst als Planwert bei ONE 30 Tage, bei BUSINESS 90 Tage und bei PRO 12 Monate. GoatCounter bleibt Vergleichsoption, Plausible CE ist zurückgestellt. Erhebung erst nach Freigabe und Klärung in P12. |
| **Relevante Alternativen** | Plausible CE aktiv — **zurückgestellt** |
| **Abgrenzungen** | [DEC-P7A-9-11-001](#dec-p7a-9-11-001) Insights; Inventar 21–23 |
| **Offene Details** | Umami-Betrieb, P12-Einwilligung, MAGICKS-UI |
| **Quelle** | [P7A.9.12](../concept/P7A-Evaluierung.md#p7a912--besucherstatistik) |

## DEC-P7A-9-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Playwright** zentral für Browserabläufe und Kundenwege |
| **Datum** | 2026-12-28 (P7A.9.13) |
| **Geltungsbereich** | QA, Ersterstellung, Änderungen |
| **Grund** | Zuverlässige Wegeprüfung nach Auftragswirkung |
| **Konsequenz** | Umfang nach Wirkung; Vorschau ohne Außenwirkung; Puppeteer/Cypress zurückgestellt |
| **Relevante Alternativen** | Puppeteer, Cypress — **zurückgestellt** |
| **Abgrenzungen** | P4.11; P7A.9.14–15 |
| **Offene Details** | P7B Umfangsbeispiele, Inventar 26–28 Lizenz vor Einsatz |
| **Quelle** | [P7A.9.13](../concept/P7A-Evaluierung.md#p7a913--browserabläufe) |

## DEC-P7A-9-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Playwright-**Bildvergleich** (Pixelmatch) + unabhängige visuelle QA |
| **Datum** | 2026-12-28 (P7A.9.14) |
| **Geltungsbereich** | Visuelle Regression |
| **Grund** | Absicht vs. Regression unterscheiden |
| **Konsequenz** | Referenzen versioniert; keine Auto-Referenz; BackstopJS Reserve |
| **Relevante Alternativen** | BackstopJS — **Reserve** |
| **Abgrenzungen** | P7A.9.9; Inventar 24–25 |
| **Offene Details** | Dynamik/Animation in Referenzen |
| **Quelle** | [P7A.9.14](../concept/P7A-Evaluierung.md#p7a914--visuelle-änderungen) |

## DEC-P7A-9-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Playwright** für Nutzerwege, **Lychee** für Links, Dateien und Sprungmarken, **Nu Html Checker** für die HTML-Struktur. Kontaktdaten und Ziele mit freigegebenen Projektdaten abgleichen. |
| **Datum** | 2026-12-28 (P7A.9.15) |
| **Geltungsbereich** | Links, HTML, Kontaktdaten |
| **Grund** | Lücken schließen ohne Extra-KI-Rolle |
| **Konsequenz** | Kritische Fehler sperren Freigabe; extern blockiert kenntlich |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P7A.9.13; Inventar 29–30 |
| **Offene Details** | Lychee/Nu Lizenzprüfung vor Produktiv |
| **Quelle** | [P7A.9.15](../concept/P7A-Evaluierung.md#p7a915--links-und-seitenaufbau) |

## DEC-P7A-9-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Lighthouse/Lighthouse CI** Labor; web-vitals Feld zunächst aus |
| **Datum** | 2026-12-28 (P7A.9.16) |
| **Geltungsbereich** | Performance-QA, Insights-Vorbereitung |
| **Grund** | Reproduzierbare Labormessung vs. echte Besucher trennen |
| **Konsequenz** | Planwerte Desktop ≥95/Mobil ≥90; Grenzen P7B; Ergebnisse versioniert speichern |
| **Relevante Alternativen** | web-vitals live — **zunächst deaktiviert** (P12) |
| **Abgrenzungen** | Inventar 31–33 |
| **Offene Details** | P7B Grenzwerte, Feldaktivierung P12 |
| **Quelle** | [P7A.9.16](../concept/P7A-Evaluierung.md#p7a916--geschwindigkeit) |

## DEC-P7A-9-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **WCAG 2.2 AA** Ziel + Playwright/**axe-core** + individuelle Gestaltung erhalten |
| **Datum** | 2026-12-28 (P7A.9.17) |
| **Geltungsbereich** | Barrierefreiheit, Designtreue |
| **Grund** | Qualität ohne pauschale Uniformierung |
| **Konsequenz** | Pa11y P7B-Vergleich; kritische Barrieren stoppen Veröffentlichung; Recht P12 |
| **Relevante Alternativen** | Pa11y — **P7B-Vergleich** |
| **Abgrenzungen** | P7A.9.9; Inventar 34–35 |
| **Offene Details** | Lizenz axe-core/Pa11y vor Einsatz |
| **Quelle** | [P7A.9.17](../concept/P7A-Evaluierung.md#p7a917--barrierefreiheit-und-individuelle-gestaltung) |

## DEC-P7A-9-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **i18next**-Stack + unabhängige KI-Gegenprüfung; max. **2** Korrekturrunden Übersetzungs-QA |
| **Datum** | 2026-12-28 (P7A.9.18) |
| **Geltungsbereich** | Übersetzungen alle Pakete |
| **Grund** | Fakten/Termine schützen ohne Aufschlag |
| **Konsequenz** | Gegenprüfung inkl. Natürlichkeit, kulturellem Kontext, Tonalität, Auslassungen; max. 2 Korrekturrunden; Playwright/visuell Layout; Rechts/Vertrag menschlich |
| **Relevante Alternativen** | — |
| **Abgrenzungen** | P0B i18n; Inventar 38–40 |
| **Offene Details** | Modellpaar Gegenprüfung P7B |
| **Quelle** | [P7A.9.18](../concept/P7A-Evaluierung.md#p7a918--sprachdateien-und-übersetzungsqualität) |

## DEC-P7A-9-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **OpenRouter** einzige **externe Modellanbindung** ab Marktstart über MAGICKS AI Gateway |
| **Datum** | 2026-12-28 (P7A.9.19) |
| **Geltungsbereich** | Produktive Modellaufrufe (nicht DataForSEO o. Ä.) |
| **Grund** | Ein Weg, Steuerung, Audit 02, Totalausfall-Verhalten |
| **Konsequenz** | Keine zweite Gateway-Schicht; automatische Anbieterwechsel/verdeckte Wiederholungen unterbinden; Ersatz nur freigegeben nach P7.18; Wirksamkeit/Einzelaufrufe P7B; Pause bei OpenRouter-Ausfall; Audit 02 unverändert; Inventar 42–45 nicht pauschal frei |
| **Relevante Alternativen** | Portkey/LiteLLM als zweite Schicht — **verworfen** |
| **Abgrenzungen** | [DEC-P6-16-001](#dec-p6-16-001); [DEC-P7-2-001](#dec-p7-2-001); P7.18 |
| **Offene Details** | Beschaffung, Routing-Nachweis, P7B Einzelaufrufe |
| **Quelle** | [P7A.9.19](../concept/P7A-Evaluierung.md#p7a919--ki-aufrufe-und-kontrollierte-ersatzwege) |
| **Ersetzt (teilweise)** | „OpenRouter nur Kandidat“ in DEC-P6-16-001 / DEC-P7-2-001 |

## DEC-P7A-9-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **OpenRouter** täglicher Preisabgleich + versioniertes **Einkaufsverzeichnis** im AI Center |
| **Datum** | 2026-12-28 (P7A.9.20) |
| **Geltungsbereich** | Interne Einkaufspreise, P7.19 |
| **Grund** | Budget vor Kundenpreis schützen |
| **Konsequenz** | Portkey Models nur Vergleich; manuelle Pflege; ≠ Kunden-Pricebook; Mindestgebühren/FX getrennt; Schätzung vs. Abrechnung vergleichen |
| **Relevante Alternativen** | Automatische Portkey-Übernahme — **verworfen** |
| **Abgrenzungen** | Inventar 41; P7.19 |
| **Offene Details** | Gebühren/FX-Bestätigung vor Nutzung |
| **Quelle** | [P7A.9.20](../concept/P7A-Evaluierung.md#p7a920--einkaufspreise) |

## DEC-P7A-9-21-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-21-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Test Studio** zentral; **Promptfoo** lokal P7B; Langfuse Reserve |
| **Datum** | 2026-12-28 (P7A.9.21) |
| **Geltungsbereich** | Qualitätsvergleiche, Regressionen |
| **Grund** | Keine verdeckten Tests, keine Auto-Produktivübernahme |
| **Konsequenz** | Telemetrie aus; Tests nur mit Testbudget/Gateway; keine Auto-Produktivübernahme; Ergebnis der geprüften Version zuordenbar; blinde Admin-Bewertung |
| **Relevante Alternativen** | Langfuse aktiv — **Reserve** |
| **Abgrenzungen** | P4B.12; Inventar 11–12 |
| **Offene Details** | P7B Promptfoo-Umfang, OQ-22 Aufbewahrung |
| **Quelle** | [P7A.9.21](../concept/P7A-Evaluierung.md#p7a921--test-studio-und-betriebsdaten) |

## DEC-P7A-9-22-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-9-22-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Selbst gehostete, kurzlebige und isolierte Arbeitsumgebungen. Ein eigener **Hostinger-VPS** nur für MAGICKS ist das bevorzugte Startmodell. Die endgültige Anbieterwahl bleibt offen. Der SYNQDRIVE-VPS ist ausgeschlossen. |
| **Datum** | 2026-12-28 (P7A.9.22) |
| **Geltungsbereich** | Code-Erstellung, Build, Test, Vorschau |
| **Grund** | Mandantentrennung ohne Produktionszugriff |
| **Konsequenz** | Kein DB-Zugriff (auch nicht eigene Projektdatenbank); QA + Vorschau getrennter Web-Origin; Last-Trennung Erstellung/Plattform; ein Dev-Slot (Planwert); Nachweise P8/P9 offen; Ausweich bei Last ohne Beschaffung |
| **Relevante Alternativen** | Daytona — **nachrangig**; je-Kunde-Server — **verworfen** |
| **Abgrenzungen** | [DEC-P7A-9-1-001](#dec-p7a-9-1-001); OQ-01 Hosting noch offen |
| **Offene Details** | KVM-Größe, gemeinsamer Produktiv-VPS, Playwright auf VPS |
| **Quelle** | [P7A.9.22](../concept/P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers) |

## DEC-P7A-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — risikobasierte Sicherheitsprüftiefe nach [P0B.15](../foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci) je Werkzeug, Version, Aufgabe, Eingabe und Berechtigung; LOW/MEDIUM/HIGH mit Beispielzuordnung |
| **Datum** | 2026-12-28 (P7A.10.1) |
| **Geltungsbereich** | Externe Werkzeuge und Integrationspfade in P7A; Ausführungssicherheit (getrennt von Lizenzfarbe P7A.2) |
| **Grund** | Schutz ohne zusätzliche Sicherheitsplattform oder Dauerrolle |
| **Konsequenz** | Re-Evaluation bei neuen Skripten/Zugriffen; fremde Webanweisungen ändern keine Rechte; KI-Wege P7A.9.19/P7.18/Audit 02; P7A.9.22 unverändert; Einzelsperre Werkzeuge; PF-P7A-39 **GEPLANT** |
| **Relevante Alternativen** | Permanenter Sicherheitsagent / neue Plattform — **verworfen** |
| **Abgrenzungen** | P0B.7/P6 Berechtigungen; P7B Nachweise |
| **Offene Details** | Konkrete Freigaben je HIGH-Einsatz vor Produktivbetrieb |
| **Quelle** | [P7A.10.1](../concept/P7A-Evaluierung.md#p7a101--sicherheit) |

## DEC-P7A-10-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-10-002 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Angepasste Variante C** — Datenminimierung mit Erhalt gestalterischer Qualität; Gateway prüft Datenbedarf, Modell, Anbieter, Region, Aufbewahrung; Platzhalter gezielt |
| **Datum** | 2026-12-28 (P7A.10.2) |
| **Geltungsbereich** | KI-Aufträge, Bild-/Textverarbeitung, Formularnachrichten |
| **Grund** | Schutz und Markentreue ohne pauschale Modellsperre |
| **Konsequenz** | Materialtabelle; OpenRouter Marktstart; kein Modelltraining mit Kundendaten im vorgesehenen Betrieb; ZDR wo nötig; OpenRouter Business Tarifoption; P7B/P12 Nachweise; PF-P7A-40/41 **GEPLANT** |
| **Relevante Alternativen** | Pauschale Geo-Sperre / pauschale Freigabe — **verworfen** |
| **Abgrenzungen** | P0B.3; P7.12; P7A.9.19 |
| **Offene Details** | Modellwege, AV, EU-Bindung — **P7B/P12** |
| **Quelle** | [P7A.10.2](../concept/P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität) |

## DEC-P7A-10-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-10-003 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — gemeinsame geprüfte Technik bei freier Gestaltung; Plattform-, Werkzeug- und Kundenseiten-Qualitätsrahmen |
| **Datum** | 2026-12-28 (P7A.10.3) |
| **Geltungsbereich** | Plattformcode, externe Abhängigkeiten, ausgelieferte Websites |
| **Grund** | Weniger Fehler/Wiederholung bei erhaltener Individualität |
| **Konsequenz** | Kontaktformular-Beispiel; P4.1/P4.3/P4.3.1 unverändert; keine Komponenten-Pflicht; messbarer Nutzen erst P7B; PF-P7A-42 **GEPLANT** |
| **Relevante Alternativen** | Pflicht-Bibliothek / Wiederverwendungsquote — **verworfen** |
| **Abgrenzungen** | P4.11; P4B.8; P7A.9 QA |
| **Offene Details** | P7B Vergleichswerte |
| **Quelle** | [P7A.10.3](../concept/P7A-Evaluierung.md#p7a103--codequalität) |

## DEC-P7A-10-004

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-10-004 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — versionierte gemeinsame Funktionen; kontrollierte Auslieferung und Rollback; getrennte Versionierung Skills/Websites/Sicherungen |
| **Datum** | 2026-12-28 (P7A.10.4) |
| **Geltungsbereich** | Shared-Funktionen, Updates, Wiederherstellung P4.12 |
| **Grund** | Updates ohne Verlust von Individualität und Sicherheit |
| **Konsequenz** | Spam-Schutz-Beispiel; keine Garantie einer zentralen Sofortaktualisierung statisch ausgelieferter Dateien; keine Reaktivierung bekannter Lücken beim Zurücksetzen; PF-P7A-43/44 **GEPLANT** (44 = Planungsbeispiel Anbieterwechsel ohne zweite Mailanbindung) |
| **Relevante Alternativen** | Zusätzliche Allzweck-Anbieterplattform — **verworfen** |
| **Abgrenzungen** | P4.12; P4B.11; P8/P9 später |
| **Offene Details** | Verteilung Backend/statische Seite |
| **Quelle** | [P7A.10.4](../concept/P7A-Evaluierung.md#p7a104--wartbarkeit) |

## DEC-P7A-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — hybride Kostenerfassung und Wirtschaftlichkeitsanalyse (direkt + zentral + gekennzeichnete Umlage); keine Doppelzählung wirtschaftlicher Vorgänge |
| **Datum** | 2026-12-29 (P7A.11.1) |
| **Geltungsbereich** | Unternehmen bis Einzelwebsite; Master-Admin-Auswertung (**P10** Planung) |
| **Grund** | KI- und Infrastrukturkosten sichtbar; unterschiedliche Website-Ergebnisse im gleichen Tarif erklärbar |
| **Konsequenz** | Dashboard + separate Seite „Wirtschaftlichkeit & Kosten“; P2.3/P2.10/P7.9 unverändert; Hochrechnung **zurückgestellt** (P7B/P13); PF-P7A-45/46 **GEPLANT** |
| **Relevante Alternativen** | Vollkostenrechnung / zweite Finanzplattform — **verworfen** |
| **Abgrenzungen** | P11 Abrechnung; P13 Szenarien später |
| **Offene Details** | MRR vs. Umsatz vs. Zahlungseingang; KPI-Definitionen mit P10/P11/P13 |
| **Quelle** | [P7A.11.1](../concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) |

## DEC-P7A-11-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-11-002 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Kosten **je KI-Aufruf** (technischer Versuch) über Gateway; zusätzlich je erfolgreicher Aufgabe gemäß P7.10 |
| **Datum** | 2026-12-29 (P7A.11.2) |
| **Geltungsbereich** | Produktive, Akquise- und Testaufrufe |
| **Grund** | Fehlversuche und Wiederholungen sichtbar ohne Doppelbelastung des Kunden |
| **Konsequenz** | Reservierung≠Verbrauch; Doppelmeldungen ohne Kostenerhöhung; nur Metadaten für Kostenanalyse; Audit 02; PF-P7A-47/48 **GEPLANT** |
| **Relevante Alternativen** | Prompt-Speicherung für Auswertung — **verworfen** |
| **Abgrenzungen** | P0B.13; P7.7–10; P7A.9.20 |
| **Offene Details** | Fehlende Messwerte in Auswertung |
| **Quelle** | [P7A.11.2](../concept/P7A-Evaluierung.md#p7a112--kosten-je-ki-aufruf) |

## DEC-P7A-11-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-11-003 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Verbrauch und Kosten **je Werkzeug** mit wenigen Messgrößen zum Start |
| **Datum** | 2026-12-29 (P7A.11.3) |
| **Geltungsbereich** | QA, Bilder, Analytics, SEO, Tests, Mail, Developer-Umgebungen |
| **Grund** | Nutzung erklären ohne Doppelzählung von Gateway-KI |
| **Konsequenz** | Illustrationstabelle; keine Beschaffungsfreigabe; Umlage wenn nötig; PF-P7A-49/50 **GEPLANT** |
| **Relevante Alternativen** | Sekundengenaue Gesamtabrechnung — **zurückgestellt** |
| **Abgrenzungen** | P7A.11.2 Gateway; Resend Vormerkung P9 |
| **Offene Details** | Detailtiefe je Werkzeug bei Bedarf |
| **Quelle** | [P7A.11.3](../concept/P7A-Evaluierung.md#p7a113--verbrauch-und-kosten-je-werkzeug) |

## DEC-P7A-11-004

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-11-004 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Ausbau nur bei technisch/wirtschaftlich begründetem Engpass; **Owner-Freigabe** jede Kapazitätserweiterung |
| **Datum** | 2026-12-29 (P7A.11.4) |
| **Geltungsbereich** | Infrastruktur, Dev-Slots, Auslastung |
| **Grund** | Live-Schutz ohne Auto-Scale und ohne Qualitätsabsenkung |
| **Konsequenz** | Empfehlung im Master Admin; P7A.9.22-Richtung erhalten; keine neuen Schwellen; PF-P7A-51/52 **GEPLANT** |
| **Relevante Alternativen** | Automatische Buchung/Erweiterung — **verworfen** |
| **Abgrenzungen** | P8 Cloudflare-Option; OQ-01 Hosting offen |
| **Offene Details** | Topologie, gemeinsamer Produktiv-VPS |
| **Quelle** | [P7A.11.4](../concept/P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) |

---

## DEC-P7A-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Erweiterte Variante C** — MIA: Beratung, Einwandbehandlung, bedarfsgerechte Skills/Modellklassen; Übergaben unterscheidbar |
| **Datum** | 2026-12-29 (P7A.12.1) |
| **Geltungsbereich** | MIA, Akquise, Support |
| **Grund** | Professioneller erster Eindruck ohne Überladung jeder Unterhaltung mit Design-/Dev-Inhalten |
| **Konsequenz** | Preise/Kontingente aus Backend; P7B-Vergleich Modell/Skills; PF-P7A-53/54 **GEPLANT** |
| **Relevante Alternativen** | Minimale FAQ-MIA — **verworfen** |
| **Abgrenzungen** | [P6.2](../concept/P6-KI-Rollen.md), [P6.5](../concept/P6-KI-Rollen.md), [P6.10](../concept/P6-KI-Rollen.md) |
| **Offene Details** | Konkrete Modellzuordnung je Gesprächstyp → P7B |
| **Quelle** | [P7A.12.1](../concept/P7A-Evaluierung.md#p7a121--mia) |

---

## DEC-P7A-12-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-002 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Art Director: ein Research Brief, drei getrennte kreative Kontexte/Creative Briefs |
| **Datum** | 2026-12-29 (P7A.12.2) |
| **Geltungsbereich** | Akquise, Vorschau, Recherche |
| **Grund** | Eigenständige Entwürfe ohne dreifache Dauerrecherche |
| **Konsequenz** | Drei Startseitenentwürfe; QA auf Eigenständigkeit; P7B-Vergleich Ausarbeitung; PF-P7A-55/56 **GEPLANT** |
| **Relevante Alternativen** | Der gemeinsame kreative Kontext für alle drei Leitideen bleibt als Vergleichsvariante in P7B vorgesehen. Bevorzugte Planung sind drei getrennte kreative Kontexte bei einer Rolle. |
| **Abgrenzungen** | [P4.7.1](../concept/P4-Website-Engine.md), [P7A.9.4](../concept/P7A-Evaluierung.md) |
| **Offene Details** | Taste/imagegen-Kombinationen → P7B |
| **Quelle** | [P7A.12.2](../concept/P7A-Evaluierung.md#p7a122--art-director) |

---

## DEC-P7A-12-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-003 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Content-Funktion: Vorschautexte je Richtung; Vollproduktion erst nach Auswahl, verbindlicher Bestellung und Zahlungsmittelprüfung |
| **Datum** | 2026-12-29 (P7A.12.3) |
| **Geltungsbereich** | Texte, Lokalisierung, SEO-Inhalte |
| **Grund** | Überzeugende Vorschau ohne dreifache Vollproduktion |
| **Konsequenz** | Content Brief durch Art Director; [P7A.9.18](../concept/P7A-Evaluierung.md); P7B mit/ohne eigene Rolle; PF-P7A-57/58 **GEPLANT** |
| **Relevante Alternativen** | Volltexte bereits in Akquise — **verworfen** |
| **Abgrenzungen** | OQ-24 fünfte Rolle offen |
| **Offene Details** | Organisationsform Content Specialist → P7B |
| **Quelle** | [P7A.12.3](../concept/P7A-Evaluierung.md#p7a123--content-funktion) |

---

## DEC-P7A-12-004

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-004 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Website Developer: eigenständige Unterseiten; Art Director bei besonderem Gestaltungsbedarf |
| **Datum** | 2026-12-29 (P7A.12.4) |
| **Geltungsbereich** | Erstellung, Änderungen, Technik |
| **Grund** | Effizienz ohne Qualitätsverlust; keine Bildserie je Unterseite |
| **Konsequenz** | [P7A.9.22](../concept/P7A-Evaluierung.md); Selbstprüfung ≠ QA-Freigabe; PF-P7A-59/60 **GEPLANT** |
| **Relevante Alternativen** | Jede Unterseite durch Art Director — **verworfen** als Standard |
| **Abgrenzungen** | [P4.7.1](../concept/P4-Website-Engine.md), [P5.6](../concept/P5-Aenderungen.md) |
| **Offene Details** | Libraries.dev-Einsatz → P7B |
| **Quelle** | [P7A.12.4](../concept/P7A-Evaluierung.md#p7a124--website-developer) |

---

## DEC-P7A-12-005

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-005 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Unabhängige QA: Werkzeugmix, Befundbündelung, Eskalation ohne Selbstheilung |
| **Datum** | 2026-12-29 (P7A.12.5) |
| **Geltungsbereich** | Qualität, Freigabe, Korrekturen |
| **Grund** | Treue zum Auftrag ohne Geschmacksvereinheitlichung |
| **Konsequenz** | [P4.11](../concept/P4-Website-Engine.md), [P4B.9](../concept/P4B-Skills.md), [P6.9](../concept/P6-KI-Rollen.md); PF-P7A-61/62 **GEPLANT** |
| **Relevante Alternativen** | Nur Lighthouse — **verworfen** |
| **Abgrenzungen** | P7A.9-Prüfhilfen Kandidaten, nicht Pflicht je Änderung |
| **Offene Details** | Schwellen/Gewichtung automatischer Checks → P7B/P10 |
| **Quelle** | [P7A.12.5](../concept/P7A-Evaluierung.md#p7a125--unabhängige-qualitätssicherung) |

---

## DEC-P7A-12-006

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-12-006 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Backend-Playbooks; Master Admin: **aktives Playbook in voller Tiefe** und **Auftragsausführung** im AI Center einsehbar (geplant) |
| **Datum** | 2026-12-29 (P7A.12.6) |
| **Geltungsbereich** | Playbooks, AI Center, Versionen |
| **Grund** | Betriebstransparenz ohne zweiten Editor oder fingierte Daten |
| **Konsequenz** | 16-Schritt-Beispiel „Website erstellen“; [P4B.5/6/11/14](../concept/P4B-Skills.md), [P6.10](../concept/P6-KI-Rollen.md); UI P10; PF-P7A-63–66 **GEPLANT** |
| **Relevante Alternativen** | Nur Auftragsliste ohne Playbooktiefe — **verworfen** |
| **Abgrenzungen** | Keine Bearbeitung in UI; Kosten ohne Rohdaten-Doppelbestand ([P7A.11](../concept/P7A-Evaluierung.md)) |
| **Offene Details** | Navigation, Gestaltung P10 |
| **Quelle** | [P7A.12.6](../concept/P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin) |

---

## DEC-P7A-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — gemeinsame geprüfte Originalgrundlage für Wissens-/Kreativskills; MAGICKS-Ergänzungen getrennt; rollenbezogene Ausschnitte |
| **Datum** | 2026-12-29 (P7A.13.1) |
| **Geltungsbereich** | Externe Skills, Taste, Rollen |
| **Grund** | Ein Vergleichspunkt pro Originalversion ohne Pflege von Rollenkopien |
| **Konsequenz** | [P4B.3/4](../concept/P4B-Skills.md), [P7A.12](../concept/P7A-Evaluierung.md); PF-P7A-67/68 **GEPLANT**; kein Abruf/Kopie in diesem PR |
| **Relevante Alternativen** | Getrennte Vollkopien je Rolle — **verworfen** |
| **Abgrenzungen** | OQ-24; Lizenzfreigabe OQ-18 |
| **Offene Details** | Konkrete Extended-/Native-Zuordnung je Kandidat → P7A.14/P7B |
| **Quelle** | [P7A.13.1](../concept/P7A-Evaluierung.md#p7a131--wissens--und-kreativskills) |

---

## DEC-P7A-13-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-002 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — technische Werkzeuge nach Aufgabe, Last und Risiko; Bibliotheken in isolierten Prozessen wo passend |
| **Datum** | 2026-12-29 (P7A.13.2) |
| **Geltungsbereich** | Integration, Infrastruktur-Richtung |
| **Grund** | Schutz Live-Betrieb und Mandantentrennung ohne Server je Werkzeug |
| **Konsequenz** | Tabelle Sharp–DataForSEO; [P7A.9.22](../concept/P7A-Evaluierung.md), [P7A.11](../concept/P7A-Evaluierung.md); PF-P7A-69/70 **GEPLANT** |
| **Relevante Alternativen** | Dauerprozesse für alle Hilfen — **verworfen** |
| **Abgrenzungen** | P8/P9/P14 Hosting; keine Installationsfreigabe |
| **Offene Details** | Isolationsnachweise VPS |
| **Quelle** | [P7A.13.2](../concept/P7A-Evaluierung.md#p7a132--technische-werkzeuge) |

---

## DEC-P7A-13-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-003 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — austauschbare Funktionen über schlanke Schnittstellen; Playbooks fachlich stabil |
| **Datum** | 2026-12-29 (P7A.13.3) |
| **Geltungsbereich** | Recherche, QA, Bild, API-Anbindungen |
| **Grund** | Wechsel ohne Playbook-Umschreibung; kein Integrationsframework |
| **Konsequenz** | AI Center Ist-Werkzeug + Version [P7A.12.6](../concept/P7A-Evaluierung.md); PF-P7A-71/72 **GEPLANT** |
| **Relevante Alternativen** | Universelle iPaaS-Schicht — **verworfen** |
| **Abgrenzungen** | Gleichwertigkeit vor Austausch Pflicht |
| **Offene Details** | Schnittstellengrenzen je Werkzeug → P7B |
| **Quelle** | [P7A.13.3](../concept/P7A-Evaluierung.md#p7a133--austauschbare-funktionen) |

---

## DEC-P7A-13-004

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-004 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Updates/Versionswechsel: laufender Auftrag behält Fassung; Sicherheitssperre; AI-Center-Versionsansicht geplant |
| **Datum** | 2026-12-29 (P7A.13.4) |
| **Geltungsbereich** | Skills, Playbooks, Websites |
| **Grund** | Stabilität und nachvollziehbare Historie ohne Auto-Neubau |
| **Konsequenz** | [P4B.11](../concept/P4B-Skills.md), P10-UI offen; PF-P7A-73–75 **GEPLANT** |
| **Relevante Alternativen** | Sofortiges Rollout neuer Skill-Version auf alle Aufträge — **verworfen** |
| **Abgrenzungen** | Kein Auto-Testsieger; kein zweiter Editor |
| **Offene Details** | Update-Ermittlung ohne Abrufdienst |
| **Quelle** | [P7A.13.4](../concept/P7A-Evaluierung.md#p7a134--updates-und-versionswechsel) |

---

## DEC-P7A-13-005

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-005 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — Ausfall/Wiederaufnahme nach Pflicht/Optional; Audit-02-Ausnahme deaktiviert |
| **Datum** | 2026-12-29 (P7A.13.5) |
| **Geltungsbereich** | Betrieb, QA, Gateway |
| **Grund** | Kein Qualitätsverlust und keine Doppelbelastung bei Unsicherheit |
| **Konsequenz** | [P6.12](../concept/P6-KI-Rollen.md), [P7.18](../concept/P7-Modelle-und-Kosten.md); PF-P7A-76–78 **GEPLANT** |
| **Relevante Alternativen** | Pauschaler Zweitanbieter — **verworfen** |
| **Abgrenzungen** | Externe Wirkungen von Audit-02 ausgeschlossen |
| **Offene Details** | Schwellen Eskalation P10 |
| **Quelle** | [P7A.13.5](../concept/P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme) |

---

## DEC-P7A-13-006

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-13-006 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | **Variante C** — vollständige Inventar-Einordnung **01–53 + Z** mit Strategie und Prüfstatus getrennt |
| **Datum** | 2026-12-29 (P7A.13.6) |
| **Geltungsbereich** | Inventar, Integrationsplanung |
| **Grund** | Einheitliche Lesart ohne zweite Lizenzliste; keine pauschale Produktivfreigabe |
| **Konsequenz** | [Einordnungstabelle](../concept/P7A-Evaluierung.md#inventar--übernahmestrategie-und-prüfstatus-p7a136); PF-P7A-79/80 **GEPLANT**; Testkandidaten → [P7A.14](../concept/P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung) |
| **Relevante Alternativen** | 54 Einzelbeschlüsse — **nicht** beschlossen |
| **Abgrenzungen** | OQ-18; Lizenzfarben unverändert |
| **Offene Details** | Vertiefte Planung nur für relevante Bestandteile |
| **Quelle** | [P7A.13.6](../concept/P7A-Evaluierung.md#p7a136--einordnung-des-inventars) |

---


## DEC-P7A-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Variante C zur Priorisierung. MIA hat höchste Priorität. Jede kostenpflichtige Prüfung braucht eine konkrete Entscheidungsfrage. |
| **Datum** | 2026-12-29 (P7A.14.1) |
| **Geltungsbereich** | Evaluierung, Test Studio |
| **Grund** | Zentrale Fähigkeiten zuerst prüfen und Zusatzaufwand begründen. |
| **Konsequenz** | [P7A.14.1](../concept/P7A-Evaluierung.md#p7a141--priorisierung); PF-P7A-81/82 **GEPLANT** |
| **Relevante Alternativen** | Kernvergleich, gezielter Zusatzvergleich oder Reserve nach Bedarf. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Reihenfolge einzelner freigegebener Vergleiche. |
| **Quelle** | [P7A.14.1](../concept/P7A-Evaluierung.md#p7a141--priorisierung) |

---
## DEC-P7A-14-002

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-002 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | M1–M4 blind bei gleicher Faktenbasis vergleichen. M1/M2 und M3/M4 prüfen Beratungshilfen, M2/M4 die Modellklasse. |
| **Datum** | 2026-12-29 (P7A.14.2) |
| **Geltungsbereich** | MIA, Akquise |
| **Grund** | Den Beitrag der Beratungshilfen von der Modellleistung unterscheiden. |
| **Konsequenz** | [P7A.14.2](../concept/P7A-Evaluierung.md#p7a142--mia); PF-P7A-83/84 **GEPLANT** |
| **Relevante Alternativen** | Standard und Premium jeweils mit oder ohne zusätzliche Beratungshilfen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Modelle, genaue Gewichtung und Testbudget. |
| **Quelle** | [P7A.14.2](../concept/P7A-Evaluierung.md#p7a142--mia) |

---
## DEC-P7A-14-003

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-003 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | R1–R3 vergleichen. R3 mit gezielter Vertiefung ist bevorzugt. R4 bleibt bedingt und unter Lizenzvorbehalt. |
| **Datum** | 2026-12-29 (P7A.14.3) |
| **Geltungsbereich** | Art Director, Recherche |
| **Grund** | Rechercheaufwand und gestiegene Belegqualität je Fragestellung messen. |
| **Konsequenz** | [P7A.14.3](../concept/P7A-Evaluierung.md#p7a143--unternehmens--und-branchenrecherche); PF-P7A-85/86 **GEPLANT** |
| **Relevante Alternativen** | Native Suche, GPT Researcher oder beides. Firecrawl ergänzt schwer lesbare Quellen bei Bedarf. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Nachweis des Mehrwerts und Prüfung der betroffenen Lizenzen. |
| **Quelle** | [P7A.14.3](../concept/P7A-Evaluierung.md#p7a143--unternehmens--und-branchenrecherche) |

---
## DEC-P7A-14-004

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-004 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | T1–T4 blind vergleichen. T2 mit Taste 2.6 ist bevorzugt. Die zwei stärksten Ansätze können in einer weiteren Branche verglichen werden. |
| **Datum** | 2026-12-29 (P7A.14.4) |
| **Geltungsbereich** | Art Director |
| **Grund** | Markentreue und Eigenständigkeit auch bei einem Branchenwechsel beurteilen. |
| **Konsequenz** | [P7A.14.4](../concept/P7A-Evaluierung.md#p7a144--art-direction); PF-P7A-87/88 **GEPLANT** |
| **Relevante Alternativen** | MAGICKS allein oder mit jeweils einer der drei Designanleitungen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Ergebnisse je Anleitung und Branche. |
| **Quelle** | [P7A.14.4](../concept/P7A-Evaluierung.md#p7a144--art-direction) |

---
## DEC-P7A-14-005

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-005 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Kreativkontexte A/B vergleichen. B mit drei getrennten Kontexten ist bevorzugt. MIA bietet Stilberatung an, die Kundenauswahl ist freiwillig. |
| **Datum** | 2026-12-29 (P7A.14.5) |
| **Geltungsbereich** | MIA, Art Director, Designprofil |
| **Grund** | Unterschiedliche Leitideen mit denselben bestätigten Kundenvorgaben ermöglichen. |
| **Konsequenz** | [P7A.14.5](../concept/P7A-Evaluierung.md#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung); PF-P7A-89–92 **GEPLANT** |
| **Relevante Alternativen** | A gemeinsam oder B getrennt. Eine Stilprobe betrifft genau eine Richtung, Ausschlüsse alle drei. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Qualitätsgewinn, Kontextverbrauch und Aufwand im Vergleich. |
| **Quelle** | [P7A.14.5](../concept/P7A-Evaluierung.md#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung) |

---
## DEC-P7A-14-006

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-006 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Content-Fähigkeit in allen Varianten. C mit bedarfsweiser Zuschaltung eines Content Specialist ist bevorzugter Testkandidat. |
| **Datum** | 2026-12-29 (P7A.14.6) |
| **Geltungsbereich** | Content, Art Director |
| **Grund** | Mehrwert der eigenen Rolle für einfache und komplexe Fälle ermitteln. |
| **Konsequenz** | [P7A.14.6](../concept/P7A-Evaluierung.md#p7a146--content-specialist); PF-P7A-93/94 **GEPLANT** |
| **Relevante Alternativen** | A geteilte Aufgabe, B eigene Rolle, C Zuschaltung nach Umfang und Komplexität. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | OQ-24 bleibt bis zur Auswertung offen. |
| **Quelle** | [P7A.14.6](../concept/P7A-Evaluierung.md#p7a146--content-specialist) |

---
## DEC-P7A-14-007

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-007 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Erst Bildanweisungen A/B/C vergleichen, bevorzugt C mit imagegen-skills und individuellem Creative Brief. Danach gesondert geeignete Bildmodelle vergleichen. |
| **Datum** | 2026-12-29 (P7A.14.7) |
| **Geltungsbereich** | Bildproduktion |
| **Grund** | Einfluss der Anweisungen und der Modelle getrennt bewerten. |
| **Konsequenz** | [P7A.14.7](../concept/P7A-Evaluierung.md#p7a147--bildgenerierung); PF-P7A-95/96 **GEPLANT** |
| **Relevante Alternativen** | Direkte Anweisungen, Skill allein oder Skill mit Brief. Geeignete Google- und OpenAI-Modelle je Einsatzfall prüfen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Eignung, Rechte und Modellwahl je Anwendungsfall. |
| **Quelle** | [P7A.14.7](../concept/P7A-Evaluierung.md#p7a147--bildgenerierung) |

---
## DEC-P7A-14-008

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-008 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Bis zu 18 Ansichten bei gleichem Kundenumfang. C mit sechs Gesamtbildern und gezielter Nacharbeit ist bevorzugter Testkandidat. |
| **Datum** | 2026-12-29 (P7A.14.8) |
| **Geltungsbereich** | Vorschau P4.7.1 |
| **Grund** | Schärfe, Konsistenz und Kosten je vollständiger Vorschau vergleichen. |
| **Konsequenz** | [P7A.14.8](../concept/P7A-Evaluierung.md#p7a148--website-vorschau); PF-P7A-97/98 **GEPLANT** |
| **Relevante Alternativen** | A sechs Gesamtbilder aufteilen, B 18 Abschnitte einzeln erzeugen, C nur bei belegtem Mangel nacharbeiten. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | OQ-09 zu Modellwahl und Kosten bleibt offen. |
| **Quelle** | [P7A.14.8](../concept/P7A-Evaluierung.md#p7a148--website-vorschau) |

---
## DEC-P7A-14-009

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-009 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Modelleinsatz des Developers vergleichen. C mit Premium für Anspruchsvolles und Standard für einfache Modellaufgaben ist bevorzugt. |
| **Datum** | 2026-12-29 (P7A.14.9) |
| **Geltungsbereich** | Developer, P7A.9.22 |
| **Grund** | Qualität und Nacharbeit je Aufgabe und Modellklasse messen. |
| **Konsequenz** | [P7A.14.9](../concept/P7A-Evaluierung.md#p7a149--website-developer); PF-P7A-99/100 **GEPLANT** |
| **Relevante Alternativen** | A Standard, B Premium, C aufgabenbezogen. Regelbasierte Änderungen erhalten. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Tatsächliche Qualität und Kosten pro Aufgabe. |
| **Quelle** | [P7A.14.9](../concept/P7A-Evaluierung.md#p7a149--website-developer) |

---
## DEC-P7A-14-010

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-010 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | C mit ergänzender KI nach Risiko und Komplexität ist bevorzugt. Die unabhängige Freigabe bleibt verbindlich. |
| **Datum** | 2026-12-29 (P7A.14.10) |
| **Geltungsbereich** | QA P6.9 |
| **Grund** | Übersehene Fehler, Fehlalarme und Aufwand bei gleichen technischen Prüfungen vergleichen. |
| **Konsequenz** | [P7A.14.10](../concept/P7A-Evaluierung.md#p7a1410--unabhängige-qualitätssicherung); PF-P7A-101/102 **GEPLANT** |
| **Relevante Alternativen** | A gleiches Modell in getrenntem Kontext, B anderes geeignetes Modell, C risikogerecht. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Erkennungsqualität und Prüfaufwand je Verfahren. |
| **Quelle** | [P7A.14.10](../concept/P7A-Evaluierung.md#p7a1410--unabhängige-qualitätssicherung) |

---
## DEC-P7A-14-011

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-011 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | C mit Übersetzung nach Textkomplexität ist bevorzugt. Alle drei Varianten nutzen eine unabhängige Premiumgegenprüfung. |
| **Datum** | 2026-12-29 (P7A.14.11) |
| **Geltungsbereich** | Sprachen P7A.9.18 |
| **Grund** | Sprachqualität und verbleibende Fehler je Text und Sprache ermitteln. |
| **Konsequenz** | [P7A.14.11](../concept/P7A-Evaluierung.md#p7a1411--übersetzung); PF-P7A-103/104 **GEPLANT** |
| **Relevante Alternativen** | A Standard, B Premium mit anderem Premiummodell zur Prüfung, C nach Komplexität. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Modellversionen und Messwerte. Freigaberegeln nach P7A.9.18 bleiben verbindlich. |
| **Quelle** | [P7A.14.11](../concept/P7A-Evaluierung.md#p7a1411--übersetzung) |

---
## DEC-P7A-14-012

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-012 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Sechs Störfälle zuerst simulieren. Gezielte reale Aufrufe erfordern eine gesonderte Budgetfreigabe. |
| **Datum** | 2026-12-29 (P7A.14.12) |
| **Geltungsbereich** | Gateway P7.18 |
| **Grund** | Fehlerbehandlung, Kostenstatus und Wiederaufnahme ohne doppelte Wirkung beurteilen. |
| **Konsequenz** | [P7A.14.12](../concept/P7A-Evaluierung.md#p7a1412--ai-gateway-und-ausfallsicherheit); PF-P7A-105/106 **GEPLANT** |
| **Relevante Alternativen** | Simulation der Schutzregeln und nachgelagerter Realnachweis des Anbieterverhaltens. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | OQ-25 für verbleibende Nachweise. Ausnahme aus Audit 02 deaktiviert. |
| **Quelle** | [P7A.14.12](../concept/P7A-Evaluierung.md#p7a1412--ai-gateway-und-ausfallsicherheit) |

---
## DEC-P7A-14-013

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-013 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Drei freiwillige fiktive Kundenprojekte für Handwerksbetrieb, Fahrzeugvermietung und Luxushotel mit simulierten Bestellungen. |
| **Datum** | 2026-12-29 (P7A.14.13) |
| **Geltungsbereich** | Test Studio |
| **Grund** | Zusammenspiel und Ist-Kosten je Projekt ohne Kundenwirkung nachvollziehen. |
| **Konsequenz** | [P7A.14.13](../concept/P7A-Evaluierung.md#p7a1413--drei-freiwillige-praxistests); PF-P7A-107/108 **GEPLANT** |
| **Relevante Alternativen** | Praxisprojekte ergänzen Einzelvergleiche und bleiben einzeln überspringbar. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Messwerte für P13. Keine pauschale Hochrechnung oder öffentliche Veröffentlichung. |
| **Quelle** | [P7A.14.13](../concept/P7A-Evaluierung.md#p7a1413--drei-freiwillige-praxistests) |

---
## DEC-P7A-14-014

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7A-14-014 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Fünf freiwillige Teststufen. Vergleichbare Praxisprojekte einmal auf die Zehnerstufe anrechnen. Jede Erweiterung gesondert entscheiden. |
| **Datum** | 2026-12-29 (P7A.14.14) |
| **Geltungsbereich** | Test Studio, P13 |
| **Grund** | Vergleichswerte ohne Doppelzählung, automatische Ausweitung oder Auftragsblockade sammeln. |
| **Konsequenz** | [P7A.14.14](../concept/P7A-Evaluierung.md#p7a1414--testumfang-und-reihenfolge); PF-P7A-109/110 **GEPLANT** |
| **Relevante Alternativen** | Stufen überspringen, verschieben oder bei Bedarf auf insgesamt 10, 30, 50 oder 100 Websites erweitern. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe in diesem PR |
| **Offene Details** | Umfang und Budget je Freigabe. OQ-22 offen. Keine automatische Produktivaktivierung. |
| **Quelle** | [P7A.14.14](../concept/P7A-Evaluierung.md#p7a1414--testumfang-und-reihenfolge) |

---
## DEC-P7B-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Automatische Prüfung und freiwillige persönliche Bewertung getrennt zeigen. Bei Blindvergleichen die Identität erst nach dem eigenen Urteil auflösen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.1) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Technischer Befund und persönliche Einschätzung beantworten verschiedene Fragen. |
| **Konsequenz** | Fehlende persönliche Noten offenlassen und eigene Anmerkungen separat führen. [P7B.1](../concept/P7B-Testlabor.md#p7b1--bewertung-im-testlabor) · PF-P7B-01 **GEPLANT** · Bezug P4B.12 |
| **Relevante Alternativen** | Technische Prüfungen, bei Bedarf budgetierte KI und freiwilliges persönliches Urteil. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Welche Ergebnisse und persönlichen Bewertungen je Lauf vorliegen. |
| **Quelle** | [P7B.1](../concept/P7B-Testlabor.md#p7b1--bewertung-im-testlabor) |

---
## DEC-P7B-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Anwendbare Kriterien je Bewertungsart gleich gewichten. Der einfache Mittelwert dient der Orientierung. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.2) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Unbelegte Gewichte könnten Schwächen verdecken und die Vergleichbarkeit verringern. |
| **Konsequenz** | Einzelwerte, kritische Fehler, Kosten und Dauer getrennt zeigen. [P7B.2](../concept/P7B-Testlabor.md#p7b2--gleiche-gewichtung) · PF-P7B-02 **GEPLANT** · Bezug P4B.12 |
| **Relevante Alternativen** | Eine Prozentgewichtung und entsprechende Regler entfallen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Die tatsächlich bewertbaren Kriterien je Aufgabe. |
| **Quelle** | [P7B.2](../concept/P7B-Testlabor.md#p7b2--gleiche-gewichtung) |

---
## DEC-P7B-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Je Kriterium ein bis fünf Sterne vergeben. Die KI begründet ihr Urteil und nennt bei Schwächen eine Verbesserung. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.3) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Eine gemeinsame Skala macht unterschiedliche Urteile nachvollziehbar. |
| **Konsequenz** | Nicht beurteilbare Kriterien auslassen. Ohne gültigen Wert bleibt das Mittel ausstehend. [P7B.3](../concept/P7B-Testlabor.md#p7b3--einheitliche-bewertungsskala) · PF-P7B-03 **GEPLANT** · Bezug P4B.12 |
| **Relevante Alternativen** | Keine weitere Variante festgelegt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Die konkreten Bewertungen und Begründungen je Lauf. |
| **Quelle** | [P7B.3](../concept/P7B-Testlabor.md#p7b3--einheitliche-bewertungsskala) |

---
## DEC-P7B-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Fehler als leicht, schwer oder kritisch einstufen. Ein bestätigter kritischer Fehler lässt den Lauf unabhängig vom Mittelwert durchfallen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.4) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Ein guter Gesamteindruck kann mit einer unbrauchbaren Kernfunktion einhergehen. |
| **Konsequenz** | Mängel und Korrekturhinweise zeigen. Ein Fehllauf sperrt das Modell oder den Skill nicht dauerhaft. [P7B.4](../concept/P7B-Testlabor.md#p7b4--fehlerstufen) · PF-P7B-04 **GEPLANT** · Bezug P6.9 |
| **Relevante Alternativen** | Keine weitere Variante festgelegt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Befunde und Schweregrad im Einzelfall. |
| **Quelle** | [P7B.4](../concept/P7B-Testlabor.md#p7b4--fehlerstufen) |

---
## DEC-P7B-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Wiederholungen bleiben freiwillig. Ein, drei, fünf oder zehn und mehr Läufe sind Orientierungswerte je Fragestellung. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.5) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Die Qualität kann zwischen vergleichbaren Läufen schwanken. |
| **Konsequenz** | Anzahl, Schwankung, Fehlerquote, Zeit und Kosten zeigen. Keine automatische Wiederholung. Wiederholungen zählen nicht als zusätzliche Websites. [P7B.5](../concept/P7B-Testlabor.md#p7b5--freiwillige-wiederholungen) · PF-P7B-05 **GEPLANT** · Bezug P7A.14.14 |
| **Relevante Alternativen** | Ersteindruck, gezielter Vergleich oder vertiefte Untersuchung bei Auffälligkeiten. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Umfang und Budget des jeweiligen Vergleichs. |
| **Quelle** | [P7B.5](../concept/P7B-Testlabor.md#p7b5--freiwillige-wiederholungen) |

---
## DEC-P7B-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Ausgaben vorab schätzen, Unsicherheit zeigen und vor jedem kostenpflichtigen Versand Budget und gegebenenfalls Laufgrenze prüfen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.6) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Auch Fehlversuche und Nacharbeit belasten das Testbudget. |
| **Konsequenz** | Rechtzeitig warnen, bei fehlender Deckung vor dem nächsten kostenpflichtigen Versand pausieren und das Budget nie automatisch erhöhen. [P7B.6](../concept/P7B-Testlabor.md#p7b6--kostenkontrolle-vor-und-während-des-laufs) · PF-P7B-06 **GEPLANT** · Bezug P7A.11.2 |
| **Relevante Alternativen** | Kostenfreie Simulation oder ausdrücklich budgetierter Test mit optionalem Einzellimit. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Konkrete Budgets und verfügbare Schätzgrundlagen. |
| **Quelle** | [P7B.6](../concept/P7B-Testlabor.md#p7b6--kostenkontrolle-vor-und-während-des-laufs) |

---
## DEC-P7B-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Pausieren, fortsetzen, abbrechen, gezielt wiederholen und duplizieren vorsehen. Nur gültige und kompatible Zwischenergebnisse erneut nutzen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.7) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Ein Versuch mit unklarem Ausgang birgt die Gefahr doppelter Arbeit und Kosten. |
| **Konsequenz** | Vor Wiederaufnahme Stand und Berechtigungen prüfen. Unklare Ausgänge sperren und abgleichen. [P7B.7](../concept/P7B-Testlabor.md#p7b7--unterbrechen-und-wiederaufnehmen) · PF-P7B-07 **GEPLANT** · Bezug P7A.13.5 |
| **Relevante Alternativen** | Einzelnen Schritt, ganzen Lauf oder andere Konfiguration am duplizierten Szenario prüfen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Welcher Stand je Auftrag nach der Prüfung weiterverwendbar bleibt. |
| **Quelle** | [P7B.7](../concept/P7B-Testlabor.md#p7b7--unterbrechen-und-wiederaufnehmen) |

---
## DEC-P7B-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Für Testbilder, Testwebsites und Screenshots 90 Tage, für Detailprotokolle 30 Tage als anpassbare Standards vorsehen. Zulässige Kennzahlen und Notizen dauerhaft erhalten. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.8) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Längerfristige Vergleiche brauchen Kennzahlen, während große Dateien Speicher verbrauchen. |
| **Konsequenz** | Bereinigung, manuelles Löschen, Speicherübersicht und Favoriten vorsehen. Löschpflichten gelten auch bei Favoriten. [P7B.8](../concept/P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf) · PF-P7B-08 **GEPLANT** · Bezug P4B.12 |
| **Relevante Alternativen** | Automatische Bereinigung, manuelle Löschung oder zulässige dauerhafte Aufbewahrung ausgewählter Projekte. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | [OQ-22](../OPEN-QUESTIONS.md) bleibt für personenbezogene Daten und Löschdetails in P12 offen. |
| **Quelle** | [P7B.8](../concept/P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf) |

---
## DEC-P7B-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | MIA mit höchster Testpriorität im persönlichen Chat, mit identischen Nachrichten und im dynamischen Gespräch mit einem KI-Testkunden vergleichen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.9) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Festes Skript und dynamischer Verlauf zeigen unterschiedliche Stärken der Beratung. |
| **Konsequenz** | M1–M4 mit gleicher Faktenbasis blind beurteilen. Kosten der Kunden-KI getrennt und einmal erfassen. [P7B.9](../concept/P7B-Testlabor.md#p7b9--drei-gesprächsarten-für-mia) · PF-P7B-09 **GEPLANT** · Bezug P7A.14.2 |
| **Relevante Alternativen** | Standard oder Premium, jeweils mit oder ohne freigegebene Beratungshilfen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Qualitätsbeitrag der Hilfen und Modellklasse je Gesprächssituation. |
| **Quelle** | [P7B.9](../concept/P7B-Testlabor.md#p7b9--drei-gesprächsarten-für-mia) |

---
## DEC-P7B-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Wiederverwendbare fiktive Testkunden mit verdeckten Profilen, begrenzter Gesprächslänge und Ausgaben vorsehen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.10) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | MIA soll Bedarf erfragen und ehrlich beraten können, auch wenn kein Verkauf zustande kommt. |
| **Konsequenz** | Nur besprochene Angaben an MIA geben. Die Bewertung bleibt unabhängig vom Testkunden. [P7B.10](../concept/P7B-Testlabor.md#p7b10--individuelle-ki-testkunden) · PF-P7B-10 **GEPLANT** · Bezug P7A.12.1 |
| **Relevante Alternativen** | Vorgefertigte, selbst angelegte oder zufällig erzeugte Profile. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Konkrete Profile sowie Grenzen je Test. |
| **Quelle** | [P7B.10](../concept/P7B-Testlabor.md#p7b10--individuelle-ki-testkunden) |

---
## DEC-P7B-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Die Übergabe von MIA mit dem Gespräch und bei Simulationen mit dem verdeckten Profil abgleichen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.11) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Missverständnisse können sonst alle nachfolgenden Rollen beeinflussen. |
| **Konsequenz** | Vorgaben, offene Punkte und Vorschläge trennen. Trotz angemessener Nachfrage nicht genannte Fakten führen zu keinem Abzug. [P7B.11](../concept/P7B-Testlabor.md#p7b11--übergabeprüfung-bei-mia) · PF-P7B-11 **GEPLANT** · Bezug P6.10 |
| **Relevante Alternativen** | Keine weitere Variante festgelegt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Ursachen und Auswirkungen einzelner Übergabefehler. |
| **Quelle** | [P7B.11](../concept/P7B-Testlabor.md#p7b11--übergabeprüfung-bei-mia) |

---
## DEC-P7B-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Recherche an bekannten, wenig dokumentierten und fiktiven Unternehmen prüfen. Quellen, Widersprüche und Nutzen des Research Briefs auswerten. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.12) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Namensgleichheit und dünne Quellenlagen begünstigen falsche Zuordnungen. |
| **Konsequenz** | Pro Variante dieselbe Ausgangslage und einen Research Brief für alle drei Richtungen nutzen. [P7B.12](../concept/P7B-Testlabor.md#p7b12--unternehmens--und-branchenrecherche) · PF-P7B-12 **GEPLANT** · Bezug P7A.14.3 |
| **Relevante Alternativen** | R1 native Suche, R2 GPT Researcher, R3 bevorzugt gezielte Vertiefung. R4 mit Firecrawl nur bei Bedarf unter Lizenzvorbehalt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Nutzen der Vertiefung, Kosten und offene Lizenzfragen. |
| **Quelle** | [P7B.12](../concept/P7B-Testlabor.md#p7b12--unternehmens--und-branchenrecherche) |

---
## DEC-P7B-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Jeden Entwurf und die Vielfalt der dreiteiligen Auswahl separat und blind bewerten. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.13) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Drei einzeln gute Entwürfe können sich nur in der Farbe unterscheiden. |
| **Konsequenz** | Den Vergleich T1–T4 von der Frage gemeinsamer oder getrennter Kontexte trennen. Kunden sehen drei Entwürfe. [P7B.13](../concept/P7B-Testlabor.md#p7b13--art-direction-und-vielfalt) · PF-P7B-13 **GEPLANT** · Bezug P7A.14.4 |
| **Relevante Alternativen** | T2 mit Taste 2.6 und beim Kontextvergleich B mit drei getrennten Kontexten sind bevorzugte Testkandidaten. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Qualitäts- und Kostennachweise für die produktive Auswahl gemäß [OQ-09](../OPEN-QUESTIONS.md). |
| **Quelle** | [P7B.13](../concept/P7B-Testlabor.md#p7b13--art-direction-und-vielfalt) |

---
## DEC-P7B-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Die Textarbeit in A/B/C vergleichen. Der Content Brief bleibt beim Art Director. Vier feste Rollen bleiben vorgesehen. Für B und C dieselbe fünfte Rolle zunächst nur im Testlabor einplanen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.14) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Der zusätzliche Nutzen eigener Textarbeit kann von Umfang und Komplexität abhängen. |
| **Konsequenz** | Nach der Auswertung wählt der Owner ausdrücklich eine Variante. Erst danach folgt der separate Architekturabgleich. Freigabe und Aktivierung bleiben eigene Schritte. [P7B.14](../concept/P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte) · PF-P7B-14 **GEPLANT** · Bezug P7A.14.6 |
| **Relevante Alternativen** | A Art Director und Website Developer teilen die Textarbeit, B Content Specialist immer, C nach Bedarf. C bleibt bevorzugter Testkandidat. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | [OQ-24](../OPEN-QUESTIONS.md) bleibt bis zur ausdrücklichen Rollenwahl offen und im Testlabor auffindbar, auch nach Verschieben, Überspringen oder Testabschluss. |
| **Quelle** | [P7B.14](../concept/P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte) |

---
## DEC-P7B-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Je Bildzweck erst die Arbeitsweise am selben Modell prüfen, dann geeignete freigegebene Modelle von Google und OpenAI vergleichen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.15) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Ein Verfahren kann bei Produktfotos und Bildserien unterschiedlich gut funktionieren. |
| **Konsequenz** | Verwendbarkeit einstufen und Fehlversuche sowie Nacharbeit einrechnen. Ohne nutzbares Bild entfällt der Stückpreis. [P7B.15](../concept/P7B-Testlabor.md#p7b15--bildgenerierung) · PF-P7B-15 **GEPLANT** · Bezug P7A.14.7 |
| **Relevante Alternativen** | A direkte Anweisung, B imagegen-skills, C bevorzugt zusätzlich mit individuellem Creative Brief. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Passende Kombination und Kosten je verwendbarem Ergebnis und Zweck. |
| **Quelle** | [P7B.15](../concept/P7B-Testlabor.md#p7b15--bildgenerierung) |

---
## DEC-P7B-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Drei Richtungen für Desktop und Smartphone blind vergleichen. Sechs Darstellungen liefern bis zu 18 Ansichten. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.16) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Übergänge, Lesbarkeit und Konsistenz zwischen Geräten beeinflussen die Wirkung der Vorschau. |
| **Konsequenz** | Gemeinsame Bildbasis im Budget einmal zählen. Freiwilliges Kaufinteresse getrennt von Fachurteil und echter Abschlussquote führen. [P7B.16](../concept/P7B-Testlabor.md#p7b16--website-vorschauen-und-kaufinteresse) · PF-P7B-16 **GEPLANT** · Bezug P7A.14.8 |
| **Relevante Alternativen** | A sechs Gesamtbilder aufteilen, B 18 Abschnitte erzeugen, C bevorzugt nur mangelhafte Teile der Gesamtbilder erneuern. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Nutzen der Nachbesserung nur bei tatsächlich vorliegenden Mängeln beurteilbar. |
| **Quelle** | [P7B.16](../concept/P7B-Testlabor.md#p7b16--website-vorschauen-und-kaufinteresse) |

---
## DEC-P7B-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Die Umsetzung desselben Entwurfs mit gleichen Vorgaben vor und nach unabhängiger QA vergleichen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.17) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Erstqualität und Korrekturaufwand tragen beide zu Qualität und Kosten bei. |
| **Konsequenz** | Entwurf und Website in drei Ansichten vergleichen. Desktop, Tablet und Smartphone interaktiv prüfen. Keine Live-Freigabe durch den Developer. [P7B.17](../concept/P7B-Testlabor.md#p7b17--umsetzung-durch-den-website-developer) · PF-P7B-17 **GEPLANT** · Bezug P7A.14.9 |
| **Relevante Alternativen** | A Standard, B Premium, C bevorzugt abhängig von der Aufgabe. Strukturierte Änderungen möglichst regelbasiert ausführen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Geeigneter Modelleinsatz, Entwurfstreue und Nacharbeit je Aufgabe. |
| **Quelle** | [P7B.17](../concept/P7B-Testlabor.md#p7b17--umsetzung-durch-den-website-developer) |

---
## DEC-P7B-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | QA mit eigenen Prüfkontexten, verdeckten Testfehlern und fehlerfreien Kontrollfällen vergleichen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.18) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Kontrollfälle und bekannte Mängel machen Fehlalarme und übersehene Fehler messbar. |
| **Konsequenz** | Zusatzfunde prüfen, Doppelmeldungen zusammenführen und betroffene Abläufe nachtesten. Kritische Befunde sperren die Freigabe. [P7B.18](../concept/P7B-Testlabor.md#p7b18--unabhängige-qualitätssicherung) · PF-P7B-18 **GEPLANT** · Bezug P7A.14.10 |
| **Relevante Alternativen** | A gleiches geeignetes Modell, B anderes leistungsfähiges Modell, C bevorzugt risikogerechte Werkzeuge und KI. Kein zweiter Anbieter vorgeschrieben. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Erkennungsquote, Fehlalarme, übersehene kritische Fälle und Klärungsaufwand. |
| **Quelle** | [P7B.18](../concept/P7B-Testlabor.md#p7b18--unabhängige-qualitätssicherung) |

---
## DEC-P7B-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Website-Übersetzungen in allen Varianten unabhängig mit Premium direkt an der freigegebenen Quelle gegenprüfen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.19) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Schon eine kleine Auslassung kann Preis oder Leistungszusage verändern. |
| **Konsequenz** | Technik, Sprache und Darstellung prüfen. Höchstens zwei automatische Korrekturrunden. Ungeklärte oder kritische Fälle sperren. Kritische Rechts- und Vertragstexte zusätzlich menschlich freigeben. [P7B.19](../concept/P7B-Testlabor.md#p7b19--übersetzung-und-gegenprüfung) · PF-P7B-19 **GEPLANT** · Bezug P7A.14.11 |
| **Relevante Alternativen** | A Standard, B Premium mit anderem Premiummodell zur Prüfung, C bevorzugt nach Komplexität. Rückübersetzung zur Orientierung. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Erstqualität, verbleibende Fehler und Kosten je Sprache. Die Regeln für MIA-Chats bleiben bestehen. |
| **Quelle** | [P7B.19](../concept/P7B-Testlabor.md#p7b19--übersetzung-und-gegenprüfung) |

---
## DEC-P7B-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Den eigenen Störungssimulator im Testlabor ablehnen. Die sechs technischen Prüffälle aus P7A.14.12 bleiben bestehen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.20) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Betriebsprotokolle ermöglichen die Auswertung realer Vorfälle ohne zusätzliche Bedienelemente. |
| **Konsequenz** | Fehlende Nachweise bleiben offen. Kein automatischer Anbieterwechsel und keine Wiederholung auf Verdacht. Die Ausnahme aus Audit 02 bleibt deaktiviert. [P7B.20](../concept/P7B-Testlabor.md#p7b20--ausfälle-und-betriebserfahrung) · PF-P7B-20 **GEPLANT** · Bezug P7A.14.12 |
| **Relevante Alternativen** | Betriebserfahrung und die bereits vorgesehene kostenfreie technische Simulation ohne eigene Oberfläche. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | [OQ-25](../OPEN-QUESTIONS.md) bleibt für Routing, Nachweise, Direktwege und das Verhalten bei Totalausfall offen. |
| **Quelle** | [P7B.20](../concept/P7B-Testlabor.md#p7b20--ausfälle-und-betriebserfahrung) |

---
## DEC-P7B-21-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-21-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Drei freiwillige Praxistests mit Handwerksbetrieb, Fahrzeugvermietung und Luxushotel nach bestehendem Playbook planen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.21) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Die Beispiele decken unterschiedlich anspruchsvolle Kundenreisen ab. |
| **Konsequenz** | Nur die gewählte Richtung nach simulierter Bestellung und Zahlungsmittelprüfung vollständig ausarbeiten. Kundenwirkung ausschließen und echte Testausgaben separat ausweisen. [P7B.21](../concept/P7B-Testlabor.md#p7b21--vollständige-praxistests) · PF-P7B-21 **GEPLANT** · Bezug P7A.14.13 |
| **Relevante Alternativen** | Owner oder begrenzter KI-Testkunde übernimmt die Kundenentscheidungen. Menschliche Pflichtfreigaben bleiben bestehen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Qualität, Aufwand, Hindernisse und erforderliche Eingriffe je Projekt. |
| **Quelle** | [P7B.21](../concept/P7B-Testlabor.md#p7b21--vollständige-praxistests) |

---
## DEC-P7B-22-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-22-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Laufende Änderungen an den Testwebsites nach einem simulierten Live-Gang prüfen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.22) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Eine Änderung kann Aufwand, Kontingent, Zusatzkosten und bestehende Gestaltung zugleich betreffen. |
| **Konsequenz** | Bestätigung und Veröffentlichung getrennt simulieren. Reservierungen berücksichtigen, einmal verbuchen und eigene Fehler kostenfrei korrigieren. [P7B.22](../concept/P7B-Testlabor.md#p7b22--laufende-kundenänderungen) · PF-P7B-22 **GEPLANT** · Bezug P5.1 |
| **Relevante Alternativen** | Strukturierte Felder möglichst technisch ändern. KI nur bei konkretem Nutzen einsetzen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Kalibrierung von Fair Use, Kontingenten und Paketen anhand der Befunde. |
| **Quelle** | [P7B.22](../concept/P7B-Testlabor.md#p7b22--laufende-kundenänderungen) |

---
## DEC-P7B-23-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-23-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Gebündelte Korrekturen nach Bestellung bis zur Erstveröffentlichung gesondert untersuchen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.23) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Kundenwünsche und Abweichungen vom vereinbarten Entwurf verursachen unterschiedlichen Aufwand. |
| **Konsequenz** | Eigene Fehler verbrauchen keine Kundenrunde. Das erste Monatskontingent bleibt unberührt. Grundlegende Designwechsel separat prüfen. [P7B.23](../concept/P7B-Testlabor.md#p7b23--korrekturen-vor-erstveröffentlichung) · PF-P7B-23 **GEPLANT** · Bezug P5.6 |
| **Relevante Alternativen** | Fälle ohne Änderungswunsch, mit gebündelten Wünschen, Meinungswechseln oder eigenen Fehlern einbeziehen. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | [OQ-07](../OPEN-QUESTIONS.md) bleibt offen. Eine, zwei und drei Runden für ONE, BUSINESS und PRO sind Planwerte. |
| **Quelle** | [P7B.23](../concept/P7B-Testlabor.md#p7b23--korrekturen-vor-erstveröffentlichung) |

---
## DEC-P7B-24-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-24-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Erstellungskosten je vollständigem Praxistest ab Bestellung automatisch und ohne Doppelzählung auswerten. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.24) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Nur getrennte Kosten für Akquise, Erstellung und Betreuung lassen sich den passenden Planwerten zuordnen. |
| **Konsequenz** | Für ONE, BUSINESS und PRO gelten die Planwerte 5, 10 und 20 € als Ziele sowie 10, 20 und 35 € als Obergrenzen. Bis zum Ziel grün, darüber bis einschließlich Obergrenze gelb, darüber rot. Für echte Testausgaben gelten freigegebenes Budget und Laufgrenzen. [P7B.24](../concept/P7B-Testlabor.md#p7b24--wirtschaftlichkeit-der-erstellung) · PF-P7B-24 **GEPLANT** · Bezug P7.7 |
| **Relevante Alternativen** | Keine weitere Variante festgelegt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | [OQ-21](../OPEN-QUESTIONS.md) bleibt offen. Der Test ändert die Produktionsregeln nicht. |
| **Quelle** | [P7B.24](../concept/P7B-Testlabor.md#p7b24--wirtschaftlichkeit-der-erstellung) |

---
## DEC-P7B-25-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-25-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | KI-Akquisekosten bis zum Abbruch oder zur Bestellung je erreichter Phase einmal erfassen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.25) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Auch erfolglose Verläufe verursachen Kosten. Gemeinsame Akquise kann mehreren Websites dienen. |
| **Konsequenz** | Durch gewonnene Kunden derselben Gruppe und Periode teilen. Bei null Abschlüssen entfällt der Stückwert. Abbruchpunkte und Quote im Dashboard, Stückkosten auf der Kostenseite zeigen. Werbung separat führen und Testkunden aus produktiven Kennzahlen ausschließen. [P7B.25](../concept/P7B-Testlabor.md#p7b25--akquisekosten-und-abbrüche) · PF-P7B-25 **GEPLANT** · Bezug P7.9 |
| **Relevante Alternativen** | Keine weitere Variante festgelegt. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Reale Kosten und Abschlussquoten je Vergleichsgruppe. |
| **Quelle** | [P7B.25](../concept/P7B-Testlabor.md#p7b25--akquisekosten-und-abbrüche) |

---
## DEC-P7B-26-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-26-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Die laufende Betreuung an fünf Nutzungsprofilen untersuchen. Reale Betriebskosten, Testausgaben und simulierte Nutzung trennen. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.26) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Mehrere Ansichten können dieselbe Rechnung oder Umlage zeigen. |
| **Konsequenz** | Kosten je Kunde und Website nachvollziehbar zuordnen und einmal summieren. Keine Hochrechnung aus den drei Projekten oder automatische Anpassung von Preisen, Fair Use oder Verträgen. [P7B.26](../concept/P7B-Testlabor.md#p7b26--wirtschaftlichkeit-der-laufenden-betreuung) · PF-P7B-26 **GEPLANT** · Bezug P7A.11.1 |
| **Relevante Alternativen** | Passive, gelegentliche, regelmäßige und intensive Nutzung sowie ein Grenzfall mit hoher Ausschöpfung. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Aufwand je Profil, belastbare Umlagen und tatsächliche Nutzungshäufigkeit. |
| **Quelle** | [P7B.26](../concept/P7B-Testlabor.md#p7b26--wirtschaftlichkeit-der-laufenden-betreuung) |

---
## DEC-P7B-27-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P7B-27-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Im bestehenden Testlabor Ergebnisse und Empfehlungen je Entscheidungsfrage bündeln. Empfehlungen benötigen auswertbare Ergebnisse. |
| **Datum** | 2026-12-30 (Zusammenführung P7B.27) |
| **Geltungsbereich** | Test Studio, Benchmarking |
| **Grund** | Der Owner braucht vergleichbare Befunde, Unsicherheiten und erkennbare Folgen für die Architektur. |
| **Konsequenz** | Änderungsbedarf gesondert dokumentieren. Architekturänderungen erfordern einen eigenen Auftrag mit GitHub-Prüfung. Keine automatische Umsetzung, Aktivierung oder Budgetfreigabe. [P7B.27](../concept/P7B-Testlabor.md#p7b27--ergebnisse-und-empfehlungen) · PF-P7B-27 **GEPLANT** · Bezug P4B.14 |
| **Relevante Alternativen** | Annehmen, ablehnen oder zurückstellen. Offene Vorgänge bleiben sichtbar. |
| **Abgrenzungen** | Keine Testausführung, keine Budgetfreigabe, keine Produktivaktivierung durch Planung |
| **Offene Details** | Ausstehende Nachweise, ausdrückliche Auswahl bei [OQ-24](../OPEN-QUESTIONS.md) und gegebenenfalls anschließender Architekturabgleich. |
| **Quelle** | [P7B.27](../concept/P7B-Testlabor.md#p7b27--ergebnisse-und-empfehlungen) |

---
## DEC-P8-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-1-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Start mit einem **eigenen, ausschließlich für MAGICKS vorgesehenen Hostinger-VPS**. Richtgröße KVM 4 mit vier virtuellen CPUs, 16 GB RAM und 200 GB Speicher als Planwert. Der vorhandene gleichnamige SYNQDRIVE-Server bleibt ausgeschlossen, siehe DEC-P0-001. Plattform, Backend, eigene PostgreSQL-Datenbank, Kundenwebsites und isolierte KI-Erstellung sollen anfangs auf diesem einen neuen System lau… |
| **Datum** | 2026-12-30 (Zusammenführung P8.1) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Der bestehende SYNQDRIVE-Server trägt denselben Tarifnamen. Nur ein separates MAGICKS-System kommt infrage. Ungeklärte Isolation verhindert die Betriebsfreigabe. Ein Engpass löst eine Empfehlung ohne … |
| **Konsequenz** | [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) · **PF-P8-01** **GEPLANT** · Bezug DEC-P0-001, P7A.9.22, P7A.11.4 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) |

---
## DEC-P8-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-2-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Ein gemeinsamer Webserver bedient mehrere Kundenwebsites. Jede Website erhält einen eigenen Projektbereich für Dateien, Medien, Entwürfe und Versionen. Eine freigegebene Domain führt eindeutig zum richtigen Projekt. Unklare oder fremde Zuordnungen dürfen keine fremde Website ausliefern. Gemeinsame PostgreSQL-Datenbank mit strikter Mandanten-, Projekt- und Rechteprüfung. Kontaktformulare, Statis… |
| **Datum** | 2026-12-30 (Zusammenführung P8.2) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Zwei Projekte und zwei gleichzeitige Erstellungsaufträge. Das zweite wartet bei einem Slot. Eine fremde Domain, Datei oder Datenbank bleibt unzugänglich. QA und Vorschau bleiben getrennt. |
| **Konsequenz** | [P8.2](../concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten) · **PF-P8-02** **GEPLANT** · Bezug P0B.6, P7A.9.2, P7A.9.22 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.2](../concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.2](../concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten) |

---
## DEC-P8-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-3-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Jede Änderung als getrennte Fassung vorbereiten. Die bisherige Website bleibt während Erstellung und Prüfung online. Nur die konkret geprüfte Fassung nach unabhängiger QA und erforderlicher Freigabe umschalten. Regulär bestätigt der Kunde. Eine automatische Veröffentlichung ist nur bei ausdrücklicher Wahl und bestandener Pflichtprüfung zulässig. Vorherigen Stand sichern. Danach Erreichbarkeit, … |
| **Datum** | 2026-12-30 (Zusammenführung P8.3) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Fehler nach dem Umschalten stellt die letzte intakte Version wieder her. Beim Erstversuch ohne Vorgänger gibt es keine Miete. Zwei identische spätere Erfolgsmeldungen starten zusammen nur eine Mietper… |
| **Konsequenz** | [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) · **PF-P8-03** **GEPLANT** · Bezug P3.12, P4.11–12, P5.9 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) |

---
## DEC-P8-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-4-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Ein zentraler Dienst bündelt die Anbieteranbindungen. Er prüft Verfügbarkeit sowie Registrierungs-, Transfer- und Verlängerungskosten, koordiniert Registrierung, Verlängerung, Transfer, DNS und HTTPS und schützt vorhandene Mailkonfigurationen. MIA, Kundenportal und Master Admin verwenden denselben kontrollierten Ablauf entsprechend ihren Rechten. Bestehende Domains lassen sich ohne Transfer ver… |
| **Datum** | 2026-12-30 (Zusammenführung P8.4) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | MIA prüft eine Wunschdomain. Die Abfrage löst weder eine Reservierung noch einen Kauf aus. Vor der Bestellung ändert sich der Preis. Erneut bestätigen lassen, keine Bestellung oder Website-Miete durch… |
| **Konsequenz** | [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) · **PF-P8-04** **GEPLANT** · Bezug P3.11, DEC-GEM-002 und DEC-GEM-003 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) |

---
## DEC-P8-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-5-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | INWX und Openprovider werden beide ab dem geplanten Start vollständig für das Domain-Gateway vorgesehen. INWX ist der bevorzugte Hauptanbieter. Openprovider ist von Beginn an aktive Alternative und Ersatzweg und kann für einzelne Endungen die erste Wahl sein. Die frühe Überlegung, nur einen Anbieter zu integrieren, ist damit überholt. Keine automatische Übertragung bestehender Bestände. Vor rea… |
| **Datum** | 2026-12-30 (Zusammenführung P8.5) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Beide Startanbieter sind in der Planung vorhanden. Ein bestehender Bestand bleibt beim zuständigen Registrar, selbst wenn der andere Anbieter günstiger wäre. |
| **Konsequenz** | [P8.5](../concept/P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter) · **PF-P8-05** **GEPLANT** · Bezug P0B.1, P8.6 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.5](../concept/P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.5](../concept/P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter) |

---
## DEC-P8-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-6-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | | Endung | Bevorzugt bei neuer Registrierung | Vorab freigebbarer Ersatzweg | | --- | --- | --- | | .de | INWX | Openprovider | | .at | INWX | Openprovider | | .ch | INWX | Openprovider | | .eu | INWX | Openprovider | | .com | Openprovider | INWX | |
| **Datum** | 2026-12-30 (Zusammenführung P8.6) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Vor Versand darf bei bestätigtem Ausfall ein erlaubter Ersatzweg greifen. Nach unklarer Antwort auf einen versandten .com-Auftrag beim zuständigen Anbieter abgleichen. Keine zweite Bestellung, keine a… |
| **Konsequenz** | [P8.6](../concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung) · **PF-P8-06** **GEPLANT** · Bezug P8.4–5, P7A.13.5 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.6](../concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.6](../concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung) |

---
## DEC-P8-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-7-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Plane im Master Admin eine Seite mit fünf Bereichen. Verweise aus P10 und HILFE auf diese fachliche Grundlage. |
| **Datum** | 2026-12-30 (Zusammenführung P8.7) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Der Owner sucht einen Namen über mehrere Endungen. Freie, belegte und ungeklärte Ergebnisse sowie interne Einkaufspreise und Vorschläge bleiben unterscheidbar. Keine Registrierung und keine Preisgabe … |
| **Konsequenz** | [P8.7](../concept/P8-Hosting-und-Domains.md#p87--masterdaten-domain-gateway) · **PF-P8-07** **GEPLANT** · Bezug P0B.4, P0B.12, P10 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.7](../concept/P8-Hosting-und-Domains.md#p87--masterdaten-domain-gateway). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.7](../concept/P8-Hosting-und-Domains.md#p87--masterdaten-domain-gateway) |

---
## DEC-P8-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-8-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Jede gemietete Website umfasst eine reguläre Standarddomain. Die festen Endungen gemäß P8.9 sind grundsätzlich inklusive. Weitere unterstützte reguläre Endungen kommen als Inklusivdomain infrage, wenn sowohl die Registrierung als auch die reguläre Verlängerung jeweils in das interne Jahresbudget passen. Beide prüfen, auch bei einer günstigen Einführungsaktion. Das Addieren zweier verschiedener … |
| **Datum** | 2026-12-30 (Zusammenführung P8.8) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine weitere reguläre Endung außerhalb der festen Liste kostet im Beispiel 5 € im ersten und 22 € im Folgejahr. Die Aufnahme als Inklusivdomain scheitert bei ONE am Folgepreis. Bei PRO passt sie unter… |
| **Konsequenz** | [P8.8](../concept/P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen) · **PF-P8-08** **GEPLANT** · Bezug P2.1, P3.11 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.8](../concept/P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.8](../concept/P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen) |

---
## DEC-P8-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-9-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Für ONE, BUSINESS und PRO gilt als feste Startliste **.de, .at, .ch, .eu und .com**. Das gilt für reguläre Registrierungen im Rahmen der jeweiligen Vergabebedingungen. Premiumangebote getrennt prüfen. Geringfügige Einkaufssteigerungen führen bei diesen Standardendungen zu keinem automatischen Aufpreis. Bei wirtschaftlichen Abweichungen intern warnen und die Liste oder Konditionen kontrolliert i… |
| **Datum** | 2026-12-30 (Zusammenführung P8.9) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine reguläre .com kostet beim zugelassenen Ersatzanbieter beispielhaft 15,50 €. Für die enthaltene ONE-Standarddomain entsteht daraus keine automatische Nachforderung. Separaten Premiumfall prüfen. |
| **Konsequenz** | [P8.9](../concept/P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start) · **PF-P8-09** **GEPLANT** · Bezug P2.11, P8.8 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.9](../concept/P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.9](../concept/P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start) |

---
## DEC-P8-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-10-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Für die gewünschte Hauptdomain mit zulässigem Aufpreis gilt als Startregel ein **Aufschlag von 30 % auf den positiven Mehrbetrag über dem Paketbudget**. Er ist im Master Admin konfigurierbar. Registrierung und Verlängerung getrennt kalkulieren. Berücksichtige zuerst die Inklusivregeln P8.8–9. Beispiel für ONE bei 45,00 € netto Jahreseinkauf einer aufpreispflichtigen Domain und 15,00 € Budget er… |
| **Datum** | 2026-12-30 (Zusammenführung P8.10) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | 45 € abzüglich 15 € Budget ergeben bei 30 % Aufschlag 39,00 € für die aufpreispflichtige Hauptdomain. Ohne Zustimmung bleibt die Buchung aus. Ein regulärer Zusatzdomainpreis wird nicht auf dieses Beis… |
| **Konsequenz** | [P8.10](../concept/P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag) · **PF-P8-10** **GEPLANT** · Bezug P2.5, P2.11, P3.11 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.10](../concept/P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.10](../concept/P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag) |

---
## DEC-P8-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-11-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Das Monatsmodell bleibt zum Periodenende kündbar. Die inklusive Standarddomain wird mit der Website finanziert. Ziel ist, die gesamten jährlichen Einkaufskosten für diese Domain bereits aus der ersten Monatsrate zu decken. Vor der ersten Registrierung und bei jeder Jahresverlängerung die tatsächlich anstehende Verpflichtung, Rabatte, Erstellungs- und Direktkosten sowie die Wirtschaftlichkeit de… |
| **Datum** | 2026-12-30 (Zusammenführung P8.11) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Bei ONE, 29,90 € Listenpreis, 15 € Jahresbudget und 10 € Ersterstellung bleiben unter den genannten Annahmen 0,17 €. Jahreskosten genau einmal zählen. Rabattbedingte Unterdeckung sichtbar lassen. |
| **Konsequenz** | [P8.11](../concept/P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) · **PF-P8-11** **GEPLANT** · Bezug P2.3, P2.10, P7A.11.1 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.11](../concept/P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.11](../concept/P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) |

---
## DEC-P8-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-12-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Dokumentiere vier Schutzebenen und ihre Grenzen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.12) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine mögliche spätere Ähnlichkeitsprüfung ist bis zur rechtlichen Klärung vorgemerkt. Ein Hinweis veranlasst höchstens eine menschliche Prüfung. Eigene Inhalte und Domain bleiben verfügbar. Keine auto… |
| **Konsequenz** | [P8.12](../concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite) · **PF-P8-12** **GEPLANT** · Bezug P1.6–P1.7, P4.13, P5.20 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.12](../concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.12](../concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite) |

---
## DEC-P8-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-13-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | MIA erfragt die vorhandene Domain und die betroffenen Dienste. Aktuelle DNS-Konfiguration, Zuständigkeit und vorhandene E-Mail-Wege prüfen. Falls eine unterstützte Schnittstelle und die erforderliche Berechtigung vorliegen, die freigegebene Einrichtung automatisieren. Sonst eine individuelle Schritt-für-Schritt-Anleitung anbieten. Die geführte Einrichtung steht als Startweg bereit. Weitere Dire… |
| **Datum** | 2026-12-30 (Zusammenführung P8.13) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Ein Kunde möchte sein externes Mailangebot behalten und nur die Website verbinden. Ohne unterstützte API führt eine Anleitung durch die notwendigen Änderungen. Keine Portierung. Zuordnung, Mailwege un… |
| **Konsequenz** | [P8.13](../concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden) · **PF-P8-13** **GEPLANT** · Bezug P3.11, P0B.4 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.13](../concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.13](../concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden) |

---
## DEC-P8-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-14-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | MIA erfasst den Transferwunsch. Vorab Domain, Rechte, Voraussetzungen, Kosten, bisherige DNS-Konfiguration sowie mögliche Abhängigkeiten von Hosting-, Mail- und Fremddiensten prüfen. Nötige Transfercodes geschützt im Kundenportal erfassen. Codes gehören weder in MIA-Gespräche noch in Protokolle oder Berichte. Kritische Aktion gemäß P0B.4 erneut bestätigen. Kundenbestätigung nach Darstellung der… |
| **Datum** | 2026-12-30 (Zusammenführung P8.14) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Ein freiwilliger Transfer könnte bestehende Postfächer betreffen. Vor Versand klären, neu authentifizieren und bestätigen lassen. Kein Code im Chat oder Log. Keine Kündigung des Altvertrags, keine dop… |
| **Konsequenz** | [P8.14](../concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer) · **PF-P8-14** **GEPLANT** · Bezug P3.11, P0B.4, P0B.12 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.14](../concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.14](../concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer) |

---
## DEC-P8-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-15-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Beim Kündigen die Folgen für jede betroffene Domain und verbundene Postfächer einzeln verständlich darstellen. Diese Wege anbieten. |
| **Datum** | 2026-12-30 (Zusammenführung P8.15) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Der Kunde kündigt die Website und möchte seine E-Mail behalten. Alle vier Domainoptionen mit Folgen anzeigen. Ohne Entscheidung erinnern und eskalieren. Keine kostenpflichtige Umbuchung. Die Pause ble… |
| **Konsequenz** | [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) · **PF-P8-15** **GEPLANT** · Bezug P1.6–P1.7, P5.19–20 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) |

---
## DEC-P8-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-16-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Übernimm diese bestätigten, im Pricebook konfigurierbaren **Netto-Startwerte je Domain**. P2.1, P2.5 und P2.11 entsprechend angleichen. Die reguläre Website-Miete bleibt monatlich kündbar. Die zusätzlich bezahlten Domainleistungen haben eigene zwölfmonatige Perioden. |
| **Datum** | 2026-12-30 (Zusammenführung P8.16) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine enthaltene und zwei reguläre Zusatzdomains ergeben zusammen 79,80 € netto jährliche Zusatzkosten. Eine unabhängige Standardverwaltung kostet 79,90 € pro Jahr. Website-Miete bleibt separat monatli… |
| **Konsequenz** | [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) · **PF-P8-16** **GEPLANT** · Bezug P2.1, P2.5, P2.11, P8.10 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) |

---
## DEC-P8-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-17-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Bei bestätigter Kündigung der Website die automatische Verlängerung **der ans Website-Abo gebundenen, von MAGICKS verwalteten Domains** deaktivieren. Den Status beim Anbieter abgleichen und unklare Fälle eskalieren. Bis zum bezahlten Ende zugesagte Leistungen aufrechterhalten. Eine bereits bezahlte Zusatzdomain bleibt bis zum Ende ihrer eigenen bezahlten Periode verfügbar. Kein rückwirkender Pr… |
| **Datum** | 2026-12-30 (Zusammenführung P8.17) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Januar bezahlt, Website-Ende im März. Die gebundene Zusatzdomain bleibt bis Periodenende verfügbar, ihre Verlängerung ist abgeschaltet. Kein neuer Preis ohne Wahl. Separat abgeschlossene Verträge blei… |
| **Konsequenz** | [P8.17](../concept/P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung) · **PF-P8-17** **GEPLANT** · Bezug P5.20, P8.15–16 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.17](../concept/P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.17](../concept/P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung) |

---
## DEC-P8-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-18-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | | Vertragslage | Verhalten | | --- | --- | | Aktives ONE, BUSINESS oder PRO | Die von MAGICKS verwaltete enthaltene Standarddomain automatisch verlängern. Keine neue Kostenbestätigung für die enthaltene Leistung und keine Zusatzrechnung. | | Aktive Zusatzdomain mit vereinbarter Verlängerung | Vorab Preis ankündigen. Nach vereinbarter Vorauszahlung zur Verlängerung 39,90 € jährlich als Startwert… |
| **Datum** | 2026-12-30 (Zusammenführung P8.18) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Aktives PRO verlängert die enthaltene Domain automatisch. Die zweite Domain folgt der bestätigten Jahresvereinbarung. Bei gekündigter Bindung gilt die fristgerechte Warnkette. Ohne neue Wahl keine kos… |
| **Konsequenz** | [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust) · **PF-P8-18** **GEPLANT** · Bezug P8.15–17 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust) |

---
## DEC-P8-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-19-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Die Fristen, Zahlungs- und Guthabenvoraussetzungen frühzeitig prüfen. Wenn eine geschuldete Verlängerung an einem technischen Fehler oder einem MAGICKS-Guthabenproblem scheitert, sofort im Master Admin mit höchster Priorität anzeigen. Bei drohendem Domainverlust den Owner persönlich benachrichtigen. Kontrollierte, begrenzte Wiederholungen nach eindeutigem Fehlschlag. Bei unklarem Status abgleic… |
| **Datum** | 2026-12-30 (Zusammenführung P8.19) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Der Anbieter antwortet nach Verlängerungsauftrag nicht eindeutig. Vorfall kritisch eskalieren und abgleichen. Kein Blindversuch beim zweiten Anbieter. Bestätigten Erfolg dokumentieren. Kein MAGICKS-Fe… |
| **Konsequenz** | [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) · **PF-P8-19** **GEPLANT** · Bezug P0B.12, P8.6 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) |

---
## DEC-P8-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-20-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Je Anbieter verfügbares Guthaben, Preisstand und Währung, fällige Verlängerungen, reservierte neue Bestellungen, verbleibende Deckung oder Fehlbetrag, konfigurierbaren Sicherheitspuffer und Warnstufe im Domain-Gateway zeigen. Ein Betrachtungszeitraum von 30 Tagen ist ein Planungsbeispiel. Je Verpflichtung nur noch unberücksichtigte Beträge abziehen. Vom Anbieter bereits gebundene Beträge nicht … |
| **Datum** | 2026-12-30 (Zusammenführung P8.20) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | 80 € Guthaben, 95 € fällige Verlängerungen und 10 € noch unberücksichtigte Reservierungen ergeben −25 € vor Puffer. Warnung ohne Auto-Aufladung. Nach manueller Aufladung nur den eigentlichen Verbrauch… |
| **Konsequenz** | [P8.20](../concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung) · **PF-P8-20** **GEPLANT** · Bezug P0B.13, P7A.11.1 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.20](../concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.20](../concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung) |

---
## DEC-P8-21-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-21-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Vor Verlängerung frühzeitig den Zahlungsstand prüfen. Bei fehlgeschlagener Abbuchung Erinnerungen, sichere Aktualisierung des Zahlungsmittels und kontrollierte neue Zahlungsversuche im Rahmen von P11/P11B vorsehen. Bei zuverlässigen Bestandskunden kann MAGICKS die Kosten für eine geschuldete, enthaltene Standarddomain innerhalb konfigurierter Grenzen überbrücken. Bei kritischen Fällen rechtzeit… |
| **Datum** | 2026-12-30 (Zusammenführung P8.21) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Bei fehlgeschlagener Abbuchung kann eine enthaltene Domain nach den Kulanzregeln geschützt werden. Eine Zusatzdomain ohne erfolgreiche Vorauszahlung löst keinen regulären Verlängerungskauf aus. Frist … |
| **Konsequenz** | [P8.21](../concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz) · **PF-P8-21** **GEPLANT** · Bezug P8.18–20, P11/P11B |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.21](../concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.21](../concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz) |

---
## DEC-P8-22-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-22-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Im einfachen Modus externe Dienste verbinden, Weiterleitungen und Subdomains einrichten, Verifizierungseinträge hinzufügen und über MIA Hilfe erhalten. Den Expertenmodus mit vollständiger DNS-Verwaltung nur berechtigten Benutzern zugänglich machen. Änderungen vorab technisch prüfen, Auswirkungen auf Website, Verifizierung und bestehende Maildienste verständlich anzeigen, kritische Änderungen ge… |
| **Datum** | 2026-12-30 (Zusammenführung P8.22) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine DNS-Änderung könnte Mail stören. Auswirkungen anzeigen, Berechtigung und erneute Identitätsbestätigung prüfen. Vorherigen Stand und kontrollierte Rücknahme nachvollziehbar halten. |
| **Konsequenz** | [P8.22](../concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal) · **PF-P8-22** **GEPLANT** · Bezug P0B.4, P0B.12, P8.13 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.22](../concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.22](../concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal) |

---
## DEC-P8-23-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-23-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Alle Website-Pakete umfassen HTTPS. Bevorzugte Planung mit Let's Encrypt und etablierter Zertifikatsverwaltung auf dem MAGICKS-VPS. Hauptdomains, Zusatzdomains, Subdomains und HTTPS-Weiterleitungen einbeziehen. Automatisierte Ausstellung, HTTP-Weiterleitung auf HTTPS und rechtzeitige Erneuerung. Keine gesonderte Zertifikatsgebühr. Spätere Cloudflare-Anbindung berücksichtigen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.23) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Eine Kundendomain liefert Inhalte, HTTPS ist aber ungültig. Keine erfolgreiche Erstveröffentlichung und kein Mietbeginn. Erneuerungsfehler werden sichtbar. Erst der verifizierte Erfolg startet die Mie… |
| **Konsequenz** | [P8.23](../concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung) · **PF-P8-23** **GEPLANT** · Bezug P3.12, P8.3 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.23](../concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.23](../concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung) |

---
## DEC-P8-24-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-24-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | | Für den Start lokal vorgesehen | Aufgabe | | --- | --- | | Prometheus | Betriebsmetriken erfassen und speichern | | Grafana | Technische Dashboards und Auswertung | | Node Exporter | CPU, Arbeitsspeicher, Datenträger und Netzwerk des Servers | | Blackbox Exporter | Erreichbarkeit, HTTPS und DNS der zu prüfenden Ziele | | Grafana Alerting | Warnregeln, gebündelte Benachrichtigungen und Eskalat… |
| **Datum** | 2026-12-30 (Zusammenführung P8.24) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Viele Fehler mit derselben Ursache bündeln. Beim Komplettausfall des einzigen VPS ist die unabhängige Außenalarmierung noch offen. Keine aktivierte Grafana Cloud und keine zugesicherte Meldung aus dem… |
| **Konsequenz** | [P8.24](../concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung) · **PF-P8-24** **GEPLANT** · Bezug P0B.1, P10 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.24](../concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.24](../concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung) |

---
## DEC-P8-25-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-25-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Sichere im Konzept Datenbanken, Websites, Medien, Kundendateien und Systemkonfigurationen automatisiert, verschlüsselt und außerhalb des produktiven VPS. Hinzu kommt eine regelmäßige Gesamtsicherung. Das zunächst allgemein genannte tägliche Datenbankbackup ist durch den **stündlichen Startwert P8.27** präzisiert. Keine zweite unabhängige tägliche Datenbankpipeline als Pflicht erfinden. Einzelpr… |
| **Datum** | 2026-12-30 (Zusammenführung P8.25) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Ein einzelnes Projekt aus einem Sicherungsstand wiederherstellen. Keine anderen Mandanten verändern. Aktuelle operative Daten und getroffene Schutzentscheidungen bewahren bzw. vor Freigabe abgleichen. |
| **Konsequenz** | [P8.25](../concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung) · **PF-P8-25** **GEPLANT** · Bezug P0B.11, P4.12 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.25](../concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.25](../concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung) |

---
## DEC-P8-26-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-26-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Vorgesehen sind ein dedizierter MAGICKS-VPS bei Hostinger, die verfügbaren Hostinger-Sicherungen als zusätzliche Ebene sowie **Hetzner Storage Box BX11** mit geplantem Standort Deutschland und **Restic** für externe verschlüsselte Sicherungen. Übertragung geänderter Datenbestandteile, Integritätsprüfung und selektive Wiederherstellung einplanen. Zugriff auf Wiederherstellung und Löschung absich… |
| **Datum** | 2026-12-30 (Zusammenführung P8.26) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Der Originalserver und das Portal fehlen. Zugriff auf getrenntes Backup und notwendige Schlüssel ist über die Notfallvorsorge geplant. Beschaffung, tatsächlicher Zugriff und Wiederherstellung sind noc… |
| **Konsequenz** | [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) · **PF-P8-26** **GEPLANT** · Bezug P7A.11.4, P8.25 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) |

---
## DEC-P8-27-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-27-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Alle folgenden Werte sind bestätigte **Startwerte**. Intervalle, Aufbewahrung und Warnschwellen sollen später ohne Codeänderung im Master Admin konfigurierbar sein. Rechte, Auswirkungen, Protokollierung und das noch zu prüfende Löschkonzept berücksichtigen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.27) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Die aktive Historie von ONE ist abgelaufen. Ein älterer technischer Sicherungsstand erzeugt keine zusätzliche Kundenhistorie. Monatsproben und die 90 Tage nach Vertragsende getrennt prüfen. |
| **Konsequenz** | [P8.27](../concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs-und-aufbewahrungsintervalle) · **PF-P8-27** **GEPLANT** · Bezug P1.7, P4.12, P5.20 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.27](../concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs-und-aufbewahrungsintervalle). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.27](../concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs-und-aufbewahrungsintervalle) |

---
## DEC-P8-28-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-28-001 |
| **Status** | **BESCHLOSSEN** |
| **Entscheidung** | Zum Start kein dauerhaft bezahlter Ersatzserver. Ein Ausfall wird nach dem geplanten Notfallverfahren und mit den erforderlichen Freigaben bearbeitet. Die Wiederherstellung muss auch ohne Zugriff auf den ausgefallenen Master Admin möglich sein. Das Notfallverfahren, die notwendigen Zugänge und die Schlüsselwiederherstellung außerhalb der betroffenen Infrastruktur vorsehen. Diese Datei erteilt k… |
| **Datum** | 2026-12-30 (Zusammenführung P8.28) |
| **Geltungsbereich** | Hosting, Domains, Veröffentlichung, Betrieb |
| **Grund** | Komplettausfall ohne Zugriff auf den Master Admin. Wiederaufbau aus externem Stand, Abgleich offener Zahlungen und Domainaufträge, Web-, DNS- und HTTPS-Prüfung sowie Freigabe nachvollziehen. Ziele 2/4… |
| **Konsequenz** | [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf) · **PF-P8-28** **GEPLANT** · Bezug P8.3, P8.24–27 |
| **Relevante Alternativen** | Siehe Fachkapitel und Querverweise in [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf). |
| **Abgrenzungen** | Keine Implementierung, keine Beschaffung, keine Betriebsfreigabe durch Planung |
| **Offene Details** | Nachweise, Provider-Freigaben und Umsetzung — siehe [OPEN-QUESTIONS](../OPEN-QUESTIONS.md) und Fachkapitel. |
| **Quelle** | [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf) |

---
## Pflege

Neue Beschlüsse: neue `DEC-…` ID, Datum, Quelle, ggf. `Ersetzt`-Verweis. Agenten ändern BESCHLOSSEN nur mit Owner-Auftrag ([AGENTS.md](../../AGENTS.md)).