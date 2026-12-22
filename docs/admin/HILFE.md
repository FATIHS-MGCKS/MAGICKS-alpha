# Master Admin · Hilfe & Entscheidungen (Entwurf)

**Stand:** P4.11 · **2026-12-22**  
**Ziel (Produkt):** Durchsuchbare, kontextbezogene Hilfe im Master Admin ([P10B](../MASTERPLAN.md) — **SPÄTER**).  
Dieses Dokument ist der **erste verständliche Entwurf** für Menschen und Agenten — **keine UI**.

Verknüpfte Beschlüsse: [REGISTER.md](../decisions/REGISTER.md)

---

## Lesen vor Entscheidungen

1. Wirksame **Vertragsversion** der Website (Pricebook, Add-ons, Sonderkonditionen)
2. **Status** Vorschau / Bestellung / Veröffentlichung / Pause / Kündigung
3. Register-Einträge zu Akquise ([DEC-P4-7-001](../decisions/REGISTER.md#dec-p4-7-001)), Mietbeginn ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)), QA ([DEC-P4-11-001](../decisions/REGISTER.md#dec-p4-11-001))

---

## Vorschau & Verifizierung

### Fall: Interessent will sofort ein Bild ohne Anmeldung

**Regel:** **BESCHLOSSEN** — keine Generierung vor Registrierung und E-Mail-Verifizierung ([P4.7.1](../concept/P4-Website-Engine.md#p471--akquise-vorschau-ersetzt-p31-p38-p39)).

**Admin:** Freigabeprozess prüfen; keine manuelle Umgehung ohne Owner-Ausnahme dokumentieren.

### Fall: Gründer ohne Register-Eintrag

**Regel:** Gründer-Ausnahme — Verifizierung + plausible Idee + Schutzchecks **reichen**; kein erzwungener Firmenname/Postfach/Dokument.

**Bei Unplausibilität:** Rückfrage; anhaltend unplausibel → **Stopp**, keine Kosten für KI-Generierung.

### Fall: Bestehendes Unternehmen — „falscher“ Treffer

**Regel:** Treffer allein ≠ Vertretungsbefugnis. Berechtigung klären.

**Admin:** Status „Berechtigung offen“ — keine Bildgenerierung freigeben.

### Fall: Vorschau-Link läuft ab (14 Tage)

**Regel:** Vorschau zeitlich begrenzt, nicht indexiert.

**OFFEN:** Verlängerung — nur nach Owner-Policy; nicht automatisch unbegrenzt verlängern.

### Fall: Zwei Korrekturrunden verbraucht

**Regel:** Zwei **gebündelte** Bildkorrekturrunden (Akquise). Keine unbegrenzten Neuentwürfe.

**Optionen für Kunden:** Vorhandenen Entwurf bei Bestellung nutzen; keine kostenpflichtigen Vorschaukorrekturen (alt P3.9 — ersetzt).

---

## Bestellung, Zahlung, Mietbeginn

### Fall: Kunde hat bestellt — wann darf gebaut werden?

**Regel:** Programmierung erst nach **verbindlicher Bestellung** und erfolgreicher **Prüfung des hinterlegten Zahlungsmittels**.

**Wichtig:** Das ist **nicht** die Belastung der Website-Miete. Die Miete beginnt erst nach Live-Veröffentlichung auf der Kundendomain ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)).

**Admin:** Bestellstatus und Zahlungsmittel-Prüfung vor Freigabe „Build starten“.

### Fall: Logo abgenommen, Domain/HTTPS noch nicht live

**Regel:** Logo kann **unabhängig** fällig werden; **Website-Miete** startet erst mit erfolgreicher Veröffentlichung auf **Kundendomain** ([DEC-GEM-002](../decisions/REGISTER.md#dec-gem-002)).

**Admin:** Abrechnungsereignisse getrennt im Pricebook prüfen.

### Fall: Erstveröffentlichung — HTTPS- oder Funktionsfehler

**Regel** ([P3.12](../concept/P3-Kundenreise.md#p312--veröffentlichung-und-übergabe), Prüffall PF-06):

- Vor Veröffentlichung wurde der **vorherige Stand gesichert**.
- Bei **kritischen Fehlern** nach Go-Live: **Rollback** auf den letzten funktionsfähigen Stand, sofern vorhanden, **oder** Veröffentlichung stoppen und beheben — **danach erneut prüfen**.
- **Fehlgeschlagene Erstveröffentlichung** → **keine** Mietperiode. Spätere erfolgreiche Updates starten **keinen** neuen „ersten“ Abrechnungsbeginn.

**Admin:** Keine erste Mietperiode manuell auslösen.

### Fall: Doppelte „Veröffentlichung erfolgreich“-Meldung

**Regel:** Genau **eine** erste Mietperiode (PF-07).

**Admin:** Duplikat in Abrechnungslog prüfen und korrigieren (Prozess **OFFEN** in P11).

### Vorschau-Subdomain

**Regel:** Nur Vorschau — **keine** Miete ([P3.11](../concept/P3-Kundenreise.md#p311--domain-und-einrichtung)).

---

## Tarifgrenzen & Freigaben

### Fall: Seitenlimit erreicht (z. B. BUSINESS 5 Seiten, Kunde will 6.)

**Regel:** Agent zeigt Add-on-Optionen mit Preis; **ohne Zustimmung** keine neuen Rechte/Kosten ([P2.11](../concept/P2-Pricebook.md#p211--master-admin-und-pricebook)).

**Admin:** Pricebook-Version und wirksame Vertragsgrenzen vergleichen.

### Fall: Altvertrag vs. neues Angebot

**Regel:** Bestandsverträge ändern sich nicht durch Neukunden-Preise; Migration nur gezielt und zulässig.

### Fall: Pause aktiv

**Regel:** Keine kostenpflichtigen Inhaltsänderungen durch Agenten; Portal zeigt Pausenmodus (aus/Pauseseite/Saison).

**Admin:** KI-Budget für inhaltliche Jobs blockiert.

---

## Gebühren, Pause, Kündigung, Ablöse

| Thema | Kurzregel | Referenz |
| --- | --- | --- |
| **Pause** | 9,90 €/Monat Startwert; Domain/SSL/Stand/Portal bleiben; **kein** Ersatz für Kündigung | P2.8 |
| **Kündigung** | Nach Vertragsende Website offline; **90 Tage Wiederherstellung** (keine Kündigungsfrist!) | P1.7 |
| **Ablöse** | Feste Preise P2.1; Mietdauer senkt Preis nicht auto; Domain/Eigeninhalte auch ohne Kauf | P2.9, P1.6 |
| Jahreszahlung | Wirkung Kündigung/Pause auf Vorauszahlung **OFFEN** | OQ-20 |

### Fall: Kunde verwechselt Pause und Kündigung

**Pause:** laufender Vertrag mit reduzierter Gebühr — Projekt bleibt erhalten, keine aktive Website-Bearbeitung.

**Kündigung:** Vertragsende → **90 Tage** Reaktivierung oder Ablöse ab **Vertragsende**, danach Löschung geplant.

### Fall: Domain-Verlängerung vs. neu registrieren

**Regel:** Erstbestellung und **jährliche Verlängerung** werden intern **kostentechnisch getrennt** geprüft und kalkuliert (P3.11).

**Regel:** Die im Mietpaket **enthaltene Standarddomain** wird dem Kunden **nicht zusätzlich** berechnet. Weitere Kosten nur gemäß Pricebook und nach **Kundenbestätigung**.

Preis- oder Verfügbarkeitsänderung → **erneute Kundenbestätigung**.

---

## Insights, Berichte, Vertrieb

### Fall: Kunde fragt nach „Monatsbericht“

**Prüfen:** Ist **MAGICKS Insights** aktiv? ([DEC-P3-13-001](../decisions/REGISTER.md#dec-p3-13-001))

- **Nein:** Grundangebot = MIA + Wartung — **kein** inkludierter Monatsbericht.
- **Ja:** Automatischer Bericht Portal + E-Mail; Berichtszeitraum und Messdaten prüfen; fehlende Daten **transparent** ausweisen — **nicht** erfinden. Keine Auto-Umsetzung oder Buchung aus Empfehlungen.

### Fall: Interne Potenzialanalyse empfiehlt WhatsApp Business

**Regel:** Einfacher Link **inklusive**; erweiterte Anbindung nur mit freigegebenem Angebot und Einwilligung ([P3.13](../concept/P3-Kundenreise.md#p313--betreuung-insights-und-zusatzangebote)).

### Fall: Kunde lehnt Angebot ab

**Regel:** Sperrfrist greift für Vertrieb; Betrieb/Wartung läuft weiter.

**Admin:** Zentraler **Vertriebsschalter** (unabhängig von technischen Systemnachrichten) und **Sperrfristen** beachten. Enthaltene Leistungen nicht erneut anbieten; Erlöse vs. Analysekosten in Auswertungen gegenüberstellen.

---

## SEO / GEO

**Regel:** Grundausstattung **alle Pakete** ([DEC-P4-10-001](../decisions/REGISTER.md#dec-p4-10-001)); keine Ranking-Garantie.

**Vertrieb:** „Erweitert“ in alten Tabellen ≠ dauerhafte Premium-SEO — bei Kundenklärung REGISTER zitieren.

Bezahlte Vertiefung: **SPÄTER** (P4.10).

---

## Qualitätssicherung (intern)

### Fall: Entwickler meldet „fertig“

**Regel:** **Keine** alleinige Entwickler-Freigabe ([DEC-P4-11-001](../decisions/REGISTER.md#dec-p4-11-001)).

**Ablauf:** Automatisierte Tests → unabhängige Gegenprüfung → PASS/MINOR/MAJOR/CRITICAL.

| Ergebnis | Aktion |
| --- | --- |
| PASS | Kundenpräsentation erlaubt |
| MINOR | Korrektur, erneut prüfen |
| MAJOR | Verpflichtende Nacharbeit |
| CRITICAL | Sperre, Eskalation — **keine** Kundenfreigabe (PF-08) |

**Auto-Korrektur:** max. **zwei** Runden (Startwert) — danach Eskalation.

**Admin:** Prüfmodelle/Budgets im Master Admin nur mit Berechtigung ändern.

---

## KI-Budget & Missbrauch

**Regel:** Vor kostenpflichtigen KI-Aufrufen Reservierung; parallele Anfragen dürfen Budget nicht überziehen (P4.7.1, P2.3).

**Admin:** Keine manuelle Limit-Erhöhung ohne dokumentierte Owner-Freigabe.

**Parallelanfragen (PF-04):** Systemlog auf doppelte Reservierung prüfen.

---

## Grenzen dieser Hilfe

- Erklärt **beschlossene Zielregeln**, nicht implementierte Funktionen
- Keine Rechtsberatung (Impressum/Datenschutz nur Vorhandensein)
- Erweiterung mit Suche/Kontext: **P10B** nach Implementierungsfreigabe

Bei Lücken: [OPEN-QUESTIONS.md](../OPEN-QUESTIONS.md) ergänzen, nicht selbst beschließen ([AGENTS.md](../../AGENTS.md)).