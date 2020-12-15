### Goal Sprint #2

Completare le user story pianificate all’inizio del progetto in modo da avere un sito web più complesso che permetta non solo di vendere e acquistare prodotti e di registrarsi ma anche di interagire con gli altri utenti attraverso le recensioni, di fare acquisti multipli attraverso il carrello, di modificare/rimuovere i propri annunci (prodotti venduti) e di visualizzare lo storico dei propri ordini.

### Sprint Planning

[Sprint backlog](https://docs.google.com/spreadsheets/d/1ixJjStMSpB7zBIHiyan_yoD8Bsiqa9n_WPt7PYzKQdM/edit#gid=1269211482)

[Project board](https://github.com/danielezotta/SEII_project_25/projects/1)  (vedere [info](Project-board-info))


### Sprint

I principali problemi che sono emersi riguardano particolarità del linguaggio a cui non siamo abituati essendo la prima volta che lo utilizziamo oltre alle funzionalità di base. Abbiamo avuto anche alcuni problemi con errori dell’API non immediatamente comprensibili dovuti a messaggi di errore poco chiari che però abbiamo risolto con delle ricerche. Ci sono stati anche alcuni problemi nella parte di UI dovuti alla sincronizzazione delle funzioni di fetch, risolti con async e await. Abbiamo anche avuto ulteriori problemi con il testing dovuti all’inesperienza con Jest.
Nel team abbiamo suddiviso le user stories per ogni membro, decidendo in seguito di creare e modificare file diversi (dove possibile), così da creare meno conflitti durante i merge.

[Test cases](https://docs.google.com/spreadsheets/d/114qSnFoZfYATYUKHI6lyS8ZSSoSoursry6R5LsLv0I8/edit#gid=0)

### Sprint Demo

[Heroku](https://se2-project-25.herokuapp.com/)

* Clone the repository

  > git clone https://github.com/danielezotta/SEII_project_25.git

* Install required packages

  > npm install

* Run the server

  > node index.js

### Sprint Retrospective

Siamo arrivati alla fine del secondo sprint con un sito web funzionante che rispetta tutti gli obiettivi che ci eravamo posti all’inizio del progetto più alcuni che abbiamo deciso di aggiungere durante il primo sprint e all’inizio del secondo. La parte di UI è semplice ma contiene tutte le funzionalità utili al sito. Abbiamo avuto diversi problemi nello sviluppare le parti di UI che utilizzano dati di diverse risorse perché eravamo abituati ai DB relazionali e non esiste una traduzione 1:1 delle funzionalità che volevamo in mongoDB, quindi abbiamo dovuto adattarci con delle soluzioni lato JS. Abbiamo avuto ulteriori problemi di test come durante il primo sprint, questa volta per le parti di autenticazione e di errori nei test precedenti che avevano lasciato dati nel database che erano in conflitto con i test successivi. In generale siamo soddisfatti del risultato in quanto è più di quello che ci aspettavamo di riuscire a fare all’inizio.
