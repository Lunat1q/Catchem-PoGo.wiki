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
\*Anmerkung: Das Erstellen des Projektes nimmt etwas Zeit in Anspruch:  
!![Imgur](http://i.imgur.com/6hdUO6S.jpg) 
* Aktiviert die API Fumktion:  
![](https://i.gyazo.com/3504c11e7342bd32f8a9eb57ba6dcf69.png)  
* Wählt in der Bibliothek die Anwendung “Google Maps Directions API” aus:  
![](https://i.gyazo.com/0b3773f59de8f7794b4eb985c19f2b46.png)  
* Klickt dann auf aktivieren:  
![](https://i.gyazo.com/e256e014c3691d3c4ae8a2dde8c34838.png)  
* Wiederholt das Ganze mit der ”Google Maps Elevation API”.
![](https://i.gyazo.com/d482ecdc748d8a541b3907cea1890dad.png)  
* Jetzt klickt ihr bitte auf ”Zugangsdaten” und danach erstellt ihr die Anmeldedaten:  
![Imgur](http://i.imgur.com/ZxHgcqV.jpg)  
* Wählt “API-Schlüssel” aus:  
![Imgur](http://i.imgur.com/Ty3HMtl.jpg) 
* Erstellt den API Schlüssel:  
![](https://images-1.discordapp.net/.eJwlyMENwyAMAMBdGACDsUrINoggEjWxETjqI-ruffSe95h7nGY1u2qfK8B2zCJjs1Nl5FZtE2lnzf2YtsgFWTWX_aqsE9DH4JDSayFKEV3Af4UQXULvaSEf4eY3y4dt52a-PwVMIsw.UXpM1SFed2k8ptOSUjwIfg0oKjU.png)  
* Den Schlüssel könnt ihr nun kopieren und in den Boteinstellungen eintragen:  
![](https://images-2.discordapp.net/.eJwlyFEOgyAMANC7cACqpRHxNgQJmmlLaM0-lt19H3uf7-OecbnNHWZdN4D91CJj92oycqu-ibSr5n6qL3JDNsvluCubAs4xTEhpWYlSxCngvwLhjDGmBZFWePjF8mbfubnvDwXDItM.MgrtgPb6NkXJICZyTu1EFY1I-7c.png)  

