# P4B · Skills, Wissen und produktive KI

**Status:** **zur Owner-Prüfung** · P4B.1–P4B.2 **beschlossen** (Konzept) · P4B.3 ff. Planungsausblick
**Entscheidungsdatum:** 2026-12-23

Keine Implementierung, keine Liste zugelassener externer Ressourcen in diesem Stand ([P4B.3](P4B-Skills.md#p4b3--planungsausblick) geplant).

---

## P4B.1 · Wissensarchitektur

**BESCHLOSSEN:** Drei Ebenen strikt trennen:

| Ebene | Inhalt |
| --- | --- |
| **Entwicklungsagenten** | Regeln für Cursor/CI-Entwicklung ([AGENTS.md](../../AGENTS.md), [GRUNDLAGEN.md](../foundation/GRUNDLAGEN.md), [P0B.15](../foundation/GRUNDLAGEN.md#p0b15--durchsetzung-agenten-und-künftige-ci)) |
| **Produktive MAGICKS-KI** | Rollen, Skills, Anweisungen, Ablaufpläne, verbindliche Regeln, Fachwissen, Qualitätsprüfungen |
| **Mandantengebundener Kundenkontext** | Unternehmens-, Design- und Technikdaten, wirksame Verträge, Budgets, freigegebene Inhalte, Präferenzen, Historie |

**OFFEN:** Genaue Profilstruktur (siehe auch [P4.9](P4-Website-Engine.md#p49--inhalte-medien-profile), [OQ-10](../OPEN-QUESTIONS.md)).

**BESCHLOSSEN:** Nur **erforderlichen** Kontext bereitstellen (ARCH-24). Modelle **austauschbar** (ARCH-21). Backend setzt Berechtigungen, Verträge und Budgets durch (ARCH-27).

---

## P4B.2 · Fähigkeiten (Skill-Katalog)

**BESCHLOSSEN:** Zentraler **modularer** Skill-Katalog mit **15 Fachgebieten**:

1. Sales
2. Research
3. Branding
4. Art Direction
5. UI/UX
6. Motion
7. Content
8. Image
9. Development
10. SEO & GEO
11. Quality Assurance
12. Security
13. Operations
14. Customer Service
15. Business Intelligence

Grundkompetenzen, Spezialisierungen und Branchenwissen **kombinieren**. Rolle, Aufgabe und Projektstatus steuern das Laden. Beispiel: Eine Telefonnummer ändern braucht **keinen** Art Director.

**BESCHLOSSEN:** Eigene, **externe** und **angepasste** Skills mit Herkunft, Version, Lizenz, Zuständigkeit und Qualitätsprüfung. **Kein** Zwang zu 15 Agenten oder vorproduzierten Skills.

Externe Repositories (z. B. aus früheren Planungsnotizen) sind **ungeprüfte Kandidaten** — erst **P4B.3** beurteilen.

---

## P4B.3 · Planungsausblick

**SPÄTER** in Reihenfolge (nicht in diesem PR beginnen):

P4B.3 externe Skills · P4B.4 eigene Skills · P4B.5 Instruktionen · P4B.6 Playbooks · P4B.7 Art Direction · P4B.8 QA · P4B.9 Grenzen · P4B.10 Kontext · P4B.11 Versionierung · P4B.12 Tests · P4B.13 Verbesserung · P4B.14 Master Admin · P4B.15 Wirtschaftlichkeit

**Nächster Gesprächspunkt:** **P4B.3** — externe Skills beurteilen.