# Requisiti Software

> Un requisito software descrive *qualcosa* che il sistema dovrà fare, o un *vincolo* a cui deve sottostare.

> "La parte più complessa nella realizzazione di un sistema software consiste nel **decidere cosa realizzare**" - Fred Brooks

> "Aggiungere personale ad un progetto SW in ritardo significa solo aumentare il ritardo."

## Importanza dei Requisiti
Secondo un report IBM, rimuovere un difetto originato nei requisiti durante la fase di testing è **15 volte più costoso** che correggerlo subito. I difetti dovrebbero essere scoperti il più presto possibile.

![image.png](../assets/image_1770475025601_0.png)

## Categorizzazione dei Requisiti

### Requisiti Utente (Definition)
- Descritti in *linguaggio naturale*.
- Scriti per e con il cliente (usati anche come forma di contratto).
- Descrivono le funzionalità del sistema dal punto di vista dell'utente.

### Requisiti di Sistema (Specification)
- Descrivono in modo *dettagliato* le funzionalità del sistema.
- **Scritti per gli sviluppatori**.
- Usano linguaggio naturale strutturato (template), specifiche algebriche o UML.
- Di norma linkano ai requisiti utente.

### Requisiti Funzionali
- Descrivono le *funzionalità ed i servizi* forniti dal sistema.
- Indipendenti dall'implementazione.

### Requisiti Non-Funzionali
- Definiscono *vincoli sul sistema* (prestazioni, linguaggi, piattaforme, etica, ecc.).

![image.png](../assets/image_1770475186228_0.png)

---

## Requirements Engineering
Scopo principale: *creare e mantenere aggiornato* un **documento dei requisiti**. È un processo iterativo che comprende sviluppo e gestione.

### [[Fasi del development]]
- **Elicitation**: Estrazione dei requisiti.
- **Analysis**: Analisi di fattibilità e conflitti.
- **Specification**: Documentazione formale.
- **Validation**: Verifica con il cliente.

### [[Fasi del Management]]
- Mantenere un agreement con il cliente.
- Controllare i requirements baseline.
- Gestire i cambiamenti (change management).
- Mantenere i requisiti consistenti con i piani.

---

## Comunicazione e Stakeholder
*Elicitation* mette in comunicazione realtà molto diverse.

### Attenzione a:
- **Glossario**: Definire i termini per evitare ambiguità (Data Dictionary).
- **Assunzioni**: Esplicitare ciò che si dà per scontato.
- **Chiarezza**: Evitare verbosità e mancanza di precisione.

### Il Glossario (Data Dictionary)
- Spiegazione dei termini tecnici.
- Riduzione dell'ambiguità.
- Espansione degli acronimi.

---
**Approfondimenti:**
- [[Proprietà dei requisiti]]
- [[Documenti dei requisiti]]
- [[Use Case]]
- [[Screen Mockups]]
