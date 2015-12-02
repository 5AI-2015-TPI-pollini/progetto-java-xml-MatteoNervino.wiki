
#MyWeather - Wiki <img src="http://findicons.com/files/icons/662/world_flag/256/flag_of_italy.png" align="right" height="48" width="48"/>

Benvenuto sulla Wiki di MyWeather, il programma che sa dirti in tempo reale le condizioni climatiche di qualsiasi città, via o punto di'interesse.


###Come funziona?
Il programma è sviluppato in Java ed utilizza le API di Geocoding fornite da Google e quelle di OpenWeather.
MyWeather una volta ricevuto l'input con la località dall'utente si collega al servizio di Google dal quale scarica un file di tipo XML e tramite la libreria XPath ricava le informazioni contenute in esso. Una volta estrapolati i dati il programma invia una richiesta a OpenWeather contenente longitudine e latitudine della posizione scelta il quale a sua volta restituisce un file XML contenente le condizioni meteorologiche. Infine viene utilizzato di nuovo la libreria XPath sul documento appena scaricato per ottenere le informazioni necessarie le quali verranno mostrate a schermo.
L'interazione con l'utente avviene attraverso un interfaccia grafica basilare sviluppata in JavaFX tramite SceneBuilder.

###Servizi Utilizzati
* <h5>NetBeans 8.02:</h5>
Utilizzato come ambiente di sviluppo, è un software distribuito dalla Oracle che permette di programmare in piu' linguaggi.
* <h5>Scene Builder 8.0.0:</h5>
Software utilizzato per creare l'interfaccia grafica in modo piu' semplice e immediato.
* <h5>Google Maps Geocoding:</h5>
Servizio offerto da Google per convertire un qualsiasi indirizzo o punto d'interesse in coordinate geografiche(latitudine e longitudine).
* <h5>OpenWeather API:</h5>
Sito meteorologico che, date le coordinate, permette in modo gratuito di ottenere le condizioni meteo di un qualsiasi luogo.
* <h5>Xpath 3.0:</h5>
Linguaggio che permette di individuare nodi e informazioni contenute in un file XML.

<br>
<br>
<div align="center">
<a href="https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-MatteoNervino/wiki/English-WIKI"><img src="https://cdn2.iconfinder.com/data/icons/world-flag-icons/128/Flag_of_United_Kingdom.png" align="center" height="48" width="48"/></a> </div>     
<h6 align="center">Vai alla WIKI in inglese</h6>
