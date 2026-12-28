# 📂 Mehrere `.md` + PDF als EIN gemeinsames Paket darstellen

Es gibt **3 praktische Wege**:

---

## 🅰️ Variante 1: Freigegebener Ordner (einfachste Lösung)

1. Erstelle in Google Drive einen **neuen Ordner**
2. Ziehe alle `.md`-Dateien und die PDF hinein
3. **Rechtsklick auf den Ordner → Freigeben**
4. Unter **Allgemeiner Zugriff** → **Jeder, der über den Link verfügt** + **Betrachter**
5. Gib **den Link zum Ordner** weiter

✅ Vorteil: Alle Originaldateien bleiben erhalten, Leute können einzelne Dateien öffnen oder herunterladen  
❌ Nachteil: Es ist kein einzelnes zusammengefasstes Dokument

---

## 🅱️ Variante 2: Alles in EINEM Google-Doc zusammenfügen

1. Erstelle ein neues Google-Dokument
2. Aktiviere Markdown: **Werkzeuge → Einstellungen → Markdown aktivieren**
3. Öffne jede `.md`-Datei, kopiere den Inhalt und füge ihn im neuen Dokument ein (mit **Einfügen aus Markdown**)
4. Zwischen den einzelnen Teilen kannst du mit `Strg + Enter` einen Seitenumbruch einfügen
5. Die PDF kannst du als **Bild** oder als **Link** im Dokument einfügen
6. Am Ende: **Datei → Herunterladen → PDF-Dokument (.pdf)**

✅ Vorteil: Ein einziges zusammenhängendes Dokument zum weitergeben  
❌ Nachteil: Die ursprünglichen `.md`-Dateien gehen als separate Quelldateien verloren

---

## 🅾️ Variante 3: Mit Pandoc (für saubere Markdown-Zusammenführung)

Wenn du Pandoc installiert hast, kannst du mehrere `.md`-Dateien direkt zu einer PDF zusammenbauen:

```
pandoc datei1.md datei2.md datei3.md -o gesamt.pdf
```

Danach kannst du diese neue Gesamt-PDF mit deiner vorhandenen PDF noch einmal zusammenfügen (z.B. mit **iLovePDF** oder **PDF Mergy**).

---

## 💡 Meine Empfehlung:

Nimm **Variante A (freigegebener Ordner)**, wenn die Leute die einzelnen `.md`-Dateien noch bearbeiten oder kopieren sollen.  
Nimm **Variante B oder C**, wenn du wirklich **ein einziges fertiges Dokument** weitergeben möchtest. 😊