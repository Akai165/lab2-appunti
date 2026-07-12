## 1) Aritmetica dei puntatori

L'aritmetica dei puntatori consente di eseguire operazioni matematiche usando direttamente i puntatori. 
- Incrementando con `offset` esso punterà all'elemento successivo
- Decrementando con `offset` esso punterà all'elemento precedente
```c
int* p = array;
p++;
p--;
```
Possiamo anche fare operazioni algebriche sulla memoria, ma è importante prestare attenzione ai limiti dell'array
```c
int a = 100;
int b = (long) (&a+5);
//questo dice a b di essere 20byte più avanti di a (5 posizioni di intero)
```

## 2) Buffer overflow

Quando creiamo un buffer stiamo associando ad esso un arco di memoria. Se i dati scritti in questo buffer superano la capacità i dati eccedenti sovrascrivono la memoria adiacente crendo problemi. Per evitarlo possiamo usare funzioni come `fgets` e `snprintf`o usare allocazioni dinamiche.

## 3) Variabili statiche

Una variabile statica ha una durata di memoria globale, ovvero dura per tutta l'esecuzione del programma. Sono visibili all'interno dello scope della funzione dichiarata. Vengono inizializzate una sola volta e occupano memoria per tutta l'esecuzione, anche se non utilizzate. 

## 4) void*

