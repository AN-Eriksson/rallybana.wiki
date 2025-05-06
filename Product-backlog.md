# Product Backlog (User Stories)

## Kravlista

| ID       | Namn                          | Typ              | Status       | Prioritet | Beroenden | Testfall                | Beskrivning                                                                 |
|----------|-------------------------------|------------------|--------------|-----------|-----------|-------------------------|-----------------------------------------------------------------------------|
| KR1      | Skapa ny bana                 | Funktionellt     | Påbörjat     | Hög       | -         | [Test1.1] - [Test1.6]   | Som användare vill jag kunna skapa en ny bana genom att placera ut skyltar. |
| KR1.1    | Börja med en tom karta        | Funktionellt     | Klart        | Hög       | KR1       | [Test1.1]               | Som användare vill jag kunna börja med en tom karta.                        |
| KR1.2    | Dra och släppa skyltar        | Funktionellt     | Klart        | Hög       | KR1       | [Test1.2]               | Som användare vill jag kunna dra och släppa skyltar från ett bibliotek.     |
| KR1.3    | Flytta skyltar                | Funktionellt     | Klart        | Hög       | KR1       | [Test1.3]               | Som användare vill jag kunna flytta redan placerade skyltar.                |
| KR1.4    | Rotera skyltar                | Funktionellt     | Klart        | Hög       | KR1       | [Test1.4]               | Som användare vill jag kunna rotera skyltar på kartan.                      |
| KR1.5    | Ta bort skyltar               | Funktionellt     | Ej testat    | Hög       | KR1       | [Test1.5]               | Som användare vill jag kunna ta bort skyltar från kartan.                   |
| KR1.6    | Numrera skyltar               | Funktionellt     | Ej påbörjat  | Hög       | KR1       | [Test1.6]               | Som användare vill jag kunna numrera skyltarna i ordning.                   |
| KR2      | Spara bana                    | Funktionellt     | Klart        | Hög       | KR1       | [Test2.1] - [Test2.4]   | Som användare vill jag kunna spara en bana i mitt personliga bibliotek.     |
| KR2.1    | Namnge bana                   | Funktionellt     | Klart        | Hög       | KR2       | [Test2.1]               | Som användare vill jag kunna ge banan ett namn innan jag sparar den.        |
| KR2.2    | Validera unikt namn           | Funktionellt     | Klart        | Hög       | KR2       | [Test2.2]               | Som användare vill jag att systemet validerar att namnet är unikt.          |
| KR2.3    | Spara layout och metadata     | Funktionellt     | Klart        | Hög       | KR2       | [Test2.3]               | Som användare vill jag att banans layout och metadata sparas i databasen.   |
| KR2.3    | Hämta karta från databasen    | Funktionellt     | Klart        | Hög       | KR2       | [Test2.4]               | Som användare vill jag att banans layout och metadata hämtas från databasen |
| KR3      | Exportera bana som PDF        | Funktionellt     | Påbörjat     | Medel     | KR2       | [Test3.1] - [Test3.3]   | Som användare vill jag kunna exportera en bana som en PDF-fil.              |
| KR3.1    | Generera visuell PDF          | Funktionellt     | Påbörjat     | Medel     | KR3       | [Test3.1]               | Som användare vill jag att PDF-filen innehåller en visuell representation.  |
| KR3.2    | Tabell med skyltar i PDF      | Funktionellt     | Ej påbörjat  | Medel     | KR3       | [Test3.2]               | Som användare vill jag att PDF-filen innehåller en tabell med skyltar.      |
| KR3.3    | Ladda ner PDF                 | Funktionellt     | Påbörjat     | Medel     | KR3       | [Test3.3]               | Som användare vill jag kunna ladda ner PDF-filen till min enhet.            |
| KR4      | Responsivt gränssnitt         | Kvalitetskrav    | Påbörjat     | Låg       | -         | [Test4.1] - [Test4.3]   | Som användare vill jag att applikationen fungerar på både dator och mobil.  |
| KR4.1    | Anpassa till skärmstorlekar   | Kvalitetskrav    | Påbörjat     | Låg       | KR4       | [Test4.1]               | Som användare vill jag att gränssnittet anpassar sig till olika skärmar.    |
| KR4.2    | Funktioner på alla enheter    | Kvalitetskrav    | Ej påbörjat  | Låg       | KR4       | [Test4.2]               | Som användare vill jag att alla funktioner är tillgängliga på alla enheter. |
| KR4.3    | Mobilvänlig navigering        | Kvalitetskrav    | Ej påbörjat  | Låg       | KR4       | [Test4.3]               | Som användare vill jag att systemet använder en mobilvänlig navigationsmeny.|
| KR5      | Autentisering av användare    | Projektkrav      | Ej påbörjat  | Låg       | -         | [Test5.1] - [Test5.3]   | Som användare vill jag kunna logga in och ut från applikationen.            |
| KR5.1    | Registrera konto              | Projektkrav      | Ej påbörjat  | Låg       | KR5       | [Test5.1]               | Som användare vill jag kunna registrera ett konto med användarnamn och lösenord. |
| KR5.2    | Validera inloggning           | Projektkrav      | Ej påbörjat  | Låg       | KR5       | [Test5.2]               | Som användare vill jag att systemet validerar mina inloggningsuppgifter.    |
| KR5.3    | Logga ut                      | Projektkrav      | Ej påbörjat  | Låg       | KR5       | [Test5.3]               | Som användare vill jag kunna logga ut från applikationen.                   |
| KR6      | Installation av PWA           | Projektkrav      | Ej påbörjat  | Låg       | -         | [Test6.1] - [Test6.3]   | Som användare vill jag kunna installera applikationen som en PWA.           |
| KR6.1    | Visa installationsprompt      | Projektkrav      | Ej påbörjat  | Låg       | KR6       | [Test6.1]               | Som användare vill jag att webbläsaren visar en installationsprompt för PWA.|
| KR6.2    | Installera applikationen      | Projektkrav      | Ej påbörjat  | Låg       | KR6       | [Test6.2]               | Som användare vill jag att applikationen kan installeras på min enhet.      |
| KR6.3    | Offlinefunktionalitet         | Projektkrav      | Ej påbörjat  | Låg       | KR6       | [Test6.3]               | Som användare vill jag att applikationen fungerar offline efter installation.|

