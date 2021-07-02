### Requisiti funzionali
Requisiti utente
 * Registrazione di utente come Passeggero, estendibile a Autista;
 * Accesso all’area personale per i Passeggeri e gli Autisti;
 * Modifica dei propri dati personali per gli utenti registrati;
 * Pubblicazione dei nuovi viaggi per gli Autisti (specificando inizio e fine del percorso, la data del viaggio e numero di passeggeri che possono               aggiungersi);
 * Ricerca dei viaggi che rispettano certi criteri (come punto iniziale finale, data e ora);
 * Prenotazione per i Passeggeri di un viaggio anche per più posti da parte di uno solo o più Passegeri;
 * Possibilità per i Passegeri di salire anche a metà viaggio(viene indicato il punto di incontro);
 * Possibilità di cancellarsi da un viaggio prenotato per i Passeggeri;
 * Possibilità di cancellare un viaggio per gli Autisti;
 * Effettuare un pagamento per l’Autista a conclusione del viaggio;
 * Possibilità di confermare l'avvenuto pagamento per l'Autista;
 * Possibilità di recensire l'Autista da parte del Passegero;

Requisiti di sistema
* I viaggi restituiti da una ricerca saranno selezionati tra tutti i viaggi disponibili minimizzando le distanze che l’eventuale Passeggero dovrebbe percorrere per arrivare alla posizione di partenza del Viaggio e la posizione che, una volta concluso il viaggio, dovrebbe raggiungere per concludere il suo percorso;
* Utente avrà bisogno per la registrazione di una mail, nome e cognome, e password;
* Utente che vorrà registrarsi come Autista dovrà inserire il codice della propria patente di guida e caricarne una immagine, e inserire alcune caratteristiche del mezzo che userà per la guida (cilindrata, posti disponibili e volume del bagagliaio);
* Utente potrà prenotare un viaggio selezionato inserendo numero di posti che vuole riservare e specificando come vuole essere contattato (via numero di telefono o via mail);
* Per i viaggi cancellati sarà richiesto di motivare la cancellazione, e se è un Autista a farlo, i Passeggeri coinvolti saranno informati via messaggio della cancellazione, se è un Passeggero a farlo, l’Autista sarà aggiornato e verranno aggiornati i numeri di posti disponibili per il viaggio;
* I viaggi scaduti senza prenotazioni o completati saranno da ritenersi completati e appariranno sullo storico degli utenti coinvolti;
* Il pagamento verrà messo a carico dei Passeggeri alla conclusione del Viaggio, dopo che Autista e Passeggeri hanno dato conferma dell'avvenuto trasporto dopodichè l'Autista confermerà l'avvenuto pagamento e il Passegero potrà recensire l'Autista;
* Le password e altri dati sensibili di utenti registrati, come numero di patente e le immagini della patente, non verranno memorizzati “In chiaro”;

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
* Verra usata la funzione di hashing Bcrypt per la cifratura della password;

Requisiti di dominio
* Verrà usato il Sistema Metrico Internazionale, con volume di bagagliaio espressi in Litri, distanze in Chilometri e Metri
* La potenza della macchina verrà inserita come Cilindrata (capacità in centimetri cubi)
* La patente inseribile dovrà essere in formato europeo internazionale o Italiana





