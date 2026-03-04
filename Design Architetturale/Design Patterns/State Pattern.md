### Problema:
- Permette a un oggetto di cambiare il suo comportamento al variare del suo stato interno
- *Permette di implementare le state machine UML* in un linguaggio che nonle supporta nativamente
### Soluzione:
- Si estrae la *rappresentazione dello stato* in classi esterne
	- Organizzate in una **gerarchia**
- Si sfrutta il **polimorfismo** per variare il comportamento
![[attachments/Pasted image 20260210222820.png]]

Semplicemente aumentiamo l'astrazione della nostra classe e rispetto ad un attributo **state** l'oggetto risponderà in modo diverso
### Conseguenze
- Incapsula i comportamenti ad uno stato in un oggetto
- Il comportamento associato ad uno stato dipende solo da una classe
- È semplice cambiare il comportamento di uno specifico stato e aggiungere nuovi stati
- **Incrementa il numero delle classi**