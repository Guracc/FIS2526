![[attachments/Pasted image 20260210103927.png]]
%% Begin Landmark %%
- **attachments**

- [[Activity Diagram]]
- [[Class Diagram]]
- [[Communication Diagram]]
- [[Component Diagram]]
- [[concetto di profilo]]
- [[Deployment Diagram]]
- [[Diagrammi di Interazione]]
- [[Object Diagram]]
- [[Package Diagram]]
- [[Sequence Diagram]]
- [[State Machine Diagram]]

%% End Landmark %%

**I più utilizzati sono:**
- [[Class Diagram]]
- [[Activity Diagram]]
- [[Sequence Diagram]]
- [[Use Case Diagrams]]
- [[State Machine Diagram]]

UML o *Unified Modeling Language* é una famiglia di notazioni grafiche utili a supportare la descrizione e la progettazione dei sistemi software

Standard OMG (Object Management Group), un consorzio di aziende IT non profit che crea standard nel contesto IT

UML non é *legato a UP*, può essere usato in qualsiasi modello di processo.

Modi in cui usare UML:
- **Abbozzo** (Sketch)
	- aiutare la comunicazione e la discussione
	- *Tool* = DrawIO
- **Blueprint** (Progetto dettagliato)  
	- Fornire un modello completo da implementare
	- *Tool*: UML modeler (<mark style="background: #BBFABBA6;">Visual Paradigm</mark>, Papyrus)
- **Linguaggio di programmazione**:
	- Fornire un modello eseguibile
	- *Tool*: UniMod / WebRatio

### Prospettive
- **Prospettiva software**:
	- Gli elementi rappresentati sono *elementi di un sistema software*
	- Serve per *descrivere il design di un sistema software* o per documentarlo
- **Prospettiva concettuale**:
	- Gli elementi rappresentati sono *concetti del dominio*
	- Serve per modellare il *dominio del business e i processi*
#### Modello di dominio:
> É una rappresentazione visuale di classi concettuali o di oggetti del mondo reale di un dominio [Fowler]

Utile per chiarire i concetti del dominio nel quale il software si inserirà, ispirare nomi di alcune classi e attributi e come *punto di partenza* per la progettazione del sistema

Il modello di dominio si può **Istanziare** creando il diagramma degli *oggetti di dominio*

### Perché studiare UML

È uno standard, e svolge la funzione di *lingua franca* nel mondo ICT.
Indispensabile per le figure di *Analista* e *Progettista* software.

L'approccio **blueprint** è poco usato nell'industria.
- Complesso per i progettisti più bravi
- Difficile perché il *modello non si può testare*
Non esistono studi empirici che provano che l'approccio blueprint sia il migliore

> I progetti dettagliati (blueprint) sono troppo complessi da realizzare e rallentano il processo di sviluppo - M. Fowler


## Notazione e meta-modello

UML definisce una famiglia di notazioni ed un meta-modello
- **Notazione** = sintassi grafica del linguaggio
	- Mette insieme gli elementi del meta modello, notazione dei diagrammi
- **Meta-modello** = definisce i concetti stessi del linguaggio
	- Cos'é una classe, un attributo, un'operazione
L'impatto del meta modello sulla notazione é quasi nullo se usiamo UML per sketch.
*Possiamo vivere anche senza meta modello*

In UML un sistema viene descritto utilizzando diverse *viste* e *diagrammi*:
- Le **viste** sono un particolare aspetto di un sistema SW dal punto di vista di un ruolo
- I **diagrammi** presentano una *view/subview*

Chiamiamo **Modello** un insieme di diagrammi che descrivono aspetti diversi dello stesso sistema SW
#### Modello delle 4+1 Viste (UML)

Citato da **Philippe Kruchten**

| Vista            | Ruolo           | Obiettivo (Sintesi)                     | Diagrammi Tipici                                                                                         |
| :--------------- | :-------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| **Logica**       | Architetti      | Struttura funzionale e astrazione dati. | [[Class Diagram]], [[Object Diagram]]                                                                    |
| **Processo**     | Integratori     | Flussi dinamici, runtime e prestazioni. | [[Diagrammi di Interazione]], [[Activity Diagram]], [[State Machine Diagram]], [[Communication Diagram]] |
| **Sviluppo**     | Programmatori   | Organizzazione moduli e file sorgente.  | [[Component Diagram]], [[Package Diagram]].                                                              |
| **Fisica**       | Sistemisti      | Distribuzione su hardware e reti.       | [[Deployment Diagram]]                                                                                   |
| **Scenari (+1)** | Analisti/Utenti | Requisiti e comportamento esterno.      | [[Use Case Diagrams]]                                                                                    |

---
> [!INFO] **Il Modello**
> Viste sovrapposte (problema di consistenza)
> Viste incomplete (completezza)

### UML nel processo

![[attachments/Pasted image 20260209115028.png]]

Vediamo come alcuni Diagrammi UML vengono utilizzati due volte (sia come Prospettiva Software) che Prospettiva Concettuale, per esempio:

![[attachments/Pasted image 20260209115123.png]]

## UML non é abbastanza

Nonostante esistano tanti tipi di diagrammi UML, non sono esaustivi, esistono **due soluzioni**:
1. Si cerca o si produce un "Estensione" di UML con i **profili**
2. Si usano *diagrammo non UML
	1. M.Fowler: "non esitare a farlo se UML non ne comprende uno adatto al vostro scopo"
	2. Però si perde standardizzazione

### I Profili
UML si può estendere tramite il concetto di profilo per avere la possibilità di specificare particolari *domini applicativi* o *tipologie di app*
- Domini: ferroviario, spaziale
- Tipologia: app WEB, embedded

Un profilo è costituito da:
- **Stereotipi**: elementi aggiuntivi modificando quelli esistenti
- **Vincoli aggiuntivi**: per *vietare* l'uso di alcuni elementi nel linguaggio
- **Informazioni semantiche aggiuntive**: relative agli elementi aggiuntivi

![[attachments/Pasted image 20260209115557.png]]

## Legalità di UML

L'unico UML legale é quello definito dalla specifica del linguaggio **Documento OMG**. Si adottano convenzioni particolari (*UML Normativo*).

Però come dice Fowler, "Uno, due molti UML", l'*UML Convenzionale*, ovvero quello usato da tutti non rispetta lo standard e si aggiunge ai diagrammi la scritta "Non normativo"
- Fowler dice che è meglio capirsi che rispettare lo standard

Qualsiasi info in UML può essere soppressa:
- L'assenza di qualcosa non dimostra nulla


%% Begin Waypoint %%
- **[[UML]]**
	- [[Activity Diagram]]
	- [[Class Diagram]]
	- [[Communication Diagram]]
	- [[Component Diagram]]
	- [[concetto di profilo]]
	- [[Deployment Diagram]]
	- [[Diagrammi di Interazione]]
	- [[Object Diagram]]
	- [[Package Diagram]]
	- [[Sequence Diagram]]
	- [[State Machine Diagram]]

%% End Waypoint %%