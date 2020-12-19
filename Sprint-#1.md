### Goal Sprint #1

Finire le prime user story per avere qualcosa di funzionante già al primo sprint. Dunque avere una web app che permetta agli utenti di registrarsi e accedere, così da vedere i prodotti in vendita, acquistarli e aggiungerli.

### Sprint Planning

[Sprint backlog](https://docs.google.com/spreadsheets/d/1ixJjStMSpB7zBIHiyan_yoD8Bsiqa9n_WPt7PYzKQdM/edit?usp=sharing)

[Project board](https://github.com/danielezotta/SEII_project_25/projects/1)  (vedere [info](Project-board-info))


### Sprint

I principali problemi che sono emersi, riguardano la ricerca di informazioni e la comprensione del materiale assegnato. Abbiamo risolto molto semplicemente confrontandoci durante i meeting, chiarificando tra noi le informazioni richieste. Ovviamente ci sono stati problemi di codice minori, che però mediante l'uso di strumenti di condivisione dello schermo abbiamo risolto velocemente.

Nel team abbiamo suddiviso le user stories per ogni membro, decidendo in seguito creare e modificare file diversi (dove possibile), così da creare meno conflitti durante i merge.

[Test cases](https://docs.google.com/spreadsheets/d/1kT6zyPA5EvA8AhcO118dllI3rya0tZTYhccT2T8JgUA/edit?usp=drive_web&ouid=109117103077088671869)

<img src="https://drive.google.com/uc?export=view&id=10-TF19rol27SqaH_A56d8t_nyE57JJ8a" alt="Burndown chart" width="40%"/>

### Sprint Demo

[Heroku](https://se2-project-25.herokuapp.com/)

* Clone the repository

  > git clone https://github.com/danielezotta/SEII_project_25.git

* Install required packages

  > npm install

* Run the server

  > node index.js

### Sprint Retrospective

Siamo arrivati a oggi 25 novembre che, a livello di funzionalità REST, siamo riusciti a concludere tutto ciò che avevamo in mente di completare. A livello di interfaccia abbiamo creato delle UI basilari che vanno a coinvolgere le user stories su cui, a inizio sprint, volevamo concentrarci. Per quanto riguarda la parte di vendita prodotti è stata creata una UI basilare che non possiede funzionalità di back-end ma che ha solo scopo visivo. Quindi, la parte di API dedicata alla vendita dei prodotti per il momento deve essere utilizzata attraverso Postman o metodi equivalenti. La parte che ci ha creato non pochi problemi è stata quella riguardante il testing a causa di errori particolari di jest che abbiamo fatto fatica a comprendere, alla fine però risolti. In generale quindi ci troviamo alla fine di questa fase con una versione ridotta dell’app funzionante in tutto quello che ci eravamo posti come obiettivo. Nel prossimo sprint ci concentreremo a perfezionare tutto ciò che è stato fatto in questa fase e ad aggiungere le funzionalità mancanti.
