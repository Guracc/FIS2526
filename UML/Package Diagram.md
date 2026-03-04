Un **package** in UML è un *costrutto* che permette di prendere un numero arbitrario di elementi UML e *raggrupparli* insieme.
- Elementi UML = classi, casi d'uso, modelli UML
- Principalmente li vediamo come contenitori di classi

Un package può contenere sia elementi (classi tipo) che sotto-package, (si creano delle gerarchie) 

> [!info] Concetto simile ai package dei linguaggi di programmazione
> Librerie, package di Java. ci si intende.
> Però in UML è più generale

### Metodi di rappresentare i Package
![[attachments/Pasted image 20260210170041.png]]

### Visibilità
![[attachments/Pasted image 20260210170101.png]]

### Dipendenze:
I package diagram descrivono i package e le dipendenze, frecce direzionate senza <\<stereotypes>>

Esempio:
	![[attachments/Pasted image 20260210170351.png]]
- In questo caso <mark style="background: #FFF3A3A6;">Bank dipende da Accounting</mark>. Ovvero Esiste *almeno una classe che dipende da una classe* che é in **Accounting**
	- La classe in accounting deve essere public!!

## Principi di buona progettazione
- High Cohesion
	- Un package deve svolgere (idealmente) *un solo compito preciso*
- Low Coupling
	- I package devono dipendere il meno possibili l'uno dall'altro
- Common Reuse principle
	- Se dipendo da un package, dovrei idealmente usare _tutte_ le classi al suo interno
- Acyclic Dependency principle (**no cicli**)
	- La struttura delle dipendenze tra i package deve essere un **Grafo Aciclico Diretto (DAG)**. Non devono esserci cicli

> In un sistema medio-grande, un diagramma dei package è una delle cose più utili per tenere sotto controllo la complessità strutturale del codice #quote

![[attachments/Pasted image 20260210170915.png]]

Esistono anche diagram misti, come il Use Case Package Diagram