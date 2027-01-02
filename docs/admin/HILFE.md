# Master Admin · Hilfe & Entscheidungen (Entwurf)

**Stand:** P0B–P7.20 dokumentiert · **P7A** abgeschlossen · **P7B.1–P7B.27** · **P8.1–P8.124** fachlich abgeschlossen · **P8B.1–P8B.80** fachlich abgeschlossen (Konzept) · **2027-01-02** · zur Owner-Prüfung
**Ziel (Produkt):** Durchsuchbare, kontextbezogene Hilfe im **Master Admin** ([P10](../MASTERPLAN.md) — integrierte Hilfe; **SPÄTER** vollständige Produktsuche/Kontext).
Dieses Dokument ist der **erste verständliche Entwurf** für Menschen und Agenten — **keine UI**.

Verknüpfte Beschlüsse: [REGISTER.md](../decisions/REGISTER.md)

---

## Lesen vor Entscheidungen

1. Wirksame **Vertragsversion** der Website (Pricebook, Add-ons, Sonderkonditionen)
2. **Status** Vorschau / Bestellung / Veröffentlichung / Pause / Kündigung
3. Register-Einträge zu Akquise ([DEC-P4-7-001](../decisions/REGISTER.md#dec-p4-7-001)), Mietbeginn ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)), QA ([DEC-P4-11-001](../decisions/REGISTER.md#dec-p4-11-001)), Versionen ([DEC-P4-12-001](../decisions/REGISTER.md#dec-p4-12-001)), Ablöse ([DEC-P4-13-001](../decisions/REGISTER.md#dec-p4-13-001))
4. Querschnitt: [GRUNDLAGEN.md](../foundation/GRUNDLAGEN.md) (Budget P0B.13, Pause vs. Kündigung, Portalbenutzer P2.12)

---

## Vorschau & Verifizierung

### Fall: Interessent will sofort ein Bild ohne Anmeldung

**Regel:** **BESCHLOSSEN** — keine Generierung vor Registrierung und E-Mail-Verifizierung ([P4.7.1](../concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).

**Admin:** Freigabeprozess prüfen; keine manuelle Umgehung ohne Owner-Ausnahme dokumentieren.

### Fall: Gründer ohne Register-Eintrag

**Regel:** Gründer-Ausnahme — Verifizierung + plausible Idee + Schutzchecks **reichen**; kein erzwungener Firmenname/Postfach/Dokument.

**Bei Unplausibilität:** Rückfrage; anhaltend unplausibel → **Stopp**, keine Kosten für KI-Generierung.

### Fall: Bestehendes Unternehmen — „falscher“ Treffer

**Regel:** Treffer allein ≠ Vertretungsbefugnis. Berechtigung klären.

**Admin:** Status „Berechtigung offen“ — keine Bildgenerierung freigeben.

### Fall: Vorschau-Link läuft ab (14 Tage)

**Regel:** Vorschau zeitlich begrenzt, nicht indexiert.

**OFFEN:** Verlängerung — nur nach Owner-Policy; nicht automatisch unbegrenzt verlängern.

### Fall: Zwei Korrekturrunden verbraucht

**Regel:** Zwei **gebündelte** Bildkorrekturrunden (Akquise). Keine unbegrenzten Neuentwürfe.

**Optionen für Kunden:** Vorhandenen Entwurf bei Bestellung nutzen; keine kostenpflichtigen Vorschaukorrekturen (alt P3.9 — ersetzt).

---

## Bestellung, Zahlung, Mietbeginn

### Fall: Kunde hat bestellt — wann darf gebaut werden?

**Regel:** Programmierung erst nach **verbindlicher Bestellung** und erfolgreicher **Prüfung des hinterlegten Zahlungsmittels**.

**Wichtig:** Das ist **nicht** die Belastung der Website-Miete. Die Miete beginnt erst nach Live-Veröffentlichung auf der Kundendomain ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)).

**Admin:** Bestellstatus und Zahlungsmittel-Prüfung vor Freigabe „Build starten“.

### Fall: Logo abgenommen, Domain/HTTPS noch nicht live

**Regel:** Logo kann **unabhängig** fällig werden; **Website-Miete** startet erst mit erfolgreicher Veröffentlichung auf **Kundendomain** ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)).

**Admin:** Abrechnungsereignisse getrennt im Pricebook prüfen.

### Fall: Erstveröffentlichung — HTTPS- oder Funktionsfehler

