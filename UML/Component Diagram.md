Il termine componente assume un significato diverso a seconda della piattaforma, ambiente, sistema che consideriamo

> [!note] Componente in UML
> Modular unit with well-defined interfaces that is replaceable within its enviroment

Una **scatola nera** il cui comportamento esterno è completamente definito dalle sue **interfacce**.
- Sono *rimpiazzabili* e *componibili*
I componenti sono **entità logiche** che sono realizzate da **artefatti** (entità fisiche):
- Componente WebRatio: realizzato tramite file JAR
- Servizio Web REST: realizzato tramite Jersey
- Microservice realizzato con Boot

Il **Diagramma delle componenti** mostra le *componenti* che costituiscono il sistema e le *dipendenze tra di esse*.
Sono utili per **rappresentare l'architettura software** (High Level design) di un sistema.

![[attachments/Pasted image 20260210160052.png]]

### Componenti vs. classi
Perché si usano le componenti *per descrivere L'HLD* o architettura di un sistema SW?
Le classi sono componenti di grana troppo fine.

### Notazione:
Un **componente** è mostrato come un rettangolo con <\<component>> oppure l'icona ![[attachments/Pasted image 20260210160204.png|24]].

Le **interfacce** sono raffigurate come lollipop e socket, uguali al [[Class Diagram#Notazione Lollipop e Socket]].
![[attachments/Pasted image 20260210160437.png]]


