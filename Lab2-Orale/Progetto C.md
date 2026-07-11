# 1) `msf.c`
# Struct

## `arco`
Rappresenta un arco del grafo

Parametri: 
- `int u, v`: indici dei nodi dell'arco
- `int weight`: peso dell'arco
- `bool msf`: variabile booleana per l'appartenenza alla msf dell'arco
- 'struct  arco * next' : puntatore all'arco successivo

Questa struct serve per la memorizzazione degli archi all'interno della linked list. Il next qua viene usato per la gestione delle collisioni all'interno della tabella hash (collisioni gestite mediante il concatenamento). Viene usato all'interno di [[Progetto C#`cerca_arco()`| cerca_arco()]] e [[Progetto C#`rimuovi_da_hash()`| rimuovi_da_hash()]]

## `elemento`
Rappresenta un nodo del grafo all'interno della linked list. Questa struct serve anche poi per trovare l'arco minimo nel caso 2 componenti connesse si elimino a vicenda durante la cancellazione di un arco.

Parametri:
- `int id`: indice del nodo
- `int w` peso del nodo, usata nella funzione [[Progetto C#min_arc_between()| min_arc_between()]]. Serve per memorizzare il ponte migliore trovato per iterazione. 
- `bool msf` presenza del nodo nella bfs. Viene usato all'intero della funzione [[Progetto C#bfs()| bfs()]]. Serve come trucco per la bfs per esplorare il grafo solo in nodi attaccati tra di loro, non andando a considerare componenti connesse esterne alla BFS principale (esempio il nodo 0 quando non specificato). Viene usato anche dentro [[Progetto C#cancella_arco()| cancella_arco()]] per quando troviamo strade alternative.

## `grafo`
La struct principale del programma. Rappresenta il grafo nella sua interezza, con ogni parametro che rappresenta un elemento del grafo. Gli elementi della struct si dividono in 2 parti principali, dati e thread. I dati sono tutto ciò che deve essere segnato dal grafo e le cose che verranno modificate durante le operazioni di modifica. I thread è tutto ciò che ci serve per la gestione del multithreading durante le operazioni su se stesso. 

#### Dati:
- `arco **gHash`: tabella hash di tipo [[Progetto C#`arco`| arco]], è un array di liste di archi.  Utilizzato per la possibilità di accedere agli archi in velocità O(1) (Doppio puntatore ad un puntatore) 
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
6) Se l'operazione è di tipo rimozione (`-`) allora cerco l'arco con la funzione [[Progetto C#`cerca_arco()`| cerca_arco()]], se l'elemento è trovato, allora procedo con la funzione [[Progetto C#cancella_arco()| cancella_arco()]]. 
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
1) Semplice ciclo while con dentro la funzione [[Progetto C#`is_prime()`| is_prime()]] con contatore che decrementa di 1 ogni iterazione. 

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
```c
arco *rimuovi_da_hash(grafo *g, int u, int v, int hashPrime)
```
La funzione cerca n arco specifico dati i 2 nodi collegati all'interno della tabella hash. Se lo trova lo scollega in modo thread safe, e lo restituisce al chiamante isolato. se non esiste non tocca nulla e restituisce `NULL`
Return: 
- `arco`: la funzione restituisce l'arco isolato dalla tabella hash
Parametri: 
- `grafo *g`: il grafo dal quale andrò a prendere la tabella hash
- `u, v`: nodi collegati dal presunto arco
- `hashPrime`: variabile per muoversi all'interno della tabella hash
Procedimento: 
1) controllo entrambe le direzioni usando l'array direzioni, esattamente come in [[Progetto C#`cerca_arco()`| cerca_arco()]]
2) per ognuna delle direzioni estraggo i nodi della direzione corrente, calcolo l'indice dove dovrebbe trovarsi l'arco ([[Progetto C#``hash_arco()``| hash_arco()]]) e trovo il mutex corrispondente a quella zona della tabella. 
3) Faccio il lock sul mutex 
4) Preparo le variabili di scorrimento della tabella hash
5) faccio esplorazione della tabella hash finché non trovo i nodi che mi servono, procedo con lo sgancio
6) se `prev==NULL` allora la tabella diventa il nodo successivo (sgancio dalla testa)
7) Altrimenti dico che il puntatore `next` del nodo precedente punterà al nodo successivo. Così facendo ho sganciato il puntatore. 
8) Metto `curr->next = NULL`
9) Sblocco il mutex
10) ritorno il nodo. 

