
---

# ⚡ **Skill‑Installation: planning‑with‑files**

> **„Dokumentation zur Installation des Skills _planning‑with‑files_ in ein bestehendes OpenCode‑Projekt.  
> Klare Schritte, moderne Struktur, kurze Absätze.“**

---

# ⭐ **1. Skill aus GitHub herunterladen**

- Öffne den GitHub‑Ordner des Skills `planning-with-files`.
    
- Klicke auf **Code → Download ZIP**.
    
- Alternativ direkt über den Link:
    
    ```text
   https://github.com/<USER>/<REPO>/tree/main/.opencode/skills/planning-with-files
    ```
    
- Speichere die ZIP‑Datei lokal, z. B.:
    
    ```text
    planning-with-files.zip
    ```
    

---

# ⭐ **2. Projektpfad prüfen**

- Projektverzeichnis öffnen:
    
    ```text
    F:\Cline-Workspace\Konfigurator-Website
    ```
    
- Sicherstellen, dass du im **Root** des Projekts bist (dort, wo `package.json` liegt).
    

---

# ⭐ **3. `.opencode`‑Struktur anlegen**

- Im Projektordner erstellen:
    
    ```text
    .opencode
    ```
    
- Darin erstellen:
    
    ```text
    .opencode\skills
    ```
    

> Wichtig: Der Punkt vor `opencode` ist Teil des Namens.

---

# ⭐ **4. Skill‑Ordner anlegen**

- In `skills` den Ordner erstellen:
    
    ```text
    planning-with-files
    ```
    
- Name exakt: `planning-with-files`  
    (klein, mit Bindestrichen, ohne Zusätze)
    

---

# ⭐ **5. ZIP in den Skill‑Ordner entpacken**

- ZIP `planning-with-files.zip` öffnen.
    
- **Kompletten Inhalt** in diesen Ordner entpacken:
    
    ```text
    .opencode\skills\planning-with-files\
    ```
    
- Keine zusätzliche Zwischenebene wie:
    
    ```text
    planning-with-files\planning-with-files\...
    ```
    

---

# ⭐ **6. Struktur kontrollieren**

Die finale Struktur muss so aussehen:

```text
.opencode/
  skills/
    planning-with-files/
      SKILL.md
      reference.md
      examples.md
      scripts/
      templates/
```

> Checkliste:  
> – `SKILL.md` liegt direkt in `planning-with-files`  
> – `scripts` und `templates` liegen ebenfalls in `planning-with-files`

---

# ⭐ **7. OpenCode neu starten**

- VS Code schließen.
- Projekt erneut öffnen.
- OpenCode lädt beim Start alle Skills neu.

---

# ⭐ **8. Skill in OpenCode prüfen**

- `Ctrl + Shift + P` öffnen.
    
- Befehl eingeben:
    
    ```text
    OpenCode: Skills
    ```
    
- In der Liste nach **`planning-with-files`** suchen.
    
- Wenn sichtbar → Skill ist korrekt eingebunden.