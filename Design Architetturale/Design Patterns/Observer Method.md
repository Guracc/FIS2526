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
L'oggetto osservato deve poter notificare:
- L'oggetto osservato ha **notify()** che chiama tutti gli **update()** dei registrati (già definito).
