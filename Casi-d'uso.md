### Casi d’uso, formato informale

* **Cs1 - Registrazione Utente**:
  
  **Scenario di successo principale:** Utente naviga nella applicazione fino a raggiungere il modulo che si occupa della Registrazione. Utente inserisce i suoi dati anagrafici e una volta confermati può accedere al servizio con le sue credenziali, tramite il modulo di Login. 
 
  **Scenari alternativi:**
Utente può, durante la fase di registrazione, inserire elementi che gli consentirebbero di svolgere attività di Autista.
Utente può annullare la fase di registrazione in qualunque istante - viene reindirizzato alla schermata immediatamente precedente.

* **Cs2 - Login Utente:**

  **Scenario di successo principale:** Utente naviga l’applicazione fino a raggiungerne la parte che gestisce il login. Utente inserisce le sue credenziali di accesso e il Sistema li convalida e reindirizza Utente alla sua pagina personale.

  **Scenari alternativi:**
Se le credenziali inserite non sono autenticate dal sistema, all’Utente viene chiesto di reinserire le credenziali. 

* **Cs3 - Registrazione Viaggio:**

  **Scenario di successo principale:** Utente apre il modulo di Registrazione Viaggio, e dopo aver inserito elementi principali che lo caratterizzano, lo pubblica alla fruizione dei Passeggeri.

  **Scenari alternativi:**
  * Se Utente che cerca di accedere al modulo di Registratore di Viaggi non è riconosciuto dal Sistema come abilitato a svolgere attività di Autista, né viene informato dal Sistema. Utente potrà modificare la sua pagina personale, inserendo elementi che lo abiliteranno a svolgere attività di Autista.
  * Se Autista ha inserito elementi del viaggio che hanno caratteristiche di un viaggio già presente nel Registro di viaggi, Autista viene informato del viaggio già esistente e gli viene chiesto se vuole proseguire con la registrazione o prenotare il  viaggio esistente.

* **Cs4 - Ricerca Viaggio per il Passeggero:**

  **Scenario di successo principale:** il Passeggero autenticato accede alla sezione che gli permette di cercare un viaggio e, dopo aver inserito i criteri di ricerca nel Sistema, seleziona il viaggio che meglio rispecchia le sue preferenze.

  **Scenari alternativi:**
  * Se non è presente un viaggio che rispetta i criteri di ricerca, al Passeggero vengono mostrati i viaggi che più vi si avvicinano in termini di percorso e tempistica.
  * Se non sono presenti viaggi nell’arco temporale selezionato, o il cui percorso si allontana troppo dai criteri inseriti, né si informa il Passeggero.

* **Cs5 - Selezionamento del Viaggio:**

  **Scenario di successo principale:** Utente che desidera prenotare un Viaggio lo seleziona dalla schermata dei viaggi proposti, e dopo aver confermato che i suoi criteri di ricerca sono stati soddisfatti, può procedere alla prenotazione del Viaggio.

  **Scenari alternativi:**
  * Se non sono stati trovati Viaggi che rispettano i criteri selezionati, o se Utente cambia idea sui parametri di ricerca, li può modificare senza doversi spostare all’interno dell’applicazione.
  * Utente può visualizzare dettagli relativi all’Autista che propone un certo Viaggio dalla schermata di selezione, senza doversi sposare all’interno della applicazione.
  * Se Utente che ha selezionato il viaggio non è autenticato, al momento della selezione del Viaggio gli viene chiesto di accedere per poter proseguire con la prenotazione.

* **Cs6 - Prenotazione del Viaggio:**

  **Scenario di successo principale:** Utente autenticato come Passeggero, dopo aver selezionato un Viaggio, procede alla prenotazione. Il Sistema ne informa gli Utenti coinvolti, e aggiunge al loro storico viaggi una nuova voce. 

  **Scenari alternativi:**
Passeggero lascia un recapito telefonico o altre informazioni di contatto per interloquire direttamente con Autista. 

* **Cs7 - Cancellazione del Viaggio:**

  **Scenario di successo principale:** Utente che ha nel suo storico un Viaggio non concluso cancella il viaggio, dichiarando la motivazione.

  **Scenari alternativi:**
Caso Autista: Autista che ha cancellato un viaggio lo cancella anche per i Passeggeri che hanno fatto la Prenotazione del viaggio. i Passeggeri vengono notificati della avvenuta cancellazione. 
(possibile implementazione: mostrare viaggi alternativi a quello cancellato)


* **Cs8 - Conclusione Viaggio:** 

  **Scenario di successo principale:** Arrivato a destinazione, il Passeggero conferma la conclusione del Viaggio e effettua il pagamento nei confronti del Autista. 

  **Scenari alternativi:**
La conclusione del viaggio è avvenuta prima dell’arrivo a destinazione. Il Passeggero e Autista si accordano sull’ammontare e confermano la conclusione del Viaggio; il Passeggero effettua il pagamento nei confronti del Autista;

