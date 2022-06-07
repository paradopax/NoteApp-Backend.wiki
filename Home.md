# Ingegneria del Software 2: NoteApp
## Introduzione
### Membri del team
* Simone Compri - 209099 - https://github.com/S0n0i0
* Francesco Magalini - 209329 - https://github.com/FrancescoMagalini1
* Andrea Dipace - 209913 - https://github.com/paradopax
### Idea del progetto
Vogliamo sviluppare un’applicazione per facilitare la gestione di note. Il tutto con funzionalità aggiuntive relative alla condivisione di tali note e al miglioramento dell’esperienza di editing.
### Link
* NoteApp - Frontend: https://github.com/S0n0i0/NoteApp-Frontend
* Product backlog: https://docs.google.com/spreadsheets/d/1q2ASWvWuchAxowETyjV3uakxq1PAAJszVGgoj23Tx-0/edit?usp=sharing
* Sprint 1 backlog e burndown chart: https://docs.google.com/spreadsheets/d/1ErvaLxww_oOnkgc2zZuGiDHGZAflQbpe2k7FHw4ucgw/edit?usp=sharing
* Sprint 2 backlog e burndown chart: https://docs.google.com/spreadsheets/d/1IBfB9Dn1CnZOZHjqrdOE3vn7_wvQCNoAmYJdzoXAVZQ/edit?usp=sharing
* Sprint 1 test cases: https://docs.google.com/spreadsheets/d/1ju1abyn8Ady6mriNFn0iGPAqUCTAPLzgQIui2MGENEI/edit?usp=sharing
* Sprint 2 test cases: https://docs.google.com/spreadsheets/d/1qjsGf1PX_Jsplfi0Ug7DAxBSbGieFVsf4zzdOtz7cZI/edit?usp=sharing
* Apiary: https://noteapp2.docs.apiary.io/
* VPS: https://www.noteapp-is2.tk
## Generale
### Organizzazione repository
Il progetto è stato diviso in 2 repository:
* Backend:
> * controllers: contiene i metodi che agiscono sul database
> * routes: contiene gli endpoint per le varie versioni delle API, dove al suo interno ognuna di esse possiede una cartella
> * models: contiene i modelli presenti sul database (non tutti diventano collection, ma possono rappresentare anche dei sottomodelli)
* Frontend: le cartelle principali sono:
> * src/components: contiene i componenti che sono stati utilizzati nell'applicazione
> * src/router: contiene il router dell'applicazione
> * src/views: contiene le viste dell'applicazione
### Strategia di branching
Sono ste pensati 4 tipi di branch:
* Master: branch di produzione. Qui è contenuta la versione ufficiale dell'applicazione 
* Develope: branch di sviluppo. In questo branch vengono caricate le feature finite, in modo tale da avere una versione dell'applicazione da poter testare
* Release - v<number>: branch della release <number>. In questo branch vengono effettuate modifiche antecedenti alla release di una versione ufficiale dell'applicazione
* Feature-<name>: branch della feature <name>. Branch di sviluppo di una feature
* Testing-<name>: branch per i test della feature <name>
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
### Sprint planning
[Sprint backlog e burndown chart](https://docs.google.com/spreadsheets/d/1ErvaLxww_oOnkgc2zZuGiDHGZAflQbpe2k7FHw4ucgw/edit?usp=sharing)

Legenda delle stime:
* 0 = 1h o meno
* 1 = 2h o meno
* 2 = mezza giornata
* 3 = meno di 2 giorni
* 5 = qualche giorno
### Test cases
[Test cases](https://docs.google.com/spreadsheets/d/1ju1abyn8Ady6mriNFn0iGPAqUCTAPLzgQIui2MGENEI/edit?usp=sharing)
### Sprint review
E' stato deciso di hostare una demo con le funzionalità completate su una VPS per renderle temporaneamente disponibili.
### Product backlog refinement
A causa di stime incorrette non sono state completate totalmente le user story di "Condivisione (visualizzazione)" ed "Esportazione". Di conseguenza, esse vengono spostate allo sprint successivo.
### Sprint retrospective
Sono stati riscontrati problemi in:
* Una mancanza di esperienza nella stima delle user story e dei task
* Poca coordinazione tra l'implementazione di backend e frontend
* Discreta organizzazione tra i membri del team
Sono stati trovati utili:
* La creazione di una VPS dove hostare l'applicazione per poter effettuare delle prove senza avere il codice in locale
Le pratiche agile che sono state adottate sono:
* Dayily meeting, dove ci si confrontava e si esprimevano opinioni riguardanti l'applicazione
Le dinamiche di gruppo sono da migliorare, ma hanno comunque dato dei buoni risulti.
Per il prossimo sprint si punterà a:
* Avere una migliore organizzazione
* Effettuare delle stime migliori
## Sprint 2
### Goal
L'obiettivo di questo sprint è quello di creare le prime funzionalità aggiuntive, per poter dare all'utente un'esperienza ancora più completa nel prendere appunti.
### Sprint planning
[Sprint backlog e burndown chart](https://docs.google.com/spreadsheets/d/1IBfB9Dn1CnZOZHjqrdOE3vn7_wvQCNoAmYJdzoXAVZQ/edit?usp=sharing)

Legenda delle stime:
* 0,5 = 1h o meno
* 1 = 1-2h
* 2 = mezza giornata
* 3 = meno di 2 giorni
* 5 = qualche giorno

Gli aspetti più rilevanti di questo meeting sono stati:
- Riconoscere che utilizzare il numero 0 come valore di story point per indicare lavori di 1h o meno non faceva rendere bene conto della quantità di story point totale. Di conseguenza quel valore è stato cambiato a 0,5
- Aggiunta dell'item "Testing sprint 1" riferito alla creazione dei test relativi agli item dello sprint 1 (decisione presa in questo meeting a causa del fatto che il meeting Product backlog refinement era già stato effettuo quando è stata comunicato il bisogno di aggiungere quest'item)
- Riconoscere di non aver previsto delle feature all'interno della user story "condivisione_visualizzazione" e quindi sono state riadattate le stime rispetto a quelle fatte nello sprint precedente
### Test cases
[Test cases](https://docs.google.com/spreadsheets/d/1qjsGf1PX_Jsplfi0Ug7DAxBSbGieFVsf4zzdOtz7cZI/edit?usp=sharing)

Note:
* Dato che i materiali relativi allo sprint 1 non potevano essere modificati:
> * Il documento dei test cases dello sprint 1 è stato duplicato e gli sono stati aggiunti i test cases aggiuntivi e i risultati ottenuti da tutti i test
> * I test dichiarati nello sprint 1 non coincidono perfettamente con i test creati durante lo sprint 2. Questo anche a causa del fatto che durante lo sprint 1 non si conoscevano ancora bene le modalità di implementazione che sarebbero state adottate durante lo sviluppo dei test
### Sprint review
Grazie all'implementazione della CI/CD con le github action è stato automatizzato il processo di fruizione della demo sulla VPS.
Questo processo automatizza anche la fruizione delle versioni stabili dell'applicazione.
### Product backlog refinement
Le decisioni degne di nota effettuata durante questo meeting sono:
* La feature "condivisione_modifica" è ancora migliorabile, perchè è possibile aggiungere altre funzionalità utili, quindi sarebbe utile aggiungere un item riguardante il miglioramento di questa feature
* E' stato diviso l'item "Filtri" ed è stato creato il nuovo item "Tag", dato che è stato riconosciuto che bisogna implementare una base, riguardante i tag, che non è direttamente legata all'argomento dei filtri
# Server produzione-develop e db applicazione-test
### Sprint retrospective
Rispetto allo sprint precedente c'è stata una migliore organizzazione del lavoro. Infatti, mediamente i membri del team sono riusciti a portare avanti il loro lavoro in sincronia con gli altri e quindi si sono verificate poche situazioni dove un membro del team doveva attendere che un altro finisse un suo task.

Ciononostante, è stato fatto notare che, soprattutto a causa di impegni derivanti dal tirocinio, ogni membro del team ha avuto meno tempo del previsto da poter dedicare allo sprint. Infatti si è potuto notare dal burndown chart che c'è stato un grande ritardo iniziale che il team non è riuscito a recuperare.

Inoltre sono stati riscontrati problemi di implementazione nella creazione dei test e nella feature "condivisione_modifica" (quest'ultima perchè n'è stata sottovalutata la difficoltà) che hanno creato ulteriore ritardo durante i giorni intermedi di sprint.
Complessivamente la somma dei ritardi ha portato alla mancato completamento di alcuni item previsti nello sprint ("Allegati", "Temi" e "ricerca nel testo").

Durante il prossimo sprint (ipotetico), si dovrà continuare ad aggiungere funzionalità e a migliorare quelle presenti, in modo tale da migliorare l'esperienza dell'utente. Quindi, come accennato prima, faranno parte del prossimo sprint i 3 item non completati nello sprint precedente ed eventualmente l'item riguardante le migliorie della feature condivisione_modifica.
## Sezione finale
### Diagramma infrastrutturale del deploy finale

### CI/CD

### Stack tecnologico

### Conclusioni
Il progetto è arrivato ad un buon punto, nonostante non sia stato finito.

Il problema principale del mancato completamento del progetto è stato il fatto che tutti i membri del team dovevano seguire contemporaneamente anche la loro attività di tirocinio. Infatti si è dovuto dedicare un tempo non indifferente ad essa, lasciando meno tempo del previsto al progetto stesso.

In secondo luogo c'è stato un problema di organizzazione che, con il progresso del progetto, è migliorato e quasi completamente risolto.

Ciononostante il team è riuscito a:
* Sfruttare al meglio parte delle tecnologie viste a lezione (CI/CD, jwt, ...), integrandole con altre presenti in contesti aziendali (VPS, nginx, AWS, ...), per poter sperimentare ulteriori approcci
* Impiegare le metodologie agili per poter sviluppare l'applicazione decisa per il progetto. Infatti:
> * E' stata rispettata la struttura organizzativa a sprint, anche se i tempi non sono stati gestiti al meglio
> * Sono stati effettuati e documentati tutti i meeting necessari
> * E' stato sfruttato il principio agile per poter adattare l'organizzazione dei task e degli item a seguito degli imprevisti riscontrati durante lo sviluppo del progetto
# ELOGIO FINALE