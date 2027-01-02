# AGENTS.md · Arbeitsanleitung für Cursor Agents

**Repository:** `FATIHS-MGCKS/MAGICKS-alpha`
**Modus:** Nur Planung und Dokumentation (Stand P0B–P7.20, **P7A fachlich abgeschlossen**, **P7B.1–P7B.27** und **P8.1–P8.124** fachlich abgeschlossen, **P8B.1–P8B.80** fachlich abgeschlossen (Konzept), Entscheidungs-Snapshot 2027-01-02)
**PR-Stand:** **zur Owner-Prüfung** (Doku-Operation `MAGICKS_P8B_80_CHECKPOINT` · Vorgänger PR **#28** / `MAGICKS_P8B_75_CHECKPOINT`)

**Leitsatz:** **KI nur bei tatsächlichem Mehrwert** ([P6.20](docs/concept/P6-KI-Rollen.md#p620--ki-nur-bei-tatsächlichem-mehrwert), [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung)).

**Modell- und Kostenleitlinien (verbindlich):** die **15 P7-Leitprinzipien** in [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#15-leitprinzipien-modelle-und-kosten-p7) und [P7.20](docs/concept/P7-Modelle-und-Kosten.md#p720--verbindliche-leitprinzipien) — bei Modellwahl, Budget, Gateway, Anbietern und Kostenkontrolle **zwingend** beachten.

## Maßgebliche Arbeitsgrundlage (self-contained)

Dieses Repository ist **ohne Chatverlauf, externe Anhänge oder lokale Owner-Dateien** lesbar. Verbindliche interne Quellen:

1. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — Kursänderungen und stabile IDs
2. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — P0B-Querschnitt inkl. **35 ARCH-***-Prinzipien, Leitprinzipien, **15 P7-Leitprinzipien** und [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci) Risikoablauf
3. [docs/concept/P4B-Skills.md](docs/concept/P4B-Skills.md) — **Primäre Fachquelle** produktive KI (P4B.1–P4B.15)
4. [docs/concept/P5-Aenderungen.md](docs/concept/P5-Aenderungen.md) — **Primäre Fachquelle** Änderungen & Vertrag (P5.1–P5.20)
5. [docs/concept/P6-KI-Rollen.md](docs/concept/P6-KI-Rollen.md) — **Primäre Fachquelle** KI-Rollen & Governance (P6.1–P6.20, P6.19.1)
6. [docs/concept/P7-Modelle-und-Kosten.md](docs/concept/P7-Modelle-und-Kosten.md) — **Primäre Fachquelle** Modelle, Kosten, Budget, Anbieterkandidaten (P7.1–P7.20)
7. [docs/concept/P7A-Evaluierung.md](docs/concept/P7A-Evaluierung.md) — **Primäre Fachquelle** P7A-Vorprüfung, **P7A.9.1–9.22**, **P7A.10**–**P7A.14** beschlossen (inkl. Audit 01–04)
8. [docs/concept/P7B-Testlabor.md](docs/concept/P7B-Testlabor.md) — **Primäre Fachquelle** P7B-Planung **P7B.1–P7B.27**; **Ausführung** kostenpflichtiger Tests **ausstehend**
9. [docs/concept/P8-Hosting-und-Domains.md](docs/concept/P8-Hosting-und-Domains.md) — **Primäre Fachquelle** Hosting, Domains, Veröffentlichung, Betrieb, Kontaktformulare, Medien, Zugänge und private Chats **P8.1–P8.124** · Beschaffung/Deploy **ausstehend**
10. [docs/concept/P8B-MAGICKS-Mail.md](docs/concept/P8B-MAGICKS-Mail.md) — **Primäre Fachquelle** für MAGICKS Mail, **P8B.1–P8B.80** · Konzept abgeschlossen, Betrieb offen
11. Konsolidierte Fachkapitel unter [docs/concept/](docs/concept/)
12. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
13. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)

Historische Planungsphasen dürfen in REGISTER oder Fußnoten **zur Herkunft** genannt werden — sie sind **nicht** als separate Pflichtlektüre außerhalb dieses Repos vorausgesetzt.

## Lesereihenfolge

1. Diese Datei (`AGENTS.md`)
2. [docs/MASTERPLAN.md](docs/MASTERPLAN.md)
3. [docs/foundation/GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) — bei Architektur-, i18n-, Budget- und Agentenregeln; **15 P7-Leitprinzipien**
4. [docs/concept/P4B-Skills.md](docs/concept/P4B-Skills.md) — bei KI-Teams, Skills, Test Studio, AI Center
5. [docs/concept/P5-Aenderungen.md](docs/concept/P5-Aenderungen.md) — bei Änderungen, Kontingenten, Pause, Kündigung
6. [docs/concept/P6-KI-Rollen.md](docs/concept/P6-KI-Rollen.md) — bei MIA, Rollen, QA, Not-Aus, Skills, Leitsatz
7. [docs/concept/P7-Modelle-und-Kosten.md](docs/concept/P7-Modelle-und-Kosten.md) — bei Gateway, Modellklassen, Budgetverteilung, Frühwarnung, Anbieterkandidaten
8. [docs/decisions/REGISTER.md](docs/decisions/REGISTER.md) — bei Konflikten zuerst
9. Relevante Kapitel unter `docs/concept/`
10. [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md)
11. Bei Admin-/Prozessfragen: [docs/admin/HILFE.md](docs/admin/HILFE.md)

**Nächster Gesprächspunkt:** Owner-Prüfung des fachlichen Abschlusses [P8B.1–P8B.80](docs/concept/P8B-MAGICKS-Mail.md). P8 wurde mit PR #23 fachlich abgeschlossen. Die Kundenrollen aus P0B.6 sind durch [P8.101](docs/concept/P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) ersetzt. Bei jeder Funktion prüfen, welche Arbeit MAGICKS den Kunden abnehmen kann. Für die Trennung von privaten Gesprächen und gemeinsamen Aufgaben gelten [P8.107](docs/concept/P8-Hosting-und-Domains.md#p8107--persönlicher-mia-chat-und-gemeinsame-aufträge) bis [P8.112](docs/concept/P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern). Die vier Fragen aus [P8.123](docs/concept/P8-Hosting-und-Domains.md#p8123--einfache-eskalation-bei-unzustellbaren-kontaktanfragen) für alle Phasen anwenden. **P7A** fachlich **abgeschlossen** (2026-12-29). Kein automatischer Start weiterer Planung, P7B-Ausführung, Beschaffung oder Implementierung. MAGICKS Insights und der interne [KI-Betriebsassistent](docs/MASTERPLAN.md#persönlicher-ki-betriebsassistent--künftiger-planungsworkstream) bleiben eigene Planungsaufgaben. [Authentifizierung und Kontosicherheit](docs/MASTERPLAN.md#authentifizierung-und-kontosicherheit) ist ein eigener Workstream. Die Verkaufs- und Produktionsfreigabe für MAGICKS Mail steht aus. [P8B.13](docs/concept/P8B-MAGICKS-Mail.md#p8b13--marktstart-ohne-mailumzug) schließt den Mailumzug zum Start aus. [P8B.14](docs/concept/P8B-MAGICKS-Mail.md#p8b14--zugriff-über-smartphone-und-computer) stellt Webmail zurück. Bei Mail gilt [P8B.22](docs/concept/P8B-MAGICKS-Mail.md#p8b22--kein-eigener-mitarbeiterwechsel-für-postfächer) ohne eigene Mitarbeiterübergabe. Den Notfallkontakt nach [P8B.27](docs/concept/P8B-MAGICKS-Mail.md#p8b27--unabhängige-notfallkontaktadresse) ausschließlich für Meldungen verwenden. Für Betriebs- und Kostenangaben gilt [P8B.30](docs/concept/P8B-MAGICKS-Mail.md#p8b30--e-mail-gateway-im-master-admin). Den Einrichtungslink aus [P8B.15](docs/concept/P8B-MAGICKS-Mail.md#p8b15--geschützte-übergabe-eines-neuen-postfachs) von einer Website-Einladung unterscheiden.

Bei Mail die Verwaltung des Vertrags nach [P8B.31](docs/concept/P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag), die Berechtigung am Postfach nach [P8B.35](docs/concept/P8B-MAGICKS-Mail.md#p8b35--geschützter-export-des-eigenen-postfachs) und die Zuständigkeit für den gemeinsamen Kontakt nach [P8B.42](docs/concept/P8B-MAGICKS-Mail.md#p8b42--zuständigkeit-für-den-gemeinsamen-notfallkontakt) getrennt prüfen. Laufende Rettungsvorgänge nach [P8B.36](docs/concept/P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) schützen. Für [P8B.43](docs/concept/P8B-MAGICKS-Mail.md#p8b43--einrichtung-der-maildomain-und-dns-prüfung) bis [P8B.45](docs/concept/P8B-MAGICKS-Mail.md#p8b45--mia-hilft-bei-e-mail-problemen) öffentliche DNS-Einträge, den Zustand des Dienstes und lokale Programmeinstellungen getrennt beurteilen. Keine Fernwartung.

Bei Mailhilfe [P8B.46](docs/concept/P8B-MAGICKS-Mail.md#p8b46--offene-mailprobleme-an-den-support-übergeben) bis [P8B.49](docs/concept/P8B-MAGICKS-Mail.md#p8b49--mail-support-ohne-kostenpflichtigen-portalplatz) beachten. Speicheranfrage und Kostenfreigabe nach [P8B.50](docs/concept/P8B-MAGICKS-Mail.md#p8b50--speichererweiterung-als-mitarbeiter-anfragen) trennen. Bei Adressänderungen auch Formularziele und Weiterleitungen prüfen. Die Stufen aus [P8B.60](docs/concept/P8B-MAGICKS-Mail.md#p8b60--unterstützte-funktionen-im-e-mail-gateway) beschreiben die Unterstützung einer Funktion. Bindende Anforderungen und die Rechte am jeweiligen Postfach gelten unabhängig davon.

Änderungen an Anbieterfunktionen und Einkaufspreisen nach [P8B.61](docs/concept/P8B-MAGICKS-Mail.md#p8b61--änderungen-am-funktionsumfang-des-mailanbieters) und [P8B.62](docs/concept/P8B-MAGICKS-Mail.md#p8b62--einkaufspreise-und-mindestmargen-für-magicks-mail) prüfen. Die Regeln aus [P8B.63](docs/concept/P8B-MAGICKS-Mail.md#p8b63--ankündigung-von-preiserhöhungen-für-bestandskunden) bis [P8B.69](docs/concept/P8B-MAGICKS-Mail.md#p8b69--vertragsänderungen-während-der-ankündigungsfrist) gelten produktübergreifend in [P2.11](docs/concept/P2-Pricebook.md#p211--master-admin-und-pricebook). Owner-Freigabe, nachgewiesene Benachrichtigung, erforderliche Zustimmung und wirksame Vertragsversion getrennt prüfen. Für Postfachpreise und Sammelvorgänge nach [P8B.70](docs/concept/P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) bis [P8B.75](docs/concept/P8B-MAGICKS-Mail.md#p8b75--gemeinsamer-ablauf-für-sammelvorgänge) die Einzelpositionen abgleichen. Rechenbeispiele ändern keine Startpreise.

Den Abschluss aus [P8B.80](docs/concept/P8B-MAGICKS-Mail.md#p8b80--fachlicher-abschluss-und-übergabe-der-offenen-nachweise) ausschließlich als Konzept behandeln. Pflichtumfang und optionale Funktionen nach [P8B.76](docs/concept/P8B-MAGICKS-Mail.md#p8b76--verbindlicher-anforderungskatalog-für-den-postfachanbieter) prüfen. [P8B.77](docs/concept/P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) ist der interne Notfallplan für bestehende Kunden. Systemmails, Kontaktformulare und Kundenpostfächer nach [P8B.78](docs/concept/P8B-MAGICKS-Mail.md#p8b78--absender-und-zustellung-für-systemmails-und-kontaktformulare) trennen. Die zwölf Pflichtbereiche aus [P8B.79](docs/concept/P8B-MAGICKS-Mail.md#p8b79--voraussetzungen-für-die-betriebsfreigabe-von-magicks-mail) sind offen. Keine Freigabe durch den Grok-Bot, keinen automatischen Start von P9 und keine Änderungen an DNS oder Infrastruktur aus einem Dokumentationsauftrag ableiten.

**Vier Auditkorrekturen (27.12.2026) — bei Doku-Änderungen alle Fundstellen angleichen:**

| Audit | Thema | Maßgebliche Kapitel |
| --- | --- | --- |
| **01** | Backend-Auftragsstand, AI Gateway, keine LangGraph-Gegenprobe | [P7A.9.1](docs/concept/P7A-Evaluierung.md#p7a91--auftragssteuerung-audit-01), P5/P6/P7.18 |
| **02** | Ungeklärter KI-Ausgang: Sperre; deaktivierte interne Ersatzausnahme | [P6.12](docs/concept/P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme), [P7.18](docs/concept/P7-Modelle-und-Kosten.md#p718--ausfallsicherheit), [HILFE](docs/admin/HILFE.md) |
| **03** | Git = Zulässigkeit; Master Admin = Auswahl freigegebener Modelle | [P7.3](docs/concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung), P4B.5, P6.14, P6.19.1 |
| **04** | Sprachnachricht+Transkript ja; Live/gesprochene Antwort später | [P3.3](docs/concept/P3-Kundenreise.md#p33--mia-als-ki-beraterin), P6.2, P6.4 |

## Projektgrenzen

| Erlaubt | Verboten (ohne gesonderte Owner-Freigabe) |
| --- | --- |
| Markdown-Dokumentation in diesem Repo | Produktcode, Pakete, CI-Workflows, Infrastruktur |
| Korrekturen und Konsolidierung der Konzeptdoku | Autonomes Merge auf `main` |
| Neue **OFFEN**-Einträge bei erkannten Lücken | Neue **BESCHLOSSEN**-Produktentscheidungen |
| Verweise auf externe Prüfkandidaten (Skills) | Einbindung/Installation/Ausführung externer Skills ohne Lizenzprüfung ([P4B.3](docs/concept/P4B-Skills.md#p4b3--externe-skills)) |
| Dokumentation von Prüffällen für spätere Tests | Behauptete Implementierung, Deploy, Benchmark-**Ausführung**, bezahlte Tests |

**Nicht anfassen:** `FATIHS-MGCKS/magicks` (laufender Agenturauftritt), SYNQDRIVE, KVM 4, Fremdkundenprojekte.

## Quellenpriorität bei Konflikten

1. Einträge in [REGISTER.md](docs/decisions/REGISTER.md) und explizite **ERSETZT**-Markierungen
2. [GRUNDLAGEN.md](docs/foundation/GRUNDLAGEN.md) für ARCH- und P0B-Querschnittsregeln
3. Konsolidierte Kapitel `docs/concept/` (P4B maßgeblich für produktive KI; P7 für Modell-/Kostenregeln)
4. [OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md), wenn zwei gleichwertige Regeln ohne REGISTER-Eintrag kollidieren

Wenn zwei Regeln widersprüchlich sind und keine REGISTER-Zuordnung existiert: **beide Fundstellen** in OPEN-QUESTIONS mit konkreter Frage dokumentieren; **nicht** selbst entscheiden.

## Statussprache

- Unterscheide **BESCHLOSSEN**, **PLANWERT** / **Startwert**, **Vorschlag**, **UNBESTÄTIGTE VORSCHLÄGE**, **OFFEN**, **SPÄTER**, **ERSETZT**.
- Tabellen mit Preisen, Budgets und Kontingenten sind **PLANWERTE**, sofern nicht explizit als BESCHLOSSEN markiert.
- Anbieterlisten sind **Kandidaten**, keine Beschaffungsfreigabe.

## Zahlungs- und Mietterminologie (verbindlich in Doku)

- **Prüfung des hinterlegten Zahlungsmittels** ≠ Belastung der Website-Miete ([DEC-GEM-003](docs/decisions/REGISTER.md#dec-gem-003)).
- **Website-Miete / erste Mietperiode** beginnt erst mit **erfolgreicher Veröffentlichung** auf der vereinbarten **Kundendomain** ([DEC-GEM-002](docs/decisions/REGISTER.md#dec-gem-002)).
- Vorschau-Subdomains: **keine** Miete.

## P4B-Grundregeln für Agenten

- **Kreative Freiheit innerhalb klar definierter Grenzen** ([P4B](docs/concept/P4B-Skills.md#leitprinzipien-ki-teams), [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#leitprinzipien-ki-und-produktentwicklung)).
- **Keine** eigenständige Modifikation produktiver Skills, Playbooks oder Agenteninstruktionen — nur über Git/PR ([DEC-P4B-5-001](docs/decisions/REGISTER.md#dec-p4b-5-001)).
- **Keine** Umgehung von Sicherheits-, Mandanten-, Budget- und Missbrauchsregeln ([P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P4.7.1](docs/concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).
- **Keine** ungeprüften externen Skills installieren, ausführen oder Inhalte ins Repo kopieren ([P4B.3](docs/concept/P4B-Skills.md#p4b3--externe-skills)).
- **Keine** automatischen Updates externer Skill-Quellen ([P4B.11](docs/concept/P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten)).
- **Keine** kostenpflichtigen Tests oder API-Aufrufe ohne gesonderte Owner-Freigabe ([P4B.12](docs/concept/P4B-Skills.md#p4b12--magicks-test-studio), P7B).

## P7-Grundregeln für Agenten (Planungsstand)

- **Keine** produktive Modell- oder Anbieterfestlegung — Kandidatenlisten sind **nicht** Beschaffungsfreigaben ([P7.14](docs/concept/P7-Modelle-und-Kosten.md#p714--kandidatenkatalog)).
- **Keine** API-Schlüssel in Code, Doku, Logs oder Agentenkontext ([P7.17](docs/concept/P7-Modelle-und-Kosten.md#p717--api-schlüssel)).
- **Budget ist kein Verbrauchsziel**; keine automatische Budgeterhöhung ([P7.7](docs/concept/P7-Modelle-und-Kosten.md#p77--budgetverteilung), [P7.8](docs/concept/P7-Modelle-und-Kosten.md#p78--frühwarnung)).
- **P7A** vollständig **vor** **P7B**; weder Evaluierung noch kostenpflichtige Tests aus Doku starten.
- Die **15 P7-Leitprinzipien** gelten neben P6.20 und den **35 ARCH-Prinzipien**.

## Risikobasierter Ablauf (P0B.15)

Vor jeder inhaltlichen Änderung: Umfang und Risikoklasse (**LOW** / **MEDIUM** / **HIGH**) einschätzen.

| Risiko | Maßnahme |
| --- | --- |
| **LOW** | Eigenprüfung + relevante CI |
| **MEDIUM** | Gezielte Gegenprüfung |
| **HIGH** | **Verpflichtende** unabhängige Gegenprüfung + erweiterte Tests |

Details: [P0B.15](docs/foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci).

## Änderungen an Entscheidungen

Änderungen am Status **BESCHLOSSEN** nur nach **ausdrücklichem Owner-Beschluss**. Agenten dürfen:

- Tippfehler, Links und Verweise korrigieren
- Konsolidierung und ERSETZT-Kennzeichnung ergänzen
- OFFEN-Fragen präzisieren

Agenten dürfen **nicht**:

- Tarife, Freigabeabläufe oder QA-Schwellen eigenständig verschärfen oder lockern
- Implementierung, Kauf, Migration, Deployment, Skill-Installation oder bezahlte Tests aus diesem Repo ableiten
- Secrets, interne Tokens oder Kundenbeispiele übernehmen

## Freigabegrenzen (Planungsstand)

```
DOCUMENTATION_ONLY=YES
IMPLEMENTATION=FORBIDDEN
SKILL_INSTALLATION=FORBIDDEN
EXTERNAL_API_EXECUTION=FORBIDDEN
PAID_TESTS=FORBIDDEN
INFRASTRUCTURE_CHANGES=FORBIDDEN
AUTONOMOUS_MERGE=FORBIDDEN
DEPLOY=FORBIDDEN
NEXT_PHASE_START=FORBIDDEN   # z. B. P7A/P7B, Implementierung, Benchmark-Läufe
STOP=AWAIT_OWNER_REVIEW        # nach Doku-PR
```

Ein Dokumentations-PR enthält **nur** vereinbarte Markdown-Änderungen.

## Nachweis bei Doku-PRs

- `git diff --check` (kein trailing whitespace)
- Relative Links und Überschriftenanker prüfen
- REGISTER bei jeder Kursänderung mitpflegen
- Abdeckung dokumentierter Konzeptphasen wahren: P0B.1–16, P1.1–10, P2.1–12, P3.1–13 (inkl. ERSETZT), P4.1–13, P4B.1–15, P5.1–20, P6.1–20 inkl. P6.19.1, **P7.1–20**, **P7A** ([P7A-Evaluierung.md](docs/concept/P7A-Evaluierung.md), **P7A.9.1–9.22** beschlossen)
- **35** ARCH-IDs in [GRUNDLAGEN](docs/foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien); **9** Plattformsprachen P0B.2; **15** Skill-Fachgebiete P4B.2; **15** P7-Leitprinzipien
- Abdeckung P7B.1–27 und P8.1–124 wahren. Für P8B.1–80 je einen Beschluss, einen Registereintrag und einen geplanten Prüffall sowie Preisbeispiele und offene Anbieternachweise abgleichen.
- Trennung prüfen: **P0B.8** ≠ P8B Mail; **P0B.12** ≠ P12B Recht; **P0B.4** Zugriff ≠ P4B Skills
- Commit nur Dokumentationsdateien; Titelschema: `docs: …`

Bei P4B-Doku-PRs zusätzlich die betroffenen Abschnitte und Register-Einträge gegen den Owner-Auftrag spiegeln — **ohne** die allgemeine Liste oben durch eine ausschließlich P4B-spezifische Checkliste zu ersetzen.

## Cursor-Arbeitsweise (Zielbild)

- **Cursor Cloud Agents:** einzelne, abgegrenzte Aufträge (Doku; später ggf. umsetzungsbezogen nach Freigabe)
- **Cursor Projects:** koordinierte Ausführung erst nach gesonderter Freigabe (z. B. P16)

Produktive KI-Team-Regeln: [P0B.7](docs/foundation/GRUNDLAGEN.md#p0b7--ki-governance) und [P4B](docs/concept/P4B-Skills.md) — **nicht** aus SYNQDRIVE übernehmen.