# MAGICKS · P8 · Hosting, Veröffentlichung, Domains und Betrieb

**Stand:** P8.1–P8.124 fachlich abgeschlossen · Entscheidungs-Snapshot **2027-01-01** · **Mit PR #23 übernommen**
**Typ:** Planungsdokument — **keine** Implementierung, Beschaffung, Deploy oder Betriebsfreigabe durch diese Doku

Die 124 bestätigten Planungspunkte schließen P8 fachlich ab. Auf dem Stand von PR #22 ergänzen [P8.113](#p8113--systemstatus-und-bedarfsgerechter-ausbau) bis [P8.124](#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) Ausbau und Kosten, den künftigen Betriebsassistenten, Domainwechsel, persönliche Alarme, Wiederanlauf, Formularzustellung und den sicheren Wechsel des Hauptbenutzers. Ab Produktion sind gemäß [P8.75](#p875--austauschbare-speicheranbindung) ein externer Objektspeicher und gemäß [P8.26](#p826--getrennter-backup-speicher-und-restic) eine unabhängige Sicherung erforderlich. Alle 124 Prüffälle sind **GEPLANT**. Der [Abschlussabgleich](../MASTERPLAN.md#abschlussabgleich-p8) ordnet offene Nachweise zu. Keine Betriebsfreigabe oder automatische Folgephase.

**Vorgänger:** [P7B.1–P7B.27](P7B-Testlabor.md) (Testlabor, Planung) · Register [DEC-P8-1-001](../decisions/REGISTER.md#dec-p8-1-001) … [DEC-P8-124-001](../decisions/REGISTER.md#dec-p8-124-001)

**Abgrenzung:** [P2](P2-Pricebook.md) Tarife und Vertragsversionen · [P3](P3-Kundenreise.md) Mietbeginn · [P4](P4-Website-Engine.md) Versionen · [P5](P5-Aenderungen.md) Kündigung · [P7A](P7A-Evaluierung.md) Nachweise Isolation/Ausbau · Einzelheiten zu Betrieb, Verträgen und Freigaben stehen bei den [offenen Nachweisen](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl). P9 bis P12 bleiben spätere Planungsaufgaben.

---

## P8.1 · Eigener Hostinger-VPS und bedarfsabhängiger Ausbau

**BESCHLOSSEN (Konzept)** · [DEC-P8-1-001](../decisions/REGISTER.md#dec-p8-1-001) · **PF-P8-01** · **GEPLANT**

Start mit einem **eigenen, ausschließlich für MAGICKS vorgesehenen Hostinger-VPS**. Richtgröße KVM 4 mit vier virtuellen CPUs, 16 GB RAM und 200 GB Speicher als Planwert. Der vorhandene gleichnamige SYNQDRIVE-Server bleibt ausgeschlossen, siehe DEC-P0-001. Plattform, Backend, eigene PostgreSQL-Datenbank, Kundenwebsites und isolierte KI-Erstellung sollen anfangs auf diesem einen neuen System laufen. Supabase bleibt eine spätere Option. Entwicklung und interne Tests beginnen mit lokalem Medienspeicher ohne Cloudflare. Zum Produktionsstart ist externer S3-kompatibler Objektspeicher für Medien nach [P8.75](#p875--austauschbare-speicheranbindung) erforderlich. R2 ist bevorzugt und Cloudflare CDN Free für öffentliche Medien nach [P8.76](#p876--auslieferung-von-bildern-und-medien) vorgesehen. Für interne Tests wird die Sicherung auf dem eigenen VPS simuliert. Unmittelbar vor Produktion die unabhängige externe Sicherung einrichten und den Wiederanlauf prüfen. Siehe [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung) bis [P8.29](#p829--datenverlust-und-sicherungsziele).

Der Ausbau richtet sich nach dem nachgewiesenen Bedarf. Cloudflare for SaaS kann später Kundendomains vor den weiterhin bei Hostinger liegenden Ursprung schalten. Der eigentliche Hostingwechsel ist eine gesonderte spätere Entscheidung. Weitere Ausbaustufen sind ein separater Entwicklungs- und Test-VPS, schrittweise Auslagerung einzelner Kundenwebsites zu Cloudflare, ein eigener PostgreSQL-VPS und schließlich Redundanz. Workers for Platforms bleibt eine spätere Option für besondere Funktionen. Keine feste Migrationspflicht. Hardware, Kosten, Standort, Last und Sicherheitsnachweise vor dem Betrieb prüfen.

Die Nachweise aus P7A.9.22 und P7A.11.4 bleiben erforderlich. Bei unzureichender Isolation oder Lastproblemen haben Schutz der Live-Websites und nötigenfalls frühere Trennung von Erstellung und Tests Vorrang. Vor Erweiterungen Messwerte, Engpass, Optimierungsmöglichkeiten, erwartete Wirkung und zusätzliche Kosten im Master Admin zeigen. Erweiterung nur nach Owner-Freigabe. Ist-Zustände, Verlauf und Empfehlungen beschreibt [P8.113](#p8113--systemstatus-und-bedarfsgerechter-ausbau).

---

## P8.2 · Gemeinsamer Webserver mit getrennten Kundenprojekten

**BESCHLOSSEN (Konzept)** · [DEC-P8-2-001](../decisions/REGISTER.md#dec-p8-2-001) · **PF-P8-02** · **GEPLANT**

Ein gemeinsamer Webserver bedient mehrere Kundenwebsites. Jede Website erhält einen eigenen Projektbereich für Dateien, Medien, Entwürfe und Versionen. Eine freigegebene Domain führt eindeutig zum richtigen Projekt. Unklare oder fremde Zuordnungen dürfen keine fremde Website ausliefern. Gemeinsame PostgreSQL-Datenbank mit strikter Mandanten-, Projekt- und Rechteprüfung. Kontaktformulare, Statistik und Mailfunktionen nutzen gemeinsame, fachlich getrennte Dienste. Die Projektgrenzen gelten auch für Aufträge, Sicherungen, Wiederherstellung und spätere Einzelmigrationen.

Ein temporärer Entwicklungsauftrag gleichzeitig als Startwert, weitere Aufträge in die vorhandene Warteschlange. Docker und gVisor bleiben Planwerte gemäß P7A.9.22. Kein dauerhafter Server pro Kunde. Begrenzte Ressourcen und Netzwege. Generierter Code erhält keinen Zugang zu Kunden- oder Produktivdatenbanken, auch nicht zur Datenbank des eigenen Projekts, zu Schlüsseln, fremden Projekten oder Serververwaltung. Frische, getrennte QA-Umgebung, geschützte Vorschau auf separatem Web-Ursprung, keine echten Außenwirkungen. Backend steuert die Freigabe und entfernt temporäre Umgebungen nach Sicherung der notwendigen Nachweise.

Für die gemeinsame Laststeuerung gelten [P8.70](#p870--dynamisches-ressourcenmanagement) und [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites). Die Projektgrenzen erstrecken sich nach [P8.77](#p877--mandantentrennung-im-objektspeicher) auf private und veröffentlichte Medien.

---

## P8.3 · Versionsbasierte Veröffentlichung und Rückkehr zum letzten sicheren Stand

**BESCHLOSSEN (Konzept)** · [DEC-P8-3-001](../decisions/REGISTER.md#dec-p8-3-001) · **PF-P8-03** · **GEPLANT**

Jede Änderung als getrennte Fassung vorbereiten. Die bisherige Website bleibt während Erstellung und Prüfung online. Nur die konkret geprüfte Fassung nach unabhängiger QA und erforderlicher Freigabe umschalten. Regulär bestätigt der Kunde. Eine automatische Veröffentlichung ist nur bei ausdrücklicher Wahl und bestandener Pflichtprüfung zulässig. Vorherigen Stand sichern. Danach Erreichbarkeit, richtige Kundendomain, HTTPS und wesentliche Funktionen prüfen. Bei kritischem Fehler automatisch zur letzten funktionierenden Version zurückkehren, erneut prüfen und den Vorfall im Master Admin dokumentieren. Fehlt bei der Erstveröffentlichung ein solcher Stand, Vorgang stoppen, korrigieren und erneut prüfen.

Die erste erfolgreiche Veröffentlichung auf der vereinbarten Kundendomain startet genau einmal die erste Website-Mietperiode. Bestellung, Zahlungsmittelprüfung, Vorschau, Fehler, Rückkehr und spätere Updates lösen keinen weiteren Mietbeginn aus. Eine erfolgreiche Veröffentlichung erzeugt die nachvollziehbare Version gemäß P4.12. Im aktiven Abo gelten ONE 7, BUSINESS 30, PRO 90 Tage Versionshistorie. Die vollständige Wiederherstellung innerhalb dieser Frist bleibt inklusive und erzeugt eine rücknehmbare Fassung. Aktuelle operative Daten und Sicherheitsupdates erhalten. Die technische Aufbewahrung und die 90 Tage nach Vertragsende haben eigene Zwecke und Fristen gemäß [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle).

Vor dem Umschalten die passenden Dateiversionen und Notfallkopien nach [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) und [P8.79](#p879--ereignisbasierte-synchronisierung) prüfen. Eine Sperre bleibt auch bei Rückkehr zum letzten sicheren Stand wirksam. Die Verwendung von Medien in der Versionshistorie ist nach [P8.74](#p874--automatische-speicherbereinigung) und [P8.82](#p882--intelligente-verwendungsverwaltung) zu berücksichtigen.

---

## P8.4 · Schlankes MAGICKS Domain-Gateway

**BESCHLOSSEN (Konzept)** · [DEC-P8-4-001](../decisions/REGISTER.md#dec-p8-4-001) · **PF-P8-04** · **GEPLANT**

Ein zentraler Dienst bündelt die Anbieteranbindungen. Er prüft Verfügbarkeit sowie Registrierungs-, Transfer- und Verlängerungskosten, koordiniert Registrierung, Verlängerung, Transfer, DNS und HTTPS und schützt vorhandene Mailkonfigurationen. MIA, Kundenportal und Master Admin verwenden denselben kontrollierten Ablauf entsprechend ihren Rechten. Bestehende Domains lassen sich ohne Transfer verbinden. Bei einem freiwilligen Transfer und bei Neuregistrierung bleibt der Kunde Domaininhaber. Die Übertragbarkeit seiner Domain ist unabhängig von der Website-Ablöse.

Vor der Bestellung nur abfragen. Kostenpflichtige Registrierung erst nach verbindlicher Bestellung, erfolgreich geprüftem Zahlungsmittel, erforderlicher Bestätigung und gegebenenfalls vereinbarter Vorauszahlung. Bei Änderung der angebotenen Verfügbarkeit oder des Preises erneut bestätigen lassen. Die Anbieterwahl bleibt erweiterbar. Für den Start gilt die nachfolgende Präzisierung auf **zwei** Anbindungen.

---

## P8.5 · Zwei direkt eingeplante Anbieter

**BESCHLOSSEN (Konzept)** · [DEC-P8-5-001](../decisions/REGISTER.md#dec-p8-5-001) · **PF-P8-05** · **GEPLANT**

INWX und Openprovider werden beide ab dem geplanten Start vollständig für das Domain-Gateway vorgesehen. INWX ist der bevorzugte Hauptanbieter. Openprovider ist von Beginn an aktive Alternative und Ersatzweg und kann für einzelne Endungen die erste Wahl sein. Die frühe Überlegung, nur einen Anbieter zu integrieren, ist damit überholt. Keine automatische Übertragung bestehender Bestände. Vor realer Nutzung die je Endung benötigten API-Funktionen, Berechtigungen für Registrierungen im Kundennamen, Vertrags- und Resellerbedingungen, Datenwege, Fristen, Währungen und effektiven Kosten prüfen. Keine ungeprüften Aktions-, Mengen- oder Mitgliedspreise als allgemeine Einkaufspreise übernehmen.

---

## P8.6 · Anbieterauswahl je Domainendung

**BESCHLOSSEN (Konzept)** · [DEC-P8-6-001](../decisions/REGISTER.md#dec-p8-6-001) · **PF-P8-06** · **GEPLANT**

| Endung | Bevorzugt bei neuer Registrierung | Vorab freigebbarer Ersatzweg |
| --- | --- | --- |
| .de | INWX | Openprovider |
| .at | INWX | Openprovider |
| .ch | INWX | Openprovider |
| .eu | INWX | Openprovider |
| .com | Openprovider | INWX |

Das Gateway vergleicht regelmäßig Einkaufspreise und Folgekosten und zeigt begründete Empfehlungen. Dauerhafte Änderungen der Zuordnung entscheidet der Owner. Bei Ausfall darf ein vorab freigegebener Ersatzweg für eine neue Registrierung automatisch greifen, wenn Preis, Berechtigungen, Kundenzustimmung und Sicherheitsbedingungen weiterhin passen. Bei unklarem Ausgang nach dem Versand zuerst beim ursprünglichen Anbieter abgleichen. Keine Doppelregistrierung und kein kostenpflichtiger Versuch auf Verdacht. Die Verlängerung einer bestehenden Domain erfolgt beim tatsächlich zuständigen Anbieter. Ein Wechsel benötigt einen eigenen kontrollierten Transfer.

---

## P8.7 · Masterdaten → Domain-Gateway

**BESCHLOSSEN (Konzept)** · [DEC-P8-7-001](../decisions/REGISTER.md#dec-p8-7-001) · **PF-P8-07** · **GEPLANT**

Die geplante Seite **Masterdaten → Domain-Gateway** im [Master Admin](../MASTERPLAN.md#p10--master-admin--kundenportal-planung) umfasst fünf Bereiche. Die [Admin-Hilfe](../admin/HILFE.md#domains-veröffentlichung-betrieb-p8--planung) beschreibt typische Fälle.

1. **Anbieterübersicht** mit API-Status, Guthaben, verwalteten Domains und Aktivierung oder Deaktivierung unter Berücksichtigung laufender Aufträge und Bestände.
2. **Preisvergleich und Steuerung** mit Registrierung, Verlängerung, Transfer, Währung, Preisstand, bevorzugtem Anbieter, freigegebenem Ersatzweg und Optimierungsvorschlägen.
3. **Manuelle Domainabfrage** für den Owner über denselben Abfragedienst wie MIA. Wunschname oder ganze Domain, mehrere Endungen, Verfügbarkeit, Einkaufspreis und Anbieter. Auf Wunsch KI-Namensvorschläge. Einen unklaren Status sichtbar machen. Die Abfrage erzeugt weder Bestellung noch Registrierung. Interne Einkaufspreise bleiben intern.
4. **Domainverwaltung** mit Kunde, Website, Anbieter, Datum der Registrierung, Fristen, Verlängerungsstatus, DNS, HTTPS, Fehlern und offenen Aktionen.
5. **Protokoll und Überwachung** mit Transfers, Registrierungen, Anbieterwechseln, Fehlern, Kostenverlauf und Guthabenwarnungen. Leistungen und technische Aktionen bleiben nachvollziehbar, ohne Geheimnisse zu protokollieren.

---

## P8.8 · Inklusivdomain und dynamische Preisgrenzen

**BESCHLOSSEN (Konzept)** · [DEC-P8-8-001](../decisions/REGISTER.md#dec-p8-8-001) · **PF-P8-08** · **GEPLANT**

Jede gemietete Website umfasst eine reguläre Standarddomain. Die festen Endungen gemäß P8.9 sind grundsätzlich inklusive. Weitere unterstützte reguläre Endungen kommen als Inklusivdomain infrage, wenn sowohl die Registrierung als auch die reguläre Verlängerung jeweils in das interne Jahresbudget passen. Beide prüfen, auch bei einer günstigen Einführungsaktion. Die Prüfung erfolgt für jedes Vertragsjahr gesondert.

| Paket | Internes jährliches Domainbudget als Startwert netto |
| --- | ---: |
| ONE | 15,00 € |
| BUSINESS | 15,00 € |
| PRO | 25,00 € |

Die Budgets steuern die interne Kalkulation. Die enthaltene Standarddomain löst keine zusätzliche Kundenrechnung aus. Premiumangebote, Sonderendungen mit Aufpreis und zusätzliche Domains folgen dem Pricebook und der ausdrücklichen Kundenbestätigung. MIA erklärt die Kosten vor Bestellung.

---

## P8.9 · Feste Standardendungen zum Start

**BESCHLOSSEN (Konzept)** · [DEC-P8-9-001](../decisions/REGISTER.md#dec-p8-9-001) · **PF-P8-09** · **GEPLANT**

Für ONE, BUSINESS und PRO gilt als feste Startliste **.de, .at, .ch, .eu und .com**. Das gilt für reguläre Registrierungen im Rahmen der jeweiligen Vergabebedingungen. Premiumangebote getrennt prüfen. Geringfügige Einkaufssteigerungen führen bei diesen Standardendungen zu keinem automatischen Aufpreis. Bei wirtschaftlichen Abweichungen intern warnen und die Liste oder Konditionen kontrolliert im Master Admin prüfen. MIA verwendet die wirksame Fassung. Künftige Erweiterungen sind möglich. Länderfreigabe, internationale MAGICKS-Hauptdomain und Domainliste sind verschiedene Themen.

---

## P8.10 · Sonderendungen, Premiumangebote und Aufschlag

**BESCHLOSSEN (Konzept)** · [DEC-P8-10-001](../decisions/REGISTER.md#dec-p8-10-001) · **PF-P8-10** · **GEPLANT**

Für die gewünschte Hauptdomain mit zulässigem Aufpreis gilt als Startregel ein **Aufschlag von 30 % auf den positiven Mehrbetrag über dem Paketbudget**. Er ist im Master Admin konfigurierbar. Registrierung und Verlängerung getrennt kalkulieren. Vorrang haben die Inklusivregeln aus [P8.8](#p88--inklusivdomain-und-dynamische-preisgrenzen) und [P8.9](#p89--feste-standardendungen-zum-start). Bei ONE ergeben 45,00 € netto Jahreseinkauf einer aufpreispflichtigen Domain und 15,00 € Budget 30,00 € Differenz, 9,00 € Aufschlag und **39,00 € Kundenaufpreis** für dieses Jahr.

Über den Aufpreis vor dem Auftrag informieren und eine enthaltene Alternative anbieten. Nur nach ausdrücklicher Bestätigung berechnen. Premiumdomains individuell kalkulieren und die vereinbarte jährliche Vorauszahlung beachten. Die 30 % beziehen sich auf die Mehrkosten, keine pauschale Marge auf den Gesamtpreis. Diese Rechnung ist unabhängig vom Startpreis von 39,90 € für eine weitere reguläre Standarddomain. Bei zusätzlichen oder eigenständigen Premiumdomains wird das Budget nicht erneut abgezogen und der Aufschlag nur einmal berücksichtigt. Kombinations-, Währungs- und Rundungsregeln sind offen.

---

## P8.11 · Monatliche Website-Miete und Deckung der Domainkosten im ersten Monat

**BESCHLOSSEN (Konzept)** · [DEC-P8-11-001](../decisions/REGISTER.md#dec-p8-11-001) · **PF-P8-11** · **GEPLANT**

Das Monatsmodell bleibt zum Periodenende kündbar. Die inklusive Standarddomain wird mit der Website finanziert. Ziel ist, die gesamten jährlichen Einkaufskosten für diese Domain bereits aus der ersten Monatsrate zu decken. Vor der ersten Registrierung und bei jeder Jahresverlängerung die tatsächlich anstehende Verpflichtung, Rabatte, Erstellungs- und Direktkosten sowie die Wirtschaftlichkeit des Auftrags prüfen. Keine Begründung für eine zusätzliche Rechnung. Zwischen Registrierung und erster erfolgreicher Veröffentlichung kann MAGICKS vorfinanzieren. Frühkündigung, ausbleibende Veröffentlichung und ungedeckte Kosten in der Wirtschaftlichkeitsansicht ausweisen.

P2.3 enthält bereits einen Domainanteil in den laufenden Direktkosten. In einer Belastungsrechnung mit vollem Jahresbetrag den enthaltenen Anteil desselben Zeitraums herausrechnen. Die tatsächliche Zahlung genau einmal erfassen. Liquidität, periodenbezogene Auswertung und Deckung bei früher Kündigung getrennt zeigen. Die Annahmen aus [P2.10](P2-Pricebook.md#p210--wirtschaftlichkeit-und-wachstum) bleiben bestehen. Die Beispielrechnung liefert keine Rentabilitätsgarantie.

**Rechenkontrolle mit den Planwerten aus P2.1, P2.3 und P3.11.** Angenommen, der kalkulierte Domainanteil entspricht einem Zwölftel des Jahresbudgets. Rest = Monatslistenpreis − Jahresbudget − Ersterstellung − (laufende Direktkosten − Jahresbudget / 12). Erst am Ende auf Cent runden. Die Werte gelten vor Akquise, Fixkosten, Rabatten und weiteren Sonderbelastungen.

| Netto in Euro | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Monatspreis | 29,90 | 49,90 | 89,90 |
| Jahresbudget Domain | 15,00 | 15,00 | 25,00 |
| Laufende Direktkosten einschließlich Domainanteil | 5,98 | 9,98 | 17,98 |
| Ersterstellung Ziel / Obergrenze | 5 / 10 | 10 / 20 | 20 / 35 |
| Rest bei Zielkosten | 5,17 | 16,17 | 29,00 |
| Rest bei Obergrenze | 0,17 | 6,17 | 14,00 |

Zusatzdomains können auf dieselbe Website weiterleiten, einschließlich HTTPS. Eine weitere Website oder Postfächer sind darin nicht enthalten. Für die Abrechnung zusätzlicher und eigenständiger Domains gilt abschließend P8.16–18. Für diese Domainleistungen gilt die jährliche Vorauszahlung.

---

## P8.12 · Schutz vor unerlaubter Übernahme der Mietwebsite

**BESCHLOSSEN (Konzept)** · [DEC-P8-12-001](../decisions/REGISTER.md#dec-p8-12-001) · **PF-P8-12** · **GEPLANT**

Vier Schutzebenen begrenzen das Risiko einer unberechtigten Übernahme.

- **Technik.** Vor Bestellung bleibt es bei der geschützten Bildvorschau nach P4.7.1. Kein reguläres vollständiges Übergabepaket der Mietwebsite ohne Ablöse. Interne Entwicklungsdateien, Engines, Agenten und Skills bleiben bei MAGICKS. Kontaktformularbetrieb und dynamische Dienste bleiben kontrollierte Backend-Funktionen. Öffentlich sichtbare Gestaltung oder an Browser ausgelieferte Inhalte lassen sich technisch nachbilden. Vollständiger Kopierschutz ist technisch nicht gewährleistet.
- **Vertrag.** Geplant sind zeitgebundene Nutzungsrechte während der Miete und Regelungen gegen unberechtigte Kopien und Weiterverwendung einschließlich KI-gestützter Übernahmen. Übertragbare Dateien und vereinbarte Rechte nach Ablöse gemäß P1.6, P2.9 und P4.13. Die Domain und eigene Kundeninhalte bleiben unabhängig davon beim Kunden. Rechte an KI-Inhalten, Schriften, Drittmaterial, Reichweite von Klauseln und zulässige Durchsetzung bleiben für P12 offen.
- **Nachweis.** Entwürfe, veröffentlichte Stände und Zeitpunkte im zulässigen Rahmen nachvollziehbar halten. Bei Auffälligkeiten Vergleich und manuelle Bewertung im Master Admin ermöglichen.
- **Wirtschaftlichkeit.** Erstellungs- und Jahresdomainaufwand möglichst früh decken. Frühkündigungen und tatsächliche Verluste auswerten. Laufende Betreuung, Wartung, Änderungen und andere vereinbarte Leistungen als Mehrwert erhalten. Die monatliche Kündbarkeit bleibt das Startmodell. Eine kurze Mindestlaufzeit bleibt als konfigurierbare spätere Option offen. Kein neuer Mindestzeitraum und keine neue Einrichtungsgebühr.

Die **nachträgliche Kopiererkennung** ist lediglich vorgemerkt. Sie steht unter dem Vorbehalt der rechtlichen und datenschutzrechtlichen Prüfung in P12. Vorgesehene Prüfzeitpunkte nach 30, 60 und 90 Tagen ab Vertragsende auf der früheren Kundendomain. Status von Ablöse und Reaktivierung berücksichtigen. Ähnlichkeit ist ein Hinweis zur menschlichen Prüfung. Keine automatischen Vorwürfe, Forderungen, Sanktionen oder juristischen Schritte. Zweck, Zulässigkeit, Löschung und Zusammenspiel mit den 90 Tagen aus P1.7 klären. Keine Verlängerung der Aufbewahrung aus der bloßen Vormerkung ableiten. Die Vormerkung gibt keine Prüfung externer Domains frei.

---

## P8.13 · Bestehende Domain ohne Transfer verbinden

**BESCHLOSSEN (Konzept)** · [DEC-P8-13-001](../decisions/REGISTER.md#dec-p8-13-001) · **PF-P8-13** · **GEPLANT**

MIA erfragt die vorhandene Domain und die betroffenen Dienste. Aktuelle DNS-Konfiguration, Zuständigkeit und vorhandene E-Mail-Wege prüfen. Falls eine unterstützte Schnittstelle und die erforderliche Berechtigung vorliegen, die freigegebene Einrichtung automatisieren. Sonst eine individuelle Schritt-für-Schritt-Anleitung anbieten. Die geführte Einrichtung steht als Startweg bereit. Weitere Direktanbindungen können schrittweise folgen.

Nur erforderliche Website-Einträge ändern. Vorhandene Mail- und Fremddienste berücksichtigen, unklare Auswirkungen vor einer Änderung auflösen. Anschließend die DNS-Zuordnung und HTTPS automatisch prüfen. Fortschritt, offene Schritte und Fehler im Portal anzeigen. Der Kunde kann beim bisherigen Anbieter bleiben. Bei bloßer Verbindung übernimmt MAGICKS keine dortige Registrierung, Abbuchung oder Verlängerung. Den freigegebenen Wechsel gemäß [P8.116](#p8116--sichere-rückkehr-bei-einer-dns-umstellung) absichern und [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer) beachten.

---

## P8.14 · Freiwilliger vollständiger Domaintransfer

**BESCHLOSSEN (Konzept)** · [DEC-P8-14-001](../decisions/REGISTER.md#dec-p8-14-001) · **PF-P8-14** · **GEPLANT**

MIA erfasst den Transferwunsch. Vorab Domain, Rechte, Voraussetzungen, Kosten, bisherige DNS-Konfiguration sowie mögliche Abhängigkeiten von Hosting-, Mail- und Fremddiensten prüfen. Nötige Transfercodes geschützt im Kundenportal erfassen. Codes gehören weder in MIA-Gespräche noch in Protokolle oder Berichte. Kritische Aktion gemäß P0B.4 erneut bestätigen. Kundenbestätigung nach Darstellung der Folgen einholen. Danach den Auftrag über das Gateway zum ausgewählten Anbieter leiten und dessen Status verfolgen. Abschließend Domain, Website, DNS, HTTPS und Mailkonfiguration prüfen.

Der Kunde bleibt Domaininhaber. Kein automatischer Postfachumzug und keine eigenmächtige Kündigung seines alten Hostingvertrags. Bei unklarer Mailversorgung, unklarem Auftragsstatus oder Sonderfällen manuell klären. Status im Kundenportal und Master Admin zeigen. Kosten eines Standardtransfers im Paketbudget übernehmen, soweit die Gesamtkalkulation passt. Prüfen, ob der Transfer bereits eine Verlängerung enthält. Aufpreise erfordern vorab eine wirksame Preisregel und Bestätigung. Freigabe und Umgang mit Transfercodes regelt [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer).

Gemäß [P8B.12](P8B-MAGICKS-Mail.md#p8b12--bestehende-maildienste-beim-websitewechsel-schützen) und [P8B.13](P8B-MAGICKS-Mail.md#p8b13--marktstart-ohne-mailumzug) schützt MAGICKS beim Websitewechsel die vorhandene Mailkonfiguration. Zum Start bietet MAGICKS auch auf gesonderten Wunsch keinen Postfachumzug an. Ein freiwilliger Domaintransfer bleibt möglich.

---

## P8.15 · Kundenwahl bei Kündigung der Website

**BESCHLOSSEN (Konzept)** · [DEC-P8-15-001](../decisions/REGISTER.md#dec-p8-15-001) · **PF-P8-15** · **GEPLANT**

Beim Kündigen die Folgen für jede betroffene Domain und verbundene Postfächer einzeln verständlich darstellen. Der Kunde hat vier Optionen.

| Wahl | Geplanter Ablauf |
| --- | --- |
| Domain mitnehmen | Transferdaten geschützt bereitstellen und Übergabe unterstützen |
| Domain behalten | Eigenständige Verwaltung nur nach ausdrücklicher kostenpflichtiger Wahl |
| Domain und E-Mail behalten | Weiterführung beider Leistungen entsprechend ihren eigenen Verträgen und der gesicherten Domain- und Mailkonfiguration |
| Domain auslaufen lassen | Bewusste Entscheidung, Folgen und Frist anzeigen, keine vorzeitige Löschung |

Schweigen ist keine kostenpflichtige Beauftragung. Bei fehlender Entscheidung rechtzeitig erinnern und eskalieren. Die Deaktivierung der Verlängerung nach P8.17 und die tatsächliche Entscheidung zum Auslaufen getrennt zeigen. Keine automatische Tarifumstellung. Ein eigenständiger Mailvertrag kann fortbestehen, braucht jedoch weiterhin funktionierendes Domainrouting. Eine Pause ist keine Kündigung. Die Pausenregeln aus P2.8 und P5.19 gelten fort. Kundenportal und Master Admin zeigen gewählte Option, Frist, Vertragsstand und offene Schritte.

Für die ausstehende Wahl und den bestätigten Domainverlust gelten [P8B.32](P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) und [P8B.33](P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust). Zuständigkeit nach Website-Ende und Rückkehr zum Maildienst siehe [P8B.31](P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) und [P8B.34](P8B-MAGICKS-Mail.md#p8b34--wiederaktivierung-nach-rückgewinnung-der-domain).

---

## P8.16 · Endgültige Domain-Startpreise und Zahlungsrhythmus

**BESCHLOSSEN (Konzept)** · [DEC-P8-16-001](../decisions/REGISTER.md#dec-p8-16-001) · **PF-P8-16** · **GEPLANT**

Die folgenden **Netto-Startwerte je Domain** sind bestätigt und im [Pricebook](P2-Pricebook.md#p25--zusatzleistungen) konfigurierbar. Die Website-Miete im Monatsmodell bleibt monatlich kündbar. Die zusätzlich bezahlten Domainleistungen haben eigene zwölfmonatige Perioden.

| Leistung | Kundenpreis netto | Abrechnung |
| --- | ---: | --- |
| Erste reguläre Standarddomain einer aktiven Mietwebsite | inklusive | Im Website-Paket, keine gesonderte Jahresrechnung |
| Jede weitere reguläre Standarddomain bei aktiver Mietwebsite | 39,90 € je Jahr | Zwölf Monate im Voraus |
| Eigenständige Standarddomain mit Verwaltung | 79,90 € je Jahr | Zwölf Monate im Voraus |
| Premiumdomain | Individuell gemäß wirksamem Angebot | Jährlich im Voraus, P8.10 beachten |
| Ausgehender Domaintransfer | 0,00 € seitens MAGICKS | Keine eigene Transfergebühr. Mögliche Fremdkosten gesondert klären. |

Vorauszahlung für jede neue vereinbarte Registrierungs- oder Verlängerungsperiode. Den Jahresgesamtpreis und die eigene Laufzeit vor Bestätigung offen zeigen. Kündigung der Verlängerung zum Periodenende bleibt möglich, ebenso der vorzeitige Transfer. Erinnern, bevor eine kostenpflichtige Verlängerung ansteht. Rückerstattungen bei vorzeitigem Transfer, mögliche Gutschriften und Sonderfälle in P11/P11B/P11C und P12 klären. Die Klärung dieser Punkte steht aus.

Eigenständige Verwaltung umfasst Domain- und DNS-Verwaltung im Portal, Weiterleitungen, Fristüberwachung, Benachrichtigungen, vereinbarte Verlängerung und Unterstützung bei Anbieterwechseln. Kombination mit separat beauftragtem MAGICKS Mail möglich. P2.12 und die Website-Hostingprodukte nach Ablöse in P2.9 bleiben getrennt.

Die Vertragsfortführung nach [P8B.10](P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen) und der Erstverkauf nach [P8B.11](P8B-MAGICKS-Mail.md#p8b11--vertriebsstart-und-spätere-einzelvermarktung) sind getrennte Fälle. Eine eigenständige Domain allein berechtigt zum Start noch nicht zur Erstbuchung von MAGICKS Mail.

Der frühere monatliche Vorschlag von 1,90 € für eine weitere Domain ist überholt. Die jährliche Vorauszahlung ändert weder die monatliche Kündbarkeit der Website noch die Preise anderer Leistungen. Bestehende Verträge wechseln nicht automatisch in einen neuen Tarif.

---

## P8.17 · Bezahlte Restlaufzeit und Kündigung

**BESCHLOSSEN (Konzept)** · [DEC-P8-17-001](../decisions/REGISTER.md#dec-p8-17-001) · **PF-P8-17** · **GEPLANT**

Bei bestätigter Kündigung der Website die automatische Verlängerung **der ans Website-Abo gebundenen, von MAGICKS verwalteten Domains** deaktivieren. Den Status beim Anbieter abgleichen und unklare Fälle eskalieren. Bis zum bezahlten Ende zugesagte Leistungen aufrechterhalten. Eine bereits bezahlte Zusatzdomain bleibt bis zum Ende ihrer eigenen bezahlten Periode verfügbar. Kein rückwirkender Preiswechsel, keine Doppelberechnung, keine vorzeitige Löschung. Ein früherer Transfer bleibt möglich. Separat abgeschlossene Domain- und E-Mail-Verträge bleiben unberührt.

**Beispiel.** Im Januar wurde eine zusätzliche Domain für ein volles Jahr zu 39,90 € bezahlt. Im März endet das Website-Abo. Die Domain bleibt bis zum Ende der bezahlten Jahresperiode verfügbar. Erst für eine anschließende ausdrücklich bestätigte eigenständige Verwaltung gilt als Startpreis 79,90 € für das folgende Jahr. Bei erneuter Website-Miete die dann gültigen Paketkonditionen zur nächsten Verlängerung berücksichtigen. Die bereits vom Anbieter berechnete Restlaufzeit einer inklusiven Hauptdomain und eine durch den Kunden separat bezahlte Jahresleistung unterscheiden. Für die notwendige Überbrückung der enthaltenen Standarddomain bis zum bezahlten Website-Ende gilt [P8.115](#p8115--inklusivdomain-bis-zum-bezahlten-website-ende).

---

## P8.18 · Reguläre Verlängerung oder drohender Domainverlust

**BESCHLOSSEN (Konzept)** · [DEC-P8-18-001](../decisions/REGISTER.md#dec-p8-18-001) · **PF-P8-18** · **GEPLANT**

| Vertragslage | Verhalten |
| --- | --- |
| Aktives ONE, BUSINESS oder PRO ohne gekündigte Domainbindung | Die von MAGICKS verwaltete enthaltene Standarddomain automatisch verlängern. Keine neue Kostenbestätigung für die enthaltene Leistung und keine Zusatzrechnung. |
| Aktive Zusatzdomain mit vereinbarter Verlängerung | Vorab Preis ankündigen. Nach vereinbarter Vorauszahlung zur Verlängerung 39,90 € jährlich als Startwert. |
| Eigenständige Domain mit vereinbarter Verlängerung | Vorab Preis ankündigen. Nach vereinbarter Vorauszahlung zur Verlängerung 79,90 € jährlich als Startwert. |
| Gekündigte Website oder einzeln gekündigte Domain | Nur die betroffene Verlängerungsautomatik deaktivieren. Bezahlte Zeit und unabhängige Verträge bleiben gemäß [P8.17](#p817--bezahlte-restlaufzeit-und-kündigung) erhalten. Notwendige Überbrückung gemäß [P8.115](#p8115--inklusivdomain-bis-zum-bezahlten-website-ende) gesondert absichern. |
| Nur extern verbundene Domain | Externe Zuständigkeit anzeigen. Keine eigenmächtige Verlängerung durch MAGICKS. |

Bei **drohendem Domainverlust** die auf den letzten sicheren Handlungszeitpunkt des tatsächlichen Anbieters und der Endung bezogene Erinnerungskette vorsehen. Startwerte sind 60 Tage für Erstinformation, 30 Tage für Optionen, 14 Tage für dringende Erinnerung, 7 Tage für die Warnung vor möglichen Mailausfällen und 48 Stunden für letzte Warnung samt interner Eskalation. Technische Vorlaufzeiten und frühere Kündigungsfristen berücksichtigen. Bei später Kündigung nur noch sinnvolle Hinweise senden. Im Master Admin konfigurierbar machen.

Aus dem Hinweis ins Portal zur Weiterführung, zum Transfer oder zum bewussten Auslaufen führen. Bei fehlender Antwort auf eine ausstehende Wahl keine neue kostenpflichtige Verlängerung. Laufende wirksame Verlängerungsvereinbarungen davon trennen. Bei geänderten Konditionen die bestehenden Bestätigungs- und Bestandsschutzregeln beachten. Die gewöhnliche Preisankündigung und die fünf Warnungen vor einem Verlust sind unterschiedliche Abläufe.

---

## P8.19 · Fehlgeschlagene Verlängerung als geschäftskritischer Vorfall

**BESCHLOSSEN (Konzept)** · [DEC-P8-19-001](../decisions/REGISTER.md#dec-p8-19-001) · **PF-P8-19** · **GEPLANT**

Die Fristen, Zahlungs- und Guthabenvoraussetzungen frühzeitig prüfen. Wenn eine geschuldete Verlängerung an einem technischen Fehler oder einem MAGICKS-Guthabenproblem scheitert, sofort im Master Admin mit höchster Priorität anzeigen. Bei drohendem Domainverlust den Owner persönlich benachrichtigen. Kontrollierte, begrenzte Wiederholungen nach eindeutigem Fehlschlag. Bei unklarem Status abgleichen und bis zur Klärung sperren. Manuellen Eingriff ermöglichen und Eingriffe dokumentieren. Ergebnis beim Registrar verifizieren. Kein eigenmächtiger Anbieterwechsel. Keine Mehrkosten für Kunden durch MAGICKS-Fehler. Abweichenden Fall eines Zahlungsausfalls des Kunden gemäß P8.21 behandeln.

---

## P8.20 · Bedarfsgerechte Guthabenüberwachung

**BESCHLOSSEN (Konzept)** · [DEC-P8-20-001](../decisions/REGISTER.md#dec-p8-20-001) · **PF-P8-20** · **GEPLANT**

Je Anbieter verfügbares Guthaben, Preisstand und Währung, fällige Verlängerungen, reservierte neue Bestellungen, verbleibende Deckung oder Fehlbetrag, konfigurierbaren Sicherheitspuffer und Warnstufe im Domain-Gateway zeigen. Ein Betrachtungszeitraum von 30 Tagen ist ein Planungsbeispiel. Je Verpflichtung nur noch unberücksichtigte Beträge abziehen. Vom Anbieter bereits gebundene Beträge nicht erneut vom verfügbaren Guthaben abziehen. Bei gleicher Währung und noch nicht abgezogenen Reservierungen ergibt das Beispiel 80 € − 95 € − 10 € = −25 € vor Puffer.

Zum Start **manuelle Aufladung**. Eine automatische Aufladung nur als spätere, deaktivierte Option nach Prüfung der Anbieterunterstützung, ausdrücklicher Freigabe und mit individuellen Aufladungs- und Ausgabenlimits vorsehen. Transaktionshistorie und Abgleich vorsehen. Guthabenbewegung und tatsächlichen Domainverbrauch getrennt führen. In der Wirtschaftlichkeit dieselben Kosten nur einmal ansetzen.

---

## P8.21 · Zahlungsausfall des Kunden und kontrollierte Kulanz

**BESCHLOSSEN (Konzept)** · [DEC-P8-21-001](../decisions/REGISTER.md#dec-p8-21-001) · **PF-P8-21** · **GEPLANT**

Vor Verlängerung frühzeitig den Zahlungsstand prüfen. Bei fehlgeschlagener Abbuchung Erinnerungen, sichere Aktualisierung des Zahlungsmittels und kontrollierte neue Zahlungsversuche im Rahmen von P11/P11B vorsehen. Bei zuverlässigen Bestandskunden kann MAGICKS die Kosten für eine geschuldete, enthaltene Standarddomain innerhalb konfigurierter Grenzen überbrücken. Bei kritischen Fällen rechtzeitig dem Owner zur Entscheidung vorlegen. Zusatzdomains und Premiumdomains grundsätzlich nur nach erfolgreicher Vorauszahlung verlängern. Für unabhängige Verträge deren eigene Vereinbarungen berücksichtigen.

Konkrete Kulanzbeträge, Kriterien, Mahnfristen, Eskalations- und Vertragsfolgen stehen aus. Keine automatische Budgeterhöhung, ungenehmigte Rechnung oder stillschweigende Verlängerung einer gekündigten Leistung. Zahlungsausfall, Anbieterfehler und bewusste Nichtverlängerung müssen im Portal und im Master Admin eindeutig voneinander unterscheidbar sein.

---

## P8.22 · DNS-Verwaltung im Kundenportal

**BESCHLOSSEN (Konzept)** · [DEC-P8-22-001](../decisions/REGISTER.md#dec-p8-22-001) · **PF-P8-22** · **GEPLANT**

Im einfachen Modus externe Dienste verbinden, Weiterleitungen und Subdomains einrichten, Verifizierungseinträge hinzufügen und über MIA Hilfe erhalten. Den Expertenmodus mit vollständiger DNS-Verwaltung im Kundenportal nur dem Hauptbenutzer der Website zugänglich machen. Änderungen vorab technisch prüfen, Auswirkungen auf Website, Verifizierung und bestehende Maildienste verständlich anzeigen, kritische Änderungen gemäß P0B.4 durch erneute Identitätsbestätigung schützen. Änderungshistorie und kontrollierte Wiederherstellung vorheriger Einstellungen vorsehen. Nach einer Änderung das Ergebnis prüfen.

Der Master Admin unterstützt zentral bei den von MAGICKS betreuten Domains, sieht Änderungen und Fehler im Rahmen seiner Rechte und kann kontrolliert eingreifen. Rechte und Zuständigkeit bei externen Domains nach P8.13 einhalten. MIA erteilt keine Berechtigung und erhält keine Geheimnisse. Die konkrete Oberfläche bleibt P10. Für beide Ansichten gelten [P8.116](#p8116--sichere-rückkehr-bei-einer-dns-umstellung) und [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer).

Für Mail-DNS gelten [P8B.43](P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) und [P8B.44](P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain). Externe Einstellungen nur prüfen und erklären. Bei autorisierter Domainumstellung nur eigene Änderungen im gesteckten Rahmen zurücknehmen. Eine Abweichung ist keine neue Änderungsbefugnis. Die Hilfe für lokale Mailprogramme regelt [P8B.45](P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen).

---

## P8.23 · Automatisches HTTPS und Zertifikatsverwaltung

**BESCHLOSSEN (Konzept)** · [DEC-P8-23-001](../decisions/REGISTER.md#dec-p8-23-001) · **PF-P8-23** · **GEPLANT**

Alle Website-Pakete umfassen HTTPS. Bevorzugte Planung mit Let's Encrypt und etablierter Zertifikatsverwaltung auf dem MAGICKS-VPS. Hauptdomains, Zusatzdomains, Subdomains und HTTPS-Weiterleitungen einbeziehen. Automatisierte Ausstellung, HTTP-Weiterleitung auf HTTPS und rechtzeitige Erneuerung. Keine gesonderte Zertifikatsgebühr. HTTPS für die Mediendomain gemäß [P8.76](#p876--auslieferung-von-bildern-und-medien) gesondert prüfen. Eine spätere Cloudflare-Anbindung von Kundendomains berücksichtigen.

Status im Master Admin als **aktiv**, **ausstehend**, **Warnung** oder **kritisch** mit Ursache, Verlauf, kontrollierter Wiederholung und persönlicher Alarmierung bei kritischen Problemen. Ohne bestandene HTTPS-Prüfung auf der vereinbarten Kundendomain keine erfolgreiche Erstveröffentlichung und kein Website-Mietbeginn. Nach dem Umschalten live prüfen, Fehler entsprechend P8.3 behandeln. Ein technischer Neuversuch erzeugt keine zweite Mietperiode.

---

## P8.24 · Überwachung und Alarmierung

**BESCHLOSSEN (Konzept)** · [DEC-P8-24-001](../decisions/REGISTER.md#dec-p8-24-001) · **PF-P8-24** · **GEPLANT**

| Für den Start lokal vorgesehen | Aufgabe |
| --- | --- |
| Prometheus | Betriebsmetriken erfassen und speichern |
| Grafana | Technische Dashboards und Auswertung |
| Node Exporter | CPU, Arbeitsspeicher, Datenträger und Netzwerk des Servers |
| Blackbox Exporter | Erreichbarkeit, HTTPS und DNS der zu prüfenden Ziele |
| Grafana Alerting | Warnregeln, gebündelte Benachrichtigungen und Eskalation |

Im Master Admin die Seite **Systemstatus & Monitoring** vorsehen. Gesamtzustand, Ressourcen, Antwortzeiten, Erreichbarkeit und Verfügbarkeit je Kundenwebsite, Status zentraler Funktionen, fehlgeschlagene Veröffentlichungen, Zertifikate, aktive Störungen, Ursache und Wiederherstellungsverlauf zeigen. Zugriff auf technische Detailansichten in Grafana vorsehen. Bei einer gemeinsamen Störung Warnungen bündeln und betroffene Projekte einzeln nachvollziehbar lassen. Ein Vorfall mit 500 betroffenen Websites ist ein Beispiel, keine Kapazitätszusage.

**Grenze der lokalen Überwachung.** Grafana Cloud Free bleibt zum Start zurückgestellt. Der bisher offene Zeitpunkt ist durch [P8.49](#p849--unabhängige-außenüberwachung) präzisiert. Vor Produktionsbeginn ist die unabhängige Außenüberwachung der zentralen Ziele nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) vorgesehen. Anbieter und Nachweis der Alarmierung ohne VPS nach [P8.50](#p850--persönliche-alarmierung-des-owners) bleiben offen. Kundenmeldungen und unabhängige Statusseite folgen [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) bis [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten). Monitoring, Besucherstatistik nach P7A.9.12 und das Testlabor bleiben getrennte Aufgaben.

---

## P8.25 · Umfang der Sicherungen und Wiederherstellung

**BESCHLOSSEN (Konzept)** · [DEC-P8-25-001](../decisions/REGISTER.md#dec-p8-25-001) · **PF-P8-25** · **GEPLANT**

Für Datenbanken, Websites, Medien, Kundendateien und Systemkonfigurationen sind automatisierte, verschlüsselte Sicherungen außerhalb des produktiven VPS vorgesehen. Hinzu kommt eine regelmäßige Gesamtsicherung. Für die Datenbank gilt der **stündliche Startwert** aus [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle). Hinzu kommt die fortlaufende externe Archivierung nach [P8.29](#p829--datenverlust-und-sicherungsziele). Ein zweiter täglicher Datenbanksicherungslauf ist dafür nicht vorgeschrieben. Einzelprojekte müssen gezielt wiederherstellbar sein, ohne andere Mandanten oder aktuelle operative Zustände unkontrolliert zurückzusetzen.

Master Admin → **Backups & Wiederherstellung** mit letzter erfolgreicher Sicherung, Umfang, Speicherverbrauch, Kosten, Verlauf, Fehlern, manuell auslösbarer Sicherung und kontrollierter Wiederherstellung. Zielprojekt, Stand, Folgen, Rechte, Freigabe und Ergebnis nachvollziehbar machen. Verfügbarkeit der Notfallanleitung, des Backup-Zugangs und der nötigen Schlüssel unabhängig vom ausgefallenen Server einplanen. Keine Schlüssel in Doku, Agentenkontext oder Logs.

---

## P8.26 · Getrennter Backup-Speicher und Restic

**BESCHLOSSEN (Konzept)** · [DEC-P8-26-001](../decisions/REGISTER.md#dec-p8-26-001) · **PF-P8-26** · **GEPLANT**

Für den Produktivbetrieb vorgesehen sind ein dedizierter MAGICKS-VPS bei Hostinger, die verfügbaren Hostinger-Sicherungen als zusätzliche Ebene sowie **Hetzner Storage Box BX11** mit geplantem Standort Deutschland und **Restic** für externe verschlüsselte Sicherungen. Übertragung geänderter Datenbestandteile, Integritätsprüfung und selektive Wiederherstellung einplanen. Zugriff auf Wiederherstellung und Löschung absichern. Snapshots eines Speichers sind keine zusätzliche unabhängige Kopie. Weder ein Kauf noch die Eignung einer konkreten Konfiguration ist bereits nachgewiesen.

**PLANWERT zum 30.12.2026** für die zusätzliche Box mit 1 TB sind 3,20 € netto monatlich bzw. 38,40 € netto jährlich. Keine Gesamtkosten des Betriebs. Preis, Verfügbarkeit, Bedingungen, Löschschutz und ausreichende Kapazität vor Beschaffung prüfen. Speicherentwicklung messen. Bei Bedarf Ausbau nach P7A.11.4. Prometheus und Grafana für Backup-Status und Fehler vorsehen. Der ab Produktionsstart erforderliche S3-kompatible Objektspeicher aus [P8.75](#p875--austauschbare-speicheranbindung) dient dem Betrieb. Auch die dort liegenden Projektmedien samt Zuordnung gehören in die unabhängige Sicherung.

---

## P8.27 · Änderbare Sicherungs- und Aufbewahrungsintervalle

**BESCHLOSSEN (Konzept)** · [DEC-P8-27-001](../decisions/REGISTER.md#dec-p8-27-001) · **PF-P8-27** · **GEPLANT**

Alle folgenden Werte sind bestätigte **Startwerte**. Intervalle, Aufbewahrung und Warnschwellen sollen später ohne Codeänderung im Master Admin konfigurierbar sein. Rechte, Auswirkungen, Protokollierung und das noch zu prüfende Löschkonzept berücksichtigen.

| Sicherungsgegenstand | Startintervall |
| --- | --- |
| Datenbank | stündlich, ergänzt um fortlaufende externe Archivierung nach [P8.29](#p829--datenverlust-und-sicherungsziele) |
| Kundenwebsites | nach erfolgreicher Veröffentlichung oder Änderung, vor der Freigabe den extern gesicherten Stand nach [P8.29](#p829--datenverlust-und-sicherungsziele) prüfen |
| Bilder und Kundendateien | täglich, zusätzlich sofort für die bestätigten Projektstände nach [P8.29](#p829--datenverlust-und-sicherungsziele) |
| Systemkonfigurationen | täglich und vor kritischen Änderungen |
| Gesamtsystem | wöchentlich |

| Sicherungsreihe | Aufbewahrung |
| --- | --- |
| Stündliche Stände | 24 Stunden |
| Tägliche Stände | 14 Tage |
| Wöchentliche Stände | 4 Wochen |
| Monatliche Stände | 3 Monate |

Automatische Integritätsprüfungen, Warnungen bei fehlgeschlagenen Sicherungen, Schutz vor versehentlicher und unbefugter Löschung, Speicherüberwachung und monatliche Wiederherstellungstests anhand ausgewählter Projekte vorsehen. Prüfen, wie sich neu veröffentlichte Seiten einschließlich ihrer Medien konsistent wiederherstellen lassen. Die Zuordnung ereignisbezogener Stände zu Aufbewahrungsreihen, konkrete Sicherungstechnik, Last, Löschverfahren und Einhaltung der Datenverlustziele aus [P8.29](#p829--datenverlust-und-sicherungsziele) sind noch zu prüfen. Aus einem Intervall folgt keine garantierte Datenverlustgrenze. Prüfrhythmus und isolierte Vollprobe siehe [P8.122](#p8122--regelmäßige-wiederherstellungsproben).

**Drei voneinander unabhängige Fristen**

| Zweck | Zeitraum | Bedeutung |
| --- | --- | --- |
| [Aktive Versionshistorie](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) | ONE 7, BUSINESS 30, PRO 90 Tage | Rücknahme innerhalb des laufenden Tarifs |
| [Projektstand nach Vertragsende](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | 90 Tage ab Vertragsende | Reaktivierung oder nachträgliche Ablöse |
| Technische Sicherungen | 24 Stunden, 14 Tage, 4 Wochen oder 3 Monate je Sicherungsreihe | Wiederherstellung im Betrieb ohne zusätzliche Kundenrechte |

Drei Kalendermonate sind nicht pauschal 90 Tage. Am Tag 90 werden nicht automatisch sämtliche Daten gelöscht. Nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und [OQ-14](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl) bleiben das Löschkonzept, der Umgang mit Mail und bereits gelöschten Datensätzen bei der Wiederherstellung für P9 und P12 offen.

---

## P8.28 · Automatisierter Wiederanlauf auf Abruf

**BESCHLOSSEN (Konzept)** · [DEC-P8-28-001](../decisions/REGISTER.md#dec-p8-28-001) · **PF-P8-28** · **GEPLANT**

Zum Start kein dauerhaft bezahlter Ersatzserver. Ein Ausfall wird nach dem geplanten Notfallverfahren und mit den erforderlichen Freigaben bearbeitet. Die Wiederherstellung muss auch ohne Zugriff auf den ausgefallenen Master Admin möglich sein. Das Notfallverfahren, die notwendigen Zugänge und die Schlüsselwiederherstellung außerhalb der betroffenen Infrastruktur vorsehen. Der Ablauf ist geplant. Umsetzung und praktische Nachweise stehen aus.

1. Bei Bedarf nach Freigabe geeigneten Ersatz-VPS bereitstellen.
2. Die Infrastruktur später über vorbereitete, geprüfte Abläufe wieder aufbauen.
3. Externe verschlüsselte Restic-Sicherungen von Hetzner abrufen und den verwendbaren Stand prüfen.
4. Datenbanken, Konfigurationen, Dateien und Websites konsistent und mandantengetrennt wiederherstellen. Öffentliche Kundenwebsites haben Vorrang, notwendige technische Abhängigkeiten beachten.
5. Funktionen und Datenintegrität prüfen. Vor Wiederaufnahme ausstehender Aufträge den tatsächlichen Stand externer Vorgänge abgleichen. Bereits ausgeführte Registrierungen, Zahlungen, Mails oder Veröffentlichungen nicht blind wiederholen.
6. Domainzuordnung, DNS und HTTPS kontrollieren. Nach Freigabe stufenweise wieder in Betrieb gehen, live prüfen und Ergebnisse dokumentieren.

| Bereich | Internes Ziel für die Wiederherstellung |
| --- | ---: |
| Öffentliche Kundenwebsites | 2 Stunden |
| MAGICKS-Plattform | 4 Stunden |
| Vollständiges System | 8 Stunden |

Die drei Zeiten sind gestaffelte Zielwerte für denselben Ausfall. Keine Addition zu 14 Stunden. Keine garantierte Verfügbarkeit, keine zugesicherte Vertragsfrist und keine bereits nachgewiesene Wiederherstellungszeit. Den gemeinsamen Messbeginn regelt [P8.121](#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf). Erkennungszeit bei Ausfall der lokalen Überwachung, Reihenfolge technischer Abhängigkeiten, Bereitstellungszeiten und praktische Nachweise bleiben zu klären. P8.27 und spätere Wiederanlaufproben müssen die Annahmen überprüfen. Bedarfsgerechte Redundanz bleibt spätere Option nach Owner-Freigabe.

Die Aktualität der Daten regelt [P8.29](#p829--datenverlust-und-sicherungsziele). Fällt ausschließlich der externe Speicher aus, gelten [P8.30](#p830--ausfall-des-externen-sicherungsziels) bis [P8.34](#p834--kundeninformation-bei-störungen). Die automatische Rückkehr nach einer solchen Störung ersetzt die Freigabe beim vollständigen Wiederanlauf nicht.

---

## P8.29 · Datenverlust und Sicherungsziele

**BESCHLOSSEN (Konzept)** · [DEC-P8-29-001](../decisions/REGISTER.md#dec-p8-29-001) · **PF-P8-29** · **GEPLANT**

**Leitfrage.** Welcher Stand muss nach dem Verlust des produktiven MAGICKS-VPS wiederherstellbar sein? Das Ziel für den maximalen Datenverlust (RPO) beschreibt die Aktualität der wiederherstellbaren Daten. Die 2, 4 und 8 Stunden aus [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf) betreffen die Dauer des Wiederanlaufs (RTO). Beide Größen werden getrennt geprüft.

| Daten | Angestrebter Verlust beim Ausfall des VPS | Geplanter Nachweis |
| --- | --- | --- |
| Bestätigte Uploads der Vertragskunden, gespeicherte Designentwürfe, generierte Bilder und Logos | 0 Minuten für bestätigte Fassungen | Datei und zugehörige Projektinformationen sind extern gesichert und zuverlässig zuordenbar. |
| Veröffentlichte Websites einschließlich Medien | 0 Minuten für die bestätigte Live-Fassung | Geprüfte Version samt Code, Medien, Konfiguration und Projektzuordnung extern wiederherstellen und mit der Freigabe abgleichen. |
| Kundenkonten, Bestellungen, Kundenanfragen und Änderungen | 15 Minuten | Den letzten extern wiederherstellbaren Stand und seine Vollständigkeit prüfen. Die strengere Regel für bestätigte Dateien und veröffentlichte Fassungen bleibt bestehen. |
| Zahlungen und Domainvorgänge | Vollständiger Abgleich mit dem zuständigen Anbieter | Unklare Vorgänge einzeln klären. Keine erneute Belastung, Registrierung oder Verlängerung auf Verdacht. |
| Besucherstatistiken und unkritische technische Protokolle | 24 Stunden | Fehlende Zeiträume sichtbar machen. Die Aufbewahrungsfristen nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) bleiben davon unabhängig. |

**Beispiel mit 30 Bildern.** Nach der Annahme folgt die verschlüsselte externe Sicherung der Dateien samt den für die Wiederherstellung erforderlichen Informationen zu Kunde, Projekt und Version. Erst wenn die Vollständigkeit, Integrität und Zuordnung geprüft sind, erhält der Kunde die endgültige Speicherbestätigung. Bei 29 von 30 gesicherten Bildern bleibt die betroffene Datei als „Sicherung ausstehend“ sichtbar. Eine ältere Datenbanksicherung allein darf die Zuordnung eines bereits bestätigten Bildes nicht zunichtemachen. Der externe Stand einer freizugebenden Website muss sich einschließlich ihrer Medien wiederherstellen lassen. Die Live-Prüfung und der einmalige Mietbeginn aus [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) bleiben maßgeblich.

**Zusammenspiel mit [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle).** Regelmäßige Sicherungen bleiben erhalten. Bei wichtigen Dateien kommt die sofortige Sicherung hinzu. Für PostgreSQL ist ergänzend eine fortlaufende externe Archivierung des Änderungsprotokolls (WAL) mit passender Basissicherung vorgesehen. Maßgeblich ist der tatsächlich wiederherstellbare Stand. Ein erfolgreich gestarteter Sicherungsauftrag allein belegt das Ziel nicht.

**Einführung.** Entwicklung und interne Tests laufen zunächst auf einem eigenen MAGICKS-VPS mit simulierten Sicherungsabläufen. In dieser Zeit fehlt die externe Kopie. Unmittelbar vor Produktionsbeginn ist die getrennte Sicherung aus [P8.26](#p826--getrennter-backup-speicher-und-restic) einzurichten und praktisch auf Wiederherstellbarkeit zu prüfen. Vor dem ersten echten Kunden sind Last, Datenkonsistenz und Wiederanlauf nachzuweisen. Zum Produktionsstart ist ein externer Backup-Anbieter vorgesehen. Zusätzlich ist dann der externe Objektspeicher aus [P8.75](#p875--austauschbare-speicheranbindung) für Betriebsmedien erforderlich. Vor endgültiger Speicherbestätigung nach [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) den Bestand im Objektspeicher sowie die davon unabhängige Wiederherstellbarkeit einschließlich Metadaten prüfen. Den Ablauf der isolierten Probe regelt [P8.122](#p8122--regelmäßige-wiederherstellungsproben).

Die Zielwerte gelten für den Verlust des VPS bei verfügbarer, intakter externer Sicherung. Sie sind interne Planungsziele. Für ausstehende Bestätigungen oder den gleichzeitigen Verlust beider Systeme besteht keine Nullverlustzusage. In **Backups & Wiederherstellung** sieht der Master Admin ungesicherte Dateien, Rückstand in Minuten, Fehler, letzte erfolgreiche Integritätsprüfung sowie änderbare Intervalle und Warnungen. Für Formulardaten gelten zusätzlich die zweckgebundenen Löschregeln aus [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.43](#p843--abruf-und-löschung-der-anhänge). Temporäre Anhänge von Websitebesuchern sind keine bestätigten Projektdateien der Vertragskunden. Ihr Sicherungsverfahren bleibt zu klären.

---

## P8.30 · Ausfall des externen Sicherungsziels

**BESCHLOSSEN (Konzept)** · [DEC-P8-30-001](../decisions/REGISTER.md#dec-p8-30-001) · **PF-P8-30** · **GEPLANT**

Wenn nur das externe Sicherungsziel ausfällt, bleiben die vorhandenen Websites auf dem erreichbaren VPS online. Uploads und Änderungen können zunächst lokal angenommen werden. Die Anzeige nennt den tatsächlichen Stand, etwa „Datei eingegangen. Sicherung ausstehend.“ Eine endgültige Bestätigung oder Veröffentlichung mit ungesicherten Bestandteilen bleibt aus. Bei kritischer Speicherbelegung stoppt die Annahme weiterer Uploads. Der Master Admin erhält unmittelbar eine Warnung.

MAGICKS wiederholt fehlgeschlagene Übertragungen kontrolliert. Nach Rückkehr der Verbindung werden offene Sicherungen automatisch nachgeholt und geprüft. Ein bereits extern vorhandener, eindeutig bestätigter Stand wird nicht erneut als neuer Vorgang verarbeitet. Ein Neustart darf den Überblick über unerledigte Aufgaben nicht beseitigen. Die Freigabe des Normalbetriebs richtet sich nach [P8.33](#p833--rückkehr-in-den-normalbetrieb).

**Technische Planung für die spätere Prüfung.** Eine dauerhafte Warteschlange, wachsende Abstände zwischen Versuchen, begrenzte parallele Übertragungen und eine schrittweise Abarbeitung sollen den Live-Betrieb schützen. In der Speicherplanung sind Reserven für das System, die Datenbank und noch nicht extern gesicherte Datenbankänderungen zu berücksichtigen. Konkrete Werte und die geeignete Umsetzung sind offen.

Ist auch oder allein der Objektspeicher betroffen, den Empfang nach [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) behandeln. Bei beiden Fehlern gelten die jeweiligen Schutzregeln gemeinsam.

---

## P8.31 · Längerer Ausfall und verbleibendes Risiko

**BESCHLOSSEN (Konzept)** · [DEC-P8-31-001](../decisions/REGISTER.md#dec-p8-31-001) · **PF-P8-31** · **GEPLANT**

Zum Produktionsstart bleibt es bei einem externen Backup-Anbieter. Bei Ausfall beginnt der eingeschränkte Betrieb aus [P8.30](#p830--ausfall-des-externen-sicherungsziels) automatisch. Der Owner wird persönlich alarmiert. Überschreitet der Rückstand der betroffenen Daten das 15-Minuten-Ziel, zeigt der Master Admin eine kritische Warnung und schränkt risikoreiche Vorgänge nach [P8.32](#p832--funktionen-im-kritischen-notbetrieb) gezielt ein. Die Schwellenwerte sind im Master Admin konfigurierbar.

**Beispiel für die Messung im Betrieb.** War die Sicherung bei der Störung bereits zehn Minuten im Rückstand, bleiben bis zur Zielgrenze nur fünf Minuten. Der Zeitpunkt der Fehlermeldung setzt die Messung nicht zurück. Ein Ausfall über sechs Stunden bedeutet eine Gefährdung der seither nur lokal vorhandenen Änderungen. Tatsächlicher Verlust hängt davon ab, ob auch die lokale Kopie ausfällt. Die Einschränkung schützt weitere Vorgänge, schließt eine bereits entstandene Lücke aber nicht.

Ein zweiter unabhängiger Anbieter wird in der Architektur berücksichtigt. Über seine spätere Aktivierung entscheidet der Owner nach Kundenzahl, Wirtschaftlichkeit oder höherem Schutzbedarf. Es erfolgt keine automatische Beschaffung oder Umschaltung. Das verbleibende Risiko bei gleichzeitigem Verlust des VPS und des einzigen Sicherungsziels ist für den Start bewusst akzeptiert. Die Lücke bei Totalausfall aus [P8.24](#p824--überwachung-und-alarmierung) besteht bis zum praktischen Nachweis der unabhängigen Alarmierung nach [P8.49](#p849--unabhängige-außenüberwachung) und [P8.50](#p850--persönliche-alarmierung-des-owners).

---

## P8.32 · Funktionen im kritischen Notbetrieb

**BESCHLOSSEN (Konzept)** · [DEC-P8-32-001](../decisions/REGISTER.md#dec-p8-32-001) · **PF-P8-32** · **GEPLANT**

Die Regeln betreffen den kritischen Sicherungsrückstand bei weiterhin erreichbarem VPS. Andere Sperren, insbesondere der KI-Not-Aus, gelten unabhängig davon.

| Funktion | Verhalten im kritischen Notbetrieb |
| --- | --- |
| Bereits veröffentlichte Websites | Die letzte funktionsfähige Fassung bleibt erreichbar. |
| Kundenportal und Anmeldung | Weiterbetrieb im Rahmen der verfügbaren Funktionen |
| Beratung durch MIA und Domainabfragen | Weiterbetrieb ohne verbindlichen Kauf oder Registrierung |
| Bilder hochladen | Lokal zwischenspeichern, ausstehenden Schutz anzeigen und bei kritischem Speicherstand stoppen |
| Website-Änderungen | Entwürfe speichern und ihren vorläufigen Status zeigen |
| Neue KI-Website-Erstellung | In die Warteschlange aufnehmen |
| Neue verbindliche Bestellungen | Vorübergehend pausieren |
| Neue Domainregistrierungen | Vorübergehend pausieren |
| Veröffentlichungen mit ungesicherten Daten | Bis zur bestätigten Sicherung zurückstellen |
| Kritische Domainverlängerungen | Nach [P8.18](#p818--reguläre-verlängerung-oder-drohender-domainverlust) und [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) fristbezogen gesondert behandeln und bei Verlustgefahr eskalieren |
| Eingehende Zahlungen | Später mit dem Anbieterstatus abgleichen und nicht doppelt abbuchen |

Der Master Admin zeigt Systemstatus, Notbetrieb, Ursache, betroffene Funktionen und offene Aufträge. Nach erfolgreicher Sicherungsprüfung werden ausstehende Vorgänge kontrolliert abgearbeitet. Eine zuvor pausierte Bestellung wird durch den Wiederanlauf nicht automatisch zu einem bestätigten Kauf. Für Besucheranfragen gilt zusätzlich [P8.35](#p835--kontaktanfragen-bei-zustellstörungen).

---

## P8.33 · Rückkehr in den Normalbetrieb

**BESCHLOSSEN (Konzept)** · [DEC-P8-33-001](../decisions/REGISTER.md#dec-p8-33-001) · **PF-P8-33** · **GEPLANT**

Nach Rückkehr des Sicherungsziels prüft MAGICKS automatisch die folgenden fünf Punkte.

1. Der externe Speicher ist erreichbar und für Sicherungen nutzbar.
2. Die ausstehenden Daten sind vollständig nachgesichert.
3. Die Integrität der gesicherten Stände und ihre Zuordnung sind bestätigt.
4. Der Datenbankzustand ist konsistent und der Sicherungsrückstand geklärt.
5. Offene Aufträge sind abgeglichen, mögliche Doppelverarbeitungen geklärt und die Speicherreserven ausreichend.

Sind alle Prüfungen erfolgreich, gibt MAGICKS den Normalbetrieb automatisch frei und benachrichtigt den Owner. Bei Unstimmigkeiten bleiben nur betroffene Funktionen gesperrt. Der Owner erhält den Befund zur manuellen Prüfung und Freigabe. Ein erreichbarer Speicher allein genügt nicht. Beim **vollständigen Serverausfall** gilt das gesonderte Verfahren mit Freigabe nach [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf).

---

## P8.34 · Kundeninformation bei Störungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-34-001](../decisions/REGISTER.md#dec-p8-34-001) · **PF-P8-34** · **GEPLANT**

Die Auswirkung auf den jeweiligen Kunden bestimmt den Kommunikationsweg. Eine gemeinsame technische Ursache soll pro betroffenem Kunden nachvollziehbar sein, ohne wiederholte identische Meldungen zu erzeugen.

| Auswirkung | Geplante Information |
| --- | --- |
| Interner Sicherungsfehler ohne Kundenauswirkung | Interne Bearbeitung ohne allgemeine Kundenmeldung |
| Sicherung eines Uploads verzögert | Direkter Hinweis am Upload |
| Erstellung der Website verzögert | Hinweis im Kundenportal |
| Funktion vorübergehend gesperrt | Hinweis an der betroffenen Funktion |
| Längerer Ausfall einer Kundenwebsite | Automatische E-Mail an betroffene Kunden |
| Zuvor gemeldete Störung behoben | Entwarnung für die zuvor informierten Kunden |
| Datenverlust bestätigt | Persönliche Eskalation und gesonderte Kommunikation |

Im Master Admin sind konfigurierbare Benachrichtigungsschwellen, mehrsprachige Vorlagen, betroffene Kunden, Versandhistorie, manuelle Sondermitteilungen und Schutz vor mehrfachen Benachrichtigungen vorgesehen. Die Stufen und ihr gemeinsamer Fristbeginn stehen in [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen). Verbindliche Informationspflichten sind unabhängig von der technischen Einstellung in P12 zu klären. Bei einem Totalausfall sind die persönliche Alarmierung nach [P8.50](#p850--persönliche-alarmierung-des-owners) und der unabhängige Kundenversand nach [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall) getrennt nachzuweisen.

---

## P8.35 · Kontaktanfragen bei Zustellstörungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-35-001](../decisions/REGISTER.md#dec-p8-35-001) · **PF-P8-35** · **GEPLANT**

Die Weiterleitung ist in allen drei Mietpaketen enthalten. Jede Anfrage erhält eine eindeutige Vorgangsnummer. Die Plattform nimmt sie erst nach erfolgreicher Speicherung als eingegangen an. Schlägt die Speicherung fehl, zeigt das Formular einen verständlichen Fehler und verfügbare alternative Kontaktwege. Der Besucher darf daraus keinen erfolgreichen Eingang ableiten.

Bis zur bestätigten Übergabe an den Maildienst liegen die zur Zustellung benötigten Daten geschützt und projektbezogen vor. Bei eindeutig vorübergehendem Fehlschlag erfolgen kontrollierte Wiederholungen. Bei unklarem Ausgang prüft MAGICKS vor jedem weiteren Versuch den bisherigen Status. Ein manueller Neuversand ist nur kontrolliert, ohne Doppelverarbeitung und mit noch zulässig vorhandener Nachricht möglich. Nach der Übergabe oder bei Fristablauf gilt [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes).

Der Master Admin sieht übergebene, ausstehende und fehlgeschlagene Vorgänge, betroffene Websites und die Möglichkeit zum kontrollierten Neuversand. Standardmäßig bleiben die Inhalte ausgeblendet. [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) gilt weiter. Es gibt im Grundangebot kein dauerhaftes Nachrichtenarchiv und keine automatische KI-Auswertung. Eine Übergabe an den Maildienst belegt weder den Empfang im Postfach noch das Lesen der Nachricht.

---

## P8.36 · Verifizierte Empfänger und Ersatzadresse

**BESCHLOSSEN (Konzept)** · [DEC-P8-36-001](../decisions/REGISTER.md#dec-p8-36-001) · **PF-P8-36** · **GEPLANT**

Vor Veröffentlichung ist die Hauptadresse des jeweiligen Kontaktformulars zu verifizieren. Der Kunde kann zusätzlich eine verifizierte Ersatzadresse hinterlegen und für den Ausweichversand ausdrücklich freigeben. Sie ist freiwillig. Die Zustellungsüberwachung und der optionale Ersatzweg sind in ONE, BUSINESS und PRO ohne Aufpreis enthalten. Eine manuelle Testmail steht dem Kunden zur Verfügung.

| Rückmeldung | Reaktion |
| --- | --- |
| Vorübergehender Fehler | Kontrolliert innerhalb der verbleibenden Frist wiederholen |
| Bestätigter Fehlschlag der Hauptzustellung | Nur bei noch vorhandener Nachricht und ausdrücklich freigegebener, verifizierter Ersatzadresse automatisch ausweichen |
| Ausgang unklar | Zuerst Status klären. Keine parallele Zustellung oder blinde Wiederholung |
| Spätere Rückmeldung nach Inhaltslöschung | Technischen Fehler melden. Eine bereits gelöschte Nachricht lässt sich nicht mehr weiterleiten. |

Bei Zustellproblemen wird der Kunde über das Portal und die separate Vertragskontaktadresse informiert. Bei dauerhaftem Fehler erfolgt die Benachrichtigung sofort. Anhaltende Probleme lösen eine Warnung im Master Admin aus. Die Vertragskontaktadresse dient der Benachrichtigung und wird dadurch nicht zum freigegebenen Empfänger von Besucheranfragen. Bei sensiblen Anfragen gelten die zusätzlichen Prüfvorbehalte aus [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb). Statusabgleich, Schlusswarnung und Eskalation richten sich nach [P8.123](#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen).

Bei MAGICKS Mail nach [P8B.53](P8B-MAGICKS-Mail.md#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) die Belegung betroffener Formularziele beachten. Eine zweite Adresse für dasselbe Postfach ist als Ersatz ungeeignet. Ziel und Freigabe nach [P8B.54](P8B-MAGICKS-Mail.md#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) und [P8B.55](P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger) auch bei Aliasänderungen prüfen. Zustellfrist, Löschung und Schutz vor Doppelversand bleiben bestehen.

---

## P8.37 · Zustellfrist und Löschung des Nachrichtentextes

**BESCHLOSSEN (Konzept)** · [DEC-P8-37-001](../decisions/REGISTER.md#dec-p8-37-001) · **PF-P8-37** · **GEPLANT**

**Konfigurierbarer Startwert für alle drei Mietpakete** sind maximal **72 Stunden** ab Eingang für die zustellungsbedingte Zwischenspeicherung. Innerhalb des Fensters sind kontrollierte Wiederholungen und gegebenenfalls der Ersatzweg aus [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse) vorgesehen. Ein weiterer Versuch setzt die Frist nicht zurück. Bei dauerhaftem Fehler erhält der Kunde sofort eine Meldung. Bei weiterhin offenem Vorgang folgt vor Ablauf eine erneute Warnung.

| Ereignis | Nachrichtentext | Etwaige Anhänge |
| --- | --- | --- |
| Bestätigte Übergabe der Anfrage an den Maildienst für das Unternehmen | Sofort automatisch löschen | Eigene Abruffrist nach [P8.43](#p843--abruf-und-löschung-der-anhänge) beginnt |
| Endgültig fehlgeschlagene Übergabe ohne Erfolg | Nur solange zur Zustellung erforderlich, spätestens nach 72 Stunden automatisch löschen | Spätestens 72 Stunden nach Eingang löschen |
| Unklarer Ausgang beim Fristende | Keine unbegrenzte Verlängerung. Nachrichtentext spätestens bei Fristende löschen und den Status ohne erneuten Blindversand klären | Ebenfalls spätestens bei Fristende löschen. Auch bei einer späten Rückmeldung keine neue Abruffrist gemäß [P8.123](#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) |

Der technische Verlauf enthält Statusinformationen ohne Nachrichtentext. Die Wiederherstellung aus einer Sicherung darf gelöschte Inhalte und abgelaufene Zugriffe nicht wieder zugänglich machen. Die Eingangsbestätigung an den Besucher aus [P8.39](#p839--eingangsbestätigung-für-besucher) löst die Löschung der für das Unternehmen bestimmten Nachricht nicht aus. [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und die Prüfung in P12 gelten weiterhin. Die technische Umsetzung von Löschung, Ausnahmen und Wiederherstellung aus Sicherungen bleibt zu prüfen.

---

## P8.38 · Mehrstufiger Schutz vor Formularmissbrauch

**BESCHLOSSEN (Konzept)** · [DEC-P8-38-001](../decisions/REGISTER.md#dec-p8-38-001) · **PF-P8-38** · **GEPLANT**

Alle Pakete erhalten einen unsichtbaren Basisschutz mit einem versteckten Prüffeld (Honeypot), Begrenzung der Anfragen pro Zeitraum und Erkennung wiederholter identischer Nachrichten. Nur bei Auffälligkeiten ist eine zusätzliche Sicherheitsprüfung vorgesehen. Cloudflare Turnstile bleibt ein optionaler Prüfkandidat. Die Medienplanung nach [P8.76](#p876--auslieferung-von-bildern-und-medien) ist davon unabhängig.

Die Prüfung erfolgt ohne automatische KI-Auswertung des Nachrichteninhalts. Wie Wiederholungen ohne zusätzliches Nachrichtenarchiv erkannt werden, wird in P9 und P12 geklärt. Eine blockierte Einsendung löst keine Bestätigungsmail aus. Die Bedienbarkeit der zusätzlichen Prüfung ist bei der späteren Qualitätssicherung zu berücksichtigen.

Der Master Admin konfiguriert die Schutzstufen und sieht die Zahl eingegangener Anfragen, blockierter Spamversuche, auffällige Websites und geschätzte vermiedene Versandkosten. Die Schätzung wird separat ausgewiesen und nicht als tatsächlich erzielter Ertrag verbucht.

---

## P8.39 · Eingangsbestätigung für Besucher

**BESCHLOSSEN (Konzept)** · [DEC-P8-39-001](../decisions/REGISTER.md#dec-p8-39-001) · **PF-P8-39** · **GEPLANT**

Nach erfolgreicher Annahme sieht der Besucher eine Bestätigung auf der Website. Eine zusätzliche E-Mail ist in allen Paketen enthalten und **standardmäßig deaktiviert**. Das Unternehmen kann sie je Kontaktformular im Kundenportal einschalten und den Text anpassen. Logo, Markenfarben und die verwendete Website-Sprache bestimmen die Darstellung. MIA darf auf Wunsch beim Erstellen einer Vorlage helfen. Dafür benötigt sie keinen Inhalt einer eingegangenen Anfrage.

Die Bestätigungsmail setzt erfolgreiche Annahme und bestandene Spamprüfung voraus. Sie enthält keine sensiblen Nachrichteninhalte. Eine geeignete Formulierung ist „Vielen Dank. Ihre Anfrage ist eingegangen.“ Die Meldung verspricht keine Zustellung im Empfängerpostfach. Die Weiterleitung an das Unternehmen und die optionale Bestätigung an den Besucher sind getrennte Vorgänge. Der Master Admin überwacht Versandlimits und Kosten. Die konkreten Grenzen bleiben offen.

---

## P8.40 · Versanddomain und Antwortadressen

**BESCHLOSSEN (Konzept)** · [DEC-P8-40-001](../decisions/REGISTER.md#dec-p8-40-001) · **PF-P8-40** · **GEPLANT**

Als Standard ist eine zentrale MAGICKS-Versanddomain vorgesehen. Der Anzeigename nennt das Unternehmen. Eine eigene Kundendomain ist nach erfolgreicher Verifizierung optional. Bei technisch unterstützten, von MAGICKS verwalteten Domains soll die Einrichtung automatisch erfolgen. Der Master Admin sieht Konfiguration und Status. Die Funktion steht unabhängig von einem gebuchten MAGICKS-Mail-Paket zur Verfügung.

| Nachricht | Empfänger | Antwort über Reply-To |
| --- | --- | --- |
| Weitergeleitete Anfrage | Verifiziertes Unternehmen beziehungsweise dessen freigegebene Ersatzadresse | Die Antwort der Firma geht direkt an die angegebene Besucheradresse. |
| Optionale Eingangsbestätigung | Besucher | Die Antwort des Besuchers geht an das Unternehmen. |

Absenderdomain und Antwortadresse erfüllen unterschiedliche Aufgaben. Eine im Formular eingegebene Adresse berechtigt nicht zum Versand unter der Domain des Besuchers. [P8B.78](P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) konkretisiert den zentralen Formularabsender `kontakt@forms.magicks.de` und den bevorzugten Dienst Resend. Plattformmails nutzen den eigenen Versandweg über `system.magicks.de`. Beide Wege benötigen getrennte technische und wirtschaftliche Nachweise. Anbieterfreigabe und Einrichtung stehen aus. Die optionale verifizierte Kundendomain und die beiden Antwortwege bleiben erhalten.

---

## P8.41 · Optionale Anhänge im Kontaktformular

**BESCHLOSSEN (Konzept)** · [DEC-P8-41-001](../decisions/REGISTER.md#dec-p8-41-001) · **PF-P8-41** · **GEPLANT**

Jedes Kontaktformular startet **ohne aktivierte Anhänge**. Der Kunde kann die Funktion je Formular einschalten und zugelassene Typen, Anzahl und Größe innerhalb der Paketgrenzen einstellen. Hochgeladene Dateien werden vor Bereitstellung sicherheitstechnisch geprüft. Nur freigegebene Dateien erhalten geschützte, zeitlich begrenzte Downloadlinks. Ungeprüfte oder abgelehnte Dateien dürfen nicht per Link verfügbar werden.

Eine Werkstatt kann so etwa Schadensbilder empfangen. Für sensible Dokumente ist vorher eine gesonderte Prüfung erforderlich. Die technische Uploadfunktion ist keine pauschale Freigabe für solche Inhalte. Anhänge werden nicht automatisch durch KI ausgewertet. Das reguläre Bilderkontingent und die Kundenmediathek bleiben getrennt. Im Master Admin werden Speicherverbrauch und Kosten sichtbar. Die automatische Löschung folgt [P8.43](#p843--abruf-und-löschung-der-anhänge).

Die Regeln für Zugang, Formate, abgelehnte Dateien und ungesendete Uploads stehen in [P8.44](#p844--zugriff-auf-formularanhänge) bis [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads). Die Fristen nach [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.43](#p843--abruf-und-löschung-der-anhänge) setzen eine angenommene Anfrage voraus.

---

## P8.42 · Inklusivumfang und Grenzen pro Anfrage

**BESCHLOSSEN (Konzept)** · [DEC-P8-42-001](../decisions/REGISTER.md#dec-p8-42-001) · **PF-P8-42** · **GEPLANT**

Die folgenden konfigurierbaren Startwerte gelten pro einzelner Besucheranfrage. Beide Grenzen sind gleichzeitig einzuhalten. Der Gesamtwert gilt für alle Anhänge der Anfrage zusammen. Die Zahl der Kontaktformulare stammt aus [P2.2](P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen).

| Leistung | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Enthaltene Kontaktformulare je Website | 1 | 3 | 10 |
| Anhänge je Anfrage | 3 | 5 | 10 |
| Gesamtgröße je Anfrage | 10 MB | 25 MB | 50 MB |
| Sicherheitsprüfung und geschützte Downloadlinks | inklusive | inklusive | inklusive |
| Zusatzpreis für die enthaltene Funktion | 0 € | 0 € | 0 € |

Bei ONE überschreiten zwei Dateien mit zusammen 11 MB das Gesamtlimit. Vier Dateien mit zusammen 8 MB überschreiten die Anzahl. Die Ablehnung soll die jeweils betroffene Grenze verständlich benennen. Eine temporäre Datei aus einem Besucherformular verbraucht keinen Bildplatz der Website.

Die Grenzen sind über das Pricebook erweiterbar. Zusätzliche Preise oder unbegrenzte Nutzung wurden nicht beschlossen. Schutz vor übermäßigem Gesamtverbrauch, tatsächliche Speicher- und Übertragungskosten sowie automatische Bereinigung sind einzuplanen. Technische und wirtschaftliche Prüfung vor Marktstart, einschließlich der genauen Größenberechnung und der Grenzen für die Gesamtnutzung. Das Entgelt für ein weiteres Formular ist ein eigener, bisher lediglich vorgeschlagener Posten in P2.5.

Für den Gesamtverbrauch je Paket und den Schutz des gemeinsamen VPS gilt zusätzlich [P8.48](#p848--gesamtverbrauch-und-speichergrenzen). Bei einer gesperrten Uploadfunktion bleibt die Möglichkeit einer reinen Textanfrage gemäß [P8.35](#p835--kontaktanfragen-bei-zustellstörungen) bestehen, solange die Speicherung funktioniert.

---

## P8.43 · Abruf und Löschung der Anhänge

**BESCHLOSSEN (Konzept)** · [DEC-P8-43-001](../decisions/REGISTER.md#dec-p8-43-001) · **PF-P8-43** · **GEPLANT**

**Konfigurierbarer Startwert für ONE, BUSINESS und PRO** sind **sieben Tage ab bestätigter Übergabe der Anfrage an den Maildienst** für die Haupt- oder zulässige Ersatzadresse des Unternehmens. Weder der ursprüngliche Upload noch eine Bestätigungsmail an den Besucher oder der erste Download starten diese Abruffrist. Die E-Mail an das Unternehmen zeigt den Ablaufzeitpunkt direkt an. Die Verknüpfung des angezeigten Zeitpunkts mit der tatsächlichen Übergabe muss technisch nachgewiesen werden.

Während der Frist bleibt nur der geschützte Abruf der betreffenden Dateien möglich. Der berechtigte Kunde kann eine Datei sofort löschen. Nach vorzeitiger Löschung oder Ablauf darf der Link keinen Zugriff mehr gewähren. Die Anhänge werden automatisch nach Ablauf entfernt. Bei endgültig fehlgeschlagener Übergabe ohne erfolgreiche Weiterleitung gilt für die Anhänge spätestens die 72-Stunden-Grenze ab Eingang nach [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes). Die Löschung des Nachrichtentextes ist unabhängig vom weiteren Dateiabruf.

**Beispiel mit verzögerter Übergabe.** Eine Anfrage geht am Freitag um 17 Uhr ein. Am Montag um 9 Uhr, nach 64 Stunden in einer Woche ohne Zeitumstellung, bestätigt der Maildienst die Übergabe. Der Nachrichtentext wird dann gelöscht. Die Datei bleibt bis zum folgenden Montag um 9 Uhr abrufbar, sofern der Kunde sie nicht früher löscht. Ohne erfolgreiche Übergabe bei endgültigem Fehlschlag endet die Aufbewahrung spätestens am ersten Montag um 17 Uhr.

Die Angabe von sieben Tagen bezeichnet die Abrufzeit nach der Übergabe. Die vorherige Wartezeit kann die gesamte technische Speicherdauer verlängern. Die Downloadfunktion begründet kein dauerhaftes Nachrichtenarchiv. Das Zugangsmodell steht in [P8.44](#p844--zugriff-auf-formularanhänge). Löschkonzept, verspätete Statusmeldungen, Sicherungskopien, technische Zugriffskontrolle und datenschutzrechtliche Bewertung sind in P9 und P12 zu klären. Für die bereits festgelegten Folgen eines unklaren oder verspäteten Ergebnisses gilt [P8.123](#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen).

---

## P8.44 · Zugriff auf Formularanhänge

**BESCHLOSSEN (Konzept)** · [DEC-P8-44-001](../decisions/REGISTER.md#dec-p8-44-001) · **PF-P8-44** · **GEPLANT**

Ein weitergeleiteter Link allein gibt keine Datei frei. Für ONE, BUSINESS und PRO gilt der folgende Zugang ohne Aufpreis. Die Berechtigung bezieht sich auf die konkrete Anfrage und deren Projekt. Sicherheitsfreigabe nach [P8.41](#p841--optionale-anhänge-im-kontaktformular), laufende Abruffrist und Löschstatus nach [P8.43](#p843--abruf-und-löschung-der-anhänge) gelten bei jedem Abruf.

| Situation | Zugang |
| --- | --- |
| Im Portal angemeldet und für die betroffene Anfrage berechtigt | Direkter Abruf innerhalb der bestehenden Freigabe |
| Kein passender Portalzugang | Abruf nach Eingabe eines einmalig verwendbaren Bestätigungscodes. Versand ausschließlich an die für diese Anfrage tatsächlich verwendete, verifizierte Hauptadresse oder die zulässige Ersatzadresse nach [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse). |
| Link weitergeleitet, anderes Projekt oder kein gültiger Nachweis | Kein Zugriff allein aufgrund des Links, der Anmeldung in einem anderen Projekt oder einer frei eingegebenen Adresse |
| Datei gelöscht, Frist abgelaufen oder Sicherheitsfreigabe fehlt | Kein Abruf, auch mit gültiger Sitzung oder zuvor erhaltenem Code |

Der reine Dateiabruf per Code erfordert keinen weiteren kostenpflichtigen Portalbenutzer und verleiht keine Portalrechte. Ein Code verlängert die Abruffrist nicht. Wer Zugriff auf das autorisierte Postfach hat, kann auch den Code empfangen. Die Prüfung sensibler Unterlagen nach [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) und die Anforderungen aus [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) bleiben bestehen.

Im Master Admin sind Zähler für erfolgreiche und fehlgeschlagene Abrufe, auffällige Zugriffsversuche, Speicherverbrauch und Versandkosten vorgesehen. Codegültigkeit und Versuchslimits sind konfigurierbar. Standardmäßig gibt es keine Einsicht in Anhänge. Konkrete Werte, Berechtigungsprüfung, Adresswechsel und Sperrung früherer Freigaben sind in P9 und P12 zu klären.

---

## P8.45 · Zulässige Dateiformate je Formular

**BESCHLOSSEN (Konzept)** · [DEC-P8-45-001](../decisions/REGISTER.md#dec-p8-45-001) · **PF-P8-45** · **GEPLANT**

Die Anhangsfunktion bleibt gemäß [P8.41](#p841--optionale-anhänge-im-kontaktformular) zunächst ausgeschaltet. Erst bei Aktivierung gilt die Standardauswahl. Der Master Admin verwaltet die global zulässigen Formate. Der Kunde darf diese Auswahl je Formular weiter einschränken und zulässige optionale Formate aktivieren.

| Formatgruppe | Planung |
| --- | --- |
| JPG, JPEG, PNG, WebP, HEIC und PDF | Standardauswahl bei aktivierten Anhängen |
| Word und Excel | Optional, nur nach zusätzlicher Sicherheitsprüfung und innerhalb der globalen Freigabe |
| Videos und weitere Formate | Später prüfbar, zum Start gesperrt |
| Ausführbare Dateien und Archive, etwa EXE, ZIP und RAR | Ausgeschlossen |

Die Grenzen aus [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage) gelten auch für optionale Dateien. Eine erlaubte Endung alleine genügt nicht zur Freigabe nach [P8.41](#p841--optionale-anhänge-im-kontaktformular). Die genaue Auswahl der Office-Formate und der technische Nachweis der Dateiprüfung bleiben offen. Für sensible Inhalte gilt [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb). Eine Werkstatt darf beispielsweise auch bei global freigegebenen PDF-Dateien ihr Formular auf Bilder begrenzen.

---

## P8.46 · Fehler bei einzelnen Anhängen

**BESCHLOSSEN (Konzept)** · [DEC-P8-46-001](../decisions/REGISTER.md#dec-p8-46-001) · **PF-P8-46** · **GEPLANT**

Fehler möglichst beim Hochladen melden. Die betroffene Datei klar benennen und den Grund verständlich angeben, etwa Typ, Anzahl, Gesamtgröße, Beschädigung oder abgelehnte Prüfung. Gültige Anhänge und der bereits eingegebene Text bleiben im laufenden Formular erhalten. Die Frist für ungesendete Dateien richtet sich nach [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads).

Der Besucher kann die Datei ersetzen oder entfernen. Die Anfrage darf ohne die betroffene Datei nur nach bewusster Bestätigung des Besuchers versendet werden. Keine stille Entfernung und kein automatischer Teilversand. Beim Ersetzen erneut die Formate nach [P8.45](#p845--zulässige-dateiformate-je-formular) und die Grenzen nach [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage) prüfen. Ungeprüfte oder abgelehnte Dateien bleiben gesperrt. Der Master Admin sieht die fehlgeschlagenen Prüfungen als Statistik ohne Dateiinhalt.

---

## P8.47 · Bereinigung nicht abgesendeter Uploads

**BESCHLOSSEN (Konzept)** · [DEC-P8-47-001](../decisions/REGISTER.md#dec-p8-47-001) · **PF-P8-47** · **GEPLANT**

Dateien aus einem noch nicht abgesendeten Besucherformular liegen nur vorübergehend vor. Der konfigurierbare Startwert beträgt **60 Minuten Inaktivität**. Nach dieser Zeit werden die temporären Dateien automatisch gelöscht. Beim bewussten Entfernen einer Datei wird diese sofort gelöscht, beim ausdrücklichen Abbruch werden alle zugehörigen temporären Dateien gelöscht. Beim bloßen Schließen des Browsers greift die Bereinigung wegen Inaktivität.

| Zustand | Maßgebliche Regel |
| --- | --- |
| Formular noch in Bearbeitung | Inaktivität, Entfernen oder Abbruch nach diesem Abschnitt. Keine Kundenmediathek und keine reguläre Sicherung dieser temporären Dateien. |
| Abgesendet und erfolgreich als Anfrage angenommen | Zustellfenster nach [P8.35](#p835--kontaktanfragen-bei-zustellstörungen) und [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes). Die Bereinigung ungesendeter Uploads darf diese Anhänge nicht mehr erfassen. |
| Übergabe an den Maildienst für das Unternehmen bestätigt | Sieben Tage Abruf als Startwert nach [P8.43](#p843--abruf-und-löschung-der-anhänge), vorbehaltlich früherer Löschung |
| Fehlgeschlagene oder bis zum Fristende unbestätigte Übergabe | Spätestens 72 Stunden nach Eingang löschen. Spätere Rückmeldungen gemäß [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.123](#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) ohne erneuten Zugriff abgleichen. |

Im Master Admin sind die Inaktivitätsfrist, der Speicherverbrauch und die automatischen Bereinigungen sichtbar. Das vorläufige Hochladen ist kein bestätigter Projektstand nach [P8.29](#p829--datenverlust-und-sicherungsziele). Die technische Trennung von regulären Sicherungen, der Aktivitätsnachweis und die gleichzeitige Annahme und Bereinigung sind in P9 und P12 zu prüfen.

Bei Vertragskunden im Kundenportal gelten stattdessen [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) und [P8.81](#p881--intelligente-wiederaufnahme-von-uploads). Die getrennten Fristen der Medienverwaltung stehen in [P8.74](#p874--automatische-speicherbereinigung).

---

## P8.48 · Gesamtverbrauch und Speichergrenzen

**BESCHLOSSEN (Konzept)** · [DEC-P8-48-001](../decisions/REGISTER.md#dec-p8-48-001) · **PF-P8-48** · **GEPLANT**

Zusätzlich zu den Grenzen **je Anfrage** aus [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage) erhält jedes Mietpaket konfigurierbare Grenzen für den Gesamtverbrauch. Ausreichende Reserven für den regulären Betrieb einplanen. Zahlenwerte erst aus Tests und gemessenen Kosten ableiten. Im Master Admin sind individuelle Erhöhungen möglich.

1. Speicherverbrauch und tatsächliche Speicherkosten je Kunde und Website, tägliches und monatliches Uploadvolumen, Entwicklung und Auffälligkeiten anzeigen.
2. Ungewöhnlichen Verbrauch früh melden und auch den freien Speicher des gesamten VPS überwachen. Die Systemreserven aus [P8.30](#p830--ausfall-des-externen-sicherungsziels) berücksichtigen.
3. Bei kritischer Auslastung vorübergehend die Annahme **neuer Anhänge** einschränken. Den Versand ohne Anhang bei verfügbarer Nachrichtenspeicherung weiter anbieten. Bereits ausgewählte Dateien nicht still verwerfen. Es gelten [P8.35](#p835--kontaktanfragen-bei-zustellstörungen) und [P8.46](#p846--fehler-bei-einzelnen-anhängen).
4. Bereits angenommene Dateien nach ihren eigenen Fristen behandeln. Keine automatische kostenpflichtige Erweiterung. Eine Erhöhung des Paketlimits ist keine Freigabe zur Infrastrukturbeschaffung nach [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau).

Speicherbelegung und übertragenes Volumen getrennt zeigen. Bei 200 Anfragen zu je 50 MB ergeben sich rechnerisch 10.000 MB Eingang an einem Tag. Daraus allein folgt weder eine feste Plattengröße noch ein Tarifpreis.

---

## P8.49 · Unabhängige Außenüberwachung

**BESCHLOSSEN (Konzept)** · [DEC-P8-49-001](../decisions/REGISTER.md#dec-p8-49-001) · **PF-P8-49** · **GEPLANT**

In der Entwicklung bleibt die lokale Überwachung aus [P8.24](#p824--überwachung-und-alarmierung) vorgesehen. **Vor Produktionsbeginn** soll ein vom MAGICKS-VPS unabhängiger Dienst die Erreichbarkeit von außen prüfen und den Owner auch bei vollständigem Serverausfall erreichen. Die frühere Offenheit des Einführungszeitpunkts in DEC-P8-24-001 wird damit präzisiert. Anbieterwahl, Kosten, Konfiguration und Betriebsnachweis sind offen.

**HetrixTools** ist der bevorzugte Prüfkandidat, **UptimeRobot** die Alternative. Einen kostenlosen Einstieg bevorzugen. Es ist kein zweiter eigener Überwachungsserver eingeplant. Ein kostenpflichtiger Ausbau erfordert die Zustimmung des Owners. Grafana Cloud Free bleibt zurückgestellt.

Für den Start konkretisiert [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) den Umfang. Extern werden die MAGICKS-Plattform, die Erreichbarkeit des Backends und eine Referenzwebsite auf dem gemeinsamen Kunden-Webserver geprüft. Für die Kundendomains sind einzelne lokale Prüfungen vorgesehen. Die externe Referenz prüft den gemeinsamen Auslieferungsweg. Sie belegt keine externe Erreichbarkeit jeder einzelnen Kundendomain.

Im Master Admin unter **Systemstatus & Monitoring** die verfügbaren Ergebnisse über die Anbieterschnittstelle zusammenführen. Erreichbarkeit, Verfügbarkeit, Ausfalldauer, Verlauf, betroffene Projekte und Alarmregeln anzeigen. Bei einem Ausfall des Master Admin müssen die externen Alarme unabhängig weiterlaufen. Vor Produktionsstart Ausfall, Entwarnung und Abgleich nach Rückkehr praktisch prüfen.

Zusätzlich nach [P8.69](#p869--überwachung-der-überwachung) die Lebenszeichen der internen Überwachung extern kontrollieren und intern die fälligen Website-Prüfungen abgleichen. Den bevorzugten Tarif und die noch nachzuweisenden Funktionen beschreibt [P8.119](#p8119--externe-alarmierung-und-sms-guthaben).

---

## P8.50 · Persönliche Alarmierung des Owners

**BESCHLOSSEN (Konzept)** · [DEC-P8-50-001](../decisions/REGISTER.md#dec-p8-50-001) · **PF-P8-50** · **GEPLANT**

Lokale Betriebsdaten und interne Prozesse werden über [P8.24](#p824--überwachung-und-alarmierung) überwacht. Bei Ausfall des VPS muss der externe Anbieter die kritische Meldung selbst an den Owner senden können. Der Versand darf weder den Master Admin noch einen auf dem ausgefallenen VPS laufenden Mailprozess benötigen. Die dafür nötigen Ziele und Regeln sind auch beim externen Dienst zu hinterlegen.

| Dringlichkeit | Typischer Anlass | Geplanter Weg |
| --- | --- | --- |
| Information | Routinewartung | Anzeige im Master Admin |
| Warnung | Speicher wird knapp | E-Mail |
| Hoch | Einzelne Kundenwebsite ausgefallen | Sofort E-Mail und nach 5 Minuten SMS, falls die Störung anhält. |
| Kritisch | Gesamter VPS ausgefallen | Sofort unabhängiger Direktalarm per E-Mail und SMS an den Owner. |

Die Startkanäle aus [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) sind E-Mail an ein unabhängig erreichbares Postfach und SMS. Telegram ist zurückgestellt. Anrufe gehören weiterhin nicht zum Startumfang. [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) legen die konfigurierbaren Stufen und Erinnerungen fest. Für Anbieter, Kosten und Zustellnachweis gilt [P8.119](#p8119--externe-alarmierung-und-sms-guthaben). Gemeinsame Ursachen bündeln, betroffene Websites einzeln nachvollziehbar lassen. Nach bestätigter Wiederherstellung gemäß [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) automatisch entwarnen. Die persönliche Alarmierung bei Sicherungsstörungen nach [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko) und die Eskalation kritischer Domainvorfälle nach [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) bleiben erhalten.

Im Master Admin sollen Kanäle, Schwellen, Ruhezeiten und Wiederholungen einstellbar sein, soweit die Schnittstelle dies unterstützt. Kritische Meldungen müssen auch während Ruhezeiten durchkommen. Verfügbarkeit der Kanäle, Rückmeldung einer Bestätigung, Wiederholungen, Bündelung und synchronisierte Einstellungen beim Anbieter nachweisen. Kundenbenachrichtigungen richten sich gesondert nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) und [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall).

---

## P8.51 · Zeitplan für Kundenmeldungen bei Website-Ausfällen

**BESCHLOSSEN (Konzept)** · [DEC-P8-51-001](../decisions/REGISTER.md#dec-p8-51-001) · **PF-P8-51** · **GEPLANT**

Für Website-Ausfälle gelten die folgenden **konfigurierbaren Startwerte**. Damit wird die bislang offene Schwelle in [P8.34](#p834--kundeninformation-bei-störungen) konkretisiert. Eine vollständige Störung, ihre Bestätigung und die Benachrichtigung sind getrennte Ereignisse.

| Stufe | Aktion bei fortbestehendem Ausfall |
| --- | --- |
| Sofort nach Bestätigung | Intern gemäß [P8.50](#p850--persönliche-alarmierung-des-owners) alarmieren |
| Nach 5 Minuten | Hinweis im Kundenportal, sofern erreichbar |
| Nach 15 Minuten | Automatische E-Mail an die betroffenen Kunden |
| Nach 60 Minuten | Erste Aktualisierung zum Bearbeitungsstand |
| Danach alle 2 Stunden | Weitere Statusmeldung, solange der Ausfall anhält |
| Nach Wiederherstellung | Offene Folgemeldungen stoppen und zuvor informierte Kunden automatisch benachrichtigen |

**Beschlossener Fristbeginn.** Ist der tatsächliche Beginn des Website-Ausfalls zuverlässig belegt, laufen alle Kundenfristen ab diesem Zeitpunkt. Andernfalls zählen sie ab Bestätigung der Störung gemäß [P8.59](#p859--fehlalarme-und-ausfallbestätigung). Letzte erfolgreiche Prüfung, erster Fehlerhinweis, belegter Beginn, Bestätigung und Versand getrennt führen. Aus einer Messlücke keinen Ausfallbeginn ableiten. Die Empfangsbestätigung des Owners hat keinen Einfluss auf die Kundenfristen.

Die gestaffelten Kundenmeldungen erst nach Bestätigung des Website-Ausfalls auslösen. Alle bereits fälligen Stufen in einer aktuellen Mitteilung bündeln und als berücksichtigt vermerken. Sind beim Bestätigen bereits mindestens 15 Minuten seit dem belegten Beginn vergangen und dauert der Ausfall an, geht die E-Mail sofort heraus. Die nächste noch offene Stufe behält ihren ursprünglichen Termin. Doppelmeldungen auch beim Wechsel des Versandwegs nach [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall) vermeiden.

**Beispiel mit denselben Prüfergebnissen.** Letzte erfolgreiche Prüfung um 10:00 Uhr, bestätigter Ausfall um 10:30 Uhr. Alle Uhrzeiten sind Beispiele für die Startwerte bei fortdauerndem Ausfall.

| Beleglage bei Bestätigung | Fristbeginn | Portalhinweis und erste E-Mail | Erstes Update |
| --- | --- | --- | --- |
| Beginn um 10:01 Uhr zuverlässig belegt | 10:01 Uhr | Fällige Stufen um 10:30 Uhr bündeln, Portal soweit erreichbar aktualisieren und einmal mailen | 11:01 Uhr |
| Beginn unbekannt | 10:30 Uhr | Portal um 10:35 Uhr, E-Mail um 10:45 Uhr | 11:30 Uhr |

Der normale Prüftakt von 30 Minuten nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) bleibt bestehen. Eine E-Mail spätestens 15 Minuten nach jedem tatsächlichen Ausfallbeginn ist damit nicht zugesichert. Bei einer erfolglosen Wiederherstellungsprüfung nach [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) laufen die bisherigen Fristen weiter. Die Abgrenzung der gemessenen Ausfalldauer bei Datenlücken bleibt eine eigene Frage nach [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit).

Vorlagen sind mehrsprachig und individuell anpassbar. Pro betroffener Kundenbeziehung und Meldestufe Mehrfachversand vermeiden, Versandverlauf und Sondermitteilungen im Master Admin vorsehen. Bei Totalausfall gilt [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall). Teilstörungen nach [P8.57](#p857--betriebszustände-und-teilstörungen) werden gesondert bewertet. Unabhängige Informationspflichten bleiben zur Prüfung in P12.

---

## P8.52 · Kundenversand bei vollständigem Serverausfall

**BESCHLOSSEN (Konzept)** · [DEC-P8-52-001](../decisions/REGISTER.md#dec-p8-52-001) · **PF-P8-52** · **GEPLANT**

Wenn der gesamte MAGICKS-VPS ausfällt, soll ein unabhängiger Dienst auf Abruf die Kommunikation aus [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) übernehmen. Cloudflare Workers und Resend sind dafür **Prüfkandidaten**. Die Vormerkung für Plattformmails in P9 und die Auswahl für diesen Notfallweg sind getrennt zu prüfen. Für diesen Zweck ist zunächst kein zweiter eigener VPS eingeplant.

Die Präferenz für Resend nach [P8B.78](P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) entscheidet nicht über den hier beschriebenen Notfallweg. Dessen Verfügbarkeit und unabhängige Auslösung sind gesondert nachzuweisen.

1. Das externe Monitoring meldet die Störung direkt an den unabhängigen Dienst. Der persönliche Alarm nach [P8.50](#p850--persönliche-alarmierung-des-owners) bleibt eigenständig.
2. Der Dienst ermittelt anhand einer außerhalb des VPS verfügbaren Zuordnung, welche Kunden betroffen sind. Nur die für Zuordnung, Kontakt, Sprache und Versandabgleich nötigen Informationen vorsehen. Die Daten müssen bereits vor einem möglichen Ausfall verfügbar sein. Keine Formularinhalte, Anhänge oder vollständigen Kundenakten übertragen.
3. Der zuständige Versandweg führt die Meldestufen und die Entwarnung aus. Ein vorübergehend unerreichbares Portal darf den Mailversand nicht blockieren. Mehrfache Signale zur selben Stufe dürfen keinen Doppelversand auslösen.
4. Bei Rückkehr des VPS vor dem Fortsetzen der regulären Zustellung Vorfall, Empfänger, Meldestufe und Versandstatus abgleichen. Bei unklarem Versandstatus zuerst klären. Bereits erfolgte Meldungen oder Entwarnungen nicht erneut versenden.

**OFFEN vor Produktion** sind Eignung, Kosten, Pflichtangaben, Schutz und Aktualität der minimalen Empfängerdaten, Löschung und Adressänderung, Zuständigkeitswechsel bei teilweiser Erreichbarkeit sowie das Verhalten bei Ausfall des Notfalldienstes. P9 und P12 müssen diese Punkte konkretisieren. Der Notfalldienst übermittelt Informationen. Für den Wiederaufbau des Servers gilt [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf).

---

## P8.53 · Öffentliche Statusseite und private Betriebsansichten

**BESCHLOSSEN (Konzept)** · [DEC-P8-53-001](../decisions/REGISTER.md#dec-p8-53-001) · **PF-P8-53** · **GEPLANT**

Die öffentliche Statusseite soll auch ohne MAGICKS-VPS erreichbar sein. Vorgesehene Adresse ist **status.magicks.de**. Bevorzugt die Möglichkeiten des gewählten Monitoring-Anbieters nutzen. Unabhängige Erreichbarkeit, Domainanbindung, Kosten und die Pflege während eines Ausfalls vorab prüfen.

| Ansicht | Inhalt und Rechte |
| --- | --- |
| Öffentlich | Zusammengefasster Status von MAGICKS-Plattform, Kundenportal, Website-Hosting, KI-Diensten, Domainverwaltung und E-Mail-Diensten. Aktuelle Störungen, geplante Wartungen und historische Verfügbarkeit. Kundennamen, einzelne Kundendomains und Details zu einzelnen Projekten bleiben privat. |
| Kundenportal | Verfügbarkeit der eigenen Website, individuelle Störungshistorie und betroffene eigene Dienste gemäß den Projektberechtigungen |
| Master Admin | Übersicht über alle Websites und Dienste, manuelle Störungsmeldungen, Wartungsankündigungen und Steuerung der öffentlichen Informationen |

Öffentlich nur zusammengefasste Informationen anzeigen, aus denen sich einzelne Kunden nicht ableiten lassen. Bei einem Totalausfall kann das Kundenportal fehlen. Die öffentliche Seite ergänzt die direkte Kundeninformation nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) und [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall). Darstellung und Datengrundlage richten sich nach [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit) und [P8.57](#p857--betriebszustände-und-teilstörungen).

---

## P8.54 · Flexible Wartungsplanung

**BESCHLOSSEN (Konzept)** · [DEC-P8-54-001](../decisions/REGISTER.md#dec-p8-54-001) · **PF-P8-54** · **GEPLANT**

Wartungen möglichst ohne Unterbrechung durchführen. Bevorzugte Zeitfenster im Master Admin unter Berücksichtigung der Zeitzonen und der internationalen Nutzung planen. Es gibt kein starres wöchentliches Wartungsfenster. Dringende Sicherheitsupdates bleiben jederzeit möglich.

| Zeitpunkt | Geplantes Vorgehen |
| --- | --- |
| Vorbereitung | Betroffene Systeme und Kunden, Verantwortliche, geplante Dauer und Wiederherstellungsplan im Wartungskalender festhalten |
| Erwartete Einschränkungen | Betroffene Kunden möglichst 48 Stunden im Voraus informieren. Wartung auf der öffentlichen Statusseite nach [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten) ankündigen. |
| Während der Arbeiten | Nur die erwarteten Auswirkungen im betroffenen Umfang bei der Alarmierung berücksichtigen. Unabhängige Fehler bleiben meldepflichtig gemäß [P8.50](#p850--persönliche-alarmierung-des-owners). |
| Überschreitung des Wartungsfensters | Automatisch den regulären Störungsprozess nach [P8.50](#p850--persönliche-alarmierung-des-owners) und [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) einleiten. Den Vorfall mit der Wartung verknüpfen. |
| Abschluss | Wiederherstellung prüfen, Status aktualisieren, tatsächliche Ausfallzeit und Verlauf in der Wartungshistorie erfassen |

Die Ankündigungszeit ist ein Planungsziel. Sie darf ein dringendes Sicherheitsupdate nicht blockieren. Ein reserviertes Wartungsfenster allein zählt noch nicht als Ausfall. Die tatsächliche Einschränkung wird nach [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit) und [P8.57](#p857--betriebszustände-und-teilstörungen) ausgewiesen.

---

## P8.55 · Internes Verfügbarkeitsziel für Kundenwebsites

**BESCHLOSSEN (Konzept)** · [DEC-P8-55-001](../decisions/REGISTER.md#dec-p8-55-001) · **PF-P8-55** · **GEPLANT**

Für die Kundenwebsites gilt ein **internes Qualitätsziel von 99,9 %**. Die Bewertung erfolgt gemäß [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit). Die gemessene Verfügbarkeit ist im Master Admin und für die eigene Website im Kundenportal sichtbar.

Zum Marktstart wird keine vertragliche Prozentgarantie als Service Level Agreement (SLA) angeboten. Allein eine Unterschreitung des internen Ziels löst keine automatische Gutschrift aus. Vertragsgestaltung und etwaige Ansprüche sind in P12 zu prüfen. Aus diesem Ziel lässt sich kein Ausschluss anderer Ansprüche ableiten.

Geplante Wartungen und ungeplante Ausfälle getrennt erfassen. Wiederanlaufzeiten aus [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf) und Datenverlustziele aus [P8.29](#p829--datenverlust-und-sicherungsziele) betreffen andere Fragen und sind keine Verfügbarkeitsgarantie. Spätere SLA-Angebote bei geeigneter Redundanz und nachgewiesenem Betrieb bleiben eine Option.

---

## P8.56 · Messzeiträume und Auswertung der Verfügbarkeit

**BESCHLOSSEN (Konzept)** · [DEC-P8-56-001](../decisions/REGISTER.md#dec-p8-56-001) · **PF-P8-56** · **GEPLANT**

Für das Ziel aus [P8.55](#p855--internes-verfügbarkeitsziel-für-kundenwebsites) gilt ein **rollierendes Fenster von 365 Tagen**. Zusätzlich werden die **letzten 24 Stunden, 7, 30 und 90 Tage** ausgewertet. Für eine neue Website beginnt die Messung mit ihrer erfolgreichen Veröffentlichung nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand). Vorherige Zeiträume weder ergänzen noch als störungsfreie Zeit anrechnen. Bei kürzerer Laufzeit den tatsächlich erfassten Zeitraum kenntlich machen.

- Geplante Wartung und ungeplante Ausfallzeit getrennt ausweisen. Zusätzlich die tatsächliche Gesamtverfügbarkeit **einschließlich der Ausfallzeiten während Wartungen** zeigen. Dauer einer Ankündigung und tatsächliche Nichterreichbarkeit unterscheiden.
- Je Website die Datenbasis, Ausfallhäufigkeit und Dauer sichtbar machen. Der Master Admin sieht außerdem Gesamtverfügbarkeit der Plattform, durchschnittliche Antwortzeiten, historische Diagramme, Vergleichszeiträume und Warnungen bei negativer Entwicklung.
- Teilstörungen gemäß [P8.57](#p857--betriebszustände-und-teilstörungen) separat erfassen. Fehlende Messwerte als unbekannt kennzeichnen. Ein positives Stichprobenergebnis belegt nur den beobachteten Zeitpunkt. Ein kurzer Ausfall zwischen zwei Messungen kann unerkannt bleiben.
- **OFFEN** sind die genaue Berechnung bei Messlücken, Abgrenzung des Ausfallbeginns und -endes, Behandlung überlappender Wartung und Störung, Bezugsgröße der Zielbewertung bei Wartung, Aggregation der Plattformwerte und Warnschwellen. Keine Scheingenauigkeit aus dem Prüftakt ableiten.

**Rechenbeispiel.** Bei zwei Stunden nachgewiesener Nichterreichbarkeit und ansonsten durchgehend nachgewiesener Verfügbarkeit ohne Wartung ergeben sich über 30 Tage rund 99,72 % und über 365 Tage rund 99,98 %. Der Monatswert zeigt eine Auffälligkeit, obwohl der Jahreswert das interne Ziel erreicht. Das Beispiel ist keine Betriebsmessung.

---

## P8.57 · Betriebszustände und Teilstörungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-57-001](../decisions/REGISTER.md#dec-p8-57-001) · **PF-P8-57** · **GEPLANT**

Der beobachtete Zustand wird mit verständlichem Text und ergänzender Farbe dargestellt. Der Umfang der Prüfung und ihr Zeitpunkt müssen erkennbar bleiben. Ein erreichbarer Webserver allein belegt nicht, dass alle Funktionen arbeiten.

| Zustand | Farbe | Beispiel und Behandlung |
| --- | --- | --- |
| Betriebsbereit | Grün | Die überwachten Funktionen arbeiten im zuletzt geprüften Umfang. |
| Eingeschränkt | Gelb | Erhöhte Ladezeit oder einzelne fehlende Bilder. Einschränkung kenntlich machen. |
| Teilstörung | Orange | Kontaktformular oder wichtige Unterseite ausgefallen. Separat erfassen und bei kritischem Funktionsfehler alarmieren. |
| Ausgefallen | Rot | Website nicht erreichbar oder vollständig unbenutzbar. Bestätigte Ausfallzeit erfassen. |
| Wartung | Blau | Angekündigte Arbeiten nach [P8.54](#p854--flexible-wartungsplanung). Tatsächliche Einschränkungen zusätzlich dokumentieren. |
| Unbekannt | Grau | Keine zuverlässigen Messdaten. Weder Verfügbarkeit noch Totalausfall behaupten. |

Kontrollprüfungen sollen Fehlalarme reduzieren. Kritische Funktionsfehler gemäß [P8.50](#p850--persönliche-alarmierung-des-owners) melden, auch wenn die Startseite antwortet. Teilstörungen separat auswerten, ohne automatisch die gesamte Website als ausgefallen zu zählen. Im Master Admin Prüfintervalle und Schwellenwerte verwalten. Einzelne Befunde und Prüfprotokolle je Website einsehen. Die für den jeweiligen Nachweis angemessenen Prüfungen stehen in [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen). Keine routinemäßige Vollprüfung aller Funktionen aus der Zustandsanzeige ableiten.

---

## P8.58 · Leichtgewichtige Überwachung und ereignisbasierte Prüfungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-58-001](../decisions/REGISTER.md#dec-p8-58-001) · **PF-P8-58** · **GEPLANT**

**Für die Einzelprüfung jeder Kundenwebsite gilt zum Start ein Intervall von 30 Minuten.** Die früher erörterten 5 und 15 Minuten sind als Startwert verworfen. Auch eine Stunde ist kein Startwert. Die Intervalle bleiben im Master Admin konfigurierbar. Der Umfang der Außenüberwachung aus [P8.49](#p849--unabhängige-außenüberwachung) wird damit auf die gemeinsamen Ziele zum Start konkretisiert.

| Ziel | Starttakt oder Auslöser | Zuständigkeit |
| --- | --- | --- |
| MAGICKS-Plattform, Backend-Erreichbarkeit, Referenzwebsite auf dem gemeinsamen Kunden-Webserver | Jeweils jede Minute extern | Unabhängiger Dienst nach [P8.49](#p849--unabhängige-außenüberwachung), bevorzugter Kandidat HetrixTools |
| Einzelne Kundenwebsite | Alle 30 Minuten, zeitlich verteilt | Lokal über Prometheus und Blackbox Exporter. Leichte Erreichbarkeitsprüfung, Antwortzeit im selben Durchlauf. |
| CPU, Arbeitsspeicher und Plattenbelegung | Laufend | Lokale Betriebsüberwachung nach [P8.24](#p824--überwachung-und-alarmierung) |
| Auffälliger Einzelbefund | Kurzfristig gezielter und häufiger prüfen. Nach Behebung zum Normalintervall zurückkehren. | Backend mit passenden Prüfwerkzeugen |
| Umfangreiche Browser- und Qualitätsprüfungen | Ereignisbezogen und bei Bedarf manuell aus dem Master Admin | Vorhandene Warteschlange und isolierte Prüfung gemäß [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) und [P7A.9.22](P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers) |

Der gemeinsame externe Prüfpunkt kann einen zentralen Ausfall erkennen. Er deckt keine individuelle Domainstörung zuverlässig ab. Die lokale Einzelprüfung zeigt die Erreichbarkeit aus ihrer eigenen Perspektive. Bei einer Störung kurz nach einer erfolgreichen Prüfung kann der nächste reguläre Prüfzeitpunkt fast 30 Minuten entfernt sein. Kurze Störungen können dazwischen vollständig unbemerkt bleiben. Messlücken sichtbar lassen. Auffälligkeiten gemäß [P8.59](#p859--fehlalarme-und-ausfallbestätigung) bis [P8.64](#p864--ereignisbasierte-fehlererkennung-zwischen-prüfungen) gezielt prüfen. Den Fristbeginn für Kundenmeldungen nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) aus dem belegten Beginn oder ersatzweise aus der Bestätigung ableiten. Die 15-Minuten-Ziele der Sicherung nach [P8.29](#p829--datenverlust-und-sicherungsziele) bleiben unberührt.

### Welche Prüfung löst ein Ereignis aus?

| Anlass | Gezielter Prüfumfang |
| --- | --- |
| Ersterstellung oder umfassender Eingriff | Vollständige Qualitätssicherung einschließlich unabhängiger Gegenprüfung nach [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) |
| Text oder Bild geändert | Betroffene Inhalte, Darstellung, Medien und gegebenenfalls Ladeverhalten prüfen. Indirekte Auswirkungen einbeziehen. |
| Formular oder Empfänger geändert | Formularfunktion, Zuordnung und Empfänger prüfen. Nur Testdaten, keine echte Kundenanfrage und kein unbeabsichtigter Versand. |
| Gemeinsamer Formulardienst aktualisiert | Zentral prüfen, betroffene Integrationen anhand ihrer Versionen identifizieren und gezielt nachprüfen. Keine pauschale Wiederholung identischer Prüfungen für alle Websites. |
| Domain oder Zertifikat geändert | Betroffene Domain, DNS, HTTPS und Erreichbarkeit nach [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung) prüfen. Die laufende Zertifikatsüberwachung bleibt bestehen. |
| Veröffentlichung oder Rückkehr zu einer früheren Fassung | Tatsächlich ausgelieferte Version, Kundendomain, HTTPS und wesentliche Funktionen sofort nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) prüfen. |
| Fehler im Betrieb oder Kundenbeschwerde | Gezielte Diagnose, etwa bei wiederholten Bildfehlern, Serverfehlern, auffälligen Antwortzeiten, Zustellproblemen oder gescheiterter Zertifikatserneuerung. Vorhandene technische Signale ohne Auswertung von Kundeninhalten verwenden. |
| Kein Anlass | Leichte Überwachung fortführen. Keine stündlichen Durchläufe aller Unterseiten, täglichen Einzeltests sämtlicher Formulare, Links und Bilder oder wöchentlichen Browser-Vollprüfungen. |

**Schlanker Betrieb.** Die Steuerung gehört in das bestehende MAGICKS-Backend. Es entscheidet, welche Aufträge zulässig und noch erforderlich sind. Prometheus übernimmt die regelmäßigen Messungen. Für zusätzliche Aufträge bleibt es bei einem Zustellweg gemäß [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf). pg-boss ist bei geeigneter Node.js- und PostgreSQL-Umgebung bevorzugt. Die konkrete Technik bleibt zu prüfen. Grafana und der Master Admin stellen Ergebnisse bereit.

Playwright für Browserabläufe, Lighthouse für relevante Leistungsmessungen und Lychee für Links nur bei passendem Bedarf einsetzen. Die unabhängige Pflichtprüfung und die Freigaberegeln bleiben bestehen. Für die routinemäßige Überwachung ist keine KI vorgesehen. Keine zweite Warteschlange, separate Monitoring-Datenbank, zusätzliche KI-Rolle oder eigener Prüfserver zum Start. Gleichwertige Routineprüfungen nicht doppelt ausführen.

Als **Planwert** zunächst höchstens eine ressourcenintensive Hintergrundprüfung gleichzeitig. Live-Websites haben Vorrang. Nachrangige Aufgaben bei Last verschieben, Pflichtprüfungen vor Freigabe nicht überspringen. Den gemeinsamen Ressourcenbedarf mit dem Entwicklungsslot, Prüfzeiten, Warteschlangen, Fehler und Auswirkungen auf Live-Seiten vor dem Produktivbetrieb messen. Ein Ausbau erfordert den Nachweis und die Owner-Freigabe nach [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau).

**Rechenbeispiel für einen Tag.** 500 Websites mit je einer Einzelprüfung alle 30 Minuten ergeben 500 × 48 = 24.000 planmäßige Einzelprüfungen. Alle 5 Minuten wären es 144.000. Die Reduktion beträgt rund 83,3 % bei der Zahl dieser Prüfungen. Externe Prüforte, Wiederholungen und Ereignisse sind darin nicht enthalten. Daraus folgt keine gleich hohe Kostensenkung oder Kapazitätszusage.

Bei Lastspitzen greifen [P8.70](#p870--dynamisches-ressourcenmanagement) und [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites). Ausgebliebene planmäßige Prüfungen bleiben gemäß [P8.69](#p869--überwachung-der-überwachung) sichtbar.

---

## P8.59 · Fehlalarme und Ausfallbestätigung

**BESCHLOSSEN (Konzept)** · [DEC-P8-59-001](../decisions/REGISTER.md#dec-p8-59-001) · **PF-P8-59** · **GEPLANT**

Ein Fehler bei einer einzelnen Prüfung begründet zunächst einen **Verdacht**. Das Backend nutzt vorhandene Prüfungen nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) und protokolliert Zeitpunkt, Ziel und Befund im Master Admin. Der Ablauf gilt auch für Hinweise aus [P8.64](#p864--ereignisbasierte-fehlererkennung-zwischen-prüfungen). Die Zeiten sind konfigurierbare Startwerte.

| Zeitpunkt ab erstem Hinweis | Prüfung | Folge |
| --- | --- | --- |
| Sofort | Betroffene Website oder Funktion eingrenzen | Verdacht erfassen, noch keine Kundenmeldung |
| Nach 30 Sekunden | Lokal gezielt erneut prüfen | Ist der Fehler verschwunden und gibt es keine Gegenindizien, Verdacht beenden. Bei erneutem Fehler gezielt die betroffene Domain von außen gegenprüfen. |
| Bei eindeutigem Ergebnis | Aussagekräftige Befunde abgleichen | Ausfall bestätigen oder Verdacht aufheben. Fehlt die externe Einzelprüfung, gilt [P8.62](#p862--interne-ersatzprüfung-bei-fehlender-externer-gegenprüfung). |
| Nach 90 Sekunden bei weiterhin unklarem Ergebnis | Die strittige Funktion erneut prüfen | Widersprüche intern melden und weiter untersuchen. Der Zeitablauf allein bestätigt keinen Ausfall. |

Gemeinsame Ursachen bündeln, den Umfang je Projekt erhalten. Eine intakte Referenzwebsite beweist die Funktion einer einzelnen Domain nicht. Eine bestätigte Teilstörung bleibt nach [P8.57](#p857--betriebszustände-und-teilstörungen) gesondert sichtbar. Bei bestätigtem Ausfall den Owner sofort nach [P8.50](#p850--persönliche-alarmierung-des-owners) alarmieren, Kundenfristen nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) berechnen und den Prüftakt nach [P8.61](#p861--prüfintervalle-während-eines-bestätigten-ausfalls) anpassen. Ein eindeutiger Befund muss nicht bis zur 90-Sekunden-Marke warten.

Der externe Notfallweg aus [P8.49](#p849--unabhängige-außenüberwachung) bis [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall) darf bei Ausfall des VPS weder eine lokale Rückmeldung noch die Verfügbarkeit einer KI voraussetzen. Die verpflichtende Prüfung und Rückkehr nach einer fehlerhaften Veröffentlichung gemäß [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) bleiben unmittelbar wirksam.

---

## P8.60 · Wiederherstellung und automatische Entwarnung

**BESCHLOSSEN (Konzept)** · [DEC-P8-60-001](../decisions/REGISTER.md#dec-p8-60-001) · **PF-P8-60** · **GEPLANT**

Nach dem ersten erfolgreichen Befund wechselt der Vorfall auf **„Wiederherstellung läuft“**. Dieser Bearbeitungsstand ergänzt die Zustandsanzeige nach [P8.57](#p857--betriebszustände-und-teilstörungen). Er löst noch keine Entwarnung aus. Nach **60 Sekunden** folgt eine zweite gezielte Prüfung der zuvor gestörten Funktionen. Der Abstand ist im Master Admin einstellbar.

- **Beide Prüfungen erfolgreich.** Störung automatisch schließen. Ausstehende Statusmeldungen stoppen. Bereits informierte Kunden genau einmal entwarnen und den Owner nach [P8.50](#p850--persönliche-alarmierung-des-owners) informieren. Für die Einzelprüfung gilt wieder der reguläre Takt nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen).
- **Erneuter Fehler.** Dieselbe Störung mit den bisherigen Fristen, der Versandhistorie und einem gegebenenfalls bereits verbrauchten Reparaturversuch fortführen. Eine spätere erste erfolgreiche Prüfung braucht erneut die Gegenprüfung.
- **Fehlender oder widersprüchlicher Nachweis.** Den offenen Befund kennzeichnen. Eine unbelegte Wiederherstellung reicht weder zum Schließen noch für eine Entwarnung.

Beide Prüfergebnisse, Zeitpunkte, betroffene Funktionen und Meldungen im Master Admin nachvollziehbar halten. Versand bei Wechsel des zuständigen Systems nach [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall) abgleichen. Der Zeitpunkt der Entwarnung entscheidet für sich allein nicht über die gemessene Ausfallzeit nach [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit).

---

## P8.61 · Prüfintervalle während eines bestätigten Ausfalls

**BESCHLOSSEN (Konzept)** · [DEC-P8-61-001](../decisions/REGISTER.md#dec-p8-61-001) · **PF-P8-61** · **GEPLANT**

Während eines bestätigten Vorfalls steuert das Backend nur die erforderlichen Nachprüfungen. Der schnellere Rhythmus beginnt mit der **Bestätigung der Störung**. Ein nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) belegter früherer Ausfallbeginn beeinflusst die Kundenfristen. Der Prüftakt und die Erinnerungen an den Owner werden davon getrennt geführt.

| Phase | Konfigurierbarer Startwert |
| --- | --- |
| Erste 15 Minuten ab Bestätigung | Jede Minute die betroffenen Funktionen prüfen |
| Weiter anhaltender Ausfall | Alle 5 Minuten nachprüfen |
| Erster Erfolg | Gezielt nach 60 Sekunden gemäß [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) bestätigen |
| Bestätigte Wiederherstellung | Wieder alle 30 Minuten je Website gemäß [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) |

**Beispiel für einen durchgehenden Ausfall von einer Stunde ab Bestätigung.** In Minute 1 bis 15 fallen 15 Prüfungen an. In Minute 20, 25, 30, 35, 40, 45, 50, 55 und 60 folgen neun weitere. Das ergibt **24 planmäßige Nachprüfungen**. Die ursprüngliche Bestätigung und gesonderte Ereignisse zählen hier nicht mit.

Bei einem gemeinsamen Serverausfall die Ursache zentral prüfen. Betroffene Websites anschließend zeitlich verteilt kontrollieren und einzelne Reststörungen offenhalten. Gleichwertige Prüfungen zusammenfassen. Die drei zentralen externen Ziele behalten ihren eigenen Takt. Keine laufenden vollständigen Browsertests und keine weitere Warteschlange.

---

## P8.62 · Interne Ersatzprüfung bei fehlender externer Gegenprüfung

**BESCHLOSSEN (Konzept)** · [DEC-P8-62-001](../decisions/REGISTER.md#dec-p8-62-001) · **PF-P8-62** · **GEPLANT**

Ist der externe Anbieter unerreichbar oder unterstützt er keine gezielte Prüfung der einzelnen Domain, zeigt der Master Admin **„Externe Gegenprüfung nicht verfügbar“**. Solange das eigene System arbeitet, vergleicht es mehrere passende interne Befunde.

1. Lokale Erreichbarkeit erneut prüfen und den Webserver kontrollieren.
2. Domainauflösung und TLS-Zertifikat der betroffenen Domain prüfen.
3. Vorhandene technische Fehlerprotokolle auswerten und prüfen, ob weitere Kundenwebsites betroffen sind.

Bestätigen mehrere aussagekräftige Prüfungen den Ausfall eindeutig, beginnt der reguläre Störungsprozess nach [P8.59](#p859--fehlalarme-und-ausfallbestätigung). Bei Widersprüchen intern warnen und gezielt nachprüfen. Die fehlende externe Prüfung allein belegt weder einen Ausfall noch externe Erreichbarkeit. Die Herkunft der Befunde bleibt sichtbar.

Zum Start ist dafür kein zweiter Monitoring-Anbieter und kein zusätzlicher Server vorgesehen. Die Ersatzprüfung hilft bei einem Ausfall der externen Einzelprüfung. Beim vollständigen Ausfall des eigenen VPS bleibt MAGICKS auf den unabhängigen Alarmweg nach [P8.49](#p849--unabhängige-außenüberwachung) angewiesen. Gleichzeitige Ausfälle beider Wege bleiben ein offenes Betriebsrisiko.

---

## P8.63 · Wiederkehrende Kurzstörungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-63-001](../decisions/REGISTER.md#dec-p8-63-001) · **PF-P8-63** · **GEPLANT**

Ab **drei bestätigten Ausfällen innerhalb von 60 Minuten** gilt die betroffene Website als wiederholt gestört. Anzahl und Zeitraum sind im Master Admin einstellbar. Zusammengehörige Vorfälle verknüpfen, mit einer zusätzlichen internen Instabilitätswarnung kennzeichnen und wiederholte identische Warnungen vermeiden.

Mehrere fehlgeschlagene Messungen während eines durchgehenden Vorfalls zählen nur einmal. Die Einzelzeiten bleiben für [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit) erhalten. Erreichbare Zwischenzeiten werden nicht als Ausfall gerechnet. Eine aktuelle Erreichbarkeit kann mit auffälliger Stabilität einhergehen. Unbestätigte Hinweise und Messlücken gelten nicht als weitere bestätigte Ausfälle.

**Beispiel.** Fünf getrennte, bestätigte Ausfälle in einer Stunde dauern zusammen acht Minuten. Nach der letzten bestätigten Erholung ist die Website erreichbar. Die Historie zeigt fünf Vorfälle, acht Minuten Ausfall und die Instabilitätswarnung. Die Bündelung erzeugt keine zusätzliche Kundenmail und verkürzt die Meldefristen aus [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) nicht.

---

## P8.64 · Ereignisbasierte Fehlererkennung zwischen Prüfungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-64-001](../decisions/REGISTER.md#dec-p8-64-001) · **PF-P8-64** · **GEPLANT**

Zwischen den leichten Einzelprüfungen können bereits vorhandene Betriebssignale eine gezielte Prüfung nach [P8.59](#p859--fehlalarme-und-ausfallbestätigung) auslösen. Dazu gehören HTTP-Fehler 500, 502 und 503, auffällige Antwortzeiten, fehlgeschlagene Formularzustellungen, Zertifikatsfehler und Kundenbeschwerden. Schwellen je Signal im Master Admin konfigurierbar vorsehen.

Eine fehlgeschlagene Formularzustellung führt beispielsweise zur Prüfung des betroffenen Formularwegs. Der Zustand der übrigen Website ist getrennt zu bewerten. Die Diagnose darf keine echte Nachricht erneut versenden. Technische Signale ohne Formularinhalte oder personenbezogene Besucherdaten nutzen.

Keine gesonderte Überwachungsprüfung pro Seitenaufruf. Für die Erkennung sind weder KI noch zusätzliche Server erforderlich. Ohne Besucher oder bei vollständiger Unerreichbarkeit können Signale fehlen. Der reguläre Prüftakt nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) bleibt erforderlich, kurze Ausfälle können weiterhin unentdeckt bleiben.

---

## P8.65 · Speicherdauer der Monitoring-Daten

**BESCHLOSSEN (Konzept)** · [DEC-P8-65-001](../decisions/REGISTER.md#dec-p8-65-001) · **PF-P8-65** · **GEPLANT**

Messwerte automatisch zusammenfassen und nach den im Master Admin konfigurierbaren **Planwerten** bereinigen. Speicherverbrauch und genutzte Auflösungen dort anzeigen. Die Aufbewahrung richtet sich nach dem Datentyp.

| Datenart | Dauer |
| --- | --- |
| Einzelne technische Messwerte | 7 Tage |
| Stündliche Zusammenfassungen | 30 Tage |
| Tägliche Zusammenfassungen | 365 Tage |
| Monatliche Zusammenfassungen | 3 Jahre |
| Störungshistorie und Ausfallzeiten | 3 Jahre |
| Technische Fehlerprotokolle des Monitorings | 14 Tage |

Vor der Bereinigung sicherstellen, dass benötigte Zusammenfassungen und Messlücken erhalten bleiben. Eine fehlende Messung bleibt auch im Tages- und Monatswert unbekannt. Die Auswertung nach [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit) muss Umfang und Aussagekraft der verfügbaren Daten erkennen lassen. Die längere Störungshistorie rechtfertigt keine ebenso lange Speicherung einzelner Messwerte.

Die 14 Tage betreffen ausschließlich technische Fehlerprotokolle des Monitorings. Für allgemeine technische Fehlerprotokolle bleiben 30 Tage und für Sicherheitsprotokolle 90 Tage nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) vorgesehen. Die Einstufung gemischter Protokolle, Löschpflichten und begründete Ausnahmen sind in P12 zu klären. Die Fristen des Testlabors und die Besucherstatistik bleiben eigenständig.

---

## P8.66 · Kontrollierte Selbstheilung

**BESCHLOSSEN (Konzept)** · [DEC-P8-66-001](../decisions/REGISTER.md#dec-p8-66-001) · **PF-P8-66** · **GEPLANT**

Zum Start darf das Backend nach festen Regeln **höchstens einen automatischen Reparaturversuch je Störung** veranlassen. Jede Maßnahme muss vorab freigegeben, einzeln konfigurierbar und deaktivierbar sein. Ohne passende Freigabe erfolgt keine automatische Reparatur. Die sofortige Alarmierung bei bestätigtem Ausfall läuft unabhängig davon.

| Zulässige Maßnahme im freigegebenen Umfang | Grenze |
| --- | --- |
| Einen freigegebenen Dienst neu starten | Kein Neustart des gesamten VPS |
| Eine ungefährliche Hintergrundaufgabe wiederholen | Nur bei geklärtem Ausgang und sicherer Wiederholbarkeit nach [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) und [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme). Keine Doppelaktionen, Doppelbelastungen oder Umgehung einer Sperre. |
| Fehlerhafte Veröffentlichung zurückrollen | Nur nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) auf die letzte funktionierende Version. Fehlt diese, den Vorgang stoppen. Keine neue Mietperiode. |

Ein bereits automatisch ausgeführtes Rollback nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) zählt bei derselben Störung als Versuch. Die Pflicht zur unmittelbaren Live-Prüfung bleibt bestehen. Den Versuch über parallele Signale, beteiligte Websites und spätere Assistentenaufrufe hinweg derselben Störung zuordnen. Weitere Messungen sind keine weiteren Reparaturversuche. Bei unklarem Ausführungsstand zuerst klären, niemals blind wiederholen.

Ergebnis umgehend prüfen. Für die Entwarnung gilt [P8.60](#p860--wiederherstellung-und-automatische-entwarnung). Bei Fehlschlag **sofort eskalieren**, auch wenn der nächste reguläre Erinnerungszeitpunkt später liegt. Keine zweite automatische Maßnahme. Anlass, Freigabegrundlage, Ausführung, Prüfergebnis und Eskalation im Master Admin nachvollziehbar protokollieren.

Ausgeschlossen sind automatischer VPS-Neustart, Datenbankwiederherstellung, DNS-Änderungen, zusätzliche Infrastrukturbuchungen und KI-Codeänderungen im Rahmen der Selbstheilung. Der Wiederanlauf nach [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf) bleibt getrennt. Weder diese Regeln noch der spätere Assistent verändern die unabhängige Freigabeprüfung. Die eng begrenzte Rückkehr innerhalb einer autorisierten Umstellung nach [P8.116](#p8116--sichere-rückkehr-bei-einer-dns-umstellung) gehört zum Umstellungsauftrag.

Vor einem automatischen Dienstneustart auch das störungsübergreifende Zeitfenster nach [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen) prüfen.

---

## P8.67 · Intelligente Alarmierung und zukünftiger KI-Betriebsassistent

**BESCHLOSSEN (Konzept)** · [DEC-P8-67-001](../decisions/REGISTER.md#dec-p8-67-001) · **PF-P8-67** · **GEPLANT**

**Zum Start.** Für persönliche Alarme sind **E-Mail und SMS** vorgesehen. Diese Entscheidung ersetzt die frühere Kanalwahl in [DEC-P8-50-001](../decisions/REGISTER.md#dec-p8-50-001). Telegram bleibt zurückgestellt. Den SMS-Anbieter, seine Kosten und die unabhängige Zustellung vor Einführung prüfen. Die Stufen stehen in [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner), die Anbieterprüfung in [P8.119](#p8119--externe-alarmierung-und-sms-guthaben) und die Erinnerungen in [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme).

Bei bestätigtem Ausfall den Owner sofort nach [P8.50](#p850--persönliche-alarmierung-des-owners) alarmieren. Eine ausstehende Bestätigung durch den Owner betrifft seine Erinnerungen. Sie verschiebt weder die Kundenmeldungen nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) noch die Eskalation bei fehlgeschlagener Reparatur nach [P8.66](#p866--kontrollierte-selbstheilung). Der unabhängige direkte Notfallalarm muss auch funktionieren, wenn KI, AI Gateway, Master Admin oder der gesamte MAGICKS-VPS ausfallen. Ein Chatbot darf keine Voraussetzung für diesen Weg sein.

**Späterer eigener Planungsworkstream.** Der im [Masterplan](../MASTERPLAN.md#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) vorgesehene persönliche KI-Betriebsassistent ist ein interner Chatbot für den Owner, getrennt von MIA und dem Kundenkontakt. Er soll Störungen analysieren, Ursachen eingrenzen, Serverlast und Kostenentwicklung auswerten, Empfehlungen geben und auf Anweisungen reagieren. Innerhalb freigegebener Grenzen kann er später Entscheidungen treffen, Reparaturen veranlassen und Kundeninformationen über die bestehenden Versandwege koordinieren. Die Entwicklung des Assistenten ist für später vorgesehen.

**Drei Modi je Aktion im Master Admin.** Die Modi nutzen die bestehenden Grenzen aus [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance) und [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix). Das Backend prüft die jeweilige Aktion und ihren zulässigen Umfang. Der Owner kann Befugnisse im Master Admin einschränken und innerhalb der im Code freigegebenen Grenzen reaktivieren. Darüber hinausgehende Rechte lassen sich dort nicht vergeben.

| Modus | Geplantes Verhalten | Bestehende Grenze |
| --- | --- | --- |
| Beraten | Freigegebene Informationen analysieren und Empfehlungen geben | A0 lesen, A1 empfehlen. Keine Ausführung. |
| Unterstützen | Maßnahme vorbereiten und erst nach passender menschlicher Bestätigung ausführen lassen | A2 erlaubt Vorbereitung. Zur Ausführung müssen die Aktionsrechte vorliegen. Eine Pflicht nach A4 erfordert ausdrücklich menschliche Freigabe. |
| Autonom | Vorab freigegebene Maßnahmen innerhalb der geltenden Vorgaben selbstständig ausführen | Nur im Rahmen von A3. Kein autonomer Weg für A4. |

**Architektur jetzt berücksichtigen.** Verwaltungsfunktionen über kontrollierte interne Schnittstellen zugänglich planen. Rechte und Freigabegrenzen zentral im Backend durchsetzen. Sämtliche Entscheidungen und Aktionen einschließlich abgelehnter Versuche, Bestätigungen und Ergebnisse nachvollziehbar protokollieren. Für KI-Aufrufe das interne AI Gateway nach [P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway) mit OpenRouter gemäß [P7A.9.19](P7A-Evaluierung.md#p7a919--ki-aufrufe-und-kontrollierte-ersatzwege) vorsehen. Mandantengrenzen, Budgets, Freigaben und der KI-Not-Aus nach [P6.15](P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf) bleiben wirksam. Kein zusätzlicher Reparaturversuch und kein eigener Kundenversand durch den Assistenten.

**Beispiel für die Grenze.** Nach einem freigegebenen Dienstneustart sind mehrere Websites wieder erreichbar. Der Assistent darf nach bestätigter Entwarnung den Verlauf erklären und Speichermangel als begründete Vermutung kennzeichnen. Er darf daraus keine Befugnis ableiten, die parallele Erstellung zu drosseln oder denselben Dienst erneut automatisch zu starten. Die spätere Auswertung von Ist-Zuständen und Kosten durch den Grok-Bot beschreibt [P8.114](#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit).

---

## P8.68 · Schutz vor wiederholten automatischen Reparaturen

**BESCHLOSSEN (Konzept)** · [DEC-P8-68-001](../decisions/REGISTER.md#dec-p8-68-001) · **PF-P8-68** · **GEPLANT**

Je Dienst ist im gleitenden Zeitfenster von zunächst **60 Minuten** höchstens ein automatischer Neustart zulässig. Zusätzlich gilt für jede Störung insgesamt höchstens ein automatischer Reparaturversuch.

Das Backend prüft vor der Ausführung beide Grenzen aus diesem Abschnitt und [P8.66](#p866--kontrollierte-selbstheilung) gemeinsam, auch bei parallelen Meldungen und nach Wiederanlauf. Das Zeitfenster beginnt mit dem automatischen Neustart. Es ist im Master Admin konfigurierbar. Fällt derselbe Dienst innerhalb des Fensters erneut aus, sofort an den Owner eskalieren. Den Neustart sperren. Ein anderer, unabhängig betroffener Dienst behält sein eigenes Fenster.

Die Entwarnung nach [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) hebt die Dienstsperre nicht auf. Umgekehrt entsteht mit Ablauf der 60 Minuten kein neuer Versuch für eine laufende Störung. Auch ein automatisches Rollback nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) oder eine sichere Aufgabenwiederholung verbraucht den Versuch. Bei unklarem Ausgang zuerst abgleichen. Eine manuelle Maßnahme erfordert die passenden Rechte und Freigaben und setzt die Zählung nicht zurück. Weder der Assistent aus [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) noch ein Wechsel des Auslösers darf die Grenzen umgehen. Ein automatischer Neustart des gesamten VPS bleibt ausgeschlossen.

---

## P8.69 · Überwachung der Überwachung

**BESCHLOSSEN (Konzept)** · [DEC-P8-69-001](../decisions/REGISTER.md#dec-p8-69-001) · **PF-P8-69** · **GEPLANT**

Die interne Überwachung sendet einem unabhängigen externen Dienst zunächst alle **60 Sekunden** ein Lebenszeichen. Nach **drei ausgebliebenen Lebenszeichen in Folge** soll der Dienst den Owner direkt alarmieren.

Ein eigener Abgleich im Backend prüft, ob die geplanten Website-Prüfungen nach [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) tatsächlich ausgeführt wurden. Für jede fällige Prüfung den erwarteten mit dem tatsächlichen Lauf vergleichen. Rückstände im Master Admin anzeigen, auch wenn weiterhin Lebenszeichen ankommen. Bei einer Störung nur die freigegebenen Maßnahmen aus [P8.66](#p866--kontrollierte-selbstheilung) und [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen) zulassen. Fehlende Messwerte sind grau beziehungsweise unbekannt nach [P8.57](#p857--betriebszustände-und-teilstörungen). Für die Bestätigung eines Website-Ausfalls gilt [P8.59](#p859--fehlalarme-und-ausfallbestätigung).

Im Master Admin Takt, Fehlerschwelle und Prüfregeln konfigurieren. Der unabhängige Alarmweg nach [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners) und [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) muss auch ohne VPS, KI und Master Admin funktionieren. Die Kanalregeln für E-Mail und SMS gelten weiter. Bevorzugt den ohnehin geplanten externen Dienst nutzen. Unterstützung, Grenzen und Kosten bei HetrixTools oder alternativ UptimeRobot vor Produktion prüfen. Kein eigener weiterer Server und keine zusätzliche KI.

---

## P8.70 · Dynamisches Ressourcenmanagement

**BESCHLOSSEN (Konzept)** · [DEC-P8-70-001](../decisions/REGISTER.md#dec-p8-70-001) · **PF-P8-70** · **GEPLANT**

Das Backend bewertet CPU-Auslastung, freien Arbeitsspeicher und tatsächliche Antwortzeiten gemeinsam. Live-Websites haben Vorrang. Sicherheit und Überwachung bleiben aktiv.

| Lastzustand | Reaktion auf dem gemeinsamen VPS |
| --- | --- |
| Normal | Aufträge im genehmigten Umfang regulär abarbeiten. |
| Erhöht | Weniger dringende Hintergrundarbeiten verschieben. |
| Hoch | Neue Website-Erstellungen in der vorhandenen Warteschlange belassen. |
| Kritisch | Ressourcenintensive Arbeit an sicheren Punkten pausieren und den Owner alarmieren. |

Sobald sich die Messwerte stabilisieren, Arbeit schrittweise wieder aufnehmen und dabei die Wirkung auf die Live-Websites beobachten. Keine doppelte Verarbeitung. Die Startwerte aus [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten) und [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) gelten weiter. Ein Entwicklungsauftrag und höchstens eine intensive Hintergrundprüfung dürfen nur bei ausreichenden gemeinsamen Ressourcen gleichzeitig laufen. Die unabhängige QA bleibt Pflicht.

Die Schwellen im Master Admin konfigurierbar machen und anhand von Lasttests bestimmen. Die Steuerung läuft regelbasiert über [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf). Ein zusätzlicher KI-Dienst ist dafür entbehrlich. Über Erweiterungen entscheidet der Owner nach [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau).

---

## P8.71 · Schutz vor Überlastung durch einzelne Kundenwebsites

**BESCHLOSSEN (Konzept)** · [DEC-P8-71-001](../decisions/REGISTER.md#dec-p8-71-001) · **PF-P8-71** · **GEPLANT**

Einzelne Websites dürfen freie Kapazität gemeinsam nutzen. Gefährdet eine Lastspitze andere Projekte, begrenzt das System gezielt die aufwendigsten Anfragen der verursachenden Website.

Nutzung und Antwortzeiten je Website beobachten. Wiederholte Abrufe statischer Inhalte über [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit) abfangen. Bei tatsächlicher Überlastung die betroffenen Anfragen gezielt drosseln. Die übrigen Projekte sollen erreichbar bleiben. Nach Normalisierung die zeitweilige Beschränkung automatisch aufheben. Die gemeinsame Laststeuerung aus [P8.70](#p870--dynamisches-ressourcenmanagement) gilt parallel.

Im Master Admin Verbrauch, Ursache, Eingriff und Dauer je Website zeigen. Grenzen zentral und je Website konfigurieren. Eine Verkehrsspitze erzeugt keine automatische Zusatzrechnung. Die Medienauslieferung aus [P8.76](#p876--auslieferung-von-bildern-und-medien) entlastet den VPS. Cloudflare for SaaS für Kundendomains bleibt eine spätere Option.

---

## P8.72 · Versionsbasiertes Caching und Ladegeschwindigkeit

**BESCHLOSSEN (Konzept)** · [DEC-P8-72-001](../decisions/REGISTER.md#dec-p8-72-001) · **PF-P8-72** · **GEPLANT**

Bilder, Schriften und technische Dateien erhalten versionsabhängige Adressen und dürfen lange zwischengespeichert werden. HTML wird beim erneuten Abruf auf Aktualität geprüft.

Bei einer Änderung erhält nur die geänderte Datei eine neue Versionskennung. Unveränderte Dateien bleiben wiederverwendbar. Bei Veröffentlichung, Wechsel oder Rückkehr nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) die passende HTML-Fassung mit den zugehörigen Dateiversionen ausliefern und betroffene Cache-Einträge gezielt entfernen. Eine frühere Fassung muss die aktuellen Sperren aus [P8.79](#p879--ereignisbasierte-synchronisierung) erfüllen.

Nur öffentliche, freigegebene Inhalte dürfen in öffentliche Caches gelangen. Geschützte Vorschauen, private Dateien, Anmeldedaten und Geheimnisse bleiben ausgeschlossen. Für öffentliche Medien gilt [P8.76](#p876--auslieferung-von-bildern-und-medien). Im Master Admin eine gezielte manuelle Leerung vorsehen. Eine Löschung im kontrollierten Cache kann die Entfernung bereits heruntergeladener Kopien bei Dritten nicht garantieren.

---

## P8.73 · Automatische Bildoptimierung

**BESCHLOSSEN (Konzept)** · [DEC-P8-73-001](../decisions/REGISTER.md#dec-p8-73-001) · **PF-P8-73** · **GEPLANT**

Das geschützte Original bleibt erhalten. Vor Veröffentlichung erzeugt MAGICKS automatisch nur die benötigten Bildgrößen und geeignete moderne Formate wie WebP oder AVIF.

Die Ausgabe auf Smartphone, Tablet und Desktop ausrichten. Bildqualität und Dateigröße abwägen, sichtbare Verluste minimieren und passende bereits erzeugte Varianten wiederverwenden. Sichtbare Hauptmotive rechtzeitig laden. Bilder außerhalb des sichtbaren Bereichs erst bei Bedarf nachladen.

Die Aufbereitung folgt [P7A.9.7](P7A-Evaluierung.md#p7a97--bildproduktion-und-aufbereitung) und benötigt keine kostenpflichtige KI. Sharp bleibt ein Prüfkandidat. Im Master Admin belegten Speicher und Einsparung gegenüber dem Original getrennt ausweisen. Die Ausgabegröße allein ergibt keine Aussage über den Gesamtverbrauch einschließlich Original und Varianten. Für die spätere Bereinigung gilt [P8.74](#p874--automatische-speicherbereinigung).

---

## P8.74 · Automatische Speicherbereinigung

**BESCHLOSSEN (Konzept)** · [DEC-P8-74-001](../decisions/REGISTER.md#dec-p8-74-001) · **PF-P8-74** · **GEPLANT**

Nur ungenutzte Bildvarianten ohne geschützte Verwendung kommen für die automatische Bereinigung infrage. Die im Master Admin konfigurierbare Sicherheitsfrist startet mit Wegfall der letzten solchen Verwendung und beträgt zunächst **30 Tage**.

Das System prüft über [P8.82](#p882--intelligente-verwendungsverwaltung) alle aktiven Fassungen, gespeicherten Entwürfe und wiederherstellbaren Versionen. Bei [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) gelten im aktiven Abo ONE 7, BUSINESS 30 und PRO 90 Tage. Auch ein geschützter Projektstand oder eine Löschsperre muss berücksichtigt werden. Bewusst in der Kundenmediathek aufbewahrte Originale bleiben auch ohne aktuelle Einbindung erhalten.

Unmittelbar vor dem Löschen erneut prüfen. Eine erneute Verwendung beendet die laufende Frist. Erst nach erneutem Wegfall aller geschützten Bezüge beginnt eine neue Frist. Die Regel gilt lokal und im Objektspeicher aus [P8.75](#p875--austauschbare-speicheranbindung). Im Master Admin Verwendungen, Belegung und freigegebenen Speicher zeigen.

Der öffentliche Entzug nach [P8.79](#p879--ereignisbasierte-synchronisierung) wirkt unabhängig von der physischen Aufbewahrung. Die 90 Tage für den Projektstand nach Vertragsende, die Sicherungsfristen nach [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle), Besucheranhänge nach [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads) und unterbrochene Übertragungen nach [P8.81](#p881--intelligente-wiederaufnahme-von-uploads) haben eigene Regeln. Vorgeschriebene Löschung, Datenschutz und Aufbewahrungssperren sind gesondert nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und in P12 zu behandeln.

Für ausdrücklich gelöschte Originale gilt der Papierkorb nach [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien). Die Zählung beim Kunden richtet sich nach [P8.85](#p885--berechnung-des-kundenspeichers) und [P8.92](#p892--zählung-des-bilderkontingents). Die Aufbewahrung eines geschützten historischen Standes bleibt davon unabhängig.

---

## P8.75 · Austauschbare Speicheranbindung

**BESCHLOSSEN (Konzept)** · [DEC-P8-75-001](../decisions/REGISTER.md#dec-p8-75-001) · **PF-P8-75** · **GEPLANT**

MAGICKS nutzt eine gemeinsame, austauschbare Speicheranbindung. Entwicklung und interne Tests beginnen lokal auf **einem eigenen Hostinger-VPS**. **Zum Produktionsstart ist externer S3-kompatibler Objektspeicher für die Betriebsmedien erforderlich.**

**Kursänderung gegenüber der früheren Ausbaufolge.** Die bisherige Einordnung des Objektspeichers als spätere Option in [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.26](#p826--getrennter-backup-speicher-und-restic) und [P8.29](#p829--datenverlust-und-sicherungsziele) ist damit **ERSETZT**. Der Owner beschafft den Betriebsspeicher zum Übergang in die Produktion. Die unabhängige verschlüsselte externe Sicherung mit dem geplanten Restic-Verfahren nach [P8.26](#p826--getrennter-backup-speicher-und-restic) bleibt separat erforderlich. Ein zweiter VPS ist dafür nicht eingeplant.

Projekt und Dateikennung bleiben unabhängig vom Anbieter. Die vorgesehenen Bestände automatisiert übertragen und vor Umschaltung Vollständigkeit, Prüfsummen, Rechte und Zuordnung prüfen. Fehlende oder beschädigte Dateien nacharbeiten. Die bisherige Quelle bis zum erfolgreichen Abgleich schützen. Testdaten erhalten dadurch keine Produktionsfreigabe. Die Anwendungen verwenden dieselben internen Funktionen für Speicherung, Abruf und Bereinigung nach [P8.74](#p874--automatische-speicherbereinigung).

Lokale Verarbeitung, begrenzte Zwischenspeicherung und Notbetrieb nach [P8.78](#p878--intelligenter-medien-notbetrieb) und [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) bleiben möglich. Der Master Admin zeigt Belegung und Kosten je Projekt sowie insgesamt. Eignung, Kosten und erfolgreiche Migration vor Betrieb prüfen. Keine automatische Erweiterung oder Buchung.

---

## P8.76 · Auslieferung von Bildern und Medien

**BESCHLOSSEN (Konzept)** · [DEC-P8-76-001](../decisions/REGISTER.md#dec-p8-76-001) · **PF-P8-76** · **GEPLANT**

Zum Produktionsstart ist **Cloudflare R2** als Objektspeicher bevorzugt. Für freigegebene öffentliche Medien ist **Cloudflare CDN Free** unter der eigenen Adresse **media.magicks.de** vorgesehen.

Bilder und andere freigegebene Dateien möglichst direkt aus dem Objektspeicher über das CDN ausliefern. So muss der VPS nicht jeden Abruf verarbeiten. Stabile eigene Domain, versionierte Adressen nach [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), optimierte Bilder nach [P8.73](#p873--automatische-bildoptimierung) und zentral gesteuerte Cache-Regeln vorsehen. Der austauschbare Zugang aus [P8.75](#p875--austauschbare-speicheranbindung) bleibt bestehen. Für private Medien gilt [P8.77](#p877--mandantentrennung-im-objektspeicher).

Die Planung umfasst die öffentliche Medienauslieferung. Cloudflare for SaaS für sämtliche Kundendomains und ein Wechsel des Website-Hostings bleiben spätere Optionen. Den bestehenden Agenturauftritt, DNS und Mailbetrieb von magicks.de schützen. Keine Änderung durch diese Dokumentation.

Vor Freigabe den gewählten Tarif, Nutzungsbedingungen, Datenregion und EU-Anforderungen, HTTPS, DNS-Zuständigkeit, Kosten für Speicherung, Anfragen und Übertragung sowie die Messbarkeit pro Website prüfen. Verbrauch und Kosten im Master Admin nachvollziehbar darstellen. „Free“ bezeichnet den geplanten CDN-Tarif. Eine kostenlose Gesamtlösung oder garantierte Eignung ist damit nicht zugesagt.

---

## P8.77 · Mandantentrennung im Objektspeicher

**BESCHLOSSEN (Konzept)** · [DEC-P8-77-001](../decisions/REGISTER.md#dec-p8-77-001) · **PF-P8-77** · **GEPLANT**

Freigegebene Ausgaben liegen im gemeinsamen öffentlichen Bereich mit eindeutiger Projekt- und Versionszuordnung. Jedes Projekt hat einen getrennten privaten Bereich für Originale, Logoquellen und Entwürfe.

Die öffentliche Fassung eines Logos wird gesondert freigegeben. Ihre Quelle bleibt privat. Auch ein bekannter Dateiname oder eine fremde Projektkennung darf keinen Zugriff auf geschützte Inhalte ermöglichen. Für die privaten Bereiche gibt es keinen öffentlichen CDN-Zugriff. Das Backend prüft Mandant, Projekt, Rolle und erlaubte Aktion bei jedem geschützten Zugriff gemäß [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) und [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten).

Bereiche, Zuordnungen und Bereinigung automatisch mit dem Projekt verwalten. Nutzung und Kosten pro Projekt erfassen. Bei Löschung und Wiederherstellung fremde Projekte unangetastet lassen. Konkrete Umsetzung der Trennung, Anzahl der Speicherbereiche, Anbietergrenzen und Verwaltungsaufwand vor Freigabe prüfen.

---

## P8.78 · Intelligenter Medien-Notbetrieb

**BESCHLOSSEN (Konzept)** · [DEC-P8-78-001](../decisions/REGISTER.md#dec-p8-78-001) · **PF-P8-78** · **GEPLANT**

Bei Ausfall des CDN oder des Objektspeichers soll MAGICKS automatisch auf begrenzte lokale Notfallkopien wichtiger freigegebener Medien zurückgreifen.

Für Logos, zentrale Titelbilder und wesentliche Gestaltungselemente die passenden Ausgaben der freigegebenen Fassung auf dem VPS bereithalten. Fehlt eine passende Datei, einen geeigneten Platzhalter anzeigen. Private Originale und ausstehende Uploads aus [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) sind für diesen Weg ausgeschlossen. Qualität und Stand der Kopien richten sich nach [P8.79](#p879--ereignisbasierte-synchronisierung).

Störungen der Medienauslieferung automatisch erkennen. Den Ersatzweg so planen, dass er bei erreichbarer Website ohne den ausgefallenen Medienhost, dessen DNS-Auflösung oder eine dort ausgeführte Weiterleitung funktioniert. Die tatsächliche Unabhängigkeit vor Produktion nachweisen. Nach bestätigter Erholung automatisch auf die reguläre Auslieferung zurückkehren.

Im Master Admin das Speicherbudget konfigurieren und die Belegung sowie den Betriebszustand anzeigen. [P8.70](#p870--dynamisches-ressourcenmanagement) und [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) schützen den VPS auch bei zusätzlicher Last. Kein weiterer Anbieter für diesen Zweck. Der Ersatzweg setzt einen erreichbaren VPS voraus und übernimmt keine Sicherungsfunktion nach [P8.26](#p826--getrennter-backup-speicher-und-restic).

---

## P8.79 · Ereignisbasierte Synchronisierung

**BESCHLOSSEN (Konzept)** · [DEC-P8-79-001](../decisions/REGISTER.md#dec-p8-79-001) · **PF-P8-79** · **GEPLANT**

Änderungen lösen die Synchronisierung der Medien aus. Nur neue oder geänderte Dateien übertragen. Vor Veröffentlichung müssen die benötigten Notfallkopien der neuen Fassung vorbereitet und per Prüfsumme kontrolliert sein.

1. Geänderte Fassungen getrennt vorbereiten. Unveränderte gültige Dateien weiterverwenden. Vor dem Umschalten die Dateizuordnung und Prüfsummen für die neue Fassung abgleichen.
2. Bis zur Freigabe bleiben die bisherige Website und ihre gültigen Notfallkopien zusammen aktiv. Ein unvollständiger Abgleich verhindert die Umschaltung. Die Freigabe nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) und die unabhängige Wiederherstellbarkeit nach [P8.29](#p829--datenverlust-und-sicherungsziele) bleiben erforderlich.
3. Entfällt die öffentliche Freigabe, den Zugriff auf die betroffene Ausgabe am Ursprung, im CDN und auf dem Ersatzweg entziehen. Alte Cache-Einträge gezielt entfernen. Weiterhin gültige Verwendungen nach [P8.82](#p882--intelligente-verwendungsverwaltung) schützen. Bei Sperre oder Löschung darf auch ein Rollback oder ein verspäteter Auftrag das Medium nicht wieder öffentlich machen. Bei Bedarf die betroffene Wiederveröffentlichung anhalten.

Ein automatischer Abgleich prüft zusätzlich zunächst **täglich** auf fehlende, abweichende oder unzulässige Kopien. Intervall und Fehler im Master Admin sichtbar machen, das Intervall dort konfigurierbar halten. Für die Steuerung [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) nutzen. Kein zusätzlicher Server und keine zusätzliche KI. Öffentliche Sperren greifen unabhängig von den Aufbewahrungsregeln nach [P8.74](#p874--automatische-speicherbereinigung).

---

## P8.80 · Kontrollierte Zwischenspeicherung bei Ausfall des Objektspeichers

**BESCHLOSSEN (Konzept)** · [DEC-P8-80-001](../decisions/REGISTER.md#dec-p8-80-001) · **PF-P8-80** · **GEPLANT**

Bei Ausfall des Objektspeichers darf das Kundenportal vollständig empfangene Dateien vorübergehend verschlüsselt auf dem VPS halten. Es zeigt **„Dateien empfangen – endgültige Speicherung ausstehend“**.

Vor und während der Annahme die verfügbare Kapazität einschließlich Systemreserven prüfen. Der Master Admin kann Grenzen je Kunde und insgesamt einstellen und sieht Rückstände und Fehler. Bei ausgeschöpfter Grenze weitere betroffene Uploads stoppen, bei kritischer Gesamtbelegung alle neuen Uploads stoppen. Bereits empfangene Daten schützen. Solange nur die lokale Kopie vorliegt, kann ein Verlust des VPS auch diese Daten treffen.

Nach Rückkehr des Objektspeichers offene Dateien automatisch übertragen. Bei unklarem Ausgang vorher den Zielstand abgleichen. Duplikate im jeweiligen Projekt vermeiden. Für die endgültige Bestätigung müssen **beide** Voraussetzungen erfüllt sein.

1. Die Datei liegt vollständig und mit geprüfter Integrität und Projektzuordnung im vorgesehenen Objektspeicher.
2. Die Datei und die für die Wiederherstellung benötigten Metadaten sind zusätzlich unabhängig extern gesichert. Integrität, Vollständigkeit und Zuordnung sind nach [P8.26](#p826--getrennter-backup-speicher-und-restic) und [P8.29](#p829--datenverlust-und-sicherungsziele) geprüft.

Erst danach den Abschluss bestätigen und die temporäre Kopie löschen. Solange ein Nachweis fehlt, die Datei als ausstehend führen und die Veröffentlichung damit zurückstellen. Bei Ausfall des Sicherungsziels bleiben [P8.30](#p830--ausfall-des-externen-sicherungsziels) bis [P8.33](#p833--rückkehr-in-den-normalbetrieb) wirksam, auch wenn der Objektspeicher erreichbar ist. Die Bereinigung unvollständiger Übertragungen aus [P8.81](#p881--intelligente-wiederaufnahme-von-uploads) darf vollständig empfangene, wartende Dateien nicht erfassen.

---

## P8.81 · Intelligente Wiederaufnahme von Uploads

**BESCHLOSSEN (Konzept)** · [DEC-P8-81-001](../decisions/REGISTER.md#dec-p8-81-001) · **PF-P8-81** · **GEPLANT**

Bei unterbrochenen Uploads im Kundenportal bleiben erfolgreich übertragene Dateien erhalten. Sobald die Verbindung zurückkehrt, setzt MAGICKS die Übertragung nach Möglichkeit automatisch an der fehlenden Stelle fort.

Große Dateien in Teilen übertragen. Bereits empfangene Teile und Dateien anhand von Kennungen und Prüfsummen abgleichen. Nur fehlende oder fehlgeschlagene Teile erneut übertragen. Wiederverwendung und Duplikatprüfung sind auf das berechtigte Projekt begrenzt. Bei erforderlicher erneuter Dateiauswahl den Kunden gezielt zur betroffenen Datei führen. Fortschritt je Datei und für den gesamten Auftrag zeigen. Den Stand der endgültigen Sicherung nach [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) getrennt ausweisen.

Bei 38 erfolgreich übertragenen von 50 Dateien bleiben 12 zu vervollständigen. Die ersten 38 müssen nicht erneut hochgeladen werden. Unvollständige Übertragungen nach zunächst **24 Stunden Inaktivität** automatisch bereinigen. Den Wert im Master Admin konfigurierbar machen und unmittelbar vor Bereinigung den aktuellen Zustand prüfen. Vollständig empfangene Dateien mit ausstehender Speicherung oder Sicherung bleiben geschützt. Für ungesendete Besucherformulare gilt weiterhin [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads) mit zunächst 60 Minuten Inaktivität.

Zum Umgang mit offenen Reservierungen gilt [P8.93](#p893--speicherreservierung-bei-parallelen-uploads). Bei der Auswahl mehrerer Dateien die Duplikatprüfung aus [P8.95](#p895--erkennung-doppelter-dateien) und die Kundenentscheidung aus [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz) berücksichtigen.

---

## P8.82 · Intelligente Verwendungsverwaltung

**BESCHLOSSEN (Konzept)** · [DEC-P8-82-001](../decisions/REGISTER.md#dec-p8-82-001) · **PF-P8-82** · **GEPLANT**

Jede Datei erhält eine eindeutige Kennung. MAGICKS führt ihre Verwendungen je Projekt, Seite, Entwurf und Version. Vor Löschen oder Ersetzen sieht der Kunde die betroffenen Seiten und wählt eine einzelne oder alle betroffenen Verwendungen.

Das Portal zeigt die konkrete Wirkung der Auswahl und warnt vor entstehenden Lücken. Bei einer Einzeländerung bleiben die übrigen Verwendungen derselben Datei erhalten. Bei einer Änderung an allen gewählten Stellen dürfen geschützte historische Fassungen nicht nachträglich überschrieben werden. MIA darf beim Auffinden und Auswählen unterstützen. Die Entscheidung und die bestehenden Berechtigungen bleiben beim befugten Nutzer.

Die Änderung in der Vorschau zeigen und gemäß [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) und [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) prüfen und freigeben. Bis zur Veröffentlichung bleibt die bisherige freigegebene Fassung wirksam, soweit keine Sperre greift. Verwendungen entfernen, öffentliche Freigabe entziehen und physisch löschen sind getrennte Schritte. [P8.74](#p874--automatische-speicherbereinigung) schützt weiter benötigte Dateien. [P8.79](#p879--ereignisbasierte-synchronisierung) verhindert die erneute Auslieferung gesperrter oder gelöschter Medien. Für dringende verpflichtende Löschungen gilt ein gesonderter, in P12 zu konkretisierender Ablauf.

Vor Ausführung nach [P8.83](#p883--schutz-bei-gleichzeitigen-medienänderungen) erneut auf zwischenzeitliche Änderungen prüfen. Die reguläre Löschung aus der Mediathek führt in den Papierkorb nach [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien). Vor Veröffentlichung das Bilderkontingent der Zielfassung nach [P8.92](#p892--zählung-des-bilderkontingents) prüfen.

---

## P8.83 · Schutz bei gleichzeitigen Medienänderungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-83-001](../decisions/REGISTER.md#dec-p8-83-001) · **PF-P8-83** · **GEPLANT**

Vor einer Medienänderung prüft das Backend den aktuellen Stand der Datei und ihrer Verwendungen. Bei einer Überschneidung hält es nur den betroffenen Vorgang an und fragt den Kunden.

Die Auswahl aus [P8.82](#p882--intelligente-verwendungsverwaltung) bezieht sich auf die dem Kunden gezeigten Stellen. Haben sich diese zwischen Auswahl und Ausführung geändert, zeigt das Portal den Unterschied. Der berechtigte Nutzer kann die Auswahl bestätigen oder anpassen. Bis dahin bleiben die bereits erledigte Arbeit und unabhängige Änderungen erhalten. Vor der Veröffentlichung aktuelle Version, Verwendungen, Rechte und Freigabe erneut prüfen. [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge) gilt auch für Aufträge über MIA.

MIA darf den Konflikt erklären und bei der Entscheidung helfen. Die technische Prüfung erfolgt regelbasiert ohne zusätzliche KI. Ein Auftrag darf weder eine fremde Änderung still überschreiben noch eine inzwischen verhängte Sperre aus [P8.79](#p879--ereignisbasierte-synchronisierung) aufheben.

---

## P8.84 · Papierkorb und Wiederherstellung gelöschter Medien

**BESCHLOSSEN (Konzept)** · [DEC-P8-84-001](../decisions/REGISTER.md#dec-p8-84-001) · **PF-P8-84** · **GEPLANT**

Beim regulären Löschen aus der Mediathek kommt eine Datei zunächst in den Papierkorb des Projekts. Der Kunde kann sie anfangs **30 Tage** selbst wiederherstellen. Der Master Admin kann die Frist ändern.

Das Portal zeigt die verbleibenden Tage und ermöglicht das manuelle Leeren. Für den Papierkorb genügt ein geänderter Dateistatus im Objektspeicher. Eine weitere Dateikopie ist dafür entbehrlich. Die bloße Entfernung einer Einbindung nach [P8.82](#p882--intelligente-verwendungsverwaltung) löscht das Original nicht. Bei einer Wiederherstellung bleibt die Datei zunächst **privat**. Für eine erneute Veröffentlichung gelten [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.79](#p879--ereignisbasierte-synchronisierung) und die aktuellen Rechte.

Bei Fristablauf automatisch bereinigen. Vor einer endgültigen Entfernung auch beim manuellen Leeren alle geschützten Bezüge, Entwürfe, Versionen und Sperren nach [P8.74](#p874--automatische-speicherbereinigung) prüfen. Benötigte Daten erhalten und gegen erneute öffentliche Auslieferung schützen. Für Medien, die ausschließlich in der Versionshistorie verbleiben, gilt [P8.92](#p892--zählung-des-bilderkontingents). Eine Überschreitung des Speicherkontingents löst keine Löschung aus.

Die Papierkorbfrist beginnt mit dem Verschieben in den Papierkorb. Für ungenutzte Bildvarianten beginnt die eigenständige Frist nach [P8.74](#p874--automatische-speicherbereinigung) erst nach Wegfall der letzten geschützten Verwendung. Zwingende Löschungen und Aufbewahrungspflichten gesondert nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und in P12 behandeln.

---

## P8.85 · Berechnung des Kundenspeichers

**BESCHLOSSEN (Konzept)** · [DEC-P8-85-001](../decisions/REGISTER.md#dec-p8-85-001) · **PF-P8-85** · **GEPLANT**

Für das Speicherkontingent einer Website zählt jede gespeicherte Originaldatei einmal. Das gilt auch für ungenutzte Originale in der Mediathek, Entwürfe und Dateien im Papierkorb.

Mehrere Verwendungen derselben Datei erhöhen die angerechnete Größe nicht. Bis zum endgültigen Entfernen aus dem Papierkorb zählt das Original weiter. Nach einer Wiederherstellung keine zweite Anrechnung auslösen. Wenn ausschließlich die Versionshistorie das Bild benötigt, gilt die Ausnahme in [P8.92](#p892--zählung-des-bilderkontingents). Für Originale aus persönlichen MIA-Chats und die zusammengefasste Speicheransicht gilt [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge).

Automatisch erzeugte Bildvarianten, technische Zwischenspeicher, Notfallkopien und Backups bleiben außerhalb des Kundenkontingents. Der Master Admin erfasst den tatsächlichen Verbrauch und die tatsächlichen Kosten separat je Kunde und Website. Ein Kundenkontingent und der physisch belegte Speicher können deshalb deutlich voneinander abweichen. Die Reservierung aus [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) begrenzt die noch verfügbare Menge während einer Übertragung.

Ein 10 MB großes Original belegt im Beispiel mit allen technischen Kopien 25 MB. Dem Kunden werden 10 MB angerechnet, im Betrieb werden 25 MB erfasst. Die Werte illustrieren den Unterschied und legen keinen festen Vervielfachungsfaktor fest. Eine Erweiterung ist nur nach Zustimmung möglich.

---

## P8.86 · Speicherwarnungen und Speichergrenzen

**BESCHLOSSEN (Konzept)** · [DEC-P8-86-001](../decisions/REGISTER.md#dec-p8-86-001) · **PF-P8-86** · **GEPLANT**

Das Portal prüft den verfügbaren Speicher vor jedem Upload. Speicherwarnungen und die Grenze für weitere Uploads sind im Master Admin konfigurierbar.

| Startwert für die Belegung | Reaktion |
| ---: | --- |
| 80 % | Im Kundenportal auf den Verbrauch hinweisen. |
| 95 % | Im Kundenportal und zusätzlich per E-Mail warnen. |
| 100 % | Weitere Uploads mit zusätzlichem Speicherbedarf blockieren. |

Auch unterhalb von 100 % darf ein Upload den verfügbaren Rest nach [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) nicht überschreiten. Das Portal zeigt große und aktuell ungenutzte Dateien. Der Kunde kann seine Auswahl ändern, nach [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien) den Papierkorb manuell leeren oder ein passendes Medienpaket nach [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) wählen. MIA darf beim Aufräumen helfen. Geschützte Verwendungen und die Entscheidung des Kunden bleiben maßgeblich. Private Dateien dürfen nur der jeweiligen Person einzeln angezeigt werden. Für die Übersicht des Hauptbenutzers gilt [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge).

Die bestehende Website bleibt erreichbar. Sobald wieder ausreichend Platz verfügbar ist, hebt das System die entsprechende Uploadsperre automatisch auf. Keine eigenmächtige Löschung und keine automatische kostenpflichtige Buchung. Die tatsächliche Kapazität des Systems und die Regeln für Besucheranhänge nach [P8.48](#p848--gesamtverbrauch-und-speichergrenzen) bleiben gesondert zu prüfen.

---

## P8.87 · Kostenpflichtige Speichererweiterungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-87-001](../decisions/REGISTER.md#dec-p8-87-001) · **PF-P8-87** · **GEPLANT**

Für ONE, BUSINESS und PRO sind freiwillige, kombinierbare Medienpakete je Website als monatlich kündbare Zusatzprodukte im bestehenden Pricebook vorgesehen. Die Abrechnung erfolgt über die reguläre MAGICKS-Rechnung.

**Beschlossene konfigurierbare Planwerte.** Die Erweiterungen enthalten auch die Bilderkontingente nach [P8.88](#p888--kombinierte-medienpakete). Die Preise sind monatliche Nettobeträge. Die endgültige wirtschaftliche Prüfung erfolgt in P13.

| Zusätzlicher Speicher | Zusätzliche Bildplätze für die Website | Monatspreis netto |
| ---: | ---: | ---: |
| 5 GB | 100 | 6,90 € |
| 10 GB | 200 | 9,90 € |
| 25 GB | 500 | 19,90 € |
| 50 GB | 1.000 | 29,90 € |
| 100 GB | 2.000 | 49,90 € |

Der Master Admin verwaltet Größen, Kontingente, Preise und Rabatte über [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook). Die wirksame Vertragsversion schützt bestehende Konditionen. Eine neue Preisliste verändert laufende Verträge nicht automatisch. MIA darf passende Angebote erklären. Der Kunde sieht die Wirkung und den Preis vor der ausdrücklichen Bestätigung.

Nach erfolgreicher Buchung das Paket automatisch freischalten. Für Wechsel und Teilperioden gilt [P8.97](#p897--anteilige-abrechnung-von-medienpaketen). Kündigung und Verkleinerung richten sich nach [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](#p891--dauerhafte-überschreitung-der-medienkontingente). Weder der Hinweis auf eine Grenze noch eine Empfehlung ist eine Bestellung. Eine Erweiterung des Kundenkontingents löst keine automatische Infrastrukturbeschaffung aus. Verbindlich bestätigt der Hauptbenutzer nach [P8.101](#p8101--einfache-benutzerverwaltung-je-website). Bei Verzögerungen und wiederholten Bestellungen gelten [P8.98](#p898--vollständige-freischaltung-von-medienpaketen) bis [P8.100](#p8100--schutz-vor-versehentlichen-mehrfachbuchungen).

---

## P8.88 · Kombinierte Medienpakete

**BESCHLOSSEN (Konzept)** · [DEC-P8-88-001](../decisions/REGISTER.md#dec-p8-88-001) · **PF-P8-88** · **GEPLANT**

Jedes Medienpaket erweitert Speicher und Bilderkontingent gemeinsam. Den zusätzlichen 5, 10, 25, 50 und 100 GB entsprechen zunächst 100, 200, 500, 1.000 und 2.000 weitere veröffentlichte Bilder.

Die verbindliche Zuordnung der Planwerte steht in der Tabelle unter [P8.87](#p887--kostenpflichtige-speichererweiterungen). Im Master Admin lassen sich die beiden Paketbestandteile unabhängig konfigurieren. Bei Kombination mehrerer gebuchter Pakete die jeweils wirksamen Werte zum Grundkontingent nach [P8.89](#p889--inklusivspeicher-der-website-tarife) addieren. Die Berechnung erfolgt je Website. Es gibt keine automatische Buchung und keinen zusätzlichen Anspruch auf KI-Bildgenerierungen.

Beispiel für BUSINESS mit dem kleinsten Zusatzpaket. Aus 5 GB und 100 Bildern werden 10 GB und 200 Bilder für monatlich 6,90 € netto zusätzlich. Mehrere Verwendungen desselben Bildes zählen einmal. Die getrennte Prüfung beider Grenzen folgt [P8.85](#p885--berechnung-des-kundenspeichers) und [P8.92](#p892--zählung-des-bilderkontingents). Für die günstigste passende Kombination gilt [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete).

---

## P8.89 · Inklusivspeicher der Website-Tarife

**BESCHLOSSEN (Konzept)** · [DEC-P8-89-001](../decisions/REGISTER.md#dec-p8-89-001) · **PF-P8-89** · **GEPLANT**

Je Website und Vertrag gelten als konfigurierbare Startwerte für den Inklusivspeicher **ONE 1 GB**, **BUSINESS 5 GB** und **PRO 25 GB**.

| Website-Tarif | Inklusivspeicher | Unterschiedliche veröffentlichte Bilder |
| --- | ---: | ---: |
| ONE | 1 GB | 20 |
| BUSINESS | 5 GB | 100 |
| PRO | 25 GB | 500 |

Für alle drei Tarife gelten die Bildoptimierung nach [P8.73](#p873--automatische-bildoptimierung), die technischen Sicherungen nach [P8.26](#p826--getrennter-backup-speicher-und-restic) und die Erweiterbarkeit nach [P8.87](#p887--kostenpflichtige-speichererweiterungen). Im Master Admin individuelle Sonderkontingente und kostenlose Erhöhungen ermöglichen. Die wirksame Vertragsversion nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) bleibt maßgeblich. Besucheranhänge nach [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage) bis [P8.48](#p848--gesamtverbrauch-und-speichergrenzen) haben eigene Grenzen.

Der Objektspeicher wird entsprechend der tatsächlichen Nutzung belegt. Die Summe aller vertraglichen Kontingente wird nicht physisch vorreserviert. Davon zu unterscheiden ist die kurzfristige Reservierung für Uploads nach [P8.93](#p893--speicherreservierung-bei-parallelen-uploads). P13 prüft die Wirtschaftlichkeit anhand gemessener Nutzung und Kosten.

Rechenbeispiel mit dezimalen Einheiten. 1.000 BUSINESS-Websites haben zusammen 5 TB Inklusivspeicher. Bei durchschnittlich 300 MB Originalen sind das 300 GB an Originalen. Technische Kopien und weitere Betriebskosten separat erfassen. Das Beispiel ist keine Nutzungsprognose.

---

## P8.90 · Kündigung und Verkleinerung von Medienpaketen

**BESCHLOSSEN (Konzept)** · [DEC-P8-90-001](../decisions/REGISTER.md#dec-p8-90-001) · **PF-P8-90** · **GEPLANT**

Die Kündigung eines Medienpakets, seine Verkleinerung oder ein Wechsel in einen kleineren Website-Tarif darf an einer Überschreitung der künftigen Grenzen nicht scheitern. Bei Überschreitung gilt ab der wirksamen Umstellung eine konfigurierbare Übergangsfrist von zunächst **30 Tagen**.

1. Bei der Auswahl sofort den erwarteten Verbrauch mit beiden künftigen Grenzen vergleichen. Überschreitung und Folgen bereits vor Bestätigung anzeigen. Die bisherige Leistung bleibt bis zum wirksamen Wechsel erhalten. Für Medienpakete wird die Reduzierung oder Kündigung zum Ende der Abrechnungsperiode wirksam.
2. Zum Wechsel erneut prüfen. Nur bei tatsächlicher Überschreitung die Frist starten. Die Website bleibt online. Weitere speichererhöhende Uploads bei überschrittenem Speicher sperren. Beim Bilderlimit keine zusätzliche Überschreitung zulassen. Verringerung, Download und zulässiges Löschen bleiben möglich. MIA darf beim Aufräumen helfen.
3. Sobald die Grenzen wieder eingehalten sind, die zugehörigen Einschränkungen aufheben. Bleibt nach der Frist eine Überschreitung bestehen, nach [P8.91](#p891--dauerhafte-überschreitung-der-medienkontingente) an den Master Admin eskalieren. Keine automatische Löschung, Verlängerung des Zusatzpakets oder kostenpflichtige Nachbuchung.

Bei BUSINESS mit 5 GB Grundkontingent und 10 GB Erweiterung sind von 15 GB beispielsweise 12 GB belegt. Nach Wegfall der Erweiterung liegen 7 GB über der neuen Grenze. Der Wechsel löst keine neue Website-Mietperiode aus. Die Kündigung des gesamten Website-Vertrags nach [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) hat eigene Folgen.

---

## P8.91 · Dauerhafte Überschreitung der Medienkontingente

**BESCHLOSSEN (Konzept)** · [DEC-P8-91-001](../decisions/REGISTER.md#dec-p8-91-001) · **PF-P8-91** · **GEPLANT**

Bei einer weiterhin bestehenden Überschreitung nach der Übergangsfrist bleibt die Website online. MAGICKS erinnert den Kunden automatisch, zeigt den Fall dem Master Admin und schränkt nur die betroffenen Funktionen ein.

| Bereich | Verhalten bei fortbestehender Überschreitung |
| --- | --- |
| Bestehende Website und Kontaktformulare | Online und aktiv. Eigene Schutzregeln der Formulare bleiben wirksam. |
| Portal, Download und Bereinigung | Im Rahmen der bestehenden Rechte weiter zugänglich. Löschen und Reduzieren ermöglichen. |
| Reine Textänderungen | Weiterhin zulässig. Rechte, Qualitätssicherung und Freigabe bleiben wirksam. |
| Zusätzlicher Speicher oder weitere veröffentlichte Bilder | Solange die jeweilige Grenze überschritten ist, keine weitere Erhöhung in dieser Kategorie. |
| Passende Medienpakete | Freiwillige Nachbuchung mit ausdrücklicher Bestätigung ermöglichen. |

Dauerhafte Überschreitungen und tatsächliche Mehrkosten je Kunde im Master Admin hervorheben. Der Owner kann eine individuelle Kulanzfrist gewähren. Die jeweilige Einschränkung automatisch aufheben, sobald der Verbrauch wieder in den erlaubten Rahmen fällt. Bei exakt voller Belegung gilt für zusätzliche Uploads weiterhin [P8.86](#p886--speicherwarnungen-und-speichergrenzen).

Die Überwachung läuft regelbasiert ohne zusätzliche KI-Kosten. Der spätere Assistent nach [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) darf innerhalb seiner Befugnisse unterstützen. Keine automatische Löschung oder Zusatzrechnung. Weitere vertragliche Maßnahmen bei dauerhaft ungelösten Fällen sind in P11C und P12 zu klären.

---

## P8.92 · Zählung des Bilderkontingents

**BESCHLOSSEN (Konzept)** · [DEC-P8-92-001](../decisions/REGISTER.md#dec-p8-92-001) · **PF-P8-92** · **GEPLANT**

Für das Bilderkontingent zählt jedes unterschiedliche veröffentlichte Bild je Website einmal. Maßgeblich ist vor jeder Veröffentlichung die geplante vollständige Zielfassung. Das Speicherkontingent wird separat geprüft.

| Bestand | Kundenspeicher | Bilderkontingent |
| --- | --- | --- |
| Veröffentlichtes Original | Einmal | Einmal |
| Unveröffentlichtes Original in der Mediathek | Einmal | Kein Bildplatz |
| Ausschließlich im Entwurf verwendetes Original | Einmal | Kein Bildplatz |
| Original im Papierkorb | Einmal bis zur endgültigen Entfernung aus dem Papierkorb | Kein Bildplatz |
| Automatisch optimierte Variante | Keine zusätzliche Anrechnung | Kein zusätzlicher Bildplatz |
| Ausschließlich in der Versionshistorie erhaltenes Bild | Keine Anrechnung | Kein Bildplatz |
| Mehrfach eingebundenes Original | Einmal | Einmal |

Die Zeilen werden für dieselbe Datei nicht addiert. Solange eine Veröffentlichung noch auf das bisherige Bild verweist, zählt es in der aktuellen Fassung. Erst beim tatsächlichen Wechsel gilt die neue Belegung. Ein Austausch bei vollem Bilderkontingent ist möglich, wenn für das neue Original genügend Speicher verfügbar ist und die Zielfassung das Bilderlimit einhält. Verbleibt eine weitere Verwendung des alten Motivs, beide Bilder berücksichtigen.

Bei Überschreitung vor der Veröffentlichung passende Lösungen zeigen. Bisherige Freigabe und Live-Stand nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) bis zur erfolgreichen Umschaltung erhalten. Der Abbau einer bestehenden Überschreitung gemäß [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](#p891--dauerhafte-überschreitung-der-medienkontingente) bleibt möglich. Für eine Wiederherstellung weiterhin Sperren und aktuelle Rechte nach [P8.79](#p879--ereignisbasierte-synchronisierung) beachten. Das Backend ermittelt beide Werte ohne KI.

---

## P8.93 · Speicherreservierung bei parallelen Uploads

**BESCHLOSSEN (Konzept)** · [DEC-P8-93-001](../decisions/REGISTER.md#dec-p8-93-001) · **PF-P8-93** · **GEPLANT**

Vor jeder Übertragung reserviert das Backend den zusätzlich benötigten Speicher im Kontingent der Website. Es führt Prüfung und Reservierung gemeinsam in der bestehenden PostgreSQL-Datenbank aus.

Das Portal zeigt belegten, reservierten und tatsächlich verfügbaren Speicher getrennt. Vom wirksamen Kontingent die einmalig angerechneten Originale und die noch offenen Reservierungen abziehen. Bei einer Überschreitung den verfügbaren Rest mit null und den Mehrverbrauch gesondert anzeigen. Auch bei parallelen Anfragen darf kein Rest zweimal vergeben werden. Die reale Speicherkapazität nach [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) bleibt separat zu prüfen.

- Nach erfolgreicher Speicherung die zugehörige Reservierung in tatsächlichen Verbrauch überführen. Eine Datei darf zu keinem Zeitpunkt doppelt angerechnet werden.
- Bei ausdrücklichem Abbruch den ungenutzten Anteil sofort freigeben. Bei Verbindungsabbruch fortsetzbare Übertragungen und die Bereinigung nach [P8.81](#p881--intelligente-wiederaufnahme-von-uploads) gemeinsam behandeln.
- Vollständig empfangene Dateien mit ausstehender Speicherung oder Sicherung nach [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) weiterhin genau einmal berücksichtigen. Sie bleiben bei Ablauf der Frist für unvollständige Übertragungen geschützt.
- Bei Sammelaufträgen die bestätigte Auswahl nach [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz) und die tatsächliche Wiederverwendung nach [P8.95](#p895--erkennung-doppelter-dateien) berücksichtigen. Erneute Zustellung eines Auftrags erzeugt keine zweite Reservierung.

Die Reservierung wirkt innerhalb der Vertragsgrenze. Sie belegt nicht vorab die gesamte Speichermenge beim Anbieter. Kein weiterer Dienst oder KI-Einsatz.

---

## P8.94 · Sammeluploads bei unzureichendem Speicherplatz

**BESCHLOSSEN (Konzept)** · [DEC-P8-94-001](../decisions/REGISTER.md#dec-p8-94-001) · **PF-P8-94** · **GEPLANT**

Reicht der verfügbare Speicher für eine Dateiserie nicht aus, zeigt das Portal vor der Übertragung den Bedarf, die verbleibende Kapazität und die Differenz. Der Kunde entscheidet über die Auswahl.

Der Kunde kann Dateien abwählen, eine passende Teilmenge vorschlagen lassen, Platz schaffen, den Papierkorb leeren oder die Freigabe laufender Reservierungen abwarten. Vor einer Empfehlung zur Speichererweiterung die Duplikate nach [P8.95](#p895--erkennung-doppelter-dateien) berücksichtigen. Bei weiterem Bedarf ein passendes Paket gemäß [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) mit Preis anbieten.

Beispiel mit 100 ausgewählten Dateien und 1 GB zusätzlichem Bedarf nach der Prüfung. Bei 600 MB verfügbarem Speicher fehlen im dezimal gerechneten Beispiel 400 MB. Das Portal kann die Erweiterung um 5 GB und 100 zusätzliche Bilder für 6,90 € netto monatlich anzeigen, sofern diese nach der Vertragsprüfung passt.

Die ursprüngliche Dateiauswahl soweit technisch möglich erhalten. Nach Aufräumen, Ablauf einer Reservierung oder erfolgreicher Buchung erneut prüfen, nach [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) reservieren und den Auftrag mit der gewählten Auswahl fortsetzen. Keine ungefragte Teilauswahl, kein stilles Verwerfen und keine automatische kostenpflichtige Buchung. Für Verbindungsabbrüche gilt [P8.81](#p881--intelligente-wiederaufnahme-von-uploads).

---

## P8.95 · Erkennung doppelter Dateien

**BESCHLOSSEN (Konzept)** · [DEC-P8-95-001](../decisions/REGISTER.md#dec-p8-95-001) · **PF-P8-95** · **GEPLANT**

Vor einer Speicherempfehlung prüft MAGICKS anhand des Inhalts und geeigneter Prüfsummen, welche Dateien im berechtigten Projekt oder innerhalb der aktuellen Auswahl exakt identisch sind.

Der Dateiname allein entscheidet weder über Gleichheit noch über Verschiedenheit. Das Backend prüft die Übereinstimmung zuverlässig und wahrt die Zugriffsrechte aus [P8.77](#p877--mandantentrennung-im-objektspeicher). Ein Hinweis des Endgeräts allein erlaubt keinen Dateizugriff. Weder Suchergebnisse noch die Existenz von Dateien eines anderen Projekts dürfen offengelegt werden. Auch innerhalb derselben Website bleiben private Anhänge anderer Personen nach [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge) verborgen.

Vorhandene Dateien zur Wiederverwendung anbieten. Nach Zustimmung nur den noch benötigten Speicher reservieren und die übrigen Dateien übertragen. Bei Wiederverwendung bleiben die ursprünglichen Rechte und Sperren erhalten. Eine erneute Einbindung zählt nach [P8.85](#p885--berechnung-des-kundenspeichers) und [P8.92](#p892--zählung-des-bilderkontingents) kein zweites Mal. Nur ähnlich aussehende Bilder bleiben getrennt.

Bei 100 ausgewählten Dateien mit 30 bereits vorhandenen Originalen verbleiben nach bestätigter Wiederverwendung 70 neue Dateien. Eine beispielhafte Ersparnis von 350 MB ergibt sich nur, wenn die wiederverwendeten Dateien zusammen diese Größe haben. Die technische Erkennung benötigt keine kostenpflichtige KI. Eine spätere optische Ähnlichkeitssuche bleibt eine Option.

---

## P8.96 · Empfehlung der günstigsten passenden Medienpakete

**BESCHLOSSEN (Konzept)** · [DEC-P8-96-001](../decisions/REGISTER.md#dec-p8-96-001) · **PF-P8-96** · **GEPLANT**

Das Backend ermittelt regelbasiert die günstigste tatsächlich passende Kombination von Medienpaketen. Dafür berücksichtigt es Speicherbedarf und Bilderkontingent gemeinsam sowie bestehende Pakete, wirksame Rabatte und Vertragsbedingungen.

Zuerst den Bedarf nach [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) bis [P8.95](#p895--erkennung-doppelter-dateien) bestimmen. Aus beiden Grenzen nach [P8.88](#p888--kombinierte-medienpakete) und [P8.89](#p889--inklusivspeicher-der-website-tarife) die verbleibende Lücke ermitteln. Eine Kombination muss beide Anforderungen erfüllen. Reicht das bestehende Paket aus, ist kein zusätzlicher Kauf erforderlich. Bei der Auswahl auch den Ersatz bestehender Pakete prüfen. Für einen sofortigen Bedarf nur rechtzeitig wirksame Änderungen berücksichtigen.

Die günstigste passende Lösung, den bisherigen und neuen Monatspreis, die Differenz und eine mögliche Ersparnis transparent darstellen. Größere Pakete als freiwillige Alternativen mit Mehrkapazität und Mehrpreis zeigen. MIA darf die Berechnung erläutern. Das Backend bestimmt die Beträge nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook). Nur nach ausdrücklicher Kundenbestätigung wechseln und bereits abgerechnete Leistungen berücksichtigen.

**Beispiel ohne Rabatt.** Bei bereits gebuchten 5 GB für 6,90 € und weiteren benötigten 5 GB kosten zwei kleine Pakete zusammen 13,80 €. Ein 10-GB-Paket kostet 9,90 € und enthält ebenfalls 200 zusätzliche Bilder. Der Wechsel erhöht die monatlichen Kosten um **3,00 €** und spart gegenüber zwei kleinen Paketen **3,90 €** monatlich. Für den angebrochenen Zeitraum gilt [P8.97](#p897--anteilige-abrechnung-von-medienpaketen).

---

## P8.97 · Anteilige Abrechnung von Medienpaketen

**BESCHLOSSEN (Konzept)** · [DEC-P8-97-001](../decisions/REGISTER.md#dec-p8-97-001) · **PF-P8-97** · **GEPLANT**

Im Monatsmodell schaltet MAGICKS eine Erweiterung nach erfolgreicher Buchung sofort frei. Für den Rest der laufenden Abrechnungsperiode fällt nur der anteilige Mehrpreis an. Der bisherige Abrechnungsstichtag bleibt bestehen. Bei einer Verzögerung zählt nach [P8.98](#p898--vollständige-freischaltung-von-medienpaketen) der Zeitpunkt, ab dem beide zugesagten Kontingente gemeinsam nutzbar sind.

Vor Bestätigung die bisherige und neue monatliche Belastung einschließlich wirksamer Rabatte sowie den anteiligen Aufpreis für die Restperiode ausweisen. Bei erstmaliger Erweiterung gilt der anteilige zusätzliche Paketpreis. Beim Wechsel die Differenz der wirksamen Monatspreise mit dem verbleibenden Anteil der Abrechnungsperiode multiplizieren. Über die reguläre MAGICKS-Rechnung abrechnen.

**Beispiel zur halben Abrechnungsperiode.** Wechsel von 5 GB für 6,90 € auf 10 GB für 9,90 € ohne Rabatt. Der monatliche Mehrpreis beträgt 3,00 €. Wenn noch genau die Hälfte der Abrechnungsperiode verbleibt, beträgt der einmalige Aufpreis für den verbleibenden Zeitraum **1,50 € netto**. Ab der nächsten vollständigen Periode gelten für das neue Medienpaket 9,90 € netto monatlich.

Bei mehreren Wechseln die jeweils wirksame Leistung und bereits berücksichtigte Beträge je Zeitraum abgleichen. Derselbe bestätigte Auftrag darf nur einmal freischalten und nur einmal berechnet werden. Bei unklarem Buchungsstatus vor einer Wiederholung den Ausgang klären. Verkleinerungen und Kündigungen von Medienpaketen gelten zum Periodenende nach [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen).

Die Sonderfälle Jahreszahlung und Vertragspause nach [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung), [P2.8](P2-Pricebook.md#p28--pause-und-reaktivierung) und [P5.19](P5-Aenderungen.md#p519--vertragspause) bleiben für P11 bis P11C offen. Dort Zeitbasis, Rundung, Rabatte, Buchungsnachweis und Rechnungsdarstellung ausarbeiten. Mietbeginn und Freigabe einer Website nach [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) bleiben unberührt.

---

## P8.98 · Vollständige Freischaltung von Medienpaketen

**BESCHLOSSEN (Konzept)** · [DEC-P8-98-001](../decisions/REGISTER.md#dec-p8-98-001) · **PF-P8-98** · **GEPLANT**

Speicher und Bildplätze eines Medienpakets werden gemeinsam nutzbar. Der anteilige Aufpreis beginnt erst mit der vollständigen Freischaltung beider Kontingente.

Der Hauptbenutzer bestätigt die Kosten nach [P8.101](#p8101--einfache-benutzerverwaltung-je-website). Im Regelfall stehen beide Erweiterungen sofort zur Verfügung. Bei einer Verzögerung zeigt das Portal **„Buchung eingegangen – Freischaltung läuft“**. Es bietet keinen zweiten Kauf zur Behebung des Fehlers an. Die bisherigen Leistungen und Dateien bleiben verfügbar.

Das Backend gleicht den bestätigten Auftrag mit Vertrag und wirksamen Grenzen der Website ab. Es übernimmt beide neuen Grenzen in einem Schritt. Ein Teilerfolg löst keine Berechnung aus. Bei unklarem Ausgang erst den Buchungsstand klären. Für die Wiederaufnahme gilt [P8.99](#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung). Dieselbe Bestellung darf nur einmal wirksam werden und nur einmal auf der Rechnung erscheinen.

Nach erfolgreicher Freischaltung den Kunden benachrichtigen. Für den verbleibenden Zeitraum nach [P8.97](#p897--anteilige-abrechnung-von-medienpaketen) ab vollständiger Freischaltung nur den anteiligen Mehrpreis berechnen. Abrechnungsstichtag und Beginn der Website-Miete bleiben unverändert.

**Beispiel BUSINESS.** Das Paket für 6,90 € netto monatlich erhöht 5 GB und 100 Bildplätze auf 10 GB und 200 Bildplätze. Zeigt ein Zwischensystem bereits 10 GB, das andere erst 100 Bildplätze, bleibt der Auftrag offen. Entscheidend ist die belegte Nutzbarkeit. Eine verspätete Benachrichtigung allein verschiebt den Leistungsbeginn nicht.

---

## P8.99 · Wiederholung und Stornierung einer ausstehenden Freischaltung

**BESCHLOSSEN (Konzept)** · [DEC-P8-99-001](../decisions/REGISTER.md#dec-p8-99-001) · **PF-P8-99** · **GEPLANT**

Ausstehende bestätigte Freischaltungen kontrolliert wiederholen. Bis zur Aktivierung kann der Hauptbenutzer kostenlos stornieren. Nach 24 Stunden nur einen eindeutig fehlgeschlagenen Vorgang automatisch stornieren.

Der Master Admin kann die Zeitabstände einstellen. Die Startwerte beziehen sich auf den bestätigten Auftrag. Die Frist beginnt bei einem neuen Versuch nicht von vorn.

| Zeitpunkt | Maßnahme bei noch offenem Auftrag |
| --- | --- |
| Sofort | Beide Kontingente wie in [P8.98](#p898--vollständige-freischaltung-von-medienpaketen) freischalten. |
| Nach 1 Minute | Status prüfen und bei belegtem Fehlschlag die Freischaltung desselben Auftrags erneut versuchen. |
| Nach 5 Minuten | Erneut abgleichen und bei weiter bestehendem eindeutigem Fehler nochmals versuchen. |
| Nach 15 Minuten | Den Master Admin über den ausstehenden Vorgang alarmieren. |
| Nach 24 Stunden | Bei eindeutigem Fehlschlag automatisch stornieren. Unklare Fälle gesondert prüfen. |

Vor jedem Versuch Erfolg, laufende Verarbeitung und Stornierung prüfen. Solange der Ausgang unklar ist, bleiben erneute Ausführung, erneute Belastung und automatische Stornierung gesperrt. Eine gewünschte Stornierung sofort berücksichtigen, weitere Versuche sperren und den tatsächlichen Ausgang klären. Stornierung und Freischaltung müssen sich gegenseitig ausschließen. Nach wirksamer Stornierung dürfen weder ein wartender Versuch noch eine verspätete Erfolgsmeldung das Paket aktivieren. Für bereits wirksame Pakete gilt [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen).

Fehlberechnungen automatisch korrigieren und alle Schritte mit Zeitpunkt, Auftrag und Ergebnis nach [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) protokollieren. P11 bis P11C konkretisieren den Rechnungsweg. Die Wiederholungen betreffen die Leistung eines bestehenden Auftrags. Sie lösen weder neue Käufe noch zusätzliche Dienstneustarts nach [P8.66](#p866--kontrollierte-selbstheilung) und [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen) aus. Der spätere interne Betriebsassistent nach [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) darf solche Fälle im Rahmen seiner Befugnisse analysieren und beheben. MIA bleibt die Ansprechpartnerin der Kunden.

---

## P8.100 · Schutz vor versehentlichen Mehrfachbuchungen

**BESCHLOSSEN (Konzept)** · [DEC-P8-100-001](../decisions/REGISTER.md#dec-p8-100-001) · **PF-P8-100** · **GEPLANT**

Eine mehrfach übermittelte Bestellung gilt einmal. Eine weitere identische Buchung derselben Website innerhalb von 24 Stunden nach erfolgreicher Buchung erfordert eine zusätzliche Bestätigung.

Das Backend prüft vor jeder verbindlichen Buchung den aktuellen Stand geräteübergreifend. Auch bei einem Doppelklick, erneutem Senden oder wiederholter Rückmeldung bleibt es bei einem Kauf je Auftrag. Solange eine identische Bestellung für die Website läuft, die nächste blockieren und den laufenden Status anbieten. Nach einer zwischenzeitlichen Änderung die Auswahl und die wirksamen Kosten neu ermitteln.

Bewusst kombinierte Pakete nach [P8.87](#p887--kostenpflichtige-speichererweiterungen) bleiben möglich. Vor einer weiteren identischen Buchung innerhalb des Warnfensters den bisherigen Kauf nennen, zum Beispiel „Du hast bereits ein Paket mit 10 GB gebucht. Möchtest du weitere 10 GB für zusätzlich 9,90 € netto monatlich buchen?“ Vor der Bestätigung die neuen Gesamtkontingente, die monatlichen Gesamtkosten der Website mit geltenden Rabatten und den anteiligen Aufpreis nach [P8.97](#p897--anteilige-abrechnung-von-medienpaketen) zeigen. Eine ausdrückliche zweite Bestellung oder einen Abbruch anbieten. Auch nach Ablauf des Warnfensters ist jede kostenpflichtige Buchung vom Hauptbenutzer zu bestätigen.

---

## P8.101 · Einfache Benutzerverwaltung je Website

**BESCHLOSSEN (Konzept)** · [DEC-P8-101-001](../decisions/REGISTER.md#dec-p8-101-001) · **PF-P8-101** · **GEPLANT**

Je Website gibt es einen Hauptbenutzer und weitere Benutzer mit einheitlichen Befugnissen. Die bisherige Auswahl zwischen fünf Kundenrollen in P0B.6 ist **ERSETZT**. Der Hauptbenutzer verwaltet den Vertrag und bestätigt alle kostenpflichtigen Leistungen.

**MAGICKS übernimmt die Komplexität.** Bei jeder neuen Funktion prüfen, welche Arbeit, Entscheidungen und Einstellungen MAGICKS den Kunden abnehmen kann. Für eine Einladung genügen Name und E-Mail-Adresse. Eine erforderliche Kostenbestätigung bleibt sichtbar. Es gibt keine Rollenauswahl, individuelle Rechtematrix oder Ausgabenlimits für Mitarbeiter.

| Aufgabe im Kundenportal | Hauptbenutzer | Weitere Benutzer |
| --- | --- | --- |
| MIA nutzen, Änderungen beauftragen, Medien verwalten und Vorschauen ansehen | Ja | Ja |
| Kostenpflichtige Leistungen verbindlich buchen, ändern oder stornieren | Ja | Über MIA anfragen |
| Vertrags- und Rechnungsinformationen einsehen und verwalten | Ja | Kein Zugriff |
| Benutzer einladen, ersetzen und entfernen | Ja | Kein Zugriff |
| Domainänderungen gemäß [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer) beauftragen und freigeben | Ja, bei kritischen Aktionen mit starker Bestätigung | Über MIA anfragen |
| Veröffentlichungsmodus festlegen und erforderliche manuelle Freigaben erteilen | Ja | Kein Zugriff |

Braucht ein Mitarbeiter eine kostenpflichtige Leistung, legt MIA dem Hauptbenutzer die konkrete Leistung und die Kosten zur Entscheidung vor. Ohne ausdrückliche Bestätigung entsteht kein Kauf. Diese Grenze gilt auch für Medienpakete und zusätzliche Benutzer. Die Abstimmung erfordert keinen selbst eingerichteten Genehmigungsprozess.

Die enthaltene Hilfe nach [P8B.49](P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) erfordert keinen Website-Platz. Für eine Anfrage nach [P8B.50](P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) gilt die Zuständigkeit des Mailvertrags. Eine persönliche Postfachweiterleitung nach [P8B.58](P8B-MAGICKS-Mail.md#p8b58--berechtigungen-für-postfachweiterleitungen) kann der Hauptbenutzer nicht für einen anderen Nutzer einrichten.

Bei Sammelvorgängen nach [P8B.75](P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) gilt die Befugnis des zuständigen Hauptbenutzers je Vertrag. Der Grundpreis nach [P8B.70](P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) ist eine Abrechnungsposition. Das Nachrücken ändert keine Benutzerrechte.

Das Backend prüft die Befugnis für die jeweilige Person, Website und Aktion auch bei direkten Aufrufen. Die Trennung der Unternehmen, die Bestätigung kritischer Aktionen nach [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), die KI-Befugnisse nach [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix) und interne Betriebsrechte bleiben bestehen. Die Vereinfachung betrifft das Kundenportal. Die Benutzerzahlen und Preise aus [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) bleiben unverändert. Für den Wechsel des Hauptbenutzers je Website gilt [P8.124](#p8124--geschützter-wechsel-des-hauptbenutzers-je-website).

---

## P8.102 · Veröffentlichung bei mehreren Benutzern

**BESCHLOSSEN (Konzept)** · [DEC-P8-102-001](../decisions/REGISTER.md#dec-p8-102-001) · **PF-P8-102** · **GEPLANT**

Der Hauptbenutzer legt den Veröffentlichungsmodus einmal je Website für alle Benutzer fest. Nur er erteilt erforderliche manuelle Veröffentlichungsfreigaben.

Für laufende Änderungen gelten die drei bestehenden Modi aus [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen). Es gibt keine Mitarbeitereinstellungen.

| Modus | Auftrag eines beliebigen Benutzers |
| --- | --- |
| Volle Kontrolle | Der Hauptbenutzer gibt jede Änderung manuell frei. |
| Standard | Einfache zulässige Änderungen wie Öffnungszeiten nach Prüfung automatisch veröffentlichen. Preisänderungen manuell freigeben. |
| Maximale Automatisierung | Nur dafür freigegebene Fälle automatisch veröffentlichen. Für Preise ist die ausdrückliche Zulassung im Master Admin erforderlich. |

Rechtstexte und externe Integrationen erfordern immer eine manuelle Freigabe durch den Hauptbenutzer. Die Kostenbestätigung vor Ausführung nach [P8.101](#p8101--einfache-benutzerverwaltung-je-website) und die Veröffentlichungsfreigabe sind getrennte Entscheidungen. Qualitätssicherung, Versionsschutz und Rückkehr zur vorherigen Fassung nach [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) und [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) gelten auch bei Automatik. Die besonderen Voraussetzungen für die Erstveröffentlichung nach [P5.7](P5-Aenderungen.md#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung) bleiben bestehen.

---

## P8.103 · Benutzer ersetzen oder entfernen

**BESCHLOSSEN (Konzept)** · [DEC-P8-103-001](../decisions/REGISTER.md#dec-p8-103-001) · **PF-P8-103** · **GEPLANT**

Der Hauptbenutzer kann einen weiteren Benutzer ersetzen oder ersatzlos entfernen. Beim Ersetzen bleibt der Platz ohne zusätzliche Kosten bestehen.

Über **„Benutzer ersetzen“** den Namen und die E-Mail-Adresse des Nachfolgers angeben. Mit dem bestätigten Wechsel endet der Zugriff der bisherigen Person auf diese Website sofort, auch in aktiven Sitzungen. MAGICKS lädt die neue Person gemäß [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer) auf den bisherigen Platz ein. Ein bezahlter Platz wird zum bestehenden Preis weiterverwendet.

Bilder, Dateien der Website, veröffentlichte Inhalte, Änderungshistorie und offene Aufträge bleiben beim Unternehmen. Die Historie zeigt weiterhin, wer tatsächlich gehandelt hat. Ein Nachfolger erhält weder Zugangsdaten noch persönliche Gespräche oder private Anhänge der bisherigen Person. Zugänge zu anderen Websites bleiben erhalten.

Beim ersatzlosen Entfernen gilt derselbe sofortige Zugriffsentzug. Für die Kosten gilt [P8.104](#p8104--automatische-anpassung-bezahlter-benutzerplätze). Vor dem Bestätigen über die Folgen für private Daten nach [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs) informieren. Auftragsbezogene Rückfragen behandelt [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern).

---

## P8.104 · Automatische Anpassung bezahlter Benutzerplätze

**BESCHLOSSEN (Konzept)** · [DEC-P8-104-001](../decisions/REGISTER.md#dec-p8-104-001) · **PF-P8-104** · **GEPLANT**

Beim ersatzlosen Entfernen kündigt MAGICKS nicht mehr benötigte Zusatzplätze automatisch zum Ende der Abrechnungsperiode. Bereits bezahlte Plätze bleiben bis dahin wiederverwendbar.

Pro Website die enthaltenen Plätze, weiter benötigten Zugänge und bereits bezahlten Plätze abgleichen. Der Zugang der entfernten Person endet sofort. Der Hauptbenutzer erhält eine Bestätigung mit dem Wirksamkeitsdatum und der künftigen Ersparnis. Ein zweiter Kündigungsschritt entfällt.

Bei Wiederbesetzung vor Periodenende einen bezahlten Platz ohne zweite Berechnung nutzen. Die vorgemerkte Reduzierung an den tatsächlichen Bedarf anpassen und die künftigen Kosten vor Bestätigung offenlegen. Ein reiner Austausch nach [P8.103](#p8103--benutzer-ersetzen-oder-entfernen) lässt den Platz bestehen. Für geänderte Konditionen zwischen Einladung und Annahme gilt [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer).

**Beispiel BUSINESS.** Drei Plätze sind enthalten. Bei fünf aktiven Benutzern einschließlich Hauptbenutzer kosten die zwei Zusatzplätze zusammen 3,98 € netto monatlich. Nach dem Entfernen von zwei Personen sinkt der Zuschlag zum Periodenende auf 0 €. Wird vorher ein Platz erneut benötigt, beträgt der zukünftige Zuschlag 1,99 € netto monatlich. Der bereits bezahlte Zeitraum bleibt einmal berechnet.

---

## P8.105 · Einladung und Aktivierung weiterer Benutzer

**BESCHLOSSEN (Konzept)** · [DEC-P8-105-001](../decisions/REGISTER.md#dec-p8-105-001) · **PF-P8-105** · **GEPLANT**

Der Hauptbenutzer lädt mit Vorname, Nachname und E-Mail-Adresse ein. Neue Kosten sind vor dem Versand zu bestätigen. Berechnet wird ein zusätzlicher Platz erst ab erfolgreicher Aktivierung, im ersten Monat anteilig.

1. Zunächst enthaltene und bereits bezahlte Plätze der Website berücksichtigen. Wird ein weiterer kostenpflichtiger Platz benötigt, vor dem Versand den Preis nach [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) und die künftige Wirkung zeigen und ausdrücklich bestätigen lassen.
2. Eine persönliche Einladungs-E-Mail senden. Ist die Einladung nach **3 Tagen** noch offen, einmal erinnern. Nach **7 Tagen** verfällt sie. Der Hauptbenutzer kann eine offene Einladung zurückziehen oder erneut versenden.
3. Bei Annahme die Einladung, Person, Website, aktuellen Plätze und bestätigten Kosten erneut abgleichen. Bei einem vorhandenen MAGICKS-Konto dieses verwenden. Erst die erfolgreiche Aktivierung begründet einen kostenpflichtigen Zusatzplatz. Ohne Annahme entstehen keine Kosten.
4. Eine abgelaufene, widerrufene oder schon eingelöste Einladung darf keinen Zugang oder weiteren Kauf auslösen. Bei parallelen Annahmen denselben freien Platz höchstens einmal belegen. Entstünden bislang unbestätigte Kosten, zuerst den Hauptbenutzer fragen. Den Mitarbeitern keine Rechnungsdaten offenlegen.

Bei einem neu benötigten kostenpflichtigen Platz nur den Zeitraum ab Aktivierung anrechnen. Bereits bezahlte Zeit nach [P8.104](#p8104--automatische-anpassung-bezahlter-benutzerplätze) bleibt berücksichtigt. Die konkrete Zeitbasis und Rundung sind für P11 bis P11C offen.

---

## P8.106 · Ein Konto für mehrere Unternehmen und Websites

**BESCHLOSSEN (Konzept)** · [DEC-P8-106-001](../decisions/REGISTER.md#dec-p8-106-001) · **PF-P8-106** · **GEPLANT**

Ein persönliches MAGICKS-Konto kann ohne feste Anzahlgrenze mehreren Unternehmen und Websites zugeordnet sein. Jede Website behält ihre Zugänge, Verträge, Abrechnung, Kontingente, Medien und Gesprächsverläufe.

Nach dem Login die zuletzt verwendete Website öffnen, sofern die Person noch Zugriff besitzt. Bei nur einer verfügbaren Website entfällt die Auswahl. Bei mehreren Websites Unternehmen und Website eindeutig anzeigen und einen einfachen Wechsel ermöglichen. Eine früher gewählte, nicht mehr zugängliche Website darf weder Inhalte noch MIA-Verlauf laden.

Beim Wechsel zeigt MIA den persönlichen Verlauf für die gewählte Website. Vor jedem Auftrag die aktuelle Zuordnung prüfen. Bei mehrdeutigen Anweisungen fragt MIA vor der Ausführung nach. Bereits gestartete Aufträge, Übertragungen und offene Entscheidungen bleiben ihrer ursprünglichen Website zugeordnet, auch bei mehreren geöffneten Fenstern. Ein Wechsel darf keine Aktion auf eine andere Website umlenken.

Die Grenzen nach [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) und [P8.77](#p877--mandantentrennung-im-objektspeicher) gelten auch zwischen Websites eines Unternehmens. Ein Login ersetzt keine Einladung. Derselbe Mensch kann auf Website A Hauptbenutzer und auf Website B weiterer Benutzer sein. Plätze zählen je Website-Abo nach [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail).

---

## P8.107 · Persönlicher MIA-Chat und gemeinsame Aufträge

**BESCHLOSSEN (Konzept)** · [DEC-P8-107-001](../decisions/REGISTER.md#dec-p8-107-001) · **PF-P8-107** · **GEPLANT**

Jeder Benutzer hat pro Website einen persönlichen durchgängigen MIA-Chat für alle Themen. Gemeinsam sichtbar sind eigenständige Website-Aufträge mit erforderlichem Inhalt und Status. Der Gesprächsverlauf bleibt privat.

Kunden brauchen weder einen Themenwechsel zu markieren noch Gespräche aufzuteilen. Auch wenn Privates und Geschäftliches im selben Satz stehen, bleibt der vollständige Dialog bei der schreibenden Person. Der Hauptbenutzer erhält durch seine Stellung keinen Zugriff auf die Chats anderer Personen.

| Information | Sichtbarkeit im Kundenportal |
| --- | --- |
| Persönlicher Verlauf mit MIA | Nur die betreffende Person für diese Website |
| Auftrag, erforderlicher Änderungsinhalt, Status und gemeinsame Mediathek | Alle zugelassenen Benutzer dieser Website |
| Vertragsdaten, Rechnungen, Kostenentscheidungen und manuelle Freigaben | Hauptbenutzer |

MIA übernimmt nur erforderliche, zur Verwendung freigegebene Angaben in einen eigenständigen Auftrag. Keine vollständigen Chatnachrichten, privaten Begründungen oder vertraulichen Beilagen ins Team übernehmen. Vor einer unklaren Weitergabe gezielt nachfragen. Für das gemeinsame Unternehmensprofil nach [P3.4](P3-Kundenreise.md#p34--unternehmensprofil-über-mehrere-kanäle) nur bestätigte Angaben verwenden. MIA darf auf einen bereits bestehenden Auftrag derselben Website hinweisen und doppelte Arbeit nach [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge) vermeiden. Sie durchsucht oder zitiert dazu keine fremden privaten Gespräche.

**Beispiel.** Eine Person begründet privat, warum ab Montag andere Öffnungszeiten gelten. Im gemeinsamen Auftrag stehen „Öffnungszeiten ab Montag auf 17–22 Uhr ändern“ und der Bearbeitungsstand. Die persönliche Erklärung bleibt im Chat. Für den zulässigen Datenweg gelten [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) und [P7A.10.2](P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität).

---

## P8.108 · Private Chat-Anhänge und gezielte Übernahme

**BESCHLOSSEN (Konzept)** · [DEC-P8-108-001](../decisions/REGISTER.md#dec-p8-108-001) · **PF-P8-108** · **GEPLANT**

Neue Chat-Anhänge bleiben zunächst privat. Nur ein eindeutiger Verwendungsauftrag erlaubt, eine dafür bestimmte Datei in die gemeinsame Mediathek zu übernehmen.

| Wunsch | Verarbeitung |
| --- | --- |
| Verkaufspreise aus einer internen Kalkulation übernehmen | Nur die gewünschten freigegebenen Werte an den Auftrag übergeben. Einkaufspreise, Margen und Original bleiben privat. |
| Ein Dokument als Informationsquelle oder ein Bild als Designinspiration verwenden | Die Quelle bleibt privat. Nur die erforderlichen zulässigen Angaben verwenden. |
| Ein konkretes Foto für die Veröffentlichung oder ein Logo für die Website einsetzen | Nur die dafür bestimmte Datei in die gemeinsame Mediathek übernehmen. |
| Verwendungszweck unklar | Datei privat lassen und vor der Weitergabe gezielt nachfragen. |

Ein Upload gibt keine pauschale Zustimmung für alle Anlagen derselben Nachricht. Ordnerpflege und manuelle Sichtbarkeitseinstellungen entfallen. Für die zulässige Verarbeitung interner Dokumente gelten [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb), [P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway) und [P7A.10.2](P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität). Wenn eine sichere, erlaubte Übernahme der nötigen Angaben nicht möglich ist, gezielt nach diesen Angaben fragen.

Die Übernahme in die Mediathek veröffentlicht noch nichts. Nutzungsrechte, technische Prüfungen, Freigaben und QA nach [P4.9](P4-Website-Engine.md#p49--inhalte-medien-profile), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) und [P8.102](#p8102--veröffentlichung-bei-mehreren-benutzern) gelten weiter. Private Originale bleiben auch bei Speicherung im Objektspeicher vor öffentlichem Abruf und dem öffentlichen Medien-Cache geschützt. Für Anhänge von Website-Besuchern gelten weiterhin [P8.41](#p841--optionale-anhänge-im-kontaktformular) bis [P8.44](#p844--zugriff-auf-formularanhänge).

---

## P8.109 · Einmalige Speicheranrechnung für Chat-Anhänge

**BESCHLOSSEN (Konzept)** · [DEC-P8-109-001](../decisions/REGISTER.md#dec-p8-109-001) · **PF-P8-109** · **GEPLANT**

Jede dauerhaft gespeicherte Originaldatei zählt pro Website einmal. Der Hauptbenutzer sieht den privaten Speicherverbrauch aller Benutzer zusammengefasst. Nur die betreffende Person kann ihre eigenen privaten Anhänge einsehen und verwalten.

Für Chat-Anhänge gelten die Speicher-, Reservierungs- und Schutzregeln aus [P8.85](#p885--berechnung-des-kundenspeichers), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) und [P8.95](#p895--erkennung-doppelter-dateien). Ein 10-MB-Bild im Chat belegt 10 MB. Die Übernahme desselben Originals in die Mediathek und weitere Einbindungen verursachen keinen zweiten Speicherabzug. Bildvarianten, Arbeitskopien und Backups sind technische Kosten. Das Bilderkontingent richtet sich allein nach [P8.92](#p892--zählung-des-bilderkontingents).

**Beispiel einer Website mit 5 GB.** Die Übersicht zeigt für jede angerechnete Datei nur einen Speicherposten. Bei zusätzlicher Verwendung in der Mediathek darf derselbe Inhalt die Summe nicht erhöhen.

| Speicherbereich | Angerechnete Menge |
| --- | ---: |
| Gemeinsame Mediathek | 2,8 GB |
| Private Chat-Anhänge insgesamt | 450 MB |
| Papierkorb | 250 MB |
| **Belegung** | **3,5 von 5 GB** |

Die Zusammenfassung nennt keine fremden Dateinamen, Personen, Inhalte, Vorschaubilder oder Einzelverbräuche. Das gilt auch beim Aufräumen, in Suchergebnissen und bei der Duplikaterkennung. Die identische Datei in einer fremden privaten Ablage darf keinen Hinweis oder Zugriff für andere Benutzer auslösen. Beim Löschen nur eines Bezugs zuerst verbleibende Verwendungen prüfen. Die Ausnahme für reine Versionshistorie bleibt bestehen.

---

## P8.110 · Private Anhänge nach Entzug des Website-Zugangs

**BESCHLOSSEN (Konzept)** · [DEC-P8-110-001](../decisions/REGISTER.md#dec-p8-110-001) · **PF-P8-110** · **GEPLANT**

Beim Entzug des Website-Zugangs sperrt MAGICKS private Anhänge auf dieser Website sofort. Ausschließlich privat verwendete Dateien werden nach zunächst 30 Tagen ab Entzug automatisch gelöscht. Erst die endgültige Entfernung gibt deren Speicher frei.

Den Hauptbenutzer vor dem Entfernen oder Ersetzen über die Folgen informieren. Mit dem Entzug nach [P8.103](#p8103--benutzer-ersetzen-oder-entfernen) endet der Zugriff der bisherigen Person auch über offene Sitzungen und ältere Abrufwege. Hauptbenutzer und Nachfolger erben weder private Chats noch Anhänge.

Bei erneuter Aufnahme derselben Person auf derselben Website innerhalb der **30 Tage** können ihre noch vorhandenen privaten Daten wiederhergestellt werden. Diese Möglichkeit gilt nicht für einen Nachfolger, eine andere Person mit derselben E-Mail-Adresse oder bereits endgültig gelöschte Daten. Andere Websites und Unternehmen des persönlichen Kontos bleiben unberührt.

Vor der endgültigen Löschung geschützte Verwendungen, Aufträge und Löschsperren prüfen. Gemeinsame Medien, veröffentlichte Inhalte und nach [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) gesicherte Auftragsdaten bleiben erhalten. Nur die private Zuordnung entfernen, wenn das Original weiterhin gebraucht wird. Die Frist betrifft ausschließlich private Anhänge. Sie legt keine pauschale Löschfrist für sämtliche Chats fest. [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und die Prüfung in P12 bleiben maßgeblich.

---

## P8.111 · Gespräch oder einzelne Anhänge löschen

**BESCHLOSSEN (Konzept)** · [DEC-P8-111-001](../decisions/REGISTER.md#dec-p8-111-001) · **PF-P8-111** · **GEPLANT**

Benutzer können den eigenen MIA-Verlauf einer Website löschen oder einzelne Anhänge entfernen. Ausschließlich private Anhänge gelangen für zunächst 30 Tage in den privaten Papierkorb. Bestehende Website-Inhalte und Aufträge bleiben erhalten.

Vor einer Chatlöschung die Folgen verständlich anzeigen, etwa „Dein Gesprächsverlauf wird gelöscht. Deine Website, bereits erteilte Aufträge und gemeinsam verwendete Dateien bleiben erhalten.“ Danach den persönlichen Verlauf löschen. Zum Entfernen einzelner Anhänge muss der Benutzer den Chat nicht löschen.

Die **30 Tage** ab dem Verschieben gelten für ausschließlich private Anhänge im privaten Papierkorb. Der gelöschte Gesprächsverlauf gehört nicht in diesen Papierkorb. Solange das Original dort liegt, bleibt der Speicher nach [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge) belegt. Bei gemeinsam genutzten Dateien nur den privaten Bezug entfernen. Vor endgültigem Löschen verbleibende Nutzungen und Sperren prüfen.

Unverändert bleiben die gemeinsame Mediathek, veröffentlichte Inhalte, laufende Aufträge, bestätigte Unternehmensinformationen und erforderliche Vertrags- und Abrechnungsnachweise. Keine Kopie des vollständigen Gesprächs als Auftragsnachweis anlegen. Für den Austritt gilt [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), für die sichere Weiterarbeit [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern). P12 konkretisiert Löschung, Fristüberschneidungen und zulässige Ausnahmen nach [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung).

---

## P8.112 · Laufende Aufträge unabhängig vom Chat sichern

**BESCHLOSSEN (Konzept)** · [DEC-P8-112-001](../decisions/REGISTER.md#dec-p8-112-001) · **PF-P8-112** · **GEPLANT**

Bei Auftragserteilung sichert MAGICKS automatisch nur die für die Ausführung benötigten und freigegebenen Informationen beim Auftrag. Der Auftrag bleibt unabhängig vom persönlichen MIA-Verlauf bearbeitbar.

Das Backend bindet die erforderlichen Angaben oder zulässigen Medienbezüge an den konkreten Auftrag und die richtige Website nach [P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben). Private Begleitinformationen und vollständige Chats bleiben außen vor. Keine pauschale Kopie privater Quellen. Der gemeinsame Status und Inhalt bleiben auf das Erforderliche nach [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) beschränkt. Zugriffsrechte, Kostenbestätigung und Veröffentlichungsvorgaben nach [P8.101](#p8101--einfache-benutzerverwaltung-je-website) und [P8.102](#p8102--veröffentlichung-bei-mehreren-benutzern) gelten weiter.

**Beispiel.** Der Auftrag übernimmt die freigegebenen Gerichte und Preise aus einer privaten Speisekarte. Auch wenn der Benutzer danach den Chat löscht, kann die Bearbeitung mit diesen Angaben weiterlaufen. Die Originaldatei muss dafür nicht in die gemeinsame Mediathek gelangen.

Fehlen notwendige Angaben, fragt MIA gezielt nach. Nach dem Ausscheiden der beauftragenden Person gehen offene Rückfragen an den Hauptbenutzer. Dabei keine privaten Begründungen oder unveröffentlichten Unterlagen des früheren Benutzers preisgeben. Bis zur Klärung keine fehlenden Inhalte erfinden oder unbestätigt veröffentlichen.

Temporäre Arbeitsdateien nach Abschluss gemäß [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) und den in P12 zu prüfenden Regeln entfernen. Bestehende Aufträge, freigegebene Ergebnisse, benötigte Verwendungen und erforderliche Nachweise bleiben nach ihren eigenen Regeln erhalten. Eine Chatlöschung löst weder einen neuen Auftrag noch eine zweite Berechnung aus.

---

## P8.113 · Systemstatus und bedarfsgerechter Ausbau

**BESCHLOSSEN (Konzept)** · [DEC-P8-113-001](../decisions/REGISTER.md#dec-p8-113-001) · **PF-P8-113** · **GEPLANT**

Im Master Admin unter „Systemstatus & Monitoring“ sind aktuelle Werte, Verlauf und verbleibende Reserven einsehbar. Jede Erweiterung erfordert die ausdrückliche Freigabe des Owners.

Nach [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) startet MAGICKS auf einem eigenen Hostinger-VPS. Als Planwert gilt KVM 4 mit 4 vCPU, 16 GB RAM und 200 GB. Der SYNQDRIVE-Server bleibt ausgeschlossen. Ab Produktion kommen der externe S3-kompatible Medienspeicher (R2 bevorzugt) und eine unabhängige externe Sicherung hinzu. Dienste so trennbar halten, dass später gezielt ausgelagert werden kann.

Die Ansicht verbindet CPU, RAM, lokalen Speicher, Objektspeicher, Datenbankgröße und -leistung, Netzwerkverkehr, aktive Websites, laufende Builds und deren Dauer, Warteschlangen, Antwortzeiten, Fehler, Verfügbarkeit je Dienst und Infrastrukturkosten. Zeitpunkt, Verlauf, Datenlücken und Auswirkungen auf Kunden zeigen. Messreihen gemäß [P8.65](#p865--speicherdauer-der-monitoring-daten) aufbewahren. Für die Kundensicht gilt [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten).

| Belegter Engpass | Nach Prüfung der günstigeren Optimierungen erwägen |
| --- | --- |
| Anhaltend zu wenig CPU oder RAM auf dem Gesamtsystem | Bestehenden VPS vergrößern |
| Erstellung oder Tests beeinträchtigen Live-Websites | Entwicklung und Tests auf einen eigenen VPS verlagern |
| PostgreSQL begrenzt das System | Datenbank optimieren, bei Bedarf eigener Datenbank-VPS |
| Hoher Auslieferungsverkehr auf Kundendomains | Cloudflare CDN für Kundendomains prüfen. Die Medienauslieferung aus [P8.76](#p876--auslieferung-von-bildern-und-medien) ist davon unabhängig. |
| Einzelne besonders große Website | Gezielt diese Website auslagern |
| Höhere Anforderungen an Verfügbarkeit | Redundanz anhand des belegten Risikos bewerten |

Jede Empfehlung nennt Engpass, Entwicklung, Folgen, Dringlichkeit, erwartete Wirkung, monatliche Mehrkosten und günstigere Alternativen. Unbekannte Werte kennzeichnen. Nach [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) begründen einzelne Spitzen oder die Websitezahl allein keinen Ausbau. [P8.70](#p870--dynamisches-ressourcenmanagement) und [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites) bleiben Sofortschutz. Keine neuen festen Ausbauschwellen oder automatischen Bestellungen.

---

## P8.114 · Grok-Bot für Betrieb und Wirtschaftlichkeit

**BESCHLOSSEN (Konzept)** · [DEC-P8-114-001](../decisions/REGISTER.md#dec-p8-114-001) · **PF-P8-114** · **GEPLANT**

Der spätere interne KI-Geschäftsführer „Grok-Bot“ soll Betriebszustand und Wirtschaftlichkeit laufend im Blick behalten. Die regelbasierte Überwachung arbeitet eigenständig weiter.

Dies erweitert den [Planungsworkstream für den Betriebsassistenten](../MASTERPLAN.md#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) aus [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent). „Grok-Bot“ ist ein Arbeitsname für den persönlichen Assistenten des Owners. MIA bleibt die Kundenberaterin. Der Name legt weder Modell noch Anbieter oder API fest. Nach Freigabe laufen KI-Aufrufe über das vorgesehene AI Gateway mit OpenRouter.

Der Assistent wertet nur freigegebene Ist-Werte und Verläufe aus [P8.113](#p8113--systemstatus-und-bedarfsgerechter-ausbau) regelmäßig und bei Ereignissen aus. Er soll Ursachen eingrenzen, früh vor Kapazitätsgrenzen warnen und passende Maßnahmen samt Kosten empfehlen. Reale Einzelkosten je Website nach [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) mit Kundenwachstum, Umsatz, Infrastrukturkosten je Kunde, Margen, saisonalen Effekten und Einsparmöglichkeiten zusammenführen. Annahmen, Datenlücken und Unsicherheit kenntlich machen. Ohne belastbare Daten keine Hochrechnung. P13 bleibt für die wirtschaftliche Prüfung zuständig.

Für MAGICKS Mail gelten [P8B.28](P8B-MAGICKS-Mail.md#p8b28--ausfall-des-mailanbieters) und [P8B.30](P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin). Störungen und tatsächliche Kosten aus dem E-Mail-Gateway einbeziehen. Keine zusätzliche Befugnis und kein Zugriff auf Passwörter oder Korrespondenz.

Bei Störungsmeldungen gelten die getrennten Kundensichten aus [P8B.47](P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen). Eine zentrale Betriebsübersicht erteilt dem Betriebsassistenten keine Befugnis über persönliche Mailfunktionen nach [P8B.58](P8B-MAGICKS-Mail.md#p8b58--berechtigungen-für-postfachweiterleitungen).

Der künftige Grok-Bot darf nach [P8B.61](P8B-MAGICKS-Mail.md#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) und [P8B.62](P8B-MAGICKS-Mail.md#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) Einschränkungen beim Mailanbieter, Einkaufspreise und Margen mit den freigegebenen Ist-Daten beurteilen. Bei wirtschaftlich auffälligen Verträgen nach [P8B.65](P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) darf er Maßnahmen vorschlagen. Verkaufspreise und eine etwaige Kündigung durch MAGICKS bedürfen jeweils der ausdrücklichen Freigabe des Owners.

Nach [P8B.77](P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) bis [P8B.79](P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) kann der Grok-Bot einen internen Anbieterwechsel vorbereiten, Zustellprobleme melden und den Prüfstand der Mailfreigabe auswerten. Er darf weder die Umstellung noch den Verkauf eigenständig freigeben.

Freigegebene Informationen über drohenden Domainverlust nach [P8B.32](P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust), fehlgeschlagene oder ungewöhnlich lange Rettungsaufträge nach [P8B.36](P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) und DNS-Prüfungen nach [P8B.44](P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) in der späteren Betriebsübersicht berücksichtigen. Keine zusätzlichen Eingriffsrechte.

Aktionen je Vorgang nach [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix) und [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) prüfen und protokollieren. Beraten, Unterstützen und Autonom bleiben innerhalb von A0–A4. A4 braucht menschliche Freigabe. Der Assistent darf weder selbst Kapazität kaufen noch weitere Reparaturversuche auslösen, Alarme quittieren oder Kundenfristen verändern. Kritische Meldungen erreichen den Owner auch ohne KI.

---

## P8.115 · Inklusivdomain bis zum bezahlten Website-Ende

**BESCHLOSSEN (Konzept)** · [DEC-P8-115-001](../decisions/REGISTER.md#dec-p8-115-001) · **PF-P8-115** · **GEPLANT**

Läuft die enthaltene Standarddomain vor dem bezahlten Ende der gekündigten Website ab, übernimmt MAGICKS die zur Vertragserfüllung notwendige Verlängerung vollständig.

**Beispiel.** Die von MAGICKS verwaltete Inklusivdomain läuft am 10. Juli aus. Die Website ist bis zum 31. Juli bezahlt. MAGICKS sichert die Nutzung bis dahin rechtzeitig, auch wenn der Anbieter ausschließlich ein volles Jahr berechnet. Dem Kunden wird dafür nichts zusätzlich berechnet. Die tatsächlichen Kosten dem Kundenprojekt zuordnen und in P13 bei der Marge berücksichtigen.

Die automatische Verlängerung bleibt gemäß [P8.17](#p817--bezahlte-restlaufzeit-und-kündigung) abgeschaltet. Nur die erforderliche Überbrückung ist gedeckt. Aus dem zusätzlichen Anbieterjahr entsteht kein neuer kostenpflichtiger Kundenvertrag. Die Kundenrechte an der Domain bleiben erhalten. Der Transfer ist bei MAGICKS gemäß [P8.16](#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) kostenlos, Gebühren Dritter sind möglich. Eine anschließende kostenpflichtige Verwaltung setzt eine ausdrückliche neue Zustimmung voraus.

Vor jeder Maßnahme Transferstatus, abweichende wirksame Kundenweisung und Anbieterfristen prüfen. Bei Konflikten rechtzeitig eskalieren. Einen Transfer oder ausdrücklichen Verzicht nicht eigenmächtig überschreiben. Für Zusatzdomains, Premiumangebote, externe Domains und eigenständige Verträge gelten ihre eigenen Bedingungen. Siehe [P8.15](#p815--kundenwahl-bei-kündigung-der-website) bis [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) und [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende).

---

## P8.116 · Sichere Rückkehr bei einer DNS-Umstellung

**BESCHLOSSEN (Konzept)** · [DEC-P8-116-001](../decisions/REGISTER.md#dec-p8-116-001) · **PF-P8-116** · **GEPLANT**

Nur im Rahmen einer vorab autorisierten Domainumstellung darf MAGICKS eigene DNS-Änderungen kontrolliert auf den gesicherten funktionierenden Stand zurücksetzen.

1. Vor dem Wechsel Berechtigung und Rückkehrweg prüfen. Erreichbare DNS-Einträge sichern, geplante Änderungen abgrenzen und bisheriges Ziel verfügbar halten. Mail und Fremddienste einschließlich ihrer Einträge erfassen. Neue Website vorab prüfen.
2. Nur freigegebene Einträge ändern. Danach die echte Domain, Zielauflösung, Website, HTTPS, Mail und weitere betroffene Dienste prüfen. Verzögerte DNS-Verteilung von einem bestätigten Fehler unterscheiden.
3. Bei bestätigtem Fehler nur die selbst geänderten Einträge zurücknehmen, sofern sie noch dem eigenen Änderungsstand entsprechen und das alte Ziel weiter funktioniert. Bei fremden Zwischenänderungen, fehlender Sicherheit oder unklarem Ausgang anhalten und alarmieren. Nach der Rückkehr erneut prüfen.
4. Vorherigen Stand, Auftrag, Änderungen, Prüfungen und Ergebnis geschützt protokollieren. Ohne steuerbare Schnittstelle führt MIA den berechtigten Hauptbenutzer durch die manuellen Schritte. Altes Hosting erst nach gesicherter Funktion aller abhängigen Dienste zur Kündigung empfehlen.

[P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer) regelt die Autorisierung. Dies ist ein Teil des freigegebenen Wechsels nach [P8.13](#p813--bestehende-domain-ohne-transfer-verbinden), [P8.14](#p814--freiwilliger-vollständiger-domaintransfer) und [P8.22](#p822--dns-verwaltung-im-kundenportal). Das DNS-Verbot der allgemeinen Selbstheilung nach [P8.66](#p866--kontrollierte-selbstheilung) bleibt bestehen. Auch der spätere Assistent hat keine pauschale Änderungsbefugnis.

---

## P8.117 · Domainänderungen durch den Hauptbenutzer

**BESCHLOSSEN (Konzept)** · [DEC-P8-117-001](../decisions/REGISTER.md#dec-p8-117-001) · **PF-P8-117** · **GEPLANT**

Nur der Hauptbenutzer der jeweiligen Website darf kundenveranlasste Domainänderungen beauftragen und freigeben. Kritische Vorgänge erfordern eine erneute starke Identitätsbestätigung.

Das gilt für Registrierung, Kündigung, Transfer in beide Richtungen, DNS, Nameserver, Subdomains, Weiterleitungen, Inhaberdaten, Transfercodes und kostenpflichtige Domainleistungen. Vor Ausführung Website, Domain, Aktion, Folgen und gegebenenfalls Preis zeigen. Berechtigung, Identität und konkrete Freigabe im Backend prüfen. Transfercodes und andere Geheimnisse über einen geschützten Weg verarbeiten und aus MIA-Chat, KI-Kontext und Protokollen heraushalten.

Weitere Benutzer dürfen MIA einen Wunsch mitteilen. MIA erklärt die Folgen und legt dem Hauptbenutzer den Vorgang vor. Es entsteht keine frei konfigurierbare Rollenverwaltung. Inhaberrechte und notwendige externe Nachweise bleiben verbindlich. Bereits autorisierte Verlängerungen, Zertifikatserneuerungen und die begrenzte Rückkehr aus [P8.116](#p8116--sichere-rückkehr-bei-einer-dns-umstellung) laufen innerhalb ihres Auftrags weiter. Bei einem Wechsel des Hauptbenutzers Befugnisse erneut prüfen. Siehe [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P8.101](#p8101--einfache-benutzerverwaltung-je-website) und [P8.124](#p8124--geschützter-wechsel-des-hauptbenutzers-je-website).

---

## P8.118 · Alarmstufen und Kanäle für den Owner

**BESCHLOSSEN (Konzept)** · [DEC-P8-118-001](../decisions/REGISTER.md#dec-p8-118-001) · **PF-P8-118** · **GEPLANT**

Persönliche Meldungen an den Owner folgen vier konfigurierbaren Dringlichkeitsstufen. Kritische Alarme gehen rund um die Uhr sofort per E-Mail und SMS über einen unabhängigen Weg heraus.

| Stufe | Beispiel | Startregel |
| --- | --- | --- |
| Information | Routinewartung | Im Master Admin anzeigen |
| Warnung | Speicherreserve wird knapp | E-Mail an den Owner |
| Hoch | Einzelne Kundenwebsite bestätigt ausgefallen | Sofort E-Mail und nach 5 Minuten zusätzlich SMS, wenn die Störung anhält |
| Kritisch | VPS-Ausfall, unmittelbar drohender Datenverlust oder Domainverlust | Sofort E-Mail und SMS, auch in Ruhezeiten. Danach [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) |

Dies präzisiert [P8.50](#p850--persönliche-alarmierung-des-owners) und [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent). Ab bestätigtem Vorfall beziehungsweise unmittelbarer Gefahr handeln. Den externen Direktalarm unabhängig von VPS, KI und Master Admin ermöglichen. Das Postfach muss unabhängig erreichbar sein. Gleiche Ursachen bündeln und betroffene Projekte einzeln kenntlich machen. Eine Verschärfung sofort neu bewerten. Der Fehlschlag einer freigegebenen Reparatur nach [P8.66](#p866--kontrollierte-selbstheilung) löst sofort die Eskalation aus. Dringliche Maßnahmen aus [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) und [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko) niemals auf eine Erinnerung verschieben.

Entwarnung nach [P8.60](#p860--wiederherstellung-und-automatische-entwarnung). Telegram bleibt zurückgestellt, Anrufe sind zum Start nicht vorgesehen. Die Kundenmeldungen nach [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) und [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall) behalten eigene Fristen. Der spätere Grok-Bot kann Ereignisse auswerten, ohne den Direktweg zu steuern.

---

## P8.119 · Externe Alarmierung und SMS-Guthaben

**BESCHLOSSEN (Konzept)** · [DEC-P8-119-001](../decisions/REGISTER.md#dec-p8-119-001) · **PF-P8-119** · **GEPLANT**

HetrixTools Free ist der bevorzugte Prüfkandidat für externe Überwachung und SMS. Für den Einstieg sind 100 zusätzliche SMS-Credits für 10 USD als Planwert vorgesehen.

Gemäß [P8.49](#p849--unabhängige-außenüberwachung), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) und [P8.69](#p869--überwachung-der-überwachung) die Plattform, das Backend und eine Referenzwebsite extern prüfen sowie die Lebenszeichen der internen Überwachung kontrollieren. Die einzelnen Kundendomains bleiben lokal überwacht. Ein Referenzcheck deckt keine beliebige Einzelstörung ab. UptimeRobot bleibt Alternative. Ein zusätzlicher SMS-Anbieter entfällt nur, wenn der unabhängige Weg alle Anforderungen erfüllt.

**Prüfstand 01.01.2027, vor Bezug erneut prüfen.** Für Free mit 0 USD monatlicher Grundgebühr, 15 Uptime-Monitoren im Minutentakt und ohne monatlich enthaltene SMS kalkulieren. Je SMS und Empfängernummer einen Credit ansetzen, rechnerisch 0,10 USD. Zugekaufte Credits verfallen laut Anbieter nicht. Warnung bei höchstens 20 verbleibenden Credits aktivieren und Zustellung an das Kontopostfach prüfen. Ohne Guthaben entfallen SMS. Den E-Mail-Versand aufrechterhalten und die Lücke sichtbar eskalieren. Keine automatische Aufladung.

Beim kostenlosen Tarif spätestens alle 90 Tage am Anbieter-Dashboard anmelden. Ab Tag 60 nach dem letzten bestätigten Login an die manuelle Anmeldung erinnern. Eine API-Abfrage nicht als Login werten. Guthaben, letzte bestätigte Anmeldung und Warnstatus im Master Admin nachvollziehbar halten, bei fehlender Schnittstelle manuell nachweisen.

**Vor Produktion offen.** Tarif, Preis, deutsche Rufnummern, tatsächliche Zustellung, Schnittstellen, Ausfälle, Ruhezeiten, Lebenszeichen und die Übergabe rein lokal erkannter Vorfälle überprüfen. Für [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner) und [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) den kompletten Ablauf einschließlich Quittierung, Entwarnung und Abgleich nach Rückkehr des VPS nachweisen. Eine einheitliche Verzögerung oder regelmäßige Wiederholung allein belegt den benötigten Kanalwechsel nicht. Bei einer Lücke Alternative oder Ergänzung mit Kosten zur Entscheidung vorlegen. Keine Beschaffungsfreigabe.

Anbieterangaben zur Nachprüfung – [Tarif und Aktivität](https://hetrixtools.com/pricing/uptime-monitor/), [SMS-Guthaben](https://docs.hetrixtools.com/sms-credits/), [Guthabenwarnung](https://docs.hetrixtools.com/low-sms-credit-warnings/), [Verzögerung](https://docs.hetrixtools.com/alert-only-after-x-minutes-of-downtime/) und [Wiederholungen](https://docs.hetrixtools.com/repeated-alerts/).

---

## P8.120 · Erinnerungen bis zur Bestätigung kritischer Alarme

**BESCHLOSSEN (Konzept)** · [DEC-P8-120-001](../decisions/REGISTER.md#dec-p8-120-001) · **PF-P8-120** · **GEPLANT**

Bei einem unveränderten kritischen Vorfall erinnert das System den Owner bis zur Quittierung oder bestätigten Behebung. Die Zeitpunkte beziehen sich auf den ersten kritischen Alarm.

| Abstand zum Erstalarm | Kanäle als konfigurierbarer Startwert |
| --- | --- |
| Sofort | E-Mail und SMS nach [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner) |
| Nach 5 Minuten | SMS |
| Nach 15 Minuten | E-Mail und SMS |
| Nach 30 Minuten | SMS |
| Danach stündlich | E-Mail, solange der Vorfall offen und unquittiert ist |

Die erste Zeile ist derselbe Alarm wie in [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner). Für eine Nummer kosten vier SMS bei 0,10 USD rechnerisch 0,40 USD. Weitere Empfänger oder eine Entwarnungs-SMS können zusätzliche Credits verbrauchen.

**Quittiert** bedeutet, dass der Owner die Meldung zur Kenntnis genommen hat. Nur die persönlichen Erinnerungen für diesen unveränderten Vorfall enden. Überwachung, Störungsstatus, notwendige Maßnahmen und die Kundenkommunikation laufen weiter. Eine Verschärfung sofort melden. **Behoben** setzt die technische Bestätigung nach [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) voraus. Dann Erinnerungen beenden und automatisch entwarnen, auch nach einer Quittierung. Laufende Erinnerungen nach Wiederanlauf abgleichen. Der Grok-Bot startet keine eigene Erinnerungskette.

---

## P8.121 · Messbeginn und Bericht beim vollständigen Wiederanlauf

**BESCHLOSSEN (Konzept)** · [DEC-P8-121-001](../decisions/REGISTER.md#dec-p8-121-001) · **PF-P8-121** · **GEPLANT**

Bei vollständigem Ausfall laufen die internen Wiederherstellungsziele gemeinsam ab dem belegten Ausfallbeginn. Fehlt der Beleg, zählt die technische Ausfallbestätigung.

Die Ziele aus [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf) bleiben bei **2 Stunden** für öffentliche Kundenwebsites, **4 Stunden** für die MAGICKS-Plattform und **8 Stunden** für das vollständige System. Weder addieren noch nach einem Teilerfolg neu starten. Maßgeblich ist je Stufe die geprüfte Wiederverfügbarkeit. Bereitstellung des Ersatzsystems, Wartezeiten und ausstehende Owner-Freigaben zählen mit und werden gesondert ausgewiesen. Eine spätere Quittierung verschiebt den Beginn nicht.

**Beispiel.** Der Ausfall ist ab 08:10 Uhr belegt und wird um 08:25 Uhr bestätigt. Die Zielzeiten sind 10:10, 12:10 und 16:10 Uhr. Ohne früheren Beleg sind es 10:25, 12:25 und 16:25 Uhr.

Bei drohender Überschreitung früh warnen. Nach jedem vollständigen Ausfall Beginn und Beleg, Erkennung, Teilziele, Ist-Zeiten, Wartezeiten, Ursachen, Auswirkungen, Datenstand und Verbesserungen dokumentieren. [P8.29](#p829--datenverlust-und-sicherungsziele) bewertet den Datenverlust getrennt. Es handelt sich um interne Ziele ohne SLA-Zusage. Der spätere Grok-Bot darf beobachten, den Bericht vorbereiten und Empfehlungen geben. Daraus entsteht keine Befugnis zur produktiven Wiederherstellung.

---

## P8.122 · Regelmäßige Wiederherstellungsproben

**BESCHLOSSEN (Konzept)** · [DEC-P8-122-001](../decisions/REGISTER.md#dec-p8-122-001) · **PF-P8-122** · **GEPLANT**

Täglich die Integrität der Sicherungen automatisch prüfen, monatlich ausgewählte Projekte wiederherstellen und halbjährlich einen vollständigen Wiederanlauf isoliert simulieren.

Eine vollständige Probe ist auch vor Produktionsbeginn und zusätzlich nach wesentlichen Infrastrukturänderungen vorgesehen. Die Sicherungsintervalle aus [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle) und die laufende Prüfung kritischer Dateien aus [P8.29](#p829--datenverlust-und-sicherungsziele) gelten unverändert.

1. Vorübergehend eine getrennte Umgebung bereitstellen. Zugriff auf Notfallanleitung, Zugänge und Schlüssel auch ohne produktiven VPS und Master Admin prüfen. Kein dauerhaft bezahlter zweiter VPS. Kostenpflichtige Ressourcen brauchen vorherige Owner-Freigabe.
2. Den Wiederanlauf aus der unabhängigen externen Sicherung anhand des vorgesehenen Notfallwegs erproben. Datenbank, Konfiguration, Websites, Medien, Versionen und Zuordnung je Mandant überprüfen. Abgelaufene Zugriffe und gelöschte Inhalte dürfen nicht wieder aufleben.
3. Ausgehenden Verkehr aus der Testumgebung sperren. Externe Wirkungen simulieren. Kein produktiver DNS-Wechsel, kein Versand, keine Zahlungen oder echten Kundenaktionen. Testdaten und Zugriffe je Mandant isolieren.
4. Zeiten nach [P8.121](#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) und Datenstand nach [P8.29](#p829--datenverlust-und-sicherungsziele) auswerten. Ergebnisse, Abweichungen und Folgemaßnahmen im Master Admin festhalten, Mängel nachprüfen und Umgebung samt Testkopien kontrolliert entfernen. Der spätere Grok-Bot kann Berichte analysieren.

Alle Proben sind **GEPLANT**. Eine bestandene Integritätsprüfung allein belegt keinen erfolgreichen Wiederanlauf.

---

## P8.123 · Einfache Eskalation bei unzustellbaren Kontaktanfragen

**BESCHLOSSEN (Konzept)** · [DEC-P8-123-001](../decisions/REGISTER.md#dec-p8-123-001) · **PF-P8-123** · **GEPLANT**

Bei dauerhaften Zustellfehlern sofort informieren und vor Fristablauf genau eine letzte Warnung senden, falls die Anfrage noch offen ist. Ohne bestätigte Übergabe am Fristende Text und Anhänge löschen.

Die Frist aus [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes) läuft ab Eingang, als Startwert höchstens 72 Stunden. Bei eindeutig vorübergehendem Fehler kontrolliert im verbleibenden Fenster wiederholen. Bei unklarem Ausgang zuerst den Status klären. Keine blinde Wiederholung, parallele Zustellung oder neue Frist. Die verifizierte Ersatzadresse aus [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse) ist nur bei bestätigtem Fehlschlag, ausdrücklicher Freigabe und noch verfügbarer Nachricht zulässig.

Bei dauerhaftem Fehler das Unternehmen sofort über Portal und Vertragskontakt informieren. Der Vertragskontakt erhält dadurch keinen Nachrichteninhalt. Vor Ablauf bei weiterhin offenem Vorgang einmal abschließend warnen. Bei wiederkehrenden Problemen automatisch an den Master Admin eskalieren. Der genaue Vorlauf der letzten Warnung ist noch festzulegen. Keine zusätzliche Warnserie.

- Bei rechtzeitig bestätigter Übergabe an den Maildienst für das Unternehmen den Text sofort löschen. Erst diese Bestätigung startet die geschützte Abruffrist von sieben Tagen für Anhänge gemäß [P8.43](#p843--abruf-und-löschung-der-anhänge). Die Besucherbestätigung aus [P8.39](#p839--eingangsbestätigung-für-besucher) hat darauf keinen Einfluss.
- Bei Fristende auch bei unklarem Ausgang Text und Anhänge löschen. Nur den erforderlichen technischen Status ohne Inhalt behalten. Späte Rückmeldungen zum Vorgang abgleichen, Fehler gemäß [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse) melden und den Kundenstatus aktualisieren. Kein erneuter Versand, keine neue Abruffrist, keine Wiederherstellung aus Sicherungen oder Rekonstruktion durch KI.

**Grundsatz für alle Phasen.** MAGICKS übernimmt die Komplexität. Vor jeder neuen Funktion prüfen, ob sie notwendig ist, ob bestehende Funktionen sie abdecken, welchen tatsächlichen Nutzen sie bringt und ob es einfacher geht. Schutzregeln und notwendige Freigaben bleiben erhalten.

---

## P8.124 · Geschützter Wechsel des Hauptbenutzers je Website

**BESCHLOSSEN (Konzept)** · [DEC-P8-124-001](../decisions/REGISTER.md#dec-p8-124-001) · **PF-P8-124** · **GEPLANT**

Der Wechsel des Hauptbenutzers gilt je Website. Er verlangt eine starke erneute Bestätigung, die Annahme durch den Nachfolger und eine widerrufbare Wartezeit von 24 Stunden.

1. Der aktuelle Hauptbenutzer wählt die Website und den konkreten Nachfolger. Wirkung und Empfänger eindeutig anzeigen. Den Wechsel mit einem bereits eingerichteten starken Verfahren erneut bestätigen und an genau diese Angaben binden. Eine offene Sitzung, ein E-Mail-Code oder eine Nachricht an MIA allein genügt nicht.
2. Die vorgesehene Person einladen und die Annahme über ihr geprüftes Konto verlangen. Den bisherigen Hauptbenutzer über seine bisherige E-Mail-Adresse informieren. Die Übergabe bleibt während der 24 Stunden ausstehend und kann vor Vollzug abgebrochen werden. Bis dahin erhält die eingeladene Person keine neuen Hauptbenutzerrechte.
3. Unmittelbar nach Änderungen an E-Mail oder Sicherheitsverfahren keine Übergabe zulassen. Fehlender Faktor, verlorener Zugriff oder verdächtiger Vorgang führen zur gesonderten Prüfung der Identität und der Vertretungsbefugnis für das Unternehmen. Kein automatischer Ersatzweg über ein neues Postfach oder einen frisch eingerichteten Schlüssel.
4. Vor Vollzug Frist, Annahme, Widerruf, Berechtigung und unveränderte Zielperson erneut prüfen. Genau einen Hauptbenutzer je Website sicherstellen. Bisherige Hauptbenutzerrechte auch in offenen Sitzungen entziehen, beide Seiten informieren und den Verlauf ohne Geheimnisse protokollieren.

Andere Websites, Vertragspartei, Inhalte und Domaininhaberschaft bleiben unverändert. Ein rechtlicher Vertrags- oder Inhaberwechsel ist gesondert zu prüfen. Private MIA-Chats und private Anhänge gehen nicht auf die neue Person über. Gemeinsame Aufträge bleiben nach [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) und [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) erhalten. Für einen vollständigen Zugangsentzug gelten [P8.103](#p8103--benutzer-ersetzen-oder-entfernen) und [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs). Keine Stellvertreterrollen.

**Eigener Workstream [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit).** Er vertieft [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), einschließlich Zwei-Faktor-Authentifizierung, Wiederherstellung, Beginn der Wartezeit und Schutz nach kürzlichen Änderungen. Der Workstream wird separat geplant. [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer) und die einfachen Befugnisse aus [P8.101](#p8101--einfache-benutzerverwaltung-je-website) gelten weiter.

---

## Zuordnung Register und geplante Prüffälle

Jeder Abschnitt ist mit einem Registereintrag und einem geplanten Prüffall verknüpft. Die Beispiele beschreiben erwartetes Verhalten; es wurden weder Produkte getestet noch Kundenvorgänge ausgeführt.

| Abschnitt | Register | Prüffall | Status | Bezug | Situation und erwartetes Verhalten |
| --- | --- | --- | --- | --- | --- |
| P8.1 | [DEC-P8-1-001](../decisions/REGISTER.md#dec-p8-1-001) | **PF-P8-01** | **GEPLANT** | [DEC-P0-001](../decisions/REGISTER.md#dec-p0-001), [P7A.9.22](P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers), [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) | Der bestehende SYNQDRIVE-Server trägt denselben Tarifnamen. Nur ein separates MAGICKS-System kommt infrage. Ungeklärte Isolation verhindert die Betriebsfreigabe. Ein Engpass löst eine Empfehlung ohne automatische Bestellung aus. |
| P8.2 | [DEC-P8-2-001](../decisions/REGISTER.md#dec-p8-2-001) | **PF-P8-02** | **GEPLANT** | [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf), [P7A.9.22](P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers) | Zwei Projekte und zwei gleichzeitige Erstellungsaufträge. Das zweite wartet bei einem Slot. Eine fremde Domain, Datei oder Datenbank bleibt unzugänglich. QA und Vorschau bleiben getrennt. |
| P8.3 | [DEC-P8-3-001](../decisions/REGISTER.md#dec-p8-3-001) | **PF-P8-03** | **GEPLANT** | [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe)–[P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen) | Nach einem kritischen Fehler beim Umschalten wird die letzte intakte Version wiederhergestellt. Beim Erstversuch ohne Vorgänger gibt es keine Miete. Zwei identische spätere Erfolgsmeldungen starten zusammen nur eine Mietperiode. |
| P8.4 | [DEC-P8-4-001](../decisions/REGISTER.md#dec-p8-4-001) | **PF-P8-04** | **GEPLANT** | [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung), [DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002), [DEC-GEM-003](../decisions/REGISTER.md#dec-gem-003) | MIA prüft eine Wunschdomain. Die Abfrage löst weder eine Reservierung noch einen Kauf aus. Vor der Bestellung ändert sich der Preis. Erneut bestätigen lassen, keine Bestellung oder Website-Miete durch die Zahlungsmittelprüfung. |
| P8.5 | [DEC-P8-5-001](../decisions/REGISTER.md#dec-p8-5-001) | **PF-P8-05** | **GEPLANT** | [P0B.1](../foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien), [P8.6](#p86--anbieterauswahl-je-domainendung) | Beide Startanbieter sind in der Planung vorhanden. Ein bestehender Bestand bleibt beim zuständigen Registrar, selbst wenn der andere Anbieter günstiger wäre. |
| P8.6 | [DEC-P8-6-001](../decisions/REGISTER.md#dec-p8-6-001) | **PF-P8-06** | **GEPLANT** | [P8.4](#p84--schlankes-magicks-domain-gateway), [P8.5](#p85--zwei-direkt-eingeplante-anbieter), [P7A.13.5](P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme) | Vor Versand darf bei bestätigtem Ausfall ein erlaubter Ersatzweg greifen. Nach unklarer Antwort auf einen versandten .com-Auftrag beim zuständigen Anbieter abgleichen. Keine zweite Bestellung, keine automatische Portierung. |
| P8.7 | [DEC-P8-7-001](../decisions/REGISTER.md#dec-p8-7-001) | **PF-P8-07** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit), [MASTERPLAN P10](../MASTERPLAN.md#p10--master-admin--kundenportal-planung) | Der Owner sucht einen Namen über mehrere Endungen. Freie, belegte und ungeklärte Ergebnisse sowie interne Einkaufspreise und Vorschläge bleiben unterscheidbar. Keine Registrierung und keine Preisgabe interner Daten gegenüber Kunden. |
| P8.8 | [DEC-P8-8-001](../decisions/REGISTER.md#dec-p8-8-001) | **PF-P8-08** | **GEPLANT** | [P2.1](P2-Pricebook.md#p21--tarifstruktur-und-abrechnungseinheit), [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung) | Eine weitere reguläre Endung außerhalb der festen Liste kostet im Beispiel 5 € im ersten und 22 € im Folgejahr. Die Aufnahme als Inklusivdomain scheitert bei ONE am Folgepreis. Bei PRO passt sie unter sonst gleichen Voraussetzungen. |
| P8.9 | [DEC-P8-9-001](../decisions/REGISTER.md#dec-p8-9-001) | **PF-P8-09** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.8](#p88--inklusivdomain-und-dynamische-preisgrenzen) | Eine reguläre .com kostet beim zugelassenen Ersatzanbieter beispielhaft 15,50 €. Für die enthaltene ONE-Standarddomain entsteht daraus keine automatische Nachforderung. Separaten Premiumfall prüfen. |
| P8.10 | [DEC-P8-10-001](../decisions/REGISTER.md#dec-p8-10-001) | **PF-P8-10** | **GEPLANT** | [P2.5](P2-Pricebook.md#p25--zusatzleistungen), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung) | 45 € abzüglich 15 € Budget ergeben bei 30 % Aufschlag 39,00 € für die aufpreispflichtige Hauptdomain. Ohne Zustimmung bleibt die Buchung aus. Ein regulärer Zusatzdomainpreis wird nicht auf dieses Beispiel addiert. |
| P8.11 | [DEC-P8-11-001](../decisions/REGISTER.md#dec-p8-11-001) | **PF-P8-11** | **GEPLANT** | [P2.3](P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge), [P2.10](P2-Pricebook.md#p210--wirtschaftlichkeit-und-wachstum), [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) | Bei ONE, 29,90 € Listenpreis, 15 € Jahresbudget und 10 € Ersterstellung bleiben unter den genannten Annahmen 0,17 €. Jahreskosten genau einmal zählen. Rabattbedingte Unterdeckung sichtbar lassen. |
| P8.12 | [DEC-P8-12-001](../decisions/REGISTER.md#dec-p8-12-001) | **PF-P8-12** | **GEPLANT** | [P1.6](P1-Produkt.md#p16--kündigung-oder-ablöse), [P1.7](P1-Produkt.md#p17--wiederherstellung), [P4.13](P4-Website-Engine.md#p413--ablöse-und-portabilität), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Eine mögliche spätere Ähnlichkeitsprüfung ist bis zur rechtlichen Klärung vorgemerkt. Ein Hinweis veranlasst höchstens eine menschliche Prüfung. Eigene Inhalte und Domain bleiben verfügbar. Keine automatische Sanktion oder Mindestlaufzeit. |
| P8.13 | [DEC-P8-13-001](../decisions/REGISTER.md#dec-p8-13-001) | **PF-P8-13** | **GEPLANT** | [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Ein Kunde möchte sein externes Mailangebot behalten und nur die Website verbinden. Ohne unterstützte API führt eine Anleitung durch die notwendigen Änderungen. Keine Portierung. Zuordnung, Mailwege und HTTPS werden geprüft. |
| P8.14 | [DEC-P8-14-001](../decisions/REGISTER.md#dec-p8-14-001) | **PF-P8-14** | **GEPLANT** | [P3.11](P3-Kundenreise.md#p311--domain-und-einrichtung), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) | Ein freiwilliger Transfer könnte bestehende Postfächer betreffen. Vor Versand klären, neu authentifizieren und bestätigen lassen. Kein Code im Chat oder Log. Keine Kündigung des Altvertrags, keine doppelte Berechnung einer enthaltenen Verlängerung. |
| P8.15 | [DEC-P8-15-001](../decisions/REGISTER.md#dec-p8-15-001) | **PF-P8-15** | **GEPLANT** | [P1.6](P1-Produkt.md#p16--kündigung-oder-ablöse), [P1.7](P1-Produkt.md#p17--wiederherstellung), [P5.19](P5-Aenderungen.md#p519--vertragspause), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Der Kunde kündigt die Website und möchte seine E-Mail behalten. Alle vier Domainoptionen mit Folgen anzeigen. Ohne Entscheidung erinnern und eskalieren. Keine kostenpflichtige Umbuchung. Die Pause bleibt ein eigener Vorgang. |
| P8.16 | [DEC-P8-16-001](../decisions/REGISTER.md#dec-p8-16-001) | **PF-P8-16** | **GEPLANT** | [P2.1](P2-Pricebook.md#p21--tarifstruktur-und-abrechnungseinheit), [P2.5](P2-Pricebook.md#p25--zusatzleistungen), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.10](#p810--sonderendungen-premiumangebote-und-aufschlag) | Eine enthaltene und zwei reguläre Zusatzdomains ergeben zusammen 79,80 € netto jährliche Zusatzkosten. Eine unabhängige Standardverwaltung kostet 79,90 € pro Jahr. Die Website-Miete im Monatsmodell bleibt separat monatlich. Ausgehender Transfer ohne MAGICKS-Gebühr. |
| P8.17 | [DEC-P8-17-001](../decisions/REGISTER.md#dec-p8-17-001) | **PF-P8-17** | **GEPLANT** | [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende), [P8.15](#p815--kundenwahl-bei-kündigung-der-website), [P8.16](#p816--endgültige-domain-startpreise-und-zahlungsrhythmus) | Januar bezahlt, Website-Ende im März. Die gebundene Zusatzdomain bleibt bis Periodenende verfügbar, ihre Verlängerung ist abgeschaltet. Kein neuer Preis ohne Wahl. Separat abgeschlossene Verträge bleiben unverändert. |
| P8.18 | [DEC-P8-18-001](../decisions/REGISTER.md#dec-p8-18-001) | **PF-P8-18** | **GEPLANT** | [P8.15](#p815--kundenwahl-bei-kündigung-der-website), [P8.16](#p816--endgültige-domain-startpreise-und-zahlungsrhythmus), [P8.17](#p817--bezahlte-restlaufzeit-und-kündigung) | Aktives PRO verlängert die enthaltene Domain automatisch. Die zweite Domain folgt der bestätigten Jahresvereinbarung. Bei gekündigter Bindung gilt die fristgerechte Warnkette. Ohne neue Wahl keine kostenpflichtige Fortführung. |
| P8.19 | [DEC-P8-19-001](../decisions/REGISTER.md#dec-p8-19-001) | **PF-P8-19** | **GEPLANT** | [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit), [P8.6](#p86--anbieterauswahl-je-domainendung) | Der Anbieter antwortet nach Verlängerungsauftrag nicht eindeutig. Vorfall kritisch eskalieren und abgleichen. Kein Blindversuch beim zweiten Anbieter. Bestätigten Erfolg dokumentieren. Kein MAGICKS-Fehleraufschlag. |
| P8.20 | [DEC-P8-20-001](../decisions/REGISTER.md#dec-p8-20-001) | **PF-P8-20** | **GEPLANT** | [P0B.13](../foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung), [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) | 80 € Guthaben, 95 € fällige Verlängerungen und 10 € noch unberücksichtigte Reservierungen ergeben −25 € vor Puffer. Warnung ohne Auto-Aufladung. Nach manueller Aufladung nur den eigentlichen Verbrauch als Domainaufwand zählen. |
| P8.21 | [DEC-P8-21-001](../decisions/REGISTER.md#dec-p8-21-001) | **PF-P8-21** | **GEPLANT** | [P8.18](#p818--reguläre-verlängerung-oder-drohender-domainverlust), [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P8.20](#p820--bedarfsgerechte-guthabenüberwachung), [P11/P11B im Masterplan](../MASTERPLAN.md#phasenfolge-planung-nicht-freigegeben) | Bei fehlgeschlagener Abbuchung kann eine enthaltene Domain nach den Kulanzregeln geschützt werden. Eine Zusatzdomain ohne erfolgreiche Vorauszahlung löst keinen regulären Verlängerungskauf aus. Frist vor Eskalation beachten. |
| P8.22 | [DEC-P8-22-001](../decisions/REGISTER.md#dec-p8-22-001) | **PF-P8-22** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit), [P8.13](#p813--bestehende-domain-ohne-transfer-verbinden) | Eine DNS-Änderung könnte Mail stören. Auswirkungen anzeigen, Berechtigung und erneute Identitätsbestätigung prüfen. Vorherigen Stand und kontrollierte Rücknahme nachvollziehbar halten. |
| P8.23 | [DEC-P8-23-001](../decisions/REGISTER.md#dec-p8-23-001) | **PF-P8-23** | **GEPLANT** | [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe), [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand) | Eine Kundendomain liefert Inhalte, HTTPS ist aber ungültig. Keine erfolgreiche Erstveröffentlichung und kein Mietbeginn. Erneuerungsfehler werden sichtbar. Erst der verifizierte Erfolg startet die Miete einmalig. |
| P8.24 | [DEC-P8-24-001](../decisions/REGISTER.md#dec-p8-24-001) | **PF-P8-24** | **GEPLANT** | [P0B.1](../foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien), [MASTERPLAN P10](../MASTERPLAN.md#p10--master-admin--kundenportal-planung) | Viele Fehler mit derselben Ursache bündeln. Beim Komplettausfall des einzigen VPS die geplante Außenalarmierung nach P8.49 und P8.50 unabhängig vom lokalen System prüfen. Keine aktivierte Grafana Cloud und keine zugesicherte Meldung aus dem ausgefallenen System. |
| P8.25 | [DEC-P8-25-001](../decisions/REGISTER.md#dec-p8-25-001) | **PF-P8-25** | **GEPLANT** | [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) | Ein einzelnes Projekt aus einem Sicherungsstand wiederherstellen. Keine anderen Mandanten verändern. Aktuelle operative Daten und getroffene Schutzentscheidungen bewahren bzw. vor Freigabe abgleichen. |
| P8.26 | [DEC-P8-26-001](../decisions/REGISTER.md#dec-p8-26-001) | **PF-P8-26** | **GEPLANT** | [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau), [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung) | Der Originalserver und das Portal fehlen. Zugriff auf getrenntes Backup und notwendige Schlüssel ist über die Notfallvorsorge geplant. Beschaffung, tatsächlicher Zugriff und Wiederherstellung sind noch nicht nachgewiesen. |
| P8.27 | [DEC-P8-27-001](../decisions/REGISTER.md#dec-p8-27-001) | **PF-P8-27** | **GEPLANT** | [P1.7](P1-Produkt.md#p17--wiederherstellung), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Die aktive Historie von ONE ist abgelaufen. Ein älterer technischer Sicherungsstand erzeugt keine zusätzliche Kundenhistorie. Monatliche Wiederherstellungsproben und die 90 Tage nach Vertragsende getrennt prüfen. |
| P8.28 | [DEC-P8-28-001](../decisions/REGISTER.md#dec-p8-28-001) | **PF-P8-28** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.24](#p824--überwachung-und-alarmierung), [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle) | Komplettausfall ohne Zugriff auf den Master Admin. Wiederaufbau aus externem Stand, Abgleich offener Zahlungen und Domainaufträge, Web-, DNS- und HTTPS-Prüfung sowie Freigabe nachvollziehen. Ziele 2/4/8 Stunden einzeln auswerten, noch kein Ergebnis behaupten. |
| P8.29 | [DEC-P8-29-001](../decisions/REGISTER.md#dec-p8-29-001) | **PF-P8-29** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle), [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf) | Nur 29 von 30 Bildern sind extern gesichert. Für Bild 30 fehlt die Bestätigung. Verlust des VPS mit älterem Datenbankstand simulieren und die korrekte Zuordnung jedes bestätigten Bildes sowie die Wiederherstellung der Live-Fassung prüfen. |
| P8.30 | [DEC-P8-30-001](../decisions/REGISTER.md#dec-p8-30-001) | **PF-P8-30** | **GEPLANT** | [P8.24](#p824--überwachung-und-alarmierung), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.33](#p833--rückkehr-in-den-normalbetrieb) | Bei unerreichbarem Speicher bleiben Live-Seiten online. Ein neuer Upload ist vorläufig und blockiert die betroffene Veröffentlichung. Nach Neustart und Wiederkehr des Speichers fehlen weder Aufträge noch entstehen Duplikate. |
| P8.31 | [DEC-P8-31-001](../decisions/REGISTER.md#dec-p8-31-001) | **PF-P8-31** | **GEPLANT** | [P8.24](#p824--überwachung-und-alarmierung), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.30](#p830--ausfall-des-externen-sicherungsziels) | Zehn Minuten Rückstand bestehen bereits vor der Störung. Sechs Minuten später beträgt der Rückstand 16 Minuten. Prüfen, dass die kritische Warnung erfolgt und kein zusätzlicher Anbieter automatisch gebucht wird. |
| P8.32 | [DEC-P8-32-001](../decisions/REGISTER.md#dec-p8-32-001) | **PF-P8-32** | **GEPLANT** | [P8.18](#p818--reguläre-verlängerung-oder-drohender-domainverlust), [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko) | Bei kritischem Rückstand kann MIA eine Domain prüfen, aber nicht bestellen. Eine fällige Verlängerung wird separat eskaliert. Eingehende Zahlung nach Abgleich genau einmal zuordnen. Systemstatus und offene Aufträge sind im Master Admin sichtbar. |
| P8.33 | [DEC-P8-33-001](../decisions/REGISTER.md#dec-p8-33-001) | **PF-P8-33** | **GEPLANT** | [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.32](#p832--funktionen-im-kritischen-notbetrieb) | Der Speicher ist wieder erreichbar, ein Domainauftrag bleibt ungeklärt. Nur betroffene Funktionen bleiben gesperrt. In einem zweiten Fall mit vollständigen Nachweisen erfolgt die automatische Rückkehr mit Nachricht an den Owner. |
| P8.34 | [DEC-P8-34-001](../decisions/REGISTER.md#dec-p8-34-001) | **PF-P8-34** | **GEPLANT** | [P8.24](#p824--überwachung-und-alarmierung), [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.32](#p832--funktionen-im-kritischen-notbetrieb), [P8.33](#p833--rückkehr-in-den-normalbetrieb) | Ein interner Fehler ohne Auswirkung erzeugt keine allgemeine Mail. Eine Verzögerung erscheint beim Upload. Zwei Warnungen zur gleichen längeren Störung ergeben je betroffenem Kunden eine passende Meldung und später eine Entwarnung. |
| P8.35 | [DEC-P8-35-001](../decisions/REGISTER.md#dec-p8-35-001) | **PF-P8-35** | **GEPLANT** | [P8.32](#p832--funktionen-im-kritischen-notbetrieb), [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Speicherung schlägt fehl. Der Besucher sieht einen Fehler und verfügbare Alternativen. Bei späterer unklarer Mailantwort erfolgt kein Blindversand. Ein eindeutiger Fehler erlaubt die kontrollierte Wiederholung derselben Anfrage. |
| P8.36 | [DEC-P8-36-001](../decisions/REGISTER.md#dec-p8-36-001) | **PF-P8-36** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.40](#p840--versanddomain-und-antwortadressen), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Bei bestätigtem Fehlschlag und vorhandener Anfrage einmal an die freigegebene Ersatzadresse ausweichen. Ohne Freigabe nur benachrichtigen. Eine verspätete Fehlermeldung nach Löschung stellt keinen gelöschten Text wieder her. |
| P8.37 | [DEC-P8-37-001](../decisions/REGISTER.md#dec-p8-37-001) | **PF-P8-37** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.39](#p839--eingangsbestätigung-für-besucher), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Eine Bestätigung an den Besucher löscht den Text nicht. Ein erfolgloser Versuch in Stunde 71 verschiebt das Fristende nicht. Warnungen, fristgerechte Löschung und die sofortige Textlöschung bei erfolgreicher Übergabe getrennt prüfen. |
| P8.38 | [DEC-P8-38-001](../decisions/REGISTER.md#dec-p8-38-001) | **PF-P8-38** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.39](#p839--eingangsbestätigung-für-besucher), [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Normale Einsendung ohne Zusatzprüfung ermöglichen. Wiederholungen und auffällige Häufungen erkennen. Bei Blockade keine Mail auslösen. Schätzung der vermiedenen Kosten getrennt von tatsächlichen Einnahmen ausweisen. |
| P8.39 | [DEC-P8-39-001](../decisions/REGISTER.md#dec-p8-39-001) | **PF-P8-39** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.38](#p838--mehrstufiger-schutz-vor-formularmissbrauch), [P8.40](#p840--versanddomain-und-antwortadressen), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Zwei Formulare mit unterschiedlichen Einstellungen prüfen. Nur die aktive Variante verschickt nach erfolgreicher Annahme eine passend gestaltete Mail in der Website-Sprache. Ein Speicherfehler erzeugt keine positive Bestätigung. |
| P8.40 | [DEC-P8-40-001](../decisions/REGISTER.md#dec-p8-40-001) | **PF-P8-40** | **GEPLANT** | [P8.22](#p822--dns-verwaltung-im-kundenportal), [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.39](#p839--eingangsbestätigung-für-besucher), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Ohne Mail-Paket zentral senden. Die Antwort der Firma geht zum Besucher und dessen Antwort auf die Bestätigung zur Firma. Eine ungeprüfte Kundendomain darf nicht als Absender verwendet werden. |
| P8.41 | [DEC-P8-41-001](../decisions/REGISTER.md#dec-p8-41-001) | **PF-P8-41** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.38](#p838--mehrstufiger-schutz-vor-formularmissbrauch), [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Deaktiviertes Formular weist Anhänge zurück. Bei aktivierter Funktion eine freigegebene, eine ungeprüfte und eine abgelehnte Datei vergleichen. Nur die freigegebene Datei ist für Berechtigte abrufbar. Bildkontingent bleibt unverändert. |
| P8.42 | [DEC-P8-42-001](../decisions/REGISTER.md#dec-p8-42-001) | **PF-P8-42** | **GEPLANT** | [P8.38](#p838--mehrstufiger-schutz-vor-formularmissbrauch), [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P2.2](P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen) | Alle drei Paketgrenzen genau erreichen und jeweils eine Grenze einzeln überschreiten. ONE lehnt zwei Dateien mit zusammen 11 MB sowie vier Dateien mit zusammen 8 MB aus unterschiedlichen Gründen ab. Keinen Aufpreis für die enthaltene Funktion ausweisen. |
| P8.43 | [DEC-P8-43-001](../decisions/REGISTER.md#dec-p8-43-001) | **PF-P8-43** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Eingang Freitag 17 Uhr, Übergabe Montag 9 Uhr. Text sofort löschen, Datei bis zum folgenden Montag 9 Uhr abrufbar halten. Vorzeitige Löschung sperrt den Link sofort. Bei endgültigem Fehlschlag ohne Übergabe spätestens am ersten Montag um 17 Uhr löschen. Beispiel ohne Zeitumstellung. |
| P8.44 | [DEC-P8-44-001](../decisions/REGISTER.md#dec-p8-44-001) | **PF-P8-44** | **GEPLANT** | [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail) | Eine weitergeleitete Anfrage mit zulässiger Ersatzadresse öffnen. Ein Fremdprojekt erhält keinen Zugriff. Der Code geht nur an den tatsächlich verwendeten Empfänger. Wiederverwendung des Codes, Zugriff nach Löschung und Verlängerung der Frist ausschließen. Berechtigten Direktabruf prüfen. |
| P8.45 | [DEC-P8-45-001](../decisions/REGISTER.md#dec-p8-45-001) | **PF-P8-45** | **GEPLANT** | [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage), [P8.46](#p846--fehler-bei-einzelnen-anhängen), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | An einem auf Bilder begrenzten Formular ein Bild, ein PDF und ein Archiv vergleichen. Word und Excel bleiben ohne zusätzliche Freigabe gesperrt. Die lokale Auswahl kann die globale Sperre nicht aufheben. |
| P8.46 | [DEC-P8-46-001](../decisions/REGISTER.md#dec-p8-46-001) | **PF-P8-46** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.41](#p841--optionale-anhänge-im-kontaktformular), [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage), [P8.45](#p845--zulässige-dateiformate-je-formular), [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) | Vier von fünf Dateien im BUSINESS-Formular sind gültig und die Gesamtgröße liegt im Limit. Bei der fünften Datei einen Fehler melden. Text und vier Dateien bleiben erhalten. Ersatz prüfen oder erst nach Bestätigung ohne die fünfte Datei senden. |
| P8.47 | [DEC-P8-47-001](../decisions/REGISTER.md#dec-p8-47-001) | **PF-P8-47** | **GEPLANT** | [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P8.46](#p846--fehler-bei-einzelnen-anhängen), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Bewusst entfernte Datei sofort löschen. Nach 59 Minuten Inaktivität ist eine weitere Datei noch vorhanden. Nach 60 Minuten ohne Aktivität wird sie bereinigt. Eine zuvor angenommene Anfrage bleibt von diesem Lauf unberührt. Keine reguläre Sicherung der ungesendeten Dateien. |
| P8.48 | [DEC-P8-48-001](../decisions/REGISTER.md#dec-p8-48-001) | **PF-P8-48** | **GEPLANT** | [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.42](#p842--inklusivumfang-und-grenzen-pro-anfrage), [P8.46](#p846--fehler-bei-einzelnen-anhängen), [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads), [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) | Viele für sich zulässige Anfragen erzeugen eine Warnung. Bei kritischem Speicherstand pausieren neue Anhänge. Eine Textanfrage kann bei erfolgreicher Speicherung weiter eingehen. Keine automatische Zusatzbelastung und keine vorzeitige Löschung bereits angenommener Dateien. |
| P8.49 | [DEC-P8-49-001](../decisions/REGISTER.md#dec-p8-49-001) | **PF-P8-49** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.24](#p824--überwachung-und-alarmierung), [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) | Der gemeinsame VPS samt Master Admin fällt aus. Externe Prüfpunkte erkennen den Ausfall und alarmieren ohne Rückruf an das ausgefallene Backend. Separat eine einzelne fehlerhafte Kundendomain bei intakter Referenz betrachten. |
| P8.50 | [DEC-P8-50-001](../decisions/REGISTER.md#dec-p8-50-001) | **PF-P8-50** | **GEPLANT** | [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P8.24](#p824--überwachung-und-alarmierung), [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko), [P8.49](#p849--unabhängige-außenüberwachung), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen) | Während der Ruhezeit fallen VPS und KI aus. Einen gebündelten kritischen Direktalarm über den unabhängigen Weg vorsehen. Sofort E-Mail und SMS gemäß [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner) prüfen. Bei ausbleibender Quittierung erneut melden und nach bestätigter Behebung entwarnen. Telegram bleibt zurückgestellt. |
| P8.51 | [DEC-P8-51-001](../decisions/REGISTER.md#dec-p8-51-001) | **PF-P8-51** | **GEPLANT** | [P8.34](#p834--kundeninformation-bei-störungen), [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall), [P8.54](#p854--flexible-wartungsplanung), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) | Bei Bestätigung um 10:30 Uhr und belegtem Beginn um 10:01 Uhr einmal sofort mailen, erstes Update um 11:01 Uhr. Ohne belegten Beginn Portal um 10:35 Uhr, Mail um 10:45 Uhr, Updates ab 11:30 Uhr und 13:30 Uhr. Bei wiederholten Signalen keine Doppelmail. Bei bestätigter Behebung Folgemeldungen stoppen. |
| P8.52 | [DEC-P8-52-001](../decisions/REGISTER.md#dec-p8-52-001) | **PF-P8-52** | **GEPLANT** | [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.34](#p834--kundeninformation-bei-störungen), [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten), [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb) | Ein Ausfall tritt vor der ersten Mail ein. Die externe Zustellung erreicht ausschließlich betroffene Kunden mit aktueller Adresse. Beim Wiederanlauf trifft dasselbe Signal erneut ein. Versandstände abgleichen, eine bereits versendete Meldung nicht wiederholen und genau einmal entwarnen. |
| P8.53 | [DEC-P8-53-001](../decisions/REGISTER.md#dec-p8-53-001) | **PF-P8-53** | **GEPLANT** | [P8.24](#p824--überwachung-und-alarmierung), [P8.49](#p849--unabhängige-außenüberwachung), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall), [P8.54](#p854--flexible-wartungsplanung), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.57](#p857--betriebszustände-und-teilstörungen), [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer) | Bei ausgefallenem Portal die unabhängige Statusseite prüfen. Öffentliche Angaben erlauben keinen Rückschluss auf einzelne Kunden. Ein angemeldeter Kunde sieht nur eigene freigegebene Projekte. Im Master Admin lässt sich eine Wartungsankündigung verwalten. |
| P8.54 | [DEC-P8-54-001](../decisions/REGISTER.md#dec-p8-54-001) | **PF-P8-54** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.57](#p857--betriebszustände-und-teilstörungen) | Eine angekündigte Wartung betrifft nur einen Dienst. Ein anderer Dienst fällt aus und muss unabhängig alarmieren. Überschreitet die Wartung ihr Ende, startet der Störungsprozess. Die Historie zeigt geplante und tatsächliche Dauer separat. |
| P8.55 | [DEC-P8-55-001](../decisions/REGISTER.md#dec-p8-55-001) | **PF-P8-55** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.54](#p854--flexible-wartungsplanung), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.57](#p857--betriebszustände-und-teilstörungen) | Die gemessene Verfügbarkeit liegt unter 99,9 %. Master Admin erkennt die Abweichung und das Portal zeigt den Messwert. Daraus allein werden weder eine vertragliche Zusage noch eine automatische Gutschrift erzeugt. |
| P8.56 | [DEC-P8-56-001](../decisions/REGISTER.md#dec-p8-56-001) | **PF-P8-56** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.53](#p853--öffentliche-statusseite-und-private-betriebsansichten), [P8.54](#p854--flexible-wartungsplanung), [P8.55](#p855--internes-verfügbarkeitsziel-für-kundenwebsites), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) | Zwei belegte Ausfallstunden bei ansonsten lückenlosem Betrieb ergeben über 30 Tage rund 99,72 % und über 365 Tage rund 99,98 %. Bei einer erst seit sieben Tagen veröffentlichten Website nur den verfügbaren Zeitraum anzeigen. Wartung und Messlücke separat prüfen. |
| P8.57 | [DEC-P8-57-001](../decisions/REGISTER.md#dec-p8-57-001) | **PF-P8-57** | **GEPLANT** | [P8.24](#p824--überwachung-und-alarmierung), [P8.34](#p834--kundeninformation-bei-störungen), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.54](#p854--flexible-wartungsplanung), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P0B.8](../foundation/GRUNDLAGEN.md#p0b8--barrierefreiheit) | Eine erreichbare Startseite mit ausgefallenem Kontaktformular ergibt eine Teilstörung und bei kritischem Fehler einen Alarm. Langsamkeit, vollständiger Ausfall, angekündigte Wartung, fehlende Messung und fehlerfreier Betrieb werden getrennt dargestellt. |
| P8.58 | [DEC-P8-58-001](../decisions/REGISTER.md#dec-p8-58-001) | **PF-P8-58** | **GEPLANT** | [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.24](#p824--überwachung-und-alarmierung), [P8.49](#p849--unabhängige-außenüberwachung), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.57](#p857--betriebszustände-und-teilstörungen), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf), [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) | Bei 500 Websites sind es 24.000 planmäßige Einzelprüfungen pro Tag, die drei externen Ziele separat je Minute. Ein Formularfehler löst gezielte Prüfung ohne echte Mail aus. Nach Behebung wieder 30 Minuten. Unter Last nachrangige Prüfung verschieben, unabhängige Freigabeprüfung erhalten. |
| P8.59 | [DEC-P8-59-001](../decisions/REGISTER.md#dec-p8-59-001) | **PF-P8-59** | **GEPLANT** | [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.62](#p862--interne-ersatzprüfung-bei-fehlender-externer-gegenprüfung) | Bei Sekunde 30 wieder fehlerfrei und ohne Gegenindizien den Verdacht beenden. Im zweiten Fall widersprechen sich lokale und externe Prüfung. Bei Sekunde 90 ohne eindeutigen Nachweis nur intern warnen. Ein früher eindeutig bestätigter Ausfall startet sofort den Störungsprozess. |
| P8.60 | [DEC-P8-60-001](../decisions/REGISTER.md#dec-p8-60-001) | **PF-P8-60** | **GEPLANT** | [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.61](#p861--prüfintervalle-während-eines-bestätigten-ausfalls), [P8.66](#p866--kontrollierte-selbstheilung) | Erfolg, nach 60 Sekunden erneut Fehler. Keine Entwarnung, kein neuer Fristbeginn. Erst zwei spätere Erfolge im vorgesehenen Abstand schließen die Störung. Nur zuvor informierte Kunden erhalten jeweils eine Entwarnung, auch bei erneutem Eingang desselben Ergebnisses. |
| P8.61 | [DEC-P8-61-001](../decisions/REGISTER.md#dec-p8-61-001) | **PF-P8-61** | **GEPLANT** | [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.59](#p859--fehlalarme-und-ausfallbestätigung), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) | Bei 60 Minuten fortlaufendem Ausfall ab Bestätigung 15 plus 9 planmäßige Nachprüfungen zählen. Minute 15 nur einmal zählen. Im gemeinsamen Ausfall keine gleichzeitige Vollprüfung sämtlicher Websites starten. |
| P8.62 | [DEC-P8-62-001](../decisions/REGISTER.md#dec-p8-62-001) | **PF-P8-62** | **GEPLANT** | [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.59](#p859--fehlalarme-und-ausfallbestätigung) | Die externe Einzelabfrage fehlt. Lokaler Fehler und eindeutig ausgefallener Webdienst bestätigen den Vorfall. Bei widersprüchlichen Befunden nur intern warnen. Fehlende Außenprüfung in beiden Fällen anzeigen. Kein Warten auf das lokale System beim VPS-Totalausfall. |
| P8.63 | [DEC-P8-63-001](../decisions/REGISTER.md#dec-p8-63-001) | **PF-P8-63** | **GEPLANT** | [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung) | Fünf getrennte Ausfälle innerhalb von 60 Minuten mit insgesamt acht Minuten Ausfall ergeben eine Instabilitätswarnung ab dem dritten Ausfall. Nach Entwarnung ist die Website erreichbar. Fünf Fehlerbefunde während einer einzigen Störung zählen dagegen als ein Vorfall. |
| P8.64 | [DEC-P8-64-001](../decisions/REGISTER.md#dec-p8-64-001) | **PF-P8-64** | **GEPLANT** | [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.59](#p859--fehlalarme-und-ausfallbestätigung) | Mehrere 502-Antworten lösen bei erreichter Schwelle eine gezielte Prüfung aus. Ein einzelner Formularfehler belegt keinen Totalausfall. Ohne Verkehr keine störungsfreie Zeit unterstellen. Kein Zugriff auf Besuchertexte, keine echte Testnachricht. |
| P8.65 | [DEC-P8-65-001](../decisions/REGISTER.md#dec-p8-65-001) | **PF-P8-65** | **GEPLANT** | [P8.56](#p856--messzeiträume-und-auswertung-der-verfügbarkeit), [P8.63](#p863--wiederkehrende-kurzstörungen), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Nach Ablauf von sieben Tagen bleiben die vorgesehenen Zusammenfassungen mit Messlücken erhalten. Nach 14 Tagen nur abgelaufene Monitoring-Fehlerprotokolle bereinigen. Allgemeine und sicherheitsbezogene Protokolle behalten ihre eigenen Fristen. Tageswerte nach 365 Tagen und Monatswerte sowie Störungshistorie nach drei Jahren gesondert prüfen. |
| P8.66 | [DEC-P8-66-001](../decisions/REGISTER.md#dec-p8-66-001) | **PF-P8-66** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung), [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf), [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme) | Zwei gleichzeitige Signale zur selben Störung erlauben zusammen höchstens einen Versuch. Nach erfolglosem Neustart sofort eskalieren. Nach automatischem Rollback keine zweite Reparatur. Bei fehlender Vorgängerversion stoppen. Eine unklare kostenpflichtige Aufgabe nie blind wiederholen. |
| P8.67 | [DEC-P8-67-001](../decisions/REGISTER.md#dec-p8-67-001) | **PF-P8-67** | **GEPLANT** | [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall), [P8.66](#p866--kontrollierte-selbstheilung), [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix), [P6.15](P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf), [P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway), [Masterplan](../MASTERPLAN.md#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) | Bei ausgeschalteter KI und ausgefallenem VPS erreicht der unabhängige Direktalarm den Owner. Im späteren Assistentenfall bleibt Beraten ohne Ausführung, Unterstützen wartet auf menschliche Bestätigung und Autonom bleibt auf A3 begrenzt. A4 und ein bereits verbrauchter automatischer Reparaturversuch sperren eine autonome Ausführung. Ablehnung protokollieren. |
| P8.68 | [DEC-P8-68-001](../decisions/REGISTER.md#dec-p8-68-001) | **PF-P8-68** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung), [P8.66](#p866--kontrollierte-selbstheilung), [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) | Um 10:00 Uhr startet Dienst A automatisch neu. Nach zwei erfolgreichen Prüfungen fällt A um 10:10 Uhr erneut aus. Sofort eskalieren, kein zweiter Neustart. Für Dienst B mit unabhängiger Störung separat prüfen. Auch nach 60 Minuten bleibt der Versuch der ersten Störung verbraucht. |
| P8.69 | [DEC-P8-69-001](../decisions/REGISTER.md#dec-p8-69-001) | **PF-P8-69** | **GEPLANT** | [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.57](#p857--betriebszustände-und-teilstörungen), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.66](#p866--kontrollierte-selbstheilung), [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent), [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen) | Bei laufendem Lebenszeichen bleibt ein fälliger Website-Test aus. Im Master Admin erscheint die Lücke. Anschließend VPS und KI als ausgefallen annehmen. Nach dem dritten fehlenden Signal alarmiert der externe Dienst den Owner. Kein unbelegter Kundenausfall. |
| P8.70 | [DEC-P8-70-001](../decisions/REGISTER.md#dec-p8-70-001) | **PF-P8-70** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) | Bei knappen RAM-Reserven und steigenden Antwortzeiten neue Erstellungen warten lassen. Bei kritischer Last sicher pausieren und warnen. Nach Stabilisierung schrittweise fortfahren. Kein Überspringen der QA, kein Doppellauf, keine Bestellung. |
| P8.71 | [DEC-P8-71-001](../decisions/REGISTER.md#dec-p8-71-001) | **PF-P8-71** | **GEPLANT** | [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.70](#p870--dynamisches-ressourcenmanagement), [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), [P8.76](#p876--auslieferung-von-bildern-und-medien) | Projekt A hat eine Verkehrsspitze. Solange Reserven reichen, greift keine Drosselung aufgrund dieser Spitze. Bei Überlast gezielt teure Anfragen von A begrenzen. B bleibt erreichbar. Nach Erholung entfällt der Eingriff ohne Zusatzrechnung. |
| P8.72 | [DEC-P8-72-001](../decisions/REGISTER.md#dec-p8-72-001) | **PF-P8-72** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.76](#p876--auslieferung-von-bildern-und-medien), [P8.79](#p879--ereignisbasierte-synchronisierung) | Nur das Titelbild ändern. Beim nächsten Aufruf verweist das geprüfte HTML auf die neue Bildversion. Die Schrift bleibt wiederverwendbar. Eine Rückkehr darf kein gesperrtes Bild freigeben. Private Vorschauen bleiben aus dem öffentlichen Cache. |
| P8.73 | [DEC-P8-73-001](../decisions/REGISTER.md#dec-p8-73-001) | **PF-P8-73** | **GEPLANT** | [P7A.9.7](P7A-Evaluierung.md#p7a97--bildproduktion-und-aufbereitung), [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), [P8.74](#p874--automatische-speicherbereinigung), [P8.77](#p877--mandantentrennung-im-objektspeicher) | Ein Foto auf zwei Seiten in gleicher Größe verwenden. Die passende Variante nur einmal erzeugen, am Smartphone die kleine Fassung nutzen und ein Bild unterhalb des sichtbaren Bereichs später laden. Das Original bleibt privat. |
| P8.74 | [DEC-P8-74-001](../decisions/REGISTER.md#dec-p8-74-001) | **PF-P8-74** | **GEPLANT** | [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle), [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads), [P8.75](#p875--austauschbare-speicheranbindung), [P8.79](#p879--ereignisbasierte-synchronisierung), [P8.81](#p881--intelligente-wiederaufnahme-von-uploads), [P8.82](#p882--intelligente-verwendungsverwaltung) | Ein Bild entfällt live, bleibt aber in einem geschützten PRO-Stand und einem Entwurf. Die 30 Tage beginnen erst nach Wegfall beider Bezüge. Neue Nutzung am 29. Tag verhindert die Löschung. Ein aufbewahrtes Original bleibt erhalten. |
| P8.75 | [DEC-P8-75-001](../decisions/REGISTER.md#dec-p8-75-001) | **PF-P8-75** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.74](#p874--automatische-speicherbereinigung), [P8.76](#p876--auslieferung-von-bildern-und-medien), [P8.77](#p877--mandantentrennung-im-objektspeicher) | Mit lokalen Testdaten beginnen. Beim geplanten Umzug fehlt eine Datei, eine zweite hat eine falsche Prüfsumme. Die bisherige Quelle bleibt nutzbar. Erst nach vollständigem Abgleich umschalten. Unabhängige Wiederherstellung gesondert nachweisen. |
| P8.76 | [DEC-P8-76-001](../decisions/REGISTER.md#dec-p8-76-001) | **PF-P8-76** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), [P8.73](#p873--automatische-bildoptimierung), [P8.75](#p875--austauschbare-speicheranbindung), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.78](#p878--intelligenter-medien-notbetrieb) | Ein freigegebenes Titelbild über media.magicks.de abrufen. Den regulären Datenweg ohne VPS sowie die Zuordnung zum Projekt prüfen. Private Originale bleiben unzugänglich. Kundendomains und Agenturauftritt bleiben unverändert. |
| P8.77 | [DEC-P8-77-001](../decisions/REGISTER.md#dec-p8-77-001) | **PF-P8-77** | **GEPLANT** | [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer), [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.74](#p874--automatische-speicherbereinigung), [P8.75](#p875--austauschbare-speicheranbindung), [P8.76](#p876--auslieferung-von-bildern-und-medien) | Zwei Projekte speichern logo.png. Öffentlich erreichbar ist nur die jeweils freigegebene Variante. Ein Nutzer von A darf das Original von B weder lesen noch ersetzen oder löschen. Die Bereinigung in A verändert B nicht. |
| P8.78 | [DEC-P8-78-001](../decisions/REGISTER.md#dec-p8-78-001) | **PF-P8-78** | **GEPLANT** | [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.70](#p870--dynamisches-ressourcenmanagement), [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites), [P8.76](#p876--auslieferung-von-bildern-und-medien), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.79](#p879--ereignisbasierte-synchronisierung) | Den Medienhost samt DNS und Weiterleitung als unerreichbar annehmen. Auf der erreichbaren Website erscheinen das lokale freigegebene Logo und für ein fehlendes Bild ein Platzhalter. Bei bestätigter Rückkehr wieder regulär ausliefern. |
| P8.79 | [DEC-P8-79-001](../decisions/REGISTER.md#dec-p8-79-001) | **PF-P8-79** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.72](#p872--versionsbasiertes-caching-und-ladegeschwindigkeit), [P8.74](#p874--automatische-speicherbereinigung), [P8.78](#p878--intelligenter-medien-notbetrieb), [P8.82](#p882--intelligente-verwendungsverwaltung), [P7A.9.2](P7A-Evaluierung.md#p7a92--warteschlange-und-wiederanlauf) | Eine falsche Prüfsumme verhindert den Versionswechsel. Nach Korrektur nur das neue Bild übertragen. Eine spätere Sperre gilt auch bei Rollback, verzögertem Auftrag und lokalem Notbetrieb. Eine zusätzliche Abweichung erscheint beim Tagesabgleich. |
| P8.80 | [DEC-P8-80-001](../decisions/REGISTER.md#dec-p8-80-001) | **PF-P8-80** | **GEPLANT** | [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko), [P8.32](#p832--funktionen-im-kritischen-notbetrieb), [P8.33](#p833--rückkehr-in-den-normalbetrieb), [P8.75](#p875--austauschbare-speicheranbindung), [P8.81](#p881--intelligente-wiederaufnahme-von-uploads) | R2 fällt aus. Empfang anzeigen und verschlüsselt puffern. Nach Rückkehr ist R2 vollständig, aber die externe Sicherung der Zuordnung fehlt noch. Auch nach 24 Stunden keine Bestätigung, Freigabe oder Bereinigung. Nach geprüftem Abschluss genau einmal bestätigen und den Puffer entfernen. |
| P8.81 | [DEC-P8-81-001](../decisions/REGISTER.md#dec-p8-81-001) | **PF-P8-81** | **GEPLANT** | [P8.2](#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) | Die Verbindung bricht nach 38 von 50 Dateien ab. Nur die fehlenden Teile der übrigen 12 fortsetzen. Eine aktive Fortsetzung verhindert die Bereinigung. Nach 24 Stunden Inaktivität unvollständige Reste entfernen. Das andere Projekt und vollständig wartende Dateien bleiben unberührt. |
| P8.82 | [DEC-P8-82-001](../decisions/REGISTER.md#dec-p8-82-001) | **PF-P8-82** | **GEPLANT** | [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.74](#p874--automatische-speicherbereinigung), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.79](#p879--ereignisbasierte-synchronisierung) | Ein Bild erscheint auf drei Seiten. Nur eine Verwendung ersetzen. Die Vorschau zeigt zwei unveränderte Seiten. Bei Entfernung aller Verwendungen vor Lücken warnen. Nach Sperre darf auch eine Wiederherstellung das alte Bild nicht freigeben. |
| P8.83 | [DEC-P8-83-001](../decisions/REGISTER.md#dec-p8-83-001) | **PF-P8-83** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.79](#p879--ereignisbasierte-synchronisierung), [P8.82](#p882--intelligente-verwendungsverwaltung), [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge) | Beim Ersetzen aller drei Vorkommen wird ein viertes hinzugefügt. Das Portal zeigt die neue Verwendung. Ohne Bestätigung bleibt die vierte Stelle unberührt. Unabhängige Bearbeitungen laufen weiter. |
| P8.84 | [DEC-P8-84-001](../decisions/REGISTER.md#dec-p8-84-001) | **PF-P8-84** | **GEPLANT** | [P8.74](#p874--automatische-speicherbereinigung), [P8.79](#p879--ereignisbasierte-synchronisierung), [P8.82](#p882--intelligente-verwendungsverwaltung), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.92](#p892--zählung-des-bilderkontingents), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Ein Kunde holt am zehnten Tag ein Logo zurück. Es erscheint nur privat und wird einmal gezählt. Beim Leeren des Papierkorbs bleiben die für eine geschützte Fassung benötigten Daten erhalten. |
| P8.85 | [DEC-P8-85-001](../decisions/REGISTER.md#dec-p8-85-001) | **PF-P8-85** | **GEPLANT** | [P8.48](#p848--gesamtverbrauch-und-speichergrenzen), [P8.73](#p873--automatische-bildoptimierung), [P8.74](#p874--automatische-speicherbereinigung), [P8.78](#p878--intelligenter-medien-notbetrieb), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.92](#p892--zählung-des-bilderkontingents), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) | Ein Original mit 10 MB und insgesamt 25 MB realem Verbrauch wird dreimal eingebunden. Für den Kunden bleiben es 10 MB, auch nach Verschieben in den Papierkorb und privater Wiederherstellung. Ausschließlich historische Bestände ausnehmen. |
| P8.86 | [DEC-P8-86-001](../decisions/REGISTER.md#dec-p8-86-001) | **PF-P8-86** | **GEPLANT** | [P8.48](#p848--gesamtverbrauch-und-speichergrenzen), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads), [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) | Bei 80 % erscheint der Portalhinweis, bei 95 % zusätzlich die E-Mail. Ein zu großer Upload scheitert bereits vor 100 %. Bei voller Belegung bleibt die Website erreichbar. Nach Freigabe ausreichender Kapazität kann der Upload wieder starten. |
| P8.87 | [DEC-P8-87-001](../decisions/REGISTER.md#dec-p8-87-001) | **PF-P8-87** | **GEPLANT** | [P2.5](P2-Pricebook.md#p25--zusatzleistungen), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.88](#p888--kombinierte-medienpakete), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen) | Eine Warnung und die Empfehlung von MIA erzeugen keine Bestellung. Nach bestätigter erfolgreicher Buchung werden Speicher und Bilder für die gewählte Website einmal freigeschaltet und über die reguläre Rechnung abgerechnet. |
| P8.88 | [DEC-P8-88-001](../decisions/REGISTER.md#dec-p8-88-001) | **PF-P8-88** | **GEPLANT** | [P2.2](P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.92](#p892--zählung-des-bilderkontingents), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) | BUSINESS erhält mit 5 GB Zusatzspeicher 10 GB und 200 Bilder insgesamt. Eine zweite Einbindung desselben Bildes kostet keinen weiteren Bildplatz. Die Buchung ändert kein KI-Kontingent. |
| P8.89 | [DEC-P8-89-001](../decisions/REGISTER.md#dec-p8-89-001) | **PF-P8-89** | **GEPLANT** | [P2.1](P2-Pricebook.md#p21--tarifstruktur-und-abrechnungseinheit), [P2.2](P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.48](#p848--gesamtverbrauch-und-speichergrenzen), [P8.73](#p873--automatische-bildoptimierung), [P8.75](#p875--austauschbare-speicheranbindung), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads) | Zwei Websites eines Kunden haben eigene Kontingente. Eine kostenlose Erhöhung für die erste ändert die zweite nicht. Bei 1.000 BUSINESS-Websites mit je 300 MB Originalen sind es 300 GB Originale, ohne feste Vorbelegung von 5 TB. |
| P8.90 | [DEC-P8-90-001](../decisions/REGISTER.md#dec-p8-90-001) | **PF-P8-90** | **GEPLANT** | [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.88](#p888--kombinierte-medienpakete), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.91](#p891--dauerhafte-überschreitung-der-medienkontingente), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Bei 12 von 15 GB die 10-GB-Erweiterung kündigen. Sofort vor 7 GB Überschreitung warnen, aber erst ab wirksamer Senkung auf 5 GB die 30 Tage zählen. Vor Ablauf auf 5 GB reduzieren. Keine Eskalation, wenn auch das Bilderlimit eingehalten ist. |
| P8.91 | [DEC-P8-91-001](../decisions/REGISTER.md#dec-p8-91-001) | **PF-P8-91** | **GEPLANT** | [P8.48](#p848--gesamtverbrauch-und-speichergrenzen), [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen), [P8.92](#p892--zählung-des-bilderkontingents), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) | Nach Fristablauf liegt ein Projekt über dem Speicherlimit. Kontaktformular und Textkorrektur funktionieren, zusätzliche speichererhöhende Uploads bleiben gesperrt. Der Owner sieht die Mehrkosten. Nach Bereinigung unter die Grenze entfällt die Sperre automatisch. |
| P8.92 | [DEC-P8-92-001](../decisions/REGISTER.md#dec-p8-92-001) | **PF-P8-92** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.74](#p874--automatische-speicherbereinigung), [P8.79](#p879--ereignisbasierte-synchronisierung), [P8.82](#p882--intelligente-verwendungsverwaltung), [P8.83](#p883--schutz-bei-gleichzeitigen-medienänderungen), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen), [P8.91](#p891--dauerhafte-überschreitung-der-medienkontingente), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) | Bei BUSINESS das hundertste Bild vollständig ersetzen. Trotz zeitweise 101 gespeicherter Originale zählt die Zielfassung 100 Bilder. Bleibt das alte Bild auf einer anderen Seite eingebunden, wären es 101. Vor der Umschaltung eine Lösung anbieten und den aktuellen Stand erhalten. |
| P8.93 | [DEC-P8-93-001](../decisions/REGISTER.md#dec-p8-93-001) | **PF-P8-93** | **GEPLANT** | [P8.80](#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers), [P8.81](#p881--intelligente-wiederaufnahme-von-uploads), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz), [P8.95](#p895--erkennung-doppelter-dateien) | Bei 500 MB Rest reserviert A 400 MB. B kann weitere 400 MB nicht reservieren. Nach vollständigem Abbruch von A ohne übernommene Daten sind 500 MB verfügbar. Bei erfolgreichem Abschluss von A verbleiben 100 MB. |
| P8.94 | [DEC-P8-94-001](../decisions/REGISTER.md#dec-p8-94-001) | **PF-P8-94** | **GEPLANT** | [P8.81](#p881--intelligente-wiederaufnahme-von-uploads), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads), [P8.95](#p895--erkennung-doppelter-dateien), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) | Von 1 GB zusätzlichem Bedarf passen nur 600 MB. 400 MB fehlen. Keine willkürliche Teilmenge hochladen. Der Kunde bestätigt eine kleinere Auswahl oder schafft Platz. Vor Fortsetzung nochmals prüfen und reservieren. |
| P8.95 | [DEC-P8-95-001](../decisions/REGISTER.md#dec-p8-95-001) | **PF-P8-95** | **GEPLANT** | [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.79](#p879--ereignisbasierte-synchronisierung), [P8.81](#p881--intelligente-wiederaufnahme-von-uploads), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.92](#p892--zählung-des-bilderkontingents), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads), [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz) | 30 von 100 Dateien sind im Projekt unter anderen Namen vorhanden. Nach Zustimmung nur 70 neue übertragen. Eine weitere Serie enthält dieselbe Datei zweimal. Bei Wiederverwendung einmal anrechnen. Nur ähnliche Dateien und Daten eines anderen Projekts getrennt halten. |
| P8.96 | [DEC-P8-96-001](../decisions/REGISTER.md#dec-p8-96-001) | **PF-P8-96** | **GEPLANT** | [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung), [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.88](#p888--kombinierte-medienpakete), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads), [P8.94](#p894--sammeluploads-bei-unzureichendem-speicherplatz), [P8.95](#p895--erkennung-doppelter-dateien), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen) | Zwei 5-GB-Pakete kosten 13,80 € monatlich. Ein 10-GB-Paket kostet 9,90 €. Beim Wechsel von einem kleinen Paket beträgt der Mehrpreis 3,00 €, die Ersparnis gegenüber zwei kleinen 3,90 €. Zusätzlich einen Fall mit viel freiem Speicher und zu wenigen Bildplätzen prüfen. |
| P8.97 | [DEC-P8-97-001](../decisions/REGISTER.md#dec-p8-97-001) | **PF-P8-97** | **GEPLANT** | [P2.5](P2-Pricebook.md#p25--zusatzleistungen), [P2.7](P2-Pricebook.md#p27--rabatte-empfehlungen-jahreszahlung), [P2.8](P2-Pricebook.md#p28--pause-und-reaktivierung), [P5.19](P5-Aenderungen.md#p519--vertragspause), [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete) | Bei genau einer halben Restperiode beträgt die Differenz zwischen 9,90 € und 6,90 € anteilig 1,50 € netto. Doppelte Erfolgsmeldungen erzeugen keinen zweiten Aufpreis. Bei einem weiteren Wechsel nur die neu hinzukommende Differenz für die verbleibende Zeit ansetzen. |
| P8.98 | [DEC-P8-98-001](../decisions/REGISTER.md#dec-p8-98-001) | **PF-P8-98** | **GEPLANT** | [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.88](#p888--kombinierte-medienpakete), [P8.89](#p889--inklusivspeicher-der-website-tarife), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen), [P8.99](#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung), [P8.101](#p8101--einfache-benutzerverwaltung-je-website) | BUSINESS erhält zunächst nur eine interne Bestätigung für den Speicher. Es bleiben 5 GB und 100 Plätze wirksam. Erst bei 10 GB und 200 Plätzen gemeinsam beginnt der Aufpreis. Eine verspätete Kopie des Erfolgs ändert den Zeitpunkt und den Betrag nicht. |
| P8.99 | [DEC-P8-99-001](../decisions/REGISTER.md#dec-p8-99-001) | **PF-P8-99** | **GEPLANT** | [P8.66](#p866--kontrollierte-selbstheilung), [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent), [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen), [P8.90](#p890--kündigung-und-verkleinerung-von-medienpaketen), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen), [P8.98](#p898--vollständige-freischaltung-von-medienpaketen), [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) | Storno in Minute 3 verhindert die Wiederholung nach 5 Minuten und jede verspätete Aktivierung. Ohne Storno nach 15 Minuten alarmieren. Bei 24 Stunden mit eindeutigem Fehler automatisch stornieren, bei unklarem Ergebnis nur prüfen. Einen Abrechnungsfehler genau einmal korrigieren. |
| P8.100 | [DEC-P8-100-001](../decisions/REGISTER.md#dec-p8-100-001) | **PF-P8-100** | **GEPLANT** | [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.88](#p888--kombinierte-medienpakete), [P8.96](#p896--empfehlung-der-günstigsten-passenden-medienpakete), [P8.97](#p897--anteilige-abrechnung-von-medienpaketen), [P8.98](#p898--vollständige-freischaltung-von-medienpaketen), [P8.99](#p899--wiederholung-und-stornierung-einer-ausstehenden-freischaltung), [P8.101](#p8101--einfache-benutzerverwaltung-je-website) | Smartphone und Computer senden gleichzeitig denselben Paketwunsch. Nur ein Kauf wird wirksam. Am selben Tag erfordert ein zweites identisches Paket eine eigene Bestätigung mit Summen. Abbruch lässt Kosten und Kontingente unverändert. |
| P8.101 | [DEC-P8-101-001](../decisions/REGISTER.md#dec-p8-101-001) | **PF-P8-101** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix), [P8.87](#p887--kostenpflichtige-speichererweiterungen), [P8.100](#p8100--schutz-vor-versehentlichen-mehrfachbuchungen), [P8.102](#p8102--veröffentlichung-bei-mehreren-benutzern), [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer) | Ein Mitarbeiter kann eine Änderung einreichen und Mehrbedarf melden. Direkter Kauf und Abruf der Rechnung bleiben gesperrt. MIA fragt den Hauptbenutzer. Nur dessen ausdrückliche Bestätigung ermöglicht die kostenpflichtige Bestellung. |
| P8.102 | [DEC-P8-102-001](../decisions/REGISTER.md#dec-p8-102-001) | **PF-P8-102** | **GEPLANT** | [P5.7](P5-Aenderungen.md#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung), [P5.9](P5-Aenderungen.md#p59--veröffentlichung-laufender-änderungen), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P8.101](#p8101--einfache-benutzerverwaltung-je-website) | Im Standard ändern sich zulässige Öffnungszeiten nach QA automatisch. Eine Preisänderung wartet auf den Hauptbenutzer. Eine externe Integration wartet in allen drei Modi. Die vorherige Kostenbestätigung genügt für diese Freigabe nicht. |
| P8.103 | [DEC-P8-103-001](../decisions/REGISTER.md#dec-p8-103-001) | **PF-P8-103** | **GEPLANT** | [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.104](#p8104--automatische-anpassung-bezahlter-benutzerplätze), [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer), [P8.106](#p8106--ein-konto-für-mehrere-unternehmen-und-websites), [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern), [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge) | Ein bezahlter vierter BUSINESS-Platz wird ersetzt. Die alte Sitzung verliert den Website-Zugriff sofort. Auftrag und Urheberschaft bleiben bestehen. Nach Annahme kostet der Platz weiter 1,99 € netto monatlich. Der neue Benutzer sieht keinen fremden Chat. |
| P8.104 | [DEC-P8-104-001](../decisions/REGISTER.md#dec-p8-104-001) | **PF-P8-104** | **GEPLANT** | [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer) | BUSINESS mit fünf Benutzern kostet 3,98 € zusätzlich. Nach zwei Entfernungen fallen künftig 0 € an. Bei einer Wiederbesetzung vor dem Stichtag fällt im bezahlten Zeitraum kein zweites Entgelt und künftig nur 1,99 € an. |
| P8.105 | [DEC-P8-105-001](../decisions/REGISTER.md#dec-p8-105-001) | **PF-P8-105** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.104](#p8104--automatische-anpassung-bezahlter-benutzerplätze), [P8.106](#p8106--ein-konto-für-mehrere-unternehmen-und-websites) | Eine Einladung bleibt offen. Erinnerung an Tag 3, Verfall an Tag 7 und keine Kosten. Zwei Annahmen treffen auf einen enthaltenen Platz. Für Mehrkosten fehlt die Zustimmung. Keine kostenpflichtige Aktivierung ohne Bestätigung, bei späterer Aktivierung genau ein anteiliger Zuschlag. |
| P8.106 | [DEC-P8-106-001](../decisions/REGISTER.md#dec-p8-106-001) | **PF-P8-106** | **GEPLANT** | [P0B.6](../foundation/GRUNDLAGEN.md#p0b6--mandanten-und-benutzer), [P2.12](P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.105](#p8105--einladung-und-aktivierung-weiterer-benutzer), [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) | Eine Person wechselt von A nach B, während A veröffentlicht wird. Nur A ändert sich. Der Verlauf und die Kaufrechte von A fehlen in B. Nach Entzug von A öffnet sich beim Login direkt die einzige verbleibende Website B. |
| P8.107 | [DEC-P8-107-001](../decisions/REGISTER.md#dec-p8-107-001) | **PF-P8-107** | **GEPLANT** | [P3.4](P3-Kundenreise.md#p34--unternehmensprofil-über-mehrere-kanäle), [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben), [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.106](#p8106--ein-konto-für-mehrere-unternehmen-und-websites), [P8.108](#p8108--private-chat-anhänge-und-gezielte-übernahme), [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) | Privater Anlass und neue Öffnungszeiten stehen in derselben Nachricht. Nur Zeiten, Gültigkeit und Auftragsstatus sind für das Team sichtbar. MIA erkennt eine doppelte Anfrage über den Auftrag. Eine unklare Weitergabe wartet auf Klärung. |
| P8.108 | [DEC-P8-108-001](../decisions/REGISTER.md#dec-p8-108-001) | **PF-P8-108** | **GEPLANT** | [P4.9](P4-Website-Engine.md#p49--inhalte-medien-profile), [P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway), [P7A.10.2](P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität), [P8.76](#p876--auslieferung-von-bildern-und-medien), [P8.77](#p877--mandantentrennung-im-objektspeicher), [P8.102](#p8102--veröffentlichung-bei-mehreren-benutzern), [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge) | Eine Nachricht enthält eine Kalkulation und ein zur Nutzung bestimmtes Logo. Nur das Logo gelangt in die Mediathek. Der Auftrag enthält ausschließlich die gewünschten Verkaufspreise. Keine Margen, private Vorschau oder öffentliche Originaladresse. |
| P8.109 | [DEC-P8-109-001](../decisions/REGISTER.md#dec-p8-109-001) | **PF-P8-109** | **GEPLANT** | [P8.82](#p882--intelligente-verwendungsverwaltung), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.85](#p885--berechnung-des-kundenspeichers), [P8.86](#p886--speicherwarnungen-und-speichergrenzen), [P8.92](#p892--zählung-des-bilderkontingents), [P8.93](#p893--speicherreservierung-bei-parallelen-uploads), [P8.95](#p895--erkennung-doppelter-dateien), [P8.108](#p8108--private-chat-anhänge-und-gezielte-übernahme), [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), [P8.111](#p8111--gespräch-oder-einzelne-anhänge-löschen) | Ein 10-MB-Original im Chat und in der Mediathek zählt zusammen 10 MB. 2,8 GB plus 450 MB plus 250 MB ergeben 3,5 GB. Ein anderer Benutzer sieht weder den privaten Dateinamen noch einen Duplikathinweis. |
| P8.110 | [DEC-P8-110-001](../decisions/REGISTER.md#dec-p8-110-001) | **PF-P8-110** | **GEPLANT** | [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.106](#p8106--ein-konto-für-mehrere-unternehmen-und-websites), [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge), [P8.111](#p8111--gespräch-oder-einzelne-anhänge-löschen), [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) | Nach Entzug scheitert ein früherer Abruf sofort. Bei Rückkehr an Tag 20 können derselben Person noch vorhandene Daten wieder zugeordnet werden. Ohne Rückkehr nach 30 Tagen private Einzeldatei entfernen, gemeinsame Datei und Website B erhalten. |
| P8.111 | [DEC-P8-111-001](../decisions/REGISTER.md#dec-p8-111-001) | **PF-P8-111** | **GEPLANT** | [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung), [P8.82](#p882--intelligente-verwendungsverwaltung), [P8.84](#p884--papierkorb-und-wiederherstellung-gelöschter-medien), [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P8.108](#p8108--private-chat-anhänge-und-gezielte-übernahme), [P8.109](#p8109--einmalige-speicheranrechnung-für-chat-anhänge), [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) | Zuerst einen privaten Anhang entfernen. Der Chat bleibt nutzbar. Danach den Verlauf löschen. Eine ausschließlich private Datei liegt im privaten Papierkorb, die veröffentlichte Speisekarte bleibt erreichbar und der laufende Auftrag bleibt erhalten. |
| P8.112 | [DEC-P8-112-001](../decisions/REGISTER.md#dec-p8-112-001) | **PF-P8-112** | **GEPLANT** | [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung), [P5.16](P5-Aenderungen.md#p516--gleichzeitige-aufträge), [P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben), [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.102](#p8102--veröffentlichung-bei-mehreren-benutzern), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P8.108](#p8108--private-chat-anhänge-und-gezielte-übernahme), [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), [P8.111](#p8111--gespräch-oder-einzelne-anhänge-löschen) | Chat mit privater PDF nach Auftragserteilung löschen. MIA arbeitet mit den freigegebenen Angaben weiter. Bei Personalwechsel geht eine fehlende Preisangabe als gezielte Rückfrage an den Hauptbenutzer. Die private PDF und der Chat bleiben unzugänglich. Temporäre Arbeitsdateien nach Abschluss bereinigen. |
| P8.113 | [DEC-P8-113-001](../decisions/REGISTER.md#dec-p8-113-001) | **PF-P8-113** | **GEPLANT** | [P8.1](#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.65](#p865--speicherdauer-der-monitoring-daten), [P8.70](#p870--dynamisches-ressourcenmanagement), [P8.71](#p871--schutz-vor-überlastung-durch-einzelne-kundenwebsites), [P8.75](#p875--austauschbare-speicheranbindung), [P8.76](#p876--auslieferung-von-bildern-und-medien), [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau) | Bei stabiler Websitezahl erzeugen Builds eine Warteschlange und bremsen Live-Seiten. Verlauf zeigen, Optimierung und separaten Entwicklungs-VPS vergleichen. Bei einer Einzelspitze keine Buchung auslösen. |
| P8.114 | [DEC-P8-114-001](../decisions/REGISTER.md#dec-p8-114-001) | **PF-P8-114** | **GEPLANT** | [P8.67](#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent), [P8.68](#p868--schutz-vor-wiederholten-automatischen-reparaturen), [P8.113](#p8113--systemstatus-und-bedarfsgerechter-ausbau), [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix), [Planungsworkstream für den Betriebsassistenten](../MASTERPLAN.md#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) | Bei saisonaler Last Kosten je Website und Unsicherheit zeigen. Ohne belastbare Historie keine Wachstumszahl erfinden. Bei abgeschalteter KI müssen Alarmierung und Überwachung weiterlaufen. |
| P8.115 | [DEC-P8-115-001](../decisions/REGISTER.md#dec-p8-115-001) | **PF-P8-115** | **GEPLANT** | [P8.15](#p815--kundenwahl-bei-kündigung-der-website), [P8.16](#p816--endgültige-domain-startpreise-und-zahlungsrhythmus), [P8.17](#p817--bezahlte-restlaufzeit-und-kündigung), [P8.18](#p818--reguläre-verlängerung-oder-drohender-domainverlust), [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Ablauf 10. Juli, Website-Ende 31. Juli. Nur Jahresverlängerung möglich. Kosten intern erfassen, Automatik ausgeschaltet lassen. Mit laufendem Transfer den Konflikt vor jeder Änderung klären. |
| P8.116 | [DEC-P8-116-001](../decisions/REGISTER.md#dec-p8-116-001) | **PF-P8-116** | **GEPLANT** | [P8.13](#p813--bestehende-domain-ohne-transfer-verbinden), [P8.14](#p814--freiwilliger-vollständiger-domaintransfer), [P8.22](#p822--dns-verwaltung-im-kundenportal), [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.66](#p866--kontrollierte-selbstheilung), [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer) | Bei falschem Webziel nur die eigenen unveränderten Einträge zurücksetzen. Eine parallel geänderte Mailkonfiguration erhalten. Bei fremder Änderung desselben Eintrags stoppen und alarmieren. |
| P8.117 | [DEC-P8-117-001](../decisions/REGISTER.md#dec-p8-117-001) | **PF-P8-117** | **GEPLANT** | [P8.18](#p818--reguläre-verlängerung-oder-drohender-domainverlust), [P8.22](#p822--dns-verwaltung-im-kundenportal), [P8.23](#p823--automatisches-https-und-zertifikatsverwaltung), [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.116](#p8116--sichere-rückkehr-bei-einer-dns-umstellung), [P8.124](#p8124--geschützter-wechsel-des-hauptbenutzers-je-website), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) | Ein weiterer Benutzer beantragt eine Weiterleitung. Direkte Änderung und Codeabruf sperren, Anfrage weitergeben. Kritische Änderung nur mit aktueller starker Bestätigung des Hauptbenutzers. |
| P8.118 | [DEC-P8-118-001](../decisions/REGISTER.md#dec-p8-118-001) | **PF-P8-118** | **GEPLANT** | [P8.19](#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall), [P8.31](#p831--längerer-ausfall-und-verbleibendes-risiko), [P8.49](#p849--unabhängige-außenüberwachung), [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung), [P8.66](#p866--kontrollierte-selbstheilung), [P8.119](#p8119--externe-alarmierung-und-sms-guthaben), [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) | Eine einzelne Website erholt sich vor Minute fünf. Nur die erste Ausfallmail und die passende Entwarnung vorsehen. Bei VPS-Ausfall nachts einen gemeinsamen kritischen Direktalarm für alle betroffenen Websites auslösen. |
| P8.119 | [DEC-P8-119-001](../decisions/REGISTER.md#dec-p8-119-001) | **PF-P8-119** | **GEPLANT** | [P8.49](#p849--unabhängige-außenüberwachung), [P8.58](#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen), [P8.69](#p869--überwachung-der-überwachung), [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner), [P8.120](#p8120--erinnerungen-bis-zur-bestätigung-kritischer-alarme) | Beim Übergang von 21 auf 20 Credits warnen. Bei null Credits fehlende SMS erkennen. Login-Erinnerung an Tag 60, Frist 90 Tage und einen lokal erkannten Ausfall bei externer Verfügbarkeit prüfen. |
| P8.120 | [DEC-P8-120-001](../decisions/REGISTER.md#dec-p8-120-001) | **PF-P8-120** | **GEPLANT** | [P8.50](#p850--persönliche-alarmierung-des-owners), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.52](#p852--kundenversand-bei-vollständigem-serverausfall), [P8.60](#p860--wiederherstellung-und-automatische-entwarnung), [P8.118](#p8118--alarmstufen-und-kanäle-für-den-owner), [P8.119](#p8119--externe-alarmierung-und-sms-guthaben) | Ohne Quittierung vier SMS bis Minute 30 zählen. Bei Quittierung in Minute 7 bleiben es zwei. Der Zustand bleibt gestört, Kundenfristen laufen weiter. Eine bestätigte Erholung entwarnt. |
| P8.121 | [DEC-P8-121-001](../decisions/REGISTER.md#dec-p8-121-001) | **PF-P8-121** | **GEPLANT** | [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.30](#p830--ausfall-des-externen-sicherungsziels), [P8.51](#p851--zeitplan-für-kundenmeldungen-bei-website-ausfällen), [P8.114](#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit), [P8.122](#p8122--regelmäßige-wiederherstellungsproben) | Ausfall 08:10, Bestätigung 08:25, spätere Owner-Reaktion. 10:10, 12:10 und 16:10 als Ziele prüfen. Ohne früheren Beleg jeweils 15 Minuten später messen. Wartezeiten separat ausweisen. |
| P8.122 | [DEC-P8-122-001](../decisions/REGISTER.md#dec-p8-122-001) | **PF-P8-122** | **GEPLANT** | [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle), [P8.28](#p828--automatisierter-wiederanlauf-auf-abruf), [P8.29](#p829--datenverlust-und-sicherungsziele), [P8.121](#p8121--messbeginn-und-bericht-beim-vollständigen-wiederanlauf) | Ohne produktiven Master Admin ein Projekt und danach den vollständigen Stand isoliert prüfen. Eine falsche Medienzuordnung erkennen, externe Wirkungen verhindern, Abweichung berichten und Testkopien entfernen. |
| P8.123 | [DEC-P8-123-001](../decisions/REGISTER.md#dec-p8-123-001) | **PF-P8-123** | **GEPLANT** | [P8.35](#p835--kontaktanfragen-bei-zustellstörungen), [P8.36](#p836--verifizierte-empfänger-und-ersatzadresse), [P8.37](#p837--zustellfrist-und-löschung-des-nachrichtentextes), [P8.39](#p839--eingangsbestätigung-für-besucher), [P8.43](#p843--abruf-und-löschung-der-anhänge), [P8.47](#p847--bereinigung-nicht-abgesendeter-uploads), [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung) | Nach Fehler und einer Schlusswarnung ist der Ausgang bei Stunde 72 unklar. Text und Dateien löschen. Bei Rückmeldung in Stunde 73 nur den technischen Status berichtigen. Bei Bestätigung in Stunde 64 dagegen sieben Tage Abruf ab Übergabe. |
| P8.124 | [DEC-P8-124-001](../decisions/REGISTER.md#dec-p8-124-001) | **PF-P8-124** | **GEPLANT** | [P8.101](#p8101--einfache-benutzerverwaltung-je-website), [P8.103](#p8103--benutzer-ersetzen-oder-entfernen), [P8.106](#p8106--ein-konto-für-mehrere-unternehmen-und-websites), [P8.107](#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), [P8.110](#p8110--private-anhänge-nach-entzug-des-website-zugangs), [P8.112](#p8112--laufende-aufträge-unabhängig-vom-chat-sichern), [P8.117](#p8117--domainänderungen-durch-den-hauptbenutzer), [P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz), [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) | Mit gestohlener Sitzung und neuer E-Mail-Adresse Wechsel blockieren. Widerruf während der 24 Stunden verhindert den Vollzug. Bei gültigem Abschluss alte Rechte auch in offenen Sitzungen entziehen. Andere Website und private Gespräche unverändert lassen. |
