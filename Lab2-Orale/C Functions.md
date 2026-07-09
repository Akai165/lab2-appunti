## `perror()`

Stampa un messaggio di errore su stderr seguito da una descrizione. Si basa sulla variabile globale `errno` che contiene il codice specifico di un errore. 
```c
void perror(const char *msg) -> msg:string
```

## `fscanf`()

La funzione fa la stessa cosa di `scanf` solo che aspettare un input da terminale va a prendere l'input da un documento aperto nel programma. La funzione utilizza 2 modificatori principali:
1) **`%Ns`**: Serve per leggere i primi n-1 caratteri in input
```c
fscanf(file, %Ns, buffer);
//ex
fscanf(file, %10s, buffer); //primi 9 caratteri
```

2) **`%ms`**: è un modificatore che perrmette di allocare dinamicamente la memoria in base alla lunghezza della stringa
```c
fscanf(file, %ms, &buffer); //passo l'indirizzo di memoria
//il buffer poi verrà allocato dinamicamente
free(buffer) //dobbiamo deallocare la memoria
```

## `snprintf() e asprintf()`

Allocazione di stringhe in memoria, simili alle opzioni di `fscanf()` una è dinamica l'altra statica. 
1) **`snprintf`**: Componi una stringa scrivendo al massimo N caratteri (incluso il terminatore `\0`). Se la stringa è troppo lunga viene tagliata. 
   ```c
   //ex nome = Massimiliano
   int scritti = snprintf(riassunto, 10, "Ciao %s", nome);
   //output riassunto: Ciao Mass\0
   //scritti conterrà il numero di caratteri
   ```
2) **`asprintf`**: La funzione in automatico alloca memoria in base alla lunghezza della strinca (`malloc`) e restituisce il puntatore alla stessa. 
   ```c
   asprintf(&frase_perfetta, "Oggi ho comprato %d mele e %pere", mele, pere)
   //Output Oggi ho comprato 12312 mele e 213 pere
   free(frase_perfetta)//dobbiamo deallocare la memoria
   ```

## Limitazioni di `fscanf()`

- Sensibile al formato, ex passo `%d` e poi leggo un intero da errore
- Non esiste gestione delle righe (ignora `\n`)
- Legge fino al prossimo spazio (può causare **troncamenti**)
- Non gestisce facilmente le virgole e non verifica i limiti del buffer

## `getline()`

Gestisce la limitazione di `fscanf` di non poter leggere intere righe
```c
ssize_t getline(char ** lineptr, size_t * n, FILE* stream);
//lineptr punta alla memoria dove verrà memorizzata la righa (NULL alloca dinamicamente)
//n è la dimensione del buffer, aggiornato in automatico
//stream puntatore al file da cui leggere
```

## `fscanf vs getline`

`fscanf` è ottima per leggere dati formattati ma richiede attenzione ai rischi di *buffer overflow*. `getline` è più flessibile e sicuro per leggere righe intere ma necessita di elaborazioni per estrarre i dati. 

## `strtok()`

La funzione è usata per dividere una stringa in token separati da uno o più caratteri detti *delimitatori*
```c
char* strtok(char* str, const char* delim);
//str è la stringa da dividere
//delim è la stringa di delimitatori
```
La funzione restituisce un puntatore al prossimo token o nULL quando non ci sono più token. Mette `\0` dopo ogni token nella stringa originale.

Ha anche una versione thread-safe chiamata `strtok_r`
```c
strotk_r(char* str, const char * delim, char ** saveptr);
//saveptr è un puntatore che memorizza lo stato tra le chiamate
```

## `calloc()`

È usata per allocare memoria dinamicamente. Simile a malloc ma inizializza la memoria allocata a 0. 
```c
void* calloc(size_t nitems, size_t size);
//nitems numero di elementi da allocare
//size dimenisone di ciascun elemento (sizeof(tipo))
```
Restituisce un puntatore alla memoria allocata

## `qsort()`

È una funzione di libreria per ordinare un array di elementi
```c
void qsort(void* base, size_t num, size_t size, 
			int(*compar)(const void*, const void*));
```
Parametri:
- *base* puntatore dell'array da ordinare
- *num* numero di elementi nell'array
- *size* dimensione di ciascun elemento nell'array
- *compar* funzione di confronto personalizzata
La funzione utilizza `void *`. Se il tipo non viene gestito correttamente possono verificarsi comportamenti imprevedibili. Se l'array contiene strutture la funzione `compar` deve saperli gestire correttamente. 

## `fread() e fwrite()`


