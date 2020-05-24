ARRAY: è una sequenza di oggetti dello stesso tipo;

OGGETTO: è una collezione di dati di diverso tipo;

VARIABILE: è una tripla nome-valore-tipo la possiamo immaginare come un contenitore e si può definire materialmente come la cella di memoria 
<SPAN>: è un contenitore semplice a cui puoi dargli un id;

GIOCO MEMORY GAME
Il codice si divide in due parti la parte HTML e una parte in Java
nella parte dell'HTML abbiamo la struttura della pagina (titolo, grandezze, il punteggio, il tavolo da gioco), 
nella parte dell'Java script abbiamo il codice per far funzionare il gioco.
 
L'EVENTO DOMContentLoaded si attiva quando il documento HTML iniziale è stato completamente caricato e analizzato;

per prima cosa abbiamo creato una costante chiamata carteArray, al suo interno si dichiarano le carte attribuendogli il nome e l'immagine, lo abbiamo ripetuto 2 volte dato che ci devono essere due coppie per ogni immagine,
dopo di che si crea il tavolo da gioco, la funzione: _document.querySelector('.tavolo');_ vuol dire che stiamo selezionando il tavolo da gioco,
dopo di che si distribuiscono le carte sul tavolo da gioco e ogni volta che viene inserita una carta viene identificata con il numero della posizione;
dopo di che con la funzione _add eventLister_ viene associato un evento al nome scopri carta;
dopo di che abbiamo dato alle carte una "cover" in modo tale che sembrassero girate, e solo dopo averle cliccate la carta avrebbe cambiato sfondo.
una volta cliccate due carte richiamo la funzione "controllaCarte", ma lo faccio dopo un certo intervallo di tempo (100ms) per dare tempo al Browser di completare la sostituzione dell'immagine dell'ultima carta scoperta.
Questo è necessario perché Javascript è un linguaggio asyncrono, e mentre il browser avvia la sequenza per la sostituzione dell'immagine, il resto del codice viene eseguito in contemporanea.
Se le carte coincidono devo far apparire un messaggio con scritto: "bravo +1"; per fare questo abbiamo utilizzato un If;
Inoltre se le carte sono uguali devo toglierle dal tavolo, per fare questo abbiamo sostituito le carte delle due posizioni cliccate con una carta bianca, proprio come lo sfondo.
Se le due carte non coincidono deve apparire un messaggio con scritto "boo riprova di nuovo", per fare ciò abbiamo utilizzato un alert.
Infine in entrambi i casi svuotiamo l'array delle carte scelte per il nuovo turno.





