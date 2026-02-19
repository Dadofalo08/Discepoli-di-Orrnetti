# Discepoli-di-Orrnetti
Il funzionamento dell'applicazione richiede subito la lettura da file degli elettrodomestici, la quale viene gestita dal codice e non richide nulla all'utente.
Quando l'applicazione si apre si posson modificare il numero di pannelli, stato e modalità di tutti gli elettrodomestici.
Per modificare il meteo c'è la scheda apposita, che permette di modificare il meteo della giornata e la temperatutra.
Dopo di che si può iniziare la simulazione vera e propria, avanzando di ora in ora verrà simulata la produzione di energia, la quale dipende dall'ora, temperatura e meteo.
A fine giornata i dati raccolti riguardanti produzione totale, consumo totale e consumo previsto vengono salvati su un file di testo.

Il codice è strutturato principalmente nelle classi Meteo e PannelloFotovoltaico, poichè svolgono le logiche di efficienza dei panneli e l' avanzare della giornata.
Il tutto poi viene chiamato nella classe MAIN GUI, la quale gestisce la GUI e i l'avanzare della giornata.


Falocchi Davide
