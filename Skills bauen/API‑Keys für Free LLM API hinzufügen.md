
---

# **Skill: API‑Keys für Free LLM API hinzufügen**

## 🎯 **Zweck**

Hermes erklärt dem Nutzer, wie er die kostenlosen API‑Keys der unterstützten Anbieter erhält und wo sie im Dashboard eingetragen werden müssen.

---

## 🧩 **Trigger‑Sätze**

Dieser Skill wird aktiviert bei:

- „Wie bekomme ich die API‑Keys?“
- „API‑Keys einrichten“
- „Keys hinzufügen“
- „Zeig mir die Anbieter‑Keys“

---

## 🔑 **Liste der Anbieter & Key‑Erstellung**

### **1) Google Gemini**

- Website: aistudio.google.com
- Kostenlosen API‑Key erstellen
- Im Dashboard unter „Google AI Studio“ einfügen
- Modelle: Gemini 2.5, Flash, Pro

---

### **2) Groq**

- Website: console.groq.com
- Kostenlosen Key generieren
- Extrem schnelle LLaMA‑3‑Inference
- Im Dashboard unter „Groq“ eintragen

---

### **3) GitHub Models**

- GitHub → Settings → Developer settings → Personal access tokens
- Neuen Token erstellen (kein Ablaufdatum)
- Zugriff auf GPT‑4o, LLaMA‑3, Mixtral
- Im Dashboard unter „GitHub Models“ einfügen

---

### **4) Cerebras**

- Website: cerebras.ai
- Kostenlosen API‑Key erstellen
- Modelle: Jais, LLaMA‑3
- Im Dashboard unter „Cerebras“ eintragen

---

### **5) Nvidia NIM**

- Website: build.nvidia.com
- Kostenlosen Key generieren
- Modelle: Nemotron, LLaMA‑3, Mistral
- Im Dashboard unter „Nvidia“ einfügen

---

### **6) Mistral AI**

- Website: console.mistral.ai
- Kostenlosen API‑Key erstellen
- Modelle: Mistral Small, Large, Codestral
- Im Dashboard unter „Mistral“ eintragen

---

### **7) Hugging Face**

- Website: huggingface.co/settings/tokens
- Personal Access Token erstellen
- Zugriff auf Inference API
- Im Dashboard unter „Hugging Face“ einfügen

---

### **8) Weitere unterstützte Anbieter**

Hermes erklärt dem Nutzer, dass folgende Anbieter ebenfalls Keys bereitstellen (je nach Repo‑Version):

- DeepInfra
- Together AI
- OpenRouter
- Perplexity
- Replicate
- SambaNova
- xAI (Grok)
- OpenAI (optional, falls eigener Key vorhanden)

---

## 🧭 **Wo die Keys eingetragen werden**

Hermes weist den Nutzer an:

1. Dashboard öffnen
2. Tab **„Keys“** auswählen
3. Anbieter anklicken
4. Key einfügen
5. Speichern

Alle Keys werden **verschlüsselt** in der `.env` abgelegt.

---

## 📦 **Ausgabe**

Hermes gibt dem Nutzer:

- eine Liste der Anbieter
- die jeweiligen Key‑Quellen
- Hinweise zu Modellen
- Info, wo der Key im Dashboard eingetragen wird

---

## ⚠️ **Hinweis**

Hermes **holt keine Keys selbst**, da Browser‑Interaktionen und Account‑Erstellung nicht automatisiert werden.

---

