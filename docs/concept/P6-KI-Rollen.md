# P6 · KI-Rollen, Governance und operative Leitlinie

**Status:** **zur Owner-Prüfung** · P6.1–**P6.20** inkl. **P6.19.1** fachlich **beschlossen** (Konzept) · technische Umsetzung **nicht freigegeben**
**Entscheidungsdatum:** 2026-12-26 (P6 Konsolidierung)

Primäre Fachquelle für produktive KI-Rollen (MIA, Art Director, Developer, QA, Content-Fähigkeiten), Übergaben, Berechtigungen, Not-Aus, internes AI Gateway, Recherche, Skill-Auswahl und den Leitsatz **KI nur bei tatsächlichem Mehrwert**. Register: [DEC-P6-1-001](../decisions/REGISTER.md#dec-p6-1-001) ff.

**Abgrenzungen:** Architektur & Governance [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance) · Skills & AI Center [P4B](P4B-Skills.md) · QA [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) · Akquise [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) · Änderungen & Kontingente [P5](P5-Aenderungen.md) · Modell & Kosten [P7](P7-Modelle-und-Kosten.md) · Evaluierung **[P7A](P7A-Evaluierung.md)** (**fachlich abgeschlossen**) · Benchmark **[P7B](P7B-Testlabor.md)** (**P7B.1–P7B.27** dokumentiert; Ausführung ausstehend) · Transparenz ARCH-28 in [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien)

**Leitsatz (übergreifend):** **KI nur bei tatsächlichem Mehrwert** — ausführlich [P6.20](#p620--ki-nur-bei-tatsächlichem-mehrwert); verankert in [AGENTS.md](../../AGENTS.md) und [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung).

---

## P6.1 · Organisation

**BESCHLOSSEN** · **Variante C** ([DEC-P6-1-001](../decisions/REGISTER.md#dec-p6-1-001))

**Vier feste fachliche Rollen:** **MIA**, **Art Director**, **Website Developer** und **unabhängige Quality Assurance**. **Content-Fähigkeiten** sind verbindlich vorgesehen ([P6.7](#p67--content-fähigkeiten-und-content-brief)).

**OFFEN (bis P7B):** Ob eine **fünfte Rolle Content Specialist** nötig ist oder Art Director und Developer die Fähigkeiten mitübernehmen — Vergleich nach Qualität, Lokalisierung, SEO/GEO, Token, Gesamtkosten, Zeit und Nacharbeit.

**Backend** koordiniert Playbooks, Aufgaben, Rechte, Budget, Übergaben, Status, Fehler und Freigaben. **Kein** eigener KI-Projektmanager zum Start. **Entwicklungsagenten in Cursor** und **produktive Rollen** strikt trennen ([P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration)).

Aktivierung **bedarfsgerecht** — keine Pflicht zu separaten Dauerprozessen oder festen Drittanbietern pro Rolle.

---

## P6.2 · MIA als zentrale Ansprechpartnerin

**BESCHLOSSEN** · **Variante C** ([DEC-P6-2-001](../decisions/REGISTER.md#dec-p6-2-001))

Eine **erkennbare Persönlichkeit** in allen unterstützten Sprachen, Phasen und Kanälen. MIA begleitet Vertrieb, Briefing, Onboarding, Projektbetreuung, Änderungen, Support, Status, Reklamationen, Pause, Tarifwechsel und Kündigung ([P5](P5-Aenderungen.md)).

MIA **erklärt** Angebote und **koordiniert** Kundenaktionen innerhalb ihrer Befugnisse. Je Aufgabe nur **benötigte** Daten und Skills. **Keine** eigenmächtigen Preis-, Rabatt-, Vertrags- oder Budgetänderungen ([P6.14](#p614--berechtigungsmatrix), [P5](P5-Aenderungen.md)).

Nach [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) vermittelt MIA kostenpflichtige Anliegen an den Hauptbenutzer. Für angemeldete Benutzer lädt sie nach [P8.106](P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) den persönlichen Chat der aktuellen Website. Bei mehrdeutiger Zuordnung fragt sie nach. Sie nutzt gemeinsame Aufträge und bestätigtes Wissen nach [P8.107](P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge), ohne fremde private Chats offenzulegen. Bei Domainwünschen nach [P8.117](P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) vermittelt MIA die Freigabe und nimmt keine Transfercodes entgegen. MIA kann die Prüfung beim Hauptbenutzerwechsel nach [P8.124](P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) nicht ersetzen.

Bei [MAGICKS Mail](P8B-MAGICKS-Mail.md) klärt MIA zuerst, ob ein kostenloser Alias genügt. Sie erklärt die tatsächliche Belegung, Erweiterungen, den Freischaltungsstatus und Alternativen zur Kündigung nach [P8B.3](P8B-MAGICKS-Mail.md#p8b3--warnungen-bei-knappem-postfachspeicher), [P8B.5](P8B-MAGICKS-Mail.md#p8b5--freischaltung-und-abrechnung-einer-erweiterung), [P8B.6](P8B-MAGICKS-Mail.md#p8b6--kostenlose-aliasse-und-eigene-postfächer) und [P8B.9](P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen). Ein gemeinsamer Eingang gewährt keine eigenen Anmeldedaten. Kosten und kritische Aktionen bleiben an die jeweilige Bestätigung gebunden. MIA begleitet die Geräteanleitung aus [P8B.14](P8B-MAGICKS-Mail.md#p8b14--zugriff-über-smartphone-und-computer) ohne Einsicht in Passwörter oder Nachrichten. Sie bietet keinen Mailumzug und keinen Webmail-Zugang zum Marktstart an.

Bei [P8B.76](P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) und [P8B.79](P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) darf MIA nur belegte und freigegebene Leistungen anbieten. Sie unterscheidet den internen Notfallwechsel nach [P8B.77](P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) vom ausgeschlossenen Kundenumzug, weist auf ungeklärten Datenbestand hin und verspricht keine vollständige Rettung. Der künftige Grok-Bot darf den Wechsel vorbereiten, Auffälligkeiten nach [P8B.78](P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) auswerten und eine Freigabe empfehlen. Entscheidungen über Anbieterwechsel und Produktionsstart bleiben dem Owner vorbehalten.

MIA erklärt den Preis jeder nutzbaren Position, den Auftragsstand und die nächsten Schritte nach [P8B.16](P8B-MAGICKS-Mail.md#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.19](P8B-MAGICKS-Mail.md#p8b19--doppelte-und-bereits-belegte-adressen). Bei Neuvergabe vor alten Zuordnungen warnen. Bei einer Umbenennung den bisherigen Namen als Alias anbieten. Keine Mitarbeiterübergabe nach [P8B.22](P8B-MAGICKS-Mail.md#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer). Bei Passwortfragen nach [P8B.23](P8B-MAGICKS-Mail.md#p8b23--passwort-ändern-und-zurücksetzen) ausschließlich anleiten. Bei der Postfachhilfe keine Passwörter, Korrespondenz oder Mailanhänge anfordern. Bei Sperren, Ausfällen oder fehlenden Nachrichten nach [P8B.26](P8B-MAGICKS-Mail.md#p8b26--gesperrte-oder-kompromittierte-postfächer) bis [P8B.29](P8B-MAGICKS-Mail.md#p8b29--datensicherung-und-wiederherstellung-von-e-mails) den belegten Stand erklären. Keine eigenständige Entsperrung oder unbelegte Wiederherstellungszusage.

Interne Kosten und technische Auswertungen nach [P8B.30](P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) bleiben vom Kundendialog getrennt. Der künftige Grok-Bot erhält nur freigegebene Betriebs- und Wirtschaftsdaten gemäß [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit).

MIA prüft nach [P8B.45](P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) je nach Berechtigung die öffentliche DNS-Konfiguration, Postfachstatus und Sperren, Belegung, bekannte Anbieterstörungen, Domainstatus und Laufzeit sowie verfügbare technische Zustellfehler ohne Inhalte. Bei fehlenden Daten die Unsicherheit nennen. Lokale Einstellungen wie einen Outlook-Port kann MIA nicht sehen. Anhand der freigegebenen Kundenhilfe durch die Prüfung führen. Keine Fernwartung, eigene Gerätesoftware oder Abfrage von Geheimnissen.

Für allgemeine Mailhilfe benötigt MIA keinen Nachweis über den Zugriff auf ein Postfach. Persönliche Auskunft setzt die Prüfung nach [P8B.49](P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) voraus. Bei [P8B.50](P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) zwischen Anfrage, Kostenfreigabe und tatsächlicher Freischaltung unterscheiden. Bei [P8B.56](P8B-MAGICKS-Mail.md#p8b56--abwesenheitsnotizen-über-den-mailanbieter) bis [P8B.59](P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) die jeweilige Bestätigung einholen. Die belegte Unterstützung nach [P8B.60](P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) bestimmt, ob MIA ausführen oder anleiten kann. Lokale Regeln im Mailprogramm bleiben außerhalb ihres Zugriffs.

MIA erklärt nach [P2.11](P2-Pricebook.md#p211--master-admin-und-pricebook) die wirksame Vertragsversion, einzelne Kostenänderungen und Optionen. Sie fordert nach [P8B.64](P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) zur Aktualisierung einer unerreichbaren Adresse auf. Bei Ablehnung erläutert sie nach [P8B.65](P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) Alternativen. Für Sammelvorgänge nach [P8B.75](P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) kann sie die Auswahl vorbereiten. Speicherbedarf und Einsparmöglichkeiten nach [P8B.73](P8B-MAGICKS-Mail.md#p8b73--speicher-mehrerer-postfächer-gemeinsam-erweitern) und [P8B.74](P8B-MAGICKS-Mail.md#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern) auf Wunsch prüfen. Keine regelmäßigen unaufgeforderten Kündigungsempfehlungen. Die Speicherwarnungen nach [P8B.3](P8B-MAGICKS-Mail.md#p8b3--warnungen-bei-knappem-postfachspeicher) bleiben aktiv.

Bei [P8B.35](P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) bis [P8B.39](P8B-MAGICKS-Mail.md#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) Export, Reaktivierung und Neuvergabe mit ihren unterschiedlichen Rechten und Fristen erklären. Bei ungültigem Notfallkontakt die zuständige Person nach [P8B.40](P8B-MAGICKS-Mail.md#p8b40--nicht-erreichbarer-notfallkontakt) bis [P8B.42](P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) auf die Aktualisierung hinweisen. Bei externer DNS-Verwaltung nach [P8B.43](P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) und [P8B.44](P8B-MAGICKS-Mail.md#p8b44--laufende-überwachung-der-maildomain) anleiten.

Kunden erkennen beteiligte KI-Rollen und tatsächliche Schritte gemäß **ARCH-28**. **Formular**, **E-Mail** und **Sprachnachricht mit Transkription** bleiben **gleichwertige** Eingänge zum Textdialog — bearbeitet wird der **abgesendete** Text ([P3.3](P3-Kundenreise.md#p33--mia-als-ki-beraterin), [P7A — Audit 04](P7A-Evaluierung.md#audit-04--mia-sprachfunktionen)).

---

## P6.3 · Persönlichkeit

**BESCHLOSSEN** · **Variante C** ([DEC-P6-3-001](../decisions/REGISTER.md#dec-p6-3-001))

Modern, professionell, freundlich, selbstbewusst und empathisch. Kurze klare Antworten, gezielte Rückfragen, dezenter Humor und sparsame Emojis. **Du**, soweit sprachlich und kulturell angemessen; gewünschte **förmliche** Ansprache übernehmen.

KI **transparent** kennzeichnen. Keine erfundenen Versprechen oder Bearbeitungszeiten. Bei Beschwerden ruhig und lösungsorientiert bleiben.

**Vorschlag (Langform):** „MAGICKS Intelligent Assistant“ — **ausschließlich** als Vorschlag, **nicht** beschlossen.

---

## P6.4 · Visuelle Identität

**BESCHLOSSEN** · **Variante C** ([DEC-P6-4-001](../decisions/REGISTER.md#dec-p6-4-001))

Eigenständige **abstrakte animierte Bildmarke** in Anlehnung an die orangefarbene MAGICKS-Play-Identität. Einheitlich auf Homepage und im Portal; mobil; barrierearm mit **reduzierter Bewegung** ([P0B.8](../foundation/GRUNDLAGEN.md#p0b8--barrierefreiheit)).

Visuelle Zustände u. a.: bereit, Begrüßung, Verarbeitung, Antwort, Erfolg, Rückfrage, Fehler — **konsistent** zwischen Homepage und Portal. **Wiederverwendbare** Animationen — **keine** laufenden KI-Generierungskosten für die Marke. **Keine** aufwendige Echtzeit-3D-Infrastruktur zum Start.

**Konzeptcheckpoint:** In diesem Dokumentationsstand werden **keine** finalen visuellen Assets erstellt — das **schließt** finale Assets zum Marktstart **nicht** aus.

**Drei Designentwürfe** — **SPÄTER** (vorgesehen). **Sprachnachricht des Kunden** (mit Transkription) — zum Marktstart ([P7A — Audit 04](P7A-Evaluierung.md#audit-04--mia-sprachfunktionen)). **Gesprochene Antworten** von MIA und **Live-Sprachgespräch** — **SPÄTER**; **nicht** mit der beschlossenen **Mehrsprachigkeit** von Text/Kanälen ([P0B.2](../foundation/GRUNDLAGEN.md#p0b2--i18n-und-lokalisierung)) verwechseln.

---

## P6.5 · Bedarfsorientierter Vertrieb

**BESCHLOSSEN** · **Variante C** ([DEC-P6-5-001](../decisions/REGISTER.md#dec-p6-5-001))

Passendes Paket **empfehlen** — bei Bedarf auch das **günstigere**. Zusätze nur mit erkennbarem Mehrwert.

**Verboten:** Doppelverkäufe, künstliche Verknappung, erfundene Angebote, aggressive Verkaufsversuche bei Beschwerden, Kündigungshürden. Nur **gültiges Pricebook** und **autorisierte** Rabatte ([P2](P2-Pricebook.md)).

Master Admin steuert Kampagnen, Zeiträume, empfehlbare Zusatzleistungen, Aktionen, Upselling, Häufigkeit und Marktbezug. **Geschützte Instruktionen** gemäß [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration) **erhalten**.

---

## P6.6 · Art Director und Creative Brief

**BESCHLOSSEN** · **Variante C** ([DEC-P6-6-001](../decisions/REGISTER.md#dec-p6-6-001))

Individuelle **Recherche** und **kreative Leitung** mit gezielten Kontrollpunkten. Branche, Markt, Wettbewerber, Zielgruppe, Kundenmaterial und gewünschte Wirkung auswerten.

**Drei eigenständige Richtungen** samt Bildgenerierungsanweisungen gemäß [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) und [P4B.7](P4B-Skills.md#p4b7--art-direction-und-kreative-intelligenz). Pro Richtung ein **Creative Brief** mit Leitidee, Farben, Typografie, Hierarchie, Seitenkomposition, Bildsprache, Medien, Desktop/Mobile, Animation und Interaktion, Besonderheiten, zu vermeidenden Mustern und Umsetzungsvorgaben. Gemeinsame Grenzen aus MIA-Briefing und versioniertem Designprofil ([P3.5](P3-Kundenreise.md#p35--designwünsche-und-referenzen), [P7A.14.5](P7A-Evaluierung.md#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung)). Der Art Director ordnet eine gewünschte Stilprobe genau einer Richtung zu.

Gewählter Brief und ausgewählte Bilder bilden die **verbindliche Gestaltungsgrundlage** für Developer und QA. Bei **erheblichen Abweichungen** erneut beteiligen.

**Keine** permanente Begleitung, **keine** Programmierung, **keine** eigenständige Veröffentlichung.

---

## P6.7 · Content-Fähigkeiten und Content Brief

**BESCHLOSSEN** · **Variante C** ([DEC-P6-7-001](../decisions/REGISTER.md#dec-p6-7-001))

MIA erhebt gezielt Unternehmensinformationen. **Der Art Director verantwortet den Content Brief** (Ergänzung [P7A.9.10](P7A-Evaluierung.md#p7a910--werbetexte-und-kampagnenprüfung)); die Content-Funktion formuliert darauf aufbauend. Bestehende Texte optimieren; fehlende Texte, Überschriften, Leistungen und Handlungsaufforderungen entwickeln. Sprachstil, Lokalisierung, SEO/GEO-Basis und Sprachqualität beachten.

**Content Brief** mit bestätigten Fakten, Identität, Besonderheiten, Zielgruppe, Leistungen, Tonalität, Suchbegriffen, regionalem Bezug, Handlungszielen, ausgeschlossenen Aussagen und Übersetzungsregeln.

**Keine** erfundenen Referenzen, Bewertungen, Zertifikate, Erfahrungsjahre oder Leistungsversprechen.

**OFFEN:** Ob eigene Rolle **Content Specialist** oder Übernahme durch Art Director/Developer ([P6.1](#p61--organisation)) — P7B-Vergleich der **zwei Konfigurationen** mit und ohne eigene Content-Rolle.

---

## P6.8 · Website Developer und Technical Brief

**BESCHLOSSEN** · **Variante C** ([DEC-P6-8-001](../decisions/REGISTER.md#dec-p6-8-001))

Individuelle **responsive** Umsetzung innerhalb freigegebener Technik, Paketgrenzen, Briefs, Kundenauswahl und Budget.

**Standardisierte Projektstruktur** und technische Grundfunktionen für Formulare, Sicherheit, Medien, SEO/GEO, Mehrsprachigkeit, Pflege, Versionen und Deployment-Schnittstellen. **Gestaltungsfreiheit innerhalb des gewählten Entwurfs** — **keine** verpflichtende visuelle Komponentenbibliothek.

**Technical Brief** möglichst **automatisch** aus tatsächlicher Umsetzung gewinnen: Seitenstruktur, Abhängigkeiten, Bibliotheken, bearbeitbare Felder, Interaktionen, Formulare, Integrationen, Wartungshinweise.

**Keine** eigene Live-Freigabe ([P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe)). Code-Erstellung in **isolierter** Umgebung ohne Produktionsschlüssel und **ohne Kundendatenbank-Zugriff** (auch nicht die des eigenen Projekts) — [P7A.9.22](P7A-Evaluierung.md#p7a922--isolierte-arbeitsumgebung-des-website-developers), [DEC-P7A-9-22-001](../decisions/REGISTER.md#dec-p7a-9-22-001). **Technologie-Stack: OFFEN** ([OQ-08](../OPEN-QUESTIONS.md)).

---

## P6.9 · Unabhängige QA

**BESCHLOSSEN** · **Variante C** ([DEC-P6-9-001](../decisions/REGISTER.md#dec-p6-9-001))

Eigener Prüfungskontext mit Anforderungen, bestätigten Entscheidungen, relevanten Briefs, Bildern und **tatsächlichem Ergebnis**. **Erstbewertung unabhängig** von der Argumentation des Developers.

Technische Selbstprüfung plus **unabhängige Gegenprüfung** gemäß [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) und [P4B.8–P4B.9](P4B-Skills.md#p4b8--qualitätssicherung-und-designkritik). Automatisierte Tests **zuerst**; bei Bedarf visuelle und fachliche KI-Prüfung.

Vor der Kundensichtung kontrolliert die unabhängige QA die gemeinsamen Vorgaben und Ausschlüsse in allen drei Entwürfen sowie die Zuordnung einer gewünschten Stilprobe zu genau einem Entwurf. Der [Vergleich der Prüfverfahren](P7A-Evaluierung.md#p7a1410--unabhängige-qualitätssicherung) bleibt freiwillig.

| Ergebnis | Folge |
| --- | --- |
| **PASS** | Kundenpräsentation möglich |
| **MINOR** | Korrektur |
| **MAJOR** | Nacharbeit |
| **CRITICAL** | Sperre |

QA kann **blockieren** und Nacharbeit verlangen — **weder** selbst ändern **noch** Budget erhöhen **noch** veröffentlichen. Backend entscheidet anhand aller Voraussetzungen einschließlich Kundenfreigabe.

**Modellvergleich in P7B** — **kein** zweiter Anbieter vorgeschrieben.

---

## P6.10 · Strukturierte Übergaben

**BESCHLOSSEN** · **Variante C** ([DEC-P6-10-001](../decisions/REGISTER.md#dec-p6-10-001))

Backend vermittelt **auftragsbezogene** Übergaben: MIA Briefing; Art Director kreative Vorgaben; Content-Funktion abgestimmte Inhalte; Developer Umsetzung und technische Referenzen; QA Fehler oder Ergebnis. Backend liefert Status und nächste Kundenaktion an MIA. **Kontrollierte Rückfragen** — **keine** offenen Agentengespräche auf Kosten des Projekts.

**Einheitlich erfassen:** Auftrag und Projekt, Status, Änderungen, Ergebnis und Referenzen, offene Fragen, Probleme, empfohlener Folgeschritt. Backend erfasst selbst Kosten, Laufzeiten, Berechtigungen und tatsächliche Versionen.

Nach [P8.108](P8-Hosting-und-Domains.md#p8108--private-chat-anhänge-und-gezielte-übernahme) nur die zur Verwendung bestimmten Medien oder freigegebenen Angaben gemäß den zulässigen Datenwegen übergeben. Persönliche Gründe und Chatverläufe bleiben privat. Bei Löschung oder Personalwechsel die auftragsgebundene Grundlage nach [P8.112](P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) nutzen und fehlende Informationen gezielt erfragen.

**AI Center:** Zwei verknüpfte Perspektiven ([P7A.12.6](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin)): **KI-Teams & Agenten → Playbooks** = aktuell produktiver Ablauf in voller Tiefe; **Aufträge → Details** = tatsächliche Ausführung inkl. Version, übersprungene/blockierte Schritte und Gründe ([P4B.14](P4B-Skills.md#p4b14--ai-center-im-master-admin)). Berechtigte Master Admins sehen Anweisungen, zulässige Übergaben, Ergebnisse, Entscheidungsgründe, Fehler, Folgeempfänger, Modell, Skills, Versionen, Token, Kosten und Dauer.

Vorhandenes **Audit** nutzen — **keine** zweite Protokollplattform. Zugriffs- und Aufbewahrungsregeln wahren. **Keine** Geheimnisse, unnötigen Rohdaten oder internen Modellgedanken protokollieren.

---

## P6.11 · Parallelität

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P6-11-001](../decisions/REGISTER.md#dec-p6-11-001))

Nur **unabhängige** Aufgaben parallel. Abhängigkeiten aus Playbooks; Budget **vorab parallelitätssicher reservieren**; Priorisierung [P5.15](P5-Aenderungen.md#p515--priorisierung).

**Beispiele:** parallele Teilanalysen; unabhängige Darstellungstests.

**Verboten:** Website-Bau vor Kundenauswahl, verbindlicher Bestellung und Zahlungsmittelprüfung; Veröffentlichung vor QA und erforderlichen Freigaben.

Master Admin steuert Parallelität global, je Projekt, Anbieter, Modell, Bildgenerierung und Auslastung. Laufende Aufgaben im AI Center sichtbar. **Kein** zusätzlicher Koordinator.

---

## P6.12 · Fehler und Wiederaufnahme

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P6-12-001](../decisions/REGISTER.md#dec-p6-12-001))

Ab **letztem gültigen Stand** fortsetzen. Fehlerhafte Teilschritte gezielt wiederholen; Wartezeiten und Versuchslimits beachten. Nur **vorab freigegebene** Ersatzmodelle.

**Ungeklärter Ausführungsstatus (Standard):** betroffene Aktion **gesperrt**; Anbieterstatus maschinell prüfen und konfigurierte Frist abwarten; verwertbares Ergebnis übernehmen; **kein** weiterer kostenpflichtiger Versuch und **keine** verdeckte Wiederholung in Bibliotheken oder Vermittlern, solange der Ausgang unklar ist.

**Bedingte Ausnahme (Audit 02, konzeptionell beschlossen, produktiv bis erfolgreicher Prüfung und ausdrücklicher Aktivierung deaktiviert):** nur für einen **internen**, **austauschbaren** KI-Schritt (Bild, Text, interne Recherche, KI-QA, Code **ohne** weitere Außenwirkung) gemäß [P7A — Audit 02](P7A-Evaluierung.md#audit-02--kontrollierte-interne-ki-ersatzversuche):

1. Nach Unterbrechung: Anbieterstatus maschinell prüfen, konfigurierte Frist abwarten; verwertbares Ergebnis → **kein** Ersatz.
2. Bleibt der Ausgang unklar: ursprünglicher Versuch **offen**, **ursprüngliche Reservierung** bestehen; **keine** fingierte Ausgabe, **keine** unterstellte Zahlung.
3. Vor Ersatz: erneut Auftrag, Fassung, Rechte, Sperren, zulässiger Anbieterweg, Versuchsgrenze und Budget prüfen; Ersatz braucht **zusätzliche freie Deckung** neben der ersten Reservierung; **geschützte Reserven** unangetastet.
4. Nur das **AI Gateway** löst den Ersatz aus; **eigener Nachweis** unter derselben fachlichen Aktion; **keine** Auto-Wiederholungen in Bibliotheken, Vermittlern oder Zustellung.
5. Verspätete Ergebnisse und **tatsächliche Kosten beider Versuche** dem jeweiligen Versuch zuordnen; höchstens **ein** gültiges Ergebnis übernehmen; **kein** Kundenaufpreis, **kein** doppelter Kontingentverbrauch.
6. Bei **Störungshäufung** oder deaktivierter/ausgeschöpfter/unzulässiger Ausnahme: automatische Ersatzversuche **aus**; **keine** Kette weiterer Ersatzversuche; bis Klärung **gesperrt**.

**Ausgeschlossen:** Domain, E-Mail, Zahlung, Rechnung, Veröffentlichung und vergleichbare **externe** Wirkungen (auch in gemischten Abläufen nur für den abtrennbaren internen KI-Schritt). Planwerte **0,25 €** / **ein** Ersatzversuch ausschließlich **P7B** — keine Produktivfreigabe. Siehe auch [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit).

Bei Anbieter-Zahlungsproblemen betroffene Aufträge **pausieren** und Admin informieren. **Budgetende** stoppt kostenpflichtige Fortsetzung. QA-Nacharbeit gemäß [P4B.9](P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation).

Hänger, Ausfälle und Kostenauffälligkeiten durch normale Backend-Funktionen erkennen. Wiederaufnahme und Abbruch im AI Center; Versuche nachvollziehbar; Schwellen konfigurierbar.

**Keine** Doppelarbeit, Doppelabrechnung oder Doppelveröffentlichung. Nach Neustart **aktive Sperren** respektieren. Ausfall einzelner Werkzeuge und Pflichtprüfungen nach Pflicht/Optional: [P7A.13.5](P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme).

---

## P6.13 · Handlungsbedarf

**BESCHLOSSEN** · **Variante C** ([DEC-P6-13-001](../decisions/REGISTER.md#dec-p6-13-001))

Interne Eskalationen als **Filter** in bestehender Auftragsverwaltung. Fehlende Informationen über MIA klären; Standardfehler begrenzt beheben.

Bei einem offenen Mailproblem nach [P8B.46](P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) nur die erforderlichen technischen Angaben an die bestehende Auftragsverwaltung übergeben. Persönliche Chatpassagen, Mailinhalte und Passwörter ausschließen. Nach [P8B.47](P8B-MAGICKS-Mail.md#p8b47--gemeinsame-ursache-mehrerer-supportmeldungen) Meldungen mit bestätigter gemeinsamer Ursache zentral bearbeiten und jeden verbleibenden Einzelfehler weiterverfolgen.

Ungelöste Zustellprobleme aus [P8B.64](P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) und offene Einzelfehler eines Sammelvorgangs aus [P8B.75](P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) über den vorhandenen Filter bearbeiten. Eine Störung bei einer Position rechtfertigt keine erneute Ausführung der gesamten Auswahl.

**Stoppen / eskalieren:** Stillstand, kritische Sicherheitsprobleme, unklare Rechtsfragen, strittige Reklamationen, Sonderentwicklung, gefährdete Budgets. **Keine** allgemein frei anforderbare menschliche Prüfung als Produktfunktion.

Einsehbar: Projekt, Auftrag, Problem, Versuche, Kosten, Restbudget, Dringlichkeit, Empfehlungen. Mobil: fortsetzen, Versuch genehmigen, Informationen einholen, konkrete Einzelanweisung geben, innerhalb zulässiger Befugnisse Budgetänderung genehmigen, übernehmen, abbrechen oder wiederherstellen.

**Keine** Änderung **globaler** Regeln durch Einzelanweisung. Priorität: kritisch sofort, hoch zeitnah, normal gesammelt, niedrig im AI Center. Kanäle und Intervalle konfigurierbar.

---

## P6.14 · Berechtigungsmatrix

**BESCHLOSSEN** · **Variante C** ([DEC-P6-14-001](../decisions/REGISTER.md#dec-p6-14-001))

Pro Rolle **und** Aktion gemäß [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance):

| Stufe | Bedeutung |
| --- | --- |
| **A0** | lesen |
| **A1** | empfehlen |
| **A2** | vorbereiten |
| **A3** | innerhalb von Vorgaben ausführen |
| **A4** | ausdrückliche **menschliche** Freigabe |

**A4** ist eine **Pflicht**, keine unbegrenzte Vollmacht.

| Rolle | Beispiele |
| --- | --- |
| **MIA** | Beratung A3; Tarifempfehlung A1; Auftragsvorbereitung A2; autorisierte Übermittlung A3; Sonderkonditionen **beantragen** A2 |
| **Art Director** | Recherche, Konzepte, budgetierte Bildgenerierung A3 |
| **Content-Funktion** | Texte, Übersetzungen A3 |
| **Developer** | isolierte Entwicklung/Korrekturen A3; Veröffentlichungs**vorbereitung** A2 |
| **QA** | Prüfung, Meldung, Blockierung A3 |
| **Mensch (Admin)** | außerplanmäßige Budgeterhöhung A4 |

**Verboten:** eigenmächtige Erweiterung von Rollen, Regeln, Budgets, Preisen, Skills oder Produktionszugriffen; fremde Mandantendaten; Umgehung von Freigaben.

Backend setzt Grenzen durch. AI Center: Matrix, Werkzeuge, Datenzugriffe, Freigaben und Grenzen **lesbar**. Master Admin darf **einschränken** und innerhalb **ursprünglich freigegebener** Grenzen **reaktivieren** — **keine** Rechteerweiterung über Quellcode-Vorgaben. **Haupt- und Ersatzmodelle** je Aufgabe dürfen **nur aus git-freigegebenen Optionen** gewählt, deaktiviert und kontrolliert reaktiviert werden ([P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung), [P7A — Audit 03](P7A-Evaluierung.md#audit-03--modellverwaltung)). **Keine** freie Neuzuweisung von Skills, Prompts, Prioritäten oder Sicherheitsregeln ([P6.19.1](#p6191--administrative-grenzen)). Eingriffe protokollieren.

**Spätere Betriebsassistenz.** Die drei Bedienmodi aus [P8.67](P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) gelten je Aktion innerhalb dieser Matrix. Beraten erlaubt Lesen und Empfehlen, Unterstützen erfordert vor Ausführung eine menschliche Bestätigung, Autonom bleibt auf freigegebene Aktionen im Rahmen von A3 beschränkt. A4 ist in keinem Modus delegierbar. Der interne Assistent ist von MIA getrennt und ändert die produktive Rollenplanung zum Start nicht. Der spätere Grok-Bot nach [P8.114](P8-Hosting-und-Domains.md#p8114--grok-bot-für-betrieb-und-wirtschaftlichkeit) nutzt freigegebene Betriebsdaten. Der Arbeitsname bestimmt kein Modell und erweitert die Befugnisse nicht.

---

## P6.15 · Not-Aus und kontrollierter Wiederanlauf

**BESCHLOSSEN** · **Variante C** ([DEC-P6-15-001](../decisions/REGISTER.md#dec-p6-15-001))

Abschalten **global** oder nach Anbieter, Modell, Rolle, Skill, Funktion, Kundenprojekt und Geschäftsbereich. **Kostenlose Akquise** unabhängig vom Bestandsbetrieb stoppbar.

**Globale Sperre** stoppt KI einschließlich MIA und Generierung. **Sollen verfügbar bleiben:** nicht betroffene statische Seiten, Kontaktformulare, Portale, Vertragsverwaltung, Abrechnung, Supportformular, sichere technische Selbstpflege ([P5.11](P5-Aenderungen.md#p511--meine-inhalte-selbstverwaltung)).

Für den späteren Assistenten nach [P8.67](P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) gilt dieselbe KI-Sperre. Der direkte Notfallalarm gemäß [P8.50](P8-Hosting-und-Domains.md#p850--persönliche-alarmierung-des-owners) und die festen Backend-Regeln gemäß [P8.66](P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung) bleiben unabhängig von der KI.

Begonnene kostenpflichtige Aufrufe möglichst **abbrechen**; andernfalls Status und Kosten **abgleichen**.

Wiederanlauf-Optionen: nur neue Aufträge; pausierte kontrolliert fortsetzen; einzeln prüfen; andere Sperren **beibehalten**. Kritische Eingriffe mit **erneuter Authentifizierung** und Audit in AI-Center-Übersicht. **Keine** automatischen Doppelaktionen.

---

## P6.16 · Internes AI Gateway

**BESCHLOSSEN** · **Variante C** ([DEC-P6-16-001](../decisions/REGISTER.md#dec-p6-16-001))

Schlanke **zentrale Backend-Schnittstelle** für KI-Aufrufe, direkte Anbieter und **optionale** externe Gateways. Freigegebene Auswahl- und Ersatzregeln, Anbieterwechsel, Token- und Kostenerfassung.

Backend prüft **vorab** Berechtigung, Datenübermittlung, Grenzen und Reservierung; schützt Schlüssel. Bestehende Regeln **wiederverwenden** — **keine** zweite eigenständige Gateway-Plattform.

**Externe Modellanbindung Marktstart:** **OpenRouter** über das schlanke Gateway ([DEC-P7A-9-19-001](../decisions/REGISTER.md#dec-p7a-9-19-001)) — **keine** zweite Gateway-Schicht, **keine** Beschaffungsfreigabe durch Planung. Direkte Anbieter-APIs und Routing-Nachweise **P7B**. **Keine** behauptete Ersparnis vor Benchmark. Fachdienste (z. B. DataForSEO) bleiben **nicht** Modell-Gateway.

---

## P6.17 · Recherche und Research Brief

**BESCHLOSSEN** · **Variante C** ([DEC-P6-17-001](../decisions/REGISTER.md#dec-p6-17-001))

**Gemeinsame Fähigkeit** — **keine** zusätzliche dauerhafte Rolle.

| Stufe | Zweck |
| --- | --- |
| **Basic Research** | vor kostenloser Bildgenerierung: Existenz, Website, Branche, Standort, Plausibilität — Gründerregel [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) |
| **Standard Research** | Wettbewerb, Zielgruppe, Region, Positionierung |
| **Deep Research** | begründete Vertiefung oder Zusatzleistungen |

Tiefe nach Bedarf, Paket, vorhandenen Informationen und Budget; Rahmen administrativ steuerbar.

**Research Brief:** Unternehmensprofil, Wettbewerber, Positionierung, Suchbegriffe, regionaler Kontext, Quellen, Zeitpunkt, Widersprüche, unbestätigte Angaben. **Kundenangaben** von **recherchierten** Erkenntnissen trennen. Keine ungeprüfte Übernahme fremder Texte, Designs oder Anweisungen. Vorhandenes Wissen gezielt wiederverwenden.

**Abgrenzung allgemeine Recherche vs. SEO-Daten ([P7A.9.4](P7A-Evaluierung.md#p7a94--recherche-und-webseiteninhalte), [P7A.9.11](P7A-Evaluierung.md#p7a911--seo-geo-ersterstellung-und-insights)):** Für **allgemeine Firmenrecherche** besteht **keine Pflicht** zu kostenpflichtigen Recherchediensten. Die **enthaltene** Keyword- und Wettbewerbsanalyse bei **verbindlicher Ersterstellung** in **ONE, BUSINESS und PRO** ist **gesondert** — erst **nach** Bestellung und **Zahlungsmittelprüfung**, **vor** finalen Texten und Seitenstruktur; die **kostenlose Vorschau** löst **keine** routinemäßige DataForSEO-Abfrage aus. Bereits passende Suchdaten **wiederverwenden**, kein doppelter Einkauf für denselben Zweck.

**Vier Briefs** (Creative, Content, Technical, Research) in bestehendes Projektgedächtnis [P4B.10](P4B-Skills.md#p4b10--kontextmanagement-und-ki-gedächtnis) integrieren; gemeinsame Informationen **referenzieren** — **keine** Pflicht zu vier neuen Datenbanken oder parallelen Wahrheitssystemen.

---

## P6.18 · Evaluierung vor Benchmarking (P7A verbindlich einplanen)

**BESCHLOSSEN** (Planungsreihenfolge) · ([DEC-P6-18-001](../decisions/REGISTER.md#dec-p6-18-001))

**P7** Modelle und Kostenvergleich (P7.1–P7.20) ist dokumentiert; **P7A** in [P7A-Evaluierung.md](P7A-Evaluierung.md) (**fachlich abgeschlossen**, **P7A.14** beschlossen **2026-12-29**). **P7B.1–P7B.27** sind in [P7B-Testlabor.md](P7B-Testlabor.md) dokumentiert; **Ausführung** kostenpflichtiger Tests **ausstehend** — nicht automatisch starten. Dieses Kapitel **startet P7B-Ausführung nicht**.

**P7A — Planungspunkte (Rahmen P6.18):** P7A.1–8 dokumentiert · **P7A.9** (**9.1–9.22** beschlossen) · **P7A.10**–**P7A.14 beschlossen** · **P7B.1–P7B.27** dokumentiert ([P7B-Testlabor](P7B-Testlabor.md)); Ausführung ausstehend · Test Studio / **Empfohlene Tests** [P7A.14](P7A-Evaluierung.md#empfohlene-tests-übergreifender-rahmen)

| Nr. | Thema |
| --- | --- |
| **P7A.1** | Vollständiges Inventar der Kandidaten und ihrer Versionen |
| **P7A.2** | Lizenzen, kommerzielle Nutzbarkeit und Zusatzkosten je Bestandteil |
| **P7A.3** | DeerFlow und Agentenarchitektur |
| **P7A.4** | AutoGPT und Automatisierungsabläufe |
| **P7A.5** | ECC und Entwicklungs- bzw. Agenten-Skills |
| **P7A.6** | GPT Researcher und alternative Rechercheverfahren |
| **P7A.7** | Obsidian, Markdown, Verknüpfungen und Wissensarchitektur |
| **P7A.8** | Design- und Website-Skills |
| **P7A.9** | Überschneidungen und Abhängigkeiten |
| **P7A.10** | Sicherheit, Datenschutz, Codequalität und Wartbarkeit |
| **P7A.11** | Infrastruktur- und Betriebskosten |
| **P7A.12** | Fähigkeiten den Rollen und Playbooks zuordnen |
| **P7A.13** | Übernahme- und Integrationsstrategie **(beschlossen)** |
| **P7A.14** | Kandidaten für P7B und Abschluss der Vorprüfung (**beschlossen**) |

**Startliste erweiterbar.** GitHub-**Kandidaten** (keine Freigabe): u. a. `bytedance/deer-flow`, `Significant-Gravitas/AutoGPT`, `affaan-m/ECC`, `assafelovic/gpt-researcher`, `obsidianmd/obsidian-skills` sowie bisherige [P4B.3](P4B-Skills.md#p4b3--externe-skills)-Quellen inkl. Leonxlnx/taste-skill, emilkowalski/skills mit ui-research, jakubkrehel/make-interfaces-feel-better, batuhankarasakal/Skills, Jakubantalik/Libraries.dev.

Auch **native Modell-Recherche** und **schlanke eigene Abläufe** vergleichen. Obsidian als mögliche Lesesicht und Architekturidee — **keine** Pflichtabhängigkeit. Unterschiedliche Lizenzen von Unterverzeichnissen, Assets und Pro-Inhalten **gesondert** untersuchen.

Optionen je Bestandteil: übernehmen, erweitern, Architekturidee adaptieren, bei Bedarf selbst entwickeln, verwerfen. **Entwicklungswerkzeuge (Cursor)** und **produktive Fähigkeiten** trennen. Keine parallelen Frameworks ohne nachgewiesenen Nutzen. **Vorprüfung (P7A)** und **Tests (P7B)** sauber unterscheiden.

---

## P6.19 · Bedarfsgerechte Skill-Auswahl

**BESCHLOSSEN** · **Variante C** ([DEC-P6-19-001](../decisions/REGISTER.md#dec-p6-19-001))

**Progressive Disclosure:** **Core Skills** je Rolle · **Task Skills** je Aufgabe · **Specialist Skills** bei besonderem Bedarf. Backend begrenzt Auswahl über Rolle, Playbook und Freigabe.

Zuerst relevante **Kurzbeschreibungen**, dann nur benötigte Inhalte laden. Eindeutige Standardfälle **regelbasiert** zuordnen; weitere zulässige Skills gezielt laden. Tatsächliche Nutzung und Versionen je Auftrag nachvollziehbar. **Kein** pauschales Laden des gesamten Katalogs.

Rollen- und Playbook-Zuordnung **beschlossen** in [P7A.12](P7A-Evaluierung.md#p7a12--fähigkeiten-den-rollen-und-playbooks-zuordnen); Feinabstimmung Modell/Skill-Nutzen in **P7B** (u. a. MIA-Beratung, getrennte kreative Kontexte, Content mit/ohne eigene Rolle).

### P6.19.1 · Administrative Grenzen

**BESCHLOSSEN** · **Variante C** ([DEC-P6-19-1-001](../decisions/REGISTER.md#dec-p6-19-1-001))

Maximale Transparenz, minimale Komplexität. Skill-Inhalte, Versionen, Zuweisungen, Nutzung, Kosten und Token je Auftrag **berechtigt lesbar**. Deaktivieren und kontrolliert reaktivieren; Kontext- und Budgetgrenzen konfigurieren.

**Pflichtprüfungen** dürfen **nicht** entfallen. Fällt eine Pflichtprüfung aus → betroffene Freigabe **sperren**.

**Keine Skill-Profile zum Start.** Früherer Vorschlag administrativer Profile, Prioritäten und frei veränderbarer Zuweisungen → **verworfen**. Skill-Inhalte, Prioritäten, Skill-Zuweisungen und **Zulässigkeit** von Modellen je Aufgabe nur **versioniert über Cursor/Git** ([P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P6.14](#p614--berechtigungsmatrix)). **Betriebliche Auswahl** von Haupt- und Ersatzmodellen aus den freigegebenen Optionen im **Master Admin** ([P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung)). Optimierung im **Test Studio** mit vorbereiteten Konfigurationen. Spätere Profile nur bei belegtem Nutzen und **neuer** Entscheidung.

---

## P6.20 · KI nur bei tatsächlichem Mehrwert

**BESCHLOSSEN** · **Variante C** ([DEC-P6-20-001](../decisions/REGISTER.md#dec-p6-20-001))

**Verbindlicher Wortlaut** für [AGENTS.md](../../AGENTS.md) und [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung):

> **KI nur bei tatsächlichem Mehrwert.**

Regelbasierte Verarbeitung **bevorzugen**, wenn sie den Auftrag zuverlässig erfüllt. Kein Zwang, für seltene Sonderfälle aufwendige Ersatzlogik zu entwickeln. KI dort nutzen, wo Interpretation, individuelle Beratung, Recherche, Kreativität, Programmierung oder visuelles Urteil einen **konkreten Nutzen** bringen. Der Bedarf kann je Arbeitsschritt unterschiedlich sein.

**Beispiele (regelbasiert vs. KI):** Kontingente, Rechnungen, Status und vorhandene Projektdaten im Backend abrufen. Strukturierte Telefon-, Öffnungszeit-, Preis- und Bildänderungen technisch bearbeiten. Erinnerungen aus freigegebenen Vorlagen senden. Technische Prüfungen automatisieren. Freie Anfragen bei Bedarf per KI verstehen.

Bei „Wie viele Änderungen habe ich noch?“ ermittelt das **Backend** die verbindliche Zahl. Eine Vorlage kann antworten — **kein** vollständiger Projektkontext erforderlich. Eindeutige Portalaktionen möglichst **ohne** Modellaufruf.

**Ohne KI** bleiben gültig: Zugriffsrechte, Freigaben, Kontingentregeln, Qualitätssicherung, Versionsschutz. **KI-Verzicht ist keine automatische Aussage** über den **kommerziellen** Verbrauch ([P5.14](P5-Aenderungen.md#p514--reservierung-und-verbrauch)).

Vorhandene Betriebs- und Kostenerfassung im AI Center für Anteile regelbasierter und KI-gestützter Vorgänge, mittlere KI-Kosten je Vorgangsart und geschätztes Automatisierungspotenzial nutzen. Schätzungen **kennzeichnen**. Messdetails und Zielquoten **OFFEN**. **Keine** zusätzliche Analyseplattform; **keine** laufende Optimierungs-KI.

---

## Geplante Prüffälle (Konzept — nicht implementiert)

| ID | Ausgangslage | Aktion | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| **PF-P6-01** | Neues Projekt nach Bestellung | Playbook starten | Vier Rollen + Content-Fähigkeit sichtbar; keine fünfte Rolle ohne Beschluss |
| **PF-P6-02** | Kunde fragt Kontingent im Portal | Direktabfrage | Backend-Zahl; MIA-Parallelanfrage **dieselbe** Zahl; MIA darf Zahl nicht erfinden |
| **PF-P6-03** | Kunde braucht nur ONE statt BUSINESS | Beratung | MIA empfiehlt günstigeres Paket; kein Upsell-Zwang |
| **PF-P6-04** | Beschwerde offen | Folgekontakt | Kein Verkaufsdruck; lösungsorientiert |
| **PF-P6-05** | Gründer unbekannt, plausibel | Akquise | P4.7.1 Gründerregel; Research trennt bestätigt/unbestätigt |
| **PF-P6-06** | Widersprüchliche Behauptung im Briefing | Content Brief | Widersprüchige recherchierte Angabe **nicht** als bestätigter Fakt |
| **PF-P6-07** | Developer meldet fertig | QA | Unabhängige Bewertung; Developer allein **keine** Veröffentlichung |
| **PF-P6-08** | QA CRITICAL | Freigabe | Blockiert bis Klärung |
| **PF-P6-09** | Zwei parallele unabhängige Teilaufgaben | Reservierung | Beide nur mit ausreichendem Budget |
| **PF-P6-10** | Anbieterstatus unklar nach Timeout | Wiederholung | **Sperre**; Abgleich/Anbieterstatus; **kein** kostenpflichtiger Versuch solange unklar; optional **ein** Gateway-Ersatz nur für internen KI-Schritt **nach** Aktivierung der Audit-02-Ausnahme — nie für Außenwirkungen |
| **PF-P6-11** | Neustart nach Abbruch | Fortsetzen | Kein doppelter Auftrag/Zahlungsversuch; Sperren aktiv |
| **PF-P6-12** | Budget erschöpft | Fortsetzung | Stop; Eskalation Handlungsbedarf |
| **PF-P6-13** | Admin: nur Akquise-Not-Aus | Schalter | Bestandsprojekte weiter möglich |
| **PF-P6-14** | Selektiver Wiederanlauf | Freigabe | Andere Sperren bleiben |
| **PF-P6-15** | Globaler KI-Not-Aus | Portal Selbstpflege | Sichere technische Pflege weiter möglich wo beschlossen |
| **PF-P6-16** | Übergabe Art Director → Developer | AI Center | Chronologie, erlaubte Daten, keine Geheimnisse im Log |
| **PF-P6-17** | Pflicht-QA-Skill deaktiviert | Freigabe | Gesperrt; keine Umgehung |
| **PF-P6-18** | Admin versucht fremde Mandantenrechte | Matrix | Verweigert; protokolliert |
| **PF-P6-19** | Standard-Auftrag je Rolle | Ausführung | **Core Skills** je Rolle verfügbar; **Task Skills** nur für die Aufgabe geladen; **Specialist Skills** nur bei zusätzlichem Bedarf; **keine** administrativ editierbaren Skill-Profile; Nutzung je Auftrag sichtbar |
| **PF-P6-19-1** | Admin will Skill-Priorität in UI ändern | UI | Verweigert; Änderung nur über Git/Cursor |
| **PF-P6-20** | Einfache Öffnungszeitänderung | Portal | Regelbasiert möglich; QA/Versionierung/Kontingentlogik unverändert |
| **PF-P6-21** | MIA im Portal und auf der Homepage | UI-Zustände wechseln | Einheitliche Bildmarke; Zustände bereit/Verarbeitung/Antwort/Fehler konsistent; **reduzierte Bewegung** respektiert; Animationen aus Bibliothek, **kein** laufender KI-Render |
| **PF-P6-22** | Akquise- oder Projektauftrag | Art Direction | **Drei** eigenständige Richtungen; je Richtung **vollständiger** Creative Brief; gewählter Brief bindet Developer und QA; Abweichung in QA fällt auf |
| **PF-P6-23** | Kunde wählte Entwurf, Build freigegeben | Developer → QA | Technical Brief aus Umsetzung; Einhaltung Paketgrenzen und Briefs; Übergabe an **unabhängige** QA mit Brief und Ergebnis |
| **PF-P6-24** | Kostenpflichtiger Modellaufruf geplant | Gateway | Berechtigung A-Stufe; Datenumfang; Budget/Reservierung; Kosten protokolliert; nur **freigegebene** Ersatzregeln bei Fehler |
| **PF-P6-25** | P7A-Checkliste vor P7B | Planungsreview | P7A.1–14 dokumentiert und vollständig; **keine** automatische Übernahme externer Repos; **keine** ungeprüfte Anbieterfestlegung; Kandidaten ≠ Freigabe |
| **PF-P6-26** | Kunde fordert förmliche Anrede | MIA-Dialog | Sie-Form übernommen; KI-Kennzeichnung sichtbar; keine erfundene SLA-Zusage |

### Querschnitts-Prüffälle (Abnahme)

| Thema | Erwartung |
| --- | --- |
| Kontingent ohne KI | Portal und MIA nutzen dieselbe Backend-Zahl |
| Content-Rolle OFFEN | P7B vergleicht Konfiguration mit/ohne eigene Rolle; vier Briefs bleiben |
| Vertrieb & Rabatt | Kein Agent erteilt Rabatt; Sonderkonditionen A2/A4 |
| Research vs. Kunde | Keine ungeprüften Fremdinhalte im Content Brief |
| QA-Unabhängigkeit | PASS nur nach Gegenprüfung |
| Parallelität & Budget | Keine Parallelität ohne Reservierung |
| Not-Aus granular | Akquise stoppt ohne Bestandsstilllegung |
| AI Center Audit | Übergaben nachvollziehbar ohne Rohgeheimnisse |
| P6.19.1 vs. P4.11 | Admin darf Betrieb einschränken/reaktivieren, nicht frei umkonfigurieren |
| KI-frei ≠ kostenfrei | Kontingent bei regulärer Kundenänderung nach P5 möglich |