# 1) `msf.c`
# Struct

## `arco`
Rappresenta un arco del grafo

Parametri: 
- `int u, v`: indici dei nodi dell'arco
- `int weight`: peso dell'arco
- `bool msf`: variabile booleana per l'appartenenza alla msf dell'arco
- 'struct  arco * next' : puntatore all'arco successivo

Questa struct serve per la memorizzazione degli archi all'interno della linked list. Il next qua viene usato per la gestione delle collisioni all'interno della tabella hash (collisioni gestite mediante il concatenamento). Viene usato all'interno di [[Progetto#`cerca_arco()` | cerca_arco()]] e [[Progetto#`rimuovi_da_hash()` | rimuovi_da_hash()]]

## `elemento`
Rappresenta un nodo del grafo all'interno della linked list. Questa struct serve anche poi per trovare l'arco minimo nel caso 2 componenti connesse si elimino a vicenda durante la cancellazione di un arco.

Parametri:
- `int id`: indice del nodo
- `int w` peso del nodo, usata nella funzione [[Progetto#min_arc_between() | min_arc_between()]]. Serve per memorizzare il ponte migliore trovato per iterazione. 
- `bool msf` presenza del nodo nella bfs. Viene usato all'intero della funzione [[Progetto#bfs() | bfs()]]. Serve come trucco per la bfs per esplorare il grafo solo in nodi attaccati tra di loro, non andando a considerare componenti connesse esterne alla BFS principale (esempio il nodo 0 quando non specificato). Viene usato anche dentro [[Progetto#cancella_arco() | cancella_arco()]] per quando troviamo strade alternative.

## `grafo`
La struct principale del programma. Rappresenta il grafo nella sua interezza, con ogni parametro che rappresenta un elemento del grafo. Gli elementi della struct si dividono in 2 parti principali, dati e thread. I dati sono tutto ciò che deve essere segnato dal grafo e le cose che verranno modificate durante le operazioni di modifica. I thread è tutto ciò che ci serve per la gestione del multithreading durante le operazioni su se stesso. 

#### Dati:
- `arco **gHash`: tabella hash di tipo [[Progetto#`arco` | arco]], è un array di liste di archi.  Utilizzato per la possibilità di accedere agli archi in velocità O(1) (Doppio puntatore ad un puntatore) 
- `elemento **vicini`: array di liste di adiacenza. Per ogni nodo indica a quale nodo è connesso e quanto costa l'arco per connetterli (servirà poi per tutte le operazioni sul grafo)
- `int *cCon`: array di componenti connesse (per ogni nodo ti da un numero, questo è il "capostipite" della cCon a cui appartiene il nodo)
- `int numCoCo`: numero delle componenti connesse (servirà per le statistiche e verrà aggiornato in caso di operazioni che dividono componenti).
- ``long costoMSF ``: costo totale della MSF, `long` in quanto nei testcase si prendono anche msf grandi 2^32
- `size_t numArchi` e `size_t numNodi`: numero archi e nodi totali del grafo. 
- `bool *busy`: booleano per indicare se una componente connessa è usata o no (condition variable)
- `pthread_mutex_t mutex_coco`: mutex per la protezione di busy, numCoCo, costoMSF, cCon
- `pthread_cond_t cond_coco`:  condition variable per attesa
- `pthread_mutex_t *mut_gHash`: array di mutex per la tabella hash (dimensione nmutex)
- `int nmutex`: numero di mutex dell'array
## `operazione`
Questa struct è usata all'interno del buffer dai thread per l'inserimento di operazioni da eseguire o dai consumatori per prendere un operazione da eseguire. 
Parametri:
- `char tipo`: tipo dell'operazione (+) (-)
- `int u, v, w`:" i 2 nodi dell'arco e il peso nel caso di tipo (+)
## `dati_thread`
Serve per passare ai thread i dati che servono per poi procedere con i processi di aggiunta e svolgimento di operazioni sul grafo. 
Parametri:
- `grafo *g`: puntatore al grafo da modificare
- `pc_buffer* buf`: buffer per inserimento e eliminazione di operazioni
- `itn hashPrime`: Numero primo della tabella hash per poter fare modifiche direttamente alla tabella.

## `pc_buffer`
Producer Consumer buffer, è il buffer dove veranno inserite tutte le operazioni dal thread produttore e prese per essere svolte dai thread consumatori
Parametri: 
- `operazione buffer[PC_BUFFER_SIZE]`: buffer con la sua dimensione (messa anche da input)
- `int in` Indice dove il produttore inserirà la prossima operazione
- `int out` indice dove il consumatore pescherà la prossima operazione da seguire
- `sem_t sem_free_slots`: Inizializzazione a PC_BUFFER_SIZE, sono gli slot liberi all'interno del buffer
- `sem_t sem_data_items`: Inizializzazione a 0, sono quante operazioni sono presenti all'interno del buffer. 

# Funzioni

## `void produci`
```c
void produci(pc_buffer *buf, operazione op)
```
Parametri: 
- `pc_buffer *buf`: buffer dove scrivere le operazioni
- `operazione op`: operazione da inserire all'interno del buffer
Procedimento: 
1) aspetto finché non ci sono posti liberi nel buffer dal semaforo
2) metto all'interno del buffer l'operazione
3) cambio indirizzo di inserimento del buffer
4) incremento il semaforo dei dati presenti nell'array e comunico a tutti che ho finito

