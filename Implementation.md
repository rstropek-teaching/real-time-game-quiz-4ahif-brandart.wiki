## Implementation

Sending data with a websockets.

I will use Socket.io

I will send the ball coordinations and the bar coordinations to each user in a certain time.

## Hosting

I just run my server on my laptop


## Game logic

I will programm the complete game logic in typescript without any engines
Using jQuery

### Bar movement
For the bar movement I will only change the coordinations with an constante
* so the bar doesn't move faster if you hold the hidden button longer
* if you want to move the bar you have to click button (not hold the button)

### Ball movement
I will just call an function in an intervall, where the ball gets moved in an direction with an index and a speed (which gets increased during the time)

If the ball hits a wall, I change the direction

## Database

I will use couchDB, where I just increase the score (int) from a user (String)

To get data from my couchDB I will just use my IP-Adress and the port from couchDB


## Connection

![connection](https://user-images.githubusercontent.com/31988348/34226069-d8c2f64e-e5c8-11e7-8ef2-6cc99922570a.PNG)

Server and database run on my laptop

So the clients communicate with my IP-Adress from my laptop to get the data they need 

to get the stats I will use REST

for the coordinates I will use WebSockets