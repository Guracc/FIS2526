### Problema
- Quando si vuole *nascondere la logica di creazione* (Perché complessa)
- Quando si vuole separare la logica di creazione dalla logica applicativa
- Perchè si vogliono introdurre strategie per la gestione della memoria
### Soluzione:
Step by step e con calma:
Come prima cosa vogliamo sollevare il client (o chi sta usando questi servizi) dalla responsabilità di dover scegliere quali oggetti usiamo. quindi creiamo una classe **Product** astratta e la usiamo per definire i sotto-prodotti.
Ora però il client ha sempre la logica di creazione (ovvero non sa cosa creare e quando), per avere ancora più loose coupling gli offriamo l'interfaccia astratta Factory, che gli fornisce solo CreateObject.
Quindi. l'unica cosa che sa il client é che chiama quello e conosce i metodi da product

### Es:
![[attachments/Pasted image 20260210202545.png]]

### Riassunto:
A differnza della [[Abstract Factory]] qua definiamo anche le **concrete factories**. l'obiettivo principale non è tanto uniformare quanto fare *information hiding*.
É legittimo definire anche solo una singola *Concrete Factory* class