# P1 · Produktvision und Geschäftsmodell

**Status:** Konzept **abgeschlossen** (P1.1–P1.10)  
**Version Planungstext:** 1.0 · 21.12.2026  
**Geltung:** Zielprodukt — **keine** Implementierungsfreigabe

*Your business. Our magic.* · *Your digital agency. On demand.*

Preise, technische Architektur, Anbieter und Implementierung bleiben gesonderten Phasen vorbehalten (P2 ff.).

---

## P1.1 · Produktidentität

**BESCHLOSSEN:** MAGICKS erstellt, vermietet, veröffentlicht und betreut professionelle Websites. Zum Marktstart soll das System Standardaufträge vom Briefing über Entwurf, Prüfung, Kundenfreigabe und Abo bis zum laufenden Betrieb weitgehend autonom erledigen. Der Kunde entscheidet über Angebot und Freigabe; interne Mitarbeiter greifen bei Ausnahmen ein.

## P1.2 · Kunden

**BESCHLOSSEN:** Zielgruppe zum Start: Geschäftskunden (Selbstständige, Gründer, KMU), Vereine und Organisationen. Privatkunden **SPÄTER**.

- Einsteiger ohne technische Kenntnisse sollen online gehen können
- Wechselkunden sollen laufende Ausgaben senken und Qualität halten oder verbessern

**OFFEN / in P3–P4:** autorisierte Übernahme von Inhalten, Erhalt bestehender Adressen, Umstellung laufender Website.

## P1.3 · Internationalisierung

**BESCHLOSSEN:** Internationaler Vertrieb ab Marktstart angestrebt. Plattformsprachen, Website-Sprachen, Vertragsmarkt und Währung sind **getrennt** zu planen.

**OFFEN:** Länderliste, lokale Preise, Rechnungsstellung, Zahlungsarten; internationale Hauptdomain; Wirtschaftlichkeit je Markt (Kosten je zahlendem Kunden).

## P1.4 · Leistungsumfang

**BESCHLOSSEN (Kern):**

- Onepager, mehrseitige Websites, Landingpages, Portfolios, Foto-/Produktkataloge **ohne** Checkout
- Galerien, Speisekarten, Stellenangebote, Mehrsprachigkeit, Formulare, Karten, WhatsApp-/Termin-Links
- **Keine** MAGICKS-Werbung auf Kundenwebsites (präzisiert in P2)

**PLANWERT / OFFEN:**

- **mobile.de** für Autohändler: angestrebt zum Start; Zugang, Rechte, Sync, Kosten **OFFEN** — noch keine zugesicherte Leistung

**SPÄTER:** Blog, News; außerhalb Startumfang: Shops, eigene Buchungssysteme, individuelle Webanwendungen.

**Verweise:** Skill-Bibliothek/Designprüfung → P4B; Kataloge/Externe Daten → P4C.

## P1.5 · Miete und Pause

**BESCHLOSSEN:** Abo monatlich kündbar. Saisonbetriebe können gegen reduzierte Gebühr pausieren (~**10 €** als früherer Richtwert — **P2.8** mit **9,90 €** Startwert präzisiert).

**OFFEN in P2:** Preis, Dauer, Domainverwaltung, Hinweisseite, Wiederaufnahme, Abrechnungszeitpunkt, Tarifwechsel, Jahreszahlung.

## P1.6 · Kündigung oder Ablöse

**BESCHLOSSEN:**

- Ohne Ablöse endet die Nutzung der von MAGICKS erstellten Website.
- Der Kunde erhält **seine Domain** und **selbst bereitgestellte Inhalte** unabhängig vom Kauf der Website zurück.
- Mit einmaliger Ablöse kann er die fertige Website übernehmen; weiteres Hosting bei MAGICKS ist optional.

**BESCHLOSSEN (geplant):** Übergabe der übertragbaren Website-Dateien mit vereinbarten Nutzungsrechten. Plattform, interne Agenten und Website Engine bleiben bei MAGICKS.

**OFFEN vor Vertrag / bei Umsetzung:** Detailrechte an generierten Inhalten, Schriften und Drittmaterial; welche Funktionen nach Hosterwechsel weiterlaufen (Formulare, Live-Kataloge, externe Anbindungen); Übergabetechnik für Domaintransfer, HTTPS und E-Mail — siehe [OQ-16](../OPEN-QUESTIONS.md).