**Regel** ([P3.12](../concept/P3-Kundenreise.md#p312--veröffentlichung-und-übergabe), Prüffall PF-06):

- Vor Veröffentlichung wurde der **vorherige Stand gesichert**.
- Bei **kritischen Fehlern** nach Go-Live: **Rollback** auf den letzten funktionsfähigen Stand, sofern vorhanden, **oder** Veröffentlichung stoppen und beheben — **danach erneut prüfen**.
- **Fehlgeschlagene Erstveröffentlichung** → **keine** Mietperiode. Spätere erfolgreiche Updates starten **keinen** neuen „ersten“ Abrechnungsbeginn.

**Admin:** Keine erste Mietperiode manuell auslösen.

### Fall: Doppelte „Veröffentlichung erfolgreich“-Meldung

**Regel:** Genau **eine** erste Mietperiode (PF-07).

**Admin:** Duplikat in Abrechnungslog prüfen und korrigieren (Prozess **OFFEN** in P11).

### Vorschau-Subdomain

**Regel:** Nur Vorschau — **keine** Miete ([P3.11](../concept/P3-Kundenreise.md#p311--domain-und-einrichtung)).

---

## Tarifgrenzen & Freigaben

### Fall: Seitenlimit erreicht (z. B. BUSINESS 5 Seiten, Kunde will 6.)

**Regel:** Agent zeigt Add-on-Optionen mit Preis; **ohne Zustimmung** keine neuen Rechte/Kosten ([P2.11](../concept/P2-Pricebook.md#p211--master-admin-und-pricebook)).

**Admin:** Pricebook-Version und wirksame Vertragsgrenzen vergleichen.

### Fall: Altvertrag vs. neues Angebot

**Regel:** Bestandsverträge ändern sich nicht durch Neukunden-Preise; Migration nur gezielt und zulässig.

### Fall: Pause aktiv

**Regel:** Keine kostenpflichtigen Inhaltsänderungen durch Agenten; Portal zeigt Pausenmodus (aus/Pauseseite/Saison).

**Admin:** KI-Budget für inhaltliche Jobs blockiert.

---

## Gebühren, Pause, Kündigung, Ablöse

| Thema | Kurzregel | Referenz |
| --- | --- | --- |
| **Pause** | 9,90 €/Monat Startwert; Domain/SSL/Stand/Portal bleiben; **kein** Ersatz für Kündigung | P2.8 |
| **Kündigung** | Nach Vertragsende Website offline; **90 Tage Wiederherstellung** (keine Kündigungsfrist!) | P1.7 |
| **Ablöse** | Feste Preise P2.1; Mietdauer senkt Preis nicht auto; Domain/Eigeninhalte auch ohne Kauf | P2.9, P1.6 |
| Jahreszahlung | Wirkung Kündigung/Pause auf Vorauszahlung **OFFEN** | OQ-20 |

### Fall: Kunde verwechselt Pause und Kündigung

**Pause:** laufender Vertrag mit reduzierter Gebühr — Projekt bleibt erhalten, keine aktive Website-Bearbeitung.

**Kündigung:** Vertragsende → **90 Tage** Reaktivierung oder Ablöse ab **Vertragsende**, danach Löschung geplant.

### Fall: Domain-Verlängerung vs. neu registrieren

**Regel:** Erstbestellung und **jährliche Verlängerung** werden intern **kostentechnisch getrennt** geprüft und kalkuliert (P3.11).

**Regel:** Die im Mietpaket **enthaltene Standarddomain** wird dem Kunden **nicht zusätzlich** berechnet. Weitere Kosten nur gemäß Pricebook und nach **Kundenbestätigung**.

Preis- oder Verfügbarkeitsänderung → **erneute Kundenbestätigung**.

### Fall: Wiederherstellung einer älteren Veröffentlichung (aktives Abo)

**Regel:** Innerhalb der tariflichen Historie (ONE 7 / BUSINESS 30 / PRO 90 Tage) — vollständige Wiederherstellung **inklusive**, **ohne** Änderungskontingent; Ergebnis = neue **rücknehmbare** Version. Operative Daten (Kontaktanfragen, Vertrag, Domain, externe Katalogstände) bleiben ([DEC-P4-12-001](../decisions/REGISTER.md#dec-p4-12-001), [P4.12](../concept/P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung)).

**Abgrenzung:** 90-Tage-Fenster **nach Kündigung** betrifft **Projektstand/Ablöse** — **nicht** die aktive Versionshistorie verlängern.

### Fall: Ablöse und Export

**Regel:** Vor Kauf Abhängigkeiten und fortbestehende Funktionen offenlegen; nach Zahlung statischer Export und geschützte Übergabe ([DEC-P4-13-001](../decisions/REGISTER.md#dec-p4-13-001), [P4.13](../concept/P4-Website-Engine.md#p413--ablöse-und-portabilität)). Formulare/Live-Kataloge: Anschlussbedarf ausweisen (**OFFEN** OQ-16).

### Fall: Zusätzlicher Portalbenutzer oder Mail-Postfach

**Regel:** Zusatzbenutzer Website **1,99 €** netto/Monat anteilig ab Aktivierung nach vorheriger Kostenbestätigung des Hauptbenutzers ([P2.12](../concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail)). Mail-Produkt getrennt (9,99 € / 4,99 €) — [P8B](../MASTERPLAN.md#p8b--magicks-mail-fachlich-abgeschlossen). Website-Pause: Mail kann weiterlaufen.

## MAGICKS Mail im Kundenportal und im Master Admin

Geplanter Hilfetext für [P8B.1–P8B.80](../concept/P8B-MAGICKS-Mail.md). Die Bedienung ist noch nicht umgesetzt. MIA verwendet für Kunden nur freigegebene Kundenhilfe.

### Welche Adresse brauche ich?

Für mehrere Adressen im selben Eingang genügt ein kostenloser Alias. Für einen vertraulichen Eingang mit eigener Anmeldung wähle ein Postfach. Das erste kostet 9,99 €, jedes weitere derselben Domain 4,99 € netto im Monat. Einrichtung und 25 GB je Postfach sind enthalten. Vor einer Umwandlung siehst du die neue Zustellung und den Preis. Alte Nachrichten wechseln nicht automatisch den Empfänger. Einzelheiten stehen in [P8B.6](../concept/P8B-MAGICKS-Mail.md#p8b6--kostenlose-aliasse-und-eigene-postfächer) bis [P8B.8](../concept/P8B-MAGICKS-Mail.md#p8b8--ein-postfach-in-einen-alias-umwandeln).

### Wie richte ich mein Postfach ein?

Der Hauptbenutzer übergibt dir einen geschützten Link. Er gilt einmal für 24 Stunden. Ist er abgelaufen oder widerrufen, bitte den Hauptbenutzer um einen neuen Link. Lege dein Passwort selbst fest. Teile es weder im Chat noch per E-Mail. Folge der Anleitung für dein Smartphone oder dein E-Mail-Programm am Computer. Du brauchst keinen bezahlten Portalplatz. Der Hauptbenutzer kann den Einrichtungsstand sehen und den Link widerrufen oder neu erstellen. Siehe [P8B.14](../concept/P8B-MAGICKS-Mail.md#p8b14--zugriff-über-smartphone-und-computer) und [P8B.15](../concept/P8B-MAGICKS-Mail.md#p8b15--geschützte-übergabe-eines-neuen-postfachs).

### Was passiert bei knappem Speicher?

Prüfe die tatsächliche Belegung im Portal. Bei 80, 90, 95 und 100 % gibt es abgestufte Hinweise. Du kannst Platz schaffen oder nach Kostenbestätigung auf 50 GB für 2,99 € oder 100 GB für 7,99 € zusätzlich im Monat erweitern. Alle Preise sind netto. Der anteilige Aufpreis zählt ab Freischaltung. Die gebuchte Größe und den Bearbeitungsstand getrennt prüfen. Bleibt die Freischaltung aus, keine zweite Buchung auslösen.

Eine kleinere Größe gilt regulär zum Periodenende. Prüfe vorab, ob die Nachrichten hineinpassen. MAGICKS erinnert sieben Tage und einen Tag vorher. Bei Überschreitung ist einmalig eine kostenlose Frist von 30 Tagen vorgesehen, sofern technisch möglich. Bei weiterhin zu viel belegtem Speicher hilft der Support. Keine automatische Löschung oder ungefragte Verlängerung. Siehe [P8B.2](../concept/P8B-MAGICKS-Mail.md#p8b2--speicherstufen-je-postfach) bis [P8B.5](../concept/P8B-MAGICKS-Mail.md#p8b5--freischaltung-und-abrechnung-einer-erweiterung).

### Wie kann ich kündigen?

Prüfe zuerst, wo die Adresse verwendet wird. Ersetze bei Bedarf Formularziele und Kontaktangaben mit den vorgesehenen Freigaben. Ordne Aliasse neu zu oder gib sie ausdrücklich auf. Sichere benötigte Nachrichten über den geschützten Export, soweit du dazu berechtigt bist. Nur der Hauptbenutzer kann nach erneuter starker Bestätigung kündigen. Ein Widerruf ist bis zum Wirksamwerden möglich. Eine frühere Zugangssperre kannst du getrennt veranlassen. Siehe [P8B.9](../concept/P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen).

### Was bleibt beim Websitewechsel?

Dein bestehender Maildienst bleibt erhalten. Der Websitewechsel beinhaltet keinen Umzugsservice für E-Mails. Bei gesicherter Domain und Zustellung kann MAGICKS Mail auch nach dem Ende deiner Website weiterlaufen. Die eingeschränkte Verwaltung bleibt kostenlos. Die Weiterführung einer Inklusivdomain gegen Entgelt erfordert deine ausdrückliche Wahl. Siehe [P8B.10](../concept/P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen) bis [P8B.13](../concept/P8B-MAGICKS-Mail.md#p8b13--marktstart-ohne-mailumzug).

### Wann beginnt die Abrechnung?

Bei mehreren Postfächern siehst du vor der Bestätigung den Gesamtpreis und die Kosten bei teilweiser Einrichtung. Du bezahlst je Postfach ab der nutzbaren Bereitstellung mit Einrichtungslink. Der Grundpreis gilt einmal pro Domain. Bis zur Bereitstellung kannst du das betreffende Postfach kostenlos stornieren. Zeigt das Portal eine Verzögerung, öffne den bestehenden Auftrag. Eine zweite Bestellung ist unnötig.

### Kann ich eine Adresse ändern oder wiederverwenden?

Bei einer Namensänderung kann der Hauptbenutzer die Adresse innerhalb derselben Domain nach erneuter Bestätigung kostenlos ändern. Auf Wunsch bleibt die bisherige Adresse als Alias erhalten. Eine neu vergebene frühere Adresse hat keinen alten Postfachinhalt. Prüfe, wer noch dorthin schreibt und wo die Adresse zur Kontowiederherstellung dient. Bei einem Personalwechsel kümmert sich dein Unternehmen selbst um die Zugangsdaten.

### Wie erreiche ich mein Postfach bei Problemen?

Nutze für Passwortänderungen und Rücksetzungen den vorgesehenen Weg des Mailanbieters. MIA erklärt dir die Schritte. Das Unternehmen benötigt eine verifizierte, unabhängige E-Mail-Adresse für kritische Warnungen. Eine geeignete Registrierungsadresse genügt. Bei einer Sperre prüfe den Hinweis im Portal, sichere deinen Zugang und überprüfe deine Geräte. Der Support hilft bei der Klärung mit dem Anbieter.

### Was ist im Preis enthalten?

Spam- und Virenschutz sind enthalten. Schau bei fehlenden E-Mails auch im Spamordner nach. Für gelöschte E-Mails prüfe zuerst den Papierkorb. Weitere Möglichkeiten hängen vom Anbieter und seinen Fristen ab. Das Postfach dient der normalen Geschäftskorrespondenz. Versandgrenzen erfährst du vor der Buchung. Newsletter und Massenversand sind ausgeschlossen.

### Wer kümmert sich nach dem Website-Ende um meine E-Mails?

Wenn Domain und Mailzustellung gesichert sind, kann dein Mailvertrag weiterlaufen. Der Hauptbenutzer, der die Buchung für die Website vorgenommen hat, behält den eingeschränkten Portalzugang kostenlos, bis die Zuständigkeit wirksam übertragen wird. Eine andere Website deines Unternehmens gibt dir keinen automatischen Zugriff auf diesen Vertrag.

### Ab wann habe ich 30 Tage Zeit?

| Was ist passiert? | Wie geht es weiter? |
| --- | --- |
| Du hast nur die Website gekündigt. | Prüfe die Wahl für deine Domain. Die Kündigung allein startet keine Rettungsfrist für dein Postfach. |
| Du hast die Domain nachweislich verloren. | Ab diesem Zeitpunkt ruhen die Gebühren für die betroffenen Postfächer und Speichererweiterungen. Du hast 30 Tage zur Rettung. Bei Rückgewinnung beginnen die Gebühren erst wieder, wenn das bestätigte Postfach nutzbar ist. |
| Du hast ein Postfach regulär gekündigt. | Am bezahlten Ende stoppen für dieses Postfach Versand und Empfang. Ab dann hast du 30 Tage für den kostenlosen Export oder eine ausdrücklich bestätigte kostenpflichtige Reaktivierung. |

Bei Domainverlust erinnern wir sieben Tage und 24 Stunden vor Fristablauf, bei regulärer Kündigung sieben Tage und 24 Stunden vor der vorgesehenen Löschung. Ein berechtigter, rechtzeitig beantragter Export oder eine Wiederherstellung bleibt bis zum Abschluss geschützt. Eine erneute Anfrage startet keine weiteren 30 Tage.

### Kann ich alte Nachrichten sichern und die Adresse neu verwenden?

Du kannst dein eigenes Postfach mit Ordnern und Anhängen kostenlos exportieren. MIA erklärt dir den passenden Weg im Mailprogramm oder über den Postfachanbieter. Während der Rettungsfrist musst du dich dafür erneut ausweisen. Die Vertragsverwaltung allein erlaubt keinen Export fremder Postfächer.

Der Hauptbenutzer kann nach erneuter starker Bestätigung das alte Postfach für Berechtigte reaktivieren, ein neues leeres Postfach buchen oder die Adresse als kostenlosen Alias für ein vorhandenes Postfach nutzen. Bei Neuvergabe bleiben die bisherigen Daten getrennt. Falls der Anbieter das noch nicht sicher gewährleisten kann, musst du die Freigabe abwarten.

Auch nach dem Ende des letzten Postfachs kannst du als Bestandskunde während der 30 Tage im eingeschränkten Portal zurückkehren oder neu buchen. Danach brauchst du zum Marktstart für eine neue Mailbuchung wieder eine Website, sofern kein Mailvertrag mehr besteht. Andere Domainverträge bleiben bestehen.

### Wer erhält eine Warnung?

Bei einer Störung wird der zuständige Hauptbenutzer informiert. Bei kritischen Ereignissen erhält der gemeinsame Notfallkontakt eine zusammengefasste Warnung. Ist die Adresse dauerhaft nicht erreichbar, erscheint im Portal ein Hinweis. Der Hauptbenutzer der ersten Mailbuchung oder sein bestätigter Nachfolger kann die Adresse nach erneuter starker Bestätigung ändern. Die neue Adresse muss verifiziert werden.

### Wie prüfe ich die Mail-Einstellungen?

Verwaltet MAGICKS die DNS-Einträge deiner Domain, richten wir sie im freigegebenen Umfang ein. Bei externer Verwaltung zeigen wir dir die benötigten Werte zum Kopieren und prüfen anschließend die veröffentlichten Einträge. Die laufende Prüfung ist kostenlos. Bei einer von dir vorgenommenen Änderung erklären wir die Auswirkung und holen vor einer Korrektur deine Bestätigung ein.

Wenn zum Beispiel Outlook auf dem iPhone keine E-Mails anzeigt, nenne MIA dein Gerät, das Programm und ob Versand oder Empfang betroffen ist. MIA kann die verfügbaren technischen Meldungen prüfen und dich durch die Einstellungen führen. MIA kann dein Gerät nicht auslesen. Teile keine Passwörter oder E-Mail-Inhalte.

### Bekomme ich Hilfe ohne Zugang zur Website?

Ja. Die Mailhilfe ist im Preis enthalten. MIA erklärt dir die Einrichtung auf dem Smartphone oder Computer. Für Auskünfte über dein Postfach prüfen wir zuerst, ob du es nutzen darfst. Du brauchst dafür keinen zusätzlichen Website-Platz. MIA kann dein Gerät weder fernsteuern noch reparieren.

Wenn das Problem offen bleibt, übergibt MIA die technischen Prüfergebnisse zur Klärung. Du kannst den Stand deines Falls im geschützten Bereich verfolgen. Private Chatpassagen, E-Mail-Inhalte und Passwörter gehören nicht in diesen Vorgang.

### Kann ich selbst mehr Speicher anfragen?

Ja. Lass MIA zuerst prüfen, wie viel Platz du noch hast und was du kostenlos aufräumen kannst. Wenn etwa 24,3 von 25 GB belegt sind, kannst du insgesamt 50 GB anfragen. In der aktuellen Preisstaffel kosten sie monatlich 2,99 € netto mehr. Maßgeblich ist der Preis für deinen Vertrag. Der zuständige Hauptbenutzer erhält deine Anfrage per E-Mail und im Portal. Erst nach seiner Zustimmung und ab nutzbarer Erweiterung fallen anteilige Kosten an.

Ist dein Postfach voll, können Nachrichten abgewiesen werden. Auch wenn wieder Platz frei ist, sind frühere Nachrichten möglicherweise ausgeblieben. Bitte bei wichtigen Nachrichten um erneuten Versand.

### Was passiert mit Anfragen über mein Kontaktformular?

Bei 95 Prozent Belegung eines erkannten Empfängerpostfachs warnen wir vor möglichen Ausfällen. Bei 100 Prozent prüfen wir zusätzlich, ob die Zustellung fehlgeschlagen ist. Für diesen Fall kannst du eine zweite Adresse bestätigen und ausdrücklich freigeben. Wähle möglichst ein unabhängiges Postfach. Ein Alias, der im selben vollen Postfach landet, hilft dir nicht.

Die Ersatzadresse kommt nur bei bestätigtem Fehlschlag infrage und solange die Anfrage noch vorliegt. Nach der Übergabe an den Maildienst löschen wir den Text, ohne Übergabe spätestens nach der vorgesehenen Frist von 72 Stunden ab Eingang. Wenn künftig jemand anderes die Anfragen empfängt, muss der betroffene Weg neu geprüft und freigegeben werden.

### Wie organisiere ich meine Urlaubsvertretung?

Wenn dein Mailanbieter die Funktion unterstützt, kannst du eine kostenlose Abwesenheitsnotiz mit Beginn und Ende einrichten. MIA kann dir einen Text vorschlagen. Prüfe die Vorschau und bestätige sie. Die Notiz endet automatisch. Deine Vertretung erhält dadurch keine Kopien.

Für Kopien neuer Nachrichten brauchst du eine eigene Weiterleitung. Sofern verfügbar, kannst du sie kostenlos für einen Zeitraum oder dauerhaft einrichten. Wähle eine geprüfte Adresse derselben Unternehmensdomain und bestätige deine Identität erneut. Die Originale bleiben bei dir. Nur du kannst die Weiterleitung für dein Postfach einrichten. Du kannst sie jederzeit abschalten. Wechselt die Person hinter dem Ziel, setzen wir die von uns verwaltete Regel aus und informieren dich. Für den Neustart musst du das geprüfte Ziel erneut bestätigen.

Je nach Anbieter kann MIA die freigegebene Änderung nach deiner Bestätigung ausführen oder dir die Schritte beim Anbieter erklären. MIA hat keinen Zugriff auf lokale Regeln in Outlook.

### Wie erfahre ich von einer Preisänderung?

Für alle MAGICKS-Produkte gilt derselbe Ablauf. Wenn dein bestehender Vertrag teurer werden soll, informieren wir dich mindestens 60 Tage vorher per E-Mail und im Kundenportal. Du siehst den Grund, die bisherigen und die neuen Kosten, die monatliche Differenz und den geplanten Beginn. 14 Tage vor der Umstellung erinnern wir dich. Im Portal findest du deine Möglichkeiten zur Kündigung und gegebenenfalls zur Zustimmung.

Mehrere Änderungen fassen wir für dein Unternehmen und deine Vertragszuständigkeit zusammen. Du siehst die monatliche und jährliche Differenz und kannst jede Position mit ihrem eigenen Termin prüfen. MIA erklärt dir, wie sich Bestellungen oder Kündigungen während dieser Zeit auswirken.

### Was passiert, wenn mich die Ankündigung nicht erreicht?

Bei einem vorübergehenden Problem versuchen wir es erneut. Wenn deine Vertragsadresse dauerhaft nicht erreichbar ist, zeigt das Portal eine Warnung. MIA hilft dir, die Adresse zu aktualisieren. An den unabhängigen Notfallkontakt geht nur ein Hinweis auf das Erreichbarkeitsproblem. Die 60 Tage laufen ab der nachgewiesenen erneuten Benachrichtigung neu.

### Was ist, wenn ich den höheren Preis ablehne?

Dein bisheriger Vertrag gilt zunächst weiter. Das gilt auch, wenn eine erforderliche Zustimmung fehlt. MIA erklärt dir mögliche Alternativen und wie du einzelne Zusatzleistungen kündigen kannst. Wir berechnen den höheren Preis frühestens zum nächsten regulären Abrechnungsbeginn nach Ablauf der Frist, sobald alle Voraussetzungen erfüllt sind. Eine bereits bezahlte Jahresperiode bleibt geschützt.

Sinkt der reguläre Preis für denselben Leistungsumfang dauerhaft, erhältst du den günstigeren Preis automatisch ab der nächsten regulären Periode. Wir informieren dich per E-Mail und im Portal. Günstigere Sonderkonditionen bleiben bestehen. Befristete Aktionen sind ausgenommen.

### Warum ändert sich nach einer Kündigung der Preis eines anderen Postfachs?

Je Unternehmensdomain trägt ein aktives Postfach den Grundpreis. Kündigst du dieses Postfach, übernimmt das am längsten durchgehend aktive verbleibende Postfach den Grundpreis erst zum Vertragsende. Bei gleicher Aktivierungszeit zählt die ursprüngliche Bestellreihenfolge. MIA zeigt dir das Ergebnis vor deiner Bestätigung.

Beispiel mit den aktuellen monatlichen Nettopreisen ohne Zusatzspeicher. Drei Postfächer kosten 19,97 €. Nach einer Kündigung kosten die beiden übrigen zusammen 14,98 €. Widerrufst du rechtzeitig, bleibt die alte Reihenfolge bestehen. Reaktivierst du das frühere Postfach erst nach dem Ende innerhalb der Rettungsfrist, kostet es bei einem weiteren aktiven Postfach derselben Domain 4,99 € im Monat. Ohne anderes aktives Postfach sind es 9,99 €. Du bestätigst die Kosten vorab. Für die inaktive Zeit zahlst du nichts.

### Wie ändere ich mehrere Postfächer auf einmal?

Als zuständiger Hauptbenutzer kannst du mehrere Postfächer bestellen oder kündigen. Du kannst auch ihren Speicher gemeinsam anpassen. MIA hilft bei der Auswahl. Du siehst die Kosten, Termine und betroffenen Verwendungen vor deiner gemeinsamen Bestätigung. Bei Kündigungen bestätigst du deine Identität erneut. Jede einzelne Kündigung kannst du bis zu ihrem Wirksamwerden widerrufen. Danach gilt die 30-tägige Rettungsfrist je Postfach.

Du kannst auf Wunsch prüfen lassen, welcher Speicher je Postfach ausreicht. Bei einer Verkleinerung bleibt das Postfach bestehen. Wir prüfen die Belegung vor dem Wechsel erneut. Falls der Platz knapp wird, löschen wir keine E-Mails für dich.

Im Portal siehst du, was bereits erledigt ist. Sind acht von zehn bestellten Postfächern bereit, kannst du diese acht nutzen. Die zwei offenen Postfächer kosten bis zur Bereitstellung nichts. MIA erklärt dir die nächsten Schritte. Am Ende erhältst du eine gemeinsame Übersicht.

### Brauche ich ein Postfach von MAGICKS für meine Website?

Nein. Die Nachrichten zur Website und die Zustellung von Kontaktanfragen funktionieren unabhängig von einem gebuchten Kundenpostfach. Dein vorhandener Maildienst bleibt bei einer Website-Anbindung geschützt. MAGICKS Mail erhältst du als Zusatzprodukt, sobald es für den Verkauf freigegeben ist.

### Wer erhält eine Antwort auf eine Kontaktanfrage?

Wenn du auf die weitergeleitete Anfrage antwortest, geht deine Antwort an die vom Besucher angegebene Adresse. Antwortet ein Besucher auf die optionale Eingangsbestätigung, geht die Antwort an dein Unternehmen. Eine eigene, verifizierte Versanddomain ist optional.

### Was passiert bei einem dauerhaften Ausfall des Postfachdienstes?

MAGICKS informiert dich über bekannte Auswirkungen und die nächsten Schritte. Falls ein interner Wechsel nötig wird, prüfen wir nach der Umstellung den Versand, den Empfang und die verfügbaren Daten getrennt. Auch wenn neue Nachrichten wieder ankommen, können ältere Nachrichten noch fehlen. Ohne Zugriff auf den bisherigen Datenbestand können wir die vollständige Wiederherstellung nicht zusichern.

### Interne Prüfung vor einer Freigabe

Im Master Admin Preise und Speicherstufen aus [P2.12](../concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) mit der Vertragsversion abgleichen. Eine Preisänderung ersetzt keine Kostenbestätigung. Bei unklarer Buchung zuerst den wirklichen Anbieterstatus prüfen. Eine Sperre oder einen Widerruf nicht allein aus einer erfolgreichen Anfrage ableiten. Keine Passwörter oder Nachrichteninhalte zur Fehlersuche anfordern. Bei einem Konflikt die [offenen Nachweise](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) einbeziehen.

Der erstmalige Verkauf an reine Mail-Neukunden bleibt zum Start deaktiviert. Eine spätere zentrale Freigabe nach [P8B.11](../concept/P8B-MAGICKS-Mail.md#p8b11--vertriebsstart-und-spätere-einzelvermarktung) betrifft die Neuaufnahme. Bereits laufende Verträge dürfen auch bei ausgeschaltetem Einzelvertrieb erweitert werden.

Bei Sperren [P8B.26](../concept/P8B-MAGICKS-Mail.md#p8b26--gesperrte-oder-kompromittierte-postfächer) beachten. Den Notfallkontakt nach [P8B.27](../concept/P8B-MAGICKS-Mail.md#p8b27--unabhängige-notfallkontaktadresse) nur zur Benachrichtigung nutzen. Bei Ausfällen nach [P8B.28](../concept/P8B-MAGICKS-Mail.md#p8b28--ausfall-des-mailanbieters) Verwaltung, Versand und Empfang gesondert beurteilen. Erst nach geprüfter Wiederherstellung entwarnen. Nach [P8B.29](../concept/P8B-MAGICKS-Mail.md#p8b29--datensicherung-und-wiederherstellung-von-e-mails) den Pflichtnachweis für technische Sicherung und Wiederanlauf getrennt von optionalen Einzelabrufen führen.

Unter **Masterdaten → E-Mail-Gateway** nach [P8B.30](../concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) die Bereiche Übersicht, Anbieter, Postfachverwaltung, Preise & Kosten sowie Einstellungen abgleichen. Bei fehlenden Einkaufspreisen die Lücke kennzeichnen. Speicheraufpreise im Gesamtumsatz genau einmal berücksichtigen. Keine Einsicht in Passwörter oder Inhalte.

Die Berechtigung am Vertrag nach [P8B.31](../concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), am Altbestand nach [P8B.35](../concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) und am gemeinsamen Notfallkontakt nach [P8B.42](../concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) getrennt prüfen. Warnungen bei drohendem Verlust nach [P8B.32](../concept/P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) vom bestätigten Verlust nach [P8B.33](../concept/P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust) trennen. Für [P8B.34](../concept/P8B-MAGICKS-Mail.md#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain) die tatsächliche Nutzbarkeit je Postfach abgleichen. Nach [P8B.36](../concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) laufende Aufträge vor Löschung schützen und Verzögerungen sichtbar machen. Bei [P8B.37](../concept/P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) bis [P8B.39](../concept/P8B-MAGICKS-Mail.md#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) Vertragsende, Altbestand, neue Zustellung und Buchungsmöglichkeit unterscheiden.

Bei [P8B.40](../concept/P8B-MAGICKS-Mail.md#p8b40--nicht-erreichbarer-notfallkontakt) und [P8B.41](../concept/P8B-MAGICKS-Mail.md#p8b41--gemeinsame-warnungen-für-mehrere-websites) Rückläufer bewerten und bei kritischem Ausfall des Meldewegs intern eskalieren. Providerzustand, veröffentlichte DNS-Werte nach [P8B.43](../concept/P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) und [P8B.44](../concept/P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) sowie Angaben des Kunden zum Gerät nach [P8B.45](../concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) getrennt ausweisen. Eine ausstehende DNS-Verteilung erfordert eine Gegenprüfung. Fremde Einstellungen nicht ungeprüft überschreiben.

Im Filter „Handlungsbedarf“ nach [P8B.46](../concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) nur die erforderlichen technischen Angaben bearbeiten. Bei einer gemeinsamen Störung nach [P8B.47](../concept/P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) vor einer Entwarnung offene Einzelfälle prüfen. Bei vollem Postfach die Warnungen nach [P8B.51](../concept/P8B-MAGICKS-Mail.md#p8b51--ausstehende-genehmigung-bei-knappem-postfachspeicher) und [P8B.52](../concept/P8B-MAGICKS-Mail.md#p8b52--vollständig-belegtes-postfach) von der Formularzustellung nach [P8B.53](../concept/P8B-MAGICKS-Mail.md#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) trennen. Die Notfalladresse allein ist kein Formularziel.

Unter Masterdaten → E-Mail-Gateway → Anbieter die jeweilige Funktion nach [P8B.60](../concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) belegen. Bei unzureichender Pflichtleistung den Anbieter ausschließen. Bei einer optionalen Funktion ohne belegten Weg keine Verfügbarkeit zusagen. Auch bei einer Anleitung die Berechtigungen nach [P8B.58](../concept/P8B-MAGICKS-Mail.md#p8b58--berechtigungen-für-postfachweiterleitungen) und den Zielschutz nach [P8B.59](../concept/P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) prüfen.

Bei [P8B.61](../concept/P8B-MAGICKS-Mail.md#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) den Status bestehender Regeln prüfen. Bei [P8B.62](../concept/P8B-MAGICKS-Mail.md#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) Einkaufspreis, Stichtag und Margenwarnung mit den tatsächlichen Kosten abgleichen. Nur der Owner gibt Verkaufspreisänderungen frei. Die getrennten Nachweise nach [P2.11](../concept/P2-Pricebook.md#p211--master-admin-und-pricebook) prüfen. Bei [P8B.64](../concept/P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) die Umstellung bis zum korrekten neuen Termin zurückstellen. Bei [P8B.65](../concept/P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) keine Kündigung aus einem Margenhinweis ableiten.

Unter Masterdaten → E-Mail-Gateway die 13 Pflichtanforderungen und sechs Wünsche aus [P8B.76](../concept/P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) getrennt prüfen. Den Ersatzweg nach [P8B.77](../concept/P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) dokumentieren. Bevor ein Anbieterwechsel stattfindet, die ausdrückliche Freigabe des Owners und die erforderlichen Berechtigungen prüfen. An der Verkaufssperre ändert eine Empfehlung des Grok-Bots nichts.

Die zwölf Bereiche aus [P8B.79](../concept/P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) im Master Admin einzeln mit dem verfügbaren Nachweisstand anzeigen. Bei fehlendem Pflichtnachweis bleibt der Mailverkauf gesperrt. Selbst bei vollständigen Nachweisen die gesonderte Owner-Entscheidung abwarten. Ein eigener Start der Website ist bei erfüllten Website-Voraussetzungen einschließlich der Versandwege möglich. [P8B.80](../concept/P8B-MAGICKS-Mail.md#p8b80--fachlicher-abschluss-und-übergabe-der-offenen-nachweise) schließt ausschließlich das Konzept ab.

Bei [P8B.70](../concept/P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) bis [P8B.75](../concept/P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) die tatsächlich wirksame Reihenfolge je Domain, Kosten je Position und die jeweiligen Fristen kontrollieren. Vor einer Wiederholung den Anbieterstand abgleichen. Widersprüche über den vorhandenen Support klären. Offene Nachweise stehen in [OQ](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail).

---

## Insights, Berichte, Vertrieb

### Fall: Kunde fragt nach „Monatsbericht“

**Prüfen:** Ist **MAGICKS Insights** aktiv? ([DEC-P3-13-001](../decisions/REGISTER.md#dec-p3-13-001))

- **Nein:** Grundangebot = MIA + Wartung — **kein** inkludierter Monatsbericht.
- **Ja:** Automatischer Bericht Portal + E-Mail; Berichtszeitraum und Messdaten prüfen; fehlende Daten **transparent** ausweisen — **nicht** erfinden. Keine Auto-Umsetzung oder Buchung aus Empfehlungen.

### Fall: Interne Potenzialanalyse empfiehlt WhatsApp Business

**Regel:** Einfacher Link **inklusive**; erweiterte Anbindung nur mit freigegebenem Angebot und Einwilligung ([P3.13](../concept/P3-Kundenreise.md#p313--betreuung-insights-und-zusatzangebote)).

### Fall: Kunde lehnt Angebot ab

**Regel:** Sperrfrist greift für Vertrieb; Betrieb/Wartung läuft weiter.

**Admin:** Zentraler **Vertriebsschalter** (unabhängig von technischen Systemnachrichten) und **Sperrfristen** beachten. Enthaltene Leistungen nicht erneut anbieten; Erlöse vs. Analysekosten in Auswertungen gegenüberstellen.

---

## SEO / GEO

**Regel:** Grundausstattung **alle Pakete** ([DEC-P4-10-001](../decisions/REGISTER.md#dec-p4-10-001)); keine Ranking-Garantie.

**Vertrieb:** „Erweitert“ in alten Tabellen ≠ dauerhafte Premium-SEO — bei Kundenklärung REGISTER zitieren.

Bezahlte Vertiefung: **SPÄTER** (P4.10).

---

## Qualitätssicherung (intern)

### Fall: Entwickler meldet „fertig“

**Regel:** **Keine** alleinige Entwickler-Freigabe ([DEC-P4-11-001](../decisions/REGISTER.md#dec-p4-11-001)).

**Ablauf:** Automatisierte Tests → unabhängige Gegenprüfung → PASS/MINOR/MAJOR/CRITICAL.

| Ergebnis | Aktion |
| --- | --- |
| PASS | Kundenpräsentation erlaubt |
| MINOR | Korrektur, erneut prüfen |
| MAJOR | Verpflichtende Nacharbeit |
| CRITICAL | Sperre, Eskalation — **keine** Kundenfreigabe (PF-08) |

**Auto-Korrektur:** max. **zwei** Runden (Startwert) — danach Eskalation.

**Admin:** Prüfmodelle und Budgets nur mit Berechtigung ändern. **Haupt-/Ersatzmodelle** je Aufgabe nur aus **git-freigegebenen** Optionen wählen/deaktivieren — keine Prompt-/Skill-Änderung in der UI ([P7.3](../concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung), [P7A Audit 03](../concept/P7A-Evaluierung.md#audit-03--modellverwaltung)).

---

## KI-Budget & Missbrauch

**Regel:** Vor kostenpflichtigen KI-Aufrufen Reservierung; parallele Anfragen dürfen Budget nicht überziehen (P4.7.1, P2.3).

**Admin:** Keine manuelle Limit-Erhöhung ohne dokumentierte Owner-Freigabe.

**Parallelanfragen (PF-04):** Systemlog auf doppelte Reservierung prüfen.

---

## KI-Teams, AI Center und Test Studio (geplant)

*Geplante Master-Admin-Funktionen — **noch nicht** als live Produkt behaupten.* Fachquelle: [P4B-Skills.md](../concept/P4B-Skills.md).

### Was sind Agenten und Skills?

**Agenten** sind KI-Rollen mit Aufgabe und Verantwortung (z. B. Art Director). **Skills** sind modulare Fachfähigkeiten aus dem [15-Gebiete-Katalog](../concept/P4B-Skills.md#p4b2--fähigkeiten-skill-katalog). Ein Agent lädt nur die Skills, die die Aufgabe braucht.

### Was sind Playbooks?

**Playbooks** legen fest, **wann** und in **welcher Reihenfolge** gearbeitet wird (Kontrollschritte). **Agenteninstruktionen** beschreiben **wie** die Rolle arbeitet. Kreative Freiheit gilt in Design — **nicht** bei Sicherheit, Kosten oder Mandantentrennung ([P4B.6](../concept/P4B-Skills.md#p4b6--playbooks-und-arbeitsabläufe)).

### Warum sind Instruktionen nur lesbar?

**BESCHLOSSEN ([DEC-P4B-5-001](../decisions/REGISTER.md#dec-p4b-5-001)):** Inhalte von Prompts, Skills und Playbooks werden in **Git** gepflegt (Cursor, PR, Prüfungen). Das **AI Center** zeigt die **produktiv eingesetzte Version** vollständig zum Lesen — **ohne** Bearbeitung in der UI. Änderungen gezielt über Entwicklungsprozess, nicht über eine zweite Prompt-Plattform.

### Projektgedächtnis

Pro Website ein automatisch gepflegtes, strukturiertes Gedächtnis (acht **fachliche** Bereiche: Unternehmen, Marke, Design, Struktur, Inhalte, Entscheidungen, Historie, Technik). Agenten erhalten nur **benötigten** Kontext des **richtigen** Mandanten ([P4B.10](../concept/P4B-Skills.md#p4b10--kontextmanagement-und-ki-gedächtnis)).

### Qualitätssicherung und Korrekturen

[P4.11](../concept/P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) plus technische/visuelle/fachliche Stufen ([P4B.8](../concept/P4B-Skills.md#p4b8--qualitätssicherung-und-designkritik)). Der **erstellende** Agent darf **nicht** allein freigeben. Korrekturschleifen stoppen bei Budget oder wiederholtem gleichen Fehler; **kritische** Fehler blockieren Veröffentlichung ([P4B.9](../concept/P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation)). Numerische Grenzwerte: **Planwerte für P7B**, nicht finale Produktion.

### Menschliche Eskalation

Interne Entscheidung bei unlösbaren Problemen — **keine** allgemeine Kunden-Schaltfläche für kostenlose Menschprüfung.

### Versionen von KI-Konfigurationen

Jeder Auftrag soll Modell-, Instruktions-, Skill- und Playbook-Versionen zuordenbar machen ([P4B.11](../concept/P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten)). **Website-Versionen** für Kunden sind [P4.12](../concept/P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) — getrennt.

### MAGICKS Test Studio

Eine **zentrale** Master-Admin-Seite für End-to-End-Simulation der Customer Journey und Teiltests ([P4B.12](../concept/P4B-Skills.md#p4b12--magicks-test-studio)). **Isolierte Testvorschau** — keine öffentliche Veröffentlichung von Testwebsites; keine Auswirkung auf produktive Kundenabrechnung oder Geschäftskennzahlen. Live-Monitoring zeigt u. a. **verbleibendes Testbudget** und **Kosten je Arbeitsschritt**. Keine echten Verträge/Zahlungen/Domains/E-Mails an Kunden; kostenpflichtige KI nur mit **freigegebenem Testbudget**. Konfigurationen **nicht** im Studio bearbeiten — nur über Cursor ([P4B.5](../concept/P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration)). Bewertung: automatisch und persönlich **getrennt**; Sie können Anmerkungen und Verbesserungsvorschläge hinterlegen. **Sieben Kategorien:** Design, Individualität, Mobile Darstellung, Benutzerfreundlichkeit, Entwurfstreue, Gesamteindruck, Technische Qualität (Skalen → **P7B**). **Blindbewertung:** Konfiguration erst nach Ihrer Bewertung sichtbar. **Keine** automatische Gewinnerübernahme in Produktion. Vergleich und Historie auf derselben Seite.

### AI Center

Sieben Bereiche: Übersicht, KI-Teams, Aufträge, Test Studio, Qualität/Optimierung, Kosten/Budgets, Aktivitätsprotokoll ([P4B.14](../concept/P4B-Skills.md#p4b14--ai-center-im-master-admin)). Mobiltauglichkeit vorgesehen.

### Playbooks einsehen (P7A.12.6, geplant)

Fachquelle: [P7A.12.6](../concept/P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin).

**Ohne laufenden Kundenauftrag:** Unter **KI-Teams & Agenten → Playbooks** sehen Sie, wie MAGICKS für eine Auftragsart **aktuell produktiv** arbeitet — Name, Zweck, **produktive Version**, Rollen und den **vollständigen Ablauf** mit aufklappbaren Schritten (Wer, welche Fähigkeit, Bedingungen, Prüfungen, Übergaben). Ein Entwurf in Git oder ein offener PR erscheint **nicht** als aktiv.

**Zu einem konkreten Auftrag:** Unter **Aufträge → Auftragsdetails** den **tatsächlichen Verlauf** — verwendete Playbook-Version, chronologische Schritte, wirklich eingesetzte Skills und Modelle, Dauer, Kostenstatus, QA, Korrekturen. Ausgelassene, wartende oder blockierte Schritte mit **nachvollziehbarem Grund** (z. B. fehlende Kundenbestätigung, Budgetgrenze, QA-Sperre). Beide Ansichten sollen **leicht verknüpft** sein. **Lesen** ja — **Bearbeiten** von Playbooks, Skills oder Rollen in der UI **nein** (nur Cursor/Git/PR). Keine API-Schlüssel oder fremde Kundendaten in dieser Sicht.

### Empfohlene Tests (P7A.14, geplant)

Fachquelle: [P7A.14](../concept/P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung) · Test Studio [P4B.12](../concept/P4B-Skills.md#p4b12--magicks-test-studio).

Unter **AI Center → Test Studio → Empfohlene Tests** sehen Sie **vor** dem ersten Lauf alle geplanten Vergleiche und Praxistests — **freiwillig**, verschiebbar und überspringbar (**Überspringen ≠ bestanden**). Filter wie „Offen“, „Für später“, „Übersprungen“ sind Vorschläge für die Gestaltung. Pflichtprüfungen für echte Freigaben (QA, Browser, Übersetzung) bleiben **unabhängig** davon verbindlich.

**Wer schreibt die Website-Texte?** Unter [OQ-24](../MASTERPLAN.md#oq-24--content-specialist) finden Sie den [Vergleich im Testlabor](../concept/P4B-Skills.md#oq-24--wer-schreibt-die-website-texte) schon vor dem ersten Test. Im Test vergleichen Sie drei Möglichkeiten. Art Director und Website Developer teilen sich die Arbeit, ein Content Specialist textet bei jedem Projekt oder er unterstützt nur bei Bedarf. Nach der Auswertung bleibt die Rollenwahl offen, bis der Owner sie ausdrücklich trifft. Auch wenn Sie den Test verschieben oder überspringen, bleibt die Frage auffindbar.

**So ist das Testlabor im Master Admin geplant**

- **Verschieben oder überspringen.** Unter „Empfohlene Tests“ bleibt der Vergleich sichtbar. Er gilt dadurch weder als durchgeführt noch als bestanden. Für [die Rollenwahl OQ-24](../concept/P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte) folgt erst nach Ihrer ausdrücklichen Auswahl ein gesonderter Architekturabgleich. Die produktive Freigabe und Aktivierung sind weitere Schritte.
- **Kosten prüfen.** Vor dem Start sehen Sie die Schätzung je Schritt und die Unsicherheiten. Während des Laufs sehen Sie die Ausgaben und das Restbudget. Reicht die Deckung nicht aus, pausiert der Test vor dem nächsten kostenpflichtigen Aufruf. Das Budget erhöht sich nie automatisch. Siehe [P7B.6](../concept/P7B-Testlabor.md#p7b6--kostenkontrolle-vor-und-während-des-laufs).
- **Pausieren, fortsetzen oder abbrechen.** Beim Fortsetzen prüft das System Freigabe, Budget und bisherigen Stand. Es verwendet nur passende Ergebnisse weiter und klärt ungewisse Ausgänge vor einem neuen Versuch. Ein Abbruch beendet den Lauf. Angefallene Kosten und verwertbare Ergebnisse bleiben gemäß den Aufbewahrungsregeln sichtbar. Sie können einen Test auch für eine andere Konfiguration duplizieren. Siehe [P7B.7](../concept/P7B-Testlabor.md#p7b7--unterbrechen-und-wiederaufnehmen).
- **Als Favorit markieren.** Damit können Sie ein Projekt dauerhaft behalten, soweit zulässig. Üblicherweise bleiben Testwebsites, Bilder und Screenshots 90 Tage, ausführliche Protokolle 30 Tage und zulässige Kennzahlen dauerhaft erhalten. Löschpflichten gelten auch für Favoriten. Siehe [P7B.8](../concept/P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf).
- **Ergebnisse & Empfehlungen.** Hier vergleichen Sie Qualität, Kosten, Dauer, Fehler und Unsicherheiten je Frage. Sie können einen Vorschlag annehmen, ablehnen oder zurückstellen. Bei Annahme wird der Änderungsbedarf festgehalten. Es wird nichts automatisch aktiviert und kein Budget freigegeben. Die aktive Fassung sehen Sie gesondert unter „KI-Teams“. Siehe [P7B.27](../concept/P7B-Testlabor.md#p7b27--ergebnisse-und-empfehlungen).
- **Störungen nachvollziehen.** Das AI Center und die Betriebsprotokolle helfen, reale Vorfälle auszuwerten. Die sechs technischen Prüffälle aus [P7A.14.12](../concept/P7A-Evaluierung.md#p7a1412--ai-gateway-und-ausfallsicherheit) einschließlich der vorgesehenen kostenfreien Simulation bleiben erhalten. Eine eigene Simulatoroberfläche ist gemäß [P7B.20](../concept/P7B-Testlabor.md#p7b20--ausfälle-und-betriebserfahrung) ausgeschlossen.

**Beispiel — offene Empfehlung:** Ein MIA-Vergleich M1–M4 wartet auf Ihre **persönliche Bewertung**. Automatische Befunde und Bewertung sind **getrennt**. Sie können den Eintrag auf „Für später“ legen — ein Kundenauftrag mit gültigen Freigaben wird dadurch **nicht** blockiert.

**Wie viele Projekte fehlen bis zehn?** Wenn alle drei fiktiven Projekte vergleichbar sind, zählen sie jeweils einmal. Sie benötigen dann noch sieben weitere geeignete Projekte. Sind nur zwei vergleichbar, fehlen acht. Wiederholungen derselben Website erhöhen die Zahl nicht. Jede Erweiterung entscheiden Sie selbst.

**Was passiert beim Überspringen oder nach Abschluss?** Eine übersprungene Empfehlung bleibt auffindbar. Sie gilt weder als überfällig noch als bestanden. Bei einem abgeschlossenen Vergleich sehen Sie die damaligen Modellversionen, das Ergebnis und die begründete Entscheidung. Die aktive Fassung lässt sich unter „KI-Teams & Agenten“ getrennt einsehen. Ein Testsieger wird nie automatisch aktiviert.

**Beispiel — Simulation vs. echter Lauf:** Gateway-Ausfälle werden zuerst **simuliert** (ohne kostenpflichtige API). Ein späterer **echter** Modelltest erscheint getrennt und nur nach **expliziter Testbudget-Freigabe**. Testkosten sind vom Kundenverbrauch getrennt; MAGICKS-Fehler gehen nicht zulasten des Kunden.

### Versionen, Updates und Ausfälle (P7A.13.4 / P7A.13.5, geplant)

Fachquellen: [P7A.13.4](../concept/P7A-Evaluierung.md#p7a134--updates-und-versionswechsel), [P7A.13.5](../concept/P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme).

**Beispiel — Skill-Update während Kundenfreigabe:** Ein Auftrag wartet auf die Kundenfreigabe. Eine neue Skill-Fassung wurde in Git freigegeben. Als **aktiv** sehen Sie im AI Center erst die tatsächlich eingesetzte Fassung. Sie können Unterschiede, verfügbare Testergebnisse und Qualitätsvergleiche, betroffene Aufträge, die Versionshistorie und sichere Rückkehrmöglichkeiten einsehen. Der **wartende Auftrag** behält **grundsätzlich** die Fassung, mit der er gestartet wurde; ein Wechsel nur nach kontrollierter Prüfung. Fehlende Testnachweise bleiben **offen** markiert.

**Beispiel — blockierte Browserprüfung:** Die Pflichtprüfung mit isoliertem Browser (z. B. Playwright) schlägt fehl oder ist nicht erreichbar. Die **Veröffentlichung bleibt blockiert**, bis für die betroffene Fassung ein gültiger Nachweis vorliegt. Im Auftrag sehen Sie **Sperrgrund**, bisherige Versuche, **Kostenstatus**, erhaltene Zwischenergebnisse und den **nächsten zulässigen Schritt** (Wiederholung, Ersatz nur aus freigegebenen Wegen, Eskalation). Optionale Hilfen dürfen ausfallen, ohne die Pflichtprüfung zu ersetzen.

### Zielkosten, Obergrenzen, Reserven

[P2.3](../concept/P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge) und [P4B.15](../concept/P4B-Skills.md#p4b15--kostensteuerung-der-ki-teams): **Zielkosten** und **harte Obergrenze** sind getrennt. **Geschützte** Qualitäts- und Korrekturreserven dürfen nicht für beliebige andere Aufgaben verbraucht werden. Agenten dürfen Budgets **nicht** selbst erhöhen. Prozent-Verteilungsbeispiele: nur **P7B**, nicht Produktion.

### Aktivierung, Deaktivierung, Not-Aus

Betrieblich: Agenten/Aufgaben aktivieren oder stoppen, Budgets anpassen (ohne Instruktionsinhalt zu ändern), **globaler KI-Not-Aus** für neue KI-Ausführungen — veröffentlichte **statische** Kundenwebsites sollen erreichbar bleiben ([P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P6.15](../concept/P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf), PF-P4B-30).

**P6 — granular:** Not-Aus nur **kostenlose Akquise**, nur ein **Anbieter/Modell/Skill**, nur ein **Projekt**; Bestand und Portalfunktionen getrennt steuerbar. Wiederanlauf: **andere Sperren beibehalten**; kritische Schalter mit erneuter Anmeldung.

### Auftrag im AI Center nachvollziehen (P6.10 / P7A.12.6)

Fachquelle: [P6-KI-Rollen.md](../concept/P6-KI-Rollen.md), [P7A.12.6](../concept/P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin).

**Regel:** Chronologische Schritte unter **Aufträge** — Briefing, kreative Vorgaben, Inhalte, Umsetzung, QA-Ergebnis; **Playbook-Version**, Kosten, Modelle, Skill-Versionen, Dauer; blockierte oder übersprungene Schritte mit Grund. **Keine** Geheimnisse oder unnötigen Rohprompts im Kunden-sichtbaren Bereich.

**Admin:** Filter nach Projekt/Auftrag; exportfähiges Audit nur für berechtigte Rollen.

### Handlungsbedarf und Eskalation (P6.13)

**Regel:** Interne Warteschlange — **keine** allgemeine Kunden-Schaltfläche „Mensch bitte“. Sie sehen Problem, Versuche, Restbudget, Dringlichkeit und Empfehlung.

**Mobil:** Versuch genehmigen, Rückfrage auslösen (über MIA), Einzelanweisung innerhalb **globaler** Regeln, Budgetänderung nur mit **A4**-Befugnis, abbrechen oder wiederherstellen.

### Skills sperren und Pflichtprüfungen (P6.19 / P6.19.1)

**Regel:** Skills **deaktivieren** und kontrolliert **reaktivieren**; Nutzung je Auftrag einsehbar. **Keine** Skill-Profile oder freie Prioritätenänderung in der UI — Inhalte nur über **Git/Cursor** ([DEC-P6-19-1-001](../decisions/REGISTER.md#dec-p6-19-1-001)).

**Pflicht-Skill aus:** betroffene Freigabe **gesperrt** — keine Umgehung durch anderen Agenten.

### Kosten: KI-frei vs. Kontingent (P6.20)

**Regel:** **KI nur bei tatsächlichem Mehrwert** — viele Portal- und Backend-Vorgänge **ohne** Modellaufruf. **KI-Verzicht ≠ automatisch kostenfrei** für den Kunden: reguläre Änderungen verbrauchen Kontingent nach [P5](../concept/P5-Aenderungen.md) auch wenn technisch regelbasiert umgesetzt.

**Admin:** AI Center zeigt Anteile regelbasierter vs. KI-gestützter Schritte (Schätzungen gekennzeichnet).

### Berechtigungen (P6.14)

**Regel:** Matrix A0–A4 je Rolle. Agenten dürfen **keine** Preise, Rabatte, fremden Mandanten oder globale Regeln ändern. Sie dürfen **einschränken** und innerhalb freigegebener Grenzen **reaktivieren** — nicht erweitern.

### MIA-Bildmarke (P6.4)

**Regel:** Konsistente Zustände auf Homepage und Portal; **reduzierte Bewegung**; Animationen aus Wiederverwendungs-Bibliothek — **keine** laufende KI-Generierung der Marke. Dokumentationsstand erstellt **keine** finalen Assets; Marktstart-Assets bleiben separat planbar. **Sprachnachricht mit Transkription** zum Marktstart; **gesprochene Antworten/Live-Sprache** später ([P7A Audit 04](../concept/P7A-Evaluierung.md#audit-04--mia-sprachfunktionen)). Mehrsprachigkeit der **Texte** getrennt ([P0B.2](../foundation/GRUNDLAGEN.md#p0b2--i18n-und-lokalisierung)).

### AI Gateway (P6.16)

**Regel:** Jeder produktive KI-Aufruf über internes Gateway: Berechtigung, Daten, Budget/Reservierung, Protokoll — nur **freigegebene** Ersatzmodelle. **OpenRouter** ist die **einzige externe Modellanbindung ab Marktstart** ([DEC-P7A-9-19-001](../decisions/REGISTER.md#dec-p7a-9-19-001)) — **keine** Beschaffungsfreigabe durch Planung. Bei **OpenRouter-Totalausfall** pausieren betroffene KI-Aufträge; **Live-Website und KI-freie Funktionen** bleiben nutzbar. Bei **ungeklärter Abrechnung** bleibt der Auftrag **gesperrt** (Audit 02).

---

## Modelle, Kosten und Budget (P7) — geplantes Verhalten

Fachquelle: [P7-Modelle-und-Kosten.md](../concept/P7-Modelle-und-Kosten.md) · Register [DEC-P7-1-001](../decisions/REGISTER.md#dec-p7-1-001) ff. · **15 Leitprinzipien** in [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#15-leitprinzipien-modelle-und-kosten-p7)

### Fall: Modell wechseln oder Testgewinner freigeben

**Regel (geplant):** Teststudio-Ergebnisse **isoliert** bis Freigabe; produktive Zuordnung **rückverfolgbar**/**rücksetzbar**. **Zulässigkeit** neuer Modelle/Aufgaben nur **Git/Cursor**; **Auswahl** freigegebener Haupt-/Ersatzmodelle im Master Admin mit Kostenvergleich ([P7.3](../concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung), [P7A Audit 03](../concept/P7A-Evaluierung.md#audit-03--modellverwaltung)). **Kein** automatischer Produktivwechsel nach Test ([P7.10](../concept/P7-Modelle-und-Kosten.md#p710--modellüberwachung)).

### Fall: Was darf der Master Admin bei KI-Aufrufen einsehen?

**Regel (geplant):** Pro Aufruf u. a. Kunde, Projekt, Rolle, Schritt, Bezugsweg, Modellversion, Skills, erlaubte Ein-/Ausgabe, Tokens, Cache/Reasoning soweit verfügbar, Bilder, Dauer, Kosten, Fehler — **ohne** pauschale Rohspeicherung; fehlende Messwerte sichtbar markiert ([P7.1](../concept/P7-Modelle-und-Kosten.md#p71--modellstrategie), P0B Aufbewahrung).

### Fall: Kosten weichen von der Schätzung ab

**Regel (geplant):** Schätzung, gemeldete Kosten und Abrechnung **getrennt**; Abweichungen melden ([P7.19](../concept/P7-Modelle-und-Kosten.md#p719--einkaufspreise)). **Einkaufspreise** und **Kunden-Pricebook** strikt trennen — keine automatische Tarifänderung aus Deckungsbeitragsansicht ([P7.9](../concept/P7-Modelle-und-Kosten.md#p79--deckungsbeitrag)).

### Fall: QA- oder Korrekturreserve

**Regel (geplant):** Reserven für QA und Korrekturen sind **geschützt**; nur **freie** Mittel dürfen automatisch umverteilt werden ([P7.7](../concept/P7-Modelle-und-Kosten.md#p77--budgetverteilung)). Budget **muss nicht** ausgeschöpft werden (Leitprinzip 5).

### Fall: Warnung oder Ausgabenstopp

**Regel (geplant):** Frühwarnung auf mehreren Ebenen; Schwellen im Admin konfigurierbar; **70/85/95/100 %** nur **Planwerte** ([P7.8](../concept/P7-Modelle-und-Kosten.md#p78--frühwarnung)). Bei Stopp: **keine** weiteren optionalen KI-Ausgaben; **veröffentlichte Website** bleibt online. **Keine** automatische Budgeterhöhung.

### Fall: Anbieter- oder Modellausfall

**Regel (geplant):** Bei **unklarem** Ausführungsstatus: **Sperre**, Abgleich/Anbieterstatus — **kein** weiterer kostenpflichtiger Versuch solange unklar ([P7.18](../concept/P7-Modelle-und-Kosten.md#p718--ausfallsicherheit), [P6.12](../concept/P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme)). **Standard:** ursprüngliche **Reservierung** bleibt; **keine fingierte Ausgabe**. **Audit-02-Ausnahme** (bis Aktivierung **deaktiviert**): höchstens **ein** interner Gateway-Ersatz für austauschbaren KI-Schritt nur mit **zusätzlicher freier Deckung**, **geschützte Reserven** unangetastet, erneute Vollprüfung, **eigener Nachweis**, **Ist-Kosten** beider Versuche, höchstens **ein** nutzbares Ergebnis, **kein** doppelter Kundenverbrauch, **keine** Ersatzketten; bei Störungshäufung **aussetzen**. **0,25 €** / ein Versuch nur **P7B-Planwert**; **nie** Zahlung, E-Mail, Domain, Veröffentlichung. Formular und Portal bleiben nutzbar.

### Fall: Wiederaufnahme nach Stopp oder Not-Aus

**Regel (geplant):** Ergebnisse und Teilschritte **erhalten**; selektiver Wiederanlauf wie in [P6.15](../concept/P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf); Eskalationsqueue bei erschöpftem Budget ([P7.5](../concept/P7-Modelle-und-Kosten.md#p75--modelleskalation)).

### Fall: Einkaufspreis steigt oder sinkt

**Regel (geplant):** Gemeldete Erhöhungen **konservativ** in Budgetprüfung; ungeprüfte Senkung vergrößert Budget **nicht** automatisch; historische Kosten und **Kundenpreise** unverändert bis gesonderte Freigabe ([P7.19](../concept/P7-Modelle-und-Kosten.md#p719--einkaufspreise)).

**Admin:** API-Schlüssel nur Status/Fehler — **kein** Klartext im Dashboard; kostenpflichtiger Verbindungstest nur nach Bestätigung ([P7.17](../concept/P7-Modelle-und-Kosten.md#p717--api-schlüssel)).

---

## Änderungen, Kontingente und Vertrag (P5)

Fachquelle: [P5-Aenderungen.md](../concept/P5-Aenderungen.md) · Register [DEC-P5-1-001](../decisions/REGISTER.md#dec-p5-1-001) ff.

### Fall: Kunde fragt Änderung an — was sieht er vor Bestätigung?

**Regel:** MIA zeigt **Kategorie** (einfach / Standard / umfangreich), **Verbrauch**, **reserviert/verfügbar** und ggf. **Zusatzpreis** ([P5.1](../concept/P5-Aenderungen.md#p51--klassifizierung-von-änderungen), [P5.14](../concept/P5-Aenderungen.md#p514--reservierung-und-verbrauch)). MAGICKS-Fehler → **kein** Abzug.

### Fall: Monatskontingent — Beispiel BUSINESS

**Anzeige:** z. B. 30 enthalten − 12 verbraucht − 3 reserviert = **15 verfügbar**. Ungenutztes **Inklusiv** verfällt periodenweise ([P5.4](../concept/P5-Aenderungen.md#p54--verfall-monatlicher-kontingente)); **gekaufte** Pakete ([P5.5](../concept/P5-Aenderungen.md#p55--nachbuchungen)) eigene Gültigkeit.

### Fall: Erstveröffentlichung — Kunde antwortet nicht

**Regel:** **Keine** Veröffentlichung ohne Freigabe oder gültige Vorabautorisierung ([P5.7](../concept/P5-Aenderungen.md#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung)). Planwert Tag 14 → **ruhend**, **keine** Miete, **keine** kostenpflichtige KI. **Nicht** mit bezahlter Pause verwechseln ([P5.19](../concept/P5-Aenderungen.md#p519--vertragspause)).

### Fall: Veröffentlichungsmodi (P5.9)

**Regel:** **Volle Kontrolle** = jede Änderung manuell veröffentlichen. **Standard** = einfache zulässige Änderungen automatisch. **Maximal** = alle dafür in der Risikokonfiguration freigegebenen Fälle automatisch ([P5.9](../concept/P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen)).

**Preise:** im **Standard** immer **manuelle** Veröffentlichung. Im Modus **maximal** nur, wenn im Master Admin **explizit** erlaubt — sonst **nicht** automatisch annehmen.

**Rechtstexte** und **externe Integrationen:** in **allen** Modi **verpflichtende** Freigabe.

**Kostenpflichtige** Leistungen: kommerzielle **Auftragsbestätigung** vor Ausführung — getrennt von späterer Veröffentlichungsfreigabe.

### Fall: Redesign — Treuerabatt

**Regel:** Listen-**Planpreise** 99/149/199 € netto; Staffel nach **aktiver** Mietzeit (Pausen ausgenommen) ([P5.12](../concept/P5-Aenderungen.md#p512--redesign-mit-treuevorteilen), [DEC-P5-12-001](../decisions/REGISTER.md#dec-p5-12-001)). Alte Website bleibt bis Freigabe online. Historische Redesign-Vorschläge nur im Register.

### Fall: Vertragspause vs. Kündigung

**Pause ([P5.19](../concept/P5-Aenderungen.md#p519--vertragspause), [P2.8](../concept/P2-Pricebook.md#p28--pause-und-reaktivierung)):** keine KI-Produktion/Veröffentlichung, Entwürfe speicherbar, Wiederaufnahme gebührenfrei.

**Kündigung Restlaufzeit ([P5.20](../concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende)):** Änderungen bis Periodenende erlaubt; **keine** Fertigstellung **nach** Vertragsende. **OFFEN:** gekaufte Restkontingente.

**Admin:** Kanäle, Fair-Use-Grenzen, Prioritäten, Veröffentlichungsprofile und Nachbuchpreise im Master Admin je Vertragsversion — keine stillen Vertragsänderungen durch interne Kostengrenzen.

---

## P7A · Kurz erklärt (9.3–9.22)

- **Eine Recherche, drei Entwürfe:** Der Art Director sammelt Belege **einmal** für alle drei Richtungen — kein dreifacher Internetsuche-Aufwand.
- **Content Brief:** Der **Art Director** trägt den **Content Brief** (Zielgruppe, Leistungen, Tonalität, Suchbegriffe, ausgeschlossene Aussagen); die Content-Funktion formuliert darauf. Eine **fünfte Rolle** Content Specialist ist **P7B-offen** ([P7A.9.10](../concept/P7A-Evaluierung.md#p7a910--werbetexte-und-kampagnenprüfung)).
- **Motiv nachfragen:** Fehlt nur die **Produktionsdatei** zu einem **bereits freigegebenen** Motiv, darf der Developer **innerhalb des bestätigten Auftrags** gezielt nachfragen oder erzeugen — **keine** neue Vorschau-Serie, **keine** neue MIA-Einleitung ohne Grund.
- **SEO bei Erstellung:** **ONE, BUSINESS und PRO** enthalten die **bezahlte Erstrecherche** (Keywords/Wettbewerb) **nach** Bestellung und **Zahlungsmittelprüfung**, **vor** finalen Texten — Teilbudget der Erstellung, **kein** Extra auf der Kundenrechnung. Gratisvorschau: **keine** routinemäßige DataForSEO je Interessent.
- **Fahrdienst-Beispiel:** Flughafentransfers in einer Region → Suchbegriffe und Wettbewerber **einmal** prüfen; Content Brief legt Seitenzuordnung fest; **ein** Datenkauf gilt für Titel und Mobilansicht; Klicks vs. externe Schätzungen **nicht** vermischen ([P7A.9.11](../concept/P7A-Evaluierung.md#p7a911--seo-geo-ersterstellung-und-insights)).
- **Externe Daten & Sperre:** Nutzungsrechte für Abruf, Speicherung und Kundenanzeige **vor Produktivbetrieb** nachweisen; OpenSEO/DataForSEO-Anschluss technisch **noch offen**. Budget **reservieren** vor Abruf; bei **unklarem Ausführungsstatus** **keine** blinde Wiederholung — bis zur Klärung **sperren**.
- **Besucherstatistik:** **Umami** zentral, Mandantentrennung; Grundauswertung je Paket. Für die sichtbare Historie planen wir bei ONE 30 Tage, bei BUSINESS 90 Tage und bei PRO 12 Monate ein — [P7A.9.12](../concept/P7A-Evaluierung.md#p7a912--besucherstatistik). Erhebung erst nach Freigabe/P12; ohne Daten **keine erfundenen Nullen**.
- **QA & Freigabe:** **Playwright**-Wege, Bildvergleich, Links/HTML; kritische Befunde (**CRITICAL**) **halten** Veröffentlichung zurück — bewusstes Design ist kein Freifahrtschein, wenn eine **Handlung verdeckt** ist ([P4.11](../concept/P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe)).
- **Code-Erstellung:** Erst **nach** verbindlicher Bestellung und Zahlungsmittelprüfung; isolierte Developer-Umgebung ohne Produktionsschlüssel ([P7A.9.22](../concept/P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers)); bei **einem** Ausführungsplatz wartet der zweite Auftrag.
- **Insights:** Laufender **Monatsbericht** nur als **gebuchtes Add-on** (14,90 € Startwert) — nicht automatisch mit der Website. Planung: [MASTERPLAN](../MASTERPLAN.md#magicks-insights-planungsworkstream) (sechs offene Planungsaufgaben, **kein** Leistungsversprechen).

Details: [P7A-Evaluierung.md](../concept/P7A-Evaluierung.md) · Register DEC-P7A-9-3-001 … **DEC-P7A-9-22-001**.

---

## P7A.10 · Kurz erklärt (Sicherheit bis Wartbarkeit)

- **Gemeinsame Technik, eigene Marke:** Wiederverwendbare Bausteine (z. B. Formularprüfung, Spam-Schutz, sichere Projektzuordnung) werden **einmal** gründlich geprüft und je Website **individuell** gestaltet — Farben, Typografie, Texte und Layout bleiben frei ([P7A.10.3](../concept/P7A-Evaluierung.md#p7a103--codequalität)).
- **Daten schützen, Gestaltung bewahren:** Logos und Markenbilder dürfen an ein Modell gehen, wenn der Weg freigegeben ist; persönliche Kontaktdaten, Kennzeichen und erkennbare Personen nur mit Prüfung, Maske oder Platzhalter — die fertige Seite zeigt danach die **freigegebenen** Werte ([P7A.10.2](../concept/P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität)).
- **Sicherheit ≠ grüne Lizenz:** Ein Werkzeug kann lizenziell unbedenklich sein und trotzdem **hohes Risiko** haben, wenn es fremde Seiten aufruft oder Code ausführt ([P7A.10.1](../concept/P7A-Evaluierung.md#p7a101--sicherheit)).
- **Updates:** Änderungen an gemeinsamer Technik werden versioniert und getestet; betroffene Kundenseiten lassen sich finden. Statische Dateien werden **nicht** automatisch überall sofort ersetzt ([P7A.10.4](../concept/P7A-Evaluierung.md#p7a104--wartbarkeit)).
- **Versandwege nach [P8B.78](../concept/P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare).** Resend für Systemmails und Kontaktformulare bevorzugt prüfen. Absender, Reply-To, Verifizierung, Rückläufer, Zustellquoten und Kosten je Weg abgleichen. Eine erneute Mitteilung löst keine weitere Rechnung oder Belastung aus. Die zentrale Formularadresse lässt die verifizierte Kundendomain als Option bestehen. Kundenpostfächer und der Notfallversand nach [P8.52](../concept/P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall) sind getrennte Aufgaben.

Register: [DEC-P7A-10-001](../decisions/REGISTER.md#dec-p7a-10-001) … **DEC-P7A-10-004**.

---

## P7A.11 · Kurz erklärt (Kosten und Betrieb)

- **Vom Dashboard zur Website:** Geplant sind eine **Kurzübersicht** (Umsatz, Websites, KI- und Betriebskosten) und eine **eigene Kostenseite** mit Filtern — von der Gesamtansicht bis zum einzelnen Beleg ([P7A.11.1](../concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse), [MASTERPLAN P10](../MASTERPLAN.md#p10--master-admin--kundenportal-planung)).
- **Gleicher Tarif, andere Kosten:** Zwei Websites können unterschiedlich teuer sein, wenn sie andere Modelle oder mehr Support brauchen — die Auswertung soll das **je Website** erklären, nicht nur den Durchschnitt.
- **Akquise nur einmal:** Gewinnt ein Kunde zwei Websites, erscheinen gemeinsame Akquisekosten in der Gesamtsicht **einmal**; gescheiterte Vorschauen bleiben **getrennt** sichtbar.
- **Direkte Kosten vs. Umlage:** Was sich einer Website zuordnen lässt, wird direkt gebucht. Gemeinsame Serverkosten können als **erkennbare Umlage** verteilt werden — die Summe ändert sich dadurch nicht.
- MAGICKS erfasst auch Fehlversuche und Korrekturen. Nur tatsächlich angefallene Kosten zählen als Verbrauch. Ungeklärte Beträge bleiben bis zum Abgleich offen. Dieselbe Leistung wird dem Kunden **nicht doppelt berechnet** ([P7A.11.2](../concept/P7A-Evaluierung.md#p7a112--kosten-je-ki-aufruf)).
- **Mehr Kapazität nur mit Freigabe:** Bei dauerhaft voller Erstellung wartet der nächste Auftrag; **keine** automatische Server-Buchung und **keine** Absenkung der Qualität ohne Ihre Entscheidung ([P7A.11.4](../concept/P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau)).

Register: [DEC-P7A-11-001](../decisions/REGISTER.md#dec-p7a-11-001) … **DEC-P7A-11-004**.

---

## Domains, Veröffentlichung, Betrieb (P8 — Planung)

**Quelle:** [P8-Hosting-und-Domains.md](../concept/P8-Hosting-und-Domains.md) · Register DEC-P8-1-001 … DEC-P8-124-001

### Domain prüfen, ohne sie zu bestellen

Unter **Masterdaten → Domain-Gateway** prüft der Owner Namen und Endungen über denselben Dienst wie MIA. Verfügbarkeit und interne Einkaufspreise sind einsehbar. Eine unklare Antwort bleibt als solche sichtbar. Die Abfrage reserviert und kauft keine Domain. Bei geändertem Preis oder geänderter Verfügbarkeit ist vor dem Auftrag erneut die Zustimmung des Kunden nötig. Siehe [P8.4](../concept/P8-Hosting-und-Domains.md#p84--schlankes-magicks-domain-gateway) und [P8.7](../concept/P8-Hosting-und-Domains.md#p87--masterdaten--domain-gateway).

### Domain verbinden oder übertragen

Bei der externen Verbindung bleibt der bisherige Anbieter für die Verlängerung zuständig. Für einen eingehenden Transfer prüft MAGICKS zuerst Rechte, Preis, bestehende DNS-Einträge und Maildienste. Der Kunde bestätigt den Wechsel gemäß [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) und gibt den Transfercode geschützt im Kundenportal ein. Bei unklarem Status erst den Anbieterstand abgleichen. Es gibt keinen automatischen Postfachumzug. Für die Mitnahme erhebt MAGICKS 0 € eigene Transfergebühr. Fremdkosten sind getrennt zu klären. Siehe [P8.6](../concept/P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung), [P8.13](../concept/P8-Hosting-und-Domains.md#p813--bestehende-domain-ohne-transfer-verbinden) bis [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus).

### Aktiver PRO-Vertrag mit zwei Domains

Wie in ONE und BUSINESS verlängert MAGICKS die verwaltete Inklusivdomain des aktiven Vertrags automatisch ohne Zusatzrechnung. Die zweite reguläre Standarddomain kostet als Startwert **39,90 € netto jährlich im Voraus**. Für ihre Verlängerung zählen die Vereinbarung, die vorherige Preisankündigung und die vereinbarte Vorauszahlung. Siehe [P8.16](../concept/P8-Hosting-und-Domains.md#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) und [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust).

### Im Januar bezahlt, Website endet im März

Nach bestätigter Kündigung wird die automatische Verlängerung der an die Website gebundenen Domains ausgeschaltet und beim Anbieter kontrolliert. Die im Januar für ein Jahr bezahlte Zusatzdomain bleibt bis zum Ende dieser Jahresperiode verfügbar. Erst bei ausdrücklicher Wahl der eigenständigen Verwaltung werden für das Folgejahr **79,90 € netto im Voraus** fällig. Alternativ sind Mitnahme oder bewusstes Auslaufen möglich. Fristen und Folgen für Maildienste anzeigen. Bei drohendem Verlust rechtzeitig erinnern und eskalieren. Bereits eigenständige Verträge bleiben unberührt. Siehe [P8.15](../concept/P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website) bis [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust).

### Verlängerung schlägt fehl

- Bei Anbieterfehler oder fehlendem MAGICKS-Guthaben den Vorfall mit höchster Priorität bearbeiten. Bei Verlustgefahr den Owner persönlich informieren. Unbekannten Status vor jeder Wiederholung abgleichen. Guthaben wird zum Start manuell aufgeladen. Siehe [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) und [P8.20](../concept/P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung).
- Bei Kundenzahlungsausfall an die Zahlung erinnern und eine sichere Aktualisierung des Zahlungsmittels anbieten. Eine begrenzte Überbrückung kommt für die geschuldete Inklusivdomain zuverlässiger Bestandskunden infrage. Kritische Fälle entscheidet der Owner. Siehe [P8.21](../concept/P8-Hosting-und-Domains.md#p821--zahlungsausfall-des-kunden-und-kontrollierte-kulanz).

### DNS, HTTPS und Betriebsstatus

DNS-Änderungen werden im Kundenportal vorab auf Folgen für Website und Mail geprüft. Berechtigte bestätigen kritische Änderungen erneut. Frühere Einstellungen sollen wiederherstellbar sein. Zertifikate werden automatisch verwaltet. Ohne erfolgreiche HTTPS-Prüfung beginnt die Website-Miete nicht. Siehe [P8.22](../concept/P8-Hosting-und-Domains.md#p822--dns-verwaltung-im-kundenportal) und [P8.23](../concept/P8-Hosting-und-Domains.md#p823--automatisches-https-und-zertifikatsverwaltung).

Unter **Systemstatus & Monitoring** sieht der Master Admin betroffene Projekte, gemeinsame Ursachen und den Verlauf. Prometheus und Grafana laufen in der Planung lokal. Bei einem vollständigen VPS-Ausfall können beide lokalen Dienste ausfallen. Deshalb ist vor Produktionsbeginn eine unabhängige Überwachung mit direktem Alarm an den Owner nach [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung) und [P8.50](../concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) vorgesehen. Der Nachweis steht noch aus. Siehe [P8.24](../concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung).

### Welche Wiederherstellung ist gemeint?

| Bedarf | Geplanter Ablauf |
| --- | --- |
| Frühere Fassung einer aktiven Website | ONE 7, BUSINESS 30, PRO 90 Tage. Vollständige Rücknahme innerhalb der tariflichen Historie als neue rücknehmbare Fassung gemäß [P8.3](../concept/P8-Hosting-und-Domains.md#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand). |
| Reaktivierung oder nachträgliche Ablöse | 90 Tage ab Vertragsende gemäß [P5.20](../concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende). Die Frist ist unabhängig von der Domainlaufzeit. |
| Technische Störung | Unter **Backups & Wiederherstellung** Zielprojekt, Stand, Folgen und Freigabe prüfen. Die getrennten Restic-Sicherungen haben eigene Fristen. Sie erweitern die Kundenhistorie nicht. Siehe [P8.25](../concept/P8-Hosting-und-Domains.md#p825--umfang-der-sicherungen-und-wiederherstellung) bis [P8.27](../concept/P8-Hosting-und-Domains.md#p827--änderbare-sicherungs--und-aufbewahrungsintervalle). |

Bei Totalausfall muss der Wiederanlauf auch ohne Master Admin funktionieren. Die Ziele für Kundenwebsites, Plattform und Gesamtsystem liegen bei 2, 4 und 8 Stunden für denselben Ausfall. Das sind interne Planwerte ohne Garantie gemäß [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf).

### Was bedeutet „Sicherung ausstehend“?

Ein Kunde lädt 30 Bilder hoch. Für 29 liegen externe Kopien mit bestätigter Zuordnung zum Projekt vor. Das letzte Bild liegt vorerst auf dem VPS. Es bleibt als ausstehend markiert. Die bisherige Website bleibt online. Die neue Fassung mit diesem Bild wartet auf die Sicherung. Unter **Backups & Wiederherstellung** sind betroffene Dateien, Rückstand, letzte Integritätsprüfung und Fehler vorgesehen. Die endgültige Bestätigung setzt auch die Projektzuordnung voraus. Siehe [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) und [P8.30](../concept/P8-Hosting-und-Domains.md#p830--ausfall-des-externen-sicherungsziels).

### Wann greift der Notbetrieb?

Zehn Minuten Rückstand vor der Störung und sechs Minuten danach ergeben 16 Minuten. Damit ist das interne Ziel von 15 Minuten für Konten, Bestellungen, Anfragen und Änderungen überschritten. Der Owner erhält eine kritische Warnung. In **Systemstatus & Monitoring** sind Ursache, betroffene Funktionen und offene Aufträge sichtbar. Die Domainabfrage bleibt möglich, eine neue Registrierung wartet. Droht der Verlust einer bestehenden Domain, gelten weiterhin [P8.18](../concept/P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust) und [P8.19](../concept/P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall).

Nach einer Störung des externen Speichers prüft MAGICKS Erreichbarkeit, Nachsicherung, Integrität, Datenbank sowie offene Aufträge und Reserven. Bei Erfolg erfolgt die Rückkehr automatisch. Bei Unstimmigkeiten bleiben die betroffenen Funktionen gesperrt, bis der Owner sie geprüft und freigegeben hat. Ein kompletter Serverausfall folgt [P8.28](../concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf). Siehe [P8.31](../concept/P8-Hosting-und-Domains.md#p831--längerer-ausfall-und-verbleibendes-risiko) bis [P8.33](../concept/P8-Hosting-und-Domains.md#p833--rückkehr-in-den-normalbetrieb).

**Kundeninformation.** Bei verzögerten Uploads erscheint ein Hinweis am Upload. Bei längerem Ausfall einer Website erhalten die betroffenen Kunden eine E-Mail. Nach Behebung folgt die Entwarnung. Der Master Admin sieht Empfänger und Versandhistorie, pflegt mehrsprachige Vorlagen und Schwellen und kann Sondermitteilungen senden. Bestätigter Datenverlust wird persönlich eskaliert. Siehe [P8.34](../concept/P8-Hosting-und-Domains.md#p834--kundeninformation-bei-störungen).

### Was passiert, wenn eine Kontaktanfrage nicht ankommt?

1. Anhand der Vorgangsnummer Website, Status und bisherige Versuche prüfen. Die Inhalte bleiben standardmäßig ausgeblendet. Bei unklarem Versandstatus zuerst den Ausgang klären.
2. Bei vorübergehenden Fehlern innerhalb der Frist kontrolliert wiederholen. Bei bestätigtem Fehlschlag ist eine automatische Weiterleitung an eine verifizierte, ausdrücklich freigegebene Ersatzadresse möglich, solange der Inhalt noch vorhanden ist. Die Vertragskontaktadresse dient der Benachrichtigung.
3. Bei dauerhaftem Fehler den Kunden sofort über Portal und Vertragskontakt informieren. Bei offenem Vorgang vor Fristende einmal abschließend warnen. Wiederkehrende Fehler gemäß [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) an den Master Admin melden. Nach Löschung ist ein Neuversand ausgeschlossen. Siehe [P8.35](../concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.37](../concept/P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes).

Der Kunde kann im Portal die Hauptadresse verifizieren, eine Ersatzadresse freigeben und eine Testmail auslösen. Die optionale Eingangsbestätigung an Besucher ist je Formular zunächst aus. Die Weiterleitung geht an das Unternehmen. Dessen Antwort geht an den Besucher. Eine Antwort des Besuchers auf die Bestätigung geht an das Unternehmen. Dafür ist kein MAGICKS-Mail-Postfach erforderlich. Der Master Admin sieht Versandkonfiguration, Auffälligkeiten, blockierte Versuche und tatsächliche Kosten. Geschätzte vermiedene Kosten werden getrennt angezeigt. Siehe [P8.38](../concept/P8-Hosting-und-Domains.md#p838--mehrstufiger-schutz-vor-formularmissbrauch) bis [P8.40](../concept/P8-Hosting-und-Domains.md#p840--versanddomain-und-antwortadressen).

### Wie lange sind Anhänge verfügbar?

Anhänge sind je Formular zunächst ausgeschaltet. Wenn der Kunde sie einschaltet, gelten Anzahl und Gesamtgröße gleichzeitig. Die geschützten Links setzen eine bestandene Sicherheitsprüfung voraus.

| Paket | Dateien je Anfrage | Gesamtgröße je Anfrage |
| --- | ---: | ---: |
| ONE | 3 | 10 MB |
| BUSINESS | 5 | 25 MB |
| PRO | 10 | 50 MB |

Eine Anfrage trifft am Freitag um 17 Uhr ein. Am Montag um 9 Uhr bestätigt der Maildienst die Übergabe für das Unternehmen. Jetzt wird der Text gelöscht. Der Link bleibt bis zum folgenden Montag um 9 Uhr gültig. Die E-Mail nennt den Ablaufzeitpunkt. Löscht der Kunde den Anhang früher, endet der Zugriff sofort. Bei endgültigem Fehlschlag ohne Übergabe werden Text und Anhänge spätestens am ersten Montag um 17 Uhr gelöscht. Das Beispiel nimmt eine Woche ohne Zeitumstellung und die Startwerte aus [P8.37](../concept/P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.43](../concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) an.

Anzahl und Gesamtgröße sind konfigurierbar. Sicherheitsprüfung und geschützte Links sind in allen drei Mietpaketen enthalten. Im Master Admin sind Verbrauch und Kosten sichtbar. Die Dateien belegen keinen Bildplatz der Website. Es entsteht kein Nachrichtenarchiv. Siehe [P8.41](../concept/P8-Hosting-und-Domains.md#p841--optionale-anhänge-im-kontaktformular) und [P8.42](../concept/P8-Hosting-und-Domains.md#p842--inklusivumfang-und-grenzen-pro-anfrage).

### Wer kann einen Anhang öffnen?

Ein weitergeleiteter Link genügt nicht. Die Empfängerin kann die Datei im Portal öffnen, wenn sie für diese Anfrage berechtigt ist. Ohne passenden Portalzugang kann sie einen Einmalcode anfordern. Er geht an die verifizierte Haupt- oder Ersatzadresse, die bei dieser Anfrage tatsächlich für die Übergabe verwendet wurde. Dafür ist kein weiterer kostenpflichtiger Benutzer nötig. Auch der Code verlängert die Abruffrist nicht. Im Master Admin siehst du die Abrufzahlen und fehlgeschlagene Versuche. Der Inhalt bleibt standardmäßig verborgen. Siehe [P8.44](../concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge).

### Was passiert mit einer unzulässigen Datei?

Bei aktivierten Anhängen sind zunächst JPG, JPEG, PNG, WebP, HEIC und PDF vorgesehen. Überprüfe die zentrale Freigabe und die Einstellung des jeweiligen Formulars. Für Word und Excel ist eine zusätzliche Sicherheitsprüfung nötig. Archive und ausführbare Dateien bleiben ausgeschlossen. Siehe [P8.45](../concept/P8-Hosting-und-Domains.md#p845--zulässige-dateiformate-je-formular).

Ein Besucher lädt ein Foto und eine ZIP-Datei hoch. Das Formular markiert die ZIP-Datei und erklärt den Grund. Das Foto und der Text bleiben erhalten. Der Besucher kann die Datei ersetzen oder bewusst ohne sie absenden. Siehe [P8.46](../concept/P8-Hosting-und-Domains.md#p846--fehler-bei-einzelnen-anhängen).

### Welche Frist gilt für welche Datei?

| Situation | Was passiert? |
| --- | --- |
| Das Formular bleibt offen oder das Browserfenster wird geschlossen. | Nach anfangs 60 Minuten ohne Aktivität werden die ungesendeten Dateien gelöscht. Entfernen und ausdrücklicher Abbruch wirken sofort. |
| MAGICKS hat die Anfrage angenommen. | Die Bereinigung ungesendeter Dateien endet für diese Anfrage. Für die Zustellung gelten 72 Stunden ab Eingang. |
| Der Maildienst bestätigt die Übergabe. | Der Nachrichtentext wird gelöscht. Für die freigegebenen Dateien beginnen sieben Tage Abrufzeit. Der Kunde kann sie früher löschen. |
| Auch bei Fristende fehlt eine bestätigte Übergabe. | Text und Anhänge spätestens 72 Stunden nach Eingang löschen, auch bei ungewissem Ausgang. Spätere Meldungen nur noch technisch abgleichen. Siehe [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen). |

Die Zeitwerte sind die vorgesehenen Startwerte aus [P8.37](../concept/P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.43](../concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge) und [P8.47](../concept/P8-Hosting-und-Domains.md#p847--bereinigung-nicht-abgesendeter-uploads). Der Master Admin zeigt Bereinigungen, Speichernutzung und Kosten je Projekt sowie die gesamte VPS-Belegung. Bei knappem Platz zuerst neue Anhänge begrenzen. Bereits angenommene Anfragen bleiben geschützt. Eine Textanfrage bleibt möglich, solange sie sicher gespeichert werden kann. Es wird kein kostenpflichtiges Zusatzpaket automatisch gebucht. Siehe [P8.48](../concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen).

### Wer erfährt von einem Ausfall?

- **Owner.** Informationen erscheinen im Master Admin, Warnungen kommen per E-Mail. Bei einem bestätigten einzelnen Website-Ausfall kommt sofort eine E-Mail und nach 5 Minuten weiterer Störung eine SMS. Bei kritischen Vorfällen kommen sofort beide Meldungen, auch nachts und unabhängig von VPS, KI und Master Admin. Telegram bleibt zurückgestellt. Siehe [P8.49](../concept/P8-Hosting-und-Domains.md#p849--unabhängige-außenüberwachung), [P8.50](../concept/P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners), [P8.67](../concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) und [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner).
- **Betroffene Kunden.** Bei fortdauerndem Website-Ausfall sind ein Portalhinweis nach 5 Minuten, eine E-Mail nach 15 Minuten und ein Update nach 60 Minuten vorgesehen. Danach folgen alle zwei Stunden weitere Meldungen. Bei Behebung enden die Folgemeldungen. Bereits informierte Kunden erhalten eine Entwarnung. Siehe [P8.51](../concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen).
- **Bei vollständigem Serverausfall.** Ein unabhängiger Versandweg soll die Kunden erreichen, auch wenn das Portal ausfällt. Beim Wiederanlauf zuerst die bereits gesendeten Meldungen abgleichen. Cloudflare Workers und Resend sind dafür Prüfkandidaten. Siehe [P8.52](../concept/P8-Hosting-und-Domains.md#p852--kundenversand-bei-vollständigem-serverausfall).

**Wann beginnen die Kundenfristen?** Ist der tatsächliche Beginn zuverlässig belegt, zählt er. Sonst zählt der Zeitpunkt, zu dem MAGICKS den Ausfall bestätigt. Wird um 10:30 Uhr ein seit 10:01 Uhr belegter Ausfall bestätigt, sind Portalhinweis und E-Mail bereits fällig. Die Stufen werden zusammengefasst und die Mail geht sofort einmal heraus. Ist der Beginn unbekannt, wird die Mail bei anhaltender Störung um 10:45 Uhr fällig. Deine Quittierung beeinflusst diese Zeiten nicht. Siehe [P8.51](../concept/P8-Hosting-und-Domains.md#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen).

### Was steht auf der Statusseite?

Öffentlich sind unter der geplanten Adresse status.magicks.de nur übergreifende Informationen vorgesehen. Einzelne Kundendomains bleiben privat. Das Kundenportal zeigt berechtigte eigene Projekte. Du prüfst die Details aller betroffenen Projekte im Master Admin. Siehe [P8.53](../concept/P8-Hosting-und-Domains.md#p853--öffentliche-statusseite-und-private-betriebsansichten).

Wenn eine geplante Wartung den Betrieb beeinträchtigt, informiere möglichst 48 Stunden vorher und beachte die Zeitzonen. Dringende Sicherheitsupdates sind jederzeit möglich. Dauert die Einschränkung über das Wartungsende hinaus an, wird daraus automatisch ein Störungsfall. Siehe [P8.54](../concept/P8-Hosting-und-Domains.md#p854--flexible-wartungsplanung).

### Was sagt eine grüne Anzeige aus?

Grün bedeutet betriebsbereit im zuletzt geprüften Umfang. Bei einer langsamen Website kann die Anzeige gelb sein. Ist das Kontaktformular ausgefallen, liegt trotz erreichbarer Startseite eine orange Teilstörung vor. Kritische Fehler lösen einen Alarm aus. Rot steht für Ausfall, Blau für Wartung und Grau für fehlende verlässliche Daten. Prüfe immer auch den Statustext und den Zeitpunkt. Siehe [P8.57](../concept/P8-Hosting-und-Domains.md#p857--betriebszustände-und-teilstörungen).

Das interne Ziel von 99,9 % gilt für die letzten 365 Tage, bei neuen Websites ab erfolgreicher Veröffentlichung. Vergleiche zusätzlich die letzten 24 Stunden, 7, 30 und 90 Tage. Betrachte die Wartungszeiten getrennt und prüfe auch die Gesamtverfügbarkeit inklusive tatsächlicher Ausfälle während Wartungen. Messlücken bleiben als unbekannt sichtbar. Aus dem internen Ziel allein folgen zum Start weder eine vertragliche Garantie noch eine automatische Gutschrift. Siehe [P8.55](../concept/P8-Hosting-und-Domains.md#p855--internes-verfügbarkeitsziel-für-kundenwebsites) und [P8.56](../concept/P8-Hosting-und-Domains.md#p856--messzeiträume-und-auswertung-der-verfügbarkeit).

### Wie oft prüft MAGICKS eine Website?

Drei gemeinsame Ziele werden extern jede Minute geprüft. Für jede Kundenwebsite ist lokal **alle 30 Minuten** eine leichte Prüfung einschließlich Antwortzeit vorgesehen. Du kannst das Intervall im Master Admin ändern. Bei Auffälligkeiten wird vorübergehend häufiger geprüft. Kurze Störungen zwischen zwei Messungen können unentdeckt bleiben.

Eine Veröffentlichung löst sofort eine Prüfung der ausgelieferten Fassung aus. Nach einer Änderung am Kontaktformular wird gezielt dieses Formular geprüft. Bei einer Beschwerde kannst du die passende Prüfung selbst anstoßen. Die verpflichtende Qualitätssicherung vor Freigaben bleibt bestehen. Siehe [P8.58](../concept/P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen).

### Wie unterscheide ich einen Verdacht von einem Ausfall?

Unter **Systemstatus & Monitoring** prüfst du die betroffene Funktion, die Zeit und die Quelle des Befunds. Bei einem Fehler ist zuerst eine lokale Wiederholung nach 30 Sekunden vorgesehen. Bei erneutem Fehler folgt die externe Gegenprüfung, bei Unklarheit eine weitere Prüfung nach 90 Sekunden ab dem ersten Hinweis. Fehlt die externe Einzelprüfung, beachte die internen Vergleichsbefunde. Ein Widerspruch löst eine interne Warnung aus. Siehe [P8.59](../concept/P8-Hosting-und-Domains.md#p859--fehlalarme-und-ausfallbestätigung) und [P8.62](../concept/P8-Hosting-und-Domains.md#p862--interne-ersatzprüfung-bei-fehlender-externer-gegenprüfung).

Während eines bestätigten Ausfalls wird in den ersten 15 Minuten jede Minute geprüft, danach alle 5 Minuten. **„Wiederherstellung läuft“** bedeutet, dass die erste Prüfung erfolgreich war. Nach 60 Sekunden muss eine zweite Prüfung die Erholung bestätigen. Scheitert sie, laufen die bisherigen Fristen weiter. Nach Bestätigung gilt wieder der normale Takt. Die Zeiten sind einstellbare Startwerte. Siehe [P8.60](../concept/P8-Hosting-und-Domains.md#p860--wiederherstellung-und-automatische-entwarnung) und [P8.61](../concept/P8-Hosting-und-Domains.md#p861--prüfintervalle-während-eines-bestätigten-ausfalls).

### Warum sehe ich trotz erreichbarer Website eine Warnung?

Ab drei bestätigten Ausfällen in 60 Minuten weist eine zusätzliche Warnung auf Instabilität hin. Öffne die verknüpften Vorfälle und vergleiche die einzelnen Ausfallzeiten. Ein Fehler im Formular kann eine gezielte Prüfung anstoßen, auch wenn die Startseite erreichbar ist. Prüfe deshalb, welche Funktion betroffen war. Siehe [P8.63](../concept/P8-Hosting-und-Domains.md#p863--wiederkehrende-kurzstörungen) und [P8.64](../concept/P8-Hosting-und-Domains.md#p864--ereignisbasierte-fehlererkennung-zwischen-prüfungen).

### Warum fehlen ältere Einzelmessungen?

Die geplante Aufbewahrung aus [P8.65](../concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) hält einzelne Messwerte sieben Tage vor. Danach kannst du je nach Alter noch stündliche, tägliche oder monatliche Zusammenfassungen und die Störungshistorie sehen. Eine Messlücke bleibt erkennbar. Kontrolliere vor einer Änderung der Fristen den Speicherverbrauch und die Pflichten zur Löschung. Eine spätere Verlängerung stellt bereits entfernte Rohwerte nicht wieder her.

### Was passiert nach einem Reparaturversuch?

Prüfe bei der Störung, welche Maßnahme freigegeben war, was ausgeführt wurde und mit welchem Ergebnis. Zum Start ist höchstens ein automatischer Versuch je Störung vorgesehen. Auch die automatische Rückkehr zur vorherigen Version zählt. Nach einem Fehlschlag wirst du sofort informiert. Du kannst einzelne automatische Maßnahmen deaktivieren. Eine erneute Aktivierung innerhalb der zulässigen Grenzen gibt für diesen Vorfall keinen weiteren automatischen Versuch frei. Siehe [P8.66](../concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung).

Wenn derselbe Dienst zehn Minuten nach einem automatischen Neustart wieder ausfällt, erhältst du sofort eine Meldung. Auch nach einer Entwarnung bleibt ein weiterer automatischer Neustart bis zum Ende des eingestellten Fensters gesperrt. Der Startwert beträgt 60 Minuten. Für einen unabhängig betroffenen Dienst gilt ein eigenes Zeitfenster. Siehe [P8.68](../concept/P8-Hosting-und-Domains.md#p868--schutz-vor-wiederholten-automatischen-reparaturen).

### Welche Aufgaben soll der interne Assistent später übernehmen?

Der geplante Betriebsassistent aus [P8.67](../concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) ist für dich als Owner gedacht. MIA bleibt für Kunden zuständig. Pro freigegebener Aktion sollst du zwischen **Beraten**, **Unterstützen** nach deiner Bestätigung und **Autonom** innerhalb fester Vorgaben wählen können. Erfordert eine Aktion ausdrücklich menschliche Freigabe, bleibt diese Pflicht bestehen. Die Assistentenfunktion gehört zur späteren Planung. Der direkte Notfallalarm arbeitet unabhängig davon.

### Wie erkenne ich, dass die Überwachung selbst ausgefallen ist?

Alle 60 Sekunden ist ein Lebenszeichen an einen unabhängigen Dienst vorgesehen. Bleiben drei hintereinander aus, soll dich der Dienst direkt alarmieren. Kommen die Signale an, können einzelne Prüfungen trotzdem fehlen. Kontrolliere die überfälligen Prüfungen im Master Admin. Eine graue Anzeige kennzeichnet eine Messlücke. Siehe [P8.69](../concept/P8-Hosting-und-Domains.md#p869--überwachung-der-überwachung).

### Was passiert bei hoher Last?

Prüfe CPU, Arbeitsspeicher und Antwortzeiten zusammen. Zuerst werden weniger dringende Arbeiten verschoben, dann warten neue Erstellungen. Bei kritischer Last pausiert das System aufwendige Arbeiten sicher und alarmiert dich. Verursacht eine einzelne Website die Überlastung, werden gezielt ihre aufwendigsten Anfragen begrenzt. Nach Erholung entfällt der Eingriff automatisch. Es entsteht keine automatische Zusatzrechnung. Siehe [P8.70](../concept/P8-Hosting-und-Domains.md#p870--dynamisches-ressourcenmanagement) und [P8.71](../concept/P8-Hosting-und-Domains.md#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites).

### Wo liegen die Bilder?

Für interne Tests reicht der lokale Speicher eines eigenen VPS. Zum Produktionsstart ist ein externer Objektspeicher vorgesehen. Bevorzugt wird Cloudflare R2. Über media.magicks.de und Cloudflare CDN Free sollen Besucher nur freigegebene Fassungen erhalten. Originale, Logoquellen und Entwürfe bleiben im privaten Projektbereich. Die verschlüsselte externe Sicherung bleibt zusätzlich erforderlich. Siehe [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) und [P8.75](../concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung) bis [P8.77](../concept/P8-Hosting-und-Domains.md#p877--mandantentrennung-im-objektspeicher).

### Ein Bild ist veraltet oder fehlt. Was prüfe ich?

Vergleiche die freigegebene Fassung, die Dateiversion, die optimierte Variante und den letzten Abgleich. Bei Bedarf den betroffenen Cache gezielt leeren. Fällt die Medienauslieferung aus, sollen wichtige Bilder über den VPS verfügbar bleiben. Sonst erscheint ein Platzhalter. Nach der Erholung wechselt die Auslieferung zurück. Zusätzliche Kontrollen sind täglich vorgesehen. Gesperrte Bilder bleiben auch bei einer Wiederherstellung gesperrt. Siehe [P8.72](../concept/P8-Hosting-und-Domains.md#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), [P8.73](../concept/P8-Hosting-und-Domains.md#p873--automatische-bildoptimierung), [P8.78](../concept/P8-Hosting-und-Domains.md#p878--intelligenter-medien-notbetrieb) und [P8.79](../concept/P8-Hosting-und-Domains.md#p879--ereignisbasierte-synchronisierung).

### Muss der Kunde alle 50 Dateien erneut hochladen?

Waren 38 vollständig übertragen, bleiben noch 12 übrig. MAGICKS setzt möglichst automatisch bei den fehlenden Teilen fort. Prüfe den Fortschritt je Datei und den Gesamtstand. „Dateien empfangen – endgültige Speicherung ausstehend“ bedeutet, dass die Dateien angekommen sind. Erst nach geprüfter Speicherung und unabhängiger Sicherung samt Projektzuordnung ist die endgültige Bestätigung möglich. Siehe [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele), [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) und [P8.81](../concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads).

### Welche Dateien bereinigt MAGICKS automatisch?

| Situation | Vorgesehene Regel |
| --- | --- |
| Unvollständige Übertragung im Kundenportal | Nach 24 Stunden Inaktivität die unvollständigen Reste bereinigen. Für ungesendete Besucherformulare gelten separat 60 Minuten nach [P8.47](../concept/P8-Hosting-und-Domains.md#p847--bereinigung-nicht-abgesendeter-uploads). |
| Die ganze Datei wartet auf Speicherung oder Sicherung | Geschützt halten. Nach geprüftem Abschluss die vorübergehende Kopie entfernen. |
| Eine Bildvariante wird nicht mehr verwendet | Erst nach Wegfall aller geschützten Verwendungen 30 Tage warten und vor dem Löschen erneut prüfen. Eine erneute Verwendung hebt die Vormerkung auf. |
| Bewusst gespeichertes Original | Auch ohne Einbindung in eine Seite in der Mediathek erhalten. |

Die Zeitangaben sind konfigurierbare Startwerte. Für geschützte Versionen, Sperren und zwingende Löschung gelten eigene Regeln. Siehe [P8.74](../concept/P8-Hosting-und-Domains.md#p874--automatische-speicherbereinigung), [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) und [P8.81](../concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads).

### Wie ersetze ich nur eines von drei identischen Bildern?

Die betroffenen Seiten anzeigen lassen und nur die gewünschte Verwendung auswählen. Die Vorschau zeigt, ob die übrigen Seiten unverändert bleiben. Bei einer Entfernung auf allen Seiten auf Lücken achten. MIA kann bei der Auswahl helfen. Die bestehende Freigabe bleibt erforderlich. Siehe [P8.82](../concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung).

### Eine weitere Seite verwendet inzwischen das Bild. Was passiert?

Du hast alle drei angezeigten Verwendungen ausgewählt. Inzwischen ist eine vierte hinzugekommen. Prüfe die aktualisierte Auswahl, bevor du den Austausch bestätigst. Nur die betroffene Änderung wartet. MIA kann den Unterschied erklären. Siehe [P8.83](../concept/P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen).

### Wie bekomme ich ein gelöschtes Bild zurück?

Im Papierkorb der Mediathek siehst du die verbleibende Zeit. Der Startwert beträgt 30 Tage. Hole die Datei zurück und prüfe sie zunächst privat. Erst nach erneuter Freigabe darf das Bild wieder öffentlich erscheinen. Beim Leeren des Papierkorbs bleiben geschützte Fassungen und Sperren berücksichtigt. Die ebenfalls 30 Tage für ungenutzte Bildvarianten beginnen gesondert nach der letzten geschützten Verwendung. Siehe [P8.74](../concept/P8-Hosting-und-Domains.md#p874--automatische-speicherbereinigung) und [P8.84](../concept/P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien).

### Warum habe ich noch Speicher, aber keine freien Bildplätze?

Speicher und veröffentlichte Bilder haben getrennte Grenzen. Ein Original mit 10 MB in der Mediathek belegt auch bei drei Einbindungen nur 10 MB und einen Bildplatz. Im Papierkorb zählt es weiter zum Speicher. Ein ausschließlich historisches Bild zählt bei beiden Grenzen nicht. Bei BUSINESS lassen sich auch bei 100 veröffentlichten Bildern Motive ersetzen, wenn genügend Speicher frei ist und die neue Fassung höchstens 100 verschiedene Bilder enthält. Siehe [P8.85](../concept/P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers), [P8.89](../concept/P8-Hosting-und-Domains.md#p889--inklusivspeicher-der-website-tarife) und [P8.92](../concept/P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents).

### Warum wartet mein Upload?

Vergleiche belegten, reservierten und verfügbaren Speicher. Bei 500 MB Rest und einer Reservierung von 400 MB bleiben vorerst 100 MB frei. Beim Abbruch wird der ungenutzte Anteil wieder verfügbar. Bereits vollständig übertragene Dateien, die noch auf ihre Sicherung warten, bleiben berücksichtigt. Siehe [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers), [P8.81](../concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads) und [P8.93](../concept/P8-Hosting-und-Domains.md#p893--speicherreservierung-bei-parallelen-uploads).

Bei 80 % Belegung ist ein Hinweis im Portal vorgesehen, bei 95 % zusätzlich eine E-Mail. Bei 100 % sind weitere Uploads mit zusätzlichem Speicherbedarf gesperrt. Du kannst große Dateien prüfen, den Papierkorb leeren oder offene Übertragungen abwarten. Bei einer Serie kannst du vorhandene Dateien wiederverwenden oder eine kleinere Auswahl bestätigen. MAGICKS verwirft keine Dateien stillschweigend. Siehe [P8.86](../concept/P8-Hosting-und-Domains.md#p886--speicherwarnungen-und-speichergrenzen), [P8.94](../concept/P8-Hosting-und-Domains.md#p894--sammeluploads-bei-unzureichendem-speicherplatz) und [P8.95](../concept/P8-Hosting-und-Domains.md#p895--erkennung-doppelter-dateien).

### Welches Medienpaket passt?

Prüfe den Bedarf an Speicher und an Bildplätzen gemeinsam. Die aktuellen Planwerte findest du im [Pricebook](../concept/P2-Pricebook.md#p25--zusatzleistungen). Für den Kunden gelten seine Vertragskonditionen. Ein zusätzliches Paket mit 5 GB und 100 Bildern kostet im Beispiel 6,90 € netto monatlich. Wenn bereits ein solches Paket gebucht ist, sind zwei kleine Pakete für zusammen 13,80 € teurer als eines mit 10 GB und 200 Bildern für 9,90 €. MIA darf den Wechsel erklären. Nur der berechtigte Kunde kann ihn verbindlich bestätigen. Siehe [P8.87](../concept/P8-Hosting-und-Domains.md#p887--kostenpflichtige-speichererweiterungen), [P8.88](../concept/P8-Hosting-und-Domains.md#p888--kombinierte-medienpakete) und [P8.96](../concept/P8-Hosting-und-Domains.md#p896--empfehlung-der-günstigsten-passenden-medienpakete).

### Was zahle ich beim Wechsel mitten im Monat?

Im Beispiel ohne Rabatt steigt der Monatspreis der Erweiterung von 6,90 € auf 9,90 €. Bei genau einer halben verbleibenden Abrechnungsperiode beträgt der Aufpreis 1,50 € netto. Du siehst ihn vor der Bestätigung. Nach erfolgreicher Buchung kannst du die Erweiterung sofort nutzen. Der Rechnungstermin bleibt gleich. Jahreszahlung und Pause werden gesondert geklärt. Siehe [P8.97](../concept/P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen).

### Was passiert nach einer Verkleinerung?

Bei 12 GB Nutzung und künftig 5 GB fehlen 7 GB. Der Hinweis erscheint bereits bei der Kündigung des Zusatzpakets. Die zunächst 30 Tage Übergangsfrist beginnen erst mit der Umstellung. Website und Kontaktformulare bleiben bei laufendem Vertrag aktiv. Texte kannst du weiterhin ändern. Du kannst Dateien herunterladen, aufräumen oder ein passendes Paket buchen. Die Überschreitung löst weder eine Löschung noch eine Zusatzrechnung aus.

Wenn die Grenze nach Ablauf der Frist weiterhin überschritten ist, erhält der Kunde eine Erinnerung. Der Master Admin zeigt die betroffene Website und die tatsächlichen Mehrkosten. Der Owner kann individuell Kulanz gewähren. Sobald wieder Platz frei ist, sind entsprechende Uploads automatisch möglich. Für Bildplätze gilt die jeweilige Grenze gesondert. Siehe [P8.90](../concept/P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](../concept/P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente).

### Warum ist mein Medienpaket noch nicht verfügbar?

„Buchung eingegangen – Freischaltung läuft“ bedeutet, dass die Bestätigung vorliegt. Bitte nicht erneut bestellen. Der Aufpreis beginnt erst, wenn Speicher und Bildplätze zusammen nutzbar sind. Bis dahin kannst du als Hauptbenutzer die ausstehende Freischaltung kostenlos stornieren. Nach erfolgreicher Aktivierung erhältst du eine Bestätigung. Siehe [P8.98](../concept/P8-Hosting-und-Domains.md#p898--vollständige-freischaltung-von-medienpaketen) und [P8.99](../concept/P8-Hosting-und-Domains.md#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung).

**Hinweis für den Master Admin.** Beim offenen Auftrag den Ausgang vor jedem weiteren Versuch klären. Startwerte sind sofort, nach 1 und 5 Minuten, Alarm nach 15 Minuten, automatisches Storno nach 24 Stunden nur bei eindeutigem Fehlschlag. Bei unklarem Ausgang gesondert prüfen. Den Vorgang und etwaige Rechnungskorrekturen nachvollziehen.

### Warum muss ich ein weiteres Paket nochmals bestätigen?

Bei einem identischen Paket innerhalb von 24 Stunden zeigt MAGICKS die bisherige Buchung, die neuen Gesamtgrenzen und die monatlichen Gesamtkosten. So kannst du nach [P8.100](../concept/P8-Hosting-und-Domains.md#p8100--schutz-vor-versehentlichen-mehrfachbuchungen) bewusst erweitern oder abbrechen. Bei einem Doppelklick entsteht nur eine Bestellung.

### Was können meine Mitarbeiter erledigen?

Sie können mit MIA sprechen, Änderungen beauftragen, Vorschauen ansehen und Medien verwalten. Als Hauptbenutzer verwaltest du Benutzer, Vertrag und Rechnungen. Du entscheidest über Kosten und notwendige manuelle Veröffentlichungsfreigaben. Der Modus gilt für die gesamte Website. Im Standard können einfache Änderungen wie Öffnungszeiten nach Prüfung automatisch online gehen. Preisänderungen brauchen dort deine Freigabe. Siehe [P8.101](../concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) und [P8.102](../concept/P8-Hosting-und-Domains.md#p8102--veröffentlichung-bei-mehreren-benutzern).

### Wie lade ich jemanden ein oder ersetze eine Person?

Vorname, Nachname und E-Mail-Adresse genügen. Bei Mehrkosten bestätigst du den Preis vor dem Versand. Nach 3 Tagen erinnert MAGICKS einmal an die offene Einladung. Nach 7 Tagen verfällt sie. Du kannst sie zurückziehen oder erneut senden. Kosten für einen neuen Zusatzplatz entstehen anteilig ab erfolgreicher Aktivierung.

Mit „Benutzer ersetzen“ nutzt du denselben Platz weiter. Der alte Zugriff endet sofort. Bei ersatzlosem Entfernen reduziert MAGICKS ungenutzte Zusatzplätze zum Periodenende und bestätigt die Ersparnis. Bis dahin kannst du bezahlte Plätze erneut verwenden. Siehe [P8.103](../concept/P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen), [P8.104](../concept/P8-Hosting-und-Domains.md#p8104--automatische-anpassung-bezahlter-benutzerplätze) und [P8.105](../concept/P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer).

### Kann ich mit einem Konto mehrere Websites betreuen?

Ja. Wähle das Unternehmen und die Website. Bei nur einer Website entfällt die Auswahl. Beim Login öffnet sich die zuletzt verwendete Website, sofern du noch Zugriff hast. Laufende Änderungen bleiben beim ursprünglichen Auftrag. Dein persönliches MIA-Gespräch gehört zur jeweiligen Website. Siehe [P8.106](../concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites).

### Wer kann meinen Chat und meine Dateien sehen?

Dein Gespräch bleibt im Kundenportal privat, auch wenn du darin mehrere Themen besprichst. Das Team sieht den Auftrag mit den dafür benötigten Angaben und dem Status. Aus einer internen Kalkulation kann MIA beispielsweise freigegebene Verkaufspreise übernehmen. Die Kalkulation bleibt privat. Ein ausdrücklich für die Website bestimmtes Logo wird Teil der Mediathek. Ist der Zweck unklar, fragt MIA nach. Siehe [P8.107](../concept/P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) und [P8.108](../concept/P8-Hosting-und-Domains.md#p8108--private-chat-anhänge-und-gezielte-übernahme).

Ein 10-MB-Bild im Chat und in der Mediathek zählt zusammen 10 MB. Der Hauptbenutzer sieht den Verbrauch privater Anhänge als Summe. Eigene Dateien kannst du einzeln verwalten. Siehe [P8.109](../concept/P8-Hosting-und-Domains.md#p8109--einmalige-speicheranrechnung-für-chat-anhänge).

### Was geschieht nach dem Entfernen eines Benutzers?

Der Zugang zur betroffenen Website endet sofort. Der Nachfolger erhält keinen fremden Chat. Innerhalb von 30 Tagen können bei Rückkehr derselben Person noch vorhandene private Daten wiederhergestellt werden. Danach werden ausschließlich private Anhänge gemäß [P8.110](../concept/P8-Hosting-und-Domains.md#p8110--private-anhänge-nach-entzug-des-website-zugangs) vorbehaltlich der Aufbewahrungsregeln entfernt. Gemeinsame Medien und andere Websites bleiben erhalten.

### Was bleibt, wenn ich meinen Chat lösche?

Du kannst auch nur einzelne Anhänge entfernen. Beim Löschen des Gesprächs verschwindet der Verlauf. Ausschließlich private Anhänge kommen zunächst für 30 Tage in deinen privaten Papierkorb. Bis zur endgültigen Entfernung belegen sie Speicher. Gemeinsame Medien, die Website, bestätigte Firmenangaben und notwendige Nachweise bleiben erhalten.

Ein laufender Auftrag verwendet die dafür gesicherten Angaben. Fehlt etwas, fragt MIA gezielt nach. Nach einem Mitarbeiterwechsel erhält der Hauptbenutzer die offene Frage. Siehe [P8.111](../concept/P8-Hosting-und-Domains.md#p8111--gespräch-oder-einzelne-anhänge-löschen) und [P8.112](../concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern).

### Woran erkenne ich, ob der Server ausreicht?

Unter **Systemstatus & Monitoring** siehst du die aktuellen Werte und deren Verlauf. Vergleiche etwa die Dauer laufender Builds mit den Antwortzeiten der Kundenseiten. Bei einem Engpass zeigt MAGICKS günstigere Verbesserungen, den erwarteten Nutzen eines Ausbaus und die monatlichen Mehrkosten. Du entscheidest über jeden Ausbau. Der spätere Grok-Bot soll die Daten regelmäßig mit Kosten und Margen abgleichen. Siehe [P8.113](../concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) und [P8.114](../concept/P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit).

### Die Domain läuft vor dem bezahlten Website-Ende ab. Wer zahlt?

Läuft die enthaltene Standarddomain am 10. Juli aus und die gekündigte Website bis 31. Juli, übernimmt MAGICKS die nötige Verlängerung. Es entsteht kein neues Kundenabo. Bei Transfer oder abweichender Weisung den Vorgang vorab prüfen. Siehe [P8.115](../concept/P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende).

### Wer kann die Domain umstellen?

Nur der Hauptbenutzer der Website kann den Auftrag freigeben. Andere können über MIA anfragen. Gib keinen Transfercode im Chat ein. Prüfe Website, HTTPS, Mail und weitere Dienste vor Kündigung des alten Hostings. Bei einem bestätigten Fehler nur eigene Änderungen im genehmigten Umfang zurücknehmen. Bei unklarer Lage oder zwischenzeitlichen fremden Änderungen den Vorgang anhalten und melden. Siehe [P8.116](../concept/P8-Hosting-und-Domains.md#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](../concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer).

### Was passiert nach einem kritischen Alarm?

Ohne Bestätigung folgen nach 5 Minuten eine SMS, nach 15 Minuten E-Mail und SMS, nach 30 Minuten eine SMS und danach stündlich eine E-Mail. Mit deiner Quittierung stoppst du die persönlichen Erinnerungen. Der Vorfall bleibt bis zur bestätigten Behebung offen. Die Kundenmeldungen haben eigene Fristen. Siehe [P8.118](../concept/P8-Hosting-und-Domains.md#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](../concept/P8-Hosting-und-Domains.md#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme).

Beim bevorzugten Prüfkandidaten HetrixTools Free das SMS-Guthaben im Blick behalten. Bei 20 oder weniger Credits warnen. Ohne Guthaben sind SMS nicht verfügbar. Ab Tag 60 an die rechtzeitige Anmeldung innerhalb von 90 Tagen erinnern. Die tatsächliche Eignung ist noch nachzuweisen. Siehe [P8.119](../concept/P8-Hosting-und-Domains.md#p8119--externe-alarmierung-und-sms-guthaben).

### Wie lese ich den Wiederanlaufbericht?

Vergleiche die Ist-Zeiten ab belegtem Ausfallbeginn, sonst ab technischer Bestätigung, mit den internen Zielen von 2, 4 und 8 Stunden. Die Zeiten laufen parallel. Prüfe Wartezeiten, Datenstand und Abweichungen. Die geplanten täglichen Integritätsprüfungen, monatlichen Stichproben und halbjährlichen Vollproben haben unterschiedliche Zwecke. Siehe [P8.121](../concept/P8-Hosting-und-Domains.md#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) und [P8.122](../concept/P8-Hosting-und-Domains.md#p8122--regelmäßige-wiederherstellungsproben).

### Was tun, wenn die Übergabe einer Website unerwartet angekündigt wird?

Brich einen nicht veranlassten Wechsel vor Vollzug ab und melde den Verdacht über einen bekannten Zugang. Prüfe die betroffene Website und deine Sitzungen. Bei verlorenem Zugriff ist eine gesonderte Prüfung nötig. Eine E-Mail allein überträgt keine Rechte.

Der bisherige Hauptbenutzer bestätigt die konkrete Person mit einem vorhandenen starken Verfahren. Der Nachfolger muss annehmen. Die bisherige Adresse wird informiert. Während der 24 Stunden ist ein Widerruf möglich. Vertrag, Domaininhaber und private Chats bleiben unverändert. Siehe [P8.124](../concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) und [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit).

---

## Grenzen dieser Hilfe

- Erklärt **beschlossene Zielregeln**, nicht implementierte Funktionen
- Keine Rechtsberatung (Impressum/Datenschutz nur Vorhandensein)
- Erweiterung mit Suche/Kontext: **[P10](../MASTERPLAN.md)** Master Admin nach Implementierungsfreigabe (**P10B** = nur Kundenmanagement/CRM, separate Planung)

Bei Lücken: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md) ergänzen, nicht selbst beschließen ([AGENTS.md](../../AGENTS.md)).