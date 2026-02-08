# DevOps

> DevOps è un approccio iterativo basato su Continuous Integration che promuove la collaborazione tra sviluppo (Dev) ed operation (Ops).

Basato sul controbilanciare la fase di *Development* e l'implementazione sul *System*.

![image.png](../assets/image_1770473678559_0.png)

| Developers | Operation Engineers |
| --- | --- |
| **Plan**: Definizione dei requisiti | **Deploy**: Distribuzione nell'ambiente di produzione |
| **Code**: Scrittura codice (Git) | **Operate**: Infrastruttura stabile in prod |
| **Build**: Assemblaggio automatico | **Monitor**: Dati su prestazioni e UX |
| **Test**: Verifica qualità (auto/manual) | |

### Collaborazione
- I due mondi si incrociano: la build testata dai developers entra nella pipeline dei sistemisti.
- I dati del **Monitor** servono come feedback per l'iterazione successiva.

## Continuous Integration (CI)
- Pratica in cui i programmatori integrano frequentemente il codice nel repository condiviso.
- Utilizzo di tool come **Jenkins** o **GitHub Actions** per build e testing automatizzati.
