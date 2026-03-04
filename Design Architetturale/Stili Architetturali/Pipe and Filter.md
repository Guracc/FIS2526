I *filtri* effettuano **trasformazioni** che elaborano i loro input per produrre output
Le *pipe* sono **connettori** che trasmettono i dati tra filtro e filtro

A livello micro, pipe and filter sono i programmi nella **shell UNIX**.

![[attachments/Pasted image 20260208161047.png]]

### Pro e Contro

| Vantaggi                                  | Svantaggi                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| Supporta il riuso delle transformazioni   | Non adatto per sistemi iterattivi                                                        |
| **Intuitivo**                             | Porta allo sviluppo di sistemi batch dove ogni filtro compie una completa trasformazione |
| Aggiunta di nuove trasformazioni facile   | Lavoro extra per parsing e unparsing dei dati                                            |
| Semplice da implementare                  |                                                                                          |
| Supporta esecuzione concorrente/parallela |                                                                                          |
