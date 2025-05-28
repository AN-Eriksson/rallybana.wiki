# Projektets aktuella status

## Implementerat
All funktionalitet kopplat till användargränssnittet för att skapa en bana är implementerad (KR1).  
Användaren kan välja skyltar från de olika skyltklasserna, placera dem på kartan, flytta runt, radera, rotera och ändra deras storlek.

När de önskade skyltarna placerats ut på kartan kan numreringsverktyget användas för att definiera ordningsföljden genom att i tur och ordning klicka på skyltarna.   
När en skylt fått ett ordningsnummer läggs den till i skylttabellen som visas intill bananan i användargränssnittet.

En färdig bana kan exporteras som en PDF-fil för nedladdning till användarens dator (KR3)
PDF-filen innehåller en grafisk representation av banan och banan i tabellformat.

Användaren kan registrera ett konto för att kunna spara banor i sitt personliga banbibliotek (KR5, KR2).  
Från banbiblioteket kan kartor öppnas på nytt för redigering.

## Vad som återstår

Applikationen stödjer ännu inte användning från touchenheter (mobil, surfplattor) och användargränsnittet är inte optimerat för dess mindre skärmar (KR4).

Applikationen kan ännu inte installeras som PWA (KR6).

## Utvecklingsprocesses status
Projektet anses levererat som en MVP i avseendet att de grundläggande kraven som behöver uppfyllas för att kunna användas för att skapa banor är uppfyllda.  
Applikationen är redo för bredare användartester och är därför publikt tillgänglig.

Samtidigt är tanken att projektet ska fortgå utanför kursens regi med utveckling av i första hand de krav som inte hanns med under kursens gång (KR4, KR6) för framtida leveranser.

En knapp som informerar användare om hur de kommer i kontakt med utvecklaren för att rapportera buggar och önska ny funktionalitet har lagts till.

## Teststatus
Alla tester för implementationer av krav KR1, KR2, KR3 och KR5 är godkända. Se [Kravspecifikation/Product backlog](Dokument-Product-backlog) och [Testspecifikation](Testning-Testspecifikation).   

De buggar som hittats vid testning under kursens gång finns beskrivna i [Buggrapport](Dokument-Buggrapport).   
Buggar som upptäcks framöver kommer läggas upp som issues på projektets GitHub-sida och hanteras därifrån.