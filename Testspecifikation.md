<!-- Testspecifikationen visar hur testningen ska gå till och hur testning genomförs. 

Några angreppssätt för testning är:

* Test cases skrivs med hjälp av kraven. Testar så att systemet har den förväntade funktionaliteten ofta hittar man även svagheter i kraven när denna typ av testfall skrivs.
* Negativ testning – Använder “olämplig indata” och testar förväntade felmeddelanden. Testar det man inte ska kunna göra i systemet även detta ger ofta upphov till förbättrade och nya krav (t.ex. krav för felhantering)
* Automatiserad testning, kod skrivs som testar den kod som finns i systemet automatiskt. Testar att funktionerna i koden fungerar som tänkt. Finns även “robotar” som testar automatiskt via användargränssnittet t.ex. selenium.
* Explorativ testning, testaren använder systemet och loggar vad hen gör, om något oväntat dyker upp kan sedan ett testfall skapas med hjälp av loggen. Kan också ge en lista med förbättringspunkter och inte bara buggar.
* Stresstestning, systemet testas under extrema förhållanden (t.ex. väldigt mycket data, väldigt många användare, väldigt lite minne etc) för att se hur systemet reagerar under dessa omständigheter. Avslöjar ofta problem som kan vara svåra att hitta annars.
* Användartester – slutanvändare får använda systemet för att utföra sina tänkta uppgifter. Problem och kommentarer som uppkommer tas till vara. Kan används för att utvärdera användarvänlighet eller att jämföra olika tillvägagångssätt (A/B – testning). I detta projekt kan användartester göras så enkelt som att låta en eller flera kamrater använda systemet.

### Testning i projektet
I detta projekt vill vi att ni strävar efter att sätta upp en testmiljö där ni kan utföra automatiserad testning i form av enhetstestning och integreringstester. Du får själv undersöka vad det finns för verktyg kring testning för just den plattform du jobbar för. Oftast finns det färdiga testramverk som hjälper dig med detta så som mocha för javascript: https://www.youtube.com/watch?v=Q8Jl85FJz4E

Tänk också på att utforma din kod så att den blir testbar. Se till att varje funktion/funktion/modul/metod gör en sak som är enkel att skriva tester till. Naturligtvis är det svårt att testa hela applikationen med dessa automatiska tester eller att man inte kan/klarar sätta upp en automatiserad testningsmiljö för sin plattform. Då kan användartester utformas som man på ett noggrannare sätt måste beskriva i sin dokumentation (se nedan).

Testspecifikationen bör innehålla **en testplan** där testverktyg och din strategi för hur applikationen testas gås igenom. **Kort sagt hur en oberoende testare kan genomföra testerna som hör till applikationen.** Vilka tester finns, vilka delar testar de, vilka tester är ev. automatiserade, hur kör man igång dessa tester, vilka tester är manuella, hur går dessa tester till (steg-för-steg), när är de gjorda o.s.v. Vilka delar av applikationen är eventuellt inte testad.

Förutom en testplan **ska testspecifikationen innehålla en beskrivning de "test suits" som finns** och hur dessa är kopplade till de krav som finns på applikationen samt var i projektet man kan hitta dessa. Varje "test suit" består av flera "test cases" (testfall) för att täcka upp olika möjligheter i koden.

* Test suit - Inloggning till systemet
    * Testfall 1 - inloggning med korrekta uppgifter
    * Testfall 2 - Inloggning med felaktigt användarnamn
    * Testfall 3 - Inloggning med felaktigt lösenord
    * ...

Använder man automatiserad testning med hjälp av testramverk (så som mocha för javascript) dokumenteras testfallen med själva testkoden  (ge dem bra beskrivningar som tydligt visar vad testningen går ut på). Gör man användartester ska varje test case dokumenteras i testspecifikationen med följande information:

