# Fasi dello Sviluppo Software

## Requirements Phase
- Raccolta, analisi e specifica dei [[Requisiti Software]].
- Definizione di **che cosa** il sistema deve fare (e non **come**).
- **Deliverables**:
    - **Definition**: più informale (Linguaggio naturale o use cases).
    - **Specification**: più rigorosa (es. Linguaggio Z).

## Design Phase
- Definizione dei *componenti del sistema* e delle relazioni tra essi.
- **High Level Design**: Architettura generale.
- **Low Level Design**: Definizione della *struttura interna delle componenti*.
- Il design deve essere il più astratto possibile (indipendente da linguaggio o piattaforma).
- **Deliverables**:
    - **Linguaggio UML**.
    - > **Documentazione**: Documento dei requisiti + High Level Design + Low Level Design + Test Plan + ...
- *Nota su **ExTex**:* Simile a LaTeX ma per diagrammi e chart.

## Implementazione / Codifica
- Codifica in un linguaggio di programmazione.
- Se il design è dettagliato, questa fase può essere meccanica (nel **model driven development** viene quasi abolita).
- Nei metodi agili rimane una fase creativa.
- **Deliverable**: Codice del sistema.

## Testing
- Procedimento sistematico usato per individuare **failure**.
- Eseguire il software e valutare se il comportamento rispetta i requisiti.
- **Deliverable**: Test Plan & Test Report.

## Delivery & Manutenzione
- **Delivery**: Consegna, installazione e istruzione degli utenti (manuali).
- **Manutenzione**: Attività per mantenere operativo il sistema dopo la consegna:
    - Rimediare ad errori (bug fixing).
    - Migliorare il sistema o adattarlo.
    - Aggiungere o modificare funzionalità.


%% Begin Waypoint %%
- **[[Sviluppo Software]]**
	- [[Fasi del development]]
	- [[Fasi del Management]]

%% End Waypoint %%