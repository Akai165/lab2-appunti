## `Java collection Framework`
Il Java Collection Framework (JCF) ha creato una struttura divisa in interfacce e classi. 
## 1) Le `Collection`
Interfaccia principale per i gruppi che contengono singoli Oggetti (liste di nomi o insieme di numeri). 
Da qui nascono 3 rami principali

#### `List` Liste ordinate
1) `ArrayList` È una lista ordinata, `ArrayList` è la più comune, è un array dinamico, velocissimo per leggere elementi in una posizione specifica ma lento in inserimento e cancellazione (scorrimento anche degli elementi successivi)
2) `LinkedList`Lista concatenata, Ogni elemento è un nodo con puntatori al nodo davanti e dietro. Molto veloce per aggiungere e levare elementi nel mezzo ma molto lenta per la ricerca di elementi molto lontani di indice. 
#### `Set`Gli insiemi
Insiemi matematici che non ammettono duplicati. Se voglio inserire un a stringa già presente, l'input viene ignorato 
1) `HashSet` Tabella hash con formula matematica (hash code) per trovare e inserire elementi in tempo costante O(1). La tabella però non ha un ordine di elementi e quindi usciranno tutti sparpagliati. 
2) `LinkedHashSet` Identico al suo fratellone eccetto che ricorda l'ordine di insermento delle cose (velocità della `HashSet` ma con iterazione dei dati nello stesso ordine di ingresso)
3) `Tree Set` Elementi sempre ordinati (ordine alfabetico o di grandezza)  in tempo reale. Usa una struttura ad albero, meno veloce per gli inserimenti ma utile per estrarre continuamente valore minimo o massimo

#### `Queue e Dequeue` Le code
1) `PriorityQueue` Coda di priorità, gli elementi escono nell'ordine deciso dal programmatore (esempio prima il numero più piccolo ecc)
2) `ArrayDequeue` Coda a doppia estremità, si possono inserire e eliminare elementi sia dall'inizio che dalla fine. Strumento moderno e performante per creare una pila (LIFO o FIFO). 

## 2) `Map` Coppia chiave valore
Questa interfaccia non eredita da `Collection`, ma fa parte dello stesso Framework. Serve per associare una chiave univoca ad un valore. Le chiavi non si possono duplicare ma i valori si 
- `HashMap` Regina dei dizionari, Ricerca in O(1) tramite hash code, nessun ordine garantito
- `LinkedHashMap`: Come per i set, mantiene l'ordine in cui si inseriscono le chiavi
- `TreeMap`: Mantiene le chiavi perennemente ordinate


## Interfaccie
In Java, un'interfaccia è un file che contiene una lista di metodi vuoti chiamati astratti. Hanno un nome, dicono cosa entra e cosa esce, ma non hanno parentesi graffe con dentro istruzioni, indicano solamente cosa ma delegano alle classi il come. 
```Java
// 1. L'Interfaccia (Lo standard USB-C)
public interface PortaUsbC {
    // I metodi non hanno le graffe, finiscono col punto e virgola
    void riceviCorrente();
    void inviaDati();
}

// 2. La Classe Concreta A (Il primo dispositivo)
public class CuffieBluetooth implements PortaUsbC {
    
    @Override
    public void riceviCorrente() {
        System.out.println("Ricarico la batteria da 500mAh... chill.");
    }

    @Override
    public void inviaDati() {
        System.out.println("Invio lo stato della batteria al telefono.");
    }
}

// 3. La Classe Concreta B (Il secondo dispositivo)
public class HardDiskEsterno implements PortaUsbC {
    
    @Override
    public void riceviCorrente() {
        System.out.println("Accendo i dischi magnetici a 7200 RPM!");
    }

    @Override
    public void inviaDati() {
        System.out.println("Trasferisco i tuoi meme a 5 Gigabit al secondo.");
    }
}
```
Quindi l'interfaccia tiene i termini generali di uno standard, invece le varie classi useranno questi standard per i loro scopi e con i loro metodi. 

#### Regole d'oro
- Non si può fare un'istanza di un'interfaccia. La classe deve essere sempre istanziata in una classe completa. `PortaUsbC oggetto = new CuffieBluetooth();`
- Quando una classe usa la keyword `implements`, firma un contratto. È obblicata a scrivere codice per tutti i metodi previsti dall'interfaccia. 
- multipla implementazione: In Java una classe può ereditare `extends` da una sola classe madre, ma può implementare infinite interfacce separate da virgola. 
- 