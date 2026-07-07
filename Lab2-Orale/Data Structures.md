## 1) Array statici e dinamici

Quando bisognerebbe evitare array statici?
- Quando la dimensione dipende dall'utente
- Quando l'array deve essere ridimensionato in base alle necessità
- Quando è molto grande
- Quando lavoriamo in parallelo

#### **Differenza tra matrici statiche e dinamiche**
Una matrice statica è dichiarata con una dimensione fissa e ecceduta con indici
```c
int matrice[3][4];
matrice[1][2] = 45;
```

Una matrice dinamica invece è allocata ad un certo punto dell'esecuzione del programma in base alla necessità permettendo di usare dimensioni variabili . 
Esistono 2 tipi di implementazioni:
- **Doppio puntatore**
```c
int righe=3, colonne=3;
int** matrice = malloc(righe*sizeof(int))'
for(int i = 0; i < righe; i++) {
	matrice[i] = malloc(colonne*sizeof(int));
}
```

- Array lineare (preferibile):
```c
int righe-3, colonne-4;
int* matrice = malloc(righe*colonne*sizeof(int))
```

## 2) Caratteri vs stringhe

Un carattere è un elemento che occupa 1 byte di memoria
```c
char C = 'A';
```
È un simbolo o un valore del codice ASCII. La stringa è una sequenza di caratteri, rappresentato come array con un carattere aggiuntivo di terminazione `\0`
```c
char* str = "hello";
```

Una stringa **Immutabile** vengono salvate dal compilatore in una sezione di memoria *Read-Only*. Tentare di modificarle causa crash
```c
char *str = 'ciao';
char[0] = 'm' // CRASH IMMEDIATO
```

Spesso il parametro passato per i char è `const char *`. Significa che la funzione leggerà la stringa ma non la modificherà. 
## 3) `struct` e `typedef`

Le struct sono strutture dati utili per raggruppare più variabili di natura diversa sotto un unico nome. Per semplificare la definizione usiamo `typedef`
```c
typedef struct {
	char nome[50];
	int eta;
} Persona

Persona p = {"Pippo", 20};
p.nome;
p.eta;

Persona p2 = malloc(sizeof(Persona));
p2->nome = "Pluto";
```
**N.B.** se la struct contiene elementi allocati dinamicamente, essi vanno deallocati alla fine dell'utilizzo. 

## 4) Array di struct

Avendo rinominato la struttura con `typedef`, per creare un array di struct dobbiamo solo usare quel tipo
```c
Persona * array = malloc(num_struct * sizeof(Persona));
//per accedervi
array[0].nome;
```

## 5) Liste

La struttura di una lista è composta da nodi. Ogni nodo contiene dei dati e un campo next che memorizza l'elemento successivo. 
```c
typedef struct Nodo {
	int data;
	struct Nodo* next;
} Nodo;
```

Sono possibili varie operazioni sulle liste

#### Creazione di lista vuota
```c
Nodo * crea_lista(){
	return NULL
}
```
#### Distruzione di una lista
```c
void distruggi_lista(Nodo* testa) {
	Nodo * corrente = testa;
	while(corrente!=NULL) {
		Nodo * temp - corrente;
		corrente = corrente.next;
		free(temp);
	}
}
```

#### Stampa di una lista
```c
void stampa_lista(Nodo* testa) {
	Nodo * corrente = testa;
	while(corrente != null) {
		printf("%d -> ", corrente->data);
		corrente = corrente->next;
	}
}
```

#### Inserimento in testa Iterativo

```c
Nodo* inserisci_testa(Nodo* testa, int valore) {
	Nodo * nuovo_nodo = malloc(sizeof(Nodo));
	nuovo_nodo->data = valore;
	nuovo_nodo->next = testa;
	return nuovo_nodo;
	}
```

#### Inserimento in testa Ricorsivo

```c
Nodo* inserisci_testa(Nodo* testa, int valore) {
	if(testa==NULL) {
		Nodo* nuovo = malloc(sizeof(Nodo));
		nodo->data = valore;
		nodo->next = NULL;
		return nuovo
	}
	Nodo* nuovo  = malloc(sizeof(Nodo));
	nuovo->data = valore;
	nuovo->next = testa;
	return nuovo;

}
```

#### Cancellazione di un elemento Iterativo

```c
Nodo* cancella_elem(Nodo* testa, int valore) {
	if(testa==NULL) return NULL;
	if(testa->data == valore) {
		Nodo* tmp = testa;
		testa = testa->next;
		free(tmp);
		return testa;
	}
	Nodo* corrente = testa;
	while(corrente->next != NULL && corrente->next->data != valore){
		corrente = corrente.next;
	}
	if(corrente->next == NULL) {
		Nodo* temp = corrente->next;
		corrente->next = temp->next;
		free(temp);	
	}
	return testa;
}
```


#### Cancellazione di un elemento ricorsivo

```c
Nodo* cancella_ric(Nodo* testa, int valore) {
	if(testa==NULL) return NULL;
	if(testa->data==valore) {
		Nodo* tmp = testa;
		testa = testa->next;
		free(tmp);
		return testa;
	}
	testa->next = cancella_ric(testa->next, valore);
	return testa;
}
```

## 6) Union

Union è un tipo di dato che consente di memorizzare variabili di diversi tipi nello stesso spazio di memoria. A differenza delle struct in una union tutti i membri condividono la stessa area di memoria e quindi solo un membro alla volta può contenere un valore. 
La dimensione di union è uguale alla dimensione del suo membro più grande. 
```c
union Data {
	int i;
	float f;
	char str[20];
}

union Data data;
data.i = 10;
data.f = 220.5;

//data vale 220.5 (l'ultimo valore assegnato)
```