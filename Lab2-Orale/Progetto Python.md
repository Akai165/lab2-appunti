Il progetto è diviso in 3 parti principali
1) Inizializzazione: Viene letta la mappa del grafo da file 
2) Aggiornamento dinamico: Legge il file delle operazioni aggiungendo i collegamenti o rimuovendoli 
3) Risoluzione finale: Sul grafo appena aggiornato viene fatto l'algoritmo di Prim per trovare il percorso più economico 
## `leggi_grafo(filename)`
Scansiona il file iniziale per capire quanti nodi ci sono e quali sono gli archi 
Apro il file salvandomi le variabili archi e nodi
1) Se è un commento lo salto
2) Se è un p prendo il numero di nodi 
3) Se è un a allora mi salvo l'arco nell'array. Se u è maggiore, scambio le variabili, questo mi aiuta per la gestione logica del grafo nel quale u deve essere sempre minore di v
4) ritorno il numero di nodi e gli archi
## `leggi_operazioni(filename, num_nodi, archi)`
Modifica la mappa degli archi aggiungendo o eliminando strade, in base a quello che dice il secondo file
Procedimento:
1) Apro il file
2) Per ogni linea
3) Se la linea è di tipo +, controllo che sia scritta bene, metto le parti all'interno di variabili temporanee, controllo la logica per quale v > u, se i nodi sono fuori range li salto, controllo che l'arco non sia già presente, e in fine aggiungo
4) Se l'operazione è di tipo -, prendo i dati dell'operazione e faccio il controllo di correttezza, mi salvo i 2 noidi, sorting in base alla logica degli archi, controllo non siano fuori range e poi faccio il pop dell'arco dalla lista. 
## `prim_msf(num_nodi, archi)`
Funzione per trovare gli alberi della msf tramite algoritmo di prim, Conta quante componenti connesse ci sono e calcola il peso totale della fortesta. 
Usando l'algoritmo di prim, converto il dizionario degli archi in una lista di adiacenza. Serve per far girare prim velocemente, preparo un array visitato. 

Procedimento:
1) creo la lista adj per prim, in range num nodi. 
2) Per ogni nodo adiacente lo inserisco nella lista. 
3) Creo un array visitato, e mi segno il costo toale e il numero delle componenti connesse. 
4) Per ogni nodo dei nodi, controllo il caso base e lo metto come visitato. 
5) Aggiungo una compoennte connessa, metto lo stato del primo nodo visitato a true, e creo la coda di priorità. 
6) Per ogni nodo vicino al nodo appena visitato, prendo l'heappush per trovare il nodo con il peso minimo. 
7) Finché ci sono archi disponibili nella cosa, prendo l'arco con peso minore che porta a nodo. 
8) Se già fa parte dei visitati, allora non lo considero, altrimenti
9) Lo aggiungo ai visitati, aggiorno il costo toale della MSF, esploro i nodi vicini al nuovo nodo aggiunto, se i vicini non sono visitati, li inserisco nell'heap.
10) Return del numero di componenti connesse, e del costo totale. 