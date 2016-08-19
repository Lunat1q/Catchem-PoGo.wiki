\#1 When bot pauses because you reached pokemon/pokestop limit per hour, you can set a new initial location just by double clicking on the map. (You will see trainer moving, and when the bot restarts that is going to be the new initial position).

\#2 MapzenAPI vs OpenLS :  
MapzenAPI required to receive proper Altitude for Lat, Long pair. If you will not do it, Altitude will be randomized. To get a key visit https://mapzen.com/documentation/search/api-keys-rate-limits/. You will need a GitHub account then you will be able to receive an "Elevation API key".  

OpenLS - if checked, MobBot routing AND Mapzen will be disabled, bot will try to get route and altitude from Openrouteservice (OpenLS), but it's hightly unstable.