Il puntatore `void*` è un puntatore generico che può essere usato per rappresentare un puntatore a un qualsiasi tipo di dato. Un esempio sono le funzioni parametrizzate che prendono un input di valori diversi a seconda della chiamata ([[C Functions#`qsort()` | qsort()]])

## 5) Programma vs processo

Un **prgoramma** è un insieme di istruzioni scritte da un linguaggio di programmazione (il programma in c che scrivi) come file eseguibile o sorgente. Il processo invece è quel programma in esecuzione gestito dal sistema operativo.

## 6) PID

Il **PID** è un identificatore assegnato dal sistema operativo ad ogni processo. È utile per la loro gestione e la comunicazione tramite segnali.

## 7) System call

Le `syscall` sono funzioni  del sistema operativo per interagire con il kernel.
```c
int open(const char* pathname, int flags, mode_t mode);
size_t read(int fd, void* buf, size_t count);
size_t write(int fd, const void* buf, size_t count);
```
Queste funzioni operano su un file descriptor senza buffering e con gestione manuale delle risorse. Le funzioni di libreria offrono un livello superiore, semplificando lettura e scrittura grazie al buffering.
```c
File* fopen(const char* pathname, const char* mode);
size_t fread(void* ptr, size_t size, size_t count, FILE* stream);
size_t fwrite(const void* ptr, size_t size, ssize_t count, FILE* stream);
```
Queste operano su puntatori al file (struttura che incapsula il file descriptor e il buffer.) Offrono un sistema di buffering riducendo le chiamate al kernel

## 8) Gestione della Memoria (Stack vs Heap)

![[stack vs heap.png]]


## 9) Apertura file
- `w` Se il file esiste lo svuota
- `a` Mantiene il contenuto, sposta il cursore alla fine e aggiunge dati in coda
- `r` Solo lettura di file, il file deve esistere altrimenti restituisce `NULL`

## 10) return di Array da funzioni

Se dentro una funzione crei un array statico e si fa il return:
```c
char buffer[50]
return buffer;
```

Il compilatore potrebbe dare warning ma comunque compilare. Il problema risiede nello **Stack Frame**. 
Appena la funzione termina, lo Stack Frame viene distrutto o invalidato. Il puntatore ritornato punterà ad una zona di memoria libera, che verrà sovrascritta, portando ad un **Segmentation Fault**

Per risolvere il problema di usa `malloc` perché la memoria nell'heap sopravvive alla fine della funzione e rimane valida finché non si fa `free`

## 11) Array di Struct vs Array di Puntatori

#### Array di struct

L'array di struct è come avere le schede di tutti gli utenti impilate una sull'altra. 
- **Vantaggi**: accesso ai dati. Se bisogna leggere i dati uno dopo l'altro, siamo velocissimi (*Cache Hit*). Il processore trova tutti i dati vicini tra loro e a portata di mano
- **Svantaggi**: Se la pila va riordinata, bisogna spostare fisicamente ogni singola casella. Più la casella è grande più computazione serve per fare il sort. 

#### Array di Puntatori (mappe)

Invece di impilare le schede intere, si crea un post-it con dentro l'indirizzo esatto di dove si trova la scheda. 
- **Vantaggi**: Se la lista è da ordinare, scambio solo i post it (più leggeri di grandi strutture dati)
- **Svantaggi**: Occupa un pochino di spazio extra (8 byte per post-it). Inoltre quando serve leggere i dati, bisogna leggere prima l'indirizzo e poi fare la visita all'indirizzo. Questo dover saltare provoca rallentamenti nella lettura e si chiama *Cache miss* 

##  12) `ssize_t` e `size_t`

Si usano perché int è bloccato a 4 byte(32bit, circa 2miliardi.) Se il file è più pesante di 2gb e usi int per contarne i byte, il numero va in overflow. 

- `size_t` senza segno, dimensioni, grandezze in byte (sempre positive)
- `ssize_t` con segno, funzioni con `read/getline`: numero positivo

## 13) Compilazione Separata e i File Oggetto

Per dividere il file in più file per aumentare la leggibilità e l'accessibilità ci sono più alternative:
- `header.h` Il file `.h`contiene le dichiarazioni o prototipo. Esattamente come il menù di un ristorante. 
- `oggetto.o` Il comando di compilazione traduce il linguaggio in un file non eseguibile di tipo `.o`. Il file .o contiene tutte le istruzioni tradotte dal programma principale ma il programma non sa ancora dove sono queste istruzioni, sa solo che il file .h gli ha detto che esistono. 
- `Linker` Alla fine arriva il linker che prende tutti i file oggetto sparsi e li incastra insieme. Risolve i collegamenti incrociati e impacchetta tutto in un file eseguibile completo. 

## 14) Makefile

```
	funcioni.c.    main.c
	gcc-c          gcc.c
	funzioni.o     main.o
	
	gcc (Linker)
	
	programma
```
Il makefile è un file di testo letto dal programma make che automatizza la compilazione separata
```
target: dipendenza1.o dipendenza2.o
	comando da eseguire (ex. gcc -o target)
```
`make` guarda il timestamp (data ultima modifica). Se la data di una dipendenza è più recente del target, il codice è cambiato (esegue il comando). Altrimenti "Target is up to date"

**N.B.** se scrivi solo `make` eseguirà solo il primo target nel file

#### Variabili automatiche

- `$@` Il nome del Target
- `$^` I nomi di TUTTE le dipendenze, separate da spazi
- `$<` il nome della PRIMA dipendenza

## Esempio completo di make

```
CC = gcc
CFLAGS = -Wall

programma: main.o lista.o
	$(CC) $(CFLAGS) -o $@ $^
# Equivale a: gcc -Wall -o programma main.o lista.o

main.o: main.c lista.h
	$(CC) $(CFLAGS) -c $<

lista.o: lista.c lista.h
	$(CC) $(CFLAGS) -c $<
clean:
	rm -f *.o programma
```

## 15) ABR vs Liste

![[abr vs liste.png]]

#### ABR
Partendo dalla radice, tutti i nodi a sinistra sono più piccoli, tutti quelli a destra più grandi. A ogni passo dimezzi gli elementi da controllare. 


## 16) File testuali vs File binari(`fwrite` / ``fread``)
![[testo vs binario.png]]
 Il file di testo è leggibile con un editor di testo il file binario no a meno di strumenti appositi

#### Prototipi e il `const`
```c
size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE* stream);
size_t fread(void*ptr, size_t size, size_t nbemb, FILE *stream);
```
- `fwrite` const void * Legge la ram non la modifica, const per rassicurare
- `fread` void * Scrive nella ram quindi non può essere const. 

ex. 
```c
int numero;
fread(&numero, sizeof(int), 1, file) //Legge 4 byte dla file dentro `numero`
```

## 17) `read` vs `fread`

```c
ssize_t read(int fd, void *buf, size_t count);
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);
```
`read` è come andare alla fonte con un secchio, `fread` è come avere un serbatoio a casa che si riempie in automatico quando sta per svuotarsi.

- `read` è una **system call** definita da POSIX. Quando la usi si va a prendere i dati dal sistema operativo. Usa i file descriptor, che sono numeri interi (`fd`). Non è bufferizzata, il che crea problemi quando si parla di chiedere per tante volte 1 singolo byte al sistema operativo. 
- `fread` è una funzione della libreria standard del C. Usa i file pointer (`FILE *`) e utilizza un buffer. L'utilizzo del buffer ci permette nel caso bisogni riprendere più volte un singolo byte, di non richiederlo ogni volta al sistema operativo ma averlo salvato in ram ci permette di diminuire il tempo di esecuzione. Restituisce il numero di elementi letti (non necessariamente di byte) 

## 18) Le Pipe (con e senza nome)

Le pipe sono canali di comunicazione unidirezionali gestiti dal kernel (in RAM).

#### Pipe senza nome (`pipe`)
Usate solo tra processi imparentati (padre-figlio) in quanto appunto senza nome e impossibile da trovare in ram per processi esterni.
```c
#include <unistd.h>
int pipe(int pipedef[2]);
```
`return` 0 successo, -1 errore
Parametri:
- `pipedef[0]` Lato di LETTURA
- `pipedef[1]` Lato di SCRITTURA
``pipedef`` non è altro che decidere quale dei 2 processi ha in mano la scrittura dei dati e quale dei 2 ha in mano la lettura. 

Esempio di lettura del figlio e scrittura del padre:
```c
if(pid == 0) { //figlio
	close(fd[1]); //non mi serve la maniglia di scrittura quindi la chiudo
	read(fd[0], buffer, sizeof(buffer)); //leggo 
	close(fd[0]); //chiudo la maniglia di lettura
} else {
	close(fd[0]); //non mi serve la maniglia di lettura quindi la chiudo
	write(fd[1], messaggio, stlen(messaggio) + 1); //scrivo
	close(fd[1]); //chiudo la maniglia di scrittura
	wait(NULL);
}
```

#### Sincronizzazione su pipe senza nome
- `read` su pipe vuota si blocca finché non arriva un dato
- `write` su pipe piena si blocca finché non si libera spazio nel buffer
Scritture piccole sono atomiche (garantite indivisibili)

**N.B.** se una pipe non viene chiusa da entrambe le parti correttamente, il programma va in stallo (`deadlock`)

## Pipe con nome (Named Pipes / FIFO)

Al contrario di quelli senza nome, per far parlare 2 processi non imparentati essi creano un file speciale visibile nel File System. Chiunque conosca il percorso può scriverci e leggerci.

#### `mkfifo` (differenza tra `man 1 e man 3`)
- `man 1 mkfifo` comando da terminale (ex. `mkfifo mia_pipe`)
- `man 3 mkfifo` funzione in C (libreria) da usare nel codice (vedi il prototipo sotto)

```c
#include <sys/stat.h>
int mkfifo(const char *pathname, mode_t mode)
```
`return` 0 successo, -1 errore
Parametri:
- `pathname` percorso del file FIFO da creare
- `mode` permessi di creazione (soggetti alla umask)
Le pipe con nome sono strumenti di sincronizzazione manuale. Se un processo apre la pipe per scrivere, il sistema operativo metterà in pausa il programma A finché non arriverà un programma B ad aprire la stessa pipe per leggere e viceversa. 

## 19) Memoria Condivisa
Le pipe sono lente perché devono fare read e write di continuo, La memoria condivisa leva uqwesto problema mappando una zona di RAM direttamente nello spazio di indirizzamento di due processi. 
Workflow: 
1) `shm_open` - Crea/Apre l'oggetto condiviso. 
   ```c
   #include <sys/mman.h>
   #include <fcntl.h>
   int shm_open(const char *name, int oflag, mode_t mode)
   ```
   ![[Parametri shm_open.png]]
2) `ftruncate` - Imposto la dimensione
   ```c
   int ftruncate(int fd, off_t lenght)
   ```
   I parametri sono il file descriptor dell'oggetto condiviso e la dimensione desiderata (ex `sizeof(int)`)
3) `mmap` Mappa i file in memoria
   ```c
   void *mmap(void *addr, size_t lenght, int prot, int flags, int fd, off_t offset)
   ```
   - `addr` di solito null
   - `lenght` Dimensione della mappatura in byte
   - `prot` Protezione (ex `PROT_WRITE, PROT_READ` combinabili con `|`)
   - `flags` modifiche visibili agli altri processi
   - `fd` file descriptor dell'oggetto condiviso
   - `offset` offset nel file da cui iniziare la mappatura
