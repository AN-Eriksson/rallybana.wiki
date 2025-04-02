
# Title
 
|              |                                          |
|--------------|------------------------------------------|
| Namn         | Andreas Eriksson                                 |
| Användarnamn | ae225ak                                  |
| Studieform   | Distans                     |
| Projektnamn  | Banbyggaren                            |
| Tekniker     | Nginx, Node, Express, MongoDB, HTML, Tailwind CSS |

## Bakgrund och problembeskrivning

Rallylydnad är en hundsport där föraren går med sin hund längs en förplanerad bana och utför moment vid ett flertal skyltar utplacerade längs banan.

Applikationen ska ge användaren ett grafiskt gränssnitt för att skapa nya eller redigera befintliga banor genom att skyltar på ett enkelt sätt placeras ut på en bankarta.

Användare ska kunna spara, redigera och exportera sina skapade banor som samlas i användarens banbibliotek.

## Användar/mål-grupper

Den tänkta användaren är en domare i rallylydnad som behöver ett smidigt verktyg för att skapa och hålla reda på banor i samband med tävlingar.

Applikationen kan också användas av uttövare av sporten på hobbynivå som behöver skapa banor i träningssyfte.

## Marknad

**Beskriv konkurrerande och liknande system**. Vad gör dessa unika, vilka svagheter respektive styrkor har de, vilken målgrupp vänder de sig till? Försök att tänka brett och generellt (det kanske inte finns något annat system som är exakt samma som det du tänker göra); t.ex. hur löser användarna det problem du tänkt lösa i dagsläget?

Det finns idag flera sätt som banor kan skapas på:

1. Manuellt skapande av banor i Excel där bilder på skyltarna placeras på en bankarta.
2. Mobil applikation för iOS.
3. 

## Baskrav/Egenskaper/Features/Unique Selling Points

1. Användare kan skapa en ny bana eller redigera en befintlig genom att placera ut skyltar på en bankarta i ett grafiskt gränssnitt.
2. Användare kan spara skapade banor i ett personligt bibliotek.
3. Användare kan exportera banor i PDF-format.
3. Användare kan exportera banor i tabellformat.
4. Applikationen innehåller ett standardbibliotek med de skyltar som används.

## Teknik

Nginx används som reverse proxy.  
Node.js med ramverket Express för den delen av applikationen som körs på serversidan.  
MongoDB används för att lagra banor och användarinformation.  
Applikationens gränssnitt byggs med HTML, JavaScript och CSS(Tailwind).  
