
# 💜 **⚡ Hermes Installation – Pixel Edition**

## ⭐ **1. Root‑Zugang (Ubuntu + Easypanel)**

- Root‑Passwort: `{{ROOT_PASSWORD}}`
- System: Ubuntu + Easypanel

---

## ⭐ **2. SSH‑Key erzeugen & hinterlegen**

- PowerShell:

```
ssh-keygen -t ed25519 -C "pixel"
```

- Public‑Key in Hostinger einfügen
- Fertig

---

## ⭐ **3. Easypanel testen**

Browser öffnen:

```
http://168.231.107.94:3000
```

Wenn Login erscheint → läuft.

---

## ⭐ **4. Easypanel Admin‑Konto**

- E‑Mail: `pixelwunderkin@gmail.com`
- Passwort: `{{EASYPANEL_PASSWORD}}`

---

## ⭐ **5. Hermes Installation über Hostinger**

- Hostinger → „Ändern Betriebssystem“ → „Docker Anzahl“
    
- Nach **Hermes** suchen
    
- Installieren:
    
    - Hermes Agent
    - Hermes WebUI
    - Hermes Workspace

**Hostinger konfiguriert alles automatisch korrekt.**

---

## ⭐ **6. Hermes Agent**

- Admin Username: `hermes`
- Admin Password: `{{AGENT_PASSWORD}}`

Agent testen:

```
http://168.231.107.94:8000
```

Erwartete Antwort:

```
{"status":"ok"}
```

---

## ⭐ **7. Hermes WebUI**

- WebUI Passwort: `{{WEBUI_PASSWORD}}`
- OpenRouter API‑Key: `{{OPENROUTER_API_KEY}}`

WebUI öffnen:

```
http://168.231.107.94:3000
```

---

## ⭐ **8. Hermes Workspace**

- Workspace Passwort: `{{WORKSPACE_PASSWORD}}`

Workspace öffnen:

```
http://168.231.107.94:5173
```

---

Wenn du willst, mache ich dir **eine zweite Version**:

- mit **Icons am Zeilenanfang**
- mit **Farb‑Tags**
- oder als **kompaktes Cheat‑Sheet**

Sag einfach:

**„Mach mir die kompakte Version“** oder  
**„Mach mir die Version mit Icons“**