# Testplan

Denna testplan beskriver hur applikationen testas för att säkerställa att kraven i **Product-backlog.md** uppfylls.

## Testverktyg
- **Manuell testning:** Utförs enligt steg-för-steg-beskrivningar i denna testspecifikation.
- **Automatisk testning:** Testramverket Jest används för de automatiska tester som är definierade i denna testspecifikation.

## URL
- [Rallybana.se](https://rallybana.se)

## Testfall manuella tester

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
    4. Kontrollera att namnet sparas korrekt genom att navigera till biblioteket genom att klicka på "Banor".

- **KR2.2:** Verifiera att systemet validerar att namnet är unikt.  
  - **Steg-för-steg:**
    1. Skapa en ny bana och försök spara den med ett namn som redan används.
    2. Kontrollera att systemet visar ett felmeddelande om att namnet inte är unikt, och användaren erbjuds möjligheten att skriva över den befintliga banan.

- **KR2.3:** Verifiera att banans layout och metadata sparas korrekt i databasen.  
  - **Steg-för-steg:**
    1. Skapa en ny bana med flera skyltar.
    2. Spara banan.
    3. Navigera till biblioteket genom att klicka på "Banor".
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
    3. Klicka på "Skapa konto".
    4. Verifiera att kontot skapats genom att försöka logga in med dina användaruppgifter.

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

## Testfall automatiska tester

### Testfall A1: Översätt RESTapi:s HTTP-statuskoder till användarvänliga felmeddelanden

**Test-ID:** A1  
**Syfte:** Verifiera att alla HTTP-statuskoder från REST-API översätts till rätt felmeddelande för användaren.  
**Testfil:** `/__tests___/errorUtils.test.js`  
**Testdata:** Mockade svar med olika HTTP-statuskoder (400, 401, 404, 500 ...).  
**Steg-för-steg:**  
1. Kör `docker compose -f compose.dev.yaml run --rm banbyggaren npm test` för att starta applikationens Docker-containrar och köra testet i containern.
2. Testet skickar mockade svar till `/public/js/errorUtils.js`.
3. Testet kontrollerar att rätt felmeddelande returneras för varje kod. 
4. Resultat visas i terminalen.

**Förväntat resultat:**  
 - Varje HTTP-statuskod ger rätt och användarvänligt felmeddelande.  
 
**Kommentar:**  
Detta test körs automatiskt i Gitlabs pipeline vid merge/push till main-branchen.

---

### Testfall A2: Kontrollera ägarskap av bana vid åtkomst eller modifiering

**Test-ID:** A2  
**Syfte:** Verifiera att middleware-funktionen `checkOwnership` endast tillåter åtkomst eller modifiering av en bana om användaren är dess ägare.  
**Testfil:** `/src/middleware/checkOwnership.js`  
**Testdata:** Mockade request- och user-objekt med olika ägare.  
**Steg-för-steg:**  
1. Kör `docker compose -f compose.dev.yaml run --rm banbyggaren npm test` för att starta applikationens Docker-containrar och köra testet i containern.
2. Testet anropar `checkOwnership` med olika kombinationer av användare och ägare.
3. Testet kontrollerar att `next()` anropas utan argument om användaren är ägare.
4. Testet kontrollerar att `next()` anropas med ett felobjekt (status 403) om användaren inte är ägare.
5. Testet kontrollerar att `next()` anropas med ett felobjekt om ett undantag kastas.
6. Resultat visas i terminalen.

**Förväntat resultat:**
- Om användaren är ägare anropas `next()` utan argument.  
- Om användaren inte är ägare anropas `next()` med ett felobjekt med status 403.  
- Om ett undantag kastas anropas `next()` med ett felobjekt.

**Kommentar:**  
Detta test körs automatiskt i Gitlabs pipeline vid merge/push till main-branchen.

## Teststrategi
1. **Prioritering:** Testa riskfyllda delar först, enligt risklistans prioordning.
2. **Manuell testning:** Utförs för alla funktioner enligt steg-för-steg-beskrivningar.
3. **Automatisk testning:** Utförs automatiskt i Gitlab pipeline.
4. **Dokumentation:** Alla testresultat dokumenteras i filen testrapport.

---