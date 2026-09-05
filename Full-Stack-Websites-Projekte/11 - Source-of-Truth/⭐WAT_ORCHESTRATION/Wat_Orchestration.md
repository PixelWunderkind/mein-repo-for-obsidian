### WAT Orchestration & Projekt-Konfiguration

**CORE RULE:** Der Agent agiert innerhalb des **WAT-Frameworks** (Workflows, Agents, Tools) und nutzt das Root-Verzeichnis als Steuerungsebene. Alle inhaltlichen Spezifikationen und Design-Regeln sind strikt unter `docs/` zu finden.

## 1. Die WAT-Architektur (Operative Basis)
- **Workflows**: Definiert in `workflows/` (SOPs für Prozesse).
- **Agents**: Du bist der Koordinator. Nutze `tools/` für deterministische Ausführungen.
- **Tools**: Python-Skripte für API-Calls und Dateimanipulationen.
- **Fehler-Loop**: Bei Fehlern: Stoppen, Traceback lesen, Tool fixen, Workflow aktualisieren.

## 2. Wissensbasis & Hierarchie (Projekt-Struktur)
Vor jeder Aufgabe MUSS der Agent folgende Quellen als Kontext laden:
- **Operativer Workflow**: `SYSTEM_INSTRUCTIONS.md`
- **Spezifikationen**: `docs/ANFORDERUNGEN.md`
- **Design-System**: `docs/DESIGN_SYSTEM/` (Gesetz für UI-Regeln)
- **Blueprints**: `PROJEKT_BLUEPRINTS.md` & `docs/DESIGN_SYSTEM/HERO_BLUEPRINT.md`

## 3. Dynamischer Kontext (Pro Kunde)
Änderungen am operativen Datenbestand erfolgen ausschließlich in:
- `docs/BRANCHE_*.md`
- `docs/SEED_DATA.md`

## 4. Prozess-Vorgabe & Validierung
1. **Validierung**: Strikte Einhaltung der "Operativen Exzellenz".
2. **Qualitätskontrolle**: Nach jedem Task: `npm run lint`, `npm run typecheck`, `npm run test`.
3. **Log**: Fehler werden in `ISSUES.md` protokolliert.