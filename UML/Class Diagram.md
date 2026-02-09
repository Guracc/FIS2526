Il class diagram é il diagramma UML più diffuso.

é nella vista **Logica**, (dalle [[UML#Modello delle 4+1 Viste (UML)]])

Definisce (la parte statica di quello che vogliamo modellare):
- Le *classi*
- Le loro *feature*
	- *attributi*
	- *operazioni*
- Le relazioni tra classi:
	- *associazioni*
	- *aggregazioni*/*composizioni*
	- *specializzazione*/*generalizzazione*
	- *dipendenze*

Il significato di un class diagram e dei suoi elementi dipende dalle [[UML#Prospettive]]:
- *Prospettiva concettuale*
	- Classe: entità del mondo reale
	- Operazione: azione/responsabilità
		- <mark style="background: #FFF3A3A6;">Dipendente preleva lo stipendio</mark>
- *Prospettiva software*
	- Classe: Classe in un lang. OO
	- Operazione: un metodo OO
		- <mark style="background: #ADCCFFA6;">Catalog.AddElement(...)</mark>

Il concetto di **classe** è lo stesso dell'OO, una classe incapsula caratteristiche comuni ad un gruppo di oggetti.
<mark style="background: #FFF3A3A6;">Una classe genera oggetti -> create()</mark>

Oggetti connessi tra di loro possono collaborare per compiere task + complessi:
- Mediante scambio di messaggi
- Ovvero chiamando le loro operazioni

### Componenti delle Classi:
Una classe in UML è rappresentata da un rettangolo con il **nome** della classe all'interno
Possiamo aggiungere gli *attributi* e le *operazioni*
![[Pasted image 20260209181005.png]]

#### Attributi:
Visibilità nome: tipo \[molteplicità] = default {proprietà}

**Visibilità**:
- + = pubblico
- - = privato
- \# = protetto
- \~ = package
**Nome**: unica parte obbligatoria
**Tipo**:
- Tipo primitivo (int, double, char)
- Il nome di una classe definita nello stesso modello
**Default**: rappresenta il valore di default appena creato
**Proprietà** aggiuntive: es *readOnly*

es: titolo: String\[1] = "UML distilled" {read only}

### Nota su Molteplicità
> [!faq]
> Attenzione per la molteplicità

| Notazione | Significato         | Descrizione                                 |
| :-------- | :------------------ | :------------------------------------------ |
| `[1]`     | **Esattamente uno** | Obbligatorio (default se omesso).           |
| `[0..1]`  | **Opzionale**       | Il valore può essere nullo o mancante.      |
| `[*]`     | **Molti**           | Da zero a infiniti elementi (lista/array).  |
| `[0..*]`  | **Molti**           | Equivalente a `[*]`.                        |
| `[1..*]`  | **Almeno uno**      | La lista deve contenere almeno un elemento. |
| `[n..m]`  | **Intervallo**      | Numero di elementi compreso tra n e m.      |
Gli elementi di un attributo con molteplicità > 1 sono considerati come un **insieme**

### Operazioni

visibilità nome (lista parametri) : tipo-ritornato {proprietà}
- Lista parametri: direzione nome : tipo = default
	- direzione = (in) o (out) o entrambi (inout), il default è input
- tipo-ritornato è il tipo di return

### DataType
I datatype non hanno valori, sono praticamente delle abstract class
Si rappresentano come classi con lo stereotipo <\<datatype>>

![[Pasted image 20260209191934.png]]

### Associazioni:
Un'associazione rappresenta una **relazione** fisica o concettuale **tra classi**:
Le associazioni le indichiamo con una *linea piena* eventualmente con una freccia.
Inoltre specifichiamo:
- **direzione**
- **nome** (anche due se bidirezionale)
	- (oppure) ruolo, di uno dei due anche se bidirezionale
- **Molteplicità**
- **Constraints?**

Esistono anche **associazioni riflessive**

Le associazioni quindi fan vedere **di chi possiamo vedere i dati o chiamare le classi**
Inoltre meglio dividere sostanzialmente le classi
![[Pasted image 20260209192911.png]]

#### Per tradurre in Java
Associazione molteplicità 1 -> attributo
Associazione molteplicità 0..* -> HashSet
Associazione molteplicità{ordered} 0..* -> LinkedList

### ![[Object Diagram]]

### Operazioni ed attributi statici
Corrispondono a *metodi e campi static* in Java:
- **Attributi**: gli oggetto di una stessa classe *condividono lo stesso valore per un attributo* (anche chiamati attributi di classe)
- **Operazioni**: le operazioni non operano solo su una particolare istanza della classe, ma *sulla classe stessa*
	- Non dipende dagli oggetti, infatti se faccio create non opero su un oggetto, anche se non ne ho ne creo uno

![[Pasted image 20260209194851.png]]

> [!example]
> I factory é bene specificarli quando:
> - C'é una logica dietro e non é solo una creazione
> - Quando c'é polimorfismo (decido che sottoclasse dargli)


