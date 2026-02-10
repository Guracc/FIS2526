**Indicatori** che qualcosa nel codice non va bene:
- Indicatore *non certezza*
- Potrebbe essere solo stile, o che riduce understanding
- Spesso i tool (**SonarCube**, SonarLint) ci indicano quali sono i code smell presenti
	- *Stan4J* dice quando un metodo è *troppo lungo*

### Esempi di code smells:
- **Troppo codice**:
	- Long method
	- Large class
	- Duplicated code
	- Dead code
	- Long parameter List
- **Non abbastanza codice**
	- Classes with little code
	- Data class
		- Solo getter e setter
	- Empty catch clauses
- **Excessive commenting**

I cloni software é un problemone, di norma il 5-20% del software è duplicato
- Bug propagation e problemi di manutenzione

Dopo che abbiamo trovato lo smell dobbiamo determinare quale [[Refactoring]] method applicare. (Forte collegamento con Software Testing automatizzato)