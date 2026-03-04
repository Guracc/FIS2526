**Una sottoclasse usa solo parte di una superclasse e non vuole editare il resto**
Ad esempio, se mi costruisco uno Stack a partire da un Vector eredito anche insertElementAt che non mi serve.

![[attachments/Pasted image 20260210231743.png]]

Semplicemente creo *un nuovo oggetto* e gli delego le operazioni