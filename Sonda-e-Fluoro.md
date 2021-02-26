# Scopo:
Capire come si comporta la sonda col Fluoro in possibile RGS beta+

## Simulazioni:
- Con la simulazione della sonda (`simDaVinci`) ho valutato la risposta della sonda a sorgente e "fondo vicino":
 - Segnale: volumetto di d=6mm, h=7mm, V=0.2mL
 - Fondo vicino: volumetto di d=20mm, h=10mm, V=3.14mL
- Per il "Fondo Lontano" ho usato una simulazione in due step: GAMOS+GEANT:
 - **GAMOS**
   - Prendo PET/CT di un paziente con piccola massa tumorale nell'utero
   - Modificata a mano per rimuovere anormale captazione di farmaco in utero e vescica (visto che poi sarà cateterizzato)
   - Aggiunta a mano una ROI sferica nella zona di interesse
   - Gamos genera il F e salva lo spettro di fotoni che attraversa questa sfera e li salva su file di testo
 - Questo file di testo è processato da un programma in python che:
   - Lo traduce in formato HEP per poter essere usato in GEANT
   - Lo concatena n volte per aumentare la statistica
 - **GEANT**
   - Uso questo file formato HEP uscito da GAMOS come sorgente di fotoni, piazzando la sonda al suo centro:
` ./exampleb1 -Source 10 -SourceExtFile "sourceFileModP2_123MBq.txt" -Z -30 -CaseDepth 50 -NPrim 4523120`
![Prova](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/6ea1592cafd094a752057e37e54ee74b/image.png)
   - Una opportuna normalizzazione mi permette di ottenere, dal classico root file in uscita a geant, la rate attesa da fondo lontano

- I risultati di questi studi sono riassunti in:
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/ea9fad3ebd7c004f8ec582b519dc19dd/image.png)

## Analisi dati
- Le efficienze ottenute mediante Monte Carlo sono date in input ad un file excel che le usa per valutare le rate attese nei 30 pazienti studiati al gemelli.

**Percorso locale:**
`/Users/chicco/Documents/NewLife/Sonda/Dati/StudiSuDicomRGS/StrumentiSoftwareAnalisiCaptazione/CalcoloTempiGinecoGemelli.xslx`

- Al momento attuale l'ipotesi di lavoro è di iniettare 3MBq/kg di FDG 60min prima delle misure
- Il file excel produce la lista di coppie (Rate Residuo - Rate Sano) tenendo conto in entrambi i casi della presenza del fondo lontano
- Questi valori sono dati in pasto al solito programma `FPFN.C` in batch grazie ad un programmino in python `CalcoloTempiAuto.py`, entrambi in `/Users/chicco/Documents/NewLife/Sonda/Dati/StudiSuDicomRGS/StrumentiSoftwareAnalisiCaptazione/``
- Questo programma dà in output la lista dei tempi minimi di sampling insieme alla soglia corrispondente, che poi reinserisco a mano nel file excel
- C'è un programmino in python `PlotGineco.ipynb` in `/Users/chicco/Documents/NewLife/Sonda/Dati/StudiSuDicomRGS/StudioGinecoGemelli` che legge direttamente l'excel e crea dei grafici riassuntivi (sono anche abbozzati nel file excel ma meno fichi):
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/00638e391dd8739f9b0c09fdf2008ddf/PlotsF18.jpg)

## Cose Capite
- La tecnica potrebbe funzionare per l'ottima sensibilità ai beta, se il tumore è ragionevolemente "esposto"
- Va sicuramente ripensato tutto l'algoritmo di cutoff pensato per il beta meno, visto che ora c'è sempre un fondo ineliminabile e aspecifico
- Utilizzare una sonda più sottile potrebbe avere un senso, perche impatta poco nell'efficienza ai beta (tanto li conteniamo già quasi tutti) e più su quella a fondo vicino e sopratutto lontano:
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/d435f0e7f8ee2c7b04f2520f72c77beb/image.png)


## Cose da capire
- Nuovo algoritmo di cutoff
- Per la simulazione del residuo è più corretto simulare un residuo più grande (al limite usare la stessa simulazione del fondo vicino) andando poi ad analizzare solo i primari originati dalla zona centrale? Un primo studio suggerisce cambiamenti del %..

## Misure al gemelli
- "Matrioska" attorno a "catafalco" per studiare la risposta della sonda ad un "fondo lontano"
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/6b1b31828d27cb6333167dedabefd933/image.png)
- Cose che ci aspettiamo di capire da queste misure:
 - Soglia in energia depositata da applicare al MC per avere i risultati sperimentali (quella che era 67keV per il Gallio)
 - Validazione della simulazione anche al variare dello spessore del liquido nella "Matrioska"
 - Validazione della simulazione variando la soglia:
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/9c58247bdbd44682984487d1375c2b48/image.png)


## Idee varie
- Giocare sulla soglia potrebbe aiutarci, secondo questo grafico:
![](https://trello-attachments.s3.amazonaws.com/5e553388c408d58a822784be/6026b87ca1283c65c0d1d7c0/8ea3f7cef69ca0024fc4e9556b5d4baa/image.png)
L'idea sarebbe che salendo in soglia si uccidono più fotoni di fondo che positroni di segnale. Certo si riducono le rate assolute, ma il rapporto potrebbe essere favorevole..
