⚡️ # **Vercel Dashboard – Richtige Schrittfolge (Pixel‑Modus)**

⭐️ ### **Schrittfolge**

1. **In der linken Sidebar auf Projects** klicken  
   → Du siehst deine Projektliste

2. **Oben rechts den weißen Button Add New** klicken  
   → Project

3. Im Menü **rechts unten** auf  
   **Create Empty Project** klicken  
   → Du landest in einem komplett leeren Projekt

4. Jetzt erscheint der **Upload‑Bereich**  
   → Hier kannst du deinen `dist.zip` **rein droppen**

5. Vercel zeigt dir die Dateien → **Deploy**  
   → Danach oben rechts **Visit**---

### ⭐ **Kurzfassung**
- Projects  
- Add New  
- Create Empty Project  
- ZIP droppen  
- Deploy  
- Visit

  
⚡️ # **zum Hosten auf Vercel – Finale Step‑by‑Step‑Anleitung**

⭐️ ### **Projekt öffnen** Öffne deinen Projektordner: 
                     `C:\Users\aschm\Desktop\Konfigurator-Website`

⭐️ ### **Terminal starten** Rechtsklick im Ordnerhintergrund: 
                → **„Im Terminal öffnen“ / „Open PowerShell window here“**

⭐️ ### **Ordner prüfen** Im Terminal:

Code

```
dir
```

`package.json` muss sichtbar sein.

⭐️ ### **Dependencies installieren**

Code

```
npm install
```

⭐️ ### **Produktions‑Build erzeugen**

Code

```
npm run build
```

Der Ordner **dist** erscheint.

⭐️ ### **dist‑Ordner öffnen** Pfad: `C:\Users\aschm\Desktop\Konfigurator-Website\dist`

⭐️ ### **dist zippen** Rechtsklick auf `dist` → **„Senden an → ZIP‑komprimierter Ordner“**

Ergebnis: `dist.zip`

⭐️ ### **ZIP auf Vercel Drop ziehen** 👉 **Vercel Drop** ZIP reinziehen 
                         → Dateien erscheinen → Button **„Deploy to Production“**

⭐️ ### **Visit klicken** Oben rechts **„Visit“** öffnen → Deine Website ist **online**.

⭐️ ### **Kurzfassung**

1. Projekt öffnen
    
2. Terminal öffnen
    
3. `npm install`
    
4. `npm run build`
    
5. `dist` finden
    
6. `dist` zippen
    
7. ZIP droppen
    
8. Deploy mit Visit drücken
    
9. Visit → Website live
    
    

