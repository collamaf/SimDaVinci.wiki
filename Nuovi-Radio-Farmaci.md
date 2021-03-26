# Sviluppo Nuovi Radio Farmaci

***Last update: 26-03-2021***

## Obiettivo

Aumentare il numero di casi applicativi per la nostra sonda intraoperatoria

## Strategia

Due strade sono state avviate:

1. **MIBG**:
   - Nuovo utilizzo di un radio farmaco esistente, opportunamente modificato:
     - Oggi legato a 131I per neuroblastoma
     - Idea di Dante Rotili (brevetto) per legarlo all'90Y
2. **NIMOTUZUMAB**:
   - Anticorpo monoclonale, che si lega al *carcinoma a cellule squamoso*
     - L'idea è quella di usare il DOTA per legarlo all'90Y

- In entrambi i casi si tratta di fatto di nuovi Radiofarmaci:
  - È quindi necessario uno studio completo della loro **biodistribuzione**:
    - *"quanto farmaco va nei vari organi dopo quanto tempo"*



### Approcci provati

- Negli scorsi anni abbiamo provato a effettuare questo studio di biodistribuzione "da noi", cioè con una collaborazione basata attorno al "gruppo Sonda" Gemelli-INFN-Sapienza allargato a Catania (INFN, Uni, CNR)
- Dopo alcuni test preparatori, a novembre 2019 abbiamo fatto le prime vere misure su topo, seguendo questo schema:
  1. Iniezione di (~20MBq) **Y-DOTA-NIMOTUZUMAB** in 4 topi (3 con tumore, 1 di controllo)
  2. Attesa di ~24h per la metabolizzazione del farmaco
  3. Sacrificio dell'animale ed estrazione degli organi di interesse:
     - Fegato
     - Cuore
     - Polmone
     - Reni
     - Milza
     - Sangue
  4. Misura dell'attività degli organi
     - Cerenkov (poi macchinario rotto)
     - Sonda
     - Scintillatore liquido (con Matrioska)
     - Gamma camera di Evaristo
- Difficoltà incontrate:
  - Iniezione:
    - Volume di iniezione comparabile al sangue totale del topo
    - Difficoltà nel beccare la vena caudale
  - Sacrificio ed estrazione organi
    - Sangue difficile da ottenere (~uL)
    - Abbiamo usato un "carotatore" per rendere quantificabile il volume degli organi: buona idea ma non del tutto risolutiva
    - In generale organi molto piccoli
  - Anestesia animali
    - Non può essere troppo prolungata (un topo è morto prima del tempo)
  - Misura radiazione:
    - Radiazione beta meno che non esce dal volume, e impedisce di utilizzare la rivelazione gamma e.g. da breem
    - I range di attività degli organi cadono a metà strada fra calibratori e camere a ionizzazione
    - La sonda copriva una dinamica ragionevole di conteggi, ma con angolo solido impossibile da stimare con precisione
    - Provato ad utilizzare scintillatore liquido presente a Catania, ma:
      - Oggetto non utilizzato da decenni
      - Nessuno sapeva davvero come utilizzarlo
      - Non prevede un funzionamento per 90Y: abbiamo provato a utilizzare P32 che è simile
      - Prevede lo scioglimento del campione nel liquido, noi invece abbiamo provato con quella matriosca...
  - Controllo di qualità del fermaco creato:
    - Per i motivi suddetti (range di attività) non avevamo nessuna garanzia che l'Y si fosse effettivamente legato al DOTA
- **Cose imparate**:
  1. I *nude mice* sono troppo piccoli
     - Meglio pensare di utilizzare ratti (se come pare non ci sono altre controindicazioni)
  2. Logistica molto complessa e impegnativa (proprio fisicamente):
     - Necessario personale sufficiente
  3. È un lavoro che "va fatto fare a chi lo sa fare"
     - Non quindi ad una "armata brancaleone"
  4. Serve un modo per rivelare questa radiazione
     - No soluzioni "accrocchiate"



## Una Nuova Speranza

- A Gennaio 2021 abbiamo saputo di aver vinto un **bando MISE** per la valorizzazione del brevetto di Dante: ***Valutazione Pre-Clinica Radiofarmaco Marcato Y90 per Chirurgia Radio Guidata***

  - Durata un anno e mezzo, a partire da **???**
  - Fondi:
    - Un anno di assegno di ricerca
    - ~20k di soldi

