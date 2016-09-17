## Was ist Google Directions API?
Die Google Directions API wurde in Catchem als optionale Wegfindung eingeführt. Der Bot nutzt die API, um Daten von Google für die Strecke zwischen den Pokestops zu erlangen. Der Bot erfragt eine Strecke über 20 Pokestops und läuft diese ab, bevor eine weitere Anfrage gestellt wird. Auf diese Weise wird es ermöglicht unter der Grenze bei Google von 2500  Anfragen am Tag zu bleiben.

Wenn ihr Google Directions API nutzt, seht ihr verschiedenfarbige Strecken im Bot:
* **Grün** - Optimale Direktverbindung zwischen den Pokestops. 
* **Rot** - Ermittelte Strecke durch die Google Directions API.
* **Blau** - Zurückgelegte Strecke des Bots.

# Installationsanleitung

* Geht auf die [Google API Konsole](https://console.developers.google.com/projectselector/apis/enabled ):   
![](https://images-1.discordapp.net/.eJwtyEEOhCAMAMC_8ACKhSj4G4IEjdoSWuNhs3_fy85xPuYZl1nNrtplBdgOKTw2K8ojt2obc7tq7ofYwjdk1Vz2u5IK4LR4hyHNMYS0oPP4rxgjTik6P4cED53EL9lOzXx_BtMi3g.2bUs92taEqkrkA9FSqAKBa2ss7M.png)  
* Startet ein neues Projekt und wählt einen beliebigen Namen sowie den App Engine-Speicherort aus:  
![](https://i.gyazo.com/4d26b66fb0b3e4f3b6e1cc961e18ac6b.png)  
\*Anmerkung: Engine Speicherort ist frei wählbar, optimal wäre aber natürlich Europa:  
![](https://i.gyazo.com/1b591665a74a70c47b3ed07cd5fd18e8.png)  
* Aktiviert die API Fumktion:  
![](https://i.gyazo.com/3504c11e7342bd32f8a9eb57ba6dcf69.png)  
* Wählt in der Bibliothek die Anwendung “Google Maps Directions API” aus:  
![](https://i.gyazo.com/0b3773f59de8f7794b4eb985c19f2b46.png)  
* Klickt dann auf aktivieren:  
![](https://i.gyazo.com/e256e014c3691d3c4ae8a2dde8c34838.png)  
* Nun müsst ihr eure Anmeldedaten erstellen:  
![](https://i.gyazo.com/d482ecdc748d8a541b3907cea1890dad.png)  
* Anleitung zur Erstellung der Anmeldedaten:  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cACKBUW8DUGCZtoSWrOPZXffx97n-5hnXGYzh2qXDWA_pfDYrSiP3KptzO2quZ9iC9-QVXM57koqgFP0DkNa1hBSROfxXx7n1cU4J79MDh56Eb_Jdmrm-wMF6yLS.QKgIGEm1IXlhL4RuaewWaLxx1b4.png)  
* Wählt “Google Maps Directions API” und “Web Server” aus  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cAAqbafD2xAkaKaU0Jp9LLv7PvY-38fd43Sr2826rgDboVnG5tVkpFp8FalnSf1Qn-WCZJbyfpVmChgWmpDj_GSOC06E_yIKGJk4PDDOcLdXk3fzvVX3_QEFWCLO.Y5zUU6mC-dGaTGHPmI0JG4Kwur0.png)  
* Erstellt den API Schlüssel:  
![](https://images-1.discordapp.net/.eJwlyMENwyAMAMBdGACDsUrINoggEjWxETjqI-ruffSe95h7nGY1u2qfK8B2zCJjs1Nl5FZtE2lnzf2YtsgFWTWX_aqsE9DH4JDSayFKEV3Af4UQXULvaSEf4eY3y4dt52a-PwVMIsw.UXpM1SFed2k8ptOSUjwIfg0oKjU.png)  
* Den Schlüssel könnt ihr nun kopieren und in den Boteinstellungen eintragen:  
![](https://images-2.discordapp.net/.eJwlyFEOgyAMANC7cACqpRHxNgQJmmlLaM0-lt19H3uf7-OecbnNHWZdN4D91CJj92oycqu-ibSr5n6qL3JDNsvluCubAs4xTEhpWYlSxCngvwLhjDGmBZFWePjF8mbfubnvDwXDItM.MgrtgPb6NkXJICZyTu1EFY1I-7c.png)  