## `rimuovi_da_vicini()`
```c
void rimuovi_da_vicini(elemento **vicini, int nodo, int target)
```
La funzione serve per rimuovere un nodo dalla lista di adiacenza. 
Return: 
 - `void` in quanto tutto è gestito tramite puntatori (modifica sull'indirizzo di memoria direttamente)
 Parametri: 
 - `elemento **vicini`: puntatore ad array vicini (array di puntatori di tipo elemento)
 - `int nodo`: indice dell'array da cui partire
 - `int target`: indice del nodo che vogliamo eliminare
 Procedimento: 
 1) Preparo gli elementi per lo scorrimento della lista
 2) Scorro la lista finché non trovo che l'id del nodo corrente è uguale al target (`if(curr->id == target`)
 3) Se è il primo elemento, metto la testa come il secondo nodo
 4) Altrimenti faccio taglia e cuci come in tutte le liste concatenate
 5) Libero con `free` il nodo da eliminare
## `bfs()`
```c
nodo_lista *bfs(elemento **vicini, int start, int escludi, int num_nodi)
```
La funzione parte da un nodo (`start`) e poi esegue la `bfs` i tutto il grafo. la bfs viene fatta esclusivamente attraverso archi della msf e prende tutti i nodi in una lista e lirestituisce. Questa funzione è di supporto alla funzione [[Progetto C#cancella_arco()| cancella_arco()]] per capire chi è rimasto collegato ad u e trovare un eventuale arco nuovo per il collegamento tramite bfs. 
Return: 
- ``nodo_lista *`` la funzione restituisce un puntatore alla testa di una lista concatenata (i nuovi archi dopo la bfs). 
Parametri: 
- `elemento **vicini` array di liste di adiacenza 
- `int start, int escludi`: nodo di inizio della bfs e nodo da escludere dalla bfs
- `int num_nodi`: Dato per la creazione di array temporanei
Procedimento: 
1) Per implementare  la bfs inizio creando una lista di nodi da visitare (la coda) e una lista di nodi visitati. 
2) Faccio il ciclo che itera finché c'è un nodo in coda (`testa` < `fondo`)
3) Costruisco la lista dei risultati tramite una `malloc`. Appena un nodo viene preso dalla bfs viene anche inserito nella lista finale. Se la lista è vuota diventa il capo della lista altrimenti aggiungo in coda. (ho un puntatore all'inizio e uno alla fine della lista)
4) Esploro i nodi vicini del nodo corrente. Se non sono parte della msf non li considero, se il nodo è quello da escludere, allora lo escludo, se è dentro l'array di nodi già visitati allora lo escludo. 
5) Aggiungo il nodo vicino alla lista dei visitati e alla coda della lista. 
6) Pulizia di tutta la memoria allocata dinamicamente

## `free_lista()`
```c
void free_lista(nodo_lista *lista)
```
Funzione basica di supporto per la cancellazione di una lista
Parametri:
- ``nodo_lista *lista``: puntatore alla testa della lista
Procedimento:
Finché esiste un nodo vaildo nella lista, lo salvo all'interno di una variabile temporanea, metto la lista come elemento successivo e cancello il nodo corrente

## `print_lista()`
```c
void print_lista(nodo_lista *lista, const char *nome_lista)
```
Funzione basica di supporto per la stampa di una lista, funzione non utilizzata all'interno del codice ma rimasta lì per debugging. 

## `min_arc_between()`
```c
void min_arc_between(grafo *g, nodo_lista *Lu, nodo_lista *Lv, bool *in_Lv, int *best_weight, int *best_u, int *best_v, int hashPrime, arco **best)
```
Funzione di supporto per la rimozzione di archi. Quando rimuovo un arco facente parte della MSF, il grafo si spezza in 2 componenti connesse separate ``Lu`` e ``Lv``.  Questa funzione ha il compito di cercare l'arco sostitutivo più economico in peso che ricollega queste 2 metà, riparando la MSF quando possibile. 
Return: 
- nessun return effettivo, vengono cambiati tramite puntatori le variabili 
- `int *best_weight int *best_u int *best_v`: aggiornando il peso minimo trovato e i nodi di partenza
- `arco best` doppio puntatore che indica l'arco principale che andrà a sostituire quello eliminato. 
Parametri: 
- `grafo *g`: puntatore dal quale estrarremo le componenti che ci servono 
- `nodo_lista *Lu e nodo_lista *Lv`: Puntator alle due liste concatenate che contengono i nodi delle due sotto-componenti
- `bool &in_Lv`: Array booleano mappato sugli ID dei nodi. Serve per poter controllare in O(1) se un nodo appartiene ad una componente `Lv` senza doverla scorrere ogni volta
- `int hashPrime`: Intero passato per valore, serve alla funzione hash 
Procedimento: 
1) Ciclo di navigazione in Lu
2) Sottociclo di navigazione di ogni nodo vicino ad ogni nodo di `Lu` (esploro la sua lista di adiacenza)
3) L'arco ci interessa solo se attraversa Lu e arriva in Lv, Se il nodo vicino non è il Lv, allora lo salto immediatamente
4) Se l'arco attraversa il taglio, controllo se il migliore visto per ora. 
5) In caso positivo aggiorno i miei valori, altrimenti niente. 

