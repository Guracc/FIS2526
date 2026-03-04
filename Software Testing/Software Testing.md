> [!info]Cos'é il Software Testing
> É una **procedura sistematica** che prevede l'esecuzione di un sistema software (SUT) con l'intento di trovare *failure* e fault associate

### Error, Fault e Failures
- L'**errore** è commesso da uno sviluppatore
	- Errore di battitura
	- Errore concettuale
- **Fault (Bug/Defect)** errore semantico o sintattico nell'applicazione (pezzo di codice sbagliato)
- **Failure** punto di fallimento, ovvero l'effetto che ho

Il fault può rimanere all'interno del programma finchè non viene inserito un input che sollecità l'istruzione che lo contiene, rivelandolo

### Debugging
Il software testing **rivela le failure**

Il **debugging** é il processo di trovare le bug/fault a partire dai *failure* e rimuoverlo

Le fasi sono:
- Fault localization (Testing e Debugging)
- Fault removal (Fixing)

### Difficoltà del testing
Il testing **esaustivo** è non realizzabile nei casi reali
- Per questioni di tempo!
- Bisogna quindi trovare **pochi e buoni** input nel dominio di tutti gli input possibili
	- Buoni = con alta probabilità di trovare le fault

Per trovare i buoni input ci basiamo su due categorie:
- [[Black Box Testing]]
	- Chiamato anche **functional testing**
	- Gli input sono generati a partire dai *requisiti*
- [[White Box Testing]]
	- Basato su una conoscenza sul System Under Test e della sua struttura
	- Chiamato anche **structural testing**

> [!info]Definizione testcase e testsuite
>- Un TestCase é un insieme di input e output attesi per uno scopo particolare
>- La testSuite é una collezione di TestCases

### Tipologie di Testing
- **Unit Testing**
	- Di norma approccio [[White Box Testing]], e viene testata dallo *sviluppatore*, isolandola il più possibile dal resto
- **Integration Testing**
	- I moduli/componenti sono testati insieme
	- Viene testato come comunicano i moduli e le info scambiate
	- La fonte di errori di norma sono le *interfacce*
- **System Testing**
	- Il **Testing Group** verifica che il sooftware soddisfa i requisiti di sistema e anche i bisogni dell'utente
		- System Functional Testing
		- Acceptance Testing
		- Di solito **black box**
- **Regression Testing** (manutenzione)
	- Tutte le volte che si effettua una modifica c'é il rischio di side effect
	- é per verificare che non ci siano state delle regressioni (side-effects) delle nostre modifiche al codice

![[attachments/Pasted image 20260210233401.png]]

### Altre Nozioni
[[JUnit]] = Framework per Testing Automatizzato