## User Stories

### KR1: Skapa ny bana
- **Som** en användare  
- **vill jag** kunna skapa en ny bana genom att placera ut skyltar på en karta  
- **så att** jag kan planera en bana för rallylydnad.

#### Delkrav
1. **Som** en användare  
   **vill jag** kunna börja med en tom karta  
   **så att** jag kan skapa en bana från grunden.
2. **Som** en användare  
   **vill jag** kunna dra och släppa skyltar från ett bibliotek till kartan  
   **så att** jag enkelt kan placera ut skyltar.
3. **Som** en användare  
   **vill jag** kunna flytta och rotera skyltar på kartan  
   **så att** jag kan justera deras position och riktning.
4. **Som** en användare  
   **vill jag** kunna ta bort skyltar från kartan  
   **så att** jag kan korrigera misstag.
5. **Som** en användare  
   **vill jag** kunna numrera skyltarna i ordning  
   **så att** banan blir tydlig att följa.

**Testfall kopplade till KR1:**
- **[Test1.1]:** Verifiera att användaren kan börja med en tom karta.  
- **[Test1.2]:** Verifiera att användaren kan dra och släppa skyltar från ett bibliotek till kartan.  
- **[Test1.3]:** Verifiera att användaren kan flytta redan placerade skyltar.  
- **[Test1.4]:** Verifiera att användaren kan rotera skyltar på kartan.  
- **[Test1.5]:** Verifiera att användaren kan ta bort skyltar från kartan.  
- **[Test1.6]:** Verifiera att användaren kan numrera skyltarna i ordning.  

---

### KR2: Spara bana
- **Som** en användare  
- **vill jag** kunna spara en bana i mitt personliga bibliotek  
- **så att** jag kan återanvända den senare.

#### Delkrav
1. **Som** en användare  
   **vill jag** kunna ge banan ett namn innan jag sparar den  
   **så att** jag kan identifiera den enkelt.
2. **Som** en användare  
   **vill jag** att systemet validerar att namnet är unikt  
   **så att** jag inte råkar skriva över en befintlig bana.
3. **Som** en användare  
   **vill jag** att banans layout och metadata sparas i databasen  
   **så att** jag kan återställa den exakt som den var.

**Testfall kopplade till KR2:**
- **[Test2.1]:** Verifiera att användaren kan ge banan ett namn innan den sparas.  
- **[Test2.2]:** Verifiera att systemet validerar att namnet är unikt för användaren.  
- **[Test2.3]:** Verifiera att banans layout och metadata sparas korrekt i databasen.
- **[Test2.4]:** Verifiera att en sparad bana kan återställas till editorn från databasen.  

---

### KR3: Exportera bana som PDF
- **Som** en användare  
- **vill jag** kunna exportera en bana som en PDF-fil  
- **så att** jag kan skriva ut den och använda den offline.

