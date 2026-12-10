# Fremont Air Decision

A four question YES or NO game about the Tesla Fremont factory, air pollution and the local economy. Made by Team 6 for APP301 at San Francisco Bay University.

## Play

Open the game, type your first name or a nickname, and answer four YES or NO questions. After each answer, walk to the YES or NO side of the room. Every answer moves four meters: Tesla, local economy, kids' health and public informed.

* Game: `index.html`
* Live class board: `board.html` shows a YES and NO count for each question, every player's answers, meters, final score and final answer, and the class average once everyone is done.

## Running a class session

1. Put `board.html` on the projector.
2. Students scan the QR code on the board (or open the game link) and enter a first name or nickname.
3. Use **Clear board** before a new class.

To keep two classes apart, add a room to both links, for example `index.html?room=period3` and `board.html?room=period3`.

## How the live board works

Each move is sent as a small message to a public ntfy.sh channel, and the board listens to that channel. No accounts or sign ins are needed. Names, answers and scores are the only things sent, and anyone who knows the room name could read or post to it, so don't type personal information as a name.

## Sources

The facts in each round come from the Bay Area Air Quality Management District, the U.S. EPA, the California Department of Education, the City of Fremont and news reports. The full list is at the bottom of the game. The choices, weights, score and ripple numbers are a simulation.
