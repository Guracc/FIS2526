> [!danger]Libri demmerda
> Refactoring: Improving the design of existing code
### Definizione Refactoring:
Una *riorganizzazione*, *ristrutturazione del codice*
Ma **non**:
- Fixare i bug
- cambiare il linguaggio
- stravolgere il design
- cambiare la piattaforma

### Come convivere con un legacy ststem?
Generando la documentazione o modificando il codice
**Obiettivo:** migliorare la qualità del SW e contenere i costi

Approcci principali:
- Redocumentation
- Restructuring/Refactoring
- Reverse Engineering
- Re-engineering

### Perchè e quando fare refactoring?
- Migliore readability e maintainability
	- E quindi extensibility
- Complessità ridotta
- Technical debt ridotto
- Performance incrementata

Non **bisogna pianificarlo** ma bisogna farlo quando:
- Si vuole aggiungere una nuova funzionalità
- Quando si *fixa un bug*
- Quando viene rilevato un [[Code Smells]]
- Il più spesso possibile

> [!danger] Il ritmo del refactoring
> 1. Identifica code smells
> 2. Modifica (*piccola*) del codice
> 3. Compila
> 4. Esegui i test

Gli IDE di norma hanno refactoring semplici, esistono anche tool e plug-in che **suggeriscono** refactoring più complessi:
- JDeodorant
- ReSharper
- Github Copilot

%% Begin Waypoint %%
- **attachments**

- **Refactoring Complessi**
	- **attachments**

	- [[Replace Conditional with Polymorphism]]
	- [[Replace Inheritance with Delegation]]
	- [[Separate Domain from Presentation]]
- [[Code Smells]]
- [[Extract Class]]
- [[Extract Method]]
- [[Move Method]]
- [[Replace parameter with Method]]
- [[Replace Temp with Query]]

%% End Waypoint %%
