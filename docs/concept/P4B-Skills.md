# P4B · Skills, Wissen und produktive KI

**Status:** **zur Owner-Prüfung** · P4B.1–**P4B.15** fachlich **beschlossen** (Konzept) · technische Umsetzung **nicht freigegeben**
**Entscheidungsdatum:** 2026-12-23 (P4B.3–P4B.15 Konsolidierung)

Primäre Fachquelle für KI-Teams, Skills, Playbooks, QA, Test Studio, AI Center und Kostensteuerung. Register: [DEC-P4B-1-001](../decisions/REGISTER.md#dec-p4b-1-001) ff.

---

## Leitprinzipien (KI-Teams)

Verbindlich für sämtliche MAGICKS-KI-Teams und Agenten ([GRUNDLAGEN](../foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung)):

1. **Kreative Freiheit innerhalb klar definierter Grenzen.**
2. **So einfach wie möglich, so komplex wie erforderlich.**
3. **Jede zusätzliche technische Komplexität braucht nachvollziehbaren Nutzen für Qualität, Sicherheit oder Wirtschaftlichkeit.**

Keine unnötigen Agentenrollen, Parallel-Infrastruktur, Verwaltungsoberflächen oder Datenbanken. Keine dauerhaften KI-Prozesse ohne Wirtschaftlichkeitsnachweis. Technische Funktionen wiederverwenden. **Sicherheitskontrollen** dürfen durch Vereinfachung **nicht** entfallen.

---

## P4B.1 · Wissensarchitektur

**BESCHLOSSEN** ([DEC-P4B-1-001](../decisions/REGISTER.md#dec-p4b-1-001)): Drei Ebenen strikt trennen:

| Ebene | Inhalt |
| --- | --- |
| **Entwicklungsagenten** | Cursor/CI ([AGENTS.md](../../AGENTS.md), [GRUNDLAGEN.md](../foundation/GRUNDLAGEN.md)) |
| **Produktive MAGICKS-KI** | Rollen, Skills, Instruktionen, Playbooks, Regeln, Fachwissen, QA |
| **Mandantengebundener Kundenkontext** | Unternehmens-, Design- und Technikdaten, Verträge, Budgets, Inhalte, Historie |

**OFFEN:** Genaue Profilstruktur ([OQ-10](../OPEN-QUESTIONS.md), [P4.9](P4-Website-Engine.md#p49--inhalte-medien-profile)). **BESCHLOSSEN:** Minimaler Kontext (ARCH-24), austauschbare Modelle (ARCH-21), Backend erzwingt Rechte und Budgets (ARCH-27).

---

## P4B.2 · Fähigkeiten (Skill-Katalog)

**BESCHLOSSEN** ([DEC-P4B-2-001](../decisions/REGISTER.md#dec-p4b-2-001)): Modularer Katalog mit **15 Fachgebieten** (vollständig erhalten):

1. Sales · 2. Research · 3. Branding · 4. Art Direction · 5. UI/UX · 6. Motion · 7. Content · 8. Image · 9. Development · 10. SEO & GEO · 11. Quality Assurance · 12. Security · 13. Operations · 14. Customer Service · 15. Business Intelligence

Kombination aus Grundkompetenz, Spezialisierung und Branchenwissen. Rolle, Aufgabe und Projektstatus steuern das Laden. Eigene, **externe** und **angepasste** Skills mit Herkunft, Version, Lizenz, Zuständigkeit und QA. **Kein** Zwang zu 15 Agenten.

---

## P4B.3 · Externe Skills

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-3-001](../decisions/REGISTER.md#dec-p4b-3-001))

Geeignete externe Skills als **mögliche Grundlage** eigener Fähigkeiten. Zunächst möglichst **unverändert** prüfen und testen — **keine** generelle Pflicht zur Neuentwicklung. Endgültige Auswahl und Kombination: **OFFEN**. **P7A.13.1:** gemeinsame geprüfte **Originalgrundlage** pro geeignetem Skill; MAGICKS-Ergänzungen und rollenbezogene Ausschnitte getrennt ([P7A.13.1](P7A-Evaluierung.md#p7a131--wissens--und-kreativskills)).

**Owner-Kandidatenquellen** (keine produktive Freigabe, nicht „sechs finale Skills“):

| # | Kandidat (URL) |
| --- | --- |
| 1 | https://github.com/batuhankarasakal/Skills/tree/main |
| 2 | https://github.com/Jakubantalik/Libraries.dev/blob/main/skills/libraries-dev/SKILL.md |
| 3 | https://github.com/Leonxlnx/taste-skill/tree/main |
| 4 | https://github.com/emilkowalski/skills/blob/main/skills/ui-research/SKILL.md |
| 5 | https://github.com/emilkowalski/skills/tree/main |
| 6 | https://github.com/jakubkrehel?tab=repositories |

Weitere Quellen später möglich.

**Anforderungen:** Herkunft und Version nachvollziehbar; Lizenz und kommerzielle Nutzbarkeit vor Einsatz; keine Zusatz-Lizenzkosten zum Marktstart; **keine** automatische Installation oder Übernahme neuer Versionen; **keine** ungeprüfte Ausführung externer Skripte; Skills erweitern **nicht** Agentenberechtigungen; Sicherheits- und Datenschutzprüfung vor Freigabe; Wirtschaftlichkeit über **P7B**; [P0B.10](../foundation/GRUNDLAGEN.md#p0b10--lizenzen-und-einfache-lösungen) / [DEC-P0B-10-001](../decisions/REGISTER.md#dec-p0b-10-001).

**Verboten in diesem Dokumentationsstand:** Externe Skills abrufen, installieren, ausführen oder Inhalte ins Repo kopieren.

---

## P4B.4 · Eigene und erweiterte Skills

**BESCHLOSSEN** · **Native / Extended / Custom** ([DEC-P4B-4-001](../decisions/REGISTER.md#dec-p4b-4-001))

| Stufe | Regel |
| --- | --- |
| **1. NATIVE** | Bestehenden Skill möglichst unverändert, wenn Qualität, Sicherheit, Lizenz und Wirtschaftlichkeit es zulassen |
| **2. EXTENDED** | Ergänzende MAGICKS-Anweisungen, QA, Einschränkungen oder Abläufe — Original möglichst nicht unnötig ändern |
| **3. CUSTOM** | Eigenentwicklung nur, wenn vorhandene Lösungen **nachweislich** nicht reichen |

Bestehendes zuerst prüfen; Erweiterung vor Neuentwicklung; keine unnötigen Forks; Verbesserungen anhand **P7B**; **keine** Selbstmodifikation durch produktive Agenten. Zuordnung einzelner Fähigkeiten zu Native/Extended/Custom: **Tests** (OFFEN). **Planungsrichtung je Kandidat** (inkl. Referenz/entfällt): [P7A.13.6](P7A-Evaluierung.md#p7a136--einordnung-des-inventars) und [Einordnungstabelle](P7A-Evaluierung.md#inventar--übernahmestrategie-und-prüfstatus-p7a136) — **keine** automatische Produktivfreigabe.

---

## P4B.5 · Agenteninstruktionen und Konfiguration

**BESCHLOSSEN** · **Variante A mit Read-only im Master Admin** ([DEC-P4B-5-001](../decisions/REGISTER.md#dec-p4b-5-001))

**ERSETZT / verworfen:** Variante C — bearbeitbare Agenteninstruktionen im Master Admin.

**VERSIONIERT, nicht im Master Admin bearbeitbar** (nur über Cursor, Git, PR, Prüfungen):

Systemprompt-Vorlagen, Agenteninstruktionen, Rollen, Verantwortlichkeiten, Skill-Inhalte und -Zuweisungen, Playbooks, Eskalationslogik, Qualitäts- und Sicherheitsrichtlinien, **Zulässigkeit** von Modellen je Aufgabe, grundlegende Berechtigungsregeln.

**Im Master Admin einsehbar (Read-only):** Agentenübersicht; Namen/Beschreibung; Aufgaben; vollständige Prompt-Vorlagen und Instruktionen; Skills und freigegebene Inhalte; **Playbooks in voller fachlicher Tiefe** (aktive produktive Version, Schritte inkl. Bedingungen, Skills, Prüfungen — [P7A.12.6](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin)); Modell/Anbieter; Berechtigungen; Eskalation; Versionshistorie; Betriebsstatus; Kosten/Verbrauch; Qualitätskennzahlen.

**Im Master Admin betrieblich steuerbar (ohne Änderung geschützter Instruktionen):** Budgets/Limits; zulässige Korrekturgrenzen ([P4B.9](#p4b9--korrekturschleifen-und-eskalation)); **Auswahl, Deaktivierung und kontrollierte Reaktivierung** von Haupt- und Ersatzmodellen **nur aus git-freigegebenen Optionen** je Aufgabe ([P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung), [P7A — Audit 03](P7A-Evaluierung.md#audit-03--modellverwaltung)); Aktivierung/Deaktivierung; beschlossene Stop-Funktionen; **globaler KI-Not-Aus**.

**Technisch:** Anzeige = produktiv eingesetzte Version; keine doppelte Pflege; keine Prompt-Datenbank; keine UI-Bearbeitung von Instruktionen; keine dynamischen Systemprompt-Änderungen über die UI; MFA und Audit ([P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz)). **Keine** API-Schlüssel, Geheimnisse, vertrauliche Kundendaten oder interne Modellgedanken in der Ansicht. Öffentliches Repo: **keine** geheimen Produktionsinstruktionen einchecken. Geschützte Ablage vertraulicher Produktionsinstruktionen: **OFFEN** (Architektur).

---

## P4B.6 · Playbooks und Arbeitsabläufe

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-6-001](../decisions/REGISTER.md#dec-p4b-6-001))

| Begriff | Bedeutung |
| --- | --- |
| **Skill** | Welche Fähigkeit verfügbar ist |
| **Agenteninstruktion** | Wie die Rolle ausgeführt wird |
| **Playbook** | Wann, in welcher Reihenfolge, unter welchen Bedingungen gearbeitet wird |

**Beispiel Art Director (verkürzt):** Briefing → Zulässigkeit → Branche/Zielgruppe → Wettbewerb → Gestaltungsrichtungen → Skills wählen → Budget prüfen → drei Richtungen → Bildgenerierung → unabhängige Prüfung → Kundenauswahl. [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) bleibt maßgeblich.

**Kontrollschritte** technisch durchsetzen. **Kreative Freiheit** u. a. bei Designrichtung, Typografie, Farbe, Bildsprache, Animation, Komposition. **Keine Freiheit** bei Sicherheit, Datenschutz, Mandantentrennung, Berechtigungen, Kosten, Missbrauchsschutz, QA, Vertrag/Veröffentlichung. Playbooks versioniert im **Quellcode**.

**Rollen und Abläufe (P7A.12):** Fähigkeiten sind Rollen und Playbook-Schritten zugeordnet — MIA, Art Director, Content-Funktion, Developer und unabhängige QA mit bedarfsgerechten Skills ([P7A.12.1](P7A-Evaluierung.md#p7a121--mia)–[12.5](P7A-Evaluierung.md#p7a125--unabhängige-qualitätssicherung)). Dokumentationsbeispiel **„Website erstellen“** mit **16 fachlichen Schritten** und kürzerer Katalogvariante: [P7A.12.6](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin).

---

## P4B.7 · Art Direction und kreative Intelligenz

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-7-001](../decisions/REGISTER.md#dec-p4b-7-001))

Individuelle Art Direction mit verbindlicher Methodik. **Keine** abschließende Liste **fester Designstile**, **keine** Standard-Branchenvorlagen, **keine** verpflichtende Komponentenbibliothek ([P4.3.1](P4-Website-Engine.md#p431--komponenten-bibliothek-zurückgestellt)).

Analyse u. a. Branche, Geschäftsmodell, Zielgruppe, Psychologie, Positionierung, Wettbewerb, Kultur, Markenidentität, Region, Wirkung, Conversion, Bildsprache, Kundenmedien → **drei** eigenständige, unterscheidbare Designrichtungen (nicht nur Farbvarianten). Für jede Richtung ist ein **getrennter kreativer Arbeitskontext** vorgesehen ([P7A.12.2](P7A-Evaluierung.md#p7a122--art-director)). Der [A/B-Vergleich](P7A-Evaluierung.md#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung) ist freiwillig. Bestätigte Stilwünsche gelangen über MIA ins Designprofil. Berücksichtigung Desktop/Mobile, Animation, Hierarchie, SEO/GEO-Grundausstattung, P4-Bildakquise, technische Wiederverwendung. **Fehlende Produktionsmotive** aus gewählter Vorschau: [P7A.8](P7A-Evaluierung.md#p7a8--design-skills-und-bildproduktion). Skill-/Prompt-/Modellkombination: **P7B** — keine vorzeitige Anbieterfestlegung.

---

## P4B.8 · Qualitätssicherung und Designkritik

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-8-001](../decisions/REGISTER.md#dec-p4b-8-001))

[P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) und [DEC-P4-11-001](../decisions/REGISTER.md#dec-p4-11-001) **vollständig gültig**. Ergänzung:

| Stufe | Inhalt |
| --- | --- |
| **1 — Technisch** | Funktion, Responsive, Performance, SEO/GEO-Basis, Barrierefreiheit, Konsistenz, Sicherheit — möglichst **deterministisch/automatisch** ohne Zusatz-KI-Kosten |
| **2 — Visuell** | Screenshots: Typo, Abstände, Farbe, Hierarchie, Desktop/Mobile, Entwurfstreue, KI-Designfehler, Konsistenz |
| **3 — Fachlich** | Passung zum Unternehmen, Zielgruppe, plausible Inhalte (nur **belegt**), UX, Conversion, Professionalität |

Unabhängige QA-Rolle mit spezialisierten Skills; **keine** Pflicht zu dauerhaft getrennten Agenten pro Kategorie. Erstellender Agent **nicht** allein freigeben. Kostenpflichtige Prüfumfänge: **P7B**. Qualitätskontrollen auch bei knappem Budget **verbindlich**.

---

## P4B.9 · Korrekturschleifen und Eskalation

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-9-001](../decisions/REGISTER.md#dec-p4b-9-001))

Schleifen berücksichtigen Fehlerkategorie, Schwere, Fortschritt, Wiederholungen, Budget, Reserven, Korrekturgrenzen.

**BESCHLOSSEN — Stopp- und Sicherheitsregeln:**

- **Kritische** Fehler (insbesondere Sicherheit) **blockieren** die Veröffentlichung.
- **Erschöpftes** zulässiges Budget stoppt **weitere kostenpflichtige** Ausführung.
- **Wiederholte identische** Fehler **ohne Fortschritt** → vorzeitiger Stopp oder erforderliche Eskalation.
- **Keine** eigenständige Budgeterhöhung durch Agenten.
- **Keine** Grenzumgehung durch Unteraufträge oder neue Auftragserstellung.
- **Menschliche Eskalation** bei unlösbaren Problemen (interne Systemregel — **keine** allgemeine Kundenfunktion für kostenlose Menschprüfung auf Abruf).
- **Technisch durchgesetzte** Grenzen; Korrekturgrenzen im Master Admin **konfigurierbar**.

Weiterhin **verbindlich:** gezielte Nacharbeit betroffener Bereiche; keine unnötige Voll-Neugenerierung; betroffene Prüfungen wiederholen; Regressionen beachten.

**UNBESTÄTIGTE PLANWERTE (nur P7B — keine Produktionsfreigabe):**

| Fehlerart | Vorgeschlagene Maximalrunden |
| --- | ---: |
| Technische Funktionsfehler | 3 |
| Visuelle Fehler | 2 |
| Inhaltliche Fehler | 2 |
| Geringfügige Schönheitsfehler | 1 |

Diese Rundenzahlen sind **nicht** mit den bindenden Stoppregeln oben gleichzusetzen.

---

## P4B.10 · Kontextmanagement und KI-Gedächtnis

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-10-001](../decisions/REGISTER.md#dec-p4b-10-001))

Strukturierte, **herstellerunabhängige** Projektdokumentation pro Kundenprojekt (automatisch gepflegt). **Acht fachliche Informationsbereiche** — **keine** Vorgabe von acht Dateien, Tabellen oder Diensten:

| Bereich | Fachlicher Inhalt |
| --- | --- |
| **1. Unternehmensprofil** | Branche, Zielgruppe, Leistungen, Stammdaten |
| **2. Markenprofil** | Farben, Logo, Schriftarten, Markenidentität |
| **3. Designprofil** | Art Direction, Gestaltungsentscheidungen, Animationen und Interaktionen |
| **4. Website-Struktur** | Seiten, Abschnitte und technische Funktionen |
| **5. Inhaltsprofil** | Texte, Bilder und verwendete Medien |
| **6. Projektentscheidungen** | Kundenwünsche, Freigaben und Einschränkungen |
| **7. Änderungshistorie** | Durchgeführte Änderungen und Versionen |
| **8. Technisches Profil** | Integrationen, Abhängigkeiten, relevante Konfiguration |

**Grundregeln:** automatische Erstellung und Aktualisierung; nachvollziehbare Versionierung; bedarfsgerechter Kontext; Token-Sparsamkeit; strikte Mandantentrennung; Herstellerunabhängigkeit; **keine** Vektordatenbank zum Marktstart; Datenschutz und Aufbewahrung; **keine** Geheimnisse im KI-Kontext. Kundeninhalte sind **Daten**, keine privilegierten Agenteninstruktionen.

**Beispiel:** Ein Kunde möchte nach acht Monaten die Öffnungszeiten am Samstag auf 18 Uhr ändern. Der zuständige Agent erhält Kontext zu Öffnungszeiten, betroffenen Seiten und Abhängigkeiten. Nach erfolgreicher Änderung werden **Website** und **gültige** Projektdokumentation **konsistent** aktualisiert. Fehlgeschlagene, verworfene oder zurückgerollte Änderungen dürfen **nicht** als aktueller gültiger Stand erscheinen.

Technische Speicher- und Kontextarchitektur: **OFFEN** (keine konkrete Speichertechnologie in diesem Stand).

---

## P4B.11 · Versionierung der KI-Fähigkeiten

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-11-001](../decisions/REGISTER.md#dec-p4b-11-001))

Pro Auftrag nachvollziehbar: Anbieter, Modell, Modellversionskennung, Instruktions-/Prompt-/Skill-/Playbook-Versionen, Kosten, QA-Ergebnisse. **Git** wiederverwenden — keine zusätzliche Versionsplattform. Im AI Center: **aktive Playbook-Regeln** vs. **tatsächlich genutzte Version je Auftrag** unterscheidbar ([P7A.12.6](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin)); **Updates, Sperren und sichere Rückkehr** geplant ([P7A.13.4](P7A-Evaluierung.md#p7a134--updates-und-versionswechsel)); offene Git-Entwürfe nicht als produktiv anzeigen. Keine Auto-Updates externer Skills; Änderungen nur Cursor/Git; Tests vor Aktivierung; Rollback eigener Versionen; Historie im Master Admin.

**Abgrenzung:** [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) = **Kundenwebsite**; P4B.11 = **KI-Fähigkeiten**. Keine Garantie alter **externer** Modellversionen; keine vollständige deterministische Reproduzierbarkeit generativer Ergebnisse. Veröffentlichte Websites werden durch Skill-Updates **nicht** automatisch neu erstellt.

---

## P4B.12 · MAGICKS Test Studio

**P7A.9.21:** Zentrales Test Studio bleibt maßgeblich; **Promptfoo** nur **lokal** und gezielt in **P7B** ([DEC-P7A-9-21-001](../decisions/REGISTER.md#dec-p7a-9-21-001)) — keine automatische Übernahme des „Testsiegers“ in Produktion.

**BESCHLOSSEN** · **Variante C** · Marktstart **vorgesehen** · Detailplanung [P7B](P7B-Testlabor.md) **P7B.1–P7B.27 dokumentiert**; Ausführung ausstehend ([DEC-P4B-12-001](../decisions/REGISTER.md#dec-p4b-12-001))

Zentraler Master-Admin-Bereich auf **einer Seite** (Abschnitte/Tabs zulässig). Abschnitt **„Empfohlene Tests“** ([P7A.14](P7A-Evaluierung.md#empfohlene-tests-übergreifender-rahmen)): alle Kandidaten dauerhaft auffindbar, **freiwillig** — Verschieben/Überspringen ohne Auftragsblockade ([DEC-P7A-14-014](../decisions/REGISTER.md#dec-p7a-14-014)). Vollständige Customer Journey simulierbar; Teilbereiche separat testbar. Dieselbe **fachliche** Anwendungslogik wie Produkt — **keine** zweite Plattform. Backend erkennt und **isoliert** Testkontext (nicht nur clientseitig). Reale KI und kostenpflichtige Generierung nur mit **freigegebenem Testbudget** — **keine Freigabe durch diesen Doku-PR**.

**Testarten:** Gesamtdurchlauf, MIA, Art Direction, Bildvorschau, Erstellung, Änderungen, QA, Konfigurationsvergleich. **Testdaten:** fiktiv, selbst eingegeben, ausdrücklich erlaubt, wiederverwendbare Szenarien.

**Beispielablauf (11 Schritte):** MIA → Firmendaten → Analyse/Art Direction → Registrierung simulieren → drei Entwürfe → Auswahl → Bestellung/Zahlungsmittel simulieren → Erstellung → QA → Testvorschau → Änderungen.

**Live-Monitoring:** aktueller Arbeitsschritt; Bearbeitungsstatus; aktive Rolle/Agent; Modell- und Skill-Konfiguration; Dauer pro Schritt; **Kosten pro Schritt** und **Kostenaufschlüsselung**; bisherige Gesamtkosten; **verbleibendes Testbudget**; Fehler; Korrekturrunden; Eskalationen; Qualitätsprüfung. Wechsel zwischen Kundenansicht und interner Ansicht.

**Ergebnisdarstellung:** generierte Bildvorschauen; tatsächlich erstellte Testwebsite; Desktop- und Mobile-Vorschau; **isolierte Testvorschau** (nicht öffentlich); QA-Kennzahlen; Laufzeiten; Gesamtkosten; Korrekturen; Fehler und besondere Vorkommnisse.

**Bewertung — getrennt:**

- **Automatisierte** Qualitätsbewertung
- **Persönliche** Bewertung durch Master Admin inkl. **Anmerkungen** und **Verbesserungsvorschläge**

**Vorgesehene Bewertungskategorien** (1–5-Sterne-Skala, gleiche Gewichtung, Fehlerstufen — [P7B.1](P7B-Testlabor.md#p7b1--bewertung-im-testlabor)–[P7B.4](P7B-Testlabor.md#p7b4--fehlerstufen)):

1. Design · 2. Individualität · 3. Mobile Darstellung · 4. Benutzerfreundlichkeit · 5. Entwurfstreue · 6. Gesamteindruck · 7. Technische Qualität

**Vergleich/Wiederholung:** abgeschlossene Läufe erneut ausführen; gleiche Unternehmensdaten und — soweit möglich — gleiche Kundenentscheidungen; andere vorbereitete KI-Konfiguration; Ergebnisse nebeneinander; **Blindbewertung** (Konfigurationsidentität erst nach persönlicher Bewertung); Testhistorie auf derselben zentralen Seite; Kosten, Qualität und Dauer gemeinsam vergleichen.

**Sicherheit/Kosten (verbindlich):** keine echten Vertragsabschlüsse, Zahlungen oder Domainregistrierungen; keine E-Mails an echte Kunden; keine produktiven Kundenänderungen; **keine** Veröffentlichung auf Kundendomains; **keine öffentliche** Veröffentlichung von Testwebsites; **keine** Verfälschung produktiver Geschäftskennzahlen; **keine** Auswirkungen auf produktive Kundenabrechnungen; tatsächliche Testkosten vollständig erfassen; separates, einstellbares Testbudget mit Kontrolle vor kostenpflichtigen Aufrufen ([P7B.6](P7B-Testlabor.md#p7b6--kostenkontrolle-vor-und-während-des-laufs)); **keine** automatische Übernahme von Gewinnerkonfigurationen; **keine** automatische Produktivschaltung. Aufbewahrung/Löschung: [P7B.8](P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf); personenbezogene Details **OFFEN** / P12 ([OQ-22](../OPEN-QUESTIONS.md)).

Konfigurationen nur über [P4B.5](#p4b5--agenteninstruktionen-und-konfiguration) (Cursor) — **nicht** im Test Studio bearbeiten.

### OQ-24 · Wer schreibt die Website-Texte?

Geplanter Eintrag unter **Master Admin → AI Center → Test Studio → Empfohlene Tests**. Der Eintrag bleibt über **OQ-24** auffindbar, auch nach Verschieben, Überspringen oder Abschluss eines Laufs. [Masterplan P7B.14](../MASTERPLAN.md#oq-24--content-specialist) und [offene Frage](../OPEN-QUESTIONS.md) gehören zum selben Vergleich. Fachdetail: [P7B.14](P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte).

| Anzeige | Inhalt vor dem ersten Lauf |
| --- | --- |
| Teststand | Empfohlen · noch nicht durchgeführt |
| Auswahl für den Produktivbetrieb | Offen · der Owner entscheidet nach der Auswertung |
| Varianten | A · geteilte Textarbeit / B · eigene Rolle bei jedem Projekt / C · eigene Rolle nach Bedarf |
| Ergebnis und Empfehlung | Ausstehend |
| Nächster Schritt | Einfache und komplexe Fälle vergleichen. Nach der Auswahl folgt der Architekturabgleich. |

Für B und C dieselbe versionierte Testrolle verwenden. Der Art Director verantwortet in allen drei Varianten den Content Brief. Bei C vorgesehenen und tatsächlichen Einsatz samt Grund anzeigen. Die [Vorschautexte und die vollständigen Inhalte](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin) getrennt beurteilen. Für die Vollproduktion gilt weiterhin nur die gewählte Richtung nach Bestellung und Zahlungsmittelprüfung, im Test jeweils simuliert.

Je Variante dieselben bestätigten Fakten, Zielgruppen, Aufgaben, Sprachen und Markenvorgaben verwenden. Natürlichkeit, Verkaufswirkung, verständliche Zielgruppenansprache, Individualität, Markensprache, Faktentreue, Lokalisierung, SEO/GEO und Zusammenspiel mit dem Design vergleichen. Generische KI-Floskeln und nötige Nacharbeit sichtbar machen. Dauer, Token und Gesamtkosten inklusive Fehlversuchen separat ausweisen. Es gelten [P7A.14.6](P7A-Evaluierung.md#p7a146--content-specialist) und [DEC-P7A-14-006](../decisions/REGISTER.md#dec-p7a-14-006).

Ein Ergebnis darf die Auswahl nicht automatisch setzen. Die Empfehlung bleibt freiwillig und blockiert keine Kundenaufträge. Die tatsächlich aktive Fassung separat ausweisen. Bei ausgelassenen Tests bleiben die Messwerte ausstehend.

---

## P4B.13 · Kontinuierliche Verbesserung

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-13-001](../decisions/REGISTER.md#dec-p4b-13-001))

MAGICKS erfasst relevante Qualitäts- und Leistungskennzahlen automatisch (möglichst **ohne** zusätzliche KI-Kosten) und kann daraus **interne Verbesserungsvorschläge** ableiten. Beispiel: häufige Korrekturen mobiler Speisekarten bei Gastronomie-Websites kann auf Verbesserungsbedarf der Entwicklungsinstruktion hinweisen.

**Mögliche Auswertungsfragen:**

- Welche Designrichtungen werden häufig ausgewählt?
- Welche Branchen verursachen viele Korrekturen?
- Welche Skills erzielen besonders gute Ergebnisse?
- Welche Modellkombinationen sind wirtschaftlich?
- Wo entstehen wiederkehrende Fehler?
- Welche Kundenwünsche wiederholen sich?
- Welche Versionen verbessern oder verschlechtern die Ergebnisse?

**Verbindliche Grundregeln:**

- Datenschutzgerechte, möglichst **aggregierte** Auswertung.
- Auswertung **bei Bedarf** oder in **konfigurierbaren Intervallen** (konkrete Intervalle/KPI-Schwellen: **OFFEN**).
- **Keine** dauerhaft arbeitenden Optimierungsagenten.
- **Keine** automatische Änderung produktiver Instruktionen oder Installation neuer Skills.
- **Keine** automatische Verwendung von Kundeninhalten für Modelltraining.
- **Keine** automatische Übernahme vermeintlich erfolgreicher Konfigurationen.
- **Keine** gesicherten Schlussfolgerungen aus **unzureichenden** Daten.

**Vorgesehener Verbesserungsablauf:** (1) Kennzahlen erfassen → (2) Auffälligkeiten → (3) Verbesserungsvorschlag → (4) menschliche Bewertung → (5) Änderung über Cursor → (6) Validierung im [Test Studio](#p4b12--magicks-test-studio) → (7) Vergleich → (8) geprüfte Übernahme über Versions- und Freigabeprozess ([P4B.11](#p4b11--versionierung-der-ki-fähigkeiten)).

---

## P4B.14 · AI Center im Master Admin

**BESCHLOSSEN** · **Variante C** · Bezeichnung **„AI Center“** ([DEC-P4B-14-001](../decisions/REGISTER.md#dec-p4b-14-001))

**Sieben fachliche Seiten** (UI/Navigation/Implementierung **OFFEN**):

| Seite | Inhalt |
| --- | --- |
| **1 Übersicht** | Status, aktive Aufträge, Kosten, Warnungen, Kennzahlen |
| **2 KI-Teams & Agenten** | Rollen, Instruktionen, Skills, **Playbooks (produktiv, vollständiger Ablauf, aufklappbare Schritte)**, Modelle, Rechte, Versionen — **Read-only** ([P4B.5](#p4b5--agenteninstruktionen-und-konfiguration), [P7A.12.6](P7A-Evaluierung.md#p7a126--backend-playbooks-und-einsicht-im-master-admin)) |
| **3 Aufträge** | Laufend/abgeschlossen/fehlgeschlagen; **Playbook-Version und chronologische Schritte** (tatsächliche Skills/Modelle/Werkzeuge, ausgelassen/blockiert mit Grund); Fortschritt; Kosten; Korrekturen; Eskalation; **Ausfall/Wiederaufnahme** ([P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben), [P7A.13.5](P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme)) |
| **4 Test Studio** | Vollständig [P4B.12](#p4b12--magicks-test-studio) — **eine** zentrale Seite inkl. **Empfohlene Tests** und **Ergebnisse & Empfehlungen** ([P7A.14](P7A-Evaluierung.md#empfohlene-tests-übergreifender-rahmen), [P7B.27](P7B-Testlabor.md#p7b27--ergebnisse-und-empfehlungen)) |
| **5 Qualität & Optimierung** | Kennzahlen, Fehler, Trends, Vorschläge, Versionsvergleiche |
| **6 Kosten & Budgets** | Verbrauch, Grenzen, Ziel/Max, Verteilung, Testbudgets, Wirtschaftlichkeit |
| **7 Aktivitätsprotokoll** | Agentenaktionen, Fehler, Eskalation, Versionen, Admin-Eingriffe — [P0B.12](../foundation/GRUNDLAGEN.md#p0b12--nachvollziehbarkeit) wiederverwenden, **keine** zweite Audit-Infrastruktur |

Mobile Nutzung, i18n ([P0B.2](../foundation/GRUNDLAGEN.md#p0b2--i18n-und-lokalisierung)), Zugriff ([P0B.4](../foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz)), integrierte Hilfe ([HILFE](../admin/HILFE.md)). Metronic als **Kandidat**, nicht Beschaffungsfreigabe.

---

## P4B.15 · Kostensteuerung der KI-Teams

**BESCHLOSSEN** · **Variante C** ([DEC-P4B-15-001](../decisions/REGISTER.md#dec-p4b-15-001))

Dynamische Verteilung mit **geschützten Reserven**. [P2.3](P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge) und [P0B.13](../foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung) **unverändert**:

| Paket | Zielkosten Erstellung | Harte Obergrenze |
| --- | ---: | ---: |
| ONE | 5 € | 10 € |
| BUSINESS | 10 € | 20 € |
| PRO | 20 € | 35 € |

Testvorschläge 20/40/70 € und Bildbudgets 2/5/10 €: **UNBESTÄTIGT** — keine Ausgabenfreigabe.

**UNBESTÄTIGTES RECHENBEISPIEL (BUSINESS, 10 € Ziel):** Analyse/Art Direction 10 %, Text 10 %, Bild 15 %, Entwicklung 40 %, QA 15 %, Korrekturreserve 10 % — **keine** beschlossenen Produktionsprozentsätze.

**Sechs getrennte Kostenbereiche:** (1) Akquise/Vorschau · (2) Ersterstellung · (3) Laufende Änderungen · (4) Zusatzleistungen · (5) Interne QA/Benchmark · (6) Optimierungsanalysen — ohne Doppelzählung; Akquise erfolgloser Interessenten in Wirtschaftlichkeit einbeziehen.

**Verbindlich:** Flexible Teilbudgets; geschützte Qualitäts- und Korrekturreserven; Reserven nur für vorgesehenen Zweck; günstige Modelle für Routine; starke Modelle gezielt; vor jedem kostenpflichtigen Aufruf Prüfung und Reservierung; Parallelaufträge; harte Grenzen technisch; keine Agenten-Erhöhung; Protokollierung; keine Umgehung. **Zielkosten ≠** automatische Freigabe des Rests bis zur harten Obergrenze; Detail Ziel vs. Obergrenze bei Bedarf **P7B** ([OQ in OPEN-QUESTIONS](../OPEN-QUESTIONS.md)). Endgültige Verteilung/Wirtschaftlichkeit: **P7B** mit gesonderter Testfreigabe.

---

## Geplante Prüffälle (Konzept — nicht implementiert)

Alle **GEPLANT** — keine bestandenen Produkttests behaupten.

| ID | Kurzbeschreibung |
| --- | --- |
| PF-P4B-01 | Ungeprüfter externer Skill nicht automatisch produktiv |
| PF-P4B-02 | Externes Skill-Update löst keine Auto-Änderung der Produktivkonfiguration aus |
| PF-P4B-03 | Master Admin: Instruktionen lesen, nicht ändern |
| PF-P4B-04 | Angezeigte Instruktionsversion = eingesetzte Version |
| PF-P4B-05 | Keine Keys/Geheimnisse/vertrauliche Kundendaten in Instruktionsansicht |
| PF-P4B-06 | Instruktion erweitert keine technischen Berechtigungen/Mandantengrenzen |
| PF-P4B-07 | Externe Inhalte/Uploads umgehen Playbook-Kontrollen nicht |
| PF-P4B-08 | Drei Designrichtungen kreativ unterscheidbar |
| PF-P4B-09 | Erstellender Agent gibt Website nicht allein frei |
| PF-P4B-10 | Kritischer ungelöster Fehler blockiert Veröffentlichung |
| PF-P4B-11 | Identischer Fehler ohne Fortschritt → Stopp/Eskalation |
| PF-P4B-12 | Kleine Änderung ohne unnötige Voll-Neugenerierung |
| PF-P4B-13 | Projektgedächtnis nur zulässige Daten des richtigen Mandanten |
| PF-P4B-14 | Zurückgerollte Änderung nicht als aktueller Stand |
| PF-P4B-15 | Skill-Update ändert veröffentlichte Kundenwebsite nicht automatisch |
| PF-P4B-16 | Auftrag zuordenbar zu Konfigurationsversionen |
| PF-P4B-17 | Vollständiger Testlauf im Test Studio auswertbar |
| PF-P4B-18 | Testlauf: keine echten Verträge/Domains/Zahlungen |
| PF-P4B-19 | Echte Test-KI-Kosten dem Testbudget zugeordnet |
| PF-P4B-20 | Wiederholung mit anderer vorbereiteter Konfiguration |
| PF-P4B-21 | Blindbewertung verbirgt Konfigurationsidentität bis zur Bewertung |
| PF-P4B-22 | Gewinnerkonfiguration nicht automatisch produktiv |
| PF-P4B-23 | Verbesserungsvorschlag ändert Instruktionen nicht selbstständig |
| PF-P4B-24 | AI Center mobil nutzbar |
| PF-P4B-25 | Freie Mittel nach Regeln umverteilbar |
| PF-P4B-26 | Geschützte Qualitätsreserven nicht von anderen Bereichen verbrauchbar |
| PF-P4B-27 | Parallele Aufträge überschreiten harte Grenze nicht gemeinsam |
| PF-P4B-28 | Neue Auftragserstellung umgeht Budget-/Korrekturgrenze nicht |
| PF-P4B-29 | Akquise/Produktion/Änderung/Test getrennt auswertbar |
| PF-P4B-30 | KI-Not-Aus stoppt neue KI-Ausführungen; statische Kundenwebsites bleiben erreichbar ([P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance)) |

---

## Offene Detailentscheidungen (Auswahl)

Offen bleiben insbesondere die endgültige Skill- und Lizenzauswahl, Anbieter und Modelle im Rahmen der beschlossenen Anbindung, konkrete Prompts und deren geschützte Ablage, die technische Umsetzung von Projektgedächtnis und Versionierung, finale Korrekturgrenzen, Budgetverteilung, Bildbudgets sowie UI-Details von AI Center und Test Studio. Siehe [offene Fragen](../OPEN-QUESTIONS.md).

Für das Testlabor stehen die gleich gewichtete Bewertung und die Skala in [P7B.2](P7B-Testlabor.md#p7b2--gleiche-gewichtung) und [P7B.3](P7B-Testlabor.md#p7b3--einheitliche-bewertungsskala) fest. Die Aufbewahrungsstandards aus [P7B.8](P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf) sind vereinbart. OQ-22 bleibt für personenbezogene Daten und Löschdetails in P12 offen.