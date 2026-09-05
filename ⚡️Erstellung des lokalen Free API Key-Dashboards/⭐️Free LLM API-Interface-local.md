# ⚡️ **PowerShell‑Ablauf für Installation & Setup**

## ⭐️ **1. Verzeichnis anlegen & hineinwechseln**

Zuerst wechselst du auf das Laufwerk `F:`, erstellst den Hauptordner und gehst hinein:

```powershell
# Auf Festplatte F: wechseln
F:

# Hauptordner für das Interface erstellen
New-Item -ItemType Directory -Path "F:\Free LLm Api Interface" -Force

# In den erstellten Hauptordner wechseln
cd "F:\Free LLm Api Interface"
```

---

## ⭐️ **2. Projekt von GitHub klonen & betreten**

Hole dir den Quellcode aus dem Repository und wechsle in den Projektordner:

```powershell
# Das Repository in den aktuellen Ordner klonen
git clone https://github.com/BEISPIEL-REPOSITORY/freellmapi.git

# In das geklonte Projektverzeichnis wechseln
cd freellmapi
```

---

## ⭐️ **3. Dashboard & Backend‑Abhängigkeiten installieren**

Installiere alle benötigten Node‑Pakete:

```powershell
# Installiert alle Module aus der package.json
npm install
```

---

## ⭐️ **4. .env‑Datei automatisch erstellen**

Erstelle die `.env`‑Datei inklusive `ENCRYPTION_KEY` direkt per PowerShell:

```powershell
# Erstellt die .env-Datei und schreibt den Encryption-Key hinein
AnsiFilter | Out-File -FilePath .env -InputObject "ENCRYPTION_KEY=64_stelliger_zufälliger_hex_code_für_die_lokale_sicherheit" -Encoding utf8
```

---

## ⭐️ **5. Server & Dashboard starten**

Starte die lokale Entwicklungsumgebung:

```powershell
# Startet den Server und das Web-Interface
npm run dev
```

---



