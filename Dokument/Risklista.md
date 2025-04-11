<!-- >Risklistan har till syfte att säkerställa ett lyckat projekt genom att synliggöra och lyfta fram risker i projektet samt arbeta fram en plan för hur dessa skall hanteras. Risker är således en viktig input till iterationsplaneringen.
>
>Risklistan bör innehålla:
>
>* Topplista med risker i prioritetsordning
>* Riskspecifikationer
>   * Risknamn
>   * Beskrivning
>   * Sannolikhet (1-5), Konsekvens (1-5), Prioritet: Sannolikhet 
>   * Konsekvens
>   * Bevakningsstrategi, hur kan vi bevaka denna risk, vem är ansvarig?
>   * Konsekvensstrategi, Kan vi på något sätt minska konsekvensen av risken?
>   * Sannolikhetsstrategi, Kan vi på något sätt minska sannolikheten att risken inträffar?
>
>Risklistan skall kontinuerligt betas av och uppdateras. Gamla omhändertagna risker skall prioriteras ned, nya risker skall föras in. När man går in i Constructionfasen får inga allvarliga risker finnas ohanterade. -->

<!-- ### 999. Titel
- **Beskrivning:**
- **Sannolikhet:**
- **Konsekvens:**
- **Prioritet:**
- **Bevakningsstrategi:**
- **Konsekvensstrategi:**
- **Sannolikhetsstrategi:**

--- -->


# Risklista

## Topplista med risker i prioritetsordning

1. **Problem med PDF-exportfunktionalitet**
2. **Problem med sparande och öppnande av redan sparade bankartor**
3. **Problem med att få tag på skyltar i lämpligt format**

## Riskspecifikationer


### 1. Problem med PDF-exportfunktionalitet
- **Beskrivning:** Svårigheter att generera PDF-filer kan försena leveransen av en viktig funktion.
- **Sannolikhet:** 3
- **Konsekvens:**  3
- **Prioritet:**   2
- **Bevakningsstrategi:** Läsa in mig på vilka möjligheter som finns och testa PDF-generering tidigt i projektet.
- **Konsekvensstrategi:** Ha en fallback-lösning, t.ex. exportera som bild.
- **Sannolikhetsstrategi:** Använda etablerade bibliotek som t.ex. jsPDF.

---

### 2. Problem med sparande och öppnande av redan sparade bankartor
- **Beskrivning:** Svårigheter att spara bankartor med utplacerade skyltar till databas på ett sätt som gör det möjligt att öppna dem igen.
- **Sannolikhet:** 2
- **Konsekvens:**  5
- **Prioritet:**   1
- **Bevakningsstrategi:** Testa och spika databasstrategi och schema tidigt i projektet.
- **Konsekvensstrategi:** Databasfunktionen är vital, men en fallbacklösning skulle kunna vara att spara data i webbläsaren (localStorage)
- **Sannolikhetsstrategi:** Undersök vilka etablerade bibliotek som kan vara användbara.

---

### 3. Problem med att få tag på skyltar i lämpligt format
- **Beskrivning:** Svårigheter att få tag på skyltarna som ska användas i icke copyright-skyddat format.
- **Sannolikhet:** 3
- **Konsekvens:**  2
- **Prioritet:**   3
- **Bevakningsstrategi:** Undersök tidigt möjligheterna att få tag på dem via något API alternativt i bildformat.
- **Konsekvensstrategi:** Ha en fallback-lösning i form av placeholderbilder så att detta inte stoppar utvecklingen.
- **Sannolikhetsstrategi:** Kund undersöker om hon kan få tag på skyltarna via sitt föreningsmedlemskap.

---