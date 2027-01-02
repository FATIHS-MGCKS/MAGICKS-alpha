# P0B · Übergreifende Grundlagen

**Status:** **zur Owner-Prüfung** (P0B–P4B.15 Konzeptstand **2026-12-23**)
**Geltung:** Architektur- und Querschnittsregeln für Marketing, Portale, Backend, KI, Automatisierung, Kundenwebsites, Integrationen, Zahlung und künftige Apps — je nach Betroffenheit.

Leseschlüssel MUST / SHOULD / MAY: **MUST** blockiert bei Verstoß; **SHOULD** verlangt bei Abweichung eine Begründung; **MAY** ist optional. Die **konkrete Zuordnung** jeder ARCH-ID zu Modulen ist **OFFEN**. Keine ausgedachten Freigaben.

**Abgrenzung:** [P0B.4](#p0b4--zugriffsschutz) = Plattform-Zugriff. [P4B-Skills](../concept/P4B-Skills.md) = produktive KI-Fähigkeiten. [P12B](../MASTERPLAN.md#p12b--rechtstexte-planung) = Rechtstexte (Planung).

---

## Leitprinzipien (KI und Produktentwicklung)

Ergänzen die ARCH-Prinzipien; ausführlich in [P4B-Skills](../concept/P4B-Skills.md#leitprinzipien-ki-teams) und [P6.20](../concept/P6-KI-Rollen.md#p620--ki-nur-bei-tatsächlichem-mehrwert):

**KI nur bei tatsächlichem Mehrwert.**

1. **Kreative Freiheit innerhalb klar definierter Grenzen** — für alle MAGICKS-KI-Teams.
2. **So einfach wie möglich, so komplex wie erforderlich.**
3. **Zusätzliche Komplexität nur mit nachvollziehbarem Nutzen** für Qualität, Sicherheit oder Wirtschaftlichkeit.
4. **MAGICKS übernimmt die Komplexität.** Prüft bei jeder neuen Funktion, welche Arbeit, Entscheidungen und Einstellungen MAGICKS den Kunden abnehmen kann. Haltet notwendige Freigaben verständlich und wahrt die technischen Schutzregeln. Beispiel für die Anwendung ist die einfache Benutzerverwaltung nach [P8.101](../concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website). Für alle Phasen gelten vier Fragen aus [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen). Ist die Funktion notwendig? Wird der Bedarf bereits abgedeckt? Welchen konkreten Nutzen hat sie? Geht es einfacher?

Keine unnötigen Agentenrollen, Parallel-Infrastruktur, Verwaltungsoberflächen oder Datenbanken. Keine dauerhaften KI-Prozesse ohne Wirtschaftlichkeitsnachweis. Wiederverwendung vor Neubau. **Sicherheitskontrollen** dürfen durch Vereinfachung **nicht** entfallen ([P4B.3–P4B.15](../concept/P4B-Skills.md)).

### 15 Leitprinzipien Modelle und Kosten (P7)

**BESCHLOSSEN** für Entwicklung, Cursor-Agents und spätere Betriebsplanung ([P7.20](../concept/P7-Modelle-und-Kosten.md#p720--verbindliche-leitprinzipien), [DEC-P7-20-001](../decisions/REGISTER.md#dec-p7-20-001), [AGENTS.md](../../AGENTS.md)). Die **35 ARCH-Prinzipien** ([P0B.1](#p0b1--35-bestätigte-architekturprinzipien)) bleiben maßgeblich; Überlappungen referenzieren, keine parallele Governance.

1. KI nur bei tatsächlichem Mehrwert.
2. Das kostengünstigste Modell einsetzen, das die erforderliche Qualität zuverlässig erreicht.
3. Die Aufgabe bestimmt die Modellklasse, das Kundenpaket den Leistungsumfang und das Budget.
4. So wenig Kontext wie möglich, so viel wie erforderlich.
5. Verfügbare Budgets müssen nicht ausgeschöpft werden.
6. Qualitätssicherung bleibt unabhängig und risikogerecht.
7. Kosten pro erfolgreich abgeschlossener Aufgabe sind entscheidend.
8. Keine produktiven Modellwechsel ohne kontrollierte Freigabe.
9. Keine unnötigen Anbieterabhängigkeiten.
10. Infrastruktur wächst mit dem nachgewiesenen Bedarf.
11. Datenschutz und Sicherheitsgrenzen haben Vorrang.
12. KI-Ausfälle dürfen den regulären Plattformbetrieb nicht beeinträchtigen.
13. Jede kostenpflichtige KI-Ausführung muss nachvollziehbar sein.
14. Automatisierung darf keine unkontrollierten Folgekosten erzeugen.
15. Optimierungen müssen einen messbaren wirtschaftlichen oder qualitativen Nutzen haben.

---

## P0B.1 · 35 bestätigte Architekturprinzipien

Vor neuen Modulen prüfen: Bedarf zum Marktstart, Kundennutzen, vorhandene Möglichkeiten, Wartung, einfachere Regel. In **P14** Komplexität nochmals ausdrücklich prüfen.

| ID | Kurzname | Stärke |
| --- | --- | --- |
| ARCH-01 | Sicherheit ab Entwurf | MUST |
| ARCH-02 | Datenschutz ab Entwurf | MUST |
| ARCH-03 | Datensparsame Voreinstellungen | MUST |
| ARCH-04 | Internationalisierung ab Beginn | MUST |
| ARCH-05 | Barrierefreiheit ab Entwurf | MUST |
| ARCH-06 | Mandantentrennung ab Entwurf | MUST |
| ARCH-07 | Klare Schnittstellen, API First | MUST |
| ARCH-08 | Modularer Aufbau | MUST |
| ARCH-09 | Austauschbare externe Anbieter | SHOULD |
| ARCH-10 | Geschäftsregeln zentral konfigurieren | MUST |
| ARCH-11 | Wirtschaftlichkeit pro Funktion | MUST |
| ARCH-12 | Wiederkehrende Abläufe automatisieren | SHOULD |
| ARCH-13 | Relevante Vorgänge nachvollziehbar machen | MUST |
| ARCH-14 | Dokumentation bei der Entwicklung | MUST |
| ARCH-15 | Regeln, Konfigurationen und Inhalte versionieren | MUST |
| ARCH-16 | Wiederherstellung und Rücknahme | MUST |
| ARCH-17 | Fehler, Kosten und Zustand beobachten | MUST |
| ARCH-18 | Bestandsprojekte und Kompatibilität schützen | MUST |
| ARCH-19 | Eine maßgebliche Quelle je Regel | MUST |
| ARCH-20 | Daten- und Website-Portabilität | MUST |
| ARCH-21 | Austauschbare KI-Modelle | MUST |
| ARCH-22 | Zentrale versionierbare Skills | MUST |
| ARCH-23 | Minimale erforderliche Rechte | MUST |
| ARCH-24 | Minimaler Aufgabenkontext | MUST |
| ARCH-25 | Unabhängige Gegenprüfung | MUST |
| ARCH-26 | Kontrollierte menschliche Eskalation | MUST |
| ARCH-27 | Technisch durchgesetzte Budgets | MUST |
| ARCH-28 | KI transparent kennzeichnen | MUST |
| ARCH-29 | Belegte Aussagen und Prüfergebnisse | MUST |
| ARCH-30 | Kontrollierte KI-Weiterentwicklung | SHOULD |
| ARCH-31 | Neue Infrastruktur nur bei belegtem Bedarf | MUST |
| ARCH-32 | Neue laufende Kosten nur mit Nutzen und Freigabe | MUST |
| ARCH-33 | Wiederverwendung zuerst prüfen | SHOULD |
| ARCH-34 | Komplexität und Wartungsfolgen bewerten | MUST |
| ARCH-35 | Erweiterbarkeit vorsehen, erst bei Bedarf umsetzen | SHOULD |

**Erläuterungen (je ID einmal):**

- **ARCH-01:** Sicherheitsanforderungen von Anfang an in Design und Betrieb einplanen, nicht nachträglich anflanschen.
- **ARCH-02:** Datenschutz (Zwecke, Rechte, Trennung) begleitet jede Datenverarbeitung von der Konzeption an.
- **ARCH-03:** Standard ist datensparsam; mehr Daten nur mit Zweck und Rechtsgrundlage.
- **ARCH-04:** Mehrsprachigkeit, Märkte und Formate sind kein späterer Aufsatz.
- **ARCH-05:** Barrierefreiheit ist Qualitätsziel für eigene Oberflächen und Kundenwebsites ([P0B.8](#p0b8--barrierefreiheit)).
- **ARCH-06:** Mandanten und Projekte logisch und berechtigungstechnisch strikt trennen ([P0B.6](#p0b6--mandanten-und-benutzer)).
- **ARCH-07:** Schnittstellen explizit definieren; Integration über APIs bevorzugen.
- **ARCH-08:** Funktionen in klar abgegrenzte Module mit definierten Verantwortlichkeiten.
- **ARCH-09:** Anbieter (Hosting, Mail, Zahlung, KI) austauschbar halten, wo sinnvoll.
- **ARCH-10:** Kommerzielle und fachliche Regeln im Master Admin / Pricebook, nicht verstreut im Code.
- **ARCH-11:** Jede Funktion braucht nachvollziehbare Wirtschaftlichkeit ([P2.10](../concept/P2-Pricebook.md#p210--wirtschaftlichkeit-und-wachstum)).
- **ARCH-12:** Wiederholbare Prozesse automatisieren, wo Qualität und Kosten profitieren.
- **ARCH-13:** Audit- und Kundenhistorie für relevante Ereignisse ([P0B.12](#p0b12--nachvollziehbarkeit)).
- **ARCH-14:** Doku ist Teil der Lieferung ([P0B.14](#p0b14--dokumentation-als-abnahmekriterium)).
- **ARCH-15:** Versionierung für Regeln, Konfiguration, Verträge, Skills und veröffentlichte Stände.
- **ARCH-16:** Wiederherstellung und Rücknahme sind Produktbestandteil ([P4.12](../concept/P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung)).
- **ARCH-17:** Monitoring von Fehlern, Kosten und Systemzustand.
- **ARCH-18:** Bestandsverträge und Kompatibilität bei Änderungen schützen ([P2.11](../concept/P2-Pricebook.md#p211--master-admin-und-pricebook)).
- **ARCH-19:** Eine verbindliche Fundstelle je Regel; Verweise statt Duplikate.
- **ARCH-20:** Export und Ablöse planbar ([P4.13](../concept/P4-Website-Engine.md#p413--ablöse-und-portabilität)).
- **ARCH-21:** Modelle dürfen gewechselt werden, ohne Rollenlogik neu zu erfinden.
- **ARCH-22:** Skills zentral, versioniert und prüfbar ([P4B](../concept/P4B-Skills.md)).
- **ARCH-23:** Least privilege für Menschen, Agenten und Integrationen.
- **ARCH-24:** Nur Kontext laden, der für die Aufgabe nötig ist.
- **ARCH-25:** Kritische Ergebnisse unabhängig gegenprüfen ([P4.11](../concept/P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe)).
- **ARCH-26:** Eskalation an Menschen regelbasiert, nicht beliebig umgehbar.
- **ARCH-27:** Budgets technisch erzwingen ([P0B.13](#p0b13--kosten-und-messung)).
- **ARCH-28:** KI-Rollen und -Schritte für Kunden erkennbar.
- **ARCH-29:** Keine Behauptungen ohne Beleg; Prüfergebnisse dokumentieren.
- **ARCH-30:** Verbesserung von KI-Verhalten kontrolliert und versioniert ausrollen.
- **ARCH-31:** Keine neue Infrastruktur ohne belegten Bedarf ([P0B.10](#p0b10--lizenzen-und-einfache-lösungen)).
- **ARCH-32:** Laufende Kosten nur mit dokumentiertem Nutzen und Freigabe.
- **ARCH-33:** Wiederverwendung vor Neuentwicklung.
- **ARCH-34:** Komplexität und Wartungslast vor Architekturentscheidungen bewerten.
- **ARCH-35:** Erweiterungspunkte designen; Umsetzung erst bei realem Bedarf.

---

## P0B.2 · i18n und Lokalisierung

**BESCHLOSSEN:** Neun Plattformsprachen zum Start: Deutsch, Englisch, Französisch, Spanisch, Italienisch, Niederländisch, Polnisch, Türkisch, Portugiesisch.

- **Deutsch** = redaktionelle Basis; **Englisch** = Rückfall nur für **unkritische** Inhalte.
- Kritische Vertrags- und Rechtstexte **nicht** ohne Prüfung automatisch freigeben.
- Übersetzungsschlüssel statt fest programmierter Nutzertexte (Fehler, Admin, MIA, Mail, Hilfe, Rechnungen, Verträge).
- RTL, lange Texte, regionale Formate, Plurale und Platzhalter prüfen.
- Übersetzungen zentral verwalten, versionieren, gezielt aktualisieren und zurücknehmen.

**BESCHLOSSEN:** Sitz, Vertragsmarkt, Zielmärkte, Portal-, Kommunikations-, Rechnungs- und Website-Sprachen, Zeitzone, Währung und Zahlenformat **getrennt**. Sprachwahl im Portal **verändert keine Konditionen**. Freigegebene Website-Sprachen eigenständig erweiterbar. Portal-Sprache belegt **keinen** der 1/2/5 Website-Sprachplätze des Tarifs.

---

## P0B.3 · Datenschutz und Formularbetrieb

Interessenten, Vertragskunden, Website-Inhalte und Besucherdaten **getrennt** betrachten. Zwecke, Rechtsgrundlagen, Zugriffe, Dienstleister, AV, Übermittlungen, Betroffenenrechte, Löschung und Vorfälle je Fall in **P12** klären.

**BESCHLOSSEN:** Nur erforderliche KI-Daten, möglichst anonymisiert/pseudonymisiert. Keine Zahlungsdaten, Passwörter oder Schlüssel in Prompts. Kein allgemeines Training mit Kundendaten ohne gesonderte Rechtsgrundlage und Freigabe. Lokale Schriften und Medien bevorzugen; Tracker standardmäßig aus; externe Inhalte und Einwilligungen je Dienst und Markt prüfen. Datenschutzfunktionen in vorhandene Bereiche integrieren (**P10/P12**), keine separate Plattform vorwegnehmen.

**BESCHLOSSEN — Kontaktformulare:** Weiterleitung **inklusive** an den Kunden; nur zustellungsbedingte Zwischenspeicherung; **kein** dauerhaftes Nachrichtenarchiv im Grundangebot; **keine** automatische KI-Auswertung. Sensible Anfragen gesondert prüfen. Optionales Portalpostfach später vom Geschäfts-Mailprodukt **P8B** unterscheiden. Rechtstexte: **P12B**.

Die Regeln für Formulare auf Kundenwebsites stehen in [P8.35](../concept/P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.48](../concept/P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen). Die Zwischenspeicherung dient der Zustellung und bei aktivierten Anhängen dem befristeten Abruf. Technische Statusangaben enthalten keinen Nachrichtentext. Die optionale Unterstützung durch MIA betrifft ausschließlich die Erstellung der Bestätigungsvorlage. Den Versand von Plattformmails in P9 und das Kundenpostfach in P8B gesondert behandeln.

[P8B.78](../concept/P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) ergänzt die gemeinsame Vorzugsrichtung Resend für Systemmails und Formulare. Beide Datenwege sowie die Kundenpostfächer getrennt behandeln. Für den internen Notfallwechsel nach [P8B.77](../concept/P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) Datenverfügbarkeit und berechtigten Zugriff prüfen. Aus dem Plan folgt keine dauerhafte Mailkopie bei MAGICKS.

Ein volles Postfach verlängert die Aufbewahrung einer Kontaktanfrage nicht. Für die Auswahl eines unabhängigen Ersatzes und den Schutz bei Empfängerwechseln gelten [P8B.53](../concept/P8B-MAGICKS-Mail.md#p8b53--kontaktformulare-bei-vollem-empfängerpostfach) bis [P8B.55](../concept/P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger). Gewöhnliche E-Mails werden bei MAGICKS nach [P8B.52](../concept/P8B-MAGICKS-Mail.md#p8b52--vollständig-belegtes-postfach) nicht gepuffert.

---

## P0B.4 · Zugriffsschutz

**BESCHLOSSEN.** E-Mail verifizieren. Für Master Admins ist starke Mehrfaktor-Authentifizierung verpflichtend. Beim gewöhnlichen Kundenzugang bleibt die Zwei-Faktor-Authentifizierung freiwillig. Für kritische Aktionen des Hauptbenutzers ist eine erneute starke Bestätigung verpflichtend. [P8.117](../concept/P8-Hosting-und-Domains.md#p8117--domainänderungen-durch-den-hauptbenutzer) und [P8.124](../concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) präzisieren die bisher allgemeine Freiwilligkeit für Kunden. Passkeys unterstützen, Geräte und Sitzungen verwalten und unbekannte Anmeldungen melden.

Erneute Identitätsbestätigung bei kritischen Aktionen (u. a. Domaintransfer, DNS, Hauptadresse, Zahlungen, Adminrechte, Export sensibler Daten, Ablöse, Kontolöschung, API-Zugänge, Abschalten von Schutzfunktionen).

Die vollständige Kündigung eines Postfachs nach [P8B.9](../concept/P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen) erfordert den Hauptbenutzer und eine erneute starke Bestätigung. Der geschützte Einrichtungslink nach [P8B.15](../concept/P8B-MAGICKS-Mail.md#p8b15--geschützte-übergabe-eines-neuen-postfachs) gilt einmal für 24 Stunden, ist widerrufbar und neu erstellbar. Der Empfänger legt sein Passwort selbst fest. Ein Postfach verleiht keine Rechte an einer Website.

Neuvergabe und Umbenennung von Mailadressen sowie Änderungen am Notfallkontakt erfordern den Hauptbenutzer und eine erneute starke Bestätigung nach [P8B.20](../concept/P8B-MAGICKS-Mail.md#p8b20--frühere-adressen-erneut-nutzen), [P8B.21](../concept/P8B-MAGICKS-Mail.md#p8b21--ein-postfach-innerhalb-der-domain-umbenennen) und [P8B.27](../concept/P8B-MAGICKS-Mail.md#p8b27--unabhängige-notfallkontaktadresse). Die unabhängige Adresse empfängt Warnungen, sie verleiht keine Rechte. Für Passwörter gilt [P8B.23](../concept/P8B-MAGICKS-Mail.md#p8b23--passwort-ändern-und-zurücksetzen). Das Unternehmen organisiert Personalwechsel selbst nach [P8B.22](../concept/P8B-MAGICKS-Mail.md#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer).

Die Verwaltung des Mailvertrags nach [P8B.31](../concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) gewährt keine automatische Einsicht in Postfächer. Die Exportberechtigung folgt [P8B.35](../concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs). Für die gemeinsame Notfalladresse ist die gesondert zugeordnete Person nach [P8B.42](../concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) zuständig. Keine zusätzliche Kundenrolle.

Die Berechtigung für persönliche Mailhilfe nach [P8B.49](../concept/P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) gilt nur für das geprüfte Postfach. Der zuständige Hauptbenutzer genehmigt Mehrkosten nach [P8B.50](../concept/P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen). Eine Weiterleitung des eigenen Postfachs erfordert die erneute starke Bestätigung des verifizierten Nutzers nach [P8B.58](../concept/P8B-MAGICKS-Mail.md#p8b58--berechtigungen-für-postfachweiterleitungen). Weder Vertragsrechte noch eine Anleitung durch MIA ersetzen diese Bestätigung.

Mitteilungen nach [P8B.68](../concept/P8B-MAGICKS-Mail.md#p8b68--gebündelte-preisankündigungen) auf die jeweilige Vertragszuständigkeit begrenzen. Bei unzustellbarer Preisankündigung erhält der Notfallkontakt nach [P8B.64](../concept/P8B-MAGICKS-Mail.md#p8b64--nicht-zustellbare-preisankündigungen) nur einen Hinweis auf das Erreichbarkeitsproblem. Für die Sammelkündigung nach [P8B.72](../concept/P8B-MAGICKS-Mail.md#p8b72--mehrere-postfächer-gemeinsam-kündigen) bestätigt der Hauptbenutzer die geprüfte Auswahl einmal stark. Unabhängige Rechte, etwa bei der Änderung eines Weiterleitungsziels, bleiben erforderlich.

Der eigene Workstream [Authentifizierung und Kontosicherheit](../MASTERPLAN.md#authentifizierung-und-kontosicherheit) konkretisiert Verfahren und Wiederherstellung. Ein E-Mail-Code allein reicht für kritische Aktionen nicht aus. Weder MIA noch der spätere Grok-Bot dürfen diese Prüfung umgehen.

Administrative Einsicht begrenzen; erweiterter Zugriff nur begründet, zeitlich begrenzt, erneut bestätigt, protokolliert. Notfallzugriff gesondert. **Kein** regulärer Zugriff auf persönliche Mailinhalte.

Der Abruf nach [P8.44](../concept/P8-Hosting-und-Domains.md#p844--zugriff-auf-formularanhänge) gilt nur für die berechtigte Anfrage und das zugehörige Projekt. Der Einmalcode für Empfänger ohne passenden Portalzugang gewährt weder ein Benutzerkonto noch weitere Projekt- oder Verwaltungsrechte. Die öffentliche Ansicht nach [P8.53](../concept/P8-Hosting-und-Domains.md#p853--öffentliche-statusseite-und-private-betriebsansichten) enthält keine einzelnen Kundenprojekte.

Verschlüsselung, zentrale Geheimnisverwaltung, Upload- und Sicherheitsprüfungen, getrennte Umgebungen, Abschaltmöglichkeiten vorsehen. *(Produktive Skill-Regeln: [P4B](../concept/P4B-Skills.md), nicht mit diesem Abschnitt verwechseln.)*

---

## P0B.5 · ISO-Vorbereitung

**BESCHLOSSEN:** Orientierung vorrangig an **ISO/IEC 27001, 27701 und 42001**. Cloud- und Qualitätsstandards als spätere Prüfkandidaten.

Ab Entwicklung gemeinsame Nachweise für Risiken, Rollen, Zugriffe, Lieferanten, Änderungen, Vorfälle, Notfälle, Datenschutz, KI und Korrekturen. Vor Marktstart **interne** Prüfung beginnen. Externe Zertifizierung erst nach gesonderter Entscheidung. Vorbereitung, interne Prüfung und Zertifizierung **getrennt** ausweisen. **Keine** behauptete Konformität.

---

## P0B.6 · Mandanten und Benutzer

**BESCHLOSSEN:** Gemeinsame Infrastruktur, **strikte logische Trennung**; dedizierte Ressourcen später nur bei wirtschaftlichem Bedarf.

- **Unternehmen** = Mandant; Mitgliedschaften über mehrere Mandanten möglich; eigene Website-Abos.
- **ERSETZT durch [DEC-P8-101-001](../decisions/REGISTER.md#dec-p8-101-001)** · Die frühere Aufteilung der Portalbenutzer in fünf Kundenrollen entfällt. Je Website gibt es einen Hauptbenutzer und weitere Benutzer mit festen Befugnissen nach [P8.101](../concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website). Persönliche Ausgabenlimits und eine konfigurierbare Rechtematrix sind verworfen.
- Alle Benutzer der Website können mit MIA arbeiten, Änderungen beauftragen, Medien verwalten und Vorschauen ansehen. Nur der Hauptbenutzer verwaltet Benutzer, Vertrag und Rechnungen, bestätigt Kosten und entscheidet über den gemeinsamen Veröffentlichungsmodus sowie notwendige manuelle Freigaben nach [P8.102](../concept/P8-Hosting-und-Domains.md#p8102--veröffentlichung-bei-mehreren-benutzern).
- Die Zugriffskontrolle pro Person, Mandant, Website und Aktion bleibt verbindlich. Ein persönliches Konto kann über [P8.106](../concept/P8-Hosting-und-Domains.md#p8106--ein-konto-für-mehrere-unternehmen-und-websites) mehrere Unternehmen betreuen. Gespräche und Anhänge bleiben nach [P8.107](../concept/P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) und [P8.108](../concept/P8-Hosting-und-Domains.md#p8108--private-chat-anhänge-und-gezielte-übernahme) privat.
- Daten, Dateien, KI-Kontexte, Integrationen, Versionen und Budgets passend abgrenzen. Technische Umsetzung **OFFEN**.

**BESCHLOSSEN — Benutzer je Website-Abo (Startkonfiguration):** ONE **1**, BUSINESS **3**, PRO **10** einschließlich Hauptbenutzer. Jeder **zusätzliche** Benutzer **1,99 €** netto monatlich nach **ausdrücklicher Kostenbestätigung**. Pricebook konfigurierbar. Interner Support zählt nicht. Keine zusätzlichen KI- oder Änderungskontingente. E-Mail-Postfächer separat ([P2](../concept/P2-Pricebook.md#p212--portalbenutzer-und-magicks-mail)).

Einladungen, Austausch und Entfernung nach [P8.103](../concept/P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen) bis [P8.105](../concept/P8-Hosting-und-Domains.md#p8105--einladung-und-aktivierung-weiterer-benutzer) berücksichtigen bezahlte Plätze und künftige Ersparnisse. Zusätzliche Kosten vor Versand bestätigen lassen. Die anteilige Berechnung eines neuen Platzes beginnt erst bei Aktivierung.

---

## P0B.7 · KI-Governance

**BESCHLOSSEN — Autonomiestufen:** A0 lesen · A1 empfehlen · A2 vorbereiten · A3 innerhalb von Vorgaben ausführen · A4 **ausdrückliche menschliche Freigabe erforderlich**.

A4 ist eine **Freigabepflicht**. Verboten ohne Erlaubnis: eigenmächtige Vertrags-, Preis-, Rollen-, Budget-, Sicherheits-, Regel- oder QA-Änderung; kostenpflichtige Buchung; Zugriff auf fremde Mandantendaten; erfundene Nachweise; verbindliche Rechtsfreigaben.

Zentrale Rollenübersicht: Zuständigkeit, erlaubte Daten, Modelle/Versionen, Skills, Befugnisse, Kosten, Risiko, Prüfkriterien, Eskalation, Aktivstatus. Abschaltung global oder nach Anbieter, Modell, Rolle, Skill, Mandant, Funktion. Veröffentlichte statische Websites sollen erreichbar bleiben. MIA kommuniziert zentral. Kunden sehen transparent gekennzeichnete KI-Rollen und **tatsächliche** Arbeitsschritte. Rollen erfordern **keine** dauerhaft getrennten Prozesse.

Der spätere interne Betriebsassistent nach [P8.67](../concept/P8-Hosting-und-Domains.md#p867--intelligente-alarmierung-und-zukünftiger-ki-betriebsassistent) ist von MIA getrennt. Seine Modi je Aktion bleiben an [P6.14](../concept/P6-KI-Rollen.md#p614--berechtigungsmatrix) gebunden. Die Selbstheilung nach [P8.66](../concept/P8-Hosting-und-Domains.md#p866--kontrollierte-selbstheilung) und der direkte Notfallalarm müssen ohne KI funktionieren.

---

## P0B.8 · Barrierefreiheit

**BESCHLOSSEN:** **WCAG 2.2 AA** als internes Qualitätsziel in **allen Tarifen**, einschließlich eigener Oberflächen und MIA. Tastatur, Fokus, Kontraste, skalierbare Schrift, Semantik, Screenreader, Formulare, Alternativtexte, Bewegung, Sprachkennzeichnung, Touch, Medienalternativen. Beratung über mehrere Kanäle. Accessibility Skill für Planung, Umsetzung und Prüfung. Technische Tests plus erforderliche menschliche Beurteilung. **Keine** Konformitätsgarantie. Erweiterte Audits/Berichte optional kostenpflichtig. Mindestanforderungen **unabhängig** von Zusatzkäufen.

*(Geschäfts-Mail und Hosting-Details: **P8B** in [MASTERPLAN](../MASTERPLAN.md#p8b--magicks-mail-fachlich-abgeschlossen), nicht Barrierefreiheit.)*

---

## P0B.9 · Märkte

**BESCHLOSSEN:** Internationaler Auftritt ab Start; **kommerzielle Marktfreigabe gestaffelt**. Versionierte **Länderprofile** (Preise, Zahlung, Steuer, Datenschutz, Einwilligungen, Recht, Barrierefreiheit, Vertrag, Domain, KI, Datenregionen, Kommunikation).

Plattformbetrieb, Vertragsbeziehung und Kundenwebsite **getrennt**. Vorgesehene Zustände: **DRAFT, REVIEW, PREVIEW** (nur zulässige Beratung/Vorschau), **ACTIVE, RESTRICTED**. Einzelprodukte separat freischaltbar. Konkrete Startländer **OFFEN** bis P12. DACH/EU/weitere als **Priorisierungsidee**. Spätere Überwachung offizieller Änderungen als Option. Fachliche Prüfung vor Regelaktivierung — **kein** Automatismus aus KI-Empfehlung.

---

## P0B.10 · Lizenzen und einfache Lösungen

**BESCHLOSSEN — Variante A** ersetzt den Entwurf eines umfangreichen Lizenzmanagements ([DEC-P0B-10-001](../decisions/REGISTER.md#dec-p0b-10-001)).

- Kostenfrei **kommerziell geeignete** Ressourcen mit passenden Rechten inkl. Übertragbarkeit.
- Berechtigt bereitgestelltes Kundenmaterial und KI-Inhalte gemäß geprüften Bedingungen.
- Kunden bestätigen erforderliche Rechte; bei Auffälligkeiten nachfragen.
- Keine unzulässige Übernahme fremder Designs, Texte oder Bilder.
- Spätere zentrale Käufe durch MAGICKS erst nach Prüfung und Freigabe.
- **Kein** individueller Premium-Einkauf durch Agenten, kein Lizenz-Upsell, keine eigene Admin-Plattform oder Prüf-KI.
- Einfache **Quellenliste** mit Bedingungen und erforderlichen Hinweisen genügt; projektbezogene Herkunft und Übergabehinweise erhalten.
- **Metronic** und externe Skills bleiben **ungeprüfte Kandidaten** (P4B.3).

---

## P0B.11 · Aufbewahrung

**BESCHLOSSEN:** Eine konfigurierbare Richtlinie und automatische Bereinigung. Planwerte bis **P12**, mit dokumentierten Ausnahmen für Aufbewahrungspflichten und begründete Löschsperren.

| Gegenstand | Planwert |
| --- | --- |
| Abgebrochene anonyme Beratung | 7 Tage |
| Registrierte Interessenten ohne Bestellung | 30 Tage nach letzter Aktivität |
| Designvorschauen | 14 Tage |
| Aktive Projekte | Vertragslaufzeit |
| Pausierte Projekte | Pausendauer |
| Projektstand nach Vertragsende | 90 Tage |
| Aktive Versionshistorie | 7 / 30 / 90 Tage (ONE/BUSINESS/PRO) |
| Ungenutzte Bildvarianten | Zunächst 30 Tage ab Wegfall der letzten geschützten Verwendung. Vor dem Löschen erneut prüfen. Bewusst gespeicherte Originale bleiben erhalten. Siehe [P8.74](../concept/P8-Hosting-und-Domains.md#p874--automatische-speicherbereinigung) und [P8.82](../concept/P8-Hosting-und-Domains.md#p882--intelligente-verwendungsverwaltung). |
| Regulär gelöschte Dateien im Medienpapierkorb | Zunächst 30 Tage ab Verschieben in den Papierkorb gemäß [P8.84](../concept/P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien). Private Wiederherstellung und früheres manuelles Leeren möglich. Vor endgültigem Entfernen geschützte Verwendungen und Sperren prüfen. Die Frist für Bildvarianten läuft eigenständig. |
| Gesperrte private Anhänge nach Entzug des Website-Zugangs | Ab Entzug sofort gesperrt. Ausschließlich privat verwendete Dateien nach zunächst 30 Tagen löschen. Rückkehr derselben Person und verbleibende Nutzungen nach [P8.110](../concept/P8-Hosting-und-Domains.md#p8110--private-anhänge-nach-entzug-des-website-zugangs) prüfen. |
| Privater Papierkorb für Chat-Anhänge | Zunächst 30 Tage ab Verschieben nach [P8.111](../concept/P8-Hosting-und-Domains.md#p8111--gespräch-oder-einzelne-anhänge-löschen). Die Löschung des Verlaufs ist davon getrennt. |
| Benötigte Auftragsdaten und temporäre Arbeitsdateien | Nur erforderliche freigegebene Angaben nach [P8.112](../concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) übernehmen. Temporäre Arbeitsdateien nach Abschluss gemäß Richtlinie entfernen. Fristüberschneidungen, verbleibende Nachweise und Sicherungen in P12 klären. |
| Unvollständige Übertragungen im Kundenportal | Zunächst 24 Stunden Inaktivität gemäß [P8.81](../concept/P8-Hosting-und-Domains.md#p881--intelligente-wiederaufnahme-von-uploads). Vollständig empfangene Dateien mit ausstehender Speicherung oder Sicherung bleiben geschützt. |
| Verschlüsselter Puffer bei Ausfall des Objektspeichers | Nach Übertragung und geprüftem Abschluss gemäß [P8.29](../concept/P8-Hosting-und-Domains.md#p829--datenverlust-und-sicherungsziele) und [P8.80](../concept/P8-Hosting-und-Domains.md#p880--kontrollierte-zwischenspeicherung-bei-ausfall-des-objektspeichers) die temporäre Kopie löschen. |
| Nachrichtentext im Kundenkontaktformular | Nur zustellungsbedingt. Ab Eingang höchstens 72 Stunden als Startwert. Bei bestätigter Übergabe für das Unternehmen sofort automatisch löschen ([P8.37](../concept/P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes)). |
| Ungesendete Dateien im Besucherformular | Entfernen oder ausdrücklicher Abbruch sofort. Automatische Löschung nach 60 Minuten Inaktivität als Startwert. Keine reguläre Sicherung und keine Mediathek ([P8.47](../concept/P8-Hosting-und-Domains.md#p847--bereinigung-nicht-abgesendeter-uploads)). |
| Anhänge angenommener Besucheranfragen | Startwert sieben Tage ab bestätigter Übergabe für das Unternehmen zuzüglich der vorherigen Wartezeit. Früher löschbar. Bei endgültigem Fehlschlag ohne Übergabe spätestens 72 Stunden nach Eingang löschen ([P8.43](../concept/P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge)). Ohne bestätigte Übergabe am Fristende auch bei unklarem Status gemäß [P8.123](../concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) löschen. |
| Allgemeine technische Fehlerprotokolle | 30 Tage |
| Technische Fehlerprotokolle des Monitorings | 14 Tage gemäß [P8.65](../concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) |
| Monitoring-Messdaten | Einzelwerte 7 Tage, stündliche Zusammenfassungen 30 Tage, tägliche 365 Tage und monatliche 3 Jahre gemäß [P8.65](../concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) |
| Störungshistorie und Ausfallzeiten | 3 Jahre gemäß [P8.65](../concept/P8-Hosting-und-Domains.md#p865--speicherdauer-der-monitoring-daten) |
| Sicherheitsprotokolle | 90 Tage |
| Rechnungen | nach anwendbarer Frist |

Beschlossene Produktfenster (P1.7, P3.8/P4.7.1) bleiben. Designvorgaben beauftragter Projekte von kurzlebigen Vorschaudateien unterscheiden. Backups und aktive Mailverträge bei Website-Ende: **P8B/P9/P12**.

Bei MAGICKS Mail laufen 30 Tage ab bestätigtem Domainverlust nach [P8B.33](../concept/P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust) oder ab bezahltem Ende eines regulär gekündigten Postfachs nach [P8B.37](../concept/P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung). Für rechtzeitig beantragte Rettungsvorgänge gilt [P8B.36](../concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen). Bei Neuvergabe Altbestand und neue Zustellung nach [P8B.38](../concept/P8B-MAGICKS-Mail.md#p8b38--eine-adresse-während-der-rettungsfrist-wiederverwenden) trennen. Die abschließenden Lösch- und Archivierungsregeln bleiben P12 vorbehalten.

Die Übergangsfrist von zunächst 30 Tagen nach einer wirksamen Kontingentverkleinerung nach [P8.90](../concept/P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) ist keine Löschfrist. Für gespeicherte Originale und ausschließlich historische Bilder gelten die Zählregeln aus [P8.85](../concept/P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) und [P8.92](../concept/P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents).

---

## P0B.12 · Nachvollziehbarkeit

**BESCHLOSSEN:** Zentrales **Ereignisprotokoll** mit interner berechtigungsabhängiger Ansicht und verständlicher Kundenhistorie.

Erfassen: Benutzer-, Sicherheits-, Vertrags-, Preis-, Abrechnungs-, Website-, Domain-, Datenschutz-, Admin- und KI-Vorgänge mit Zeitpunkt, Akteur, Mandant/Projekt, Aktion, relevanten Änderungen, Ergebnis; bei KI auch Auftrag, Modell, Skill-Version, Kosten.

**Keine** Secrets, vollständigen Nachrichten oder unnötigen personenbezogenen Daten. Interne Kosten und Sicherheitsdetails in der Kundenansicht ausblenden. Schutz vor nachträglichen Eingriffen im Regelbetrieb; geregelte Bereinigung. **Keine** externe Auditplattform.

*(Rechtstext-Bausteine und Marktprüfung: **P12B**, nicht Audit-Log.)*

---

## P0B.13 · Kosten und Messung

**BESCHLOSSEN:** Zentral **vor** jedem kostenpflichtigen KI-Aufruf: Berechtigung, Doppelverarbeitung, günstigstes geeignetes Modell, geschätzte Maximalkosten, relevante Limits prüfen. Parallelitätssicher **reservieren**, tatsächliche Kosten abrechnen, Rest freigeben. Nächster Auftrag bei unzureichendem Betrag **stoppen**.

Zielmarge und Kontingente gelten **gemeinsam pro Website**. Schwellen: unter 70 % Normalbetrieb · ab 70 % Optimierung · ab 90 % nur erforderliche Schritte · bei 100 % keine weiteren kostenpflichtigen Aufrufe, intern eskalieren. Qualitätsgrenzen erhalten. Nur Master Admin darf begründete, protokollierte Erweiterung innerhalb geltender Freigaben. Keine Zusatzrechnung bei interner Fehlkalkulation. Mehrleistungen nur nach ausdrücklicher Zustimmung.

Alle Budgetarten und Schwellen im Master Admin **versioniert** konfigurierbar (Tarif, Anbieter, Modell, Agent, Projekt, Interessent, Einzelauftrag, Tag, Monat, Beratung, Vorschau, Bilder, Änderungen, Warnungen, Wiederholungen, Zielmargen). Regelbasierte Verarbeitung und Wiederverwendung bevorzugen. Kein zusätzliches Finanzsystem.

**Auswertungstiefe:** Gateway-Messung und hybride Kostenzuordnung — [P7A.11](../concept/P7A-Evaluierung.md#p7a11--infrastruktur--und-betriebskosten), [DEC-P7A-11-001](../decisions/REGISTER.md#dec-p7a-11-001) ff.

**Erstellungsbudgets (Reihenfolge ONE / BUSINESS / PRO):**

| | ONE | BUSINESS | PRO |
| --- | ---: | ---: | ---: |
| Zielkosten Erstellung (unverändert) | 5 € | 10 € | 20 € |
| Harte Obergrenze (bisheriger Stand, nachvollziehbar) | 10 € | 20 € | 35 € |

**UNBESTÄTIGTE VORSCHLÄGE nur für Tests (P7B):** Verdopplung Obergrenzen auf 20 / 40 / 70 €; Bildbudgets 2 / 5 / 10 € statt 1 / 2,50 / 5 €. **Nicht** in P2.10 einrechnen. Produktionswerte erst nach Messung. **Kein** Test- oder Ausgabenauftrag aus dieser Doku.

Bilder innerhalb der Erstellung; Akquisevorschau **separat** (P4.7.1).

---

## P0B.14 · Dokumentation als Abnahmekriterium

**BESCHLOSSEN:** Je Änderung betroffene Entwicklungs-, Master-Admin- und Kundenhilfe aktualisieren. Hilfen erklären Zweck, Standardwert, Bedienung, Wirkungen, Risiken, Abhängigkeiten und Rücknahme **am Ort der Einstellung**.

Markdown und Git; nur relevante Übersetzungen erneuern; Links prüfen. MIA verwendet für Kundenantworten **ausschließlich freigegebene Kundendokumentation**. Keine separate kostenpflichtige Doku-Plattform. Vertraulichkeit im öffentlichen Repo durch Weglassen sicherstellen. „Intern“ in der Doku ist **keine** Zugriffskontrolle.

---

## P0B.15 · Durchsetzung (Agenten und künftige CI)

**BESCHLOSSEN — Ablauf für Agenten:** AGENTS.md und relevante Fachregeln lesen → Bestand, Wiederverwendung, Auswirkungen, Abhängigkeiten prüfen → nur freigegebenen Umfang bearbeiten → testen → Doku aktualisieren → selbst prüfen → risikobezogene Gegenprüfung → Nachweise und Restpunkte berichten.

| Risiko | Maßnahme |
| --- | --- |
| **LOW** | Einfache Texte, Doku, triviale Optik: Eigenprüfung + relevante CI |
| **MEDIUM** | Funktionen, Geschäftslogik, Integrationen: gezielte Gegenprüfung |
| **HIGH** | Sicherheit, Abrechnung, Mandantentrennung, Migration, KI-Rechte: **verpflichtende** unabhängige Gegenprüfung + erweiterte Tests |

Künftige CI **schrittweise** nach Änderungstyp (in diesem PR **nur dokumentiert**): Doku (Markdown, Links, Konsistenz); i18n; Frontend/Backend Build/Tests; DB Migration; Auth-Sicherheit; Abrechnung Vertrags-/Preis-/Zahlungstests. Bei unklaren Abhängigkeiten Umfang erweitern. TypeScript, Lint, Secrets, Mandantentrennung, Barrierefreiheit, Abhängigkeiten, Lizenzen, Budgettests wo relevant.

**Keine** eigenen Workflows pro Regel; keine unbegrenzten Schleifen; **keine** pauschale Übernahme von SYNQDRIVE. Koordination in **P14B**.

---

## P0B.16 · Konsolidierung und Abschlussprüfung (dieser PR)

**Stand vom 02.01.2027** · `MAGICKS_P8B_80_CHECKPOINT` · **Zur Owner-Prüfung**

P7A ist seit dem 29.12.2026 fachlich abgeschlossen. P7B.1–P7B.27 (PR #15) ist dokumentiert. P8.1–P8.124 ist mit PR #23 fachlich abgeschlossen. [P8B.1–P8B.80](../concept/P8B-MAGICKS-Mail.md) sind fachlich abgeschlossen. Der Dokumentations-PR geht zur Owner-Prüfung. [P8.113](../concept/P8-Hosting-und-Domains.md#p8113--systemstatus-und-bedarfsgerechter-ausbau) bis [P8.124](../concept/P8-Hosting-und-Domains.md#p8124--geschützter-wechsel-des-hauptbenutzers-je-website) ergänzen PR #22. [P8.75](../concept/P8-Hosting-und-Domains.md#p875--austauschbare-speicheranbindung) legt den Produktionsstart für den externen Objektspeicher fest. Die unabhängige Sicherung nach [P8.26](../concept/P8-Hosting-und-Domains.md#p826--getrennter-backup-speicher-und-restic) bleibt erforderlich. P7B-Vergleiche, Provider-Nachweise, Beschaffung und Betriebsfreigabe stehen aus. OQ-24 (Content Specialist) bleibt offen. Kein automatischer Start von P9, Implementierung oder kostenpflichtigen Tests.

Auf PR #24 folgten [P8B.16](../concept/P8B-MAGICKS-Mail.md#p8b16--abrechnungsbeginn-je-postfach) bis [P8B.30](../concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin) als weitere Konzeptbeschlüsse. Anmeldung, Kostenbeginn und Website-Veröffentlichung bleiben getrennt. Das E-Mail-Gateway greift für Auswertungen auf [P7A.11.1](../concept/P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) zurück.

PR #26 ergänzte [P8B.31](../concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) bis [P8B.45](../concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen). Die 15 neuen Beschlüsse behandeln Vertragsverwaltung und Rettung, den gemeinsamen Notfallkontakt, DNS und die Diagnose durch MIA.

Mit PR #27 kamen [P8B.46](../concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) bis [P8B.60](../concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) hinzu. Die 15 neuen Beschlüsse betreffen Mailhilfe, Speicheranfragen, Formularzustellung, Abwesenheit, Weiterleitung und die je Anbieter belegten Funktionen. Die Anbieterauswahl und die Nachweise bleiben offen.

Mit PR #28 folgten [P8B.61](../concept/P8B-MAGICKS-Mail.md#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) bis [P8B.75](../concept/P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge). Die 15 neuen Beschlüsse behandeln den Anbieter, Preisänderungen, die Grundpreiszuordnung und Sammelvorgänge. Die zentralen Preisregeln in [P2.11](../concept/P2-Pricebook.md#p211--master-admin-und-pricebook) gelten für alle MAGICKS-Produkte.

[P8B.76](../concept/P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) bis [P8B.80](../concept/P8B-MAGICKS-Mail.md#p8b80--fachlicher-abschluss-und-übergabe-der-offenen-nachweise) schließen die fachliche Planung ab. 80 Beschlüsse und 80 geplante Prüffälle ergänzen die 124 Punkte aus P8. Ein Postfachanbieter zum Start, dokumentierter interner Ersatzweg ohne bezahlten Parallelbetrieb und getrennte Versandwege. Der interne Notfallplan schafft keinen Mailumzugsservice. Die 45 [Nachweisgruppen](../OPEN-QUESTIONS.md#p8b--offene-nachweise-für-magicks-mail) und zwölf Pflichtbereiche für die spätere Betriebsfreigabe bleiben offen. Website und Postfachangebot haben eigene Startentscheidungen.

Geplante **Beispielfälle** (keine Implementierung behaupten):

| Fall | Soll |
| --- | --- |
| ONE, Hauptbenutzer plus eine weitere Person | 1,99 € netto monatlich zusätzlich nach Zustimmung und Aktivierung, gleiches Website-Kontingent |
| BUSINESS, Hauptbenutzer plus zwei Personen | Drei Plätze enthalten |
| Drei Postfächer derselben Domain | 19,97 € netto monatlich; nach Wegfall des ersten 14,98 € bei zwei verbleibenden |
| Standardpostfach plus zwei weitere mit 50 und 100 GB | 30,95 € netto je Monat insgesamt. Keine doppelte Speicherstufe und kein zusätzlicher Portalplatz |
| Einrichtungslink widerrufen oder bereits eingelöst | Keine weitere Freischaltung über denselben Link. Der Hauptbenutzer sieht den Status und kein Passwort |
| Zwei Domains mit je einem Postfach | Zusammen 19,98 € netto monatlich |
| Website pausiert, Mail aktiv | Website-Konditionen der Pause; Mail separat aktiv |
| Wiederherstellung innerhalb Frist | Neue rücknehmbare Version; keine doppelte Berechnung; aktuelle operative Daten bleiben |
| Ablöse und Hostingwechsel | Vor Kauf dynamische Abhängigkeiten zeigen; Export unabhängig testen |
| Unzureichendes Budget bei parallelen Aufgaben | Keine doppelte Belegung; unfinanzierte Aufrufe stoppen; intern eskalieren |
| Sprachwechsel im Portal | Vertrag, Währung und Website-Sprachkontingent unverändert |
| Fehlender Recherchetreffer bei plausibler Gründung | Gründer-Ausnahme P4.7.1 unverändert |
| Fachlicher Testvorschlag (höhere Budgets) | Keine Umdeutung in Produktionswert, Ausgabe oder gestarteten Test |