## `cancella_arco()` IMPORTANTISSIMA
```c
void cancella_arco(grafo *g, int u, int v, int hashPrime, size_t *archi_count, arco *a)
```
Funzione principale per la cancellazione di un arco. Rimuove l'arco dal grafo, controlla in caso fosse nella MSF se è possibile recuperare un altro nodo da aggiungere ad una nuova MSF per non permettere di creare più componenti connesse separate, in caso aggiornando le cCon
Return: 
- void in quanto va ad agire su gli elementi direttamente tramite i puntatori
Parametri: 
- `grafo *g`: grafo dalla quale andrò a prendere la tabella hash, numero delle coCo, costo Msf ecc
- `int u, int v`: nodi connessi al quale devo levare l'arco 
- `int hashPrime`: variabile per muoversi all'interno della tabella hash
- ``size_t *archi_count``: puntatore per modificare direttamente il numero di archi presenti
- `arco *a`: arco da eliminare
Procedimento:
1) Controllo del cappio, Se i nodi sono uguali, allora stampo semplicemente l'operazione. 
2) Segno le variabili importanti come il peso dell'arco rimosso e se era dentro la MSF. 
3) Eseguo la funzione [[Progetto C#`rimuovi_da_hash()`| rimuovi_da_hash()]] per rimuovere l'arco dalla tabella hash. 
4) faccio il free dell'arco rimosso. 
5) Rimuovo l'arco dalla tabella delle componenti connesse 2 volte, una per `u` e una per `v`
6) Diminuisco di 1 il conto degli archi totali 
7) Se l'arco non era nella MSF allora faccio il print dell'operazione e finisco la funzione
8) Se non lo era, bisogna ricalcolare un bel po' di cose. 
9) Levo al costo totale della MSF il peso dell'arco appena rimosso, 
10) Faccio [[Progetto C#`bfs()`| bfs()]] per scoprire le liste di adiacenza di tutti i nodi connessi a U e a V, questo mi servirà per trovare eventualmente un nodo sostitutivo da mettere dentro la MSF
11) Creo un array booleano per scoprire se un nodo è presente dentro Lv (mi servirà per accederci in O(1)). 
12) Chiamo la funzione [[Progetto C#`min_arc_between()`]] per scoprire se esiste un altro arco che colleghi le 2 componenti. 
13) Se il grafo è spezzato (`NULL`) allora le 2 metà sono isolate, aumento il numero `numCoCo` e aggiorno l'array CCon e cambio l'id minimo di Lu e Lv per identificare la loro singola componente connessa. 
14) Se il grafo ha un nuovo nodo da aggiungere alla MSF, lo promuovo mettendo il suo campo `msf` a `true`. 
15) Stampo l'operazione 
16) Faccio la pulizia di tutte le strutture dati temporanee. 

## `leggi_operazioni`
Funzione usata prima per la lettura delle operazioni. Ora non è più utilizzata
## `makeSet()` (Union-Find)
```c
void makeSet(int out_parenti[], int out_rank[], int num_nodi)
```
Prepara il terreno per kruskal. Serve per prendere tutti i nodi del grafo e metterli ognuno dentro una scatola a parte. Ogni nodo diventa capo di se stesso (servirà per la union-find visto che kruskal facendo così può non dover prendere ogni volta una bfs per scoprire se si crea un ciclo, ma basta trovare 2 nodi che hanno lo stesso parente. 
Parametri:
- ``int out_parenti[]``: array di interi dove verrà inserito il padre di ogni nodo
- `int out_rank[]`: array di interi per stimare la profondità dell'albero che si crea unendo i nodi (inizialmente 0 per tutti)
- `int num_nodi` numero di nodi del grafo 
Procedimento:
- Ciclo for per ogni nodo
- Metto che ogni nodo è parente di se stesso
- Inizializzo il suo rank a 0 

## `compare_pesi()`
```c
int compare_pesi(const void *a, const void *b)
```
La funzione è la funzione in parametro al qsort, serve per permettere quando mettiamo in ordine gli archi, di capire chi viene prima e chi viene dopo. 
La funzione prende come parametri 2 puntatori generici ad a e b per gestire vari dati. 
Procedimento: 
1) faccio il casting ad arco per i 2 parametri
2) Se il peso di a è minore, allora return -1
3) se il peso di b è minore, allora return 1
4) se sono uguali, return 0

