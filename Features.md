\#1 When bot pauses because you reached poke/pokestop limit per hour, you can set a new initial location just by double clicking on the map. (You will see trainer moving, and when the bot restarts that is going to be the new initial position).

\#2 MapzenAPI
MapzenAPI required to receive proper Altitude for Lat, Long pair. If you will not do it, Altitude will be randomized. To get a key visit https://mapzen.com/documentation/search/api-keys-rate-limits/. You will need a GitHub account then you will be able to receive an "Elevation API key".  

### How to transfer your hard designed custom route
You want to transfer to the new release of catchem but don't want to lose your custom route?
This is for you: make a copy of your old catchem.json of the old release and in the folder of the new release just 
copy the routeinfo to the new catchem.json of the new release.