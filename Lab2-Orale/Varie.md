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

Per risolvere il problema di usa `malloc` perché la memoria nell'heap sopravvive ala fine della funzione e rimane valida finché non si fa `free`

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
