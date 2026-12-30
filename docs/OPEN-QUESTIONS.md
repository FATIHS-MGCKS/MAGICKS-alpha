# Offene Fragen (OPEN-QUESTIONS)

**Stand:** P0B–P7.20 **dokumentiert** · **P7A** Planung **abgeschlossen** · **P7B.1–P7B.27** dokumentiert, **Ausführung ausstehend** · **P8.1–P8.28** dokumentiert (Konzept), **Betrieb ausstehend** · Insights-Workstream **OFFEN** · Snapshot **2026-12-30** (`MAGICKS_P8_28_CHECKPOINT`)

Jeder Eintrag: Frage, Risiko, vorgesehene Klärungsphase. Kein Owner-Beschluss — keine Umsetzung ableiten.

## P7A · Fortschritt

**P7A.9** (22 Teilfragen) ist fachlich **abgeschlossen** — Register [DEC-P7A-9-1-001](decisions/REGISTER.md#dec-p7a-9-1-001) … [DEC-P7A-9-22-001](decisions/REGISTER.md#dec-p7a-9-22-001). **P7A.10** — [DEC-P7A-10-001](decisions/REGISTER.md#dec-p7a-10-001) … **004**. **P7A.11** — [DEC-P7A-11-001](decisions/REGISTER.md#dec-p7a-11-001) … [DEC-P7A-11-004](decisions/REGISTER.md#dec-p7a-11-004). **P7A.12** — [DEC-P7A-12-001](decisions/REGISTER.md#dec-p7a-12-001) … **006**. **P7A.13** — [DEC-P7A-13-001](decisions/REGISTER.md#dec-p7a-13-001) … **006**. **P7A.14** — [DEC-P7A-14-001](decisions/REGISTER.md#dec-p7a-14-001) … [DEC-P7A-14-014](decisions/REGISTER.md#dec-p7a-14-014), Fachkapitel [P7A.14](concept/P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung).

## P7B · Fortschritt

**P7B.1–P7B.27** dokumentiert — [P7B-Testlabor.md](concept/P7B-Testlabor.md), Register [DEC-P7B-1-001](decisions/REGISTER.md#dec-p7b-1-001) … [DEC-P7B-27-001](decisions/REGISTER.md#dec-p7b-27-001), **PF-P7B-01**–**27** **GEPLANT**. **Praktische Vergleiche und kostenpflichtige Testläufe ausstehend** — gesonderte Testbudget-Freigabe.

## P8 · Fortschritt

**P8.1–P8.28** dokumentiert — [P8-Hosting-und-Domains.md](concept/P8-Hosting-und-Domains.md), Register [DEC-P8-1-001](decisions/REGISTER.md#dec-p8-1-001) … [DEC-P8-28-001](decisions/REGISTER.md#dec-p8-28-001), **PF-P8-01**–**28** **GEPLANT**. Beschaffung, Provider-Nachweise, Deploy und Betriebsfreigabe **ausstehend**. **Nächster Schritt:** Owner-Prüfung; **kein** automatischer Start von P8.29, P8B, P9 oder Implementierung.

| ID | Frage | Risiko | Klärung |
| --- | --- | --- | --- |
| OQ-01 | Supabase/Metronic/Hosting-Anbieter und Mandantentrennung | Kosten, Lock-in, DSGVO | **Teilweise geklärt (Konzept):** eigener [Hostinger-VPS](concept/P8-Hosting-und-Domains.md#p81--eigener-hostinger-vps-und-bedarfsabhängiger-ausbau), eigene PostgreSQL, Supabase **optional** ([DEC-P8-1-001](decisions/REGISTER.md#dec-p8-1-001)). **Offen:** Eignungs-, Last-, Isolations- und Betriebsnachweise, endgültige Sicherheitstopologie, Metronic — [P0B.1](foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien) ARCH-06/09; Isolation [DEC-P7A-9-22-001](decisions/REGISTER.md#dec-p7a-9-22-001); P9/P14 |
| OQ-02 | Mail/Domains Altbestand magicks.de vs. synqdrive.eu | Betrieb, Kosten | P0; Kunden-Domain-Regeln in [P8](concept/P8-Hosting-und-Domains.md) **ersetzen** Altbestands-MAGICKS-Domains **nicht** — Owner-Ops |
| OQ-03 | Internationale Hauptdomain und Länderpreise | Umsatz, Compliance | P1.3, P2.6, P12; Kundendomains [P8.9](concept/P8-Hosting-und-Domains.md#p89--feste-standardendungen-zum-start) |
| OQ-04 | mobile.de Zugang, Rechte, Sync, Kosten | Recht, Produktversprechen | P4C, vor Freischaltung BUSINESS/PRO |
| OQ-05 | Zählweise übersetzte Seiten und Katalogdetailseiten | Tarifgrenzen, Support | P4/P4C |
| OQ-06 | **Konkrete** Fair-Use-Grenzen (Tages-/Monatslimits, Bilder/Alternativen) | Marge, Missbrauch | Rahmen **beschlossen** [P5.2](concept/P5-Aenderungen.md#p52--fair-use-und-kostengünstige-bearbeitung); Frühwarn-Schwellen illustrativ [P7.8](concept/P7-Modelle-und-Kosten.md#p78--frühwarnung); Messplan [P7B.22](concept/P7B-Testlabor.md#p7b22--laufende-kundenänderungen)/[P7B.26](concept/P7B-Testlabor.md#p7b26--wirtschaftlichkeit-der-laufenden-betreuung) |
| OQ-07 | **Numerische** Post-Order-Korrekturrunden und Ruhe-Fristen Erstveröffentlichung | Erwartungsmanagement | Der Ablauf nach [P5.6](concept/P5-Aenderungen.md#p56--korrekturen-nach-bestellung-bis-erstveröffentlichung) und [P5.7](concept/P5-Aenderungen.md#p57--ausbleibende-kundenrückmeldung-erstveröffentlichung) ist beschlossen. [P7B.23](concept/P7B-Testlabor.md#p7b23--korrekturen-vor-erstveröffentlichung) prüft die Planwerte ONE 1, BUSINESS 2 und PRO 3. Die endgültigen Werte, Ruhefristen und rechtliche Prüfung bleiben offen. |
| OQ-08 | Konkreter Technologie-Stack Website Engine | Lieferzeit, Portabilität | [P6.8](concept/P6-KI-Rollen.md#p68--website-developer-und-technical-brief) **OFFEN**; P14, P15 |
| OQ-09 | KI-Modelle/Skills Art Direction & QA; Kosten 6 vs. 18 Ansichten | Akquisekosten | Rahmen P7A.9.6–9.11 **beschlossen**; Vergleichsplan [P7B.13](concept/P7B-Testlabor.md#p7b13--art-direction-und-vielfalt)/[P7B.16](concept/P7B-Testlabor.md#p7b16--website-vorschauen-und-kaufinteresse); Modellwahl produktiv **OFFEN** |
| OQ-10 | Technische Struktur Design-/Business-/Technikprofil und Projektgedächtnis | Wiederverwendung, Ablöse | **P7A.9.5** [DEC-P7A-9-5-001](decisions/REGISTER.md#dec-p7a-9-5-001): Git + P4B.10-Profile; semantische Suche/Mem0 **zurückgestellt**; technische Speicherung **OFFEN** |
| OQ-11 | SEO/Statistik „Basis vs. erweitert“ nach P4.10 | Missverständnisse im Vertrieb | **Erstrecherche SEO/GEO** in **allen Paketen** [DEC-P7A-9-11-001](decisions/REGISTER.md#dec-p7a-9-11-001); **Grund-Besucherstatistik** paketgestaffelt [DEC-P7A-9-12-001](decisions/REGISTER.md#dec-p7a-9-12-001), [P7A.9.12](concept/P7A-Evaluierung.md#p7a912--besucherstatistik) (sichtbare Historie als Planwert je Paket — ONE 30 Tage, BUSINESS 90 Tage, PRO 12 Monate); verbleibend: **Pricebook-Texte**, Umami-Betrieb/P12, Insights-Metriken **OFFEN** |
| OQ-12 | Erneute Gratisgeneration nach 90 Tagen (Interessent) | Missbrauch vs. Conversion | P4.7.1, Owner-Entscheid |
| OQ-13 | Logo 49,90 € / 3 Entwürfe — finale Freischaltung | Recht, Marge | P3.6, P11 |
| OQ-14 | Löschkonzept nach 90 Tagen post-Kündigung | DSGVO, Kundenwunsch | [P0B.11](foundation/GRUNDLAGEN.md#p0b11--aufbewahrung); [P5.20](concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende) **keine** pauschale Tag-90-Löschung ableiten; P9, P12 |
| OQ-15 | Automatisierungsquote Support | Personalbedarf | Rahmen [P6.20](concept/P6-KI-Rollen.md#p620--ki-nur-bei-tatsächlichem-mehrwert); Zielquoten **OFFEN**; P13 |
| OQ-16 | Export/Ablöse: Formulare, Live-Kataloge, externe Anbindungen | Ablöse-Umsatz, Streit | **P4.13** Rahmen beschlossen; Details P8/P12/P14 |
| OQ-17 | Versionsverwaltung: technische Betriebsdetails | Incidents, Kosten | **P4.12** beschlossen; [P5.13](concept/P5-Aenderungen.md#p513--änderungsverlauf-und-rücknahme) Rücknahme vs. Neuarbeit **OFFEN**; Feintuning P9/P10 |
| OQ-18 | Endgültige Auswahl und Lizenzfreigabe **einzelner** externer Skill-Kandidaten | Compliance | [P4B.3](concept/P4B-Skills.md#p4b3--externe-skills), [P7.14](concept/P7-Modelle-und-Kosten.md#p714--kandidatenkatalog), [P6.18/P7A](concept/P6-KI-Rollen.md#p618--evaluierung-vor-benchmarking-p7a-verbindlich-einplanen) Rahmen **beschlossen**; Auswahl **OFFEN** |
| OQ-19 | Auth-Anbieter Registrierung/Verifizierung | Sicherheit, Kosten | P9, P12; [P0B.4](foundation/GRUNDLAGEN.md#p0b4--zugriffsschutz) |
| OQ-20 | Zahlungsanbieter, Steuern, Jahresabo-Erstattung | Cashflow, Recht | P11, P2.7 |
| OQ-21 | Detailregel Zielkosten vs. harte Obergrenze bei KI-Erstellung | Marge vs. Qualität | Der Rahmen aus [P7.7](concept/P7-Modelle-und-Kosten.md#p77--budgetverteilung) ist beschlossen. Die Detailregel bleibt offen. Siehe [P4B.15](concept/P4B-Skills.md#p4b15--kostensteuerung-der-ki-teams) und die geplante Einordnung in [P7B.24](concept/P7B-Testlabor.md#p7b24--wirtschaftlichkeit-der-erstellung). |
| OQ-22 | Test Studio: Aufbewahrung/Löschung Testdaten und -artefakte | Datenschutz, Kosten | **Festgelegt (Konzept):** Fristen in [P7B.8](concept/P7B-Testlabor.md#p7b8--aufbewahrung-und-speicherbedarf) (90 Tage Artefakte, 30 Tage Protokolle, Kennzahlen dauerhaft im zulässigen Rahmen); **OFFEN:** personenbezogene Löschpflichten und Detailregeln **P12** |
| OQ-23 | Gekaufte Restkontingente und Reservierungen über Vertragsende | Streit, Erwartung | [P5.5](concept/P5-Aenderungen.md#p55--nachbuchungen), [P5.20](concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende) — **OFFEN** |
| OQ-24 | Wer schreibt die Website-Texte? A · Art Director und Developer, B · Content Specialist immer, C · Content Specialist bei Bedarf | Qualität, Kosten, Lokalisierung, Nacharbeit | **OFFEN** · [Masterplan](MASTERPLAN.md#oq-24--content-specialist) · [P7B.14](concept/P7B-Testlabor.md#p7b14--wer-schreibt-die-website-texte) · [Testlabor](concept/P4B-Skills.md#oq-24--wer-schreibt-die-website-texte) → Auswertung → ausdrückliche Owner-Auswahl → Architekturabgleich. Bis dahin gelten [P6.1](concept/P6-KI-Rollen.md#p61--organisation) und [P6.7](concept/P6-KI-Rollen.md#p67--content-fähigkeiten-und-content-brief). |
| OQ-25 | AI-Gateway: Routing, Nachweise, spätere Direkt-APIs | Lock-in, Kosten | OpenRouter ist als Startanbindung beschlossen ([DEC-P7A-9-19-001](decisions/REGISTER.md#dec-p7a-9-19-001), [P6.16](concept/P6-KI-Rollen.md#p616--internes-ai-gateway), [P7.2](concept/P7-Modelle-und-Kosten.md#p72--anbieterstrategie)). Beschaffung, Nachweise je Aufruf, Direktwege und Praxis bei Totalausfall bleiben **offen**. [P7B.20](concept/P7B-Testlabor.md#p7b20--ausfälle-und-betriebserfahrung) sieht Betriebserfahrung und technische Prüffälle ohne eigene Simulatoroberfläche vor. |

## P8 · Noch offene Nachweise (Auswahl)

Provider-API-Nachweise, Resellerbedingungen und effektive Einkaufspreise je Endung ([P8.5](concept/P8-Hosting-und-Domains.md#p85--zwei-direkt-eingeplante-anbieter)). Transfer-, Verlängerungs- und Zahlungsausfall-Sonderfälle inkl. Rechts-/Vertragsgestaltung (P11/P12). Optionale kurze Mindestlaufzeit Website ([P8.12](concept/P8-Hosting-und-Domains.md#p812--schutz-vor-unerlaubter-übernahme-der-mietwebsite)). Kopiererkennung 30/60/90 Tage — Zulässigkeit P12. Externe Überwachung bei lokaler Ausfalllage ([P8.24](concept/P8-Hosting-und-Domains.md#p824--überwachung-und-alarmierung)). Messbare Wiederanlaufzeit und tolerierbarer Datenverlust ([P8.28](concept/P8-Hosting-und-Domains.md#p828--automatisierter-wiederanlauf-auf-abruf)) — **keine** erprobten Garantien dokumentiert.

## Bekannte Konfliktprüfung

Abgleich **P3.1/3.8/3.9** mit **P4.7.1** — **ERSETZT** dokumentiert.

Neue Konflikte: hier eintragen mit beiden Fundstellen und Owner-Frage.