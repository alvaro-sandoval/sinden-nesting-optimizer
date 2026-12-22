# SINDEN Nesting Optimizer — Manuale utente

> Guida completa al nesting di pezzi DXF a forma libera su lamiere per taglio laser e plasma

SINDEN Nesting Optimizer è un'applicazione desktop per il nesting di pezzi DXF a forma libera su lamiere metalliche per taglio CNC laser o plasma. Funziona al 100% offline, senza accesso né telemetria, e genera file DXF pronti per la macchina, report PDF per l'officina, elenchi pezzi con miniature, immagini PNG/SVG ed etichette con codice QR.

## Indice

1. [Primi passi e struttura dell'area di lavoro](#getting-started)
2. [Importazione e gestione dei pezzi DXF](#dxf-parts)
3. [Lamiere, unità di misura e pollici frazionari](#sheets-units)
4. [Pannello Opzioni di nesting (colonna sinistra)](#nesting-options)
5. [Finestra Impostazioni — Schede Generale e Prestazioni](#settings-general)
6. [Finestra Impostazioni — Scheda Ottimizzazione (regole e lamiera)](#settings-optimization)
7. [Microgiunzioni e taglio comune automatico](#microjoints-common-line)
8. [Schema interattivo, blocchi lamiera e riepilogo risultati](#diagram-summary)
9. [Esportazione di DXF, report PDF, immagini ed etichette QR](#export-labels)
10. [Progetti, barra superiore, diagnostica, Informazioni, aggiornamenti e sostegno](#projects-settings)
11. [Scorciatoie da tastiera e risoluzione dei problemi](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Primi passi e struttura dell'area di lavoro

Scopri l'area di lavoro a tre colonne, i controlli della barra superiore e il flusso completo dal DXF al taglio CNC.

### Area di lavoro a tre colonne

La finestra principale è organizzata in tre colonne ridimensionabili. Puoi comprimere uno o entrambi i pannelli laterali in qualsiasi momento per dare il massimo spazio allo schema delle lamiere.

Trascina i divisori verticali per regolare la larghezza delle colonne, oppure fai doppio clic su un divisore per ripristinare la larghezza predefinita.

- Colonna sinistra (Dati di ingresso): pannelli richiudibili per i pezzi DXF, le lamiere disponibili e le opzioni di nesting.
- Colonna centrale (Schema): anteprima in scala reale con profili esterni, fori, pezzi annidati nei fori, sfridi riutilizzabili, margini, quote, barre di stato, ispettore dal vivo, legenda colori e barra degli strumenti.
- Colonna destra (Riepilogo): barra grafica di utilizzo, schede Totale e Impostazioni, più l'elenco dei Pezzi non posizionati con collegamenti diretti alla tabella dei pezzi.

### Indicatore di modifiche non salvate e flusso rapido

Accanto al nome del progetto in alto a sinistra compare un piccolo puntino indicatore ogni volta che ci sono modifiche non salvate, e scompare non appena salvi. Un tipico lavoro di officina si completa in quattro passaggi:

- Carica i file DXF o una cartella completa di DXF (oppure premi «Carica caso di esempio» per esplorare il programma con pezzi dimostrativi).
- Verifica quantità, misure delle lamiere, distanza tra i pezzi, margine dal bordo e regole di rotazione.
- Premi Calcola. Mentre il motore cerca la soluzione migliore, le disposizioni intermedie compaiono dal vivo sullo schermo; se una disposizione soddisfa già le tue esigenze, premi «Usa questo» per fermare in anticipo il calcolo e mantenerla.
- Esporta i file DXF pronti per la macchina CNC insieme a report PDF per l'officina, elenchi pezzi con miniature, immagini PNG/SVG o etichette QR.

> **Consiglio:** Ogni progetto corrisponde a un singolo spessore di materiale. Usa l'etichetta opzionale della lamiera (es. HR 3.0 mm) per identificare materiale e spessore sullo schermo e nei report PDF.

---

<a id="dxf-parts"></a>
## 2. Importazione e gestione dei pezzi DXF

Carica file DXF, cartelle o quantità da fogli di calcolo, interpreta gli avvisi del lettore e utilizza i menu di tabella e di riga.

### Aggiunta di file DXF, cartelle e piezas.json

Premi «Aggiungi DXF» per selezionare uno o più file DXF, oppure l'icona cartella accanto per importare un'intera cartella in una sola volta. Durante la lettura di molti file, i pulsanti mostrano un indicatore di attività e una barra di annullamento per interrompere in modo pulito. Il lettore supporta LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (blocchi) e HATCH.

Se la tabella contiene già dei pezzi, la finestra «Unire o sostituire» chiede se aggiungere i nuovi pezzi (rinumerando automaticamente gli ID per evitare conflitti) oppure sostituire l'elenco corrente. La sostituzione può sempre essere annullata con Ctrl+Z.

- Casella Miniature: mostra una silhouette reale in miniatura accanto al nome di ogni pezzo per riconoscerli a colpo d'occhio.
- Filtro di ricerca: filtra le righe per nome mentre digiti, mostrando quanti pezzi corrispondono e offrendo un pulsante rapido per pulire il filtro.
- Avvisi del lettore (icona ambra): pezzi validi in cui il DXF conteneva segni isolati, linee interne aperte o più figure separate trattate come un unico pezzo rigido. Passa il cursore sull'icona per leggere il messaggio esatto.
- Contrassegni speciali di geometria: i file DXF con più figure separate che si spostano insieme mostrano il contrassegno «Figure separate»; i file DXF che arrivano già disegnati con linee interne di taglio condiviso mostrano il contrassegno «Taglio comune».
- Pezzi non validi (icona rossa): disegni il cui profilo esterno non si chiude o si autointerseca; restano visibili con il motivo esatto e vengono esclusi dal calcolo.
- Colori di stato del posizionamento (verde / ambra / rosso) e n/totale: dopo il calcolo, ogni riga attiva mostra un indicatore di stato — verde quando tutte le copie richieste sono state posizionate, ambra quando ne sono entrate solo alcune (n/totale) e rosso quando non ne è entrata nessuna. Questi colori si azzerano automaticamente appena modifichi un dato di ingresso per non confondere mai risultati vecchi con nuovi dati. I pezzi disattivati appaiono attenuati e vengono saltati durante il calcolo.

### Menu tabella (⋮) e controlli per riga

Ogni pezzo occupa una singola riga compatta con controlli diretti e un menu dedicato:

- Menu tabella (⋮): Importa da Excel / CSV / incolla, Attiva tutte le righe, Disattiva tutte le righe, Elimina righe disattivate e Svuota tabella (richiede conferma).
- Controlli per riga: casella di attivazione, quantità modificabile, etichetta opzionale (visibile se «Etichette pezzi» è attivo), priorità 1–99 (visibile se «Priorità per pezzo» è attivo), rotazione individuale, specchiatura individuale, microgiunzione individuale e taglio comune individuale.
- Menu riga (⋮): Duplica riga (crea una copia pulita sotto), Sposta riga su / Sposta riga giù ed Elimina riga.

### Quantità automatica dal nome del file

Quando aggiungi file DXF, se il nome del file termina con il codice quantità seguito da un numero (ad esempio Flangia_C4.dxf, Piastra_C.20.dxf o Staffa C 2.dxf), l'app carica quella quantità esatta invece di 1.

I numeri al centro del nome — come date, dimensioni (32x120) o spessori — vengono ignorati. Puoi personalizzare il codice (da 1 a 3 lettere, predefinito C) in Impostazioni → Generale → Quantità nel nome del file.

### Finestra Importa da Excel / CSV (file o righe incollate)

Usa la finestra Importa per aggiornare pezzi DXF già caricati oppure creare righe di lamiere a partire da dati tabellari:

- Destinazione: Pezzi (abbina i pezzi DXF già caricati per nome del file, ignorando maiuscole/minuscole, percorsi e l'estensione .dxf) oppure Lamiere (crea nuove righe di lamiere).
- Unità dei dati (Lamiere): Millimetri (mm), Centimetri (cm) o Pollici (in, con supporto per le frazioni).
- Origine: carica un file Excel (.xlsx) o CSV — con selettore del foglio se la cartella Excel contiene più schede — oppure incolla righe direttamente da un foglio di calcolo.
- Intestazioni e mappatura colonne: le intestazioni vengono riconosciute automaticamente in tutte le 6 lingue (EN, ES, PT, FR, DE, IT); puoi riassegnare o ignorare manualmente qualsiasi colonna.
- Anteprima e convalida: mostra gli errori riga per riga, le righe senza corrispondenza e i pezzi senza riga prima di applicare. In modalità Pezzi, le celle vuote lasciano invariati i valori esistenti.

---

<a id="sheets-units"></a>
## 3. Lamiere, unità di misura e pollici frazionari

Configura le lamiere disponibili, passa tra mm, cm e pollici, e digita o importa misure in pollici frazionari.

### Controlli e menu della tabella lamiere

Ogni riga della tabella Lamiere rappresenta un formato disponibile (lunghezza × larghezza), la quantità di lamiere in magazzino e un'etichetta libera opzionale (es. HR 3.0 mm) visualizzata nello schema e nei report PDF.

- Aggiungi lamiera: aggiunge una riga con le dimensioni predefinite impostate in Impostazioni → Ottimizzazione → Lamiera iniziale.
- Controlli per riga: casella di attivazione, lunghezza e larghezza modificabili, quantità ed etichetta opzionale.
- Menu riga (⋮): Duplica riga, Scambia lunghezza e larghezza, Inserisci riga sotto, Sposta riga su / Sposta riga giù ed Elimina riga.
- Menu tabella (⋮): Importa da Excel / CSV / incolla, Attiva tutte le righe, Disattiva tutte le righe, Elimina righe disattivate e Svuota tabella.

### Unità, ordine delle dimensioni, decimali e memorizzazione

In Impostazioni → Generale → Unità e formato scegli tra Millimetri (mm), Centimetri (cm) e Pollici (in). Internamente tutte le coordinate e i calcoli del motore restano in millimetri esatti, così il cambio di unità non introduce mai errori di arrotondamento.

L'ultima unità scelta viene ricordata alla riapertura dell'applicazione (alla prima installazione si avvia in mm). Puoi anche scegliere l'Ordine delle dimensioni (Lunghezza × Larghezza o Larghezza × Lunghezza) e i Decimali visibili (0, 1, 2 o 3). I campi modificabili conservano sempre tutta la precisione digitata.

### Digitazione e importazione di frazioni in pollici

Quando è selezionato Pollici (in), i campi di lunghezza (lamiere, margini, distanza, rifilatura, ritagli) e l'importazione di lamiere accettano sia valori decimali sia frazioni standard in pollici:

- Frazioni miste con spazio o trattino: 24 1/2, 24-1/2, 96 3/16.
- Frazioni semplici: 3/8, 5/16, 1/4.
- Simbolo o suffisso di pollice opzionale: 5/16" o 24 1/2 in.
- I totali di area nel pannello Riepilogo, nel report PDF delle lamiere e nell'Elenco pezzi PDF sono mostrati in in² insieme al loro equivalente in ft² (piedi quadrati).

---

<a id="nesting-options"></a>
## 4. Pannello Opzioni di nesting (colonna sinistra)

Guida dettagliata a ogni distanza, casella, modalità di rotazione e tempo di calcolo del pannello Opzioni di nesting.

### Distanze e riempimento fori

Questi controlli definiscono quanto possono avvicinarsi i pezzi tra loro e ai bordi della lamiera. Gli ultimi valori inseriti vengono ricordati automaticamente per i nuovi progetti:

- Distanza tra i pezzi: spazio minimo tra due pezzi adiacenti (predefinito 3 mm).
- Margine dal bordo: fascia di sicurezza mantenuta lungo tutto il perimetro della lamiera (predefinito 5 mm). Se hai impostato anche la rifilatura in Impostazioni → Ottimizzazione, il margine dal bordo si somma alla rifilatura.
- Riempi i fori: se selezionata, il motore annida i pezzi più piccoli dentro i grandi fori interni di altri pezzi. Compaiono due campi aggiuntivi: Margine dal foro (distanza dalla parete del foro) e Area minima del foro (i fori più piccoli vengono ignorati).

### Caselle globali di progetto

Attiva o disattiva queste funzioni sull'intero progetto:

- Consenti specchiatura su tutti i pezzi: permette di capovolgere orizzontalmente i pezzi quando la geometria e la finitura superficiale lo consentono. È comunque possibile escludere singoli pezzi nella tabella.
- Etichette pezzi: mostra o nasconde la colonna modificabile Etichetta nelle tabelle pezzi e lamiere.
- Priorità per pezzo: mostra la colonna Priorità (1 = massima, fino a 99) così il motore posiziona per primi i pezzi urgenti quando le lamiere sono limitate.
- Microgiunzioni: attiva o disattiva le microgiunzioni per tutti i pezzi compatibili. Se imposti eccezioni individuali nella tabella, la casella mostra uno stato parziale (tratteggiato).
- Taglio comune: attiva o disattiva globalmente i blocchi automatici rettangolari a taglio comune (con eccezioni per singolo pezzo).
- Adatta in una sola lamiera: limita il calcolo a un'unica lamiera, inserendo il massimo numero di pezzi possibile secondo la priorità. Gli eventuali pezzi esclusi compaiono in Pezzi non posizionati con il motivo «Non entra in una singola lamiera».

### Quattro modalità di rotazione, Rimuovi rotazioni individuali e limite di tempo

Scegli come possono ruotare i pezzi durante il nesting e per quanto tempo deve cercare il motore:

- Nessuna rotazione (0°): mantiene i pezzi rigorosamente nell'orientamento del file DXF.
- 0° / 180° (venatura): ideale per acciaio spazzolato, venature o materiali con direzione estetica definita.
- Ogni 90° (consigliata): il miglior equilibrio tra velocità e utilizzo della lamiera nella maggior parte dei lavori.
- Rotazione libera: consente al motore di provare angoli arbitrari, molto utile per pezzi inclinati, triangolari o curvi. Il motore valuta comunque anche la ricerca a 90° e mantiene automaticamente il risultato migliore.
- Pulsante «Rimuovi rotazioni individuali»: rimuove le rotazioni individuali affinché tutti i pezzi seguano la modalità generale del progetto.
- Tempo di calcolo (s): durata massima della ricerca (60 s è un valore consigliato per lavori medi e grandi). Non devi aspettare la fine: premi «Usa la migliore» (o «Usa questo» se le disposizioni sono nascoste) non appena una disposizione ti soddisfa.

---

<a id="settings-general"></a>
## 5. Finestra Impostazioni — Schede Generale e Prestazioni

Ogni opzione di Impostazioni → Generale (unità, lingua, tema, quantità nel nome file, microgiunzioni, kerf) e Prestazioni (core CPU).

### Scheda Generale: preferenze di questo computer

Le preferenze della scheda Generale sono salvate su questo computer e non modificano i progetti già aperti, se non per la visualizzazione sullo schermo:

- Unità e formato: scegli Millimetri (mm), Centimetri (cm) o Pollici (in); Ordine delle dimensioni (Lunghezza × Larghezza o Larghezza × Lunghezza); e Decimali visibili (da 0 a 3).
- Lingua: menu a discesa compatto con tutte le 6 lingue (EN, ES, PT, FR, DE, IT). La modifica ha effetto immediato.
- Aspetto: Chiaro, Scuro o Segui Windows (quando segue Windows indica quale tema è attivo in quel momento).
- Quantità nel nome del file: imposta un codice da 1 a 3 lettere (predefinito C). I separatori prima del codice possono essere trattino basso (_), spazio, trattino o punto, senza distinzione tra maiuscole e minuscole. Gli esempi dal vivo sotto il campo confermano come verranno letti i file.
- Microgiunzioni: imposta la lunghezza del ponticello non tagliato da 0,05 a 10 mm (predefinito 0,5 mm) e il numero per pezzo: 2 (alle estremità) o 4 (una per lato). Le modifiche aggiornano subito i segni senza ricalcolare.
- Taglio comune: imposta la larghezza di taglio laser (kerf) da 0,01 a 5 mm (predefinito 0,2 mm). È la distanza esatta mantenuta tra rettangoli adiacenti in un blocco a taglio comune.

### Scheda Prestazioni e pulsanti Ripristina / Chiudi

Apri la scheda Prestazioni per controllare quante risorse del processore può utilizzare il motore:

- Processore e core: mostra i core logici disponibili sul PC e il valore consigliato, con un cursore per scegliere quanti core può usare il motore. Se selezioni tutti i core fisici, un avviso suggerisce di ridurne uno per mantenere Windows fluido durante il calcolo. Per lavori piccoli sono di solito sufficienti 1 o 2 core.
- Mostra le disposizioni durante il calcolo (attivo per impostazione predefinita): al posto dello schema si vede ogni disposizione che il motore completa, indicata come «Tentativo del motore» o «Nuova disposizione migliore», con il miglior risultato finora. Il calcolo non cambia. Tra un tentativo e l'altro possono passare diversi secondi, e con un solo core si vedono solo i miglioramenti. Con «Per riga», in alto in quella vista, si sceglie quante lamiere mostrare in larghezza (da 1 a 10); le altre stanno sotto, con barra di scorrimento. La scelta viene ricordata separatamente per lamiere orizzontali e verticali.
- Mostra Octavio, la mascotte, durante il calcolo (attivo per impostazione predefinita): un polpo animato appare in basso a destra e reagisce a ciò che segnala il motore: una disposizione migliore, tutti i pezzi collocati o qualcuno rimasto fuori. È solo per divertimento e non modifica il calcolo. Si può nascondere anche con la × che appare passandoci sopra il mouse.
- Pulsante Ripristina (in basso a sinistra): riporta tutte le Impostazioni ai valori di fabbrica (mm, Lunghezza × Larghezza, 2 decimali, 60 s, lamiera iniziale 2400 × 1200 mm, ecc.).
- Pulsante Chiudi (o Esc): chiude la finestra; tutte le modifiche vengono salvate automaticamente man mano che le apporti.

---

<a id="settings-optimization"></a>
## 6. Finestra Impostazioni — Scheda Ottimizzazione (regole e lamiera)

Spiegazione dettagliata di Raggruppa lamiere uguali (Auto / Sì / No), Posizionamento pezzi, Ritaglio minimo, Rifilatura per lato e Lamiera iniziale.

### Raggruppa lamiere con la stessa disposizione (Auto / Sì / No)

Quando un ordine grande produce più lamiere con esattamente le stesse posizioni, rotazioni e specchiature dei pezzi (entro 0,01 mm), questa opzione controlla come vengono presentate le lamiere ripetute:

- Auto (predefinito) e Sì: raggruppano le lamiere identiche in una singola disposizione contrassegnata da un moltiplicatore come «×3» nel selettore dello schema e nel report PDF, evitando pagine ripetitive.
- No: mostra ogni lamiera fisica separatamente (Lamiera 1, Lamiera 2, Lamiera 3…) anche se la disposizione è identica — utile quando vuoi ispezionare o annotare ciascuna lamiera fisica una per una.
- Cosa non cambia mai: i totali del Riepilogo, il conteggio delle lamiere usate, le etichette QR e i file DXF fisici esportati contano sempre tutte le lamiere reali. Bloccando con il lucchetto una disposizione raggruppata (×3) si bloccano tutte e 3 le copie di quel gruppo.

### Posizionamento pezzi (Lato corto / Lato lungo)

Controlla come vengono compattati i pezzi sulla lamiera con più materiale residuo, senza aumentare il numero totale di lamiere usate. Passando il cursore su ciascun pulsante viene mostrata un'anteprima grafica interattiva:

- Compatta sul lato corto (predefinito): spinge i pezzi contro un lato corto lasciando il materiale residuo come un unico grande blocco rettangolare all'estremità opposta.
- Compatta sul lato lungo: spinge i pezzi contro un lato lungo della lamiera lasciando il materiale residuo come una striscia continua lungo il lato lungo opposto.

### Dimensione minima ritaglio, Rifilatura e Lamiera iniziale

Queste impostazioni vengono salvate all'interno di ogni file di progetto così che riaprendolo su un altro PC si ottenga esattamente lo stesso risultato:

- Dimensione minima ritaglio: qualsiasi striscia o blocco residuo più piccolo di questa misura viene conteggiato come Scarto anziché Sfrido riutilizzabile (0 = nessun minimo, massimo 5000 mm).
- Rifilatura bordi per lato (Superiore, Inferiore, Sinistro, Destro): fascia rifilata e scartata lungo ciascun bordo della lamiera (fino a 500 mm per lato) in caso di bordi danneggiati o irregolari. Il margine dal bordo si somma a questa rifilatura.
- Lamiera iniziale (per nuovi progetti): Lunghezza iniziale e Larghezza iniziale usate quando crei un nuovo progetto o premi Aggiungi lamiera (salvata su questo computer; non modifica il progetto aperto).

---

<a id="microjoints-common-line"></a>
## 7. Microgiunzioni e taglio comune automatico

Come funzionano le microgiunzioni e il taglio comune, quali pezzi sono idonei e cosa verificare prima di tagliare in macchina.

### Microgiunzioni (ponticelli)

Le microgiunzioni lasciano minuscole interruzioni non tagliate lungo il profilo affinché i pezzi piccoli o stretti restino ancorati allo scheletro della lamiera invece di ribaltarsi o cadere tra le lame del banco laser.

Attiva le Microgiunzioni in Opzioni di nesting e gestisci le eccezioni sui singoli pezzi nella tabella. Poiché sono un post-processo sui profili, attivarle, disattivarle o cambiare lunghezza (0,05–10 mm) o quantità (2 o 4) aggiorna immediatamente l'anteprima e il DXF senza ricalcolare il nesting.

Regole di posizionamento: i ponticelli sono bilanciati rispetto al centro del pezzo su tratti rettilinei, evitando spigoli e linguette sottili. Quando un pezzo piccolo è annidato in un foro, anche il perimetro del foro riceve microgiunzioni. Non si applicano a pezzi non validi, figure separate, pezzi con linee interne o blocchi a taglio comune.

### Taglio comune automatico

Quando «Taglio comune» è attivo in Opzioni di nesting, i pezzi rettangolari identici vengono raggruppati in file o griglie compatte prima del nesting (fino al 25% dell'area della lamiera per blocco), riducendo il numero di sfondamenti e la lunghezza di taglio.

Idoneità: pezzi rettangolari validi con lati orizzontali e verticali, inclusi piccoli raccordi o smussi sugli angoli fino a 5 mm (o 20% del lato corto). I pezzi con curve lunghe, figure separate o linee interne restano pezzi normali separati.

Altre forme: i pezzi il cui lato affacciato è dritto per almeno il 70 % vengono anch'essi uniti lato a lato (dove non si toccano resta un piccolo vuoto tagliato a parte), e quelli con un lato dritto sul bordo esterno formano coppie con la loro copia ruotata di 180° (la rotazione di 180° deve essere consentita). Con le microgiunzioni ogni blocco è una sola fila e ogni pezzo porta le sue giunzioni sul proprio bordo libero; le misure non cambiano mai. In Impostazioni si può limitare quanti pezzi contiene un blocco.

Geometria: tra pezzi adiacenti del blocco viene mantenuta esattamente la larghezza di taglio (kerf) configurata in Impostazioni → Generale (0,01–5 mm, predefinito 0,2 mm), con una sola linea di taglio condivisa al centro così ogni pezzo conserva le proprie dimensioni finali esatte.

> **Consiglio:** Prima di lanciare un intero lotto di produzione con taglio comune, taglia una lamiera di prova e verifica con il calibro che il kerf reale della tua macchina coincida con il valore in Impostazioni.

---

<a id="diagram-summary"></a>
## 8. Schema interattivo, blocchi lamiera e riepilogo risultati

Usa tutti gli strumenti della barra dello schema, blocca le lamiere approvate con il lucchetto e interpreta ogni metrica del Riepilogo.

### Ispettore dal vivo, evidenziazione incrociata e legenda colori

Puntando o cliccando sugli elementi della lamiera annidata ottieni un riscontro immediato collegato direttamente alla tabella di sinistra:

- Ispezione di un pezzo annidato: la barra dell'ispettore mostra l'etichetta/nome del file del pezzo, l'ID e il numero di copia (es. [P1 #2]), le dimensioni di ingombro nell'unità attiva, l'area netta, l'angolo di rotazione (e lo stato di specchiatura) e — se annidato dentro un foro — in quale pezzo ospite, copia e numero di foro si trova.
- Sincronizzazione automatica con l'elenco pezzi: mentre punti un pezzo nello schema, la sua riga corrispondente nella tabella pezzi a sinistra si evidenzia e scorre automaticamente in vista per permetterti di individuarlo o modificarlo subito.
- Ispezione di uno sfrido riutilizzabile (ritaglio): puntando qualsiasi area di ritaglio verde tratteggiata compare «Ritaglio» insieme alla sua lunghezza × larghezza esatta nell'unità attiva.
- Legenda colori sotto lo schema: identifica visivamente i pezzi normali, i pezzi annidati nei fori, le linee di taglio comune, gli sfridi riutilizzabili e il margine dal bordo della lamiera.
- Pulsanti Precedente / Successiva: posizionati sotto lo schema per passare rapidamente tra le lamiere o le disposizioni raggruppate (×N). Quando lo schema è vuoto, il pulsante «Carica caso di esempio» permette di provare subito l'applicazione.

### Barra dello schema, avanzamento dal vivo e barre di stato

Sopra il disegno della lamiera, la barra degli strumenti e le barre di stato mantengono sempre visibili i controlli e gli avvisi principali:

- Selettore lamiera, indicatore di zoom (%) e contrassegno dell'unità attiva (mm / cm / in): mostrano a colpo d'occhio lo stato corrente della vista.
- Blocca lamiera (lucchetto): congela la lamiera attiva (o il gruppo raggruppato). Quando modifichi i pezzi rimanenti o le opzioni e premi «Ricalcola», le lamiere bloccate restano intatte e vengono ricalcolate solo quelle libere.
- Blocca vista, Vedi tutte, Giustifica e Ruota vista (passi di 90°): controllano zoom, scorrimento e orientamento dell'anteprima senza alterare l'angolo reale di taglio.
- Dimensione testo, Tavolozza colori, Quote ed Etichette: regolano la leggibilità e mostrano o nascondono le quote esterne — inclusa la terza quota che indica la lunghezza o l'altezza usata dell'ultima lamiera.
- Esporta… ed Etichette QR…: aprono direttamente le finestre di esportazione (su schermi più stretti, i pulsanti extra si raggruppano automaticamente nel menu «Altri strumenti»). Tieni premuto Ctrl + rotella del mouse per fare zoom, scorri o trascina per spostarti.
- Barra delle microgiunzioni: fascia informativa sopra il disegno che indica se le microgiunzioni sono attive su tutti i pezzi o solo su alcuni, insieme alla lunghezza attuale del ponticello (mm) e al numero per pezzo.
- Barra di calcolo dal vivo: durante il calcolo mostra l'avanzamento e i core CPU in uso. Con «Mostra le disposizioni durante il calcolo» attivo, premi «Usa la migliore» per fermare in anticipo e mantenere la disposizione migliore, anche se sullo schermo c'è un altro tentativo; se è disattivato, il pulsante si chiama «Usa questo». «Annulla» interrompe e scarta il calcolo.
- Barre di calcolo non aggiornato e pezzi non posizionati: se modifichi un dato di ingresso dopo il calcolo, una barra avvisa che il risultato non è aggiornato e disabilita il lucchetto finché non ricalcoli; se alcuni pezzi non sono entrati, una barra riporta il conteggio esatto.

### Lettura del pannello Riepilogo (Barra grafica, Totale, Impostazioni, Non posizionati)

La colonna destra riassume sia l'efficienza numerica del nesting sia le impostazioni esatte che l'hanno prodotta:

- Barra grafica di utilizzo: in cima alla scheda Totale, una barra orizzontale a colori mostra a colpo d'occhio la proporzione tra pezzi posizionati, sfrido riutilizzabile e scarto.
- Scheda Totale: Lamiere usate, Utilizzo generale (area netta dei pezzi ÷ area totale delle lamiere usate), Utilizzo effettivo (calcolato sulla porzione realmente usata dell'ultima lamiera), Lunghezza o altezza usata dell'ultima lamiera, Sfrido riutilizzabile, Scarto, Area equivalente (m² in metrico o ft² in pollici), Pezzi posizionati (posizionati / richiesti), Pezzi nei fori, Tempo di calcolo, Tentativi (e numero di processori) e Rotazioni della disposizione (se ha prevalso Ogni 90° o Rotazione libera).
- Scheda Impostazioni: riepilogo in sola lettura delle opzioni attive usate per calcolare il risultato corrente.
- Pezzi non posizionati: elenca ogni pezzo che non è entrato con il motivo esatto (Più grande della lamiera disponibile, Nessuna altra lamiera disponibile o Non entra in una singola lamiera). Cliccando su qualsiasi voce, la tabella pezzi a sinistra scorre direttamente fino a quella riga e la evidenzia con un lampeggio visivo.

---

<a id="export-labels"></a>
## 9. Esportazione di DXF, report PDF, immagini ed etichette QR

Tutte le schede, opzioni e controlli di calibrazione stampante nelle finestre Esporta ed Etichette QR.

### Finestra Esporta: DXF, Report PDF, Elenco pezzi, PNG e SVG

Apri Esporta dalla barra dello schema o dal menu principale (⋮). Le preferenze di esportazione vengono ricordate automaticamente tra una sessione e l'altra:

- Esporta DXF (applicazione desktop): scrive i profili di taglio sul layer 0 e il bordo della lamiera su un layer di riferimento non tagliato. Caselle: «Un solo file DXF» (affianca tutte le lamiere in un unico file invece di un DXF per lamiera) e «Con etichette pezzi» (aggiunge il layer ETIQUETAS non tagliato). I file già presenti nella cartella non vengono mai sovrascritti: le nuove esportazioni vengono numerate automaticamente (_2, _3…).
- Report PDF lamiere: pagina iniziale di riepilogo più una pagina per lamiera (o disposizione raggruppata ×N). Opzioni: nome file con data, dimensione carattere (piccolo/normale/grande), intestazione modificabile e testo aggiuntivo, mostra riepilogo, tabelle per lamiera, lamiere per foglio, orientamento (automatico/orizzontale/verticale), posizione del disegno, data, quote, etichette, tavolozza e logo aziendale opzionale (PNG/JPG, con Rimuovi logo).
- Elenco pezzi PDF: catalogo tabellare con miniature vettoriali reali di ogni pezzo (funziona anche prima di eseguire un calcolo). Opzioni: dimensione miniatura (piccola/media/grande), ordine righe (tabella/nome/quantità/area), solo pezzi attivi e caselle delle colonne.
- Immagine PNG: lamiera attiva o tutte le lamiere, risoluzione Normale (1600 px) o Alta (2400 px), tavolozza, quote ed etichette.
- Vettoriale SVG: grafica vettoriale proporzionale modificabile per la lamiera attiva o per tutte le lamiere, con tavolozza, quote ed etichette.

### Finestra Etichette QR e calibrazione della stampante

Apri Etichette QR per stampare etichette adesive identificative con codice QR, nome del pezzo, misure e numero di lamiera:

- Formato foglio o geometria personalizzata: scegli un formato commerciale standard (Avery) oppure definisci formato carta personalizzato, colonne, righe, margini e spaziature.
- Ordine e «Inizia dall'etichetta #»: ordina le etichette per lamiera o per pezzo e salta le posizioni già utilizzate su un foglio parzialmente stampato.
- Contenuto dell'etichetta: riga di testo opzionale, numero ordine di lavoro, casella Includi codice QR e casella Disegna bordo guida tratteggiato.
- Allineamento stampante: controlli fini di spostamento orizzontale e verticale in millimetri (da −30 mm a +30 mm), più il pulsante «Pagina di prova (100%)» per verificare il registro esatto su carta comune prima di stampare sui fogli adesivi.

---

<a id="projects-settings"></a>
## 10. Progetti, barra superiore, diagnostica, Informazioni, aggiornamenti e sostegno

Salva e riapri i progetti in sicurezza, verifica gli aggiornamenti, esporta registri diagnostici anonimi e sostieni lo sviluppo.

### Salvataggio progetti e protezione delle modifiche non salvate

Premi Salva (oppure apri il menu a discesa per Salva con nome…) per salvare il progetto in un file .json compatto contenente tutti i pezzi, le lamiere e le opzioni di progetto (inclusi rifilatura, posizionamento e ritaglio minimo). Seleziona «Includi risultato nel salvataggio» se desideri salvare nel file anche l'ultima disposizione calcolata.

Ogni modifica a pezzi, lamiere o opzioni può essere annullata (Ctrl+Z) o ripetuta (Ctrl+Y). Quando avvii un nuovo progetto, apri un altro file o chiudi la finestra con modifiche non salvate, una finestra di conferma protegge il tuo lavoro.

### Registro di diagnostica, Informazioni, aggiornamenti e sostegno volontario

Accessibili dal menu principale (⋮) in alto a destra:

- Registro di diagnostica: registra eventi tecnici anonimi per aiutare a diagnosticare eventuali errori, con pulsanti Copia ed Esporta. Percorsi e nomi dei file non vengono mai inclusi.
- Finestra Informazioni: mostra la versione dell'applicazione, le licenze open-source di terze parti, un collegamento per sostenere il progetto e «Verifica aggiornamenti» (si connette a internet solo quando premi il pulsante, mostra l'avanzamento del download e ricorda di salvare prima di installare).
- Sostieni il progetto (PayPal): finestra per donazione volontaria accessibile dal menu e da Informazioni, più un promemoria cordiale ogni 100 avvii. Non apre mai il browser automaticamente e non blocca mai il tuo lavoro.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Scorciatoie da tastiera e risoluzione dei problemi

Lavora più velocemente con le scorciatoie da tastiera e risolvi i problemi più comuni con DXF, nesting, unità o stampa.

### Scorciatoie da tastiera

Disponibili in tutta l'applicazione:

- F1: apre questo Manuale utente.
- Ctrl + S / Ctrl + Shift + S: salva progetto / salva progetto con nome…
- Ctrl + O: apre un progetto esistente.
- Ctrl + Z / Ctrl + Y: annulla o ripete le modifiche a pezzi, lamiere e opzioni.
- Esc: chiude la finestra di dialogo, il menu o la finestra del manuale attiva.
- Ctrl + rotella del mouse: aumenta o riduce lo zoom sullo schema delle lamiere.
- Doppio clic sull'intestazione del manuale: ingrandisce o ripristina la finestra del manuale.

### Problemi comuni e soluzioni

Controlla queste verifiche rapide se qualcosa non funziona come previsto:

- Pezzo contrassegnato come non valido: apri il DXF nel tuo programma CAD e verifica che il profilo esterno sia chiuso, senza autointersezioni né piccoli spazi aperti.
- Avviso «il pezzo non entra»: verifica che il pezzo entri nella lamiera dopo aver sottratto la rifilatura (Impostazioni → Ottimizzazione) e il margine dal bordo (Opzioni di nesting), oppure attiva Ogni 90° / Rotazione libera.
- Calcolo lento con Rotazione libera: prova prima con Ogni 90°, oppure assegna Rotazione libera solo ai pezzi inclinati o curvi anziché a tutti i pezzi.
- Frazioni non accettate: verifica che Pollici (in) sia attivo in Impostazioni → Generale (o nella finestra Importa durante l'importazione di lamiere).
- Etichette QR disallineate: stampa la «Pagina di prova (100%)» da Etichette QR e regola gli spostamenti orizzontale e verticale in millimetri finché i bordi guida non coincidono con il foglio adesivo.
