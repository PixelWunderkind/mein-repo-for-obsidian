
---

# ⚡ **Prompt zur vollständigen Prüfung & YAML‑Reparatur einer Markdown‑Datei**

**Prompt:**

Prüfe eine Markdown‑Datei auf folgende Punkte:

1. **Ist am Anfang der Datei korrektes YAML‑Frontmatter vorhanden?**
2. **Ist die Datei logisch aufgebaut, sauber gegliedert und korrekt formatiert?**
3. **Sind Überschriften, Abschnitte, Listen und Codeblöcke richtig gesetzt?**
4. **Gibt es strukturelle Fehler, fehlende Elemente oder Unordnung?**
5. **Gib mir eine vollständige Analyse aller Inhalte.**

---

## 🔍 **Wenn YAML‑Frontmatter fehlt:**

Bevor du irgendetwas tust:

1. Frage mich **zuerst nach dem exakten Pfad der Markdown‑Datei**.
2. Sobald ich den Pfad angegeben habe, gib mir **einen PowerShell‑Befehl**, der folgendes YAML‑Frontmatter ganz oben in die Datei einfügt:

```yaml
---
name: MASTER_SUNO_SKILL
description: Experte für die Erstellung von Suno.ai Lyric- und Style-Prompts
version: 1.0
---
```

Der PowerShell‑Befehl soll:

- das YAML‑Frontmatter **an den Anfang der Datei setzen**,
- den restlichen Inhalt unverändert darunter lassen,
- sicherstellen, dass keine bestehenden Inhalte überschrieben werden.

---

## 🧪 **Wenn YAML‑Frontmatter vorhanden ist:**

- Analysiere, ob es korrekt formatiert ist.
- Prüfe Reihenfolge, Syntax, Abstände, Trennlinien (`---`).
- Vergleiche es mit meinem bevorzugten Format.
- Gib Verbesserungsvorschläge oder bestätige, dass alles korrekt ist.

---

