Processo di design per identificare le *macro componenti* di un sistema
Come avviene il *controllo* e la *comunicazione* tra componenti

### Componenti:
- Un **sottosistema** é un sistema di per sé: *può essere eseguito* ed utilizzato anche da solo. Di solito sono composti da moduli ed hanno interfacce ben definite
- Un **modulo** è un'unità del sistema che offre servizi ad altre unità, ma che non può essere considerato un sistema a se stante

### Proprietà del sistema:
- Performance:
	- Differenza fra *large-grain* e *fine-grain*
- Security
- Safety: contenere le caratteristiche safety-critical in pochi sottosistemi
- Availability
	- Includere componenti ridondanti e meccanismi per *fault tolerance*
- Maintainability: Usare componenti *fine-grain*

> Componenti *large grain* migliorano **Performance** ma riducono **Maintainability**
> 
> Componenti *ridondanti* migliorano **Availability** ma peggiorano la **Safety** (pura statistica)
> 
> *Architettura a livelli* migliora la **Security** ma degrada la **Performance**

### Vantaggi nell'avere HLD

- Guida lo sviluppo ed aiuta nella comprensione del sistema
- Documenta il sistema
- Aiuta a ragionare sull'evoluzione
- Supporta decisioni manageriali
- Facilita l'analisi di alcune proprietà
- Permette il riuso

### [[Stili Architetturali]]
