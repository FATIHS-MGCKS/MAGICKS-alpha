# P7 · Modelle und Kostenvergleich

**Status:** **zur Owner-Prüfung** · P7.1–**P7.20** vollständig **dokumentiert** und fachlich **beschlossen** (Konzept) · **P7A fachlich abgeschlossen** ([P7A.14](P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung) als Planung beschlossen) · **P7B.1–P7B.27** dokumentiert ([P7B-Testlabor](P7B-Testlabor.md)); Ausführung kostenpflichtiger Tests **ausstehend** · technische Umsetzung und Beschaffung **nicht freigegeben**
**Entscheidungsdatum:** 2026-12-26 (P7 Konsolidierung)

Primäre Fachquelle für Modellstrategie, Anbieter- und Modellverwaltung, Budgetverteilung, Frühwarnung, Deckungsbeitrag, Datenklassen, Kandidatenkatalog, Bildstrategie, QA-Kostenlogik, API-Schlüssel, Ausfallsicherheit, Einkaufspreise und die **15 verbindlichen Leitprinzipien** für Modell- und Kostenplanung. Register: [DEC-P7-1-001](../decisions/REGISTER.md#dec-p7-1-001) ff.

**Abgrenzungen:** Architektur & Kostenmessung [P0B.13](../foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung) · KI-Governance [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance) · Pakete & Zielkosten [P2](P2-Pricebook.md) · Fair Use & Kontingente [P5](P5-Aenderungen.md) · Gateway & Not-Aus [P6.15–P6.16](P6-KI-Rollen.md) · Skills & Test Studio [P4B](P4B-Skills.md) · QA [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) · Evaluierung **P7A** vor Benchmark **P7B** ([P6.18](P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen)).

**Leitsätze:** P6.20 **KI nur bei tatsächlichem Mehrwert** bleibt übergreifend; die **15 P7-Leitprinzipien** ([P7.20](#p720--verbindliche-leitprinzipien), [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#15-leitprinzipien-modelle-und-kosten-p7)) ergänzen sie für Modellwahl, Budget und Betrieb.

---

## P7.1 · Modellstrategie

**BESCHLOSSEN** · **Variante C** ([DEC-P7-1-001](../decisions/REGISTER.md#dec-p7-1-001))

Das interne **AI Gateway** wählt je Aufgabe nach **Aufgabenart**, **Qualitätsanforderung**, **Freigabe** und **Budget** anhand **fester Regeln**. Ein zusätzlicher **Auswahlagent** entfällt.

**Bevorzugt:** zuverlässige **regelbasierte** Lösung. **Sonst:** das **günstigste ausreichend zuverlässige** Modell. **Haupt-** und **Ersatzmodelle** werden erst nach **P7B** final zugeordnet.

Im **Master Admin** je Aufruf u. a. sichtbar: Kunde, Projekt, Rolle, Arbeitsschritt, Bezugsweg, Modellversion, Skills, erlaubte Eingabe inkl. Prompt, tatsächliche Ausgabe, Ein- und Ausgabetokens, verfügbare Cache- und Reasoning-Zähler, Bildzahl und Auflösung, Dauer, geschätzte bzw. gemeldete Kosten, Wiederholungen, Wechsel, Fehler, Abbruchgrund, verfügbares Qualitätsergebnis. **Zugriff, Maskierung, Aufbewahrung und Löschung** nach [P0B](../foundation/GRUNDLAGEN.md). **Keine** pauschale Rohdatenspeicherung. Fehlende Messwerte **kenntlich machen**.

---

## P7.2 · Anbieterstrategie

**BESCHLOSSEN** · **Variante C** ([DEC-P7-2-001](../decisions/REGISTER.md#dec-p7-2-001))

Eine **schlanke interne Schnittstelle** unterstützt **direkte APIs** und **optionale Aggregatoren**. Agenten greifen **ausschließlich** über das Gateway zu. **Gleiche Messung und Grenzen** für beide Wege.

Nur **benötigte** Anbindungen mit **belegtem Nutzen** entwickeln. **OpenRouter** ist die **einzige externe Modellanbindung ab Marktstart** über das MAGICKS AI Gateway ([DEC-P7A-9-19-001](../decisions/REGISTER.md#dec-p7a-9-19-001)) — **keine** Beschaffungsfreigabe; direkte Anbieter-APIs später; Wirksamkeit und Routing in **P7B**. Einkaufspreise: [P7A.9.20](P7A-Evaluierung.md#p7a920--einkaufspreise), [P7.19](#p719--einkaufspreise).

---

## P7.3 · Modellverwaltung

**BESCHLOSSEN** · **Variante C** ([DEC-P7-3-001](../decisions/REGISTER.md#dec-p7-3-001))

**Zulässigkeit** neuer Anbieter, Modelle für neue Aufgaben, Prompts, Skills, Playbooks und Sicherheitsregeln: nur **Git/Cursor** ([P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P6.19.1](P6-KI-Rollen.md#p6191--administrative-grenzen)).

Master Admin darf verfügbare Modelle und Preise **einsehen**, Kalkulationspreise **pflegen**, **Haupt- und Ersatzmodelle je Aufgabe nur aus den dafür freigegebenen Optionen** wählen, **deaktivieren**, im **Test Studio** vergleichen und Zuordnungen **zurücksetzen** — mit **Kosten-/Qualitätsvergleich** und Kennzeichnung fehlender Messwerte ([P7A — Audit 03](P7A-Evaluierung.md#audit-03--modellverwaltung)). Produktive Änderungen **versionieren** und **rückgängig machen**, soweit weiterhin zulässig. **Keine automatische Übernahme** aus Tests. Modellwechsel **aktiviert nicht** die Ausnahme bei ungeklärtem KI-Ausgang ([P7.18](#p718--ausfallsicherheit)).

| Funktion | Zuständigkeit |
| --- | --- |
| Neue Anbieter / neue Aufgabenzulassungen | Git/Cursor |
| Instruktionen, Skills, Playbooks, Sicherheitsregeln | Git (Master Admin lesbar) |
| Haupt-/Ersatzmodell je Aufgabe im Betrieb | Master Admin innerhalb Git-Freigaben |

**Kostenvergleich bei Modellwechseln (Audit 03):** Der Master Admin sieht bei der Auswahl **bisherige durchschnittliche Kosten**, **erwartete Kosten** der neuen Auswahl, **prozentuale Abweichung**, vorhandene **Testergebnisse**, **Qualitätsbewertung** und **Auswirkungen auf Paketbudgets**. Grundlage: AI Gateway und Test Studio. **Fehlende Messwerte** ausdrücklich kennzeichnen; **Schätzungen** von **gemessenen** Kosten trennen. Endgültige Modellauswahl nach **P7B** (Bezeichnungen A–F nur Beispiele). Produktive Änderungen versionieren und protokollieren; Rücknahme nur, wenn frühere Auswahl weiterhin freigegeben ist.

---

## P7.4 · Modellklassen

**BESCHLOSSEN** · **Variante C** ([DEC-P7-4-001](../decisions/REGISTER.md#dec-p7-4-001))

| Klasse | Typische Nutzung |
| --- | --- |
| **Economy** | Einfache Aufgaben |
| **Standard** | Typische Beratung, Recherche, Inhalte |
| **Premium** | Anspruchsvolle kreative oder technische Arbeit |
| **Spezial** | Nach Medienaufgabe (z. B. Bild) |

**Regelbasierte** Arbeit **ohne KI** bleibt möglich. Beispiele sind **keine** starren Rollenzuweisungen. **Paket und Budget** begrenzen den Umfang; die **Aufgabe** bestimmt die erforderliche Qualität.

---

## P7.5 · Modelleskalation

**BESCHLOSSEN** · **Variante C** ([DEC-P7-5-001](../decisions/REGISTER.md#dec-p7-5-001))

Bei **kleinen korrigierbaren Fehlern** gleiche Klasse. Bei **wiederholtem fachlichem Scheitern** geeigneteres Modell. Bei **erkennbar schwierigen** Aufgaben direkt passend starten. Fehlende Angaben über **MIA** klären. Bei **technischen Fehlern** [P7.18](#p718--ausfallsicherheit) anwenden.

Vor jedem **kostenpflichtigen** Versuch **Budget prüfen**. Erfolgreiche Teilschritte **erhalten**. Kritische Mängel **blockieren** die Freigabe. Bei **erschöpften Grenzen** stoppen und zentral zur **menschlichen Bearbeitung** eskalieren.

Master Admin konfiguriert Wiederholungen und Eskalationen innerhalb **fester Schutzgrenzen**. Konkrete Zahlen nach **P7B**.

---

## P7.6 · Kontextmanagement

**BESCHLOSSEN** · **Variante C** ([DEC-P7-6-001](../decisions/REGISTER.md#dec-p7-6-001))

Rolle, Grundregeln und **Core Skills** bereitstellen. **Task Skills** aufgabenbezogen, **Specialist Skills** bei Bedarf laden. Relevante Ausschnitte aus Kundendaten, Projekt, Gespräch, Code samt Abhängigkeiten und geprüften Ergebnissen verwenden.

**Gezielt nachladen**; vollständigen Kontext nur **begründet** einsetzen. Ausgaben bedarfsgerecht begrenzen. **Prompt Caching** nur bei Eignung, Zulässigkeit und wirtschaftlichem Nutzen. Verbrauch und **belegbare** Einsparungen messen. **Kein** zusätzliches komplexes Memory-System (Speicherarchitektur Detail → [OQ-10](../OPEN-QUESTIONS.md)).

---

## P7.7 · Budgetverteilung

**BESCHLOSSEN** · **Variante C** ([DEC-P7-7-001](../decisions/REGISTER.md#dec-p7-7-001))

[P2](P2-Pricebook.md) bleibt maßgeblich. **ONE**, **BUSINESS** und **PRO** behalten je **5 / 10 / 20 EUR** Zielkosten und **10 / 20 / 35 EUR** harte Erstellungskostenobergrenzen (**PLANWERTE**).

Flexible **Orientierungsbudgets** mit **geschützten Reserven** für QA und nötige Korrekturen. Nur **freie Mittel** automatisch umverteilen. Vor drohender Grenzüberschreitung **eskalieren**. **Keine automatische Erhöhung**. Master Admin kann Budgetwerte im **freigegebenen Rahmen** konfigurieren. Gateway zeigt **Soll und Ist**. **Akquise** vor Bestellung getrennt halten. Budget ist **kein Verbrauchsziel**. Verteilung nach **P7B** kalibrieren. [OQ-21](../OPEN-QUESTIONS.md) Detailregel Ziel vs. harte Obergrenze bleibt **OFFEN**.

**Nur Rechenbeispiel BUSINESS (EUR, illustrativ):** Recherche 0,50 + Art Direction 1 + Content 1 + Produktionsbilder 1,50 + Entwicklung 4 + QA 1 + Korrekturreserve 1 = **10**. Begründet **keine** Ausgabenfreigabe.

---

## P7.8 · Frühwarnung

**BESCHLOSSEN** · **Variante C** ([DEC-P7-8-001](../decisions/REGISTER.md#dec-p7-8-001))

Aufruf, Schritt, Projekt, Akquise, Teststudio, Tag, Monat und Anbieter **regelbasiert** überwachen. Master Admin konfiguriert Tages-, Monats- und Bereichsgrenzen sowie Warnschwellen. Meldungen zentral und optional per E-Mail. Anomalien erkennen; **Not-Aus** und Eskalation aus [P6.15](P6-KI-Rollen.md#p615--not-aus-und-kontrollierter-wiederanlauf) wiederverwenden.

Optionale Tests, Hintergrundanalysen, kostenlose Vorschauen und neue intensive Aufträge **abgestuft begrenzen**. Bestehende Aufträge nur mit verfügbaren **geschützten Reserven** fortführen. **Keine automatische Erhöhung**. **Live-Websites** bleiben erreichbar.

**70 / 85 / 95 / 100 %** für Hinweis, Warnung, Einschränkung und Ausgabenstopp sind **illustrative Planwerte** — keine festgelegte Produktionskonfiguration.

---

## P7.9 · Deckungsbeitrag

**BESCHLOSSEN** · **Variante C** ([DEC-P7-9-001](../decisions/REGISTER.md#dec-p7-9-001))

Abrechnungsdaten und Gateway-Verbrauch zusammenführen. Nettoerlöse, einmalige Akquise und Erstellung, laufende direkte Kosten inkl. Support, Änderungen, Domain, Hosting, Zahlungsgebühren und Zusatzleistungen **getrennt** ausweisen. Schätzungen und Umlagen **kennzeichnen**. Erfolglose Akquise **separat** und ohne Doppelzählung.

Monatliche und kumulierte Beiträge, Kostendeckungszeitpunkt, Auffälligkeiten sowie Paket- und Zusatzleistungsvergleiche im Master Admin zeigen. **Keine Vollkostenrechnung**. **Keine automatischen** Vertrags-, Preis- oder Leistungsänderungen aus dieser Auswertung.

---

## P7.10 · Modellüberwachung

**BESCHLOSSEN** · **Variante C** ([DEC-P7-10-001](../decisions/REGISTER.md#dec-p7-10-001))

Bestehende Betriebsdaten **regelbasiert** nach Kosten, Qualität, Laufzeit, Zuverlässigkeit, Eskalationen und Verfügbarkeit auswerten. Hinweise im Gateway. Neue Kandidaten **manuell** aufnehmen und im Teststudio vergleichen.

**Kein** eigener Überwachungsagent, **keine** permanenten bezahlten Hintergrundtests, **kein automatischer** Produktivwechsel. Maßstab: **Kosten je erfolgreich abgeschlossener vergleichbarer Aufgabe** inkl. Fehlversuchen, Korrekturen und Eskalationen.

---

## P7.11 · Modellversionierung

**BESCHLOSSEN** · **Variante C** ([DEC-P7-11-001](../decisions/REGISTER.md#dec-p7-11-001))

Soweit unterstützt **konkrete Versionen** verwenden und je Auftrag Modell und Konfiguration dokumentieren. Laufende Projekte möglichst **stabil** halten. Neue Versionen im **Teststudio** prüfen. Früh vor Abschaltungen warnen, Ersatz vorbereiten. Rückkehr nur zu **verfügbaren, weiter zulässigen** Versionen.

**Kein automatisches** produktives Upgrade, **keine** zusätzliche Versionsplattform.

---

## P7.12 · Datenklassen und zulässige Wege

**Ergänzung P7A.10:** Gestalterische Qualität bei Datenminimierung und Gateway-Prüfung je Auftrag — [P7A.10.2](P7A-Evaluierung.md#p7a102--datenschutz-und-gestalterische-qualität), [DEC-P7A-10-002](../decisions/REGISTER.md#dec-p7a-10-002).

**Ergänzung P7A.11:** Kosten je KI-Aufruf und Auswertungsmetadaten — [P7A.11.2](P7A-Evaluierung.md#p7a112--kosten-je-ki-aufruf), [DEC-P7A-11-002](../decisions/REGISTER.md#dec-p7a-11-002).

**BESCHLOSSEN** · **Variante C** ([DEC-P7-12-001](../decisions/REGISTER.md#dec-p7-12-001))

[P0B](../foundation/GRUNDLAGEN.md) wiederverwenden. Vor jeder Übermittlung zentral Inhalt **minimieren** und Anbieter, Modell, Bezugsweg, Region und Freigabe prüfen.

Öffentliche Unternehmensdaten, interne Briefings, personenbezogene Angaben und besonders zu schützende Geheimnisse unterscheiden. Öffentliche personenbezogene Daten behalten ihren Schutz. **Zugangsdaten, API-Schlüssel und Zahlungsgeheimnisse** nie an Modelle übermitteln. Protokolle schützen. **Identische Anforderungen** für Ersatzwege und Aggregatoren. Master Admin kann Schutzgrenzen **verschärfen**. Lockerungen nur im kontrollierten Entwicklungsprozess.

---

## P7.13 · Self-Hosting

**BESCHLOSSEN** · **Variante C** ([DEC-P7-13-001](../decisions/REGISTER.md#dec-p7-13-001))

Zum Start **externe APIs**. **Keine** eigene GPU-Infrastruktur und **keine** zusätzliche Architektur auf Vorrat. Später eigene Modelle über das Gateway prüfen, wenn reale Nutzung oder besondere Anforderungen dies rechtfertigen — Qualität, Lizenzen, Auslastung, Wartung, Gesamtkosten und Verfügbarkeit berücksichtigen.

**SYNQDRIVE** und sein **KVM 4** bleiben **ausgeschlossen**.

---

## P7.14 · Kandidatenkatalog

**BESCHLOSSEN** · **Variante C** ([DEC-P7-14-001](../decisions/REGISTER.md#dec-p7-14-001))

**Offene Vorauswahl** nach Aufgabe. OpenAI, Anthropic, Google, Mistral AI, DeepSeek, Qwen und xAI sind **beispielhafte Kandidaten** ohne Freigabe oder Rangfolge.

Zuerst **kostenfreie Vorprüfung** von Fähigkeiten, Preisen, Datenschutz, Regionen, Bezugswegen und benötigten Funktionen. **P7A** gemäß [P6.18](P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen) **vollständig vor P7B**. In **P7B** vergleichbare Aufgaben unter gleichen Bedingungen — Qualität, Kosten und Dauer messen. **Zwei bis vier** Kandidaten je Bereich sind **unverbindlicher Planwert**. Bildmodelle **getrennt** prüfen. Haupt- und Ersatzmodelle **erst danach** bestimmen.

---

## P7.15 · Bildstrategie

**BESCHLOSSEN** · **Variante C** ([DEC-P7-15-001](../decisions/REGISTER.md#dec-p7-15-001))

Website-Vorschau, mobile Konsistenz, Produktionsbilder, Bearbeitung und Logo-Einzelleistungen **getrennt** bewerten. **Akquisequalität** besonders gewichten. Freigegebenes Kundenmaterial nutzen, Auflösung anpassen, gezielt bearbeiten, Wiederholungen begrenzen. Vor Auslieferung Qualität prüfen.

Budgets für Akquise, Produktion und Einzelleistungen **trennen**. Kosten je Bild, vollständigem Entwurf und gewonnenem Kunden ausweisen. [OQ-09](../OPEN-QUESTIONS.md) (6 vs. 18 Ansichten) bleibt **OFFEN**. **Keine** Änderung der Akquiseregeln ([P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).

---

## P7.16 · Unabhängige QA

**BESCHLOSSEN** · **Variante C** ([DEC-P7-16-001](../decisions/REGISTER.md#dec-p7-16-001))

Verbindliche **unabhängige Freigabe** gemäß [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) und [P6.9](P6-KI-Rollen.md#p69--unabhängige-qa). Technische Prüfungen bevorzugt **regelbasiert**. Getrennte Prüfungskontexte und **risikogerechte** modellübergreifende Gegenprüfung bei **belegtem Nutzen**.

Bei Ersterstellung und individueller Entwicklung **anderes geeignetes Modell** bevorzugen. Gerenderte Desktop- und Mobilansichten mit Entwurf und Creative Brief vergleichen. Kritische Befunde **blockieren**; bei Bedarf eskalieren. Prüfergebnisse im Master Admin nachvollziehbar. Prüfqualität und Aufwand in **P7B** vergleichen.

---

## P7.17 · API-Schlüssel

**BESCHLOSSEN** · **Variante C** ([DEC-P7-17-001](../decisions/REGISTER.md#dec-p7-17-001))

Geschützte **Backend-Secrets**, getrennte Umgebungen soweit möglich. **Keine** Schlüssel in Code, Git-Dokumenten, Frontend, Agentenkontext, Logs oder Fehlerausgaben. Austausch über **geschützten Infrastrukturprozess**.

Master Admin sieht Anbieter, Schlüssel- und Verbindungsstatus, letzten Erfolg, Verbrauch, Kosten sowie verfügbare Guthaben- und Ablaufdaten. Anbieter **deaktivierbar**. Verbindungstests bei Kostenpflicht nur nach **transparenter Bestätigung**. **Keine** eigene Secret-Plattform, **keine** Klartextanzeige oder Bearbeitung im Dashboard.

---

## P7.18 · Ausfallsicherheit

**BESCHLOSSEN** · **Variante C** ([DEC-P7-18-001](../decisions/REGISTER.md#dec-p7-18-001))

Bei vorübergehendem Fehler **begrenzt wiederholen**; bei Anfragelimit **warten**. Bei **unklarem Ausführungsstatus:** **Sperre**, Anbieterstatus prüfen, Frist abwarten, Ergebnis zuordnen — **standardmäßig kein** weiterer kostenpflichtiger Versuch und **keine** verdeckte Bibliotheks-/Vermittler-Wiederholung.

**Ausnahme Audit 02** (konzeptionell beschlossen, bis erfolgreicher Prüfung und ausdrücklicher Aktivierung **deaktiviert**): nummerierter Ablauf wie [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme) — u. a. **bestehende Reservierung**, **keine fingierte Ausgabe**, Ersatz nur mit **zusätzlicher freier Deckung**, **geschützte Reserven** unberührt, erneute Prüfung von Auftrag/Fassung/Rechten/Sperren/Anbieterweg/Limits, **eigener Nachweis** je Versuch, **Ist-Kosten** beider Versuche, höchstens **ein** gültiges Ergebnis, **kein** doppelter Kundenverbrauch, **keine** Ersatzketten, bei Störungshäufung **Aussetzen** — nur über **AI Gateway**; **nie** für externe Wirkungen ([P7A — Audit 02](P7A-Evaluierung.md#audit-02--kontrollierte-interne-ki-ersatzversuche)).

Fehlerhafte Anbieter zeitweise **sperren**. Bei erschöpftem Guthaben sperren und melden; bei ungültigem Schlüssel weitere Versuche **stoppen**.

Nur **freigegebene Ersatzwege** (Modelle/Anbieter) nach erneuter Budget- und Datenprüfung — andernfalls sicher **pausieren**. Ergebnisse erhalten, zentral eskalieren, selektiv wiederanlaufen; Kunden bei relevanter Verzögerung informieren. [P6](P6-KI-Rollen.md)-Mechanismen wiederverwenden.

**P7B-Vorbereitung (Planung):** [P7A.14.12](P7A-Evaluierung.md#p7a1412--ai-gateway-und-ausfallsicherheit) sieht zuerst **Simulation** der sechs Gateway-Fälle **ohne** kostenpflichtige Aufrufe vor; reale Modelltests und Budgetfreigabe bleiben **gesondert**. Simulation und tatsächlicher Anbieternachweis getrennt darstellen ([DEC-P7A-14-012](../decisions/REGISTER.md#dec-p7a-14-012)).

**Websites, Formulare, Portal und reguläre Selbstbedienung** bleiben **KI-unabhängig**.

---

## P7.19 · Einkaufspreise

**BESCHLOSSEN** · **Variante C** ([DEC-P7-19-001](../decisions/REGISTER.md#dec-p7-19-001))

Verfügbare **Preisschnittstellen** nutzen; **manuelle Pflege** und **administrative Freigabe** ermöglichen. Änderungen anzeigen und Preise **historisch versionieren**. **OpenRouter** als primäre Preisquelle mit täglichem Abgleich und versioniertem **Einkaufsverzeichnis** im AI Center: [P7A.9.20](P7A-Evaluierung.md#p7a920--einkaufspreise), [DEC-P7A-9-20-001](../decisions/REGISTER.md#dec-p7a-9-20-001) — strikt getrennt vom Kunden-Pricebook.

Tokens, Cache, Reasoning, Bilder, Auflösungen, Recherche, Werkzeuge, gegebenenfalls Medien, Aggregatorgebühren und Währungsumrechnung berücksichtigen. Schätzungen, gemeldete Kosten und Abrechnung **getrennt** vergleichen; Abweichungen melden. Bekannte Erhöhungen **bereits vor Bestätigung konservativ** in der Budgetprüfung berücksichtigen. **Kein** eigenes Scraping. **Internes Einkaufsverzeichnis** und **Kunden-Pricebook** strikt trennen.

---

## P7.20 · Verbindliche Leitprinzipien

**BESCHLOSSEN** · **15 Prinzipien** ([DEC-P7-20-001](../decisions/REGISTER.md#dec-p7-20-001))

Für Entwicklung, Cursor-Agents und spätere Betriebsplanung gelten diese Prinzipien. Die **35 Architekturprinzipien** ([P0B.1](../foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien)) bleiben **unverändert**. Überlappungen **referenzieren** — keine parallele Governance.

| # | Prinzip |
| --- | --- |
| 1 | KI nur bei tatsächlichem Mehrwert ([P6.20](P6-KI-Rollen.md#p620--ki-nur-bei-tatsächlichem-mehrwert)) |
| 2 | Das kostengünstigste Modell einsetzen, das die erforderliche Qualität zuverlässig erreicht |
| 3 | Die Aufgabe bestimmt die Modellklasse, das Kundenpaket den Leistungsumfang und das Budget |
| 4 | So wenig Kontext wie möglich, so viel wie erforderlich |
| 5 | Verfügbare Budgets müssen nicht ausgeschöpft werden |
| 6 | Qualitätssicherung bleibt unabhängig und risikogerecht |
| 7 | Kosten pro erfolgreich abgeschlossener Aufgabe sind entscheidend |
| 8 | Keine produktiven Modellwechsel ohne kontrollierte Freigabe |
| 9 | Keine unnötigen Anbieterabhängigkeiten |
| 10 | Infrastruktur wächst mit dem nachgewiesenen Bedarf |
| 11 | Datenschutz und Sicherheitsgrenzen haben Vorrang |
| 12 | KI-Ausfälle dürfen den regulären Plattformbetrieb nicht beeinträchtigen |
| 13 | Jede kostenpflichtige KI-Ausführung muss nachvollziehbar sein |
| 14 | Automatisierung darf keine unkontrollierten Folgekosten erzeugen |
| 15 | Optimierungen müssen einen messbaren wirtschaftlichen oder qualitativen Nutzen haben |

Verbindlich auch in [GRUNDLAGEN](../foundation/GRUNDLAGEN.md#15-leitprinzipien-modelle-und-kosten-p7) und [AGENTS.md](../../AGENTS.md).

---

## Geplante Prüffälle (Konzept — nicht implementiert)

| ID | Ausgangslage | Aktion | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| **PF-P7-01** | Strukturierte Öffnungszeitenänderung | Portal | **Kein** Modellaufruf; bei Textanfrage Auswahl und Verbrauchsdaten mit zulässiger Ausgabe nachvollziehbar |
| **PF-P7-02** | Gleicher Aufgabentyp, zwei freigegebene Bezugswege | Vergleich | Vergleichbare Kosten; jeweiliger **tatsächlicher** Weg sichtbar; unzulässige Wege **gesperrt** |
| **PF-P7-03** | Testgewinner im Studio | Freigabe | Isoliert bis Freigabe; produktive Zuordnung rückverfolgbar und rücksetzbar; UI erlaubt **keine** neue Sicherheitsregel |
| **PF-P7-04** | ONE-Kunde, Premium-Aufgabe mit Budget | Ausführung | Premium zulässig wenn begründet; Telefonnummer **regelbasiert** ohne Paketbindung |
| **PF-P7-05** | Fehlender Kundenfakt; wiederholtes fachliches Scheitern | Eskalation | Rückfrage über MIA; nur **zulässige** Eskalation; bei leerem Budget **Stopp** |
| **PF-P7-06** | Überschrift ändern | Kontext | Nur erforderliche Inhalte/Abhängigkeiten; bei Lücke gezielt nachladen; **keine** erfundene Cache-Ersparnis |
| **PF-P7-07** | BUSINESS-Erstellung, Kundenbilder, parallele Teilschritte | Budget | Kundenbilder sparen Produktionsbudget; freie Mittel ungenutzt oder zulässig verschoben; QA-/Korrekturreserven **geschützt** |
| **PF-P7-08** | Ausgabenspitze; Budget erschöpft | Warnung | Optionale Arbeit stoppt nach Regel; **keine** weiteren Ausgaben; Website **online** |
| **PF-P7-09** | Monatsansicht Deckungsbeitrag | Auswertung | Bei 59,89 EUR Netto und 5 EUR laufend direkt → 54,89 EUR vor Einmal-/Gemeinkosten; Einmalkosten **einmalig** kumuliert |
| **PF-P7-10** | Fünf Versuche à 0,03 EUR vs. ein Versuch 0,10 EUR | Auswertung | Gesamt 0,15 EUR sichtbar; bei gleicher Qualität Einzelversuch günstiger; ohne Erfolg **kein** scheinbarer Nullpreis |
| **PF-P7-11** | Neues Modell während laufendem Build | Version | Build behält Konfiguration; bei Modellentfall nur freigegebener Ersatz oder **Pause** |
| **PF-P7-12** | Art Direction mit Logo | Datenweg | Branche + freigegebenes Logo; private Kontakt-/Rechnungsdaten **entfallen**; falscher Ersatzweg/Region **blockiert** |
| **PF-P7-13** | Steigende API-Kosten | Prüfung | Prüfung Self-Hosting möglich; **keine** automatische Beschaffung; **kein** fremdes KVM 4/SYNQDRIVE |
| **PF-P7-14** | Bekannter Kandidat ohne Funktion | Katalog | **Keine** automatische Freigabe; Vorauswahl löst **keinen** kostenpflichtigen Test aus |
| **PF-P7-15** | 100 Interessenten à 1,50 EUR Bild; 15 Abschlüsse | Bild-KPI | 10 EUR Bildkosten je gewonnenem Kunden; bei null Abschlüssen Kosten zeigen, Quotient **nicht berechenbar** |
| **PF-P7-16** | QA Desktop vs. Mobil | Freigabe | Mobilfehler erkannt; kritischer Befund blockiert trotz positivem Developer-Status |
| **PF-P7-17** | Ungültiger API-Schlüssel; Verbindungstest | Admin | Nur geschützter Fehlerstatus; kostenpflichtiger Test **ohne Bestätigung** aus |
| **PF-P7-18** | Bild-Timeout, Totalausfall | Ausfall | Sperre und Abgleich; **kein** Folgeversuch bei unklarem Status; nach Aktivierung höchstens **ein** interner Gateway-Ersatz gemäß Audit 02; Formular und Portal **nutzbar** |
| **PF-P7-19** | Gemeldete Preiserhöhung; ungeprüfte Senkung | Einkauf | Gateway prüft **konservativ**; historische Kosten und Kundenpreis unverändert; Senkung vergrößert Budget **nicht** automatisch |
| **PF-P7-20** | Günstiges Modell scheitert an Qualität/Datenschutz | Freigabe | **Keine** produktive Freigabe; Testgewinn allein ändert **keine** Zuordnung |