Composizione:
**Attori**: i ruoli assunti dalle entità (persone, sistemi hardware, dispositivo) *esterni al sistema*
**Use Case**: quello che gli attori possono fare con il sistema
**Relazioni**: tra gli attori e gli use case (indica partecipazione!)
**Confini del sistema**: un rettangolo disegnato intorno agli use case per indicare i confini del sistema
## Tutti gli use case devono essere dal punto di vista dell'utente
![image.png](../../assets/image_1770482505195_0.png)
- Limiti del sistema
Quando si vuole costruire un sistema la prima cosa da fare é **stabilire** i suoi **limiti**
Cosa fa parte del sistema *da sviluppare* o no
Importante! il rettangolo delimita gli use case relativi al **nostro sistema**
- Attori
Rappresentano chi/cosa interagisce col sistema
Un attore rappresenta un ruolo che un entità esterna recita
## Tipologie**:
### Primari** (omino stilizzato a sx):
Chi ha delle mire sul sistema
Chi guadagna qualcosa dal sistema
### Secondari** (icona arbitraria a dx):
Quelli su cui il sistema ha delle mire
Chi produce qualcosa (o offre un servizio) per il sistema
- Gerarchie di Attori
![image.png](../../assets/image_1770484304322_0.png)
Cliente e Agente sono delle versioni specifiche di Acquirente
Ereditano tutte le operazioni degli altri due
- Relazioni tra use case
**Inclusione** <<include>>
Decomporre uno use case complicato (la freccia va dal generico allo specifico)
Simile alle funzioni, si fattorizza un comportamento comune in use cases e lo si richiama
*Lo use case principale senza use case incluso risulta incompleto*
![image.png](../../assets/image_1770484628499_0.png)
Negli use case template si dichiara così: [[Use Case Diagram#^referenced-block-mrg]]
**Estensione** <<extend>>
Mostra un comportamento opzionale di uno use case (va dall'alternativa al principale)
Definisce un **punto di estensione**, ma non conosce il comportamento dell'estensione. *é una delle esecuzioni alternative significative*
Lo use case di estensione é solitamente incompleto
![image.png](../../assets/image_1770485173184_0.png) {:height 352, :width 505}
Nei template [[Use Case Diagram#^referenced-block-mrg]]
**Generalizzazione** <<extend>> con freccia solida
Come negli attori, possiamo avere use case più specifici (pay by card, pay by cash) che specializzano uno più generico
Nei template (nammerda)
- Scenario
Uno scenario è una *sequenza ordinata di interazioni* tra un sistema e gli attori
Sequenza ordinata di messaggi (o passi)
Rappresenta una *particolare esecuzione* di uno use case **istanza**, e rappresenta un singolo cammino dello use case
  - Esempio:
### Uno scenario:
L'utente si autentica con carta e PIN
Il sistema ne verifica la correttezza e conferma
L'utente selezione l'importa e conferma
Il sistema controlla che l'importo sia disponibile ed eroga le banconote
Però le cose potrebbero andare diversamente
Numero o pin errati
La cifra potrebbe non essere disponibile
L'utente potrebbe non confermare o *voler richiedere la ricevuta*
Si hanno **scenari diversi** ma l'utente ha lo scopo di **prelevare del contante** che é lo use case
![image.png](../../assets/image_1770482915839_0.png)
- Descrivere uno Use Case
![$[Use Case Template]]