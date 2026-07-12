## Comportamento iniziale
Immagina dei segnali come se fossero le notifiche del tuo telefono quando stai usando un progrmama. 
Quando arriva una notifica, il comportamento del telefono va in base alle tue impostazioni di notifica. Potrebbe spegnersi, mettersi a dormire, oppure aprire altre cose.

Quando il segnale arriva NON stoppa per forza il programma, è il programmatore, scrivendo il codice, a dire al sistema operativo come reagire al segnale mediante 3 opzioni principali:
1) Comportamento di default: Se non viene scritto niente, il sistema operativo applica l'azione di base. Per molti segnali come il `SIGINT` il comportamento di default interrompe l'esecuzione del programma e lo fa terminare. 
2) Gestione Asincrona: Si possono usare dei signal handler per dire al sistema operativo di non chiudere il programma, ma di metterlo in pausa per una frazione di secondo. Quando arriva il segnale, questo interrompe temporaneamente l'esecuzione del thread, a quel punto lo stesso threadi si mette ad eseguire il codice dell'handler, e una volta finito, torna al programma principale. L'arrivo di un segnale interompe funzioni che erano in esecuzione o in attesa, come per esempio `sleep`. 
3) Il blocco e l'attesa sincrona: È possibile usare la funzione `pthread_sigmask` per bloccare i segnali in arrivo. Bloccandoli eviti che il programma venga interrotto all'improvviso. I segnali rimangono pending (in attesa dall'Os). Si crea un thread a parte che entra in un loop in cui attende l'arrivo di segnali pendenti usando la funzione `sigwait`. 


## Gestione asincrona
La gestione asincrona dei segnali si basa sull'interruzione del flusso normale di un programma per eseguire una funzione specifica chiamata `handler`. 
`handler` è una funzione con firma void che viene invocata automaticamente quando viene ricevuto un determinato segnale. E' una callback (io scrivo e l'os decide quando eseguire). 
- `struct sigaction` è il "contratto" di gestione. Richiede il puntatore alla tua funzione e una maschera `sa_mask`. La mask definisce i segnali che devono essere bloccati mentre l'handler sta girando. Vitale per evitare che l'handler venga interrotto a metà da un altro segnale. 
- **Comunicazione sicura**: Per far comunicare l'handler asincrono con il resto del programma, si usano variabili globali obbligatoriamente dichiarare come volatile `sig_atomic_t`
- **Volatile** perché serve ad impedire al compilatore di ottimizzare la variabile mettendola in cache nei registri della CPU. Questo garantisce che il programma la legga sempre direttamente dalla memoria RAM, accorgendosi subito se l'handler l'ha modificata di colpo.
- `sig_atomic_t` Garantisce che la lettura e al scrittura della variabile avvengano in modo atomico. Previene il rischio di leggere un dato corrotto o a metà se il segnale interrompe il processo esattamente durante una scrittura
```c
volatile sig_atomic_t continua = 1;
void handler(int s) {
	if(s == SIGUSR2) {contuna = 0;}
}
```

## Gestione sincrona
Per la gestione di segnali a questo punto usiamo un thread separato. 
- Blocco Globale: il main thread usa `pthread_sigmask(SIG_BLOCK, &mask, NULL` per bloccare tutti i segnali di interesse. I thread creati successivamente ereditano i settaggi di questa maschera, quindi il blocco verrà in automatico per tutti i thread figli. 
- Attesa Asincrona: Il thread dedicato entra in un loop e chiama `sigwait()`. Questa funzione sospende l'esecuzione del thread finché no arriva uno dei segnali che avevamo messo nella mask. 
- Vantaggi: No interrompendo bruscamente l'esecuzione, è safe chiamare funzioni standard o bloccare i mutex senza dover per forza avere problemi di sorta. 

## Segnali real-time e Payloads
I segnali in real-time sono molto utili in quanto rispetto ai segnali normali sono usati insieme a dati che mi permettono di fare azioni aggiuntive, in più rispetto ai segnali normali hanno una coda ordinata per la loro esecuzione. 

- Invio `sigqueue` si abbandona la `lill()` e usiamo `sigqueue` per inviare il segnale insieme a una union chiamata `sigval`
- `sigval` una struttura che permette di allegare payload da far arrivare al ricevente
- `sigwaitinfo` Il thread dedicato non si limita ad usare `sigwait()` ma andrà ad usare `sigwaitinfo()`
- `siginfo_t` viene riempita da `sigwaitinfo()` e contiene le info: PID del processo che ha inviato il segnale, il tipo di segnale e il valore allegato. 
- Differenza: I segnali standard appunto non si accodano e non sono gestiti tramite una priorità, vengono scelti casualmente dal kernel. I segnali successivi al primo nello standard vengono persi al contrario di questi che vengono appunto accodati. 
