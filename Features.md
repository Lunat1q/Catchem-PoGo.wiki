\#1 When bot pauses because you reached poke/pokestop limit per hour, you can set a new initial location just by double clicking on the map. (You will see trainer moving, and when the bot restarts that is going to be the new initial position).

\#2 MapzenAPI
MapzenAPI required to receive proper Altitude for Lat, Long pair. If you will not do it, Altitude will be randomized. To get a key visit https://mapzen.com/documentation/search/api-keys-rate-limits/. You will need a GitHub account then you will be able to receive an "Elevation API key".  

<h3>How-To use Google Directions API</h3>
Here is the link to dev console: https://console.developers.google.com/projectselector/apis/enabled
Guide: https://developers.google.com/maps/documentation/javascript/directions
Key type: server
At the start bot select 20 pokestops to build a route from, he send request to build a route trough them to Google Directions API, then he starts to move through it.
20 pokestops is being selected in case to reduce API key usage, which is limited up to 2500 requests per day.
<br><b>Green line</b> on the map - pokestops to optimize, in the order
<br><b>Red line</b> - route from Google Directions API

### How to transfer your hard designed custom route
You want to transfer to the new release of catchem but don't want to lose your custom route?
This is for you: make a copy of your old catchem.json of the old release and in the folder of the new release just 
copy the routeinfo to the new catchem.json of the new release.