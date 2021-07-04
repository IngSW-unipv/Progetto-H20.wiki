**Architettura Software**
Dal punto di vista progettuale è stata implementata una architettura mista che comprende varie architetture, in particolare si basa su quella a strati, sul Model-View-Controller(MVC) e quella Client-Server.

***

**Architettura a strati**

Il sistema viene suddiviso in strati e ogni strato offre servizi solo al livello superiore e comunica solo con gli strati adiacenti. Gli strati che compongono l’applicazione sono:
* WebSite: interfaccia utente dell’applicazione.
* Controller: elabora le richieste ricevute dal client chiamando opportunamente le classi del servizio.
* Service Layer: gestisce tutta la logica del progetto e consiste in classi di servizio.
* Repository Layer: contiene tutta la logica di archiviazione e traduce gli oggetti di Java da e verso il database.
* Database Layer: comprende il database ed esegue le relative richieste di lettura e scrittura elaborate tramite l'interfaccia Jpa.
________________________________________
**Model-View-Controller(MVC)**

![s](https://imagizer.imageshack.com/v2/249x175q90/924/nqECNq.jpg)



Software Design Pattern che minimizza l’accoppiamento tra la gestione dei dati, la loro presentazione e l’interazione da parte dell’utente. Prevede le seguenti 3 componenti:
* Model: il componente centrale del Pattern. È la struttura dati dinamica dell'applicazione, indipendente dall'interfaccia utente. Gestisce        direttamente i dati, la logica e le regole dell'applicazione. Il modello è responsabile della gestione dei dati dell'applicazione. Riceve l'input dell'utente dal controller. Comunica con le interfacce e con il database.
* View: presenta i dati del modello e comunica le azioni dell’utente al controllore. Nel progetto la View è implementata in HTML sfruttando Thymeleaf come template engine per creare dinamicamente le pagine.
* Controller: accetta l'input e lo converte in comandi per il modello o la vista. Il controller quindi risponde all'input dell'utente ed esegue interazioni sugli oggetti del modello di dati.

***
**Architettura Client Server**

![q](https://imagizer.imageshack.com/img923/4816/oSDnqb.png)

 
Per questa applicazione web si sfrutta l'architettura Client-Server, le comunicazioni tra browser e l'application server avvengono tramite il protocollo HTTP.
Il web server riceve le richieste dell'utente e le invia all'Application per elaborarle per poi inviare la risposta all'utente.
Un vantaggio di questa architettura è la possibilità di distribuire il carico su più server.
