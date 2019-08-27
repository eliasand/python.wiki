# Hur man installerar git via powershell.

### Börja med att installera chocolatey i powershell med kommandot.
  
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

### installera sen git med kommandot.

choco install git.portable

Nu borde git vara i din PATH men för att vara säker kan du följa dessa instruktioner.

1. Starta utforskaren.
2. Högerklicka på den här datorn, välj egenskaper.
3. Du får nu upp Kontrollpanelen, System och säkerhet, System.
4. Välj Avancerade systeminställningar.
5. Klicka på Miljövariabler.
6. Under Användarvariabler leta upp och dubbelklicka på Path.
7. Välj ny och skriv in sökvägen till \bin mappen i git katalogen. Jag hade C:\tools\portablegit\bin
8. Starta powershell (eller starta om det om du hade det igång) som administratör.
9. Skriv git, du bör få en lista över tillgängliga kommandon för programmet.
10. Klart.


Om något inte fungerar under installationen förslår jag att följa någons annans instruktion.