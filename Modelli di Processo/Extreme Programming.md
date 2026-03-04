Si fonda sulle *critiche ai metodi plan-Driven*:
- Il web chiede *flessibilità e velocità*
- troppo difficile capire i bisogni del cliente e formalizzarli
- Viene messa in crisi <mark style="background: #BBFABBA6;">Qualità del processo -> Qualità del prodotto</mark>
	- Programmare è un arte: non un processo industriale

![[attachments/Pasted image 20260211002159.png]]

### I principi del manifesto Agile:

| Agile                        | Plan-Driven          |
| ---------------------------- | -------------------- |
| Individuals and interactions | Process and tools    |
| Working software             | Documentation        |
| Customer collaboration       | Contract negoriation |
| Responding to change         | Following a plan     |
### XP in breve
é un processo di sviluppo per linguaggi OO ideato per *piccoli gruppi 4-20*
- Non adatto a sistemi grandi e complessi, safety-critical o con forti richieste di affidabilità
*Non* usa linguaggi di *analisi o design* (UML) ma dalla raccolta dei requisiti eseguita con **User Stories**

I **capisaldi** sono:
- Rilasci frequenti, prevede continuos integration ogni 1-4 settimane
- Il **design** si produce con metodo CRC (Class Responsibility Collaboration)
	- Si usano foglietti adesivi su cui scriviamo il nome della classe, le responsabilità e le collaborazioni
	- NOn si usano tool e neanche UML

Il design é nella *testa degli sviluppatori*, ed é tacito all'interno del software e facilmente desumibile.
Per avere sempre chiaro il design bisogna avere codice **autodocumentato** e chiaro (meaningful code)

**Non si pianifica per il riuso**, ma si sviluppa nel modo più semplice possibile (KISS)
Think by example, si inizia con un esempio concreto e poi si generalizza.

#### Note sul teamwork
- **Collective code ownership**, tutti vedono il codice di tutti
- Tutti i programmatori devono attenersi alle stesse **code conventions**
- Pair programming
	- Il meno esperto scrive il codice
	- Il senior osserva e commenta
	- I componenti della coppia cambiano di volta in volta
	- permette:
		- revisione **continua**
		- training
		- Ogni modulo è conosciuto da due persone

### Test driven development
Per ogni classe sono scritti casi di test *definiti prima del codice stesso*
- Test driven development
Ad ogni modifica della classe tutti i test sono eseguiti e devono essere **tutti superati**

Per mantenere il codice meaningful bisogna refactorarlo spesso, uno dei principi per l'XP è "Once and Only Once". se due segmenti di codice fanno la stessa cosa devono essere unificati
La ristrutturazione continua è possibile perchè si dispone di unit tests

Sono previsti dei **test funzionali di accettazione** basati sulle user stories e concordati con il cliente
- Verificano che le user stories sono implementate correttamente
Durante lo sviluppo possono anche non essere superati al 100%. la percentuale di test superati è un *indice* di del progresso
