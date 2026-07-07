# Guida Completa ai Thread POSIX in C

> Basata sui file della cartella [06threads](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads) e [07condvars](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars) del corso di Laboratorio 2B.

---

## Indice

1. [Cos'è un Thread](#1-cosè-un-thread)
2. [Thread vs Processi](#2-thread-vs-processi)
3. [L'API POSIX Threads (pthreads)](#3-lapi-posix-threads-pthreads)
4. [Le funzioni wrapper: xerrori.h / xerrori.c](#4-le-funzioni-wrapper-xerrorih--xerroric)
5. [Creazione e Join di Thread](#5-creazione-e-join-di-thread)
6. [Passaggio dei parametri ai Thread](#6-passaggio-dei-parametri-ai-thread)
7. [Problemi di concorrenza: Race Condition](#7-problemi-di-concorrenza-race-condition)
8. [Mutex (Mutual Exclusion)](#8-mutex-mutual-exclusion)
9. [Semafori POSIX](#9-semafori-posix)
10. [Condition Variables](#10-condition-variables)
11. [Pattern di progettazione con Thread](#11-pattern-di-progettazione-con-thread)
12. [Analisi dettagliata di ogni file](#12-analisi-dettagliata-di-ogni-file)
13. [Compilazione: il Makefile](#13-compilazione-il-makefile)
14. [Riepilogo delle funzioni chiave](#14-riepilogo-delle-funzioni-chiave)
15. [Errori comuni e come evitarli](#15-errori-comuni-e-come-evitarli)
16. [Checklist per il progetto](#16-checklist-per-il-progetto)

---

## 1. Cos'è un Thread

### Definizione

Un **thread** (o *thread di esecuzione*) è la più piccola unità di esecuzione schedulabile dal sistema operativo. Un singolo processo può contenere più thread che condividono lo stesso spazio di indirizzamento (memoria), ma ciascuno ha il proprio:

- **Stack** (variabili locali, parametri delle funzioni, indirizzo di ritorno)
- **Program Counter** (prossima istruzione da eseguire)
- **Registri del processore**

### Cosa condividono i thread di uno stesso processo

| Condiviso tra thread | Privato per ogni thread |
|---|---|
| Spazio di indirizzamento (heap) | Stack |
| Variabili globali | Program Counter |
| File descriptor aperti | Registri CPU |
| Codice del programma (.text) | Variabili locali |
| Segmento dati (.data, .bss) | Stato di esecuzione |

### Perché usare i thread?

1. **Parallelismo reale**: su una CPU multi-core, più thread possono eseguire istruzioni *contemporaneamente* su core diversi
2. **Prestazioni**: suddividere un lavoro pesante tra $t$ thread su $t$ core riduce il tempo ideale a $\frac{1}{t}$ del tempo sequenziale
3. **Reattività**: un thread può gestire l'I/O mentre un altro esegue calcoli
4. **Condivisione naturale della memoria**: i thread condividono l'heap del processo — non serve IPC (Inter-Process Communication)

### Il concetto visivo

```
┌────────────────────────────────────────────┐
│                 PROCESSO                    │
│                                            │
│  Memoria condivisa (heap, globali, codice) │
│                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │ Thread 0 │ │ Thread 1 │ │ Thread 2 │   │
│  │ (main)   │ │          │ │          │   │
│  │ stack    │ │ stack    │ │ stack    │   │
│  │ PC       │ │ PC       │ │ PC       │   │
│  │ registri │ │ registri │ │ registri │   │
│  └──────────┘ └──────────┘ └──────────┘   │
└────────────────────────────────────────────┘
```

---

## 2. Thread vs Processi

| Caratteristica | Processo | Thread |
|---|---|---|
| Spazio di memoria | Separato (copia) | Condiviso |
| Creazione | Costosa (`fork`) | Leggera (`pthread_create`) |
| Comunicazione | IPC (pipe, socket, shm) | Variabili condivise |
| Crash di uno | Non influenza gli altri | Può far crashare l'intero processo |
| Sincronizzazione | Meno necessaria | Essenziale (mutex, semafori) |

> [!IMPORTANT]
> La condivisione della memoria è sia il **vantaggio principale** che la **fonte principale di problemi** dei thread. Senza una corretta sincronizzazione, due thread che modificano la stessa variabile causano comportamenti imprevedibili (*race condition*).

---

## 3. L'API POSIX Threads (pthreads)

La libreria **pthreads** (POSIX Threads) è lo standard per la programmazione multithread in C su sistemi Unix/Linux. Si include con:

```c
#include <pthread.h>     // thread, mutex, condition variables
#include <semaphore.h>   // semafori POSIX
```

E si compila con il flag `-pthread`:

```bash
gcc -pthread -o programma programma.c
```

### Le funzioni fondamentali

| Funzione | Descrizione |
|---|---|
| `pthread_create()` | Crea un nuovo thread |
| `pthread_join()` | Attende la terminazione di un thread |
| `pthread_exit()` | Termina il thread corrente |
| `pthread_mutex_lock()` | Acquisisce un mutex |
| `pthread_mutex_unlock()` | Rilascia un mutex |
| `sem_init()` | Inizializza un semaforo |
| `sem_wait()` | Decrementa un semaforo (si blocca se è 0) |
| `sem_post()` | Incrementa un semaforo |
| `pthread_cond_wait()` | Si blocca su una condition variable |
| `pthread_cond_signal()` | Sveglia un thread in attesa su una condition variable |
| `pthread_cond_broadcast()` | Sveglia tutti i thread in attesa su una condition variable |

---

## 4. Le funzioni wrapper: xerrori.h / xerrori.c

Nei file del corso, le funzioni pthreads **non vengono usate direttamente**, ma attraverso dei **wrapper** definiti in [xerrori.h](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/xerrori.h) e [xerrori.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/xerrori.c).

### Perché i wrapper?

Le funzioni POSIX restituiscono un codice d'errore che **bisogna sempre controllare**. I wrapper automatizzano questo controllo e in caso di errore stampano un messaggio che include **file e riga** del chiamante, poi terminano.

### Tabella di corrispondenza

| Funzione POSIX | Wrapper | Parametri extra |
|---|---|---|
| `pthread_create(...)` | `xpthread_create(..., __LINE__, __FILE__)` | riga e file |
| `pthread_join(...)` | `xpthread_join(..., __LINE__, __FILE__)` | riga e file |
| `pthread_mutex_lock(m)` | `xpthread_mutex_lock(m, __LINE__, __FILE__)` | riga e file |
| `pthread_mutex_unlock(m)` | `xpthread_mutex_unlock(m, __LINE__, __FILE__)` | riga e file |
| `sem_init(s, p, v)` | `xsem_init(s, p, v, __LINE__, __FILE__)` | riga e file |
| `sem_wait(s)` | `xsem_wait(s, __LINE__, __FILE__)` | riga e file |
| `sem_post(s)` | `xsem_post(s, __LINE__, __FILE__)` | riga e file |
| `sem_destroy(s)` | `xsem_destroy(s, __LINE__, __FILE__)` | riga e file |
| `pthread_cond_wait(c, m)` | `xpthread_cond_wait(c, m, __LINE__, __FILE__)` | riga e file |
| `pthread_cond_signal(c)` | `xpthread_cond_signal(c, __LINE__, __FILE__)` | riga e file |
| `pthread_cond_broadcast(c)` | `xpthread_cond_broadcast(c, __LINE__, __FILE__)` | riga e file |

### Esempio: cosa fa internamente un wrapper

```c
// Da xerrori.c — wrapper per pthread_create
void xpthread_create(pthread_t *thread, const pthread_attr_t *attr,
                     void *(*start_routine)(void *), void *arg,
                     int linea, const char *file) {
  int e = pthread_create(thread, attr, start_routine, arg);
  if (e != 0) {
    fprintf(stderr, "== %d == Errore pthread_create (%s:%d): %s\n",
            getpid(), file, linea, strerror(e));
    pthread_exit(NULL);
  }
}
```

Il pattern è sempre lo stesso:
1. Chiama la funzione POSIX reale
2. Se il valore di ritorno indica errore, stampa un messaggio **con file e riga**
3. Termina il thread (o il programma)

### La funzione `termina()`

```c
void termina(const char *messaggio) {
  if (errno != 0) perror(messaggio);   // errore di sistema → usa perror
  else fprintf(stderr, "%s\n", messaggio);  // errore generico
  exit(1);
}
```

Usata in tutto il codice per gestire errori fatali (es. `malloc` fallita, file non aperto).

> [!TIP]
> Per il tuo progetto, copia i file `xerrori.h` e `xerrori.c` e usa **sempre** i wrapper `x...()` al posto delle funzioni POSIX dirette. Questo ti farà risparmiare ore di debug.

---

## 5. Creazione e Join di Thread

### `pthread_create` — Creare un thread

```c
int pthread_create(pthread_t *thread,           // puntatore alla variabile thread
                   const pthread_attr_t *attr,   // attributi (NULL = default)
                   void *(*start_routine)(void *), // funzione da eseguire
                   void *arg);                   // argomento da passare
```

- `thread`: variabile di tipo `pthread_t` che riceve l'identificatore del thread
- `attr`: attributi del thread (quasi sempre `NULL` = valori di default)
- `start_routine`: puntatore a una funzione con firma `void *funzione(void *arg)` — è il "corpo" del thread
- `arg`: un puntatore `void *` che viene passato alla funzione. Tipicamente è un puntatore a una struct

### `pthread_join` — Attendere un thread

```c
int pthread_join(pthread_t thread, void **retval);
```

- `thread`: il thread da attendere
- `retval`: puntatore dove salvare il valore di ritorno del thread (spesso `NULL`)

La `pthread_join` è **bloccante**: il thread chiamante si ferma finché il thread specificato non termina. Questo è fondamentale per:
1. Assicurarsi che il lavoro del thread sia completato
2. Raccogliere i risultati

### `pthread_exit` — Terminare un thread

```c
void pthread_exit(void *retval);
```

Termina il thread corrente. Il valore `retval` può essere recuperato tramite `pthread_join`. Nei file del corso viene tipicamente chiamato con `pthread_exit(NULL)`.

### Schema base: creazione e join

```c
// 1. Definire la funzione che il thread eseguirà
void *funzione_thread(void *arg) {
    // ... fai qualcosa ...
    pthread_exit(NULL);
}

int main() {
    pthread_t t;
    
    // 2. Creare il thread
    xpthread_create(&t, NULL, funzione_thread, argomento, __LINE__, __FILE__);
    
    // 3. Attendere la terminazione
    xpthread_join(t, NULL, __LINE__, __FILE__);
    
    return 0;
}
```

### Schema con più thread

Questo è il pattern usato in quasi tutti i file del corso:

```c
int t = 4; // numero di thread
pthread_t th[t];   // array di thread
dati d[t];         // array di struct con i parametri

// Creazione
for (int i = 0; i < t; i++) {
    // inizializza d[i] con i parametri del thread i
    xpthread_create(&th[i], NULL, tbody, &d[i], __LINE__, __FILE__);
}

// Join e raccolta risultati
for (int i = 0; i < t; i++) {
    xpthread_join(th[i], NULL, __LINE__, __FILE__);
    // usa d[i] per leggere i risultati
}
```

> [!WARNING]
> Il `pthread_join` è **obbligatorio** per ogni thread creato (a meno che non sia *detached*). Se il main termina prima che i thread abbiano finito, i thread vengono uccisi. Se non fai join, puoi avere memory leak delle risorse del thread.

---

## 6. Passaggio dei parametri ai Thread

### Il problema

La funzione thread ha firma `void *tbody(void *arg)` — accetta un **unico** parametro `void *`. Come passare più dati?

### La soluzione: struct

Si definisce una **struct** contenente tutti i parametri necessari (input e output), e si passa il puntatore alla struct.

Esempio da [contaprimi.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi.c):

```c
// Struct con parametri di input E output
typedef struct {
  int start;  // INPUT: inizio range
  int end;    // INPUT: fine range
  int count;  // OUTPUT: numero primi trovati
} dati;

void *tbody(void *arg) {
  dati *a = (dati *)arg;   // cast da void* a dati*
  a->count = 0;
  for (int i = a->start; i < a->end; i++)
    if (primo(i)) a->count++;
  pthread_exit(NULL);
}
```

Nel main:

```c
dati d[t];  // un elemento per ogni thread

for (int i = 0; i < t; i++) {
    d[i].start = 2 + ((long)i * (n - 1)) / t;       // calcola inizio
    d[i].end   = 2 + ((long)(i + 1) * (n - 1)) / t; // calcola fine
    xpthread_create(&th[i], NULL, tbody, &d[i], __LINE__, __FILE__);
}

// Dopo il join, leggo i risultati
for (int i = 0; i < t; i++) {
    xpthread_join(th[i], NULL, __LINE__, __FILE__);
    tot += d[i].count;  // il thread ha scritto il risultato nella struct
}
```

### Divisione equa del lavoro

La formula usata per dividere l'intervallo `[2, N]` tra `t` thread è:

$$\text{start}_i = 2 + \left\lfloor \frac{i \cdot (N-1)}{t} \right\rfloor, \quad \text{end}_i = 2 + \left\lfloor \frac{(i+1) \cdot (N-1)}{t} \right\rfloor$$

Il cast a `(long)` è necessario per evitare overflow nel calcolo intermedio quando $N$ è grande.

> [!NOTE]
> L'array `d[]` deve rimanere **in vita** finché i thread lo usano. Per questo viene dichiarato nel `main` (sullo stack del main) e non dentro un blocco che potrebbe terminare prima dei thread.

---

## 7. Problemi di concorrenza: Race Condition

### Cos'è una Race Condition

Una **race condition** (condizione di gara) si verifica quando:
1. Due o più thread accedono alla **stessa risorsa condivisa**
2. Almeno uno dei thread **modifica** la risorsa
3. L'accesso **non è sincronizzato**

Il risultato dipende dall'ordine (non deterministico) in cui i thread vengono schedulati dal sistema operativo.

### Esempio pratico: il problema

Immagina due thread che incrementano una variabile condivisa `contatore`:

```c
int contatore = 0;  // variabile globale condivisa

void *incrementa(void *arg) {
    for (int i = 0; i < 1000000; i++)
        contatore++;  // NON è atomico!
    pthread_exit(NULL);
}
```

L'operazione `contatore++` sembra semplice, ma in assembler è composta da **3 istruzioni**:

```
LOAD  contatore → registro    # leggi il valore dalla memoria
ADD   1 al registro           # incrementa nel registro
STORE registro → contatore    # scrivi il risultato in memoria
```

Se due thread eseguono queste istruzioni in modo sovrapposto:

```
Thread A                Thread B
────────────────        ────────────────
LOAD contatore (=5)     
                        LOAD contatore (=5)
ADD 1 → 6              
                        ADD 1 → 6
STORE 6                 
                        STORE 6  ← ERRORE! Dovrebbe essere 7
```

Il risultato è **6 invece di 7**: un incremento è andato perso.

### Sezione Critica

Una **sezione critica** è una porzione di codice che accede a una risorsa condivisa e che deve essere eseguita da **un solo thread alla volta**. Per proteggere una sezione critica si usano **mutex** o **semafori**.

---

## 8. Mutex (Mutual Exclusion)

### Cos'è un Mutex

Un **mutex** è un meccanismo di sincronizzazione che garantisce che **al più un thread alla volta** possa eseguire una sezione critica. Funziona come un lucchetto:

- `lock`: prendi il lucchetto (se è già preso, **attendi**)
- `unlock`: rilascia il lucchetto

### Dichiarazione e inizializzazione

```c
// Metodo 1: inizializzazione statica (per variabili globali)
pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;

// Metodo 2: inizializzazione dinamica
pthread_mutex_t mu;
pthread_mutex_init(&mu, NULL);   // NULL = attributi di default
// ... uso ...
pthread_mutex_destroy(&mu);      // pulizia
```

### Uso: lock e unlock

```c
xpthread_mutex_lock(&mu, __LINE__, __FILE__);
// --- INIZIO SEZIONE CRITICA ---
// qui un solo thread alla volta può eseguire
variabile_condivisa += 1;
// --- FINE SEZIONE CRITICA ---
xpthread_mutex_unlock(&mu, __LINE__, __FILE__);
```

### Esempio concreto: contaprimi_det.c

In [contaprimi_det.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi_det.c), un contatore globale `prossimo_blocco` viene usato da tutti i thread per prendere il prossimo blocco di lavoro. Senza mutex, due thread potrebbero prendere lo stesso blocco!

```c
int prossimo_blocco = 0;  // variabile condivisa
pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;

void *tbody(void *arg) {
    dati *a = (dati *)arg;
    a->count = 0;
    int blocco;
    do {
        // --- SEZIONE CRITICA: prendi il prossimo blocco ---
        xpthread_mutex_lock(&mu, __LINE__, __FILE__);
        blocco = prossimo_blocco;
        prossimo_blocco += 1;
        xpthread_mutex_unlock(&mu, __LINE__, __FILE__);
        // --- FINE SEZIONE CRITICA ---
        
        if (blocco >= Num_blocchi) break;
        
        // ... calcola i primi nel blocco (fuori dalla sezione critica!) ...
    } while (true);
    pthread_exit(NULL);
}
```

> [!IMPORTANT]
> **Regola d'oro**: la sezione critica deve essere il più **breve possibile**. Non inserire operazioni costose (come il calcolo dei primi) dentro il lock — altrimenti i thread si bloccano a vicenda e perdi il vantaggio del parallelismo.

### Visualizzazione del funzionamento del Mutex

```
Thread 0              Thread 1              Thread 2
────────              ────────              ────────
lock(mu) ✓
  blocco = 0
  prossimo = 1
unlock(mu)
                      lock(mu) ✓
  [calcola primi       blocco = 1
   nel blocco 0]       prossimo = 2
                      unlock(mu)
                                            lock(mu) ✓
                      [calcola primi          blocco = 2
                       nel blocco 1]          prossimo = 3
                                            unlock(mu)
                                            [calcola primi
                                             nel blocco 2]
```

---

## 9. Semafori POSIX

### Cos'è un Semaforo

Un **semaforo** è una variabile intera non negativa con due operazioni atomiche:

| Operazione | Effetto |
|---|---|
| `sem_wait(s)` (P) | Se $s > 0$, decrementa $s$. Se $s = 0$, **blocca** il thread finché $s$ diventa $> 0$ |
| `sem_post(s)` (V) | Incrementa $s$ di 1. Se c'è un thread bloccato, lo **sveglia** |

### Semaforo vs Mutex

| Caratteristica | Mutex | Semaforo |
|---|---|---|
| Valori possibili | 0 o 1 (bloccato/libero) | 0, 1, 2, 3, ... (qualsiasi intero $\geq 0$) |
| Chi può rilasciare | Solo chi ha fatto lock | Qualsiasi thread |
| Uso tipico | Proteggere sezione critica | Sincronizzazione, ordinamento, conteggio risorse |

Un semaforo inizializzato a **1** si comporta come un mutex. Un semaforo inizializzato a **0** serve per la **sincronizzazione** (un thread aspetta che un altro segnali un evento).

### API dei semafori

```c
#include <semaphore.h>

sem_t sem;                              // dichiarazione
sem_init(&sem, 0, valore_iniziale);     // inizializzazione (0 = condiviso tra thread)
sem_wait(&sem);                         // P: decrementa o blocca
sem_post(&sem);                         // V: incrementa e sveglia
sem_destroy(&sem);                      // pulizia
```

### Uso come Mutex: tabella_primi.c

In [tabella_primi.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/tabella_primi.c), un semaforo inizializzato a 1 protegge l'accesso a un array condiviso:

```c
int *Tabella;       // array condiviso
int Tabella_size;   // indice di inserimento condiviso
sem_t Tsem;         // semaforo usato come mutex

// Nel main:
xsem_init(&Tsem, 0, 1, __LINE__, __FILE__);  // valore iniziale = 1

// Nel thread:
void *tbody(void *arg) {
    dati *a = (dati *)arg;
    for (int i = a->start; i < a->end; i++)
        if (primo(i)) {
            xsem_wait(&Tsem, __LINE__, __FILE__);   // entra nella sezione critica
            Tabella[Tabella_size++] = i;             // inserisci il primo
            xsem_post(&Tsem, __LINE__, __FILE__);   // esci dalla sezione critica
        }
    pthread_exit(NULL);
}
```

> [!NOTE]
> I primi nella tabella **non saranno ordinati** perché l'ordine di inserimento dipende dallo scheduling dei thread. Questo è accettabile se ci interessa solo il conteggio o l'insieme dei primi, non il loro ordine.

### Uso per la Sincronizzazione: primi_file.c

In [primi_file.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/primi_file.c), i semafori vengono usati per garantire che i thread scrivano su file **nell'ordine corretto** (thread 0, poi thread 1, poi thread 2, ...).

Il meccanismo è una **catena di semafori**:

```
sem_inizio (=1)    sem[0] (=0)    sem[1] (=0)    sem[2] (=0)
      │                │              │              │
      ▼                ▼              ▼              ▼
   Thread 0         Thread 1       Thread 2       Thread 3
   aspetta su       aspetta su     aspetta su     aspetta su
   sem_inizio       sem[0]         sem[1]         sem[2]
   poi post su      poi post su    poi post su    poi post su
   sem[0]           sem[1]         sem[2]         sem[3]
```

```c
// Inizializzazione nel main
sem_t sem[t];
for (int i = 0; i < t; i++)
    xsem_init(sem + i, 0, 0, __LINE__, __FILE__);  // tutti a 0
sem_t sem_inizio;
xsem_init(&sem_inizio, 0, 1, __LINE__, __FILE__);  // il primo è a 1

// Assegnazione parametri
d[i].sem_precedente = (i == 0) ? &sem_inizio : sem + (i - 1);
d[i].sem_mio = sem + i;

// Nel thread
void *tbody(void *arg) {
    dati *a = (dati *)arg;
    
    // 1. Calcola i primi (in parallelo — nessun lock necessario!)
    int *tmp = malloc((a->end - a->start) * sizeof(int));
    int count = 0;
    for (int i = a->start; i < a->end; i++)
        if (primo(i)) tmp[count++] = i;
    
    // 2. Aspetta il turno per scrivere
    xsem_wait(a->sem_precedente, __LINE__, __FILE__);
    
    // 3. Scrivi su file
    for (int i = 0; i < count; i++)
        fprintf(a->f, "%d\n", tmp[i]);
    
    // 4. Segnala al thread successivo
    xsem_post(a->sem_mio, __LINE__, __FILE__);
    
    free(tmp);
    pthread_exit(NULL);
}
```

### Visualizzazione della catena di semafori

```
Tempo →

Thread 0: [===calcolo===] wait(sem_inizio)✓ [scrivi] post(sem[0])
Thread 1: [=======calcolo=======] wait(sem[0])···✓ [scrivi] post(sem[1])
Thread 2: [===calcolo===] wait(sem[1])·········✓ [scrivi] post(sem[2])

Legenda:
  [===] = calcolo in parallelo
  ···   = in attesa (bloccato su sem_wait)
  ✓     = semaforo sbloccato
```

> [!TIP]
> Questo pattern è potentissimo: i thread calcolano **in parallelo** ma scrivono **in ordine sequenziale**. Si ottiene il meglio di entrambi i mondi: velocità del calcolo parallelo + ordine corretto dell'output.

### Pulizia dei semafori

Ogni semaforo creato con `sem_init` va distrutto con `sem_destroy`:

```c
xsem_destroy(&sem_inizio, __LINE__, __FILE__);
for (int i = 0; i < t; i++)
    xsem_destroy(sem + i, __LINE__, __FILE__);
```

---

## 10. Condition Variables

Le **condition variables** sono un meccanismo di sincronizzazione più potente dei semafori, usate nella cartella [07condvars](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars). Vengono spiegate qui perché completano il quadro della programmazione multithread.

### Cos'è una Condition Variable

Una condition variable permette a un thread di **addormentarsi** finché una certa condizione non diventa vera, con un altro thread che lo **sveglia** quando la condizione cambia.

Viene **sempre usata insieme a un mutex**.

### API

```c
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;  // oppure pthread_cond_init()

// Attendi: rilascia il mutex, si addormenta, quando svegliato riacquisisce il mutex
pthread_cond_wait(&cond, &mutex);

// Sveglia UN thread in attesa
pthread_cond_signal(&cond);

// Sveglia TUTTI i thread in attesa
pthread_cond_broadcast(&cond);

// Pulizia
pthread_cond_destroy(&cond);
```

### Il pattern fondamentale

```c
// Thread che ASPETTA una condizione
xpthread_mutex_lock(&mutex, __LINE__, __FILE__);
while (!condizione_soddisfatta) {  // SEMPRE un while, MAI un if!
    xpthread_cond_wait(&cond, &mutex, __LINE__, __FILE__);
}
// ... usa la risorsa ...
xpthread_mutex_unlock(&mutex, __LINE__, __FILE__);

// Thread che SEGNALA la condizione
xpthread_mutex_lock(&mutex, __LINE__, __FILE__);
// ... modifica lo stato ...
condizione_soddisfatta = true;
xpthread_cond_signal(&cond, __LINE__, __FILE__);  // sveglia chi aspetta
xpthread_mutex_unlock(&mutex, __LINE__, __FILE__);
```

> [!CAUTION]
> Si usa **`while`** e non **`if`** perché un thread può essere svegliato **spuriamente** (senza che la condizione sia vera) o perché un altro thread ha già consumato la risorsa nel frattempo. Il `while` rende il codice robusto contro questi casi.

### Esempio: Produttore/Consumatore con buffer circolare

Questo è il pattern classico da [prodcons.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars/prodcons.c):

```c
#define Buf_size 10

typedef struct {
  int buffer[Buf_size];   // buffer circolare
  int cindex;             // indice di inserimento
  int pindex;             // indice di lettura
  pthread_mutex_t mutex;
  pthread_cond_t non_pieno;   // "il buffer non è pieno"
  pthread_cond_t non_vuoto;   // "il buffer non è vuoto"
  int num_el;             // elementi attualmente nel buffer
} buffer_pc;
```

**Produttore** — inserisce dati nel buffer:

```c
void *prod_body(void *arg) {
    buffer_pc *b = (buffer_pc *)arg;
    for (int i = 0; i < Num_elementi; i++) {
        int dato = rand() % 1000;
        
        xpthread_mutex_lock(&b->mutex, __LINE__, __FILE__);
        while (b->num_el == Buf_size)  // buffer pieno? aspetta
            xpthread_cond_wait(&b->non_pieno, &b->mutex, __LINE__, __FILE__);
        
        b->buffer[b->cindex % Buf_size] = dato;
        b->cindex += 1;
        b->num_el += 1;
        
        xpthread_cond_signal(&b->non_vuoto, __LINE__, __FILE__);  // sveglia consumatore
        xpthread_mutex_unlock(&b->mutex, __LINE__, __FILE__);
    }
    return NULL;
}
```

**Consumatore** — preleva dati dal buffer:

```c
void *cons_body(void *arg) {
    buffer_pc *b = (buffer_pc *)arg;
    for (int i = 0; i < Num_elementi; i++) {
        xpthread_mutex_lock(&b->mutex, __LINE__, __FILE__);
        while (b->num_el == 0)  // buffer vuoto? aspetta
            xpthread_cond_wait(&b->non_vuoto, &b->mutex, __LINE__, __FILE__);
        
        int dato = b->buffer[b->pindex % Buf_size];
        b->pindex += 1;
        b->num_el -= 1;
        
        xpthread_cond_signal(&b->non_pieno, __LINE__, __FILE__);  // sveglia produttore
        xpthread_mutex_unlock(&b->mutex, __LINE__, __FILE__);
        
        printf("Consumato: %d\n", dato);
    }
    return NULL;
}
```

### Visualizzazione del buffer circolare

```
Buffer (Buf_size = 5):

     pindex         cindex
       ↓              ↓
    ┌─────┬─────┬─────┬─────┬─────┐
    │ 42  │ 17  │ 88  │     │     │
    └─────┴─────┴─────┴─────┴─────┘
      [0]   [1]   [2]   [3]   [4]

    num_el = 3 (elementi nel buffer)
    
    Produttore inserisce in buffer[cindex % Buf_size], poi cindex++
    Consumatore preleva da buffer[pindex % Buf_size], poi pindex++
```

### Esempio: Lettori/Scrittori

Il file [lettori_scrittori.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars/lettori_scrittori.c) implementa il classico problema dove:
- **Più lettori** possono leggere contemporaneamente
- **Un solo scrittore** alla volta può scrivere
- Gli scrittori hanno precedenza per evitare la *starvation*

```c
void read_lock(dati_condivisi *d) {
    xpthread_mutex_lock(&d->m, __LINE__, __FILE__);
    while (d->scrittore || d->scrittori_attesa > 0) {
        d->lettori_attesa++;
        xpthread_cond_wait(&d->cond_lettori, &d->m, __LINE__, __FILE__);
        d->lettori_attesa--;
    }
    d->num_lettori++;
    xpthread_mutex_unlock(&d->m, __LINE__, __FILE__);
}

void write_lock(dati_condivisi *d) {
    xpthread_mutex_lock(&d->m, __LINE__, __FILE__);
    while (d->scrittore || d->num_lettori > 0) {
        d->scrittori_attesa++;
        xpthread_cond_wait(&d->cond_scrittori, &d->m, __LINE__, __FILE__);
        d->scrittori_attesa--;
    }
    d->scrittore = true;
    xpthread_mutex_unlock(&d->m, __LINE__, __FILE__);
}
```

---

## 11. Pattern di progettazione con Thread

Dai file del corso emergono diversi **pattern** riutilizzabili. Eccoli in ordine di complessità.

### Pattern 1: Divisione statica del lavoro

**File**: [contaprimi.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi.c)

Ogni thread riceve una porzione fissa del lavoro totale. Nessuna sincronizzazione durante il calcolo.

```
Main:  [dividi lavoro] → crea thread → join → [raccogli risultati]
                              ↓
Thread 0: [calcola su range 0]     risultato in d[0].count
Thread 1: [calcola su range 1]     risultato in d[1].count
Thread 2: [calcola su range 2]     risultato in d[2].count
```

**Pro**: Semplicissimo, nessun overhead di sincronizzazione.
**Contro**: Se un range ha molto più lavoro degli altri (*sbilanciamento*), alcuni thread finiscono prima e restano inattivi.

### Pattern 2: Bag of Tasks (pool di compiti dinamico)

**File**: [contaprimi_det.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi_det.c)

Il lavoro è diviso in molti piccoli blocchi. Ogni thread prende il prossimo blocco disponibile usando un contatore protetto da mutex.

```
              ┌──────────────────────────┐
              │ prossimo_blocco (mutex)  │
              └──────────────────────────┘
                 ↑       ↑       ↑
Thread 0: prendi blocco → calcola → prendi blocco → calcola → ...
Thread 1: prendi blocco → calcola → prendi blocco → calcola → ...
Thread 2: prendi blocco → calcola → prendi blocco → calcola → ...
```

**Pro**: Il carico si bilancia automaticamente — un thread che finisce prima prende più blocchi.
**Contro**: Overhead del lock/unlock ad ogni blocco (minimizzabile con blocchi abbastanza grandi).

### Pattern 3: Divide and Conquer parallelo

**File**: [pmergesort.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/pmergesort.c)

L'algoritmo si divide ricorsivamente: ad ogni livello, la metà sinistra viene delegata a un nuovo thread, la metà destra viene risolta dal thread corrente.

```
                    [array intero]
                    livello = 2
                   /              \
           Thread nuovo        Thread corrente
           [metà sinistra]     [metà destra]
           livello = 1         livello = 1
           /        \          /        \
       Thread    Corrente  Thread    Corrente
       livello=0 livello=0 livello=0 livello=0
       (seq.)    (seq.)    (seq.)    (seq.)
```

Il parametro `livello` controlla la profondità di parallelismo: con livello $k$, si creano al massimo $2^k$ thread.

### Pattern 4: Scrittori sequenziali con catena di semafori

**File**: [primi_file.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/primi_file.c)

I thread calcolano in parallelo ma scrivono in sequenza grazie a una catena di semafori.

### Pattern 5: File separati per thread

**File**: [primi_files.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/primi_files.c)

Ogni thread scrive su un file separato → nessun conflitto → nessuna sincronizzazione necessaria. I file vengono poi combinati dal main.

```
Thread 0 → primi0.txt
Thread 1 → primi1.txt       →  main: concatena → primi.txt
Thread 2 → primi2.txt
```

**Pro**: Nessun overhead di sincronizzazione per la scrittura.
**Contro**: Serve spazio disco per i file temporanei + overhead di combinazione.

### Pattern 6: Produttore/Consumatore

**File**: [prodcons.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars/prodcons.c), [consumatori.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars/consumatori.c)

Un buffer circolare di dimensione limitata con condition variables per la sincronizzazione.

### Pattern 7: Lettori/Scrittori

**File**: [lettori_scrittori.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/07condvars/lettori_scrittori.c)

Accesso concorrente a una risorsa: più lettori simultanei, un solo scrittore alla volta.

---

## 12. Analisi dettagliata di ogni file

### 12.1 contaprimi.c — Il più semplice

[contaprimi.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi.c)

**Scopo**: Conta i numeri primi in $[2, N]$ usando $t$ thread in parallelo.

**Flusso**:
1. Divide l'intervallo $[2, N]$ in $t$ sotto-intervalli
2. Crea $t$ thread, ciascuno conta i primi nel suo sotto-intervallo
3. Il main aspetta tutti i thread e somma i conteggi

**Sincronizzazione**: Nessuna! Ogni thread lavora su dati indipendenti e scrive il risultato nella propria cella di `d[i].count`.

**Concetti chiave**: `pthread_create`, `pthread_join`, passaggio parametri con struct, divisione del lavoro.

---

### 12.2 contaprimi_det.c — Bilanciamento del carico

[contaprimi_det.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/contaprimi_det.c)

**Scopo**: Come `contaprimi.c`, ma con un meccanismo che bilancia automaticamente il carico.

**Problema risolto**: Con la divisione statica, i thread che hanno range con numeri grandi impiegano di più (il test di primalità è $O(\sqrt{n})$). Con il bag-of-tasks, chi finisce prima prende altro lavoro.

**Sincronizzazione**: Mutex su `prossimo_blocco` — un solo thread alla volta può prendere un blocco.

**Parametri aggiuntivi**: `dim_blocco` — la dimensione di ogni blocco. Blocchi troppo piccoli = troppo overhead di lock. Blocchi troppo grandi = poco bilanciamento.

**Struttura dati**: Un array di interi `a[]` contenente i numeri da 2 a $N$, diviso in blocchi di dimensione `dim`. L'array ha dimensione multipla di `dim` (eventuali zeri in coda, che non sono primi).

---

### 12.3 tabella_primi.c — Array condiviso con semaforo

[tabella_primi.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/tabella_primi.c)

**Scopo**: Come `contaprimi.c`, ma oltre a contare i primi, li salva in un array condiviso.

**Sincronizzazione**: Un semaforo (inizializzato a 1) usato come mutex per proteggere l'accesso all'array `Tabella[]` e all'indice `Tabella_size`.

**Nota**: I primi nella tabella **non sono ordinati** — l'ordine dipende da quale thread riesce ad acquisire il semaforo per primo.

---

### 12.4 threadSort.c — Selection Sort parallelo

[threadSort.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/threadSort.c)

**Scopo**: Implementa un ordinamento per selezione parallelo. Per trovare il minimo dell'array rimanente, usa $t$ thread.

**Flusso** per ogni iterazione del selection sort:
1. Divide l'array rimanente tra i thread
2. Ogni thread trova il minimo nella sua porzione
3. Il main trova il minimo globale tra i minimi locali
4. Scambia l'elemento nella posizione corrente con il minimo globale

**Struttura dati**:

```c
typedef struct {
  int *a;       // puntatore all'inizio del segmento
  int n;        // dimensione del segmento
  int *posmin;  // OUTPUT: posizione del minimo nel segmento
  int *valmin;  // OUTPUT: valore del minimo
} dati;
```

**Sincronizzazione**: Nessuna! Ogni thread legge una porzione diversa dell'array (in sola lettura).

**Nota**: Questo programma crea e distrugge thread ad ogni iterazione del selection sort — nella pratica sarebbe molto lento rispetto a un approccio con thread pool. È un esempio didattico.

---

### 12.5 pmergesort.c — Merge Sort parallelo

[pmergesort.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/pmergesort.c)

**Scopo**: Implementa un merge sort parallelizzato con ricorsione.

**Idea chiave**: il merge sort si presta naturalmente al parallelismo perché le due metà dell'array possono essere ordinate indipendentemente.

**Parametro `livello`**:
- Se `livello > 0`: crea un nuovo thread per la metà sinistra, risolve la metà destra nel thread corrente
- Se `livello == 0` o `n == 1`: esegue il merge sort sequenziale (caso base)

Con `livello = k`, si creano fino a $2^k - 1$ thread aggiuntivi.

```c
void *tbody(void *v) {
    dati *d = (dati *)v;
    if (d->n == 1 || d->livello == 0) {
        merge_sort(d->a, d->n, d->aus);  // caso base: sequenziale
        pthread_exit(NULL);
    }
    int n1 = (d->n) / 2;
    int n2 = d->n - n1;
    
    // Metà sinistra → nuovo thread
    dati d1 = { d->a, d->aus, n1, d->livello - 1 };
    pthread_t t1;
    xpthread_create(&t1, NULL, tbody, &d1, __LINE__, __FILE__);
    
    // Metà destra → risolvo io stesso
    dati d2 = { d->a + n1, d->aus + n1, n2, d->livello - 1 };
    tbody(&d2);  // chiamata diretta, non crea un nuovo thread
    
    // Aspetto la metà sinistra
    xpthread_join(t1, NULL, __LINE__, __FILE__);
    
    // Fondo le due metà ordinate
    merge(d->a, n1, d->a + n1, n2, d->aus);
    for (int i = 0; i < d->n; i++) d->a[i] = d->aus[i];
    
    pthread_exit(NULL);
}
```

> [!NOTE]
> La `tbody` chiama se stessa tramite `tbody(&d2)` (non `pthread_create`!) per la metà destra. Questo evita di creare thread inutili — il thread corrente esegue direttamente la metà destra.

---

### 12.6 primi_file.c — Scrittura ordinata su file singolo

[primi_file.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/primi_file.c)

**Scopo**: Calcola i primi e li scrive su un unico file, **nell'ordine corretto** (dal più piccolo al più grande).

**Meccanismo**: Catena di semafori (descritto nella sezione 9).

**Flusso**:
1. Ogni thread calcola i primi nel suo range e li salva in un array temporaneo (in parallelo)
2. Il thread attende il suo turno (`sem_wait` sul semaforo del thread precedente)
3. Scrive i suoi primi su file
4. Segnala al thread successivo (`sem_post` sul proprio semaforo)

---

### 12.7 primi_files.c — Un file per thread

[primi_files.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/primi_files.c)

**Scopo**: Ogni thread scrive i suoi primi su un file separato (`primi0.txt`, `primi1.txt`, ...). Il main poi li combina.

**Sincronizzazione**: Nessuna! Ogni thread ha il suo file.

```c
void *tbody(void *arg) {
    dati *a = (dati *)arg;
    char nome[20];
    snprintf(nome, 20, "primi%d.txt", a->indice);  // nome unico per thread
    FILE *f = fopen(nome, "w");
    // ... scrivi primi ...
    fclose(f);
    pthread_exit(NULL);
}
```

Dopo il join, il main combina i file:

```c
for (int i = 0; i < t; i++) {
    snprintf(nome, 20, "primi%d.txt", i);
    FILE *fin = fopen(nome, "r");
    // copia nel file finale
    fclose(fin);
    remove(nome);  // cancella il file temporaneo
}
```

---

### 12.8 multip_primi_files.c — Bag of Tasks con scrittura ordinata

[multip_primi_files.c](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/multip_primi_files.c)

**Scopo**: Combina il pattern bag-of-tasks (come `contaprimi_det.c`) con la scrittura ordinata (come `primi_file.c`).

Questo è il file **più complesso** della cartella. Ogni thread:
1. Prende un blocco dal pool condiviso (mutex)
2. Calcola i primi nel blocco
3. Aspetta il turno per scrivere (catena di semafori)
4. Scrive e segnala al prossimo
5. Ripete

---

## 13. Compilazione: il Makefile

Il [makefile](file:///Users/flavio/Documents/University/Secondo%20Anno/lab2/repoCorso/06threads/makefile) usa le regole implicite di `make`:

```makefile
CC=gcc
CFLAGS=-std=c11 -Wall -g -O -pthread
LDLIBS=-lm -lrt -pthread
```

| Flag | Significato |
|---|---|
| `-std=c11` | Standard C11 (supporta `bool`, `_Generic`, ecc.) |
| `-Wall` | Abilita tutti i warning |
| `-g` | Informazioni di debug per `gdb`/`valgrind` |
| `-O` | Ottimizzazione base |
| `-pthread` | Abilita il supporto per i thread POSIX |
| `-lm` | Linka la libreria matematica |
| `-lrt` | Linka la libreria POSIX real-time (per semafori) |

Ogni eseguibile dipende dal proprio `.o` e da `xerrori.o`:

```makefile
contaprimi: contaprimi.o xerrori.o
```

Per compilare:

```bash
make              # compila tutto
make contaprimi   # compila solo contaprimi
make clean        # cancella gli eseguibili e gli .o
```

Per eseguire:

```bash
./contaprimi 1000000 4          # conta primi in [2, 1000000] con 4 thread
./contaprimi_det 1000000 4 100  # come sopra ma con blocchi di 100
./tabella_primi 1000000 4       # salva i primi in un array condiviso
./threadSort 10000 4            # ordina 10000 interi con 4 thread
./pmergesort 10000 3            # merge sort con profondità di parallelismo 3
./primi_file 1000000 4          # scrive primi su file (ordine garantito)
./primi_files 1000000 4         # scrive su file separati poi combina
```

---

## 14. Riepilogo delle funzioni chiave

### Thread

| Funzione | Cosa fa | Quando si usa |
|---|---|---|
| `pthread_create(&t, NULL, func, arg)` | Crea un nuovo thread che esegue `func(arg)` | All'inizio, per lanciare il lavoro parallelo |
| `pthread_join(t, NULL)` | Blocca finché il thread `t` non termina | Dopo la creazione, per attendere i risultati |
| `pthread_exit(NULL)` | Termina il thread corrente | Alla fine della funzione thread |

### Mutex

| Funzione | Cosa fa | Quando si usa |
|---|---|---|
| `PTHREAD_MUTEX_INITIALIZER` | Inizializza staticamente un mutex | Dichiarazione di mutex globali |
| `pthread_mutex_init(&m, NULL)` | Inizializza dinamicamente un mutex | Per mutex in struct o allocati dinamicamente |
| `pthread_mutex_lock(&m)` | Acquisisce il lock (blocca se già preso) | Prima di una sezione critica |
| `pthread_mutex_unlock(&m)` | Rilascia il lock | Dopo una sezione critica |
| `pthread_mutex_destroy(&m)` | Distrugge il mutex | Pulizia finale |

### Semafori

| Funzione | Cosa fa | Quando si usa |
|---|---|---|
| `sem_init(&s, 0, val)` | Crea un semaforo con valore `val` | Inizializzazione |
| `sem_wait(&s)` | Se $s > 0$: decrementa. Se $s = 0$: blocca | Entrare in sezione critica o attendere un segnale |
| `sem_post(&s)` | Incrementa $s$ e sveglia un thread bloccato | Uscire dalla sezione critica o segnalare un evento |
| `sem_destroy(&s)` | Distrugge il semaforo | Pulizia finale |

### Condition Variables

| Funzione | Cosa fa | Quando si usa |
|---|---|---|
| `pthread_cond_wait(&c, &m)` | Rilascia `m`, si addormenta su `c`, quando svegliato riacquisisce `m` | Per attendere che una condizione diventi vera |
| `pthread_cond_signal(&c)` | Sveglia **un** thread in attesa su `c` | Per segnalare che la condizione è cambiata |
| `pthread_cond_broadcast(&c)` | Sveglia **tutti** i thread in attesa su `c` | Per segnalare a tutti (es. terminazione) |

---

## 15. Errori comuni e come evitarli

### 1. Race condition: accesso non protetto a variabili condivise

```c
// ❌ SBAGLIATO
int contatore = 0;
void *tbody(void *arg) {
    contatore++;  // race condition!
}

// ✅ CORRETTO
int contatore = 0;
pthread_mutex_t mu = PTHREAD_MUTEX_INITIALIZER;
void *tbody(void *arg) {
    xpthread_mutex_lock(&mu, __LINE__, __FILE__);
    contatore++;
    xpthread_mutex_unlock(&mu, __LINE__, __FILE__);
}
```

### 2. Deadlock: due mutex acquisiti in ordine diverso

```c
// ❌ DEADLOCK POSSIBILE
// Thread A: lock(mu1) → lock(mu2)
// Thread B: lock(mu2) → lock(mu1)

// ✅ CORRETTO: acquisire i mutex sempre nello stesso ordine
// Thread A: lock(mu1) → lock(mu2)
// Thread B: lock(mu1) → lock(mu2)
```

### 3. Dimenticare il join

```c
// ❌ Il main potrebbe terminare prima dei thread
for (int i = 0; i < t; i++)
    xpthread_create(&th[i], NULL, tbody, &d[i], __LINE__, __FILE__);
return 0;  // CRASH: i thread muoiono con il processo!

// ✅ Aspetta tutti i thread
for (int i = 0; i < t; i++)
    xpthread_join(th[i], NULL, __LINE__, __FILE__);
return 0;
```

### 4. Passare un puntatore a una variabile locale che cambia

```c
// ❌ SBAGLIATO: tutti i thread vedranno lo stesso valore di i
for (int i = 0; i < t; i++)
    xpthread_create(&th[i], NULL, tbody, &i, __LINE__, __FILE__);

// ✅ CORRETTO: usa un array di struct
dati d[t];
for (int i = 0; i < t; i++) {
    d[i].indice = i;
    xpthread_create(&th[i], NULL, tbody, &d[i], __LINE__, __FILE__);
}
```

### 5. Usare `if` invece di `while` con condition variables

```c
// ❌ SBAGLIATO: spurious wakeup
if (b->num_el == 0)
    xpthread_cond_wait(&b->non_vuoto, &b->mutex, __LINE__, __FILE__);

// ✅ CORRETTO: ricontrolla la condizione
while (b->num_el == 0)
    xpthread_cond_wait(&b->non_vuoto, &b->mutex, __LINE__, __FILE__);
```

### 6. Sezione critica troppo lunga

```c
// ❌ LENTO: il calcolo è dentro il lock
xpthread_mutex_lock(&mu, __LINE__, __FILE__);
for (int i = start; i < end; i++)
    if (primo(i)) count++;  // il test di primalità è COSTOSO
xpthread_mutex_unlock(&mu, __LINE__, __FILE__);

// ✅ VELOCE: solo l'accesso alla variabile condivisa è dentro il lock
for (int i = start; i < end; i++)
    if (primo(i)) count_locale++;  // calcolo FUORI dal lock
xpthread_mutex_lock(&mu, __LINE__, __FILE__);
contatore_globale += count_locale;  // solo questa riga nel lock
xpthread_mutex_unlock(&mu, __LINE__, __FILE__);
```

### 7. Non distruggere mutex/semafori

```c
// ✅ Sempre distruggere alla fine
pthread_mutex_destroy(&mu);
sem_destroy(&sem);
pthread_cond_destroy(&cond);
```

---

## 16. Checklist per il progetto

Quando implementerai i thread nel tuo progetto, segui questa checklist:

### Setup

- [ ] Copia `xerrori.h` e `xerrori.c` nel progetto
- [ ] Aggiungi `-pthread` a `CFLAGS` e `LDLIBS` nel Makefile
- [ ] Includi `"xerrori.h"` nei file che usano thread

### Progettazione

- [ ] Identifica **quali operazioni** possono essere parallelizzate
- [ ] Identifica **quali dati sono condivisi** tra i thread
- [ ] Scegli il **pattern** appropriato (divisione statica, bag of tasks, produttore/consumatore, ...)
- [ ] Scegli il **meccanismo di sincronizzazione** (mutex, semaforo, condition variable)

### Implementazione

- [ ] Definisci una **struct** con i parametri (input e output) per ogni thread
- [ ] Scrivi la **funzione thread** con firma `void *func(void *arg)`
- [ ] Nel main: alloca array di `pthread_t` e di struct
- [ ] Nel main: inizializza le struct, crea i thread, fai il join
- [ ] Proteggi **ogni accesso** a variabili condivise con mutex/semafori
- [ ] Mantieni le **sezioni critiche brevi**

### Pulizia

- [ ] `pthread_join` per ogni thread creato
- [ ] `pthread_mutex_destroy` per ogni mutex
- [ ] `sem_destroy` per ogni semaforo
- [ ] `pthread_cond_destroy` per ogni condition variable
- [ ] `free()` per ogni `malloc()`

### Verifica

- [ ] Testa con **1 thread** (deve dare lo stesso risultato del sequenziale)
- [ ] Testa con **più thread dei core** (es. 8 thread su 4 core)
- [ ] Testa con **input molto grande** per verificare le prestazioni
- [ ] Usa **valgrind** per verificare memory leak e errori: `valgrind --tool=helgrind ./programma`

---

> [!TIP]
> **Strategia consigliata per il progetto**: Parti dal pattern più semplice (`contaprimi.c` — divisione statica) e poi migra verso pattern più sofisticati se necessario. Il pattern bag-of-tasks (`contaprimi_det.c`) è quasi sempre la scelta migliore per bilanciare il carico.
