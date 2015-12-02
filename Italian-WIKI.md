
#MyWeather - Wiki <a href="https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-MatteoNervino/wiki/English-WIKI"><img src="https://cdn2.iconfinder.com/data/icons/world-flag-icons/128/Flag_of_United_Kingdom.png" align="right" height="48" width="48"/></a>

Benvenuto sulla Wiki di MyWeather, il programma che sa dirti in tempo reale le condizioni climatiche di qualsiasi città, via o luogo di'interesse.

###Come funziona?
Il programma è sviluppato in Java ed utilizza le API di Geocoding fornite da Google e quelle di OpenWeather.
MyWeather una volta ricevuto l'input con la località dall'utente si collega al servizio di Google dal quale scarica un file di tipo XML e tramite la libreria XPath ricava le informazioni contenute in esso. Una volta estrapolati i dati il programma invia una richiesta a OpenWeather contenente longitudine e latitudine della posizione scelta il quale a sua volta restituisce un file XML contenente le condizioni meteorologiche. Infine viene utilizzato di nuovo la libreria XPath sul documento appena scaricato per ottenere le informazioni necessarie le quali verranno mostrate a schermo.
L'interazione con l'utente avviene attraverso un interfaccia grafica basilare sviluppata in JavaFX tramite SceneBuilder.

###Servizi Utilizzati
* <h5>NetBeans 8.02:</h5>
Utilizzato come ambiente di sviluppo, è un software distribuito dalla Oracle che permette di programmare in piu' linguaggi.
* <h5>Scene Builder 8.0.0:
Software utilizzato per creare l'interfaccia grafica in modo piu' semplice e immediato
* <h5>
