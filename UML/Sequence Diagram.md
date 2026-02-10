### Notazione

![[Pasted image 20260210104155.png]]

**Partecipanti**: sono i rettangoli in cima, hanno notazione

Messaggi:
- getProduct
- d = getProduct
- d = getProduct(id)
- d = getProduct(id:ItemID)
- d = getProduct(id:ItemID) : Product

Valori di ritorno e messaggi self:
![[Pasted image 20260210110435.png]]

### Cicli e condizioni

Cicli e condizioni possono essere espressi, mediante i *frame di interazione*. 

![[Pasted image 20260210112914.png]]

- Loop: é semplicemente un ciclo e nella guardia abbiamo un'espressione booleana
- Opt: condizionale (viene eseguito solo se la condizione é valida)
- Alt: é l'if else (ci possono essere più else o più if)
	![[Pasted image 20260210113058.png]]
- Ref: sta per reference, simile al concetto di funzione in un linguaggio di programmazione
	![[Pasted image 20260210113149.png]]
- Par: utile per esprimere le interazioni di oggetti complessi che han bisogno di parallelismo

Fowler dice di limitare l'uso dei frame di interazione
- sono molto pesanti
Per la logica di controllo usare lo Pseudocodice:

![[Pasted image 20260210113717.png]]

### Quando e dove usare i sequence diagram:
- A livello requisiti (**prospettiva concettuale**):
- A livello di design (**prospettiva Software**):