**BESCHLOSSEN (Rahmen):** Statische Exportierbarkeit, Ablösepreise und Übergabe-/Ausschlusslisten gemäß [P4.13](P4-Website-Engine.md#p413--ablöse-und-portabilität) und [DEC-P4-13-001](../decisions/REGISTER.md#dec-p4-13-001). Ergänzend: [P2.9](P2-Pricebook.md#p29--ablöse-und-optionales-hosting).

## P1.7 · Wiederherstellung

**BESCHLOSSEN:**

- Bis zum **Ende der bezahlten Laufzeit** bleibt die Website aktiv.
- **Danach** geht sie offline.
- Ab **Vertragsende** bleiben **90 Tage** für Reaktivierung oder nachträgliche Ablöse.
- Anschließend ist die Projektlöschung nach einem noch festzulegenden Löschkonzept vorgesehen.

**BESCHLOSSEN — Abgrenzung:**

- Die **90 Tage** sind eine **Wiederherstellungsfrist** für den Website-**Projektstand** — **keine** Kündigungsfrist und **kein** Ersatz für die **Pause** (siehe P2.8).
- Die Frist beginnt **nach Vertragsende** (Kündigung), nicht während einer aktiven Mietperiode.

**Separat zu regeln:** Domainverlängerung, Zahlungsausfall und Kündigungswahl — Konzept [P8.15](P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website)–[P8.21](P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz); laufende E-Mail-Dienste [P8B](../MASTERPLAN.md#p8b--magicks-mail-zum-marktstart-planung); Erinnerungen und Aufbewahrung weiterhin P9/P12/**OFFEN** für Detailfristen.

## P1.8 · Support und Automatisierung

**BESCHLOSSEN:** KI-Betreuung rund um die Uhr; Eskalation an Menschen bei ungelösten, ungewöhnlich umfangreichen oder sensiblen Fällen. Im regulären Support **kein** frei wählbarer Wechsel zur menschlichen Prüfung.

**OFFEN:** konkrete Automatisierungsquote; Rollen/Modelle in **P6**, **P7**.

## P1.9 · Positionierung

**BESCHLOSSEN:** Kundenkomfort, Kostenkontrolle, Flexibilität; transparenter KI-Einsatz. Einsparungs- und Lieferzeitversprechen nur mit belastbaren Nachweisen.

Leitversprechen (Arbeitsformulierung):

> Miete deine professionelle Website. Wir kümmern uns um alles. Monatlich kündbar.

## P1.10 · Langfristige Entwicklung

**BESCHLOSSEN:** Langfristig autonome, modulare Digitalagentur; Dienste einzeln oder gebündelt über gemeinsames Konto. Zum Marktstart Umfang auf **Website-Dienstleistungen** begrenzt.

**SPÄTER (denkbar):** Branding, Geschäftsmail, SEO-Betreuung, Profile, Social, Werbung, Telefonassistenten, Shops, Privatkunden — Reihenfolge offen.

## Übergabe an P2 (offene Punkte aus P1)

| Entscheidung | Offene Punkte |
| --- | --- |
| Abrechnungseinheit | Website, Unternehmen, Standorte, Domains |
| Tarifgrenzen | Seiten, Kataloge, Sprachen, Integrationen |
| Preise | u. a. 49,90 € netto als Arbeitshypothese |
| Änderungen | enthaltene Pflege, Redesign, Budgets |
| Pause | Mehrwert vs. 90-Tage-Aufbewahrung |
| Ablöse | Kaufpreis, Drittleistungen, Hosting |

### Wirtschaftlichkeitsprüfung (vier Fälle)

**PLANWERT — Testfälle für P13/P2.10:**

1. Kündigung nach 1 Monat inkl. Domainjahr, Erstellung, Akquise, 90 Tage Speicherung  
2. Saisonpause 5 Monate + Wiederaufnahme  
3. Autohändler mit häufigem Bestandswechsel + Designwünsche  
4. Ablöse mit Hosterwechsel, Formular, externem Katalog  

Je Fall: einmalige Kosten, laufende Kosten, menschliche Zeit, Deckungsbeitrag getrennt.

## Arbeitsweise (Repository)

**BESCHLOSSEN:** MAGICKS-alpha eigenständig; Live-Seite, CRM, SYNQDRIVE unangetastet; KVM-4 nur SYNQDRIVE; Supabase/Metronic Kandidaten. Dieses Kapitel erteilt **keine** Freigabe für Käufe, Migration, Implementierung, Deployment.