## `operazione consuma`
```c
operazione consuma(pc_buffer *buf)
```
Parametri: 
- `pc_buffer *buf` dal quale leggere le operazioni
Return: 
- operazione da eseguire nel corpo consumatore
Procedimento: 
1) controllo che ci siano dati da poter prendere e lo prenoto
2) Prelevo il pacchetto dal buffer
3) aggiorno l'indice di prelievo del buffer
4) dopo aver tolto il pacco comunico con il post che quel posto è libero e ci si può inserire nuove operazioni
## `void *corpo_consumatore`
```c
void *corpo_consumatore(void *arg)
```
Funzione per il funzionamento del thread consumatore
Return: 
- `void *` in quanto la libreria non ha idea di come verrà usato il thread, quindi uso il tipo generico in C. 
Parametri:
- `void *arg` sono gli argomenti da passare al thread, anche questi per levare problemi sono tipizzati con il puntatore generico. 
Procedimento:
1) Inizializzazione dei dati grafo, buffer, hash prime e i dati (tutto passato da quel void arg). Casto conversione a `dati_thread` per i dati
2) Ciclo infinito per prendere operazioni dal nastro consuma finché non trova la stringa fittizia `X` che indica la fine del thread. 
3) Controllo dei dati, controllo che tutti i dati siano legali e non corrotti (oppure che siano addizioni di archi avendo il progetto ridotto). 
4) Lock sul mutex delle componenti connesse
5) Controllo se altre persone stanno lavorando sui 2 nodi, in caso affermativo mi metto a dormire con cond_wait, altrimenti procedo a mettere il busy a true
6) Se l'operazione è di tipo rimozione (`-`) allora cerco l'arco con la funzione [[Progetto#`cerca_arco()` | cerca_arco()]], se l'elemento è trovato, allora procedo con la funzione [[Progetto#cancella_arco() | cancella_arco()]]. 
7) Prendo il lock sull'array busy per non creare collisioni trai thread
8) Tolgo tutti i cartelli dalle componenti connesse che stavo utilizzando
9) Faccio il broadcast per la fine dell'uso della variabile cond_coco
10) Sblocco il mutex su busy

