### Problema:
- Rendere *più semplice l'accesso a sottosistemi che espongono* interfacce complesse
- Fornire *un'unica interfaccia* per un insieme di funzionalità "sparse" su più interfacce
### Soluzione:
![[attachments/Pasted image 20260210215344.png]]
### Conseguenze
- Promuove un accoppiamento debole fra cliente e sottosistema
- Nasconde al client le componenti (complesse) del sottosistema
- Il cliente può (se necessario) usare direttamente le classi del sottosistema

Differenze tra Facade e [[Adapter Method]]:
- Entrambi sono Wrapper
- Entrambi si basano su un'interfaccia, ma:
	- Facade la semplifica
	- Adapter la converte