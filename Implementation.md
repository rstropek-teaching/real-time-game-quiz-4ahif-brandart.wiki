## Implementation

Sending data with a socket.

## Hosting
I will host the website, etc. on a free service in the internet, so I can access it with the URL and the port (?!) on my mobile phone

## Game logic

I will programm the complete game logic in typescript without any engines

### Bar movement
For the bar movement I will only change the coordinations with an constante
* so the bar doesn't move faster if you hold the hidden button longer
* if you want to move the bar you have to click button (not hold the button)

### Ball movement
I will just call an function in an intervall, where the ball gets moved in an direction with an index and a speed (which gets increased during the time)

If the ball hits a wall, I change the direction

## Database

I will use couchDB, where I just increase the score (int) from a user (String)