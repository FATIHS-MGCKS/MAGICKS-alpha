# MAGICKS · P8 · Hosting, Veröffentlichung, Domains und Betrieb

**Stand:** P8.1–P8.28 dokumentiert · Entscheidungs-Snapshot **2026-12-30** · **Zur Owner-Prüfung**
**Typ:** Planungsdokument — **keine** Implementierung, Beschaffung, Deploy oder Betriebsfreigabe durch diese Doku

Die 28 bestätigten Planungspunkte beschreiben Hosting auf einem eigenen MAGICKS-VPS, Domain-Gateway (INWX und Openprovider), Veröffentlichung und Versionen, Preis- und Vertragslogik für Domains, Monitoring, Backups und Wiederanlauf. Alle Prüffälle sind **GEPLANT**. Nachweise, Beschaffung und Umsetzung stehen aus.

**Vorgänger:** [P7B.1–P7B.27](P7B-Testlabor.md) (Testlabor, Planung) · Register [DEC-P8-1-001](../decisions/REGISTER.md#dec-p8-1-001) … [DEC-P8-28-001](../decisions/REGISTER.md#dec-p8-28-001)

**Abgrenzung:** [P2](P2-Pricebook.md) Tarife und Vertragsversionen · [P3](P3-Kundenreise.md) Mietbeginn · [P4](P4-Website-Engine.md) Versionen · [P5](P5-Aenderungen.md) Kündigung · [P7A](P7A-Evaluierung.md) Nachweise Isolation/Ausbau · Einzelheiten zu Betrieb, Verträgen und Freigaben stehen bei den [offenen Nachweisen](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl). P9 bis P12 bleiben spätere Planungsaufgaben.

---

## P8.1 · Eigener Hostinger-VPS und bedarfsabhängiger Ausbau

**BESCHLOSSEN (Konzept)** · [DEC-P8-1-001](../decisions/REGISTER.md#dec-p8-1-001) · **PF-P8-01** · **GEPLANT**

Start mit einem **eigenen, ausschließlich für MAGICKS vorgesehenen Hostinger-VPS**. Richtgröße KVM 4 mit vier virtuellen CPUs, 16 GB RAM und 200 GB Speicher als Planwert. Der vorhandene gleichnamige SYNQDRIVE-Server bleibt ausgeschlossen, siehe DEC-P0-001. Plattform, Backend, eigene PostgreSQL-Datenbank, Kundenwebsites und isolierte KI-Erstellung sollen anfangs auf diesem einen neuen System laufen. Supabase bleibt eine spätere Option. Cloudflare ist keine Startvoraussetzung. Unabhängige externe Sicherungen ab Beginn nach P8.25–28 einplanen.

Der Ausbau richtet sich nach dem nachgewiesenen Bedarf. Zunächst kann Cloudflare Free für eigene Dienste geprüft werden. Cloudflare for SaaS kann später Kundendomains vor den weiterhin bei Hostinger liegenden Ursprung schalten. Der eigentliche Hostingwechsel ist eine gesonderte spätere Entscheidung. Weitere Ausbaustufen sind ein separater Entwicklungs- und Test-VPS, S3-kompatibler Objektspeicher, schrittweise Auslagerung einzelner Kundenwebsites zu Cloudflare, ein eigener PostgreSQL-VPS und schließlich Redundanz. Workers for Platforms bleibt eine spätere Option für besondere Funktionen. Keine feste Migrationspflicht. Hardware, Kosten, Standort, Last und Sicherheitsnachweise vor dem Betrieb prüfen.

Die Nachweise aus P7A.9.22 und P7A.11.4 bleiben erforderlich. Bei unzureichender Isolation oder Lastproblemen haben Schutz der Live-Websites und nötigenfalls frühere Trennung von Erstellung und Tests Vorrang. Vor Erweiterungen Messwerte, Engpass, Optimierungsmöglichkeiten, erwartete Wirkung und zusätzliche Kosten im Master Admin zeigen. Erweiterung nur nach Owner-Freigabe.

---

## P8.2 · Gemeinsamer Webserver mit getrennten Kundenprojekten

**BESCHLOSSEN (Konzept)** · [DEC-P8-2-001](../decisions/REGISTER.md#dec-p8-2-001) · **PF-P8-02** · **GEPLANT**

Ein gemeinsamer Webserver bedient mehrere Kundenwebsites. Jede Website erhält einen eigenen Projektbereich für Dateien, Medien, Entwürfe und Versionen. Eine freigegebene Domain führt eindeutig zum richtigen Projekt. Unklare oder fremde Zuordnungen dürfen keine fremde Website ausliefern. Gemeinsame PostgreSQL-Datenbank mit strikter Mandanten-, Projekt- und Rechteprüfung. Kontaktformulare, Statistik und Mailfunktionen nutzen gemeinsame, fachlich getrennte Dienste. Die Projektgrenzen gelten auch für Aufträge, Sicherungen, Wiederherstellung und spätere Einzelmigrationen.

Ein temporärer Entwicklungsauftrag gleichzeitig als Startwert, weitere Aufträge in die vorhandene Warteschlange. Docker und gVisor bleiben Planwerte gemäß P7A.9.22. Kein dauerhafter Server pro Kunde. Begrenzte Ressourcen und Netzwege. Generierter Code erhält keinen Zugang zu Kunden- oder Produktivdatenbanken, auch nicht zur Datenbank des eigenen Projekts, zu Schlüsseln, fremden Projekten oder Serververwaltung. Frische, getrennte QA-Umgebung, geschützte Vorschau auf separatem Web-Ursprung, keine echten Außenwirkungen. Backend steuert die Freigabe und entfernt temporäre Umgebungen nach Sicherung der notwendigen Nachweise.

---

## P8.3 · Versionsbasierte Veröffentlichung und Rückkehr zum letzten sicheren Stand

**BESCHLOSSEN (Konzept)** · [DEC-P8-3-001](../decisions/REGISTER.md#dec-p8-3-001) · **PF-P8-03** · **GEPLANT**

Jede Änderung als getrennte Fassung vorbereiten. Die bisherige Website bleibt während Erstellung und Prüfung online. Nur die konkret geprüfte Fassung nach unabhängiger QA und erforderlicher Freigabe umschalten. Regulär bestätigt der Kunde. Eine automatische Veröffentlichung ist nur bei ausdrücklicher Wahl und bestandener Pflichtprüfung zulässig. Vorherigen Stand sichern. Danach Erreichbarkeit, richtige Kundendomain, HTTPS und wesentliche Funktionen prüfen. Bei kritischem Fehler automatisch zur letzten funktionierenden Version zurückkehren, erneut prüfen und den Vorfall im Master Admin dokumentieren. Fehlt bei der Erstveröffentlichung ein solcher Stand, Vorgang stoppen, korrigieren und erneut prüfen.

Die erste erfolgreiche Veröffentlichung auf der vereinbarten Kundendomain startet genau einmal die erste Website-Mietperiode. Bestellung, Zahlungsmittelprüfung, Vorschau, Fehler, Rückkehr und spätere Updates lösen keinen weiteren Mietbeginn aus. Eine erfolgreiche Veröffentlichung erzeugt die nachvollziehbare Version gemäß P4.12. Im aktiven Abo gelten ONE 7, BUSINESS 30, PRO 90 Tage Versionshistorie. Die vollständige Wiederherstellung innerhalb dieser Frist bleibt inklusive und erzeugt eine rücknehmbare Fassung. Aktuelle operative Daten und Sicherheitsupdates erhalten. Die technische Aufbewahrung und die 90 Tage nach Vertragsende haben eigene Zwecke und Fristen gemäß [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle).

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

Nur erforderliche Website-Einträge ändern. Vorhandene Mail- und Fremddienste berücksichtigen, unklare Auswirkungen vor einer Änderung auflösen. Anschließend die DNS-Zuordnung und HTTPS automatisch prüfen. Fortschritt, offene Schritte und Fehler im Portal anzeigen. Der Kunde kann beim bisherigen Anbieter bleiben. Bei bloßer Verbindung übernimmt MAGICKS keine dortige Registrierung, Abbuchung oder Verlängerung.

---

## P8.14 · Freiwilliger vollständiger Domaintransfer

**BESCHLOSSEN (Konzept)** · [DEC-P8-14-001](../decisions/REGISTER.md#dec-p8-14-001) · **PF-P8-14** · **GEPLANT**

MIA erfasst den Transferwunsch. Vorab Domain, Rechte, Voraussetzungen, Kosten, bisherige DNS-Konfiguration sowie mögliche Abhängigkeiten von Hosting-, Mail- und Fremddiensten prüfen. Nötige Transfercodes geschützt im Kundenportal erfassen. Codes gehören weder in MIA-Gespräche noch in Protokolle oder Berichte. Kritische Aktion gemäß P0B.4 erneut bestätigen. Kundenbestätigung nach Darstellung der Folgen einholen. Danach den Auftrag über das Gateway zum ausgewählten Anbieter leiten und dessen Status verfolgen. Abschließend Domain, Website, DNS, HTTPS und Mailkonfiguration prüfen.

Der Kunde bleibt Domaininhaber. Kein automatischer Postfachumzug und keine eigenmächtige Kündigung seines alten Hostingvertrags. Bei unklarer Mailversorgung, unklarem Auftragsstatus oder Sonderfällen manuell klären. Status im Kundenportal und Master Admin zeigen. Kosten eines Standardtransfers im Paketbudget übernehmen, soweit die Gesamtkalkulation passt. Prüfen, ob der Transfer bereits eine Verlängerung enthält. Aufpreise erfordern vorab eine wirksame Preisregel und Bestätigung.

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

Der frühere monatliche Vorschlag von 1,90 € für eine weitere Domain ist überholt. Die jährliche Vorauszahlung ändert weder die monatliche Kündbarkeit der Website noch die Preise anderer Leistungen. Bestehende Verträge wechseln nicht automatisch in einen neuen Tarif.

---

## P8.17 · Bezahlte Restlaufzeit und Kündigung

**BESCHLOSSEN (Konzept)** · [DEC-P8-17-001](../decisions/REGISTER.md#dec-p8-17-001) · **PF-P8-17** · **GEPLANT**

Bei bestätigter Kündigung der Website die automatische Verlängerung **der ans Website-Abo gebundenen, von MAGICKS verwalteten Domains** deaktivieren. Den Status beim Anbieter abgleichen und unklare Fälle eskalieren. Bis zum bezahlten Ende zugesagte Leistungen aufrechterhalten. Eine bereits bezahlte Zusatzdomain bleibt bis zum Ende ihrer eigenen bezahlten Periode verfügbar. Kein rückwirkender Preiswechsel, keine Doppelberechnung, keine vorzeitige Löschung. Ein früherer Transfer bleibt möglich. Separat abgeschlossene Domain- und E-Mail-Verträge bleiben unberührt.

**Beispiel.** Im Januar wurde eine zusätzliche Domain für ein volles Jahr zu 39,90 € bezahlt. Im März endet das Website-Abo. Die Domain bleibt bis zum Ende der bezahlten Jahresperiode verfügbar. Erst für eine anschließende ausdrücklich bestätigte eigenständige Verwaltung gilt als Startpreis 79,90 € für das folgende Jahr. Bei erneuter Website-Miete die dann gültigen Paketkonditionen zur nächsten Verlängerung berücksichtigen. Die bereits vom Anbieter berechnete Restlaufzeit einer inklusiven Hauptdomain und eine durch den Kunden separat bezahlte Jahresleistung unterscheiden. Endet etwa die Domainperiode vor der bezahlten Website-Laufzeit, ist der Übergang rechtzeitig zu klären. Die zugesagte Leistung bleibt bis zum bezahlten Ende geschuldet. Die konkrete Abwicklung ist [offen](../OPEN-QUESTIONS.md#p8--noch-offene-nachweise-auswahl).

---

## P8.18 · Reguläre Verlängerung oder drohender Domainverlust

**BESCHLOSSEN (Konzept)** · [DEC-P8-18-001](../decisions/REGISTER.md#dec-p8-18-001) · **PF-P8-18** · **GEPLANT**

| Vertragslage | Verhalten |
| --- | --- |
| Aktives ONE, BUSINESS oder PRO ohne gekündigte Domainbindung | Die von MAGICKS verwaltete enthaltene Standarddomain automatisch verlängern. Keine neue Kostenbestätigung für die enthaltene Leistung und keine Zusatzrechnung. |
| Aktive Zusatzdomain mit vereinbarter Verlängerung | Vorab Preis ankündigen. Nach vereinbarter Vorauszahlung zur Verlängerung 39,90 € jährlich als Startwert. |
| Eigenständige Domain mit vereinbarter Verlängerung | Vorab Preis ankündigen. Nach vereinbarter Vorauszahlung zur Verlängerung 79,90 € jährlich als Startwert. |
| Gekündigte Website oder einzeln gekündigte Domain | Nur die betroffene Verlängerungsautomatik deaktivieren. Bezahlte Zeit und unabhängige Verträge bleiben gemäß [P8.17](#p817--bezahlte-restlaufzeit-und-kündigung) erhalten. |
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

Im einfachen Modus externe Dienste verbinden, Weiterleitungen und Subdomains einrichten, Verifizierungseinträge hinzufügen und über MIA Hilfe erhalten. Den Expertenmodus mit vollständiger DNS-Verwaltung nur berechtigten Benutzern zugänglich machen. Änderungen vorab technisch prüfen, Auswirkungen auf Website, Verifizierung und bestehende Maildienste verständlich anzeigen, kritische Änderungen gemäß P0B.4 durch erneute Identitätsbestätigung schützen. Änderungshistorie und kontrollierte Wiederherstellung vorheriger Einstellungen vorsehen. Nach einer Änderung das Ergebnis prüfen.

Der Master Admin unterstützt zentral bei den von MAGICKS betreuten Domains, sieht Änderungen und Fehler im Rahmen seiner Rechte und kann kontrolliert eingreifen. Rechte und Zuständigkeit bei externen Domains nach P8.13 einhalten. MIA erteilt keine Berechtigung und erhält keine Geheimnisse. Die konkrete Oberfläche bleibt P10.

---

## P8.23 · Automatisches HTTPS und Zertifikatsverwaltung

**BESCHLOSSEN (Konzept)** · [DEC-P8-23-001](../decisions/REGISTER.md#dec-p8-23-001) · **PF-P8-23** · **GEPLANT**

Alle Website-Pakete umfassen HTTPS. Bevorzugte Planung mit Let's Encrypt und etablierter Zertifikatsverwaltung auf dem MAGICKS-VPS. Hauptdomains, Zusatzdomains, Subdomains und HTTPS-Weiterleitungen einbeziehen. Automatisierte Ausstellung, HTTP-Weiterleitung auf HTTPS und rechtzeitige Erneuerung. Keine gesonderte Zertifikatsgebühr. Spätere Cloudflare-Anbindung berücksichtigen.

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

**Grenze der lokalen Überwachung.** Grafana Cloud Free ist zum Start zurückgestellt. Es wird kein externer Dienst ersatzweise festgeschrieben. Unabhängige Außenüberwachung bleibt als geplanter, offener Ausbaupunkt. Bei einem vollständigen VPS-Ausfall können die lokale Überwachung und die Alarmierung gemeinsam ausfallen. Diese Lücke bleibt bis zu einer unabhängigen Außenüberwachung offen. Monitoring, Besucherstatistik nach P7A.9.12 und das Testlabor bleiben getrennte Aufgaben.

---

## P8.25 · Umfang der Sicherungen und Wiederherstellung

**BESCHLOSSEN (Konzept)** · [DEC-P8-25-001](../decisions/REGISTER.md#dec-p8-25-001) · **PF-P8-25** · **GEPLANT**

Für Datenbanken, Websites, Medien, Kundendateien und Systemkonfigurationen sind automatisierte, verschlüsselte Sicherungen außerhalb des produktiven VPS vorgesehen. Hinzu kommt eine regelmäßige Gesamtsicherung. Für die Datenbank gilt der **stündliche Startwert** aus [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle). Ein zweiter täglicher Datenbanksicherungslauf ist dafür nicht vorgeschrieben. Einzelprojekte müssen gezielt wiederherstellbar sein, ohne andere Mandanten oder aktuelle operative Zustände unkontrolliert zurückzusetzen.

Master Admin → **Backups & Wiederherstellung** mit letzter erfolgreicher Sicherung, Umfang, Speicherverbrauch, Kosten, Verlauf, Fehlern, manuell auslösbarer Sicherung und kontrollierter Wiederherstellung. Zielprojekt, Stand, Folgen, Rechte, Freigabe und Ergebnis nachvollziehbar machen. Verfügbarkeit der Notfallanleitung, des Backup-Zugangs und der nötigen Schlüssel unabhängig vom ausgefallenen Server einplanen. Keine Schlüssel in Doku, Agentenkontext oder Logs.

---

## P8.26 · Getrennter Backup-Speicher und Restic

**BESCHLOSSEN (Konzept)** · [DEC-P8-26-001](../decisions/REGISTER.md#dec-p8-26-001) · **PF-P8-26** · **GEPLANT**

Vorgesehen sind ein dedizierter MAGICKS-VPS bei Hostinger, die verfügbaren Hostinger-Sicherungen als zusätzliche Ebene sowie **Hetzner Storage Box BX11** mit geplantem Standort Deutschland und **Restic** für externe verschlüsselte Sicherungen. Übertragung geänderter Datenbestandteile, Integritätsprüfung und selektive Wiederherstellung einplanen. Zugriff auf Wiederherstellung und Löschung absichern. Snapshots eines Speichers sind keine zusätzliche unabhängige Kopie. Weder ein Kauf noch die Eignung einer konkreten Konfiguration ist bereits nachgewiesen.

**PLANWERT zum 30.12.2026** für die zusätzliche Box mit 1 TB sind 3,20 € netto monatlich bzw. 38,40 € netto jährlich. Keine Gesamtkosten des Betriebs. Preis, Verfügbarkeit, Bedingungen, Löschschutz und ausreichende Kapazität vor Beschaffung prüfen. Speicherentwicklung messen. Bei Bedarf Ausbau nach P7A.11.4. Prometheus und Grafana für Backup-Status und Fehler vorsehen. Der eventuelle spätere S3-kompatible Objektspeicher für den Betrieb ist eine gesonderte Entscheidung.

---

## P8.27 · Änderbare Sicherungs- und Aufbewahrungsintervalle

**BESCHLOSSEN (Konzept)** · [DEC-P8-27-001](../decisions/REGISTER.md#dec-p8-27-001) · **PF-P8-27** · **GEPLANT**

Alle folgenden Werte sind bestätigte **Startwerte**. Intervalle, Aufbewahrung und Warnschwellen sollen später ohne Codeänderung im Master Admin konfigurierbar sein. Rechte, Auswirkungen, Protokollierung und das noch zu prüfende Löschkonzept berücksichtigen.

| Sicherungsgegenstand | Startintervall |
| --- | --- |
| Datenbank | stündlich |
| Kundenwebsites | nach erfolgreicher Veröffentlichung oder Änderung |
| Bilder und Kundendateien | täglich |
| Systemkonfigurationen | täglich und vor kritischen Änderungen |
| Gesamtsystem | wöchentlich |

| Sicherungsreihe | Aufbewahrung |
| --- | --- |
| Stündliche Stände | 24 Stunden |
| Tägliche Stände | 14 Tage |
| Wöchentliche Stände | 4 Wochen |
| Monatliche Stände | 3 Monate |

Automatische Integritätsprüfungen, Warnungen bei fehlgeschlagenen Sicherungen, Schutz vor versehentlicher und unbefugter Löschung, Speicherüberwachung und monatliche Wiederherstellungstests anhand ausgewählter Projekte vorsehen. Prüfen, wie sich neu veröffentlichte Seiten einschließlich ihrer Medien konsistent wiederherstellen lassen. Die Zuordnung ereignisbezogener Stände zu Aufbewahrungsreihen, konkrete Sicherungstechnik, Last, Löschverfahren und maximal möglicher Datenverlust sind noch zu prüfen. Aus einem Intervall folgt keine garantierte Datenverlustgrenze.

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

Die drei Zeiten sind gestaffelte Zielwerte für denselben Ausfall. Keine Addition zu 14 Stunden. Keine garantierte Verfügbarkeit, keine zugesicherte Vertragsfrist und keine bereits nachgewiesene Wiederherstellungszeit. Startzeitpunkt der Messung, Erkennungszeit bei Ausfall der lokalen Überwachung, Reihenfolge technischer Abhängigkeiten, Bereitstellungszeiten und praktische Nachweise bleiben zu klären. P8.27 und spätere Wiederanlaufproben müssen die Annahmen überprüfen. Bedarfsgerechte Redundanz bleibt spätere Option nach Owner-Freigabe.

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
| P8.24 | [DEC-P8-24-001](../decisions/REGISTER.md#dec-p8-24-001) | **PF-P8-24** | **GEPLANT** | [P0B.1](../foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien), [MASTERPLAN P10](../MASTERPLAN.md#p10--master-admin--kundenportal-planung) | Viele Fehler mit derselben Ursache bündeln. Beim Komplettausfall des einzigen VPS ist die unabhängige Außenalarmierung noch offen. Keine aktivierte Grafana Cloud und keine zugesicherte Meldung aus dem ausgefallenen System. |
| P8.25 | [DEC-P8-25-001](../decisions/REGISTER.md#dec-p8-25-001) | **PF-P8-25** | **GEPLANT** | [P0B.11](../foundation/GRUNDLAGEN.md#p0b11--aufbewahrung), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) | Ein einzelnes Projekt aus einem Sicherungsstand wiederherstellen. Keine anderen Mandanten verändern. Aktuelle operative Daten und getroffene Schutzentscheidungen bewahren bzw. vor Freigabe abgleichen. |
| P8.26 | [DEC-P8-26-001](../decisions/REGISTER.md#dec-p8-26-001) | **PF-P8-26** | **GEPLANT** | [P7A.11.4](P7A-Evaluierung.md#p7a114--technisch-und-wirtschaftlich-begründeter-ausbau), [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung) | Der Originalserver und das Portal fehlen. Zugriff auf getrenntes Backup und notwendige Schlüssel ist über die Notfallvorsorge geplant. Beschaffung, tatsächlicher Zugriff und Wiederherstellung sind noch nicht nachgewiesen. |
| P8.27 | [DEC-P8-27-001](../decisions/REGISTER.md#dec-p8-27-001) | **PF-P8-27** | **GEPLANT** | [P1.7](P1-Produkt.md#p17--wiederherstellung), [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung), [P5.20](P5-Aenderungen.md#p520--kündigung-und-vertragsende) | Die aktive Historie von ONE ist abgelaufen. Ein älterer technischer Sicherungsstand erzeugt keine zusätzliche Kundenhistorie. Monatliche Wiederherstellungsproben und die 90 Tage nach Vertragsende getrennt prüfen. |
| P8.28 | [DEC-P8-28-001](../decisions/REGISTER.md#dec-p8-28-001) | **PF-P8-28** | **GEPLANT** | [P8.3](#p83--versionsbasierte-veröffentlichung-und-rückkehr-zum-letzten-sicheren-stand), [P8.24](#p824--überwachung-und-alarmierung), [P8.25](#p825--umfang-der-sicherungen-und-wiederherstellung), [P8.26](#p826--getrennter-backup-speicher-und-restic), [P8.27](#p827--änderbare-sicherungs--und-aufbewahrungsintervalle) | Komplettausfall ohne Zugriff auf den Master Admin. Wiederaufbau aus externem Stand, Abgleich offener Zahlungen und Domainaufträge, Web-, DNS- und HTTPS-Prüfung sowie Freigabe nachvollziehen. Ziele 2/4/8 Stunden einzeln auswerten, noch kein Ergebnis behaupten. |
