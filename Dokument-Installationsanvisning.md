## Installationsanvisning

- Detta är instruktioner för att installera, starta och testa applikationen lokalt.  
Följ stegen nedan för att klona projektet från GitHub och bygga och starta containrarna för applikationen och den tillhörande MongoDB-databasen.

### Förutsättningar

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)

### Installation (utveckling)

1. Klona repot:
   ```
   git clone <repo-url>
   cd rallybana
   ```

2. Kopiera `.env.example` till `.env` och fyll i de miljövariabler som krävs (se `.env.example` för detaljer).

3. Starta applikationen och MongoDB med Docker Compose:
   ```
   docker compose -f compose.dev.yaml up --build -d
   ```

4. Applikationen kommer att vara tillgänglig på [http://localhost:APP_PORT](http://localhost:APP_PORT), där APP_PORT är den port som sätts i .env-filen.

### Köra tester

För att köra de automatiska Jest-testerna inuti Docker-containern:
```
docker compose -f compose.dev.yaml run --rm rallybana npm test
```