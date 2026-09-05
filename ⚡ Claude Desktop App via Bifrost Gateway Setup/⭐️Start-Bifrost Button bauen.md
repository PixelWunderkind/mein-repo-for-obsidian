Alles klar, Pixel — hier ist die **überarbeitete Obsidian‑Version**, jetzt **mit gelbem Stern vor jeder größeren Überschrift** und weiterhin mit deiner gewünschten **großen, lila Blitz‑Überschrift**.

---

# ⚡️ **Bifrost & PowerShell – Wichtig für Claude Desktop**

## ⭐️ **Warum PowerShell & Bifrost laufen müssen**

**Ja, absolut.**  
Die PowerShell und das Bifrost‑Gateway **müssen dauerhaft im Hintergrund laufen**, solange du die Claude Desktop App verwendest.

Bifrost fungiert als **lokaler Server (Backend)**.  
Sobald du das PowerShell‑Fenster schließt oder den Prozess beendest, wird die Verbindung zwischen Claude und OpenRouter **sofort getrennt**.  
Die Claude‑App meldet dann **Verbindungsfehler**, weil ihr „Server“ nicht mehr erreichbar ist.

---

## ⭐️ **Effizienter Workflow für den Alltag**

Damit du nicht jedes Mal alles manuell starten musst, solltest du den Prozess **automatisieren**.

---

## ⭐️ **Option 1: Start‑Skript (Empfohlen)**

Erstelle eine kleine Batch‑Datei, die das Gateway mit einem Doppelklick startet.

### **Schritte**

1. Rechtsklick auf den Desktop → **Neu** → **Textdokument**
2. Datei umbenennen in `Start-Bifrost.bat`
3. Folgenden Code einfügen:

```cmd
@off
echo Starte Bifrost AI Gateway auf F:...
cd /d F:\Bifrost-Gateway
powershell -NoExit -Command "Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process; npx -y @maximhq/bifrost"
```

### **Nutzung**

- Doppelklick auf `Start-Bifrost.bat`
- Fenster **minimieren** (nicht schließen)
- Claude Desktop App starten

---