## `find()`
```c
int find(int id, int parenti[])
```
La funzione insieme a [[Progetto C#`makeSet()` (Union-Find)| make_set()]] e a [[Progetto C#`union_sets()`]] forma la Union-Find
Quando kruskal andrà a scorrere l'elengo di archi ordinati dal più leggero al più pesante, prende un arco collegato tra u e v. Find ci serve per trovare se quell'arco trova un ciclo chiuso usando questa funzione per trovare i parenti dei nodi. 
Parametri: 
- `int id` l'id del nodo di cui vogliamo il parente
- `int parenti[]` l'array con memorizzati tutti i parenti dei nodi
Procedimento: 
1) Se l'id padre è lo stesso dell'id nodo, allora ritorno l'id
2) Altrimenti faccio una chiamata ricorsiva con find ad ogni parente del nodo fino a trovare il parente principale. 
3) `parenti[id] = find(..)` è utilizzato per la path compression. In questo modo otteniamo sempre non il genitore del nodo ma il capostipite dell'albero. 

## `union_sets()`
```c
void union_sets(int u, int v, int parenti[], int rank[])
```
La funzione fa parte della Union-Find. Se 2 nodi non sono collegati, questa funzione li collega. 
Questa funzione serve per unire 2 gruppi in uno solo usando il rank (altezza dell'albero parentale). Per garantire che l'albero finale rimanga il più piatto possibile. 
Parametri: 
- `int u e v`: Interi passati per valore, Sono gli id dei nodi da collegare con un arco
- `int parenti[]` Array di mappatura del padre per ogni nodo
- `int rank[]` Array di altezza del sotto albero. 
Procedimento: 
1) Chiamata alla `find` per trovare i genitori primordiali di ogni nodo
2) Se i genitori sono uguali, interrompo la funzione
3) Caso A: `rank[gen1] > rank[gen2]`. gen1 è più alto e robusto, allora prendo gen 2 e lo attacco sotto gen1 (`parenti[gen2] = gen1`). Altezza totale non cambia quindi non aggiorno il rank. 
4) Caso B: `rank[gen1] < rank[gen2]` opposto al caso A
5) Caso C: pareggio, attacco gen2 a gen1, non cambia assolutamente niente nell'ordine. Avendo però attacato un albero alto X sotto un altro albero alto X, l'albero sarà un pochino più profondo, aumento il rank. 

## `kruskal()`
```c
void kruskal(arco archi[], size_t archi_count, int parenti[], int rank[], long *costoMsf)
```
Funzione principale per il calcolo della MSF. Prende tutti gli archi del grafo ,già ordinati tramite qsort, e decide greedy quale tenere e quali scartare. Unendo più nodi possibili con il minor peso possibile senza creare cicli. 
Parametri:
- `arco archi[]` array con tutti gli archi sortati. 
- `size_t archi_count` variabile di tipo `size_t`, il numero totale di archi nel grafo. 
- `parenti[] e rank[]` sono due array di interi, che compongono la Union-Find. 
- `long *costoMSF` variabile puntatore che cambierà il costo della MSF senza doverlo far ritornare. 
Procedimento:
1) Ciclo principale scorrendo tutti gli archi dell'array di archi. 
2) Controllo i genitori di u e v
3) Se sono diversi, metto l'arco nella msf e aggiorno i campi costoMsf e faccio la union_sets
## `main()`
Funzione principale relativa al progetto. 
Procedimento: 
1) Controllo degli argometni con [[C Functions#`getopt()`]]
2) Lettura del file e applicazione di kruskal dopo aver inizializzato il grafo, parenti, rank e aver fatto il set. 
3) Allocazione tabella hash
4) Allocazione lista adiacenti
5) Sviluppo delle componenti connesse
6) Calcolo numero componenti connesse
7) Popolamento finale del grafo. 
8) Allocazione mutex, e variabili di condizione
9) preparazione del buffer
10) creo un array di thread consumatori
11) apro il file delle operazioni e lo metto in produci (buffer)
12) termino mettendo l'operazione sentinella e faccio il join per aspettare tutti i consumatori
13) Aggiorno le statistiche finali (posizioni non vuote tabella hash, lunghezza massima, archi totali)
14) Ricalcolo il numero di componenti connesse 
15) Ricalcolo la MSF
16) Output finale
17) Liberazione della memoria

# MACRO 
## PUSH
Macro creata per simulare il push in un array come in linguaggi di programmazione a più altro livello
Procedimento:
1) Controllo se il numero di elementi attuali ha raggiunto o superato il limite dell'array
2) Se lo spazio è finito raddoppio la capacità attuale dell'array, se partiva da 0 imposto a 10
3) Uso la funzione realloc per chiedere al sistema operativo più memoria usanto puntatori temporanei
4) Se la ram dovesse essere finita, la macro stampa un messaggio di exit failure
5) Se tutto è andato bene, aggiorno il puntatore dell'array originale, inserendo il nuovo valore value nella posizione corretta e aumento di uno il contatore count
Utile per un codice più pulito e sicura 

Vien chiamata passando come parametro array, count di elementi, capacità dell'array e l'arco da inserire nell'array. Così viene effettuata sia la riallocazione che l'inserimento tutto insieme