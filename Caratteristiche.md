\#1 Quando il bot va in pausa perche' hai raggiunto il limite massimo di pokemon/pokestop per ora, puoi impostare una nuova locazione semplicemente facendo doppio click sulla mappa (vedrai il tuo allenatore muoversi e quando il bot ricominciera' a lavorare quella sara' la posizione da cui partira').

\#2 MapzenAPI
La MapzenAPI e' richiesta per ricevere la giusta altituidine data la coppia Lat, Lng. Se non la userai, l'altitudine sara' generata casualmente. Per ottenere una chiave (key) visita https://mapzen.com/documentation/search/api-keys-rate-limits/. Ti servira' un account GitHub, poi sarai in grado di ricevere una chiave per l'altitudine ("Elevation API key").  

### Come trasferire i tuoi percorsi sudatamente disegnati
Vuoi passare alla nuova release di Catchem ma non vuoi perdere i tuoi percorsi? Questa e' per te: fai una copia del vecchio catchem.json della vecchia release e nella cartella della nuova release incolla le routeinfo nel nuovo catchem.json della nuova release.