Lettura e scrittura di file binari
```c
size_t fread(void* ptr, size_t size, size_t count, FILE* stream);
size_t fwrite(const void * pts, size_t size, size_t count, FILE* stream);
```
Parametri:
- *ptr* puntatore al buffer dove leggere o scrivere
- *size* dimensione di ciascun elemento (spesso usato `sizeof`)
- *count* numero di elementi
- *stream* puntatore al file aperto
Le funzioni restituiscono il numero di elementi letti o scritti. Se l'output è inferiore a count potrebbe significare la presenza di errori. 

## `fork()`

La chiamata crea un processo figlio duplicando il processo padre. Il padre deve sempre aspettare il figlio invocando un `wait()`, altrimenti esso diventerà un processo *zombie* (non terminabile correttamente dal S.O.)
```c
pit_t fork(void);
```
la funzione ha vari valori di ritorno:
- *Al padre*: PID del figlio (intero positivo)
- *Al figlio*: 0, per conoscere il PID bisogna usare `getpid()`
- *Errore*: -1 al padre, nessun figlio creato.

## `exit() e wait()`

Terminazione di un processo figlio
- `exit`: la funzione termina l'esecuzione del processo chiamante. Chiude i file aperti, esegue la pulizia e restituisce un codice di uscita al S.O. 
  ```c
void exit(int status);
  ```
- `wait`: il processo genitore può utilizzare questa funzione ( o in alternativa `waitpid`) per attendere che uno o più processi figli termino. Questo gli permette di recuperare il codice di uscita ed evitare che nascano processi zombie. 
  ```c
  pit_t wait(int *status);
  pit_t wait_pid(pit_t pid, int* status, int options);
  ```
  Parametri:
  - *pid* ID del procesos figlio da attendere
    - * > 0 il PID specfico
    - * - 1 qualsiasi figlio
    - * 0 qualsiasi figlio nello stesso gruppo di processi
- *status* puntatore dove viene memorizzato il codice di uscita
- *options* opzioni aggiuntive

## `waitpid()`

Si utilizza per fare il ``wait`` per un PID specifico
```c
#include <sys/wait.h>
pid_t waitpid(pid_t pid, int *wstatus, int options);
```
Parametri:
- `pid` -1 = qualsiasi figlio (identico a `wait`)
- `wstatus` puntatore all'intero dove verrà salvato lo stato di uscita
- `options` opzioni aggiuntive per il wait (ex. `WNOHANG` non bloccante, se il figlio non è terminato restituisce 0 senza bloccarsi). 

## `execl()`

Serve ad eseguire un determinato file
```c
int execl(const char* path, const char* arg, ..., NULL);
```
Parametri:
- *path* percorso del programma da eseguire
- *arg* lista di argomenti passati dal programma dove il primo è convenzionalmente il nome del programma
- *NULL* la lista di argomenti deve terminare con NULL per segnalare alla funzione la fine

## `atexit()`

La funzione viene usata per registrare funzioni da eseguire quando il programma termina. Molto utili per la pulizia dopo la chiusura di un file. Vengono eseguite in ordine inverso rispetto alla registrazione
```c
int atexit(void(*func)(void))
```

## `getopt()`

Funzione utilizzata per analizzare le opzioni e gli argomenti passati per riga di comando
```c
int getopt(int argc, const char* argv[], const char* opstring);
```
Parametri: 
- *argc*: numero degli argomenti passati da riga
- *argv* array di stringhe contente i parametri
- *opstring* stringa che definisce le opzioni accettate. Se al carattere segue `:` allora vuol dire che richiede un argomento
Restituisce il carattere dell'opzione trovata. -1 quando tutte le opzioni sono elaborate e ? quando trova un'opzione non valida. 

## `pthread_create() e pthread_join()`

- **Creazione thread**
  ```c
  int pthread_create(pthread *thread, const pthread_attr_t* attr, void *    (*start_routine)(void), void* arg);
  ```
  parametri:
  - *thread* è un puntatore ad un indirizzo che contiene l'ID univoco del thread. 
  - *attr* sono gli attributi del thread (ex memoria usabile). spesso si passa `NULL`
  - *start_routine* è il nome della funzione che il thread dovrà eseguire 
  - *arg* è l'argomento che passi alla funzione (spesso `NULL` oppure una struct)

- Wait del thread
  ```c
  int pthread_join(pthread_t thread, void **retval);
  ```
  parametri:
  - *thread* è l'ID del thrad che stiamo aspettando
  - *retval* è un puntatore a dove salvare il risultato che il thrad ci restituisce quando finito. 

## `signal()`

È usato per la gestione dei segnali
```C
void* signal(int signum, void* handler);
```
parametri:
- *signum* il codice del segnale da gestire
- *handler* la funzione che gestisce il segnale. In input deve prendere un intero che corrisponde al valore del segnale. 

