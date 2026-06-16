Vedi anche: [[Fasi dello sviluppo Software]]

## Recap
- **Processo**: insieme strutturato e organizzato di *attività*.
- Considerare il software come qualsiasi altro prodotto, *focus sul processo di sviluppo*.
> - Un modello di processo deve dire: **cosa faremo dopo**, **per quanto tempo**. (**Barry Bohem**)

- Obiettivo: **Dare ordine, controllo e ripetibilità**.

## Introduzione
Un **Modello** di sviluppo è un'astrazione/semplificazione del **processo di sviluppo**.

### Prescrittivo vs Adattivo
- **Prescrittivo**: più regole da seguire.
- **Adattivo**: meno regole da seguire.
- *Non esiste un consenso univoco sulla tecnologia adottata.*

Compito dei **Manager Aziendali** (CEO, CTO, PM)

---

## Modelli (ordine cronologico)

### [[Code and Fix]]
- Si arriva al codice finale "per tentativi".
- Può essere usato in progetti piccoli (*LOCs < 1500*).
- *Non è un modello di processo vero e proprio.*

### [[Waterfall]]
- *Il primo modello di sviluppo.*
- Mette in cascata i passi tradizionali dello sviluppo di un sistema:
    1. Requirements
    2. Design
    3. Implementation
    4. Verification
    5. Maintenance

| **Pregi**                                                 | **Difetti**                             |
| --------------------------------------------------------- | --------------------------------------- |
| Enfasi su *analisi dei requisiti* e *progetto di sistema* | Lineare e rigido                        |
| Pospone l'implementazione dopo avere un buon piano        | Niente feedback tra fasi                |
| Disciplina e pianificazione (sviluppo a fasi)             | No sviluppo parallelo                   |
| Applicabile se i requisiti sono chiari e stabili          | *Unica data di consegna*                |
|                                                           | Viene prodotta molta documentazione<br> |

#### Varianti
- **Waterfall con prototipazione**: Prima di iniziare con il deployment si crea un **prototipo usa e getta**.
- **Waterfall con feedback e iterazioni**: Si può tornare indietro a fare design o altro.

### [[V-Model]] (Variante del waterfall)
- Enfasi sulle **fasi di testing**.
- Forte parallelismo: 
![image.png](../assets/image_1770461469478_0.png)
- Ogni controllo fatto a destra porta ad un rifacimento di quanto fatto a sinistra.
- Non solo *I casi di test* vengono progettati insieme alla progetatzione del progetto

#### Difetti
- Il cliente non sa esattamente cosa vuole all'inizio dello sviluppo.
- I requisiti cambiano col tempo.
- Il cliente deve essere paziente.
- *Errore in fase iniziale può avere conseguenze disastrose.*

---

## Modelli Evolutivi
> Sviluppare un'implementazione iniziale, esporla agli utenti e raffinarla attraverso successivi rilasci del SW.

### [[Modelli a Prototyping]]
- Realizzazione di un *prototipo funzionale del sistema*.
- Prototipi usa e getta sviluppati in linguaggi di alto/altissimo livello.
- Meno efficienti come prestazioni e limitati nelle funzionalità (solo quelle necessarie).
![image.png](../assets/image_1770467352816_0.png)

### [[Modelli iterativi-incrementali]]
- Sviluppo di varie *release* di cui solo l'ultima è completa.
- Possiamo individuare funzionalità da rilasciare al cliente per ogni release.
- Dopo la prima release si *procede in parallelo* tra sviluppo e feedback.

![[Pasted image 20260616150401.png]]
#### Incrementale
- Basato sulle *release*.
- Richiede tanta pianificazione (quali funzionalità dare all'iterazione successiva).
- **Criteri di priorità**:
    - Funzionalità ad *alto rischio*.
    - *Massimizzare il valore* dando prima le funzionalità più usate.
    - [[Fasi del development#2. Requirements Analysis|Metodo Moscow]]

#### Iterativo
- Da subito sono presenti tutte le funzionalità e vengono raffinate/migliorate col tempo.

---

## [[Modello a Spirale]]
- Ideato da *Barry Bohem*.
- *Approccio più realistico* per sistemi complessi e di grandi dimensioni.
- Approccio evolutivo, iterazioni continue fra cliente e developer.
- Modello **Risk Driven**.
- Deve essere completato con altri modelli nella fase di Engineering:
    - Waterfall (con le modifiche o puro).
    - V Model (per system **critical**!).

### Definizione di Rischio
- *Circostanza potenzialmente avversa*.
- Ogni scelta/decisione -> Rischio.
- **Caratteristiche nella valutazione di un rischio**:
    - Gravità delle conseguenze.
    - Probabilità che si verifichi la circostanza.

### Fasi del modello a spirale
1. **Planning**: Identifica gli obiettivi in termini di qualità da ottenere. Identifica le alternative (e i vincoli imposti dalle alternative).
2. **Risk analysis**: Basata sulle richieste iniziali e sulle reazioni del cliente. *Termina con decisione go-no go* (si può cancellare il progetto).
3. **Go, no-go decision**
4. **Engineering**: (*scelta del modello di sviluppo*)
    - Initial Prototype
    - Next Level Prototype
    - Engineered System
5. **Customer Evaluation**: Feedback dal customer.

---

## [[Unified Process - UP]]
- Unificato i metodi di sviluppo da *Booch, Rumaugh e Jacobson*.
- Sviluppo di sistemi ad oggetti con *Notazione UML per tutto il processo*
- Supportato da Tool Visuali in ogni fase.
- Guidato da *Use Case*.
- Incorpora i lati positivi del Modello a Spirale.
![image.png](../assets/image_1770472225342_0.png)

### Fasi
- **Inception**: Studio di fattibilità e Risk Analysis.
- **Elaboration**: Comprensione del dominio e problema, Use case della release, Architettura del sistema.
- **Construction**: Design UML, Codifica e Testing del Sistema.
- **Transition**: Deploy del progetto, Training e Testing dagli utenti fidati.

#### Note
- Essenzialmente le fasi vengono shiftate e accoppiate: Design ed Implementazione accorpate, Testing e Delivery accorpate.
- All'interno di ogni fase avremo le attività tipiche dello sviluppo software (Requisiti, Analisi, ecc.).

---

## [[Sviluppo basato sui componenti]]
- Sistemi software prodotti per composizione.
- Modello che va nella direzione del *riutilizzo del software*.
- Compriamo il software su un *marketplace*.
![image.png](../assets/image_1770472651107_0.png)
- **Tradeoff**: dobbiamo *modificare i requisiti del cliente* in base ai prodotti software disponibili.
- **WebRatio**: marketplace

---

## Metodi Plan-driven Vs. metodi agili

| Plan Driven | Agili |
| --- | --- |
| *Processi ben definiti* e passaggi standard | *Programmare come "arte"* (craft) |
| Importanza della documentazione | Più importante soddisfare il cliente che seguire un piano |
| **Esempi**: Waterfall, V-Model, spirale, UP | **Esempi**: XP, Scrum, Crystal |
| Sistemi grandi o safety-critical | Sistemi e team piccoli, tempi rapidi |

---
Vedi anche: [[DevOps]]


%% Begin Waypoint %%
- **[[Modelli di Processo]]**
	- [[DevOps]]
	- [[Extreme Programming]]

%% End Waypoint %%