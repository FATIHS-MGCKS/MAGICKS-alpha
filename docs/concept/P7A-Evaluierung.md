# P7A · Evaluierung externer Kandidaten und Skills (Vorprüfung)

**Status:** **zur Owner-Prüfung** · **P7A fachlich abgeschlossen** (Planung) · P7.1–P7.20 dokumentiert · **P7A.9.1–P7A.9.22** **beschlossen** (22/22) · **P7A.10**–**P7A.14** **beschlossen** (4+4+6+6+14 Teilentscheidungen) · **[P7B.1–P7B.27](P7B-Testlabor.md)** dokumentiert; praktische Vergleiche **ausstehend** · Workstream **MAGICKS Insights** eingeplant (**OFFEN**)

**Entscheidungs-Snapshot:** **2026-12-29** (`MAGICKS_P7A_14_CHECKPOINT`; Vorgänger PR #13 / `MAGICKS_P7A_13_CHECKPOINT`)

**Primäre Quelle** für P7A-Fortschritt; Einplanung [P6.18](P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen) · Register: **DEC-P7A-14-001** … **DEC-P7A-14-014**; **DEC-P7A-13-001** … **006**; P7A.12: **DEC-P7A-12-001** … **006** ([REGISTER](../decisions/REGISTER.md))

**Nächster Gesprächspunkt:** [P7B-Testlabor](P7B-Testlabor.md) Owner-Prüfung — keine automatische Testausführung.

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

Dokumentierte Vorprüfung je konkretem Einsatz und Version vom **26.12.2026:** **40** grün, **9** gelb, **1** orange, **3** grau, **0** vollständig rot. **Kein** pauschales Nutzungsrecht. Komponenten, Assets, kommerzieller Einsatz, Übertragung an Kunden, Hinweise, Betrieb und Zusatzkosten vor Übernahme klären. [P0B.10](../foundation/GRUNDLAGEN.md#p0b10--lizenzen-und-einfache-lösungen) und der Verzicht auf überdimensionierte Lizenzverwaltung bleiben gültig. **Z** separat prüfen.

## P7A.3 · Agentenarchitektur

Schlanke Architektur: **MIA**, **Art Director**, **Website Developer**, **unabhängige QA**; **Content** als Fähigkeit; fünfte Rolle bleibt **P7B**-Vergleichsfrage. Backend kontrolliert Auftrag, Übergaben und Rechte — **kein** dauernd laufender zusätzlicher KI-Koordinator.

**ERSETZT (Stand 27.12.2026):** Die frühere Idee eines **LangGraph-Gegenversuchs** für die Auftragssteuerung entfällt für den Start zugunsten von [P7A.9.1](#p7a91--auftragssteuerung-audit-01). **DeerFlow**, **AutoGPT**, **CrewAI** und **LangGraph** werden zur **Auftragssteuerung** des ersten Produkts **nicht** eingebaut (siehe P7A.9.1).

## P7A.4 · Automatisierung

Versionierte Playbooks im MAGICKS-Backend. Gleicher bestätigter Auftrag über alle Kanäle. Termine und externe Meldungen stoßen eine aktuelle Prüfung an. Fachlicher Auftrag, beabsichtigte Wirkung und technischer Versuch sind unterscheidbar. Bestätigte Wirkungen bewahren. Ein bestätigter Kundenauftrag darf unabhängig von Eingangskanal, technischen Wiederholungen und Systemneustarts nur **einmal** wirtschaftlich wirksam werden — je vereinbarter Leistung. Reale interne Kosten je Versuch vollständig erfassen. **AutoGPT** bleibt fachliche Referenz.

## P7A.5 · ECC

ECC als Quelle für gezielte **Entwicklungs**abläufe und Prüffragen. Cursor-Entwicklung von produktiven Kundenrollen trennen. Jede weitere KI-Prüfung braucht eine konkrete offene Frage. Nachweise wiederverwenden, wenn Auftrag, Fassung, Prüfgegenstand, Umfeld und Voraussetzungen weiter passen. Vorgeschriebene unabhängige Prüfungen bleiben erhalten. Fachlicher Beschluss: **[P7A.9.3](#p7a93--entwicklung-in-cursor-und-ecc)** · [DEC-P7A-9-3-001](../decisions/REGISTER.md#dec-p7a-9-3-001).

## P7A.6 · Recherche

**Recherche je offener Frage** — keine pauschale Vollrecherche. Art Director verantwortet die **fachliche Recherche**; MIA stellt **gezielte Rückfragen**; Backend kontrolliert Rechte, Quellen, Kosten und Wiederverwendung; QA prüft **unabhängig**. Firmenzuordnung vor kostenloser Bildgeneration gemäß [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39); **Gründer-Ausnahme** erhalten. Bekannte öffentliche Seiten gezielt auswerten; bei fehlenden Hinweisen begrenzt suchen. **GPT Researcher** nur als **Kandidat** bei komplexen Mehrquellenfragen. Ein Link allein belegt **keine** Aussage. Belegte Angaben, Aktualität und Unsicherheiten unterscheiden; bei Widerspruch passende Quelle oder gezielte Klärung. **Ein** gemeinsamer **Research Brief** für **drei** Designrichtungen und berechtigte Folgeschritte — **keine** zusätzliche dauerhafte Rolle.

## P7A.7 · Wissen

Jede Aussage braucht die **passende Quelle**. **Kundenwunsch**, erforderliche **Freigabe** und geprüfter **Live-Stand** bleiben unterscheidbar. Eine **Erinnerung** darf beim Finden helfen — sie darf **keine Freigabe ersetzen** und **keinen bestätigten Stand überschreiben**. Bestehende Projektbereiche und Briefs gezielt nachladen; überholte Stände ausschließen. Obsidian, Markdown, Verknüpfungen und Speicherhilfen begründen **keine** zweite führende Datenquelle. Technische Speicherung **OFFEN**.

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

**BESCHLOSSEN** (Konzept) · produktive **Ausnahme deaktiviert** bis **erfolgreicher Prüfung** und **ausdrücklicher Aktivierung** · Präzisierung in [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme) und [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit)

> **Wirtschaftlicher Grundsatz:** MAGICKS darf begrenzte interne Mehrkosten bewusst in Kauf nehmen, wenn dadurch nachweislich höhere Betriebs- oder Personalkosten vermieden werden. Sämtliche Kosten bleiben nachvollziehbar; Budgetgrenzen verbindlich.

**Geltung:** interner KI-Schritt mit **austauschbarem** Ergebnis (Bild, Text, interne Recherche, KI-QA, Codegenerierung **ohne** weitere Außenwirkung). Bei Prüfung bleiben Anforderungen an **unabhängige QA** erhalten. **Ausgeschlossen:** Domainregistrierung, E-Mail, Zahlung, Rechnung, Website-Veröffentlichung und vergleichbare **externe** Aktionen. Bei gemischten Abläufen gilt die Ausnahme nur für den **eindeutig abtrennbaren** internen KI-Schritt.

**Ablauf:**

1. Nach unterbrochener Anfrage: Anbieterstatus maschinell prüfen, konfigurierte Frist abwarten; verwertbares Ergebnis → Ersatz entfällt.
2. Ausführung unklar: ursprünglicher Versuch **offen**, **Kostenrahmen/Reservierung** des ersten Versuchs **reserviert**; **keine** fingierte Ausgabe, **keine** unterstellte Zahlung.
3. Vor Ersatz: erneut Auftrag, Fassung, Rechte, Sperren, zulässiger Anbieterweg, Versuchsgrenze und Budget; Ersatz braucht **zusätzlich zur ersten Reservierung** passende **freie Mittel**; **geschützte Rücklagen** bleiben erhalten.
4. Nur **AI Gateway** löst Ersatz aus; **eigener Nachweis** unter derselben fachlichen Aktion; **keine** Auto-Wiederholungen in Bibliotheken, Vermittlern, Zustellung.
5. Verspätete Ergebnisse und **tatsächliche Kosten** je Versuch zuordnen; höchstens **ein** gültiges Ergebnis; **kein** Kundenaufpreis, **kein** zusätzliches Kontingent.
6. Bei **Störungshäufung** oder deaktivierter/ausgeschöpfter/unzulässiger Ausnahme: automatische Ersatzversuche **aus**; bis Klärung **gesperrt**; **keine** Kette weiterer Ersatzversuche.

| Einstellung (Master Admin) | Status |
| --- | --- |
| Höchstkosten je Ersatzversuch | **0,25 €** — ausschließlich **PLANWERT P7B** |
| Ersatzversuche je Schritt | **1** — ausschließlich **PLANWERT P7B** |
| Wartezeit | nach **P7B** |
| Gesamtbudget Ersatzversuche | nach **P7B** |
| Abschaltung | im Master Admin möglich |

Planwerte sind **keine** produktiven Freigaben; Beschluss startet **weder P7B noch** kostenpflichtige Tests.

### Audit 03 · Modellverwaltung

**BESCHLOSSEN** · siehe [P7.3](P7-Modelle-und-Kosten.md#p73--modellverwaltung), [DEC-P7-3-001](../decisions/REGISTER.md#dec-p7-3-001)

> **Zulässigkeit** im versionierten Quellcode; **betriebliche Auswahl** freigegebener Modelle im Master Admin. Administrative Änderung darf Sicherheits-, Qualitäts- und Budgetgrenzen **nicht** umgehen.

| Funktion | Zuständigkeit |
| --- | --- |
| Neue Anbieter / Modelle für weitere Aufgaben freigeben | Nur Git/Cursor |
| Prompts, Skills, Playbooks, Sicherheitsregeln | Nur Git (Master Admin **lesbar**) |
| Haupt-/Ersatzmodelle je Aufgabe wählen | Master Admin nur aus **freigegebenen** Optionen |
| Deaktivieren, reaktivieren, zurücksetzen | Master Admin innerhalb gültiger Freigaben |
| Einsehen, Kalkulationspreise, Test Studio | Master Admin gemäß Berechtigung |

Freigabe im Quellcode = erlaubte Optionen; betriebliche Auswahl = was das Gateway verwenden darf. Produktive Änderungen versionieren/protokollieren; Rücknahme nur bei weiterhin freigegebener Auswahl; **keine** Auto-Übernahme aus Tests.

**Kostenvergleich bei Modellwechseln:** bisherige **durchschnittliche Kosten**, **erwartete Kosten**, **prozentuale Abweichung**, **Testergebnisse**, **Qualitätsbewertung**, **Paketbudgetwirkung** — Daten aus Gateway und Test Studio; fehlende Messwerte kennzeichnen; Schätzungen vs. gemessene Kosten trennen. Endgültige Modellwahl nach **P7B** (A–F nur Beispiele). Admin-Auswahl erweitert weder Rollenbefugnisse noch Kostenlimits noch Ersatzversuchsrecht.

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

**Ablauf:**

1. Kunde nimmt Sprachnachricht auf; Aufnahme wird in Text umgewandelt.
2. Kunde kann erkannten Text **vor dem Absenden** prüfen und korrigieren.
3. **Abgesendeter Text** durchläuft denselben MIA-Ablauf wie getippte Nachricht (Auftrag, Kostenprüfung, Bestätigung, Veröffentlichung nach geltenden Regeln).
4. MIA antwortet **schriftlich** — keine zusätzliche Rolle, kein paralleler Auftrag.

**Beispiel:** Samstagsöffnungszeiten per Sprache; Korrektur im Transkript von 14 auf 15 Uhr — nur **15 Uhr** zählt. **Audiodatei allein** erteilt **keine** Freigabe/Änderung.

**Master Admin:** Sprachfunktion aktivieren/deaktivieren; maximale Aufnahmedauer; Nutzungslimits; Kostenlimits; Verfügbarkeit **je Kundenphase**; Transkriptionsmodell nur aus **freigegebenen** Optionen (Audit 03). **Kein** Anbieter oder Grenzwert hiermit festgelegt.

**Datenschutz:** Audio nach erfolgreicher Verarbeitung grundsätzlich **löschen**; **P12** präzisiert Aufbewahrung inkl. abgebrochener/fehlgeschlagener Vorgänge. Langform „MAGICKS Intelligent Assistant“ bleibt **Vorschlag** ([P6.3](P6-KI-Rollen.md#p63--persönlichkeit)).

### P7A.9.2 · Warteschlange und Wiederanlauf

Für Domainaufträge konkretisieren [P8.6](P8-Hosting-und-Domains.md#p86--anbieterauswahl-je-domainendung), [P8.19](P8-Hosting-und-Domains.md#p819--fehlgeschlagene-verlängerung-als-geschäftskritischer-vorfall) und [P8.28](P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf) den Abgleich vor einer Wiederaufnahme bei unbekanntem Ausgang.

**BESCHLOSSEN** · **27.12.2026** · Variante C (schlank) · [DEC-P7A-9-2-001](../decisions/REGISTER.md#dec-p7a-9-2-001)

Warteschlange bestimmt **wann** eine Aufgabe ansteht; das Backend entscheidet **ob** sie noch erforderlich, zulässig und wirtschaftlich vertretbar ist.

> **Für den Start:** genau **ein** fertiger Zustellweg für fällige Aufgaben. Bei Node.js und PostgreSQL mit geeignetem Hintergrundbetrieb: **pg-boss** bevorzugt. Bei passender verwalteter PGMQ-Umgebung mit Ausführer: **PGMQ** Alternative. **DBOS** und **Temporal** zum Start **zurückgestellt**. Technikwahl an Nachweis der Betriebsbedingungen in **P8/P9** gebunden.

| Kandidat | Rolle | Votum |
| --- | --- | --- |
| **47 · pg-boss** | Zustellung, zeitversetzte Jobs, technische Fehlerbehandlung | **Erste Wahl** bei passender Node/Postgres-Umgebung |
| **46 · PGMQ** | Warteschlange in PostgreSQL | **Alternative** bei einfacher Plattformbereitstellung |
| **48 · DBOS Transact TS** | Mehrstufige Abläufe, Zwischenstände | **Zurückgestellt** |
| **49 · Temporal** | Lang laufende verteilte Abläufe | **Zurückgestellt** zum ersten Stand |

### Sechs Ablaufstufen

1. **Bestätigen.** Backend sichert Auftrag, Fassung, zulässige Zeit, Kontingentreservierung und Arbeitsauftrag **gemeinsam**. Scheitert der Vorgang, **kein** verwaister Queue-Eintrag. Liegt die Warteschlange **außerhalb** derselben Transaktion, muss die **verlässliche Übergabe** gesondert nachgewiesen werden.
2. **Warten.** Nachricht nur mit **notwendigen Referenzen**. Lange Kundenentscheidungen: fachlicher Wartezustand gespeichert; Antwort löst nächste Prüfung aus — **kein** kostenpflichtiges KI-Warten.
3. **Übernehmen.** Bei Fälligkeit aktueller Stand: Mandant, Umgebung, Storno, Termin, Fassung, Rechte, Sperren, Budget, erzielte Wirkung — **überholte Nachricht** darf **keine** alte Änderung veröffentlichen.
4. **Ausführen.** Beabsichtigten Versand **dauerhaft** vormerken. Anbieter **außerhalb** langer DB-Transaktion. Nur **AI Gateway** für produktive KI; andere Wirkungen über Fachfunktionen.
5. **Abschließen.** Ergebnis, Kostenstatus, Beleg, zulässiger Folgeschritt sichern. **Doppelte Zustellung** findet vorhandenes Ergebnis. Nach Neustart ohne Beleg: Backend entscheidet über Statusabgleich.
6. **Überwachen.** Überfällige/fehlgeschlagene/ungeklärte Schritte im AI Center / Handlungsbedarf; sichtbar: belegte Wirkung, nächster Abgleich, Blockaden.

**Wiederholungen:** erneute **technische** Zustellung darf Prüfung **fortsetzen** — **keine** neue genehmigte Ausgabe. Für zeitkritische/kostenwirksame Außenaktionen **keine** blinde Wiederholung. Bei pg-boss Standardwerte für Fehlversuche je Aufgabenart **bewusst** setzen; auch ohne Wiederholungen müssen abgestürzter Ausführer und liegengebliebene Aufgabe **erkennbar** bleiben. Ungeklärte interne KI-Ergebnisse: Audit **02**, Ausnahme **deaktiviert**; externe Wirkungen: Ausnahme **niemals**.

### Prüffall Weihnachtsbanner (geplant)

Kunde: Banner 1.–26. Dezember (Zeitzone). Zwei Terminaktionen (Ein-/Ausblenden), Freigaben bei Ausführung erforderlich.

| Ereignis | Erwartetes Verhalten |
| --- | --- |
| Auftrag zweimal bestätigt | Ein fachlicher Auftrag, Kontingent **nur einmal** reserviert |
| Start vom 1. auf 3. Dezember verlegt | Nachricht vom 1. überholt; nur aktueller Termin wirkt |
| Live, Bestätigung verloren | Wiederaufnahme prüft Live-Fassung; bei Erfolg Beleg ergänzen |
| Telefonnummer am 12. Dezember geändert | Nummer bleibt nach Bannerablauf erhalten |
| 26.12., Ausführer still | Nach Wiederanlauf nur erforderliche Wirkung; Bannerentfernung und Stand prüfen; Verspätung melden |
| Beide Termine beim Wiederanlauf verstrichen | Kein nachträgliches Einschalten abgelaufener Aktion |
| Vereinbarter Ablauf | **Kein** zusätzliches Kundenkontingent |

Technische Zustellung ≠ sekundengenauer Ablauf; Betrieb muss Veröffentlichungsdauer und Cache berücksichtigen.

### Betriebsbedingungen (Vorauswahl tragfähig)

- Auftragsänderung und Aufgabe gemeinsam festschreibbar oder sicher übergeben
- Termin übersteht Versionswechsel; Storno/Ablauf wirkungslos
- Absturz vor/nach Anbieter ohne unkontrollierte Zweitausführung; keine doppelte Miete/Kontingent
- Host erlaubt Ausführer, DB-Rechte, Verbindungen; Ausfälle sichtbar
- Queue-Ausfall: ungeklärte Aufträge auffindbar; nach Rücksicherung externe Aktionen bis Abgleich **gesperrt**

### P7A.9.3 · Entwicklung in Cursor und ECC

**BESCHLOSSEN** · Kandidat **03** · [DEC-P7A-9-3-001](../decisions/REGISTER.md#dec-p7a-9-3-001)

ECC liefert **ausgewählte Arbeitsmethoden für Cursor** — kein Komplettimport, keine automatisch mitlaufenden Agenten/Hooks, kein pauschales Zusammenfassungsgedächtnis. Jede Methode braucht einen **benennbaren Zweck**:

| Methode | Einsatz |
| --- | --- |
| Planner | Auftrag, Erfolgskriterium, Funktionen, Abhängigkeiten, Risiko, Grenzen vor Änderungen |
| TDD Workflow | Erwartetes Verhalten/Fehlerfälle vor Änderung; bei Implementierung Regressionstests zuerst |
| Code Reviewer | Prüftiefe nach [P0B.15](../foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci): LOW Eigenprüfung+CI, MEDIUM Gegenprüfung, HIGH unabhängige Gegenprüfung+Tests |
| Verification Loop | Gesamtdifferenz zur Basis; Abgleich mit Anforderungen und geprüfter Version |
| E2E Testing | Kundenwege in isolierter Umgebung inkl. Fehlerpfade |
| Eval Harness | Teststudio: Varianten/Regressionen an gleichen Ausgangsfällen |

**Produkt:** Website Developer kennt vollen Auftrag und betroffene Funktionen; QA gegen freigegebene Vorgabe und Abläufe; Backend prüft Wirkung an Auftrag/Ziel/Version/Umgebung — **HTTP 200 ≠ Veröffentlichungsnachweis**. Keine zusätzliche bezahlte ECC-Prüfstufe.

### P7A.9.4 · Recherche und Webseiteninhalte

**BESCHLOSSEN** · **04**, **16** · [DEC-P7A-9-4-001](../decisions/REGISTER.md#dec-p7a-9-4-001)

Rollen wie P7A.6; **ein Research Brief** für drei Entwürfe (Kundenangaben, Tatsachen, Einschätzungen, Widersprüche, offene Fragen; Quelle, Abrufzeit, Region, Aktualität). Gezieltes URL-Auslesen; Einzelangabe nur an betroffener Quelle; P4.7.1-Gründung; Treffer ≠ Vertretungsbefugnis. Gründer-Plausibilität mit Registrierung/E-Mail/Missbrauchsschutz bleibt.

**Tiefen (≠ Tarifnamen):** Basic / Standard / Deep — enden bei ausreichender Evidenz. **P7B:** native Modellsuche vs. GPT Researcher (gleiche Frage, Eingaben, Budgets, Maßstäbe, Modell wenn möglich); Firecrawl **bedingt** für schwer auslesbare Inhalte.

**PLANWERTE P7B** (Master Admin, kumuliert pro Rechercheauftrag; ersetzen kleinere Testvorschläge):

| Tiefe | Seitenaufrufe | Suchanfragen | Wettbewerber |
| --- | ---: | ---: | ---: |
| Basic | 5 | 2 | 1 |
| Standard | 15 | 6 | 6 |
| Deep | 35 | 12 | 10 |

Vertiefung zählt vorherige Nutzung; Unteraufträge setzen Zähler **nicht** zurück. Keine Abrufpflicht. SEO-Daten P7A.9.11 ≠ Webseitenaufrufe. Jeder reale Abruf/Suchvorgang messbar.

### P7A.9.5 · Dokumentation und Projektgedächtnis

**BESCHLOSSEN** · **05**, **15** · [DEC-P7A-9-5-001](../decisions/REGISTER.md#dec-p7a-9-5-001)

**Git** = maßgebliche Regeln. Obsidian Skills = optionale interne Lesesicht. **P4B.10**-Profile getrennt nachvollziehbar; Briefs nutzen gültigen Stand. Pro Tatsache eine Quelle; Backend lädt Bereich, bei Bedarf gezielte mandanten-/projektgebundene Suche. Erinnerung ≠ Freigabe; Modellwechsel verliert keine Projektwahrheit. **Kein** zweiter Speicher, kein Memory-Agent; Mem0/semantische Suche **zurückgestellt**.

### P7A.9.6 · Leitidee und Gestaltungsstil

**BESCHLOSSEN** · **06**, **51**, **52** · [DEC-P7A-9-6-001](../decisions/REGISTER.md#dec-p7a-9-6-001)

Art Director verantwortet Leitidee. **Taste 2.6** bevorzugte Ausgangskonfiguration (+ fünf MAGICKS-Vorgaben: kein Pflicht-8-Abschnitt; keine Zweit-Sichtung drei Branchen wenn geklärt; **drei** strategisch verschiedene Richtungen als Startseitenbilder; kein mandantenübergreifender Stilverlauf; intern DE/EN, Kunde markt-/sprachgerecht). Vor Auswahl Eigenständigkeit, danach gewählte Richtung. P4.7.1 inkl. Zahlungsmittel **vor** Programmierung.

**P7B (verblindet):** T1 MAGICKS, T2 +Taste, T3 +Anthropic frontend-design, T4 +UI UX Pro Max — je Durchgang **eine** Zusatzanleitung.

### P7A.9.7 · Bildproduktion und Aufbereitung

**BESCHLOSSEN** · **Z**, **36**, **37** · [DEC-P7A-9-7-001](../decisions/REGISTER.md#dec-p7a-9-7-001)

Developer darf nötige KI-Bilder/Bearbeitungen im Auftrag anfordern (Vorschau-Motiv ≠ Produktionsdatei); **keine** neue MIA-Einzelfreigabe, **kein** Neustart der Entwurfsserie. Priorität: Kunde → autorisiertes Unternehmensmaterial → freie Stocks → KI. **imagegen-skills** bevorzugte kreative Ergänzung (Test); Gateway + Backend reservieren. Vorhandenes Motiv: zuerst fehlende Fassung (Sharp/SVGO als Kandidaten). **Ein Motiv** trotz mehrerer Größen/Formate; P2.2-Gesamtbilder (20/100/500) unverändert; Akquise/Produktion/Zusatz getrennt.

### P7A.9.8 · Interaktionen und Bewegung

**BESCHLOSSEN** · führend **06**, Ergänzungen **07–10** · [DEC-P7A-9-8-001](../decisions/REGISTER.md#dec-p7a-9-8-001)

Eine gestalterische Führung je Aufgabe; Taste-Spielraum im bevorzugten Aufbau; Developer: einfachste geeignete Technik; funktionierende Lösung bleibt ohne konkreten Mangel. **07** Timing/Leistung, **08** Interaktionsdetails, **09** Drag/Physik; **10** Libraries.dev nur bei konkretem, geprüftem Bedarf (Rechte, Abhängigkeiten, Laufzeit). P4.8 Essential/Dynamic/Immersive in allen Paketen; passender immersiver Auftritt enthalten. Mobil, Leistung, `prefers-reduced-motion`; Inhalt ohne Bewegung nutzbar. Kein Motion-Agent, keine pauschale Zweit-Geschmacksprüfung.

### P7A.9.9 · Designkritik und technische UI-Prüfung

**BESCHLOSSEN** · **50**, **53** · [DEC-P7A-9-9-001](../decisions/REGISTER.md#dec-p7a-9-9-001)

QA unabhängig: vor Auswahl unterscheidbare Richtungen, danach Treue und Bedienbarkeit; bewusster Stil ≠ Fehler; Befund mit Fundstelle, Zustand, Wirkung, Abhilfe. **Impeccable** gezielt; **Vercel Web Design Guidelines** auswählbar, lokal reproduzierbar. Zusatz-KI nur bei **offener fachlicher Frage** — keine Ketten. **P7B:** Grundprüfung vs. Impeccable vs. Vercel-Regeln vs. kombiniert (Funde, Fehlalarme, Zeit, Kosten).

### P7A.9.10 · Werbetexte und Kampagnenprüfung

**BESCHLOSSEN** · **06**, **17**, **20** (Ryze zurückgestellt) · [DEC-P7A-9-10-001](../decisions/REGISTER.md#dec-p7a-9-10-001)

MIA erfragt Daten; Art Director **Content Brief**; Content-Funktion formuliert Texte. Fünfte Rolle Content Specialist **P7B-offen**. MAGICKS+Taste Copy Basis; **Marketing Skills** gezielt bei Conversion/Psychologie. Zweiter Durchgang nur bei Lücke, Anforderung, Fehler oder freigegebenem Zusatzauftrag. Keine erfundenen Bewertungen/Referenzen. P7B: Basis vs. +Marketing Skills.

### P7A.9.11 · SEO, GEO, Ersterstellung und Insights

**BESCHLOSSEN** · **18**, **19** · [DEC-P7A-9-11-001](../decisions/REGISTER.md#dec-p7a-9-11-001)

**Variante C** fachlich + Betrieb **B:** **OpenSEO** Eigenbetrieb ab Marktstart eingeplant; **DataForSEO** externe Suchdaten (Owner beschafft API später). **Keyword-/Wettbewerbsrecherche** in **ONE, BUSINESS, PRO** (letzte Paketbestätigung schließt ONE ein). **Insights** = eigener Workstream ([MASTERPLAN](../MASTERPLAN.md#magicks-insights-planungsworkstream)).

**Drei Grundsätze:** Qualität vs. Wirkung trennen — kein Rankingversprechen; **eine Recherche pro Zweck** (Daten in Research/Content Brief, Wiederverwendung); Erstellung vs. laufende Messung — Insights separat buchbar.

| Zeitpunkt | Ablauf (Kurz) | Grenze |
| --- | --- | --- |
| Beratung/Vorschau | Branche, Markt, Wettbewerb in Research Brief | Keine routinemäßige DataForSEO je Interessent |
| Verbindliche Erstellung | Nach Bestellung+Zahlungsmittel bezahlte Analyse **vor** finalen Texten/Struktur; bündeln, reservieren | Kein Abruf je Agent/Entwurf/Format |
| Research → Entwurf | Keywords, Wettbewerber, Lücken; Art Director → Content Brief | Schätzung vs. Messwert kennzeichnen |
| QA/Fertigstellung | P4.10 aller Pakete; **Claude SEO** Prüffragen; regelbasiert wo klar | Keine Keyword-Stuffing/erfundene FAQs |
| Veröffentlichung | Vorschau schützen; Canonicals, Sitemap, robots; P3.12 Mietbeginn | Index ≠ Mietvoraussetzung |
| Betrieb | Insights nach Messplan; GSC bevorzugt wenn zugänglich | Kein Gratis-Monatsbericht im Grundpaket |

**Betrieb/Kosten:** OpenSEO Inventar **19** — Ersterstellung **und** Insights; kein zweiter Einkaufsweg; Gateway-Pflicht für KI; keine SYNQDRIVE-VPS-Nutzung; Rechte vor Produktivbetrieb. **PLANWERTE P7B (€, intern):**

| Verwendung | Ziel | Obergrenze |
| --- | ---: | ---: |
| ONE Ersterstellung | 0,15 | 0,30 |
| BUSINESS Ersterstellung | 0,25 | 0,50 |
| PRO Ersterstellung | 0,50 | 1,00 |
| Insights / Monat / Website | 0,50 | 1,50 |

Teilbeträge innerhalb P2.3-Ziel-/Hartgrenzen; Insights separat; unklarer Abruf → Sperre, keine fingierte Erfüllung.

**Beispiel (Admin-Hilfe):** Ein örtlicher **Fahrdienst** bietet Flughafentransfers an. Die Suche prüft passende Begriffe und Wettbewerber in der angebotenen Region. Der **Content Brief** hält fest, welche bestätigte Leistung auf welcher Seite erklärt wird; der Developer übernimmt das Ergebnis. Derselbe Datenkauf fällt für Seitentitel und mobile Darstellung **nicht** ein zweites Mal an. Später gemessene Klicks und eine externe Nachfrageschätzung sind **unterschiedliche** Zahlen.

### P7A.9.12 · Besucherstatistik

**BESCHLOSSEN** · **21–23** · [DEC-P7A-9-12-001](../decisions/REGISTER.md#dec-p7a-9-12-001)

Zentrale **selbst gehostete Umami**-Installation mit **MAGICKS-Oberfläche** und strikter **Mandantentrennung** bevorzugt. Regelbasierte Auswertung; KI nur bei belegtem Mehrwert. **GoatCounter** Vergleichsoption schlank; **Plausible CE** zurückgestellt. Datenerhebung erst nach **Freigabe** und Klärung der Voraussetzungen in **P12**; fehlende Daten kenntlich machen — **keine erfundenen Nullwerte**.

| Paket | Enthaltene Auswertung (Grundpaket) | Sichtbare Historie (**Planwert**, keine Löschfrist) |
| --- | --- | ---: |
| ONE | Besucherzahl, Seitenaufrufe, beliebteste Seiten, Entwicklung | 30 Tage |
| BUSINESS | + Herkunft, Regionen, Geräte, Verweildauer, Telefon-/WhatsApp-Klicks, Formularereignisse | 90 Tage |
| PRO | + Kampagnen und individuelle Conversions | 12 Monate |

**MAGICKS Insights** bleibt für **alle** Pakete **separat** buchbar (Startwert 14,90 € netto/Monat, monatlich kündbar); sechs Planungsaufgaben im [MASTERPLAN](../MASTERPLAN.md#magicks-insights-planungsworkstream) unverändert.

### P7A.9.13 · Browserabläufe

**BESCHLOSSEN** · **26–28** · [DEC-P7A-9-13-001](../decisions/REGISTER.md#dec-p7a-9-13-001)

**Playwright** zentral; Prüfumfang nach **Wirkung** des Auftrags (inkl. indirekt betroffener Kundenwege). Unabhängige QA **Pflicht**. Ersterstellung/umfassende Eingriffe: breiter; **Vorschau:** keine echte Außenwirkung. **Puppeteer** und **Cypress** zurückgestellt.

### P7A.9.14 · Visuelle Änderungen

**BESCHLOSSEN** · **24–25** · [DEC-P7A-9-14-001](../decisions/REGISTER.md#dec-p7a-9-14-001)

Playwright-**Bildvergleich** mit **Pixelmatch**; Referenzbilder mit Version und Testumgebung; dynamische Inhalte/Animationen kontrollieren. Unabhängige visuelle QA beurteilt **Absicht und Auswirkung** — keine automatische neue Referenz. **BackstopJS** Reserve.

### P7A.9.15 · Links und Seitenaufbau

**BESCHLOSSEN** · **29–30** · [DEC-P7A-9-15-001](../decisions/REGISTER.md#dec-p7a-9-15-001)

**Playwright** prüft Nutzerwege. **Lychee** prüft Links, Dateien und Sprungmarken. **Nu Html Checker** prüft die HTML-Struktur. Kontaktdaten/Ziele zusätzlich mit **freigegebenen Projektdaten** abgleichen. Extern blockiert/unklar → gesondert kennzeichnen; kritische Fehler → Freigabe **gesperrt**. **Keine** weitere KI-Rolle.

### P7A.9.16 · Geschwindigkeit

**BESCHLOSSEN** · **31–33** · [DEC-P7A-9-16-001](../decisions/REGISTER.md#dec-p7a-9-16-001)

**Lighthouse** / **Lighthouse CI** für Labormessungen; Ergebnisse pro Version/Umgebung speichern. **Planwerte:** Desktop ≥ 95, Mobil ≥ 90 — belastbare Grenzen erst **P7B**. **web-vitals** bei echten Besuchern optional, zunächst **deaktiviert** (P12, Datenminimierung); Auswertung für Insights vorsehen. Labor vs. Feld getrennt ausweisen.

### P7A.9.17 · Barrierefreiheit und individuelle Gestaltung

**BESCHLOSSEN** · **34–35** · [DEC-P7A-9-17-001](../decisions/REGISTER.md#dec-p7a-9-17-001)

**WCAG 2.2 AA** internes Qualitätsziel (alle Pakete). **Playwright + axe-core** ergänzen unabhängige QA und menschliche Prüfungen; **Pa11y** P7B-Vergleich; Lizenz vor Einsatz — **keine** automatische Konformitätszusage; Rechtliches **P12**. Kritische Barrieren → keine Veröffentlichung.

Kundenfarben, Logo, Bildsprache, Typografie, Layout, Bewegung **möglichst erhalten**; Korrektur nur mit Befund und **kleinstem wirksamen** Eingriff — keine Geschmacksvereinheitlichung.

### P7A.9.18 · Sprachdateien und Übersetzungsqualität

**BESCHLOSSEN** · **38–40** · [DEC-P7A-9-18-001](../decisions/REGISTER.md#dec-p7a-9-18-001)

Qualitätsprüfung jeder neuen/geänderten Übersetzung in **allen Paketen** ohne Prüfaufschlag; Paketgrenzen für **zusätzliche Sprachen** unverändert; MIA-Chats risikobasiert.

1. Content-Funktion übersetzt aus **freigegebener Quelle**.
2. **i18next** + **i18next CLI** bevorzugt; Backend/Sprachwerkzeuge: Vollständigkeit, Schlüssel, Platzhalter, Fakten.
3. Eine unabhängige KI prüft die Übersetzung gegen die freigegebene Quelle, möglichst mit einem **anderen** freigegebenen Modell. Sie prüft Vollständigkeit, Auslassungen, erfundene Aussagen, Bedeutung, Grammatik, Natürlichkeit, kulturellen Kontext, Fachbegriffe und Tonalität. Preise, Zeiten und Fristen müssen mit der Quelle übereinstimmen. Kritische Rechts- und Vertragstexte brauchen **zusätzlich** menschliche Freigabe.
4. Playwright/visuelle QA: Darstellung, Textlängen, Layout.

**Höchstens zwei** automatische Korrekturrunden für diese Übersetzungsprüfung (Rechte/Budget); ungeklärt/kritisch → Freigabe gesperrt.

### P7A.9.19 · KI-Aufrufe und kontrollierte Ersatzwege

**BESCHLOSSEN** · **42–45** · [DEC-P7A-9-19-001](../decisions/REGISTER.md#dec-p7a-9-19-001)

Schlankes **eigenes MAGICKS AI Gateway** bleibt. **OpenRouter** ist die **einzige externe Modellanbindung ab Marktstart** (mehrere Modelle über einen Weg); direkte Anbieter-APIs **spätere** Erweiterung; **keine** zweite Gateway-Schicht. Gilt **Modellaufrufe** — Fachdienste wie **DataForSEO** unberührt. Inventar-Kandidaten **nicht** pauschal freigegeben.

MAGICKS steuert Anbieterwege, Datenklassen, Modellwahl, Budget und Reservierung. Automatische Anbieterwechsel und verdeckte Wiederholungen durch OpenRouter oder Bibliotheken unterbinden. Ersatz nur über ausdrücklich freigegebene Wege nach erneuter Prüfung gemäß [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit). Die Wirksamkeit und die tatsächlichen Einzelaufrufe in **P7B** nachweisen. Bei einem **Totalausfall von OpenRouter** betroffene KI-Aufträge mit gesichertem Zwischenstand **pausieren**. Live-Websites und KI-unabhängige Funktionen bleiben nutzbar. Bei unklarem Ausführungsstatus gilt **Audit 02** einschließlich der deaktivierten Ausnahme. Keine Beschaffungsfreigabe, Preis- oder Verfügbarkeitsgarantie.

### P7A.9.20 · Einkaufspreise

**BESCHLOSSEN** · **41** · [DEC-P7A-9-20-001](../decisions/REGISTER.md#dec-p7a-9-20-001)

**OpenRouter** primäre Preisquelle — **täglicher** Abgleich. Im AI Center **versioniertes Einkaufsverzeichnis** (Quelle, Zeitpunkt, Alt/Neu, Freigabe, Kostenfolge); manuelle Pflege. Bekannte Erhöhungen **konservativ** in Budgetprüfung **vor** Bestätigung. **Portkey Models** optionaler Vergleich — **keine** automatische Übernahme. **P7.19** fortführen; Einkaufsverzeichnis ≠ Kunden-Pricebook; Wechselkurse und die jeweils bestätigten Gebühren einschließlich möglicher Mindestgebühren ohne Doppelzählung berücksichtigen. Schätzungen, gemeldete Kosten und Abrechnung getrennt vergleichen.

### P7A.9.21 · Test Studio und Betriebsdaten

**BESCHLOSSEN** · **11–12** · [DEC-P7A-9-21-001](../decisions/REGISTER.md#dec-p7a-9-21-001)

**MAGICKS Test Studio** zentral. **Promptfoo** gezielt **lokal** (P7B) für Qualitätsvergleiche/Regressionen; externe Telemetrie **aus**. Blinde Master-Admin-Bewertungen erhalten. Kostenpflichtige Modelltests nur über **MAGICKS AI Gateway** mit freigegebenem **Testbudget** — keine verdeckten Wiederholungen; **keine** automatische Produktivübernahme des Testsiegers. **Langfuse** Reserve.

### P7A.9.22 · Isolierte Arbeitsumgebung des Website Developers

Der geplante gemeinsame Betrieb nach [P8.1](P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau) und [P8.2](P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten) setzt die nachstehenden Nachweise voraus. Die Planung allein erlaubt keinen produktiven Betrieb.

**BESCHLOSSEN** · [DEC-P7A-9-22-001](../decisions/REGISTER.md#dec-p7a-9-22-001) · **Docker**, **gVisor**, **Daytona** (nachrangig) haben **keine** Inventarnummern **01–53** — hier **kein** pauschaler Lizenzstatus.

**Richtung:** möglichst wenige Anbieter; **selbst gehostete, kurzlebige** Umgebungen. Bevorzugtes Startmodell: **eigener Hostinger-VPS** nur für MAGICKS — **SYNQDRIVE-VPS ausgeschlossen**; Agenturauftritt unangetastet. **Planwerte:** Docker für Dienste, gVisor zusätzliche Isolation, **KVM 4** mögliche Größe, zunächst **ein** gleichzeitiger Entwicklungsauftrag; weitere Aufträge warten über [P7A.9.2](#p7a92--warteschlange-und-wiederanlauf). **Kein** dauerhafter Dev-Server je Kunde. PostgreSQL/Supabase, Auth, Live-Hosting, Topologie → **P8/P9/P14** — **keine** Freigabe gemeinsamen Produktiv-VPS ohne Nachweis.

**Arbeitsablauf.** Die Akquise bleibt bei Bildentwürfen. Die **Code-Erstellung** beginnt erst nach verbindlichem Auftrag und **Prüfung des Zahlungsmittels**. Nur benötigte Projektdateien und freigegebene Werkzeuge bereitstellen. Motive können innerhalb der Rechte und Budgets über das Backend angefordert werden. Der erzeugte Code erhält **keinen Zugriff auf Produktionsschlüssel, Kundendatenbanken (auch nicht die des eigenen Projekts), fremde Projekte, Serververwaltung oder unkontrollierte Netzverbindungen**. Zeit, CPU und Arbeitsspeicher begrenzen. Das Backend verwaltet Versionen und Nachweise. Die unabhängige QA prüft die konkrete Ausgabe in einer frischen, getrennten Umgebung. Erst danach folgt die geschützte Vorschau auf einem vom MAGICKS-Portal getrennten Web-Ursprung (Origin) ohne echte Außenwirkungen. Nur die geprüfte und freigegebene Fassung darf veröffentlicht werden. Artefakte und Nachweise sichern, temporäre Umgebungen entfernen. Mietbeginn gemäß [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe).

**Nachweise vor Produktivbetrieb (offen)** — Isolation, Playwright-Kompatibilität, Last bei gleichzeitiger Plattformnutzung, Ausfallfolgen, getrennte Sicherung und Wiederherstellung prüfen. Bei unzureichender Trennung oder Lastproblemen zuerst Erstellung und Tests auf einen separaten MAGICKS-Server auslagern. Dies bleibt eine Ausweichplanung ohne Beschaffungsauftrag.

---

## P7A.10 · Sicherheit, Datenschutz, Codequalität und Wartbarkeit

**BESCHLOSSEN** · **2026-12-28** · Vier Teilentscheidungen (**Variante C** bzw. angepasste Variante C bei Datenschutz) — Register **[DEC-P7A-10-001](../decisions/REGISTER.md#dec-p7a-10-001)** … **[DEC-P7A-10-004](../decisions/REGISTER.md#dec-p7a-10-004)**.

**Prüfrahmen:** Dieser Stand dokumentiert Planungsentscheidungen und geplante Prüffälle (**PF-P7A-39**–**44**). Technische Eignung einzelner Versionen, praktische Tests und Betriebsfreigaben sind **gesondert** nachzuweisen (insbesondere **P7B**). **Lizenzfarben** aus [P7A.2](#p7a2--lizenzen-und-kommerzielle-vorprüfung) sind **unabhängig** von **Sicherheitsrisiken** bei Ausführung.

### P7A.10.1 · Sicherheit

**BESCHLOSSEN** · [DEC-P7A-10-001](../decisions/REGISTER.md#dec-p7a-10-001)

Risikobasierter Ablauf nach [P0B.15](../foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci) für die konkrete Nutzung externer Werkzeuge: eingesetzte **Version**, **Aufgabe**, **Eingaben** und **Berechtigungen** bewerten. Bei erstmaliger Integration und relevanten Änderungen erneut prüfen. Vorhandene Rollen, Git, Backend, **MAGICKS AI Gateway**, AI Center und QA genügen als Planungsrahmen — **kein** zusätzlicher permanenter Sicherheitsagent, **keine** neue Sicherheitsplattform.

| Risiko | Beispiele (Einsatzkontext) | Prüfumfang |
| --- | --- | --- |
| **LOW** | Geprüfte lokale Textregeln (Taste, Marketing, Impeccable); lokaler **Pixelmatch**-Vergleich mit kontrollierten Eingaben | Herkunft, Version, Lizenz, einfache Qualitätsprüfung, relevante automatisierte Kontrollen |
| **MEDIUM** | **ECC** im Entwicklungsablauf, **Sharp**, **SVGO**, **i18next CLI**, **Lychee**, **Lighthouse CI**, **axe-core**, lokales **Promptfoo** | Zusätzlich Abhängigkeiten, Berechtigungen, Datenwege; gezielte Gegenprüfung |
| **HIGH** | Recherche über fremde Inhalte, **OpenSEO**/DataForSEO, mandantenübergreifend betriebene **Umami**-Installation, **Playwright** auf generiertem Code, **OpenRouter**, Website Developer | Unabhängige Gegenprüfung, Isolation, erweiterte Tests, dokumentierte Freigabe |

Erhält eine reine Gestaltungsanleitung ausführbare Skripte oder neue Zugriffe → **neu bewerten**.

- Fremde Webseiten und Dokumente sind **Informationsquellen**; enthaltene Anweisungen dürfen **keine** Befugnisse oder Freigaben ändern. Backend prüft relevante Aktionen. Recherche und externe Linkprüfung erreichen **keine** internen Systeme.
- KI-Aufrufe: [P7A.9.19](#p7a919--ki-aufrufe-und-kontrollierte-ersatzwege), [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit), **Audit 02**. Nur zugelassene Modelle und Anbieterwege; **keine** automatischen Anbieterwechsel oder verdeckten Wiederholungen. Wege und Einzelaufrufe in **P7B** nachweisen. Interne Ersatzausnahme bleibt **deaktiviert**.
- Berichte und Screenshots intern schützen; **keine** öffentlichen Uploads unveröffentlichter Vorschauen. Externe Telemetrie grundsätzlich **aus**, sofern keine ausdrückliche Freigabe. Für Tests **synthetische Daten**, wenn ausreichend.
- [P7A.9.22](#p7a922--isolierte-arbeitsumgebung-des-website-developers) **vollständig erhalten** (keine Produktionsschlüssel, kein Kundendatenbank-Zugriff, QA in frischer Umgebung, Vorschau auf getrenntem Web-Ursprung).
- Betroffene Werkzeuge **einzeln sperren** können; veröffentlichte statische Websites und unabhängige Funktionen laufen weiter. Berechtigungen und Abschaltung: [P0B.7](../foundation/GRUNDLAGEN.md#p0b7--ki-governance), [P6](P6-KI-Rollen.md).

### P7A.10.2 · Datenschutz und gestalterische Qualität

**BESCHLOSSEN** · [DEC-P7A-10-002](../decisions/REGISTER.md#dec-p7a-10-002)

**Leitprinzip:** Personenbezogene und vertrauliche Daten gezielt schützen; gestalterisch relevante und rechtmäßig verwendbare Kundeninhalte **möglichst vollständig** erhalten. Markenidentität, Individualität und Qualität bewahren. Maßgeblich: [P0B.3](../foundation/GRUNDLAGEN.md#p0b3--datenschutz-und-formularbetrieb), [P7.12](P7-Modelle-und-Kosten.md#p712--datenklassen-und-zulässige-wege).

Das **MAGICKS AI Gateway** prüft je Auftrag Datenbedarf sowie die freigegebene Kombination aus Modell, ausführendem Anbieter, Verarbeitungsregion und Aufbewahrungsregeln. Das **Land des Kunden allein** entscheidet die Modellwahl **nicht**. Für jeden Ersatzweg gelten dieselben Anforderungen.

| Material | Planungsregel |
| --- | --- |
| Gestaltungswünsche; freigegebene Unternehmens-/Produktdaten **ohne** Personenbezug | Weltweite Auswahl geeigneter freigegebener Modelle; Rechte und Vertraulichkeit beachten |
| Logo, Markenfarben, Produkt-/Standortbilder | Originale als Referenz, wenn externe Nutzung freigegeben und gestalterisch erforderlich; Originaldateien direkt einbinden, wenn Markentreue es verbessert |
| Namen mit Personenbezug, persönliche Kontaktdaten, Kennzeichen, erkennbare Menschen, interne Unterlagen | Erforderlichkeit und zulässigen Weg prüfen; bei Bedarf lokal, zuschneiden, maskieren oder Platzhalter; personenbezogene Angaben auch bei öffentlicher Sichtbarkeit schützen |
| Passwörter, Zugangs-/API-Schlüssel, Zahlungs-/Bankdaten | Von Modellanfragen **ausschließen**; Gesundheits-/Patientendaten zum Start für externe KI **gesperrt** |
| Nachrichten aus Kundenkontaktformularen | Nur zustellungsbedingte Zwischenspeicherung und befristeter Anhangsabruf gemäß P0B.3, [P8.37](P8-Hosting-und-Domains.md#p837--zustellfrist-und-löschung-des-nachrichtentextes) und [P8.43](P8-Hosting-und-Domains.md#p843--abruf-und-löschung-der-anhänge). **Keine** automatische KI-Auswertung von Text oder Anhang. MIA kann nach [P8.39](P8-Hosting-und-Domains.md#p839--eingangsbestätigung-für-besucher) bei der Vorlage ohne Anfrageinhalt helfen. Daten anderer Mandanten ausgeschlossen. |

**Platzhalter gezielt:** Modell darf z. B. das freigegebene Firmenlogo für Fahrzeugbeklebung erhalten, wenn die Referenz nötig ist. Anklickbare Telefonnummer kann danach aus dem geprüften Projektprofil eingesetzt werden. Vor Kundenansicht: korrekte Werte, fehlende Inhalte, verbliebene Platzhalter prüfen.

- **OpenRouter** bleibt einzige externe Modellanbindung zum Marktstart. **Nano Banana 3** und **GPT Image 2.5** wichtige Bildkandidaten auch für europäische Kunden. **Keine** pauschale geografische Modellsperre, **keine** pauschale Übermittlungsfreigabe. Fehlt der zulässige Weg → Aufruf **anhalten**; keine stillschweigende Lockerung oder automatische Qualitätsabsenkung.
- Strikte **Zero Data Retention**, wo Schutzanforderungen es verlangen — **keine** globale ZDR-Pflicht für jeden kreativen Auftrag. **Kein** Modelltraining mit Kundendaten im vorgesehenen Betrieb. Nur erforderliche interne Nachweise aufbewahren. Automatische Weitergabe an weitere Dienste ausschließen. Recherche, Bildverarbeitung, Analyse und Mail **je Datenweg** gesondert.
- **OpenRouter Business** bleibt zu prüfende Tarifoption. Verfügbarkeit, Speicherregeln, Qualität und Kosten je Weg in **P7B**; Verträge, AV, Unterauftragnehmer und internationale Übermittlungen in **P12**. **Nicht** als bereits nachgewiesen darstellen.

### P7A.10.3 · Codequalität

**BESCHLOSSEN** · [DEC-P7A-10-003](../decisions/REGISTER.md#dec-p7a-10-003)

**Technische Standardisierung bei gestalterischer Freiheit:** Bewährte Grundfunktionen einmal sorgfältig entwickeln, prüfen und in passenden Projekten wiederverwenden. Ergebnisse individuell gestaltbar und für spätere Änderungen verständlich.

| Bereich | Was geprüft wird |
| --- | --- |
| **MAGICKS-Plattform** | Verständliche Zuständigkeiten, lesbarer Code, gezielte Änderungen ohne unnötige Abhängigkeiten. Typ-, Lint-, Build- und Funktionstests wo passend. Automatisierbare Prüfungen vor ergänzender KI-Prüfung nach P0B.15 |
| **Externe Repositories/Werkzeuge** | Benötigte Funktionen, Herkunft/Versionen, Abhängigkeiten, Tests, Pflegezustand — Popularität allein genügt **nicht** |
| **Kundenseiten** | Saubere Ausgabe, korrekte Inhalte/Links, funktionierende Abläufe, Auftragserfüllung, unabhängige QA gemäß [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe), [P4B.8](P4B-Skills.md#p4b8--qualitätssicherung-und-designkritik) und P7A.9 |

**Beispiel Kontaktformular:** Wiederverwendbare Technik übernimmt Eingabeprüfung, Spam-Schutz, sichere Projektzuordnung und Übergabe an den vorgesehenen Versandweg. Seite erhält vereinbarte Felder, Empfänger, Sprache und Rückmeldungen; Typografie, Farben, Texte, Anordnung, Animation und Interaktion **markenindividuell**. Empfänger und Projektgrenzen bleiben unter Backend-Kontrolle.

Die wiederverwendbare Technik berücksichtigt [P8.35](P8-Hosting-und-Domains.md#p835--kontaktanfragen-bei-zustellstörungen) bis [P8.48](P8-Hosting-und-Domains.md#p848--gesamtverbrauch-und-speichergrenzen). Empfängerfreigaben, Vorlagen und Anhangsgrenzen je Projekt und Formular prüfen. Das Aussehen bleibt projektspezifisch.

- Weitere Kandidaten je Auftrag: Einwilligungen, Statistik, technische SEO, Bildverarbeitung, Sprachwechsel, Karten, Kataloge — optional nur bei Bedarf/Freigabe; **keine** neuen Paketleistungen.
- [P4.1](P4-Website-Engine.md#p41--individuelle-erstellung-mit-vorgefertigten-funktionen) und [P4.3](P4-Website-Engine.md#p43--wirtschaftlichkeit-und-standardisierung) inkl. [P4.3.1](P4-Website-Engine.md#p431--komponenten-bibliothek-zurückgestellt) beibehalten: **keine** Pflicht-Komponentenbibliothek, **keine** Wiederverwendungsquote, **keine** Einheitslayouts. KI konzentriert sich auf individuelle Teile; geprüfte Logik nicht je Kunde neu erzeugen.
- Weniger Wiederholung, Token und Fehler sind Ziele; messbaren Vorteil erst in **P7B** beziffern. **Keine** neuen Schwellenwerte oder kostenpflichtigen Prüfwerkzeuge hier festlegen.

### P7A.10.4 · Wartbarkeit

**BESCHLOSSEN** · [DEC-P7A-10-004](../decisions/REGISTER.md#dec-p7a-10-004)

**Gemeinsame Technik zentral pflegen; Änderungen kontrolliert ausliefern.** Individuelle Gestaltung, Inhalte und kundenspezifische Einstellungen bei technischen Aktualisierungen **erhalten**.

1. Pro gemeinsamer Funktion eine nachvollziehbare **freigegebene Version**; bei Erstellung/Veröffentlichung festhalten, welche technischen Versionen und Einstellungen die Seite nutzt. Betroffene Projekte bei Fehlern auffindbar.
2. Änderungen vor Freigabe mit passenden Beispielen und Prüffällen testen. Größere/riskantere Änderungen schrittweise. Fehlerhafte Auslieferung anhalten und auf sicheren Stand zurücknehmen. **Keine** ungeprüfte Übernahme neuer Fremdversionen.
3. **Beispiel Spam-Schutz:** Backend-Korrektur nutzt möglichst allen betroffenen Formularen; muss ausgelieferter Code geändert werden → betroffene Seiten gezielt neu bauen, prüfen, veröffentlichen. KI entwirft dafür **keine** vollständigen Websites neu. **Keine** Garantie zentraler Sofortaktualisierung statisch ausgelieferter Dateien.
4. Frühere Kundenfassung nach [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) bei Wiederherstellung → neue rücknehmbare Version. Aktuelle Sicherheitsupdates, Anfragen, Berechtigungen und Vertragsdaten **erhalten**. Rücknahme einer technischen Änderung darf **keine** bekannte Sicherheitslücke reaktivieren. Ohne sicheren Rückweg → Funktion kontrolliert sperren und Fehler beheben.
5. Git und bestehenden Freigabeprozess nutzen. Skill-Versionen [P4B.11](P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten), Website-Versionen P4.12 und technische Sicherungen **getrennt**. Anbieterabhängige Logik dort bündeln, wo Austausch sinnvoll — **keine** zusätzliche Allzweck-Anbieterplattform.

Verteilung Backend vs. statische Seite, Infrastruktur, Schnittstellen und Dev-Abläufe bleibt späteren Planungspunkten vorbehalten. **Keine** neue Hostingentscheidung aus P7A.10.

---

## P7A.11 · Infrastruktur- und Betriebskosten

**BESCHLOSSEN** · **2026-12-29** · Vier Teilentscheidungen (**Variante C**) — **[DEC-P7A-11-001](../decisions/REGISTER.md#dec-p7a-11-001)** … **[DEC-P7A-11-004](../decisions/REGISTER.md#dec-p7a-11-004)**.

**Prüfrahmen:** Planungsentscheidungen und geplante Prüffälle (**PF-P7A-45**–**52**). Oberflächendetails (**P10**), konkrete Infrastruktur (**P8/P9**), reale Kostenmessungen (**P7B**) und Auslieferung bleiben **nicht** Teil dieses Stands.

### P7A.11.1 · Hybride Kostenerfassung und Wirtschaftlichkeitsanalyse

Bei Domains gelten die Deckungsrechnung aus [P8.11](P8-Hosting-und-Domains.md#p811--monatliche-website-miete-und-deckung-der-domainkosten-im-ersten-monat) und die Trennung von Guthabenbewegung und Verbrauch aus [P8.20](P8-Hosting-und-Domains.md#p820--bedarfsgerechte-guthabenüberwachung).

**BESCHLOSSEN** · [DEC-P7A-11-001](../decisions/REGISTER.md#dec-p7a-11-001)

Vom Unternehmen bis zur **einzelnen Website** nachvollziehbar: welche Produkte, Leistungen und Arbeitsschritte Kosten verursachen — einschließlich sichtbarer **KI-** und **Infrastruktur**anteile. Zwei Websites im selben Tarif können stark abweichen.

- Direkt zuordnen, soweit zuverlässig. Gemeinsame Fixkosten zentral. Nachvollziehbare Anteile per Messwert oder **gekennzeichnete Schätzung**; Grundlage und Zeitraum der Verteilung sichtbar; fehlende Zuordnungen erkennbar.
- Wirtschaftlichen Vorgang **genau einmal** zählen. Rechnung und Verteilung desselben Betrags = zwei Ansichten **eines** Aufwands. Gemeinsame Akquise bei mehreren Websites pro Kunde **einmal** zuordnen; erfolglose Akquise **separat**.
- [P2.3](P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge), [P2.10](P2-Pricebook.md#p210--wirtschaftlichkeit-und-wachstum), [P7.9](P7-Modelle-und-Kosten.md#p79--deckungsbeitrag) beibehalten. Akquise, Ersterstellung, laufende Direktkosten, Zusatzleistungen und gemeinsame Betriebskosten **getrennt**. Enthaltene Hostinganteile in Direktkosten **nicht** erneut abziehen. Zielmarge vor Akquise/Fixkosten behält Bedeutung; Deckungsbeitrag nach Umlagen **eindeutig benennen**. **Keine** Vollkostenrechnung, **keine** zusätzliche Finanzplattform.

**Planungsauftrag P10 — zwei Ansichten im Master Admin**

| Ansicht | Inhalt (Planung) |
| --- | --- |
| **Dashboard** | Tages-/Monats-/Jahresumsatz, MRR, aktive Websites, Neukunden, Kündigungen/Abwanderung, Akquisekosten und Abschlussquote, KI-, Infra- und Betriebskosten, Deckungsbeitrag, Marge, Auffälligkeiten |
| **Separate Seite „Wirtschaftlichkeit & Kosten“** | Zeitfilter, Vergleichszeiträume, Diagramme, Exporte; nach Kunde, Website, Tarif, Produkt, Zusatzleistung; Erlöse, monatliche/kumulierte Beiträge, Kostendeckung, Amortisation; Mehrfach-Websites einzeln und zusammen; Navigation Gesamt → Auftrag → Beleg |

Detailbereiche mindestens: Akquise (MIA, Vorschauen, erfolglose Anfragen); Erstellung (Recherche, Konzept, Bilder, Dev, QA, Korrekturen); KI-Verbrauch (Anbieter, Modell, Agent, Skill, Aufgabe); laufender Betrieb (Hosting, Domains, Speicher, Mail, Zahlungsgebühren, Änderungen, Support — Personal/manuell soweit belastbar oder geschätzt); gemeinsame Infrastruktur, Auslastung, interne Tests; **MAGICKS Insights** separat.

Kennzahlendefinitionen (Vorauszahlungen, Vergleichszeiträume, Abschlussquote) später mit **P10**, **P11**, **P13** abstimmen. **MRR, Umsatz und Zahlungseingang** trennen. **Keine** neue Abrechnungsregel aus P7A.11.

**Hochrechnung zurückgestellt:** Keine pauschale Prognose fester Website-Zahlen, keine erfundenen Durchschnittskosten. Erste Vergleichsmesswerte **P7B**; darauf **P13**-Szenarien; im Betrieb nachschärfen (Mittelwert, Median, Ausreißer). Bestehende Planwerte und P7B-Teststufen **unverändert**.

### P7A.11.2 · Kosten je KI-Aufruf

**BESCHLOSSEN** · [DEC-P7A-11-002](../decisions/REGISTER.md#dec-p7a-11-002)

**MAGICKS AI Gateway** erfasst jeden kostenrelevanten technischen Versuch inkl. kostenpflichtiger Fehlversuche, Wiederholungen und Korrekturen. Ein fachlicher Auftrag kann mehrere Versuche umfassen. Zusätzlich Kosten je erfolgreich abgeschlossener vergleichbarer Aufgabe gemäß [P7.10](P7-Modelle-und-Kosten.md#p710--modellüberwachung).

- Zuordnung soweit vorhanden: Interessent/Kunde, Website, Auftrag, Phase, Schritt, Agent, Skill, Modell/Version, Anbieter, Bezugsweg. Akquise vor Bestellung, interne Tests und Produktion **getrennt**.
- Zeitpunkt, Laufzeit, Status, Fehler, Abbruch, Korrektur/Wiederholung. Je nach Aufgabe Tokens (Ein/Aus, Cache, Reasoning), Bildzahl, Auflösung usw.; fehlende Messwerte **unbekannt**.
- Schätzung, Reservierung, Anbietermeldung, endgültige Abrechnung = Stände **eines** Vorgangs. Reservierung ≠ Verbrauch. Preisstand, FX, Gebühren nach [P7.19](P7-Modelle-und-Kosten.md#p719--einkaufspreise) und [P7A.9.20](#p7a920--einkaufspreise); Doppelmeldungen erhöhen Kosten **nicht**; Abweichungen sichtbar.
- [P0B.13](../foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung), [P6.16](P6-KI-Rollen.md), [P7.7](P7-Modelle-und-Kosten.md#p77--budgetverteilung)–[P7.10](P7-Modelle-und-Kosten.md#p710--modellüberwachung), [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit), **Audit 02**. Unklarer Ausgang offen bis Klärung; Ersatzausnahme **deaktiviert**. Reale interne Mehrkosten → keine doppelte Kundenbelastung, kein zusätzlicher Kontingentverbrauch für dieselbe Leistung.
- Für Kostenanalyse nur nötige Metadaten — **keine** Vollspeicherung von Prompts/Ausgaben für diese Auswertung. Einsicht/Maskierung/Aufbewahrung/Löschung unverändert. OpenRouter Marktstart; Einkaufsverzeichnis ≠ Kunden-Pricebook.

### P7A.11.3 · Verbrauch und Kosten je Werkzeug

**BESCHLOSSEN** · [DEC-P7A-11-003](../decisions/REGISTER.md#dec-p7a-11-003)

Mit wenigen aussagekräftigen Verbrauchsdaten starten; Details bei belegtem Bedarf. Keine sekundengenaue Vollabrechnung aller Prozesse zum Start. Gateway und bestehende Betriebsdaten nutzen.

| Werkzeug / Funktion | Messgrößen und Zuordnung |
| --- | --- |
| Playwright, Lighthouse | Anzahl und Dauer der Prüfungen je Auftrag |
| Sharp | Anzahl und Größe verarbeiteter Bilder |
| Umami | Ereignisse und Speicher, soweit zulässig/verfügbar |
| OpenSEO / DataForSEO | Eigener Ressourcenbedarf und berechnete Abfragen — Ersterstellung vs. Insights getrennt |
| Promptfoo, Test Studio | Testläufe; Modellkosten bereits über Gateway |
| Resend (bevorzugter Kandidat Plattformmails) | Versandmenge, Tarif, Mehrverbrauch — Kundenpostfächer und Formularversand **getrennt** |
| Website Developer | Anzahl/Dauer Dev-Aufträge; Laufzeit isolierter Umgebungen |

Tabelle **illustriert** Messung — **keine** Anbieter-, Beschaffungs- oder Testfreigabe. Mengen erklären Nutzung; Kosten aus Tarif, Beleg oder gekennzeichneter Umlage. Im Tarif enthaltene Einheit → keine Zusatz-Einzelgebühr. Ohne belastbare Grundlage → zentral ausweisen. **Keine** zweite Zählung derselben KI-Abfrage über das Werkzeug.

### P7A.11.4 · Technisch und wirtschaftlich begründeter Ausbau

**BESCHLOSSEN** · [DEC-P7A-11-004](../decisions/REGISTER.md#dec-p7a-11-004)

Kapazitätsentscheidungen: CPU, RAM, Speicher, Warteschlangen, Erstellungsdauer, Antwortzeiten, Fehlerraten, Betriebskosten, absehbares Wachstum. **Nicht** allein aktive Website-Zahl oder einzelne Lastspitze.

1. Engpass, Verlauf, Auswirkungen verständlich; vorhandene Ressourcen und Optimierung zuerst.
2. Wirkt Kapazität sinnvoll → Empfehlung im Master Admin mit erwarteter Wirkung und geschätzten Mehrkosten; Unbekanntes offen (z. B. zweiter Dev-Slot, Auslagerung Erstellung/Tests).
3. **Jede Kapazitätserweiterung erfordert ausdrückliche Owner-Freigabe.** Keine Auto-Buchung, Tarifänderung oder Budgeterhöhung; keine eigenmächtige Qualitätsabsenkung. Budgetsperren bleiben.
4. Live-Websites vor Auswirkungen von Erstellung/Tests schützen; einfache Überwachung und Empfehlungen; keine komplexe Vorrat-Infrastruktur, **keine** neuen numerischen Schwellenwerte.

Für MAGICKS sind ein eigener Hostinger-VPS und ein Entwicklungsslot zum Start vorgesehen ([P8.1](P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), [P8.2](P8-Hosting-und-Domains.md#p82--gemeinsamer-webserver-mit-getrennten-kundenprojekten)). Der bestehende SYNQDRIVE-Server bleibt ausgeschlossen. Die Nachweise für Topologie, Last und Isolation gemäß [P7A.9.22](#p7a922--isolierte-arbeitsumgebung-des-website-developers) stehen vor einer Betriebsfreigabe aus.

Für die Betriebsprüfungen nach [P8.58](P8-Hosting-und-Domains.md#p858--leichtgewichtige-überwachung-und-ereignisbasierte-prüfungen) zunächst höchstens eine ressourcenintensive Hintergrundprüfung gleichzeitig als Planwert vorsehen. Im Zusammenspiel mit der Erstellung Last und Isolation vorab nachweisen. Zusätzliche Aufträge laufen über [P7A.9.2](#p7a92--warteschlange-und-wiederanlauf). Playwright, Lighthouse und Lychee gezielt einsetzen. Den Live-Betrieb schützen, nachrangige Aufgaben bei Bedarf verschieben und die Pflicht-QA vor jeder Freigabe erhalten.


## P7A.12 · Fähigkeiten den Rollen und Playbooks zuordnen

**BESCHLOSSEN** · **2026-12-29** · Sechs Teilentscheidungen (**Variante C**) — **[DEC-P7A-12-001](../decisions/REGISTER.md#dec-p7a-12-001)** … **[DEC-P7A-12-006](../decisions/REGISTER.md#dec-p7a-12-006)**.

**Prüfrahmen:** Planungsentscheidungen und geplante Prüffälle (**PF-P7A-53**–**66**). Die **Playbook-Leseansicht** im AI Center ist ausdrücklicher Bestandteil von P7A.12.6. Oberflächendetails (**P10**), konkrete Integration (**P7A.13**), Benchmarks (**P7B**) und Produktivauslieferung bleiben **nicht** Teil dieses Stands.

**Vier feste fachliche KI-Rollen** ([P6.1](P6-KI-Rollen.md#p61--organisation)) bleiben. Die **Content-Funktion** ist verbindlich; ob daraus eine fünfte Rolle wird, bleibt bis P7B offen ([OQ-24](../OPEN-QUESTIONS.md), [P6.7](P6-KI-Rollen.md#p67--content-fähigkeiten-und-content-brief)). Das **Backend** koordiniert Playbooks — **kein** zusätzlicher KI-Projektmanager. Cursor/Entwicklungswerkzeuge bleiben von produktiven Kundenaufträgen getrennt ([P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration)).

**Zuordnung nach Bedarf:** Pro Rolle Grundkompetenz, aufgabenbezogene Fähigkeiten und Spezialwissen unterscheiden. Zunächst Kurzbeschreibung, dann nur erforderliche zulässige Inhalte ([P6.19](P6-KI-Rollen.md#p619--bedarfsgerechte-skill-auswahl)). Ein Skill verleiht **keine** Berechtigung. Die **15 Fachgebiete** aus [P4B.2](P4B-Skills.md#p4b2--fähigkeiten-skill-katalog) bleiben. In der Darstellung Skills, technische Werkzeuge, Datenquellen, Modellklassen und Freigaberechte trennen.

**Bewertungsstand:** Verantwortungen sind beschlossen; externe Hilfen sind Kandidaten oder bevorzugte Ausgangskonfigurationen gemäß [P7A.9](#p7a9--rahmen-variante-c-schlank). Prüf- und Lizenzvorbehalte gelten. Modellklassen beschreiben Eignung je Aufgabe; endgültige Modellzuordnung und Mehrwert zusätzlicher Aufrufe → **P7B**. [P7.1](P7-Modelle-und-Kosten.md), [P7.4](P7-Modelle-und-Kosten.md)–[P7.6](P7-Modelle-und-Kosten.md), [P7A.9.19](#p7a919--ki-aufrufe-und-kontrollierte-ersatzwege)–[21](#p7a921--test-studio-und-betriebsdaten) und **Audit 02/03** bleiben maßgeblich. **Keine** produktive Installation aus dieser Planung.

### P7A.12.1 · MIA

**BESCHLOSSEN** · **erweiterte Variante C** · [DEC-P7A-12-001](../decisions/REGISTER.md#dec-p7a-12-001)

MIA ist Verkäuferin, Beraterin und erster persönlicher Eindruck ([P6.2](P6-KI-Rollen.md#p62--mia-als-zentrale-ansprechpartnerin)). Zuhören, professionell argumentieren, Vor- und Nachteile erklären, bei Bedarf respektvoll widersprechen und kreative Alternativen anbieten. Verkauf bedarfsorientiert ([P6.5](P6-KI-Rollen.md#p65--bedarfsorientierter-vertrieb)). Günstigere passende Angebote berücksichtigen. Keine erfundenen Versprechen.

- **Grundkompetenz:** Gesprächsführung, Bedarf, Einwandbehandlung, Produktwissen, Sprachen, MAGICKS-Regeln. Preise, Aktionen und Kontingente aus Backend und gültigem Pricebook.
- **Je Aufgabe:** Beratung zu Gestaltung und Markenwirkung, Paketvergleich, Wünsche, Onboarding, Support, Vertragsinformationen. Aus Taste/Marketing nur freigegebene Inhalte für Beratung, Zielgruppe, Wirkung und Verkaufspsychologie — **keine** volle Design-/Entwicklungsanleitung pro Unterhaltung.
- **Besonderer Bedarf:** Branche, komplexe Einwände, Reklamationen, umfangreiche Änderungen. Research Brief nutzen; gezielte Rückfragen; Recherche/Kreativität beim Art Director; Backend vermittelt gezielte Fachfragen.
- **Übergabe:** Bestätigte Fakten, verbindliche Wünsche, offene Fragen und unverbindliche MIA-Ideen unterscheidbar ([P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben)). Designvorschlag bindet Art Director erst nach Kundenbestätigung als Vorgabe.
- **Modellklassen (Planung):** Einfache Auskünfte regelbasiert/Economy; normale Beratung Standard; anspruchsvolle kreative Beratung starkes Modell; komplexe Argumentation/Einwände bei Bedarf Premium. **P7B** vergleicht identische Gespräche mit unterschiedlichen Modellklassen und mit/ohne relevante Skills (Richtigkeit, Verständlichkeit, Einwandbehandlung, Kreativität, Abschlussorientierung, Dauer, Kosten). **Kein** Testauftrag aus diesem PR.
- **Stilberatung vor Bilderstellung:** MIA bietet sie an. Kunden wählen freiwillig. Bestätigte Angaben bleiben im Briefing und Designprofil erhalten ([P7A.14.5](#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung), [P3.5](P3-Kundenreise.md#p35--designwünsche-und-referenzen)).

### P7A.12.2 · Art Director

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-12-002](../decisions/REGISTER.md#dec-p7a-12-002)

Gemeinsamer **Research Brief** und Strategie pro Projekt. Verantwortung: Recherche, Positionierung, Content Brief, gestalterische Leitung, Bildanweisungen. **Drei eigenständige Leitideen** je in **getrenntem kreativen Arbeitskontext** zu eigenem Creative Brief — gemeinsame Fakten, Markenregeln, Seitenstruktur und Ziele konsistent; Recherche **einmal** je Zweck; **keine** drei Dauerrollen.

Die bestätigten Grenzen aus der [Stilberatung](#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung) gelten für alle drei Arbeitskontexte. Der Art Director ordnet eine gewünschte Stilprobe genau einem Creative Brief zu.

- Taste 2.6 bevorzugter Ausgang; Branding, UI/UX, Typografie, Bildsprache, Komposition als Kern; Marketing Skills, Recherche, imagegen-skills, Motion gezielt; native Suche und GPT Researcher gemäß [P7A.9.4](#p7a94--recherche-und-webseiteninhalte); **keine** routinemäßige kostenpflichtige SEO-Abfrage in der Vorschau.
- [P4.2](P4-Website-Engine.md#p42--stilwahl-und-bildkonzepte), [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39): Classic, Creative, Signature, „Überrasch mich“ als Stilwahl; drei Richtungen begründen **keine** festen Branchenvorlagen. Drei Startseitenentwürfe; **keine** vierte Gratisvariante; **keine** Programmierung vor Auswahl, verbindlicher Bestellung und Zahlungsmittelprüfung.
- Strategie/Kreativ/Bildanweisungen: Premium bevorzugt; Bildproduktion Spezialmodelle; Routine bedarfsgerecht; unabhängige QA prüft Eigenständigkeit der drei Entwürfe. **P7B** vergleicht gemeinsame und getrennte Ausarbeitung unter gleichen Bedingungen (Qualität, Zeit, Kontextverbrauch, Gesamtkosten). Bestehender T1–T4-Vergleich bleibt.

### P7A.12.3 · Content-Funktion

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-12-003](../decisions/REGISTER.md#dec-p7a-12-003)

Bestätigte Faktenbasis; je Richtung passende Headlines, Leistungsbeschreibungen, Tonalität, Textlängen, CTAs, Erzählweise. Vorschau: überzeugende Startseitentexte. Vollproduktion aller vereinbarten Seiten **erst** nach Wahl, Bestellung und Zahlungsmittelprüfung — **keine** dreifache Vollproduktion.

- MIA sammelt Fakten; Art Director verantwortet Content Brief; Content-Funktion formuliert/optimiert. MAGICKS/Taste Copy, Marketing Skills gezielt; **keine** erfundenen Bewertungen, Referenzen, Zertifikate, Jahre oder Leistungsversprechen.
- Vor finalen Texten: enthaltene SEO-/GEO-Recherche nach [P7A.9.11](#p7a911--seo-geo-ersterstellung-und-insights); OpenSEO/DataForSEO gemäß Planungsstand; Ergebnisse wiederverwenden.
- Übersetzung, Sprachprüfung, unabhängige KI-Gegenprüfung, visuelle Kontrolle nach [P7A.9.18](#p7a918--sprachdateien-und-übersetzungsqualität): max. zwei automatische Korrekturrunden, Sperren, menschliche Freigaben unverändert.
- **P7B:** mit vs. ohne eigene Content-Rolle (Qualität, Lokalisierung, SEO/GEO, Nacharbeit, Dauer, Token, Gesamtkosten).

### P7A.12.4 · Website Developer

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-12-004](../decisions/REGISTER.md#dec-p7a-12-004)

Eingang: gewählter Entwurf, Creative Brief, Designprofil, freigegebene Inhalte, technische Vorgaben. Art Director hält Gestaltungsprinzipien für weitere Seiten im Brief fest. Developer gestaltet reguläre Unterseiten eigenständig mit gleicher Qualität und Markenidentität; eigene Komposition/Interaktion je Seite zulässig; **keine** routinemäßige Bildvorlage je Unterseite.

- Bei besonderem Gestaltungsbedarf oder großen Abweichungen Art Director gezielt; individueller Entwurf im Auftrag möglich (z. B. Fahrzeugflotte); normales Kontaktformular mit bewährter Technik ohne Extra-Entwurf.
- Development, responsive, Taste, Motion/Interaktion, technische SEO, Sprachen, Barrierefreiheit, Performance, Selbstprüfung zuordnen. Libraries.dev nur bei geprüftem Bedarf; technische Grundfunktionen versioniert; individuelle Gestaltung erhalten.
- Fehlende Produktionsmotive über befugte Bildfunktion; Materialpriorität, Sharp/SVGO, Budget, Weg gemäß [P7A.9.7](#p7a97--bildproduktion-und-aufbereitung); keine neue Vorschau-Serie; isolierte Erstellung [P7A.9.22](#p7a922--isolierte-arbeitsumgebung-des-website-developers); technische Referenzen im Technical Brief.
- Premium für anspruchsvolle Erstumsetzung, komplexe Unterseiten, Animationen, schwierige Fehler; Standard für Einfaches; strukturierte Änderungen möglichst regelbasiert. Selbstprüfung ersetzt unabhängige QA **nicht**; **keine** eigene Live-Freigabe.

### P7A.12.5 · Unabhängige Qualitätssicherung

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-12-005](../decisions/REGISTER.md#dec-p7a-12-005)

Bewertung des **tatsächlichen** Ergebnisses unabhängig anhand Auftrag, bestätigter Angaben, Briefs und Bilder. Automatisierung zuerst, visuelle/fachliche KI ergänzend. Vor Auswahl: Eigenständigkeit der Entwürfe; danach: Treue zur gewählten Idee und Benutzbarkeit betroffener Seiten. **Keine** Vereinheitlichung aus Geschmacksgründen.

- Technik passend zuordnen: Playwright, Pixelmatch, Lychee, Nu Html Checker, Lighthouse, axe-core; Impeccable, Vercel Web Design Guidelines, Claude SEO gemäß [P7A.9](#p7a9--rahmen-variante-c-schlank) gezielt; Sprachprüfung [P7A.9.18](#p7a918--sprachdateien-und-übersetzungsqualität). Liste ≠ Pflicht jedes Werkzeugs bei jeder Änderung.
- Visuelle Prüfungen mit Bildverständnis; komplexe Bewertungen leistungsfähige Modelle; bei Erstumsetzung/individueller Entwicklung gemäß [P7.16](P7-Modelle-und-Kosten.md#p716--unabhängige-qa) ein anderes geeignetes Modell **bevorzugen**; kein zweiter Anbieter vorgeschrieben.
- Befunde mit Fundstelle, Zustand, Auswirkung, Schwere, erwarteter Abhilfe; QA meldet/sperrt; ändert Website, Budgets und Veröffentlichung **nicht**.
- Backend bündelt Befunde nach Zuständigkeit: Technik/Layout → Developer; grundlegende Gestaltung → Art Director + Developer; Texte/Übersetzung → Content; Bilder je Ursache → Art Director/Bildfunktion; unklare Kundenangaben → MIA. Kritische Befunde sperren Freigabe und eskalieren zuständig.
- Nacharbeit auf betroffene Bereiche; indirekt beeinflusste Abläufe erneut prüfen. [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe), [P4B.9](P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation), [P6.9](P6-KI-Rollen.md#p69--unabhängige-qa) unverändert. Keine Umgehung durch Teilaufträge; keine zusätzliche Kundenbelastung für MAGICKS-Fehler.

### P7A.12.6 · Backend, Playbooks und Einsicht im Master Admin

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-12-006](../decisions/REGISTER.md#dec-p7a-12-006)

Übergeordnete Playbooks kombinieren wiederverwendbare Schritte ([P4B.6](P4B-Skills.md#p4b6--playbooks-und-arbeitsabläufe)). Backend führt verbindlichen Auftragsstand. Pro Schritt: Zuständigkeit, zulässige Skills/Daten, Modelloptionen, Kostenprüfung/Reservierung, Voraussetzungen, Reihenfolge, Wiederverwendung, mögliche Parallelität, Prüfungen, Freigaben, Stopp, Eskalation. Nur unabhängige Schritte parallel. Rollen liefern Ergebnisse und dürfen nächste Schritte **empfehlen** — **keine** freie Erweiterung von Rollen, Aufträgen oder Budgets.

[P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben)–[P6.16](P6-KI-Rollen.md#p616--internes-ai-gateway), [P7A.9.1](#p7a91--auftragssteuerung-audit-01)–[2](#p7a92--warteschlange-und-wiederanlauf) bleiben maßgeblich. Erneute Zustellung ohne zweite Wirkung. Ungeklärte kostenpflichtige Ausgänge gesperrt; Audit-02-Ausnahme deaktiviert. Kundenentscheidungen ohne laufende KI-Kosten abwartbar. Rechte, Status, Fristen, Kontingente, Preise aus Backend. Produktive KI nur über **MAGICKS AI Gateway**.

**Owner-Beschluss — Einsicht im AI Center (geplant, P10-Detail offen):**

Im **AI Center** ([P4B.14](P4B-Skills.md#p4b14--ai-center-im-master-admin)) soll der berechtigte Master Admin **ohne konkreten Kundenauftrag** das **aktuell produktiv eingesetzte Playbook in voller fachlicher Tiefe** einsehen und für **einen einzelnen Auftrag** nachvollziehen, welche Fassung und Schritte tatsächlich liefen — beide Perspektiven leicht verknüpft. Konkretisiert [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P4B.11](P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten), [P4B.14](P4B-Skills.md#p4b14--ai-center-im-master-admin), [P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben). Sieben fachliche Seiten bleiben; Navigation/Gestaltung → **P10**.

| Bereich AI Center | Frage | Erforderliche Angaben |
| --- | --- | --- |
| **KI-Teams & Agenten → Playbooks** | Wie arbeitet MAGICKS aktuell bei dieser Auftragsart? | Name, Zweck, Einsatzbereich, Auslöser, produktive Version, Versionshistorie, Rollen, vollständiger Ablauf inkl. Bedingungen, Alternativen, parallele Zweige, Rücksprünge, Abbruch |
| **Aufklappbarer Schritt** | Wer macht was, womit, unter welchen Bedingungen? | Zweck, Verantwortliche/Mitwirkende, Fähigkeit (Alltagssprache), Skills/Versionen, Pflicht/Bedarf, Werkzeuge, Modelloptionen/regelbasiert, Daten/Briefs, Rechte, Voraussetzungen, Budget, Ergebnisse, Empfänger, QA, Freigabe |
| **Aufträge → Details** | Was passierte in diesem Auftrag? | Playbook-Version, chronologischer Verlauf, aktueller Schritt/Zuständigkeit, tatsächlich genutzte Skills, Werkzeuge und Modelle mit verfügbaren Versionen, freigegebene Übergaben und Ergebnisse, Dauer, Token, Kostenstatus, QA, Korrekturen, nächste Aktion |
| **Bei Abweichungen** | Warum Warten oder Überspringen? | Nachvollziehbarer Grund (Wiederverwendung, fehlende Bestätigung, Budget, QA-Sperre); erledigt/laufend/ausstehend/übersprungen/blockiert unterscheidbar |

**Versionen:** Anzeige = produktiver Stand; Git-Entwurf/offener PR **nicht** als aktiv. Ältere Aufträge behalten tatsächliche Versionen. Zulässige Fähigkeit ≠ Nachweis der Nutzung. Ohne produktive Version Zustand klar benennen. Keine fingierten Auftragsdaten.

**Berechtigungen:** Fachdefinition, Rollenzuordnung, Skills, Prioritäten, Prompts, Regeln **lesbar** wie [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration) — Änderungen nur Cursor/Git/PR. Betriebssteuerung [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P6.19.1](P6-KI-Rollen.md#p6191--administrative-grenzen) bleibt. Kein zweiter Editor. MFA, Audit, Maskierung, Mandantentrennung, Aufbewahrung; keine Schlüssel/Geheimnisse/unzulässigen Kundendaten/internen Modellgedanken. Kostenansicht ohne zweiten Rohdatenbestand ([P7A.11](#p7a11--infrastruktur--und-betriebskosten)).

**Beispieltiefe Schritt „Designstrategie“:** Art Director nutzt Research Brief, Kundenwünsche, Designprofil für drei eigenständige Richtungen; sichtbare Fähigkeiten Branding/Typografie/Komposition; zulässige Hilfen; Voraussetzungen; Übergabe an Content/Bildproduktion. Im Auftrag zusätzlich: wiederverwendete Recherche, tatsächliche Hilfen, ausstehende Prüfung vor Präsentation. Ohne Ausführung nur vorgesehener Ablauf.

#### Beispielplaybook „Website erstellen“ (Dokumentation / spätere Leseansicht)

Fachliche Schritte — keine feste Zahl von KI-Aufrufen. Bedingungen der Fachkapitel gelten auch in der Kurzansicht.

| Nr. | Schritt | Verantwortung | Fähigkeiten, Ergebnis und Bedingung |
| --- | --- | --- | --- |
| 1 | Kundenberatung | MIA | Bedarf, Ziele, Beratung, gültige Angebote. Formular, E-Mail, transkribierte Nachricht ([P3.3](P3-Kundenreise.md#p33--mia-als-ki-beraterin), Audit 04). |
| 2 | Informationen aufnehmen | MIA | Unternehmensdaten, Zielgruppe, Medien, Designwünsche, offene Fragen strukturiert übergeben. |
| 3 | Zulässigkeit prüfen | Backend | Registrierung, E-Mail-Verifizierung, Schutzprüfungen, vorläufige Zuordnung; Firmenprüfung mit Schritt 4; Gründerregel. |
| 4 | Unternehmensrecherche | Art Director | Gemeinsamer Research Brief; MIA klärt Widersprüche; Backend prüft vor kostenloser Bildgenerierung. |
| 5 | Designstrategie | Art Director | Struktur/Nutzung/CTAs nach [P4.6](P4-Website-Engine.md#p46--struktur-vor-bildentwürfen) vorab; drei Leitideen, getrennte Creative Briefs, gemeinsame Faktenbasis. |
| 6 | Vorschautexte | Content-Funktion | Kreative Ansprache je Richtung auf Content Brief. |
| 7 | Bildentwürfe | Art Director, Bildfunktion | Nach Freigabe/Budget drei Startseitenentwürfe; keine Unterseitenprogrammierung in Akquise. |
| 8 | Entwürfe prüfen | Unabhängige QA | Unterschiede, Qualität, Passung; freigabefähiger Stand vor Kundensichtung. |
| 9 | Auswahl und Bestellung | Kunde, MIA, Backend | Auswahl, verbindliche Bestellung und Prüfung des hinterlegten Zahlungsmittels vor der Programmierung; keine vorzeitige Website-Miete. |
| 10 | SEO-Recherche | Art Director, Backend | Vor finaler Struktur/Texte Keyword-/Wettbewerbsanalyse; Wiederverwendung je Zweck. |
| 11 | Vollständige Inhalte | Content-Funktion | Gewählte Richtung, Seiten, Übersetzungen gemäß Auftrag. |
| 12 | Programmierung | Website Developer | Isolierte Umsetzung, interaktive Startseite, Korrekturen/Unterseiten [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39), [P5.6](P5-Aenderungen.md#p56--korrekturen-nach-bestellung-bis-erstveröffentlichung); Art Director bei Bedarf; Selbstprüfung. |
| 13 | Ergebnis prüfen | Unabhängige QA | Technisch, visuell, fachlich auf relevanten Viewports. |
| 14 | Korrekturen bei Bedarf | Backend, Fachrollen | Befunde bündeln, gezielt beheben, Prüfungen wiederholen; keine Freigabe bei Blockern. |
| 15 | Kundenfreigabe | Kunde, MIA, Backend | Freigabemodus und gültige Fassung prüfen. Standard ist die manuelle Kundenfreigabe. Automatische Veröffentlichung nur nach bestandener QA und bei ausdrücklicher Kundenwahl gemäß [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe). |
| 16 | Veröffentlichung und Übergabe | Backend, MIA | Stand sichern, veröffentlichen, Erreichbarkeit, HTTPS und Funktionen prüfen. Bei kritischen Fehlern nach [P3.12](P3-Kundenreise.md#p312--veröffentlichung-und-übergabe) verfahren und erneut prüfen. Nur die erste erfolgreiche Veröffentlichung auf der Kundendomain startet die Miete einmalig. Fehlversuche und spätere Updates lösen keinen Mietbeginn aus. MIA übergibt das Ergebnis. |

**Kürzerer Ablauf (Beispiel):** Fahrzeug in bestehenden Katalog — nur nötige Schritte: Berechtigung/Paket/Kontingent, Daten/Bilder, betroffene Bereiche, QA/Freigabe, Veröffentlichung. Strukturierte Eingaben können **ohne** kostenpflichtigen KI-Aufruf auskommen; Kontingent nach [P5](P5-Aenderungen.md). QA, Versionsschutz, Freigaben bleiben.


## P7A.13 · Übernahme- und Integrationsstrategie

**BESCHLOSSEN** · **2026-12-29** · Sechs Teilentscheidungen (**Variante C**) — **[DEC-P7A-13-001](../decisions/REGISTER.md#dec-p7a-13-001)** … **[DEC-P7A-13-006](../decisions/REGISTER.md#dec-p7a-13-006)**.

**Prüfrahmen:** Planungsentscheidungen und geplante Prüffälle (**PF-P7A-67**–**80**). Die Inventar-Einordnung (P7A.13.6) zeigt **wie** Beschlüsse auf Werkzeuge angewendet werden können — **nicht** technische Eignung, Tests oder produktive Freigabe (**P7A.14**, **P7B**). [P7A.12.6](#p7a126--backend-playbooks-und-einsicht-im-master-admin) (16 Schritte, Katalogbeispiel) bleibt maßgeblich.

### P7A.13.1 · Wissens- und Kreativskills

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-001](../decisions/REGISTER.md#dec-p7a-13-001)

Gemeinsame, geprüfte, eindeutig versionierte **Originalgrundlage** für geeignete externe Skills; MAGICKS-Vorgaben und Inhaltsauswahl je Rolle **getrennt**. Neue Originalversion später vergleichbar — **keine** fünf getrennten Kopien. Zusammenspiel neuer Fassung mit MAGICKS-Vorgaben **vor** Wechsel prüfen.

Beispiel Taste ([P7A.9.6](#p7a96--leitidee-und-gestaltungsstil), [P7A.12](#p7a12--fähigkeiten-den-rollen-und-playbooks-zuordnen), [P6.19](P6-KI-Rollen.md#p619--bedarfsgerechte-skill-auswahl)): freigegebene Grundlage liefert je Aufgabe unterschiedliche Ausschnitte.

| Zuständigkeit | Bedarf |
| --- | --- |
| MIA | Designberatung, Farb-/Markenwirkung, verständliche Kundenargumente |
| Art Director | Leitidee, Komposition, Typografie, Bildsprache, Kreativmethoden |
| Content-Funktion | Copy, Wirkung, Textlängen, visuelle Hierarchie |
| Website Developer | Umsetzung der Richtung, Responsive, passende Animationen |
| Unabhängige QA | Designkritik, Konsistenz, Qualität zu freigegebenen Zielen |

Kurzbeschreibung zuerst, dann nur erforderliche zulässige Inhalte. Skill verleiht **keine** Rechte; Grenzen aus [P7A.12](#p7a12--fähigkeiten-den-rollen-und-playbooks-zuordnen). Taste **2.6** bevorzugter Ausgang mit fünf MAGICKS-Vorgaben und T1–T4-Vergleich. [OQ-24](../OPEN-QUESTIONS.md) (fünfte Rolle) offen.

[P4B.3](P4B-Skills.md#p4b3--externe-skills), [P4B.4](P4B-Skills.md#p4b4--eigene-und-erweiterte-skills) gelten. Original möglichst unverändert prüfen; Native/Extended/Custom je Aufgabe; eigene Ergänzungen erfordern keinen eigenen Fork. Geringerer Pflegeaufwand und Tokenverbrauch bleiben bis zum Nachweis Ziele. **Keine** pauschale Anpassungspflicht. Herkunft, Version, Lizenz, Nutzung, Sicherheit, Datenschutz, Qualität, Wirtschaftlichkeit am Einsatz prüfen. **Kein** Abruf/Kopie externer Inhalte in diesem PR.

### P7A.13.2 · Technische Werkzeuge

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-002](../decisions/REGISTER.md#dec-p7a-13-002)

Integrationsweg nach Aufgabe, Ressourcenverbrauch und Risiko. Bibliothek kann in isoliertem Prozess laufen — Einbindung und Schutzbedarf sind **getrennte** Fragen. Beispiele konkretisieren Planung, **keine** Installationsfreigabe.

| Beispiel | Vorgesehener Einsatz | Grenze |
| --- | --- | --- |
| Sharp, SVGO | Bildaufbereitung als Bibliotheken im Hintergrundprozess | Nur benötigte Dateien/Ressourcen; ungeeignete Eingaben abfangen |
| Pixelmatch | Vergleich kontrollierter Bilder | Visuelle QA beurteilt Absicht und Auswirkung |
| Playwright | Isolierte Browserumgebung für Nutzerwege und gerenderte Seiten | Unabhängige Prüfung der Fassung in frischer Umgebung |
| Lighthouse | Isolierte Labormessungen | Live-Betrieb schützen; Messumgebung nachvollziehbar |
| GPT Researcher | Nur bei nachgewiesenem Bedarf isoliert für komplexe Recherche | Zugriff, Quellen, Modellwege, Budget unter MAGICKS-Kontrolle |
| OpenRouter | Einzige externe Modellanbindung zum Marktstart über MAGICKS AI Gateway | Keine zweite Gateway-Schicht; keine verdeckten Wiederholungen ([P7A.9.19](#p7a919--ki-aufrufe-und-kontrollierte-ersatzwege)) |
| DataForSEO | Kontrollierte Fach-API für freigegebene Suchdaten | Datenkauf/Wiederverwendung je Zweck [P7A.9.11](#p7a911--seo-geo-ersterstellung-und-insights) |

Seltene Aufgaben bei Bedarf starten und beenden — **kein** Server je Werkzeug. Dauerhafte Dienste (z. B. Statistik) nach Fachkonzept. Master Admin: Aufwand/Kosten [P7A.11](#p7a11--infrastruktur--und-betriebskosten). Dieselbe KI-Anfrage **einmal** zählen.

Bevorzugt eigener MAGICKS-VPS (Hostinger) unter Vorbehalt Last/Isolation; ein Dev-Slot Startplanwert; [P7A.9.22](#p7a922--isolierte-arbeitsumgebung-des-website-developers) inkl. DB-Verbot für erzeugten Code, unabhängige QA in frischer Umgebung und Vorschau auf einem vom Portal getrennten Web-Ursprung. SYNQDRIVE bleibt ausgeschlossen. Dieser Beschluss gibt den gemeinsamen Betrieb mit Produktivlasten nicht frei. Die Entscheidung bleibt bis zum Last- und Isolationsnachweis offen. Auslagerung bei Bedarf; Kapazität nur mit Owner-Freigabe. Hosting/Architektur → **P8**, **P9**, **P14**.

### P7A.13.3 · Austauschbare Funktionen

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-003](../decisions/REGISTER.md#dec-p7a-13-003)

Playbook beschreibt fachliche Aufgabe und erwartetes Ergebnis; Backend bindet zugelassenes Werkzeug über **schlanke**, funktionsbezogene Schnittstelle; anbieterspezifische Details dort bündeln. Bei Wechsel Rollen/Playbooks weitgehend unverändert; neue Schnittstellen nur bei Nutzen — **keine** universelle Integrationsplattform.

- **Recherche:** Art Director klärt Frage für Research Brief; Eingaben Frage, Quellen, Kontext, Grenzen; erwartet belegte Angaben, Quellen/Zeitpunkt, Unsicherheiten/Widersprüche; native Suche und GPT Researcher Vergleichsgegenstand.
- Weitere Beispiele: Sharp (Bildaufbereitung), Pixelmatch, Playwright, DataForSEO, Bilderzeugung über freigegebenes Modell am Gateway — passende Ein-/Ausgaben, erkennbare Fehler/ungeklärte Ergebnisse.
- Vor Austausch: fachliche Gleichwertigkeit, Rechte, Datenwege, Qualität, Kosten, Kompatibilität — Format allein genügt **nicht**. Budget, Reservierung, Kontingent, Freigabe beim Backend.
- AI Center: vorgesehene produktive Zuordnung **und** tatsächlich genutztes Werkzeug je Auftrag mit Versionskennung ([P7A.12.6](#p7a126--backend-playbooks-und-einsicht-im-master-admin)). Konfiguration ≠ Nutzungsnachweis.

### P7A.13.4 · Updates und Versionswechsel

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-004](../decisions/REGISTER.md#dec-p7a-13-004)

| Situation | Beschluss |
| --- | --- |
| Neuer Auftrag | Aktuell freigegebene, passende Version — bekanntes Update/offener PR **genügt nicht** |
| Laufender Auftrag | Grundsätzlich bisherige Fassung bis Fertigstellung (auch nach Unterbrechung); erforderlicher Wechsel kontrolliert, Ergebnisse/Freigaben neu bewerten, dokumentieren |
| Veröffentlichte Website | Skill-Update **keine** automatische Neuerstellung/Umgestaltung/Veröffentlichung; technische Wartung/Sicherheit [P7A.10.4](#p7a104--wartbarkeit) möglich |
| Spätere Kundenänderung | Aktuelle kompatible Skills; gewählte Richtung, Designprofil, bestätigte Wünsche maßgeblich |
| Kritisches Sicherheitsproblem | Version sperren; nur geprüfter Ersatz oder Pause/Eskalation — **kein** Rücksprung auf unsichere Version |

**Geplant — Master Admin → AI Center:** aktive Fassung; bekannte Updates mit Unterschieden; Test-/Qualitätsvergleiche; betroffene laufende Aufträge; Historie; sichere Rückkehr; fehlende Nachweise offen. Verknüpfung KI-Teams, Aufträge, Test Studio, Qualität, Aktivitätsprotokoll. Sieben Seiten und 16-Schritt-Versionsbezug bleiben; UI → **P10**.

Änderungen geschützter Inhalte nur Cursor/Git/PR ([P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration), [P4B.11](P4B-Skills.md#p4b11--versionierung-der-ki-fähigkeiten)). Keine ungeprüfte Fremdversion, kein Auto-Aktivieren des Testsiegers, kein zweiter Editor. Historische Zuordnungen/Kosten/Ergebnisse bleiben der damaligen Ausführung. Update-Ermittlung begründet **keinen** neuen Abrufdienst.

### P7A.13.5 · Ausfall und Wiederaufnahme

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-005](../decisions/REGISTER.md#dec-p7a-13-005)

Auswirkung, Abhängigkeiten und Pflichtcharakter steuern Reaktion. Gültige Ergebnisse bleiben; unabhängige Schritte dürfen im erlaubten Umfang weiterlaufen. Wiederaufnahme ab letztem gültigen Stand: Auftrag, Fassung, Mandant, Rechte, Sperren, Wege, Budget, Zeitfenster, erzielte Wirkung erneut prüfen; nur betroffene Schritte und Folgeprüfungen wiederholen.

| Störung | Verhalten |
| --- | --- |
| GPT Researcher aus | Freigegebene Alternative nur bei Belegqualität und geklärtem Vorversuch; sonst Frage sichtbar, abhängige Schritte anhalten |
| Bildoptimierung aus | Aufbereitung zurückstellen; Unabhängiges fortsetzen; vor Auslieferung nachholen |
| Zusätzlicher Design-Skill fehlt | Nur bei erfüllbaren Qualitätsanforderungen; Auslassung begründen |
| Pflicht-Browserprüfung scheitert/aus | Veröffentlichung blockieren bis Nachweis für Fassung |
| Kritische Übersetzungsprüfung aus | Sprachfassung und abhängige Freigaben sperren; [P7A.9.18](#p7a918--sprachdateien-und-übersetzungsqualität) (höchstens zwei automatische Korrekturrunden, erforderliche menschliche Freigaben). Keine eigenmächtige Teilveröffentlichung. |
| Bildmodell aus | Ersatzregeln MAGICKS AI Gateway; OpenRouter-Totalausfall → KI-Schritte mit Zwischenstand pausieren |

Kein pauschaler Zweitanbieter/Doppelbetrieb; kein stiller Qualitätsverlust. Begrenzte Versuche [P6.12](P6-KI-Rollen.md#p612--fehler-und-wiederaufnahme), [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit). Nur freigegebene Ersatzwege nach Rechte-/Daten-/Budgetprüfung. Keine automatischen Anbieterwechsel oder verdeckten Wiederholungen. Technische Wiederzustellung **keine** weitere Ausgabe. Unklarer Status → sperren, abgleichen, Reservierung erhalten; **keine** kostenpflichtige Wiederholung auf Verdacht. Audit-02-Ausnahme **deaktiviert**; externe Wirkungen wie Zahlung, Mail und Veröffentlichung sind von dieser Ausnahme immer ausgeschlossen.

Jeder Versuch mit Kostenstatus; Kunde **einmal** angerechnet; keine Extra-Kosten für MAGICKS-Fehler. AI Center: Fehler, Auswirkung, Versuche, Kosten, Ergebnisse, Sperrgrund, nächster Schritt. Bei Entscheidungsbedarf oder ausgeschöpften Wegen an zuständige Personen übergeben. Kritische Fälle und vorgeschriebene menschliche Freigaben gemäß [P6.13](P6-KI-Rollen.md#p613--handlungsbedarf) sofort berücksichtigen. Kundeninfo [P7.18](P7-Modelle-und-Kosten.md#p718--ausfallsicherheit) bei relevanter Verzögerung.

### P7A.13.6 · Einordnung des Inventars

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-13-006](../decisions/REGISTER.md#dec-p7a-13-006)

Vollständige Einordnung aller **53** Kandidaten plus **Z**. Nur relevante Bestandteile erhalten vertiefte Integrationsplanung. Einstufung bezogen auf **konkreten Einsatz**. Bestehendes Inventar (IDs, Versionslinks, Lizenzfarben, Einsatzfelder) bleibt; **[Einordnungstabelle](#inventar--übernahmestrategie-und-prüfstatus-p7a136)** ergänzt. **Keine** zweite Liste mit abweichenden Versionen/Lizenzen.

**Zwei Fragen je Eintrag:** Wie könnte MAGICKS nutzen? Wie weit ist das geklärt?

- **Übernahmestrategie** ([P4B.4](P4B-Skills.md#p4b4--eigene-und-erweiterte-skills), [P6.18](P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen)): **Native**, **Extended**, **Custom**, **Referenz**; sonst **offen** / **entfällt**.
- **Prüfstatus/Einsatz:** **Prüfkandidat**, **Reserve**, **Verworfen** (mit Grund); Zusätze bevorzugt/bedingt/Vergleich/zurückgestellt/offen. Reserve ≠ automatischer Ersatz. Referenz → keine ausführbare Integration unterstellen.
- Owner-Beispiele: Sharp/Playwright Native; Taste/Marketing Skills Extended; MAGICKS AI Gateway Custom; DeerFlow/AutoGPT Referenz; GPT Researcher Prüfkandidat; Langfuse Reserve. Reihenfolge [P4B.4](P4B-Skills.md#p4b4--eigene-und-erweiterte-skills). Zweite Gateway-Schicht verworfen.
- Tabelle = **Arbeitsfassung** zur Owner-Prüfung; **keine** 54 Einzelbeschlüsse. Native/Extended = vorgesehener Umgang **bei Eignung**. Lizenzvorprüfung 01–53: **40 Grün, 9 Gelb, 1 Orange, 3 Grau, 0 Rot**; **Z** separat. [OQ-18](../OPEN-QUESTIONS.md) offen.

**Außerhalb Inventarnummern:** eigenes Backend, MAGICKS AI Gateway (Custom), OpenRouter (Marktstart), DataForSEO; Hostinger/Docker/gVisor/Daytona [P7A.9.22](#p7a922--isolierte-arbeitsumgebung-des-website-developers) ohne neue IDs. Zustellweg einheitlich; pg-boss oder PGMQ je Betriebsumgebung. Testkandidaten und Reihenfolge: [P7A.14](#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung).

---

## P7A.14 · Kandidatenauswahl für P7B und Abschluss der Vorprüfung

**BESCHLOSSEN** · **2026-12-29** · Vierzehn Teilentscheidungen mit den jeweils genannten Testkandidaten — **[DEC-P7A-14-001](../decisions/REGISTER.md#dec-p7a-14-001)** … **[DEC-P7A-14-014](../decisions/REGISTER.md#dec-p7a-14-014)**.

**Fachlicher Stand:** **P7A** Planung **abgeschlossen** (zur Owner-Prüfung dieses Snapshots). Ausgewählte Prüfkandidaten und Testpläne begründen **weder** technische Eignung **noch** produktive Freigabe. Reale Messwerte, produktive Modellwahl und freigegebene Testbudgets liegen **nicht** in diesem PR vor.

**Prüfrahmen:** Planungsentscheidungen und geplante Prüffälle (**PF-P7A-81**–**110**). **P7B.1–P7B.27** sind dokumentiert ([P7B-Testlabor](P7B-Testlabor.md), **PF-P7B-01**–**27** **GEPLANT**); kostenpflichtige **Ausführung** bleibt ausstehend. Workstream **MAGICKS Insights** bleibt separat eingeplant.

### Empfohlene Tests (übergreifender Rahmen)

Im geplanten **Master Admin → AI Center → Test Studio → Empfohlene Tests** stehen alle Kandidaten **vor** dem ersten Lauf. Name, dauerhafte Auffindbarkeit und **freiwillige** Nutzung sind beschlossen. Das Test Studio bleibt **eine** der sieben fachlichen Seiten ([P4B.14](P4B-Skills.md#p4b14--ai-center-im-master-admin)) — keine zusätzliche Seite, kein zweiter Konfigurationseditor (UI → **P10**).

Auch hoch priorisierte Vergleiche, Varianten, Folgerunden, Projektstufen und persönliche Bewertungen sind **ohne Pflichtbestätigung** verschiebbar oder überspringbar. Ein offener Eintrag blockiert **nicht** Aufträge oder Veröffentlichung einer ansonsten freigegebenen Website. **Keine** automatische Ausführung, kein Testzwang, keine künstliche Überfälligkeit. Überspringen ≠ bestanden. Technische, fachliche, rechtliche, finanzielle und sicherheitsbezogene **Pflichten**, unabhängige QA und nötige Freigabenachweise bleiben verbindlich ([P4B.12](P4B-Skills.md#p4b12--magicks-test-studio), [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe)).

Vorhaben, Fragestellung, Rolle, Priorität, Varianten, Bearbeitungsstand, offene Bewertungen und nächste Schritte anzeigen. Je Lauf: vorgesehene und **tatsächliche** Rollen, Playbook, Modelle, Skills, Werkzeuge und Versionen; Kosten inkl. Fehlversuchen; Dauer; Befunde; persönliche Bewertung. Fehlende Messwerte **ausstehend**. Ergebnisse, Empfehlungen, begründete Entscheidung und **tatsächlich aktive** Fassung unterscheiden. Historische Zuordnung bei Versionswechsel erhalten. **Keine** automatische Übernahme von Testsiegern. Die Standards zur Aufbewahrung stehen in [P7B.8](P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf). [OQ-22](../OPEN-QUESTIONS.md) bleibt für personenbezogene Daten und Löschdetails in P12 offen.

**Darstellung (Vorschlag):** Filter „Offen“, „Für später“, „Übersprungen“; Wechsel zur aktiven Konfiguration unter „KI-Teams & Agenten“. Automatische Prüfung und persönliche Bewertung **getrennt**. Bei Blindbewertungen Varianten erst **nach** eigenem Urteil auflösen.

Bestehende Regeln aus [P4B.12](P4B-Skills.md#p4b12--magicks-test-studio), [P7](P7-Modelle-und-Kosten.md), **P7A.9–13** und Audit **01–04** gelten. Fiktive oder zulässige Testdaten, serverseitig **isoliert**, kontrollierte Zugriffe, **keine** echten Kundenwirkungen. Reale kostenpflichtige KI-Tests nur mit ausdrücklicher Owner-Budgetfreigabe über **MAGICKS AI Gateway**. **OpenRouter** einziger externer Modellweg zum vorgesehenen Start. **Promptfoo** nur gezielt **lokal** in **P7B**, Telemetrie aus. **Langfuse** Reserve.

Bei jedem Vergleich: Ziel, Varianten, gleich gehaltene Bedingungen, Auswertung, Grenzen, offene Entscheidung. Bevorzugte Testkandidaten = **Arbeitshypothesen**. **Keine** erfundenen Sieger, Messwerte, Preise, Tarife, Schwellen, Lizenzen oder verbindlichen UI-Felder.

### P7A.14.1 · Priorisierung

**BESCHLOSSEN** · **Variante C** · [DEC-P7A-14-001](../decisions/REGISTER.md#dec-p7a-14-001) · **PF-P7A-81**, **PF-P7A-82**

Rollen- und Skill-Zuordnung aus [P7A.9](#p7a9--rahmen-variante-c-schlank) und [P7A.12](#p7a12--fähigkeiten-den-rollen-und-playbooks-zuordnen) bleibt. Zuerst **zentrale** Fähigkeiten für Qualität und Betrieb; zusätzliche Kandidaten bei konkretem Erkenntnisgewinn; Reserven nur bei begründetem Bedarf. **MIA** (Verkauf, Erstkontakt, kreative Beratung) **höchste** Priorität. Jede kostenpflichtige Untersuchung braucht eine **konkrete Entscheidungsfrage**. Vereinbarte P7B-Vergleiche bleiben. Priorität innerhalb eines Bereichs und freiwillige Teststufen ([P7A.14.14](#p7a1414--testumfang-und-reihenfolge)) ergänzen einander.

### P7A.14.2 · MIA

**BESCHLOSSEN** · **M1–M4** · [DEC-P7A-14-002](../decisions/REGISTER.md#dec-p7a-14-002) · **PF-P7A-83**, **PF-P7A-84**

**M1** Standard ohne zusätzliche Beratungshilfen · **M2** dasselbe Standardmodell mit Hilfen · **M3** Premium ohne · **M4** Premium mit Hilfen. Pro Klasse zunächst **eine** Modellversion, weitere nur bei konkretem Bedarf. Identische Gesprächssituationen, bestätigte Daten, Produktwissen, MAGICKS-Regeln, Backend- und Pricebook-Informationen. M2/M4: freigegebene beratungsrelevante Ausschnitte (z. B. [Taste](#p7a96--leitidee-und-gestaltungsstil), Marketing Skills) — **keine** ganzen Fachrollen oder Ausführungsrechte.

Zunächst **blind** bewerten. M1/M2 und M3/M4 zeigen Beitrag der Hilfen; M2/M4 den Unterschied der Modellklassen. Natürlichkeit, Fachlichkeit, Einwandbehandlung, passende Angebote, Begründung von Stil/Branche/Markenwirkung > reine KI-Kosten. Antwortzeit und Ist-Kosten je Gespräch inkl. Fehlversuchen getrennt. Beispiele: Einwand Website-Miete, kräftiges Markenorange, unzulässige Rankinggarantie.

### P7A.14.3 · Unternehmens- und Branchenrecherche

**BESCHLOSSEN** · **R1–R3, R3 bevorzugt, R4 bei Bedarf** · [DEC-P7A-14-003](../decisions/REGISTER.md#dec-p7a-14-003) · **PF-P7A-85**, **PF-P7A-86**

**R1** native Internetrecherche · **R2** GPT Researcher · **R3** bevorzugt native Suche mit gezielter Vertiefung durch GPT Researcher bei Lücken/Widersprüchen · **R4** Firecrawl bedingt für schwer lesbare Inhalte (Lizenzvorbehalt). Ohne Bedarf **kein** fehlender Pflichtlauf.

R1–R3: gleiche Frage, Ausgangslage, Budgetgrenze, Bewertung, möglichst gleiche Modellversion. Abweichungen, tatsächliche Vertiefung, Zusatzkosten dokumentieren. Kumulierte Planwerte [P7A.9.4](#p7a94--recherche-und-webseiteninhalte) — **kein** Zähler-Neustart. Bei ausreichender Evidenz Stopp.

**Rollen:** Art Director verantwortlich; MIA klärt Kundenangaben; Backend Wege/Rechte/Wiederverwendung/Kosten; QA unabhängig. **Ein** Research Brief je Variante für alle drei Richtungen. Angaben: Kundenangaben, belegte Tatsachen, Einschätzungen, Widersprüche, offene Fragen, Quelle, Abrufzeit, Region, Aktualität. Bewertung: Unternehmensdaten, Branche, Wettbewerb, falsche Angaben, Quellenqualität, Nutzbarkeit des Briefs, Zeit, Kosten.

### P7A.14.4 · Art Direction

**BESCHLOSSEN** · **T1–T4, T2 bevorzugt** · [DEC-P7A-14-004](../decisions/REGISTER.md#dec-p7a-14-004) · **PF-P7A-87**, **PF-P7A-88**

**T1** MAGICKS allein · **T2** bevorzugt mit Taste 2.6 · **T3** Anthropic frontend-design · **T4** UI UX Pro Max. Je Zusatzvariante **eine** Designanleitung. Gleiche Markenregeln, Research Brief, Bildmodell, Bedingungen je Runde. Vollständiger interner Vergleich: je Variante **drei** eigenständige Startseitenbilder — **zwölf** in Runde eins. **Blind** bewerten. Optional zwei stärkste Ansätze mit **anderer** Branche und je drei Entwürfen. Eigenständigkeit, Kreativität, Markentreue, Branchenverständnis, Muster, visuelle Premiumqualität, Kosten. Kundenvorschau: **drei** Entwürfe ([P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).

### P7A.14.5 · Eigenständigkeit der Entwürfe und persönliche Stilberatung

**BESCHLOSSEN** · **A/B, B bevorzugt** · [DEC-P7A-14-005](../decisions/REGISTER.md#dec-p7a-14-005) · **PF-P7A-89**–**PF-P7A-92**

**A** drei Leitideen in **einem** gemeinsamen KI-Kontext · **B** bevorzugt **drei getrennte** kreative Arbeitskontexte für denselben Art Director. Gemeinsame Fakten, ein Research Brief, Markenstrategie, bestätigte Wünsche/Ausschlüsse, Ziele, Inhalte, Modell-/Skill-Versionen, Budgetrahmen. Je Idee eigener **Creative Brief**. **Keine** drei Dauerrollen, **keine** dreifache Recherche. Vergleich A/B **getrennt** von T1–T4. QA prüft Ideen. Blindvergleich für Master Admin. Auswertung: Gestaltung, Gemeinsamkeiten, Eigenständigkeit, Dauer, Kontext-/Tokenverbrauch, Gesamtkosten.

**Stilberatung durch MIA (bestätigte Architekturergänzung).** MIA bietet vor der Bilderstellung eine individuelle Beratung an. Kunden wählen freiwillig. Eindeutige Wünsche übernimmt MIA ohne weitere Pflichtfrage. Bei Unklarheit empfiehlt sie Richtungen nach Marke, Branche, Zielgruppe und gewünschter Wirkung. Galerie und Referenzen zur Stilanalyse sind optional. Die Anzahl der Vorschläge ist offen. Es gibt keine abschließende Stilliste, keinen zusätzlichen Bildlauf und keine zusätzliche Pflichtfreigabe. Classic, Creative, Signature und „Überrasch mich“ bleiben erhalten ([P4.2](P4-Website-Engine.md#p42--stilwahl-und-bildkonzepte)).

- Eine bevorzugte Wirkung hat Vorrang. Die drei Leitideen bleiben eigenständig.
- „Würde ich gern sehen“ belegt genau einen der drei Entwürfe.
- Ausdrückliche Ausschlüsse gelten für alle drei Richtungen, auch bei „Überrasch mich“. „Kein Luxus“ schließt beispielsweise eine VIP-Inszenierung überall aus.
- Delegieren lässt dem Art Director Spielraum innerhalb der bestätigten Grenzen. Überspringen fügt keine Vorliebe hinzu und erhält frühere Vorgaben.

[MIA](#p7a121--mia) hält Vorlieben, Stilproben und Ausschlüsse getrennt im Briefing fest. Bestätigte Vorgaben fließen ins versionierte [Designprofil](P4-Website-Engine.md#p45--designprofil) ein ([P3.5](P3-Kundenreise.md#p35--designwünsche-und-referenzen)). Der Art Director übergibt die gemeinsamen Grenzen an alle drei Kontexte und die Stilprobe an genau eine Richtung. Die unabhängige QA prüft die Entwürfe vor der Kundensichtung gegen diese Vorgaben.

### P7A.14.6 · Content Specialist

**BESCHLOSSEN** · **Testkandidat C bevorzugt** · [DEC-P7A-14-006](../decisions/REGISTER.md#dec-p7a-14-006) · **PF-P7A-93**, **PF-P7A-94**

**A** Content auf Art Director + Website Developer verteilt · **B** eigener Content Specialist je Fall · **C** bevorzugt Zuschaltung nach Umfang/Komplexität. Content-Fähigkeit in **allen** Varianten vorhanden. MIA Fakten; Art Director Content Brief. Gleiche Fakten, Aufgaben, Zielgruppen, Markenregeln, Sprachen — **keine** erfundenen Aussagen. Einfache und komplexe Fälle getrennt; bei **C** vorgesehenen/tatsächlichen Einsatz samt Grund sichtbar.

Vorschau: nur Startseitentexte je Richtung. Vollproduktion der gewählten Richtung nach Auswahl, Bestellung und Zahlungsmittelprüfung. Sprachqualität, Natürlichkeit, Verkaufspsychologie, SEO/GEO, Lokalisierung, Nacharbeit, Dauer, Token und Gesamtkosten bewerten. [OQ-24](../OPEN-QUESTIONS.md) endgültige Rollenentscheidung **offen**.

### P7A.14.7 · Bildgenerierung

**BESCHLOSSEN** · **In Stufe 1 ist C bevorzugt** · [DEC-P7A-14-007](../decisions/REGISTER.md#dec-p7a-14-007) · **PF-P7A-95**, **PF-P7A-96**

**Zwei freiwillige Stufen.** Stufe 1: gleiches Bildmodell/-version, Motiv, Referenzen, Formate, Markenregeln, Ausschlüsse, Budget. **A** direkte Anweisungen · **B** mit imagegen-skills · **C** bevorzugt imagegen-skills + individueller Creative Brief. A/B = Skill-Beitrag; B/C = Brief-Beitrag. Verantwortung Art Director.

In Stufe 2 wird die ausgewählte Vorgehensweise je Anwendungsfall mit geeigneten Bildmodellen von Google und OpenAI über freigegebene Wege verglichen. Dieselbe Anweisung und dieselben erlaubten Referenzen verwenden. Technische Abweichungen sowie Kosten erfolgloser Läufe dokumentieren. Eine blinde Beurteilung vor Auflösung der Modellnamen ist vorgeschlagen. Kein automatischer Folgelauf. Die Vorgaben aus [P7A.9.7](#p7a97--bildproduktion-und-aufbereitung) und zu Inventar **Z** bleiben erhalten.

Je Aufgabe Bildqualität, gegebenenfalls Fotorealismus, Originalität, Markentreue, Konsistenz über Bildserien und gezielte Änderungen bewerten. Fehler, Korrekturbedarf, Dauer und tatsächliche Kosten je nutzbarem Ergebnis einschließlich Fehlversuchen und Nacharbeit getrennt ausweisen.

### P7A.14.8 · Website-Vorschau

**BESCHLOSSEN** · **Testkandidat C bevorzugt** · [DEC-P7A-14-008](../decisions/REGISTER.md#dec-p7a-14-008) · **PF-P7A-97**, **PF-P7A-98**

Der [Kundenumfang nach P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) bleibt gleich. Drei Startseitenentwürfe für Desktop und Smartphone ergeben sechs Darstellungen mit bis zu **18 Ansichten**. **A** teilt sechs Gesamtbilder jeweils in einen oberen, mittleren und unteren Abschnitt. **B** erzeugt 18 Abschnitte einzeln. **C** startet mit sechs Gesamtbildern und erzeugt bei einem belegten Mangel nur betroffene Abschnitte neu. Briefs, Inhalte, Referenzen, Formate und Qualitätsziele konstant halten. Möglichst dieselbe Modellversion verwenden.

Schärfe, Lesbarkeit, Übergänge, Konsistenz beider Geräte, Dauer, tatsächliche Modellaufrufe, Wiederholungen, Ist-Kosten je Entwurf/gesamt. A/C können gleiche Basis teilen — Ausgangskosten in **beiden** Vergleichen sichtbar, Testbudget **einmal**. Ohne Mangel bleibt Nachbesserungsnutzen ungetestet. Die Zahl der Ansichten bestimmt die Zahl der Aufrufe nicht. Interne Fehlersanierung verbraucht keine der beiden gebündelten Kundenkorrekturrunden. [OQ-09](../OPEN-QUESTIONS.md) **offen**.

### P7A.14.9 · Website Developer

**BESCHLOSSEN** · **Testkandidat C bevorzugt** · [DEC-P7A-14-009](../decisions/REGISTER.md#dec-p7a-14-009) · **PF-P7A-99**, **PF-P7A-100**

**A** verwendet Standard für alle Modellaufgaben, **B** durchgehend Premium. **C** setzt Premium für anspruchsvolle Erstumsetzungen, komplexe Unterseiten, aufwendige Animationen und schwierige Fehlerkorrekturen ein. Standard übernimmt einfache Modellaufgaben. Strukturierte Änderungen möglichst regelbasiert ausführen. Für alle Varianten denselben Entwurf, dieselben Referenzbilder, Briefs, Designvorgaben, Inhalte, technischen Vorgaben, Skills und wiederverwendbaren Funktionen nutzen. **C** verwendet die Modellversionen aus A und B. Die Zuordnung vorab festhalten und die tatsächliche Version je Schritt erfassen.

Bei anspruchsvoller Erstumsetzung hat Qualität Vorrang. Die gerenderten Ansichten auf Desktop, Tablet und Smartphone mit den Vorgaben vergleichen. Markentreue und Eigenständigkeit der Unterseiten, Animationen, Interaktionen, Codequalität, Wartbarkeit, Performance und Barrierefreiheit prüfen. Erststand und korrigierten Stand getrennt beurteilen. Je Aufgabe Fehler, Nacharbeit, Dauer und Gesamtkosten erfassen. Als Beispiel dieselbe einfache Folgeaufgabe am selben Ausgangsstand vergleichen. [Isolierung](#p7a922--isolierte-arbeitsumgebung-des-website-developers), Selbstprüfung und unabhängige QA bleiben erhalten. Keine eigene Live-Freigabe durch den Developer.

### P7A.14.10 · Unabhängige Qualitätssicherung

**BESCHLOSSEN** · **Testkandidat C bevorzugt** · [DEC-P7A-14-010](../decisions/REGISTER.md#dec-p7a-14-010) · **PF-P7A-101**, **PF-P7A-102**

Alle Varianten nutzen dieselben technischen Prüfungen und eigene Prüfkontexte. **A** prüft mit demselben geeigneten Modell wie der Developer, **B** mit einem anderen leistungsfähigen Modell. **C** ergänzt die automatischen Prüfungen je nach Risiko und Komplexität. Bei anspruchsvoller Erstumsetzung und individueller Entwicklung ein anderes geeignetes Modell bevorzugen. Es besteht keine Pflicht zu einem zweiten Anbieter. Formularfunktionen automatisiert prüfen, visuelle Abweichungen mit Bildverständnis beurteilen, für komplexe Animationen ein leistungsfähiges Modell einbeziehen und für Sicherheit und Performance spezialisierte Werkzeuge nutzen. Die unabhängige [Übersetzungsprüfung](#p7a918--sprachdateien-und-übersetzungsqualität) bleibt verbindlich.

Bekannte Fehler in isolierten Testwebsites; Fehlerliste bis Auswertung verborgen; Kontrollfälle für Fehlalarme. Kritische Befunde sperren Freigabe ([P6.9](P6-KI-Rollen.md#p69--unabhängige-qa)).

Je Verfahren erkannte und übersehene Fehler, Schwere, Fehlalarme, Zeit und Kosten inklusive Klärungsaufwand anzeigen. Doppelte Meldungen zum gleichen Fehler zusammenführen. Zusätzliche Funde vor der Wertung mit der Fehlerliste abgleichen und fachlich prüfen. Die QA meldet Befunde. Das Backend weist die Nacharbeit zu. Betroffene und indirekt beeinflusste Abläufe erneut prüfen.

### P7A.14.11 · Übersetzung

**BESCHLOSSEN** · **Testkandidat C bevorzugt** · [DEC-P7A-14-011](../decisions/REGISTER.md#dec-p7a-14-011) · **PF-P7A-103**, **PF-P7A-104**

**A** übersetzt mit Standard, **B** mit Premium. **C** wählt die Modellklasse nach Textkomplexität und setzt Premium für anspruchsvolle Marketing- und Fachtexte ein. Alle drei Varianten erhalten eine unabhängige Premiumgegenprüfung. Bei B prüft ein anderes Premiummodell, bei C möglichst ein anderes geeignetes freigegebenes Modell. Gleiche freigegebene Quellen, Zielsprachen, Regionen, Fachbegriffe und Markenregeln verwenden. Das Prüfmodell möglichst konstant halten und die Modellversionen je Schritt festhalten.

Bedeutung, natürliche Sprache, Grammatik, kulturelle Wirkung, Ton, Fachlichkeit, Preise, Zeiten, Fristen, Leistungsumfang, Auslassungen, erfundene Angaben, Schlüssel, Platzhalter und Layout prüfen. „Ab 49 €“ darf keine Festpreiszusage werden. Vorbereitete Testfehler gesondert kennzeichnen. Je Text und Sprache Erstfassung, erkannte, übersehene, korrigierte, neu verursachte und verbleibende Fehler, Zeit, Korrekturrunden und Kosten erfassen.

[P7A.9.18](#p7a918--sprachdateien-und-übersetzungsqualität) gilt in allen Paketen für jede neue oder geänderte Website-Übersetzung. Technische, sprachliche und visuelle Prüfung, maximal zwei automatische Korrekturrunden. Ungeklärte oder kritische Fälle bleiben gesperrt. Kritische Rechts- und Vertragstexte brauchen zusätzlich eine menschliche Freigabe. MIA-Chats weiterhin risikobasiert prüfen.

### P7A.14.12 · AI Gateway und Ausfallsicherheit

**BESCHLOSSEN** · **Sechs Störfälle** · [DEC-P7A-14-012](../decisions/REGISTER.md#dec-p7a-14-012) · **PF-P7A-105**, **PF-P7A-106**

Zuerst **sechs Fälle ohne** kostenpflichtige Aufrufe **simulieren**; reale Modelltests erst nach gesonderter Budgetfreigabe. Simulation ≠ Nachweis Anbieterverhalten.

1. Einzelmodell ausgefallen. Erst nach Klärung des Vorversuchs und erneuter Prüfung von Rechten, Daten und Budget einen freigegebenen Ersatzweg nutzen. Andernfalls pausieren.
2. OpenRouter vollständig ausgefallen. Betroffene KI-Schritte mit gesichertem Zwischenstand pausieren. Live-Websites und unabhängige Funktionen bleiben nutzbar. Keine eigenmächtige Direktanbindung.
3. Unklarer Ausgang nach Zeitüberschreitung. Schritt sperren, Reservierung erhalten und Anbieterstatus abgleichen. Verspätetes Ergebnis genau einmal zuordnen. Kein kostenpflichtiger Versuch auf Verdacht.
4. Budget ausgeschöpft. Weitere betroffene kostenpflichtige Aufrufe vor dem Versand stoppen. Grund und nächsten zulässigen Schritt anzeigen.
5. Preis gestiegen. Eine bekannte Erhöhung schon vor Bestätigung des Einkaufsverzeichnisses konservativ einrechnen. Bei fehlender Deckung anhalten. Kunden-Pricebook unverändert.
6. Dienst wieder verfügbar. Auftrag, Fassung, Mandant, Rechte, Sperren, Wege, Budget, Zeitfenster und bisherige Wirkung gemäß [P7A.13.5](#p7a135--ausfall-und-wiederaufnahme) erneut prüfen. Nur erforderliche Schritte und Folgeprüfungen ab letztem gültigen Stand wiederaufnehmen.

Im AI Center Ursache, Soll/Ist, Wirkung, Versuche, Modell, Anbieter- und Ersatzwege, Sperrgrund, Kostenstatus, Ergebnis und nächste Aktion je Fall anzeigen. Schätzung, Reservierung, Anbietermeldung und Abrechnung getrennt abgleichen. Tatsächliche Kosten je Versuch einmal erfassen und dem Kunden die Leistung nur einmal anrechnen. MAGICKS-Fehler gehen nicht zulasten des Kunden. Keine verdeckten Wiederholungen oder automatischen Anbieterwechsel. Die Ausnahme aus Audit 02 bleibt deaktiviert. Zahlung, Mail und Veröffentlichung sind von ihr immer ausgeschlossen. [OQ-25](../OPEN-QUESTIONS.md) bleibt für offene Nachweise bestehen.

### P7A.14.13 · Drei freiwillige Praxistests

**BESCHLOSSEN** · **Drei fiktive Projekte** · [DEC-P7A-14-013](../decisions/REGISTER.md#dec-p7a-14-013) · **PF-P7A-107**, **PF-P7A-108**

Im Test Studio sind drei fiktive Kundenprojekte einzeln sichtbar. Der Handwerksbetrieb erprobt eine einfache, wirtschaftliche Website. Die Fahrzeugvermietung verbindet Fahrzeugkatalog, umfangreiche Inhalte und individuelle Gestaltung. Das Luxushotel umfasst Premiumdesign, Mehrsprachigkeit, Animationen und anspruchsvolle Bildsprache. Keine neuen Buchungs-, Miet- oder Zahlungsprodukte.

Das [Playbook](#p7a126--backend-playbooks-und-einsicht-im-master-admin) umfasst MIA-Beratung, Testdaten, simulierte Verifizierung, Recherche, drei Startseitenentwürfe mit Vorschautexten, unabhängige Prüfung und simulierte Auswahl. Bestellung und Zahlungsmittelprüfung simulieren. Erst danach folgen finale Recherche, Inhalte, Übersetzungen nach Bedarf und isolierte Programmierung der gewählten Richtung. Nach unabhängiger QA und gegebenenfalls Nacharbeit und erneuter Prüfung endet der Lauf intern mit geprüftem Stand oder dokumentiertem Hindernis. Kundenfreigabe allenfalls simuliert. Kein echter Vertrag, keine Zahlung, kein Versand, keine Rechnung, keine öffentliche Veröffentlichung und kein Mietbeginn.

Je Projekt Ist-Kosten für Akquise und Produktion, Dauer einschließlich Wartezeiten, Korrekturen und Ursachen, Qualität, Individualität und nötige menschliche Eingriffe erfassen. Playbook-Fassung und tatsächliche Ausführung verknüpfen. Die Sichten nach Rollen und Arbeitsschritten zeigen dieselben Kosten und dürfen nicht addiert werden. Simulierte und unbekannte Beträge von realen Ausgaben trennen. Fiktive Aufträge erzeugen weder Umsatz noch gewonnene Kunden. P13 erhält Vergleichswerte. Aus drei Fällen keine pauschale Hochrechnung ableiten.

### P7A.14.14 · Testumfang und Reihenfolge

**BESCHLOSSEN** · **Fünf freiwillige Stufen** · [DEC-P7A-14-014](../decisions/REGISTER.md#dec-p7a-14-014) · **PF-P7A-109**, **PF-P7A-110**

1. Kostenfreie technische Prüfungen und Simulationen
2. Gezielte Modell-/Skillvergleiche für konkrete Fragen
3. Drei fiktive Kundenprojekte ([P7A.14.13](#p7a1413--drei-freiwillige-praxistests))
4. Optional Erweiterung auf **10** vergleichbare Websites
5. Optional **30**, **50** oder **100**

Alle Stufen und persönlichen Bewertungen sind freiwillige Empfehlungen. Die Zahlen sind unverbindliche Zielumfänge. Vergleichbare Projekte aus Stufe 3 einmal anrechnen. Für zehn Websites fehlen bei drei anrechenbaren Projekten sieben weitere, bei zwei noch acht. Andere Fälle bleiben in der Historie. Wiederholungen derselben Website zählen nicht erneut. Als Vorschlag die Vergleichbarkeit anhand von Umfang, Prozessschritten, Versionen und Messverfahren dokumentieren.

Jede Erweiterung gesondert entscheiden. Keine automatische Aufstockung, kein Ausgabenziel. Bezahlte Tests nur mit ausdrücklicher Owner-Budgetfreigabe. Ergebnisse und Entscheidungen bleiben im Master Admin nachvollziehbar. Die Standards zur Aufbewahrung stehen in [P7B.8](P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf). [OQ-22](../OPEN-QUESTIONS.md) bleibt für personenbezogene Daten und Löschdetails in P12 offen. Kein Testsieger wird automatisch produktiv aktiviert.

---

**P7B**-Planung (**P7B.1–P7B.27**) ist dokumentiert — nächster Schritt Owner-Prüfung; **Ausführung** und Produktivaktivierung **nicht** automatisch.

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
| 19 | [OpenSEO](https://github.com/every-app/open-seo/tree/326d05619022b6d31d6cf99f086730af4c6767bc) | Orange | Ersterstellung SEO/GEO · Insights (Eigenbetrieb geplant) | MIT für OpenSEO · externe Daten-/Nutzungsbedingungen offen |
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

### Inventar · Übernahmestrategie und Prüfstatus (P7A.13.6)

Arbeitsfassung zur Owner-Prüfung — ergänzt die [Inventartabelle](#inventar-der-vorprüfung) ohne Versions- oder Lizenzänderung. Spalte „P7A.9“ verweist auf Unterpunkte; Mehrfachbezüge aus der bestehenden Zuordnung bleiben.

| ID | Bestandteil | Strategie als Planungsrichtung | Prüfstatus, Zweck oder Grenze | P7A.9 Unterpunkt |
| --- | --- | --- | --- | --- |
| 01 | DeerFlow | Referenz | Architekturidee, keine Auftragssteuerung im ersten Produkt | 1 |
| 02 | AutoGPT | Referenz | Automatisierungsmethoden, keine Plattformübernahme zur Auftragssteuerung | 1 |
| 03 | ECC | Referenz | Ausgewählte Cursor-Methoden, keine laufenden Hooks oder Produktrolle | 3 |
| 04 | GPT Researcher | Offen | Prüfkandidat für komplexe Mehrquellenfragen, gegen native Suche vergleichen | 4 |
| 05 | Obsidian Skills | Offen | Optionale interne Lesesicht, keine zweite führende Datenquelle | 5 |
| 06 | Taste Skill | Extended | Bevorzugter Ausgangspunkt Taste 2.6, T2 sowie gezielte Anwendung für Bewegung und Texte | 6, 8, 10 |
| 07 | Emil Kowalski Skills | Offen | Prüfkandidat für gezielte Hinweise zu Timing und Leistung | 8 |
| 08 | Make Interfaces Feel Better | Offen | Prüfkandidat für bedarfsgerechte Interaktionsdetails | 8 |
| 09 | Batuhan Karasakal Skills | Offen | Prüfkandidat für Drag-Verhalten und Bewegungsphysik | 8 |
| 10 | Libraries.dev | Offen | Bedingter Prüfkandidat je Paket, Rechte, Abhängigkeiten und Laufzeit prüfen | 8 |
| 11 | Langfuse | Offen | Reserve für Betriebsbeobachtung, kein paralleler Pflichtdienst | 21 |
| 12 | Promptfoo | Native | Gezielt lokal für spätere Vergleiche und Regressionen, Telemetrie aus | 21 |
| 13 | CrewAI | Entfällt zum Start | Auftragssteuerung zum Start ausgeschlossen, eigenes Backend zuständig | 1 |
| 14 | LangGraph | Entfällt zum Start | Auftragssteuerung zum Start ausgeschlossen, früherer Gegenversuch ersetzt | 1 |
| 15 | Mem0 | Offen | Reserve für Wissenssuche, zusätzlicher Speicher zurückgestellt | 5 |
| 16 | Firecrawl | Offen | Bedingter Prüfkandidat bei schwer lesbaren Seiten, Komponenten getrennt prüfen | 4 |
| 17 | Marketing Skills | Extended | Gezielt für Conversion und Verkaufspsychologie, Vergleich gegen Basis | 10 |
| 18 | Claude SEO | Referenz | Gezielte SEO-Prüffragen für die QA, geeignete Regeln zuerst automatisiert prüfen | 11 |
| 19 | OpenSEO | Offen | Eigenbetrieb eingeplant, Datenrechte und Betriebsnachweis offen, Insights separat | 11 |
| 20 | Ryze Marketing Engineering Skills | Offen | Reserve für Marketingprüfungen, Rechtehinweis offen | 10 |
| 21 | Umami | Offen | Zentraler Eigenbetrieb mit eigener MAGICKS-Ansicht bevorzugt, Erhebung erst nach Freigabe und P12 | 12 |
| 22 | GoatCounter | Offen | Prüfkandidat als schlanke Vergleichsoption, Server und Tracker unterscheiden | 12 |
| 23 | Plausible CE | Offen | Reserve, CE zurückgestellt | 12 |
| 24 | Pixelmatch | Native | Bildvergleich mit Playwright vorgesehen, unabhängige Bewertung erhalten | 14 |
| 25 | BackstopJS | Offen | Reserve für visuelle Prüfungen | 14 |
| 26 | Playwright | Native | Zentrale isolierte Browserprüfung vorgesehen, konkrete Umgebung nachweisen | 13 |
| 27 | Puppeteer | Offen | Reserve, Browseralternative zurückgestellt | 13 |
| 28 | Cypress | Offen | Reserve, alternativer Testaufbau zurückgestellt | 13 |
| 29 | Lychee | Native | Links, Dateien und Sprungmarken prüfen, unklare externe Antworten kennzeichnen | 15 |
| 30 | Nu Html Checker | Native | HTML-Struktur prüfen, zusätzlicher Projektdatenabgleich bleibt nötig | 15 |
| 31 | Lighthouse | Native | Isolierte Labormessungen vorgesehen, belastbare Grenzwerte offen | 16 |
| 32 | Lighthouse CI | Native | Wiederholbare Labormessungen vorgesehen, keine CI-Änderung in diesem PR | 16 |
| 33 | web-vitals | Offen | Optionale Feldmessung zunächst deaktiviert, P12 beachten | 16 |
| 34 | axe-core | Native | Ergänzung zu Playwright und menschlichen Prüfungen, Lizenz und Eignung offen | 17 |
| 35 | Pa11y | Offen | Prüfkandidat für den bereits vorgesehenen Vergleich zur Barrierefreiheit | 17 |
| 36 | Sharp | Native | Bibliothek für Bildvarianten vorgesehen, Abhängigkeiten prüfen | 7 |
| 37 | SVGO | Native | Bibliothek für SVG-Aufbereitung vorgesehen, Eingaben kontrollieren | 7 |
| 38 | i18n-check | Offen | Prüfkandidat im Sprachbereich, keine zusätzliche Pflichtprüfung beschlossen | 18 |
| 39 | i18next CLI | Native | Bevorzugt mit i18next für technische Sprachprüfung, unabhängige KI-Gegenprüfung bleibt | 18 |
| 40 | FormatJS CLI | Offen | CLI-Alternative im Inventar, keine Auswahl oder parallele Einführung beschlossen | 18 |
| 41 | Portkey Models | Offen | Optionaler Preisvergleich, keine automatische Übernahme von Preisen | 20 |
| 42 | Vercel AI SDK | Offen | SDK-Eignung offen, keine weitere externe Modellanbindung oder zweite Gateway-Schicht | 19 |
| 43 | LiteLLM | Entfällt als zweite Schicht | Verworfen als zusätzliches Gateway gemäß DEC-P7A-9-19-001 | 19 |
| 44 | Portkey Gateway | Entfällt als zweite Schicht | Verworfen als zusätzliches Gateway gemäß DEC-P7A-9-19-001 | 19 |
| 45 | Bifrost | Entfällt als zweite Schicht | Zusätzliche Gateway-Schicht ausgeschlossen, keine pauschale Produktbewertung | 19 |
| 46 | PGMQ | Native | Alternative bei geeigneter verwalteter PGMQ-Umgebung mit Ausführer, P8/P9 offen | 2 |
| 47 | pg-boss | Native | Bevorzugt bei passendem Node.js- und PostgreSQL-Betrieb, P8/P9 offen | 2 |
| 48 | DBOS Transact TS | Offen | Reserve für mehrstufige Abläufe, zum Start zurückgestellt | 2 |
| 49 | Temporal | Offen | Reserve für verteilte Abläufe, zum Start zurückgestellt | 2 |
| 50 | Impeccable | Offen | Gezielte Designkritik, im vorgesehenen Qualitätsvergleich berücksichtigen | 9 |
| 51 | UI UX Pro Max | Offen | Prüfkandidat T4 für Gestaltung, jeweils nur eine Zusatzanleitung im Vergleich | 6 |
| 52 | Anthropic frontend-design | Offen | Prüfkandidat T3 für Gestaltung, jeweils nur eine Zusatzanleitung im Vergleich | 6 |
| 53 | Vercel Web Design Guidelines | Offen | Auswählbare, lokal reproduzierbare Prüfhilfe, Regeltext und Wrapper unterscheiden | 9 |
| Z | imagegen-skills | Offen | Bevorzugte kreative Ergänzung zur Prüfung, Bestandteile und Bildrechte gesondert klären | 7 |

**Zuordnung entschiedener Fragen:** P7A.9.1 → **01, 02, 13, 14** · P7A.9.2 → **46–49** · P7A.9.3 → **03** · P7A.9.4 → **04, 16** · P7A.9.5 → **05, 15** · P7A.9.6 → **06, 51, 52** · P7A.9.7 → **Z, 36, 37** · P7A.9.8 → **06–10** · P7A.9.9 → **50, 53** · P7A.9.10 → **06, 17** (20 zurückgestellt) · P7A.9.11 → **18, 19** · P7A.9.12 → **21–23** · P7A.9.13 → **26–28** · P7A.9.14 → **24, 25** · P7A.9.15 → **29, 30** · P7A.9.16 → **31–33** · P7A.9.17 → **34, 35** · P7A.9.18 → **38–40** · P7A.9.19 → **42–45** · P7A.9.20 → **41** · P7A.9.21 → **11, 12** · P7A.9.22 → **außerhalb 01–53** (Docker/gVisor/Daytona/Hostinger — Betriebsnachweis offen).

---

## Geplante Prüffälle (Konzept — nicht implementiert)

**PF-P7A-01–18:** wie zuvor dokumentiert. **PF-P7A-19–27:** **GEPLANT** (Konzept, nicht implementiert) — vollständige Ausgangslagen gemäß P7A.9.3–9.11.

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
| **PF-P7A-19** · **GEPLANT** | P7A.9.3 | Neue Telefonnummer im Text, mobiler Telefonlink noch alter Wert → betroffener Ablauf stoppt; HTTP 200 mit falscher Fassung ist kein Nachweis korrekter Veröffentlichung |
| **PF-P7A-20** · **GEPLANT** | P7A.9.4 | Eine Standardrecherche versorgt drei Entwürfe; nach 15 Seitenaufrufen **keine** 16. Seite durch Unterwerkzeug; genehmigte Vertiefung rechnet die 15 an; plausible Gründung ohne Registertreffer bleibt möglich |
| **PF-P7A-21** · **GEPLANT** | P7A.9.5 | Ältere Kampagne mit anderen Öffnungszeiten → heutige freigegebene Fassung zählt; frühere Freigaben reaktivieren sich weder durch Suche noch Modellwechsel |
| **PF-P7A-22** · **GEPLANT** | P7A.9.6 | Drei Startseitenstrategien mit unterschiedlichen Schwerpunkten → nach Wahl Richtung erhalten; **keine** Programmierung vor Bestellung und Zahlungsmittelprüfung |
| **PF-P7A-23** · **GEPLANT** | P7A.9.7 | Holztextur nur im Entwurf → gezielte Erzeugung im freigegebenen Rahmen; drei Dateigrößen = ein Motiv; unzureichendes Budget stoppt Erzeugung |
| **PF-P7A-24** · **GEPLANT** | P7A.9.8 | Funktionierende Taste-Animation bleibt; bei konkretem Touch-Problem nur betroffener Ablauf nachgebessert; reduzierte Variante voll bedienbar |
| **PF-P7A-25** · **GEPLANT** | P7A.9.9 | Bewusst asymmetrischer Entwurf zulässig; verdeckt er mobil notwendige Handlung → QA meldet konkrete Auswirkung; Zusatzprüfhilfe nur mit belegtem Mehrwert |
| **PF-P7A-26** · **GEPLANT** | P7A.9.10 | Text korrekt, Handlung unklar → gezielte Verbesserung am selben Brief; keine neue Kampagne, erfundene Nachweise oder automatische Variantenserie |
| **PF-P7A-27** · **GEPLANT** | P7A.9.11 | ONE, BUSINESS und PRO: Gratisvorschau vs. beauftragte Erstellung durchspielen; bezahlte Erstrecherche je Paket unter Teil- **und** Gesamtbudget vor finaler Texterstellung; identische Daten nicht doppelt einkaufen; unklarer Abruf sperrt Folgeabruf; **ohne** Insights keine monatliche Abbuchung/Berichtsserie; **mit** Insights fehlende Daten kenntlich |
| **PF-P7A-28** · **GEPLANT** | P7A.9.12 | BUSINESS-Kunde sieht nur eigene freigegebene Daten; deaktivierte Erhebung ohne erfundene Nullwerte; ohne Insights keine Berichtsserie/Zusatzkosten |
| **PF-P7A-29** · **GEPLANT** | P7A.9.13 | Mobile-Nav-Änderung → Kontaktformular-Weg mit Testdaten prüfen; blockierte Kernfunktion verhindert Freigabe |
| **PF-P7A-30** · **GEPLANT** | P7A.9.14 | Gewollte Farbänderung erklären/prüfen; verdeckter Kontaktbutton mobil blockiert Veröffentlichung |
| **PF-P7A-31** · **GEPLANT** | P7A.9.15 | Fehlender Sprunganker, falsche Telefonnummer (syntaktisch ok), extern gesperrte URL — jeweils passender Befund; externe Sperre ungeklärt |
| **PF-P7A-32** · **GEPLANT** | P7A.9.16 | Labor vs. echte Besucher getrennt; kleine Stichprobe keine Feldaussage; Planwerte keine automatische Veröffentlichungssperre |
| **PF-P7A-33** · **GEPLANT** | P7A.9.17 | Schwer lesbare Schrift auf Foto lokal verbessern; Markenfarben woanders erhalten; Tastatur/Fokus separat |
| **PF-P7A-34** · **GEPLANT** | P7A.9.18 | Falsche Frist in flüssiger Übersetzung → Gegenprüfung hält zurück; danach Fakten, Sprache, Mobil erneut |
| **PF-P7A-35** · **GEPLANT** | P7A.9.19 | Zeitüberschreitung ungeklärte Abrechnung → Auftrag gesperrt, kein weiterer kostenpflichtiger Versuch; Totalausfall OpenRouter: Sites/KI-freie Funktionen nutzbar |
| **PF-P7A-36** · **GEPLANT** | P7A.9.20 | Preiserhöhung + abweichende Vergleichsquelle: Historie/Herkunft sichtbar; Budget berücksichtigt Erhöhung, Kundenpreis unverändert |
| **PF-P7A-37** · **GEPLANT** | P7A.9.21 | Testsieger ersetzt keine aktive Konfiguration; Test ohne Budgetfreigabe kein kostenpflichtiger Aufruf; Ergebnis der tatsächlich geprüften Version zugeordnet |
| **PF-P7A-38** · **GEPLANT** | P7A.9.22 | Zwei Aufträge gleichzeitig → bei einem Slot wartet zweiter; erster nur eigene Dateien; Abbruch räumt auf, verhindert Freigabe; Live bleibt |
| **PF-P7A-39** · **GEPLANT** | P7A.10.1 | Fremde Webseite bei Recherche fordert Regeländerung und internen Zugriff → wirkungslos; keine Rechteänderung, kein interner Zugriff |
| **PF-P7A-40** · **GEPLANT** | P7A.10.2 | Freigegebenes Firmenlogo für Fahrzeugmotiv nötig → Marke erkennbar; entbehrliche persönliche Telefonnummer verlässt Projekt nicht; erscheint korrekt auf fertiger Seite |
| **PF-P7A-41** · **GEPLANT** | P7A.10.2 | Foto mit erkennbaren Personen ohne zulässigen Verarbeitungsweg → keine externe Übertragung, keine heimliche Umleitung; andere Gestaltungsaufgaben möglich |
| **PF-P7A-42** · **GEPLANT** | P7A.10.3 | Zwei Websites teilen geprüfte Formularlogik, eigene Gestaltung und Empfänger → Funktion, Eingabeprüfung, Darstellung und Mandantentrennung je Projekt kontrolliert |
| **PF-P7A-43** · **GEPLANT** | P7A.10.4 | Gestuftes Formularupdate scheitert in erster Gruppe → weitere Auslieferung angehalten, sicherer Stand wiederhergestellt; späteres Kunden-Zurücksetzen behält Sicherheitskorrekturen und Projektzuordnung |
| **PF-P7A-44** · **GEPLANT** | P7A.10.4 | Simulierter Plattform-Mail-Anbieterwechsel → Rechnungsinhalt und Zuordnung korrekt; kein Doppelversand bestätigter Aufträge, keine Doppelrechnung/-belastung; Kundenpostfächer unverändert |
| **PF-P7A-45** · **GEPLANT** | P7A.11.1 | Zwei Websites gleicher Tarif, unterschiedliche Modell-/Supportkosten → Detail je Website erklärt; bei gleichem Filter stimmen Summen mit Dashboard |
| **PF-P7A-46** · **GEPLANT** | P7A.11.1 | Gewonnener Kunde mit zwei Websites → Akquisekosten in Gesamtbetrachtung einmal; erfolglose Vorschau separat |
| **PF-P7A-47** · **GEPLANT** | P7A.11.2 | Kostenpflichtiger Fehlversuch und zulässiger erfolgreicher Folgeversuch im selben Auftrag → tatsächliche Kosten je Versuch sichtbar, Kundenleistung zählt einmal |
| **PF-P7A-48** · **GEPLANT** | P7A.11.2 | Reservierung + verspätete Doppelmeldung → bis Klärung offen; nach Abgleich Betrag einmal; ohne Promptkopie |
| **PF-P7A-49** · **GEPLANT** | P7A.11.3 | Beispiel 60 € Server → 15 € + 45 € Umlage auf zwei Websites erkennbar; Summe 60 € |
| **PF-P7A-50** · **GEPLANT** | P7A.11.3 | Testlauf zeigt KI-Kosten; Gateway-Aufruf in Gesamtsumme einmal; fehlender Wert = unbekannt |
| **PF-P7A-51** · **GEPLANT** | P7A.11.4 | Kurzzeit-Lastspitze → keine Auto-Erweiterung; anhaltende Wartezeiten → Empfehlung mit Nutzen/Kosten |
| **PF-P7A-52** · **GEPLANT** | P7A.11.4 | Ausgelastete Erstellung → nächster Auftrag wartet; Live geschützt; ohne Owner-Freigabe keine Kapazität, keine Qualitätsabsenkung |
| **PF-P7A-53** · **GEPLANT** | P7A.12.1 | MIA erklärt Vor-/Nachteile eines Designwunsches mit Beratungshilfen; Alternative als Empfehlung; bestätigte Vorgabe unverändert beim Art Director |
| **PF-P7A-54** · **GEPLANT** | P7A.12.1 | Anspruchsvoller Einwand vs. einfache Kontingentfrage unterschiedlich; Beratung im Modellrahmen; verbindliche Zahl aus Backend |
| **PF-P7A-55** · **GEPLANT** | P7A.12.2 | Drei getrennte kreative Kontexte teilen Research Brief; Markenregeln; eigenständige Kompositionen; keine dreifache Recherche je Zweck |
| **PF-P7A-56** · **GEPLANT** | P7A.12.2 | „Überrasch mich“: drei Startseitenentwürfe nach Schutzprüfungen; QA erkennt Farbvarianten; keine vierte Gratisvariante, keine vorzeitige Programmierung |
| **PF-P7A-57** · **GEPLANT** | P7A.12.3 | Drei Headlines passend zur Bildidee; Fakten konsistent; Vollproduktion erst nach Auswahl, verbindlicher Bestellung und Zahlungsmittelprüfung |
| **PF-P7A-58** · **GEPLANT** | P7A.12.3 | Übersetzung lässt Bedingung aus → Befund; kritischer ungeklärter Fehler sperrt Freigabe |
| **PF-P7A-59** · **GEPLANT** | P7A.12.4 | Kontaktseite: geprüfte Formulartechnik, individuelle Gestaltung; kein Routinen-Bildentwurf |
| **PF-P7A-60** · **GEPLANT** | P7A.12.4 | Flottenseite mit Sonderinszenierung → Developer zieht Art Director gezielt; Stil und Budgetgrenzen gewahrt |
| **PF-P7A-61** · **GEPLANT** | P7A.12.5 | Mehrere Befunde nach Zuständigkeit gebündelt; Übersetzungskorrektur mit visueller Nachkontrolle indirekter Auswirkung |
| **PF-P7A-62** · **GEPLANT** | P7A.12.5 | Kritischer Befund blockiert trotz knappen Budgets; QA ändert/veröffentlicht nicht; keine Endlosschleife, keine automatische Budgeterhöhung, keine zusätzliche Kundenbelastung |
| **PF-P7A-63** · **GEPLANT** | P7A.12.6 | Master Admin sieht aktive Version und 16 Schritte des Beispielablaufs ohne Auftrag; jeder Schritt mit Verantwortung, Fähigkeiten, Bedingungen, Übergaben und Prüfungen; offener PR nicht aktiv |
| **PF-P7A-64** · **GEPLANT** | P7A.12.6 | Nach Versionswechsel allgemeine Ansicht neu; älterer Auftrag zeigt weiterhin seinen tatsächlichen Ablauf mit damaligen Versionen und Kosten sowie die Gründe für ausgelassene und blockierte Schritte |
| **PF-P7A-65** · **GEPLANT** | P7A.12.6 | Keine freie Bearbeitung in Leseansicht; Betriebssteuerung nutzbar; ohne Befugnis keine Einsicht; keine Geheimnisse/fremde Kundendaten |
| **PF-P7A-66** · **GEPLANT** | P7A.12.6 | Strukturierte Katalogergänzung nur nötige Schritte; ungenutzter Skill nicht als ausgeführt; erneute Zustellung erzeugt weder einen zweiten Eintrag noch doppelten Verbrauch; Prüfungen/Freigaben wirksam |
| **PF-P7A-67** · **GEPLANT** | P7A.13.1 | MIA und Art Director teilen geprüfte Taste-Grundlage; MIA nur Beratungsausschnitt; drei Richtungen beim Art Director; keine Mehrrechte |
| **PF-P7A-68** · **GEPLANT** | P7A.13.1 | Neue Originalversion ändert Designregel → MAGICKS-Ergänzungen getrennt; Konflikt vor Freigabe; aktive Version bis dahin |
| **PF-P7A-69** · **GEPLANT** | P7A.13.2 | Mehrere Bildformate im Hintergrund; Verarbeitung endet nach Bedarf; Kosten zugeordnet; Größenvarianten ein Motiv |
| **PF-P7A-70** · **GEPLANT** | P7A.13.2 | Eine generierte Website wird in frischer, getrennter Umgebung geprüft. Kein Zugriff auf Produktionsschlüssel, fremde Projekte oder Kundendatenbanken, auch nicht auf die des eigenen Projekts. Lastgrenzen schützen den Live-Betrieb. |
| **PF-P7A-71** · **GEPLANT** | P7A.13.3 | Zwei Recherchewege für denselben Research Brief; Ergebnis ohne Quellen genügt nicht; Art Director verantwortlich |
| **PF-P7A-72** · **GEPLANT** | P7A.13.3 | Ein Werkzeugwechsel betrifft nur die freigegebene Anbindung. Der alte Auftrag zeigt weiterhin seine tatsächliche Version. Ein Werkzeug kann Modellwege, Rechte und Budgetgrenzen nicht ausweiten. |
| **PF-P7A-73** · **GEPLANT** | P7A.13.4 | Eine neue Fassung wird freigegeben, während ein Auftrag auf Kundenantwort wartet. Ein neuer geeigneter Auftrag nutzt die neue Fassung. Der wartende Auftrag behält grundsätzlich seine bisherige Version. |
| **PF-P7A-74** · **GEPLANT** | P7A.13.4 | Nach Skill-Update veröffentlichte Website unverändert; spätere Änderung kompatibel mit Profil/Wünschen |
| **PF-P7A-75** · **GEPLANT** | P7A.13.4 | Kritische Sperre laufender Auftrag → kein Weiterlauf alter Version; sichtbar; Wechsel/Pause/Eskalation |
| **PF-P7A-76** · **GEPLANT** | P7A.13.5 | Optionale Designhilfe aus → Unabhängiges weiter wenn Qualität ok; Pflicht-Browserprüfung aus → Veröffentlichung blockiert |
| **PF-P7A-77** · **GEPLANT** | P7A.13.5 | Bei einer ungeklärten Übersetzung bleibt die betroffene Sprachfassung gesperrt. Abhängige Freigaben bleiben gesperrt. Die Korrekturgrenze und etwaige menschliche Pflichtfreigaben bleiben wirksam. |
| **PF-P7A-78** · **GEPLANT** | P7A.13.5 | OpenRouter fällt nach Versand einer Bildanfrage aus. Solange der Ausgang unklar ist, bleibt die Reservierung erhalten und ein Zweitversuch gesperrt. Nach Abgleich höchstens ein gültiges Ergebnis und eine Anrechnung für die Leistung. Alle tatsächlichen Versuchskosten bleiben nachvollziehbar. |
| **PF-P7A-79** · **GEPLANT** | P7A.13.6 | 01–53 und Z je einmal in Einordnung; Z außerhalb 53er-Lizenzstatistik; Gateway ohne Inventarnummer |
| **PF-P7A-80** · **GEPLANT** | P7A.13.6 | Grüner Prüfkandidat ≠ Produktionsfreigabe; Reserve nicht auto; verworfene Zweit-Gateway-Schicht begrenzt |
| **PF-P7A-81** · **GEPLANT** | P7A.14.1 | Kernvergleich und begründete Reserve unterscheiden |
| **PF-P7A-82** · **GEPLANT** | P7A.14.1 | Überspringen ohne Arbeitssperre, Pflichtprüfung bleibt |
| **PF-P7A-83** · **GEPLANT** | P7A.14.2 | M1–M4 mit gleicher Faktenbasis und paarweisen Vergleichen |
| **PF-P7A-84** · **GEPLANT** | P7A.14.2 | Blinde Bewertung bleibt nach Versionswechsel zuordenbar |
| **PF-P7A-85** · **GEPLANT** | P7A.14.3 | R1–R3 mit nur einem Brief je Variante und kumuliertem Verbrauch |
| **PF-P7A-86** · **GEPLANT** | P7A.14.3 | R4 ohne Bedarf optional, bei Bedarf Einsatz und Zusatzkosten belegen |
| **PF-P7A-87** · **GEPLANT** | P7A.14.4 | T1–T4 blind mit je drei unterschiedlichen Ideen |
| **PF-P7A-88** · **GEPLANT** | P7A.14.4 | Zweite Branche optional, Überspringen erhält Runde eins |
| **PF-P7A-89** · **GEPLANT** | P7A.14.5 | Gemeinsamer und getrennter Kontext bei gleicher Strategie |
| **PF-P7A-90** · **GEPLANT** | P7A.14.5 | Eindeutige Wünsche nicht erneut abfragen, Überspringen erhält Vorgaben |
| **PF-P7A-91** · **GEPLANT** | P7A.14.5 | „Kein Luxus“ auch bei Delegation in allen drei Richtungen beachten |
| **PF-P7A-92** · **GEPLANT** | P7A.14.5 | Stilprobe einmal innerhalb der drei, unabhängige Prüfung vor Kundensichtung |
| **PF-P7A-93** · **GEPLANT** | P7A.14.6 | Einfache und anspruchsvolle Aufgabe mit A und B vergleichen |
| **PF-P7A-94** · **GEPLANT** | P7A.14.6 | Bei C Einsatz oder Verzicht begründen, OQ-24 offen |
| **PF-P7A-95** · **GEPLANT** | P7A.14.7 | A/B/C mit gleicher Modellversion, nur Anweisungen variieren |
| **PF-P7A-96** · **GEPLANT** | P7A.14.7 | Bildmodelle getrennt prüfen, kein automatischer Folgelauf |
| **PF-P7A-97** · **GEPLANT** | P7A.14.8 | Sechs Gesamtbilder gegenüber 18 Abschnitten samt Übergängen bewerten |
| **PF-P7A-98** · **GEPLANT** | P7A.14.8 | C mit und ohne Mangel, gemeinsame Ausgangskosten einmal zählen |
| **PF-P7A-99** · **GEPLANT** | P7A.14.9 | Anspruchsvolle Erstumsetzung im gleichen Rahmen vergleichen |
| **PF-P7A-100** · **GEPLANT** | P7A.14.9 | Einfache Aufgabe, Modellzuordnung und Nacharbeit je Variante ausweisen |
| **PF-P7A-101** · **GEPLANT** | P7A.14.10 | Bekannten kritischen Fehler samt möglichem Übersehen gesondert ausweisen |
| **PF-P7A-102** · **GEPLANT** | P7A.14.10 | Zulässige Gestaltung als Kontrolle, Zusatzfund prüfen, Doppelmeldungen bündeln |
| **PF-P7A-103** · **GEPLANT** | P7A.14.11 | Geänderte Leistungszusage und Layoutfehler erkennen |
| **PF-P7A-104** · **GEPLANT** | P7A.14.11 | Nach zwei automatischen Runden ungeklärt, Freigabe gesperrt |
| **PF-P7A-105** · **GEPLANT** | P7A.14.12 | Ausfall, Timeout und Wiederanlauf ohne doppelte Wirkung simulieren |
| **PF-P7A-106** · **GEPLANT** | P7A.14.12 | Budgetstopp und Preisanstieg prüfen, Simulation und Realnachweis trennen |
| **PF-P7A-107** · **GEPLANT** | P7A.14.13 | Drei einzeln auffindbare Projekte, simulierte Bestellung und interner Abschluss |
| **PF-P7A-108** · **GEPLANT** | P7A.14.13 | Rollen- und Schrittkosten einmal erfassen, fiktiver Auftrag ohne Umsatz |
| **PF-P7A-109** · **GEPLANT** | P7A.14.14 | Drei von zehn oder zwei von zehn vergleichbar, korrekt anrechnen |
| **PF-P7A-110** · **GEPLANT** | P7A.14.14 | Keine automatische Erweiterung, Ausgabe oder Aktivierung, Historie sichtbar |

Querschnitt: Abgleich mit [PF-P6-10](P6-KI-Rollen.md#geplante-prüffälle-konzept--nicht-implementiert), [PF-P7-18](P7-Modelle-und-Kosten.md#geplante-prüffälle-konzept--nicht-implementiert) und [PF-P5-10](P5-Aenderungen.md) (Mietbeginn / Reservierung).