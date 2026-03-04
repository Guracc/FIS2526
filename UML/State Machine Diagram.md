Diagrammi che descrivono il comportamento di una entità come variazione del suo stato interno quando è sottoposta a sollecitazione dal mondo esterno (*evento*)
Più semplicemente: le State machine descrivono *cosa fa un'entità quando riceve un input*.
Un'entità può comportarsi in modo diverso a seconda del suo *stato interno*.
Le state machine sono sempre **associate ad una classe** (o insieme di tali).

### Nozione di stato
Rappresenta una situazione nella vita di un'entità durante la quale delle **condizioni vengono soddisfatte** e delle *attività possono essere eseguite*
- In programmazione lo stato di un'oggetto (o ancora meglio classe) é un set di valori precisi che associamo ai suoi attributi
- Gli stati di una macchina a stati UML sono più astratti: ad ognuno di essi corrisponde un diverso comportamento del sistema
	![[attachments/Pasted image 20260210143614.png]]
### Rappresentazione grafica

Le state machine UML sono dei **grafi** composti da nodi e archi.
Concettualmente aggiungono dei costrutti sintattici e un po' di semantica:
- **nodo**: stato
- **archi**: transizione (evento + guardia (condizione booleana) + attività)
![[attachments/Pasted image 20260210143726.png]]
#### Semantica
Una macchina a stati è sempre associata ad una **entità**, classe o sistema SW e ne descrive il suo comportamento
La macchina a stati riceve eventi che vengono salvati su una coda ed estratti una alla volta (**Buffer**), come la macchina a stati di Touring.

La semantica di questi eventi é di tipo *run-to-completion* un evento viene estratto solo dopo che il precedente è stato processato.
Se ci sono più transizioni eseguibili in un dato momento solo una viene eseguita.
##### Nodo iniziale e nodi finali
Il nodo iniziale é **unico** ed é un cerchio pieno nero, il disco nero bordato é il **nodo finale** e ne possono apparire multipli nel grafico

##### Transizioni
Rappresentano come si passa da uno stato all'altro
Ogni transizione oltre allo stato origine e destinazione può specificare:
- <mark style="background: #FF5582A6;">Evento</mark>: il trigger che lo attiva
	- **when**: si verifica quando una condizione passa da falsa a vera, *poi controlliamo comunque la guardia*
	- **After**: si verifica dopo un certo tempo o data
	- **At**: si verifica ad una data precisa
- <mark style="background: #FFF3A3A6;">Guardia</mark>: la condizione che se vera permette il passaggio di stato
	- Linguaggio naturale, pseudo-codice, linguaggio di programmazione, [[OCL]]
- <mark style="background: #BBFABBA6;">Attività</mark>: una o più azioni che sono compiute prima di cambiare stato
	- Possiamo definire più step: Linguaggio naturale e pseudolinguaggio
	- Non possiamo riferirci a cose fuori dallo scope della nostra classe di riferimento

Una transizione avviene come risposta ad un <mark style="background: #FF5582A6;">evento</mark> e (se la <mark style="background: #FFF3A3A6;">guardia</mark> ha valore positivo) al momento della transizione l'entità esegue l'<mark style="background: #BBFABBA6;">attività</mark> specifica

> [!important]
> Eventi, guardie e attività sono tutte opzionali:
> - Se manca l'attività si fa la transizione senza fare niente
> - Se manca la guardia non abbiamo condizioni da controllare dopo l'evento
> - Se manca l'evento vuol dire che la transizione avviene *immediatamente*

### Come implementare una state machine:
Nei linguaggi che **non supportano**:
- Switch
- Design pattern State
	- *Approccio più elegante*
- Tabelle di stato
	- *Approccio più comodo*