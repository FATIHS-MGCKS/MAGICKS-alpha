# P7A · Evaluierung externer Kandidaten und Skills (Vorprüfung)

**Status:** **zur Owner-Prüfung** · **P7A.9.1** und **P7A.9.2** fachlich **beschlossen** (Konzept) · **P7A.9.3–P7A.9.22** offen · P7A.10–P7A.14 und **P7B** ungestartet  
**Entscheidungs-Snapshot:** 2026-12-27 (Doku-Operation `MAGICKS_P7A_9_2_CHECKPOINT`)  
**Primäre Quelle** für P7A-Fortschritt; Einplanung weiterhin [P6.18](P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen) · Register: [DEC-P7A-9-001](../decisions/REGISTER.md#dec-p7a-9-001), [DEC-P7A-9-1-001](../decisions/REGISTER.md#dec-p7a-9-1-001), [DEC-P7A-9-2-001](../decisions/REGISTER.md#dec-p7a-9-2-001)

**Nächster Gesprächspunkt (nicht automatisch starten):** **P7A.9.3** — Entwicklung in Cursor und ECC.

Die vier **Auditnummern 01–04** dienen **nur der Herkunft** — es sind **keine** zusätzlichen Planungspunkte oder Dateien. Fachliche Quellen für die Korrekturen 02–04 bleiben die jeweiligen Kapitel.

## Zuordnung der Auditkorrekturen

| Audit (Herkunft) | P7A-Bezug | Maßgebliche Fachkapitel |
| --- | --- | --- |
| **01** | **P7A.9.1** Auftragssteuerung | [P5](P5-Aenderungen.md), [P6.11–P6.16](P6-KI-Rollen.md), [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit) |
| **02** | Ungeklärter interner KI-Ausgang | [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme), [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit) |
| **03** | Modellverwaltung | [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe), [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P6.14](P6-KI-Rollen.md#p614--berechtigungsmatrix), [P6.19.1](P6-KI-Rollen.md#p6191--administrative-grenzen), [P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung) |
| **04** | MIA-Kanäle | [P3.2](P3-Kundenreise.md#p32--drei-einstiegswege), [P3.3](P3-Kundenreise.md#p33--mia-als-ki-beraterin), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [P6.4](P6-KI-Rollen.md#p64--visuelle-identität) |

---

## P7A.1 und P7A.1.1 · Inventar

**20** ursprüngliche plus **33** ergänzte Kandidaten; stabile Nummern **01–53** und dokumentierte Versionsstände (siehe [Inventar](#inventar-der-vorprüfung)). **Z** ist ein späterer Zusatzfund für Bildproduktion — **keine** Erweiterung der 53er-Lizenzstatistik um Z.

## P7A.2 · Lizenzen und kommerzielle Vorprüfung

Dokumentierte Vorprüfung je konkretem Einsatz und Version vom **26.12.2026:** **40** grün, **9** gelb, **1** orange, **3** grau, **0** vollständig rot. **Kein** pauschales Nutzungsrecht. Komponenten, Assets, kommerzieller Einsatz, Übertragung an Kunden, Hinweise, Betrieb und Zusatzkosten vor Übernahme klären. [P0B.10](../foundation/GRUNDLAGEN.md#p0b10--lizenzen-und-rechte) und der Verzicht auf überdimensionierte Lizenzverwaltung bleiben gültig. **Z** separat prüfen.

## P7A.3 · Agentenarchitektur

Schlanke Architektur: **MIA**, **Art Director**, **Website Developer**, **unabhängige QA**; **Content** als Fähigkeit; fünfte Rolle bleibt **P7B**-Vergleichsfrage. Backend kontrolliert Auftrag, Übergaben und Rechte — **kein** dauernd laufender zusätzlicher KI-Koordinator.

**ERSETZT (Stand 27.12.2026):** Die frühere Idee eines **LangGraph-Gegenversuchs** für die Auftragssteuerung entfällt für den Start zugunsten von [P7A.9.1](#p7a91--auftragssteuerung-audit-01). **DeerFlow**, **AutoGPT**, **CrewAI** und **LangGraph** werden zur **Auftragssteuerung** des ersten Produkts **nicht** eingebaut (siehe P7A.9.1).

## P7A.4 · Automatisierung

Versionierte Playbooks im MAGICKS-Backend. Gleicher bestätigter Auftrag über alle Kanäle. Termine und externe Meldungen stoßen eine aktuelle Prüfung an. Fachlicher Auftrag, beabsichtigte Wirkung und technischer Versuch sind unterscheidbar. Bestätigte Wirkungen bewahren. Ein bestätigter Kundenauftrag darf unabhängig von Eingangskanal, technischen Wiederholungen und Systemneustarts nur **einmal** wirtschaftlich wirksam werden — je vereinbarter Leistung. Reale interne Kosten je Versuch vollständig erfassen. **AutoGPT** bleibt fachliche Referenz.

## P7A.5 · ECC

ECC als Quelle für gezielte **Entwicklungs**abläufe und Prüffragen. Cursor-Entwicklung von produktiven Kundenrollen trennen. Jede weitere KI-Prüfung braucht eine konkrete offene Frage. Nachweise wiederverwenden, wenn Auftrag, Fassung, Prüfgegenstand, Umfeld und Voraussetzungen weiter passen. Vorgeschriebene unabhängige Prüfungen bleiben erhalten. Die konkrete Auswahl für Cursor bleibt **[P7A.9.3](#offene-fragen-p7a93–p7a922)** vorbehalten.

## P7A.6 · Recherche

Art Director verantwortet fachliche Recherche; MIA stellt gezielte Rückfragen; Backend kontrolliert Rechte, Quellen, Kosten und Wiederverwendung; QA prüft unabhängig. Firmenzuordnung vor kostenloser Bildgeneration gemäß [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39); Gründer-Ausnahme erhalten. **GPT Researcher** nur als Kandidat bei komplexen Mehrquellenfragen. Ein Link allein belegt keine Aussage. **Ein** gemeinsamer Research Brief für drei Designrichtungen — **keine** pauschale Vollrecherche pro Entwurf.

## P7A.7 · Wissen

Jede Aussage braucht die passende Quelle. Kundenwunsch, erforderliche Freigabe und geprüfter Live-Stand bleiben unterscheidbar. Obsidian/Markdown-Ideen begründen **keine** zweite führende Datenquelle. Technische Speicherung **OFFEN**.

## P7A.8 · Design-Skills und Bildproduktion

Vor der Auswahl zählt die Eigenständigkeit der **drei** Ideen; nach der Auswahl die Treue zur gewählten Idee ([P6.6](P6-KI-Rollen.md#p66--art-director-und-creative-brief)). Taste und weitere Hilfen sind **Kandidaten** — keine feste Stilvorgabe durch das Werkzeug.

### Grundsatz 2 (bestätigt)

> **MAGICKS definiert Ziele, Berechtigungen, Leistungsumfang und wirtschaftliche Grenzen. Innerhalb dieses Rahmens dürfen KI-Agenten eigenständig alle erforderlichen kreativen und technischen Arbeitsschritte durchführen, einschließlich der Generierung und Bearbeitung notwendiger Bilder. Eine eigenmächtige Erweiterung des Auftrags oder Budgets ist ausgeschlossen.**

**Beispiel (Holzstruktur):** Motiv nur im Vorschaubild — die **eigenständig nutzbare** Produktionsdatei darf in der regulären Website-Erstellung entstehen, **ohne** neue MIA-Einzelbestätigung und **ohne** neue Vorschau-Serie. Fehlende Texturen, Unterseiten-Illustrationen oder nötige Bearbeitung können zur **normalen Produktion** gehören.

| Stelle | Präzisierung |
| --- | --- |
| Image-to-Code | Gewählte Seitenvorschau übernehmen; pauschaler Neustart der Entwurfsserie entfällt; fehlende Einzelmotive dürfen erstellt werden |
| Umsetzung | Bedarf beim Programmieren aus gewähltem Entwurf ableiten; befugte Bildfunktion über AI Gateway |
| Methodenvergleich | Für reinen Vergleich gleiche Ausgangsbilder; Praxisfall prüft gezieltes Ergänzen eines Produktionsmotivs |

Rollenmatrix gilt: Developer darf Motive anfordern; befugte Bildfunktion nutzt [P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway). Material des Kunden bevorzugen, dann zulässige kostenfreie Bestände, dann budgetierte KI-Bilder.

---

## P7A.9 · Rahmen (Variante C, schlank)

Ein vorhandener MAGICKS-Schritt verantwortet das Ergebnis. Passende Werkzeuge ergänzen ihn mit klarer Aufgabe. Das System behält die Kontrolle über Kosten und kann bei Bedarf zusätzliche Arbeit ausführen.

**Zwei Grundsätze:**

> **1 · Für jede kostenwirksame Aktion gibt es eine verantwortliche Stelle. Technische Hilfsmittel dürfen deren Grenzen nicht umgehen.**

> **2 · Vorhandene Ergebnisse werden wiederverwendet, solange sie zum Auftrag und seinem aktuellen Stand passen. Eine weitere Bearbeitung braucht einen konkreten Zweck. Vorgeschriebene unabhängige Prüfungen bleiben erhalten.**

Vorgeprüfte Überschneidungen (z. B. DeerFlow/LangGraph, Supabase Queues/PGMQ, Playwright/Pixelmatch, Pa11y/axe-core) als **Hinweise** festhalten — **keine** zusätzlichen Entscheidungen daraus ableiten.

### P7A.9.1 · Auftragssteuerung (Audit 01)

**BESCHLOSSEN** · [DEC-P7A-9-1-001](../decisions/REGISTER.md#dec-p7a-9-1-001)

MAGICKS führt den verbindlichen Auftragsstand im **eigenen Backend** (Versionen, Rechte, Sperren, Budget, erlaubte Folgeschritte, Ergebnisübernahme, Freigaben). KI-Rollen liefern Ergebnisse, dürfen innerhalb ihrer Befugnisse Arbeit anfordern und einen nächsten Schritt **empfehlen**. Ein fertiger technischer Baustein übernimmt **Zustellung**, Wartezeiten und Termine — **ohne** Erlaubnis für erneute externe Ausführung allein durch Zustellung.

- **AI Gateway** = einziger Versandweg produktiver KI-Aufrufe; andere Außenwirkungen über zuständige Fachfunktionen.
- **Keine** gestapelten automatischen Wiederholungen in nachgelagerten Bibliotheken/Vermittlern.
- Vor jedem Versand speichert das Backend die beabsichtigte Aktion. **Unklare Ausgänge** gesperrt bis Klärung.
- Nach **Rücksicherung**: betroffene ausgehende Aktionen erst nach **Abgleich** wieder freigegeben.
- **DeerFlow, AutoGPT, CrewAI, LangGraph** — **nicht** zur Auftragssteuerung des ersten Produkts (kein paralleler Vergleichsaufbau).
- Konkrete Programmiersprache, Datenbank oder Anbieter hiermit **nicht** gewählt → Zustellweg: [P7A.9.2](#p7a92--warteschlange-und-wiederanlauf).

### Audit 02 · Kontrollierte interne KI-Ersatzversuche

**BESCHLOSSEN** (Konzept) · produktive **Ausnahme deaktiviert** bis Prüfung/Aktivierung · Präzisierung in [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme) und [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit)

Wirtschaftlicher Grundsatz: begrenzte interne Mehrkosten nur, wenn dadurch nachweislich höhere Betriebs- oder Personalkosten vermieden werden — Kosten nachvollziehbar, Budgetgrenzen verbindlich.

**Geltung:** interner, **austauschbarer** KI-Schritt (Bild, Text, interne Recherche, KI-QA, Code **ohne** weitere Außenwirkung). **Ausgeschlossen:** Domain, E-Mail, Zahlung, Rechnung, Veröffentlichung und vergleichbare externe Aktionen.

**Ablauf (Kurz):** Anbieterstatus prüfen und warten → bei unklarem Ausgang **offen lassen**, Reservierung behalten → vor Ersatz erneut Auftrag/Rechte/Budget prüfen → nur **AI Gateway** löst Ersatz aus (eigener Nachweis, **keine** Bibliotheks-Auto-Retries) → höchstens **ein** nutzbares Ergebnis, **kein** Kundenaufpreis/Kontingentverlust → bei Störungshäufung oder deaktivierter Ausnahme **Sperre**.

| Einstellung (Master Admin) | Status |
| --- | --- |
| Höchstkosten je Ersatzversuch | **0,25 €** — **PLANWERT P7B** |
| Ersatzversuche je Schritt | **1** — **PLANWERT P7B** |
| Wartezeit / Gesamtbudget Ersatz | **P7B** |
| Abschaltung | im Master Admin möglich |

### Audit 03 · Modellverwaltung

**BESCHLOSSEN** · siehe [P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung), [DEC-P7-3-001](../decisions/REGISTER.md#dec-p7-3-001)

> **Zulässigkeit** im versionierten Quellcode; **betriebliche Auswahl** freigegebener Modelle im Master Admin. Administrative Änderung darf Sicherheits-, Qualitäts- und Budgetgrenzen **nicht** umgehen.

Neue Anbieter/Modelle für neue Aufgaben: nur Git/Cursor. Prompts, Skills, Playbooks, Sicherheitsregeln: nur Git (Master Admin **lesbar**). Haupt- und Ersatzmodelle je Aufgabe: Master Admin **nur aus freigegebenen Optionen**; deaktivieren/reaktivieren/zurücksetzen innerhalb gültiger Freigaben. Kostenvergleich bei Wechsel im Admin mit Kennzeichnung fehlender Messwerte. Endgültige Modellwahl nach **P7B**.

### Audit 04 · MIA-Sprachfunktionen

**BESCHLOSSEN** · [P3.3](P3-Kundenreise.md#p33--mia-als-ki-beraterin), [P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin), [DEC-P6-4-001](../decisions/REGISTER.md#dec-p6-4-001) (Kanäle)

| Funktion | Stand |
| --- | --- |
| MIA-Textchat | Marktstart |
| Formular mit Antwort per E-Mail | Marktstart |
| Sprachnachricht des Kunden **mit Transkription** | Marktstart |
| Schriftliche Antwort von MIA | Marktstart |
| Gesprochene Antworten von MIA | **SPÄTER** |
| Live-Sprachgespräch mit MIA | **SPÄTER** |

Ablauf: Aufnahme → Transkript → Kunde korrigiert → **abgesendeter Text** wie getippte Nachricht (gleiche Auftrags-/Kosten-/Freigaberegeln). Audio grundsätzlich nach erfolgreicher Verarbeitung löschen (Details **P12**). Transkriptionsmodell gemäß Audit 03. Langform „MAGICKS Intelligent Assistant“ bleibt **Vorschlag** ([P6.3](P6-KI-Rollen.md#p63--persönlichkeit)).

### P7A.9.22 · Isolierte Arbeitsumgebung des Website Developers

**BESCHLOSSEN (Planungsaufnahme)** · technische Lösung **OFFEN**

Zu klären: wo erzeugter Code ausgeführt, gebaut und getestet wird — ohne Produktionsschlüssel, Kundendatenbanken und fremde Projekte. Kreative Freiheit und Anfordern notwendiger Motive innerhalb Rechte/Budget bleiben.

### P7A.9.2 · Warteschlange und Wiederanlauf

**BESCHLOSSEN** · **27.12.2026** · Variante C (schlank) · [DEC-P7A-9-2-001](../decisions/REGISTER.md#dec-p7a-9-2-001)

Warteschlange bestimmt **wann** eine Aufgabe ansteht; das Backend entscheidet **ob** sie noch erforderlich, zulässig und wirtschaftlich vertretbar ist.

> **Für den Start:** genau **ein** fertiger Zustellweg für fällige Aufgaben. Bei Node.js und PostgreSQL mit geeignetem Hintergrundbetrieb: **pg-boss** bevorzugt. Bei passender verwalteter PGMQ-Umgebung mit Ausführer: **PGMQ** Alternative. **DBOS** und **Temporal** zum Start **zurückgestellt**. Technikwahl an Nachweis der Betriebsbedingungen in **P8/P9** gebunden.

| Kandidat | Rolle | Votum |
| --- | --- | --- |
| **47 · pg-boss** | Zustellung, zeitversetzte Jobs, technische Fehlerbehandlung | **Erste Wahl** bei passender Node/Postgres-Umgebung |
| **46 · PGMQ** | Warteschlange in PostgreSQL | **Alternative** bei einfacher Plattformbereitstellung |
| **48 · DBOS Transact TS** | Mehrstufige Abläufe, Zwischenstände | **Zurückgestellt** |
| **49 · Temporal** | Lang laufende verteilte Abläufe | **Zurückgestellt** zum ersten Stand |

**Ablauf (6 Schritte):** Bestätigen (Auftrag + Queue-Eintrag konsistent) → Warten (Referenzen, kein kostenpflichtiges KI-Warten) → Übernehmen (aktueller Stand, keine überholte Wirkung) → Ausführen (AI Gateway für KI) → Abschließen (Ergebnis/Beleg, Doppelzustellung erkennt Ergebnis) → Überwachen (AI Center / Handlungsbedarf).

**Wiederholungen:** erneute **technische** Zustellung setzt **Prüfung** fort — **keine** neue genehmigte Außenwirkung. Audit **02** für ungeklärte interne KI-Ergebnisse — Ausnahme bis Aktivierung **deaktiviert**.

**Prüffall Weihnachtsbanner** (geplant): zwei Terminaktionen eines Auftrags; Verschiebung/Storno/Ablauf; Rücksicherung mit Abgleich; keine zweite Kontingentbelastung für vereinbarten Ablauf.

**Tragfähigkeit der Vorauswahl** (Auszug): gemeinsames Festschreiben Auftrag+Aufgabe; Termine überstehen Version/Storno; Absturz ohne Doppelausführung; Host erlaubt Ausführer und Rechte; bei Queue-Ausfall auffindbare ungeklärte Aufträge; nach Rücksicherung externe Aktionen bis Abgleich gesperrt.

---

## Offene Fragen P7A.9.3–P7A.9.22

| ID | Thema | Kandidaten (Auszug) |
| --- | --- | --- |
| **P7A.9.3** | Cursor / ECC | 03 |
| **P7A.9.4** | Recherche / Webinhalte | 04, 16 |
| **P7A.9.5** | Dokumentation / Projektgedächtnis | 05, 15 |
| **P7A.9.6** | Leitidee / Gestaltungsstil | 06, 51, 52 |
| **P7A.9.7** | Bildproduktion | Z, 36, 37 |
| **P7A.9.8** | Interaktion / Bewegung | 07, 08, 09, 10 |
| **P7A.9.9** | Designkritik / UI-Prüfung | 50, 53 |
| **P7A.9.10** | Werbetexte / Kampagnen | 17, 20 |
| **P7A.9.11** | SEO / GEO | 18, 19 |
| **P7A.9.12** | Besucherstatistik | 21, 22, 23 |
| **P7A.9.13** | Browserabläufe | 26, 27, 28 |
| **P7A.9.14** | Visuelle Änderungen | 24, 25 |
| **P7A.9.15** | Links / Seitenaufbau | 29, 30 |
| **P7A.9.16** | Geschwindigkeit | 31, 32, 33 |
| **P7A.9.17** | Barrierefreiheit | 34, 35 |
| **P7A.9.18** | Sprachdateien | 38, 39, 40 |
| **P7A.9.19** | KI-Aufrufe / Ersatzwege | 42, 43, 44, 45 |
| **P7A.9.20** | Einkaufspreise | 41 |
| **P7A.9.21** | Teststudio / Betriebsdaten | 11, 12 |
| **P7A.9.22** | Developer-Arbeitsumgebung | — |

P7A.10–P7A.14 (Sicherheit, Infra-Kosten, Rollenzuordnung, Integrationsstrategie, P7B-Kandidatenauswahl) bleiben **ungeplant gestartet** bis nach Abschluss der P7A.9-Einzelfragen und Owner-Freigabe.

---

## Inventar der Vorprüfung

| Nr. | Kandidat | Einstufung | Einsatz | Lizenz oder Besonderheit |
| --- | --- | --- | --- | --- |
| 01 | [DeerFlow](https://github.com/bytedance/deer-flow/tree/288f311ed710fc68ca91f5f7945a3ed4d93c4895) | Grün | Architektur / Backend | MIT |
| 02 | [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT/tree/40827f0b8a39357ef5f74bb309ffc582e1be3fb8) | Grau | Architektur | MIT außerhalb autogpt_platform · PolyForm Shield 1.0.0 im Plattformordner |
| 03 | [ECC](https://github.com/affaan-m/ECC/tree/88e768f5966094ce7ee163d205ce61c0a566ae31) | Grün | Cursor | MIT |
| 04 | [GPT Researcher](https://github.com/assafelovic/gpt-researcher/tree/5a97acc4c0b66c6f5036210a5dfb7ccb4771303a) | Grün | Recherche | Apache-2.0 |
| 05 | [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills/tree/43d0e1faa2c671b07264cfd5e2406d6f5745eba5) | Grün | Cursor / Dokumentation | MIT für die geprüften Skills |
| 06 | [Taste Skill](https://github.com/Leonxlnx/taste-skill/tree/033b4aa63209158a6a8dd90c8a20bc2e782efbca) | Gelb | Design / Build | MIT für den Skill · SIL OFL 1.1 für zehn geprüfte Schriftordner |
| 07 | [Emil Kowalski Skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95) | Grün | Recherche / Gestaltung | MIT |
| 08 | [Make Interfaces Feel Better](https://github.com/jakubkrehel/make-interfaces-feel-better/tree/9aa32c09fcc396e1bbcab01ab43eb25a7434f12d) | Grün | Developer / QA | MIT |
| 09 | [Batuhan Karasakal Skills](https://github.com/batuhankarasakal/Skills/tree/d8a6fce388d52d30c88a4e5844d225111c826bb8) | Grün | Cursor / Gestaltung | MIT |
| 10 | [Libraries.dev](https://github.com/Jakubantalik/Libraries.dev/tree/3ea7a872c6d1e4ce0176c52925307891dde8d855) | Gelb | Kundenfrontend | 8 UI-Pakete MIT · separate Model License 1.8 · Pro-Inhalte separat |
| 11 | [Langfuse](https://github.com/langfuse/langfuse/tree/c2cd4f9fa09437cfc9c0557622ea969b1822da67) | Gelb | Betrieb | MIT für den Kern · gesonderte ee-Bereiche |
| 12 | [Promptfoo](https://github.com/promptfoo/promptfoo/tree/043832589e6831d7bb27b1c6cc168a4269f77c2b) | Grün | Teststudio | MIT |
| 13 | [CrewAI](https://github.com/crewAIInc/crewAI/tree/b41e71b01df24d7efa013e1f876e454bd8d64a51) | Grün | Backend | MIT für das Framework |
| 14 | [LangGraph](https://github.com/langchain-ai/langgraph/tree/b792412387b682fae4e5468f39e197d6bafccd52) | Grün | Backend | MIT für das geprüfte Python-Paket |
| 15 | [Mem0](https://github.com/mem0ai/mem0/tree/01e71093f862b7a76d83384433f7be3a955da06e) | Grün | Backend | Apache-2.0 |
| 16 | [Firecrawl](https://github.com/firecrawl/firecrawl/tree/f9f78beab42ab2d645514b072b978137822a5146) | Grau | Recherche | Serverangaben uneinheitlich · Local AGPL-3.0 · JS- und Python-SDK MIT |
| 17 | [Marketing Skills](https://github.com/coreyhaines31/marketingskills/tree/52e78c716af775e50b80f72025413872aa0b09b5) | Grün | Content | MIT |
| 18 | [Claude SEO](https://github.com/AgriciDaniel/claude-seo/tree/63e1a5905c709e2149f0143d6c29b67892baa140) | Grün | QA / SEO | MIT |
| 19 | [OpenSEO](https://github.com/every-app/open-seo/tree/326d05619022b6d31d6cf99f086730af4c6767bc) | Orange | Insights | MIT für OpenSEO · externe Datenbedingungen |
| 20 | [Ryze Marketing Engineering Skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills/tree/401a57013da497525d83d044824510c62a2d079e) | Grau | Content / QA | MIT in README und Plugin-Manifest · Rechtehinweis offen |
| 21 | [Umami](https://github.com/umami-software/umami/tree/71b7be542490e6b7b342e4cf6873af592fbc1833) | Grün | Analytics | MIT |
| 22 | [GoatCounter](https://github.com/arp242/goatcounter/tree/c031008a8d28c85b36708824f23b28957e7ed262) | Gelb | Analytics | Server modifizierte EUPL 1.2 · count.js ISC |
| 23 | [Plausible CE](https://github.com/plausible/analytics/tree/d763379c577ae33cad7c6fd57d3fa9d28d07468e) | Gelb | Analytics | Plausible CE AGPL-3.0 oder später · JS-Tracker MIT |
| 24 | [Pixelmatch](https://github.com/mapbox/pixelmatch/tree/40558aa7a835ce822771b564c88b644b455627df) | Grün | QA | ISC |
| 25 | [BackstopJS](https://github.com/garris/BackstopJS/tree/a11d3657788bbffebd7a2b2eb5212006696afbff) | Grün | QA | MIT |
| 26 | [Playwright](https://github.com/microsoft/playwright/tree/08ed21cb8b9bf5257839baf867acffcb5a1e2ad4) | Grün | QA | Apache-2.0 · NOTICE und ThirdPartyNotices vorhanden |
| 27 | [Puppeteer](https://github.com/puppeteer/puppeteer/tree/31a9f82ac01c52dd4358849497b5ffb8d1fd821b) | Grün | QA | Apache-2.0 |
| 28 | [Cypress](https://github.com/cypress-io/cypress/tree/6e67245b3459cfb40470f8f8e8a8e8a8842b8efb) | Grün | Cursor / QA | MIT für das Projekt |
| 29 | [Lychee](https://github.com/lycheeverse/lychee/tree/c9b8dba1727a48887c93a491323a8e46548417f3) | Grün | QA / Cursor | MIT oder Apache-2.0 |
| 30 | [Nu Html Checker](https://github.com/validator/validator/tree/f695b15e900fe523120c068d5d1a1ad039d156a1) | Grün | QA | MIT für den geprüften Projektcode |
| 31 | [Lighthouse](https://github.com/GoogleChrome/lighthouse/tree/f4d6ae061d5d8110794ab450d1e9957be8b9edea) | Grün | QA | Apache-2.0 |
| 32 | [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci/tree/57e41e17dc19fb832a4e43c642cdfca0d30f3899) | Grün | QA / Cursor | Apache-2.0 |
| 33 | [web-vitals](https://github.com/GoogleChrome/web-vitals/tree/94b3b4bced9d63b4ff6bfb8290bf1f505daa00bb) | Grün | Kundenfrontend | Apache-2.0 |
| 34 | [axe-core](https://github.com/dequelabs/axe-core/tree/a2d21d2becd4d3c6fe391b5b54f48b71119e744d) | Gelb | QA | MPL-2.0 |
| 35 | [Pa11y](https://github.com/pa11y/pa11y/tree/de2e9a1220cba4222fd94d719a95ae519101267a) | Gelb | QA | LGPL-3.0-only |
| 36 | [Sharp](https://github.com/lovell/sharp/tree/c9234b9b5c8a70b272a5468b008a2c86558039c0) | Grün | Bildaufbereitung | Apache-2.0 für Sharp · libvips LGPL-2.1 oder später |
| 37 | [SVGO](https://github.com/svg/svgo/tree/8b555c50e2e53be34d99afa1db61c6be5d9d1311) | Grün | Bildaufbereitung | MIT |
| 38 | [i18n-check](https://github.com/lingualdev/i18n-check/tree/daa56f97e3d8ba07e635624705d78eadbc195619) | Grün | Lokalisierung / QA | MIT |
| 39 | [i18next CLI](https://github.com/i18next/i18next-cli/tree/6b3cd1a7c41ae7b2ef60f2bb330d16379d6166eb) | Grün | Lokalisierung / Cursor | MIT |
| 40 | [FormatJS CLI](https://github.com/formatjs/formatjs/tree/08e92252b964358f2146bb1ec5b48138d9a74d2b) | Grün | Lokalisierung / Cursor | MIT für packages/cli |
| 41 | [Portkey Models](https://github.com/Portkey-AI/models/tree/d2e0918c9ae5f91fe6b2813e61f14c3bf6d375fa) | Grün | Einkauf / Gateway | MIT für den Repository-Inhalt |
| 42 | [Vercel AI SDK](https://github.com/vercel/ai/tree/731e76e439cce73d988f1bfee2e9ceea47f5e802) | Grün | Gateway | Apache-2.0 für das geprüfte AI-Paket |
| 43 | [LiteLLM](https://github.com/BerriAI/litellm/tree/a687d5845aa2baaf63a1425e113a890ddc018544) | Gelb | Gateway | MIT für Kern · gesonderte BerriAI Enterprise-Lizenz |
| 44 | [Portkey Gateway](https://github.com/Portkey-AI/gateway/tree/669825cbe89ee51569918b8f78a9db486fd69dd4) | Grün | Gateway | MIT im Projektstamm |
| 45 | [Bifrost](https://github.com/maximhq/bifrost/tree/0d1083270bcd2e75d1eff05c3f94c62c9c3fcae4) | Grün | Gateway | Apache-2.0 für den veröffentlichten Kern |
| 46 | [PGMQ](https://github.com/pgmq/pgmq/tree/85461cc64753f861f5b692bcedc63c0fdf6c5343) | Grün | Workflow | PostgreSQL License |
| 47 | [pg-boss](https://github.com/timgit/pg-boss/tree/6d6e49e54470d79cdcad552fc68b75478821dd02) | Grün | Workflow | MIT für pg-boss |
| 48 | [DBOS Transact TS](https://github.com/dbos-inc/dbos-transact-ts/tree/3784f4994a0fc0e4b704c31df5248fd86ce33f92) | Grün | Workflow | MIT für DBOS Transact TypeScript |
| 49 | [Temporal](https://github.com/temporalio/temporal/tree/3d5633b060526deb3c357ed5158a7518b1004c45) | Grün | Workflow | MIT für den Server |
| 50 | [Impeccable](https://github.com/pbakaus/impeccable/tree/6e7765487e0753ba4ac7fd9cd8af6b6086e7d78a) | Grün | Design / QA | Apache-2.0 für Projektcode |
| 51 | [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/6ee57c6a2942d0ab868b022229f5a20c306e9f9a) | Grün | Design | MIT für Projektcode |
| 52 | [Anthropic frontend-design](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070) | Grün | Design | Apache-2.0 für skills/frontend-design |
| 53 | [Vercel Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/18e8440f8e9eebe072fe1617bf19af957e942a97) | Gelb | QA / Cursor | MIT für verifizierten Regeltext · MIT-Angabe für den Wrapper |
| Z | [imagegen-skills](https://github.com/Leonxlnx/imagegen-skills/tree/beb16b0d0f4dae9a6f5cb04ea41e97b93a54ab8e) | Zusatzfund | Bildproduktion | Bestandteile und Bildrechte separat prüfen |

**Zuordnung entschiedener Fragen:** P7A.9.1 → Kandidaten **01, 02, 13, 14**. P7A.9.2 → **46–49**.

---

## Geplante Prüffälle (Konzept — nicht implementiert)

| ID | Szenario | Erwartetes Ergebnis (Kurz) |
| --- | --- | --- |
| **PF-P7A-01** | Kanalduplikat / parallele Übernahme | Ein Auftrag je bestätigter Wirkung; kein Doppelverbrauch |
| **PF-P7A-02** | Storno, Terminverschiebung, abgelaufenes Fenster | Überholte Meldung wirkungslos |
| **PF-P7A-03** | Ausfall vor/nach Versand | Abgleich statt unkontrollierter Wiederholung |
| **PF-P7A-04** | Bannerablauf bei neuer Telefonnummer | Änderung erhalten; keine weitere Kontingentbelastung für Ablauf |
| **PF-P7A-05** | Rücksicherung nach Zahlung/Veröffentlichung | Sperre und Abgleich; kein zweiter Mietbeginn |
| **PF-P7A-06** | Erstantwort während Wartezeit | Kein Ersatz |
| **PF-P7A-07** | Ungeklärte Reservierung / zu wenig freie Mittel | Keine fingierte Ausgabe; kein Ersatz |
| **PF-P7A-08** | Aktivierte Ausnahme Audit 02 (nach Prüfung) | Zwei Ist-Kosten möglich; ein nutzbares Ergebnis; keine zweite Kundenbelastung |
| **PF-P7A-09** | Störungshäufung / externe Zahlung | Ersatz unterbinden |
| **PF-P7A-10** | Modellwechsel / Rücknahme | Unzulässiger Wechsel abgelehnt; zulässiger mit Protokoll und Vergleich |
| **PF-P7A-11** | Sprachnachricht mit Transkriptkorrektur | Nur abgesendeter Text zählt; schriftliche Antwort |
| **PF-P7A-12** | Eine Recherche für drei Richtungen | Nur strittige Aussage klären; Treffer ≠ Freigabe |
| **PF-P7A-13** | Fehlendes Produktionsmotiv | Gezielt erstellen; keine neue Vorschau-Serie |
| **PF-P7A-14** | Kundenoriginal aufbereiten | Passend wiederverwenden |
| **PF-P7A-15** | Mobile Hauptaussage vs. Bildvergleich | QA darf beanstanden |
| **PF-P7A-16** | Reales Referenzprojekt | Kein künstliches Beweisfoto |
| **PF-P7A-17** | Budget erschöpft / Pflichtprüfung aus | Stoppen oder eskalieren |
| **PF-P7A-18** | KI-Prüfung ohne offene Frage | Belege wiederverwenden; Pflicht-QA unabhängig |

Querschnitt: Abgleich mit [PF-P6-10](P6-KI-Rollen.md#geplante-prüffälle-konzept--nicht-implementiert), [PF-P7-18](P7-Modelle-und-Kosten.md#geplante-prüffälle-konzept--nicht-implementiert) und [PF-P5-10](P5-Aenderungen.md) (Mietbeginn / Reservierung).