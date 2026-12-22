# P0 · Bestand und Auditgrenzen

**Quelle:** Audits vom **21.12.2026** · in Konzeptstand P4.11 konsolidiert
**Status:** **BESCHLOSSEN** (Abgrenzung und Vorsichtsregeln)

## Trennung der Welten

| Bereich | Zuordnung | Hinweis |
| --- | --- | --- |
| **MAGICKS-alpha** (dieses Repo) | Neues Planungs-/Produktrepo | Nur Konzeptdoku bis Freigabe |
| **magicks.de / FATIHS-MGCKS/magicks** | Laufender Agenturauftritt | Nicht migrieren, nicht löschen |
| **SYNQDRIVE** | Eigenes Produkt | KVM 4 **ausschließlich** SYNQDRIVE |
| **Fremdkundenprojekte** | Ausgeschlossen | Keine Übernahme in MAGICKS-alpha |

**BESCHLOSSEN:** MAGICKS, magicks.de und MAGICKS-alpha sauber vom laufenden Agenturrepo trennen.

## Altbestand magicks.de (Hostinger)

- **Hosting:** Hostinger Business Web Hosting, gemeinsam mit synqdrive.eu, Git-Deployment React/Vite
- **CRM:** internes Einzelbenutzer-CRM mit Supabase-Konfiguration und **alter Gemini-Integration**
- **Supabase:** kein Nachweis eines aktiven Plans oder gelöschten Projekts im Audit
- **BESCHLOSSEN:** keine Übernahme der alten Gemini-Integration
- **BESCHLOSSEN:** keine Löschung und keine Umstellung des Altbestands im Rahmen dieses Konzepts

## Offen aus den Audits (nicht als Beschluss dokumentieren)

| Thema | Status |
| --- | --- |
| Domain und Mail | separat zu führen; genaue Mailzuordnung und Kostenanteil gemeinsames Hosting |
| Unbenutztes Premium-Hosting | unzugeordnet |
| Supabase, Metronic, weiteres Hosting | **Kandidaten** — Plan, Kosten, Mandantentrennung, Lizenzen, Anbieter **OFFEN** |

## Infrastruktur-Entscheidungen

| Regel | Status |
| --- | --- |
| **KVM 4** nur SYNQDRIVE | **BESCHLOSSEN** · aus MAGICKS ausgeschlossen |
| Frühere Empfehlung VPS-Mitnutzung mit MAGICKS | **ERSETZT** · siehe [DEC-P0-001](../decisions/REGISTER.md#dec-p0-001) |
| Aus Audits Käufe/Migration ableiten | **verboten** — keine Infrastrukturfreigabe |

## Grenzen für spätere Agenten

- Keine Secrets, internen Kontokennungen, Serveradressen oder personenbezogenen Kundenbeispiele aus Audits in die Doku übernehmen
- Keine Arbeit am Altrepo ohne expliziten Owner-Auftrag