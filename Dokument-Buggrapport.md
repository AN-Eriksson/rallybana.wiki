# Buggrapport

Här dokumenteras upptäckta buggar och fel i applikationen.

**ID:** 2025-05-20-01  
**Datum rapporterad:** 2025-05-20  
**Rapporterad av:** Andreas Eriksson  
**Version:** 4.0.0  
**Allvarlighetsgrad:** Medel  
**Status:** Stängd (2025-05-21)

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

**Stängningskommentar:**   
Signs-table elementet finns från och med version 5.0.0 alltid med i DOM även innan skyltarna numreras vilket löser problemet.

---

**ID:** 2025-05-19-01  
**Datum rapporterad:** 2025-05-19  
**Rapporterad av:** Andreas Eriksson  
**Version:** 4.0.0  
**Allvarlighetsgrad:** Medel  
**Status:** Stängd (2025-05-21) 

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

**Stängningskommentar:**   
Föreslagen lösning implementerad från och med version 5.0.0.

---

**ID:** 2025-05-22-01  
**Datum rapporterad:** 2025-05-22  
**Rapporterad av:** Andreas Eriksson  
**Version:** 5.0.0  
**Allvarlighetsgrad:** Medel  
**Status:** Stängd (2025-05-22) 

**Beskrivning:** 
När användaren är i numreringsläget och lägger till en ny skylt är den nya skylten inte möjlig att numrera utan att starta om numreringsläget.

**Steg för att återskapa:**  
1. Skapa en bana med flera skyltar.  
2. Klicka på numreringsverktyget.
3. Numrera minst en skylt, men inte alla.
4. Drag in en ny skylt från biblioteket och placera på kartan.
5. Klicka på den nya skylten och observera att den inte får något ordningsnummer.

**Förväntat resultat:**  
När numreringsläget är aktivt ska det inte gå att lägga till skyltar.

**Faktiskt resultat:**  
Det går att lägga till skyltar, men dessa nya skyltar kan inte numreras.

**Kommentar:**  
Buggen existerar för att de nya skyltarna inte existerade när eventlyssnare skapades.

**Förslag till lösning:**   
Förhindra att nya skyltar läggs till när numreringsläget är aktivt.

**Stängningskommentar:**   
Föreslagen lösning implementerad som en hotfix till version 5.
Numreringsläget har kompletterats med flashmeddelanden som informerar användaren om något gått fel och varför, och gör det tydligare om numreringsläget är aktivt eller ej.