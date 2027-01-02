# P5 · Änderungen nach Bestellung und Vertragsende

**Status:** **zur Owner-Prüfung** · P5.1–**P5.20** fachlich **beschlossen** (Konzept) · technische Umsetzung **nicht freigegeben**
**Entscheidungsdatum:** 2026-12-24 (P5 Konsolidierung)

Primäre Fachquelle für Klassifizierung von Änderungen, Kontingente, Fair Use, Erstveröffentlichung, Portalpflege, Vertragspause und Kündigung. Register: [DEC-P5-1-001](../decisions/REGISTER.md#dec-p5-1-001) ff.

**Abgrenzungen:** Erstellungs- und Akquisekosten [P2.3](P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge) · Monatskontingente [P2.4](P2-Pricebook.md#p24--ki-verbrauch-und-änderungskontingente) · Zusatzkäufe [P2.5](P2-Pricebook.md#p25--zusatzleistungen) · Akquise und Erstbau [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39) · QA [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) · Versionen [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) · Ablöse [P4.13](P4-Website-Engine.md#p413--ablöse-und-portabilität) · Korrekturschleifen produktiv [P4B.9](P4B-Skills.md#p4b9--korrekturschleifen-und-eskalation) · Projektgedächtnis [P4B.10](P4B-Skills.md#p4b10--kontextmanagement-und-ki-gedächtnis) · Verbesserung [P4B.13](P4B-Skills.md#p4b13--kontinuierliche-verbesserung).

---

## P5.1 · Klassifizierung von Änderungen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-1-001](../decisions/REGISTER.md#dec-p5-1-001))

**Zweck:** Einheitlicher Leistungskatalog mit **intelligenter Einzelfallbewertung** nach Umfang und Abhängigkeiten — nicht nur starre Keyword-Listen.

**Regeln:** Vor Beauftragung zeigt **MIA** Kategorie, voraussichtlichen Verbrauch, Restkontingent und ggf. Zusatzkosten. Kommerzielle Grenzen steuern über das **versionierte Pricebook** im Master Admin. Klassifizierungslogik nur über **Cursor und geprüften Quellcode** gemäß [P4B.5](P4B-Skills.md#p4b5--agenteninstruktionen-und-konfiguration). Interne Tokenkosten bleiben **intern**.

**Orientierungsbeispiele (nicht starr):**

| Typ | Beispiele |
| --- | --- |
| **Einfach** | Öffnungszeiten, einzelne Telefonnummer, E-Mail, Preis, Tippfehler, Bildtausch |
| **Standard** | Abschnitt neu texten, FAQ, Referenz oder Galerie ergänzen |
| **Umfangreich** | Neue Unterseite, größere Teilumgestaltung, größerer Katalogbereich |
| **Separate Leistung** | Komplettes Redesign, Sonderentwicklung |
| **Kostenfrei** | **MAGICKS-Fehler** — verbrauchen **kein** Kundenkontingent |

Paketkapazitäten (Seiten, Kataloge, …) **separat** prüfen. Eine Änderungseinheit schaltet z. B. **keine** weitere kostenpflichtige Inhaltsseite automatisch frei.

**Grenzen:** Monatsplanwerte ONE/BUSINESS/PRO für Standard (10/30/60) und umfangreich (2/5/10) aus [P2.4](P2-Pricebook.md#p24--ki-verbrauch-und-änderungskontingente) **erhalten**. Einfache Änderungen: **Fair Use** ([P5.2](#p52--fair-use-und-kostengünstige-bearbeitung)). Wirtschaftlichkeit in **P7/P7B** prüfen.

---

## P5.2 · Fair Use und kostengünstige Bearbeitung

**BESCHLOSSEN** · **Variante C** ([DEC-P5-2-001](../decisions/REGISTER.md#dec-p5-2-001))

**Zweck:** Großzügige einfache Pflege mit **transparenten** Grenzen — wirtschaftlich und missbrauchssicher.

**Regeln:** System berücksichtigt Häufigkeit, Ressourcen, Wiederholungen, Massenanfragen, branchentypische Nutzung und Budget. Tägliche Mittagsangebote können **regulär** sein. **100 Bilder** oder **20 alternative Überschriften** sind **weder** Zusage kostenloser Bearbeitung **noch** genehmigte Grenzwerte. Vor teurer Verarbeitung: begrenzen, bündeln oder passende Zusatzleistung anbieten — **kein** automatischer Kauf.

**Master Admin (je Paket, Werte → P7B):** Änderungen pro Tag/Monat, Bilder pro Auftrag, Textalternativen pro Anfrage, Wiederholungen, Maximalaufwand je Änderung, monatliches internes Änderungsbudget, Wartezeiten. Interne Kostengrenzen **keine** stillschweigende Vertragsänderung.

**Technik:** Strukturierte Felder und Kundenbilder möglichst über **technische Funktionen** ändern; KI nur bei Bedarf. [P4.11](P4-Website-Engine.md#p411--qualitätssicherung-und-freigabe) / [P4B.8](P4B-Skills.md#p4b8--qualitätssicherung-und-designkritik) bleiben **verbindlich**.

---

## P5.3 · Sammelaufträge

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P5-3-001](../decisions/REGISTER.md#dec-p5-3-001))

Zusammengehörige Aufgaben **bündeln**; unabhängige Teile **transparent** einstufen.

**Beispiel:** Telefonnummer + Öffnungszeiten + drei Bilder innerhalb Fair Use **und** ein neuer Leistungsabschnitt → sinnvoll als **eine Standardänderung** mit nachvollziehbarer Aufteilung in der Darstellung.

Aufgaben-, Bild-, Text- und Abschnittsgrenzen **konfigurierbar**. Künstliche Aufteilung von Großaufträgen **erkennen**. Gemeinsam ausführen, prüfen und veröffentlichen, soweit sinnvoll und freigegeben. **Keine** Mehrfachbelastung durch technische Teilschritte.

---

## P5.4 · Verfall monatlicher Kontingente

**BESCHLOSSEN** · **Variante A** ([DEC-P5-4-001](../decisions/REGISTER.md#dec-p5-4-001))

Ungenutzte **monatliche Inklusivkontingente** verfallen zum Ende der Abrechnungsperiode. **Fair Use** ist **nicht** ansparbar. Reservierungen nach [P5.14](#p514--reservierung-und-verbrauch) bleiben **auftragsgebunden**. **Gekaufte** Kontingente ([P5.5](#p55--nachbuchungen)) haben **eigenständige**, längere Gültigkeit. Bestandsverträge **schützen**. MAGICKS-Fehler bleiben kostenfrei.

---

## P5.5 · Nachbuchungen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-5-001](../decisions/REGISTER.md#dec-p5-5-001))

Bei erschöpftem Kontingent: Wahl zwischen **kostenlosem Warten** bis Erneuerung, **einmaligem Nachkauf** und optionaler **Tarifempfehlung** bei regelmäßigem Mehrbedarf. **Keine** automatische Nachbuchung oder Hochstufung. Verfügbarkeit, Erneuerung, Ablauf und Preis **vorab** zeigen. Inklusivkontingent **zuerst** verbrauchen — außer gekauftes Guthaben läuft früher ab. Rabattcodes möglich. Preise, Mengen und Gültigkeit im **Master Admin**.

**PLANWERTE (P2.5, rechtliche Prüfung vorbehaltlich):** einmalig netto **4,90 €** für 10 Standardänderungen; **9,90 €** für 5 umfangreiche Änderungen; **12 Monate** Gültigkeit gekaufter Pakete. **OFFEN:** Restguthaben bei Vertragsende ([P5.20](#p520--kündigung-und-vertragsende)).

---

## P5.6 · Korrekturen nach Bestellung bis Erstveröffentlichung

**BESCHLOSSEN** · **Variante C** ([DEC-P5-6-001](../decisions/REGISTER.md#dec-p5-6-001))

Separate **gebündelte Korrekturphase** zwischen Bestellung und **Erstveröffentlichung** — mit Umfangsgrenzen, **ohne** Abzug vom **ersten Monatskontingent**.

**PLANWERTE (konfigurierbar je Paket):** Korrekturrunden **1 / 2 / 3** (ONE/BUSINESS/PRO); Rückmeldefrist **14 Tage**.

**Kostenfrei:** Abweichungen vom **vereinbarten Entwurf** und **MAGICKS-Fehler**. **Zusatzleistung:** grundlegender Designwechsel.

**Abgrenzung:** Bildkorrekturen **vor** Bestellung (Akquise [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)); interne QA-Schleifen ([P4B.9](P4B-Skills.md)); spätere **Kundenänderungen** nach Live-Gang (ab [P5.1](#p51--klassifizierung-von-änderungen)).

---

## P5.7 · Ausbleibende Kundenrückmeldung (Erstveröffentlichung)

**BESCHLOSSEN** · **Variante C** ([DEC-P5-7-001](../decisions/REGISTER.md#dec-p5-7-001))

**Veröffentlichung** nur nach **manueller Freigabe** **oder** bei Bestellung **ausdrücklich erteilter** optionaler Vorabautorisierung — nach **rechtlicher und vertraglicher** Prüfung und nur bei erfüllten Voraussetzungen inkl. QA. **Schweigen** und Admin-Schalter **ersetzen keine** Autorisierung.

**PLANWERTE (ab Aufforderung zur Freigabe, Master Admin):**

| Tag | Maßnahme |
| ---: | --- |
| 0 | Fertigstellung melden |
| 3, 7 | Erinnerungen |
| 12 | Vorwarnung |
| 14 | Projekt **ruhend** stellen |
| 30 | Letzte Reaktivierungserinnerung |
| 90 | Archivierung / Löschung gemäß Aufbewahrungskonzept **prüfen** — **keine** pauschale Löschung an Tag 90 |

Kanäle **MIA** und **E-Mail**. Während **Ruhen:** **keine** weitere kostenpflichtige KI-Arbeit, **keine** Website-Miete ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)). Wiederaufnahme innerhalb vorgesehener Frist. Kosten **erfassen**.

**Abgrenzung:** Bezahlte [Vertragspause](#p519--vertragspause) · 90 Tage nach Vertragsende ([P5.20](#p520--kündigung-und-vertragsende), [P1.7](P1-Produkt.md), [P4.13](P4-Website-Engine.md#p413--ablöse-und-portabilität)).

---

## P5.8 · Einrichtungsgebühr und Abbruchkosten

**BESCHLOSSEN** · **Variante C** ([DEC-P5-8-001](../decisions/REGISTER.md#dec-p5-8-001))

**Zum Marktstart:** **0 €** Einrichtung für **alle drei** Pakete — im Pricebook je Paket einstellbar, rabattierbar, deaktivierbar. Bestandsvereinbarungen **schützen**. MAGICKS trägt **kontrolliertes** Abbruchrisiko bei Erstauftrag.

**Verbindlich:** Bestellung und **Prüfung des hinterlegten Zahlungsmittels** vor Programmierung ([DEC-GEM-003](../decisions/REGISTER.md#dec-gem-003)). **Keine** vorzeitige Mietbelastung. **Website-Miete** erst ab erfolgreicher Erstveröffentlichung auf **Kundendomain** ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)). Plausibilitäts- und Missbrauchsschutz inkl. Gründerregel [P4.7.1](P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39), harte Kostenlimits, Schutz vor wiederholten Gratiserstellungen. **Abbruchkosten** separat auswerten — **OFFEN** im Detail.

---

## P5.9 · Veröffentlichung laufender Änderungen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-9-001](../decisions/REGISTER.md#dec-p5-9-001))

Der Hauptbenutzer wählt nach [P8.101](P8-Hosting-und-Domains.md#p8101--einfache-benutzerverwaltung-je-website) und [P8.102](P8-Hosting-und-Domains.md#p8102--veröffentlichung-bei-mehreren-benutzern) einen gemeinsamen Modus für alle Benutzer der Website. Nur er bestätigt kostenpflichtige Leistungen und erteilt erforderliche manuelle Veröffentlichungsfreigaben.

| Modus | Bedeutung |
| --- | --- |
| **Volle Kontrolle** | **Manuelle** Veröffentlichung **jeder** Änderung |
| **Standard** | **Automatische** Veröffentlichung **einfacher, zulässiger** Änderungen |
| **Maximale Automatisierung** | **Automatische** Veröffentlichung **sämtlicher** dafür in der Risikokonfiguration **freigegebener** Fälle |

**Regeln (beschlossen):**

- **Preisänderungen** im Modus **Standard** → **manuell** (nicht automatisch veröffentlichen).
- **Preisänderungen** im Modus **maximal** → nur, wenn im Master Admin **explizit** zugelassen; **ohne** entsprechende Freigabe **keine** automatische Zulässigkeit annehmen.
- **Rechtstexte** und **externe Integrationen** → in **allen** Modi **verpflichtende** Freigabe vor Veröffentlichung.
- **Kostenpflichtige** Leistungen → **immer** kommerzielle **Auftragsbestätigung** vor Ausführung (unabhängig vom Veröffentlichungsmodus).
- **Kommerzielle Auftragsbestätigung** und **Veröffentlichungsfreigabe** (z. B. in voller Kontrolle) sind **getrennte** Schritte.

**Beispiel-Zuordnung (Standard):** Öffnungszeiten, Telefon, Rechtschreibung, Bildtausch → automatisch. Neue Leistungsabschnitte, Unterseiten, Design → **manuell**. Master Admin konfiguriert zulässige Regeln innerhalb **verbindlicher** Grenzen. Vorversion sichern, QA, nach Erfolg informieren, Wiederherstellung ermöglichen ([P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung)).

---

## P5.10 · Terminierte Änderungen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-10-001](../decisions/REGISTER.md#dec-p5-10-001))

**Zum Marktstart** in allen Paketen: Sofort oder zum **Wunschtermin** (Kundenzeitzone) mit optionalem **Enddatum**. Portalübersicht mit Bearbeiten/Stornieren. Möglichst **einmal vorbereiten** und bei Fälligkeit **ohne erneuten kostenpflichtigen KI-Aufruf** ausführen (technische Restkosten möglich — **keine** Garantie vollständig kostenfreier Ausführung). Der vereinbarte **automatische Ablauf** verursacht **keinen zusätzlichen Kundenkontingentverbrauch**. Beim Ablauf gezielt zurücknehmen; **unabhängige** spätere Änderungen **bewahren**.

**Kontingent (verbindlich; maßgeblich [P5.14](#p514--reservierung-und-verbrauch)):**

- Kategorie und Umfang beim **Einplanen** bestimmen.
- Bei **bestätigtem** Auftrag Kontingent **reservieren**; bei Terminierung bis zur Ausführung **reserviert** lassen.
- **Verbrauch** nach erfolgreicher Leistung gemäß P5.14.
- **Kein** zusätzlicher Verbrauch für den vereinbarten **Ablauf**.
- **Kein** Doppelabzug beim Periodenwechsel.
- Stornierungsregeln gemäß P5.14.

**PLANWERT:** gleichzeitig geplante Änderungen **3 / 10 / 30** (ONE/BUSINESS/PRO), konfigurierbar. Wiederkehrende Kampagnen und komplexe Abläufe → **SPÄTER**. Saisonpause [P2.8](P2-Pricebook.md#p28--pause-und-reaktivierung) bleibt **separat**.

---

## P5.11 · Meine Inhalte (Selbstverwaltung)

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P5-11-001](../decisions/REGISTER.md#dec-p5-11-001))

Strukturierte Selbstpflege für Öffnungszeiten, Kontaktdaten, Anschrift, Social Links, Preise/Preislisten, Bilder/Galerien, Fotokatalog/Produkte **ohne Shop**, Betriebsferien und **bestehende** Texte — **kein** Quellcode, Layout, Seitenstruktur oder Animationen.

Technisch einfache Selbständerungen innerhalb Nutzungs-, Speicher- und Umfangsgrenzen **ohne** Änderungskontingent. **MIA** bleibt Alternative. Freigaben, Rechte, Sicherheit und QA auch bei Selbstpflege. Umfang und Grenzen **je Paket** im Master Admin.

Die Mediathek zeigt Speicher und veröffentlichte Bilder getrennt nach [P8.85](P8-Hosting-und-Domains.md#p885--berechnung-des-kundenspeichers) und [P8.92](P8-Hosting-und-Domains.md#p892--zählung-des-bilderkontingents). Papierkorb und private Rückholung folgen [P8.84](P8-Hosting-und-Domains.md#p884--papierkorb-und-wiederherstellung-gelöschter-medien). Bei knapper Kapazität gelten [P8.86](P8-Hosting-und-Domains.md#p886--speicherwarnungen-und-speichergrenzen) und [P8.93](P8-Hosting-und-Domains.md#p893--speicherreservierung-bei-parallelen-uploads) bis [P8.96](P8-Hosting-und-Domains.md#p896--empfehlung-der-günstigsten-passenden-medienpakete). Eine Paketempfehlung ist keine Bestellung.

---

## P5.12 · Redesign mit Treuevorteilen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-12-001](../decisions/REGISTER.md#dec-p5-12-001))

Grundlegendes Redesign = **einmalige kostenpflichtige** Leistung mit **Treuerabatt**. **Netto-Planwerte** ONE/BUSINESS/PRO: **99 / 149 / 199 €**. Frühere Redesign-Listenpreise nur noch als **historisch ersetzt** im [Entscheidungsregister](../decisions/REGISTER.md#dec-p5-12-001) dokumentiert.

**Keine** Änderung gleichlautender **Mietpreise**, anderer Produkte oder bestehender Verträge.

**Treuestaffel (Planwert, Pausen ausgenommen):** unter 12 Monate **0 %** · ab 12/24/36/48 Monaten **25 / 50 / 75 / 100 %**. Nach beanspruchtem Treue-Redesign beginnt Wartezeit **erneut**. Preise, Staffel, Wartezeiten, Verfügbarkeit im Master Admin.

Ablauf: zulässige Daten/Inhalte wiederverwenden → **drei** neue Richtungen → Kundenauswahl → Erstellung → unabhängige QA → Freigabe → gesicherte Vorversion. **Bestehende Website** bleibt bis Wechsel **online**. Wirtschaftlichkeit **P7/P7B**.

---

## P5.13 · Änderungsverlauf und Rücknahme

**BESCHLOSSEN** · **Variante C** ([DEC-P5-13-001](../decisions/REGISTER.md#dec-p5-13-001))

Vereinfachte **Historie** im Portal: Vorschau, Auswirkungen, **ausdrückliche** Bestätigung bei Rücknahme. Technische Wiederherstellung im Fair-Use-Rahmen **kostenlos**. Einzelne Änderungen möglichst **gezielt** zurücknehmen. Vor Verlust zwischenzeitlicher Änderungen **warnen** — keine stillen Überschreibungen. Sicherheits- und Qualitätsprüfung vor Veröffentlichung.

**Keine** Rückgabe ursprünglich korrekt verbrauchter Kontingente bei reinem Geschmackswechsel. MAGICKS-Fehler und unberechtigte Abzüge **zurückgeben**. Grenzen administrativ je Vertragsversion.

[P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) und [P2.2](P2-Pricebook.md#p22--paketumfang-und-leistungsgrenzen) **erhalten**. Vollständige Wiederherstellung innerhalb aktiver Versionsfrist **inklusive** — als neue rücknehmbare Version inkl. geschützter Daten. Aufwendige selektive Neuarbeit → Standard- oder umfangreiche Änderung vorab bestätigen. **OFFEN:** Grenze einfache technische Rücknahme vs. selektive Neuarbeit. Aktive Historie (7/30/90 Tage) **gesondert** vom Projektstand nach Vertragsende.

---

## P5.14 · Reservierung und Verbrauch

**BESCHLOSSEN** · **Variante C** ([DEC-P5-14-001](../decisions/REGISTER.md#dec-p5-14-001))

Bei **bestätigtem** Auftrag: Kontingent **reservieren**, bis Bearbeitung abgeschlossen oder storniert. Bei Terminierung bis Ausführung **reserviert** lassen. **Periodenwechsel:** Reservierung für **diesen** Auftrag **erhalten** — **kein** zweiter Abzug. Portal: enthalten, verbraucht, **reserviert**, verfügbar (z. B. BUSINESS 30 − 12 − 3 = **15**).

Nach **Erfolg** verbrauchen. Bei **MAGICKS-Fehler** oder Storno **vor** Arbeitsbeginn freigeben. Bei Abweichung kostenlos nacharbeiten. Bei vertragsgemäß fertiggestellter Arbeit und **reiner Meinungsänderung** Verbrauch **möglich**. Storno nach Beginn nach **tatsächlichem** Leistungsstand. **OFFEN:** Rundung, Fristablauf freigegebener Reservierungen.

**Interne KI-Kostenreservierung**, Kundenkontingent und **Geldzahlung** **getrennt** halten ([P0B.13](../foundation/GRUNDLAGEN.md#p0b13--kosten-und-messung), [P2.3](P2-Pricebook.md#p23--erstellungskosten-und-laufende-marge)).

---

## P5.15 · Priorisierung

**BESCHLOSSEN** · **Variante C** ([DEC-P5-15-001](../decisions/REGISTER.md#dec-p5-15-001))

**Sofort (paketunabhängig):** kritische Sicherheitsprobleme, Ausfälle. **Sehr hoch:** Formularstörungen. **Termine** rechtzeitig berücksichtigen. **Regulär:** PRO vor BUSINESS vor ONE; steigende Priorität bei Wartezeit. Umfang und Ressourcen beachten.

Portal und MIA: Eingang, Warteschlange, Bearbeitung, QA, ausstehende Freigabe, Abschluss. Prioritäten, Parallelität, Auslastungsgrenzen im Master Admin. **Keine** verbindlichen Zeitgarantien zum Start. Prognosen → **P7B**.

---

## P5.16 · Gleichzeitige Aufträge

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P5-16-001](../decisions/REGISTER.md#dec-p5-16-001))

Unabhängige Arbeiten **parallel** möglich. Vor Veröffentlichung: aktuellen Versionsstand und betroffene Inhalte prüfen. Bei **Widerspruch** nachfragen (z. B. zwei abweichende Telefonnummern). Redesign und Inhaltsänderungen **kontrolliert** zusammenführen. Termin und Inhalt bei Überschneidungen prüfen. **Keine** stillen Überschreibungen oder Doppelbelastungen. Beteiligte Benutzer nachvollziehbar. [P4.12](P4-Website-Engine.md#p412--versionsverwaltung-und-wiederherstellung) und [P4B.10](P4B-Skills.md#p4b10--kontextmanagement-und-ki-gedächtnis) — **keine** zusätzliche Echtzeit-Kollaborationsplattform.

Für geänderte Medienverwendungen gilt [P8.83](P8-Hosting-und-Domains.md#p883--schutz-bei-gleichzeitigen-medienänderungen). Bei parallelen Uploads den verfügbaren Speicher nach [P8.93](P8-Hosting-und-Domains.md#p893--speicherreservierung-bei-parallelen-uploads) gemeinsam prüfen und reservieren.

Ein Mitarbeiterwechsel nach [P8.103](P8-Hosting-und-Domains.md#p8103--benutzer-ersetzen-oder-entfernen) oder die Löschung des persönlichen Verlaufs nach [P8.111](P8-Hosting-und-Domains.md#p8111--gespräch-oder-einzelne-anhänge-löschen) lässt bestehende Aufträge und ihre Historie bestehen. Die getrennte Übergabe nach [P8.112](P8-Hosting-und-Domains.md#p8112--laufende-aufträge-unabhängig-vom-chat-sichern) sichert die notwendigen freigegebenen Angaben. Nach Entzug des Zugangs gehen offene Rückfragen an den Hauptbenutzer.

---

## P5.17 · Eingangskanäle

**BESCHLOSSEN** · **Variante C (schlank)** ([DEC-P5-17-001](../decisions/REGISTER.md#dec-p5-17-001))

**Zum Start:** MIA (eingeloggt), strukturiertes Änderungsformular, [Selbstverwaltung](#p511--meine-inhalte-selbstverwaltung), **E-Mail**. Aus E-Mail: Auftrag **vorbereiten**, **verbindliche Bestätigung** nach sicherer Authentifizierung und Berechtigung. Alle Kanäle: zentrale Auftragsverwaltung, Historie, Dublettenprüfung, Kontingentlogik. Kanäle im Master Admin steuerbar. **WhatsApp**, Sprache und weitere Kanäle → **SPÄTER**.

---

## P5.18 · Reklamationen

**BESCHLOSSEN** · **Variante C** ([DEC-P5-18-001](../decisions/REGISTER.md#dec-p5-18-001))

„**Problem melden**“ je abgeschlossenem Auftrag — Beschreibung, optional Screenshot. MIA bzw. unabhängige QA gleicht Auftrag, Freigaben, Historie ab. **Keine** erneute Belastung während Prüfung.

MAGICKS-Fehler und nachweisbare Abweichungen → **kostenlos** korrigieren; unberechtigte Abzüge **zurückgeben**. Fehlerhafte Kundenangaben und **neue** Wünsche → regulär klassifizieren. Bei Streit → **intern** eskalieren — **kein** allgemein wählbarer Anspruch auf Menschprüfung als Produktfunktion. Grenzen im Master Admin. Wiederkehrende Fehler gemäß [P4B.13](P4B-Skills.md#p4b13--kontinuierliche-verbesserung).

---

## P5.19 · Vertragspause

**BESCHLOSSEN** · **Variante C** ([DEC-P5-19-001](../decisions/REGISTER.md#dec-p5-19-001))

Eine Pause allein deaktiviert die Domainverlängerung nicht. Für die Abgrenzung zur Kündigung gilt [P8.15](P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website). Die Konditionen einzelner Zusatzabos während der Pause sind noch offen.

Während Pause: Portal nutzen, Inhalte **ansehen**, eigene Medien im Speicherrahmen hochladen, Änderungsentwürfe **speichern**, Wiederaufnahme planen. **Keine** reguläre KI-Produktion, **keine** Veröffentlichung neuer Kundenänderungen, **kein** neues Monatskontingent. Konflikte mit geplanten Änderungen prüfen. Verpasste Termine **nicht** automatisch nachholen. Nach Reaktivierung und Auftragsbestätigung bearbeiten. Umfang administrativ steuerbar.

[P2.8](P2-Pricebook.md#p28--pause-und-reaktivierung) **erhalten** inkl. Hinweisseite/Saisonseite, Domain, SSL, Backup, ruhende externe Synchronisierung, **gebührenfreie** Wiederaufnahme.

---

## P5.20 · Kündigung und Vertragsende

**BESCHLOSSEN** · **Variante C** ([DEC-P5-20-001](../decisions/REGISTER.md#dec-p5-20-001))

**Laufzeit bis Periodenende:** Website **online**. Reguläre Änderungen, Selbstverwaltung und Kontingente bis dahin verfügbar. Laufende Pause wird durch Kündigung **nicht** automatisch aufgehoben. Vor Nachkauf auf Vertragsende **hinweisen**. **Keine** neuen Aufträge mit Fertigstellung **nach** Vertragsende; **keine** Termine danach. Laufende Aufträge **individuell**. Änderungsauftrag **verlängert** Vertrag **nicht** automatisch.

Bei fortbestehendem Website-Vertrag gelten für den Wegfall eines Medienpakets und kleinere Kontingente [P8.90](P8-Hosting-und-Domains.md#p890--kündigung-und-verkleinerung-von-medienpaketen) und [P8.91](P8-Hosting-und-Domains.md#p891--dauerhafte-überschreitung-der-medienkontingente). Die Übergangsfrist verlängert keinen gekündigten Website-Vertrag. Abrechnung im Monatsmodell nach [P8.97](P8-Hosting-und-Domains.md#p897--anteilige-abrechnung-von-medienpaketen). Für die Pause und Jahreszahlung bleiben die Sonderfälle offen.

**Nach Vertragsende:** gemietete Website **offline**. Keine regulären Änderungen, kein weiterer Verbrauch im beendeten Abo. Inhaltszugriff **nur lesend** im vorgesehenen Rahmen. Eigene Inhalte **exportieren**; Domain **unabhängig** von Website-Ablöse übertragbar. Ablöse und Reaktivierung gemäß [P1.7](P1-Produkt.md), [P4.13](P4-Website-Engine.md#p413--ablöse-und-portabilität) bis **90 Tage** ab Vertragsende.

Bei bestätigter Kündigung wird die automatische Verlängerung der an die Website gebundenen, von MAGICKS verwalteten Domains deaktiviert. Separat bezahlte Domainlaufzeiten und eigenständige Verträge bleiben gewahrt. Die anschließende kostenpflichtige Verwaltung bedarf einer ausdrücklichen Wahl. Für Kündigungsoptionen, Fristen und externe Zuständigkeit gelten [P8.15](P8-Hosting-und-Domains.md#p815--kundenwahl-bei-kündigung-der-website), [P8.17](P8-Hosting-und-Domains.md#p817--bezahlte-restlaufzeit-und-kündigung) und [P8.18](P8-Hosting-und-Domains.md#p818--reguläre-verlängerung-oder-drohender-domainverlust). Die technische Aufbewahrung aus [P8.27](P8-Hosting-und-Domains.md#p827--änderbare-sicherungs--und-aufbewahrungsintervalle) erweitert das 90-Tage-Fenster nicht. Zur erforderlichen Überbrückung einer auslaufenden Inklusivdomain gilt [P8.115](P8-Hosting-und-Domains.md#p8115--inklusivdomain-bis-zum-bezahlten-website-ende). Die automatische Verlängerung bleibt deaktiviert.

MAGICKS Mail hat einen eigenen Lebenszyklus nach [P8B.9](P8B-MAGICKS-Mail.md#p8b9--ein-postfach-vollständig-kündigen) und [P8B.10](P8B-MAGICKS-Mail.md#p8b10--mail-nach-ende-der-website-weiterführen). Pause, Kündigung oder Ablöse der Website lösen keine Postfachkündigung aus. Domain und Mailrouting gesondert sichern. Das Wiederherstellungsfenster der Website bestimmt keine Mail-Löschfrist. Bei Kündigung eines Postfachs die veröffentlichten Kontaktwege und Formularziele prüfen. Für Änderungen an der Website gelten die Freigaben nach [P5.9](#p59--veröffentlichung-laufender-änderungen).

Die Zuständigkeit nach [P8B.31](P8B-MAGICKS-Mail.md#p8b31--zuständigkeit-für-den-eigenständigen-mailvertrag) besteht bei fortgeführtem Mailvertrag weiter. Fehlende Domainwahl löst die Erinnerungen nach [P8B.32](P8B-MAGICKS-Mail.md#p8b32--offene-domainwahl-und-bestätigter-domainverlust) aus. Erst ein bestätigter Verlust startet die Mail-Rettung nach [P8B.33](P8B-MAGICKS-Mail.md#p8b33--30-tage-rettungsfrist-bei-domainverlust). Bei regulärer Postfachkündigung gilt [P8B.37](P8B-MAGICKS-Mail.md#p8b37--30-tage-rettungsfrist-bei-regulärer-kündigung) ab dem bezahlten Ende des Postfachs. Die 30 Tage für Mail und das 90-Tage-Fenster der Website getrennt ausweisen. Rechtzeitige Rettungsaufträge nach [P8B.36](P8B-MAGICKS-Mail.md#p8b36--laufende-rettungsaufträge-vor-löschung-schützen) und den Zugang nach [P8B.39](P8B-MAGICKS-Mail.md#p8b39--letztes-postfach-und-rückkehr-als-mailkunde) beachten.

Vor Änderung, Umwandlung oder Kündigung einer Mailadresse bei erkennbaren Verwendungen die betroffenen Haupt- und Ersatzempfänger von Kontaktformularen nach [P8B.54](P8B-MAGICKS-Mail.md#p8b54--unabhängigkeit-der-ersatzadresse-prüfen) und [P8B.55](P8B-MAGICKS-Mail.md#p8b55--formularzustellung-bei-geändertem-empfänger) sowie Weiterleitungen nach [P8B.59](P8B-MAGICKS-Mail.md#p8b59--weiterleitungen-bei-änderungen-am-zielpostfach) prüfen. Bei Wechsel des Empfängers den jeweiligen Weg aussetzen. Die Freigabe einer Website-Änderung ersetzt keine Berechtigung zur Weiterleitung.

Bei einer Sammelkündigung nach [P8B.72](P8B-MAGICKS-Mail.md#p8b72--mehrere-postfächer-gemeinsam-kündigen) auch die Ziele innerhalb der Auswahl prüfen. Jeder Widerruf wirkt für das jeweilige Postfach. Für Preiszuordnung und Rückkehr gelten [P8B.70](P8B-MAGICKS-Mail.md#p8b70--reihenfolge-beim-nachrücken-zum-grundpreis) und [P8B.71](P8B-MAGICKS-Mail.md#p8b71--preiszuordnung-bei-widerruf-und-reaktivierung). Bei einer bloßen Speicherverkleinerung nach [P8B.74](P8B-MAGICKS-Mail.md#p8b74--speicher-mehrerer-postfächer-gemeinsam-verkleinern) läuft das Postfach weiter. Eine abgelehnte Preiserhöhung nach [P8B.65](P8B-MAGICKS-Mail.md#p8b65--ablehnung-einer-preiserhöhung-und-fehlende-zustimmung) beendet selbst keinen Vertrag.

Ein interner Wechsel des Postfachdienstes nach [P8B.77](P8B-MAGICKS-Mail.md#p8b77--notfallplan-für-den-internen-anbieterwechsel) ist weder eine Kündigung durch den Kunden noch ein beauftragter Umzug eines fremden Postfachs. Laufende Fristen, Sperren, Widerrufe und geschützte Exportaufträge beim Zustandsabgleich berücksichtigen. Bei unvollständiger Datenlage die betroffenen Vorgänge gesondert klären.

Kündigungsrücknahme vor Ablauf, Reaktivierung nach Ende und gekaufte Website mit optionalem Hosting **fachlich trennen**. **Keine** unbegrenzte Aufbewahrung; **keine** automatische Löschung **aller** Daten am Tag 90 ableiten ([OQ-14](../OPEN-QUESTIONS.md) erhalten).

**OFFEN:** gekaufte Restkontingente, Reservierungen, Grenzfälle über Vertragsende; genaue Zugriffs- und Löschdetails; **keine** automatische Erstattung oder erfundener ersatzloser Verfall. Abgrenzung zu **Ruhen** vor Erstveröffentlichung ([P5.7](#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung)) und **bezahlter Pause** ([P5.19](#p519--vertragspause)).

---

## Geplante Prüffälle (Konzept — nicht implementiert)

| ID | Ausgangslage | Aktion | Erwartetes Ergebnis |
| --- | --- | --- | --- |
| **PF-P5-01** | Kunde will neue Unterseite | Anfrage über MIA | Kategorie **umfangreich**, Kontingent/Preis vor Bestätigung sichtbar |
| **PF-P5-02** | 15 Bildtausche in einer Anfrage | Absenden | Fair-Use-Prüfung, Begrenzung oder Zusatzangebot — kein Auto-Kauf |
| **PF-P5-03** | Sammelauftrag: Telefon + Abschnitt | Bestätigen | Eine Standardänderung, nachvollziehbare Aufteilung, ein Abzug |
| **PF-P5-04** | 5 Standardkontingente ungenutzt, Monatsende | Periodenwechsel | Inklusiv verfällt; gekauftes Paket separat ([P5.5](#p55--nachbuchungen)) |
| **PF-P5-05** | Kontingent leer | Nachkauf-Dialog | Warten / 4,90 € Paket / Tarifhinweis; keine Auto-Nachbuchung |
| **PF-P5-06** | Erstbau fertig, **1.** enthaltene Korrekturrunde ONE (Planwert) | Feedback | Innerhalb Post-Order-Phase, **kein** Monatskontingent-Abzug; **Grenzfall:** alle Post-Order-Runden verbraucht → **keine** automatische Belastung des Monatskontingents, **keine** kostenpflichtige Fortsetzung ohne Zustimmung; MAGICKS-Fehler weiter kostenlos |
| **PF-P5-07** | Fertigstellung, keine Freigabe, keine Vorabautorisierung | 14 Tage Schweigen | Ruhend, **keine** Veröffentlichung, **keine** Miete |
| **PF-P5-08** | Neukunde Bestellung | Checkout | 0 € Einrichtung; Zahlungsmittel geprüft; Miete erst nach Live-Domain |
| **PF-P5-09** | Modus **Standard**, Preisänderung | Auftrag | **Manuelle** Veröffentlichungsfreigabe (nicht automatisch). **Grenzfall maximal:** ohne explizite Admin-Freigabe für Preise → **kein** Auto-Veröffentlichen; **Rechtstext** in **jedem** Modus → verpflichtende Freigabe |
| **PF-P5-10** | Weihnachtsbanner mit Enddatum | Planen | Möglichst ohne erneuten kostenpflichtigen KI-Aufruf ausführen. Keine Garantie vollständig kostenfreier technischer Ausführung. **Kein** zusätzlicher Kundenkontingentverbrauch für den vereinbarten automatischen Ablauf. Unabhängige zwischenzeitliche Änderungen bleiben erhalten. |
| **PF-P5-11** | Öffnungszeit in „Meine Inhalte“ | Speichern | Ohne Kontingent; QA/Versionierung wie beschlossen |
| **PF-P5-12** | BUSINESS 24 Monate Miete | Redesign anfragen | 50 % Treuerabatt auf Planpreis 149 €; alte Site bleibt online |
| **PF-P5-13** | Rücknahme letzter Standardänderung | Bestätigen | Warnung bei Zwischenänderungen; Fair-Use-Rücknahme |
| **PF-P5-14** | Auftrag bestätigt, Periodenwechsel | Status | Reservierung bleibt, kein Doppelabzug |
| **PF-P5-15** | PRO-Warteschlange voll, ONE neuer Auftrag | Eingang | Regelpriorität PRO; Sicherheitsfall würde vorgehen |
| **PF-P5-16** | Zwei parallele Aufträge, gleiche Telefonnummer | Veröffentlichen | Rückfrage, kein Stillüberschreiben |
| **PF-P5-17** | E-Mail-Anfrage unbekannter Absender | Eingang | Nur Entwurf bis authentifizierte Bestätigung |
| **PF-P5-18** | Reklamation mit Screenshot vs. Entwurf | Prüfen | MAGICKS-Fehler/belegte Abweichung → kostenlose Korrektur + **nur** zu Unrecht verbrauchtes Kontingent zurück; **keine** pauschale Rückerstattung berechtigten Verbrauchs wegen Nachbesserung; **keine** Doppelbelastung |
| **PF-P5-19** | Pause aktiv, geplanter Termin morgen | Kalender | Kein Auto-Veröffentlichen; nach Reaktivierung neu bestätigen |
| **PF-P5-20** | Kündigung, 20 Tage Restlaufzeit | Großauftrag mit Fertigstellung in 30 Tagen | Ablehnung; Hinweis vor Nachkauf; nach Ende nur Leserecht/Export |

### Querschnitts-Prüffälle (Abnahme)

| Thema | Erwartung |
| --- | --- |
| Gemischter Sammelauftrag + Bildflut | Aufteilung nachvollziehbar; Massenanfrage vor KI gestoppt |
| Reservierung über Monatswechsel | Ein Abzug; kein ansparbares Inklusivguthaben |
| Keine Rückmeldung Erstveröffentlichung | Keine Autorisierung → kein Go-Live, keine Miete |
| Preis/Recht bei Automatik | Standard: Preis manuell; Maximal: Preis nur bei Risikofreigabe; Rechtstext immer Freigabe |
| Post-Order-Runden erschöpft | Kein Monatskontingent ohne Zustimmung |
| Termin + Selbstpflege parallel | Ablauf ohne Verlust neuerer unabhängiger Änderungen |
| Redesign mit Pausenmonaten | Nur aktive Mietzeit für Treuestaffel |
| Reklamation Abweichung vs. Meinung | Unterschiedliche Kontingenzuordnung |
| E-Mail + Portal Dublette | Keine Doppelausführung/-berechnung |
| Pause + Termine | Kein veralteter Auto-Go nach Reaktivierung |
| Kündigung Restlaufzeit | Erlaubte Änderungen vs. Fertigstellung nach Ende |