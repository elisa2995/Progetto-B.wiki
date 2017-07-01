## **NOTA** consultare i termini in _italic_ nel <a href="https://github.com/IngSW-unipv/Progetto-B/wiki/Glossario">glossario</a>, quelli in **grassetto** nelle <a href="https://github.com/IngSW-unipv/Progetto-B/wiki/Regole-del-gioco"> regole del gioco</a>.
# 1-	 Caso d’uso UC1: Imposta partita
**Portata:** Applicazione Risiko.  
**Livello:** Obiettivo utente.  
**Attore primario:** Utente.  
**Parti interessate:** (1-6) persone interessate a settare il numero e il tipo dei giocatori.  
**Precondizioni:** l’applicazione è stata avviata correttamente.  
**Post-condizioni:** abilitazione del pulsante Inizia Partita.  
### Scenario principale di successo:  
1. L'utente sceglie il numero di giocatori.  
2. L'utente sceglie la tipologia (Normale, _Loggato_, _GiocatoreIA_) dei giocatori.
2. L'utente Cambia Eventualmente l’assegnazione del colore delle _armate_.
***
# 2-	 Caso d’uso UC2: Gioca a Risiko.  
**Portata:** Applicazione Risiko.  
**Livello:** Obiettivo utente.   
**Attore primario:** Giocatore.  
**Parti interessate:** il gruppo (1-6 persone) di giocatori che è interessato a giocare.  
**Precondizioni:** la partita è stata impostata con successo, è stato premuto il bottone Inizia Partita.   
**Post-condizioni:** dichiarazione di un vincitore.  
### Scenario principale di successo:  
1. Il sistema esegue la fase di preparazione e la disposizione iniziale delle armate. 
2. A turno i giocatori possono compiere le seguenti fasi:  
2.1  Fase di **gioca un Tris**.   
2.2. Fase di **rifornimento**.  
2.3.1. Fase di **combattimento** in modalità attaccante (facoltativa).  
2.3.2. Fase di **combattimento** in modalità difensiva (compiuta dal giocatore attaccato).  
2.4. Fase di **spostamento** (facoltativa).  
Ripetere il punto 2 fino alla designazione del vincitore.  
### Estensioni:
* Un giocatore abbandona la partita:   
Il giocatore diventa artificiale.  

***
# 3-	 Caso d’uso UC3: Visualizza la classifica
**Portata:** Applicazione Risiko.  
**Livello:** Obiettivo utente.   
**Attore primario:** Utente.  
**Parti interessate:** utente interessato a visualizzare la classifica dei giocatori registrati. 
**Precondizioni:** l’applicazione è stata avviata correttamente ed è stato premuto il bottone Visualizza classifica.   
**Post-condizioni:** visualizzazione classifica.

