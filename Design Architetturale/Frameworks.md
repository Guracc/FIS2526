> Un framework è un insieme di classi e interfaccia cooperanti che realizzano un *design riutilizzabile* e *customizzabile* per uno specifico dominio applicativo

Dettano l'architettura: *inversione del flusso di controllo*
Customizzati creando sottoclassi specifiche dell'applicazione.
*Framework in Java*:
- Struts per web app
- Spring per JAVA app
- Hibernate per *persistenza*

![[attachments/Pasted image 20260210200015.png]]

Framwork vs. Librerie vs. Design Patterns:

| Concetto | Relazione di Controllo | Caratteristiche Principali | Versatilità |
| :--- | :--- | :--- | :--- |
| **Libreria** | **Sviluppatore ➔ Libreria** | Lo sviluppatore chiama le operazioni delle classi quando necessario. | Alta (si usa "as-is" per funzioni specifiche). |
| **Framework** | **Framework ➔ Sviluppatore** | Il framework chiama il codice scritto dallo sviluppatore ("riempire i buchi"). | Specifica per dominio (es. Web, Mobile). |
| **Design Pattern** | **Sviluppatore ➔ Logica** | Schema astratto che va implementato/adattato; non è codice pronto. | Universale (non legato a un dominio specifico). |