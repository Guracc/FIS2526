### Code coverage:
La qualità di una testsuite si valuta misurando la **copertura**
- Es: numero di linee di codice eseguite durante la fase di testing sul totale di linee di codice

Diversi modi di misurare la copertura:
- codice sorgente (LOC)
- **Modelli**
	- Grafo di flusso di controllo (control flow graph)

![[attachments/Pasted image 20260210235236.png]]

> [!warning] Equivalenza CFG
> Possono esistere diverse rappresentazioni equivalenti di CFG

#### Criteri di Copertura
- [[Statement coverage]]
- [[Branch coverage]]
	- Copertura minima richiesta dall'**IEEE unit test standard**
- [[Multiple Condition Coverage (MCC)]]
	- Copre tutte le combinazioni possibili delle condizioni dei nodi decisionali *Enorme*
- All Paths Coverage
	- Copertura di **tutti i cammini**, impossibile in pratica (con i loop poi...)

Si sceglie un criterio seguendo gli standard o le prescrizioni
- Di norma **branch coverage**
Si sceglie una copertura (tipo 75%)
Si crea una testsuite seguendo il criterio scelto

## Limiti delle tecniche white-box

Spesso il numero di casi di test prodotti è molto grande, per questo motivo è spesso usato solo per l'**unit testing**
- Testing in the small
Non è in grado di rivelare fallimenti dovuti a **missing feature errors** (controllabili solo via specifiche)