#### Delkrav
1. **Som** en användare  
   **vill jag** att PDF-filen innehåller en visuell representation av banan  
   **så att** jag kan se hur den ser ut.
2. **Som** en användare  
   **vill jag** att PDF-filen innehåller en tabell med skyltarnas nummer och detaljer  
   **så att** jag får en tydlig översikt.
3. **Som** en användare  
   **vill jag** kunna ladda ner PDF-filen till min enhet  
   **så att** jag kan använda den när jag behöver.

**Testfall kopplade till KR3:**
- **[Test3.1]:** Verifiera att systemet genererar en PDF med en visuell representation av banan.  
- **[Test3.2]:** Verifiera att PDF-filen innehåller en tabell med skyltarnas nummer och detaljer.  
- **[Test3.3]:** Verifiera att användaren kan ladda ner PDF-filen till sin enhet.  

---

### KR4: Responsivt gränssnitt
- **Som** en användare  
- **vill jag** att applikationen fungerar på både dator och mobil  
- **så att** jag kan använda den på vilken enhet jag vill.

#### Delkrav
1. **Som** en användare  
   **vill jag** att gränssnittet anpassar sig till olika skärmstorlekar  
   **så att** det ser bra ut på alla enheter.
2. **Som** en användare  
   **vill jag** att alla funktioner är tillgängliga på både mobil och dator  
   **så att** jag inte begränsas av min enhet.
3. **Som** en användare  
   **vill jag** att systemet använder en mobilvänlig navigationsmeny  
   **så att** det är enkelt att navigera på mindre skärmar.

**Testfall kopplade till KR4:**
- **[Test4.1]:** Verifiera att gränssnittet anpassar sig till olika skärmstorlekar.  
- **[Test4.2]:** Verifiera att alla funktioner är tillgängliga på både mobil och dator.  
- **[Test4.3]:** Verifiera att systemet använder en mobilvänlig navigationsmeny.  

---

### KR5: Autentisering av användare
- **Som** en användare  
- **vill jag** kunna logga in och ut från applikationen  
- **så att** mina banor är skyddade och endast tillgängliga för mig.

#### Delkrav
1. **Som** en användare  
   **vill jag** kunna registrera ett konto med användarnamn, e-post och lösenord  
   **så att** jag kan skapa en personlig profil.
2. **Som** en användare  
   **vill jag** att systemet validerar mina inloggningsuppgifter  
   **så att** endast jag kan komma åt mitt konto.
3. **Som** en användare  
   **vill jag** kunna logga ut från applikationen  
   **så att** ingen annan kan använda mitt konto.

**Testfall kopplade till KR5:**
- **[Test5.1]:** Verifiera att användaren kan registrera ett konto med användarnamn, e-post och lösenord.  
- **[Test5.2]:** Verifiera att systemet validerar inloggningsuppgifter mot databasen.  
- **[Test5.3]:** Verifiera att användaren kan logga ut från applikationen.  

---

### KR6: Installation av PWA
- **Som** en användare  
- **vill jag** kunna installera applikationen som en PWA  
- **så att** jag kan använda den offline och som en fristående app.

#### Delkrav
1. **Som** en användare  
   **vill jag** att webbläsaren visar en installationsprompt för PWA  
   **så att** jag enkelt kan installera applikationen.
2. **Som** en användare  
   **vill jag** att applikationen kan installeras på min enhet  
   **så att** jag kan använda den som en fristående app.
3. **Som** en användare  
   **vill jag** att applikationen fungerar offline efter installation  
   **så att** jag kan använda den utan internetuppkoppling.

**Testfall kopplade till KR6:**
- **[Test6.1]:** Verifiera att webbläsaren visar en installationsprompt för PWA.  
- **[Test6.2]:** Verifiera att applikationen kan installeras på användarens enhet.  
- **[Test6.3]:** Verifiera att applikationen fungerar offline efter installation.  

---

## Testfall
- **[Test1.1] - [Test1.6]:** Testfall för att verifiera skapandet av en ny bana.  
- **[Test2.1] - [Test2.4]:** Testfall för att verifiera sparande och återställning av en bana.  
- **[Test3.1] - [Test3.3]:** Testfall för att verifiera export av en bana som PDF.  
- **[Test4.1] - [Test4.3]:** Testfall för att verifiera responsivt gränssnitt.  
- **[Test5.1] - [Test5.3]:** Testfall för att verifiera autentisering av användare.  
- **[Test6.1] - [Test6.3]:** Testfall för att verifiera installation av PWA.