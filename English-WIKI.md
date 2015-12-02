#MyWeather - Wiki <img src="https://cdn2.iconfinder.com/data/icons/world-flag-icons/128/Flag_of_United_Kingdom.png" align="right" height="48" width="48"/>
Welcome on the wiki of MyWeather, the app that can tell you right away what is the weather like in each city, street or point of interest.

###How does it work?
The program is developed in Java and it uses the Geocoding's API provided from Google and the OpenWeather's one.
Once MyWeather recives the input about the locality it links to Google's service where it downloads a XML file and through XPath's library it gives you the informations contained. Once extrapolated all the data it sends a request to OpenWeather  that contains informations about latitude and longitude. In turn the website gives back a XML file containing all the meteorological information. At the end it's been used again the XPath's library on the document just downloaded to get all the information needed. Those information will show on the screen.
The interaction with the user occurs through a basic visual interface developed in JavaFX.

###Used services
* <h5>NetBeans 8.02:</h5>
Used as a developing environment, it's a software distribuited by Oracle that allows to program in different languages.
* <h5>Scene Builder 8.0.0:</h5>
Software used to create visual interfaces in a easier and faster way.
* <h5>Google Maps Geocoding:</h5>
Service offered by Google to convert each address or intrest point in geographical coordinates(latitude and longitude).
* <h5>OpenWeather API:</h5>
Meteorological site that given the coordinates allows to get weather conditions without paying.
* <h5>Xpath 3.0:</h5>
Language that allows to find nodes and informations contained in XML file.

<br>
<br>
<div align="center">
<a href="https://github.com/5AI-2015-TPI-pollini/progetto-java-xml-MatteoNervino/wiki/Italian-WIKI"><img src="http://findicons.com/files/icons/662/world_flag/256/flag_of_italy.png" align="center" height="48" width="48"/></a> </div>     
<h6 align="center">Go to italian WIKI</h6>
