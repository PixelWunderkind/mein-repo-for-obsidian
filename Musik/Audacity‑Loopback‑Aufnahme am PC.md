# 🟣 **Dokumentation: Audacity‑Loopback‑Aufnahme über Lautsprecher 
                   (Windows WASAPI)**

## 1) **Ziel**
PC‑Audio (Lautsprecher‑Ausgabe) direkt aufnehmen, ohne Datei‑Import, ohne Mikrofon, über **Windows WASAPI Loopback**.

---

# 🟣 **2) Voraussetzungen**
- Windows 10/11  
- Audacity installiert  
- Lautsprecher als aktives Wiedergabegerät  
- Song/Audio wird über Lautsprecher abgespielt

---

# 🟣 **3) Audacity‑Konfiguration**

## 3.1 **Geräte‑Werkzeugleiste aktivieren**
Ansicht → Werkzeugleisten → **Geräte‑Werkzeugleiste**

---

## 3.2 **Audiohost einstellen**
Audiohost → **Windows WASAPI**  
**Grund:** Nur WASAPI bietet System‑Loopback.

---

## 3.3 **Wiedergabegerät**
Wiedergabe → **Lautsprecher (High Definition Audio Device)**  
(oder dein spezifisches Lautsprechergerät)

---

## 3.4 **Aufnahmegerät**
Aufnahme → **Lautsprecher (WASAPI) (Loopback)**  
Wichtig:  
- Muss **Lautsprecher** sein (weil du darüber hörst)  
- Muss **WASAPI** sein  
- Muss **(Loopback)** anzeigen  
- Abgeschnittene Anzeige wie „…lo“ ist normal → bedeutet Loopback

---

## 3.5 **Kanäle**
Kanäle → **2 (Stereo)**  
(Loopback liefert Stereo‑Signal)

---

## 3.6 **Qualität**
Projekt‑Abtastrate → **44100 Hz**  
Standard‑Abtastrate → **44100 Hz**  
Standard‑Abtastformat → **32‑Bit‑Float**

---

# 🟣 **4) Aufnahmeprozess**

## 4.1 **Audio starten**
Song/Video/Stream am PC abspielen.

---

## 4.2 **Aufnahme starten**
Audacity → **● Aufnahme**  
Erwartetes Verhalten:
- Neue Spur erscheint  
- Pegel schlagen aus  
- Wellenform baut sich auf  
→ Loopback funktioniert

---

## 4.3 **Aufnahme stoppen**
Audacity → **■ Stop**

---

# 🟣 **5) Export**

Datei → Exportieren → **MP3**

Einstellungen:
- Bitratenmodus → **Konstant**  
- Bitrate → **64 kbps**  
- Kanal → **Mono**  
- Sample Rate → **44100 Hz**

Ergebnis:
- 3 Minuten ≈ **1.5 MB**  
- Saubere, klare Aufnahme  
- Kein Rauschen, kein Mikrofon, kein Hall

---

# 🟣 **6) Zusammenfassung (Pixel‑Modus)**

- WASAPI → ✔  
- Lautsprecher → ✔  
- Loopback → ✔  
- ● Aufnahme → ✔  
- MP3 Export → ✔  
- Ergebnis → **läuft perfekt**

---

Vorher transcrebieren über [https://huggingface.co/spaces/hf-audio/whisper-large-v3)

