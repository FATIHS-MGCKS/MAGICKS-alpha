# MAGICKS · P8B · MAGICKS Mail

**Planungsstand 01.01.2027** · P8B.1–P8B.15 beschlossen (Konzept) · Zwischenstand zur Owner-Prüfung · P8B bleibt offen.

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

---

## P8B.1 · Ein externer Anbieter für MAGICKS Mail

**BESCHLOSSEN (Konzept)** · [DEC-P8B-1-001](../decisions/REGISTER.md#dec-p8b-1-001) · **PF-P8B-01** · **GEPLANT**

Zum Marktstart verwaltet MAGICKS genau einen externen Postfachdienst über ein eigenes E-Mail-Gateway. Openprovider ist der bevorzugte Prüfkandidat, Qboxmail die erste Alternative. OVHcloud dient dem Preisvergleich.

Das monatlich kündbare Zusatzprodukt tritt unter der Marke MAGICKS auf. Das Kundenportal zeigt Bestellung, Freischaltung, tatsächlichen Zustand und Kosten. Domainregistrar und Postfachdienst dürfen verschieden sein. Beim Anbieter prüfen, was wirklich aktiv ist.

Die Reihenfolge ist beschlossen. Auswahl und Beschaffung bleiben offen. Plattformmails mit Resend als Vorzugsrichtung und Kontaktformulare haben eigene Versandwege. Der Markenauftritt setzt kein eigenes Webmail voraus.

**Offener Nachweis.** Reseller-Rechte, Vertrags- und Einkaufskonditionen, API, Anbieterstatus, Betrieb mit fremdem Registrar, Zustellgrenzen, Support, Datenschutz und sichere Beendigung nachweisen. Auch Export und Wiederherstellung einzelner Postfächer prüfen.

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

**Offener Nachweis.** Abhängigkeiten außerhalb von MAGICKS sind nicht vollständig erkennbar. Ersatzwege bei alleiniger Wiederherstellungsadresse, Fristen, Sperren, Widerruf, Export und automatische Verlängerung beim Anbieter klären.

---

## P8B.10 · Mail nach Ende der Website weiterführen

**BESCHLOSSEN (Konzept)** · [DEC-P8B-10-001](../decisions/REGISTER.md#dec-p8b-10-001) · **PF-P8B-10** · **GEPLANT**

MAGICKS Mail ist technisch und vertraglich eigenständig. Bei Website-Pause, Kündigung, Ablöse oder Hostingwechsel kann Mail weiterlaufen, sofern Domain und Mailrouting gesichert sind.

Bei einer Inklusivdomain die ausdrücklich kostenpflichtig gewählte Weiterführung oder den Transfer mit gesichertem Mailrouting anbieten. Bestehende Laufzeiten beachten. Vor Transfer DNS prüfen. Bei geplanter Domainaufgabe Folgen für jede betroffene Adresse klären.

Die notwendige Überbrückung der enthaltenen Standarddomain bis zum bezahlten Website-Ende bleibt nach [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) bei MAGICKS. Die gesonderte Auswahl für die Zeit danach verändert weder die Domaininhaberschaft noch die bisherige bezahlte Laufzeit. Beim Auslaufen ist die Erreichbarkeit unter der alten Adresse gefährdet.

Für weiterlaufende Verträge bleibt ein kostenloser, eingeschränkter Portalzugang mit Mail, gegebenenfalls Domains, Rechnungen, Zahlungsmethoden, Verträgen, MIA und erneuter Website-Buchung. Website-Rechte und private Chats bleiben abgegrenzt.

**Offener Nachweis.** Zuständiger Hauptbenutzer und sichere Vertretung nach Website-Ende, mehrere Websites, getrennte Abrechnung, ungeklärte Domainversorgung und Zustellbarkeit beim Transfer nachweisen.

---

## P8B.11 · Vertriebsstart und spätere Einzelvermarktung

**BESCHLOSSEN (Konzept)** · [DEC-P8B-11-001](../decisions/REGISTER.md#dec-p8b-11-001) · **PF-P8B-11** · **GEPLANT**

Zum Marktstart kann der Kunde MAGICKS Mail mit einer Website oder später zu einer bestehenden Website buchen. Reine Mail-Neukunden können zunächst keinen Vertrag abschließen.

Bestehende Mailkunden dürfen nach Website-Ende weitere Postfächer und Speicher buchen. Eigenständige Registrierung, Domainregistrierung oder Verbindung, Mailverwaltung und MIA mit späterem Website-Angebot als Erweiterung vorsehen. Der Master Admin soll diesen Vertrieb zentral freischalten können.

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
