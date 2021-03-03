# WIDMApp

### Tesi di Francesca Nicolanti:

  - Geometria

    ![image](https://user-images.githubusercontent.com/19301216/109812398-4c926580-7c2c-11eb-8b94-c86ec21e0d0a.png)

    - 6 organi emittenti **131I** come nel caso di carcinoma tiroideo:
      1. Tiroide
      2. Fegato
      3. Vescica
      4. Rene dx
      5. Rene sn
      6. Milza
    - Un detector per organo (2 per la tioride)
      - Per il momento assunta efficienza 1: fattorizzeremo il problema

  - Simulazione Monte Carlo

    - Acceso un organo per volta

    - Simulati direttamente i fotoni da 360keV (i beta non escono)

    - Per ogni simulazione si contano le tracce che entrano in ciascun detector

    - Risultato: ***"matrice di probabilità"***

      - È la probabilità che un primario nato nell'organo *i* rilasci un segnale nell'organo *j*

![MatrixDEF](https://user-images.githubusercontent.com/19301216/109813206-5072b780-7c2d-11eb-9817-2345e446225a.jpg)

<img width="650" alt="image" src="https://user-images.githubusercontent.com/19301216/109813532-c70fb500-7c2d-11eb-9fad-70eaabb797c5.png">

  - Costruzione Data Set "realistico": 

      - *"i conteggi che avremmo con un rivelatore per organo dopo un trattamento con I131"*

          - Unendo la matrice di probabilità ad ipotesi di lavoro:

              - Accumulazione istantanea
- Andamento a singolo esponenziale 
              - Valori di Attività iniziale e tau di questo esponenziale da letteratura
- Si ottengono cosi le 7 *Time Counts Curves*:

![image](https://user-images.githubusercontent.com/19301216/109814113-63d25280-7c2e-11eb-9ea2-8de798514bbe.png)


  - Algoritmo:

      - Si definisce un Chi2 globale e si cerca la combinazione delle 6 coppie di parametri (A0 e tau per ciascun organo attivo) che lo minimizza

        <img width="706" alt="image" src="https://user-images.githubusercontent.com/19301216/109814500-e3602180-7c2e-11eb-9f00-84cb162ffd0f.png">

    - Minimizzazione non banale a causa delle forti correlazioni

      - Migliori risultati trovati con algoritmo di *Nelder Mead*

  - **Risultati**:

    - Un detector per organo basta ad ottenere le *Time Activity Curve* ("TAC") di ogni organo
    - La matrice di probabilità almeno in questo setup semplificato è sostanzialmente diagonale
      - Notevole eccezione è la milza, perche ....
    - Abbiamo trovato una relazione fra l'errore sulla conoscenza delle prior e l'errore sul risultato dei fit
      ![](https://user-images.githubusercontent.com/19301216/109812175-0b01ba80-7c2c-11eb-9441-957cee7f1f09.png)
      - **"Dimostrata accuratezza del 5% sull'attività totale cumulativa anche con un errore del 20% sui punti sperimentali delle TCC e una variazione del 50% rispetto alle prior del fit"**
    - Effetto dello Spostamenti dei rivelatori:
      - La "verità scientifica" è che 
        - *"se a media nulla non cambia niente"*
        - Ben più preoccupante sono casomai gli spostamenti relativi fra rivelatore e sorgente, che sono dovuti ai movimenti del paziente o proprio al cambiamento della posizione degli organi
      - Il problema è che sono a media nulla per definizione se li hai messi in origine nella posizione migliore
        - Che per definizione non sapremo mai
      - Allo stato attuale "il sensore che si muove è l'ultimo dei nostri problemi"
      - In ogni caso
        - Nella simulazione del toy-model abbiamo implementato la possibilità di simulare uno spostamento random dei rivelatori e vedere come varia cosi la matrice di probabilità
        - La vera nostra ancora di salvezza è l'abbondante **ridondanza** intrinseca alla metodica
          - Acquisendo in continuazione possiamo permetterci di buttare i dati di cui non ci fidiamo, magari per fluttuazioni segnalate da sensori di temperatura o di movimento

  - **Limiti principali**:

    - Mancanza fondo sistemico (*"comparto ematico"*)
      - Potrebbe fornire un "fondo aspecifico" ad ogni singolo rivelatore, rendendo più difficile la deconvoluione delle TACs
      - Rimandiamo il problema ad un fantoccio più elaborato
    - Mancanza fluttuazioni sulla matrice stessa
      - Utilizzata la stessa sia per produrre il dataset che per risolverlo col fit

    ----------------

### Test su NEMA (dec 2020):

- Provato ad effettuare test sperimentale su fantoccio NEMA:
  - Geometria:
    - Tre sorgenti con tau diversi
    ![image](https://user-images.githubusercontent.com/19301216/109819412-4f915400-7c34-11eb-892c-39cef76d4d59.png)
    
  - Simulazione Monte Carlo
    - Provato ad usare vera CT in Gamos, ma molto lenta e scomoda
    
    - Tentata strada di "approccio semplificato", sfruttando la stessa simulazione Geant usata per l'Olmio
    
      <img width="488" alt="image" src="https://user-images.githubusercontent.com/19301216/109819763-adbe3700-7c34-11eb-8cd0-c507c900bc98.png">
    
    - Risultato simulazione:
    
    ![image](https://user-images.githubusercontent.com/19301216/109819925-d0505000-7c34-11eb-92b8-4fe764690ba0.png)
    
  - Il nelder mead che avevamo usato per francesca dava risultati non fisici
  
  - Passo successivo è stato passare ad un NM con limiti sui boundary, beccando almeno l'ordine di grandezza
  
  - Conclusioni:
  
    - La matrice era stata troppo accrocchiata
    - Lo studio può essere molto utile, ma va fatto
      - In setup ben controllato e riproducibile
      - Con simualazione più accurata
  
  ---------------------
  
  

## Cose capite

- Un rivelatore per organo attivo basta per invertire il problema ed ottenere le TAC dalle TCC
- Rispetto allo standard:

  - Se gia siamo in grado di ricostruire picco e coda a tempi lunghi stiamo messi molto meglio




## Cose da capire

- **Monte Carlo**:
  - Effetto fondo sistemico da comparto ematico
  - Rifare lo studio toy-model con fantoccio ICRP 110, recentemente introdotto in Geant:
    - Provare NM con limiti o "simulated anneahling"
    - Introdurre il comparto ematico
- **Rivelatori**:
  - Capire le efficienze dei rivelatori sui singoli spettri dei diversi isotopi che useremo (I, Lu)
    - Mettere su un protocollo di misura per stimarla in maniera "facile"
- **Elettronica**:
  - Ipotesi di lavoro sulla waveboard di Ameli se c'è una persona sul topic (Lorenzo?)
  - Non perché sarà questa la tipologia finale di elettronica, ma perche ci permette di fare test multi sensore nell'imediato e ci dà hint necessari verso l'elettronica finale
- **Acquisti**:
  - Per ora non abbiamo piazzato alcun ordine
  - Abbiamo però intanto ricevuto i PTER per WIDMApp (ordine fatto con soldi avanzati di Ric)
  - Insieme ai SiPM che Silvio aveva già possiamo produrre la seconda generazione di rivelatori
    - Bisogna trovare il tempo per disegnare la board e mandarla in produzione

## Prossimi passi

- Francesco comincia a guardare l'esempio di Geant con il fantoccio ICRP 110
- Riccardo e Silvio pensano alle misure per le efficienze dei rivelatori
- Accordo di Ricerca Collaborativa con IFO e Umberto Primo
  - Probabilmente necessario per permettere a Riccardo di andare a fare le misure in sicurezza
  - Con INFN chiariremo la strategia migliore da seguire e la proporremo agli altri contraenti