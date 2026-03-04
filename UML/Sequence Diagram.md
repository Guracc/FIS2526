### Notazione

![[attachments/Pasted image 20260210104155.png]]

**Partecipanti**: sono i rettangoli in cima, hanno notazione

Messaggi:
- getProduct
- d = getProduct
- d = getProduct(id)
- d = getProduct(id:ItemID)
- d = getProduct(id:ItemID) : Product

Valori di ritorno e messaggi self:
![[attachments/Pasted image 20260210110435.png]]

### Cicli e condizioni

Cicli e condizioni possono essere espressi, mediante i *frame di interazione*. 

![[attachments/Pasted image 20260210112914.png]]

- Loop: é semplicemente un ciclo e nella guardia abbiamo un'espressione booleana
- Opt: condizionale (viene eseguito solo se la condizione é valida)
- Alt: é l'if else (ci possono essere più else o più if)
	![[attachments/Pasted image 20260210113058.png]]
- Ref: sta per reference, simile al concetto di funzione in un linguaggio di programmazione
	![[attachments/Pasted image 20260210113149.png]]
- Par: utile per esprimere le interazioni di oggetti complessi che han bisogno di parallelismo

Fowler dice di limitare l'uso dei frame di interazione
- sono molto pesanti
Per la logica di controllo usare lo Pseudocodice:

![[attachments/Pasted image 20260210113717.png]]

### Quando e dove usare i sequence diagram:
- A livello requisiti (**prospettiva concettuale**):
	- Use Case diagram
	- Descrizione degli Utenti
	- SSD sequence diagram (*system sequence diagram*)
- A livello di design (**prospettiva Software**):
	- SD Sequence diagram

#### Sequence Diagram di Sistema
Un diagramma di sequenza di sistema illustra gli eventi di input ed output del sistema relativi ad uno scenario (o più) di un caso d’uso
Il sistema é visto come scatola nera (esattamente come negli use case o use case diagram)

- Utile per chiarire input/output del sistema
- Utile nella fase di testing
- Punto di partenza per la *progettazione delle classi*, **é molto difficile passare da Requisiti a Design**