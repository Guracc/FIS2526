GRASP = General Responsability Assignment Software Patterns

Sono i pattern per l'*assegnazione di responsabilità*, e sono il **fondamento** della progettazione OO
- Libro demmerd, Applicare UMP e i pattern Luca Caibbo

### Pattern Controller
Qual'è il primo oggetto oltre lo strato UI che riceve e coordina un'*operazione di sistema*?
- Operazione di sistema = evento di input principale del sistema
- Sono i msg (verso System) che compaiono nei SSD

**Soluzione**: assegna la *responsabilità* ad una classe che rappresenta una delle seguenti scelte:
- *Sistema piccolo*: una classe che rappresenta l'intero sistema logico in una mega interfaccia
- *Sistema grande*: classe relativa al *caso d'uso* all'interno del quale si verifica l'evento (di norma si chiama \<UseCaseName>Handler o Controller)
	- Sono tanti handler

> [!important] Per la memorizzazione
> - Pensala a (Sistema piccolo), la uso solo se il sistema é piccolo!! se diventa grande diventa una god-class -> molto male.
> - Per il sistema grande, dato che é grande bisogna suddividere il lavoro a tanti Handler

## Design Pattern Classici
(In totale sono **23** dal libro della **Gang of Four**)

- **Pattern Creazionali** (creazione degli oggetti):
	- [[Factory Method]]
	- [[Abstract Factory]]
- **Pattern Strutturali** (composizione di classi ed oggetti):
	- [[Adapter Method]]
	- [[Facade Method]]
- **Pattern Comportamentali** (come classi interagiscono tra di loro):
	- [[Template Method]]
	- [[Observer Method]]
	- [[State Pattern]]

### Descrizione di un Design Pattern:
- **Nome** (una due parole)
- **Problema**:
	- Quando applicare il pattern
	- Può avere precondizioni
- **Soluzione**:
	- Descrive astrattamente gli elementi proposti e le relazioni
- **Conseguenze**:
	- Pro e contro dell'applicazione