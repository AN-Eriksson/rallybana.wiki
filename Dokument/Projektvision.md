
# Banbyggaren
 
|              |                                          |
|--------------|------------------------------------------|
| Namn         | Andreas Eriksson                                 |
| Användarnamn | ae225ak                                  |
| Studieform   | Distans                     |
| Projektnamn  | Banbyggaren                            |
| Tekniker     | Nginx, Node.js, Express.js, MongoDB, HTML, Tailwind CSS, PWA |

## Bakgrund och problembeskrivning

Rallylydnad är en hundsport där föraren går med sin hund längs en förplanerad bana och utför moment vid ett flertal skyltar utplacerade längs banan.

Syftet med applikationen är att förenkla och effektivisera processen för att skapa och hantera banor inom rallylydnad. Målet är att leverera ett användarvänligt verktyg som sparar tid och minskar risken för fel vid banplanering.

Applikationen ska ge användaren ett grafiskt gränssnitt för att skapa nya eller redigera befintliga banor genom att skyltar på ett enkelt sätt placeras ut på en bankarta.

## Användar/mål-grupper

Den tänkta användaren är en domare i rallylydnad som behöver ett smidigt verktyg för att skapa och hålla reda på banor i samband med tävlingar.

Applikationen kan också användas av utövare av sporten på hobbynivå som behöver skapa banor i träningssyfte.

## Marknad

Det finns idag flera olika metoder som används för att skapa banor:

### Excel
- **Styrkor:** Flexibelt och tillgängligt för många användare.
- **Svagheter:** Kräver manuellt arbete och är inte optimerat för banplanering.

### Mobilapplikation för iOS
- **Styrkor:** Mobilitet och enkelhet.
- **Svagheter:** Begränsad till iOS-användare och kostar pengar.

## Baskrav/Egenskaper/Features/Unique Selling Points

-  Användare kan skapa en ny bana eller redigera en befintlig genom att placera ut skyltar på en bankarta i ett grafiskt gränssnitt. Skyltarna som finns tillgängliga i standardbiblioteket är de vanligt förekommande skyltarna vid tävlingar i Sverige.

-  Användare kan spara skapade banor i ett personligt bibliotek. 

- De sparade banorna kan exporteras i PDF-format för att kunna skriva ut och ta med till träning eller tävling. Utskriften ska innehålla både bankartan i grafiskt format och som en tabell.


## Teknik

- Nginx används som reverse proxy på servern.  
- Node.js med ramverket Express för den delen av applikationen som körs på serversidan.  
- MongoDB används för att lagra banor och användarinformation.  
- Applikationens gränssnitt byggs med HTML, JavaScript och CSS (Tailwind).
- Applikationen kan installeras (PWA).