1) Chiusura e Distruzione
   ```c
   int munmap(void *addr, size_t length);
   int shm_unlink(const char *name);
   ```
   `shm_unlink` Rimuove il nome da `/dev/shm` ma la memoria effettiva in RAM verrà distrutta dal sistema operativo solamente quando tutti i processi che avevano mappato la variabile avranno fatto la `numap`.

## 20) Semafori con Nome (POSIX)
Il problema della memoria condivisa è che due processi scrivono sulla stessa variabile contemporaneamente, i dati si corrompono, per questo servono i semafori. 
I semafori con nome si trovano in `/dev/shm` e possono essere aperti da processi non imparentati. 

#### `sem_open` Creazione
```c
#include <semaphore.h>
sem_t *open(const char *name, int oflag, mode_t mode, unsigned int value)
```
Parametri:
- `name`: Nome del semaforo
- `oflag`: Flag (`O_CREAT`)
- `mode`: Permessi
- `value`: valore iniziale (1 se usato come `mutex`)
 
#### `sem_wait e sem_post`
```c
int sem_wait(sem_t *sem) //decrementa se a 0 si blocca
int sem_post(sem_t *sem) //Incrementa, se c'erano processi bloccati ne sveglia uno
```

#### `sem_unlink` Distruzone
```c
int sem_unlink(const char *name)
```
Rimuove immediatamente il file dal system virtuale `dev/shm` impedendo che nuovi processi possano fare `sem_open` su quel nome
La struttura dati nel kernel non viene deallocata finché tutti i processi che hanno già il semaforo aperto non chiamano `sem_close`

