<!-- Product backlog (Kravspecifikationen) kan vara ett eller flera dokument beroende på projektets behov.
Syftet med detta är att tydligt visa vad systemet skall göra för att uppfylla baskraven i visionen. På detta sätt kan din product backlog ses som en detaljering av baskraven, kraven skall vara såpass detaljerade att de går att implementera och testa. Dokumenten arbetas med och uppdateras löpande under projektets gång. Kraven skall vara i prioritetsordning baserat på värde för produkten.

Att dokumentera och hantera krav är mycket svårt och det finns många metoder för detta. En teknik för kravdokumentation som blivit populär i framförallt interaktiva system är Use Cases och User Stories. Andra sätt är enkla listor med “Systemet skall”, tabeller och tillståndsmaskiner kan vara bra för regelbaserade system.

Det är viktigt att ni väljer de tekniker som krävs för ert projekt. 

Generella krav på krav är:
* Unikt id
* Tydligt förklarande namn
* Typ/klassificering: (enligt någon modell t.ex. Projektkrav, Kvalitetskrav, Funktionellt krav, FURPS+)
* Status (implementerat, testat, ogiltigt, …)
* Tydlig beskrivning av kravet som går att förstå
* Testbart, ni måste kunna testa kravet hur skall det gå till, referens till testfall
* Icke motsägelsefullt, två krav får inte säga emot varandra.
* Prioritet
* Beroenden till andra krav -->

# Product Backlog

## Kravlista

| ID   | Namn                          | Typ              | Status       | Prioritet | Beroenden | Testfall | Beskrivning                                                                 |
|------|-------------------------------|------------------|--------------|-----------|-----------|----------|-----------------------------------------------------------------------------|
| KR1  | Skapa ny bana                 | Funktionellt     | Ej påbörjat  | Hög       | -         | [Test1]  | Användaren ska kunna skapa en ny bana genom att placera ut skyltar på kartan. |
| KR2  | Spara bana                    | Funktionellt     | Ej påbörjat  | Hög       | KR1       | [Test2]  | Användaren ska kunna spara en skapad bana i sitt personliga bibliotek.       |
| KR3  | Exportera bana som PDF        | Funktionellt     | Ej påbörjat  | Medel     | KR2       | [Test3]  | Användaren ska kunna exportera en sparad bana som en PDF-fil.                |
| KR4  | Responsivt gränssnitt         | Kvalitetskrav    | Ej påbörjat  | Låg       | -         | [Test4]  | Applikationen ska fungera på både dator och mobil.                           |
| KR5  | Autentisering av användare    | Projektkrav      | Ej påbörjat  | Låg       | -         | [Test5]  | Användaren ska kunna logga in och ut från applikationen.                     |
| KR6  | Installation av PWA           | Projektkrav      | Ej påbörjat  | Låg       | -         | [Test6]  | Användare ska kunna installera applikationen.                                |

---

## Detaljerade kravspecifikationer

### KR1: Skapa ny bana
- **Typ:** Funktionellt krav  
- **Status:** Ej påbörjat  
- **Prioritet:** Hög  
- **Beroenden:** -  
- **Testfall:** [Test1]  
- **Beskrivning:** Användaren ska kunna skapa en ny bana genom att placera ut skyltar på en karta. Skyltarna ska kunna flyttas och tas bort.

#### Delkrav
1. **KR1.1:** Användaren ska kunna utgå från en tom karta.  
2. **KR1.2:** Användaren ska kunna dra och släppa skyltar på kartan från ett skyltbibliotek.  
3. **KR1.3:** Användaren ska kunna flytta redan placerade skyltar.
4. **KR1.4:** Användaren ska kunna rotera redan placerade skyltar.
5. **KR1.5:** Användaren ska kunna ta bort skyltar från kartan.
6. **KR1.6:** Användaren ska kunna ordningsnumrera redan placerade skyltar.
---

### KR2: Spara bana
- **Typ:** Funktionellt krav  
- **Status:** Ej påbörjat  
- **Prioritet:** Hög  
- **Beroenden:** KR1  
- **Testfall:** [Test2]  
- **Beskrivning:** Användaren ska kunna spara en skapad bana i sitt personliga bibliotek för senare användning.

#### Delkrav
1. **KR2.1:** Användaren ska kunna ge banan ett namn innan den sparas.  
2. **KR2.2:** Systemet ska validera att namnet är unikt för användaren.  
3. **KR2.3:** Systemet ska spara banans layout och tillhörande metadata i databasen. 

---

### KR3: Exportera bana som PDF
- **Typ:** Funktionellt krav  
- **Status:** Ej påbörjat  
- **Prioritet:** Medel  
- **Beroenden:** KR2  
- **Testfall:** [Test3]  
- **Beskrivning:** Användaren ska kunna exportera en sparad bana som en PDF-fil som innehåller både kartan och en tabell med detaljer.

#### Delkrav
1. **KR3.1:** Systemet ska generera en PDF med en visuell representation av banan.  
2. **KR3.2:** PDF-filen ska innehålla en tabell med alla skyltar och deras nummer.  
3. **KR3.3:** Användaren ska kunna ladda ner PDF-filen till sin enhet.  

---

### KR4: Responsivt gränssnitt
- **Typ:** Kvalitetskrav  
- **Status:** Ej påbörjat  
- **Prioritet:** Låg  
- **Beroenden:** -  
- **Testfall:** [Test4]  
- **Beskrivning:** Applikationen ska vara responsiv och fungera på olika enheter, inklusive datorer, surfplattor och mobiler.

#### Delkrav
1. **KR4.1:** Gränssnittet ska anpassa sig till olika skärmstorlekar.  
2. **KR4.2:** Alla funktioner ska vara tillgängliga på både mobil och dator.  
3. **KR4.3:** Systemet ska använda en mobilvänlig navigationsmeny.  

---

### KR5: Autentisering av användare
- **Typ:** Projektkrav  
- **Status:** Ej påbörjat  
- **Prioritet:** Låg  
- **Beroenden:** -  
- **Testfall:** [Test5]  
- **Beskrivning:** Användaren ska kunna logga in och ut från applikationen med hjälp av ett användarnamn och lösenord.

#### Delkrav
1. **KR5.1:** Användaren ska kunna registrera ett konto med användarnamn, e-post och lösenord.  
2. **KR5.2:** Systemet ska validera inloggningsuppgifter mot databasen.  
3. **KR5.3:** Användaren ska kunna logga ut från applikationen.

---

### KR6: Installation av PWA
- **Typ:** Projektkrav  
- **Status:** Ej påbörjat  
- **Prioritet:** Låg  
- **Beroenden:** -  
- **Testfall:** [Test6]  
- **Beskrivning:** Användare ska kunna installera applikationen.

#### Delkrav
1. **KR6.1:** Webbläsaren ska visa en installationsprompt för PWA.  
2. **KR6.2:** Applikationen ska kunna installeras på användarens enhet.  
3. **KR6.3:** Applikationen ska fungera offline efter installation.

---

## Testfall
- **[Test1]:** Verifiera att användaren kan skapa en ny bana och placera ut skyltar.  
- **[Test2]:** Verifiera att en bana kan sparas och laddas om korrekt.  
- **[Test3]:** Verifiera att en sparad bana kan exporteras som en PDF-fil.  
- **[Test4]:** Verifiera att gränssnittet fungerar korrekt på olika enheter.  
- **[Test5]:** Verifiera att användaren kan logga in och ut med korrekta uppgifter.  
- **[Test6]:** Verifiera att när applikationen startas erbjuder webbläsaren möjligheten att installera applikationen.