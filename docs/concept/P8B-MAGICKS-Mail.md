# MAGICKS · P8B · MAGICKS Mail

**Planungsstand 02.01.2027** · P8B.1–P8B.45 beschlossen (Konzept) · Zwischenstand zur Owner-Prüfung · P8B bleibt offen.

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

---

## P8B.1 · Ein externer Anbieter für MAGICKS Mail

**BESCHLOSSEN (Konzept)** · [DEC-P8B-1-001](../decisions/REGISTER.md#dec-p8b-1-001) · **PF-P8B-01** · **GEPLANT**

Zum Marktstart verwaltet MAGICKS genau einen externen Postfachdienst über ein eigenes E-Mail-Gateway. Openprovider ist der bevorzugte Prüfkandidat, Qboxmail die erste Alternative. OVHcloud dient dem Preisvergleich.

Das monatlich kündbare Zusatzprodukt tritt unter der Marke MAGICKS auf. Das Kundenportal zeigt Bestellung, Freischaltung, tatsächlichen Zustand und Kosten. Domainregistrar und Postfachdienst dürfen verschieden sein. Beim Anbieter prüfen, was wirklich aktiv ist.

Die Reihenfolge ist beschlossen. Auswahl und Beschaffung bleiben offen. Plattformmails mit Resend als Vorzugsrichtung und Kontaktformulare haben eigene Versandwege. Der Markenauftritt setzt kein eigenes Webmail voraus.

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

**Offener Nachweis.** Das tatsächliche Verhalten des Dienstes bei vollem Postfach für Eingang und Versand, die Aktualität der Belegung und die Zustellung von Warnungen prüfen.

---

## P8B.4 · Speichererweiterung verkleinern oder kündigen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-4-001](../decisions/REGISTER.md#dec-p8b-4-001) · **PF-P8B-04** · **GEPLANT**

Eine Verkleinerung kann jederzeit für das Periodenende vorgemerkt werden. Den bezahlten Umfang bis dahin erhalten, sieben Tage und einen Tag vorher erinnern und die tatsächliche Belegung vor der Umstellung erneut prüfen.

Bei Überschreitung einmalig 30 Tage kostenlose Kulanz ab dem geplanten Wechsel vorsehen, sofern technisch möglich. Bei anhaltender Überschreitung persönlich klären. MAGICKS übernimmt nötige manuelle Schritte und trägt anbieterbedingte Verzögerungen. Die Kundschaft nutzt Portal oder MIA.

Die Kündigung der Erweiterung lässt das Postfach selbst aktiv. Bei verspäteter Bearbeitung durch den Dienst die vereinbarte Preisänderung und die noch verfügbare technische Größe getrennt anzeigen. Die Kulanz ist kein zusätzlich buchbarer Tarif.

Keine automatische Löschung, keine ungefragte Weiterberechnung des gekündigten Aufpreises. Postfach und Website bleiben bestehen. Die Kulanz ist vom Website-Medienmodell unabhängig.

**Offener Nachweis.** Manuelle Reduzierung, Zustellung und Kosten in der Kulanz sowie das Vorgehen bei fehlender technischer Kulanz oder ausbleibender Einigung klären. Der Kunde darf keine technisch ungesicherte Zusage erhalten.

---

## P8B.5 · Freischaltung und Abrechnung einer Erweiterung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-5-001](../decisions/REGISTER.md#dec-p8b-5-001) · **PF-P8B-05** · **GEPLANT**

Nach ausdrücklicher Kostenbestätigung des Hauptbenutzers die Freischaltung sofort anstoßen. Erst ab nachgewiesener Nutzbarkeit den Mehrpreis anteilig für den Rest der Periode berechnen.

Die gemeinsame Abrechnungslogik der Medienpakete wiederverwenden. Vor einer automatischen Wiederholung den tatsächlichen Anbieterstand abgleichen. Doppelbuchungen abfangen. Im Portal beantragte und verfügbare Größe sowie Bearbeitungsstand zeigen. MIA informiert über Erfolg oder Fehlschlag.

Den vorhandenen Abrechnungsstichtag beibehalten. Eine bestätigte Erweiterung von 25 auf 50 GB bei 15 von 30 verbleibenden Tagen ergibt rechnerisch 2,99 € × 15 / 30 = 1,495 € vor Rundung. Das Beispiel greift der späteren Rundungsentscheidung nicht vor.

Bei Fehlschlag keine Berechnung. Für den Wechsel von 50 auf 100 GB beträgt der monatliche Unterschied 7,99 € − 2,99 € = 5,00 €. Die gemeinsame Logik vermischt keine Kontingente.

**Offener Nachweis.** P11 bis P11C klären Rundung, Zeitgrenzen, Sonderperioden und Neuzuordnung. Statusabgleich, Wiederholungsgrenzen und Kosten bei verzögerter Bestätigung nachweisen.

---

## P8B.6 · Kostenlose Aliasse und eigene Postfächer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-6-001](../decisions/REGISTER.md#dec-p8b-6-001) · **PF-P8B-06** · **GEPLANT**

Ein Alias ist eine kostenlose zusätzliche Empfangsadresse eines bestehenden Postfachs. Ziel sind unbegrenzt viele kostenlose Aliasse, soweit die Anbieterbedingungen dies zulassen.

Im Portal und über MIA verwalten. MIA fragt zuerst, ob ein gemeinsamer Eingang genügt. Bei verschiedenen Mitarbeitenden oder vertraulichen Inhalten ein separates Postfach empfehlen und vor der Buchung dessen Preis zeigen.

Der Alias hat weder eigenen Speicher noch eigene Anmeldung. Versand unter dem Alias ist ein Ziel unter Anbietervorbehalt. Einrichtung und Aliasse sind im Preis enthalten.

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

**Offener Nachweis.** Erkennung tatsächlich unversorgter Domains und Abgrenzung externer Mailabhängigkeiten vor Einrichtung prüfen. Eine spätere Neubewertung begründet keine Freigabe.

---

## P8B.14 · Zugriff über Smartphone und Computer

**BESCHLOSSEN (Konzept)** · [DEC-P8B-14-001](../decisions/REGISTER.md#dec-p8b-14-001) · **PF-P8B-14** · **GEPLANT**

Zum Start nutzen Kunden bestehende E-Mail-Apps auf dem Smartphone und E-Mail-Programme auf dem Computer. Webmail bleibt als mögliche spätere Erweiterung offen.

Einrichtungsanleitungen und nötige Serverangaben gerätespezifisch bereitstellen. MIA begleitet die Einrichtung ohne Zugriff auf Passwörter oder Nachrichten. Für den Postfachzugriff ist kein kostenpflichtiger Portalbenutzer erforderlich.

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

Kein Zugriff auf Passwörter, E-Mail-Inhalte, Anhänge oder lokale Einstellungen. MIA steuert keine Endgeräte fern. Unauffällige Statuswerte beweisen weder die Zustellung einer Nachricht noch eine falsche Geräteeinstellung. Keine zusätzlichen Rechte und kein automatischer Eingriff allein durch die Diagnose.

**Offener Nachweis.** Für jeden Dienst verfügbare und aktuelle Statusdaten, sichere Begrenzung auf berechtigte Nutzer, inhaltsfreie Fehlerangaben, freigegebene Geräteanleitungen sowie Verhalten bei unvollständigen oder widersprüchlichen Signalen prüfen.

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
