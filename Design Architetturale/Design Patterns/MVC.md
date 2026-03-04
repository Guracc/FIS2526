É un pattern (stile) architetturale:
- granularità maggiore rispetto ai design pattern
- I design pattern risolvono problemi di LLD
- MVC definisce uno stile architetturale di un'applicazione

Divide un'applicazione con GUI in tre *tipologie di componenti*:
- **Model**: contiene i dati e le funzionalità base
- **Views**: l'interfaccia per gli utenti
- **Controller**: gestiscono le richieste degli utenti

Praticamente é come un [[Three-Tier Client-Server]]:

### Struttura:
![[attachments/Pasted image 20260210221552.png]]
Il model ha già tutti gli endpoint **observer** pre-impostati.
Il model chiama observer.notify, che manda un messaggio alla view ed al controller.
se sono subscribati! ricevono i messaggi e vedono se agire o no.