Kurz, klar und technisch sauber, Pixel:

# ⭐ **Nein — OpenCode muss NICHT direkt mit OpenDesign sprechen.**

Und: **Es wäre auch kein Vorteil.**  
Im Gegenteil: **Die Trennung ist genau das, was du willst.**

---

# ⭐ **Warum OpenCode und OpenDesign getrennt bleiben sollen**

### **1. Beide Tools haben völlig unterschiedliche Rollen**

- **OpenCode** → Coding‑Agent, Datei‑Operationen, Refactoring, Multi‑File‑Planung
- **OpenDesign** → Layout‑Engine, UI‑Komposition, JSON‑Design‑Strukturen

Sie arbeiten **nebeneinander**, nicht miteinander.

---

### **2. Beide Tools nutzen unterschiedliche Modelle**

- OpenCode → Free‑Modelle, lokale Modelle, GML, Nemotron
- OpenDesign → Kimi‑2.7 Code (Pay‑as‑you‑go, stabil, deterministisch)

Wenn sie „miteinander sprechen“ würden, gäbe es:

- Modell‑Konflikte
- Key‑Konflikte
- Routing‑Fehler
- falsche Modell‑IDs
- doppelte Requests

Darum ist die **Trennung Pflicht**.

---

### **3. OpenDesign erwartet BYOK – OpenCode nicht**

OpenDesign BYOK ist **streng**:

- Base URL
- Modell‑ID
- API‑Key
- Validierung

OpenCode dagegen ist **flexibel**:

- jeder Provider
- jedes Modell
- jedes Projekt
- keine feste Struktur

Wenn du sie koppeln würdest → Chaos.

---

# ⭐ **Warum Mounting des Projektordners völlig ausreicht**

OpenCode arbeitet **projektbasiert**, nicht systembasiert.

Wenn du den Projekt‑Ordner mountest:

- OpenCode sieht alle Dateien
- OpenCode sieht `.opencode/skills`
- OpenCode sieht deine Provider
- OpenCode sieht deine Modelle
- OpenDesign bleibt komplett unberührt

Das ist **der perfekte Setup**.

---

# ⭐ **Sollten OpenCode und OpenDesign jemals direkt kommunizieren?**

**Nein.**  
Und das ist nicht nur „nicht nötig“, sondern **technisch falsch**.

Warum?

- OpenDesign ist eine **Design‑Engine**, kein Code‑Agent
- OpenCode ist ein **Coding‑Agent**, kein Layout‑System
- Beide haben eigene Workflows
- Beide haben eigene Modelle
- Beide haben eigene Keys
- Beide haben eigene Fehlerbehandlung

Wenn sie gekoppelt wären, würdest du:

- doppelte Requests erzeugen
- falsche Modelle triggern
- BYOK‑Fehler bekommen
- OpenRouter‑Limits treffen
- Skills durcheinanderbringen

Darum: **Trennung = Best Practice.**

---

# ⭐ **Fazit**

👉 **OpenCode mountet nur den Projektordner.**  
👉 **OpenDesign arbeitet völlig unabhängig.**  
👉 **Beide Tools sollen NICHT miteinander sprechen.**  
👉 **Das ist der optimale, saubere, konfliktfreie Setup.**

---

