![[attachments/Pasted image 20260210151351.png]]

é praticamente come i **FlowChart**, descrivono **come viene svolta** un'attività relativa ad una qualsiasi entità.
"come viene svolta" = qual'é il *flusso di azioni* che devono accadere (o che non accadono).
- Quali azioni
- in che ordine
Anche **più di una entità contemporaneamente**:
- In un processo di business *gestione ordine*
	- Il cliente manda l'ordine
	- la ditta lo riceve
	- la ditta controlla se la merce é in magazzino
	- la ditta prepara il pacco e la fattura

### Componenti
#### Nodi Azione:
- Possono espresse in modo informale, col codice o invocare un'operazione di una classe
- Possiamo anche invocare un'altra attività: 
	- ![[attachments/Pasted image 20260210153439.png]]
	- Anche chiamato **rake**:
		![[attachments/Pasted image 20260210153553.png]]
> [!danger]
> Un nodo azione viene eseguito solo quando sono presenti i token su tutti gli archi in entrata (ovvero abbiamo tutti i risultati dei flussi in entrata)
#### Nodi iniziali e finali
Uguale al sequence diagram, deve esserci **un solo nodo inziale** e **zero o più nodi finali**