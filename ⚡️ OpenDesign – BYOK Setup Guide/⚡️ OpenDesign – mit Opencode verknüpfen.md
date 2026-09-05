
---

# ⚡️ **OpenDesign – BYOK Setup Guide (OpenRouter + Kimi 2.7 Code)**

---

## ⭐ **1. Architektur‑Übersicht & Vorbereitung**

Die Einrichtung des BYOK‑Modus (_Bring Your Own Key_) in OpenDesign erfordert eine klare Trennung der Entwicklungsumgebungen, um Konflikte zwischen verschiedenen KI‑Agenten (z. B. **OpenCode** und **OpenDesign**) zu vermeiden.

Während Code‑Generatoren über Free‑Keys oder lokale Gateways laufen können, benötigt die Design‑Zentrale ein **stabiles Pay‑as‑you‑go‑Modell** für unterbrechungsfreie Workflows.

### **Komponenten‑Matrix**

|Komponente|Modell|Key‑Typ|
|---|---|---|
|**OpenDesign**|**moonshotai/kimi-k2.7-code**|Pay‑as‑you‑go (z. B. OpenRouter)|
|**OpenCode**|**GML / Alternativen**|Free‑Key / Lokal (z. B. Nemotron‑Free)|

---

## ⭐ **2. Schritt‑für‑Schritt Einrichtung**

### **Schritt 2.1 – Navigation in die Einstellungen**

Öffne die Einstellungen in OpenDesign → **Ausführungsmodus**.  Oben rechts Zahnrad, Zahnrad.
Wähle oben den Modus **BYOK** und stelle sicher, dass das Protokoll auf Gateway - Benutzerdefinierter Anbieter** steht.

---

### **Schritt 2.2 – Bereinigung von Platzhaltern & Cache**

OpenDesign speichert manchmal automatisch generierte Dummy‑Keys.  
Diese führen serverseitig zu Fehlern.

- Feld **API‑Key komplett löschen**
- Keine Leerzeichen stehen lassen

---

### **Schritt 2.3 – Pay‑as‑you‑go API‑Key einfügen**

Füge deinen gültigen **OpenRouter‑Key** ein.

Achte darauf:

- Der Key beginnt mit `sk-or-v1-`
- Keine führenden oder nachgestellten Leerzeichen

---

### **Schritt 2.4 – Base URL korrigieren**

Fehlerhafte Tests überschreiben das URL‑Feld oft mit JSON‑Fehlern.

Lösche das Feld vollständig und trage exakt ein:

```
https://openrouter.ai/api/v1
```

---

### **Schritt 2.5 – Modell‑ID für Kimi zuweisen**

Scrolle zum Feld **Modell** und trage ein:

```
moonshotai/kimi-k2.7-code
```

Alternativ aus der Liste auswählen.

---

### **Schritt 2.6 – Verbindung testen**

Klicke auf **Testen** / **Test wiederholen**.

Erwartete Rückmeldung:

> _Verbunden. Antwort in [X] ms — 'ok'_

---

## ⭐ **3. Troubleshooting & Fehlervermeidung**

### **Fehler: 404 Model Not Found im URL‑Feld**

**Ursache:**  
Der API‑Key wurde gewechselt, während unten noch ein ungültiges Modell (z. B. gesperrtes Claude‑Modell) ausgewählt war.  
Der Hintergrundtest überschreibt die URL mit dem JSON‑Fehler.

**Lösung:**

- Base‑URL säubern
- Modell auf **Kimi** umstellen
- Test erneut ausführen

---

### **Fehler: Ungültiger API‑Key bei Free‑Modellen**

**Ursache:**  
Kimi‑Modelle wurden mit einem Nemotron‑Free‑Key aufgerufen.  
OpenRouter blockiert kostenpflichtige IDs auf Free‑Keys.

**Lösung:**  
Für Kimi zwingend **Pay‑as‑you‑go** verwenden.

---

## ⭐ **4. Abschließende Aktivierung**

Stelle sicher, dass dein OpenRouter‑Konto unter:

👉 **openrouter.ai/credits**

über ausreichendes Guthaben verfügt.

Sobald Credits aktiv sind, verarbeitet OpenDesign alle Layout‑ und Struktur‑Anfragen zuverlässig über das Modell:

**moonshotai/kimi-k2.7-code**

---

22.06.26