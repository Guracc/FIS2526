**Criterio**: ogni **condizione atomica** deve essere coperta (occorrono gli input che le rendono true e false)

In una *condizione composta* **ogni combinazione** delle condizioni atomiche deve essere coperta durante l'esecuzione dei test

![[attachments/Pasted image 20260211000240.png]]

Per semplicità, dobbiamo vedere tutte le combinazioni di branch che possiamo prendere e percorrerle tutte.

> [!danger] Due problemi
> - Non usabile quando ci sono dei loop
> 	- Si semplifica trattandoli in modo binario (eseguito non eseguito)
> - Alcuni cammini "infeasable"
> 	- **Non esiste** una combinazione di input che ci permetta di passare in quei path
> 	- Qua si complica molto

