Erstelle eine Textdatei, benenne sie um und speichere sie als .bat.  
 
Sie dient als Startknopf, um die Gateways zu öffnen!  
 
 
 ⭐️1. - Start-Bifrost-claude.bat  
 
@echo off  
echo Starte Bifrost AI Gateway auf F:...  
cd /d F:\Bifrost-Gateway  
 
:: Startet den Browser verzögert im Hintergrund, ohne ein neues CMD-Fenster zu öffnen  
start /b cmd /c "timeout /t 6 /nobreak >nul && start http://localhost:8080/workspace/dashboard"  
 
:: Startet das Gateway direkt in DIESEM Fenster  
powershell -NoExit -Command "Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process; npx -y @maximhq/bifrost"  
