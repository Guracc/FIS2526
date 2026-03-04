I **dati condivisi** sono mantenuti in un *database centrale* a cui hanno accesso tutti i sotto-sistemi.
- *niente comunicazione diretta tra sotto-sistemi*
Adatto per applicazione in cui i dati sono prodotti da un sottosistema e utilizzati da un altro
#### Esempio: CASE Tool

I CASE sono tool che supportano lo sviluppo e la manutenzione del software
Per esempio possiamo avere un database integrato per memorizzare tutti gli artefatti del processo software (tipo GitHub)

![[attachments/Pasted image 20260208145958.png]]

Un esempio di CASE Tool che abbiamo visto é [[Visual Paradigm]]

### Pro e Contro

| Vantaggi                                         | Svantaggi                                                      |
| ------------------------------------------------ | -------------------------------------------------------------- |
| Modo efficiente di condividere tanti dati        | I sottosistemi devono accordarsi su un *modello di dati unico* |
| Gestione centralizzata di backup, security, etc. | Difficile e costoso modificare od evolvere lo schema DB        |
|                                                  | Difficile da rendere distribuito                               |
