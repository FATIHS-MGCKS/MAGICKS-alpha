# P2 · Pakete, Preise und Monetarisierung

**Status:** Konzept **abgeschlossen** (P2.1–P2.12)
**Version Planungstext:** 1.0 · 21.12.2026

**Ergänzung vom 31.12.2026** · Inklusivspeicher, Medienpakete und Monatsabrechnung nach [P8.85](P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) bis [P8.97](P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen). P13 prüft die Wirtschaftlichkeit.

**Ergänzung vom 01.01.2027** · Bei verzögerter Freischaltung gelten [P8.98](P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) bis [P8.100](P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen). Für Portalbenutzer gelten [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) bis [P8.106](P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites).

**Leseschlüssel:** *Startwert* = vereinbarte, änderbare Einstellung · *Vorschlag* = noch zu prüfen · *Offen* = ausstehend · Beträge **netto EUR**, sofern nicht anders angegeben.

**Hinweis P4.10 / P7A.9.11 / P7A.9.12:** Spalte „SEO“ in P2.2 durch [P4.10](P4-Website-Engine.md#p410--seo-und-geo-grundausstattung) präzisiert. **Keyword-/Wettbewerbsrecherche bei Ersterstellung** in **ONE, BUSINESS, PRO** enthalten ([DEC-P7A-9-11-001](../decisions/REGISTER.md#dec-p7a-9-11-001)) — Teilbudget innerhalb P2.3, **kein** Kundenaufpreis. **Grund-Besucherstatistik** paketgestaffelt ([DEC-P7A-9-12-001](../decisions/REGISTER.md#dec-p7a-9-12-001)). Laufendes **MAGICKS Insights** separat ([P3.13](P3-Kundenreise.md#p313--betreuung-insights-und-zusatzangebote), [MASTERPLAN](../MASTERPLAN.md#magicks-insights-planungsworkstream)).

---

## P2.1 · Tarifstruktur und Abrechnungseinheit

**BESCHLOSSEN:** Ein Konto verwaltet mehrere Unternehmen/Organisationen. **Jede eigenständige Website** hat ein eigenes Abo. Drei Haupttarife mit **gleichem Designqualitätsanspruch**. **Kein** MICRO-Tarif.

| Startwert pro Website | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Monatspreis | 29,90 € | 49,90 € | 89,90 € |
| Vertragsrhythmus (Monatsmodell) | monatlich | monatlich | monatlich |
| Einmalige Ablöse | 699 € | 1.199 € | 2.199 € |

**BESCHLOSSEN:** Hosting, eine Standarddomain, HTTPS und KI-Betreuung in allen Mietpaketen vorgesehen. Monatsmodell zum Periodenende kündbar.

**BESCHLOSSEN (Konzept, teilweise präzisiert in P8):** Feste Standardendungen **.de, .at, .ch, .eu, .com** ([P8.9](P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start)). Weitere reguläre Endungen sind nur dann inklusive, wenn Registrierung **und** Verlängerung in das jährliche Paketbudget passen ([P8.8](P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen)). Die internen Startbudgets betragen jährlich netto **15 € für ONE**, **15 € für BUSINESS** und **25 € für PRO**. Die internationale **MAGICKS-Hauptdomain** und Länderfreigabe bleiben getrennte Themen ([OPEN-QUESTIONS](../OPEN-QUESTIONS.md)).

## P2.2 · Paketumfang und Leistungsgrenzen

| Startkonfiguration | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Inhaltsseiten | 1 | 5 | 15 |
| Sprachen | 1 | 2 | 5 |
| Kontaktformulare | 1 | 3 | 10 |
| Anhänge je Besucheranfrage | 3 | 5 | 10 |
| Alle Anhänge einer Anfrage zusammen | 10 MB | 25 MB | 50 MB |
| Sicherheitsprüfung und geschützte Downloadlinks | inklusive | inklusive | inklusive |
| Aufpreis für die enthaltene Anhangsfunktion | 0 € | 0 € | 0 € |
| Unterschiedliche veröffentlichte Bilder | 20 | 100 | 500 |
| Inklusivspeicher für Medien | 1 GB | 5 GB | 25 GB |
| Katalogeinträge | – | 50 | 500 |
| Katalogkategorien | – | 5 | 30 |
| mobile.de (vorbehaltlich Freigabe) | – | Zusatzleistung | inklusive |
| SEO (Tabelle — siehe P4.10) | Basis | erweitert* | erweitert* |
| Besucherstatistiken | Basis | erweitert | erweitert |
| Versionshistorie im aktiven Abo | 7 Tage | 30 Tage | 90 Tage |

\* *Interpretation: siehe [DEC-P4-10-001](../decisions/REGISTER.md#dec-p4-10-001)*

**Beschlossene Startwerte je Website und Vertrag.** Nach [P8.89](P8-Hosting-und-Domains.md#p889--inklusivspeicher-der-website-tarife) bleiben die Bildgrenzen 20, 100 und 500 bestehen. Die jeweiligen Speichergrenzen sind im Master Admin konfigurierbar. Nach [P8.85](P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) und [P8.92](P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents) zählen gespeicherte Originale einschließlich Papierkorb jeweils einmal zum Speicher. Für die Bildplätze zählen die unterschiedlichen veröffentlichten Bilder der Website. Technische Kopien, Varianten und ausschließlich historische Bilder bleiben bei beiden Kundengrenzen außen vor. Besucheranhänge folgen separaten Regeln.

**Formulare auf Kundenwebsites.** Die Weiterleitung an verifizierte Empfänger, der optionale Ersatzweg und der Spam-Schutz sind in allen drei Mietpaketen enthalten. Bestätigungsmail an Besucher und Anhänge sind je Formular optional, standardmäßig ausgeschaltet und ohne Aufpreis. Bei Anhängen gelten Dateianzahl und Gesamtgröße gleichzeitig. Die konfigurierbaren Grenzen gelten je Anfrage und sind unabhängig vom Bilderkontingent. Der Preisvorschlag für ein weiteres Formular in [P2.5](#p25--zusatzleistungen) bleibt davon unberührt. Zustellung, Schutz und Fristen nach [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.48](P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen).

**BESCHLOSSEN:** Impressum und Datenschutz **zusätzlich** zu Inhaltsseitenlimit. Galerien, WhatsApp, Karten, Social-Links, externe Terminbuchung für alle Pakete. Keine MAGICKS-Werbung auf Kundenwebsites.

**OFFEN:** Zählweise Produktdetailseiten und übersetzte Seiten (P4/P4C). mobile.de erst nach technischer/wirtschaftlicher/lizenzlicher Freigabe sichtbar.

Versionshistorie unabhängig von 90-Tage-Wiederherstellung nach Vertragsende (P1.7).

## P2.3 · Erstellungskosten und laufende Marge

Kostenarten und Margenlogik bleiben maßgeblich; **hybride Zuordnung** und Master-Admin-Auswertung — [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse).

| Je Website | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Zielkosten Ersterstellung | 5 € | 10 € | 20 € |
| Harte Obergrenze Ersterstellung | 10 € | 20 € | 35 € |
| Laufende Direktkosten/Monat (80-%-Zielmarge) | 5,98 € | 9,98 € | 17,98 € |
| Deckungsbeitrag zum Listenpreis | 23,92 € | 39,92 € | 71,92 € |

**PLANWERT:** 80 % Marge vor Akquise/Fixkosten. Direktkosten inkl. Zahlung, Domainanteil, Hosting, Support. Nur Rest für laufende KI-Aufträge.

Für die Deckungsrechnung des ersten Monats nach [P8.11](P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) gilt der volle Jahreseinkauf der Inklusivdomain. Vom Monatswert der Direktkosten ist zuvor nur der bereits enthaltene **Domainanteil dieses Monats** abzuziehen. Die Zahlung und die periodenbezogene Auswertung werden getrennt dargestellt.

**BESCHLOSSEN:** Vor kostenpflichtigen Schritten Budget prüfen und reservieren (auch parallel). Agenten erhöhen Limits nicht selbst; bei Überschreitung Eskalation; interne Fehlkalkulation löst keine Zusatzbuchung aus.

Warnschwellen/Modelle: **P6**, **P7**.

## P2.4 · KI-Verbrauch und Änderungskontingente

| Monatliche Leistung | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Einfache Änderungen | Fair Use | Fair Use | Fair Use |
| Standardänderungen | 10 | 30 | 60 |
| Umfangreiche Änderungen | 2 | 5 | 10 |
| KI-Content-Service | 24/7 | 24/7 | 24/7 |

**BESCHLOSSEN:** MAGICKS-Fehler verbrauchen kein Kundenkontingent. Kein separates öffentliches KI-Bildkontingent. Komplettes Redesign = kostenpflichtige Einzelleistung ([P5.12](P5-Aenderungen.md#p512--redesign-mit-treuevorteilen), [DEC-P5-12-001](../decisions/REGISTER.md#dec-p5-12-001)).

**BESCHLOSSEN (P5):** Fair Use, Klassifizierung, Sammelaufträge, Verfall, Nachbuchung und Anzeige vor Bestätigung — [P5-Aenderungen.md](P5-Aenderungen.md). Konkrete Fair-Use-Zahlen: **P7B**.

## P2.5 · Zusatzleistungen

**BESCHLOSSEN · konfigurierbare Netto-Startwerte für Domains** gemäß [P8.16](P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus). Die Jahrespreise gelten je Domain.

| Leistung | Kundenpreis netto | Abrechnung |
| --- | ---: | --- |
| Erste reguläre Standarddomain der Mietwebsite | enthalten | Keine separate Rechnung |
| Weitere reguläre Standarddomain bei aktiver Mietwebsite | 39,90 € je Jahr | Zwölf Monate im Voraus |
| Eigenständige Standarddomain mit Verwaltung | 79,90 € je Jahr | Zwölf Monate im Voraus |
| Premiumdomain | Individuelles Angebot | Jährlich im Voraus |
| Ausgehender Domaintransfer | 0,00 € eigene Gebühr | Mögliche Fremdkosten gesondert klären |

Das monatlich kündbare Website-Modell bleibt bestehen. Vor kostenpflichtiger Beauftragung gelten die erforderliche Bestätigung und die wirksame Vertragsversion. Für Restlaufzeit und Verlängerung gelten [P8.17](P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung) und [P8.18](P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust). Der frühere Vorschlag von 1,90 € monatlich pro weiterer Domain ist überholt.

Für eine aufpreispflichtige Hauptdomain gilt nach Prüfung der Inklusivregeln der positive Mehrbetrag über dem Paketbudget zuzüglich **30 % auf diesen Mehrbetrag** als Startwert. Der Aufpreis von 39,00 € im Beispiel aus [P8.10](P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag) gehört zur Hauptdomain. Die weitere reguläre Standarddomain hat einen eigenen Jahrespreis von 39,90 €.

**Medienpakete für ONE, BUSINESS und PRO** · Beschlossene konfigurierbare Planwerte nach [P8.87](P8-Hosting-und-Domains.md#p887--kostenpflichtige-speichererweiterungen) und [P8.88](P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete). Alle Beträge gelten zusätzlich je Website und Monat. P13 prüft die Wirtschaftlichkeit.

| Zusätzlicher Speicher | Zusätzliche Bildplätze für die Website | Monatspreis netto |
| ---: | ---: | ---: |
| 5 GB | 100 | 6,90 € |
| 10 GB | 200 | 9,90 € |
| 25 GB | 500 | 19,90 € |
| 50 GB | 1.000 | 29,90 € |
| 100 GB | 2.000 | 49,90 € |

Pakete lassen sich kombinieren. Beide Bestandteile sind im Master Admin unabhängig einstellbar. Zusätzliche KI-Bildgenerierungen sind nicht enthalten. Die günstigste passende Kombination gemäß [P8.96](P8-Hosting-und-Domains.md#p896--empfehlung-der-günstigsten-passenden-medienpakete) einschließlich der wirksamen Rabatte und Vertragsbedingungen vor Bestätigung anzeigen. Keine automatische Buchung.

Im Monatsmodell Erweiterungen nach erfolgreicher Buchung sofort freischalten. Den anteiligen Aufpreis für die Restperiode nach [P8.97](P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen) über die reguläre Rechnung erfassen. Der Stichtag bleibt unverändert. Verkleinerungen und Kündigungen von Medienpaketen wirken zum Periodenende. Für Überschreitungen nach der Umstellung gelten [P8.90](P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente). Jahreszahlung und Pause bleiben für P11 bis P11C offen. Verbindliche Freigabe durch den Hauptbenutzer. Den Aufpreis erst ab vollständiger Nutzbarkeit beider Kontingente gemäß [P8.98](P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) ansetzen. Storno offener Vorgänge nach [P8.99](P8-Hosting-und-Domains.md#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung) und Mehrfachbuchungen nach [P8.100](P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) prüfen.

**Vorschlag — einzeln konfigurierbar, rabattierbar, tarifabhängig:**

| Leistung | Preis | Abrechnung |
| --- | ---: | --- |
| Weitere Inhaltsseite | 2,90 € | monatlich |
| Weitere Sprache | 4,90 € | monatlich |
| Weitere 50 Katalogeinträge | 4,90 € | monatlich |
| Weiteres Kontaktformular | 0,99 € | monatlich |
| mobile.de für BUSINESS | 9,90 € | monatlich, bedingt |
| 10 Standardänderungen | 4,90 € | einmalig |
| 5 umfangreiche Änderungen | 9,90 € | einmalig |
| Redesign ONE / BUSINESS / PRO | **99 € / 149 € / 199 €** | einmalig (Netto-**Planwerte**, [P5.12](P5-Aenderungen.md#p512--redesign-mit-treuevorteilen), [DEC-P5-12-001](../decisions/REGISTER.md#dec-p5-12-001); frühere Redesign-Vorschläge historisch nur im Register) |

**BESCHLOSSEN:** Website beim Redesign bis Freigabe online. Treuerabatt-Staffel und Wartezeiten: [P5.12](P5-Aenderungen.md#p512--redesign-mit-treuevorteilen). Zusatzkauf nur mit Zustimmung; bei Grenzüberschreitung Optionen mit Preis zeigen.

## P2.6 · Internationale Preise

**BESCHLOSSEN — Priorität:**

1. Individuelle Vertrags-/Kundenkondition
2. Länderpreis
3. Regionaler Preis
4. Globaler Standardpreis

Master Admin steuert Märkte, Währungen, Umrechnung, Mindestpreise. UI-Sprache allein ≠ Vertragsmarkt. Bestandsverträge bei regulären Preisänderungen geschützt.

**OFFEN:** Markt-Zuordnung, Steuer, Rundung.

## P2.7 · Rabatte, Empfehlungen, Jahreszahlung

**BESCHLOSSEN (Rahmen):** Prozent-/Festrabatte, zeitlich begrenzt/dauerhaft, Codes, Serien, Kampagnen mit Historie — konfigurierbar (Zielgruppe, Land, Paket, Kombinierbarkeit).

**Empfehlungsprogramm (Marktstart angestrebt):** Link/Code, Guthaben, Missbrauchsschutz, Auswertung. **PLANWERT:** 20 € Guthaben Werbender + 20 % Nachlass erster Monat; Freigabe Prämie nach 3 bezahlten Monaten **Vorschlag**.

**OFFEN:** Jahreszahlung, Erstattung, Rückbuchung.

**Jahreszahlung (2 Gratismonate — PLANWERT):**

| Jahresmodell | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Vorauszahlung | 299 € | 499 € | 899 € |
| Ersparnis vs. 12 Monatsraten | 59,80 € | 99,80 € | 179,80 € |

**OFFEN vor Veröffentlichung:** Wirkung von Kündigung, Pause, Ablöse, Erstattung, Tarifwechsel auf vorausbezahlte Zeit.

## P2.8 · Pause und Reaktivierung

**Startwert:** 9,90 € je Monat bei unbegrenzter Pausendauer und monatlicher Kündbarkeit **während der Pause**.

**BESCHLOSSEN — Pause ≠ Kündigung:**

| Zustand | Bedeutung |
| --- | --- |
| **Pause** | Reduzierte Pausengebühr; Projektstand, Domain, SSL, Backup, Portal bleiben; KI-Bearbeitung und externe Synchronisierung **ruhen** |
| **Kündigung** | Vertragsende; Website offline nach bezahlter Laufzeit; **90-Tage-Wiederherstellungsfenster** gemäß P1.7 — das sind **keine** Kündigungsfrist und **kein** Pausenersatz |

**BESCHLOSSEN:** Reaktivierung aus der Pause jederzeit **ohne Wiederherstellungsgebühr**.

Kunden wählen zwischen abgeschalteter Website, Hinweisseite (Logo + Kontakt) oder Saisonseite (Datum/Countdown). Beginn und Ende planbar, auch jährlich wiederkehrend. Vor dem Wechsel des Pausenmodus: **Benachrichtigung**.

**PLANWERT — Beispiel:** fünf volle Pausenmonate → 49,50 € Pausengebühr.

**BESCHLOSSEN:** Bei **Kündigung** endet das vereinbarte Wiederherstellungsfenster nach **90 Tagen ab Vertragsende** (nicht unbegrenzt wie bei Pause). Kosten der notwendigen Verlängerung einer enthaltenen Standarddomain bis zum bezahlten Ende trägt MAGICKS gemäß [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende). Keine Zusatzrechnung, P13 berücksichtigt die tatsächlichen Kosten.

**OFFEN:** taggenaue Abrechnung, Zeitzone, Zusatzabos während Pause, Jahresguthaben, Neustart externer Synchronisierungen.

## P2.9 · Ablöse und optionales Hosting

**BESCHLOSSEN:** Feste Ablösepreise aus P2.1 schützen das Mietmodell. **Bisherige Mietdauer senkt die Ablöse nicht automatisch.** Individuelle Nachlässe sind möglich.

**PLANWERT:** Optionaler Kalkulationsfaktor von etwa **24 Monatsmieten** darf die festgelegten Ablösepreise **nicht unbemerkt überschreiben**.

**BESCHLOSSEN:** Kauf während der Laufzeit und innerhalb von **90 Tagen nach Vertragsende**.

**BESCHLOSSEN — unabhängig von Ablöse:**

- **Eigene Kundendomain** und **selbst bereitgestellte Inhalte** erhält der Kunde auch **ohne** Kauf der Website zurück (P1.6).
- Mit Ablöse: übertragbare Website-Dateien und vereinbarte Nutzungsrechte.
- **Ausgeschlossen** von Ablöse: Plattform, KI-Betreuung, Website Engine.

**BESCHLOSSEN:** Vor dem Kauf ausweisen, welche Formulare, Lizenzen und Katalogintegrationen nach Hosterwechsel weiter funktionieren.

| Optionaler Anschlussbetrieb (Vorschlag) | Preis pro Monat | Leistungsentwurf |
| --- | ---: | --- |
| HOST | 7,90 € | Hosting, Standarddomain, HTTPS, Backups, Basisüberwachung |
| HOST PLUS | 14,90 € | Zusätzlich Kontaktformularbetrieb und erweiterte Überwachung |

## P2.10 · Wirtschaftlichkeit und Wachstum

**BESCHLOSSEN:** Im Master Admin einstellbares Amortisationsziel von höchstens **sechs Monaten** für aggressives Wachstum. Auswertungsrahmen Dashboard und Kostenseite — [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse); **Hochrechnung** ohne P7B-Messwerte **zurückgestellt** ([MASTERPLAN](../MASTERPLAN.md#p13--wirtschaftlichkeit-planung)). Weitere Profilvorschläge: zwei Monate (Profitabilität), drei Monate (ausgewogenes Wachstum) sowie frei gewählte Werte. Das Profil allein **autorisiert keine Werbeausgaben**.

### Belastungsrechnung je Website

**Berechnungsannahmen (PLANWERT):**

- Durchgehende Nutzung über den betrachteten Zeitraum
- Volle monatliche Direktkosten gemäß P2.3
- **Maximale** Ersterstellung (harte Obergrenze P2.3)
- Die ersten beiden Tabellenzeilen unten enthalten **keine** allgemeine Akquisekosten
- Zeile „Erster Monat mit 20 % Nachlass und 20 € Prämie“ simuliert **sofortige volle Belastung** durch Empfehlungs-/Rabattprogramm (P2.7)

**Nicht in den Tabellen enthalten — separat abzuziehen:**

- Domainrestkosten
- Speicherung nach Kündigung
- Fixkosten des Betriebs
- Kosten nicht konvertierter Vorschauen
- Zurechenbarer Vertriebsaufwand je gewonnenem Kunden

| Ergebnis | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Erster Monat nach Ersterstellung | 13,92 € | 19,92 € | 36,92 € |
| Erster Monat mit 20 % Nachlass und 20 € Prämie | −12,06 € | −10,06 € | −1,06 € |
| Zwölf reguläre Monatsraten nach Erstellung | 277,04 € | 459,04 € | 828,04 € |
| Jahresmodell mit zwei Gratismonaten nach Erstellung | 217,24 € | 359,24 € | 648,24 € |

**Wirtschaftliches Risiko:** Frühkündigungen, Rabatte und Prämien können Ergebnisse verschlechtern; Grenzen sind Rechenwerte **vor** weiteren Abzügen.

### Maximale Akquisekosten bei sechs Monaten

**Formel (PLANWERT):** Rechnerische Grenze = in sechs Monaten verdienter Nettoerlös abzüglich sechs Monatsdirektkosten und Ersterstellung.

**Jahresmodell:** Für sechs Monate wird **die Hälfte des Jahrespreises** als Erlös angesetzt. Die Vorauszahlung verbessert die Liquidität; der verbleibende Leistungszeitraum verursacht weiter Kosten.

| Akquise je Website | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Monatsmodell, rechnerische Grenze | 133,52 € | 219,52 € | 396,52 € |
| Monatsmodell, vorgeschlagener Richtwert | 120 € | 200 € | 350 € |
| Jahresmodell, rechnerische Grenze | 103,62 € | 169,62 € | 306,62 € |

### Zwölfmonatige und Jahreszahlungslogik

**PLANWERT:** Bei unveränderten Kosten und zehn bezahlten Monatsraten für zwölf Monate beträgt die laufende Marge **76 %**.

**PLANWERT:** Für **80 %** Zielmarge dürfte der laufende Aufwand im Jahresmodell im Mittel höchstens **ein Sechzigstel des Jahrespreises pro Monat** betragen.

**Hinweis:** Die Akquise-Richtwerte des Monatsmodells sind für das Jahresmodell **zu hoch** — getrennt kalkulieren.

### Weitere wirtschaftliche Prüfungen

Die Deckungsrechnung aus [P8.11](P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) berücksichtigt den Jahresbetrag der Inklusivdomain einmalig. Die Planwerte in P2.10 bleiben erhalten. Daraus folgt keine Rentabilitätsgarantie.

**OFFEN / später:** Nach Markt, Tarif, Kanal und Startmonat realisierte Beiträge inkl. Abwanderung prüfen. Bei mehreren Websites pro Kunde gemeinsame Werbekosten nur **einmal** zuordnen.

**P5 und P7** prüfen zusätzlich, ob versprochene Kontingente bei hoher Nutzung in die direkten Kosten passen.

**OFFENE Belastungstests:** häufiger Katalogwechsel; Übergabe einer Website mit externen Diensten.

## P2.11 · Master Admin und Pricebook

**BESCHLOSSEN:** Der Master Admin verwaltet Produkte, Pakete, Preise, **Leistungsberechtigungen**, Add-ons, Rabatte, Verträge, Abrechnung, KI-Budgets, Wachstumsziele, Empfehlungen, Rentabilität und **Änderungshistorie**. Kommerzielle Grenzen müssen **ohne Codeänderung** bearbeitbar sein. Die Einstellungen umfassen das Jahresbudget nach [P8.8](P8-Hosting-und-Domains.md#p88--inklusivdomain-und-dynamische-preisgrenzen), die Standardliste nach [P8.9](P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start), den Aufschlag nach [P8.10](P8-Hosting-und-Domains.md#p810--sonderendungen-premiumangebote-und-aufschlag) und die [Startpreise in P2.5](#p25--zusatzleistungen). Die Anbietersteuerung erfolgt im **Domain-Gateway** nach [P8.7](P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway).

Die Paketgrenzen für Anhänge aus [P8.42](P8-Hosting-und-Domains.md#p842--inklusivumfang-und-grenzen-pro-anfrage) sind über das Pricebook erweiterbar. Für Erweiterungen sind keine Preise beschlossen. Im Master Admin die Kosten für Versand, Prüfung, Speicherung und Übertragung getrennt von geschätzten Einsparungen nach [P8.38](P8-Hosting-und-Domains.md#p838--mehrstufiger-schutz-vor-formularmissbrauch) ausweisen.

Die Grenzen je Anfrage und der Gesamtverbrauch je Paket sind getrennt. Für [P8.48](P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen) bleiben die Werte bis zu Kosten- und Lastmessungen offen. Individuelle Erhöhungen im Master Admin ermöglichen. Das Erreichen einer Grenze löst keinen kostenpflichtigen Zukauf aus.

Medienkontingente nach [P8.88](P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete) und [P8.89](P8-Hosting-und-Domains.md#p889--inklusivspeicher-der-website-tarife) getrennt von den Grenzen für Formularanhänge pflegen. Die Buchung eines Medienpakets verändert keine Formularlimits. Individuelle Sonderkontingente und kostenlose Erhöhungen je Website ermöglichen. Preis und Leistungsumfang an die wirksame Vertragsversion binden.

### Vertragsversionierung und Bestandskundenschutz

**BESCHLOSSEN:**

- Für die Ausführung zählt die jeweils **wirksame Vertragsversion** (inkl. Zusatzleistungen und Sonderkonditionen).
- Preisseite und Checkout verwenden das **gültige Angebot** für Neukunden.
- Portal, Abrechnung und KI verwenden die **wirksame Vertragsversion** des Kunden.
- **Bestandsverträge** wechseln bei Angebotsänderungen **nur** über eine gezielte, zulässige **Migration** — keine stillschweigende Verschlechterung oder automatische Preiserhöhung auf laufende Perioden.

### Preisänderungen für bestehende Verträge

**BESCHLOSSEN für alle MAGICKS-Produkte.** Die Beschlüsse [P8B.63](P8B-MAGICKS-Mail.md#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) bis [P8B.69](P8B-MAGICKS-Mail.md#p8b69--vertragsänderungen-während-der-ankündigungsfrist) gelten für Website, Hosting, Domains, Mail und weitere Leistungen. Der Owner gibt Verkaufspreise ausdrücklich frei. Eine Änderung der Einkaufskosten nach [P8B.62](P8B-MAGICKS-Mail.md#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) löst keine Kundenpreisanpassung aus. Ein geändertes Neukundenangebot lässt laufende Verträge unberührt. Für eine zulässige Umstellung die wirksame Vertragsversion samt Zusatzleistungen und Sonderkonditionen fortschreiben.

| Fall | Regel im zentralen Pricebook |
| --- | --- |
| Geplante Erhöhung nach [P8B.63](P8B-MAGICKS-Mail.md#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) | Mindestens 60 Tage im Voraus per E-Mail und im Kundenportal ankündigen. Bisherigen und neuen Preis, Grund, monatliche Mehrkosten, Termin und Optionen für Kündigung sowie gegebenenfalls Zustimmung zeigen. MIA erklärt die Änderung. 14 Tage vor Wirksamkeit erinnern. |
| Zustellfehler nach [P8B.64](P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) | Vorübergehende Fehler erneut versuchen. Bei dauerhaftem Fehler im Portal warnen, Adresse über MIA aktualisieren lassen und offene Fälle intern vorlegen. Dem Notfallkontakt nur das Erreichbarkeitsproblem melden. Ab nachweisbarer Benachrichtigung die 60 Tage neu zählen. Bis zur wirksamen Änderung den bisherigen Preis beibehalten. |
| Ablehnung oder fehlende erforderliche Zustimmung nach [P8B.65](P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) | Schweigen nicht als automatische Zustimmung behandeln. Bisherigen Vertrag zunächst fortführen, Alternativen und die gesonderte Kündigung betroffener Zusatzleistungen erläutern. Unwirtschaftliche Verträge kennzeichnen. Ordentliche Kündigung durch MAGICKS nur nach gesonderter Owner-Freigabe im zulässigen Rahmen. |
| Wirksamkeit nach [P8B.66](P8B-MAGICKS-Mail.md#p8b66--wirksamkeitsdatum-einer-preiserhöhung) | Frühestens zum nächsten regulären Abrechnungsbeginn nach Fristablauf und mit den erforderlichen Zustimmungen. Bezahlte Zeiträume einschließlich Jahresperioden schützen. Keine rückwirkende Belastung. Preis und genaues Datum im Portal zeigen. |
| Dauerhafte Preissenkung nach [P8B.67](P8B-MAGICKS-Mail.md#p8b67--dauerhafte-preissenkungen-für-bestandskunden) | Bei gleichem Umfang automatisch den günstigeren Preis ab nächster regulärer Periode übernehmen. Bessere Sonderkonditionen erhalten. Per E-Mail und im Portal informieren. Keine 60 Tage Wartezeit und keine Erstattung vergangener oder bereits bezahlter Zeiträume. Befristete Neukundenaktionen und Rabattkampagnen ausnehmen. |
| Gemeinsame Mitteilung nach [P8B.68](P8B-MAGICKS-Mail.md#p8b68--gebündelte-preisankündigungen) | Nach Unternehmen und zuständigem Vertragsverantwortlichen bündeln. Positionen, alte und neue Gesamtkosten sowie monatliche und jährliche Differenz zeigen. Termine und Zustimmungen einzeln führen. Details im Portal anzeigen. |
| Geänderter Bestand nach [P8B.69](P8B-MAGICKS-Mail.md#p8b69--vertragsänderungen-während-der-ankündigungsfrist) | Kostenverlauf im Portal neu berechnen. Gekündigte Leistungen ab Vertragsende entfernen und Neubuchungen zu bestätigten Bedingungen aufnehmen. Bei nachträglich höherem Einzelpreis für diese Position neu ankündigen. Andere Fristen bleiben unverändert. |

Beim Abgleich Freigabe des Owners, Versand, Nachweis der Benachrichtigung, erforderliche Kundenzustimmung und tatsächlich wirksame Vertragsversion getrennt dokumentieren. Eine anteilige Berechnung ausdrücklich neu gebuchter Leistungen ab Nutzbarkeit bleibt möglich. Die Beispiele zur Preissenkung in [P8B.67](P8B-MAGICKS-Mail.md#p8b67--dauerhafte-preissenkungen-für-bestandskunden) und [P8B.68](P8B-MAGICKS-Mail.md#p8b68--gebündelte-preisankündigungen) ändern keine Listenpreise.

**OFFEN.** P11–P11C prüfen Abrechnung, Stichtage, Pausen und die Ausgestaltung einer Jahreszahlung. P12 prüft je Markt und Vertrag die Zulässigkeit, Mitteilungstexte, Nachweise, Fristen und Kündigungsbedingungen. Der MAGICKS-Standard von 60 Tagen lässt weitergehende Anforderungen unberührt.

### Veröffentlichungsprozess einer Pricebook-Änderung

1. **Entwurf** anlegen; Felder, Übersetzungen, Reihenfolge, Sichtbarkeit sowie technische Berechtigungen prüfen.
2. In der **Vorschau** betroffene Verträge, **Umsatzwirkung**, **Kostenrisiken** und Konflikte zeigen.
3. Zielgruppe, Gültigkeitsbeginn und bei Bedarf Aktionsende festlegen.
4. **Rollenrechte** prüfen; kritische Änderungen zusätzlich bestätigen; neue Version veröffentlichen.
5. Live-Systeme: Checkout/Preisseite → gültiges Angebot; Portal/Abrechnung/KI → Vertragsversion.
6. **Zahlungsanbieter abgleichen**; Abweichungen sichtbar machen; Änderungen mit Verantwortlichem und Zeitpunkt protokollieren — Korrekturen **historisch nachvollziehbar**.

### Prüffälle für die spätere Umsetzung

- **BUSINESS** steigt von fünf auf acht Seiten im Angebot. Ein Altvertrag mit fünf Seiten bleibt bis zur wirksamen Umstellung begrenzt. Danach darf der Agent eine sechste Seite erstellen.
- Ein Kunde hat das **Seitenlimit** erreicht. Der Agent zeigt Optionen. Ohne Bestätigung entstehen weder Zusatzkosten noch zusätzliche Rechte.
- Eine **Preisänderung nur für Neukunden** verändert keine laufende Rechnung. Der neue Preis erscheint erst zum festgelegten Zeitpunkt.
- **Während der Pause** zeigt das Portal den vereinbarten Zustand; Agenten führen **keine kostenpflichtige Inhaltsänderung** aus.
- Bei **Kündigung nach einem Monat** bleibt der Projektstand **90 Tage wiederherstellbar**. Eine nicht verdiente Empfehlungsprämie bleibt gesperrt, sofern die vorgeschlagene Wartefrist (drei bezahlte Monate) beschlossen wird.

Siehe auch [REGISTER](../decisions/REGISTER.md).

## P2.12 · Portalbenutzer und MAGICKS Mail

### Portalbenutzer je Website-Abo

**BESCHLOSSEN** ([P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer)):

| Paket | Inklusive Benutzer (Hauptbenutzer zählt mit) |
| --- | ---: |
| ONE | 1 |
| BUSINESS | 3 |
| PRO | 10 |

Jeder **zusätzliche** Benutzer **1,99 €** netto monatlich bei Aktivierung nach **ausdrücklicher Kostenbestätigung** des Hauptbenutzers vor Versand. Pricebook konfigurierbar. Interner Support zählt nicht. **Keine** zusätzlichen KI- oder Änderungskontingente durch Zusatznutzer.

**Beispiel (Abnahme P0B.16):** ONE mit Hauptbenutzer plus einer weiteren Person → 1,99 € monatlich zusätzlich nach Zustimmung und Aktivierung, **gleiches** Website-Kontingent. BUSINESS mit Hauptbenutzer plus zwei weiteren Personen → **drei Plätze enthalten**.

Je Website gilt die einfache Benutzerverwaltung aus [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website). Beim Austausch nach [P8.103](P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen) denselben Platz weiterverwenden. Bei ersatzlosem Wegfall kündigt MAGICKS nicht benötigte Zusatzplätze nach [P8.104](P8-Hosting-und-Domains.md#p8104--automatische-anpassung-bezahlter-benutzerplätze) automatisch zum Periodenende. Bis dahin bezahlte Plätze weiterverwenden und den künftigen Bedarf abgleichen. Der Zugang der entfernten Person endet sofort.

Gemäß [P8.105](P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) zunächst enthaltene und bezahlte Plätze nutzen. Offene, widerrufene oder verfallene Einladungen allein kosten nichts. Nur bei erfolgreicher Aktivierung eines neu benötigten bezahlten Platzes den ersten Monat ab diesem Zeitpunkt anteilig berechnen. Preise und Vertragsversion nach [P2.11](#p211--master-admin-und-pricebook) wahren. Rundung, Stichtag und Sonderperioden bleiben für P11 bis P11C offen.

Der reine Abruf eines geschützten Formularanhangs mit Einmalcode nach [P8.44](P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) ist in ONE, BUSINESS und PRO ohne Aufpreis enthalten. Er zählt nicht als zusätzlicher Portalbenutzer und erfordert kein MAGICKS-Mail-Postfach. Die Preise und Zustimmungsregeln für echte zusätzliche Benutzer gelten unverändert.

### MAGICKS Mail (Zusatzprodukt)

**BESCHLOSSEN — administrativ konfigurierbare Startpreise** (Pricebook / Master Admin):

| Leistung | Startpreis (netto) |
| --- | ---: |
| Erstes Postfach je Unternehmensdomain | 9,99 € monatlich |
| Jedes weitere Postfach derselben Domain | 4,99 € monatlich |

**BESCHLOSSEN** · [P8B.2](P8B-MAGICKS-Mail.md#p8b2--speicherstufen-je-postfach) · Startpreise netto je Postfach und Monat. Die Stufen bezeichnen die gesamte Postfachgröße. Der Aufpreis gilt für genau eine Stufe und das ausgewählte Postfach.

| Speicher | Aufpreis | Erstes Postfach | Weiteres derselben Domain |
| --- | ---: | ---: | ---: |
| 25 GB | inklusive | 9,99 € | 4,99 € |
| 50 GB | 2,99 € | 12,98 € | 7,98 € |
| 100 GB | 7,99 € | 17,98 € | 12,98 € |

Speicherstufen und Preise sind im Master Admin konfigurierbar. [P2.11](#p211--master-admin-und-pricebook) schützt laufende Verträge. Nach ausdrücklicher Kostenbestätigung des Hauptbenutzers nur den anteiligen Mehrpreis ab nachgewiesener Nutzbarkeit berechnen. Für 50 auf 100 GB sind das monatlich 5,00 € Unterschied. Die gemeinsame Logik nach [P8B.5](P8B-MAGICKS-Mail.md#p8b5--freischaltung-und-abrechnung-einer-erweiterung) berührt keine Website-Medienkontingente. [P8B.4](P8B-MAGICKS-Mail.md#p8b4--speichererweiterung-verkleinern-oder-kündigen) regelt die Reduzierung am Periodenende und die bedingte kostenlose Kulanz. P11–P11C klären Rundung und Sonderfälle.

Die Erweiterungen enden bei Umwandlung oder Kündigung des Postfachs gemäß [P8B.8](P8B-MAGICKS-Mail.md#p8b8--ein-postfach-in-einen-alias-umwandeln) und [P8B.9](P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen) zum Periodenende. [P8B.7](P8B-MAGICKS-Mail.md#p8b7--einen-alias-in-ein-postfach-umwandeln) regelt den umgekehrten Wechsel. Die Reihenfolge der Postfachpreise je Domain bleibt erhalten. Der eingeschränkte Portalzugang aus [P8B.10](P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen) ist bei fortgeführtem Mailvertrag kostenlos.

Nach [P8B.16](P8B-MAGICKS-Mail.md#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.18](P8B-MAGICKS-Mail.md#p8b18--sammelbestellung-und-getrennte-freischaltung) bestätigt der Hauptbenutzer die Gesamtkosten einschließlich möglicher Teilerfolge. Nur nachweislich bereitgestellte Postfächer berechnen. Der Grundpreis fällt genau einmal je Unternehmensdomain ab dem ersten nutzbaren Postfach an. Weitere Postfächer anteilig berechnen. Beispiel mit 25, 50, 100, 25 und 25 GB bei vollständiger Freischaltung monatlich 40,93 € netto. Fehlt noch ein 25-GB-Postfach, beträgt der Monatswert 35,94 € netto vor zeitanteiliger Abrechnung.

Ersatzlink, zulässige Umbenennung, Notfallkontakt und enthaltener Spam- und Virenschutz verursachen keinen Aufpreis. Die Auswertung nach [P8B.30](P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) nutzt dieselben Vertragsversionen und Einnahmen.

Bei bestätigtem Domainverlust die Berechnung betroffener Postfächer samt Speichererweiterungen nach [P8B.32](P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) stoppen. Die 30 Tage nach [P8B.33](P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust) oder [P8B.37](P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), geschützter Export, laufende Rettung und DNS-Überwachung sind kostenlos. Bei Rückgewinnung nach [P8B.34](P8B-MAGICKS-Mail.md#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain) keine neue Einrichtungs- oder Reaktivierungsgebühr und keine Nachbelastung der Ausfallzeit. Erst ab tatsächlicher Nutzbarkeit wieder abrechnen. Nach regulärer Kündigung erfordert die kostenpflichtige Reaktivierung eine ausdrückliche Bestätigung. Neue Postfächer und kostenlose Aliasse nach [P8B.38](P8B-MAGICKS-Mail.md#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden) unterscheiden. Zeitanteile und Korrekturen in P11–P11C, Anbieterkosten in P13 prüfen.

Die Mailhilfe nach [P8B.48](P8B-MAGICKS-Mail.md#p8b48--leistungsumfang-des-enthaltenen-mail-supports) und [P8B.49](P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) ist enthalten. Sie verbraucht kein Änderungskontingent nach [P2.4](#p24--ki-verbrauch-und-änderungskontingente) und erfordert keinen zusätzlichen Website-Platz. Abwesenheitsnotiz und zulässige Weiterleitung sind bei geeigneter Unterstützung nach [P8B.56](P8B-MAGICKS-Mail.md#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.60](P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) ohne Aufpreis vorgesehen.

Eine Anfrage nach [P8B.50](P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) verursacht keine Kosten. Für die aktuelle Staffel gilt je Postfach und Monat der folgende Nettopreisunterschied. Von 25 auf insgesamt 50 GB steigt der Preis um 2,99 €. Von 50 auf insgesamt 100 GB steigt er um weitere 5,00 € (7,99 € abzüglich 2,99 €). Nach ausdrücklicher Genehmigung des Hauptbenutzers nur den wirksamen Mehrpreis ab Nutzbarkeit für die Restperiode anteilig berechnen. Vertragsversion und bisherige Aufpreise berücksichtigen.

**OFFEN** · Endgültige Auswahl unter den Kandidaten aus [P8B.1](P8B-MAGICKS-Mail.md#p8b1--ein-externer-anbieter-für-magicks-mail), Einkaufskosten und technische Umsetzung. [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) vor dem Verkauf prüfen.

Aliasse und Einrichtung **inklusive**. Kontaktformular-Weiterleitung **inklusive** (Grundangebot Website). **Portalzugänge** und **Mailboxen** getrennt berechnen.

**BESCHLOSSEN — Preislogik:** Bei Wegfall des ersten Postfachs einer Domain rückt eines der verbleibenden zum **Grundpreis** (9,99 €) nach. Vor jeder Änderung Preisfolge transparent zeigen.

Nach [P8B.70](P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) rückt erst zum wirksamen Ende das am längsten durchgehend aktive verbleibende Postfach derselben Domain nach. Bei Gleichstand zählt die ursprüngliche Bestellreihenfolge. Verbleibende Speicheraufpreise bleiben am jeweiligen Postfach. Ein Widerruf vor Vertragsende bewahrt die Zuordnung. Nach [P8B.71](P8B-MAGICKS-Mail.md#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung) zählt eine spätere Reaktivierung nach regulärer Kündigung als weiteres Postfach, solange ein anderes aktiv ist. Sonst gilt der Grundpreis. Ausdrückliche Kostenbestätigung, keine Reaktivierungsgebühr und keine Nachzahlung für inaktive Zeit.

Bei [P8B.72](P8B-MAGICKS-Mail.md#p8b72--mehrere-postfächer-gemeinsam-kündigen) bis [P8B.75](P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) Gesamtkosten für die Auswahl zeigen. Bei Kündigungen jeden wirksamen Abgang berücksichtigen. Neue Postfächer und größere Speicherstufen erst ab jeweiliger Nutzbarkeit berechnen. Bei Verkleinerungen die Periodenenden und mögliche technische Kulanz getrennt abgleichen. Zehn aktive Postfächer einer Domain ohne Speicheraufpreise kosten monatlich netto 54,90 €. Nach sechs wirksamen Kündigungen sind es 24,96 € für vier Postfächer.

**Beispiele (Abnahme P0B.16):** Drei Postfächer einer Domain → 19,97 € monatlich; nach Wegfall des ersten zwei verbleibende → 14,98 €. Zwei Domains mit je einem Postfach → zusammen 19,98 € monatlich.

Mail bei Website-**Pause** weiter aktiv möglich; bei Kündigung, Ablöse und Hostingwechsel **separat** weiterbestehen, sofern Domain und Mailrouting sichergestellt ([P8B](../MASTERPLAN.md#p8b--magicks-mail-fachlich-abgeschlossen)).

Für die Wirtschaftlichkeit nach [P8B.76](P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) Einkauf, Speicher, Support und Margen belegen. Kosten der getrennten Versandwege aus [P8B.78](P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) separat ausweisen und gemeinsame Beträge nur einmal berücksichtigen. Die Preise in diesem Kapitel begründen keine Verkaufsfreigabe. Für die Buchbarkeit des Zusatzprodukts gilt [P8B.79](P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail).