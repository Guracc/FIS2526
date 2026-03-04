![[attachments/Pasted image 20260208150441.png]]

**Tre strati software**:
- Interfaccia utente (presentation logic)
- Gestione dei processi e logica (business o logica applicativa)
- Gestione del DB (data logic o data access)

**Distribuiti in due livelli (n client + m server)**:
- *Client*: chi richiede il servizio
- *Server*: chi fornisce il servizio

### Thin Client vs. Thick client
Dato che abbiamo tre strati su due livelli dobbiamo decidere dove mettere le cose:

![[attachments/Pasted image 20260208150608.png]]

L'unica scelta é dove mettere l'application logic (se ne client o nel Data-Tier).