* Referens till vilket eller vilka krav som testas
* Indata specifikation, d.v.s. vilken indata skall användas
* Utdata specifikation, d.v.s. vilken utdata förväntas
* Steg för steg beskrivning hur testfallet genomförs (har man ett användningsfall så har man redan detta.)

**Målet är att en oberoende testare skall kunna genomföra och avgöra om avgöra om testet är lyckat eller inte.** Glöm inte heller att testning inte enbart är ett mekaniskt arbete, försök att vara kreativa era testfall och hitta kluriga situationer som ni inte tänkt på.

Testning över lag är ett svårt område och det kan alltid finnas buggar i ett system. Ett tecken på att man inte testar bra är att man inte hittar några buggar. **Arbeta kontinuerligt med testningen, prioritera testning av riskfyllda delar och vänta inte med testning till slutet! Glöm inte heller att använda din projektgrupp där ni hela tiden kan testa varandras applikationer och på så sätt hitta buggar** -->

# Testplan

Denna testplan beskriver hur applikationen testas för att säkerställa att kraven i **Product-backlog.md** uppfylls.

## Testverktyg
- **Manuell testning:** Utförs enligt steg-för-steg-beskrivningar i denna testplan.

## URL
- [Rallybana.se](https://rallybana.se)


## Testfall

### Testfall 1: Skapa ny bana (KR1)
- **Referens:** KR1  
- **Beskrivning:** Testfall för att verifiera att användaren kan skapa en ny bana och använda alla relaterade funktioner.  
- **Deltestfall:**  
  - **KR1.1:** Verifiera att användaren kan börja med en tom karta.  
  - **KR1.2:** Verifiera att användaren kan dra och släppa skyltar från ett bibliotek till kartan.  
  - **KR1.3:** Verifiera att användaren kan flytta redan placerade skyltar.  
  - **KR1.4:** Verifiera att användaren kan rotera skyltar på kartan.  
  - **KR1.5:** Verifiera att användaren kan ta bort skyltar från kartan.  
  - **KR1.6:** Verifiera att användaren kan numrera skyltarna i ordning.

#### Deltestfall
- **KR1.1:** Verifiera att användaren kan börja med en tom karta.  
  - **Steg-för-steg:**
    1. Öppna applikationen.
    2. Kontrollera att kartan är tom.

- **KR1.2:** Verifiera att användaren kan dra och släppa skyltar från ett bibliotek till kartan.  
  - **Steg-för-steg:**
    1. Öppna applikationen.
    2. Expandera något av skyltbiblioteken genom att klicka på en av de gröna knapparna längst ned på sidan.
    3. Välj en skylt, dra sedan skylten och släpp den på kartan.
    3. Kontrollera att skylten visas på kartan.

- **KR1.3:** Verifiera att användaren kan flytta redan placerade skyltar.  
  - **Steg-för-steg:**
    1. Placera en skylt på kartan.
    2. Klicka och dra skylten till en ny position.
    3. Kontrollera att skylten har flyttats.

- **KR1.4:** Verifiera att användaren kan rotera skyltar på kartan.  
  - **Steg-för-steg:**
    1. Placera en skylt på kartan.
    2. Klicka på skylten för att få upp skyltens verktygsfält.
    3. Klicka på någon av rotationsknapparna.
    4. Kontrollera att skylten har roterats korrekt.

- **KR1.5:** Verifiera att användaren kan ta bort skyltar från kartan.  
  - **Steg-för-steg:**
    1. Placera en skylt på kartan.
    2. Klicka på skylten för att få upp skyltens verktygsfält.
    3. Klicka på "X"
    4. Kontrollera att skylten har tagits bort.

- **KR1.6:** Verifiera att användaren kan numrera skyltarna i ordning.  
  - **Steg-för-steg:**
    1. Placera flera skyltar på kartan.
    2. Använd numreringsverktyget genom att klicka på den rosa knappen märkt "[#]" för att numrera skyltarna.
    3. Följ instruktionerna och numrera alla skyltar som inte hör till kategorin "Special" (dessa ska inte ha nummer).
    4. Kontrollera att skyltarna är numrerade i rätt ordning.

---

### Testfall 2: Spara bana (KR2)
- **Referens:** KR2  
- **Beskrivning:** Testfall för att verifiera att användaren kan spara en bana och att sparad data hanteras korrekt.  
- **Deltestfall:**  
  - **KR2.1:** Verifiera att användaren kan ge banan ett namn innan den sparas.  
  - **KR2.2:** Verifiera att systemet validerar att namnet är unikt.  
  - **KR2.3:** Verifiera att banans layout och metadata sparas korrekt i databasen.  

#### Deltestfall
- **KR2.1:** Verifiera att användaren kan ge banan ett namn innan den sparas.  
  - **Steg-för-steg:**
    1. Skapa en ny bana.
    2. Klicka på knappen med en diskettikon.
    3. Ange ett namn för banan i dialogrutan som dyker upp och bekräfta.
    4. Kontrollera att namnet sparas korrekt genom att navigera till biblioteket.

- **KR2.2:** Verifiera att systemet validerar att namnet är unikt.  
  - **Steg-för-steg:**
    1. Skapa en ny bana och försök spara den med ett namn som redan används.
    2. Kontrollera att systemet visar ett felmeddelande om att namnet inte är unikt, och användaren erbjuds möjligheten att skriva över den befintliga banan.

- **KR2.3:** Verifiera att banans layout och metadata sparas korrekt i databasen.  
  - **Steg-för-steg:**
    1. Skapa en ny bana med flera skyltar.
    2. Spara banan.
    3. Navigera till biblioteket.
    4. Öppna banan igen genom att klicka på "Ladda" och kontrollera att layout och metadata är intakta.

---

### Testfall 3: Exportera bana som PDF (KR3)
- **Referens:** KR3  
- **Beskrivning:** Testfall för att verifiera att användaren kan exportera en bana som en PDF-fil med korrekt innehåll.  
- **Deltestfall:**  
  - **KR3.1:** Verifiera att PDF-filen innehåller en visuell representation av banan.  
  - **KR3.2:** Verifiera att PDF-filen innehåller en tabell med skyltarnas nummer och detaljer.  

#### Deltestfall
- **KR3.1:** Verifiera att PDF-filen innehåller en visuell representation av banan.  
  - **Steg-för-steg:**
    1. Exportera en bana som du har öppen i editorn genom att klicka på knappen med en PDF-symbol.
    2. Kontrollera att webbläsaren laddar ner en pdf-fil.
    3. Öppna filen.
    4. Kontrollera att banans visuella representation finns i PDF-filen.

- **KR3.2:** Verifiera att PDF-filen innehåller en tabell med skyltarnas nummer och detaljer.  
  - **Steg-för-steg:**
    1. Exportera en bana som du har öppen i editorn genom att klicka på knappen med en PDF-symbol.
    2. Kontrollera att webbläsaren laddar ner en pdf-fil.
    3. Öppna filen.
    4. Kontrollera att en tabell med skyltarnas ordningsnummer och skyltnummer finns i PDF-filen.

---

### Testfall 4: Responsivt gränssnitt (KR4)
- **Referens:** KR4  
- **Beskrivning:** Testfall för att verifiera att applikationens gränssnitt är responsivt och fungerar på olika enheter.  
- **Deltestfall:**  
  - **KR4.1:** Verifiera att gränssnittet anpassar sig till olika skärmstorlekar.  
  - **KR4.2:** Verifiera att alla funktioner är tillgängliga på både mobil och dator.  
  - **KR4.3:** Verifiera att systemet använder en mobilvänlig navigationsmeny. 

#### Deltestfall
- **KR4.1:** Verifiera att gränssnittet anpassar sig till olika skärmstorlekar.  
  - **Steg-för-steg:**
    1. Öppna applikationen på en mobiltelefon.
    2. Kontrollera att gränssnittet anpassar sig till skärmstorleken.

- **KR4.2:** Verifiera att alla funktioner är tillgängliga på både mobil och dator.  
  - **Steg-för-steg:**
    1. Testa alla funktioner på en mobiltelefon.
    2. Upprepa samma tester på en dator.
    3. Kontrollera att alla funktioner fungerar på båda enheterna.

- **KR4.3:** Verifiera att systemet använder en mobilvänlig navigationsmeny.  
  - **Steg-för-steg:**
    1. Öppna applikationen på en mobiltelefon.
    2. Navigera genom menyerna.
    3. Kontrollera att navigationsmenyn är mobilvänlig.

---

### Testfall 5: Autentisering av användare (KR5)
- **Referens:** KR5  
- **Beskrivning:** Testfall för att verifiera att användaren kan autentisera sig korrekt i systemet.  
- **Deltestfall:**  
  - **KR5.1:** Verifiera att användaren kan registrera ett konto med användarnamn och lösenord.  
  - **KR5.2:** Verifiera att systemet validerar inloggningsuppgifter.  
  - **KR5.3:** Verifiera att användaren kan logga ut från applikationen.

#### Deltestfall
- **KR5.1:** Verifiera att användaren kan registrera ett konto med användarnamn och lösenord.  
  - **Steg-för-steg:**
    1. Navigera till registreringssidan genom att klicka på "Skapa konto" i högst upp på sidan.
    2. Fyll i de efterfrågade uppgifterna.
    3. Klicka på "Skapa konto" och verifiera att kontot skapas.

- **KR5.2:** Verifiera att systemet validerar inloggningsuppgifter.  
  - **Steg-för-steg:**
    1. Ange korrekta inloggningsuppgifter och logga in.
    2. Ange felaktiga inloggningsuppgifter och verifiera att inloggningen misslyckas.

- **KR5.3:** Verifiera att användaren kan logga ut från applikationen.  
  - **Steg-för-steg:**
    1. Logga in på applikationen.
    2. Klicka på "Logga ut".
    3. Kontrollera att användaren loggas ut.

---

### Testfall 6: Installation av PWA (KR6)
- **Referens:** KR6  
- **Beskrivning:** Testfall för att verifiera att applikationen kan installeras som en PWA och fungera offline.  
- **Deltestfall:**  
  - **KR6.1:** Verifiera att webbläsaren visar en installationsprompt för PWA.  
  - **KR6.2:** Verifiera att applikationen kan installeras på användarens enhet.  
  - **KR6.3:** Verifiera att applikationen fungerar offline efter installation. 

#### Deltestfall
- **KR6.1:** Verifiera att webbläsaren visar en installationsprompt för PWA.  
  - **Steg-för-steg:**
    1. Öppna applikationen i en webbläsare som stöder PWA.
    2. Kontrollera att installationsprompten visas.

- **KR6.2:** Verifiera att applikationen kan installeras på användarens enhet.  
  - **Steg-för-steg:**
    1. Klicka på "Installera".
    2. Kontrollera att applikationen installeras som en fristående app.

- **KR6.3:** Verifiera att applikationen fungerar offline efter installation.  
  - **Steg-för-steg:**
    1. Installera applikationen som en PWA.
    2. Stäng av internetanslutningen.
    3. Öppna applikationen och verifiera att den fungerar offline.

---

## Teststrategi
1. **Prioritering:** Testa riskfyllda delar först, enligt risklistans prioordning.
2. **Manuell testning:** Utförs för alla funktioner enligt steg-för-steg-beskrivningar.
3. **Dokumentation:** Alla testresultat dokumeteras i filen testrapport.

## Teststatus
- Testfall 1: Ej påbörjat  
- Testfall 2: Ej påbörjat  
- Testfall 3: Ej påbörjat  
- Testfall 4: Ej påbörjat  
- Testfall 5: Ej påbörjat  
- Testfall 6: Ej påbörjat  

---