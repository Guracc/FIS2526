# Use Cases

Ideato da *Ivar Jacobson*.

## Cos'è un Use Case?
È una tecnica per:
- **Esprimere requisiti funzionali** di un sistema.
- Descrivere il sistema dal punto di vista dell'utente (**black box**).
- È totalmente indipendente dal mondo Object Oriented.

## Caratteristiche
- **Tecnica non visuale**: Il cuore dell'Use Case è il testo, spesso formattato tramite un [[Use Case Template]].
- **Tecnica visuale**: Il **[[Use Case Diagram]] (UML)** fornisce una vista d'insieme.

### Scopi
- Esprimere i requisiti funzionali dal punto di vista dell'utente.
- Descrivere l'*interazione* tra il sistema e gli **Attori** (entità esterne).

---

## Utilizzo e Applicazioni
- **Elicitation**: Metodo per estrarre requisiti dal cliente.
- **Testing**: Utili per progettare i test cases.
- **Design & Planning**: Aiutano nella prioritizzazione e nello sviluppo.

### Quando NON usarli
- Sistemi con requisiti prevalentemente non funzionali o specifiche tecniche pure.
- Sistemi basati su algoritmi complessi con poca interazione.
- Sistemi senza interfaccia utente (no GUI).

---

## Errori Frequenti
- Descrivere funzionalità interne del sistema (ricorda la "black-box").
- Abusare di `extend` e `generalizzazione`.
- Confondere il **cosa** con il **come**.
- **Scomposizione funzionale**: Evitare di dividere eccessivamente gli use case in sottolivelli inutili.
- *Consiglio per l'esame*: Mantenere circa 3-4 use case per attore.

---
**Vedi anche:**
- [[Use Case Template]]
- [[Use Case Diagram]]
