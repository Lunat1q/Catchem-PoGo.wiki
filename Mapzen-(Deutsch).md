### Was ist der Mapzen Unified API Schlüssel?  

Der Mapzen Unified API Schlüssel beinhaltet sowohl die Mapzen Elevation API, als auch die Mapzen Wegfindungs API.

-**Mapzen Elevation** ist eine API, die der Bot nutzt, um die notwendigen Höhendaten für den jeweiligen aktuellen Standort zu bekommen.      
-**Mapzen Wegfindung** ist eine optionale API, die genutzt werden kann, um präzisere Standortdaten und eine genauere Wegfindung zu gewährleisten. Der Bot nutzt die API, um Daten von Mapzen für die Strecke zwischen den Pokestops zu erlangen. Der Bot erfragt eine Strecke über 20 Pokestops und läuft diese ab, bevor eine weitere Anfrage gestellt wird. Auf diese Weise wird es ermöglicht unter der Grenze bei Mapzen von 2500 Anfragen am Tag zu bleiben.

Wenn ihr die Mapzen API nutzt, seht ihr verschiedenfarbige Strecken im Bot:

* **Grün:** Optimale Direktverbindung zwischen den Pokestops.
* **Rot:** Ermittelte Strecke durch die Mapzen API.
* **Blau:** Zurückgelegte Strecke des Bots.

## Installation    
1) Geht auf die [Mapzen Entwickler](https://mapzen.com/developers) Seite.    
2) Meldet euch mit einem GitHub Account an, indem ihr das Feld "Continue with github" in der Mitte der Seite anklickt.    
3) Klickt auf "+ New Key", um einen API Schlüssel zu generieren.    
4) Kopiert euch den gerade generierten Schlüssel in Mapzen.    
5) Öffnet den Catchem Bot und geht in die Einstellungen für den Bot, der den API Schlüssel nutzen soll.    
6) Setzt einen Haken bei “Benutzt Mapzen Elevation API” und "Benutzt aufdeckende Wegfindung".    
7) Ändert den Wegfindungsdienst in "MapzenValhalla".    
8) Fügt den kopierten API Schlüssel in das Feld ein.    
9) Speichert die Einstellungen.         


***

***


## Grafische Installationsanleitung

* **Schritt 1**
![MAPZEN](http://s9.postimg.org/md2c5whpr/screenshot_24.png) 

* **Schritt 2**
![MAPZENGITHUB](http://s9.postimg.org/kzapaligf/screenshot_25.png)

* **Schritt 3** 
![MAPZENKEYS](http://s11.postimg.org/w583s4lkj/screenshot_23.png)   

* **Schritt 4 bis 8** 
![DO THIS](http://s11.postimg.org/wgpk4w20j/screenshot_22.png)  

