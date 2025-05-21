# Buggrapport

Här dokumenteras upptäckta buggar och fel i applikationen.

---

<!-- ## Buggrapport-mall

**ID:**  
**Datum rapporterad:**  
**Rapporterad av:**  
**Version:**  
**Allvarlighetsgrad:** (Låg/Medel/Hög/Kritisk)  
**Status:** (Öppen/Under arbete/Åtgärdad/Stängd)  

**Beskrivning:**  
*Kortfattad beskrivning av buggen.*

**Steg för att återskapa:**  
1.  
2.  
3.  

**Förväntat resultat:**  
*Vad borde ha hänt?*

**Faktiskt resultat:**  
*Vad hände istället?*

**Skärmdump/bilaga:**  
*(Valfritt, lägg till bild eller länk)*

**Kommentar:**  
*(Valfritt, övrig information)*

--- -->


**ID:** 2025-05-20-01  
**Datum rapporterad:** 2025-05-20  
**Rapporterad av:** Andreas Eriksson  
**Version:** 4.0.0  
**Allvarlighetsgrad:** Medel  
**Status:** Öppen  

**Beskrivning:**  
Export av PDF är inte möjlig om skyltarna inte numrerats.

**Steg för att återskapa:**  
1. Skapa en bana med flera skyltar.  
2. Klicka på "Exportera som PDF".  
3. Observera flashmeddelandet som talar om att exporten misslyckats.

**Förväntat resultat:**  
PDF-filen skapas och laddas ner.

**Faktiskt resultat:**  
Exporten misslyckas och ett flashmeddelande visas.

**Kommentar:**  
Buggen uppkom efter att skylttabellen lades till på den exporterade PDF-en.
Koden förutsätter att den finns i DOM, men den läggs till i DOM först när minst en skylt är numrerad.

**Förslag till lösning:**   
Funktionen exportMap() som exporterar till PDF inkluderar bara tabellen om den existerar i DOM.

---

**ID:** 2025-05-19-01  
**Datum rapporterad:** 2025-05-19  
**Rapporterad av:** Andreas Eriksson  
**Version:** 4.0.0  
**Allvarlighetsgrad:** Medel  
**Status:** Öppen  

**Beskrivning:**  
Vid numrering av skyltar kan man klicka flera gånger på samma skylt flera gånger. Varje klick ökar skyltens ordningsnummer med ett. Detta orsakar glapp i ordningsföljden.

**Steg för att återskapa:**  
1. Skapa en bana med flera skyltar.  
2. Klicka på numreringsverktyget.
3. Klicka på en skylt, observera att det får ordningsnummer 1
4. Klicka på skylten igen, observera att ordningsnumret ökar till 2.

**Förväntat resultat:**  
När en skylt fått ett ordningsnummer ska inte upprepade klick på samma skylt öka ordningsnumret.

**Faktiskt resultat:**  
Ordningsnumret ökar med ett för varje klick.

**Kommentar:**  
Buggen existerar för att det inte finns något i koden som hindrar att en skylt som redan fått ett ordningsnummer får ett nytt, och index ökar med ett för varje klick.

**Förslag till lösning:**   
Vid klick kontrollera först om skylten redan har ett ordningsnummer.