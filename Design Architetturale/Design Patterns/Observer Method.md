### Problema:
Vogliamo avere più classi o oggetti che si **registrano** presso l'oggetto osservato:
- Si possono aggiungere e togliere dinamicamente *a runtime*
Quando l'oggetto osservato cambia stato, **notifica** tutti gli osservatori (invoca notify())
Ogni osservatore decide cosa fare:
- Niente
- Richiedere all'osservato altre informazioni
É necessario per implementare il **broadcast**.

Utilizzatissimo nell'[[MVC]]
### Soluzione:
Definisce una dipendenza "lasca" uno a molti, in modo che quando un oggetto cambia stato, tutti quelli che dipendono da lui sono avvertiti

**L'oggetto osservato deve fornire un'interfaccia standard per la registrazione**
- attach(Osservatore) e detach(Osservatore)
- Ovvero, per attaccarsi bisogna passargli un oggetto di tipo osservatore (ci sta), così sa su chi fare notify
L'oggetto osservato deve poter notificare:
- L'oggetto osservato ha **notify()** che chiama tutti gli **update()** dei registrati (già definito).
#### Class Diagram
![[attachments/Pasted image 20260210222444.png]]

### Conseguenze:
- Collegamento lasco tra Osservato e Osservatori
- L'Osservato sa che vi è una lista di Osservatori ma non li conosce (la lista è dinamica)
- Osservato e Osservatori possono appartenere a diversi strati di astrazione
- Supporto per la **comunicazione broadcast**
- Modifiche inaspettate:
	- Una modifica 'innocente' nell'osservato può scatenare una cascata di modifiche negli osservatori