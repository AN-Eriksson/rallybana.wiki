###

- Detta är instruktioner för att installera, starta och testa applikationen lokalt genom att applikationens Docker-container, inkl. den tillhörande MongoDB-containern, startas.

### Förutsättningar

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)

### Installation

1. Klona repot:
   ```
   git clone <repo-url>
   cd banbyggaren
   ```

2. Kopiera `.env.example` till `.env` och fyll i de miljövariabler som krävs (se `.env.example` för detaljer).

3. Starta applikationen och MongoDB med Docker Compose:
   ```
   docker compose -f compose.dev.yaml up --build -d
   ```

4. Applikationen kommer att vara tillgänglig på [http://localhost:5001](http://localhost:5001).

### Köra tester

För att köra de automatiska Jest-testerna inuti Docker-containern:
```
docker compose -f compose.dev.yaml run --rm banbyggaren npm test
```