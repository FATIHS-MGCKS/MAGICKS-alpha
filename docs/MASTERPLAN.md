# MAGICKS · Masterplan (Konzeptübersicht)

**Stand:** P0B–P7.20 · **P7A fachlich abgeschlossen** · **P7B.1–P7B.27** dokumentiert · **P8.1–P8.124** fachlich abgeschlossen · **P8B.1–P8B.60** Zwischenstand · **2027-01-02** · **zur Owner-Prüfung**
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
| **P4B** | Skills, KI-Teams, Test Studio, AI Center | **P4B.1–P4B.15** fachlich beschlossen; Umsetzung **OFFEN** |
| **P5** | Änderungen nach Bestellung & Vertragsende | **P5.1–P5.20** fachlich beschlossen; Umsetzung **OFFEN** |
| **P6** | KI-Rollen, Governance, Briefs, Not-Aus | **P6.1–P6.20** inkl. **P6.19.1** fachlich beschlossen; Umsetzung **OFFEN** |
| **P4C** | Kataloge & Integrationen | SPÄTER |
| **P7** | Modelle & Kostenvergleich | **P7.1–P7.20** dokumentiert, fachlich beschlossen (Konzept); Umsetzung **OFFEN** — [P7-Modelle-und-Kosten.md](concept/P7-Modelle-und-Kosten.md) |
| **P7A** | Evaluierung externer Kandidaten & Skills (Vorprüfung) | [P7A-Evaluierung.md](concept/P7A-Evaluierung.md): **P7A.9.1–9.22** + **P7A.10**–**P7A.14** beschlossen — Planung **abgeschlossen** |
| **P7B** | Benchmarking (Messung vor Produktionsbudgets) | Planung **P7B.1–P7B.27** dokumentiert ([P7B-Testlabor](concept/P7B-Testlabor.md)); **Ausführung** kostenpflichtiger Vergleiche **ausstehend** |
| **P8** | Hosting, Veröffentlichung, Domains, Deployment (inkl. Domain-Gateway) | Planung **P8.1–P8.124** fachlich abgeschlossen ([P8-Hosting-und-Domains](concept/P8-Hosting-und-Domains.md)) · Betrieb/Beschaffung **ausstehend** |
| **KI-Betriebsassistent** | [Persönlicher Assistent des Owners](#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) | Eigener künftiger Planungsworkstream gemäß [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent). Der Grok-Bot nutzt später freigegebene Ist-Werte aus [P8.113](concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) und [P8.114](concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit). Umsetzung später. |
| **Kontosicherheit** | [Authentifizierung und Kontosicherheit](#authentifizierung-und-kontosicherheit) | Eigener Planungsworkstream für Zwei-Faktor-Authentifizierung und sichere Wiederherstellung nach P0B.4 und [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website). |
| **P8B** | E-Mail-Gateway · MAGICKS Mail | [P8B.1–P8B.60](concept/P8B-MAGICKS-Mail.md) fachlich beschlossen, Planung läuft. Anbieterfestlegung, Beschaffung und Umsetzung ausstehend. |
| **P9** | Backend, Daten, Hintergrundbetrieb | Planung |
| **P10** | Master Admin & Kundenportal (inkl. Hilfe) | Planung |
| **P10B** | Kundenmanagement / CRM | Planung |
| **P11** | Billing & Zahlungsmanagement | Planung · Vorauszahlung für Domains und Website-Mietbeginn getrennt behandeln ([P8.3](concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.16](concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus)) |
| **P11B** | Rechnungen, Gutschriften, Mahnwesen | Planung · Gutschriften, Erstattungen und Zahlungsverzug prüfen ([P8.16](concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus), [P8.21](concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz)) |
| **P11C** | Vertrag & Abonnement | Planung · Wirksame Laufzeiten, Kündigungswahl und Verlängerung abgleichen ([P8.15](concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website)–[P8.18](concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust)) |
| **P12** | Datenschutz / Recht / Sicherheit | Planung · Kopiererkennung, Vertragsfolgen und Löschkonzept prüfen ([P8.12](concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite), [P8.17](concept/P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung), [P8.27](concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs--und-aufbewahrungsintervalle)) |
| **P12B** | Rechtstexte | Planung — siehe unten |
| **P13–P16** | siehe Roadmap unten | SPÄTER / teilweise Planung |

**Nächster Gesprächspunkt** ist die Owner-Prüfung des Zwischenstands [MAGICKS Mail](concept/P8B-MAGICKS-Mail.md). Der [fachliche P8-Abschluss](#abschlussabgleich-p8) ist mit PR #23 übernommen. P8B bleibt offen.
**Nicht automatisch starten:** **P7B-Ausführung**, Implementierung, Beschaffung, Deploy, **P9**, den Workstream zur Kontosicherheit, MAGICKS Insights oder den KI-Betriebsassistenten ohne gesonderte Owner-Freigabe.

## Dokumentenindex

| Dokument | Inhalt |
| --- | --- |
| [foundation/GRUNDLAGEN.md](foundation/GRUNDLAGEN.md) | P0B.1–P0B.16 · 35 ARCH-Prinzipien |
| [concept/P0-Bestand.md](concept/P0-Bestand.md) | Trennung Altbestand, Auditgrenzen |
| [concept/P1-Produkt.md](concept/P1-Produkt.md) | P1.1–P1.10 |
| [concept/P2-Pricebook.md](concept/P2-Pricebook.md) | P2.1–P2.12 |
| [concept/P3-Kundenreise.md](concept/P3-Kundenreise.md) | P3.1–P3.13 |
| [concept/P4-Website-Engine.md](concept/P4-Website-Engine.md) | P4.1–P4.13 |
| [concept/P4B-Skills.md](concept/P4B-Skills.md) | P4B.1–P4B.15 inkl. Prüffälle PF-P4B |
| [concept/P5-Aenderungen.md](concept/P5-Aenderungen.md) | P5.1–P5.20 inkl. Prüffälle PF-P5 |
| [concept/P6-KI-Rollen.md](concept/P6-KI-Rollen.md) | P6.1–P6.20 inkl. P6.19.1, P7A.1–14, PF-P6 |
| [concept/P7-Modelle-und-Kosten.md](concept/P7-Modelle-und-Kosten.md) | P7.1–P7.20 inkl. 15 Leitprinzipien, PF-P7 |
| [concept/P7A-Evaluierung.md](concept/P7A-Evaluierung.md) | P7A.1–P7A.8, P7A.9 (22), P7A.10–P7A.14 (Empfohlene Tests, Stilberatung), Inventar 01–53 plus Z, PF-P7A |
| [concept/P7B-Testlabor.md](concept/P7B-Testlabor.md) | P7B.1–P7B.27 Testlabor, Wirtschaftlichkeit, Ergebnisse & Empfehlungen, PF-P7B-01–27 |
| [concept/P8-Hosting-und-Domains.md](concept/P8-Hosting-und-Domains.md) | P8.1–P8.124 Hosting, Domain-Gateway, Veröffentlichung, Monitoring, Backups, Notbetrieb, Kontaktformulare, Wartung, Verfügbarkeit, Störungsprüfung, Selbstheilung, Alarmierung, Laststeuerung, Medienspeicher, Uploads, Medienpakete, Abrechnung, Benutzerzugänge, private Anhänge und Aufträge, Ausbau, Ausfallvorsorge, Hauptbenutzerwechsel, PF-P8-01–124 |
| [concept/P8B-MAGICKS-Mail.md](concept/P8B-MAGICKS-Mail.md) | P8B.1–P8B.60 · Kundenpostfächer und Mailverträge · PF-P8B-01–60 |
| [decisions/REGISTER.md](decisions/REGISTER.md) | Entscheidungsregister |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | Offene Fragen |
| [admin/HILFE.md](admin/HILFE.md) | Master-Admin-Hilfe (Entwurf, gehört zu **P10**) |

## P7A · Evaluierung (Planung, vor P7B)

**Primärdokument:** [P7A-Evaluierung.md](concept/P7A-Evaluierung.md) · Einplanung [P6.18](concept/P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen)

**Fortschritt (29.12.2026):** P7A.1–P7A.8 dokumentiert; **P7A.9.1–P7A.9.22** **beschlossen**; **P7A.10**–**P7A.14** **beschlossen** — u. a. [DEC-P7A-14-001](decisions/REGISTER.md#dec-p7a-14-001) … **DEC-P7A-14-014** (Testkandidaten, fünf freiwillige Stufen, drei Praxistests); Audit 01–04 erhalten. **P7A** Planung fachlich **abgeschlossen**.

**Nächster Gesprächspunkt:** [P7B](concept/P7B-Testlabor.md) (dokumentiert) — Owner-Prüfung; **keine** automatische Testausführung.

## MAGICKS Insights (Planungsworkstream)

**Status:** **OFFEN** · **nicht gestartet** (eigenständige Einplanung, **keine** neue Hauptphase)

**Verankerung:** [P3.13](concept/P3-Kundenreise.md#p313--betreuung-insights-und-zusatzangebote) · [P4.10](concept/P4-Website-Engine.md#p410--seo-und-geo-grundausstattung) · [P7A.9.11](concept/P7A-Evaluierung.md#p7a911--seo-geo-ersterstellung-und-insights) · **DEC-P7A-9-11-001**

**Zweck (später ausarbeiten):** Monatsprodukt getrennt von Erstellung und Grundpaket — Einplanung **beschlossen**, Detailplanung **OFFEN**. P3.13-Startwert (14,90 € netto/Monat), monatliche Kündbarkeit, Bericht in Portal und E-Mail, priorisierte Vorschläge und ehrliche Kennzeichnung fehlender Vergleichswerte bleiben. **Quartalsweise interne Potenzialprüfung**, technische Betriebshinweise und Vertrieb **getrennt**. Vertriebsfreigaben, Sperrfristen, zentraler Schalter und Kundenbestätigung für kostenpflichtige Folgearbeiten unverändert.

**Offene Planungsaufgaben** (keine Leistungsversprechen):

1. Welche Fragen soll ein Kunde am Bericht beantworten können — und welche Daten braucht nur MAGICKS intern (Qualität, Kosten, Betrieb)?
2. Pro vorgeschlagener Metrik: Definition, Quelle, Einheit, Zeitraum, Vergleichsbasis, Aktualität, regionale/sprachliche Zuordnung, Gerätebezug und Berechnungsweg; Schätzung vs. tatsächliches Nutzungsverhalten sichtbar trennen.
3. Besucherentwicklung, Kontaktinteraktionen, Monatsvergleich, Suchleistung und technische Leistung konkretisieren (z. B. gesendete Anfragen vs. bloße Kontaktklicks; keine ungeprüfte Umsatzdeutung).
4. Zugriffsrechte, Zweck, Datenminimierung, Einwilligung soweit nötig, Aufbewahrung, Löschung und Anzeigebedingungen je Quelle; fehlende Berechtigung, fehlende Daten, kleine Stichprobe und echten Nullwert unterscheidbar machen.
5. Auswahl und Darstellung der Kundenkennzahlen, Handlungsempfehlungen, Priorisierung, Unsicherheit, verständliche Erläuterungen und Auslieferung; interne Informationen und Rohdaten getrennt; keine willkürlichen Schwellen oder pauschalen Rankingversprechen.
6. Kosten je Bericht, Wiederverwendung, Aktualisierungsintervalle, Messqualität, Ausfälle, Ertrag und Abnahmekriterien planen; Messanbieter, Endpunkte, endgültige Messgrößen und Grenzwerte **offen** — keine Lizenz- oder Betriebsfreigabe durch diese Planung.

**Grund-Besucherstatistik** ist in [P7A.9.12](concept/P7A-Evaluierung.md#p7a912--besucherstatistik) beschlossen; der **Insights**-Workstream bleibt **separat** (Add-on, sechs Planungsaufgaben).

## P7B · Benchmarking (Planung)

**Primärdokument:** [P7B-Testlabor.md](concept/P7B-Testlabor.md) · Register [DEC-P7B-1-001](decisions/REGISTER.md#dec-p7b-1-001) … [DEC-P7B-27-001](decisions/REGISTER.md#dec-p7b-27-001) · **PF-P7B-01**–**27** **GEPLANT**

**Fortschritt (30.12.2026):** **P7B.1–P7B.27** dokumentiert (Bewertung, Kosten, MIA, Content-Vergleich **OQ-24**, Bild, Vorschau, Developer, QA, Übersetzung, Ausfälle **ohne eigene Simulatoroberfläche**, Praxistests, Änderungen, Wirtschaftlichkeit, **Ergebnisse & Empfehlungen**). **Praktische Vergleiche und kostenpflichtige Läufe ausstehend** — gesonderte Testbudget-Freigabe. **P7B-Gesamtphase nicht abgeschlossen.**

**Zweck:** Tatsächlichen Aufwand messen, **bevor** Produktionsbudgets final festgelegt werden ([P0B.13](foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung)). **Nach P7A** und Modellgespräch **P7**.

Beratung, Recherche, Art Direction, Bildvorschau-Varianten, Text, Programmierung, Responsive, QA, Wiederholungen, Änderungen und Übersetzungen **getrennt** betrachten. Modell, Qualität, Kosten, Zeit, Fehlläufe, Ausreißer und Gesamtkosten je gewonnenem Kunden.

**PLANWERT:** 10 / 30 / 50 / 100 Websites als unverbindliche Teststufen (Technik, Modelle, Branchen, Wirtschaftlichkeit). Weder Gesamtumfang noch Ausgaben freigegeben. Höhere Testbudgets sind **UNBESTÄTIGTE VORSCHLÄGE** — keine Testfreigabe aus diesem Stand.

Die [fünf empfohlenen Stufen](concept/P7A-Evaluierung.md#p7a1414--testumfang-und-reihenfolge) reichen von kostenfreien Prüfungen und Simulationen über gezielte Modell- und Skillvergleiche zu drei fiktiven Projekten, bei Bedarf insgesamt zehn und optional insgesamt 30, 50 oder 100 Websites. Vergleichbare Projekte werden einmal mitgezählt. Bei drei geeigneten Projekten fehlen für die Zehnerstufe noch sieben, bei zwei geeigneten noch acht. Wiederholungen erhöhen die Zahl nicht. Jede Erweiterung erfordert eine eigene Entscheidung. Kein automatischer Teststart oder Wechsel in die Produktion.

**Aus P4B beschlossene P7B-Bezüge:** externe Skills Wirtschaftlichkeit ([P4B.3](concept/P4B-Skills.md#p4b3--externe-skills)); Native/Extended/Custom-Vergleich ([P4B.4](concept/P4B-Skills.md)); Art-Direction-Modellmix ([P4B.7](concept/P4B-Skills.md)); mehrstufige QA-Kosten ([P4B.8](concept/P4B-Skills.md)); Korrekturgrenzen als **Planwerte** ([P4B.9](concept/P4B-Skills.md)); **MAGICKS Test Studio** Architektur und Methodik ([P4B.12](concept/P4B-Skills.md)); Budgetverteilungsbeispiel **nicht** als Produktion ([P4B.15](concept/P4B-Skills.md)). **Aus P5:** Fair-Use-Zahlen, Post-Order-Runden, Ruhe-Fristen, Treuestaffel Redesign — **Planwerte**, Kalibrierung P7B. Kostenpflichtige Testläufe und API-Aufrufe: **gesonderte Owner-Freigabe** — nicht durch Doku-PR.

**Aus P7A.12 beschlossene P7B-Vergleiche (geplant, Ausführung ausstehend):** MIA-Beratung ([P7A.12.1](concept/P7A-Evaluierung.md#p7a121--mia), [P7B.9](concept/P7B-Testlabor.md#p7b9--drei-gesprächsarten-für-mia)); Art Direction ([P7A.12.2](concept/P7A-Evaluierung.md#p7a122--art-director), [P7B.13](concept/P7B-Testlabor.md#p7b13--art-direction-und-vielfalt)); Content-Funktion ([P7A.12.3](concept/P7A-Evaluierung.md#p7a123--content-funktion), [P7B.14](concept/P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte), [OQ-24](#oq-24--content-specialist)).

### OQ-24 · Content Specialist

**P7B.14 · Vergleich ausstehend · Rollenentscheidung offen.** Wer schreibt die Website-Texte? Bis zur Entscheidung gelten [vier feste Rollen](concept/P6-KI-Rollen.md#p61--organisation). Der Art Director verantwortet weiterhin den [Content Brief](concept/P6-KI-Rollen.md#p67--content-fähigkeiten-und-content-brief). Eine fünfte Rolle ist zunächst nur für den Vergleich im Testlabor vorgesehen.

- **A** – Art Director und Website Developer teilen sich die Textarbeit.
- **B** – Ein Content Specialist schreibt die Texte bei jedem Projekt.
- **C** – Derselbe Content Specialist wird je nach Umfang und Komplexität zugeschaltet. C ist der bisher bevorzugte Testkandidat. Die Auswahl für den Produktivbetrieb bleibt offen.

**Als Nächstes** im [Testlabor](concept/P4B-Skills.md#oq-24--wer-schreibt-die-website-texte) die [drei Varianten](concept/P7A-Evaluierung.md#p7a146--content-specialist) vergleichen. Ergebnisse und Empfehlung vorlegen. Der Owner entscheidet anschließend ausdrücklich über A, B oder C. Ein abgeschlossener oder übersprungener Test lässt [OQ-24](OPEN-QUESTIONS.md) offen.

**Nach der Auswahl** einen gesonderten Dokumentationsauftrag für die gesamte Architektur einplanen. P4, P4B, P6, P7, P7A und P7B auf betroffene Aussagen prüfen. Rollen, Skills, Rechte, Übergaben, Playbooks einschließlich Schritt 6 und 11, Modelle, Kosten, AI Center, Hilfe, Prüffälle und Masterplan konsistent abgleichen. Nur betroffene Festlegungen ändern, Ersetzungen im Entscheidungsregister nachvollziehbar kennzeichnen und die Auswahl mit OQ-24 verknüpfen. Die Aktivierung bleibt ein eigener Schritt.

## P8 · Hosting, Veröffentlichung, Domains, Deployment (Planung)

**Primärdokument:** [P8-Hosting-und-Domains.md](concept/P8-Hosting-und-Domains.md) · Register [DEC-P8-1-001](decisions/REGISTER.md#dec-p8-1-001) … [DEC-P8-124-001](decisions/REGISTER.md#dec-p8-124-001) · **PF-P8-01**–**124** **GEPLANT**

**P8.1–P8.124 fachlich abgeschlossen** (2027-01-01, PR #23). Auf PR #22 mit P8.1–P8.112 folgten zwölf Entscheidungen von [P8.113](concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) bis [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website). Die einfache Benutzerverwaltung bleibt bestehen. Alle Prüffälle sind geplant. Dieser Abschluss erteilt keine Freigabe für Implementierung, Beschaffung, Deploy oder Betrieb.

**Startrichtung (Konzept):** Eigener **Hostinger-VPS** für MAGICKS (SYNQDRIVE-KVM ausgeschlossen, [DEC-P0-001](decisions/REGISTER.md#dec-p0-001)); gemeinsamer Webserver mit **strikt getrennten Kundenprojekten** und isolierter KI-Erstellung ([P8.2](concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), Nachweise [P7A.9.22](concept/P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers)). **Versionsbasierte Veröffentlichung**, Rückkehr zum letzten sicheren Stand, **einmaliger Mietbeginn** bei erster erfolgreicher Live-Schaltung ([P8.3](concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), P3.12, P4.12).

**Domain-Gateway:** Zentraler Dienst mit **INWX** (bevorzugt) und **Openprovider** ab Start ([P8.4](concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway)–[P8.6](concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung)). Drei Wege: **Neuregistrierung**, **externe Verbindung ohne Transfer**, **freiwilliger Transfer** ([P8.13](concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden)–[P8.14](concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer)). Master Admin **Masterdaten → Domain-Gateway** mit fünf Bedienbereichen ([P8.7](concept/P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway)) — UI in **P10**.

**Preise & Verträge:** Inklusivdomain, Budgets und Standardendungen in P2/P8 ([P8.8](concept/P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen)–[P8.10](concept/P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag)); jährliche Zusatzdomain **39,90 €** und eigenständige Verwaltung **79,90 €** im Voraus ([P8.16](concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus)) — **kein** monatliches 1,90 €-Modell mehr. Kündigung, Restlaufzeit und Verlängerung ([P8.15](concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website)–[P8.19](concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall)) — Abrechnungsdetails **P11**. [P8.115](concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) präzisiert die notwendige Überbrückung. Für DNS und Kundenbefugnisse gelten [P8.116](concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer).

**Betrieb:** Lokale **Prometheus/Grafana**-Überwachung auf dem VPS; **Grafana Cloud Free zurückgestellt** ([P8.24](concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung)) — Die unabhängige Außenüberwachung aus [P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) ist vor Produktion vorgesehen. Der Ausfallnachweis steht aus. **Restic** mit separat geplanter Hetzner Storage Box BX11 ([P8.26](concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic)), konfigurierbare Intervalle und drei unabhängige Aufbewahrungsfristen ([P8.25](concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung)–[P8.27](concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs--und-aufbewahrungsintervalle)). Wiederanlauf-Ziele **2/4/8 h** als **interne Planwerte**, nicht garantiert ([P8.28](concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf)).

**Einführung und Ausbau.** Entwicklung und interne Tests beginnen mit einem eigenen VPS und lokalen Medien. **Zum Produktionsstart** beschafft der Owner zusätzlich den externen S3-kompatiblen Objektspeicher für Betriebsmedien nach [P8.75](concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung). Die verschlüsselte unabhängige Sicherung nach [P8.26](concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) bleibt separat erforderlich. R2 ist bevorzugt, Cloudflare CDN Free für öffentliche Medien unter media.magicks.de vorgesehen. Vor Betrieb die Eignung nach [P8.76](concept/P8-Hosting-und-Domains.md#p876--auslieferung-von-bildern-und-medien) nachweisen. Spätere Optionen sind Cloudflare for SaaS für Kundendomains, ein separater Entwicklungs- und Test-VPS, einzelne Hostingwechsel, ein eigener PostgreSQL-VPS und Redundanz ([P8.1](concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P7A.11.4](concept/P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau)).

**Schutz vor Datenverlust und Notbetrieb** ([P8.29](concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) bis [P8.34](concept/P8-Hosting-und-Domains.md#p834--kundeninformation-bei-störungen))

Interne Tests starten auf einem eigenen MAGICKS-VPS mit simulierten Sicherungen. Unmittelbar vor Produktion sind ein externes Sicherungsziel und der praktische Wiederherstellungsnachweis vorgesehen. Die internen Ziele beim Verlust des VPS betragen 0 Minuten für bestätigte Projektdateien und Live-Stände samt Zuordnung, 15 Minuten für Konten, Bestellungen, Anfragen und Änderungen sowie 24 Stunden für Statistiken und unkritische Protokolle. Zahlungen und Domainvorgänge mit dem Anbieter abgleichen. Der tatsächliche Sicherungsrückstand steuert Warnungen und Einschränkungen. Den Owner alarmieren und Kunden entsprechend der Auswirkung informieren. Die automatische Rückkehr nach fünf erfolgreichen Prüfungen betrifft nur eine Störung der externen Sicherung. Beim vollständigen Serverausfall gilt [P8.28](concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf). Messbeginn und Proben stehen in [P8.121](concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) und [P8.122](concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben).

**Kontaktformulare auf Kundenwebsites** ([P8.35](concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.43](concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge))

ONE, BUSINESS und PRO enthalten Weiterleitung, optionale verifizierte Ersatzadresse und Spam-Schutz. Bestätigungsmail an den Besucher und Anhänge sind je Formular zunächst ausgeschaltet. Die Grenzen der Anhänge stehen in [P2.2](concept/P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen). Erfolgreiche Übergabe an den Maildienst für das Unternehmen löst sofort die Löschung des Nachrichtentextes und den Beginn der siebentägigen Abruffrist für Anhänge aus. Bei endgültigem Fehlschlag ohne Übergabe gilt die Grenze von 72 Stunden ab Eingang. Beide Fristen sind konfigurierbare Startwerte. P12 prüft Datenverarbeitung, sensible Inhalte, Löschung und Wiederherstellung. Es gibt kein dauerhaftes Nachrichtenarchiv im Grundangebot. [P8.123](concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) regelt den unklaren Ausgang bei Fristende und die einmalige letzte Warnung.

**Ergänzung zu Dateianhängen** ([P8.44](concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) bis [P8.48](concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen))

Bei passender Portalberechtigung erfolgt der direkte Abruf. Andernfalls geht ein Einmalcode an die für die Anfrage tatsächlich verwendete autorisierte Empfängeradresse. Der Abruf erfordert keinen zusätzlichen Portalplatz. Der Master Admin begrenzt die Dateiformate, Kunden wählen je Formular. Fehlerhafte Dateien einzeln behandeln. Ohne die betroffene Datei nur nach bewusster Bestätigung versenden. Ungesendete Dateien beim Entfernen oder Abbruch sofort und nach anfangs 60 Minuten Inaktivität automatisch löschen. Kein reguläres Backup dieser temporären Dateien. Gesamtgrenzen je Paket anhand von Messwerten bestimmen. Bei kritischer Speicherbelegung neue Anhänge begrenzen und die reine Textanfrage nach Möglichkeit erhalten.

**Meldungen und Wartung** ([P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) bis [P8.54](concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung))

- Lokal nach [P8.24](concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung) überwachen. Vor Produktion den unabhängigen Alarmweg einrichten und prüfen. HetrixTools ist bevorzugter Kandidat, UptimeRobot die Alternative. Für den Owner E-Mail und SMS gemäß [P8.50](concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) und [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) vorsehen. Telegram bleibt zurückgestellt. Den direkten Notfallalarm unabhängig von KI und VPS nachweisen. [P8.118](concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) bis [P8.120](concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) legen die Stufen und Erinnerungen fest. Die tatsächliche unabhängige Zustellung, Kosten und Quittierung sind nachzuweisen.
- Kunden bei fortbestehendem Ausfall gestaffelt informieren. Startwerte sind 5 Minuten für den Portalhinweis, 15 Minuten für die E-Mail, 60 Minuten für das erste Update und danach 2 Stunden zwischen weiteren Updates. Nach Behebung entwarnen. Gemäß [P8.51](concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) ab zuverlässig belegtem Ausfallbeginn zählen, sonst ab Bestätigung. Bei Bestätigung fällige Stufen zusammenfassen und eine bereits fällige Mail sofort einmal senden. Intern sofort nach Bestätigung alarmieren.
- Beim Ausfall des VPS einen unabhängigen Dienst auf Abruf mit minimaler Empfängerzuordnung und Versandabgleich vorsehen. Cloudflare Workers und Resend sind Prüfkandidaten. Die öffentliche Statusseite unter status.magicks.de unabhängig betreiben und von den privaten Projektansichten trennen.
- Wartung zeitlich flexibel planen, bei erwarteten Einschränkungen möglichst 48 Stunden im Voraus informieren. Dringende Sicherheitsupdates bleiben möglich. Überschreitungen lösen den Störungsprozess aus.

**Verfügbarkeit und laufende Prüfungen** ([P8.55](concept/P8-Hosting-und-Domains.md#p855--internes-verfügbarkeitsziel-für-kundenwebsites) bis [P8.58](concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen))

Für Kundenwebsites gelten 99,9 % über die letzten 365 Tage als internes Ziel. Zum Start keine vertragliche Prozentgarantie. Zusätzliche Ansichten über 24 Stunden, 7, 30 und 90 Tage, frühestens ab Veröffentlichung. Tatsächliche Gesamtverfügbarkeit inklusive Wartung zeigen, Wartung und ungeplante Ausfälle getrennt erfassen. Teilstörungen und Messlücken ausweisen. Die sechs Betriebszustände aus [P8.57](concept/P8-Hosting-und-Domains.md#p857--betriebszustände-und-teilstörungen) gelten auch für die Statusansichten.

Die Plattform, das Backend und eine Referenzwebsite werden im Konzept extern je Minute geprüft. **Einzelne Kundenwebsites starten bei 30 Minuten**, lokal über Prometheus und Blackbox Exporter einschließlich Antwortzeit. Kürzere Prüfintervalle bei Auffälligkeiten, anschließend zurück zum Normalwert. Umfangreiche Prüfungen sind ereignisbezogen oder manuell. Keine routinemäßigen Browser-Volltests. Die unabhängige Freigabeprüfung bleibt Pflicht.

**Störungen erkennen und beheben** ([P8.59](concept/P8-Hosting-und-Domains.md#p859--fehlalarme-und-ausfallbestätigung) bis [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent))

- **Verdacht und Bestätigung.** Nach 30 Sekunden lokal nachprüfen, bei erneutem Fehler extern gegenprüfen, bei Unklarheit nach 90 Sekunden erneut prüfen. Fehlt die externe Einzelprüfung, mehrere aussagekräftige interne Befunde nach [P8.62](concept/P8-Hosting-und-Domains.md#p862--interne-ersatzprüfung-bei-fehlender-externer-gegenprüfung) verwenden. Widersprüche intern melden.
- **Prüftakt und Entwarnung.** Nach Bestätigung 15 Minuten lang minütlich prüfen, danach alle 5 Minuten. Nach dem ersten Erfolg 60 Sekunden später erneut prüfen. Erst dann schließen, zuvor Informierte einmal entwarnen und zum Normalintervall zurückkehren. Bei erneutem Fehler die ursprünglichen Fristen beibehalten.
- **Stabilität und Daten.** Ab drei bestätigten Ausfällen innerhalb von 60 Minuten warnen. Zeiten einzeln zählen. Betriebssignale gemäß [P8.64](concept/P8-Hosting-und-Domains.md#p864--ereignisbasierte-fehlererkennung-zwischen-prüfungen) gezielt prüfen und Messdaten nach [P8.65](concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) gestaffelt aufbewahren. Messlücken erhalten.
- **Selbstheilung.** Zum Start höchstens ein vorab freigegebener automatischer Reparaturversuch je Störung nach [P8.66](concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung). Das Backend kontrolliert die Ausführung und protokolliert das Ergebnis. Bei Fehlschlag sofort eskalieren. Die Regeln gelten ohne KI.

Die genannten Zeiten und Schwellen sind konfigurierbare Startwerte. Die Pflichten zur Freigabe und unabhängigen Alarmierung bleiben bestehen.

**Betrieb und Medien von [P8.68](concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) bis [P8.82](concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung)**

- Je Störung höchstens ein automatischer Reparaturversuch. Für denselben Dienst zusätzlich nur ein automatischer Neustart in 60 Minuten. Die unabhängige Überwachung erhält alle 60 Sekunden ein Lebenszeichen und alarmiert nach drei Aussetzern. Intern jeden fälligen Prüflauf abgleichen. Diese Zeiten und Grenzen sind Startwerte nach [P8.68](concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) und [P8.69](concept/P8-Hosting-und-Domains.md#p869--überwachung-der-überwachung).
- CPU, RAM und Antwortzeiten gemeinsam bewerten. Nach [P8.70](concept/P8-Hosting-und-Domains.md#p870--dynamisches-ressourcenmanagement) und [P8.71](concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) zuerst nachrangige Aufgaben verschieben und die Last einzelner Projekte gezielt begrenzen. Nach Erholung schrittweise fortsetzen.
- Dateien nach [P8.72](concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) versionieren, Bilder gemäß [P8.73](concept/P8-Hosting-und-Domains.md#p873--automatische-bildoptimierung) passend ausgeben und nach [P8.74](concept/P8-Hosting-und-Domains.md#p874--automatische-speicherbereinigung) ungenutzte Varianten erst nach der Schutzfrist bereinigen. [P8.75](concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung) bis [P8.77](concept/P8-Hosting-und-Domains.md#p877--mandantentrennung-im-objektspeicher) trennen den operativen Speicher, die öffentliche Auslieferung und private Projektbereiche.
- Wichtige freigegebene Medien nach [P8.78](concept/P8-Hosting-und-Domains.md#p878--intelligenter-medien-notbetrieb) auf dem VPS für Störungen vorhalten. Vor dem Versionswechsel gemäß [P8.79](concept/P8-Hosting-und-Domains.md#p879--ereignisbasierte-synchronisierung) synchronisieren, Entzug durchsetzen und täglich abgleichen.
- Bei Ausfall des Objektspeichers den verschlüsselten Puffer gemäß [P8.80](concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) einsetzen. Endgültige Bestätigung erst nach geprüfter Speicherung und unabhängiger Sicherung gemäß [P8.29](concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele). Abgebrochene Übertragungen nach [P8.81](concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads) fortsetzen und vor Medienänderungen die betroffenen Verwendungen nach [P8.82](concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung) anzeigen.

**Mediathek, Kontingente und Abrechnung von [P8.83](concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen) bis [P8.97](concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen)**

- Bei parallelen Änderungen nur die betroffene Auswahl klären. Gelöschte Medien zunächst 30 Tage im Papierkorb halten und nur privat zurückholen. Die Frist der ungenutzten Varianten bleibt unabhängig. Siehe [P8.83](concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen) und [P8.84](concept/P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien).
- Nach [P8.85](concept/P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) und [P8.92](concept/P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents) Originale einschließlich Papierkorb einmal pro Website auf den Speicher anrechnen. Nur veröffentlichte unterschiedliche Bilder belegen Bildplätze. Ausschließlich historische Bilder und technische Kopien zählen bei beiden Grenzen nicht.
- [P8.86](concept/P8-Hosting-und-Domains.md#p886--speicherwarnungen-und-speichergrenzen) warnt zunächst bei 80 % und 95 % und begrenzt zusätzliche Uploads bei 100 %. [P8.89](concept/P8-Hosting-und-Domains.md#p889--inklusivspeicher-der-website-tarife) sieht 1 GB, 5 GB und 25 GB für ONE, BUSINESS und PRO vor. Die fünf kombinierbaren Medienpakete nach [P8.87](concept/P8-Hosting-und-Domains.md#p887--kostenpflichtige-speichererweiterungen) und [P8.88](concept/P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete) stehen im [Pricebook](concept/P2-Pricebook.md#p25--zusatzleistungen).
- Bei Überschreitung nach Verkleinerung ab Wirksamkeit zunächst 30 Tage Übergang und danach Eskalation vorsehen. Nach [P8.90](concept/P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](concept/P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente) bleiben laufende Websites, Formulare, Bereinigung und Textpflege geschützt.
- Vor Sammeluploads Inhalte auf Duplikate prüfen, den Kunden entscheiden lassen und benötigten Platz reservieren. Übertragungen und Bestätigungen nach [P8.80](concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) und [P8.81](concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads) abgleichen. Siehe [P8.93](concept/P8-Hosting-und-Domains.md#p893--speicherreservierung-bei-parallelen-uploads) bis [P8.95](concept/P8-Hosting-und-Domains.md#p895--erkennung-doppelter-dateien).
- Das Backend ermittelt die günstigste passende Paketkombination nach [P8.96](concept/P8-Hosting-und-Domains.md#p896--empfehlung-der-günstigsten-passenden-medienpakete). MIA erklärt die Auswahl. Nach Bestätigung durch den Hauptbenutzer und erfolgreicher Buchung Erweiterungen sofort freischalten und nach [P8.97](concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen) anteilig abrechnen. Keine automatische kostenpflichtige Buchung.

**Für P11 bis P11C offen.** Zeitbasis, Rundung, Abrechnung mehrerer Wechsel, Jahreszahlung und Pause klären. Weitere Maßnahmen nach dauerhaft ungelöster Überschreitung mit P12 abstimmen. Die wirtschaftliche Bewertung der Planwerte bleibt P13 vorbehalten.

**Freischaltung, Benutzer und private MIA-Gespräche von [P8.98](concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) bis [P8.112](concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern)**

- **Medienpakete.** Beide Kontingente gemeinsam bereitstellen und den Aufpreis erst ab tatsächlicher Nutzbarkeit ansetzen. [P8.98](concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) und [P8.99](concept/P8-Hosting-und-Domains.md#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung) regeln Verzögerung, Wiederholung, Storno und Rechnungskorrektur. [P8.100](concept/P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) schützt geräteübergreifend vor versehentlichen Mehrfachbuchungen.
- **MAGICKS übernimmt die Komplexität.** Jede neue Funktion auf Entlastung der Kunden prüfen. Die fünf früheren Kundenrollen in [P0B.6](foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) sind durch [P8.101](concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) ersetzt. Ein Hauptbenutzer, weitere Benutzer mit festen Befugnissen und ein gemeinsamer Veröffentlichungsmodus nach [P8.102](concept/P8-Hosting-und-Domains.md#p8102--veröffentlichung-bei-mehreren-benutzern). Der Hauptbenutzer bestätigt Kosten und notwendige manuelle Veröffentlichungen gesondert.
- **Benutzerplätze.** [P8.103](concept/P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen) bis [P8.105](concept/P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) regeln Austausch, Entfernung und Aktivierung. Der Zugriff endet sofort, die Zahl bezahlter Plätze sinkt bei Wegfall des Bedarfs zum Periodenende. Vor Einladung Kosten bestätigen, erst bei Aktivierung eines neu benötigten Platzes anteilig abrechnen. Die Werte nach [P2.12](concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) gelten weiterhin.
- **Persönlicher Kontext.** [P8.106](concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) bis [P8.109](concept/P8-Hosting-und-Domains.md#p8109--einmalige-speicheranrechnung-für-chat-anhänge) trennen Websites, persönliche Gespräche, private Quellen und gemeinsame Aufträge. Pro Website jedes Original einmal anrechnen. Die Übersicht enthält private Mengen nur zusammengefasst.
- **Entzug und Löschung.** [P8.110](concept/P8-Hosting-und-Domains.md#p8110--private-anhänge-nach-entzug-des-website-zugangs) bis [P8.112](concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) trennen private Anhänge, persönliche Gesprächsverläufe und für Aufträge gesicherte Angaben. P12 prüft insbesondere Fristen, Löschsperren, Aufbewahrung und Sicherungen. P11 bis P11C klären anteilige Aktivierung, Fehlberechnungen und Sonderperioden.

### Abschlussabgleich P8

Alle 124 Abschnitte haben je eine Entscheidung und einen geplanten Prüffall. Die folgende Übersicht ordnet die noch ausstehenden Nachweise zu. Sie ersetzt weder die Fachregeln noch die [Liste der offenen Nachweise](OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl).

| Umfang | Ergebnis des fachlichen Abgleichs | Was vor Einsatz zu prüfen ist |
| --- | --- | --- |
| [P8.1](concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) bis [P8.3](concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) | Eigener VPS, isolierte Erstellung, geprüfte Live-Schaltung und einmaliger Mietbeginn | P9/P14 prüfen Last, Isolation und Rückkehr zur sicheren Version. P11 prüft Abrechnung. |
| [P8.4](concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) bis [P8.23](concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung) | Domain-Gateway, Kundenrechte, Preise, Laufzeiten, DNS und HTTPS | P8B prüft Mailabhängigkeiten. P11–P12B klären Verträge und Folgen je Anbieter. |
| [P8.24](concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung) bis [P8.34](concept/P8-Hosting-und-Domains.md#p834--kundeninformation-bei-störungen) | Sicherung, Wiederanlauf, zulässiger Datenverlust und begrenzter Notbetrieb | P9/P14 belegen externe Sicherung, Schlüsselzugriff und Wiederherstellung. P12 prüft Löschung. |
| [P8.35](concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.48](concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) | Formularannahme, Empfänger, Anhänge und Löschfristen | P9/P12 prüfen Zustellnachweise, Zugriff, Widerruf und Speichergrenzen. |
| [P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) bis [P8.71](concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) | Lokale und externe Prüfungen, Kundenfristen, Selbstheilung und Laststeuerung | P9/P10 prüfen Messlücken, Eskalation, Entwarnung und Reparaturgrenzen. |
| [P8.72](concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) bis [P8.82](concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung) | Öffentliche Medien über CDN, private Inhalte getrennt, unabhängige Sicherung und Wiederaufnahme | P9/P12/P13 prüfen Rechte, Speicheranbieter, Ausfallpfade und Kosten. |
| [P8.83](concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen) bis [P8.100](concept/P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) | Speicherberechnung, Pakete, Bestätigung und vollständige Freischaltung | P11–P11C und P13 prüfen Jahreszahlung, Rundung, Vertragsversion und Marge. |
| [P8.101](concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) bis [P8.112](concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) | Einfache Zugänge je Website, private Gespräche und getrennte gemeinsame Aufträge | P9/P10/P12 prüfen Rechteentzug, Datenübernahme und Fristen. |
| [P8.113](concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) und [P8.114](concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Ist-Werte und Ausbauempfehlungen, später Grok-Bot im eigenen Workstream | P9/P10/P13 prüfen Datenqualität, Kosten je Kunde und Freigabegrenzen. |
| [P8.115](concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) bis [P8.117](concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) | Überbrückung der Inklusivdomain, begrenzte DNS-Rückkehr, Hauptbenutzerfreigabe | P8B, P9, P11–P13 prüfen Mail, Provider, Identität, Kosten und Verträge. |
| [P8.118](concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) bis [P8.120](concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) | Persönliche Alarmstufen und Erinnerungen getrennt vom Kundenversand | Externe Zustellung, Quittierung und Synchronisation auch ohne VPS oder KI belegen. |
| [P8.121](concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) und [P8.122](concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben) | Gemeinsamer Messbeginn und isolierte Proben | P9/P14 prüfen tatsächliche Zeiten, Datenstand und Bereinigung. |
| [P8.123](concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) und [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) | Einmalige Schlusswarnung, geschützter Hauptbenutzerwechsel und eigener Sicherheitsworkstream | P9/P10/P12 prüfen Löschung, Identität, Fristen und Widerruf. |

Für alle Phasen gemäß [P8.123](concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) prüfen, ob eine Funktion nötig ist, bereits abgedeckt wird, konkreten Nutzen hat und einfacher möglich ist. Die Schutzvorgaben gelten weiter.

**Nachweise vor Betrieb.** Die Schutzziele und Meldewege, der tatsächliche Ressourcenverbrauch, die Auswertung bei Messlücken und die mit P12 zu prüfenden Rechte und Pflichten sind bei den [offenen Nachweisen](OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) erfasst. Eine Anbieterwahl, Kostenfreigabe oder Vertragszusage ergibt sich daraus nicht.

## Persönlicher KI-Betriebsassistent · Künftiger Planungsworkstream

**Beschlossenes Zielbild gemäß [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent).** Der Owner soll einen eigenen internen Chatbot erhalten, getrennt von MIA. Dieser kann später Störungen untersuchen, Auslastung und Kosten erklären, Schritte empfehlen und im freigegebenen Umfang Maßnahmen veranlassen. Der Workstream umfasst damit auch Betriebsaufgaben außerhalb des Monitorings. Zeitpunkt und Umsetzung sind offen. [P8.114](concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) führt den persönlichen KI-Geschäftsführer unter dem Arbeitsnamen **Grok-Bot**. Damit ist kein Katalogeintrag, Modell oder Anbieter festgelegt.

| Zeitpunkt | Planungsauftrag |
| --- | --- |
| Bereits bei der Architektur | In P9 und P14 kontrollierte interne Verwaltungsfunktionen, zentrale Aktionsrechte und nachvollziehbare Entscheidungen berücksichtigen. Das [AI Gateway](concept/P6-KI-Rollen.md#p616--internes-ai-gateway) mit OpenRouter für spätere KI-Aufrufe nutzen. |
| Zum Marktstart | Direkter Notfallalarm auch bei KI- oder VPS-Ausfall, konfigurierbare Eskalation und begrenzte Selbstheilung nach [P8.66](concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung). Der Chatbot ist keine Startvoraussetzung. Stufen und Quittierung gemäß [P8.118](concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) bis [P8.120](concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) unabhängig von der KI nachweisen. |
| Eigene spätere Detailplanung | Aktionskatalog, Datenzugriffe, menschliche Bestätigungen, Not-Aus, Betriebsnachweise und Kosten festlegen. Pro Aktion im Master Admin Beraten, Unterstützen oder Autonom gemäß [P6.14](concept/P6-KI-Rollen.md#p614--berechtigungsmatrix) vorsehen. Ist-Zustände und Verläufe aus [P8.113](concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) regelmäßig und ereignisbezogen mit tatsächlichen Kosten, Wachstum und Margen bewerten. |

A4 bleibt an ausdrückliche menschliche Freigabe gebunden. Der Assistent darf weder den automatischen Versuch aus [P8.66](concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung) wiederholen noch die Kundenfristen verändern. OQ-24 und die vier festen Rollen für die Website-Erstellung bleiben unberührt. Es gibt keine Freigabe für die Entwicklung oder den Start dieses Workstreams.

## Authentifizierung und Kontosicherheit

**Eigener Planungsworkstream** gemäß [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) und [P0B.4](foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz). Ziel sind einfache Zugänge und wirksamer Schutz vor Kontoübernahmen. Das Kundenportal behält die festen Befugnisse aus [P8.101](concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website). Keine neue Kundenrolle. OQ-19 zur Anbieterwahl bleibt offen.

| Bereich | Planungsauftrag |
| --- | --- |
| Schutzbedarf | Starke Mehrfaktor-Authentifizierung für Master Admins verbindlich. Für Kunden im Alltag freiwillige Zwei-Faktor-Authentifizierung (2FA). Für kritische Aktionen des Hauptbenutzers eine erneute starke Prüfung mit Bezug zur konkreten Aktion verlangen. |
| Verfahren | E-Mail-Codes zur Adressprüfung und als ergänzende Bestätigung vorsehen. Sie zählen nicht als starker zweiter Faktor. Für kritische Aktionen reicht E-Mail allein nicht aus. Authenticator-App (TOTP als zweiter Faktor), Passkeys mit lokaler Benutzerprüfung per PIN oder Biometrie und Hardware-Sicherheitsschlüssel prüfen. |
| Kontoänderung und Übergabe | Für [P8.117](concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) und [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) Freigabe, alte Kontaktadresse, Widerruf und 24 Stunden Wartezeit abbilden. Fristbeginn und Schutzdauer nach Änderung von E-Mail-Adresse oder Faktor gesondert klären. |
| Verlust oder Verdacht | Wiederherstellungscodes, Ersatz eines Faktors, Nachweis der Unternehmensbefugnis, Geräte, Sitzungen, Widerruf, Erkennung auffälliger Anmeldungen und Warnungen planen. Die Wiederherstellung darf den Schutz nicht umgehen. Kein Freischalten durch MIA oder Grok-Bot. |

P9, P10, P12 und P14 berücksichtigen die Schnittstellen. Vor Produktivnutzung Sicherheitsprüfung und unabhängige Gegenprüfung nach P0B.15 vorsehen. Die 24 Stunden sind eine MAGICKS-Entscheidung. Prüfhilfen für die spätere Ausarbeitung sind [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html), [OWASP zu MFA](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) und [OWASP zur Freigabe einzelner Vorgänge](https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html). Keine Anbieterwahl oder Umsetzungsfreigabe durch diesen Eintrag.

## P8B · MAGICKS Mail zum Marktstart (Planung)

**Zwischenstand** · [Fachkapitel P8B.1–P8B.60](concept/P8B-MAGICKS-Mail.md) · [DEC-P8B-1-001](decisions/REGISTER.md#dec-p8b-1-001) bis [DEC-P8B-60-001](decisions/REGISTER.md#dec-p8b-60-001) · **PF-P8B-01–60 GEPLANT** · [Offene Nachweise](OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail). Weitere Planung und endgültige Anbieterauswahl bleiben offen.

**Marktstart.** Eigenständiges, monatlich kündbares Zusatzprodukt unter eigener Marke. Ein externer Dienst hinter dem E-Mail-Gateway, kein eigener Mailserver. Gemäß [P8B.1](concept/P8B-MAGICKS-Mail.md#p8b1--ein-externer-anbieter-für-magicks-mail) zuerst Openprovider prüfen, danach bei Bedarf Qboxmail. OVHcloud ist der Preisvergleich. Bestellungen und Verwaltung über das Kundenportal, Beratung durch MIA. Plattformmails, Kontaktformulare nach [P0B.3](foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) und Kundenpostfächer bleiben getrennt. [P0B.8](foundation/GRUNDLAGEN.md#p0b8--barrierefreiheit) behandelt Barrierefreiheit.

| Gegenstand | Beschluss und Folgearbeit |
| --- | --- |
| [P8B.2](concept/P8B-MAGICKS-Mail.md#p8b2--speicherstufen-je-postfach) bis [P8B.5](concept/P8B-MAGICKS-Mail.md#p8b5--freischaltung-und-abrechnung-einer-erweiterung) | 25 GB je Postfach, Erweiterung auf 50 oder 100 GB gemäß [P2.12](concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail). Warnungen bei 80, 90, 95 und 100 %. Reduzierung am Periodenende, Kulanz unter technischem Vorbehalt. P11–P11C für Zeitanteile, Rundung und Neuzuordnung. |
| [P8B.6](concept/P8B-MAGICKS-Mail.md#p8b6--kostenlose-aliasse-und-eigene-postfächer) bis [P8B.9](concept/P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen) | Kostenlose Aliasse und eigene Eingänge. Keine automatische Offenlegung alter Nachrichten. Vor Kündigung Abhängigkeiten prüfen, stark bestätigen, Export und Widerruf vorsehen. P12 für Aufbewahrung und Löschung. |
| [P8B.10](concept/P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen) und [P8B.11](concept/P8B-MAGICKS-Mail.md#p8b11--vertriebsstart-und-spätere-einzelvermarktung) | Erstverkauf mit einer oder zu einer bestehenden Website. Bei Pause, Kündigung, Ablöse oder Hostingwechsel kann Mail bei gesicherter Domain und Zustellung separat weiterlaufen. Eingeschränkter Portalzugang bleibt kostenlos. Eigenständiger Vertrieb an reine Mail-Neukunden erst später nach eigener Freigabe über den Master Admin. |
| [P8B.12](concept/P8B-MAGICKS-Mail.md#p8b12--bestehende-maildienste-beim-websitewechsel-schützen) und [P8B.13](concept/P8B-MAGICKS-Mail.md#p8b13--marktstart-ohne-mailumzug) | Bestehende Maildienste beim Websitewechsel schützen. Kein Anbieterwechsel für Mail und kein Migrationsangebot zum Marktstart. Bei ausreichender Nachfrage später neu bewerten, ohne eigenen Workstream. Domaintransfer nach [P8.14](concept/P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer), [P8.116](concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) bleibt möglich. |
| [P8B.14](concept/P8B-MAGICKS-Mail.md#p8b14--zugriff-über-smartphone-und-computer) und [P8B.15](concept/P8B-MAGICKS-Mail.md#p8b15--geschützte-übergabe-eines-neuen-postfachs) | Smartphone-Apps und Computerprogramme. Webmail ausschließlich als spätere Option. Geschützter Einrichtungslink für eine Verwendung innerhalb von 24 Stunden, widerrufbar und neu erstellbar. Anbindung an [Authentifizierung und Kontosicherheit](#authentifizierung-und-kontosicherheit) prüfen. |
| [P8B.16](concept/P8B-MAGICKS-Mail.md#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.18](concept/P8B-MAGICKS-Mail.md#p8b18--sammelbestellung-und-getrennte-freischaltung) | Preis ab nutzbarer Bereitstellung je Postfach. Bei Sammelaufträgen die Gesamtkosten bestätigen und nur nutzbare Positionen berechnen. Grundpreis genau einmal pro Unternehmensdomain. |
| [P8B.19](concept/P8B-MAGICKS-Mail.md#p8b19--doppelte-und-bereits-belegte-adressen) bis [P8B.22](concept/P8B-MAGICKS-Mail.md#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer) | Adressen zweimal prüfen, vor Neuvergabe freigeben, Umbenennung unter derselben Domain kostenlos. Kein Mitarbeiterwechsel als Mailfunktion. Das Unternehmen organisiert Änderungen der Zugangsdaten selbst. |
| [P8B.23](concept/P8B-MAGICKS-Mail.md#p8b23--passwort-ändern-und-zurücksetzen) bis [P8B.25](concept/P8B-MAGICKS-Mail.md#p8b25--versandgrenzen-und-geschäftliche-nutzung) | Passwortwege und Schutz über den Anbieter. Geschäftliche Korrespondenz innerhalb der bekannten Grenzen. Keine Kampagnen. |
| [P8B.26](concept/P8B-MAGICKS-Mail.md#p8b26--gesperrte-oder-kompromittierte-postfächer) und [P8B.27](concept/P8B-MAGICKS-Mail.md#p8b27--unabhängige-notfallkontaktadresse) | Sperren und Verdachtsfälle sofort melden. Ein unabhängiger verifizierter Notfallkontakt je Unternehmen ohne Verwaltungsrechte. |
| [P8B.28](concept/P8B-MAGICKS-Mail.md#p8b28--ausfall-des-mailanbieters) und [P8B.29](concept/P8B-MAGICKS-Mail.md#p8b29--datensicherung-und-wiederherstellung-von-e-mails) | Störungen nach Umfang behandeln, unabhängig warnen und Wiederanlauf prüfen. Technische Sicherung beim Anbieter erforderlich. Einzelwiederherstellung optional. |
| [P8B.30](concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) | Masterdaten → E-Mail-Gateway mit fünf Bereichen. Ist-Zustände und zentrale Kostendaten. Keine Einsicht in Korrespondenz oder Passwörter. |
| [P8B.31](concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) und [P8B.32](concept/P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) | Hauptbenutzer der buchenden Website verwaltet den eigenständigen Mailvertrag auch nach Website-Ende. Bei fehlender Domainwahl erinnern und eskalieren. Bei bestätigtem Verlust die betroffenen Postfach- und Speichergebühren aussetzen. |
| [P8B.33](concept/P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust) und [P8B.34](concept/P8B-MAGICKS-Mail.md#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain) | 30 Tage kostenlose Rettung ab bestätigtem Domainverlust. Bei Rückgewinnung erneut prüfen, stark bestätigen und erst ab Nutzbarkeit berechnen. |
| [P8B.35](concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) bis [P8B.37](concept/P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) | Kostenloser vollständiger Export für Berechtigte. Bei regulärer Kündigung 30 Tage Rettung ab bezahltem Postfachende. Rechtzeitig beantragte Vorgänge vor Löschung schützen. |
| [P8B.38](concept/P8B-MAGICKS-Mail.md#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden) und [P8B.39](concept/P8B-MAGICKS-Mail.md#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) | Reaktivierung, leeres Postfach und Alias unterscheiden. Sichere Trennung alter Daten. Bestandskundenstatus während der Rettungsfrist des letzten Postfachs. |
| [P8B.40](concept/P8B-MAGICKS-Mail.md#p8b40--nicht-erreichbarer-notfallkontakt) bis [P8B.42](concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) | Zustellprobleme beim gemeinsamen Notfallkontakt behandeln. Kritische Warnungen je Unternehmen bündeln. Die Zuständigkeit folgt der ersten Buchung und ist geschützt übertragbar. |
| [P8B.43](concept/P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) und [P8B.44](concept/P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) | Mail-DNS abhängig von der Verwaltung einrichten und kostenlos täglich sowie anlassbezogen prüfen. Bei externen Einträgen anleiten. Vorhandene Maildienste und bestätigte Kundenänderungen schützen. |
| [P8B.45](concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) | MIA prüft freigegebene technische Zustände und leitet am Gerät an. Kein Zugriff auf lokale Einstellungen, Anmeldedaten oder Korrespondenz. |
| [P8B.46](concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) und [P8B.47](concept/P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) | MIA übergibt offene Fälle mit technischen Angaben. Bei bestätigter gemeinsamer Ursache zentral bearbeiten. Kundenvorgänge und verbleibende Einzelfehler getrennt halten. |
| [P8B.48](concept/P8B-MAGICKS-Mail.md#p8b48--leistungsumfang-des-enthaltenen-mail-supports) und [P8B.49](concept/P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) | Mailhilfe ist enthalten. Persönliche Auskünfte nur nach Prüfung des eigenen Postfachs. Kein zusätzlicher Portalplatz erforderlich. |
| [P8B.50](concept/P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) und [P8B.51](concept/P8B-MAGICKS-Mail.md#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher) | Geprüfte Nutzer fragen Speicher an. Der zuständige Hauptbenutzer bestätigt die Kosten. Vorhandene Warnstufen nutzen und Doppelbuchungen vermeiden. |
| [P8B.52](concept/P8B-MAGICKS-Mail.md#p8b52--vollständig-belegtes-postfach) | Bei vollem Postfach die Reaktion des Anbieters prüfen. Keine eigene Zwischenablage für gewöhnliche E-Mails und keine Garantie einer Nachlieferung. |
| [P8B.53](concept/P8B-MAGICKS-Mail.md#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) bis [P8B.55](concept/P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger) | Betroffene Kontaktformulare erkennen, bei 95 und 100 Prozent warnen, Ersatzadressen prüfen und geänderte Empfänger erneut freigeben. |
| [P8B.56](concept/P8B-MAGICKS-Mail.md#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.59](concept/P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) | Abwesenheitsnotiz und Weiterleitung über den Anbieter. Für Weiterleitungen nur geprüfte Ziele derselben Unternehmensdomain. Persönlich stark bestätigen, Originale erhalten und Zielwechsel prüfen. |
| [P8B.60](concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) | Je Funktion im E-Mail-Gateway unterscheiden, ob MAGICKS sie ausführen, MIA zu einem Anbieterweg anleiten oder MAGICKS sie nicht anbieten kann. Pflichtanforderungen separat prüfen. |

Ein separates Marketing- oder Newsletter-Modul bleibt eine mögliche spätere Produktidee ohne eigenen Planungsauftrag.

**Abhängigkeiten.** P9 prüft Mandantentrennung, den tatsächlichen Anbieterstatus und sichere Wiederaufnahme. P10 plant die getrennten Ansichten für Mail, Portalplätze und Rechnungen. P13 prüft Einkaufsbedingungen, Supportaufwand und Wirtschaftlichkeit. Weder ein Vertrag mit einem Anbieter noch ein Betriebsstart ist freigegeben.

## P9 · Backend, Daten, Hintergrundbetrieb (Planung)

**Status:** Planung — **kein** Implementierungsauftrag aus diesem Stand.

Für P9 bleiben die Mandantentrennung in PostgreSQL, Rechte für Hintergrundaufträge sowie der Zustandsabgleich vor der Wiederaufnahme relevant. Grundlage sind [P8.2](concept/P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.19](concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P8.25](concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung) und [P8.28](concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf). Offene Betriebsnachweise sind [hier verzeichnet](OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl).

P9 konkretisiert die Zuordnung bestätigter Dateien zu Projekten und Versionen, die fortlaufende Datenbanksicherung und die kontrollierte Wiederaufnahme nach [P8.29](concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) bis [P8.33](concept/P8-Hosting-und-Domains.md#p833--rückkehr-in-den-normalbetrieb). Für [P8.35](concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.43](concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) sind Zustellstatus, eindeutige Vorgangsnummern, Verifizierung, Versandweg, Löschung und zeitlich begrenzter Zugriff zu planen. Besucheranfragen, MAGICKS-Plattformmails und Kundenpostfächer bleiben getrennt.

Für [P8.44](concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) bis [P8.48](concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) die Prüfung je Datei und Projekt, Codeversand, Zustandswechsel, Speichergrenzen und Löschläufe ausarbeiten. Für [P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) bis [P8.54](concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung) externe Alarmierung, minimale aktuelle Empfängerzuordnung, Versandabgleich und Bedienbarkeit ohne den VPS nachweisen. Den Steuerungsteil von [P8.58](concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) im eigenen Backend planen. Für zusätzliche Aufträge den vorhandenen Weg nach [P7A.9.2](concept/P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) nutzen. Keine zweite Warteschlange aufbauen.

Für [P8.59](concept/P8-Hosting-und-Domains.md#p859--fehlalarme-und-ausfallbestätigung) bis [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) pro Vorfall Befunde, Fristbeginn und Versandstatus, Reparaturversuch und Ergebnis konsistent führen. Im Backend doppelte Ausführung bei konkurrierenden Meldungen, Wiederanlauf und einem Wechsel des Versandwegs verhindern. Unabhängige Außenalarmierung erhalten. Aufbewahrung und automatische Bereinigung mit P12 abstimmen.

Für [P8.68](concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) bis [P8.71](concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) Sperren, Prüfläufe und Last zentral steuern. Für [P8.72](concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) bis [P8.82](concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung) Dateikennungen, Rechte, Versionen, Verwendungen, Prüfsummen und den Stand der unabhängigen Sicherung je Projekt führen. Den bestehenden Auftragsweg für Migration, Synchronisierung und Wiederaufnahme nutzen.

Für [P8.83](concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen) bis [P8.97](concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen) in der bestehenden PostgreSQL-Datenbank getrennt nachvollziehen, welche Originale gespeichert, welche Uploads reserviert und welche Bilder veröffentlicht sind. Bei Änderungen des Vertrags, der Dateiverwendungen und des Buchungsstands konkurrierende Vorgänge abgleichen.

Für [P8.98](concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) bis [P8.105](concept/P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) die verbindliche Zustandsprüfung bei Storno, Wiederholung, parallelem Kauf und Platzvergabe vorsehen. Nach [P8.106](concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) bis [P8.112](concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) Zugriffe je Person und Website erzwingen, entzogene Sitzungsrechte sofort berücksichtigen und freigegebene Auftragsdaten unabhängig von privaten Gesprächen und Anhängen erhalten. Keine Offenlegung über Dateisuche, Status, Protokolle oder Vorschauen.

Für [P8.115](concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) bis [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) den Auftragsstatus vor externen Änderungen abgleichen, Wiederholungen begrenzen und Fristabläufe auch nach einem Neustart durchsetzen. Statusdaten ohne Nachrichtentexte und Geheimnisse führen. Freigaben an Website, Person und konkrete Aktion binden.

### Planungsnotiz · Transaktionsmails der MAGICKS-Plattform (Vormerkung)

**Kein** neuer Planungspunkt, **kein** Register-Beschluss, **keine** Buchung oder Testmail.

- **Resend** ist der vom Owner **bevorzugte Startanbieter** für **Transaktionsmails der MAGICKS-Plattform** (Owner-Erfahrung mit SYNQDRIVE — **keine** Übernahme von Zugängen, Schlüsseln, Konten oder Infrastruktur aus SYNQDRIVE; MAGICKS bleibt eigenständig).
- Beispiele: Registrierungs- und Auftragsbestätigungen, Passwortzurücksetzung, Rechnungsversand, Zahlungsbestätigungen, Hinweise zu Veröffentlichung oder Vertrag. Rechnungsstellung und Zahlungsstatus bleiben bei der Abrechnung (**P11** / **P11B**, Planung); **keine** zweite Rechnung oder Belastung durch Mail-Wiederholung. Wiederholungen und Zustellstatus: [P7A.9.2](concept/P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf).
- **[MAGICKS Mail in P8B](#p8b--magicks-mail-zum-marktstart-planung)** bleibt das **gesonderte** Angebot für Kundenpostfächer unter eigener Domain; Postfachanbieter **offen**. Kontaktformular-Versand auf vermieteten Websites = eigener Datenweg [P0B.3](foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) — diese Vormerkung legt dafür **keinen** Versanddienst fest.
- Technische Anbindung, Absenderdomain, Zustellfehler, Datenschutz, Kosten und betriebliche Freigabe später in **P8B**, **P9**, **P10**, **P11** inkl. **P11B** und **P12** prüfen.

Planungsbeispiel Wartbarkeit ohne zweite produktive Mailanbindung: [PF-P7A-44](concept/P7A-Evaluierung.md#geplante-prüffälle-konzept--nicht-implementiert) (P7A.10.4).

## P10 · Master Admin & Kundenportal (Planung)

Für [P8B.30](concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) die fünf Ansichten des E-Mail-Gateways und den begrenzten Datenzugriff planen. Die Zuständigkeiten aus [P8B.31](concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) und [P8B.42](concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) getrennt darstellen. Bei [P8B.36](concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) und [P8B.40](concept/P8B-MAGICKS-Mail.md#p8b40--nicht-erreichbarer-notfallkontakt) offene Vorgänge und ungültige Warnadressen anzeigen. Die Herkunft und Aussagekraft von technischen Befunden aus [P8B.44](concept/P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) und [P8B.45](concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) verständlich erläutern.

In der Auftragsverwaltung die technischen Störungen aus [P8B.46](concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) und [P8B.47](concept/P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) mit getrennten Kundensichten abbilden. Die in [P8B.60](concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) belegten Bedienwege für Kundenportal, Mailhilfe und MIA aufeinander abstimmen. Bei Änderungen der Empfänger die Abhängigkeiten aus [P8B.55](concept/P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger) und [P8B.59](concept/P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) berücksichtigen.

**Status:** Planung — Oberfläche und Auslieferung **OFFEN**.

**Aus P7A.11.1 (beschlossen, Konzept):** Zwei geplante Auswertungsansichten im Master Admin — ein **Dashboard** (Kurzüberblick Umsatz, MRR, Websites, Akquise, KI-, Infra- und Betriebskosten, Marge) und eine **separate Seite „Wirtschaftlichkeit & Kosten“** mit Filtern, Vergleichen, Diagrammen, Exporten und Navigation bis zum Einzelbeleg. Kennzahlendefinitionen mit **P11** und **P13** abstimmen. Details: [P7A.11.1](concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse), [DEC-P7A-11-001](decisions/REGISTER.md#dec-p7a-11-001).

**Aus P7A.12.6 (beschlossen, Konzept):** Im **AI Center** — **KI-Teams & Agenten → Playbooks**: aktuell produktiver Ablauf in voller fachlicher Tiefe (Schritte aufklappbar); **Aufträge → Details**: tatsächliche Ausführung je Auftrag inkl. Playbook-Version, genutzte Skills/Modelle/Werkzeuge, ausgelassene oder blockierte Schritte mit Grund. Navigation/Gestaltung **OFFEN** ([P4B.14](concept/P4B-Skills.md#p4b14--ai-center-im-master-admin), [DEC-P7A-12-006](decisions/REGISTER.md#dec-p7a-12-006), [HILFE.md](admin/HILFE.md)).

**Aus P7A.14 (beschlossen, Konzept):** **Empfohlene Tests** im Test Studio (freiwillig, fünf Stufen, einmalige Anrechnung vergleichbarer Projekte), persönliche Stilberatung MIA, Testkandidaten je Rolle — UI **P10**, Ausführung **P7B** ([P7A.14](concept/P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung)).

Unter **Master Admin → AI Center → Test Studio** die Bereiche **Empfohlene Tests** (u. a. [OQ-24](#oq-24--content-specialist)) und **Ergebnisse & Empfehlungen** ([P7B.27](concept/P7B-Testlabor.md#p7b27--ergebnisse-und-empfehlungen)) — Teststand, ausstehende Owner-Entscheidung und aktive Fassung getrennt; Annehmen ohne automatische Aktivierung.

**Aus P7A.13.4/13.5 (beschlossen, Konzept):** Zusätzlich geplant: **Versionen und Updates** (aktive Fassung, Unterschiede, betroffene laufende Aufträge, Historie, sichere Rückkehr) sowie **Ausfall/Wiederaufnahme** (Fehler, Versuche, Kostenstatus, Sperrgrund, nächster zulässiger Schritt) — verknüpft mit Test Studio, Qualität und Aktivitätsprotokoll ([P7A.13.4](concept/P7A-Evaluierung.md#p7a134--updates-und-versionswechsel), [P7A.13.5](concept/P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme), [DEC-P7A-13-004](decisions/REGISTER.md#dec-p7a-13-004) / **005**, [HILFE.md](admin/HILFE.md)).

**Aus P8 (beschlossen, Konzept):** Geplant u. a. **Masterdaten → Domain-Gateway** ([P8.7](concept/P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway)), **Systemstatus & Monitoring** ([P8.24](concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung)), **Backups & Wiederherstellung** ([P8.25](concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung)–[P8.28](concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf)), **Wirtschaftlichkeit und Kosten** inkl. Domain-Guthaben ([P8.20](concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung), [P7A.11.1](concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse)); Kundenportal **DNS** und Domainstatus ([P8.22](concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal)).

**Ergänzung für P10 aus P8.29–P8.43**

- Im Master Admin zeigen **Backups & Wiederherstellung** und **Systemstatus & Monitoring** Rückstand, Integrität, offene Aufträge, Einschränkungen und die in [P8.33](concept/P8-Hosting-und-Domains.md#p833--rückkehr-in-den-normalbetrieb) vorgesehenen Prüfungen. Für [P8.34](concept/P8-Hosting-und-Domains.md#p834--kundeninformation-bei-störungen) kommen betroffene Kunden, Warnschwellen, mehrsprachige Vorlagen, Versandhistorie und manuelle Sondermitteilungen hinzu.
- Formularbetrieb im Master Admin mit Zustellstatus je Website, kontrolliertem Neuversand, Spam-Schutz, Statistik, Versandkonfiguration, Verbrauch und Kosten steuern. Inhalte bleiben standardmäßig verborgen. Siehe [P8.35](concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.42](concept/P8-Hosting-und-Domains.md#p842--inklusivumfang-und-grenzen-pro-anfrage).
- Im Kundenportal die Empfänger prüfen, die optionale Ersatzadresse ausdrücklich freigeben, Testmail auslösen und pro Formular Bestätigungsmail sowie Anhänge konfigurieren. Den vorzeitigen Löschweg gemäß [P8.43](concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) berücksichtigen.

**Ergänzung für P10 aus P8.44–P8.58**

- **Kontaktformulare.** Globale Typen, Versuchslimits, Codegültigkeit, auffällige Zugriffe, Fehler, aktive Belegung, Bereinigung und Verbrauchsgrenzen gemäß [P8.44](concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) bis [P8.48](concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) verwalten. Kunden wählen innerhalb der Vorgaben je Formular.
- **Systemstatus & Monitoring.** Betroffene Projekte, lokale und externe Befunde, Intervalle, Schwellen, Alarmkanäle, Ruhezeiten, aktuelle Zustände, Verläufe und gezielte Prüfungen gemäß [P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) bis [P8.51](concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) und [P8.56](concept/P8-Hosting-und-Domains.md#p856--messzeiträume-und-auswertung-der-verfügbarkeit) bis [P8.58](concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) zeigen. Die Schnittstelle des Anbieters bestimmt, welche externen Einstellungen direkt verwaltbar sind.
- **Kommunikation und Wartung.** Versandstatus aus [P8.52](concept/P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall) abgleichen, öffentliche Informationen und manuelle Meldungen gemäß [P8.53](concept/P8-Hosting-und-Domains.md#p853--öffentliche-statusseite-und-private-betriebsansichten) steuern. Wartungskalender, Zeitzonen, Verantwortliche, Wiederherstellungsplan und tatsächliche Ausfallzeit nach [P8.54](concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung) erfassen.
- **Kundenportal.** Nur eigene freigegebene Projekte, Betriebszustände, betroffene Dienste und Verlauf anzeigen. Das interne Ziel aus [P8.55](concept/P8-Hosting-und-Domains.md#p855--internes-verfügbarkeitsziel-für-kundenwebsites) klar von gemessenen Werten trennen.
- **Störungsverlauf.** Für [P8.59](concept/P8-Hosting-und-Domains.md#p859--fehlalarme-und-ausfallbestätigung) bis [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) Verdacht, Befunde, fehlende externe Prüfungen, Stabilität, Erinnerungen, Reparaturversuch, Entwarnung und Speicherverbrauch im Master Admin anzeigen. Zeitwerte und freigegebene Maßnahmen einzeln verwalten. Die Assistentenmodi bleiben Gegenstand der späteren Planung.
- **Betriebsgrenzen.** Im Master Admin Zeitfenster, Lebenszeichen, überfällige Prüfungen, Last, Eingriffe und Freigabe nach Entlastung gemäß [P8.68](concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) bis [P8.71](concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) abbilden.
- **Medienverwaltung.** Für [P8.72](concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) bis [P8.82](concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung) Cache-Leerung, Verbrauch, Einsparungen, Notfallkopien, offene Übertragungen und Bereinigungen im Master Admin vorsehen. Im Kundenportal Fortschritt, Speicherstatus, Verwendungen, Auswahl und Vorschau zeigen.
- **Medienkontingente.** Im Portal Verbrauch, Reservierungen, verfügbare Menge, Bildplätze, Papierkorb und Angebotsvergleich zeigen. Im Master Admin Schwellen, Fristen, Pakete, Sonderkontingente, Konflikte, Mehrkosten und Kulanz je Website verwalten. Siehe [P8.84](concept/P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien) bis [P8.97](concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen).
- **Benutzerverwaltung.** Gemäß [P8.101](concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) bis [P8.106](concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) ohne konfigurierbare Kundenrollen gestalten. Dem Hauptbenutzer Kaufentscheidungen, Freigaben, Einladungen und die Wirkung eines Wechsels oder einer Entfernung zeigen. Offene Freischaltungen nach [P8.98](concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) bis [P8.100](concept/P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) eindeutig kennzeichnen.
- **MIA und Speicher.** Gemäß [P8.107](concept/P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) bis [P8.112](concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) den eigenen Verlauf je Website öffnen, die gemeinsame Auftragsansicht begrenzen und die Folgen einer Löschung erklären. Private Mengen zusammenfassen. Eigene Anhänge bleiben einzeln verwaltbar.

- Im Master Admin den Ist-Zustand und die Entwicklung gemäß [P8.113](concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau), Alarmstatus und Quittierung gemäß [P8.118](concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) bis [P8.120](concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) sowie Prüfberichte nach [P8.121](concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) und [P8.122](concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben) zeigen. Im Portal Übergabe, Frist und Widerruf gemäß [P8.124](concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) verständlich anzeigen.

Hilfe mit Suche/Kontext: siehe [HILFE.md](admin/HILFE.md) — Ziel **P10** nach Implementierungsfreigabe.

## P13 · Wirtschaftlichkeit (Planung)

Mailerlöse und Speicheraufpreise mit echten Anbieter- und Supportkosten abgleichen. Für [P8B.30](concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) die zentrale Erfassung aus [P7A.11.1](concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) und [P7.9](concept/P7-Modelle-und-Kosten.md#p79--deckungsbeitrag) nutzen.

Die Anbieterkosten der gebührenfreien Zeiträume aus [P8B.33](concept/P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.36](concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) und [P8B.37](concept/P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), des Exports nach [P8B.35](concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) und der laufenden Überwachung nach [P8B.44](concept/P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) prüfen. Kostenentscheidungen und Betrieb bleiben offen.

Die tatsächlichen Aufwände für die enthaltene Mailhilfe aus [P8B.48](concept/P8B-MAGICKS-Mail.md#p8b48--leistungsumfang-des-enthaltenen-mail-supports) erfassen. Bei einer gemeinsamen Störung nach [P8B.47](concept/P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) den zentralen Aufwand nur einmal ansetzen. Kosten der Anbieterfunktionen aus [P8B.56](concept/P8B-MAGICKS-Mail.md#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.60](concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) und Erlöse aus freigeschalteten Erweiterungen gesondert beurteilen.

**Status:** Planung — **keine** pauschale Hochrechnung aus diesem Stand.

Die erste Monatsrate und das Risiko einer Frühkündigung werden je Auftrag gemäß [P8.11](concept/P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) betrachtet. Für [P8.20](concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung) sind Guthabenaufladung und tatsächlicher Domainverbrauch getrennt zu führen. Die zusätzlichen Speicherkosten nach [P8.26](concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) sind Planwerte.

Für [P8.38](concept/P8-Hosting-und-Domains.md#p838--mehrstufiger-schutz-vor-formularmissbrauch) bis [P8.43](concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) Versand, Prüfung, Speicherung und Übertragung auf Basis der tatsächlichen Nutzung ermitteln. Die enthaltenen Leistungen erzeugen keinen eigenen Aufpreis. Die geschätzten vermiedenen Versandkosten separat ausweisen. Ein späterer zweiter Backup-Anbieter nach [P8.31](concept/P8-Hosting-und-Domains.md#p831--längerer-ausfall-und-verbleibendes-risiko) erfordert eine eigene Entscheidung.

Für [P8.44](concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) bis [P8.48](concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) tatsächliche Speicher-, Übertragungs-, Prüf- und Versandkosten je Website auswerten. Bei [P8.49](concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) bis [P8.54](concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung) den externen Prüfumfang, die Meldekanäle, Notfallversand und Statusseite kalkulieren. Kosten eines Limits oder Anbieters erst nach Nachweis und gesonderter Freigabe berücksichtigen. Keine automatische Buchung. Die Anzahl eingesparter Prüfungen in [P8.58](concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) ist kein Beleg für eine gleich hohe Kostenersparnis.

Für [P8.65](concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) bis [P8.67](concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) die tatsächlichen Speicher- und SMS-Kosten je Anbieter und Versandmenge untersuchen. Erst bei Planung des Assistenten dessen zusätzliche KI-Kosten gesondert bewerten. Auch tatsächliche Kosten der Inklusivdomain nach [P8.115](concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende), der SMS nach [P8.119](concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben) und temporärer Proben nach [P8.122](concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben) einbeziehen. Je Website nur einmal erfassen.

Für [P8.73](concept/P8-Hosting-und-Domains.md#p873--automatische-bildoptimierung) bis [P8.80](concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) die tatsächlichen Kosten von Speicherung, Anfragen, Übertragung, CDN, Notfallkopien und unabhängiger Sicherung getrennt prüfen. Verfügbare Messwerte je Projekt ausweisen. Keine automatische Zusatzberechnung für Lastspitzen nach [P8.71](concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites).

Für [P8.85](concept/P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) bis [P8.97](concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen) die Startwerte und monatlichen Netto-Planpreise anhand realer Kosten und Nutzung prüfen. Dazu Originale, Technik, Sicherungen und verbleibende Überschreitungen getrennt auswerten. Die vertraglichen Kontingente sind keine Prognose des physischen Verbrauchs.

Bei den [drei fiktiven Praxistests](concept/P7A-Evaluierung.md#p7a1413--drei-freiwillige-praxistests) sind tatsächliche Testkosten von simulierten Bestellungen zu trennen. Rollen- und Schrittsummen sind Sichten auf dieselben Ausgaben. Die Testprojekte erzeugen weder Umsatz noch gewonnene Kunden.

Planungsgrundlage nach Testläufen: [P7B.24](concept/P7B-Testlabor.md#p7b24--wirtschaftlichkeit-der-erstellung) Erstellungskosten, [P7B.25](concept/P7B-Testlabor.md#p7b25--akquisekosten-und-abbrüche) Akquise, [P7B.26](concept/P7B-Testlabor.md#p7b26--wirtschaftlichkeit-der-laufenden-betreuung) laufende Betreuung — **keine** Hochrechnung aus den ersten drei Projekten allein. Nach **P7B**-Messwerten Szenarien betrachten; im Betrieb mit Ist-Daten nachschärfen. **P7A.11.1** stellt keine erfundenen Durchschnittskosten bereit. Verweis: [P7A.11.1](concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse).

## P12B · Rechtstexte (Planung)

**Ziel:** Keine geplante kostenpflichtige Partnerschaft **pro Website** zum Start. Eigene regelbasierte Lösung mit fachlich geprüften, versionierten Bausteinen für unterstützte Standardfälle. KI unterstützt Faktenaufnahme, Vollständigkeit, Sonderfallerkennung — **keine** autonome Rechtsfreigabe, **keine** Rechtsgarantie.

Impressum und Datenschutzerklärung im Standardumfang vorgesehen. Eigene Texte zulassen; Änderungen der Dienste erkennen; Aktualisierungsbedarf anzeigen; Kundenbestätigung vor Veröffentlichung.

**OFFEN:** Anwendbarkeit, Zulässigkeit, Prüfkosten, Länderabdeckung vor kommerzieller Freigabe; Zusammenspiel mit optionaler automatischer Veröffentlichung ([P5.9](concept/P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen)).

**Abgrenzung:** [P0B.12](foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) Ereignisprotokoll ≠ Rechtstextprodukt.

## Phasenfolge (Planung, nicht freigegeben)

```text
P0 Bestand → P0B Grundlagen
  → P1 Produkt → P2 Pricebook → P3 Kundenreise
  → P4 Website Engine (P4.1–P4.13)
      → P4B Skills (P4B.1–P4B.15 beschlossen, Konzept)
      → P4C Kataloge
  → P5 Änderungen (P5.1–P5.20 beschlossen, Konzept)
  → P6 KI-Rollen & Governance (P6.1–P6.20 beschlossen, Konzept)
  → P7 Modelle & Kostenvergleich (P7.1–P7.20 beschlossen, Konzept)
  → P7A Evaluierung
  → P7B Benchmarking
  → P8 Hosting / Veröffentlichung / Domains / Deployment inkl. Domain-Gateway · fachlich abgeschlossen (P8.1–P8.124)
  → P8B E-Mail-Gateway · MAGICKS Mail (P8B.1–P8B.60, Planung läuft)
  → P9 Backend / Daten / Hintergrundbetrieb
  → P10 Master Admin & Kundenportal (inkl. durchsuchbare Hilfe) · P10B Kundenmanagement/CRM (Planung)
  → P11 Billing & Zahlungsmanagement · P11B Rechnungen/Gutschriften/Mahnwesen · P11C Vertrag/Abonnement (Planung)
  → P12 Datenschutz / Recht / Sicherheit · P12B Rechtstexte
  → P13 Wirtschaftlichkeit
  → P14 Zielarchitektur (Frontend/Backend/Schnittstellen) · P14B Doku- & Entwicklungsregeln
  → **Zweites Gesamtaudit (Planung)** nach P14, vor P15
  → P15 Implementierungsplan
  → P16 ggf. autonomer Start (gesonderte Freigabe)
```

**Cursor:** Cloud Agents für Einzelaufträge; **Cursor Projects** für koordinierte Ausführung erst nach Freigabe.

## Wichtige Querbezüge

| Thema | Primäre Fundstelle |
| --- | --- |
| 35 Architekturprinzipien | [GRUNDLAGEN P0B.1](foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien) |
| Agenten- und CI-Risiko | [P0B.15](foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci), [AGENTS.md](../AGENTS.md) |
| Versionen & Wiederherstellung | P4.12, [DEC-P4-12-001](decisions/REGISTER.md#dec-p4-12-001); live-Umschaltung & Rollback [P8.3](concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand); Änderungshistorie P5.13 |
| Domains, Gateway, Hosting | [P8](concept/P8-Hosting-und-Domains.md), P2.5/P2.11, P3.11–P3.12 |
| Ablöse & Export | P4.13, [DEC-P4-13-001](decisions/REGISTER.md#dec-p4-13-001); Vertragsende P5.20 |
| Kontingente & Fair Use | P2.4, [P5](concept/P5-Aenderungen.md) |
| KI-Rollen & Leitsatz | [P6](concept/P6-KI-Rollen.md), [P0B.7](foundation/GRUNDLAGEN.md#p0b7--ki-governance) |
| Skills & Kontext | P4B, [DEC-P4B-1-001](decisions/REGISTER.md#dec-p4b-1-001) |
| Portalbenutzer & Mailpreise | [P2.12](concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [MAGICKS Mail](concept/P8B-MAGICKS-Mail.md) |
| Akquise-Vorschau | P4.7.1, [DEC-P4-7-001](decisions/REGISTER.md#dec-p4-7-001) |

## Änderungsnachweis (Doku-PR)

| Feld | Wert |
| --- | --- |
| Dokumentations-Operation | `MAGICKS_P8B_60_CHECKPOINT` |
| Basis-Repository | `FATIHS-MGCKS/MAGICKS-alpha` |
| Entscheidungs-Snapshot | 2027-01-02 |
| Vorgänger | PR **#26** / `MAGICKS_P8B_45_CHECKPOINT` · Merge verifiziert [`976b949`](https://github.com/FATIHS-MGCKS/MAGICKS-alpha/pull/26) |

**Historie (nicht aktueller Nachweis):** `MAGICKS_P7A_11_CHECKPOINT` · PR #10 (`5c57743`) · `MAGICKS_P7B_27_CHECKPOINT` · PR #15 (`3b43976`) · `MAGICKS_P8_28_CHECKPOINT` · PR #16 (`7dc4a80`) · `MAGICKS_P8_43_CHECKPOINT` · PR #17 (`5c70495`) · `MAGICKS_P8_58_CHECKPOINT` · PR #18 (`f50ce28`) · `MAGICKS_P8_67_CHECKPOINT` · PR #19 (`0fba846`) · `MAGICKS_P8_82_CHECKPOINT` · PR #20 (`ceefbc8`) · `MAGICKS_P8_97_CHECKPOINT` · PR #21 (`e47c39c`) · `MAGICKS_P8_112_CHECKPOINT` · PR #22 (`f18f52b`) · `MAGICKS_P8_124_CHECKPOINT` · PR #23 (`ef473ec`) · `MAGICKS_P8B_15_CHECKPOINT` · PR #24 (`6eff6eb`) · `MAGICKS_P8B_30_CHECKPOINT` · PR #25 (`1ec1eb4`).

*Implementierung, autonomer Merge und Deploy aus diesem Stand: **NEIN**.*