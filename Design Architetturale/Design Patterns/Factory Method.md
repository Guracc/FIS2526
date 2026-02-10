### Problema
- Quando si vuole *nascondere la logica di creazione* (Perché complessa)
- Quando si vuole separare la logica di creazione dalla logica applicativa
- Perchè si vogliono introdurre strategie per la gestione della memoria
### Soluzione:
- Viene definito un oggetto specifico Fractory con l'unico scopo di creare oggetti

### Es:
![[Pasted image 20260210202545.png]]

### Riassunto:
A differnza della [[Abstract Factory]] qua definiamo anche le **concrete factories**. l'obiettivo principale non è tanto uniformare quanto fare *information hiding*.
É legittimo definire anche solo una singola *Concrete Factory* class