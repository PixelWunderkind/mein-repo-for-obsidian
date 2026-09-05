# ⚡️ **Website‑Scan: Schritt‑für‑Schritt‑Anleitung für Pixel**

⭐️ ## **Überblick** Diese Anleitung zeigt dir **klar, kurz und wiederholbar**, wie du deine Webseite mit dem `website-code-scanner` scannst — **jedes Mal identisch**, ohne Mounting, ohne Projektwechsel‑Chaos.

⭐️ ## **1. Scanner‑Projekt öffnen**

### 🔧 Scanner‑Ordner auswählen

Öffne in OpenCode den Ordner:

Code

```
F:/website-code-scanner
```

Sobald er geladen ist, erscheint **unter der Eingabe‑Box** der Befehl:

Code

```
website-code-scanner
```

Damit ist der Scanner bereit.

⭐️ ## **2. Webseiten‑Pfad festlegen**

### 📁 Dein Webseiten‑Workspace

Merke dir den Pfad deiner Webseite:

Code

```
F:/Cline-Workspace/Konfigurator-Website
```

Dieser Pfad wird gleich als `--root` übergeben.

⭐️ ## **3. Scan starten**

### 🚀 Befehl eingeben

In die Eingabe‑Box von OpenCode schreibst du:

Code

```
website-code-scanner --root F:/Cline-Workspace/Konfigurator-Website
```

Dann **Enter** drücken.

### 🧠 Wichtig

- Die Webseite muss **nicht gemountet** sein.
    
- Sie muss **nicht geöffnet** sein.
    
- Der Scanner arbeitet direkt auf den Dateien.
    

⭐️ ## **4. Scan‑Ergebnis abwarten**

### 📊 Typische Ausgabe

Du bekommst eine Meldung wie:

- „Scan completed…“
    
- Anzahl Dateien
    
- Anzahl UI‑Elemente
    
- Komponenten
    
- Routen
    

Damit ist der Scan erfolgreich abgeschlossen.

⭐️ ## **5. Report öffnen**

### 📄 Speicherort

Der UI‑Report liegt immer im Webseiten‑Ordner:

Code

```
F:/Cline-Workspace/Konfigurator-Website/ui-map.json
```

Diesen kannst du öffnen in:

- OpenCode
    
- VS Code
    
- Browser
    
- JSON‑Viewer
    

⭐️ ## **6. Für andere Projekte wiederholen**

### 🔁 Nur den Pfad ändern

Wenn du ein anderes Projekt scannen willst:

Code

```
website-code-scanner --root F:/MeinAnderesProjekt
```

Der Ablauf bleibt **immer identisch**.

⭐️ ## **Fertig.** Diese Struktur kannst du dir in Obsidian ablegen — sie ist exakt das, was du brauchst, um den Scan **jedes Mal fehlerfrei** auszuführen.