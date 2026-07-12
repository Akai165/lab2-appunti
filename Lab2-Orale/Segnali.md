## Nomenclatura


## Gestione asincrona
La gestione asincrona dei segnali si basa sull'interruzione del flusso normale di un programma per eseguire una funzione specifica chiamata `handler`. 
`handler` è una funzione con firma void che viene invocata automaticamente quando viene ricevuto un determinato segnale. E' una callback (io scrivo e l'os decide quando eseguire). 
- `struct sigaction` è il "contratto" di gestione. Richiede il puntatore alla tua funzione e una maschera `sa_mask`. La mask definisce i segnali che devono essere bloccati mentre l'handler sta girando. Vitale per evitare che l'handler venga interrotto a metà da un altro segnale. 
- **Comunicazione sicura**: Per far comunicare l'handler asincrono con il resto del programma, si usano variabili globali obbligatoriamente dichiarare come volatile `sig_atomic_t`
- **Volatile** perché serve ad impedire al compilatore di ottimizzare la variabile mettendola in cache nei registri della CPU. Questo garantisce che il programma la legga sempre direttamente dalla memoria RAM, accorgendosi subito se l'handler l'ha modificata di colpo.
- `sig_atomic_t` Garantisce che la lettura e al scrittura della variabile avvengano in modo atomico. Previene il rischio di leggere un dato corrotto o a metà se il segnale interrompe il processo esattamente durante una scrittura
- 
