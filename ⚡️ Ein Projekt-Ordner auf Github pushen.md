## 🧩 **NOTIZ: Standard‑Prozess für neues GitHub‑Repo + Git‑Push (Pixel‑Modus)**

### 1. **Neues Repo auf GitHub anlegen**
- GitHub öffnen  
- **New Repository**  
- Name vergeben (z. B. *Keto‑Dashboard*)  
- Privat/Öffentlich egal  
- **NICHT** automatisch mit README initialisieren (sonst gibt’s Merge‑Konflikte beim ersten Push)

---

## 🟣 **1 — PGP/GPG‑Key mit Kleopatra erzeugen**
- Kleopatra öffnen  
- „Neues Schlüsselpaar erstellen“  
- Name: *André Schmolke*  
- Typ: **OpenPGP**  
- Key erzeugen  
- Public Key exportieren (ASCII‑Armor)

---

## 🟣 **2 — GPG‑Key in GitHub einfügen**
- GitHub → Settings  
- **SSH and GPG keys**  
- **New GPG key**  
- Exportierten Kleopatra‑Public‑Key einfügen  
- Speichern

---

## 🟣 **3 — Git für signierte Commits konfigurieren**
```powershell
git config --global user.signingkey <DEINE_KEY_ID>
git config --global commit.gpgsign true
```

---

## 🟣 **4 — SSH‑Key erzeugen**
```powershell
ssh-keygen -t ed25519 -C "PixelWunderkind"
```

---

## 🟣 **5 — SSH‑Agent starten & Key laden**
```powershell
eval $(ssh-agent)
ssh-add C:\Users\aschm\.ssh\id_ed25519
```

---

## 🟣 **6 — Public SSH‑Key kopieren**
```powershell
cat C:\Users\aschm\.ssh\id_ed25519.pub
```

---

## 🟣 **7 — SSH‑Key in GitHub einfügen**
- GitHub → Settings  
- **SSH and GPG keys**  
- **New SSH key**  
- Public Key einfügen  
- Speichern

---

## 🟣 **8 — Verbindung testen**
```powershell
ssh -T git@github.com
```

Erwartet:  
**Hi PixelWunderkind! You've successfully authenticated…**

---

## 🟣 **9 — In den Obsidian‑Vault wechseln**
```powershell
cd F:\MindVault\MindVault
```

---

## 🟣 **10 — Remote prüfen**
```powershell
git remote -v
```

Erwartet:  
`git@github.com:PixelWunderkind/mein-repo-for-obsidian.git`

---

## 🟣 **11 — Änderungen vorbereiten**
```powershell
git add .
```

---

## 🟣 **12 — Signierten Commit erstellen**
```powershell
git commit -m "Update"
```

(Kleopatra signiert automatisch.)

---

## 🟣 **13 — Pushen**
Erstes Mal:
```powershell
git push -u origin main
```

Danach immer:
```powershell:

cd F:\MindVault\MindVault
git add .
git commit -m "Update"
git push

---

