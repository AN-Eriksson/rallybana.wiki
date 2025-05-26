<!-- >Nu är det dags att sammanfatta projektet och ditt arbete. Slutrapporten blir en reflektion och tillbakablick på ditt arbete och din möjlighet att sammanfatta vad det är du har lärt dig i projektarbetet. Slutrapporten fungerar också som ett erfarenhetsdokument inför planering och genomförande av liknande projekt i framtiden. Innehållet i rapporten kan också ge förslag på nya idéer och vidareutveckling av applikationen. Slutrapporten blir slutpunkten på projektet.
>
>Slutrapporten innehåller en hel del reflekterande frågeställningar som bör besvaras för att öka kunskapen om både misstag och positiva effekter som ni kan dra nytta av i kommande projekt.
>
>## Vad innehåller en slutrapport?
>Rapporter kan skrivas på många olika sätt, med olika fokus och olika akademiskt djup. Den rapport du skall skriva i detta projekt är av “post mortem”-typ. Detta innebär att fokus i rapporten är att identifiera positiva och negativa erfarenheter av arbetet samt analysera hur dessa ska kunna upprepas respektive undvikas. Det vill säga det räcker inte med att säga “X” gick bra, utan du måste också reflektera och analysera kring varför “X” gick bra samt hur du ska kunna upprepa denna framgång.
>
>
>Din rapport skall innehålla, delar inom parantes är frivilliga.
>* **Titel** på ditt projekt, **författare** och **datum**
>* **Abstrakt:** Förklara enkelt, kort och koncist vad din rapport handlar om, samt vilka slutsatser du har kommit fram till. Som läsare vill man kunna få en snabb blick för om rapporten är “något för mig”.
>* **Inledning och bakgrund:** Här beskriver du kort och sakligt slutprodukten och projekts syfte/mål, arbetssätt, genomförande/teknik och annat som kan vara av intresse att veta kring vad som gjorts och hur det gjorts i projektet. Viktigt är att hålla sig till fakta och inte blanda in egna åsikter. Tänk också på att läsaren av rapporten kan ha en väldigt annorlunda bakgrund och t.ex. inte ha någon vidare erfarenhet av mjukvaruutveckling samtidigt som du inte kan beskriva allt från grunden, referera därför gärna till allmänt tillgängliga källor. Här passar det också med en eller flera bilder som visar på viktiga delar i produkten. Även en kort beskrivning av den övergripande arkitekturen passar här 
>* **Positiva erfarenheter:** Här beskriver du vad du anser gått extra bra i ditt projekt samt din analys av varför det gick bra och hur du ska kunna upprepa denna framgång i framtida projekt.
>* **Negativa erfarenheter:** Här beskriver du vad du anser gått dåligt i ditt projekt samt din analys av varför det gick dåligt och hur du ska undvika detta i framtida projekt.
>* **Sammanfattning:** Här knyter du ihop din rapport och drar slutsatser av dina erfarenheter och lärdomar. Blicka framåt och se utvecklingspotential hos både dig själv och din produkt. -->

<!-- Alternativ 1 – Offentlig kod och kravhantering, egen driftsättning och statusrapport

    Projektets kod har flyttats till ett publikt GitHub-repository.
    Kravspecifikation och tester har gjorts tillgängliga öppet på GitHub (t.ex. via Issues och .md filer i repot).
    Applikationen är driftsatt på en egen plattform utanför skolans servermiljö (t.ex. på en DigitalOcean Ubuntu VPS).  -->

# Projektets aktuella status

## Implementerat
All funktionalitet kopplat till användargränssnittet för att skapa en bana är implementerad (KR1)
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

En funktion för att rapportera buggar och föreslå förbättringar direkt via hemsidan ska tas fram.

## Teststatus
<!-- Sammanfatta vilka tester som har genomförts, vilka resultat de gett, samt om det finns kända buggar eller problem som återstår att lösa. -->
Alla tester för implementationer av krav KR1, KR2, KR3 och KR5 är godkända. Se [Kravspecifikation/Product backlog](Dokument-Product-backlog) och [Testspecifikation](Testning-Testspecifikation).   
De buggar som hittats vid testning under kursens gång finns beskrivna i [Buggrapport](Dokument-Buggrapport).  
Buggar som upptäcks framöver kommer läggas upp som issues på projektets GitHub-sida och hanteras därifrån.