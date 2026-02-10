### Problema:
- Fornisce una soluzione per *creare famiglie di prodotti*, in modo che non ci sia necessità da parte dei **client** di specificare le classi concrete all'interno del codice
- Evita che diverse piattaforme mischino le classi
### Soluzione:
- Alziamo di un livello l'astrazione per il client, aka gli forniamo l'abstract class per creare degli oggetti che seguano delle regole precise
### Conseguenze:
- Isola le classi concrete:
	- La GUI non deve sapere niente dei prodotti che userà, neanche al moment dell'istanziazione dei prodotti
- Rende il cabio della famiglia dei prodotti facile:
	- Basta cambiare la classe ConcreteFactory
- Favorisce la consistenza dei prodotti di una famiglia
- Non è facile aggiungere nuovi prodotti:
	- Alta astrazione

![[Pasted image 20260210202855.png]]

Si produce un design e codice migliore
- Separation of concerns
- Riduciamo la possibilità d'errore

### Riassunto:
La logica applicativa definisce le Factory per le famiglie di Factory della GUI (o altro). abbastanza standard