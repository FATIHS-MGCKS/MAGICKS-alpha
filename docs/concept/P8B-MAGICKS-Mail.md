# MAGICKS · P8B · MAGICKS Mail

**Planungsstand 02.01.2027** · P8B.1–P8B.80 fachlich abgeschlossen (Konzept) · Dokumentations-PR zur Owner-Prüfung · Alle 80 Produktprüffälle sind **GEPLANT**. Anbieterwahl, Umsetzung und Betriebsfreigabe stehen aus.

MAGICKS Mail umfasst geschäftliche Postfächer unter der Kundendomain. Das monatlich kündbare Zusatzprodukt startet im Zusammenhang mit einer Website. Ein bestehender Mailvertrag kann eigenständig weiterlaufen. Die aktuellen Beschlüsse ersetzen die Vorschläge für einen Umzugsservice und einen Webmail-Start. Sie lösen weder eine Bestellung noch eine technische Umsetzung aus.

**Wegweiser** · [Preise und Portalplätze](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) · [Zugriffsschutz](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) · [DNS-Umstellung](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) · [Offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) · [Prüffälle](#zuordnung-register-und-geplante-prüffälle)

| Frage | Maßgeblicher Abschnitt |
| --- | --- |
| Welchen Dienst prüfen wir und was kostet ein Postfach? | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail) und [P8B.2](#p8b2--speicherstufen-je-postfach) |
| Wie viel Platz bleibt und wie ändert sich die Rechnung? | [P8B.3](#p8b3--warnungen-bei-knappem-postfachspeicher) bis [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung) |
| Wer empfängt Nachrichten, wer bekommt einen eigenen Zugang? | [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer) bis [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln) |
| Was passiert bei Kündigung oder Website-Ende? | [P8B.9](#p8b9--ein-postfach-vollständig-kündigen) bis [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung) |
| Was passiert mit bereits genutzten Domains und Postfächern? | [P8B.12](#p8b12--bestehende-maildienste-beim-websitewechsel-schützen) und [P8B.13](#p8b13--marktstart-ohne-mailumzug) |
| Wie erhält eine Person Zugriff auf ihr Postfach? | [P8B.14](#p8b14--zugriff-über-smartphone-und-computer) und [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs) |
| Wann wird welche Position berechnet? | [P8B.16](#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung) |
| Welche Adresse darf ich nutzen oder ändern? | [P8B.19](#p8b19--doppelte-und-bereits-belegte-adressen) bis [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer) |
| Wer hilft bei Zugangsproblemen und Sperren? | [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen) bis [P8B.27](#p8b27--unabhängige-notfallkontaktadresse) |
| Wie reagiert MAGICKS bei Störungen und Datenverlust? | [P8B.28](#p8b28--ausfall-des-mailanbieters) und [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails) |
| Wo sieht der Owner Betrieb und Kosten? | [P8B.30](#p8b30--e-mail-gateway-im-master-admin) |
| Wer verwaltet Mail nach Website-Ende und was passiert bei Domainverlust? | [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) bis [P8B.34](#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain) |
| Welche Frist gilt für Export, Kündigung und Rückkehr? | [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs) bis [P8B.39](#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) |
| Wer erhält Warnungen und wer ändert den Notfallkontakt? | [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt) bis [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) |
| Wer richtet DNS ein und was kann MIA bei einer Störung prüfen? | [P8B.43](#p8b43--einrichtung-der-maildomain-und-dns-prüfung) bis [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen) |
| Wie geht es weiter, wenn die Diagnose nicht reicht? | [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) bis [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) |
| Wer bestätigt mehr Speicher und was passiert bei voller Belegung? | [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen) bis [P8B.52](#p8b52--vollständig-belegtes-postfach) |
| Wie bleiben die Empfänger von Kontaktanfragen aktuell? | [P8B.53](#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) bis [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger) |
| Wie richte ich eine Abwesenheitsnotiz oder Weiterleitung ein? | [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) |
| Was kann MAGICKS beim jeweiligen Anbieter übernehmen? | [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) |
| Was passiert, wenn der Anbieter Leistungen oder Preise ändert? | [P8B.61](#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) und [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) |
| Welche Fristen und Optionen gelten bei Preiserhöhungen? | [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) bis [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung) |
| Wann sinkt der Preis und wie bleibt die Kostenübersicht aktuell? | [P8B.67](#p8b67--dauerhafte-preissenkungen-für-bestandskunden) bis [P8B.69](#p8b69--vertragsänderungen-während-der-ankündigungsfrist) |
| Welches Postfach trägt nach Kündigung oder Rückkehr den Grundpreis? | [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) und [P8B.71](#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung) |
| Wie ändere ich mehrere Postfächer gemeinsam? | [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen) bis [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) |
| Welche Merkmale muss ein Anbieter belegen? | [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) |
| Wie bereitet MAGICKS einen eigenen Anbieterwechsel im Notfall vor? | [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel) |
| Über welche Absender laufen Systemmails und Kontaktformulare? | [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) |
| Wann darf MAGICKS Mail verkauft werden? | [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) |
| Was ist fachlich abgeschlossen und welche Nachweise bleiben offen? | [P8B.80](#p8b80--fachlicher-abschluss-und-übergabe-der-offenen-nachweise) und [offene Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) |

---

## P8B.1 · Ein externer Anbieter für MAGICKS Mail

**BESCHLOSSEN (Konzept)** · [DEC-P8B-1-001](../decisions/REGISTER.md#dec-p8b-1-001) · **PF-P8B-01** · **GEPLANT**

Zum Marktstart verwaltet MAGICKS genau einen externen Postfachdienst über ein eigenes E-Mail-Gateway. Openprovider ist der bevorzugte Prüfkandidat, Qboxmail die erste Alternative. OVHcloud dient dem Preisvergleich.

Das monatlich kündbare Zusatzprodukt tritt unter der Marke MAGICKS auf. Das Kundenportal zeigt Bestellung, Freischaltung, tatsächlichen Zustand und Kosten. Domainregistrar und Postfachdienst dürfen verschieden sein. Beim Anbieter prüfen, was wirklich aktiv ist.

Die Reihenfolge ist beschlossen. Auswahl und Beschaffung bleiben offen. Plattformmails mit Resend als Vorzugsrichtung und Kontaktformulare haben eigene Versandwege. Der Markenauftritt setzt kein eigenes Webmail voraus.

Die Unterstützung je Funktion wird nach [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) geprüft. Der Prüfstatus eines Kandidaten ist keine Leistungszusage.

Der Pflichtkatalog aus [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) ergänzt die Funktionsprüfung. Für die spätere Auswahl ist der Ausstiegsweg aus [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel) zu berücksichtigen. [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) legt die gemeinsame Vorzugsrichtung für zwei getrennte Versandwege fest.

**Offener Nachweis.** Reseller-Rechte, Vertrags- und Einkaufskonditionen, API, Anbieterstatus, Betrieb mit fremdem Registrar, Zustellgrenzen, Support, Datenschutz und sichere Beendigung nachweisen. Auch Export und Wiederherstellung einzelner Postfächer prüfen.

[P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails) unterscheidet den erforderlichen technischen Wiederanlauf von optionalen Wiederherstellungen auf Kundenwunsch.

---

## P8B.2 · Speicherstufen je Postfach

**BESCHLOSSEN (Konzept)** · [DEC-P8B-2-001](../decisions/REGISTER.md#dec-p8b-2-001) · **PF-P8B-02** · **GEPLANT**

Jedes bezahlte Postfach erhält 25 GB. Die Erweiterung auf insgesamt 50 GB kostet 2,99 € zusätzlich, die auf 100 GB insgesamt 7,99 € zusätzlich je Postfach und Monat, jeweils netto.

Das erste Postfach einer Unternehmensdomain kostet 9,99 €, jedes weitere derselben Domain 4,99 € monatlich netto. Der Hauptbenutzer bestätigt die Kosten im Portal oder im von MIA begleiteten Ablauf. Speicherstufen und Preise sind im Master Admin konfigurierbar. Bestehende Vertragsversionen bleiben gewahrt.

| Gesamtgröße | Aufpreis je Monat | Erstes Postfach | Weiteres Postfach derselben Domain |
| --- | ---: | ---: | ---: |
| 25 GB | inklusive | 9,99 € | 4,99 € |
| 50 GB | 2,99 € | 12,98 € | 7,98 € |
| 100 GB | 7,99 € | 17,98 € | 12,98 € |

Monatliche Nettopreise zum Start. Maßgeblich für die Preisverwaltung sind [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) und [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail). Bei Wegfall des ersten Postfachs vor der Änderung zeigen, welches verbleibende Postfach zum Grundpreis nachrückt.

Die GB-Werte sind Gesamtgrößen. Für 100 GB wird ausschließlich der Aufpreis der höchsten Stufe angesetzt. Website-Medien, Bilderkontingente, Portalplätze und Postfächer bleiben getrennt. Aliasse nutzen das Zielpostfach.

**Offener Nachweis.** Quoten je Postfach, korrekte Anzeige beim Anbieter, Einkauf, Marge und Vertragsversionen vor dem Verkauf prüfen.

---

## P8B.3 · Warnungen bei knappem Postfachspeicher

**BESCHLOSSEN (Konzept)** · [DEC-P8B-3-001](../decisions/REGISTER.md#dec-p8b-3-001) · **PF-P8B-03** · **GEPLANT**

Bei 80 % erscheinen ein Hinweis im Kundenportal und eine E-Mail. Bei 90 % empfiehlt MAGICKS Bereinigung oder Erweiterung. Bei 95 % warnt MAGICKS den Hauptbenutzer dringend. Bei 100 % folgen eine kritische Meldung und unmittelbare Handlungsempfehlungen.

Die Belegung bleibt im Portal einsehbar. Eine hinterlegte Kontaktadresse außerhalb des betroffenen Postfachs zusätzlich benachrichtigen, sofern vorhanden. MIA erklärt die Möglichkeiten anhand von Quoten und Preisen. Bei bereits gebuchten 100 GB individuelle Hilfe anbieten.

**Ergänzung durch [P8B.27](#p8b27--unabhängige-notfallkontaktadresse).** Für kritische Meldungen ist die unabhängige Notfallkontaktadresse je Unternehmen verbindlich. Die Einschränkung „sofern vorhanden“ entfällt dafür.

Keine automatische Buchung und keine Löschung zur Bereinigung. MIA braucht keine Nachrichteninhalte. Für Website-Medien gelten eigene Schwellen.

Bei offenen Genehmigungen und voller Belegung gelten [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher) und [P8B.52](#p8b52--vollständig-belegtes-postfach). Bei Formularzielen zusätzlich [P8B.53](#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) anwenden.

**Offener Nachweis.** Das tatsächliche Verhalten des Dienstes bei vollem Postfach für Eingang und Versand, die Aktualität der Belegung und die Zustellung von Warnungen prüfen.

---

## P8B.4 · Speichererweiterung verkleinern oder kündigen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-4-001](../decisions/REGISTER.md#dec-p8b-4-001) · **PF-P8B-04** · **GEPLANT**

Eine Verkleinerung kann jederzeit für das Periodenende vorgemerkt werden. Den bezahlten Umfang bis dahin erhalten, sieben Tage und einen Tag vorher erinnern und die tatsächliche Belegung vor der Umstellung erneut prüfen.

Bei Überschreitung einmalig 30 Tage kostenlose Kulanz ab dem geplanten Wechsel vorsehen, sofern technisch möglich. Bei anhaltender Überschreitung persönlich klären. MAGICKS übernimmt nötige manuelle Schritte und trägt anbieterbedingte Verzögerungen. Die Kundschaft nutzt Portal oder MIA.

Die Kündigung der Erweiterung lässt das Postfach selbst aktiv. Bei verspäteter Bearbeitung durch den Dienst die vereinbarte Preisänderung und die noch verfügbare technische Größe getrennt anzeigen. Die Kulanz ist kein zusätzlich buchbarer Tarif.

Bei mehreren Verkleinerungen gelten diese Regeln je Position nach [P8B.74](#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern).

Keine automatische Löschung, keine ungefragte Weiterberechnung des gekündigten Aufpreises. Postfach und Website bleiben bestehen. Die Kulanz ist vom Website-Medienmodell unabhängig.

**Offener Nachweis.** Manuelle Reduzierung, Zustellung und Kosten in der Kulanz sowie das Vorgehen bei fehlender technischer Kulanz oder ausbleibender Einigung klären. Der Kunde darf keine technisch ungesicherte Zusage erhalten.

---

## P8B.5 · Freischaltung und Abrechnung einer Erweiterung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-5-001](../decisions/REGISTER.md#dec-p8b-5-001) · **PF-P8B-05** · **GEPLANT**

Nach ausdrücklicher Kostenbestätigung des Hauptbenutzers die Freischaltung sofort anstoßen. Erst ab nachgewiesener Nutzbarkeit den Mehrpreis anteilig für den Rest der Periode berechnen.

Die gemeinsame Abrechnungslogik der Medienpakete wiederverwenden. Vor einer automatischen Wiederholung den tatsächlichen Anbieterstand abgleichen. Doppelbuchungen abfangen. Im Portal beantragte und verfügbare Größe sowie Bearbeitungsstand zeigen. MIA informiert über Erfolg oder Fehlschlag.

Den vorhandenen Abrechnungsstichtag beibehalten. Eine bestätigte Erweiterung von 25 auf 50 GB bei 15 von 30 verbleibenden Tagen ergibt rechnerisch 2,99 € × 15 / 30 = 1,495 € vor Rundung. Das Beispiel greift der späteren Rundungsentscheidung nicht vor.

Für die gemeinsame Freigabe und getrennte Abrechnung mehrerer Erweiterungen gelten [P8B.73](#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern) und [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge).

Bei Fehlschlag keine Berechnung. Für den Wechsel von 50 auf 100 GB beträgt der monatliche Unterschied 7,99 € − 2,99 € = 5,00 €. Die gemeinsame Logik vermischt keine Kontingente.

Der Weg vom Mitarbeiterwunsch zur verbindlichen Entscheidung ist in [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen) und [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher) beschrieben.

**Offener Nachweis.** P11 bis P11C klären Rundung, Zeitgrenzen, Sonderperioden und Neuzuordnung. Statusabgleich, Wiederholungsgrenzen und Kosten bei verzögerter Bestätigung nachweisen.

---

## P8B.6 · Kostenlose Aliasse und eigene Postfächer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-6-001](../decisions/REGISTER.md#dec-p8b-6-001) · **PF-P8B-06** · **GEPLANT**

Ein Alias ist eine kostenlose zusätzliche Empfangsadresse eines bestehenden Postfachs. Ziel sind unbegrenzt viele kostenlose Aliasse, soweit die Anbieterbedingungen dies zulassen.

Im Portal und über MIA verwalten. MIA fragt zuerst, ob ein gemeinsamer Eingang genügt. Bei verschiedenen Mitarbeitenden oder vertraulichen Inhalten ein separates Postfach empfehlen und vor der Buchung dessen Preis zeigen.

Der Alias hat weder eigenen Speicher noch eigene Anmeldung. Versand unter dem Alias ist ein Ziel unter Anbietervorbehalt. Einrichtung und Aliasse sind im Preis enthalten.

Wenn sich ein Aliasziel ändert, Verwendungen in Formularen nach [P8B.54](#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) und [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger) sowie in Weiterleitungen nach [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) prüfen.

**Offener Nachweis.** Zulässige Aliaszahl, Empfang, Absenderwahl, Antworten und Anbietergrenzen prüfen. Erst dann unbegrenzte Anzahl oder Aliasversand zusagen.

---

## P8B.7 · Einen Alias in ein Postfach umwandeln

**BESCHLOSSEN (Konzept)** · [DEC-P8B-7-001](../decisions/REGISTER.md#dec-p8b-7-001) · **PF-P8B-07** · **GEPLANT**

Der Hauptbenutzer kann im Portal oder über MIA einen Alias derselben Domain unter Beibehaltung der Adresse in ein eigenes Postfach mit 25 GB und eigenem Zugang umwandeln.

Der Hauptbenutzer bestätigt vorher die zusätzlichen Kosten von 4,99 € netto pro Monat. Erst nach geprüfter Freischaltung abrechnen. Ab erfolgreichem Wechsel neue Nachrichten ausschließlich dem neuen Postfach zustellen. Bei Fehler den bisherigen Zustellweg erhalten oder wiederherstellen.

Bisher empfangene Nachrichten bleiben im ursprünglichen Eingang. Berechtigte können einzelne Nachrichten selbst weiterleiten. Das Postfach erfordert keinen neuen kostenpflichtigen Portalplatz.

**Offener Nachweis.** Adresskonflikte, Zustellung im Wechselzeitraum, Rückkehr und Kostenschutz mit dem gewählten Anbieter erproben.

---

## P8B.8 · Ein Postfach in einen Alias umwandeln

**BESCHLOSSEN (Konzept)** · [DEC-P8B-8-001](../decisions/REGISTER.md#dec-p8b-8-001) · **PF-P8B-08** · **GEPLANT**

Nur der Hauptbenutzer darf ein Postfach in einen kostenlosen Alias eines anderen bestehenden Postfachs derselben Domain umwandeln. Vor Bestätigung Ziel und Preisfolge anzeigen.

Den bisherigen Zugang samt Sitzungen auf Wunsch sofort sperren. Neue Nachrichten nach erfolgreichem Wechsel an das gewählte Ziel leiten. Das bisherige kostenpflichtige Postfach und seine Erweiterungen enden zum Periodenende. Vor endgültiger Löschung geschützten Export für Berechtigte anbieten und deutlich warnen.

Keine automatische Übertragung oder Offenlegung alter Nachrichten. Beim letzten Postfach sämtliche abhängigen Aliasse anderweitig versorgen oder ausdrücklich aufgeben. Ohne geeignetes Ziel ist die Aliasumwandlung ausgeschlossen.

**Offener Nachweis.** Anbieter muss den sicheren Übergang unter derselben Adresse nachweisen. Technische Trennung von Sperre, Weiterleitung, Export, Vertragsende und Löschung sowie P12-Fristen klären.

---

## P8B.9 · Ein Postfach vollständig kündigen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-9-001](../decisions/REGISTER.md#dec-p8b-9-001) · **PF-P8B-09** · **GEPLANT**

Nur der Hauptbenutzer darf nach erneuter starker Identitätsbestätigung zum Ende der bezahlten Abrechnungsperiode kündigen. Bis zum Wirksamwerden bleibt die Kündigung widerrufbar.

MIA erklärt je nach Bedarf Verkleinerung, Alias oder vollständige Kündigung. Vorher MAGICKS-Verwendungen prüfen, Aliasse neu zuordnen oder ausdrücklich aufgeben. Ein geschützter Export ist vorzusehen. Sieben Tage und 24 Stunden vor Ende erinnern. Alle zugehörigen Speichererweiterungen enden mit dem Postfach.

Vor dem Auftrag Formularziele, Rechnungs- und Vertragsadressen, Sicherheitsmeldungen, Wiederherstellungsadressen, veröffentlichte Kontaktdaten und gegebenenfalls spätere Buchungsanfragen prüfen. MIA zeigt die Fundstellen und schlägt eine Ersatzadresse vor. Die Freigaben aus [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen) und die Verifizierung aus [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse) bleiben erforderlich. Abhängigkeiten nach Möglichkeit vor dem Abschalten klären. Der Kunde darf eine Warnung zum drohenden Verlust des Zugangs nicht mit einer bereits erfolgten Umleitung verwechseln.

Bei mehreren Kündigungen nach [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen) diese Prüfung je Adresse durchführen. Grundpreis, Widerruf und Rückkehr nach [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) und [P8B.71](#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung) berücksichtigen.

Sofortige Zugangssperre bleibt unabhängig möglich. Website-Änderungen brauchen die üblichen Freigaben. Endgültige Löschung folgt P12. Bei Wegfall des ersten Postfachs rückt ein verbleibendes zum Grundpreis nach.

Für den geschützten Export gilt [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs). Ab bezahltem Vertragsende gelten [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) und bei einem laufenden Auftrag [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen). Für die Neuvergabe siehe [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden).

**Offener Nachweis.** Abhängigkeiten außerhalb von MAGICKS sind nicht vollständig erkennbar. Ersatzwege bei alleiniger Wiederherstellungsadresse, Fristen, Sperren, Widerruf, Export und automatische Verlängerung beim Anbieter klären.

---

## P8B.10 · Mail nach Ende der Website weiterführen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-10-001](../decisions/REGISTER.md#dec-p8b-10-001) · **PF-P8B-10** · **GEPLANT**

MAGICKS Mail ist technisch und vertraglich eigenständig. Bei Website-Pause, Kündigung, Ablöse oder Hostingwechsel kann Mail weiterlaufen, sofern Domain und Mailrouting gesichert sind.

Bei einer Inklusivdomain die ausdrücklich kostenpflichtig gewählte Weiterführung oder den Transfer mit gesichertem Mailrouting anbieten. Bestehende Laufzeiten beachten. Vor Transfer DNS prüfen. Bei geplanter Domainaufgabe Folgen für jede betroffene Adresse klären.

Die notwendige Überbrückung der enthaltenen Standarddomain bis zum bezahlten Website-Ende bleibt nach [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) bei MAGICKS. Die gesonderte Auswahl für die Zeit danach verändert weder die Domaininhaberschaft noch die bisherige bezahlte Laufzeit. Beim Auslaufen ist die Erreichbarkeit unter der alten Adresse gefährdet.

Für weiterlaufende Verträge bleibt ein kostenloser, eingeschränkter Portalzugang mit Mail, gegebenenfalls Domains, Rechnungen, Zahlungsmethoden, Verträgen, MIA und erneuter Website-Buchung. Website-Rechte und private Chats bleiben abgegrenzt.

Die Zuständigkeit nach Ende der Website regelt [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag). Zwischen ausstehender Domainwahl und bestätigtem Verlust nach [P8B.32](#p8b32--offene-domainwahl-und-bestätigter-domainverlust) unterscheiden.

**Offener Nachweis.** Zuständiger Hauptbenutzer und sichere Vertretung nach Website-Ende, mehrere Websites, getrennte Abrechnung, ungeklärte Domainversorgung und Zustellbarkeit beim Transfer nachweisen.

---

## P8B.11 · Vertriebsstart und spätere Einzelvermarktung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-11-001](../decisions/REGISTER.md#dec-p8b-11-001) · **PF-P8B-11** · **GEPLANT**

Zum Marktstart kann der Kunde MAGICKS Mail mit einer Website oder später zu einer bestehenden Website buchen. Reine Mail-Neukunden können zunächst keinen Vertrag abschließen.

Gemeint ist der Marktstart des Mailprodukts nach [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail). Das Website-Angebot kann vorher starten. Bis zur Mailfreigabe bleibt die Buchung von Kundenpostfächern geschlossen.

Bestehende Mailkunden dürfen nach Website-Ende weitere Postfächer und Speicher buchen. Eigenständige Registrierung, Domainregistrierung oder Verbindung, Mailverwaltung und MIA mit späterem Website-Angebot als Erweiterung vorsehen. Der Master Admin soll diesen Vertrieb zentral freischalten können.

Den Bestandskundenstatus nach Ende des letzten Postfachs regelt [P8B.39](#p8b39--letztes-postfach-und-rückkehr-als-mailkunde).

ERSETZT die frühere pauschale Einordnung von Geschäftsmail als spätere Option in P1. Offen bleibt der Termin für den Einzelvertrieb. Die bestehende Mailnutzung hängt nicht von dessen Freischaltung ab.

**Offener Nachweis.** Vor einer eigenen Freigabe für Einzelvertrieb Erfahrungen, tatsächliche Kosten, Support, Wirtschaftlichkeit und Missbrauchsschutz bewerten.

---

## P8B.12 · Bestehende Maildienste beim Websitewechsel schützen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-12-001](../decisions/REGISTER.md#dec-p8b-12-001) · **PF-P8B-12** · **GEPLANT**

Vor jeder Domainverbindung die vorhandenen Mailserver, DNS-Einträge und Abhängigkeiten prüfen und die bisherige Konfiguration sichern. Nach der Website-Umstellung die Mailkonfiguration erneut prüfen.

MIA erklärt den Weiterbetrieb. Website und Mail getrennt behandeln. Bei unklarer Versorgung vor einem betroffenen Eingriff manuell klären. Beim autorisierten Domainwechsel nur die eigenen Änderungen kontrolliert zurücknehmen. Domainänderungen bleiben dem Hauptbenutzer vorbehalten.

Bei einer Domainverbindung gelten [P8.116](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer). Als Erstes bestehende Zustellwege schützen. Die technische Zuordnung einer Domain zu einem Postfachdienst ist bereits vor einer möglichen automatischen DNS-Änderung zu prüfen. Am Marktstart gilt für Mailanbieterwechsel abschließend [P8B.13](#p8b13--marktstart-ohne-mailumzug).

P8B.13 hat den zunächst erwogenen Anbieterwechsel für Mail zum Start zurückgestellt. Geschützte Domaintransfers bleiben möglich. Für eine spätere Mailmigration wären ein ausdrücklicher Auftrag des Hauptbenutzers, dessen erneute starke Bestätigung, eine gesondert freigegebene Umstellung und eine sichere Rückkehr erforderlich.

**Offener Nachweis.** Bestehende und automatisch gesetzte Mail-Einträge, externe DNS-Verwaltung und Verhalten bei unvollständiger Erkennung nachweisen. Eine spätere Empfehlung zur Kündigung des Altdienstes käme frühestens nach erfolgreicher Übernahme infrage.

---

## P8B.13 · Marktstart ohne Mailumzug

**BESCHLOSSEN (Konzept)** · [DEC-P8B-13-001](../decisions/REGISTER.md#dec-p8b-13-001) · **PF-P8B-13** · **GEPLANT**

Neue Domains und bestehende Domains ohne Maildienst kommen für MAGICKS Mail infrage. Vorhandene Maildienste bleiben beim bisherigen Anbieter. MAGICKS bietet zum Marktstart keinen Anbieterwechsel für Kundenpostfächer und keinen Umzugsservice an.

MIA erklärt den Schutz des vorhandenen Dienstes. Keine Übernahme alter Nachrichten, keine Speicherung fremder Postfachzugangsdaten, keine Migrationssoftware oder Nachsynchronisation und kein Verkauf einer Migrationsleistung. Eine spätere Neubewertung bei ausreichender Nachfrage nur im Masterplan vormerken.

ERSETZT den ursprünglichen Vorschlag zum Umzugsservice und grenzt P8B.12 ein. Kein eigener Workstream. Ein autorisierter Domaintransfer, interne Aliaswechsel und ein geschützter Export bleiben eigenständige Vorgänge.

Der Ausschluss betrifft den Wechsel eines Kunden von seinem bisherigen Maildienst zu MAGICKS. Den internen Notfallwechsel für bereits betreute MAGICKS-Mail-Bestände regelt [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel).

**Offener Nachweis.** Erkennung tatsächlich unversorgter Domains und Abgrenzung externer Mailabhängigkeiten vor Einrichtung prüfen. Eine spätere Neubewertung begründet keine Freigabe.

---

## P8B.14 · Zugriff über Smartphone und Computer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-14-001](../decisions/REGISTER.md#dec-p8b-14-001) · **PF-P8B-14** · **GEPLANT**

Zum Start nutzen Kunden bestehende E-Mail-Apps auf dem Smartphone und E-Mail-Programme auf dem Computer. Webmail bleibt als mögliche spätere Erweiterung offen.

Einrichtungsanleitungen und nötige Serverangaben gerätespezifisch bereitstellen. MIA begleitet die Einrichtung ohne Zugriff auf Passwörter oder Nachrichten. Für den Postfachzugriff ist kein kostenpflichtiger Portalbenutzer erforderlich.

Für die enthaltene Unterstützung ohne Website-Platz gelten [P8B.48](#p8b48--leistungsumfang-des-enthaltenen-mail-supports) und [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz). Abwesenheitsnotizen und Weiterleitungen beim Anbieter nach [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter) und [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain) getrennt von lokalen Programmregeln behandeln.

ERSETZT den Vorschlag, Webmail zum Start einzurichten oder zu verlinken. Keine Arbeit an Browserzugang, eigener Webmail-Domain, Logo oder Einbettung. Eine vorhandene Anbieterfunktion begründet weder eine MAGICKS-Zusage noch einen Auftrag zur Abschaltung.

**Offener Nachweis.** Vor Anbieterentscheidung beide Gerätewege, unterstützte Programme, sichere Anmeldung und Einrichtung ohne verpflichtenden Webmail-Schritt prüfen. Die unterstützten Programme sind noch nicht zugesichert.

---

## P8B.15 · Geschützte Übergabe eines neuen Postfachs

**BESCHLOSSEN (Konzept)** · [DEC-P8B-15-001](../decisions/REGISTER.md#dec-p8b-15-001) · **PF-P8B-15** · **GEPLANT**

Der Hauptbenutzer legt das Postfach an und übermittelt einen geschützten Einrichtungslink an die vorgesehene Person. Der Link gilt 24 Stunden, ist einmal verwendbar und kann vom Hauptbenutzer jederzeit widerrufen und neu erstellt werden.

Die Person setzt das Passwort über die geschützte Einrichtung selbst und erhält anschließend die passende Geräteanleitung. Kein Passwort im Klartext per E-Mail oder Chat versenden. Der Hauptbenutzer erkennt im Portal, ob die Einrichtung erfolgt ist. MIA und Master Admin sehen das Passwort nicht.

Der Hauptbenutzer erhält keinen Einblick in das vom Empfänger gesetzte Passwort. Der Einrichtungslink ist vom Verfahren für Website-Einladungen nach [P8.105](P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) getrennt. Für Wiederherstellung und weitere Identitätsprüfungen gilt der eigene Workstream [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit).

Einrichtungsstatus, Geräteeinrichtung und tatsächlich nutzbares Postfach unterscheiden. Ein verwendeter, abgelaufener oder widerrufener Link gewährt keinen weiteren Zugang. Der Link ist keine Einladung für einen Website-Platz.

**Offener Nachweis.** Anbieterunterstützung, sichere Übergabe an den richtigen Empfänger, Beginn des Zeitfensters, gleichzeitige Einlösung, Widerruf, Neuausstellung und belastbaren Status mit dem Sicherheitsworkstream prüfen.

---

## P8B.16 · Abrechnungsbeginn je Postfach

**BESCHLOSSEN (Konzept)** · [DEC-P8B-16-001](../decisions/REGISTER.md#dec-p8b-16-001) · **PF-P8B-16** · **GEPLANT**

Der Preis für ein neues Postfach läuft erst, wenn der Hauptbenutzer die Kosten ausdrücklich bestätigt hat und MAGICKS das Postfach nachweislich nutzbar bereitgestellt hat.

Die erfolgreiche Anlage beim Anbieter, die richtige Domainkonfiguration, die technische Möglichkeit zum Senden und Empfangen sowie die erfolgreiche Bereitstellung des Einrichtungslinks gemeinsam prüfen. Zusätzliche Postfächer anteilig für den Rest der Abrechnungsperiode berechnen.

Die erste Anmeldung und die Veröffentlichung der Website ändern diesen Zeitpunkt nicht. Die 24 Stunden aus [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs) betreffen die Verwendung des Einrichtungslinks. Ein abgelaufener Link ist kein Grund für eine zweite Einrichtung.

Die Website-Miete beginnt weiterhin nach P3.12. Bei fehlgeschlagener Einrichtung fällt kein Postfachpreis an. Ein späterer Linkablauf beendet kein nutzbares Postfach. Ein Ersatzlink ist kostenlos und startet keine neue Abrechnung.

**Offener Nachweis.** P9 und P11–P11C klären den belastbaren Zeitpunkt, die Nachweise je Voraussetzung und die Rundung für Teilperioden.

---

## P8B.17 · Verzögerte oder fehlgeschlagene Einrichtung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-17-001](../decisions/REGISTER.md#dec-p8b-17-001) · **PF-P8B-17** · **GEPLANT**

Den Einrichtungsstand je Postfach im Kundenportal verständlich anzeigen. Bis zur erfolgreichen Bereitstellung kann der Kunde kostenlos stornieren. Bis dahin berechnet MAGICKS nichts.

Bestehende Auftragsüberwachung nutzen. Vor Wiederholung oder Stornierung den wirklichen Anbieterstand klären, doppelte Bestellungen und Belastungen verhindern, technische Fehler möglichst automatisch beheben und anhaltende Probleme intern eskalieren. MIA erklärt die nächsten Schritte.

| Stand im Portal | Was der Kunde erfährt |
| --- | --- |
| In Einrichtung | Die Bestellung wird bearbeitet. |
| Aktion erforderlich | Welche Voraussetzung fehlt und wie der Kunde sie erfüllt. |
| Verzögert | Wo die Bearbeitung hängt und wer sich darum kümmert. |
| Aktiv | Das Postfach ist nach [P8B.16](#p8b16--abrechnungsbeginn-je-postfach) bereitgestellt. |
| Fehlgeschlagen | Die Einrichtung ist gescheitert. Es fallen keine Kosten an. Die nächsten Möglichkeiten werden erklärt. |

Bereits vorhandene Nachrichten schützen. Der Master Admin sieht betroffene Vorgänge und bekannte Ursachen. Der künftige Grok-Bot darf nur freigegebene Zustände überwachen. Für bereits bereitgestellte Postfächer gilt P8B.9.

**Offener Nachweis.** P9 und P10 prüfen Statusnachweise, Wiederholung, Erreichbarkeit, Sperren gegen Doppelbuchungen und die Reihenfolge bei gleichzeitiger Stornierung und verspäteter Anbieterbestätigung.

---

## P8B.18 · Sammelbestellung und getrennte Freischaltung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-18-001](../decisions/REGISTER.md#dec-p8b-18-001) · **PF-P8B-18** · **GEPLANT**

Mehrere Postfächer lassen sich innerhalb der Anbietergrenzen in einem Auftrag über das Portal oder mit MIA bestellen. Der Hauptbenutzer bestätigt einmal die Gesamtkosten einschließlich der möglichen Preisfolge bei Teilerfolg.

Je Postfach die Speicherstufe wählen und einen eigenen Einrichtungslink bereitstellen. Jede Position unabhängig nach P8B.16 freischalten und abrechnen. Pro Unternehmensdomain gilt der Grundpreis genau einmal für das erste erfolgreich bereitgestellte Postfach. Bei bereits aktiven Postfächern derselben Domain fällt er kein zweites Mal an.

Den gemeinsamen Ablauf aus [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) nutzen. Die erste Bereitstellung bestimmt den anfänglichen Grundpreis. Das spätere Nachrücken regelt [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis).

**Beispiel für eine neue Domain.** Drei Postfächer mit 25 GB, eines mit 50 GB und eines mit 100 GB. Monatliche Nettowerte vor zeitanteiliger Abrechnung nach [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail).

| Bereitgestellt | Grundpreis und weitere Postfächer | Speicheraufpreise | Monatlicher Nettowert |
| --- | ---: | ---: | ---: |
| Vier, ein 25-GB-Postfach fehlt | 9,99 € + 3 × 4,99 € | 2,99 € + 7,99 € | 35,94 € |
| Alle fünf | 9,99 € + 4 × 4,99 € | 2,99 € + 7,99 € | 40,93 € |

Wird zuerst das 100-GB-Postfach nutzbar, kostet es monatlich 17,98 € netto. Das später freigeschaltete 25-GB-Postfach kommt anteilig zum Preis eines weiteren Postfachs hinzu. Die Summe bei vollständiger Freischaltung bleibt gleich.

Der Aufpreis für die gewählte Speicherstufe bleibt beim jeweiligen Postfach. Bei Teilerfolg zeigt das Portal, welche Positionen noch offen sind. Beim Wegfall des ersten Postfachs gilt P2.12.

**Offener Nachweis.** P9 und P11–P11C prüfen parallele Aktivierungen, zeitgleiche Erstfreischaltungen, mehrere Bestellungen, abweichende Reihenfolgen und den einmaligen Grundpreis bei Neuzuordnung.

---

## P8B.19 · Doppelte und bereits belegte Adressen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-19-001](../decisions/REGISTER.md#dec-p8b-19-001) · **PF-P8B-19** · **GEPLANT**

Postfach- und Aliasadressen vor einer kostenpflichtigen Bestellung und erneut unmittelbar vor der Einrichtung prüfen. Auch parallele Aufträge und Dopplungen innerhalb einer Sammelbestellung berücksichtigen.

Mit dem Anbieterbestand abgleichen und den vorhandenen Schutz gegen Doppelbuchungen nutzen. Je nach Ergebnis Korrektur, bestehenden Eintrag, laufenden Status, Umwandlung oder Widerruf anbieten. Keine Änderung allein durch die Prüfung auslösen.

| Ergebnis für eine Adresse des eigenen Unternehmens | Weiteres Vorgehen |
| --- | --- |
| Bereits in der Auswahl | Eingabe korrigieren oder doppelte Zeile entfernen. |
| Aktives Postfach | Bestehendes Postfach anzeigen. |
| Bestehender Alias | Alias anzeigen und gegebenenfalls [P8B.7](#p8b7--einen-alias-in-ein-postfach-umwandeln) anbieten. |
| Einrichtung läuft | Vorhandenen Auftrag mit seinem Stand öffnen. |
| Kündigung läuft | Soweit noch möglich Widerruf nach [P8B.9](#p8b9--ein-postfach-vollständig-kündigen) anbieten. |
| Freigabe bestätigt | Bei früherer Nutzung [P8B.20](#p8b20--frühere-adressen-erneut-nutzen) beachten. |

Nur befugte Personen sehen den eigenen Bestand. Bei fremder Zuordnung keine Angaben zu Unternehmen, Eigentümern, Ziel oder Existenz fremder Postfächer offenlegen. Bei unklarem Anbieterstatus greift P8B.17.

**Offener Nachweis.** Adressregeln des Dienstes, konkurrierende Portal- und MIA-Aufträge, Wiederholungen und die Abgrenzung der Kundenbestände in P9 und P10 prüfen.

---

## P8B.20 · Frühere Adressen erneut nutzen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-20-001](../decisions/REGISTER.md#dec-p8b-20-001) · **PF-P8B-20** · **GEPLANT**

Innerhalb desselben Unternehmens darf nur der Hauptbenutzer nach erneuter starker Identitätsbestätigung eine frühere Adresse als neues Postfach oder als kostenlosen Alias vergeben. Die technische Freigabe der Adresse muss bestätigt sein.

MIA weist vorher auf frühere Adressnutzung sowie die Prüfung von Kundenkontakten und externen Konten hin. Neuvergabe ohne alte Nachrichten, Passwörter, Zugriffsrechte oder Weiterleitungsregeln. Frühere Sitzungen und Einrichtungslinks bleiben ungültig.

Die erneute Vergabe verleiht keinen Zugriff auf alte Inhalte. Technische oder rechtlich erforderliche Sperrfristen bleiben vorbehalten. Keine pauschale mehrmonatige Sperrfrist beschlossen. Die Wahl eines kostenpflichtigen Postfachs erfordert die Kostenfreigabe.

Für die Wiederverwendung einer Adresse während der Rettungsfrist gelten zusätzlich die Bedingungen aus [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden).

**Offener Nachweis.** P12 prüft Aufbewahrung, Zugriffsgrenzen und notwendige Fristen. Die Trennung vom Altbestand und die wirkliche Freigabe der Adresse beim Dienst nachweisen.

---

## P8B.21 · Ein Postfach innerhalb der Domain umbenennen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-21-001](../decisions/REGISTER.md#dec-p8b-21-001) · **PF-P8B-21** · **GEPLANT**

Die Umbenennung innerhalb derselben Domain ist kostenlos. Nur der Hauptbenutzer kann sie nach erneuter starker Identitätsbestätigung veranlassen. Sie gilt für dieselbe Person oder denselben betrieblichen Zweck.

Neue Adresse und Abhängigkeiten prüfen. Nachrichten, Ordner, weitere Inhalte, Speicherpaket und Monatspreis erhalten. Die bisherige Adresse auf Wunsch als kostenlosen Alias behalten oder erst nach erfolgreicher Umstellung und ausdrücklicher Bestätigung freigeben. MIA unterstützt bei der Anpassung der Mailprogramme.

Den Alias als Option empfehlen. Der Vorgang darf keinen Wechsel der zugriffsberechtigten Person verschleiern. Eine Weitergabe des Postfachinhalts an Nachfolger ist ausgeschlossen.

**Offener Nachweis.** Verlustfreie Umbenennung, Erhalt von Zuordnungen und Preis, Wirkung auf Anmeldung und Geräte sowie sicheres Verhalten bei Abbruch vor Einführung nachweisen.

---

## P8B.22 · Kein eigener Mitarbeiterwechsel für Postfächer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-22-001](../decisions/REGISTER.md#dec-p8b-22-001) · **PF-P8B-22** · **GEPLANT**

MAGICKS bietet keine Funktion zum Mitarbeiterwechsel im Postfach und keine gesonderte Mitarbeiterverwaltung für Mail an. Das Kundenunternehmen organisiert personelle Änderungen und die rechtzeitige Anpassung von Zugangsdaten selbst.

Reguläre Einzelvorgänge für berechtigte Nutzer bleiben verfügbar. MAGICKS führt keine automatische Übergabe an Nachfolger durch und überträgt keine Geschäftskorrespondenz für das Unternehmen.

ERSETZT den Vorschlag einer eigenen Wechselfunktion vollständig. Kein späterer Workstream dafür. Die Website-Benutzerverwaltung nach P8.103 und der Hauptbenutzerwechsel nach P8.124 bleiben eigenständig. Die Produktabgrenzung ist keine Aussage über gesetzliche Pflichten.

**Offener Nachweis.** In P10 die Trennung von regulären Postfachaktionen und Website-Benutzern überprüfen. Keine offene Produktaufgabe zur Mitarbeiterübergabe anlegen.

---

## P8B.23 · Passwort ändern und zurücksetzen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-23-001](../decisions/REGISTER.md#dec-p8b-23-001) · **PF-P8B-23** · **GEPLANT**

Für reguläre Passwortänderungen und sichere Rücksetzungen die unterstützten Funktionen und Schnittstellen des Postfachanbieters nutzen. Beide Wege müssen ohne eigenen MAGICKS-Webmail-Zugang funktionieren.

MIA gibt ausschließlich Anleitungen. MAGICKS, MIA und Master Admin sehen keine Passwörter. Den geschützten Einrichtungsweg und den eigenen Workstream für Authentifizierung und Kontosicherheit berücksichtigen.

Die geschützte Übergabe eines neuen Postfachs nach [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs) und das Zurücksetzen eines bestehenden Zugangs getrennt behandeln. Die Prüfung gehört zu [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit).

Keine automatische Mitarbeiterübergabe. Die Notfallkontaktadresse allein gewährt keine Berechtigung zur Übernahme oder Rücksetzung. Die Erstübergabe ist in P8B.15 geregelt.

**Offener Nachweis.** Mit dem Sicherheitsworkstream die tatsächlichen Anbieterwege, die erforderlichen Identitätsnachweise, die Folgen für angemeldete Geräte und eine Wiederherstellung ohne eigenes Webmail prüfen.

---

## P8B.24 · Spam- und Virenschutz im Grundpreis

**BESCHLOSSEN (Konzept)** · [DEC-P8B-24-001](../decisions/REGISTER.md#dec-p8b-24-001) · **PF-P8B-24** · **GEPLANT**

Für alle Postfächer ist der Schutz des Anbieters gegen Spam, Phishing, Viren und schädliche Anhänge im Preis enthalten. Der Anbieter hält die Schutzmechanismen aktuell.

Verdächtige unerwünschte Nachrichten möglichst im Spamordner zugänglich machen. Falsch eingestufte legitime Nachrichten sollen sich über die vorgesehenen Zugangswege wiederfinden und zurückholen lassen. MIA erklärt die Schritte. Bei Zustellproblemen unterstützt MAGICKS und zeigt bekannte Störungen im Master Admin, soweit der Anbieter sie meldet.

Keine eigenen Scanner oder KI-Inhaltsanalysen durch MAGICKS. Keine Freigabe gefährlicher Anhänge versprechen. Die Bedienung muss ohne eigenes Webmail auskommen.

**Offener Nachweis.** Vor Anbieterentscheidung Schutzumfang, Aktualisierungen, Umgang mit gefährlichen Anhängen, Spamordner, Fehlklassifikationen, Zustellhilfe und technische Meldungen nachweisen.

---

## P8B.25 · Versandgrenzen und geschäftliche Nutzung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-25-001](../decisions/REGISTER.md#dec-p8b-25-001) · **PF-P8B-25** · **GEPLANT**

MAGICKS Mail dient der normalen geschäftlichen Korrespondenz. Anfragen, Angebote, Rechnungen, interne E-Mails und einzelne Terminbestätigungen sind vorgesehen. Newsletter, automatisierter Massenversand, Werbekampagnen, Spam und missbräuchlicher Versand sind ausgeschlossen.

Maßgebliche Versandgrenzen vor Vertragsschluss verständlich zeigen. Bei Annäherung nach Möglichkeit warnen. Schutzmechanismen des Anbieters nutzen und bekannte relevante Einschränkungen, Sperren und Störungen im Master Admin zeigen.

Keine eigene Inhaltsüberwachung und keine KI-Auswertung der Korrespondenz. Ein mögliches späteres Marketingmodul bleibt eine unverbindliche Idee ohne Auftrag oder Leistungszusage.

**Offener Nachweis.** Konkrete Grenzen je Zeitraum, Empfänger und Postfach, Vorwarnmöglichkeiten, Sperrfolgen und Mitteilungen vor Verkauf mit dem Anbieter klären.

---

## P8B.26 · Gesperrte oder kompromittierte Postfächer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-26-001](../decisions/REGISTER.md#dec-p8b-26-001) · **PF-P8B-26** · **GEPLANT**

Sobald MAGICKS von einer Sperre oder einem möglichen unberechtigten Zugriff erfährt, den Hauptbenutzer sofort über die unabhängige Notfallkontaktadresse informieren. Im Kundenportal die betroffene Adresse, den bekannten Stand und die nächsten Schritte hervorheben.

Verdacht, bestätigten Vorfall und unbekannte Ursache unterscheiden. Passwortänderung, Prüfung angemeldeter Geräte und erforderliche Nachweise erklären. MAGICKS unterstützt die Klärung und Wiederfreigabe mit dem Anbieter. Den Verlauf im Master Admin beobachten und die bestehende Alarmierung nutzen.

Bei Missbrauchsverdacht keine automatische Entsperrung. Übrige Postfächer und Website nach Möglichkeit unbeeinträchtigt lassen. Der künftige Grok-Bot erhält ausschließlich freigegebene Informationen und Befugnisse.

**Offener Nachweis.** Meldungswege, Erkennungszeit, betroffene Dienste, Geräteprüfung, Verifikation und Bedingungen für eine bestätigte Freigabe mit dem Anbieter und dem Sicherheitsworkstream prüfen.

---

## P8B.27 · Unabhängige Notfallkontaktadresse

**BESCHLOSSEN (Konzept)** · [DEC-P8B-27-001](../decisions/REGISTER.md#dec-p8b-27-001) · **PF-P8B-27** · **GEPLANT**

Je Unternehmen ist für MAGICKS Mail eine verifizierte, vom Maildienst unabhängige Notfallkontaktadresse Pflicht und kostenlos. Eine geeignete bereits verifizierte Registrierungsadresse genügt. Sonst bei der ersten Buchung eine externe Adresse angeben und verifizieren.

Die Adresse für Sperren, unberechtigte Zugriffe oder entsprechenden Verdacht, kritischen Speicherstand, Mailausfälle, drohenden Domainverlust und sicherheitsrelevante Kontoänderungen nutzen. Nur der Hauptbenutzer darf sie nach erneuter starker Bestätigung ändern. Die neue Adresse verifizieren.

Die Pflicht ergänzt P8B.3 und ersetzt die bisherige Freiwilligkeit für kritische Warnungen. Die Adresse dient nur der Benachrichtigung. Sie gibt weder Einsicht noch Verwaltungsrechte und reicht allein weder zur Rücksetzung noch zur Kontoübernahme.

Für Zustellfehler, die Zusammenfassung von Meldungen und die eindeutige Zuständigkeit bei mehreren Websites gelten [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt) bis [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt).

**Offener Nachweis.** P8B, P10 und P12 klären Unabhängigkeit, Verifikation, Unzustellbarkeit, Wechsel, Datenschutz und Zuständigkeit bei mehreren Websites mit verschiedenen Hauptbenutzern.

---

## P8B.28 · Ausfall des Mailanbieters

**BESCHLOSSEN (Konzept)** · [DEC-P8B-28-001](../decisions/REGISTER.md#dec-p8b-28-001) · **PF-P8B-28** · **GEPLANT**

Das bestehende Monitoring für MAGICKS Mail mitnutzen. Ausfälle der Verwaltungsschnittstelle (API), des Versands und des Empfangs sowie einen vollständigen Ausfall getrennt behandeln. Den tatsächlichen Umfang im Kundenportal und im Master Admin anzeigen.

Offene Aufträge sichern und nach Abgleich des Anbieterstands ohne doppelte Ausführung fortsetzen. Bei Versandproblemen Betroffene informieren, bei Empfangsausfall kritisch warnen. Bei Totalausfall sofort intern alarmieren und nach Bestätigung betroffene Kunden informieren. Unabhängige Plattformmail an die Notfallkontaktadresse nutzen. Erst nach erfolgreicher Prüfung automatisch entwarnen.

| Festgestellte Störung | Reaktion |
| --- | --- |
| Nur Verwaltungsschnittstelle gestört | Neue Aufträge und Änderungen vormerken. Laufende Aufträge abgleichen. Eine Zustellstörung nur mit eigenem Beleg anzeigen. |
| Versand gestört | Betroffene auf verzögerten oder fehlgeschlagenen Versand hinweisen. |
| Empfang gestört | Kritische Warnung über den unabhängigen Weg. Möglicherweise fehlende Nachrichten ansprechen. |
| Gesamter Maildienst ausgefallen | Sofort intern alarmieren. Betroffene nach Bestätigung über den unabhängigen Weg informieren. |
| Dienst wieder erreichbar | Zuvor betroffene Funktionen einzeln prüfen. Für weiter gestörte Bereiche die Warnung aufrechterhalten. |

Die Website bleibt technisch unabhängig. Keine Garantie für Annahme oder Nachlieferung einzelner Nachrichten. Website-Fristen nicht pauschal auf Mail übertragen. Der künftige Grok-Bot sieht nur freigegebene Betriebsdaten.

Bei einem dauerhaften Ausfall oder einer angekündigten Einstellung zusätzlich [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel) anwenden. Ein vorübergehender Ausfall löst keinen automatischen Anbieterwechsel aus.

Die Prüfung der veröffentlichten Mail-Einträge in [P8B.44](#p8b44--laufende-überwachung-der-maildomain) ergänzt die Funktionsprüfung. Für die Kundendiagnose gilt [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen).

**Offener Nachweis.** Verfügbarkeit, Redundanz, Sicherung, Support, Erkennung je Teilfunktion, unabhängigen Meldeweg, Auftragsabgleich und belastbare Entwarnung vor Betrieb verifizieren.

---

## P8B.29 · Datensicherung und Wiederherstellung von E-Mails

**BESCHLOSSEN (Konzept)** · [DEC-P8B-29-001](../decisions/REGISTER.md#dec-p8b-29-001) · **PF-P8B-29** · **GEPLANT**

Der Postfachanbieter muss technische Sicherung und Wiederherstellung bei Serverfehlern und Datenverlust gewährleisten. Die gezielte Wiederherstellung einzelner Nachrichten oder Postfächer auf Kundenwunsch ist keine Pflicht für die Anbieterauswahl.

Zunächst auf den Papierkorb des Mailprogramms und die tatsächlichen Anbieterfunktionen verweisen. Möglichkeiten, Fristen, Grenzen und Kosten transparent erklären. Eine individuelle Wiederherstellung nur anbieten, wenn sie beim gewählten Dienst tatsächlich verfügbar ist. Den Export nach P8B.9 separat erhalten.

Keine eigenen Mailkopien auf VPS oder Objektspeicher und keine eigene Wiederherstellungssoftware. Eine erweiterte kostenpflichtige Sicherung bleibt bei Anbieterunterstützung eine spätere Option. Archivierungsfragen getrennt in P12 prüfen.

**Offener Nachweis.** Vor Auswahl Umfang, Sicherungsintervalle, Aufbewahrung, Wiederanlauf, Löschung und Nachweise für Datenverlust prüfen. Optionale Einzelwiederherstellung getrennt erfassen.

---

## P8B.30 · E-Mail-Gateway im Master Admin

**BESCHLOSSEN (Konzept)** · [DEC-P8B-30-001](../decisions/REGISTER.md#dec-p8b-30-001) · **PF-P8B-30** · **GEPLANT**

Unter Masterdaten → E-Mail-Gateway analog zum Domain-Gateway fünf Bereiche vorsehen. Diese heißen Übersicht, Anbieter, Postfachverwaltung, Preise & Kosten sowie Einstellungen. Betriebszustände und Wirtschaftlichkeit von MAGICKS Mail gemeinsam sichtbar machen.

Aktive und gekündigte Postfächer, Kunden, Aliasse, Speicherentwicklung, monatliche Umsätze mit separat sichtbaren Erweiterungen, tatsächliche Einkaufskosten und Deckungsbeitrag insgesamt und je Kunde auswerten. Zentrale Kostenerfassung nach P7A.11.1 und P7.9 verwenden. Gemeinsame Kosten nur einmal berücksichtigen. Schätzwerte und fehlende Werte kenntlich machen.

| Bereich | Was der Owner sieht oder festlegt |
| --- | --- |
| Übersicht | Kunden, aktive und gekündigte Postfächer, Aliasse, Speicherauslastung, Entwicklung und Systemzustand. |
| Anbieter | Anbindung, Verfügbarkeit, bekannte Störungen und geltende Grenzen des Dienstes. |
| Postfachverwaltung | Suche, tatsächlicher Postfachstatus, laufende Aufträge, Sperren und Fehler. |
| Preise & Kosten | Verkaufspreise mit Vertragsversionsschutz, tatsächliche Einkaufskosten, monatliche Erlöse und Deckungsbeiträge. |
| Einstellungen | Speicherstufen, Warnschwellen, Benachrichtigungen und Produktfreigaben. |

Die Ansicht folgt [P8.7](P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway), nutzt [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) und die Definition aus [P7.9](P7-Modelle-und-Kosten.md#p79--deckungsbeitrag). Den Anteil der Speichererweiterungen am Gesamtumsatz separat ausweisen. Ein zusätzlicher Ausweis erhöht den Gesamtumsatz nicht. Bestehende Verträge nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) schützen. Für die spätere Einzelvermarktung gilt [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung). Deckungsbeiträge vor und nach Umlagen unterscheiden. Die Auswertung löst keine automatischen Preis-, Vertrags- oder Leistungsänderungen aus. Die Oberflächengestaltung folgt in P10.

Die Ansicht „Anbieter“ enthält die Funktionsübersicht aus [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway). Die Bearbeitung offener Störungen nach [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) und [P8B.47](#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) nutzt die bestehende Auftragsverwaltung.

Funktionsänderungen nach [P8B.61](#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) und Einkaufspreise mit Mindestmargen nach [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) in den vorhandenen Ansichten ausweisen. Die Freigabe von Verkaufspreisen bleibt bei [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook).

Den Anbieter anhand von [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) bewerten. System- und Formularversand nach [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) getrennt auswerten. Im Master Admin die zwölf Pflichtbereiche aus [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) mit ihrem jeweiligen Nachweisstand anzeigen.

Nur erforderliche technische und wirtschaftliche Daten. Kein regulärer Zugriff auf Passwörter, Nachrichten, Anhänge oder Korrespondenz. Der künftige Grok-Bot darf mit freigegebenen Ist-Daten auf Kostenanstiege, Margenrückgang, auffällige Ausfälle und Optimierungsmöglichkeiten hinweisen. Keine erweiterten Rechte.

**Offener Nachweis.** P9 und P10 prüfen Datenquellen, Aktualität, Zugriffsgrenzen und Darstellung. P11–P11C und P13 gleichen Erlöse, Einkauf, Kostenverteilung und Deckungsbeitrag mit der zentralen Rechnung ab.

---

## P8B.31 · Zuständigkeit für den eigenständigen Mailvertrag

**BESCHLOSSEN (Konzept)** · [DEC-P8B-31-001](../decisions/REGISTER.md#dec-p8b-31-001) · **PF-P8B-31** · **GEPLANT**

Bei der Erstbuchung übernimmt der Hauptbenutzer der betreffenden Website automatisch die Verwaltung des Mailvertrags. Dieser bleibt dem Unternehmen und der jeweiligen Domain zugeordnet.

Bei fortbestehendem Mailvertrag behält die zuständige Person den kostenlosen eingeschränkten Portalzugang nach P8B.10. Sie kann Postfächer und Speicher verwalten, Rechnungen einsehen und MIA nutzen. Andere Hauptbenutzer desselben Unternehmens erhalten dadurch keine Rechte am Mailvertrag.

| Aufgabe | Zuständig |
| --- | --- |
| Bestehenden Mailvertrag verwalten | Der für diesen Vertrag zuständige Hauptbenutzer, auch nach Website-Ende. |
| Eigenes Postfach exportieren | Die am konkreten Postfach berechtigte Person nach [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs). |
| Gemeinsame Notfalladresse ändern | Der hierfür zuständige Hauptbenutzer nach [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt). |

Vor dem Wechsel Vertrag, Domain und Nachfolger eindeutig anzeigen. Während der Wartezeit bleibt die Übertragung widerrufbar. Nach [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) bei Vollzug die Berechtigung erneut prüfen und die abgelösten Rechte auch in offenen Sitzungen entziehen. Ein Vertragsinhaberwechsel ist gesondert zu behandeln.

Ein Wechsel für den Mailvertrag erfordert einen ausdrücklichen Auftrag mit den Schutzmaßnahmen aus P8.124, einschließlich starker Bestätigung, Annahme durch den Nachfolger und 24 Stunden widerrufbarer Wartezeit. Keine neue Kundenrolle, kein automatischer Wechsel mit der Website und kein Zugriff auf fremde Korrespondenz.

**Offener Nachweis.** P9 und P10 prüfen getrennte Verträge, Zugriff nach Website-Ende, Vertretung bei verlorenem Zugang und den Entzug bisheriger Rechte beim Wechsel. Den Sicherheitsworkstream einbeziehen.

---

## P8B.32 · Offene Domainwahl und bestätigter Domainverlust

**BESCHLOSSEN (Konzept)** · [DEC-P8B-32-001](../decisions/REGISTER.md#dec-p8b-32-001) · **PF-P8B-32** · **GEPLANT**

Fehlt nach der Website-Kündigung die Entscheidung über die Domain, erinnert MAGICKS nach P8.18 und warnt zusätzlich über den unabhängigen Notfallkontakt. Erst bei bestätigtem Domainverlust setzt die Berechnung der betroffenen Postfächer und ihrer Speichererweiterungen aus.

MIA zeigt betroffene Adressen, Fristen und die Wahl zwischen Weiterführung, Transfer und bewusstem Auslaufen. Den drohenden Verlust im Master Admin und später dem Grok-Bot im freigegebenen Umfang anzeigen. Keine neue kostenpflichtige Domainverlängerung ohne ausdrückliche Zustimmung. Ab bestätigtem Verlust die E-Mails nach P8B.33 sichern.

| Situation | Folge für MAGICKS Mail |
| --- | --- |
| Website gekündigt, Wahl zur Domain noch offen | Erreichbarkeit prüfen, an die Entscheidung erinnern und rechtzeitig eskalieren. |
| Domain wird ausdrücklich weitergeführt oder erfolgreich transferiert | Bei gesichertem Mailrouting bleibt der Mailvertrag nutzbar. |
| Mailanbieter gestört, Domain weiter unter Kontrolle | Störung nach [P8B.28](#p8b28--ausfall-des-mailanbieters) behandeln. |
| Domainverlust bestätigt | Entgelte für betroffene Postfächer und deren Speicheraufpreise aussetzen. [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust) beginnt. |

Die konfigurierbare Folge aus [P8.18](P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust) richtet sich nach dem letzten sicheren Handlungszeitpunkt des tatsächlichen Anbieters. Startwerte sind 60, 30, 14 und 7 Tage sowie 48 Stunden vorher. Zuletzt intern eskalieren. Bei später Kündigung nur noch sinnvolle Hinweise senden. Für die Überbrückung bis zum bezahlten Website-Ende gilt [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende).

Bezahlte Laufzeiten, bestehende unabhängige Verträge und die Überbrückung nach P8.115 bleiben gewahrt. Eine kurzzeitige DNS-Störung oder ein Transfer mit gesichertem Mailbetrieb lösen keine Rettungsfrist aus.

**Offener Nachweis.** P8B und P9 benötigen einen belastbaren Nachweis für Verlust und Zeitpunkt je Domain. P11–P11C klären bereits abgerechnete Beträge, Zeitanteile und Korrekturen. P13 prüft die tatsächlichen Folgekosten.

---

## P8B.33 · 30 Tage Rettungsfrist bei Domainverlust

**BESCHLOSSEN (Konzept)** · [DEC-P8B-33-001](../decisions/REGISTER.md#dec-p8b-33-001) · **PF-P8B-33** · **GEPLANT**

Bei bestätigtem Domainverlust beginnt für die betroffenen Postfächer eine kostenlose Rettungsfrist von 30 Tagen. Vorhandene Nachrichten bleiben in dieser Zeit geschützt beim Mailanbieter.

Keine Postfach- oder Speichergebühren während der Rettung. Berechtigten den geschützten Export ermöglichen. Bei Rückgewinnung die Wiederaktivierung anbieten. MIA begleitet den Vorgang. Sieben Tage und 24 Stunden vor Fristablauf erinnern. Danach enden die betroffenen Mailverträge ohne erfolgreiche Fortführung. Für die Löschung gelten P8B.36 und P12.

Die 30 Tage beginnen mit dem bestätigten Verlust der Domain. Weder der Tag der Website-Kündigung noch eine erste Fehlermeldung setzt diese Frist in Gang. Für rechtzeitige Rettungsaufträge hat [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) Vorrang. Die technische Datensicherung beim Anbieter nach [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails) bleibt ein gesonderter Nachweis.

Ein neuer Domaininhaber erhält niemals Zugriff auf frühere Postfächer oder deren Inhalte. Die Kontrolle der Domain allein berechtigt weder zum Export noch zur Übernahme. Die Rettungsfrist ist keine Zusage laufender Zustellung.

**Offener Nachweis.** Vor Anbieterentscheidung geschützte Aufbewahrung trotz Domainverlust, Nachweis früherer Berechtigungen, Export und Abgrenzung zu neuen Inhabern prüfen. P12 regelt die Löschung, P13 die Einkaufskosten.

---

## P8B.34 · Wiederaktivierung nach Rückgewinnung der Domain

**BESCHLOSSEN (Konzept)** · [DEC-P8B-34-001](../decisions/REGISTER.md#dec-p8b-34-001) · **PF-P8B-34** · **GEPLANT**

Bei Rückgewinnung innerhalb der Rettungsfrist prüft MAGICKS erneut Domainberechtigung und technische Konfiguration. Der zuständige Hauptbenutzer bestätigt die Wiederaktivierung mit einer starken Identitätsprüfung.

Nach Freigabe frühere Postfächer, Aliasse, Ordner, Nachrichten und Speicherpakete im technisch möglichen Umfang automatisiert wieder bereitstellen. MIA begleitet den Kunden. Pro Postfach erst ab tatsächlicher Nutzbarkeit wieder abrechnen. Keine Einrichtungs- oder Reaktivierungsgebühr und keine Nachberechnung der Ausfallzeit.

**Beispiel.** Am 1. März geht die Domain verloren. Am 12. März erhält das Unternehmen sie zurück. Erst am 13. März ist das bestätigte Postfach wieder nutzbar. Der Preis läuft ab dem 13. März. Für den Zeitraum vom 1. bis einschließlich 12. März fällt keine nachträgliche Postfach- oder Speichergebühr an.

Keine Garantie für Nachrichten, die während des Ausfalls nicht zugestellt wurden. Zugriffsrechte auf frühere Inhalte gesondert beachten. Rechtzeitige offene Aufträge sind nach P8B.36 geschützt.

**Offener Nachweis.** Unterstützte Wiederherstellung je Anbieter, Teilerfolg, eindeutige Nutzerzuordnung, Prüfung von Versand und Empfang und korrekte Wiederaufnahme der Abrechnung in P9 und P11–P11C belegen.

---

## P8B.35 · Geschützter Export des eigenen Postfachs

**BESCHLOSSEN (Konzept)** · [DEC-P8B-35-001](../decisions/REGISTER.md#dec-p8b-35-001) · **PF-P8B-35** · **GEPLANT**

Berechtigte können ihr eigenes Postfach vollständig und kostenlos einschließlich Ordnerstruktur und Anhängen exportieren. Die Exportmöglichkeit ist eine Anforderung an die Anbieterauswahl.

Die Funktionen des Anbieters oder des Mailprogramms nutzen. Möglichst gängige Formate wie MBOX oder EML vorsehen. MIA erklärt die Schritte passend zum Programm. Während der Rettungsfrist vor dem Export Identität und bisherige Berechtigung erneut prüfen.

Ein reiner Export aus einem Programm mit unvollständiger lokaler Kopie belegt noch keinen vollständigen Export. Vor Anbieterwahl deshalb auch einen Fall mit älteren Nachrichten, Unterordnern und Anhängen außerhalb der lokalen Kopie prüfen. Die Vorgabe gilt unabhängig von einem kostenpflichtigen Website-Platz.

Die Verwaltung eines Mailvertrags berechtigt nicht automatisch zum Export fremder Postfächer. Keine eigene Exportsoftware und keine dauerhafte Speicherung der exportierten Nachrichten bei MAGICKS. Keine Übergabe von Korrespondenz an Nachfolger.

**Offener Nachweis.** Vollständigkeit einschließlich Unterordnern und Anhängen sowie einen autorisierten Weg auch bei gesperrtem Normalzugang oder verlorener Domain nachweisen. Unterstützte Formate und Abläufe mit dem Anbieter prüfen.

---

## P8B.36 · Laufende Rettungsaufträge vor Löschung schützen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-36-001](../decisions/REGISTER.md#dec-p8b-36-001) · **PF-P8B-36** · **GEPLANT**

Ein rechtzeitig und berechtigt beantragter Export oder eine Wiederherstellung schützt die betroffenen Daten bis zum Abschluss des Vorgangs vor automatischer Löschung. Die Rettungsfrist verlängert sich nur für diesen Vorgang.

Die bestehende Auftragsüberwachung nutzen. Verzögerungen durch MAGICKS oder den Anbieter verursachen während der Bearbeitung keine zusätzlichen Gebühren. Fehlgeschlagene oder ungewöhnlich lange Aufträge im Master Admin und später für den Grok-Bot im zulässigen Umfang sichtbar machen.

Ein Auftrag am 29. Tag mit drei Tagen Bearbeitungszeit bleibt über den 30. Tag hinaus geschützt. Den Auftrag unter der bestehenden Zuordnung weiterführen. Den Schutz auf die benötigten Daten und den jeweiligen Vorgang begrenzen. Solange der Vorgang offen ist, dürfen die geschützten Daten weder gelöscht noch für einen neuen Nutzer freigegeben werden.

Wiederholte Anträge schaffen keine unbegrenzte kostenlose Aufbewahrung. Ein laufender Auftrag begründet weder einen allgemeinen Gratisbetrieb noch eine pauschale Verlängerung von Zugriffs- und Buchungsrechten. Rechnungsbeginn bei Wiederaktivierung nach P8B.34.

**Offener Nachweis.** P9 und P12 klären den belegten Antragseingang, die Sicherung bei paralleler Löschung, Abbruch, Fehlschlag, Wiederholung, Abschluss und Freigabe der Daten zur Löschung. Anbieterunterstützung nachweisen.

---

## P8B.37 · 30 Tage Rettungsfrist bei regulärer Kündigung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-37-001](../decisions/REGISTER.md#dec-p8b-37-001) · **PF-P8B-37** · **GEPLANT**

Nach dem bezahlten Vertragsende eines regulär gekündigten Postfachs gilt ebenfalls eine kostenlose Rettungsfrist von 30 Tagen. Versand und Empfang des gekündigten Postfachs enden mit der bezahlten Laufzeit.

Geschützte Aufbewahrung beim Anbieter, kostenloser Export für Berechtigte und Möglichkeit einer kostenpflichtigen Reaktivierung nach ausdrücklicher Bestätigung. Sieben Tage und 24 Stunden vor der vorgesehenen endgültigen Löschung erinnern. Laufende Aufträge nach P8B.36 schützen. Anschließend gilt die Löschregelung aus P12.

| Auslöser | Beginn der 30 Tage | Erinnerung | Was geschützt bleibt |
| --- | --- | --- | --- |
| Bestätigter Domainverlust nach [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust) | Zeitpunkt des bestätigten Verlusts | Sieben Tage und 24 Stunden vor Fristablauf | Berechtigter Export und Wiederaktivierung nach Rückgewinnung |
| Reguläre Kündigung nach [P8B.9](#p8b9--ein-postfach-vollständig-kündigen) | Bezahltes Ende des Postfachs | Sieben Tage und 24 Stunden vor vorgesehener Löschung | Berechtigter Export und ausdrücklich bestätigte kostenpflichtige Reaktivierung |

Bis zum bezahlten Ende gilt der bestehende Vertrag einschließlich eines möglichen Widerrufs nach [P8B.9](#p8b9--ein-postfach-vollständig-kündigen). Eine dort vorgesehene separate Zugangssperre bleibt möglich. Die 30 Tage verlängern weder das Website-Abo noch die Laufzeit anderer Produkte. Die Entscheidung über kollidierende Fristen bleibt in P12 offen.

Die Kündigungserinnerungen aus P8B.9 betreffen das Vertragsende. Die Löschhinweise betreffen das Ende der Datenaufbewahrung. Kein doppeltes Rettungsfenster allein durch mehrere Meldungen. Die gesonderte Aliasumwandlung nach P8B.8 behält ihren vorgesehenen Zustellweg.

**Offener Nachweis.** P12 klärt überlappende Fristen, Löschzeitpunkt und Erinnerungen bei laufenden Aufträgen. Verfügbarkeit ohne regulären Betrieb und reale Anbieterkosten in P13 prüfen.

---

## P8B.38 · Eine Adresse während der Rettungsfrist wiederverwenden

**BESCHLOSSEN (Konzept)** · [DEC-P8B-38-001](../decisions/REGISTER.md#dec-p8b-38-001) · **PF-P8B-38** · **GEPLANT**

Der Hauptbenutzer kann nach erneuter starker Identitätsbestätigung die bisherige Adresse für die berechtigte Reaktivierung, ein leeres neues Postfach oder einen kostenlosen Alias eines vorhandenen Postfachs verwenden. MIA erklärt die Unterschiede und empfiehlt die günstigste passende Lösung.

Bei einer Rückkehr nach regulärem Vertragsende den Preis nach [P8B.71](#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung) vor der Bestätigung ausweisen.

Vor Reaktivierung Rechte an den Inhalten prüfen. Bei Neuvergabe die Freigabe der Adresse nachweisen und alte und neue Daten strikt trennen. Frühere Passwörter, Zugriffsrechte, Sitzungen, Links und Weiterleitungsregeln nicht übernehmen. Alte Exportrechte und die ursprüngliche Rettungsfrist bleiben bei Neuvergabe bestehen.

| Wahl | Neue Nachrichten | Bisherige Daten |
| --- | --- | --- |
| Altes Postfach reaktivieren | Nach bestätigter Wiederfreigabe in das reaktivierte Postfach | Nur nach gesonderter Berechtigungsprüfung zugänglich |
| Neues Postfach mit derselben Adresse | In das neue, anfangs leere Postfach | Getrennt und nur für bisher Berechtigte exportierbar |
| Kostenlosen Alias einrichten | In das gewählte vorhandene Zielpostfach | Kein Altbestand am Aliasziel |

Die letzte Option verlangt ein geeignetes vorhandenes Ziel gemäß [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer). Für alle drei Wege bleibt die Berechtigung an der Domain Voraussetzung. Eine Neuvergabe nach [P8B.20](#p8b20--frühere-adressen-erneut-nutzen) hebt niemals die Trennung von alten und neuen Inhalten auf.

Kann der Anbieter die sichere Trennung nicht gewährleisten, ist die Neuvergabe erst nach sicherer Freigabe möglich. Eine bestehende Neuzuordnung weder überschreiben noch mit alten Nachrichten vermischen. Die Kostenbestätigung für kostenpflichtige Vorgänge und P8B.22 bleiben verbindlich.

**Offener Nachweis.** Technische Trennung von Adresse, bisherigem Datenbestand und neuer Zustellung, gleichzeitige Aufträge sowie spätere Löschung ausschließlich des Altbestands beim Anbieter prüfen.

---

## P8B.39 · Letztes Postfach und Rückkehr als Mailkunde

**BESCHLOSSEN (Konzept)** · [DEC-P8B-39-001](../decisions/REGISTER.md#dec-p8b-39-001) · **PF-P8B-39** · **GEPLANT**

Nach Ende des letzten Postfachs bleibt dem Unternehmen während der 30-tägigen Rettungsfrist der kostenlose eingeschränkte Portalzugang samt Mail-Bestandskundenstatus erhalten. Es kann in diesem Zeitraum Postfächer reaktivieren oder neu buchen.

Nach Fristende ohne weiteren Mailvertrag endet der Mail-Bestandskundenstatus. Ohne aktive Website und ohne Mailvertrag ist zum Marktstart eine neue Mailbuchung erst wieder mit einer Website möglich. Die Einschränkung entfällt bei zentraler Freigabe des eigenständigen Mailvertriebs nach P8B.11.

Die Frist aus [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) ist zugleich das Zeitfenster für die Rückkehr als Bestandskunde. Sie startet durch den Wegfall des letzten Postfachs kein zweites Mal. Aus einer Fristverlängerung für einen rechtzeitigen Antrag nach [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) entsteht kein davon unabhängiges Recht auf neue Buchungen.

Eigenständige Domainverträge bleiben unberührt. Rechnungen und Vertragsunterlagen bleiben im Rahmen der späteren Aufbewahrungsregeln zugänglich. Rechtzeitig laufende Aufträge nach P8B.36 abschließen. Der bloße Schutz eines Exports verlängert keine allgemeine Buchungsberechtigung.

**Offener Nachweis.** P9 und P10 prüfen Status bei mehreren Verträgen und gleichzeitig eintreffenden Buchungen, insbesondere am Fristende. P11–P12 klären den Zugang zu Vertragsunterlagen und Rechnungen nach Vertragsende.

---

## P8B.40 · Nicht erreichbarer Notfallkontakt

**BESCHLOSSEN (Konzept)** · [DEC-P8B-40-001](../decisions/REGISTER.md#dec-p8b-40-001) · **PF-P8B-40** · **GEPLANT**

Bei bestätigter dauerhafter Unzustellbarkeit die unabhängige Notfallkontaktadresse als ungültig markieren. Bei vorübergehenden Zustellproblemen zunächst erneut versuchen.

Bei einer unzustellbaren Preisankündigung gilt zusätzlich [P8B.64](#p8b64--nicht-zustellbare-preisankündigungen). Eine nicht erreichbare Vertragsadresse macht die unabhängige Notfalladresse nicht automatisch ungültig.

Die Zustellmeldungen der Plattform-E-Mails verwenden. Den Zustand im Portal deutlich und im Master Admin sichtbar machen. MIA fordert den zuständigen Hauptbenutzer zur Aktualisierung auf. Die Ersatzadresse verifizieren. Bei einem gleichzeitig kritischen Ereignis intern eskalieren.

Wenn die bisherige Adresse nicht erreichbar ist, bleibt der Hinweis im Portal wichtig. Der Ausfall des Meldewegs und der Zustand des betroffenen Maildienstes sind getrennt zu zeigen. Für den Adresswechsel gilt [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt).

Kein regelmäßiger Testversand, keine zweite Pflichtadresse und keine kostenpflichtigen Kunden-SMS als Ersatz. Funktionierende Postfächer bleiben aktiv. Die eigenständige Alarmierung des Owners aus P8 bleibt bestehen.

**Offener Nachweis.** Anbieter der Plattformmails auf auswertbare Rückmeldungen prüfen. Vorübergehende Ablehnung, dauerhaft ungültige Adresse, abgewiesene Einzelmail und verspätete Rückmeldung zur früheren Adresse sicher unterscheiden.

---

## P8B.41 · Gemeinsame Warnungen für mehrere Websites

**BESCHLOSSEN (Konzept)** · [DEC-P8B-41-001](../decisions/REGISTER.md#dec-p8b-41-001) · **PF-P8B-41** · **GEPLANT**

Pro Unternehmen genügt eine unabhängige Notfallkontaktadresse. Bei einer Störung wird der zuständige Hauptbenutzer informiert. Bei kritischen Ereignissen erhält zusätzlich der gemeinsame Notfallkontakt eine Warnung.

Meldungen zu derselben Störung für mehrere Websites eines Unternehmens zusammenfassen. Die Ansicht je Empfänger auf dessen Zuständigkeit begrenzen. Auch nach Ende einer Website die Zuständigkeit des fortlaufenden Mailvertrags beachten.

Bei einem gemeinsamen Ausfall für drei Websites erhält der gemeinsame Kontakt die zusammengefasste Warnung. Jeder zuständige Hauptbenutzer sieht die eigenen betroffenen Verträge. Den individuellen Meldeweg nach [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer) auch bei einer Sammelmeldung erhalten.

Eine Zusammenfassung darf eine sofort erforderliche Warnung nicht verzögern. Keine Postfachinhalte, Passwörter oder Zugangsdaten übermitteln. Keine Einsicht in fremde Zuständigkeiten und keine neue Rollenverwaltung. Besondere Warnpflichten aus P8B.26 bis P8B.28 bleiben bestehen.

**Offener Nachweis.** P9 und P10 prüfen die Abgrenzung von Unternehmen, Zuständigkeiten, mehreren betroffenen Websites, überlappenden Empfängern und Entwarnungen bei nur teilweiser Wiederherstellung.

---

## P8B.42 · Zuständigkeit für den gemeinsamen Notfallkontakt

**BESCHLOSSEN (Konzept)** · [DEC-P8B-42-001](../decisions/REGISTER.md#dec-p8b-42-001) · **PF-P8B-42** · **GEPLANT**

Der Hauptbenutzer, der erstmals MAGICKS Mail für das Unternehmen bucht, übernimmt automatisch die Zuständigkeit für die gemeinsame Notfallkontaktadresse. Diese einzelne Aufgabe lässt sich geschützt an einen anderen Hauptbenutzer desselben Unternehmens übertragen.

Jede Änderung mit erneuter starker Identitätsbestätigung absichern und protokollieren. Die neue Adresse verifizieren. Über eine Änderung die bisherige Adresse und alle betroffenen Hauptbenutzer informieren. Bei verlorenem Zugang gilt der Workstream für Authentifizierung und Kontosicherheit.

Für einen verlorenen Zugang den Workstream [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) heranziehen. Die bloße Kenntnis einer Warnadresse und der Empfang einer Warnung genügen nie zur Übernahme des Kontos.

Die Zuständigkeit verleiht keine zusätzlichen Rechte an Websites, Verträgen oder Postfachinhalten. Ein Wechsel des Verwalters eines einzelnen Mailvertrags ist keine automatische Übertragung dieser unternehmensweiten Aufgabe. Der Empfang einer Warnung selbst verleiht keine Rechte.

**Offener Nachweis.** Übergabe, Ausscheiden der zuständigen Person, verlorener Zugriff, nicht erreichbare Altadresse, Meldungsnachweis und Gültigkeit während eines Wechsels mit dem Sicherheitsworkstream klären.

---

## P8B.43 · Einrichtung der Maildomain und DNS-Prüfung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-43-001](../decisions/REGISTER.md#dec-p8b-43-001) · **PF-P8B-43** · **GEPLANT**

Bei von MAGICKS verwalteter DNS-Konfiguration richtet MAGICKS die erforderlichen Mail-Einträge im freigegebenen Auftrag automatisch ein. Bei externer DNS-Verwaltung die benötigten Werte zum Kopieren bereitstellen, mit MIA anleiten und die veröffentlichten Ergebnisse automatisch prüfen.

Domain-Gateway und E-Mail-Gateway gemeinsam nutzen. MX, SPF, DKIM und DMARC gemäß Anbieter und freigegebener Konfiguration berücksichtigen. Autodiscover und Autoconfig einbeziehen, soweit unterstützt. Vorherigen Stand vor Änderungen sichern, vorhandene Maildienste schützen und das Ergebnis anschließend prüfen.

| Eintrag oder Verfahren | Was MAGICKS je nach Anbieter vorbereitet und prüft |
| --- | --- |
| MX | Ziele und Prioritäten für eingehende E-Mails |
| SPF | Freigegebene Absenderdienste unter Berücksichtigung bereits genutzter Versandwege |
| DKIM | Vom Anbieter vorgesehene öffentliche Schlüssel oder Verweise für die jeweiligen Selektoren |
| DMARC | Vereinbarte Richtlinie für die Domain unter Berücksichtigung der bestehenden Versandwege |
| Autodiscover und Autoconfig | Angaben zur automatischen Einrichtung unterstützter Mailprogramme |

Die bei der Einrichtung bestätigten Werte sind die Vergleichsgrundlage für [P8B.44](#p8b44--laufende-überwachung-der-maildomain). Keine universellen Servernamen oder pauschale DMARC-Vorgabe übernehmen. Die Kontrolle der Website allein belegt keine Berechtigung zur DNS-Verwaltung. Bei autorisierter Domainumstellung die Grenzen von [P8.116](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) beachten.

Bestehende Einträge nie ungeprüft überschreiben. Nur eigene autorisierte Änderungen kontrolliert zurücknehmen. Kein Mailumzug zum Start, kein Schreibzugriff bei rein externer Verwaltung. Bei unklarer Lage vor dem Eingriff klären. Berechnung erst bei nachgewiesener Nutzbarkeit nach P8B.16.

**Offener Nachweis.** Je Anbieter mögliche Einträge, Kombination mit vorhandenen Absendern, Berechtigungen, automatische Erkennung, Nachweis der Veröffentlichung und sichere Rücknahme ohne Überschreiben zwischenzeitlicher Änderungen prüfen.

---

## P8B.44 · Laufende Überwachung der Maildomain

**BESCHLOSSEN (Konzept)** · [DEC-P8B-44-001](../decisions/REGISTER.md#dec-p8b-44-001) · **PF-P8B-44** · **GEPLANT**

Die kostenlose DNS-Überwachung von MAGICKS Mail prüft täglich im Hintergrund, unmittelbar nach bekannten DNS-Änderungen, bei erkannten Zustellungsproblemen und nach einem Domaintransfer die öffentlich sichtbare Mailkonfiguration.

Über das vorhandene Monitoring die freigegebenen Sollwerte je Domain mit den veröffentlichten DNS-Einträgen vergleichen. Zuständige Nameserver und mögliche Zwischenspeicherung beachten. Kundenportal und Master Admin zeigen den aktuellen Stand. Der künftige Grok-Bot sieht ausschließlich freigegebene Zustände.

| Befund | Vorgehen |
| --- | --- |
| Eindeutig eigener technischer Fehler | Nur im autorisierten Umfang und innerhalb der Reparaturgrenzen aus [P8.66](P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung) und [P8.68](P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen) beheben. |
| Bestätigte Kundenänderung bei verwaltetem DNS | Auswirkungen erklären, Reparatur anbieten und Bestätigung nach [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) einholen. |
| Externe DNS-Verwaltung | Konkrete Abweichung erklären und durch MIA anleiten. Veröffentlichung erneut prüfen. |
| Unterschiedliche Antworten oder unklare Ursache | Zuständigen Nameserver, zwischengespeicherte Ergebnisse und bekannte Änderungen abgleichen. Keine fremden Werte überschreiben. |
| Kritischer Ausfall des Mailverkehrs | Sofort nach [P8B.28](#p8b28--ausfall-des-mailanbieters) alarmieren, auch bei unauffälligen DNS-Werten. |

Der öffentliche Abruf erfordert keinen Zugriff auf Outlook. Ändert jemand dort einen Port, das Kennwort oder entfernt das Konto vom Gerät, erscheint dies nicht als Änderung der öffentlichen DNS-Einträge. Den Zeitpunkt einer externen Änderung kennt MAGICKS nur, soweit er gemeldet oder bei einer Prüfung erkennbar wird.

Nur eindeutig eigene technische Fehler im freigegebenen Rahmen kontrolliert automatisch beheben. Bei Kundenänderungen warnen und Reparatur nach Bestätigung anbieten. Bei externer Verwaltung erklärt MIA die Korrektur. Kritischen Ausfall sofort gemäß P8B.28 melden. DNS, tatsächlicher Mailbetrieb und Gerätekonfiguration getrennt beurteilen.

**Offener Nachweis.** Prüfen, wie sich relevante Abweichungen, legitime Zusatzwerte, zwischengespeicherte Antworten und unbekannte Ursachen unterscheiden lassen. Grenzen der Selbstheilung, Freigaben, Zustellnachweise und Meldewege vor Betrieb belegen.

---

## P8B.45 · MIA hilft bei E-Mail-Problemen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-45-001](../decisions/REGISTER.md#dec-p8b-45-001) · **PF-P8B-45** · **GEPLANT**

Bei einer gemeldeten Mailstörung prüft MIA automatisch die verfügbaren, für die anfragende Person freigegebenen Zustände. Anschließend erklärt sie den Befund und leitet die Person Schritt für Schritt durch die passende Fehlerbehebung.

DNS-Konfiguration, Postfachstatus und Sperren, Speicherbelegung, bekannte Anbieterstörungen, Domainstatus und Laufzeit sowie verfügbare technische Zustellfehler über bestehende Schnittstellen und das Monitoring prüfen. Bei Bedarf Gerät und Programm erfragen. Fehlende Informationen als ungeklärt kennzeichnen.

| MIA prüft im erlaubten Umfang | Grenze der Aussage |
| --- | --- |
| Öffentliche Mail-Einträge | Zeigen den DNS-Stand. Sie belegen keine erfolgreiche Zustellung. |
| Postfachstatus und Sperre | Zeigen den bekannten Anbieterstand. Eine unklare Ursache bleibt offen. |
| Speicherbelegung | Zeigt bekannte Grenzen und Handlungsbedarf, ohne Nachrichten zu lesen. |
| Bekannte Anbieterstörung | Versand, Empfang und Verwaltung getrennt beurteilen. |
| Domainstatus und Laufzeit | Bei drohendem Verlust rechtzeitig die vorgesehenen Optionen erklären. |
| Verfügbare technische Zustellfehler | Nur freigegebene, inhaltsfreie Hinweise nutzen. Fehlende Daten sind keine Entwarnung. |

**Beispiel für eine Kundenantwort**

> Die Mail-Einträge deiner Domain stimmen mit den erwarteten Werten überein. Dein Anbieter meldet gerade keine Sperre. Ob die vermisste Nachricht angekommen ist, kann ich hier nicht feststellen. Welches Mailprogramm und welches Gerät verwendest du?

Nach der Antwort die passende freigegebene Anleitung aus [der Kundenhilfe](../admin/HILFE.md) verwenden. Für Outlook auf einem Gerät kann MIA etwa beim Abgleich der Servernamen, Ports und Verschlüsselung mit den Anbieterangaben helfen, soweit das Programm diese Einstellungen anbietet. MIA fordert weder Kennwörter noch Nachrichteninhalte an.

Offene Probleme nach [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) übergeben. Persönliche Diagnosen ohne Portalplatz erfordern die Prüfung aus [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz).

Kein Zugriff auf Passwörter, E-Mail-Inhalte, Anhänge oder lokale Einstellungen. MIA steuert keine Endgeräte fern. Unauffällige Statuswerte beweisen weder die Zustellung einer Nachricht noch eine falsche Geräteeinstellung. Keine zusätzlichen Rechte und kein automatischer Eingriff allein durch die Diagnose.

**Offener Nachweis.** Für jeden Dienst verfügbare und aktuelle Statusdaten, sichere Begrenzung auf berechtigte Nutzer, inhaltsfreie Fehlerangaben, freigegebene Geräteanleitungen sowie Verhalten bei unvollständigen oder widersprüchlichen Signalen prüfen.

---

## P8B.46 · Offene Mailprobleme an den Support übergeben

**BESCHLOSSEN (Konzept)** · [DEC-P8B-46-001](../decisions/REGISTER.md#dec-p8b-46-001) · **PF-P8B-46** · **GEPLANT**

Kann MIA ein Mailproblem nicht lösen und ist weitere Klärung erforderlich, legt sie automatisch einen internen Supportvorgang in der bestehenden Auftragsverwaltung an. MAGICKS koordiniert die Bearbeitung.

Unternehmen, betroffenes Postfach, Fehlerbild, Prüfungen, bisherige Lösungsversuche, technische Auffälligkeiten, Dringlichkeit und empfohlenen nächsten Schritt festhalten. Den berechtigten Kunden über Fortschritte informieren und den Bearbeitungsstand im Portal beziehungsweise im geschützten Mail-Support anzeigen.

| Befund | Weiteres Vorgehen |
| --- | --- |
| Eigener technischer Fehler | Nur im freigegebenen Rahmen und innerhalb der bestehenden Grenzen automatisch beheben. |
| Problem beim Mailanbieter | MAGICKS klärt den Fall mit dem Dienst und informiert den Kunden. |
| Unklare Ursache | Im Master Admin über den Filter „Handlungsbedarf“ nach [P6.13](P6-KI-Rollen.md#p613--handlungsbedarf) vorlegen. |
| Lokales Geräteproblem | Passende Anleitung nach [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen) innerhalb des Umfangs aus [P8B.48](#p8b48--leistungsumfang-des-enthaltenen-mail-supports) anbieten. |
| Kritischer Sicherheitsvorfall | Sofort nach [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer) eskalieren. Keine gewöhnliche Bearbeitungsrunde abwarten. |

Für die vom privaten Gespräch getrennte Bearbeitung gelten [P8.107](P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) und [P8.112](P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern). Die technische Zuordnung ersetzt keine Berechtigung am Postfach.

Keine privaten Chatverläufe, Passwörter oder E-Mail-Inhalte übernehmen. Bei kritischen Sicherheitsproblemen sofort eskalieren. Automatische Maßnahmen und der spätere Grok-Bot bleiben auf freigegebene Befugnisse begrenzt. Keine frei anforderbare menschliche Prüfung.

**Offener Nachweis.** P9 und P10 prüfen Zugriff, Fortführung ohne ursprünglichen Chat, Information des Kunden und die Übergabe an den Anbieter mit ausschließlich erforderlichen technischen Angaben.

---

## P8B.47 · Gemeinsame Ursache mehrerer Supportmeldungen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-47-001](../decisions/REGISTER.md#dec-p8b-47-001) · **PF-P8B-47** · **GEPLANT**

Gleichartige Meldungen automatisch erkennen. Erst bei bestätigter gemeinsamer Ursache die betroffenen Kundenvorgänge mit einem zentralen technischen Störungsvorgang verknüpfen.

Der Master Admin zeigt die Anzahl betroffener Unternehmen und Postfächer sowie den Bearbeitungsstand. MIA informiert Betroffene einzeln im jeweils zulässigen Umfang. Der künftige Grok-Bot darf den zentralen Vorgang im freigegebenen Rahmen überwachen. Nach geprüfter Wiederherstellung automatisch informieren.

**Beispiel für die interne Ansicht.** Bei 67 Meldungen zu 183 betroffenen Postfächern von 50 Unternehmen genügt nach bestätigter gemeinsamer Ursache eine technische Untersuchung. Meldungen, betroffene Postfächer und Unternehmen getrennt zählen. Für Warnungen gilt [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites). Die Behebung des zentralen Fehlers schließt verbliebene Einzelfälle nicht automatisch.

Die Mandantentrennung bleibt bestehen. Kein Kunde erfährt, welche anderen Unternehmen betroffen sind. Verbleibende Einzelprobleme bleiben offen. Die Verknüpfung verzögert keine kritische Warnung.

**Offener Nachweis.** Gemeinsame Ursache, korrekte Zählung, getrennte Sichten, geänderte Zuordnung, Teilentwarnung und Fortsetzung einzelner Fälle in P9 und P10 prüfen.

---

## P8B.48 · Leistungsumfang des enthaltenen Mail-Supports

**BESCHLOSSEN (Konzept)** · [DEC-P8B-48-001](../decisions/REGISTER.md#dec-p8b-48-001) · **PF-P8B-48** · **GEPLANT**

Reguläre Unterstützung durch MIA rund um MAGICKS Mail ist im Postfachpreis enthalten und verbraucht kein kostenpflichtiges Website-Änderungskontingent.

Einrichtungshilfe, Anleitungen für Smartphones und Computer, automatische Diagnose, Hilfe bei Passwortproblemen, Korrektur eigener Infrastrukturfehler, Anbieterkommunikation, DNS-Hilfe, Exporthilfe sowie Sicherheits- und Störungsmeldungen abdecken. Tatsächliche KI- und Supportkosten intern für P13 erfassen.

Die Ermittlung der tatsächlichen Aufwände folgt [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse). Supportkosten einmal dem Mailprodukt zuordnen. Eine Hilfestellung ist kein Website-Änderungsauftrag gemäß [P2.4](P2-Pricebook.md#p24--ki-verbrauch-und-änderungskontingente). Wirklich beauftragte Änderungen an der Website bleiben von der Mailhilfe getrennt.

Ausgeschlossen sind Fernwartung, Reparatur fremder Programme wie Outlook, allgemeine Computer- und Netzwerkreparaturen, persönliche Geräteeinrichtung, individuelle IT-Beratung und der Umzug bestehender Postfächer. Kostenpflichtige Zusatzleistungen bleiben ausdrücklich bestätigungspflichtig.

**Offener Nachweis.** P2, P10 und P13 gleichen Leistungsbeschreibung, Kostenart und einmalige interne Kostenerfassung mit der zentralen Wirtschaftlichkeitsrechnung ab.

---

## P8B.49 · Mail-Support ohne kostenpflichtigen Portalplatz

**BESCHLOSSEN (Konzept)** · [DEC-P8B-49-001](../decisions/REGISTER.md#dec-p8b-49-001) · **PF-P8B-49** · **GEPLANT**

Postfachnutzer erhalten Mail-Support ohne zusätzlichen kostenpflichtigen Portalplatz und ohne weitere Supportgebühr. Persönliche Informationen erfordern eine erfolgreiche Prüfung der Identität und der Berechtigung am konkreten Postfach.

Ohne Prüfung allgemeine Einrichtungshilfe, Outlook-Anleitungen und allgemeine Störungshinweise geben. Nach Prüfung zusätzlich die eigene Belegung, die eigene Postfachdiagnose und die eigenen Supportvorgänge zugänglich machen. Dafür die Anbieterfunktionen oder den Workstream für Authentifizierung und Kontosicherheit nutzen.

| Anliegen über den Mail-Support | Ohne Prüfung | Nach Prüfung des eigenen Postfachs |
| --- | --- | --- |
| Allgemeine Einrichtung und Outlook-Hilfe | Ja | Ja |
| Allgemeine Störungshinweise | Ja | Ja |
| Eigene Speicherbelegung | Nein | Ja |
| Diagnose des eigenen Postfachs | Nein | Ja |
| Eigene Supportvorgänge verfolgen | Nein | Ja |
| Kostenpflichtig buchen | Nein | Nein |
| Unternehmen oder andere Postfächer verwalten | Nein | Nein |

Die eigene Anfrage nach [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen) ist möglich, sobald die Person geprüft ist. Eine getrennt bestehende Vertragsbefugnis nach [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) bleibt davon unberührt.

Aus dem Mail-Support folgen weder Zugang zum Unternehmensportal noch Einblick in andere Postfächer, Verwaltungsbefugnisse oder Kaufrechte. Keine neue Benutzerrolle. Bei verlorenem Postfachzugang ist ein sicherer alternativer Prüfweg nötig. Die Notfalladresse allein genügt nicht.

**Offener Nachweis.** Vor Anbieterentscheidung den eingeschränkten Supportzugang, den alternativen Prüfweg bei verlorenem Zugang und den Rechteentzug nach einer Neuvergabe prüfen. Das konkrete Verfahren bleibt dem Sicherheitsworkstream vorbehalten.

---

## P8B.50 · Speichererweiterung als Mitarbeiter anfragen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-50-001](../decisions/REGISTER.md#dec-p8b-50-001) · **PF-P8B-50** · **GEPLANT**

Ein geprüfter Postfachnutzer kann über MIA mehr Speicher für sein eigenes Postfach anfragen. Nur der für den Mailvertrag zuständige Hauptbenutzer darf die Mehrkosten ausdrücklich bestätigen.

MIA prüft die tatsächliche Belegung, erklärt kostenlose Bereinigungsmöglichkeiten und empfiehlt die günstigste passende Stufe. Auf Wunsch die Anfrage per E-Mail und im Kundenportal zur Genehmigung oder Ablehnung vorlegen. Nach Freigabe und erneuter Prüfung die Erweiterung automatisch anstoßen. Den Antragsteller über das Ergebnis informieren.

**Beispiel einer Freigabe im Kundenportal.** Die zuständige Person kann genehmigen oder ablehnen.

| Angabe | Beispiel |
| --- | --- |
| Postfach | vertrieb@example.org |
| Ist-Belegung | 24,3 von 25 GB |
| Gewünschte Gesamtgröße | 50 GB |
| Monatlicher Mehrpreis | 2,99 € netto |
| Beginn | Anteilig für die Restperiode ab nachgewiesener Nutzbarkeit |

Vor der Entscheidung gelten die jeweils wirksamen Preise nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) und [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail). Bei Ablehnung bleibt der bestehende Umfang erhalten. Bei Zustimmung Genehmigung, Bearbeitungsstand und Erfolg nach [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung) unterscheiden. Ein ungeklärter Anbieterstand ist kein Grund für eine zweite Buchung.

Den bestehenden Freigabeweg aus P8.101 nutzen. Nur betroffene Adresse, Belegung, beantragte Stufe, Mehrpreis und Abrechnungsweise übermitteln. Der persönliche Dialog bleibt privat. Keine Berechnung bei Ablehnung oder fehlgeschlagener Freischaltung. Der anteilige Mehrpreis beginnt erst ab nachgewiesener Nutzbarkeit.

**Offener Nachweis.** P9 bis P11C prüfen Bindung an Postfach und Vertragsversion, tatsächlichen Anbieterstand, unveränderte Preisfolge, Wiederholungen und die Mitteilung des tatsächlichen Ergebnisses.

---

## P8B.51 · Ausstehende Genehmigung bei knappem Postfachspeicher

**BESCHLOSSEN (Konzept)** · [DEC-P8B-51-001](../decisions/REGISTER.md#dec-p8b-51-001) · **PF-P8B-51** · **GEPLANT**

Für offene Speicheranfragen die vorhandenen Warnungen bei 80, 90, 95 und 100 Prozent nutzen. Dem zuständigen Hauptbenutzer in der Warnung die offene Anfrage direkt zugänglich machen.

Identische Anfragen zusammenführen. Dem Antragsteller den Bearbeitungsstand anzeigen. MIA bietet weiterhin kostenlose Bereinigungshilfe an. Unmittelbar vor der Freischaltung den aktuellen Speicherbedarf erneut prüfen. Bei 100 Prozent auch den unabhängigen Notfallkontakt warnen.

| Belegung | Bereits vorgesehene Meldung bei offener Anfrage |
| --- | --- |
| 80 % | Regulärer Hinweis im Portal und per E-Mail |
| 90 % | Bereinigung oder passende Erweiterung empfehlen |
| 95 % | Dringende Erinnerung an den zuständigen Hauptbenutzer |
| 100 % | Kritische Warnung einschließlich des unabhängigen Notfallkontakts |

Den Verweis auf die ausstehende Entscheidung nur im dazu berechtigten Kontext anzeigen. Die Warnadresse nach [P8B.27](#p8b27--unabhängige-notfallkontaktadresse) erhält durch eine Benachrichtigung keine Rechte. Ist bereits Speicher frei geworden, vor Ausführung den aktuellen Bedarf sichtbar machen und keine andere Stufe eigenmächtig buchen.

Keine automatische kostenpflichtige Erweiterung und keine automatische Löschung. Ein Hinweis oder Link überträgt keine Entscheidungsrechte. Eine veränderte Stufe oder ein anderer Preis ist von der alten Bestätigung nicht gedeckt.

**Offener Nachweis.** Parallele Anfragen, Bereinigung vor Freischaltung, Änderung der gebuchten Stufe, veraltete Links, Vertretungswechsel und aktuelle Anbieterwerte in P9 und P10 prüfen.

---

## P8B.52 · Vollständig belegtes Postfach

**BESCHLOSSEN (Konzept)** · [DEC-P8B-52-001](../decisions/REGISTER.md#dec-p8b-52-001) · **PF-P8B-52** · **GEPLANT**

Bei vollem Postfach die Betroffenen sofort kritisch warnen, den unabhängigen Notfallkontakt einbeziehen und den Zustand im Kundenportal deutlich anzeigen. MIA bietet Bereinigung oder eine bestätigungspflichtige Erweiterung an.

Bei der Anbieterauswahl eine möglichst vorübergehende Zurückweisung mit Gelegenheit zum erneuten Zustellversuch durch den sendenden Server bevorzugen. Keine stille Löschung eingehender Nachrichten. Bei endgültiger Nichtzustellung eine Fehlermeldung an den Absender vorsehen. Der Versand soll möglichst verfügbar bleiben. Bei ausreichendem Platz Einschränkungen automatisch aufheben und erst nach bestätigter Wiederherstellung automatisch entwarnen.

| Vorfall | Was MAGICKS erklärt |
| --- | --- |
| Vorübergehende Ablehnung | Ein erneuter Versuch durch die sendende Seite ist möglich. Der Empfang dieser Nachricht ist offen. |
| Endgültige Ablehnung | Eine Fehlermeldung an den Absender ist als Anforderung vorzusehen. Den Kunden auf möglicherweise fehlende E-Mails hinweisen. |
| Speicher wieder frei | Anbieterstand und zuvor betroffene Funktion prüfen. Eine Entwarnung gilt für den laufenden Betrieb. Sie belegt keine Nachlieferung. |

Das Freigeben von Speicher und die kostenpflichtige Erweiterung bleiben getrennte Entscheidungen. Der konkrete Funktionsumfang bei voller Belegung ist ein offener Anbieternachweis.

Keine eigene Zwischenspeicherung eingehender Kunden-E-Mails bei MAGICKS. Keine Garantie für Zustellwiederholungen oder Nachlieferung. Die Behandlung von Nachrichten aus MAGICKS-Kontaktformularen folgt gesondert P8B.53.

**Offener Nachweis.** Vor Auswahl für jeden Kandidaten das Verhalten bei voller Quote belegen. Temporäre und endgültige Ablehnung, Rückmeldung an den Absender, Versand, Aktualisierung der Belegung und bestätigte Wiederfreigabe getrennt untersuchen.

---

## P8B.53 · Kontaktformulare bei vollem Empfängerpostfach

**BESCHLOSSEN (Konzept)** · [DEC-P8B-53-001](../decisions/REGISTER.md#dec-p8b-53-001) · **PF-P8B-53** · **GEPLANT**

MAGICKS erkennt, welche Kontaktformulare direkt oder über einen bekannten Alias an ein betroffenes Postfach zustellen. Bei 95 Prozent vor möglichen Ausfällen warnen. Bei 100 Prozent kritisch warnen und den tatsächlichen Zustellungsstand prüfen.

Die vorhandene Zustelllogik aus P8.35 bis P8.37 und P8.123 nutzen. Nach Wiederverfügbarkeit noch offene Vorgänge prüfen und bei belegter Erholung entwarnen. Bei bestätigt fehlgeschlagener Hauptzustellung nur mit noch zulässig vorhandener Nachricht und ausdrücklich freigegebener, verifizierter Ersatzadresse ausweichen.

Für ein MAGICKS-Kontaktformular gilt der Zustellweg aus [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen). Bei vorübergehendem Fehler kontrolliert im verbleibenden Fenster wiederholen. Bei unklarem Ausgang zunächst den Status klären. Bei bestätigter Übergabe an den Maildienst den Text sofort löschen. Diese Übergabe ist kein Nachweis des Empfangs im Postfach.

Der Startwert nach [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes) beträgt höchstens 72 Stunden ab Formulareingang. Ein Versuch oder eine Speichererweiterung setzt die Frist nicht zurück. Ohne Übergabe Text und Anhänge nur so lange wie erforderlich aufbewahren und spätestens am Fristende löschen. Für rechtzeitig übergebene Anfragen gilt die eigene Abruffrist nach [P8.43](P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge). Die Eskalation richtet sich nach [P8.123](P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen). Dieses Verfahren legt keinen Puffer für gewöhnliche Postfachmails an.

Die Quote allein belegt keinen Zustellfehler. Keine blinde Wiederholung, keine parallele Weiterleitung und kein Neuversand nach Inhaltslöschung. Notfall- und Vertragskontakt sind nur für Meldungen bestimmt, sofern sie nicht separat als Formularziel verifiziert und freigegeben wurden.

**Offener Nachweis.** P9 und P10 prüfen die Abhängigkeiten über Aliasse, Rechte je Website, verzögerte Fehlermeldungen, unklare Ergebnisse, Fristende, Inhaltslöschung und einen verifizierten Ersatzweg ohne doppelte Zustellung.

---

## P8B.54 · Unabhängigkeit der Ersatzadresse prüfen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-54-001](../decisions/REGISTER.md#dec-p8b-54-001) · **PF-P8B-54** · **GEPLANT**

Beim Einrichten und bei späteren Änderungen prüfen, ob Haupt- und Ersatzadresse des Kontaktformulars tatsächlich verschiedene Postfächer erreichen, soweit dies technisch erkennbar ist.

Identische Adressen und bekannte Aliasse desselben Postfachs als Ersatz ablehnen. Ein getrenntes Postfach derselben Domain mit Hinweis auf gemeinsame Ausfallrisiken zulassen. Einen unabhängigen externen Eingang empfehlen. Ist die Zuordnung unbekannt, die Adresse verifizieren und die verbleibende Unsicherheit erklären. MIA unterstützt bei der Auswahl.

| Ermittelte Zuordnung | Ergebnis |
| --- | --- |
| Gleiche Adresse | Als Ersatz ablehnen. |
| Andere Adresse, nachweislich dasselbe Postfach | Als Ersatz ablehnen. |
| Anderes Postfach derselben Domain | Möglich. Auf gemeinsames Ausfallrisiko hinweisen. |
| Unabhängiges externes Postfach | Als Ausweichziel empfehlen. |
| Technische Zuordnung unklar | Adresse verifizieren und offen auf die verbleibende Unsicherheit hinweisen. |

Eine später geänderte Zuordnung erneut prüfen. Ein bekanntes identisches Ziel nicht weiter als unabhängigen Ersatz behandeln. Für jedes zulässige Ziel gilt [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse).

Die Ersatzadresse bleibt freiwillig und kostenlos. Verifizierung einer Adresse belegt allein keine technische Unabhängigkeit. Für den Ausweichversand gelten weiterhin die ausdrückliche Freigabe und alle Bedingungen aus P8.36. Der externe Formularersatz ist von der Postfachweiterleitung nach P8B.57 getrennt.

**Offener Nachweis.** Kenntnis der Aliasziele und Grenzen bei externen Adressen, nachträglich zusammenfallende Ziele und erneute Prüfung ohne Offenlegung fremder Zuordnungen belegen.

---

## P8B.55 · Formularzustellung bei geändertem Empfänger

**BESCHLOSSEN (Konzept)** · [DEC-P8B-55-001](../decisions/REGISTER.md#dec-p8b-55-001) · **PF-P8B-55** · **GEPLANT**

Vor erkennbaren Änderungen einer Empfangsadresse prüft MAGICKS automatisch die betroffenen Kontaktformulare. MIA weist vorab auf die Folgen hin. Bei tatsächlichem Empfängerwechsel den betroffenen Zustellweg bis zur erneuten Verifizierung und ausdrücklichen Freigabe aussetzen.

Zielwechsel eines Alias, Umbenennung, Kündigung, Löschung und Neuvergabe sowie Umwandlung von Postfach zu Alias und umgekehrt einbeziehen. Haupt- und Ersatzweg prüfen. Wenn der tatsächliche Empfänger nachweislich unverändert bleibt, unnötige erneute Bestätigungen vermeiden.

Beispiel für eine Änderung von kontakt@example.org. Bleibt das Postfach bei einer Namensänderung nachweislich bei derselben Person, muss sie die Empfangsberechtigung nicht allein wegen der Schreibweise erneut bestätigen. Wird derselbe Alias dagegen einer anderen Person zugewiesen, darf diese bis zur erneuten Verifizierung und Freigabe über diesen Weg keine Formularanfragen erhalten. Für Änderungen an der veröffentlichten Website gilt [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen).

Keine automatische Weitergabe an einen neuen Empfänger. Für offene Vorgänge gelten die bisherigen Zustell- und Löschfristen ohne Neustart. Bei unklarer Zuordnung keine ungeprüfte Zustellung. Erforderliche Freigaben für Website-Änderungen bleiben bestehen.

**Offener Nachweis.** P9 und P10 prüfen Änderungen vor und während einer Zustellung, alte Freigaben, gesperrte Ersatzwege und Nachweis eines unveränderten Empfängers. Bei externer Verwaltung die Erkennbarkeit abgrenzen.

---

## P8B.56 · Abwesenheitsnotizen über den Mailanbieter

**BESCHLOSSEN (Konzept)** · [DEC-P8B-56-001](../decisions/REGISTER.md#dec-p8b-56-001) · **PF-P8B-56** · **GEPLANT**

Eine automatische Abwesenheitsnotiz ist als kostenlose Funktion je Postfach vorgesehen. Dafür ausschließlich vorhandene Funktionen des Mailanbieters nutzen. Bei geeigneter API erfolgt die Einrichtung über MIA oder die Postfachverwaltung.

Start- und Enddatum, eigenen Text, optionalen KI-Textvorschlag von MIA und optionalen Hinweis auf eine Vertretung anbieten. Vorschau zeigen und vor Aktivierung bestätigen lassen. Die Notiz muss sich deaktivieren lassen und zum gewählten Ende automatisch auslaufen. Der geprüfte Nutzer verwaltet das eigene Postfach auch ohne kostenpflichtigen Portalplatz.

Beispiel für die Vorschau. Die Postfachnutzerin wählt den Zeitraum vom 1. bis 15. August und nennt eine Vertretung im Antworttext. MIA zeigt Zeitraum und Text zur Bestätigung. Für eine zusätzliche Weiterleitung ist ein eigenständiger Auftrag nach [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain) und [P8B.58](#p8b58--berechtigungen-für-postfachweiterleitungen) erforderlich.

Keine automatische Weiterleitung an die Vertretung. Ohne geeignete API nur bei einem unterstützten Anbieterweg eine Anleitung durch MIA vorsehen. Keine eigene Antwortsoftware, keine Fernbedienung lokaler Regeln und keine Zusage ohne Nachweis nach P8B.60.

**Offener Nachweis.** Beim Anbieter die zeitgesteuerte serverseitige Aktivierung und Deaktivierung, Benutzerprüfung, Bedienung ohne Website-Platz, Textvorschau, Rückmeldung und den möglichen Einrichtungsweg ohne verpflichtenden Webmail-Start prüfen.

---

## P8B.57 · Automatische Weiterleitung innerhalb der Unternehmensdomain

**BESCHLOSSEN (Konzept)** · [DEC-P8B-57-001](../decisions/REGISTER.md#dec-p8b-57-001) · **PF-P8B-57** · **GEPLANT**

Automatische Postfachweiterleitungen sind bei geeigneter Anbieterunterstützung kostenlos vorgesehen. Zum Marktstart nur verifizierte Zieladressen innerhalb derselben Unternehmensdomain zulassen.

Zeitlich begrenzte oder dauerhafte Weiterleitung über MIA oder die Postfachverwaltung bei geeigneter API. Vor Aktivierung erneut stark bestätigen. Neue Nachrichten zusätzlich zustellen, Originale im bisherigen Postfach belassen, Schleifen verhindern und befristete Regeln zum Enddatum automatisch deaktivieren. Ohne geeignete API nur durch einen unterstützten Anbieterweg führen.

| Funktion | Wirkung |
| --- | --- |
| Alias nach [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer) | Zusätzliche Empfangsadresse ohne eigenen Eingang oder eigene Anmeldung. |
| Abwesenheitsnotiz nach [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter) | Antwort an die sendende Person. Keine Kopie an die Vertretung. |
| Postfachweiterleitung | Neue Nachrichten bleiben im ursprünglichen Postfach und gehen zusätzlich an ein zulässiges internes Ziel. |
| Ersatzadresse nach [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse) | Gesonderter Ausweichweg für ein Kontaktformular bei bestätigtem Fehlschlag. Keine allgemeine Postfachweiterleitung. |

Ein zulässiger Name allein genügt nicht, wenn das tatsächliche Ziel über Aliasse oder Verkettungen die Schutzregeln umgehen würde. Ob die Bedingungen sicher durchsetzbar sind, ist beim Anbieter nachzuweisen. Das Enddatum einer befristeten Weiterleitung ist unabhängig von der Laufzeit einer Abwesenheitsnotiz.

Keine externen Ziele im MAGICKS-Angebot zum Start. Keine Weiterleitung vorhandener Nachrichten und keine eigene Weiterleitungstechnik. Die Berechtigungen und Zielprüfungen nach P8B.58 und P8B.59 gelten auch für den angeleiteten Anbieterweg. Eine Ersatzadresse für ein Kontaktformular folgt P8B.54.

**Offener Nachweis.** Vor Freigabe die Möglichkeiten für Verifizierung, Domainbegrenzung, Originalerhalt, zeitliche Steuerung, Schleifenschutz, Zielwechsel und Deaktivierung je Anbieter prüfen. Grenzen bei lokalen oder außerhalb von MAGICKS eingerichteten Regeln klar darstellen.

---

## P8B.58 · Berechtigungen für Postfachweiterleitungen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-58-001](../decisions/REGISTER.md#dec-p8b-58-001) · **PF-P8B-58** · **GEPLANT**

Nur der verifizierte Nutzer des eigenen Postfachs darf dessen Weiterleitung einrichten. Vor der Aktivierung ist eine erneute starke Identitätsbestätigung erforderlich.

Bestehende Weiterleitungen in der unterstützten Postfachverwaltung sichtbar machen. Den Postfachnutzer bei Änderungen informieren, ihm jederzeit die Deaktivierung ermöglichen und über MAGICKS vorgenommene Änderungen protokollieren. MIA darf nach der erforderlichen Bestätigung nur über eine geeignete API ausführen.

Ein Hauptbenutzer, der zugleich sein eigenes Postfach verwaltet, handelt für diese Regel als verifizierter Postfachnutzer. Seine Befugnis zur Preisbestätigung nach [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen) lässt sich nicht auf die Weiterleitung eines fremden Postfachs übertragen.

Keine heimliche Einrichtung durch Hauptbenutzer, Master Admin oder KI. Keine Einsicht in Nachrichteninhalte zur Verwaltung der Regel. Der Schutz gilt für die durch MAGICKS verwalteten Funktionen. Lokale Outlook-Regeln kann MAGICKS weder auslesen noch kontrollieren.

**Offener Nachweis.** Mit dem Sicherheitsworkstream Bindung an Person, Postfach und Ziel, Bestätigung, Anzeige, Benachrichtigung, Änderungsprotokoll und jederzeitige Deaktivierung beim Anbieter nachweisen.

---

## P8B.59 · Weiterleitungen bei Änderungen am Zielpostfach

**BESCHLOSSEN (Konzept)** · [DEC-P8B-59-001](../decisions/REGISTER.md#dec-p8b-59-001) · **PF-P8B-59** · **GEPLANT**

Bei erkennbaren Änderungen am Zielpostfach bestehende Weiterleitungen anhand der Adressabhängigkeiten prüfen. Nur bei eindeutig unverändertem Empfänger die Zustellung unverändert fortsetzen. Bei Empfängerwechsel die Weiterleitung aussetzen.

Kündigung, Löschung, Neuvergabe, Änderung eines Aliasziels, Umbenennung und Umwandlung eines Zielpostfachs in einen Alias berücksichtigen. Den Nutzer des ursprünglichen Postfachs über die Aussetzung informieren. Vor erneuter Aktivierung Ziel und Berechtigung prüfen und den Nutzer erneut ausdrücklich und stark bestätigen lassen.

Die Prüfung bezieht sich auf den tatsächlichen Empfänger. Eine geänderte Adresse kann weiterhin dieselbe Person erreichen. Eine unveränderte Adresse kann bereits jemand anderem zugeordnet sein. Die Prüfung deckt nur die im Rahmen der Anbieterfunktion erkennbaren Verbindungen ab.

Originalnachrichten verbleiben im ursprünglichen Postfach. Keine ungeprüfte Weitergabe bei ungeklärtem Ziel. Die Prüfung nach P8B.54 und P8B.55 soweit unterstützt wiederverwenden. Keine eigene Weiterleitungssoftware und keine Überwachung lokaler Outlook-Regeln.

**Offener Nachweis.** Prüfen, wie rechtzeitig der Anbieter Änderungen meldet oder vorab prüfen lässt, wie die Aussetzung greift und wie ein tatsächlich gleich gebliebener Empfänger belegt wird. Bei fehlendem Nachweis die Grenzen nach P8B.60 beachten.

---

## P8B.60 · Unterstützte Funktionen im E-Mail-Gateway

**BESCHLOSSEN (Konzept)** · [DEC-P8B-60-001](../decisions/REGISTER.md#dec-p8b-60-001) · **PF-P8B-60** · **GEPLANT**

Im Master Admin unter Masterdaten → E-Mail-Gateway → Anbieter die Unterstützung je Funktion zentral hinterlegen und anzeigen. Drei Stufen gelten für die Bedienung durch MAGICKS und MIA. Verbindliche Mindestanforderungen bleiben bestehen. Wer sie nicht erfüllt, scheidet für den Marktstart aus.

Vollständig integriert bedeutet direkte Verwaltung über MAGICKS und MIA im erlaubten Umfang. Eingeschränkt unterstützt bedeutet Anleitung durch MIA über einen belegten Anbieterweg. Nicht verfügbar bedeutet, dass die Leistung nicht angeboten wird. Neue nachgewiesene Funktionen lassen sich zentral freischalten. Bei Anbieterwechsel denselben Abgleich nutzen.

| Unterstützungsstufe | Verhalten in Verwaltung und MIA |
| --- | --- |
| Vollständig integriert | Geeignete Schnittstelle vorhanden. Im freigegebenen Umfang nach den jeweiligen Prüfungen und Bestätigungen ausführen und den tatsächlichen Status zeigen. |
| Eingeschränkt unterstützt | Geeigneter Anbieterweg nachgewiesen. MIA erklärt die Schritte. Eine Anleitung ist keine Bestätigung der Ausführung. |
| Nicht verfügbar | Keine Leistung anbieten, keine Aktion auslösen und keine Verfügbarkeit versprechen. |

**Prüfumfang je Anbieter.** Abwesenheitsnotizen, automatische Weiterleitungen, Speichererweiterungen, Passwortänderungen, Postfachexport, Wiederherstellung einzelner Nachrichten, Spamfilter-Einstellungen und automatische Geräteeinrichtung getrennt beurteilen. Die Liste beschreibt den Prüfbedarf. Sie ordnet keinem Anbieter ungeprüft eine Stufe zu.

**Beispiele für die Auswahl.** Die technische Wiederherstellung nach [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails) ist Pflicht, die Rettung einzelner Nachrichten auf Kundenwunsch ist optional. Der enthaltene Grundschutz nach [P8B.24](#p8b24--spam--und-virenschutz-im-grundpreis) bleibt auch ohne individuelle Filtereinstellungen erforderlich. Für den vollständigen Export nach [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs) muss der geeignete Weg belegt sein. Auch ohne automatische Einrichtung müssen beide Gerätezugänge nach [P8B.14](#p8b14--zugriff-über-smartphone-und-computer) unterstützt werden. Die Passwortwege aus [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen) müssen ohne verpflichtendes eigenes Webmail funktionieren.

Die Übersicht gehört in den Bereich „Anbieter“ des bestehenden Gateways nach [P8B.30](#p8b30--e-mail-gateway-im-master-admin). Getrennt feststellen, was der Anbieter grundsätzlich kann, was in MAGICKS freigegeben ist und wozu der einzelne Nutzer berechtigt ist. Eine neue Anbieterfunktion allein ändert weder Preise noch Rechte noch bestehende Verträge.

Für spätere Änderungen des belegten Umfangs gilt [P8B.61](#p8b61--änderungen-am-funktionsumfang-des-mailanbieters).

Die Mindestanforderungen nach [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) gelten vor der Einordnung einzelner Bedienwege. Eine Anleitung ersetzt keine fehlende API für die Postfachverwaltung.

Pflichtumfang und Bedienweg getrennt prüfen. Eine Anleitung hebt keine Sicherheits- oder Leistungsanforderung auf. Ungeprüfte Funktionen nicht als verfügbar zusagen. Konkrete Anbieterzuordnung, Beschaffung und Betriebsfreigabe bleiben offen. Die drei Stufen sind keine Benutzerrollen.

**Offener Nachweis.** Je Kandidat und Funktion Nachweis, mögliche Bedienwege, Rechte, Einschränkungen, erforderliche Freigaben und Änderbarkeit prüfen. P9 und P10 gleichen Anbieterstand, Kundensicht und MIA ab. P13 prüft die Wirtschaftlichkeit.

---

## P8B.61 · Änderungen am Funktionsumfang des Mailanbieters

**BESCHLOSSEN (Konzept)** · [DEC-P8B-61-001](../decisions/REGISTER.md#dec-p8b-61-001) · **PF-P8B-61** · **GEPLANT**

Ändert oder beendet der Anbieter eine Funktion, gleicht MAGICKS den belegten Umfang im E-Mail-Gateway ab. Änderungen und betroffene Verträge, Postfächer und Einstellungen möglichst automatisch ermitteln.

Den Owner im Master Admin und später den Grok-Bot im freigegebenen Umfang informieren. Neue Buchungen oder Aktivierungen im betroffenen Umfang verhindern. Bestehende Regeln auf ihre tatsächliche Funktion prüfen. Betroffene rechtzeitig informieren und über MIA belegte Alternativen erläutern.

| Beobachtung | Reaktion |
| --- | --- |
| Verwaltung kurzzeitig nicht erreichbar | [P8B.28](#p8b28--ausfall-des-mailanbieters) anwenden. Den Status offener Aufträge klären. |
| Der Anbieter stellt die API für eine Funktion ein | Den bisherigen Bedienweg sperren. Einen belegten alternativen Weg nach [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) erst nach Prüfung der Rechte und Schutzregeln zeigen. |
| Der Anbieter stellt die Leistung ein | Betroffene Nutzung prüfen, neue Aktivierungen verhindern und rechtzeitig über Folgen und Möglichkeiten informieren. |

Beispiel für Weiterleitungen. Die Anzeige „nicht mehr einrichtbar“ sagt nichts darüber aus, ob noch Kopien aus einer vorhandenen Regel versendet werden. Vor einer Aussage zum Zustand die betreffende Regel prüfen. Bei Unklarheit nach [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) klären.

Die bestehende Anbieterübersicht genügt. Vorübergehende Störungen nach P8B.28 behandeln. Wegfall einer API und Einstellung der Leistung unterscheiden. Keine eigenmächtige Preis- oder Vertragsänderung. Bei Wegfall einer Pflichtleistung die Eignung erneut prüfen.

**Offener Nachweis.** Anbieterhinweise, erkennbare Bestandsregeln und Änderungen an Bedienwegen nachweisen. Den Umgang mit unbekanntem Status und weggefallenen Pflichtleistungen in P9 und P10 prüfen.

---

## P8B.62 · Einkaufspreise und Mindestmargen für MAGICKS Mail

**BESCHLOSSEN (Konzept)** · [DEC-P8B-62-001](../decisions/REGISTER.md#dec-p8b-62-001) · **PF-P8B-62** · **GEPLANT**

Einkaufspreise im E-Mail-Gateway mit Gültigkeitsdatum führen. Änderungen möglichst automatisch erkennen, andernfalls manuell hinterlegen. Mindestmargen im Master Admin konfigurierbar machen.

Auswirkungen je Postfach, je Speicherstufe und insgesamt zeigen. Bei Unterschreitung den Owner und später den Grok-Bot informieren. Der Bot darf Maßnahmen empfehlen. Jede Änderung der Verkaufspreise erfordert die ausdrückliche Freigabe des Owners im zentralen Pricebook.

**Rechenbeispiel mit fiktiven Einkaufspreisen.** Bei 500 gleich betroffenen Postfächern steigt der Einkauf von 1,50 € auf 1,80 € je Postfach und Monat. Die Steigerung um 20 % ergibt für diesen Bestand 500 × 0,30 € = 150,00 € zusätzliche Monatskosten ab dem Stichtag. Die Rechnung ist keine Anbieterangabe.

Im bestehenden Bereich „Preise & Kosten“ nach [P8B.30](#p8b30--e-mail-gateway-im-master-admin) den Margeneffekt der neuen Konditionen für denselben Bestand prüfen. Selbst wenn der Grok-Bot beispielhaft 0,50 € Aufschlag für Neukunden empfiehlt, ändert sich kein Verkaufspreis ohne Owner-Freigabe. Ein nur für Neukunden geändertes Angebot löst keine Erhöhung bestehender Rechnungen aus.

Keine automatische Weitergabe an Kunden. Vorschau und tatsächliche Kosten trennen. Kosten nur einmal erfassen. Vertragsversionen nach P2.11 wahren. Erst eine Änderung des Kundenpreises löst die zugehörige Kundenkommunikation aus.

**Offener Nachweis.** P13 prüft Einkaufskonditionen, Schwellenwerte und Berechnungsgrundlage der Marge. P10 prüft Datenquelle, Stichtag, fehlende Einkaufspreise und Warnungen. Kein fester Mindestwert beschlossen.

---

## P8B.63 · Ankündigung von Preiserhöhungen für Bestandskunden

**BESCHLOSSEN (Konzept)** · [DEC-P8B-63-001](../decisions/REGISTER.md#dec-p8b-63-001) · **PF-P8B-63** · **GEPLANT**

Für alle MAGICKS-Produkte gilt bei einer geplanten Erhöhung für bestehende Verträge ein Vorlauf von mindestens 60 Tagen. Betroffene per E-Mail und im Kundenportal informieren. 14 Tage vor dem jeweiligen Wirksamkeitsdatum erinnern.

Bisherigen und neuen Preis, Grund, monatliche Mehrkosten sowie den vorgesehenen Termin nennen. Kündigung und gegebenenfalls Zustimmung zugänglich machen. Versand, Nachweis und erforderliche Zustimmung getrennt protokollieren. MIA beantwortet Rückfragen.

**Produktübergreifende Regel.** [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) führt den Prozess zentral für MAGICKS Mail, Website-Tarife, Hosting, Domains und weitere Leistungen. Die folgenden Beschlüsse bis [P8B.69](#p8b69--vertragsänderungen-während-der-ankündigungsfrist) legen die Regeln für Preisänderungen fest. Preise einer ausdrücklich neu bestellten Leistung bleiben davon getrennt.

| Zeitpunkt | Vorgang |
| --- | --- |
| Vor Ankündigung | Betroffene Vertragsversionen und Konditionen prüfen. Die Freigabe des Owners gilt für die ausgewählte Zielgruppe. |
| Mindestens 60 Tage vorher | E-Mail senden und Mitteilung im Portal bereitstellen. Nachweise je Vertrag und Position festhalten. |
| 14 Tage vor Wirksamkeit | An die anstehende Erhöhung und noch offene Entscheidungen erinnern. |
| Vor Berechnung | Termin, wirksame Vertragsversion, Nachweis und erforderliche Zustimmung für die jeweilige Position abgleichen. |

Die Benachrichtigung einer zuständigen Person darf keine fremden Vertragsdaten enthalten. Die Folgen eines Zustellfehlers regelt [P8B.64](#p8b64--nicht-zustellbare-preisankündigungen).

Der Vorlauf ist ein MAGICKS-Standard. Eine Ankündigung allein ändert keinen Vertrag. Bei reinen Neukundenpreisen bleiben bestehende Verträge unberührt. Für eine Erhöhung zusätzlich P8B.64 bis P8B.66 beachten.

**Offener Nachweis.** P12 prüft je Markt und Vertrag Zulässigkeit, längere Fristen, Form, Zugang, Zustimmung und Kündigungsmöglichkeiten. Die Prüfung umfasst auch die Mitteilungstexte. P11–P11C prüfen Termine und Abrechnung. Keine rechtliche Freigabe.

---

## P8B.64 · Nicht zustellbare Preisankündigungen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-64-001](../decisions/REGISTER.md#dec-p8b-64-001) · **PF-P8B-64** · **GEPLANT**

Bei vorübergehendem Fehler die Ankündigung erneut zustellen. Bei dauerhaftem Fehler im Portal deutlich warnen. Die betroffene Erhöhung bis zur nachweisbaren Benachrichtigung zurückstellen. Ab diesem Nachweis die 60 Tage neu zählen.

MIA bittet den zuständigen Kunden um Aktualisierung der Adresse. Dem unabhängigen Notfallkontakt ausschließlich das Erreichbarkeitsproblem melden. Ungelöste Fälle unter „Handlungsbedarf“ vorlegen. Den bisherigen Preis bis zur wirksamen Umstellung beibehalten und Erinnerung sowie Termin neu bestimmen.

**Beispiel für den Neustart der Frist.** Die Ankündigung vom 10. Januar 2027 ist dauerhaft unzustellbar. Die Benachrichtigung gelingt nachweislich erst am 20. Februar. 60 Tage später ist der 21. April. Bei monatlicher Abrechnung zum Ersten wäre der nächste Termin am 1. Mai und die Erinnerung am 17. April. Das Beispiel setzt erfüllte Vertragsvoraussetzungen voraus.

Den alten Termin im Verlauf nachvollziehbar lassen. Der ursprüngliche Versand, der Warnhinweis im Portal und die Mitteilung an den Notfallkontakt belegen für sich allein keine erfolgreiche erneute Benachrichtigung.

Benachrichtigung und Zustimmung getrennt behandeln. Der Notfallkontakt erhält weder Preise noch Vertragsdetails noch Rechte. Für den Meldestatus die bestehende Logik aus P8B.40 nutzen. Die Meldung an den Notfallkontakt startet keine Frist.

**Offener Nachweis.** P12 prüft die anerkannten Nachweise je Kanal einschließlich Portal. P9 und P10 prüfen Rückläufer, ausbleibende Meldungen, verspätete Rückmeldungen und Fälle ohne erreichbaren Notfallkontakt. P11C prüft den neuen Termin.

---

## P8B.65 · Ablehnung einer Preiserhöhung und fehlende Zustimmung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-65-001](../decisions/REGISTER.md#dec-p8b-65-001) · **PF-P8B-65** · **GEPLANT**

Bei ausdrücklicher Ablehnung oder ausbleibender erforderlicher Zustimmung gilt der bisherige Vertrag zunächst weiter. Schweigen nicht als automatische Zustimmung werten.

MIA erklärt den Grund, nennt gegebenenfalls günstigere Alternativen und ermöglicht die gesonderte Kündigung betroffener Zusatzleistungen nach den jeweiligen Bedingungen. Unwirtschaftliche Bestandsverträge im Master Admin kennzeichnen. Der künftige Grok-Bot darf analysieren und Maßnahmen empfehlen.

| Situation | Folge für die betroffene Position |
| --- | --- |
| Ausdrückliche Ablehnung | Bisherigen Vertrag zunächst fortführen, Optionen erläutern und Entscheidung festhalten. |
| Erforderliche Zustimmung fehlt | Auf bisheriger Grundlage abrechnen und offene Entscheidung kenntlich machen. |
| Voraussetzungen erfüllt | Den regulären Termin nach [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung) prüfen. |

Der Owner entscheidet über das Preisangebot und gegebenenfalls gesondert über eine ordentliche Kündigung durch MAGICKS. Die kundenseitige Zustimmung bleibt eine eigenständige Entscheidung. Bei Mail gilt die Zuständigkeit nach [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag).

Eine ordentliche Kündigung durch MAGICKS ist nur nach ausdrücklicher Freigabe des Owners und im Rahmen der jeweiligen Vertragsbedingungen und zulässigen Fristen vorgesehen. Eine Kennzeichnung erteilt keine Kündigungsbefugnis.

**Offener Nachweis.** P11C und P12 klären, wann eine Zustimmung erforderlich ist, welche Änderungs- und Kündigungswege zulässig sind und wie Ablehnung, Fristen und Fortführung dokumentiert werden. P13 prüft die Wirtschaftlichkeit.

---

## P8B.66 · Wirksamkeitsdatum einer Preiserhöhung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-66-001](../decisions/REGISTER.md#dec-p8b-66-001) · **PF-P8B-66** · **GEPLANT**

Eine zulässige Preiserhöhung wird bei allen MAGICKS-Produkten frühestens zum nächsten regulären Abrechnungsbeginn nach Ablauf der Ankündigungsfrist wirksam. Alle erforderlichen Zustimmungen müssen vorliegen.

Den bisherigen Preis bis zum Ende der bezahlten Periode erhalten. Bei Jahreszahlung gilt das bis zum Ende der bezahlten Jahresperiode. Im Portal den zukünftigen Preis und das genaue Wirksamkeitsdatum anzeigen. Bei Verschiebung die Anzeige und die Erinnerung aktualisieren.

**Beispiel für Monatszahlung.** Bei belegter Ankündigung am 10. Januar 2027 ist der 11. März der Tag 60 Tage später. Für den 1. April als ersten geeigneten Abrechnungsbeginn erfolgt die Erinnerung am 18. März. Der März bleibt vollständig beim bisherigen Preis.

**Beispiel für eine bereits bezahlte Jahresperiode.** Ist dieselbe Leistung bis einschließlich 31. Dezember 2027 bezahlt, kommt der höhere Preis frühestens ab 1. Januar 2028 in Betracht. Die Erinnerung für diesen Termin fällt auf den 18. Dezember 2027. Die offenen Fragen zur Jahreszahlung in [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung) bleiben bestehen.

Keine rückwirkende Belastung. Die anteilige Abrechnung einer ausdrücklich bestellten neuen Leistung ab Nutzbarkeit bleibt eigenständig. Ein Termin allein ersetzt weder Benachrichtigung noch erforderliche Zustimmung.

**Offener Nachweis.** P11–P11C und P12 prüfen Stichtagsgrenzen, spätere Zustimmung, längere Vorläufe, Pausen, Jahreszahlung und den Umgang mit verschobenen Terminen. Keine Entscheidung über ein neues Jahreszahlungsangebot.

---

## P8B.67 · Dauerhafte Preissenkungen für Bestandskunden

**BESCHLOSSEN (Konzept)** · [DEC-P8B-67-001](../decisions/REGISTER.md#dec-p8b-67-001) · **PF-P8B-67** · **GEPLANT**

Bei identischem Leistungsumfang erhalten berechtigte Bestandskunden aller MAGICKS-Produkte eine dauerhaft freigegebene reguläre Preissenkung automatisch ab dem nächsten regulären Abrechnungszeitraum. Günstigere Sonderkonditionen bleiben erhalten.

Den wirksamen Kundenpreis mit dem neuen regulären Preis für dieselbe Leistung vergleichen. Den günstigeren Preis bei gleichem Umfang nachvollziehbar in der Vertragsversion abbilden. Betroffene automatisch per E-Mail und im Portal informieren. Keine Wartefrist von 60 Tagen.

Der Owner gibt die dauerhafte reguläre Preissenkung frei. Die Anwendung auf die berechtigten Verträge erfolgt anschließend über den dokumentierten Versionswechsel nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook). Zusatzleistungen, Berechtigungen und günstigere Konditionen erhalten.

| Monatspreis im Beispiel | Neuer regulärer Preis | Ergebnis bei gleichem Umfang |
| --- | --- | --- |
| 4,99 € | 3,99 € dauerhaft | Künftig 3,99 € ab nächster Periode |
| 3,49 € Sonderpreis | 3,99 € dauerhaft | 3,49 € bleiben erhalten |
| 4,99 € | 3,99 € nur als Werbeaktion | 4,99 € bleiben im bestehenden Vertrag |

Die Werte dienen der Gegenprobe. Die beschlossenen Startpreise in [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) bleiben unverändert.

Zeitlich begrenzte Neukundenaktionen und Rabattkampagnen ausnehmen. Keine rückwirkenden Erstattungen bereits bezahlter Zeiträume. Die automatische Anwendung setzt eine freigegebene Preissenkung voraus. Ein gesunkener Einkaufspreis allein genügt nicht.

**Offener Nachweis.** P2.11 und P11–P11C gleichen identische Leistungen, Sonderkonditionen, Märkte, Währungen und Vertragsversionen ab. Die Prüfung bestehender Rabatte darf keinen Preisnachteil erzeugen.

---

## P8B.68 · Gebündelte Preisankündigungen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-68-001](../decisions/REGISTER.md#dec-p8b-68-001) · **PF-P8B-68** · **GEPLANT**

Preisänderungen produktübergreifend je Unternehmen und zuständigem Vertragsverantwortlichen in einer verständlichen Mitteilung bündeln. Nur Leistungen zusammenfassen, für die diese Person zuständig ist.

Leistungen einzeln aufführen, bisherige und neue Gesamtkosten sowie monatliche und jährliche Differenz zeigen. Einzelheiten im Portal zugänglich machen. Unterschiedliche Wirksamkeitsdaten und erforderliche Zustimmungen je Position getrennt führen.

**Beispiel einer gebündelten Mitteilung.** Fünf Postfächer derselben Domain ohne Speicheraufpreise. Nur der Preis weiterer Postfächer sinkt in diesem Beispiel dauerhaft. Alle Beträge netto.

| Position | Bisher pro Monat | Künftig pro Monat |
| --- | ---: | ---: |
| Erstes Postfach | 9,99 € | 9,99 € |
| Vier weitere Postfächer | 4 × 4,99 € = 19,96 € | 4 × 3,99 € = 15,96 € |
| Summe | 29,95 € | 25,95 € |

Die monatliche Ersparnis beträgt 4,00 €. Bei zwölf gleichen Monaten sind das 48,00 €. Die Vertragszuständigkeit aus [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) ist entscheidend. Die gemeinsame Notfalladresse aus [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites) ist kein Verteiler für diese Kostenübersicht.

Bündelung darf keine Frist verzögern, keine Zuständigkeiten vermischen und keine pauschale Zustimmung erzeugen. Bei versetzten Terminen den zeitlichen Verlauf kenntlich machen. Eine auf zwölf Monate bezogene Differenz ist keine zugesagte Jahresrechnung.

**Offener Nachweis.** P9 und P10 prüfen getrennte Sichten, mehrere Unternehmen, Zuständigkeitswechsel und zeitversetzte Änderungen. P11–P11C prüfen die Summen bei unterschiedlichen Perioden, Währungen, Rabatten und Fristen.

---

## P8B.69 · Vertragsänderungen während der Ankündigungsfrist

**BESCHLOSSEN (Konzept)** · [DEC-P8B-69-001](../decisions/REGISTER.md#dec-p8b-69-001) · **PF-P8B-69** · **GEPLANT**

Bei Änderungen während der Ankündigungsfrist die Kostenübersicht produktübergreifend automatisch neu berechnen. Wirksam gekündigte Leistungen ab Vertragsende herausnehmen. Neubuchungen zu den bei der Bestellung ausdrücklich bestätigten Konditionen führen.

Für unveränderte Leistungen die ursprüngliche Frist beibehalten. Wird ein angekündigter Preis nachträglich erhöht, für die betroffenen Positionen neu ankündigen und die Frist neu starten. Den angepassten Verlauf im Portal zeigen. MIA erläutert Unterschiede zur ursprünglichen Mitteilung.

| Änderung innerhalb des Vorlaufs | Auswirkung auf die Übersicht |
| --- | --- |
| Zwei Postfächer gekündigt | Bis zum jeweiligen Ende mitführen. Danach Grundpreis und verbleibende Postfächer nach [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) ausweisen. |
| Speicher hinzugebucht | Bestätigten Mehrpreis mit tatsächlichem Nutzungsbeginn nach [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung) berücksichtigen. |
| Ein angekündigter Preis wird nochmals erhöht | Betroffene Position erneut ankündigen, Frist und Termin neu ermitteln. Die übrigen Termine bleiben erhalten. |

Eine korrigierte Gesamtsumme darf eine bereits erteilte Bestätigung nicht auf weitere kostenpflichtige Leistungen ausdehnen.

Eine geänderte Gesamtsumme durch eine bestätigte Bestellung oder Kündigung erhöht für sich genommen keinen angekündigten Einzelpreis. Die Preiszuordnung beim Wegfall des ersten Postfachs folgt P8B.70. Eine Zustimmung für einen bisherigen Preis deckt keinen höheren Preis automatisch ab.

**Offener Nachweis.** P11–P11C prüfen zeitgleiche Buchungen, Kündigungen, geänderte Preisversionen, verschobene Stichtage und die eindeutige Zuordnung der Nachweise. P12 prüft die erneute Ankündigung.

---

## P8B.70 · Reihenfolge beim Nachrücken zum Grundpreis

**BESCHLOSSEN (Konzept)** · [DEC-P8B-70-001](../decisions/REGISTER.md#dec-p8b-70-001) · **PF-P8B-70** · **GEPLANT**

Endet das bisherige Postfach zum Grundpreis, rückt je Unternehmensdomain automatisch das am längsten durchgehend aktive verbleibende Postfach nach. Bei gleichzeitiger Aktivierung entscheidet die ursprüngliche Bestellreihenfolge.

Erst zum wirksamen Vertragsende umstellen. MIA zeigt vor der Kündigungsbestätigung das nachrückende Postfach und die zukünftigen Gesamtkosten. Speichererweiterungen der verbleibenden Postfächer bleiben jeweils zugeordnet. Die Erweiterungen des gekündigten Postfachs enden mit ihm.

**Beispiel für drei Postfächer derselben Domain.** Alle Werte sind monatliche Nettopreise ohne Aufpreise nach [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail). Das zweite Postfach ist länger aktiv als das dritte.

| Adresse | Vor Ende | Nach Ende |
| --- | ---: | ---: |
| info@example.org | 9,99 € | beendet |
| kontakt@example.org | 4,99 € | 9,99 € |
| buchhaltung@example.org | 4,99 € | 4,99 € |
| Gesamt | 19,97 € | 14,98 € |

Das Nachrücken setzt die bereits vereinbarte Preisstaffel bei geänderter Menge um. Es ändert weder den vereinbarten Grundpreis noch den Preis eines weiteren Postfachs. Eine tatsächliche Änderung dieser Sätze folgt [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook).

Bei mehreren zeitgleichen Abgängen nur die verbleibenden aktiven Postfächer derselben Domain betrachten. Ohne verbleibendes Postfach gibt es keinen Nachfolger. Die Preiszuordnung überträgt weder Rechte noch Nachrichten.

**Offener Nachweis.** P9 und P11–P11C prüfen unterbrechungsfreie Aktivzeiten, gleichzeitige Aktivierungen auch aus parallelen Bestellungen, stabile Bestellreihenfolge, Sperrzeiten, Widerrufe und gleichzeitige Vertragsenden.

---

## P8B.71 · Preiszuordnung bei Widerruf und Reaktivierung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-71-001](../decisions/REGISTER.md#dec-p8b-71-001) · **PF-P8B-71** · **GEPLANT**

Ein rechtzeitiger Widerruf vor dem wirksamen Ende erhält die Preiszuordnung. Bei einer Reaktivierung nach dem Ende innerhalb der Rettungsfrist behält das nachgerückte Postfach den Grundpreis.

Bei bestehendem aktivem Postfach derselben Domain das zurückkehrende als weiteres Postfach führen. Andernfalls gilt der Grundpreis. Vor der Reaktivierung die Kosten ausdrücklich bestätigen lassen und die bisherige Berechtigung prüfen. Erst ab nachgewiesener Nutzbarkeit abrechnen.

**Beispiel für zwei Postfächer derselben Domain.** Monatliche Nettowerte nach [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) ohne Speicheraufpreise. Der Hauptbenutzer reaktiviert das frühere Postfach innerhalb der Rettungsfrist nach regulärer Kündigung.

| Adresse | Vor Ende | Nach Ende | Nach Rückkehr |
| --- | ---: | ---: | ---: |
| info@example.org | 9,99 € | inaktiv | 4,99 € |
| kontakt@example.org | 4,99 € | 9,99 € | 9,99 € |
| Gesamt | 14,98 € | 9,99 € | 14,98 € |

Die Tabelle zeigt Monatswerte. Den anteiligen Beginn bei erneuter Nutzbarkeit getrennt ausweisen. Die Aktivierung ist nach [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden) stark zu bestätigen. Eine neue, leere Belegung derselben Adresse gibt keinen Zugriff auf den früheren Inhalt.

Keine Reaktivierungsgebühr und keine Nachberechnung für die inaktive Zeit. Bei regulärer Kündigung gilt die 30-tägige Rettungsfrist aus P8B.37. Wiedergewinnung nach Domainverlust, Neuvergabe und Alias getrennt behandeln. Keine automatische Rückkehr früherer Zugriffsrechte.

**Offener Nachweis.** P9 und P11–P11C prüfen die zeitliche Grenze zwischen Widerruf und Reaktivierung, aktive Verträge, Preisvorschau, Kostenbestätigung und parallele Wiederfreigaben. P12 prüft die Berechtigungen.

---

## P8B.72 · Mehrere Postfächer gemeinsam kündigen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-72-001](../decisions/REGISTER.md#dec-p8b-72-001) · **PF-P8B-72** · **GEPLANT**

Der Hauptbenutzer kann mehrere Postfächer auswählen und die geprüfte Auswahl mit einer gemeinsamen starken Identitätsbestätigung kündigen. MIA kann die Auswahl und die Vorschau vorbereiten.

Vorab alle bekannten Abhängigkeiten prüfen, insbesondere Aliasse, Weiterleitungen und Kontaktformulare. Je Postfach Kündigungstermin und Folgen sowie insgesamt die künftigen Kosten zeigen. Jede Kündigung bleibt bis zu ihrem Wirksamwerden separat widerrufbar. Die 30-tägige Rettungsfrist beginnt je Postfach mit dessen bezahltem Ende.

Vor der Bestätigung die Prüfungen nach [P8B.9](#p8b9--ein-postfach-vollständig-kündigen) für die gesamte Auswahl durchführen. Wenn etwa ein Alias auf ein ebenfalls gekündigtes Ziel verweist, ist die Zustellung damit nicht gesichert. Erforderliche Ersatzwege nach [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger) und bestehende Weiterleitungen nach [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) gesondert behandeln. Die Erinnerungen vor Ende und vor Löschung sowie der Schutz laufender Rettungsaufträge nach [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) bleiben je Position bestehen.

**Rechenbeispiel ohne Zusatzspeicher.** Zehn Postfächer derselben Domain kosten 9,99 € + 9 × 4,99 € = 54,90 € netto monatlich. Nach sechs wirksamen Kündigungen kosten vier Postfächer 9,99 € + 3 × 4,99 € = 24,96 €. Die Differenz beträgt 29,94 € pro Monat und 359,28 € bei zwölf gleichen Monaten.

Die gemeinsame Bestätigung gilt nur für die geprüfte Auswahl. Gesonderte Freigaben für Ersatzempfänger, Weiterleitungen oder Website-Änderungen bleiben erforderlich. Fehlgeschlagene Positionen einzeln anzeigen. Keine ungeprüfte Übertragung von Daten oder Rechten.

**Offener Nachweis.** P9, P10 und P12 prüfen Abhängigkeiten innerhalb der Auswahl, geänderte Ziele, einzelne Widerrufe, Fristen, rechtzeitig beantragte Exporte und Teilerfolge. P11–P11C prüfen den Grundpreis nach jedem wirksamen Abgang.

---

## P8B.73 · Speicher mehrerer Postfächer gemeinsam erweitern

**BESCHLOSSEN (Konzept)** · [DEC-P8B-73-001](../decisions/REGISTER.md#dec-p8b-73-001) · **PF-P8B-73** · **GEPLANT**

Für mehrere ausgewählte Postfächer jeweils eine eigene Gesamtgröße festlegen. MIA prüft auf Wunsch die Belegung und empfiehlt je Postfach die günstigste passende Erweiterung. Der Hauptbenutzer bestätigt die ausgewiesenen Mehrkosten gemeinsam.

Vorhandene Aufpreise einrechnen. Bisherige und gewünschte Größe, Preisunterschied je Position und gesamte Mehrkosten zeigen. Erweiterungen einzeln freischalten und erst ab nachgewiesener Nutzbarkeit anteilig abrechnen. Fehlschläge separat behandeln.

**Beispiel für eine angeforderte Empfehlung.** Drei Postfächer mit je 25 GB. Die Belegung dient hier nur als Beispiel, sie löst keine Bestellung aus.

| Postfach | Belegung | Vorschlag | Monatlicher Mehrpreis netto |
| --- | ---: | --- | ---: |
| info@example.org | 96 % | 50 GB gesamt | 2,99 € |
| vertrieb@example.org | 98 % | 50 GB gesamt | 2,99 € |
| buchhaltung@example.org | 42 % | 25 GB beibehalten | 0,00 € |
| Summe | | | 5,98 € |

Bei unterschiedlichen Zeitpunkten der Freischaltung den Mehrpreis für jedes geänderte Postfach einzeln ab Nutzbarkeit berechnen. Die Vorschau zeigt daneben die Gesamtwirkung nach vollständiger Freischaltung.

Keine automatische Buchung auf Empfehlung. Die eigene Speicheranfrage eines Mitarbeiters nach P8B.50 verleiht keine Freigaberechte für die Gruppe. Bestehende Kontingente bei Fehlschlag erhalten. Keine Belastung für eine fehlgeschlagene Erweiterung.

**Offener Nachweis.** P9 und P11–P11C gleichen bereits gebuchte Stufen, geänderte Belegung, Teilerfolg, zeitanteilige Beträge, Rundung und parallele Anfragen ab. P10 prüft die verständliche Vorschau.

---

## P8B.74 · Speicher mehrerer Postfächer gemeinsam verkleinern

**BESCHLOSSEN (Konzept)** · [DEC-P8B-74-001](../decisions/REGISTER.md#dec-p8b-74-001) · **PF-P8B-74** · **GEPLANT**

Der Hauptbenutzer kann Erweiterungen mehrerer Postfächer in einer gemeinsamen Auswahl verkleinern oder kündigen. Jedes Postfach bleibt aktiv. Für jede Position gilt ihr eigenes bezahltes Periodenende.

Belegung vor der Bestätigung und je Position vor dem Wechsel prüfen. MIA zeigt auf Kundenwunsch mögliche Verkleinerungen und Einsparungen. Eine gemeinsame Bestätigung des Hauptbenutzers einholen. Bei Überschreitung die bestehenden Regeln aus P8B.4 anwenden.

Bei einer Reduzierung von 100 auf 50 GB entfällt nach den Startpreisen ein monatlicher Nettoanteil von 5,00 €. Beim Wegfall der Erweiterung von 50 auf 25 GB entfallen 2,99 €. Das Postfach selbst bleibt kostenpflichtig.

Sieben Tage und einen Tag vor dem jeweiligen Wechsel erinnern. Belegung, gewünschte Stufe, wirksamen Preis und tatsächlich verfügbaren Speicher getrennt zeigen. Bei einer offenen Überschreitung die anderen zulässigen Positionen weiterbearbeiten. Eine Reduzierung der Erweiterung löst keine Rettungsfrist für ein gekündigtes Postfach aus.

Keine regelmäßigen unaufgeforderten Kündigungsempfehlungen. Keine automatische Löschung von E-Mails. Bei Überschreitung einmalig 30 Tage kostenlose Kulanz ab geplantem Wechsel, sofern technisch möglich. Bei anhaltender Überschreitung persönlich klären. Keine ungefragte Weiterberechnung des gekündigten Aufpreises. Reguläre Speicherwarnungen bleiben erhalten.

**Offener Nachweis.** Anbieterfähigkeit zur Kulanz und Verfahren bei fehlender Unterstützung offen prüfen. P9 und P11–P11C prüfen unterschiedliche Periodenenden, erneute Belegungsprüfung und Abweichungen zwischen technischer Größe und wirksamem Preis.

---

## P8B.75 · Gemeinsamer Ablauf für Sammelvorgänge

**BESCHLOSSEN (Konzept)** · [DEC-P8B-75-001](../decisions/REGISTER.md#dec-p8b-75-001) · **PF-P8B-75** · **GEPLANT**

Bestellung, Kündigung, Speichererweiterung und Speicherverkleinerung nutzen dieselbe Auswahl, Vorschau, Bestätigung und Fortschrittsanzeige. Ein Sammelvorgang enthält einzeln nachvollziehbare Positionen.

Kosten und Termine vor der Bestätigung zeigen. Bearbeitungsstand je Postfach im Kundenportal führen. Vorübergehend fehlgeschlagene Positionen erst nach Prüfung des Anbieterstands automatisch erneut versuchen. Doppelte Buchungen und Belastungen verhindern. Ungelöste Fälle automatisch an den bestehenden Support übergeben und den Abschluss zusammengefasst melden.

| Vorgang | Gemeinsame Entscheidung | Einzelner Nachweis |
| --- | --- | --- |
| Bestellung nach [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung) | Gesamtkosten und mögliche Teilerfolge bestätigen | Nutzbarkeit nach [P8B.16](#p8b16--abrechnungsbeginn-je-postfach) |
| Kündigung nach [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen) | Geprüfte Auswahl stark bestätigen | Termin, Widerruf, tatsächliches Ende und Rettungsfrist |
| Erweiterung nach [P8B.73](#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern) | Mehrkosten bestätigen | Tatsächliche Größe, Wirksamkeit und anteiliger Mehrpreis |
| Verkleinerung nach [P8B.74](#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern) | Änderungen und Termine bestätigen | Belegung, wirksamer Preis und gegebenenfalls Kulanz |

**Beispiel für die Fortschrittsanzeige.** Acht von zehn Postfächern sind bereit. Zwei sind noch in Einrichtung. Der Kunde kann die acht nutzen. Bei einer Domain ohne Speicheraufpreise entsprechen sie 9,99 € + 7 × 4,99 € = 44,92 € netto je vollem Monat. Nach vollständiger Bereitstellung beträgt der entsprechende Monatswert 54,90 €. Die tatsächliche Rechnung berücksichtigt die jeweiligen Aktivierungszeitpunkte.

Bei ausstehender Antwort zuerst den Ist-Zustand feststellen. Hat der Anbieter die Änderung bereits ausgeführt, den Status nachführen. Nur einen noch nötigen und weiterhin freigegebenen Schritt wiederholen. Offene Fehler nach [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) mit den nötigen technischen Angaben weitergeben. MIA erklärt Fortschritt und nächste Schritte. Die Abschlussmeldung unterscheidet erfolgreiche, ausgebliebene und gegebenenfalls weiter zu klärende Ergebnisse.

Je Vorgangsart gelten die bisherigen Befugnisse und Bestätigungen. Unbekannten Status zunächst klären. Erfolgreiche, widerrufene oder stornierte Positionen nicht erneut ausführen. Ein offener Vorgang ist kein vollständiger Erfolg. Individuelle Fristen und kritische Warnungen bleiben bestehen.

**Offener Nachweis.** P9 und P10 prüfen Statusabgleich, Wiederaufnahme, Teilfehler, geänderte Berechtigung, Stornierung während der Bearbeitung, Support und Abschlussmeldung. P11–P11C prüfen die einmalige Abrechnung je wirksamer Position.

---

## P8B.76 · Verbindlicher Anforderungskatalog für den Postfachanbieter

**BESCHLOSSEN (Konzept)** · [DEC-P8B-76-001](../decisions/REGISTER.md#dec-p8b-76-001) · **PF-P8B-76** · **GEPLANT**

Vor der technischen Umsetzung jeden Kandidaten anhand derselben Pflichtanforderungen und Wünsche prüfen. Fehlt eine Pflichtanforderung, scheidet der Kandidat aus. Ein offener Nachweis reicht für eine Freigabe nicht aus.

Für den Marktstart genau einen externen Postfachdienst vorsehen. Zuerst Openprovider prüfen, danach bei Bedarf Qboxmail. OVHcloud dient dem Preisvergleich. Die Ergebnisse im vorhandenen E-Mail-Gateway festhalten. Endgültige Auswahl und Beschaffung erfordern die ausdrückliche Freigabe des Owners.

**Pflichtkatalog.** Für jeden Kandidaten festhalten, was belegt, offen oder nicht erfüllt ist. Die folgende Tabelle benennt die Anforderungen. Sie enthält noch keine Bewertung eines Anbieters.

| Pflicht | Erwarteter Nachweis |
| --- | --- |
| 1. Wiederverkauf | Vertrag gestattet das Angebot unter der Marke MAGICKS und die vorgesehene Vertragsabwicklung nach [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail). |
| 2. Verwaltungs-API | Die Postfachverwaltung lässt sich automatisieren. Aufträge, Teilerfolg und tatsächlicher Status sind nach [P8B.16](#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung) überprüfbar. |
| 3. Domains | Eigene und extern verwaltete Domains lassen sich sicher einbinden. Bestehende Maildienste bleiben gemäß [P8B.12](#p8b12--bestehende-maildienste-beim-websitewechsel-schützen) geschützt. |
| 4. Speicher | 25, 50 und 100 GB als jeweilige Gesamtgröße gemäß [P8B.2](#p8b2--speicherstufen-je-postfach). Die Möglichkeiten zum Wechsel der Stufe sind belegt. |
| 5. Aliasse | Zusätzliche Empfangsadressen ohne Aufpreis für Kunden nach [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer). Grenzen und Einkaufskosten offenlegen. |
| 6. Gerätezugriff | Empfang und Versand über vorhandene Apps am Smartphone sowie Programme am Computer nach [P8B.14](#p8b14--zugriff-über-smartphone-und-computer). |
| 7. Passwortverwaltung | Geschützte Übergabe, Änderung und Rücksetzung gemäß [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs) und [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen) ohne eigenes Webmail oder Offenlegung an MIA. |
| 8. Grundschutz | Schutz vor Spam, Phishing, Viren und schädlichen Anhängen nach [P8B.24](#p8b24--spam--und-virenschutz-im-grundpreis). |
| 9. Datensicherung | Technische Sicherung und Wiederherstellung durch den Anbieter bei Ausfall und Datenverlust nach [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails). |
| 10. Export | Vollständiger geschützter Export einschließlich Ordnerstruktur und Anhängen für Berechtigte nach [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs). |
| 11. Rettungsfrist | 30 Tage ab bestätigtem Domainverlust gemäß [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust) oder ab dem bezahlten Ende eines regulär gekündigten Postfachs gemäß [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung). Laufende Rettungsaufträge nach [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) schützen. |
| 12. Datenschutz und Vertrag | Vertragsbedingungen, Ausstieg, Datenzugriff, Verarbeitungsorte und Datenschutz nachvollziehbar belegen und in P12 prüfen. |
| 13. Wirtschaftlichkeit | Tragfähige Einkaufspreise und Margen je Speicherstufe mit Kosten für Betrieb und Support nach [P8B.30](#p8b30--e-mail-gateway-im-master-admin) und [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) in P13 prüfen. |

**Wünschenswert.** Die folgenden sechs Merkmale getrennt bewerten. Ein fehlender Komfortweg hebt keine fachliche Pflicht auf.

| Wunsch | Abgrenzung |
| --- | --- |
| Unbegrenzte Aliasse | Kostenlose Aliasse sind Pflicht. Die Anzahl ist anbieterabhängig. |
| Versand unter Aliasadressen | Der Empfang unter einem Alias belegt keine Sendeberechtigung. |
| Automatische Geräteeinrichtung | Die manuelle Einrichtung muss auf beiden Gerätearten möglich bleiben. |
| Abwesenheitsnotizen und Weiterleitungen per API | Ohne geeignete API nur belegte Anbieterwege gemäß [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) unterstützen. Rechte und Zielschutz bleiben erforderlich. |
| Wiederherstellung einzelner Nachrichten | Kundenwunsch zur Einzelrettung getrennt vom erforderlichen technischen Wiederanlauf prüfen. |
| Detaillierte Störungs- und Zustellmeldungen | Zusätzliche Diagnoseinformationen sind hilfreich. Die notwendigen Nachweise für die freigegebenen Abläufe bleiben erforderlich. |

**Entscheidungsbeispiel.** Fehlt nur der automatische Einrichtungsassistent, kann MIA durch eine geprüfte Anleitung führen. Fehlt der vollständige Export, scheidet der Kandidat aus. Fehlen belastbare Angaben zum Export, bleibt die Auswahl bis zur Klärung offen.

Eine API für die automatisierte Postfachverwaltung ist Pflicht. Die Unterstützung einzelner Zusatzfunktionen über diese API ist gesondert zu prüfen. Die drei Bedienwege aus P8B.60 bleiben bestehen. Die Rangfolge ist keine Eignungszusage.

**Offener Nachweis.** Vertragsbedingungen, Wiederverkauf, Kosten, Datenschutz, tatsächliche Schnittstellen und sämtliche Pflichtleistungen je Kandidat belegen. P9 prüft die technische Eignung, P12 Vertrag und Datenschutz und P13 die Wirtschaftlichkeit.

---

## P8B.77 · Notfallplan für den internen Anbieterwechsel

**BESCHLOSSEN (Konzept)** · [DEC-P8B-77-001](../decisions/REGISTER.md#dec-p8b-77-001) · **PF-P8B-77** · **GEPLANT**

Bei drohendem oder dauerhaftem Ausfall des Postfachdienstes einen dokumentierten Wechselplan nutzen. Einen geeigneten Ersatzanbieter vorab identifizieren und dokumentieren. Zum Start bleibt nur ein Dienst aktiv. Keine kostenpflichtige parallele Infrastruktur vorhalten.

Das E-Mail-Gateway anbieterunabhängig planen. Sichere Exporte bei erkennbarem Risiko frühzeitig vorbereiten. Betroffene rechtzeitig informieren. Nur nach ausdrücklicher Owner-Freigabe wechseln. Postfächer, Aliasse und DNS-Konfigurationen im technisch und vertraglich möglichen Umfang übernehmen. Anschließend Versand, Empfang und Datenvollständigkeit prüfen.

| Situation | Vorgehen |
| --- | --- |
| Reguläre Vorbereitung | Den Ersatzkandidaten nach [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) prüfen und dokumentieren. Vertragsausstieg, Datenformate, Zugriffsfristen und Ansprechpartner festhalten. Keine parallele kostenpflichtige Bereitstellung. |
| Vorübergehende Störung | API, Versand und Empfang gemäß [P8B.28](#p8b28--ausfall-des-mailanbieters) getrennt prüfen. Offene Schritte abgleichen und Doppelaktionen verhindern. |
| Absehbare Einstellung, Insolvenzrisiko oder anhaltend unzuverlässiger Betrieb | Owner informieren. Folgen, Alternativen und Zugriff auf die Daten klären. Berechtigte Exporte vorbereiten. Betroffene Kunden rechtzeitig über den erwarteten Ablauf und Einschränkungen informieren. |
| Plötzlicher Ausfall ohne Zugriff | Ausfall und erreichbare Datenquellen dokumentieren. Über den unabhängigen Meldeweg informieren. Fehlende Daten und ungeklärte Vollständigkeit offen ausweisen. |
| Freigegebene Umstellung | Nur im autorisierten Umfang Postfächer, erreichbare Daten, Aliasse und DNS-Zuordnungen übernehmen. Die Originalkonfiguration und Möglichkeiten zur Rücknahme berücksichtigen. |
| Nachkontrolle | Je betroffener Domain Versand und Empfang prüfen. Postfächer, Aliasse und Daten gegen den verfügbaren Bestand abgleichen. Abweichungen offen halten und Kunden über Ergebnis und verbleibende Lücken informieren. |

Ein erfolgreicher Test neuer Nachrichten belegt keine vollständige Übernahme alter Nachrichten. Falls die Quelle nicht zugänglich ist, bleibt die Vollständigkeit ungeklärt. Der Plan begründet keine dauerhafte Mailkopie auf dem MAGICKS-VPS oder im Objektspeicher. Die Freigabe des Owners für den internen Wechsel ersetzt keine erforderliche Berechtigung an Kundendaten oder DNS-Einträgen. Der Schutz nach [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs) und [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) bleibt bestehen.

Der interne Wechsel betrifft bereits betreute MAGICKS-Mail-Bestände. P8B.13 schließt den Umzugsservice für fremde Kundenpostfächer zum Marktstart weiterhin aus. Der Grok-Bot darf Risiken analysieren, Alternativen bewerten und den Wechsel vorbereiten. Ohne Datenzugriff ist keine vollständige Wiederherstellung garantiert.

**Offener Nachweis.** Vor Anbieterwahl Ausstiegsrechte, Datenverfügbarkeit und Export prüfen. P9 und P12 klären berechtigte Übertragung, Zugriffsgrenzen, Abgleich und Löschung temporärer Daten. P13 prüft die Kosten. Anbieter, Wechsel und Betrieb bleiben unfreigegeben.

---

## P8B.78 · Absender und Zustellung für Systemmails und Kontaktformulare

**BESCHLOSSEN (Konzept)** · [DEC-P8B-78-001](../decisions/REGISTER.md#dec-p8b-78-001) · **PF-P8B-78** · **GEPLANT**

Für Systemmails der Plattform und für Kontaktformulare getrennte Versandwege vorsehen. Resend ist für beide der bevorzugte Versanddienst, vorbehaltlich der technischen und wirtschaftlichen Prüfung. Kundenpostfächer von MAGICKS Mail laufen über den separat auszuwählenden Postfachanbieter.

Für die vorgesehenen Versanddomains SPF, DKIM und DMARC einplanen. Erreichbare Antwortadressen über Reply-To verwenden. Zustellstatus und Fehlermeldungen zentral überwachen. Vorübergehende Fehler kontrolliert wiederholen und Doppelversand vermeiden. Versandkosten und Zustellquoten im Master Admin zeigen. Den künftigen Grok-Bot über auffällige Zustellprobleme informieren.

**Geplante Absender.** Die Adressen legen die Aufteilung fest. Einrichtung, Verifizierung und Erreichbarkeit sind noch nachzuweisen.

| Zweck | Geplanter Absender | Versandweg |
| --- | --- | --- |
| Registrierung und Anmeldung | `account@system.magicks.de` | Plattform |
| Rechnungen und Zahlungen | `billing@system.magicks.de` | Plattform |
| Auftragsbestätigungen | `orders@system.magicks.de` | Plattform |
| Sicherheitswarnungen | `security@system.magicks.de` | Plattform |
| Allgemeine Benachrichtigungen | `info@system.magicks.de` | Plattform |
| Kontaktformulare auf Kundenwebsites | `kontakt@forms.magicks.de` | Formulare, zentraler Standard |

**Antworten.** Für Systemmeldungen pro Zweck eine passende, erreichbare Antwortadresse vorsehen. Bei einer weitergeleiteten Formularanfrage nennt der Anzeigename das Unternehmen. Dessen Antwort geht über Reply-To an die angegebene Besucheradresse. Bei einer optionalen Eingangsbestätigung geht die Antwort des Besuchers an das Unternehmen. Die Besucheradresse dient nicht als ungeprüfter Absender. Eine eigene Kundendomain bleibt nach Verifizierung gemäß [P8.40](P8-Hosting-und-Domains.md#p840--versanddomain-und-antwortadressen) optional, unabhängig vom Kauf eines Postfachs.

**Zustellung und Kosten.** Ein gemeinsamer Versanddienst darf beide Wege bedienen. Absenderkonfiguration, Berechtigungen, Zustellereignisse und Auswertung je Weg und betroffener Website getrennt halten. Für die Plattform den bestehenden Wiederanlauf nach [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) verwenden. Vor einem weiteren Versuch den tatsächlichen Status prüfen. Der erneute Versand einer Rechnung erzeugt weder eine zweite Rechnung noch eine weitere Belastung. Dauerhafte Rückläufer dem richtigen Vorgang zuordnen. Für Formulare gelten weiter die Übergabe-, Frist- und Löschregeln aus [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.123](P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen). Nach Textlöschung kein Neuversand.

Im Master Admin je Weg Zustellquoten, Fehler und Versandkosten nachvollziehbar ausweisen. Übergabe an den Dienst und nachgewiesene Zustellung unterscheiden. Gemeinsame Kosten nur einmal berücksichtigen. Dem Grok-Bot nur freigegebene Betriebsdaten übermitteln. Für den Ausfall des gesamten VPS bleibt [P8.52](P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall) gesondert zu prüfen. Aus den zwei logischen Versandwegen folgt keine Zusage gegenseitiger technischer Ausfallsicherheit.

P8.40 bleibt für Anzeigename, Antwortweg und die optionale verifizierte Kundendomain maßgeblich. Dieser Beschluss konkretisiert die bisherige P9-Vormerkung. Die Notfallkommunikation bei VPS-Ausfall nach P8.52 benötigt einen eigenen Nachweis. Keine DNS-Änderung, Buchung oder Testmail durch diesen Beschluss.

**Offener Nachweis.** P9 und P10 prüfen getrennte Konfiguration, Zustellmeldungen, Verifizierung, Wiederanlauf und Auswertung. P11 und P11B prüfen Wiederholungen ohne erneute Abrechnung. P12 und P13 prüfen Datenschutz, Bedingungen, Zustellgrenzen und Kosten für beide Wege.

---

## P8B.79 · Voraussetzungen für die Betriebsfreigabe von MAGICKS Mail

**BESCHLOSSEN (Konzept)** · [DEC-P8B-79-001](../decisions/REGISTER.md#dec-p8b-79-001) · **PF-P8B-79** · **GEPLANT**

Vor dem Verkauf von MAGICKS Mail im Master Admin die zwölf Pflichtbereiche mit aktuellem Prüfstatus führen. Sinnvolle Qualitätsprüfungen automatisieren. Fehlt ein Pflichtnachweis, bleibt der Verkauf gesperrt. Ausschließlich der Owner erteilt die endgültige Produktionsfreigabe.

Nachweise je Bereich auswerten. Optionale Funktionen können später nach gesonderter Prüfung freigeschaltet werden. Der künftige Grok-Bot darf den Stand auswerten und eine Freigabe empfehlen. Eine vollständige Checkliste ersetzt keine Owner-Entscheidung.

**Checkliste im Master Admin.** Der Status jedes Bereichs muss die tatsächlich vorliegenden Nachweise abbilden. Die Tabelle zeigt den Planungsstand. Die einzelnen Prüffälle bleiben im Fachkapitel als GEPLANT geführt.

| Pflichtbereich | Was vor Freigabe nachzuweisen ist | Stand |
| --- | --- | --- |
| 1. Anbieter | Alle Pflichtanforderungen nach [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) erfüllt, Wechselplan nach [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel) dokumentiert. | Offen |
| 2. Wirtschaftlichkeit | Einkaufspreise, Supportaufwand, Speicherstufen und Mindestmargen nach [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) geprüft. | Offen |
| 3. Postfächer | Erstellung, Änderung und Kündigung einschließlich Schutz vor Mehrfachausführung getestet. | Offen |
| 4. Zustellung | Versand und Empfang für die vorgesehenen Kundenpostfächer unabhängig voneinander getestet. | Offen |
| 5. Sicherheit | Identitätsprüfung, Zugriffsschutz, zuverlässige Kontowiederherstellung und Mandantentrennung geprüft. | Offen |
| 6. Domains | DNS-Konfiguration, Bestandsdienste, Fehlerbehandlung und zulässige Rücknahme geprüft. | Offen |
| 7. Datensicherung | Technische Wiederherstellung und vollständiger berechtigter Export belegt. | Offen |
| 8. Abrechnung | Einzel- und Sammelbuchungen einschließlich Teilerfolg, Zeitanteilen und einmaliger Grundpreiszuordnung fehlerfrei getestet. | Offen |
| 9. Recht | Datenschutz, Auftragsverarbeitung, Verträge und Kundeninformationen für die vorgesehenen Märkte geprüft. | Offen |
| 10. Monitoring | Störungen erkennen, unabhängig alarmieren und erst nach bestätigter Erholung entwarnen. | Offen |
| 11. MIA | Beratung, Diagnose im erlaubten Umfang und Supportübergabe ohne private Inhalte geprüft. | Offen |
| 12. Systemmails | Absender, Antwortwege, Rückläufer und Zustellung der getrennten Versandwege aus [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) getestet. | Offen |

**Zwei getrennte Startentscheidungen.** Funktionieren Systemmails und Kontaktformulare unabhängig von verkauften Kundenpostfächern und sind die übrigen Voraussetzungen der Website erfüllt, kann der Owner den Website-Start gesondert freigeben. Solange eine Mailpflicht offen ist, bleibt die Buchung des Zusatzprodukts geschlossen. Auch nach erfolgreicher Prüfung aller zwölf Bereiche muss der Owner MAGICKS Mail ausdrücklich freigeben. Die spätere Einzelvermarktung nach [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung) bleibt eine eigene Entscheidung.

Die Erstbuchung aus P8B.11 gilt erst nach gesonderter Mailfreigabe. Die Website behält ihre eigenen Voraussetzungen. Eine betriebsbereite Website gibt weder MAGICKS Mail noch die spätere Einzelvermarktung an reine Mail-Neukunden frei.

**Offener Nachweis.** P9 bis P13 liefern später die technischen, betrieblichen, kaufmännischen und rechtlichen Nachweise. Für keinen der zwölf Bereiche wird mit diesem Dokument ein erfolgreicher Produktivtest oder eine Freigabe behauptet.

---

## P8B.80 · Fachlicher Abschluss und Übergabe der offenen Nachweise

**BESCHLOSSEN (Konzept)** · [DEC-P8B-80-001](../decisions/REGISTER.md#dec-p8b-80-001) · **PF-P8B-80** · **GEPLANT**

Die Konzeptplanung von MAGICKS Mail ist mit P8B.1 bis P8B.80 fachlich abgeschlossen. Alle 80 Beschlüsse sind einem Registereintrag und einem geplanten Prüffall zugeordnet. Die Nachweise für Umsetzung, Beschaffung und Betrieb bleiben offen.

Anbieteranforderungen, internen Notfallwechsel, getrennte Versandwege und die eigenständige Mailfreigabe mit dem Bestand abgleichen. Bisherige Nachweise erhalten und um die Abschlussgruppe ergänzen. Die Folgearbeiten für P9, P10, P11 bis P11C, P12 und P13 im Masterplan zuordnen.

**Abschlussabgleich.** Jede Nummer gehört zu genau einer der folgenden Gruppen. Die Zuordnungstabelle darunter verbindet jeden Einzelpunkt mit Register, Prüffall, Verweisen und Gegenprobe.

| Bereich | Umfang | Punkte |
| --- | --- | ---: |
| [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail) bis [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs) | Anbieter, Speicher, Aliasse, Vertriebsgrenzen, Geräte und Einrichtung | 15 |
| [P8B.16](#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.30](#p8b30--e-mail-gateway-im-master-admin) | Freischaltung, Abrechnung, Adressen, Kontoschutz, Betrieb und Gateway | 15 |
| [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) bis [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen) | Zuständigkeiten, Rettungsfristen, Export, Notfallkontakt, DNS und Diagnose | 15 |
| [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben) bis [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) | Support, volle Postfächer, Formulare, Abwesenheit und Weiterleitungen | 15 |
| [P8B.61](#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) bis [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) | Funktionsänderungen, Preisregeln, Grundpreis und Sammelvorgänge | 15 |
| [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) bis P8B.80 | Anforderungen, Notfallwechsel, Versandwege, Betriebsfreigabe und Abschluss | 5 |

**Ergebnis.** Die 75 bisherigen Einzelbeschlüsse bleiben erhalten. [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) konkretisiert die Mindestleistung gegenüber den optionalen Bedienwegen aus [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway). Der interne Notfallwechsel aus [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel) erweitert das Kundenangebot aus [P8B.13](#p8b13--marktstart-ohne-mailumzug) nicht. [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) ergänzt die Versandplanung zu [P8.40](P8-Hosting-und-Domains.md#p840--versanddomain-und-antwortadressen). [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) trennt die Verkaufsfreigabe von der fachlichen Planung und dem Website-Start.

Die 40 bestehenden Nachweisgruppen und die fünf Ergänzungen stehen in [OQ](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail). Die Anbieterauswahl, konkrete Vertrags- und Rechtsprüfung, Wirtschaftlichkeit, technischen Nachweise und sämtliche Betriebsfreigaben bleiben offen. Die Zuständigkeiten sind im [Masterplan](../MASTERPLAN.md) festgehalten.

P8 bleibt mit 124 Punkten fachlich abgeschlossen. Zusammen umfassen P8 und P8B 204 Konzeptpunkte. Alle Produktprüffälle bleiben geplant. Keine Anbieterfestlegung, Beschaffung, Umsetzung, kostenpflichtigen Tests, Infrastrukturänderung, Verkaufs- oder Betriebsfreigabe. P9 startet nicht automatisch.

**Offener Nachweis.** Die im Masterplan zugeordneten Folgeschritte, die offenen Nachweise und die zwölf Pflichtbereiche aus P8B.79 bleiben Gegenstand späterer freigegebener Arbeiten. Der Dokumentations-PR geht zunächst zur Owner-Prüfung.

---

## Zuordnung Register und geplante Prüffälle

Alle Beispiele beschreiben das erwartete Verhalten. Es wurden keine Kunden- oder Anbietervorgänge ausgeführt.

| Abschnitt | Register | Prüffall | Status | Bezug | Situation und erwartetes Verhalten |
| --- | --- | --- | --- | --- | --- |
| P8B.1 | [DEC-P8B-1-001](../decisions/REGISTER.md#dec-p8b-1-001) | **PF-P8B-01** | **GEPLANT** | [P8.5](P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) | Eine bei INWX verwaltete Domain ohne Maildienst soll ein Postfach erhalten. Die Prüfung umfasst den externen Registrar. Eine Bestellbestätigung allein gilt noch nicht als aktive Mailbox. Eine Störung löst keinen Wechsel zu Qboxmail aus. |
| P8B.2 | [DEC-P8B-2-001](../decisions/REGISTER.md#dec-p8b-2-001) | **PF-P8B-02** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.88](P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete) | Drei Postfächer einer Domain mit 25, 50 und 100 GB ergeben 9,99 € + 7,98 € + 12,98 € = 30,95 € netto monatlich. Ein Alias ändert daran nichts. Die Website behält ihr Medienkontingent. |
| P8B.3 | [DEC-P8B-3-001](../decisions/REGISTER.md#dec-p8b-3-001) | **PF-P8B-03** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.86](P8-Hosting-und-Domains.md#p886--speicherwarnungen-und-speichergrenzen), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin) | Bei 23,75 von 25 GB sind 95 % erreicht und 1,25 GB frei. Der Hauptbenutzer erhält die dringende Warnung. Bei 100 von 100 GB bietet MIA Hilfe ohne erfundene höhere Stufe an. |
| P8B.4 | [DEC-P8B-4-001](../decisions/REGISTER.md#dec-p8b-4-001) | **PF-P8B-04** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.90](P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen), [P8.91](P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente) | Ein Wechsel von 50 auf 25 GB gelingt bei 18 GB am Periodenende. Bei inzwischen 38 GB sind mindestens 13 GB freizugeben. Die Kulanz nur einmal und bei technischer Eignung anwenden, andernfalls zur Klärung vorlegen. |
| P8B.5 | [DEC-P8B-5-001](../decisions/REGISTER.md#dec-p8b-5-001) | **PF-P8B-05** | **GEPLANT** | [P8.97](P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen), [P8.98](P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen), [P8.99](P8-Hosting-und-Domains.md#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung), [P8.100](P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) | Nach einem Timeout zweimal auslösen. Der Dienst meldet nur eine wirksame Erweiterung von 50 auf 100 GB. Bei genau halber Restperiode fallen einmalig 2,50 € Mehrpreis an. Ohne Freischaltung fallen 0 € an. |
| P8B.6 | [DEC-P8B-6-001](../decisions/REGISTER.md#dec-p8b-6-001) | **PF-P8B-06** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) | Ein Postfach mit vier weiteren Empfangsadressen derselben Domain kostet zusammen 9,99 € netto im Monat. Für einen zweiten eigenen Eingang zeigt MIA 4,99 € zusätzlich und holt die Freigabe ein. |
| P8B.7 | [DEC-P8B-7-001](../decisions/REGISTER.md#dec-p8b-7-001) | **PF-P8B-07** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) | Ein Alias der Buchhaltung bekommt einen eigenen Eingang. Die neue Person sieht keine alten Nachrichten des gemeinsamen Postfachs. Bei abgebrochener Umstellung bleiben der bisherige Empfang und der alte Preis erhalten. |
| P8B.8 | [DEC-P8B-8-001](../decisions/REGISTER.md#dec-p8b-8-001) | **PF-P8B-08** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Zwei Standardpostfächer kosten 14,98 €. Wird das erste zum Alias des zweiten, bleibt ab Periodenende ein Postfach zum Grundpreis von 9,99 €. Das Ziel erhält neue Post, jedoch keinen Altbestand. |
| P8B.9 | [DEC-P8B-9-001](../decisions/REGISTER.md#dec-p8b-9-001) | **PF-P8B-09** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse), [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen) | Die gekündigte Adresse empfängt Formulare und dient der Wiederherstellung. Beide Verwendungen vor der Bestätigung nennen. Ein rechtzeitiger Widerruf verhindert die Beendigung einschließlich der Erweiterungen. Keine vorzeitige Löschung auslösen. |
| P8B.10 | [DEC-P8B-10-001](../decisions/REGISTER.md#dec-p8b-10-001) | **PF-P8B-10** | **GEPLANT** | [P8.15](P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website), [P8.17](P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung), [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Nach Kündigung der Website wechselt die Domain den Registrar. Gesicherte Mailzustellung und der eingeschränkte Portalzugang bleiben möglich. Der Wechsel löst keine weitere Domainrechnung ohne Auftrag aus. |
| P8B.11 | [DEC-P8B-11-001](../decisions/REGISTER.md#dec-p8b-11-001) | **PF-P8B-11** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende), [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) | Eine Firma mit weiterlaufendem Mailvertrag ohne Website darf ein weiteres Postfach buchen. Ein reiner Mail-Neukunde erhält zum Marktstart keinen Bestellabschluss. Die spätere Freischaltung bleibt inaktiv. |
| P8B.12 | [DEC-P8B-12-001](../decisions/REGISTER.md#dec-p8b-12-001) | **PF-P8B-12** | **GEPLANT** | [P8.13](P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden), [P8.14](P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer), [P8.116](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung), [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) | Beim Anschluss einer Website mit bestehendem externem Maildienst bleiben dessen Einträge erhalten. Ein unklarer Ist-Zustand gilt nicht als freie Domain für ein neues Mailprodukt. Nachher den Mailweg abgleichen. |
| P8B.13 | [DEC-P8B-13-001](../decisions/REGISTER.md#dec-p8b-13-001) | **PF-P8B-13** | **GEPLANT** | [P8.13](P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden), [P8.14](P8-Hosting-und-Domains.md#p814--freiwilliger-vollständiger-domaintransfer), [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung) | Ein Kunde möchte seine Website und seinen bisherigen Mailbestand übertragen. MAGICKS kann die Website übernehmen und schützt den bestehenden Maildienst. Es fragt kein Passwort des alten Postfachs ab und berechnet keinen Umzug. |
| P8B.14 | [DEC-P8B-14-001](../decisions/REGISTER.md#dec-p8b-14-001) | **PF-P8B-14** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Eine Person ohne Portalplatz richtet dasselbe Postfach auf Smartphone und Computer ein. Beide Wege müssen ohne ein von MAGICKS eingerichtetes Webmail funktionieren. Ein Postfach und keine weitere Portalgebühr. |
| P8B.15 | [DEC-P8B-15-001](../decisions/REGISTER.md#dec-p8b-15-001) | **PF-P8B-15** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P8.105](P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer), [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin) | Nach Widerruf und Neuausstellung scheitert der alte Link. Vom neuen Link gelingt höchstens eine Einlösung. Ein weiterer ungenutzter Link ist nach 24 Stunden ungültig. Der Hauptbenutzer sieht den Einrichtungsstatus und kein Passwort. |
| P8B.16 | [DEC-P8B-16-001](../decisions/REGISTER.md#dec-p8b-16-001) | **PF-P8B-16** | **GEPLANT** | [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe) | Bestellung am 1. Februar, alle Voraussetzungen am 2. Februar erfüllt, Einrichtung am Gerät am 8. Februar. Der Preis läuft ab dem 2. Februar. Bei noch ausstehender Domainfreischaltung startet er später. |
| P8B.17 | [DEC-P8B-17-001](../decisions/REGISTER.md#dec-p8b-17-001) | **PF-P8B-17** | **GEPLANT** | [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8.113](P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Nach einem Timeout bleibt der Auftrag verzögert. Vor erneutem Anlegen die bestehende Zuordnung prüfen. Ein vor Bereitstellung wirksam stornierter Vorgang wird durch eine verspätete Rückmeldung weder neu bestellt noch berechnet. |
| P8B.18 | [DEC-P8B-18-001](../decisions/REGISTER.md#dec-p8b-18-001) | **PF-P8B-18** | **GEPLANT** | [P8B.2](#p8b2--speicherstufen-je-postfach), [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs), [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.17](#p8b17--verzögerte-oder-fehlgeschlagene-einrichtung), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) | Bei fünf Postfächern einer neuen Domain mit 25, 50, 100, 25 und 25 GB beträgt der volle monatliche Nettopreis 40,93 €. Solange ein 25-GB-Postfach fehlt, sind vier nutzbar und der entsprechende Monatswert beträgt 35,94 € vor zeitanteiliger Abrechnung. |
| P8B.19 | [DEC-P8B-19-001](../decisions/REGISTER.md#dec-p8b-19-001) | **PF-P8B-19** | **GEPLANT** | [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.7](#p8b7--einen-alias-in-ein-postfach-umwandeln), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung), [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) | Zwei Aufträge beanspruchen dieselbe Adresse zeitgleich als Alias und als Postfach. Höchstens eine Zuordnung wird wirksam. Kein Überschreiben, keine Doppelberechnung und keine Auskunft über andere Kunden. |
| P8B.20 | [DEC-P8B-20-001](../decisions/REGISTER.md#dec-p8b-20-001) | **PF-P8B-20** | **GEPLANT** | [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs), [P8B.19](#p8b19--doppelte-und-bereits-belegte-adressen), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Nach wirksamer Kündigung wird eine frühere Vertriebsadresse als Alias neu vergeben. Vorherigen Zugang, Regeln und Links nicht reaktivieren. Solange die Freigabe ungeklärt ist, keine Vergabe. |
| P8B.21 | [DEC-P8B-21-001](../decisions/REGISTER.md#dec-p8b-21-001) | **PF-P8B-21** | **GEPLANT** | [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.19](#p8b19--doppelte-und-bereits-belegte-adressen), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Die Inhaberin eines zusätzlichen 50-GB-Postfachs ändert ihren Namen und behält die frühere Adresse als Alias. Ordner und neue Zustellung bleiben nutzbar. Es bleibt bei 7,98 € netto im Monat für dieses Postfach. |
| P8B.22 | [DEC-P8B-22-001](../decisions/REGISTER.md#dec-p8b-22-001) | **PF-P8B-22** | **GEPLANT** | [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln), [P8B.20](#p8b20--frühere-adressen-erneut-nutzen), [P8B.21](#p8b21--ein-postfach-innerhalb-der-domain-umbenennen), [P8.103](P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen), [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) | Beim Austausch eines Website-Benutzers wird kein Postfach übergeben. Weder Portal noch MIA bieten einen geführten Mail-Mitarbeiterwechsel oder die Übergabe alter Korrespondenz an. |
| P8B.23 | [DEC-P8B-23-001](../decisions/REGISTER.md#dec-p8b-23-001) | **PF-P8B-23** | **GEPLANT** | [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.15](#p8b15--geschützte-übergabe-eines-neuen-postfachs), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Eine Person ohne Portalplatz hat ihr Postfachpasswort vergessen. MIA erklärt den vorgesehenen Weg. Weder der Chat noch der Support nimmt das alte oder neue Passwort entgegen. |
| P8B.24 | [DEC-P8B-24-001](../decisions/REGISTER.md#dec-p8b-24-001) | **PF-P8B-24** | **GEPLANT** | [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Ein erwartetes Angebot liegt im Spamordner. Die Empfängerin kann es im Mailprogramm wiederfinden und zurückholen. MIA erklärt den Weg ohne Einblick in die Nachricht. Es entsteht kein Aufpreis. |
| P8B.25 | [DEC-P8B-25-001](../decisions/REGISTER.md#dec-p8b-25-001) | **PF-P8B-25** | **GEPLANT** | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.24](#p8b24--spam--und-virenschutz-im-grundpreis), [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.30](#p8b30--e-mail-gateway-im-master-admin) | Eine einzelne Terminbestätigung ist vorgesehen. Der monatliche Newsletter an den Verteiler ist ausgeschlossen, auch wenn dessen Größe unter einer technischen Versandgrenze liegt. |
| P8B.26 | [DEC-P8B-26-001](../decisions/REGISTER.md#dec-p8b-26-001) | **PF-P8B-26** | **GEPLANT** | [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.25](#p8b25--versandgrenzen-und-geschäftliche-nutzung), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Der Dienst sperrt ein Postfach ohne Begründung. Das Portal zeigt die Sperre mit dem Hinweis „Ursache noch unbekannt“. Die externe Adresse wird sofort benachrichtigt. Es gibt weder eine Behauptung über einen Angriff noch eine eigenmächtige Freigabe. |
| P8B.27 | [DEC-P8B-27-001](../decisions/REGISTER.md#dec-p8b-27-001) | **PF-P8B-27** | **GEPLANT** | [P8B.3](#p8b3--warnungen-bei-knappem-postfachspeicher), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Ein Unternehmen mit zwei Websites und fünf Postfächern nutzt eine geeignete verifizierte Registrierungsadresse. Kein zusätzlicher Kontakt je Postfach. Der bloße Empfang einer Warnung erlaubt keine Rücksetzung. |
| P8B.28 | [DEC-P8B-28-001](../decisions/REGISTER.md#dec-p8b-28-001) | **PF-P8B-28** | **GEPLANT** | [P8B.17](#p8b17--verzögerte-oder-fehlgeschlagene-einrichtung), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8.24](P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Die API ist nicht erreichbar, Versand und Empfang funktionieren. Ein neuer Auftrag bleibt verzögert. Nach Rückkehr den tatsächlichen Bestand abgleichen und höchstens einmal freischalten. Bei isoliertem Empfangsausfall stattdessen kritisch warnen. |
| P8B.29 | [DEC-P8B-29-001](../decisions/REGISTER.md#dec-p8b-29-001) | **PF-P8B-29** | **GEPLANT** | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Eine Nachricht wurde aus dem Papierkorb entfernt. Ohne bestätigte Anbieterfunktion gibt es keine Zusage zur Rettung. Ein fehlender technischer Wiederanlauf nach Serververlust steht der Anbieterfreigabe entgegen. |
| P8B.30 | [DEC-P8B-30-001](../decisions/REGISTER.md#dec-p8b-30-001) | **PF-P8B-30** | **GEPLANT** | [P8.7](P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P7.9](P7-Modelle-und-Kosten.md#p79--deckungsbeitrag), [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.28](#p8b28--ausfall-des-mailanbieters) | Eine Speichererweiterung erhöht den Mailumsatz genau einmal. Fehlende Einkaufskosten sind erkennbar, ein unbelegter Deckungsbeitrag wird nicht als Ist-Wert gezeigt. Die Suche zeigt den Auftragsstatus ohne Inhalte oder Passwörter. |
| P8B.31 | [DEC-P8B-31-001](../decisions/REGISTER.md#dec-p8b-31-001) | **PF-P8B-31** | **GEPLANT** | [P8B.10](#p8b10--mail-nach-ende-der-website-weiterführen), [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung), [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website), [P8.106](P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites), [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Für zwei Websites desselben Unternehmens sind verschiedene Personen zuständig. Website A endet. Bei gesicherter Domain verwaltet deren bisheriger Hauptbenutzer die fünf verbliebenen Postfächer weiter. Der Hauptbenutzer von B sieht sie nicht. Ein reiner Wechsel bei B verändert den Mailvertrag von A nicht. |
| P8B.32 | [DEC-P8B-32-001](../decisions/REGISTER.md#dec-p8b-32-001) | **PF-P8B-32** | **GEPLANT** | [P8.15](P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website), [P8.17](P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung), [P8.18](P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust), [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende), [P8B.10](#p8b10--mail-nach-ende-der-website-weiterführen), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust) | Fünf Postfächer auf Domain A und eines auf B. Fehlende Antwort löst Warnungen aus. Erst mit bestätigtem Verlust von A stoppen dort alle fünf Postfachpreise und Speicheraufpreise. B läuft unverändert weiter. |
| P8B.33 | [DEC-P8B-33-001](../decisions/REGISTER.md#dec-p8b-33-001) | **PF-P8B-33** | **GEPLANT** | [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails), [P8B.32](#p8b32--offene-domainwahl-und-bestätigter-domainverlust), [P8B.34](#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Nach Domainverlust übernimmt ein Dritter die Domain. Seine erfolgreiche Domainprüfung eröffnet keinen Zugriff auf frühere Nachrichten. Die bisher berechtigte Person kann innerhalb der Frist nach erneuter Prüfung exportieren. |
| P8B.34 | [DEC-P8B-34-001](../decisions/REGISTER.md#dec-p8b-34-001) | **PF-P8B-34** | **GEPLANT** | [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Domainverlust am 1. März, Rückgewinnung am 12. März, bestätigt nutzbar am 13. März. Abrechnung ab 13. März ohne Nachbelastung für den Ausfall und ohne neue Einrichtungsgebühr. |
| P8B.35 | [DEC-P8B-35-001](../decisions/REGISTER.md#dec-p8b-35-001) | **PF-P8B-35** | **GEPLANT** | [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Eine Beschäftigte ohne Website-Platz exportiert nach erneuter Prüfung ihr eigenes Postfach samt Unterordnern und Anhängen. Der Hauptbenutzer kann dasselbe Postfach allein mit seiner Vertragsbefugnis nicht exportieren. |
| P8B.36 | [DEC-P8B-36-001](../decisions/REGISTER.md#dec-p8b-36-001) | **PF-P8B-36** | **GEPLANT** | [P8B.17](#p8b17--verzögerte-oder-fehlgeschlagene-einrichtung), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.34](#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Am 29. Tag liegt der berechtigte Wiederherstellungsauftrag vor. Der Dienst benötigt drei Tage. Am 30. Tag bleiben die betroffenen Daten erhalten. Eine doppelte Einreichung startet keine weiteren 30 Tage. |
| P8B.37 | [DEC-P8B-37-001](../decisions/REGISTER.md#dec-p8b-37-001) | **PF-P8B-37** | **GEPLANT** | [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P8B.39](#p8b39--letztes-postfach-und-rückkehr-als-mailkunde), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Eine Kündigung wird drei Wochen vor dem bezahlten Ende erklärt. Bis zum Ende bleibt die vereinbarte Leistung erhalten. Erst am bezahlten Ende beginnen 30 kostenlose Tage für die Rettung ohne Versand oder Empfang des gekündigten Postfachs. |
| P8B.38 | [DEC-P8B-38-001](../decisions/REGISTER.md#dec-p8b-38-001) | **PF-P8B-38** | **GEPLANT** | [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.19](#p8b19--doppelte-und-bereits-belegte-adressen), [P8B.20](#p8b20--frühere-adressen-erneut-nutzen), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Zehn Tage nach Vertragsende wird die Adresse als Alias vergeben. Neue Post geht ans neue Ziel. Der bisher Berechtigte kann ausschließlich den Altbestand exportieren. Der neue Empfänger sieht keine alten Nachrichten. Bei fehlender Trennung wartet die Neuvergabe. |
| P8B.39 | [DEC-P8B-39-001](../decisions/REGISTER.md#dec-p8b-39-001) | **PF-P8B-39** | **GEPLANT** | [P8B.10](#p8b10--mail-nach-ende-der-website-weiterführen), [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden), [P8.16](P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) | Ein Kunde ohne Website kann am 20. Tag nach Ende seines letzten Postfachs erneut buchen. Nach Fristablauf ohne weiteren Mailvertrag genügt eine separat verwaltete Domain zum Marktstart nicht für den Einzelkauf. Eine bereits rechtzeitig beantragte Wiederherstellung bleibt geschützt. |
| P8B.40 | [DEC-P8B-40-001](../decisions/REGISTER.md#dec-p8b-40-001) | **PF-P8B-40** | **GEPLANT** | [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites), [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt), [P8.118](P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) | Eine vorübergehend abgewiesene Warnung wird erneut versucht. Ein bestätigter dauerhafter Adressfehler löst den Portalhinweis aus. Bei gleichzeitigem Empfangsausfall folgt eine interne Eskalation. Die intakten Postfächer anderer Domains bleiben nutzbar. |
| P8B.41 | [DEC-P8B-41-001](../decisions/REGISTER.md#dec-p8b-41-001) | **PF-P8B-41** | **GEPLANT** | [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt), [P8.106](P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) | Ein Ausfall betrifft drei Websites desselben Unternehmens. Der gemeinsame Kontakt erhält eine zusammengefasste Warnung. Jeder Hauptbenutzer sieht nur seinen Bereich. Eine vierte Website eines anderen Unternehmens bleibt getrennt. |
| P8B.42 | [DEC-P8B-42-001](../decisions/REGISTER.md#dec-p8b-42-001) | **PF-P8B-42** | **GEPLANT** | [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt), [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [Sicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) | A hat zuerst gebucht, B verwaltet die zweite Website. B darf die gemeinsame Adresse erst nach geschützter Übertragung ändern. Die neue Adresse wird verifiziert, die frühere Adresse und beide betroffenen Hauptbenutzer werden informiert. B erhält keinen Einblick in die Postfächer von A. |
| P8B.43 | [DEC-P8B-43-001](../decisions/REGISTER.md#dec-p8b-43-001) | **PF-P8B-43** | **GEPLANT** | [P8.7](P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway), [P8.22](P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal), [P8.116](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung), [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer), [P8B.12](#p8b12--bestehende-maildienste-beim-websitewechsel-schützen), [P8B.13](#p8b13--marktstart-ohne-mailumzug), [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.30](#p8b30--e-mail-gateway-im-master-admin) | Die Website liegt bei MAGICKS, DNS bleibt extern. MIA zeigt die konkreten Werte. MAGICKS prüft die Veröffentlichung ohne fremde Zugangsdaten. Ein vorhandener Maildienst bleibt geschützt. Ein gespeicherter DNS-Wert allein startet keine Abrechnung. |
| P8B.44 | [DEC-P8B-44-001](../decisions/REGISTER.md#dec-p8b-44-001) | **PF-P8B-44** | **GEPLANT** | [P8.22](P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal), [P8.24](P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung), [P8.66](P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung), [P8.68](P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.43](#p8b43--einrichtung-der-maildomain-und-dns-prüfung), [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen) | Ein Nameserver liefert den neuen Sollwert, ein öffentlicher Resolver noch den früheren Wert. Den Zwischenstand prüfen, keine blinde Reparatur. Fällt trotz korrektem DNS der Empfang aus, gilt P8B.28. Ein in Outlook geänderter Port verändert den DNS-Befund nicht. |
| P8B.45 | [DEC-P8B-45-001](../decisions/REGISTER.md#dec-p8b-45-001) | **PF-P8B-45** | **GEPLANT** | [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.44](#p8b44--laufende-überwachung-der-maildomain), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Ein Kunde meldet fehlenden Empfang in Outlook auf dem iPhone. Ist der Dienst unauffällig, fragt MIA nach dem betroffenen Programm und hilft bei der Prüfung der Einstellungen. Ohne Daten zur Zustellung bleibt diese offen. Bei bestätigter Anbieterstörung erklärt MIA zuerst deren Auswirkungen. |
| P8B.46 | [DEC-P8B-46-001](../decisions/REGISTER.md#dec-p8b-46-001) | **PF-P8B-46** | **GEPLANT** | [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen), [P8B.26](#p8b26--gesperrte-oder-kompromittierte-postfächer), [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz), [P6.13](P6-KI-Rollen.md#p613--handlungsbedarf), [P8.107](P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P8.112](P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Der Empfang fällt aus, obwohl die bekannten Einstellungen stimmen. MIA übergibt die bereits durchgeführten Prüfungen. Die zuständige Person sieht den Status und muss den Sachverhalt nicht erneut schildern. Persönliche Angaben aus einem gemischten Chat fehlen im Auftrag. |
| P8B.47 | [DEC-P8B-47-001](../decisions/REGISTER.md#dec-p8b-47-001) | **PF-P8B-47** | **GEPLANT** | [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites), [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) | 67 Meldungen zu 183 Postfächern bei 50 Unternehmen gehen auf einen bestätigten Anbieterausfall zurück. Es gibt eine zentrale Untersuchung. Nach der Behebung bleibt ein lokales Empfangsproblem als Einzelfall offen. Kein Kundendialog zeigt fremde Namen. |
| P8B.48 | [DEC-P8B-48-001](../decisions/REGISTER.md#dec-p8b-48-001) | **PF-P8B-48** | **GEPLANT** | [P8B.13](#p8b13--marktstart-ohne-mailumzug), [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.45](#p8b45--mia-hilft-bei-e-mail-problemen), [P2.4](P2-Pricebook.md#p24--ki-verbrauch-und-änderungskontingente), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) | Eine Mitarbeiterin erhält eine Smartphone-Anleitung und Unterstützung beim Export. Weder ein Website-Kontingent noch eine separate Supportgebühr werden belastet. Für eine spätere Speichererweiterung ist eine eigene Kostenbestätigung nötig. |
| P8B.49 | [DEC-P8B-49-001](../decisions/REGISTER.md#dec-p8b-49-001) | **PF-P8B-49** | **GEPLANT** | [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden), [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben), [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [Sicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) | Ein Betrieb nutzt zehn Postfächer und drei Website-Plätze. Eine Person ohne Website-Platz bekommt allgemeine Hilfe. Erst nach Prüfung sieht sie die eigene Belegung und den eigenen Fall. Eine fremde Adresse eröffnet keine Einsicht. Der Betrieb braucht keinen vierten Platz. |
| P8B.50 | [DEC-P8B-50-001](../decisions/REGISTER.md#dec-p8b-50-001) | **PF-P8B-50** | **GEPLANT** | [P8B.2](#p8b2--speicherstufen-je-postfach), [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz), [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher), [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website), [P8.107](P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) | Bei 24,3 von 25 GB beantragt ein Mitarbeiter insgesamt 50 GB. Die verantwortliche Person sieht 2,99 € netto monatlich zusätzlich und die anteilige Abrechnung. Erst mit ihrer Zustimmung darf die Buchung beginnen. Nur die Restperiode ab Nutzbarkeit wird anteilig berechnet. |
| P8B.51 | [DEC-P8B-51-001](../decisions/REGISTER.md#dec-p8b-51-001) | **PF-P8B-51** | **GEPLANT** | [P8B.3](#p8b3--warnungen-bei-knappem-postfachspeicher), [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites), [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen), [P8B.52](#p8b52--vollständig-belegtes-postfach) | Zwei identische Anfragen laufen als ein Vorgang. Bei 95 Prozent führt die Warnung zur offenen Entscheidung. Bei 100 Prozent wird zusätzlich der Notfallkontakt gewarnt. Auch ohne Antwort findet weder Kauf noch Löschung statt. |
| P8B.52 | [DEC-P8B-52-001](../decisions/REGISTER.md#dec-p8b-52-001) | **PF-P8B-52** | **GEPLANT** | [P8B.3](#p8b3--warnungen-bei-knappem-postfachspeicher), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt), [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher), [P8B.53](#p8b53--kontaktformulare-bei-vollem-empfängerpostfach), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) | Das Postfach erreicht 100 Prozent. Eine neue E-Mail wird vorübergehend abgewiesen. MAGICKS warnt, speichert keine Kopie und verspricht keine spätere Zustellung. Nach der Bereinigung wird erst bei bestätigter Funktionsfähigkeit entwarnt. |
| P8B.53 | [DEC-P8B-53-001](../decisions/REGISTER.md#dec-p8b-53-001) | **PF-P8B-53** | **GEPLANT** | [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.123](P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen), [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.52](#p8b52--vollständig-belegtes-postfach), [P8B.54](#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) | Zwei Formulare verwenden eine direkte Adresse und einen Alias desselben Postfachs. Bei 95 Prozent zeigt MAGICKS die Gefahr an. Bei 100 Prozent prüft es beide Vorgänge einzeln. Für eine bereits übergebene und gelöschte Anfrage bleibt bei spätem Fehler nur die technische Meldung. |
| P8B.54 | [DEC-P8B-54-001](../decisions/REGISTER.md#dec-p8b-54-001) | **PF-P8B-54** | **GEPLANT** | [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse), [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.53](#p8b53--kontaktformulare-bei-vollem-empfängerpostfach), [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger), [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain) | Die Ersatzadresse ist ein Alias der Hauptadresse. MAGICKS lehnt diese Kombination ab. Ein zweites eigenständiges Postfach derselben Domain bleibt nach Verifizierung und Freigabe möglich. Bei unbekannter externer Zuordnung wird keine garantierte Unabhängigkeit angezeigt. |
| P8B.55 | [DEC-P8B-55-001](../decisions/REGISTER.md#dec-p8b-55-001) | **PF-P8B-55** | **GEPLANT** | [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.123](P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen), [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen), [P8B.7](#p8b7--einen-alias-in-ein-postfach-umwandeln), [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln), [P8B.20](#p8b20--frühere-adressen-erneut-nutzen), [P8B.21](#p8b21--ein-postfach-innerhalb-der-domain-umbenennen), [P8B.54](#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) | Ein Alias wird einem anderen Postfachnutzer zugeordnet. MIA nennt die betroffenen Formulare. Der Weg bleibt bis zu neuer Verifizierung und Freigabe ausgesetzt. Eine bloße Umbenennung mit nachweislich gleichem Empfänger erzwingt dagegen keine unnötige zweite Bestätigung. |
| P8B.56 | [DEC-P8B-56-001](../decisions/REGISTER.md#dec-p8b-56-001) | **PF-P8B-56** | **GEPLANT** | [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz), [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin) | Eine Nutzerin legt für den 1. bis 15. August einen Text mit Vertretung fest und bestätigt die Vorschau. Die Notiz endet automatisch zum gewählten Zeitpunkt. Die genannte Vertretung erhält dadurch keine Kundenmails. Fehlt die API, behauptet MIA keine Aktivierung. |
| P8B.57 | [DEC-P8B-57-001](../decisions/REGISTER.md#dec-p8b-57-001) | **PF-P8B-57** | **GEPLANT** | [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P8B.54](#p8b54--unabhängigkeit-der-ersatzadresse-prüfen), [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter), [P8B.58](#p8b58--berechtigungen-für-postfachweiterleitungen), [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) | Eine bestätigte Regel leitet neue Post bis Freitag an ein geprüftes Postfach derselben Unternehmensdomain weiter. Die Originale bleiben erhalten. Frühere Mails, eine private externe Adresse und eine Weiterleitungsschleife sind ausgeschlossen. Am Enddatum endet die Regel. |
| P8B.58 | [DEC-P8B-58-001](../decisions/REGISTER.md#dec-p8b-58-001) | **PF-P8B-58** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P8B.22](#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.49](#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz), [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain), [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach), [Sicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) | Ein Hauptbenutzer fordert über MIA die Weiterleitung eines fremden Postfachs an sich selbst. Die Vertragsbefugnis reicht nicht. Der geprüfte Postfachnutzer kann eine zulässige Regel nach starker Bestätigung einrichten, sehen und wieder deaktivieren. |
| P8B.59 | [DEC-P8B-59-001](../decisions/REGISTER.md#dec-p8b-59-001) | **PF-P8B-59** | **GEPLANT** | [P8B.19](#p8b19--doppelte-und-bereits-belegte-adressen), [P8B.20](#p8b20--frühere-adressen-erneut-nutzen), [P8B.21](#p8b21--ein-postfach-innerhalb-der-domain-umbenennen), [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden), [P8B.54](#p8b54--unabhängigkeit-der-ersatzadresse-prüfen), [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger), [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain), [P8B.58](#p8b58--berechtigungen-für-postfachweiterleitungen), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway) | Ein Kollege erhält künftig die Adresse des bisherigen Vertreters. Die Weiterleitung bleibt ausgesetzt, der ursprüngliche Nutzer wird informiert. Erst nach geprüfter Freigabe gehen neue Nachrichten ans neue Ziel. Bei bloßer Umbenennung mit unverändertem Empfänger bleibt die zulässige Regel erhalten. |
| P8B.60 | [DEC-P8B-60-001](../decisions/REGISTER.md#dec-p8b-60-001) | **PF-P8B-60** | **GEPLANT** | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.24](#p8b24--spam--und-virenschutz-im-grundpreis), [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter), [P8B.57](#p8b57--automatische-weiterleitung-innerhalb-der-unternehmensdomain), [P8B.58](#p8b58--berechtigungen-für-postfachweiterleitungen), [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) | Ein Anbieter erlaubt die Abwesenheitsnotiz über eine geeignete API, eine weitere Funktion nur per geprüfter Anleitung und eine optionale Einzelrettung gar nicht. MIA unterscheidet alle drei Wege. Fehlt auch die verpflichtende technische Wiederherstellung nach P8B.29, scheidet der Anbieter aus. |
| P8B.61 | [DEC-P8B-61-001](../decisions/REGISTER.md#dec-p8b-61-001) | **PF-P8B-61** | **GEPLANT** | [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.56](#p8b56--abwesenheitsnotizen-über-den-mailanbieter), [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) | Der Anbieter beendet Weiterleitungen. MAGICKS verhindert neue Aktivierungen, ermittelt bestehende Regeln und meldet den Betroffenen die Folgen. Eine unbekannte Bestandsregel wird nicht als beendet dargestellt. Eine unabhängige Abwesenheitsnotiz bleibt bedienbar. |
| P8B.62 | [DEC-P8B-62-001](../decisions/REGISTER.md#dec-p8b-62-001) | **PF-P8B-62** | **GEPLANT** | [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P7.9](P7-Modelle-und-Kosten.md#p79--deckungsbeitrag), [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) | Im Rechenbeispiel steigt der Einstand je Postfach von 1,50 € auf 1,80 €. Bei 500 gleichen Postfächern sind das 150,00 € mehr je Monat. Vor dem Stichtag nur als Vorschau ausweisen. Die Kundenrechnung bleibt unverändert. |
| P8B.63 | [DEC-P8B-63-001](../decisions/REGISTER.md#dec-p8b-63-001) | **PF-P8B-63** | **GEPLANT** | [P2.6](P2-Pricebook.md#p26--internationale-preise), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.64](#p8b64--nicht-zustellbare-preisankündigungen), [P8B.65](#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung), [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung), [P8B.68](#p8b68--gebündelte-preisankündigungen) | Ein neues Angebot allein ändert keine Bestandsrechnung. Bei geplanter Umstellung erscheinen alter und neuer Preis, Grund, Mehrkosten, Termin und Optionen in E-Mail und Portal. Bei Wirksamkeit am 1. April fällt die Erinnerung auf den 18. März. |
| P8B.64 | [DEC-P8B-64-001](../decisions/REGISTER.md#dec-p8b-64-001) | **PF-P8B-64** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.27](#p8b27--unabhängige-notfallkontaktadresse), [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt), [P8B.42](#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt), [P6.13](P6-KI-Rollen.md#p613--handlungsbedarf), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden), [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung) | Eine Nachricht kommt dauerhaft zurück. Das Portal warnt, die Notfalladresse erhält nur einen Erreichbarkeitshinweis. Nach belegter erneuter Benachrichtigung läuft der vollständige Vorlauf neu. Bis zur zulässigen Umstellung bleibt der alte Preis. |
| P8B.65 | [DEC-P8B-65-001](../decisions/REGISTER.md#dec-p8b-65-001) | **PF-P8B-65** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P8B.4](#p8b4--speichererweiterung-verkleinern-oder-kündigen), [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden), [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung) | Ein Kunde lehnt ab, ein anderer reagiert trotz erforderlicher Zustimmung nicht. Beide bleiben zunächst beim bisherigen Preis. Ein Grok-Bot-Hinweis beendet keinen Vertrag. Eine einzeln kündbare Erweiterung lässt sich unabhängig vom Postfach beenden. |
| P8B.66 | [DEC-P8B-66-001](../decisions/REGISTER.md#dec-p8b-66-001) | **PF-P8B-66** | **GEPLANT** | [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden), [P8B.64](#p8b64--nicht-zustellbare-preisankündigungen), [P8B.65](#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) | Bei nachgewiesener Ankündigung am 10. Januar 2027 vergehen 60 Tage bis zum 11. März. Bei Abrechnung zum Monatsersten und erfüllten Voraussetzungen gilt der höhere Preis ab 1. April 2027. Für März entsteht kein anteiliger Aufschlag. |
| P8B.67 | [DEC-P8B-67-001](../decisions/REGISTER.md#dec-p8b-67-001) | **PF-P8B-67** | **GEPLANT** | [P2.6](P2-Pricebook.md#p26--internationale-preise), [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail), [P8B.68](#p8b68--gebündelte-preisankündigungen) | Nur als Beispiel sinkt der reguläre Preis eines weiteren Postfachs von 4,99 € auf 3,99 €. Ein vergleichbarer Vertrag profitiert in der nächsten Periode. Ein Sonderpreis von 3,49 € bleibt bestehen. Eine einmonatige Werbeaktion ändert keinen Altvertrag. |
| P8B.68 | [DEC-P8B-68-001](../decisions/REGISTER.md#dec-p8b-68-001) | **PF-P8B-68** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.31](#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), [P8B.41](#p8b41--gemeinsame-warnungen-für-mehrere-websites), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden), [P8B.67](#p8b67--dauerhafte-preissenkungen-für-bestandskunden), [P8B.69](#p8b69--vertragsänderungen-während-der-ankündigungsfrist) | Ein erstes Postfach zu 9,99 € und vier weitere zu je 4,99 € ergeben 29,95 €. Bei beispielhaft 3,99 € je weiterem Postfach wären es 25,95 €. Das spart 4,00 € im Monat und bei zwölf gleichen Monaten 48,00 €. Eine andere Vertragszuständigkeit erhält eine eigene Mitteilung. |
| P8B.69 | [DEC-P8B-69-001](../decisions/REGISTER.md#dec-p8b-69-001) | **PF-P8B-69** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8B.63](#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden), [P8B.64](#p8b64--nicht-zustellbare-preisankündigungen), [P8B.66](#p8b66--wirksamkeitsdatum-einer-preiserhöhung), [P8B.68](#p8b68--gebündelte-preisankündigungen), [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) | Von fünf Postfächern enden zwei vor dem Wechsel. Die Übersicht enthält ab deren Ende noch drei. Ein neu bestellter Speicher gilt zu den bestätigten Konditionen. Nur für einen nachträglich weiter erhöhten Einzelpreis beginnt der Vorlauf neu. |
| P8B.70 | [DEC-P8B-70-001](../decisions/REGISTER.md#dec-p8b-70-001) | **PF-P8B-70** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.2](#p8b2--speicherstufen-je-postfach), [P8B.8](#p8b8--ein-postfach-in-einen-alias-umwandeln), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung), [P8B.71](#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung), [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen) | Drei Postfächer ohne Aufpreis kosten zusammen 19,97 € monatlich netto. Nach Wegfall des ersten rückt das am längsten aktive verbleibende Postfach nach. Die beiden kosten zusammen 14,98 €. Bei zeitgleicher Aktivierung entscheidet die frühere Bestellposition. |
| P8B.71 | [DEC-P8B-71-001](../decisions/REGISTER.md#dec-p8b-71-001) | **PF-P8B-71** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.34](#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P8B.38](#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden), [P8B.39](#p8b39--letztes-postfach-und-rückkehr-als-mailkunde), [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) | Zwei Postfächer kosten 14,98 €. Nach dem Ende des ersten zahlt der Kunde für das verbleibende 9,99 €. Das frühere erste kehrt zu 4,99 € zurück. Ohne weiteres aktives Postfach wären es 9,99 €. Ein Widerruf vor dem Ende tauscht die Zuordnung nicht. |
| P8B.72 | [DEC-P8B-72-001](../decisions/REGISTER.md#dec-p8b-72-001) | **PF-P8B-72** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P8B.55](#p8b55--formularzustellung-bei-geändertem-empfänger), [P8B.59](#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach), [P8B.70](#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis), [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) | Zehn Postfächer derselben Domain kosten ohne Aufpreise 54,90 € monatlich netto. Enden sechs, kosten vier 24,96 €. Das spart 29,94 € pro Monat und bei zwölf gleichen Monaten 359,28 €. Bei Einzelwiderruf oder Fehlschlag die betroffene Position neu bewerten. |
| P8B.73 | [DEC-P8B-73-001](../decisions/REGISTER.md#dec-p8b-73-001) | **PF-P8B-73** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.2](#p8b2--speicherstufen-je-postfach), [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung), [P8B.50](#p8b50--speichererweiterung-als-mitarbeiter-anfragen), [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher), [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) | Zwei von drei Postfächern mit jeweils 25 GB wechseln auf je 50 GB. Die monatlichen Mehrkosten betragen zusammen 5,98 €. Wird zunächst nur eines erweitert, gilt vorerst nur dessen anteiliger Mehrpreis auf Basis von 2,99 €. Beim Wechsel von 50 auf 100 GB beträgt die Differenz 5,00 €. |
| P8B.74 | [DEC-P8B-74-001](../decisions/REGISTER.md#dec-p8b-74-001) | **PF-P8B-74** | **GEPLANT** | [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8B.3](#p8b3--warnungen-bei-knappem-postfachspeicher), [P8B.4](#p8b4--speichererweiterung-verkleinern-oder-kündigen), [P8B.9](#p8b9--ein-postfach-vollständig-kündigen), [P8B.51](#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher), [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen), [P8B.73](#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern), [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) | Zwei Postfächer wechseln von 50 auf 25 GB. Bei 20 GB Belegung gelingt die Verkleinerung. Bei 28 GB greift die gesonderte Prüfung nach P8B.4. Beide Postfächer bleiben bestehen, keine Mail wird automatisch gelöscht. MIA schlägt solche Einsparungen nur auf Wunsch vor. |
| P8B.75 | [DEC-P8B-75-001](../decisions/REGISTER.md#dec-p8b-75-001) | **PF-P8B-75** | **GEPLANT** | [P8B.5](#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.16](#p8b16--abrechnungsbeginn-je-postfach), [P8B.17](#p8b17--verzögerte-oder-fehlgeschlagene-einrichtung), [P8B.18](#p8b18--sammelbestellung-und-getrennte-freischaltung), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.46](#p8b46--offene-mailprobleme-an-den-support-übergeben), [P8B.72](#p8b72--mehrere-postfächer-gemeinsam-kündigen), [P8B.73](#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern), [P8B.74](#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern) | Von zehn neuen Postfächern einer Domain sind acht nachweislich nutzbar und zwei offen. Ohne Speicheraufpreise entsprechen acht einem Monatswert von 44,92 €. Die zwei offenen verursachen noch keine Kosten. Nach Abgleich nur fehlende Schritte nachholen und den Gesamtausgang melden. |
| P8B.76 | [DEC-P8B-76-001](../decisions/REGISTER.md#dec-p8b-76-001) | **PF-P8B-76** | **GEPLANT** | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.2](#p8b2--speicherstufen-je-postfach), [P8B.6](#p8b6--kostenlose-aliasse-und-eigene-postfächer), [P8B.14](#p8b14--zugriff-über-smartphone-und-computer), [P8B.23](#p8b23--passwort-ändern-und-zurücksetzen), [P8B.24](#p8b24--spam--und-virenschutz-im-grundpreis), [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails), [P8B.33](#p8b33--30-tage-rettungsfrist-bei-domainverlust), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.37](#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway), [P8B.62](#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail), [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) | Ein Dienst ohne Verwaltungs-API oder ohne vollständigen Export scheidet aus. Fehlende API-Steuerung einer Abwesenheitsnotiz allein schließt den Dienst nicht aus. Ein noch unbelegter Wiederanlauf bleibt offen. Kein Kandidat wird allein wegen seines Listenplatzes gebucht. |
| P8B.77 | [DEC-P8B-77-001](../decisions/REGISTER.md#dec-p8b-77-001) | **PF-P8B-77** | **GEPLANT** | [P8B.12](#p8b12--bestehende-maildienste-beim-websitewechsel-schützen), [P8B.13](#p8b13--marktstart-ohne-mailumzug), [P8B.28](#p8b28--ausfall-des-mailanbieters), [P8B.29](#p8b29--datensicherung-und-wiederherstellung-von-e-mails), [P8B.35](#p8b35--geschützter-export-des-eigenen-postfachs), [P8B.36](#p8b36--laufende-rettungsaufträge-vor-löschung-schützen), [P8B.43](#p8b43--einrichtung-der-maildomain-und-dns-prüfung), [P8B.61](#p8b61--änderungen-am-funktionsumfang-des-mailanbieters), [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P8.116](P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung), [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) | Bei angekündigter Einstellung Ersatzfähigkeit und Export vorab prüfen. Ohne Freigabe bleibt die Umstellung aus. Nach freigegebenem Wechsel Versand und Empfang getrennt nachweisen. Beim plötzlichen Ausfall ohne Zugriff auf Altdaten die Lücke ausdrücklich melden. |
| P8B.78 | [DEC-P8B-78-001](../decisions/REGISTER.md#dec-p8b-78-001) | **PF-P8B-78** | **GEPLANT** | [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](P8-Hosting-und-Domains.md#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.40](P8-Hosting-und-Domains.md#p840--versanddomain-und-antwortadressen), [P8.43](P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge), [P8.52](P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall), [P8.123](P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf), [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.40](#p8b40--nicht-erreichbarer-notfallkontakt), [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) | Eine Rechnungsmitteilung und eine Kontaktanfrage gehen über den vorgesehenen Dienst. Beide behalten ihren eigenen Absender, Antwortweg und Status. Ein verspäteter Rückläufer erzeugt weder eine zweite Rechnung noch einen erneuten Formularversand nach Textlöschung. Kundenpostfächer bleiben getrennt. |
| P8B.79 | [DEC-P8B-79-001](../decisions/REGISTER.md#dec-p8b-79-001) | **PF-P8B-79** | **GEPLANT** | [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung), [P8B.30](#p8b30--e-mail-gateway-im-master-admin), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway), [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter), [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel), [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare), [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) | Website-Versand und alle übrigen Website-Voraussetzungen sind erfüllt, der Postfachexport ist noch ungeprüft. Ein gesonderter Website-Start bleibt möglich, der Mailverkauf gesperrt. Selbst bei zwölf belegten Bereichen bleibt vor der Owner-Freigabe der Verkauf aus. |
| P8B.80 | [DEC-P8B-80-001](../decisions/REGISTER.md#dec-p8b-80-001) | **PF-P8B-80** | **GEPLANT** | [P8B.1](#p8b1--ein-externer-anbieter-für-magicks-mail), [P8B.11](#p8b11--vertriebsstart-und-spätere-einzelvermarktung), [P8B.13](#p8b13--marktstart-ohne-mailumzug), [P8B.60](#p8b60--unterstützte-funktionen-im-e-mail-gateway), [P8B.75](#p8b75--gemeinsamer-ablauf-für-sammelvorgänge), [P8B.76](#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter), [P8B.77](#p8b77--notfallplan-für-den-internen-anbieterwechsel), [P8B.78](#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare), [P8B.79](#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail), [OQ](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail), [MASTERPLAN](../MASTERPLAN.md) | Im Abschlussstand 80 Abschnitte, 80 eindeutige Entscheidungen und 80 geplante Prüffälle abgleichen. Die 75 bisherigen Zuordnungen bleiben erhalten. Trotz fachlichem Abschluss stehen die Betriebsnachweise aus. Der Abschluss startet weder P9 noch den Verkauf. |
