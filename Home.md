# Ingegneria del Software 2: NoteApp
## Introduzione
### Membri del team
* Simone Compri - 209099 - https://github.com/S0n0i0
* Francesco Magalini - 209329 - https://github.com/FrancescoMagalini1
* Andrea Dipace - 209913 - https://github.com/FrancescoMagalini1
### Idea del progetto
Vogliamo sviluppare un’applicazione per facilitare la gestione di note. Il tutto con funzionalità aggiuntive relative alla condivisione di tali note e al miglioramento dell’esperienza di editing.
### Link
* NoteApp - Frontend: https://github.com/S0n0i0/NoteApp-Frontend
* Product backlog: https://docs.google.com/spreadsheets/d/1q2ASWvWuchAxowETyjV3uakxq1PAAJszVGgoj23Tx-0/edit?usp=sharing
* Sprint backlog e burndown chart: https://docs.google.com/spreadsheets/d/1ErvaLxww_oOnkgc2zZuGiDHGZAflQbpe2k7FHw4ucgw/edit?usp=sharing
* Test cases: 
* Apiary: https://noteapp2.docs.apiary.io/
* Heroku:
## Generale
### Organizzazione repository
Il progetto è stato diviso in 2 repository:
* Backend:
> * 
* Frontend: le cartelle principali sono:
> * src/components: contiene i componenti che sono stati utilizzati nell'applicazione
> * src/router: contiene il router dell'applicazione
> * src/views: contiene le viste dell'applicazione
### Strategia di branching
Sono ste pensati 4 tipi di branch:
* Master: branch di produzione. Qui è contenuta la versione ufficiale dell'applicazione 
* Develope: branch di sviluppo. In questo branch vengono caricate le feature finite, in modo tale da avere una versione dell'applicazione da poter testare
* Release - v<number>: branch della release <number>. In questo branch vengono effettuate modifiche antecedenti alla release di una versione ufficiale dell'applicazione
* Feature - <name>: branch della feature <name>. Branch di sviluppo di una feature
In ogni branch possono effettuare commit chiunque faccia parte dello sviluppo di quella parte.
### Product backlog
[Product backlog link](https://docs.google.com/spreadsheets/d/1q2ASWvWuchAxowETyjV3uakxq1PAAJszVGgoj23Tx-0/edit?usp=sharing)
### Definizione di Done
Un item è considerato "done" quando il suo codice:
* É funzionante
* Testato da almeno un membro del team
* Documentato o commentato
* Unito (merge) al branch master
## Sprint #1
### Goal
In questo sprint vorremmo riuscire a sviluppare la base dell’applicazione e le funzionalità principali (e in caso qualcuna di aggiuntiva tra quelle più veloci), in modo tale da avere un primo prodotto base funzionante.
Sprint planning
[Sprint backlog link](https://docs.google.com/spreadsheets/d/1ErvaLxww_oOnkgc2zZuGiDHGZAflQbpe2k7FHw4ucgw/edit?usp=sharing)