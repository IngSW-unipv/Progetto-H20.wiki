### Requisiti funzionali
Requisiti utente
 * Registrazione di utente come Passeggero, estendibile ad Autista;
 * Accesso all’area personale per i Passeggeri e gli Autisti;
 * Modifica dei propri dati personali per gli utenti registrati;
 * Pubblicazione dei nuovi viaggi per gli Autisti (specificando inizio e fine del percorso, la data del viaggio e numero di passeggeri che possono               aggiungersi);
 * Ricerca dei viaggi che rispettano certi criteri (come punto di partenza e di arrivo, data e ora);
 * Prenotazione per i Passeggeri di un viaggio anche per più posti da parte di uno solo o più Passeggeri;
 * Possibilità per i Passeggeri di salire anche a metà viaggio(viene indicato il punto di incontro);
 * Possibilità di cancellarsi da un viaggio prenotato per i Passeggeri;
 * Possibilità di cancellare un viaggio per gli Autisti;
 * Possibilità di confermare l'avvenuto pagamento per l'Autista;
 * Possibilità di recensire l'Autista da parte del Passeggero;

Requisiti di sistema
* I viaggi restituiti da una ricerca saranno selezionati tra tutti i viaggi disponibili minimizzando le distanze che l’eventuale Passeggero dovrebbe percorrere per arrivare alla posizione di partenza del Viaggio e la posizione che, una volta concluso il viaggio, dovrebbe raggiungere per concludere il suo percorso;
* L'Utente avrà bisogno per la registrazione di una mail, nome e cognome, password e telefono;
* L'Utente che vorrà registrarsi come Autista dovrà caricare un'immagine della propria patente di guida, e inserire alcune caratteristiche del mezzo che userà per la guida (cilindrata, posti disponibili e volume del bagagliaio);
* L'Utente potrà prenotare un viaggio selezionato inserendo numero di posti che vuole riservare;
* Se un Autista cancella il viaggio i Passeggeri coinvolti saranno informati via email della cancellazione, se è un Passeggero a farlo, l’Autista sarà aggiornato e verranno aggiornati i numeri di posti disponibili per il viaggio;
* I viaggi scaduti senza prenotazioni o completati saranno da ritenersi completati e appariranno sullo storico degli utenti coinvolti;
* Alla fine del viaggio l'Autista sarà in grado di confermare l'avvenuto pagamento da parte dei Passeggeri e questi ultimi potranno recensire l'Autista;
* Le password degli utenti registrati vengono cifrate e non memorizzate “in chiaro”;

### Requisiti non funzionali
Requisiti del prodotto
* Il sito deve essere intuitivo e di facile navigazione, a livello di design e di linguaggio usato;
* Il sito sarà in lingua italiana per adeguarsi alla esigenza di usabilità dell’utente medio;
* L’elenco dei viaggi cercati riporterà l’informazione su partenza e destinazione del viaggio e altri elementi importanti per la scelta, come data e ora del viaggio; 
* saranno visibili al massimo 10 viaggi, che rispettano criteri di ricerca, in un dato momento;
* La cancellazione del viaggio verrà propagata agli utenti coinvolti entro 5 minuti dall'avvenuta conferma;
* Il pagamento da parte di passeggeri che dichiarano il loro viaggio come concluso, deve essere effettuato entro 30 minuti;    

Requisiti organizzativi
* Il Progetto verrà realizzato con il linguaggio Java per il lato backend;
* Il Progetto farà uso di Tomcat come server, database SQL per la memorizzazione dei dati e uso di Framework quali Spring Boot con relativi estensioni per la progettazione e gestione di una Web App;
* il Progetto farà uso di un database SQL per memorizzare i dati, gestito con il Framework Hybernate;
* La pagina web sarà usabile contemporaneamente da più utenti attraverso l’uso del Browser;
* Verrà usata la funzione di hashing Bcrypt per la cifratura della password;

Requisiti di dominio
* Verrà usato il Sistema Metrico Internazionale, con volume di bagagliaio espressi in Litri, distanze in Chilometri e Metri;
* La potenza della macchina verrà inserita come Cilindrata (capacità in centimetri cubi);
* La patente inseribile dovrà essere in formato europeo internazionale o Italiana;





