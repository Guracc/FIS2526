# Strumenti e Tecnologie Software (Tools)

Questo documento raccoglie in modo esaustivo tutti i tool, le piattaforme e le tecnologie trattati durante i laboratori e le lezioni, categorizzati per argomento.

## 1. Sviluppo e IDE
Strumenti di base utilizzati per la scrittura, il refactoring e il debugging del codice.

- **Visual Studio Code (VS Code)**: L'ambiente di sviluppo (IDE) principale utilizzato durante i lab per scrivere codice, eseguire refactoring automatici (es. *Extract Method*, *Rename Variable*), eseguire test e ospitare plugin (come *Draw.io*, *SonarQube for IDE*).
- **IntelliJ IDEA / Eclipse**: Menzionati più volte come IDE professionali alternativi in cui è possibile integrare i medesimi plugin visti a lezione (es. SonarLint, DesigniteJava, ecc).

## 2. Ingegneria dei Requisiti e Design (UML & Prototyping)
Strumenti utilizzati per modellare i requisiti, definire l'architettura del sistema e progettare le interfacce utente.

- **Draw.io** (Plugin VS Code & Standalone): Software di disegno vettoriale utilizzato per creare *Use Case Diagram* in maniera rapida e informale. È inteso per usare l'UML come "Sketch" (strumento per pensare e comunicare idee rapidamente).
- **Visual Paradigm (Community Edition & Online)**: Strumento professionale e rigoroso per la creazione di diagrammi UML (*Class Diagram*, *Sequence Diagram*, ecc.). A differenza di Draw.io, mantiene un "Modello" sottostante condiviso; l'UML funge da "Blueprint" coerente tra i vari diagrammi. La versione *Online* permette di disegnare diagrammi via web, ma senza salvataggio per utenti non registrati.
- **Pencil Tool**: Software open-source per il *GUI Prototyping*. Utilizzato per creare *Screen Mockups* (prototipi delle interfacce utente) sfruttando i suoi "Stencil" predefiniti per componenti Web, Desktop e Mobile.
- **Class Visualizer**: Strumento standalone che prende in input il bytecode Java (`.jar` o file `.class`) e genera automaticamente i *Class Diagram* UML completi. È utile per navigare tra dipendenze, associazioni e gerarchie a partire da codice già scritto.

## 3. Software Quality, Refactoring e Analisi Statica
Tool finalizzati all'ispezione del codice e del design senza l'esecuzione del programma, per rilevare *smells*, vulnerabilità e calcolare metriche.

- **SonarQube for IDE (ex SonarLint)**: Plugin per l'editor che analizza il codice localmente e in tempo reale. Il suo scopo è leggere il codice mentre lo si scrive, segnalando *code smells*, bug, vulnerabilità note (*Security Hotspots*) e calcolando la **Complessità Cognitiva**.
- **SonarQube Server**: Piattaforma centralizzata per l'analisi approfondita dell'intero progetto. Mostra una dashboard dettagliata per monitorare il *Debito Tecnico*, le metriche storiche e la *Test Coverage*, integrandosi nativamente nei processi di CI/CD e DevOps.
- **DesigniteJava**: Strumento standalone (`.jar`) utilizzato per misurare la qualità del design Object-Oriented. Produce report CSV con metriche architetturali e di design (come l'accoppiamento e il calcolo del `LCOM` per la coesione) e rileva violazioni di design/architettura.
- **PMD / Checkstyle**: Citati come tool di base focalizzati sul controllo delle convenzioni di stile e bug sintattici.
- **Structure101 / Understand**: Citati come tool professionali ed enterprise per la *Design Analysis*.
- **ObjectAid / CodeMR / Socomo**: Citati come estrattori UML e visualizzatori grafici alternativi per studiare l'architettura.
- **Stan4J**: Tool storico (oggi chiuso) basato su Eclipse, utilizzato in passato per calcolare i *tangle* (dipendenze cicliche tra package).

## 4. Software Testing, Build e Analisi Dinamica
Strumenti necessari per l'automazione dei test, l'esecuzione del codice e la gestione del ciclo di vita del software.

- **JUnit (v5/v6)**: Framework di riferimento in Java per l'implementazione e l'esecuzione di *Unit Test* automatizzati. Permette di abbandonare i test manuali via `main()`, offrendo asserzioni (es. `assertEquals()`, `assertTrue()`) e annotazioni (es. `@Test`, `@BeforeEach`, `@AfterEach`, `@ParameterizedTest`).
- **Test Runner for Java**: Estensione per VS Code necessaria per ottenere l'interfaccia grafica di gestione, esecuzione e debug dei test JUnit (visualizzazione verde/rosso dei risultati).
- **JaCoCo**: Strumento di *analisi dinamica* (eseguito a runtime) menzionato per misurare e calcolare la *Test Coverage* (la porzione di codice coperta ed eseguita dai casi di test).
- **Maven / Gradle**: Sistemi di *Build Automation* essenziali. Maven è stato richiesto per la gestione e la build del progetto "VideoStore" per il refactoring, mentre Gradle è stato citato per spiegare il meccanismo con cui *Class Visualizer* risolve le librerie esterne.

## 5. Altri Tool Menzionati
- **ChatGPT**: Menzionato per il suo utilizzo nella generazione automatica di tabelle riassuntive sui tool di analisi statica.

---
**Vedi anche:**
- [[Fasi dello sviluppo Software]]
- [[Modelli di Processo]]
- [[Sviluppo Software]]
- [[DevOps]]
