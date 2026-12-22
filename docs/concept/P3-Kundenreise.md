# P3 · Kundenreise und Onboarding

**Status:** Konzept **abgeschlossen** (P3.1–P3.13)  
**Version Planungstext:** 1.0 · 22.12.2026  

**Geltung:** Gewünschtes Zielprodukt — keine Implementierungsfreigabe. Bei Überschneidung mit P1/P2 gelten **ausdrückliche Präzisierungen** hier und in [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39).

**Wichtig:** Abschnitte **P3.1, P3.8, P3.9** sind **ersetzt** durch [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) → [DEC-P4-7-001](../decisions/REGISTER.md#dec-p4-7-001).

---

## P3.1 · Erstkontakt vor der Registrierung

> **ERSETZT** durch [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39).  
> Die frühere Regel (Konzeptbild vor Registrierung, dann interaktive Erstellung) gilt **nicht** mehr.

**BESCHLOSSEN (neu):** Kostenlose Beratung (MIA oder Formular/E-Mail), Datenerfassung, **Registrierung und E-Mail-Verifizierung** vor jeder Vorschaugenerierung. Keine anonyme Bildgenerierung.

## P3.2 · Drei Einstiegswege

**BESCHLOSSEN:**

| Wunsch | Vorgehen |
| --- | --- |
| Neue Website | Profil und Ziele; Gestaltung vorschlagen |
| Modernisieren | Nach Berechtigung öffentliche Seite analysieren; Vorher-Nachher-**konzeptionell** (Details P4) |
| Zu MAGICKS wechseln | Übernehmbare Inhalte, Adressen, Domain, Funktionen; alter Auftritt bis Wechsel online |

Sparrechner: gleichwertige Leistungen inkl. Add-ons; keine garantierte Ersparnis ohne Vergleichsdaten.

## P3.3 · MIA als KI-Beraterin

**BESCHLOSSEN:** MIA = MAGICKS Intelligent Assistant; als KI erkennbar. Textchat, Sprachnachrichten, Live-Sprache zum Marktstart. Wenige Rückfragen; nur verfügbare Leistungen; Preise aus gültigem Angebot.

Spezialagenten im Hintergrund — Rollen/Modelle/Kosten **P6**, **P7**, **P9**, **P12**. Sprachkontakt ≠ menschlicher Telefonsupport.

## P3.4 · Unternehmensprofil über mehrere Kanäle

**BESCHLOSSEN:** Formular mit Zwischenspeicherung und E-Mail-Dialog ergänzen MIA; Kanalwechsel möglich; Zuordnung zu Person/Organisation/Website.

Profil: Stammdaten, Kontakte, Öffnungszeiten, Angebot, Zielgruppen, Medien, Marke, Online-Präsenz, Ziele, Sprachen. Widersprüche → Nachfrage; Bestätigung vor Verwendung.

## P3.5 · Designwünsche und Referenzen

**BESCHLOSSEN:** KI-Empfehlung, Galerie, Referenz-URL, Screenshot, freie Beschreibung, optional Paarvergleich. **Designprofil** pro Website (Stil, Farben, Typo, Bild, Bewegung, Layout, Ausdrucksstärke) — versioniert, siehe P4.5/P4.9.

Referenzen nur Stilanalyse; Entwurf eigenständig.

## P3.6 · Logo und Medien

**BESCHLOSSEN:** Upload, berechtigte Übernahme oder Vorschlag. Fehlendes Logo: **Variante C** — einfache typografische Wortmarke **inklusive**; individuelles Logo separat.

**Vorschlag (noch zu prüfen):** 3 Entwürfe Logo, 49,90 € netto einmalig; Vektorexport muss echt skalierbar sein.

Medienbibliothek: Herkunft, Nutzbarkeit, Duplikate, Größen, Alternativtexte. Keine fiktiven Teams/Standorte/Referenzprojekte als echt.

## P3.7 · Paketauswahl

**BESCHLOSSEN:** Direktwahl oder Empfehlung; Vergleich nach Seiten, Sprachen, Katalogen, Formularen, Integrationen, Änderungen, Add-ons. Backend: gültige Preise inkl. regionaler Regeln/Rabatte.

Empfehlungen: günstigste passende Lösung / Wachstumsoption; identische Optionen zusammenfassen; günstigeres Paket + Add-ons darf gewinnen. **Kunde bestätigt selbst.**

## P3.8 · Kostenlose Vorschau

> **ERSETZT** durch [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39).  
> Frühere Tabelle (Konzeptbild vor Registrierung; zwei interaktive Entwürfe nach Registrierung **vor** Bestellung) ist **aufgehoben**.

**BESCHLOSSEN (neu, Kurzfassung):**

- Nach Freigabe: **drei Bildentwürfe nur Startseite** (Desktop + Smartphone, je oberes/mittleres/unteres Segment → bis 18 Ansichten)
- **Keine** interaktive Programmierung vor Bestellung
- Vorschau geschützt, nicht indexiert, ~14 Tage; **keine** Miete
- Interaktive Startseite **erst nach** verbindlicher Bestellung und erfolgreicher **Prüfung des hinterlegten Zahlungsmittels** (noch **keine** Website-Mietabrechnung)

## P3.9 · Korrekturen vor Bestellung

> **ERSETZT** durch [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39).  
> Frühere zwei Korrekturschleifen über **interaktive** Entwürfe vor Bestellung entfallen.

**BESCHLOSSEN (neu):** **Zwei gebündelte Bildkorrekturrunden insgesamt** (Startwert) für die Akquise-Bildentwürfe; keine Vervielfachung pro Ansicht; MAGICKS-Fehler nicht zulasten Kunde; keine unbegrenzten Neuentwürfe.

**PLANWERT / zu prüfen in P7:** Frühere interne Kostenannahmen (0,25 € vor Registrierung, zusätzlich 2,50 € danach) sind mit dem neuen Vorschauumfang **nicht** mehr gültig — in **P7** neu validieren; **keine** zugesicherten Produktionskosten. Vorschaugrenzen im Master Admin konfigurierbar.

Korrekturen **nach** Bestellung: **P5** (OFFEN).

## P3.10 · Bestellung und Abrechnung

**BESCHLOSSEN:** Die Bestellung ist verbindlich. Das **Zahlungsmittel wird hinterlegt und geprüft** — das bedeutet die technische/vertragliche **Zahlungsmittelfähigkeit**, **nicht** die sofortige Belastung der Website-Miete.

**BESCHLOSSEN:** Der Checkout weist wiederkehrende und einmalige Positionen, Abrechnungsperiode, Rabatte, Steuern, Fälligkeit und Kündigungsbedingungen **getrennt** aus. Solange das Veröffentlichungsdatum offen ist, wird der **Auslöser der Miete** erklärt.

**BESCHLOSSEN — Mietbeginn (Website-Abo):**

- Die **erste Mietperiode** beginnt erst mit **erfolgreicher Veröffentlichung** auf der **vereinbarten Kundendomain**.
- Die jeweilige Periode wird **dann im Voraus** abgerechnet.
- Bei ausstehender Freigabe gibt es **keinen** automatischen Mietstart nach sieben Tagen.
- Ein angenommenes und übergebenes **Logo** kann **unabhängig** davon fällig werden.
- Der Kunde soll **keine Mietzeit** durch Erstellung oder verzögerte Umstellung verlieren.

**BESCHLOSSEN:** Auslöser werden je Leistung im Pricebook verwaltet. Für bestehende Vereinbarungen gilt ihre **wirksame Vertragsversion**.

**SPÄTER:** P11/P12 — Zahlungsfehler, fehlende Mitwirkung, landesspezifische Vertragsbedingungen. Master Admin: durchsuchbare Hilfe mit Entscheidungsgründen (Ziel P10B).

## P3.11 · Domain und Einrichtung

**BESCHLOSSEN:** Kunden wählen neue Domain, verbinden eine vorhandene oder transferieren sie. Neue Domains werden **auf den Kunden** registriert.

| Phase | Regel |
| --- | --- |
| Vor Bestellung | **Verfügbarkeit** prüfen |
| Nach Bestellung | **Kostenpflichtige Registrierung** erst nach verbindlicher Bestellung und **Prüfung des hinterlegten Zahlungsmittels** |
| Laufend | **Registrierung** und **reguläre Verlängerung** sind **getrennt** zu prüfen und abzurechnen |

**BESCHLOSSEN:** Bei **Verfügbarkeits- oder Preisänderung** ist **erneut** zu fragen und die **Kundenbestätigung** einzuholen.

**BESCHLOSSEN:** **MAGICKS-Subdomains** ausschließlich für **Vorschauen** — lösen **keine** Website-Miete aus.

| Internes Jahresbudget (Startwert) | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Standarddomain | 15 € | 15 € | 25 € |

Startwerte administrativ änderbar. Aufpreise für teure Endungen und Premiumdomains: **vorherige Preisbestätigung**. DNS und HTTPS automatisiert; bestehende Maildienste beim Wechsel berücksichtigen. Anbietervergleich und Sonderfälle: **P8**.

## P3.12 · Veröffentlichung und Übergabe

**BESCHLOSSEN:** Standard = manuelle Kundenfreigabe; optional automatische Veröffentlichung nach bestandener QA wenn Kunde wählt.

Ablauf (Kurz):

1. QA mehrerer Viewports; Links, Formulare, SEO, Barrierefreiheit, Medien  
2. Korrekturen im Budget oder Eskalation  
3. Freigabemodus, Backup, Veröffentlichung auf Kundendomain  
4. Live/HTTPS prüfen; bei kritischem Fehler kein Mietbeginn  
5. Erste Veröffentlichung = **einmaliger** Abrechnungsbeginn  
6. Übergabe Link, Portal, Domain, Kurzanleitung durch MIA  

Rechtstexte: Vorhandensein prüfen, **keine** Rechtsberatung.

**Ergänzung P4.11:** unabhängige QA vor Kundenpräsentation — Entwickler dürfen nicht allein final freigeben.

## P3.13 · Betreuung, Insights und Zusatzangebote

**BESCHLOSSEN** (ersetzt früheren Vorschlag kostenloser Monatsbericht + drei Betreuungsmodi — [DEC-P3-13-001](../decisions/REGISTER.md#dec-p3-13-001)):

| Bereich | Marktstart |
| --- | --- |
| Grundangebot | MIA-Hilfe 24/7, technische Wartung, Erreichbarkeit, Domain/HTTPS, Backups je Paket, eigene Fehler, Betriebshinweise |
| Interne Potenzialanalyse | quartalsweise (konfigurierbar); einfache Regeln zuerst; KI nur begründet im Budget |
| MAGICKS Insights | Add-on **14,90 €** netto/Monat (Startwert), monatlich kündbar |
| Zusatzangebote | nur freigegebene Kanäle, gültiger Preis, Einwilligungen/Sperrfristen |

Insights: keine erfundenen Zahlen; Empfehlung ≠ automatische Änderung. Einfacher WhatsApp-Link **inklusive**; Business-Anbindung **SPÄTER**.

## Master-Admin-Hilfe (Auszug P3)

Siehe [admin/HILFE.md](../admin/HILFE.md) — Monatsbericht vs. Insights, fehlende Messdaten, Vertriebssperren.

## Prüfbeispiele für die spätere Umsetzung

| Fall | Erwartetes Ergebnis |
| --- | --- |
| Wechsel Formular → MIA | Bestätigte Angaben am richtigen Projekt |
| Zwei Entwürfe, je eine Korrektur (Altregel) | — **ersetzt** durch Bildkorrekturrunden P4.7.1 |
| PRO-Kunde klickt Unterseite in Vorschau | Hinweis Umfang, keine kostenlose Unterseite |
| Logo abgenommen, Domainwechsel läuft | Logo fällig, Miete wartet |
| Auto-Freigabe, HTTPS scheitert | **Kein** Mietbeginn |
| Doppelte Erfolgsmeldung Start | Genau **eine** erste Mietperiode |
| Quartalsprüfung ohne Insights | Kein Monatsbericht/Abbuchung/Änderung |
| Angebot abgelehnt | Sperrfrist greift |
| Insights ohne Vergleichsdaten | Keine erfundenen Raten |

Zusätzliche Checkpoint-Prüffälle: [P4-Website-Engine.md](P4-Website-Engine.md#prüffälle-konzept--für-spätere-tests).

## Übergabe an P4

P4 prüft Wiedererkennung Konzeptbild → Startseite → volle Website; Testfälle ONE/BUSINESS/PRO. P4B externe Gestaltungshilfen; P4C Kataloge. Technik **OFFEN**.