- In parallelo, siamo riusciti ad avere finalmente una chiacchierata esaustiva con il gruppo di *Tony Lahoutte* a **Bruxelles** (*Sophie Hernot*, *Peter Covens*):

  - Abbiamo spiegato di nuovo chi siamo e cosa cerchiamo
  - La vera **nuova speranza** è riposta in questa **iQUID** camera, che loro utilizzano per le alfa ma previa opportuna calibrazione dovrebbe funzionare anche per le particelle beta
  - Loro si sono detti interessati ad una *collaborazione scientifica* sull'argomento, mettendo a dispozione il loro knowhow e la loro attrezzatura
  - Se riusciremo a firmare questo accordo l'idea è quella di portare avanti il lavoro in due filoni:
    1. Valutare la biodistribuzione del farmaco presso di loro
       - Sfruttando la loro attrezzatura ed esperienza con studi simili su topi
       - Prima avremo collaborato alla calibrazione dell'apparato
       - In questo modo intanto staremmo *"portando a casa il risultato"*
    2. Nel frattempo eventualmente portare avanti lo sviluppo di un rivelatore "dedicato", ora che abbiamo i soldi per costruirlo
       - Sempre che reputiamo la cosa sia di interesse "in sè"...
       - Qui il più interessato dovrebbe essere il Gemelli, che punta a mettere su una "catena di validazione di radio farmaci in sede"

- **Ultimo aggiornamento**:

  - *9-2-21*:

    - *Sophie Hernot* ci conferma che i loro uffici stsanno lavorando a stilare il contratto

      > Dear Alessandro,
      >
      > The slides are OK. The tech transfer is busy with preparing a contract, I hope to receive it by the end of the week.
      >
      > For your information, one of our previous post-docs did some preliminary studies with 90Y-labeled nanobodies and could assess the uptake in different organs/tiissues with our gamma counter. The results were nevertheless a bit variable (for the reasons discussed in the meeting), but stiill usable. It will thus require a bit of optimization/standardization but thus feasible. Of course we will also include the alpha-camera.

  - *18-02-21*
  
    - Giordano li sollecita
    
  - *24-03-21*
  
    - Giordano sollecita di nuovo:
  
    > Dear Sophie, dear Peter,
    >
    > we in Rome are anxious to proceed with our common research plans; please accept my kind reminder as to try to obtain an agreement proof by your contract department.
    >
    > Sincerely,
    
  - *25-03-21*
  
    - Sophie risponde mandandoci il draft e chiedendo:
  
    > We just have a few more questions that need clarification:
    >
    > - Will the antibody already be DOTA-conjugated or do we need to do that here?
    > - I do not recall from our meeting, but did you have a specific cell line in mind for the tumor model, or should we purchase one? 
    > - Do you have any price offer for the 90Y? (now an indicative prize is included, but should be adapted to the prize of the company). 
  
    - Questi i files:
  
      [24032021_Project description and costs.docx](https://github.com/collamaf/SimDaVinci/files/6203824/24032021_Project.description.and.costs.docx)
      [Research collaboration agreement.docx](https://github.com/collamaf/SimDaVinci/files/6203826/Research.collaboration.agreement.docx)
  
  - *26-03-21*
  
    - Riunione Francesco Riccardo e Dante per ragionare sui documenti ricevuti e i prossimi passi:
      - Impressione che sia ottima chance ("imperdibile"), costo e tipo sembrano compatibili con POC mise
      - Alla riunione di settimana prox (kickoff POC MISE) chiederemo se il tipo di spesa è ammesso
      - Restano da capire gli aspetti del contratto, in particolare
        - Chi lo firma? Ci siamo orientati a Sapienza INFN e Gemelli
          - E' chiaro che ogni attore aggiunto significa mesi persi nella trafila burocratica
        - Chi ci aiuta a compilarlo? Forse l'unico ente con un ufficio degno di questo nome è INFN
          - Francesco li contatta per avere opinione sul testo da loro proposto
        - Per come è messo ora la proprietà intellettuale della metodica sviluppata è totalmente loro
          - Chiediamo a INFN se è troppo sbilanciato
          - In caso possiamo provare a trattare, ma ricordando che loro hanno il coltello dalla parte del manico
      - Fatto doodle per riunione con gruppo settimana prox in cui raccogliere la risposta per i belgi





