Invece di invocare una procedura direttamente, un componente può *annunciare* uno o più eventi:
- Un evento è inviato a tutti i componenti
- Ogni componente in grado di gestirlo può farlo

**Tutti i componenti sono in ascolto**, quelli interessati all'evento eseguono la procedura associata

Anche conosciuto come **Event Based** o **Publish-Subscribe**


| **Pro**                           | **Contro**                                                                  |
| --------------------------------- | --------------------------------------------------------------------------- |
| Semplice modificare le componenti | I sottosistemi quando mandano un evento non sanno se e quando verrà gestito |
| Semplice il riuso di componenti   | Scambio dei dati può complicare le cose                                     |
|                                   | Possono essere difficili da implementare e da *testare*                     |
