# MAGICKS · P7B · Testlabor und Wirtschaftlichkeit

**Stand:** P7B.1–P7B.27 dokumentiert · Entscheidungs-Snapshot **2026-12-30** · **Ausführung ausstehend**
**Typ:** Planungsdokument — **keine** Implementierung, **keine** Testläufe, **keine** Budgetfreigabe durch diese Doku

Die 27 abgestimmten Planungspunkte beschreiben, wie MAGICKS künftig testen, messen und Empfehlungen beurteilen soll. Alle fachlichen Prüffälle sind **GEPLANT**. Die praktische Durchführung, die Auswahl produktiver Konfigurationen und der Abschluss der Gesamtphase sind offen.

**Wichtig für den Owner.** Im geplanten Testlabor führt der Weg von „Empfohlene Tests“ über den einzelnen Lauf zu „Ergebnisse & Empfehlungen“. Siehe [P7B.14](#p7b14--wer-schreibt-die-website-texte) für die ausstehende Rollenwahl (**OQ-24**), [P7B.20](#p7b20--ausfälle-und-betriebserfahrung) für den verworfenen Störungssimulator und [P7B.27](#p7b27--ergebnisse-und-empfehlungen) für die abschließende Entscheidung je Empfehlung.

**Vorgänger:** [P7A.14](P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung) (Kandidaten, fünf Stufen) · Register [DEC-P7B-1-001](../decisions/REGISTER.md#dec-p7b-1-001) … [DEC-P7B-27-001](../decisions/REGISTER.md#dec-p7b-27-001)

---

## Gemeinsamer Rahmen für die Fachquelle

- **Ort.** Master Admin → AI Center → Test Studio (Testlabor). „Empfohlene Tests“ und „Ergebnisse & Empfehlungen“ gehören zur bestehenden Seite. Die sieben fachlichen Seiten des AI Centers bleiben erhalten. Die Konfiguration von Rollen, Instruktionen, Skills und Playbooks bleibt versioniert und folgt [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration). Im Master Admin bleiben die freigegebenen Abläufe und die tatsächliche Ausführung je Auftrag einsehbar. Kein zweiter Editor im Testlabor.
- **Freiwilligkeit.** Empfohlene Vergleiche und persönliche Bewertungen lassen sich ohne Bestätigungszwang verschieben oder überspringen. Ein übersprungener Vergleich bleibt auffindbar und gilt weder als durchgeführt noch als bestanden. Pflicht-QA und bestehende Freigaben bleiben verbindlich.
- **Fünf empfohlene Stufen gemäß [P7A.14.14](P7A-Evaluierung.md#p7a1414--testumfang-und-reihenfolge).** Kostenfreie technische Prüfungen und Simulationen, gezielte Modell- und Skillvergleiche, drei fiktive Projekte, optional insgesamt zehn, danach optional insgesamt 30, 50 oder 100 Websites. Vergleichbare Projekte einmal anrechnen. Bei drei geeigneten Projekten fehlen noch sieben bis zur Zehnerstufe. Bei zwei fehlen acht. Wiederholungen zählen nicht als weitere Websites. Jede Erweiterung wird eigens entschieden.
- **Isolation.** Für den fachlichen Test dieselbe Anwendungslogik wie für das Produkt vorsehen. Der Server trennt Test und Betrieb. Nur zulässige Daten. Keine echte Bestellung, Zahlung, Rechnung, Vertragswirkung, Domainregistrierung, Kundenmail, Veröffentlichung, Mietaktivierung oder Änderung an echten Kundendaten. Simulierte Vorgänge fließen weder in Umsatz und Akquise noch in Kundenkontingente oder produktive Abrechnung ein.
- **Kontrolle.** Reale Testausgaben nur nach ausdrücklicher Freigabe des separaten Testbudgets und über erlaubte Wege. OpenRouter bleibt zum geplanten Start die einzige externe Modellanbindung über das MAGICKS AI Gateway. Promptfoo nur gezielt lokal und ohne Telemetrie, Langfuse bleibt Reserve. Keine Aktivierung aus Testbefunden.
- **Vergleichbarkeit.** Ausgangsdaten, Aufgaben, Versionen, Playbooks, tatsächliche Rollen, Modelle, Skills und Werkzeuge je Lauf nachvollziehbar halten. Gleiche Bedingungen für den jeweiligen Vergleich herstellen und Abweichungen offenlegen. Fehlende Messwerte als ausstehend kennzeichnen. Standardwerte, Vorschläge und Beispiele begründen keine Freigabe.

**Abgrenzung:** [P7A](P7A-Evaluierung.md) = Vorprüfung und Kandidaten (**fachlich abgeschlossen**). **P7B** = Planung Testlabor und Wirtschaftlichkeit (**dieses Dokument**). **Ausführung** kostenpflichtiger Vergleiche und produktive Aktivierung **ausstehend** — gesonderte Owner-Freigabe.

---

## P7B.1 · Bewertung im Testlabor

**BESCHLOSSEN (Konzept)** · [DEC-P7B-1-001](../decisions/REGISTER.md#dec-p7b-1-001) · **PF-P7B-01** · **GEPLANT**

Technische und automatische Qualitätsprüfungen sowie eine unabhängige KI-Bewertung dort vorsehen, wo sie fachlich sinnvoll und budgetiert ist. Die freiwillige persönliche Bewertung mit Anmerkungen und Verbesserungsvorschlägen getrennt anzeigen. Je Rolle geeignete Kriterien verwenden. Bei Blindvergleichen erst nach dem eigenen Urteil auflösen, welche Konfiguration dahintersteht. Wer die Bewertung auslässt, erhält keine erfundene persönliche Note. Empfehlungen ändern keine aktive Konfiguration.

---

## P7B.2 · Gleiche Gewichtung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-2-001](../decisions/REGISTER.md#dec-p7b-2-001) · **PF-P7B-02** · **GEPLANT**

Alle anwendbaren Kriterien innerhalb einer Bewertung zählen gleich. Das einfache arithmetische Mittel dient zur Orientierung. Automatische und persönliche Ergebnisse getrennt halten. Schwächen und kritische Fehler einzeln hervorheben. Kosten und Geschwindigkeit separat ausweisen. Keine Prozentgewichtung und keine Einstellung dafür.

---

## P7B.3 · Einheitliche Bewertungsskala

**BESCHLOSSEN (Konzept)** · [DEC-P7B-3-001](../decisions/REGISTER.md#dec-p7b-3-001) · **PF-P7B-03** · **GEPLANT**

| Sterne | Bedeutung |
| ---: | --- |
| 1 | Mangelhaft, grundlegende Fehler |
| 2 | Schwach, erheblicher Verbesserungsbedarf |
| 3 | Solide, Erwartungen erfüllt |
| 4 | Sehr gut, Erwartungen übertroffen |
| 5 | Hervorragend, außergewöhnliche Qualität |

Die bewertende KI begründet jedes Urteil kurz und nennt bei Schwächen eine konkrete Verbesserung. Persönliche Kommentare sind freiwillig. Nicht beurteilbare Kriterien aus dem Mittel ausschließen. Liegt kein gültiger Wert vor, bleibt die Bewertung ausstehend.

---

## P7B.4 · Fehlerstufen

**BESCHLOSSEN (Konzept)** · [DEC-P7B-4-001](../decisions/REGISTER.md#dec-p7b-4-001) · **PF-P7B-04** · **GEPLANT**

Leichte Fehler wie unruhige Abstände erhalten einen Verbesserungsvorschlag. Schwere Fehler wie eine unbrauchbare Mobilansicht oder missachtete Wünsche erhalten einen deutlichen Hinweis und eine konkrete Korrekturempfehlung. Ein bestätigter kritischer Fehler wie ein defektes Kontaktformular, erfundene Preise oder eine gravierende Sicherheitslücke lässt den betroffenen Lauf unabhängig vom Durchschnitt durchfallen. Das Ergebnis bleibt nachvollziehbar. Ein fehlgeschlagener Lauf schließt ein Modell oder einen Skill nicht dauerhaft aus.

---

## P7B.5 · Freiwillige Wiederholungen

**BESCHLOSSEN (Konzept)** · [DEC-P7B-5-001](../decisions/REGISTER.md#dec-p7b-5-001) · **PF-P7B-05** · **GEPLANT**

Ein Lauf dient dem ersten Eindruck. Bei vielversprechenden Kandidaten sind insgesamt drei vergleichbare Läufe empfohlen. Fünf können Schwankungen erkennbarer machen, zehn oder mehr kommen bei besonderen Auffälligkeiten infrage. Das sind Orientierungen ohne Mindestzahl, Automatik oder statistisches Gütesiegel. Je Gruppe Anzahl, mittlere Qualität, bestes und schlechtestes Ergebnis, Streuung, Fehlerhäufigkeit, mittlere Laufzeit sowie durchschnittliche und gesamte Kosten anzeigen.

---

## P7B.6 · Kostenkontrolle vor und während des Laufs

**BESCHLOSSEN (Konzept)** · [DEC-P7B-6-001](../decisions/REGISTER.md#dec-p7b-6-001) · **PF-P7B-06** · **GEPLANT**

Vor dem Start eine Kostenübersicht je Arbeitsschritt und insgesamt aus geeigneten Messwerten und aktuellen Modellpreisen anzeigen. Fehlende Grundlagen und Unsicherheit offenlegen. Restbudget und optionales Limit pro Lauf berücksichtigen. Ausgaben und verfügbares Budget während des Laufs aktualisieren, rechtzeitig warnen und vor jedem kostenpflichtigen Versand auf Deckung prüfen. Kein automatisches Aufstocken. Innerhalb des bereits freigegebenen Rahmens überflüssige Bestätigungsdialoge vermeiden. Kostenfreie Simulationen bleiben möglich.

---

## P7B.7 · Unterbrechen und wiederaufnehmen

**BESCHLOSSEN (Konzept)** · [DEC-P7B-7-001](../decisions/REGISTER.md#dec-p7b-7-001) · **PF-P7B-07** · **GEPLANT**

Pausieren, fortsetzen, abbrechen, einzelne Schritte oder den gesamten Test erneut ausführen und für eine andere Konfiguration duplizieren. Bei drohender Budgetüberschreitung vor dem nächsten kostenpflichtigen Versand pausieren. Weiter erst bei ausreichender Deckung und gültiger Freigabe. Bereits angefallene Kosten und verwertbare Ergebnisse bleiben bei Abbruch nach den Aufbewahrungsregeln sichtbar.

Vor Wiederaufnahme den letzten gültigen Stand, Auftrag, Fassung, Mandant, Rechte, Sperren, Wege, Budget, Zeitfenster und bisherige Wirkung prüfen. Nur kompatible Zwischenergebnisse wiederverwenden. Bei unklarem Ausgang gelten die Sperr- und Abgleichregeln aus P7A.13.5. Kein erneuter kostenpflichtiger Versuch auf Verdacht.

---

## P7B.8 · Aufbewahrung und Speicherbedarf

**BESCHLOSSEN (Konzept)** · [DEC-P7B-8-001](../decisions/REGISTER.md#dec-p7b-8-001) · **PF-P7B-08** · **GEPLANT**

| Inhalt | Vorgesehene Standardeinstellung |
| --- | --- |
| Bewertungen, Ergebnisse, Kosten, Laufzeiten, Modell-, Skill- und Versionsangaben, persönliche Notizen | Dauerhaft im zulässigen Rahmen |
| Generierte Bilder, Testwebsites, Screenshots | 90 Tage |
| Ausführliche technische Protokolle | 30 Tage |

Zentral anpassbare Fristen, manuelles Löschen, automatische Bereinigung, Speicherverbrauch und Kostenübersicht vorsehen. Besonders gelungene Projekte können als Favoriten dauerhaft erhalten werden, soweit zulässig. Bereinigte Projekte behalten erlaubte historische Kennzahlen. Entfernte Dateien stehen nicht mehr zum Betrachten oder Wiederverwenden bereit. Für personenbezogene Daten gelten die in P12 zu klärenden Regeln auch bei Notizen und Favoriten. Die allgemeinen Vorgaben sind vereinbart, OQ-22 bleibt für die offenen Lösch- und Datenschutzdetails bestehen.

---

## P7B.9 · Drei Gesprächsarten für MIA

**BESCHLOSSEN (Konzept)** · [DEC-P7B-9-001](../decisions/REGISTER.md#dec-p7b-9-001) · **PF-P7B-09** · **GEPLANT**

Im Testlabor stehen ein persönlicher Live-Chat mit MIA, vorbereitete identische Kundennachrichten und dynamische Gespräche mit einem KI-Testkunden zur Wahl. Den vollständigen Gesprächsverlauf im zulässigen Rahmen nachvollziehbar machen. Die Kunden-KI ist auf das Testlabor beschränkt. Ihre Kosten separat und genau einmal erfassen.

MIA hat unter den empfohlenen Vergleichen die höchste Priorität. Für M1 bis M4 dieselben bestätigten Fakten, gültigen Produktinformationen, Backend- und Pricebook-Daten verwenden. M1 ist Standard ohne Zusatzhilfen, M2 dasselbe Modell mit Hilfen, M3 Premium ohne, M4 dasselbe Premiummodell mit Hilfen. Nur freigegebene beratungsrelevante Ausschnitte etwa aus Taste und Marketing einbeziehen. MIA erhält dadurch keine Ausführungsrechte der Fachrollen. Zunächst blind beurteilen. Natürlichkeit, Fachlichkeit, Kundenverständnis, Verkauf, Einwandbehandlung und kreative Beratung beurteilen. Antwortzeit und Kosten pro Gespräch einschließlich Fehlversuchen separat erfassen.

---

## P7B.10 · Individuelle KI-Testkunden

**BESCHLOSSEN (Konzept)** · [DEC-P7B-10-001](../decisions/REGISTER.md#dec-p7b-10-001) · **PF-P7B-10** · **GEPLANT**

Vorgefertigte, selbst angelegte, bearbeitbare und zufällig erzeugte fiktive Profile speichern und wiederverwenden. Branche, Persönlichkeit, technisches Verständnis, Budget, Designwünsche, Besonderheiten, Einwände, Sprache und Schwierigkeit abbilden. Gesprächslänge und Ausgaben begrenzen. Dasselbe Profil lässt sich mit anderen MIA-Konfigurationen erneut verwenden. MIA erhält keinen Zugriff auf das verdeckte Profil. Sie erfährt die Angaben erst im Gespräch. Die Kunden-KI darf dynamisch reagieren oder ohne Abschluss gehen. Eine unabhängige Bewertung prüft ehrliche, bedarfsgerechte Beratung. Ein Abschluss allein genügt nicht.

---

## P7B.11 · Übergabeprüfung bei MIA

**BESCHLOSSEN (Konzept)** · [DEC-P7B-11-001](../decisions/REGISTER.md#dec-p7b-11-001) · **PF-P7B-11** · **GEPLANT**

Im gewählten MIA-Test die Übergabe an die Folgerollen prüfen. Bei simulierten Kunden dafür verdecktes Profil, tatsächlichen Gesprächsverlauf und strukturierte Übergabe zusammen betrachten. Erkanntes, übersehene Angaben, versäumte sinnvolle Rückfragen, Missverständnisse, erfundene Wünsche und eigene Vorschläge von MIA unterscheiden. Bestätigte Vorgaben, offene Punkte und Ideen getrennt übergeben. Was der Kunde trotz angemessener Nachfrage nicht preisgibt, führt zu keinem Abzug. Ein unverbindlicher Stilwunsch darf nicht als Pflicht für alle drei Richtungen erscheinen.

---

## P7B.12 · Unternehmens- und Branchenrecherche

**BESCHLOSSEN (Konzept)** · [DEC-P7B-12-001](../decisions/REGISTER.md#dec-p7b-12-001) · **PF-P7B-12** · **GEPLANT**

Bekannte Unternehmen, kleine Betriebe mit wenigen öffentlichen Informationen und fiktive Unternehmen vergleichen. Zusätzlich Namensgleichheit und widersprüchliche Angaben prüfen. Quellen samt Aktualität, bestätigte Daten, Einschätzungen, Widersprüche und offene Fragen unterscheiden. Einschätzen, ob Branche, Zielgruppe, Alleinstellungsmerkmale und Wettbewerb richtig verstanden sind und sich die Erkenntnisse für Gestaltung, Verkaufswirkung und Research Brief lohnen.

R1 nutzt die native Suche, R2 GPT Researcher, R3 bevorzugt native Suche mit gezielter Vertiefung bei Lücken. R4 mit Firecrawl bleibt eine bedingte Option für schwer zugängliche Inhalte unter Lizenzvorbehalt. Gleiche Ausgangsdaten, Fragestellung und Budgetgrenze. Der Art Director verantwortet die Recherche. MIA klärt Kundenangaben. Je Variante gilt ein gemeinsamer Research Brief für die drei Richtungen. Vertiefung, Kosten und Nutzen zeigen. Vorhandene Grenzen kumuliert beachten.

---

## P7B.13 · Art Direction und Vielfalt

**BESCHLOSSEN (Konzept)** · [DEC-P7B-13-001](../decisions/REGISTER.md#dec-p7b-13-001) · **PF-P7B-13** · **GEPLANT**

Jeden Entwurf einzeln und die Dreierauswahl als Ganzes beurteilen. Ästhetik, Kreativität, Eigenständigkeit, Farben, Typografie, Markenwirkung, Branche, Zielgruppe, Verkaufspsychologie, Kundenwünsche und typische KI-Muster prüfen. Ein bloßer Farbwechsel ergibt keine neue Gestaltungsidee. Alle drei Varianten nebeneinander und vergrößert zeigen. Modelle und Skills beim Blindvergleich verdecken.

Den Vergleich T1 MAGICKS allein, T2 bevorzugt mit Taste 2.6, T3 mit Anthropic frontend-design und T4 mit UI UX Pro Max vom Kontextvergleich trennen. Bei einem vollständigen internen T1–T4-Vergleich entstehen je drei Entwürfe, also zwölf in der ersten Runde. Der Kunde sieht drei. Im Kontextvergleich steht A für einen gemeinsamen und B für drei getrennte kreative Kontexte desselben Art Directors. B bleibt bevorzugt. Eine gemeinsame Faktenbasis, je Idee ein Creative Brief. Ausschlüsse gelten für alle drei Entwürfe, eine gewünschte Stilprobe belegt einen Platz.

---

## P7B.14 · Wer schreibt die Website-Texte?

**BESCHLOSSEN (Konzept)** · [DEC-P7B-14-001](../decisions/REGISTER.md#dec-p7b-14-001) · **PF-P7B-14** · **GEPLANT**

**OQ-24 · Vergleich ausstehend · Produktive Rollenwahl offen.** MIA sammelt Fakten. Der Art Director verantwortet in jeder Variante den Content Brief. Die vier festen Rollen bleiben MIA, Art Director, Website Developer und unabhängige QA. Für die spätere Erprobung von B und C dieselbe versionierte fünfte Testrolle mit Instruktionen, zugeordneten Fähigkeiten, Modellkonfiguration, Aufgaben und Übergaben planen. Diese fünfte Rolle ist zunächst nur für das Testlabor vorgesehen. Sie setzt weder einen eigenen Server noch ein bestimmtes zusätzliches Modell voraus.

| Variante | Zu prüfende Arbeitsteilung |
| --- | --- |
| A | Art Director und Website Developer teilen sich die Textarbeit. |
| B | Ein Content Specialist schreibt die Texte bei jedem Projekt. |
| C | Der Content Specialist wird nach Umfang und Komplexität zugeschaltet. Vorgesehene und tatsächliche Beteiligung mit Grund zeigen. |

C bleibt gemäß DEC-P7A-14-006 der bevorzugte Testkandidat. B wird als mögliche einfachere feste Arbeitsteilung ausdrücklich mitgeprüft. Einfache und anspruchsvolle Fälle getrennt auswerten. Fakten, Aufgabe, Marke, Sprachen und Zielgruppe konstant halten. MAGICKS und Taste Copy als Grundlage, Marketing Skills gezielt für Verkaufswirkung. Natürlichkeit, Lesbarkeit, Zielgruppenansprache, Markensprache, Originalität, Faktentreue, SEO/GEO, Lokalisierung, Zusammenspiel mit Design und generische Floskeln prüfen. Nacharbeit, Dauer, Token und Gesamtkosten erfassen. Startseitentexte je Vorschau und vollständige Texte separat beurteilen. Nur die gewählte Richtung nach simulierter Bestellung und Zahlungsmittelprüfung vollständig ausarbeiten.

**Sichtbarkeit im Master Admin.** Unter „Empfohlene Tests“ ist „OQ-24 · Wer schreibt die Website-Texte?“ vor dem ersten Lauf sowie nach Verschieben, Überspringen und Abschluss auffindbar. Teststand, ausstehende oder vorliegende Empfehlung, ausdrückliche Rollenwahl des Owners, Architekturabgleich und tatsächlich aktive Fassung auseinanderhalten. „Ergebnisse & Empfehlungen“ verweist auf denselben Vorgang. Ein abgeschlossener Test schließt OQ-24 nicht.

Nach der ausdrücklichen Auswahl folgt ein eigener Auftrag, die gesamte Architektur auf betroffene Aussagen zu prüfen. P4, P4B, P6, P7, P7A, P7B, Rollen und Rechte, Skills, Übergaben, Playbooks einschließlich Schritt 6 und 11, Modelle, Kosten, AI Center, Admin-Hilfe, Masterplan, Register und Prüffälle abgleichen. Nur betroffene Festlegungen ändern und frühere Entscheidungen nachvollziehbar kennzeichnen. Produktive Freigabe und Aktivierung bleiben separate Vorgänge.

---

## P7B.15 · Bildgenerierung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-15-001](../decisions/REGISTER.md#dec-p7b-15-001) · **PF-P7B-15** · **GEPLANT**

Die Bewertung nach Anwendung trennen. Website-Vorschauen, fotorealistische Unternehmensbilder, Produktdarstellungen, Lifestyle- und Werbemotive, Illustrationen und Grafiken, Logos, Bearbeitung vorhandener Kundenbilder und zusammenhängende Bildserien jeweils gesondert vergleichen. Zuerst beim gleichen Bildmodell A direkte Anweisung, B mit imagegen-skills und C bevorzugt mit imagegen-skills und individuellem Creative Brief prüfen. Erst danach die gewählte Vorgehensweise je Zweck mit geeigneten freigegebenen Bildmodellen von Google und OpenAI vergleichen. Gleiche freigegebene Referenzen und Anweisungen verwenden. Technische Abweichungen offenlegen.

Bildqualität, Originalität, Markentreue, je nach Aufgabe Fotorealismus, Serienkonsistenz und gezielte Bearbeitung prüfen. Je Ergebnis zusätzlich „direkt verwendbar“, „nach Bearbeitung verwendbar“ oder „unbrauchbar“ anzeigen. Zeit und Kosten pro tatsächlich nutzbarem Ergebnis inklusive Fehlversuchen und Nacharbeit ausweisen. Ohne nutzbares Ergebnis bleiben Kosten sichtbar und ein Stückpreis entfällt. Keine automatische Modellwahl.

---

## P7B.16 · Website-Vorschauen und Kaufinteresse

**BESCHLOSSEN (Konzept)** · [DEC-P7B-16-001](../decisions/REGISTER.md#dec-p7b-16-001) · **PF-P7B-16** · **GEPLANT**

Die spätere Kundenansicht mit scrollbarer und vergrößerbarer Vorschau für Desktop und Smartphone nachbilden. Drei Designrichtungen nebeneinander und die internen Verfahren A/B/C blind vergleichen. Sechs Darstellungen liefern bis zu 18 Ansichten. A teilt sechs Gesamtbilder in je drei Abschnitte. B generiert 18 Abschnitte einzeln. C startet bevorzugt mit sechs Gesamtbildern und erneuert nur nachweislich mangelhafte Abschnitte. Bei gemeinsamer Basis von A und C die Ausgangskosten in beiden Vergleichen zeigen, im Testbudget genau einmal zählen. Tatsächliche Aufrufe zählen. Ohne Mangel bleibt der Nutzen einer Nachbesserung ungetestet.

Schärfe, Lesbarkeit, Übergänge, Konsistenz zwischen Geräten, Farben, Schriften, Bildsprache, Umsetzbarkeit, Überzeugungskraft, Zeit und Gesamtkosten beurteilen. Freiwillige persönliche Frage „Würdest du als Kunde aufgrund dieser Vorschau eine Website bei MAGICKS bestellen?“ mit „Ja, definitiv“, „Wahrscheinlich“, „Unentschlossen“, „Eher nicht“ und „Nein“. Getrennt von der fachlichen Bewertung und der realen Abschlussquote erfassen.

---

## P7B.17 · Umsetzung durch den Website Developer

**BESCHLOSSEN (Konzept)** · [DEC-P7B-17-001](../decisions/REGISTER.md#dec-p7b-17-001) · **PF-P7B-17** · **GEPLANT**

A nutzt Standard für alle Modellaufgaben, B durchgehend Premium und C bevorzugt Premium für anspruchsvolle Erstumsetzungen, komplexe Unterseiten, aufwendige Animationen und schwierige Korrekturen sowie Standard für einfache Modellaufgaben. Strukturierte Änderungen möglichst regelbasiert. C verwendet dieselben Modellversionen wie A und B. Entwurf, Briefs, Inhalte, Referenzen, Skills, technische Vorgaben und wiederverwendbare Funktionen gleich halten. Geplante und tatsächliche Modellwahl je Schritt festhalten.

Gewählten Entwurf und programmierte Website nebeneinander, per Schieberegler und mit markierten visuellen Unterschieden vergleichen. Abweichungen fachlich einordnen. Die isolierte Website auf Desktop, Tablet und Smartphone interaktiv prüfen. Entwurfstreue, individuelle Unterseiten, mobile Darstellung, Animationen, Bedienung, Funktion, Performance, Barrierefreiheit, Codequalität und Wartbarkeit bewerten. Erststand und Stand nach unabhängiger QA und Korrekturen separat beurteilen. Nacharbeit, Zeit und Kosten je Aufgabe erfassen. Der Developer erteilt keine eigene Live-Freigabe.

---

## P7B.18 · Unabhängige Qualitätssicherung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-18-001](../decisions/REGISTER.md#dec-p7b-18-001) · **PF-P7B-18** · **GEPLANT**

Identische technische Prüfungen und eigene Prüfkontexte einsetzen. A prüft mit demselben geeigneten Modell wie der Developer, B mit einem anderen leistungsfähigen Modell, C bevorzugt risikogerecht mit Werkzeugen und geeigneter KI. Bei anspruchsvoller Erstumsetzung ein anderes geeignetes Modell bevorzugen. Kein Zwang zu einem zweiten Anbieter.

In isolierten Testwebsites gezielt bekannte Mängel vorsehen und die Fehlerliste bis zur Auswertung verbergen. Beispiele sind fehlerhafte Formulare, Rufnummern, Navigation, Übersetzungen, Bilder, Kontraste, Animationen, mobile Layouts und Abweichungen vom Entwurf. Fehlerfreie Kontrollfälle für Fehlalarme einbeziehen. Zusätzliche echte Funde validieren, doppelte Meldungen zusammenführen. Erkannte und übersehene Testfehler, Erkennungsquote, übersehene kritische Fälle, Fehlalarme, Zeit und Kosten inklusive Klärung zeigen.

Je Befund Screenshot soweit sinnvoll, Beschreibung, Schwere und Korrekturverlauf einsehen. Die QA meldet, das Backend weist die Nacharbeit zu. Nach jeder Korrektur den ursprünglichen Fehler und mögliche Folgen in anderen betroffenen Abläufen erneut prüfen. Kritische Befunde sperren die Freigabe.

---

## P7B.19 · Übersetzung und Gegenprüfung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-19-001](../decisions/REGISTER.md#dec-p7b-19-001) · **PF-P7B-19** · **GEPLANT**

A übersetzt mit Standard, B mit Premium, C bevorzugt abhängig von der Komplexität und mit Premium für anspruchsvolle Fach- und Marketingtexte. Alle Varianten erhalten eine unabhängige Premiumgegenprüfung direkt gegen die freigegebene Quelle. Bei B prüft ein anderes Premiummodell, bei C möglichst ein anderes geeignetes freigegebenes Modell. Gleiche Quellen, Zielsprachen, Regionen, Begriffe und Markenregeln, Prüfmodell möglichst konstant.

Im Testlabor Original, Übersetzung, optionale deutsche Rückübersetzung als Orientierung, verständliche deutsche Fehlererklärungen, Korrekturvorschläge und Endfassung zeigen. Eine Rückübersetzung ersetzt die Gegenprüfung nicht. Bedeutung, Grammatik, Natürlichkeit, kulturelle Wirkung, Fachlichkeit, Verkaufston, Auslassungen, erfundene Angaben, Preise, Zeiten, Fristen, Leistungsumfang, Schlüssel, Platzhalter und visuelle Darstellung prüfen. Vorbereitete Testfehler gesondert markieren. Je Sprache Erstfassung, erkannte, übersehene, korrigierte, neu verursachte und verbleibende Fehler, Zeit, Runden und Kosten erfassen.

Für jede neue oder geänderte Website-Übersetzung in allen Paketen gelten technische, sprachliche und visuelle Prüfung sowie höchstens zwei automatische Korrekturrunden. Ungeklärte oder kritische Fälle bleiben gesperrt. Kritische Rechts- und Vertragstexte benötigen zusätzlich menschliche Freigabe. Die risikobasierte Prüfung der MIA-Chats bleibt unverändert.

---

## P7B.20 · Ausfälle und Betriebserfahrung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-20-001](../decisions/REGISTER.md#dec-p7b-20-001) · **PF-P7B-20** · **GEPLANT**

**Ein eigener Störungssimulator im Testlabor wurde abgelehnt.** Keine Bedienelemente zum künstlichen Abschalten von Modellen oder Anbietern, Manipulieren von Preisen oder Erzeugen von Ausfällen einplanen. Vorhandene Betriebsprotokolle und das AI Center sollen reale Vorfälle für spätere Verbesserungen nutzbar machen.

Die sechs in P7A.14.12 vorgesehenen technischen Prüffälle bleiben dokumentiert. Sie betreffen Modell- und OpenRouter-Ausfall, unklaren Ausgang nach Zeitüberschreitung, fehlendes Budget, Preisanstieg und Wiederanlauf. Die dort vorgesehene kostenfreie technische Simulation begründet keine eigene Oberfläche. Erfahrungen ersetzen fehlende Nachweise nicht. Kein automatischer Anbieterwechsel und keine Wiederholung auf Verdacht. Die deaktivierte Ausnahme aus Audit 02 bleibt deaktiviert. OQ-25 bleibt offen.

---

## P7B.21 · Vollständige Praxistests

**BESCHLOSSEN (Konzept)** · [DEC-P7B-21-001](../decisions/REGISTER.md#dec-p7b-21-001) · **PF-P7B-21** · **GEPLANT**

Die drei freiwilligen Projekte sind ein Handwerksbetrieb für eine einfache Website, eine Fahrzeugvermietung mit Katalog und individueller Gestaltung sowie ein Luxushotel mit Mehrsprachigkeit, Animationen und anspruchsvoller Bildsprache. Keine zusätzlichen Buchungs-, Vermietungs- oder Zahlungsprodukte daraus ableiten.

Der Owner kann den Kunden persönlich spielen oder den KI-Testkunden innerhalb der vereinbarten Grenzen die Kundenentscheidungen einschließlich Entwurfswahl und Änderungswünschen übernehmen lassen. Das ersetzt keine echte menschliche Pflichtfreigabe. Beide Modi bilden die Kundenreise nach dem bestehenden Playbook ab. Beratung, simulierte Verifizierung, Recherche, drei Entwürfe, Prüfung, Auswahl, simulierte Bestellung und Zahlungsmittelprüfung, Vollproduktion der gewählten Richtung, isolierte Programmierung, QA und nötige Nacharbeit bis zum geprüften internen Stand oder dokumentierten Hindernis. Keine echte Kundenwirkung.

Qualität, Eigenständigkeit, Dauer einschließlich Wartezeiten, Akquise- und Produktionskosten, Korrekturen, Ursachen und menschliche Eingriffe je Projekt ausweisen. Echte Testausgaben von simulierten und unbekannten Beträgen unterscheiden.

---

## P7B.22 · Laufende Kundenänderungen

**BESCHLOSSEN (Konzept)** · [DEC-P7B-22-001](../decisions/REGISTER.md#dec-p7b-22-001) · **PF-P7B-22** · **GEPLANT**

Die Testwebsites weiterverwenden und den Zustand nach dem Live-Gang simulieren. Einfache Kontaktdatenänderungen, neue Textabschnitte, zusätzliche Unterseiten, Bildtausch, mehrsprachige Anpassungen, Sammelaufträge, Terminierung, gezielte Rücknahme und Reklamationen wegen MAGICKS-Fehlern prüfen. Die Beispiele legen keine pauschale Klassifizierung fest. Strukturierte Felder möglichst technisch ändern. KI nur dort einsetzen, wo sie einen konkreten Nutzen hat.

MIA-Verständnis, Einstufung, Restkontingent, Zusatzkosten, Freigaben, Preis- und Paketgrenzen, Designkontinuität, Prüfergebnis, Seiteneffekte und Aufwand prüfen. Kommerzielle Bestätigung und Veröffentlichung getrennt simulieren. Für denselben Auftrag nur einmal verbrauchen, Reservierungen berücksichtigen und MAGICKS-Fehler nicht dem Kunden anlasten. Die Werte dienen späteren Entscheidungen zu Fair Use, Kontingenten und Paketen.

---

## P7B.23 · Korrekturen vor Erstveröffentlichung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-23-001](../decisions/REGISTER.md#dec-p7b-23-001) · **PF-P7B-23** · **GEPLANT**

Die gebündelte Phase nach Bestellung und vor Erstveröffentlichung separat testen. Zufriedenheit ohne Änderungswunsch, kleine Anpassungen, mehrere gebündelte Wünsche, wiederholte Meinungswechsel, grundlegender Designwechsel und MAGICKS-Fehler betrachten. Kosten, Bearbeitungszeit und tatsächlich nötige Runden messen. ONE 1, BUSINESS 2 und PRO 3 Runden bleiben **Planwerte**.

Abweichungen vom vereinbarten Entwurf und eigene Fehler kostenfrei korrigieren, ohne Kundenkorrekturrunden zu verbrauchen. Grundlegende Designwechsel separat einordnen. Das erste Monatskontingent bleibt unberührt. Akquisekorrekturen, interne QA-Schleifen und spätere laufende Änderungen getrennt halten. OQ-07 bleibt offen.

---

## P7B.24 · Wirtschaftlichkeit der Erstellung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-24-001](../decisions/REGISTER.md#dec-p7b-24-001) · **PF-P7B-24** · **GEPLANT**

Nach jedem vollständigen Praxistest die Erstellungskosten nach Bestellung automatisch auswerten. Recherche, Texte, Bildproduktion, Programmierung, QA, technische Nacharbeit und Kundenkorrekturen getrennt zeigen. Die Summe folgt den einmalig zugeordneten tatsächlichen Vorgängen. Akquise, laufender Betrieb, spätere Änderungen und eigenständige Zusatzleistungen separat ausweisen.

| Paket | Zielkosten | Harte Produktionsobergrenze |
| --- | ---: | ---: |
| ONE | 5 € | 10 € |
| BUSINESS | 10 € | 20 € |
| PRO | 20 € | 35 € |

Die Werte sind **Planwerte** aus P7.7. Grün bis einschließlich Ziel, Gelb oberhalb des Ziels bis einschließlich Obergrenze, Rot oberhalb der Obergrenze. Im Test die Produktionsgrenzen nur zur Einordnung simulieren. Über die Zulässigkeit eines echten Testaufrufs entscheiden das freigegebene Testbudget und geltende Laufgrenzen. Daraus folgt keine Lockerung der Produktionsregeln. OQ-21 bleibt offen.

---

## P7B.25 · Akquisekosten und Abbrüche

**BESCHLOSSEN (Konzept)** · [DEC-P7B-25-001](../decisions/REGISTER.md#dec-p7b-25-001) · **PF-P7B-25** · **GEPLANT**

Kosten je erreichter Phase bis zum Abbruch oder zur Bestellung messen. Beratung, Recherche, drei Designvorschauen und Korrekturen berücksichtigen. Keine fiktiven Kosten für nicht erreichte Schritte addieren. Kosten erfolgloser Interessenten nachvollziehbar zeigen und nur einmal einbeziehen.

Für das spätere reale Dashboard werden Abbruchpunkte und Abschlussquote ermittelt. Gewonnene Kunden und Interessenten auf denselben Zeitraum und dieselbe Vergleichsgruppe beziehen. Auf der Seite „Wirtschaftlichkeit und Kosten“ die gesamten zugehörigen KI-Akquisekosten einschließlich erfolgloser Verläufe durch die Zahl der gewonnenen Kunden derselben Vergleichsgruppe teilen. Bei null gewonnenen Kunden ist der Stückwert nicht berechenbar. Gemeinsame Akquise bei mehreren Websites eines Kunden nur einmal zählen. Werbeausgaben separat halten. Testkunden, simulierte Bestellungen und subjektive Kaufabsichten erzeugen keine produktiven Kennzahlen.

---

## P7B.26 · Wirtschaftlichkeit der laufenden Betreuung

**BESCHLOSSEN (Konzept)** · [DEC-P7B-26-001](../decisions/REGISTER.md#dec-p7b-26-001) · **PF-P7B-26** · **GEPLANT**

Die vorhandenen Testprojekte für fünf Nutzungsprofile verwenden. Passiv ohne Änderungen, gelegentliche Einzeländerungen, regelmäßige Aktualisierungen, intensive Nutzung sowie ein Grenzfall mit hoher Ausschöpfung der zu prüfenden Kontingente und Fair-Use-Annahmen. Daraus keine Aussage über die Häufigkeit solcher Profile in der realen Kundschaft ableiten.

MIA-Betreuung, Text und Bild, Entwicklung, Übersetzungen, QA, Hosting, Speicher, externe Dienste und Fehlerkorrekturen erfassen. Verursachung je Kunde und Website nachvollziehbar machen. Gemeinsame Infrastrukturkosten zentral zeigen. Messwerte und geschätzte Umlagen mit Grundlage und Zeitraum kennzeichnen. Rechnung, Umlage, Rollenansicht und Arbeitsschritt können denselben Aufwand zeigen. Diesen nur einmal summieren. Reale Betriebskosten, echte Testausgaben und simulierte Nutzung trennen. Keine Hochrechnung aus den ersten drei Projekten und keine automatische Änderung von Fair Use, Preisen oder Verträgen.

---

## P7B.27 · Ergebnisse und Empfehlungen

**BESCHLOSSEN (Konzept)** · [DEC-P7B-27-001](../decisions/REGISTER.md#dec-p7b-27-001) · **PF-P7B-27** · **GEPLANT**

**Im bestehenden Testlabor** erhält der Owner eine gemeinsame Übersicht „Ergebnisse & Empfehlungen“. Sie bündelt vorliegende Ergebnisse je Entscheidungsfrage, zum Beispiel zu MIA, Art Direction, Content Specialist, Bildgenerierung, Website Developer und Übersetzung. Die im Gespräch illustrierten Modelle und Konfigurationen sind keine ermittelten Sieger.

| Was der Owner sieht | Inhalt |
| --- | --- |
| Fragestellung und Grundlage | Varianten, verknüpfte Testläufe, verwendete Versionen, fehlende Nachweise |
| Unterschiede | Qualität, Kosten, Dauer, Fehler und Nacharbeit mit vergleichbarer Grundlage |
| Einschätzung | Begründung, Vorteile, Nachteile, Unsicherheiten und Auswirkungen auf die Architektur |
| Entscheidung | Annehmen, ablehnen oder zurückstellen. Offene Vorgänge bleiben auffindbar. |
| Konsequenz | Nötige Anpassungen gesondert festhalten. Tatsächlich aktive Fassung getrennt zeigen. |

Eine Empfehlung setzt auswertbare Ergebnisse voraus. Fehlen sie, bleibt das Ergebnis ausstehend. Die persönliche Bewertung bleibt freiwillig. Aus der Annahme folgt keine automatische Umsetzung, Aktivierung, Änderung von Agenten, Skills oder Playbooks und keine Budgetfreigabe. Erforderliche Architekturänderungen laufen anschließend über einen gesonderten Cursor-Auftrag und GitHub-Prüfung. Bei OQ-24 ist zusätzlich erkennbar, welche Variante der Owner ausdrücklich gewählt hat und ob der Architekturabgleich noch aussteht.

---

## Zuordnung Register und geplante Prüffälle

Jeder Abschnitt ist mit einem Registereintrag und einem geplanten Prüffall verknüpft. Die Spalte „Bezug“ führt zur jeweiligen Grundlage. Die Kandidaten stehen in [P7A.14](P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung). Zu P7B.13 gehören der Vergleich der Designhilfen aus [P7A.14.4](P7A-Evaluierung.md#p7a144--art-direction) und der getrennte Vergleich der kreativen Kontexte aus [P7A.14.5](P7A-Evaluierung.md#p7a145--eigenständigkeit-der-entwürfe-und-persönliche-stilberatung). Die Beispiele beschreiben erwartetes Verhalten. Messergebnisse stehen aus.

| Abschnitt | Register | Prüffall | Status | Bezug | Situation und erwartetes Verhalten |
| --- | --- | --- | --- | --- | --- |
| P7B.1 | [DEC-P7B-1-001](../decisions/REGISTER.md#dec-p7b-1-001) | **PF-P7B-01** | **GEPLANT** | [P4B.12](P4B-Skills.md#p4b12--magicks-test-studio) | Bei verdeckter Modellwahl die persönliche Bewertung auslassen. Nur die getrennte automatische Bewertung liegt vor. |
| P7B.2 | [DEC-P7B-2-001](../decisions/REGISTER.md#dec-p7b-2-001) | **PF-P7B-02** | **GEPLANT** | [P4B.12](P4B-Skills.md#p4b12--magicks-test-studio) | Bewertungen 5 und 3 ergeben 4. Unterschiedliche Kosten ändern diese Note nicht. Keine Gewichtungsregler. |
| P7B.3 | [DEC-P7B-3-001](../decisions/REGISTER.md#dec-p7b-3-001) | **PF-P7B-03** | **GEPLANT** | [P4B.12](P4B-Skills.md#p4b12--magicks-test-studio) | Eine 4 und ein nicht beurteilbares Kriterium ergeben 4. Die KI begründet ihre Wertung. Ohne gültigen Wert erscheint keine Null. |
| P7B.4 | [DEC-P7B-4-001](../decisions/REGISTER.md#dec-p7b-4-001) | **PF-P7B-04** | **GEPLANT** | [P6.9](P6-KI-Rollen.md#p69--unabhängige-qa) | Gute Gestaltung bei defektem Kontaktformular. Kritischer Befund lässt den Lauf durchfallen und bleibt neben der Note sichtbar. |
| P7B.5 | [DEC-P7B-5-001](../decisions/REGISTER.md#dec-p7b-5-001) | **PF-P7B-05** | **GEPLANT** | [P7A.14.14](P7A-Evaluierung.md#p7a1414--testumfang-und-reihenfolge) | Nach dem ersten Lauf nur zwei weitere für insgesamt drei auswählen. Keine automatische Wiederholung und nur eine gezählte Website. |
| P7B.6 | [DEC-P7B-6-001](../decisions/REGISTER.md#dec-p7b-6-001) | **PF-P7B-06** | **GEPLANT** | [P7A.11.2](P7A-Evaluierung.md#p7a112--kosten-je-ki-aufruf) | Fehlende Kostengrundlage als unsicher ausweisen. Reicht das Budget für den nächsten Aufruf nicht, erfolgt kein Versand. |
| P7B.7 | [DEC-P7B-7-001](../decisions/REGISTER.md#dec-p7b-7-001) | **PF-P7B-07** | **GEPLANT** | [P7A.13.5](P7A-Evaluierung.md#p7a135--ausfall-und-wiederaufnahme) | Beim Fortsetzen einen unklaren Vorversuch sperren und abgleichen. Nach Klärung gültige Schritte behalten und nicht doppelt bezahlen. |
| P7B.8 | [DEC-P7B-8-001](../decisions/REGISTER.md#dec-p7b-8-001) | **PF-P7B-08** | **GEPLANT** | [P4B.12](P4B-Skills.md#p4b12--magicks-test-studio) | Normales Testbild und Protokoll nach jeweils geltender Frist bereinigen. Zulässige Kennzahlen bleiben. Favoriten und Löschpflichten getrennt prüfen. |
| P7B.9 | [DEC-P7B-9-001](../decisions/REGISTER.md#dec-p7b-9-001) | **PF-P7B-09** | **GEPLANT** | [P7A.14.2](P7A-Evaluierung.md#p7a142--mia) | Den Einwand zur Website-Miete persönlich, als festes Skript und im dynamischen Gespräch testen. Nur tatsächlich angefallene Testkundenkosten ausweisen. |
| P7B.10 | [DEC-P7B-10-001](../decisions/REGISTER.md#dec-p7b-10-001) | **PF-P7B-10** | **GEPLANT** | [P7A.12.1](P7A-Evaluierung.md#p7a121--mia) | Ein fiktiver Testkunde kennt sein Budget, hat es aber noch nicht genannt. MIA darf es nicht aus einem verdeckten Profil übernehmen. |
| P7B.11 | [DEC-P7B-11-001](../decisions/REGISTER.md#dec-p7b-11-001) | **PF-P7B-11** | **GEPLANT** | [P6.10](P6-KI-Rollen.md#p610--strukturierte-übergaben) | „Vielleicht später Englisch“ bleibt offen. Ein Ausschluss von Luxus gelangt als verbindliche Vorgabe in die Übergabe. |
| P7B.12 | [DEC-P7B-12-001](../decisions/REGISTER.md#dec-p7b-12-001) | **PF-P7B-12** | **GEPLANT** | [P7A.14.3](P7A-Evaluierung.md#p7a143--unternehmens--und-branchenrecherche) | Bei einem erfundenen Unternehmen und einem Namenszwilling bleiben unbelegte Angaben offen. Keine fremden Leistungen übernehmen. |
| P7B.13 | [DEC-P7B-13-001](../decisions/REGISTER.md#dec-p7b-13-001) | **PF-P7B-13** | **GEPLANT** | [P7A.14.4](P7A-Evaluierung.md#p7a144--art-direction) | Drei fast identische Entwürfe mit guten Einzelnoten zeigen die fehlende Vielfalt in der gesonderten Gruppenbewertung. |
| P7B.14 | [DEC-P7B-14-001](../decisions/REGISTER.md#dec-p7b-14-001) | **PF-P7B-14** | **GEPLANT** | [P7A.14.6](P7A-Evaluierung.md#p7a146--content-specialist) | Bei OQ-24 A/B/C für einfache und komplexe Fälle sichtbar machen. Verschieben oder Testabschluss lässt die Wahl offen. Auch nach Auswahl erfolgt kein automatischer Rollenwechsel. |
| P7B.15 | [DEC-P7B-15-001](../decisions/REGISTER.md#dec-p7b-15-001) | **PF-P7B-15** | **GEPLANT** | [P7A.14.7](P7A-Evaluierung.md#p7a147--bildgenerierung) | Ein Fehlversuch und ein nachbearbeitetes nutzbares Bild ergeben ein nutzbares Ergebnis mit den Kosten beider Versuche und der Bearbeitung. |
| P7B.16 | [DEC-P7B-16-001](../decisions/REGISTER.md#dec-p7b-16-001) | **PF-P7B-16** | **GEPLANT** | [P7A.14.8](P7A-Evaluierung.md#p7a148--website-vorschau) | A und C teilen eine fehlerfreie Bildbasis. Einmal belasten, unbelegten Korrekturvorteil offenlassen und Kaufinteresse aus der realen Quote ausschließen. |
| P7B.17 | [DEC-P7B-17-001](../decisions/REGISTER.md#dec-p7b-17-001) | **PF-P7B-17** | **GEPLANT** | [P7A.14.9](P7A-Evaluierung.md#p7a149--website-developer) | Gleicher Entwurf in drei Vergleichsansichten. Ein mobiler Darstellungsfehler bleibt im Erststand nachweisbar, die Korrektur im Folgestand sichtbar. |
| P7B.18 | [DEC-P7B-18-001](../decisions/REGISTER.md#dec-p7b-18-001) | **PF-P7B-18** | **GEPLANT** | [P7A.14.10](P7A-Evaluierung.md#p7a1410--unabhängige-qualitätssicherung) | Verborgener Fehler und fehlerfreie Kontrolle. Doppelte Meldungen zusammenführen, zusätzliche Funde prüfen und Nebenwirkungen der Korrektur nachtesten. |
| P7B.19 | [DEC-P7B-19-001](../decisions/REGISTER.md#dec-p7b-19-001) | **PF-P7B-19** | **GEPLANT** | [P7A.14.11](P7A-Evaluierung.md#p7a1411--übersetzung) | „Ab 49 €“ wird zur Festpreiszusage. Der Fehler wird verständlich erklärt. Bleibt er nach zwei Korrekturen offen, bleibt die Freigabe gesperrt. |
| P7B.20 | [DEC-P7B-20-001](../decisions/REGISTER.md#dec-p7b-20-001) | **PF-P7B-20** | **GEPLANT** | [P7A.14.12](P7A-Evaluierung.md#p7a1412--ai-gateway-und-ausfallsicherheit) | Vorhandene sechs technische Fälle und Betriebsprotokolle nachvollziehen. Keine eigene Simulatoroberfläche und kein ungeprüfter Wiederholungsversuch. |
| P7B.21 | [DEC-P7B-21-001](../decisions/REGISTER.md#dec-p7b-21-001) | **PF-P7B-21** | **GEPLANT** | [P7A.14.13](P7A-Evaluierung.md#p7a1413--drei-freiwillige-praxistests) | Einen manuellen und einen KI-geführten Verlauf nachvollziehen. Keine echte Zahlung, Veröffentlichung, Kundenkommunikation oder Umsatzbuchung. |
| P7B.22 | [DEC-P7B-22-001](../decisions/REGISTER.md#dec-p7b-22-001) | **PF-P7B-22** | **GEPLANT** | [P5.1](P5-Aenderungen.md#p51--klassifizierung-von-änderungen) | Rufnummer in einem strukturierten Feld ändern. Den technischen Weg und eine korrekte einmalige Kontingentbehandlung im simulierten Auftrag prüfen. |
| P7B.23 | [DEC-P7B-23-001](../decisions/REGISTER.md#dec-p7b-23-001) | **PF-P7B-23** | **GEPLANT** | [P5.6](P5-Aenderungen.md#p56--korrekturen-nach-bestellung-bis-erstveröffentlichung) | Mehrere gebündelte Wünsche von einer eigenen Fehlleistung trennen. Keine Kundenrunde für die Fehlleistung, kein Abzug im ersten Monatskontingent. |
| P7B.24 | [DEC-P7B-24-001](../decisions/REGISTER.md#dec-p7b-24-001) | **PF-P7B-24** | **GEPLANT** | [P7.7](P7-Modelle-und-Kosten.md#p77--budgetverteilung) | BUSINESS mit rein fiktiven 10,00 / 10,50 / 20,00 / 20,01 € ergibt grün / gelb / gelb / rot. Keine Erhöhung des echten Testbudgets. |
| P7B.25 | [DEC-P7B-25-001](../decisions/REGISTER.md#dec-p7b-25-001) | **PF-P7B-25** | **GEPLANT** | [P7.9](P7-Modelle-und-Kosten.md#p79--deckungsbeitrag) | Akquisekosten bei Abbrüchen und null gewonnenen Kunden bleiben sichtbar. Kein Divisionsergebnis, kein simuliertes Geschäft im Dashboard. |
| P7B.26 | [DEC-P7B-26-001](../decisions/REGISTER.md#dec-p7b-26-001) | **PF-P7B-26** | **GEPLANT** | [P7A.11.1](P7A-Evaluierung.md#p7a111--hybride-kostenerfassung-und-wirtschaftlichkeitsanalyse) | Bei einer Rechnung samt Umlagen denselben Betrag nur einmal zählen. Tatsächliche und simulierte Nutzung je Profil unterscheidbar halten. |
| P7B.27 | [DEC-P7B-27-001](../decisions/REGISTER.md#dec-p7b-27-001) | **PF-P7B-27** | **GEPLANT** | [P4B.14](P4B-Skills.md#p4b14--ai-center-im-master-admin) | Annehmen, Ablehnen und Zurückstellen prüfen. Eine angenommene Empfehlung mit Architekturfolgen erzeugt dokumentierten Änderungsbedarf, aber keine Aktivierung. OQ-24 bleibt ohne ausdrückliche Auswahl offen. |
