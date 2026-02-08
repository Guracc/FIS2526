Bisogna usare il **vocabolario del dominio di applicazione**
Il template usato é di UML 2 e UP di **Jim Arlow**
## Strutturato in questo modo:
## Scenario principale
Normale flusso di eventi
## Scenari secondari
Condizioni di errore
Casi particolari
Altre possibili azioni
Definizione
## Nome dello use case**:
Goal dello use case (in **UpperCamelCase**)
**Identificatore** (numero progressivo)
## Breve descrizione
Piccolo paragrafo esplicativo
## Attori primari
## Attori secondari
## Precondizioni
## Scenario Principale
Passaggi che costituiscono lo scenario principale
In passaggi numerati, specificando sempre *l'attore* e *l'azione*
## Postcondizioni
Condizioni che devono essere vere alla terminazione con successo
## Scenari alternativi
Elenco d alternative
- Deviazioni e Ripetizioni
**Deviazioni semplici** usare la parola chiave "se" nella sequenza principale
**Se** il sistema trova uno o più libri
Il sistema mostra l'elenco dei libri
### Altrimenti
Il sistema comunica che non sono stati trovati libri che soddisfano i requisiti tecnici
**Deviazioni complesse**: scrivere le sequenze degli eventi alternative (di norma che non ritornano sullo scenario principale)
Scritte in fondo al documento dopo le postcondizioni
Presentiamo li il nome della sequenza alternativa
Il suo id Avrà l'id del padre con il punto
Nel documento *Specifichiamo la relazione con lo use case originale*
La sequenza alternativa inizia *dopo il passo x* della sequenza degli eventi principale
La sequenza degli eventi alternativa inizia *in qualunque momento* in cui l'utente deve compiere *l'azione "annulla"*
**Ripetizioni**: Per, Fintantoché
**Per** *ogni libro trovato*
Il sistema mostra l'immagine
Il sistema mostra le caratteristiche
Il sistema mostra il prezzo
### Fintantoché
i criteri di ricerca **non sono validi**
Il sistema chiede il re-inserimento
Il cliente inserisce i criteri di ricerca
Il sistema valida i criteri inseriti
- Relazioni tra Use Case templates
## Include
``include(NomeUseCase)``
Ovviamente lo stato finale sarà la post condizione dell'altro use case
## Extend
Scriviamo in che punto questa esecuzione estesa (o alternativa) appare
Possiamo aggiungerlo anche subito dopo nei passaggi del template
### In fondo al template aggiungiamo gli eventuali punti di estensione:
After step x: nomeEstensione
Nel caso in cui stiamo compilando il template di un'estensione aggiungiamo nel titolo che é una estensione
## Generalizzazione
![image.png](../../assets/image_1770485377578_0.png)
Negli use case generalizzati citiamo i passaggi dello use case principale, se notiamo una deviazione scriviamo (tra parentesi)
oX (X numero del passaggio)
Se vogliamo copiarlo scriviamo X, numero del passaggio
Sennò possiamo ereditare e rinumerare
- Citare gli screen Mockups
Semplicemente ad un certo passaggio in uno use case citiamo mettendolo tra parentesi