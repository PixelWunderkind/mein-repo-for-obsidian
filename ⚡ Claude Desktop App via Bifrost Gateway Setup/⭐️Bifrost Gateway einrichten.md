# ⚡ Claude Desktop via Bifrost Gateway Setup

### 1. Vorbereitung & Installation

- **App Download:** [claude.com/download](https://claude.com/download) _(Stand: 07.06.26)_
    
- **Wichtig:** Nach der Installation die App **nicht** anklicken und **nicht** anmelden!
    

### 2. Lokales Verzeichnis & Backend-Start

1. Erstelle auf Laufwerk `F:` einen neuen Ordner: `F:\Bifrost-Gateway`
    
2. Drücke `Win + X` und öffne die **PowerShell**.
    
3. Führe die folgenden Befehle nacheinander aus:
    

PowerShell

```
# 1. In deinen Ordner auf Laufwerk F: wechseln
cd "F:\Bifrost-Gateway"

# 2. Bifrost herunterladen und lokal starten
npx -y @maximhq/bifrost
```

Kopieren

### 3. API-Key & Bifrost Konfiguration

1. Gehe zu **OpenRouter** und erstelle einen API-Key für das Modell:
    
    `nvidia/nemotron-3-super-120b-a12b:free`
    
2. Öffne das **Bifrost-UI** im Browser.
    
3. Navigiere zu **Model-Provider** ➔ Name auswählen ➔ API-Key einfügen ➔ Unten auf **Save** klicken.
    

### 4. Claude Desktop App anbinden

> ⚠️ **Wichtig:** In der Claude App weiterhin nicht einloggen!

1. Klicke oben links auf die **drei Striche** ➔ **Hilfe** ➔ **Probleme beheben**.
    
2. **Entwicklermodus aktivieren**.
    
3. Klicke erneut auf die **drei Striche** ➔ **Entwickler** ➔ **Drittanbieter Interferenz Konfigurieren**.
    

#### Connection-Gateway Einstellungen:

- **Erstes Dropdown:** `Static API-Key` wählen.
    
- **Gateway Base URL:** `http://localhost:8080/anthropic`
    
- **Gateway API-Key:** `sk-dummy-bifrost-gateway-key-1234567890abcdef`
    
- **Modelle:** Erkennung einschalten (`On`) und **Test Model discovery** ausführen.
    
- Klicke auf **Save & Restart it**.
    

4. Springe zur Fehlermeldung der Claude Desktop App und drücke **Check Again!**
    

### 5. Routing-Regel in Bifrost erstellen

Navigiere im Bifrost-UI zu **Modelle** ➔ **Routing-Regeln** ➔ **Neue Routing Regel erstellen**.

|**Feld**|**Wert**|
|---|---|
|**Name**|`Opus to free Nemotron`|
|**Description**|`Intercepts all Claude model requests from Claude Desktop and routes them to Nvidia Nemotron 120B free via OpenRouter`|
|**Status**|Regel aktivieren|
|**Priority**|`0`|

- Definiere die Bedingungen im **Rule Builder** und setze das entsprechende **Routing-Target** auf dein OpenRouter-Free-Modell.
    
- Gehe erneut zur Fehlermeldung der Claude Desktop App und drücke **Check Again!** ➔ Der Fehler verschwindet.
    

**Fertig!** Unten links in der Desktop App wird nun `Gateway` angezeigt.

### 6. Funktionsprüfung (Routing-Validierung)

Da im Interface der Claude App weiterhin "Claude 3.5 Sonnet" oder ein anderes Anthropic-Modell ausgewählt ist, muss überprüft werden, ob im Hintergrund tatsächlich das OpenRouter-Modell arbeitet.

#### Variante 1: Überprüfung via Terminal (Verbindlich)

Schau in die geöffnete PowerShell, in der `npx -y @maximhq/bifrost` läuft. Bei jeder Anfrage generiert das Gateway Live-Logs.

- **Ziel-Check:** Prüfe im Log, ob die Anfrage erfolgreich an die OpenRouter-Ziel-URL und das Modell `nvidia/nemotron-3-super-120b-a12b:free` weitergeleitet wurde.
    

#### Variante 2: Überprüfung im Chat (Achtung: Rollenverhalten)

Frag die KI im Chat:

> _"Welches KI-Modell bist du und von welchem Unternehmen wurdest du trainiert?"_

- **Hinweis:** Wenn die KI mit _"Ich bin Nemotron von Nvidia"_ antwortet, hat die Verschleierung auf Prompt-Ebene versagt, weil das Modell aus seiner vorgegebenen System-Rolle ausgebrochen ist.
    

### 7. Wichtige Limits (OpenRouter Free-Limit)

Da die kostenfreie Schiene ohne Einzahlung genutzt wird, greift das Standard-Limit von OpenRouter für reine Gratis-Accounts:

- **Tageskontingent:** Maximal **50 Anfragen pro Tag** für `:free`-Modelle.
    
- **Verhalten bei Limit-Erreichung:** Liefert Claude Desktop plötzlich keine Antworten mehr oder zeigt Bifrost Fehler in der PowerShell, ist das Tageslimit erschöpft. Der Zähler setzt sich am nächsten Tag automatisch zurück.

Video dazu: https://www.youtube.com/watch?v=4DlNb2weD_s

