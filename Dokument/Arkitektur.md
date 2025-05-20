## Applikationens arkitektur och systemdesign
Denna applikation är uppbyggd enligt en klassisk klient–server-arkitektur med tydlig separation mellan frontend och backend.

### Frontend
Klientsidan är byggd med HTML, CSS (med Tailwind), och JavaScript. Användargränssnittet är komponentbaserat och använder web components, till exempel <rally-map> och <signs-table>, för att kapsla in funktionalitet och utseende. All interaktion sker i webbläsaren, där användaren kan skapa, redigera och exportera rallybanor. Kommunikation med backend sker via HTTP-anrop (REST API).

### Backend
Serversidan är byggd med Node.js och Express. Backend ansvarar för autentisering, hantering av användare och lagring av banor. Databasen är kopplad via Mongoose och MongoDB, där all data om användare och banor sparas. Backend exponerar ett REST API som frontend använder för att hämta och spara data.

### Säkerhet
Applikationen använder Helmet för att säkra HTTP-headers och har en Content Security Policy (CSP) för att skydda mot vanliga webbsårbarheter. Autentisering sker via en Json Web Token med kort livslängd och en refresh token med längre livslängd som används för att förnya refresh token. Detta sker automatiskt och transparent för användaren. 

### Övrigt
Projektet är containeriserat med Docker för enkel utveckling och driftsättning. Loggning hanteras med Morgan, och miljövariabler används för konfiguration, både vid lokal utveckling i form av en .env-fil och vid driftsättning genom att CI/CD-variabler sätts i pipeline.

## Sammanfattning
Arkitekturen är modulär och skalbar, vilket gör det enkelt att vidareutveckla och underhålla applikationen. Separationen mellan klient och server möjliggör tydlig ansvarsfördelning och flexibilitet vid framtida förändringar.