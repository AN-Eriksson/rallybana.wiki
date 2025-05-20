# Testrapport

## Datum
2025-05-20

## Testare
Testat av en tänkt användare av systemet.

## Systemversion
Version 4.0.0

## Referens till testplan
Testplan för krav i **Product-backlog.md**

## Testmiljö
- **Operativsystem:** Windows 11
- **Webbläsare:** Firefox 137.02
- **Testverktyg:** Manuell testning

## Testfall och resultat

| Testfall       | Referens   | Status   | Kommentar                                                                 |
|----------------|------------|----------|---------------------------------------------------------------------------|
| Testfall 1     | KR1        | Pass     | Användaren kunde skapa en ny bana och placera skyltar utan problem.       |
| Testfall 1.1   | KR1.1      | Pass     | En tom karta visades korrekt i editorn.                                   |
| Testfall 1.2   | KR1.2      | Pass     | Skyltar kunde dras och släppas från biblioteket till kartan.              |
| Testfall 1.3   | KR1.3      | Pass     | Skyltar kunde flyttas till nya positioner på kartan.                      |
| Testfall 1.4   | KR1.4      | Pass     | Skyltar kunde roteras.                                                    |
| Testfall 1.5   | KR1.5      | Pass     | Skyltar kunde tas bort.                                                   |
| Testfall 1.6   | KR1.6      | Pass     | Skyltar kunde numreras.                                                   |
| Testfall 2     | KR2        | Pass     | Användaren kunde spara och återställa en bana från databas.               |
| Testfall 2.1   | KR2.1      | Pass     | Användaren blir tillfrågad om namn. Angivet namn sparas.                  |
| Testfall 2.2   | KR2.2      | Pass     | Namn är unika. Användaren tillfrågas om den vill skriva över.             |
| Testfall 2.3   | KR2.3      | Pass     | Banans layout sparas i databasen och kan laddas därifrån.                 |
| Testfall 3     | KR3        | Pass     | En bana kan exporteras inklusive skylttabell.                             |
| Testfall 3.1   | KR3.1      | Pass     | Banans visuella presentation finns med på PDFen.                          |
| Testfall 3.2   | KR3.2      | Pass     | Tabellen finns med och ser korrekt ut.                                    |
| Testfall 4     | KR4        | -        | Ej testat.                                                                |
| Testfall 4.1   | KR4.1      | -        | Ej testat.                                                                |
| Testfall 4.2   | KR4.2      | -        | Ej testat.                                                                |
| Testfall 4.3   | KR4.3      | -        | Ej testat.                                                                |
| Testfall 5     | KR5        | Pass     | Användaren kan registrera sig, logga in och logga ut.                     |
| Testfall 5.1   | KR5.1      | Pass     | Användaren kan registrera ett konto.                                      |
| Testfall 5.2   | KR5.2      | Pass     | Systemet validerar inloggningsuppgifter.                                  |
| Testfall 5.3   | KR5.3      | Pass     | Användaren kan logga ut.                                                  |
| Testfall 6     | KR6        | -        | Ej implementerat.                                                         |
| Testfall 6.1   | KR6.1      | -        | Ej implementerat.                                                         |
| Testfall 6.2   | KR6.2      | -        | Ej implementerat.                                                         |
| Testfall 6.3   | KR6.3      | -        | Ej implementerat.                                                         |


## Upptäckta buggar

- Export av PDF när skyltar placerats ut utan att numreras fungerar inte längre. Exportfunktionen förutsätter att signs-table elementet finns i DOM.
- Vid numrering av skyltar kan en redan numrerad skylt klickas på igen vilket ökar ordningsnumret med ett. Detta ger glapp i ordningen.

