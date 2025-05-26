<!-- >En iterationsplan (sprint backlog) är en detaljerad plan för en iteration; i detta fall en vecka. Den upprättas med utgångspunkt från t.ex. risklistan, kravspecifikation, vision, testrapport och återkoppling från kund/slutanvändare. Denna plan uppdateras och skattas kontinuerligt under iterationen/sprinten. En grafisk status (burndown chart) kan göras om det tillför någon intressant information. Då iterationsplanen och framför allt tidsskattningar och ”burndown chart” skall hållas uppdaterade kontinuerligt så är det ganska smidigt att antingen dela iterationsplanen i två dokument (ett för text och ett kalkylark) eller bara ha det i ett kalkylark. Att klara av att rapportera sin tid är ett obligatoriskt moment i kursen. Rapporter i efterhand godkännes ej! Slarva inte med detta!!
>
>Din sprint backlog bör innehålla:
>
>* Analys av föregående iteration; en kort text kring vad som gick bra och vad som inte gick så bra.
>* Tidsrapport – skattad vs. verklig tid för varje mål, totalt arbetad tid i iterationen och projektet. _I denna kurs ska du rapportera **all** tid du lägger på projektet. Detta inkluderar teoriinläsning, dokumentation med mera._
>* Mål för iterationen i form av nedbrutna och tidsskattade krav från kravspecifikationen.
>* ”Burndown chart” – ej obligatoriskt
>
>### Enkelt exempel
**Sprint backlog v4**
**Analys av föregående iteration.**
Man kan nu göra inlägg i bloggen och texten i dessa kan formateras. Dock tog det lite längre tid än förväntat (framförallt valideringen) och därför har funktionaliteten för likes flyttats fram till denna vecka. Hade även lite problem med att få leveransen att fungera till driftsmiljön, men det visade sig vara ett lösenord till databasen som var fel, så jag ska nu implementera en miljövariabel på produktionsservern och på den lokala servern.-->

**Sprint backlog 3 (v17)**
- KR1(1.1 - 1.6): Skapa ny bana - fortsatt arbete med prototypgränssnitt.
- KR2(2.1 - 2.3): Spara bana - Bygg funktionalitet i komponenterna rally-sign och rally-map för att kunna lagra position och metoder för att komma åt den.

**Analys av föregående iteration.**
Arbete med att ta fram prototyp för användargränssnittet påbörjades och kommer att fortsätta under denna iteration.
Status just nu är att skyltar kan dras från biblioteket och placeras på kartan.

Funktionen för att kunna spara och återställa kartor från databas har undersökts och en plan för hur det ska implementeras finns.

#### Tidsrapport




| Uppgift                                            | Krav                  | Teststatus                        | Skattad tid | Verklig tid |
|----------------------------------------------------|-----------------------|-----------------------------------|-------------|-------------|
| Läs information och planering v4                   |                       |                                   | 2           | 2            |
| Läs kapitel 9 och 25 i kurslitteraturen, sammanfatta|                      |                                   | 6           | 6           |
| Jobba vidare med product backlog                   |                       |                                   | 2           | 1           |
| Implementera features för användargränssnitt enl. plan|                    |                                   | 10          | 10            |
| Implementera initial Express-backend               |                       |                                   | 4           | 4           |
| Sätt upp databas och data model för sparande av banor|                     |                                   | 8           | 6            |
| Skapa sprint backlog för nästa iteration           |                       |                                   | 3           | 3            |
| Grupparbete                                        |                       |                                   | 3           |  3           |
| Standupmöte med grupp och examinator               |                       |                                   | 2           |  1          |
|                                                    |                       |                                   |             |             |
|                                                    |                       | Summa                             | 40          | 36          |
|                                                    |                       | Tid sedan föregående iteration    | 121.5       | 109.5        |       
|                                                    |                       | Tid totalt i projektet            | 161.5       | 145.5            |