## `inserisci_vicino()`
```c
void inserisci_vicino(elemento **vicini, int nodo, int id_vicino, int peso, bool msf)
```
La funzione inserisce all'interno della lista di adiacenza un nuovo nodo. I vicini saranno ordinati in ordine crescente. 
Return: 
- `void` la funzione è void perché non ha bisogno di fare return, tutte le modifiche necessarie sono utilizzate andando a cambiare direttamente la variabile grazie ai puntatori
Parametri: 
- `elemento **vicni`È un array in cui ogni elemento contiene l'indirizzo iniziale di una lista di tipo elemento. 
- `int nodo` è l'indice dell'isola di partenza, il numero dell'array da prendere (esempio aggiungendo vicini al nodo `[2]). 
- `int id_vicino, int peso, bool msf` Sono le tre caratteristiche principali del nodo da inserire. La funzione non fa altro che prendere queste informazioni già prese e calcolate e le compila all'interno del nuovo nodo aggiunto. 
Procedimento: 
1) Creo un nuovo elemento nuovo e lo compilo con tutti i parametri passati. 
2) Controllo anche il caso del cassetto vuoto o inserimento in testa. Nel appunto faccio un inserimento in testa agganciando il nuovo ponte davanti a tutti gli altri e dice al cassetto di puntare al nuovo nodo. faccio il ``return``
3) Scorrimento della lista fino a trovare il posto giusto dove inserire il nodo. vai avanti finché c'è un elemento successivo e finché l'id di questo elemento successivo è più piccolo del mio. Appena trovo un elemento successivo più grande, allora è la posizione
4) Incastro finale mettendo il puntatore next del nuovo nodo al puntatore next del corrente, e mettendo il puntatore next del corrente al nuovo nodo. 

## ``hash_arco()``
```c
int hash_arco(int u, int v, int dimensione)
```
La funzione prende due nodi che compongono l'arco (parametri) e la grandezza totale della tabella, a partire da questi dati fa il calcolo per l'indirizzamento di quei numeri all'interno della tabella hash. 
return:
- `int` il numero della posizione dove inserire l'arco
Parametri:
- `int u` nodo 1
- `int v` nodo 2
- `int dimensione` dimensione della tabella hash (data nel main da terminale (default 100000))
Procedimento: 
1) Faccio in modo che h sia ``unsigned``, questo mi permette di gestire indirizzamenti molto molto grandi nel caso possano esserci problemi con la funzione scelta. faccio il casting ad `` unsigned int`` anche per u e v per fare in modo che siano tipizzati giusti per h.  100003u è un numero primo grande per la funzione hash, la u finale serve al compilatore per considerarlo un unsigned int. alla fine viene tutto sommato per `v`

## `primo_non_superiore()`
```c
int primo_non_superiore(int n)
```
La funzione prende in input un numero di partenza, e se non è già primo, controlla tutti i numeri precedenti fino a che non trova un numero primo. Quel numero sarà poi usato per tutti i calcoli riguardo la tabella hash. 
Procedimento:
1) Semplice ciclo while con dentro la funzione [[Progetto#`is_prime()` | is_prime()]] con contatore che decrementa di 1 ogni iterazione. 

## `is_prime()`
```c
bool is_prime(int n)
```
La funzione semplicemente ritorna `true` se un numero è primo, e `false` se non lo è
Procedimento:
1) Filtri veloci con numeri minori di 2, uguali a 2, e pari maggiore di 2. 
2) Invece di controlalre tutti i numeri fino ad n, si ferma alla sua radice quadrata. Se un numero non ha divisori fino alla sua radice quadrata, non ne avrà nemmeno dopo. 
3) Si scala di 2 in quanto tutti i numeri pari non vanno bene non essendo primi. 