## 21) Masks
Le mask vengono utilizzate nel caso abbiamo più variabili bool da dover salvare, e le raggruppiamo in singoli byte (fino a 8 variabili bool in questo modo)
```c
#define VELENO (1 << 0) // posizione 0
#define VOLO (1 << 1) // posizione 1
#define INVISIBILE(1 << 2) // posizione 2

unsigned char stato = 0;
```

Per operare sulle variabili appena create vado ad usare l'operatore OR
```c
stato |= VOLO;
```

## Sigmask
`sigmask` è il modo in cui applichiamo le mask ma relative ai segnali. 
Al posto di usare gli unsigned char come prima, linux usa un dato speciale chiamato `sigset_t`
È una maschera di bit un pochino più grande (64 bit vs 8bit) dove ogni interruttore corrisponde ad un segnale diverso.
Quando un interruttore è acceso, significa che quel segnale è bloccato. Se il sistema operativo prova a mandarti quel segnale, non interrompe il programma ma lo mette in coda finché no si spegne l'interruttore. 


Esistono delle variabili semplici per la gestione di questi segnali. 
- `sigempty(&maschera`: equivalente di stato = 0
- `sigfileset(&maschera)`: accende tutti gli interruttori
- `sigaddset(&maschera, SIGINT)` equivale ad accendere un segnale specifico
- `sigdelset(&maschera, SIGINT)` equivale a rimuovere un segnale specifico. 
Per applicare poi le modifiche alla maschera che abbiamo creato, utilizziamo `sigprocmask()`
`sigwaitinfo()` Viene usato solamente dopo aver bloccato la maschera con `sigprocmask()`, altrimenti non ci saranno modifiche varie. 
Passo la maschera alla funzione come parametro, quando chiamo la funzione, il programma si mette in pausa e i addormenta finché non arriva uno dei segnali indicati nella maschera. Appena ne arriva uno, il programma si sveglia e rimuove il segnale dalla coda e ricomincia. 

Si chiama con info perché è la versione investigatori. Oltre alla maschera passo anche una struttura dati chiamata `siginfo_t`. Il sistema operativo la riempie di dettagli succulenti su quello che è successo (PID processo che ha inviato il segnale, Utente, Perché, dati allegati )

## 21) Thread gestore dei Segnali 
Thread preso per gestire i segnali e le concorrenze tra vari thread. 
Quando si programma in multithreading, gestire i segnali in modo asincrono è ostico in quanto si possono usare poche funzioni thread safe come `write`.

