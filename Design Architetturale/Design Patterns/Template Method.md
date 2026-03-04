### Problema:
Definisce *lo scheletro (template) di un algoritmo* **in un metodo**. posponendo la definizione di alcuni passi a delle sottoclassi
Implementare la parte invariante di un algoritmo una sola volta, e lasciare.
### Soluzione:
![[attachments/Pasted image 20260210220819.png]]

Nelle classi concrete **non** andiamo a overridare il templateMethod, e praticamente lasciamo dei buchi dove vogliamo lasciare la customizzazione
Si esegue l'*Inversione di Controllo*.
### Conseguenze
Tecnica fondamentale per il riuso del codice:
- Molto usata nelle librerie e **framework**
Realizza inversione del flusso
Permette di avere anche più sottoclassi concrete
- Login1, login2, login3

Importante chiarire bene quali operazioni devono essere ridefinite nelle classi:
- Parte fissa vs. parte variabile