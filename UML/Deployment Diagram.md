Vista **molto implementativa**, mostra la *relazione tra hardware e software* in un sistema SW.
Esiste un forte link tra Componente e Deploy Diagram.
![[attachments/Pasted image 20260210161941.png]]

### Nodi e Connessioni
Un **nodo** rappresenta un tipo di *risorsa computazionale*:
- Una *periferica fisica* <\<device>>
- Un *ambiente software di esecuzione*
	- Browser, VM, Docker
Una **connessione** tra nodi rappresenta un *canale di comunicazione* attraverso cui possono passare delle informazioni.
- Di norma indica il protocollo usato <\<TCP/IP>>

### Artefatti
Sono file, elementi fisici, file sorgente, documenti di design che si possono trovare ubicati.
Nel caso in cui vogliamo "portare in vita" un file sorgente per esempio dobbiamo usare <\<**Manifest**>> e collegarlo ad una **componente**


> [!WARNING] Differenza tra Nodi e Componenti
> I nodi sono gli *oggetti fisici* dove runna il nostro codice
> Le componenti sono *i prodotti software*, che come appena spiegato si possono basare su artefatti

Attenzione ulteriore, é meglio modellare come componenti le parti che stiamo implementando noi

## Esempio
![[attachments/Pasted image 20260210163529.png]]

### Tagged Values
Sono caratteristiche, quindi di norma scriviamo:
- <\<stereotype>>
	- <\<artifact>>, <\<device>>
- Nome
- {Tagged value}
	- Caratteristiche del Nodo

## Relazione tra Deployment Diagram e [[Component Diagram]]:
Data questa architettura Hardware:
![[attachments/Pasted image 20260210164009.png]]
E questa Architettura Software:
![[attachments/Pasted image 20260210164027.png]]

Possiamo anche incapsulare alcuni (o tutti) i component all'interno dei nostri nodi

Ed ecco il diagramma misto (Bismillah):
![[attachments/Pasted image 20260210164302.png]]