<!-- >Testrapporten är helt enkelt ett enkelt dokument som anger resultatet av ett systemtest eller samlar återkoppling från ett mer allmänt test av en slutanvändare eller kund. Testrapporterna blir en viktig input till iterationsplaneringen och måluppfyllning.
>
>Testrapporten bör innehålla:
>
>* Datum
>* Tydlig referens till vilken version av systemet som testats. Viktigt!
>* Tydlig referens till vilket systemtest som körs
>* Tydlig beskrivning av testmiljö
>* Lista av testfall och “pass/fail” status samt ev. kommentar
>* Lista med förbättringspunkter, vad som behöver förbättras och varför.
>* Analys med en beskrivning av känslan av systemet, känns det stabilt, skakigt, vilka delar är bra, vad behöver förbättras.
>
>## Exempel Test Report

Test traceability matrix and success

| Test      | UC1 | UC2  | 
| --------- |:----:| :---:|
| TC1.1     | 1/OK | 0    |
| TC1.2     | 1/OK | 0    |
| COVERAGE & SUCCESS   | 2/OK    | 0    |



Automated unit test coverage and success.
> Tips: här kan ni med fördel använda screenshots så länge det blir tyddligt

| Test          | ConsoleView | GreetController  | Main | NameDAL |
| ------------- |:----:| :---:|:---:|:---:|
| NameDALTest   | 0 | 0| 0 | 100%/OK |
| COVERAGE & SUCCESS      | 0/NA | 0/NA | 0/NA |  100%/OK |

### Comment

All tests pass, next iteration we need to focus on UC2. 

We examined the code and most classes require mocks to be testable. -->

# Testrapport

## Datum
2025-04-24

## Systemversion
Version 1.0.0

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
| Testfall 1.1   | KR1.1      | Pass     | En tom karta visades korrekt i editorn.                                  |
| Testfall 1.2   | KR1.2      | Pass     | Skyltar kunde dras och släppas från biblioteket till kartan.             |
| Testfall 1.3   | KR1.3      | Pass     | Skyltar kunde flyttas till nya positioner på kartan.                     |
| Testfall 1.4   | KR1.4      | Fail     | Funktionaliteten ej implementerad.                    |
| Testfall 1.5   | KR1.5      | Fail     | Funktionaliteten ej implementerad.                           |
| Testfall 1.6   | KR1.6      | Fail     | Funktionaliteten ej implementerad.      