* **Cs9 - Feedback del Passeggero:**

  **Scenario di successo principale:** un Passeggero che ha concluso un viaggio lascia un commento in proposito per raccontare la sua esperienza; 

### Casi d’uso, formato dettagliato
* **Caso d’uso CS10: utilizzo del servizio**

  **Portata**: Applicazione CarSharing;

  **Livello**: Livello utente;

  **Attore primario:** Utente Passeggero;

  **Parti interessate:** 
    * **Autista**: vuole mettere a disposizione di potenziali Passeggeri un Viaggio per poterne ridurre i costi;
    * **Passeggero**: vuole potersi spostare agevolmente e in sicurezza a un costo minore di un eventuale servizio di trasporto “personale”;
    * **Comune**: vuole ridurre quantità di macchine in circolazione e abbassare il costo necessario per poter viaggiare in sicurezza;

  **Precondizione:** 
    * Autista e almeno un Passeggero hanno effettuato la registrazione e l’accesso:
    * Autista ha predisposto almeno un viaggio compatibile con esigenze del Passeggero in termini di percorso data e orario;
    * Autista è in facoltà di usare il Veicolo e intenzionato a rispettare itinerario preannunciato nel “Viaggio”

  **Garanzia di successo:**

    Il Viaggio si è concluso con successo, il Passeggero e Autista hanno confermato la conclusione, a cui è seguito poco dopo un versamento nel conto di Autista del compenso richiesto da Passeggero, e Passeggero lascia un commento riguardo al Viaggio intrapreso, che viene memorizzato nello storico di utenti coinvolti.

  **Scenario principale di successo:**

      1: Passeggero naviga l’applicazione fino a raggiungere la pagina che gli permette di impostare i criteri per la ricerca di un viaggio;

      2: Passeggero seleziona un Viaggio in base alle sue preferenze, dopo averne visualizzato elementi caratteristici e, eventualmente, anche alcuni principali elementi che caratterizzano l’Autista;

      3: Passeggero inserisce il suo recapito telefonico o la Mail all’interno del campo che richiede un mezzo di contatto per l’Autista;

      4: Passeggero inserisce il numero di posti di cui intende usufruire e il numero approssimativo di spazio che vuole occupare del bagagliaio;

      5: il Passeggero conferma la richiesta di prenotazione;

      6: Autista viene informato della prenotazione e i posti a sedere e volume disponibile vengono detratti;

      7: Autista e Passeggero si incontrano nel punto specificato come inizio del Viaggio, e Passeggero sale a bordo del veicolo;

      8: Il Passeggero e Autista arrivano a destinazione e confermano la conclusione del viaggio;

      9: Al Passeggero viene richiesto di effettuare il pagamento entro 5 minuti dalla conclusione del viaggio;

      10: Passeggero lascia un Feedback, esprimendo sua opinione personale sulla sua esperienza oggettiva e soggettiva sul viaggio appena concluso.

  **Estensioni (Flussi alternativi):**

      3*: Passeggero non ha effettuato l’accesso;

      3a: Passeggero viene reindirizzato al modulo dove può effettuare l’accesso;

      3b: Utente esegue l’accesso fornendo le sue credenziali;

      3c: Utente torna alla pagina di selezione di Viaggi e seleziona il viaggio desiderato;

      3d: Come 3;


      6a*: Passeggero si cancella dal Viaggio;

      6aa: Passeggero motiva la sua cancellazione e il viaggio viene cancellato dalla sua pagina personale;

      6ab: Autista viene informato e vengono ripristinati i posti e volume di bagagliaio eventualmente occupati;

      6ac: Il Passeggero può continuare a scegliere e prenotare i viaggi;


      6b*: Autista cancella il Viaggio;
      
      6ba: Autista motiva la cancellazione e il viaggio viene memorizzato sul suo profilo; 

      6bb: Passeggeri coinvolti nel Viaggio vengono informati dell'avvenuta cancellazione e il Viaggio che hanno prenotato è rimosso dal loro storico viaggi;
      
      6bc: Utenti possono continuare con la scelta di viaggi alternativi;


      7*: Il Passeggero e Autista non si incontrano;

      7a: il Viaggio verrà cancellato automaticamente una volta “scaduto”, se non ha ricevuto conferma di completamento Viaggio da parte di Passeggero e Autista;
     
      7b: il Viaggio “scaduto” non verrà messo a carico di Passeggeri coinvolti;

      7c: il Passeggero può continuare a scegliere e prenotare viaggi;


      8*: Il Viaggio è stato concluso anticipatamente;

      8a: Il Passeggero e Autista si accordano su un ammontare per il viaggio che faccia conto della variazione del tragitto;

      8b: il Passeggero e Autista confermano la conclusione del viaggio;
  
      8c: come 9;

  **Requisiti speciali:**

    Utenti devono poter usare il loro Account in modo fruibile anche con il telefono in modo da poter confermare l’avvenuto completamento del viaggio;

  **Problemi aperti:**

    * e se si volesse fare un pagamento in modo digitale?

    * e se il pagamento non venisse effettuato?




