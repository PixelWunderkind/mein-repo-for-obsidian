# 📑 Dokumentation: Wiederherstellung „Neues Textdokument“ im Rechtsklick‑Menü

## 🎯 Problem

Nach der Installation von **LibreOffice** ist der Eintrag **Rechtsklick → Neu → Textdokument** verschwunden. Dadurch konnte man keine neuen `.txt`‑Dateien (und damit auch keine neuen Markdown‑Dateien) mehr auf die gewohnte schnelle Weise erstellen.

## 🛠️ Ursache

LibreOffice hat bei der Installation die Windows‑Dateizuordnungen und Registry‑Einträge verändert und dabei den `ShellNew`‑Eintrag für `.txt` zerstört. Genau dieser Eintrag ist verantwortlich dafür, dass „Textdokument“ im Menü **Neu** erscheint.

## ✅ Komplette Vorgehensweise

### Schritt 1: Notepad öffnen

1. Klicke auf das Startmenü
2. Gib `Notepad` ein und öffne es

### Schritt 2: Den Registry‑Code hineinkopieren

Kopiere exakt diesen Text in das leere Notepad‑Fenster:

```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\.txt]
@="txtfile"
"Content Type"="text/plain"

[HKEY_CLASSES_ROOT\.txt\ShellNew]
"NullFile"=""
```

### Schritt 3: Die Datei speichern

1. Klicke auf **Datei → Speichern unter…**
2. **Speichern in:** Desktop (am besten, damit du sie sofort findest)
3. **Dateiname:**
    
    ```
    textwiederherstellen.reg
    ```
    
4. **Speichern als:** **Alle Dateien**
5. Klicke auf **Speichern**

### Schritt 4: Die Registry‑Datei ausführen

1. Gehe auf den Desktop
2. **Doppelklick** auf `textwiederherstellen.reg`
3. Bei der Sicherheitsabfrage klicke auf **Ja**
4. Bestätige die Meldung, dass die Daten erfolgreich hinzugefügt wurden

### Schritt 5: Den Windows‑Explorer neu starten

1. Drücke **Strg + Umschalt + Esc**, um den Task‑Manager zu öffnen
2. Suche in der Liste nach **Windows‑Explorer**
3. Rechtsklick darauf → **Neu starten**
4. Der Bildschirm flackert kurz — das ist normal!

### Schritt 6: Testen

Rechtsklick auf den Desktop oder in einen beliebigen Ordner → **Neu** ✅ Jetzt sollte **Textdokument** wieder ganz normal im Menü erscheinen! 🎉

## 📌 Zusatz: Direkt ein „Neues Markdown‑Dokument“ hinzufügen (optional)

Wenn du sogar direkt `.md`‑Dateien per Rechtsklick erstellen möchtest, nutze diese zweite `.reg`‑Datei:

```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\.md]
@="markdownfile"

[HKEY_CLASSES_ROOT\markdownfile]
@="Markdown-Dokument"
"FriendlyTypeName"="Markdown-Dokument"

[HKEY_CLASSES_ROOT\markdownfile\DefaultIcon]
@="C:\\Windows\\System32\\notepad.exe,0"

[HKEY_CLASSES_ROOT\markdownfile\ShellNew]
"NullFile"=""
```

Wieder als `markdown.reg` speichern, doppelklicken und Explorer neu starten! 😊