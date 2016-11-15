## Was ist Google Directions API?
Die Google Directions API wurde in Catchem als optionale Wegfindung eingeführt. Der Bot nutzt die API, um Daten von Google für die Strecke zwischen den Pokestops zu erlangen. Der Bot erfragt eine Strecke über 20 Pokestops und läuft diese ab, bevor eine weitere Anfrage gestellt wird. Auf diese Weise wird es ermöglicht unter der Grenze bei Google von 2500  Anfragen am Tag zu bleiben.

Wenn ihr Google Directions API nutzt, seht ihr verschiedenfarbige Strecken im Bot:
* **Grün** - Optimale Direktverbindung zwischen den Pokestops. 
* **Rot** - Ermittelte Strecke durch die Google Directions API.
* **Blau** - Zurückgelegte Strecke des Bots.

# Installationsanleitung

* Geht auf die [Google API Konsole](https://console.developers.google.com/projectselector/apis/enabled ) und loggt euch mit eurem Google Account ein:   
![Imgur](http://i.imgur.com/H7PM0Cb.jpg)

* Startet ein neues Projekt und wählt einen beliebigen Namen sowie den App Engine-Speicherort aus:  
![Imgur](http://i.imgur.com/jCgKCES.jpg)

![Imgur](http://i.imgur.com/XWq0E3A.jpg)

!![Imgur](http://i.imgur.com/6hdUO6S.jpg) 
\*Anmerkung: Das Erstellen des Projektes nimmt etwas Zeit in Anspruch:  

* Aktiviert die API Fumktion:  
![](https://i.gyazo.com/3504c11e7342bd32f8a9eb57ba6dcf69.png)  

* Wählt in der Bibliothek die Anwendung “Google Maps Directions API” aus:  
![](https://i.gyazo.com/0b3773f59de8f7794b4eb985c19f2b46.png)  

* Klickt dann auf aktivieren:  
![](https://i.gyazo.com/e256e014c3691d3c4ae8a2dde8c34838.png)  

* Wiederholt das Ganze mit der ”Google Maps Elevation API”. 

* Jetzt klickt ihr bitte auf ”Zugangsdaten” und danach erstellt ihr die Anmeldedaten:  
![Imgur](http://i.imgur.com/ZxHgcqV.jpg)  

* Wählt “API-Schlüssel” aus:  
![Imgur](http://i.imgur.com/Ty3HMtl.jpg) 

* Der Schlüssel wurde erstellt und ihr könnt ihn nun in den Boteinstellungen eintragen:  
![Imgur](http://i.imgur.com/PZs2zXg.jpg)

