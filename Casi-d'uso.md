### Casi d’uso, formato informale

* **Cs1 - Registrazione Viaggio:**

  **Scenario di successo principale:** l'Autista che apre il modulo di Registrazione Viaggio, e dopo aver inserito elementi principali che lo caratterizzano, lo pubblica alla fruizione dei Passeggeri.

* **Cs2 - Ricerca Viaggio per il Passeggero:**

  **Scenario di successo principale:** il Passeggero autenticato accede alla sezione che gli permette di cercare un Viaggio e, dopo aver inserito i criteri di ricerca nel sistema, seleziona il Viaggio che meglio rispecchia le sue preferenze.

  **Scenari alternativi:**
  * Se non è presente un viaggio che rispetta i criteri di ricerca, al Passeggero vengono mostrati i Viaggi che più vi si avvicinano in termini di percorso e tempistica.
  * Se non sono presenti viaggi nell’arco temporale selezionato, o il cui percorso si allontana troppo dai criteri inseriti, non viene mostrato nessun Viaggio disponibile al Passeggero.

* **Cs3 - Prenotazione del Viaggio:**

  **Scenario di successo principale:** l'Utente che desidera prenotare un Viaggio lo seleziona dalla schermata dei Viaggi proposti, e dopo aver confermato che i suoi criteri di ricerca sono stati soddisfatti, può procedere alla Prenotazione del Viaggio e una volta confermato il sistema informa l'Autista, e aggiunge al suo storico Viaggi una nuova voce.

  **Scenari alternativi:**
  * Se non sono stati trovati Viaggi che rispettano i criteri selezionati, o se l'Utente cambia idea sui parametri di ricerca, li può modificare senza doversi spostare all’interno dell’applicazione.
  * l'Utente può visualizzare dettagli relativi all’Autista che propone un certo Viaggio dalla schermata di selezione, senza doversi spostare all’interno della applicazione.

* **Cs4 - Cancellazione del Viaggio:**

  **Scenario di successo principale:** l'Utente che ha nel suo storico un Viaggio non concluso cancella il Viaggio, le relative Prenotazioni vengono annullate.
(Possibile implementazione degli scenari alternativi: mostrare Viaggi alternativi a quello cancellato).

* **Cs5 - Conclusione Viaggio:** 

  **Scenario di successo principale:** Arrivato a destinazione, il Passeggero conferma la conclusione del Viaggio e effettua il pagamento nei confronti del Autista. 

  **Scenari alternativi:**
* La conclusione del viaggio è avvenuta prima dell’arrivo a destinazione. Il Passeggero e Autista si accordano sull’ammontare e confermano la conclusione del Viaggio; il Passeggero effettua il pagamento nei confronti del Autista;


* **Cs6 - Feedback del Passeggero:**

  **Scenario di successo principale:** il Passeggero che ha concluso un viaggio lascia una recensione del Viaggio raccontando la sua esperienza; 

### Casi d’uso, formato dettagliato
* **Caso d’uso CS7: Utilizzo del servizio**

  **Portata**: Applicazione CarSharing;

  **Livello**: Livello utente;

  **Attore primario:** Utente Passeggero;

  **Parti interessate:** 
    * **Autista**: vuole mettere a disposizione un Viaggio a dei potenziali Passeggeri per poterne ridurre i costi;
    * **Passeggero**: vuole potersi spostare agevolmente e in sicurezza ad un costo minore di un eventuale servizio di trasporto “personale”;
    * **Comune**: vuole ridurre la quantità di macchine in circolazione e abbassare il costo necessario per poter viaggiare in sicurezza;

  **Precondizione:** 
    * l'Autista e almeno un Passeggero hanno effettuato la registrazione e l’accesso:
    * l'Autista ha predisposto almeno un Viaggio compatibile con le esigenze del Passeggero in termini di percorso, data e orario;
    * l'Autista è in facoltà di usare il Veicolo ed intenzionato a rispettare l'itinerario preannunciato nel “Viaggio”;

  **Garanzia di successo:**

    Il Viaggio si è concluso con successo, il Passeggero e l'Autista hanno confermato la conclusione, a cui è seguito poco dopo un pagamento all'Autista del compenso concordato, e il Passeggero lascia una Recensione riguardo al Viaggio intrapreso, che viene memorizzato nello storico degli utenti coinvolti.

  **Scenario principale di successo:**

      1: Il Passeggero naviga nell’applicazione fino a raggiungere la pagina che gli permette di impostare i criteri per la ricerca di un viaggio;

      2: Il Passeggero seleziona un Viaggio in base alle sue preferenze, dopo averne visualizzato gli elementi caratteristici e, eventualmente, anche alcuni principali elementi che caratterizzano l’Autista;

      3: Il Passeggero inserisce il numero di posti di cui intende usufruire e il numero approssimativo di spazio che vuole occupare del bagagliaio;

      4: Il Passeggero conferma la richiesta di prenotazione;

      5: L'Autista viene informato della prenotazione e i posti a sedere e volume disponibile vengono detratti;

      6: L'Autista e il Passeggero si incontrano nel punto specificato come inizio del Viaggio, e Passeggero sale a bordo del veicolo;

      7: Il Passeggero e l'Autista arrivano a destinazione e confermano la conclusione del viaggio;

      8: Il Passeggero paga l'Autista il quale conferma il pagamento ricevuto;

      9: Il Passeggero lascia una Recensione, esprimendo una sua opinione personale sulla sua esperienza di viaggio appena concluso.

  **Estensioni (Flussi alternativi):**

      5a*: Il Passeggero si cancella dal Viaggio;

      5aa: Il viaggio viene cancellato dalla sua pagina personale;

      5ab: L'Autista viene informato e vengono ripristinati i posti e volume di bagagliaio eventualmente occupati;

      5ac: Il Passeggero può continuare a scegliere e prenotare i viaggi;


      6b*: L'Autista cancella il Viaggio;
      
      6ba: Il viaggio viene memorizzato sul suo profilo come cancellato; 

      6bb: I Passeggeri coinvolti nel Viaggio vengono informati dell'avvenuta cancellazione e il Viaggio che hanno prenotato è rimosso dal loro storico viaggi;
      
      6bc: Gli Utenti possono continuare con la scelta di viaggi alternativi;


      7*: Il Passeggero e l'Autista non si incontrano;

      7a: Il Viaggio verrà cancellato automaticamente una volta “scaduto”, se non ha ricevuto conferma di completamento Viaggio da parte del Passeggero e dell'Autista;
     
      7b: Se il Passeggero non si presenta senza aver opportunamente cancellato la sua prenotazione è comunque tenuto a pagare;

      7ba: Se l'Autista non si presenta al suo viaggio i Passeggeri non sono tenuti a pagare nessun Viaggio;

      7c: Il Passeggero può continuare a scegliere e prenotare viaggi;


      8*: Il Viaggio è stato concluso anticipatamente;

      8a: Il Passeggero e l'Autista si accordano su un ammontare per il viaggio che faccia conto della variazione del tragitto;

      8b: Il Passeggero e l'Autista confermano la conclusione del viaggio;
  

  **Requisiti speciali:**

    Gli Utenti devono poter usare il loro Account in modo fruibile anche con il telefono in modo da poter confermare l’avvenuto completamento del viaggio;

  **Problemi aperti:**

    * e se si volesse fare un pagamento in modo digitale?

    * e se il pagamento non venisse effettuato?




