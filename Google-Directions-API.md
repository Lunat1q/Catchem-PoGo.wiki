## What is the Google Directions API?
The Google Directions API is implemented in Catchem as one of three (3) Routing Service Providers. The bot will use the API to pull data from Google on the routes in between pokestops. The bot will pull a route between 20 pokestops and follow that route before asking for another route from google, allowing you to use the API well under the 2500 Request Maximum per day.

When using the Google Directions API you will see a few routes on the map, These are:
* **Green** - Optimal Pokestop Path, provided by Discovery Pathing setting. 
* **Red** - Path acquired from Routing Service Provider, will hit all pokestops found through Discovery Pathing.
* **Blue** - The Bots most recently traveled path.

# Setup Guide

* Go to the [Google API Console](https://console.developers.google.com/projectselector/apis/enabled ).   
![](https://images-1.discordapp.net/.eJwtyEEOhCAMAMC_8ACKhSj4G4IEjdoSWuNhs3_fy85xPuYZl1nNrtplBdgOKTw2K8ojt2obc7tq7ofYwjdk1Vz2u5IK4LR4hyHNMYS0oPP4rxgjTik6P4cED53EL9lOzXx_BtMi3g.2bUs92taEqkrkA9FSqAKBa2ss7M.png)  
* Create project name, select App engine location, accept ToS:  
![](https://images-2.discordapp.net/.eJwtyEEOhCAMAMC_8ADoYiPibwgSNGpLaM0ejH83m-wc5zZXP8xsVtUms3PLJpn7YkW5p1psZa5HSW0Tm_l0STXl9Syk4vwnDOAxjhNiDB4G_6-IiDAGgF9dtBN_yTaq5nkBBNkiww.OYdg5vfFqEhNwh0CtL12AdU_t_U.png)  
\*note: you can use any App Engine Location:  
![](https://images-1.discordapp.net/.eJwtyEEOhCAMAMC_8ACKgAL-hiBBo7aE1njY7N_3snOcj3rGpVa1i3ReAbaDC41Ns9DIrepG1K6a-8G60A1ZJJf9rigMdgrOWJ-W6H0K1jj7rxRn45aQpmgiPHgivag7NvX9AQaqItw.YzqV8d7PBqEDKadOkDnoQ3fjfZs.png)  
* You will need to Enable API:  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cADKCsPhbQgSNNOW0Jp9LLv7THyf72vOsZvZrKpdZoBlk8JjsaI8cqu2Mbe95r6JLXxAVs1lPSqpAD4m7zCk-AohTeg83nWlS8-YAnof4aQ38Ydsp2Z-fwVgIs4.3NQYFEk6GzukYAQDw-zlEnk2xE8.png)  
* From Library you need to select Google Maps Directions API:  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cACKBWF6G4IEzbQltMaPZXffx97n-5h7nGY1u2qXFWA7pPDYrCiP3KptzO2suR9iC1-QVXPZr0oqgFPyDsMSXyEsCZ3Hf3kXMUxpdtG7GW56Ez9kOzXz_QEEqyLE.32ah_LEsdFyVrrXGzkiy5Te0_fs.png)  
* Click on Enable :  
![](https://images-1.discordapp.net/.eJwlyEEOhCAMAMC_8ABaAUH8DUGCRqWE1uxhs3_fg3Ocr3rGpVa1i3ReAbaDM41Ns9BItehKVK-S-sE60w1JJOX9Lk0YzBQsGhf94lwMBq15y044Y3R-wTl4eNrZ6NN0b1X9_gVtItA.Nz5oTpaQ9Rx8eoYBZCFmTVJ333g.png)  
* Then you need to create Credentials:  
![](https://images-2.discordapp.net/.eJwlyFEOwiAMANC7cAC6tSiy2xBG2OLWEtrFD-PdNfF9vre7xuEWt5l1XQDWXYuM1avJyK36JtKOmvuuvsgJ2SyX7axsCjhHmjCk-yOEFHEi_BfNAVOMt18QwcVPlhf7zs19vgVVIss.l5WTLpqkX7nILAuNeZBca7efTNk.png)  
* Settings to create Credentials:  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cACKBUW8DUGCZtoSWrOPZXffx97n-5hnXGYzh2qXDWA_pfDYrSiP3KptzO2quZ9iC9-QVXM57koqgFP0DkNa1hBSROfxXx7n1cU4J79MDh56Eb_Jdmrm-wMF6yLS.QKgIGEm1IXlhL4RuaewWaLxx1b4.png)  
\*you should have as per below:  
![](https://images-1.discordapp.net/.eJwlyFEOgyAMANC7cAAqbafD2xAkaKaU0Jp9LLv7PvY-38fd43Sr2826rgDboVnG5tVkpFp8FalnSf1Qn-WCZJbyfpVmChgWmpDj_GSOC06E_yIKGJk4PDDOcLdXk3fzvVX3_QEFWCLO.Y5zUU6mC-dGaTGHPmI0JG4Kwur0.png)  
* Create API Key:  
![](https://images-1.discordapp.net/.eJwlyMENwyAMAMBdGACDsUrINoggEjWxETjqI-ruffSe95h7nGY1u2qfK8B2zCJjs1Nl5FZtE2lnzf2YtsgFWTWX_aqsE9DH4JDSayFKEV3Af4UQXULvaSEf4eY3y4dt52a-PwVMIsw.UXpM1SFed2k8ptOSUjwIfg0oKjU.png)  
* You’re done – your Key has been created and is ready to be used:  
![](https://images-2.discordapp.net/.eJwlyFEOgyAMANC7cACqpRHxNgQJmmlLaM0-lt19H3uf7-OecbnNHWZdN4D91CJj92oycqu-ibSr5n6qL3JDNsvluCubAs4xTEhpWYlSxCngvwLhjDGmBZFWePjF8mbfubnvDwXDItM.MgrtgPb6NkXJICZyTu1EFY1I-7c.png)  

# Inputting Key
* Select Google Directions from Routing Service drop-down list and input Generated Key in Google Directions Key box:
![](http://i.imgur.com/0IIijz0.png)