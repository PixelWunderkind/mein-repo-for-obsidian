Erstelle eine Textdatei, benenne sie um und speichere sie als .bat.  
 
Sie dient als Startknopf, um die Gateways zu öffnen!  
 
 
⭐️1. - Free LLm API-Interface.bat  
 
@echo off  
echo Wechsle in das Verzeichnis und starte den Free LLM API Entwicklungs-Server...  
cd /d "F:\Free LLm Api Interface\freellmapi"  
 
:: Startet den Standardbrowser mit der URL im Hintergrund  
start http://localhost:5173  
 
:: Startet den Entwicklungsserver  
npm run dev  
 
____________________________________________________________________________________  
 
 