## `sleep()`

Si usa per far aspettare in secodni il programma, magari aspettando segnali. 
```c
sleep(5) //aspetta 5 secondi
```

## `sigwait()`

La funzione è usata per sospendere il thread chiamante in attesa di uno specifico segnale. Dopo che il segnale viene ricevuto, viene rimosso dalla coda e il controllo ritorna al thread chiamante. 
```c
int sigwait(const sigset_t * set, int* sig);
```
parametri:
- *set* puntatore ad un insieme di segnali che il thread vuole ricevere
- *sig* puntatore dove verrà memorizzato il segnale ricevuto
Return `0` se corretto

## `pause()`

A differenza di `sigwait` questa funzione sospende l'esecuzione fino a che un *qualunque* segnale non arriva e lo passa al gestore. Ritorna 0 o -1 in caso di errore. Non è adatto al multithreading. 

## `sigqueue() e sigwaitinfo()`

Servono per l'invio di segnali


- Con `sigqueue` si invia segnali real time ad un thread specifico
```c
int sigqueue(pthread_t thread, int sig, const union signal value);
```
- i parametri sono:
  - *thread* ID del thread destinatario
  - *sig* codice del segnale
  - *value* dfato associato al segnale

- Con `sigwaitinfo` si attende un segnale e ricevo informazioni aggiuntive
```c
int sigwaitinto(const sigset_t * set, siginfo_t * info);
```
- i parametri sono: 
- *set* insieme dei segnali da attendere
- *info* struttura che riceve informazioni del segnale. È di tipo *siginfo_t* che contiene:
  - *si_signo* numero del segnale
  - *si_code* codice del segnale
  - *si_value* dato personalizzato associato al segnale

## `gcc` e `-Wall`

La flag `-Wall` abilità tutti i Warning principali (come variabili dichiarate e non usate. Il codice comunque compila)

## Comandi da terminale

- `cat file.txt` Stampa il contenuto a terminale
- `less file.txt` Visualizzatore interattivo
- `./programma > output.txt` Ridirige `stdout` su un file
- `./programma 2> errori.txt` Ridirige `stderr` su un file
- `./programma > output.txt 2> err.txt` Separa output ed errori in due file distinti

##  `fclose() e i Buffer

Le funzioni di libreria `fprintf` e `fwrite` non scrivono sul disco, ma in un buffer temporaneo in RAM. La scrittura avviene quando si riempie il buffer. `fclose` esegue il *flush* forzato del buffer prendendo gli ultimi byte rimasti in RAM e li scrive sul disco. Se il programma va in crash prima della funzione, il file potrebbe risultare scritto a metà. 

## `strcpy()`e `strdup`

#### **`strcpy`** serve per copiare una stringa 

```c
char *strcpy(char * dest, const char *src);
```
Parametri: 
- `return char*` puntatore a `dest`
- `dest` buffer di destinazione (deve essere già allocato)
- `src`stringa sorgente da copiare
la funzione presuppone che dest sia grande abbastanza. Se `src` è lunga 100 e `dest` ha spazio per 10 da *Buffer Overflow*

#### **`strdup`** serve per duplicare una stringa

```c
char *strdup(const cahr *s);
```
Parametri: 
- `return char *` puntatore alla nuova copia (allocata con `malloc`). `NULL` in errore. 
- `s` stringa da duplicare

Visto che la funzione chiama malloc anche se di nascosco, il programmatore è obbligato a chiamare ´free()´ sul puntatore restituito per evitare memory leak. 

## `strcmp` 

Serve per comparare 2 stringhe
```c
int strcmp(const char *s1, const char *s2);
```
Possibili output:
- 0 : le stringhe sono identiche
- < 0 : s1 viene prima di s2 (alfabetico)
- > 0 : s2 viene prima di s1 (alfabetico

## Spostamento cursore

```c
#include <stdio.h>
int fseek(FILE *stream, long offset, int whence);
long ftell(FILE *stream);
```

#### `fseek()` - spostamento
- `return int` 0 successo -1 errore. 
- `stream` il file aperto
- `offset` di quanti byte spostarsi (può essere negativo)
- `whence` da dove partire a contare:
	- `SEEK_SET` Inizio file
	- `SEEK_CUR` Posizione corrente
	- `SEEK_END` Dalla fine del file. 

#### `ftell()` - dove mi trovo
Restituisce la posizione esatta in byte rispetto all'inizio del file. 

**N.B.** per calcolare la dimensione di un file possiamo usare `fseek`
```c
fseek(file, 0, SEEK_END);
long dimensione = ftell(file);
fseek(file, 0, SEEK_SET);
```
