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
- **Konsekvensstrategi:** Databasfunktionen är vital, men en fallbacklösning skulle kunna vara att spara data i webbläsaren (localStorage).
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