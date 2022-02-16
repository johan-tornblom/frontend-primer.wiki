Du ska få en kort övning i att använda WSL.
Målet är att skapa en projektmapp, där dina olika projekt kommer att ligga, samt ditt första projekt!

projects/  
├─ hello-world/  
│  ├─ index.js  

**Steg 1: Öppna WSL**  
* Tryck WIN + Q  
* Sök efter `WSL`  
* Klicka på sökresultatet  
  
**Steg 2: Navigera till C-disken  **
* Skriv `/mnt/c` och tryck ENTER  
  
**Steg 3: Skapa projektmappen  **
* Skriv `mkdir projects` och tryck ENTER  
* Skriv sedan `cd projects` och tryck ENTER  
* Nu har du skapat mappen `projects` och öppnat den  
  
**Steg 4: Skapa en mapp för ditt första projekt  **
* Skriv `mkdir hello-world` och tryck ENTER  
* Skriv `cd hello-world` och tryck ENTER  
  
**Steg 5: Skapa en javascript-fil  **
* Skriv `touch index.js` och tryck ENTER  
  
**Steg 6: Öppna och ändra i filen  **
* Skriv `sudo nano index.js` och tryck ENTER  
* Nu öppnas filen i nano-editorn  
* Skriv `console.log("Hello world!");`  
* Tryck ctrl + X och sedan ENTER  

**Steg 7: Kör filen i NodeJS  **
* Skriv `node index.js` och tryck ENTER  
* Vad står det?