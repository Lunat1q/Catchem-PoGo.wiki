#Operation
***Q : Ich habe den Bot heruntergeladen, aber ich finde einfach keinen Weg den Bot zu starten.***  
A : Du hast wahrscheinlich den "Source Code" heruntergeladen und nicht das neuste "Release". Lade dir [hier](https://github.com/Lunat1q/Catchem-PoGo/releases) die neuste Version von Catchem herunter (=Catchem_x.x.x.x_buildx.7z). Des Weiteren könnt ihr für mehr Details unsere [Installationsanleitung](https://github.com/Lunat1q/Catchem-PoGo/wiki/Installationsanleitung) besuchen.



***Q : Cathem benutzt leider keine Pokestops?***  
A : Kontrolliere in deinen Einstellungen ob "loot pokestops" aktiv ist.
![](https://i.gyazo.com/2b88e93f97412a8716d6a554ddba4c66.png)



***Q : Alle Pokemon fliehen und/oder ich erhalte keine Items von Pokestops?***  
A : Du hast wahrscheinlich einen Softbann erhalten. Beachte, dass du in 23 Stunden nicht mehr als 1000 Pokemon fangen und nicht mehr als 2000 Pokestops benutzen darfst
Außerdem gibt es einen IP-Bann bei dem dir weder Pokemon noch Pokestops angezeigt werden. Um den Bann aufzulösen, musst du deinen Router neu starten, sofern du eine dynamische IP-Adresse besitzt. Falls ihr keine dynamische IP besitzt könnt ihr einen Proxy oder VPN client dazu benutzen den Bann zu umgehen. Natürlich könnt ihr auch einfach warten bis eure IP wieder funktioniert (15min bis zu 24h).



***Q : Wo finde ich den Mapzen API/Google API Schlüssel?***  
A : Falls ihr bereits einen Schlüssel erstellt habt, könnt ihr den Mapzen API Schlüssel [**hier**](https://mapzen.com/developers/sign_in) und euren Google API Schlüssel [**dort**](https://developers.google.com/maps/documentation/directions/) finden. Hier findet ihr eine detailierte Anleitung zur Erstellung des [**Google Schlüssels**](https://github.com/Lunat1q/Catchem-PoGo/wiki/Google-Directions-API-(Deutsch)) bzw. des [**Mapzen Schlüssels**](https://github.com/Lunat1q/Catchem-PoGo/wiki/Mapzen-(Deutsch)), falls ihr noch keinen besitzt.



***Q : Wie benutze ich einen Proxy bzw. was ist bei der Benutzung eines Proxys zu beachten?***  
A :  Proxys sind hilfreich beim Umgehen eines IP-Banns, um mehrere Accounts gleichzeitig zu boten oder um den Bot in anderen Ländern zu verwenden. Es wird dabei empfohlen nur gekaufte und private Proxys zu verwenden, da diese sicherer und auch anonymer sind. Proxys die frei zugänglich sind führen häufig zu einem schnellen Bann. Unterstütze Proxy-formate sind "https" oder "Socks5". Diese findet ihr zum Beispiel [hier](https://www.sslprivateproxy.com/billing/aff.php?aff=684). Außerdem erhaltet ihr dort 20% Rabatt mit dem Code POKE20.
![Imgur](http://i.imgur.com/S4hv3Yd.jpg)
* **UseProxy:** Aktiviert bzw. Deaktiviert die Verwendung eines Proxy-Servers.    
* **Login:** Benutzername für den Proxy. Falls nicht gebraucht, leer lassen.    
* **Password:** Passwort für den Proxy. Falls nicht gebraucht, leer lassen.    
* **Host:Port:** Tragt hier eure Proxy Server IP ein.  



***Q : “Niantic Servers unstable, throttling API Calls.” Fehler.***  
A :  Sofern dieser Fehler nur ungefähr ein Mal pro Stunde auftaucht, müsst ihr euch keine Sorgen machen. Falls ihr diese Meldung jedoch öfter seht, habt ihr wahrscheinlich zu geringe Verzögerungen (="delays") eingestellt oder ihr botet gleichzeitig mehrere Accounts über die selbe IP-Adresse. Falls ihr eure Einstellungen dann nicht ändert, kann das zu einem IP-Bann führen. Es wird empfohlen nur einen Account pro IP-Adresse zu verwenden.



***Q :  Kann ich mit Catchem Pokemon "snipen"?***  
A :  "Snipen" funktioniert mit Catchem nicht, da es sehr riskant ist und sehr wahrscheinlich einen Bann zur Folge hat. Jedes Pokemon besitzt eine einzigartige Identifikationsnummer (wie unten zu sehen), sodass "Niantic" sehr einfach erkennen kann, wo ihr eure Pokemon gefangen habt.
![](https://i.gyazo.com/2593b51902396ec398ef0e142854c740.png)



***Q : Wie kann ich ein Team mit Hilfe von Catchem auswählen?***  
A :  Unter der Kategorie "Player" könnt ihr in der Ecke rechts oben ein "PokeBall" Symbol sehen. Wenn Stufe 5 erreicht habt und ihr dann das Symbol anklickt, könnt ihr euer gewünschtes Team auswählen.



***Q : Ich erhalte die Meldung “No usable PokeStops found in your area. Is your maximum distance too small? error”***  
A :  Es gibt zwei mögliche Ursachen, weshalb ihr die Meldung erhaltet.
1. Ihr habt falsche Koordinaten eingetragen und es gibt tatsächlich keine Pokestops in dem Bereich. Falls dies der Fall ist stoppt den Bot und gebt die richtigen Koordinaten ein.
2. Ihr habt wohl einen IP-Bann erhalten. Dieser kann von 30min bis zu 24 Stunden dauern. Um den IP-Bann schneller zu beenden könnt ihr einen Proxy oder VPN client verwenden.



***Q : Ich möchte mehrere Accounts zur selben Zeit boten.***  
A :  Es ist empfohlen mit jeder IP-Adresse nur einen Bot zu verwenden, da ansonsten ein IP-Bann nur eine Frage der Zeit ist. Um sicher mehrere Accounts gleichzeit zu benutzen solltet ihr euch private Proxys kaufen. Diese findet ihr zum Beispiel [hier](https://www.sslprivateproxy.com/billing/aff.php?aff=684). Außerdem erhaltet ihr dort 20% Rabatt mit dem Code POKE20. Für mehr Informationen lest euch die Antwort auf die Frage "Wie benutze ich einen Proxy bzw. was ist ... zu beachten?" durch.


***Q : Welche Geräteinformationen soll ich verwenden?***  
A :  Die API simuliert ein iOS Gerät, sodass ihr auch die Daten eines Solchen verwenden solltet. Außerdem könnt ihr für mehr Details unsere [Installationsanleitung](https://github.com/Lunat1q/Catchem-PoGo/wiki/Installationsanleitung) besuchen. Hier zum Beispiel ein iPhone 5: 
![Imgur](http://i.imgur.com/QEeI9uZ.jpg) 


***Q : Was bedeutet “ev, mb, nc, nt, tf” im Inventar?***  
A : Mit "ev" markierte Pokemon befinden sich auf der "Entwickeln" Liste. Mb steht für Pokemon, für die ein "Masterball" verwendet wird. Pokemon mit nc befinden sich auf der "Nicht Fangen" Liste und Pokemon mit nt auf der "Nicht Verschicken" Liste. Für Pokemon, die im "Transferfilter" eingetragen sind, gibt es die Markierung tf.