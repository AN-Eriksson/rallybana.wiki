

# Testrapport

## Datum
2025-05-01

## Systemversion
Version 2.0.0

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
| Testfall 1.4   | KR1.4      | Pass     | Skyltar kunde roteras                    |
| Testfall 1.5   | KR1.5      | Fail     | Funktionaliteten ej implementerad.                           |
| Testfall 1.6   | KR1.6      | Fail     | Funktionaliteten ej implementerad.      |
| Testfall 2     | KR2        | Fail     | Delvis implementerad                    |
| Testfall 2.1   | KR2.1      | Fail     | Användaren blir inte tillfrågad om namn. Banan sparas med hårdkodat namn.       |
| Testfall 2.2   | KR2.2      | Pass     | Det går inte att spara flera banor med samma namn.       |
| Testfall 2.3   | KR2.3      | Pass     | Banans layout sparas i databasen och kan återställas därifrån genom User-sidan.     |

