#MyWeather - Wiki

MyWheather è un programma sviluppato in java che data una località restituisce le condizioni meteorologiche attuali. Per fornire i seguenti dati il programma si appoggia sul servizio di Geocoding di Google e le API di OpenWeatherMap.

###Come funziona?
Il software utilizza una richiesta di tipo HTTP contenente l'indirizzo inserito dall'utente la quale viene inviata al server di Google, quest'ultimo restituisce un file di tipo XML contenente le informazioni riguardanti la località.
A seguito di questa prima azione viene utilizzata la libreria XPath per estrapolare dal documento appena ricevuto la latitudine e la longitudine.
Viene mandata un altra richiesta di tipo HTTP, contenente le coordinate, al server di OpenWeatherMap il quale a sua volta restituirà un file XML con le condizioni meteorologiche.
Infine i dati raccolti verranno mostrati all'utente tramite interfaccia grafica.


