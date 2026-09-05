
---

# ⚡ **Frame‑Extraction‑Pipeline für Scroll‑Scrubbing (Obsidian Callout Version)**

---

## > [!info] 🎬 **1. Video → JPG‑Frames (Ezgif)**

- Ezgif → **Video to JPG**
- `Video.mp4` auswählen
- **Video hochladen**
- **30 FPS** einstellen
- **max. 10 Sekunden**
- **Convert to JPG**
- **Download Frames as ZIP**

---

## > [!tip] 📦 **2. ZIP entpacken**

- ZIP mit **7‑Zip** entpacken
- Ordner öffnen
- Dateinamen prüfen (`0001.jpg`, `frame_1.jpg`, etc.)

---

## > [!important] 🎯 **3. Ziel‑Format der Frames**

Die Dateien müssen exakt so heißen:

```
frame0001.jpg
frame0002.jpg
frame0003.jpg
…
frame0300.jpg
```

---

## > [!question] 🧩 **4. Rename‑Script anfordern**

Sag: **„Rename Script bitte“**

---

## > [!code] 💻 **5. Rename‑Script (Windows .bat)**

```
@echo off
setlocal enabledelayedexpansion

set counter=1

for /f "delims=" %%f in ('dir /b /on frame*.jpg') do (
    set num=000!counter!
    set num=!num:~-4!
    ren "%%f" "frame!num!.jpg"
    set /a counter+=1
)

echo Fertig! Nummerierung wurde korrigiert.
pause
```

---

## > [!note] 📝 **6. .bat‑Datei erstellen**

1. Rechtsklick → **Neu → Textdokument**
2. Umbenennen in: `rename_frames.bat`
3. Rechtsklick → **Bearbeiten**
4. Script einfügen

---

## > [!warning] 📁 **7. .bat im Frames‑Ordner ausführen**

- `rename_frames.bat` **direkt in den Ordner mit den 300 Frames legen**
- Doppelklick
- Nummerierung wird automatisch korrigiert

---

## > [!success] 🚀 **8. Ergebnis**

Die Frames sind korrekt nummeriert und **bereit für Apple‑Style Scroll‑Scrubbing**.

---

