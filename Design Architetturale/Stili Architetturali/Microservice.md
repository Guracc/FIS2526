> In short, the microservice architectural style is an approach to developing a single applicatio as a <mark style="background: #FFF3A3A6;">suite of small services</mark> each running in its own process - <mark style="background: #FFF3A3A6;">Martin Fowler, Microservices</mark>

<mark style="background: #FF5582A6;">Microservice é l'architecture style più usato</mark>
### Monolite vs. Microservizi

Un'applicazione **monolitica** è costruita come un <mark style="background: #FF5582A6;">unico blocco indivisibile</mark>
- Tutte le funzionalità sono *parte dello stesso progetto*, eseguite nello stesso server e deployate insieme
- Se modifichiamo una parte del codice, bisogna <mark style="background: #FF5582A6;">ricompilare e ridistribuire l'intera applicazione</mark>

Un'applicazione a **microservizi** è composta da <mark style="background: #BBFABBA6;">molti servizi indipendenti</mark>, ognuno con una funzione specifica. 
Ogni microservizio:
- <mark style="background: #FF5582A6;">Ha il proprio database</mark>
- Può essere eseguito su server diversi (*headless*)
- Può essere s<mark style="background: #FFF3A3A6;">viluppato, testato, deployato e scalato indipendentemente</mark>

Le app a microservizi sono infinitamente più scalabili, se l'app cresce in un **monolita**:
- La complessità aumenta
- Difficile trovare e risolvere bug
- Difficile effettuare modifiche
- Complesso lavorare in parallelo
- Tempi estesi per il deployement

### Proprietà dei microservizi
- Ogni microservizio può essere scritto in un linguaggio di programmazione diverso
- Può avere diversi DBMS (anche di tipi diversi)

### Comunicazione e framework
- Nel system diagram scriviamo:
	- rpc = remote procedure call (all'interno delle funzioni)
- Framework:
- ![[attachments/Pasted image 20260208162113.png]]
#### GateWay e REST:
L'API Gateway espone un'interfaccia verso i client

REST = representional state transfer
Le applicazioni basate su REST utilizzano le richieste **http** per inviare e ricevere dati con il server.
<mark style="background: #FFF3A3A6;">REST utilizza HTTP per tutte le quattro operazioni CRUD</mark>

### Problemi dello stile architetturale a microservizi
- Stabilire dimensione dei microservizi
- Comunicazione tra microservizi
- Disservizi di rete
- Gestione dello schema dei DB
- Difficoltà di testing
- Maggiore consumo di risorse