## `leggi_grafo()`
```c
void leggi_grafo(FILE *f, arco **array, size_t *count, size_t *capacity, int *out_nodi, int *out_archi)
```
La funzione prende in input un file di testo già aperto, lo legge riga per riga (ignorando i commenti) ed estrae le dimensioni del grafo e dei dettagli di ciacun arco. Quando trova un arco lo inserisce all'interno di un array dinamico che cresce usando una macro (`PUSH`). Alla fine restituisce le dimensioni del grafo modificando direttamente delle variabili tramite puntatore. 
return:
- nessuno, tipo `void`, la funzione agisce direttamente sulle variabili tramite i puntatori
Parametri: 
- `FILE *f`: il file da cui vengono letti i dati
- `arco **array` doppio puntatore in quanto un puntatore a puntatori di strutture arco. Viene usato il doppio puntatore perché all'interno del ciclo viene usata la macro `PUSH`, Quando un array dinamico finisce lo spazio viene riallocato dinamicamente usando ``realloc.`` Con il doppio puntatore facciamo in modo che queste modifiche non siano solo locali alla funzione ma che siano globali. 
- `size_t *count` e `size_t *capacity`: Vengono passati per un puntatore per poter essere cambiate al livello globale. `count` è il numero di elementi inseriti, `capacity` è la dimensione massima attuale (2 parametri richiesti dalla macro `PUSH`). 
- `int *out_nodi` e `int *out_archi`: Anche qua passati come puntatore per la modifica. Servono a memorizzare il numero totale di archi e nodi. 
Procedimento: 
1) controllo di sicurezza. Blocca il programma se il file non è aperto in modo corretto. 
2) Inizializzazione dati per il [[C Functions#`getline()` | getline()]] e inizializzazione variabili di `return`. 
3) Ciclo di lettura principale denominato da un `while` fino a che ha dati nel file finendo ad `EOE` = -1 (guardare la documentazione nella pagina [[C Functions]] per capire meglio il funzionamento di getline())
4) Filtraggio delle righe nei 3 seguenti casi:
   - `c` o `\n`: viene eseguito `continue` ignorando la righa. 
   - `p` usa [[C Functions#sscanf() # | sscanf()]] per estrarre il numero totale di nodi e di archi dichiarati dal file
   - `a`: usa di nuovo [[C Functions#sscanf() # | sscanf()]] per leggere i 3 interi (nodo `u`, nodo `v` e peso `w`).
1) All'interno del caso `a` viene creato un arco temporaneo e compilato grazie ai dati ottenuti, poi inserito nell'array grazie a `PUSH`. 
2) Pulizia della memoria da tutte le varie variabili trovate e return dei dati del numero di archi e nodi. (i nodi sono salvati con uno in più nel caso il nodo 0 non venga segnato). 

## `cerca_arco()`
```c
arco *cerca_arco(grafo *g, int u, int v, int hashPrime)
```
Questa funzione restituisce un arco (indipendentemente dall'ordine dei nodi passati, magari invertiti). Cerca questo collegamento all'interno della tabella hash. La funzione è thread-safe in quanto più thread possono cercare più archi contemporaneamente. La funzione si occupa solo di bloccare e sbloccare dei lucchetti `mutex` per evitare che i thread si pestino i piedi a vicenda durante la lettura. 
return: 
- oggetto di tipo arco 
Parametri: 
- ``grafo *g``: grafo da cui prenderemo la tabella hash e i mutex per la tabella
- `int u, v`: i nodi di cui dobbiamo cercare l'arco
- `int hashPrime`: la dimensione della tabella hash
- `int slots[2]` array locale di 2 interi, non avendo una direzione fissa l'arco vado a cercarlo sia nel caso l'input sia `u`, `v` sia che sia `v`, `u`. 
- `int m`: Intero usato per determinare quale mutex bloccare 
- `arco *curr`: Puntatore alla struttura `arco`. Viene usato come cursore per scorrere la lista concatenata degli archi che hanno subito collisioni 
Procedimento: 
1) Calcolo delle 2 possibili coordinate riempiendo l'array slots. 
2) Ciclo di ispezione, avvia un ciclo per controllare entrambi gli slots e non considera il caso in cui i 2 nodi siano uguali. 
3) Protezione dei dati con il lock del `mutex`. 
4) Ricerca nella lista. Con la memoria bloccata, la funzione si mette all'inizio della lista concatenata e comincia a scorrere elemento per elemento tramite `curr`. Se l'arco viene trovato, controlla se i nodi coincidono con quelli verificati. Se l'arco viene trovato, prima di fare il `return` e uscire dalla funzione, si rilascia il `mutex`, altrimenti quel cassetto rimarrebbe per sempre chiuso. 
5) In caso di fallimento nella ricerca sblocco il `mutex` e ritorno `NULL`

## `rimuovi_da_hash()`:




## `rimuovi_da_hash()`dsdsadsadsadasdsadsadsadasdsadsadas