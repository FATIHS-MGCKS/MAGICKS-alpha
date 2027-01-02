# Entscheidungsregister (REGISTER)

**Stand:** Konzept bis P8B.80 · **P7B.1–P7B.27** dokumentiert · **P8.1–P8.124** beschlossen (Konzept, **2027-01-01**) · **P8B.1–P8B.80** fachlich abgeschlossen (Konzept, **2027-01-02**) · Ausführung/Betrieb **ausstehend**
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
| **Bezug P8** | [DEC-P8-1-001](#dec-p8-1-001) · [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-3-001](#dec-p8-3-001) · [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-4-001](#dec-p8-4-001) · [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-3-001](#dec-p8-3-001) · [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-12-001](#dec-p8-12-001) · [P8.12](../concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-15-001](#dec-p8-15-001) · [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Bezug P8** | [DEC-P8-15-001](#dec-p8-15-001) · [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Abgrenzungen** | [DEC-P7A-9-1-001](#dec-p7a-9-1-001); OQ-01 ist seit P8.1 für die Startrichtung teilweise geklärt. |
| **Offene Details** | KVM 4 und gemeinsamer Betrieb sind seit P8.1 Planwerte. Eignung, Isolation, Last und Playwright auf dem VPS sind nachzuweisen. |
| **Quelle** | [P7A.9.22](../concept/P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers) |
| **Bezug P8** | [DEC-P8-1-001](#dec-p8-1-001) · [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Abgrenzungen** | P8 Cloudflare-Option; OQ-01 bleibt für die Betriebsnachweise offen. Die Startrichtung steht in [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau). |
| **Offene Details** | Topologie, gemeinsamer Produktiv-VPS |
| **Quelle** | [P7A.11.4](../concept/P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) |
| **Bezug P8** | [DEC-P8-1-001](#dec-p8-1-001) · [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) ergänzt den Planungsstand. Die ursprüngliche Regel gilt weiter. |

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
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für MAGICKS ist zunächst ein eigener Hostinger-VPS mit PostgreSQL für Plattform, Kundenwebsites und isolierte KI-Erstellung vorgesehen. KVM 4 mit 4 vCPU, 16 GB RAM und 200 GB Speicher ist die geplante Größe. Externe verschlüsselte Sicherungen gehören ab Produktionsbeginn dazu. Gemäß [P8.75](../concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung) ist externer Objektspeicher für Medien ebenfalls ab Produktionsstart erforderlich. Die Einführung präzisiert [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele). |
| **Datum** | 2026-12-30 (Zusammenführung P8.1) |
| **Geltungsbereich** | Eigener Hostinger-VPS und bedarfsabhängiger Ausbau |
| **Grund** | Ein einzelner neuer Server hält die Fixkosten bei unbekannter Nachfrage überschaubar. |
| **Konsequenz** | Bei Engpässen oder unzureichender Isolation Entwicklung und Tests früher vom Live-Betrieb trennen. Der Owner entscheidet über den Ausbau anhand der Nachweise aus P7A.9.22 und P7A.11.4. Prüffall **PF-P8-01** ist **GEPLANT**. |
| **Relevante Alternativen** | Cloudflare for SaaS für Kundendomains, weitere VPS, einzelne Hostingwechsel und Redundanz bleiben spätere Optionen. Supabase bleibt optional. Die bisherige spätere Einordnung des Objektspeichers ist durch [DEC-P8-75-001](#dec-p8-75-001) **ERSETZT**. |
| **Abgrenzungen** | Der vorhandene KVM 4 gehört ausschließlich SYNQDRIVE. Bezug auf [DEC-P0-001](#dec-p0-001), [DEC-P7A-9-22-001](#dec-p7a-9-22-001), [DEC-P7A-11-004](#dec-p7a-11-004). |
| **Offene Details** | OQ-01 umfasst Standort, Eignung, Kosten, Last, Isolation und Sicherheitstopologie. |
| **Quelle** | [P8.1](../concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-2-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein Webserver bedient getrennte Kundenprojekte. Gemeinsame Dienste und PostgreSQL prüfen Mandant, Projekt und Berechtigung. Zum Start ist ein temporärer Entwicklungsslot mit Warteschlange vorgesehen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.2) |
| **Geltungsbereich** | Gemeinsamer Webserver mit getrennten Kundenprojekten |
| **Grund** | Die Kunden teilen sich Infrastruktur. Eine falsche Zuordnung darf weder fremde Inhalte ausliefern noch Zugang zu Daten eröffnen. |
| **Konsequenz** | Das Backend trennt Entwicklung, frische QA, Vorschau und Freigabe. Generierter Code erhält weder Geheimnisse noch Datenbankzugriff, auch für das eigene Projekt. Prüffall **PF-P8-02** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein dauerhafter Server pro Kunde ist nicht vorgesehen. Eine Auslagerung einzelner Projekte bleibt möglich. |
| **Abgrenzungen** | Isolation und Ressourcengrenzen gelten auch bei Sicherung und Wiederherstellung. |
| **Offene Details** | OQ-01 und P7A.9.22 erfordern Nachweise zur Isolation unter Last. Docker und gVisor bleiben Planwerte. |
| **Quelle** | [P8.2](../concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-3-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur die geprüfte Fassung darf nach unabhängiger QA und Freigabe online gehen. Die Kundenfreigabe erfolgt regulär manuell. Automatik setzt die ausdrückliche Wahl des Kunden voraus. |
| **Datum** | 2026-12-30 (Zusammenführung P8.3) |
| **Geltungsbereich** | Versionsbasierte Veröffentlichung und Rückkehr zum letzten sicheren Stand |
| **Grund** | Änderungen sollen die bestehende Website möglichst unterbrechungsfrei erhalten und bei Fehlern rücknehmbar bleiben. |
| **Konsequenz** | Nach Umschaltung Domain, HTTPS, Erreichbarkeit und Kernfunktionen prüfen. Bei kritischen Fehlern zurückkehren oder ohne Vorgängerversion stoppen. Die erste erfolgreiche Veröffentlichung auf der Kundendomain startet genau eine Mietperiode. Prüffall **PF-P8-03** ist **GEPLANT**. |
| **Relevante Alternativen** | Neben der manuellen Freigabe steht die ausdrücklich gewählte Automatik unter denselben Prüfbedingungen. |
| **Abgrenzungen** | Aktive Versionshistorie, technische Sicherungen und das Zeitfenster nach Vertragsende bleiben unabhängig. Bezug auf [DEC-GEM-002](#dec-gem-002), [DEC-P4-12-001](#dec-p4-12-001). |
| **Offene Details** | Technischer Versionswechsel, selektive Neuarbeit und Nachweise der Wiederherstellung bleiben gemäß OQ-17 zu klären. |
| **Quelle** | [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-4-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MIA, Kundenportal und Master Admin verwenden ein gemeinsames Domain-Gateway für Verfügbarkeit, Preise, Registrierung, Transfer, Verlängerung, DNS und HTTPS. Das Backend kontrolliert die Rechte. |
| **Datum** | 2026-12-30 (Zusammenführung P8.4) |
| **Geltungsbereich** | Schlankes MAGICKS Domain-Gateway |
| **Grund** | Anfragen und verbindliche Bestellungen müssen in allen Oberflächen dieselben Voraussetzungen und Kostenregeln einhalten. |
| **Konsequenz** | Erst nach Bestellung, Zahlungsmittelprüfung, nötiger Bestätigung und gegebenenfalls Vorauszahlung registrieren. Preis- oder Verfügbarkeitsänderungen erfordern erneute Zustimmung. Prüffall **PF-P8-04** ist **GEPLANT**. |
| **Relevante Alternativen** | Neuregistrierung, externe Verbindung und freiwilliger Transfer sind eigenständige Wege. |
| **Abgrenzungen** | Der Kunde bleibt Inhaber. Die Prüfung des Zahlungsmittels löst keine Website-Miete aus. Bezug auf [DEC-GEM-003](#dec-gem-003). |
| **Offene Details** | Anbieterspezifische Befugnisse, Datenwege, Fristen und wirksame Konditionen sind vor Betrieb zu belegen. |
| **Quelle** | [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-5-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | INWX und Openprovider sind beide ab Start vorgesehen. INWX ist bevorzugter Hauptanbieter. Openprovider ist aktive Alternative und kann je Endung den Vorrang haben. |
| **Datum** | 2026-12-30 (Zusammenführung P8.5) |
| **Geltungsbereich** | Zwei direkt eingeplante Anbieter |
| **Grund** | Ein zweiter Anbieter erweitert die Auswahl und schafft einen kontrollierten Ersatzweg. |
| **Konsequenz** | Für beide Anbieter je Endung die Fähigkeiten und effektiven Kosten für Registrierung, Verlängerung und Transfer nachweisen. Prüffall **PF-P8-05** ist **GEPLANT**. |
| **Relevante Alternativen** | Die zunächst erwogene spätere Anbindung von Openprovider ist verworfen. |
| **Abgrenzungen** | Bestehende Domains wechseln weder durch die Anbindung noch wegen einer geänderten Präferenz automatisch den Anbieter. |
| **Offene Details** | API-Rechte, Resellerbedingungen, Währungen und tatsächlich nutzbare Preise sind zu prüfen. |
| **Quelle** | [P8.5](../concept/P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-6-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für neue .de-, .at-, .ch- und .eu-Domains ist INWX bevorzugt, für .com Openprovider. Der jeweils andere Anbieter kommt als vorab freigegebener Ersatzweg infrage. |
| **Datum** | 2026-12-30 (Zusammenführung P8.6) |
| **Geltungsbereich** | Anbieterauswahl je Domainendung |
| **Grund** | Preise und Verfügbarkeit unterscheiden sich je Endung. Ein unklarer Bestellstatus birgt das Risiko doppelter Belastung. |
| **Konsequenz** | Dauerhafte Änderungen entscheidet der Owner. Nur bei eindeutig möglichem Wechsel und weiterhin gültigen Preis-, Rechte-, Sicherheits- und Zustimmungsbedingungen automatisch ausweichen. Unklaren Ausgang zuerst abgleichen. Prüffall **PF-P8-06** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein Preisvergleich liefert Empfehlungen. Er löst keinen Bestandswechsel aus. |
| **Abgrenzungen** | Eine bestehende Domain verlängert der zuständige Registrar. Ein Anbieterwechsel ist ein eigener Transfer. |
| **Offene Details** | Konkrete Nachweise je Endung und Bedingungen für freigegebene Ersatzwege stehen aus. |
| **Quelle** | [P8.6](../concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-7-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Master Admin erhält unter Masterdaten → Domain-Gateway fünf Bereiche für Anbieter, Preisvergleich und Steuerung, manuelle Abfrage, Domainverwaltung sowie Protokoll und Überwachung. |
| **Datum** | 2026-12-30 (Zusammenführung P8.7) |
| **Geltungsbereich** | Masterdaten → Domain-Gateway |
| **Grund** | Der Owner benötigt Übersicht und kann eine gewünschte Domain unabhängig vom Kundengespräch prüfen. |
| **Konsequenz** | Die manuelle Abfrage verwendet denselben Dienst wie MIA. Verfügbarkeit, Anbieter, interne Einkaufspreise und ein unklarer Status sind sichtbar. Die Abfrage bestellt nichts. Prüffall **PF-P8-07** ist **GEPLANT**. |
| **Relevante Alternativen** | Zusätzlich zur Abfrage durch MIA kann der Owner selbst prüfen und optional Namensvorschläge anfordern. |
| **Abgrenzungen** | Einkaufspreise bleiben intern. Eine Anzeige ersetzt keine Freigabe für eine kostenpflichtige Aktion. |
| **Offene Details** | P10 konkretisiert Rechte, Bedienung und Protokollansichten. |
| **Quelle** | [P8.7](../concept/P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-8-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jede Mietwebsite enthält eine reguläre Standarddomain. Zusätzlich zur festen Startliste sind weitere unterstützte reguläre Endungen möglich, wenn Registrierung und reguläre Verlängerung jeweils ins Jahresbudget passen. Netto gelten für ONE und BUSINESS je 15 € und für PRO 25 € als Startwerte. |
| **Datum** | 2026-12-30 (Zusammenführung P8.8) |
| **Geltungsbereich** | Inklusivdomain und dynamische Preisgrenzen |
| **Grund** | Günstige Erstjahrespreise können höhere Folgekosten verdecken. |
| **Konsequenz** | Beide Preise getrennt prüfen. MIA erklärt mögliche Mehrkosten vor der Bestellung. Die enthaltene Domain löst keine eigene Rechnung aus. Prüffall **PF-P8-08** ist **GEPLANT**. |
| **Relevante Alternativen** | Die feste Liste und die dynamische Prüfung ergänzen sich. |
| **Abgrenzungen** | Interne Budgets sind keine Kundengebühren. Es gilt jeweils die wirksame Preisfassung. |
| **Offene Details** | Anbieterpreise und Vergabebedingungen je Endung müssen verifiziert werden. |
| **Quelle** | [P8.8](../concept/P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-9-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Reguläre .de-, .at-, .ch-, .eu- und .com-Domains gehören in ONE, BUSINESS und PRO zur festen Startliste für die enthaltene Domain. |
| **Datum** | 2026-12-30 (Zusammenführung P8.9) |
| **Geltungsbereich** | Feste Standardendungen zum Start |
| **Grund** | Der Kunde soll die Inklusivleistung auch bei kleinen Einkaufspreisschwankungen verlässlich erkennen. |
| **Konsequenz** | Kostenabweichungen intern melden. Die wirksame Liste im Master Admin steuern und MIA bereitstellen. Keine automatische Nachforderung bei geringfügiger Steigerung. Prüffall **PF-P8-09** ist **GEPLANT**. |
| **Relevante Alternativen** | Weitere reguläre Endungen können nach P8.8 über das Budget eingeschlossen werden. |
| **Abgrenzungen** | Premiumangebote, Vergabevoraussetzungen, Länderfreigabe und internationale Hauptdomain von MAGICKS bleiben getrennt. |
| **Offene Details** | Die Freigabe weiterer Endungen und die internationale Hauptdomain nach OQ-03 bleiben offen. |
| **Quelle** | [P8.9](../concept/P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-10-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei zulässigem Aufpreis für die gewünschte Hauptdomain gilt als Startwert die positive Differenz zwischen Einkauf und Paketbudget zuzüglich 30 % dieser Differenz. Der Aufschlag ist konfigurierbar. |
| **Datum** | 2026-12-30 (Zusammenführung P8.10) |
| **Geltungsbereich** | Sonderendungen, Premiumangebote und Aufschlag |
| **Grund** | Das Paketbudget soll einmal angerechnet werden und der Kunde soll den tatsächlichen Mehrpreis kennen. |
| **Konsequenz** | Inklusivregeln zuerst anwenden, Registrierung und Verlängerung getrennt kalkulieren, enthaltene Alternative anbieten und Aufpreis bestätigen lassen. Bei 45 € Einkauf und 15 € Budget ergeben sich 39 € Aufpreis. Prüffall **PF-P8-10** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine enthaltene Endung bleibt wählbar. Premiumangebote werden individuell kalkuliert. |
| **Abgrenzungen** | Der Aufpreis ist vom festen Preis einer zusätzlichen Standarddomain getrennt. Es gibt keinen zweiten Budgetabzug. |
| **Offene Details** | Für weitere oder eigenständige Premiumdomains sind Kombinationen, Währung und Rundung zu klären. |
| **Quelle** | [P8.10](../concept/P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-11-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die Website bleibt im Monatsmodell zum Periodenende kündbar. Die erste Rate soll die jährlichen Einkaufskosten der Inklusivdomain decken. Vor Registrierung und Verlängerung die Wirtschaftlichkeit je Auftrag prüfen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.11) |
| **Geltungsbereich** | Monatliche Website-Miete und Deckung der Domainkosten im ersten Monat |
| **Grund** | Der Anbieter kann Jahreskosten berechnen, bevor MAGICKS die erste Miete erhält. Eine frühe Kündigung kann eine Unterdeckung hinterlassen. |
| **Konsequenz** | Beim Ansatz des Jahresbetrags den enthaltenen Domainanteil der laufenden Direktkosten desselben Zeitraums herausrechnen. Vorfinanzierung, Rabatte und Ausfälle sichtbar machen. Prüffall **PF-P8-11** ist **GEPLANT**. |
| **Relevante Alternativen** | Die tatsächliche Zahlung und die periodenbezogene Auswertung beantworten unterschiedliche Fragen. |
| **Abgrenzungen** | Keine weitere Domainrechnung für die enthaltene Leistung und keine Rentabilitätsgarantie aus den Planwerten. |
| **Offene Details** | P13 benötigt tatsächliche Einzelkosten und Messwerte für die Bewertung. |
| **Quelle** | [P8.11](../concept/P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-12-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vier Schutzebenen sind vorgesehen. Geschützte Bildvorschau und kontrollierte Dienste, vertragliche Nutzungsregeln, nachvollziehbare Stände sowie frühe Kostendeckung ergänzen sich. Das monatliche Startmodell bleibt bestehen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.12) |
| **Geltungsbereich** | Schutz vor unerlaubter Übernahme der Mietwebsite |
| **Grund** | Öffentlich sichtbare Seiten lassen sich nachbilden. Die wirtschaftlichen Folgen früher Kündigungen und unberechtigter Übernahmen sollen begrenzt werden. |
| **Konsequenz** | Eine mögliche Prüfung nach 30, 60 und 90 Tagen ist nur vorgemerkt. Sie setzt rechtliche Klärung voraus. Hinweise werden von Menschen bewertet. Automatische Vorwürfe oder Sanktionen sind ausgeschlossen. Prüffall **PF-P8-12** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine kurze Mindestlaufzeit bleibt offen. Es gibt keine neue Einrichtungsgebühr. |
| **Abgrenzungen** | Domain und kundeneigene Inhalte bleiben von der Ablöse unabhängig. Die Vormerkung verlängert keine Aufbewahrung. Bezug auf [DEC-P4-13-001](#dec-p4-13-001). |
| **Offene Details** | P12 prüft Nutzungsrechte, Zulässigkeit, Zweck und Löschung. OQ-16 betrifft die übertragbaren Leistungen. |
| **Quelle** | [P8.12](../concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-13-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine bestehende Domain kann beim bisherigen Anbieter bleiben. MAGICKS führt durch die DNS-Einrichtung und automatisiert nur unterstützte und berechtigte Änderungen. |
| **Datum** | 2026-12-30 (Zusammenführung P8.13) |
| **Geltungsbereich** | Bestehende Domain ohne Transfer verbinden |
| **Grund** | Ein Kunde soll seine Website verbinden können, ohne funktionierende Mail- oder Fremddienste zu gefährden. |
| **Konsequenz** | Zuständigkeit und Einträge prüfen, nur notwendige Änderungen vornehmen und anschließend DNS und HTTPS kontrollieren. Fortschritt und Fehler im Portal zeigen. Prüffall **PF-P8-13** ist **GEPLANT**. |
| **Relevante Alternativen** | Bei fehlender Schnittstelle oder Befugnis führt eine individuelle Anleitung durch die Einrichtung. Ein Transfer bleibt freiwillig. |
| **Abgrenzungen** | Die externe Registrierung, Abrechnung und Verlängerung verbleiben beim bisherigen Anbieter. |
| **Offene Details** | Unterstützte Schnittstellen, Berechtigungsnachweise und Sonderkonfigurationen sind zu prüfen. |
| **Quelle** | [P8.13](../concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-14-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein vollständiger Transfer ist freiwillig. MIA erfasst den Wunsch. Der Kunde bestätigt Kosten und Folgen, legitimiert sich erneut und übermittelt nötige Transfercodes geschützt im Kundenportal. |
| **Datum** | 2026-12-30 (Zusammenführung P8.14) |
| **Geltungsbereich** | Freiwilliger vollständiger Domaintransfer |
| **Grund** | Ein Wechsel kann sich auf Mail, DNS, bestehendes Hosting und Verlängerungskosten auswirken. |
| **Konsequenz** | Berechtigung und bisherigen Zustand prüfen, Status bis zum Abschluss verfolgen und danach Domain, DNS, HTTPS und Mail prüfen. Enthaltene Verlängerung berücksichtigen und Mehrkosten vorab bestätigen lassen. Prüffall **PF-P8-14** ist **GEPLANT**. |
| **Relevante Alternativen** | Die Verbindung ohne Transfer bleibt möglich. |
| **Abgrenzungen** | Der Kunde bleibt Inhaber. Ein Domaintransfer beauftragt weder den Umzug eines Postfachs noch die Kündigung eines alten Hostingvertrags. Diese Kündigung erfordert einen gesonderten Auftrag. [DEC-P8B-13-001](#dec-p8b-13-001) schließt den Mailumzug durch MAGICKS zum Marktstart aus. Codes gehören nicht in Chat oder Protokoll. |
| **Offene Details** | Transfers je Endung, Sonderkosten und technische Übergabe bei bestehenden Diensten sind zu belegen. |
| **Quelle** | [P8.14](../concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-15-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Website-Kündigung wählt der Kunde je Domain zwischen Mitnahme, eigenständiger Verwaltung, Weiterführung mit Mail und bewusstem Auslaufen. Auswirkungen für Postfächer und Fristen werden vorher angezeigt. |
| **Datum** | 2026-12-30 (Zusammenführung P8.15) |
| **Geltungsbereich** | Kundenwahl bei Kündigung der Website |
| **Grund** | Domain, Website und Mail können unterschiedliche Vertragsenden und technische Abhängigkeiten haben. |
| **Konsequenz** | Offene Entscheidungen rechtzeitig in Portal und Master Admin zeigen, erinnern und eskalieren. Ein kostenpflichtiger Anschlussvertrag erfordert ausdrückliche Wahl. Prüffall **PF-P8-15** ist **GEPLANT**. |
| **Relevante Alternativen** | Mitnahme oder Weiterführung sind unabhängig von der Website-Ablöse möglich. |
| **Abgrenzungen** | Eine Pause ist keine Kündigung. Schweigen begründet weder einen Folgeauftrag noch die Bestätigung eines bewussten Verzichts. Bezug auf [DEC-P5-19-001](#dec-p5-19-001), [DEC-P5-20-001](#dec-p5-20-001). |
| **Offene Details** | Fristen, Mailrouting und Vertragsfolgen bei ausstehender Entscheidung sind je Dienst zu klären. |
| **Quelle** | [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-16-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Netto-Startwerte je regulärer Standarddomain sind 39,90 € jährlich für jede weitere Domain bei aktiver Mietwebsite und 79,90 € jährlich für eigenständige Verwaltung. Beide sind zwölf Monate im Voraus zahlbar. Die erste reguläre Standarddomain bleibt im Paket enthalten. |
| **Datum** | 2026-12-30 (Zusammenführung P8.16) |
| **Geltungsbereich** | Endgültige Domain-Startpreise und Zahlungsrhythmus |
| **Grund** | Die Vorauszahlung deckt die eigene Jahresverpflichtung gegenüber dem Registrar auch bei kurzer Website-Miete. |
| **Konsequenz** | Vor Zustimmung Gesamtpreis und eigene Laufzeit zeigen. Individuelle Premiumangebote werden jährlich vorausbezahlt. Für den ausgehenden Transfer erhebt MAGICKS 0 € eigene Gebühr. Prüffall **PF-P8-16** ist **GEPLANT**. |
| **Relevante Alternativen** | Der frühere monatliche Vorschlag von 1,90 € für eine weitere Domain ist überholt. |
| **Abgrenzungen** | Das Website-Monatsmodell, Postfächer, andere Add-ons und bestehende Vertragsversionen bleiben unberührt. |
| **Offene Details** | Fremdkosten, Erstattung und Gutschriften bei vorzeitigem Transfer sind in P11 bis P11C und P12 zu klären. |
| **Quelle** | [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-17-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei bestätigter Website-Kündigung wird die automatische Verlängerung der an das Abo gebundenen, von MAGICKS verwalteten Domains deaktiviert. Eine bezahlte Zusatzdomain bleibt bis zum Ende ihrer eigenen bezahlten Periode verfügbar. |
| **Datum** | 2026-12-30 (Zusammenführung P8.17) |
| **Geltungsbereich** | Bezahlte Restlaufzeit und Kündigung |
| **Grund** | Eine Kündigung soll weder eine unerwünschte Folgerechnung noch den Verlust bereits bezahlter Zeit auslösen. |
| **Konsequenz** | Anbieterstatus abgleichen und Fristkonflikte eskalieren. Kein rückwirkender Preiswechsel. Erst für eine neu bestätigte Folgeperiode gilt der passende Tarif. Prüffall **PF-P8-17** ist **GEPLANT**. |
| **Relevante Alternativen** | Der Kunde kann früher transferieren oder eine eigenständige Verwaltung wählen. |
| **Abgrenzungen** | Eigenständige Domain- und Mailverträge sind nicht von der Website-Kündigung erfasst. |
| **Offene Details** | Für die in [P8.115](../concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) beschlossene Überbrückung Anbieterfristen und Sonderfälle klären. MAGICKS trägt die notwendige Verlängerung der Inklusivdomain. |
| **Quelle** | [P8.17](../concept/P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-18-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei aktivem ONE, BUSINESS oder PRO verlängert MAGICKS die verwaltete Inklusivdomain automatisch ohne Zusatzrechnung. Weitere und eigenständige Domains folgen ihrer jeweiligen Verlängerungsvereinbarung mit Preisankündigung und Vorauszahlung. |
| **Datum** | 2026-12-30 (Zusammenführung P8.18) |
| **Geltungsbereich** | Reguläre Verlängerung oder drohender Domainverlust |
| **Grund** | Versehentlicher Domainverlust kann Website und Mail unterbrechen. Eine bestehende Vereinbarung und eine neue kostenpflichtige Wahl sind zu unterscheiden. |
| **Konsequenz** | Bei drohendem Verlust warnen. Konfigurierbare Startwerte sind 60, 30, 14 und 7 Tage sowie 48 Stunden vor dem letzten sicheren Handlungszeitpunkt. Zuletzt intern eskalieren. Prüffall **PF-P8-18** ist **GEPLANT**. |
| **Relevante Alternativen** | Im Portal kann der Kunde weiterführen, transferieren oder bewusst auslaufen lassen. |
| **Abgrenzungen** | P8.17 gilt für gekündigte Bindungen. Für rein extern verbundene Domains bleibt der externe Anbieter zuständig. |
| **Offene Details** | Vorlaufzeiten je Registrar und Endung sowie verspätete Kündigungen sind zu prüfen. |
| **Quelle** | [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-19-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Scheitert eine geschuldete Verlängerung wegen Technik oder fehlendem MAGICKS-Guthaben, hat der Vorfall im Master Admin höchste Priorität. Bei drohendem Verlust wird der Owner persönlich alarmiert. |
| **Datum** | 2026-12-30 (Zusammenführung P8.19) |
| **Geltungsbereich** | Fehlgeschlagene Verlängerung als geschäftskritischer Vorfall |
| **Grund** | Ein unklarer Providerstatus kann zu Verlust oder doppelter Belastung führen. |
| **Konsequenz** | Nach eindeutigem Fehlschlag begrenzt wiederholen. Unklare Vorgänge sperren und abgleichen. Manuellen Eingriff dokumentieren und Erfolg beim Registrar bestätigen. Prüffall **PF-P8-19** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine manuelle Klärung bleibt möglich. Ein eigenmächtiger Anbieterwechsel ist ausgeschlossen. |
| **Abgrenzungen** | MAGICKS-Fehler verursachen keine Mehrkosten für den Kunden. Zahlungsausfälle des Kunden behandelt P8.21. |
| **Offene Details** | Providerstatus, Wiederholungsgrenzen und zuverlässige Alarmwege benötigen Nachweise. |
| **Quelle** | [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-20-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Anbieter werden verfügbares Guthaben, fällige Verlängerungen, noch nicht berücksichtigte Reservierungen und ein einstellbarer Puffer verglichen. Zum Start lädt der Owner manuell auf. |
| **Datum** | 2026-12-30 (Zusammenführung P8.20) |
| **Geltungsbereich** | Bedarfsgerechte Guthabenüberwachung |
| **Grund** | Der Finanzbedarf hängt von anstehenden Aufträgen ab. Bereits gebundene Beträge dürfen den verfügbaren Bestand nicht doppelt mindern. |
| **Konsequenz** | Preisstand, Währung, Deckung, Warnstufe und Verlauf im Gateway zeigen. Aufladung und Domainverbrauch getrennt erfassen und nur einmal als Verbrauch werten. Prüffall **PF-P8-20** ist **GEPLANT**. |
| **Relevante Alternativen** | Automatische Aufladung bleibt eine deaktivierte spätere Option mit Freigabe und individuellen Limits. |
| **Abgrenzungen** | 30 Tage sind ein Beispiel für den Betrachtungszeitraum. |
| **Offene Details** | Anbieterunterstützung, verfügbare Salden, Puffer und Warnwerte sind zu prüfen. |
| **Quelle** | [P8.20](../concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-21-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-21-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei fehlender Kundenzahlung rechtzeitig informieren, Zahlungsmittel sicher aktualisieren lassen und kontrolliert erneut einziehen. Für zuverlässige Bestandskunden ist bei geschuldeter Inklusivdomain eine begrenzte Überbrückung möglich. |
| **Datum** | 2026-12-30 (Zusammenführung P8.21) |
| **Geltungsbereich** | Zahlungsausfall des Kunden und kontrollierte Kulanz |
| **Grund** | Kundenausfall und technischer Anbieterfehler brauchen unterschiedliche Maßnahmen bei derselben Domainfrist. |
| **Konsequenz** | Kritische Fälle dem Owner vorlegen. Zusatz- und Premiumdomains grundsätzlich nur nach erfolgreicher Vorauszahlung verlängern. Prüffall **PF-P8-21** ist **GEPLANT**. |
| **Relevante Alternativen** | Der Owner kann innerhalb der vorgesehenen Grenzen Kulanz prüfen. |
| **Abgrenzungen** | Für eigenständige Verträge gelten ihre Vereinbarungen. Es gibt keine automatische Budgeterhöhung oder stillschweigende Verlängerung gekündigter Leistungen. |
| **Offene Details** | Kriterien, Beträge, Mahnfristen, Eskalation und Vertragsfolgen gehören in die spätere Abrechnungsplanung. |
| **Quelle** | [P8.21](../concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-22-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-22-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für verwaltete Domains sind ein geführter DNS-Modus und ein Expertenmodus mit vollständiger Verwaltung für Berechtigte vorgesehen. MIA kann erklären. Der Master Admin unterstützt im Rahmen seiner Rechte. |
| **Datum** | 2026-12-30 (Zusammenführung P8.22) |
| **Geltungsbereich** | DNS-Verwaltung im Kundenportal |
| **Grund** | Ein fehlerhafter Eintrag kann Website, Mail oder Verifizierung unterbrechen. |
| **Konsequenz** | Auswirkungen vorab anzeigen, kritische Änderungen nach P0B.4 erneut bestätigen, Ergebnisse prüfen und vorherige Einstellungen nachvollziehbar wiederherstellen können. Prüffall **PF-P8-22** ist **GEPLANT**. |
| **Relevante Alternativen** | Einfache Verbindungen, Weiterleitungen, Subdomains und Verifizierungen sind ohne Expertenmodus möglich. |
| **Abgrenzungen** | Die externe Zuständigkeit nach P8.13 bleibt bestehen. MIA vergibt keine Rechte und erhält keine Geheimnisse. |
| **Offene Details** | P10 konkretisiert beide Ansichten. Providerunterstützung, sichere Rückkehr nach [P8.116](../concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und Durchsetzung der Befugnisse aus [P8.117](../concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) prüfen. |
| **Quelle** | [P8.22](../concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-23-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-23-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | HTTPS ist in allen Paketen enthalten. Ausstellung, Weiterleitung auf HTTPS und Erneuerung sollen für Haupt-, Zusatz- und Subdomains sowie HTTPS-Weiterleitungen automatisiert erfolgen. Bevorzugt ist Let’s Encrypt. |
| **Datum** | 2026-12-30 (Zusammenführung P8.23) |
| **Geltungsbereich** | Automatisches HTTPS und Zertifikatsverwaltung |
| **Grund** | Eine fehlende oder abgelaufene Zertifikatskette kann die Nutzung der richtigen Kundendomain verhindern. |
| **Konsequenz** | Zustand und Ursache anzeigen, kontrolliert wiederholen und kritische Fehler persönlich melden. Ohne erfolgreiche HTTPS-Prüfung gibt es keinen erfolgreichen Erststart und keinen Mietbeginn. Prüffall **PF-P8-23** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine spätere Cloudflare-Anbindung bleibt möglich. |
| **Abgrenzungen** | Keine gesonderte Zertifikatsgebühr und keine zusätzliche Mietperiode bei Wiederholung. |
| **Offene Details** | Validierung, Fristen und Erneuerungswege für die verschiedenen Domainarten sind nachzuweisen. |
| **Quelle** | [P8.23](../concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-24-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-24-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Prometheus, Grafana, Node Exporter, Blackbox Exporter und Grafana Alerting sind lokal auf dem MAGICKS-VPS vorgesehen. Grafana Cloud Free ist zum Start zurückgestellt. |
| **Datum** | 2026-12-30 (Zusammenführung P8.24) |
| **Geltungsbereich** | Überwachung und Alarmierung |
| **Grund** | Ressourcen und Dienste sollen mit überschaubarem Aufwand sichtbar werden. Ein Totalausfall kann die lokale Überwachung selbst treffen. |
| **Konsequenz** | Die Ansicht **Systemstatus & Monitoring** im Master Admin bündelt gemeinsame Störungen, zeigt betroffene Websites, Zertifikate, Ursachen und Wiederherstellungen und verweist auf technische Details. Prüffall **PF-P8-24** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur lokale Überwachung oder ein eigener zweiter Server. Die frühere Offenheit des Zeitpunkts der Außenüberwachung ist durch [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) konkretisiert. |
| **Abgrenzungen** | Keine garantierte externe Alarmierung. Besucherstatistik und P7B-Testlabor bleiben getrennt. |
| **Offene Details** | Anbieter und Nachweise der externen Erkennung und Alarmierung gemäß [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung), [P8.50](../concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) und [P8.58](../concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) stehen aus. |
| **Quelle** | [P8.24](../concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-25-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-25-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Datenbanken, Websites, Medien, Kundendateien und Systemkonfiguration werden im Konzept automatisch, verschlüsselt und außerhalb des produktiven VPS gesichert. Eine regelmäßige Gesamtsicherung ergänzt die Einzelstände. |
| **Datum** | 2026-12-30 (Zusammenführung P8.25) |
| **Geltungsbereich** | Umfang der Sicherungen und Wiederherstellung |
| **Grund** | Der Verlust eines Servers darf die einzige Sicherung nicht mit zerstören. Eine Projektrücknahme darf andere Mandanten nicht zurücksetzen. |
| **Konsequenz** | Im Master Admin Sicherungsstand, Umfang, Speicher, Kosten, Fehler und Verlauf anzeigen. Manuelle Sicherungen und kontrollierte Wiederherstellungen mit Ziel, Rechten und Freigabe vorsehen. Prüffall **PF-P8-25** ist **GEPLANT**. |
| **Relevante Alternativen** | Je nach Ausfall sind selektive Wiederherstellung und vollständiger Wiederaufbau vorgesehen. |
| **Abgrenzungen** | Den stündlichen Startwert aus P8.27 ergänzt die fortlaufende externe Archivierung nach [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele). Aktuelle operative Daten bleiben geschützt. |
| **Offene Details** | Unabhängiger Notfallzugang, Schlüsselwiederherstellung und konsistente Projektstände sind nachzuweisen. |
| **Quelle** | [P8.25](../concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-26-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-26-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Restic und eine getrennte Hetzner Storage Box BX11 mit geplantem Standort Deutschland sind für externe verschlüsselte Sicherungen vorgesehen. Verfügbare Hostinger-Sicherungen ergänzen sie. |
| **Datum** | 2026-12-30 (Zusammenführung P8.26) |
| **Geltungsbereich** | Getrennter Backup-Speicher und Restic |
| **Grund** | Externe Kopien sollen auch nach einem vollständigen Verlust des Produktivservers erreichbar bleiben. |
| **Konsequenz** | Geänderte Bestandteile übertragen, Integrität und selektive Wiederherstellung prüfen, Zugriff und Löschung schützen sowie Speicher, Kosten und Fehler überwachen. Prüffall **PF-P8-26** ist **GEPLANT**. |
| **Relevante Alternativen** | Die spätere Einführung des S3-kompatiblen Betriebsspeichers ist durch [DEC-P8-75-001](#dec-p8-75-001) **ERSETZT**. Der ab Produktionsstart erforderliche Medienspeicher ist getrennt von der externen Sicherung zu betreiben. |
| **Abgrenzungen** | 1 TB für 3,20 € netto monatlich bzw. 38,40 € jährlich ist ein Planwert vom 30.12.2026 für die Box allein. Snapshots sind keine unabhängige Kopie. Die externe Sicherung wird unmittelbar vor Produktion eingerichtet und geprüft. Siehe [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) und [P8.31](../concept/P8-Hosting-und-Domains.md#p831--längerer-ausfall-und-verbleibendes-risiko). |
| **Offene Details** | Preis, Standort, Verfügbarkeit, Löschschutz, Bedingungen und Kapazität sind vor Beschaffung zu prüfen. |
| **Quelle** | [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-27-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-27-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Änderbare Startintervalle sind stündlich für Datenbanken, nach Veröffentlichung oder Änderung für Websites, täglich für Bilder und Dateien, täglich sowie vor kritischen Änderungen für Konfigurationen und wöchentlich für das Gesamtsystem. |
| **Datum** | 2026-12-30 (Zusammenführung P8.27) |
| **Geltungsbereich** | Änderbare Sicherungs- und Aufbewahrungsintervalle |
| **Grund** | Je nach Datenart unterscheiden sich Änderungsfrequenz und Aufwand einer Wiederherstellung. |
| **Konsequenz** | Stundenstände 24 Stunden, Tagesstände 14 Tage, Wochenstände 4 Wochen und Monatsstände 3 Monate halten. Im Master Admin konfigurierbar machen. Integrität automatisch prüfen und monatlich ausgewählte Projekte probeweise wiederherstellen. Prüffall **PF-P8-27** ist **GEPLANT**. |
| **Relevante Alternativen** | Der stündliche Startwert präzisiert die frühere tägliche Datenbanksicherung. |
| **Abgrenzungen** | Die aktive Historie von 7, 30 oder 90 Tagen, das 90-Tage-Fenster nach Vertragsende und technische Sicherungen sind unabhängig. Drei Monate sind nicht pauschal 90 Tage. |
| **Offene Details** | Zuordnung ereignisbezogener Stände, Löschung nach OQ-14, Last und praktische Einhaltung der Ziele aus [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) bleiben offen. Die laufende Archivierung und sofortige Dateisicherung ergänzen die Intervalle. |
| **Quelle** | [P8.27](../concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs--und-aufbewahrungsintervalle) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-28-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-28-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Wiederanlauf erfolgt auf Abruf ohne dauerhaft bezahlten Ersatzserver. Für denselben Ausfall gelten intern 2 Stunden für öffentliche Kundenwebsites, 4 Stunden für die Plattform und 8 Stunden für das vollständige System als Ziele. |
| **Datum** | 2026-12-30 (Zusammenführung P8.28) |
| **Geltungsbereich** | Automatisierter Wiederanlauf auf Abruf |
| **Grund** | Die Wiederherstellung muss auch ohne Zugriff auf den ausgefallenen Master Admin möglich sein. Ein ständig bezahlter Ersatzserver würde vorab laufende Kosten erzeugen. |
| **Konsequenz** | Ersatz-VPS freigeben, Infrastruktur wieder aufbauen und externen Stand prüfen. Externe Aufträge vor Wiederaufnahme abgleichen. Nach DNS-, HTTPS-, Funktions- und Integritätsprüfung stufenweise wieder in Betrieb gehen. Prüffall **PF-P8-28** ist **GEPLANT**. |
| **Relevante Alternativen** | Spätere Redundanz bleibt nach Bedarf und Owner-Freigabe möglich. |
| **Abgrenzungen** | Die drei Zeiten werden nicht addiert. Nachweise stehen aus. Die Zielwerte sind keine vertraglichen Zusagen. |
| **Offene Details** | Messbeginn gemäß [P8.121](../concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf). Erkennung, Abhängigkeiten, Bereitstellung und praktische Zielerreichung gemäß [P8.122](../concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben) prüfen. Zum Datenverlust siehe [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele), zur isolierten Speicherstörung [P8.30](../concept/P8-Hosting-und-Domains.md#p830--ausfall-des-externen-sicherungsziels) bis [P8.33](../concept/P8-Hosting-und-Domains.md#p833--rückkehr-in-den-normalbetrieb). |
| **Quelle** | [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-29-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-29-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für bestätigte Kunden-Uploads, gespeicherte Entwürfe, generierte Bilder und Logos sowie veröffentlichte Websites samt Medien gilt beim Verlust des VPS das interne Ziel von 0 Minuten. Für Konten, Bestellungen, Anfragen und Änderungen sind es 15 Minuten, für Besucherstatistik und unkritische technische Protokolle 24 Stunden. |
| **Datum** | 2026-12-31 (Zusammenführung P8.29) |
| **Geltungsbereich** | Datenverlust und Sicherungsziele |
| **Grund** | Bei rein täglicher Sicherung könnten zwischen zwei Läufen die Uploads vieler Kunden verloren gehen. Eine Datei ist nur mit korrekter Zuordnung wieder nutzbar. |
| **Konsequenz** | Vor endgültiger Bestätigung extern sichern und Integrität sowie Zuordnung prüfen. Datenbankänderungen laufend archivieren. Zahlungen und Domainvorgänge mit dem Anbieter abgleichen. Prüffall **PF-P8-29** ist **GEPLANT**. |
| **Relevante Alternativen** | Einheitliche Stundenintervalle und durchgängige maximale Absicherung aller Daten wurden zugunsten einer Staffelung verworfen. |
| **Abgrenzungen** | P8.25–P8.28 bleiben der Rahmen. Interne Tests zunächst ohne externes Ziel. Zum Produktionsstart zusätzlich externer Objektspeicher gemäß [P8.75](../concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung). Vor dem ersten echten Kunden externe Sicherung und Wiederherstellung prüfen. Für die endgültige Speicherbestätigung gilt [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers). |
| **Offene Details** | Konsistenz von Dateien und Metadaten, Last, Wiederherstellbarkeit, erreichbare Zielwerte und Messverfahren. |
| **Quelle** | [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-30-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-30-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Ausfall des externen Sicherungsziels laufen die Websites auf dem gesunden VPS weiter. Neue Dateien bleiben zunächst lokal mit dem Status „Sicherung ausstehend“. Veröffentlichungen mit ungesicherten Bestandteilen warten. |
| **Datum** | 2026-12-31 (Zusammenführung P8.30) |
| **Geltungsbereich** | Ausfall des externen Sicherungsziels |
| **Grund** | Ein Ausfall des Speichers betrifft die Datensicherung, während der Webserver weiterhin erreichbar sein kann. |
| **Konsequenz** | Den Master Admin sofort warnen, weitere Uploads vor kritischer Speichererschöpfung anhalten, Übertragungen kontrolliert wiederholen und nach Rückkehr die Vollständigkeit prüfen. Prüffall **PF-P8-30** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein pauschaler Stillstand aller Websites ist für diesen Störfall nicht vorgesehen. |
| **Abgrenzungen** | Nur extern bestätigte Stände fallen unter das Nullverlustziel. Ein vollständiger VPS-Verlust unterliegt P8.28. |
| **Offene Details** | Warteschlange über Neustarts, Ressourcengrenzen, freie Reserven und Geschwindigkeit der Nachsicherung nachweisen. |
| **Quelle** | [P8.30](../concept/P8-Hosting-und-Domains.md#p830--ausfall-des-externen-sicherungsziels) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-31-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-31-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Produktionsstart ist ein externer Backup-Anbieter vorgesehen. MAGICKS geht bei Störung automatisch in den Notbetrieb und alarmiert den Owner. Bei Überschreitung des 15-Minuten-Ziels folgen eine kritische Warnung und gezielte Einschränkungen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.31) |
| **Geltungsbereich** | Längerer Ausfall und verbleibendes Risiko |
| **Grund** | Die Startkosten sollen tragbar bleiben. Ein langer Rückstand erhöht das Risiko bei zusätzlichem Verlust des VPS. |
| **Konsequenz** | Schwellenwerte im Master Admin steuern und einen zweiten unabhängigen Anbieter als Ausbauoption vorsehen. Der Owner entscheidet über seine Aktivierung. Prüffall **PF-P8-31** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein durchgehend aktiver zweiter Anbieter und ein Betrieb ohne weitere Einschränkungen wurden zurückgestellt. |
| **Abgrenzungen** | Das Restrisiko eines Doppelausfalls wird bewusst akzeptiert. Kein garantierter Schutz bei Ausfall beider Systeme. |
| **Offene Details** | Ausbaubedarf anhand der Kundenzahl, Wirtschaftlichkeit und des Schutzbedarfs prüfen. Die Wirksamkeit der unabhängigen Alarmierung aus [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) und [P8.50](../concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) ist noch nachzuweisen. |
| **Quelle** | [P8.31](../concept/P8-Hosting-und-Domains.md#p831--längerer-ausfall-und-verbleibendes-risiko) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-32-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-32-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Im kritischen Notbetrieb bleiben Live-Seiten, Portal, Anmeldung, MIA-Beratung und Domainabfragen grundsätzlich verfügbar. Neue Bestellungen, Domainregistrierungen und Veröffentlichungen mit ungesicherten Daten pausieren. |
| **Datum** | 2026-12-31 (Zusammenführung P8.32) |
| **Geltungsbereich** | Funktionen im kritischen Notbetrieb |
| **Grund** | Geschäftskritische Verpflichtungen benötigen andere Schutzmaßnahmen als eine Auskunft oder ein Entwurf. |
| **Konsequenz** | Uploads begrenzt lokal annehmen, Entwürfe erhalten und neue KI-Erstellungen einreihen. Fällige Domainverlängerungen gesondert sichern. Eingehende Zahlungen später abgleichen. Prüffall **PF-P8-32** ist **GEPLANT**. |
| **Relevante Alternativen** | Die pauschale Sperre der gesamten Plattform entfällt zugunsten der funktionsbezogenen Behandlung. |
| **Abgrenzungen** | Andere Sperren gelten weiter. Ein Auftrag in der Warteschlange ersetzt keine Bestellung oder Freigabe. |
| **Offene Details** | P9 und P10 konkretisieren Warteschlange, Funktionsstatus, Rechte und Nachbearbeitung. |
| **Quelle** | [P8.32](../concept/P8-Hosting-und-Domains.md#p832--funktionen-im-kritischen-notbetrieb) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-33-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-33-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nach einer isolierten Backup-Störung erfolgt die Rückkehr zum Normalbetrieb automatisch, sobald Speicher, Nachsicherung, Integrität, Datenbank, offene Aufträge und Reserven geprüft sind. |
| **Datum** | 2026-12-31 (Zusammenführung P8.33) |
| **Geltungsbereich** | Rückkehr in den Normalbetrieb |
| **Grund** | Eine nächtliche Erholung soll ohne unnötige Wartezeit möglich sein. Ein erreichbarer Speicher belegt noch keine vollständige Wiederherstellung. |
| **Konsequenz** | Bei Erfolg den Owner informieren. Bei Unstimmigkeiten nur betroffene Funktionen sperren und zur manuellen Prüfung und Freigabe vorlegen. Prüffall **PF-P8-33** ist **GEPLANT**. |
| **Relevante Alternativen** | Vollautomatik ohne vollständige Prüfung und generelle manuelle Freigabe wurden verworfen. |
| **Abgrenzungen** | Die gesonderte Freigabe beim vollständigen Wiederanlauf nach P8.28 bleibt bestehen. |
| **Offene Details** | Prüfnachweise, Zuordnung betroffener Funktionen und Freigabeverlauf in P9 und P10 ausarbeiten. |
| **Quelle** | [P8.33](../concept/P8-Hosting-und-Domains.md#p833--rückkehr-in-den-normalbetrieb) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-34-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-34-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die tatsächliche Auswirkung steuert die Kundeninformation. Hinweise erscheinen direkt am Upload, an der betroffenen Funktion oder im Portal. Bei längerem Website-Ausfall ist eine automatische E-Mail vorgesehen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.34) |
| **Geltungsbereich** | Kundeninformation bei Störungen |
| **Grund** | Kunden brauchen eine konkrete Information zu ihrer Leistung. Mehrfachmeldungen zu derselben internen Ursache erschweren die Einordnung. |
| **Konsequenz** | Betroffene Kunden und Versandhistorie anzeigen, Schwellen und mehrsprachige Vorlagen pflegen, Sondermitteilungen ermöglichen und nach einer gemeldeten Störung Entwarnung geben. Prüffall **PF-P8-34** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine Nachricht bei jedem internen Fehler und ausschließlich interne Kommunikation wurden verworfen. |
| **Abgrenzungen** | Bestätigter Datenverlust wird persönlich eskaliert und gesondert kommuniziert. Verbindliche Informationspflichten bleiben unabhängig von Einstellungen. |
| **Offene Details** | [P8.51](../concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) legt Meldestufen und Fristbeginn fest. Nachweis des unabhängigen Kundenversands nach [P8.52](../concept/P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall) und Prüfung der Kommunikationspflichten in P12 bleiben offen. |
| **Quelle** | [P8.34](../concept/P8-Hosting-und-Domains.md#p834--kundeninformation-bei-störungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-35-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-35-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Kontaktanfragen erhalten eine Vorgangsnummer und werden bis zur bestätigten Übergabe an den Maildienst oder zum Fristende geschützt zwischengespeichert. Eindeutige Fehler erlauben kontrollierte Wiederholungen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.35) |
| **Geltungsbereich** | Kontaktanfragen bei Zustellstörungen |
| **Grund** | Eine verlorene Anfrage kann einem Unternehmen einen Auftrag kosten. Eine doppelte Zustellung kann zu doppelter Bearbeitung führen. |
| **Konsequenz** | Bei fehlgeschlagener Speicherung keinen Eingang bestätigen. Alternative Kontaktwege zeigen. Im Master Admin Vorgänge, betroffene Websites und kontrollierten Neuversand anbieten. Prüffall **PF-P8-35** ist **GEPLANT**. |
| **Relevante Alternativen** | Bloßer Direktversand und eine Warteschlange ohne kontrollierte Statusführung wurden verworfen. |
| **Abgrenzungen** | Technischer Status ohne standardmäßigen Zugriff auf Inhalte. Kein dauerhaftes Archiv, keine automatische KI-Auswertung. Übergabe an einen Maildienst belegt keinen Postfacheingang. |
| **Offene Details** | Statusabgleich, Berechtigungen, Zustellweg, Nachweis und Verhalten beim Sicherungsausfall in P9 und P12 klären. |
| **Quelle** | [P8.35](../concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-36-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-36-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor Veröffentlichung wird die Hauptadresse verifiziert. Eine freiwillige, verifizierte und ausdrücklich freigegebene Ersatzadresse steht in allen drei Mietpaketen ohne Aufpreis zur Verfügung. |
| **Datum** | 2026-12-31 (Zusammenführung P8.36) |
| **Geltungsbereich** | Verifizierte Empfänger und Ersatzadresse |
| **Grund** | Ein volles oder entfallenes Postfach kann die Zustellung verhindern. Eine beliebige Kontaktadresse ist kein autorisierter Ersatzempfänger. |
| **Konsequenz** | Rückmeldungen auswerten, erlaubten Ersatzweg nur bei bestätigtem Fehlschlag und vorhandener Nachricht nutzen. Portal, Vertragskontakt, Testmail und Warnungen im Master Admin vorsehen. Prüffall **PF-P8-36** ist **GEPLANT**. |
| **Relevante Alternativen** | Alleinige Warnung oder unbedingte Weiterleitung an eine zweite Adresse wurden verworfen. |
| **Abgrenzungen** | Die separate Vertragsadresse dient der Benachrichtigung. Nach Inhaltslöschung ist kein Neuversand möglich. |
| **Offene Details** | Verifizierung, Rückmeldung des Maildienstes, Umgang mit verspäteten Fehlern und sensiblen Anfragen prüfen. |
| **Quelle** | [P8.36](../concept/P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-37-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-37-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für alle drei Mietpakete beträgt der änderbare Startwert der Zustellfrist höchstens 72 Stunden ab Eingang. Sobald die Übergabe an den Maildienst für das Unternehmen bestätigt ist, wird der Nachrichtentext sofort automatisch gelöscht. |
| **Datum** | 2026-12-31 (Zusammenführung P8.37) |
| **Geltungsbereich** | Zustellfrist und Löschung des Nachrichtentextes |
| **Grund** | Vorübergehende Störungen sollen überbrückt werden, ohne ein Nachrichtenarchiv aufzubauen. |
| **Konsequenz** | Ein neuer Versuch verlängert die Frist nicht. Dauerhafte Fehler sofort melden und bei weiter offenem Vorgang vor Ablauf erneut warnen. Nach endgültigem Fehlschlag spätestens bei Fristende löschen. Prüffall **PF-P8-37** ist **GEPLANT**. |
| **Relevante Alternativen** | Verwerfen nach dem ersten Fehler oder unbefristete Aufbewahrung. |
| **Abgrenzungen** | Der technische Verlauf enthält keinen Nachrichtentext. Die Besucherbestätigung ist keine Übergabe an das Unternehmen. Für Dateien gilt zusätzlich P8.43. |
| **Offene Details** | Gemäß [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) auch bei unklarem Ausgang Text und Anhänge spätestens bei Fristende löschen. Statusabgleich, Löschung aus Sicherungen und Nachweise in P9 und P12 klären. |
| **Quelle** | [P8.37](../concept/P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-38-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-38-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Alle Pakete erhalten einen unsichtbaren Basisschutz durch Honeypot, Begrenzung der Anfragen und Erkennung wiederholter identischer Nachrichten. Zusätzliche Prüfungen sind bei Auffälligkeiten vorgesehen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.38) |
| **Geltungsbereich** | Mehrstufiger Schutz vor Formularmissbrauch |
| **Grund** | Die Formulare sollen einfach bedienbar bleiben und Missbrauch sowie unnötige Versandkosten begrenzen. |
| **Konsequenz** | Im Master Admin sind Schutzstufen, Anfragen, blockierte Versuche, auffällige Websites und geschätzte vermiedene Versandkosten sichtbar. Prüffall **PF-P8-38** ist **GEPLANT**. |
| **Relevante Alternativen** | Dauerhafte Zusatzprüfung bei jeder Einsendung oder alleiniger Schutz durch ein Prüffeld. |
| **Abgrenzungen** | Turnstile ist eine Option. Keine automatische KI-Auswertung. Ersparnisse bleiben Schätzungen. |
| **Offene Details** | Datensparsame Erkennung, Grenzen, Fehlalarme und barrierearme Zusatzprüfung nachweisen. |
| **Quelle** | [P8.38](../concept/P8-Hosting-und-Domains.md#p838--mehrstufiger-schutz-vor-formularmissbrauch) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-39-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-39-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die Website bestätigt den erfolgreichen Eingang. Die zusätzliche Bestätigungsmail an den Besucher ist in allen Paketen enthalten, je Formular einschaltbar und anfangs ausgeschaltet. |
| **Datum** | 2026-12-31 (Zusammenführung P8.39) |
| **Geltungsbereich** | Eingangsbestätigung für Besucher |
| **Grund** | Das Unternehmen kann die Ansprache an seine Marke und die Sprache der Website anpassen. |
| **Konsequenz** | Erst nach erfolgreicher Annahme und Spamprüfung versenden. Der Kunde kann den Text bearbeiten und MIA auf Wunsch für eine Vorlage nutzen. Versandgrenzen und Kosten im Master Admin beobachten. Prüffall **PF-P8-39** ist **GEPLANT**. |
| **Relevante Alternativen** | Automatische E-Mail bei jeder Einsendung oder ausschließlich Bestätigung im Browser. |
| **Abgrenzungen** | Keine sensiblen Inhalte in der Bestätigung und keine Übergabe eingegangener Anfragen an MIA. Der Eingang ist keine Zustellgarantie. |
| **Offene Details** | Versandgrenzen, Missbrauchsschutz, Sprachauswahl und Vorlagenprüfung konkretisieren. |
| **Quelle** | [P8.39](../concept/P8-Hosting-und-Domains.md#p839--eingangsbestätigung-für-besucher) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-40-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-40-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Standardmäßig wird eine zentrale MAGICKS-Versanddomain mit dem Unternehmen als Anzeigename verwendet. Verifizierte Kundendomains sind optional. Die Antwortadresse folgt der Nachrichtenrichtung. |
| **Datum** | 2026-12-31 (Zusammenführung P8.40) |
| **Geltungsbereich** | Versanddomain und Antwortadressen |
| **Grund** | Besucher und Unternehmen sollen einander direkt antworten können. |
| **Konsequenz** | Bei unterstützten, von MAGICKS verwalteten Domains die Einrichtung automatisieren. Konfiguration und Status im Master Admin zeigen. Prüffall **PF-P8-40** ist **GEPLANT**. |
| **Relevante Alternativen** | Obligatorische Kundendomain oder Versand unter der eingegebenen Besucheradresse. |
| **Abgrenzungen** | Kein MAGICKS-Mail-Paket erforderlich. Die Vormerkung für Plattformmails in P9 legt den Formularversand nicht fest. |
| **Offene Details** | Konkrete Domain, Versanddienst, Verifizierung und Verhalten bei ungültigen Antwortadressen klären. |
| **Quelle** | [P8.40](../concept/P8-Hosting-und-Domains.md#p840--versanddomain-und-antwortadressen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-41-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-41-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Anhänge sind je Formular zunächst ausgeschaltet. Der Kunde kann sie aktivieren und Typen, Anzahl und Größe innerhalb der Paketgrenzen einstellen. Nur geprüfte und freigegebene Dateien erhalten geschützte Downloadlinks. |
| **Datum** | 2026-12-31 (Zusammenführung P8.41) |
| **Geltungsbereich** | Optionale Anhänge im Kontaktformular |
| **Grund** | Besucher können beispielsweise Schadensbilder übermitteln, ohne ungeprüfte Dateien direkt in Postfächern zu verteilen. |
| **Konsequenz** | Speicherbedarf und Kosten im Master Admin anzeigen. Automatische Löschung gemäß P8.43 einplanen. Prüffall **PF-P8-41** ist **GEPLANT**. |
| **Relevante Alternativen** | Direkte Mailanhänge oder dauerhafte Aufnahme in die Kundenmediathek. |
| **Abgrenzungen** | Keine automatische KI-Auswertung und keine Anrechnung auf das Bilderkontingent. Sensible Dokumente erfordern gesonderte Prüfung. |
| **Offene Details** | Zugang, Formatauswahl, Fehler und temporäre Dateien sind in [P8.44](../concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) bis [P8.47](../concept/P8-Hosting-und-Domains.md#p847--bereinigung-nicht-abgesendeter-uploads) konkretisiert. Prüfverfahren, konkrete Office-Varianten und sensible Inhalte in P9 und P12 klären. |
| **Quelle** | [P8.41](../concept/P8-Hosting-und-Domains.md#p841--optionale-anhänge-im-kontaktformular) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-42-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-42-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Konfigurierbare Startwerte pro Anfrage sind bei ONE 3 Dateien mit zusammen 10 MB, bei BUSINESS 5 mit 25 MB und bei PRO 10 mit 50 MB. Sicherheitsprüfung und geschützte Links sind jeweils ohne Aufpreis enthalten. |
| **Datum** | 2026-12-31 (Zusammenführung P8.42) |
| **Geltungsbereich** | Inklusivumfang und Grenzen pro Anfrage |
| **Grund** | Anzahl und Gesamtgröße begrenzen den Aufwand auch bei vielen kleinen oder wenigen großen Dateien. |
| **Konsequenz** | Beide Grenzen zusammen prüfen, bei Überschreitung den Grund anzeigen und spätere Erweiterungen über das Pricebook ermöglichen. Prüffall **PF-P8-42** ist **GEPLANT**. |
| **Relevante Alternativen** | Einheitliche Grenze für alle Pakete oder Größenlimit nur je Einzeldatei. |
| **Abgrenzungen** | Die Zahl enthaltener Formulare bleibt 1, 3 und 10. Der Vorschlag für weitere Formulare ist unabhängig von Dateianhängen. |
| **Offene Details** | Größenberechnung, Gesamtgrenzen nach [P8.48](../concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen), Speicher, Übertragung, Bereinigung und Wirtschaftlichkeit vor dem Marktstart prüfen. |
| **Quelle** | [P8.42](../concept/P8-Hosting-und-Domains.md#p842--inklusivumfang-und-grenzen-pro-anfrage) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-43-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-43-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | In allen Paketen beträgt die konfigurierbare Abruffrist anfangs sieben Tage ab bestätigter Übergabe an den Maildienst für das Unternehmen. Bei endgültigem Fehlschlag ohne Übergabe werden die Anhänge spätestens 72 Stunden nach Eingang gelöscht. |
| **Datum** | 2026-12-31 (Zusammenführung P8.43) |
| **Geltungsbereich** | Abruf und Löschung der Anhänge |
| **Grund** | Ein später Versand soll die verfügbare Abrufzeit für das Unternehmen nicht verkürzen. |
| **Konsequenz** | Das Ablaufdatum mit Uhrzeit in der Mail anzeigen. Vorzeitige Löschung durch den berechtigten Kunden erlauben. Bei Ablauf automatisch löschen und nach jeder Löschung den Zugriff unterbinden. Prüffall **PF-P8-43** ist **GEPLANT**. |
| **Relevante Alternativen** | Frist ab Upload oder erst ab dem ersten Download. |
| **Abgrenzungen** | Der Nachrichtentext wird nach bestätigter Übergabe sofort gelöscht. Die Wartezeit kann zur Abruffrist hinzukommen. Es entsteht kein Archiv. |
| **Offene Details** | Ablaufzeitpunkt bei verzögerter Übergabe, technische Umsetzung von [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen), Löschkonzept, Sicherungen und Zugang nach [P8.44](../concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) in P9 und P12 prüfen. |
| **Quelle** | [P8.43](../concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-44-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-44-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Geschützte Anhänge lassen sich mit passender Portalberechtigung direkt oder mit Einmalcode an die für diese Anfrage autorisierte Empfängeradresse abrufen. Alle drei Pakete enthalten beide Wege. |
| **Datum** | 2026-12-31 (Zusammenführung P8.44) |
| **Geltungsbereich** | Zugriff auf Formularanhänge |
| **Grund** | Eine weitergeleitete E-Mail soll für sich genommen keine Dateien freigeben. Ein reiner Abruf soll keinen zusätzlichen Portalplatz erfordern. |
| **Konsequenz** | Projekt, Freigabe, Ablauf und Löschstatus prüfen. Im Master Admin Zugriffe, Auffälligkeiten, Verbrauch und Kosten anzeigen und Codegrenzen einstellbar machen. Prüffall **PF-P8-44** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein frei nutzbarer Link oder ein verpflichtendes Portalbenutzerkonto für jeden Abruf. |
| **Abgrenzungen** | Keine neuen Portalrechte, keine Fristverlängerung und keine reguläre Einsicht in Inhalte durch den Master Admin. Der Code setzt Zugriff auf das Empfängerpostfach voraus. |
| **Offene Details** | Codegültigkeit, Versuchslimits, Widerruf, Adresswechsel und sensible Dateien in P9 und P12 prüfen. |
| **Quelle** | [P8.44](../concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-45-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-45-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei aktivierten Anhängen sind JPG, JPEG, PNG, WebP, HEIC und PDF standardmäßig vorgesehen. Word und Excel sind nach zusätzlicher Sicherheitsprüfung optional. Archive und ausführbare Dateien bleiben ausgeschlossen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.45) |
| **Geltungsbereich** | Zulässige Dateiformate je Formular |
| **Grund** | Branchen haben unterschiedliche Anforderungen an die eingereichten Unterlagen. |
| **Konsequenz** | Der Master Admin begrenzt die Auswahl global. Kunden konfigurieren innerhalb dieser Auswahl die Formate pro Formular. Prüffall **PF-P8-45** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur Bilder und PDF oder pauschale Aktivierung aller Office-Formate. |
| **Abgrenzungen** | Anhänge bleiben standardmäßig aus. Videos sind eine spätere Option. Grenzen je Anfrage und gesonderte Prüfung sensibler Inhalte bleiben bestehen. |
| **Offene Details** | Konkrete Office-Varianten und Eignung der Prüfverfahren für jedes erlaubte Format klären. |
| **Quelle** | [P8.45](../concept/P8-Hosting-und-Domains.md#p845--zulässige-dateiformate-je-formular) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-46-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-46-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei einem fehlerhaften Anhang bleiben Text und gültige Dateien erhalten. Ersetzen oder Entfernen ist möglich. Der Versand ohne betroffene Datei erfordert eine bewusste Bestätigung. |
| **Datum** | 2026-12-31 (Zusammenführung P8.46) |
| **Geltungsbereich** | Fehler bei einzelnen Anhängen |
| **Grund** | Ein einzelner Fehler soll weder die ganze Anfrage vernichten noch unbemerkt unvollständige Unterlagen erzeugen. |
| **Konsequenz** | Betroffene Datei und Grund anzeigen, Ersatz erneut prüfen und Fehler statistisch erfassen. Prüffall **PF-P8-46** ist **GEPLANT**. |
| **Relevante Alternativen** | Gesamte Anfrage abweisen oder unbemerkt nur einen Teil versenden. |
| **Abgrenzungen** | Die Sicherheitsprüfung und die Paketgrenzen bleiben wirksam. Ausstehende Prüfungen bewirken keine Freigabe. |
| **Offene Details** | Rückmeldung bei verzögerter oder technisch nicht verfügbarer Prüfung und zugängliche Fehlerdarstellung konkretisieren. |
| **Quelle** | [P8.46](../concept/P8-Hosting-und-Domains.md#p846--fehler-bei-einzelnen-anhängen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-47-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-47-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ungesendete Formulardateien nach anfangs 60 Minuten Inaktivität automatisch löschen. Entfernte Dateien und bei ausdrücklichem Abbruch alle zugehörigen temporären Dateien sofort löschen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.47) |
| **Geltungsbereich** | Bereinigung nicht abgesendeter Uploads |
| **Grund** | Abgebrochene Besucheranfragen sollen keinen dauerhaft belegten Speicher hinterlassen. |
| **Konsequenz** | Frist, Speicherverbrauch und Bereinigung im Master Admin abbilden. Ungesendete Dateien aus regulärer Sicherung und Kundenmediathek heraushalten. Prüffall **PF-P8-47** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein Tag Aufbewahrung oder allein das Schließen des Browserfensters als Löschsignal. |
| **Abgrenzungen** | Nach Annahme gelten die Zustell- und Abruffristen aus P8.37 und P8.43. Keine Änderung der Sicherungsziele für bestätigte Projektdateien. |
| **Offene Details** | Letzte Aktivität, Ausschluss aus regulären Sicherungen und Übergang in eine angenommene Anfrage bei gleichzeitig fälliger Bereinigung absichern. |
| **Quelle** | [P8.47](../concept/P8-Hosting-und-Domains.md#p847--bereinigung-nicht-abgesendeter-uploads) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-48-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-48-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Paket konfigurierbare Gesamtgrenzen, Warnungen und Überwachung der gesamten VPS-Belegung vorsehen. Bei kritischer Last zunächst neue Anhänge begrenzen und Anfragen ohne Dateien weiter ermöglichen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.48) |
| **Geltungsbereich** | Gesamtverbrauch und Speichergrenzen |
| **Grund** | Viele einzeln zulässige Uploads können zusammen Speicherreserven des gemeinsamen Servers aufbrauchen. |
| **Konsequenz** | Verbrauch, Verlauf, Tages- und Monatsvolumen, Auffälligkeiten und tatsächliche Kosten je Kunde und Website zeigen. Individuelle Erhöhungen im Master Admin ermöglichen. Prüffall **PF-P8-48** ist **GEPLANT**. |
| **Relevante Alternativen** | Starre Kontingente oder unbegrenzte Nutzung ohne wirksame Gesamtgrenze. |
| **Abgrenzungen** | Kein automatischer Zukauf. Bestehende Grenzen je Anfrage und Löschfristen bleiben wirksam. Eine positive Eingangsbestätigung setzt weiterhin erfolgreiche Speicherung voraus. |
| **Offene Details** | Paketwerte, Warnschwellen, Wiederfreigabe und Kosten anhand praktischer Messungen bestimmen. |
| **Quelle** | [P8.48](../concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-49-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-49-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die lokale Überwachung wird vor Produktionsbeginn durch unabhängige Außenüberwachung ergänzt. HetrixTools ist bevorzugter Kandidat, UptimeRobot die Alternative. Ein kostenloser Einstieg ist gewünscht. |
| **Datum** | 2026-12-31 (Zusammenführung P8.49) |
| **Geltungsbereich** | Unabhängige Außenüberwachung |
| **Grund** | Bei Ausfall des einzigen VPS kann zugleich die lokale Alarmierung ausfallen. |
| **Konsequenz** | Die zentralen Ziele nach P8.58 von außen beobachten. Ergebnisse über die Anbieterschnittstelle in den Master Admin übernehmen und die unabhängigen Meldewege prüfen. Prüffall **PF-P8-49** ist **GEPLANT**. |
| **Relevante Alternativen** | Rein lokale Überwachung oder dauerhaft bezahlter zweiter Monitoringserver. |
| **Abgrenzungen** | Ergänzt DEC-P8-24-001 hinsichtlich Zeitpunkt und Umfang. Keine Anbieterbindung, keine automatische Kostenfreigabe. Die Referenzwebsite ersetzt keine Einzelprüfung. |
| **Offene Details** | Tarifgrenzen, Intervalle, Schnittstelle und Ausfallfolgen gemäß [P8.119](../concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben) sowie die Alarmfolge von [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](../concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) vor Produktion nachweisen. |
| **Quelle** | [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-50-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-50-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Owner nach Dringlichkeit alarmieren. E-Mail und SMS sind die geplanten Startkanäle. Bei VPS-Ausfall den Owner direkt über den externen Dienst erreichen, auch bei Ausfall der KI. |
| **Datum** | 2026-12-31 (Zusammenführung P8.50) |
| **Geltungsbereich** | Persönliche Alarmierung des Owners |
| **Grund** | Ein gemeinsamer Ausfall erfordert eine verlässliche Meldung, auch ohne Zugriff auf MAGICKS. |
| **Konsequenz** | Regeln extern hinterlegen, im Master Admin soweit unterstützt verwalten, Ursachen bündeln, bei ausbleibender Bestätigung kritische Alarme wiederholen und nach Behebung entwarnen. Prüffall **PF-P8-50** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur E-Mail oder gleichzeitige Meldung jedes Ereignisses auf allen Kanälen. |
| **Abgrenzungen** | [DEC-P8-67-001](#dec-p8-67-001) ersetzt die bisherige Startwahl in diesem Eintrag. Telegram ist zurückgestellt, Anrufe sind zum Start nicht vorgesehen. Kritische Alarme bleiben auch in Ruhezeiten aktiv. Der Kundenversand bleibt eigenständig. |
| **Offene Details** | Die konfigurierbaren Startwerte stehen in [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](../concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme). Unabhängiges Postfach, SMS-Zustellung, Kosten, Quittierung und Synchronisation gemäß [P8.119](../concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben) nachweisen. |
| **Quelle** | [P8.50](../concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-51-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-51-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nach bestätigtem Ausfall intern sofort alarmieren. Kundenfristen ab zuverlässig belegtem Ausfallbeginn zählen, sonst ab Bestätigung. Für Kunden sind Portalhinweis nach 5 Minuten, E-Mail nach 15 Minuten, Aktualisierung nach 60 Minuten und anschließend alle 2 Stunden als konfigurierbare Stufen vorgesehen. Nach Behebung entwarnen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.51) |
| **Geltungsbereich** | Zeitplan für Kundenmeldungen bei Website-Ausfällen |
| **Grund** | Betroffene Kunden brauchen einen nachvollziehbaren Verlauf ohne Mehrfachmeldungen aus derselben Ursache. |
| **Konsequenz** | Bei Bestätigung fällige Stufen bündeln. Ist die E-Mail-Schwelle erreicht, sofort einmal mailen. Mehrsprachige Vorlagen, Schwellen, betroffene Kunden und Historie im Master Admin führen. Nach Wiederherstellung nur zuvor Informierte benachrichtigen und weitere Erinnerungen beenden. Prüffall **PF-P8-51** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine Kundenmail bereits nach fünf Minuten oder erstmals nach einer Stunde. |
| **Abgrenzungen** | Präzisiert DEC-P8-34-001. Die sofortige interne Alarmierung ist bestätigt. Die 15 Minuten sind eine Meldeschwelle, kein Prüfintervall. |
| **Offene Details** | Zuverlässigkeit der Zeitnachweise, später eintreffende Belege, Versandabgleich und Informationspflichten in P12 prüfen. Der Fristbeginn ist entschieden. |
| **Quelle** | [P8.51](../concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-52-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-52-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei vollständigem VPS-Ausfall soll ein externer Dienst auf Abruf die gestaffelten Kundenmeldungen und die Entwarnung unabhängig von der MAGICKS-Plattform übernehmen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.52) |
| **Geltungsbereich** | Kundenversand bei vollständigem Serverausfall |
| **Grund** | Die persönliche Meldung an den Owner erreicht die betroffenen Kunden noch nicht. Der reguläre Versandprozess kann mit dem Server ausfallen. |
| **Konsequenz** | Minimale Empfängerzuordnung vorhalten, externe Störung übernehmen und die reguläre Verarbeitung erst nach Abgleich der Versandstände fortsetzen. Prüffall **PF-P8-52** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur manueller Notfallversand oder ein dauerhaft betriebener zweiter VPS. |
| **Abgrenzungen** | Cloudflare Workers und Resend bleiben Prüfkandidaten. Kein vollständiger Kundendatenbestand, keine zweite automatische Zustellung. Der Wiederanlauf nach P8.28 bleibt getrennt. |
| **Offene Details** | Zuordnung und Aktualität, Zugriffsrechte, Löschung, Zuständigkeitswechsel, Abhängigkeiten, Kosten und Ausfall des Notfalldienstes vor Produktion prüfen. |
| **Quelle** | [P8.52](../concept/P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-53-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-53-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine unabhängige öffentliche Statusseite unter der vorgesehenen Adresse status.magicks.de ergänzt die privaten Ansichten im Kundenportal und Master Admin. |
| **Datum** | 2026-12-31 (Zusammenführung P8.53) |
| **Geltungsbereich** | Öffentliche Statusseite und private Betriebsansichten |
| **Grund** | Allgemeine Betriebsinformationen müssen auch bei einem Ausfall des Kundenportals verfügbar sein. Einzelne Kundenprojekte bleiben vertraulich. |
| **Konsequenz** | Öffentliche Dienstzustände und Wartungen getrennt von privaten Projektwerten anzeigen. Im Master Admin Meldungen und öffentliche Inhalte steuern. Prüffall **PF-P8-53** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur Direktmeldungen oder Veröffentlichung aller einzelnen Kundenwebsites. |
| **Abgrenzungen** | Öffentlich ausschließlich zusammengefasste Angaben. Kunden sehen ihre berechtigten Projekte. Keine Ersetzung direkter Kundenmails. |
| **Offene Details** | Anbieteroption, eigene Domain, Erreichbarkeit und redaktionelle Pflege ohne MAGICKS-VPS sowie Kosten prüfen. |
| **Quelle** | [P8.53](../concept/P8-Hosting-und-Domains.md#p853--öffentliche-statusseite-und-private-betriebsansichten) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-54-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-54-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Wartungen flexibel, möglichst unterbrechungsfrei und unter Berücksichtigung der Zeitzonen planen. Bei erwarteter Einschränkung möglichst 48 Stunden vorher informieren. Dringende Sicherheitsupdates jederzeit ermöglichen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.54) |
| **Geltungsbereich** | Flexible Wartungsplanung |
| **Grund** | Ein einziges festes Zeitfenster passt nicht zu allen Zeitzonen. Kunden sollen planbare Einschränkungen rechtzeitig kennen. |
| **Konsequenz** | Kalender, Zuständigkeiten, betroffene Systeme, Wiederherstellungsplan, Ankündigung und tatsächliche Ausfallzeit führen. Bei Überziehung automatisch den Störungsprozess starten. Prüffall **PF-P8-54** ist **GEPLANT**. |
| **Relevante Alternativen** | Festes wöchentliches Wartungsfenster oder ausschließlich kurzfristige Wartung nach Bedarf. |
| **Abgrenzungen** | Nur erwartete Auswirkungen im betroffenen Zeitraum bei Alarmen berücksichtigen. Andere Fehler nicht ausblenden. Die Ankündigungsfrist ist kein Sicherheitsaufschub. |
| **Offene Details** | Ankündigungsablauf, Zeitzonendarstellung und Übergang in den Störungsprozess im Detail klären. |
| **Quelle** | [P8.54](../concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-55-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-55-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für Kundenwebsites gilt ein internes Ziel von 99,9 % Verfügbarkeit. Zum Start keine vertragliche Prozentgarantie und keine automatische Gutschrift allein wegen Unterschreitung des Ziels. |
| **Datum** | 2026-12-31 (Zusammenführung P8.55) |
| **Geltungsbereich** | Internes Verfügbarkeitsziel für Kundenwebsites |
| **Grund** | Der Betrieb auf zunächst einem eigenen VPS soll an einem messbaren Qualitätsziel beurteilt werden. Seine tatsächliche Verfügbarkeit ist noch nachzuweisen. |
| **Konsequenz** | Gemessene Werte anzeigen, Wartung und ungeplante Ausfälle trennen und die Zielerreichung gemäß P8.56 auswerten. Prüffall **PF-P8-55** ist **GEPLANT**. |
| **Relevante Alternativen** | Kein festes Qualitätsziel oder sofortige vertragliche Garantie. |
| **Abgrenzungen** | Kein Ausschluss anderweitiger Ansprüche. Keine Änderung der Wiederanlauf- und Sicherungsziele. Spätere SLA-Angebote bleiben möglich. |
| **Offene Details** | Vertragsregelungen und mögliche Ansprüche in P12 prüfen. Redundanz und Wirtschaftlichkeit eines späteren SLA gesondert beurteilen. |
| **Quelle** | [P8.55](../concept/P8-Hosting-und-Domains.md#p855--internes-verfügbarkeitsziel-für-kundenwebsites) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-56-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-56-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das interne Ziel über die letzten 365 Tage bewerten. Weitere Ansichten umfassen 24 Stunden, 7, 30 und 90 Tage. Bei neuen Websites ab erfolgreicher Veröffentlichung messen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.56) |
| **Geltungsbereich** | Messzeiträume und Auswertung der Verfügbarkeit |
| **Grund** | Kurze Zeitfenster zeigen aktuelle Verschlechterungen. Ein rollierendes Jahr ermöglicht die längerfristige Bewertung. |
| **Konsequenz** | Einzelwerte und Plattformverlauf, mittlere Antwortzeiten, Häufigkeiten, Dauer, Vergleiche und Trends anzeigen. Wartung getrennt sowie die Gesamtverfügbarkeit einschließlich Wartung ausweisen. Prüffall **PF-P8-56** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur Monatswerte oder ausschließlich ein Jahreswert ohne kurzfristige Auswertungen. |
| **Abgrenzungen** | Keine Hochrechnung vor Veröffentlichung und keine erfundenen Messdaten. Teilstörungen und unbekannte Zeiträume gesondert ausweisen. |
| **Offene Details** | Auswertungsverfahren bei Wartung, Messlücken und überlappenden Vorfällen, Plattformaggregation und Warnschwellen klären. |
| **Quelle** | [P8.56](../concept/P8-Hosting-und-Domains.md#p856--messzeiträume-und-auswertung-der-verfügbarkeit) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-57-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-57-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Sechs Zustände unterscheiden. Betriebsbereit, eingeschränkt, Teilstörung, ausgefallen, Wartung und unbekannt werden mit Text und ergänzender Farbe angezeigt. Vollständige Ausfälle zählen zur Ausfallzeit. |
| **Datum** | 2026-12-31 (Zusammenführung P8.57) |
| **Geltungsbereich** | Betriebszustände und Teilstörungen |
| **Grund** | Eine abrufbare Startseite kann einen defekten Kundenweg verdecken. Eine fehlende Messung belegt keinen Ausfall. |
| **Konsequenz** | Kontrollprüfungen, getrennte Teilstörungsstatistik, Alarm bei kritischem Funktionsfehler und projektbezogene Prüfprotokolle mit einstellbaren Schwellen vorsehen. Prüffall **PF-P8-57** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur die Erreichbarkeit werten oder jeden Einzelfehler als Totalausfall einstufen. |
| **Abgrenzungen** | Teilstörungen getrennt von Vollausfällen erfassen. Wartung und fehlende Messwerte bleiben erkennbar. Aus einem alten Erfolg folgt keine aktuelle Vollprüfung. |
| **Offene Details** | Priorität gleichzeitiger Zustände, Aktualität der Messwerte und Kriterien für Schweregrad und Bestätigung prüfen. |
| **Quelle** | [P8.57](../concept/P8-Hosting-und-Domains.md#p857--betriebszustände-und-teilstörungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-58-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-58-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die drei zentralen Ziele je Minute extern prüfen. Jede Kundenwebsite startet mit einer leichten lokalen Prüfung alle 30 Minuten samt Antwortzeit. Umfangreiche Prüfungen erfolgen nach Ereignis oder manuell. Bei Auffälligkeiten vorübergehend häufiger prüfen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.58) |
| **Geltungsbereich** | Leichtgewichtige Überwachung und ereignisbasierte Prüfungen |
| **Grund** | Der gemeinsame Auslieferungsweg lässt sich zentral beobachten. Ein individueller Fehler braucht eine gezielte Prüfung. Regelmäßige Volltests würden Ressourcen für Live-Seiten binden. |
| **Konsequenz** | Zeitlich verteilen, vorhandene Messung und Warteschlange verwenden, zunächst höchstens eine ressourcenintensive Hintergrundprüfung gleichzeitig einplanen. Technische Betriebssignale für gezielte Nachprüfungen nutzen. Prüffall **PF-P8-58** ist **GEPLANT**. |
| **Relevante Alternativen** | Fünf oder fünfzehn Minuten je Kundenwebsite, stündliche Einzelprüfung sowie pauschale tägliche und wöchentliche Volltests waren Alternativen. Der finale Startwert ist 30 Minuten. |
| **Abgrenzungen** | Präzisiert DEC-P8-49-001. Keine routinemäßige KI, kein zweiter Prüfserver oder zusätzlicher Zustellweg. Pflicht-QA und Live-Prüfung bei Veröffentlichung bleiben. Die Melde- und Sicherungsfristen sind eigenständig. |
| **Offene Details** | Last, Isolation, Prüfperspektiven, Messlücken und die praktische Umsetzung von P8.51 und P8.59 bis P8.64 nachweisen. Kein Kapazitätsversprechen. |
| **Quelle** | [P8.58](../concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-59-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-59-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ersten Fehler als Verdacht führen. Nach 30 Sekunden lokal erneut prüfen, bei erneutem Fehler die betroffene Domain von außen gegenprüfen. Bei Unklarheit nach 90 Sekunden weiterprüfen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.59) |
| **Geltungsbereich** | Fehlalarme und Ausfallbestätigung |
| **Grund** | Ein einzelner Messfehler soll keinen Ausfall vortäuschen. |
| **Konsequenz** | Zeiten im Master Admin konfigurierbar machen. Gemeinsame Ursachen bündeln, bestätigte Ausfälle sofort intern melden und P8.51 anwenden. Prüffall **PF-P8-59** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortige Kundenmeldung beim ersten Signal oder Warten bis zum nächsten Regeltakt. |
| **Abgrenzungen** | Bei Widerspruch intern warnen. P8.62 deckt fehlende externe Einzelprüfungen ab. P8.3 und die unabhängige Außenalarmierung bleiben wirksam. |
| **Offene Details** | Kriterien und technische Nachweise für belastbare Befunde je Funktion und externen Prüfweg. |
| **Quelle** | [P8.59](../concept/P8-Hosting-und-Domains.md#p859--fehlalarme-und-ausfallbestätigung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-60-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-60-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Beim ersten Erfolg „Wiederherstellung läuft“ anzeigen. Erst nach einer zweiten erfolgreichen Prüfung der betroffenen Funktionen automatisch schließen. Der Abstand beträgt anfangs 60 Sekunden. |
| **Datum** | 2026-12-31 (Zusammenführung P8.60) |
| **Geltungsbereich** | Wiederherstellung und automatische Entwarnung |
| **Grund** | Eine vorübergehend erfolgreiche Antwort könnte eine Entwarnung mitten in der Störung auslösen. |
| **Konsequenz** | Offene Folgemeldungen stoppen, zuvor Informierte einmal entwarnen, den normalen Prüftakt wiederherstellen und die Historie führen. Prüffall **PF-P8-60** ist **GEPLANT**. |
| **Relevante Alternativen** | Entwarnung nach einer einzelnen Antwort oder erst bei der nächsten regulären Einzelprüfung. |
| **Abgrenzungen** | Bei erneutem Fehler dieselbe Störung samt Fristen und Versuchszähler fortführen. Eine Messlücke ist kein Erfolg. |
| **Offene Details** | Abgleich der Nachweise je Funktion und der Zustellung bei einem Wechsel zum oder vom unabhängigen Versand. |
| **Quelle** | [P8.60](../concept/P8-Hosting-und-Domains.md#p860--wiederherstellung-und-automatische-entwarnung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-61-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-61-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei bestätigtem Ausfall 15 Minuten lang minütlich prüfen, danach alle 5 Minuten. Die Wiederherstellung nach 60 Sekunden gegenprüfen, anschließend regulär alle 30 Minuten prüfen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.61) |
| **Geltungsbereich** | Prüfintervalle während eines bestätigten Ausfalls |
| **Grund** | Die Wiederherstellung soll zeitnah auffallen, ohne bei langen Ausfällen dauerhaft hohe Last zu verursachen. |
| **Konsequenz** | Betroffene Funktionen gezielt prüfen und Intervalle im Master Admin einstellbar halten. Gemeinsame Ursachen zentral prüfen, Websites anschließend gestaffelt kontrollieren. Prüffall **PF-P8-61** ist **GEPLANT**. |
| **Relevante Alternativen** | Unverändert alle 30 Minuten oder dauerhaft im Minutentakt prüfen. |
| **Abgrenzungen** | Konfigurierbare Werte für die betroffene Einzelprüfung. Zentrale Außenüberwachung, Kundenfristen und persönliche Erinnerungen bleiben eigenständig. |
| **Offene Details** | Lastverhalten, Bündelung und zeitliche Verteilung unter realistischen Betriebsbedingungen. |
| **Quelle** | [P8.61](../concept/P8-Hosting-und-Domains.md#p861--prüfintervalle-während-eines-bestätigten-ausfalls) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-62-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-62-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei nicht verfügbarer externer Einzelprüfung mehrere interne Befunde auswerten. Nur bei eindeutigem Ausfall den regulären Störungsprozess starten. |
| **Datum** | 2026-12-31 (Zusammenführung P8.62) |
| **Geltungsbereich** | Interne Ersatzprüfung bei fehlender externer Gegenprüfung |
| **Grund** | Eine externe Schnittstelle kann ausfallen oder keine Einzelprüfung erlauben. |
| **Konsequenz** | Lokale Erreichbarkeit, Webserver, Domain, Zertifikat, technische Fehler und weitere Websites prüfen. Fehlende externe Prüfung kennzeichnen, Widersprüche intern melden. Prüffall **PF-P8-62** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein weiterer Anbieter oder ein zusätzlicher eigener Prüfserver. |
| **Abgrenzungen** | Keine Gleichsetzung von interner und externer Perspektive. Bei VPS-Ausfall bleibt der externe Direktalarm erforderlich. |
| **Offene Details** | Fähigkeiten und Kosten des Anbieters, Belegqualität interner Prüfungen und gleichzeitiger Ausfall beider Wege. |
| **Quelle** | [P8.62](../concept/P8-Hosting-und-Domains.md#p862--interne-ersatzprüfung-bei-fehlender-externer-gegenprüfung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-63-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-63-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ab drei bestätigten Ausfällen innerhalb von 60 Minuten eine wiederkehrende Störung anzeigen. Anzahl und Zeitraum sind konfigurierbar. |
| **Datum** | 2026-12-31 (Zusammenführung P8.63) |
| **Geltungsbereich** | Wiederkehrende Kurzstörungen |
| **Grund** | Kurze einzelne Ausfälle können auf Instabilität hinweisen, obwohl die Website aktuell erreichbar ist. |
| **Konsequenz** | Vorfälle verknüpfen, zusätzlich intern warnen, Zeit und Dauer der einzelnen Ausfälle erhalten und doppelte Meldungen verhindern. Prüffall **PF-P8-63** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur den aktuellen Zustand zeigen oder den gesamten Beobachtungszeitraum als Ausfall betrachten. |
| **Abgrenzungen** | Die Meldefristen aus P8.51 bleiben bestehen. Keine neue Störung aus einer Nachprüfung desselben Ausfalls ableiten. |
| **Offene Details** | Zuordnung überlappender Ursachen und Rücknahme der Instabilitätswarnung. |
| **Quelle** | [P8.63](../concept/P8-Hosting-und-Domains.md#p863--wiederkehrende-kurzstörungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-64-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-64-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vorhandene technische Signale und Beschwerden zwischen den Einzelprüfungen auswerten und bei Auffälligkeiten gezielt P8.59 auslösen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.64) |
| **Geltungsbereich** | Ereignisbasierte Fehlererkennung zwischen Prüfungen |
| **Grund** | Der normale Prüftakt kann kurze Störungen verpassen. |
| **Konsequenz** | HTTP-Fehler, Antwortzeiten, Formularzustellungen und Zertifikate berücksichtigen. Schwellen im Master Admin konfigurierbar machen. Prüffall **PF-P8-64** ist **GEPLANT**. |
| **Relevante Alternativen** | Jeden einzelnen Seitenaufruf gesondert prüfen oder laufend vollständige Browserprüfungen durchführen. |
| **Abgrenzungen** | Keine KI, zusätzlichen Server oder personenbezogenen Besucherdaten für diese Erkennung. Fehlende Signale schließen eine Störung nicht aus. |
| **Offene Details** | Geeignete Schwellen, technische Signalqualität, Schutz vor Mehrfachauslösung und verbleibende Messlücken. |
| **Quelle** | [P8.64](../concept/P8-Hosting-und-Domains.md#p864--ereignisbasierte-fehlererkennung-zwischen-prüfungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-65-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-65-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Planwerte für Einzelmessungen 7 Tage, stündliche Zusammenfassungen 30 Tage, tägliche 365 Tage und monatliche 3 Jahre. Störungshistorie und Ausfallzeiten 3 Jahre, technische Monitoring-Fehlerprotokolle 14 Tage. |
| **Datum** | 2026-12-31 (Zusammenführung P8.65) |
| **Geltungsbereich** | Speicherdauer der Monitoring-Daten |
| **Grund** | Die langfristige Stabilität soll mit begrenztem Speicherbedarf auswertbar bleiben. |
| **Konsequenz** | Automatisch verdichten und bereinigen. Fristen im Master Admin konfigurierbar machen, Speicherverbrauch und Messlücken ausweisen. Prüffall **PF-P8-65** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Rohwerte langfristig aufbewahren oder die Historie zusammen mit den Einzelwerten verlieren. |
| **Abgrenzungen** | Allgemeine technische Fehlerprotokolle 30 Tage, Sicherheitsprotokolle 90 Tage nach P0B.11. Aufbewahrung der Testdaten bleibt eigenständig. |
| **Offene Details** | Speicherbedarf unter Last und Erhalt von Messlücken nachweisen. Gemischte Protokolle und Löschpflichten in P12 prüfen. |
| **Quelle** | [P8.65](../concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-66-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-66-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Höchstens ein automatischer Reparaturversuch je Störung als Startwert. Nur vorab freigegebene, einzeln deaktivierbare Maßnahmen nach festen Regeln. |
| **Datum** | 2026-12-31 (Zusammenführung P8.66) |
| **Geltungsbereich** | Kontrollierte Selbstheilung |
| **Grund** | Begrenzte Eingriffe können den Betrieb wiederherstellen. Wiederholungsschleifen können die Folgen vergrößern. |
| **Konsequenz** | Dienstneustart, sichere Wiederholung einer ungefährlichen Aufgabe oder Rückkehr gemäß P8.3. Vollständig protokollieren, sofort prüfen und bei Fehlschlag unmittelbar eskalieren. Prüffall **PF-P8-66** ist **GEPLANT**. |
| **Relevante Alternativen** | Ausschließlich manuelles Eingreifen oder mehrere automatische Reparaturen hintereinander. |
| **Abgrenzungen** | Keine KI-Codeänderung, kein VPS-Neustart, keine Datenbankwiederherstellung, DNS-Änderung oder Infrastrukturbuchung. Kein weiterer automatischer Versuch durch den Assistenten. |
| **Offene Details** | Freigabeliste und Zuordnung zum selben Vorfall präzisieren. Sichere Wiederholbarkeit und Schutz vor paralleler Auslösung nachweisen. Die Rückkehr aus [P8.116](../concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) bleibt Teil des autorisierten Wechsels. |
| **Quelle** | [P8.66](../concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-67-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-67-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Start E-Mail und SMS für den Owner, Telegram zurückgestellt. Den internen persönlichen KI-Betriebsassistenten getrennt von MIA als eigenen künftigen Planungsworkstream vorsehen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.67) |
| **Geltungsbereich** | Intelligente Alarmierung und zukünftiger KI-Betriebsassistent |
| **Grund** | Der Owner soll zuverlässig erreichbar bleiben und betriebliche Aufgaben später kontrolliert delegieren können. |
| **Konsequenz** | Unabhängigen Notfallweg erhalten. Kontrollierte Schnittstellen, zentrale Rechte, vollständiges Protokoll und das interne AI Gateway mit OpenRouter einplanen. Je Aktion Beraten, Unterstützen oder Autonom innerhalb A0–A4 vorsehen. Prüffall **PF-P8-67** ist **GEPLANT**. |
| **Relevante Alternativen** | Frühere Kanalwahl mit Telegram oder ausschließlich über einen Chatbot zugestellte Alarme. |
| **Abgrenzungen** | Ersetzt die Kanalwahl von [DEC-P8-50-001](#dec-p8-50-001). Kundenfristen, A4-Freigabepflicht und Reparaturgrenze bleiben bestehen. Keine zusätzliche produktive KI-Rolle zum Start. |
| **Offene Details** | Startwerte gemäß [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](../concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme). Anbieter, Kosten und unabhängige Zustellung nach [P8.119](../concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben) prüfen. Künftigen Grok-Bot gemäß [P8.114](../concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) im eigenen Workstream konkretisieren. |
| **Quelle** | [P8.67](../concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-68-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-68-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Dienst ist im gleitenden Zeitfenster von zunächst **60 Minuten** höchstens ein automatischer Neustart zulässig. Zusätzlich gilt für jede Störung insgesamt höchstens ein automatischer Reparaturversuch. |
| **Datum** | 2026-12-31 (Zusammenführung P8.68) |
| **Geltungsbereich** | Schutz vor wiederholten automatischen Reparaturen |
| **Grund** | Eine rasche Folge einzeln abgeschlossener Störungen kann sonst zu einer Neustartschleife führen. |
| **Konsequenz** | Dienst, Zeitpunkt, Vorfall, Freigabe und Ergebnis gemeinsam prüfen und protokollieren. Bei erneutem Ausfall im Fenster sofort eskalieren. Prüffall **PF-P8-68** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine reine Zählung pro Störung lässt schnelle Wiederholungen durch. Eine globale Sperre würde unabhängige Dienste erfassen. |
| **Abgrenzungen** | Ergänzt DEC-P8-66-001. Manuelle Freigaben erneuern das automatische Budget nicht. |
| **Offene Details** | Gleichzeitige Signale, Dienstidentität, Wiederanlauf und Änderungen am Zeitfenster prüfen. |
| **Quelle** | [P8.68](../concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-69-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-69-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die interne Überwachung sendet einem unabhängigen externen Dienst zunächst alle **60 Sekunden** ein Lebenszeichen. Nach **drei ausgebliebenen Lebenszeichen in Folge** soll der Dienst den Owner direkt alarmieren. |
| **Datum** | 2026-12-31 (Zusammenführung P8.69) |
| **Geltungsbereich** | Überwachung der Überwachung |
| **Grund** | Ein erreichbarer Webserver kann ausgefallene Prüfaufträge verdecken. Ein laufender Prozess allein belegt deren Ausführung nicht. |
| **Konsequenz** | Externe Überwachung der Lebenszeichen und internen Abgleich der Prüfläufe getrennt nachweisen. Prüffall **PF-P8-69** ist **GEPLANT**. |
| **Relevante Alternativen** | Ausschließliche Erreichbarkeitsprüfung oder eigener zusätzlicher Kontrollserver. |
| **Abgrenzungen** | Die drei externen Prüfziele aus P8.58 bleiben erhalten. Messlücken allein lösen keine Kundenmeldung über einen Ausfall aus. |
| **Offene Details** | Anbietereignung, unabhängiger Versand, Kosten, Schwellen und Verhalten bei verzögerten Prüfungen. |
| **Quelle** | [P8.69](../concept/P8-Hosting-und-Domains.md#p869--überwachung-der-überwachung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-70-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-70-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das Backend bewertet CPU-Auslastung, freien Arbeitsspeicher und tatsächliche Antwortzeiten gemeinsam. Live-Websites haben Vorrang. Sicherheit und Überwachung bleiben aktiv. |
| **Datum** | 2026-12-31 (Zusammenführung P8.70) |
| **Geltungsbereich** | Dynamisches Ressourcenmanagement |
| **Grund** | Erstellung und Tests können auf einem VPS die Antwortzeit vieler Kundenwebsites beeinflussen. |
| **Konsequenz** | Arbeit nach vier Laststufen steuern, bei kritischer Last alarmieren und nach Stabilisierung schrittweise fortsetzen. Prüffall **PF-P8-70** ist **GEPLANT**. |
| **Relevante Alternativen** | Starre Auftragszahl ohne Lastmessung oder automatische Servererweiterung. |
| **Abgrenzungen** | Ein freier Slot allein ist keine Freigabe. Schutz, Überwachung und Pflichtprüfungen bleiben wirksam. |
| **Offene Details** | Schwellen, Messfenster, sichere Pausen, Erholung und reale Antwortzeiten unter Last. |
| **Quelle** | [P8.70](../concept/P8-Hosting-und-Domains.md#p870--dynamisches-ressourcenmanagement) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-71-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-71-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Einzelne Websites dürfen freie Kapazität gemeinsam nutzen. Gefährdet eine Lastspitze andere Projekte, begrenzt das System gezielt die aufwendigsten Anfragen der verursachenden Website. |
| **Datum** | 2026-12-31 (Zusammenführung P8.71) |
| **Geltungsbereich** | Schutz vor Überlastung durch einzelne Kundenwebsites |
| **Grund** | Eine stark besuchte Website darf freie Kapazität nutzen, ohne die übrigen Projekte zu verdrängen. |
| **Konsequenz** | Statische Antworten wiederverwenden, Last verursachergerecht begrenzen und Eingriffe zurücknehmen. Prüffall **PF-P8-71** ist **GEPLANT**. |
| **Relevante Alternativen** | Feste Aufteilung der gesamten VPS-Kapazität oder pauschale Drosselung aller Kunden. |
| **Abgrenzungen** | Weder automatischer Traffic-Aufpreis noch automatische Hosting-Umstellung. |
| **Offene Details** | Messbarkeit je Website, faire Schwellen, Dauer und Rücknahme unter realistischer Last. |
| **Quelle** | [P8.71](../concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-72-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-72-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bilder, Schriften und technische Dateien erhalten versionsabhängige Adressen und dürfen lange zwischengespeichert werden. HTML wird beim erneuten Abruf auf Aktualität geprüft. |
| **Datum** | 2026-12-31 (Zusammenführung P8.72) |
| **Geltungsbereich** | Versionsbasiertes Caching und Ladegeschwindigkeit |
| **Grund** | Besucher sollen nach Änderungen das aktuelle Ergebnis sehen und unveränderte Dateien weiterverwenden können. |
| **Konsequenz** | Dateiversionen, HTML-Prüfung, gezielte Bereinigung und Rollback aufeinander abstimmen. Prüffall **PF-P8-72** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Dateien kurz speichern oder bei jeder Veröffentlichung alles neu laden. |
| **Abgrenzungen** | Öffentliche Caches sind nur für freigegebene Inhalte zulässig. Aktuelle Sperren gehen vor. |
| **Offene Details** | Cache-Dauer, Aktualisierung im Browser und CDN sowie messbare Wirkung einer Leerung. |
| **Quelle** | [P8.72](../concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-73-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-73-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das geschützte Original bleibt erhalten. Vor Veröffentlichung erzeugt MAGICKS automatisch nur die benötigten Bildgrößen und geeignete moderne Formate wie WebP oder AVIF. |
| **Datum** | 2026-12-31 (Zusammenführung P8.73) |
| **Geltungsbereich** | Automatische Bildoptimierung |
| **Grund** | Ein großes Original belastet kleine Bildschirme und Mobilverbindungen unnötig. |
| **Konsequenz** | Nur benötigte Varianten aufbereiten und ihre Qualität, Auslieferungsgröße und Speichernutzung prüfen. Prüffall **PF-P8-73** ist **GEPLANT**. |
| **Relevante Alternativen** | Unveränderte Originale an alle Geräte senden oder vorsorglich alle Kombinationen erzeugen. |
| **Abgrenzungen** | Technische Aufbereitung ist von der kreativen Bildproduktion getrennt. |
| **Offene Details** | Größen je Layout, Formatunterstützung, Qualitätsgrenzen und Ressourcenverbrauch. |
| **Quelle** | [P8.73](../concept/P8-Hosting-und-Domains.md#p873--automatische-bildoptimierung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-74-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-74-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur ungenutzte Bildvarianten ohne geschützte Verwendung kommen für die automatische Bereinigung infrage. Die im Master Admin konfigurierbare Sicherheitsfrist startet mit Wegfall der letzten solchen Verwendung und beträgt zunächst **30 Tage**. |
| **Datum** | 2026-12-31 (Zusammenführung P8.74) |
| **Geltungsbereich** | Automatische Speicherbereinigung |
| **Grund** | Eine aktuell unsichtbare Variante kann für einen Entwurf oder die Wiederherstellung weiterhin erforderlich sein. |
| **Konsequenz** | Geschützte Verwendungen vor Fristbeginn und Löschung prüfen. Erneute Verwendung hebt die Vormerkung auf. Prüffall **PF-P8-74** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortiges Löschen bei Entfernung aus der Live-Seite oder unbegrenzte Aufbewahrung aller Varianten. |
| **Abgrenzungen** | Keine pauschale Löschung von Originalen. Öffentliche Sperren und zwingende Löschung folgen eigenen Regeln. |
| **Offene Details** | Gleichzeitige Verwendung und Bereinigung, Sicherungen, Sperren und Ausnahmen in P12. |
| **Quelle** | [P8.74](../concept/P8-Hosting-und-Domains.md#p874--automatische-speicherbereinigung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-75-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-75-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MAGICKS nutzt eine gemeinsame, austauschbare Speicheranbindung. Entwicklung und interne Tests beginnen lokal auf **einem eigenen Hostinger-VPS**. **Zum Produktionsstart ist externer S3-kompatibler Objektspeicher für die Betriebsmedien erforderlich.** |
| **Datum** | 2026-12-31 (Zusammenführung P8.75) |
| **Geltungsbereich** | Austauschbare Speicheranbindung |
| **Grund** | Die Entwicklung soll mit einem Server beginnen. Produktionsmedien sollen den lokalen Speicher dauerhaft entlasten und den Anbieter wechseln können. |
| **Konsequenz** | Die frühere Einordnung des Objektspeichers als späteren Ausbau in DEC-P8-1-001, DEC-P8-26-001 und DEC-P8-29-001 ist **ERSETZT**. Migration und Rückfall prüfen. Prüffall **PF-P8-75** ist **GEPLANT**. |
| **Relevante Alternativen** | Dauerhaft ausschließlich lokale Produktionsmedien oder anbieterspezifische Verweise im Projekt. |
| **Abgrenzungen** | Die externe verschlüsselte Sicherung bleibt eigenständig erforderlich. Eine Beschaffung ist nicht freigegeben. |
| **Offene Details** | Anbieterfreigabe, betroffene Bestände, Integritätsnachweis, Kosten und sichere Umschaltung. |
| **Quelle** | [P8.75](../concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-76-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-76-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Produktionsstart ist **Cloudflare R2** als Objektspeicher bevorzugt. Für freigegebene öffentliche Medien ist **Cloudflare CDN Free** unter der eigenen Adresse **media.magicks.de** vorgesehen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.76) |
| **Geltungsbereich** | Auslieferung von Bildern und Medien |
| **Grund** | Ein gemeinsamer Medienzugang kann den VPS entlasten und stabile Links beim Anbieterwechsel ermöglichen. |
| **Konsequenz** | Öffentliche Medien zentral steuern, private Daten ausschließen und tatsächliche Kosten je Projekt auswerten. Prüffall **PF-P8-76** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Medien über den VPS ausliefern oder sofort alle Kundendomains über Cloudflare for SaaS führen. |
| **Abgrenzungen** | Anbieterpräferenz ohne Kauf, DNS-Änderung oder Preisgarantie. Unabhängige Sicherung bleibt erforderlich. |
| **Offene Details** | Tarife, Datenwege, EU-Region, DNS, Zertifikate, Messbarkeit und Ausfallverhalten. |
| **Quelle** | [P8.76](../concept/P8-Hosting-und-Domains.md#p876--auslieferung-von-bildern-und-medien) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-77-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-77-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Freigegebene Ausgaben liegen im gemeinsamen öffentlichen Bereich mit eindeutiger Projekt- und Versionszuordnung. Jedes Projekt hat einen getrennten privaten Bereich für Originale, Logoquellen und Entwürfe. |
| **Datum** | 2026-12-31 (Zusammenführung P8.77) |
| **Geltungsbereich** | Mandantentrennung im Objektspeicher |
| **Grund** | Eine öffentliche Bildausgabe darf weder das Original noch Daten aus einem anderen Projekt offenlegen. |
| **Konsequenz** | Veröffentlichung, private Verwaltung, Zuordnung und Bereinigung für jedes Projekt getrennt prüfen. Prüffall **PF-P8-77** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein einziger öffentlich erreichbarer Bestand oder vollständig getrennte öffentliche Auslieferung je Website. |
| **Abgrenzungen** | Die technische Anzahl physischer Buckets bleibt offen. Verbindlich ist die durchgesetzte Projekttrennung. |
| **Offene Details** | Zugriffsnachweise, automatische Einrichtung und Bereinigung, Anbieterlimits und Kosten. |
| **Quelle** | [P8.77](../concept/P8-Hosting-und-Domains.md#p877--mandantentrennung-im-objektspeicher) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-78-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-78-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Ausfall des CDN oder des Objektspeichers soll MAGICKS automatisch auf begrenzte lokale Notfallkopien wichtiger freigegebener Medien zurückgreifen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.78) |
| **Geltungsbereich** | Intelligenter Medien-Notbetrieb |
| **Grund** | Bei einem Medienausfall sollen die Kernelemente erreichbarer Websites weiter angezeigt werden können. |
| **Konsequenz** | Begrenzte Kopien, unabhängigen Abruf, Platzhalter und automatische Rückkehr unter Last prüfen. Prüffall **PF-P8-78** ist **GEPLANT**. |
| **Relevante Alternativen** | Vollständiger lokaler Medienbestand oder ein zusätzlicher externer Ersatzanbieter. |
| **Abgrenzungen** | Der Notbetrieb umfasst nur freigegebene Varianten und setzt einen erreichbaren VPS voraus. |
| **Offene Details** | Medienauswahl, Speicherbudget, Erkennung, Last, unabhängige Namensauflösung und Rückkehrkriterien. |
| **Quelle** | [P8.78](../concept/P8-Hosting-und-Domains.md#p878--intelligenter-medien-notbetrieb) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-79-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-79-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Änderungen lösen die Synchronisierung der Medien aus. Nur neue oder geänderte Dateien übertragen. Vor Veröffentlichung müssen die benötigten Notfallkopien der neuen Fassung vorbereitet und per Prüfsumme kontrolliert sein. |
| **Datum** | 2026-12-31 (Zusammenführung P8.79) |
| **Geltungsbereich** | Ereignisbasierte Synchronisierung |
| **Grund** | Eine veraltete Notfallkopie kann ein falsches oder bereits gesperrtes Motiv anzeigen. |
| **Konsequenz** | Änderungen vor Umschaltung prüfen, Entzug auf allen kontrollierten Wegen durchsetzen und täglich abgleichen. Prüffall **PF-P8-79** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur periodisch kopieren oder bei jeder Änderung alle Medien neu übertragen. |
| **Abgrenzungen** | Geschützte Aufbewahrung berechtigt nicht zur erneuten Veröffentlichung. Fremde Kopien bleiben außerhalb der Kontrolle. |
| **Offene Details** | Gleichzeitige Änderungen, veraltete Aufträge, Cache-Löschung, Wiederanlauf und Fehlerbehandlung. |
| **Quelle** | [P8.79](../concept/P8-Hosting-und-Domains.md#p879--ereignisbasierte-synchronisierung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-80-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-80-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Ausfall des Objektspeichers darf das Kundenportal vollständig empfangene Dateien vorübergehend verschlüsselt auf dem VPS halten. Es zeigt **„Dateien empfangen – endgültige Speicherung ausstehend“**. |
| **Datum** | 2026-12-31 (Zusammenführung P8.80) |
| **Geltungsbereich** | Kontrollierte Zwischenspeicherung bei Ausfall des Objektspeichers |
| **Grund** | Ein Ausfall des Betriebsspeichers soll die Annahme im Rahmen der freien Kapazität erlauben. Die lokale Kopie allein ist verlustgefährdet. |
| **Konsequenz** | Nachübertragung, unabhängige Sicherung und bestätigte Zuordnung pro Datei verfolgen. Temporäre Kopien erst nach Abschluss löschen. Prüffall **PF-P8-80** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortiger vollständiger Annahmestopp oder endgültige Bestätigung allein nach lokalem Empfang. |
| **Abgrenzungen** | Die internen Ziele aus P8.29 für bestätigte Uploads bleiben erhalten. Besucheranhänge folgen separaten Regeln. |
| **Offene Details** | Kapazitätsgrenzen, Schlüsselverwaltung, Schutz wartender Dateien, Nachübertragung und gleichzeitiger Ausfall beider Ziele. |
| **Quelle** | [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-81-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-81-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei unterbrochenen Uploads im Kundenportal bleiben erfolgreich übertragene Dateien erhalten. Sobald die Verbindung zurückkehrt, setzt MAGICKS die Übertragung nach Möglichkeit automatisch an der fehlenden Stelle fort. |
| **Datum** | 2026-12-31 (Zusammenführung P8.81) |
| **Geltungsbereich** | Intelligente Wiederaufnahme von Uploads |
| **Grund** | Verbindungsabbrüche sollen bei großen Dateien und Serien keinen vollständigen Neustart erfordern. |
| **Konsequenz** | Fortschritt, bestätigte Teile und offene Übertragungen je Projekt sichern und unvollständige Reste fristgerecht bereinigen. Prüffall **PF-P8-81** ist **GEPLANT**. |
| **Relevante Alternativen** | Nach jedem Abbruch die gesamte Serie erneut übertragen. |
| **Abgrenzungen** | Das Zeitfenster betrifft ausschließlich unvollständige Portalübertragungen. Keine projektübergreifende Duplikaterkennung. |
| **Offene Details** | Größe der Teile, Browsergrenzen, Fortsetzung nach Wiederanmeldung und Überschneidung mit der Bereinigung. |
| **Quelle** | [P8.81](../concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-82-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-82-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jede Datei erhält eine eindeutige Kennung. MAGICKS führt ihre Verwendungen je Projekt, Seite, Entwurf und Version. Vor Löschen oder Ersetzen sieht der Kunde die betroffenen Seiten und wählt eine einzelne oder alle betroffenen Verwendungen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.82) |
| **Geltungsbereich** | Intelligente Verwendungsverwaltung |
| **Grund** | Ein Bild kann auf mehreren Seiten eingebunden sein. Eine Einzeländerung soll andere Seiten und die Versionshistorie erhalten. |
| **Konsequenz** | Auswahl, Lückenwarnung, Vorschau, Veröffentlichung, Zugriffsentzug und spätere Bereinigung getrennt nachvollziehen. Prüffall **PF-P8-82** ist **GEPLANT**. |
| **Relevante Alternativen** | Datei ohne Anzeige ihrer Verwendungen global überschreiben oder sofort physisch entfernen. |
| **Abgrenzungen** | MIA unterstützt die Auswahl innerhalb bestehender Rechte. Die Freigabe und zwingende Löschregeln bleiben wirksam. |
| **Offene Details** | Gleichzeitige Änderungen, Hinweise bei Lücken und Umgang mit zwingender Löschung in Historie und Backups. |
| **Quelle** | [P8.82](../concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-83-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-83-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor einer Medienänderung prüft das Backend den aktuellen Stand der Datei und ihrer Verwendungen. Bei einer Überschneidung hält es nur den betroffenen Vorgang an und fragt den Kunden. |
| **Datum** | 2026-12-31 (Zusammenführung P8.83) |
| **Geltungsbereich** | Schutz bei gleichzeitigen Medienänderungen |
| **Grund** | Die Auswahl „alle“ kann nach einer parallelen Bearbeitung andere Seiten betreffen als in der Vorschau. |
| **Konsequenz** | Den Unterschied sichtbar machen, unabhängige Arbeiten fortsetzen und nur die betroffene Auswahl neu bestätigen lassen. Prüffall **PF-P8-83** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle inzwischen hinzugekommenen Stellen automatisch ändern oder den gesamten Auftrag abbrechen. |
| **Abgrenzungen** | Konkretisiert P5.16 und P8.82. MIA besitzt keine eigene Konfliktfreigabe. |
| **Offene Details** | Gleichzeitige Änderungen zwischen Vorschau, Bestätigung und Veröffentlichung sowie wiederholte Aufträge prüfen. |
| **Quelle** | [P8.83](../concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-84-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-84-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Beim regulären Löschen aus der Mediathek kommt eine Datei zunächst in den Papierkorb des Projekts. Der Kunde kann sie anfangs **30 Tage** selbst wiederherstellen. Der Master Admin kann die Frist ändern. |
| **Datum** | 2026-12-31 (Zusammenführung P8.84) |
| **Geltungsbereich** | Papierkorb und Wiederherstellung gelöschter Medien |
| **Grund** | Der Kunde soll ein versehentlich gelöschtes Original ohne Support selbst zurückholen können. |
| **Konsequenz** | Restzeit, manuelle Leerung, automatische Bereinigung und private Wiederherstellung über den Dateistatus abbilden. Prüffall **PF-P8-84** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortiges endgültiges Löschen oder Rückholung ausschließlich durch den Support. |
| **Abgrenzungen** | Die Frist für Bildvarianten nach P8.74 und die Versionshistorie bleiben eigenständig. Sperren bleiben wirksam. |
| **Offene Details** | P12 klärt verpflichtende Löschungen und Ausnahmen. Gleichzeitige Wiederherstellung und Bereinigung prüfen. |
| **Quelle** | [P8.84](../concept/P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-85-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-85-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für das Speicherkontingent einer Website zählt jede gespeicherte Originaldatei einmal. Das gilt auch für ungenutzte Originale in der Mediathek, Entwürfe und Dateien im Papierkorb. |
| **Datum** | 2026-12-31 (Zusammenführung P8.85) |
| **Geltungsbereich** | Berechnung des Kundenspeichers |
| **Grund** | Die technische Optimierung und Datensicherung sollen das nutzbare Kontingent des Kunden nicht verkleinern. |
| **Konsequenz** | Die Größe des Originals getrennt vom tatsächlichen Gesamtverbrauch und den Betriebskosten führen. Prüffall **PF-P8-85** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle technischen Kopien anrechnen oder ausschließlich live verwendete Dateien berücksichtigen. |
| **Abgrenzungen** | Anzahl der veröffentlichten Bilder nach P8.92 und Formularanhänge nach P8.48 separat behandeln. |
| **Offene Details** | Einheit der Speicheranzeige, korrekte Zuordnung bei Wiederverwendung und Abgleich mit den Anbieterwerten prüfen. |
| **Quelle** | [P8.85](../concept/P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-86-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-86-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das Portal prüft den verfügbaren Speicher vor jedem Upload. Speicherwarnungen und die Grenze für weitere Uploads sind im Master Admin konfigurierbar. |
| **Datum** | 2026-12-31 (Zusammenführung P8.86) |
| **Geltungsbereich** | Speicherwarnungen und Speichergrenzen |
| **Grund** | Frühe Hinweise ermöglichen es, vor einem fehlgeschlagenen Upload selbst Platz zu schaffen. |
| **Konsequenz** | Portalhinweis, E-Mail, Begrenzung neuer Uploads und automatische Freigabe getrennt steuern. Prüffall **PF-P8-86** ist **GEPLANT**. |
| **Relevante Alternativen** | Erst beim letzten Upload warnen oder automatisch ein kostenpflichtiges Paket buchen. |
| **Abgrenzungen** | Die Sperre für zusätzliche Dateien berührt weder bestehende Live-Inhalte noch die eigenständigen Regeln der Kontaktformulare. |
| **Offene Details** | Wiederholte Schwellenübertritte, Versandbündelung und Darstellung zeitweilig reservierter Mengen prüfen. |
| **Quelle** | [P8.86](../concept/P8-Hosting-und-Domains.md#p886--speicherwarnungen-und-speichergrenzen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-87-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-87-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für ONE, BUSINESS und PRO sind freiwillige, kombinierbare Medienpakete je Website als monatlich kündbare Zusatzprodukte im bestehenden Pricebook vorgesehen. Die Abrechnung erfolgt über die reguläre MAGICKS-Rechnung. |
| **Datum** | 2026-12-31 (Zusammenführung P8.87) |
| **Geltungsbereich** | Kostenpflichtige Speichererweiterungen |
| **Grund** | Kunden sollen ihre Mediathek erweitern können, ohne allein deshalb den Website-Tarif zu wechseln. |
| **Konsequenz** | Netto-Planwerte für 5, 10, 25, 50 und 100 GB monatlich bei 6,90 €, 9,90 €, 19,90 €, 29,90 € und 49,90 € führen. Nach Buchung freischalten. Prüffall **PF-P8-87** ist **GEPLANT**. |
| **Relevante Alternativen** | Ausschließlich Wechsel des Grundtarifs oder automatische kostenpflichtige Erweiterung. |
| **Abgrenzungen** | Planwerte bis zur wirtschaftlichen Prüfung in P13. Wirksame Vertragsversion und ausdrückliche Zustimmung voraussetzen. |
| **Offene Details** | P13 prüft die Wirtschaftlichkeit. P11 bis P11C konkretisieren Buchungszustände und Rechnung. |
| **Quelle** | [P8.87](../concept/P8-Hosting-und-Domains.md#p887--kostenpflichtige-speichererweiterungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-88-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-88-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jedes Medienpaket erweitert Speicher und Bilderkontingent gemeinsam. Den zusätzlichen 5, 10, 25, 50 und 100 GB entsprechen zunächst 100, 200, 500, 1.000 und 2.000 weitere veröffentlichte Bilder. |
| **Datum** | 2026-12-31 (Zusammenführung P8.88) |
| **Geltungsbereich** | Kombinierte Medienpakete |
| **Grund** | Ein reiner Speicherzukauf kann bei ausgeschöpftem Bilderkontingent das Veröffentlichen weiterer Bilder verhindern. |
| **Konsequenz** | Beide Paketbestandteile gemeinsam freischalten, getrennt messen und bei einem Wechsel neu ermitteln. Prüffall **PF-P8-88** ist **GEPLANT**. |
| **Relevante Alternativen** | Getrennte Zukäufe für Speicher und Bilder oder vollständiger Wegfall des Bilderlimits. |
| **Abgrenzungen** | Keine zusätzlichen KI-Bildgenerierungen, Katalogeinträge, Formularanhänge oder sonstigen Tarifleistungen. |
| **Offene Details** | Kombinationen und Sonderkontingente je wirksamer Vertragsversion prüfen. |
| **Quelle** | [P8.88](../concept/P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-89-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-89-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Website und Vertrag gelten als konfigurierbare Startwerte für den Inklusivspeicher **ONE 1 GB**, **BUSINESS 5 GB** und **PRO 25 GB**. |
| **Datum** | 2026-12-31 (Zusammenführung P8.89) |
| **Geltungsbereich** | Inklusivspeicher der Website-Tarife |
| **Grund** | Eine bedarfsgerechte Belegung hält ungenutzte vertragliche Kapazität vom tatsächlichen Speicherbedarf getrennt. |
| **Konsequenz** | Die bestehenden Bildgrenzen 20, 100 und 500 erhalten. Individuelle Kontingente und kostenlose Erhöhungen im Master Admin unterstützen. Prüffall **PF-P8-89** ist **GEPLANT**. |
| **Relevante Alternativen** | Gesamten vertraglichen Speicher physisch vorab reservieren oder ein gemeinsames Kontingent für alle Websites eines Kontos führen. |
| **Abgrenzungen** | Besucheranhänge separat begrenzen. Speicher gilt je Website und Vertrag. |
| **Offene Details** | P13 prüft Kosten und Auslastung. Einheit und Darstellung der Werte vor Betrieb abstimmen. |
| **Quelle** | [P8.89](../concept/P8-Hosting-und-Domains.md#p889--inklusivspeicher-der-website-tarife) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-90-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-90-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die Kündigung eines Medienpakets, seine Verkleinerung oder ein Wechsel in einen kleineren Website-Tarif darf an einer Überschreitung der künftigen Grenzen nicht scheitern. Bei Überschreitung gilt ab der wirksamen Umstellung eine konfigurierbare Übergangsfrist von zunächst **30 Tagen**. |
| **Datum** | 2026-12-31 (Zusammenführung P8.90) |
| **Geltungsbereich** | Kündigung und Verkleinerung von Medienpaketen |
| **Grund** | Eine Verkleinerung muss planbar sein, ohne die bestehende Website zu gefährden oder Dateien automatisch zu verlieren. |
| **Konsequenz** | Vorwarnung und Wirksamkeit trennen. Bei Umstellung beide Grenzen prüfen und Frist, Hilfe sowie Eskalation vorsehen. Prüffall **PF-P8-90** ist **GEPLANT**. |
| **Relevante Alternativen** | Kündigung bis zum Aufräumen blockieren oder überschüssige Inhalte automatisch löschen. |
| **Abgrenzungen** | Die Übergangsfrist beginnt mit der wirksamen Umstellung. Sie ist unabhängig von Papierkorb, Variantenbereinigung und Vertragsende. |
| **Offene Details** | P11C klärt Vertragsdetails einschließlich Sonderfällen. Ablauf und Überschneidungen bei mehreren Änderungen prüfen. |
| **Quelle** | [P8.90](../concept/P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-91-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-91-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei einer weiterhin bestehenden Überschreitung nach der Übergangsfrist bleibt die Website online. MAGICKS erinnert den Kunden automatisch, zeigt den Fall dem Master Admin und schränkt nur die betroffenen Funktionen ein. |
| **Datum** | 2026-12-31 (Zusammenführung P8.91) |
| **Geltungsbereich** | Dauerhafte Überschreitung der Medienkontingente |
| **Grund** | Ein ungelöstes Kontingentproblem soll bestehende Inhalte und die Erreichbarkeit des Unternehmens nicht beeinträchtigen. |
| **Konsequenz** | Erinnerung, betroffene Grenze, tatsächliche Mehrkosten, Kulanz und automatische Aufhebung nachvollziehbar darstellen. Prüffall **PF-P8-91** ist **GEPLANT**. |
| **Relevante Alternativen** | Die gesamte Website sperren oder ohne Zustimmung nachberechnen. |
| **Abgrenzungen** | Die Regel setzt einen fortbestehenden Website-Vertrag voraus. Andere Sperren und Freigabegrenzen gelten weiter. |
| **Offene Details** | Erinnerungszeitpunkte, Umgang mit dauerhaft ungelösten Fällen und vertragliche Maßnahmen in P11C und P12. |
| **Quelle** | [P8.91](../concept/P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-92-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-92-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für das Bilderkontingent zählt jedes unterschiedliche veröffentlichte Bild je Website einmal. Maßgeblich ist vor jeder Veröffentlichung die geplante vollständige Zielfassung. Das Speicherkontingent wird separat geprüft. |
| **Datum** | 2026-12-31 (Zusammenführung P8.92) |
| **Geltungsbereich** | Zählung des Bilderkontingents |
| **Grund** | Beim Austausch müssen altes und neues Bild vorübergehend nebeneinander gespeichert werden können. |
| **Konsequenz** | Dateien projektbezogen einmal zählen, den geplanten Live-Stand vor Freigabe prüfen und vorherige Fassung schützen. Prüffall **PF-P8-92** ist **GEPLANT**. |
| **Relevante Alternativen** | Jede Einbindung zählen oder Entwürfe und Versionshistorie vom veröffentlichten Bilderkontingent abziehen. |
| **Abgrenzungen** | Bei vollem Bilderkontingent bleibt ein Austausch mit ausreichendem Speicher möglich. P8.90 und P8.91 regeln bestehende Überschreitungen. |
| **Offene Details** | Grenzfälle bei gleichzeitigen Änderungen, Wiederherstellung und noch mehrfach verwendetem Altbild prüfen. |
| **Quelle** | [P8.92](../concept/P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-93-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-93-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor jeder Übertragung reserviert das Backend den zusätzlich benötigten Speicher im Kontingent der Website. Es führt Prüfung und Reservierung gemeinsam in der bestehenden PostgreSQL-Datenbank aus. |
| **Datum** | 2026-12-31 (Zusammenführung P8.93) |
| **Geltungsbereich** | Speicherreservierung bei parallelen Uploads |
| **Grund** | Mehrere gleichzeitige Uploads können einzeln in den verbleibenden Speicher passen und zusammen die Grenze überschreiten. |
| **Konsequenz** | Belegt, reserviert und verfügbar getrennt anzeigen. Freigabe und Umbuchung auch bei Abbruch und Wiederanlauf eindeutig ausführen. Prüffall **PF-P8-93** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur einmal im Browser prüfen oder für jede Reservierung einen weiteren Dienst einführen. |
| **Abgrenzungen** | P8.80 und P8.81 unterscheiden wartende vollständige Dateien von unvollständigen Übertragungen. Keine physische Vorbelegung. |
| **Offene Details** | Gleichzeitigkeit, Teilabbrüche, Wiederanlauf, Abweichungen zwischen angekündigter und tatsächlicher Größe und Bereinigung nachweisen. |
| **Quelle** | [P8.93](../concept/P8-Hosting-und-Domains.md#p893--speicherreservierung-bei-parallelen-uploads) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-94-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-94-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Reicht der verfügbare Speicher für eine Dateiserie nicht aus, zeigt das Portal vor der Übertragung den Bedarf, die verbleibende Kapazität und die Differenz. Der Kunde entscheidet über die Auswahl. |
| **Datum** | 2026-12-31 (Zusammenführung P8.94) |
| **Geltungsbereich** | Sammeluploads bei unzureichendem Speicherplatz |
| **Grund** | Eine vollständige Ablehnung oder eine unbemerkte Teilauswahl verursacht unnötige Wiederholungen und fehlende Inhalte. |
| **Konsequenz** | Alternativen vor dem Upload zeigen, Auswahl erhalten und nach einer Entscheidung neu prüfen. Prüffall **PF-P8-94** ist **GEPLANT**. |
| **Relevante Alternativen** | Die gesamte Serie ablehnen oder ungefragt nur die zuerst passenden Dateien übertragen. |
| **Abgrenzungen** | Ein Auswahlvorschlag ist keine Einwilligung in eine Teilübertragung oder einen Kauf. |
| **Offene Details** | Erhalt der Auswahl je Browser, Änderung der Reservierungen und genaue Anzeige der fehlenden Menge prüfen. |
| **Quelle** | [P8.94](../concept/P8-Hosting-und-Domains.md#p894--sammeluploads-bei-unzureichendem-speicherplatz) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-95-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-95-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor einer Speicherempfehlung prüft MAGICKS anhand des Inhalts und geeigneter Prüfsummen, welche Dateien im berechtigten Projekt oder innerhalb der aktuellen Auswahl exakt identisch sind. |
| **Datum** | 2026-12-31 (Zusammenführung P8.95) |
| **Geltungsbereich** | Erkennung doppelter Dateien |
| **Grund** | Identische Inhalte mit verschiedenen Namen sollen keinen vermeidbaren Upload oder unnötigen Paketkauf verursachen. |
| **Konsequenz** | Bestand und aktuelle Auswahl vor dem Angebot abgleichen. Nur berechtigte, bestätigte Wiederverwendungen vom zusätzlichen Bedarf abziehen. Prüffall **PF-P8-95** ist **GEPLANT**. |
| **Relevante Alternativen** | Ausschließlich Dateinamen vergleichen oder optisch ähnliche Bilder automatisch zusammenlegen. |
| **Abgrenzungen** | Keine projektübergreifende Erkennung, keine Freigabe durch eine Prüfsumme und keine automatische Zusammenführung ähnlicher Motive. |
| **Offene Details** | Verlässliche serverseitige Prüfung, Berechtigungswechsel, Aufwand und tatsächliche Einsparungen nachweisen. |
| **Quelle** | [P8.95](../concept/P8-Hosting-und-Domains.md#p895--erkennung-doppelter-dateien) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-96-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-96-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das Backend ermittelt regelbasiert die günstigste tatsächlich passende Kombination von Medienpaketen. Dafür berücksichtigt es Speicherbedarf und Bilderkontingent gemeinsam sowie bestehende Pakete, wirksame Rabatte und Vertragsbedingungen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.96) |
| **Geltungsbereich** | Empfehlung der günstigsten passenden Medienpakete |
| **Grund** | Zwei passende Einzelpakete können teurer sein als ein gemeinsames größeres Paket mit denselben Leistungen. |
| **Konsequenz** | Kombinationen und Wechsel anhand beider Kontingente vergleichen. Günstigste passende Option und Mehrpreis verständlich zeigen. Prüffall **PF-P8-96** ist **GEPLANT**. |
| **Relevante Alternativen** | Immer das nächste Einzelpaket anhängen oder nur das Speichervolumen vergleichen. |
| **Abgrenzungen** | Präzisiert die Auswahl des kleinsten passenden Angebots nach Wirtschaftlichkeit. MIA berät ohne Buchungsbefugnis. |
| **Offene Details** | Mehrere gleich günstige Angebote, tarifabhängige Rabatte, Wirksamkeitszeitpunkte und Sonderkonditionen in P11 bis P11C prüfen. |
| **Quelle** | [P8.96](../concept/P8-Hosting-und-Domains.md#p896--empfehlung-der-günstigsten-passenden-medienpakete) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-97-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-97-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Im Monatsmodell schaltet MAGICKS eine Erweiterung nach erfolgreicher Buchung sofort frei. Für den Rest der laufenden Abrechnungsperiode fällt nur der anteilige Mehrpreis an. Der bisherige Abrechnungsstichtag bleibt bestehen. |
| **Datum** | 2026-12-31 (Zusammenführung P8.97) |
| **Geltungsbereich** | Anteilige Abrechnung von Medienpaketen |
| **Grund** | Der Kunde kann sofort zusätzlichen Speicher verwenden und bezahlt für die laufende Periode nur die verbleibende Leistung. |
| **Konsequenz** | Den anteiligen Aufpreis vor dem Kauf zeigen, den Stichtag erhalten und bei weiteren Wechseln jede Zeitspanne nur einmal abrechnen. Prüffall **PF-P8-97** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofort den vollen Monat berechnen oder die Restperiode kostenlos anbieten. |
| **Abgrenzungen** | Das beschlossene Modell betrifft laufende Monatsperioden. Keine Vorentscheidung zu Jahresvorauszahlung, Pause oder Erstattung. |
| **Offene Details** | P11 bis P11C behandeln Zeitbasis, Rundung, Wechselketten, Rechnungspositionen, Rabatte, Jahreszahlung und Pause. |
| **Quelle** | [P8.97](../concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-98-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-98-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Speicher und Bildplätze eines Medienpakets werden gemeinsam nutzbar. Der anteilige Aufpreis beginnt erst mit der vollständigen Freischaltung beider Kontingente. |
| **Datum** | 2027-01-01 (Zusammenführung P8.98) |
| **Geltungsbereich** | Vollständige Freischaltung von Medienpaketen |
| **Grund** | Bei einem Teilerfolg fehlt ein Bestandteil der bezahlten Leistung. |
| **Konsequenz** | Beide Grenzen zusammen wirksam setzen, den Zeitpunkt belegen, bisherigen Umfang erhalten und den Kunden informieren. Prüffall **PF-P8-98** ist **GEPLANT**. |
| **Relevante Alternativen** | Bei der Bestellung oder bereits nach einer Teilerhöhung abrechnen. |
| **Abgrenzungen** | Ergänzt P8.87 und P8.97 für Verzögerungen. Die Preise und der Abrechnungsstichtag bleiben bestehen. |
| **Offene Details** | P9 prüft den gemeinsamen Wechsel. P11 bis P11C klären Rundung und den Übergang in eine neue Periode. |
| **Quelle** | [P8.98](../concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-99-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-99-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ausstehende bestätigte Freischaltungen kontrolliert wiederholen. Bis zur Aktivierung kann der Hauptbenutzer kostenlos stornieren. Nach 24 Stunden nur einen eindeutig fehlgeschlagenen Vorgang automatisch stornieren. |
| **Datum** | 2027-01-01 (Zusammenführung P8.99) |
| **Geltungsbereich** | Wiederholung und Stornierung einer ausstehenden Freischaltung |
| **Grund** | Ein vorübergehender Fehler soll weder zum zweiten Kauf noch zu einer verspäteten Aktivierung nach Storno führen. |
| **Konsequenz** | Versuche sofort, nach 1 und 5 Minuten, Meldung nach 15 Minuten, Entscheidung nach 24 Stunden. Fehlberechnungen automatisch korrigieren und Schritte protokollieren. Prüffall **PF-P8-99** ist **GEPLANT**. |
| **Relevante Alternativen** | Unbegrenzt wiederholen oder nach Zeitablauf jeden unbekannten Ausgang als Fehlschlag behandeln. |
| **Abgrenzungen** | Konfigurierbare Startwerte. P8.66 und P8.68 begrenzen weiterhin betriebliche Reparaturen. Der Betriebsassistent bleibt ein späterer Workstream. |
| **Offene Details** | P9 prüft konkurrierende Rückmeldungen, P10 die Bedienung und P11 bis P11C die Korrektur von Rechnungsbeträgen. |
| **Quelle** | [P8.99](../concept/P8-Hosting-und-Domains.md#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-100-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-100-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine mehrfach übermittelte Bestellung gilt einmal. Eine weitere identische Buchung derselben Website innerhalb von 24 Stunden nach erfolgreicher Buchung erfordert eine zusätzliche Bestätigung. |
| **Datum** | 2027-01-01 (Zusammenführung P8.100) |
| **Geltungsbereich** | Schutz vor versehentlichen Mehrfachbuchungen |
| **Grund** | Mehrere Geräte und wiederholte Klicks können denselben Kundenwunsch mehrfach übermitteln. |
| **Konsequenz** | Identische laufende Käufe blockieren, den Gesamtpreis offenlegen und eine bewusste weitere Bestellung ermöglichen. Prüffall **PF-P8-100** ist **GEPLANT**. |
| **Relevante Alternativen** | Gleiche Pakete grundsätzlich verbieten oder jede Übermittlung als neuen Kauf behandeln. |
| **Abgrenzungen** | Die Zusatzfrage gilt für den neuen identischen Kauf. Sie erlaubt keine Wiederholung desselben Auftrags. |
| **Offene Details** | P9 prüft gleichzeitige Eingaben und P10 den Warnhinweis bei Änderungen zwischen Anzeige und Bestätigung. |
| **Quelle** | [P8.100](../concept/P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-101-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-101-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Website gibt es einen Hauptbenutzer und weitere Benutzer mit einheitlichen Befugnissen. Die bisherige Auswahl zwischen fünf Kundenrollen in P0B.6 ist **ERSETZT**. Der Hauptbenutzer verwaltet den Vertrag und bestätigt alle kostenpflichtigen Leistungen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.101) |
| **Geltungsbereich** | Einfache Benutzerverwaltung je Website |
| **Grund** | Das Unternehmen soll Menschen einladen können, ohne Zugriffs- und Budgetregeln entwerfen zu müssen. |
| **Konsequenz** | P0B.6 angleichen. MIA vermittelt kostenpflichtige Wünsche. Das Backend erzwingt die festen Grenzen. Den Grundsatz zur Entlastung der Kunden auf alle Funktionen anwenden. Prüffall **PF-P8-101** ist **GEPLANT**. |
| **Relevante Alternativen** | Die frühere Rollenwahl ist ERSETZT. Delegierte Kaufrechte und Mitarbeiterbudgets wurden verworfen. |
| **Abgrenzungen** | Die internen KI-Rollen, der Master Admin, Mandantenschutz, Sicherheitsprüfungen, Benutzerzahlen und Preise bleiben bestehen. |
| **Offene Details** | P9 und P10 prüfen Zugriff, Entzug, Domainbefugnisse gemäß [P8.117](../concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) und Wechsel nach [P8.124](../concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website). Keine Vertretungsrolle beschlossen. |
| **Quelle** | [P8.101](../concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-102-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-102-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer legt den Veröffentlichungsmodus einmal je Website für alle Benutzer fest. Nur er erteilt erforderliche manuelle Veröffentlichungsfreigaben. |
| **Datum** | 2027-01-01 (Zusammenführung P8.102) |
| **Geltungsbereich** | Veröffentlichung bei mehreren Benutzern |
| **Grund** | Ein Mitarbeiter kann Routineaufgaben erledigen, ohne die Schutzregeln der Website zu verändern. |
| **Konsequenz** | Alle Eingänge verwenden denselben Modus. Erforderliche Freigaben gehen an den Hauptbenutzer. Prüffall **PF-P8-102** ist **GEPLANT**. |
| **Relevante Alternativen** | Individuelle Modi je Mitarbeiter oder automatische Freigabe jeder bezahlten Änderung. |
| **Abgrenzungen** | P5.9 bleibt maßgeblich. Eine Preisänderung auf der Website und die Bestellung einer kostenpflichtigen Leistung sind getrennte Vorgänge. |
| **Offene Details** | P10 prüft die gemeinsame Anzeige des Modus und die Zuordnung manueller Freigaben. |
| **Quelle** | [P8.102](../concept/P8-Hosting-und-Domains.md#p8102--veröffentlichung-bei-mehreren-benutzern) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-103-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-103-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer kann einen weiteren Benutzer ersetzen oder ersatzlos entfernen. Beim Ersetzen bleibt der Platz ohne zusätzliche Kosten bestehen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.103) |
| **Geltungsbereich** | Benutzer ersetzen oder entfernen |
| **Grund** | Bei einem Personalwechsel sollen Website und laufende Arbeiten erhalten bleiben. |
| **Konsequenz** | Aktive Zugriffe auf die betroffene Website entziehen, den Platz erneut vergeben und die bisherige Zuordnung in der Historie bewahren. Prüffall **PF-P8-103** ist **GEPLANT**. |
| **Relevante Alternativen** | Personenkonto umbenennen oder einen zusätzlichen Platz verkaufen. |
| **Abgrenzungen** | Ein Benutzerwechsel überträgt keinen persönlichen Chat und ändert keinen anderen Website-Zugang. |
| **Offene Details** | P9 prüft aktive Sitzungen und Hintergrundaufträge. P10 und P11C klären den Umgang mit abgelaufenen Ersatzeinladungen. |
| **Quelle** | [P8.103](../concept/P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-104-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-104-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Beim ersatzlosen Entfernen kündigt MAGICKS nicht mehr benötigte Zusatzplätze automatisch zum Ende der Abrechnungsperiode. Bereits bezahlte Plätze bleiben bis dahin wiederverwendbar. |
| **Datum** | 2027-01-01 (Zusammenführung P8.104) |
| **Geltungsbereich** | Automatische Anpassung bezahlter Benutzerplätze |
| **Grund** | Ein Wegfall von Zugängen soll auch ohne separate Kündigung die künftigen Kosten senken. |
| **Konsequenz** | Die Ersparnis bestätigen, bezahlte Restlaufzeit wahren und vor dem Stichtag den tatsächlichen Bedarf abgleichen. Prüffall **PF-P8-104** ist **GEPLANT**. |
| **Relevante Alternativen** | Ungenutzte Plätze dauerhaft berechnen oder beim erneuten Besetzen nochmals kassieren. |
| **Abgrenzungen** | Die Reduzierung zum Periodenende betrifft hier Benutzerplätze. Sie ändert keine Medienpakete oder Mailverträge. |
| **Offene Details** | P11 bis P11C klären Stichtag, bestehende Verträge, Sonderperioden und noch nicht angenommene Einladungen. |
| **Quelle** | [P8.104](../concept/P8-Hosting-und-Domains.md#p8104--automatische-anpassung-bezahlter-benutzerplätze) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-105-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-105-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer lädt mit Vorname, Nachname und E-Mail-Adresse ein. Neue Kosten sind vor dem Versand zu bestätigen. Berechnet wird ein zusätzlicher Platz erst ab erfolgreicher Aktivierung, im ersten Monat anteilig. |
| **Datum** | 2027-01-01 (Zusammenführung P8.105) |
| **Geltungsbereich** | Einladung und Aktivierung weiterer Benutzer |
| **Grund** | Eine ungenutzte Einladung darf keine Rechnung auslösen. |
| **Konsequenz** | Nach 3 Tagen erinnern und nach 7 Tagen verfallen lassen. Widerruf, Neuversand und bestehende Konten unterstützen. Aktivierung und Kosten nur einmal erfassen. Prüffall **PF-P8-105** ist **GEPLANT**. |
| **Relevante Alternativen** | Schon beim Versand abbuchen oder ein zweites persönliches Konto erzwingen. |
| **Abgrenzungen** | Das bestätigte Entgelt bleibt 1,99 € netto monatlich pro zusätzlich benötigtem Benutzer gemäß P2.12. Keine weiteren KI- oder Änderungskontingente. |
| **Offene Details** | P9 und P10 klären Neuversand und die Abgrenzung paralleler Einladungen. P11 bis P11C prüfen Teilperioden und Preiswechsel. |
| **Quelle** | [P8.105](../concept/P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-106-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-106-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein persönliches MAGICKS-Konto kann ohne feste Anzahlgrenze mehreren Unternehmen und Websites zugeordnet sein. Jede Website behält ihre Zugänge, Verträge, Abrechnung, Kontingente, Medien und Gesprächsverläufe. |
| **Datum** | 2027-01-01 (Zusammenführung P8.106) |
| **Geltungsbereich** | Ein Konto für mehrere Unternehmen und Websites |
| **Grund** | Eine Person kann mehrere Betriebe betreuen und benötigt dafür nur einen Login. |
| **Konsequenz** | Die zuletzt zulässige Website anzeigen, bei Bedarf wechseln und die Bindung jedes laufenden Vorgangs erhalten. Prüffall **PF-P8-106** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigene Logins je Unternehmen oder ein einziger gemeinsamer Chat für das Konto. |
| **Abgrenzungen** | Keine Übernahme von Rechten, Kontingenten, Dateien oder Aufträgen durch den Kontextwechsel. |
| **Offene Details** | P9 und P10 prüfen getrennte Fenster, abgelaufene Zugänge und die Wiederaufnahme laufender Vorgänge. |
| **Quelle** | [P8.106](../concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-107-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-107-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jeder Benutzer hat pro Website einen persönlichen durchgängigen MIA-Chat für alle Themen. Gemeinsam sichtbar sind eigenständige Website-Aufträge mit erforderlichem Inhalt und Status. Der Gesprächsverlauf bleibt privat. |
| **Datum** | 2027-01-01 (Zusammenführung P8.107) |
| **Geltungsbereich** | Persönlicher MIA-Chat und gemeinsame Aufträge |
| **Grund** | Menschen formulieren Wünsche und persönliche Hintergründe in einer Nachricht. Das Team braucht den Arbeitsauftrag. |
| **Konsequenz** | Nur die nötigen Angaben übergeben, bei Unklarheit nachfragen und gemeinsames Wissen auf bestätigte Fakten beschränken. Prüffall **PF-P8-107** ist **GEPLANT**. |
| **Relevante Alternativen** | Getrennte Gesprächsmodi oder ein für das Team lesbarer Gesamtverlauf. |
| **Abgrenzungen** | Verträge, Rechnungen und Freigaben bleiben beim Hauptbenutzer. Zugelassene interne Prüfungen bleiben an P0B.4 und P0B.12 gebunden. |
| **Offene Details** | P9 und P10 prüfen die Sichtbarkeit in Listen, Suche und Benachrichtigungen. P12 prüft die Datenverwendung. |
| **Quelle** | [P8.107](../concept/P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-108-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-108-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Neue Chat-Anhänge bleiben zunächst privat. Nur ein eindeutiger Verwendungsauftrag erlaubt, eine dafür bestimmte Datei in die gemeinsame Mediathek zu übernehmen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.108) |
| **Geltungsbereich** | Private Chat-Anhänge und gezielte Übernahme |
| **Grund** | Eine Quelle für eine Änderung kann vertrauliche Informationen enthalten. |
| **Konsequenz** | Je Anhang den konkreten Zweck beachten und vor unklarer Weitergabe fragen. Private Vorlagen bleiben außerhalb der Teamansicht. Prüffall **PF-P8-108** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Anhänge automatisch veröffentlichen oder vom Kunden getrennte Ablagen verlangen. |
| **Abgrenzungen** | Eine Nutzung als Quelle erlaubt weder die Weitergabe des Originals noch den Versand an beliebige KI-Anbieter. |
| **Offene Details** | P9 und P12 prüfen die Trennung von privaten Dateien, erlaubten Auszügen, Mediathek und öffentlicher Ausgabe. |
| **Quelle** | [P8.108](../concept/P8-Hosting-und-Domains.md#p8108--private-chat-anhänge-und-gezielte-übernahme) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-109-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-109-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jede dauerhaft gespeicherte Originaldatei zählt pro Website einmal. Der Hauptbenutzer sieht den privaten Speicherverbrauch aller Benutzer zusammengefasst. Nur die betreffende Person kann ihre eigenen privaten Anhänge einsehen und verwalten. |
| **Datum** | 2027-01-01 (Zusammenführung P8.109) |
| **Geltungsbereich** | Einmalige Speicheranrechnung für Chat-Anhänge |
| **Grund** | Die Website braucht eine verständliche Kostenübersicht ohne Einblick in persönliche Ablagen. |
| **Konsequenz** | Originale nur einmal belasten und private Mengen zusammenfassen. Technische Kopien getrennt für den Betrieb messen. Prüffall **PF-P8-109** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigene kostenpflichtige Chat-Kontingente oder zweimalige Anrechnung nach Übernahme. |
| **Abgrenzungen** | Speicher und veröffentlichte Bilder sind getrennte Grenzen. Technische Gleichheit erweitert keine Befugnis. |
| **Offene Details** | P9 prüft eindeutige Summen bei geteilten Referenzen, ohne fremde private Treffer offenzulegen. P10 prüft die Ansicht. |
| **Quelle** | [P8.109](../concept/P8-Hosting-und-Domains.md#p8109--einmalige-speicheranrechnung-für-chat-anhänge) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-110-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-110-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Beim Entzug des Website-Zugangs sperrt MAGICKS private Anhänge auf dieser Website sofort. Ausschließlich privat verwendete Dateien werden nach zunächst 30 Tagen ab Entzug automatisch gelöscht. Erst die endgültige Entfernung gibt deren Speicher frei. |
| **Datum** | 2027-01-01 (Zusammenführung P8.110) |
| **Geltungsbereich** | Private Anhänge nach Entzug des Website-Zugangs |
| **Grund** | Ein Mitarbeiterwechsel soll keine persönlichen Unterlagen weitergeben und keine Unternehmensinhalte entfernen. |
| **Konsequenz** | Sofort sperren, Rückkehr derselben Person ermöglichen und den privaten Verbrauch nach endgültiger Entfernung freigeben. Prüffall **PF-P8-110** ist **GEPLANT**. |
| **Relevante Alternativen** | Private Daten an den Nachfolger übertragen oder alle Dateien sofort vernichten. |
| **Abgrenzungen** | Startwert ab Website-Entzug. Kein Zugriff auf fremde Verläufe und kein Eingriff in andere Unternehmen. |
| **Offene Details** | P12 prüft die endgültigen Fristen, den Umgang mit Überschneidungen, Aufbewahrungspflichten, Backups und Löschsperren. |
| **Quelle** | [P8.110](../concept/P8-Hosting-und-Domains.md#p8110--private-anhänge-nach-entzug-des-website-zugangs) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-111-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-111-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Benutzer können den eigenen MIA-Verlauf einer Website löschen oder einzelne Anhänge entfernen. Ausschließlich private Anhänge gelangen für zunächst 30 Tage in den privaten Papierkorb. Bestehende Website-Inhalte und Aufträge bleiben erhalten. |
| **Datum** | 2027-01-01 (Zusammenführung P8.111) |
| **Geltungsbereich** | Gespräch oder einzelne Anhänge löschen |
| **Grund** | Die persönliche Unterhaltung ist keine Voraussetzung für den Fortbestand einer Website. |
| **Konsequenz** | Vorab informieren, Chat und Anhänge gezielt löschen können und verbleibende geschützte Zwecke erhalten. Prüffall **PF-P8-111** ist **GEPLANT**. |
| **Relevante Alternativen** | Löschen aller Geschäftsdaten mit dem Chat oder nur ein Ausblenden des Gesprächs. |
| **Abgrenzungen** | Der private Papierkorb schützt Anhänge. Er verlängert keine Frist für entfernte Gesprächsinhalte. |
| **Offene Details** | P12 legt die endgültigen Löschregeln für Kopien, Sicherungen und Nachweise fest. P9 prüft geteilte Verwendungen. |
| **Quelle** | [P8.111](../concept/P8-Hosting-und-Domains.md#p8111--gespräch-oder-einzelne-anhänge-löschen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-112-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-112-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Auftragserteilung sichert MAGICKS automatisch nur die für die Ausführung benötigten und freigegebenen Informationen beim Auftrag. Der Auftrag bleibt unabhängig vom persönlichen MIA-Verlauf bearbeitbar. |
| **Datum** | 2027-01-01 (Zusammenführung P8.112) |
| **Geltungsbereich** | Laufende Aufträge unabhängig vom Chat sichern |
| **Grund** | Laufende Arbeiten müssen bei Chatlöschung oder Personalwechsel ohne Zugriff auf private Unterhaltung fortgesetzt werden können. |
| **Konsequenz** | Erforderliche Angaben getrennt sichern, fehlende Details nachfragen und temporäre Arbeitsdateien regelgerecht entfernen. Prüffall **PF-P8-112** ist **GEPLANT**. |
| **Relevante Alternativen** | Einen gesamten privaten Chat archivieren oder alle laufenden Aufträge bei Chatlöschung abbrechen. |
| **Abgrenzungen** | Der Auftrag erhält nur die für seinen Zweck freigegebenen Daten. Er ersetzt weder die Kostenbestätigung noch notwendige Veröffentlichungsfreigaben. |
| **Offene Details** | P9 prüft gleichzeitige Auftragserteilung und Löschung. P12 klärt Aufbewahrung und Bereinigung der Arbeitsdateien. |
| **Quelle** | [P8.112](../concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-113-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-113-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Im Master Admin unter „Systemstatus & Monitoring“ sind aktuelle Werte, Verlauf und verbleibende Reserven einsehbar. Jede Erweiterung erfordert die ausdrückliche Freigabe des Owners. |
| **Datum** | 2027-01-01 (Zusammenführung P8.113) |
| **Geltungsbereich** | Systemstatus und bedarfsgerechter Ausbau |
| **Grund** | Engpässe müssen vor einer Investition sichtbar und messbar sein. |
| **Konsequenz** | Die Ansicht führt Ist-Werte, Trends und Kosten mit konkreten Handlungsoptionen zusammen. Prüffall **PF-P8-113** ist **GEPLANT**. |
| **Relevante Alternativen** | Pauschale Aufrüstung ab einer Websitezahl oder auf Vorrat. |
| **Abgrenzungen** | P8.70 und P8.71 regeln die Laststeuerung. P8.75 und P8.76 gelten ab Produktion. |
| **Offene Details** | P9, P10 und P13 prüfen Messquellen, Darstellung, Isolation und Kosten. |
| **Quelle** | [P8.113](../concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-114-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-114-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der spätere interne KI-Geschäftsführer „Grok-Bot“ soll Betriebszustand und Wirtschaftlichkeit laufend im Blick behalten. Die regelbasierte Überwachung arbeitet eigenständig weiter. |
| **Datum** | 2027-01-01 (Zusammenführung P8.114) |
| **Geltungsbereich** | Grok-Bot für Betrieb und Wirtschaftlichkeit |
| **Grund** | Der Owner braucht frühzeitig verständliche Empfehlungen auf Basis der tatsächlichen Lage. |
| **Konsequenz** | Betriebsdaten und zugehörige Kosten kontrolliert bereitstellen. Die Auswertung kann später ergänzt werden. Prüffall **PF-P8-114** ist **GEPLANT**. |
| **Relevante Alternativen** | Ständige KI-Abfragen für jede Messung oder Übernahme der Aufgabe durch MIA. |
| **Abgrenzungen** | Kein Startzwang, Anbieterentscheid oder zusätzliches Recht. A4 und Budgetgrenzen bleiben erhalten. |
| **Offene Details** | Eigener Workstream für Zugriff, Auswertungstakt, Datenqualität und Kosten. P13 bewertet die Kalkulation. |
| **Quelle** | [P8.114](../concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-115-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-115-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Läuft die enthaltene Standarddomain vor dem bezahlten Ende der gekündigten Website ab, übernimmt MAGICKS die zur Vertragserfüllung notwendige Verlängerung vollständig. |
| **Datum** | 2027-01-01 (Zusammenführung P8.115) |
| **Geltungsbereich** | Inklusivdomain bis zum bezahlten Website-Ende |
| **Grund** | Die Website muss bis zum bezahlten Ende erreichbar bleiben. |
| **Konsequenz** | Den unvermeidbaren Anbieteraufwand intern erfassen. Keine neue Kundenrechnung oder dauerhafte Reaktivierung. Prüffall **PF-P8-115** ist **GEPLANT**. |
| **Relevante Alternativen** | Vorzeitige Abschaltung oder Weiterberechnung des Anbieterjahrs. |
| **Abgrenzungen** | Nur die enthaltene verwaltete Standarddomain. Kundenrechte und andere Verträge bleiben erhalten. |
| **Offene Details** | Anbieterfristen und Sonderfälle in P11 bis P12B, tatsächliche Marge in P13 prüfen. |
| **Quelle** | [P8.115](../concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-116-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-116-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur im Rahmen einer vorab autorisierten Domainumstellung darf MAGICKS eigene DNS-Änderungen kontrolliert auf den gesicherten funktionierenden Stand zurücksetzen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.116) |
| **Geltungsbereich** | Sichere Rückkehr bei einer DNS-Umstellung |
| **Grund** | Ein fehlgeschlagener Wechsel darf keine funktionierenden Fremddienste oder zwischenzeitlichen Änderungen zerstören. |
| **Konsequenz** | Vorherige und eigene Werte vergleichen, Erfolg erneut prüfen und Unsicherheit melden. Prüffall **PF-P8-116** ist **GEPLANT**. |
| **Relevante Alternativen** | Gesamte DNS-Zone blind zurückspielen oder unbegrenzt automatisch reparieren. |
| **Abgrenzungen** | Nur der freigegebene Umstellungsauftrag. P8.66 erlaubt keine allgemeinen DNS-Reparaturen. |
| **Offene Details** | Zugriff je Anbieter, Verteilungsdauer, sichere Rückkehr und manuelle Anleitung nachweisen. |
| **Quelle** | [P8.116](../concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-117-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-117-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur der Hauptbenutzer der jeweiligen Website darf kundenveranlasste Domainänderungen beauftragen und freigeben. Kritische Vorgänge erfordern eine erneute starke Identitätsbestätigung. |
| **Datum** | 2027-01-01 (Zusammenführung P8.117) |
| **Geltungsbereich** | Domainänderungen durch den Hauptbenutzer |
| **Grund** | Eine unberechtigte Änderung könnte Website und Mail gleichzeitig übernehmen oder abschalten. |
| **Konsequenz** | MIA vermittelt Anfragen. Das Backend erzwingt die jeweilige Freigabe auch bei direktem Zugriff. Prüffall **PF-P8-117** ist **GEPLANT**. |
| **Relevante Alternativen** | Freier Zugriff für Mitarbeiter oder kundenseitig definierte DNS-Rollen. |
| **Abgrenzungen** | Freigegebene Routinevorgänge nach P8.18 und P8.23 bleiben möglich. Inhaberschaft bleibt getrennt. |
| **Offene Details** | Sicheren Geheimnisweg, Nachweis und erneute Identitätsprüfung mit P9, P10 und dem Sicherheitsworkstream ausarbeiten. |
| **Quelle** | [P8.117](../concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-118-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-118-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Persönliche Meldungen an den Owner folgen vier konfigurierbaren Dringlichkeitsstufen. Kritische Alarme gehen rund um die Uhr sofort per E-Mail und SMS über einen unabhängigen Weg heraus. |
| **Datum** | 2027-01-01 (Zusammenführung P8.118) |
| **Geltungsbereich** | Alarmstufen und Kanäle für den Owner |
| **Grund** | Bei einem Totalausfall muss der Owner unabhängig vom betroffenen System handeln können. |
| **Konsequenz** | Startkanäle und Stufen stehen fest. Sammelursachen zusammenfassen, bei Verschärfung sofort handeln. Prüffall **PF-P8-118** ist **GEPLANT**. |
| **Relevante Alternativen** | Jede Warnung per SMS oder ausschließlich über den Master Admin melden. |
| **Abgrenzungen** | Ergänzt DEC-P8-50-001 und DEC-P8-67-001. Kundenmeldungen folgen P8.51 und P8.52. |
| **Offene Details** | P8.119 und P8.120 erfordern einen Zustellungs- und Ausfallnachweis vor Produktion. |
| **Quelle** | [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-119-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-119-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | HetrixTools Free ist der bevorzugte Prüfkandidat für externe Überwachung und SMS. Für den Einstieg sind 100 zusätzliche SMS-Credits für 10 USD als Planwert vorgesehen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.119) |
| **Geltungsbereich** | Externe Alarmierung und SMS-Guthaben |
| **Grund** | Die Außenüberwachung soll auch bei einem VPS-Ausfall bezahlbar und erreichbar bleiben. |
| **Konsequenz** | Guthaben und Anmeldepflicht überwachen. Die tatsächliche unabhängige Alarmkette vor Einführung belegen. Prüffall **PF-P8-119** ist **GEPLANT**. |
| **Relevante Alternativen** | UptimeRobot oder ein ergänzender SMS-Dienst bei nachgewiesenen Lücken. |
| **Abgrenzungen** | Alle Preise sind Planwerte. Weder Einkauf noch verbindliche Anbieterauswahl. |
| **Offene Details** | Empfang in Deutschland, Kosten, Lebenszeichen, Tarifbedingungen und Stufen einschließlich Rückmeldung nachweisen. |
| **Quelle** | [P8.119](../concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-120-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-120-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei einem unveränderten kritischen Vorfall erinnert das System den Owner bis zur Quittierung oder bestätigten Behebung. Die Zeitpunkte beziehen sich auf den ersten kritischen Alarm. |
| **Datum** | 2027-01-01 (Zusammenführung P8.120) |
| **Geltungsbereich** | Erinnerungen bis zur Bestätigung kritischer Alarme |
| **Grund** | Ein unbeachteter kritischer Alarm darf nicht untergehen. Unbegrenzte SMS würden unnötige Kosten verursachen. |
| **Konsequenz** | Ein Vorfall hat einen Verlauf mit Erstalarm, Erinnerungen, Quittierung und bestätigter Behebung. Prüffall **PF-P8-120** ist **GEPLANT**. |
| **Relevante Alternativen** | Beliebig viele SMS oder Erledigung durch bloße Empfangsbestätigung. |
| **Abgrenzungen** | Nur persönliche kritische Alarme. P8.51, P8.52 und die technische Prüfung bleiben unabhängig. |
| **Offene Details** | Externe Abbildung der Abstände und Kanäle samt Quittierung und Wiederanlauf prüfen. |
| **Quelle** | [P8.120](../concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-121-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-121-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei vollständigem Ausfall laufen die internen Wiederherstellungsziele gemeinsam ab dem belegten Ausfallbeginn. Fehlt der Beleg, zählt die technische Ausfallbestätigung. |
| **Datum** | 2027-01-01 (Zusammenführung P8.121) |
| **Geltungsbereich** | Messbeginn und Bericht beim vollständigen Wiederanlauf |
| **Grund** | Ein später Alarm oder eine lange Serverbereitstellung darf die gemessene Ausfallzeit nicht verkürzen. |
| **Konsequenz** | Für jede Stufe Ziel und Ist ab demselben Zeitpunkt berichten, drohende Überschreitung melden. Prüffall **PF-P8-121** ist **GEPLANT**. |
| **Relevante Alternativen** | Messung erst ab Owner-Reaktion oder drei nacheinander beginnende Fristen. |
| **Abgrenzungen** | Interne Zeitziele ohne Garantie. Datenverlust und isolierte Speicherstörungen bleiben getrennt. |
| **Offene Details** | Belegqualität, Erkennung bei VPS-Ausfall und reale Zeiten durch P8.122 nachweisen. |
| **Quelle** | [P8.121](../concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-122-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-122-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Täglich die Integrität der Sicherungen automatisch prüfen, monatlich ausgewählte Projekte wiederherstellen und halbjährlich einen vollständigen Wiederanlauf isoliert simulieren. |
| **Datum** | 2027-01-01 (Zusammenführung P8.122) |
| **Geltungsbereich** | Regelmäßige Wiederherstellungsproben |
| **Grund** | Eine lesbare Sicherung beweist weder korrekte Zuordnung noch rechtzeitige Wiederverfügbarkeit. |
| **Konsequenz** | Wiederherstellbarkeit, Zeiten, Rechte und Bereinigung in getrennten Proben belegen. Prüffall **PF-P8-122** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur Dateiprüfungen oder ein dauerhaft betriebener Ersatzserver. |
| **Abgrenzungen** | Keine Produktivumschaltung oder Testfreigabe. Kostenpflichtige Ressourcen nur nach gesonderter Zustimmung. |
| **Offene Details** | P9 und P14 klären Isolation, Schlüsselzugriff, Messverfahren, Belege und Bereinigung. |
| **Quelle** | [P8.122](../concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-123-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-123-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei dauerhaften Zustellfehlern sofort informieren und vor Fristablauf genau eine letzte Warnung senden, falls die Anfrage noch offen ist. Ohne bestätigte Übergabe am Fristende Text und Anhänge löschen. |
| **Datum** | 2027-01-01 (Zusammenführung P8.123) |
| **Geltungsbereich** | Einfache Eskalation bei unzustellbaren Kontaktanfragen |
| **Grund** | Das Unternehmen muss rechtzeitig reagieren können, ohne unnötige Meldungen oder länger gespeicherte Inhalte. |
| **Konsequenz** | Nur innerhalb der Frist wiederholen, einmal abschließend warnen, wiederkehrende Fehler zentral eskalieren. Die vier Einfachheitsfragen gelten phasenübergreifend. Prüffall **PF-P8-123** ist **GEPLANT**. |
| **Relevante Alternativen** | Mehrere feste Vorwarnungen oder unbegrenzte Aufbewahrung bei unklarem Status. |
| **Abgrenzungen** | P8.35 bis P8.37, P8.39 und P8.43 bleiben maßgeblich. Technische Statusklärung verlängert keine Frist. |
| **Offene Details** | P9 und P12 prüfen Warnvorlauf, Statusnachweise, verspätete Rückmeldungen, Löschung und Sicherungen. |
| **Quelle** | [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8-124-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8-124-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Wechsel des Hauptbenutzers gilt je Website. Er verlangt eine starke erneute Bestätigung, die Annahme durch den Nachfolger und eine widerrufbare Wartezeit von 24 Stunden. |
| **Datum** | 2027-01-01 (Zusammenführung P8.124) |
| **Geltungsbereich** | Geschützter Wechsel des Hauptbenutzers je Website |
| **Grund** | Eine kompromittierte Sitzung darf keine vollständige Übergabe an einen Angreifer ermöglichen. |
| **Konsequenz** | Starken Nachweis, gezielte Annahme, Warnung an die bisherige Adresse, Widerruf und wirksamen Rechteentzug absichern. Eigenen Sicherheitsworkstream führen. Prüffall **PF-P8-124** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortwechsel per Sitzung oder E-Mail allein, allgemeines Rollen- und Stellvertretersystem. |
| **Abgrenzungen** | Präzisiert P0B.4 und P8.101. Keine Übertragung von Vertrag, Domaininhaberschaft oder privatem Chat. |
| **Offene Details** | Sicherheitsworkstream für Faktoren, Fristbeginn, Sperre nach Änderungen, Vertretungsnachweis und sichere Wiederherstellung. P9 und P10 prüfen Vollzug. |
| **Quelle** | [P8.124](../concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) · [Prüffälle](../concept/P8-Hosting-und-Domains.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) |

---

## DEC-P8B-1-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-1-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Marktstart verwaltet MAGICKS genau einen externen Postfachdienst über ein eigenes E-Mail-Gateway. Openprovider ist der bevorzugte Prüfkandidat, Qboxmail die erste Alternative. OVHcloud dient dem Preisvergleich. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.1) |
| **Geltungsbereich** | Ein externer Anbieter für MAGICKS Mail |
| **Grund** | Ein Dienst für alle neuen Postfächer begrenzt den Betriebsaufwand. Kunden sollen ihre geschäftliche Adresse unter der eigenen Domain einfach verwalten können. |
| **Konsequenz** | Das monatlich kündbare Zusatzprodukt tritt unter der Marke MAGICKS auf. Das Kundenportal zeigt Bestellung, Freischaltung, tatsächlichen Zustand und Kosten. Domainregistrar und Postfachdienst dürfen verschieden sein. Beim Anbieter prüfen, was wirklich aktiv ist. Prüffall **PF-P8B-01** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigener Mailserver auf dem VPS, zwei parallele Integrationen oder automatische Umschaltung zwischen Anbietern. |
| **Abgrenzungen** | Die Reihenfolge ist beschlossen. Auswahl und Beschaffung bleiben offen. Plattformmails mit Resend als Vorzugsrichtung und Kontaktformulare haben eigene Versandwege. Der Markenauftritt setzt kein eigenes Webmail voraus. |
| **Offene Details** | Reseller-Rechte, Vertrags- und Einkaufskonditionen, API, Anbieterstatus, Betrieb mit fremdem Registrar, Zustellgrenzen, Support, Datenschutz und sichere Beendigung nachweisen. Auch Export und Wiederherstellung einzelner Postfächer prüfen. |
| **Quelle** | [P8B.1](../concept/P8B-MAGICKS-Mail.md#p8b1--ein-externer-anbieter-für-magicks-mail) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-2-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-2-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Jedes bezahlte Postfach erhält 25 GB. Die Erweiterung auf insgesamt 50 GB kostet 2,99 € zusätzlich, die auf 100 GB insgesamt 7,99 € zusätzlich je Postfach und Monat, jeweils netto. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.2) |
| **Geltungsbereich** | Speicherstufen je Postfach |
| **Grund** | Unterschiedliche Postfächer derselben Firma benötigen unterschiedlich viel Platz. |
| **Konsequenz** | Das erste Postfach einer Unternehmensdomain kostet 9,99 €, jedes weitere derselben Domain 4,99 € monatlich netto. Der Hauptbenutzer bestätigt die Kosten im Portal oder im von MIA begleiteten Ablauf. Speicherstufen und Preise sind im Master Admin konfigurierbar. Bestehende Vertragsversionen bleiben gewahrt. Prüffall **PF-P8B-02** ist **GEPLANT**. |
| **Relevante Alternativen** | Gemeinsamer Speicherpool, Aufpreis für alle Adressen oder automatische Hochstufung. |
| **Abgrenzungen** | Die GB-Werte sind Gesamtgrößen. Für 100 GB wird ausschließlich der Aufpreis der höchsten Stufe angesetzt. Website-Medien, Bilderkontingente, Portalplätze und Postfächer bleiben getrennt. Aliasse nutzen das Zielpostfach. |
| **Offene Details** | Quoten je Postfach, korrekte Anzeige beim Anbieter, Einkauf, Marge und Vertragsversionen vor dem Verkauf prüfen. |
| **Quelle** | [P8B.2](../concept/P8B-MAGICKS-Mail.md#p8b2--speicherstufen-je-postfach) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-3-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-3-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei 80 % erscheinen ein Hinweis im Kundenportal und eine E-Mail. Bei 90 % empfiehlt MAGICKS Bereinigung oder Erweiterung. Bei 95 % warnt MAGICKS den Hauptbenutzer dringend. Bei 100 % folgen eine kritische Meldung und unmittelbare Handlungsempfehlungen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.3) |
| **Geltungsbereich** | Warnungen bei knappem Postfachspeicher |
| **Grund** | Ein volles Postfach kann die Erreichbarkeit eines Unternehmens beeinträchtigen. |
| **Konsequenz** | Die Belegung bleibt im Portal einsehbar. Eine hinterlegte Kontaktadresse außerhalb des betroffenen Postfachs zusätzlich benachrichtigen, sofern vorhanden. MIA erklärt die Möglichkeiten anhand von Quoten und Preisen. Bei bereits gebuchten 100 GB individuelle Hilfe anbieten. Prüffall **PF-P8B-03** ist **GEPLANT**. |
| **Relevante Alternativen** | Automatisches Zukaufen von Speicher oder automatisches Löschen von Nachrichten. |
| **Abgrenzungen** | Keine automatische Buchung und keine Löschung zur Bereinigung. MIA braucht keine Nachrichteninhalte. Für Website-Medien gelten eigene Schwellen. |
| **Offene Details** | Das tatsächliche Verhalten des Dienstes bei vollem Postfach für Eingang und Versand, die Aktualität der Belegung und die Zustellung von Warnungen prüfen. |
| **Quelle** | [P8B.3](../concept/P8B-MAGICKS-Mail.md#p8b3--warnungen-bei-knappem-postfachspeicher) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-4-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-4-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine Verkleinerung kann jederzeit für das Periodenende vorgemerkt werden. Den bezahlten Umfang bis dahin erhalten, sieben Tage und einen Tag vorher erinnern und die tatsächliche Belegung vor der Umstellung erneut prüfen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.4) |
| **Geltungsbereich** | Speichererweiterung verkleinern oder kündigen |
| **Grund** | Neue Nachrichten können einen zunächst passenden Zieltarif vor dem Wechsel zu klein werden lassen. |
| **Konsequenz** | Bei Überschreitung einmalig 30 Tage kostenlose Kulanz ab dem geplanten Wechsel vorsehen, sofern technisch möglich. Bei anhaltender Überschreitung persönlich klären. MAGICKS übernimmt nötige manuelle Schritte und trägt anbieterbedingte Verzögerungen. Die Kundschaft nutzt Portal oder MIA. Prüffall **PF-P8B-04** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortige Reduzierung trotz laufender Zahlung oder ungefragte kostenpflichtige Verlängerung. |
| **Abgrenzungen** | Keine automatische Löschung, keine ungefragte Weiterberechnung des gekündigten Aufpreises. Postfach und Website bleiben bestehen. Die Kulanz ist vom Website-Medienmodell unabhängig. |
| **Offene Details** | Manuelle Reduzierung, Zustellung und Kosten in der Kulanz sowie das Vorgehen bei fehlender technischer Kulanz oder ausbleibender Einigung klären. Der Kunde darf keine technisch ungesicherte Zusage erhalten. |
| **Quelle** | [P8B.4](../concept/P8B-MAGICKS-Mail.md#p8b4--speichererweiterung-verkleinern-oder-kündigen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-5-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-5-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nach ausdrücklicher Kostenbestätigung des Hauptbenutzers die Freischaltung sofort anstoßen. Erst ab nachgewiesener Nutzbarkeit den Mehrpreis anteilig für den Rest der Periode berechnen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.5) |
| **Geltungsbereich** | Freischaltung und Abrechnung einer Erweiterung |
| **Grund** | Eine Bestellung kann bestätigt sein, obwohl der zusätzliche Platz noch fehlt. Wiederholungen dürfen keine zweite Belastung auslösen. |
| **Konsequenz** | Die gemeinsame Abrechnungslogik der Medienpakete wiederverwenden. Vor einer automatischen Wiederholung den tatsächlichen Anbieterstand abgleichen. Doppelbuchungen abfangen. Im Portal beantragte und verfügbare Größe sowie Bearbeitungsstand zeigen. MIA informiert über Erfolg oder Fehlschlag. Prüffall **PF-P8B-05** ist **GEPLANT**. |
| **Relevante Alternativen** | Berechnung ab Auftragseingang oder voller neuer Aufpreis zusätzlich zum alten Aufpreis. |
| **Abgrenzungen** | Bei Fehlschlag keine Berechnung. Für den Wechsel von 50 auf 100 GB beträgt der monatliche Unterschied 7,99 € − 2,99 € = 5,00 €. Die gemeinsame Logik vermischt keine Kontingente. |
| **Offene Details** | P11 bis P11C klären Rundung, Zeitgrenzen, Sonderperioden und Neuzuordnung. Statusabgleich, Wiederholungsgrenzen und Kosten bei verzögerter Bestätigung nachweisen. |
| **Quelle** | [P8B.5](../concept/P8B-MAGICKS-Mail.md#p8b5--freischaltung-und-abrechnung-einer-erweiterung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-6-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-6-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein Alias ist eine kostenlose zusätzliche Empfangsadresse eines bestehenden Postfachs. Ziel sind unbegrenzt viele kostenlose Aliasse, soweit die Anbieterbedingungen dies zulassen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.6) |
| **Geltungsbereich** | Kostenlose Aliasse und eigene Postfächer |
| **Grund** | Mehrere Adressen eines Betriebs können in denselben Eingang führen. Ein vertraulicher oder getrennter Eingang braucht ein eigenes Postfach. |
| **Konsequenz** | Im Portal und über MIA verwalten. MIA fragt zuerst, ob ein gemeinsamer Eingang genügt. Bei verschiedenen Mitarbeitenden oder vertraulichen Inhalten ein separates Postfach empfehlen und vor der Buchung dessen Preis zeigen. Prüffall **PF-P8B-06** ist **GEPLANT**. |
| **Relevante Alternativen** | Für jede Adresse ein volles Postfach verkaufen oder Zugangsdaten des Zielpostfachs an weitere Personen verteilen. |
| **Abgrenzungen** | Der Alias hat weder eigenen Speicher noch eigene Anmeldung. Versand unter dem Alias ist ein Ziel unter Anbietervorbehalt. Einrichtung und Aliasse sind im Preis enthalten. |
| **Offene Details** | Zulässige Aliaszahl, Empfang, Absenderwahl, Antworten und Anbietergrenzen prüfen. Erst dann unbegrenzte Anzahl oder Aliasversand zusagen. |
| **Quelle** | [P8B.6](../concept/P8B-MAGICKS-Mail.md#p8b6--kostenlose-aliasse-und-eigene-postfächer) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-7-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-7-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer kann im Portal oder über MIA einen Alias derselben Domain unter Beibehaltung der Adresse in ein eigenes Postfach mit 25 GB und eigenem Zugang umwandeln. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.7) |
| **Geltungsbereich** | Einen Alias in ein Postfach umwandeln |
| **Grund** | Eine bisher gemeinsam genutzte Adresse kann später einen eigenen Empfänger benötigen. |
| **Konsequenz** | Der Hauptbenutzer bestätigt vorher die zusätzlichen Kosten von 4,99 € netto pro Monat. Erst nach geprüfter Freischaltung abrechnen. Ab erfolgreichem Wechsel neue Nachrichten ausschließlich dem neuen Postfach zustellen. Bei Fehler den bisherigen Zustellweg erhalten oder wiederherstellen. Prüffall **PF-P8B-07** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle alten Nachrichten des gemeinsamen Eingangs automatisch kopieren. |
| **Abgrenzungen** | Bisher empfangene Nachrichten bleiben im ursprünglichen Eingang. Berechtigte können einzelne Nachrichten selbst weiterleiten. Das Postfach erfordert keinen neuen kostenpflichtigen Portalplatz. |
| **Offene Details** | Adresskonflikte, Zustellung im Wechselzeitraum, Rückkehr und Kostenschutz mit dem gewählten Anbieter erproben. |
| **Quelle** | [P8B.7](../concept/P8B-MAGICKS-Mail.md#p8b7--einen-alias-in-ein-postfach-umwandeln) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-8-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-8-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur der Hauptbenutzer darf ein Postfach in einen kostenlosen Alias eines anderen bestehenden Postfachs derselben Domain umwandeln. Vor Bestätigung Ziel und Preisfolge anzeigen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.8) |
| **Geltungsbereich** | Ein Postfach in einen Alias umwandeln |
| **Grund** | Beim Ausscheiden einer Person kann die Adresse weiter erreichbar bleiben. |
| **Konsequenz** | Den bisherigen Zugang samt Sitzungen auf Wunsch sofort sperren. Neue Nachrichten nach erfolgreichem Wechsel an das gewählte Ziel leiten. Das bisherige kostenpflichtige Postfach und seine Erweiterungen enden zum Periodenende. Vor endgültiger Löschung geschützten Export für Berechtigte anbieten und deutlich warnen. Prüffall **PF-P8B-08** ist **GEPLANT**. |
| **Relevante Alternativen** | Alte Nachrichten ungeprüft an die Person mit Zugang zum Zielpostfach weitergeben. |
| **Abgrenzungen** | Keine automatische Übertragung oder Offenlegung alter Nachrichten. Beim letzten Postfach sämtliche abhängigen Aliasse anderweitig versorgen oder ausdrücklich aufgeben. Ohne geeignetes Ziel ist die Aliasumwandlung ausgeschlossen. |
| **Offene Details** | Anbieter muss den sicheren Übergang unter derselben Adresse nachweisen. Technische Trennung von Sperre, Weiterleitung, Export, Vertragsende und Löschung sowie P12-Fristen klären. |
| **Quelle** | [P8B.8](../concept/P8B-MAGICKS-Mail.md#p8b8--ein-postfach-in-einen-alias-umwandeln) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-9-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-9-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur der Hauptbenutzer darf nach erneuter starker Identitätsbestätigung zum Ende der bezahlten Abrechnungsperiode kündigen. Bis zum Wirksamwerden bleibt die Kündigung widerrufbar. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.9) |
| **Geltungsbereich** | Ein Postfach vollständig kündigen |
| **Grund** | Eine Adresse kann noch Kontaktanfragen, Rechnungen, Warnungen oder Nachrichten zur Kontowiederherstellung empfangen. |
| **Konsequenz** | MIA erklärt je nach Bedarf Verkleinerung, Alias oder vollständige Kündigung. Vorher MAGICKS-Verwendungen prüfen, Aliasse neu zuordnen oder ausdrücklich aufgeben. Ein geschützter Export ist vorzusehen. Sieben Tage und 24 Stunden vor Ende erinnern. Alle zugehörigen Speichererweiterungen enden mit dem Postfach. Prüffall **PF-P8B-09** ist **GEPLANT**. |
| **Relevante Alternativen** | Den Auftrag beim Anbieter sofort löschen oder Zieladressen ohne Freigabe umschreiben. |
| **Abgrenzungen** | Sofortige Zugangssperre bleibt unabhängig möglich. Website-Änderungen brauchen die üblichen Freigaben. Endgültige Löschung folgt P12. Bei Wegfall des ersten Postfachs rückt ein verbleibendes zum Grundpreis nach. |
| **Offene Details** | Abhängigkeiten außerhalb von MAGICKS sind nicht vollständig erkennbar. Ersatzwege bei alleiniger Wiederherstellungsadresse, Fristen, Sperren, Widerruf, Export und automatische Verlängerung beim Anbieter klären. |
| **Quelle** | [P8B.9](../concept/P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-10-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-10-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MAGICKS Mail ist technisch und vertraglich eigenständig. Bei Website-Pause, Kündigung, Ablöse oder Hostingwechsel kann Mail weiterlaufen, sofern Domain und Mailrouting gesichert sind. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.10) |
| **Geltungsbereich** | Mail nach Ende der Website weiterführen |
| **Grund** | Die Erreichbarkeit eines Unternehmens kann über die Laufzeit seiner Website hinaus erforderlich sein. |
| **Konsequenz** | Bei einer Inklusivdomain die ausdrücklich kostenpflichtig gewählte Weiterführung oder den Transfer mit gesichertem Mailrouting anbieten. Bestehende Laufzeiten beachten. Vor Transfer DNS prüfen. Bei geplanter Domainaufgabe Folgen für jede betroffene Adresse klären. Prüffall **PF-P8B-10** ist **GEPLANT**. |
| **Relevante Alternativen** | Mailvertrag mit der Website beenden oder die bisher enthaltene Domain automatisch entgeltlich verlängern. |
| **Abgrenzungen** | Für weiterlaufende Verträge bleibt ein kostenloser, eingeschränkter Portalzugang mit Mail, gegebenenfalls Domains, Rechnungen, Zahlungsmethoden, Verträgen, MIA und erneuter Website-Buchung. Website-Rechte und private Chats bleiben abgegrenzt. |
| **Offene Details** | Zuständiger Hauptbenutzer und sichere Vertretung nach Website-Ende, mehrere Websites, getrennte Abrechnung, ungeklärte Domainversorgung und Zustellbarkeit beim Transfer nachweisen. |
| **Quelle** | [P8B.10](../concept/P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-11-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-11-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Marktstart kann der Kunde MAGICKS Mail mit einer Website oder später zu einer bestehenden Website buchen. Reine Mail-Neukunden können zunächst keinen Vertrag abschließen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.11) |
| **Geltungsbereich** | Vertriebsstart und spätere Einzelvermarktung |
| **Grund** | Der gemeinsame Einstieg begrenzt den Aufwand für Kundenaufnahme, Domainprüfung, Missbrauchsprävention und Betreuung. |
| **Konsequenz** | Bestehende Mailkunden dürfen nach Website-Ende weitere Postfächer und Speicher buchen. Eigenständige Registrierung, Domainregistrierung oder Verbindung, Mailverwaltung und MIA mit späterem Website-Angebot als Erweiterung vorsehen. Der Master Admin soll diesen Vertrieb zentral freischalten können. Prüffall **PF-P8B-11** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigenständiger Vertrieb an alle Neukunden ab dem ersten Tag. |
| **Abgrenzungen** | ERSETZT die frühere pauschale Einordnung von Geschäftsmail als spätere Option in P1. Offen bleibt der Termin für den Einzelvertrieb. Die bestehende Mailnutzung hängt nicht von dessen Freischaltung ab. |
| **Offene Details** | Vor einer eigenen Freigabe für Einzelvertrieb Erfahrungen, tatsächliche Kosten, Support, Wirtschaftlichkeit und Missbrauchsschutz bewerten. |
| **Quelle** | [P8B.11](../concept/P8B-MAGICKS-Mail.md#p8b11--vertriebsstart-und-spätere-einzelvermarktung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) · [P1.10](../concept/P1-Produkt.md#p110--langfristige-entwicklung) |

---

## DEC-P8B-12-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-12-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor jeder Domainverbindung die vorhandenen Mailserver, DNS-Einträge und Abhängigkeiten prüfen und die bisherige Konfiguration sichern. Nach der Website-Umstellung die Mailkonfiguration erneut prüfen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.12) |
| **Geltungsbereich** | Bestehende Maildienste beim Websitewechsel schützen |
| **Grund** | Eine Website kann den Hoster wechseln, während die E-Mail-Adressen beim bisherigen Dienst bleiben. |
| **Konsequenz** | MIA erklärt den Weiterbetrieb. Website und Mail getrennt behandeln. Bei unklarer Versorgung vor einem betroffenen Eingriff manuell klären. Beim autorisierten Domainwechsel nur die eigenen Änderungen kontrolliert zurücknehmen. Domainänderungen bleiben dem Hauptbenutzer vorbehalten. Prüffall **PF-P8B-12** ist **GEPLANT**. |
| **Relevante Alternativen** | Einrichtung der Website mit einem automatischen Tausch der Mailzustellung verbinden. |
| **Abgrenzungen** | P8B.13 hat den zunächst erwogenen Anbieterwechsel für Mail zum Start zurückgestellt. Geschützte Domaintransfers bleiben möglich. Für eine spätere Mailmigration wären ein ausdrücklicher Auftrag des Hauptbenutzers, dessen erneute starke Bestätigung, eine gesondert freigegebene Umstellung und eine sichere Rückkehr erforderlich. |
| **Offene Details** | Bestehende und automatisch gesetzte Mail-Einträge, externe DNS-Verwaltung und Verhalten bei unvollständiger Erkennung nachweisen. Eine spätere Empfehlung zur Kündigung des Altdienstes käme frühestens nach erfolgreicher Übernahme infrage. |
| **Quelle** | [P8B.12](../concept/P8B-MAGICKS-Mail.md#p8b12--bestehende-maildienste-beim-websitewechsel-schützen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-13-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-13-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Neue Domains und bestehende Domains ohne Maildienst kommen für MAGICKS Mail infrage. Vorhandene Maildienste bleiben beim bisherigen Anbieter. MAGICKS bietet zum Marktstart keinen Anbieterwechsel für Kundenpostfächer und keinen Umzugsservice an. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.13) |
| **Geltungsbereich** | Marktstart ohne Mailumzug |
| **Grund** | Ein eigener Migrationsdienst würde zusätzliche Zugriffe, Fehlerfälle und Support für unterschiedliche Fremdsysteme erfordern. |
| **Konsequenz** | MIA erklärt den Schutz des vorhandenen Dienstes. Keine Übernahme alter Nachrichten, keine Speicherung fremder Postfachzugangsdaten, keine Migrationssoftware oder Nachsynchronisation und kein Verkauf einer Migrationsleistung. Eine spätere Neubewertung bei ausreichender Nachfrage nur im Masterplan vormerken. Prüffall **PF-P8B-13** ist **GEPLANT**. |
| **Relevante Alternativen** | Automatisierten oder kostenpflichtigen Mailumzug zum Start anbieten. |
| **Abgrenzungen** | ERSETZT den ursprünglichen Vorschlag zum Umzugsservice und grenzt P8B.12 ein. Kein eigener Workstream. Ein autorisierter Domaintransfer, interne Aliaswechsel und ein geschützter Export bleiben eigenständige Vorgänge. |
| **Offene Details** | Erkennung tatsächlich unversorgter Domains und Abgrenzung externer Mailabhängigkeiten vor Einrichtung prüfen. Eine spätere Neubewertung begründet keine Freigabe. |
| **Quelle** | [P8B.13](../concept/P8B-MAGICKS-Mail.md#p8b13--marktstart-ohne-mailumzug) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) · [DEC-P8-14-001](#dec-p8-14-001) |

---

## DEC-P8B-14-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-14-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Zum Start nutzen Kunden bestehende E-Mail-Apps auf dem Smartphone und E-Mail-Programme auf dem Computer. Webmail bleibt als mögliche spätere Erweiterung offen. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.14) |
| **Geltungsbereich** | Zugriff über Smartphone und Computer |
| **Grund** | Die beiden Gerätewege reichen für den vereinbarten Startumfang aus. |
| **Konsequenz** | Einrichtungsanleitungen und nötige Serverangaben gerätespezifisch bereitstellen. MIA begleitet die Einrichtung ohne Zugriff auf Passwörter oder Nachrichten. Für den Postfachzugriff ist kein kostenpflichtiger Portalbenutzer erforderlich. Prüffall **PF-P8B-14** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigener Mailclient, eingebettetes Webmail oder ein Webmail-Link als dritter Startweg. |
| **Abgrenzungen** | ERSETZT den Vorschlag, Webmail zum Start einzurichten oder zu verlinken. Keine Arbeit an Browserzugang, eigener Webmail-Domain, Logo oder Einbettung. Eine vorhandene Anbieterfunktion begründet weder eine MAGICKS-Zusage noch einen Auftrag zur Abschaltung. |
| **Offene Details** | Vor Anbieterentscheidung beide Gerätewege, unterstützte Programme, sichere Anmeldung und Einrichtung ohne verpflichtenden Webmail-Schritt prüfen. Die unterstützten Programme sind noch nicht zugesichert. |
| **Quelle** | [P8B.14](../concept/P8B-MAGICKS-Mail.md#p8b14--zugriff-über-smartphone-und-computer) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-15-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-15-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer legt das Postfach an und übermittelt einen geschützten Einrichtungslink an die vorgesehene Person. Der Link gilt 24 Stunden, ist einmal verwendbar und kann vom Hauptbenutzer jederzeit widerrufen und neu erstellt werden. |
| **Datum** | 2027-01-01 (Zusammenführung P8B.15) |
| **Geltungsbereich** | Geschützte Übergabe eines neuen Postfachs |
| **Grund** | Ein Mitarbeiter soll sein eigenes Passwort festlegen und sein Postfach ohne kostenpflichtigen Website-Zugang einrichten können. |
| **Konsequenz** | Die Person setzt das Passwort über die geschützte Einrichtung selbst und erhält anschließend die passende Geräteanleitung. Kein Passwort im Klartext per E-Mail oder Chat versenden. Der Hauptbenutzer erkennt im Portal, ob die Einrichtung erfolgt ist. MIA und Master Admin sehen das Passwort nicht. Prüffall **PF-P8B-15** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein Passwort im Klartext per E-Mail oder Chat versenden oder für die Einrichtung einen Website-Benutzer verlangen. |
| **Abgrenzungen** | Einrichtungsstatus, Geräteeinrichtung und tatsächlich nutzbares Postfach unterscheiden. Ein verwendeter, abgelaufener oder widerrufener Link gewährt keinen weiteren Zugang. Der Link ist keine Einladung für einen Website-Platz. |
| **Offene Details** | Anbieterunterstützung, sichere Übergabe an den richtigen Empfänger, Beginn des Zeitfensters, gleichzeitige Einlösung, Widerruf, Neuausstellung und belastbaren Status mit dem Sicherheitsworkstream prüfen. |
| **Quelle** | [P8B.15](../concept/P8B-MAGICKS-Mail.md#p8b15--geschützte-übergabe-eines-neuen-postfachs) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-16-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-16-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Preis für ein neues Postfach läuft erst, wenn der Hauptbenutzer die Kosten ausdrücklich bestätigt hat und MAGICKS das Postfach nachweislich nutzbar bereitgestellt hat. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.16) |
| **Geltungsbereich** | Abrechnungsbeginn je Postfach |
| **Grund** | Ein bestätigter Auftrag kann auf die Domain warten. Umgekehrt kann der Empfänger sein Gerät erst Tage nach der Bereitstellung einrichten. |
| **Konsequenz** | Die erfolgreiche Anlage beim Anbieter, die richtige Domainkonfiguration, die technische Möglichkeit zum Senden und Empfangen sowie die erfolgreiche Bereitstellung des Einrichtungslinks gemeinsam prüfen. Zusätzliche Postfächer anteilig für den Rest der Abrechnungsperiode berechnen. Prüffall **PF-P8B-16** ist **GEPLANT**. |
| **Relevante Alternativen** | Abrechnung bereits bei der Bestellung, mit der Website-Veröffentlichung oder erst nach der ersten persönlichen Anmeldung. |
| **Abgrenzungen** | Die Website-Miete beginnt weiterhin nach P3.12. Bei fehlgeschlagener Einrichtung fällt kein Postfachpreis an. Ein späterer Linkablauf beendet kein nutzbares Postfach. Ein Ersatzlink ist kostenlos und startet keine neue Abrechnung. |
| **Offene Details** | P9 und P11–P11C klären den belastbaren Zeitpunkt, die Nachweise je Voraussetzung und die Rundung für Teilperioden. |
| **Quelle** | [P8B.16](../concept/P8B-MAGICKS-Mail.md#p8b16--abrechnungsbeginn-je-postfach) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-17-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-17-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Den Einrichtungsstand je Postfach im Kundenportal verständlich anzeigen. Bis zur erfolgreichen Bereitstellung kann der Kunde kostenlos stornieren. Bis dahin berechnet MAGICKS nichts. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.17) |
| **Geltungsbereich** | Verzögerte oder fehlgeschlagene Einrichtung |
| **Grund** | Bei einer Verzögerung muss der Kunde wissen, ob er etwas tun muss oder MAGICKS den Vorgang klärt. |
| **Konsequenz** | Bestehende Auftragsüberwachung nutzen. Vor Wiederholung oder Stornierung den wirklichen Anbieterstand klären, doppelte Bestellungen und Belastungen verhindern, technische Fehler möglichst automatisch beheben und anhaltende Probleme intern eskalieren. MIA erklärt die nächsten Schritte. Prüffall **PF-P8B-17** ist **GEPLANT**. |
| **Relevante Alternativen** | Die gesamte Bestellung als fehlgeschlagen markieren oder bei fehlender Antwort sofort neu bestellen. |
| **Abgrenzungen** | Bereits vorhandene Nachrichten schützen. Der Master Admin sieht betroffene Vorgänge und bekannte Ursachen. Der künftige Grok-Bot darf nur freigegebene Zustände überwachen. Für bereits bereitgestellte Postfächer gilt P8B.9. |
| **Offene Details** | P9 und P10 prüfen Statusnachweise, Wiederholung, Erreichbarkeit, Sperren gegen Doppelbuchungen und die Reihenfolge bei gleichzeitiger Stornierung und verspäteter Anbieterbestätigung. |
| **Quelle** | [P8B.17](../concept/P8B-MAGICKS-Mail.md#p8b17--verzögerte-oder-fehlgeschlagene-einrichtung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-18-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-18-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Mehrere Postfächer lassen sich innerhalb der Anbietergrenzen in einem Auftrag über das Portal oder mit MIA bestellen. Der Hauptbenutzer bestätigt einmal die Gesamtkosten einschließlich der möglichen Preisfolge bei Teilerfolg. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.18) |
| **Geltungsbereich** | Sammelbestellung und getrennte Freischaltung |
| **Grund** | Ein einzelnes verzögertes Postfach soll die übrigen Beschäftigten nicht am Arbeiten hindern. |
| **Konsequenz** | Je Postfach die Speicherstufe wählen und einen eigenen Einrichtungslink bereitstellen. Jede Position unabhängig nach P8B.16 freischalten und abrechnen. Pro Unternehmensdomain gilt der Grundpreis genau einmal für das erste erfolgreich bereitgestellte Postfach. Bei bereits aktiven Postfächern derselben Domain fällt er kein zweites Mal an. Prüffall **PF-P8B-18** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Positionen gleichzeitig berechnen, auf die letzte Aktivierung warten oder die Eingabereihenfolge als Preisrang festschreiben. |
| **Abgrenzungen** | Der Aufpreis für die gewählte Speicherstufe bleibt beim jeweiligen Postfach. Bei Teilerfolg zeigt das Portal, welche Positionen noch offen sind. Beim Wegfall des ersten Postfachs gilt P2.12. |
| **Offene Details** | P9 und P11–P11C prüfen parallele Aktivierungen, zeitgleiche Erstfreischaltungen, mehrere Bestellungen, abweichende Reihenfolgen und den einmaligen Grundpreis bei Neuzuordnung. |
| **Quelle** | [P8B.18](../concept/P8B-MAGICKS-Mail.md#p8b18--sammelbestellung-und-getrennte-freischaltung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-19-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-19-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Postfach- und Aliasadressen vor einer kostenpflichtigen Bestellung und erneut unmittelbar vor der Einrichtung prüfen. Auch parallele Aufträge und Dopplungen innerhalb einer Sammelbestellung berücksichtigen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.19) |
| **Geltungsbereich** | Doppelte und bereits belegte Adressen |
| **Grund** | Eine bereits zugeordnete Adresse darf weder überschrieben noch doppelt berechnet werden. |
| **Konsequenz** | Mit dem Anbieterbestand abgleichen und den vorhandenen Schutz gegen Doppelbuchungen nutzen. Je nach Ergebnis Korrektur, bestehenden Eintrag, laufenden Status, Umwandlung oder Widerruf anbieten. Keine Änderung allein durch die Prüfung auslösen. Prüffall **PF-P8B-19** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur das Eingabeformular prüfen oder bei einem Treffer automatisch den bestehenden Eintrag ersetzen. |
| **Abgrenzungen** | Nur befugte Personen sehen den eigenen Bestand. Bei fremder Zuordnung keine Angaben zu Unternehmen, Eigentümern, Ziel oder Existenz fremder Postfächer offenlegen. Bei unklarem Anbieterstatus greift P8B.17. |
| **Offene Details** | Adressregeln des Dienstes, konkurrierende Portal- und MIA-Aufträge, Wiederholungen und die Abgrenzung der Kundenbestände in P9 und P10 prüfen. |
| **Quelle** | [P8B.19](../concept/P8B-MAGICKS-Mail.md#p8b19--doppelte-und-bereits-belegte-adressen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-20-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-20-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Innerhalb desselben Unternehmens darf nur der Hauptbenutzer nach erneuter starker Identitätsbestätigung eine frühere Adresse als neues Postfach oder als kostenlosen Alias vergeben. Die technische Freigabe der Adresse muss bestätigt sein. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.20) |
| **Geltungsbereich** | Frühere Adressen erneut nutzen |
| **Grund** | Ein Unternehmen braucht Funktionsadressen erneut. An diese können weiterhin Nachrichten für frühere Empfänger und Rücksetzungen externer Kundenkonten gelangen. |
| **Konsequenz** | MIA weist vorher auf frühere Adressnutzung sowie die Prüfung von Kundenkontakten und externen Konten hin. Neuvergabe ohne alte Nachrichten, Passwörter, Zugriffsrechte oder Weiterleitungsregeln. Frühere Sitzungen und Einrichtungslinks bleiben ungültig. Prüffall **PF-P8B-20** ist **GEPLANT**. |
| **Relevante Alternativen** | Alte Zugänge oder Daten zurückholen oder unabhängig vom Einzelfall eine mehrmonatige Sperre vorschreiben. |
| **Abgrenzungen** | Die erneute Vergabe verleiht keinen Zugriff auf alte Inhalte. Technische oder rechtlich erforderliche Sperrfristen bleiben vorbehalten. Keine pauschale mehrmonatige Sperrfrist beschlossen. Die Wahl eines kostenpflichtigen Postfachs erfordert die Kostenfreigabe. |
| **Offene Details** | P12 prüft Aufbewahrung, Zugriffsgrenzen und notwendige Fristen. Die Trennung vom Altbestand und die wirkliche Freigabe der Adresse beim Dienst nachweisen. |
| **Quelle** | [P8B.20](../concept/P8B-MAGICKS-Mail.md#p8b20--frühere-adressen-erneut-nutzen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-21-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-21-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die Umbenennung innerhalb derselben Domain ist kostenlos. Nur der Hauptbenutzer kann sie nach erneuter starker Identitätsbestätigung veranlassen. Sie gilt für dieselbe Person oder denselben betrieblichen Zweck. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.21) |
| **Geltungsbereich** | Ein Postfach innerhalb der Domain umbenennen |
| **Grund** | Bei einer Namensänderung soll das bereits genutzte Postfach vollständig erhalten bleiben. |
| **Konsequenz** | Neue Adresse und Abhängigkeiten prüfen. Nachrichten, Ordner, weitere Inhalte, Speicherpaket und Monatspreis erhalten. Die bisherige Adresse auf Wunsch als kostenlosen Alias behalten oder erst nach erfolgreicher Umstellung und ausdrücklicher Bestätigung freigeben. MIA unterstützt bei der Anpassung der Mailprogramme. Prüffall **PF-P8B-21** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein zweites kostenpflichtiges Postfach anlegen oder die bisherige Adresse ungefragt freigeben. |
| **Abgrenzungen** | Den Alias als Option empfehlen. Der Vorgang darf keinen Wechsel der zugriffsberechtigten Person verschleiern. Eine Weitergabe des Postfachinhalts an Nachfolger ist ausgeschlossen. |
| **Offene Details** | Verlustfreie Umbenennung, Erhalt von Zuordnungen und Preis, Wirkung auf Anmeldung und Geräte sowie sicheres Verhalten bei Abbruch vor Einführung nachweisen. |
| **Quelle** | [P8B.21](../concept/P8B-MAGICKS-Mail.md#p8b21--ein-postfach-innerhalb-der-domain-umbenennen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-22-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-22-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MAGICKS bietet keine Funktion zum Mitarbeiterwechsel im Postfach und keine gesonderte Mitarbeiterverwaltung für Mail an. Das Kundenunternehmen organisiert personelle Änderungen und die rechtzeitige Anpassung von Zugangsdaten selbst. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.22) |
| **Geltungsbereich** | Kein eigener Mitarbeiterwechsel für Postfächer |
| **Grund** | Der zusätzliche Übergabeablauf liegt außerhalb des vereinbarten Leistungsumfangs. |
| **Konsequenz** | Reguläre Einzelvorgänge für berechtigte Nutzer bleiben verfügbar. MAGICKS führt keine automatische Übergabe an Nachfolger durch und überträgt keine Geschäftskorrespondenz für das Unternehmen. Prüffall **PF-P8B-22** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein geführter Personalwechsel mit Sammelsperre, Bereinigung, neuer Einladung und optionaler Übernahme alter Korrespondenz. |
| **Abgrenzungen** | ERSETZT den Vorschlag einer eigenen Wechselfunktion vollständig. Kein späterer Workstream dafür. Die Website-Benutzerverwaltung nach P8.103 und der Hauptbenutzerwechsel nach P8.124 bleiben eigenständig. Die Produktabgrenzung ist keine Aussage über gesetzliche Pflichten. |
| **Offene Details** | In P10 die Trennung von regulären Postfachaktionen und Website-Benutzern überprüfen. Keine offene Produktaufgabe zur Mitarbeiterübergabe anlegen. |
| **Quelle** | [P8B.22](../concept/P8B-MAGICKS-Mail.md#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-23-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-23-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für reguläre Passwortänderungen und sichere Rücksetzungen die unterstützten Funktionen und Schnittstellen des Postfachanbieters nutzen. Beide Wege müssen ohne eigenen MAGICKS-Webmail-Zugang funktionieren. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.23) |
| **Geltungsbereich** | Passwort ändern und zurücksetzen |
| **Grund** | Der Postfachinhaber benötigt einen einfachen Zugang auch ohne bezahlten Website-Platz. |
| **Konsequenz** | MIA gibt ausschließlich Anleitungen. MAGICKS, MIA und Master Admin sehen keine Passwörter. Den geschützten Einrichtungsweg und den eigenen Workstream für Authentifizierung und Kontosicherheit berücksichtigen. Prüffall **PF-P8B-23** ist **GEPLANT**. |
| **Relevante Alternativen** | Zusätzliche eigene Passwortverwaltung für Kundenpostfächer, Klartextübermittlung oder ein Webmail-Zwang. |
| **Abgrenzungen** | Keine automatische Mitarbeiterübergabe. Die Notfallkontaktadresse allein gewährt keine Berechtigung zur Übernahme oder Rücksetzung. Die Erstübergabe ist in P8B.15 geregelt. |
| **Offene Details** | Mit dem Sicherheitsworkstream die tatsächlichen Anbieterwege, die erforderlichen Identitätsnachweise, die Folgen für angemeldete Geräte und eine Wiederherstellung ohne eigenes Webmail prüfen. |
| **Quelle** | [P8B.23](../concept/P8B-MAGICKS-Mail.md#p8b23--passwort-ändern-und-zurücksetzen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-24-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-24-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für alle Postfächer ist der Schutz des Anbieters gegen Spam, Phishing, Viren und schädliche Anhänge im Preis enthalten. Der Anbieter hält die Schutzmechanismen aktuell. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.24) |
| **Geltungsbereich** | Spam- und Virenschutz im Grundpreis |
| **Grund** | Die Kunden benötigen einen wirksamen Grundschutz ohne zusätzliche Buchung oder komplexe Einstellungen. |
| **Konsequenz** | Verdächtige unerwünschte Nachrichten möglichst im Spamordner zugänglich machen. Falsch eingestufte legitime Nachrichten sollen sich über die vorgesehenen Zugangswege wiederfinden und zurückholen lassen. MIA erklärt die Schritte. Bei Zustellproblemen unterstützt MAGICKS und zeigt bekannte Störungen im Master Admin, soweit der Anbieter sie meldet. Prüffall **PF-P8B-24** ist **GEPLANT**. |
| **Relevante Alternativen** | Kostenpflichtige Schutzstufe, eigene Filtertechnik oder komplexe Sicherheitseinstellungen im Kundenportal. |
| **Abgrenzungen** | Keine eigenen Scanner oder KI-Inhaltsanalysen durch MAGICKS. Keine Freigabe gefährlicher Anhänge versprechen. Die Bedienung muss ohne eigenes Webmail auskommen. |
| **Offene Details** | Vor Anbieterentscheidung Schutzumfang, Aktualisierungen, Umgang mit gefährlichen Anhängen, Spamordner, Fehlklassifikationen, Zustellhilfe und technische Meldungen nachweisen. |
| **Quelle** | [P8B.24](../concept/P8B-MAGICKS-Mail.md#p8b24--spam--und-virenschutz-im-grundpreis) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-25-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-25-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MAGICKS Mail dient der normalen geschäftlichen Korrespondenz. Anfragen, Angebote, Rechnungen, interne E-Mails und einzelne Terminbestätigungen sind vorgesehen. Newsletter, automatisierter Massenversand, Werbekampagnen, Spam und missbräuchlicher Versand sind ausgeschlossen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.25) |
| **Geltungsbereich** | Versandgrenzen und geschäftliche Nutzung |
| **Grund** | Ein Kampagnenversand kann den gewöhnlichen Geschäftsbetrieb und die Zustellbarkeit anderer Kunden gefährden. |
| **Konsequenz** | Maßgebliche Versandgrenzen vor Vertragsschluss verständlich zeigen. Bei Annäherung nach Möglichkeit warnen. Schutzmechanismen des Anbieters nutzen und bekannte relevante Einschränkungen, Sperren und Störungen im Master Admin zeigen. Prüffall **PF-P8B-25** ist **GEPLANT**. |
| **Relevante Alternativen** | Unbegrenzten Versand zusagen oder einen eigenen Dienst für Kampagnen und Überwachung betreiben. |
| **Abgrenzungen** | Keine eigene Inhaltsüberwachung und keine KI-Auswertung der Korrespondenz. Ein mögliches späteres Marketingmodul bleibt eine unverbindliche Idee ohne Auftrag oder Leistungszusage. |
| **Offene Details** | Konkrete Grenzen je Zeitraum, Empfänger und Postfach, Vorwarnmöglichkeiten, Sperrfolgen und Mitteilungen vor Verkauf mit dem Anbieter klären. |
| **Quelle** | [P8B.25](../concept/P8B-MAGICKS-Mail.md#p8b25--versandgrenzen-und-geschäftliche-nutzung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-26-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-26-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Sobald MAGICKS von einer Sperre oder einem möglichen unberechtigten Zugriff erfährt, den Hauptbenutzer sofort über die unabhängige Notfallkontaktadresse informieren. Im Kundenportal die betroffene Adresse, den bekannten Stand und die nächsten Schritte hervorheben. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.26) |
| **Geltungsbereich** | Gesperrte oder kompromittierte Postfächer |
| **Grund** | Über das betroffene Postfach selbst lässt sich der Verantwortliche möglicherweise nicht zuverlässig erreichen. |
| **Konsequenz** | Verdacht, bestätigten Vorfall und unbekannte Ursache unterscheiden. Passwortänderung, Prüfung angemeldeter Geräte und erforderliche Nachweise erklären. MAGICKS unterstützt die Klärung und Wiederfreigabe mit dem Anbieter. Den Verlauf im Master Admin beobachten und die bestehende Alarmierung nutzen. Prüffall **PF-P8B-26** ist **GEPLANT**. |
| **Relevante Alternativen** | Automatische Entsperrung nach Ablauf einer Frist oder pauschale Sperre aller Kundendienste. |
| **Abgrenzungen** | Bei Missbrauchsverdacht keine automatische Entsperrung. Übrige Postfächer und Website nach Möglichkeit unbeeinträchtigt lassen. Der künftige Grok-Bot erhält ausschließlich freigegebene Informationen und Befugnisse. |
| **Offene Details** | Meldungswege, Erkennungszeit, betroffene Dienste, Geräteprüfung, Verifikation und Bedingungen für eine bestätigte Freigabe mit dem Anbieter und dem Sicherheitsworkstream prüfen. |
| **Quelle** | [P8B.26](../concept/P8B-MAGICKS-Mail.md#p8b26--gesperrte-oder-kompromittierte-postfächer) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-27-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-27-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Je Unternehmen ist für MAGICKS Mail eine verifizierte, vom Maildienst unabhängige Notfallkontaktadresse Pflicht und kostenlos. Eine geeignete bereits verifizierte Registrierungsadresse genügt. Sonst bei der ersten Buchung eine externe Adresse angeben und verifizieren. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.27) |
| **Geltungsbereich** | Unabhängige Notfallkontaktadresse |
| **Grund** | Bei einer Störung, Sperre oder dem Verlust der Kundendomain muss das Unternehmen weiterhin erreichbar sein. |
| **Konsequenz** | Die Adresse für Sperren, unberechtigte Zugriffe oder entsprechenden Verdacht, kritischen Speicherstand, Mailausfälle, drohenden Domainverlust und sicherheitsrelevante Kontoänderungen nutzen. Nur der Hauptbenutzer darf sie nach erneuter starker Bestätigung ändern. Die neue Adresse verifizieren. Prüffall **PF-P8B-27** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine weitere Adresse pro Postfach verlangen oder die Erreichbarkeit allein dem gebuchten Dienst überlassen. |
| **Abgrenzungen** | Die Pflicht ergänzt P8B.3 und ersetzt die bisherige Freiwilligkeit für kritische Warnungen. Die Adresse dient nur der Benachrichtigung. Sie gibt weder Einsicht noch Verwaltungsrechte und reicht allein weder zur Rücksetzung noch zur Kontoübernahme. |
| **Offene Details** | P8B, P10 und P12 klären Unabhängigkeit, Verifikation, Unzustellbarkeit, Wechsel, Datenschutz und Zuständigkeit bei mehreren Websites mit verschiedenen Hauptbenutzern. |
| **Quelle** | [P8B.27](../concept/P8B-MAGICKS-Mail.md#p8b27--unabhängige-notfallkontaktadresse) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-28-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-28-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Das bestehende Monitoring für MAGICKS Mail mitnutzen. Ausfälle der Verwaltungsschnittstelle (API), des Versands und des Empfangs sowie einen vollständigen Ausfall getrennt behandeln. Den tatsächlichen Umfang im Kundenportal und im Master Admin anzeigen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.28) |
| **Geltungsbereich** | Ausfall des Mailanbieters |
| **Grund** | Eine gestörte API beim Einrichten neuer Postfächer sagt nichts über die Zustellung an bestehende Adressen aus. |
| **Konsequenz** | Offene Aufträge sichern und nach Abgleich des Anbieterstands ohne doppelte Ausführung fortsetzen. Bei Versandproblemen Betroffene informieren, bei Empfangsausfall kritisch warnen. Bei Totalausfall sofort intern alarmieren und nach Bestätigung betroffene Kunden informieren. Unabhängige Plattformmail an die Notfallkontaktadresse nutzen. Erst nach erfolgreicher Prüfung automatisch entwarnen. Prüffall **PF-P8B-28** ist **GEPLANT**. |
| **Relevante Alternativen** | Zweiten Postfachanbieter im Parallelbetrieb vorhalten oder jede fehlende API-Antwort als vollständigen Ausfall melden. |
| **Abgrenzungen** | Die Website bleibt technisch unabhängig. Keine Garantie für Annahme oder Nachlieferung einzelner Nachrichten. Website-Fristen nicht pauschal auf Mail übertragen. Der künftige Grok-Bot sieht nur freigegebene Betriebsdaten. |
| **Offene Details** | Verfügbarkeit, Redundanz, Sicherung, Support, Erkennung je Teilfunktion, unabhängigen Meldeweg, Auftragsabgleich und belastbare Entwarnung vor Betrieb verifizieren. |
| **Quelle** | [P8B.28](../concept/P8B-MAGICKS-Mail.md#p8b28--ausfall-des-mailanbieters) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-29-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-29-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Postfachanbieter muss technische Sicherung und Wiederherstellung bei Serverfehlern und Datenverlust gewährleisten. Die gezielte Wiederherstellung einzelner Nachrichten oder Postfächer auf Kundenwunsch ist keine Pflicht für die Anbieterauswahl. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.29) |
| **Geltungsbereich** | Datensicherung und Wiederherstellung von E-Mails |
| **Grund** | Die Absicherung des Betriebs und das Zurückholen einer versehentlich gelöschten Nachricht sind unterschiedliche Leistungen. |
| **Konsequenz** | Zunächst auf den Papierkorb des Mailprogramms und die tatsächlichen Anbieterfunktionen verweisen. Möglichkeiten, Fristen, Grenzen und Kosten transparent erklären. Eine individuelle Wiederherstellung nur anbieten, wenn sie beim gewählten Dienst tatsächlich verfügbar ist. Den Export nach P8B.9 separat erhalten. Prüffall **PF-P8B-29** ist **GEPLANT**. |
| **Relevante Alternativen** | Alle Inhalte bei MAGICKS kopieren oder die Wiederherstellung beliebiger Einzelmails garantieren. |
| **Abgrenzungen** | Keine eigenen Mailkopien auf VPS oder Objektspeicher und keine eigene Wiederherstellungssoftware. Eine erweiterte kostenpflichtige Sicherung bleibt bei Anbieterunterstützung eine spätere Option. Archivierungsfragen getrennt in P12 prüfen. |
| **Offene Details** | Vor Auswahl Umfang, Sicherungsintervalle, Aufbewahrung, Wiederanlauf, Löschung und Nachweise für Datenverlust prüfen. Optionale Einzelwiederherstellung getrennt erfassen. |
| **Quelle** | [P8B.29](../concept/P8B-MAGICKS-Mail.md#p8b29--datensicherung-und-wiederherstellung-von-e-mails) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-30-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-30-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Unter Masterdaten → E-Mail-Gateway analog zum Domain-Gateway fünf Bereiche vorsehen. Diese heißen Übersicht, Anbieter, Postfachverwaltung, Preise & Kosten sowie Einstellungen. Betriebszustände und Wirtschaftlichkeit von MAGICKS Mail gemeinsam sichtbar machen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.30) |
| **Geltungsbereich** | E-Mail-Gateway im Master Admin |
| **Grund** | Der Owner muss Belegung, Störungen und tatsächlichen wirtschaftlichen Beitrag des Mailangebots ohne Einsicht in Geschäftskorrespondenz beurteilen können. |
| **Konsequenz** | Aktive und gekündigte Postfächer, Kunden, Aliasse, Speicherentwicklung, monatliche Umsätze mit separat sichtbaren Erweiterungen, tatsächliche Einkaufskosten und Deckungsbeitrag insgesamt und je Kunde auswerten. Zentrale Kostenerfassung nach P7A.11.1 und P7.9 verwenden. Gemeinsame Kosten nur einmal berücksichtigen. Schätzwerte und fehlende Werte kenntlich machen. Prüffall **PF-P8B-30** ist **GEPLANT**. |
| **Relevante Alternativen** | Ein separates Kostenbuch, ein zweites Abrechnungssystem oder ein allgemeiner Zugang zu Kundenpostfächern im Master Admin. |
| **Abgrenzungen** | Nur erforderliche technische und wirtschaftliche Daten. Kein regulärer Zugriff auf Passwörter, Nachrichten, Anhänge oder Korrespondenz. Der künftige Grok-Bot darf mit freigegebenen Ist-Daten auf Kostenanstiege, Margenrückgang, auffällige Ausfälle und Optimierungsmöglichkeiten hinweisen. Keine erweiterten Rechte. |
| **Offene Details** | P9 und P10 prüfen Datenquellen, Aktualität, Zugriffsgrenzen und Darstellung. P11–P11C und P13 gleichen Erlöse, Einkauf, Kostenverteilung und Deckungsbeitrag mit der zentralen Rechnung ab. |
| **Quelle** | [P8B.30](../concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-31-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-31-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei der Erstbuchung übernimmt der Hauptbenutzer der betreffenden Website automatisch die Verwaltung des Mailvertrags. Dieser bleibt dem Unternehmen und der jeweiligen Domain zugeordnet. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.31) |
| **Geltungsbereich** | Zuständigkeit für den eigenständigen Mailvertrag |
| **Grund** | Eine Website kann entfallen, obwohl das Unternehmen seine Geschäftsadressen weiter nutzt. |
| **Konsequenz** | Bei fortbestehendem Mailvertrag behält die zuständige Person den kostenlosen eingeschränkten Portalzugang nach P8B.10. Sie kann Postfächer und Speicher verwalten, Rechnungen einsehen und MIA nutzen. Andere Hauptbenutzer desselben Unternehmens erhalten dadurch keine Rechte am Mailvertrag. Prüffall **PF-P8B-31** ist **GEPLANT**. |
| **Relevante Alternativen** | Mit der Website den Mailzugang beenden oder allen Hauptbenutzern des Unternehmens automatisch Zugriff geben. |
| **Abgrenzungen** | Ein Wechsel für den Mailvertrag erfordert einen ausdrücklichen Auftrag mit den Schutzmaßnahmen aus P8.124, einschließlich starker Bestätigung, Annahme durch den Nachfolger und 24 Stunden widerrufbarer Wartezeit. Keine neue Kundenrolle, kein automatischer Wechsel mit der Website und kein Zugriff auf fremde Korrespondenz. |
| **Offene Details** | P9 und P10 prüfen getrennte Verträge, Zugriff nach Website-Ende, Vertretung bei verlorenem Zugang und den Entzug bisheriger Rechte beim Wechsel. Den Sicherheitsworkstream einbeziehen. |
| **Quelle** | [P8B.31](../concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-32-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-32-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Fehlt nach der Website-Kündigung die Entscheidung über die Domain, erinnert MAGICKS nach P8.18 und warnt zusätzlich über den unabhängigen Notfallkontakt. Erst bei bestätigtem Domainverlust setzt die Berechnung der betroffenen Postfächer und ihrer Speichererweiterungen aus. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.32) |
| **Geltungsbereich** | Offene Domainwahl und bestätigter Domainverlust |
| **Grund** | Eine ausstehende Entscheidung, eine deaktivierte Verlängerung und der tatsächliche Verlust einer Domain haben unterschiedliche Folgen. |
| **Konsequenz** | MIA zeigt betroffene Adressen, Fristen und die Wahl zwischen Weiterführung, Transfer und bewusstem Auslaufen. Den drohenden Verlust im Master Admin und später dem Grok-Bot im freigegebenen Umfang anzeigen. Keine neue kostenpflichtige Domainverlängerung ohne ausdrückliche Zustimmung. Ab bestätigtem Verlust die E-Mails nach P8B.33 sichern. Prüffall **PF-P8B-32** ist **GEPLANT**. |
| **Relevante Alternativen** | Schon bei ausbleibender Antwort abrechnungsfrei stellen, eine neue kostenpflichtige Verlängerung auslösen oder bei belegtem Verlust weiterberechnen. |
| **Abgrenzungen** | Bezahlte Laufzeiten, bestehende unabhängige Verträge und die Überbrückung nach P8.115 bleiben gewahrt. Eine kurzzeitige DNS-Störung oder ein Transfer mit gesichertem Mailbetrieb lösen keine Rettungsfrist aus. |
| **Offene Details** | P8B und P9 benötigen einen belastbaren Nachweis für Verlust und Zeitpunkt je Domain. P11–P11C klären bereits abgerechnete Beträge, Zeitanteile und Korrekturen. P13 prüft die tatsächlichen Folgekosten. |
| **Quelle** | [P8B.32](../concept/P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-33-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-33-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei bestätigtem Domainverlust beginnt für die betroffenen Postfächer eine kostenlose Rettungsfrist von 30 Tagen. Vorhandene Nachrichten bleiben in dieser Zeit geschützt beim Mailanbieter. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.33) |
| **Geltungsbereich** | 30 Tage Rettungsfrist bei Domainverlust |
| **Grund** | Das Unternehmen braucht Zeit für den Export oder die Rückgewinnung der Domain, ohne dass unbefristet Kosten für die Aufbewahrung entstehen. |
| **Konsequenz** | Keine Postfach- oder Speichergebühren während der Rettung. Berechtigten den geschützten Export ermöglichen. Bei Rückgewinnung die Wiederaktivierung anbieten. MIA begleitet den Vorgang. Sieben Tage und 24 Stunden vor Fristablauf erinnern. Danach enden die betroffenen Mailverträge ohne erfolgreiche Fortführung. Für die Löschung gelten P8B.36 und P12. Prüffall **PF-P8B-33** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortige Löschung oder dauerhafte kostenlose Archivierung auf eigener Infrastruktur. |
| **Abgrenzungen** | Ein neuer Domaininhaber erhält niemals Zugriff auf frühere Postfächer oder deren Inhalte. Die Kontrolle der Domain allein berechtigt weder zum Export noch zur Übernahme. Die Rettungsfrist ist keine Zusage laufender Zustellung. |
| **Offene Details** | Vor Anbieterentscheidung geschützte Aufbewahrung trotz Domainverlust, Nachweis früherer Berechtigungen, Export und Abgrenzung zu neuen Inhabern prüfen. P12 regelt die Löschung, P13 die Einkaufskosten. |
| **Quelle** | [P8B.33](../concept/P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-34-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-34-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Rückgewinnung innerhalb der Rettungsfrist prüft MAGICKS erneut Domainberechtigung und technische Konfiguration. Der zuständige Hauptbenutzer bestätigt die Wiederaktivierung mit einer starken Identitätsprüfung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.34) |
| **Geltungsbereich** | Wiederaktivierung nach Rückgewinnung der Domain |
| **Grund** | Die Rückkehr einer Domain allein belegt weder die Berechtigung am Altbestand noch die Nutzbarkeit des Maildienstes. |
| **Konsequenz** | Nach Freigabe frühere Postfächer, Aliasse, Ordner, Nachrichten und Speicherpakete im technisch möglichen Umfang automatisiert wieder bereitstellen. MIA begleitet den Kunden. Pro Postfach erst ab tatsächlicher Nutzbarkeit wieder abrechnen. Keine Einrichtungs- oder Reaktivierungsgebühr und keine Nachberechnung der Ausfallzeit. Prüffall **PF-P8B-34** ist **GEPLANT**. |
| **Relevante Alternativen** | Abrechnung bereits ab Rückgewinnung oder automatische Rückgabe aller Inhalte allein anhand der Domain. |
| **Abgrenzungen** | Keine Garantie für Nachrichten, die während des Ausfalls nicht zugestellt wurden. Zugriffsrechte auf frühere Inhalte gesondert beachten. Rechtzeitige offene Aufträge sind nach P8B.36 geschützt. |
| **Offene Details** | Unterstützte Wiederherstellung je Anbieter, Teilerfolg, eindeutige Nutzerzuordnung, Prüfung von Versand und Empfang und korrekte Wiederaufnahme der Abrechnung in P9 und P11–P11C belegen. |
| **Quelle** | [P8B.34](../concept/P8B-MAGICKS-Mail.md#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-35-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-35-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Berechtigte können ihr eigenes Postfach vollständig und kostenlos einschließlich Ordnerstruktur und Anhängen exportieren. Die Exportmöglichkeit ist eine Anforderung an die Anbieterauswahl. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.35) |
| **Geltungsbereich** | Geschützter Export des eigenen Postfachs |
| **Grund** | Ein Kunde soll seine Geschäftsdaten eigenständig sichern können, auch wenn ein Vertrag ausläuft. |
| **Konsequenz** | Die Funktionen des Anbieters oder des Mailprogramms nutzen. Möglichst gängige Formate wie MBOX oder EML vorsehen. MIA erklärt die Schritte passend zum Programm. Während der Rettungsfrist vor dem Export Identität und bisherige Berechtigung erneut prüfen. Prüffall **PF-P8B-35** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigene Exportsoftware, dauerhafte Exportablage bei MAGICKS oder pauschaler Zugriff der Unternehmensverwaltung. |
| **Abgrenzungen** | Die Verwaltung eines Mailvertrags berechtigt nicht automatisch zum Export fremder Postfächer. Keine eigene Exportsoftware und keine dauerhafte Speicherung der exportierten Nachrichten bei MAGICKS. Keine Übergabe von Korrespondenz an Nachfolger. |
| **Offene Details** | Vollständigkeit einschließlich Unterordnern und Anhängen sowie einen autorisierten Weg auch bei gesperrtem Normalzugang oder verlorener Domain nachweisen. Unterstützte Formate und Abläufe mit dem Anbieter prüfen. |
| **Quelle** | [P8B.35](../concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-36-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-36-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein rechtzeitig und berechtigt beantragter Export oder eine Wiederherstellung schützt die betroffenen Daten bis zum Abschluss des Vorgangs vor automatischer Löschung. Die Rettungsfrist verlängert sich nur für diesen Vorgang. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.36) |
| **Geltungsbereich** | Laufende Rettungsaufträge vor Löschung schützen |
| **Grund** | Die Bearbeitungsdauer bei MAGICKS oder dem Anbieter darf einen rechtzeitig gestellten Auftrag nicht vereiteln. |
| **Konsequenz** | Die bestehende Auftragsüberwachung nutzen. Verzögerungen durch MAGICKS oder den Anbieter verursachen während der Bearbeitung keine zusätzlichen Gebühren. Fehlgeschlagene oder ungewöhnlich lange Aufträge im Master Admin und später für den Grok-Bot im zulässigen Umfang sichtbar machen. Prüffall **PF-P8B-36** ist **GEPLANT**. |
| **Relevante Alternativen** | Starre Löschung am Stichtag oder Neustart der vollen Rettungsfrist mit jedem Antrag. |
| **Abgrenzungen** | Wiederholte Anträge schaffen keine unbegrenzte kostenlose Aufbewahrung. Ein laufender Auftrag begründet weder einen allgemeinen Gratisbetrieb noch eine pauschale Verlängerung von Zugriffs- und Buchungsrechten. Rechnungsbeginn bei Wiederaktivierung nach P8B.34. |
| **Offene Details** | P9 und P12 klären den belegten Antragseingang, die Sicherung bei paralleler Löschung, Abbruch, Fehlschlag, Wiederholung, Abschluss und Freigabe der Daten zur Löschung. Anbieterunterstützung nachweisen. |
| **Quelle** | [P8B.36](../concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-37-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-37-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nach dem bezahlten Vertragsende eines regulär gekündigten Postfachs gilt ebenfalls eine kostenlose Rettungsfrist von 30 Tagen. Versand und Empfang des gekündigten Postfachs enden mit der bezahlten Laufzeit. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.37) |
| **Geltungsbereich** | 30 Tage Rettungsfrist bei regulärer Kündigung |
| **Grund** | Bei einer freiwilligen Kündigung sollen die Kunden denselben Zeitraum zur Sicherung ihrer Daten erhalten wie bei einem Domainverlust. |
| **Konsequenz** | Geschützte Aufbewahrung beim Anbieter, kostenloser Export für Berechtigte und Möglichkeit einer kostenpflichtigen Reaktivierung nach ausdrücklicher Bestätigung. Sieben Tage und 24 Stunden vor der vorgesehenen endgültigen Löschung erinnern. Laufende Aufträge nach P8B.36 schützen. Anschließend gilt die Löschregelung aus P12. Prüffall **PF-P8B-37** ist **GEPLANT**. |
| **Relevante Alternativen** | Sofortige Löschung beim Vertragsende oder Weiterberechnung des Postfachs während der Aufbewahrung. |
| **Abgrenzungen** | Die Kündigungserinnerungen aus P8B.9 betreffen das Vertragsende. Die Löschhinweise betreffen das Ende der Datenaufbewahrung. Kein doppeltes Rettungsfenster allein durch mehrere Meldungen. Die gesonderte Aliasumwandlung nach P8B.8 behält ihren vorgesehenen Zustellweg. |
| **Offene Details** | P12 klärt überlappende Fristen, Löschzeitpunkt und Erinnerungen bei laufenden Aufträgen. Verfügbarkeit ohne regulären Betrieb und reale Anbieterkosten in P13 prüfen. |
| **Quelle** | [P8B.37](../concept/P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-38-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-38-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer kann nach erneuter starker Identitätsbestätigung die bisherige Adresse für die berechtigte Reaktivierung, ein leeres neues Postfach oder einen kostenlosen Alias eines vorhandenen Postfachs verwenden. MIA erklärt die Unterschiede und empfiehlt die günstigste passende Lösung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.38) |
| **Geltungsbereich** | Eine Adresse während der Rettungsfrist wiederverwenden |
| **Grund** | Die gleiche Adresse kann erneut benötigt werden, während eine andere Person noch zum Export früherer Nachrichten berechtigt ist. |
| **Konsequenz** | Vor Reaktivierung Rechte an den Inhalten prüfen. Bei Neuvergabe die Freigabe der Adresse nachweisen und alte und neue Daten strikt trennen. Frühere Passwörter, Zugriffsrechte, Sitzungen, Links und Weiterleitungsregeln nicht übernehmen. Alte Exportrechte und die ursprüngliche Rettungsfrist bleiben bei Neuvergabe bestehen. Prüffall **PF-P8B-38** ist **GEPLANT**. |
| **Relevante Alternativen** | Adresse pauschal 30 Tage blockieren oder das alte Postfach ungeprüft an die neue Person übergeben. |
| **Abgrenzungen** | Kann der Anbieter die sichere Trennung nicht gewährleisten, ist die Neuvergabe erst nach sicherer Freigabe möglich. Eine bestehende Neuzuordnung weder überschreiben noch mit alten Nachrichten vermischen. Die Kostenbestätigung für kostenpflichtige Vorgänge und P8B.22 bleiben verbindlich. |
| **Offene Details** | Technische Trennung von Adresse, bisherigem Datenbestand und neuer Zustellung, gleichzeitige Aufträge sowie spätere Löschung ausschließlich des Altbestands beim Anbieter prüfen. |
| **Quelle** | [P8B.38](../concept/P8B-MAGICKS-Mail.md#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-39-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-39-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nach Ende des letzten Postfachs bleibt dem Unternehmen während der 30-tägigen Rettungsfrist der kostenlose eingeschränkte Portalzugang samt Mail-Bestandskundenstatus erhalten. Es kann in diesem Zeitraum Postfächer reaktivieren oder neu buchen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.39) |
| **Geltungsbereich** | Letztes Postfach und Rückkehr als Mailkunde |
| **Grund** | Der Kunde braucht eine Möglichkeit zur Rückkehr, auch wenn er bereits keine Website mehr mietet. |
| **Konsequenz** | Nach Fristende ohne weiteren Mailvertrag endet der Mail-Bestandskundenstatus. Ohne aktive Website und ohne Mailvertrag ist zum Marktstart eine neue Mailbuchung erst wieder mit einer Website möglich. Die Einschränkung entfällt bei zentraler Freigabe des eigenständigen Mailvertriebs nach P8B.11. Prüffall **PF-P8B-39** ist **GEPLANT**. |
| **Relevante Alternativen** | Mit der letzten Kündigung sofort den Portalzugang sperren oder jeden früheren Kunden dauerhaft zum Einzelkauf zulassen. |
| **Abgrenzungen** | Eigenständige Domainverträge bleiben unberührt. Rechnungen und Vertragsunterlagen bleiben im Rahmen der späteren Aufbewahrungsregeln zugänglich. Rechtzeitig laufende Aufträge nach P8B.36 abschließen. Der bloße Schutz eines Exports verlängert keine allgemeine Buchungsberechtigung. |
| **Offene Details** | P9 und P10 prüfen Status bei mehreren Verträgen und gleichzeitig eintreffenden Buchungen, insbesondere am Fristende. P11–P12 klären den Zugang zu Vertragsunterlagen und Rechnungen nach Vertragsende. |
| **Quelle** | [P8B.39](../concept/P8B-MAGICKS-Mail.md#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-40-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-40-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei bestätigter dauerhafter Unzustellbarkeit die unabhängige Notfallkontaktadresse als ungültig markieren. Bei vorübergehenden Zustellproblemen zunächst erneut versuchen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.40) |
| **Geltungsbereich** | Nicht erreichbarer Notfallkontakt |
| **Grund** | Der Hauptbenutzer soll einen ausgefallenen Warnweg erkennen und korrigieren können, ohne dass seine funktionierenden Postfächer ausfallen. |
| **Konsequenz** | Die Zustellmeldungen der Plattform-E-Mails verwenden. Den Zustand im Portal deutlich und im Master Admin sichtbar machen. MIA fordert den zuständigen Hauptbenutzer zur Aktualisierung auf. Die Ersatzadresse verifizieren. Bei einem gleichzeitig kritischen Ereignis intern eskalieren. Prüffall **PF-P8B-40** ist **GEPLANT**. |
| **Relevante Alternativen** | Regelmäßige Testmails, eine zweite Pflichtadresse, kostenpflichtige Ersatz-SMS an Kunden oder vorsorgliche Sperrung der Postfächer. |
| **Abgrenzungen** | Kein regelmäßiger Testversand, keine zweite Pflichtadresse und keine kostenpflichtigen Kunden-SMS als Ersatz. Funktionierende Postfächer bleiben aktiv. Die eigenständige Alarmierung des Owners aus P8 bleibt bestehen. |
| **Offene Details** | Anbieter der Plattformmails auf auswertbare Rückmeldungen prüfen. Vorübergehende Ablehnung, dauerhaft ungültige Adresse, abgewiesene Einzelmail und verspätete Rückmeldung zur früheren Adresse sicher unterscheiden. |
| **Quelle** | [P8B.40](../concept/P8B-MAGICKS-Mail.md#p8b40--nicht-erreichbarer-notfallkontakt) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-41-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-41-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Pro Unternehmen genügt eine unabhängige Notfallkontaktadresse. Bei einer Störung wird der zuständige Hauptbenutzer informiert. Bei kritischen Ereignissen erhält zusätzlich der gemeinsame Notfallkontakt eine Warnung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.41) |
| **Geltungsbereich** | Gemeinsame Warnungen für mehrere Websites |
| **Grund** | Bei einer gemeinsamen Ursache braucht das Unternehmen einen Überblick. Die Hauptbenutzer der einzelnen Websites benötigen nur die jeweils für sie bestimmten Informationen. |
| **Konsequenz** | Meldungen zu derselben Störung für mehrere Websites eines Unternehmens zusammenfassen. Die Ansicht je Empfänger auf dessen Zuständigkeit begrenzen. Auch nach Ende einer Website die Zuständigkeit des fortlaufenden Mailvertrags beachten. Prüffall **PF-P8B-41** ist **GEPLANT**. |
| **Relevante Alternativen** | Einzelne Kopien jeder Warnung für das gesamte Unternehmen oder ein eigener Pflichtkontakt je Website. |
| **Abgrenzungen** | Eine Zusammenfassung darf eine sofort erforderliche Warnung nicht verzögern. Keine Postfachinhalte, Passwörter oder Zugangsdaten übermitteln. Keine Einsicht in fremde Zuständigkeiten und keine neue Rollenverwaltung. Besondere Warnpflichten aus P8B.26 bis P8B.28 bleiben bestehen. |
| **Offene Details** | P9 und P10 prüfen die Abgrenzung von Unternehmen, Zuständigkeiten, mehreren betroffenen Websites, überlappenden Empfängern und Entwarnungen bei nur teilweiser Wiederherstellung. |
| **Quelle** | [P8B.41](../concept/P8B-MAGICKS-Mail.md#p8b41--gemeinsame-warnungen-für-mehrere-websites) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-42-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-42-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer, der erstmals MAGICKS Mail für das Unternehmen bucht, übernimmt automatisch die Zuständigkeit für die gemeinsame Notfallkontaktadresse. Diese einzelne Aufgabe lässt sich geschützt an einen anderen Hauptbenutzer desselben Unternehmens übertragen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.42) |
| **Geltungsbereich** | Zuständigkeit für den gemeinsamen Notfallkontakt |
| **Grund** | Unterschiedliche Hauptbenutzer sollen wissen, wer die einzige gemeinsame Warnadresse ändern darf. |
| **Konsequenz** | Jede Änderung mit erneuter starker Identitätsbestätigung absichern und protokollieren. Die neue Adresse verifizieren. Über eine Änderung die bisherige Adresse und alle betroffenen Hauptbenutzer informieren. Bei verlorenem Zugang gilt der Workstream für Authentifizierung und Kontosicherheit. Prüffall **PF-P8B-42** ist **GEPLANT**. |
| **Relevante Alternativen** | Allen Hauptbenutzern ein gleichzeitiges Änderungsrecht geben oder eine neue Kundenrolle einführen. |
| **Abgrenzungen** | Die Zuständigkeit verleiht keine zusätzlichen Rechte an Websites, Verträgen oder Postfachinhalten. Ein Wechsel des Verwalters eines einzelnen Mailvertrags ist keine automatische Übertragung dieser unternehmensweiten Aufgabe. Der Empfang einer Warnung selbst verleiht keine Rechte. |
| **Offene Details** | Übergabe, Ausscheiden der zuständigen Person, verlorener Zugriff, nicht erreichbare Altadresse, Meldungsnachweis und Gültigkeit während eines Wechsels mit dem Sicherheitsworkstream klären. |
| **Quelle** | [P8B.42](../concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-43-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-43-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei von MAGICKS verwalteter DNS-Konfiguration richtet MAGICKS die erforderlichen Mail-Einträge im freigegebenen Auftrag automatisch ein. Bei externer DNS-Verwaltung die benötigten Werte zum Kopieren bereitstellen, mit MIA anleiten und die veröffentlichten Ergebnisse automatisch prüfen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.43) |
| **Geltungsbereich** | Einrichtung der Maildomain und DNS-Prüfung |
| **Grund** | Der Kunde soll die benötigten Werte auch bei einem externen DNS-Anbieter zuverlässig eintragen können. |
| **Konsequenz** | Domain-Gateway und E-Mail-Gateway gemeinsam nutzen. MX, SPF, DKIM und DMARC gemäß Anbieter und freigegebener Konfiguration berücksichtigen. Autodiscover und Autoconfig einbeziehen, soweit unterstützt. Vorherigen Stand vor Änderungen sichern, vorhandene Maildienste schützen und das Ergebnis anschließend prüfen. Prüffall **PF-P8B-43** ist **GEPLANT**. |
| **Relevante Alternativen** | DNS-Einträge pauschal ersetzen oder für jede Einrichtung Zugangsdaten eines externen Dienstes verlangen. |
| **Abgrenzungen** | Bestehende Einträge nie ungeprüft überschreiben. Nur eigene autorisierte Änderungen kontrolliert zurücknehmen. Kein Mailumzug zum Start, kein Schreibzugriff bei rein externer Verwaltung. Bei unklarer Lage vor dem Eingriff klären. Berechnung erst bei nachgewiesener Nutzbarkeit nach P8B.16. |
| **Offene Details** | Je Anbieter mögliche Einträge, Kombination mit vorhandenen Absendern, Berechtigungen, automatische Erkennung, Nachweis der Veröffentlichung und sichere Rücknahme ohne Überschreiben zwischenzeitlicher Änderungen prüfen. |
| **Quelle** | [P8B.43](../concept/P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-44-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-44-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die kostenlose DNS-Überwachung von MAGICKS Mail prüft täglich im Hintergrund, unmittelbar nach bekannten DNS-Änderungen, bei erkannten Zustellungsproblemen und nach einem Domaintransfer die öffentlich sichtbare Mailkonfiguration. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.44) |
| **Geltungsbereich** | Laufende Überwachung der Maildomain |
| **Grund** | Auch nach erfolgreicher Einrichtung können spätere Änderungen die Zustellung oder Absenderprüfung beeinträchtigen. |
| **Konsequenz** | Über das vorhandene Monitoring die freigegebenen Sollwerte je Domain mit den veröffentlichten DNS-Einträgen vergleichen. Zuständige Nameserver und mögliche Zwischenspeicherung beachten. Kundenportal und Master Admin zeigen den aktuellen Stand. Der künftige Grok-Bot sieht ausschließlich freigegebene Zustände. Prüffall **PF-P8B-44** ist **GEPLANT**. |
| **Relevante Alternativen** | Endgeräte überwachen, jede Abweichung automatisch zurücksetzen oder aus korrekten DNS-Werten eine funktionierende Zustellung ableiten. |
| **Abgrenzungen** | Nur eindeutig eigene technische Fehler im freigegebenen Rahmen kontrolliert automatisch beheben. Bei Kundenänderungen warnen und Reparatur nach Bestätigung anbieten. Bei externer Verwaltung erklärt MIA die Korrektur. Kritischen Ausfall sofort gemäß P8B.28 melden. DNS, tatsächlicher Mailbetrieb und Gerätekonfiguration getrennt beurteilen. |
| **Offene Details** | Prüfen, wie sich relevante Abweichungen, legitime Zusatzwerte, zwischengespeicherte Antworten und unbekannte Ursachen unterscheiden lassen. Grenzen der Selbstheilung, Freigaben, Zustellnachweise und Meldewege vor Betrieb belegen. |
| **Quelle** | [P8B.44](../concept/P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-45-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-45-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei einer gemeldeten Mailstörung prüft MIA automatisch die verfügbaren, für die anfragende Person freigegebenen Zustände. Anschließend erklärt sie den Befund und leitet die Person Schritt für Schritt durch die passende Fehlerbehebung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.45) |
| **Geltungsbereich** | MIA hilft bei E-Mail-Problemen |
| **Grund** | Eine Störung kann die Domain, den Anbieter, nur ein bestimmtes Postfach oder ausschließlich ein Mailprogramm betreffen. |
| **Konsequenz** | DNS-Konfiguration, Postfachstatus und Sperren, Speicherbelegung, bekannte Anbieterstörungen, Domainstatus und Laufzeit sowie verfügbare technische Zustellfehler über bestehende Schnittstellen und das Monitoring prüfen. Bei Bedarf Gerät und Programm erfragen. Fehlende Informationen als ungeklärt kennzeichnen. Prüffall **PF-P8B-45** ist **GEPLANT**. |
| **Relevante Alternativen** | Fernwartung, eigene Gerätesoftware oder eine Diagnose durch Lesen von Kundenkorrespondenz. |
| **Abgrenzungen** | Kein Zugriff auf Passwörter, E-Mail-Inhalte, Anhänge oder lokale Einstellungen. MIA steuert keine Endgeräte fern. Unauffällige Statuswerte beweisen weder die Zustellung einer Nachricht noch eine falsche Geräteeinstellung. Keine zusätzlichen Rechte und kein automatischer Eingriff allein durch die Diagnose. |
| **Offene Details** | Für jeden Dienst verfügbare und aktuelle Statusdaten, sichere Begrenzung auf berechtigte Nutzer, inhaltsfreie Fehlerangaben, freigegebene Geräteanleitungen sowie Verhalten bei unvollständigen oder widersprüchlichen Signalen prüfen. |
| **Quelle** | [P8B.45](../concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-46-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-46-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Kann MIA ein Mailproblem nicht lösen und ist weitere Klärung erforderlich, legt sie automatisch einen internen Supportvorgang in der bestehenden Auftragsverwaltung an. MAGICKS koordiniert die Bearbeitung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.46) |
| **Geltungsbereich** | Offene Mailprobleme an den Support übergeben |
| **Grund** | Der Kunde soll den Fehler und die bereits versuchten Schritte nur einmal beschreiben müssen. |
| **Konsequenz** | Unternehmen, betroffenes Postfach, Fehlerbild, Prüfungen, bisherige Lösungsversuche, technische Auffälligkeiten, Dringlichkeit und empfohlenen nächsten Schritt festhalten. Den berechtigten Kunden über Fortschritte informieren und den Bearbeitungsstand im Portal beziehungsweise im geschützten Mail-Support anzeigen. Prüffall **PF-P8B-46** ist **GEPLANT**. |
| **Relevante Alternativen** | Jeden Kontakt an einen Menschen leiten, den gesamten Chat kopieren oder einen zweiten Helpdesk aufbauen. |
| **Abgrenzungen** | Keine privaten Chatverläufe, Passwörter oder E-Mail-Inhalte übernehmen. Bei kritischen Sicherheitsproblemen sofort eskalieren. Automatische Maßnahmen und der spätere Grok-Bot bleiben auf freigegebene Befugnisse begrenzt. Keine frei anforderbare menschliche Prüfung. |
| **Offene Details** | P9 und P10 prüfen Zugriff, Fortführung ohne ursprünglichen Chat, Information des Kunden und die Übergabe an den Anbieter mit ausschließlich erforderlichen technischen Angaben. |
| **Quelle** | [P8B.46](../concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-47-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-47-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Gleichartige Meldungen automatisch erkennen. Erst bei bestätigter gemeinsamer Ursache die betroffenen Kundenvorgänge mit einem zentralen technischen Störungsvorgang verknüpfen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.47) |
| **Geltungsbereich** | Gemeinsame Ursache mehrerer Supportmeldungen |
| **Grund** | Ein Ausfall beim Anbieter kann viele Unternehmen gleichzeitig betreffen. Die gemeinsame Ursache soll nur einmal untersucht werden. |
| **Konsequenz** | Der Master Admin zeigt die Anzahl betroffener Unternehmen und Postfächer sowie den Bearbeitungsstand. MIA informiert Betroffene einzeln im jeweils zulässigen Umfang. Der künftige Grok-Bot darf den zentralen Vorgang im freigegebenen Rahmen überwachen. Nach geprüfter Wiederherstellung automatisch informieren. Prüffall **PF-P8B-47** ist **GEPLANT**. |
| **Relevante Alternativen** | Jede Meldung separat technisch untersuchen oder allein wegen gleicher Symptome alle Fälle schließen. |
| **Abgrenzungen** | Die Mandantentrennung bleibt bestehen. Kein Kunde erfährt, welche anderen Unternehmen betroffen sind. Verbleibende Einzelprobleme bleiben offen. Die Verknüpfung verzögert keine kritische Warnung. |
| **Offene Details** | Gemeinsame Ursache, korrekte Zählung, getrennte Sichten, geänderte Zuordnung, Teilentwarnung und Fortsetzung einzelner Fälle in P9 und P10 prüfen. |
| **Quelle** | [P8B.47](../concept/P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-48-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-48-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Reguläre Unterstützung durch MIA rund um MAGICKS Mail ist im Postfachpreis enthalten und verbraucht kein kostenpflichtiges Website-Änderungskontingent. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.48) |
| **Geltungsbereich** | Leistungsumfang des enthaltenen Mail-Supports |
| **Grund** | Unternehmen sollen ihre Postfächer ohne zusätzliche Supportrechnung nutzen können. Der Aufwand für das Mailprodukt soll separat nachvollziehbar sein. |
| **Konsequenz** | Einrichtungshilfe, Anleitungen für Smartphones und Computer, automatische Diagnose, Hilfe bei Passwortproblemen, Korrektur eigener Infrastrukturfehler, Anbieterkommunikation, DNS-Hilfe, Exporthilfe sowie Sicherheits- und Störungsmeldungen abdecken. Tatsächliche KI- und Supportkosten intern für P13 erfassen. Prüffall **PF-P8B-48** ist **GEPLANT**. |
| **Relevante Alternativen** | Support als Website-Änderung berechnen oder allgemeine IT-Betreuung in den Postfachpreis einschließen. |
| **Abgrenzungen** | Ausgeschlossen sind Fernwartung, Reparatur fremder Programme wie Outlook, allgemeine Computer- und Netzwerkreparaturen, persönliche Geräteeinrichtung, individuelle IT-Beratung und der Umzug bestehender Postfächer. Kostenpflichtige Zusatzleistungen bleiben ausdrücklich bestätigungspflichtig. |
| **Offene Details** | P2, P10 und P13 gleichen Leistungsbeschreibung, Kostenart und einmalige interne Kostenerfassung mit der zentralen Wirtschaftlichkeitsrechnung ab. |
| **Quelle** | [P8B.48](../concept/P8B-MAGICKS-Mail.md#p8b48--leistungsumfang-des-enthaltenen-mail-supports) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-49-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-49-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Postfachnutzer erhalten Mail-Support ohne zusätzlichen kostenpflichtigen Portalplatz und ohne weitere Supportgebühr. Persönliche Informationen erfordern eine erfolgreiche Prüfung der Identität und der Berechtigung am konkreten Postfach. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.49) |
| **Geltungsbereich** | Mail-Support ohne kostenpflichtigen Portalplatz |
| **Grund** | Ein Unternehmen kann mehr Postfächer als Website-Benutzer haben. Die Beschäftigten sollen alltägliche Fragen selbst klären können. |
| **Konsequenz** | Ohne Prüfung allgemeine Einrichtungshilfe, Outlook-Anleitungen und allgemeine Störungshinweise geben. Nach Prüfung zusätzlich die eigene Belegung, die eigene Postfachdiagnose und die eigenen Supportvorgänge zugänglich machen. Dafür die Anbieterfunktionen oder den Workstream für Authentifizierung und Kontosicherheit nutzen. Prüffall **PF-P8B-49** ist **GEPLANT**. |
| **Relevante Alternativen** | Pro Postfach einen Website-Platz verlangen oder persönliche Diagnosen allein nach Nennung einer Adresse anzeigen. |
| **Abgrenzungen** | Aus dem Mail-Support folgen weder Zugang zum Unternehmensportal noch Einblick in andere Postfächer, Verwaltungsbefugnisse oder Kaufrechte. Keine neue Benutzerrolle. Bei verlorenem Postfachzugang ist ein sicherer alternativer Prüfweg nötig. Die Notfalladresse allein genügt nicht. |
| **Offene Details** | Vor Anbieterentscheidung den eingeschränkten Supportzugang, den alternativen Prüfweg bei verlorenem Zugang und den Rechteentzug nach einer Neuvergabe prüfen. Das konkrete Verfahren bleibt dem Sicherheitsworkstream vorbehalten. |
| **Quelle** | [P8B.49](../concept/P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-50-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-50-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein geprüfter Postfachnutzer kann über MIA mehr Speicher für sein eigenes Postfach anfragen. Nur der für den Mailvertrag zuständige Hauptbenutzer darf die Mehrkosten ausdrücklich bestätigen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.50) |
| **Geltungsbereich** | Speichererweiterung als Mitarbeiter anfragen |
| **Grund** | Wer das Postfach täglich nutzt, erkennt einen Engpass früh. Die Vertragsentscheidung bleibt beim Verantwortlichen. |
| **Konsequenz** | MIA prüft die tatsächliche Belegung, erklärt kostenlose Bereinigungsmöglichkeiten und empfiehlt die günstigste passende Stufe. Auf Wunsch die Anfrage per E-Mail und im Kundenportal zur Genehmigung oder Ablehnung vorlegen. Nach Freigabe und erneuter Prüfung die Erweiterung automatisch anstoßen. Den Antragsteller über das Ergebnis informieren. Prüffall **PF-P8B-50** ist **GEPLANT**. |
| **Relevante Alternativen** | Den Mitarbeiter unmittelbar buchen lassen, automatisch erweitern oder den Verantwortlichen den Antrag neu erfassen lassen. |
| **Abgrenzungen** | Den bestehenden Freigabeweg aus P8.101 nutzen. Nur betroffene Adresse, Belegung, beantragte Stufe, Mehrpreis und Abrechnungsweise übermitteln. Der persönliche Dialog bleibt privat. Keine Berechnung bei Ablehnung oder fehlgeschlagener Freischaltung. Der anteilige Mehrpreis beginnt erst ab nachgewiesener Nutzbarkeit. |
| **Offene Details** | P9 bis P11C prüfen Bindung an Postfach und Vertragsversion, tatsächlichen Anbieterstand, unveränderte Preisfolge, Wiederholungen und die Mitteilung des tatsächlichen Ergebnisses. |
| **Quelle** | [P8B.50](../concept/P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-51-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-51-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für offene Speicheranfragen die vorhandenen Warnungen bei 80, 90, 95 und 100 Prozent nutzen. Dem zuständigen Hauptbenutzer in der Warnung die offene Anfrage direkt zugänglich machen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.51) |
| **Geltungsbereich** | Ausstehende Genehmigung bei knappem Postfachspeicher |
| **Grund** | Eine zweite Erinnerungsfolge und mehrere identische Anfragen würden die Entscheidung erschweren. |
| **Konsequenz** | Identische Anfragen zusammenführen. Dem Antragsteller den Bearbeitungsstand anzeigen. MIA bietet weiterhin kostenlose Bereinigungshilfe an. Unmittelbar vor der Freischaltung den aktuellen Speicherbedarf erneut prüfen. Bei 100 Prozent auch den unabhängigen Notfallkontakt warnen. Prüffall **PF-P8B-51** ist **GEPLANT**. |
| **Relevante Alternativen** | Zusätzliche Erinnerungsserie, wiederholte identische Genehmigungen oder automatische Zusatzbuchung bei ausbleibender Antwort. |
| **Abgrenzungen** | Keine automatische kostenpflichtige Erweiterung und keine automatische Löschung. Ein Hinweis oder Link überträgt keine Entscheidungsrechte. Eine veränderte Stufe oder ein anderer Preis ist von der alten Bestätigung nicht gedeckt. |
| **Offene Details** | Parallele Anfragen, Bereinigung vor Freischaltung, Änderung der gebuchten Stufe, veraltete Links, Vertretungswechsel und aktuelle Anbieterwerte in P9 und P10 prüfen. |
| **Quelle** | [P8B.51](../concept/P8B-MAGICKS-Mail.md#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-52-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-52-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei vollem Postfach die Betroffenen sofort kritisch warnen, den unabhängigen Notfallkontakt einbeziehen und den Zustand im Kundenportal deutlich anzeigen. MIA bietet Bereinigung oder eine bestätigungspflichtige Erweiterung an. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.52) |
| **Geltungsbereich** | Vollständig belegtes Postfach |
| **Grund** | Eine unbemerkte Zustellstörung kann wichtige Anfragen betreffen. Die tatsächliche Annahme durch den Mailanbieter muss nachvollziehbar bleiben. |
| **Konsequenz** | Bei der Anbieterauswahl eine möglichst vorübergehende Zurückweisung mit Gelegenheit zum erneuten Zustellversuch durch den sendenden Server bevorzugen. Keine stille Löschung eingehender Nachrichten. Bei endgültiger Nichtzustellung eine Fehlermeldung an den Absender vorsehen. Der Versand soll möglichst verfügbar bleiben. Bei ausreichendem Platz Einschränkungen automatisch aufheben und erst nach bestätigter Wiederherstellung automatisch entwarnen. Prüffall **PF-P8B-52** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigene Zwischenspeicherung eingehender Postfachmails oder pauschale Zusage einer späteren Zustellung. |
| **Abgrenzungen** | Keine eigene Zwischenspeicherung eingehender Kunden-E-Mails bei MAGICKS. Keine Garantie für Zustellwiederholungen oder Nachlieferung. Die Behandlung von Nachrichten aus MAGICKS-Kontaktformularen folgt gesondert P8B.53. |
| **Offene Details** | Vor Auswahl für jeden Kandidaten das Verhalten bei voller Quote belegen. Temporäre und endgültige Ablehnung, Rückmeldung an den Absender, Versand, Aktualisierung der Belegung und bestätigte Wiederfreigabe getrennt untersuchen. |
| **Quelle** | [P8B.52](../concept/P8B-MAGICKS-Mail.md#p8b52--vollständig-belegtes-postfach) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-53-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-53-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | MAGICKS erkennt, welche Kontaktformulare direkt oder über einen bekannten Alias an ein betroffenes Postfach zustellen. Bei 95 Prozent vor möglichen Ausfällen warnen. Bei 100 Prozent kritisch warnen und den tatsächlichen Zustellungsstand prüfen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.53) |
| **Geltungsbereich** | Kontaktformulare bei vollem Empfängerpostfach |
| **Grund** | Ein einziges volles Postfach kann die Geschäftsanfragen mehrerer Formulare betreffen. |
| **Konsequenz** | Die vorhandene Zustelllogik aus P8.35 bis P8.37 und P8.123 nutzen. Nach Wiederverfügbarkeit noch offene Vorgänge prüfen und bei belegter Erholung entwarnen. Bei bestätigt fehlgeschlagener Hauptzustellung nur mit noch zulässig vorhandener Nachricht und ausdrücklich freigegebener, verifizierter Ersatzadresse ausweichen. Prüffall **PF-P8B-53** ist **GEPLANT**. |
| **Relevante Alternativen** | Schon bei hoher Belegung jede Anfrage parallel versenden, Inhalte erneut speichern oder an die Warnadresse zustellen. |
| **Abgrenzungen** | Die Quote allein belegt keinen Zustellfehler. Keine blinde Wiederholung, keine parallele Weiterleitung und kein Neuversand nach Inhaltslöschung. Notfall- und Vertragskontakt sind nur für Meldungen bestimmt, sofern sie nicht separat als Formularziel verifiziert und freigegeben wurden. |
| **Offene Details** | P9 und P10 prüfen die Abhängigkeiten über Aliasse, Rechte je Website, verzögerte Fehlermeldungen, unklare Ergebnisse, Fristende, Inhaltslöschung und einen verifizierten Ersatzweg ohne doppelte Zustellung. |
| **Quelle** | [P8B.53](../concept/P8B-MAGICKS-Mail.md#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-54-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-54-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Beim Einrichten und bei späteren Änderungen prüfen, ob Haupt- und Ersatzadresse des Kontaktformulars tatsächlich verschiedene Postfächer erreichen, soweit dies technisch erkennbar ist. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.54) |
| **Geltungsbereich** | Unabhängigkeit der Ersatzadresse prüfen |
| **Grund** | Zwei verschiedene Adressen können dasselbe volle Postfach als Ziel haben. Ein solcher Ausweichversand hilft bei einer Störung nicht. |
| **Konsequenz** | Identische Adressen und bekannte Aliasse desselben Postfachs als Ersatz ablehnen. Ein getrenntes Postfach derselben Domain mit Hinweis auf gemeinsame Ausfallrisiken zulassen. Einen unabhängigen externen Eingang empfehlen. Ist die Zuordnung unbekannt, die Adresse verifizieren und die verbleibende Unsicherheit erklären. MIA unterstützt bei der Auswahl. Prüffall **PF-P8B-54** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur die Schreibweise vergleichen oder jedem Unternehmen ein zusätzliches kostenpflichtiges Postfach vorschreiben. |
| **Abgrenzungen** | Die Ersatzadresse bleibt freiwillig und kostenlos. Verifizierung einer Adresse belegt allein keine technische Unabhängigkeit. Für den Ausweichversand gelten weiterhin die ausdrückliche Freigabe und alle Bedingungen aus P8.36. Der externe Formularersatz ist von der Postfachweiterleitung nach P8B.57 getrennt. |
| **Offene Details** | Kenntnis der Aliasziele und Grenzen bei externen Adressen, nachträglich zusammenfallende Ziele und erneute Prüfung ohne Offenlegung fremder Zuordnungen belegen. |
| **Quelle** | [P8B.54](../concept/P8B-MAGICKS-Mail.md#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-55-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-55-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor erkennbaren Änderungen einer Empfangsadresse prüft MAGICKS automatisch die betroffenen Kontaktformulare. MIA weist vorab auf die Folgen hin. Bei tatsächlichem Empfängerwechsel den betroffenen Zustellweg bis zur erneuten Verifizierung und ausdrücklichen Freigabe aussetzen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.55) |
| **Geltungsbereich** | Formularzustellung bei geändertem Empfänger |
| **Grund** | Eine gleich gebliebene Adresse kann nach einer Änderung Anfragen an einen anderen Empfänger liefern. |
| **Konsequenz** | Zielwechsel eines Alias, Umbenennung, Kündigung, Löschung und Neuvergabe sowie Umwandlung von Postfach zu Alias und umgekehrt einbeziehen. Haupt- und Ersatzweg prüfen. Wenn der tatsächliche Empfänger nachweislich unverändert bleibt, unnötige erneute Bestätigungen vermeiden. Prüffall **PF-P8B-55** ist **GEPLANT**. |
| **Relevante Alternativen** | Alte Freigaben ungeprüft auf eine neue Person übertragen oder jedes erreichbare Formular unabhängig von der Änderung deaktivieren. |
| **Abgrenzungen** | Keine automatische Weitergabe an einen neuen Empfänger. Für offene Vorgänge gelten die bisherigen Zustell- und Löschfristen ohne Neustart. Bei unklarer Zuordnung keine ungeprüfte Zustellung. Erforderliche Freigaben für Website-Änderungen bleiben bestehen. |
| **Offene Details** | P9 und P10 prüfen Änderungen vor und während einer Zustellung, alte Freigaben, gesperrte Ersatzwege und Nachweis eines unveränderten Empfängers. Bei externer Verwaltung die Erkennbarkeit abgrenzen. |
| **Quelle** | [P8B.55](../concept/P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-56-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-56-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine automatische Abwesenheitsnotiz ist als kostenlose Funktion je Postfach vorgesehen. Dafür ausschließlich vorhandene Funktionen des Mailanbieters nutzen. Bei geeigneter API erfolgt die Einrichtung über MIA oder die Postfachverwaltung. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.56) |
| **Geltungsbereich** | Abwesenheitsnotizen über den Mailanbieter |
| **Grund** | Der Postfachnutzer soll eine zeitlich begrenzte Abwesenheit mit einer verständlichen Nachricht ankündigen können. |
| **Konsequenz** | Start- und Enddatum, eigenen Text, optionalen KI-Textvorschlag von MIA und optionalen Hinweis auf eine Vertretung anbieten. Vorschau zeigen und vor Aktivierung bestätigen lassen. Die Notiz muss sich deaktivieren lassen und zum gewählten Ende automatisch auslaufen. Der geprüfte Nutzer verwaltet das eigene Postfach auch ohne kostenpflichtigen Portalplatz. Prüffall **PF-P8B-56** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigene Antwortsoftware entwickeln oder aus der Nennung einer Vertretung eine Weiterleitungsregel ableiten. |
| **Abgrenzungen** | Keine automatische Weiterleitung an die Vertretung. Ohne geeignete API nur bei einem unterstützten Anbieterweg eine Anleitung durch MIA vorsehen. Keine eigene Antwortsoftware, keine Fernbedienung lokaler Regeln und keine Zusage ohne Nachweis nach P8B.60. |
| **Offene Details** | Beim Anbieter die zeitgesteuerte serverseitige Aktivierung und Deaktivierung, Benutzerprüfung, Bedienung ohne Website-Platz, Textvorschau, Rückmeldung und den möglichen Einrichtungsweg ohne verpflichtenden Webmail-Start prüfen. |
| **Quelle** | [P8B.56](../concept/P8B-MAGICKS-Mail.md#p8b56--abwesenheitsnotizen-über-den-mailanbieter) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-57-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-57-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Automatische Postfachweiterleitungen sind bei geeigneter Anbieterunterstützung kostenlos vorgesehen. Zum Marktstart nur verifizierte Zieladressen innerhalb derselben Unternehmensdomain zulassen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.57) |
| **Geltungsbereich** | Automatische Weiterleitung innerhalb der Unternehmensdomain |
| **Grund** | Eine zeitweilige oder dauerhafte Vertretung soll neue Nachrichten erhalten können, ohne die bisherige Korrespondenz zu übernehmen. |
| **Konsequenz** | Zeitlich begrenzte oder dauerhafte Weiterleitung über MIA oder die Postfachverwaltung bei geeigneter API. Vor Aktivierung erneut stark bestätigen. Neue Nachrichten zusätzlich zustellen, Originale im bisherigen Postfach belassen, Schleifen verhindern und befristete Regeln zum Enddatum automatisch deaktivieren. Ohne geeignete API nur durch einen unterstützten Anbieterweg führen. Prüffall **PF-P8B-57** ist **GEPLANT**. |
| **Relevante Alternativen** | Eigener Weiterleitungsdienst, automatische Weiterleitung alter Nachrichten oder beliebige externe Ziele. |
| **Abgrenzungen** | Keine externen Ziele im MAGICKS-Angebot zum Start. Keine Weiterleitung vorhandener Nachrichten und keine eigene Weiterleitungstechnik. Die Berechtigungen und Zielprüfungen nach P8B.58 und P8B.59 gelten auch für den angeleiteten Anbieterweg. Eine Ersatzadresse für ein Kontaktformular folgt P8B.54. |
| **Offene Details** | Vor Freigabe die Möglichkeiten für Verifizierung, Domainbegrenzung, Originalerhalt, zeitliche Steuerung, Schleifenschutz, Zielwechsel und Deaktivierung je Anbieter prüfen. Grenzen bei lokalen oder außerhalb von MAGICKS eingerichteten Regeln klar darstellen. |
| **Quelle** | [P8B.57](../concept/P8B-MAGICKS-Mail.md#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-58-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-58-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Nur der verifizierte Nutzer des eigenen Postfachs darf dessen Weiterleitung einrichten. Vor der Aktivierung ist eine erneute starke Identitätsbestätigung erforderlich. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.58) |
| **Geltungsbereich** | Berechtigungen für Postfachweiterleitungen |
| **Grund** | Die Befugnis zur Verwaltung eines Vertrags soll niemandem heimlichen Zugriff auf die Korrespondenz anderer Personen ermöglichen. |
| **Konsequenz** | Bestehende Weiterleitungen in der unterstützten Postfachverwaltung sichtbar machen. Den Postfachnutzer bei Änderungen informieren, ihm jederzeit die Deaktivierung ermöglichen und über MAGICKS vorgenommene Änderungen protokollieren. MIA darf nach der erforderlichen Bestätigung nur über eine geeignete API ausführen. Prüffall **PF-P8B-58** ist **GEPLANT**. |
| **Relevante Alternativen** | Allein aufgrund von Website-, Vertrags- oder Administrationsrechten Weiterleitungen für andere Postfächer einrichten. |
| **Abgrenzungen** | Keine heimliche Einrichtung durch Hauptbenutzer, Master Admin oder KI. Keine Einsicht in Nachrichteninhalte zur Verwaltung der Regel. Der Schutz gilt für die durch MAGICKS verwalteten Funktionen. Lokale Outlook-Regeln kann MAGICKS weder auslesen noch kontrollieren. |
| **Offene Details** | Mit dem Sicherheitsworkstream Bindung an Person, Postfach und Ziel, Bestätigung, Anzeige, Benachrichtigung, Änderungsprotokoll und jederzeitige Deaktivierung beim Anbieter nachweisen. |
| **Quelle** | [P8B.58](../concept/P8B-MAGICKS-Mail.md#p8b58--berechtigungen-für-postfachweiterleitungen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-59-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-59-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei erkennbaren Änderungen am Zielpostfach bestehende Weiterleitungen anhand der Adressabhängigkeiten prüfen. Nur bei eindeutig unverändertem Empfänger die Zustellung unverändert fortsetzen. Bei Empfängerwechsel die Weiterleitung aussetzen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.59) |
| **Geltungsbereich** | Weiterleitungen bei Änderungen am Zielpostfach |
| **Grund** | Ein früher verifiziertes Ziel kann inzwischen einer anderen Person zugeordnet sein. Die alte Freigabe deckt diesen Wechsel nicht ab. |
| **Konsequenz** | Kündigung, Löschung, Neuvergabe, Änderung eines Aliasziels, Umbenennung und Umwandlung eines Zielpostfachs in einen Alias berücksichtigen. Den Nutzer des ursprünglichen Postfachs über die Aussetzung informieren. Vor erneuter Aktivierung Ziel und Berechtigung prüfen und den Nutzer erneut ausdrücklich und stark bestätigen lassen. Prüffall **PF-P8B-59** ist **GEPLANT**. |
| **Relevante Alternativen** | Weiterleiten allein aufgrund des gleich gebliebenen Adresstextes oder nach einer Neuvergabe stillschweigend neu aktivieren. |
| **Abgrenzungen** | Originalnachrichten verbleiben im ursprünglichen Postfach. Keine ungeprüfte Weitergabe bei ungeklärtem Ziel. Die Prüfung nach P8B.54 und P8B.55 soweit unterstützt wiederverwenden. Keine eigene Weiterleitungssoftware und keine Überwachung lokaler Outlook-Regeln. |
| **Offene Details** | Prüfen, wie rechtzeitig der Anbieter Änderungen meldet oder vorab prüfen lässt, wie die Aussetzung greift und wie ein tatsächlich gleich gebliebener Empfänger belegt wird. Bei fehlendem Nachweis die Grenzen nach P8B.60 beachten. |
| **Quelle** | [P8B.59](../concept/P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-60-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-60-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Im Master Admin unter Masterdaten → E-Mail-Gateway → Anbieter die Unterstützung je Funktion zentral hinterlegen und anzeigen. Drei Stufen gelten für die Bedienung durch MAGICKS und MIA. Verbindliche Mindestanforderungen bleiben bestehen. Wer sie nicht erfüllt, scheidet für den Marktstart aus. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.60) |
| **Geltungsbereich** | Unterstützte Funktionen im E-Mail-Gateway |
| **Grund** | Ein verlässliches Angebot muss zu den tatsächlich verfügbaren Funktionen des Maildienstes passen. MIA und die Verwaltung benötigen dafür dieselbe Grundlage. |
| **Konsequenz** | Vollständig integriert bedeutet direkte Verwaltung über MAGICKS und MIA im erlaubten Umfang. Eingeschränkt unterstützt bedeutet Anleitung durch MIA über einen belegten Anbieterweg. Nicht verfügbar bedeutet, dass die Leistung nicht angeboten wird. Neue nachgewiesene Funktionen lassen sich zentral freischalten. Bei Anbieterwechsel denselben Abgleich nutzen. Prüffall **PF-P8B-60** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine API für alle Funktionen unterstellen, fehlende Funktionen selbst nachbauen oder die Unterstützung an mehreren Stellen unabhängig voneinander festlegen. |
| **Abgrenzungen** | Pflichtumfang und Bedienweg getrennt prüfen. Eine Anleitung hebt keine Sicherheits- oder Leistungsanforderung auf. Ungeprüfte Funktionen nicht als verfügbar zusagen. Konkrete Anbieterzuordnung, Beschaffung und Betriebsfreigabe bleiben offen. Die drei Stufen sind keine Benutzerrollen. |
| **Offene Details** | Je Kandidat und Funktion Nachweis, mögliche Bedienwege, Rechte, Einschränkungen, erforderliche Freigaben und Änderbarkeit prüfen. P9 und P10 gleichen Anbieterstand, Kundensicht und MIA ab. P13 prüft die Wirtschaftlichkeit. |
| **Quelle** | [P8B.60](../concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-61-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-61-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ändert oder beendet der Anbieter eine Funktion, gleicht MAGICKS den belegten Umfang im E-Mail-Gateway ab. Änderungen und betroffene Verträge, Postfächer und Einstellungen möglichst automatisch ermitteln. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.61) |
| **Geltungsbereich** | Änderungen am Funktionsumfang des Mailanbieters |
| **Grund** | Eine nicht mehr verfügbare Funktion darf nicht weiter zugesagt werden. Laufende Nutzungen brauchen eine eigene Prüfung. |
| **Konsequenz** | Den Owner im Master Admin und später den Grok-Bot im freigegebenen Umfang informieren. Neue Buchungen oder Aktivierungen im betroffenen Umfang verhindern. Bestehende Regeln auf ihre tatsächliche Funktion prüfen. Betroffene rechtzeitig informieren und über MIA belegte Alternativen erläutern. Prüffall **PF-P8B-61** ist **GEPLANT**. |
| **Relevante Alternativen** | Den gesamten Maildienst sperren oder einen entfallenen Bedienweg weiter anbieten. |
| **Abgrenzungen** | Die bestehende Anbieterübersicht genügt. Vorübergehende Störungen nach P8B.28 behandeln. Wegfall einer API und Einstellung der Leistung unterscheiden. Keine eigenmächtige Preis- oder Vertragsänderung. Bei Wegfall einer Pflichtleistung die Eignung erneut prüfen. |
| **Offene Details** | Anbieterhinweise, erkennbare Bestandsregeln und Änderungen an Bedienwegen nachweisen. Den Umgang mit unbekanntem Status und weggefallenen Pflichtleistungen in P9 und P10 prüfen. |
| **Quelle** | [P8B.61](../concept/P8B-MAGICKS-Mail.md#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-62-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-62-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Einkaufspreise im E-Mail-Gateway mit Gültigkeitsdatum führen. Änderungen möglichst automatisch erkennen, andernfalls manuell hinterlegen. Mindestmargen im Master Admin konfigurierbar machen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.62) |
| **Geltungsbereich** | Einkaufspreise und Mindestmargen für MAGICKS Mail |
| **Grund** | Steigende Einkaufskosten können die Marge eines einzelnen Speicherangebots schmälern, obwohl das gesamte Mailgeschäft noch rentabel ist. |
| **Konsequenz** | Auswirkungen je Postfach, je Speicherstufe und insgesamt zeigen. Bei Unterschreitung den Owner und später den Grok-Bot informieren. Der Bot darf Maßnahmen empfehlen. Jede Änderung der Verkaufspreise erfordert die ausdrückliche Freigabe des Owners im zentralen Pricebook. Prüffall **PF-P8B-62** ist **GEPLANT**. |
| **Relevante Alternativen** | Einkaufserhöhungen pauschal weitergeben oder nur den Gesamtumsatz überwachen. |
| **Abgrenzungen** | Keine automatische Weitergabe an Kunden. Vorschau und tatsächliche Kosten trennen. Kosten nur einmal erfassen. Vertragsversionen nach P2.11 wahren. Erst eine Änderung des Kundenpreises löst die zugehörige Kundenkommunikation aus. |
| **Offene Details** | P13 prüft Einkaufskonditionen, Schwellenwerte und Berechnungsgrundlage der Marge. P10 prüft Datenquelle, Stichtag, fehlende Einkaufspreise und Warnungen. Kein fester Mindestwert beschlossen. |
| **Quelle** | [P8B.62](../concept/P8B-MAGICKS-Mail.md#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-63-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-63-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für alle MAGICKS-Produkte gilt bei einer geplanten Erhöhung für bestehende Verträge ein Vorlauf von mindestens 60 Tagen. Betroffene per E-Mail und im Kundenportal informieren. 14 Tage vor dem jeweiligen Wirksamkeitsdatum erinnern. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.63) |
| **Geltungsbereich** | Ankündigung von Preiserhöhungen für Bestandskunden |
| **Grund** | Jeder betroffene Kunde soll die Auswirkungen vor einer Entscheidung nachvollziehen und rechtzeitig reagieren können. |
| **Konsequenz** | Bisherigen und neuen Preis, Grund, monatliche Mehrkosten sowie den vorgesehenen Termin nennen. Kündigung und gegebenenfalls Zustimmung zugänglich machen. Versand, Nachweis und erforderliche Zustimmung getrennt protokollieren. MIA beantwortet Rückfragen. Prüffall **PF-P8B-63** ist **GEPLANT**. |
| **Relevante Alternativen** | Nur die öffentliche Preisseite ändern oder die Erhöhung erst mit der Rechnung mitteilen. |
| **Abgrenzungen** | Der Vorlauf ist ein MAGICKS-Standard. Eine Ankündigung allein ändert keinen Vertrag. Bei reinen Neukundenpreisen bleiben bestehende Verträge unberührt. Für eine Erhöhung zusätzlich P8B.64 bis P8B.66 beachten. |
| **Offene Details** | P12 prüft je Markt und Vertrag Zulässigkeit, längere Fristen, Form, Zugang, Zustimmung und Kündigungsmöglichkeiten. Die Prüfung umfasst auch die Mitteilungstexte. P11–P11C prüfen Termine und Abrechnung. Keine rechtliche Freigabe. |
| **Quelle** | [P8B.63](../concept/P8B-MAGICKS-Mail.md#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-64-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-64-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei vorübergehendem Fehler die Ankündigung erneut zustellen. Bei dauerhaftem Fehler im Portal deutlich warnen. Die betroffene Erhöhung bis zur nachweisbaren Benachrichtigung zurückstellen. Ab diesem Nachweis die 60 Tage neu zählen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.64) |
| **Geltungsbereich** | Nicht zustellbare Preisankündigungen |
| **Grund** | Ein Versandversuch bietet keine belastbare Grundlage für die Umstellung, wenn die Ankündigung den Kunden nicht erreicht hat. |
| **Konsequenz** | MIA bittet den zuständigen Kunden um Aktualisierung der Adresse. Dem unabhängigen Notfallkontakt ausschließlich das Erreichbarkeitsproblem melden. Ungelöste Fälle unter „Handlungsbedarf“ vorlegen. Den bisherigen Preis bis zur wirksamen Umstellung beibehalten und Erinnerung sowie Termin neu bestimmen. Prüffall **PF-P8B-64** ist **GEPLANT**. |
| **Relevante Alternativen** | Ab dem ersten erfolglosen Versand rechnen oder Vertragsdaten an den Notfallkontakt weitergeben. |
| **Abgrenzungen** | Benachrichtigung und Zustimmung getrennt behandeln. Der Notfallkontakt erhält weder Preise noch Vertragsdetails noch Rechte. Für den Meldestatus die bestehende Logik aus P8B.40 nutzen. Die Meldung an den Notfallkontakt startet keine Frist. |
| **Offene Details** | P12 prüft die anerkannten Nachweise je Kanal einschließlich Portal. P9 und P10 prüfen Rückläufer, ausbleibende Meldungen, verspätete Rückmeldungen und Fälle ohne erreichbaren Notfallkontakt. P11C prüft den neuen Termin. |
| **Quelle** | [P8B.64](../concept/P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-65-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-65-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei ausdrücklicher Ablehnung oder ausbleibender erforderlicher Zustimmung gilt der bisherige Vertrag zunächst weiter. Schweigen nicht als automatische Zustimmung werten. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.65) |
| **Geltungsbereich** | Ablehnung einer Preiserhöhung und fehlende Zustimmung |
| **Grund** | Eine ausstehende Entscheidung darf weder eine unbestätigte Belastung noch eine automatische Kündigung auslösen. |
| **Konsequenz** | MIA erklärt den Grund, nennt gegebenenfalls günstigere Alternativen und ermöglicht die gesonderte Kündigung betroffener Zusatzleistungen nach den jeweiligen Bedingungen. Unwirtschaftliche Bestandsverträge im Master Admin kennzeichnen. Der künftige Grok-Bot darf analysieren und Maßnahmen empfehlen. Prüffall **PF-P8B-65** ist **GEPLANT**. |
| **Relevante Alternativen** | Bei ausbleibender Antwort den Preis erhöhen oder einen unwirtschaftlichen Vertrag automatisch beenden. |
| **Abgrenzungen** | Eine ordentliche Kündigung durch MAGICKS ist nur nach ausdrücklicher Freigabe des Owners und im Rahmen der jeweiligen Vertragsbedingungen und zulässigen Fristen vorgesehen. Eine Kennzeichnung erteilt keine Kündigungsbefugnis. |
| **Offene Details** | P11C und P12 klären, wann eine Zustimmung erforderlich ist, welche Änderungs- und Kündigungswege zulässig sind und wie Ablehnung, Fristen und Fortführung dokumentiert werden. P13 prüft die Wirtschaftlichkeit. |
| **Quelle** | [P8B.65](../concept/P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-66-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-66-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Eine zulässige Preiserhöhung wird bei allen MAGICKS-Produkten frühestens zum nächsten regulären Abrechnungsbeginn nach Ablauf der Ankündigungsfrist wirksam. Alle erforderlichen Zustimmungen müssen vorliegen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.66) |
| **Geltungsbereich** | Wirksamkeitsdatum einer Preiserhöhung |
| **Grund** | Bereits bezahlte Zeiträume bleiben geschützt. Kunden sollen den ersten tatsächlich betroffenen Abrechnungszeitraum erkennen können. |
| **Konsequenz** | Den bisherigen Preis bis zum Ende der bezahlten Periode erhalten. Bei Jahreszahlung gilt das bis zum Ende der bezahlten Jahresperiode. Im Portal den zukünftigen Preis und das genaue Wirksamkeitsdatum anzeigen. Bei Verschiebung die Anzeige und die Erinnerung aktualisieren. Prüffall **PF-P8B-66** ist **GEPLANT**. |
| **Relevante Alternativen** | Den Mehrpreis mitten in der Periode aufteilen oder rückwirkend nachberechnen. |
| **Abgrenzungen** | Keine rückwirkende Belastung. Die anteilige Abrechnung einer ausdrücklich bestellten neuen Leistung ab Nutzbarkeit bleibt eigenständig. Ein Termin allein ersetzt weder Benachrichtigung noch erforderliche Zustimmung. |
| **Offene Details** | P11–P11C und P12 prüfen Stichtagsgrenzen, spätere Zustimmung, längere Vorläufe, Pausen, Jahreszahlung und den Umgang mit verschobenen Terminen. Keine Entscheidung über ein neues Jahreszahlungsangebot. |
| **Quelle** | [P8B.66](../concept/P8B-MAGICKS-Mail.md#p8b66--wirksamkeitsdatum-einer-preiserhöhung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-67-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-67-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei identischem Leistungsumfang erhalten berechtigte Bestandskunden aller MAGICKS-Produkte eine dauerhaft freigegebene reguläre Preissenkung automatisch ab dem nächsten regulären Abrechnungszeitraum. Günstigere Sonderkonditionen bleiben erhalten. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.67) |
| **Geltungsbereich** | Dauerhafte Preissenkungen für Bestandskunden |
| **Grund** | Ein Kunde soll für denselben Umfang keinen Tarifwechsel beantragen müssen, um vom günstigeren regulären Preis zu profitieren. |
| **Konsequenz** | Den wirksamen Kundenpreis mit dem neuen regulären Preis für dieselbe Leistung vergleichen. Den günstigeren Preis bei gleichem Umfang nachvollziehbar in der Vertragsversion abbilden. Betroffene automatisch per E-Mail und im Portal informieren. Keine Wartefrist von 60 Tagen. Prüffall **PF-P8B-67** ist **GEPLANT**. |
| **Relevante Alternativen** | Die Senkung nur Neukunden gewähren oder alle Verträge ungeprüft auf den neuen Listenpreis setzen. |
| **Abgrenzungen** | Zeitlich begrenzte Neukundenaktionen und Rabattkampagnen ausnehmen. Keine rückwirkenden Erstattungen bereits bezahlter Zeiträume. Die automatische Anwendung setzt eine freigegebene Preissenkung voraus. Ein gesunkener Einkaufspreis allein genügt nicht. |
| **Offene Details** | P2.11 und P11–P11C gleichen identische Leistungen, Sonderkonditionen, Märkte, Währungen und Vertragsversionen ab. Die Prüfung bestehender Rabatte darf keinen Preisnachteil erzeugen. |
| **Quelle** | [P8B.67](../concept/P8B-MAGICKS-Mail.md#p8b67--dauerhafte-preissenkungen-für-bestandskunden) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-68-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-68-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Preisänderungen produktübergreifend je Unternehmen und zuständigem Vertragsverantwortlichen in einer verständlichen Mitteilung bündeln. Nur Leistungen zusammenfassen, für die diese Person zuständig ist. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.68) |
| **Geltungsbereich** | Gebündelte Preisankündigungen |
| **Grund** | Auch bei vielen Postfächern soll der Kunde die Gesamtwirkung erkennen und über jede betroffene Position entscheiden können. |
| **Konsequenz** | Leistungen einzeln aufführen, bisherige und neue Gesamtkosten sowie monatliche und jährliche Differenz zeigen. Einzelheiten im Portal zugänglich machen. Unterschiedliche Wirksamkeitsdaten und erforderliche Zustimmungen je Position getrennt führen. Prüffall **PF-P8B-68** ist **GEPLANT**. |
| **Relevante Alternativen** | Für jedes Postfach eine eigene E-Mail senden oder alle Vertragsdaten eines Unternehmens jeder Kontaktperson offenlegen. |
| **Abgrenzungen** | Bündelung darf keine Frist verzögern, keine Zuständigkeiten vermischen und keine pauschale Zustimmung erzeugen. Bei versetzten Terminen den zeitlichen Verlauf kenntlich machen. Eine auf zwölf Monate bezogene Differenz ist keine zugesagte Jahresrechnung. |
| **Offene Details** | P9 und P10 prüfen getrennte Sichten, mehrere Unternehmen, Zuständigkeitswechsel und zeitversetzte Änderungen. P11–P11C prüfen die Summen bei unterschiedlichen Perioden, Währungen, Rabatten und Fristen. |
| **Quelle** | [P8B.68](../concept/P8B-MAGICKS-Mail.md#p8b68--gebündelte-preisankündigungen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-69-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-69-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei Änderungen während der Ankündigungsfrist die Kostenübersicht produktübergreifend automatisch neu berechnen. Wirksam gekündigte Leistungen ab Vertragsende herausnehmen. Neubuchungen zu den bei der Bestellung ausdrücklich bestätigten Konditionen führen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.69) |
| **Geltungsbereich** | Vertragsänderungen während der Ankündigungsfrist |
| **Grund** | Der angekündigte Bestand kann sich bis zur nächsten Rechnung ändern. Kunde, MIA und Abrechnung brauchen dieselbe aktuelle Grundlage. |
| **Konsequenz** | Für unveränderte Leistungen die ursprüngliche Frist beibehalten. Wird ein angekündigter Preis nachträglich erhöht, für die betroffenen Positionen neu ankündigen und die Frist neu starten. Den angepassten Verlauf im Portal zeigen. MIA erläutert Unterschiede zur ursprünglichen Mitteilung. Prüffall **PF-P8B-69** ist **GEPLANT**. |
| **Relevante Alternativen** | Jede Mengenänderung als neue Preiserhöhung für alle Positionen behandeln oder den ursprünglichen Gesamtbetrag unverändert berechnen. |
| **Abgrenzungen** | Eine geänderte Gesamtsumme durch eine bestätigte Bestellung oder Kündigung erhöht für sich genommen keinen angekündigten Einzelpreis. Die Preiszuordnung beim Wegfall des ersten Postfachs folgt P8B.70. Eine Zustimmung für einen bisherigen Preis deckt keinen höheren Preis automatisch ab. |
| **Offene Details** | P11–P11C prüfen zeitgleiche Buchungen, Kündigungen, geänderte Preisversionen, verschobene Stichtage und die eindeutige Zuordnung der Nachweise. P12 prüft die erneute Ankündigung. |
| **Quelle** | [P8B.69](../concept/P8B-MAGICKS-Mail.md#p8b69--vertragsänderungen-während-der-ankündigungsfrist) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-70-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-70-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Endet das bisherige Postfach zum Grundpreis, rückt je Unternehmensdomain automatisch das am längsten durchgehend aktive verbleibende Postfach nach. Bei gleichzeitiger Aktivierung entscheidet die ursprüngliche Bestellreihenfolge. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.70) |
| **Geltungsbereich** | Reihenfolge beim Nachrücken zum Grundpreis |
| **Grund** | Für eine Domain soll der Grundpreis genau einmal anfallen. Der Hauptbenutzer soll keine zusätzliche Auswahl treffen müssen. |
| **Konsequenz** | Erst zum wirksamen Vertragsende umstellen. MIA zeigt vor der Kündigungsbestätigung das nachrückende Postfach und die zukünftigen Gesamtkosten. Speichererweiterungen der verbleibenden Postfächer bleiben jeweils zugeordnet. Die Erweiterungen des gekündigten Postfachs enden mit ihm. Prüffall **PF-P8B-70** ist **GEPLANT**. |
| **Relevante Alternativen** | Den Kunden einen Nachfolger bestimmen lassen oder nach Name, Speichergröße oder Bearbeitungszeit der Kündigung sortieren. |
| **Abgrenzungen** | Bei mehreren zeitgleichen Abgängen nur die verbleibenden aktiven Postfächer derselben Domain betrachten. Ohne verbleibendes Postfach gibt es keinen Nachfolger. Die Preiszuordnung überträgt weder Rechte noch Nachrichten. |
| **Offene Details** | P9 und P11–P11C prüfen unterbrechungsfreie Aktivzeiten, gleichzeitige Aktivierungen auch aus parallelen Bestellungen, stabile Bestellreihenfolge, Sperrzeiten, Widerrufe und gleichzeitige Vertragsenden. |
| **Quelle** | [P8B.70](../concept/P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-71-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-71-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Ein rechtzeitiger Widerruf vor dem wirksamen Ende erhält die Preiszuordnung. Bei einer Reaktivierung nach dem Ende innerhalb der Rettungsfrist behält das nachgerückte Postfach den Grundpreis. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.71) |
| **Geltungsbereich** | Preiszuordnung bei Widerruf und Reaktivierung |
| **Grund** | Die Rückkehr eines früheren Postfachs soll die bereits wirksame Reihenfolge anderer Postfächer nicht erneut verändern. |
| **Konsequenz** | Bei bestehendem aktivem Postfach derselben Domain das zurückkehrende als weiteres Postfach führen. Andernfalls gilt der Grundpreis. Vor der Reaktivierung die Kosten ausdrücklich bestätigen lassen und die bisherige Berechtigung prüfen. Erst ab nachgewiesener Nutzbarkeit abrechnen. Prüffall **PF-P8B-71** ist **GEPLANT**. |
| **Relevante Alternativen** | Den ursprünglichen Rang rückwirkend wiederherstellen oder vom Datum der Kündigung an durchberechnen. |
| **Abgrenzungen** | Keine Reaktivierungsgebühr und keine Nachberechnung für die inaktive Zeit. Bei regulärer Kündigung gilt die 30-tägige Rettungsfrist aus P8B.37. Wiedergewinnung nach Domainverlust, Neuvergabe und Alias getrennt behandeln. Keine automatische Rückkehr früherer Zugriffsrechte. |
| **Offene Details** | P9 und P11–P11C prüfen die zeitliche Grenze zwischen Widerruf und Reaktivierung, aktive Verträge, Preisvorschau, Kostenbestätigung und parallele Wiederfreigaben. P12 prüft die Berechtigungen. |
| **Quelle** | [P8B.71](../concept/P8B-MAGICKS-Mail.md#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-72-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-72-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer kann mehrere Postfächer auswählen und die geprüfte Auswahl mit einer gemeinsamen starken Identitätsbestätigung kündigen. MIA kann die Auswahl und die Vorschau vorbereiten. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.72) |
| **Geltungsbereich** | Mehrere Postfächer gemeinsam kündigen |
| **Grund** | Unternehmen brauchen auch bei mehreren Abgängen eine nachvollziehbare Entscheidung und Schutz vor unbeabsichtigten Folgen je Adresse. |
| **Konsequenz** | Vorab alle bekannten Abhängigkeiten prüfen, insbesondere Aliasse, Weiterleitungen und Kontaktformulare. Je Postfach Kündigungstermin und Folgen sowie insgesamt die künftigen Kosten zeigen. Jede Kündigung bleibt bis zu ihrem Wirksamwerden separat widerrufbar. Die 30-tägige Rettungsfrist beginnt je Postfach mit dessen bezahltem Ende. Prüffall **PF-P8B-72** ist **GEPLANT**. |
| **Relevante Alternativen** | Jede Adresse einzeln bestätigen lassen oder alle Kündigungen ungeachtet der jeweiligen Laufzeit gleichzeitig wirksam setzen. |
| **Abgrenzungen** | Die gemeinsame Bestätigung gilt nur für die geprüfte Auswahl. Gesonderte Freigaben für Ersatzempfänger, Weiterleitungen oder Website-Änderungen bleiben erforderlich. Fehlgeschlagene Positionen einzeln anzeigen. Keine ungeprüfte Übertragung von Daten oder Rechten. |
| **Offene Details** | P9, P10 und P12 prüfen Abhängigkeiten innerhalb der Auswahl, geänderte Ziele, einzelne Widerrufe, Fristen, rechtzeitig beantragte Exporte und Teilerfolge. P11–P11C prüfen den Grundpreis nach jedem wirksamen Abgang. |
| **Quelle** | [P8B.72](../concept/P8B-MAGICKS-Mail.md#p8b72--mehrere-postfächer-gemeinsam-kündigen) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-73-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-73-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für mehrere ausgewählte Postfächer jeweils eine eigene Gesamtgröße festlegen. MIA prüft auf Wunsch die Belegung und empfiehlt je Postfach die günstigste passende Erweiterung. Der Hauptbenutzer bestätigt die ausgewiesenen Mehrkosten gemeinsam. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.73) |
| **Geltungsbereich** | Speicher mehrerer Postfächer gemeinsam erweitern |
| **Grund** | Ein Unternehmen kann mehrere knappe Postfächer in einem Schritt erweitern, ohne unnötige Kapazität für die übrigen zu kaufen. |
| **Konsequenz** | Vorhandene Aufpreise einrechnen. Bisherige und gewünschte Größe, Preisunterschied je Position und gesamte Mehrkosten zeigen. Erweiterungen einzeln freischalten und erst ab nachgewiesener Nutzbarkeit anteilig abrechnen. Fehlschläge separat behandeln. Prüffall **PF-P8B-73** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine einheitliche Stufe für alle wählen oder den vollen Aufpreis zusätzlich zum bisherigen berechnen. |
| **Abgrenzungen** | Keine automatische Buchung auf Empfehlung. Die eigene Speicheranfrage eines Mitarbeiters nach P8B.50 verleiht keine Freigaberechte für die Gruppe. Bestehende Kontingente bei Fehlschlag erhalten. Keine Belastung für eine fehlgeschlagene Erweiterung. |
| **Offene Details** | P9 und P11–P11C gleichen bereits gebuchte Stufen, geänderte Belegung, Teilerfolg, zeitanteilige Beträge, Rundung und parallele Anfragen ab. P10 prüft die verständliche Vorschau. |
| **Quelle** | [P8B.73](../concept/P8B-MAGICKS-Mail.md#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-74-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-74-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Der Hauptbenutzer kann Erweiterungen mehrerer Postfächer in einer gemeinsamen Auswahl verkleinern oder kündigen. Jedes Postfach bleibt aktiv. Für jede Position gilt ihr eigenes bezahltes Periodenende. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.74) |
| **Geltungsbereich** | Speicher mehrerer Postfächer gemeinsam verkleinern |
| **Grund** | Unternehmen sollen ihre Speicherkosten bei Bedarf prüfen und mehrere Anpassungen gemeinsam bestätigen können. |
| **Konsequenz** | Belegung vor der Bestätigung und je Position vor dem Wechsel prüfen. MIA zeigt auf Kundenwunsch mögliche Verkleinerungen und Einsparungen. Eine gemeinsame Bestätigung des Hauptbenutzers einholen. Bei Überschreitung die bestehenden Regeln aus P8B.4 anwenden. Prüffall **PF-P8B-74** ist **GEPLANT**. |
| **Relevante Alternativen** | Ungefragt regelmäßig zu Kündigungen raten, Postfächer löschen oder alle Verkleinerungen wegen eines einzigen vollen Postfachs blockieren. |
| **Abgrenzungen** | Keine regelmäßigen unaufgeforderten Kündigungsempfehlungen. Keine automatische Löschung von E-Mails. Bei Überschreitung einmalig 30 Tage kostenlose Kulanz ab geplantem Wechsel, sofern technisch möglich. Bei anhaltender Überschreitung persönlich klären. Keine ungefragte Weiterberechnung des gekündigten Aufpreises. Reguläre Speicherwarnungen bleiben erhalten. |
| **Offene Details** | Anbieterfähigkeit zur Kulanz und Verfahren bei fehlender Unterstützung offen prüfen. P9 und P11–P11C prüfen unterschiedliche Periodenenden, erneute Belegungsprüfung und Abweichungen zwischen technischer Größe und wirksamem Preis. |
| **Quelle** | [P8B.74](../concept/P8B-MAGICKS-Mail.md#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-75-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-75-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bestellung, Kündigung, Speichererweiterung und Speicherverkleinerung nutzen dieselbe Auswahl, Vorschau, Bestätigung und Fortschrittsanzeige. Ein Sammelvorgang enthält einzeln nachvollziehbare Positionen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.75) |
| **Geltungsbereich** | Gemeinsamer Ablauf für Sammelvorgänge |
| **Grund** | Ein verständlicher Ablauf erleichtert die Bedienung und verhindert wiederholte Ausführung oder Abrechnung bei Teilerfolgen. |
| **Konsequenz** | Kosten und Termine vor der Bestätigung zeigen. Bearbeitungsstand je Postfach im Kundenportal führen. Vorübergehend fehlgeschlagene Positionen erst nach Prüfung des Anbieterstands automatisch erneut versuchen. Doppelte Buchungen und Belastungen verhindern. Ungelöste Fälle automatisch an den bestehenden Support übergeben und den Abschluss zusammengefasst melden. Prüffall **PF-P8B-75** ist **GEPLANT**. |
| **Relevante Alternativen** | Vier getrennte Verwaltungsabläufe entwickeln oder bei einer Störung die gesamte Auswahl erneut ausführen. |
| **Abgrenzungen** | Je Vorgangsart gelten die bisherigen Befugnisse und Bestätigungen. Unbekannten Status zunächst klären. Erfolgreiche, widerrufene oder stornierte Positionen nicht erneut ausführen. Ein offener Vorgang ist kein vollständiger Erfolg. Individuelle Fristen und kritische Warnungen bleiben bestehen. |
| **Offene Details** | P9 und P10 prüfen Statusabgleich, Wiederaufnahme, Teilfehler, geänderte Berechtigung, Stornierung während der Bearbeitung, Support und Abschlussmeldung. P11–P11C prüfen die einmalige Abrechnung je wirksamer Position. |
| **Quelle** | [P8B.75](../concept/P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-76-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-76-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor der technischen Umsetzung jeden Kandidaten anhand derselben Pflichtanforderungen und Wünsche prüfen. Fehlt eine Pflichtanforderung, scheidet der Kandidat aus. Ein offener Nachweis reicht für eine Freigabe nicht aus. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.76) |
| **Geltungsbereich** | Verbindlicher Anforderungskatalog für den Postfachanbieter |
| **Grund** | MAGICKS muss die zugesagten Leistungen beim ausgewählten Dienst nachweisen können. Zusatzfunktionen sollen nur dort angeboten werden, wo der Anbieter sie tatsächlich unterstützt. |
| **Konsequenz** | Für den Marktstart genau einen externen Postfachdienst vorsehen. Zuerst Openprovider prüfen, danach bei Bedarf Qboxmail. OVHcloud dient dem Preisvergleich. Die Ergebnisse im vorhandenen E-Mail-Gateway festhalten. Endgültige Auswahl und Beschaffung erfordern die ausdrückliche Freigabe des Owners. Prüffall **PF-P8B-76** ist **GEPLANT**. |
| **Relevante Alternativen** | Den günstigsten Kandidaten ohne Funktionsprüfung auswählen oder jede optionale API zur Voraussetzung machen. |
| **Abgrenzungen** | Eine API für die automatisierte Postfachverwaltung ist Pflicht. Die Unterstützung einzelner Zusatzfunktionen über diese API ist gesondert zu prüfen. Die drei Bedienwege aus P8B.60 bleiben bestehen. Die Rangfolge ist keine Eignungszusage. |
| **Offene Details** | Vertragsbedingungen, Wiederverkauf, Kosten, Datenschutz, tatsächliche Schnittstellen und sämtliche Pflichtleistungen je Kandidat belegen. P9 prüft die technische Eignung, P12 Vertrag und Datenschutz und P13 die Wirtschaftlichkeit. |
| **Quelle** | [P8B.76](../concept/P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-77-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-77-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Bei drohendem oder dauerhaftem Ausfall des Postfachdienstes einen dokumentierten Wechselplan nutzen. Einen geeigneten Ersatzanbieter vorab identifizieren und dokumentieren. Zum Start bleibt nur ein Dienst aktiv. Keine kostenpflichtige parallele Infrastruktur vorhalten. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.77) |
| **Geltungsbereich** | Notfallplan für den internen Anbieterwechsel |
| **Grund** | Ein Dienst kann seinen Betrieb einstellen oder dauerhaft unzuverlässig werden. MAGICKS muss die Betroffenen informieren und auch ohne vollständigen Zugriff auf den bisherigen Dienst handlungsfähig bleiben. |
| **Konsequenz** | Das E-Mail-Gateway anbieterunabhängig planen. Sichere Exporte bei erkennbarem Risiko frühzeitig vorbereiten. Betroffene rechtzeitig informieren. Nur nach ausdrücklicher Owner-Freigabe wechseln. Postfächer, Aliasse und DNS-Konfigurationen im technisch und vertraglich möglichen Umfang übernehmen. Anschließend Versand, Empfang und Datenvollständigkeit prüfen. Prüffall **PF-P8B-77** ist **GEPLANT**. |
| **Relevante Alternativen** | Eine zweite bezahlte Mailplattform parallel betreiben, bei jeder API-Störung automatisch wechseln oder ungeprüft eine vollständige Rettung zusichern. |
| **Abgrenzungen** | Der interne Wechsel betrifft bereits betreute MAGICKS-Mail-Bestände. P8B.13 schließt den Umzugsservice für fremde Kundenpostfächer zum Marktstart weiterhin aus. Der Grok-Bot darf Risiken analysieren, Alternativen bewerten und den Wechsel vorbereiten. Ohne Datenzugriff ist keine vollständige Wiederherstellung garantiert. |
| **Offene Details** | Vor Anbieterwahl Ausstiegsrechte, Datenverfügbarkeit und Export prüfen. P9 und P12 klären berechtigte Übertragung, Zugriffsgrenzen, Abgleich und Löschung temporärer Daten. P13 prüft die Kosten. Anbieter, Wechsel und Betrieb bleiben unfreigegeben. |
| **Quelle** | [P8B.77](../concept/P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-78-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-78-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Für Systemmails der Plattform und für Kontaktformulare getrennte Versandwege vorsehen. Resend ist für beide der bevorzugte Versanddienst, vorbehaltlich der technischen und wirtschaftlichen Prüfung. Kundenpostfächer von MAGICKS Mail laufen über den separat auszuwählenden Postfachanbieter. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.78) |
| **Geltungsbereich** | Absender und Zustellung für Systemmails und Kontaktformulare |
| **Grund** | Absender, Antworten, Zustellfehler und Kosten müssen zum jeweiligen Zweck und zur zuständigen Website passen. Der Website-Betrieb braucht auch ohne verkaufte Kundenpostfächer funktionierende Versandwege. |
| **Konsequenz** | Für die vorgesehenen Versanddomains SPF, DKIM und DMARC einplanen. Erreichbare Antwortadressen über Reply-To verwenden. Zustellstatus und Fehlermeldungen zentral überwachen. Vorübergehende Fehler kontrolliert wiederholen und Doppelversand vermeiden. Versandkosten und Zustellquoten im Master Admin zeigen. Den künftigen Grok-Bot über auffällige Zustellprobleme informieren. Prüffall **PF-P8B-78** ist **GEPLANT**. |
| **Relevante Alternativen** | Systemmails, Formularnachrichten und Kundenkorrespondenz zusammenführen oder unter unverifizierten Besucheradressen versenden. |
| **Abgrenzungen** | P8.40 bleibt für Anzeigename, Antwortweg und die optionale verifizierte Kundendomain maßgeblich. Dieser Beschluss konkretisiert die bisherige P9-Vormerkung. Die Notfallkommunikation bei VPS-Ausfall nach P8.52 benötigt einen eigenen Nachweis. Keine DNS-Änderung, Buchung oder Testmail durch diesen Beschluss. |
| **Offene Details** | P9 und P10 prüfen getrennte Konfiguration, Zustellmeldungen, Verifizierung, Wiederanlauf und Auswertung. P11 und P11B prüfen Wiederholungen ohne erneute Abrechnung. P12 und P13 prüfen Datenschutz, Bedingungen, Zustellgrenzen und Kosten für beide Wege. |
| **Quelle** | [P8B.78](../concept/P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-79-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-79-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Vor dem Verkauf von MAGICKS Mail im Master Admin die zwölf Pflichtbereiche mit aktuellem Prüfstatus führen. Sinnvolle Qualitätsprüfungen automatisieren. Fehlt ein Pflichtnachweis, bleibt der Verkauf gesperrt. Ausschließlich der Owner erteilt die endgültige Produktionsfreigabe. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.79) |
| **Geltungsbereich** | Voraussetzungen für die Betriebsfreigabe von MAGICKS Mail |
| **Grund** | Das Website-Geschäft soll auch dann starten können, wenn das Zusatzprodukt MAGICKS Mail noch nicht verkaufsbereit ist. Dafür müssen die benötigten Systemmails und Kontaktformulare unabhängig funktionieren. |
| **Konsequenz** | Nachweise je Bereich auswerten. Optionale Funktionen können später nach gesonderter Prüfung freigeschaltet werden. Der künftige Grok-Bot darf den Stand auswerten und eine Freigabe empfehlen. Eine vollständige Checkliste ersetzt keine Owner-Entscheidung. Prüffall **PF-P8B-79** ist **GEPLANT**. |
| **Relevante Alternativen** | Beide Produkte gemeinsam blockieren oder das Zusatzprodukt nach dem letzten automatischen Prüfergebnis selbsttätig verkaufen. |
| **Abgrenzungen** | Die Erstbuchung aus P8B.11 gilt erst nach gesonderter Mailfreigabe. Die Website behält ihre eigenen Voraussetzungen. Eine betriebsbereite Website gibt weder MAGICKS Mail noch die spätere Einzelvermarktung an reine Mail-Neukunden frei. |
| **Offene Details** | P9 bis P13 liefern später die technischen, betrieblichen, kaufmännischen und rechtlichen Nachweise. Für keinen der zwölf Bereiche wird mit diesem Dokument ein erfolgreicher Produktivtest oder eine Freigabe behauptet. |
| **Quelle** | [P8B.79](../concept/P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## DEC-P8B-80-001

| Feld | Inhalt |
| --- | --- |
| **ID** | DEC-P8B-80-001 |
| **Status** | **BESCHLOSSEN** (Konzept) |
| **Entscheidung** | Die Konzeptplanung von MAGICKS Mail ist mit P8B.1 bis P8B.80 fachlich abgeschlossen. Alle 80 Beschlüsse sind einem Registereintrag und einem geplanten Prüffall zugeordnet. Die Nachweise für Umsetzung, Beschaffung und Betrieb bleiben offen. |
| **Datum** | 2027-01-02 (Zusammenführung P8B.80) |
| **Geltungsbereich** | Fachlicher Abschluss und Übergabe der offenen Nachweise |
| **Grund** | Ein gemeinsamer Abschlussstand hält fest, was entschieden ist, welche Abgrenzungen für Website und Mail gelten und welche Fragen später belegt werden müssen. |
| **Konsequenz** | Anbieteranforderungen, internen Notfallwechsel, getrennte Versandwege und die eigenständige Mailfreigabe mit dem Bestand abgleichen. Bisherige Nachweise erhalten und um die Abschlussgruppe ergänzen. Die Folgearbeiten für P9, P10, P11 bis P11C, P12 und P13 im Masterplan zuordnen. Prüffall **PF-P8B-80** ist **GEPLANT**. |
| **Relevante Alternativen** | Den Planungsabschluss bis zur Beschaffung verschieben oder die Dokumentationsprüfung als Produktivfreigabe behandeln. |
| **Abgrenzungen** | P8 bleibt mit 124 Punkten fachlich abgeschlossen. Zusammen umfassen P8 und P8B 204 Konzeptpunkte. Alle Produktprüffälle bleiben geplant. Keine Anbieterfestlegung, Beschaffung, Umsetzung, kostenpflichtigen Tests, Infrastrukturänderung, Verkaufs- oder Betriebsfreigabe. P9 startet nicht automatisch. |
| **Offene Details** | Die im Masterplan zugeordneten Folgeschritte, die offenen Nachweise und die zwölf Pflichtbereiche aus P8B.79 bleiben Gegenstand späterer freigegebener Arbeiten. Der Dokumentations-PR geht zunächst zur Owner-Prüfung. |
| **Quelle** | [P8B.80](../concept/P8B-MAGICKS-Mail.md#p8b80--fachlicher-abschluss-und-übergabe-der-offenen-nachweise) · [Prüffälle](../concept/P8B-MAGICKS-Mail.md#zuordnung-register-und-geplante-prüffälle) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## Pflege

Neue Beschlüsse: neue `DEC-…` ID, Datum, Quelle, ggf. `Ersetzt`-Verweis. Agenten ändern BESCHLOSSEN nur mit Owner-Auftrag ([AGENTS.md](../../AGENTS.md)).