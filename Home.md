**Project**: SEII_project_25

**Group ID** : #25

**GitHub repository** : [https://github.com/danielezotta/SEII_project_25](https://github.com/danielezotta/SEII_project_25)

**Heoku** : [https://se2-project-25.herokuapp.com/](https://se2-project-25.herokuapp.com/)

**Apiary** : [https://app.apiary.io/oas35/](https://app.apiary.io/oas35/)

**Team members**
* Alex Strappazzon
* Daniele Dalla Rosa
* Giuseppe Lamorgese
* Daniele Zotta

**GitHub accounts**
* AStrap
* Dan77111
* Beppe99993
* danielezotta


**Variazioni rispetto a prima milestone**

Per il primo sprint ci siamo attenuti al documento della prima milestone, tranne l'aggiunta della parte di DataBase e gestione degli ordini.

**Architettura**

<img src="https://drive.google.com/uc?export=view&id=19VW6unsAu4oYTkiQOKErwatYii0HmCxK" alt="architecture" width="75%"/>

**Organizzazione repository**

* Nella cartella _models_ sono presenti i modelli per il database in mongodb.
* Nella cartella _lib_ sono presenti i file relativi a connessione con il database, i vari middleware e i file Jest per il testing.
* Nella cartella _static_ sono presenti i file relativi all'interfaccia con l'utente.
* Il file _index.js_ inizializza il server e lo avvia.
* Il file _oas3.yaml_ contiene le specifiche OpenApi 3.0 dell'API.

**Strategia di branching**

Ogni feature ha un proprio branch, che di conseguenza è collegato al membro che la sviluppa.
Più dettagli sui branch sono visibili nella pagina dedicata [Branches](Branches)

**Definizione di Done**
* Il codice deve essere scritto e approvato da tutti i membri del gruppo
* Il codice deve essere adeguatamente commentato 
* Il codice deve essere testato con esito positivo per tutte le sue funzionalità
* Il codice deve essere "committato" e "mergiato" con git
* Per ciò che avanza da un task va creata una nuova card "To do"