Nel `main` prima di creare qualsiasi thread, blocco i segnali che mi interessano usando `thread_sigmask()`. Creo un thread specifico, e gli do come compito l'usare un handler (funzione asincrona). FAccio una chiamata sincrona bloccante usando sigwait(). Il thread si mette a dormire finché non arriva il segnale, quando si sveglia, lo gestisce come una riga di codice sequenziale, potendo usare le funzioni non thread safe. 
```c
#include <stdio.h>
#include <signal.h>
#include <pthread.h>

// Questa è la funzione che farà girare il nostro Thread Gestore
void* signal_manager(void* arg) {
    sigset_t *set = (sigset_t*) arg;
    int sig;
    
    printf("Security: Sto chillando e aspettando segnali...\n");
    // sigwait mette il thread in pausa finché non arriva un segnale dal set
    sigwait(set, &sig); 
    
    printf("Security: Beccato il segnale %d! Ora chiudo baracca e burattini.\n", sig);
    return NULL;
}

int main() {
    sigset_t set;
    pthread_t manager_thread;

    // 1. Prepariamo la maschera per bloccare SIGINT (CTRL+C)
    sigemptyset(&set);
    sigaddset(&set, SIGINT);
    
    // 2. Blocchiamo il segnale per il thread principale (e per tutti i futuri)
    pthread_sigmask(SIG_BLOCK, &set, NULL);
    
    // 3. Creiamo il thread gestore passandogli il set
    pthread_create(&manager_thread, NULL, signal_manager, (void*)&set);
    
    // ... qui faresti partire gli altri thread operativi ...
    
    pthread_join(manager_thread, NULL);
    return 0;
}
}
```

## 22) Segnali Standard vs Real-Time
### Standard
Sono segnali classici di UNIX come `sigint, sigkill, sigsegv`
- Non hanno accodamento, se arrivano 3 segnali ne prende solo uno (il segnale viene segnato come pending tramite una maschera di bit)
- Hanno ordine randomico, il kernel non specifica l'ordine in cui prende questi segnali 
- Nessun Payload con informazioni
### Real-Time
Definiti dallo standard POSIX, sono introdotti per migliorare i vecchi segnali. 
- Accodamento garantito: I segnali non vengono persi, vengono tutti messi in una coda del kernel e il processo li riceverà e gestirà tutti e 5
- Priorità e ordine fisso: Vengono consegnati in ordine e numero, segnale più basso ha priorità maggiore rispetto al più alto, a parità di numero, vengono presi con una coda FIFO
- Payload dei dati: Possono trasportare un carico di informazioni extra. Tramite la funzione si sistema `sigqueue()` puoi allegare al segnale un intero o un puntatore che il processo ricevente può leggere con `siginfo_t`
## 23) Eccezioni: C vs Java vs python

Un'eccezione è un evento anomalo che si verifica durante l'esecuzione del codice che interrompe il normale flusso d'esecuzione. 
Se non catturi questa eccezione spiegando al programma cosa fare in caso, l'esecuzione si ferma e il programma crasha. 

#### C
In c le eccezioni non esistono. È un linguaggio low-level e quindi non ti da costrutti per gestirle. 
- Se una funzione fallisce, ritorna un errore (spesso `-1` oppure `NULL`)
- Il programmatore deve gestire questi dati di return tramite if e condizioni impostate appunto da esso. 

#### Java
Java ha tanti modi per gestire le eccezioni, super rigido e metodico. 
- Si usa una struttura a blocchi chiamata `try-catch`. Nel blocco `try` si mette il codice rischioso, nel `catch`invece si mette il codice da eseguire nel caso ci sia un'eccezione.
- Le eccezioni sono divise in 2 tipi:
	1) Checked Exceptions: Sono le eccezioni prevedibili come errori di rete o file mancanti. Java ti obbliga a gestirle, se non vengono gestite il codice non compila. 
	2) Unchecked Exceptions (Runtime): Sono gli errori causati dalla logica del codice, la loro gestione non è obbligatoria ma il programma va in crash. 

#### python
Python gestisce le eccezioni tramite la filosofia EAFP (Easier to Ask for Forgiveness than Permission). 
- Invece di controllare prima se il file esiste, il codice prova ad aprirlo e se non c'è python lancia l'eccezione e tu poi la puoi gestire con il codice except. 
- Python usa i blocchi `try` e `except` e aggiunge il blocco `else`. Il codice dentro else gira solo se nel blocco `try` è andato tutto perfetto senza eccezioni. Al contrario di Java come abbiamo detto non esistono eccezioni Checked, nessuna è obbligatoria da catturare ma il programma andrà appunto in crash in caso di mancata gestione. 