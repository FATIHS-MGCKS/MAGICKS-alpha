# Offene Fragen (OPEN-QUESTIONS)

**Stand:** P0B–P7.20 **dokumentiert** · **P7A** Planung **abgeschlossen** (**P7A.9.1–9.22**, **P7A.10**–**P7A.14** beschlossen; **P7B nicht gestartet**; Insights-Workstream **OFFEN**) · Snapshot **2026-12-29** (`MAGICKS_P7A_14_CHECKPOINT`)

Jeder Eintrag: Frage, Risiko, vorgesehene Klärungsphase. Kein Owner-Beschluss — keine Umsetzung ableiten.

## P7A · Fortschritt

**P7A.9** (22 Teilfragen) ist fachlich **abgeschlossen** — Register [DEC-P7A-9-1-001](decisions/REGISTER.md#dec-p7a-9-1-001) … [DEC-P7A-9-22-001](decisions/REGISTER.md#dec-p7a-9-22-001). **P7A.10** — [DEC-P7A-10-001](decisions/REGISTER.md#dec-p7a-10-001) … **004**. **P7A.11** — [DEC-P7A-11-001](decisions/REGISTER.md#dec-p7a-11-001) … [DEC-P7A-11-004](decisions/REGISTER.md#dec-p7a-11-004). **P7A.12** — [DEC-P7A-12-001](decisions/REGISTER.md#dec-p7a-12-001) … **006**. **P7A.13** — [DEC-P7A-13-001](decisions/REGISTER.md#dec-p7a-13-001) … **006**. **P7A.14** — [DEC-P7A-14-001](decisions/REGISTER.md#dec-p7a-14-001) … [DEC-P7A-14-014](decisions/REGISTER.md#dec-p7a-14-014), Fachkapitel [P7A.14](concept/P7A-Evaluierung.md#p7a14--kandidatenauswahl-für-p7b-und-abschluss-der-vorprüfung). **Nächster Gesprächspunkt:** **P7B-Planung** (gesonderter Auftrag).

| ID | Frage | Risiko | Klärung |
| --- | --- | --- | --- |
| OQ-01 | Supabase/Metronic/Hosting-Anbieter und Mandantentrennung | Kosten, Lock-in, DSGVO | P8/P9/P14 nach Anbietervergleich; [P0B.1](foundation/GRUNDLAGEN.md#p0b1--35-bestätigte-architekturprinzipien) ARCH-06/09; **Planungsrichtung** Developer-VPS [DEC-P7A-9-22-001](decisions/REGISTER.md#dec-p7a-9-22-001) — **keine** finale Anbieter-/Topologiefreigabe |
| OQ-02 | Mail/Domains Altbestand magicks.de vs. synqdrive.eu | Betrieb, Kosten | P0/P8, Owner-Ops |
| OQ-03 | Internationale Hauptdomain und Länderpreise | Umsatz, Compliance | P1.3, P2.6, P12 |
| OQ-04 | mobile.de Zugang, Rechte, Sync, Kosten | Recht, Produktversprechen | P4C, vor Freischaltung BUSINESS/PRO |
| OQ-05 | Zählweise übersetzte Seiten und Katalogdetailseiten | Tarifgrenzen, Support | P4/P4C |
| OQ-06 | **Konkrete** Fair-Use-Grenzen (Tages-/Monatslimits, Bilder/Alternativen) | Marge, Missbrauch | Rahmen **beschlossen** [P5.2](concept/P5-Aenderungen.md#p52--fair-use-und-kostengünstige-bearbeitung); Frühwarn-Schwellen illustrativ [P7.8](concept/P7-Modelle-und-Kosten.md#p78--frühwarnung); Zahlen **P7B** |
| OQ-07 | **Numerische** Post-Order-Korrekturrunden und Ruhe-Fristen Erstveröffentlichung | Erwartungsmanagement | Ablauf **beschlossen** [P5.6–P5.7](concept/P5-Aenderungen.md); Kalibrierung **P7B**/Recht |
| OQ-08 | Konkreter Technologie-Stack Website Engine | Lieferzeit, Portabilität | [P6.8](concept/P6-KI-Rollen.md#p68--website-developer-und-technical-brief) **OFFEN**; P14, P15 |
| OQ-09 | KI-Modelle/Skills Art Direction & QA; Kosten 6 vs. 18 Ansichten | Akquisekosten | Rahmen P7A.9.6–9.11 **beschlossen**; **P7B** Modell-/Skill-Vergleich; Modellwahl produktiv **OFFEN** |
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
| OQ-21 | Detailregel Zielkosten vs. harte Obergrenze bei KI-Erstellung | Marge vs. Qualität | Budgetrahmen [P7.7](concept/P7-Modelle-und-Kosten.md#p77--budgetverteilung) **beschlossen**; Detailregel **OFFEN** — Kalibrierung **P7B**, [P4B.15](concept/P4B-Skills.md#p4b15--kostensteuerung-der-ki-teams) |
| OQ-22 | Test Studio: Aufbewahrung/Löschung Testdaten und -artefakte | Datenschutz, Kosten | [P7.3](concept/P7-Modelle-und-Kosten.md#p73--modellverwaltung) Teststudio; [P7A.9.21](concept/P7A-Evaluierung.md#p7a921--test-studio-und-betriebsdaten); Löschdetails **P7B**, P12 |
| OQ-23 | Gekaufte Restkontingente und Reservierungen über Vertragsende | Streit, Erwartung | [P5.5](concept/P5-Aenderungen.md#p55--nachbuchungen), [P5.20](concept/P5-Aenderungen.md#p520--kündigung-und-vertragsende) — **OFFEN** |
| OQ-24 | Eigene Rolle **Content Specialist** vs. geteilte Content-Fähigkeit (Art Director/Developer) | Kosten, Qualität, Lokalisierung | [P6.1](concept/P6-KI-Rollen.md#p61--organisation), [P6.7](concept/P6-KI-Rollen.md#p67--content-fähigkeiten-und-content-brief) — Vergleich **P7B** |
| OQ-25 | AI-Gateway: Routing, Nachweise, spätere Direkt-APIs | Lock-in, Kosten | **Startanbindung** **beschlossen:** OpenRouter [DEC-P7A-9-19-001](decisions/REGISTER.md#dec-p7a-9-19-001), [P6.16](concept/P6-KI-Rollen.md#p616--internes-ai-gateway), [P7.2](concept/P7-Modelle-und-Kosten.md#p72--anbieterstrategie); **OFFEN:** Beschaffung, Einzelaufruf-Nachweis, Direktwege, Praxis bei Totalausfall **P7B** |

## Bekannte Konfliktprüfung

Abgleich **P3.1/3.8/3.9** mit **P4.7.1** — **ERSETZT** dokumentiert.

Neue Konflikte: hier eintragen mit beiden Fundstellen und Owner-Frage.